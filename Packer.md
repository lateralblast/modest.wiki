Packer AWS Examples
-------------------

If want to create AWS AMIs with the Packer client, refer to the [AWS](AWS) documentation.

Packer Creation Examples
------------------------

Currently Packer only works with VirtualBox in NAT'd network mode for Windows. VMware Fusion works in both NAT and Host-only/Bridged mode.

Create a KVM Packer Ubuntu 20.04 client:

```
./modest.rb --action create --name ubuntu2004vm02 --ip 192.168.122.102 --type packer --file /mnt/isos/Linux/Ubuntu/20.04/ubuntu-20.04-legacy-server-amd64.iso --verbose --vm kvm --defaults
```

Create a Packer RHEL 7 Kickstart VirtualBox NAT client:

```
./modest.rb --action create --name rhel71vb02 --type packer --os-type rhel --vm vbox --file /export/isos/rhel-server-7.1-x86_64-dvd.iso --vmnetwork nat
```

Create a Packer Windows 2012 R2 VMware Fusion NAT client:

```
./modest.rb --action create --name win2k12r2vm01 --type packer --os-type win --vm fusion --file /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso --verbose --defaults --vmnetwork nat
```

Create a Packer RHEL 7.2 Kickstart VMware Fusion NAT client:

```
./modest.rb --action create --name rhel72vm01 --type packer --os-type rhel --vm fusion --file /export/isos/rhel-server-7.2-x86_64-dvd.iso --vmnetwork nat
```

Create a Packer RHEL 7.1 Kickstart VMware Fusion hostonly network client:

```
./modest.rb --action create --name rhel71vm02 --mac 00:50:56:34:4E:7A --ip 192.168.52.194 --type packer --os-type rhel --vm fusion --file /export/isos/rhel-server-7.1-x86_64-dvd.iso
```

Create a Packer Windows 2008 R2 hostonly network client:

```
./modest.rb --action create --name win2k8r2vm01 --mac 00:50:56:34:4E:7B --ip 192.168.52.102 --type packer --os-type win --vm fusion --file /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso
```

Create a Packer Windows 2012 R2 hostonly network client:

```
./modest.rb --action create --name win2k12r2vm01 --mac 00:50:56:34:4E:7C --ip 192.168.52.103 --type packer --os-type win --vm fusion --file /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
```

Create a Packer Windows 2016 PR5 hostonly network client:

```
./modest.rb --action create --name win2k16vm01 --mac 00:50:56:34:4E:7D --ip 192.168.52.104 --type packer --os-type win --vm fusion --file /export/isos/14393.0.160715-1616.RS1_RELEASE_SERVER_EVAL_X64FRE_EN-US.ISO
```

Create a Packer VMware Fusion vVsphere 6.0 hostonly network client:

```
./modest.rb --action create --name esx602vm01 --type packer --os-type vmware --vm fusion --file /export/isos/VMware-VMvisor-Installer-6.0.0.update02-3620759.x86_64.iso --ip 192.168.52.101
```

Create a Packer VMware Fusion vVsphere 6.5 hostonly network client:

```
./modest.rb --action create --name esx650vm01 --type packer --os-type vmware --vm fusion --file /export/isos/VMware-VMvisor-Installer-6.5.0-4564106.x86_64.iso --ip 192.168.52.102
```

Packer Build Examples
---------------------

Build a KVM Packer Ubuntu 20.04 client:

```
./modest.rb --action build --name ubuntu2004vm02 --vm kvm
```

Build the Packer RHEL 7 Kickstart VirtualBox client created in previous examples:

```
./modest.rb --action build --name rhel71vb02 --vm vbox
```

Build the Packer RHEL 7 Kickstart VMware Fusion client created in previous examples:

```
./modest.rb --action build --name rhel71vm02 --vm fusion
```

Build the Packer Windows 2008 R2 VMware Fusion client created in previous examples:

```
./modest.rb --action build --name win2k8r2vm01 --vm fusion
```

Build the Packer Windows 2012 R2 VMware Fusion client created in previous examples:

```
./modest.rb --action build --name win2k12r2vm01 --vm fusion
```

Build the Packer Windows 2016 PR5 VMware Fusion client created in previous examples:

```
./modest.rb --action build --name win2k16vm01 --vm fusion
```

Create a Packer VMware Fusion vVsphere 6.5 hostonly network client:

```
./modest.rb --action build --name esx650vm01 --vm fusion
```

Packer Import Examples
----------------------

Build a KVM Packer Ubuntu 20.04 client:

```
./modest.rb --action import --name ubuntu2004vm02 --vm kvm
```

Import VirtualBox Packer VM image:

```
./modest.rb --action import --vm vbox --name rhel71vb02 --type packer
```

Import VMware Fusion VM image:

```
./modest.rb --action import --vm fusion --name rhel71vm02 --type packer
```


General Packer examples
-----------------------

Delete a Packer image:

```
./modest.rb --action delete --name rhel71vb02 --type packer
```

Detailed Packer Examples
------------------------

Create an Ubuntu 20.04 VM:

