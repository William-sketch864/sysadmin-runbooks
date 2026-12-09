# Active Directory: joiner, mover, leaver

One ticket per person per event. No ticket, no account.

## Joiner

1. Confirm the request comes from the hiring manager or HR, with the role, start date, department and the line manager's name.
2. Create the account in the correct departmental OU. Follow the existing naming convention rather than inventing one.
3. Fill in the AD fields that downstream systems read: display name, email, department, job title, manager, telephone.
4. Add group membership from the role template, not from memory. If the role is new, copy the closest existing person and have the line manager confirm the list.
5. Assign the Microsoft 365 licence, then confirm the mailbox exists and Teams provisioning finished.
6. Enrol the device in endpoint management and confirm it checks in before handing it over.
7. Record the account name, groups and licence in the ticket.
8. Hand over credentials in person or through the approved channel. Never by email in plain text.

## Mover

1. Confirm the old role, the new role and the effective date.
2. Add the new role's groups. Do not remove the old ones yet.
3. Confirm the person can open what the new role needs before you take anything away.
4. Remove the previous role's groups once the new access is confirmed working.
5. Update department, title and manager in AD so reporting and distribution lists stay correct.
6. Review licence level. A role change can mean a different licence SKU.

## Leaver

Order matters here. Disable first, delete nothing.

1. Disable the account and move it to the disabled OU.
2. Revoke active sessions and refresh tokens, or a signed-in device keeps its access.
3. Block sign-in and remove mobile device enrolment.
4. Convert the mailbox to shared if the manager needs the history, and set an out-of-office reply. Otherwise set a retention period with HR before anything is deleted.
5. Remove licences only after the mailbox question is settled.
6. Collect hardware, and record the serial numbers.
7. Note the date the account is due for deletion, if it is, and put a reminder in the ticket.

## Checks before closing the ticket

- Account disabled and in the right OU
- No active sessions
- Mailbox decision recorded
- Licences freed or reassigned
- Hardware returned
- Manager notified

## Change log

| Date | Ticket | Who | What |
| --- | --- | --- | --- |
