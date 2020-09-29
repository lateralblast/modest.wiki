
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

Example Server Commands
-----------------------

List all Preseed ISOs:

```
./modest.rb --action list --type iso --method preseed --dir /mnt/isos
```

List all PS services:

```
./modest.rb --action list --method ps --mode server
```

Configure a PS service (from ISO):

```
./modest.rb --action create --file /export/isos/ubuntu-13.10-server-amd64.iso
```

List PS server Images/Instances:

```
./modest.rb --method ps --action list
```

Preseed Server Usage Examples
----------------------------

List PS server Images/Instances:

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

Add an Ubuntu 14.04 Preseed client to the server:

```
./modest.rb --action create --method preseed --name ubuntu1404vm01 --mac 2A:16:87:B1:6A:38 --arch x86_64 --ip 192.168.1.181 --service ubuntu_14_04_x86_64 --verbose --defaults

Information:    Running in verbose mode
Information     Running in client mode
Information:    Home directory /root
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.191
Checking:       Package lftp installed
Executing:      which lftp
Output:         /usr/bin/lftp
Information:    Setting client name to ubuntu1404vm01
Information:    Setting service name to ubuntu_14_04_x86_64
Information:    Client ethernet MAC address is 2A:16:87:B1:6A:38
Information:    Setting install type to text based
Information:    Client IP address is 192.168.1.181
Information:    Setting architecture to x86_64
Information:    Setting answers to defaults
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for clients
Executing:      cat /etc/apache2/2.2/httpd.conf |grep '/clients'
Output:         <Directory /export/clients>
Output:         Alias /clients /export/clients
Processing:     Value for language
Setting:        Parameter language to en
Processing:     Value for country
Setting:        Parameter country to AU
Processing:     Value for locale
Setting:        Parameter locale to en_US
Processing:     Value for console
Processing:     Value for layout
Processing:     Value for interface
Setting:        Parameter interface to eth0
Processing:     Value for autoconfig
Setting:        Parameter autoconfig to true
Processing:     Value for nameserver
Setting:        Parameter nameserver to 192.168.1.191 8.8.8.8
Processing:     Value for ip
Setting:        Parameter ip to 192.168.1.181
Processing:     Value for netmask
Setting:        Parameter netmask to 255.255.255.0
Processing:     Value for gateway
Setting:        Parameter gateway to 192.168.1.181.254
Processing:     Value for broadcast
Setting:        Parameter broadcast to 192.168.1.181.255
Processing:     Value for network_address
Setting:        Parameter network_address to 192.168.1.181.0
Processing:     Value for static
Setting:        Parameter static to true
Processing:     Value for hostname
Setting:        Parameter hostname to ubuntu1404vm01
Processing:     Value for nic
Setting:        Parameter nic to eth0
Processing:     Value for domain
Setting:        Parameter domain to local
Processing:     Value for firmware
Processing:     Value for clock
Setting:        Parameter clock to false
Processing:     Value for timezone
Setting:        Parameter timezone to Australia/Victoria
Processing:     Value for timeserver
Setting:        Parameter timeserver to 0.au.pool.ntp.org
Processing:     Value for mirror_country
Setting:        Parameter mirror_country to AU
Processing:     Value for mirror_hostname
Setting:        Parameter mirror_hostname to mirror.aarnet.edu.au
Processing:     Value for mirror_directory
Setting:        Parameter mirror_directory to /ubuntu
Processing:     Value for mirror_proxy
Setting:        Parameter mirror_proxy to
Setting:        Parameter mirror_proxy to
Processing:     Value for partition_method
Setting:        Parameter partition_method to regular
Processing:     Value for purge_existing
Setting:        Parameter purge_existing to true
Processing:     Value for partition_write
Setting:        Parameter partition_write to true
Processing:     Value for filesystem_layout
Setting:        Parameter filesystem_layout to atomic
Processing:     Value for partition_label
Processing:     Value for partition_finish
Processing:     Value for partition_confirm
Processing:     Value for partition_nooverwrite
Processing:     Value for kernel_image
Setting:        Parameter kernel_image to linux-generic
Processing:     Value for additional_packages
Setting:        Parameter additional_packages to avahi-daemon,libterm-readkey-perl,nfs-common,openssh-server,puppet,python-software-properties,software-properties-common,curl,sysv-rc-conf,lsb-core
Processing:     Value for root_login
Setting:        Parameter root_login to false
Processing:     Value for make_user
Setting:        Parameter make_user to true
Processing:     Value for root_password
Setting:        Parameter root_password to XXXX
Processing:     Value for root_crypt
Setting:        Parameter root_crypt to $1$DKPoDgEx$FTJhf.w6LW8MjB66GrB111
Setting:        Parameter root_crypt to $1$caHG4B.8$d9zGf0ByLwShkGVXrK3iQ0
Processing:     Value for admin_fullname
Setting:        Parameter admin_fullname to Sys Admin
Processing:     Value for admin_username
Setting:        Parameter admin_username to administrator
Processing:     Value for admin_password
Setting:        Parameter admin_password to YYYY
Processing:     Value for admin_crypt
Setting:        Parameter admin_crypt to $1$K3ireabv$Wly8ShERXFXp3cQOl0oOw0
Setting:        Parameter admin_crypt to $1$zFuq6FMm$ON9tGkw/ff0jnWV2fudx2/
Processing:     Value for admin_groups
Setting:        Parameter admin_groups to wheel
Processing:     Value for admin_home_encrypt
Setting:        Parameter admin_home_encrypt to false
Processing:     Value for install_grub_mbr
Setting:        Parameter install_grub_mbr to true
Processing:     Value for reboot_note
Processing:     Value for late_command
Setting:        Parameter late_command to chroot /target sh -c "/usr/bin/curl -o /tmp/postinstall http://192.168.1.191/ubuntu_14_04_x86_64/ubuntu1404vm01_post.sh && /bin/sh -x /tmp/postinstall"
Creating:       Preseed file /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01.cfg for ubuntu1404vm01
Executing:      cp /tmp/preseed_ubuntu1404vm01 /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01.cfg ; rm /tmp/preseed_ubuntu1404vm01

Information:    Contents of file /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01.cfg

d-i debian-installer/language string en
d-i debian-installer/country string AU
d-i debian-installer/locale string en_US
d-i console-setup/ask_detect boolean false
d-i keyboard-configuration/layoutcode string us
d-i netcfg/choose_interface select eth0
d-i netcfg/disable_autoconfig boolean true
d-i netcfg/get_nameservers string 192.168.1.191 8.8.8.8
d-i netcfg/get_ipaddress string 192.168.1.181
d-i netcfg/get_ipaddress string 255.255.255.0
d-i netcfg/get_gateway string 192.168.1.181.254
d-i inetcfg/confirm_static boolean true
d-i netcfg/get_hostname string ubuntu1404vm01
d-i netcfg/get_domain string local
d-i hw-detect/load_firmware boolean false
d-i clock-setup/utc string false
d-i time/zone string Australia/Victoria
d-i clock-setup/ntp-server string 0.au.pool.ntp.org
d-i mirror/country string AU
d-i mirror/http/hostname string mirror.aarnet.edu.au
d-i mirror/http/directory string /ubuntu
d-i mirror/http/proxy string
d-i partman-auto/method string regular
d-i partman-lvm/purge_lvm_from_device boolean true
d-i partman-lvm/confirm boolean true
d-i partman-auto/choose_recipe select atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true
d-i base-installer/kernel/image string linux-generic
d-i pkgsel/include string avahi-daemon,libterm-readkey-perl,nfs-common,openssh-server,puppet,python-software-properties,software-properties-common,curl,sysv-rc-conf,lsb-core
d-i passwd/root-login boolean false
d-i passwd/make-user boolean true
d-i passwd/root-password-crypted password $1$vWrfTs9m$/u9JdPXbHgxDu74Zb/Utx0
d-i passwd/user-fullname string Sys Admin
d-i passwd/username string administrator
d-i passwd/user-password-crypted password $1$onT8yvP3$yqCh7l6hhBm9RQ5WYMETG1
d-i passwd/user-default-groups string wheel
d-i user-setup/encrypt-home boolean false
d-i grub-installer/only_debian boolean true
d-i finish-install/reboot_in_progress note
d-i preseed/late_command string chroot /target sh -c "/usr/bin/curl -o /tmp/postinstall http://192.168.1.191/ubuntu_14_04_x86_64/ubuntu1404vm01_post.sh && /bin/sh -x /tmp/postinstall"

Creating:       Post install script /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01_post.sh
Executing:      cp /tmp/postinstall_ubuntu1404vm01 /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01_post.sh ; rm /tmp/postinstall_ubuntu1404vm01
Information:    Install file /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01_post.sh contents:

#!/bin/sh
/usr/bin/curl -o /root/firstboot http://192.168.1.191/ubuntu_14_04_x86_64/ubuntu1404vm01_first_boot.sh
chmod +x /root/firstboot
echo '### BEGIN INIT INFO' > /etc/init.d/firstboot
echo '# Provides:        firstboot' > /etc/init.d/firstboot
echo '# Required-Start:  $networking' > /etc/init.d/firstboot
echo '# Required-Stop:   $networking' > /etc/init.d/firstboot
echo '# Default-Start:   2 3 4 5' > /etc/init.d/firstboot
echo '# Default-Stop:    0 1 6' > /etc/init.d/firstboot
echo '# Short-Description: A script that runs once' > /etc/init.d/firstboot
echo '# Description: A script that runs once' > /etc/init.d/firstboot
echo '### END INIT INFO' > /etc/init.d/firstboot
echo '' > /etc/init.d/firstboot
echo 'cd /root ; /usr/bin/nohup sh -x /root/firstboot &' > /etc/init.d/firstboot

chmod +x /etc/init.d/firstboot
update-rc.d firstboot defaults

Creating:       Post install script /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01_first_boot.sh
Executing:      cp /tmp/postinstall_ubuntu1404vm01 /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01_first_boot.sh ; rm /tmp/postinstall_ubuntu1404vm01
Information:    Install file /export/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01_first_boot.sh contents:

#!/bin/sh
# Install additional pacakges

sleep 30

export TERM-vt100
export LANGUAGE-en_US.UTF-8
export LANG-en_US.UTF-8
export LC_ALL-en_US.UTF-8
locale-gen en_US.UTF-8
dpkg-reconfigure locales

# Configure apt mirror

cp /etc/apt/sources.list /etc/apt/sources.list.orig
sed -i 's,au.archive.ubuntu.com,mirror.aarnet.edu.au,g' /etc/apt/sources.list

apt-get update

# Install VM tools

if [ "`dmidecode |grep VMware`" ]; then
  apt-get install -y --no-install-recommends open-vm-tools
fi

# Setup sudoers

echo "administrator ALL-(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/administrator

# Enable serial console

echo 'start on stopped rc or RUNLEVEL-[12345]' > /etc/init/ttyS0.conf
echo 'stop on runlevel [!12345]' >> /etc/init/ttyS0.conf
echo 'respawn' >> /etc/init/ttyS0.conf
echo 'exec /sbin/getty -L 115200 ttyS0 vt100' >> /etc/init/ttyS0.conf
start ttyS0

# Configure network

sed -i 's/^#GRUB_TERMINAL/GRUB_TERMINAL-console/' /etc/default/grub
echo 'GRUB_SERIAL_COMMAND-"serial --speed-115200 --unit-0 --word-8 --parity-no --stop-1"' >> /etc/default/grub
echo '# The loopback network interface' > /etc/network/interfaces
echo 'auto lo' >> /etc/network/interfaces
echo 'iface lo inet loopback' >> /etc/network/interfaces
echo '# The primary network interface' >> /etc/network/interfaces
echo 'auto eth0' >> /etc/network/interfaces
echo 'iface eth0 inet static' >> /etc/network/interfaces
echo 'address 192.168.1.181' >> /etc/network/interfaces
echo 'gateway 192.168.1.181.254' >> /etc/network/interfaces
echo 'netmask 255.255.255.0' >> /etc/network/interfaces
echo 'network 192.168.1.181.0' >> /etc/network/interfaces
echo 'broadcast 192.168.1.181.255' >> /etc/network/interfaces

# Configure hosts file

echo 'nameserver 192.168.1.191' > /etc/resolvconf/resolv.conf.d/base
echo 'nameserver 8.8.8.8' >> /etc/resolvconf/resolv.conf.d/base
echo 'search local' >> /etc/resolvconf/resolv.conf.d/base

# Puppet configuration

echo '[main]' > /etc/puppet/puppet.conf
echo 'logdir-/var/log/puppet' >> /etc/puppet/puppet.conf
echo 'vardir-/var/lib/puppet' >> /etc/puppet/puppet.conf
echo 'ssldir-/var/lib/puppet/ssl' >> /etc/puppet/puppet.conf
echo 'rundir-/var/run/puppet' >> /etc/puppet/puppet.conf
echo 'factpath-$vardir/lib/facter' >> /etc/puppet/puppet.conf
echo 'templatedir-$confdir/templates' >> /etc/puppet/puppet.conf

puppet agent --test

# Disable script and reboot

update-rc.d -f firstboot remove
/sbin/reboot


Creating:       PXE boot file for ubuntu1404vm01 with MAC address 2A:16:87:B1:6A:38
Executing:      cd /etc/netboot ; ln -s ubuntu_14_04_x86_64/images/pxeboot/netboot/pxelinux.0 012A1687B16A38.pxelinux
Creating:       PXE configuration file /etc/netboot/pxelinux.cfg/01-2a-16-87-b1-6a-38
Executing:      cp /tmp/pxecfg /etc/netboot/pxelinux.cfg/01-2a-16-87-b1-6a-38 ; rm /tmp/pxecfg

Information:    Contents of file /etc/netboot/pxelinux.cfg/01-2a-16-87-b1-6a-38

DEFAULT LINUX
LABEL LINUX
  KERNEL /ubuntu_14_04_x86_64/images/pxeboot/vmlinuz
  APPEND auto-true priority-critical preseed/url-http://192.168.1.191/clients/ubuntu_14_04_x86_64/ubuntu1404vm01/ubuntu1404vm01.cfg console-keymaps-at/keymap-us locale-en_US hostname-ubuntu1404vm01 initr
d-/ubuntu_14_04_x86_64/images/pxeboot/netboot/ubuntu-installer/amd64/initrd.gz text


Checking:
         If DHCPd configuration contains ubuntu1404vm01
Executing:      cat /etc/inet/dhcpd4.conf | grep 'ubuntu1404vm01'
Information:    Setting date string to Wed_Apr_09_12_53_03_UTC_2014
Archiving:      File /etc/inet/dhcpd4.conf to /opt/modest/backupdhcpd4.conf.Wed_Apr_09_12_53_03_UTC_2014
Executing:      cp /etc/inet/dhcpd4.conf /opt/modest/backupdhcpd4.conf.Wed_Apr_09_12_53_03_UTC_2014
Updating:       DHCPd file /etc/inet/dhcpd4.conf
Executing:      cp /tmp/dhcp_ubuntu1404vm01 /etc/inet/dhcpd4.conf ; rm /tmp/dhcp_ubuntu1404vm01
Refresh:        Service svc:/network/dhcp/server:ipv4
Executing:      svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
Checking:       DHCPd is running
Executing:      svcs -l svc:/network/dhcp/server:ipv4
Output:         fmri         svc:/network/dhcp/server:ipv4
Output:         name         ISC DHCP Server
Output:         enabled      true
Output:         state        maintenance
Output:         next_state   none
Output:         state_time   April  9, 2014 12:53:04 PM EST
Output:         logfile      /var/svc/log/network-dhcp-server:ipv4.log
Output:         restarter    svc:/system/svc/restarter:default
Output:         contract_id
Output:         manifest     /lib/svc/manifest/network/dhcp/isc-dhcp-server.xml
Output:         dependency   require_all/refresh svc:/milestone/multi-user (online)
Output:         dependency   exclude_all/none svc:/network/dhcp-server (uninitialized)
Refresh:        Service svc:/network/dhcp/server:ipv4
Executing:      svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
Checking:       Hosts file for ubuntu1404vm01
Executing:      cat /etc/hosts |grep -v '^#' |grep 'ubuntu1404vm01' |grep '192.168.1.181'
Information:    Setting date string to Wed_Apr_09_12_53_13_UTC_2014
Archiving:      File /etc/hosts to /opt/modest/backuphosts.Wed_Apr_09_12_53_13_UTC_2014
Executing:      cp /etc/hosts /opt/modest/backuphosts.Wed_Apr_09_12_53_13_UTC_2014
Adding:         Host ubuntu1404vm01 to /etc/hosts
Executing:      echo '192.168.1.181 ubuntu1404vm01.local ubuntu1404vm01' >> /etc/hosts
```

