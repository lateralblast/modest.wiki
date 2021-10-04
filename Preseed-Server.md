
Preseed is the OS deployment technology for Debian and Ubuntu based Linux.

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
commands refer to the [Preseed Client Examples](5.6.-Preseed-Client-Examples).

For client creation commands refer to either the [VirtualBox Examples](3.1.-VirtualBox-Examples)
or [VMware Fusion Examples](3.2.-VMware-Fusion-Examples).

Preseed Example Server Commands
-------------------------------

List all Preseed ISOs:

```
./modest.rb --action list --type iso --method preseed --dir /mnt/isos
```

List all Preseed services:

```
./modest.rb --action list --method ps --mode server
```

Configure a Preseed service (from ISO):

```
./modest.rb --action create --file /export/isos/ubuntu-13.10-server-amd64.iso
```

List Preseed server Images/Instances:

```
./modest.rb --action list --type service --method ps
```

Preseed Server Usage Examples
-----------------------------

List Preseed server Images/Instances:

```
./modest.rb --action list --type iso --method ps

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

Create a Ubuntu 14.10 Preseed install service:

```
./modest.rb --action create --file /export/isos/ubuntu-14.10-server-amd64.iso --type service --verbose

Information:    Running in verbose mode
Information:    Setting publisher host to 10081
Information     Running in server mode
Information:    Home directory /root
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Changing ownership of /opt/modest to 0
Executing:      chown -R 0 /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0 |grep net |head -1 |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.2.100
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Checking:       Status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         16:50:38 svc:/network/tftp/udp6:default
Checking:       Ptublisher is online
Executing:      pkg publisher | grep online
Output:         solaris                     origin   online F file:///export/repo/sol_11_2/
Information:    Setting apache allow range to 192.168.2 192.168.1.0
Checking:       Puppet user exists
Executing:      cat /etc/passwd |grep '^puppet'
Output:         puppet:x:40:40:Puppet Admin:/etc/puppet:/bin/false
Checking:       Service master
Executing:      svcs -a |grep 'master' |grep puppet
Output:         online         16:38:54 svc:/application/puppet:master
Checking:       Service agent
Executing:      svcs -a |grep 'agent' |grep puppet
Output:         online         16:38:52 svc:/application/puppet:agent
Warning:        Destroying ZFS filesystems
Information:    Not running in windowed mode
Information:    Using ISO /export/isos/ubuntu-14.10-server-amd64.iso
Checking:       DHCPd config for subnet entry
Executing:      cat /etc/inet/dhcpd4.conf | grep 'subnet 192.168.2.0'
Output:         subnet 192.168.2.0 netmask 255.255.255.0 {
Checking:       DHCPd config for subnet entry
Executing:      cat /etc/inet/dhcpd4.conf | grep 'subnet 192.168.2.0'
Output:         subnet 192.168.2.0 netmask 255.255.255.0 {
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for ubuntu_14_10_x86_64
Executing:      cat /etc/apache2/2.2/httpd.conf |grep '/ubuntu_14_10_x86_64'
Archiving:      Apache config file /etc/apache2/2.2/httpd.conf to /etc/apache2/2.2/httpd.conf.no_ubuntu_14_10_x86_64
Executing:      cp /etc/apache2/2.2/httpd.conf /etc/apache2/2.2/httpd.conf.no_ubuntu_14_10_x86_64
Adding:         Directory and Alias entry to /etc/apache2/2.2/httpd.conf
Copying:        Apache config file so it can be edited
Executing:      cp /etc/apache2/2.2/httpd.conf /tmp/httpd.conf ; chown 0 /tmp/httpd.conf
Updating:       Apache config file
Executing:      cp /tmp/httpd.conf /etc/apache2/2.2/httpd.conf ; rm /tmp/httpd.conf
Checking:       Status of service svc:/network/http:apache22
Executing:      svcs svc:/network/http:apache22 |grep -v STATE
Output:         online         16:38:45 svc:/network/http:apache22
Refresh:        Service svc:/network/http:apache22
Executing:      svcadm refresh svc:/network/http:apache22 ; sleep 5
Information:    Creating /export/repo/ubuntu_14_10_x86_64 with mount point /export/repo/ubuntu_14_10_x86_64
Executing:      zfs create -o mountpoint=/export/repo/ubuntu_14_10_x86_64 rpool/export/repo/ubuntu_14_10_x86_64
Checking:       Directory /export/repo/ubuntu_14_10_x86_64/isolinux exits
Processing:     /export/isos/ubuntu-14.10-server-amd64.iso
Checking:       Existing mounts
Executing:      df |awk '{print $1}' |grep '^/cdrom$'
Mounting:       ISO /export/isos/ubuntu-14.10-server-amd64.iso on /cdrom
Executing:      mount -F hsfs /export/isos/ubuntu-14.10-server-amd64.iso /cdrom
Checking:       If we can copy data from full repo ISO
Creating:       /export/repo/ubuntu_14_10_x86_64/install
Executing:      mkdir -p '/export/repo/ubuntu_14_10_x86_64/install'
Copying:        /cdrom contents to /export/repo/ubuntu_14_10_x86_64
Copying:        /cdrom contents to /export/repo/ubuntu_14_10_x86_64
Executing:      rsync -a /cdrom/* /export/repo/ubuntu_14_10_x86_64
Unmounting:     ISO mounted on /cdrom
Executing:      umount /cdrom
Creating:       /etc/netboot/ubuntu_14_10_x86_64
Executing:      mkdir -p '/etc/netboot/ubuntu_14_10_x86_64'
Creating:       /etc/netboot/ubuntu_14_10_x86_64/images
Executing:      mkdir -p '/etc/netboot/ubuntu_14_10_x86_64/images'
Creating:       /etc/netboot/ubuntu_14_10_x86_64/images/pxeboot
Executing:      mkdir -p '/etc/netboot/ubuntu_14_10_x86_64/images/pxeboot'
Copying:        PXE boot files from /export/repo/ubuntu_14_10_x86_64/install to /etc/netboot/ubuntu_14_10_x86_64/images/pxeboot
Executing:      cd /etc/netboot/ubuntu_14_10_x86_64/images/pxeboot ; cp -r /export/repo/ubuntu_14_10_x86_64/install/* . 
```

Create an Ubuntu 15.04 Preseed Install Service:

```
./modest.rb --action create --file /export/isos/ubuntu-15.04-server-amd64.iso --type service --verbose

Information:    Runing in verbose mode
Information:    Setting console mode to: text
Information:    Setting model to: 
Information:    Setting install file to: /export/isos/ubuntu-15.04-server-amd64.iso
Information:    Setting install type to: iso
Information:    Home directory /root
Information:    Setting work directory to /opt/mode
Information:    Setting temporary directory to /opt/mode
Determining:    Default host IP
Executing:      ipadm show-addr net0 |grep net |head -1 |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.2.200
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Checking:       Status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         May_05   svc:/network/tftp/udp6:default
Checking:       Ptublisher is online
Executing:      pkg publisher | grep online
Output:         solaris                     origin   online F http://pkg.oracle.com/solaris/release/
Information:    Setting apache allow range to 192.168.2 192.168.1.0
Checking:       Puppet user exists
Executing:      cat /etc/passwd |grep '^puppet'
Output:         puppet:x:40:40:Puppet Admin:/etc/puppet:/bin/false
Checking:       Service master
Executing:      svcs -a |grep 'master' |grep puppet
Output:         online         May_04   svc:/application/puppet:master
Checking:       Service agent
Executing:      svcs -a |grep 'agent' |grep puppet
Output:         online         May_04   svc:/application/puppet:agent
Checking:       DHCPd config for subnet entry
Executing:      cat /etc/inet/dhcpd4.conf | grep 'subnet 192.168.2.0'
Output:         subnet 192.168.2.0 netmask 255.255.255.0 {
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for ubuntu_15_04_x86_64
Executing:      cat /etc/apache2/2.2/httpd.conf |grep '/ubuntu_15_04_x86_64'
Archiving:      Apache config file /etc/apache2/2.2/httpd.conf to /etc/apache2/2.2/httpd.conf.no_ubuntu_15_04_x86_64
Executing:      cp /etc/apache2/2.2/httpd.conf /etc/apache2/2.2/httpd.conf.no_ubuntu_15_04_x86_64
Adding:         Directory and Alias entry to /etc/apache2/2.2/httpd.conf
Copying:        Apache config file so it can be edited
Executing:      cp /etc/apache2/2.2/httpd.conf /tmp/httpd.conf ; chown 0 /tmp/httpd.conf
Updating:       Apache config file
Executing:      cp /tmp/httpd.conf /etc/apache2/2.2/httpd.conf ; rm /tmp/httpd.conf
Checking:       Status of service svc:/network/http:apache22
Executing:      svcs svc:/network/http:apache22 |grep -v STATE
Output:         online         May_05   svc:/network/http:apache22
Refresh:        Service svc:/network/http:apache22
Executing:      svcadm refresh svc:/network/http:apache22 ; sleep 5
Information:    Creating /export/repo/ubuntu_15_04_x86_64 with mount point /export/repo/ubuntu_15_04_x86_64
Executing:      zfs create -o mountpoint=/export/repo/ubuntu_15_04_x86_64 rpool/export/repo/ubuntu_15_04_x86_64
Checking:       Directory /export/repo/ubuntu_15_04_x86_64/isolinux exits
Processing:     /export/isos/ubuntu-15.04-server-amd64.iso
Checking:       Existing mounts
Executing:      df |awk '{print $1}' |grep '^/cdrom$'
Mounting:       ISO /export/isos/ubuntu-15.04-server-amd64.iso on /cdrom
Executing:      mount -F hsfs /export/isos/ubuntu-15.04-server-amd64.iso /cdrom
Checking:       If we can copy data from full repo ISO
Creating:       /export/repo/ubuntu_15_04_x86_64/install
Executing:      mkdir -p '/export/repo/ubuntu_15_04_x86_64/install'
Copying:        /cdrom contents to /export/repo/ubuntu_15_04_x86_64
Copying:        /cdrom contents to /export/repo/ubuntu_15_04_x86_64
Executing:      rsync -a /cdrom/* /export/repo/ubuntu_15_04_x86_64
Unmounting:     ISO mounted on /cdrom
Executing:      umount /cdrom
Creating:       /etc/netboot/ubuntu_15_04_x86_64
Executing:      mkdir -p '/etc/netboot/ubuntu_15_04_x86_64'
Creating:       /etc/netboot/ubuntu_15_04_x86_64/images
Executing:      mkdir -p '/etc/netboot/ubuntu_15_04_x86_64/images'
Creating:       /etc/netboot/ubuntu_15_04_x86_64/images/pxeboot
Executing:      mkdir -p '/etc/netboot/ubuntu_15_04_x86_64/images/pxeboot'
Copying:        PXE boot files from /export/repo/ubuntu_15_04_x86_64/install to /etc/netboot/ubuntu_15_04_x86_64/images/pxeboot
Executing:      cd /etc/netboot/ubuntu_15_04_x86_64/images/pxeboot ; cp -r /export/repo/ubuntu_15_04_x86_64/install/* . 
```
