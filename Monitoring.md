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

> **NOTE**: OpenSwitch Base does not support Linux modeling of port mirroring.

## SFlow
sFlow monitors network traffic by sampling incoming and outgoing packets on physical ports. User applications can provision sFlow functionality using the CPS API:

- Enable packet sampling on a physical port
- Disable packet sampling on a physical port
- Set the sampling interval rate
- Forward the sampled packet to an IP address/port

See [Programming examples](https://github.com/amybuck/opx-docs/wiki/Programming-examples) for information on how to program sFlow using the CPS API.

> **NOTE**: OpenSwitch Base does not support Linux modeling of sFlow.

## Statistics
Use the `base-show-stats` and `base-ethtool` commands to display statistical information about ports/VLANs, and installed transceivers.

| Command | Description |
|----------|----------|
| `sonic-show-stats if_stat [iface_name] {filter_list}` | Displays port statistics for all (or a specified) Linux interfaces which map to physical ports. Enter a `filter_list` value. |
| `sonic-show-stats vlan_stat [vlan_ifname] {filter_list}` | Displays statistics from all (or a specified) VLANs. Enter a `filter_list` value to display specified statistics.|
| `base-show-stats clear [iface_name]` | Deletes port statistics for all (or a specified) Linux interfaces. The `base-show-stats` command does not support deleting VLAN statistics. |
| `base-ethtool [-v | -e | -s | -S]` | Retrieves statistics and media information from a Linux interface with maps to a physical port. The command output is a subset of the sonic-show-stats command for the same physical port interface. 
    -v — Version information
    -e — EEPROM media information
    -s — Port speed, duples, and auto-negotation settings
    -S — Port statistics |

