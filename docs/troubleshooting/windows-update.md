# Windows Update Failures

## Symptoms

- Stuck at a percentage, repeated failure, "We could not complete the updates", error codes, endless restart loop

## Ask first

- Exact error code and the update name (KB number)?
- How long has it been stuck? (Give large updates up to an hour.)
- Is the device managed by Intune, WSUS, or similar?
- Enough free disk space?

## Tier 1 steps

1. **Wait.** Large updates can look frozen. Give it time before interrupting.
2. **Check free space.** Windows needs roughly 10 to 20 GB for feature updates.
3. **Restart** and check Windows Update again.
4. **Run the troubleshooter.** Settings > System > Troubleshoot > Other troubleshooters > Windows Update.
5. **Disconnect external devices** and docks, then retry.
6. **Check date and time** and internet connectivity.
7. **Retry later** and escalate if the same code appears again.

## Tier 2 steps

1. **Check the code and history.** Settings > Windows Update > Update history, plus the Event Viewer: Applications and Services Logs > Microsoft > Windows > WindowsUpdateClient > Operational.
2. **Repair system files:**
    ```
    DISM /Online /Cleanup-Image /RestoreHealth
    sfc /scannow
    ```
3. **Reset update components** (admin Command Prompt):
    ```
    net stop wuauserv
    net stop cryptSvc
    net stop bits
    net stop msiserver
    ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
    ren C:\Windows\System32\catroot2 catroot2.old
    net start wuauserv
    net start cryptSvc
    net start bits
    net start msiserver
    ```
4. **Check services:** Windows Update, Background Intelligent Transfer Service, and Cryptographic Services should be able to start.
5. **Check policy source.** If the device points to WSUS or Intune rings, confirm it is in the right group and the policy applies:
    ```
    gpresult /r
    ```
6. **Check for conflicting security software** or a proxy blocking Microsoft endpoints.
7. **Install the update manually** from the Microsoft Update Catalog using the KB number.
8. **In-place upgrade repair** with Windows install media (keeps files and apps) if the component store is beyond repair.

## Common error codes

| Code | Often means |
|------|-------------|
| `0x80070002` | Missing file or corrupt update cache |
| `0x80070005` | Access denied, permissions or security software |
| `0x80070422` | Update service disabled |
| `0x800f0922` | Not enough space on the system partition or connection problem |
| `0x80240034` | Update download failed, often cache related |
| `0x80072EE7` | Cannot reach update server (DNS, proxy) |

## Verify

Update history shows success, the build number matches, and the machine restarts cleanly.

## Escalate if

- The same update fails across many devices (bad update or deployment)
- Feature update or in-place repair is needed on a critical machine
- Deployment policy or WSUS changes are needed