```
./modest.rb --action create --name ubuntu2004vm02 --ip 192.168.122.102 --type packer --file /mnt/isos/Linux/Ubuntu/20.04/ubuntu-20.04-legacy-server-amd64.iso --verbose --vm kvm --defaults
Information:	Setting service name to ubuntu_20_04_x86_64
Information:	Setting OS name to ubuntu
Information:	Setting option access to none
Information:	Setting option acl to private
Information:	Setting option action to create
Information:	Setting option admingid to 1000
Information:	Setting option admingroup to wheel
Information:	Setting option adminhome to /home/administrator
Information:	Setting option adminshell to /bin/bash
Information:	Setting option adminuid to 1000
Information:	Setting option adminuser to administrator
Information:	Setting option adminpassword to XXXXXXXX
Information:	Setting option auditsize to 8192
Information:	Setting option auditfs to ext4
Information:	Setting option aidir to /var/lib/libvirt/images/export/auto_install
Information:	Setting option aiport to 10081
Information:	Setting option ami to none
Information:	Setting option arch to x86_64
Information:	Setting option autostart to none
Information:	Setting option awsuser to none
Information:	Setting option bename to solaris
Information:	Setting option baserepodir to /var/lib/libvirt/images/export/repo
Information:	Setting option blkiotune to none
Information:	Setting option boot to disk
Information:	Setting option bootproto to none
Information:	Setting option bootfs to ext4
Information:	Setting option bootsize to 512
Information:	Setting option bridge to virbr0
Information:	Setting option bucket to modest.bucket
Information:	Setting option changelog to none
Information:	Setting option channel to none
Information:	Setting option check to false
Information:	Setting option checksum to false
Information:	Setting option cidr to 24
Information:	Setting option client to none
Information:	Setting option clientdir to /var/lib/libvirt/images/export/clients
Information:	Setting option clientnic to none
Information:	Setting option clock to none
Information:	Setting option clone to none
Information:	Setting option cloudfile to none
Information:	Setting option command to none
Information:	Setting option comment to none
Information:	Setting option configfile to none
Information:	Setting option connect to none
Information:	Setting option console to none
Information:	Setting option container to false
Information:	Setting option containertype to ova
Information:	Setting option controller to none
Information:	Setting option copykeys to true
Information:	Setting option country to AU
Information:	Setting option cpu to none
Information:	Setting option cputune to none
Information:	Setting option creds to /home/spindler/.aws/credentials
Information:	Setting option crypt to none
Information:	Setting option datastore to datastore1
Information:	Setting option desc to none
Information:	Setting option dhcp to false
Information:	Setting option dhcpdfile to none
Information:	Setting option dhcpdrange to 192.168.122.200 192.168.122.250
Information:	Setting option defaults to true
Information:	Setting option destory-on-exit to none
Information:	Setting option dir to none
Information:	Setting option disk to none
Information:	Setting option disk1 to none
Information:	Setting option disk2 to none
Information:	Setting option diskmode to thin
Information:	Setting option domainname to lab.net
Information:	Setting option dry-run to none
Information:	Setting option email to none
Information:	Setting option epel to none
Information:	Setting option empty to none
Information:	Setting option enable to none
Information:	Setting option environment to en_US.UTF-8
Information:	Setting option events to none
Information:	Setting option exportdir to /var/lib/libvirt/images/export/modest
Information:	Setting option extra-args to none
Information:	Setting option features to none
Information:	Setting option file to /mnt/isos/Linux/Ubuntu/20.04/ubuntu-20.04-legacy-server-amd64.iso
Information:	Setting option filedir to none
Information:	Setting option files to files
Information:	Setting option filesystem to none
Information:	Setting option finish to none
Information:	Setting option force to false
Information:	Setting option format to VMDK
Information:	Setting option from to none
Information:	Setting option fusiondir to /home/spindler/Virtual Machines
Information:	Setting option gateway to none
Information:	Setting option gatewaynode to 1
Information:	Setting option graphics to none
Information:	Setting option grant to CanonicalUser
Information:	Setting option group to none
Information:	Setting option guest to none
Information:	Setting option headless to false
Information:	Setting option help to none
Information:	Setting option home to /home/spindler
Information:	Setting option homefs to ext4
Information:	Setting option homesize to 8192
Information:	Setting option host to none
Information:	Setting option hostnet to 192.168.1.0
Information:	Setting option host-device to none
Information:	Setting option hostdev to none
Information:	Setting option hostonlyip to 192.168.122.1
Information:	Setting option hosts to files dns
Information:	Setting option hvm to none
Information:	Setting option imagedir to /var/lib/libvirt/images/export/images
Information:	Setting option id to none
Information:	Setting option idmap to none
Information:	Setting option import to none
Information:	Setting option info to none
Information:	Setting option initrd-inject to none
Information:	Setting option inputfile to none
Information:	Setting option install to none
Information:	Setting option interface to none
Information:	Setting option iothreads to none
Information:	Setting option ip to 192.168.122.102
Information:	Setting option ipfamily to ipv4
Information:	Setting option ips to none
Information:	Setting option isodir to /var/lib/libvirt/images/export/isos
Information:	Setting option ldomdir to /ldoms
Information:	Setting option jsonfile to none
Information:	Setting option karch to none
Information:	Setting option key to none
Information:	Setting option keydir to /home/spindler/.ssh
Information:	Setting option keyfile to none
Information:	Setting option keymap to US-English
Information:	Setting option launchSecurity to none
Information:	Setting option license to none
Information:	Setting option locale to en_US
Information:	Setting option localfs to ext4
Information:	Setting option localsize to 8192
Information:	Setting option logfs to ext4
Information:	Setting option logsize to 8192
Information:	Setting option lxcdir to /lxc
Information:	Setting option mac to none
Information:	Setting option machine to none
Information:	Setting option masked to false
Information:	Setting option memballoon to none
Information:	Setting option memdev to none
Information:	Setting option memory to 2048
Information:	Setting option memorybacking to none
Information:	Setting option memtune to none
Information:	Setting option metadata to none
Information:	Setting option method to ps
Information:	Setting option mirror to au.archive.ubuntu.com
Information:	Setting option mirrordisk to false
Information:	Setting option mode to client
Information:	Setting option model to none
Information:	Setting option mountdir to /cdrom
Information:	Setting option name to ubuntu2004vm02
Information:	Setting option nameserver to 8.8.8.8
Information:	Setting option net to net0
Information:	Setting option netbootdir to none
Information:	Setting option netmask to 255.255.255.0
Information:	Setting option network to none
Information:	Setting option networkfile to none
Information:	Setting option nic to eno2
Information:	Setting option noautoconsole to none
Information:	Setting option nokeys to false
Information:	Setting option nosudo to none
Information:	Setting option noreboot to false
Information:	Setting option reboot to true
Information:	Setting option nosuffix to false
Information:	Setting option novncdir to /usr/local/novnc
Information:	Setting option number to 1,1
Information:	Setting option object to uploads
Information:	Setting option opencsw to http://mirror.opencsw.org/opencsw/
Information:	Setting option os-type to ubuntu
Information:	Setting option os-variant to none
Information:	Setting option output to text
Information:	Setting option outputfile to none
Information:	Setting option packages to none
Information:	Setting option packer to none
Information:	Setting option packerversion to 1.6.2
Information:	Setting option panic to none
Information:	Setting option parallel to none
Information:	Setting option param to none
Information:	Setting option paravirt to none
Information:	Setting option perms to none
Information:	Setting option pkgdir to /var/lib/libvirt/images/export/pkgs
Information:	Setting option pm to none
Information:	Setting option ports to none
Information:	Setting option post to none
Information:	Setting option prefix to none
Information:	Setting option print-xml to none
Information:	Setting option proto to tcp
Information:	Setting option publisher to none
Information:	Setting option publisherhost to 192.168.11.23
Information:	Setting option publisherport to 10081
Information:	Setting option publisherurl to none
Information:	Setting option pxebootdir to none
Information:	Setting option pxe to none
Information:	Setting option pxetype to bios
Information:	Setting option qemu-commandline to none
Information:	Setting option redirdev to none
Information:	Setting option release to 20.04
Information:	Setting option region to ap-southeast-2
Information:	Setting option repo to none
Information:	Setting option repodir to /var/lib/libvirt/images/export/repo
Information:	Setting option resource to none
Information:	Setting option rng to none
Information:	Setting option rootdisk to /dev/vda
Information:	Setting option rootfs to ext4
Information:	Setting option rootsize to 8192
Information:	Setting option rootuser to none
Information:	Setting option rootpassword to XXXXXXXX
Information:	Setting option rpoolname to rpool
Information:	Setting option rules to none
Information:	Setting option scratchfs to ext4
Information:	Setting option scratchsize to 8192
Information:	Setting option scriptname to modest
Information:	Setting option search to all
Information:	Setting option seclabel to none
Information:	Setting option secret to none
Information:	Setting option serial to false
Information:	Setting option sharedfolder to /home/spindler/Documents
Information:	Setting option shell to none
Information:	Setting option size to 100G
Information:	Setting option server to 192.168.11.23
Information:	Setting option serveradmin to none
Information:	Setting option servernetwork to vmnetwork1
Information:	Setting option servernetmask to none
Information:	Setting option serverpassword to XXXXXXXX
Information:	Setting option service to ubuntu_20_04_x86_64
Information:	Setting option setup to none
Information:	Setting option share to none
Information:	Setting option sitename to lab
Information:	Setting option smartcard to none
Information:	Setting option snapshot to none
Information:	Setting option socker to none
Information:	Setting option sound to none
Information:	Setting option splitvols to false
Information:	Setting option sshkeyfile to /home/spindler/.ssh/id_rsa.pub
Information:	Setting option sshport to 2222
Information:	Setting option ssopassword to none
Information:	Setting option stack to none
Information:	Setting option strict to none
Information:	Setting option sudo to true
Information:	Setting option suffix to modest
Information:	Setting option sysid to none
Information:	Setting option sysinfo to none
Information:	Setting option target to vmware
Information:	Setting option techpreview to false
Information:	Setting option terminal to sun
Information:	Setting option test to false
Information:	Setting option tftpdir to /etc/netboot
Information:	Setting option time to Eastern Standard Time
Information:	Setting option timeserver to 0.au.pool.ntp.org
Information:	Setting option timezone to Australia/Victoria
Information:	Setting option tmpfs to ext4
Information:	Setting option tmpsize to 8192
Information:	Setting option to to none
Information:	Setting option tpm to none
Information:	Setting option transient to none
Information:	Setting option trunk to stable
Information:	Setting option type to packer
Information:	Setting option uid to 1000
Information:	Setting option unattended to none
Information:	Setting option unmasked to false
Information:	Setting option usrfs to ext4
Information:	Setting option usrsize to 8192
Information:	Setting option utc to off
Information:	Setting option value to none
Information:	Setting option varfs to ext4
Information:	Setting option varsize to 8192
Information:	Setting option vcpus to 1
Information:	Setting option verbose to true
Information:	Setting option version to none
Information:	Setting option video to none
Information:	Setting option virt-type to none
Information:	Setting option vlanid to 0
Information:	Setting option vm to kvm
Information:	Setting option vmdir to none
Information:	Setting option vmdkfile to none
Information:	Setting option vmnet to vibr0
Information:	Setting option vmnetdhcp to false
Information:	Setting option vmnetwork to hostonly
Information:	Setting option vmnic to enp1s0
Information:	Setting option vmtools to disable
Information:	Setting option vmxfile to none
Information:	Setting option vnc to true
Information:	Setting option vncpassword to XXXXXXXX
Information:	Setting option vsock to none
Information:	Setting option vswitch to vSwitch0
Information:	Setting option wait to none
Information:	Setting option watchdog to none
Information:	Setting option workdir to /home/spindler/.mode
Information:	Setting option yes to false
Information:	Setting option zone to none
Information:	Setting option zonedir to /zones
Information:	Setting option zpool to none
Information:	Setting option osarch to x86_64
Information:	Setting option osmachine to x86_64
Information:	Setting option osuname to Ubuntu
Information:	Setting option osrelease to 20.04
Information:	Setting option ospackages to []
Information:	Setting option osmem to 62
Information:	Setting option oscpu to 16
Information:	Setting option oshost to Linux innsmouth 5.4.0-48-generic #52-Ubuntu SMP Thu Sep 10 10:58:49 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
Information:	Setting option osmajor to 5
Information:	Setting option osminor to 4
Information:	Setting option validacl to ["private", "public-read", "public-read-write", "authenticated-read"]
Information:	Setting option validaction to ["add", "boot", "build", "connect", "check", "clone", "create", "delete", "deploy", "download", "export", "get", "halt", "info", "import", "list", "migrate", "shutdown", "start", "stop", "upload", "usage"]
Information:	Setting option validarch to ["x86_64", "i386", "sparc"]
Information:	Setting option validconsole to ["text", "console", "x11", "headless", "pty", "vnc"]
Information:	Setting option validformat to ["VMDK", "RAW", "VHD"]
Information:	Setting option validmethod to ["ks", "xb", "vs", "ai", "js", "ps", "lxc", "ay", "image", "ldom", "cdom", "gdom"]
Information:	Setting option validmode to ["client", "server", "osx"]
Information:	Setting option validos to ["Solaris", "VMware-VMvisor", "CentOS", "OracleLinux", "SLES", "openSUSE", "NT", "Ubuntu", "Debian", "Fedora", "RHEL", "SL", "Purity", "Windows", "JeOS", "AMZNL"]
Information:	Setting option validoutput to ["text", "html"]
Information:	Setting option validtype to ["iso", "flar", "ova", "snapshot", "service", "boot", "cdrom", "net", "disk", "client", "dvd", "server", "ansible", "vcsa", "packer", "docker", "amazon-ebs", "image", "ami", "instance", "bucket", "acl", "snapshot", "key", "sg", "dhcp", "keypair", "ssh", "stack", "object", "cf", "cloudformation", "public", "private", "securitygroup", "iprule", "pxe", "nic", "network"]
Information:	Setting option validtarget to ["citrix", "vmware", "windows"]
Information:	Setting option validvm to ["vbox", "lxc", "docker", "aws", "qemu", "kvm", "xen", "fusion"]
Information:	Setting option dmidecode to /sbin/dmidecode
Information:	Setting option osplatform to model name	: Intel(R) Core(TM) i9-9900 CPU @ 3.10GHz
Information:	Setting option lsb to /bin/lsb_release
Information:	Setting option osversion to 20
Information:	Setting option vmgateway to 192.168.122.1
Information:	Setting option basedir to /var/lib/libvirt/images
Information:	Setting option swapfs to linux-swap
Information:	Setting option swapsize to 8192
Information:	Setting option aibasedir to /export/auto_install
Information:	Setting option apacheallow to 
Information:	Setting option autoreg to disable
Information:	Setting option script to ./modest.rb
Information:	Setting option scriptfile to /home/spindler/Code/modest/modest.rb
Information:	Setting option scriptdir to /home/spindler/Code/modest
Information:	Setting option adminname to Sys Admin
Information:	Setting option apachedir to /etc/apache2
Information:	Setting option backupsuffix to .pre-modest
Information:	Setting option check to false
Information:	Setting option checksum to false
Information:	Setting option clientrootdir to /var/lib/libvirt/images/export/clients
Information:	Setting option cluster to SUNWCprog
Information:	Setting option dhcp to false
Information:	Setting option disableautoconf to true
Information:	Setting option disabledhcp to true
Information:	Setting option download to true
Information:	Setting option dpool to dpool
Information:	Setting option dryrun to false
Information:	Setting option force to false
Information:	Setting option hardwareversion to 8
Information:	Setting option headless to false
Information:	Setting option hostname to innsmouth
Information:	Setting option hostip to 192.168.11.23
Information:	Setting option httpport to 8888
Information:	Setting option instances to 1,1
Information:	Setting option keyboard to US
Information:	Setting option language to en
Information:	Setting option local to local
Information:	Setting option maasadmin to root
Information:	Setting option maasemail to root@192.168.11.23
Information:	Setting option maaspassword to XXXXXXXX
Information:	Setting option manifest to modest
Information:	Setting option masked to false
Information:	Setting option mirrordisk to false
Information:	Setting option nameservice to none
Information:	Setting option nfs4domain to dynamic
Information:	Setting option nokeys to false
Information:	Setting option nomirror to true
Information:	Setting option nosuffix to false
Information:	Setting option noreboot to false
Information:	Setting option organisation to Multi OS Deployment Server
Information:	Setting option ovftarurl to https://github.com/richardatlateralblast/ottar/blob/master/vmware-ovftools.tar.gz?raw=true
Information:	Setting option ovfdmgurl to https://github.com/richardatlateralblast/ottar/blob/master/VMware-ovftool-4.1.0-2459827-mac.x64.dmg?raw=true
Information:	Setting option rpm2cpiobin to 
Information:	Setting option security to none
Information:	Setting option severadmin to root
Information:	Setting option serversize to small
Information:	Setting option serial to false
Information:	Setting option slice to 8192
Information:	Setting option sharedmount to /mnt
Information:	Setting option splitvols to false
Information:	Setting option sshconfig to /home/spindler/.ssh/config
Information:	Setting option sshenadble to true
Information:	Setting option sshkeydir to /home/spindler/.ssh
Information:	Setting option sshtimeout to 20m
Information:	Setting option systemlocale to C
Information:	Setting option techpreview to false
Information:	Setting option text to false
Information:	Setting option tmpdir to /tmp
Information:	Setting option thindiskmode to true
Information:	Setting option ubuntumirror to mirror.aarnet.edu.au
Information:	Setting option ubuntudir to /ubuntu
Information:	Setting option uuid to 
Information:	Setting option unmasked to false
Information:	Setting option usemirror to false
Information:	Setting option user to spindler
Information:	Setting option vboxadditions to /Applications/VirtualBox.app//Contents/MacOS/VBoxGuestAdditions.iso
Information:	Setting option vboxmanage to /usr/local/bin/VBoxManage
Information:	Setting option vcpu to 1
Information:	Setting option vgname to vg01
Information:	Setting option vmntools to false
Information:	Setting option vncport to 5900
Information:	Setting option vmnetdhcp to false
Information:	Setting option wikidir to /home/spindler/Code/modest/modest.wiki
Information:	Setting option wikiurl to https://github.com/lateralblast/mode.wiki.git
Information:	Setting option backupdir to /home/spindler/.mode/backup
Information:	Setting option bindir to /home/spindler/.mode/bin
Information:	Setting option rpmdir to /home/spindler/.mode/rpms
Information:	Setting option yes to false
Information:	Setting option zpoolname to rpool
Information:	Setting option cdrom to none
Information:	Setting option container to false
Information:	Setting option destroy-on-exit to false
Information:	Setting option software to openssh-server
Information:	Setting option mirrordir to /ubuntu
Information:	Setting option mirrorurl to au.archive.ubuntu.com/ubuntu
Information:	Setting option languge to en
Information:	Setting option test to false
Setting:	Client name to ubuntu2004vm02
Information:	Setting clone name to none
Information:	Setting install service to ubuntu_20_04_x86_64
Warning:	No MAC Address specified
Information:	Generating MAC Address
Information:	Setting Operating System version to 20.04
Information:	Home directory /home/spindler
Information:	Setting work directory to /home/spindler/.mode
Information:	Setting temporary directory to /home/spindler/.mode
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep UG |awk '{print \$8}'"
Output:		eno2
Information:	Checking KVM is installed
Executing:	sudo sh -c 'ifconfig -a |grep eno2'
Output:		eno2: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
Information:	Checking iptables firewall allows traffic to internal VM network vibr0
Executing:	sudo sh -c 'iptables --list |grep vibr0'
Information:	Setting iptables firewall to allow traffic to internal VM network vibr0
Executing:	sudo sh -c 'iptables --table nat --append POSTROUTING --out-interface eno2 -j MASQUERADE ; iptables --append FORWARD --in-interface vibr0 -j ACCEPT'
Information:	Checking ufw firewall is set to allow traffic to internal VM network vibr0
Executing:	sudo sh -c 'ufw status |grep out |grep 'vibr0''
Information:	Setting ufw firewall to allow traffic to internal VM network vibr0
Executing:	sudo sh -c 'ufw allow out on vibr0 ; ufw allow in on vibr0'
Output:		Skipping adding existing rule
Output:		Skipping adding existing rule (v6)
Output:		Skipping adding existing rule
Output:		Skipping adding existing rule (v6)
Information:	Restarting UFW
Executing:	sudo sh -c 'ufw disable ; echo y |ufw enable'
Output:		Firewall stopped and disabled on system startup
Output:		Firewall is active and enabled on system startup
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c 'sysctl net.ipv4.ip_forward'
Output:		net.ipv4.ip_forward = 1
Information:	Checking user is a member of the kvm group
Executing:	groups
Output:		spindler adm cdrom sudo dip plugdev kvm lxd lpadmin sambashare libvirt docker
Information:	Setting VM type to kvm
Information:	Setting model to vmware
Information:	Checking if internal network '192.168.122.0/24' is able to access ports on server
Executing:	sudo sh -c 'ufw status |grep '192.168.122.0/24''
Output:		Anywhere                   ALLOW       192.168.122.0/24          
Information:	Checking VM ubuntu2004vm02 exists
Executing:	sudo sh -c 'virsh list --all'
Output:		 Id   Name          State
Output:		------------------------------
Output:		 -    ubuntu20.04   shut off
Information:	KVM VM ubuntu2004vm02 does not exist
Removing:	File /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.cfg
Executing:	rm /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.cfg
Information:	Processing value for headless_mode
Information:	Setting parameter headless_mode to false
Information:	Processing value for language
Information:	Setting parameter language to en
Information:	Processing value for country
Information:	Setting parameter country to AU
Information:	Processing value for console
Information:	Processing value for layout
Information:	Processing value for disable_autoconfig
Information:	Setting parameter disable_autoconfig to true
Information:	Processing value for disable_dhcp
Information:	Setting parameter disable_dhcp to true
Information:	Processing value for admin_fullname
Information:	Setting parameter admin_fullname to Sys Admin
Information:	Processing value for admin_username
Information:	Setting parameter admin_username to administrator
Information:	Processing value for admin_password
Information:	Setting parameter admin_password to XXXXXXXX
Information:	Processing value for admin_crypt
Information:	Setting parameter admin_crypt to $1$oEYIrrAB$uwfiyKlKsQ1KveQeBDAzx.
Information:	Setting parameter admin_crypt to $1$MKqKkeMG$1.NecQLQqmNBt2L5WJGIB/
Information:	Processing value for admin_groups
Information:	Setting parameter admin_groups to wheel
Information:	Processing value for locale
Information:	Setting parameter locale to en_US
Information:	Processing value for interface
Information:	Setting parameter interface to enp1s0
Information:	Processing value for interface
Information:	Setting parameter interface to enp1s0
Information:	Processing value for nameserver
Information:	Setting parameter nameserver to 8.8.8.8
Information:	Processing value for ip
Information:	Setting parameter ip to 192.168.122.102
Information:	Processing value for netmask
Information:	Setting parameter netmask to 255.255.255.0
Information:	Processing value for gateway
Information:	Setting parameter gateway to 192.168.122.1
Information:	Processing value for broadcast
Information:	Setting parameter broadcast to 192.168.122.255
Information:	Processing value for network_address
Information:	Setting parameter network_address to 192.168.122.0
Information:	Processing value for static
Information:	Setting parameter static to true
Information:	Processing value for hostname
Information:	Setting parameter hostname to ubuntu2004vm02
Information:	Processing value for domain
Information:	Setting parameter domain to lab.net
Information:	Processing value for timezone
Information:	Setting parameter timezone to Australia/Victoria
Information:	Processing value for timeserver
Information:	Setting parameter timeserver to 0.au.pool.ntp.org
Information:	Processing value for firmware
Information:	Processing value for clock
Information:	Setting parameter clock to false
Information:	Processing value for mirror_country
Information:	Processing value for mirror_hostname
Information:	Processing value for mirror_directory
Information:	Processing value for mirror_proxy
Information:	Processing value for updates
Information:	Setting parameter updates to none
Information:	Processing value for software
Information:	Setting parameter software to openssh-server
Information:	Processing value for additional_packages
Information:	Setting parameter additional_packages to nfs-common openssh-server setserial net-tools ansible jq ipmitool screen ruby-build git cryptsetup
Information:	Processing value for exit
Information:	Setting parameter exit to false
Information:	Processing value for basicfilesystem_choose_label
Information:	Processing value for basicfilesystem_default_label
Information:	Processing value for partition_choose_label
Information:	Processing value for partition_default_label
Information:	Processing value for choose_label
Information:	Processing value for default_label
Information:	Processing value for partition_disk
Information:	Setting parameter partition_disk to /dev/vda
Information:	Processing value for partition_method
Information:	Setting parameter partition_method to lvm
Information:	Processing value for remove_existing_lvm
Information:	Setting parameter remove_existing_lvm to true
Information:	Processing value for remove_existing_md
Information:	Setting parameter remove_existing_md to true
Information:	Processing value for partition_write
Information:	Setting parameter partition_write to true
Information:	Processing value for partition_overwrite
Information:	Setting parameter partition_overwrite to true
Information:	Processing value for partition_size
Information:	Setting parameter partition_size to max
Information:	Processing value for filesystem_type
Information:	Setting parameter filesystem_type to ext4
Information:	Processing value for volume_name
Information:	Setting parameter volume_name to vg01
Information:	Processing value for filesystem_layout
Information:	Setting parameter filesystem_layout to atomic
Information:	Processing value for partition_label
Information:	Processing value for partition_finish
Information:	Processing value for partition_confirm
Information:	Processing value for partition_nooverwrite
Information:	Processing value for kernel_image
Information:	Setting parameter kernel_image to linux-generic
Information:	Processing value for additional_packages
Information:	Setting parameter additional_packages to nfs-common openssh-server setserial net-tools ansible jq ipmitool screen ruby-build git cryptsetup
Information:	Processing value for root_login
Information:	Setting parameter root_login to false
Information:	Processing value for make_user
Information:	Setting parameter make_user to true
Information:	Processing value for root_password
Information:	Setting parameter root_password to XXXXXXXX
Information:	Processing value for root_crypt
Information:	Setting parameter root_crypt to $1$0czCnFAi$DjJhKYuQz3KwXcCcmqexZ0
Information:	Setting parameter root_crypt to $1$j/AacNz4$.1FUK0/PyxbKoyfmYkJAQ.
Information:	Processing value for install_grub_mbr
Information:	Setting parameter install_grub_mbr to true
Information:	Processing value for install_grub_bootdev
Information:	Setting parameter install_grub_bootdev to /dev/vda
Information:	Processing value for reboot_note
Information:	Processing value for late_command
Information:	Setting parameter late_command to in-target wget -O /tmp/post_install.sh http://192.168.122.1:8888/kvm/ubuntu2004vm02/ubuntu2004vm02_post.sh ; in-target chmod 700 /tmp/post_install.sh ; in-target sh /tmp/post_install.sh
Creating:	Preseed file /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.cfg for ubuntu2004vm02
Executing:	cp /tmp/preseed_ubuntu2004vm02 /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.cfg ; rm /tmp/preseed_ubuntu2004vm02

Information:	Contents of file /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.cfg

d-i debian-installer/language string en
d-i debian-installer/country string AU
d-i console-setup/ask_detect boolean false
d-i keyboard-configuration/layoutcode string us
d-i netcfg/disable_autoconfig boolean true
d-i netcfg/disable_dhcp boolean true
d-i passwd/user-fullname string Sys Admin
d-i passwd/username string administrator
d-i passwd/user-password-crypted password $1$Fj9MejO5$TlAGkoyUZcc77Rg3tRG1T/
d-i passwd/user-default-groups string wheel
d-i debian-installer/locale string en_US
d-i netcfg/choose_interface select enp1s0
d-i netcfg/choose_interface select enp1s0
d-i netcfg/get_nameservers string 8.8.8.8
d-i netcfg/get_ipaddress string 192.168.122.102
d-i netcfg/get_netmask string 255.255.255.0
d-i netcfg/get_gateway string 192.168.122.1
d-i netcfg/confirm_static boolean true
d-i netcfg/get_hostname string ubuntu2004vm02
d-i netcfg/get_domain string lab.net
d-i time/zone string Australia/Victoria
d-i clock-setup/ntp-server string 0.au.pool.ntp.org
d-i hw-detect/load_firmware boolean false
d-i clock-setup/utc string false
d-i mirror/country string manual
d-i mirror/http/hostname string au.archive.ubuntu.com
d-i mirror/http/directory string /ubuntu
d-i mirror/http/proxy string 
d-i pkgsel/update-policy select none
d-i tasksel/first multiselect openssh-server
d-i pkgsel/include string nfs-common openssh-server setserial net-tools ansible jq ipmitool screen ruby-build git cryptsetup
d-i debian-installer/exit/halt boolean false
d-i partman-basicfilesystems/choose_label string gpt
d-i partman-basicfilesystems/default_label string gpt
d-i partman-partitioning/choose_label string gpt
d-i partman-partitioning/default_label string gpt
d-i partman/choose_label string gpt
d-i partman/default_label string gpt
d-i partman-auto/disk string /dev/vda
d-i partman-auto/method string lvm
d-i partman-lvm/device_remove_lvm boolean true
d-i partman-md/device_remove_md boolean true
d-i partman-lvm/confirm boolean true
d-i partman-lvm/confirm_nooverwrite boolean true
d-i partman-auto-lvm/guided_size string max
d-i partman/default_filesystem string ext4
d-i partman-auto-lvm/new_vg_name string vg01
d-i partman-auto/choose_recipe select atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true
d-i base-installer/kernel/image string linux-generic
d-i pkgsel/include string nfs-common openssh-server setserial net-tools ansible jq ipmitool screen ruby-build git cryptsetup
d-i passwd/root-login boolean false
d-i passwd/make-user boolean true
d-i passwd/root-password-crypted password $1$aK3kUwQu$wPrwia.y9ZqyHCxDoh5NY0
d-i grub-installer/only_debian boolean true
d-i grub-installer/bootdev string /dev/vda
d-i finish-install/reboot_in_progress note 
d-i preseed/late_command string in-target wget -O /tmp/post_install.sh http://192.168.122.1:8888/kvm/ubuntu2004vm02/ubuntu2004vm02_post.sh ; in-target chmod 700 /tmp/post_install.sh ; in-target sh /tmp/post_install.sh

Information:	Creating post install script /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02_post.sh
Executing:	cp /tmp/postinstall_ubuntu2004vm02 /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02_post.sh ; rm /tmp/postinstall_ubuntu2004vm02

Information:	Contents of file /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02_post.sh

#!/bin/sh
/usr/bin/wget -O /root/firstboot.sh http://192.168.122.1:8888/kvm/ubuntu2004vm02/ubuntu2004vm02_first_boot.sh
chmod +x /root/firstboot.sh
echo '#!/bin/bash' > /etc/init.d/firstboot.sh
echo '' >> /etc/init.d/firstboot.sh
echo '### BEGIN INIT INFO' >> /etc/init.d/firstboot.sh
echo '# Provides:        firstboot' >> /etc/init.d/firstboot.sh
echo '# Required-Start:  $networking' >> /etc/init.d/firstboot.sh
echo '# Required-Stop:   $networking' >> /etc/init.d/firstboot.sh
echo '# Default-Start:   2 3 4 5' >> /etc/init.d/firstboot.sh
echo '# Default-Stop:    0 1 6' >> /etc/init.d/firstboot.sh
echo '# Short-Description: A script that runs once' >> /etc/init.d/firstboot.sh
echo '# Description: A script that runs once' >> /etc/init.d/firstboot.sh
echo '### END INIT INFO' >> /etc/init.d/firstboot.sh
echo '' >> /etc/init.d/firstboot.sh
echo 'cd /root ; /usr/bin/nohup sh -x /root/firstboot.sh > /var/log/firstboot.log' >> /etc/init.d/firstboot.sh

chmod +x /etc/init.d/firstboot.sh
update-rc.d firstboot.sh defaults


Information:	Creating post install script /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02_first_boot.sh
Executing:	cp /tmp/postinstall_ubuntu2004vm02 /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02_first_boot.sh ; rm /tmp/postinstall_ubuntu2004vm02

Information:	Contents of file /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02_first_boot.sh

#!/bin/sh

export TERM=vt100
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
/usr/sbin/locale-gen en_US.UTF-8
echo 'LC_ALL=en_US.UTF-8' > /etc/default/locales
echo 'LANG=en_US.UTF-8' >> /etc/default/locales

# Configure apt mirror

cp /etc/apt/sources.list /etc/apt/sources.list.orig

# Setup SSH keys

mkdir /home/administrator/.ssh
chown administrator:administrator /home/administrator/.ssh
chmod 700 /home/administrator/.ssh
echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCxlEr4FtBs+izgujajRmBKtYKRAzr4rdjaaUhKnc0hpXrEL1be6TsKrwBRVOgLSw73fvWRYErs+5eGMUvylnPj+JaFXUOpgyy4NAXGOFG2RMF4XDKsxEXBDc8FkiCJLWBVPCxhHcxjDfdKmHA9GObG3ekCaq7tr4MOJ8r9BAuR4InR8RLM7mMPtmPryQ+aXLtmgooFdbh4IvzTNeBZHZxQjBvEIaB1unYQGAjz+o4DANm4ynCctbwsY+qr0HBD/G3DRtxia2jAIizpQwF0ZKvCDY1WA4OF2oKBTnVKd/hul/sxtHE2Z0+UQRVZnLTQQA6Z6dHiRXXVlA92MJfRLlG5CvCL4AWjfF/WZ5bmqa5dGjVFLwtnQmb/eNOo9ajENvVf2CjVdKt/eEwnaWB98hs4MDTZ6bqRLas+/XTCguuoROI1Ht+PavpPVkGFcD4koCAN8Q8rx9/2p7bS0NPOVWhnXyst3IpQa3Hqbbs4FWoQrfousELhCs8lROMB6ME5xiE= spindler@innsmouth" > /home/administrator/.ssh/authorized_keys
chown administrator:administrator /home/administrator/.ssh/authorized_keys
chmod 600 /home/administrator/.ssh/authorized_keys

# Setup sudoers

echo "administrator ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/administrator

# Fix ethernet names to be ethX style and enable serial

echo 'GRUB_CMDLINE_LINUX="net.ifnames=0 biosdevname=0 console=tty0 console=ttyS0"' >>/etc/default/grub
echo "GRUB_TERMINAL_INPUT=\"console serial\"" >> /etc/default/grub
echo "GRUB_TERMINAL_OUTPUT=\"console serial\"" >> /etc/default/grub
echo "GRUB_CMDLINE_LINUX_DEFAULT=\"nomodeset\"" >> /etc/default/grub
systemctl disable openipmi.service
systemctl stop openipmi.service
systemctl enable serial-getty@ttyS0.service
systemctl start serial-getty@ttyS0.service
/usr/sbin/update-grub

# Configure network

echo '# The loopback network interface' > /etc/network/interfaces
echo 'auto lo' >> /etc/network/interfaces
echo 'iface lo inet loopback' >> /etc/network/interfaces
echo '# This file describes the network interfaces available on your system' > /etc/netplan/01-netcfg.yaml
echo '# For more information, see netplan(5).' >> /etc/netplan/01-netcfg.yaml
echo 'network:' >> /etc/netplan/01-netcfg.yaml
echo '  version: 2' >> /etc/netplan/01-netcfg.yaml
echo '  renderer: networkd' >> /etc/netplan/01-netcfg.yaml
echo '  ethernets:' >> /etc/netplan/01-netcfg.yaml
echo '    eth0:' >> /etc/netplan/01-netcfg.yaml
echo '      addresses: [192.168.122.102/24]' >> /etc/netplan/01-netcfg.yaml
echo '      gateway4: 192.168.122.1' >> /etc/netplan/01-netcfg.yaml
echo '      nameservers:' >> /etc/netplan/01-netcfg.yaml
echo '        addresses: [8.8.8.8]' >> /etc/netplan/01-netcfg.yaml

echo 'Port 22' >> /etc/ssh/sshd_config
echo 'Port 2222' >> /etc/ssh/sshd_config

# Configure hosts file

sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved
rm /etc/resolv.conf
echo 'nameserver 8.8.8.8' > /etc/resolv.conf
echo 'search local' >> /etc/resolv.conf


# Configure sources.list

export UBUNTU_RELEASE=`lsb_release -sc`

echo "" > /etc/apt/sources.list
echo "###### Ubuntu Main Repos" >> /etc/apt/sources.list
echo "deb http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb-src http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE main restricted universe multiverse" >> /etc/apt/sources.list
echo "" >> /etc/apt/sources.list
echo "###### Ubuntu Update Repos" >> /etc/apt/sources.list
echo "deb http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-security main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb-src http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-security main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-updates main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb-src http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-updates main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-proposed main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb-src http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-proposed main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-backports main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb-src http://au.archive.ubuntu.com/ubuntu $UBUNTU_RELEASE-backports main restricted universe multiverse" >> /etc/apt/sources.list

# Disable script and reboot

update-rc.d -f firstboot.sh remove
mv /etc/init.d/firstboot.sh /etc/init.d/_firstboot.sh
/sbin/reboot


Removing:	File /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.json
Executing:	rm /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.json

Information:	Contents of file /var/lib/libvirt/images/export/clients/packer/kvm/ubuntu2004vm02/ubuntu2004vm02.json

{
  "variables": {
    "hostname": "ubuntu2004vm02",
    "net_config": ""
  },
  "builders": [
    {
      "name": "ubuntu2004vm02",
      "vm_name": "ubuntu2004vm02",
      "type": "qemu",
      "headless": "false",
      "output_directory": "/var/lib/libvirt/images/export/clients/images",
      "disk_size": "100000",
      "iso_url": "file:///mnt/isos/Linux/Ubuntu/20.04/ubuntu-20.04-legacy-server-amd64.iso",
      "ssh_host": "192.168.122.102",
      "ssh_port": "2222",
      "ssh_host_port_min": "2222",
      "ssh_host_port_max": "2222",
      "ssh_username": "administrator",
      "ssh_password": "XXXXXXXX",
      "ssh_timeout": "20m",
      "shutdown_command": "echo 'shutdown -P now' > /tmp/shutdown.sh ; echo 'XXXXXXXX'|sudo -S sh '/tmp/shutdown.sh'",
      "shutdown_timeout": "1h",
      "ssh_pty": "true",
      "iso_checksum": "none",
      "http_directory": "/var/lib/libvirt/images/export/clients/packer",
      "http_port_min": "8888",
      "http_port_max": "8888",
      "boot_wait": "8s",
      "boot_command": "<enter><wait5><f6><esc><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><bs><wait><wait5>/install/vmlinuz debian-installer/language=en debian-installer/country=AU keyboard-configuration/layoutcode=us interface=enp1s0 netcfg/disable_autoconfig=true netcfg/disable_dhcp=true hostname=ubuntu2004vm02 netcfg/get_ipaddress=192.168.122.102 netcfg/get_netmask=255.255.255.0 netcfg/get_gateway=192.168.122.1 netcfg/get_nameservers=8.8.8.8 netcfg/get_domain=lab.net preseed/url=http://192.168.122.1:8888/kvm/ubuntu2004vm02/ubuntu2004vm02.cfg initrd=/install/initrd.gz net.ifnames=0 biosdevnames=0 -- <wait><enter><wait>",
      "format": "qcow2",
      "accelerator": "kvm",
      "disk_interface": "virtio",
      "net_device": "virtio-net",
      "net_bridge": "virbr0",
      "qemuargs": [
        [
          "-m",
          "2048"
        ],
        [
          "-smp",
          "cpus=1"
        ]
      ]
    }
  ]
}
```

