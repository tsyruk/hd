# Software Install and Uninstall Problems

## Symptoms

- Installer fails or hangs, "Administrator rights required", app says it is already installed, cannot uninstall

## Ask first

- Which software, which version, and where did the installer come from?
- Is it on the approved software list? Does the user have approval?
- Exact error text?
- Any older version installed?

## Tier 1 steps

1. **Check approval.** Do not install unapproved software. Check the software catalog or ask your lead.
2. **Use the company portal** (Software Center, Company Portal, or similar) first when available.
3. **Check system requirements** (OS version, disk space, RAM).
4. **Restart,** close other apps, and retry.
5. **Run as administrator** only if your policy allows it, or escalate for admin installation.
6. **Download a fresh copy** from the official source if the installer might be corrupt.
7. **Check for pending restarts or updates** that block installers.

## Tier 2 steps

1. **Check the installer log.** MSI example:
    ```
    msiexec /i app.msi /l*v install.log
    ```
    Read the log for the error code and the failing action.
2. **Check Event Viewer > Application** for MsiInstaller events.
3. **Clean up leftovers.** Use the vendor's removal tool, or remove stale entries. Use the Microsoft Program Install and Uninstall troubleshooter for broken uninstall entries.
4. **Check prerequisites:** .NET, Visual C++ redistributables.
5. **Use winget** if allowed:
    ```
    winget search appname
    winget list
    winget install --id Publisher.App
    winget uninstall --id Publisher.App
    ```
6. **Check security policy blocks.** AppLocker, WDAC, or EDR can silently block installers.
7. **Repair Windows Installer service:**
    ```
    msiexec /unregister
    msiexec /regserver
    ```
8. **Package and deploy centrally** (Intune, SCCM, or similar) for apps that need many machines.

## Verify

App launches, license or sign-in works, and the version is correct. Check Settings > Installed apps.

## Escalate if

- Software is not approved or needs a licence
- The package needs central deployment
- Security tools keep blocking a legitimate installer
