# AIC-LR---EXP-01

# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**Name:** Sivacharan S  |  **Register No.:** 212225060267  |  **Course:** 19EC537 – Analog Integrated Circuits

## AIM
To design, implement and simulate an inverting, non-inverting and differential amplifier.

## APPARATUS and SOFTWARE REQUIRED
| S.No | Name of the Apparatus | Range | Quantity |
|---|---|---|---|
| 1 | Function Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0–30) V | 1 |
| 4 | Op-Amp | µA741 | 1 |
| 5 | Bread Board | – | 1 |
| 6 | Resistors | 1K, 10K | 2 |
| 7 | Connecting wires and probes | As required | – |
| 8 | LT SPICE software | – | – |

## THEORY
An op-amp in open-loop configuration has very few applications because of its enormous open-loop gain. Controlled gain can be achieved by taking a part of the output signal back to the input with the help of feedback. This is called closed-loop configuration. The three basic types of closed-loop amplifier configuration are:
1. Inverting amplifier
2. Non-inverting amplifier
3. Differential amplifier

All the configurations can be operated with either AC or DC input.

**INVERTING AMPLIFIER:** This is the most widely used op-amp circuit. The output voltage Vo is fed back to the inverting input terminal through the Rf – R1 network. The negative sign in the gain indicates a phase shift of 180°. The closed-loop voltage gain is Avcl = −Rf / R1.

**NON-INVERTING AMPLIFIER:** If the signal is applied to the non-inverting input terminal of the op-amp, the circuit is called a non-inverting amplifier. The output is fed back to the inverting input terminal. There is no phase shift between input and output. The closed-loop voltage gain is Acl = 1 + (Rf / R1).

**DIFFERENTIAL AMPLIFIER:** A circuit that amplifies the difference between two input signals is called a differential amplifier. It is useful in instrumentation amplifiers. If the two input signals are the same, the output should be zero. A differential amplifier with a single op-amp has the same gain as an inverting amplifier: A = Vo / (V2 − V1) = −Rf / R1.

## DESIGN
**Inverting amplifier:** Gain A = −Rf/R1. Take A = 10, so Rf = 10 R1. Choose R1 = 1 kΩ, Rf = 10 kΩ.

**Non-inverting amplifier:** Gain A = 1 + Rf/R1. Take A = 2, so Rf = R1. Choose Rf = 10 kΩ, R1 = 10 kΩ.

**Differential amplifier:** Gain A = Vo/(V1 − V2) = −Rf/R1. Take A = 10, so Rf = 10 R1. Choose R1 = 1 kΩ, Rf = 10 kΩ.

## PROCEDURE
**Inverting and non-inverting amplifier:**
1. Select R1 as a constant value and choose a value of Rf.
2. Connect the circuit as per the circuit diagram.
3. Apply a constant amplitude input voltage to the circuit.
4. Measure the output voltage amplitude for different values of V1 from the DSO.
5. Calculate the practical output voltage for different values of V1 and compare it with the theoretical output.
6. The practical gain and theoretical gain should be approximately equal.
7. Plot the graph of input wave versus output wave for any one practical case.

**Differential amplifier:**
1. Select the values of R1, R2, R3 and Rf such that R1 = R2 and R3 = Rf.
2. Connect the circuit as per the circuit diagram.
3. Provide a constant input voltage Vin1 to the non-inverting terminal of the op-amp through R1 and a constant input voltage Vin2 to the inverting terminal through R2.
4. Measure the output voltage using the DSO.
5. Calculate the theoretical Vo and compare it with the practical Vo.
6. The practical output and theoretical calculation should be approximately equal.
7. Plot the graph of input wave versus output wave for any one practical case.

**LT-Spice procedure:**
- Double click on the LT-Spice icon.
- A new schematic window opens.
- Pick and place the required components from the library and draw the circuit diagram.
- Complete the connections.
- Save the file by giving a file name.
- Click Run → Edit Simulation Command → select the analysis type → enter the amplitude, time delay and stop time values.
- Click Run → the simulation window opens → place the probe → the output graph is obtained.

---

# LAB RECORD PAGES

## AIM, APPARATUS AND DESIGN
![Aim, apparatus and design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/01_aim_apparatus_design.jpg)

![Differential amplifier design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/02_design_differential-amplifier.jpg)

## PIN DIAGRAM AND CIRCUIT DIAGRAMS
![Pin diagram, inverting and non-inverting circuits](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/03_pin-diagram_inverting_noninverting-circuits.jpg)

![Differential amplifier circuit and model graphs](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/04_differential-circuit_model-graphs.jpg)

## TABULATION
![Tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/05_tabulation.jpg)

## MODEL CALCULATION
![Calculations](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/06_calculations.jpg)

## GRAPHS
![Inverting amplifier graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/07_graph_inverting-amplifier.jpg)

![Non-inverting amplifier graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/08_graph_non-inverting-amplifier.jpg)

![Differential amplifier graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/09_graph_differential-amplifier.jpg)

## LT SPICE – CIRCUIT AND WAVEFORM
![LTspice output 1](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/10_ltspice-output_1.jpg)

![LTspice output 2](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/11_ltspice-output_2.jpg)

![LTspice output 3](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/12_ltspice-output_3.jpg)

## RESULT
![Result](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-01/main/13_result.jpg)

Thus the inverting, non-inverting and differential amplifiers were designed and their performance was successfully tested using op-amp IC 741 and LT SPICE.
