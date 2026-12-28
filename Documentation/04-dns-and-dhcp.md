# 04 – DNS and DHCP

## 1. Overview

DNS and DHCP provide the core network services required by domain-joined systems. In this lab, DNS was configured for the `FINAL.LOCAL` environment, while DHCP supplied IPv4 configuration to client devices from a defined scope.

The additional domain controller (`ADC`) was configured as the DHCP failover partner. The precise failover mode and partner state are not included in the recorded project details and remain items to verify.

## 2. DHCP Scope

The recorded DHCP scope configuration is:

| Setting | Value |
|---|---|
| Scope start address | `192.168.1.40` |
| Scope end address | `192.168.1.230` |
| Excluded range | `192.168.1.80` – `192.168.1.85` |
| Lease duration | 10 days |
| DHCP failover partner | `ADC` |

The exclusion range prevents the DHCP server from leasing those addresses dynamically. The exact reservation list and DHCP option values were not captured.

### DHCP address allocation

The scope covers the configured range except for the excluded addresses. A client connected to the lab network can obtain its IPv4 configuration from DHCP, provided the server is authorized, the scope is active, and the client is on the appropriate network.

### DHCP failover

DHCP failover was configured with `ADC` as the partner server.

The following settings should be checked in the DHCP console before documenting them as facts:

- Failover relationship name.
- Mode: Load Balance or Hot Standby.
- Load-balance percentage or standby role, as applicable.
- State-switched interval and any shared-secret configuration.
- Current relationship state and last communication status.

Do not describe the environment as providing tested DHCP high availability until the partner relationship and failover behavior have been verified.

## 3. DNS Configuration

DNS was configured to support name resolution in the domain environment.

### DNS Round Robin

Round Robin was configured for the host name:

`www.final.local`

The two recorded IPv4 addresses are:

| Host name | Address |
|---|---|
| `www.final.local` | `192.168.1.2` |
| `www.final.local` | `192.168.1.3` |

With multiple address records for the same name, DNS can rotate the order of returned records across queries. DNS Round Robin is a basic response-distribution mechanism; it does not monitor server health and should not be described as application load balancing or automatic failover.

The DNS zone type, record TTL, and exact record creation method were not captured.

## 4. Configuration and Validation Commands

Run these commands from a domain-connected Windows client or an administrative server as appropriate.

### Inspect the client network configuration

```cmd
ipconfig /all
```

### Request a DHCP lease refresh

```cmd
ipconfig /release
ipconfig /renew
```

Use these commands only on a test client where a temporary loss of network connectivity is acceptable.

### Check DNS resolution

```cmd
nslookup www.final.local
nslookup FINAL.LOCAL
```

Repeat the `www.final.local` query several times if you want to observe whether the returned address order changes. Response order can vary due to resolver caching and client behavior, so a single response does not prove Round Robin operation.

### Clear the local DNS resolver cache

```cmd
ipconfig /flushdns
```

### PowerShell: inspect DHCP scopes

Run on a DHCP server with the DHCP PowerShell module installed:

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4ExclusionRange -ScopeId 192.168.1.0
Get-DhcpServerv4Lease -ScopeId 192.168.1.0
```

The actual scope ID should be confirmed from the DHCP console before running scope-specific commands.

### PowerShell: inspect DHCP failover

```powershell
Get-DhcpServerv4Failover
```

### PowerShell: inspect DNS records

Run on a DNS server with the DnsServer module available:

```powershell
Get-DnsServerResourceRecord -ZoneName "FINAL.LOCAL"
Get-DnsServerResourceRecord -ZoneName "final.local" -Name "www"
```

The second command assumes the `www` record is stored in the `FINAL.LOCAL` zone; confirm the actual zone and record name first.

## 5. Validation Checklist

- [ ] Confirm the DHCP scope is present and active.
- [ ] Confirm the exclusion range is configured.
- [ ] Confirm the lease duration is 10 days.
- [ ] Confirm a test client receives an address from the intended scope.
- [ ] Confirm the client receives the intended DNS server and other DHCP options.
- [ ] Confirm `ADC` appears as the configured DHCP failover partner.
- [ ] Record the actual DHCP failover mode and relationship state.
- [ ] Confirm the `www.final.local` DNS records point to both recorded addresses.
- [ ] Test name resolution from a domain client.
- [ ] Record actual command output and any issues found.

## 6. Troubleshooting Notes

| Symptom | Checks |
|---|---|
| Client receives an APIPA address (`169.254.x.x`) | Check virtual network attachment, DHCP service, scope activation, and whether the client can reach the DHCP server. |
| Client receives an unexpected address | Check scope boundaries, exclusions, reservations, and other DHCP servers on the same network. |
| Domain names do not resolve | Check client DNS settings, DNS service status, zone contents, and network connectivity to the DNS server. |
| `www.final.local` returns an unexpected address | Inspect the A records, resolver cache, and the DNS server queried by the client. |
| DHCP failover shows an unhealthy state | Inspect the relationship configuration, server connectivity, time synchronization, and DHCP event logs. |

## 7. Outstanding Details

The following details are intentionally left open until checked on the original servers:

- DHCP scope ID and scope name.
- DHCP options, including router and DNS server options.
- DHCP failover mode and relationship state.
- DNS zone type and replication scope.
- DNS record TTL and whether the records are static.
- Confirmed identity of `192.168.1.1`; it was listed in the lab brief as a gateway but has not been identified.

---

**Environment:** `FINAL.LOCAL` · VMware Host-Only · `192.168.1.0/24`  
**Related documents:** [Infrastructure Overview](01-infrastructure-overview.md) · [Active Directory](02-active-directory.md)
