Windows Deployment Using Packer
-------------------------------

This example involves creating a packer configuration with the following command:

```
./modest.rb --action create --name win2k8r2vm01 --mac 00:50:56:34:4E:7B --ip 192.168.2.102 --type packer --os-type win --vm fusion --file /export/isos/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso --defaults --verbose
```

Then building it with the following command:

```
./modest.rb --action build --vm fusion --type packer --name win2k8r2vm01
```

On completion the VM is shutdown and an image is created.


[[images/windows01.png]]
[[images/windows00.png]]
[[images/windows02.png]]
[[images/windows03.png]]
[[images/windows04.png]]
[[images/windows05.png]]
[[images/windows06.png]]
[[images/windows07.png]]
[[images/windows08.png]]
[[images/windows09.png]]
[[images/windows10.png]]
[[images/windows11.png]]
[[images/windows12.png]]
[[images/windows13.png]]
[[images/windows14.png]]
[[images/windows15.png]]
[[images/windows16.png]]
[[images/windows17.png]]
[[images/windows18.png]]
[[images/windows19.png]]
[[images/windows20.png]]
