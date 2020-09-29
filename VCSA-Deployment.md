
Introduction
------------

The VCSA deployment code is designed to automate the deployment of VCSA (Virtual Center Sever Appliance).
It will mount the VCSA ISO, create the required config files, and deploy the VCSA OVA to an ESX server.

VCSA Examples
-------------

Creating and deploying a VCSA (assume defaults):

```
./modest.rb --defaults --action deploy --name vc03 --ip 192.168.1.204 --server 192.168.1.224 --serverpassword XXXX --rootpassword YYYY --adminpassword YYYY --file /Volumes/ISOs/VMware/6.0/VMware-VCSA-all-6.0.0-3040890.iso
```

This will produce a JSON file like this:

```
{
  "__comments": [
    "VCSA deployment"
  ],
  "deployment": {
    "esx.hostname": "192.168.1.224",
    "esx.datastore": "datastore1",
    "esx.username": "root",
    "esx.password": "XXXX",
    "deployment.option": "tiny",
    "deployment.network": "VM Network",
    "appliance.name": "vc03",
    "appliance.thin.disk.mode": true
  },
  "vcsa": {
    "system": {
      "root.password": "YYYY",
      "ssh.enable": true,
      "ntp.servers": "0.au.pool.ntp.org"
    },
    "sso": {
      "password": "YYYY",
      "domain-name": "lab.net",
      "site-name": "lab"
    },
    "networking": {
      "ip.family": "ipv4",
      "mode": "static",
      "ip": "192.168.1.204",
      "prefix": "24",
      "gateway": "192.168.1.254",
      "dns.servers": "8.8.8.8",
      "system.name": "192.168.1.204"
    }
  }
}

```

Without the --defaults switch the script will prompt you for the install parameters.

Remember if you don't have name resolution you should set the esx.hostname, and system.name to the IP addresses.

Example deployment output:

