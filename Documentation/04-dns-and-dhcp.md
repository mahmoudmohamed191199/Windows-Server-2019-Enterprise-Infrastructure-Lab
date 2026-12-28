# 04 – DNS and DHCP

## DHCP scope
| Setting | Value |
|---|---|
| Scope start | `192.168.1.40` |
| Scope end | `192.168.1.230` |
| Excluded range | `192.168.1.80`–`192.168.1.85` |
| Lease duration | 10 days |

DHCP failover was configured with the additional Windows Server Core server (`ADC`) as the partner, according to the lab requirements.

## DNS
DNS Round Robin was configured for `www.final.local` using:
- `192.168.1.2`
- `192.168.1.3`

## To verify / add later
- DHCP failover mode (load balance or hot standby), state-switched settings, and partner relationship.
- DNS zone type, record type, TTL, and name resolution tests.
- Whether `192.168.1.1` was configured as the DHCP router option and what device owned that address.
