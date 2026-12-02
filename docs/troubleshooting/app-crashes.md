# Frozen Apps, Crashes, and Apps That Will Not Open

## Symptoms

- "Not responding", app closes on its own, will not launch, error on startup

## Ask first

- Which app and version? Does it happen every time?
- Exact error text or crash message?
- Did it work before? What changed (update, new add-in, new file)?
- Does it happen with every file or just one?

## Tier 1 steps

1. **Close the app completely.** Task Manager > End task.
2. **Reopen and retest.** Then restart the computer if still failing.
3. **Check for updates** for the app and Windows.
4. **Try a different file or account** to separate file problems from app problems.
5. **Run as administrator** (right-click > Run as administrator) to test permissions.
6. **Use the built-in repair:** Settings > Apps > Installed apps > the app > Advanced options > Repair, then Reset if needed. Office: Modify > Quick Repair, then Online Repair.
7. **Reinstall** the app if repair fails (check for unsaved data first).

## Tier 2 steps

1. **Check the crash details.** Event Viewer > Windows Logs > Application. Look for Event ID 1000 (crash) or 1002 (hang). Note the faulting module name.
2. **Start in safe or clean mode.** Office: hold `Ctrl` while opening, or run `outlook.exe /safe`. Browsers: disable extensions.
3. **Rename the app profile or cache folder** (back it up first) to force a fresh one. Example locations: `%appdata%` and `%localappdata%`.
4. **Check dependencies:** Visual C++ redistributables, .NET, and DirectX. Repair or reinstall.
5. **Check system files and health:**
    ```
    DISM /Online /Cleanup-Image /RestoreHealth
    sfc /scannow
    ```
6. **Test with other software disabled.** Perform a clean boot with `msconfig` (hide Microsoft services, disable the rest).
7. **Check compatibility mode** (right-click > Properties > Compatibility) for old software.
8. **Look for security software blocks.** Check AV or EDR logs for quarantined files.
9. **Collect a crash dump or logs** if escalating to the vendor.

## Verify

App opens, works through the failing task, and keeps working after a restart.

## Escalate if

- Multiple users have the same crash (bad update or server side)
- The vendor must be contacted
- It needs a package redeployed or licensing fixed
