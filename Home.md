Introduction
------------

MODEST: Multi OS Deployment Engine Server Tool

A Ruby script to configure server and client configuration for PXE/DHCP and
BOOTP based install services, eg:

- Solaris 11 base Automated Installer (AI) service
- Solaris 10 and early Jumpstart services
- Centos, Scientific, and RedHat Linux Kickstart services
- Ubuntu Linux Preseed support
- SuSE AutoYast support
- ESXi Kickstart services
- Simplify creation of VirtualBox VMs
- Simplify creation of VMware Fusion VMs
- Simplify creation of Solaris Zones
- Simplify creation of Solaris VM Server for SPARC Control Domains
- Linux Containers (Currently Ubuntu support only)

This script is a wrapper which sits on top of the existing tools. It changes
defaults to be more suitable to customer environments, and sanity checks server
and client configuration to ensure the chance of human error is reduced.
By doing this the script reduces the time lost debugging installations, which
in complex environments can be time consuming. It also reduces the time to
deploy servers and increases the consistency of installations.

This script will provide the ability to install Solaris 2.6-10, Solaris 11, and
Linux all from one server and OS, consolidating and simplifying installation
services. This can be hosted on a physical server or a VM.

Using a deployment server provides an environment more like a traditional DC,
with PXE boot. Using this method both Physical and Virtual servers can be deployed.
Although this is more like a traditional DC deployment method, it does require an
additional VM to act as the deployment server which the clients PXE boot from.
This method does not currently support Windows deployments.

Packer can also be used to deploy VMs. In this case a deployment server is not required.
However it doesn't use PXE boot and is less like a traditional DC deployment process.
It does not support deploying physical machines, it does however support Windows.

License
-------

This software is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike
4.0 International License (CC BY-NC-SA 4.0).

Copyright (c) Richard Spindler <richard@lateralblast.com.au>

http://creativecommons.org/licenses/by-nc-sa/4.0/

The full licence text is in the LICENSE file of the modest repository.

Usage
-----

MODEST is designed to be used in a number of scenarios:

- Testing vendor OS deployment technologies (e.g. Kickstart, Jumpstart etc)
  - PXE boot
  - Pre and post install scripts
- A environment for quickly deploying VMs for testing purposes
  - In a similar fashion to veewee or vagrant
- An environment for quickly deploying servers in a Datacenter or testlab via cross-over cable

Command Line Examples
---------------------

[Solaris 11 Install Client Examples](AI-Client)

[Solaris 11 Deployment Server Examples](AI-Server)

[SuSE Linux Install Client Example](AutoYast-Client)

[SuSE Linux Deployment Server Example](AutoYast-Server)

[AWS Examples](AWS)

[KVM Examples](KVM)

[Checks and Installs](Checks)

[ISO Management Examples](ISOs)

[Solaris 2.6-10 Install Client Examples](Jumpstart-Client)

[Solaris 2.6-10 Deployment Server Examples](Jumpstart-Server)

[RedHat Linux Based Install Client Examples](Kickstart-Client)

[RedHat Linux Based Distribution Distribution Examples](Kickstart-Server)

[Solaris LDom Examples](LDom-Client)

[Solaris CDom Examples](LDom-Server)

[Packer Examples](Packer)

[Multipass Examples](Multipass)

[Parallels Desktop Examples](Parallels)

[Docker Examples](Docker)

[Debian/Ubuntu Linux Based Preseed Client Examples](Preseed-Client)

[Debian/Ubuntu Linux Based Preseed Distribution Server Examples](Preseed-Server)

[Ubuntu Linux Based Subiquity Client Examples](Subiquity-Client)

[Ubuntu Linux Based Subiquity Distribution Server Examples](Subiquity-Server)

[VMware Virtual Center Deployment Example](VCSA-Deployment)

[VirtualBox Management Examples](VirtualBox)

[VMware Fusion Management Examples](VMware-Fusion)

[Headless Console Examples](Headless-Console)

[Checks and Installs](Checks)

[vSphere/ESXi Client Examples](vSphere-Client)

[vSphere/ESXi Deployment Server Examples](vSphere-Server)

Screen Capture Examples
-----------------------

[vSphere/ESXi Client Examples](vSphere-Client-Screen-Capture)

[Windows Client Examples](Windows-Client-Screen-Capture)

[RedHat Linux Kickstart Client Examples](Kickstart-Client-Screen-Capture)

[Ubuntu Linux Preseed Client Examples](Preseed-Client-Screen-Capture)

[Solaris 11 Examples](AI-Client-Screen-Capture)

