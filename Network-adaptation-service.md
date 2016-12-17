NAS provides a CPS API for managing the NPU functionality. NAS holds the core functionality of a network switch/router for Layer 2/Layer 3 forwarding and switching.

> **NOTE**: NAS should not be application or protocol aware. This allows applications to be changed without requiring a change to the NAS.

The NAS has the following goals:
- Provide a CPS API (at northbound) for third-party development that provides a series of building blocks on which applications can be constructed
- Support the packet I/O functionality of the NPU
- Integrate the Linux OS with the NPU functionality
- NAS holds the core functionality in programming various NPU functions including Layer 2, Layer 3, routing, ACL, and QoS
- Provide a single interface to multiple types of NPUs. NAS contains NDI functionality which interfaces with SAI. NDI aggregates and abstracts access to all networking device information, as well as topology details for programming each NPU.
- NAS interfaces (at southbound) with the lower HAL SAI which holds the NPU abstraction as the shim layer with some minimal intelligence.

NAS integrates with Linux in such a way that open source applications like Quagga and a standard DHCP server can be used without modification.

[insert image]