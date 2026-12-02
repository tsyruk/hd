# CMD Commands

## Network

| Command | Use it when | How to read the result |
|---------|-------------|------------------------|
| `ipconfig` | Quick IP check | Note IPv4 Address and Default Gateway |
| `ipconfig /all` | Need DNS, DHCP, MAC | `169.254.x.x` = no DHCP. Check DNS Servers, DHCP Enabled, lease times |
| `ipconfig /release` then `ipconfig /renew` | Bad or stale IP lease | A fresh valid IP should appear |
| `ipconfig /flushdns` | Wrong site or stale name resolution | "Successfully flushed the DNS Resolver Cache" |
| `ipconfig /displaydns` | See what is cached | Lists cached names and records |
| `ipconfig /registerdns` | Computer not in DNS | Re-registers the name and IP |
| `ping host` | Test reachability | Replies = reachable. Timeouts can also mean ICMP is blocked. Time is in ms |
| `ping -t host` | Watch for dropouts | Stop with `Ctrl + C`. Check loss percentage |
| `ping -n 20 host` | Fixed number of pings | Summary shows packet loss and average time |
| `tracert host` | Find where traffic stops | Last good hop shows the break. `* * *` can be a firewall, not always a failure |
| `pathping host` | Loss per hop | Slow (a few minutes). Shows which hop loses packets |
| `nslookup name` | Test DNS | Returns the IP. "Non-existent domain" = no record |
| `nslookup name 8.8.8.8` | Compare your DNS to a public one | Different answers mean an internal DNS problem |
| `nslookup -type=mx domain` | Mail records | Shows the mail servers |
| `netstat -ano` | See connections and listening ports | Match the PID in Task Manager |
| `netstat -ano \| findstr :443` | Who is using a port | Last column is the PID |
| `arp -a` | IP to MAC table | Spot duplicates or odd entries |
| `route print` | See routing | Check for the `0.0.0.0` default route |
| `getmac /v` | Get MAC address | For DHCP reservations or NAC |
| `nbtstat -n` | NetBIOS names | Legacy name troubleshooting |
| `netsh winsock reset` | Network stack is broken | Restart afterwards |
| `netsh int ip reset` | Reset TCP/IP | Restart afterwards |
| `netsh wlan show profiles` | Saved Wi-Fi networks | Names of remembered networks |
| `netsh wlan show interfaces` | Wi-Fi signal and channel | Check SSID, signal percent, radio type, channel |
| `netsh wlan show wlanreport` | Wi-Fi history report | Builds an HTML report |
| `netsh winhttp show proxy` | Proxy check | "Direct access" means none |

## System

| Command | Use it when | How to read the result |
|---------|-------------|------------------------|
| `systeminfo` | OS version, boot time, hotfixes, RAM | Check OS build, System Boot Time, domain |
| `hostname` | Computer name | Prints the name |
| `whoami` | Who am I signed in as | `domain\user` |
| `whoami /groups` | Check group memberships | Useful for access problems |
| `ver` | Windows version | Build number |
| `sfc /scannow` | Suspect corrupt system files | "Found and repaired" or "did not find any integrity violations" |
| `DISM /Online /Cleanup-Image /RestoreHealth` | SFC cannot fix it | Run DISM first, then SFC again |
| `chkdsk C: /scan` | Disk errors suspected | Reports file system errors without locking the drive |
| `chkdsk C: /f` | Repair on next boot | Locks the drive, needs a restart |
| `tasklist` | Running processes | Pair with `taskkill` |
| `taskkill /IM app.exe /F` | Frozen app | Force closes the process |
| `taskkill /PID 1234 /F` | Kill by process ID | Use after `netstat` or `tasklist` |
| `gpupdate /force` | Group Policy not applied | Refreshes policies |
| `gpresult /r` | See applied policies | Look at "Applied Group Policy Objects" |
| `gpresult /h report.html` | Detailed policy report | Open the HTML file |
| `shutdown /r /t 0` | Restart now | `/t 60` for a delay, `/s` to shut down |
| `shutdown /r /m \\PC-NAME` | Restart a remote PC | Needs rights |
| `wmic` | Legacy | Deprecated, use PowerShell `Get-CimInstance` |
| `driverquery` | List installed drivers | Check version and date |
| `powercfg /batteryreport` | Laptop battery health | Builds an HTML report |
| `powercfg /energy` | Power problems | Builds a report |
| `msinfo32` | Full system summary | GUI |
| `bcdedit` | Boot config | Advanced, only if needed |

## Accounts and sharing

| Command | Use it when | How to read the result |
|---------|-------------|------------------------|
| `net user` | List local users | Local accounts |
| `net user name /domain` | Check a domain account | Shows lockout, password expiry, groups |
| `net localgroup administrators` | Who is local admin | Review unexpected accounts |
| `net use` | See mapped drives | Status OK or Unavailable |
| `net use Z: \\server\share` | Map a drive | Add `/persistent:yes` to keep it |
| `net use * /delete` | Remove all mappings | Fixes stale connections |
| `net view \\server` | List shares | Needs access |
| `net stop servicename` and `net start servicename` | Restart a service | Use the service short name |
| `klist purge` | Kerberos ticket problems | Clears cached tickets, then sign out and in |
| `nltest /dsgetdc:domain` | Find a domain controller | Confirms the PC can reach AD |
| `w32tm /query /status` | Time sync | Large offset breaks Kerberos |
| `w32tm /resync` | Force time sync | Needs the service running |

## Files

| Command | What it does |
|---------|--------------|
| `dir` | List files |
| `cd path` | Change folder |
| `copy` | Copy one file |
| `xcopy`, `robocopy` | Copy folders. `robocopy` is the reliable one |
| `del` | Delete files (careful) |
| `rd /s /q folder` | Delete a folder and its contents (careful) |
| `type file.txt` | Show a text file |
| `attrib` | Show or change file attributes |
| `icacls path` | Show or change permissions |
| `takeown /f path` | Take ownership |
| `cls` | Clear the screen |

## Reading ping results

```
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
```

- **time** under about 10 ms on a LAN is healthy. Consistent high values suggest congestion.
- **TTL** hints at the operating system and hops.
- **Request timed out**: no reply. The target may be down, blocked, or the path may be broken.
- **Destination host unreachable**: your computer or a router says it has no route.
- **General failure**: usually the adapter or stack is broken.
