# No Internet / Cannot Connect

## Symptoms

- "No internet" or yellow triangle on the network icon
- Websites fail but some apps work
- Works for others but not this user

## Ask first

- Wired or Wi-Fi? Same location as when it last worked?
- Is anyone else near them affected?
- Internal sites, external sites, or neither?
- Any recent change: update, VPN install, new router, moved desks?

## Tier 1 steps

1. **Physical check.** Cable seated, link light on, Wi-Fi on, airplane mode off.
2. **Scope it.** Try another site, another device on the same network.
3. **Restart the adapter.** Toggle Wi-Fi off and on, or disable and enable the adapter in `ncpa.cpl`.
4. **Look at the IP.**
    ```
    ipconfig /all
    ```
    - `169.254.x.x` means no DHCP answer. Cable, Wi-Fi, or DHCP problem.
    - No default gateway means the link never fully came up.
5. **Test in layers.**
    ```
    ping 127.0.0.1
    ping <default gateway>
    ping 8.8.8.8
    ping google.com
    ```
    - Fails at the gateway: local network.
    - Works to 8.8.8.8 but not google.com: DNS.
6. **Refresh the lease and DNS.**
    ```
    ipconfig /release
    ipconfig /renew
    ipconfig /flushdns
    ```
7. **Restart the computer.** Then retest.

## Tier 2 steps

1. **Reset the network stack** (admin, then restart):
    ```
    netsh winsock reset
    netsh int ip reset
    ```
2. **Check for a proxy or VPN** hijacking traffic:
    ```
    netsh winhttp show proxy
    ```
    and Settings > Network > Proxy. Disconnect the VPN to test.
3. **Check adapter and driver** in Device Manager (`devmgmt.msc`). Look for warning icons. Roll back or update the driver.
4. **Check the route table:**
    ```
    route print
    ```
    Look for a missing `0.0.0.0` default route.
5. **Look for a firewall block or security software** with a recent change.
6. **Trace the path:**
    ```
    tracert 8.8.8.8
    pathping 8.8.8.8
    ```
7. **Test a different port or cable and a different wall jack** to separate device from infrastructure.
8. **Wi-Fi only:** see [Wi-Fi](../networking/wifi.md) and run `netsh wlan show wlanreport`.
9. **Check the Event Viewer** (System log) for DHCP-Client and NetworkProfile events.

## Verify

Browse an external site, open an internal resource, and confirm it survives a restart.

## Escalate if

- Several users or a whole floor are affected (switch, DHCP, router, ISP)
- The adapter is missing after restart or reinstall
- The gateway is unreachable from several devices
- A switch port, VLAN, or DHCP scope change is needed
