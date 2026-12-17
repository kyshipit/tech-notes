**English** | [简体中文](../../edgeai/RKNPU模型量化部署原理手册.md)

# RK3588 Model Quantization & Deployment Principles Manual

**— From ONNX to NPU instructions: what the compiler does internally, how to configure the parameters, and why**

## Part 1: Environment and Dependencies

> **Where this fits**: the prerequisite for any deployment. If the environment is wrong, conversion won't even start. The table below lists the known breakpoints for quick troubleshooting.

### 1.1 Version breakpoints

RKNN-Toolkit2 is tightly coupled to several Python libraries. The following four libraries introduced breaking changes in specific versions that prevent RKNN-Toolkit2 from working:

| Library    | Broken since | Cause                                      | Symptom                                                    |
| :--------- | :----------- | :----------------------------------------- | :--------------------------------------------------------- |
| setuptools | ≥ v82        | `pkg_resources` removed from top-level     | `ModuleNotFoundError: No module named 'pkg_resources'`     |
| ONNX       | ≥ v1.14.0    | `onnx.mapping` removed                     | `AttributeError: module 'onnx' has no attribute 'mapping'` |
| protobuf   | ≥ v3.20      | `TypeProto` serialization changed          | `TypeError` / `DecodeError`                                |
| torch      | ≥ v2.5.0     | Breaking ABI change                        | Segfault or symbol conflict                                |

**setuptools**: before v82, `pkg_resources` was a built-in module. From v82 it was moved to `setuptools.extern.pkg_resources` and can no longer be imported directly. RKNN-Toolkit2's internal version-parsing code imports it, so `import rknn` crashes after the upgrade.

**ONNX** v1.14.0 removed the `onnx.mapping` module. RKNN-Toolkit2's ONNX parser references it internally, so `rknn.build()` throws `AttributeError` while parsing the ONNX graph.

**protobuf** v3.20 changed the serialization of complex message types such as `TypeProto`. ONNX graphs depend on protobuf parsing; RKNN-Toolkit2 was built against the older API, so upgrading triggers `TypeError` or `DecodeError`.

**torch** v2.5.0 introduced a breaking ABI change (the `c10::Tensor` memory layout), causing symbol conflicts or segfaults when RKNN-Toolkit2 runs alongside newer PyTorch.

### 1.2 PC/board version consistency

The PC-side RKNN-Toolkit2 version **must equal** the board-side `librknnrt.so` version.

The reason is not software-level. The `.rknn` file contains NPU machine instructions (encoding, operand layout, immediate format) produced by the compiler; different compiler versions may emit different instruction formats. When loading a model, the board runtime checks the version information in the file header and returns `RKNN_ERR_MODEL_INVALID` if it doesn't match.

This check is performed by the runtime (`librknnrt.so`) at model load time — it is not merely a software recommendation.

<!--DEDUP-KEEP-START-->
### 1.3 Troubleshooting order for environment issues

Check environment issues from the outermost layer inward:

1. **PC/board version alignment**: does the PC Toolkit version match the board Runtime version?
2. **Core dependency versions**: are setuptools, ONNX, protobuf and torch clear of the breakpoints?
3. **RKNN installation**: does `from rknn.api import RKNN` work?
4. **Python environment isolation**: is the current interpreter inside a Conda/venv environment?
5. **System libraries**: does `libOpenCL.so.1` exist? (Affects PC-side simulator)

## Part 2: Model conversion — graph optimization + quantization

> **Where this fits**: the core of this document. Graph optimization and quantization run **sequentially** inside `rknn.build(do_quantization=True)`: graph optimization changes the graph first, then quantization compresses values on the modified graph. All parameter settings, code examples and pitfalls live here.

### 2.1 Overview: what happens inside `rknn.build()`

`rknn.build(do_quantization=True)` performs two steps in order:

```text
ONNX graph → graph optimization (changes graph structure) → quantization (numerical compression on the optimized graph) → RKNN model
```

**Graph optimization** changes structure — fewer nodes, fused operators. **Quantization** then compresses FP32 weights and activations to INT8 on the optimized graph.

They form a pipeline: optimization runs first, then quantization on its output. Without understanding this order it's hard to see why "graph optimization parameters" and "quantization parameters" are configured side by side.

### 2.2 Graph optimization

#### 2.2.1 What graph optimization does

Graph optimization prepares the graph before quantization. The ONNX graph ends up with fewer nodes:

