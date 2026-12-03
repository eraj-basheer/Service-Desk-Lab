# Runbook - Leaver

**Trigger:** a signed-off leaver request, raised as the *Leaver* request type in Jira.

**Owner:** service desk.

**Target:** access removed at the end of the last working day; mailbox handed over; licence reclaimed.

All steps below are completed in the Microsoft 365, Entra and Exchange admin centres. No scripts are used.

## Pre-checks

- [ ] Last working day and manager confirmed
- [ ] Manager named as the mailbox delegate
- [ ] Any shared mailboxes they own are delegated

## Steps

### 1. Block sign-in and revoke sessions

- [ ] In **Entra admin centre > Users > Active users**, open the leaver
- [ ] Set **Account enabled** to **No**, or use **Block sign-in**
- [ ] Select **Revoke sessions** to end any existing token

Revoking sessions matters: without it, an existing token keeps working for up to an hour.

### 2. Convert the mailbox before touching the licence

- [ ] In **Exchange admin centre > Recipients > Mailboxes**, open the leaver
- [ ] Convert the mailbox type from **User** to **Shared**
- [ ] Under **Delegation**, grant the named manager **Full Access** and enable auto-mapping if they need it in Outlook
- [ ] In the mailbox properties, enable **Hide from address lists**

> **Order matters.** Removing the licence first soft-deletes the mailbox and the handover is lost. Convert first, reclaim last.

If a litigation hold or retention policy is required, confirm with the manager before converting.

### 3. Reclaim the licence

- [ ] In **Entra admin centre > Groups**, open `SG-Licence-BusinessPremium`
- [ ] Remove the leaver from **Members**
- [ ] If the licence was assigned directly, remove Business Premium from **Microsoft 365 admin centre > Users > Active users > Licences and apps**
- [ ] In **Microsoft 365 admin centre > Billing > Licences**, confirm the Business Premium consumed count dropped by one

### 4. Remove remaining access

- [ ] Shared mailboxes they owned: delegate to the manager, then remove the leaver from the mailbox permissions
- [ ] Distribution lists they administered: remove them from the owner list
- [ ] If department groups are dynamic, clear the Department field on the user and confirm they drop out of `SG-Dept-*`

### 5. Verify

- [ ] Sign-in attempt as the leaver fails
- [ ] Manager can open the converted mailbox
- [ ] Business Premium consumed count dropped by one
- [ ] The leaver is absent from the department group
- [ ] The mailbox is hidden from the address lists

## Rollback

A disabled account can be re-enabled within the retention period:

- [ ] In **Entra admin centre**, set **Account enabled** to **Yes**
- [ ] In **Exchange admin centre**, convert the mailbox back from **Shared** to **User**
- [ ] Reassign Business Premium before the mailbox becomes usable again

If the reclaimed seat was given to someone else, this is not a quick rollback. Raise it with the manager immediately.

## Records to update

| Record | Update |
|---|---|
| Jira | Leaver ticket resolved |
| `runbooks/joiner.md` | Nothing |
