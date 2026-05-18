# Programmable Gain Amplifier (PGA) Hardware Design

## Overview
This repository contains the physical design, calculations, and hardware implementation details for a **Programmable Gain Amplifier (PGA)**. The circuit utilizes a **UA741 Operational Amplifier** to achieve precise analog voltage gains of **1x, 5x, 100x, and 200x**. These gain states are dynamically selected using a 2-bit digital TTL logic input (0V/5V). 

## The Challenge: TTL to Bipolar Logic Translation
To properly amplify an AC signal (like an audio sine wave) without clipping the negative half-cycles, the analog switches (CD4066) must be powered with a bipolar supply (+5V and -5V). Consequently, the switch control pins require +5V to close and -5V to open.

Because standard digital logic operates at 0V and 5V, a **BJT-Zener level shifter** was engineered. This sub-circuit safely translates the 0V-5V TTL logic into the required -5V/+5V bipolar control signals, ensuring the switches open and close fully without leaking current.

## Gain Selection Truth Table

| Control A (TTL) | Control B (TTL) | Active Switch(es) | Target Gain |
| :---: | :---: | :--- | :---: |
| 0 (0V) | 0 (0V) | None | **1x** |
| 0 (0V) | 1 (5V) | Branch 1 | **5x** |
| 1 (5V) | 0 (0V) | Branch 2 | **100x** |
| 1 (5V) | 1 (5V) | Branch 1, 2, 3 | **200x** |

*(Note: The Gain=200x state utilizes custom hardware AND-logic routing, running the signal through two CD4066 switches in series to prevent premature parallel triggering during the 100x state).*

## Mathematical Calculations & Design Parameters
To achieve highly accurate real-world gains, the internal ON-resistance ($r_{on} \approx 150 \ \Omega$) of the CD4066 switches was calculated and subtracted from the theoretical resistor values before assembling the breadboard. 

Please refer to the **`PGA_Calculations.pdf`** file in this repository for the complete mathematical breakdown of the non-inverting amplifier, branch resistance derivations, and parallel combination proofs.

## Bill of Materials (BOM)
| Component | Quantity | Value/Model | Purpose |
| :--- | :---: | :--- | :--- |
| Operational Amplifier | 1 | UA741 | Core non-inverting amplifier |
| Quad Analog Switch | 1 | CD4066 | Resistor switching logic |
| NPN Transistor | 4 | 2N2222A | Level shifter switching |
| Zener Diode | 2 | BZV55-B6V8 | Level shifter voltage drop |
| Feedback Resistor | 1 | 180 kΩ | Amplifier feedback path ($R_f$) |
| Branch 1 Resistors | 1 | 33 kΩ + 12 kΩ | Target: 44.85 kΩ |
| Branch 2 Resistors | 1 | 1.2 kΩ + 470 Ω | Target: 1.67 kΩ |
| Branch 3 Resistors | 1 | 1.5 kΩ + 220 Ω | Target: 1.725 kΩ |

## Proof of Work: Oscilloscope Captures
*(Below are the oscilloscope validations of the four hardware gain states)*

### Gain = 1x (Buffer State)
![Oscilloscope showing Gain of 1](Gain_1x.jpeg)

### Gain = 5x
![Oscilloscope showing Gain of 5](Gain_5x.jpeg)

### Gain = 100x
![Oscilloscope showing Gain of 100](Gain_100x.jpeg)

### Gain = 200x
![Oscilloscope showing Gain of 200](Gain_200x.jpeg)