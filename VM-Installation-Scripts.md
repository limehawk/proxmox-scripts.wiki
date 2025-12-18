### DietPi VM Installer for Proxmox
This script automates the process of setting up a DietPi virtual machine in a Proxmox environment. It handles the download, decompression, and configuration of the DietPi image for Proxmox.

**Features:**
- Interactive menu to select Debian version (13 Trixie, 12 Bookworm, 14 Forky)
- Standard and UEFI boot options
- Custom URL option for advanced users
- CTRL+C trap with cleanup
- Error handling throughout

```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/dietpi-install.sh)
```

**Available Images:**
| Version | Type | Status |
|---------|------|--------|
| Debian 13 Trixie | Standard / UEFI | Recommended |
| Debian 12 Bookworm | Standard / UEFI | Stable |
| Debian 14 Forky | Standard / UEFI | Testing |
---
### 3CX SBC Installer
```sh
bash <(curl -sSfL https://raw.githubusercontent.com/limehawk/proxmox-scripts/main/scripts/3cx-sbc-install.sh)
```
---