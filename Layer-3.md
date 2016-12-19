The OpenSwitch supports unicast routing over Linux interfaces using routes in the Linux kernel routing table. Applications can also use the CPS API to configure routes. This information describes how to configure Layer 3 unicast routing to provision the NPU.

The OpenSwitch routing subsystem manages the forwarding information base (FIB). The routing subsystem programs routes with resolved next-hops using ARP/Neighbor table entries received from the Linux kernel.

[insert image]

## IPv4 routing
A routing table entry consists of a destination IP address prefix and at least one next-hop address or a Linux interface.

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0  proto kernel  scope link  src 3.3.3.1

    $ ip route add 11.10.10.0/24  dev e101-003-0

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0  proto kernel  scope link  src 3.3.3.1
    11.10.10.0/24 dev e101-003-0  scope link

#### Configure static routing with next-hop

    $ ip route add 30.30.30.0/24 via 3.3.3.3

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0   proto kernel  scope link  src 3.3.3.1
    30.30.30.0/24 via 3.3.3.3 dev e101-003-0

#### Delete static route

    $ ip route delete 11.10.10.0/24

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0  proto kernel  scope link  src 3.3.3.1

To add a persistent static route that is saved after a reboot, configure the route in the /etc/network/interfaces file. See IP Route Tools for information about how to configure Linux routing.

## IPv6 routing