Create a Windows 2012 R2 Virtual Box VM with NAT'd network:

```
./modest.rb --action create --name win2k12r2vm01 --type packer --os-type win --vm vbox --file /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso --verbose --defaults --vmnetwork nat

/Users/spindler/Code/mode/methods/pk_client.rb:247: warning: duplicated key at line 253 ignored: :winrm_port
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo sh -c 'sudo mount -t cd9660 -o ro /dev/disk3 /cdrom'
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo sh -c 'sudo hdiutil detach /dev/disk3'
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	sudo sh -c 'wiminfo "/cdrom/sources/install.wim" 1| grep ^Description'
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	sudo sh -c 'wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture'
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo sh -c 'sudo hdiutil detach /dev/disk3'
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows
Information:	Runing in verbose mode
Information:	Setting network type to: nat
Information:	Answering yes to all questions (accepting defaults)
Setting:	Client name to: win2k12r2vm01
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM network to: nat
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM type to vbox
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk3 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	ifconfig en0 |grep inet |grep -v inet6
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en5
Information:	Checking vboxnet0 is configured
Executing:	ifconfig vboxnet0 |grep inet
Output:			inet 192.168.3.254 netmask 0xffffff00 broadcast 192.168.3.255
Warning:	Service windows_2012_r2_standardcore does not exist
Determining:	Default host IP
Executing:	ifconfig en0 |grep inet |grep -v inet6
Information:	Checking VM win2k12r2vm01 exists
Executing:	VBoxManage list vms |grep -v 'inaccessible'
Information:	VirtualBox VM win2k12r2vm01 does not exist
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk3 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows
Removing:	File /export/clients/packer/vbox/win2k12r2vm01/Autounattend.xml
Executing:	rm /export/clients/packer/vbox/win2k12r2vm01/Autounattend.xml
Information:	Processing value for install_label
Information:	Setting parameter install_label to Windows Server 2012 R2 SERVERSTANDARD
Information:	Processing value for cpu_arch
Information:	Setting parameter cpu_arch to amd64
Information:	Processing value for boot_disk_size
Information:	Setting parameter boot_disk_size to 350
Information:	Processing value for language
Information:	Setting parameter language to en-US
Information:	Processing value for locale
Information:	Setting parameter locale to en-US
Information:	Processing value for organisation
Information:	Setting parameter organisation to Multi OS Deployment Server
Information:	Processing value for timezone
Information:	Setting parameter timezone to Eastern Standard Time
Information:	Processing value for admin_username
Information:	Setting parameter admin_username to administrator
Information:	Processing value for admin_fullname
Information:	Setting parameter admin_fullname to Sys Admin
Information:	Processing value for admin_password
Information:	Setting parameter admin_password to YYYY
Information:	Processing value for license_key
Information:	Setting parameter license_key to 
Information:	Setting parameter license_key to 
Information:	Processing value for search_domain
Information:	Setting parameter search_domain to lab.net
Information:	Processing value for install_shell
Information:	Setting parameter install_shell to winrm
Information:	Processing value for network_type
Information:	Setting parameter network_type to nat
Information:	Validating Windows configuration for win2k12r2vm01
Executing:	xmllint /export/clients/packer/vbox/win2k12r2vm01/Autounattend.xml
Output:		<?xml version="1.0" encoding="UTF-8"?>
Output:		<unattend xmlns="urn:schemas-microsoft-com:unattend">
Output:		  <settings pass="windowsPE">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-International-Core-WinPE" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <SetupUILanguage>
Output:		        <UILanguage>en-US</UILanguage>
Output:		      </SetupUILanguage>
Output:		      <InputLocale>en-US</InputLocale>
Output:		      <SystemLocale>en-US</SystemLocale>
Output:		      <UILanguage>en-US</UILanguage>
Output:		      <UILanguageFallback>en-US</UILanguageFallback>
Output:		      <UserLocale>en-US</UserLocale>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DiskConfiguration>
Output:		        <Disk wcm:action="add">
Output:		          <CreatePartitions>
Output:		            <CreatePartition wcm:action="add">
Output:		              <Type>Primary</Type>
Output:		              <Order>1</Order>
Output:		              <Size>350</Size>
Output:		            </CreatePartition>
Output:		            <CreatePartition wcm:action="add">
Output:		              <Order>2</Order>
Output:		              <Type>Primary</Type>
Output:		              <Extend>true</Extend>
Output:		            </CreatePartition>
Output:		          </CreatePartitions>
Output:		          <ModifyPartitions>
Output:		            <ModifyPartition wcm:action="add">
Output:		              <Active>true</Active>
Output:		              <Format>NTFS</Format>
Output:		              <Label>boot</Label>
Output:		              <Order>1</Order>
Output:		              <PartitionID>1</PartitionID>
Output:		            </ModifyPartition>
Output:		            <ModifyPartition wcm:action="add">
Output:		              <Format>NTFS</Format>
Output:		              <Label>Windows</Label>
Output:		              <Letter>C</Letter>
Output:		              <Order>2</Order>
Output:		              <PartitionID>2</PartitionID>
Output:		            </ModifyPartition>
Output:		          </ModifyPartitions>
Output:		          <DiskID>0</DiskID>
Output:		          <WillWipeDisk>true</WillWipeDisk>
Output:		        </Disk>
Output:		      </DiskConfiguration>
Output:		      <ImageInstall>
Output:		        <OSImage>
Output:		          <InstallFrom>
Output:		            <MetaData wcm:action="add">
Output:		              <Key>/IMAGE/NAME</Key>
Output:		              <Value>Windows Server 2012 R2 SERVERSTANDARD</Value>
Output:		            </MetaData>
Output:		          </InstallFrom>
Output:		          <InstallTo>
Output:		            <DiskID>0</DiskID>
Output:		            <PartitionID>2</PartitionID>
Output:		          </InstallTo>
Output:		        </OSImage>
Output:		      </ImageInstall>
Output:		      <UserData>
Output:		        <ProductKey>
Output:		          <Key>D2N9P-3P6X9-2R39C-7RTCD-MDVJX</Key>
Output:		          <WillShowUI>Never</WillShowUI>
Output:		        </ProductKey>
Output:		        <AcceptEula>true</AcceptEula>
Output:		        <FullName>Sys Admin</FullName>
Output:		        <Organization>Multi OS Deployment Server</Organization>
Output:		      </UserData>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="specialize">
Output:		    <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <OEMInformation>
Output:		        <HelpCustomized>false</HelpCustomized>
Output:		      </OEMInformation>
Output:		      <ComputerName>win2k12r2vm01</ComputerName>
Output:		      <TimeZone>Eastern Standard Time</TimeZone>
Output:		      <RegisteredOwner/>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-ServerManager-SvrMgrNc" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DoNotOpenServerManagerAtLogon>true</DoNotOpenServerManagerAtLogon>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-IE-ESC" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <IEHardenAdmin>false</IEHardenAdmin>
Output:		      <IEHardenUser>false</IEHardenUser>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-OutOfBoxExperience" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DoNotOpenInitialConfigurationTasksAtLogon>true</DoNotOpenInitialConfigurationTasksAtLogon>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Security-SPP-UX" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <SkipAutoActivation>true</SkipAutoActivation>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="oobeSystem">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <UserAccounts>
Output:		        <AdministratorPassword>
Output:		          <Value>administrator</Value>
Output:		          <PlainText>true</PlainText>
Output:		        </AdministratorPassword>
Output:		        <LocalAccounts>
Output:		          <LocalAccount wcm:action="add">
Output:		            <Password>
Output:		              <Value>YYYY</Value>
Output:		              <PlainText>true</PlainText>
Output:		            </Password>
Output:		            <DisplayName>Sys Admin</DisplayName>
Output:		            <Description>Sys Admin User</Description>
Output:		            <Group>administrators</Group>
Output:		            <Name>administrator</Name>
Output:		          </LocalAccount>
Output:		        </LocalAccounts>
Output:		      </UserAccounts>
Output:		      <OOBE>
Output:		        <HideEULAPage>true</HideEULAPage>
Output:		        <HideLocalAccountScreen>true</HideLocalAccountScreen>
Output:		        <HideOEMRegistrationScreen>true</HideOEMRegistrationScreen>
Output:		        <HideOnlineAccountScreens>true</HideOnlineAccountScreens>
Output:		        <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
Output:		        <NetworkLocation>Home</NetworkLocation>
Output:		        <ProtectYourPC>1</ProtectYourPC>
Output:		      </OOBE>
Output:		      <AutoLogon>
Output:		        <Password>
Output:		          <Value>YYYY</Value>
Output:		          <PlainText>true</PlainText>
Output:		        </Password>
Output:		        <Username>administrator</Username>
Output:		        <Enabled>true</Enabled>
Output:		      </AutoLogon>
Output:		      <FirstLogonCommands>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c powershell -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force"</CommandLine>
Output:		          <Description>Set Execution Policy 64 Bit</Description>
Output:		          <Order>1</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>C:\Windows\SysWOW64\cmd.exe /c powershell -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force"</CommandLine>
Output:		          <Description>Set Execution Policy 32 Bit</Description>
Output:		          <Order>2</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm quickconfig -q</CommandLine>
Output:		          <Description>winrm quickconfig -q</Description>
Output:		          <Order>3</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm quickconfig -transport:http</CommandLine>
Output:		          <Description>winrm quickconfig -transport:http</Description>
Output:		          <Order>4</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config @{MaxTimeoutms="1800000"}</CommandLine>
Output:		          <Description>Win RM MaxTimoutms</Description>
Output:		          <Order>5</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/winrs '@{MaxMemoryPerShellMB="800"}'</CommandLine>
Output:		          <Description>Win RM MaxMemoryPerShellMB</Description>
Output:		          <Order>6</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/service @{AllowUnencrypted="true"}</CommandLine>
Output:		          <Description>Win RM AllowUnencrypted</Description>
Output:		          <Order>7</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/service/auth @{Basic="true"}</CommandLine>
Output:		          <Description>Win RM auth Basic</Description>
Output:		          <Order>8</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/client/auth @{Basic="true"}</CommandLine>
Output:		          <Description>Win RM client auth Basic</Description>
Output:		          <Order>9</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/listener?Address=*+Transport=HTTP @{Port="5985"}</CommandLine>
Output:		          <Description>Win RM listener Address/Port</Description>
Output:		          <Order>10</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall set rule group="remote administration" new enable=yes</CommandLine>
Output:		          <Description>Win RM adv firewall enable</Description>
Output:		          <Order>11</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall add rule name="WinRM-HTTP" dir=in localport=5985 protocol=TCP action=allow</CommandLine>
Output:		          <Description>Allow WinRM HTTP</Description>
Output:		          <Order>12</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net stop winrm</CommandLine>
Output:		          <Description>Stop Win RM Service</Description>
Output:		          <Order>13</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c sc config winrm start= auto</CommandLine>
Output:		          <Description>Win RM Autostart</Description>
Output:		          <Order>14</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net start winrm</CommandLine>
Output:		          <Description>Start Win RM Service</Description>
Output:		          <Order>15</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v HideFileExt /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Show file extensions in Explorer</Description>
Output:		          <Order>16</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\Console /v QuickEdit /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Enable QuickEdit mode</Description>
Output:		          <Order>17</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v Start_ShowRun /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Show Run command in Start Menu</Description>
Output:		          <Order>18</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v StartMenuAdminTools /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Show Administrative Tools in Start Menu</Description>
Output:		          <Order>19</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Power\ /v HibernateFileSizePercent /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Zero Hibernation File</Description>
Output:		          <Order>20</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Power\ /v HibernateEnabled /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Zero Hibernation File</Description>
Output:		          <Order>21</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c reg add "HKLM\SYSTEM\CurrentControlSet\Control\Network\NewNetworkWindowOff"</CommandLine>
Output:		          <Description>Turn off Network Location Wizard</Description>
Output:		          <Order>22</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Network\NetworkLocationWizard\ /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Hide Network Wizard</Description>
Output:		          <Order>23</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net user administrator YYYY</CommandLine>
Output:		          <Description>Set administrator password</Description>
Output:		          <Order>24</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c wmic useraccount where "name='administrator'" set PasswordExpires=FALSE</CommandLine>
Output:		          <Description>Disable password expiration for administrator user</Description>
Output:		          <Order>25</Order>
Output:		        </SynchronousCommand>
Output:		      </FirstLogonCommands>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="offlineServicing">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-LUA-Settings" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <EnableLUA>false</EnableLUA>
Output:		    </component>
Output:		  </settings>
Output:		  <cpi:offlineImage xmlns:cpi="urn:schemas-microsoft-com:cpi" cpi:source="catalog:d:/sources/install_windows server 2012 r2 serverstandard.clg"/>
Output:		</unattend>
Information:	Contents of Windows powershell file: /export/clients/packer/vbox/win2k12r2vm01/post_install.ps1 for: win2k12r2vm01
Executing:	cat /export/clients/packer/vbox/win2k12r2vm01/post_install.ps1
Output:		netsh advfirewall firewall set rule group="remote administration" new enable=yes
Output:		netsh advfirewall firewall add rule name="Open Port 5985" dir=in action=allow protocol=TCP localport=5985
Output:		
Output:		winrm quickconfig -q
Output:		winrm quickconfig -transport:http
Output:		winrm set winrm/config '@{MaxTimeoutms="7200000"}'
Output:		winrm set winrm/config/winrs '@{MaxMemoryPerShellMB="0"}'
Output:		winrm set winrm/config/winrs '@{MaxProcessesPerShell="0"}'
Output:		winrm set winrm/config/winrs '@{MaxShellsPerUser="0"}'
Output:		winrm set winrm/config/service '@{AllowUnencrypted="true"}'
Output:		winrm set winrm/config/service/auth '@{Basic="true"}'
Output:		winrm set winrm/config/client/auth '@{Basic="true"}'
Output:		
Output:		net stop winrm
Output:		sc.exe config winrm start= auto
Output:		net start winrm
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk3 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows

{
  "variables": {
    "hostname": "win2k12r2vm01"
  },
  "builders": [
    {
      "type": "virtualbox-iso",
      "vm_name": "win2k12r2vm01",
      "output_directory": "/export/clients/packer/vbox/win2k12r2vm01/images",
      "disk_size": "20000",
      "iso_url": "file:///export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso",
      "iso_checksum": "",
      "iso_checksum_type": "none",
      "guest_os_type": "Windows2008_64",
      "communicator": "winrm",
      "winrm_username": "administrator",
      "winrm_password": "YYYY",
      "winrm_timeout": "20m",
      "shutdown_timeout": "1h",
      "shutdown_command": "shutdown /s /t 1 /c \"Packer Shutdown\" /f /d p:4:1",
      "format": "ova",
      "floppy_files": [
        "/export/clients/packer/vbox/win2k12r2vm01/Autounattend.xml",
        "/export/clients/packer/vbox/win2k12r2vm01/post_install.ps1"
      ],
      "vboxmanage": [
        [
          "modifyvm",
          "{{.Name}}",
          "--memory",
          "2048"
        ],
        [
          "modifyvm",
          "{{.Name}}",
          "--cpus",
          "1"
        ],
        [
          "modifyvm",
          "{{.Name}}",
          "--macaddress1",
          "29EAAB40725B"
        ],
        [
          "modifyvm",
          "{{.Name}}",
          "--natpf1",
          "guestwinrm,tcp,,55985,,5985"
        ]
      ]
    }
  ]
}
```

