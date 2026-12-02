# Active Directory

## Concepts

| Term | Meaning |
|------|---------|
| **Domain** | The managed security boundary, such as `corp.local` |
| **Domain controller (DC)** | Server that holds AD and handles sign-ins |
| **OU (Organizational Unit)** | Folder in AD for organizing users, computers, and policy |
| **User account** | A person's identity |
| **Computer account** | A domain-joined computer's identity |
| **Security group** | Collection used to grant permissions |
| **Distribution group** | Mailing list only, not for permissions |
| **GPO** | Group Policy Object, settings pushed to users and computers |
| **SID** | Unique ID for each object |
| **Kerberos** | Main authentication protocol (needs correct time and DNS) |
| **Hybrid** | On-premises AD synced to Entra ID (Azure AD) |

Tools: **Active Directory Users and Computers** (`dsa.msc`), **Group Policy Management** (`gpmc.msc`), PowerShell with the AD module (RSAT).

## Daily tasks

### Find a user

```powershell
Get-ADUser -Filter "Name -like '*smith*'" | Select Name, SamAccountName, Enabled
Get-ADUser jsmith -Properties *
```

### Reset password and unlock

See [Passwords and Lockouts](passwords-lockouts.md).

### Enable or disable an account

```powershell
Disable-ADAccount -Identity jsmith
Enable-ADAccount -Identity jsmith
```

### Group membership

```powershell
Get-ADPrincipalGroupMembership jsmith | Select Name
Get-ADGroupMember "Finance-Share-RW" | Select Name
Add-ADGroupMember -Identity "Finance-Share-RW" -Members jsmith
Remove-ADGroupMember -Identity "Finance-Share-RW" -Members jsmith
```

After a group change the user must **sign out and back in** (or restart) to get the new permissions. Hybrid environments also need sync time for cloud access.

### Find locked, expired, or disabled accounts

```powershell
Search-ADAccount -LockedOut | Select Name, SamAccountName
Search-ADAccount -PasswordExpired | Select Name, SamAccountName
Search-ADAccount -AccountDisabled | Select Name, SamAccountName
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly
```

### Computers

```powershell
Get-ADComputer PC-NAME -Properties *
Get-ADComputer -Filter "Name -like 'PC-*'" -Properties LastLogonDate | Select Name, LastLogonDate
```

### Create a user (use your company's naming standard and template)

```powershell
New-ADUser -Name "Jane Smith" -GivenName Jane -Surname Smith -SamAccountName jsmith -UserPrincipalName jsmith@corp.local -Path "OU=Users,DC=corp,DC=local" -AccountPassword (Read-Host -AsSecureString "Temp password") -ChangePasswordAtLogon $true -Enabled $true
```

Copy group membership from a similar user only if approved:

```powershell
Get-ADUser template -Properties MemberOf | Select -ExpandProperty MemberOf | Add-ADGroupMember -Members jsmith
```

## Group Policy basics

- GPOs apply to OUs. Where the user and computer sit decides what they get.
- Order: Local, Site, Domain, OU. Later ones win unless enforced.
- Force and check:
  ```
  gpupdate /force
  gpresult /r
  gpresult /h report.html
  ```
- A setting that should apply but does not: check the OU, security filtering, WMI filter, and whether the computer can reach a DC.

## Troubleshooting AD problems

| Problem | Checks |
|---------|--------|
| Cannot sign in with domain account | DC reachable, DNS correct, time in sync, account active |
| "Trust relationship failed" | See [Windows OS](../os-support/windows-system.md) |
| GPO not applying | `gpresult`, OU placement, link and filtering, DC connectivity |
| User cannot find a share | Group membership, sign out and in, DFS and DNS |
| Slow sign-in | DC reachability, large profiles, many GPOs, logon scripts |
| Replication problems | Tier 3 (`repadmin /replsummary`, `dcdiag`) |
| Account missing in the cloud | Entra Connect sync status (Tier 3) |

## Hybrid and Entra ID

- Check the join state on a device: `dsregcmd /status`.
- Password changes sync to the cloud on a schedule. Allow a few minutes.
- Cloud-only accounts are managed in the Entra or Microsoft 365 admin center.
- See [MFA and Microsoft 365](mfa-m365.md).

## Safety rules

- Make one change at a time and note it in the ticket.
- Do not delete accounts. Disable first, and follow the retention process.
- Never move users or computers between OUs without knowing the GPO impact.
- Avoid editing Domain Admins or other privileged groups. Those go to Tier 3.
- Use your own admin account, not a shared one.
