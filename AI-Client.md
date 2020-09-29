
AI (Auto Install) is the OS deployment technology for Solaris 11

Client configuration commands are run on the Deployment server. Client VM
creation commands are performed on the host.

The commands are split into three types:

- Server configuration
  - Creating OS deployment repositories from the OS installation media (ISOs)
- Client creation commands
  - Client VM creation
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section deals with client related commands. For the server related commands
refer to the [AI Server Examples](AI-Server).

For client creation commands refer to either the [VirtualBox Examples](VirtualBox)
or [VMware Fusion Examples](VMware-Fusion).

AI Client Examples
------------------

Create AI client:

```
./modest.rb --action create --method ai --type client --name sol11u01vm03 -mac 00:50:56:26:92:d8 --arch i386 --ip 192.168.1.193 --service sol_11_3
```

Create AI client (use default values):

```
./modest.rb --action create --method ai --type client --name sol11u01vm03 -mac 00:50:56:26:92:d8 --arch i386 --ip 192.168.1.193 --defaults --service sol_11_3
```

Delete AI client:

```
./modest.rb --action delete --method ai --type client --name sol11u01vm03 --service sol_11_3
```

AI Client Profile Manifest
==========================

Client profile manifest:

```
<!DOCTYPE service_bundle SYSTEM "/usr/share/lib/xml/dtd/service_bundle.dtd.1">
<service_bundle type="profile" name="system configuration">
  <service version="1" name="system/config-user">
    <instance name="default" enabled="true">
      <property_group name="root_account">
        <propval type="astring" value="$1$HRkJyTBl$S4AJKT7PadiyD3.7Bmazr/" name="password"/>
        <propval type="astring" value="role" name="type"/>
        <propval type="astring" value="0" name="expire"/>
      </property_group>
      <property_group name="user_account">
        <propval type="astring" value="administrator" name="login"/>
        <propval type="astring" value="$1$v6T9cSV/$VDth0yo9S73ToBTSZ6yJs." name="password"/>
        <propval type="astring" value="System Administrator" name="description"/>
        <propval type="astring" value="/usr/bin/bash" name="shell"/>
        <propval value="101" name="uid"/>
        <propval value="10" name="gid"/>
        <propval type="astring" value="normal" name="type"/>
        <propval type="astring" value="root" name="roles"/>
        <propval type="astring" value="System Administrator" name="profiles"/>
        <propval type="astring" value="ALL=(ALL) ALL" name="sudoers"/>
        <propval type="astring" value="0" name="expire"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="system/identity">
    <instance name="node" enabled="true">
      <property_group name="config">
        <propval value="sol11u01vm03" name="nodename"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="system/console-login">
    <instance name="default" enabled="true">
      <property_group name="ttymon">
        <propval value="sun" name="terminal_type"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="system/keymap">
    <instance name="default" enabled="true">
      <property_group name="keymap">
        <propval value="US-English" name="layout"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="system/timezone">
    <instance name="default" enabled="true">
      <property_group name="timezone">
        <propval value="Australia/Victoria" name="localtime"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="system/environment">
    <instance name="default" enabled="true">
      <property_group name="environment">
        <propval value="en_US.UTF-8" name="LC_ALL"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="network/physical">
    <instance name="default" enabled="true">
      <property_group type="application" name="netcfg">
        <propval type="astring" value="DefaultFixed" name="active_ncp"/>
      </property_group>
    </instance>
  </service>
  <service type="service" version="1" name="network/install">
    <instance name="default" enabled="true">
      <property_group type="application" name="install_ipv4_interface">
        <propval type="astring" value="net0/v4" name="name"/>
        <propval type="astring" value="static" name="address_type"/>
        <propval type="net_address_v4" value="192.168.1.193" name="static_address"/>
        <propval type="net_address_v4" value="192.168.1.254" name="default_route"/>
      </property_group>
      <property_group type="application" name="install_ipv6_interface">
        <propval type="astring" value="net0/v6" name="name"/>
        <propval type="astring" value="addrconf" name="address_type"/>
        <propval type="astring" value="yes" name="stateless"/>
        <propval type="astring" value="yes" name="stateful"/>
      </property_group>
    </instance>
  </service>
  <service version="1" name="network/dns/client">
    <property_group name="config">
      <property name="nameserver">
        <net_address_list>
          <value_node value="8.8.8.8"/>
        </net_address_list>
      </property>
      <property name="search">
        <astring_list>
          <value_node value="local"/>
        </astring_list>
      </property>
    </property_group>
    <instance name="default" enabled="true"/>
  </service>
  <service version="1" name="system/name-service/switch">
    <property_group name="config">
      <propval value="files" name="default"/>
      <propval value="files dns" name="host"/>
    </property_group>
    <instance name="default" enabled="true"/>
  </service>
</service_bundle>
```

AI Client Configuration
=======================

Creating an AI client:

