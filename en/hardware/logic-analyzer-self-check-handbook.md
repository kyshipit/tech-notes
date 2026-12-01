**English** | [简体中文](../../hardware/逻辑分析仪自检手册.md)

# Logic Analyzer Practical Self-Check Handbook: From Setting Thresholds to Decoding Protocol Frames

A logic analyzer answers the question: **on a digital line, at what time, under what protocol, and with what content is data being transmitted?** It slices each channel into 0/1 according to a threshold, records transition times, and then reconstructs those transitions into protocol frames—address, read/write direction, data bytes, and acknowledge status.

> **Core principle:** Every "error frame" reported by a logic analyzer is trustworthy only when five things are simultaneously correct: threshold, sample rate, memory depth, trigger/pre-trigger, and decode parameters. Rule out the measurement chain first, then suspect the protocol or firmware.

It **does not directly evaluate** whether rising edges are slow, whether there is ringing, or whether signal amplitude is sufficient. Analog quality before the threshold belongs to the oscilloscope; content after the threshold belongs to the logic analyzer. A logic analyzer can **translate analog-quality problems into decode-level symptoms** (NACK, intermittent failure, incomplete frames), but the symptoms belong to it, while the root cause still needs to be confirmed with an oscilloscope. **For problems like "works most of the time, occasionally fails," it is hard for an oscilloscope looking at a single line to correlate "slow rising edge" with "protocol NACK"—this is exactly where the value of a logic analyzer lies.**

------

## I. Instrument Setup Fundamentals

Setup errors on a logic analyzer do not manifest as "ugly waveforms" the way they do on an oscilloscope. Instead, they manifest as **decode results that look normal but do not match the firmware**, or as **intermittent faults that can never be captured**. If setup is wrong, all subsequent decoding is built on incorrect 0/1 decisions or missed transitions.

### 1. Threshold Level

A logic analyzer compares the probe voltage with a set threshold: below the threshold is 0, above the threshold is 1. **A threshold that deviates from the actual voltage level will cause high/low misjudgment, especially in weak-pull-up or noisy environments.**

| Supply Domain | Common Threshold Setting       | Notes                                                        |
| :------------ | :----------------------------- | :----------------------------------------------------------- |
| 3.3 V CMOS    | About 1.65 V (midpoint)        | Default value on many logic analyzers                        |
| 1.8 V         | About 0.9 V                    | Do not apply 1.65 V; otherwise low levels may be judged as high |
| 5 V TTL       | 1.4 V (standard TTL threshold) | Different from 3.3 V CMOS                                    |

> **Key reminder:** If the threshold is wrong, the 0/1 decision is fundamentally wrong, and all subsequent decoding is meaningless. For noisy signals, consider enabling hysteresis to prevent jitter near the threshold from being repeatedly judged as 0/1 transitions.

### 2. Sample Rate

The theoretical lower limit for sample rate is Nyquist: more than 2 times the highest signal frequency. However, **a logic analyzer is a digital system with simple algorithms; in engineering practice, use at least 4×, and generally about 10× works better**. In timing mode, experience says to use 4–10× the measured signal rate to reconstruct timing details.

| Scenario          | Signal Rate     | Suggested Starting Sample Rate              |
| :---------------- | :-------------- | :------------------------------------------ |
| UART              | 9600–115200 bps | ≥ 1 MS/s                                    |
| I²C Standard Mode | 100 kHz         | ≥ 1 MS/s                                    |
| I²C Fast Mode     | 400 kHz         | ≥ 2–4 MS/s                                  |
| SPI               | Clock 1–20 MHz  | ≥ 4–10× clock frequency (20 MHz → ≥80 MS/s) |
| CAN               | 125 kbps–1 Mbps | ≥ 5–10 MS/s                                 |

**The values above are empirical starting points for timing mode; in state mode, the sample rate is determined by the external clock, and this table does not apply.**

