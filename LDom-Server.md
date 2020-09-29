
LDoms are a hypervisor based virtualisation technology that runs on sun4v based
hardware (e.g. T series machines).

In the case of LDoms, the server commands for LDom (VM) creation are run on the
host server. The OS deployment and client commands are run on the Deployment
Server. While it's possible to run the deployment services on the host machine
it is recommended that they are run in a VM (or LDom) so they can be moved around
more easily.

In the case of LDoms the host needs to be Solaris 11 on SPARC. Refer to the
Oracle documentation regarding the hardware support matrix. The Deployment server
itself can run on either x86 or SPARC. As LDoms support Solaris 10 or 11, the
client OS can be deployed via either Jumpstart or AI.

The commands are split into three types:

- Server configuration
  - Creation of Control and Guest Domains (performed on the host)
  - Creation of OS deployment repository (performed on the Deployment Server)
- Client creation
  - Creating client LDoms
- Client configuration
  - Creating client profiles
    - PXE / DHCP / BOOTP configuration
    - Install configurations
    - Post install scripts

This section refers to the server related commands. For the client related
commands refer to the [LDom Client Examples](LDom-Client).

Example Server Commands
-----------------------

Configure Control Domain:

```
./modest.rb --action create --mode server --method ldom
```
