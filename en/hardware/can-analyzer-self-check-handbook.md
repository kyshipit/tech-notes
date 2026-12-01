**English** | [简体中文](../../hardware/Can分析仪自检手册.md)

# CAN Analyzer Self-Check Handbook: From Physical Layer to Error Frame Localization

A CAN analyzer answers the question: **at what time, with what priority, and with what messages are nodes on the bus transmitting, and what health state is the bus currently in**? It reconstructs differential levels into frames, marks error frames, and tracks bus load and node error states—whether arbitration is normal, whether acknowledgments are missing, whether error counters are accumulating, and whether the load has saturated.

It **is not responsible** for judging whether the single-ended waveforms of CAN_H/CAN_L are clean or whether rising edges are degraded by termination resistors or stub reflections. Those problems belong to the oscilloscope, but the error frame types and occurrence patterns reported by the CAN analyzer are clues that guide the oscilloscope probe to the right location. For problems like "the physical layer looks normal, but communication fails intermittently," the root cause often lies in sampling point differences, TDC configuration, or ground offset—**the analyzer can see the protocol-layer effect, but the root cause is often at the coupling point between the physical layer and bit timing**.

> **Core principle:** Every error frame reported by a CAN analyzer is trustworthy only when five things are simultaneously correct: termination resistance, bit timing, sampling point, channel mapping, and the analyzer's own mode. **Rule out the physical layer and parameter consistency first, then suspect message logic and firmware.**

## I. Instrument Setup Fundamentals

The biggest difference between a CAN analyzer and a logic analyzer: a logic analyzer slices 0/1 according to a threshold, while a CAN analyzer judges dominant/recessive at each bit's sampling point according to **bit timing**, and then walks the frame structure according to the protocol state machine. If the bit timing parameters are wrong, the frames decoded by the analyzer may "look normal," but the error frame types and locations are all false.

### 1. The Three Bit-Timing Parameter Groups and the Sampling Point

A CAN bit time consists of several time quanta (TQ), divided into three segments: **Sync_Seg, Prop_Seg + Phase_Seg1 (collectively TSEG1), and Phase_Seg2 (TSEG2)**. The sampling point lies between TSEG1 and TSEG2 and is expressed as a percentage of the bit time.

| Parameter                        | Meaning                                                      | Symptom When Misconfigured                                   |
| :------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| BRP (Baud Rate Prescaler)        | Determines the duration of one TQ                            | Baud rate mismatch; the entire network cannot synchronize    |
| TSEG1                            | Sync_Seg + Prop_Seg + Phase_Seg1                             | Sampling point position shifts                               |
| TSEG2                            | Phase_Seg2                                                   | Sampling point position shifts; TSEG2 too small leaves insufficient SJW margin |
| SJW (Synchronization Jump Width) | Maximum number of TQs allowed for a single resynchronization adjustment | Under crystal deviation or long-line propagation delay, insufficient resynchronization capability causes occasional bit errors |

> **Key reminder:** **The same baud rate value does not mean bit timing is compatible.** Two nodes both configured for 500 kbps, but one with a 75% sampling point and the other with 90%, may experience sampling errors at marginal nodes under signal jitter, long lines, or temperature changes, manifesting as occasional CRC errors or bit errors. If a CAN analyzer is only filled with "baud rate" and not the sampling point, the decode result is credible only for scenarios where "parameters are completely identical."

**Common sampling point empirical values**: Traditional CAN has a fairly wide common range (about 70%–90%); CiA recommends 87.5%, and automotive manufacturers commonly use 70%–80%. The key is that **nodes within the same network should be as consistent as possible**, rather than pursuing some "standard value." For CAN FD with a 500 kbps arbitration phase and 2 Mbps data phase, the sampling point range recommended by ISO 11898 is around 75%–82%, but the specific value depends on network topology and transceiver delay. Do not rigidly apply "the common 80%"; base it on the actual requirements of the slowest node and the longest stub on the bus.

### 2. CAN FD Dual Baud Rate: Configure Arbitration Phase and Data Phase Separately

A CAN FD frame uses the **arbitration-phase baud rate** during the arbitration stage (compatible with Classical CAN, usually ≤1 Mbps) and switches to the **data-phase baud rate** after entering the data segment (up to 2/5/8 Mbps). The analyzer must have both configured correctly; filling in only one results in **the arbitration segment being normal while the data segment is decoded incorrectly**, with error frames concentrated in the data segment.