The direct consequence of an insufficient sample rate: the decoder reports under-sampled, or frames appear only intermittently. **Do not suspect the protocol first—check the sample rate first.**

> **Common misconception:** Using an excessively high sample rate on low-speed signals generates a large amount of redundant data, quickly exhausts memory depth, and instead prevents capturing complete communication frames. The sample rate should match the measured rate—higher is not always better.

### 3. Memory Depth

**Memory depth = sample rate × acquisition time window.** These three variables constrain one another: the sample rate must be high enough to reconstruct details, and the time window must cover the complete communication process (including the cause and effect of the fault). Their product is the required memory depth.

When capturing intermittent faults, if the window is insufficient, you only see the moment "it went wrong" and cannot see "from which step it started going wrong." When memory depth is insufficient, you must either lower the sample rate and lose detail, or shorten the window and lose context. **Segmented Memory** is more effective than continuous storage in intermittent scenarios: it records one segment only when the trigger condition is met, and the intervals between segments can be very long, effectively applying memory depth "where it matters most."

### 4. State Mode vs. Timing Mode

A logic analyzer has two basic sampling modes. Choose the wrong one, and the meaning of the "time" you obtain is completely different:

| Mode        | Sampling Basis                                   | Applicable Scenarios                                         | Risk                                                         |
| :---------- | :----------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Timing Mode | Internal clock, samples at fixed intervals       | Viewing timing relationships, pulse widths, frame intervals, relative time between signals | Insufficient sample rate may miss narrow pulses              |
| State Mode  | External clock, samples on each valid clock edge | Viewing the logic state of the bus at clock sampling points, close to "what the chip sees" | If the clock itself is problematic, state mode cannot see it either |

**Use timing mode to troubleshoot "whether timing meets setup/hold requirements"; use state mode to troubleshoot "what the chip reads on each clock edge."**

### 5. Channel Selection and Naming

More channels is not always better. **The more channels you enable, the more likely the truly critical few lines are drowned out in the waveform area.** Before connecting signals, list the bus roles you need to observe this time: clock, data, and chip select/enable are mandatory; interrupt/reset can be connected as time anchors when needed.

In software, directly name channels `SPI_SCK`, `SPI_MOSI`, `SPI_CS`, `I2C_SCL`, `I2C_SDA`, rather than CH0, CH1. Channel naming is a prerequisite for whether subsequent protocol decoding and exported tables can be understood.

## II. Three Things That Must Be Done Correctly Before Connecting Signals

If these three steps are not done well, the decode results may not match the firmware, while you mistakenly think it is a protocol or code problem.

### 1. Grounding: A Short Ground Lead Is Not Optional

Logic analyzer probes also suffer from ground-loop problems. **Every additional 1 mm of ground-loop length adds roughly 1 nH of mutual inductance; the shorter the ground loop, the better.** There are three grounding methods, in increasing order of effectiveness:

- **Ground through the pod's common ground**: Connect only one ground wire—most convenient, but the ground path and signal path are not equal in length, so fidelity is poor for high-speed signals.
- **Independent grounding for each probe**: The ground path is equal in length to the signal path; this method is mandatory for high-speed signals.
- **Hybrid grounding**: Pod common ground + individual grounding for every fourth probe, a compromise between convenience and fidelity.

> **Key reminder:** Low-speed signals can use common ground to simplify connections; **high-speed signals (SPI clock, high-speed parallel buses) must provide a nearby independent ground for each critical signal**, otherwise noise picked up by the ground loop may make decoding intermittent.

### 2. Probe Loading Effect: Logic Analyzers Cannot Avoid It Either

The probe itself has input capacitance, which slows rise/fall times, rounds edges, and can even make narrow pulses disappear or create false transitions. The logic analyzer cannot see this—it only judges 0/1—but **decode failure may be caused by the probe "seeing away" the signal**.

