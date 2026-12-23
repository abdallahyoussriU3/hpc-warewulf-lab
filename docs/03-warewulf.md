# 03 Warewulf Installation and Configuration

[Back to README](../README.md) · Previous: [02 Controller VM](02-controller-vm.md) · Next: [04 Worker](04-worker-pxe-boot.md)

**Runs on:** the controller, Rocky Linux 9.9

**Goal:** `wwctl configure --all` finishes with no warnings or errors.

This page uses the **corrected order**. The errors met the first time are in [05 Issues](05-issues.md).

## 1. Install the dependencies

```bash
sudo dnf install -y git make epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install -y golang {libassuan,gpgme}-devel unzip \
    tftp-server dhcp-server nfs-utils squashfs-tools \
    ipxe-bootimgs-{x86,aarch64}
```

The `crb` repository is required: it provides `libassuan-devel` and `gpgme-devel`. If `dnf` cannot find one package in a list, it installs **none** of them.

Check before continuing:

```bash
make --version
go version
rpm -q golang tftp-server dhcp-server nfs-utils ipxe-bootimgs-x86 ipxe-bootimgs-aarch64
```

## 2. Build and install from source

```bash
git clone https://github.com/warewulf/warewulf.git
cd warewulf
git checkout 69caddc8                                 # the commit used in this lab
PREFIX=/usr/local make defaults
make
sudo make install
```

If `make defaults` was run while a tool was missing, delete its output first: `rm -f Defaults.mk`.

> **Alternative for next time:** a release RPM is simpler and uses the standard paths under `/etc/warewulf`. This lab built the development branch, so its version is 433 commits after 4.7.0.

### What `PREFIX=/usr/local` changes

| Item | Standard RPM path | This lab |
|---|---|---|
| Commands | `/usr/bin` | `/usr/local/bin` |
| Configuration | `/etc/warewulf` | `/usr/local/etc/warewulf` |
| Images and overlays | `/var/lib/warewulf` | `/usr/local/var/warewulf` |
| iPXE source | `/usr/share/ipxe` | `/usr/local/share/ipxe` (**must be changed**, see step 5) |
| PXE files served | `/var/lib/tftpboot/warewulf` | Same |

## 3. Make `wwctl` available to root

`/usr/local/bin` is not in root's `PATH` on Rocky.

```bash
sudo -i
echo 'export PATH="/usr/local/bin:$PATH"' > /etc/profile.d/local-bin.sh
chmod 644 /etc/profile.d/local-bin.sh
exit
sudo -i
wwctl version                                         # 4.7.0+433.g69caddc8-1
```

This works in a `sudo -i` shell. `sudo wwctl ...` still fails; use `sudo /usr/local/bin/wwctl ...` or see [issue 8](05-issues.md#8-wwctl-command-not-found-as-root).

**The rest of this page runs as root.**

## 4. Open the firewall

```bash
systemctl restart firewalld                           # loads the new "warewulf" service
firewall-cmd --permanent --add-service=warewulf
firewall-cmd --permanent --add-service=dhcp
firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-service=tftp
firewall-cmd --reload
firewall-cmd --list-all
```

This opens the services in the `public` zone. A stricter setup puts only the provisioning NIC in its own zone.

## 5. Edit `warewulf.conf`

```bash
cp /usr/local/etc/warewulf/warewulf.conf /usr/local/etc/warewulf/warewulf.conf.backup
vi /usr/local/etc/warewulf/warewulf.conf
```

Values that matter here (full file: [`configs/warewulf/warewulf.conf`](../configs/warewulf/warewulf.conf)):

```yaml
ipaddr: 192.168.100.10          # controller IP on the provisioning network
netmask: 255.255.255.0
network: 192.168.100.0
dhcp:
    enabled: true
    template: default           # nodes use the range below while booting
    range start: 192.168.100.200
    range end: 192.168.100.220
paths:
    ipxesource: /usr/share/ipxe # where the Rocky packages put iPXE
```

Check that the iPXE files exist:

```bash
ls -l /usr/share/ipxe/undionly.kpxe
ls -l /usr/share/ipxe/ipxe-snponly-x86_64.efi
ls -l /usr/share/ipxe/arm64-efi/snponly.efi
```

| File | Used by |
|---|---|
| `undionly.kpxe` | BIOS machines (this lab's worker) |
| `ipxe-snponly-x86_64.efi` | UEFI x86_64 machines |
| `arm64-efi/snponly.efi` | UEFI ARM64 machines |

## 6. Configure all services

```bash
wwctl configure --all
```

It writes the configuration for `warewulfd`, TFTP, DHCP, NFS, SSH keys and the hosts file, and restarts the services. **It does not install missing packages.**

Successful output:

```text
Enabling and restarting the Warewulf server
Writing PXE files to: /var/lib/tftpboot/warewulf
Building overlays for controller01: tftproot
Enabling and restarting the TFTP services
Building overlays for controller01: dhcpd
Enabling and restarting the DHCP services
Building overlays for controller01: nfsd
Enabling and restarting the NFS services
Updating system keys
...
Building overlays for controller01: hosts
```

To redo a single part, use for example `wwctl configure tftp` or `wwctl configure dhcp`.

## 7. Verify

```bash
systemctl status warewulfd tftp.socket dhcpd nfs-server --no-pager
systemctl --failed
ls -lah /var/lib/tftpboot/warewulf/
ss -lntup                                             # UDP 67, UDP 69, TCP 9873
```

`tftp.service` may show as inactive. That is normal, because `tftp.socket` starts it when a request arrives.

**Done when:** there are no `WARN` or `ERROR` lines and the iPXE files are in `/var/lib/tftpboot/warewulf/`.
