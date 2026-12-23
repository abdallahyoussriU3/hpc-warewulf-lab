# 06 Command Reference

[Back to README](../README.md) · Previous: [05 Issues](05-issues.md)

**Used** column:

- **Yes:** you ran it, or ticked it off as done, in the saved notes.
- **Guide:** it was a step or suggestion in the notes, with no output shown.
- **New:** added while writing this documentation; not run in the lab.

`virsh` commands assume the alias `virsh='virsh -c qemu:///system'`. `wwctl` commands run as root.

## Ubuntu host

### KVM and libvirt setup

| Command | Purpose | Used |
|---|---|---|
| `kvm-ok` | Check that KVM acceleration works | Yes |
| `lscpu \| grep -E 'Architecture\|Virtualization'` | Show CPU virtualization support | Yes |
| `grep -m1 -o 'vmx' /proc/cpuinfo` | Check the Intel VT-x flag | Yes |
| `lsmod \| grep kvm` | Check that the KVM modules are loaded | Yes |
| `ls -l /dev/kvm` | Check the KVM device | Yes |
| `sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients virt-manager bridge-utils cpu-checker` | Install the virtualization packages | Yes |
| `sudo systemctl enable --now libvirtd` | Start libvirt now and at boot | Yes |
| `sudo systemctl is-active libvirtd` | Check that libvirt is running | Yes |
| `sudo adduser "$USER" libvirt` | Allow the user to manage VMs | Yes |
| `sudo adduser "$USER" kvm` | Allow the user to use `/dev/kvm` | Yes |
| `groups` | Show the user's groups | Yes |
| `sudo virt-host-validate qemu` | Check the host is ready for VMs | Guide |
| `virt-manager` | Open the graphical manager | Yes |
| `source ~/.bashrc` | Load a new alias | Guide |
| `alias virsh` | Show the alias | Guide |

### Networks

| Command | Purpose | Used |
|---|---|---|
| `virsh net-list --all` | List networks | Yes |
| `virsh net-define hpc-provisioning.xml` | Register a network from XML | Yes |
| `virsh net-start hpc-provisioning` | Start a network | Yes |
| `virsh net-autostart hpc-provisioning` | Start it at boot | Yes |
| `virsh net-dumpxml default` | Show the running network configuration | Yes |
| `virsh net-dumpxml default --inactive` | Show the saved network configuration | Yes |
| `virsh net-dhcp-leases default` | Show addresses given to VMs | Yes |
| `virsh net-update default add ip-dhcp-host "<host .../>" --live --config` | Reserve an IP for a MAC | Yes |
| `virsh net-update default delete ip-dhcp-host "<host mac='...'/>" --live --config` | Remove a reservation | Guide |
| `ip -4 route` | Check for subnet conflicts | Guide |
| `ip -br link show virbr-hpc` | Check the bridge | Yes |
| `bridge link` | Show the ports of bridges | Guide |

### VM information

| Command | Purpose | Used |
|---|---|---|
| `virsh list --all` | List VMs and their state | Yes |
| `virsh domstate hpc-worker01` | Show the state only | Yes |
| `virsh dominfo hpc-worker01` | Show CPU, RAM and state | Yes |
| `virsh domiflist hpc-worker01` | Show NICs and MAC addresses | Yes |
| `virsh domblklist hpc-worker01` | Show disks (empty = diskless) | Yes |
| `virsh domifaddr hpc-controller` | Show the VM's IP address | Guide |
| `virsh domifaddr hpc-controller --source lease` | Same, from DHCP leases | Guide |
| `virsh domifaddr hpc-controller --source agent` | Same, from the guest agent | Guide |
| `virsh vcpucount hpc-worker01` | Show vCPU numbers | Guide |
| `virsh dommemstat hpc-worker01` | Show memory statistics (VM must be running) | Yes |
| `virsh domstats hpc-worker01 --vcpu --balloon` | Show CPU and memory use | Yes |
| `virsh dumpxml hpc-worker01` | Show the full VM definition | Yes |
| `virsh dumpxml hpc-worker01 \| grep -A5 "<os>"` | Show only the boot section | Yes |
| `virsh dumpxml hpc-worker01 \| grep -A5 "<interface"` | Show only the NIC section | Yes |
| `virsh dumpxml hpc-worker01 \| grep -A8 -B3 -E 'serial\|console\|graphics'` | Show the console devices | Yes |
| `virsh dumpxml --inactive hpc-worker01 > hpc-worker01.xml` | Save a clean backup | New |

