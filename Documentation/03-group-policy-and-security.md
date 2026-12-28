# 03 – Group Policy and Account Security

## What I configured

I used Group Policy to manage a set of domain security and usability settings centrally. The policies recorded for this lab cover password requirements, account lockout, remote access and support, and restrictions on selected Windows features.

The values below are the settings used in this lab. They are not presented as a recommended security baseline for every organization.

## Password policy

| Setting | Lab value |
|---|---:|
| Maximum password age | 60 days |
| Minimum password length | 6 characters |
| Password complexity | Enabled |
| Password history | 3 passwords |

I configured these values to practise managing domain password requirements through Group Policy.

A production environment should use a password policy based on its security requirements and current guidance. In particular, the six-character minimum used in this exercise should not be copied as a modern production baseline.

## Account lockout

| Setting | Lab value |
|---|---:|
| Lockout threshold | 4 invalid attempts |
| Lockout duration | 1 hour |
| Reset counter after | Not recorded |

The lockout policy limits repeated attempts against an account. The counter-reset interval was not captured in my notes, so I have left it open rather than guessing.

## Remote Desktop and Remote Assistance

### Remote Desktop

I enabled Remote Desktop for domain computers through Group Policy.

When reviewing this configuration, I would also check:
- Which users or groups are allowed to sign in through Remote Desktop Services.
- Whether Windows Firewall allows the required traffic.
- Which computers receive the policy.
- Whether remote access is limited to the intended network.

### Remote Assistance

I enabled Remote Assistance and assigned the `IT` group as the helper group.

This was intended to give the IT team a controlled way to assist users. The exact helper policy and user-consent behavior should be checked in the Group Policy Management Console before documenting those details.

## Windows feature restrictions

The lab also included restrictions on selected Windows features:

| Feature | Recorded configuration |
|---|---|
| External storage | Access restricted |
| Task Manager | Access restricted |
| Control Panel | Access restricted |

The exact policy names and scope were not retained. In particular, the removable-storage setting should be checked to confirm whether it applied to all removable-storage classes or only a specific category.

## GPO scope and links

A policy's settings are only part of the configuration. Its link location, security filtering, and user/computer scope determine where it takes effect.

I have not recorded the exact GPO names or links for this lab, so these details still need to be checked in Group Policy Management Console (GPMC).

| Item to review in GPMC | Status |
|---|---|
| GPO display names | To verify |
| Domain or OU links | To verify |
| User or computer settings | To verify per policy |
| Security filtering | To verify |
| WMI filtering | Not recorded |
| Enforced links or blocked inheritance | Not recorded |
| Loopback processing | Not recorded |

I have not assumed that every policy was linked to every OU.

## Checking policy application

The commands below can be run on a domain-joined Windows client. They help confirm which policies are applied to that computer and user.

**Refresh policy**
```cmd
gpupdate /force
```

**Display the applied Group Policy summary**
```cmd
gpresult /r
```

**Save a report to the desktop**
```cmd
gpresult /h "%USERPROFILE%\Desktop\gpresult.html"
```

**Open Resultant Set of Policy**
```cmd
rsop.msc
```

To list the GPOs and generate a report from PowerShell (with the Group Policy module installed):

```powershell
Get-GPO -All
Get-GPOReport -All -ReportType Html -Path "$env:USERPROFILE\Desktop\GPO-Report.html"
```

### Validation checklist

- [ ] Confirm the test client is joined to `FINAL.LOCAL`.
- [ ] Run `gpupdate /force`.
- [ ] Check applied and denied GPOs with `gpresult /r`.
- [ ] Review the HTML report for the actual policy names and settings.
- [ ] Test the restrictions with a standard domain account.
- [ ] Test Remote Desktop with an authorized account.
- [ ] Confirm the Remote Assistance helper configuration for the IT group.
- [ ] Check password and lockout behavior with a dedicated test account.
- [ ] Record the date, test computer, account type, expected result, and actual result.

**Testing note:** Do not trigger account lockout on an important administrator account. Use a dedicated test account and make sure the unlock procedure is available.

## Administration notes

- Keep GPOs focused so it is easier to identify which setting caused an issue.
- Apply policies at the correct domain or OU level and verify the result on a client.
- Use least privilege when assigning remote access and support rights.
- Avoid testing restrictions with a privileged account.
- Treat the values in this lab as exercise settings, not a production security standard.

## Related documentation

[Active Directory](02-active-directory.md) · [Infrastructure Overview](01-infrastructure-overview.md) · [DNS and DHCP](04-dns-and-dhcp.md)
