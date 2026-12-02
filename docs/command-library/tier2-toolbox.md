# Tier 2 Toolbox

Commands and tools that go beyond basic checks. Only use what your role and policy allow.

## Remote work

```powershell
Enter-PSSession -ComputerName PC-NAME          # Interactive remote session
Invoke-Command -ComputerName PC-NAME -ScriptBlock { Get-Service Spooler }
Get-Service -ComputerName PC-NAME -Name Spooler
Restart-Computer -ComputerName PC-NAME -Force
Test-WSMan PC-NAME                              # Is PowerShell remoting reachable?
```

Other options: Remote Desktop (`mstsc`), Quick Assist, and your company's remote tool.

## Group Policy and Intune

```
gpupdate /force
gpresult /r
gpresult /h C:\Temp\gp.html
dsregcmd /status
```

- `dsregcmd /status` shows whether the device is Azure AD (Entra) joined, hybrid joined, and its MDM enrollment and PRT status. Look at `AzureAdJoined`, `DomainJoined`, and `AzureAdPrt`.
- Intune sync: Settings > Accounts > Access work or school > the account > Info > Sync.

## Domain trust and secure channel

```
nltest /dsgetdc:yourdomain
nltest /sc_verify:yourdomain
```
```powershell
Test-ComputerSecureChannel -Verbose
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)   # Repairs the machine trust
```

Use when "The trust relationship between this workstation and the primary domain failed."

## BitLocker

```
manage-bde -status
manage-bde -protectors -get C:
```
```powershell
Get-BitLockerVolume
Suspend-BitLocker -MountPoint "C:" -RebootCount 1     # Before BIOS or firmware updates
```

!!! warning "Recovery keys"
    Retrieve recovery keys from Entra ID, Active Directory, or your key store. Verify the user first. Never read keys out where others can hear.

## Disk, partitions, and drivers

```
diskpart
  list disk
  list volume
  select disk 0
  list partition
  exit
```
```powershell
Get-Disk
Get-Partition
Get-Volume
Get-PhysicalDisk
pnputil /enum-devices /problem          # Devices with problems
driverquery /v
```

!!! danger "diskpart"
    `clean`, `format`, and `delete` inside diskpart destroy data. Triple-check the selected disk number.

## Windows recovery and repair

```
reagentc /info                                       # Is WinRE enabled?
DISM /Online /Cleanup-Image /CheckHealth
DISM /Online /Cleanup-Image /ScanHealth
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
sfc /verifyonly
bcdboot C:\Windows                                   # Rebuild boot files (from WinRE)
```

## Services and tasks

```powershell
Get-Service | Where-Object {$_.StartType -eq 'Automatic' -and $_.Status -ne 'Running'}
Set-Service -Name Spooler -StartupType Automatic
Get-ScheduledTask | Where-Object State -ne Disabled
Get-ScheduledTaskInfo -TaskName "TaskName"
```

## Registry (read first, change carefully)

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion"
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall"
```

```
reg export "HKLM\SOFTWARE\Vendor\App" C:\Temp\app-backup.reg
```

Always export a key before editing it.

## Networking depth

```
netsh advfirewall show allprofiles
netsh interface ip show config
netsh interface show interface
netsh trace start capture=yes tracefile=C:\Temp\trace.etl
netsh trace stop
pktmon list
```

For packet captures, use Wireshark where allowed. Filter by host (`ip.addr == 10.0.0.5`) and by protocol (`dns`, `dhcp`, `tcp.port == 443`).

## Log collection for escalation

```
msinfo32 /report C:\Temp\sysinfo.txt
systeminfo > C:\Temp\systeminfo.txt
ipconfig /all > C:\Temp\ipconfig.txt
gpresult /h C:\Temp\gp.html
```
```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2; StartTime=(Get-Date).AddDays(-2)} | Export-Csv C:\Temp\system-errors.csv -NoTypeInformation
```

Attach these to the ticket. Remove them from the machine when you are done.

## Tiny scripts worth knowing

Uptime:
```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

Free space report:
```powershell
Get-Volume | Where-Object DriveLetter | Select DriveLetter, @{n='FreeGB';e={[math]::Round($_.SizeRemaining/1GB,1)}}, @{n='SizeGB';e={[math]::Round($_.Size/1GB,1)}}
```

Clear temp files for the current user:
```powershell
Remove-Item "$env:TEMP\*" -Recurse -Force -ErrorAction SilentlyContinue
```

Last logged-on users (needs rights):
```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 20 | Select TimeCreated, Message
```
