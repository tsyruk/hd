# DNS

DNS turns names (`example.com`) into IP addresses. When "the internet is down" but pinging an IP works, it is almost always DNS.

## How lookup works

1. Check the local **hosts file** and the **DNS cache**.
2. Ask the configured DNS server (usually the domain controller or the router).
3. That server answers from its own data, or asks other servers (recursion).
4. The answer is cached for its TTL.

## Record types

| Record | Purpose | Example use |
|--------|---------|-------------|
| **A** | Name to IPv4 | `server01` to `10.0.0.5` |
| **AAAA** | Name to IPv6 | Same, for IPv6 |
| **CNAME** | Alias to another name | `www` to `example.com` |
| **MX** | Mail servers | Where email for the domain goes |
| **TXT** | Text data | SPF, DKIM, DMARC, verification |
| **PTR** | IP to name (reverse) | Reverse lookup |
| **NS** | Name servers for a zone | Who is authoritative |
| **SOA** | Zone info and serial | Zone authority data |
| **SRV** | Service locations | AD uses these to find domain controllers |

## Tier 1 checks

1. Does pinging an IP work but pinging the name fail? That is DNS.
2. Flush the cache:
    ```
    ipconfig /flushdns
    ```
3. Look at the DNS servers the computer uses:
    ```
    ipconfig /all
    ```
4. Test a lookup:
    ```
    nslookup example.com
    ```
5. Test the same lookup against a public server:
    ```
    nslookup example.com 8.8.8.8
    ```
    - Works there, fails on your server: internal DNS problem.
    - Fails on both: connectivity problem or the name does not exist.
6. Restart the computer and retest.

## Tier 2 checks

1. **Look at the client DNS config:**
    ```powershell
    Get-DnsClientServerAddress
    Resolve-DnsName server01 -Server 10.0.0.10
    ```
2. **Check the hosts file** for stale or malicious entries: `C:\Windows\System32\drivers\etc\hosts`.
3. **Check the DNS suffix** (`ipconfig /all`). Short names depend on it.
4. **Register the machine** if it is missing from DNS:
    ```
    ipconfig /registerdns
    ```
5. **Check for domain controller lookups.** AD relies on SRV records:
    ```
    nslookup -type=SRV _ldap._tcp.dc._msdcs.yourdomain.com
    ```
6. **VPN and split DNS.** The VPN adapter should use internal DNS for internal names. Check `ipconfig /all` while connected, and test `nslookup internal-server`.
7. **Stale or duplicate records.** Compare the A record with the real IP. Duplicate entries from old DHCP leases cause strange behavior (server side).
8. **Mail problems.** Check MX, SPF, DKIM, DMARC:
    ```
    nslookup -type=mx example.com
    nslookup -type=txt example.com
    ```
9. **Check forwarders and server health** (needs DNS admin access):
    ```powershell
    Get-DnsServerForwarder
    Get-DnsServerZone
    ```

## Reading nslookup output

```
Server:  dc01.corp.local
Address:  10.0.0.10

Name:    www.example.com
Address:  93.184.216.34
```

- First block: which DNS server answered.
- "Non-authoritative answer": it came from a cache, not the owner of the zone. That is normal.
- "Non-existent domain" (NXDOMAIN): no such name.
- "DNS request timed out": the server did not answer.
- "Can't find server name for address": no reverse record. Usually harmless.

## Common causes

| Symptom | Cause |
|---------|-------|
| Name resolves to the wrong IP | Stale cache or old record |
| Internal sites fail only on VPN | VPN DNS not set or split DNS misconfigured |
| Only some names fail | Missing record or a filter blocking it |
| Everything by name fails | DNS server down or wrong DNS settings |
| Intermittent failures | Two DNS servers configured, one broken, or a public DNS mixed with an internal one |

!!! tip
    On domain-joined computers, point DNS only at the internal DNS servers. Mixing in 8.8.8.8 causes random failures to find AD.

## Escalate if

- Internal DNS servers are not answering
- Records need to be created or fixed
- Many users cannot resolve internal names
