The NAS routing subsystem provides the functionality for Layer 3 routing and data base for forwarding information base to program routing information into NPU via the SAI and SDKs.

NAS-L3 routing components include:
- Northbound Interface with CPS APIs
- Core NAS-L3 Routing functionality
- L3-NDI(Network Device Interface) Layer in Lower HAL
- Southbound Interface to SAI APIs

## NAS routing functionality
- Handles the Generic Routing Forwarding Information Base(FIB)
- Maintains Direct Routes, Host routes and recursive routes and their dependencies
- Resolves the routes based on ARP resolution, host routes, recursive dependencies
- Adjusts the FIB actions for ACTION_DROP, TRAPCPU, ACTION_FORWARD based route resolution.
- Layer 3 ECMP Load balancing (Max: 64 paths, Def: 16 paths) along with Layer 2 weighted ECMP provided by other modules.
- Provides route and nexthop reachability information to other interested applications
- Interfaces with NDI Layer
- Handles the CPS object messages for get/set, pub/sub from CPS interface for Routes and Next Hop information , ARP/NDP informaiton from user applications and provides notification service to them.
- Handles the CPS object messages from any route table manager and programs them to Linux kernel using Native Linux Netlink APIs.

NAS Routing module is dedicated to handling the FIB related functionality in the hald daemon. NAS Routing module gets Layer3 route information (IP address to nexthop information using CPS model).

NAS gets informed about different types of routes and host route updates of Address Resolution Protocol(ARP) related netlink messages from kernel via CPS API model (which get the events from kernel using Linux db calls) and maintains the Forwarding Information Base(FIB) database and updates the hardware host route table entries via SAI routing API interface .

SAI Routing will perform the functionality of interfacing with NPU/SDK and hardware table management.

NAS Routing also performs L3 FIB functionality related to recursive-resolution, equal-cost-multiple-path [ECMP], failover, configuration and objects collection via CPS interface for clearing of hardware tables, show and debug functions.

NAS Routing Thread receives Routes and Next Hop information from CPS event service. Following is the list of CPS object attribute messages: 1. Route add 2. Route delete 3. Next Hop add 4. Next Hop delete 5. Clear Routes

NAS RoutingThread receives ARP resolution information via from ARP/NDP netlink messages via CPS event service. List of CPS object attributes: 1. ARP Resolved 2. ARP Resolving 3. ARP Unresolved 4. ARP Deleted

The NAS routing module builds the complete information of all the route entries information called “Forwarding Table database” for programming hardware by merging information from FIB’s local unicast route database and ARP database.

For certain routes, the next hop given by netlink database interface may have corresponding next-hop information received from database via Kernel ARP Table and for certain routes it may not.

For each route entry, if the next hop does not directly map to an ARP table’s node then NAS Routing Thread performs look up of next hop IP address in the unicast route database to find the best route. If the next hop of the best route maps to an ARP node, then recursive resolution is successful else the next hop IP address of the best route is looked up recursively to maximum recursive depth or until a resolved ARP entry is found.

The NAS routing module has few logical sub-task functions: 
- Route resolution sub task which handles Loose Next-hops and explicit next-hops (host routes with L2 information and port information from ARP information)
- ARP/NDP Management sub task
- Programming NPU via SAI APIs
- Performing configuration/show commands using object model

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_l3.png)

NAS-Routing functionality is implemented using a few threads.

### Main thread
- Handles the CPS object messages from CPS interface for Routes and Next Hop information and ARP/NDP information. This information is fed to CPS event service via Linux netlink interface.
- Handles routing service requests from northbound via CPS inteface for applications such as PBR, ERSPAN, Mirror and Sflow. These applications invoke CPS APIs to do get/set and publish/subscribe to the NAS Routing.
- Performs Route lookups, Nexthop lookup, route/nexthop object tracking, configuration/show commands (FIB Table entries, next-hop entries, ECMP count) and book keeping tasks.

### Next-hop thread
- The main function of this thread is to walk through the route database (radix tree of the route) and resolves recursive and simple routes based on nexthop resolution.
- Host routes are ARP resolved and installed into hardware by calling SAI APIs.
- During the process of resolution of nexthop, any dependent resolved routes checked are programmed into hardware using NDI/southbound SAI interface.

### Direct route thread
The main function of this thread is to walk through the route database (radix tree of the route) and resolves recursive and simple routes. During route resolution, resolved routes are programmed into hardware using NDI/southbound SAI interface.

## Services provided via the CPS interface
- Configuration of NPU forwarding table modes,configuration of ECMP size, ECMP hash.
- Show/clear commands for FIB Table entries, nexthop entries, ECMP count.
- Notification service to clients such as PBR, ERSPAN,sflow for monitoring reachability of Routes and Next hops and also for provide lookup service on them, notification of the next-hop state(reachable, down, up) withh tracking id using its own Object Tracking functionality.
- Get/Set of routes, next-hop/host entries into FIB for Linux kernel netlink events or applications such as special RTM which needs to program routes into NAS.

## NAS-routing layers

![](https://github.com/amybuck/opx-docs/blob/master/images/nas_l3_2.png)

- Upper-HAL routing (NAS)
  - Handles the Generic Routing Forwarding Information Base(FIB)
  - Maintains Direct Routes, Host routes and recursive routes and their dependencies
  - Resolves the routes based on ARP resolution, host routes, recursive dependencies
  - Adjusts the FIB actions for ACTION_DROP, TRAP_CPU, ACTION_FORWARD based on route resolution
  - CPS APIs to interface with Northbound Amazon River and third-party applications

- Lower HAL routing
  - Handles NDI Layer
  - Handles NPU programming for L3 routing (separate for each NPU vendor) and any NPU Routing specific databases (like hardware egress object management etc).
  - Hal-lower-hal APIs for routing has Generic Routing API definitions that each NPU Vendor can use to adhere to our Lower HAL.

- Southbound NDI will interface with Switch Abstraction Layer(SAL) which SAI Implementation based on open source SAI APIs and Vendor SDK.