- **Constant folding**: nodes whose inputs are all constants are evaluated at compile time and replaced by a constant tensor.
- **Redundancy elimination**: removes no-op nodes for inference — Dropout, Identity, mutually canceling Transpose pairs, dead nodes, etc.
- **Operator fusion**: merges consecutive operators — Conv+BN becomes a single Conv (BN parameters absorbed into Conv weights and bias); MatMul+Add becomes a fused MatMul (bias folded in).

**Fusion condition**: the previous operator's output feeds only one successor (no branching). This depends on the model structure, not the toolkit version.

#### 2.2.2 Parameter: optimization_level

`optimization_level` controls how aggressive graph optimization is:

| Value      | Meaning                                                   |
| :--------- | :-------------------------------------------------------- |
| 1          | Disables optimizations that alter operators themselves (most conservative) |
| 2          | Additionally disables some optimizations that may affect accuracy |
| 3 (default) | Enables all optimizations                                 |

```python
rknn.config(optimization_level=3)  # default, usually no need to change
```

If accuracy looks wrong, try 2 or 1 to see whether a specific optimization is responsible.

### 2.3 Quantization

> **Quantization runs on the graph after graph optimization. The parameters below are set in `rknn.config()`.**

#### 2.3.1 What quantization buys you

1. **Smaller model**: weights go from 32-bit float to 8-bit integer — roughly **75% smaller**.
2. **Faster inference**: integer throughput is higher than floating point — speedup depends on the operator mix and hardware (see the MeloTTS case: TTS models may see almost no speedup).

The cost is accuracy loss.

#### 2.3.2 The math of quantization

8-bit quantization builds a linear mapping between FP32 and INT8 via a **scale** `S` and a **zero point** `Z`.

FP32 → INT8:

```text
Q = round(R / S) + Z
```

INT8 → FP32:

```text
R_hat = (Q - Z) × S
```

`R` is the original float. INT8 spans [-128, 127]; symmetric quantization typically uses [-127, 127], asymmetric quantization uses the full [-128, 127]. The difference between calibration algorithms lies in how `S` and `Z` are chosen.

| Type        | Zero Point | Notes                                                      |
| :---------- | :--------- | :--------------------------------------------------------- |
| Symmetric   | Z = 0      | Simple, less accurate on asymmetric distributions          |
| Asymmetric  | Z ≠ 0      | Uses the integer range better, usually more accurate       |

RKNN defaults to **asymmetric INT8 quantization** (`w8a8`).

#### 2.3.3 Calibration algorithms: quantized_algorithm

RKNN-Toolkit2 provides two calibration algorithms via `quantized_algorithm` (there is **no `kl` option** — many stale notes mention it, but it does not exist in Toolkit2):

| Algorithm        | Principle                                                         | Speed               | Data      | When to use         |
| :--------------- | :---------------------------------------------------------------- | :------------------ | :-------- | :------------------ |
| `normal` (default) | Takes min/max from calibration statistics directly              | Fastest             | 20–100    | Quick verification  |
| `mmse`           | Starts from min/max and iterates to minimize quantization MSE     | Slow (many iterations) | 20–50  | When `normal` isn't accurate enough |

```python
rknn.config(quantized_algorithm='mmse')  # normal / mmse
```

**How to choose**:

1. Start with `normal` to verify the pipeline.
2. If accuracy is insufficient, switch to `mmse` (iteratively searches better ranges; noticeably slower).
3. If still insufficient, go to hybrid quantization (2.3.14).

#### 2.3.4 Quantization granularity: quantized_method

| Granularity        | Meaning                                              | Accuracy | Notes                      |
| :----------------- | :--------------------------------------------------- | :------- | :------------------------- |
| `layer`            | One quantization parameter set per layer's weights   | Lower    | Simple                     |
| `channel` (default) | One set per output channel                          | **Higher** | Introduced in RKNN-Toolkit2 |

**Why per-channel is better**: channel ranges differ widely; sharing one scale lets large-range channels squeeze small-range ones. Per-channel computes an independent scale for each channel.

```python
rknn.config(quantized_method='channel')  # layer / channel, default channel
```

Keep the default unless you have a reason not to.

#### 2.3.5 Quantized data type: quantized_dtype

`quantized_dtype` sets the quantization precision (RKNN-Toolkit2 values):

| Value                  | Description                                                  |
| :--------------------- | :----------------------------------------------------------- |
| `w8a8` (default)       | 8-bit asymmetric INT8 for both weights and activations       |
| `w8a8_unquantized`     | 8-bit weights, activations left unquantized (FP16)           |
| `w16a16i`              | 16-bit fixed point for both weights and activations (higher accuracy, larger) |
| `w16a16i_dfp`          | 16-bit dynamic fixed point for both                          |
| `w4a16`                | 4-bit weights + 16-bit activations; only supported on some platforms (e.g. RK3576) |
| `float16`              | Full FP16 model, no quantization                             |

