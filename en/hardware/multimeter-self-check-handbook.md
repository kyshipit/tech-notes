**English** | [简体中文](../../hardware/万用表自检手册.md)

# Multimeter Practical Self-Check Handbook: From Preventing Meter Damage to In-Circuit Measurement Pitfalls

A multimeter answers the question: **at this node, under DC or low-frequency conditions, what are the voltage, current, resistance, continuity, and diode drop**? It gives you a single number, not a waveform—whether the DC voltage is accurate, whether the power rail is present, where the short is, whether a fuse is blown, and whether a diode's orientation is correct: it can answer these at a glance.

It **is not responsible** for judging what the signal "looks like." A power supply with a DC reading of 3.3 V may have 200 mV of ripple and tens of mV of high-frequency spikes superimposed on it; the multimeter will only show that average value. A 100 ns narrow glitch on a line will not be caught by the multimeter's continuity mode at all. **A multimeter tells you "whether it is there and whether it is correct"; an oscilloscope tells you "whether it is clean and whether it is stable."**

> **Core principle:** The most dangerous multimeter operation is not "measuring inaccurately"—it is **using the wrong range or jack and turning the measurement tool into a short-circuit tool**. Confirm the range and jack before connecting the probes; power off and discharge before measuring continuity and resistance.

## I. Instrument Setup Fundamentals

A multimeter's "setup error" does not manifest as waveform distortion the way it does on an oscilloscope. Instead, it manifests as **a reading that looks normal but is off by orders of magnitude**, or as **blowing a fuse the moment you touch the probe**.

### 1. Dial and Jack: The Number One Cause of Meter Damage

The two things on a multimeter front panel most likely to cause serious damage: **measuring voltage on the current range** and **leaving the red probe in the current jack and then measuring voltage next time**.

The internal resistance of the current range is extremely small (the shunt is typically on the order of 0.01 Ω to 1 Ω), designed so that current passes through with almost no obstruction. If you connect it in parallel across a power supply, it is equivalent to shorting the positive and negative terminals with a wire; the instantaneous short-circuit current will blow the fuse, and in severe cases directly damage the multimeter.

| Measurement Task                    | Range      | Red Probe Jack | Black Probe Jack | Connection                                                   |
| :---------------------------------- | :--------- | :------------- | :--------------- | :----------------------------------------------------------- |
| Voltage (V)                         | V⎓ / V~    | VΩ             | COM              | **Parallel** across the component or node                    |
| Resistance (Ω) / Continuity / Diode | Ω / 🔊 / →⊢ | VΩ             | COM              | **Power off**, across the component terminals                |
| Small current (μA/mA)               | μA / mA    | mA/μA          | COM              | **Series**, break the circuit, probes across the break       |
| Large current (10A)                 | A          | 10A            | COM              | **Series**, short-duration measurement, usually no more than 10 seconds |

The two most dangerous rows in this table are: **current range + parallel connection = short circuit**; **leaving the red probe in the current jack after measuring current = blowing the meter the next time you measure voltage**.

> **Key reminder:** **After measuring current, immediately plug the red probe back into the VΩ jack.** The next measurement is most likely voltage; leaving the probe in the current jack costs you a blown meter.

### 2. Range and "High First, Then Low"

When you do not know how large the measured value is, first select the **highest range** to test, and if the reading is small, step down range by range. If the range is too small, over-range (OL) itself does not necessarily damage the multimeter, but if you use too small a range on the current range, the fuse may blow before a reading appears.

Auto Range saves you from manually changing ranges, but **the auto range on the current range is still limited by the fuse rating**; do not assume that "auto" means you can measure anything casually. Typical ratings are: the mA/μA jack is protected by a 0.4–1 A fuse, and the 10 A jack by a 10–11 A fuse. The two have different protection capabilities, but neither means you can directly connect across a voltage on the current range.

### 3. Accuracy, Digits, and "Does the Last Digit Jump?"

A multimeter's accuracy is not as simple as "how many digits it displays." Common handheld meters are 3½ digits (about 2000 counts), while bench meters can reach 5½ or 6½ digits. The digit count determines **resolution**, not accuracy; two 4½-digit meters of different models may differ in accuracy by an order of magnitude.

What really matters in embedded debugging is:

