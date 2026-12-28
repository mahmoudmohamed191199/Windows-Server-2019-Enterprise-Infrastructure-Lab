# 02 – Active Directory

## Domain deployment
- Domain name: `FINAL.LOCAL`.
- Primary Domain Controller: `PDC` (`192.168.1.2/24`).
- Additional Domain Controller: `ADC` (`192.168.1.3`).

## Organizational structure
Created separate Organizational Units for:
- HR
- Sales
- Dev
- IT

Departmental user accounts and separate groups were created, and users were added to their corresponding departmental groups.

## Additional domain controller
`ADC` was configured as an Additional Domain Controller for the domain.

## Active Directory Recycle Bin
Active Directory Recycle Bin was enabled to support recovery of deleted AD objects.

## To verify / add later
- Whether DNS was installed as part of AD DS promotion on both domain controllers.
- Replication health validation and the command/output used (for example, `repadmin`).
- Exact OU nesting and the actual user/group naming convention.
