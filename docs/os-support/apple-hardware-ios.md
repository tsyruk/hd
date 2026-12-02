# Apple Hardware and iPhone / iPad

## Mac hardware checks

1. **Power:** try another charger and cable (use the correct wattage). Check the port for lint.
2. **Display:** brightness, external display, and `Cmd + Ctrl + Power` for forced restarts only when frozen.
3. **Force restart:** hold the power button about 10 seconds until it turns off, then turn it on.
4. **Peripherals:** disconnect all USB and Thunderbolt devices.
5. **Battery health:** System Settings > Battery > Battery Health. Low maximum capacity or "Service Recommended" means replacement.
6. **Apple Diagnostics:** see [macOS](apple-macos.md). Note the reference codes.
7. **Liquid damage or physical damage:** do not power on repeatedly. Escalate.
8. **Warranty:** check coverage at the Apple Check Coverage page with the serial number.

## Common Mac hardware problems

| Symptom | Try |
|---------|-----|
| Will not turn on | Charger, hold power 10 seconds, wait 10 minutes on charge, remove peripherals |
| Black screen but sounds on | Brightness, external display, restart |
| Bluetooth not working | Toggle Bluetooth, remove and re-pair the device, restart |
| Random shutdowns | Battery health, thermals, macOS update, diagnostics |
| Fans loud | Activity Monitor for heavy processes, vents, update |
| Trackpad or keyboard problems | Restart, check Accessibility settings, clean, test with external devices |
| External monitor issues | Different cable, port, display settings, resolution |

## iPhone and iPad: Tier 1

1. **Restart.** Power off and on. Force restart if frozen (the key combination depends on the model, so check Apple support).
2. **Check updates:** Settings > General > Software Update.
3. **Check storage:** Settings > General > iPhone Storage.
4. **Wi-Fi:** forget and rejoin, toggle airplane mode, and reset network settings if needed (this removes saved Wi-Fi passwords).
5. **Email not syncing:**
    - Check the account in Settings > Mail > Accounts.
    - Remove and re-add the work account.
    - Confirm the password and MFA.
6. **Battery:** Settings > Battery > Battery Health.
7. **App problems:** update, offload and reinstall.
8. **Lost or stolen device:** escalate immediately for remote lock or wipe through MDM, and follow your security process.

## iPhone and iPad: Tier 2

- **MDM enrollment and profiles:** Settings > General > VPN and Device Management. Check the management profile and that the device syncs.
- **Company apps missing:** check the MDM group and assignment, the device's last check-in, and the Apple Account used for apps.
- **Activation Lock:** needs the previous owner's Apple Account or an MDM bypass code. Escalate if a returned device is locked.
- **Passcode forgotten:** needs an erase through recovery mode or MDM. Back up first when possible.
- **Wi-Fi 802.1X:** check the certificate and the Wi-Fi payload in the profile.
- **Email through Exchange or Microsoft 365:** modern authentication and conditional access may block the device. Check the sign-in logs and the device compliance state.
- **Backup and restore:** iCloud, Finder or the Apple Devices app on Windows. Confirm the backup is encrypted if it includes passwords and health data.

## Pairing and accessories

| Accessory | Notes |
|-----------|-------|
| AirPods and Bluetooth headsets | Forget and re-pair, update firmware, check the output device in Control Center |
| Apple Pencil | Check compatibility with the iPad model, charge, re-pair |
| AirPrint printers | Same network and subnet. Check the printer and firewall rules for Bonjour |
| Handoff and Continuity | Same Apple Account, Wi-Fi and Bluetooth on, nearby |

## Escalate if

- Warranty or repair service is needed
- A device is lost, stolen, or locked with Activation Lock
- MDM or identity changes are needed
- The same issue affects many devices
