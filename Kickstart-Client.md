
Kickstart is the OS deployment technology for Red Hat based Linux distributions,
e.g. RHEL (RedHat Enterprise Linux), CentOS, and Scientific Linux.

Server commands are run on the Deployment Server. Client configuration commands
are run on the Deployment Server, and client creation commands are run on the host.

The commands are split into three types:

- Server configuration
	- Creating OS deployment repositories from the OS installation media (ISOs)
- Client configuration
	- Creating client VMs
- Client configuration
	- Creating client profiles
		- PXE / DHCP / BOOTP configuration
		- Install configurations
		- Post install scripts

This section refers to the client related commands. For the server related
commands refer to the [Kickstart Server Examples](Kickstart-Server).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).


Kickstart and Preseed Client Examples
-------------------------------------

Create Centos KS client:

```
./modest.rb --action create --name centos59vm01 --mac 00:50:56:34:4E:7A --ip 192.168.1.194 --service centos_5_9_x86_64
```

Create RHEL KS client:

```
./modest.rb --action create --name rhel71vb01 --mac 00:50:56:34:4E:7A --ip 192.168.3.111 --service rhel_7_1_x86_64
```

Manually configure KS client PXE (normally done as part of client setup):

```
./modest.rb --action change --name centos59vm01 --mac 00:50:56:34:4E:7A --ip 192.168.1.194 --service centos_5_9_x86_64
```

Manually configure KS apache alias (normally done as part of server configuration):

```
./modest.rb --action change -- --service centos_5_9_x86_64
```

Manually unconfigure KS client PXE (normally dones as part of client unconfiguration):

```
./modest.rb --action delete -- --name centos59vm01
```

Kickstart and Preseed Client Configuration
------------------------------------------

Example Preseed configuration:

```
d-i debian-installer/language string en
d-i debian-installer/country string AU
d-i debian-installer/locale string en_US
d-i console-setup/ask_detect boolean false
d-i keyboard-configuration/layoutcode string us
d-i netcfg/choose_interface select eth0
d-i netcfg/disable_autoconfig boolean true
d-i netcfg/get_nameservers string 8.8.8.8
d-i netcfg/get_ipaddress string 192.168.1.196
d-i netcfg/get_ipaddress string 255.255.255.0
d-i netcfg/get_gateway string 192.168.1.254
d-i inetcfg/confirm_static boolean true
d-i netcfg/get_hostname string ubuntu1310vm01
d-i netcfg/get_domain string
d-i hw-detect/load_firmware boolean false
d-i clock-setup/utc string false
d-i time/zone string Australia/Victoria
d-i clock-setup/ntp-server string 0.au.pool.ntp.org
d-i partman-auto/method string regular
d-i partman-lvm/purge_lvm_from_device boolean true
d-i partman-lvm/confirm boolean true
d-i partman-auto/choose_recipe select atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true
d-i base-installer/kernel/image string linux-generic
d-i passwd/root-login boolean false
d-i passwd/make-user boolean true
d-i passwd/root-password-crypted password $1$6mNcYfkx$NCtRR6WZu.5PGmCwtC.a9.
d-i passwd/user-fullname string Sys Admin
d-i passwd/username string administrator
d-i passwd/user-password-crypted password $1$3A6hDB76$4yzZGvBA13mWAXa/2n5vW/
d-i passwd/user-default-groups string wheel
d-i user-setup/encrypt-home boolean false
d-i grub-installer/only_debian boolean true
d-i finish-install/reboot_in_progress note
d-i preseed/late_command string in-target wget http://192.168.1.191/ubuntu_13_10_x86_64/ubuntu1310vm01_post.sh -O - |sh
```

Example Kickstart configuration:

