# Proxmox Scripts

A collection of scripts for Proxmox Virtual Environment (PVE).

## Available Scripts

### [VM Installation Scripts](VM-Installation-Scripts)
- **DietPi VM Installer** - Interactive installer with OS version selector
- **3CX SBC Installer** - Session Border Controller VM setup

## Quick Start

Run scripts directly from your Proxmox shell:

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/SCRIPT_NAME.sh)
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
