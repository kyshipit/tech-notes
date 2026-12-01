**English** | [简体中文](../../hardware/示波器自检手册.md)

# Oscilloscope Practical Self-Check Handbook: From Connecting the Probe to Reading the Waveform

The core role of an oscilloscope: to answer what the signal really looks like in the voltage–time domain—edge steepness, overshoot and ringing, power-supply ripple amplitude, and analog signal quality. Protocol frame parsing belongs to the logic analyzer and is not the oscilloscope's responsibility.

> **Core principle:** Every conclusion is valid only after ruling out errors in the measurement system itself. Suspect the measurement setup first, then the circuit under test.

## I. Instrument Setup Fundamentals

A setup error = the waveform is distorted from the source, and all subsequent judgments are based on false data.

### 1. Bandwidth

Definition: the frequency at which a sinusoidal signal's amplitude is attenuated to −3 dB; it is the upper frequency limit for faithful signal reproduction.

Selection baseline: for digital signals, start at 5× the fastest clock frequency to ensure capture of the 5th harmonic; a 40 MHz square wave should use at least 200 MHz bandwidth.

*This rule applies to typical square-wave/clock-like digital signals; for signals whose edges are already significantly rounded, it can be relaxed according to the actual frequency content.*

Accurate estimation method: check the device datasheet for the fastest rise time and calculate with fBW ≈ 0.35/tr, reserving a 2× margin.

*The 0.35 coefficient applies to Gaussian-response systems; some modern oscilloscopes have flat responses, with coefficients between 0.35 and 0.45—refer to the manufacturer's specifications.*

> **Key reminder:** Probe bandwidth must match the oscilloscope; insufficient probe bandwidth directly caps the entire measurement chain.

### 2. Sample Rate

Theoretical lower limit (Nyquist): more than 2× the highest signal frequency, applicable only to pure sine waves.

Engineering standard: real-time sample rate should be 4–5× the bandwidth (oversampling) to avoid high-frequency aliasing, missing narrow glitches, and misjudging edge levels.

Typical consequence: an insufficient sample rate can alias real high-frequency interference into nonexistent low-frequency waveforms, or miss occasional narrow pulses.

### 3. Trigger Modes

| Mode   | Core Behavior                                               | Applicable Scenarios                                         |
| :----- | :---------------------------------------------------------- | :----------------------------------------------------------- |
| Auto   | Forces refresh when no trigger condition is met             | Troubleshooting unknown signals, confirming signal presence, observing DC levels |
| Normal | Updates the waveform only when the trigger condition is met | Stable display of periodic signals, serial buses, low-repetition-rate signals |
| Single | Stops immediately after one trigger                         | Capturing power-up transients, transient faults, narrow-pulse interference |

> **Common misconception:** A jumping waveform ≠ a bad signal; most likely you should be using Normal but are using Auto. Failing to capture an occasional event ≠ it did not happen; most likely you should be using Single but are using Auto.

**Trigger types (not just edge triggering).** Edge triggering is the default, but when it is insufficient, know that there are three other common types:

- **Pulse-width trigger**: Set minimum/maximum pulse-width thresholds (e.g., 10 ns–1 μs) and capture only pulses falling within that range. Used to catch abnormal narrow glitches or abnormally wide pulses that edge triggering cannot catch.
- **Sequence trigger**: Detect multiple conditions in order, e.g., "first wait for a rising edge on channel A, then wait for a falling edge on channel B." Used to troubleshoot timing-coupling problems between multiple signals; it is a "commonly used but not complex" trigger capability—no need to wait until you need it to learn it.
- **Logic/protocol trigger**: Trigger on a specific address or data pattern on buses such as I²C, SPI, and UART. When oscilloscope bandwidth is high enough, it can serve as a coarse protocol-layer screening tool, but precise frame content is still left to the logic analyzer.

### 4. Coupling Modes

DC coupling: passes both DC and AC; must be used to judge DC levels and low-frequency components.

AC coupling: blocks the DC component and displays only the AC component; suitable for observing small ripple on a signal with a large offset. It has a low-frequency limit, and very-low-frequency signals will be attenuated.

> **Key reminder:** To confirm whether the power-supply DC level is acceptable, DC coupling must be used.

### 5. Vertical Resolution

The larger the range, the higher the noise floor. For small-signal measurements, with the signal not exceeding the screen, make the signal height occupy more than 1/3 of the screen.

> **Key reminder:** On some oscilloscopes, small ranges are digital zoom—they only magnify the display and do not improve actual ADC resolution; vertical accuracy is determined by the full-screen range and ADC bit depth.