```
kickstart file for centos59vm01 0.9.9 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
text
install
cdrom
url --url-http://192.168.1.191/centos_5_9_x86_64
lang en_US.UTF-8
langsupport --default-en_US.UTF-8 en_US.UTF-8
keyboard us
network --device-eth0 --bootproto-static --ip-192.168.1.194 --netmask-255.255.255.0 --gateway 192.168.1.254 --nameserver-8.8.8.8 --hostname-centos59vm01
rootpw --iscrypted $1$BnsxG9/C$YwVkvVZdwyoLtCVzcaEB..
selinux --enforcing
authconfig --enableshadow --enablemd5
timezone Australia/Melbourne
bootloader --location-mbr
clearpart --all --drives-sda --initlabel
part /boot --fstype ext3 --size-100 --ondisk-sda
part pv.2 --size-0 --grow --ondisk-sda
volgroup VolGroup00 --pesize-32768 pv.2
logvol swap --fstype swap --name-LogVol01 --vgname-VolGroup00 --size-512 --grow --maxsize-1024
logvol / --fstype ext3 --name-LogVol00 --vgname-VolGroup00 --size-1024 --grow
reboot

%packages
@ core
grub
e2fsprogs
lvm2
kernel-devel
kernel-headers
libselinux-ruby
tk

%post
groupadd wheel
groupadd administrator
useradd -p $1$0aTjDEwE$2lSa6HZ/nisGmDVAw5bxB0 -g administrator -G wheel -d /home/administrator -m administrator
echo "administrator  ALL-(ALL) NOPASSWD:ALL" >> /etc/sudoers
```

Kickstart and Preseed Client Creation
-------------------------------------

RHEL kickstart client creation (performed on Deployment Server) using defaults:

