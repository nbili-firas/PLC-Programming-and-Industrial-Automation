# Project 001 – Factory I/O Simulation Demonstration

## Overview

This folder contains the recorded simulation demonstration for Project 001 – Box Sorting with 4 Conveyors.

The project integrates Siemens TIA Portal, Siemens S7-PLCSIM, and Factory I/O to demonstrate a PLC-controlled industrial material-handling system.

## Simulation Video

[Watch Factory I/O Box Sorting Demonstration](Factory-IO-4-Conveyor-Box-Sorting-Demo.mp4)

## Simulation Environment

| Component | Technology |
|---|---|
| PLC Programming | Siemens TIA Portal |
| PLC Model | SIMATIC S7-1200 |
| CPU | 1214C AC/DC/Rly |
| PLC Simulation | Siemens S7-PLCSIM |
| Industrial Simulation | Factory I/O |
| Programming Language | Ladder Logic |

## System Components

- Entry conveyor
- Transfer conveyor
- Curved conveyor
- Exit conveyor
- Small box sensor
- Large box sensor
- Sorter turn actuator
- Sorter belt actuator
- Start and stop push buttons
- Emergency stop input
- Pilot lights

## Demonstration Objectives

The simulation is intended to illustrate:

- PLC-controlled conveyor operation
- Box detection
- Sensor-based sorting
- Sorting actuator control
- Automated material transportation
- PLC input and output communication
- Industrial process integration

## PLC Communication

Factory I/O communicates with the simulated Siemens PLC through the Siemens S7-PLCSIM driver.

The configured input and output addresses connect the virtual industrial equipment to the ladder logic program.

![PLC Communication](../Screenshots/05-Factory-IO-Driver-Mapping.png)

## Simulation Preview

![Factory IO Simulation](../Screenshots/06-Factory-IO-Sorting-Simulation.png)

## Engineering Skills Demonstrated

- Industrial automation
- PLC programming
- Conveyor control
- Sensor integration
- Actuator control
- Digital input and output mapping
- PLC simulation
- Virtual commissioning
- Industrial process integration

## Documentation Note

This demonstration represents a simulated industrial automation system rather than a physical PLC hardware installation.

The original editable TIA Portal project is unavailable.

## Related Sections

- [Main Project](../README.md)
- [Development Screenshots](../Screenshots/)
- [Repository Home](../../README.md)
