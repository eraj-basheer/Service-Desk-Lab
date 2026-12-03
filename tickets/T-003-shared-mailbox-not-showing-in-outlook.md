# T-003 - Shared mailbox visible in desktop Outlook but not updating on the web

**Status:** Resolved  
**Priority:** P3  
**Request type:** Access request  
**Channel:** Email  
**Reported by:** rebeccatan  
**Date opened:** 2026-11-30  
**Date resolved:** 2026-11-30

## Scenario

Rebecca Tan was granted access to the Accounts Payable shared mailbox an hour ago. The mailbox appears in her desktop Outlook, but it does not appear in Outlook on the web under the same account. She can send from the address when she types it manually in the browser, so the permission is live and the difference is between the two clients.

## Symptoms

- Accounts Payable is visible in desktop Outlook's folder pane
- The same mailbox is missing from Outlook on the web's left pane
- Send As works from Outlook on the web when the address is typed manually, so access exists in both clients even though the web folder is not shown

## Impact

One user degraded on the web client only. Desktop access works, so a workaround exists and this is P3.

## Troubleshooting

1. Confirm the permission is actually granted: **Exchange admin centre → Recipients → Mailboxes** → open Accounts Payable → **Delegation** → check the Full Access and Send As entries for Rebecca.
2. Check the mailbox is being added the expected way in Outlook on the web. In the left pane, right-click **Folders** → **Add shared folder or mailbox** and enter `accounts.payable@coveconsult.onmicrosoft.com`.
3. Check browser state. Have the user sign out completely, clear the site data for Outlook on the web, or test in a private window.
4. Check automapping expectations. Automapping adds shared mailboxes to desktop Outlook automatically; Outlook on the web may require the user to add the mailbox explicitly the first time.

## Root cause

The permission was correct, but Rebecca expected automapping to work the same way in Outlook on the web as it did in desktop Outlook. The mailbox was automatically visible in her desktop profile, but in Outlook on the web it needed to be added as a shared folder. After the mailbox was added and the web session was refreshed, the two clients matched.

## Resolution

1. Confirmed the Full Access and Send As permissions were present in the Exchange admin centre.
2. In Outlook on the web, right-clicked **Folders** in the left pane and selected **Add shared folder or mailbox**.
3. Entered `accounts.payable@coveconsult.onmicrosoft.com` and added it.
4. Signed out and back in to confirm the folder stayed visible after a fresh session.

## Verification

Outlook on the web now showed Accounts Payable in the left pane, matching desktop Outlook. The user could open the mailbox and send a test message from the shared address.

## Escalation decision

Not escalated. If the permission were missing, the mailbox failed to open after being added, or the issue affected multiple users in the web client, this would go to the Exchange administrator.

## Knowledge base

KB-03.

## Evidence

- Delegation entry in the Exchange admin centre

  <img src="../evidence/T-003_01-delegation.png" width="700" alt="Delegation entry in the Exchange admin centre">

- Desktop Outlook folder pane showing the mailbox

  <img src="../evidence/T-003_02-desktop-folder-pane.png" width="450" alt="Desktop Outlook folder pane showing the shared mailbox">

- Outlook on the web left pane before adding the mailbox

  <img src="../evidence/T-003_03-web-before.png" width="550" alt="Outlook on the web before the shared mailbox was added">

- Outlook on the web confirmation "Shared email account added" dialog

  <img src="../evidence/T-003_04-web-added.png" width="600" alt="Outlook on the web shared account added confirmation">


