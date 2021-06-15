
ESXi uses a modified form of kickstart for OS deployment.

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
commands refer to the [vSphere Client Examples](vSphere-Client).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

By default the vSphere client creation will configure the installer to run in
text mode.

Example Server Commands
-----------------------

These commands are run on the deployment server.

Configure ESXi service:

```
./modest.rb --action add --file /export/isos/VMware/6.0/VMware-VMvisor-Installer-6.0.0-2494585.x86_64.iso --mode server
```

Unconfigure an ESXi services:

```
./modest.rb --action delete --service vmware_5_5_0_x86_64
```

ESXi Service Configuration
--------------------------

These commands are run on the deployment server.

List available ISOs:

```
./modest.rb --action list --type iso --os-type vsphere
Available ESX/vSphere ISOs:

Checking:     /export/isos
ISO file:     /export/isos/VMware-VMvisor-Installer-5.1.0-799733.x86_64.iso
Distribution: vmware
Version:      5.1.0
Release:      799733
Architecture: x86_64
Service Name: vmware_5_1_0_x86_64 (exists)

ISO file:     /export/isos/VMware-VMvisor-Installer-5.5.0-1331820.x86_64.iso
Distribution: vmware
Version:      5.5.0
Release:      1331820
Architecture: x86_64
Service Name: vmware_5_5_0_x86_64 (exists)
```

List available ESX/vSphere services:

```
./modest.rb --action list --type service --os-type vsphere
VSphere services:

vmware_5_1_0_x86_64
vmware_5_5_0_x86_64
```

A detailed example of adding a vSphere service from scratch using ISO (RedHat Linux as Deployment Server):

