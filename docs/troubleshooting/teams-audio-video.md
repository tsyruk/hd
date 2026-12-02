# Teams, Zoom, Audio and Video

## Symptoms

- Nobody can hear me, I cannot hear anyone, camera not found, screen share fails, meetings drop or lag

## Ask first

- Which app (Teams, Zoom, browser)? Which device (laptop, headset, dock)?
- Does it work in a different app, or in the web version?
- Is the problem just this meeting or every call?
- Headset type: USB, Bluetooth, or 3.5 mm?

## Tier 1 steps

1. **Check the basics.** Mic and camera are not muted or covered, headset is plugged in or paired, volume is up.
2. **Check device selection inside the app.** Teams: Settings > Devices. Zoom: Settings > Audio and Video. Pick the right mic, speaker, and camera.
3. **Check Windows sound settings.** Right-click the speaker icon > Sound settings. Set the correct input and output, and test the mic.
4. **Check privacy settings.** Settings > Privacy and security > Microphone and Camera. Allow apps and desktop apps.
5. **Close other apps using the camera or mic** (another meeting app, a browser tab).
6. **Unplug and replug** the headset or camera into a different USB port. Re-pair Bluetooth.
7. **Restart the app,** then the computer.
8. **Try the web version** of the meeting app to isolate the desktop app.

## Tier 2 steps

1. **Check the driver.** Device Manager > Audio inputs and outputs, Sound controllers, Cameras. Update, roll back, or uninstall and scan for hardware changes.
2. **Clear the app cache.** Teams: quit it fully, delete the contents of the Teams cache folder (location depends on classic or new Teams), restart.
3. **Run the Windows troubleshooters.** Settings > System > Troubleshoot > Other troubleshooters > Audio, Camera.
4. **Check audio services** are running: Windows Audio and Windows Audio Endpoint Builder.
    ```powershell
    Get-Service Audiosrv, AudioEndpointBuilder
    ```
5. **Check exclusive mode and format.** Sound Control Panel > device Properties > Advanced. Try a different sample rate, and uncheck exclusive mode.
6. **Network quality for lag and drops.** Test on wired, check Wi-Fi signal, check VPN split tunneling, and run a quality test. Look at the call quality dashboard in the admin center.
7. **Docks and USB hubs.** Try the device directly in the laptop. Update dock firmware and drivers.
8. **Check policy blocks.** Meeting policies in the Teams admin center, and endpoint or privacy policies that block devices.
9. **Reinstall the app** after backing up needed settings.

## Verify

Make a test call or join a test meeting, speak, listen, enable video, and share a screen.

## Escalate if

- Several users in one location have quality problems (network, QoS, or ISP)
- Policy or licensing changes are needed
- The device is faulty and needs replacement
