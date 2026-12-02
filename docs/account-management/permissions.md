# Permissions

## The core idea

Access is decided by **who you are** (user and groups) and **what the resource allows** (permissions). Give people access through **groups**, not individual users.

## Share vs NTFS permissions

For a network folder, two layers apply. The user gets the **more restrictive** result.

| Layer | Where | Typical rule |
|-------|-------|--------------|
| **Share permissions** | Folder sharing settings | Often set broadly (Authenticated Users or groups) |
| **NTFS permissions** | Security tab | Where the real control sits |

NTFS permission levels:

| Level | Can do |
|-------|--------|
| Read | View and open files |
| Read and execute | Read plus run programs |
| Modify | Read, edit, create, delete |
| Write | Create and edit |
| Full control | Everything, including changing permissions and ownership |

**Inheritance:** folders pass permissions to subfolders. **Deny** overrides **Allow**, so use it carefully.

## Check access

```
icacls "\\server\share\folder"
```
```powershell
Get-Acl "\\server\share\folder" | Select -ExpandProperty Access
```

GUI: right-click > Properties > Security > Advanced > Effective Access tab > select the user.

## Standard "give someone access" process

1. **Confirm the request.** What exactly, what level (read or edit), for how long, and why.
2. **Find the owner or approver** of that resource.
3. **Get approval** and attach it to the ticket.
4. **Add the user to the correct group**, not directly to the folder.
    ```powershell
    Add-ADGroupMember -Identity "Finance-Share-RW" -Members jsmith
    ```
5. **Have the user sign out and in,** then test.
6. **Document** who approved it, the group, the level, and the date.
7. **Set an expiry** for temporary access, and follow up.

## Common access problems

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| "Access is denied" | No permission | Group membership, NTFS entries, deny entries |
| Can open, cannot edit | Read-only permission | NTFS Modify, file attributes, file locked by someone |
| Worked yesterday, not today | Group change, expired access, or password change | Account state, group list, ticket history |
| Works for a coworker, not this user | Different group membership | Compare the two users' groups |
| Folder visible but empty | No list permission, or access-based enumeration | NTFS permissions |
| Added to the group but still denied | Old token | Sign out and in, restart, wait for replication |
| Cannot save files from an app | App running as another user, or file open elsewhere | Run as the user, check locks |

Compare two users:

```powershell
Compare-Object (Get-ADPrincipalGroupMembership userA).Name (Get-ADPrincipalGroupMembership userB).Name
```

## Local permissions on a PC

- **Run as administrator** is not the same as being in the Administrators group.
- Check local admins: `net localgroup administrators`.
- Fix a file or folder you cannot open (with approval):
  ```
  takeown /f "C:\Path\file.txt"
  icacls "C:\Path\file.txt" /grant "DOMAIN\user:(R)"
  ```
- Apps that need elevated rights should be fixed by the vendor or by packaging, not by granting everyone admin.

## Microsoft 365 permissions (quick view)

| Resource | Where permissions live |
|----------|------------------------|
| Shared mailbox | Exchange admin center: Full Access, Send As, Send on Behalf |
| SharePoint site or Team | Site or Team membership (Owners, Members, Visitors) |
| OneDrive | Owner shares, or an admin is given access (approval needed) |
| Calendar | Calendar sharing permissions |

Allow time for permission changes to appear.

## Privileged access

- Domain admin, global admin, and server access are **Tier 3** decisions.
- Never use shared admin accounts.
- Prefer temporary elevation with an approval record.
- Report anyone asking for admin rights without approval.

## Documentation example

```
Access request: Finance-Share (read and write)
User: jsmith   Approved by: M. Lopez (Finance Manager), ticket comment 04/05
Action: Added jsmith to AD group Finance-Share-RW
User signed out and in, confirmed access to \\fs01\finance
Review date: n/a (permanent role access)
```
