# 04 Worker Node and Network Boot

[Back to README](../README.md) · Previous: [03 Warewulf](03-warewulf.md) · Next: [05 Issues](05-issues.md)

**Goal:** a VM with no disk that boots Rocky Linux 9 from the controller.

`wwctl` commands run on the controller as root. `virsh` commands run on the Ubuntu host.

## 1. Import the node image

```bash
wwctl image import docker://ghcr.io/warewulf/warewulf-rockylinux:9 rockylinux-9
wwctl image list
wwctl image kernels rockylinux-9                      # a kernel must be listed
```

An ordinary application container does not work here, because it has no kernel or init system.

### Change the image

```bash
wwctl image shell rockylinux-9                        # interactive
wwctl image exec rockylinux-9 -- /usr/bin/dnf -y install vim wget curl git htop tcpdump iproute
wwctl image build rockylinux-9
```

- Use **full paths** with `image exec`. A plain `ls` failed, while `/bin/ls` worked.
- `image exec` rebuilds the image automatically when it finishes.
- `dnf install` on the controller changes the controller. `wwctl image exec` changes the workers.

## 2. Create the diskless VM

The definition is in [`configs/libvirt/hpc-worker01.xml`](../configs/libvirt/hpc-worker01.xml). The important parts:

```xml
<memory unit='MiB'>4096</memory>            <!-- 3000 MiB caused a kernel panic -->
<os>
  <type arch='x86_64' machine='q35'>hvm</type>
  <!-- no <boot dev='network'/> here: it conflicts with <boot order> below -->
</os>
<interface type='network'>
  <source network='hpc-provisioning'/>
  <model type='virtio'/>
  <boot order='1'/>
</interface>
<!-- no <disk> element: the worker is diskless on purpose -->
```

```bash
virt-xml-validate configs/libvirt/hpc-worker01.xml
virsh define configs/libvirt/hpc-worker01.xml         # registers the VM, does not start it
virsh list --all
virsh domblklist hpc-worker01                         # empty: no disk
virsh domiflist hpc-worker01                          # note the MAC address
```

The MAC address here is `52:54:00:89:07:ea`. libvirt generates a new one if the VM is created again, and the node must then be updated.

## 3. Register the node

```bash
wwctl node add cn01 \
  --ipaddr=192.168.100.101 \
  --netmask=255.255.255.0 \
  --netdev=enp7s0 \
  --hwaddr=52:54:00:89:07:ea \
  --image=rockylinux-9 \
  --profile=default
wwctl node list -a cn01
```

| Option | Meaning |
|---|---|
| `--ipaddr` | Permanent address, applied once the OS starts |
| `--netdev` | Interface name on the **worker** |
| `--hwaddr` | The worker's real MAC, not the example value from a guide |

> **About `enp7s0`:** this is the name of the *controller's* provisioning NIC. The worker's NIC is on PCI bus 1, so its natural name would be `enp1s0`. It can still work, because the `udev.netname` overlay is meant to name the interface from its MAC address. Check on the worker with `ip -br addr`.

A node can be changed at any time. There is no need to delete it and add it again:

```bash
wwctl node set cn01 --ipaddr=192.168.100.101
wwctl node set cn01 --hwaddr=52:54:00:89:07:ea
```

## 4. Two IP addresses are normal

| Moment | Address | Source |
|---|---|---|
| During PXE boot | `192.168.100.200` to `.220` | DHCP range in `warewulf.conf` |
| After the OS starts | `192.168.100.101` | `--ipaddr` of the node |

Seeing `.200` in the DHCP and Warewulf logs is therefore **not an error**. The node's own address must stay **outside** the DHCP range.

## 5. Root filesystem and memory

```bash
wwctl node set cn01 --root=tmpfs
wwctl overlay build cn01
wwctl node list -a cn01                               # Root  SUPERSEDED  tmpfs
```

`SUPERSEDED` means the node's value replaces the profile's `initramfs` value.

`tmpfs` alone did **not** fix the kernel panic. More RAM did:

```bash
free -h                                               # check the host has enough free RAM
virsh destroy hpc-worker01                            # only if it is stuck
virsh setmaxmem hpc-worker01 4G --config
virsh setmem hpc-worker01 4G --config
virsh dominfo hpc-worker01                            # 4194304 KiB
```

## 6. Boot

```bash
virsh start hpc-worker01
```

Watch the screen in virt-manager, and on the controller:

```bash
journalctl -u warewulfd.service -f
wwctl node status
```

Expected log, shortened:

```text
stage:kernel   send .../vmlinuz -> cn01
stage:image    send .../rockylinux-9.img.gz -> cn01
stage:system   send .../__SYSTEM__.img.gz -> cn01
stage:runtime  send .../__RUNTIME__.img.gz -> cn01
```

These lines prove the controller *sent* the files. They do not prove the worker booted; the `cn01 login:` prompt does.

## 7. See boot messages in the terminal

`virsh console` was empty because the kernel only wrote to the graphical screen. To send messages to both (not tested in this lab):

```bash
wwctl node set cn01 --kernelargs='console=tty0,"console=ttyS0,115200"'
virsh console hpc-worker01                            # leave with Ctrl + ]
```

The inner quotes are needed because `wwctl` splits values at commas. This command replaces the node's existing kernel arguments.

## 8. User accounts

There is no default username and password. Accounts belong in the image, so that every node gets them.

> **To confirm:** the notes end with these steps and show no output.

The commands suggested at the time:

```bash
wwctl image exec rockylinux-9 -- /usr/bin/passwd root
wwctl image exec rockylinux-9 -- /usr/sbin/useradd -m -U -s /bin/bash worker
wwctl image exec rockylinux-9 -- /usr/bin/passwd worker
wwctl image exec rockylinux-9 -- /usr/bin/id worker
wwctl image exec rockylinux-9 -- /usr/bin/passwd -S worker      # P or PS = password set
```

Two problems to watch for:

1. **The home directory.** `cn01` mounts `/home` from the controller over NFS. The mount hides the `/home/worker` created in the image, so the directory must exist on the **controller**.
2. **The user ID.** NFS compares numbers, not names. A new user in the image normally gets UID 1000, which is probably already `conroller01` on the controller.

A safer version uses the same fixed UID in both places (recommended, not tested in this lab):

```bash
useradd -m -u 2000 -s /bin/bash worker                                          # controller
wwctl image exec rockylinux-9 -- /usr/sbin/useradd -M -u 2000 -s /bin/bash worker  # image
wwctl image exec rockylinux-9 -- /usr/bin/passwd worker
```

If `worker` already exists in the image, use `/usr/sbin/usermod -u 2000 worker` there instead of `useradd`.

Then reboot the worker with `virsh reboot hpc-worker01`, log in and check:

```bash
whoami; hostname; pwd; id
```

One shared password is acceptable only in a lab. Real clusters use SSH keys and central accounts such as LDAP or FreeIPA.

## 9. Final checks

```bash
# on cn01
hostname                                              # cn01
ip -br addr                                           # the permanent node IP
free -h
df -h /                                               # root filesystem is in RAM
ping -c 3 192.168.100.10
```

Reboot the worker once more. **Done when** it returns to `cn01 login:` without help.