Build a Windows 2012 R2 VirtualBox VM with NAT'd network:

```
./modest.rb --action build --name win2k12r2vm01 --vm vbox --type packer --verbose

Information:	Setting service name to _
Information:	Setting OS name to 
Information:	Setting install service to: _
Information:	Runing in verbose mode
Setting:	Client name to: win2k12r2vm01
Information:	Setting Operating System version to: 
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting architecture to: i386
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM type to vbox
Information:	Setting console mode to: text
Information:	Setting install mode to client
Information:	Checking VM win2k12r2vm01 exists
Executing:	VBoxManage list vms |grep -v 'inaccessible'
Information:	VirtualBox VM win2k12r2vm01 does not exist
Information:	Building Packer Image /export/clients/packer/vbox/win2k12r2vm01/win2k12r2vm01.json
Executing:	packer build /export/clients/packer/vbox/win2k12r2vm01/win2k12r2vm01.json
Output:		virtualbox-iso output will be in this color.
Output:		
Output:		Warnings for build 'virtualbox-iso':
Output:		
Output:		* A checksum type of 'none' was specified. Since ISO files are so big,
Output:		a checksum is highly recommended.
Output:		
Output:		==> virtualbox-iso: Downloading or copying Guest additions
Output:		    virtualbox-iso: Downloading or copying: file:///Applications/VirtualBox.app/Contents/MacOS/VBoxGuestAdditions.iso
Output:		==> virtualbox-iso: Downloading or copying ISO
Output:		    virtualbox-iso: Downloading or copying: file:///Volumes/MicroSD/ISOs/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Output:		==> virtualbox-iso: Creating floppy disk...
Output:		    virtualbox-iso: Copying: /export/clients/packer/vbox/win2k12r2vm01/Autounattend.xml
Output:		    virtualbox-iso: Copying: /export/clients/packer/vbox/win2k12r2vm01/post_install.ps1
Output:		==> virtualbox-iso: Creating virtual machine...
Output:		==> virtualbox-iso: Creating hard drive...
Output:		==> virtualbox-iso: Attaching floppy disk...
Output:		==> virtualbox-iso: Creating forwarded port mapping for communicator (SSH, WinRM, etc) (host port 3023)
Output:		==> virtualbox-iso: Executing custom VBoxManage commands...
Output:		    virtualbox-iso: Executing: modifyvm win2k12r2vm01 --memory 2048
Output:		    virtualbox-iso: Executing: modifyvm win2k12r2vm01 --cpus 1
Output:		    virtualbox-iso: Executing: modifyvm win2k12r2vm01 --macaddress1 005056344E7C
Output:		    virtualbox-iso: Executing: modifyvm win2k12r2vm01 --natpf1 guestwinrm,tcp,,55985,,5985
Output:		==> virtualbox-iso: Starting the virtual machine...
Output:		==> virtualbox-iso: Waiting 10s for boot...
Output:		==> virtualbox-iso: Typing the boot command...
Output:		==> virtualbox-iso: Waiting for WinRM to become available...
Output:		==> virtualbox-iso: Connected to WinRM!
Output:		==> virtualbox-iso: Uploading VirtualBox version info (5.0.14)
Output:		==> virtualbox-iso: Uploading VirtualBox guest additions ISO...
Output:		==> virtualbox-iso: Gracefully halting virtual machine...
Output:		    virtualbox-iso: Removing floppy drive...
Output:		==> virtualbox-iso: Preparing to export machine...
Output:		    virtualbox-iso: Deleting forwarded port mapping for the communicator (SSH, WinRM, etc) (host port 3023)
Output:		==> virtualbox-iso: Exporting virtual machine...
Output:		    virtualbox-iso: Executing: export win2k12r2vm01 --output /export/clients/packer/vbox/win2k12r2vm01/images/win2k12r2vm01.ova
Output:		==> virtualbox-iso: Unregistering and deleting virtual machine...
Output:		Build 'virtualbox-iso' finished.
Output:		
Output:		==> Builds finished. The artifacts of successful builds are:
Output:		--> virtualbox-iso: VM files in directory: /export/clients/packer/vbox/win2k12r2vm01/images
```

Create a RHEL 7.2 VMware Fusion Packer VM configuration:

