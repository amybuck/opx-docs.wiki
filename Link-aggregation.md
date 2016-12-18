A bond interface can be configured for high availability redundancy or for load sharing, which increases connection throughput above that which is possible using one physical interface. NAS-L2-LAG acts as enabler/uniform interface between NPU/Kernel and AR architecture upper layers LAG/LACP feature. 

The design of NAS module for LAG should consider both Dell networking OS offering and opening offering - there should not be any change in NAS L2 base if LAG feature is exercised via Dell CLI or via Linux utilities. To enable this, both Dell offering and open offering use Link aggregation (bonding) implementation support in Linux Kernel.

## Compliance to standards
| Standard | Compliance Level (compliant, partially-compliant, non-compliant) | Standard |
| -- | -- | -- |
| IEEE | [http://standards.ieee.org/findstds/standard/802.1AX-2008.html](http://standards.ieee.org/findstds/standard/802.1AX-2008.html) | 802.3ad prior 2008 |

## Network diagram
The following shows the top level view for LAG functionality in the NAS layer.

[insert image]

## Design overview
**1**. NAS registers for all the notification from kernel for interface specific operations and they are received into NAS when an operation is triggered.
**2**. When NAS L2 receives a CPS operaiton (set, create, delete) NAS L2 LAG module will construct netlink msgs to send them to kernel for LAG specific operations ( Create/Del/Add/Rem).
**3**. On receiving the netlink messages NAS parses it to LAG module in NAS and calls appropriate SAI API’s into SDK.

NAS L2 LAG is part of interface object with sub-interface type (LAG). Transport layer between LAG and other objects in the system would be via CPS layer (CPS functional specification). Events/notifications are sent to other objects using CPS API pub-sub model.

### Create LAG interface
**1**. CPS layer calls NAS-CPS api with ( CPS key /?/lag/lagID) and lagId to create ex:- bond0
**2**. NAS-CPS api would construct netlink message and send it to kernel to create the interface.
**3**. On successful creation NAS receives the netlink message along with its `ifindex` (NAS maintains mapping table is maintained between CPS `ladId` to kernel LAG`ifindex`).
**4**. Received netlink msg is parsed to call into SAI for creation of lag. SAI would generate `lagId` internally and report to NAS (NAS maintains mapping table between `ifindex` from kernel to SAI `lagId`).
> CPS `lagId` <===> kernel LAG `ifindex` 
> Kernel LAG `ifindex` <===> SAI `lagId` 
This mapping is stored in NAS dynamically, Further any member port added or delete are added to List. 
**5**. Received kernel if-index would be converted to npu id, port id to communicate to NDI<—>SAI.

