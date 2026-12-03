# T-010 - SharePoint site access denied

**Status:** Resolved  
**Priority:** P3  
**Request type:** Access request  
**Channel:** Portal  
**Reported by:** zoemitchell  
**Date opened:** 2026-12-2  
**Date resolved:** 2026-12-2

## Scenario

Zoe Mitchell needs to use the Finance team SharePoint site for month-end reporting. She signs in successfully but gets "You don't have access" or a request-access screen when she opens the site. Her manager, Rebecca Tan, confirms she should have edit access. Other members of the Finance team can open the site normally.

## Symptoms

- SharePoint site shows an access denied or request access message
- Sign-in to Microsoft 365 works
- Other Microsoft 365 apps and sites work
- Other Finance team members can open the same site

## Impact

One user blocked from a site she needs for month-end work. A workaround exists by asking a colleague, so P3.

## Environment

Windows 11, Microsoft Edge, Microsoft 365 Business Premium, SharePoint Online team site.

## Troubleshooting

1. Confirm the user is signed in with the correct work account, not a personal Microsoft account.
2. Check the site's permissions: open the site → **Settings → Site permissions**, or **SharePoint admin centre → Active sites** → select the site → **Permissions**.
3. Identify how access should be granted - directly to the site's Members group, through a Microsoft 365 group, or through a security group.
4. Check the user's group membership in **Entra admin centre → Groups** if the site uses an M365 group.
5. Test in a private browser window to rule out a cached session or the wrong tenant.

## Root cause

Zoe was a member of the Finance department distribution list, but that list did not grant access to the SharePoint site. The site's Members group did not include her, so SharePoint correctly denied access. The two permission models looked similar from the outside, but only the SharePoint group controlled the site.

## Resolution

1. Confirmed she was signed in with the correct work account.
2. Reviewed the site's Members group and confirmed she was missing.
3. Added her to the site's Members group in SharePoint.
4. Confirmed she could open the site and edit a test document.
5. Removed the stale access request so it did not sit in the owner queue.

## Verification

Zoe opened the site in a fresh browser session, could browse the document library and edit a test document, and no access denied message appeared.

## Escalation decision

If she should already have been in the correct group but was missing due to a sync problem, or if site permissions were broken or the owner was unknown, this would go to Tier 2 / the SharePoint administrator.

## Knowledge base

A short "how to request access to a SharePoint site" article would reduce repeat tickets.

## Evidence

- Access denied screen

  <img src="../evidence/T-010_01-access-denied.png" width="800" alt="SharePoint access denied screen">

- Site permissions showing the Members group

  <img src="../evidence/T-010_02-site-permissions.png" width="450" alt="SharePoint site permissions showing the Members group">

- Restored access to the site

  <img src="../evidence/T-010_03-restored-access.png" width="700" alt="Restored access to the SharePoint site">