- **Small-voltage measurement**: When measuring 1.2 V or 1.8 V power rails, a 3½-digit meter on the 2 V range typically has 1 mV resolution, which is sufficient; but if you need to see changes at the 10 mV level, you need a higher-digit meter or a smaller range.
- **Low-resistance measurement**: A 3½-digit meter on the 200 Ω range has 0.1 Ω resolution. When measuring a 0.5 Ω current-sense resistor or PCB trace resistance, **the probe and contact resistance alone are several hundred mΩ**, so the reading has very low credibility.

### 4. True RMS and "What Is It Actually Measuring?"

When measuring AC, most handheld multimeters display either **true RMS** or **average-responding** values. An average-responding meter assumes the input is a pure sine wave and converts using a fixed coefficient; once the waveform is not sinusoidal (PWM, square wave, signals with harmonics), the reading will deviate noticeably from the true RMS value.

The more critical limitation is **bandwidth**. The AC bandwidth of an ordinary multimeter is usually only tens of kHz to a few hundred kHz; high-frequency components far beyond the bandwidth are attenuated or ignored. Using a multimeter to measure the "RMS value" of a PWM signal containing high-frequency harmonics—the number you read **cannot be used as a basis for power or heating**.

> **Key reminder:** **A multimeter is credible for DC voltage, continuity, and diode drop; measuring AC "RMS" is credible only for low-frequency sine or near-sine signals.** Leave the "RMS" of switching nodes, PWM, and RF noise to an oscilloscope or a dedicated power meter.

### 5. Safety Category (CAT) and Embedded Scenarios

The CAT rating measures a multimeter's ability to withstand transient overvoltages. Much of embedded development involves low-voltage DC measurements, for which CAT II is usually sufficient; but if you are working with mains-powered equipment, the distribution side, or circuits not isolated from mains, **the CAT rating must cover the measurement environment**. Using a CAT II meter to measure a CAT III scenario, transient overvoltage may break down the meter's internal insulation and endanger the user.

> **Common misconception:** **"I only measure 3.3 V, so the multimeter's rating does not matter."** Measuring 3.3 V itself is fine, but if you put the probe into a non-isolated power board powered directly from mains, the probe and meter body are subjected to the entire system's potential relative to earth. **First confirm the voltage level of the node under test relative to earth, then confirm the meter's CAT rating.**

> **Key reminder:** The CAT rating must be considered together with the **earth-referenced voltage rating**. A CAT III 300 V meter or probe must not be used in a CAT III 600 V scenario; the actual safety limit is determined by the lower rating among the meter and the probes.

## II. Three Things to Do Before Connecting the Probes

### 1. Before Measuring Resistance, Continuity, or Diodes: Power Off, Discharge, Confirm No Parallel Paths

The multimeter's resistance and diode ranges **output a test voltage/current themselves**. If the circuit under test is still powered, this test signal will superimpose on the circuit voltage, causing incorrect readings at best and damaging the multimeter at worst.

The operation order is fixed:

1. **Power off.** Not "turn off the device"—break the power path, preferably remove the battery or disconnect the supply.
2. **Discharge.** Large capacitors may retain tens of volts; discharge by shorting the pins with a resistor or insulated wire before measuring.
3. **Confirm there is no parallel path.** When measuring a resistor in-circuit and the reading is low, it is most likely not that the resistor has become smaller, but that **there is another parallel loop nearby**. When measuring continuity and "the one that should be continuous is not, while the one that should be open beeps," check the parallel branch first; do not suspect the meter is broken first.

### 2. Before Measuring Current: Break the Circuit, Connect in Series

Current measurement requires the current to **flow through** the multimeter, so you must break an opening in the circuit and place the probes across the break. **Directly placing the probes across the two power supply terminals to "measure current" is equivalent to a short circuit.**

| Step | Action                                                       |
| :--- | :----------------------------------------------------------- |
| 1    | Power off; break a wire or solder joint in the circuit, leaving two break points |
| 2    | Select the current range; plug the red probe into the mA/μA or 10A jack |
| 3    | Connect the red probe to the supply-side break point and the black probe to the load-side break point (series) |
| 4    | Power on and read                                            |
| 5    | Power off; **plug the red probe back into the VΩ jack**      |

For large currents (>1 A), use the dedicated 10A jack when possible; a single measurement should usually not exceed 10 seconds, to avoid shunt heating affecting the reading or causing damage.

