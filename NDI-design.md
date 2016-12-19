NDI provides a very thin shim layer to NAS feature components for converting NPU ID and port ID into SAI instance and the SAI port ID. NDI creates per NPU database which contains NPU specific information such as NPU vendor type and its platform specific capabilities. 

Many platform specific capabilities are stored in the configuration files which are read and stored in the NDI NPU database during initialization time. NDI subscribes for platform-specific events like SFP/QSFP OIR events or platform events which requires NPU configuration update. NDI will have separate repo and it contains different files containing NDI APIs for each of the feature set.

## Initialization
SAI currently supports only single NPU instance. The following initialization steps are only valid for single NPU platforms. NDI initialization details are based on the sequence diagram for SAI initialization mentioned in the SAI design document.

**1**. NDI initializes the NPU configuration tables based on the configuration files, and the configuration provided from the upper layer.

**2**. There are two options of linking the SAI library with the NDI:

  - Dynamic linking - based on the platform and NPU type, NDI links to the appropriate SAI library
  - Static linking - the makefile is modified to link the SAI library with NDI statically based on the platform type

**3**. 