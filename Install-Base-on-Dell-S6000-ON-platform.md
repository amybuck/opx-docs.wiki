This information describes how to install the OpenSwitch Base NAS on the S6000-ON series.

## Requirements
- Dell ONIE-enabled device with ONIE pre-installed (supports S6000-ON series for this release)
- Base ONIE installer binary
- Base NAS host-adapter package

## Prerequisites
Verify you have connected the ONIE-enabled device correctly:

**1**. Connect a serial cable/terminal emulator to the system Console port and set at 115200, 8 data bits, and no parity.

**2**. Connect the Management port to the network to install and/or download a Base image.

> **NOTE**: The front panel ports that connect to the switching ASIC are not available in an ONIE installation.

See the _Getting Started Guide_ shipped with your specific device to locate the Console and Management ports.

##Install generic Base image

When you power up the ONIE-enabled device, the boot menu displays with the software pre-loaded on your system:

* **Install OS** — Installs a Base image offering both zero touch through DHCP or manual installation.
* **Rescue** — Provides access to troubleshoot or re-install an ONIE image.
* **Uninstall OS** — Deletes the contents of all disk partitions except ONIE.
* **Update ONIE** — Installs a new ONIE image.
* **Embed ONIE** — Formats an empty disk and installs ONIE.
* **Diag ONIE** — Runs system diagnostics.

> **NOTE**: If you have a current OS installed on your ONIE-enabled device, use the **Uninstall OS** option before starting installation of the Base image.

### Automatic installation
You can automatically (zero-touch) install a Base image using the ONIE discovery process (see [Software Image Discovery](https://github.com/opencomputeproject/onie/wiki/Design-Spec-SW-Image-Discovery)). Before you start installation, ensure that the image file follows the naming convention required for ONIE auto-discovery. The image filename must start with the keyword "onie-installer".

### Manual installation
If the DHCP server not available, there are a number of other ways to install the Base image. This information describes how to install a Base image over a network. 

To start installation, you need the IP address of the Management interface, along with the IP address and path of the ONIE image. If an IP address for the Management interface is not found when the switch boots, 192.168.3.10 is automatically assigned by default.

**1.** Store the Base image on an HTTP/TFTP/FTP server.

**2.** Power up the switch and boot ONIE.

**3.** Select `ONIE: Install` for automatic-discovery or `ONIE: Rescue` for manual installation.

**4.** (Optional) Stop the ONIE discovery process if using manual installation.  

    $ onie-discovery-stop
          
**5.** (Optional) Configure the Management port IP address.  

    $ ifconfig eth0 <ipaddress> netmask <mask>

**6.** (Optional) Install the Base image on the switch.  

    $ onie-nos-install https://dell-networking.bintray.com/opx-images/opx-onie-installer/1.0/onie-installer-x86_64.bin

> **NOTE**: If you are using a hostname instead of an IP address, don't forget to add the DNS server. 
  
    $ echo "nameserver 8.8.8.8" > /etc/resolv.conf

The ONIE software automatically reboots the switch. You are now ready to install Base NAS host-adapter packages.

## Install Base NAS host-adapter packages
Before installing Base host-adapter packages, configure the IP address for the Management port (if not previously configured).

    $ ifconfig eth0 <ipaddress> netmask <mask>

You can use two methods to install Base NAS host-adapter packages:

* Transfer all packages to the local device file system, and install them using regular Linux tools (`dpkg`, `apt-get`), OR
* Install from an external/remote Base NAS host-adapter package repository.

### Base NAS host-adapter repository
**1.** Configure _/etc/apt/sources.list_ to point to the external Base host-adapter package repository.

    deb https://dell-networking.bintray.com/base-apt jessie main

**2.** Update and install the package.

    $ sudo apt-get update
    $ sudo apt-get install opx-dell-s6000

**3.** Log into the switch with **admin** as the default username and password. See [Operations and commands](https://github.com/amybuck/opx-docs/wiki/Operations-and-commands) for more information.
