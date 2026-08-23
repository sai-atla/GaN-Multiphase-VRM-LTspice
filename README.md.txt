# GaN-Based Voltage Regulator Module (VRM) Simulation

Design and transient simulation of a high-frequency, high-efficiency **Gallium Nitride (GaN) Multiphase Voltage Regulator Module (VRM)** modeled in LTspice using EPC GaN FETs.

## Overview
This project models a multiphase synchronous buck topology incorporating **EPC2204 / EPC2619 GaN FETs** to achieve high power density, fast transient response, and low switching losses for point-of-load (PoL) processor power delivery.

## Key Design Parameters
* **Semiconductor Technology:** Enhancement-mode Gallium Nitride (eGaN® FETs)
* **Switching Devices:** EPC2204
* **Topology:** Multiphase Synchronous Buck Converter (VRM)
* **Inductor ($L$):** 100 nH per phase
* **Output Filter:** Low-ESR bulk capacitance ($1000\ \mu\text{F}$)
* **Simulation Environment:** LTspice

## Circuit Schematic
![Schematic](schematic.png)

## Transient Simulation & Waveforms
![Simulation Waveforms](waveforms.png)

## How to Run in LTspice
1. Install [LTspice](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html).
2. Ensure the EPC GaN device library files (`.lib`, `.asy`) in this repository are kept in the same directory as the schematic.
3. Open the `.asc` schematic file.
4. Click **Simulate** -> **Run** to execute the transient analysis.