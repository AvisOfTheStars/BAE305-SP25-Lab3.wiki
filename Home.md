# Lab Report 1: Knowing Your Instruments

* Benjamin Lin
* Avis Chen

**02/03/2025**

# Lab Summary
The goal of this lab is to understand how to utilize several electronic testing instruments that will be used in future experiments. In this lab, we tested how closely the displayed/expected values of resistors, capacitors, the DC power supply, and the oscilloscope aligned with measurements by a digital multimeter. Values tended to align with the DMM measurement with some slight variance. 

# Methods/Tests:

## Instruments and components

**For this laboratory exercise you will need the following:**

•	A Digital Multimeter

•	A Function Generator

•	An Oscilloscope

•	A computer with access to the internet

•	Four different resistors (any value)

•	Four different capacitors (any value, at least one electrolytic)

•	A DC Power supply

•	A 10KΩ resistor

## How to use measuring instruments

_Note: The measurement directions are in depth for future referrals in later lab reports._

### DC Power Supply

**Variable Power:** To use the DC Power supply, there are multiple machine inputs to alter supplied power. Firstly, the variable voltage is the left black and red lead connectors. The voltage difference can be changed using the top dial. Secondly, the current supply limit can also be altered using the lower dial. Additionally, a switch on the back will toggle the voltage of Auxiliary 1 channel 1 between 3.3V and 5V. For the purpose of this lab, we will limit the current supplied to **0.250A or 250mA** for safety and protection of the system.

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/cf19d799ecf89a8121a54c27a166b28f16c92c49/IMG_4681.png)

_Image 1: Frontal controls and correct lead connections for variable power._

### Digital Multimeter (DMM)

**Resistance:** DMMs have multiple different uses. The first use for this lab will be to measure resistance of a resistor. To setup a DMM to measure resistance, the red and black cables should be attached to their matching ports on the DMM as shown below. Additionally, turn the dial to the &Omega; position, **NOT** the DCV position. Then attach the leads to both sides of the resistor (orientation does not matter).

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/9754234c12776f3baf79e857eec18ff060a9e0c4/IMG_4678.png)

_Image 2: Representation of DMM lead positions._

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/cf19d799ecf89a8121a54c27a166b28f16c92c49/IMG_4687.png)

_Image 3: Correct DMM lead setup to measure resistance._

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/c39d9d9092a16b03a772e64c0544b85deb8d936d/Measuring%20Resistance.png)

_Image 4: DMM measuring resistance circuit diagram_

**Capacitance:** To measure capacitance of a capacitor, the setup is almost identical to measuring resistance. The only difference is the dial should be turned to C instead of &Omega;. Note: The direction of leads does not matter for measuring polarized capacitors like electrolytic capacitors.

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/cf19d799ecf89a8121a54c27a166b28f16c92c49/IMG_4688.png)

_Image 5: Correct setup for measuring capacitance across a capacitor._

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/c39d9d9092a16b03a772e64c0544b85deb8d936d/Measuring%20Capacitance.png)

_Image 6: DMM measuring capacitance circuit diagram_

### Oscilloscope (OScope)

To measure voltage differential across a component, the OScope will be wired in parallel to the desired component while it is powered. The correct wiring is as follows. 

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/c39d9d9092a16b03a772e64c0544b85deb8d936d/IMG_4686.png)

_Image 7: Oscilloscope measuring voltage_

