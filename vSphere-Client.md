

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

This section refers to the client related commands. For the server related
commands refer to the [vSphere Server Examples](vSphere-Server).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

By default the vSphere client creation will configure the installer to run in
text mode.

ESXi Client Creation Examples
-----------------------------

These commands are run on the deployment server.

Create an ESXi client:

```
./modest.rb --action add --method vsphere --name vmware60vb01 --mac 08:00:27:61:B7:AD --ip 192.168.3.101 --service vmware_6_0_0_x86_64
```

Create an ESXi client and accept defaults:

```
./modest.rb --action add --method vsphere --name vmware60vb01 --mac 08:00:27:61:B7:AD --ip 192.168.3.101 --service vmware_6_0_0_x86_64 --defaults
```

Create an ESXi client with serial install enabled (required to run headless) and accept defaults:

```
./modest.rb --action add --method vsphere --name vmware60vb01 --mac 08:00:27:61:B7:AD --ip 192.168.3.101 --service vmware_6_0_0_x86_64 --console serial
```

Delete an ESXi client:

```
./modest.rb --action delete --method vsphere --name vmware60vb01
```

ESXi Client Configuration
-------------------------

Example ESXi PXE Configuration:

```
DEFAULT ESX
LABEL ESX
KERNEL /vmware_5_5_0_x86_64/mboot.c32
APPEND -c boot.cfg.0108002761B7AD ks-http://192.168.1.191/vmware_5_5_0_x86_64/vmware55vm01.cfg +++
IPAPPEND 1
```

Example ESXi boot.cfg:

```
DEFAULT ESX
LABEL ESX
KERNEL /vmware_5_5_0_x86_64/mboot.c32
APPEND -c boot.cfg.0108002761B7AD ks-http://192.168.1.191/vmware_5_5_0_x86_64/vmware55vm01.cfg +++
IPAPPEND 1
root@sol11u01vm01:/hgfs/Code/modest# cat /etc/netboot/boot.cfg.0108002761B7AD
bootstate-0
title-Loading ESXi installer
prefix-vmware_5_5_0_x86_64
kernel-tboot.b00
kernelopt-runweasel
modules-b.b00 --- jumpstrt.gz --- useropts.gz --- k.b00 --- chardevs.b00 --- a.b00 --- user.b00 --- sb.v00 --- s.v00 --- ata_pata.v00 --- ata_pata.v01 --- ata_pata.v02 --- ata_pata.v03 --- ata_pata.v04 --- ata_pata.v05 --- ata_pata.v06 --- ata_pata.v07 --- block_cc.v00 --- ehci_ehc.v00 --- elxnet.v00 --- weaselin.t00 --- esx_dvfi.v00 --- xlibs.v00 --- ima_qla4.v00 --- ipmi_ipm.v00 --- ipmi_ipm.v01 --- ipmi_ipm.v02 --- lpfc.v00 --- lsi_mr3.v00 --- lsi_msgp.v00 --- misc_cni.v00 --- misc_dri.v00 --- mtip32xx.v00 --- net_be2n.v00 --- net_bnx2.v00 --- net_bnx2.v01 --- net_cnic.v00 --- net_e100.v00 --- net_e100.v01 --- net_enic.v00 --- net_forc.v00 --- net_igb.v00 --- net_ixgb.v00 --- net_mlx4.v00 --- net_mlx4.v01 --- net_nx_n.v00 --- net_tg3.v00 --- net_vmxn.v00 --- ohci_usb.v00 --- qlnative.v00 --- rste.v00 --- sata_ahc.v00 --- sata_ata.v00 --- sata_sat.v00 --- sata_sat.v01 --- sata_sat.v02 --- sata_sat.v03 --- sata_sat.v04 --- scsi_aac.v00 --- scsi_adp.v00 --- scsi_aic.v00 --- scsi_bnx.v00 --- scsi_bnx.v01 --- scsi_fni.v00 --- scsi_hps.v00 --- scsi_ips.v00 --- scsi_lpf.v00 --- scsi_meg.v00 --- scsi_meg.v01 --- scsi_meg.v02 --- scsi_mpt.v00 --- scsi_mpt.v01 --- scsi_mpt.v02 --- scsi_qla.v00 --- scsi_qla.v01 --- uhci_usb.v00 --- tools.t00 --- xorg.v00 --- imgdb.tgz --- imgpayld.tgz
build-
updated-0
```

Example ESXi kickstart file:

