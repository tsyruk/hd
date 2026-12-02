# Slow Computer

## Symptoms

- Long boot, lag, freezing, fans loud, apps slow to open

## Ask first

- All the time, or only with one app or at certain times?
- When did it start? Any recent install or update?
- When did they last restart?
- Is the laptop plugged in? Battery saver on?

## Tier 1 steps

1. **Restart.** Many users go weeks without it. Check uptime: Task Manager > Performance > CPU > Up time.
2. **Task Manager** (`Ctrl + Shift + Esc`): sort by CPU, Memory, Disk. Find the offender and note its name.
3. **Disk space.** Under about 10 percent free causes slowness. Run Storage Sense or `cleanmgr`. Empty the Recycle Bin and `%temp%`.
4. **Startup apps.** Task Manager > Startup apps. Disable non-essentials (chat, updaters, launchers).
5. **Close extra browser tabs and extensions.** Test in a private window.
6. **Check for pending updates** and install them.
7. **Power plan.** Set to Balanced or High performance, not Battery saver, on a laptop plugged in.
8. **Scan for malware** with the approved tool.

## Tier 2 steps

1. **Find what is using disk and network:** `resmon`.
2. **Check system file integrity:**
    ```
    DISM /Online /Cleanup-Image /RestoreHealth
    sfc /scannow
    ```
3. **Check disk health:**
    ```
    chkdsk C: /scan
    ```
    ```powershell
    Get-PhysicalDisk | Select FriendlyName, HealthStatus, OperationalStatus
    ```
4. **Check memory:** run `mdsched` (Windows Memory Diagnostic) after hours.
5. **Check thermals.** Dusty vents, fans not spinning, CPU throttling. Hardware tools or BIOS temps.
6. **Look at events.** Event Viewer > System for disk, Kernel-Power, and driver errors.
7. **Review installed software** for heavy security agents, duplicate AV, or recent installs. Uninstall the suspect.
8. **Check for a bad profile.** Sign in as another user. If fast, the profile is the problem. See [Windows OS](../os-support/windows-system.md).
9. **Consider hardware:** under 8 GB RAM, a spinning hard drive, or an old battery that forces throttling. Recommend an upgrade or replacement.
10. **Last resort:** back up data and reset or reimage.

## Verify

Reboot, compare boot time and Task Manager baseline with before, and ask the user to repeat the slow task.

## Escalate if

- Disk reports errors or SMART warnings
- Hardware upgrade or replacement is needed
- Suspected malware that the scan does not clear
- Many machines of the same model or image are slow
