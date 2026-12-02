# VPN and Remote Access

## Symptoms

- Cannot connect, connects but cannot reach anything, keeps dropping, extremely slow, RDP will not connect

## Ask first

- Exact error and which VPN client?
- Does normal internet work without the VPN?
- Home, public Wi-Fi, hotspot, or hotel?
- Did it work before? What changed (password, MFA, update, new router)?

## Tier 1 steps

1. **Confirm normal internet works** without the VPN. A VPN cannot fix no internet.
2. **Check credentials and MFA.** Expired password or an unanswered MFA prompt is the top cause.
3. **Check date, time, and time zone** on the device. Certificate-based VPNs fail when the clock is wrong.
4. **Close and reopen the client,** then restart the computer.
5. **Try another network** (phone hotspot). If it works there, the home router, ISP, or public network is blocking it.
6. **Check for a software conflict** such as a second VPN or security tool.
7. **Reinstall or update the client** if nothing else works.

## Tier 2 steps

1. **Connected but cannot reach resources.** Test by IP and by name.
    ```
    ping <internal IP>
    nslookup internal-server
    ```
    - Works by IP, fails by name: DNS over the VPN. Check DNS servers on the VPN adapter in `ipconfig /all`.
2. **Check split tunnel and routes.**
    ```
    route print
    ```
    Confirm routes to the internal subnets point to the VPN adapter.
3. **Check for an overlapping subnet.** Home networks using the same range as the office (like 192.168.1.x) break routing. Change the home range or use a different design.
4. **Check certificates.** Machine and user cert present and valid (`certmgr.msc` for user, `certlm.msc` for machine).
5. **Look at the client logs** and the Event Viewer for connection errors.
6. **Check the VPN server and firewall logs** for the user (needs access, or ask Tier 3).
7. **Check account state.** Account locked, disabled, or not in the VPN group.
8. **RDP issues.** Test the port:
    ```powershell
    Test-NetConnection <host> -Port 3389
    ```
    Confirm Remote Desktop is enabled, the user is in the Remote Desktop Users group, and the firewall allows it.
9. **MTU or fragmentation issues** (connects but is very slow or large pages fail). Test:
    ```
    ping <host> -f -l 1400
    ```
    Lower the length until it succeeds, and report the number.

## Verify

Connect, reach an internal resource by name, and stay connected for several minutes while doing real work.

## Escalate if

- Many users cannot connect (gateway, firewall, or certificate issue)
- VPN configuration, certificates, or access groups need changes
- Logs point to server or policy rules
