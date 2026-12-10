# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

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
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/bb64881d-4417-4566-a4d9-1b5539b36389" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/ab213ec7-cf3d-455d-9894-30ef6de81ac6" />


  **MODEL GRAPH:**

<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/0436fa8e-a2ee-4b47-bdc5-21fcb5d21f38" />

  **TABULATION:**
 <img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/7303bc96-0f50-452f-ac8d-ce4382f31a0a" />


**MODEL CALCULATION:**
<img width="1280" height="868" alt="image" src="https://github.com/user-attachments/assets/e6cc02b1-0da7-41dd-8f69-45d37b6f2cd0" />

**OUTPUT GRAPH:**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/259a8221-d5ba-455f-8973-3949cd4a5053" />


**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/e266feae-a284-4951-ac36-b7f4776423ea" />


  **MODEL GRAPH:**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/9e20c41b-b0a1-4f94-a430-240e68200dbf" />


  **TABULATION:**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/f0608ef5-ee28-47fa-a2bd-35d7eaedfbb1" />

**OUTPUT GRAPH:**

<img width="739" height="1600" alt="image" src="https://github.com/user-attachments/assets/35e8b1d6-ad79-4316-8a7a-b7924b86b05c" />


  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/34cf4e29-4f79-4ca2-9fb1-93a70666ff49" />


  **MODEL GRAPH:**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/08dc07b2-83f3-4f8f-b599-1c0e526cec23" />


  **TABULATION:**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/f6dbbf21-af67-4bbc-bd8e-4c5aeca3d054" />

**OUTPUT GRAPH:**
<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/ac8590be-0b00-4546-8010-ea092d63fd89" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  <img width="1275" height="1650" alt="image" src="https://github.com/user-attachments/assets/9aa622b6-0576-467a-9a88-bae391b7521b" />
<img width="1275" height="1650" alt="image" src="https://github.com/user-attachments/assets/50b35dfa-285d-4c96-aa4d-18d79e2d2e44" />
<img width="1275" height="1650" alt="image" src="https://github.com/user-attachments/assets/4474be16-6178-4613-a59f-77fb030d4127" />
<img width="1275" height="1650" alt="image" src="https://github.com/user-attachments/assets/57d37836-7e99-4580-a118-0c5dd27bf90e" />
<img width="1275" height="1650" alt="image" src="https://github.com/user-attachments/assets/131905c8-c6ae-4fdc-a483-000b7d8e7144" />
<img width="720" height="966" alt="image" src="https://github.com/user-attachments/assets/3343f2a5-3f9a-4494-bdd9-774aa72d9bfd" />



**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






