Linux Kickstart Deployment Using Packer
---------------------------------------

This example involves creating a packer configuration with the following command:

```
./modest.rb --action create --name rhel72vm01 --mac 00:50:56:34:4E:7A --ip 192.168.2.194 --type packer --os-type rhel --vm fusion --file /export/isos/rhel-server-7.2-x86_64-dvd.iso --defaults --verbose
```

Then building it with the following command:

```
./modest.rb --action build --vm fusion --type packer --name rhel72vm01
```

On completion the VM is shutdown and an image is created.


[[images/linux01.png]]
[[images/linux02.png]]
[[images/linux03.png]]
[[images/linux04.png]]
[[images/linux05.png]]
[[images/linux06.png]]
[[images/linux07.png]]
[[images/linux08.png]]
[[images/linux09.png]]
[[images/linux10.png]]
[[images/linux11.png]]
[[images/linux12.png]]