```
./modest.rb --action create --name rhel72vm01 --mac 00:50:56:34:4E:7A --ip 192.168.2.202 --type packer --os-type rhel --vm fusion --file /export/isos/rhel-server-7.2-x86_64-dvd.iso --verbose --defaults

Information:	Runing in verbose mode
Information:	Answering yes to all questions (accepting defaults)
Setting:	Client name to: rhel72vm01
Information:	Setting client IP address is 192.168.2.202
Information:	Setting client MAC address to: 00:50:56:34:4E:7A
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Setting service name to rhel_7_2_x86_64
Information:	Setting OS name to rhel
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	ifconfig en0 |grep inet |grep -v inet6
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en5
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en5
Information:	Checking vmnet interfaces are plumbed
Executing:	ifconfig -a |grep vmnet
Output:		vmnet1: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Output:		vmnet8: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Information:	Checking vmnet interface address
Executing:	ifconfig vmnet1 |grep inet
Output:			inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:		1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en5'"
Output:		pass quick on en5 proto udp from any to any port = 53 keep state
Output:		pass quick on en5 proto tcp from any to any port = 53 flags S/SA keep state
Information:	Enabling forwarding between en5 and vmnet1
Enabling:	Packet filtering
Executing:	sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
pfctl: Use of -f option, could result in flushing of rules
present in the main ruleset added by the system at startup.
See /etc/pf.conf for further details.

No ALTQ support in kernel
ALTQ related functions disabled
rules cleared
nat cleared
dummynet cleared
0 tables deleted.
2 states cleared
source tracking entries cleared
pf: statistics cleared
pf: interface flags reset
Information:	Checking vmnet1 is configured
Executing:	ifconfig vmnet1 |grep inet
Output:			inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Determining:	Default host IP
Executing:	ifconfig en0 |grep inet |grep -v inet6
Information:	VMware Fusion VM rhel72vm01 does not exist
Information:	Setting service name to rhel_7_2_x86_64
Information:	Setting OS name to rhel
Information:	Processing value for service_name
Information:	Setting parameter service_name to rhel_7_2_x86_64
Information:	Processing value for ks_header
Information:	Setting parameter ks_header to # kickstart file for rhel72vm01 3.3.6 Richard Spindler <richard@lateralblast.com.au> mode (Multi OS Deployment Engine)
Information:	Processing value for firewall
Information:	Setting parameter firewall to --enabled --ssh
Information:	Processing value for console
Information:	Setting parameter console to text
Information:	Processing value for install_type
Information:	Setting parameter install_type to install
Information:	Processing value for install_method
Information:	Setting parameter install_method to cdrom
Information:	Processing value for install_language
Information:	Setting parameter install_language to en_US.UTF-8
Information:	Processing value for keyboard
Information:	Setting parameter keyboard to us
Information:	Processing value for videocard
Information:	Setting parameter videocard to VMWare
Information:	Processing value for videoram
Information:	Setting parameter videoram to 16384
Information:	Processing value for vsync
Information:	Setting parameter vsync to 50-70
Information:	Processing value for resolution
Information:	Setting parameter resolution to 800x600
Information:	Processing value for depth
Information:	Setting parameter depth to 16
Information:	Processing value for xconfig
Information:	Setting parameter xconfig to --card VMWare --videoram 16384 --hsync 31.5-37.9 --vsync 50-70 --resolution 800x600 --depth 16
Information:	Processing value for nic
Information:	Setting parameter nic to enp0s3
Information:	Processing value for bootproto
Information:	Setting parameter bootproto to static
Information:	Processing value for hostname
Information:	Setting parameter hostname to rhel72vm01
Information:	Processing value for ip
Information:	Setting parameter ip to 192.168.2.202
Information:	Processing value for netmask
Information:	Setting parameter netmask to 255.255.255.0
Information:	Processing value for nameserver
Information:	Setting parameter nameserver to 8.8.8.8
Information:	Processing value for gateway
Information:	Setting parameter gateway to 192.168.2.254
Information:	Processing value for broadcast
Information:	Setting parameter broadcast to 192.168.2.255
Information:	Processing value for network_address
Information:	Setting parameter network_address to 192.168.2.0
Information:	Processing value for network
Information:	Setting parameter network to --device=enp0s3 --bootproto=static --ip=192.168.2.202 --netmask=255.255.255.0 --gateway=192.168.2.254 --nameserver 8.8.8.8 --hostname=rhel72vm01
Information:	Processing value for root_password
Information:	Setting parameter root_password to XXXX
Information:	Processing value for root_crypt
Information:	Setting parameter root_crypt to $1$VQrUWp1s$VseDK1mJQU6wsETTcMSNQ1
Information:	Processing value for rootpw
Information:	Setting parameter rootpw to --iscrypted $1$VQrUWp1s$VseDK1mJQU6wsETTcMSNQ1
Information:	Processing value for enabled_services
Information:	Setting parameter enabled_services to avahi-daemon,ntp
Information:	Processing value for disabled_services
Information:	Setting parameter disabled_services to 
Information:	Setting parameter disabled_services to 
Information:	Processing value for services
Information:	Setting parameter services to --enabled=avahi-daemon,ntp --disabled=
Information:	Processing value for admin_username
Information:	Setting parameter admin_username to administrator
Information:	Processing value for admin_uid
Information:	Setting parameter admin_uid to 200
Information:	Processing value for admin_shell
Information:	Processing value for admin_home
Information:	Setting parameter admin_home to /home/administrator
Information:	Processing value for admin_group
Information:	Setting parameter admin_group to wheel
Information:	Processing value for admin_gid
Information:	Setting parameter admin_gid to 200
Information:	Processing value for admin_password
Information:	Setting parameter admin_password to YYYY
Information:	Processing value for admin_crypt
Information:	Setting parameter admin_crypt to $1$dJhWLem6$nS0LRU4vCPs.xSKGLx4im0
Information:	Processing value for selinux
Information:	Setting parameter selinux to --enforcing
Information:	Processing value for authconfig
Information:	Setting parameter authconfig to --enableshadow --enablemd5
Information:	Processing value for timezone
Information:	Setting parameter timezone to Australia/Victoria
Information:	Processing value for bootstrap
Information:	Setting parameter bootstrap to mbr
Information:	Processing value for bootloader
Information:	Setting parameter bootloader to --location=mbr
Information:	Processing value for zerombr
Information:	Processing value for bootdevice
Information:	Setting parameter bootdevice to sda
Information:	Processing value for clearpart
Information:	Setting parameter clearpart to --all --drives=sda --initlabel
Information:	Processing value for bootfs
Information:	Processing value for bootsize
Information:	Setting parameter bootsize to 200
Information:	Processing value for bootpart
Information:	Setting parameter bootpart to /boot --fstype ext3 --size=200 --ondisk=sda
Information:	Processing value for volname
Information:	Setting parameter volname to pv.2
Information:	Processing value for volsize
Information:	Setting parameter volsize to 1
Information:	Processing value for volpart
Information:	Setting parameter volpart to pv.2 --size=1 --grow --ondisk=sda
Information:	Processing value for volgroupname
Information:	Setting parameter volgroupname to VolGroup00
Information:	Processing value for pesize
Information:	Setting parameter pesize to 32768
Information:	Processing value for volgroup
Information:	Setting parameter volgroup to VolGroup00 --pesize=32768 pv.2
Information:	Processing value for swapmin
Information:	Setting parameter swapmin to 512
Information:	Processing value for swapmax
Information:	Setting parameter swapmax to 1024
Information:	Processing value for swapvol
Information:	Setting parameter swapvol to LogVol01
Information:	Processing value for logswap
Information:	Setting parameter logswap to swap --fstype swap --name=LogVol01 --vgname=VolGroup00 --size=512 --grow --maxsize=1024
Information:	Processing value for rootfs
Information:	Setting parameter rootfs to ext3
Information:	Processing value for rootvol
Information:	Setting parameter rootvol to LogVol00
Information:	Processing value for rootsize
Information:	Setting parameter rootsize to 2048
Information:	Processing value for logroot
Information:	Setting parameter logroot to / --fstype ext3 --name=LogVol00 --vgname=VolGroup00 --size=2048 --grow
Information:	Processing value for finish
Information:	Setting parameter finish to reboot
Creating:	Kickstart file /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg
Executing:	cp /tmp/ks_rhel72vm01 /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg ; rm /tmp/ks_rhel72vm01
Updating:	Kickstart file /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg
Executing:	cat /tmp/ks_pkg_rhel72vm01 >> /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg ; rm /tmp/ks_pkg_rhel72vm01
Information:	Creating post install script /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg
Executing:	cat /tmp/postinstall_rhel72vm01 >> /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg ; rm /tmp/postinstall_rhel72vm01
Information:	Install file /export/clients/packer/fusion/rhel72vm01/rhel72vm01.cfg contents:

# kickstart file for rhel72vm01 3.3.6 Richard Spindler <richard@lateralblast.com.au> mode (Multi OS Deployment Engine)
firewall --enabled --ssh
text
install
cdrom
lang en_US.UTF-8
keyboard us
network --device=enp0s3 --bootproto=static --ip=192.168.2.202 --netmask=255.255.255.0 --gateway=192.168.2.254 --nameserver 8.8.8.8 --hostname=rhel72vm01
rootpw --iscrypted $1$VQrUWp1s$VseDK1mJQU6wsETTcMSNQ1
services --enabled=avahi-daemon,ntp --disabled=
selinux --enforcing
authconfig --enableshadow --enablemd5
timezone Australia/Victoria
bootloader --location=mbr
zerombr 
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
redhat-lsb-core
augeas
tk
ruby
ruby-irb
ruby-libs
rubygems
augeas-libs
e2fsprogs
lvm2
kernel-devel
kernel-headers
lftp
dos2unix
unix2dos
avahi
autoconf
automake
zlib-devel
libgpg-error-devel
libxml2-devel
libgcrypt-devel
xz-devel
libxslt-devel
libstdc++-devel
perl-TermReadKey
git
perl-Git
gcc
gcc-c++
dhcp
xinetd
tftp-server
libgnome-keyring
perl-Error
httpd
ntp
rsync

%end

%post

# Fix timezone

rm /etc/localtime
cd /etc ; ln -s ../usr/share/zoneinfo/Australia/Victoria /etc/localtime

# Add Admin user

groupadd wheel
groupadd administrator

# Add admin user

useradd -p '$1$dJhWLem6$nS0LRU4vCPs.xSKGLx4im0' -g administrator -G wheel -d /home/administrator -m administrator

# Setup sudoers

echo "administrator ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Create /etc/resolv.conf

echo 'nameserver 8.8.8.8' >> /etc/resolv.conf
echo 'search local' >> /etc/resolv.conf

route add default gw 192.168.2.254
echo 'GATEWAY=192.168.2.254' > /etc/sysconfig/network


# Configure Epel repo

rpm -i http://mirror.aarnet.edu.au/pub/epel/beta/7/7.2/epel-release-7-0.2.noarch.rpm
cp /etc/yum.repos.d/epel.repo /etc/yum.repos.d/epel.repo.orig
sed -i 's/^mirror./#&/g' /etc/yum.repos.d/epel.repo
sed -i 's/^#\(baseurl\)/\1/g' /etc/yum.repos.d/epel.repo
sed -i 's/7/beta\/7/g' /etc/yum.repos.d/epel.repo
sed -i 's,download.fedoraproject.org,mirror.aarnet.edu.au,g' /etc/yum.repos.d/epel.repo
yum -y update


# Avahi daemon for mDNS

chkconfig avahi-daemon on
service avahi-daemon start

# Install VM tools

export OSREL=`lsb_release -r |awk '{print $2}' |cut -f1 -d'.'`
export OSARCH=`uname -p`
if [ "`dmidecode |grep VMware`" ]; then
  echo 'Installing VMware RPMs'
  echo -e "[vmware-tools]\nname=VMware Tools\nbaseurl=http:///vmware\nenabled=1\ngpgcheck=0" >> /etc/yum.repos.d/vmware-tools.repo
  yum -y install vmware-tools-core
fi

# Enable serial console

sed -i 's/9600/115200/' /etc/inittab
sed -i 's/kernel.*/& console=ttyS0,115200n8/' /etc/grub.conf

# Add host entry

echo '192.168.2.202 rhel72vm01' >> /etc/hosts
echo 'HOSTNAME=rhel72vm01' >> /etc/sysconfig/network

# Install VirtualBox Tools

mkdir /mnt/cdrom
if [ "`dmidecode |grep VirtualBox`" ]; then
  echo 'Installing VirtualBox Guest Additions'
  mount /dev/cdrom /mnt/cdrom
  /mnt/cdrom/VBoxLinuxAdditions.run
  umount /mnt/cdrom
fi

# Enable serial console

grubby --update-kernel=ALL --args="console=ttyS0"



%end

Information:	Checking Bridged interfaces
Executing:	VBoxManage list bridgedifs
Output:		Name:            en5: iPhone USB
Output:		GUID:            00356e65-0000-4000-8000-82be052813f9
Output:		DHCP:            Disabled
Output:		IPAddress:       172.20.10.2
Output:		NetworkMask:     255.255.255.240
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 82:be:05:28:13:f9
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en5
Output:		
Output:		Name:            en0: Wi-Fi (AirPort)
Output:		GUID:            00306e65-0000-4000-8000-b8e85634d430
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: b8:e8:56:34:d4:30
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en0
Output:		
Output:		Name:            en1: Thunderbolt 1
Output:		GUID:            00316e65-0000-4000-8000-72000075a8a0
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 72:00:00:75:a8:a0
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en1
Output:		
Output:		Name:            en2: Thunderbolt 2
Output:		GUID:            00326e65-0000-4000-8000-72000075a8a1
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 72:00:00:75:a8:a1
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en2
Output:		
Output:		Name:            p2p0
Output:		GUID:            30703270-0000-4000-8000-0ae85634d430
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 0a:e8:56:34:d4:30
Output:		MediumType:      Ethernet
Output:		Status:          Down
Output:		VBoxNetworkName: HostInterfaceNetworking-p2p0
Output:		
Output:		Name:            awdl0
Output:		GUID:            6c647761-0030-4000-8000-5e43dc4d468c
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 5e:43:dc:4d:46:8c
Output:		MediumType:      Ethernet
Output:		Status:          Down
Output:		VBoxNetworkName: HostInterfaceNetworking-awdl0
Output:		
Output:		Name:            bridge0
Output:		GUID:            64697262-6567-4030-8000-bae856437d00
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: ba:e8:56:43:7d:00
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-bridge0
Output:		
Output:		Name:            vmnet1
Output:		GUID:            656e6d76-3174-4000-8000-005056c00001
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.2.254
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:01
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet1
Output:		
Output:		Name:            vmnet8
Output:		GUID:            656e6d76-3874-4000-8000-005056c00008
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.39.1
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:08
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet8
Output:		
Output:		Name:            gpd0
Output:		GUID:            30647067-0000-4000-8000-025041000101
Output:		DHCP:            Disabled
Output:		IPAddress:       10.203.208.238
Output:		NetworkMask:     255.255.255.255
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 02:50:41:00:01:01
Output:		MediumType:      Ethernet
Output:		Status:          Down
Output:		VBoxNetworkName: HostInterfaceNetworking-gpd0
Information:	Checking VirtualBox hostonly network exists
Executing:	VBoxManage list hostonlyifs |grep '^Name' |awk '{print $2}' |head -1
Output:		vboxnet0
Information:	Checking VirtualBox hostonly network vboxnet0 has address 192.168.2.254
Executing:	VBoxManage list hostonlyifs |grep 'IPAddress' |awk '{print $2}' |head -1
Output:		192.168.2.254
Information:	Checking VirtualBox DHCP Server is Disabled
Executing:	VBoxManage list dhcpservers
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en5
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:		1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en5'"
Output:		pass quick on en5 proto udp from any to any port = 53 keep state
Output:		pass quick on en5 proto tcp from any to any port = 53 flags S/SA keep state
Information:	Enabling forwarding between en5 and vboxnet0
Enabling:	Packet filtering
Executing:	sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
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
Information:	Setting service name to rhel_7_2_x86_64
Information:	Setting OS name to rhel

{
  "variables": {
    "hostname": "rhel72vm01"
  },
  "builders": [
    {
      "name": "rhel72vm01",
      "vm_name": "rhel72vm01",
      "type": "vmware-iso",
      "guest_os_type": "rhel6-64",
      "output_directory": "/export/clients/packer/fusion/rhel72vm01/images",
      "disk_size": "20000",
      "iso_url": "file:///export/isos/rhel-server-7.2-x86_64-dvd.iso",
      "ssh_host": "192.168.2.202",
      "ssh_username": "administrator",
      "ssh_password": "YYYY",
      "ssh_wait_timeout": "600s",
      "shutdown_command": "",
      "iso_checksum": "",
      "iso_checksum_type": "none",
      "http_directory": "/export/clients/packer/fusion",
      "http_port_min": "8888",
      "http_port_max": "8888",
      "boot_command": "<esc><wait> linux text install ks=http://192.168.2.254:8888/rhel72vm01/rhel72vm01.cfg ip=192.168.2.202 netmask=255.255.255.0 gateway=192.168.2.254<enter><wait>",
      "vmx_data": {
        "memsize": "1024",
        "numvcpus": "1",
        "vhv.enable": "TRUE",
        "ethernet0.present": "TRUE",
        "ethernet0.connectionType": "hostonly",
        "ethernet0.virtualDev": "e1000",
        "ethernet0.addressType": "static",
        "ethernet0.address": "00:50:56:34:4E:7A"
      }
    }
  ]
}
```

Build a RHEL 7.2 VMware Fusion Packer VM:

```
./modest.rb --action build --name rhel72vm01 --vm fusion --verbose --defaults

Information:	Setting Install Service to Packer
Information:	Runing in verbose mode
Information:	Answering yes to all questions (accepting defaults)
Setting:	Client name to: rhel72vm01
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting architecture to: i386
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting install mode to client
Information:	VMware Fusion VM rhel72vm01 does not exist
Information:	Building Packer Image /export/clients/packer/fusion/rhel72vm01/rhel72vm01.json
Executing:	packer build /export/clients/packer/fusion/rhel72vm01/rhel72vm01.json
Output:		rhel72vm01 output will be in this color.
Output:		
Output:		Warnings for build 'rhel72vm01':
Output:		
Output:		* A checksum type of 'none' was specified. Since ISO files are so big,
Output:		a checksum is highly recommended.
Output:		* A shutdown_command was not specified. Without a shutdown command, Packer
Output:		will forcibly halt the virtual machine, which may result in data loss.
Output:		
Output:		==> rhel72vm01: Downloading or copying ISO
Output:		    rhel72vm01: Downloading or copying: file:///Volumes/MicroSD/ISOs/rhel-server-7.2-x86_64-dvd.iso
Output:		==> rhel72vm01: Creating virtual machine disk
Output:		==> rhel72vm01: Building and writing VMX file
Output:		==> rhel72vm01: Starting HTTP server on port 8888
Output:		==> rhel72vm01: Starting virtual machine...
Output:		==> rhel72vm01: Waiting 10s for boot...
Output:		==> rhel72vm01: Connecting to VM via VNC
Output:		==> rhel72vm01: Typing the boot command over VNC...
Output:		==> rhel72vm01: Waiting for SSH to become available...
Output:		==> rhel72vm01: Connected to SSH!
Output:		==> rhel72vm01: Forcibly halting virtual machine...
Output:		    rhel72vm01: Waiting for VMware to clean up after itself...
Output:		==> rhel72vm01: Deleting unnecessary VMware files...
Output:		    rhel72vm01: Deleting: /export/clients/packer/fusion/rhel72vm01/images/564dd9ff-c1d3-126c-d372-327123decc08.vmem
Output:		    rhel72vm01: Deleting: /export/clients/packer/fusion/rhel72vm01/images/rhel72vm01.plist
Output:		    rhel72vm01: Deleting: /export/clients/packer/fusion/rhel72vm01/images/startMenu.plist
Output:		    rhel72vm01: Deleting: /export/clients/packer/fusion/rhel72vm01/images/vmware.log
Output:		==> rhel72vm01: Compacting the disk image
Output:		==> rhel72vm01: Cleaning VMX prior to finishing up...
Output:		    rhel72vm01: Unmounting floppy from VMX...
Output:		    rhel72vm01: Detaching ISO from CD-ROM device...
Output:		    rhel72vm01: Disabling VNC server...
Output:		Build 'rhel72vm01' finished.
Output:		
Output:		==> Builds finished. The artifacts of successful builds are:
Output:		--> rhel72vm01: VM files in directory: /export/clients/packer/fusion/rhel72vm01/images
```

Import RHEL 7.1 VirtualBox Packer VM image:

```
./modest.rb --action=import --vm=vbox --name=rhel71vb02 --type=packer

Information:	Runing in verbose mode
Information:	Setting client name to: rhel71vb02
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Determining	default host IP
Information:	sudo sh -c 'ifconfig en0 |grep 'inet ' |grep -v inet6 |awk '{print $2}''
Information:	Setting VM type to vbox
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Setting install mode to client
Information:	Importing OVF file for Packer VirtualBox VM rhel71vb02
Executing:	VBoxManage import '/export/clients/packer/vbox/rhel71vb02/images/rhel71vb02.ovf'
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Interpreting /export/clients/packer/vbox/rhel71vb02/images/rhel71vb02.ovf...
OK.
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Output:		Disks:
Output:		  vmdisk1	20971520000	-1	http://www.vmware.com/interfaces/specifications/vmdk.html#streamOptimized	rhel71vb02-disk1.vmdk	-1	-1	
Output:		
Output:		Virtual system 0:
Output:		 0: Suggested OS type: "RedHat_64"
Output:		    (change with "--vsys 0 --ostype <type>"; use "list ostypes" to list all possible values)
Output:		 1: Suggested VM name "rhel71vb02"
Output:		    (change with "--vsys 0 --vmname <name>")
Output:		 2: Number of CPUs: 1
Output:		    (change with "--vsys 0 --cpus <n>")
Output:		 3: Guest memory: 1024 MB
Output:		    (change with "--vsys 0 --memory <MB>")
Output:		 4: Network adapter: orig NAT, config 3, extra slot=0;type=NAT
Output:		 5: IDE controller, type PIIX4
Output:		    (disable with "--vsys 0 --unit 5 --ignore")
Output:		 6: IDE controller, type PIIX4
Output:		    (disable with "--vsys 0 --unit 6 --ignore")
Output:		 7: SCSI controller, type LsiLogic
Output:		    (change with "--vsys 0 --unit 7 --scsitype {BusLogic|LsiLogic}";
Output:		    disable with "--vsys 0 --unit 7 --ignore")
Output:		 8: Hard disk image: source image=rhel71vb02-disk1.vmdk, target path=/Users/spindler/VirtualBox VMs/rhel71vb02/rhel71vb02-disk1.vmdk, controller=7;channel=0
Output:		    (change target path with "--vsys 0 --unit 8 --disk path";
Output:		    disable with "--vsys 0 --unit 8 --ignore")
Output:		Successfully imported the appliance.
```

Build RHEL 7.1 VirtualBox Packer VM:

```
./modest.rb --action build --vm vbox --name rhel71vb02 --verbose

Information:	Setting Install Service to Packer
Information:	Runing in verbose mode
Information:	Setting client name to: rhel71vb02
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Information:	sudo sh -c 'ifconfig en0 |grep 'inet ' |grep -v inet6 |awk '{print $2}''
Information:	Setting VM type to vbox
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Setting install mode to client
Information:    Checking VM rhel71vb02 exists
Information:	VBoxManage list vms |grep -v 'inaccessible'
Information:	VirtualBox VM rhel71vb02 does not exist
Information:	Building Packer Image /export/clients/packer/vbox/rhel71vb02/rhel71vb02.json
Information:	packer build /export/clients/packer/vbox/rhel71vb02/rhel71vb02.json
Output:		rhel71vb02 output will be in this color.
Output:		
Output:		Warnings for build 'rhel71vb02':
Output:		
Output:		* A checksum type of 'none' was specified. Since ISO files are so big,
Output:		a checksum is highly recommended.
Output:		* A shutdown_command was not specified. Without a shutdown command, Packer
Output:		will forcibly halt the virtual machine, which may result in data loss.
Output:		
Output:		==> rhel71vb02: Downloading or copying Guest additions
Output:		    rhel71vb02: Downloading or copying: file:///Applications/VirtualBox.app/Contents/MacOS/VBoxGuestAdditions.iso
Output:		==> rhel71vb02: Downloading or copying ISO
Output:		    rhel71vb02: Downloading or copying: file:///Volumes/VMs/ISOs/rhel-server-7.1-x86_64-dvd.iso
Output:		==> rhel71vb02: Starting HTTP server on port 8788
Output:		==> rhel71vb02: Creating virtual machine...
Output:		==> rhel71vb02: Creating hard drive...
Output:		==> rhel71vb02: Creating forwarded port mapping for SSH (host port 3992)
Output:		==> rhel71vb02: Executing custom VBoxManage commands...
Output:		    rhel71vb02: Executing: modifyvm rhel71vb02 --memory 1024
Output:		    rhel71vb02: Executing: modifyvm rhel71vb02 --cpus 1
Output:		==> rhel71vb02: Starting the virtual machine...
Output:		==> rhel71vb02: Waiting 10s for boot...
Output:		==> rhel71vb02: Typing the boot command...
Output:		==> rhel71vb02: Waiting for SSH to become available...
Output:		==> rhel71vb02: Connected to SSH!
Output:		==> rhel71vb02: Uploading VirtualBox version info (5.0.8)
Output:		==> rhel71vb02: Uploading VirtualBox guest additions ISO...
Output:		==> rhel71vb02: Halting the virtual machine...
Output:		==> rhel71vb02: Preparing to export machine...
Output:		    rhel71vb02: Deleting forwarded port mapping for SSH (host port 3992)
Output:		==> rhel71vb02: Exporting virtual machine...
Output:		    rhel71vb02: Executing: export rhel71vb02 --output /export/clients/packer/vbox/rhel71vb02/images/rhel71vb02.ovf
Output:		==> rhel71vb02: Unregistering and deleting virtual machine...
Output:		Build 'rhel71vb02' finished.
Output:		
Output:		==> Builds finished. The artifacts of successful builds are:
Output:		--> rhel71vb02: VM files in directory: /export/clients/packer/vbox/rhel71vb02/images
```

Delete a Windows 2008 R2 VMware Fusion Packer VM configuration:

```
./modest.rb --action=delete --name=win2k8r2vm01 --vm=fusion --type=packer --verbose

Information:	Setting service name to _
Information:	Setting OS name to 
Information:	Setting install service to: _
Information:	Runing in verbose mode
Setting:	Client name to: win2k8r2vm01
Information:	Setting Operating System version to: 
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Output:			inet 192.168.1.169 netmask 0xffffff00 broadcast 192.168.1.255
Information:	Setting architecture to: i386
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting install mode to client
Information:	Deleting Packer Image for win2k8r2vm01
Information:	Deleting file /export/clients/packer/fusion/win2k8r2vm01/win2k8r2vm01.json
Information:	Deleting directory /export/clients/packer/fusion/win2k8r2vm01/images
```

Create a Windows 2008 R2 VMware Fusion Packer VM configuration:

```
./modest.rb --action create --name win2k8r2vm01 --mac 00:50:56:34:4E:7B --ip 192.168.2.102 --type packer --os win --vm fusion --file /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso --verbose --defaults

/Users/spindler/Code/mode/methods/pk_client.rb:476: warning: duplicated key at line 480 ignored: :ssh_wait_timeout
Information:	Processing: /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo sh -c 'sudo mount -t cd9660 -o ro /dev/disk4 /cdrom'
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo sh -c 'sudo hdiutil detach /dev/disk4'
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk4 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	sudo sh -c 'wiminfo "/cdrom/sources/install.wim" 1| grep ^Description'
Output:		Description:            Windows Server 2008 R2 SERVERSTANDARD
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	sudo sh -c 'wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture'
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo sh -c 'sudo hdiutil detach /dev/disk4'
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Information:	Setting service name to windows_2008_r2_standard
Information:	Setting OS name to windows
Information:	Runing in verbose mode
Information:	Answering yes to all questions (accepting defaults)
Setting:	Client name to: win2k8r2vm01
Information:	Setting client IP address is 192.168.2.102
Information:	Setting client MAC address to: 00:50:56:34:4E:7B
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Output:			inet 192.168.1.169 netmask 0xffffff00 broadcast 192.168.1.255
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Processing: /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk4 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo hdiutil detach /dev/disk4
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk4 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2008 R2 SERVERSTANDARD
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo hdiutil detach /dev/disk4
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Information:	Setting service name to windows_2008_r2_standard
Information:	Setting OS name to windows
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en0
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en0
Information:	Checking vmnet interfaces are plumbed
Executing:	ifconfig -a |grep vmnet
Output:		vmnet1: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Output:		vmnet8: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Information:	Checking vmnet interface address
Executing:	ifconfig vmnet1 |grep inet
Output:			inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:		1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en0'"
Output:		pass quick on en0 proto udp from any to any port = 53 keep state
Output:		pass quick on en0 proto tcp from any to any port = 53 flags S/SA keep state
Information:	Enabling forwarding between en0 and vmnet1
Enabling:	Packet filtering
Executing:	sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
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
Information:	Checking vmnet1 is configured
Executing:	ifconfig vmnet1 |grep inet
Output:			inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Warning:	Service windows_2008_r2_standard does not exist
Information:	VMware Fusion VM win2k8r2vm01 does not exist
Information:	Processing: /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk4 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo hdiutil detach /dev/disk4
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk4 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2008 R2 SERVERSTANDARD
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo hdiutil detach /dev/disk4
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Information:	Setting service name to windows_2008_r2_standard
Information:	Setting OS name to windows
Removing:	File /export/clients/packer/fusion/win2k8r2vm01/Autounattend.xml
Executing:	rm /export/clients/packer/fusion/win2k8r2vm01/Autounattend.xml
Information:	Processing value for install_label
Information:	Setting parameter install_label to Windows Server 2008 R2 SERVERSTANDARD
Information:	Processing value for cpu_arch
Information:	Setting parameter cpu_arch to amd64
Information:	Processing value for boot_disk_size
Information:	Setting parameter boot_disk_size to 500
Information:	Processing value for language
Information:	Setting parameter language to en-US
Information:	Processing value for locale
Information:	Setting parameter locale to en-US
Information:	Processing value for organisation
Information:	Setting parameter organisation to Multi OS Deployment Server
Information:	Processing value for timezone
Information:	Setting parameter timezone to Eastern Standard Time
Information:	Processing value for admin_username
Information:	Setting parameter admin_username to administrator
Information:	Processing value for admin_fullname
Information:	Setting parameter admin_fullname to Sys Admin
Information:	Processing value for admin_password
Information:	Setting parameter admin_password to YYYY
Information:	Processing value for license_key
Information:	Setting parameter license_key to 
Information:	Setting parameter license_key to 
Information:	Processing value for ip_address
Information:	Setting parameter ip_address to 192.168.2.102
Information:	Processing value for gateway_address
Information:	Setting parameter gateway_address to 192.168.2.254
Information:	Processing value for network_cidr
Information:	Setting parameter network_cidr to /24
Information:	Processing value for nameserver_ip
Information:	Setting parameter nameserver_ip to 8.8.8.8
Information:	Processing value for search_domain
Information:	Setting parameter search_domain to lab.net
Information:	Processing value for install_shell
Information:	Setting parameter install_shell to winrm
Information:	Validating Windows configuration for win2k8r2vm01
Executing:	xmllint /export/clients/packer/fusion/win2k8r2vm01/Autounattend.xml
Output:		<?xml version="1.0" encoding="UTF-8"?>
Output:		<unattend xmlns="urn:schemas-microsoft-com:unattend">
Output:		  <servicing/>
Output:		  <settings pass="windowsPE">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DiskConfiguration>
Output:		        <Disk wcm:action="add">
Output:		          <CreatePartitions>
Output:		            <CreatePartition wcm:action="add">
Output:		              <Order>1</Order>
Output:		              <Type>Primary</Type>
Output:		              <Extend>true</Extend>
Output:		            </CreatePartition>
Output:		          </CreatePartitions>
Output:		          <ModifyPartitions>
Output:		            <ModifyPartition wcm:action="add">
Output:		              <Active>false</Active>
Output:		              <Format>NTFS</Format>
Output:		              <Letter>C</Letter>
Output:		              <Order>1</Order>
Output:		              <PartitionID>1</PartitionID>
Output:		              <Label>Windows</Label>
Output:		            </ModifyPartition>
Output:		          </ModifyPartitions>
Output:		          <DiskID>0</DiskID>
Output:		          <WillWipeDisk>true</WillWipeDisk>
Output:		        </Disk>
Output:		        <WillShowUI>OnError</WillShowUI>
Output:		      </DiskConfiguration>
Output:		      <UserData>
Output:		        <AcceptEula>true</AcceptEula>
Output:		        <FullName>Sys Admin</FullName>
Output:		        <Organization>Multi OS Deployment Server</Organization>
Output:		        <ProductKey>
Output:		          <Key/>
Output:		          <WillShowUI>Never</WillShowUI>
Output:		        </ProductKey>
Output:		      </UserData>
Output:		      <ImageInstall>
Output:		        <OSImage>
Output:		          <InstallTo>
Output:		            <DiskID>0</DiskID>
Output:		            <PartitionID>1</PartitionID>
Output:		          </InstallTo>
Output:		          <WillShowUI>OnError</WillShowUI>
Output:		          <InstallToAvailablePartition>false</InstallToAvailablePartition>
Output:		          <InstallFrom>
Output:		            <MetaData wcm:action="add">
Output:		              <Key>/IMAGE/NAME</Key>
Output:		              <Value>Windows Server 2008 R2 SERVERSTANDARD</Value>
Output:		            </MetaData>
Output:		          </InstallFrom>
Output:		        </OSImage>
Output:		      </ImageInstall>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-International-Core-WinPE" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <SetupUILanguage>
Output:		        <UILanguage>en-US</UILanguage>
Output:		      </SetupUILanguage>
Output:		      <InputLocale>en-US</InputLocale>
Output:		      <SystemLocale>en-US</SystemLocale>
Output:		      <UILanguage>en-US</UILanguage>
Output:		      <UILanguageFallback>en-US</UILanguageFallback>
Output:		      <UserLocale>en-US</UserLocale>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="offlineServicing">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-LUA-Settings" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <EnableLUA>false</EnableLUA>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="oobeSystem">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <UserAccounts>
Output:		        <AdministratorPassword>
Output:		          <Value>administrator</Value>
Output:		          <PlainText>true</PlainText>
Output:		        </AdministratorPassword>
Output:		        <LocalAccounts>
Output:		          <LocalAccount wcm:action="add">
Output:		            <Password>
Output:		              <Value>YYYY</Value>
Output:		              <PlainText>true</PlainText>
Output:		            </Password>
Output:		            <DisplayName>Sys Admin</DisplayName>
Output:		            <Description>Sys Admin User</Description>
Output:		            <Group>administrators</Group>
Output:		            <Name>administrator</Name>
Output:		          </LocalAccount>
Output:		        </LocalAccounts>
Output:		      </UserAccounts>
Output:		      <OOBE>
Output:		        <HideEULAPage>true</HideEULAPage>
Output:		        <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
Output:		        <NetworkLocation>Home</NetworkLocation>
Output:		      </OOBE>
Output:		      <AutoLogon>
Output:		        <Password>
Output:		          <Value>YYYY</Value>
Output:		          <PlainText>true</PlainText>
Output:		        </Password>
Output:		        <Username>administrator</Username>
Output:		        <Enabled>true</Enabled>
Output:		      </AutoLogon>
Output:		      <FirstLogonCommands>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c powershell -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force"</CommandLine>
Output:		          <Description>Set Execution Policy 64 Bit</Description>
Output:		          <Order>1</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>C:WindowsSysWOW64
Output:		d.exe /c powershell -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force"</CommandLine>
Output:		          <Description>Set Execution Policy 32 Bit</Description>
Output:		          <Order>2</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall set rule group="remote administration" new enable=yes</CommandLine>
Output:		          <Description>Win RM adv firewall enable</Description>
Output:		          <Order>3</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall add rule name="WinRM-HTTP" dir=in localport=5985 protocol=TCP action=allow</CommandLine>
Output:		          <Description>Allow WinRM HTTP</Description>
Output:		          <Order>4</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall add rule name="WinRM-HTTPS" dir=in localport=5986 protocol=TCP action=allow</CommandLine>
Output:		          <Description>Allow WinRM HTTP</Description>
Output:		          <Order>5</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm quickconfig -q</CommandLine>
Output:		          <Description>winrm quickconfig -q</Description>
Output:		          <Order>6</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm quickconfig -transport:http</CommandLine>
Output:		          <Description>winrm quickconfig -transport:http</Description>
Output:		          <Order>7</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config @{MaxTimeoutms="1800000"}</CommandLine>
Output:		          <Description>Win RM MaxTimoutms</Description>
Output:		          <Order>8</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/winrs '@{MaxMemoryPerShellMB="0"}'</CommandLine>
Output:		          <Description>Win RM MaxMemoryPerShellMB</Description>
Output:		          <Order>9</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/winrs '@{MaxProcessesPerShell="0"}'</CommandLine>
Output:		          <Description>Win RM MaxProcessesPerShell</Description>
Output:		          <Order>10</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/service @{AllowUnencrypted="true"}</CommandLine>
Output:		          <Description>Win RM AllowUnencrypted</Description>
Output:		          <Order>11</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/service/auth @{Basic="true"}</CommandLine>
Output:		          <Description>Win RM auth Basic</Description>
Output:		          <Order>12</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/client/auth @{Basic="true"}</CommandLine>
Output:		          <Description>Win RM client auth Basic</Description>
Output:		          <Order>13</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/listener?Address=*+Transport=HTTP @{Port="5985"}</CommandLine>
Output:		          <Description>Win RM listener Address/Port</Description>
Output:		          <Order>14</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net stop winrm</CommandLine>
Output:		          <Description>Stop Win RM Service</Description>
Output:		          <Order>15</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c sc config winrm start= auto</CommandLine>
Output:		          <Description>Win RM Autostart</Description>
Output:		          <Order>16</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net start winrm</CommandLine>
Output:		          <Description>Start Win RM Service</Description>
Output:		          <Order>17</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v HideFileExt /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Show file extensions in Explorer</Description>
Output:		          <Order>18</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\Console /v QuickEdit /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Enable QuickEdit mode</Description>
Output:		          <Order>19</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v Start_ShowRun /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Show Run command in Start Menu</Description>
Output:		          <Order>20</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v StartMenuAdminTools /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Show Administrative Tools in Start Menu</Description>
Output:		          <Order>21</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Power\ /v HibernateFileSizePercent /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Zero Hibernation File</Description>
Output:		          <Order>22</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Power\ /v HibernateEnabled /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Zero Hibernation File</Description>
Output:		          <Order>23</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net user administrator YYYY</CommandLine>
Output:		          <Description>Set administrator password</Description>
Output:		          <Order>24</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c wmic useraccount where "name='administrator'" set PasswordExpires=FALSE</CommandLine>
Output:		          <Description>Disable password expiration for administrator user</Description>
Output:		          <Order>25</Order>
Output:		        </SynchronousCommand>
Output:		      </FirstLogonCommands>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="specialize">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-TCPIP" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <Interfaces>
Output:		        <Interface wcm:action="add">
Output:		          <Ipv4Settings>
Output:		            <DhcpEnabled>false</DhcpEnabled>
Output:		          </Ipv4Settings>
Output:		          <Identifier>Local Area Connection</Identifier>
Output:		          <UnicastIpAddresses>
Output:		            <IpAddress wcm:action="add" wcm:keyValue="1">192.168.2.102/24</IpAddress>
Output:		          </UnicastIpAddresses>
Output:		          <Routes>
Output:		            <Route wcm:action="add">
Output:		              <Identifier>0</Identifier>
Output:		              <Prefix>0.0.0.0/0</Prefix>
Output:		              <Metric>20</Metric>
Output:		              <NextHopAddress>192.168.2.254</NextHopAddress>
Output:		            </Route>
Output:		          </Routes>
Output:		        </Interface>
Output:		      </Interfaces>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-DNS-Client" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <Interfaces>
Output:		        <Interface wcm:action="add">
Output:		          <DNSServerSearchOrder>
Output:		            <IpAddress wcm:action="add" wcm:keyValue="1">8.8.8.8</IpAddress>
Output:		          </DNSServerSearchOrder>
Output:		          <Identifier>Local Area Connection</Identifier>
Output:		          <EnableAdapterDomainNameRegistration>false</EnableAdapterDomainNameRegistration>
Output:		          <DNSDomain>lab.net</DNSDomain>
Output:		          <DisableDynamicUpdate>false</DisableDynamicUpdate>
Output:		        </Interface>
Output:		      </Interfaces>
Output:		      <UseDomainNameDevolution>false</UseDomainNameDevolution>
Output:		      <DNSDomain>lab.net</DNSDomain>
Output:		    </component>
Output:		    <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <OEMInformation>
Output:		        <HelpCustomized>false</HelpCustomized>
Output:		      </OEMInformation>
Output:		      <ComputerName>win2k8r2vm01</ComputerName>
Output:		      <TimeZone>Eastern Standard Time</TimeZone>
Output:		      <RegisteredOwner/>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-ServerManager-SvrMgrNc" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DoNotOpenServerManagerAtLogon>true</DoNotOpenServerManagerAtLogon>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-IE-ESC" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <IEHardenAdmin>false</IEHardenAdmin>
Output:		      <IEHardenUser>false</IEHardenUser>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-OutOfBoxExperience" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DoNotOpenInitialConfigurationTasksAtLogon>true</DoNotOpenInitialConfigurationTasksAtLogon>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Security-SPP-UX" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <SkipAutoActivation>true</SkipAutoActivation>
Output:		    </component>
Output:		  </settings>
Output:		  <cpi:offlineImage xmlns:cpi="urn:schemas-microsoft-com:cpi" cpi:source="catalog:d:/sources/install_windows server 2008 r2 serverstandard.clg"/>
Output:		</unattend>
Information:	Checking Bridged interfaces
Executing:	VBoxManage list bridgedifs
Output:		Name:            en0: Wi-Fi (AirPort)
Output:		GUID:            00306e65-0000-4000-8000-b8e85634d430
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.1.169
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: b8:e8:56:34:d4:30
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en0
Output:		
Output:		Name:            en1: Thunderbolt 1
Output:		GUID:            00316e65-0000-4000-8000-72000075a8a0
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 72:00:00:75:a8:a0
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en1
Output:		
Output:		Name:            en2: Thunderbolt 2
Output:		GUID:            00326e65-0000-4000-8000-72000075a8a1
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 72:00:00:75:a8:a1
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en2
Output:		
Output:		Name:            p2p0
Output:		GUID:            30703270-0000-4000-8000-0ae85634d430
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 0a:e8:56:34:d4:30
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-p2p0
Output:		
Output:		Name:            awdl0
Output:		GUID:            6c647761-0030-4000-8000-5e43dc4d468c
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 5e:43:dc:4d:46:8c
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-awdl0
Output:		
Output:		Name:            bridge0
Output:		GUID:            64697262-6567-4030-8000-bae856437d00
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: ba:e8:56:43:7d:00
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-bridge0
Output:		
Output:		Name:            vmnet1
Output:		GUID:            656e6d76-3174-4000-8000-005056c00001
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.2.254
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:01
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet1
Output:		
Output:		Name:            vmnet8
Output:		GUID:            656e6d76-3874-4000-8000-005056c00008
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.39.1
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:08
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet8
Output:		
Output:		Name:            gpd0
Output:		GUID:            30647067-0000-4000-8000-025041000101
Output:		DHCP:            Disabled
Output:		IPAddress:       10.203.208.238
Output:		NetworkMask:     255.255.255.255
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 02:50:41:00:01:01
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-gpd0
Information:	Checking VirtualBox hostonly network exists
Executing:	VBoxManage list hostonlyifs |grep '^Name' |awk '{print $2}' |head -1
Output:		vboxnet0
Information:	Checking VirtualBox hostonly network vboxnet0 has address 192.168.2.254
Executing:	VBoxManage list hostonlyifs |grep 'IPAddress' |awk '{print $2}' |head -1
Output:		192.168.2.254
Information:	Checking VirtualBox DHCP Server is Disabled
Executing:	VBoxManage list dhcpservers
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en0
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:		1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en0'"
Output:		pass quick on en0 proto udp from any to any port = 53 keep state
Output:		pass quick on en0 proto tcp from any to any port = 53 flags S/SA keep state
Information:	Enabling forwarding between en0 and vboxnet0
Enabling:	Packet filtering
Executing:	sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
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
Information:	Processing: /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk4 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo hdiutil detach /dev/disk4
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk4 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2008 R2 SERVERSTANDARD
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk4
Executing:	sudo hdiutil detach /dev/disk4
Output:		"disk4" unmounted.
Output:		"disk4" ejected.
Information:	Setting service name to windows_2008_r2_standard
Information:	Setting OS name to windows

{
  "variables": {
    "hostname": "win2k8r2vm01"
  },
  "builders": [
    {
      "name": "win2k8r2vm01",
      "vm_name": "win2k8r2vm01",
      "type": "vmware-iso",
      "guest_os_type": "windows7srv-64",
      "output_directory": "/export/clients/packer/fusion/win2k8r2vm01/images",
      "disk_size": "20000",
      "iso_url": "file:///export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso",
      "communicator": "winrm",
      "floppy_files": [
        "/export/clients/packer/fusion/win2k8r2vm01/Autounattend.xml",
        "/export/clients/packer/fusion/win2k8r2vm01/winrm.ps1",
        "/export/clients/packer/fusion/win2k8r2vm01/openssh.ps1"
      ],
      "ssh_host": "192.168.2.102",
      "ssh_username": "administrator",
      "ssh_password": "YYYY",
      "ssh_wait_timeout": "20m",
      "winrm_host": "192.168.2.102",
      "winrm_username": "administrator",
      "winrm_password": "YYYY",
      "winrm_timeout": "20m",
      "winrm_use_ssl": false,
      "winrm_insecure": true,
      "winrm_port": "5985",
      "shutdown_command": "shutdown /s /t 1 /c \"Packer Shutdown\" /f /d p:4:1",
      "iso_checksum": "",
      "iso_checksum_type": "none",
      "http_directory": "/export/clients/packer",
      "http_port_min": "8888",
      "http_port_max": "8888",
      "boot_command": null,
      "vmx_data": {
        "memsize": "1024",
        "numvcpus": "1",
        "vhv.enable": "TRUE",
        "ethernet0.present": "TRUE",
        "ethernet0.connectionType": "hostonly",
        "ethernet0.virtualDev": "e1000",
        "ethernet0.addressType": "static",
        "ethernet0.address": "00:50:56:34:4E:7B"
      }
    }
  ]
}
```