![](https://github.com/bean-lin/BAE305-SP25-Lab1/blob/c39d9d9092a16b03a772e64c0544b85deb8d936d/OScope%20Voltage.png)

_Image 8: Oscilloscope measuring voltage circuit diagram_

# Results: Data or outcome from the work. 

_Objective 1: Use the above-listed lab equipment to measure and verify equipment, component, and circuit values._

## **1)**
_Table 1. Expected and Measured Resistance_ 
| Color Code | Expected Resistance |  Maximum Value |  Minimum Value | Measured Resistance | In Range? |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------ |
| Yellow, Violet, Green, Gold | 4.700M&Omega; | 4.935M&Omega;  | 4.465M&Omega; | 4.758M&Omega; | Yes |
| Brown, Green, Black, Gold | 15&Omega; | 15.75&Omega; | 14.25&Omega; | 19.4&Omega; | No | 
| Brown, Gray, Brown, Gold | 180&Omega; | 189&Omega; | 171&Omega;  | 185.2&Omega; | Yes |
| Gray, Red, Red, Gold | 8.200k&Omega; | 8.610k&Omega; |7.790k&Omega; | 8.250k&Omega; | Yes |

Calculated the minimum and maximum values by using the following equations 

$$\Omega_{max} = \Omega \cdot (1+tolerance)$$ and $$\Omega_{min} = \Omega \cdot (1-tolerance)$$

## **2)**

### 2a
_Table 2. Expected and Measured Capacitance_ 
| Code  | Expected Capacitance |  Maximum Value |  Minimum Value |   Measured Capacitance | 
| ------------- | :-------------: | :-------------: | :-------------: | :-------------: |
| 22j | 22.0pF | 23.1pF | 20.9pF | 0.30nF |
| 105Z | 1.00uF | 0.8uF | 1.2uF | 1.19uF |
| 102 | 1.00nF | N/A | N/A | 1.30nF |
| 470uF | 470uF | 564uF | 376uF | 522uF |

Note: Minimum DMM measurement is 300pF

### 2b 

In our case, polarity did **NOT** impact the reading of the electrolytic capacitor because the DMM applies only a small voltage to measure capacitance. If the electrolytic capacitor were to (incorrectly) be inserted with reversed polarity into a circuit with a higher voltage potential instead, the capacitor would be liable to explode, damaging itself, other parts of the circuit, and any nearby people. 

## **3)**
_Table 3. Measured DCPS Voltage_ 
| Voltage | Minimum Current | Measured Voltage |
| ---- | :----: | :----: |
| 1.5V | 250mA | 1.484V - 1.521V |
| 7V | 250mA | 6.99V - 7.01V |
| 12V | 250mA | 11.98V - 12.01V |
| Aux 3.3VDC | N/A | 3.416V |
| AUX 5.0VDC | N/A | 5.214V |
| AUX 12VDC | N/A | 12.06V |

Note: Auxiliary ports use less than 0.1A, so current was not measured.

Voltage measurements from the DMM fluctuated rapidly without settling when measuring output from the non-auxiliary channel and have been notated as a range of values in Table 3 accordingly.

## **4)**
_Table 4. Comparison of Methods for Measuring Amplitude and Frequency_ 
| Measurement Method | Peak-to-Peak Amplitude (V) | Amplitude (V) | Frequency (kHz) |
| ---- | :----: | :----: | :----: |
| Counting Squares | $$4_{squares} \cdot 5V/_{square} = 20V$$ | 10 | $$F = \frac{1}{T} = \frac{1}{5_{squares}} \cdot 100\frac{us}{_{square}} * 10^{-6} \frac{\mu s}{s}) = 2.00khz$$  |
| Cursor | 20.4 | 10.2 | 2.07 (&Delta;t = 484&mu;s) |
| Measurement | 20.40 | 10.20 | 2.094 |
| Fluke DMM | -- | 7.16 | 2.09 |
| Fluke DMM Adjusted | $$7.16V \cdot 2 \sqrt{2} = 20.3V$$ | $$V = \frac{20.25V}{2} = 10.1V$$ | 2.09 |

While at first it may seem that the DMM measured a significantly different voltage than the oscilloscope, the two values are actually very similar. The apparent difference happens because the two instruments use a different basis for measuring voltage. The multimeter uses root mean square (RMS) voltage, while the oscilloscope measures peak-to-peak or peak-to-trough &Delta;V. To convert RMS to peak-to-peak voltage, the following equation was used.

$$\Delta V = V_{RMS} \cdot 2 \cdot \sqrt{2}$$

Similarly, the two instruments reported frequency in two different ways. When counting squares and using the cursor the oscilloscope provided a time period in &mu;s whereas the the multimeter reported a frequency kHz. To put the measurements in a common basis, the following equation was used to convert period to frequency. 

$$f = 1/T$$

# Discussion: 

**Discussion Question 1: Do the instruments (power supply, DMM) agree with each other? Why?**

As seen in Table 3, the power supply and DMM agree with each other. The trial with the largest difference, AUX 5V, had only a 4.28% difference in measurements. Since the difference between instruments was consistently less 5% over multiple trials, it can safely be concluded that they are in agreement. 

**Discussion Question 2: Do the instruments (oscilloscope, DMM) agree? Why?**

Similarly, the oscilloscope and the DMM agree with one another. Some conversion is required since the DMM measures in RMS voltage and the oscilloscope measures peak-to-trough or peak-to-peak amplitude, however once in a common base the two instruments align. 

The DMM introduces inaccuracy to measurements because the instrument has a resistance that it adds to the circuit. Though this resistance is controlled to mitigate the DMM's impact to a circuit (minimized when measuring in series and maximized when measuring in parallel), it cannot reach values of 0&Omega;s or infinite &Omega;s that would be required to make the device truly "invisible" to the circuit. In general, this means that the DMM will record values that are slightly less than their true value.

# Conclusion: 

This lab demonstrates several key tasks in utilizing electronic testing instruments, checking component values and tolerances, and understanding capabilities and limitations of the instruments and components. Our testing found that the resistors were generally in tolerance of their rated values. We also found that the instruments (DCPS, oscilloscope, and DMM) generally agreed with each other. There were slight variances depending on the measurement techniques that could be attributed to reading error or small discrepancies in overall circuit resistance due to the instruments. Overall, this lab provided useful hands-on experience to enable the group to complete future labs in more complex circuits.