```
# kickstart file for vmware55vm01 0.9.6 Richard Spindler <richard@lateralblast.com.au> modest (Muti OS Deployment Engine Server Tool)
vmaccepteula
install --firstdisk --overwritevmfs
network --device-vmnic0 --bootproto-static --ip-192.168.1.195 --netmask-255.255.255.0 --gateway-192.168.1.254 --nameserver-8.8.8.8 --hostname-vmware55vm01 --addvmportgroup-0
rootpw --iscrypted $1$zlZaFlV6$bYsTvqRgygztdOTWLupJ7.
reboot
%firstboot --interpreter-busybox

# enable HV (Hardware Virtualization to run nested 64bit Guests + Hyper-V VM)
grep -i 'vhv.allow' /etc/vmware/config || echo 'vhv.allow - "TRUE"' >> /etc/vmware/config

# enable & start remote ESXi Shell  (SSH)
vim-cmd hostsvc/enable_ssh
vim-cmd hostsvc/start_ssh

# enable & start ESXi Shell (TSM)
vim-cmd hostsvc/enable_esx_shell
vim-cmd hostsvc/start_esx_shell

# supress ESXi Shell shell warning
esxcli system settings advanced set -o /UserVars/SuppressShellWarning -i 1

# rename local datastore to something more meaningful
vim-cmd hostsvc/datastore/rename datastore1 "$(hostname -s)-local-storage-1"

# enable management interface
cat > /tmp/enableVmkInterface.py << __ENABLE_MGMT_INT__
import sys,re,os,urllib,urllib2

# connection info to MOB

url - "https://localhost/mob/?moid-ha-vnic-mgr&method-selectVnic"
username - "root"
password - "XXXX"

# Create global variables
global passman,authhandler,opener,req,page,page_content,nonce,headers,cookie,params,e_params

#auth
passman - urllib2.HTTPPasswordMgrWithDefaultRealm()
passman.add_password(None,url,username,password)
authhandler - urllib2.HTTPBasicAuthHandler(passman)
opener - urllib2.build_opener(authhandler)
urllib2.install_opener(opener)

# Code to capture required page data and cookie required for post back to meet CSRF requirements  ###
req - urllib2.Request(url)
page - urllib2.urlopen(req)
page_content- page.read()

# regex to get the vmware-session-nonce value from the hidden form entry
reg - re.compile('name-"vmware-session-nonce" type-"hidden" value-"?([^ ^"]+)"')
nonce - reg.search(page_content).group(1)

# get the page headers to capture the cookie
headers - page.info()
cookie - headers.get("Set-Cookie")

#execute method
params - {'vmware-session-nonce':nonce,'nicType':'management','device':'vmk0'}
e_params - urllib.urlencode(params)
req - urllib2.Request(url, e_params, headers-{"Cookie":cookie})
page - urllib2.urlopen(req).read()
__ENABLE_MGMT_INT__

python /tmp/enableVmkInterface.py

# backup ESXi configuration to persist changes
/sbin/auto-backup.sh

# enter maintenance mode
vim-cmd hostsvc/maintenance_mode_enter

# copy %first boot script logs to persisted datastore
cp /var/log/hostd.log "/vmfs/volumes/$(hostname -s)-local-storage-1/firstboot-hostd.log"
cp /var/log/esxi_install.log "/vmfs/volumes/$(hostname -s)-local-storage-1/firstboot-esxi_install.log"

reboot
```

ESXi Client Creation
--------------------

These commands are run on the deployment server.

List ESXi clients:

```
./modest.rb --action list --os vsphere
VSphere clients:
vmware55vm01.cfg service - vmware_5_5_0_x86_64
```

Create ESXi client (accepting defaults):

