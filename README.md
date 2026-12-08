# AIC-LR---EXP-01


# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No        Name of the Apparatus        Range        Quantity
1.        Function Generator        3 MHz        1
2.        DSO        30 MHz        1
3.        Dual RPS        (0 – 30) V        1
4.        Op-Amp        µA741        1
5.        Bread Board                1
6.        Resistors        1K,10K        2
7.        Connecting wires and probes        As required        
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.        Inverting amplifier.
2.        Non-inverting amplifier.
3.        Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴        =         𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ

**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ

**Differential amplifier**
  Gain is 𝐴=        𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.        Select R1 as a constant value and choose a value of Rf.
2.        Connect the circuit as per as the circuit diagram.
3.        Apply the constant amplitude input voltage to the circuit.
4.        Measure the output voltage amplitude for different value of V1 from DSO.
5.        Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.        Practical gain & theoretical voltage should be approximately equal.
7.        Plot the graph of the input wave versus output wave for any one practical case.

** Differential amplifier:**
1.        Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.        Connect the circuit as per as the circuit diagram.
3.        Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.        Measure the output voltage using DSO.
5.        Calculate the theoretical Vo and compare it with practical Vo.
6.        Practical output & theoretical calculation should be approximately equal.
7.        Plot the graph of the input wave versus output wave for any one practical case.

**PIN DIAGRAM:**
<img width="1280" height="711" alt="6397b029-5d07-46b9-9554-cb148dda89d5" src="https://github.com/user-attachments/assets/7650e329-1b6b-4169-8a72-171c9b89e35e" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1280" height="579" alt="82183e0a-31ab-4848-bf48-bbbb8008ccc1" src="https://github.com/user-attachments/assets/0436157d-4499-4ff8-ac52-f1c3ea6a94ed" />


  **MODEL GRAPH:**
<img width="1280" height="717" alt="94510385-b6ea-43e4-8bce-4966d259505e" src="https://github.com/user-attachments/assets/d5c0898e-61eb-4a19-b5e4-50a67e9f4bf1" />


  **TABULATION:**
  <img width="1280" height="507" alt="32cb388d-facf-4206-b212-716cf15315a4" src="https://github.com/user-attachments/assets/25bb05c7-3bfa-4184-9046-f5f253b3432b" />

 **GRAPH:**
 <img width="960" height="1280" alt="51a6064c-1874-44ce-befb-cd83fd0697cc" src="https://github.com/user-attachments/assets/b6a25026-e661-4dec-a8a9-41370b34e98c" />
<img width="987" height="1280" alt="8a9698e3-8d9f-4165-aa43-abb7164ab4f5" src="https://github.com/user-attachments/assets/d7d21873-2f58-4c4a-91b0-63cb21d828b9" />


**MODEL CALCULATION:**
<img width="1280" height="868" alt="bd0d3983-4ce1-4d33-848c-fe783130c9a2" src="https://github.com/user-attachments/assets/f55042ec-4dfd-4316-b414-0f7e33d6a70e" />


**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1280" height="954" alt="5a90a2a7-9f07-4d8f-ade4-948fb3f0d1c1" src="https://github.com/user-attachments/assets/d8e43f72-407e-443f-94e1-433fdebed54b" />


  **MODEL GRAPH:**
<img width="1280" height="588" alt="f1a6c65e-1c73-4314-820e-7b344be39247" src="https://github.com/user-attachments/assets/cc8229eb-8a92-4cb7-a913-f7852efbd157" />


  **TABULATION:**
  <img width="1280" height="527" alt="fccd67aa-93ec-4600-9b40-84b1a375b7b2" src="https://github.com/user-attachments/assets/eeb183b8-186e-4684-ad70-9d11f269c122" />

**GRAPH:**
<img width="333" height="427" alt="Screenshot 2026-12-07 090711" src="https://github.com/user-attachments/assets/a6833998-f33f-4b79-a0cd-463780e2de0b" />
<img width="960" height="1280" alt="db55bd57-219e-462b-b995-6ed94387b227" src="https://github.com/user-attachments/assets/822ec6e9-ff85-479b-96f5-ef5dd2fb0180" />


  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1280" height="888" alt="d4493c32-7fe0-4589-b68e-c5222daa1fb1" src="https://github.com/user-attachments/assets/462f03a0-df10-479e-856a-a5289a5f38e7" />


  **MODEL GRAPH:**
<img width="1280" height="708" alt="479f2aa2-283b-4f0d-876b-b5d2accb1711" src="https://github.com/user-attachments/assets/f050c459-fd0d-4390-b2be-c9e32c563303" />


  **TABULATION:**
  <img width="1097" height="515" alt="26dfc882-0b32-482a-9f8b-2e09fa44ce6c" src="https://github.com/user-attachments/assets/ffac972f-5be4-4a50-bd48-4ccf832fcc35" />

  **GRAPH:**
  <img width="308" height="377" alt="Screenshot 2026-12-07 090637" src="https://github.com/user-attachments/assets/456e3a3e-efe8-493c-9428-9d7484d87a07" />
<img width="960" height="1280" alt="e439c4eb-5188-497c-999d-7e5014455caa" src="https://github.com/user-attachments/assets/78466587-5a8b-42b0-9f44-ffbb847c46b6" />



**LT-SPICE Tool:PROCEDURE:**
•        Double click on LT-Spice icon.
•        New schematic window open.
•        Pick and paste the required component from the library and draw the circuit diagram .
•        Complete the connection.
•        Save the file by giving file name.
•        Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•        Click on the run option ->simulation window opens->place the probe ->output graph is obtained.

  **LT SPICE**
  **CIRCUIT and Waveform**


**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.






