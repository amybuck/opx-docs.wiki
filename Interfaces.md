This information describes how to create and manage physical and virtual interfaces. Physical port interfaces refer to ports on the NPU and do not include the Management port. Each physical port on the NPU maps to a data port on the front panel of the switch.

To manage interfaces, applications access physical and virtual ports using the Linux interfaces to which they are mapped. OpenSwitch allocates an `ifindex` (interface index) for each Linux interface. The `ifindex` value is used in CPS APIs to refer to a Linux interface.

## Map physical ports to Linux interfaces
Each physical port is mapped to an internal Linux interface - _eNSS-PPP-F.vvv_.

_e_ - Specifies an Ethernet port

_N_ - Specifies the node ID (always set to 1)

_SS_ - Specifies the slot number (always set to 1)

_PPP_ - Specifies the port number (1 to 999)

_F_ - Specifies the number of 4x10G fan-out ports (0 to 9)

_vvv_ - Specifies the VLAN ID number (0 to 4095)

## Port mapping from NPU to Linux interfaces
[insert image]