```
./modest.rb --action add --method vsphere --name vmware60vb01 --mac 08:00:27:61:B7:AD --ip 192.168.3.101 --service vmware_6_0_0_x86_64 --defaults --verbose
Information:    Runing in verbose mode
Information:    Answering yes to all questions (accepting defaults)
Information:    ZFS filesystem for a service will be destroyed when a service is removed
Setting:        Client name to: vmware60vb01
Information:    Setting client IP address is 192.168.3.101
Information:    Setting install service name to: vmware_6_0_0_x86_64
Information:    Setting client MAC address to: 08:00:27:61:B7:AD
Information:    Setting console mode to: text
Information:    Setting model to: 
Information:    Setting install service to: vmware_6_0_0_x86_64
Determining:    Default host IP
Executing:      ipadm show-addr net0 |grep net |head -1 |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.3.99
Checking:       DHCPd config for subnet entry
Executing:      cat /etc/inet/dhcpd4.conf | grep 'subnet 192.168.3.0'
Output:         subnet 192.168.3.0 netmask 255.255.255.0 {
Information:    Home directory /root
Information:    Setting work directory to /opt/mode
Information:    Setting temporary directory to /opt/mode
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Checking:       Status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         17:06:52 svc:/network/tftp/udp6:default
Checking:       Ptublisher is online
Executing:      pkg publisher | grep online
Output:         solaris                     origin   online F file:///export/repo/sol_11_3/
Information:    Setting apache allow range to 192.168.3 192.168.1.0
Checking:       Puppet user exists
Executing:      cat /etc/passwd |grep '^puppet'
Output:         puppet:x:40:40:Puppet Admin:/etc/puppet:/bin/false
Checking:       Service master
Executing:      svcs -a |grep 'master' |grep puppet
Output:         online         17:07:21 svc:/application/puppet:master
Checking:       Service agent
Executing:      svcs -a |grep 'agent' |grep puppet
Output:         online         17:07:24 svc:/application/puppet:agent
Processing:     Value for ks_header
Setting:        Parameter ks_header to # kickstart file for vmware60vb01 2.5.3 Richard Spindler <richard@lateralblast.com.au> mode (Multi OS Deployment Engine)
Processing:     Value for vmaccepteula
Setting:        Parameter vmaccepteula to vmaccepteula
Processing:     Value for install
Setting:        Parameter install to --firstdisk --overwritevmfs
Processing:     Value for nic
Setting:        Parameter nic to vmnic0
Processing:     Value for bootproto
Setting:        Parameter bootproto to static
Processing:     Value for hostname
Setting:        Parameter hostname to vmware60vb01
Processing:     Value for ip
Setting:        Parameter ip to 192.168.3.101
Processing:     Value for network
Setting:        Parameter network to --device=vmnic0 --bootproto=static --ip=192.168.3.101 --netmask=255.255.255.0 --gateway=192.168.3.254 --nameserver=8.8.8.8 --hostname=vmware60vb01 --addvmportgroup=0
Processing:     Value for root_password
Setting:        Parameter root_password to XXXX
Processing:     Value for root_crypt
Setting:        Parameter root_crypt to $1$XbUk9Exd$RiXH6oXZJTVv9f3X4bkK3.
Processing:     Value for rootpw
Setting:        Parameter rootpw to --iscrypted $1$XbUk9Exd$RiXH6oXZJTVv9f3X4bkK3.
Processing:     Value for finish
Setting:        Parameter finish to reboot
Creating:       VSphere file /export/repo/vmware_6_0_0_x86_64/vmware60vb01.cfg
install --firstdisk --overwritevmfs
network --device=vmnic0 --bootproto=static --ip=192.168.3.101 --netmask=255.255.255.0 --gateway=192.168.3.254 --nameserver=8.8.8.8 --hostname=vmware60vb01 --addvmportgroup=0
rootpw --iscrypted $1$XbUk9Exd$RiXH6oXZJTVv9f3X4bkK3.
Creating:       Menu config file /etc/netboot/pxelinux.cfg/01-08-00-27-61-b7-ad
Created:        PXE menu file /etc/netboot/pxelinux.cfg/01-08-00-27-61-b7-ad:
DEFAULT ESX
LABEL ESX
KERNEL /vmware_6_0_0_x86_64/mboot.c32
APPEND -c boot.cfg.0108002761B7AD ks=http://192.168.3.99/vmware_6_0_0_x86_64/vmware60vb01.cfg +++
IPAPPEND 1
Creating:       Boot config file /etc/netboot/boot.cfg.0108002761B7AD
Created:        Boot config file /etc/netboot/boot.cfg.0108002761B7AD:
bootstate=0
title=Loading ESXi installer
prefix=vmware_6_0_0_x86_64
timeout=5
kernel=tboot.b00
kernelopt=runweasel
modules=b.b00 --- jumpstrt.gz --- useropts.gz --- k.b00 --- chardevs.b00 --- a.b00 --- user.b00 --- uc_intel.b00 --- uc_amd.b00 --- sb.v00 --- s.v00 --- mtip32xx.v00 --- ata_pata.v00 --- ata_pata.v01 --- ata_pata.v02 --- ata_pata.v03 --- ata_pata.v04 --- ata_pata.v05 --- ata_pata.v06 --- ata_pata.v07 --- block_cc.v00 --- ehci_ehc.v00 --- elxnet.v00 --- emulex_e.v00 --- weaselin.t00 --- esx_dvfi.v00 --- ima_qla4.v00 --- ipmi_ipm.v00 --- ipmi_ipm.v01 --- ipmi_ipm.v02 --- lpfc.v00 --- lsi_mr3.v00 --- lsi_msgp.v00 --- lsu_hp_h.v00 --- lsu_lsi_.v00 --- lsu_lsi_.v01 --- lsu_lsi_.v02 --- lsu_lsi_.v03 --- lsu_lsi_.v04 --- misc_cni.v00 --- misc_dri.v00 --- net_bnx2.v00 --- net_bnx2.v01 --- net_cnic.v00 --- net_e100.v00 --- net_e100.v01 --- net_enic.v00 --- net_forc.v00 --- net_igb.v00 --- net_ixgb.v00 --- net_mlx4.v00 --- net_mlx4.v01 --- net_nx_n.v00 --- net_tg3.v00 --- net_vmxn.v00 --- nmlx4_co.v00 --- nmlx4_en.v00 --- nmlx4_rd.v00 --- nvme.v00 --- ohci_usb.v00 --- qlnative.v00 --- rste.v00 --- sata_ahc.v00 --- sata_ata.v00 --- sata_sat.v00 --- sata_sat.v01 --- sata_sat.v02 --- sata_sat.v03 --- sata_sat.v04 --- scsi_aac.v00 --- scsi_adp.v00 --- scsi_aic.v00 --- scsi_bnx.v00 --- scsi_bnx.v01 --- scsi_fni.v00 --- scsi_hps.v00 --- scsi_ips.v00 --- scsi_meg.v00 --- scsi_meg.v01 --- scsi_meg.v02 --- scsi_mpt.v00 --- scsi_mpt.v01 --- scsi_mpt.v02 --- scsi_qla.v00 --- uhci_usb.v00 --- xhci_xhc.v00 --- tools.t00 --- xorg.v00 --- imgdb.tgz --- imgpayld.tgz
build=
updated=0
Checking:
         If DHCPd configuration contains vmware60vb01
Executing:      cat /etc/inet/dhcpd4.conf | grep 'vmware60vb01'
Information:    Setting date string to 2015_07_25_09_02_53_UTC
Archiving:      File /etc/inet/dhcpd4.conf to /opt/mode/backupdhcpd4.conf.2015_07_25_09_02_53_UTC
Executing:      cp /etc/inet/dhcpd4.conf /opt/mode/backupdhcpd4.conf.2015_07_25_09_02_53_UTC
Updating:       DHCPd file /etc/inet/dhcpd4.conf
Executing:      cp /tmp/dhcp_vmware60vb01 /etc/inet/dhcpd4.conf ; rm /tmp/dhcp_vmware60vb01
Refresh:        Service svc:/network/dhcp/server:ipv4
Executing:      svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
Checking:       DHCPd is running
Executing:      svcs -l svc:/network/dhcp/server:ipv4
Output:         fmri         svc:/network/dhcp/server:ipv4
Output:         name         ISC DHCP Server
Output:         enabled      true
Output:         state        online
Output:         next_state   none
Output:         state_time   July 25, 2015 09:02:53 AM AEST
Output:         logfile      /var/svc/log/network-dhcp-server:ipv4.log
Output:         restarter    svc:/system/svc/restarter:default
Output:         contract_id  158 
Output:         manifest     /lib/svc/manifest/network/dhcp/isc-dhcp-server.xml
Output:         dependency   require_all/refresh svc:/milestone/multi-user (online)
Output:         dependency   exclude_all/none svc:/network/dhcp-server (uninitialized)
Checking:       TFTPd service boot directory configuration
Executing:      svcprop -p inetd_start/exec svc:network/tftp/udp6
Output:         /usr/sbin/in.tftpd\ -s\ /etc/netboot
Checking:       Status of service svc:/network/tftp/udp6:default
Executing:      svcs svc:/network/tftp/udp6:default |grep -v STATE
Output:         online         17:06:52 svc:/network/tftp/udp6:default
```

