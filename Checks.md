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

A bare `--check` with no name prints the available names and exits with status 1:

    ./modest.rb --check

    No parameter given to --check. Available parameters:
      perms       check client directory permissions (also accepted: dir)
      dnsmasq     check dnsmasq configuration
      dhcp        check DHCP server configuration
      tftp        check TFTP server configuration
      virtualbox  check VirtualBox is installed (also accepted: vbox)
      fusion      check VMware Fusion is installed (macOS)
      workstation check VMware Workstation is installed (Linux)
      parallels   check Parallels Desktop is installed (macOS)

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
