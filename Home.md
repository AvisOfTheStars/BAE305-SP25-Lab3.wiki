# Lab Report 3: Transistors as Switches

* Benjamin Lin
* Avis Chen

  02/17/2025

# Lab Summary


# Methods/Tests: 

This lab will require the following equipment:
* 1 Digital Multimeter
* 1 DC Power Supply
* Resistors: 2.2Ω, 270Ω, 1kΩ
* 1 LED (any type)
* 1 sliding switch (from the Sparkfun inventor’s kit)
* 1 electric motor (from the Sparkfun inventor's kit)
* 1 NTE 125 diode
* 1 1kΩ trimmer potentiometer
* 1 TIP31C transistor

### Part 1: LED Driving Circuits


Notes:
* Voltage is constant for individual LEDs
* Voltage into Collector end of transistor should be small to remain in saturation region

### Part 2: Motor Driving Circuit


# Results: 

## Section 1: LED Driving Circuits
**Objective 1: **

_Table 1. Real Values of the Resistors_
| Resistor Nominal Value (&Omega;) | Measured Value (&Omega;) |
| :-----: | :-----: |
| 270 | 269.4 |
| 1000 | 985 |
| 2.2 | 2.3 |


_Table 2. Measurements in a Circuit With an LED Directly Connected to a Switch_
| Test Point | Voltage (Switch On, V) | Voltage (Switch Off, V) |
| ---- | :----: | :----: |
| T2 | 2.066 | 5.002 |
| T3 | 0.004 | 3.464 |
|  |  |  |
| Component | Voltage Across (Switch On, V) | Voltage Across (Switch Off, V) |
| R1 | 2.902 | 0.000 |
| LED1 | 2.059 | 0.057 |
| S1 | 0.005 | 3.476 |
|  | Current Through (Switch On, mA) | Current Through (Switch Off, mA) |
| LED 1 | 10.81 | 0.01 |



_Table 3. Measurements on a Circuit With an LED Connected Through a Transistor_
| Test Point | Voltage (Switch On, V) | Voltage (Switch Off, V) |
| ---- | :----: | :----: |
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
| Test Point | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
| ---- | :----: | :----: | :----: | :----: |
| T2 |  |  |  |  |
| T3 ($V_{CE}$) |  |  |  |  |
| T5 ($V_{BE}$) |  |  |  |  |
| T6 |  |  |  |  |
| Component | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
| R1 |  |  |  |  |
| LED1 |  |  |  |  |
| R2 |  |  |  |  |
|  | Current (Dim LED) | Current (Midpoint 1) | Current (Midpoint 2) | Current (Bright LED) |
| LED 1 ($I_C$) |  |  |  |  |
| R2 ($I_B$) |  |  |  |  |
| Gain ($I_C / I_B$) |  |  |  |  |

## Section 2: Motor Driving Circuit**



# Discussion: 


# Conclusion: 

