
# Analog Function Generator

ENEE 2211 – Electronics Final Project  
University of Denver, Fall 2026

## Overview

This project focuses on designing, simulating, and implementation of an analog function generator capable of producing square, triangle, and sine-like waveforms using operational amplifiers and discrete electronic components.

The circuit was developed incrementally in LTspice before being implemented and tested on a breadboard.

![Function Generator Simulation](images/Elec_Proj1_Circ1.4_Sim.webp)

## Features

- Square, triangle, and sine-like waveform generation
- Adjustable oscillation frequency
- Adjustable sine wave gain
- Diode based waveform shaping
- Simulated waveform summing and blending
- Physical breadboard implementation

## Circuit Architecture

1. Schmitt Trigger, generates square wave
2. Zener Diode Clamping, voltage limiting
3. Integrator, generates triangle wave
4. Diode Shaping Network, converting triangle to sine
5. Non-Inverting Amplifier, adjustable output gain
6. Summing Amplifier, waveform blending

## Hardware

- UA741 operational amplifiers
- 1N4732A Zener diodes
- 1N4007 diodes
- Resistors and capacitors
- Potentiometers
- Breadboards and jumper wires
- Dual ±15 V power supply

## Design and Simulation

### Square and Triangle Wave Generation

![Oscillator Simulation](images/Elec_Proj1_Circ1.2_Sim.webp)

### Triangle-to-Sine Waveform Shaping

![Diode Shaping Simulation](images/Elec_Proj1_Circ1.3_Sim.webp)

### Waveform Summing

![Summing Amplifier Simulation](images/Elec_Proj1_Summer_Sim.webp)

## Results

Square, triangle, and sine like waveforms were successfully simulated in LTspice and were able to be verified through testing the main generator stages.

## Challenges and Troubleshooting

- Identifying and correcting feedback wiring errors
- Reducing waveform clipping
- Troubleshooting components overheating

## Running the Simulations

1. Install LTspice.
2. Download the simulation files from the simulations directory.
3. Install the required UA741 SPICE model
4. Ensure the model's filename and location match the schematic's.
5. Open the whichever .asc file and run the transient simulation.

## Contributors

- Haval N. Khorsheed – Main circuit simulation, integration, and testing
- Alex Terhakopian – Subcircuit simulation and testing

## Future Improvements

- Improved output buffering
- Reduced waveform distortion
- Refined waveform blending
- Dedicated audio amplification
- PCB implementation
