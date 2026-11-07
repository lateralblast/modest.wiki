
AutoYast is an OS deployment technology for SuSE/SLES Linux.

Server commands are run on the Deployment Server. The client configuration
commands are run on the Deployment Server, and the client creation commands are
run on the host.

The commands are split into three types:

- Server configuration
  - Creating OS deployment repositories from the OS installation media (ISOs)
- Client creation
  - Client VM creation
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section refers to the server related commands. For the client related
commands refer to the [AutoYast Client Examples](AutoYast-Client).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

Server Command Examples
-----------------------

List AY services:

```
./modest.rb --action list --type service --method autoyast
```

Configure a AY service (from ISO):

```
./modest.rb --action create --mode server --method autoyast --file /export/isos/SLES-11-SP2-DVD-x86_64-GM-DVD1.iso
```

Or, allow MODEST to auto-detect the mode and method based on the name of the ISO:

```
./modest.rb --action create --file /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD1.iso
```

List AY Images/Instances (ISOs):

```
./modest.rb --action list --mode server --method autoyast --type iso
```

Delete AY Instance:

```
./modest.rb --action delete --mode server --method autoyast --service sles_12_0_x86_64 --defaults
```

AutoYast Server Usage Examples
------------------------------

List AutoYast Services:

```
./modest.rb --action list --method autoyast --type service

AutoYast services:

sles_12_0_x86_64
```

List AutoYast Images/Instances:

```
./modest.rb --action list --mode server --method autoyast --type iso

ISO file:       /export/isos/SLES-11-SP2-DVD-x86_64-GM-DVD1.iso
Distribution:   sles
Version:        11.2
Architecture:   x86_64
Service Name:   sles_11_2_x86_64 (exists)
```

Create SuSE Install Image from ISO:

```
./modest.rb --action create --file /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD1.iso --verbose

Information:    Runing in verbose mode
Information:    Home directory /root
Information:    Setting work directory to /opt/mode
Information:    Setting temporary directory to /opt/mode
Determining:    Default host IP
Executing:      ipadm show-addr net0 |grep net |head -1 |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.2.99
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Information:    Checking status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         Mar_01   svc:/network/tftp/udp6:default
Information:    Checking publisher is online
Executing:      pkg publisher | grep online
Output:         solaris                     origin   online F file:///export/repo/sol_11_3/
Information:    Setting apache allow range to 192.168.2 192.168.1.0
Information:    Setting console mode to: text
Information:    Setting model to:
Information:    Setting install type to: iso
Information:    Setting service name to sles_12_x86_64
Information:    Setting OS name to sles
Information:    Home directory /root
Information:    Setting work directory to /opt/mode
Information:    Setting temporary directory to /opt/mode
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Information:    Checking status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         Mar_01   svc:/network/tftp/udp6:default
Information:    Checking publisher is online
Executing:      pkg publisher | grep online
Output:         solaris                     origin   online F file:///export/repo/sol_11_3/
Information:    Setting apache allow range to 192.168.2 192.168.1.0
Checking:       DHCPd config for subnet entry
Executing:      cat /etc/inet/dhcpd4.conf | grep 'subnet 192.168.2.0'
Output:         subnet 192.168.2.0 netmask 255.255.255.0 {
Checking:       Apache confing file /etc/apache2/2.2/httpd.conf for sles_12_0_x86_64
Executing:      cat /etc/apache2/2.2/httpd.conf |grep '/sles_12_0_x86_64'
Archiving:      Apache config file /etc/apache2/2.2/httpd.conf to /etc/apache2/2.2/httpd.conf.no_sles_12_0_x86_64
Executing:      cp /etc/apache2/2.2/httpd.conf /etc/apache2/2.2/httpd.conf.no_sles_12_0_x86_64
Adding:         Directory and Alias entry to /etc/apache2/2.2/httpd.conf
Copying:        Apache config file so it can be edited
Executing:      cp /etc/apache2/2.2/httpd.conf /tmp/httpd.conf ; chown 0 /tmp/httpd.conf
Updating:       Apache config file
Executing:      cp /tmp/httpd.conf /etc/apache2/2.2/httpd.conf ; rm /tmp/httpd.conf
Information:    Checking status of service svc:/network/http:apache22
Executing:      svcs svc:/network/http:apache22 |grep -v STATE
Output:         online         Feb_28   svc:/network/http:apache22
Refresh:        Service svc:/network/http:apache22
Executing:      svcadm refresh svc:/network/http:apache22 ; sleep 5
Information:    Creating /export/repo/sles_12_0_x86_64 with mount point /export/repo/sles_12_0_x86_64
Executing:      zfs create -o mountpoint=/export/repo/sles_12_0_x86_64 rpool/export/repo/sles_12_0_x86_64
Information:    Setting rpool/export/repo/sles_12_0_x86_64 mount point to /export/repo/sles_12_0_x86_64
Executing:      zfs set mountpoint=/etc/netboot/sles_12_0_x86_64 rpool/export/repo/sles_12_0_x86_64
Information:    Checking directory /export/repo/sles_12_0_x86_64/boot exits
Information:    Processing: /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD1.iso
Checking:       Existing mounts
Executing:      df |awk '{print $1}' |grep '^/cdrom$'
Information:    Mounting ISO /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD1.iso on /cdrom
Executing:      mount -F hsfs /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD1.iso /cdrom
Checking:       If we can copy data from full repo ISO
Information:    Creating: /export/repo/sles_12_0_x86_64/suse
Executing:      mkdir -p '/export/repo/sles_12_0_x86_64/suse'
Copying:        /cdrom contents to /export/repo/sles_12_0_x86_64
Executing:      rsync -a /cdrom/* /export/repo/sles_12_0_x86_64
Unmounting:     ISO mounted on /cdrom
Executing:      umount /cdrom
Information:    Processing: /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD2.iso
Checking:       Existing mounts
Executing:      df |awk '{print $1}' |grep '^/cdrom$'
Information:    Mounting ISO /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD2.iso on /cdrom
Executing:      mount -F hsfs /export/isos/SLES-12-Server-DVD-x86_64-GM-DVD2.iso /cdrom
Checking:       If we can copy data from full repo ISO
Unmounting:     ISO mounted on /cdrom
Executing:      umount /cdrom
Information:    Locating syslinux package
Executing:      cd /export/repo/sles_12_0_x86_64/suse ; find . -name 'syslinux-[0-9]*' |grep 'x86_64'
Output:         ./x86_64/syslinux-4.04-32.14.x86_64.rpm
Information:    Copying PXE boot files from /export/repo/sles_12_0_x86_64/suse/x86_64/syslinux-4.04-32.14.x86_64.rpm to /etc/netboot/sles_12_0_x86_64
Executing:      cd /etc/netboot/sles_12_0_x86_64 ; /opt/mode/bin/rpm2cpio /export/repo/sles_12_0_x86_64/suse/x86_64/syslinux-4.04-32.14.x86_64.rpm | cpio -iud
3967 blocks
```