```
./modest.rb --action create --method ai --mode client --name sol11u01vm03 --mac 00:50:56:26:92:d8 --arch i386 -ip 192.168.1.193 --verbose --defaults
Information:    Running in verbose mode
Setting:        Work directory to /opt/modest
Determining:    Default host IP
Executing:      ipadm show-addr net0/v4 |grep net |awk '{print $4}' |cut -f1 -d'/'
Output:         192.168.1.191
Information:    Setting client name to sol11u01vm03

Root password? [ XXXX ]
Setting root_password to $1$XPn/rJET$mu4tH731y2XFNhd.47bNy1
Root account type? [ role ]
Setting root_type to role
Password expiry date (0 = next login)? [ 0 ]
Setting root_expire to 0
Account login name? [ administrator ]
Setting account_login to administrator
Account password? [ XXXX ]
Setting account_password to $1$VTOWHh.l$1CEo00oRZ2kb3DT8GWCzL1
Account description? [ System Administrator ]
Setting account_description to System Administrator
Account shell? [ /usr/bin/bash ]
Setting account_shell to /usr/bin/bash
Account UID? [ 101 ]
Setting account_uid to 101
Account GID? [ 10 ]
Setting account_gid to 10
Account type? [ normal ]
Setting account_type to normal
Account roles? [ root ]
Setting account_roles to root
Account profiles? [ System Administrator ]
Setting account_profiles to System Administrator
Account sudoers entry? [ ALL=(ALL) ALL ]
Setting account_sudoers to ALL=(ALL) ALL
Password expiry date (0 = next login)? [ 0 ]
Setting account_expire to 0
Hostname? [ sol11u01vm03 ]
Setting system_identity to sol11u01vm03
Terminal type? [ sun ]
Setting system_console to sun
System keymap? [ US-English ]
Setting system_keymap to US-English
System timezone? [ Australia/Victoria ]
Setting system_timezone to Australia/Victoria
System environment? [ en_US.UTF-8 ]
Setting system_environment to en_US.UTF-8
IPv4 interface name? [ net0/v4 ]
Setting ipv4_interface_name to net0/v4
IPv4 static address? [ 192.168.1.193 ]
Setting ipv4_static_address to 192.168.1.193
IPv4 default route? [ 192.168.1.254 ]
Setting ipv4_default_route to 192.168.1.254
IPv6 interface name? [ net0/v6 ]
Setting ipv6_interface_name to net0/v6
Nameserver? [ 8.8.8.8 ]
Setting dns_nameserver to 8.8.8.8
DNS search domain? [ local ]
Setting dns_search to local
DNS default lookup? [ files ]
Setting dns_files to files
DNS hosts lookup? [ files dns ]
Setting dns_hosts to files dns
Configuring client sol11u01vm03 with MAC address 00:50:56:26:92:d8
Determining:    Service name for i386
Executing:      installadm list |grep -v default |grep 'i386' |awk '{print $1}'
Output:         sol_11_1_i386
Creating:       Profile for client sol11u01vm03 with MAC address 00:50:56:26:92:d8
Executing:      installadm create-profile -n sol_11_1_i386 -f /opt/modest/sol11u01vm03_ai_profile.xml -p sol11u01vm03 -c mac='00:50:56:26:92:d8'
Profile sol11u01vm03 added to database.
Creating:       Client entry for sol11u01vm03 with architecture i386 and MAC address 00:50:56:26:92:d8
Executing:      installadm create-client -n sol_11_1_i386 -e 00:50:56:26:92:d8
Output:         Adding host entry for 00:50:56:26:92:D8 to local DHCP configuration.

Information:    Setting date string to Tue_Dec_24_01_53_17_UTC_2013
Archiving:      File /etc/inet/dhcpd4.conf to /opt/modest/dhcpd4.conf.Tue_Dec_24_01_53_17_UTC_2013
Executing:      cp /etc/inet/dhcpd4.conf /opt/modest/dhcpd4.conf.Tue_Dec_24_01_53_17_UTC_2013
Refresh:        Service svc:/network/dhcp/server:ipv4
Executing:      svcadm refresh svc:/network/dhcp/server:ipv4 ; sleep 5
```

AI SPARC client installation example:

```
{0} ok setenv network-boot-arguments host-ip=192.168.1.198,router-ip=192.168.1.254,subnet-mask=255.255.255.0,hostname=solaris,fil
e=http://192.168.1.191:5555/cgi-bin/wanboot-cgi
network-boot-arguments =  host-ip=192.168.1.198,router-ip=192.168.1.254,subnet-mask=255.255.255.0,hostname=solaris,file=http://19
2.168.1.191:5555/cgi-bin/wanboot-cgi
{0} ok boot net - install


SPARC Enterprise T5120, No Keyboard
Copyright (c) 1998, 2013, Oracle and/or its affiliates. All rights reserved.
OpenBoot 4.33.6.d, 16256 MB memory available, Serial #.
Ethernet address 0:14:4f:97:cb:f6, Host ID: 8497cbf6.


Boot device: /pci@0/pci@0/pci@1/pci@0/pci@2/network@0  File and args: - install
1000 Mbps full duplex Link up
<time unavailable> wanboot info: WAN boot messages->console
<time unavailable> wanboot info: configuring /pci@0/pci@0/pci@1/pci@0/pci@2/network@0

1000 Mbps full duplex Link up
<time unavailable> wanboot progress: wanbootfs: Read 368 of 368 kB (100%)
<time unavailable> wanboot info: wanbootfs: Download complete
Mon Jan 20 01:56:13 wanboot progress: miniroot: Read 243471 of 243471 kB (100%)
Mon Jan 20 01:56:13 wanboot info: miniroot: Download complete
SunOS Release 5.11 Version 11.1 64-bit
Copyright (c) 1983, 2012, Oracle and/or its affiliates. All rights reserved.
Remounting root read/write
Probing for device nodes ...
WARNING: /pci@0/pci@0/pci@2/scsi@0/sd@1,0 (sd5):
        Corrupt label; wrong magic number

Preparing network image for use
Downloading solaris.zlib
--2014-01-20 01:34:44--  http://192.168.1.191:5555/export/auto_install/sol_11_1_sparc//solaris.zlib
Connecting to 192.168.1.191:5555... connected.
HTTP request sent, awaiting response... 200 OK
Length: 133076480 (127M) [text/plain]
Saving to: `/tmp/solaris.zlib'

100%[======================================>] 133,076,480 6.37M/s   in 18s

2014-01-20 01:35:02 (7.06 MB/s) - `/tmp/solaris.zlib' saved [133076480/133076480]

Downloading solarismisc.zlib
--2014-01-20 01:35:02--  http://192.168.1.191:5555/export/auto_install/sol_11_1_sparc//solarismisc.zlib
Connecting to 192.168.1.191:5555... connected.
HTTP request sent, awaiting response... 200 OK
Length: 11808768 (11M) [text/plain]
Saving to: `/tmp/solarismisc.zlib'

100%[======================================>] 11,808,768  7.42M/s   in 1.5s

2014-01-20 01:35:03 (7.42 MB/s) - `/tmp/solarismisc.zlib' saved [11808768/11808768]

Downloading .image_info
--2014-01-20 01:35:03--  http://192.168.1.191:5555/export/auto_install/sol_11_1_sparc//.image_info
Connecting to 192.168.1.191:5555... connected.
HTTP request sent, awaiting response... 200 OK
Length: 81 [text/plain]
Saving to: `/tmp/.image_info'

