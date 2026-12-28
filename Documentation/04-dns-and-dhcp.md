# 04 – DNS and DHCP

## What I configured

I configured DNS and DHCP as the core network services for the `FINAL.LOCAL` lab. DHCP provides address configuration to clients, while DNS allows domain systems and services to be found by name.

I also configured `ADC` as the DHCP failover partner and created two address records for `www.final.local` to practise DNS Round Robin.

## DHCP scope

The scope values recorded for the lab are:

| Setting | Configuration |
|---|---|
| Start address | `192.168.1.40` |
| End address | `192.168.1.230` |
| Excluded range | `192.168.1.80` – `192.168.1.85` |
| Lease duration | 10 days |
| Failover partner | `ADC` |

The excluded range is reserved from dynamic allocation by this scope. Reservation details and the DHCP option values were not retained in the project notes.

### DHCP failover

I configured `ADC` as the DHCP failover partner. The exact relationship settings still need to be checked on the servers:

- Relationship name.
- Failover mode: Load Balance or Hot Standby.
- Load-balance percentage or standby role.
- State-switched interval.
- Current relationship state and last communication status.

The presence of a configured partner does not, by itself, prove that failover is healthy or that clients can continue receiving leases during an outage. I will only describe it as tested high availability after checking the relationship and performing a controlled test.

## DNS records and Round Robin

I configured DNS records for:

`www.final.local`

| Record name | Type | Address |
|---|---|---|
| `www.final.local` | A | `192.168.1.2` |
| `www.final.local` | A | `192.168.1.3` |

With multiple A records for the same hostname, DNS can return the addresses in a rotating order. This is useful for demonstrating basic DNS-based response distribution.

DNS Round Robin is not a health-aware load balancer: it does not check whether either web server is available before returning its address. It should not be described as automatic application failover.

The zone type, replication scope, record TTL, and exact record creation method were not captured.

## Commands I would use to check the configuration

Run these from a domain-connected client or an administrative server, as appropriate.

**Check the client's full network configuration**
```cmd
ipconfig /all
```

**Renew a test client's DHCP lease**

Only do this on a test client where a temporary loss of network connectivity is acceptable.

```cmd
ipconfig /release
ipconfig /renew
```

**Query DNS**
```cmd
nslookup www.final.local
nslookup FINAL.LOCAL
```

Repeated queries may help show the Round Robin response order. Resolver caching can affect the results, so one response is not enough to prove rotation.

**Clear the local DNS cache**
```cmd
ipconfig /flushdns
```

**Inspect DHCP scopes and leases**

Run on a DHCP server with the DHCP PowerShell module installed:

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4ExclusionRange -ScopeId 192.168.1.0
Get-DhcpServerv4Lease -ScopeId 192.168.1.0
```

The scope ID must be confirmed in the DHCP console first. The example above assumes the scope ID is `192.168.1.0`.

**Inspect DHCP failover**
```powershell
Get-DhcpServerv4Failover
```

**Inspect DNS records**
```powershell
Get-DnsServerResourceRecord -ZoneName "FINAL.LOCAL"
Get-DnsServerResourceRecord -ZoneName "FINAL.LOCAL" -Name "www"
```

The second command assumes the `www` record is in the `FINAL.LOCAL` zone.

## Validation checklist

- [ ] Confirm the DHCP scope exists and is active.
- [ ] Confirm the excluded range and 10-day lease.
- [ ] Check that a test client receives an address from the intended scope.
- [ ] Check the DNS server and other options received by the client.
- [ ] Confirm `ADC` is listed as the failover partner.
- [ ] Record the failover mode and relationship state.
- [ ] Confirm both `www.final.local` A records exist.
- [ ] Test name resolution from a domain client.
- [ ] Save the actual results and note any errors.

## Troubleshooting notes

| Symptom | First things I would check |
|---|---|
| Client receives an APIPA address (`169.254.x.x`) | VMware network attachment, DHCP service, scope activation, and client-to-server connectivity |
| Client receives an unexpected address | Scope range, exclusions, reservations, and other DHCP servers on the same network |
| Domain names do not resolve | Client DNS settings, DNS service, zone records, and connectivity to the DNS server |
| `www.final.local` returns an unexpected address | A records, resolver cache, and which DNS server answered |
| DHCP failover is unhealthy | Relationship settings, server connectivity, time synchronization, and DHCP event logs |

## Details still to confirm

- DHCP scope name and confirmed scope ID.
- DHCP options, including DNS servers and router option.
- DHCP failover mode and current relationship state.
- DNS zone type and replication scope.
- A-record TTL and whether the records are static.
- Identity of `192.168.1.1`, which was listed as a gateway in the original lab brief but has not been identified.

---

**Environment:** `FINAL.LOCAL` · VMware Host-Only · `192.168.1.0/24`  
**Related documentation:** [Infrastructure Overview](01-infrastructure-overview.md) · [Active Directory](02-active-directory.md)
