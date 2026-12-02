# PowerShell Commands

PowerShell outputs **objects**, not just text, so you can filter, sort, and export. Commands follow `Verb-Noun`.

## Getting help

```powershell
Get-Help Get-Service -Examples    # Examples for a command
Get-Command *network*             # Find commands
Get-Service | Get-Member          # See properties of what a command returns
Update-Help                       # Update local help (admin)
```

## System information

| Command | Use it when |
|---------|-------------|
| `Get-ComputerInfo` | Full system details |
| `Get-CimInstance Win32_OperatingSystem` | OS version, last boot time |
| `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime` | Real uptime |
| `Get-CimInstance Win32_BIOS` | Serial number and BIOS version |
| `Get-CimInstance Win32_ComputerSystem` | Model, manufacturer, RAM |
| `Get-Volume` | Disk space per drive |
| `Get-PhysicalDisk` | Disk health status |
| `Get-HotFix` | Installed updates |
| `Get-Process \| Sort CPU -Desc \| Select -First 10` | Top CPU users |
| `Get-Process \| Sort WS -Desc \| Select -First 10` | Top memory users |
| `Stop-Process -Name notepad -Force` | Kill a frozen app |
| `Get-Service` | Services and status |
| `Restart-Service -Name Spooler` | Restart a service |
| `Get-StartApps` | List start menu apps |
| `Get-AppxPackage` | Store apps for the user |

## Event logs

```powershell
Get-WinEvent -LogName System -MaxEvents 50
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddDays(-1)}
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740}
```

Levels: 1 Critical, 2 Error, 3 Warning, 4 Information.

## Network

| Command | Use it when |
|---------|-------------|
| `Get-NetIPConfiguration` | Quick IP, gateway, DNS |
| `Get-NetIPAddress` | All IP addresses |
| `Get-NetAdapter` | Adapter status and speed |
| `Restart-NetAdapter -Name "Wi-Fi"` | Bounce an adapter |
| `Test-NetConnection google.com` | Ping and connection details |
| `Test-NetConnection server -Port 443` | Is a port open? `TcpTestSucceeded : True` means yes |
| `Test-NetConnection google.com -TraceRoute` | Traceroute |
| `Resolve-DnsName example.com` | DNS lookup |
| `Resolve-DnsName example.com -Type MX -Server 8.8.8.8` | Lookup at a chosen server |
| `Clear-DnsClientCache` | Flush DNS |
| `Get-DnsClientServerAddress` | See DNS servers |
| `Get-NetTCPConnection -State Established` | Active connections |
| `Get-NetRoute` | Routes |
| `Get-NetFirewallProfile` | Firewall state |

## Printers

```powershell
Get-Printer
Get-PrinterPort
Get-PrintJob -PrinterName "Name"
Remove-PrintJob -PrinterName "Name" -ID 3
Restart-Service Spooler
Add-Printer -ConnectionName "\\printserver\printername"
```

## Local accounts and files

```powershell
Get-LocalUser
Get-LocalGroupMember -Group "Administrators"
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "DOMAIN\jsmith"
Get-Acl C:\Folder
Get-ChildItem C:\Users -Directory
Get-ChildItem C:\ -Recurse -File -ErrorAction SilentlyContinue | Sort Length -Desc | Select -First 20 FullName, Length
```

The last line finds the biggest files. It can take a while.

## Active Directory (needs RSAT or a domain controller)

```powershell
Get-ADUser jsmith -Properties *
Get-ADUser jsmith -Properties LockedOut, PasswordExpired, PasswordLastSet, LastLogonDate, BadLogonCount
Unlock-ADAccount -Identity jsmith
Set-ADAccountPassword -Identity jsmith -Reset
Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true
Enable-ADAccount -Identity jsmith
Disable-ADAccount -Identity jsmith
Search-ADAccount -LockedOut
Search-ADAccount -PasswordExpired
Search-ADAccount -AccountDisabled
Get-ADGroupMember "Group Name"
Add-ADGroupMember -Identity "Group Name" -Members jsmith
Remove-ADGroupMember -Identity "Group Name" -Members jsmith
Get-ADPrincipalGroupMembership jsmith | Select Name
Get-ADComputer PC-NAME -Properties *
```

## Filtering, sorting, exporting

```powershell
Get-Service | Where-Object Status -eq "Running"
Get-Process | Select-Object Name, Id, CPU
Get-Service | Sort-Object Status | Format-Table -AutoSize
Get-Service | Export-Csv services.csv -NoTypeInformation
Get-Process | Out-File processes.txt
```

## Safety habits

```powershell
Remove-Item C:\Temp\* -WhatIf       # Preview only, nothing is deleted
Get-ExecutionPolicy                 # If scripts will not run
Set-ExecutionPolicy RemoteSigned -Scope Process   # Temporary, this window only
```

!!! note "Execution policy"
    Do not loosen the execution policy system-wide without approval.

## Reading results quickly

- **Status** and **StartType** matter for services. A service set to Manual or Disabled that should be Automatic is a common cause.
- **TcpTestSucceeded : False** means the port is blocked or the service is not listening.
- **LockedOut : True** means unlock, then find the source.