```
Running OVF Tool to deploy the OVF...
See
/var/folders/qp/6m1fxrws3fl41t53hmppzq8r0000gn/T/vcsaCliInstaller-2015-11-24-08-04-DmuF1l/vcsa-cli-installer.log
for the OVF Tool logs.
----------------------------------------
Generated OVF Tool command line:
/export/repo/vcsa_6_0_0/vcsa-cli-installer/mac/VMware OVF Tool/ovftool
--skipManifestCheck --sourceType=OVA --acceptAllEulas --X:injectOvfEnv
--allowExtraConfig --powerOn --X:waitForIp --X:enableHiddenProperties
--X:connectionFileTransferRetryCount=3
--prop:guestinfo.cis.appliance.root.shell=/bin/bash
--X:logFile=/var/folders/qp/6m1fxrws3fl41t53hmppzq8r0000gn/T/vcsaCliInstaller-2015-11-24-08-04-DmuF1l/vcsa-cli-installer.log
--X:logLevel=verbose --X:logTransferHeaderData --name=vc03
--datastore=datastore1 --deploymentOption=tiny --diskMode=thin --network=VM
Network --prop:guestinfo.cis.deployment.node.type=embedded
--prop:guestinfo.cis.appliance.net.pnid=192.168.1.204
--prop:guestinfo.cis.appliance.net.dns.servers=8.8.8.8
--prop:guestinfo.cis.appliance.net.gateway=192.168.1.254
--prop:guestinfo.cis.appliance.net.addr=192.168.1.204
--prop:guestinfo.cis.appliance.net.addr.family=ipv4
--prop:guestinfo.cis.appliance.net.mode=static
--prop:guestinfo.cis.appliance.net.prefix=24
--prop:guestinfo.cis.appliance.root.passwd=******
--prop:guestinfo.cis.appliance.ntp.servers=0.au.pool.ntp.org
--prop:guestinfo.cis.appliance.ssh.enabled=True
--prop:guestinfo.cis.vmdir.password=******
--prop:guestinfo.cis.vmdir.domain-name=lab.net
--prop:guestinfo.cis.vmdir.site-name=lab
/export/repo/vcsa_6_0_0/vcsa/vmware-vcsa vi://root:******@192.168.1.224
----------------------------------------
See
/var/folders/qp/6m1fxrws3fl41t53hmppzq8r0000gn/T/vcsaCliInstaller-2015-11-24-08-04-DmuF1l/vcsa-cli-installer.log
for the OVF Tool logs.
Opening vCenter Server Appliance image: /export/repo/vcsa_6_0_0/vcsa/vmware-vcsa
Opening VI target: vi://root@192.168.1.224:443/
Deploying to VI: vi://root@192.168.1.224:443/

Progress: 1%
Progress: 2%
Progress: 3%
Progress: 4%
Progress: 5%
Progress: 6%
Progress: 7%
Progress: 8%
Progress: 9%
Progress: 10%
Progress: 11%
Progress: 12%
Progress: 13%
Progress: 14%
Progress: 15%
Progress: 16%
Progress: 17%
Progress: 18%
Progress: 19%
Progress: 20%
Progress: 21%
Progress: 22%
Progress: 23%
Progress: 24%
Progress: 25%
Progress: 26%
Progress: 27%
Progress: 28%
Progress: 29%
Progress: 30%
Progress: 31%
Progress: 32%
Progress: 33%
Progress: 34%
Progress: 35%
Progress: 36%
Progress: 37%
Progress: 38%
Progress: 39%
Progress: 40%
Progress: 41%
Progress: 42%
Progress: 43%
Progress: 44%
Progress: 45%
Progress: 46%
Progress: 47%
Progress: 48%
Progress: 49%
Progress: 50%
Progress: 51%
Progress: 52%
Progress: 53%
Progress: 54%
Progress: 55%
Progress: 56%
Progress: 57%
Progress: 58%
Progress: 59%
Progress: 60%
Progress: 61%
Progress: 62%
Progress: 63%
Progress: 64%
Progress: 65%
Progress: 66%
Progress: 67%
Progress: 68%
Progress: 69%
Progress: 70%
Progress: 71%
Progress: 72%
Progress: 73%
Progress: 74%
Progress: 75%
Progress: 76%
Progress: 77%
Progress: 78%
Progress: 79%
Progress: 80%
Progress: 81%
Progress: 82%
Progress: 83%
Progress: 84%
Progress: 85%
Progress: 86%
Progress: 87%
Progress: 88%
Progress: 89%
Progress: 90%
Progress: 91%
Progress: 92%
Progress: 93%
Progress: 94%
Progress: 95%
Progress: 96%
Progress: 97%
Progress: 98%
Progress: 99%

Transfer Completed
Powering on VM: vc03

Progress: 0%
Progress: 84%

Power On completed.
Waiting for IP address...
Received IP address: 192.168.1.24

Starting to monitor status JSON file at
/var/folders/qp/6m1fxrws3fl41t53hmppzq8r0000gn/T/vcsa-cli-installer-progress-6UdZMk.json
Installing services...
vCSA firstboot: Progress: 5% Setting up storage
vCSA firstboot: Progress: 56% Installed
oracle-instantclient11.2-odbc-11.2.0.2.0.x86_64.rpm
vCSA firstboot: Progress: 60% Installed
vmware-directory-6.0.0.4570-2883150.x86_64.rpm
vCSA firstboot: Progress: 63% Installed
VMware-cis-license-6.0.0-2981891.x86_64.rpm
vCSA firstboot: Progress: 66% Installed VMware-syslog-1.0.0-2981891.x86_64.rpm
vCSA firstboot: Progress: 78% Installed VMware-mbcs-6.0.0-2981891.x86_64.rpm
vCSA firstboot: Progress: 79% Installed VMware-vpxd-6.0.0-3018523.x86_64.rpm
vCSA firstboot: Progress: 84% Installed ipxe-1.0.0-1.2882051.vmw.i686.rpm
vCSA firstboot: Progress: 87% Installed
VMware-vpx-workflow-6.0.0-3018523.x86_64.rpm
vCSA firstboot: Progress: 89% Installed vsphere-client-6.0.0-3018528.noarch.rpm
Services installations succeeded.
Configuring services for first time use...
vCSA firstboot: Progress: 3% Starting VMware Authentication Framework...
vCSA firstboot: Progress: 10% Starting VMware Identity Management Service...
vCSA firstboot: Progress: 17% Starting VMware Component Manager...
vCSA firstboot: Progress: 20% Starting VMware License Service...
vCSA firstboot: Progress: 24% Starting VMware Platform Services Controller
Client...
vCSA firstboot: Progress: 27% Starting VMware Service Control Agent...
vCSA firstboot: Progress: 31% Starting VMware vAPI Endpoint...
vCSA firstboot: Progress: 34% Starting VMware System and Hardware Health
Manager...
vCSA firstboot: Progress: 37% Starting VMware Appliance Management Service...
vCSA firstboot: Progress: 44% Starting VMware Common Logging Service...
vCSA firstboot: Progress: 51% Starting VMware Postgres...
vCSA firstboot: Progress: 55% Starting VMware Inventory Service...
vCSA firstboot: Progress: 58% Starting VMware Message Bus Configuration
Service...
vCSA firstboot: Progress: 63% Starting VMware vSphere Web Client...
vCSA firstboot: Progress: 64% Starting VMware vSphere Web Client...
vCSA firstboot: Progress: 65% Starting VMware vSphere Web Client...
vCSA firstboot: Progress: 68% Starting VMware ESX Agent Manager...
vCSA firstboot: Progress: 72% Starting VMware vSphere Auto Deploy Waiter...
vCSA firstboot: Progress: 75% Starting VMware vSphere Profile-Driven Storage
Service...
vCSA firstboot: Progress: 79% Starting VMware Content Library Service...
vCSA firstboot: Progress: 82% Starting VMware vCenter Workflow Manager...
vCSA firstboot: Progress: 89% Starting VMware vService Manager...
vCSA firstboot: Progress: 93% Starting VMware Performance Charts...
vCSA firstboot: Progress: 96% Starting VMware Performance Charts...
First time configuration succeeded.
vCenter Server Appliance installer finished deploying "vc03".
This appliance is a vCenter Server instance with an embedded Platform Services
Controller.
    System Name: 192.168.1.204
    Log in as: Administrator@lab.net
Finished successfully.
The vCenter Server Appliance installer log file is at:
/var/folders/qp/6m1fxrws3fl41t53hmppzq8r0000gn/T/vcsaCliInstaller-2015-11-24-08-04-DmuF1l/vcsa-cli-installer.log
The vCenter Server Appliance installer result file is at:
/var/folders/qp/6m1fxrws3fl41t53hmppzq8r0000gn/T/vcsaCliInstaller-2015-11-24-08-04-DmuF1l/vcsa-cli-installer.json
```