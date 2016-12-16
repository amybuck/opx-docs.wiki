The overall OpenSwitch architecture does not change for the Hardware Simulation platform (see [Base architecture](https://github.com/amybuck/opx-docs/wiki/Base-architecture)). The main difference is that the low-level device drivers for the SAI and SDI libraries are replaced with the packages that support hardware simulation, and interact with the hardware simulation infrastructure.

The hardware simulation is implemented using a database (sqlite3) that stores simulated hardware information. This allows user applications of the SDI and SAI VM libraries to set/get hardware state parameters (admin port status: enabled/disabled), and get simulated hardware status information (operational link status: up/down).

A simple host OS virtualization infrastructure allows user applications to create virtual machines (VMs). The current version of OpenSwitch Base supports virtualization using Virtual Box software.

## Hardware simulation
Support for hardware simulation includes:
- All create/set/get/delete operations supported by the OpenSwitch object library
- Simulated hardware platform events:
-- Device