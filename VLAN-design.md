- NAS will be programming the interfaces to linux kernel and returns the kernel ifindex back to application.
- VLAN and LAG interfaces will be part of the NAS-IM(NAS-Interface Manager).
- NAS-IM will have to maintain different kinds of mapping based on whether it is a physical interface or VLAN interface or LAG interface.
- Packet isolation in the Linux isolates layer 2 broadcast domains using a bridge configuration for each broadcast domain. For NPU the layer 2 broadcast isolation is done using VLANs.

A VLAN in the NPU will be associated to a bridge in the kernel. The opposite applies for open source offering - a bridge will map to a VLAN in the NPU.

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_vlan.png)
