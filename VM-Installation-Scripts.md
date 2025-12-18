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

## 3CX SBC VM Provisioner

Creates a complete VM for 3CX Session Border Controller on Proxmox.

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx_sbc_vm.sh)
```

**Installation Methods:**

| Method | Description |
|--------|-------------|
| **Official ISO** | Downloads 3CX Debian 12 ISO, creates VM with ISO attached. Manual setup but guaranteed compatibility. |
| **Automated** | Debian 12 cloud image with cloud-init. 3CX SBC auto-installs on first boot. |
| **DietPi** | Launches DietPi installer, provides commands to install 3CX manually. |

**Features:**
- Three installation methods to choose from
- Automatic VMID assignment
- Configurable RAM, CPU, storage, network
- Cloud-init auto-configuration (automated method)
- VM description with documentation links

**Requirements:**
- Run on Proxmox host
- Storage available for VM disk
- Network connectivity

**After Installation:**
1. Get your Provisioning URL and Auth Key from 3CX Management Console
2. Configure with `3cxsbc --config` or edit `/etc/3cxsbc.conf`

---

## 3CX SBC Manager (In-VM)

Install or upgrade 3CX SBC on an existing Debian 12 system.

> **Warning:** Run this INSIDE your VM, not on the Proxmox host!

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx_sbc_manager.sh)
```

**Features:**
- Detects if 3CX SBC is already installed
- Install fresh or upgrade existing installation
- Automatic backup of configuration before upgrade
- Migrates from legacy apt-key to modern GPG keyring
- Updates repository URL if using deprecated endpoints

**Usage:**

```sh
# Interactive mode
sudo bash 3cx_sbc_manager.sh

# Direct install/upgrade
sudo bash 3cx_sbc_manager.sh install
sudo bash 3cx_sbc_manager.sh upgrade
```

---

## Proxmox Updater

Automates Proxmox VE updates with safe VM shutdown and optional reboot.

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/proxmox_updater.sh)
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
