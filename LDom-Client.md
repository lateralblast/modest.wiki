
LDoms are a hypervisor based virtualisation technology that runs on sun4v based
hardware (e.g. T series machines).

In the case of LDoms, the server commands for LDom (VM) creation are run on the
host server. The OS deployment and client commands are run on the Deployment
Server. While it's possible to run the deployment services on the host machine
it is recommended that they are run in a VM (or LDom) so they can be moved around
more easily.

In the case of LDoms the host needs to be Solaris 11 on SPARC. Refer to the
Oracle documentation regarding the hardware support matrix. The Deployment server
itself can run on either x86 or SPARC. As LDoms support Solaris 10 or 11, the
client OS can be deployed via either Jumpstart or AI.

The commands are split into three types:

- Server configuration
  - Creation of Control and Guest Domains (performed on the host)
  - Creation of OS deployment repository (performed on the Deployment Server)
- Client creation
  - Creating client LDoms
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section refers to the client related commands. For the server related
commands refer to the [LDom Server Examples](LDom-Server).

LDom Configuration Examples
---------------------------

List Guest Domains:

```
./modest.rb --action list --vm gdom
```

Configure Guest Domain:

```
./modest.rb --action create --mode client --name sol11u01gd01
```

Start a Guest Domain:

```
./modest.rb --action start --name sol11u01gd01 --vm gdom
```

Stop a Guest Domain:

```
./modest.rb --action stop --name sol11u01gd01 --vm gdom
```

Set auto-boot to false:

```
./modest.rb --action set --param auto-boot --value false --name sol11u01gd01 --vm gdom
```

Show Guest Domain information:

```
./modest.rb --action show --name sol11u01gd01 --vm gdom
```

LDom Configuration
------------------

List Guest Domains:

```
./modest.rb --action list --vm gdom

Available Guest Domains:
sol11u01gd01 00:14:4f:fa:9d:09
```

Configure Guest Domain:

```
./modest.rb --action create --mode client --method ldom --name sol11u01gd01 --verbose

Information:    Running in verbose mode
Information:    Home directory /root
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.198
Information:    Setting client name to sol11u01gd01
Information:    Setting install type to text based
Information:    Setting publisher port to 10081
Information:    Setting publisher host to 10081
Setting:        Solaris version of zone to same as host [5.11]
Checking:       Guest domain sol11u01gd01 doesn't exist
Executing:      ldm list |grep sol11u01gd01
Domain Cryptographic Units? [ 1 ]
Setting:        Parameter gdom_mau to 1
Guest Domain Virtual CPUs? [ 8 ]
Setting:        Parameter gdom_vcpu to 8
Guest Domain Memory? [ 4G ]
Setting:        Parameter gdom_memory to 4G
Guest Domain Disk? [ /ldoms/sol11u01gd01/vdisk0 ]
Setting:        Parameter gdom_disk to /ldoms/sol11u01gd01/vdisk0
Guest Domain Disk Size? [ 10G ]
Setting:        Parameter gdom_size to 10G
Creating:       Guest domain disk /ldoms/sol11u01gd01/vdisk0 for client sol11u01gd01
Executing:      mkfile -n 10g /ldoms/sol11u01gd01/vdisk0
Checking:       Virtual Disk Server device doesn't already exist
Executing:      ldm list-services |grep 'primary-vds0' |grep 'sol11u01gd01_vdisk0'
Adding: Disk device to Virtual Disk Server
Executing:      ldm add-vdsdev /ldoms/sol11u01gd01/vdisk0 sol11u01gd01_vdisk0@primary-vds0
Creating:       Guest domain sol11u01gd01
Executing:      ldm add-domain sol11u01gd01
Adding: vCPUs to Guest domain sol11u01gd01
Executing:      ldm add-vcpu 8 sol11u01gd01
Adding: Memory to Guest domain sol11u01gd01
Executing:      ldm add-memory 4G sol11u01gd01
Adding: Network to Guest domain sol11u01gd01
Executing:      ldm add-vnet vnet0 primary-vsw0 sol11u01gd01
Adding: Disk to Guest domain sol11u01gd01
Executing:      ldm add-vdisk vdisk0 sol11u01gd01_vdisk0@primary-vds0 sol11u01gd01
Binding:        Guest domain sol11u01gd01
Executing:      ldm bind-domain sol11u01gd01
```

Unconfigure Guest Domain:

```
./modest.rb --action delete --mode client --method ldom --name sol11u01gd01 --verbose

Information:    Running in verbose mode
Information:    Home directory /root
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.198
Information:    Setting client name to sol11u01gd01
Information:    Setting install type to text based
Information:    Setting publisher port to 10081
Information:    Setting publisher host to 10081
Setting:        Solaris version of zone to same as host [5.11]
Checking:       Guest domain sol11u01gd01 exist
Executing:      ldm list |grep sol11u01gd01
Output:         sol11u01gd01     bound      ------  5000    8     4G
Stopping:       Guest domain sol11u01gd01
Executing:      ldm stop-domain sol11u01gd01
Output:         LDom sol11u01gd01 is already stopped
Binding:        Guest domain sol11u01gd01
Executing:      ldm unbind-domain sol11u01gd01
Removing:       Disk sol11u01gd01_vdisk0 from Virtual Disk Server
Executing:      ldm remove-vdisk sol11u01gd01_vdisk0 sol11u01gd01
Output:         vdisk named sol11u01gd01_vdisk0 not found
Output:         Failed to remove vdisk instance
Removing:       Guest domain sol11u01gd01
Executing:      ldm remove-domain sol11u01gd01
Removing:       Disk /ldoms/sol11u01gd01/vdisk0
Executing:      rm /ldoms/sol11u01gd01/vdisk0
```