Another example of adding a PS client to the server:

```
./modest.rb --action create --client ubuntu1410vb01 -e 2A:16:87:B1:6A:40 -a x86_64 --ip 192.168.2.181 --service ubuntu_14_10_x86_64 --verbose --defaults
Information:    Running in verbose mode
Information:    Setting publisher host to 10081
Information:    Client ethernet MAC address is 2A:16:87:B1:6A:40
Information:    Client IP address is 192.168.2.181
Information:    Setting architecture to x86_64
Information     Running in client mode
Information:    Home directory /root
Information:    Setting work directory to /opt/modest
Information:    Setting temporary directory to /opt/modest
Changing ownership of /opt/modest to 0
Executing:      chown -R 0 /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0 |grep net |head -1 |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.2.100
Information:    Setting client name to ubuntu1410vb01
Information:    Setting service name to ubuntu_14_10_x86_64
Information:    Not running in windowed mode
Information:    Setting answers to defaults
Checking:       DHCPd config for subnet entry
Executing:      cat /etc/inet/dhcpd4.conf | grep 'subnet 192.168.2.0'
Output:         subnet 192.168.2.0 netmask 255.255.255.0 {
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for clients
Executing:      cat /etc/apache2/2.2/httpd.conf |grep '/clients'
Output:         <Directory /export/clients>
Output:         Alias /clients /export/clients
Information:    Creating /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01 with mount point /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01
Executing:      zfs create -o mountpoint=/export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01 rpool/export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01
cannot create 'rpool/export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01': parent does not exist
Creating:       /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01
Executing:      mkdir -p '/export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01'
Processing:     Value for language
Setting:        Parameter language to en
Processing:     Value for country
Setting:        Parameter country to AU
Processing:     Value for locale
Setting:        Parameter locale to en_US
Processing:     Value for console
Processing:     Value for layout
Processing:     Value for interface
Setting:        Parameter interface to eth0
Processing:     Value for disable_autoconfig
Setting:        Parameter disable_autoconfig to true
Processing:     Value for disable_dhcp
Setting:        Parameter disable_dhcp to true
Processing:     Value for nameserver
Setting:        Parameter nameserver to 8.8.8.8
Processing:     Value for ip
Setting:        Parameter ip to 192.168.2.181
Processing:     Value for netmask
Setting:        Parameter netmask to 255.255.255.0
Processing:     Value for gateway
Setting:        Parameter gateway to 192.168.2.254
Processing:     Value for broadcast
Setting:        Parameter broadcast to 192.168.2.255
Processing:     Value for network_address
Setting:        Parameter network_address to 192.168.2.0
Processing:     Value for static
Setting:        Parameter static to true
Processing:     Value for hostname
Setting:        Parameter hostname to ubuntu1410vb01
Processing:     Value for nic
Setting:        Parameter nic to eth0
Processing:     Value for domain
Setting:        Parameter domain to local
Processing:     Value for firmware
Processing:     Value for clock
Setting:        Parameter clock to false
Processing:     Value for timezone
Setting:        Parameter timezone to Australia/Victoria
Processing:     Value for timeserver
Setting:        Parameter timeserver to 0.au.pool.ntp.org
Processing:     Value for mirror_country
Setting:        Parameter mirror_country to manual
Processing:     Value for mirror_hostname
Setting:        Parameter mirror_hostname to mirror.aarnet.edu.au
Processing:     Value for mirror_directory
Setting:        Parameter mirror_directory to /ubuntu
Processing:     Value for mirror_proxy
Setting:        Parameter mirror_proxy to 
Setting:        Parameter mirror_proxy to 
Processing:     Value for partition_method
Setting:        Parameter partition_method to regular
Processing:     Value for purge_existing
Setting:        Parameter purge_existing to true
Processing:     Value for partition_write
Setting:        Parameter partition_write to true
Processing:     Value for filesystem_layout
Setting:        Parameter filesystem_layout to atomic
Processing:     Value for partition_label
Processing:     Value for partition_finish
Processing:     Value for partition_confirm
Processing:     Value for partition_nooverwrite
Processing:     Value for kernel_image
Setting:        Parameter kernel_image to linux-generic
Processing:     Value for additional_packages
Setting:        Parameter additional_packages to avahi-daemon,libterm-readkey-perl,nfs-common,openssh-server,puppet,python-software-properties,software-properties-common,curl,sysv-rc-conf,lsb-core
Processing:     Value for root_login
Setting:        Parameter root_login to false
Processing:     Value for make_user
Setting:        Parameter make_user to true
Processing:     Value for root_password
Setting:        Parameter root_password to XXXX
Processing:     Value for root_crypt
Setting:        Parameter root_crypt to $1$e3zbNVLg$CuLInp2CEr5K/F5UNm2cu0
Setting:        Parameter root_crypt to $1$TCa8OhOy$72KXSOkpYc7sKa0YpF2E6.
Processing:     Value for admin_fullname
Setting:        Parameter admin_fullname to Sys Admin
Processing:     Value for admin_username
Setting:        Parameter admin_username to administrator
Processing:     Value for admin_password
Setting:        Parameter admin_password to YYYY
Processing:     Value for admin_crypt
Setting:        Parameter admin_crypt to $1$k/hcMOfu$P2IF/1BKjgzPzWyLQf1Tw1
Setting:        Parameter admin_crypt to $1$ImvSz98d$tsUKL6y1idbmDI8Kv1GAv1
Processing:     Value for admin_groups
Setting:        Parameter admin_groups to wheel
Processing:     Value for admin_home_encrypt
Setting:        Parameter admin_home_encrypt to false
Processing:     Value for install_grub_mbr
Setting:        Parameter install_grub_mbr to true
Processing:     Value for reboot_note
Processing:     Value for late_command
Setting:        Parameter late_command to chroot /target sh -c "/usr/bin/curl -o /tmp/postinstall http://192.168.2.100/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_post.sh && /bin/sh -x /tmp/postinstall"
Creating:       Preseed file /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01.cfg for ubuntu1410vb01
Executing:      cp /tmp/preseed_ubuntu1410vb01 /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01.cfg ; rm /tmp/preseed_ubuntu1410vb01

Information:    Contents of file /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01.cfg

d-i debian-installer/language string en
d-i debian-installer/country string AU
d-i debian-installer/locale string en_US
d-i console-setup/ask_detect boolean false
d-i keyboard-configuration/layoutcode string us
d-i netcfg/choose_interface select eth0
d-i netcfg/disable_autoconfig boolean true
d-i netcfg/disable_dhcp boolean true
d-i netcfg/get_nameservers string 8.8.8.8
d-i netcfg/get_ipaddress string 192.168.2.181
d-i netcfg/get_netmask string 255.255.255.0
d-i netcfg/get_gateway string 192.168.2.254
d-i netcfg/confirm_static boolean true
d-i netcfg/get_hostname string ubuntu1410vb01
d-i netcfg/get_domain string local
d-i hw-detect/load_firmware boolean false
d-i clock-setup/utc string false
d-i time/zone string Australia/Victoria
d-i clock-setup/ntp-server string 0.au.pool.ntp.org
d-i mirror/country string manual
d-i mirror/http/hostname string mirror.aarnet.edu.au
d-i mirror/http/directory string /ubuntu
d-i mirror/http/proxy string 
d-i partman-auto/method string regular
d-i partman-lvm/purge_lvm_from_device boolean true
d-i partman-lvm/confirm boolean true
d-i partman-auto/choose_recipe select atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true
d-i base-installer/kernel/image string linux-generic
d-i pkgsel/include string avahi-daemon,libterm-readkey-perl,nfs-common,openssh-server,puppet,python-software-properties,software-properties-common,curl,sysv-rc-conf,lsb-core
d-i passwd/root-login boolean false
d-i passwd/make-user boolean true
d-i passwd/root-password-crypted password $1$y9q715On$5WiSXHVVSW1Z03l.ZC2Aj0
d-i passwd/user-fullname string Sys Admin
d-i passwd/username string administrator
d-i passwd/user-password-crypted password $1$rNo/jg8I$wKXqb9MTsS.fCnfo4cfCV1
d-i passwd/user-default-groups string wheel
d-i user-setup/encrypt-home boolean false
d-i grub-installer/only_debian boolean true
d-i finish-install/reboot_in_progress note 
d-i preseed/late_command string chroot /target sh -c "/usr/bin/curl -o /tmp/postinstall http://192.168.2.100/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_post.sh && /bin/sh -x /tmp/postinstall"

Creating:       Post install script /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_post.sh
Executing:      cp /tmp/postinstall_ubuntu1410vb01 /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_post.sh ; rm /tmp/postinstall_ubuntu1410vb01
Information:    Install file /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_post.sh contents:

#!/bin/sh
/usr/bin/curl -o /root/firstboot http://192.168.2.100/ubuntu_14_10_x86_64/ubuntu1410vb01_first_boot.sh
chmod +x /root/firstboot
echo '### BEGIN INIT INFO' > /etc/init.d/firstboot
echo '# Provides:        firstboot' > /etc/init.d/firstboot
echo '# Required-Start:  $networking' > /etc/init.d/firstboot
echo '# Required-Stop:   $networking' > /etc/init.d/firstboot
echo '# Default-Start:   2 3 4 5' > /etc/init.d/firstboot
echo '# Default-Stop:    0 1 6' > /etc/init.d/firstboot
echo '# Short-Description: A script that runs once' > /etc/init.d/firstboot
echo '# Description: A script that runs once' > /etc/init.d/firstboot
echo '### END INIT INFO' > /etc/init.d/firstboot
echo '' > /etc/init.d/firstboot
echo 'cd /root ; /usr/bin/nohup sh -x /root/firstboot &' > /etc/init.d/firstboot

chmod +x /etc/init.d/firstboot
update-rc.d firstboot defaults


Creating:       Post install script /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_first_boot.sh
Executing:      cp /tmp/postinstall_ubuntu1410vb01 /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_first_boot.sh ; rm /tmp/postinstall_ubuntu1410vb01
Information:    Install file /export/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01_first_boot.sh contents:

#!/bin/sh
# Install additional pacakges

sleep 30

export TERM=vt100
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
locale-gen en_US.UTF-8
dpkg-reconfigure locales

# Configure apt mirror

cp /etc/apt/sources.list /etc/apt/sources.list.orig
sed -i 's,au.archive.ubuntu.com,mirror.aarnet.edu.au,g' /etc/apt/sources.list

apt-get update

# Install VM tools

if [ "`dmidecode |grep VMware`" ]; then
  apt-get install -y --no-install-recommends open-vm-tools
fi

# Setup sudoers

echo "administrator ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/administrator

# Enable serial console

echo 'start on stopped rc or RUNLEVEL=[12345]' > /etc/init/ttyS0.conf
echo 'stop on runlevel [!12345]' >> /etc/init/ttyS0.conf
echo 'respawn' >> /etc/init/ttyS0.conf
echo 'exec /sbin/getty -L 115200 ttyS0 vt100' >> /etc/init/ttyS0.conf
start ttyS0

# Configure network

sed -i 's/^#GRUB_TERMINAL/GRUB_TERMINAL=console/' /etc/default/grub
echo 'GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"' >> /etc/default/grub
echo '# The loopback network interface' > /etc/network/interfaces
echo 'auto lo' >> /etc/network/interfaces
echo 'iface lo inet loopback' >> /etc/network/interfaces
echo '# The primary network interface' >> /etc/network/interfaces
echo 'auto eth0' >> /etc/network/interfaces
echo 'iface eth0 inet static' >> /etc/network/interfaces
echo 'address 192.168.2.181' >> /etc/network/interfaces
echo 'gateway 192.168.2.254' >> /etc/network/interfaces
echo 'netmask 255.255.255.0' >> /etc/network/interfaces
echo 'network 192.168.2.0' >> /etc/network/interfaces
echo 'broadcast 192.168.2.255' >> /etc/network/interfaces

# Configure hosts file

echo 'nameserver 192.168.2.100' > /etc/resolvconf/resolv.conf.d/base
echo 'nameserver 8.8.8.8' >> /etc/resolvconf/resolv.conf.d/base
echo 'search local' >> /etc/resolvconf/resolv.conf.d/base

# Puppet configuration

echo '[main]' > /etc/puppet/puppet.conf
echo 'logdir=/var/log/puppet' >> /etc/puppet/puppet.conf
echo 'vardir=/var/lib/puppet' >> /etc/puppet/puppet.conf
echo 'ssldir=/var/lib/puppet/ssl' >> /etc/puppet/puppet.conf
echo 'rundir=/var/run/puppet' >> /etc/puppet/puppet.conf
echo 'factpath=$vardir/lib/facter' >> /etc/puppet/puppet.conf
echo 'templatedir=$confdir/templates' >> /etc/puppet/puppet.conf

puppet agent --test

# Disable script and reboot

update-rc.d -f firstboot remove
/sbin/reboot


Creating:       PXE boot file for ubuntu1410vb01 with MAC address 2A:16:87:B1:6A:40
Executing:      cd /etc/netboot ; ln -s ubuntu_14_10_x86_64/images/pxeboot/netboot/pxelinux.0 012A1687B16A40.pxelinux
Creating:       PXE configuration file /etc/netboot/pxelinux.cfg/01-2a-16-87-b1-6a-40
Executing:      cp /tmp/pxecfg /etc/netboot/pxelinux.cfg/01-2a-16-87-b1-6a-40 ; rm /tmp/pxecfg

Information:    Contents of file /etc/netboot/pxelinux.cfg/01-2a-16-87-b1-6a-40

DEFAULT LINUX
LABEL LINUX
  KERNEL /ubuntu_14_10_x86_64/images/pxeboot/vmlinuz
  APPEND auto=true priority=critical preseed/url=http://192.168.2.100/clients/ubuntu_14_10_x86_64/ubuntu1410vb01/ubuntu1410vb01.cfg console-keymaps-at/keymap=us locale=en_US hostname=ubuntu1410vb01 domain=local interface=eth0 netcfg/get_ipaddress=192.168.2.181 netcfg/get_netmask=255.255.255.0 netcfg/get_gateway=192.168.2.254 netcfg/get_nameservers=8.8.8.8 netcfg/disable_dhcp=true initrd=/ubuntu_14_10_x86_64/images/pxeboot/netboot/ubuntu-installer/amd64/initrd.gz text

Checking:
         If DHCPd configuration contains ubuntu1410vb01
Executing:      cat /etc/inet/dhcpd4.conf | grep 'ubuntu1410vb01'
Information:    Setting date string to 2014_12_02_10_52_00_UTC
Archiving:      File /etc/inet/dhcpd4.conf to /opt/modest/backupdhcpd4.conf.2014_12_02_10_52_00_UTC
Executing:      cp /etc/inet/dhcpd4.conf /opt/modest/backupdhcpd4.conf.2014_12_02_10_52_00_UTC
Updating:       DHCPd file /etc/inet/dhcpd4.conf
Executing:      cp /tmp/dhcp_ubuntu1410vb01 /etc/inet/dhcpd4.conf ; rm /tmp/dhcp_ubuntu1410vb01
Refresh:        Service svc:/network/dhcp/server:ipv4
Executing:      svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
Checking:       DHCPd is running
Executing:      svcs -l svc:/network/dhcp/server:ipv4
Output:         fmri         svc:/network/dhcp/server:ipv4
Output:         name         ISC DHCP Server
Output:         enabled      true
Output:         state        online
Output:         next_state   none
Output:         state_time   December  2, 2014 10:52:01 AM EST
Output:         logfile      /var/svc/log/network-dhcp-server:ipv4.log
Output:         restarter    svc:/system/svc/restarter:default
Output:         contract_id  177 
Output:         manifest     /lib/svc/manifest/network/dhcp/isc-dhcp-server.xml
Output:         dependency   require_all/refresh svc:/milestone/multi-user (online)
Output:         dependency   exclude_all/none svc:/network/dhcp-server (uninitialized)
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Checking:       Status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         16:50:38 svc:/network/tftp/udp6:default
Checking:       Hosts file for ubuntu1410vb01
Executing:      cat /etc/hosts |grep -v '^#' |grep 'ubuntu1410vb01' |grep '192.168.2.181'
Information:    Setting date string to 2014_12_02_10_52_05_UTC
Archiving:      File /etc/hosts to /opt/modest/backuphosts.2014_12_02_10_52_05_UTC
Executing:      cp /etc/hosts /opt/modest/backuphosts.2014_12_02_10_52_05_UTC
Adding:         Host ubuntu1410vb01 to /etc/hosts
Executing:      echo "192.168.2.181\tubuntu1410vb01.local\tubuntu1410vb01\t# administrator" >> /etc/hosts

To connect to the serial console of this machine once booted run the following command:

If you wish to disconnect from this session use CTRL-Q
```
