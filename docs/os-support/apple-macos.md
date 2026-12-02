# macOS

## Information to collect

- macOS version (Apple menu > About This Mac) and model, chip (Apple silicon or Intel), serial number
- Managed by MDM? (System Settings > Privacy and Security > Profiles)
- Exact error and when it started
- FileVault status and who the admin users are

## Tier 1 steps for common problems

### Mac is slow or frozen

1. Restart it. Check uptime with `uptime` in Terminal.
2. Open **Activity Monitor** (Spotlight search) and sort by CPU and Memory.
3. **Force Quit** a stuck app: `Cmd + Option + Esc`.
4. Check storage: About This Mac > Storage. Keep at least 10 percent free.
5. Remove unnecessary login items: System Settings > General > Login Items.
6. Install pending macOS updates.

### App will not open

1. Force quit and reopen.
2. Check for updates.
3. If "cannot be opened because the developer cannot be verified", do not bypass without approval. Check that the app is approved.
4. Reinstall the app from the official source or company portal.

### Wi-Fi or network

1. Toggle Wi-Fi, check the correct network.
2. Forget and rejoin: System Settings > Wi-Fi > Details > Forget this network.
3. Check the IP: System Settings > Network > Wi-Fi > Details > TCP/IP.
4. Restart.

### Printer

1. System Settings > Printers & Scanners. Remove and add the printer (IP or the Bonjour name).
2. Use the correct driver, or AirPrint when supported.
3. Cancel stuck jobs in the print queue.

### Password and login

1. Check caps lock and keyboard layout.
2. If the user forgot the password, see [Mac accounts](#accounts-and-passwords).

## Tier 2 steps

### Boot and recovery

| Action | Apple silicon | Intel |
|--------|--------------|-------|
| Recovery mode | Hold power button until startup options appear, then Options | Hold `Cmd + R` at startup |
| Safe mode | Select the disk in startup options, hold `Shift`, click Continue in Safe Mode | Hold `Shift` at startup |
| Startup options | Hold power button | Hold `Option` at startup |
| Apple Diagnostics | Hold power until options, then `Cmd + D` | Hold `D` at startup |
| Reset NVRAM | Not needed, handled automatically | Hold `Option + Cmd + P + R` at startup |

**Recovery tools:** Disk Utility (First Aid), Reinstall macOS, Terminal, Time Machine restore.

### Disk checks

1. Open Disk Utility > select the volume > **First Aid**.
2. In Terminal:
    ```
    diskutil list
    diskutil verifyVolume /
    ```
3. Back up before any repair if the disk looks unhealthy.

### Useful Terminal commands

| Command | Use |
|---------|-----|
| `sw_vers` | macOS version and build |
| `uptime` | Time since boot |
| `system_profiler SPHardwareDataType` | Model, chip, serial, memory |
| `df -h` | Disk space |
| `top -o cpu` | Live CPU users (press `q` to quit) |
| `ps aux` | Running processes |
| `kill PID` or `killall AppName` | Stop a process |
| `ifconfig` | Network interfaces and IPs |
| `ipconfig getifaddr en0` | Wi-Fi IP address (interface may differ) |
| `networksetup -listallhardwareports` | Network interface names |
| `scutil --dns` | Current DNS configuration |
| `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` | Flush DNS |
| `ping -c 4 host` | Ping 4 times |
| `traceroute host` | Trace the path |
| `nslookup host` | DNS lookup |
| `softwareupdate -l` | List available updates |
| `sudo softwareupdate -i -a` | Install all updates |
| `pmset -g` | Power settings |
| `pmset -g batt` | Battery state |
| `log show --last 1h` | Recent system logs (can be long) |
| `profiles list` | Show installed profiles (MDM and config) |
| `profiles status -type enrollment` | MDM enrollment status |
| `fdesetup status` | FileVault status |
| `caffeinate` | Keep the Mac awake while running |

`sudo` runs a command as an administrator and will ask for the password. Be careful.

### Accounts and passwords

- **Forgot the password:**
  1. Try the Apple Account reset option on the login screen if enabled.
  2. Sign in as another admin and reset it: System Settings > Users & Groups.
  3. Recovery mode > Terminal > `resetpassword` for the reset assistant.
  4. On managed Macs, reset through your MDM or identity provider, then sync the local password.
- **FileVault:** the recovery key or an authorized account is needed. Verify the user and use your key store. Without it, data on an encrypted disk may be unrecoverable.
- **Keychain prompts after a password change:** Keychain Access > the login keychain > change the password to match, or create a new login keychain (the old items are lost).
- **Local admin:** give it only with approval.

### MDM and management

- Check profiles: System Settings > Privacy and Security > Profiles, or `profiles list`.
- Force a check-in from the MDM console, or re-enroll if the device is not communicating.
- Some settings are locked by policy. Check with the MDM admin before trying to override.
- Apple Business Manager and the device's enrollment status (DEP, ADE) affect the setup experience.

### Software and permissions

- **Privacy permissions:** System Settings > Privacy and Security. Screen recording, accessibility, full disk access, camera, and microphone must be allowed per app.
- **Gatekeeper and "damaged" apps:** do not strip security flags unless approved.
- **Rosetta:** some Intel apps on Apple silicon need Rosetta (`softwareupdate --install-rosetta`).
- **Safari or Chrome profile problems:** test in a private window, clear site data, and disable extensions.
- **Microsoft 365 on Mac:** sign in, update with Microsoft AutoUpdate, and check Keychain for stale credentials.
- **Kernel panics (restart with a message):** note the report from the restart dialog and `/Library/Logs/DiagnosticReports`, disconnect peripherals, update macOS, and run Apple Diagnostics.

### Time Machine and backups

- Confirm the backup disk is connected and has space.
- Check the last backup date in System Settings > General > Time Machine.
- Restore from Recovery or Migration Assistant when migrating to a new Mac.

## Verify

The issue is gone after a restart, updates are current, and the user can work normally. For managed Macs, confirm the device still checks in with MDM.

## Escalate if

- A hardware fault is suspected
- FileVault or MDM enrollment problems block access
- The Mac needs an erase and reinstall
- The same problem affects many Macs
