Multipass Examples
------------------

List multipass VMs:

```
./modest.rb --action list --vm multipass
Image:				State:		  IPv4:		   		Image
ubuntu2004vm01  	Running       192.168.64.2     	Ubuntu 20.04 LTS
```

List available multipass images:

```
./modest.rb --action list --type iso --vm multipass
Available ISO(s)/Images(s):

ISO/Image file:	18.04
Distribution:	Ubuntu 18.04 LTS
Version:		20211109
Architecture:	arm64
Service Name:	ubuntu_18_04_lts_20211109_arm64

ISO/Image file:	20.04
Distribution:	Ubuntu 20.04 LTS
Version:		20211108
Architecture:	arm64
Service Name:	ubuntu_20_04_lts_20211108_arm64

ISO/Image file:	21.04
Distribution:	Ubuntu 21.04
Version:		20211110
Architecture:	arm64
Service Name:	ubuntu_21_04_20211110_arm64

ISO/Image file:	21.10
Distribution:	Ubuntu 21.10
Version:		20211103
Architecture:	arm64
Service Name:	ubuntu_21_10_20211103_arm64

ISO/Image file:	anbox-cloud-appliance
Distribution:	Anbox Cloud Appliance
Version:		latest
Architecture:	arm64
Service Name:	anbox_cloud_appliance_latest_arm64

ISO/Image file:	minikube
Distribution:	minikube is local Kubernetes
Version:		latest
Architecture:	arm64
Service Name:	minikube_is_local_kubernetes_latest_arm64
```

Stop Multipass VM:

```
./modest.rb --action stop --name ubuntu2004vm02 --vm multipass
```

Start Multipass VM:

```
./modest.rb --action start --name ubuntu2004vm02 --vm multipass
```

Multipass Creation Examples
---------------------------

Create a Multipass VM with default release and settings:

```
./modest.rb --action create --name ubuntuvm01 --vm multipass
```

Delete a Multipass VM:

```
./modest.rb --action delete --name ubuntu2004vm02 --vm multipass
```

Create a Multipass VM with specific release and settings (e.g. user and password):

```
./modest.rb --action create --name ubuntu2004vm02 --vm multipass --release 20.04 --adminuser sadmin --adminpassword P455w0rd --verbose --method ci --defaults
```

Detailed Multipass Creation Examples
------------------------------------

Create a Multipass VM with specific release and settings (e.g. user and password):