The following commands are run on the server that hosts the VMs.

Creating a VMware Fusion VM to install ESXi into:

```
./modest.rb --vm fusion --name vmware55u1vm01 --verbose
Information:    Running in verbose mode
Information     Running in client mode
Information:    Home directory /Users/spindler
Information:    Setting work directory to /Users/spindler/.modest
Information:    Setting temporary directory to /Users/spindler/.modest
Determining:    Default host IP
Executing:      sudo sh -c "ifconfig en0 |grep 'inet ' |awk '{print $2}'"
Output:                 inet 192.168.1.12 netmask 0xffffff00 broadcast 192.168.1.255
Information:    Setting client name to vmware55u1vm01
Information:    Not using sudo
Stopping:       Virtual Box VM vmware55u1vm01
Executing:      '/Applications/VMware Fusion.app//Contents/Library/vmrun' -T fusion stop '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm/vmware55u1vm01.vmx'
Deleting:       VMware Fusion VM vmware55u1vm01
Executing:      '/Applications/VMware Fusion.app/Contents/Library/vmrun' -T fusion deleteVM '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm/vmware55u1vm01.vmx'
Removing:       VMware Fusion VM vmware55u1vm01 directory
Executing:      cd '/Users/spindler/Documents/Virtual Machines' ; rm -rf 'vmware55u1vm01.vmwarevm'
puppet:modest spindler$ ./modest.rb -E -F -c vmware55u1vm01 -e 82:FA:F2:D7:7D:90 -v
Information:    Running in verbose mode
Information     Running in client mode
Information:    Home directory /Users/spindler
Information:    Setting work directory to /Users/spindler/.modest
Information:    Setting temporary directory to /Users/spindler/.modest
Determining:    Default host IP
Executing:      sudo sh -c "ifconfig en0 |grep 'inet ' |awk '{print $2}'"
Output:                 inet 192.168.1.12 netmask 0xffffff00 broadcast 192.168.1.255
Information:    Setting client name to vmware55u1vm01
Information:    Client ethernet MAC address is 82:FA:F2:D7:7D:90
Information:    Setting install type to text based
Information:    Not using sudo
Setting:        Architecture to x86_64
Creating:       /Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm
Executing:      mkdir -p '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm'
Information:    VMware Fusion VM vmware55u1vm01 configuration:
.encoding - "UTF-8"
config.version - "8"
virtualHW.version - "10"
vcpu.hotadd - "TRUE"
scsi0.present - "TRUE"
scsi0.virtualDev - "lsilogic"
sata0.present - "TRUE"
memsize - "4096"
mem.hotadd - "TRUE"
scsi0:0.present - "TRUE"
scsi0:0.fileName - "vmware55u1vm01.vmdk"
sata0:1.present - "FALSE"
floppy0.fileType - "device"
floppy0.fileName - ""
floppy0.clientDevice - "FALSE"
ethernet0.present - "TRUE"
ethernet0.connectionType - "hostonly"
ethernet0.virtualDev - "e1000"
ethernet0.wakeOnPcktRcv - "FALSE"
ethernet0.addressType - "static"
ethernet0.linkStatePropagation.enable - "TRUE"
usb.present - "TRUE"
ehci.present - "TRUE"
ehci.pciSlotNumber - "35"
sound.present - "TRUE"
sound.fileName - "-1"
sound.autodetect - "TRUE"
mks.enable3d - "TRUE"
pciBridge0.present - "TRUE"
pciBridge4.present - "TRUE"
pciBridge4.virtualDev - "pcieRootPort"
pciBridge4.functions - "8"
pciBridge5.present - "TRUE"
pciBridge5.virtualDev - "pcieRootPort"
pciBridge5.functions - "8"
pciBridge6.present - "TRUE"
pciBridge6.virtualDev - "pcieRootPort"
pciBridge6.functions - "8"
pciBridge7.present - "TRUE"
pciBridge7.virtualDev - "pcieRootPort"
pciBridge7.functions - "8"
vmci0.present - "TRUE"
hpet0.present - "TRUE"
usb.vbluetooth.startConnected - "TRUE"
tools.syncTime - "TRUE"
displayName - "vmware55u1vm01"
guestOS - "vmkernel5"
nvram - "vmware55u1vm01.nvram"
virtualHW.productCompatibility - "hosted"
tools.upgrade.policy - "upgradeAtPowerCycle"
powerType.powerOff - "soft"
powerType.powerOn - "soft"
powerType.suspend - "soft"
powerType.reset - "soft"
extendedConfigFile - "vmware55u1vm01.vmxf"
uuid.bios - "56"
uuid.location - "56"
replay.supported - "FALSE"
replay.filename - ""
pciBridge0.pciSlotNumber - "17"
pciBridge4.pciSlotNumber - "21"
pciBridge5.pciSlotNumber - "22"
pciBridge6.pciSlotNumber - "23"
pciBridge7.pciSlotNumber - "24"
scsi0.pciSlotNumber - "16"
usb.pciSlotNumber - "32"
ethernet0.pciSlotNumber - "33"
sound.pciSlotNumber - "34"
vmci0.pciSlotNumber - "36"
sata0.pciSlotNumber - "37"
ethernet0.generatedAddressOffset - "0"
vmci0.id - "-1176557972"
vmotion.checkpointFBSize - "134217728"
cleanShutdown - "TRUE"
softPowerOff - "FALSE"
usb:1.speed - "2"
usb:1.present - "TRUE"
usb:1.deviceType - "hub"
usb:1.port - "1"
usb:1.parent - "-1"
checkpoint.vmState - ""
sata0:1.startConnected - "FALSE"
usb:0.present - "TRUE"
usb:0.deviceType - "hid"
usb:0.port - "0"
usb:0.parent - "-1"
ethernet0.address - "82:FA:F2:D7:7D:90"
floppy0.present - "FALSE"
serial0.present - "TRUE"
serial0.fileType - "pipe"
serial0.yieldOnMsrRead - "TRUE"
serial0.startConnected - "TRUE"
serial0.fileName - "/tmp/vmware55u1vm01"
scsi0:0.redo - ""
monitor.virtual_mmu - "hardware"
monitor.virtual_exec - "hardware"
vhv.enable - "TRUE"
monitor_control.restrict_backdoor - "TRUE"
numvcpus - "2"
Creating:       VMware Fusion disk '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm/vmware55u1vm01.vmdk' for vmware55u1vm01
Executing:      cd '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm' ; '/Applications/VMware Fusion.app//Contents/Library/vmware-vdiskmanager' -c -s '12G' -a LsiLogic -t 1 '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm/vmware55u1vm01.vmdk'
VixDiskLib: Invalid configuration file parameter.  Failed to read configuration file.
Output:         Creating disk '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm/vmware55u1vm01.vmdk'
Output:         Virtual disk creation successful.

Client:     vmware55u1vm01 created with MAC address 82:FA:F2:D7:7D:90
```

