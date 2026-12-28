# 06 – Hyper-V and Backup

## What I configured

I installed the Hyper-V role on `PDC`, created a Windows Server Core virtual machine, and configured Hyper-V Replica with `ADC` as the replica target.

I also set up a daily server backup scheduled for 11:00 PM, using `ADC` as the destination. This part of the lab brought virtualization and recovery tasks into the same domain environment.

The notes I retained do not include every VM setting, the Replica authentication and frequency, or the backup job details. Those items are listed below for verification.

## Hyper-V host and VM

| Component | Recorded configuration |
|---|---|
| Hyper-V host | `PDC` |
| Hyper-V role | Installed |
| Guest VM | Windows Server Core |
| Replica source | `PDC` |
| Replica target | `ADC` |

I created a Server Core VM on the Hyper-V host. Its exact name, generation, CPU and memory allocation, virtual disk layout, and virtual switch were not recorded.

When reviewing the VM, I would check its resources and network attachment as well as the host's available CPU, memory, and storage.

## Hyper-V Replica

I configured Hyper-V Replica from `PDC` to `ADC` for the hosted VM.

Replica asynchronously copies changes from the primary VM to a replica host. It provides another recovery option, but it is not a replacement for independent backups. It can also copy unwanted changes or corruption, so a usable recovery point still needs to be confirmed.

### Settings and health to check

- Replica server configuration and authentication method.
- Kerberos or certificate-based authentication.
- Configured replication frequency.
- Whether initial replication completed.
- Current replication health and last replication time.
- Recovery history settings.
- Whether a test failover or planned failover was performed.

A configured relationship does not prove that replication is healthy or that the replica VM can start successfully. I have not recorded a successful failover test in this repository.

## Scheduled backup

The backup schedule recorded for the lab is:

| Setting | Recorded configuration |
|---|---|
| Source | `PDC` |
| Destination | `ADC` |
| Schedule | Daily at 11:00 PM |
| Backup type | Described in the lab notes as a full server backup |

The exact backup utility, selected volumes, system-state inclusion, destination path, retention, and latest job result were not captured.

A backup destination on another VM in the same lab is useful for practising the workflow, but it is not the same as an independent off-site or isolated recovery copy. In a real environment, backup access, retention, capacity, and protection against deletion or ransomware would also need to be considered.

## Commands to inspect the configuration

Run these in an administrative PowerShell session on the relevant Hyper-V host or backup server.

**List virtual machines**
```powershell
Get-VM
Get-VM | Format-Table Name, State, Generation, Version
```

**Review Replica configuration and status**
```powershell
Get-VMReplication
Get-VMReplication | Format-List *
```

**Inspect Hyper-V host and virtual switches**
```powershell
Get-VMHost
Get-VMSwitch
```

**Inspect Windows Server Backup status**

If the Windows Server Backup feature and PowerShell module are installed:

```powershell
Get-WBJob
Get-WBSummary
```

The available output depends on the installed feature and the backup configuration. The Windows Server Backup console and event logs can provide additional details.

## Recovery testing

I would treat recovery as a separate test, not assume it works because a schedule or Replica relationship exists.

A controlled test should:
1. Use a test VM or a suitable test dataset.
2. Identify the backup or Replica recovery point to be checked.
3. Run the supported test-failover or restore workflow in an isolated location.
4. Confirm that the recovered VM or files are usable.
5. Record the date, recovery point, steps, result, and any errors.
6. Remove temporary test resources without affecting the original VM or backup data.

Do not start an unplanned failover or restore over the original VM.

## Validation checklist

- [ ] Confirm the Hyper-V role is installed on `PDC`.
- [ ] Record the Server Core VM name, generation, and resources.
- [ ] Record the virtual switch and network attachment.
- [ ] Confirm the Replica relationship points from `PDC` to `ADC`.
- [ ] Record the authentication method and replication frequency.
- [ ] Check initial replication completion and current health.
- [ ] Confirm the daily backup schedule is 11:00 PM.
- [ ] Record the backup utility, destination path, and selected items.
- [ ] Review the latest backup job result and event logs.
- [ ] Perform and document a controlled restore or test failover, if possible.

## Important distinctions

- **Replication** keeps a copy of VM changes on another host.
- **Backup** preserves recovery points according to a backup policy.
- **Failover** starts the workload from a replica.
- **Restore testing** checks whether backup data can actually be recovered.

These functions support recovery in different ways; none should be treated as proof that the others are working.

## Details still to confirm

- VM name, generation, resources, virtual switch, and disk layout.
- Replica authentication method, frequency, health, and recovery history.
- Initial replication result and any test/planned failover result.
- Backup utility, selected volumes and system state, destination path, and retention.
- Latest backup job result and whether a restore test succeeded.

---

**Environment:** Windows Server 2019 · Hyper-V · `PDC` to `ADC`  
**Related documentation:** [Infrastructure Overview](01-infrastructure-overview.md) · [File Services and Printing](05-file-services-and-printing.md)
