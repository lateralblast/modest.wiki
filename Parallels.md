Parallels Desktop Examples
--------------------------

MODEST can create Parallels Desktop VMs on macOS. It needs Parallels Desktop and its `prlctl`
command-line tool.

Check and install Parallels Desktop
-----------------------------------

    ./modest.rb --check parallels
    ./modest.rb --check parallels --install

`--check parallels` reports whether Parallels Desktop is installed at
`/Applications/Parallels Desktop.app`, its version, and whether `prlctl` is on the PATH.

`--install` installs Parallels Desktop with `brew install --cask parallels` if it is missing.
Parallels is commercial software: licensing and activation are done by you after the install.

See [Checks and Installs](Checks) for the other checks.

Create a Parallels VM
---------------------

    ./modest.rb --action create --vm parallels --name ubuntu2204vm01 --os-type ubuntu --release 2204 --arch x86_64 --mac 00:1C:42:00:00:01 --file /export/isos/ubuntu-22.04-live-server-amd64.iso

- `--name` is the VM name, and must not contain spaces.
- `--file` is the install ISO. The tool warns if the file does not exist.
- `--mac` sets the network adapter address.

Add `--dryrun` to see the steps without changing anything:

    ./modest.rb --dryrun --action create --vm parallels --name ubuntu2204vm01 --os-type ubuntu --release 2204 --arch x86_64 --mac 00:1C:42:00:00:01 --file /export/isos/ubuntu-22.04-live-server-amd64.iso

Status
------

Creating a VM has been checked in dry-run only. The other Parallels actions (boot, stop, delete,
connect) have not yet been run against a real VM, so treat them as unverified.
