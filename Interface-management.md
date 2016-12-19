The NAS port management feature consists of managing physical ports and providing logical resources for applications to use.

[insert image]

- NAS Port Management exposes the `dell-base-phy-interface.yang` model to clients. Through this model, applications are given access to NPU port resources.
- Users will generally add and delete “Interfaces” using physical port objects.
- Advanced users may also split a single front panel port into multiple physical ports. This operation is called breakout. There is also the opposite operation called _breakin_.
- To breakout or _breakin_ a port, a user must first delete all of the _interfaces_ associated with the physical ports that are effected. Users can check the front panel port object to determine which hardware ports are related to the physical port and then map these hardware ports into physical ports which then can be mapped to interfaces.

## Interface objects
### Front panel port
This object model provides a list of all front panel ports in the system that are known to NAS. Key - the Key for these objects is Unit, Slot, Front Panel Port.

| Name | Description |
|------------|-------------|
| unit-id | Chassis that contains the front panel port information |
| slot-id | Contains the hardware port ID |
| front-panel-port | Front panel port number |
| media-id | PAS media ID for the interface - can be used to query the PAS to retrieve port information |
| port | List of hardware ports the front panel contains - ports can be mapped to NAS ports through the physical port model |
| control-port | Front panel control port - this special port takes any breakout/breakin requests |
| default-name | Suggested name for the front panel port interfaces |
