Solaris 11 Deployment Using Packer
----------------------------------

This example involves creating a packer configuration with the following command:

```
./modest.rb --action create --name sol11u03vm02 --mac 00:50:56:34:4E:7A --ip 192.168.2.112 --type packer --os solaris --vm fusion --file /export/isos/sol-11_3-text-x86.iso --defaults --verbose
```

Then building it with the following command:

```
./modest.rb --action build --vm fusion --type packer --name sol11u03vm02
```

On completion the VM is shutdown and an image is created.


[[images/solaris01.png]]
[[images/solaris02.png]]
[[images/solaris03.png]]
[[images/solaris04.png]]
[[images/solaris05.png]]
[[images/solaris06.png]]
[[images/solaris07.png]]
[[images/solaris08.png]]
[[images/solaris09.png]]
[[images/solaris10.png]]
[[images/solaris11.png]]
[[images/solaris12.png]]
[[images/solaris13.png]]
[[images/solaris14.png]]
[[images/solaris15.png]]
[[images/solaris16.png]]
[[images/solaris17.png]]
[[images/solaris18.png]]
[[images/solaris19.png]]
[[images/solaris20.png]]
[[images/solaris21.png]]
[[images/solaris22.png]]
[[images/solaris23.png]]
[[images/solaris24.png]]
[[images/solaris25.png]]
[[images/solaris26.png]]
[[images/solaris27.png]]
[[images/solaris28.png]]
[[images/solaris29.png]]
[[images/solaris30.png]]
[[images/solaris31.png]]
[[images/solaris32.png]]
[[images/solaris33.png]]
[[images/solaris34.png]]
