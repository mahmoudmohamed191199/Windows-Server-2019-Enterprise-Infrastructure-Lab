# 03 – Active Directory Domain Services (AD DS)

> **Project:** Windows Server 2019 – Enterprise Infrastructure Lab  
> **Domain:** `FINAL.LOCAL`  
> **Environment:** VMware Workstation – Host-Only Network

## 1. Overview

This section documents the Active Directory Domain Services implementation in the lab. The goal was to build a centralized identity and authentication environment for a small enterprise, organize users by department, and add a second domain controller.

The lab includes:
- A new Active Directory domain.
- Department-based Organizational Units (OUs).
- Departmental user accounts and security groups.
- An additional Domain Controller.
- Active Directory Recycle Bin.

## 2. Lab topology

| Component | Hostname | IPv4 address | Function |
|---|---|---:|---|
| Primary Domain Controller | `PDC` | `192.168.1.2/24` | Initial Domain Controller for `FINAL.LOCAL` |
| Additional Domain Controller | `ADC` | `192.168.1.3` | Additional Domain Controller |
| Domain | — | — | `FINAL.LOCAL` |
| Virtual network | — | `192.168.1.0/24` | VMware Host-Only |

**Network note:** The original lab configuration listed `192.168.1.1` as the default gateway, but its device identity has not been confirmed. It is intentionally not described as a router or host adapter here. The subnet mask and DNS client settings for `ADC` should also be verified from the VM configuration before being documented as confirmed values.

## 3. Active Directory logical structure

The domain was organized into four departmental Organizational Units:

```text
FINAL.LOCAL
├── HR
├── Sales
├── Dev
└── IT
```

This OU layout provides a clear administrative boundary for departmental objects and a structure that can be used when linking department-specific Group Policies.

### Departmental accounts and groups

User accounts and separate departmental groups were created, and the relevant users were added to their corresponding groups.

| Department | OU | Departmental users | Departmental group |
|---|---|---|---|
| Human Resources | `HR` | Created | Created |
| Sales | `Sales` | Created | Created |
| Development | `Dev` | Created | Created |
| IT | `IT` | Created | Created |

The exact account names, group names, group scopes, and membership list were not included in the project notes. They are therefore not invented in this document.

## 4. Additional Domain Controller

The server named `ADC` was promoted as an Additional Domain Controller for the existing `FINAL.LOCAL` domain.

Adding another Domain Controller provides an additional instance of directory services and can improve the availability of authentication and directory operations. The presence of a second DC alone does not prove that replication is healthy; replication status should be checked on the running lab.

### Recommended verification

Run these commands from an elevated Command Prompt on a domain controller:

**Check which Domain Controller the machine discovers**
```cmd
nltest /dsgetdc:FINAL.LOCAL
```

**Run Domain Controller diagnostics**
```cmd
dcdiag /v
```

**Summarize Active Directory replication**
```cmd
repadmin /replsummary
```

**Inspect replication partners and results**
```cmd
repadmin /showrepl
```

**Check domain secure channel from a domain-joined Windows client (PowerShell)**
```powershell
Test-ComputerSecureChannel -Verbose
```

Record the date, machine on which each command was run, and any errors or warnings. Only report a test as successful after checking its actual output.

## 5. Active Directory Recycle Bin

Active Directory Recycle Bin was enabled in the lab.

The feature helps administrators recover deleted Active Directory objects without relying solely on a traditional authoritative restore. Recovery capabilities depend on the object's state and the feature's lifecycle behavior.

For a stronger operational record, verify that the feature is enabled in Active Directory Administrative Center or with the Active Directory PowerShell module:

```powershell
Get-ADOptionalFeature -Filter 'Name -eq "Recycle Bin Feature"' |
    Select-Object Name, EnabledScopes
```

## 6. Implementation record

| Task | Lab status |
|---|---|
| Create the `FINAL.LOCAL` domain on `PDC` | Completed |
| Create the `HR`, `Sales`, `Dev`, and `IT` OUs | Completed |
| Create departmental user accounts | Completed |
| Create departmental groups | Completed |
| Add users to their corresponding groups | Completed |
| Promote `ADC` as an Additional Domain Controller | Completed |
| Enable Active Directory Recycle Bin | Completed |
| Capture and record `dcdiag` output | Not yet documented |
| Capture and record `repadmin` output | Not yet documented |
| Verify DC discovery and client secure channel | Not yet documented |

> The completed items reflect the implementation details reported for this lab. The remaining items are evidence and validation steps that have not yet been recorded in this repository; they should not be interpreted as proof that the configuration failed.

## 7. Operational considerations

- Use departmental groups to assign access rather than granting permissions individually wherever possible.
- Keep privileged administrative accounts separate from ordinary user accounts.
- Apply and test Group Policy at the appropriate OU or domain scope; see [Group Policy and Account Security](03-group-policy-and-security.md).
- Verify DNS client settings and AD replication when troubleshooting domain logon or directory issues.
- Do not publish real passwords, recovery keys, private user information, or sensitive screenshots in this repository.

## 8. Related documentation

- [Infrastructure Overview](01-infrastructure-overview.md)
- [Group Policy and Account Security](03-group-policy-and-security.md)
- [DNS and DHCP](04-dns-and-dhcp.md)
