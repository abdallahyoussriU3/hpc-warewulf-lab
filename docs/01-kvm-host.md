# 01 KVM Host and Networks

[Back to README](../README.md) · Previous: [00 Concepts](00-concepts.md) · Next: [02 Controller VM](02-controller-vm.md)

**Runs on:** Ubuntu 22.04 host (Intel CPU, 16 GB RAM, SSD with 100+ GB free)

**Goal:** a working KVM host with one NAT network and one isolated network.

## 1. Check hardware virtualization

```bash
kvm-ok                                                # "KVM acceleration can be used"
lscpu | grep -E 'Architecture|Virtualization'         # VT-x on Intel
grep -m1 -o 'vmx' /proc/cpuinfo                       # vmx
lsmod | grep kvm                                      # kvm_intel and kvm
ls -l /dev/kvm
```

`kvm-ok` comes from the `cpu-checker` package installed in the next step.

## 2. Install the packages

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y \
    qemu-kvm \
    libvirt-daemon-system \
    libvirt-clients \
    virt-manager \
    bridge-utils \
    cpu-checker
```

## 3. Start libvirt and set permissions

```bash
sudo systemctl enable --now libvirtd
sudo systemctl is-active libvirtd                     # active

sudo adduser "$USER" libvirt
sudo adduser "$USER" kvm
```

Log out and back in, then check:

```bash
groups                                                # must include libvirt
virsh -c qemu:///system list --all                    # note the THREE slashes
sudo virt-host-validate qemu
```

## 4. Create a shortcut for `virsh`

Without this, every command needs `-c qemu:///system`. Add this line to `~/.bashrc`:

```bash
alias virsh='virsh -c qemu:///system'
```

```bash
source ~/.bashrc
alias virsh                                           # check it
```

> **Note:** `sudo virsh` does not use the alias, because `sudo` ignores aliases. It still works, because root connects to `qemu:///system` by default. As a member of the `libvirt` group you do not need `sudo` for `virsh`.

The remaining pages assume this alias is active.

## 5. Check the NAT network

```bash
virsh net-list --all
virsh net-start default                               # only if inactive
virsh net-autostart default
```

`default` uses bridge `virbr0` and `192.168.122.0/24`. It gives the controller internet access.

## 6. Create the isolated provisioning network

First check that the subnet is free:

```bash
ip -4 route                                           # 192.168.100.0/24 must not be listed
```

Definition ([`configs/libvirt/hpc-provisioning.xml`](../configs/libvirt/hpc-provisioning.xml)):

```xml
<network>
  <name>hpc-provisioning</name>
  <bridge name='virbr-hpc' stp='on' delay='0'/>
</network>
```

It has no `<forward>`, so there is no internet access. It has no `<ip>` or `<dhcp>`, so libvirt will not answer DHCP requests. **The controller must be the only DHCP server here.**

```bash
virsh net-define configs/libvirt/hpc-provisioning.xml
virsh net-start hpc-provisioning
virsh net-autostart hpc-provisioning
```

## 7. Verify

```bash
virsh net-list --all                                  # both active, autostart yes
ip -br link show virbr-hpc
bridge link
virsh net-dumpxml hpc-provisioning                    # no <ip> and no <dhcp>
```

**Done when:** both networks are active and `hpc-provisioning` has no DHCP section.
