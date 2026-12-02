# Onboarding and Offboarding

Use these as checklists. Always follow your company's version when it exists.

## New hire onboarding

### Before day one

- [ ] Ticket or request received, with start date, manager, role, and location
- [ ] Manager approval for access and equipment
- [ ] Naming standard confirmed (username, email)
- [ ] User account created in AD or the cloud
- [ ] Email and licenses assigned (M365 and any role-based software)
- [ ] Security groups added based on role template (approved)
- [ ] Distribution lists and Teams or SharePoint access
- [ ] MFA enrollment planned
- [ ] Computer imaged, named, updated, encrypted (BitLocker or FileVault), and enrolled in MDM
- [ ] Software installed per role
- [ ] Printers and mapped drives set
- [ ] Phone, headset, monitor, peripherals ready
- [ ] Asset tags and serials recorded

### Day one

- [ ] Hand over equipment, record the asset tags
- [ ] Verify the user's identity
- [ ] First sign-in, forced password change, MFA registration
- [ ] Confirm email, Teams, VPN, printing, and key apps work
- [ ] Show how to contact IT, and the self-service password reset
- [ ] Review acceptable use and security basics
- [ ] Get acknowledgment of equipment and policies if required
- [ ] Close the ticket with details

### Never

- Share a temporary password through insecure channels
- Give admin rights by default
- Copy another user's access without approval

## Offboarding

Order matters. Coordinate with HR and the manager, and follow data retention rules.

### When the departure is confirmed

- [ ] Confirmation from HR (not only the manager) with the exact date and time
- [ ] Manager decides what happens to email, files, and calendar
- [ ] Legal hold or retention requirements checked

### At the cutoff time

- [ ] **Disable the account** in AD (do not delete)
  ```powershell
  Disable-ADAccount -Identity jsmith
  ```
- [ ] Block cloud sign-in and **revoke sessions and tokens**
- [ ] Reset the password to a random value
- [ ] Remove MFA methods and registered devices after the hand-off
- [ ] Remove from groups and distribution lists (record the groups first)
- [ ] Remove VPN and remote access
- [ ] Convert the mailbox to a **shared mailbox** or set up access and forwarding for the manager, if approved
- [ ] Set an out-of-office or auto-reply if requested
- [ ] Transfer OneDrive and file ownership to the manager
- [ ] Reassign shared resources, tickets, and scheduled jobs owned by the user
- [ ] Remove licenses after the retention window to save cost, but only after the mailbox is handled

### Devices

- [ ] Collect laptop, phone, tokens, badge, and accessories
- [ ] Record serials and condition
- [ ] Lock or retire mobile devices in MDM
- [ ] Wipe and reimage after data is secured and retention is met
- [ ] Remove the device from Entra ID and MDM as part of reissue
- [ ] Recover BitLocker keys before wiping if needed

### Close out

- [ ] Verify no active sessions
- [ ] Update asset inventory
- [ ] Document each step and who approved
- [ ] Schedule the final account deletion according to retention policy

## Role changes (transfers)

1. Get approval from both the old and new managers.
2. Remove access that is no longer needed.
3. Add access for the new role from the template.
4. Update groups, mailing lists, and software.
5. Document the old and new access.

## Template: new hire ticket note

```
NEW HIRE SETUP
Name: [full name]   Start date: [date]   Manager: [name]   Dept: [dept]
Approved by: [name, date]
Account: [username]   Email: [address]
Licenses: [list]
Groups: [list, copied from template for role X]
Device: [model, asset tag, serial, computer name]
Software: [list]
MFA: [method, registered on date]
Completed by: [name]   Date: [date]
Notes: [anything unusual]
```

## Template: offboarding ticket note

```
OFFBOARDING
Name: [full name]   Last day: [date, time]   Manager: [name]
Requested by: [HR contact]
Account disabled: [time]   Sessions revoked: [time]
Mailbox: [converted to shared / forwarded to X / retained]
Files: [OneDrive transferred to X]
Groups removed: [list]
Devices returned: [asset tags, serials]
Completed by: [name]   Date: [date]
```
