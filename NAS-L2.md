NAS-L2 provides the interface to enable core L2 functionality and related protocols. The following lists the NAS-L2 features:
- Handling MAC address table
- MAC learning limit
- VLAN
- LAG (link aggregation)
- Layer 2 mirroring

NAS-L2 exposes the northbound CPS API to enable various applications on the top of this module. To program various L2 functions, NDI-L2 translates NPU/port to corresponding SAI instance. As southbound interface, NDI-L2 calls SAI API which calls vendor specific NPU function.

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_l2.png)
