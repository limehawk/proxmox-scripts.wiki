# Proxmox Scripts

A collection of scripts for Proxmox Virtual Environment (PVE).

## Available Scripts

### [VM Installation Scripts](VM-Installation-Scripts)

| Script | Description |
|--------|-------------|
| **dietpi-install.sh** | Interactive DietPi VM installer with OS selector |
| **3cx-sbc-install.sh** | 3CX Session Border Controller installer |
| **proxmox-updater.sh** | Automated Proxmox updates with safe VM shutdown |

## Quick Start

Run scripts directly from your Proxmox shell:

```sh
# DietPi VM Installer
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/dietpi-install.sh)

# 3CX SBC Installer (run inside VM, not on host!)
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx-sbc-install.sh)

# Proxmox Updater
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/proxmox-updater.sh)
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
