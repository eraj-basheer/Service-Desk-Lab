# Runbook - New starter (joiner)

**Trigger:** a signed-off new starter request, raised as the *New starter* request type in Jira.

**Owner:** service desk.

**Target:** all access working before the start date. P2 by default, because a failed joiner blocks someone's first day.

All steps below are completed in the Microsoft 365 and Entra admin centres. No scripts are used.

## Pre-checks

- [ ] Start date, department, job title, office and manager confirmed
- [ ] Manager has approved the request in Jira
- [ ] A Business Premium licence seat is free in **Microsoft 365 admin centre > Billing > Licences**

If no seat is free, raise a licence reclaim before proceeding. See T-002.

## Steps

### 1. Create the account

- [ ] In **Entra admin centre > Users > Active users**, select **New user**
- [ ] Enter the confirmed display name and username in the form `firstname.lastname@coveconsult.onmicrosoft.com`
- [ ] Set the temporary password and tick **Require password change on first sign-in**
- [ ] Fill in Department, Job title, Office and Usage location from the request
- [ ] Create the user

Do not put the temporary password in Jira or in this repository. Send it to the starter through an approved secure channel.

### 2. Set the manager

- [ ] In **Entra admin centre > Users > Active users**, open the new user
- [ ] Select **Manager**, then **Set manager**
- [ ] Choose the manager named in the request and save

### 3. Confirm group membership

Department groups are dynamic. Membership follows the `department` attribute, so no manual member add is needed.

- [ ] In **Entra admin centre > Groups**, open `SG-Dept-<department>`
- [ ] Check that the new user appears in **Members**
- [ ] If they are missing, check the spelling of the Department field on the user and wait for dynamic membership to refresh

### 4. Assign the licence

- [ ] In **Entra admin centre > Groups**, open `SG-Licence-BusinessPremium`
- [ ] Select **Members > Add members**, add the new user and save
- [ ] Confirm in **Microsoft 365 admin centre > Users > Active users** that Business Premium is listed against the user

If group-based licensing is not available, assign Business Premium directly from **Microsoft 365 admin centre > Users > Active users > Licences and apps**.

### 5. Hand over access

- [ ] Add them to any shared mailbox they need (see `knowledge base/03-accessing-a-shared-mailbox.md`)
- [ ] Send the welcome email with MFA registration instructions (KB-01)
- [ ] Send the temporary password separately through an approved secure channel

### 6. Verify

- [ ] User can sign in at `portal.office.com`
- [ ] MFA registration prompt appears
- [ ] Business Premium is shown on the user account and the mailbox is reachable
- [ ] The user appears in the correct department group
- [ ] The manager is shown on the user profile

## Close the ticket

Record in Jira: account created, manager set, group membership checked, licence assigned, welcome email sent, and the verification results.

## Rollback

If the start is cancelled after provisioning:

1. Follow `runbooks/leaver.md`, with the manager as the mailbox delegate.
2. Note the cancellation in the ticket.

## Records to update

| Record | Update |
|---|---|
| Fictional staff roster | Not published; details held outside the repository |
| Jira | Joiner ticket resolved |