Typical probe input parameters for reference: a general-purpose passive logic analyzer probe is about 100 kΩ in parallel with 8 pF. For high-impedance nodes or weakly driven signals, this capacitance is enough to change circuit behavior. If one channel decodes intermittently and the problem disappears after changing channels, suspect probe contact and input-capacitance loading first; do not jump directly to the protocol layer.

### 3. Reconfirm the Threshold and Check the "Idle State"

After connecting signals and before starting decoding, first look at the **idle state** of each channel:

- When the bus is idle, I²C SCL and SDA should both be high; UART idle is high; SPI chip select idle is high.
- If the idle state randomly toggles between 0/1, **go back and check the threshold and ground first**; do not proceed to the protocol.

A quick self-check: remove the probe from the signal point and see whether the channel stably remains at the expected idle level (via external pull-up or onboard pull-up). If it randomly toggles after removal, the input is floating, and you need to check the threshold or grounding.

## III. Protocol Decoding: Get Frames First, Then Look at Content

A decoder is not magic. It walks through the raw sample sequence according to protocol rules: find the start condition, sample data bits on valid clock edges, assemble 8 bits into a byte, calculate checksums according to the protocol, and mark acknowledge bits. **Raw waveform confirmation takes priority over protocol parsing**, to avoid misjudgment caused by parameter misalignment.

### 1. I²C

The structure of an I²C frame: START → address + read/write bit → ACK/NACK after each byte → STOP. Multi-byte reads and writes also include a **Repeated START condition**; a logic analyzer usually marks the ReSTART position on the waveform and its time interval from the previous STOP, which is important for debugging bus arbitration.

**Required decode parameter: address width (7-bit or 10-bit).** 7-bit vs. 8-bit addressing is a high-risk pitfall: HAL libraries usually require passing the "left-shifted by one" 8-bit form, while the decoder displays the 7-bit address; the two must match.

| Symptom                                                      | First Check                                                  | Then Check                                                   |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| NACK after address (9th clock is high)                       | Whether the address width is filled in correctly; whether the address displayed by the decoder matches the value actually sent by the firmware | Whether the slave is ready; whether the pull-up resistor is sufficient; whether the voltage domain matches |
| NACK in the middle of a data byte                            | Whether the slave buffer/state is ready                      | Whether clock stretching is not correctly handled by the master |
| Communication is normal but occasionally NACKs; SDA rising edge in the failing frame is slow | **Pull-up resistor is too large, RC rise time is too long, and the signal is sampled before reaching high level** | After changing to a smaller pull-up (e.g., 10 kΩ → 2.2 kΩ), verify whether the rising edge and NACK disappear; also confirm that the slave's low-level sink current does not exceed its VOL specification |

Clock stretching: when the slave is not ready, it holds SCL low, manifesting as an SCL low period much longer than a normal bit period. If the master firmware misjudges SCL being held low as a bus fault and resets, the logic analyzer will show communication suddenly interrupting in the middle of a normal data stream.

### 2. SPI

**CPOL (clock polarity) and CPHA (clock phase) must first match** the timing diagram in the slave datasheet. The typical symptom of a mode mismatch is **overall data shift**—the decoded bytes are regularly offset by one bit or completely misaligned; the waveform "looks right" but all data is useless.

Another high-frequency failure point is **CS chip-select timing**: how long before the clock starts CS is pulled low, and how long after the last clock it is released; the slave may have minimum setup/hold requirements.

| Symptom                                                      | First Check                                             | Then Check                                                   |
| :----------------------------------------------------------- | :------------------------------------------------------ | :----------------------------------------------------------- |
| Decoded data is overall misaligned or regularly shifted      | Whether CPOL/CPHA matches the slave datasheet           | Whether the slave uses non-standard timing                   |
| Chip select is active but there is no data / data is missing | Whether CS setup/hold time meets the slave requirements | Whether the slave needs additional wait after CS becomes active |
| Intermittent decode failure that disappears after changing channels | Probe grounding and input-capacitance loading           | —                                                            |

### 3. UART

