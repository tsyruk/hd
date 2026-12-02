# Shared Drives and Folders

## Symptoms

- Mapped drive missing or shows a red X, "Access denied", "Network path not found", cannot save to a share

## Ask first

- Which drive or path? (Drive letter and UNC path.)
- Worked before? When did it stop?
- On the office network or on VPN?
- Does a coworker with the same role have access?

## Tier 1 steps

1. **Confirm network connection** (office network or VPN connected).
2. **Open the path directly:** `Win + R` and type `\\server\share`. If it opens, only the mapping is broken.
3. **Check mapped drives:**
    ```
    net use
    ```
4. **Remap the drive:**
    ```
    net use Z: \\server\share /persistent:yes
    ```
5. **Restart** and sign out and back in to refresh group membership.
6. **Check the exact error** and who owns the share. Do not grant access yourself without approval.
7. **Escalate or send an access request** if the error is "Access denied" and the user should have access.

## Tier 2 steps

1. **Test name resolution and the port:**
    ```
    nslookup server
    ```
    ```powershell
    Test-NetConnection server -Port 445
    ```
2. **Check group membership** (the user may need to sign out and in, or restart, to get a new token):
    ```powershell
    Get-ADPrincipalGroupMembership jsmith | Select Name
    ```
3. **Check share and NTFS permissions.** Effective access is the more restrictive of the two. See [Permissions](../account-management/permissions.md).
    ```
    icacls \\server\share\folder
    ```
4. **Clear stale credentials.** Credential Manager > Windows Credentials > remove entries for the server. Or:
    ```
    net use * /delete
    ```
5. **Check the login script or Group Policy** that maps the drive:
    ```
    gpresult /r
    ```
6. **Check SMB and time.** Clock skew over 5 minutes breaks Kerberos authentication.
    ```
    w32tm /query /status
    ```
7. **Check that the file server is up** and the share exists (server side, needs rights).
8. **Locked files and open sessions** can be listed on the server with `Get-SmbOpenFile` (needs admin).

## Verify

User opens the path, creates and saves a file, and the drive reappears after a restart.

## Escalate if

- Permissions or group changes are needed (follow the approval process)
- The file server or DFS is down for many users
- Data loss or ransomware is suspected
