
Linux Container Creation:

- Installs required packages and sets up network for public facing containers
  that can be connected to via ssh (Currently Ubuntu support only)
- Creates containers and sets up network (Currently Ubuntu support only)

Oracle VM Server for SPARC:

- Setup Control Domain based on a set of questions
- Create Guest Domains based on a set of questions

VirtualBox and VMware Fusion VM creation:

- Can create VMs to speed up the automation of testing new images

Parallels Desktop VM creation (macOS):

- Creates Parallels VMs from an install ISO, and checks Parallels Desktop is installed

Checks and installs:

- `--check` reports whether VirtualBox, VMware Fusion or Workstation, Parallels Desktop,
  or a DHCP, TFTP or dnsmasq service is set up, and `--install` installs the missing
  product where it can (VirtualBox, Parallels Desktop, and the VirtualBox Extension Pack)

Solaris Zone Creation:

- Asks a set of questions to generate a template and then install a zone

Solaris 11 AI:

- If a local repository exists it is used to configure installation services
- If a local repository is not present it mounts the repository ISO and
  configures it
- Changes the default install service manifest to reboot servers after
  installation
- Changes the default install service to use the local repository rather than
  the Oracle one
- Changes the default grub configuration default to an automated install rather
  than an interactive one
- Disables the default range based DHCP configuration and adds clients on an
  individual basis
  - Reduces the chances of conflicts with existing DHCP services, and
  - Resolves the issue of DHCP licenses running out
- Creates an individual configuration profile for each client
  - Configures network and other services
- Includes code to optionally create alternate package repository
  - Automatically builds packages for facter, hiera, and puppet
  - Adds packages to base installation manifest
- Post installation script capability (work in progress)

CentOS and RedHat Linux Kickstart:

- Creates an Apache directory and alias for a HTTP based installation
- Creates PXE configuration that jumps straight into an installation and pulls
  kickstart file from server
- Includes code for optionally installing additional packages
  - Automatically downloads Puppet packages
  - Add packages to post installation

Ubuntu Linux Preseed:

- Adds required append statement to PXE configuration so install is fully
  automated
- Currently only basic client support (auto partitions disk)

SuSE Linux AutoYast:

- Creates AutoYast XML file based on answers to questions

Solaris 10 (and earlier) Jumpstart:

- Automatically tries to determine boot and mirror disk ids based on model
- Automatically tires to determine kernel architecture (e.g. sun4u / sun4v)
  based on model

ESXi Kickstart:

- Automatically created PXE boot and jumpstart configuration files
- Automatically adds post install commands to turn on ESXi services such as SSH

All:

- Asks a set of default questions to produce a consistent error checked profile
  for each client
- Makes sure clients are added and deleted correctly removing the chance of
  installing the wrong thing to the wrong machine
- Installs and configures (and uninstalls and unconfigures if needed) server
  services (DHCP etc)
- Post installation scripting to perform tasks such as patching and security
