
# Lab Report 3: Transistors as Switches

* Benjamin Lin
* Avis Chen

  02/17/2025

# Lab Summary
In this lab we were introduced to transistors and motors. Through the investigation of four similar circuits we determined that the gain of our transistor was not a fixed property. The transistor became fully saturated when the input to the base was 0.375mA, at which point the CE current plateaued. Additionally, a voltage drop was observed across the transistor (from collector to emitter), further supporting that it was not an ideal element. 

# Methods/Tests: 

_Objective: Learn to use Diodes, LEDs, and transistors in a basic circuit._

This lab will require the following equipment:
* 1 Digital Multimeter
* 1 DC Power Supply
* Resistors: 2.2Ω, 270Ω, 1kΩ
* 1 1kΩ trimmer potentiometer
* 1 LED (any type)
* 1 sliding switch (from the Sparkfun inventor’s kit)
* 1 electric motor (from the Sparkfun inventor's kit)
* 1 NTE 125 diode
* 1 TIP31C transistor

## Part 1: LED Driving Circuits
Notes (temporary):
* Voltage is constant for individual LEDs
* Voltage into Collector end of transistor should be small to remain in saturation region
* Voltage from B to E of transistor is spec to 0.7V
    * 4.3 mA 

### Step 1) Measure resistors

Begin the lab by measuring the actual resistance of all resistors that will be used. Record each value and verify that every resistor is within tolerance.

### Step 2) Build LED circuit

Assemble the circuit shown below in Figure 1 on the breadboard. 

![](https://github.com/AvisOfTheStars/BAE305-SP25-Lab3/blob/main/Lab%203%20Circuit%20Diagram%201%20LED%20Switch.png)

_Figure 1: Circuit diagram featuring an LED in series with a switch. Retrieved from Lab 3 Manual._

For both states of the switch, use the digital multimeter measure and record the voltage drop across each component and the current through the circuit. Since all elements are connected in series the current should be the same at all points.

Use Ohm's Law (V = IR) to calculate the current through the resistor. The calculated value should align with the measured value. The resistor must be used instead of the LED because the LED has a non-linear I-V curve that results in non-constant resistance.

For our purposes, the voltage drop measured across the LED in this step is the maximum voltage drop across the LED, also known as the forward voltage. 

### Step 3) Add transistor to LED circuit
Modify the circuit by adding a transistor as shown below in Figure 2.

![](https://github.com/AvisOfTheStars/BAE305-SP25-Lab3/blob/main/Lab%203%20Circuit%20Diagram%202%20LED%20Transistor%20Switch.png)

_Figure 2: Circuit diagram featuring a LED driven by a fixed current transistor. Retrieved from Lab 3 Manual._

Similar to the previous step, measure and record the voltages at each test point, the voltage drop across each element, and the current in each branch of the circuit. Verify the measured values by comparing the measured current to the current that would be expected from Ohm's Law. 

Note that the transistor should be saturated for this step of the lab. After recording all necessary values, experiment with the DCPS voltage to see what happens when the input current to the transistor is below saturation. The forward voltage of the transistor (base to emitter) should begin to linearly decrease while the current through the collector should immediately fall close to zero. 

### Step 4) Add potentiometer to LED and transistor Circuit

![](https://github.com/AvisOfTheStars/BAE305-SP25-Lab3/blob/main/Lab%203%20Circuit%20Diagram%203%20LED%20Transistor%20Potentiometer.png)

_Figure 3: Circuit diagram of an LED driven by a varied current transistor. Retrieved from Lab 3 Manual._

In the circuit diagram above, R3 is a controlled resistance potentiometer. Altering the resistance of R3 changes the characteristics of the circuit. 

Turn the potentiometer until the LED is barely illuminated. Record values for voltage, voltage drop, and current. Repeat these measurements with the LED just at full brightness and two evenly spaced points between dim and bright. 

## Part 2: Motor Driving Circuit

![](https://github.com/AvisOfTheStars/BAE305-SP25-Lab3/blob/main/Lab%203%20Circuit%20Diagram%204%20Motor%20Transistor%20Potentiometer.png)

_Figure 4: Controlling Motor Current and Speed using a Transistor. Retrieved from Lab 3 Manual._

### Step 1) Build motor circuit

Build the circuit listed above. This circuit will use a motor and a diode in place of an LED. Start with the motor at the slowest speed possible by tuning the potentiometer.

### Step 2) Measure voltages and currents

Similar to Part 1, we will take voltage readings at each of the points listed (T2, T3, T5, and T6) compared to ground. We will also record the R1, M1, and R2 components to measure voltage drop across our different components. Finally, we will record the current through the components and estimate the gain from our transistor.

### Step 3) Adjust speeds

We will repeat step 2 with four different motor speeds as follows: slow, midpoint 1, midpoint 2, and fast. Our midpoints are just a speed between our minimum and maximum motor speeds.

### Step 4) Calculate gain and fill in tables

Use the equation Gain $A = \frac{I_C}{I_B}$ to solve for gain. This will show how the motor current is controlled through varying the R2 current with the potentiometer.

# Results: 

## Section 1: LED Driving Circuits

_Table 1. Real Values of the Resistors as Measured with DMM_
| Resistor Nominal Value (Ω) | Measured Value (Ω) |
| :-----: | :-----: |
| 270 | 269.4 |
| 1000 | 985 |
| 2.2 | 2.3 |

_Table 2. Measurements in a Circuit With an LED Directly Connected to a Switch_
| Test Point | Voltage (Switch On, V) | Voltage (Switch Off, V) |
| ---- | :----: | :----: |
| T2 | 2.066 | 5.002 |
| T3 | 0.004 | 3.464 |
| Component | Voltage Across (Switch On, V) | Voltage Across (Switch Off, V) |
| R1 | 2.902 | 0.000 |
| LED1 | 2.059 | 0.057 |
| S1 | 0.005 | 3.476 |
|  | Current Through (Switch On, mA) | Current Through (Switch Off, mA) |
| LED 1 | 10.81 | 0.01 |

Calculated current:

$I_{R_1, On}$ = $\frac{V_{R_1}}{R_1}$ = $\frac{2.902V}{269.4Ω}$ = 10.77 mA (0.04 mA difference from measured)

$I_{R_1, Off}$ = 0


_Table 3. Measurements on a Circuit With an LED Connected Through a Transistor_
| Test Point | Voltage (Switch On, V) | Voltage (Switch Off, V) |
| :----: | :----: | :----: |
| T2 | 2.073 | 5.003 |
| T3 ($V_{CE}$) | 0.020 | 3.473 |
| T5 ($V_{BE}$) | 0.710 | 0.000 |
| T6 | 4.972 | 0.002 |
| Component | Voltage Across (Switch On, V) | Voltage Across (Switch Off, V) |
| R1 | 2.890 | 0.000 |
| LED1 | 2.056 | 0.191 |
| R2 | 4.225 | 0.000 |
| S1 | 0.000 | 4.539 |
|  | Current Through (Switch On, mA) | Current Through (Switch Off, mA) |
| LED 1 ($I_C$) | 10.65 | 0.01 |
| R2 ($I_B$) | 4.32 | 0.01 |

_Table 4. Controlling LED Current Using a Transistor_
| Test Point | Voltage (Dim LED, V) | Voltage (Midpoint 1, V) | Voltage (Midpoint 2, V) | Voltage (Bright LED, V) |
| :----: | :----: | :----: | :----: | :----: |
| T2 | 4.697 | 4.482 | 3.247 | 2.067 |
| T3 ($V_{CE}$) | 2.831 | 2.572 | 1.271 | 0.011 |
| T5 ($V_{BE}$) | 0.565 | 0.570 | 0.602 | 0.699 |
| T6 | 0.571 | 0.577 | 0.627 | 4.989 |
| Component | Voltage (Dim LED, V) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED, V) |
| R1 | 0.301 | 0.531 | 1.834 | 2.848 |
| LED1 | 1.859 | 1.898 | 1.990 | 2.054 |
| R2 | 0.005 | 0.008 | 0.025 | 4.222 |
| Measured | Current (Dim LED, mA) | Current (Midpoint 1, mA) | Current (Midpoint 2, mA) | Current (Bright LED, mA) |
| LED 1 ($I_C$) | 0.98 | 1.82 | 6.68 | 10.60 |
| R2 ($I_B$) | 0.0028 | 0.0087 | 0.0235 | 4.33 |
| Gain ($I_C / I_B$) | 350 | 209.2 | 284.3 | 2.448 |
| Calculated | Current (Dim LED, mA) | Current (Midpoint 1, mA) | Current (Midpoint 2, mA) | Current (Bright LED, mA) |
| LED 1 ($I_C$) | 1.117 | 1.971 | 6.808 | 10.572 |
| R2 ($I_B$) | 0.0051 | 0.0081 | 0.0254 | 4.286 |
| Gain ($I_C / I_B$) | 219.00 | 243.33 | 268.03 | 2.47 |

Example calculation for components: $I_{C}$ = $\frac{V_{R_1}}{R1}$ = $\frac{0.301}{269.4}$ 1.117mA

$I_{R_1, Off}$ = 0

These values were all measured with the DMM during Part 1, Step 2. _Note: R2 measured in microamps (reported in milliamps regardless) for all except when LED was at brightest because the value was too small._


## Section 2: Motor Driving Circuit


_Table 5. Controlling Motor Current and Speed Using a Transistor_
| Test Point | Voltage (Slow Motor, V) | Voltage (Midpoint 1, V) | Voltage (Midpoint 2, V) | Voltage (Fast Motor, V) |
| ---- | :----: | :----: | :----: | :----: |
| T2 | 4.642 | 4.529 | 4.312 | 4.276 |
| T3 ($V_{CE}$) | 3.188 | 0.572 | 0.442 | 0.131 |
| T5 ($V_{BE}$) | 0.669 | 0.706 | 0.702 | 0.729 |
| T6 | 0.925 | 1.120 | 1.133 | 2.443 |
| Component | Voltage (Slow Motor, V) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Fast Motor, V) |
| R1 | 0.174 | 0.251 | 0.251 | 0.261 |
| M1 | 1.597 | 3.671 | 3.973 | 4.396 |
| R2 | 0.262 | 0.398 | 0.387 | 1.757 |
| Calculated | Current (Slow Motor, mA) | Current (Midpoint 1, mA) | Current (Midpoint 2, mA) | Current (Fast Motor, mA) |
| M1 ($I_C$) | 75.65 | 109.13 | 109.13 | 113.478 |
| R2 ($I_B$) | 0.4041 | 0.3807 | 0.3929 | 1.7838 |
| Gain ($I_C / I_B$) | 187.206 | 286.66 | 277.76| 63.619 |

Select portions of data from Table 5 have been highlighted in the graphs below.

![](https://github.com/AvisOfTheStars/BAE305-SP25-Lab3/blob/main/Lab%203%20VB%20vs%20I.png)

_Figure 5: Transistor Base Voltage vs Current and Gain_


![](https://github.com/AvisOfTheStars/BAE305-SP25-Lab3/blob/main/Lab%203%20VB%20vs%20VCE.png)

_Figure 6: Transistor Base Voltage vs Collector-Emitter Voltage Drop_

# Discussion: 
## Discussion Question 1:
**How does the current through the LED compare between circuits 1 and 2?**

The current through the LED was very similar between the first and second circuit (10.81 vs 10.65 mA, a 1.5% difference). This indicates that--from the perspective of the LED--the properties of the circuit are comparable in function. This aligns with what we observed about the second circuit: the transistor was fully saturated and thus behaved as a short circuit from the C to E terminals. In effect, except for the small (0.020V) voltage drop across the transistor, the two circuits are the same.

## Discussion Question 2:
**The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?**

Our $V_{CE}$ for the second circuit was much smaller than the value listed in the transistor's specification sheet (0.020V vs 1.2V, ~193% difference). Despite numerically differing from the specification sheet, we were able to verify that our transistor was in the saturation region despite the low saturation voltage (as noted in the discussion above). 

The difference in magnitude likely comes from the difference in input current to the base. In the specification sheet the test condition for CE Saturation is listed as 375 mA, much larger that the 4.32 mA that we provided. On a percent basis, the difference ends up being approximately 195%, almost equivalent to the 193% difference in saturation voltage noted above. It is fair to assume that the slight difference in proportion lies in measuring or precision error and that the low comparative current is explanatory for the low comparative saturation voltage.


## Discussion Question 3: 
**What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED?**

As seen in Table 5, the voltage drop across the transistor when the motor was operating at its fastest was 0.131 Volts. This voltage is approximately 12 times greater than the voltage drop across the transistor for LED circuit at its brightest (0.011V, Table 4). However, the two circuits are not directly comparable. Though the circuit branches leading into the base of the transistor are equivalent, the resistor R1 preceding the motor/LED differed (2.2Ω vs 270 Ω). This could be due to a difference in power draw or current. Since the transistor was controlling a larger amount of current for the motor than the LED, it makes sense that the voltage drop would also be greater across the transistor due to internal inefficiencies. Any internal inefficiencies in resistance will lead to a greater voltage drop at higher currents.

## Discussion Question 4: 
**How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?**

From table 5, our motor current ($I_C$) was measured to be 113.6mA and our base current ($I_B$) was measured at 1.82mA at the fast setting. From table 4, our LED current ($I_C$) was measured to be 10.60mA while our base current ($I_B$) was 4.33mA. Comparing the two circuits, the motor draws 1,071% more current (10.7x) that of the LED. Assuming that the switch was barely meeting the current requirements for the LED, it can be assumed that the switch will be unable to support the motor directly. Instead, a transistor switch would be required to handle the over 10x higher current draw of the motor.

# Conclusion: 

In this lab, we looked at using transistors as switches and compared them to normal switches through behavior in LED and motor circuits. Through the different parts of the lab, we found that the gain and voltage drop through the transistor varies depending on the circuit it is implemented into and the current flow through our circuits. To identify behavior of the transistor, we looked at our voltage drop across the transistor $V_{CE}$ which seemed to vary based on the current running through the circuit. In the LED circuit, there was a small amount of current draw in comparison to the motor circuit. This was reflected with a small voltage drop of 0.011V across the transistor. When it was used in the motor circuit, it had a significantly higher voltage drop of 0.131V. This demonstrated that, while transistors can be used for higher current systems, they still include other inefficiencies.

In addition to understanding the transistor, we recognized the limits with our other components. We assumed that for high current systems like motors, a transistor is necessary to control the circuit because it can handle the higher currents, while a mechanical switch is less applicable. When analyzing our LED and motor circuits, we observed over a 10x current draw through the motor circuit which the mechanical switch would likely not be able to handle. Instead, we used our transistor which applied a large gain and allowed the motor to run at different fast and slow speeds.

Overall, the lab was useful in understanding the importance of implementing transistors into high current circuits and also understanding where they are comparable to other components like mechanical switches.

