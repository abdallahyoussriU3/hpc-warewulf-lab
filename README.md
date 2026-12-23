# HPC Lab 01: Diskless Node Provisioning with KVM and Warewulf

A two-node lab on one Ubuntu machine. A controller VM runs Warewulf 4, and a worker VM with **no disk** boots Rocky Linux 9 from it over the network (PXE → iPXE → HTTP).

**Result:** the worker boots to the `cn01 login:` prompt with no local operating system.

| | |
|---|---|
| Date | 21–22 December 2026 |
| Status | Worker boots over the network. See [Items to confirm](#items-to-confirm) |
| Main problem solved | Kernel panic caused by too little worker RAM ([issue 13](docs/05-issues.md#13-kernel-panic-initramfs-unpacking-failed)) |

## Where to find things

| I want to... | Read |
|---|---|
| Remember what PXE, iPXE, TFTP and overlays are | [00 Concepts](docs/00-concepts.md) |
| Set up KVM and the two networks | [01 KVM host](docs/01-kvm-host.md) |
| Build the controller VM and fix its IP | [02 Controller VM](docs/02-controller-vm.md) |
| Install and configure Warewulf | [03 Warewulf](docs/03-warewulf.md) |
| Create, register and boot the worker | [04 Worker and network boot](docs/04-worker-pxe-boot.md) |
| Look up an error | [05 Issues and lessons](docs/05-issues.md) |
| Find a command | [06 Command reference](docs/06-commands.md) |

## Architecture

```mermaid
flowchart TB
    NET((Internet))
    subgraph HOST["Ubuntu 22.04 host: KVM, QEMU, libvirt"]
        NAT["default network (NAT)<br/>virbr0, 192.168.122.0/24<br/>DHCP by libvirt"]
        PROV["hpc-provisioning network (isolated)<br/>virbr-hpc, 192.168.100.0/24<br/>DHCP by the controller only"]
        CTRL["VM hpc-controller<br/>Rocky Linux 9.9, 2 vCPU, 4 GB<br/>Warewulf, DHCP, TFTP, NFS"]
        WORK["VM hpc-worker01 = node cn01<br/>2 vCPU, 4 GB, no disk"]
    end
    NET --- NAT
    NAT ---|NIC 1: management| CTRL
    CTRL ---|NIC 2: 192.168.100.10| PROV
    PROV ---|only NIC: PXE boot| WORK
```

## Key facts

| Item | Controller | Worker |
|---|---|---|
| libvirt VM name | `hpc-controller` | `hpc-worker01` |
| Hostname | `controller01` | `cn01` (Warewulf node name) |
| OS | Rocky Linux 9.9, on disk | Rocky Linux 9 image, in RAM |
| vCPU / RAM | 2 / 4 GB | 2 / 4 GB (3000 MiB was **not** enough) |
| Disk | `hpc-controller.qcow2` | None |
| Management NIC | `52:54:00:29:01:e6`, `192.168.122.67` (reserved) | None |
| Provisioning NIC | `52:54:00:f7:f2:63`, `192.168.100.10` | `52:54:00:89:07:ea` |
| Admin user | `conroller01` (spelled this way on the VM) | See [user accounts](docs/04-worker-pxe-boot.md#8-user-accounts) |

| Warewulf item | Value |
|---|---|
| Version | `4.7.0+433.g69caddc8` (built from the Git development branch) |
| Install prefix | `/usr/local` |
| Main config | `/usr/local/etc/warewulf/warewulf.conf` |
| Node image | `rockylinux-9`, 1.2 GB (915 MB compressed) |
| Node kernel | `5.14.0-741.37.1.el9_9.x86_64` |
| Boot-time DHCP range | `192.168.100.200` to `.220` |
| Provisioning port | `9873` (HTTP) |

## Start the lab again

On the Ubuntu host:

```bash
virsh -c qemu:///system net-list --all          # both networks must be active
virsh -c qemu:///system start hpc-controller
ssh controller
```

On the controller, as root (`sudo -i`):

```bash
systemctl status warewulfd dhcpd tftp.socket nfs-server --no-pager
wwctl node list -a cn01
```

Back on the host:

```bash
virsh -c qemu:///system start hpc-worker01      # watch it in virt-manager
```

On the controller, follow the boot:

```bash
journalctl -u warewulfd.service -f
wwctl node status
```

A healthy boot requests four stages in order: `kernel`, `image`, `system`, `runtime`.

## Repository layout

```text
.
├── README.md
├── docs/                         Guides, issue log, command reference
└── configs/
    ├── libvirt/
    │   ├── hpc-provisioning.xml  Isolated network
    │   ├── hpc-controller.xml    Controller VM, runtime-only fields removed
    │   ├── hpc-nic.xml           Second NIC for the controller
    │   └── hpc-worker01.xml      Diskless worker, RAM corrected to 4096 MiB
    ├── ssh/config.example        Host SSH shortcut
    └── warewulf/warewulf.conf    Working Warewulf configuration
```

## Items to confirm

The saved notes end before these were shown. Check each one, then tick it.

- [ ] **Worker IP.** `cn01` was last set to `192.168.100.200`, which is inside the DHCP range. It should go back to `.101` ([issue 14](docs/05-issues.md#14-worker-gets-200-instead-of-101)).
- [ ] **Kernel arguments.** The default profile lost its original arguments, and `cn01` still has debug ones ([issue 15](docs/05-issues.md#15-setting-kernelargs-replaced-the-defaults)).
- [ ] **Worker RAM.** Run `virsh dominfo hpc-worker01` and check for `4194304 KiB`.
- [ ] **Controller IP reservation.** Check that `.67` is tied to MAC `52:54:00:29:01:e6` ([issue 3](docs/05-issues.md#3-reservation-refused-existing-dhcp-host-entry)).
- [ ] **`worker` user.** Check that it exists and can log in with a working home directory ([user accounts](docs/04-worker-pxe-boot.md#8-user-accounts)).
- [ ] **Node definition.** Add the real `/usr/local/etc/warewulf/nodes.conf` to `configs/warewulf/`, after checking it for secrets.

## Next steps

1. Boot a second worker, `cn02`, from the same image.
2. Try two-stage (dracut) boot, which needs less RAM at boot.
3. Automate the controller setup with Ansible.
4. Add Slurm, then monitoring.
