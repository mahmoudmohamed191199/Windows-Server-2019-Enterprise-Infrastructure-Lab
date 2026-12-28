# 02 – Active Directory Domain Services

## What I set up

I created the `FINAL.LOCAL` domain and used Active Directory to organize the lab's users by department. I also added a second Domain Controller and enabled Active Directory Recycle Bin.

The aim was to practise the basic administration tasks behind a domain environment: creating the directory structure, managing users and groups, and adding another server that can provide domain services.

## Domain layout

| Component | Hostname | IPv4 address | Purpose |
|---|---|---|---|
| Primary Domain Controller | `PDC` | `192.168.1.2/24` | Initial Domain Controller for `FINAL.LOCAL` |
| Additional Domain Controller | `ADC` | `192.168.1.3` | Additional Domain Controller |
| Domain | — | — | `FINAL.LOCAL` |
| Virtual network | — | `192.168.1.0/24` | VMware Host-Only |

The original lab brief listed `192.168.1.1` as a default gateway, but I have not confirmed which device used that address. The subnet mask and DNS client settings configured on ADC should also be checked before treating them as confirmed values.

## Organizational Units

I created four departmental OUs:

```text
FINAL.LOCAL
├── HR
├── Sales
├── Dev
└── IT
```

This keeps departmental objects organized and provides a structure for applying policies or delegating administration later.

## Users and security groups

I created user accounts and separate departmental groups, then added the relevant users to their department's group.

| Department | OU | Users | Group |
|---|---|---|---|
| Human Resources | `HR` | Created | Created |
| Sales | `Sales` | Created | Created |
| Development | `Dev` | Created | Created |
| IT | `IT` | Created | Created |

I have not included account names or group names because they were not retained in the project notes. I would rather leave those details out than publish invented names.

## Additional Domain Controller

I promoted `ADC` as an Additional Domain Controller for `FINAL.LOCAL`.

Having a second DC gives the domain another server that can provide directory and authentication services. It also introduces an important operational requirement: replication between the two DCs needs to be healthy. Adding the server alone does not prove that replication is working correctly.

### Checks to run

Run these from an elevated Command Prompt on a Domain Controller:

**Find a Domain Controller for the domain**
```cmd
nltest /dsgetdc:FINAL.LOCAL
```

**Run the Domain Controller diagnostic tests**
```cmd
dcdiag /v
```

**Review the replication summary**
```cmd
repadmin /replsummary
```

**Inspect replication partners and their last results**
```cmd
repadmin /showrepl
```

From a domain-joined Windows client, check its secure channel in PowerShell:

```powershell
Test-ComputerSecureChannel -Verbose
```

These are validation steps, not recorded passing results. When I run them against the lab, I can add the date, machine, output, and any issue found.

## Active Directory Recycle Bin

I enabled Active Directory Recycle Bin in the lab. It helps recover deleted directory objects without relying only on a traditional authoritative restore.

The feature's state can be checked from a Domain Controller with the Active Directory PowerShell module:

```powershell
Get-ADOptionalFeature -Filter 'Name -eq "Recycle Bin Feature"' |
    Select-Object Name, EnabledScopes
```

## Implementation record

| Task | Status |
|---|---|
| Create the `FINAL.LOCAL` domain on `PDC` | Completed |
| Create the `HR`, `Sales`, `Dev`, and `IT` OUs | Completed |
| Create departmental user accounts | Completed |
| Create departmental security groups | Completed |
| Add users to their corresponding groups | Completed |
| Promote `ADC` as an Additional Domain Controller | Completed |
| Enable Active Directory Recycle Bin | Completed |
| Capture `dcdiag` output | Not yet recorded |
| Capture `repadmin` output | Not yet recorded |
| Verify DC discovery and client secure channel | Not yet recorded |

The completed items reflect the implementation reported for this lab. The remaining items are checks that have not yet been documented; they do not mean the configuration has failed.

## Notes from an administrator's point of view

- Use security groups to assign access instead of managing permissions user by user.
- Keep privileged accounts separate from everyday user accounts.
- Check DNS client settings when troubleshooting domain logon and DC discovery.
- Check replication health before assuming that changes made on one DC have reached the other.
- Do not publish passwords, recovery keys, or personal user information in the repository.

## Related documentation

[Infrastructure Overview](01-infrastructure-overview.md) · [Group Policy and Security](03-group-policy-and-security.md) · [DNS and DHCP](04-dns-and-dhcp.md)