100%[======================================>] 81          --.-K/s   in 0s

2014-01-20 01:35:03 (1.81 MB/s) - `/tmp/.image_info' saved [81/81]

Done mounting image
Configuring devices.
Hostname: solaris
Service discovery phase initiated
Service name to look up: sol_11_1_sparc
Jan 20 01:35:39 solaris cmlb: WARNING: /pci@0/pci@0/pci@2/scsi@0/sd@1,0 (sd5):
Jan 20 01:35:39 solaris         Corrupt label; wrong magic number
Jan 20 01:35:39 solaris cmlb: WARNING: /pci@0/pci@0/pci@2/scsi@0/sd@1,0 (sd5):
Jan 20 01:35:39 solaris         Corrupt label; wrong magic number
Jan 20 01:35:39 solaris cmlb: WARNING: /pci@0/pci@0/pci@2/scsi@0/sd@1,0 (sd5):
Jan 20 01:35:39 solaris         Corrupt label; wrong magic number
Service discovery over multicast DNS failed
Service sol_11_1_sparc located at 192.168.1.191:5555 will be used
Service discovery finished successfully
Process of obtaining install manifest initiated
Using the install manifest obtained via service discovery

Automated Installation started

solaris console login: The progress of the Automated Installation will be output to the console
Detailed logging is in the logfile at /system/volatile/install_log
Press RETURN to get a login prompt at any time.

01:36:04    Using XML Manifest: /system/volatile/ai.xml
01:36:04    Using profile specification: /system/volatile/profile
01:36:04    Using service list file: /var/run/service_list
01:36:04    Starting installation.
01:36:04    0% Preparing for Installation
01:36:04    100% manifest-parser completed.
01:36:05    0% Preparing for Installation
01:36:05    1% Preparing for Installation
01:36:05    2% Preparing for Installation
01:36:05    3% Preparing for Installation
01:36:05    4% Preparing for Installation
01:36:09    7% target-discovery completed.
01:36:09    Selected Disk(s) : c3t0d0
01:36:09    13% target-selection completed.
01:36:09    17% ai-configuration completed.
01:36:10    19% var-share-dataset completed.
01:36:33    21% target-instantiation completed.
01:36:33    21% Beginning IPS transfer
01:36:33    Creating IPS image
01:36:41     Startup: Retrieving catalog 'solaris' ... Done
01:36:47     Startup: Caching catalogs ... Done
01:36:47     Startup: Refreshing catalog 'solaris' ... Done
01:36:47    Installing packages from:
01:36:47        solaris
01:36:47            origin:  http://192.168.1.191:10081/
01:36:48     Startup: Refreshing catalog 'solaris' ... Done
01:37:02    Planning: Solver setup ... Done
01:37:03    Planning: Running solver ... Done
01:37:03    Planning: Finding local manifests ... Done
01:37:04    Planning: Fetching manifests:   0/472  0% complete
01:37:31    Planning: Fetching manifests: 100/472  21% complete
01:37:54    Planning: Fetching manifests: 200/472  42% complete
01:38:20    Planning: Fetching manifests: 300/472  63% complete
01:38:47    Planning: Fetching manifests: 400/472  84% complete
01:39:00    Planning: Fetching manifests: 472/472  100% complete
01:40:09    Planning: Package planning ... Done
01:40:13    Planning: Merging actions ... Done
01:40:39    Planning: Checking for conflicting actions ... Done
01:40:56    Planning: Consolidating action changes ... Done
01:41:04    Planning: Evaluating mediators ... Done
01:41:18    Planning: Planning completed in 270.18 seconds
01:41:18    Please review the licenses for the following packages post-install:
01:41:18      runtime/java/jre-7                       (automatically accepted)
01:41:18      consolidation/osnet/osnet-incorporation  (automatically accepted,
01:41:18                                                not displayed)
01:41:18    Package licenses may be viewed using the command:
01:41:18      pkg info --license <pkg_fmri>
01:41:22    Download:     0/77616 items    0.0/922.0MB  0% complete
01:41:27    Download:   753/77616 items    6.1/922.0MB  0% complete (1.2M/s)
01:41:32    Download:  1387/77616 items    7.2/922.0MB  0% complete (773k/s)
01:41:37    Download:  2165/77616 items    9.5/922.0MB  1% complete (346k/s)
01:41:42    Download:  2780/77616 items   10.9/922.0MB  1% complete (367k/s)
01:41:47    Download:  3378/77616 items   15.7/922.0MB  1% complete (628k/s)
01:41:52    Download:  4013/77616 items   23.9/922.0MB  2% complete (1.3M/s)
01:41:57    Download:  4564/77616 items   28.5/922.0MB  3% complete (1.3M/s)
01:42:02    Download:  5157/77616 items   37.9/922.0MB  4% complete (1.4M/s)
01:42:07    Download:  5615/77616 items   54.3/922.0MB  5% complete (2.6M/s)
01:42:12    Download:  6190/77616 items   63.9/922.0MB  6% complete (2.6M/s)
01:42:17    Download:  6784/77616 items   76.9/922.0MB  8% complete (2.2M/s)
01:42:23    Download:  7419/77616 items   82.7/922.0MB  8% complete (1.9M/s)
01:42:28    Download:  8146/77616 items   88.8/922.0MB  9% complete (1.2M/s)
01:42:33    Download:  8703/77616 items   95.1/922.0MB  10% complete (1.3M/s)
01:42:38    Download:  9873/77616 items   95.9/922.0MB  10% complete (739k/s)
01:42:43    Download: 11123/77616 items   97.1/922.0MB  10% complete (208k/s)
01:42:48    Download: 11932/77616 items  105.0/922.0MB  11% complete (908k/s)
01:42:53    Download: 12646/77616 items  109.6/922.0MB  11% complete (1.2M/s)
01:42:58    Download: 13395/77616 items  115.5/922.0MB  12% complete (1010k/s)
01:43:03    Download: 13929/77616 items  128.0/922.0MB  13% complete (1.8M/s)
01:43:08    Download: 14498/77616 items  137.1/922.0MB  14% complete (2.3M/s)
01:43:13    Download: 15081/77616 items  144.0/922.0MB  15% complete (1.6M/s)
01:43:18    Download: 15809/77616 items  147.3/922.0MB  15% complete (1.0M/s)
01:43:23    Download: 16277/77616 items  149.2/922.0MB  16% complete (693k/s)
01:43:28    Download: 17002/77616 items  151.9/922.0MB  16% complete (436k/s)
01:43:33    Download: 17777/77616 items  154.8/922.0MB  16% complete (586k/s)
01:43:38    Download: 18538/77616 items  157.7/922.0MB  17% complete (590k/s)
01:43:43    Download: 19277/77616 items  160.5/922.0MB  17% complete (585k/s)
01:43:48    Download: 19974/77616 items  163.4/922.0MB  17% complete (586k/s)
01:43:53    Download: 20677/77616 items  166.3/922.0MB  18% complete (598k/s)
01:43:58    Download: 21477/77616 items  169.5/922.0MB  18% complete (625k/s)
01:44:03    Download: 22042/77616 items  174.3/922.0MB  18% complete (786k/s)
01:44:08    Download: 22811/77616 items  187.9/922.0MB  20% complete (1.8M/s)
01:44:13    Download: 23405/77616 items  198.7/922.0MB  21% complete (2.4M/s)
01:44:18    Download: 23625/77616 items  224.1/922.0MB  24% complete (3.6M/s)
01:44:23    Download: 24041/77616 items  243.5/922.0MB  26% complete (4.4M/s)
01:44:29    Download: 24554/77616 items  254.7/922.0MB  27% complete (4.0M/s)
01:44:38    Download: 24554/77616 items  254.7/922.0MB  27% complete
01:44:43    Download: 24659/77616 items  285.1/922.0MB  30% complete (6.1M/s)
01:44:48    Download: 24768/77616 items  301.4/922.0MB  32% complete (4.7M/s)
01:44:57    Download: 24864/77616 items  312.3/922.0MB  33% complete (4.8M/s)
01:45:02    Download: 25484/77616 items  316.8/922.0MB  34% complete (958k/s)
01:45:07    Download: 26165/77616 items  322.3/922.0MB  34% complete (1.0M/s)
01:45:12    Download: 26894/77616 items  326.0/922.0MB  35% complete (947k/s)
01:45:17    Download: 27629/77616 items  330.3/922.0MB  35% complete (818k/s)
01:45:22    Download: 28193/77616 items  333.7/922.0MB  36% complete (781k/s)
01:45:27    Download: 28892/77616 items  337.3/922.0MB  36% complete (713k/s)
01:45:44    Download: 29220/77616 items  340.9/922.0MB  36% complete (949k/s)
01:45:49    Download: 29782/77616 items  341.8/922.0MB  37% complete (191k/s)
01:45:54    Download: 30423/77616 items  342.9/922.0MB  37% complete (206k/s)
01:45:59    Download: 31121/77616 items  343.2/922.0MB  37% complete (138k/s)
01:46:04    Download: 31821/77616 items  343.5/922.0MB  37% complete (57.5k/s)
01:46:09    Download: 32489/77616 items  343.7/922.0MB  37% complete (54.2k/s)
01:46:14    Download: 33209/77616 items  344.1/922.0MB  37% complete (57.5k/s)
01:46:19    Download: 33915/77616 items  344.3/922.0MB  37% complete (62.7k/s)
01:46:24    Download: 34648/77616 items  344.6/922.0MB  37% complete (61.1k/s)
01:46:29    Download: 35411/77616 items  344.9/922.0MB  37% complete (57.1k/s)
01:46:34    Download: 36121/77616 items  345.2/922.0MB  37% complete (61.1k/s)
01:46:39    Download: 36841/77616 items  345.5/922.0MB  37% complete (64.7k/s)
01:46:44    Download: 37602/77616 items  345.8/922.0MB  37% complete (58.0k/s)
01:46:49    Download: 38307/77616 items  346.3/922.0MB  37% complete (75.9k/s)
01:46:54    Download: 39021/77616 items  346.7/922.0MB  37% complete (91.5k/s)
01:46:59    Download: 39728/77616 items  347.0/922.0MB  37% complete (80.2k/s)
01:47:04    Download: 40421/77616 items  347.3/922.0MB  37% complete (63.7k/s)
01:47:09    Download: 41141/77616 items  347.5/922.0MB  37% complete (51.2k/s)
01:47:14    Download: 41721/77616 items  352.1/922.0MB  38% complete (444k/s)
01:47:19    Download: 42233/77616 items  358.0/922.0MB  38% complete (1.0M/s)
01:47:24    Download: 42753/77616 items  365.4/922.0MB  39% complete (1.3M/s)
01:47:30    Download: 42903/77616 items  372.0/922.0MB  40% complete (1.5M/s)
01:47:35    Download: 43403/77616 items  373.3/922.0MB  40% complete (685k/s)
01:47:40    Download: 44054/77616 items  375.4/922.0MB  40% complete (345k/s)
01:47:45    Download: 44543/77616 items  377.3/922.0MB  40% complete (410k/s)
01:47:50    Download: 45354/77616 items  380.6/922.0MB  41% complete (654k/s)
01:47:55    Download: 46093/77616 items  383.7/922.0MB  41% complete (654k/s)
01:48:00    Download: 46690/77616 items  386.6/922.0MB  41% complete (668k/s)
01:48:05    Download: 47367/77616 items  386.9/922.0MB  41% complete (320k/s)
01:48:10    Download: 48006/77616 items  387.8/922.0MB  42% complete (118k/s)
01:48:15    Download: 48548/77616 items  389.9/922.0MB  42% complete (310k/s)
01:48:20    Download: 49183/77616 items  391.5/922.0MB  42% complete (374k/s)
01:48:25    Download: 49923/77616 items  399.7/922.0MB  43% complete (990k/s)
01:48:30    Download: 50428/77616 items  406.9/922.0MB  44% complete (1.6M/s)
01:48:35    Download: 50962/77616 items  408.0/922.0MB  44% complete (852k/s)
01:48:41    Download: 51492/77616 items  411.6/922.0MB  44% complete (513k/s)
01:48:46    Download: 52558/77616 items  414.3/922.0MB  44% complete (640k/s)
01:48:51    Download: 53437/77616 items  417.6/922.0MB  45% complete (628k/s)
01:48:56    Download: 53912/77616 items  429.0/922.0MB  46% complete (1.4M/s)
01:49:08    Download: 54020/77616 items  431.0/922.0MB  46% complete (1.6M/s)
01:49:13    Download: 54939/77616 items  435.6/922.0MB  47% complete (984k/s)
01:49:18    Download: 56217/77616 items  438.7/922.0MB  47% complete (819k/s)
01:49:23    Download: 57306/77616 items  444.7/922.0MB  48% complete (952k/s)
01:49:28    Download: 58423/77616 items  449.2/922.0MB  48% complete (1.1M/s)
01:49:33    Download: 59191/77616 items  455.3/922.0MB  49% complete (1.1M/s)
01:49:38    Download: 59677/77616 items  460.6/922.0MB  49% complete (1.1M/s)
01:49:43    Download: 60160/77616 items  464.8/922.0MB  50% complete (963k/s)
01:49:48    Download: 60715/77616 items  471.9/922.0MB  51% complete (1.2M/s)
01:49:53    Download: 61044/77616 items  498.6/922.0MB  54% complete (3.4M/s)
01:49:58    Download: 61081/77616 items  521.3/922.0MB  56% complete (5.0M/s)
01:50:03    Download: 61139/77616 items  554.5/922.0MB  60% complete (5.6M/s)
01:50:08    Download: 61181/77616 items  576.9/922.0MB  62% complete (5.6M/s)
01:50:13    Download: 61240/77616 items  613.7/922.0MB  66% complete (5.9M/s)
01:50:19    Download: 61281/77616 items  640.1/922.0MB  69% complete (6.3M/s)
01:50:24    Download: 61329/77616 items  668.2/922.0MB  72% complete (5.9M/s)
01:50:29    Download: 61382/77616 items  696.8/922.0MB  75% complete (5.7M/s)
01:50:34    Download: 61440/77616 items  731.4/922.0MB  79% complete (6.4M/s)
01:50:39    Download: 61488/77616 items  759.3/922.0MB  82% complete (6.3M/s)
01:50:45    Download: 61535/77616 items  793.6/922.0MB  86% complete (6.2M/s)
01:50:51    Download: 61574/77616 items  804.6/922.0MB  87% complete (4.6M/s)
01:51:04    Download: 61579/77616 items  804.6/922.0MB  87% complete (4.6M/s)
01:51:20    Download: 61582/77616 items  804.6/922.0MB  87% complete (4.6M/s)
01:51:25    Download: 61925/77616 items  815.8/922.0MB  88% complete (2.5M/s)
01:51:31    Download: 62349/77616 items  828.0/922.0MB  89% complete (2.4M/s)
01:51:36    Download: 62887/77616 items  831.6/922.0MB  90% complete (1.6M/s)
01:51:41    Download: 63115/77616 items  848.5/922.0MB  92% complete (2.1M/s)
01:51:46    Download: 63726/77616 items  851.7/922.0MB  92% complete (2.0M/s)
01:51:51    Download: 64266/77616 items  858.9/922.0MB  93% complete (1.1M/s)
01:51:56    Download: 64901/77616 items  863.4/922.0MB  93% complete (1.2M/s)
01:52:01    Download: 65454/77616 items  868.2/922.0MB  94% complete (947k/s)
01:52:06    Download: 66102/77616 items  870.1/922.0MB  94% complete (684k/s)
01:52:11    Download: 66740/77616 items  873.0/922.0MB  94% complete (488k/s)
01:52:16    Download: 67215/77616 items  880.0/922.0MB  95% complete (1.0M/s)
01:52:22    Download: 67679/77616 items  883.3/922.0MB  95% complete (1.0M/s)
01:52:27    Download: 68098/77616 items  884.6/922.0MB  95% complete (435k/s)
01:52:33    Download: 68425/77616 items  885.8/922.0MB  96% complete (320k/s)
01:52:38    Download: 69603/77616 items  886.4/922.0MB  96% complete (144k/s)
01:52:43    Download: 71287/77616 items  887.0/922.0MB  96% complete (125k/s)
01:52:48    Download: 72204/77616 items  888.6/922.0MB  96% complete (228k/s)
01:52:53    Download: 72768/77616 items  892.7/922.0MB  96% complete (563k/s)
01:52:58    Download: 73209/77616 items  898.0/922.0MB  97% complete (999k/s)
01:53:03    Download: 73654/77616 items  901.1/922.0MB  97% complete (816k/s)
01:53:08    Download: 74091/77616 items  904.3/922.0MB  98% complete (662k/s)
01:53:13    Download: 74469/77616 items  908.0/922.0MB  98% complete (866k/s)
01:53:18    Download: 75014/77616 items  911.5/922.0MB  98% complete (702k/s)
01:53:23    Download: 75436/77616 items  913.8/922.0MB  99% complete (654k/s)
01:53:28    Download: 75976/77616 items  916.5/922.0MB  99% complete (529k/s)
01:53:33    Download: 76646/77616 items  918.5/922.0MB  99% complete (548k/s)
01:53:38    Download: 77260/77616 items  921.0/922.0MB  99% complete (434k/s)
01:53:41    Download: Completed 921.96 MB in 739.08 seconds (1.2M/s)
01:54:48     Actions:      1/107596 actions (Installing new actions)
01:54:53     Actions:  11830/107596 actions (Installing new actions)
01:54:58     Actions:  13191/107596 actions (Installing new actions)
01:55:03     Actions:  14128/107596 actions (Installing new actions)
01:55:08     Actions:  15128/107596 actions (Installing new actions)
01:55:13     Actions:  16081/107596 actions (Installing new actions)
01:55:18     Actions:  17135/107596 actions (Installing new actions)
01:55:23     Actions:  17951/107596 actions (Installing new actions)
01:55:28     Actions:  18994/107596 actions (Installing new actions)
01:55:33     Actions:  20383/107596 actions (Installing new actions)
01:55:38     Actions:  22069/107596 actions (Installing new actions)
01:55:43     Actions:  22612/107596 actions (Installing new actions)
01:55:48     Actions:  22925/107596 actions (Installing new actions)
01:55:53     Actions:  23074/107596 actions (Installing new actions)
01:55:58     Actions:  23444/107596 actions (Installing new actions)
01:56:03     Actions:  23832/107596 actions (Installing new actions)
01:56:08     Actions:  24227/107596 actions (Installing new actions)
01:56:13     Actions:  24622/107596 actions (Installing new actions)
01:56:18     Actions:  24987/107596 actions (Installing new actions)
01:56:23     Actions:  25445/107596 actions (Installing new actions)
01:56:28     Actions:  25882/107596 actions (Installing new actions)
01:56:33     Actions:  26272/107596 actions (Installing new actions)
01:56:38     Actions:  26599/107596 actions (Installing new actions)
01:56:43     Actions:  27001/107596 actions (Installing new actions)
01:56:48     Actions:  27371/107596 actions (Installing new actions)
01:56:53     Actions:  27738/107596 actions (Installing new actions)
01:56:58     Actions:  28137/107596 actions (Installing new actions)
01:57:03     Actions:  28513/107596 actions (Installing new actions)
01:57:08     Actions:  28860/107596 actions (Installing new actions)
01:57:13     Actions:  29210/107596 actions (Installing new actions)
01:57:18     Actions:  29708/107596 actions (Installing new actions)
01:57:23     Actions:  30262/107596 actions (Installing new actions)
01:57:28     Actions:  30833/107596 actions (Installing new actions)
01:57:33     Actions:  31377/107596 actions (Installing new actions)
01:57:38     Actions:  31742/107596 actions (Installing new actions)
01:57:43     Actions:  32177/107596 actions (Installing new actions)
01:57:48     Actions:  32219/107596 actions (Installing new actions)
01:57:54     Actions:  32238/107596 actions (Installing new actions)
01:57:59     Actions:  32257/107596 actions (Installing new actions)
01:58:04     Actions:  32651/107596 actions (Installing new actions)
01:58:09     Actions:  33198/107596 actions (Installing new actions)
01:58:15     Actions:  33318/107596 actions (Installing new actions)
01:58:20     Actions:  33338/107596 actions (Installing new actions)
01:58:25     Actions:  33355/107596 actions (Installing new actions)
01:58:30     Actions:  33376/107596 actions (Installing new actions)
01:58:36     Actions:  33390/107596 actions (Installing new actions)
01:58:42     Actions:  33410/107596 actions (Installing new actions)
01:58:47     Actions:  33440/107596 actions (Installing new actions)
01:58:52     Actions:  33463/107596 actions (Installing new actions)
01:58:57     Actions:  33479/107596 actions (Installing new actions)
01:59:02     Actions:  33501/107596 actions (Installing new actions)
01:59:08     Actions:  33520/107596 actions (Installing new actions)
01:59:13     Actions:  33553/107596 actions (Installing new actions)
01:59:19     Actions:  33568/107596 actions (Installing new actions)
01:59:24     Actions:  33590/107596 actions (Installing new actions)
01:59:30     Actions:  33608/107596 actions (Installing new actions)
01:59:35     Actions:  33627/107596 actions (Installing new actions)
01:59:40     Actions:  33650/107596 actions (Installing new actions)
01:59:46     Actions:  33667/107596 actions (Installing new actions)
01:59:51     Actions:  33684/107596 actions (Installing new actions)
01:59:56     Actions:  33704/107596 actions (Installing new actions)
02:00:02     Actions:  33734/107596 actions (Installing new actions)
02:00:08     Actions:  33757/107596 actions (Installing new actions)
02:00:13     Actions:  33777/107596 actions (Installing new actions)
02:00:19     Actions:  33797/107596 actions (Installing new actions)
02:00:24     Actions:  33848/107596 actions (Installing new actions)
02:00:29     Actions:  34341/107596 actions (Installing new actions)
02:00:34     Actions:  34661/107596 actions (Installing new actions)
02:00:39     Actions:  35155/107596 actions (Installing new actions)
02:00:44     Actions:  35602/107596 actions (Installing new actions)
02:00:49     Actions:  36077/107596 actions (Installing new actions)
02:00:54     Actions:  36554/107596 actions (Installing new actions)
02:00:59     Actions:  37032/107596 actions (Installing new actions)
02:01:04     Actions:  37499/107596 actions (Installing new actions)
02:01:09     Actions:  37933/107596 actions (Installing new actions)
02:01:14     Actions:  38389/107596 actions (Installing new actions)
02:01:19     Actions:  38798/107596 actions (Installing new actions)
02:01:24     Actions:  39208/107596 actions (Installing new actions)
02:01:29     Actions:  39603/107596 actions (Installing new actions)
02:01:34     Actions:  40047/107596 actions (Installing new actions)
02:01:39     Actions:  40451/107596 actions (Installing new actions)
02:01:44     Actions:  40861/107596 actions (Installing new actions)
02:01:49     Actions:  41208/107596 actions (Installing new actions)
02:01:54     Actions:  41800/107596 actions (Installing new actions)
02:01:59     Actions:  42456/107596 actions (Installing new actions)
02:02:04     Actions:  43091/107596 actions (Installing new actions)
02:02:09     Actions:  43650/107596 actions (Installing new actions)
02:02:14     Actions:  44144/107596 actions (Installing new actions)
02:02:19     Actions:  44740/107596 actions (Installing new actions)
02:02:24     Actions:  45382/107596 actions (Installing new actions)
02:02:29     Actions:  45979/107596 actions (Installing new actions)
02:02:34     Actions:  46397/107596 actions (Installing new actions)
02:02:39     Actions:  46658/107596 actions (Installing new actions)
02:02:44     Actions:  47062/107596 actions (Installing new actions)
02:02:49     Actions:  47708/107596 actions (Installing new actions)
02:02:54     Actions:  48160/107596 actions (Installing new actions)
02:02:59     Actions:  48507/107596 actions (Installing new actions)
02:03:04     Actions:  48936/107596 actions (Installing new actions)
02:03:09     Actions:  49483/107596 actions (Installing new actions)
02:03:14     Actions:  50116/107596 actions (Installing new actions)
02:03:19     Actions:  50637/107596 actions (Installing new actions)
02:03:24     Actions:  51087/107596 actions (Installing new actions)
02:03:29     Actions:  51580/107596 actions (Installing new actions)
02:03:34     Actions:  51990/107596 actions (Installing new actions)
02:03:39     Actions:  52401/107596 actions (Installing new actions)
02:03:44     Actions:  52816/107596 actions (Installing new actions)
02:03:49     Actions:  53318/107596 actions (Installing new actions)
02:03:54     Actions:  53810/107596 actions (Installing new actions)
02:03:59     Actions:  54202/107596 actions (Installing new actions)
02:04:04     Actions:  54730/107596 actions (Installing new actions)
02:04:09     Actions:  55272/107596 actions (Installing new actions)
02:04:14     Actions:  55806/107596 actions (Installing new actions)
02:04:19     Actions:  56264/107596 actions (Installing new actions)
02:04:24     Actions:  56691/107596 actions (Installing new actions)
02:04:29     Actions:  57161/107596 actions (Installing new actions)
02:04:34     Actions:  57639/107596 actions (Installing new actions)
02:04:39     Actions:  58158/107596 actions (Installing new actions)
02:04:44     Actions:  58651/107596 actions (Installing new actions)
02:04:49     Actions:  59055/107596 actions (Installing new actions)
02:04:54     Actions:  59432/107596 actions (Installing new actions)
02:04:59     Actions:  59884/107596 actions (Installing new actions)
02:05:04     Actions:  60336/107596 actions (Installing new actions)
02:05:09     Actions:  60789/107596 actions (Installing new actions)
02:05:14     Actions:  61242/107596 actions (Installing new actions)
02:05:19     Actions:  61733/107596 actions (Installing new actions)
02:05:24     Actions:  62022/107596 actions (Installing new actions)
02:05:29     Actions:  62385/107596 actions (Installing new actions)
02:05:34     Actions:  62894/107596 actions (Installing new actions)
02:05:39     Actions:  63398/107596 actions (Installing new actions)
02:05:44     Actions:  63804/107596 actions (Installing new actions)
02:05:49     Actions:  64309/107596 actions (Installing new actions)
02:05:54     Actions:  64874/107596 actions (Installing new actions)
02:05:59     Actions:  65343/107596 actions (Installing new actions)
02:06:04     Actions:  65748/107596 actions (Installing new actions)
02:06:09     Actions:  66102/107596 actions (Installing new actions)
02:06:14     Actions:  66478/107596 actions (Installing new actions)
02:06:19     Actions:  66710/107596 actions (Installing new actions)
02:06:25     Actions:  66728/107596 actions (Installing new actions)
02:06:30     Actions:  66825/107596 actions (Installing new actions)
02:06:35     Actions:  67135/107596 actions (Installing new actions)
02:06:40     Actions:  67610/107596 actions (Installing new actions)
02:06:48     Actions:  67773/107596 actions (Installing new actions)
02:06:55     Actions:  67849/107596 actions (Installing new actions)
02:07:00     Actions:  67900/107596 actions (Installing new actions)
02:07:05     Actions:  68421/107596 actions (Installing new actions)
02:07:10     Actions:  68700/107596 actions (Installing new actions)
02:07:15     Actions:  69142/107596 actions (Installing new actions)
02:07:20     Actions:  69484/107596 actions (Installing new actions)
02:07:25     Actions:  69890/107596 actions (Installing new actions)
02:07:30     Actions:  70367/107596 actions (Installing new actions)
02:07:35     Actions:  70739/107596 actions (Installing new actions)
02:07:40     Actions:  71194/107596 actions (Installing new actions)
02:07:45     Actions:  71568/107596 actions (Installing new actions)
02:07:50     Actions:  71898/107596 actions (Installing new actions)
02:07:55     Actions:  72293/107596 actions (Installing new actions)
02:08:00     Actions:  72684/107596 actions (Installing new actions)
02:08:05     Actions:  73114/107596 actions (Installing new actions)
02:08:10     Actions:  73604/107596 actions (Installing new actions)
02:08:15     Actions:  74086/107596 actions (Installing new actions)
02:08:20     Actions:  74537/107596 actions (Installing new actions)
02:08:25     Actions:  74999/107596 actions (Installing new actions)
02:08:30     Actions:  75474/107596 actions (Installing new actions)
02:08:35     Actions:  75929/107596 actions (Installing new actions)
02:08:40     Actions:  76399/107596 actions (Installing new actions)
02:08:45     Actions:  76861/107596 actions (Installing new actions)
02:08:50     Actions:  77332/107596 actions (Installing new actions)
02:08:55     Actions:  77819/107596 actions (Installing new actions)
02:09:00     Actions:  78296/107596 actions (Installing new actions)
02:09:05     Actions:  78716/107596 actions (Installing new actions)
02:09:10     Actions:  79052/107596 actions (Installing new actions)
02:09:15     Actions:  79345/107596 actions (Installing new actions)
02:09:20     Actions:  79850/107596 actions (Installing new actions)
02:09:25     Actions:  80210/107596 actions (Installing new actions)
02:09:30     Actions:  80497/107596 actions (Installing new actions)
02:09:35     Actions:  80824/107596 actions (Installing new actions)
02:09:40     Actions:  81154/107596 actions (Installing new actions)
02:09:45     Actions:  81479/107596 actions (Installing new actions)
02:09:50     Actions:  81839/107596 actions (Installing new actions)
02:09:55     Actions:  82167/107596 actions (Installing new actions)
02:10:00     Actions:  82522/107596 actions (Installing new actions)
02:10:05     Actions:  82879/107596 actions (Installing new actions)
02:10:10     Actions:  83219/107596 actions (Installing new actions)
02:10:15     Actions:  83581/107596 actions (Installing new actions)
02:10:20     Actions:  83849/107596 actions (Installing new actions)
02:10:25     Actions:  84131/107596 actions (Installing new actions)
02:10:30     Actions:  84454/107596 actions (Installing new actions)
02:10:35     Actions:  84788/107596 actions (Installing new actions)
02:10:41     Actions:  85101/107596 actions (Installing new actions)
02:10:46     Actions:  85429/107596 actions (Installing new actions)
02:10:51     Actions:  85763/107596 actions (Installing new actions)
02:10:56     Actions:  86087/107596 actions (Installing new actions)
02:11:01     Actions:  86419/107596 actions (Installing new actions)
02:11:06     Actions:  86738/107596 actions (Installing new actions)
02:11:11     Actions:  87047/107596 actions (Installing new actions)
02:11:16     Actions:  87379/107596 actions (Installing new actions)
02:11:21     Actions:  87678/107596 actions (Installing new actions)
02:11:26     Actions:  88012/107596 actions (Installing new actions)
02:11:31     Actions:  88319/107596 actions (Installing new actions)
02:11:36     Actions:  88628/107596 actions (Installing new actions)
02:11:41     Actions:  88951/107596 actions (Installing new actions)
02:11:46     Actions:  89245/107596 actions (Installing new actions)
02:11:51     Actions:  89554/107596 actions (Installing new actions)
02:11:56     Actions:  89869/107596 actions (Installing new actions)
02:12:01     Actions:  90191/107596 actions (Installing new actions)
02:12:06     Actions:  90500/107596 actions (Installing new actions)
02:12:11     Actions:  90805/107596 actions (Installing new actions)
02:12:16     Actions:  91105/107596 actions (Installing new actions)
02:12:21     Actions:  91424/107596 actions (Installing new actions)
02:12:26     Actions:  91730/107596 actions (Installing new actions)
02:12:31     Actions:  92033/107596 actions (Installing new actions)
02:12:36     Actions:  92329/107596 actions (Installing new actions)
02:12:41     Actions:  92635/107596 actions (Installing new actions)
02:12:46     Actions:  92924/107596 actions (Installing new actions)
02:12:51     Actions:  93216/107596 actions (Installing new actions)
02:12:56     Actions:  93530/107596 actions (Installing new actions)
02:13:01     Actions:  93822/107596 actions (Installing new actions)
02:13:06     Actions:  94116/107596 actions (Installing new actions)
02:13:11     Actions:  94387/107596 actions (Installing new actions)
02:13:16     Actions:  94677/107596 actions (Installing new actions)
02:13:21     Actions:  94956/107596 actions (Installing new actions)
02:13:26     Actions:  95218/107596 actions (Installing new actions)
02:13:31     Actions:  95492/107596 actions (Installing new actions)
02:13:36     Actions:  95768/107596 actions (Installing new actions)
02:13:41     Actions:  96046/107596 actions (Installing new actions)
02:13:46     Actions:  96338/107596 actions (Installing new actions)
02:13:51     Actions:  96606/107596 actions (Installing new actions)
02:13:56     Actions:  96874/107596 actions (Installing new actions)
02:14:01     Actions:  97152/107596 actions (Installing new actions)
02:14:06     Actions:  97425/107596 actions (Installing new actions)
02:14:11     Actions:  97708/107596 actions (Installing new actions)
02:14:16     Actions:  97990/107596 actions (Installing new actions)
02:14:21     Actions: 100181/107596 actions (Installing new actions)
02:14:26     Actions: 102329/107596 actions (Installing new actions)
02:14:31     Actions: 105247/107596 actions (Installing new actions)
02:14:41     Actions: 105874/107596 actions (Installing new actions)
02:14:46     Actions: 105980/107596 actions (Installing new actions)
02:14:51     Actions: 106051/107596 actions (Installing new actions)
02:14:56     Actions: 106117/107596 actions (Installing new actions)
02:15:01     Actions: 106227/107596 actions (Installing new actions)
02:15:06     Actions: 106541/107596 actions (Installing new actions)
02:15:11     Actions: Completed 107596 actions in 1223.35 seconds.
02:15:14    Finalize: Updating package state database ...  Done
02:15:17    Finalize: Updating image state ...  Done
02:16:32    Finalize: Creating fast lookup database ...  Done
02:17:13    23% generated-transfer-1181-1 completed.
02:17:13    25% initialize-smf completed.
02:17:15    Boot loader type SPARC ZFS Boot Block does not support the                                 'timeout' property. Ignori
ng.
02:17:15    Installing boot loader to devices: ['/dev/rdsk/c3t0d0s0']
02:17:16    Setting boot devices in firmware
02:17:16    Setting openprom boot-device
02:17:16    35% boot-configuration completed.
02:17:16    37% update-dump-adm completed.
02:17:17    40% setup-swap completed.
02:17:19    42% device-config completed.
02:17:20    44% apply-sysconfig completed.
02:17:20    46% transfer-zpool-cache completed.
02:17:33    87% boot-archive completed.
02:17:34    89% transfer-ai-files completed.
02:17:35    99% create-snapshot completed.
02:17:35    Automated Installation succeeded.
02:17:35    System will be rebooted now
Automated Installation finished successfully
Auto reboot enabled. The system will be rebooted now
Log files will be available in /var/log/install/ after reboot
Jan 20 02:17:47 solaris reboot: initiated by root
Jan 20 02:17:55 solaris syslogd: going down on signal 15
syncing file systems... done
rebooting...
Resetting...



SPARC Enterprise T5120, No Keyboard
Copyright (c) 1998, 2013, Oracle and/or its affiliates. All rights reserved.
OpenBoot 4.33.6.d, 16256 MB memory available, Serial #.
Ethernet address 0:14:4f:97:cb:f6, Host ID: 8497cbf6.



Boot device: /pci@0/pci@0/pci@2/scsi@0/disk@0,0:a  File and args: -Z rpool/ROOT/solaris
SunOS Release 5.11 Version 11.1 64-bit
Copyright (c) 1983, 2012, Oracle and/or its affiliates. All rights reserved.
Loading smf(5) service descriptions: 204/204
Configuring devices.
Loading smf(5) service descriptions: 1/1
Hostname: sol11u01hw01

sol11u01hw01 console login:
```