```
./modest.rb --action create --method ks --name rhel70vm01 --mac 0800277E1D48 --arch x86_64 --ip 192.168.1.151 --service rhel_7_0_x86_64 --defaults --verbose

Information:  Running in verbose mode
Information   Running in client mode
Information:  Home directory /root
Information:  Setting work directory to /opt/modest
Information:  Setting temporary directory to /opt/modest
Determining:  Default host IP
Executing:  	ipadm show-addr net0 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output: 			192.168.2.99
Information:  Setting client name to rhel70vm01
Information:  Setting service name to rhel_7_0_x86_64
Information:  Client ethernet MAC address is 0800277E1D48
Information:  Setting install type to text based
Information:  Client IP address is 192.168.1.151
Information:  Setting architecture to x86_64
Information:  Setting answers to defaults
Checking: 		Apache confing file /etc/apache2/2.2/httpd.conf for clients
Executing:  	cat /etc/apache2/2.2/httpd.conf |grep '/clients'
Output: 			<Directory /export/clients>
Output: 			Alias /clients /export/clients
Removing: 		File /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg
Executing:  	rm /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg
Processing: 	Value for service_name
Setting:  		Parameter service_name to rhel_7_0_x86_64
Processing: 	Value for ks_header
Setting:  		Parameter ks_header to # kickstart file for rhel70vm01 1.6.4 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
Processing: 	Value for firewall
Setting:  		Parameter firewall to --enabled --ssh
Processing: 	Value for console
Setting:  		Parameter console to text
Processing: 	Value for install_type
Setting:  		Parameter install_type to install
Processing: 	Value for install_method
Setting:  		Parameter install_method to cdrom
Processing: 	Value for url
Setting:  		Parameter url to --url=http://192.168.2.99/rhel_7_0_x86_64
Processing: 	Value for install_language
Setting:  		Parameter install_language to en_US.UTF-8
Processing: 	Value for keyboard
Setting:  		Parameter keyboard to us
Processing: 	Value for videocard
Setting:  		Parameter videocard to VMWare
Processing: 	Value for videoram
Setting:  		Parameter videoram to 16384
Processing: 	Value for vsync
Setting:  		Parameter vsync to 50-70
Processing: 	Value for resolution
Setting:  		Parameter resolution to 800x600
Processing: 	Value for depth
Setting:  		Parameter depth to 16
Processing: 	Value for xconfig
Setting:  		Parameter xconfig to --card VMWare --videoram 16384 --hsync 31.5-37.9 --vsync 50-70 --resolution 800x600 --depth 16
Processing: 	Value for nic
Setting:  		Parameter nic to eth0
Processing: 	Value for bootproto
Setting:  		Parameter bootproto to static
Processing: 	Value for hostname
Setting:  		Parameter hostname to rhel70vm01
Processing: 	Value for ip
Setting:  		Parameter ip to 192.168.1.151
Processing: 	Value for netmask
Setting:  		Parameter netmask to 255.255.255.0
Processing: 	Value for nameserver
Setting:  		Parameter nameserver to 8.8.8.8
Processing: 	Value for gateway
Setting:  		Parameter gateway to 192.168.1.254
Processing: 	Value for broadcast
Setting:  		Parameter broadcast to 192.168.1.255
Processing: 	Value for network_address
Setting:  		Parameter network_address to 192.168.1.0
Processing: 	Value for network
Setting:  		Parameter network to --device=eth0 --bootproto=static --ip=192.168.1.151 --netmask=255.255.255.0 --gateway 192.168.1.254 --nameserver=8.8.8.8 --hostname=rhel70vm01
Processing: 	Value for root_password
Setting:  		Parameter root_password to XXXX
Processing: 	Value for root_crypt
Setting:  		Parameter root_crypt to $1$xCzClv.i$gGVDVJGoys7vpRcuwAqdH/
Processing: 	Value for rootpw
Setting:  		Parameter rootpw to --iscrypted $1$xCzClv.i$gGVDVJGoys7vpRcuwAqdH/
Processing: 	Value for enabled_services
Setting:  		Parameter enabled_services to avahi-daemon,ntp
Processing: 	Value for disabled_services
Setting:  		Parameter disabled_services to
Setting:  		Parameter disabled_services to
Processing: 	Value for services
Setting:  		Parameter services to --enabled=avahi-daemon,ntp --disabled=
Processing: 	Value for admin_user
Setting:  		Parameter admin_user to administrator
Processing: 	Value for admin_uid
Setting:  		Parameter admin_uid to 200
Processing: 	Value for admin_shell
Processing: 	Value for admin_home
Setting:  		Parameter admin_home to /home/administrator
Processing: 	Value for admin_group
Setting:  		Parameter admin_group to wheel
Processing: 	Value for admin_gid
Setting:  		Parameter admin_gid to 200
Processing: 	Value for admin_password
Setting:  		Parameter admin_password to YYYY
Processing: 	Value for admin_crypt
Setting:  		Parameter admin_crypt to $1$nQV725pN$7Iw2StOTQdVUxVWdRYZiQ.
Processing: 	Value for selinux
Setting:  		Parameter selinux to --enforcing
Processing: 	Value for authconfig
Setting:  		Parameter authconfig to --enableshadow --enablemd5
Processing: 	Value for timezone
Setting:  		Parameter timezone to Australia/Victoria
Processing: 	Value for bootstrap
Setting:  		Parameter bootstrap to mbr
Processing: 	Value for bootloader
Setting:  		Parameter bootloader to --location=mbr
Processing: 	Value for zerombr
Setting:  		Parameter zerombr to yes
Processing: 	Value for bootdevice
Setting:  		Parameter bootdevice to sda
Processing: 	Value for clearpart
Setting:  		Parameter clearpart to --all --drives=sda --initlabel
Processing: 	Value for bootfs
Processing: 	Value for bootsize
Setting:  		Parameter bootsize to 200
Processing: 	Value for bootpart
Setting:  		Parameter bootpart to /boot --fstype ext3 --size=200 --ondisk=sda
Processing: 	Value for volname
Setting:  		Parameter volname to pv.2
Processing: 	Value for volsize
Setting:  		Parameter volsize to 1
Processing: 	Value for volpart
Setting:  		Parameter volpart to pv.2 --size=1 --grow --ondisk=sda
Processing: 	Value for volgroupname
Setting:  		Parameter volgroupname to VolGroup00
Processing: 	Value for pesize
Setting:  		Parameter pesize to 32768
Processing: 	Value for volgroup
Setting:  		Parameter volgroup to VolGroup00 --pesize=32768 pv.2
Processing: 	Value for swapmin
Setting:  		Parameter swapmin to 512
Processing: 	Value for swapmax
Setting:  		Parameter swapmax to 1024
Processing: 	Value for swapvol
Setting:  		Parameter swapvol to LogVol01
Processing: 	Value for logswap
Setting:  		Parameter logswap to swap --fstype swap --name=LogVol01 --vgname=VolGroup00 --size=512 --grow --maxsize=1024
Processing: 	Value for rootfs
Setting:  		Parameter rootfs to ext3
Processing: 	Value for rootvol
Setting:  		Parameter rootvol to LogVol00
Processing: 	Value for rootsize
Setting:  		Parameter rootsize to 2048
Processing: 	Value for logroot
Setting:  		Parameter logroot to / --fstype ext3 --name=LogVol00 --vgname=VolGroup00 --size=2048 --grow
Processing: 	Value for finish
Setting:  		Parameter finish to reboot
Creating: 		Kickstart file /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg
Executing:  	cp /tmp/ks_rhel70vm01 /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg ; rm /tmp/ks_rhel70vm01
Updating: 		Kickstart file /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg
Executing:  	cat /tmp/ks_pkg_rhel70vm01 >> /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg ; rm /tmp/ks_pkg_rhel70vm01
Creating: 		Post install script /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg
Executing:  	cat /tmp/postinstall_rhel70vm01 >> /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg ; rm /tmp/postinstall_rhel70vm01
Information:  Install file /export/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg contents:

# kickstart file for rhel70vm01 1.6.4 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
firewall --enabled --ssh
text
install
cdrom
url --url=http://192.168.2.99/rhel_7_0_x86_64
lang en_US.UTF-8
keyboard us
network --device=eth0 --bootproto=static --ip=192.168.1.151 --netmask=255.255.255.0 --gateway 192.168.1.254 --nameserver=8.8.8.8 --hostname=rhel70vm01
rootpw --iscrypted $1$xCzClv.i$gGVDVJGoys7vpRcuwAqdH/
services --enabled=avahi-daemon,ntp --disabled=
selinux --enforcing
authconfig --enableshadow --enablemd5
timezone Australia/Victoria
bootloader --location=mbr
zerombr yes
clearpart --all --drives=sda --initlabel
part /boot --fstype ext3 --size=200 --ondisk=sda
part pv.2 --size=1 --grow --ondisk=sda
volgroup VolGroup00 --pesize=32768 pv.2
logvol swap --fstype swap --name=LogVol01 --vgname=VolGroup00 --size=512 --grow --maxsize=1024
logvol / --fstype ext3 --name=LogVol00 --vgname=VolGroup00 --size=2048 --grow
reboot

%packages
@base
@core
@network-file-system-client
e2fsprogs
lvm2
kernel-devel
kernel-headers
tk
lftp
dos2unix
unix2dos
avahi
ntp
rsync

%post
# Add Admin user

groupadd wheel
groupadd administrator

# Add admin user

useradd -p '$1$nQV725pN$7Iw2StOTQdVUxVWdRYZiQ.' -g administrator -G wheel -d /home/administrator -m administrator

# Setup sudoers

echo "administrator  ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Create /etc/resolv.conf

echo 'nameserver 192.168.2.99' > /etc/resolv.conf
echo 'nameserver 8.8.8.8' >> /etc/resolv.conf
echo 'search local' >> /etc/resolv.conf

# Change mirror for yum

echo 'Changing default mirror for yum'
cp  .orig

# Configure Epel repo

rpm -i
cp /etc/yum.repos.d/epel.repo /etc/yum.repos.d/epel.repo.orig
sed -i 's/^mirror./#&/g' /etc/yum.repos.d/epel.repo
sed -i 's/^#\(baseurl\)/\1/g' /etc/yum.repos.d/epel.repo
sed -i 's,download.fedoraproject.org,mirror.aarnet.edu.au,g' /etc/yum.repos.d/epel.repo
yum -y update

rpm -i http://192.168.2.99/puppet/facter-1.7.4-1.el6.x86_64.rpm
rpm -i http://192.168.2.99/puppet/ruby-shadow-1.4.1-13.el6.x86_64.rpm
rpm -i http://192.168.2.99/puppet/rubygem-json-1.5.5-1.el6.x86_64.rpm
rpm -i http://192.168.2.99/puppet/puppet-3.4.2-1.el6.noarch.rpm
rpm -i http://192.168.2.99/puppet/ruby-augeas-0.4.1-1.el6.x86_64.rpm
rpm -i http://192.168.2.99/puppet/ruby-rgen-0.6.5-1.el6.noarch.rpm
rpm -i http://192.168.2.99/puppet/hiera-1.3.1-1.el6.noarch.rpm

chkconfig avahi-daemon on
service avahi-daemon start

# Install VM tools

export OSREL=`lsb_release -r |awk '{print $2}' |cut -f1 -d'.'`
export OSARCH=`uname -p`
if [ "`dmidecode |grep VMware`" ]; then
	echo 'Installing VMware RPMs'
	echo -e "[vmware-tools]\nname=VMware Tools\nbaseurl=http://192.168.2.99/vmware\nenabled=1\ngpgcheck=0" >> /etc/yum.repos.d/vmware-tools.repo
	yum -y install vmware-tools-core
fi

# Enable serial console

sed -i 's/9600/115200/' /etc/inittab
sed -i 's/kernel.*/& console=ttyS0,115200n8/' /etc/grub.conf

# Puppet configuration

echo '[main]' > /etc/puppet/puppet.conf
echo 'logdir=/var/log/puppet' >> /etc/puppet/puppet.conf
echo 'vardir=/var/lib/puppet' >> /etc/puppet/puppet.conf
echo 'ssldir=/var/lib/puppet/ssl' >> /etc/puppet/puppet.conf
echo 'rundir=/var/run/puppet' >> /etc/puppet/puppet.conf
echo 'factpath=$vardir/lib/facter' >> /etc/puppet/puppet.conf
echo 'templatedir=$confdir/templates' >> /etc/puppet/puppet.conf

puppet agent --test



%end

Creating: PXE boot file for rhel70vm01 with MAC address 08:00:27:7E:1D:48
Executing:  cd /etc/netboot ; ln -s rhel_7_0_x86_64/usr/share/syslinux/pxelinux.0 010800277E1D48.pxelinux
Creating: PXE configuration file /etc/netboot/pxelinux.cfg/01-08-00-27-7e-1d-48
Executing:  cp /tmp/pxecfg /etc/netboot/pxelinux.cfg/01-08-00-27-7e-1d-48 ; rm /tmp/pxecfg

Information:  Contents of file /etc/netboot/pxelinux.cfg/01-08-00-27-7e-1d-48

DEFAULT LINUX
LABEL LINUX
	KERNEL /rhel_7_0_x86_64/images/pxeboot/vmlinuz
	APPEND initrd=/rhel_7_0_x86_64/images/pxeboot/initrd.img ks=http://192.168.2.99/clients/rhel_7_0_x86_64/rhel70vm01/rhel70vm01.cfg ksdevice=net0 ip=192.168.1.151 netmask=255.255.255.0 text

Checking: 		If DHCPd configuration contains rhel70vm01
Executing:  	cat /etc/inet/dhcpd4.conf | grep 'rhel70vm01'
Information:  Setting date string to Fri_Jun_13_17_08_13_UTC_2014
Archiving:  	File /etc/inet/dhcpd4.conf to /opt/modest/backupdhcpd4.conf.Fri_Jun_13_17_08_13_UTC_2014
Executing:  	cp /etc/inet/dhcpd4.conf /opt/modest/backupdhcpd4.conf.Fri_Jun_13_17_08_13_UTC_2014
Updating: 		DHCPd file /etc/inet/dhcpd4.conf
Executing:  	cp /tmp/dhcp_rhel70vm01 /etc/inet/dhcpd4.conf ; rm /tmp/dhcp_rhel70vm01
Refresh:  		Service svc:/network/dhcp/server:ipv4
Executing:  	svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
Checking: 		DHCPd is running
Executing:  	svcs -l svc:/network/dhcp/server:ipv4
Output: 			fmri         svc:/network/dhcp/server:ipv4
Output: 			name         ISC DHCP Server
Output: 			enabled      false
Output: 			state        disabled
Output: 			next_state   none
Output: 			state_time   13 June 2014 01:47:04 PM EST
Output: 			restarter    svc:/system/svc/restarter:default
Output: 			manifest     /lib/svc/manifest/network/dhcp/isc-dhcp-server.xml
Output: 			dependency   require_all/refresh svc:/milestone/multi-user (online)
Output: 			dependency   exclude_all/none svc:/network/dhcp-server (uninitialized)
Checking: 		Hosts file for rhel70vm01
Executing:  	cat /etc/hosts |grep -v '^#' |grep 'rhel70vm01' |grep '192.168.1.151'
Output: 			192.168.1.151 rhel70vm01.local rhel70vm01
```

