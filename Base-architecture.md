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