# 03 – Group Policy and Account Security

## 1. Overview

This document describes the Group Policy and account-security controls configured in the Windows Server 2019 lab.

Group Policy was used to apply centralized settings to domain users and computers instead of configuring each machine individually. The policies covered password requirements, account lockout, remote support, Remote Desktop, and restrictions on selected Windows features.

> **Documentation note:** The settings below reflect the lab configuration recorded for this project. Exact GPO display names, links, Organizational Unit scope, security-filtering entries, and test evidence have not yet been recorded. They are intentionally not invented.

## 2. Password Policy

The domain password policy was configured with the following values:

| Setting | Configured value |
|---|---:|
| Maximum password age | 60 days |
| Minimum password length | 6 characters |
| Password complexity | Enabled |
| Enforce password history | 3 passwords |

### Purpose

- **Maximum password age:** defines how long a password can remain in use before it must be changed.
- **Minimum password length:** sets the minimum number of characters accepted.
- **Password complexity:** requires passwords to meet Windows complexity rules.
- **Password history:** prevents immediate reuse of the three previous passwords.

### Administrative note

These are the values used in this lab, not a universal production-security recommendation. In a production environment, password length, password expiration, MFA, and banned-password controls should be selected according to the organization's security policy and current guidance.

## 3. Account Lockout Policy

The account lockout settings recorded for the lab are:

| Setting | Configured value |
|---|---:|
| Account lockout threshold | 4 invalid attempts |
| Account lockout duration | 1 hour |
| Reset account lockout counter after | Not recorded |

### Purpose

Account lockout helps reduce repeated password-guessing attempts against domain accounts. The threshold determines how many failed sign-in attempts trigger a lockout, while the duration determines how long the account remains locked.

The counter-reset interval was not captured in the project notes and should be added only after checking the actual policy.

## 4. Remote Access and Support Policies

### Remote Desktop

Remote Desktop access was enabled for domain computers through Group Policy.

**Administrative considerations:**
- Access should be limited to authorized users and support personnel.
- Windows Firewall must allow the required Remote Desktop traffic.
- Network-level access and user membership should be reviewed together.
- Remote Desktop should not be exposed directly to untrusted networks.

### Remote Assistance

Remote Assistance was enabled, and the **IT** group was assigned as the helper group.

This provides a controlled support path for authorized IT personnel to assist users. The exact helper configuration and user-consent behavior should be confirmed against the deployed policy before being documented in greater detail.

## 5. User and Computer Restrictions

The lab included restrictions on the following Windows features:

| Restricted feature | Documented result |
|---|---|
| External storage | Access restricted |
| Task Manager | Access restricted |
| Control Panel | Access restricted |

These restrictions were applied through Group Policy. The exact policy setting names, whether the external-storage restriction targeted all removable-storage classes or a specific device category, and the target user/computer scope have not yet been recorded.

## 6. Group Policy Design and Scope

For a maintainable domain environment, policy objects should be named clearly and linked at the appropriate domain or OU level.

The following implementation details remain to be confirmed from Group Policy Management Console (GPMC):

| Documentation item | Status |
|---|---|
| Exact GPO display names | To verify |
| GPO link location (domain / OU) | To verify |
| User or computer configuration | To verify per policy |
| Security filtering | To verify |
| WMI filtering, if any | Not recorded |
| Policy inheritance or enforcement changes | Not recorded |
| Loopback processing, if any | Not recorded |

Do not infer that every policy was linked to every OU. Record the actual link and scope shown in GPMC.

## 7. Validation and Troubleshooting

The following commands can be used to inspect policy application on a domain-joined Windows client. They are validation procedures; no successful output is claimed in this document until it has been captured.

### Refresh policy

Run from an elevated Command Prompt:

```cmd
gpupdate /force
```

### View the effective Resultant Set of Policy

```cmd
gpresult /r
```

Generate an HTML report for easier review:

```cmd
gpresult /h "%USERPROFILE%\\Desktop\\gpresult.html"
```

### Open the Resultant Set of Policy console

```cmd
rsop.msc
```

### Generate a report for a named GPO

Run in an elevated PowerShell session with the Group Policy module available:

```powershell
Get-GPO -All
Get-GPOReport -All -ReportType Html -Path "$env:USERPROFILE\\Desktop\\GPO-Report.html"
```

### Suggested validation checklist

- [ ] Confirm the client is joined to the intended domain.
- [ ] Run `gpupdate /force` on the test client.
- [ ] Use `gpresult /r` to confirm which GPOs were applied and denied.
- [ ] Review the HTML report for policy names and settings.
- [ ] Test the intended restrictions with a standard domain user.
- [ ] Confirm Remote Desktop access with an authorized account.
- [ ] Confirm Remote Assistance helper configuration for the IT group.
- [ ] Verify password and lockout behavior using a controlled test account.
- [ ] Record the test date, computer, account type, expected result, and actual result.

**Testing caution:** Do not deliberately trigger account lockout on an important or shared administrator account. Use a dedicated test account and ensure you know the unlock procedure.

## 8. Operational Security Notes

- Apply the principle of least privilege when granting remote access and support rights.
- Avoid using privileged administrator accounts for routine client testing.
- Keep GPOs focused and document their scope to reduce unintended side effects.
- Review policy changes before linking them broadly.
- Treat the lab's six-character minimum password length as a recorded lab setting, not a recommended baseline for a production environment.
- Keep evidence free of real passwords, recovery codes, personal data, and other secrets.

## 9. Implementation Summary

The lab centralized several Windows security and administration settings through Group Policy, including password policy, account lockout, remote access/support, and restrictions on selected Windows features.

The configuration values listed above are documented from the project notes. Exact GPO metadata and validation results remain open documentation items and should be filled in only after checking the lab.

---

**Environment:** Windows Server 2019 domain lab  
**Related documentation:** [Active Directory](02-active-directory.md) | [Infrastructure Overview](01-infrastructure-overview.md)