CentOS kickstart client creation (performed on Deployment Server) using defaults:

```
./modest.rb --action=create --method=ks --name=centos59vm01 --mac=00:50:56:34:4E:7A --arch=x86_64 --ip=192.168.1.194 --service=centos_5_9_x86_64 --defaults --verbose
Information:    Running in verbose mode
Information:    Home directory /root
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.191
Information:    Setting client name to centos59vm01
Information:    Setting service name to centos_5_9_x86_64
Information:    Client ethernet MAC address is 00:50:56:34:4E:7A
Information:    Setting install type to text based
Information:    Setting publisher port to 10081
Information:    Setting publisher host to 10081
Information:    Client IP address is 192.168.1.194
Information:    Setting architecture to x86_64
Information:    Setting answers to defaults

Setting:        Parameter ks_header to # kickstart file for centos59vm01 1.0.0 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
Setting:        ks_header to # kickstart file for centos59vm01 1.0.0 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
Setting:        Parameter console to text
Setting:        console to text
Setting:        Parameter install_type to install
Setting:        install_type to install
Setting:        Parameter install_method to cdrom
Setting:        install_method to cdrom
Setting:        Parameter url to --url-http://192.168.1.191/centos_5_9_x86_64
Setting:        url to --url-http://192.168.1.191/centos_5_9_x86_64
Setting:        Parameter install_language to en_US.UTF-8
Setting:        install_language to en_US.UTF-8
Setting:        Parameter support_language to --default-en_US.UTF-8 en_US.UTF-8
Setting:        support_language to --default-en_US.UTF-8 en_US.UTF-8
Setting:        Parameter keyboard to us
Setting:        keyboard to us
Setting:        Parameter videocard to VMWare
Setting:        videocard to VMWare
Setting:        Parameter videoram to 16384
Setting:        videoram to 16384
Setting:        Parameter vsync to 50-70
Setting:        vsync to 50-70
Setting:        Parameter resolution to 800x600
Setting:        resolution to 800x600
Setting:        Parameter depth to 16
Setting:        depth to 16
Setting:        Parameter xconfig to --card VMWare --videoram 16384 --hsync 31.5-37.9 --vsync 50-70 --resolution 800x600 --depth 16
Setting:        xconfig to --card VMWare --videoram 16384 --hsync 31.5-37.9 --vsync 50-70 --resolution 800x600 --depth 16
Setting:        Parameter nic to eth0
Setting:        nic to eth0
Setting:        Parameter bootproto to static
Setting:        bootproto to static
Setting:        Parameter hostname to centos59vm01
Setting:        hostname to centos59vm01
Setting:        Parameter ip to 192.168.1.194
Setting:        ip to 192.168.1.194
Setting:        Parameter network to --device-eth0 --bootproto-static --ip-192.168.1.194 --netmask-255.255.255.0 --gateway 192.168.1.254 --nameserver-8.8.8.8 --hostname-centos59vm01
Setting:        network to --device-eth0 --bootproto-static --ip-192.168.1.194 --netmask-255.255.255.0 --gateway 192.168.1.254 --nameserver-8.8.8.8 --hostname-centos59vm01
Setting:        Parameter password to XXXX
Setting:        password to XXXX
Setting:        Parameter crypt to $1$nZ9A7x5g$fzoKYoedZq1Fe.pYsJlKW.
Setting:        crypt to $1$jRwyQ3Zk$7IXH.MUyGHeFJQEV6Wtyx/
Setting:        Parameter crypt to $1$eFaGj84n$cgEbg1IpTXZwFP2WxF5xx0
Setting:        Parameter rootpw to --iscrypted $1$jRwyQ3Zk$7IXH.MUyGHeFJQEV6Wtyx/
Setting:        rootpw to --iscrypted $1$jRwyQ3Zk$7IXH.MUyGHeFJQEV6Wtyx/
Setting:        Parameter adminuser to administrator
Setting:        adminuser to administrator
Setting:        Parameter adminuid to 200
Setting:        adminuid to 200
Setting:        Parameter adminhome to /home/administrator
Setting:        adminhome to /home/administrator
Setting:        Parameter admingroup to wheel
Setting:        admingroup to wheel
Setting:        Parameter adminpassword to XXXX
Setting:        adminpassword to XXXX
Setting:        Parameter admincrypt to $1$VN/63tGH$4soImGsHcCrfva.Bzqeo//
Setting:        admincrypt to $1$66sM9kyu$kJLiYn2uJ4KpMWGriLP../
Setting:        Parameter admincrypt to $1$6Ge2aeOu$jgANV7UThvAaIwpAOmbF./
Setting:        Parameter selinux to --enforcing
Setting:        selinux to --enforcing
Setting:        Parameter authconfig to --enableshadow --enablemd5
Setting:        authconfig to --enableshadow --enablemd5
Setting:        Parameter timezone to Australia/Melbourne
Setting:        timezone to Australia/Melbourne
Setting:        Parameter bootstrap to mbr
Setting:        bootstrap to mbr
Setting:        Parameter bootloader to --location-mbr
Setting:        bootloader to --location-mbr
Setting:        Parameter bootdevice to sda
Setting:        bootdevice to sda
Setting:        Parameter clearpart to --all --drives-sda --initlabel
Setting:        clearpart to --all --drives-sda --initlabel
Setting:        Parameter bootsize to 100
Setting:        bootsize to 100
Setting:        Parameter bootpart to /boot --fstype ext3 --size-100 --ondisk-sda
Setting:        bootpart to /boot --fstype ext3 --size-100 --ondisk-sda
Setting:        Parameter volname to pv.2
Setting:        volname to pv.2
Setting:        Parameter volsize to 0
Setting:        volsize to 0
Setting:        Parameter volpart to pv.2 --size-0 --grow --ondisk-sda
Setting:        volpart to pv.2 --size-0 --grow --ondisk-sda
Setting:        Parameter volgroupname to VolGroup00
Setting:        volgroupname to VolGroup00
Setting:        Parameter pesize to 32768
Setting:        pesize to 32768
Setting:        Parameter volgroup to VolGroup00 --pesize-32768 pv.2
Setting:        volgroup to VolGroup00 --pesize-32768 pv.2
Setting:        Parameter swapmin to 512
Setting:        swapmin to 512
Setting:        Parameter swapmax to 1024
Setting:        swapmax to 1024
Setting:        Parameter swapvol to LogVol01
Setting:        swapvol to LogVol01
Setting:        Parameter logswap to swap --fstype swap --name-LogVol01 --vgname-VolGroup00 --size-512 --grow --maxsize-1024
Setting:        logswap to swap --fstype swap --name-LogVol01 --vgname-VolGroup00 --size-512 --grow --maxsize-1024
Setting:        Parameter rootfs to ext3
Setting:        rootfs to ext3
Setting:        Parameter rootvol to LogVol00
Setting:        rootvol to LogVol00
Setting:        Parameter rootsize to 1024
Setting:        rootsize to 1024
Setting:        Parameter logroot to / --fstype ext3 --name-LogVol00 --vgname-VolGroup00 --size-1024 --grow
Setting:        logroot to / --fstype ext3 --name-LogVol00 --vgname-VolGroup00 --size-1024 --grow
Setting:        Parameter finish to reboot
Setting:        finish to reboot
Creating:       Kickstart file /export/repo/centos_5_9_x86_64/centos59vm01.cfg
Information:    Install file /export/repo/centos_5_9_x86_64/centos59vm01.cfg contents:

# kickstart file for centos59vm01 1.0.0 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
text
install
cdrom
url --url-http://192.168.1.191/centos_5_9_x86_64
lang en_US.UTF-8
langsupport --default-en_US.UTF-8 en_US.UTF-8
keyboard us
network --device-eth0 --bootproto-static --ip-192.168.1.194 --netmask-255.255.255.0 --gateway 192.168.1.254 --nameserver-8.8.8.8 --hostname-centos59vm01
rootpw --iscrypted $1$jRwyQ3Zk$7IXH.MUyGHeFJQEV6Wtyx/
selinux --enforcing
authconfig --enableshadow --enablemd5
timezone Australia/Melbourne
bootloader --location-mbr
clearpart --all --drives-sda --initlabel
part /boot --fstype ext3 --size-100 --ondisk-sda
part pv.2 --size-0 --grow --ondisk-sda
volgroup VolGroup00 --pesize-32768 pv.2
logvol swap --fstype swap --name-LogVol01 --vgname-VolGroup00 --size-512 --grow --maxsize-1024
logvol / --fstype ext3 --name-LogVol00 --vgname-VolGroup00 --size-1024 --grow
reboot

%packages
@ core
grub
e2fsprogs
lvm2
kernel-devel
kernel-headers
libselinux-ruby
tk

%post
# Add Admin user
groupadd wheel
groupadd administrator
useradd -p '$1$66sM9kyu$kJLiYn2uJ4KpMWGriLP../' -g administrator -G wheel -d /home/administrator -m administrator
echo "administrator  ALL-(ALL) NOPASSWD:ALL" >> /etc/sudoers
# Enable serial console
sed -i 's/9600/115200/' /etc/inittab
sed -i 's/kernel.*/& console-ttyS0,115200n8/' /etc/grub.conf


Information:    PXE menu file /etc/netboot/pxelinux.cfg/01-00-50-56-34-4e-7a contents:

DEFAULT LINUX
LABEL LINUX
	KERNEL /centos_5_9_x86_64/images/pxeboot/vmlinuz
	APPEND initrd-/centos_5_9_x86_64/images/pxeboot/initrd.img ks-http://192.168.1.191/centos_5_9_x86_64/centos59vm01.cfg text

Checking:
				 If DHCPd configuration contains centos59vm01
Executing:      cat /etc/inet/dhcpd4.
```


