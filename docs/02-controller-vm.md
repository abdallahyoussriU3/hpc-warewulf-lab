# 02 Controller VM

[Back to README](../README.md) · Previous: [01 KVM host](01-kvm-host.md) · Next: [03 Warewulf](03-warewulf.md)

**Goal:** a Rocky Linux 9 VM with internet on NIC 1, `192.168.100.10` on NIC 2, and SSH on an address that does not change.

## 1. Create the VM

In virt-manager, create a VM from the Rocky Linux 9 x86_64 DVD ISO:

| Setting | Value |
|---|---|
| Name | `hpc-controller` |
| vCPU / RAM | 2 / 4096 MB |
| Disk | 40 GB planned (the root filesystem is 35 GB) |
| Firmware | BIOS |
| NIC 1 | Network `default`, model `virtio` |
| Install type | Minimal |

## 2. Add the second NIC

NIC 2 connects to `hpc-provisioning`. You can add it in virt-manager, or from [`configs/libvirt/hpc-nic.xml`](../configs/libvirt/hpc-nic.xml):

```bash
virsh attach-device hpc-controller configs/libvirt/hpc-nic.xml --live --config
```

> **To confirm:** the notes do not show how `hpc-nic.xml` was applied. This is the standard command for a file like it. The NIC was added again at some point, because its MAC changed from `52:54:00:d4:ea:d6` to `52:54:00:f7:f2:63`.

```bash
virsh domiflist hpc-controller                        # default AND hpc-provisioning
```

## 3. Configure the network inside the VM

```bash
ip -br link
ip -4 addr
ip route show default                                 # must go through the NAT NIC
ping -c 4 1.1.1.1                                     # tests routing
getent hosts rockylinux.org                           # tests DNS
```

Find the provisioning NIC and its connection name:

```bash
nmcli device status
nmcli connection show
```

Its interface name here is `enp7s0`. Give it the static address:

```bash
sudo nmcli connection modify "<PROVISIONING_CONNECTION>" \
  ipv4.method manual \
  ipv4.addresses 192.168.100.10/24 \
  ipv4.never-default yes \
  ipv4.gateway "" \
  ipv4.dns ""
sudo nmcli connection up "<PROVISIONING_CONNECTION>"
ip -4 addr show enp7s0                                # 192.168.100.10/24
```

`never-default` keeps internet traffic on NIC 1.

## 4. Hostname, tools and SSH

```bash
sudo hostnamectl set-hostname controller01
hostnamectl

sudo dnf update -y
sudo dnf install -y vim wget curl git bind-utils tcpdump net-tools chrony bash-completion openssh-server
sudo systemctl enable --now chronyd sshd
timedatectl
chronyc tracking
```

## 5. Give the controller a fixed management IP

libvirt hands out NIC 1's address by DHCP, so it can change after a restart. A reservation ties it to the MAC address.

On the host, find the real MAC and the current reservation:

```bash
virsh domiflist hpc-controller                        # NIC 1: 52:54:00:29:01:e6
virsh net-dhcp-leases default
virsh net-dumpxml default                             # running configuration
virsh net-dumpxml default --inactive                  # saved configuration
```

Remove the old entry, which had the wrong MAC, then add the correct one:

```bash
virsh net-update default delete ip-dhcp-host \
  "<host mac='52:54:00:ab:cd:01'/>" --live --config

virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:29:01:e6' name='controller01' ip='192.168.122.67'/>" --live --config
```

`--live` changes the running network and `--config` saves the change. Use both.

Restart the VM to get the new address:

```bash
virsh shutdown hpc-controller
virsh list --all                                      # wait for "shut off"
virsh start hpc-controller
virsh net-dhcp-leases default                         # 192.168.122.67
```

## 6. SSH shortcut on the host

Add to `~/.ssh/config` ([example](../configs/ssh/config.example)):

```text
Host controller
    HostName 192.168.122.67
    User conroller01
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

```bash
ssh controller
```

**Done when:** `ssh controller` works after a VM restart, the controller has internet access, and NIC 2 has `192.168.100.10`.

> The host cannot ping `192.168.100.10`, because `virbr-hpc` has no host IP address. That is expected with this network design.
