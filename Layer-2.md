This information describes configuring Layer 2 using Linux commands and includes VLAN bridging, spanning-tree, and link layer discovery protocol (LLDP). You can also write applications that access the CPS API to configure Layer 2.

## VLAN bridging
The OpenSwitch software supports Layer 2 VLAN bridging by modeling each VLAN as a separate Linux bridge instance. Each physical or LAG port that is a VLAN member is modeled by adding its corresponding Linux interface to the bridge instance. See CPS Application Examples for examples of how to create a VLAN and assign members using the CPS API.

Creating a VLAN using the Linux bridge command is a two-step process — create the bridge instance, and then add a tagged member to the new bridge instance. The Base NAS host-adapter determines the VLAN ID associated with each bridge instance using the VLAN ID of the first tagged member port assigned to the bridge instance.

> **NOTE**: The VLAN is created only after you add the first tagged member to a new bridge instance.

![](https://github.com/amybuck/opx-docs/blob/master/images/vlan_bridging.png)

## Create Linux bridge instance and add tagged member

**1**. Create a bridge instance for the VLAN — br100 is the name of the bridge instance used to model a VLAN. The software does not derive the VLAN ID from the name.

    $ brctl addbr br100

**2**. Add a tagged port to the VLAN — ensure that the Linux interface mapped to the port being added to the VLAN does not have an IP address.

    $ ifconfig e101-001-0
    e101-001-0 Link encap:Ethernet  HWaddr 90:b1:1c:f4:9d:3c
    inet addr:1.1.1.1  Bcast:1.1.1.255  Mask:255.255.255.0
    BROADCAST MULTICAST  MTU:1500  Metric:1
    RX packets:0 errors:0 dropped:0 overruns:0 frame:0
    TX packets:2221 errors:0 dropped:0 overruns:0 carrier:0
    collisions:0 txqueuelen:500
    RX bytes:0 (0.0 B)  TX bytes:523446 (511.1 KiB)

If the interface already has an IP address, remove the IP address before continuing.

    $ ip addr flush dev e101-001-0

**3**. Create a tagged virtual link — a Linux interface can only belong to a single bridge instance. To add the same interface to multiple VLAN domains, create a separate Linux virtual link for each VLAN in which the port is a member. Create a virtual tagged link for the e101-001-0 Linux interface in VLAN 100 — the .100 suffix in the Linux interface name indicates that the interface is VLAN tagged.

    $ ip link add link e101-001-0 name e101-001-0.100 type vlan id 100

**4**. Add the tagged virtual link to the VLAN — add the newly created virtual link to the Linux bridge instance. The software creates the VLAN and adds the physical port mapped to the e101-001-0 Linux interface as a tagged member of the VLAN.

    $ brctl addif br100 e101-001-0.100**

**5**. Verify the VLAN configuration.

    $ brctl show
    bridge name     bridge id               STP enabled     interfaces
    br100           8000.90b11cf49d3c       no              e101-001-0.100

## Add Linux interface
