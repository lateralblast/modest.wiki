

Jumpstart is the OS deployment technology for Solaris 10 and earlier.

Client configuration commands are run on the Deployment server. Client VM
creation commands are performed on the host.

The commands are split into three types:

- Server configuration
  - Creating OS deployment repositories from the OS installation media (ISOs)
- Client creation commands
  - Client VM creation
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section deals with client related commands. For the server related commands
refer to the [Jumpstart Server Examples](Jumpstart-Server).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

Jumpstart Client Examples
-------------------------

Create Jumpstart client:

```
./modest.rb --action create --mode client --method jumpstart --name sol10u11vm01 --mac 00:50:56:26:92:d8 --arch i386 --ip 192.168.1.193
```

Create Jumpstart client (use default values):

```
./modest.rb --action create --mode client --method jumpstart --name sol10u11vm01 --mac 00:50:56:26:92:d8 --arch i386 --ip 192.168.1.193 --defaults
```

Delete Jumpstart client:

```
./modest.rb --action create --mode client --method jumpstart --name sol10u11vm01
```

Jumpstart Client Configuration
------------------------------

Example Jumpstart sysidcfg file:

```
network_interface-e1000g0 { hostname-sol11u01vm03 default_route-192.168.1.254 ip_address-192.168.1.193 netmask-255.255.255.0 ipv6_protocol-no }
timezone-Australia/Victoria
system_locale C
terminal-sun-cmd
timeserver-localhost
root_password-1l9UlhW5sssddd
name_service-none
nfsv4_domain-dynamic
security_policy-none
auto_reg-disable
```

Example Jumpstart machine file:

```
install_type initial_install
cluster SUNWcall
partitioning explicit
pool rpool auto auto auto any
bootenv installbe bename sol_10_11_i386
```

Example Jumpstart rules file:

```
karch i386 - machine.sol11u01vm03 -
```

Example Jumpstart i386 PXE Configuration:

```
default 0
timeout 3
title Oracle Solaris
        kernel$ sol_10_11_i386/boot/multiboot kernel/$ISADIR/unix - install nowin -B keyboard-layout-US-English,install_media-192.168.1.191:/export/repo/sol_10_11_i386,install_config-192.168.1.191:/export/repo/sol_10_11_i386/clients/sol10u11vm01,sysid_config-192.168.1.191:/export/repo/sol_10_11_i386/clients/sol10u11vm01
        module$ sol_10_11_i386/boot/$ISADIR/x86.miniroot
```

Jumpstart Client Creation
-------------------------

Example Jumpstart client creation:

