A bond interface can be configured for high availability redundancy or for load sharing, which increases connection throughput above that which is possible using one physical interface. The NAS-L2 LAG acts as enabler/uniform interface between the NPU/kernel and the architecture upper layers LAG/LACP feature. 

The design of the NAS module for LAG should consider both Dell NHetworking OS offering and opening offering — there should not be any change in NAS L2 if the LAG feature is exercised via the Dell CLI or Linux utilities. To enable this, both the Dell offering and open offering use link aggregation (bonding) implementation support in the Linux kernel.

## Compliance to standards
LAG complies to the IEEE 802.3ad (prior 2008) standard. See [http://standards.ieee.org/findstds/standard/802.1AX-2008.html](http://standards.ieee.org/findstds/standard/802.1AX-2008.html) for more information.

## Network diagram
The following shows the top level view for LAG functionality in the NAS layer.

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_lag2.png)

## Design overview
**1**. NAS registers for all the notification from kernel for interface specific operations and they are received into NAS when an operation is triggered.

**2**. When NAS L2 receives a CPS operaiton (set, create, delete) NAS L2 LAG module will construct netlink msgs to send them to kernel for LAG specific operations ( Create/Del/Add/Rem).

**3**. On receiving the netlink messages NAS parses it to LAG module in NAS and calls appropriate SAI API’s into SDK.

NAS L2 LAG is part of interface object with sub-interface type (LAG). Transport layer between LAG and other objects in the system would be via CPS layer (CPS functional specification). Events/notifications are sent to other objects using CPS API pub-sub model.

### Create LAG interface
**1**. CPS layer calls NAS-CPS API with (CPS key /?/lag/lagID) and lagId to create _bond0_.

**2**. NAS-CPS API constructs netlink message and send it to kernel to create the interface.

**3**. On successful creation, NAS receives the netlink message along with its `ifindex` (NAS maintains mapping table is maintained between CPS `ladId` to kernel LAG`ifindex`).

**4**. Received netlink msg is parsed to call into SAI for creation of lag. SAI would generate `lagId` internally and report to NAS (NAS maintains mapping table between `ifindex` from kernel to SAI `lagId`). The following mapping is stored in NAS dynamically — any member port added or delete are added to List. 

> CPS `lagId` <===> kernel LAG `ifindex` 

> Kernel LAG `ifindex` <===> SAI `lagId` 

**5**. Received kernel if-index would be converted to npu id, port id to communicate to NDI<—>SAI.

### Add member to LAG interface
**1**. CPS layer calls NAS-CPS api with interface ifmindex ( CPS key /?/lag/port/`lagId`) to add the interface to Lag _bond0_.

**2**. NAS-CPS API constructs netlink message and send it to kernel to add the member to the LAG interface.

**3**. On successful creation, NAS receives the netlink message as port is added as slave to bond master and mapping is updated in NAS with the port addition.

**4**. SAI `lagId` is retrieved from bond master kernel `ifindex` for the salve added and program into NPU trunk group (SAI API’s are used).

### Delete member to LAG interface
**1**. When port to be removed from LAG group, CPS API is called with (CPS key /?/lag/port/`lagId`).

**2**. NAS-CPS API constructs netlink message and send it to kernel to delete the member to the LAG interface.

**3**. On successful delete, NAS receives the netlink message as port is deleted as slave to bond master and mapping is updated in NAS with the port deletion.

**4**. SAI `lagId` is retrieved from bond master kernel `ifindex` for the salve deleted and program into NPU trunk group (SAI APIs are used).

### Delete LAG interface
**1**. When a LAG group is to be deleted, CPS API is called with (CPS key /?/lag/`lagId`).

**2**. NAS-CPS API constructs netlink message and send it to kernel to delete the interface. This ensures all the slave associated to LAG is removed from kernel.

**3**. Notifications received on deletion of LAG group into NAS updates mapping table to remove the bond master and its associated points initialize.

**4**. SAI `lagId` is retrieved from bond master kernel `ifindex` and program NPU to delete the ports from trunk group and its trunk ID (SAI APIs are used).

The following shows the functional flow/interaction of the LAG module from CPS to the SAI.

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_lag.png)