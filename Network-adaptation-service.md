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

## Linux adaptation
The NAS daemon integrates standard Linux network APIs with NPU hardware functionality, and registers and listens to networking (netlink) events. See [Detailed Linux adaptation] for more information.

## Network configuration
The NAS handles the networking functionality. The NAS daemon listens to netlink events for Layer 2 and Layer 3 configurations, and programs the NPU. See [Detailed network configuration] for more information.

## Layer 2
NAS-Layer 2 provides the interface to enable core L2 functionality and related protocols. See [Detailed Layer 2] and [Detailed VLAN design] for more information.

## Link aggregation
LAG (link aggregation) also known as interface bonding, joins multiple physical interfaces together into a virtual interface, known as a bond interface. See [Detailed LAG] for more information.

## Link layer discover protocol
Ethernet switches use LLDP to learn and distribute device information on network links. The information enables the switch to quickly identify a variety of devices, resulting in a LAN that interoperates smoothly and efficiently. See [Detailed LLDP] for more information.

## Media access control
NAS Layer 2 MAC module handles L2 FDB-related functionality. Its primary responsibilities are to provide FDB related services, port security features requested by the applications. In turn, the NAS L2 MAC module facilitates to program necessary information to the Linux kernel and underlying NPU through the SAI module. 

One of the important functions of this module is to interface with netlink messages. It listens to the netlink message for FDB/interface related information and takes necessary actions, sends netlink/ioctl to set anything required in the kernel.

## Layer 2 security
The NAS Layer 2 security module provides L2 802.1x-related services requested by the applications. This module facilitates the following services in the NAS layer via NAS L2 APIs 

| Authentication | Type | Description |
|---|---|---|
| Port-based authentication | Multi-host | Promiscuous MAC mode set to trap packets for all clients |
| MAC-based authentication | Multi-auth | Specific client MAC address set to trap packets for the port. The above achieved using hardware flags set for the specific port. |
| MAC authentication | Bypass | Unknown mac address packets are punted to CPU to 802.1x module in CPS layer. Source discard for specific mac addresses |