UART is asynchronous communication and **has low tolerance for baud-rate error**. Decoder parameters: baud rate, data bits, stop bits, and parity must exactly match the firmware.

**Manual baud-rate error calculation**: total error comes from the superposition of transmitter and receiver clock-source errors. With an 8 MHz clock running at 115200 bps, the theoretical divider value is about 69.44; integer division introduces inherent error. Different platforms (such as STM32 and AVR) have different dividers and oversampling mechanisms; the same clock and baud rate may work on one and produce garbage on another. If the logic analyzer shows **intermittent garbage while the waveform looks normal**, check the baud-rate divider and clock-source accuracy first; do not suspect the data content first.

| Symptom                                                      | First Check                                                  | Then Check                               |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :--------------------------------------- |
| Frame structure is garbled; decoder frequently reports framing error | Whether data bits/stop bits/parity settings match the firmware | Firmware peripheral configuration        |
| Intermittent garbage with no obvious waveform anomaly        | Whether the actual baud-rate error is within tolerance (including clock-source accuracy) | Internal RC oscillator temperature drift |
| Receiver drops bytes, but frames are complete on the logic analyzer | Whether receiver interrupt/DMA handling is timely            | —                                        |

### 4. CAN

Before CAN decoding, first confirm that the **three baud-rate parameters (BRP, TSEG1, TSEG2)** match the other nodes on the bus. Use a multimeter to measure the static resistance between CAN_H and CAN_L; normal is about **60 Ω** (two 120 Ω terminators in parallel at both ends). A large deviation indicates a termination-resistor problem; if communication fails, check the baud-rate parameters and termination resistor first, then look at frame content.

| Symptom                                                 | First Check                                                  | Then Check                                                   |
| :------------------------------------------------------ | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Decoder reports CRC error or format error               | Whether the three baud-rate parameters match the bus         | Whether the termination resistor is about 60 Ω; whether bus length/branches are too long |
| Frames appear intermittently; error frames are frequent | Whether the sample rate is sufficient (when CAN rate reaches 1 Mbps, ≥5–10 MS/s is recommended) | Bus load and node status                                     |

**The CAN parameters in this article are scoped to Classical CAN; if the bus under test is CAN FD, the data-phase bit timing parameters (DBRP, DTSEG1, etc.) must be checked separately.**

## IV. Triggering: Without Pre-Trigger, the "Cause" of the Faulty Frame Is Lost

Triggering is not "press start and then frantically press reset." A logic analyzer's trigger capabilities are richer than an oscilloscope's; the purpose is **to retain only the segment you care about from massive amounts of data**.

### Trigger Types and Progressive Narrowing Strategy

| Trigger Type               | Behavior                                                     | Applicable Scenarios                                         |
| :------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Edge trigger               | Rising/falling edge on a specified channel                   | Most basic; find "whether there is a signal"; UART start-bit falling edge |
| Level/pattern trigger      | Triggers when multi-channel combinational logic (AND/OR/NAND) is satisfied | Capture when chip select is active and a specific data line is high/low |
| Pulse-width/glitch trigger | Captures pulses narrower or wider than a threshold           | Abnormal narrow glitches that edge triggering cannot catch   |
| Sequence trigger           | Event B after N events or within X time after event A; reset conditions configurable | Multi-step timing-coupling problems: first wait for chip select active, then wait for an anomaly after a specific number of clocks |
| Protocol trigger           | Trigger on a specific address, data pattern, or error (such as NACK) on I²C/SPI/UART/CAN | Directly pin down "which byte has the problem" without searching afterward |
| Timeout trigger            | Bus idle longer than a set time, or a signal held in a certain state for too long | Communication hang, excessive clock stretching, slave not responding |

**Progressive narrowing**: first use edge or level triggering to confirm "the signal has arrived," then add protocol triggering to pin down "which frame/which field has the problem." If intermittent events still cannot be captured, use sequence triggering or timeout triggering to cover a longer causal chain.

### Pre-Trigger Buffer

