Ethernet switches use link layer discovery protocol (LLDP) to learn and distribute device information on network links. The information enables the switch to quickly identify a variety of devices, resulting in a LAN that interoperates smoothly and efficiently.

LLDP-capable devices transmit information in type, length, and value (TLV) messages to neighbor devices. Device information can include information such as chassis and port identification and system name and system capabilities. The TLVs leverage this information from parameters that have already been configured in the network devices.

TLVs fall into either basic management TLVs or organizationally-defined TLVs

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_lldp.png)

## Compliance to standards
LLDP complies to the IEEE 802.1AB (2005) standard.

## Design overview
- NAS LLDP maintains no cache.
- NAS Packet I/O module shall be responsible for sending the received LLDP packet to appropriate LLDP Application Module.
- LLDPD is provided as part of the base package. User can install LLDPAD and execute it. Only one of them must be executed to guarantee packet Tx/Rx.

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_lldp2.png)