**High-resolution mode and ADC bit depth.** An 8-bit ADC is standard on most entry-level/mid-range oscilloscopes; a 12-bit ADC raises the signal-to-noise ratio by about 24 dB at the quantization level, with a significantly lower noise floor at the same range. The essence of High Res mode is to average several adjacent samples and then compress the output, trading bandwidth for resolution—it reduces the effective sample rate and usable bandwidth and is not suitable for high-frequency signals, but is very useful for low-frequency small signals (such as power-supply ripple and sensor outputs).

> **Key reminder:** Before enabling High Res, first confirm that the averaged effective sample rate still meets your oversampling requirements for the current signal. For example, with an original 1 GS/s and 4-point averaging, the effective rate is 250 MS/s; under the 4–5× oversampling rule, the usable bandwidth drops to roughly the 50–60 MHz range. It is fine for low-frequency small signals, but for somewhat faster signals you will lose bandwidth without realizing it. It is worth enabling for ripple and low-speed small signals; turn it off for high-speed edges.

### 6. Input Impedance

| Setting | Characteristics                                              | Applicable Scenarios                                         |
| :------ | :----------------------------------------------------------- | :----------------------------------------------------------- |
| 1 MΩ    | High impedance, in parallel with a capacitance of a dozen pF or so, low loading effect | Routine passive-probe measurements; the default for more than 90% of scenarios |
| 50 Ω    | Pure resistive termination, transmission-line matching       | Direct coaxial connection, active probes, high-frequency precision measurements |

> **Key reminder:** The 50 Ω setting usually has a maximum input of only 5 V RMS; confirm the signal amplitude before switching. Impedance mismatch causes severe reflections, leading to amplitude and edge distortion.

## II. Three Things That Must Be Done Correctly Before Connecting Signals

If these three steps are wrong, all subsequent measurement data is invalid.

### 1. Probe Attenuation Ratio Alignment

Principle: a 10× probe attenuates the input by 10×, and the oscilloscope internally amplifies by 10× to restore it. A mismatch causes an order-of-magnitude error—not a precision issue.

Operation: after changing probes or channels, immediately confirm that the channel menu attenuation ratio matches the probe's physical setting.

**The essential difference between 1× and 10×:**

- **1×**: input capacitance 80–120 pF, bandwidth 6–10 MHz, strong loading effect; suitable for small-signal ripple.
- **10×**: input capacitance 10–15 pF, higher bandwidth, low loading effect; suitable for high-speed nodes, clocks, and switching nodes.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| DC reading within a reasonable error range versus a multimeter | Attenuation ratio setting is credible; continue              |
| Reading differs by a full order of magnitude                 | Check the attenuation ratio first; do not suspect the circuit |

### 2. Grounding Method

Hazards of a long ground lead: a 10–15 cm alligator-clip ground lead has a parasitic inductance of about 10 nH/cm, forming an LC resonance with the probe capacitance; fast edges excite spurious ringing, and the large loop area readily picks up radiated noise.

Standard operation: when measuring ripple, fast edges, crystals, and switching nodes, a ground spring must be used, connected to an adjacent GND pad nearby, with the distance between the probe tip and the spring end < 5 mm.

Note: oxidized pads or solder mask that has not been scraped off can cause a poor ground connection and completely distort the waveform.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| Ripple reading drops significantly after switching to the ground spring | The previous "ripple" was mainly ground pickup and resonance; use the spring result |
| No significant change after switching to the spring          | Ground is not the main cause; continue checking other settings or the circuit itself |

> **Key reminder:** Only for DC, low-frequency slow signals, and when no nearby ground is available may a long ground lead be used as a fallback; the result is for qualitative reference only and must not be written into a test report.

### 3. Probe Compensation

Purpose: match the capacitance characteristics of the 10× passive probe and the oscilloscope channel to ensure a consistent attenuation ratio across the full frequency band.

Operation: connect the probe to the panel PROBE COMP calibration terminal and adjust the compensation capacitor until the 1 kHz square wave has a flat top and steep edges.

Note: 1× probes have no compensation capacitor and require no adjustment; high-voltage differential probes also need recalibration after changing channels.

