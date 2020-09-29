
The Server functionality of modest is provided by the Deployment Server. As
previously discussed the Deployment Server is usually a VM residing on the host.

Index
-----

- [AI](4.1.-AI-Server-Examples)
- [Jumpstart](4.2.-Jumpstart-Server-Examples)
- [Kickstart](4.3.-Kickstart-Server-Examples)
- [LDom](4.4.-LDom-Server-Examples)
- [LXC](4.5.-Linux-Container-Server-Examples)
- [Preseed](4.6.-Preseed-Server-Examples)
- [vShpere](4.7.-Sphere-Server-Examples)
- [Zones](4.8.-Zone-Server-Examples)
- [AutoYast](4.9-AutoYast-Server-Examples)

Deployment Server Overview
--------------------------

As I often need to test Solaris builds, especially Solaris 11 AI installs,
I use Solaris 11 as the deployment server VM for all Operating Sytems.
I generally run this VM and the VMs I build using it on MacOS X, so a lot of the
provisioning code for the blank VMs is writen with MacOS X in mind.

I have done some work to allow other Operating Systems such as OS X and Linux
to be deployment servers, but Solaris 11 is the most tested. Currently AI is
only supported on Solaris 11. This documentation uses Solaris 11 as the
deployment server. This allows me to deploy all the supported Operating Systems
from one server. I have been using Solaris 11 Update 1. If you are not deploying
Solaris, Linux should work.

The script copies the OS installation media into a directory from the ISO.
This directory can be considered as the repository for the OS deployment.
Another reason I have chosen Solaris is so I can use ZFS for OS deployment
repository / filesystems. This allows the OS deployment repository to have
snapshots taken back. This is especially useful when the deployment repository
needs to be patched. The change can easily be rolled back, or multiple patch
levels can be kept without needing to duplicate the entire repository and thus
save on disk space.

Layout:
- Deployment repositories reside in /export/repo
- ISOs reside in /export/isos
- Client configurations reside in /export/clients
- OS Images (e.g. flash archives) reside in /export/images
- AI repositories resides in /export/auto_install
- TFTP configurations reside in /etc/netboot

Requirements:
- VM hostonly network (configured by script)
  - By default this is configure as the 192.168.2.0 network
- Routing between VM hostonly network and host for SSH etc (configured by script)
- Solaris 11 Install media (if you want to be able to deploy everything)
- Enough disk space for the OS media (ISO) you wish to build deployment repository from
- VMware or VirtualBox VM with
  - Solaris 11 or Linux if you are not deploying Solaris machines
  - 1G of RAM
  - Enough space to house deployment repositories

Steps:
- Configure Host
- Build Deployment Server VM
- Install VMware Tools or VirtualBox Additions
  - Allows shared filesystems to be used if you intend to use them for things like ISOs
- Configure VM

Configure Host
--------------

To isolate the VMs from the external network and so each machine has it's own
IP hostonly networking is used. This is offered by both VMware and VirtualBox.
This is automatically done by the script when creating a VMware or VirtualBox VM.
You can override this functionality by forcing the network type. By default the
network type is hostonly.

The default host-only network layout for VMware Fusion is as follows:

```
__ External network __ External Interface (e.g. en0)
   e.g. 192.168.1.0    e.g. 192.168.1.100 
                               |
                               |
                            VM Host
                               |
                               |
                        Host-only Interface (e.g. vmnet1) __ Host-only network
                        e.g. 192.168.2.254                   e.g. 192.168.2.0
                                                                     |
                                                                     |
                                _____________________________________|
                                |
            ____________________|____________________
            |                   |                   |
            |                   |                   |
  Deployment Server        Test Server 1
  e.g. 192.168.2.1         e.g 192.168.2.101                                     
```

The default host-only network layout for VirtualBox is as follows:

```
__ External network __ External Interface (e.g. en0)
   e.g. 192.168.1.0    e.g. 192.168.1.100 
                               |
                               |
                            VM Host
                               |
                               |
                        Host-only Interface (e.g. vmnet1) __ Host-only network
                        e.g. 192.168.3.254                   e.g. 192.168.3.0
                                                                     |
                                                                     |
                                _____________________________________|
                                |
            ____________________|____________________
            |                   |                   |
            |                   |                   |
  Deployment Server        Test Server 1
  e.g. 192.168.3.1         e.g 192.168.3.101                                     
```

