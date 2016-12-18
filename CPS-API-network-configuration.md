The network adaptation service (NAS) handles the networking functionality. The NAS daemon listens to netlink events for Layer 2 and Layer 3 configurations, and programs the NPU. You have two available methods for network configuration — using the OpenSwitch object library APIs or Linux commands (Linux native APIs).

## Using CPS APIs
- **Interfaces** — Physical, link aggregation, virtual local area network (VLAN), fanout (4x10G) using scripts
- **Layer 2 bridging** — Link layer discovery protocol (LLDP), media access control (MAC) address table, spanning-tree protocol (STP), VLAN
- **Layer 3 routing** — Equal cost multi-path (ECMP), IPv4, IPv6, unicast
- **Security** — Quality of service (QoS), access control list (ACL)
- **Monitoring** — Port monitoring, sFlow, port, and VLAN statistics

## Using Linux commands (Linux native APIs)
- **Interfaces** — Physical, link aggregation (bond), VLAN
- **Layer 2 bridging** — LLDP, STP, VLAN
- **Layer 3 routing** — ECMP, IPv4, IPv6, unicast

## Unavailable features using Linux commands
- Fanout interface configuration
- Layer 2 MAC address table configuration
- QoS and ACL configuration
- Port monitoring, sFlow configuration, and port and VLAN statistics