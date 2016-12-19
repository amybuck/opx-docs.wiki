This information describes the programmability features using the CPS infrastructure. Also included is an introduction to basic concepts, YANG data modeling used for programming and the structure of applications, and using template applications and examples.

##  Control plane services
The CPS supports the definition of a well-defined, data-centric application programming interface (API) that allows custom applications to interact with CPS services. Applications can also use the CPS API to communicate with one another.

The following lists the CPS features:

- A distributed framework for application interaction
- Database-like API semantics for create, delete, set, commit, and get operations
- Publish/subscribe semantics
- Object addressability based on object keys
- Introspection

## Client and server applications
Client applications operate on objects and subscribe to events published by server applications, while server applications register for the ownership of objects and implement operations (object create, set, get, and delete)

To understand how the CPS infrastructure operates, consider a very basic temperature control (TC) application. It shows how the CPS object model disaggregates client and server applications. The client is the TC application, and the server is the platform adaptation service (PAS) component.

[insert image]

The TC application increases the speed of a system fan when the value reported by a temperature sensor exceeds a pre-defined high threshold — it decreases the fan speed when the temperature falls below another (lower) threshold. 

The TC application needs to subscribe to temperature threshold crossing events published by the PAS, and invoke a set request to change the speed of the fan object. Neither the TC application nor the PAS are part of the CPS infrastructure — they function as user applications of the CPS infrastructure.

## CPS concepts
> **NOTE**: Entities handled by the CPS infrastructure are called _objects_. The temperature sensor and the fan are both modeled as objects.

Objects have attributes such as temperature value (sensor object) and fan speed (fan object): 

- Applications can publish events — when and how events are generated is controlled by the application implementation. An application can publish an event when the value of an attribute changes, or when the value of an attribute crosses a threshold. 
- Applications can subscribe to (listen for) events. 
- Applications can make requests on objects using a set operation — service which registers for the ownership of the specific object category and performs the operation. 
- Provides database-like semantics — services that implement operations (object owners) do not necessarily persistently store attribute values.

The PAS registers for ownership of both the temperature sensor and fan object types. The PAS application periodically reads the value of a temperature sensor — when the temperature is greater than a pre-defined threshold, the PAS creates an over-temperature event.

The event contains the identity of the temperature sensor object, and possibly the new temperature value. The PAS publishes the event using one of the CPS API functions. The CPS infrastructure determines the applications that have subscribed for the event and object type, and provides the applications (TC application) with the contents of the event.

The publisher of the event (PAS) does not have any knowledge of the applications that have subscribed for an event, and the subscriber application (TC application) has no knowledge of the application that has published the event. When the TC application receives the temperature event, it increases the fan speed — it creates a simple transaction in which a set operation requests a change in the speed attribute value of the fan object.

The CPS API functions perform the transaction. When the transaction is committed, the CPS infrastructure finds the owner of the fan object category — the application that has registered to execute operations requested for fan objects (PAS). The CPS infrastructure invokes the function registered by PAS to execute the set operation for fans. PAS simply invokes the set operation for low-level fan speed provided by the system device interface (SDI), which acts on the fan hardware and changes its speed.

## Object keys
The concept of a key is central to the CPS infrastructure — all objects require a key. An application uses a key to:

- Register for object events
- Perform get requests
- Perform transactions

A key has two components:
- A fixed key component represented as a sequence (array) of numeric values
- An optional (dynamic) key component

### Fixed component of key
The fixed part of a key consists of a qualifier (target, observed, real-time), and attribute identifiers that describe the object name and hierarchy.

| Qualifier | C enum SymbolC enum | String FormSTr | Applicability | Description |
|------|------|------|------|------|
| Target | `cps_api_qualifier_TARGET` | target | Configurable attributes | Current running configuration |
| Observed | `cps_api_qualifier_OBSERVED` | observed | Configurable attributes and hardware status attributes | Configuration applied to hardware components or current status (provided by monitoring service and can be cached) |
| Realtime | `cps_api_qualifier_REALTIME` | realtime | Hardware status attributes and hardware counters | Request values immediately queried from hardware (no caching) |
| Registrations | `cps_api_qualifier_REGISTRATION` | objreg | Internal to CPS infrastructure | Qualifier used when publishing events associated to object registrations |
| Proposed | `cps_api_qualifier_PROPOSED` | proposed | Not applicable | Reserved |

Keys can be represented in binary form (byte arrays) or string form. Use a string form (name alias) to represent a key in scripting. For example, a numerical representation (entered as a string) of a key is 1.34.2228241.2228246.2228236 — the corresponding name alias is `target/base-ip/ipv4/vrf-id/ifindex`.