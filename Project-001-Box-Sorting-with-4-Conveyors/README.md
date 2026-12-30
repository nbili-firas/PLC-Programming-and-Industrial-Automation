# Project 001 – Box Sorting with 4 Conveyors

## Project Overview

This project demonstrates the development of an automated box sorting system using Siemens TIA Portal, Siemens S7-1200 PLC programming, S7-PLCSIM, and Factory I/O.

The system uses digital sensors to distinguish between small and large boxes and controls conveyor motors and sorting actuators through ladder logic programming.

The project represents an industrial material-handling application in which products are detected, transported, and redirected based on their physical size.

## Course Information

- Course: EET231 – Introduction to Programmable Logic Controllers
- Lab: 2.3 – Box Sorting with 4 Conveyors
- University: ECPI University
- Developer: Firas Nbili

## Project Objectives

- Develop an automated conveyor sorting system.
- Configure PLC digital inputs and outputs.
- Detect small and large boxes using sensors.
- Implement conveyor start and stop logic.
- Control sorting actuators using ladder logic.
- Implement set and reset instructions.
- Apply negative-edge detection.
- Establish communication between S7-PLCSIM and Factory I/O.
- Test the automation system in a simulated industrial environment.

## Software and Technologies

| Technology | Purpose |
|---|---|
| Siemens TIA Portal | PLC programming and configuration |
| Siemens S7-1200 | PLC control architecture |
| CPU 1214C AC/DC/Rly | Configured PLC model |
| Siemens S7-PLCSIM | Virtual PLC execution |
| Factory I/O | Industrial process simulation |
| Ladder Logic (LAD) | Automation control programming |

## System Components

### Inputs

- Start push button
- Stop push button
- Emergency stop
- Small box sensor
- Large box sensor

### Outputs

- Entry conveyor
- Sorter turn
- Sorter belt
- Transfer conveyor
- Curved conveyor
- Exit conveyor
- Start pilot light
- Stop pilot light

## System Architecture

The control system consists of three primary layers:

1. Input layer: push buttons and box detection sensors.
2. Control layer: Siemens S7-1200 ladder logic.
3. Output layer: conveyors, sorting actuators, and indicator lights.

Factory I/O provides the simulated industrial environment, while S7-PLCSIM executes the PLC control logic.

## PLC Input and Output Mapping

The following addresses are based on the Factory I/O driver mapping shown in the project documentation.

### Digital Inputs

| Signal | Address | Data Type |
|---|---|---|
| Start PB | %I0.0 | BOOL |
| Stop PB | %I0.1 | BOOL |
| Emergency Stop | %I0.2 | BOOL |
| Small Box Sensor | %I0.3 | BOOL |
| Large Box Sensor | %I0.4 | BOOL |

### Digital Outputs

| Signal | Address | Data Type |
|---|---|---|
| Entry Conveyor | %Q0.0 | BOOL |
| Sorter Turn | %Q0.1 | BOOL |
| Sorter Belt (+) | %Q0.2 | BOOL |
| Transfer Conveyor | %Q0.3 | BOOL |
| Curved Conveyor | %Q0.4 | BOOL |
| Exit Conveyor | %Q0.5 | BOOL |
| Start Pilot Light | %Q0.6 | BOOL |
| Stop Pilot Light | %Q0.7 | BOOL |

### Internal Memory

| Tag | Address | Purpose |
|---|---|---|
| Tag1 | %M2.0 | Edge detection memory |

## PLC Tag Configuration

The PLC tag table defines symbolic names, Boolean data types, and digital addresses used throughout the ladder logic program.

![PLC Tag Table](Screenshots/01-PLC-Tag-Table.png)

The tag-table screenshot represents an earlier configuration. The later Factory I/O driver mapping includes the exit conveyor and updated pilot-light addresses.

## Ladder Logic Development

### Entry Conveyor Control

The entry conveyor uses set and reset instructions to maintain its operating state.

The start condition sets the conveyor output, while the stop condition resets it.

