# Windows OS

## Safe Mode and recovery access

- **From Windows:** hold `Shift` and click Restart > Troubleshoot > Advanced options.
- **Safe Mode:** Advanced options > Startup Settings > Restart > press 4 (Safe Mode) or 5 (with Networking).
- **From a failing boot:** interrupt startup three times to enter the Recovery Environment (WinRE).
- **Settings path:** Settings > System > Recovery > Advanced startup > Restart now.

Safe Mode loads minimal drivers. If a problem disappears there, suspect a driver, a service, or startup software.

## Corrupt or temporary user profile

**Symptoms:** "We cannot sign in to your account", "You have been signed in with a temporary profile", missing desktop and files.

### Tier 1

1. Restart the computer and try again.
2. Check if the problem is only for that user (test with another account).
3. Check disk space.
4. Escalate if still failing.

### Tier 2

1. **Do not delete the profile yet.** Back up `C:\Users\<name>` first.
2. Sign in as another admin. Check `C:\Users` for a `.bak` folder.
3. **Check the registry profile list** (back up first):
    `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`. Look for the user SID with a `.bak` key. Fix the `ProfileImagePath` and `State` value.
4. **Create a new profile** and copy data back (Documents, Desktop, Downloads, browser bookmarks, Outlook files).
5. **Check roaming profile or folder redirection** policy and server availability for domain users.
6. **Delete the old profile** only after the user confirms data: `sysdm.cpl` > Advanced > User Profiles > Settings.

## Reset or reinstall Windows

| Option | What it does | Use when |
|--------|--------------|----------|
| Restart | Fresh session | Always first |
| System Restore | Rolls back system files and settings to a restore point | Recent bad update or driver |
| Reset this PC (keep my files) | Reinstalls Windows, keeps files, removes apps | Software corruption |
| Reset this PC (remove everything) | Factory fresh | Handing off a device or major failure |
| Reimage | Install the company image | Standard fix for managed devices |
| In-place upgrade repair | Reinstalls Windows keeping apps and files | Damaged components, update failures |

Before any reset: back up data, note licenses, confirm BitLocker key availability, and get approval.

## Drivers

```powershell
driverquery /v
pnputil /enum-devices /problem
```

1. Open Device Manager (`devmgmt.msc`). A yellow triangle means a problem.
2. Right-click > Properties > Driver tab: **Update**, **Roll Back**, or **Uninstall**.
3. After uninstalling a device, use Action > Scan for hardware changes.
4. Prefer drivers from the manufacturer or your management tool.
5. Do not use random driver download sites.

## Domain join and trust problems

**"The trust relationship between this workstation and the primary domain failed."**

1. Check network and DNS (the computer must find a domain controller).
2. Check time sync: `w32tm /query /status`.
3. Try repairing the secure channel:
    ```powershell
    Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
    ```
4. If that fails, unjoin and rejoin the domain (sign in with a local admin), or reset the computer account in AD (Tier 2 or 3).
5. Document and verify the user can sign in with domain credentials.

## Local admin and UAC

- Do not give users local admin without approval.
- UAC prompts ask for admin credentials. Provide them only through your approved process.
- Check who is a local admin: `net localgroup administrators`.

## BitLocker prompts

- Recovery screens usually follow a firmware change, hardware change, or Secure Boot change.
- Get the key from Entra ID, AD, or your key store after verifying the user. Match the key ID shown on the screen.
- See the [Tier 2 Toolbox](../command-library/tier2-toolbox.md#bitlocker).

## Time and date wrong

1. Settings > Time and language > Set time automatically on.
2. `w32tm /resync` to sync.
3. Domain computers sync with the domain. A big offset breaks Kerberos and certificates.
4. A dead CMOS battery (resets time after power loss) means hardware replacement.

## Windows search and Start menu problems

1. Restart Windows Explorer from Task Manager.
2. Run the Search and Indexing troubleshooter.
3. Rebuild the index: Indexing Options > Advanced > Rebuild.
4. Run `sfc /scannow` and `DISM`.
5. Re-register Start menu components only with approval and after a backup.

## Disk space

```powershell
Get-Volume
```

- Run Storage Sense or `cleanmgr` (also "Clean up system files").
- Empty the Recycle Bin, clear `%temp%`, remove old downloads.
- Uninstall unneeded apps.
- Look at Settings > System > Storage for what is using space.
- `C:\Windows\SoftwareDistribution\Download` can be cleared when updates are not running.

## Escalate if

- Data recovery is needed
- Reimage or a rebuild is required
- A computer account in AD needs resetting
- A failing disk is suspected
