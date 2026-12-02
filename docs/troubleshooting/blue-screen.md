# Blue Screen (BSOD)

## Symptoms

- Blue screen with a sad face and a stop code, then restart
- Random reboots, crash loops

## Ask first

- What does the screen say? Photo the stop code and any file name.
- When did it start? New hardware, driver, or update?
- Happens at startup, during a task, or randomly?
- Has it happened before?

## Common stop codes

| Stop code | Often points to |
|-----------|-----------------|
| `CRITICAL_PROCESS_DIED` | Corrupt system files, bad driver or disk |
| `IRQL_NOT_LESS_OR_EQUAL` | Driver or memory problem |
| `PAGE_FAULT_IN_NONPAGED_AREA` | Bad RAM or driver |
| `SYSTEM_SERVICE_EXCEPTION` | Driver or security software |
| `KERNEL_SECURITY_CHECK_FAILURE` | Driver, memory, or corruption |
| `DPC_WATCHDOG_VIOLATION` | Driver or firmware (storage, graphics) |
| `INACCESSIBLE_BOOT_DEVICE` | Storage driver, BitLocker, or boot config |
| `UNMOUNTABLE_BOOT_VOLUME` | File system corruption |
| `MEMORY_MANAGEMENT` | RAM problem |

## Tier 1 steps

1. **Record the stop code** and any named file.
2. **Back up what you can** if the PC stays up long enough.
3. **Disconnect new peripherals** (USB devices, docks, external drives) and restart.
4. **Check for updates** and install them if it boots.
5. **Undo the recent change:** Settings > Windows Update > Update history > Uninstall updates, or roll back a driver.
6. **Escalate to Tier 2** if it crashes repeatedly.

## Tier 2 steps

1. **Read the crash events.** Event Viewer > System. Look for Event ID 41 (Kernel-Power), 1001 (BugCheck), and 6008 (unexpected shutdown).
2. **Check dump files** in `C:\Windows\Minidump` and `C:\Windows\MEMORY.DMP`. Analyze with WinDbg or a viewer to find the faulting driver.
3. **Boot to Safe Mode.** Hold `Shift` and click Restart > Troubleshoot > Advanced options > Startup Settings > Restart > press 4 or 5.
4. **Roll back or update the driver** named in the dump. Graphics, storage, and network drivers are the usual suspects.
5. **Repair system files:**
    ```
    DISM /Online /Cleanup-Image /RestoreHealth
    sfc /scannow
    ```
6. **Check disk and memory:**
    ```
    chkdsk C: /scan
    ```
    plus `mdsched` for memory.
7. **Update BIOS and firmware** if the vendor lists a fix.
8. **Use System Restore** from Recovery if you have a restore point.
9. **Reset or reimage** if nothing else works. Back up first.

## Verify

Run normally for a day without a crash and confirm no new Event ID 41 or 1001 entries.

## Escalate if

- Hardware fault is suspected (RAM, disk, motherboard)
- Many machines show the same stop code after an update
- Data recovery may be needed
