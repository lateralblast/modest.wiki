Deployment Server VM
--------------------

Plan and decisions for building a deployment server (PXE, DHCP, TFTP, HTTP) as a VM on a KVM host,
with the host's `/export` shared into it. This page records decisions as they are made. Items marked
**Planned** are not built yet.

Status
------

| Item | Status |
|------|--------|
| Common operator user (UID/GID) | Built and checked: `spindler` UID/GID 1000 in the VM |
| Base OS | Ubuntu 26.04.1 LTS (matches the host, see Build log) |
| VM created from a cloud image | Built: `deployment-server`, key-based SSH works. Created and deleted with modest (see below) |
| Fixed address | `192.168.122.10` on the libvirt default network, set by cloud-init. The default network's DHCP pool is `192.168.122.100`-`254`, so the address is outside it |
| Host name | `deployment-server` in `/etc/hosts` on the host (marked block, created by modest). SSH by name works after the host key is accepted |
| Create and delete in modest | `./modest.rb --action create --vm deployment-server --sshkeyfile <pubkey>` and `--action delete --vm deployment-server`. Tested end to end on the host |
| `/export` shared from the host | NFS exports set up on the host (marked block in `/etc/exports`). The VM can list all five exports with `showmount -e`. Not yet mounted in the VM |
| Server built with Packer | Planned, not used for this VM (see Build log) |
| Change tracking in the VM | etckeeper package in the cloud-config. Not yet set up or tested |

Build log
---------

- **Base OS:** Ubuntu 26.04.1 LTS. A 26.10 release is listed on the Ubuntu mirror, but 26.04.1 is
  the current LTS and matches the host, so the "common processes" goal applies.
- **Install method:** cloud image, not the live-server ISO. The first attempt used the ISO with an
  autoinstall seed. It was stopped because a full installer run takes much longer and writes a full
  disk, while a cloud image boots in under a minute.
- **Disks:** the VM disk is a qcow2 overlay on the shared base image
  (`/var/lib/libvirt/images/ubuntu-26.04-server-cloudimg-amd64.img`), so the base is not copied per
  VM. The base and the overlay are in the libvirt images directory, which is root-owned.
- **Cloud-init:** the default cloud-image user is renamed to `spindler` with `system_info.default_user`,
  which keeps UID 1000. The host's public key is in `ssh_authorized_keys`, and password SSH is off.
  Packages: `etckeeper`, `nfs-common`.
- **Lost ISO:** a teardown with `virsh undefine --remove-all-storage` also deleted
  `/export/isos/ubuntu-26.04.1-live-server-amd64.iso`, because libvirt treats attached media as VM
  storage. Use `virsh undefine` with explicit paths, not `--remove-all-storage`, for VMs that have
  shared media attached. The ISO has to be downloaded again if the Packer path is used.
- **NFS exports (host):** `/etc/exports` gained a `modest` block for `192.168.122.0/24`. `isos`,
  `pkgs` and `repo` are read-only, and `clients` and `images` are read-write. `root_squash` is on.
  The previous file is saved as `/etc/exports.before-modest`.
- **Address:** the VM gets its address from the libvirt `default` network (192.168.122.0/24).

Common user
-----------

The host operator is `<operator>`, UID 1000, GID 1000. Shared filesystems match numeric IDs, not
names, so the VM uses the same numbers.

- **Operator account:** `<operator>` in the VM with UID 1000 and GID 1000. Created in the Packer
  template or the provisioning script, with `useradd -u 1000 -g 1000`. Verify with `id <operator>`
  after the build, because the installer may already have given the first user UID 1000.
- **Admin work:** done as `<operator>` with `sudo`, the same as on the host.
- **Service accounts:** dnsmasq, the web server and TFTP keep their own system users. They read
  `/export` (755 directories, 644 files for repos and ISOs), so they do not need to write there.
- **Root:** avoid doing shared-folder work as root in the VM. With NFS, root is squashed to
  `nobody` by default, so root writes land with the wrong owner. With virtiofs there is no
  squashing, so root writes land as root on the host.
- **modest:** `--uid` is already used by the `perms` check, so the operator UID can be passed
  explicitly.
- The group memberships on the host (`kvm`, `libvirt`, `docker`) do not need to exist in the VM
  unless the tools run there too.

Shared filesystems
------------------

- **Share `/export`.** This holds the ISOs, repos and client configs, so the ISOs are not copied.
- **Do not share `/etc`.** The server's configuration stays its own, so its change history does not
  mix with the host's.
- **Method:** not chosen yet. Options:
  - NFS export from the host, mounted in the VM through `/etc/fstab`. Simplest, and it works if the
    VM moves to another host. Needs `nfs-kernel-server` on the host.
  - virtiofs. Fastest, but needs `virtiofsd` (not installed on the host yet) and a shared-memory
    backing in the domain XML.
  - 9p. No extra package, but slower.
- **Ownership:** a VM that writes into `/export` needs the UID and GID above to match, or the files
  come out with the wrong owner.
- **Availability:** the server VM serves installs from the host's `/export`, so the host must be up.

Building the VM with Packer
---------------------------

**Planned.** Packer's `qemu` builder makes the KVM image. The template installs the OS from the ISO
in `/export/isos` and runs a provisioning script that:

- creates the operator user with the UID and GID above,
- installs and configures dnsmasq, TFTP and the HTTP service,
- installs etckeeper.

The shared filesystem and the network are attached after the build, in the libvirt domain, so they
are not baked into the image. modest's current Packer code only builds client VMs; a server template
is a new piece of work.

Change tracking
---------------

Each layer has its own record, because a VM snapshot does not cover the host's `/export`.

- **Packer template and provisioning scripts, in git.** The record of how the server was built.
  Rebuilding from it is the cleanest rollback.
- **etckeeper in the VM** for `/etc` changes made after the build.
- **virsh snapshots before each change** for a quick rollback of the VM disk. Use disk-only
  snapshots, or shut the VM down first, because a memory-state snapshot can fail while a virtiofs
  share is attached. Check this on the actual setup.
- **Generated files under `/export` on the host** (for example client configs under
  `/export/clients`) are backed up with a tarball before each change. The ISOs do not change, so
  they are not tracked.

Related pages
-------------

- [Distribution-Server-Setup](Distribution-Server-Setup)
- [Checks](Checks)
