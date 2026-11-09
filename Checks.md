Checks and Installs
-------------------

`--check` runs a check on the host and its services, and reports whether it passed. Given with
`--check`, `--install` installs what the check finds missing, where the tool can do that.

Checks are selected by name:

    ./modest.rb --check perms
    ./modest.rb --check dnsmasq
    ./modest.rb --check dhcp
    ./modest.rb --check tftp
    ./modest.rb --check virtualbox
    ./modest.rb --check fusion
    ./modest.rb --check workstation
    ./modest.rb --check parallels
    ./modest.rb --check packer
    ./modest.rb --check kvm
    ./modest.rb --check docker

A bare `--check` with no name prints the available names and exits with status 1:

    ./modest.rb --check

    No parameter given to --check.
    Available --check parameters:
      perms       check client directory permissions (also accepted: dir)
      dnsmasq     check dnsmasq configuration
      dhcp        check DHCP server configuration
      tftp        check TFTP server configuration
      virtualbox  check VirtualBox is installed (also accepted: vbox)
      fusion      check VMware Fusion is installed (macOS)
      workstation check VMware Workstation is installed (Linux)
      parallels   check Parallels Desktop is installed (macOS)
      packer      check Packer is installed (--install installs it with Homebrew on macOS)
      kvm         check KVM is installed and the user is in the kvm, libvirt, libvirt-qemu and libvirt-dnsmasq groups (adds missing groups)
      docker      check docker and docker compose are installed, the daemon is reachable, and the user is in the docker group (adds it)

`--action check` with no `--check` prints the same list and exits with status 0. It does not run
the permissions check, so use `--check perms` for that.

`--check` selects the check action, so `--action check` is not needed. If `--action` is given
explicitly, that action is used instead.

Each check prints what it is doing, for example:

    Information:	Checking VirtualBox is installed
    Information:	VirtualBox 7.2.22r175245 is installed at /usr/local/bin/VBoxManage
    Information:	VirtualBox Extension Pack is installed

Settings for default values are only printed with `--verbose`.

Checks
------

### perms

Checks the client directory (`--clientdir`) exists and is owned by the user ID given with `--uid` (default: the current user).

If the owner differs, the check changes it with `chown -R` and then runs `chmod -R u+w` on the
directory. Under `/etc` these commands run with `sudo`. This is a change, not just a report.

### dnsmasq

Checks dnsmasq configuration.

- On Linux it installs the `dnsmasq` package if it is missing.
- On macOS it installs `dnsmasq` with Homebrew if it is missing, then checks its launch configuration.

### dhcp

Checks the DHCP server configuration, and restarts the DHCP service.

### tftp

Checks the TFTP server configuration, and restarts the TFTP service. On Linux it installs the
`pxelinux` package if the PXE loader is missing.

### virtualbox

Checks whether VirtualBox is installed. It finds `VBoxManage` on the PATH (`vboxmanage` on Windows)
and prints its version and location. It also checks whether the VirtualBox Extension Pack is
installed, using `VBoxManage list extpacks`.

- The version and extension pack status are read even under `--dryrun`.

### fusion

macOS only. Checks VMware Fusion is installed at `/Applications/VMware Fusion.app`, prints its
version, and checks that `vmrun` is present in the app.

### workstation

Linux only. Checks VMware Workstation is installed (`vmware` on the PATH), prints its version from
`vmware -v`, and checks that `vmrun` is on the PATH.

### parallels

macOS only. Checks Parallels Desktop is installed at `/Applications/Parallels Desktop.app`, prints
its version, and checks that `prlctl` is on the PATH.

### packer

Checks Packer is on the PATH and prints its version and path. If it is missing, the check says so.
With `--install` on macOS it installs Packer with `brew install hashicorp/tap/packer`. On other
systems it prints the download page.

### kvm

Checks that KVM is installed. It looks for `virt-install` on the PATH and reports whether it was
found. Under `--install`, a missing KVM is installed with the KVM packages for the host
distribution.

On Linux it then checks the user is a member of `kvm`, `libvirt`, `libvirt-qemu` and
`libvirt-dnsmasq`, reading the membership from the group database. A missing membership is added
with `usermod -a -G`. Groups that do not exist on the host are skipped with a warning.

- If anything was added, the check says to log out and log back in, because group changes apply
  at the next login. Until then the user is still missing the new groups.
- If KVM is installed and the user is already in all four groups, the check prints one summary line.

On macOS the group check does not apply, and only the install check runs.

### docker

Checks that the `docker` command and `docker compose` (or `docker-compose`) are installed. It then
checks the Docker daemon is reachable with `docker info`. The daemon check is a warning, not a
failure, because a user who is not yet in the `docker` group also cannot reach the socket.

On Linux it checks the user is a member of the `docker` group, and adds the user with `usermod -a
-G docker` if not. As with KVM, the user must log out and log back in for the change to apply.

- If the tools are installed, the daemon is reachable and the user is already in the group, the
  check prints one summary line.
- macOS: the group check does not apply.

Installing
----------

`--install` only has an effect with `--check`:

    ./modest.rb --check virtualbox --install

A bare `--install` (no value) given without `--check` is an error. `--install` with a value keeps
its other meaning, which is the install type used by KVM and Solaris, for example `--install none`.

| Check | `--install` does |
|-------|------------------|
| `virtualbox` | Installs VirtualBox if missing: `brew install --cask virtualbox` on macOS, or the `virtualbox` package on Linux. Then installs the Extension Pack, see below |
| `parallels` | Installs Parallels Desktop if missing with `brew install --cask parallels` (macOS). Licensing and activation are done by the user afterwards |
| `packer` | Installs Packer with `brew install hashicorp/tap/packer` on macOS. On other systems it prints the download page |
| `kvm` | Installs the KVM packages if `virt-install` is missing. Ubuntu and Arch package lists are built in. Group membership is handled whether or not `--install` is given |
| `docker` | Installs `docker` and `docker compose` if missing. On Ubuntu and Debian: `docker.io` and `docker-compose-v2`. On Arch: `docker` and `docker-compose`. On macOS: `docker-compose` with Homebrew, and a note to install Docker Desktop or Colima for the `docker` command. RHEL and SUSE print a note to install the packages by hand |
| `fusion`, `workstation` | Nothing. VMware is not in Homebrew or apt, so the tool prints the download page |
| `perms`, `dnsmasq`, `dhcp`, `tftp` | Nothing extra: the checks already install or repair what they need, as described above |

### VirtualBox Extension Pack

`--check virtualbox --install` installs the Extension Pack that matches the installed VirtualBox
version, when it is missing.

- On Debian and Ubuntu it installs the `virtualbox-ext-pack` package, and the Oracle licence is
  pre-accepted through debconf.
- On macOS and other hosts it downloads the pack from `download.virtualbox.org` and runs
  `VBoxManage extpack install`. The Oracle licence is shown in the terminal and you answer it.
  `sudo` may ask for your password.

If the download fails, the check prints the download page to install the pack by hand.

Under `--dryrun`, `--install` prints what it would install and changes nothing.
