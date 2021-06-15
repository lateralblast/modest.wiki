KVM Cloud Init Examples
-----------------------

Create a Cloud Init VM:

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

