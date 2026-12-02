# Wi-Fi

## Quick facts

| Band | Range | Speed | Notes |
|------|-------|-------|-------|
| 2.4 GHz | Longer | Slower | Crowded, more interference (microwaves, Bluetooth), channels 1, 6, 11 |
| 5 GHz | Shorter | Faster | More channels, walls hurt it more |
| 6 GHz | Shortest | Fastest | Needs Wi-Fi 6E or newer |

| Term | Meaning |
|------|---------|
| **SSID** | Network name |
| **BSSID** | The specific access point's MAC |
| **RSSI or signal** | Signal strength. Stronger is closer to 0 (for example -50 dBm is good, -75 is weak) |
| **Roaming** | Moving between access points |
| **WPA2 or WPA3 Enterprise** | Sign in with company credentials or a certificate |
| **Captive portal** | Guest network that needs a web login |

## Tier 1 steps

1. **Check Wi-Fi is on** and airplane mode is off.
2. **Pick the correct network.** Corporate and guest are different.
3. **Toggle Wi-Fi off and on,** or restart the laptop.
4. **Move closer** to the access point and test again.
5. **Forget and reconnect:** Settings > Network > Wi-Fi > Manage known networks > Forget, then join again.
6. **Check other devices.** If a phone also struggles, the network is the issue.
7. **Check the password** if it is a pre-shared key, or the account if it is an enterprise network.
8. **Captive portal:** open a non-HTTPS site such as `http://neverssl.com` to trigger the login page.
9. **Restart again** and escalate if it is still failing.

## Tier 2 steps

1. **Look at the connection details:**
    ```
    netsh wlan show interfaces
    ```
    Note SSID, BSSID, channel, radio type, signal percent, and authentication.
2. **Generate the Wi-Fi report:**
    ```
    netsh wlan show wlanreport
    ```
    Open `C:\ProgramData\Microsoft\Windows\WlanReport\wlan-report-latest.html` and look at disconnect reasons.
3. **List nearby networks and signals:**
    ```
    netsh wlan show networks mode=bssid
    ```
4. **Check saved profiles:**
    ```
    netsh wlan show profiles
    netsh wlan delete profile name="SSID"
    ```
5. **Update or roll back the wireless driver.** Reinstall from the manufacturer if it keeps dropping.
6. **Disable power saving on the adapter.** Device Manager > adapter > Power Management > uncheck "Allow the computer to turn off this device".
7. **Enterprise Wi-Fi authentication.** Check the user's account state, the machine or user certificate (`certmgr.msc`, `certlm.msc`), the time and date, and NPS or RADIUS logs (Tier 3).
8. **Channel and interference.** If many devices in one area have trouble, report the location and times for a wireless survey.
9. **Sticky clients and roaming.** A device stuck to a far access point, shown by a low signal with a nearby stronger AP, suggests roaming settings or a driver issue.
10. **Band choice.** Try forcing 5 GHz (adapter Advanced > Preferred Band) if the 2.4 GHz band is crowded.
11. **Event logs.** Event Viewer > Applications and Services Logs > Microsoft > Windows > WLAN-AutoConfig.

## Reading signal strength

| Signal | Quality |
|--------|---------|
| 90 to 100 percent (about -50 dBm or better) | Excellent |
| 70 to 90 percent (-50 to -65 dBm) | Good |
| 50 to 70 percent (-65 to -75 dBm) | Fair, may struggle with video calls |
| Below 50 percent (-75 dBm or weaker) | Weak, expect drops |

## Common problems

| Symptom | Likely cause |
|---------|--------------|
| Connected, "No internet" | DHCP or DNS problem, captive portal, or upstream issue |
| Keeps asking for the password | Wrong credentials, expired password, or certificate issue |
| Drops every few minutes | Weak signal, driver, power saving, or roaming |
| Slow in one room | Dead spot or interference |
| Cannot see the corporate network | Wrong band support, hidden SSID, or policy |
| Works on phone, not laptop | Laptop driver or profile problem |

## Escalate if

- Several devices in one area have trouble
- Access points need repositioning, config, or replacement
- RADIUS, certificate, or policy changes are needed