**The boundary of compensation:** Compensation only solves "probe-to-channel matching"; it does not solve whether the probe bandwidth is sufficient or whether the input capacitance pulls the circuit under test off. A good compensation only means the divider ratio is correct at the 1 kHz reference frequency; it does not mean the high-frequency band is trustworthy.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| Square wave has a flat top, steep edges, no overshoot, no rounding | Compensation is correct                                      |
| Overshoot + ringing on the rising edge                       | Overcompensation, or too-long ground lead; adjust compensation first, and if still abnormal, switch to the ground spring |
| Rounded/dipped top, slower edges                             | Undercompensation; adjust the compensation capacitor until the top is flat |

## III. Quick Bench Self-Check

When starting with a new board, first perform three basic verifications in order to quickly rule out low-level problems.

### 1. Power Rail Check

1. DC coupling, appropriate vertical range; confirm the DC voltage is within specification.
2. Switch to AC coupling, enable the 20 MHz bandwidth limit, and switch to the ground spring.
3. Compress the vertical range so that ripple occupies more than 1/3 of the screen.
4. Choose the measurement point across the output capacitor, not next to the inductor or at a random chip pin.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| DC is acceptable, and ripple is of the same order as the datasheet | Power rail is basically normal                               |
| Ripple exceeds specification and drops significantly after switching to the spring | Ground pickup noise dominates; judge by the spring result    |
| Ripple exceeds specification and does not change after switching to the spring | Rule out measurement factors, then investigate the power-supply design |

### 2. Clock / PWM Node Check

1. 10× probe + ground spring connected nearby.
2. Edge trigger, with the time base covering 5–10 complete periods.
3. Check three items: frequency, duty cycle, and edge quality.
4. Proactively perform a "frequency comparison before and after connecting the probe": record the frequency before connecting the probe (or after removing it) and compare it with the reading after connecting. This is an active verification, not something to check only after the waveform disappears.

Note: A 10× probe's 10–15 pF input capacitance can stop oscillation or shift the frequency when connected directly to a crystal pin. With a 1 MΩ input, a capacitance on the order of 13 pF, for circuits with source impedance from a few hundred ohms to a few kilohms, causes rise-time degradation an order of magnitude greater than that caused by the resistive component.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| Frequency and duty cycle meet expectations, edges have no rounding/ringing, and frequency is consistent before and after connecting the probe | This signal is normal                                        |
| Waveform disappears/frequency shifts when the probe is connected and recovers when removed | Probe loading is pulling the circuit off; use a high-impedance probe or measure the buffered output instead |
| Frequency is correct but amplitude is insufficient           | Check the chip's level requirements, load capacitance, and attenuation ratio setting |

### 3. Analog Sensor Output Check

1. Select a 1×/10× probe according to signal amplitude.
2. Use DC coupling to see the overall voltage range, and AC coupling to see the AC component.
3. Time base should cover at least 3–5 signal periods.

Focus on high-impedance nodes: a 1× probe's input capacitance of hundreds of pF can directly change the circuit's operating state.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| Amplitude, offset, and frequency meet specifications; no change when the probe is connected | Signal is normal                                             |
| Amplitude drops/edges slow down after connecting the probe and recover when removed | Probe loading affects the circuit; use a 10× probe or measure a low-impedance node instead |

## IV. Standard Measurement Workflows

### Workflow 1: Power-Supply Ripple Measurement (the Most Easily Mis-measured Scenario)

1. Enable the 20 MHz bandwidth limit. When the datasheet requires higher bandwidth, adjust according to the specification, e.g., 80 MHz or 200 MHz.
2. Switch to AC coupling and compress the vertical range until ripple occupies more than 1/3 of the screen.
3. Replace with the ground spring and connect it nearby to the negative terminal of the output capacitor.
4. Fix the measurement point across the output capacitor.
5. Read the peak-to-peak value and compare it with the datasheet.

**Four-layer ripple out-of-spec troubleshooting method (in order; rule out one layer before moving to the next):**

| Layer   | Operation Variable                                     | Reading Change        | Conclusion                                                   |
| :------ | :----------------------------------------------------- | :-------------------- | :----------------------------------------------------------- |
| Layer 1 | Replace long ground lead with ground spring            | Drops significantly   | The previous "ripple" was mainly ground pickup               |
| Layer 2 | Disable the 20 MHz bandwidth limit                     | Rises noticeably      | High-frequency noise is included; choose according to specification requirements |
| Layer 3 | Switch between 1×/10× probes                           | Noticeable change     | Probe bandwidth/input capacitance affects the result         |
| Layer 4 | Compress range until ripple occupies 1/3 of the screen | More accurate reading | The previous range was too large, and the noise floor drowned out the real ripple |

If it is still out of specification after all four layers are ruled out, then judge it to be a power-supply problem itself.

