# DHCP

DHCP automatically gives devices an IP address, subnet mask, gateway, and DNS servers.

## How it works (DORA)

1. **Discover**: the client broadcasts "I need an address".
2. **Offer**: a DHCP server offers one.
3. **Request**: the client asks for that address.
4. **Acknowledge**: the server confirms. The lease starts.

Clients try to renew at half of the lease time.

## What clients end up with

```
IPv4 Address . . . : 192.168.1.45
Subnet Mask  . . . : 255.255.255.0
Default Gateway  . : 192.168.1.1
DHCP Server  . . . : 192.168.1.1
DNS Servers  . . . : 192.168.1.10
Lease Obtained . . : ...
Lease Expires  . . : ...
```

Find these with `ipconfig /all`.

## Key terms

| Term | Meaning |
|------|---------|
| **Scope** | Range of addresses the server hands out |
| **Lease** | How long a device may keep an address |
| **Reservation** | Always give this MAC the same IP |
| **Exclusion** | Addresses the server must not hand out (printers, servers) |
| **Options** | Extra settings: gateway, DNS, domain name |
| **APIPA** | `169.254.x.x` self-assigned address when no DHCP answer arrives |
| **Relay (IP helper)** | Forwards DHCP requests across subnets |

## Tier 1 steps

1. Run `ipconfig /all`. Is the address `169.254.x.x`? DHCP did not answer.
2. Check the cable or Wi-Fi connection and try another port or network.
3. Renew:
    ```
    ipconfig /release
    ipconfig /renew
    ```
4. Restart the computer.
5. Test another device on the same port or network. If it also fails, report a possible DHCP or switch issue with the affected area.

## Tier 2 steps

1. **Check the adapter is set to automatic.** `ncpa.cpl` > adapter > Properties > IPv4 > Obtain an IP address automatically. Or:
    ```powershell
    Get-NetIPInterface | Select InterfaceAlias, Dhcp
    ```
2. **Check the DHCP Client service** is running:
    ```powershell
    Get-Service Dhcp
    ```
3. **Check events.** Event Viewer > System, source Dhcp-Client.
4. **Wrong IP range (not 169.254).** A rogue DHCP server (home router plugged into the network) hands out the wrong gateway and DNS. Compare the DHCP Server address in `ipconfig /all` to the real one.
5. **Duplicate IP address.** Windows warns "There is an IP address conflict". Find the other device by MAC with `arp -a`. Look for static IPs inside the DHCP range.
6. **Scope exhausted.** On the server (needs rights):
    ```powershell
    Get-DhcpServerv4Scope
    Get-DhcpServerv4ScopeStatistics
    Get-DhcpServerv4Lease -ScopeId 192.168.1.0
    ```
    High usage means leases need cleaning up, a shorter lease time on guest networks, or a bigger scope.
7. **Wrong VLAN or missing relay.** A port on the wrong VLAN gets the wrong range or none. Check the switch port and IP helper (Tier 3).
8. **Static IP needed?** Prefer a **reservation** by MAC, not a manual static address on the device.
9. **Test with a capture.** Wireshark filter `dhcp` or `bootp` shows whether the Discover goes out and an Offer comes back.

## Verify

`ipconfig /all` shows a valid address, gateway, and DNS. The lease dates are current. Internet and internal resources work.

## Common problems

| Symptom | Likely cause |
|---------|--------------|
| `169.254.x.x` on one device | Cable, port, adapter, or client problem |
| `169.254.x.x` on many devices | DHCP server down, scope full, or switch or relay problem |
| Right range but no internet | Wrong gateway or DNS in the scope |
| Gets a wrong range | Rogue DHCP server |
| IP changes and printer or app breaks | Needs a reservation |
| IP conflict warning | Static IP overlapping the DHCP range |

## Escalate if

- Several users get `169.254.x.x`
- Scope, reservation, or relay changes are needed
- A rogue DHCP server is suspected
