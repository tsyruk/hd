# Connectivity Troubleshooting

A repeatable method for any "I cannot reach X" problem.

## Step 0: Define the failure

- What are they trying to reach (name, IP, app, port)?
- Is it everything, or only some destinations?
- Wired, Wi-Fi, or VPN?
- Works from another device on the same network?

## Step 1: Layered test

Run these in order. The first one that fails tells you where to look.

| Test | Command | If it fails |
|------|---------|-------------|
| Local stack | `ping 127.0.0.1` | Network stack problem. Reset it |
| Own IP | `ping <your IP>` | Adapter problem |
| Gateway | `ping <default gateway>` | Cable, Wi-Fi, VLAN, switch port, or wrong IP |
| Outside, by IP | `ping 8.8.8.8` | Router, ISP, or firewall |
| Outside, by name | `ping google.com` | DNS |
| Specific port | `Test-NetConnection host -Port 443` | Firewall, service down, or wrong host |
| The app | Open it | App, certificate, or proxy problem |

## Step 2: Gather details

```
ipconfig /all
route print
netstat -ano
```

Check: IP in the right range, gateway present, DNS set, a default route on `0.0.0.0`.

## Step 3: Trace the path

```
tracert 8.8.8.8
pathping 8.8.8.8
```

- The last hop that responds shows where traffic stops.
- `* * *` in the middle is often normal (hops that ignore ICMP). It matters only if everything after it also fails.
- Large jumps in time show where delay starts.

## Step 4: Check the port

```powershell
Test-NetConnection mailserver.example.com -Port 25
Test-NetConnection fileserver -Port 445
Test-NetConnection printserver -Port 9100
```

- `TcpTestSucceeded : True`: reachable.
- `False`: blocked, service not listening, or wrong address.

## Step 5: Check filters in the way

- **Local firewall:** `Get-NetFirewallProfile`, and Windows Security.
- **Proxy:** `netsh winhttp show proxy` and Settings > Network > Proxy.
- **VPN:** disconnect and test.
- **Hosts file:** `C:\Windows\System32\drivers\etc\hosts` overriding names.
- **Security software** web filters.

## Step 6: Speed and quality problems

| Symptom | Check |
|---------|-------|
| Slow everything | Speed test, other devices, bandwidth hogs, Wi-Fi signal |
| Slow only one site | That site, DNS, proxy, route |
| Choppy calls | Packet loss and jitter. `ping -n 50 host`, wired test, QoS |
| Slow only on VPN | Split tunnel, VPN capacity, MTU |
| Slow file copy over WAN | Latency, SMB over VPN, bandwidth |

```
ping -n 50 8.8.8.8
```

Under 1 percent loss is acceptable. A few percent hurts calls.

## Step 7: MTU problems

If small things work but large pages or transfers fail (often on VPN), test the packet size:

```
ping 8.8.8.8 -f -l 1472
```

- "Packet needs to be fragmented" means lower the size until it works. Report the working size plus 28.

## Common patterns

| What you see | Meaning |
|--------------|---------|
| Ping works, browsing fails | DNS, proxy, or firewall |
| Name works, IP does not | Unusual. Check routing or filters |
| Intermittent loss | Bad cable, weak Wi-Fi, flapping port, or duplicate IP |
| Works on guest Wi-Fi, not corporate | Authentication, VLAN, or policy |
| One office only | Local switch, router, circuit, or ISP |
| Everyone offsite | VPN gateway or ISP |

## Document it

Include: failing test, where it stopped, `ipconfig /all` output, `tracert` result, and what you tried. That is exactly what Tier 3 needs. See [Escalation](../ticket-documentation/escalation.md).