**The pre-trigger ratio is usually set to 10%–50%.** Without pre-trigger, you only see what happens **after** the trigger, not the bus state **before** the trigger condition is met—the previous normal frame, the idle state, the start condition. The cause of a fault is often in the few bytes before the trigger point.

**The standard configuration for capturing intermittent faults:** protocol trigger (pin down the error condition) + sufficient pre-trigger ratio (retain the cause) + segmented memory (apply depth to multiple intermittent events).

## V. Standard Debugging Workflow

### Workflow 1: I²C Device Does Not Respond (the Most Common "Communication Failure" Scenario)

1. **Physical-layer confirmation.** Use an oscilloscope (or a logic analyzer with analog channels, if available) to check whether the rising edges of SCL/SDA are obviously rounded.
   *A logic analyzer can only judge 0/1; a slow rising edge appears on it as "high level becoming narrower and the sampling point shifting later." You cannot see the slope itself, but it is a common root cause of NACK.*
2. **Confirm threshold and idle state.** SCL/SDA should be high when idle, and the threshold should match the supply domain; if the idle state randomly toggles, check the threshold and pull-up first.
3. **Decode the protocol and look at ACK/NACK after the address.** If the 9th clock after the address byte is low, it is ACK; if high, it is NACK.
4. **Troubleshoot NACK according to the table.** See the I²C table in Section III: address width, slave readiness, pull-up resistor, voltage domain.
5. **Verify the address representation.** If the address displayed by the decoder does not match the address the firmware "thinks it is sending," first verify the 7-bit/8-bit representation; do not suspect the hardware first.

### Workflow 2: SPI Data Misalignment ("The Waveform Looks Right, but All Data Is Useless")

1. **Confirm channel mapping.** First confirm that the CS, SCK, MOSI (and MISO) channel mapping is correct; if channels are bound incorrectly, even a correct decoder cannot decode the right content.
2. **Verify CPOL/CPHA.** Compare edge by edge with the slave datasheet timing diagram; do not guess based on "common Mode 0."
3. **Check chip-select timing.** Check whether CS setup/hold meets the slave requirements; releasing CS too early or pulling it low too late may cause errors in the first or last byte.
4. **Use a "touchstone" to verify the link.** For example, read the Flash JEDEC ID; it returns a fixed value, making it obvious whether the link works.
5. **Troubleshoot overall shift.** If data is overall shifted, it almost always points to a CPOL/CPHA mismatch or data being sampled on the wrong clock edge.

### Workflow 3: Intermittent Communication Failure ("Works Most of the Time, Occasionally Fails")

1. **Do not rely on continuous acquisition and luck.** Set a protocol trigger on the error condition (I²C NACK, specific SPI byte, UART parity error, CAN error frame).
2. **Set a sufficient pre-trigger ratio.** Set the pre-trigger ratio to 25%–50% to ensure enough context before the fault.
3. **Enable segmented memory.** Segments can be separated by long intervals, repeatedly capturing intermittent events without exhausting depth.
4. **First rule out measurement-chain artifacts.** After capturing the first abnormal frame, change channels, change ground leads, and lower the sample rate for retesting; if the anomaly disappears, the problem is in the measurement chain.
5. **Then trace back to firmware or circuitry.** After the anomaly is stably reproduced, trace back to firmware or circuitry.

## VI. Probe Loading, Grounding, and Safety Bottom Line

### Re-emphasis on Probe Loading and Grounding

Logic analyzer probe input capacitance (typically on the order of 8–100 kΩ in parallel with 8 pF) may change circuit behavior at high-impedance nodes. **If communication worsens when the probe is connected and recovers when it is removed, suspect the probe first; do not suspect the circuit first.**

Regarding ground loops, for high-speed signals, each probe should be grounded independently nearby; only low-speed signals may use pod common ground for simplification. A poor ground connection (clamped onto solder mask or an oxidized layer) does not necessarily manifest as "the waveform disappears" on a logic analyzer; the more subtle manifestation is **intermittent decoding**.

