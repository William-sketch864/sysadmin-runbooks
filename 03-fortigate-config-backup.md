# FortiGate configuration backup

Before any change, and on a schedule regardless of changes.

## Before a change

1. Take a manual backup of the current configuration and name it with the date and the ticket number.
2. Store it somewhere that is not the firewall itself and not the same storage as the regular backups.
3. Note the firmware version in the ticket. A configuration from a different firmware version will not restore cleanly.
4. Read the change back to the ticket: what changes, on which device, in which policy or interface.

## Scheduled

1. Schedule the backup through the firewall's own automation or through the management platform, so it does not depend on someone remembering.
2. Confirm the backup actually lands. A scheduled backup that has been failing for a month is worse than none, because people believe it exists.
3. Keep at least one copy off the device.

## Verify a backup is usable

1. Open the file and confirm it is complete: it should end with the configuration end marker, not mid-line.
2. Check the size against the previous backup. A file that shrank by a third is suspicious.
3. On a lab unit or a maintenance window, restore it and confirm the policy list, address objects and VPN tunnels come back as expected.
4. Record the firmware version the backup came from.

## Restoring

1. Confirm the firmware version matches, or upgrade or downgrade the device first.
2. Have console or out-of-band access before you start. A restore that breaks the management interface is a site visit otherwise.
3. Restore, then verify: interfaces up, policies present, VPN tunnels established, routing correct.
4. Test from both sides of the firewall, not just the management side.

## Change log

| Date | Device | Firmware | Ticket | Who | What |
| --- | --- | --- | --- | --- | --- |
