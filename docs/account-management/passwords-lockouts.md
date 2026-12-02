# Passwords and Lockouts

## Verify identity first

!!! warning "Do not skip this"
    Attackers call help desks pretending to be employees. Follow your company's verification steps every time, even for people you know or who say they are in a hurry.

Typical verification options (use whatever your policy says):

- Call back on the number on file
- Ask for details only the user would know (employee ID, manager, and so on)
- Approval from the manager through a known channel
- Verification through an authenticated system or chat
- In-person with ID for high-risk accounts

If the user cannot be verified, do not reset. Escalate and note it.

## Types of login problems

| Problem | Meaning | Fix |
|---------|---------|-----|
| Wrong password | Typed incorrectly | Retry carefully, check caps lock and layout |
| Password expired | Policy age reached | Change password (can often be done at the sign-in screen) |
| Account locked | Too many bad attempts | Unlock, then find the source |
| Account disabled | Turned off by admin or HR | Confirm status, do not enable without approval |
| MFA problem | Device lost or prompts failing | Reset MFA method after verification |
| Not authorized | Missing group or license | Request access through the proper approver |
| Cannot reach domain | Network or VPN problem | Fix connectivity first |

## Tier 1 steps

1. Ask what they see exactly and on which system.
2. Verify identity.
3. Check the account status in AD or the admin center (locked, disabled, expired).
4. **Unlock** or **reset** as needed, with a temporary password and "change at next sign-in".
5. Deliver the temporary password securely (to a verified phone, through an approved channel). Never put it in the ticket.
6. Have the user sign in and set a new password.
7. Remind them to update saved passwords on phone, mapped drives, and apps.
8. Document and close.

## Active Directory commands

```powershell
Get-ADUser jsmith -Properties LockedOut, PasswordExpired, PasswordLastSet, Enabled, LastBadPasswordAttempt, BadLogonCount
Unlock-ADAccount -Identity jsmith
Set-ADAccountPassword -Identity jsmith -Reset -NewPassword (Read-Host -AsSecureString "New temp password")
Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true
Search-ADAccount -LockedOut
Search-ADAccount -PasswordExpired
```

Checking the account from a computer prompt:

```
net user jsmith /domain
```

Look at "Account active", "Password expires", "Password last set", and group memberships.

## Tier 2: lockout that keeps coming back

The account unlocks, then locks again within minutes. Something is still using the old password.

1. **Find the source.** Lockout events (4740) on the PDC emulator list the **Caller Computer Name**.
    ```powershell
    $pdc = (Get-ADDomain).PDCEmulator
    Get-WinEvent -ComputerName $pdc -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 | Select TimeCreated, Message
    ```
2. **Check the caller computer.** On it, look at failed logons (4625) and the process name.
3. **Common culprits**
    - Phone mail app or Wi-Fi profile with the old password
    - Saved credentials in Credential Manager
    - Mapped drives and scheduled tasks using the user's account
    - Services running as the user
    - Another computer with a disconnected session (RDP) still signed in
    - Browser saved credentials and old Teams or Outlook sessions
    - Shared or generic use of the account
4. **Clear it.** Remove saved credentials, update the password on the device, sign out the stale sessions.
5. **Watch.** Unlock once and monitor. If it relocks, repeat step 1 with the new time.

!!! tip "Suspect an attack if..."
    The caller is an unknown computer or external IP, there are hundreds of failures, or many accounts lock at once (password spraying). Escalate to security immediately.

## Common error messages

| Message | Meaning |
|---------|---------|
| "The user name or password is incorrect" | Wrong credentials, or the account is locked and the message is generic |
| "Your account has been locked out" | Lockout threshold reached |
| "Your password has expired" | Must be changed |
| "This user account has been disabled" | Disabled in AD or the tenant |
| "The security database on the server does not have a computer account" | Trust or machine account issue. See [Windows OS](../os-support/windows-system.md) |
| "We can't sign you in with this credential because your domain isn't available" | Cannot reach a domain controller. Check network and VPN |
| "There is a time and date difference" | Clock skew. Sync time |

## Password guidance for users

- Long passphrases beat short complex ones.
- Use a password manager if the company provides one.
- Do not reuse work passwords elsewhere.
- Do not share passwords, even with IT.
- Report unexpected MFA prompts immediately. Never approve one you did not start.

## Escalate if

- Identity cannot be verified
- Suspected account compromise or password spraying
- Privileged or service accounts are involved
- Lockouts continue after you cleared the known sources
