# Proxmox Scripts

A collection of scripts for Proxmox Virtual Environment (PVE).

## Available Scripts

### [VM Installation Scripts](VM-Installation-Scripts)

| Script | Description |
|--------|-------------|
| **dietpi-install.sh** | Interactive DietPi VM installer with OS selector |
| **3cx_sbc_vm.sh** | 3CX SBC VM provisioner (ISO, automated, or DietPi base) |
| **3cx_sbc_manager.sh** | 3CX SBC installer/upgrader (run inside VM) |
| **proxmox_updater.sh** | Automated Proxmox updates with safe VM shutdown |

## Quick Start

Run scripts directly from your Proxmox shell:

```sh
# DietPi VM Installer
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/dietpi-install.sh)

# 3CX SBC VM Provisioner (creates VM on Proxmox host)
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx_sbc_vm.sh)

# 3CX SBC Manager (run inside existing VM)
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx_sbc_manager.sh)

# Proxmox Updater
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/proxmox_updater.sh)
```

## Script Sources

Some scripts are synced from external repositories:

| Script | Source | Auto-Sync |
|--------|--------|-----------|
| dietpi-install.sh | [limehawk/proxmox-dietpi-installer](https://github.com/limehawk/proxmox-dietpi-installer) | Daily |

## Contributions

Contributions welcome. Open an issue or submit a PR.

## Disclaimer

Scripts provided 'as is', without warranty. Test in a controlled environment before production use.
