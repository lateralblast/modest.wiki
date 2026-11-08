Headless Console Examples
-------------------------

VMware Fusion VMs on Apple Silicon can run headless, with the terminal connected to the VM's serial console. This is useful for following an unattended Ubuntu install, or for logging in without a window.

Only arm64 guests run on Apple Silicon, so the examples use the Ubuntu 26.04.1 arm64 live server ISO.

Create a VM
-----------

Create only builds the VM and its configuration. It does not boot the VM:

```
./modest.rb --action create --vm fusion --method ci --name ubuntu2604vm01 --arch arm64 --vmnet vmnet9 --file ~/Documents/modest/export/isos/ubuntu-26.04.1-live-server-arm64.iso
```

The create writes a cloud-init seed for the VM, with your SSH public key (`~/.ssh/id_ed25519.pub` by default, or `--sshkeyfile`). The seed gives the `ubuntu` user passwordless sudo and installs `openssh-server`. The generated password is kept in:

```
~/Documents/modest/export/state/seeds/ubuntu2604vm01/password.txt
```

The install needs DHCP on the `vmnet9` host-only network. Start the netboot services for it with the server add:

```
./modest.rb --action add --mode server --vmnet vmnet9 --file ~/Documents/modest/export/isos/ubuntu-26.04.1-live-server-arm64.iso
```

Boot headless and connect the console
-------------------------------------

```
./modest.rb --action boot --vm fusion --name ubuntu2604vm01 --headless
```

This stops the VM if it is running, starts it with no window, and connects the terminal to its serial console. You see the boot and install output, and typed text goes to the VM.

- Ctrl-] disconnects. The VM keeps running.
- Ctrl-C is sent to the VM, not used to disconnect.
- Typed characters are echoed once, by the VM.

Reconnect without rebooting
---------------------------

The console is a Unix socket under the export directory, so you can reconnect at any time:

```
socat - UNIX-CONNECT:~/Documents/modest/export/state/consoles/ubuntu2604vm01.sock
```

Log in on the console
---------------------

The seed sets the user to `ubuntu` with the password in `password.txt`. Once the install has finished and the VM has booted from its disk, the serial console shows a login prompt. Log in there, or use SSH with your key:

```
ssh ubuntu@<vm-ip>
```

Check passwordless sudo once logged in:

```
sudo -n true && echo ok
```

Delete the VM
-------------

```
./modest.rb --action delete --vm fusion --name ubuntu2604vm01
```

Delete stops a running VM first, removes its folder, and removes it from the VMware Fusion library.

Notes
-----

- `--headless` on create is ignored: create never boots a VM.
- The console is only available for Fusion VMs created on Apple Silicon with `--method ci`.
- The console shows output from the start of the boot.
