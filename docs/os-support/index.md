# Windows and Apple Support

Operating system, hardware, and software issues for both platforms.

## Windows

| Page | Covers |
|------|--------|
| [Windows OS](windows-system.md) | Profiles, recovery, reset, drivers, domain join, BitLocker, safe mode |
| [Windows Software](windows-software.md) | Office, browsers, apps, licensing, Store, winget |
| [Windows Hardware](windows-hardware.md) | Laptops, batteries, docks, monitors, USB, peripherals |

## Apple

| Page | Covers |
|------|--------|
| [macOS](apple-macos.md) | Troubleshooting, Terminal commands, recovery, accounts, MDM |
| [Apple Hardware and iOS](apple-hardware-ios.md) | Mac hardware checks, iPhone and iPad support, email and Wi-Fi setup |

## Collect this first, on any device

| Item | Windows | Mac |
|------|---------|-----|
| OS version | `winver` | Apple menu > About This Mac |
| Model and serial | `Get-CimInstance Win32_BIOS` or `msinfo32` | About This Mac, or `system_profiler SPHardwareDataType` |
| Free disk space | `Get-Volume` | About This Mac > Storage |
| Uptime | Task Manager > Performance | `uptime` |
| Logged-in user | `whoami` | `whoami` |
| Managed by | `dsregcmd /status` | System Settings > Privacy and Security > Profiles |