Build a Windows 2008 R2 VMware Fusion Packer VM:

```
./modest.rb --action build --name win2k8r2vm01 --vm fusion --verbose

Information:	Setting Install Service to Packer
Information:	Setting service name to _
Information:	Setting OS name to 
Information:	Setting install service to: _
Information:	Runing in verbose mode
Setting:	Client name to: win2k8r2vm01
Information:	Setting Operating System version to: 
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Output:			inet 192.168.1.169 netmask 0xffffff00 broadcast 192.168.1.255
Information:	Setting architecture to: i386
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting install mode to client
Information:	VMware Fusion VM win2k8r2vm01 does not exist
Information:	Building Packer Image /export/clients/packer/fusion/win2k8r2vm01/win2k8r2vm01.json
Executing:	packer build /export/clients/packer/fusion/win2k8r2vm01/win2k8r2vm01.json
Output:		win2k8r2vm01 output will be in this color.
Output:		
Output:		Warnings for build 'win2k8r2vm01':
Output:		
Output:		* A checksum type of 'none' was specified. Since ISO files are so big,
Output:		a checksum is highly recommended.
Output:		
Output:		==> win2k8r2vm01: Downloading or copying ISO
Output:		    win2k8r2vm01: Downloading or copying: file:///Volumes/MicroSD/ISOs/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso
Output:		==> win2k8r2vm01: Creating floppy disk...
Output:		    win2k8r2vm01: Copying: /export/clients/packer/fusion/win2k8r2vm01/Autounattend.xml
Output:		    win2k8r2vm01: Copying: /export/clients/packer/fusion/win2k8r2vm01/winrm.ps1
Output:		    win2k8r2vm01: Copying: /export/clients/packer/fusion/win2k8r2vm01/openssh.ps1
Output:		==> win2k8r2vm01: Creating virtual machine disk
Output:		==> win2k8r2vm01: Building and writing VMX file
Output:		==> win2k8r2vm01: Starting HTTP server on port 8888
Output:		==> win2k8r2vm01: Starting virtual machine...
Output:		==> win2k8r2vm01: Waiting 10s for boot...
Output:		==> win2k8r2vm01: Connecting to VM via VNC
Output:		==> win2k8r2vm01: Typing the boot command over VNC...
Output:		==> win2k8r2vm01: Waiting for WinRM to become available...
Output:		==> win2k8r2vm01: Connected to WinRM!
Output:		==> win2k8r2vm01: Gracefully halting virtual machine...
Output:		    win2k8r2vm01: Waiting for VMware to clean up after itself...
Output:		==> win2k8r2vm01: Deleting unnecessary VMware files...
Output:		    win2k8r2vm01: Deleting: /export/clients/packer/fusion/win2k8r2vm01/images/564d99b0-94af-35b4-c0d2-9e8da4ed28f2.vmem
Output:		    win2k8r2vm01: Deleting: /export/clients/packer/fusion/win2k8r2vm01/images/startMenu.plist
Output:		    win2k8r2vm01: Deleting: /export/clients/packer/fusion/win2k8r2vm01/images/vmware.log
Output:		    win2k8r2vm01: Deleting: /export/clients/packer/fusion/win2k8r2vm01/images/win2k8r2vm01.plist
Output:		==> win2k8r2vm01: Compacting the disk image
Output:		==> win2k8r2vm01: Cleaning VMX prior to finishing up...
Output:		    win2k8r2vm01: Unmounting floppy from VMX...
Output:		    win2k8r2vm01: Detaching ISO from CD-ROM device...
Output:		    win2k8r2vm01: Disabling VNC server...
Output:		Build 'win2k8r2vm01' finished.
Output:		
Output:		==> Builds finished. The artifacts of successful builds are:
Output:		--> win2k8r2vm01: VM files in directory: /export/clients/packer/fusion/win2k8r2vm01/images
```

Creare a Windows 2012 R2 VMware Fusion Packer VM configuration:

