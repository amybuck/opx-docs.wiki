This information describes how Base provides an abstraction of hardware devices for network switching platforms in a Linux environment. Each component implements as set of well-defined APIs using full software modularity with hardware and software platform abstractions.

## Components
- Linux infrastructure
- Control plane services (CPS)
- Network adaptation services (NAS)
- Switch abstraction interface (SAI)
- Platform adaptation service (PAS)
- System device interface (SDI)
- Platform description infrastructure
- Application and tools

## Linux infrastructure
The Linux infrastructure consists of a collection of services, libraries, and utilities pre-installed in an OpenSwitch generic image. Together with the Linux kernel, these components provide the foundation for the implementation of the OpenSwitch Base NAS host-adapter software components.

## Control plane services
The CPS provides an object-centric framework that mediates interactions between applications, and enables user applications to interact with software components. The CPS defines two types of application roles - clients and servers.

Client applications execute, create, set, get, and delete operations on individual objects or lists of objects. Server applications execute operations requested by client applications. Because client applications operate on objects, they do not need to be aware of the location or name of the server application that executes a requested operation.