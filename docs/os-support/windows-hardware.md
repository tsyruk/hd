# Windows Hardware

## Basic hardware checks

1. Power, cables, and seating. Swap with known-good parts.
2. Remove peripherals and docks to isolate.
3. Check Device Manager for warning icons.
4. Check the BIOS or UEFI for the device.
5. Run the manufacturer's built-in diagnostics (usually `F12` or `F2` at startup).

## Laptop battery and power

**Symptoms:** short battery life, will not charge, shuts off suddenly, "plugged in, not charging".

1. Try another charger of the right wattage.
2. Check the charging light and port for damage or debris.
3. Restart and update BIOS and drivers.
4. Generate the battery report (admin):
    ```
    powercfg /batteryreport
    ```
    Open the HTML file. Compare **Design capacity** with **Full charge capacity**. Under about 60 percent usually means replace the battery.
5. Check power plan and heavy background apps.
6. Remove the battery if removable, hold the power button 30 seconds, reinstall, and charge.
7. Swollen battery, heat, or a case that bulges: stop using it and escalate for safe handling.

## Docking stations and external displays

**Symptoms:** no display, flickering, wrong resolution, dock ports dead, dock not detected.

1. Disconnect everything, power-cycle the dock (unplug its power for 30 seconds), reconnect.
2. Try a different cable (HDMI, DisplayPort, USB-C) and a different port.
3. Check display settings: `Win + P` to extend or duplicate, and Settings > System > Display > Detect.
4. Update the graphics driver, dock firmware, and BIOS.
5. Restart the graphics driver: `Win + Ctrl + Shift + B`.
6. Test the monitor with another computer.
7. Check refresh rate and resolution under Advanced display.
8. Verify the dock supports the number and resolution of monitors.

## Keyboard, mouse, and USB

1. Replug into another port. Remove hubs.
2. Bluetooth: remove the device and pair again, and check batteries.
3. Device Manager > Universal Serial Bus controllers. Uninstall the device and scan for changes.
4. Check **USB selective suspend**: Power Options > Change plan settings > Advanced > USB settings > disable.
5. Test on another computer.
6. For a stuck or wrong key, check the keyboard language layout (`Win + Space`).

## Audio

See [Teams, Zoom, Audio and Video](../troubleshooting/teams-audio-video.md). Quick checks: correct output device, volume, privacy permissions, driver, and Windows Audio service.

## Webcam

1. Check the physical shutter or function key.
2. Settings > Privacy and security > Camera must allow apps.
3. Close other apps using it.
4. Update or reinstall the driver.
5. Test with the Camera app.

## Monitors

| Symptom | Check |
|---------|-------|
| No signal | Input source, cable, power, try another port |
| Flicker or lines | Cable, refresh rate, driver, hardware fault |
| Wrong size | Resolution and scaling, graphics driver |
| Colors off | Cable, color profile, monitor reset |

## Storage and memory

```powershell
Get-PhysicalDisk | Select FriendlyName, MediaType, HealthStatus
Get-CimInstance Win32_PhysicalMemory | Select Manufacturer, Capacity, Speed
```

- Disk clicking, very slow performance, or SMART warnings mean back up and replace.
- Run `mdsched` for memory problems after hours.
- Check RAM slots and reseat modules only if you have approval and are trained.

## Overheating

- Check vents for dust, and that the laptop is on a hard surface.
- Monitor temps with the vendor tool or BIOS.
- Update BIOS and drivers.
- Check for runaway processes in Task Manager.
- Persistent thermal shutdowns need repair.

## Handling hardware safely

- Power off and unplug before opening anything.
- Use anti-static care.
- Never open a device you are not authorized to service, and keep warranty rules in mind.
- Record the asset tag and serial before swaps.
- Securely wipe or dispose of drives per policy.

## Warranty and repair

1. Get the serial and model.
2. Check warranty status on the manufacturer's site.
3. Open a vendor case with the error code or diagnostics result.
4. Provide a loaner if the user is blocked.
5. Document the case number in the ticket.

## Escalate if

- Component replacement or a vendor case is needed
- Hardware shows signs of damage, swelling, or burning
- Data recovery is required
- Diagnostics fail