```
./modest.rb --action=create --name=win2k12r2vm01 --mac=00:50:56:34:4E:7C --ip=192.168.2.103 --type=packer --os-type=win --vm=fusion --file=/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso --verbose --defaults

Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo sh -c 'sudo mount -t cd9660 -o ro /dev/disk3 /cdrom'
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo sh -c 'sudo hdiutil detach /dev/disk3'
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	sudo sh -c 'wiminfo "/cdrom/sources/install.wim" 1| grep ^Description'
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	sudo sh -c 'wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture'
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo sh -c 'sudo hdiutil detach /dev/disk3'
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows
Information:	Runing in verbose mode
Information:	Answering yes to all questions (accepting defaults)
Setting:	Client name to: win2k12r2vm01
Information:	Setting client IP address is 192.168.2.103
Information:	Setting client MAC address to: 00:50:56:34:4E:7C
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Output:			inet 192.168.1.76 netmask 0xffffff00 broadcast 192.168.1.255
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting model to: 
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk3 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en0
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en0
Information:	Checking vmnet interfaces are plumbed
Executing:	ifconfig -a |grep vmnet
Output:		vmnet1: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Output:		vmnet8: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
Information:	Checking vmnet interface address
Executing:	ifconfig vmnet1 |grep inet
Output:			inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:		1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en0'"
Information:	Enabling forwarding between en0 and vmnet1
Enabling:	Packet filtering
Executing:	sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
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
Information:	Checking vmnet1 is configured
Executing:	ifconfig vmnet1 |grep inet
Output:			inet 192.168.2.254 netmask 0xffffff00 broadcast 192.168.2.255
Warning:	Service windows_2012_r2_standardcore does not exist
Information:	VMware Fusion VM win2k12r2vm01 does not exist
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk3 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows
Removing:	File /export/clients/packer/fusion/win2k12r2vm01/Autounattend.xml
Executing:	rm /export/clients/packer/fusion/win2k12r2vm01/Autounattend.xml
Information:	Processing value for install_label
Information:	Setting parameter install_label to Windows Server 2012 R2 SERVERSTANDARD
Information:	Processing value for cpu_arch
Information:	Setting parameter cpu_arch to amd64
Information:	Processing value for boot_disk_size
Information:	Setting parameter boot_disk_size to 350
Information:	Processing value for language
Information:	Setting parameter language to en-US
Information:	Processing value for locale
Information:	Setting parameter locale to en-US
Information:	Processing value for organisation
Information:	Setting parameter organisation to Multi OS Deployment Server
Information:	Processing value for timezone
Information:	Setting parameter timezone to Eastern Standard Time
Information:	Processing value for admin_username
Information:	Setting parameter admin_username to administrator
Information:	Processing value for admin_fullname
Information:	Setting parameter admin_fullname to Sys Admin
Information:	Processing value for admin_password
Information:	Setting parameter admin_password to YYYY
Information:	Processing value for license_key
Information:	Setting parameter license_key to 
Information:	Setting parameter license_key to 
Information:	Processing value for ip_address
Information:	Setting parameter ip_address to 192.168.2.103
Information:	Processing value for gateway_address
Information:	Setting parameter gateway_address to 192.168.2.254
Information:	Processing value for network_cidr
Information:	Setting parameter network_cidr to /24
Information:	Processing value for nameserver_ip
Information:	Setting parameter nameserver_ip to 8.8.8.8
Information:	Processing value for search_domain
Information:	Setting parameter search_domain to lab.net
Information:	Processing value for install_shell
Information:	Setting parameter install_shell to winrm
Information:	Validating Windows configuration for win2k12r2vm01
Executing:	xmllint /export/clients/packer/fusion/win2k12r2vm01/Autounattend.xml
Output:		<?xml version="1.0" encoding="UTF-8"?>
Output:		<unattend xmlns="urn:schemas-microsoft-com:unattend">
Output:		  <settings pass="windowsPE">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-International-Core-WinPE" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <SetupUILanguage>
Output:		        <UILanguage>en-US</UILanguage>
Output:		      </SetupUILanguage>
Output:		      <InputLocale>en-US</InputLocale>
Output:		      <SystemLocale>en-US</SystemLocale>
Output:		      <UILanguage>en-US</UILanguage>
Output:		      <UILanguageFallback>en-US</UILanguageFallback>
Output:		      <UserLocale>en-US</UserLocale>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DiskConfiguration>
Output:		        <Disk wcm:action="add">
Output:		          <CreatePartitions>
Output:		            <CreatePartition wcm:action="add">
Output:		              <Type>Primary</Type>
Output:		              <Order>1</Order>
Output:		              <Size>350</Size>
Output:		            </CreatePartition>
Output:		            <CreatePartition wcm:action="add">
Output:		              <Order>2</Order>
Output:		              <Type>Primary</Type>
Output:		              <Extend>true</Extend>
Output:		            </CreatePartition>
Output:		          </CreatePartitions>
Output:		          <ModifyPartitions>
Output:		            <ModifyPartition wcm:action="add">
Output:		              <Active>true</Active>
Output:		              <Format>NTFS</Format>
Output:		              <Label>boot</Label>
Output:		              <Order>1</Order>
Output:		              <PartitionID>1</PartitionID>
Output:		            </ModifyPartition>
Output:		            <ModifyPartition wcm:action="add">
Output:		              <Format>NTFS</Format>
Output:		              <Label>Windows</Label>
Output:		              <Letter>C</Letter>
Output:		              <Order>2</Order>
Output:		              <PartitionID>2</PartitionID>
Output:		            </ModifyPartition>
Output:		          </ModifyPartitions>
Output:		          <DiskID>0</DiskID>
Output:		          <WillWipeDisk>true</WillWipeDisk>
Output:		        </Disk>
Output:		      </DiskConfiguration>
Output:		      <ImageInstall>
Output:		        <OSImage>
Output:		          <InstallFrom>
Output:		            <MetaData wcm:action="add">
Output:		              <Key>/IMAGE/NAME</Key>
Output:		              <Value>Windows Server 2012 R2 SERVERSTANDARD</Value>
Output:		            </MetaData>
Output:		          </InstallFrom>
Output:		          <InstallTo>
Output:		            <DiskID>0</DiskID>
Output:		            <PartitionID>2</PartitionID>
Output:		          </InstallTo>
Output:		        </OSImage>
Output:		      </ImageInstall>
Output:		      <UserData>
Output:		        <ProductKey>
Output:		          <Key>D2N9P-3P6X9-2R39C-7RTCD-MDVJX</Key>
Output:		          <WillShowUI>Never</WillShowUI>
Output:		        </ProductKey>
Output:		        <AcceptEula>true</AcceptEula>
Output:		        <FullName>Sys Admin</FullName>
Output:		        <Organization>Multi OS Deployment Server</Organization>
Output:		      </UserData>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="specialize">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-TCPIP" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <Interfaces>
Output:		        <Interface wcm:action="add">
Output:		          <Ipv4Settings>
Output:		            <DhcpEnabled>false</DhcpEnabled>
Output:		          </Ipv4Settings>
Output:		          <Identifier>Ethernet0</Identifier>
Output:		          <UnicastIpAddresses>
Output:		            <IpAddress wcm:action="add" wcm:keyValue="1">192.168.2.103/24</IpAddress>
Output:		          </UnicastIpAddresses>
Output:		          <Routes>
Output:		            <Route wcm:action="add">
Output:		              <Identifier>0</Identifier>
Output:		              <Prefix>0.0.0.0/0</Prefix>
Output:		              <Metric>20</Metric>
Output:		              <NextHopAddress>192.168.2.254</NextHopAddress>
Output:		            </Route>
Output:		          </Routes>
Output:		        </Interface>
Output:		      </Interfaces>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-DNS-Client" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <Interfaces>
Output:		        <Interface wcm:action="add">
Output:		          <DNSServerSearchOrder>
Output:		            <IpAddress wcm:action="add" wcm:keyValue="1">8.8.8.8</IpAddress>
Output:		          </DNSServerSearchOrder>
Output:		          <Identifier>Ethernet0</Identifier>
Output:		          <EnableAdapterDomainNameRegistration>false</EnableAdapterDomainNameRegistration>
Output:		          <DNSDomain>lab.net</DNSDomain>
Output:		          <DisableDynamicUpdate>false</DisableDynamicUpdate>
Output:		        </Interface>
Output:		      </Interfaces>
Output:		      <UseDomainNameDevolution>false</UseDomainNameDevolution>
Output:		      <DNSDomain>lab.net</DNSDomain>
Output:		    </component>
Output:		    <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <OEMInformation>
Output:		        <HelpCustomized>false</HelpCustomized>
Output:		      </OEMInformation>
Output:		      <ComputerName>win2k12r2vm01</ComputerName>
Output:		      <TimeZone>Eastern Standard Time</TimeZone>
Output:		      <RegisteredOwner/>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-ServerManager-SvrMgrNc" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DoNotOpenServerManagerAtLogon>true</DoNotOpenServerManagerAtLogon>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-IE-ESC" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <IEHardenAdmin>false</IEHardenAdmin>
Output:		      <IEHardenUser>false</IEHardenUser>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-OutOfBoxExperience" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <DoNotOpenInitialConfigurationTasksAtLogon>true</DoNotOpenInitialConfigurationTasksAtLogon>
Output:		    </component>
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Security-SPP-UX" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <SkipAutoActivation>true</SkipAutoActivation>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="oobeSystem">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <UserAccounts>
Output:		        <AdministratorPassword>
Output:		          <Value>administrator</Value>
Output:		          <PlainText>true</PlainText>
Output:		        </AdministratorPassword>
Output:		        <LocalAccounts>
Output:		          <LocalAccount wcm:action="add">
Output:		            <Password>
Output:		              <Value>YYYY</Value>
Output:		              <PlainText>true</PlainText>
Output:		            </Password>
Output:		            <DisplayName>Sys Admin</DisplayName>
Output:		            <Description>Sys Admin User</Description>
Output:		            <Group>administrators</Group>
Output:		            <Name>administrator</Name>
Output:		          </LocalAccount>
Output:		        </LocalAccounts>
Output:		      </UserAccounts>
Output:		      <OOBE>
Output:		        <HideEULAPage>true</HideEULAPage>
Output:		        <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
Output:		        <NetworkLocation>Home</NetworkLocation>
Output:		      </OOBE>
Output:		      <AutoLogon>
Output:		        <Password>
Output:		          <Value>YYYY</Value>
Output:		          <PlainText>true</PlainText>
Output:		        </Password>
Output:		        <Username>administrator</Username>
Output:		        <Enabled>true</Enabled>
Output:		      </AutoLogon>
Output:		      <FirstLogonCommands>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c powershell -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force"</CommandLine>
Output:		          <Description>Set Execution Policy 64 Bit</Description>
Output:		          <Order>1</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>C:\Windows\SysWOW64\cmd.exe /c powershell -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force"</CommandLine>
Output:		          <Description>Set Execution Policy 32 Bit</Description>
Output:		          <Order>2</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm quickconfig -q</CommandLine>
Output:		          <Description>winrm quickconfig -q</Description>
Output:		          <Order>3</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm quickconfig -transport:http</CommandLine>
Output:		          <Description>winrm quickconfig -transport:http</Description>
Output:		          <Order>4</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config @{MaxTimeoutms="1800000"}</CommandLine>
Output:		          <Description>Win RM MaxTimoutms</Description>
Output:		          <Order>5</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/winrs '@{MaxMemoryPerShellMB="800"}'</CommandLine>
Output:		          <Description>Win RM MaxMemoryPerShellMB</Description>
Output:		          <Order>6</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/service @{AllowUnencrypted="true"}</CommandLine>
Output:		          <Description>Win RM AllowUnencrypted</Description>
Output:		          <Order>7</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/service/auth @{Basic="true"}</CommandLine>
Output:		          <Description>Win RM auth Basic</Description>
Output:		          <Order>8</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/client/auth @{Basic="true"}</CommandLine>
Output:		          <Description>Win RM client auth Basic</Description>
Output:		          <Order>9</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c winrm set winrm/config/listener?Address=*+Transport=HTTP @{Port="5985"}</CommandLine>
Output:		          <Description>Win RM listener Address/Port</Description>
Output:		          <Order>10</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall set rule group="remote administration" new enable=yes</CommandLine>
Output:		          <Description>Win RM adv firewall enable</Description>
Output:		          <Order>11</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c netsh advfirewall firewall add rule name="WinRM-HTTP" dir=in localport=5985 protocol=TCP action=allow</CommandLine>
Output:		          <Description>Allow WinRM HTTP</Description>
Output:		          <Order>12</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net stop winrm</CommandLine>
Output:		          <Description>Stop Win RM Service</Description>
Output:		          <Order>13</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c sc config winrm start= auto</CommandLine>
Output:		          <Description>Win RM Autostart</Description>
Output:		          <Order>14</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net start winrm</CommandLine>
Output:		          <Description>Start Win RM Service</Description>
Output:		          <Order>15</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v HideFileExt /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Show file extensions in Explorer</Description>
Output:		          <Order>16</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\Console /v QuickEdit /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Enable QuickEdit mode</Description>
Output:		          <Order>17</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v Start_ShowRun /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Show Run command in Start Menu</Description>
Output:		          <Order>18</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\ /v StartMenuAdminTools /t REG_DWORD /d 1 /f</CommandLine>
Output:		          <Description>Show Administrative Tools in Start Menu</Description>
Output:		          <Order>19</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Power\ /v HibernateFileSizePercent /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Zero Hibernation File</Description>
Output:		          <Order>20</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>%SystemRoot%\System32\reg.exe ADD HKLM\SYSTEM\CurrentControlSet\Control\Power\ /v HibernateEnabled /t REG_DWORD /d 0 /f</CommandLine>
Output:		          <Description>Zero Hibernation File</Description>
Output:		          <Order>21</Order>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c net user administrator YYYY</CommandLine>
Output:		          <Description>Set administrator password</Description>
Output:		          <Order>22</Order>
Output:		          <RequiresUserInput>true</RequiresUserInput>
Output:		        </SynchronousCommand>
Output:		        <SynchronousCommand wcm:action="add">
Output:		          <CommandLine>cmd.exe /c wmic useraccount where "name='administrator'" set PasswordExpires=FALSE</CommandLine>
Output:		          <Description>Disable password expiration for administrator user</Description>
Output:		          <Order>23</Order>
Output:		        </SynchronousCommand>
Output:		      </FirstLogonCommands>
Output:		    </component>
Output:		  </settings>
Output:		  <settings pass="offlineServicing">
Output:		    <component xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="Microsoft-Windows-LUA-Settings" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
Output:		      <EnableLUA>false</EnableLUA>
Output:		    </component>
Output:		  </settings>
Output:		  <cpi:offlineImage xmlns:cpi="urn:schemas-microsoft-com:cpi" cpi:source="catalog:d:/sources/install_windows server 2012 r2 serverstandard.clg"/>
Output:		</unattend>
Information:	Checking Bridged interfaces
Executing:	VBoxManage list bridgedifs
Output:		Name:            en0: Wi-Fi (AirPort)
Output:		GUID:            00306e65-0000-4000-8000-b8e85634d430
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.1.76
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: b8:e8:56:34:d4:30
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en0
Output:		
Output:		Name:            en1: Thunderbolt 1
Output:		GUID:            00316e65-0000-4000-8000-72000075a8a0
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 72:00:00:75:a8:a0
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en1
Output:		
Output:		Name:            en2: Thunderbolt 2
Output:		GUID:            00326e65-0000-4000-8000-72000075a8a1
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 72:00:00:75:a8:a1
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-en2
Output:		
Output:		Name:            p2p0
Output:		GUID:            30703270-0000-4000-8000-0ae85634d430
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 0a:e8:56:34:d4:30
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-p2p0
Output:		
Output:		Name:            awdl0
Output:		GUID:            6c647761-0030-4000-8000-e2d79fa65444
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: e2:d7:9f:a6:54:44
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-awdl0
Output:		
Output:		Name:            bridge0
Output:		GUID:            64697262-6567-4030-8000-bae856437d00
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: ba:e8:56:43:7d:00
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-bridge0
Output:		
Output:		Name:            vmnet1
Output:		GUID:            656e6d76-3174-4000-8000-005056c00001
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.2.254
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:01
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet1
Output:		
Output:		Name:            vmnet8
Output:		GUID:            656e6d76-3874-4000-8000-005056c00008
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.39.1
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:08
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet8
Output:		
Output:		Name:            gpd0
Output:		GUID:            30647067-0000-4000-8000-025041000101
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 02:50:41:00:01:01
Output:		MediumType:      Ethernet
Output:		Status:          Down
Output:		VBoxNetworkName: HostInterfaceNetworking-gpd0
Information:	Checking VirtualBox hostonly network exists
Executing:	VBoxManage list hostonlyifs |grep '^Name' |awk '{print $2}' |head -1
Output:		vboxnet0
Information:	Checking VirtualBox hostonly network vboxnet0 has address 192.168.2.254
Executing:	VBoxManage list hostonlyifs |grep 'IPAddress' |awk '{print $2}' |head -1
Output:		192.168.2.254
Information:	Checking VirtualBox DHCP Server is Disabled
Executing:	VBoxManage list dhcpservers
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$6}'"
Output:		en0
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print \$2}'"
Output:		1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1 |grep 'pass quick on en0'"
Output:		pass quick on en0 proto udp from any to any port = 53 keep state
Output:		pass quick on en0 proto tcp from any to any port = 53 flags S/SA keep state
Information:	Enabling forwarding between en0 and vboxnet0
Enabling:	Packet filtering
Executing:	sudo sh -c "pfctl -e"
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo sh -c "pfctl -F all -f /Users/spindler/.mode/pfctl_config"
pfctl: Use of -f option, could result in flushing of rules
present in the main ruleset added by the system at startup.
See /etc/pf.conf for further details.

No ALTQ support in kernel
ALTQ related functions disabled
rules cleared
nat cleared
dummynet cleared
0 tables deleted.
2 states cleared
source tracking entries cleared
pf: statistics cleared
pf: interface flags reset
no IP address found for vboxnet0:network
/Users/spindler/.mode/pfctl_config:1: could not parse host specification
pfctl: Syntax error in config file: pf rules not loaded
Information:	Processing: /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Checking:	Existing mounts
Executing:	df |awk '{print $NF}' |grep '^/cdrom$'
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t cd9660 -o ro /dev/disk3 /cdrom
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Executing:	sudo hdiutil attach -nomount "/export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso" |head -1 |awk '{print $1}'
Information:	Mounting ISO /export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso on /cdrom
Executing:	sudo mount -t udf -o ro /dev/disk3 /cdrom
Information:	Determing version of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Description
Output:		Description:            Windows Server 2012 R2 SERVERSTANDARDCORE
Information:	Determing architecture of Windows from: /cdrom/sources/install.wim
Executing:	wiminfo "/cdrom/sources/install.wim" 1| grep ^Architecture
Output:		Architecture:           x86_64
Executing:	df |grep '/cdrom$' |head -1 |awk '{print $1}'
Detaching:	ISO device /dev/disk3
Executing:	sudo hdiutil detach /dev/disk3
Output:		"disk3" unmounted.
Output:		"disk3" ejected.
Information:	Setting service name to windows_2012_r2_standardcore
Information:	Setting OS name to windows

{
  "variables": {
    "hostname": "win2k12r2vm01"
  },
  "builders": [
    {
      "name": "win2k12r2vm01",
      "vm_name": "win2k12r2vm01",
      "type": "vmware-iso",
      "guest_os_type": "windows8srv-64",
      "output_directory": "/export/clients/packer/fusion/win2k12r2vm01/images",
      "disk_size": "20000",
      "iso_url": "file:///export/isos/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso",
      "communicator": "winrm",
      "vnc_port_min": "5900",
      "vnc_port_max": "5980",
      "ssh_host": "192.168.2.103",
      "ssh_username": "administrator",
      "ssh_password": "YYYY",
      "ssh_wait_timeout": "20m",
      "winrm_host": "192.168.2.103",
      "winrm_username": "administrator",
      "winrm_password": "YYYY",
      "winrm_timeout": "20m",
      "winrm_use_ssl": false,
      "winrm_insecure": true,
      "winrm_port": "5985",
      "shutdown_command": "shutdown /s /t 1 /c \"Packer Shutdown\" /f /d p:4:1",
      "iso_checksum": "",
      "iso_checksum_type": "none",
      "http_directory": "/export/clients/packer",
      "http_port_min": "8888",
      "http_port_max": "8888",
      "boot_command": null,
      "floppy_files": [
        "/export/clients/packer/fusion/win2k12r2vm01/Autounattend.xml",
        "/export/clients/packer/fusion/win2k12r2vm01/post_install.ps1"
      ],
      "vmx_data": {
        "virtualHW.version": "12",
        "RemoteDisplay.vnc.enabled": "false",
        "RemoteDisplay.vnc.port": "5900",
        "memsize": "2048",
        "numvcpus": "1",
        "vhv.enable": "TRUE",
        "ethernet0.present": "TRUE",
        "ethernet0.connectionType": "hostonly",
        "ethernet0.virtualDev": "e1000",
        "ethernet0.addressType": "static",
        "ethernet0.address": "00:50:56:34:4E:7C",
        "scsi0.virtualDev": "lsisas1068"
      }
    }
  ]
}
```

Build a Windows 2012 R2 VMware Fusion Packer VM:

```
./modest.rb --action build --name win2k12r2vm01 --vm fusion --type packer --verbose

Information:	Setting service name to _
Information:	Setting OS name to 
Information:	Setting install service to: _
Information:	Runing in verbose mode
Setting:	Client name to: win2k12r2vm01
Information:	Setting Operating System version to: 
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Output:			inet 192.168.1.76 netmask 0xffffff00 broadcast 192.168.1.255
Information:	Setting architecture to: i386
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Information:	Setting VM type to fusion
Information:	Setting console mode to: text
Information:	Setting install mode to client
Information:	VMware Fusion VM win2k12r2vm01 does not exist
Information:	Building Packer Image /export/clients/packer/fusion/win2k12r2vm01/win2k12r2vm01.json
Executing:	packer build /export/clients/packer/fusion/win2k12r2vm01/win2k12r2vm01.json
Output:		win2k12r2vm01 output will be in this color.
Output:		
Output:		Warnings for build 'win2k12r2vm01':
Output:		
Output:		* A checksum type of 'none' was specified. Since ISO files are so big,
Output:		a checksum is highly recommended.
Output:		
Output:		==> win2k12r2vm01: Downloading or copying ISO
Output:		    win2k12r2vm01: Downloading or copying: file:///Volumes/MicroSD/ISOs/en_windows_server_2012_r2_with_update_x64_dvd_4065220.iso
Output:		==> win2k12r2vm01: Creating floppy disk...
Output:		    win2k12r2vm01: Copying: /export/clients/packer/fusion/win2k12r2vm01/Autounattend.xml
Output:		    win2k12r2vm01: Copying: /export/clients/packer/fusion/win2k12r2vm01/post_install.ps1
Output:		==> win2k12r2vm01: Creating virtual machine disk
Output:		==> win2k12r2vm01: Building and writing VMX file
Output:		==> win2k12r2vm01: Starting HTTP server on port 8888
Output:		==> win2k12r2vm01: Starting virtual machine...
Output:		==> win2k12r2vm01: Waiting 10s for boot...
Output:		==> win2k12r2vm01: Connecting to VM via VNC
Output:		==> win2k12r2vm01: Typing the boot command over VNC...
Output:		==> win2k12r2vm01: Waiting for WinRM to become available...
Output:		==> win2k12r2vm01: Connected to WinRM!
Output:		==> win2k12r2vm01: Gracefully halting virtual machine...
Output:		    win2k12r2vm01: Waiting for VMware to clean up after itself...
Output:		==> win2k12r2vm01: Deleting unnecessary VMware files...
Output:		    win2k12r2vm01: Deleting: /export/clients/packer/fusion/win2k12r2vm01/images/564dc617-3a85-0d06-7b7f-aaae4e299fdf.vmem
Output:		    win2k12r2vm01: Deleting: /export/clients/packer/fusion/win2k12r2vm01/images/startMenu.plist
Output:		    win2k12r2vm01: Deleting: /export/clients/packer/fusion/win2k12r2vm01/images/vmware.log
Output:		    win2k12r2vm01: Deleting: /export/clients/packer/fusion/win2k12r2vm01/images/win2k12r2vm01.plist
Output:		==> win2k12r2vm01: Compacting the disk image
Output:		==> win2k12r2vm01: Cleaning VMX prior to finishing up...
Output:		    win2k12r2vm01: Unmounting floppy from VMX...
Output:		    win2k12r2vm01: Detaching ISO from CD-ROM device...
Output:		    win2k12r2vm01: Disabling VNC server...
Output:		Build 'win2k12r2vm01' finished.
Output:		
Output:		==> Builds finished. The artifacts of successful builds are:
Output:		--> win2k12r2vm01: VM files in directory: /export/clients/packer/fusion/win2k12r2vm01/images
```
