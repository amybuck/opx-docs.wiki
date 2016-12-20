The NAS Layer 2 media access control (MAC) module provides L2 FDB-related services and port security features requested by the applications. 

The NAS L2 module facilitates the following services:

- Managing the MAC address table
  - Configure the aging time for dynamic FDB entries 
  - Configure static MAC address 
  - Clear MAC address table of dynamic/sticky entries (per entry/all/interface/VLAN) 
  - Provide the contents MAC address table 
- Handling callback for MAC Learn/Age/Flash notification, maintaining software cache of FDB table 
- MAC move detection / notification 
- Layer 2 port security features
  - Configure MAC learning-limit for interfaces (set an upper limit on the number of MAC address can be learned on an interface/VLAN) 
  - Implement the functionality (dynamic/sticky) and facilitate to execute different actions for learning limit violation (station move/no station move) 
  - Recovering from Learning limit and station move violation error state for normal operation

The following shows the module interfaces with netlink message (interface and FDB related) to communicate to the kernel.

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_mac.png)

NAS L2 MAC module provides L2 FDB related services - it registers the callback handler for MAC learn/age notification from SAI.

This needs to maintain a software cache for L2 FDB table for handling the various pieces of functionality it provides. There will be separate tables maintained for static/learned FDB entries.

This design maintains the features/tables of the kernel as much as possible close to the Dell Offering. This depends on the availability and capability of the L2 features available in the kernel.

The learned MAC addresses at forwarding path will not be pushed to kernel FDB table though it is maintained in software cache.

This module needs to interface with netlink messages (for interface/FDB related) and mainly is interested to `RTM_NEWNEIGH`/`RTM_DELNEIGH` type messages.