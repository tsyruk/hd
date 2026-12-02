# Administrative Tools

## Built-in Windows tools

| Tool | Open with | What it is for |
|------|-----------|----------------|
| **Task Manager** | `Ctrl + Shift + Esc` | Processes, performance, startup apps, users |
| **Device Manager** | `devmgmt.msc` | Drivers and hardware status |
| **Event Viewer** | `eventvwr` | Errors, warnings, crashes, logons |
| **Services** | `services.msc` | Start, stop, and configure services |
| **Disk Management** | `diskmgmt.msc` | Drives, partitions, drive letters |
| **Computer Management** | `compmgmt.msc` | Many tools in one place |
| **Resource Monitor** | `resmon` | Live disk, network, memory, and CPU by process |
| **Performance Monitor** | `perfmon` | Long-term performance counters |
| **Task Scheduler** | `taskschd.msc` | Scheduled tasks |
| **Local Users and Groups** | `lusrmgr.msc` | Local accounts and groups |
| **Local Group Policy** | `gpedit.msc` | Local policy (Pro and above) |
| **Registry Editor** | `regedit` | The registry (careful) |
| **System Configuration** | `msconfig` | Safe boot, clean boot, services at startup |
| **System Information** | `msinfo32` | Hardware and software inventory |
| **Windows Defender Firewall** | `wf.msc` | Advanced firewall rules |
| **Certificates** | `certmgr.msc` and `certlm.msc` | User and machine certificates |
| **Remote Desktop** | `mstsc` | Connect to another computer |
| **Disk Cleanup** | `cleanmgr` | Free space |
| **Memory Diagnostic** | `mdsched` | Test RAM |
| **Reliability Monitor** | search "reliability" | A timeline of crashes and failed installs, great for storytelling |
| **Windows Security** | Settings > Privacy and security | Antivirus, firewall, device security |

## Domain and server tools (RSAT)

| Tool | Open with | Purpose |
|------|-----------|---------|
| **AD Users and Computers** | `dsa.msc` | Users, computers, groups, unlock, reset |
| **Group Policy Management** | `gpmc.msc` | Create, link, and review policies |
| **DNS Manager** | `dnsmgmt.msc` | DNS records and zones |
| **DHCP Manager** | `dhcpmgmt.msc` | Scopes, leases, reservations |
| **Print Management** | `printmanagement.msc` | Print servers and drivers |
| **AD Sites and Services** | `dssite.msc` | Sites and replication |
| **DFS Management** | `dfsmgmt.msc` | Namespaces and replication |
| **Server Manager** | `servermanager` | Server roles |

## Cloud and management portals

| Portal | Use |
|--------|-----|
| **Microsoft 365 admin center** | Users, licenses, mailboxes, service health |
| **Entra admin center** | Identity, MFA, sign-in logs, conditional access |
| **Exchange admin center** | Mailboxes, mail flow, message trace |
| **Intune admin center** | Devices, apps, compliance, remote actions |
| **Teams admin center** | Teams policies and call quality |
| **Defender portal** | Security alerts and investigations |

What you can open depends on your role. Make a note of which of these you have.

## Remote support tools (common types)

| Type | Examples | Notes |
|------|----------|-------|
| Built-in | Quick Assist, Remote Desktop, Remote Assistance | Needs user consent or network access |
| Commercial | Whatever your company uses (RMM and remote control tools) | Follow your company's process |
| Mac | Screen sharing, Apple Remote Desktop, MDM remote tools | |

## Event Viewer navigation

- **Windows Logs:** Application, Security, Setup, System
- **Applications and Services Logs:** per-feature logs (PrintService, WindowsUpdateClient, WLAN-AutoConfig, DHCP-Client)
- Use **Filter Current Log** to filter by Event ID and level.
- **Custom Views** can save a filter.

## Reliability Monitor

Search the Start menu for "View reliability history". It shows a day-by-day stability index and lists application failures, Windows failures, and installs. Useful when the user says "it started crashing last week".

## Safe habits

- Know what a tool changes before using it.
- Read before you write. View first, change second.
- Export or screenshot settings before editing.
- Note the change in the ticket.
