This information describes how to create and manage physical and virtual interfaces. Physical port interfaces refer to ports on the NPU and do not include the Management port. Each physical port on the NPU maps to a data port on the front panel of the switch.

To manage interfaces, applications access physical and virtual ports using the Linux interfaces to which they are mapped. OpenSwitch allocates an `ifindex` (interface index) for each Linux interface. The `ifindex` value is used in CPS APIs to refer to a Linux interface.

## Map physical ports to Linux interfaces
Each physical port is mapped to an internal Linux interface - **eNSS-PPP-F.vvv***.

**e** - Specifies an Ethernet port

**N** - Specifies the node ID (always set to 1)

**SS** - Specifies the slot number (always set to 1)

**PPP** - Specifies the port number (1 to 999)

**F** - Specifies the number of 4x10G fan-out ports (0 to 9)

**vvv** - Specifies the VLAN ID number (0 to 4095)

## Port mapping from NPU to Linux interfaces
[insert image]


