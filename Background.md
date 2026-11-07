
This section provides some background as to what MODEST is about and how it came
to be.

How did MODEST come to be?
------------------------

MODEST grew out of the need for a tool I could use for both testing and real
deployments. The reality of modern IT and large projects is things often don't
go according to plan, things don't always run in sync, and valuable time can
often be lost waiting for processes to kick in and start. It also grew from the
need to be proactive and test new OS deployment technologies as soon as they
became available so I knew what had changed from the previous release.

It also grew out of a need for me not to be reliant on anyone else's processes.
For example, although every organisation has a process for getting machines into
a Datacenter and networked, some of the necessary tasks like approval from the
Security team before a network port can be enabled means a server can be delivered
and sit in a rack for a long time before you get a chance to commission it.

Eventually you get connectivity and you find you are on the critical path to
deliver an OS on a machine that hasn't been burned in and components can fail.
This is obviously highly risky to the project and the organisation, but I see it
happen over and over again. I couldn't possibly count the number of times I've
been burned by processes in IT organisations that never get externally validated
and require intervention from a specialist to get them over the line.

Using this script I can go into the Datacenter with a laptop and a cross-over
cable and deploy an OS to a machine and make sure it's been run up and burned in.
I can update the firmware and configure the network so once the network becomes
available it's ready to go. This saves me the stress of being on anyones critical
path due to poorly implemented processes or projects.

This script is intended to work as a wrapper script on top of Solaris AI and
other install services. It manages the configuration of the install server and
the addition of clients.

Although vendors package server and client configuration scripts for their
Operating Systems, additional modification is required to modify it for
customer environments. For example adding local software packages and
configurations.

In the case of Solaris AI and Jumpstart although the software has installers
and scripts, there are a number of manual operations that must be performed.
This leads to the possibility of human error and wasted time debugging the
error. There are also a number of defaults that are unsatisfactory for a lot of
customer installs, for example using vendor software repositories that are
unavailable behind firewalls.

Similarly although vendors provide example configurations, copying them and
editing them leads to the possibility of human error. This script asks a basic
set of questions and output a valid error checked configuration file. This saves
time and reduces the likelihood of error. It also makes sure sensible settings
(such as security) are in place when the OS is installed.


What does MODEST do?
------------------

This script is intended to work as a wrapper script on top of Solaris AI and
other install services like Kickstart. It manages the configuration of the
install server and the addition of clients. It also assists with the creation
of VMs (via VirtualBox or VMware).

Why write a wrapper script?
---------------------------

Although vendors package server and client configuration scripts for their
Operating Systems, additional modification is required to modify it for customer
environments. For example adding local software packages and configurations.

In the case of Solaris AI and Jumpstart although the software has installers and
scripts, there are a number of manual operations that must be performed.
This leads to the possibility of human error and wasted time debugging the error.
There are also a number of defaults that are unsatisfactory for a lot of customer
installs, for example using vendor software repositories that are unavailable
behind firewalls.

Similarly although vendors provide example configurations, copying them and
editing them leads to the possibility of human error. This script asks a basic
set of questions and output a valid error checked configuration file.
This saves time and reduces the likelihood of error. It also makes sure sensible
settings (such as security) are in place when the OS is installed.