> Values commonly seen online such as `asymmetric_quantized-8` or `dynamic_fixed_point-8/16` come from **RKNN-Toolkit1** (RK3399Pro era). Don't copy them on RK3588 with RKNN-Toolkit2.

**`w8a8` on RK3588**: weights and activations are 8-bit asymmetric quantization, i.e. INT8.

**`w4a16` limitation**: mainly supported on RK3576. Use `w8a8` on RK3588.

```python
rknn.config(quantized_dtype='w8a8')
```

#### 2.3.6 Hybrid quantization level: quantized_hybrid_level

| Value | Meaning                                                    |
| :---- | :--------------------------------------------------------- |
| 0     | Off; everything INT8                                       |
| 1     | Quantize weights only; activations stay FP16               |
| 2     | Some sensitive layers stay FP16 (auto-selected)            |
| 3     | Keep as much FP16 as possible (highest accuracy, slowest)  |

```python
rknn.config(quantized_hybrid_level=2)
```

Rarely needed; try raising it when full INT8 isn't accurate enough.

#### 2.3.7 Setting weight and activation quantization separately

| Parameter                        | Meaning                            |
| :------------------------------- | :--------------------------------- |
| `quantized_weight_dtype`         | Weight quantization type           |
| `quantized_activation_dtype`     | Activation quantization type       |
| `quantized_weight_algorithm`     | Weight calibration algorithm       |
| `quantized_activation_algorithm` | Activation calibration algorithm   |

```python
rknn.config(
    quantized_weight_dtype='w8a8',         # same values as quantized_dtype
    quantized_activation_dtype='w16a16i',  # keep activations at higher precision
    quantized_weight_algorithm='mmse',     # normal / mmse
    quantized_activation_algorithm='normal'
)
```

Only needed when the global setting doesn't fit.

#### 2.3.8 Skipping layers: disable_quantize_layer

```python
rknn.config(disable_quantize_layer=['output_layer', 'softmax'])
```

Not recommended as a regular tool — prefer hybrid quantization via the `.cfg` file (2.3.14), which lets you choose a per-layer type (e.g. `float16`), whereas `disable_quantize_layer` only skips quantization.

#### 2.3.9 Calibration set: dataset

The calibration set is a representative sample of inputs used to collect per-layer ranges.

`calibration_dataset.txt`, one sample path per line:

```text
./images/001.jpg
./images/002.jpg
./images/003.jpg
```

**Recommended count**: 100–500 images; `mmse` is slow, so 20–50 is enough.

**Key principle**: **never calibrate on the test set** — that leaks data and inflates quantized accuracy metrics.

**Distribution**: calibration data must match the real inference distribution.

```python
rknn.build(dataset='./calibration_dataset.txt')
```

#### 2.3.10 Batch size: rknn_batch_size

`rknn_batch_size` sets the inference batch size (a `rknn.config()` parameter, not `build()`):

```python
rknn.config(rknn_batch_size=4)
```

- The ONNX export must have a matching batch dimension.
- The calibration set must contain at least `batch_size` samples.

#### 2.3.11 Normalization (biggest pitfall)

`mean_values` and `std_values` are a linear transform of the input:

```text
x_out = (x_in - mean) / std
```

**Why embed it in the graph?** The transform applies to the input tensor at the start of the data flow. Embedded, input data can enter the NPU via DMA and be transformed while loading into SRAM, without an extra CPU pass over the data.

| Configuration           | What RKNN does       | What the board must feed | Console     |
| :---------------------- | :------------------- | :----------------------- | :---------- |
| mean/std given          | `(x-mean)/std`       | Raw data (e.g. 0–255)    | No warning  |
| Not given               | mean=0, std=1        | Already normalized data  | Warning     |
| Explicit 0/1            | `x`                  | Already normalized data  | No warning  |

**Scaling to 0–255**: if training used means in [0,1] (e.g. 0.485), **multiply by 255** in the RKNN config (123.675), because the NPU receives raw [0,255] pixels.

**Channel order**: ONNX models are usually RGB, Caffe models usually BGR. Use `quant_img_RGB2BGR` or `reorder_channel`.

```python
rknn.config(
    mean_values=[[123.675, 116.28, 103.53]],
    std_values=[[58.395, 57.12, 57.375]],
    quant_img_RGB2BGR=False,  # set True if BGR is needed
    # reorder_channel='2 1 0',  # or reorder channels manually
)
```

**Hard rule**: if mean/std is configured, the board-side code **must not** normalize again. If it isn't, the board-side code **must** normalize manually. Pick one.