```
./modest.rb --action create --name ubuntu2004vm02 --vm multipass --release 20.04 --adminuser sadmin --adminpassword P455w0rd --verbose --method ci --defaults
Information:	Setting option access to none
Information:	Setting option accelerator to kvm
Information:	Setting option acl to private
Information:	Setting option action to create
Information:	Setting option admingid to 200
Information:	Setting option admingroup to wheel
Information:	Setting option adminhome to /home/modest
Information:	Setting option adminshell to /bin/bash
Information:	Setting option adminuid to 200
Information:	Setting option adminuser to sadmin
Information:	Setting option adminpassword to P455w0rd
Information:	Setting option auditsize to 8192
Information:	Setting option audio to none
Information:	Setting option auditfs to ext4
Information:	Setting option aidir to /Users/spindler/Documents/modest/export/auto_install
Information:	Setting option aiport to 10081
Information:	Setting option ami to none
Information:	Setting option arch to x86_64
Information:	Setting option autostart to none
Information:	Setting option awsuser to none
Information:	Setting option bename to solaris
Information:	Setting option baserepodir to /Users/spindler/Documents/modest/export/repo
Information:	Setting option biosdevnames to true
Information:	Setting option biostype to bios
Information:	Setting option blkiotune to none
Information:	Setting option boot to disk
Information:	Setting option bootcommand to none
Information:	Setting option bootproto to none
Information:	Setting option bootfs to ext4
Information:	Setting option bootsize to 512
Information:	Setting option bootwait to 5s
Information:	Setting option bridge to virbr0
Information:	Setting option bucket to modest.bucket
Information:	Setting option build to none
Information:	Setting option changelog to none
Information:	Setting option channel to none
Information:	Setting option check to perms
Information:	Setting option checksum to false
Information:	Setting option cidr to 24
Information:	Setting option client to none
Information:	Setting option clientdir to /Users/spindler/Documents/modest/export/clients
Information:	Setting option clientnic to none
Information:	Setting option clock to none
Information:	Setting option clone to none
Information:	Setting option cloudfile to none
Information:	Setting option command to none
Information:	Setting option comment to none
Information:	Setting option configfile to none
Information:	Setting option connect to none
Information:	Setting option console to none
Information:	Setting option container to none
Information:	Setting option containertype to ova
Information:	Setting option controller to sas
Information:	Setting option copykeys to true
Information:	Setting option country to AU
Information:	Setting option cpu to none
Information:	Setting option cputune to none
Information:	Setting option create to none
Information:	Setting option creds to /Users/spindler/.aws/credentials
Information:	Setting option crypt to none
Information:	Setting option datastore to datastore1
Information:	Setting option desc to none
Information:	Setting option dhcp to true
Information:	Setting option dhcpdfile to none
Information:	Setting option dhcpdrange to none
Information:	Setting option defaults to true
Information:	Setting option delete to none
Information:	Setting option destory-on-exit to none
Information:	Setting option dir to none
Information:	Setting option disk to none
Information:	Setting option disksize to none
Information:	Setting option disknterface to none
Information:	Setting option disk1 to none
Information:	Setting option disk2 to none
Information:	Setting option diskmode to thin
Information:	Setting option domainname to lab.net
Information:	Setting option dry-run to none
Information:	Setting option email to none
Information:	Setting option epel to none
Information:	Setting option empty to none
Information:	Setting option enable to none
Information:	Setting option enableethernet to true
Information:	Setting option enablevnc to true
Information:	Setting option enablevhv to true
Information:	Setting option environment to en_US.UTF-8
Information:	Setting option ethernetdevice to e1000e
Information:	Setting option events to none
Information:	Setting option exportdir to /Users/spindler/Documents/modest/export/modest
Information:	Setting option extra-args to none
Information:	Setting option features to none
Information:	Setting option file to none
Information:	Setting option filedir to none
Information:	Setting option files to files
Information:	Setting option filesystem to none
Information:	Setting option finish to none
Information:	Setting option force to false
Information:	Setting option format to VMDK
Information:	Setting option from to none
Information:	Setting option fusiondir to /Users/spindler/Virtual Machines
Information:	Setting option gateway to none
Information:	Setting option gwifname to none
Information:	Setting option gatewaynode to 1
Information:	Setting option graphics to none
Information:	Setting option grant to CanonicalUser
Information:	Setting option group to none
Information:	Setting option guest to none
Information:	Setting option headless to false
Information:	Setting option help to none
Information:	Setting option home to /Users/spindler
Information:	Setting option homefs to ext4
Information:	Setting option homesize to 8192
Information:	Setting option host to none
Information:	Setting option hostnet to 192.168.1.0
Information:	Setting option host-device to none
Information:	Setting option hostdev to none
Information:	Setting option hostonlyip to 192.168.64.1
Information:	Setting option hosts to files dns
Information:	Setting option httpbindaddress to none
Information:	Setting option httpdirectory to none
Information:	Setting option httpportmax to 8888
Information:	Setting option httpportmin to 8888
Information:	Setting option hvm to none
Information:	Setting option hwvirtex to on
Information:	Setting option hwversion to none
Information:	Setting option imagedir to /Users/spindler/Documents/modest/export/images
Information:	Setting option id to none
Information:	Setting option idmap to none
Information:	Setting option import to none
Information:	Setting option info to none
Information:	Setting option initrd-inject to none
Information:	Setting option inputfile to none
Information:	Setting option install to initial_install
Information:	Setting option ifname to none
Information:	Setting option iothreads to none
Information:	Setting option ip to none
Information:	Setting option ipfamily to ipv4
Information:	Setting option ips to none
Information:	Setting option isodir to /Users/spindler/Documents/modest/export/isos
Information:	Setting option isourl to none
Information:	Setting option isochecksum to none
Information:	Setting option ldomdir to /ldoms
Information:	Setting option jsonfile to none
Information:	Setting option karch to none
Information:	Setting option key to none
Information:	Setting option keydir to /Users/spindler/.ssh
Information:	Setting option keyfile to none
Information:	Setting option keymap to US-English
Information:	Setting option keyname to ubuntu2004vm02-ap-southeast-2
Information:	Setting option kvmgroup to kvm
Information:	Setting option kvmgid to none
Information:	Setting option launchSecurity to none
Information:	Setting option license to none
Information:	Setting option list to none
Information:	Setting option livecd to false
Information:	Setting option locale to en_US
Information:	Setting option localfs to ext4
Information:	Setting option localsize to 8192
Information:	Setting option logfs to ext4
Information:	Setting option logsize to 8192
Information:	Setting option lxcdir to /export/clients/lxc
Information:	Setting option lxcimagedir to /export/clients/lxc/images
Information:	Setting option mac to none
Information:	Setting option machine to none
Information:	Setting option masked to false
Information:	Setting option memballoon to none
Information:	Setting option memdev to none
Information:	Setting option memory to 1G
Information:	Setting option memorybacking to none
Information:	Setting option memtune to none
Information:	Setting option metadata to none
Information:	Setting option method to ci
Information:	Setting option mirror to au.archive.ubuntu.com
Information:	Setting option mirrordisk to false
Information:	Setting option mode to client
Information:	Setting option model to none
Information:	Setting option mouse to ps2
Information:	Setting option mountdir to /Users/spindler/Documents/modest/cdrom
Information:	Setting option name to ubuntu2004vm02
Information:	Setting option nameserver to 8.8.8.8
Information:	Setting option net to net0
Information:	Setting option netbootdir to none
Information:	Setting option netbridge to virbr0
Information:	Setting option netdevice to none
Information:	Setting option netmask to 255.255.255.0
Information:	Setting option network to none
Information:	Setting option networkfile to none
Information:	Setting option nic to en0
Information:	Setting option noautoconsole to none
Information:	Setting option nokeys to false
Information:	Setting option nosudo to none
Information:	Setting option noreboot to false
Information:	Setting option nobuild to false
Information:	Setting option reboot to true
Information:	Setting option nosuffix to false
Information:	Setting option novncdir to /usr/local/novnc
Information:	Setting option number to 1,1
Information:	Setting option object to uploads
Information:	Setting option opencsw to http://mirror.opencsw.org/opencsw/
Information:	Setting option os-type to none
Information:	Setting option os-variant to none
Information:	Setting option output to text
Information:	Setting option outputdirectory to none
Information:	Setting option outputfile to none
Information:	Setting option packages to none
Information:	Setting option packer to none
Information:	Setting option packerversion to 1.7.2
Information:	Setting option panic to none
Information:	Setting option parallel to none
Information:	Setting option param to none
Information:	Setting option paravirt to none
Information:	Setting option perms to none
Information:	Setting option pkgdir to /Users/spindler/Documents/modest/export/pkgs
Information:	Setting option pm to none
Information:	Setting option ports to none
Information:	Setting option post to none
Information:	Setting option prefix to none
Information:	Setting option print-xml to none
Information:	Setting option proto to tcp
Information:	Setting option publisher to none
Information:	Setting option publisherhost to 192.168.2.79
Information:	Setting option publisherport to 10081
Information:	Setting option publisherurl to none
Information:	Setting option pxebootdir to none
Information:	Setting option pxe to none
Information:	Setting option qemu-commandline to none
Information:	Setting option redirdev to none
Information:	Setting option release to 20.04
Information:	Setting option region to ap-southeast-2
Information:	Setting option repo to none
Information:	Setting option repodir to /Users/spindler/Documents/modest/export/repo
Information:	Setting option restart to none
Information:	Setting option resource to none
Information:	Setting option rng to none
Information:	Setting option rootdisk to /dev/sda
Information:	Setting option rootfs to ext4
Information:	Setting option rootsize to 8192
Information:	Setting option rootuser to none
Information:	Setting option rootpassword to P455w0rd
Information:	Setting option rpoolname to rpool
Information:	Setting option rtcuseutc to on
Information:	Setting option rules to none
Information:	Setting option scratchfs to ext4
Information:	Setting option scratchsize to 8192
Information:	Setting option scriptname to modest
Information:	Setting option search to none
Information:	Setting option seclabel to none
Information:	Setting option secret to none
Information:	Setting option serial to false
Information:	Setting option sharedfolder to /Users/spindler/Documents
Information:	Setting option shell to none
Information:	Setting option size to 20G
Information:	Setting option server to 192.168.2.79
Information:	Setting option serveradmin to none
Information:	Setting option servernetwork to vmnetwork1
Information:	Setting option servernetmask to none
Information:	Setting option serverpassword to P455w0rd
Information:	Setting option service to none
Information:	Setting option setup to none
Information:	Setting option share to none
Information:	Setting option shutdowncommand to none
Information:	Setting option shutdowntimeout to 1h
Information:	Setting option sitename to lab
Information:	Setting option smartcard to none
Information:	Setting option snapshot to none
Information:	Setting option socker to none
Information:	Setting option sound to none
Information:	Setting option splitvols to false
Information:	Setting option sshkeyfile to /Users/spindler/.ssh/id_rsa.pub
Information:	Setting option sshport to 22
Information:	Setting option sshportmax to none
Information:	Setting option sshportmin to none
Information:	Setting option sshusername to none
Information:	Setting option sshpassword to P455w0rd
Information:	Setting option sshpty to true
Information:	Setting option ssopassword to none
Information:	Setting option stack to none
Information:	Setting option start to none
Information:	Setting option strict to none
Information:	Setting option stop to none
Information:	Setting option sudo to true
Information:	Setting option sudogroup to sudo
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
Information:	Setting option type to none
Information:	Setting option uid to 501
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
Information:	Setting option virtdir to none
Information:	Setting option virtualdevice to lsilogic
Information:	Setting option virt-type to none
Information:	Setting option vlanid to 0
Information:	Setting option vm to multipass
Information:	Setting option vmdir to none
Information:	Setting option vmdkfile to none
Information:	Setting option vmnet to bridge100
Information:	Setting option vmnetdhcp to false
Information:	Setting option vmgateway to 192.168.64.1
Information:	Setting option vmnetwork to hostonly
Information:	Setting option vmnic to eth0
Information:	Setting option vmtools to disable
Information:	Setting option vmtype to none
Information:	Setting option vmxfile to none
Information:	Setting option vnc to true
Information:	Setting option vncpassword to P455w0rd
Information:	Setting option vsock to none
Information:	Setting option vswitch to vSwitch0
Information:	Setting option vtxvpid to on
Information:	Setting option vtxux to on
Information:	Setting option wait to none
Information:	Setting option winshell to winrm
Information:	Setting option winrminsecure to true
Information:	Setting option winrmport to 5985
Information:	Setting option winrmusessl to false
Information:	Setting option watchdog to none
Information:	Setting option workdir to /Users/spindler/.modest
Information:	Setting option yes to false
Information:	Setting option zone to none
Information:	Setting option zonedir to /zones
Information:	Setting option zpool to none
Information:	Setting option host-os-name to Darwin
Information:	Setting option host-os-arch to arm
Information:	Setting option host-os-machine to arm64
Information:	Setting option host-os-uname to Darwin rlyeh.local 21.1.0 Darwin Kernel Version 21.1.0: Wed Oct 13 17:33:01 PDT 2021; root:xnu-8019.41.5~1/RELEASE_ARM64_T6000 arm64
Information:	Setting option host-os-release to 21.1.0
Information:	Setting option host-os-packages to []
Information:	Setting option host-os-memory to 64
Information:	Setting option host-os-cpu to 10
Information:	Setting option host-os to Darwin rlyeh.local 21.1.0 Darwin Kernel Version 21.1.0: Wed Oct 13 17:33:01 PDT 2021; root:xnu-8019.41.5~1/RELEASE_ARM64_T6000 arm64
Information:	Setting option host-os-version to 12.0.1
Information:	Setting option host-os-major to 21
Information:	Setting option os-minor to 1
Information:	Setting option valid-acl to ["private", "public-read", "public-read-write", "authenticated-read"]
Information:	Setting option valid-action to ["add", "boot", "build", "connect", "check", "clone", "create", "delete", "deploy", "download", "export", "get", "halt", "info", "import", "list", "migrate", "shutdown", "start", "stop", "upload", "usage"]
Information:	Setting option valid-arch to ["x86_64", "i386", "sparc"]
Information:	Setting option valid-console to ["text", "console", "x11", "headless", "pty", "vnc"]
Information:	Setting option valid-format to ["VMDK", "RAW", "VHD"]
Information:	Setting option valid-method to ["ks", "xb", "vs", "ai", "js", "ps", "lxc", "mp", "ay", "ci", "image", "ldom", "cdom", "gdom"]
Information:	Setting option valid-mode to ["client", "server", "osx"]
Information:	Setting option valid-os to ["Solaris", "VMware-VMvisor", "CentOS", "OracleLinux", "SLES", "openSUSE", "NT", "Ubuntu", "Debian", "Fedora", "RHEL", "SL", "Purity", "Windows", "JeOS", "AMZNL"]
Information:	Setting option valid-output to ["text", "html"]
Information:	Setting option valid-type to ["iso", "flar", "ova", "snapshot", "service", "boot", "cdrom", "net", "disk", "client", "dvd", "server", "ansible", "vcsa", "packer", "docker", "amazon-ebs", "image", "ami", "instance", "bucket", "acl", "snapshot", "key", "sg", "dhcp", "keypair", "ssh", "stack", "object", "cf", "cloudformation", "public", "private", "securitygroup", "iprule", "pxe", "nic", "network"]
Information:	Setting option valid-target to ["citrix", "vmware", "windows"]
Information:	Setting option ovfbin to /Applications/VMware OVF Tool/ovftool
Information:	Setting option valid-vm to ["vbox", "vmware", "fusion", "parallels", "aws", "docker", "qemu", "multipass"]
Information:	Setting option basedir to /Users/spindler/Documents/modest
Information:	Setting option communicator to winrm
Information:	Setting option swapfs to linux-swap
Information:	Setting option swapsize to 8192
Information:	Setting option aibasedir to /export/auto_install
Information:	Setting option apacheallow to
Information:	Setting option autoreg to disable
Information:	Setting option script to ./modest.rb
Information:	Setting option scriptfile to /Users/spindler/Code/modest/modest.rb
Information:	Setting option scriptdir to /Users/spindler/Code/modest
Information:	Setting option adminname to modest
Information:	Setting option apachedir to /etc/apache2
Information:	Setting option backupsuffix to .pre-modest
Information:	Setting option checksum to false
Information:	Setting option clientrootdir to /Users/spindler/Documents/modest/export/clients
Information:	Setting option cluster to SUNWCprog
Information:	Setting option disableautoconf to true
Information:	Setting option diskinterface to ide
Information:	Setting option download to true
Information:	Setting option dpool to dpool
Information:	Setting option dryrun to false
Information:	Setting option executehost to localhost
Information:	Setting option force to false
Information:	Setting option hardwareversion to 8
Information:	Setting option headless to false
Information:	Setting option hostname to rlyeh.local
Information:	Setting option hostip to 192.168.2.79
Information:	Setting option httpport to 8888
Information:	Setting option instances to 1,1
Information:	Setting option keyboard to US
Information:	Setting option language to en_US
Information:	Setting option livecd to false
Information:	Setting option local to local
Information:	Setting option maasadmin to root
Information:	Setting option maasemail to root@192.168.2.79
Information:	Setting option maaspassword to P455w0rd
Information:	Setting option manifest to modest
Information:	Setting option masked to false
Information:	Setting option mirrordir to /ubuntu
Information:	Setting option mirrorurl to au.archive.ubuntu.com/ubuntu
Information:	Setting option mirrordisk to false
Information:	Setting option nameservice to none
Information:	Setting option nfs4domain to dynamic
Information:	Setting option nokeys to false
Information:	Setting option nomirror to true
Information:	Setting option nosuffix to false
Information:	Setting option noreboot to false
Information:	Setting option nobuild to false
Information:	Setting option opensshwinurl to http://www.mls-software.com/files/setupssh-7.2p2-1-v1.exe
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
Information:	Setting option sshconfig to /Users/spindler/.ssh/config
Information:	Setting option sshenadble to true
Information:	Setting option sshkeydir to /Users/spindler/.ssh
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
Information:	Setting option wikidir to /Users/spindler/Code/modest/modest.wiki
Information:	Setting option wikiurl to https://github.com/lateralblast/mode.wiki.git
Information:	Setting option winrmusessl to false
Information:	Setting option backupdir to /Users/spindler/.modest/backup
Information:	Setting option bindir to /Users/spindler/.modest/bin
Information:	Setting option rpmdir to /Users/spindler/.modest/rpms
Information:	Setting option yes to false
Information:	Setting option zpoolname to rpool
Information:	Setting option test to false
Information:	Setting client name to ubuntu2004vm02
Information:	Setting clone name to none
Information:	Setting Operating System version to 20.04
Information:	Checking base repository directory
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.modest
Information:	Setting temporary directory to /Users/spindler/.modest
Information:	Checking work directory
Information:	Checking work bin directory
Information:	Checking /Users/spindler/.modest directory
Information:	Checking /Users/spindler/.modest/bin directory
Information:	Checking /Users/spindler/.modest/rpms directory
Information:	Checking /Users/spindler/.modest/backup directory
Information:	Getting interface name of default router
Executing:	sudo sh -c "netstat -rn |grep ^default |head -1 |awk '{print \$4}'"
Output:		en0
Information:	Checking IP forwarding is enabled
Executing:	sudo sh -c "sysctl -a net.inet.ip.forwarding |awk '{print $2}'"
Information:	Enabling IP forwarding
Executing:	sudo sh -c 'sudo sh -c "sysctl net.inet.ip.forwarding=1"'
Output:		net.inet.ip.forwarding: 1 -> 1
Information:	Checking rule for IP forwarding has been created
Executing:	sudo sh -c "pfctl -a '*' -sr 2>&1"
Information:	Setting VM type to multipass
Information:	Setting model to vmware
Information:	Checking if VM ubuntu2004vm02 exists
Executing:	multipass list |grep ubuntu2004vm02
Removing:	File /Users/spindler/Documents/modest/export/clients/ubuntu_20_04_arm64/ubuntu2004vm02/user-data
Executing:	sudo sh -c 'rm /Users/spindler/Documents/modest/export/clients/ubuntu_20_04_arm64/ubuntu2004vm02/user-data'
Information:	Processing value for headless_mode
Information:	Setting parameter headless_mode to false
Information:	Processing value for language
Information:	Setting parameter language to en
Information:	Processing value for country
Information:	Setting parameter country to AU
Information:	Processing value for locale
Information:	Setting parameter locale to en_US
Information:	Processing value for console
Information:	Processing value for layout
Information:	Processing value for disable_autoconfig
Information:	Setting parameter disable_autoconfig to true
Information:	Processing value for disable_dhcp
Information:	Setting parameter disable_dhcp to false
Information:	Processing value for admin_fullname
Information:	Setting parameter admin_fullname to modest
Information:	Processing value for admin_username
Information:	Setting parameter admin_username to sadmin
Information:	Processing value for admin_password
Information:	Setting parameter admin_password to P455w0rd
Information:	Processing value for admin_crypt
Information:	Setting parameter admin_crypt to $1$GPSr54cz$AEXUc6AIc62oS.qm3TgDe/
Information:	Setting parameter admin_crypt to $1$oR0HEdun$jb5slFWiv4I.EqMCT/pjm/
Information:	Processing value for admin_groups
Information:	Setting parameter admin_groups to wheel
Information:	Processing value for locale
Information:	Setting parameter locale to en_US
Information:	Processing value for interface
Information:	Setting parameter interface to eth0
Information:	Processing value for interface
Information:	Setting parameter interface to eth0
Information:	Processing value for nameserver
Information:	Setting parameter nameserver to 8.8.8.8
Information:	Processing value for cidr
Information:	Setting parameter cidr to 24
Information:	Processing value for gateway
Information:	Setting parameter gateway to 10.146.0.5
Information:	Processing value for static
Information:	Setting parameter static to false
Information:	Processing value for hostname
Information:	Setting parameter hostname to ubuntu2004vm02
Information:	Processing value for domain
Information:	Setting parameter domain to lab.net
Information:	Processing value for timezone
Information:	Setting parameter timezone to Australia/Victoria
Information:	Processing value for timeserver
Information:	Setting parameter timeserver to 0.au.pool.ntp.org
Information:	Processing value for mirror_country
Information:	Processing value for mirror_hostname
Information:	Processing value for mirror_directory
Information:	Processing value for software
Information:	Setting parameter software to openssh-server
Information:	Processing value for exit
Information:	Setting parameter exit to false
Information:	Processing value for basicfilesystem_choose_label
Information:	Processing value for basicfilesystem_default_label
Information:	Processing value for partition_choose_label
Information:	Processing value for partition_default_label
Information:	Processing value for choose_label
Information:	Processing value for default_label
Information:	Processing value for partition_disk
Information:	Setting parameter partition_disk to /dev/sda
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
Information:	Setting parameter root_password to P455w0rd
Information:	Processing value for root_crypt
Information:	Setting parameter root_crypt to $1$hAMLAJ3b$XaE6ujMriKMDPwVOrDJ6u.
Information:	Setting parameter root_crypt to $1$t4KTd5xu$s9Erh/xCBFo/XdyBc9uRh.
Information:	Processing value for install_grub_mbr
Information:	Setting parameter install_grub_mbr to true
Information:	Processing value for install_grub_bootdev
Information:	Setting parameter install_grub_bootdev to /dev/sda
Information:	Processing value for reboot_note
Information:	Processing value for late_command
Information:	Setting parameter late_command to in-target wget -O /tmp/post_install.sh http://192.168.2.79/ubuntu2004vm02/ubuntu2004vm02_post.sh ; in-target chmod 700 /tmp/post_install.sh ; in-target sh /tmp/post_install.sh
Creating:	Cloud user-data file /Users/spindler/Documents/modest/export/clients/ubuntu_20_04_arm64/ubuntu2004vm02/user-data
Executing:	sudo sh -c 'cat /tmp/user_data_ubuntu2004vm02 >> /Users/spindler/Documents/modest/export/clients/ubuntu_20_04_arm64/ubuntu2004vm02/user-data ; rm /tmp/user_data_ubuntu2004vm02'

Information:	Contents of file /Users/spindler/Documents/modest/export/clients/ubuntu_20_04_arm64/ubuntu2004vm02/user-data

#cloud-config
packages:
  - nfs-common
  - openssh-server
  - setserial
  - net-tools
  - ansible
  - jq
  - ipmitool
  - screen
  - ruby-build
  - git
  - cryptsetup

runcmd:
  - echo 'DNS=8.8.8.8' >> /etc/systemd/resolved.conf
  - /usr/sbin/locale-gen en_US.UTF-8
  - echo 'LC_ALL=en_US.UTF-8' > /etc/default/locales
  - echo 'LANG=en_US.UTF-8' >> /etc/default/locales
  - echo 'sadmin ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/sadmin
  - groupadd sadmin
  - useradd -p '$1$ZvVPKf9P$nE.HeuxCIp2IVsWf94tO2/' -g sadmin -G sadmin -d /home/sadmin -s /usr/bin/bash -m sadmin
  - chown -R sadmin:sadmin /home/sadmin

Information:	Creating Multipass VM ubuntu2004vm02
Executing:	cat /Users/spindler/Documents/modest/export/clients/ubuntu_20_04_arm64/ubuntu2004vm02/user-data |multipass launch --cpus 1 --disk 20G --mem 1G --name ubuntu2004vm02 --cloud-init - 20.04
Launched: ubuntu2004vm02
```