```
./modest.rb --action add --file /export/isos/VMware/6.0/VMware-VMvisor-Installer-6.0.0.update01-3029758.x86_64.iso --verbose
Information:	Runing in verbose mode
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Setting install file to: /export/isos/VMware/6.0/VMware-VMvisor-Installer-6.0.0.update01-3029758.x86_64.iso
Information:	Setting install type to: iso
Information:	Home directory /root
Information:	Setting work directory to /opt/mode
Information:	Setting temporary directory to /opt/mode
Creating:	/opt/mode
Executing:	mkdir -p '/opt/mode'
Creating:	/opt/mode/tmp
Executing:	mkdir -p '/opt/mode/tmp'
Determining:	Default host IP
Executing:	ifconfig eth0 |grep 'inet ' |head -1 |awk '{print $2}'
Output:		addr:192.168.2.100
Information:	Setting apache allow range to 192.168.2 192.168.1.0
Checking:	xinetd is installed
Executing:	rpm -q xinetd
Output:		xinetd-2.3.14-39.el6_4.x86_64
Checking:	xinetd is installed
Executing:	service xinetd status |grep dead
Creating:	/etc/netboot
Executing:	mkdir -p '/etc/netboot'
Checking:	tftp-server is installed
Executing:	rpm -q tftp-server
Output:		tftp-server-0.49-7.el6.x86_64
Checking:	tftp is installed
Executing:	service tftp status |grep dead
tftp: unrecognized service
Checking:	dhcp is installed
Executing:	rpm -q dhcp
Output:		dhcp-4.1.1-49.P1.el6.x86_64
Information:	Checking firewall configuration for dhcp on 69/udp
Executing:	iptables --list-rules |grep udp |grep 69
Information:	Adding firewall rule for dhcp
Executing:	iptables -I INPUT -p udp --dport 69 -j ACCEPT ; service iptables save
Output:		iptables: Saving firewall rules to /etc/sys[  OK  ]ptables: 
Checking:	dhcpd is installed
Executing:	service dhcpd status |grep dead
Checking:	httpd is installed
Executing:	rpm -q httpd
Output:		httpd-2.2.15-45.el6.x86_64
Information:	Checking firewall configuration for http on 80/tcp
Executing:	iptables --list-rules |grep tcp |grep 80
Information:	Adding firewall rule for http
Executing:	iptables -I INPUT -p tcp --dport 80 -j ACCEPT ; service iptables save
Output:		iptables: Saving firewall rules to /etc/sys[  OK  ]ptables: 
Checking:	httpd is installed
Executing:	service httpd status |grep dead
Checking:	DHCPd config for subnet entry
Executing:	cat /etc/dhcp/dhcpd.conf | grep 'subnet 192.168.2.0'
Archiving:	DHCPd configuration file /etc/dhcp/dhcpd.conf to /etc/dhcp/dhcpd.conf.premode
Executing:	cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.premode
Creating:	DHCPd configuration file /etc/dhcp/dhcpd.conf
Executing:	cp /tmp/dhcpd /etc/dhcp/dhcpd.conf
Restarting	Service dhcpd
Executing:	service dhcpd restart
Output:		Starting dhcpd:                            [  OK  ]
Checking:	tftp-server is installed
Executing:	rpm -q tftp-server
Output:		tftp-server-0.49-7.el6.x86_64
Checking:	tftp is installed
Executing:	service tftp status |grep dead
tftp: unrecognized service
Information:	Backing up /etc/xinetd.d/tftp to /etc/xinetd.d/tftp.premode
Executing:	cp /etc/xinetd.d/tftp /etc/xinetd.d/tftp.premode
Creating:	TFTPd configuration file /etc/xinetd.d/tftp
Executing:	cp /tmp/tftp /etc/xinetd.d/tftp ; rm /tmp/tftp
Restarting	Service xinetd
Executing:	service xinetd restart
Output:		Stopping xinetd:                           [  OK  ]
Output:		Starting xinetd:                           [  OK  ]
Restarting	Service tftp
Executing:	service tftp restart
tftp: unrecognized service
Creating:	/opt/mode/backup
Executing:	mkdir -p '/opt/mode/backup'
Creating:	/opt/mode/bin
Executing:	mkdir -p '/opt/mode/bin'
Fetching:	Tool rpm2cpio
Executing:	wget "http://svnweb.freebsd.org/ports/head/archivers/rpm2cpio/files/rpm2cpio?revision=259745&view=co" -O /opt/mode/bin/rpm2cpio ; chown 0 /opt/mode/bin/rpm2cpio ; chmod +x /opt/mode/bin/rpm2cpio
--2015-11-07 08:30:11--  http://svnweb.freebsd.org/ports/head/archivers/rpm2cpio/files/rpm2cpio?revision=259745&view=co
Resolving svnweb.freebsd.org... 8.8.178.110, 2001:1900:2254:206a::50:0
Connecting to svnweb.freebsd.org|8.8.178.110|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 3043 (3.0K) [text/plain]
Saving to: “/opt/mode/bin/rpm2cpio”

100%[==========================================>] 3,043       --.-K/s   in 0s      

2015-11-07 08:30:12 (253 MB/s) - “/opt/mode/bin/rpm2cpio” saved [3043/3043]

Creating:	/var/lib/tftpboot/vmware_6_0_0_update01_x86_64
Executing:	mkdir -p '/var/lib/tftpboot/vmware_6_0_0_update01_x86_64'
Checking:	Directory /export/repo/vmware_6_0_0_update01_x86_64/upgrade exists
Processing:	/export/isos/VMware/6.0/VMware-VMvisor-Installer-6.0.0.update01-3029758.x86_64.iso
Creating:	/cdrom
Executing:	mkdir -p '/cdrom'
Checking:	Existing mounts
Executing:	df |awk '{print $1}' |grep '^/cdrom$'
Mounting:	ISO /export/isos/VMware/6.0/VMware-VMvisor-Installer-6.0.0.update01-3029758.x86_64.iso on /cdrom
Executing:	mount -t iso9660 -o loop /export/isos/VMware/6.0/VMware-VMvisor-Installer-6.0.0.update01-3029758.x86_64.iso /cdrom
Checking:	If we can copy data from full repo ISO
Creating:	/var/lib/tftpboot/vmware_6_0_0_update01_x86_64/upgrade
Executing:	mkdir -p '/var/lib/tftpboot/vmware_6_0_0_update01_x86_64/upgrade'
Copying:	/cdrom contents to /var/lib/tftpboot/vmware_6_0_0_update01_x86_64
Copying:	/cdrom contents to /var/lib/tftpboot/vmware_6_0_0_update01_x86_64
Executing:	rsync -a /cdrom/* /var/lib/tftpboot/vmware_6_0_0_update01_x86_64
Unmounting:	ISO mounted on /cdrom
Executing:	umount /cdrom
Creating:	/opt/mode/rpms
Executing:	mkdir -p '/opt/mode/rpms'
Locating:	Syslinux package
Executing:	ls /opt/mode/rpms |grep 'syslinux-[0-9]'
Fetching:	URL http://mirror.centos.org/centos/5/os/i386/CentOS/syslinux-4.02-7.2.el5.i386.rpm to /opt/mode/rpms/syslinux-4.02-7.2.el5.i386.rpm
Executing:	wget http://mirror.centos.org/centos/5/os/i386/CentOS/syslinux-4.02-7.2.el5.i386.rpm -O /opt/mode/rpms/syslinux-4.02-7.2.el5.i386.rpm
--2015-11-07 08:30:18--  http://mirror.centos.org/centos/5/os/i386/CentOS/syslinux-4.02-7.2.el5.i386.rpm
Resolving mirror.centos.org... 23.254.0.226
Connecting to mirror.centos.org|23.254.0.226|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1214077 (1.2M) [application/x-rpm]
Saving to: “/opt/mode/rpms/syslinux-4.02-7.2.el5.i386.rpm”

100%[==========================================>] 1,214,077    247K/s   in 5.7s    

2015-11-07 08:30:24 (209 KB/s) - “/opt/mode/rpms/syslinux-4.02-7.2.el5.i386.rpm” saved [1214077/1214077]

Copying:	PXE boot files from /opt/mode/rpms/syslinux-4.02-7.2.el5.i386.rpm to /var/lib/tftpboot/vmware_6_0_0_update01_x86_64
Executing:	cd /var/lib/tftpboot/vmware_6_0_0_update01_x86_64 ; /opt/mode/bin/rpm2cpio /opt/mode/rpms/syslinux-4.02-7.2.el5.i386.rpm | cpio -iud
4163 blocks
Creating:	/var/lib/tftpboot/pxelinux.cfg
Executing:	mkdir -p '/var/lib/tftpboot/pxelinux.cfg'
```