![Entry Conveyor Ladder Logic](Screenshots/02-Entry-Conveyor-Ladder.png)

### Box Detection and Sorting

The sorting logic uses the small and large box sensors to control the sorter turn and sorter belt outputs.

Negative-edge detection is applied to the large box sensor using an internal memory bit.

The small box sensor and large box sensor conditions are also used to reset the sorting actuators.

![Box Sorting Ladder Logic](Screenshots/03-Box-Sorting-Ladder.png)

### Transfer and Conveyor Control

Additional ladder logic controls the transfer conveyor, curved conveyor, and exit conveyor.

Set and reset instructions maintain or change conveyor operating states according to sensor and stop conditions.

![Transfer Conveyor Ladder Logic](Screenshots/04-Transfer-Conveyors-Ladder.png)

## PLC Simulation and Communication

Siemens S7-PLCSIM provides the virtual PLC environment used to execute the ladder logic.

Factory I/O communicates with the simulated PLC through the Siemens S7-PLCSIM driver.

The configured digital inputs and outputs connect the virtual sensors and actuators to the PLC program.

![Factory IO Driver Mapping](Screenshots/05-Factory-IO-Driver-Mapping.png)

## Factory I/O Simulation

The Factory I/O environment represents an automated material-handling system containing conveyors, box sensors, and sorting actuators.

The simulation provides visual evidence of the PLC-controlled conveyor system and box transportation process.

![Factory IO Sorting Simulation](Screenshots/06-Factory-IO-Sorting-Simulation.png)

## Simulation Demonstration

The following video demonstrates the operation of the four-conveyor box sorting system using Factory I/O.

[Download the Factory I/O Simulation Demonstration](Simulation/Factory-IO-4-Conveyor-Box-Sorting-Demo.mp4)

**File Format:** MP4  
**File Size:** 176 MB  
**Storage:** Git Large File Storage (LFS)

Note: Due to the video file size, GitHub requires downloading the video for playback.

## Engineering Workflow

1. Identify the conveyor system requirements.
2. Configure PLC tags and digital addresses.
3. Develop entry conveyor control logic.
4. Implement box detection and sorting logic.
5. Develop transfer and exit conveyor control.
6. Configure S7-PLCSIM.
7. Establish Factory I/O communication.
8. Execute the simulated industrial process.
9. Document the ladder logic and simulation.

## Technical Skills Demonstrated

### PLC Programming

- Siemens TIA Portal
- SIMATIC S7-1200
- Ladder logic programming
- Digital input and output addressing
- Boolean logic
- Set and reset coils
- Negative-edge detection
- Internal memory bits
- PLC tag configuration

### Industrial Automation

- Automated conveyor systems
- Box sorting
- Material handling
- Sensor-based control
- Sorting actuator control
- Sequential automation

### Simulation and Integration

- Siemens S7-PLCSIM
- Factory I/O
- PLC communication
- Virtual input and output mapping
- Industrial process simulation
- Virtual commissioning

## Project Files

- [Development Screenshots](Screenshots/)
- [Simulation Demonstration](Simulation/)

## Source File Availability

The original editable TIA Portal project is no longer available.

The project is preserved through original PLC programming screenshots, tag configurations, communication settings, Factory I/O screenshots, and a recorded simulation demonstration.

The available documentation illustrates the implemented control logic but is not a complete executable PLC project.

## What I Learned

This project provided practical experience with PLC-controlled industrial automation and automated material-handling systems.

I developed an understanding of how digital sensors, ladder logic instructions, memory bits, and conveyor actuators work together to perform automated sorting operations.

The project also reinforced the importance of accurate PLC addressing, sensor integration, actuator sequencing, and communication between PLC programming software and industrial simulation environments.

## Conclusion

This project demonstrates the application of Siemens PLC programming to an automated four-conveyor box sorting system.

By combining ladder logic, digital sensors, conveyor control, S7-PLCSIM, and Factory I/O, the project illustrates fundamental industrial automation and virtual commissioning concepts.

## Author

Firas Nbili

Electronics Systems Engineering Technology

ECPI University
