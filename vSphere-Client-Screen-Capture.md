vSphere/ESXi Deployment Using Packer
------------------------------------

This example involves creating a packer configuration with the following command:

```
./modest.rb --action create --name esx602vm01 --type packer --os-type vmware --vm fusion --file /export/isos/VMware-VMvisor-Installer-6.0.0.update02-3620759.x86_64.iso --ip 192.168.2.101
```

Then building it with the following command:

```
./modest.rb --action build --vm fusion --type packer --name esx602vm01
```

On completion the VM is shutdown and an image is created.


[[images/vmware01.png]]
[[images/vmware02.png]]
[[images/vmware03.png]]
[[images/vmware04.png]]
[[images/vmware05.png]]
[[images/vmware06.png]]
[[images/vmware07.png]]
[[images/vmware08.png]]
[[images/vmware09.png]]
[[images/vmware10.png]]
[[images/vmware11.png]]
[[images/vmware12.png]]
[[images/vmware13.png]]
[[images/vmware14.png]]
[[images/vmware15.png]]
[[images/vmware16.png]]
[[images/vmware17.png]]
[[images/vmware18.png]]
[[images/vmware19.png]]
[[images/vmware20.png]]
[[images/vmware21.png]]
[[images/vmware22.png]]
[[images/vmware23.png]]
[[images/vmware24.png]]
[[images/vmware25.png]]
[[images/vmware26.png]]
[[images/vmware27.png]]
