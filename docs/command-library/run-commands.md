# Windows Run Commands

Press `Win + R`, type the command, press Enter.

## Tools and consoles

| Command | Opens | Use it for |
|---------|-------|------------|
| `cmd` | Command Prompt | Quick commands |
| `powershell` | PowerShell | Admin tasks |
| `taskmgr` | Task Manager | Slow PC, frozen apps |
| `devmgmt.msc` | Device Manager | Drivers, missing hardware |
| `diskmgmt.msc` | Disk Management | Drives, partitions |
| `services.msc` | Services | Restart or check services |
| `eventvwr` | Event Viewer | Errors, crashes, logons |
| `compmgmt.msc` | Computer Management | Many tools in one |
| `lusrmgr.msc` | Local Users and Groups | Local accounts (not on Home) |
| `gpedit.msc` | Local Group Policy | Local policy (Pro and above) |
| `secpol.msc` | Local Security Policy | Local security settings |
| `certmgr.msc` | User certificates | VPN, Wi-Fi, and signing certificates |
| `certlm.msc` | Computer certificates | Machine certificates |
| `taskschd.msc` | Task Scheduler | Scheduled jobs |
| `wf.msc` | Firewall with Advanced Security | Firewall rules |
| `perfmon` | Performance Monitor | Long-term performance |
| `resmon` | Resource Monitor | Disk and network by process |
| `regedit` | Registry Editor | Advanced fixes (export first) |
| `mmc` | Blank console | Build your own tool set |
| `printmanagement.msc` | Print Management | Print servers |
| `dsa.msc` | AD Users and Computers | Needs RSAT |
| `gpmc.msc` | Group Policy Management | Needs RSAT |
| `dnsmgmt.msc` | DNS Manager | Needs RSAT |
| `dhcpmgmt.msc` | DHCP Manager | Needs RSAT |

## Settings and control panels

| Command | Opens | Use it for |
|---------|-------|------------|
| `ncpa.cpl` | Network Connections | Adapter settings, disable and enable |
| `appwiz.cpl` | Programs and Features | Uninstall software |
| `sysdm.cpl` | System Properties | Computer name, domain, remote, restore |
| `control` | Control Panel | Legacy settings |
| `control printers` | Devices and Printers | Printers |
| `control userpasswords2` | User Accounts | Local accounts and autologon |
| `inetcpl.cpl` | Internet Options | Proxy, certificates, legacy browser |
| `main.cpl` | Mouse | Mouse settings |
| `mmsys.cpl` | Sound | Audio devices |
| `timedate.cpl` | Date and Time | Clock problems |
| `intl.cpl` | Region | Formats and keyboard |
| `powercfg.cpl` | Power Options | Power plans |
| `firewall.cpl` | Windows Firewall | Basic firewall settings |
| `ms-settings:` | Settings | Windows Settings app |
| `ms-settings:windowsupdate` | Windows Update | Update page |
| `ms-settings:network` | Network settings | Network page |
| `ms-settings:printers` | Printers and scanners | Printer page |

## Tools for support work

| Command | Opens | Use it for |
|---------|-------|------------|
| `msinfo32` | System Information | Hardware and software summary |
| `msconfig` | System Configuration | Safe boot, clean boot, startup |
| `cleanmgr` | Disk Cleanup | Free space |
| `mdsched` | Memory Diagnostic | RAM tests on restart |
| `dxdiag` | DirectX Diagnostics | Graphics and sound information |
| `mstsc` | Remote Desktop | Connect to another PC |
| `msra` | Remote Assistance | Screen help sessions |
| `snippingtool` | Snipping Tool | Screenshots for tickets |
| `charmap` | Character Map | Special characters |
| `winver` | About Windows | Exact version and build |
| `verifier` | Driver Verifier | Advanced driver testing (can cause crashes) |
| `sigverif` | File Signature Verification | Check driver signing |
| `wuapp` | Windows Update | Older shortcut |

## Locations and folders

| Command | Opens |
|---------|-------|
| `\\server\share` | A network share |
| `%temp%` | Temp folder (safe to clear most files) |
| `%appdata%` | AppData Roaming |
| `%localappdata%` | AppData Local |
| `%programdata%` | Shared app data |
| `%userprofile%` | User profile folder |
| `shell:startup` | Per-user startup folder |
| `shell:common startup` | All-users startup folder |
| `shell:sendto` | Send To menu |
| `C:\Windows\System32\drivers\etc` | hosts file location |

!!! warning "Registry"
    `regedit` changes can break Windows. Export the key before editing, and note it in the ticket.