### 3. Before Measuring Voltage: Confirm the Reference Point, Watch for Ground Offset

The "COM" to which the multimeter's black probe is connected is the meter's reference ground, but **this reference ground is not necessarily the circuit's ground**. In non-isolated systems, RS-485 buses, and multi-board interconnect scenarios, there may be a potential difference between the "grounds" of two nodes.

Measuring a node's voltage with a multimeter gives you **the potential difference of that node relative to the point the black probe is connected to**, not the absolute voltage relative to "earth." If the black probe is connected to the wrong reference point, the reading may be completely meaningless.

> **Key reminder:** Before measuring voltage, first confirm whether the COM point the black probe is connected to is the "ground" you actually intend to use as the reference. In an uncertain system, first use the voltage range to measure the voltage between "signal ground" and "protective earth/chassis ground"; a non-zero reading indicates ground offset, and all subsequent single-point voltage readings must be understood with this premise.

## III. High-Frequency Scenarios in Embedded Debugging

### Scenario 1: Continuity Mode for Finding Shorts—When It "Cannot Pinpoint"

The continuity beeper sounds when resistance is below a certain threshold (commonly on the order of tens of ohms to a few hundred ohms). On a dense PCB, when two nets "should not be connected but beep" or "should be connected but do not beep," continuity mode can only tell you "whether there is a low-resistance path," not "where the low-resistance path is."

A more reliable approach: **use the resistance range (Ω) instead of continuity mode to locate shorts**, because the resistance range gives a specific value. A 0.3 Ω short and a 0.05 Ω trace both beep in continuity mode, but the resistance range can distinguish them. If the meter has a **relative (Δ/ZERO)** function, first short the probes together to zero out the probe and contact resistance, then measure; the reading will be closer to the true value.

> **Key reminder:** Continuity mode and diode mode often share the same dial position. **Continuity mode measures "whether it is connected"; diode mode measures "forward voltage drop"**—using continuity mode to judge diode orientation gives incomplete information.

### Scenario 2: In-Circuit Diode/MOS Body Diode Measurement—Readings Cannot Be Compared Directly to the Datasheet

In the **offline** state, diode mode measures forward voltage drop: silicon diodes are typically 0.5–0.8 V, Schottky lower, and reverse shows OL.

But when measuring in-circuit, **surrounding parallel resistors, capacitors, and other diodes will divert or bypass the test current**, and the reading may be noticeably low or high. The lower the resistance of the parallel path, the larger the proportion of test current that is bypassed, and the less reliable the diode-mode voltage reading. This is even more true for a MOSFET's body diode: a floating gate, parasitic capacitance charging and discharging, and surrounding parallel circuitry will all make the multimeter reading deviate from the body-diode drop in the datasheet. A multimeter can determine **orientation** (which side conducts and which side blocks), but in-circuit readings cannot be used to compare against the datasheet's voltage-drop value.

### Scenario 3: Measuring Low-Value Shunt Resistors—Two-Wire Error Can Exceed the Resistance Itself

When measuring 0.1 Ω or 0.5 Ω current-sense resistors, or PCB trace resistance, an ordinary two-wire multimeter **cannot directly give a credible reading**. The probe's own resistance plus contact resistance can total 0.5–1 Ω, far larger than the resistance under test. A 0.3 Ω resistor may read as 2 Ω or more.

**Four-wire (Kelvin) measurement** is required: one pair of wires supplies the test current, and another pair measures voltage specifically, removing lead resistance and contact resistance from the voltage-measurement loop. Bench multimeters usually have four-wire interfaces; if a handheld meter does not, at least use **relative zeroing** to subtract the probe resistance, but REL zeroing subtracts the contact resistance at the instant of zeroing, while contact resistance continuously changes with pressure and contact state. Zeroing can only remove the probe's own resistance; it cannot track dynamic contact resistance. Milliohm-level measurement still requires the four-wire method.

### Scenario 4: Measuring Power Supply "Ripple" with a Multimeter—Qualitative Only, Not Quantitative

On the DC voltage range, a multimeter displays **the average value after low-pass filtering**. High-frequency switching ripple, spikes, and ringing superimposed on the power supply are either filtered out by the multimeter or contribute only a tiny reading offset. **A "stable 3.30 V" read on a multimeter's DC range does not mean the power supply has no ripple problem.**

