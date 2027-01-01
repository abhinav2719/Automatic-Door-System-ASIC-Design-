# Automatic-Door-System-ASIC-Design-


# Design and Implementation of an Automatic Door Controller Using Verilog HDL and ASIC Design Flow

# Project Overview

The Automatic Door Sytem is a digital hardware design project that implements an automated door control mechanism using Application-Specific Integrated Circuit (ASIC) design methodology.

The system uses an infrared (IR) motion sensor to detect the presence of a person and activates the door mechanism through a Finite State Machine (FSM) implemented in Verilog HDL.

Unlike conventional microcontroller-based implementations, this project explores dedicated hardware-level control logic, demonstrating how an RTL design can be synthesized and transformed into a physical VLSI layout.

The design is simulated, synthesized and physically implemented using open-source EDA tools, including Icarus Verilog, EPWave, Qflow and Magic VLSI.

# Project Objectives

- Design an automatic door controller using Verilog HDL.
- Implement FSM-based control logic for door operation.
- Understand RTL design and digital circuit implementation.
- Simulate and verify the functionality using testbenches.
- Perform ASIC synthesis using the Qflow design flow.
- Generate and visualize the physical layout using Magic VLSI.
- Explore hardware optimization in terms of area, timing and power efficiency.

 # System Architecture

The proposed system consists of the following major components:

| Component | Function |
|---|---|
| IR Motion Sensor | Detects human movement near the door. |
| Control Logic (FSM) | Processes sensor inputs and controls door operation. |
| Timer Unit | Intended to maintain the door in an open state for a predefined duration. |
| Motor Driver | Interfaces the control signals with the motor. |
| DC Motor | Performs the physical opening and closing operation. |

# Functional Workflow

1. The system remains in the IDLE state while waiting for motion detection.
2. When the IR sensor detects a person, the FSM transitions to the OPEN state.
3. The motor receives the opening command.
4. The door is intended to remain open for a predefined duration.
5. After the waiting interval, the FSM transitions to the CLOSE state.
6. Once the closing operation is completed, the system returns to IDLE.

# Finite State Machine (FSM)

The intended system architecture consists of four states:

| State | Binary Encoding | Description |
|---|---|---|
| IDLE | 00 | Door remains closed and waits for sensor input. |
| OPEN | 01 | Activates the door-opening mechanism. |
| WAIT | 10 | Keeps the door open for a predefined duration. |
| CLOSE | 11 | Activates the door-closing mechanism. |

# State Transitions

- IDLE → OPEN: Motion detected.
- OPEN → WAIT: Door-opening operation completed.
- WAIT → CLOSE: Timer expires.
- CLOSE → IDLE: Door-closing operation completed.

The FSM provides a structured approach to controlling the door through sequential state transitions.

# Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Verilog HDL | Hardware description and RTL implementation |
| Icarus Verilog | Functional simulation |
| EPWave | Simulation waveform visualization |
| EDA Playground | Online Verilog development and testing |
| Qflow | ASIC synthesis and physical design flow |
| Magic VLSI | Physical layout visualization and verification |
| Ubuntu Linux | Development environment |

# ASIC Design Implementation

The project follows an ASIC-oriented RTL-to-layout implementation flow.

 1. RTL Design

The automatic door controller is described using Verilog HDL. The design includes clock, reset and motion sensor inputs, along with output signals responsible for controlling the door.

 2. Functional Simulation

A Verilog testbench is developed to verify the controller's functionality under different input conditions.

Simulation is performed using Icarus Verilog, while EPWave is used to observe signal transitions and FSM behavior.

 3. Logic Synthesis

Qflow is used to convert the RTL description into a gate-level netlist using a standard-cell library.

 4. Placement

The synthesized standard cells are assigned physical locations while considering layout area and interconnection requirements.

 5. Routing

Metal interconnections are generated between the placed standard cells to establish the required circuit connections.

 6. Physical Layout

Magic VLSI is used to visualize the resulting physical layout and inspect the standard-cell placement and routing.

 7. Design Rule Verification

Design Rule Check (DRC) is performed to examine physical layout compliance with the technology design rules.

The project report documents successful routing and DRC verification of the generated layout.

# Simulation and Verification

The design is tested under different input conditions to examine the FSM operation.

The documented simulation scenarios include:

