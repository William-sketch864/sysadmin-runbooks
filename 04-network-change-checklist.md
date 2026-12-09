# Network change checklist

Use for anything that touches switching, routing, VLANs, VPN or wireless. If the change is small enough that you think it does not need this list, it still needs the backup step.

## Before

- [ ] Ticket open, with the reason for the change and what breaks if it is not made
- [ ] Current state documented: port, VLAN, address, route, policy. Photograph or paste the running config, do not rely on memory
- [ ] Configuration backed up, named with date and ticket number
- [ ] Rollback plan written down, with the exact commands or the file to restore
- [ ] Change window agreed with whoever is affected
- [ ] Monitoring acknowledged: know which PRTG or OpManager sensors cover the affected devices, so you see the effect immediately
- [ ] Out-of-band or console access confirmed before starting

## During

- [ ] One change at a time. Do not fix two things in the same window
- [ ] Check the device is still reachable after each step, before the next one
- [ ] Note the actual time of each step in the ticket

## After

- [ ] Interfaces up, correct speed and duplex
- [ ] Routing table as expected, and traffic reaches both directions of the path
- [ ] VLAN membership correct on every affected port, including uplinks and trunks
- [ ] VPN tunnels established, if touched
- [ ] Monitoring sensors green, and confirm they are reading the new state rather than stale data
- [ ] Test from a client, not only from the network equipment
- [ ] Documentation and diagrams updated, including IP address plan
- [ ] Ticket closed with what was actually done, and anything that differed from the plan

## Rollback triggers

Decide these before the window opens, not during it. For example: the site is unreachable for more than ten minutes, a critical service does not come back, or monitoring shows a problem you cannot explain within fifteen minutes. When a trigger is hit, roll back and investigate separately.

## Change log

| Date | Ticket | Device | Change | Rolled back | Who |
| --- | --- | --- | --- | --- | --- |
