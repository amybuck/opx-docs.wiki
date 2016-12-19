OpenSwitch Base supports network monitoring features such as sFlow and port mirroring which monitor and capture network traffic in the system. It also provides tools to collect port and VLAN statistics, and port media information.

## Port mirroring
Mirroring copies packets from a mirroring source port to a mirroring destination port. In local port mirroring, packets are forwarded from a source port to a destination port on the same system.

[insert image]

In remote port mirroring, mirrored packets are forwarded using a dedicated L2 VLAN.

[insert image]

User application can provision mirroring capabilities using the CPS API:

- Create a mirroring session
- Update a mirroring session
- Delete a mirroring session

See [Programming examples](https://github.com/amybuck/opx-docs/wiki/Programming-examples) for information on how to program port mirroring using the CPS API.

> **NOTE**: OpenSwitch does not support Linux modeling of port mirroring.

## SFlow


