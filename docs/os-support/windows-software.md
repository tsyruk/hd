# Windows Software

## Microsoft 365 and Office

### Common issues

| Issue | Tier 1 | Tier 2 |
|-------|--------|--------|
| Office apps ask to activate or show "unlicensed" | Sign out and in with the work account | Check the license in the admin center, clear cached credentials, remove old activation tokens |
| Office will not open | Restart, Quick Repair | Online Repair, check add-ins, check Event Viewer, reinstall |
| Add-in problems | Start in safe mode (`/safe`), disable add-ins | Check COM add-in settings, update or remove the add-in |
| Files will not save to OneDrive or SharePoint | Check sign-in, sync status, and free space | Reset OneDrive, check path length and illegal characters, check permissions |
| Teams or Outlook slow | Restart, check updates | Clear cache, check add-ins and profile size |
| Shared mailbox or calendar missing | Check access with the owner | Check permissions and Autodiscover in the admin center |

### Office repair

1. Settings > Apps > Installed apps > Microsoft 365 > Modify.
2. Choose **Quick Repair**. If that fails, **Online Repair**.
3. Restart and retest.

### OneDrive

- Check the cloud icon in the tray for sync status.
- Reset: `%localappdata%\Microsoft\OneDrive\onedrive.exe /reset` (then start OneDrive again). Sync restarts and may take time.
- Check for characters not allowed (`\ / : * ? " < > |`) and very long paths.
- Known Folder Move problems often come from a conflict or policy. Escalate with the error.

## Browsers

### Tier 1

1. Update the browser.
2. Test in a private window (rules out extensions and cache).
3. Clear cache and cookies for the site.
4. Disable extensions one at a time.
5. Check the date and time (certificate errors).
6. Try another browser.

### Tier 2

- **Certificate errors:** check the date, the site's certificate chain, and whether a proxy or filter is inspecting traffic.
- **Proxy settings:** `netsh winhttp show proxy`, plus the browser's proxy settings.
- **Sign-in loops with SSO:** clear cookies for the identity provider, check the Primary Refresh Token (`dsregcmd /status`), and check the policy.
- **Browser profile corruption:** create a new profile and sync or migrate bookmarks.
- **Policy-managed settings:** look at `chrome://policy` or `edge://policy`.

## Apps from the Store and winget

```
winget list
winget search appname
winget install --id Publisher.App
winget upgrade --all
winget uninstall --id Publisher.App
```

- Only use `winget upgrade --all` if policy allows it.
- Store app broken: Settings > Apps > the app > Advanced options > Repair or Reset. Re-register with PowerShell only if needed:
  ```powershell
  Get-AppxPackage *AppName* | Reset-AppxPackage
  ```

## Licensing and activation

- Check Windows activation: Settings > System > Activation.
- Volume-licensed machines need to reach the KMS server or use Entra activation. Check network, VPN, and time.
- Do not use unofficial activators. Escalate licensing issues.

## Software requests

1. Check the approved software list.
2. Confirm the business reason and manager approval.
3. Check licensing and security review needs.
4. Deploy through the company tool where possible.
5. Document who approved it and the version.

## Printers, scanners, and shared devices

See [Printer Problems](../troubleshooting/printer.md). For scan-to-email and scan-to-folder, check the device's SMTP or SMB settings and credentials (often a Tier 3 task).

## Antivirus and endpoint tools

- Never disable protection without approval.
- If a legitimate app is blocked, collect the detection name and file path, and send it to security for an exception.
- For "real-time protection off" warnings, check policy and tamper settings.

## Escalate if

- Licensing or tenant settings must change
- Software needs central packaging and deployment
- The vendor needs to be contacted
- Security software blocks a business-critical tool