**TDC (Transmitter Delay Compensation), unique to CAN FD.** The bits sent by the controller pass through the transceiver to the bus and are read back through the transceiver to the controller, creating loop delay. The higher the data-phase baud rate, the larger the proportion of this delay in the bit time, and the bit read back by the controller may already be "misaligned," triggering a **bit error**. A typical signature of misconfigured TDC is: **error frames appear regularly at specific bit positions in the data segment (such as bit 24 or bit 28), rather than being randomly distributed**. If CAN FD error frames are seen repeatedly at fixed positions in the data segment on the analyzer, check the TDC and transceiver loop delay parameters first; do not suspect EMC or firmware first.

### 3. Listen Mode and Silent Mode

When a CAN analyzer is connected to the bus, its transceiver can be set to normal mode, silent (Silent/Listen-only) mode, or normal but receive-only.

| Mode                          | Transceiver Behavior                                         | Applicable Scenarios                                         | Risk                                                         |
| :---------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **Normal mode**               | Can transmit dominant bits, including ACK and error frames   | When a node needs to be simulated or active testing is required | The analyzer may "substitute" for a missing node and send ACK, masking the problem of "no receiver on the bus" |
| **Silent mode (Listen-only)** | Transmitter disabled; receives only and injects no dominant bits onto the bus | Pure monitoring; troubleshooting "who is transmitting and who is not ACKing" | If only one real node is transmitting on the bus, the silent analyzer **will not** provide ACK for it, and the message will be continuously retransmitted—this is precisely diagnostic evidence, not a fault |

> **Key reminder:** **When troubleshooting "a node's message has no responder (ACK error)," the analyzer must be in silent mode**; otherwise the analyzer itself will send ACK and mask the problem. If ACK errors appear in silent mode and disappear after switching back to normal mode, it indicates that the bus lacks a real receiving node, and the problem is not on the transmitting side.

### 4. Channel Mapping and the "Parallel Load" of the Termination Resistor

The CAN analyzer's own interface usually has an internal termination resistor (commonly 120 Ω, sometimes jumper-disabled). **After connecting the analyzer, the measured static resistance of the bus changes**: originally two 120 Ω resistors in parallel at both ends give 60 Ω; if the analyzer's internal 120 Ω is not disconnected, it is equivalent to adding another 120 Ω in parallel at some node, pulling the bus resistance down.

> **Key reminder:** **Before measuring the bus termination resistance, first confirm whether the analyzer's termination resistor is disconnected, or disconnect the analyzer from the bus before measuring.** Measuring around 40 Ω with the analyzer connected does not necessarily mean "there is an extra terminator"; it may simply be the analyzer's own 120 Ω in parallel.

## II. Three Things That Must Be Done Correctly Before Connecting to the Bus

### 1. Measure Termination Resistance with Power Off; Confirm It Is 60 Ω

A high-speed CAN bus has a 120 Ω termination resistor at each end; in parallel, the **static resistance is about 60 Ω**.

| Measurement      | Interpretation                                               | Next Step                                                    |
| :--------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| ≈60 Ω            | Both terminators present; basically normal                   | Continue                                                     |
| ≈120 Ω           | One terminator missing, or one end open                      | Check the 120 Ω at both end nodes/connectors                 |
| ≈40 Ω or lower   | One extra terminator, or multiple nodes with onboard 120 Ω enabled simultaneously | **First confirm the analyzer's termination resistor is disconnected or the analyzer has been disconnected from the bus**; if it returns to 60 Ω after disconnection, the problem is in the analyzer setup, not the nodes. Otherwise, disconnect nodes one by one and see which one restores 60 Ω |
| Near 0 Ω or open | CAN_H/CAN_L shorted or broken                                | Repair the harness first                                     |

**Measurement must be done with power off.** Measuring resistance with power on allows the transceiver's internal circuitry to interfere with the reading. Measure the resistance between CAN_H and CAN_L, not between either line and ground.

### 2. Power On and Check Single-Ended Voltages and Common Mode

CAN is a differential bus; **normal differential voltage does not mean normal common mode**.

| Bus State        | Typical CAN_H | Typical CAN_L | Differential |
| :--------------- | :------------ | :------------ | :----------- |
| Recessive (idle) | ≈2.5 V        | ≈2.5 V        | ≈0 V         |
| Dominant         | ≈3.5 V        | ≈1.5 V        | ≈2 V         |