**Why double normalization breaks outputs**: normalization is a float transform at the model input; applying it twice moves the input distribution away from what calibration saw, downstream activations no longer match the quantization scales, and outputs diverge or turn garbage. Whether you get NaN depends on the model.

#### 2.3.12 Pre-compilation: pre_compile

`pre_compile` performs part of compilation during conversion to speed up model loading on the board (a `rknn.config()` parameter):

```python
rknn.config(pre_compile=True)
```

Requires a fixed input shape; unusable with dynamic shapes.

#### 2.3.13 Single-core mode: core_mask

Restricts inference to specific NPU cores. This belongs to `rknn.init_runtime()`, **not `rknn.config()`**:

```python
rknn.init_runtime(core_mask=RKNN.NPU_CORE_0)  # only NPU0; multi-core by default
```

Usually unnecessary; useful when multi-core scheduling misbehaves or when running several models in parallel.

#### 2.3.14 Hybrid quantization (fallback when accuracy is short)

Hybrid quantization keeps precision-sensitive layers at FP16.

**Step 1: generate the config file**

```python
rknn.hybrid_quantization_step1(
    dataset='./calibration_dataset.txt',
    model_quantization_cfg='./model.quantization.cfg'
)
```

The file is YAML.

**Step 2: edit it**

```yaml
# model.quantization.cfg
customized_quantize_layers:
  Conv_266: float16
  Sigmoid_294: float16
  output_layer: float16
```

Format: `<layer name>: <quant type>`. The toolchain flags layers with large accuracy loss.

**Step 3: rebuild with the config**

```python
rknn.build(
    do_quantization=True,
    dataset='./calibration_dataset.txt',
    model_quantization_cfg='./model.quantization.cfg'
)
```

> Note: `rknn.build()` has **no** `proposal=True` parameter. Hybrid configs are produced only through `hybrid_quantization_step1`, edited, then applied with `hybrid_quantization_step2` (or `build(model_quantization_cfg=...)` as above).

**RK3588 limitation**: hybrid quantization on RK3588 supports **float16** only.

**Which layers to keep at FP16**:

- Output layer
- Softmax layers
- Layers whose value range changes sharply
- Layers flagged by `accuracy_analysis`

#### 2.3.15 Accuracy diagnosis: accuracy_analysis

`accuracy_analysis` compares per-layer outputs of the float and quantized models.

It computes the **cosine similarity** between each layer's output in the FP32 and quantized models to localize accuracy loss.

1. Dump per-layer FP32 and INT8 output tensors on the simulator or board.
2. Compare layer by layer.
3. Flag layers below a similarity threshold.

```python
# build as usual (accuracy_analysis is not a build() argument)
rknn.build(
    do_quantization=True,
    dataset='./calibration_dataset.txt',
)

# then call the method
rknn.accuracy_analysis(
    inputs=['./test_image.jpg'],
    output_dir='./analysis',
    # target='192.168.1.1:5555',  # board address; omit to use the PC simulator
)
```

**Prerequisites**:

- The original float model must be correct to begin with.
- Test inputs must match the model's input size and normalization exactly.
- For board-side analysis, pass the device address as `target`.

**Output**: per-layer cosine distance vs. FP32, plus dumped tensors for both FP32 and quantized runs.

**Five-step quantization debugging**:

1. **Measure**: how much accuracy was lost, on which metric?
2. **Localize**: which layers have the largest error? (`accuracy_analysis`)
3. **Attribute**: calibration set, algorithm, or a specific operator?
4. **Fix**: change algorithm / hybrid quantization / better calibration set
5. **Regress**: is overall accuracy restored?

#### 2.3.16 Complete conversion example

```python
from rknn.api import RKNN

rknn = RKNN()

rknn.config(
    target_platform='rk3588',

    optimization_level=3,                 # default; usually unchanged

    mean_values=[[123.675, 116.28, 103.53]],
    std_values=[[58.395, 57.12, 57.375]],
    quant_img_RGB2BGR=False,

    quantized_algorithm='normal',         # normal / mmse
    quantized_method='channel',           # layer / channel
    quantized_dtype='w8a8',

    # optional
    # quantized_hybrid_level=0,
    # rknn_batch_size=1,
    # pre_compile=True,                   # fixed input shape only
)

rknn.load_onnx(model='./model.onnx')

rknn.build(
    do_quantization=True,
    dataset='./calibration_dataset.txt',
    # model_quantization_cfg='./model.quantization.cfg',  # for hybrid quantization
)

rknn.export_rknn('./model.rknn')
```

