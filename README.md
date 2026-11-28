# PFC-Fed Isolated Dual Active Bridge (DAB) Converter for Data Center Power Supply Applications 
This project focuses on the modelling, simulation, and control of a high-efficiency AC-DC-DC power conversion system for data center power supply applications.

The proposed system converts a 230 V, 50 Hz single-phase AC input into a regulated 48 V DC output using a Boost Power Factor Correction (PFC) converter followed by an isolated Dual Active Bridge (DAB) DC-DC converter.

The system is designed around a 1 kW output power rating and a 400 V intermediate DC link. The PFC stage regulates the DC-link voltage and improves input power quality, while the DAB stage provides galvanic isolation and regulated low-voltage DC output.
Project Implementation

1. Boost PFC Stage

The front-end converter uses a diode bridge rectifier followed by a Boost PFC converter.

The main objectives are:

a. Regulate the intermediate DC-link voltage to 400 V.

b. Improve the input power factor.

c. Reduce input current harmonic distortion.

d. Maintain a stable DC-link voltage for the downstream DAB converter.

2. Dual Active Bridge DC-DC Converter

The DAB converter provides isolated DC-DC conversion from the 400 V DC link to the 48 V output.

The converter consists of two active full bridges connected through a high-frequency transformer and series inductance.

Its main functions are:

a. Provide galvanic isolation.

b. Step down the DC voltage from 400 V to 48 V.

c. Regulate output voltage through phase-shift control.

Transfer power bidirectionally through control of the phase difference between the two bridges.

3. Control Strategy

Boost PFC control

The PFC stage uses closed-loop control to regulate the DC-link voltage and shape the input current.

DAB control

Single-Phase-Shift (SPS) modulation is implemented to control power transfer through the DAB converter.

The phase difference between the primary and secondary bridge switching signals determines the transferred power.

A PI-based output-voltage controller adjusts the phase-shift command to maintain the desired 48 V output.

Simulation and Analysis

The complete converter system is modelled and simulated in MATLAB/Simulink.

The study focuses on:

a. DC-link voltage regulation.

b. DAB output-voltage regulation.

c. Power transfer through SPS modulation.

d. Converter steady-state operation.

e. System response under varying operating conditions.

f. Integration and interaction between the PFC and DAB stages.
