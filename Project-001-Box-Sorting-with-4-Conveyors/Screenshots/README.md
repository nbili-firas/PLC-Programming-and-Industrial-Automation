# Project 001 – Development Screenshots

## Overview

This folder contains the original development screenshots for Project 001 – Box Sorting with 4 Conveyors.

The screenshots document PLC tag configuration, ladder logic development, conveyor control, sorting logic, PLC communication, and Factory I/O simulation.

## 01 – PLC Tag Table

![PLC Tag Table](01-PLC-Tag-Table.png)

This screenshot shows the Siemens TIA Portal PLC tag table for the configured CPU 1214C AC/DC/Rly.

The table identifies symbolic names, Boolean data types, digital input addresses, digital output addresses, and internal memory.

The screenshot represents an earlier tag configuration before the exit conveyor and updated pilot-light assignments were included.

## 02 – Entry Conveyor Ladder Logic

![Entry Conveyor Ladder Logic](02-Entry-Conveyor-Ladder.png)

This screenshot shows the entry conveyor control network.

The ladder logic uses set and reset coils to maintain or reset the conveyor operating state according to start and stop conditions.

## 03 – Box Sorting Ladder Logic

![Box Sorting Ladder Logic](03-Box-Sorting-Ladder.png)

This screenshot shows the ladder logic responsible for box detection and sorting actuator control.

The network includes:

- Small box sensor
- Large box sensor
- Negative-edge detection
- Internal memory bit
- Sorter turn output
- Sorter belt output
- Set and reset instructions

## 04 – Transfer Conveyor Ladder Logic

![Transfer Conveyor Ladder Logic](04-Transfer-Conveyors-Ladder.png)

This screenshot shows the control logic associated with the transfer, curved, and exit conveyors.

The network uses sensor conditions and set/reset instructions to control conveyor operating states.

## 05 – Factory I/O Driver Mapping

![Factory IO Driver Mapping](05-Factory-IO-Driver-Mapping.png)

This screenshot shows the Siemens S7-PLCSIM driver configuration in Factory I/O.

The driver connects the simulated industrial sensors and actuators to the PLC input and output addresses.

The mapping includes the entry conveyor, sorting actuators, transfer conveyor, curved conveyor, exit conveyor, and pilot lights.

## 06 – Factory I/O Sorting Simulation

![Factory IO Sorting Simulation](06-Factory-IO-Sorting-Simulation.png)

This screenshot shows the automated box sorting environment in Factory I/O alongside Siemens TIA Portal and S7-PLCSIM.

The simulation illustrates the industrial conveyor layout and box transportation process.

## Screenshot Summary

| File | Development Stage |
|---|---|
| 01-PLC-Tag-Table.png | PLC tag configuration |
| 02-Entry-Conveyor-Ladder.png | Entry conveyor control |
| 03-Box-Sorting-Ladder.png | Box detection and sorting |
| 04-Transfer-Conveyors-Ladder.png | Transfer conveyor control |
| 05-Factory-IO-Driver-Mapping.png | PLC communication and I/O mapping |
| 06-Factory-IO-Sorting-Simulation.png | Industrial process simulation |

## Documentation Note

These screenshots were extracted from the original project documentation at their embedded image resolution.

The original editable TIA Portal project is unavailable.

## Related Sections

- [Main Project](../README.md)
- [Simulation Demonstration](../Simulation/)
- [Repository Home](../../README.md)