#### 2.3.17 Parameter reference

**`rknn.config()`**

| Parameter                        | Values                                                           | Default | Notes                     |
| :------------------------------- | :--------------------------------------------------------------- | :------ | :------------------------ |
| `target_platform`                | rk3588 / rk3566 / rk3576 ...                                     | **Required** | Target NPU           |
| `optimization_level`             | 1 / 2 / 3                                                        | 3       | Graph optimization level  |
| `mean_values`                    | list                                                             | None    | Per-channel mean          |
| `std_values`                     | list                                                             | None    | Per-channel std           |
| `quant_img_RGB2BGR`              | True / False                                                     | False   | RGB→BGR for image input   |
| `reorder_channel`                | e.g. '0 1 2'                                                     | None    | Manual channel reorder    |
| `quantized_dtype`                | w8a8 / w8a8_unquantized / w16a16i / w16a16i_dfp / w4a16 / float16 | w8a8   | Quantization type         |
| `quantized_algorithm`            | normal / mmse                                                    | normal  | Calibration algorithm     |
| `quantized_method`               | layer / channel                                                  | channel | Granularity               |
| `quantized_hybrid_level`         | 0 / 1 / 2 / 3                                                    | None    | Hybrid quantization level |
| `quantized_weight_dtype`         | same as `quantized_dtype`                                        | None    | Weight type               |
| `quantized_activation_dtype`     | same as `quantized_dtype`                                        | None    | Activation type           |
| `quantized_weight_algorithm`     | normal / mmse                                                    | None    | Weight algorithm          |
| `quantized_activation_algorithm` | normal / mmse                                                    | None    | Activation algorithm      |
| `disable_quantize_layer`         | list of layer names                                              | []      | Skip listed layers        |
| `rknn_batch_size`                | integer                                                          | 1       | Inference batch size      |
| `pre_compile`                    | True / False                                                     | False   | Pre-compile at build time |

**`rknn.build()`**

| Parameter                | Values           | Default | Notes                                  |
| :----------------------- | :--------------- | :------ | :------------------------------------- |
| `do_quantization`        | True / False     | False   | Enable quantization                    |
| `dataset`                | path or list     | None    | Calibration dataset                    |
| `model_quantization_cfg` | file path        | None    | Hybrid config (see 2.3.14)             |

## Part 3: Subgraph extraction and NNBG

> **Where this fits**: after conversion, the compiler cuts and packages the graph. NNBG is the output shape of this stage, not a separate operation.

### 3.1 Subgraph extraction

After optimization and quantization, the compiler walks the ONNX graph, creates a subgraph per operator group, and applies topological ordering and memory-reuse optimization.

### 3.2 NNBG

Open a `.rknn` in Netron: at the top level you see one box named **NNBG**, input on the left, output on the right. Double-click it to see the operators left after optimization and quantization.

NNBG is not an RKNN invention — it is the result of **subgraph splitting**: the compiler packs all operators that can run consecutively on the NPU into one top-level node. Operators outside NNBG are cut out and left for the CPU.

### 3.3 Identifying CPU fallback

- **Netron**: standalone nodes outside NNBG
- **Build log**: operators marked `CPU`
- **Profiling**: layers that take an order of magnitude longer than comparable NPU ops

## Part 4: On-device deployment and inference

> **Where this fits**: the final stage. The runtime doesn't compute; it loads, checks and schedules.

### 4.1 Runtime responsibilities

Board-side `librknnrt.so` executes `.rknn` models on the NPU. The runtime does **not** compute — all computation happens in NPU hardware. Its jobs:

1. **Model loading**: parse the header, instruction stream and weights.
2. **Version check**: verify header version info against its own.
3. **Memory allocation**: SRAM and DDR for inputs, outputs and intermediate activations.
4. **Instruction scheduling**: load the NPU instruction stream into cache and trigger execution.
5. **Synchronization**: wait for completion and handle interrupts.

### 4.2 Version check

See 1.2: on load, the runtime compares the compiler version info in the header with its own and returns `RKNN_ERR_MODEL_INVALID` on mismatch, because instruction encodings may differ between compiler versions and an older runtime cannot decode them correctly.

### 4.3 Abnormal outputs (NaN / constant values)

Outputs that are all NaN, all identical, or clearly wrong are **most often caused by double normalization**:

- `mean_values` / `std_values` are set in the config
- The board code applies `(x - mean) / std` again
- Inputs are processed twice and drift away from the calibrated distribution (mechanism in 2.3.11)

**Checks**: config mean/std → board-side preprocessing → make sure only one of the two does normalization.
<!--DEDUP-KEEP-END-->
