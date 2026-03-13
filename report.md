# Technical Report: MQ135 Air Quality Sensor

## 1. Introduction
The MQ135 is a versatile gas sensor designed to monitor air quality by detecting a range of atmospheric pollutants. It is specifically sensitive to Ammonia ($NH_3$), Benzene, Sulfur, and $CO_2$, as well as general smoke.

As a Metal Oxide Semiconductor (MOS) sensor, it is widely used in both industrial environments and DIY electronics due to its low cost and high sensitivity. It is an ideal component for projects requiring real-time air quality tracking or hazard detection.

![Sensor](sensorpic2.jpeg)

---

## 2. Theory of Operation
The sensor functions based on the changing conductivity of a semiconductor material when exposed to specific gases. 

* **Sensing Element:** The core of the device is a sensing layer made of Tin Dioxide ($SnO_2$).
* **Heating Process:** An internal heater must reach a specific temperature to provide the thermal energy required for gas molecules to interact with the $SnO_2$ surface.
* **Oxygen Interaction:** In clean air, oxygen is adsorbed on the sensor surface, creating a high-resistance barrier. 
* **Detection:** When harmful gases encounter the heated element, they react with the adsorbed oxygen, releasing electrons back into the semiconductor.
* **Electrical Output:** This release of electrons lowers the resistance of the sensor. This change is measured via the output pins.

### Output Mechanisms
1.  **Analog Output (AO):** Provides a varying voltage level that correlates to the concentration of gas in the air.
2.  **Digital Output (DO):** A simple high/low signal triggered when gas levels exceed a threshold (adjustable via the onboard potentiometer).

![Working](sensorpic1.jpeg)
---

## 3. The Math: Freundlich Adsorption Isotherm
The MQ135’s sensitivity is governed by the **Freundlich Adsorption Isotherm**, which describes how gas molecules (adsorbate) adhere to the solid $SnO_2$ surface (adsorbent).

The relationship is expressed as:
$$\frac{x}{m} = K P^{1/n}$$

Where:
* **$x$**: Mass of the gas adsorbed.
* **$m$**: Mass of the adsorbent ($SnO_2$).
* **$P$**: Equilibrium pressure or concentration of the gas.
* **$K$ and $n$**: Constants specific to the gas type and ambient temperature.

On a log-log scale (as seen in the datasheet), this power-law relationship appears as a straight line, allowing for easier calculation of gas concentrations.

---

## 4. Calibration and Sensitivity
To get meaningful Parts Per Million (PPM) data, the sensor must be calibrated against a known baseline.

* **Pre-heating:** New sensors require a "burn-in" period of 24–48 hours to stabilize the sensing element.
* **$R_o$ Determination:** The resistance in "fresh air" ($R_o$) must be measured first. This acts as the zero-point for all future calculations.
* **PPM Formula:** Using constants $a$ and $b$ derived from the datasheet's characteristic curves, PPM is calculated as:
    $$\text{PPM} = a \times \left( \frac{R_s}{R_o} \right)^b$$

Because the sensor is sensitive to multiple gases, different $a$ and $b$ constants must be used in the software to distinguish between pollutants like $CO_2$ and Ammonia.

---

## 5. Conclusion
The MQ135 is a reliable workhorse for identifying environmental trends and the presence of harmful pollutants. While it is highly effective at detecting air quality shifts, its non-selective nature means it is best suited for general monitoring rather than pinpointing exact concentrations of a single gas without specialized software compensation or additional sensors.