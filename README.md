# sysadmin-runbooks

Procedures I run day to day as a systems administrator, written down so they stop living in my head.

These are the generic versions. Site names, hostnames, IP addresses, account names and credentials are stripped out, so treat them as templates to adapt rather than something to copy verbatim.

| Runbook | Use it when |
| --- | --- |
| [Active Directory joiner, mover, leaver](01-active-directory-joiner-mover-leaver.md) | Someone joins, changes role or leaves |
| [Veeam backup verification](02-veeam-backup-verification.md) | Daily and weekly backup checks |
| [FortiGate configuration backup](03-fortigate-config-backup.md) | Before any firewall change, and on a schedule |
| [Network change checklist](04-network-change-checklist.md) | Any change to switching, routing, VLANs or wireless |

## Why write them down

A runbook is what lets someone else cover for you, and what stops a five-minute fix from becoming a two-hour one because you forgot which of the three VLANs the printer lives on. Every one of these came out of something that went wrong once.

## Conventions

- Times are local. Change windows are after hours unless stated.
- "Verify" means look at the result in the console or on the device. Not "the command returned without an error".
- Every change gets a ticket number in the log at the bottom of each runbook.