```
./modest.rb --action create --mode client --method jumpstart --name sol10u11vm01 --mac 00:0C:29:FA:0C:7F --arch i386 --ip 192.168.1.195 --service sol_10_11 --defaults --verbose

Information:    Running in verbose mode
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.191
Information:    Setting apache allow range to 192.168.1
Information:    Setting client name to sol10u11vm01
Information:    Setting service name to sol_10_11
Information:    Client ethernet MAC address is 00:0C:29:FA:0C:7F
Information:    Setting install type to text based
Information:    Setting publisher port to 10081
Information:    Setting publisher host to 10081
Information:    Client IP address is 192.168.1.195
Information:    Setting architecture to i386
Information:    Setting answers to defaults
Warning:        No client model specified
Setting:        Client model to vmware
Checking:       Solaris Version
Executing:      ls /export/repo/sol_10_11_i386 |grep Solaris
Output:         Solaris_10
Checking:       Solaris release
Executing:      cat /export/repo/sol_10_11_i386/Solaris_10/Product/SUNWsolnm/reloc/etc/release |head -1 |awk '{print $4}'
Output:         1/13

Setting:        Parameter ip_address to 192.168.1.195
Setting:        ip_address to 192.168.1.195
Setting:        Parameter netmask to 255.255.255.0
Setting:        netmask to 255.255.255.0
Setting:        Parameter system_model to vmware
Setting:        system_model to vmware
Setting:        Parameter nic_model to e1000g0
Setting:        nic_model to e1000g0
Setting:        Parameter default_route to 192.168.1.254
Setting:        default_route to 192.168.1.254
Setting:        Parameter protocol_ipv6 to no
Setting:        protocol_ipv6 to no
Setting:        Parameter network_interface to e1000g0 { hostname-sol10u11vm01 default_route-192.168.1.254 ip_address-192.168.1.195 netmask-255.255.255.0 protocol_ipv6-no }
Setting:        network_interface to e1000g0 { hostname-sol10u11vm01 default_route-192.168.1.254 ip_address-192.168.1.195 netmask-255.255.255.0 protocol_ipv6-no }
Setting:        Parameter timezone to Australia/Victoria
Setting:        timezone to Australia/Victoria
Setting:        Parameter system_locale to C
Setting:        system_locale to C
Setting:        Parameter keyboard to US-English
Setting:        keyboard to US-English
Setting:        Parameter terminal to sun-cmd
Setting:        terminal to sun-cmd
Setting:        Parameter password to XXXX
Setting:        password to XXXX
Setting:        Parameter root_password to $1$0hWu36TD$ovNex5wQBOSyBoYWO5TPY0
Setting:        root_password to $1$0hWu36TD$ovNex5wQBOSyBoYWO5TPY0
Setting:        Parameter timeserver to localhost
Setting:        timeserver to localhost
Setting:        Parameter name_service to none
Setting:        name_service to none
Setting:        Parameter nfs4_domain to dynamic
Setting:        nfs4_domain to dynamic
Setting:        Parameter security_policy to none
Setting:        security_policy to none
Setting:        Parameter auto_reg to disable
Setting:        auto_reg to disable

Creating:       Sysid file /export/repo/sol_10_11_i386/clients/sol10u11vm01/sysidcfg for sol10u11vm01

Setting:        Parameter root_disk_id to any
Setting:        root_disk_id to any
Setting:        Parameter mirror_disk to no
Setting:        mirror_disk to no
Setting:        Parameter memory_size to 1g
Setting:        memory_size to 1g
Setting:        Parameter disk_size to auto
Setting:        disk_size to auto
Setting:        Parameter dump_size to auto
Setting:        dump_size to auto
Setting:        Parameter install_type to initial_install
Setting:        install_type to initial_install
Setting:        Parameter system_type to server
Setting:        system_type to server
Setting:        Parameter cluster to SUNWCall
Setting:        cluster to SUNWCall
Setting:        Parameter disk_partitioning to explicit
Setting:        disk_partitioning to explicit
Setting:        Parameter root_fs to zfs
Setting:        root_fs to zfs
Setting:        Parameter rpool_name to rpool
Setting:        rpool_name to rpool
Setting:        Parameter zfs_layout to rpool auto auto auto any
Setting:        zfs_layout to rpool auto auto auto any
Setting:        Parameter zfs_bootenv to installbe bename sol_10_11_i386
Setting:        zfs_bootenv to installbe bename sol_10_11_i386

Creating:       Machine file /export/repo/sol_10_11_i386/clients/sol10u11vm01/machine.sol10u11vm01 for sol10u11vm01

Creating:       Rules file /export/repo/sol_10_11_i386/clients/sol10u11vm01/rules for sol10u11vm01
Created:        PXE menu file /etc/netboot/menu.lst.01000C29FA0C7F:
default 0
timeout 3
title Oracle Solaris
        kernel$ sol_10_11_i386/boot/multiboot kernel/$ISADIR/unix - install nowin -B keyboard-layout-US-English,install_media-192.168.1.191:/export/repo/sol_10_11_i386,install_config-192.168.1.191:/export/repo/sol_10_11_i386/clients/sol10u11vm01,sysid_config-192.168.1.191:/export/repo/sol_10_11_i386/clients/sol10u11vm01
        module$ sol_10_11_i386/boot/$ISADIR/x86.miniroot
Checking:
         If DHCPd configuration contains sol10u11vm01
Executing:      cat /etc/inet/dhcpd4.conf | grep 'sol10u11vm01'
Information:    Setting date string to Sun_Jan_05_10_13_04_UTC_2014
Archiving:      File /etc/inet/dhcpd4.conf to /opt/modest/backupdhcpd4.conf.Sun_Jan_05_10_13_04_UTC_2014
Executing:      cp /etc/inet/dhcpd4.conf /opt/modest/backupdhcpd4.conf.Sun_Jan_05_10_13_04_UTC_2014
Refresh:        Service svc:/network/dhcp/server:ipv4
Executing:      svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
Removing:       Existing rules.ok file for client sol10u11vm01
Executing:      rm /export/repo/sol_10_11_i386/clients/sol10u11vm01/rules.ok
Checking:       Sum for rules file for sol10u11vm01
Executing:      cd /export/repo/sol_10_11_i386/clients/sol10u11vm01 ; sum rules |awk '{print $1}'
Output:         2916
Checking:       Sum for rules file for sol10u11vm01
Executing:      cd /export/repo/sol_10_11_i386/clients/sol10u11vm01; cp rules rules.ok
```