### Workflow 2: Clock and Crystal Measurement (a High-Incidence Scenario for Probe Loading Effects)

1. Prefer a 10× probe; if only a 1× probe is available, measure the buffered output instead—never poke the crystal pin directly.
2. Connect the ground spring nearby to a GND pad next to the crystal.
3. Edge trigger, with the time base covering 5–10 periods, and the vertical range making the waveform occupy more than 1/2 of the screen.
4. Check three items: frequency accuracy, whether amplitude meets specification, and oscillation stability.
5. Compare the frequency change before and after connecting the probe to confirm the probe is not pulling the circuit off.

| Symptom                                                      | Judgment and Next Step                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| Frequency and amplitude acceptable; no obvious shift when the probe is connected | Measurement result is credible                               |
| Waveform disappears/frequency shifts when the probe is connected and recovers when removed | Probe loading is too heavy; use a high-impedance probe or measure a buffered node instead |
| Frequency is correct but amplitude is insufficient           | Check the chip input requirements, load capacitance, and attenuation ratio setting |

### Workflow 3: Current Measurement (Commonly Used in Embedded Debugging but Often Overlooked)

There are two paths for measuring current with an oscilloscope; choosing the wrong one introduces series voltage drop or insufficient bandwidth.

**Path A: Current probe (non-contact).** Clamp the wire and convert current into a voltage via the Hall effect or a current transformer for input to the oscilloscope, without breaking the circuit. Suitable for motor phase current, power-input inrush current, and load transients.

Notes: Confirm that the probe range covers the peak current under test; exceeding the range may burn the probe or cause clipping distortion. High-frequency current requires a high-bandwidth current probe; DC/low-frequency can use a lower-bandwidth one.

**Path B: Shunt resistor (contact).** Insert a resistor of known value in series in the current path, measure the voltage drop across it with the oscilloscope, and convert to current using Ohm's law. Suitable for small currents or scenarios where a sampling resistor already exists on the PCB.

Notes: The shunt resistor value must be small enough not to significantly affect circuit operation, and its power rating must cover the I²R loss; the measurement return path must not share or couple with the AC signal path, otherwise the AC signal will introduce noise into the measurement. For high-side shunt measurements, prefer a differential probe or an isolated current probe; the ground clip of an ordinary single-ended probe must not be connected directly to a non-ground-referenced node.

**Common prerequisite:** Before current measurement, confirm that the maximum current, maximum voltage, and bandwidth ratings of the probe/shunt resistor are all within the measured scenario. When measuring power-input inrush current, use Single trigger + a sufficiently long time base to cover the power-up instant.

## V. Auxiliary Analysis: The Applicable Boundaries of FFT

An oscilloscope's FFT function is not a substitute for a spectrum analyzer, but in embedded debugging it can quickly answer "which frequency band this noise mainly falls in."

**Resolution:** FFT resolution = sample rate / number of FFT points (fs/N). To see finer spectral spacing, either increase the number of points or lower the sample rate—**but before lowering the sample rate, first use bandwidth limiting or an external low-pass filter to block components above the new Nyquist frequency**, otherwise aliasing will fold high-frequency noise into the low-frequency band you want to observe.

**Operation order:** First adjust the time-domain waveform (vertical range, time base, stable triggering), then enable FFT. A faster time base gives a larger displayed frequency range; but too fast a time base may reduce frequency resolution.

**Typical embedded uses:** Use FFT on power-supply ripple to see low-frequency components; use FFT on clock jitter to see sidebands and spurs.

> **Key reminder:** FFT has limited ability to capture occasional short events—standard FFT requires computation time and may miss rare transient anomalies. **FFT is a post-event coarse spectral inspection tool, not the first-capture method for occasional events.** For occasional events, prioritize time-domain Single triggering, with FFT as a post-event coarse spectral check.

## VI. Floating Measurement Safety Red Lines

The BNC shell of an ordinary benchtop oscilloscope is connected to earth ground through the power cord, and the probe ground clip = earth ground. Connecting directly to a non-isolated mains floating point will cause a short circuit, burn the board, burn the probe, and even create a shock hazard.

**Absolutely prohibited items (no exceptions):**

- Do not cut the oscilloscope power cord's ground wire to achieve "floating"; the metal chassis will carry dangerous voltage.
- Do not use a three-to-two prong adapter (fake grounding) to achieve floating measurement.
- Do not use an ordinary passive probe to directly measure AC 220 V mains or non-isolated floating signals.