If it deviates from this range, check **ground offset** first. ISO 11898-2 requires a common-mode range of −12 V to +12 V; however, transceivers that only meet the minimum requirements of this standard typically tolerate a node-to-node ground offset limited to about 8 V. Wider ranges up to ±12 V or even higher depend on the device; refer to the transceiver datasheet's common-mode range and ground-offset specifications. Two nodes may "see" different single-ended voltages, while the differential remains close to 2 V—**single-ended voltages shifted up or down overall while the differential is normal is a typical signature of ground offset**. A CAN analyzer only decodes the differential, so it may work perfectly, but the network's electromagnetic margin has already been consumed. With severe ground offset, the transceiver may enter an abnormal state or be damaged.

### 3. Confirm Analyzer Parameters Match the Actual Bus Parameters

| Must Verify                   | Why                                                          |
| :---------------------------- | :----------------------------------------------------------- |
| Arbitration-phase baud rate   | If wrong, not a single frame can be decoded, or a large number of error frames are decoded |
| Data-phase baud rate (CAN FD) | Applies only to the data segment; if wrong, the arbitration segment is normal but the data segment reports errors |
| Sampling point                | If the sampling point configured in the analyzer is inconsistent with the nodes on the bus, decode credibility at the "edge" decreases |
| Channel mapping (CAN_H/CAN_L) | If reversed, differential polarity flips, dominant/recessive is judged inverted, and the entire frame is wrong |
| Analyzer termination resistor | Whether disconnected affects resistance measurement and bus load |

If the actual bus parameters are unknown, prefer the analyzer's **baud rate detection / bit timing detection** function to measure directly, rather than trying values one by one.

## III. Error Frames: Classify First, Then Localize

The CAN protocol defines five types of error frames; a CAN analyzer can usually mark the type and location of occurrence.

| Error Type      | Meaning                                                      | Typical Root Cause                                           | What to Check First                                          |
| :-------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **Bit Error**   | The transmitting node reads back the bus and finds a bit inconsistent with what it transmitted | Bus conflict, interference, misconfigured TDC (CAN FD), sampling point misalignment | For CAN FD, check whether it regularly appears at a fixed position in the data segment; for Classical CAN, check for ID conflicts or interference |
| **Stuff Error** | Six consecutive identical levels detected, violating the bit-stuffing rule | Interference, clock deviation, bit timing mismatch           | Sampling point and SJW; TDC for CAN FD                       |
| **CRC Error**   | The CRC calculated by the receiver does not match the CRC in the frame | Bit flips caused by EMC interference; accumulated timing error from node clock drift | Physical-layer shielding/grounding; crystal accuracy of each node; sampling point consistency |
| **Form Error**  | Illegal levels in fixed-format fields (end of frame, interframe space, etc.) | Node controller fault, severe transient interference, baud rate mismatch | Confirm baud rate and sampling point first; if it persists, check node hardware |
| **ACK Error**   | The transmitting node does not detect a dominant bit in the ACK slot | No other normal receiving node on the bus; receiver transceiver fault; analyzer in silent mode with no real receiver | Confirm analyzer mode; check whether there is a second node on the bus that can ACK normally |

**The "regularity" of error frames is more important than their type.** Randomly distributed error frames point to EMC or intermittent contact; **regular occurrence at specific bit positions or in specific messages** points to bit timing, TDC, ID conflicts, or a problem with a specific fixed node. The value of a CAN analyzer lies in turning "occasional communication anomalies" into "evidence that can be counted and localized to frames and bits."

## IV. Standard Debugging Workflows

### Workflow 1: The Bus Is Completely Dead

1. **Measure CAN_H–CAN_L resistance with power off.** If it is not around 60 Ω, repair the termination or harness first; do not power up and fiddle with the analyzer.
2. **Power on and measure single-ended voltages.** Check whether CAN_H/CAN_L in the recessive state are both near 2.5 V; if the deviation is too large, check ground offset and transceiver supply first.
3. **Confirm analyzer channel mapping and termination resistor state.** Reversed CAN_H/CAN_L or an undisconnected analyzer 120 Ω will both create false appearances.
4. **Use the baud rate detection function to measure the actual baud rate**; do not rigidly fill in "it should be 500 k."
5. **Switch the analyzer to silent mode and see whether any frame is decoded.** If not a single frame appears, the problem is in the physical layer or baud rate; if frames can be decoded but are all error frames, proceed to Workflow 2.

### Workflow 2: Frequent Error Frames, but Physical-Layer Resistance and Voltage "Look Normal"

