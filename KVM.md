General Examples
----------------

List KVM VMs:

```
./modest.rb --action list --vm kvm

Available KVM clients:

ubuntu2204vm01 ip=none mac= status=running
```

To start/boot a KVM VM:

```
./modest.rb --action boot --vm kvm --name ubuntu2204vm01
```

Connect to an existing running KVM VM:

```
./modest.rb --action connect --vm kvm --name ubuntu2204vm01
Information:	 Connecting to KVM VM ubuntu2204vm01
Connected to domain 'ubuntu2204vm01'
Escape character is ^] (Ctrl + ])

ubuntu2204vm01 login:
```

Delete a KVM VM:

```
./modest.rb --action delete --vm kvm --name ubuntu2204vm01
```

KVM Cloud Init Examples
-----------------------

A simple example of creating a Cloud Init VM, without building/booting it, where defaults will be assumed, and a command that can be used to build/boot it will be returned:

```
./modest.rb --action create --vm kvm --name ubuntu2204vm01 --file /export/isos/jammy-server-cloudimg-amd64.img --nobuild

Command:	virt-install --name ubuntu2204vm01 --vcpus 1 --memory 2048 --cpu host-passthrough --os-type linux \
--os-variant ubuntu20.04 --machine q35 --mac 52:54:00:3B:7D:16 --import --boot hd,menu=on \
--disk /var/lib/libvirt/images/ubuntu2204vm01-seed.qcow2,device=cdrom --disk /var/lib/libvirt/images/ubuntu2204vm01.qcow2,device=disk \
--network bridge=virbr0 --graphics none --console pty,target_type=virtio --features kvm_hidden=on --arch x86_64 --machine q35 --noreboot
```



A more complex example of creating a Cloud Init VM, importing host device with PCI ID 04:00.0 as a pass through device, setting IP etc:

```
./modest.rb --action create --vm kvm --name nvubuntu2004vm01 --vcpus=2 --memory=4096 --boot hd,menu=on \
--disk "path=/var/lib/libvirt/images/nvubuntu2004vm01-seed.qcow2 path=/var/lib/libvirt/images/nvubuntu2004vm01.qcow2,device=disk" \
--cpu host-passthrough --os-type linux --os-variant ubuntu20.04 --host-device 04:00.0 --features kvm_hidden=on --machine q35 \
--graphics none --console pty,target_type=sclp --import --verbose --file /export/isos/Linux/Ubuntu/20.04/ubuntu-20.04-server-cloudimg-amd64.img \
--ip 192.168.122.10
```

This exmaple above uses the cloud iamge ubuntu-20.04-server-cloudimg-amd64.img to create a VM called nvubuntu2040vm01

At a high level the command does the following:

- Copies ubuntu-20.04-server-cloudimg-amd64.img a new disk image
- Resizes the image (default is 100G)
- Create a cloud init config file (and network file if it's not DHCP) 
- Creates an image file using the files which is used for the installation
- Starts installer

There are some additional parameters in this example that show additional KVM features

- Set the CPU to host-passthrough
- Map a host-device into the VM
- Use the feature flag to set KVM to hidden (can be useful for pass though devices and drivers such as GPUs)
- Set machine type

