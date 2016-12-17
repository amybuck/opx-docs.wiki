This information describes how to build an ONIE-compatible network operating system (NOS) installer image for network devices, and also build Docker images running inside the NOS.

## Build environment recommendations
- Intel multi-core system
- Ubuntu 16.04 or later (desktop edition with Python installed)
- 20G of available free disk space
- Bash or csh commands

## Prerequisites
**1**. Build environment — Use the [Dockerfile] (preferred) or Debian Jessie and manually install packages appearing in the Dockerfile.

**2**. Linux kernel with switch drivers — Build the [opx-linux-kernel] project and copy the output `.deb` file into the *./deps* directory.

**3**. initramfs-tools with loop device support — Run the script to build the `.deb` file into the *./deps* directory.

    ./get_deps.sh
    
**4**. Fetch the git submodule — If there is no files under `./docker-base`, you must manually fetch the submodule.

    git submodule update --init --recursive

## Build NOS installer image

    ./build_debian USERNAME PASSWORD_ENCRYPTED && ./build_image.sh
    
The user name is 'admin' and the password is 'YourPaSsWoRd'.

    ./build_debian.sh "admin" "$(perl -e 'print crypt("YourPaSsWoRd", "salt"),"\n"')" && ./build_image.sh

The root is disabled, but the created user could sudo.

## Build Docker images

    ./build_docker.sh docker-sswsyncd
    ./build_docker.sh docker-database
    ./build_docker.sh docker-bgp
    ./build_docker.sh docker-snmp
    ./build_docker.sh docker-lldp
    ./build_docker.sh docker-basic_router

## OpenSwitch build system
TBD