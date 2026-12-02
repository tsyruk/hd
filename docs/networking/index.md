# Networking

DNS, DHCP, and connectivity, from fundamentals to Tier 2 troubleshooting.

| Page | What is in it |
|------|---------------|
| [DNS](dns.md) | How name lookup works, record types, troubleshooting |
| [DHCP](dhcp.md) | How addresses are assigned, APIPA, lease problems |
| [Connectivity](connectivity.md) | Layered method, tools, common failure patterns |
| [Wi-Fi](wifi.md) | Signal, bands, roaming, enterprise Wi-Fi issues |
| [Ports and Subnets](../quick-reference/ports-subnets.md) | Cheat sheet |

## Core concepts

| Term | Plain meaning |
|------|---------------|
| **IP address** | A device's address on a network |
| **Subnet mask** | Says which addresses are local |
| **Default gateway** | The router, the way out to other networks |
| **DNS** | Turns names into IP addresses |
| **DHCP** | Hands out IP settings automatically |
| **MAC address** | Hardware address of a network card |
| **NAT** | Lets many private devices share one public IP |
| **VLAN** | Logical separation of a network |
| **Switch** | Connects devices on the same network |
| **Router** | Connects different networks |
| **Firewall** | Allows or blocks traffic by rules |
| **VPN** | Encrypted tunnel to another network |
| **Proxy** | Server that web traffic passes through |
| **Latency** | Delay, measured in ms |
| **Bandwidth** | How much data per second |
| **Packet loss** | Data that never arrives |

## What happens when you open a website

1. The computer checks its DNS cache, then asks the DNS server for the IP.
2. It compares the IP with its own subnet. Not local, so it sends traffic to the **default gateway**.
3. The router forwards it through NAT to the internet.
4. A connection opens (TCP handshake, then TLS for HTTPS).
5. The page comes back.

If you know the steps, you know where it can break.

## The OSI model for support

| Layer | What it means for you | Typical test |
|-------|----------------------|--------------|
| 1 Physical | Cable, link light, Wi-Fi radio | Swap the cable, check lights |
| 2 Data link | MAC, switch port, VLAN, Wi-Fi association | `arp -a`, check the port |
| 3 Network | IP, subnet, gateway, routing | `ipconfig`, `ping`, `tracert` |
| 4 Transport | TCP and UDP ports | `Test-NetConnection -Port` |
| 5-7 Application | DNS, HTTP, email, apps | `nslookup`, browser, app logs |

Troubleshoot from the bottom up or the top down, but do it in order.

## Private ranges and special addresses

| Range | Notes |
|-------|-------|
| `10.0.0.0/8` | Large private networks |
| `172.16.0.0/12` | Medium private networks |
| `192.168.0.0/16` | Home and small office |
| `169.254.0.0/16` | **APIPA**, no DHCP reply |
| `127.0.0.1` | Loopback (this computer) |

## Quick diagnosis by symptom

| Symptom | Likely area |
|---------|-------------|
| `169.254.x.x` address | DHCP or physical link |
| Can ping IP, cannot ping name | DNS |
| Can reach gateway, not internet | Router, ISP, or firewall |
| Cannot reach gateway | Local link, VLAN, or switch port |
| One site fails, others work | That site, DNS, or a filter |
| Slow only on VPN | Split tunnel, MTU, or VPN capacity |
| Works wired, fails on Wi-Fi | Wi-Fi signal, band, or auth |
| Works for one user, not another on the same PC | Profile, proxy, or permissions |