- Initial reset condition.
- Motion sensor activation.
- Door-opening operation.
- Waiting interval.
- Door-closing operation.
- Return to the initial state.

A waveform is generated using the Verilog testbench to observe the transitions between states and corresponding output signals.

# Physical Design Output

The final physical layout is generated using the Qflow and Magic VLSI design flow.

The layout contains standard cells such as:

- D Flip-Flops (DFFSR)
- Buffers (BUFX2)
- Inverters (INVX1)
- NOR Gates (NOR2X1, NOR3X1)
- Metal routing and interconnections

The physical layout demonstrates the conversion of the RTL-based controller into a standard-cell-based hardware implementation.

# Repository Structure


Automatic-Door-System-ASIC/
│
├── README.md
│
├── RTL/
│   └── automatic_door.v
│
├── Testbench/
│   └── testbench.v
│
├── Simulation/
│   └── waveform.vcd
│
├── ASIC_Design/
│   ├── synthesis/
│   ├── placement/
│   └── routing/
│
├── Layout/
│   └── final_layout
│
├── Results/
│   ├── simulation_waveform.png
│   └── physical_layout.png
│
└── Documentation/
    └── Automatic_Door_System_Report.pdf




# Future Scope and Enhancements

The existing design provides a foundation for developing more advanced automatic door control systems.

Potential enhancements include:

1. Obstacle Detection and Safety Mechanism
- Integrate additional IR or ultrasonic sensors.
- Detect obstacles while the door is closing.
- Implement automatic reopening when an obstruction is detected.

2. Adaptive Timer Control
- Introduce programmable timer counters.
- Adjust door-open duration according to pedestrian traffic.
- Implement configurable timing thresholds.

3. Access Control Integration
- Integrate RFID-based authentication.
- Introduce restricted-access operating modes.
- Implement authentication-based FSM transitions.

4. Low-Power ASIC Optimization
- Explore clock gating techniques.
- Compare binary and one-hot FSM encoding.
- Optimize counter logic and switching activity.
- Analyze power, area and timing trade-offs.

5. Multiple Sensor Integration
- Combine IR, ultrasonic and obstacle detection inputs.
- Introduce sensor-priority logic.
- Improve detection reliability through multiple input conditions.

6. People Counting and Traffic Monitoring
- Implement entry and exit counters.
- Maintain occupancy information.
- Adjust door operation according to traffic levels.

These enhancements can help evolve the existing controller into a smart, secure and energy-efficient automatic door system.

## Results and Implementation

### 1. Finite State Machine (FSM) Design

The automatic door controller is implemented using a four-state Finite State Machine (FSM), consisting of IDLE, OPEN, WAIT, and CLOSE states. The controller responds to motion sensor inputs and manages the door opening, waiting, and closing operations through defined state transitions.

![FSM Diagram](0.jpg)

### 2. RTL Simulation Results

RTL simulation verifies the functionality of the automatic door controller. The waveform illustrates the clock, motion sensor input, reset, motor control signals, and FSM state transitions. It confirms the expected opening and closing sequence based on motion detection and the programmed delay.

![RTL Simulation Waveform](1.jpg)

### 3. Qflow ASIC Implementation

The design is processed through the Qflow ASIC implementation flow, covering synthesis, placement, static timing analysis, routing, post-route timing analysis, DRC, LVS, and GDS generation.

![Qflow Implementation](2.jpg)

### 4. Physical Layout and Routing

The final physical layout illustrates the placement of standard cells and routing interconnections generated during the ASIC implementation process. It represents the physical realization of the synthesized automatic door controller.

![Physical Layout](3.jpg)

 # References

1. Neil H. E. Weste and David Money Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, Pearson Education, 2010.
2. Stephen Brown and Zvonko Vranesic, *Fundamentals of Digital Logic with Verilog Design*, McGraw-Hill, 2013.
3. ModelSim User Manual.
4. Xilinx Vivado Design Suite User Guide.

# Project Contributors

# Abhinav &
# Shruti Ranjit Choudhary



Acknowledgements

This project provided practical exposure to digital system design, Verilog-based hardware description, FSM implementation, functional verification and the ASIC physical design process.

It demonstrates the journey from RTL-level hardware description to standard-cell-based physical layout using open-source EDA tools.
