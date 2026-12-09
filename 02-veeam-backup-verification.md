# Veeam backup verification

A backup job that reports Success is not a backup. This is the check that makes it one.

## Daily

1. Open the Veeam console and read the job list, not just the summary tile.
2. Any job in Warning or Failed: open it, read the actual error, and raise a ticket. Do not retry blindly before reading the error.
3. Check that every job in scope actually ran in the last 24 hours. A job that is disabled or has no recent run shows as nothing at all, which is easy to miss.
4. Confirm the repository has free space. A repository that fills up fails the next job silently until the retention job runs.
5. Record the result in the daily check.

## Weekly

1. Check retention is doing what you think: confirm the oldest restore point for each job matches the agreed retention, not shorter.
2. Confirm the secondary copy or offsite copy completed. A local backup and its copy on the same storage is one backup.
3. Run a SureBackup or an instant recovery test on one machine per job group, rotating through the list.
4. Verify the restored machine actually boots and the service responds. Booting is not the same as working.

## Monthly

1. Full restore of one critical server to an isolated network, on a scheduled date.
2. Record the restore time. That number is what you quote when someone asks how long a recovery takes.
3. Check the backup account credentials are still valid and still have the access they need.
4. Confirm the encryption key or password is stored where the recovery plan says it is. A backup you cannot decrypt is not a backup.

## What to record every time

- Job name and result
- Restore point used
- Time taken to restore
- What was verified after restore
- Anything that did not match the runbook

## Change log

| Date | Ticket | Who | What |
| --- | --- | --- | --- |
