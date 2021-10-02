
Preseed is the OS deployment technology for Ubuntu based Linux.

Server commands are run on the Deployment Server. The client configuration
commands are run on the Deployment Server, and the client creation commands are
run on the host.

The commands are split into three types:

- Server configuration
  - Creating OS deployment repositories from the OS installation media (ISOs)
- Client creation
  - Creating client VMs.
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section refers to the server related commands. For the client related
commands refer to the [Subiquity Client Examples](Subiquity-Client).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

Subiquity Example Server Commands
---------------------------------

List all Subiquity ISOs:

```
./modest.rb --action list --type iso --method ci --dir /mnt/isos
```

List all Subiquity services:

```
./modest.rb --action list --method ci --mode server
```

Configure a Subiquity service (from ISO):

```
./modest.rb --action add --mode server --file /mnt/ISOs/linux/ubuntu/20.04/ubuntu-20.04.3-live-server-am
d64.iso
```

List Subiquity server Images/Instances:

```
./modest.rb --method ci --action list
```

Subiquity Server Usage Examples
-------------------------------

List Subiquity server Images/Instances:

```
./modest.rb --action list --type iso --method preseed

ISO file:       /export/isos/ubuntu-13.10-server-amd64.iso
Distribution:   ubuntu
Version:        13.10
Architecture:   x86_64
Service Name:   ubuntu_13_10_x86_64 (exists)

ISO file:       /export/isos/ubuntu-14.04-server-amd64.iso
Distribution:   ubuntu
Version:        14.04
Architecture:   x86_64
Service Name:   ubuntu_14_04_x86_64 (exists)

ISO file:       /export/isos/ubuntu-15.04-server-amd64.iso
Distribution:   ubuntu
Version:        15.04
Architecture:   x86_64
Service Name:   ubuntu_15_04_x86_64
```

Create a Ubuntu 20.04 Subiquity install service:

```
./modest.rb --action add --mode server --file /mnt/ISOs/linux/ubuntu/20.04/ubuntu-20.04.3-live-server-am
```