**Compliant measurement solutions:**

- **High-voltage differential probe**: Neither end is grounded, with high common-mode rejection ratio; the first choice for floating measurements. Pay attention to matching the CAT rating.
- **Battery-powered oscilloscope**: Naturally electrically isolated; confirm the floating voltage level and common-mode limits.
- **A−B pseudo-differential method**: Two single-ended probes measure two points separately, and the results are subtracted mathematically. Suitable only for rough observation; common-mode rejection is poor and it cannot replace a differential probe for precise measurement.

**Meaning and discrimination of CAT ratings.** Measurement categories defined by IEC 61010-2-030, measuring the instrument's ability to withstand transient overvoltages; higher CAT ratings have stricter requirements:

| Rating  | Applicable Scenarios                                         | Typical Nodes                                                |
| :------ | :----------------------------------------------------------- | :----------------------------------------------------------- |
| CAT II  | Directly connected to low-voltage mains utilization points (outlets, portable tools) | Inside equipment powered from wall outlets, adapter output side |
| CAT III | Connected to the building's distribution part                | Distribution boxes, fixed wiring, circuits after circuit breakers |

Discrimination rule: Do not use a CAT II probe to measure a CAT III scenario. A CAT III-rated probe may be used in a CAT II environment (if the documentation explicitly permits it); the reverse is not allowed.

> **Key reminder:** In addition to the CAT rating, also confirm that the probe's earth-referenced voltage rating covers the actual voltage of the node under test. A CAT III 300 V probe must not be used in a CAT III 600 V scenario.

**Preliminary coarse check:** Power the oscilloscope and the board under test separately without connecting signals, and use a multimeter's AC range to measure the voltage between the two grounds. A non-zero reading indicates a ground potential difference; do not connect the single-ended probe ground clip directly.

Note: A multimeter has limited frequency response and can only roughly check power-frequency ground potential differences; it cannot replace a differential probe for judging high-frequency ground loops. High-frequency ground loops require a differential probe or isolated measurement means to confirm.

## VII. Common Fault Quick-Reference Table

| Fault Symptom                                                | First Check (Measurement Side)                               | Then Check (Circuit Side)                                    |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Waveform jumping, unstable                                   | Whether trigger mode should be Normal; whether trigger source and trigger level are correct; whether grounding is reliable | Whether the signal is intermittent; whether the power supply is fluctuating |
| No waveform on screen, not updating                          | Whether trigger mode should be Auto; whether the trigger level is within the signal amplitude | Whether the signal actually exists                           |
| Cannot capture occasional narrow pulses                      | Whether trigger mode should be Single; whether pulse-width triggering is enabled (set min/max pulse-width thresholds) | Whether the fault actually occurs                            |
| Noise/ripple too large                                       | Whether a long ground lead is used; whether the attenuation ratio matches; whether the vertical range is too large | Whether power-supply ripple exceeds specification; whether the ground plane is complete |
| Reading differs by an order of magnitude                     | Whether the probe setting matches the channel attenuation ratio | Basically not a circuit problem                              |
| Square-wave overshoot/ringing                                | Whether probe compensation is correct; whether a long ground lead is used | Whether the circuit has impedance mismatch                   |
| Square-wave top rounded and dipped                           | Probe undercompensated; adjust the compensation capacitor    | Basically not a circuit problem                              |
| Waveform disappears/frequency shifts after connecting the probe | Probe input capacitance pulls the circuit off; use a 10× probe or measure a buffered node instead | Insufficient drive capability at high-impedance nodes        |
| High-frequency signal amplitude too small, with reflections  | Whether input impedance should be switched to 50 Ω; whether the transmission line is matched | Whether the circuit termination design is reasonable         |
| Small signal unclear, drowned by noise                       | Whether the vertical range is compressed so the signal occupies more than 1/3 of the screen; whether limited by an 8-bit ADC; whether High Res mode can be enabled (trading bandwidth for resolution) | —                                                            |
| Current measurement reading too small or distorted           | Whether the current probe/shunt resistor range is sufficient; whether the shunt resistor power is saturated; whether Single trigger was used to cover the inrush current peak | —                                                            |
| Tripping/burning equipment after measuring mains             | Whether the floating-measurement prohibitions were violated; whether the probe CAT rating covers the current scenario | Stop immediately and switch to a compliant solution          |

> **Final Reminder:** The instrument does not make judgments for you; it merely magnifies your setup deviations on the screen. Every measurement conclusion must be built on the premise that "the measurement system itself is correct."