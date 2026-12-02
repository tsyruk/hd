# Ports and Subnets

## Common ports

| Port | Protocol | Use |
|------|----------|-----|
| 20, 21 | FTP | File transfer (unencrypted) |
| 22 | SSH, SFTP | Secure shell and file transfer |
| 23 | Telnet | Insecure remote shell |
| 25 | SMTP | Mail sending between servers |
| 53 | DNS | Name resolution (UDP and TCP) |
| 67, 68 | DHCP | Address assignment (UDP) |
| 69 | TFTP | Simple file transfer (network boot, device configs) |
| 80 | HTTP | Web |
| 88 | Kerberos | AD authentication |
| 110 | POP3 | Mail download |
| 123 | NTP | Time sync (UDP) |
| 135 | RPC | Remote procedure calls |
| 137, 138, 139 | NetBIOS | Legacy name and file sharing |
| 143 | IMAP | Mail |
| 161, 162 | SNMP | Device monitoring |
| 389 | LDAP | Directory queries |
| 443 | HTTPS | Secure web |
| 445 | SMB | Windows file and printer sharing |
| 465, 587 | SMTP (secure) | Mail submission |
| 514 | Syslog | Logging |
| 636 | LDAPS | Secure LDAP |
| 993 | IMAPS | Secure IMAP |
| 995 | POP3S | Secure POP3 |
| 1433 | SQL Server | Database |
| 3306 | MySQL | Database |
| 3389 | RDP | Remote Desktop |
| 5985, 5986 | WinRM | PowerShell remoting |
| 9100 | JetDirect | Raw network printing |

Test a port from Windows:

```powershell
Test-NetConnection server -Port 445
```

## Private ranges and special addresses

| Range | Notes |
|-------|-------|
| `10.0.0.0 - 10.255.255.255` | Private, large networks |
| `172.16.0.0 - 172.31.255.255` | Private, medium |
| `192.168.0.0 - 192.168.255.255` | Private, home and small office |
| `169.254.0.0 - 169.254.255.255` | APIPA, no DHCP |
| `127.0.0.0 - 127.255.255.255` | Loopback |
| `224.0.0.0 - 239.255.255.255` | Multicast |

## Subnet cheat sheet

| CIDR | Subnet mask | Usable hosts |
|------|-------------|--------------|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /20 | 255.255.240.0 | 4,094 |
| /22 | 255.255.252.0 | 1,022 |
| /23 | 255.255.254.0 | 510 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

**Usable hosts** = 2^(host bits) minus 2 (network and broadcast addresses).

### Are two addresses on the same network?

Example: `192.168.1.20/24` and `192.168.2.30/24`

- /24 means the first three numbers are the network.
- `192.168.1` vs `192.168.2` are different networks, so they need a router to talk.

### Quick example

`10.0.5.77/26`

- /26 uses blocks of 64 in the last number: 0-63, 64-127, 128-191, 192-255.
- 77 falls in 64-127, so the network is `10.0.5.64`, the broadcast is `10.0.5.127`, and usable addresses are `.65` to `.126`.

## Protocol quick facts

| Protocol | Notes |
|----------|-------|
| **TCP** | Reliable, connection-based (web, email, file transfer) |
| **UDP** | Fast, no guarantee (DNS, DHCP, voice, video) |
| **ICMP** | Ping and error messages |
| **ARP** | Maps IP to MAC on the local network |
| **HTTP / HTTPS** | Web, HTTPS encrypts with TLS |
| **SMB** | Windows file and printer sharing |
| **RDP** | Remote Desktop |
| **SSH** | Secure remote command line |
| **SNMP** | Monitoring network gear |

## Network devices

| Device | Role |
|--------|------|
| Switch | Connects devices in a LAN (layer 2) |
| Router | Connects networks and routes (layer 3) |
| Firewall | Filters traffic |
| Access point | Provides Wi-Fi |
| Modem | Connects to the ISP |
| Load balancer | Spreads traffic across servers |
| Patch panel | Organized cable terminations |

## Cable and light basics

| Item | Notes |
|------|-------|
| Cat5e | Up to 1 Gbps |
| Cat6 | Up to 10 Gbps over short runs |
| Max Ethernet run | 100 meters |
| Link light off | No link: cable, port, or device |
| Link light on, no activity | Linked, no traffic |
| Straight-through cable | Normal device to switch |
