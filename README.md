# Instrumentation Amplifier for Sensor Signal Conditioning

![Multisim](https://img.shields.io/badge/Simulation-NI%20Multisim-blue)
![Domain](https://img.shields.io/badge/Domain-Analog%20Electronics-orange)
![Status](https://img.shields.io/badge/Status-Simulation%20Completed-brightgreen)

## Overview

This project implements a three-op-amp instrumentation amplifier using TL081 operational amplifiers in NI Multisim. The circuit is designed to amplify weak differential sensor signals while rejecting common-mode interference. The design was successfully simulated and its operation verified.

## Objectives

- Design a three-op-amp instrumentation amplifier with adjustable differential gain.
- Amplify millivolt-level differential signals.
- Understand common-mode rejection and resistor matching.
- Verify circuit operation through simulation and theoretical analysis.

## Circuit Architecture

The circuit consists of two input-stage non-inverting amplifiers followed by a differential amplifier. The input stage provides high input impedance and adjustable gain, while the differential stage subtracts the amplified signals and ideally rejects common-mode voltage.

![Multisim circuit schematic](images/circuit_schematic.png)

## Design Specifications

| Parameter | Design value |
|---|---:|
| Operational amplifier | TL081 |
| Supply voltage | ±15 V |
| Matched resistors | 10 kΩ |
| Gain-setting resistor | 2 kΩ |
| Nominal differential gain | 11 V/V |
| Nominal gain in decibels | 20.83 dB |
| Nominal differential-stage gain | 1 V/V |
| Simulation platform | NI Multisim |

## Components Used

| Component | Value / Model | Quantity |
|---|---|---:|
| Operational amplifier | TL081 | 3 |
| Resistor | 10 kΩ | 6 |
| Gain resistor | 2 kΩ | 1 |
| DC supply | 15 V | 2 |
| Input voltage source | DC / AC | 2 |
| Ground | GND | As required |
| Virtual multimeter | Multisim | 1 |
| Virtual oscilloscope | Multisim | 1 |

## Theory and Design Calculations

For matched resistor ratios in the differential stage, the differential voltage gain is:

$$A_d = \left(1+\frac{2R}{R_G}\right)\frac{R_3}{R_2}$$

With R = 10 kΩ, R_G = 2 kΩ and R_3 = R_2 = 10 kΩ:

$$A_d = 1+\frac{2\times10}{2}=11\;\text{V/V}$$

$$A_{dB}=20\log_{10}(11)=20.83\;\text{dB}$$

For the chosen output polarity:

$$V_{out}=11(V_2-V_1)$$

For V₁ = 100 mV and V₂ = 120 mV, the differential input is 20 mV and the ideal output is:

$$V_{out}=11\times20=220\;\text{mV}$$

## Simulation and Verification

The circuit was implemented in NI Multisim and successfully tested. The tables below provide theoretical reference values for comparison with simulation measurements. The screenshots document the simulation tests. Exact measured values are not transcribed because the available screenshot thumbnails do not reliably establish the readings. The tables contain theoretical reference values, not measured data.

### 1. Differential Voltage Amplification

| V₁ (mV) | V₂ (mV) | Differential input (mV) | Ideal output (mV) |
|---:|---:|---:|---:|
| 100 | 105 | 5 | 55 |
| 100 | 110 | 10 | 110 |
| 100 | 120 | 20 | 220 |
| 100 | 150 | 50 | 550 |
| 100 | 200 | 100 | 1100 |

![Differential voltage amplification test](images/diff_volt_amplification.png)

### 2. Gain Variation

| Gain resistor (kΩ) | Theoretical gain (V/V) |
|---:|---:|
| 1 | 21 |
| 2 | 11 |
| 3 | 7.67 |

**Gain resistor: 1 kΩ — theoretical gain: 21 V/V**

![Gain test at 1 kΩ](images/gain1kohm.png)

**Gain resistor: 2 kΩ — theoretical gain: 11 V/V**

![Gain test at 2 kΩ](images/gain2kohm.png)

**Gain resistor: 3 kΩ — theoretical gain: 7.67 V/V**

![Gain test at 3 kΩ](images/gain3kohm.png)

### 3. Common-Mode Rejection

When identical voltages are applied to both inputs, the ideal differential output is zero.

| V₁ (V) | V₂ (V) | Ideal output (V) |
|---:|---:|---:|
| 0.1 | 0.1 | 0 |
| 0.5 | 0.5 | 0 |
| 1 | 1 | 0 |
| 2 | 2 | 0 |

The common-mode rejection ratio is defined as:

$$CMRR_{dB}=20\log_{10}\left|\frac{A_d}{A_{cm}}\right|$$

Practical CMRR depends on op-amp characteristics and resistor-ratio matching. A finite CMRR value requires measurement of common-mode gain; it cannot be established from ideal calculations alone.

![Common-mode rejection simulation](images/cmrr.png)

### 4. AC Signal Amplification

For a 1 kHz sinusoidal input with 10 mV peak amplitude applied to V₂ and V₁ grounded, the expected output is 110 mV peak (220 mV peak-to-peak), assuming linear operation.

**AC simulation circuit**

![AC source circuit](images/ac_source.png)

**Oscilloscope response**

![AC input and output waveforms](images/ac_signal.png)

## How to Run the Simulation

1. Open the project circuit file in NI Multisim.
2. Verify the ±15 V supply connections to all three TL081 op-amps.
3. Set the input sources to 100 mV and 120 mV respectively.
4. Run the simulation and measure the output using the virtual multimeter.
5. Compare the measured output with the theoretical value of 220 mV.
6. Vary the input voltage and gain resistor to investigate circuit behavior.

## Engineering Considerations

- Negative feedback and virtual-short approximation.
- High input impedance for sensor interfacing.
- Differential gain and common-mode rejection.
- Resistor-ratio matching and tolerance sensitivity.
- Input offset voltage, output saturation and finite bandwidth.

## Applications

- Strain-gauge and Wheatstone bridge signal conditioning.
- Biomedical signal acquisition (with appropriate safety and isolation circuitry).
- Industrial sensor interfaces.
- Precision measurement and data acquisition systems.

## Future Improvements

- Quantify CMRR under resistor mismatch.
- Perform AC frequency-response and bandwidth analysis.
- Evaluate input-referred offset and noise.
- Develop and test a physical prototype.

## Conclusion

The three-op-amp instrumentation amplifier was successfully designed and simulated in NI Multisim. The nominal differential gain of 11 V/V makes the circuit suitable as a basic demonstration of weak-signal amplification and sensor signal conditioning. The project demonstrates operational amplifier design, feedback analysis and simulation-based circuit verification.

## References

- [Texas Instruments — TL081 operational amplifier](https://www.ti.com/product/TL081)
- [NI Multisim](https://www.ni.com/en/shop/electronic-test-instrumentation/application-software-for-electronic-test-and-instrumentation-category/what-is-multisim.html)