### VM control

| Command | Purpose | Used |
|---|---|---|
| `virt-xml-validate hpc-worker01.xml` | Check the XML before using it | Guide |
| `virsh define hpc-worker01.xml` | Register a VM without starting it | Yes |
| `virsh start hpc-worker01` | Start the VM | Yes |
| `virsh shutdown hpc-worker01` | Ask the guest to shut down | Yes |
| `virsh shutdown hpc-worker01 --mode acpi` | Same, using ACPI only | Yes |
| `virsh reboot hpc-worker01` | Ask the guest to reboot | Guide |
| `virsh destroy hpc-worker01` | Cut the power (does not delete the VM) | Yes |
| `watch -n 2 'virsh domstate hpc-worker01'` | Watch the state change | Yes |
| `virsh console hpc-worker01` | Open the serial console; leave with `Ctrl + ]` | Yes |
| `virsh setmaxmem hpc-worker01 4G --config` | Set the maximum RAM | Guide (worker booted afterwards) |
| `virsh setmem hpc-worker01 4G --config` | Set the RAM | Guide (worker booted afterwards) |
| `virsh attach-device hpc-controller hpc-nic.xml --live --config` | Add a device from XML | New |

### Host checks and SSH

| Command | Purpose | Used |
|---|---|---|
| `free -h` | Show free RAM | Yes |
| `sudo journalctl -k -b \| grep -Ei 'out of memory\|oom-kill\|killed process\|memory allocation failure'` | Look for out-of-memory events | Yes |
| `ssh controller` | Connect using `~/.ssh/config` | Yes |
| `ssh -vvv controller` | Connect with debug output | Guide |
| `ssh -o ConnectTimeout=5 conroller01@192.168.122.68` | Test one address quickly | Guide |

## Controller: Rocky Linux

### System and network

| Command | Purpose | Used |
|---|---|---|
| `cat /etc/os-release` | Show the OS version | Yes |
| `sudo -i` | Open a root shell | Yes |
| `echo $PATH` and `command -v wwctl` | Check whether the shell can find a command | Guide |
| `hostnamectl set-hostname controller01` | Set the hostname | Yes |
| `sudo usermod -aG wheel conroller01` | Allow the user to use `sudo` | Guide |
| `ip -br addr` | Show interfaces and addresses | Guide |
| `ip route show default` | Show the default route | Guide |
| `getent hosts rockylinux.org` | Test DNS | Guide |
| `nmcli device status` | Show NICs | Guide |
| `nmcli connection show` | Show connection profiles | Guide |
| `nmcli connection modify "<NAME>" ipv4.method manual ipv4.addresses 192.168.100.10/24 ipv4.never-default yes` | Set a static IP | Guide |
| `nmcli connection up "<NAME>"` | Apply the change | Guide |
| `timedatectl` and `chronyc tracking` | Check time synchronization | Guide |

### Packages