The multimeter's AC range can roughly show "whether there is an obvious AC component," but due to bandwidth limitations, it cannot measure the main body of high-frequency switching ripple. **Quantitative ripple measurement must use an oscilloscope**, following the oscilloscope guide's ground-spring, bandwidth-limit, and AC-coupling workflow. The multimeter's correct role in power-supply checking is: **confirm whether the DC level is correct and whether there is any obvious anomaly**, not judge whether ripple meets specification.

### Scenario 5: Measuring Current to Determine Power Consumption or Sleep Current

In embedded low-power debugging, connecting a multimeter in series in the supply loop to measure μA- or mA-level current is a common practice. Note:

- **Range switching briefly breaks the circuit.** If the device under test is sensitive to power loss, the brief interruption during range switching may cause the device to reset or lose state. Power up on the highest current range first, then step down. If sleep current and power-up current differ greatly, you can use a low-resistance path to complete power-up and mode switching, then switch to a high-resistance shunt to measure μA-level current after entering low-power mode, avoiding a power-up voltage drop that prevents the device from starting.
- **The multimeter's shunt introduces a voltage drop** (especially on the mA/μA ranges, where the shunt resistance is larger), which may make the actual supply voltage to the circuit under test lower than normal and the measured current lower. If the drop is significant, consider a dedicated current probe or a zero-burden ammeter.
- **Dynamic current** (such as the pulse current at the instant a wireless module transmits) cannot be captured as a peak by a multimeter; it displays some kind of average. Use an oscilloscope + current probe, or a shunt resistor + differential probe, to observe peak current.

## IV. Common Fault Quick-Reference Table

| Fault Symptom                                                | First Check (Operation/Range Side)                           | Then Check (Circuit/Component Side)                          |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Fuse blows instantly when measuring voltage                  | Whether the red probe is still in the current jack; whether the range is set to current | Whether the probes are directly connected across a low-impedance power source |
| Current reading always 0 or abnormal                         | Whether the fuse is blown; whether the probes are in the correct current jack | Whether the circuit is really broken (whether the series point is valid) |
| Resistance reading low and unstable                          | Whether probe and contact resistance are not zeroed; whether in-circuit measurement has parallel paths | Whether the resistor under test has actually degraded        |
| Continuity beeps when it should not / does not beep when it should | Whether the probes make good contact; whether the threshold is affected by contact resistance | Whether there is a parallel low-resistance path; whether the net is actually shorted |
| Diode mode reads the same in both directions                 | Whether measuring in-circuit with surrounding parallel components bypassing | Whether the diode/MOS body diode is shorted                  |
| Measuring 0.1–1 Ω reads several times too high               | Two-wire lead resistance not subtracted; unstable contact pressure | Four-wire method or a dedicated milliohmmeter is needed      |
| DC voltage reading normal, but device occasionally misbehaves | **Switch to an oscilloscope to check ripple and transients** | Power-supply ripple, load transients, ground bounce          |
| AC reading does not match expectations (non-sinusoidal signal) | Whether the meter is average-responding; whether the signal frequency exceeds the meter's bandwidth | Use an oscilloscope to see the real waveform and spectrum    |
| Same node measures different voltages on different "grounds" | Whether the black probe reference point is wrong; whether the system ground has offset | System grounding design, isolation barrier                   |
| Low-power device behaves abnormally when measuring current   | Whether the current-range shunt voltage drop is too large; whether range-switching interruption causes reset | Whether the supply voltage still meets requirements along the measurement path |

The row "Switch to an oscilloscope to check ripple and transients" needs an additional note: a multimeter's DC range displays the average value after low-pass filtering; it cannot see ripple and transients, and a normal reading does not mean the power supply is clean.

> **Final Reminder:** The multimeter is the most frequently used tool in embedded debugging, and also the easiest to "use incorrectly out of convenience."
> **Match the range and jack first, power off and discharge before measuring resistance/continuity, always connect in series for current, confirm the reference ground before measuring voltage, and do not expect the multimeter to give quantitative conclusions on low resistance and ripple**—only when these hold simultaneously is the reading worth discussing. A multimeter tells you "whether it is there and whether it is correct"; an oscilloscope tells you "whether it is clean and whether it is stable." The two cannot replace each other.