Booting a VMware Fusion ESXi VM (non headless):

```
./modest.rb --vm fusion --action boot --name vmware55u1vm01 --console headless
Information:    Running in verbose mode
Information     Running in client mode
Information:    Home directory /Users/spindler
Information:    Setting work directory to /Users/spindler/.modest
Information:    Setting temporary directory to /Users/spindler/.modest
Determining:    Default host IP
Executing:      sudo sh -c "ifconfig en0 |grep 'inet ' |awk '{print $2}'"
Output:                 inet 192.168.1.12 netmask 0xffffff00 broadcast 192.168.1.255
Information:    Setting client name to vmware55u1vm01
Information:    Setting install type to X based
Information:    Not using sudo
Starting:       VM vmware55u1vm01
Executing:      '/Applications/VMware Fusion.app/Contents/Library/vmrun' -T fusion start '/Users/spindler/Documents/Virtual Machines/vmware55u1vm01.vmwarevm/vmware55u1vm01.vmx'
```

Creating a VirtualBox vSphere VM:

```
./modest.rb --action create --os vsphere --vm vbox --name vmware60vb01 --arch x86_64 --mac 08:00:27:61:B7:AD --verbose
Information:	Runing in verbose mode
Setting:	Client name to: vmware60vb01
Information:	Setting client MAC address to: 08:00:27:61:B7:AD
Information:	Setting architecture to: x86_64
Information:	Setting VM network to: hostonly
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep 'inet ' |grep -v inet6 |awk '{print $2}''
Information:	Setting VM type to vbox
Information:	Setting console mode to: text
Information:	Setting model to: vmware
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	ifconfig en0 |grep 'inet ' |grep -v inet6 |awk '{print $2}'
Getting:		Interface name of default router
Executing:	netstat -rn |grep ^default |head -1 |awk '{print $6}'
Output:		en5
Checking:	VirtualBox hostonly network exists
Executing:	VBoxManage list hostonlyifs |grep '^Name' |awk '{print $2}' |head -1
Output:		vboxnet0
Checking:	VirtualBox hostonly network vboxnet0 has address 192.168.3.254
Executing:	VBoxManage list hostonlyifs |grep 'IPAddress' |awk '{print $2}' |head -1
Output:		192.168.3.254
Getting:	Interface name of default router
Executing:	netstat -rn |grep ^default |head -1 |awk '{print $6}'
Output:		en5
Checking:	IP forwarding is enabled
Executing:	sudo sysctl -a net.inet.ip.forwarding |awk '{print $2}'
Output:		1
Checking:	Rule for IP forwarding has been created
Executing:	sudo pfctl -a '*' -sr 2>&1 |grep 'pass quick on en5'
Output:		pass quick on en5 proto udp from any to any port = 53 keep state
Output:		pass quick on en5 proto tcp from any to any port = 53 flags S/SA keep state
Enabling forwarding between en5 and vboxnet0
Enabling:	Packet filtering
Executing:	sudo pfctl -e
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo pfctl -F all -f /Users/spindler/.mode/pfctl_config
pfctl: Use of -f option, could result in flushing of rules
present in the main ruleset added by the system at startup.
See /etc/pf.conf for further details.

No ALTQ support in kernel
ALTQ related functions disabled
rules cleared
nat cleared
dummynet cleared
0 tables deleted.
1 states cleared
source tracking entries cleared
pf: statistics cleared
pf: interface flags reset
Checking:	IP forwarding is enabled
Executing:	sudo sysctl -a net.inet.ip.forwarding |awk '{print $2}'
Output:		1
Checking:	Rule for IP forwarding has been created
Executing:	sudo pfctl -a '*' -sr 2>&1 |grep 'pass quick on en5'
Output:		pass quick on en5 proto udp from any to any port = 53 keep state
Output:		pass quick on en5 proto tcp from any to any port = 53 flags S/SA keep state
Checking:	Bridged interfaces
Executing:	VBoxManage list bridgedifs
Output:		Name:            en5: DUB-1312/1332 USB 3.0 to Gigabit Ethernet
Output:		GUID:            00356e65-0000-4000-8000-ec2880a34070
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.1.19
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: ec:28:80:a3:40:70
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
Output:		GUID:            6c647761-0030-4000-8000-ca187765e37b
Output:		DHCP:            Disabled
Output:		IPAddress:       0.0.0.0
Output:		NetworkMask:     0.0.0.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: ca:18:77:65:e3:7b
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
Output:		Status:          Down
Output:		VBoxNetworkName: HostInterfaceNetworking-bridge0
Output:		
Output:		Name:            vmnet1
Output:		GUID:            656e6d76-3174-4000-8000-005056c00001
Output:		DHCP:            Disabled
Output:		IPAddress:       192.168.2.1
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
Output:		IPAddress:       192.168.32.1
Output:		NetworkMask:     255.255.255.0
Output:		IPV6Address:     
Output:		IPV6NetworkMaskPrefixLength: 0
Output:		HardwareAddress: 00:50:56:c0:00:08
Output:		MediumType:      Ethernet
Output:		Status:          Up
Output:		VBoxNetworkName: HostInterfaceNetworking-vmnet8
Checking:	VirtualBox hostonly network exists
Executing:	VBoxManage list hostonlyifs |grep '^Name' |awk '{print $2}' |head -1
Output:		vboxnet0
Checking:	VirtualBox hostonly network vboxnet0 has address 192.168.3.254
Executing:	VBoxManage list hostonlyifs |grep 'IPAddress' |awk '{print $2}' |head -1
Output:		192.168.3.254
Getting:	Interface name of default router
Executing:	netstat -rn |grep ^default |head -1 |awk '{print $6}'
Output:		en5
Checking:	IP forwarding is enabled
Executing:	sudo sysctl -a net.inet.ip.forwarding |awk '{print $2}'
Output:		1
Checking:	Rule for IP forwarding has been created
Executing:	sudo pfctl -a '*' -sr 2>&1 |grep 'pass quick on en5'
Output:		pass quick on en5 proto udp from any to any port = 53 keep state
Output:		pass quick on en5 proto tcp from any to any port = 53 flags S/SA keep state
Enabling forwarding between en5 and vboxnet0
Enabling:	Packet filtering
Executing:	sudo pfctl -e
No ALTQ support in kernel
ALTQ related functions disabled
pfctl: pf already enabled
Loading:yFilters from /Users/spindler/.mode/pfctl_config
Executing:	sudo pfctl -F all -f /Users/spindler/.mode/pfctl_config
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
Getting:	VirtualBox VM directory
Executing:	VBoxManage list systemproperties |grep 'Default machine folder' |cut -f2 -d':' |sed 's/^[         ]*//g'
Output:		/Users/spindler/VirtualBox VMs
Checking:	VM vmware60vb01 doesn't exist
Executing:	VBoxManage list vms
Output:		"sol11u03vb01" {74f87aa4-cdd1-49a6-8ca5-14af3d597557}
Registering:	VM vmware60vb01
Executing:	VBoxManage createvm --name "vmware60vb01" --ostype "Linux_64" --register
Output:		Virtual machine 'vmware60vb01' is created and registered.
Output:		UUID: 4c6e83f9-0d38-4011-87f9-0d889bde44b0
Output:		Settings file: '/Users/spindler/VirtualBox VMs/vmware60vb01/vmware60vb01.vbox'
Adding:		Controller to VirtualBox VM
Executing:	VBoxManage storagectl "vmware60vb01" --name "ide" --add "ide" --controller "PIIX4"
Creating:	VM hard disk for vmware60vb01
Executing:	VBoxManage createhd --filename "/Users/spindler/VirtualBox VMs/vmware60vb01/vmware60vb01.vdi" --size "20000"
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Output:		Medium created. UUID: 22172ca3-3478-4d42-945b-1be6b2632ff0
Attaching:	Storage "/Users/spindler/VirtualBox VMs/vmware60vb01/vmware60vb01.vdi" of type "ide" to VM vmware60vb01
Executing:	VBoxManage storageattach "vmware60vb01" --storagectl "ide" --port 0 --device 0 --type hdd --medium "/Users/spindler/VirtualBox VMs/vmware60vb01/vmware60vb01.vdi"
Adding:		Memory to VM vmware60vb01
Executing:	VBoxManage modifyvm "vmware60vb01" --memory "4096"
Adding:		Serial controller to vmware60vb01
Executing:	VBoxManage modifyvm "vmware60vb01" --uartmode1 server /tmp/vmware60vb01
Adding:		Serial Port to vmware60vb01
Executing:	VBoxManage modifyvm "vmware60vb01" --uart1 0x3F8 4
Adding:		Network vboxnet0 to vmware60vb01
Executing:	VBoxManage modifyvm vmware60vb01 --hostonlyadapter1 vboxnet0 ; VBoxManage modifyvm vmware60vb01 --nic1 hostonly
Setting:	Boot priority for vmware60vb01 to disk then network
Executing:	VBoxManage modifyvm vmware60vb01 --boot1 disk --boot2 net
Attaching:	CDROM to VM vmware60vb01
Executing:	VBoxManage storagectl "vmware60vb01" --name "cdrom" --add "sata" --controller "IntelAHCI"
Attaching:	ISO /Applications/VirtualBox.app//Contents/MacOS/VBoxGuestAdditions.iso to VM vmware60vb01
Executing:	VBoxManage storageattach "vmware60vb01" --storagectl "cdrom" --port 0 --device 0 --type dvddrive --medium "/Applications/VirtualBox.app//Contents/MacOS/VBoxGuestAdditions.iso"
Setting:	VirtualBox VM vmware60vb01 MAC address to 08:00:27:61:B7:AD
Executing:	VBoxManage modifyvm vmware60vb01 --macaddress1 08002761B7AD
Information:	Setting number of CPUs to 2
Executing:	VBoxManage modifyvm "vmware60vb01" --cpus 2
Created:	VirtualBox VM vmware60vb01 with MAC address 08:00:27:61:B7:AD
```