### Safety Bottom Line

The signal ground of a logic analyzer is usually connected to the host USB ground, and **it does not provide isolation**. When measuring non-isolated mains systems or floating nodes, the logic analyzer ground will also form a short-circuit path. The safety rules are the same as for oscilloscopes: **do not use a logic analyzer to directly measure non-isolated mains or floating signals that cannot be isolated from mains**; when isolation is needed, use an isolator or differential probe, and confirm that the CAT rating covers the measurement scenario.

A logic analyzer does not measure high voltage, but "ground" problems do not disappear just because it is a digital tool.

## VII. Common Fault Quick-Reference Table

In the table, "—" means there is no additional troubleshooting item at that level, not an omission.

| Fault Symptom                                                | First Check (Instrument Side)                                | Then Check (Configuration Side)                              | Last Check (Circuit/Firmware Side)                           |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Idle state randomly toggles 0/1                              | Whether threshold matches supply domain; whether ground is reliable | —                                                            | Whether signal is floating or drive is insufficient          |
| Decoder reports under-sampled                                | Whether sample rate reaches 4–10× the measured rate          | Whether memory depth covers the complete window              | —                                                            |
| Frames appear intermittently; decoding occasionally fails    | Sample rate and memory depth; probe grounding and input-capacitance loading | Whether trigger condition is too narrow or pre-trigger is insufficient | Whether the signal is intermittent                           |
| NACK after I²C address                                       | Confirm threshold and sample rate are correct                | **Whether address width (7/10) is filled in correctly**; whether pull-up resistor is sufficient | Whether slave is ready; whether voltage domain matches       |
| I²C communication suddenly interrupts midway                 | —                                                            | Whether clock stretching is correctly handled by the master  | Whether master firmware misjudges a bus fault and resets     |
| Intermittent I²C NACK; SDA rising edge in failing frame is slow | Go back to the oscilloscope to confirm the rising edge       | Whether pull-up resistor is too large (RC time constant too large) | Verify after changing to a smaller pull-up                   |
| SPI data overall misaligned                                  | —                                                            | **Whether CPOL/CPHA matches the slave datasheet**            | Whether the slave uses non-standard timing                   |
| SPI chip select active but no data/first byte missing        | Whether channel mapping is correct                           | Whether CS setup/hold time meets slave requirements          | —                                                            |
| UART intermittent garbage with no obvious waveform anomaly   | Whether sample rate is sufficient                            | Whether baud rate, data bits, stop bits, and parity match the firmware | Clock-source accuracy and temperature drift; inherent divider error |
| UART decoded frame structure continuously garbled            | —                                                            | Whether data bits/stop bits/parity settings are filled in incorrectly | Firmware peripheral configuration                            |
| CAN communication failure or frequent error frames           | Whether sample rate is sufficient                            | Whether the three baud-rate parameters match the bus         | Whether termination resistor is about 60 Ω                   |
| One channel decodes intermittently and disappears after changing channels | Probe contact and input-capacitance loading; whether ground is nearby | —                                                            | Whether signal drive capability is too weak                  |
| Cannot capture intermittent error frames                     | Whether pre-trigger ratio is sufficient; whether segmented memory is enabled | Whether trigger type should be upgraded from edge to protocol/sequence/timeout | —                                                            |

> **Final Reminder:** A logic analyzer tells you "what the system is saying," not "how good the signal looks." Before **threshold, sample rate, memory depth, trigger/pre-trigger, and decode parameters** are all correct, the decode result has no value for discussion. If decoding still fails after all five are set correctly, suspect probe loading and grounding first, then configuration, and finally firmware logic. The efficient fixed procedure for communication problems is: **first confirm signal quality (go back to the oscilloscope if necessary), then decode the protocol and look at the handshake (START/address/ACK/STOP), focusing on the acknowledge bit rather than counting edges by eye.**