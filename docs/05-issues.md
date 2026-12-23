# 05 Issues and Lessons Learned

[Back to README](../README.md) · Previous: [04 Worker](04-worker-pxe-boot.md) · Next: [06 Commands](06-commands.md)

Each entry gives the symptom, cause, fix and lesson. **Status** says how sure we are:

- **Fixed:** later output shows it working.
- **Explained:** the cause is known; the fix was not shown in the notes.
- **To confirm:** check it on the machine.

| # | Issue | Area | Status |
|---|---|---|---|
| [1](#1-wrong-libvirt-address) | Wrong libvirt address | KVM | Fixed |
| [2](#2-controller-ip-changed-after-a-restart) | Controller IP changed after a restart | Network | To confirm |
| [3](#3-reservation-refused-existing-dhcp-host-entry) | Reservation refused: existing DHCP host entry | Network | To confirm |
| [4](#4-make-command-not-found) | `make: command not found` | Build | Fixed |
| [5](#5-go-no-such-file-or-directory) | `go: No such file or directory` | Build | Fixed |
| [6](#6-firewalld-does-not-know-the-warewulf-service) | firewalld does not know `warewulf` | Firewall | Explained |
| [7](#7-warewulf-configuration-file-not-found) | Warewulf configuration file not found | Paths | Fixed |
| [8](#8-wwctl-command-not-found-as-root) | `wwctl: command not found` as root | Paths | Fixed for `sudo -i` |
| [9](#9-tftp-dhcp-and-nfs-services-not-found) | TFTP, DHCP and NFS services not found | Services | Fixed |
| [10](#10-ipxe-binary-could-not-be-copied) | iPXE binary could not be copied | PXE | Fixed |
| [11](#11-conflicting-boot-settings-in-the-vm-xml) | Conflicting boot settings in the VM XML | KVM | Fixed |
| [12](#12-node-registered-with-example-values) | Node registered with example values | Warewulf | Fixed |
| [13](#13-kernel-panic-initramfs-unpacking-failed) | **Kernel panic: initramfs unpacking failed** | Boot | **Fixed** |
| [14](#14-worker-gets-200-instead-of-101) | Worker gets `.200` instead of `.101` | DHCP | To confirm |
| [15](#15-setting-kernelargs-replaced-the-defaults) | Setting kernel arguments replaced the defaults | Boot | To confirm |
| [16](#16-virsh-console-shows-nothing) | `virsh console` shows nothing | KVM | Explained |
| [17](#17-worker-ignores-virsh-shutdown) | Worker ignores `virsh shutdown` | KVM | Fixed |
| [18](#18-commands-in-the-image-fail) | Commands in the image fail | Warewulf | Fixed |
| [19](#19-small-command-mistakes) | Small command mistakes | Various | Fixed |

---

## 1. Wrong libvirt address

**Symptom:** `virsh -c qemu://system list --all` fails.

**Cause:** two slashes instead of three. With two, `system` is read as a remote host name.

**Fix:**

```bash
virsh -c qemu:///system list --all
```

## 2. Controller IP changed after a restart

**Symptom:** `ssh controller` stopped working. The SSH config had `192.168.122.67`, but the VM now had `.68`.

**Cause:** the DHCP reservation for `.67` belonged to a different MAC address, so the VM received any free address.

| | MAC |
|---|---|
| Reservation | `52:54:00:ab:cd:01` |
| Real NIC | `52:54:00:29:01:e6` |

**Fix:** [replace the reservation](02-controller-vm.md#5-give-the-controller-a-fixed-management-ip).

**Lesson:** compare the MAC in `virsh domiflist` with the one in `virsh net-dumpxml default`. The `<mac>` line directly under `<bridge>` belongs to the bridge, not to the VM.

## 3. Reservation refused: existing DHCP host entry

**Symptom:**

```text
error: Requested operation is not valid: there is an existing dhcp host entry in network 'default' that matches "<host mac='52:54:00:29:01:e6' name='controller01' ip='192.168.122.68'/>"
```

**Cause:** the old entry already used the **name** `controller01`. libvirt refuses a new entry that shares a MAC, name or IP with an existing one. The error reads as if the MAC exists already, but the MAC and IP were both different.

**Fix:** delete the old entry first, then add the new one. Check the result:

```bash
virsh net-dumpxml default --inactive | grep "<host"
```

## 4. `make: command not found`

**Symptom:** `PREFIX=/usr/local make defaults` fails.

**Cause:** Rocky minimal does not include `make`, and the Warewulf quickstart commands do not list it.

**Fix:** `sudo dnf install -y make`

## 5. `go: No such file or directory`

**Symptom:** `make defaults` runs but prints `make: go: No such file or directory`.

**Cause:** the Go compiler was missing. Warewulf is written in Go. See [issue 9](#9-tftp-dhcp-and-nfs-services-not-found) for the likely reason.

**Fix:** remove the file made by the failed attempt, then repeat:

```bash
sudo dnf install -y golang
go version
rm -f Defaults.mk
PREFIX=/usr/local make defaults
```

## 6. firewalld does not know the `warewulf` service

**Symptom:** `INVALID_SERVICE: Zone 'public': 'warewulf' not among existing services`

**Cause:** the service is defined in `/usr/lib/firewalld/services/warewulf.xml`. `make install` creates this file, and firewalld reads it only after a restart.

**Fix:**

```bash
ls -l /usr/lib/firewalld/services/warewulf.xml        # must exist
sudo systemctl restart firewalld
sudo firewall-cmd --permanent --add-service=warewulf
sudo firewall-cmd --reload
```

## 7. Warewulf configuration file not found

**Symptom:** `cat: /etc/warewulf/warewulf.config: No such file or directory`

**Cause:** two mistakes. The file ends in `.conf`, and a build with `PREFIX=/usr/local` puts it under `/usr/local/etc`.

**Fix:**

```bash
sudo find /usr/local/etc /etc -name "warewulf.conf" 2>/dev/null
sudo cat /usr/local/etc/warewulf/warewulf.conf
```

**Lesson:** when following the official docs, translate the paths with [this table](03-warewulf.md#what-prefixusrlocal-changes).

## 8. `wwctl: command not found` as root

**Symptom:** `wwctl` works for the normal user, but not after `sudo -i` or with `sudo wwctl`.

**Cause:** two separate search paths leave out `/usr/local/bin`: root's login `PATH`, and the `secure_path` setting of `sudo`.

**Fix for `sudo -i`** (used in this lab):

```bash
echo 'export PATH="/usr/local/bin:$PATH"' > /etc/profile.d/local-bin.sh
chmod 644 /etc/profile.d/local-bin.sh
```

**Fix for `sudo wwctl`** (still failing on 22 December): run `sudo /usr/local/bin/wwctl ...`, or run `sudo visudo` and add `/usr/local/bin` to the `secure_path` line.

**Related question:** no Linux group gives access to `wwctl` without `sudo`. The `wheel` group only allows a user to run `sudo`.

## 9. TFTP, DHCP and NFS services not found

**Symptom:** `wwctl configure --all` stopped three times, once per service:

```text
Failed to restart tftp.service: Unit tftp.service not found.
Failed to restart nfs-server.service: Unit nfs-server.service not found.
ERROR: failed to start: failed to run start cmd: exit status 5
```

**Cause:** the packages were not installed. `wwctl configure` sets up services; it does not install them.

**Why were they missing, after the install command had been run?** Most likely that command failed completely:

- It listed all packages in one `dnf install` line.
- `libassuan-devel` and `gpgme-devel` need the `crb` repository, which had not been enabled.
- If `dnf` cannot find one package, it installs none of the list.

This matches the evidence: `golang`, TFTP, DHCP, NFS and iPXE were all in that one line, and all were missing. Being a normal user or root made no difference, because packages are always installed for the whole system. To check:

```bash
dnf history list
dnf repolist | grep crb
```

**Fix:**

```bash
dnf config-manager --set-enabled crb
dnf install -y tftp-server dhcp-server nfs-utils
systemctl daemon-reload
wwctl configure --all
```

**Lesson:** read the last lines of a `dnf` command. `Complete!` means it worked. Then check with `rpm -q <package>`.

## 10. iPXE binary could not be copied

**Symptom:**

```text
WARN : ipxe binary could not be copied, booting may not work: open /usr/local/share/ipxe/undionly.kpxe: no such file or directory
```

**Cause:** two problems together. The iPXE packages were not installed, and Warewulf looked in `/usr/local/share/ipxe` while Rocky installs to `/usr/share/ipxe`.

**How it was found:**

```bash
rpm -qa | grep -i ipxe                                # empty: not installed
dnf list available 'ipxe*'
dnf provides '*/ipxe-snponly-x86_64.efi'              # shows package and real path
grep -A5 -B2 ipxe /usr/local/etc/warewulf/warewulf.conf
```

**Fix:**

```bash
dnf install -y ipxe-bootimgs-x86 ipxe-bootimgs-aarch64
vi /usr/local/etc/warewulf/warewulf.conf              # ipxesource: /usr/share/ipxe
wwctl configure tftp
ls -lah /var/lib/tftpboot/warewulf/
```

**Lesson:** `dnf provides '*/filename'` answers "which package has this file?".

## 11. Conflicting boot settings in the VM XML

**Symptom:**

```text
error: unsupported configuration: per-device boot elements cannot be used together with os/boot elements
```

**Cause:** the XML set the boot order twice: `<boot dev='network'/>` in `<os>` and `<boot order='1'/>` in the NIC.

**Fix:** remove `<boot dev='network'/>` and keep `<boot order='1'/>`.

## 12. Node registered with example values

**Risk:** the guide's command contained an example MAC (`52:54:00:12:34:56`) and an example interface (`ens3`). A node with the wrong MAC is not recognised at boot.

**Fix:** get the real MAC from `virsh domiflist hpc-worker01`, then check the node with `wwctl node list -a cn01`. The final node has the correct MAC.

**Still open:** the interface is set to `enp7s0`, which is the controller's name for its NIC. See the [note on `enp7s0`](04-worker-pxe-boot.md#3-register-the-node).

## 13. Kernel panic: initramfs unpacking failed

**The main problem of this project.**

**Symptom:** the worker downloaded everything, then stopped:

```text
Initramfs unpacking failed: write error
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

**Cause:** not enough RAM. The worker had 3000 MiB, not the 4 GB it was believed to have. In single-stage boot, the compressed image and the unpacked copy are in RAM at the same time:

| In RAM during unpacking | Size |
|---|---|
| Compressed image | 915 MB |
| Unpacked image | about 1.2 GB |
| **Total before the kernel, overlays and other limits** | **about 2.1 GB of 2.9 GB** |

The kernel also limits how much memory a RAM filesystem may use, so it can fail before memory is completely full. The second error only follows from the first: with no unpacked filesystem, there is nothing to mount.

**What was ruled out:**

| Check | Command | Result |
|---|---|---|
| Were the files sent? | `journalctl -u warewulfd.service -f` | All four stages sent |
| Is the compressed file valid? | `gzip -t rockylinux-9.img.gz; echo $?` | `0` |
| Is the archive readable? | `cpio -it < rockylinux-9.img` | Exit code 0, 26,767 entries |
| Is the controller disk full? | `df -h /usr/local/var/warewulf` | 27 GB free |
| Is the right kernel used? | `wwctl image kernels rockylinux-9` | Yes |
| **How much RAM does the worker have?** | `virsh dominfo hpc-worker01` | **3072000 KiB: too low** |

**What did not help:** changing the node's IP or interface, `--root=tmpfs`, and `wwinit.tmpfs.size=75%`. That last setting is only read by dracut, which single-stage boot does not use.

**Fix:**

```bash
virsh destroy hpc-worker01
virsh setmaxmem hpc-worker01 4G --config
virsh setmem hpc-worker01 4G --config
virsh start hpc-worker01
```

The worker then reached `cn01 login:`.

**Lessons:**

- Check what the VM **really** has (`virsh dominfo`), not what the plan says.
- Change one thing at a time. Only the RAM changed in the last test, so the cause is clear.
- If the image grows, the RAM must grow too. Two-stage boot avoids most of this.

## 14. Worker gets `.200` instead of `.101`

**Symptom:** the node was set to `192.168.100.101`, but the logs showed `192.168.100.200`.

**Cause: this is normal behaviour.** With `template: default`, nodes use the DHCP range while booting and change to their own address when the OS starts. The kernel panic came first, so the worker never reached the second step.

**What went wrong:** the node's address was then changed to `192.168.100.200` to match the logs. That is inside the DHCP range, so another booting machine could be given the same address.

**Fix:**

```bash
wwctl node set cn01 --ipaddr=192.168.100.101
wwctl overlay build cn01
wwctl node list -a cn01 | grep Ipaddr
```

Reboot the worker and check with `ip -br addr`.

**Option:** to use `.101` during boot as well, set `template: static` under `dhcp:` in `warewulf.conf`. Then run `wwctl configure dhcp` again after every node change.

## 15. Setting `kernelargs` replaced the defaults

**Symptom:**

```text
default:
  kernel.kernelargs: [quiet, crashkernel=no, net.ifnames=1] → [wwinit.tmpfs.size=75%]
```

**Cause:** `--kernelargs` replaces the whole list. It does not add to it. The debug arguments on `cn01` were also entered with spaces, so they were saved as one item instead of three.

**Fix:** restore the profile and remove the debug arguments:

```bash
wwctl profile set default --kernelargs="quiet,crashkernel=no,net.ifnames=1"
wwctl node set cn01 --kernelargs=UNDEF
wwctl profile list -a default | grep Kernel.Args
wwctl node list -a cn01 | grep Kernel.Args
```

**Lesson:** read the `[old] → [new]` line before answering `y`. Separate values with commas.

## 16. `virsh console` shows nothing

**Symptom:** the error appeared in virt-manager, but `virsh console hpc-worker01` stayed empty.

**Cause:** they are two different devices. The serial port existed in the VM, but the kernel had not been told to write to it.

**Fix:** [add serial console arguments](04-worker-pxe-boot.md#7-see-boot-messages-in-the-terminal). Until then, use virt-manager.

## 17. Worker ignores `virsh shutdown`

**Symptom:** virsh prints `Domain 'hpc-worker01' is being shutdown`, but the VM stays `running`.

**Cause:** `shutdown` only asks the guest OS to turn off. After a kernel panic, no OS is running to answer.

**Fix:**

```bash
virsh destroy hpc-worker01                            # cuts the power, does NOT delete the VM
```

**Lesson:** use `destroy` only on a stuck or diskless VM. `running` means the VM process exists, not that Linux has booted.

## 18. Commands in the image fail

**Symptom 1:** `wwctl image exec rockylinux-9 -- ls -lh /boot/` gives `no such file or directory`.

**Cause and fix:** `image exec` needs the full path: `/bin/ls`.

**Symptom 2:** `/bin/ls -lh /boot/initramfs*` lists files that do not exist in the image.

**Cause and fix:** the controller's shell expanded `*` using its *own* `/boot`. Expand it inside the image instead:

```bash
wwctl image exec rockylinux-9 -- /bin/sh -c 'ls -lh /boot/initramfs*'
```

## 19. Small command mistakes

| Typed | Correct |
|---|---|
| `wwctl node show cn01` | `wwctl node list -a cn01` |
| `systemctl warewulfd` | `systemctl status warewulfd` |
| `virsh domstat hpc-worker01` | `virsh domstate` (state) or `virsh domstats` (statistics) |
| `rpm -ql \| grep -i ipxe` | `rpm -qa \| grep -i ipxe` (`-ql` needs a package name) |
| `virsh dommemstat` on a stopped VM | Start the VM first, or use `virsh dominfo` |

---

## General lessons

1. **Find the failing layer first.** VM → network → DHCP → TFTP → iPXE → HTTP → kernel → OS. Each layer has its own log.
2. **A command that finishes is not proof.** Check the service, the port and the real result.
3. **Compare the plan with reality.** The wrong MAC, the wrong RAM and the wrong path were all visible in one command.
4. **`PREFIX` changes every path** in the documentation.
5. **Collect evidence before rebuilding.** Rebuilding the image would not have fixed the RAM problem.
6. **Check AI answers against the output and the official docs.** The `.200` address was treated as a fault, but it was normal.

## References

- [Warewulf: Enterprise Linux quickstart](https://warewulf.org/docs/main/getting-started/el-quickstart.html) (CRB repository, source install)
- [Warewulf: server configuration](https://warewulf.org/docs/main/server/configuration.html) (DHCP template)
- [Warewulf: cluster nodes](https://warewulf.org/docs/main/nodes/nodes.html) (setting and clearing fields)
- [Warewulf: syncuser](https://warewulf.org/docs/main/images/syncuser.html) (user IDs across nodes)
- [CIQ: Warewulf DHCP best practices](https://kb.ciq.com/article/warewulf/ww-dhcp-best-practices) (range must not overlap node IPs)
- [CIQ: tmpfs and swap](https://kb.ciq.com/article/warewulf/ww-tmpfs-swap-memory) (`wwinit.tmpfs.size` is dracut only)
- [CIQ: two-stage booting](https://kb.ciq.com/article/warewulf/ww-two-stage-booting)
