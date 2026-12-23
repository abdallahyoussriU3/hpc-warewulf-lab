# 00 Concepts

[Back to README](../README.md) · Next: [01 KVM host](01-kvm-host.md)

## Virtualization stack

| Layer | Job |
|---|---|
| KVM | Linux kernel module that gives VMs hardware acceleration |
| QEMU | Runs the VM and emulates its devices |
| libvirt | Manages VMs, networks and storage |
| `virsh` | Command line for libvirt |
| virt-manager | Graphical tool for libvirt |

`qemu:///system` is the system-wide libvirt instance used in this lab. `qemu:///session` is a separate per-user instance, so VMs made in one do not appear in the other.

## Network boot

| Term | Meaning | In this lab |
|---|---|---|
| PXE | Firmware feature that boots from the network card | Starts the worker |
| DHCP | Gives an IP address and says which boot file to fetch | `dhcpd` on the controller |
| TFTP | Very simple file transfer used by PXE firmware | Sends the iPXE file |
| iPXE | Smarter network bootloader that supports HTTP | `undionly.kpxe` for BIOS |
| Kernel | Core of Linux | Taken from the node image |
| initramfs | Filesystem unpacked into RAM at kernel start | Here, the **whole OS image** |
| NFS | Shares directories over the network | Shares `/home` and `/opt`; not used to boot |

### Boot sequence

```mermaid
sequenceDiagram
    participant W as Worker (no disk)
    participant C as Controller
    W->>C: DHCP request
    C-->>W: Temporary IP and boot file name
    W->>C: TFTP request
    C-->>W: iPXE bootloader
    W->>C: HTTP on port 9873: kernel
    W->>C: HTTP: image (915 MB compressed)
    W->>C: HTTP: system overlay
    W->>C: HTTP: runtime overlay
    Note over W: Kernel unpacks everything into RAM
    Note over W: Warewulf init, then systemd
    Note over W: cn01 login
```

This is **single-stage** boot. In **two-stage** boot, a small dracut initramfs starts first and then downloads the image.

## Warewulf

| Term | Meaning |
|---|---|
| Node | One machine, identified by its MAC address |
| Image | The OS files shared by all nodes. Built from a container image, but it does not run as a container |
| Profile | Settings inherited by many nodes. A node's own value wins and is shown as `SUPERSEDED` |
| System overlay | Per-node files applied at boot, such as hostname and network |
| Runtime overlay | Files refreshed while the node is running, such as hosts and SSH keys |
| Stateless | Local changes disappear at reboot, so permanent changes go in the image or an overlay |

| File | Describes |
|---|---|
| `warewulf.conf` | The server: IP, DHCP, TFTP, NFS, paths |
| `nodes.conf` | The nodes and profiles. Edit it with `wwctl`, not by hand |

## Why these choices

- **KVM instead of VirtualBox or VMware:** it is native to Linux and can be managed fully from the command line.
- **Warewulf instead of xCAT:** it is simpler to learn and built around stateless images. xCAT covers more hardware management and has an Ubuntu install guide.
- **Rocky Linux 9 controller:** Warewulf publishes RPMs for Enterprise Linux.
- **One tool per controller:** Warewulf and xCAT both want to control DHCP and TFTP, so they should not share a controller.
- **Two networks:** the controller must be the only DHCP server the worker can reach.
