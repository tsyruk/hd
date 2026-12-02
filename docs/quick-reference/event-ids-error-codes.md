# Event IDs and Error Codes

## Event Viewer: Security log

| Event ID | Meaning | Use it for |
|----------|---------|------------|
| 4624 | Successful logon | Who logged on where, and logon type |
| 4625 | Failed logon | Bad passwords, source of failures |
| 4634 | Logoff | Session end |
| 4647 | User-initiated logoff | |
| 4648 | Logon with explicit credentials | Runas, mapped drives |
| 4720 | User account created | Audit |
| 4722 | User account enabled | Audit |
| 4723 | Password change attempt (by user) | Audit |
| 4724 | Password reset attempt (by admin) | Audit |
| 4725 | User account disabled | Audit |
| 4726 | User account deleted | Audit |
| 4732 | Member added to a local security group | Admin changes |
| 4740 | Account locked out | Lockout source (caller computer) |
| 4767 | Account unlocked | Audit |

**Logon types in 4624 and 4625**

| Type | Meaning |
|------|---------|
| 2 | Interactive (at the keyboard) |
| 3 | Network (shares, mapped drives) |
| 4 | Batch (scheduled tasks) |
| 5 | Service |
| 7 | Unlock |
| 10 | Remote interactive (RDP) |
| 11 | Cached credentials |

## Event Viewer: System and Application logs

| Event ID | Log | Meaning |
|----------|-----|---------|
| 41 | System | Kernel-Power: unexpected restart or crash |
| 1001 | System | BugCheck (blue screen) details |
| 6005 / 6006 | System | Event Log started or stopped (about boot and shutdown) |
| 6008 | System | Unexpected shutdown |
| 7000, 7001 | System | Service failed to start or dependency failed |
| 7031, 7034 | System | Service terminated unexpectedly |
| 7036 | System | Service entered running or stopped state |
| 7040 | System | Service start type changed |
| 55, 98 | System | NTFS file system problems |
| 7, 11, 15 | System | Disk errors and bad blocks (hardware warning) |
| 10016 | System | DCOM permission warning (usually harmless noise) |
| 1000 | Application | Application crash (faulting module named) |
| 1002 | Application | Application hang |
| 1026 | Application | .NET runtime error |
| 4101 | Application | Display driver stopped responding and recovered |

Also useful: **Reliability Monitor** for a visual timeline.

## Windows error codes

| Code | Common meaning |
|------|----------------|
| `0x80070002` | File not found |
| `0x80070003` | Path not found |
| `0x80070005` | Access denied |
| `0x80070057` | Invalid parameter |
| `0x8007000E` | Out of memory |
| `0x80070422` | Service disabled or not running |
| `0x80070490` | Element not found, often component store corruption |
| `0x800f0922` | Update failure, space or connection |
| `0x80240034` | Update download failed |
| `0x80072EE7` | Server name not resolved (DNS or proxy) |
| `0x80072EFD` | Cannot connect to the server |
| `0x80004005` | Unspecified error, very generic |
| `0x800706BA` | RPC server unavailable (printers, remote tools, firewall) |
| `0x0000011b` | Printer share connection failure (security hardening) |
| `0xC0000005` | Access violation (application crash) |
| `0xC000021A` | Critical process failed at startup |

When you see a code: search the exact code with the app or Windows version, check Event Viewer for details, and record it in the ticket.

## Stop codes

See the table in [Blue Screen](../troubleshooting/blue-screen.md).

## Common HTTP status codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 301 / 302 | Redirect |
| 400 | Bad request |
| 401 | Not signed in or bad credentials |
| 403 | Forbidden, signed in but not allowed |
| 404 | Not found |
| 408 | Timeout |
| 429 | Too many requests |
| 500 | Server error |
| 502 / 503 / 504 | Bad gateway, unavailable, gateway timeout |

## Common error messages decoded

| Message | Usually means |
|---------|---------------|
| "Limited connectivity" or "No internet" | Link is up but no valid IP, gateway, or internet path |
| "DNS server not responding" | DNS server down or wrong DNS settings |
| "Default gateway is not available" | Router unreachable or wrong gateway |
| "Windows cannot connect to the printer" | Spooler, driver, permission, or RPC issue |
| "The RPC server is unavailable" | Service, firewall, or name resolution problem |
| "Access is denied" | Permissions or elevation |
| "The specified network name is no longer available" | Share or connection dropped |
| "There is a time and date difference between the client and server" | Clock skew breaks Kerberos |
| "Your connection is not private" | Certificate problem, wrong date, or inspection |
| "Operating system not found" | Boot configuration or disk problem |
| "Disk boot failure" | Boot order, drive failure, or missing OS |

## Windows Update and install states

| Message | Notes |
|---------|-------|
| "Pending restart" | Restart before trying again |
| "Something went wrong" | Check the code in Update history |
| "Installation failed" | See [Windows Update](../troubleshooting/windows-update.md) |
