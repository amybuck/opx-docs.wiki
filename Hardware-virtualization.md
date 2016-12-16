The overall OpenSwitch architecture does not change for the Hardware Simulation platform (see [Base architecture](https://github.com/amybuck/opx-docs/wiki/Base-architecture)). The main difference is that the low-level device drivers for the SAI and SDI libraries are replaced with the packages that support hardware simulation, and interact with the hardware simulation infrastructure.

The hardware simulation is implemented using a database (sqlite3) that stores simulated hardware information. This allows user applications of the SDI and SAI VM libraries to set/get hardware state parameters (admin port status: enabled/disabled), and get simulated hardware status information (operational link status: up/down).

A simple host OS virtualization infrastructure allows user applications to create virtual machines. The current version of OpenSwitch Base supports virtualization using Virtual Box software.

## Hardware simulation
Support for hardware simulation includes:
- All create/set/get/delete operations supported by the OpenSwitch object library
- Limited control plane functionality (Layer 3 routing only)
- Limited number of switch ports (virtual machine platform-independent)

Support for simulated hardware platform events for hardware simulation includes:
- Device (transceiver, PSU, fan tray) insertion/removal
- Device (fan, PSU) failures
- Device state change (temperature increase/decrease, power utilization increase/decrease, cable insertion/removal - link up/down)