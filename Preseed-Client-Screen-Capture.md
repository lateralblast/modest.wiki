Linux Preseed Deployment Using Packer
-------------------------------------

This example involves creating a packer configuration with the following command:

```
./modest.rb --action create --name ubuntu160401vm01 --mac 00:50:56:34:4E:7A --ip 192.168.2.111 --type packer --os-type ubuntu --vm fusion --file /export/isos/ubuntu-16.04.1-server-amd64.iso --defaults --verbose
```

Then building it with the following command:

```
./modest.rb --action build --vm fusion --type packer --name ubuntu160401vm01
```

On completion the VM is shutdown and an image is created.


[[images/ubuntu01.png]]
[[images/ubuntu02.png]]
[[images/ubuntu03.png]]
[[images/ubuntu04.png]]
[[images/ubuntu05.png]]
[[images/ubuntu06.png]]
[[images/ubuntu07.png]]
[[images/ubuntu08.png]]
[[images/ubuntu09.png]]
[[images/ubuntu10.png]]
[[images/ubuntu11.png]]
[[images/ubuntu12.png]]
[[images/ubuntu13.png]]
[[images/ubuntu14.png]]
[[images/ubuntu15.png]]
[[images/ubuntu16.png]]
[[images/ubuntu17.png]]
[[images/ubuntu18.png]]
[[images/ubuntu19.png]]
[[images/ubuntu20.png]]