This step can be done by executing the following command for VirtualBox:

```
./modest.rb --action check --vm vbox
```

Or, by executing the following command for VMware Fusion:

```
./modest.rb --action check --vm fusion
```

So the VMs can be connected to via SSH, and so the VMs have access to the
external network, IP forwarding is enabled and NAT firewall rules are added to
the host to enable this. These rules are not permanent. They will not survive a
reboot. This is automatically done by the script when creating a VMware or
VirtualBox VM.

Currently the setup forwards all ports, you will probably want to review this.

To enable IP forwarding the script performs the following commands:

```
sudo sysctl net.inet.ip.forwarding=1
```

To set up NAT between the Host network and the Guest (hostonly) network on OS X
10.9 (Mavericks and earlier) the following firewall and NAT rules are created:

```
sudo /sbin/ipfw add 100 divert natd ip from any to any via HOST_NET
sudo /usr/sbin/natd -interface HOST_NET -use_sockets -same_ports -unregistered_only -dynamic -clamp_mss -enable_natportmap -natportmap_interface VM_NET
```

On OS X 10.10 (Yosemite) the following firewall and NAT rules are created using
pfctl. The process is similar to this:

```
echo "nat on HOST_NET from VM_NET:network to any -> (HOST_NET)" > ./pfrule
echo "pass inet proto icmp all" >> ./pfrule
echo "pass in on VM_NET proto udp from any to any port domain keep state" >> ./pfrule
echo "pass quick on HOST_NET proto udp from any to any port domain keep state" >> ./pfrule
sudo pfctl -e
sudo pfctl -f ./pfrule
```

Where HOST_NET is the host network, and VM_NET is the VM hostonly network.

Build Deployment Server VM
--------------------------

These commands can be used to create a base VM for building the Deployment Server VM.
Examples are provided for both VirtualBox and VMware Fusion.