1. **Count error frame types and locations.** First distinguish whether they are concentrated in the arbitration segment or the data segment, and whether they are randomly distributed or at specific bit positions.
2. **Verify the sampling points of all nodes.** The same baud rate but different sampling points can produce occasional CRC/bit errors under jitter and long lines. Use the analyzer's bit timing detection function to compare actual sampling points.
3. **CAN FD-specific: verify TDC and transceiver loop delay.** If error frames regularly appear at fixed positions in the data segment, suspect TDC first.
4. **Check for ID conflicts.** If two nodes transmit the same ID, every conflict pushes up the error count, manifesting as continuous arbitration and error frames.
5. **Check ground offset and shield grounding.** If the differential is normal but the single-ended voltages are shifted overall, and error frames appear as load or grounding paths change, this points to a common-mode problem.
6. **Only after all the above are ruled out, check EMC.** Only when error frames are random and correlate with specific external events (switching loads, motor start/stop) should EMC be treated as the primary direction.

### Workflow 3: A Node Frequently Goes Bus-Off

The CAN controller maintains a Transmit Error Counter (TEC) and a Receive Error Counter (REC). **When TEC > 255, the node enters Bus-Off and stops transmitting.** Frequent Bus-Off does not mean "this node is too sensitive"; it means the error accumulation rate it detects exceeds the recovery rate.

1. **See whether TEC or REC is increasing.** Rapid TEC growth points to abnormal readback when the node transmits (bit error, ACK error, TDC); rapid REC growth points to problems in the frames it receives (CRC, stuff, form).
2. **Combine with error frame type and location.** Bit error during transmission → check the node's bit timing/TDC/transceiver loop delay; CRC error during reception → check the transmitter's clock accuracy and physical-layer interference.
3. **Understand the recovery condition; do not wait passively.** The exit condition for Bus-Off is detection of 128 consecutive occurrences of 11 recessive bits; after recovery, TEC is reset to 127, and the node first returns to Error-Passive, not directly to Error-Active. If a node repeatedly goes Bus-Off, the triggering condition persists, and simply "waiting for recovery" does not solve the problem.
4. **Do not mask it by "increasing retransmission count" or "masking error frames."** Bus-Off is a result; the root cause is in the physical layer or bit-timing layer.

## V. Common Fault Quick-Reference Table

| Fault Symptom                                                | First Check (Physical Layer/Parameter Side)                  | Then Check (Protocol/Node Side)                              |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| Not a single frame received                                  | Whether termination resistance is 60 Ω; whether CAN_H/CAN_L are reversed; whether the analyzer termination resistor is in parallel; whether baud rate is correct | Whether nodes are powered; whether transceivers are normal   |
| Frames can be received but many error frames, types random   | Shielding/grounding; ground offset; missing termination resistor causing reflections | EMC interference sources; whether the cable is twisted pair  |
| Error frames regularly appear at specific bits or in specific messages | **Whether sampling points are consistent; whether CAN FD TDC is misconfigured** | Whether there is an ID conflict; the bit timing of the node transmitting that message |
| Transmission only, no ACK (ACK Error), appears in silent mode and disappears in normal mode | Whether analyzer mode selection is correct                   | Whether the bus lacks a real receiving node; whether the receiver transceiver is faulty |
| Node frequently goes Bus-Off                                 | Which of TEC/REC is increasing; check transmit bit errors or receive CRC accordingly | The node's power supply, crystal, transceiver                |
| Resistance measures around 40 Ω                              | Whether the analyzer's own 120 Ω is not disconnected         | Whether any node's onboard termination is redundantly enabled |
| Single-ended voltages shifted overall but differential normal | **Ground offset**; ground potential difference between nodes | Whether isolated transceivers or a common ground are needed  |
| CAN FD arbitration segment normal, data segment errors       | Whether data-phase baud rate is correct; **TDC/loop delay**  | Whether the transceiver supports the target data rate        |
| Bus load persistently >70%–80%                               | Confirm whether the analyzer's load statistics include error frames/overload frames | Whether a node is abnormally flooding the bus; whether message periods are reasonable; whether frame loss causes retransmission |

> **Final Reminder:**
> A CAN analyzer tells you "what is happening on the bus," not "whether the waveform on this line is good."
> Before **termination resistance, single-ended voltage/common mode, bit timing and sampling point, analyzer mode, and CAN FD TDC and dual baud rate** are all correct, error frame statistics and decode results cannot be used directly to draw conclusions.
> The troubleshooting order is fixed: **physical-layer resistance and voltage → parameter consistency (baud rate, sampling point, TDC) → error frame types and patterns → message logic and node behavior**.
> The analyzer can count error frames for you and mark bit positions, but it cannot judge for you "whether this bit error is caused by TDC or EMC"—that step still requires a human to connect the clues from the physical layer and the protocol layer.