| Command | Purpose | Used |
|---|---|---|
| `dnf install epel-release` | Add the EPEL repository | Yes |
| `dnf config-manager --set-enabled crb` | Enable CRB, needed for the `-devel` packages | New |
| `dnf install golang {libassuan,gpgme}-devel unzip tftp-server dhcp-server nfs-utils squashfs-tools ipxe-bootimgs-{x86,aarch64}` | Install the Warewulf dependencies | Yes (probably failed, [issue 9](05-issues.md#9-tftp-dhcp-and-nfs-services-not-found)) |
| `dnf install -y make` | Install Make | Yes |
| `dnf install -y golang` | Install Go | Yes |
| `dnf group install "Development Tools"` | Install the full build toolset | Guide |
| `dnf install -y ipxe-bootimgs-x86 ipxe-bootimgs-aarch64` | Install the iPXE files | Yes |
| `rpm -q nfs-utils` | Check that a package is installed | Guide |
| `rpm -qa \| grep -i ipxe` | Search installed packages | Yes |
| `rpm -ql tftp-server` | List the files of a package | Guide |
| `dnf list available 'ipxe*'` | Search available packages | Yes |
| `dnf provides '*/ipxe-snponly-x86_64.efi'` | Find which package has a file | Yes |
| `dnf search ipxe` | Search packages by name | Guide |
| `dnf history list` | Show past installs | New |

### Build Warewulf

| Command | Purpose | Used |
|---|---|---|
| `git clone https://github.com/warewulf/warewulf.git` | Download the source | Yes |
| `PREFIX=/usr/local make defaults` | Set the install paths | Yes |
| `rm -f Defaults.mk` | Remove old defaults before a retry | Guide |
| `make` | Compile | Guide |
| `make install` | Install (with `sudo`) | Yes |
| `grep ipxe Defaults.mk` | Check the chosen iPXE path | Yes |

### Firewall and services

| Command | Purpose | Used |
|---|---|---|
| `firewall-cmd --permanent --add-service=warewulf` | Allow Warewulf; repeat for `dhcp`, `nfs`, `tftp` | Yes |
| `firewall-cmd --reload` | Apply the rules | Guide |
| `firewall-cmd --list-all` | Show the rules | New |
| `firewall-cmd --get-active-zones` | Show which zone each NIC uses | Guide |
| `firewall-cmd --permanent --new-zone=hpc-provisioning` | Create a zone for the provisioning NIC | Guide |
| `firewall-cmd --permanent --zone=hpc-provisioning --change-interface=enp7s0` | Move the NIC to that zone | Guide |
| `firewall-cmd --zone=hpc-provisioning --list-all` | Show that zone's rules | Guide |
| `find ~/warewulf -name "warewulf.xml"` | Find the firewall service file in the source | Guide |
| `systemctl restart firewalld` | Load new service definitions | Guide |
| `systemctl status warewulfd.service` | Check Warewulf | Yes |
| `systemctl status dhcpd tftp.socket nfs-server` | Check the boot services | Yes |
| `systemctl enable --now tftp.socket` | Start TFTP now and at boot | Guide |
| `systemctl enable --now nfs-server` | Start NFS now and at boot | Guide |
| `systemctl daemon-reload` | Reload service files | Guide |
| `systemctl list-unit-files '*tftp*'` | Search for service files | Guide |
| `systemctl --failed` | List failed services | Guide |
| `ss -lntup` | Show open ports | Guide |
| `ss -lunp \| grep ':67'` | Check that DHCP is listening (use `:69` for TFTP) | Guide |

### Logs and boot checks

| Command | Purpose | Used |
|---|---|---|
| `journalctl -u warewulfd.service -f` | Follow the boot requests live | Yes |
| `journalctl -u warewulfd -n 100 --no-pager` | Show the last 100 lines | Guide |
| `journalctl -u NetworkManager -n 100` | Show network connection problems | Guide |
| `journalctl -u dhcpd -n 50 --no-pager` | Show DHCP requests and offers | Yes |
| `journalctl -u tftp.socket -n 50 --no-pager` | Show TFTP socket messages | Yes |
| `grep -n -A10 -B5 '52:54:00:89:07:ea' /etc/dhcp/dhcpd.conf` | Look for the node in the DHCP configuration | Guide |
| `grep -n -A8 -B3 'range ' /etc/dhcp/dhcpd.conf` | Show the DHCP range | Guide |
| `grep -n -A12 -B3 '52:54:00:89:07:ea' /var/lib/dhcpd/dhcpd.leases` | Show the node's lease | Guide |
| `ls -lah /var/lib/tftpboot/warewulf/` | Check the PXE files | Guide |
| `find /var/lib/tftpboot/warewulf -maxdepth 3 -type f -printf '%p %s bytes\n' \| sort` | List the PXE files with sizes | Yes |

### Check the image file

Set the path first:

```bash
IMAGE=/usr/local/var/warewulf/provision/images/rockylinux-9.img
```

| Command | Purpose | Used |
|---|---|---|
| `ls -lh "$IMAGE" "$IMAGE.gz"` | Show the sizes | Yes |
| `file "$IMAGE" "$IMAGE.gz"` | Show the file types | Yes |
| `gzip -t "$IMAGE.gz"; echo $?` | Test the compressed file (`0` = good) | Yes |
| `cpio -it < "$IMAGE" > /tmp/rockylinux-9-cpio-list.txt; echo $?` | Test that the archive is readable | Yes |
| `wc -l /tmp/rockylinux-9-cpio-list.txt` | Count its entries | Yes |
| `tail -n 10 /tmp/rockylinux-9-cpio-list.txt` | Check that it ends normally | Yes |
| `du -sh /usr/local/var/warewulf/chroots/rockylinux-9/rootfs` | Show the unpacked size | Yes |
| `df -h /usr/local/var/warewulf` | Check the disk space | Yes |

## Warewulf

### Server

| Command | Purpose | Used |
|---|---|---|
| `wwctl version` | Show the version | Yes |
| `wwctl configure --all` | Configure and restart all services | Yes |
| `wwctl configure tftp` | Configure only TFTP and iPXE | Guide |
| `wwctl configure dhcp` | Configure only DHCP | Guide |
| `cat /usr/local/etc/warewulf/warewulf.conf` | Show the server configuration | Yes |

### Images

| Command | Purpose | Used |
|---|---|---|
| `wwctl image import docker://ghcr.io/warewulf/warewulf-rockylinux:9 rockylinux-9` | Import the node OS | Yes |
| `wwctl image list` | List images | Yes |
| `wwctl image kernels rockylinux-9` | Show the kernels in the image | Yes |
| `wwctl image shell rockylinux-9` | Open a shell in the image | Guide |
| `wwctl image exec rockylinux-9 -- /bin/rpm -q kernel-core` | Show the kernel package | Yes |
| `wwctl image exec rockylinux-9 -- /bin/ls -lh /boot/` | List files in the image | Yes |
| `wwctl image build rockylinux-9` | Rebuild the image | Guide |
| `wwctl image exec rockylinux-9 -- /usr/sbin/useradd -m -U -s /bin/bash worker` | Create a user in the image | Guide |
| `wwctl image exec rockylinux-9 -- /usr/bin/passwd worker` | Set the user's password | Guide |
| `wwctl image exec rockylinux-9 -- /usr/bin/passwd -S worker` | Check that a password is set | Guide |
| `wwctl image exec rockylinux-9 -- /usr/bin/id worker` | Show the user's UID and groups | Guide |
| `wwctl image exec rockylinux-9 -- /bin/cat /etc/passwd` | List the accounts in the image | Guide |

### Nodes, profiles and overlays

| Command | Purpose | Used |
|---|---|---|
| `wwctl node add cn01 --ipaddr=... --netmask=... --netdev=... --hwaddr=... --image=rockylinux-9 --profile=default` | Register a node | Yes |
| `wwctl node list` | List nodes | Yes |
| `wwctl node list -a cn01` | Show all settings of a node | Yes |
| `wwctl node list -n cn01` | Show its network settings | Guide |
| `wwctl node status` | Show the last boot stage of each node | Yes |
| `wwctl node set cn01 --ipaddr=192.168.100.101` | Change the IP address | Yes (with `.200`) |
| `wwctl node set cn01 --root=tmpfs` | Change the root filesystem type | Yes |
| `wwctl node set cn01 --kernelargs="rd.debug,rd.shell,log_buf_len=1M"` | Set debug arguments for dracut | Yes (with spaces) |
| `wwctl node set cn01 --kernelargs=UNDEF` | Clear a setting | New |
| `wwctl node set --help` | Show all options | Guide |
| `wwctl node edit cn01` | Edit a node in a text editor | Guide |
| `wwctl node export cn01` | Print a node as YAML, useful as a backup | Guide |
| `wwctl node delete cn01` | Delete a node (not needed to change one) | Guide |
| `wwctl profile list -a default` | Show the default profile | Yes |
| `wwctl profile set default --kernelargs="quiet,crashkernel=no,net.ifnames=1"` | Restore the default kernel arguments | Guide |
| `wwctl profile set default --kernelargs="wwinit.tmpfs.size=75%"` | Limit tmpfs; **no effect in this lab** | Yes |
| `wwctl overlay list` | List overlays | Guide |
| `wwctl overlay build cn01` | Rebuild the node's overlays | Guide |

## Worker

| Command | Purpose | Used |
|---|---|---|
| `whoami; hostname; pwd; id` | Check the user after login | Guide |
| `ip -br addr` | Check the interface name and IP | New |
| `free -h` | Check the RAM | Guide |
| `df -h /` | Check that the root filesystem is in RAM | New |
