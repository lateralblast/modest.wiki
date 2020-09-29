
Jumpstart is the OS deployment technology for Solaris 10 and earlier.

Server commands are run on the Deployment Server. Client configuration commands
are run on the Deployment Server, and client creation commands are run on the host.

The commands are split into three types:

- Server configuration
  - Creating OS deployment repositories from the OS installation media (ISOs)
- Client creation
  - Creating client VMs
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section refers to the server related commands. For the client related
commands refer to the [Jumpstart Client Examples](Jumpstart-Client)

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

Example Server Commands
-----------------------

Unconfigure Jumpstart service sol_10_11:

```
./modest.rb --action delete --method jumpstart --mode server --service sol_10_11
```

Configure Jumpstart services (if not repos exist, it will search /export/isos for valid repo isos to build repo):

```
./modest.rb --action create --method jumpstart --mode server
```

Jumpstart Server Creation
-------------------------

Setup Jumpstart Server:

```
./modest.rb --action create --method jumpstart --mode server --verbose

Information:    Running in verbose mode
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.191
Information:    Setting apache allow range to 192.168.1
Information:    Setting publisher port to 10081
Information:    Setting publisher host to 10081
Checking:       /export/isos
Getting:        /export/isos contents
Executing:      ls /export/isos/*.iso |grep "\-ga\-"
Output:         /export/isos/sol-10-u11-ga-sparc-dvd.iso
Output:         /export/isos/sol-10-u11-ga-x86-dvd.iso
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for sol_10_11_sparc
Executing:      cat /etc/apache2/2.2/httpd.conf |grep 'sol_10_11_sparc'
Output:         <Directory /export/repo/sol_10_11_sparc>
Output:         Alias /sol_10_11_sparc /export/repo/sol_10_11_sparc
Checking:       Directory /export/repo/sol_10_11_sparc/boot exists
Checking:       Boot server package is installed
Executing:      pkg info system/boot/network |grep Name |awk '{print $2}'
Output:         system/boot/network
Checking:       TFTP service is installed
Executing:      svcs -a |grep 'svc:/network/tftp/udp6:default'
Output:         online         Dec_29   svc:/network/tftp/udp6:default
Enable: Service svc:/network/tftp/udp6:default
Executing:      svcadm enable svc:/network/tftp/udp6:default ; sleep 5
Checking:       NFS exports file /etc/dfs/dfstab for /export/repo/sol_10_11_sparc
Executing:      cat /etc/dfs/dfstab | grep /export/repo/sol_10_11_sparc
Output:         share -F nfs -o ro,anon-0 /export/repo/sol_10_11_sparc
Checking:       NFS exports file /etc/dfs/dfstab for /export/repo/sol_10_11_sparc
Executing:      zfs set sharenfs-on rpool/export/repo/sol_10_11_sparc
Checking:       NFS exports file /etc/dfs/dfstab for /export/repo/sol_10_11_sparc
Executing:      zfs set share-name-sol_10_11_sparc,path-/export/repo/sol_10_11_sparc,prot-nfs,anon-0,sec-sys,ro-@192.168.1.0/24 rpool/export/repo/sol_10_11_sparc
Output:         name-sol_10_11_sparc,path-/export/repo/sol_10_11_sparc,prot-nfs,anon-0,sec-sys,ro-@192.168.1.0/24
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for sol_10_11_i386
Executing:      cat /etc/apache2/2.2/httpd.conf |grep 'sol_10_11_i386'
Output:         <Directory /export/repo/sol_10_11_i386>
Output:         Alias /sol_10_11_i386 /export/repo/sol_10_11_i386
Checking:       Directory /export/repo/sol_10_11_i386/boot exists
Checking:       Boot server package is installed
Executing:      pkg info system/boot/network |grep Name |awk '{print $2}'
Output:         system/boot/network
Checking:       TFTP service is installed
Executing:      svcs -a |grep 'svc:/network/tftp/udp6:default'
Output:         online         Dec_29   svc:/network/tftp/udp6:default
Enable: Service svc:/network/tftp/udp6:default
Executing:      svcadm enable svc:/network/tftp/udp6:default ; sleep 5
Checking:       NFS exports file /etc/dfs/dfstab for /export/repo/sol_10_11_i386
Executing:      cat /etc/dfs/dfstab | grep /export/repo/sol_10_11_i386
Output:         share -F nfs -o ro,anon-0 /export/repo/sol_10_11_i386
Checking:       NFS exports file /etc/dfs/dfstab for /export/repo/sol_10_11_i386
Executing:      zfs set sharenfs-on rpool/export/repo/sol_10_11_i386
Checking:       NFS exports file /etc/dfs/dfstab for /export/repo/sol_10_11_i386
Executing:      zfs set share-name-sol_10_11_i386,path-/export/repo/sol_10_11_i386,prot-nfs,anon-0,sec-sys,ro-@192.168.1.0/24 rpool/export/repo/sol_10_11_i386
```

List available ISOs:

```
./modest.rb --method jumpstart --action list --type iso
Checking:       /export/isos
ISO file:       /export/isos/sol-10-u11-ga-sparc-dvd.iso
Distribution:   Solaris
Version:        10_u11
Architecture:   sparc
Service Name:   sol_10_u11_sparc
ISO file:       /export/isos/sol-10-u11-ga-x86-dvd.iso
Distribution:   Solaris
Version:        10_u11
Architecture:   x86
Service Name:   sol_10_u11_x86
```