Another example:

```
./modest.rb --action add --method vsphere --name vmware60u01vm01 --mac 7F:00:27:61:B7:AD --ip 192.168.2.101 --service vmware_6_0_0_update01_x86_64 --verbose --defaults
Information:	Runing in verbose mode
Information:	Answering yes to all questions (accepting defaults)
Setting:	Client name to: vmware60u01vm01
Information:	Setting client IP address is 192.168.2.101
Information:	Setting client MAC address to: 7F:00:27:61:B7:AD
Information:	Setting console mode to: text
Information:	Setting model to: 
Determining:	Default host IP
Executing:	ifconfig eth0 |grep 'inet ' |head -1 |awk '{print $2}'
Output:		addr:192.168.2.100
Creating:	DHCPd configuration file /etc/inet/dhcpd4.conf
Executing:	cp /tmp/dhcpd /etc/inet/dhcpd4.conf
cp: cannot create regular file `/etc/inet/dhcpd4.conf': No such file or directory
Restarting	Service dhcpd
Executing:	service dhcpd restart
Output:		Shutting down dhcpd:                       [  OK  ]
Output:		Starting dhcpd:                            [  OK  ]
Information:	Home directory /root
Information:	Setting work directory to /opt/mode
Information:	Setting temporary directory to /opt/mode
Information:	Setting apache allow range to 192.168.2 192.168.1.0
Checking:	xinetd is installed
Executing:	rpm -q xinetd
Output:		xinetd-2.3.14-39.el6_4.x86_64
Checking:	xinetd is installed
Executing:	service xinetd status |grep dead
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
Output:		-A INPUT -p udp -m udp --dport 69 -j ACCEPT 
Checking:	dhcpd is installed
Executing:	service dhcpd status |grep dead
Checking:	httpd is installed
Executing:	rpm -q httpd
Output:		httpd-2.2.15-45.el6.x86_64
Information:	Checking firewall configuration for http on 80/tcp
Executing:	iptables --list-rules |grep tcp |grep 80
Output:		-A INPUT -p tcp -m tcp --dport 80 -j ACCEPT 
Checking:	httpd is installed
Executing:	service httpd status |grep dead
Checking:	DHCPd config for subnet entry
Executing:	cat /etc/dhcp/dhcpd.conf | grep 'subnet 192.168.2.0'
Output:		subnet 192.168.2.0 netmask 255.255.255.0 {
Checking:	tftp-server is installed
Executing:	rpm -q tftp-server
Output:		tftp-server-0.49-7.el6.x86_64
Checking:	tftp is installed
Executing:	service tftp status |grep dead
tftp: unrecognized service
Processing:	Value for ks_header
Setting:	Parameter ks_header to # kickstart file for vmware60u01vm01 2.8.5 Richard Spindler <richard@lateralblast.com.au> mode (Multi OS Deployment Engine)
Processing:	Value for vmaccepteula
Setting:	Parameter vmaccepteula to vmaccepteula
Processing:	Value for install
Setting:	Parameter install to --firstdisk --overwritevmfs
Processing:	Value for nic
Setting:	Parameter nic to vmnic0
Processing:	Value for bootproto
Setting:	Parameter bootproto to static
Processing:	Value for hostname
Setting:	Parameter hostname to vmware60u01vm01
Processing:	Value for ip
Setting:	Parameter ip to 192.168.2.101
Processing:	Value for network
Setting:	Parameter network to --device=vmnic0 --bootproto=static --ip=192.168.2.101 --netmask=255.255.255.0 --gateway=192.168.2.254 --nameserver=8.8.8.8 --hostname=vmware60u01vm01 --addvmportgroup=0
Processing:	Value for root_password
Setting:	Parameter root_password to XXXX
Processing:	Value for root_crypt
Setting:	Parameter root_crypt to $1$RcOIbfRN$Gx6XZ.fmvCdN6A29Ni0jj1
Processing:	Value for rootpw
Setting:	Parameter rootpw to --iscrypted $1$RcOIbfRN$Gx6XZ.fmvCdN6A29Ni0jj1
Processing:	Value for finish
Setting:	Parameter finish to reboot
Creating:	VSphere file /export/repo/vmware_6_0_0_update01_x86_64/vmware60u01vm01.cfg
install --firstdisk --overwritevmfs
network --device=vmnic0 --bootproto=static --ip=192.168.2.101 --netmask=255.255.255.0 --gateway=192.168.2.254 --nameserver=8.8.8.8 --hostname=vmware60u01vm01 --addvmportgroup=0
rootpw --iscrypted $1$RcOIbfRN$Gx6XZ.fmvCdN6A29Ni0jj1
Creating:	PXE boot file for vmware60u01vm01 with MAC address 7F:00:27:61:B7:AD
Executing:	cd /var/lib/tftpboot ; ln -s vmware_6_0_0_update01_x86_64/usr/share/syslinux/pxelinux.0 017F002761B7AD.pxelinux
Creating:	Menu config file /var/lib/tftpboot/pxelinux.cfg/01-7f-00-27-61-b7-ad
Created:	PXE menu file /var/lib/tftpboot/pxelinux.cfg/01-7f-00-27-61-b7-ad:
DEFAULT ESX
LABEL ESX
KERNEL /vmware_6_0_0_update01_x86_64/mboot.c32
APPEND -c boot.cfg.017F002761B7AD ks=http://192.168.2.100/vmware_6_0_0_update01_x86_64/vmware60u01vm01.cfg +++
IPAPPEND 1
Creating:	Boot config file /var/lib/tftpboot/boot.cfg.017F002761B7AD
Created:	Boot config file /var/lib/tftpboot/boot.cfg.017F002761B7AD:
bootstate=0
title=Loading ESXi installer
prefix=vmware_6_0_0_update01_x86_64
timeout=5
kernel=tboot.b00
kernelopt=runweasel
modules=b.b00 --- jumpstrt.gz --- useropts.gz --- k.b00 --- chardevs.b00 --- a.b00 --- user.b00 --- uc_intel.b00 --- uc_amd.b00 --- sb.v00 --- s.v00 --- mtip32xx.v00 --- ata_pata.v00 --- ata_pata.v01 --- ata_pata.v02 --- ata_pata.v03 --- ata_pata.v04 --- ata_pata.v05 --- ata_pata.v06 --- ata_pata.v07 --- block_cc.v00 --- ehci_ehc.v00 --- elxnet.v00 --- emulex_e.v00 --- weaselin.t00 --- esx_dvfi.v00 --- ima_qla4.v00 --- ipmi_ipm.v00 --- ipmi_ipm.v01 --- ipmi_ipm.v02 --- lpfc.v00 --- lsi_mr3.v00 --- lsi_msgp.v00 --- lsu_hp_h.v00 --- lsu_lsi_.v00 --- lsu_lsi_.v01 --- lsu_lsi_.v02 --- lsu_lsi_.v03 --- lsu_lsi_.v04 --- misc_cni.v00 --- misc_dri.v00 --- net_bnx2.v00 --- net_bnx2.v01 --- net_cnic.v00 --- net_e100.v00 --- net_e100.v01 --- net_enic.v00 --- net_forc.v00 --- net_igb.v00 --- net_ixgb.v00 --- net_mlx4.v00 --- net_mlx4.v01 --- net_nx_n.v00 --- net_tg3.v00 --- net_vmxn.v00 --- nmlx4_co.v00 --- nmlx4_en.v00 --- nmlx4_rd.v00 --- nvme.v00 --- ohci_usb.v00 --- qlnative.v00 --- rste.v00 --- sata_ahc.v00 --- sata_ata.v00 --- sata_sat.v00 --- sata_sat.v01 --- sata_sat.v02 --- sata_sat.v03 --- sata_sat.v04 --- scsi_aac.v00 --- scsi_adp.v00 --- scsi_aic.v00 --- scsi_bnx.v00 --- scsi_bnx.v01 --- scsi_fni.v00 --- scsi_hps.v00 --- scsi_ips.v00 --- scsi_meg.v00 --- scsi_meg.v01 --- scsi_meg.v02 --- scsi_mpt.v00 --- scsi_mpt.v01 --- scsi_mpt.v02 --- scsi_qla.v00 --- uhci_usb.v00 --- xhci_xhc.v00 --- tools.t00 --- xorg.v00 --- vsanheal.v00 --- imgdb.tgz --- imgpayld.tgz
build=
updated=0
Checking:
         If DHCPd configuration contains vmware60u01vm01
Executing:	cat /etc/dhcp/dhcpd.conf | grep 'vmware60u01vm01'
Information:	Setting date string to Sat_Nov_07_08_41_13_UTC_2015
Archiving:	File /etc/dhcp/dhcpd.conf to /opt/mode/backupdhcpd.conf.Sat_Nov_07_08_41_13_UTC_2015
Executing:	cp /etc/dhcp/dhcpd.conf /opt/mode/backupdhcpd.conf.Sat_Nov_07_08_41_13_UTC_2015
Updating:	DHCPd file /etc/dhcp/dhcpd.conf
Executing:	cp /tmp/dhcp_vmware60u01vm01 /etc/dhcp/dhcpd.conf ; rm /tmp/dhcp_vmware60u01vm01
Restarting	Service dhcpd
Executing:	service dhcpd restart
Output:		Shutting down dhcpd:                       [  OK  ]
Output:		Starting dhcpd:                            [  OK  ]
httpd: Could not reliably determine the server's fully qualified domain name, using 192.168.2.100 for ServerName
Output:		Starting httpd:                            [  OK  ]
Information:	Restarting Service httpd
Executing:	service httpd restart
httpd: Could not reliably determine the server's fully qualified domain name, using 192.168.2.100 for ServerName
Output:		Stopping httpd:                            [  OK  ]
Output:		Starting httpd:                            [  OK  ]
```