To create and manually setup (you'll need to run through the OS install manually) a Solaris 11 VMware Fusion VM with a 50G disk and attach an ISO:

```
./modest.rb --action create --vm fusion --os-type solaris --release 11 --name sol11u03vm01 --mac 00:50:56:38:1E:6B --ip 192.168.2.99 --size 50G --file /export/isos/soll-11_3-text-x86.iso
```

To create a Solaris 11 VMware Fusion VM using Packer (this will automatically setup the OS) with a 50G disk with a predefined MAC Address, IP address and attach an ISO:

```
./modest.rb --action create --vm fusion --os-type solaris --release 11 --name sol11u03vm01 --mac 00:50:56:38:1E:6B --size 50G --file /export/isos/sol-11_3-text-x86.iso --ip 192.168.2.99 --type packer --defaults
./modest.rb --action build --vm fusion --name sol11u03vm01
./modest.rb --action import --vm fusion --name sol11u03vm01 --type packer
```

To boot the created (remember if you created it without packer you'll need to install and set up the OS manuall) VMware Fusion VM:

```
./modest.rb --action boot --vm fusion --name sol11u03vm01
```

To add a hosts file entry for your newly VMware Fusion VM:

```
./modest.rb --action add --name sol11u03vm01 --ip 192.168.2.99
```

To boot the created VirtualBox VM:

```
./modest.rb --action boot --vm vbox --name sol11u03vb01
```

To add a hosts file entry for your newly VirtualBox VM:

```
./modest.rb --action add --name sol11u03vb01 --ip 192.168.2.99
```

Install Solaris 11 from CD. Make sure you have enough disks space for all the
Operating Systems you wish to depoloy. Allowing 4-5G per OS you plan to deploy
is a good place to start.

You could mount the install filesystems via NFS, loopback or shared filesystem,
but I prefer to have the filesystems bundled with the VM so I can move it all
together. However, as the ISOs are only used when setting the install services
for the Operating Systems, I usually mount the filesystem with ISOs via NFS,
loopback or shared filesystem to save on space.

Install VirtualBox Guest Additions on Deployment Server VM (Solaris)
--------------------------------------------------------------------

An example installation of VirtualBox Guest Additions. The ISO is automatically
to the VM during it's creation. Where possible installation is being added to
the post install scripts. As the Deployment Server is the first VM created, this
will need to be done manually. 

Examples are provided for installing VMware tools in a VMware Fusion Guest VM
at the end of this section.

Installing VirtualBox Guest Additions ISO in a Solaris Guest VM:

```
mkdir /mnt/cdrom
mount -r -F hsfs /dev/dsk/cXt0d0s2 /mnt/cdrom
cd /mnt/cdrom
echo y |pkgadd -d VBoxSolarisAdditions.pkg all

Processing package instance <SUNWvboxguest> from </mnt/cdrom/VBoxSolarisAdditions.pkg>

Oracle VM VirtualBox Guest Additions(i386) 4.3.12,REV-r93733.2014.05.16.14.35
Oracle Corporation
Using </> as the package base directory.
## Processing package information.
## Processing system information.
## Verifying package dependencies.
## Verifying disk space requirements.
## Checking for conflicts with packages already installed.
## Checking for setuid/setgid programs.

This package contains scripts which will be executed with super-user
permission during the process of installing this package.

Do you want to continue with the installation of <SUNWvboxguest> [y,n,?]
Installing Oracle VM VirtualBox Guest Additions as <SUNWvboxguest>

## Installing part 1 of 1.
/etc/fs/vboxfs/mount <symbolic link>
/opt/VirtualBoxAdditions/1099.vboxclient
/opt/VirtualBoxAdditions/LICENSE
/opt/VirtualBoxAdditions/VBox.sh
/opt/VirtualBoxAdditions/amd64/VBoxClient.Z
/opt/VirtualBoxAdditions/amd64/VBoxControl.Z
/opt/VirtualBoxAdditions/amd64/VBoxService.Z
/opt/VirtualBoxAdditions/amd64/pam_vbox.so
/opt/VirtualBoxAdditions/amd64/vboxfs
/opt/VirtualBoxAdditions/amd64/vboxfs_s10
/opt/VirtualBoxAdditions/amd64/vboxfsmount
/opt/VirtualBoxAdditions/amd64/vboxmslnk
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_110.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_111.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_112.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_113.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_114.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_13.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_14.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_15.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_16.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_17.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_18.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_19.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_70.so.Z
/opt/VirtualBoxAdditions/amd64/vboxvideo_drv_71.so.Z
/opt/VirtualBoxAdditions/i386/VBoxClient.Z
/opt/VirtualBoxAdditions/i386/VBoxControl.Z
/opt/VirtualBoxAdditions/i386/VBoxService.Z
/opt/VirtualBoxAdditions/i386/pam_vbox.so
/opt/VirtualBoxAdditions/i386/vboxfs
/opt/VirtualBoxAdditions/i386/vboxfs_s10
/opt/VirtualBoxAdditions/i386/vboxfsmount
/opt/VirtualBoxAdditions/i386/vboxmslnk
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_110.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_111.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_112.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_113.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_114.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_13.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_14.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_15.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_16.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_17.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_18.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_19.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_70.so.Z
/opt/VirtualBoxAdditions/i386/vboxvideo_drv_71.so.Z
/opt/VirtualBoxAdditions/solaris_xorg.conf
/opt/VirtualBoxAdditions/solaris_xorg_modeless.conf
/opt/VirtualBoxAdditions/vboxclient.desktop
/opt/VirtualBoxAdditions/vboxguest.sh
/opt/VirtualBoxAdditions/vboxmslnk
/opt/VirtualBoxAdditions/x11config15sol.pl
/opt/VirtualBoxAdditions/x11restore.pl
/usr/bin/VBoxClient <symbolic link>
/usr/bin/VBoxClient-all <symbolic link>
/usr/bin/VBoxControl <symbolic link>
/usr/bin/VBoxService <symbolic link>
/usr/kernel/drv/amd64/vboxguest
/usr/kernel/drv/amd64/vboxms
/usr/kernel/drv/vboxguest
/usr/kernel/drv/vboxguest.conf
/usr/kernel/drv/vboxms
/usr/kernel/drv/vboxms.conf
/usr/lib/VBoxOGL.so
/usr/lib/VBoxOGLarrayspu.so
/usr/lib/VBoxOGLcrutil.so
/usr/lib/VBoxOGLerrorspu.so
/usr/lib/VBoxOGLfeedbackspu.so
/usr/lib/VBoxOGLpackspu.so
/usr/lib/VBoxOGLpassthroughspu.so
/usr/lib/amd64/VBoxOGL.so
/usr/lib/amd64/VBoxOGLarrayspu.so
/usr/lib/amd64/VBoxOGLcrutil.so
/usr/lib/amd64/VBoxOGLerrorspu.so
/usr/lib/amd64/VBoxOGLfeedbackspu.so
/usr/lib/amd64/VBoxOGLpackspu.so
/usr/lib/amd64/VBoxOGLpassthroughspu.so
/usr/sbin/vboxmslnk <symbolic link>
[ verifying class <none> ]
/opt/VirtualBoxAdditions/VBoxClient <linked pathname>
/opt/VirtualBoxAdditions/VBoxControl <linked pathname>
/opt/VirtualBoxAdditions/VBoxISAExec <linked pathname>
/opt/VirtualBoxAdditions/VBoxService <linked pathname>
[ verifying class <manifest> ]
## Executing postinstall script.
Uncompressing files...
Configuring VirtualBox guest kernel module...
VirtualBox guest kernel module loaded.
VirtualBox pointer integration module loaded.
Creating links...
(*) X.Org not found, skipped configuring X.Org guest additions.
Installing 64-bit shared folders module...
Installing 32-bit shared folders module...
Configuring services (this might take a while)...
Enabling services...
Updating boot archive...
Done.
If you have just un-installed the previous guest additions a REBOOT is required.

Installation of <SUNWvboxguest> was successful.
```

Installing VirtualBox Guest Additions on Deployment Server VM (Linux)
---------------------------------------------------------------------

Attach Guest Additions ISO to VirtualBox VM and run the following commands:

```
mkdir /cdrom
mount /dev/cdrom /cdrom
cd /cdrom
./VBoxLinuxAdditions.run 
Verifying archive integrity... All good.
Uncompressing VirtualBox 5.0.0 Guest Additions for Linux............
VirtualBox Guest Additions installer
Removing installed version 5.0.0 of VirtualBox Guest Additions...
Stopping VirtualBox Additions                              [FAILED]
(Cannot unload module vboxguest)
Removing existing VirtualBox non-DKMS kernel modules       [  OK  ]
Stopping VirtualBox Guest Addition service                 [  OK  ]
Copying additional installer modules ...
Installing additional modules ...
Removing existing VirtualBox non-DKMS kernel modules       [  OK  ]
Building the VirtualBox Guest Additions kernel modules
Building the main Guest Additions module                   [  OK  ]
Building the shared folder support module                  [  OK  ]
Building the OpenGL support module                         [  OK  ]
Doing non-kernel setup of the Guest Additions              [  OK  ]
You should restart your guest to make sure the new modules are actually used

Installing the Window System drivers
Could not find the X.Org or XFree86 Window System, skipping.
```

On RedHat 7 you may need to force load the vboxsf module in order to mount filesystems:

```
modprobe -a vboxsf
```

Install VMware Tools on Deployment Server VM (Solaris)
------------------------------------------------------

Chose Install VMware Tools form the VMware Fusion Menu.

If the VMware Tools installation ISO automatically mounts under "/media/VMware Tools",
then copy the install package to /tmp:

```
cp /media/VMware\ Tools/vmware-solaris-tools.tar.gz /tmp
```

Else, mount the ISO and copy to /tmp:

```
mount -F hsfs /dev/dsk/c1t0d0s2 /mnt
cp /mnt/vmware-solaris-tools.tar.gz /tmp
```

Then install the VMware Tools:

```
cd /tmp
gzip -d vmware-solaris-tools.tar.gz
tar -xpf vmware-solaris-tools.tar
cd vmware-tools-distrib
./vmware-install.pl
```

Configure Deployment Server VM (Solaris)
----------------------------------------

When chosing a Solaris 11 install type, choose large so that ruby gets installed
and you can use the script to skip some of the manual parts.

Once the OS has been installed, all that needs to be done is configure the
network of the VM so that you can log into the VM and run the script. As part
of configuring the OS deployment repositories the host is also configured.

Some additional packages are required, so if you don't have a local or remote
package repository set one up. The easiest way to do this is set up a Solaris
install service for the same version of Solaris the host is running.

Before we get started installing the required packages, we need a local package
repository set up to install packages from. This repository will double as an
AI install repository for Solaris 11.

The script will attempt to do this for you by finding the repository ISO that
is the same version as the OS in /export/isos, mounting it, copying the contents
to /export/repo and enabling the package repository.

Using the script:

```
./utils/setup_pkg_repo.sh /export/isos/sol-11_1-repo-full.iso
```

An example of manually doing this:

```
zfs create rpool/export/repo
zfs create rpool/export/repo/sol_11_1
mount -F hsfs /export/isos/sol-11_1-repo-full.iso /cdrom
rsync -a /cdrom/repo/* /export/repo/sol_11_1
pkgrepo -s /export/repo/sol_11_1 refresh
pkg set-publisher -G '*' -g /export/repo/sol_11_1 solaris
```

Install Ruby and Install services using the scripts:

```
./utils/sunos/setup_pkgs.sh
./utils/sunos/setup_req_gems.sh
```

Installing packages manually:

```
pkg install installadm
```

An example of configuring the network on Solaris 11:

```
ipadm delete-ip net0
ipadm create-ip net0
ipadm create-addr -T static -a local=192.168.2.1/24 net0/addr
```

You'll also want to turn off any services you are not using, like sendmail

```
svcadm disable sendmail-client
svcadm disable sendmail
```

The script will try to add a default route if there isn't one as the ISC DHCP
daemon seems to fail without one on Solaris. You can add one manually:

```
route -p add default 192.168.2.254
```

You will need to configure DNS in order to install the required ruby gems:

```
svccfg -s network/dns/client setprop config/nameserver = net_address: "8.8.8.8"
svccfg -s name-service/switch setprop config/host = astring: '("files dns")'
svcadm enable dns/client
svcadm refresh name-service/switch
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```

Install Ruby on Solaris 11, or 11.1:

```
pkg install ruby-18
```

Install Ruby on Solaris 11.2 or greater:

```
pkg install ruby
```

Install GCC, and required ruby gems:

```
pkg install gcc
pkg install lftp
pkg install imagemagick
pkg install pkg-config
pkg install git
gem install getopt
gem install builder
gem install parseconfig
gem install unix-crypt
gem install netaddr
gem install json
gem install rmagick
gem install fileutils
```

Optional gems:

```
gem install nokogiri -- --use-system-libraries
gem install mechanize
gem install net-ssh
gem install net-scp
```

Check server configuration:

```
./modest.rb --action check --mode server
```

If you have ISOs shared to the VirtualBox host, and its not mounted under /mnt, mount them, eg:

```
mkdir /export/isos
mount -F vboxfs ISOs /export/isos
```

If it is present under /mnt, symlink it:

```
ln -s /mnt/sf_ISOs /export/isos
```

In the case of VMware Fusion, if you share a folder to the VM, it will appear under /hgfs,
and will need to be symlinked, eg:

```
ln -s /hgfs/ISOs /export/isos
```

You should now be able to start adding client OS install services

Configure Deployment Server VM (Linux)
----------------------------------------

If git isn't installed, install it. Also install any other packages required.
RedHat doesn't have ruby-devel on the install media, so you'll need to get it
from elsewhere.

On RedHat, SL or CentOS:

```
yum install git
yum install gcc
yum install ruby-devel
yum install xz-devel
yum install zlib-devel
yum install libxml2-devel
yum install libgpg-error-devel
yum install libgcrypt-devel
yum install libxslt-devel
yum install libstdc++-devel
yum install gcc-c++
yum install libgnome-keyring
yum install perl-Error
yum install perl-TermReadKey
yum install Perl-git
yum install libapr
yum install libapr-util
yum install mail-cap
yum install httpd-tools
yum install httpd
yum install xinetd
yum install tftp-server
yum install dhcp
```

Or, on Ubuntu:

```
apt-get install git
apt-get install gcc
apt-get install ruby-devel
apt-get install xz-devel
apt-get install zlib-devel
apt-get install libxml2-devel
apt-get install libgpg-error-devel
apt-get install libgcrypt-devel
apt-get install libxslt-devel
apt-get install libstdc++-devel
apt-get install gcc-c++
apt-get install libgnome-keyring
apt-get install perl-Error
apt-get install perl-TermReadKey
apt-get install Perl-git
apt-get install libapr
apt-get install libapr-util
apt-get install mail-cap
apt-get install httpd-tools
apt-get install httpd
apt-get install xinetd
apt-get install tftp-server
apt-get install dhcp
```

Grab a copy of the code from git:

```
mkdir /export/code
cd /export/code
git clone https://github.com/lateralblast/mode.git
```

Install required ruby gems:

```
gem install getopt
gem install builder
gem install parseconfig
gem install unix-crypt
gem install netaddr
gem install json
```

Optional gems:

```
gem install nokogiri -- --use-system-libraries
gem install mechanize
gem install net-ssh
gem install net-scp
```


Example Client OS Install Service
---------------------------------

Each of the Server examples includes examples of creating an install service.

- [AI](AI-Server)
- [Jumpstart](Jumpstart-Server)
- [Kickstart](Kickstart-Server)
- [LDom](LDom-Server)
- [LXC](Linux-Container-Server)
- [Preseed](Preseed-Server)
- [vSphere](Sphere-Server)
- [Zones](Zone-Server)
- [AutoYast](AutoYast-Server)

Below is an example of adding a CentOS 7.0 Install service.

If you are not sure which ISO you should be using, check:

```
./modest.rb --action list --method kickstart --type iso
ISO file:       /export/isos/CentOS-7.0-1406-x86_64-DVD.iso
Distribution:   centos
Version:        7.0
Architecture:   x86_64
Service Name:   centos_7_0_x86_64
```

Install (kickstart) service from ISO:

```
./modest.rb --action add --file /export/isos/CentOS-7.0-1406-x86_64-DVD.iso
```

List (kickstart) services:

```
./modest.rb --action list --method kickstart --mode server

Kickstart services:

centos_7_0_x86_64
```

Refer to the [Client](5.-Client) for examples of adding clients to this install
service.

Verbose Examples
----------------

Creating Solaris 11 Deployment server with Packer:

```
./modest.rb --action create --vm fusion --os-type solaris --release 11 --name sol11u03vm01 --mac 00:50:56:38:1E:6B --size 50G --file /Volumes/8TB/Data/ISOs/Solaris/Solaris_11/U3/sol-11_3-text-x86.iso --ip 192.168.2.99 --type packer --defaults --verbose
Information:  Setting service name to sol_11_3_x86_64
Information:  Setting OS name to sol
Information:  Runing in verbose mode
Information:  Answering yes to all questions (accepting defaults)
Setting:  Client name to sol11u03vm01
Information:  Setting client IP address is 192.168.2.99
Information:  Setting Operating System version to 11
Information:  Setting client MAC address to 00:50:56:38:1E:6B
Information:  Setting disk size to 50G
Information:  Home directory /Users/spindler
Information:  Setting work directory to /Users/spindler/.mode
Information:  Setting temporary directory to /Users/spindler/.mode
Determining:  Default host IP
Executing:  sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Output:     inet 192.168.1.21 netmask 0xffffff00 broadcast 192.168.1.255
Information:  Setting VM network to hostonly
Information:  Home directory /Users/spindler
Information:  Setting work directory to /Users/spindler/.mode
Information:  Setting temporary directory to /Users/spindler/.mode
Information:  Setting VM type to fusion
Information:  Setting console mode to text
Information:  Setting model to 
Information:  Setting service name to sol_11_3_x86_64
Information:  Setting OS name to sol
Information:  Setting install mode to client
Information:  Home directory /Users/spindler
Information:  Setting work directory to /Users/spindler/.mode
Information:  Setting temporary directory to /Users/spindler/.mode
Information:  Getting interface name of default router
Executing:  sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:   en0
Information:  Getting interface name of default router
Executing:  sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:   en0
Information:  Checking vmnet interfaces are plumbed
Executing:  ifconfig -a |grep vmnet
Output:   vmnet1: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Output:   vmnet8: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Information:  Checking vmnet interface address
Executing:  ifconfig vmnet1 |grep inet
Output:     inet 192.168.2.1 netmask 0xffffff00 broadcast 192.168.2.255
Information:  Setting vmnet1 address to 192.168.2.254
Executing:  sudo sh -c "ifconfig vmnet1 inet 192.168.2.254"
Information:  Checking IP forwarding is enabled
Executing:  sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:   0
Information:  Enabling IP forwarding
Executing:  sudo sh -c "sysctl net.inet.ip.forwarding=1"
Output:   net.inet.ip.forwarding: 0 -> 1
Information:  Checking rule for IP forwarding has been created
Executing:  sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en0'"
Information:  Enabling forwarding between en0 and vmnet1
Enabling: Packet filtering
Executing:  sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pf enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:  sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
pfctl: Use of -f option, could result in flushing of rules
present in the main ruleset added by the system at startup.
See /etc/pf.conf for further details.

No ALTQ support in kernel
ALTQ related functions disabled
rules cleared
nat cleared
dummynet cleared
0 tables deleted.
0 states cleared
source tracking entries cleared
pf: statistics cleared
pf: interface flags reset
Information:  Checking vmnet1 is configured
Executing:  ifconfig vmnet1 |grep inet
Output:     inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Information:  VMware Fusion VM sol11u03vm01 does not exist
Warning:  VMware Fusion VM sol11u03vm01 does not exist
Information:  Deleting Packer Image for sol11u03vm01
Information:  VMware Fusion VM sol11u03vm01 does not exist
Information:  Setting service name to sol_11_3_x86_64
Information:  Setting OS name to sol
Information:  Creating: /export/clients/packer/fusion/sol11u03vm01
Executing:  mkdir -p '/export/clients/packer/fusion/sol11u03vm01'
Information:  Processing value for root_password
Information:  Setting parameter root_password to P455w0rd
Information:  Processing value for root_crypt
Information:  Setting parameter root_crypt to $1$AHQzHqY5$SetKE2GFGtKxm.Q5BQZvq0
Information:  Processing value for root_type
Information:  Setting parameter root_type to role
Information:  Processing value for root_expire
Information:  Setting parameter root_expire to 0
Information:  Processing value for admin_username
Information:  Setting parameter admin_username to administrator
Information:  Processing value for admin_password
Information:  Setting parameter admin_password to P455w0rd
Information:  Processing value for admin_crypt
Information:  Setting parameter admin_crypt to $1$t0wRN0sM$wOmlOQLJ77O4E6qUQMBSs/
Information:  Processing value for admin_description
Information:  Setting parameter admin_description to System Administrator
Information:  Processing value for admin_home
Information:  Setting parameter admin_home to /export/home/administrator
Information:  Processing value for admin_shell
Information:  Setting parameter admin_shell to /usr/bin/bash
Information:  Processing value for admin_uid
Information:  Setting parameter admin_uid to 101
Information:  Processing value for admin_gid
Information:  Setting parameter admin_gid to 10
Information:  Processing value for admin_type
Information:  Setting parameter admin_type to normal
Information:  Processing value for admin_roles
Information:  Setting parameter admin_roles to root
Information:  Processing value for admin_profiles
Information:  Setting parameter admin_profiles to System Administrator
Information:  Processing value for admin_sudoers
Information:  Setting parameter admin_sudoers to ALL=(ALL) ALL
Information:  Processing value for admin_expire
Information:  Setting parameter admin_expire to 0
Information:  Processing value for system_identity
Information:  Setting parameter system_identity to 
Information:  Setting parameter system_identity to 
Information:  Processing value for system_console
Information:  Setting parameter system_console to sun
Information:  Processing value for system_keymap
Information:  Setting parameter system_keymap to US-English
Information:  Processing value for system_timezone
Information:  Setting parameter system_timezone to Australia/Victoria
Information:  Processing value for system_environment
Information:  Setting parameter system_environment to en_US.UTF-8
Information:  Processing value for ipv4_interface_name
Information:  Setting parameter ipv4_interface_name to en0/v4
Information:  Processing value for ipv4_static_address
Information:  Setting parameter ipv4_static_address to /24
Information:  Processing value for ipv4_default_route
Information:  Setting parameter ipv4_default_route to ...254
Information:  Processing value for ipv6_interface_name
Information:  Setting parameter ipv6_interface_name to en0/v6
Information:  Processing value for dns_nameserver
Information:  Setting parameter dns_nameserver to 8.8.8.8
Information:  Processing value for dns_search
Information:  Setting parameter dns_search to local
Information:  Processing value for dns_files
Information:  Setting parameter dns_files to files
Information:  Processing value for dns_hosts
Information:  Setting parameter dns_hosts to files dns
Determining:  VMware Version
Executing:  defaults read "/Applications/VMware Fusion.app/Contents/Info.plist" CFBundleShortVersionString
Output:   8.1.1
Information:  Setting service name to sol_11_3_x86_64
Information:  Setting OS name to sol

{
  "variables": {
    "hostname": "sol11u03vm01"
  },
  "builders": [
    {
      "name": "sol11u03vm01",
      "vm_name": "sol11u03vm01",
      "type": "vmware-iso",
      "guest_os_type": "solaris10-64",
      "output_directory": "/export/clients/packer/fusion/sol11u03vm01/images",
      "disk_size": "50000",
      "iso_url": "file:///Volumes/8TB/Data/ISOs/Solaris/Solaris_11/U3/sol-11_3-text-x86.iso",
      "ssh_host": "192.168.2.99",
      "ssh_port": "22",
      "ssh_username": "administrator",
      "ssh_password": "P455w0rd",
      "ssh_wait_timeout": "20m",
      "shutdown_timeout": "1h",
      "shutdown_command": "",
      "ssh_pty": "true",
      "iso_checksum": "",
      "iso_checksum_type": "none",
      "http_directory": "/export/clients/packer",
      "http_port_min": "8888",
      "http_port_max": "8888",
      "boot_command": "<wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10>27<enter><wait>3<enter><wait><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10>1<enter><wait10><wait10><f2><wait10><f2><wait10><f2><wait10><f2><wait10><bs><bs><bs><bs><bs><bs><bs>sol11u03vm01<wait><f2><wait10><tab><f2><wait>192.168.2.99<wait><tab><wait><tab>192.168.2.254<wait><f2><wait><f2><wait>8.8.8.8<wait><f2><wait><f2><wait10><f2><wait10><f2><wait10><f2><wait10><f2><wait10><f2><wait10><f2><wait10>P455w0rd<wait><tab><wait>P455w0rd<wait><tab><wait>administrator<wait><tab><wait>administrator<wait><tab><wait>P455w0rd<wait><tab><wait>P455w0rd<wait><f2><wait><f2><wait10><f2><wait10><f2><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><f8><wait10><wait10><enter><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10><wait10>administrator<enter><wait>P455w0rd<enter><wait>echo 'P455w0rd' |sudo -Sv<enter><wait>sudo sh -c \"echo 'administrator ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers\"<enter><wait>sudo sh -c \"/usr/gnu/bin/sed -i 's/^.*requiretty/#Defaults requiretty/' /etc/sudoers\"<enter><wait>sudo sh -c \"/usr/sbin/svcadm disable sendmail\"<enter><wait>sudo sh -c \"/usr/sbin/svcadm disable asr-notify\"<enter><wait>exit<enter><wait>",
      "tools_upload_flavor": "solaris",
      "tools_upload_path": "/export/home/administrator",
      "vmx_data": {
        "virtualHW.version": "12",
        "RemoteDisplay.vnc.enabled": "true",
        "memsize": "2048",
        "numvcpus": "1",
        "vhv.enable": "TRUE",
        "ethernet0.present": "TRUE",
        "ethernet0.connectionType": "hostonly",
        "ethernet0.virtualDev": "e1000",
        "ethernet0.addressType": "static",
        "ethernet0.address": "00:50:56:38:1E:6B",
        "scsi0.virtualDev": "lsisas1068"
      }
    }
  ]
}
```

Building created Packer config:

```
./modest.rb --action build --vm fusion --name sol11u03vm01 
```

