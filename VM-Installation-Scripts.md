# VM Installation Scripts

## DietPi VM Installer

Automates the setup of a DietPi virtual machine in Proxmox. Downloads, decompresses, and configures the DietPi image.

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/dietpi-install.sh)
```

**Features:**
- Interactive menu to select Debian version
- Standard and UEFI boot options
- Custom URL option for advanced users
- CTRL+C trap with cleanup
- Error handling throughout

**Available Images:**

| Version | Type | Status |
|---------|------|--------|
| Debian 13 Trixie | Standard / UEFI | Recommended |
| Debian 12 Bookworm | Standard / UEFI | Stable |
| Debian 14 Forky | Standard / UEFI | Testing |

---

## 3CX SBC Installer

Installs the 3CX Session Border Controller on a Debian 12 VM.

> **Warning:** Run this INSIDE your VM, not on the Proxmox host!

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx-sbc-install.sh)
```

**Features:**
- Checks for Debian 12+ (required by 3CX)
- Modern GPG key handling (no deprecated apt-key)
- Automatic repository setup
- Service verification

**Requirements:**
- Debian 12 Bookworm or later
- Root access
- Network connectivity

**After installation:**
1. Get your Provisioning URL and Auth Key from 3CX Management Console
2. Configure at `/etc/3cxsbc.conf` or use `3cxsbc --config`

---

## Proxmox Updater

Automates Proxmox VE updates with safe VM shutdown and optional reboot.

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/proxmox-updater.sh)
```

**Features:**
- Runs `pveupdate` and `pveupgrade`
- Checks if reboot is required
- Gracefully shuts down all running VMs before reboot
- Waits for VMs to fully power off

**What it does:**
1. Updates package lists
2. Performs full Proxmox upgrade
3. If reboot needed:
   - Shuts down all running VMs
   - Waits for VMs to stop (up to 3 minutes)
   - Reboots the host

> **Note:** VMs will need to be manually started after reboot, or configure them for auto-start in Proxmox.
