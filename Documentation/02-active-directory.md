02 – Active Directory Domain Services (AD DS)
1. Objective
Deploy a Windows Server domain environment to provide centralized identity management and authentication for the lab.
2. Domain and domain controllers
Component	Hostname	IP address	Role
Primary Domain Controller	`PDC`	`192.168.1.2/24`	Initial domain controller for `FINAL.LOCAL`
Additional Domain Controller	`ADC`	`192.168.1.3`	Additional domain controller
Active Directory domain: `FINAL.LOCAL`
VMware network: Host-Only, `192.168.1.0/24`
> The subnet mask for `ADC`, DNS client settings, and preferred DNS configuration should be confirmed from the VM configuration before being added here.
3. Organizational Unit design
Separate Organizational Units were created for the departments below:
```text
FINAL.LOCAL
├── HR
├── Sales
├── Dev
└── IT
```
This structure separates departmental objects and provides a basis for delegating administration and applying department-specific Group Policies.
4. Users and departmental groups
User accounts were created for the departments. Separate groups were also created for each department, and the relevant users were added to their corresponding departmental groups.
The exact account names, group names, and group scopes were not included in the project brief. Add the actual names here if you want the repository to document them.
Department	OU created	Departmental group created	Users added
HR	Yes	Yes	Yes
Sales	Yes	Yes	Yes
Dev	Yes	Yes	Yes
IT	Yes	Yes	Yes
5. Additional Domain Controller
The second server, `ADC`, was promoted as an Additional Domain Controller for the existing `FINAL.LOCAL` domain.
An additional domain controller provides another domain controller in the domain and can improve availability of directory services. Successful replication should be verified rather than assumed.
Suggested validation commands
Run the following commands from an elevated Command Prompt or PowerShell session where appropriate:
```powershell
# Check domain controller discovery
nltest /dsgetdc:FINAL.LOCAL

# Check domain controller diagnostics
dcdiag /v

# Summarize AD replication status
repadmin /replsummary

# Show replication partners and status
repadmin /showrepl
```
Record the test date and any errors or warnings observed. Do not describe replication as healthy until the checks have completed successfully.
6. Active Directory Recycle Bin
Active Directory Recycle Bin was enabled as part of the lab. It helps recover deleted Active Directory objects, subject to the feature's recovery limitations and the object's lifecycle state.
If recording the exact enablement procedure, include the method used and the verification result from Active Directory Administrative Center or PowerShell.
7. Implementation and validation checklist
[x] Create the `FINAL.LOCAL` domain on `PDC`.
[x] Create departmental OUs: HR, Sales, Dev, and IT.
[x] Create departmental user accounts.
[x] Create separate departmental groups.
[x] Add users to their corresponding departmental groups.
[x] Promote `ADC` as an Additional Domain Controller.
[x] Enable Active Directory Recycle Bin.
[ ] Record successful `dcdiag` results.
[ ] Record successful `repadmin` replication checks.
[ ] Verify domain controller discovery from the client.
[ ] Add actual user/group names and any relevant configuration details, if appropriate.
The checked items represent tasks reported as completed in the lab. The unchecked items are documentation/validation evidence to capture; they do not imply that the original configuration was not completed.
8. Related documentation
Group Policy and Account Security
DNS and DHCP
Infrastructure Overview
