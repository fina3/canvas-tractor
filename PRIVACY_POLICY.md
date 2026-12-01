# Privacy Policy — Canvas Agenda

*Last updated: December 1, 2026*

Canvas Agenda shows your upcoming Canvas assignments and announcements (and, if you turn it on, Gradescope deadlines) in one popup. Everything it stores stays in your browser. It has no server of its own.

## What the extension handles

| Data | Where it is stored | Who it is sent to |
|------|--------------------|-------------------|
| Your Canvas URL and personal access token | `chrome.storage.local` on your device | Only your own Canvas server, as the `Authorization` header on Canvas API requests |
| Your courses, assignments, due dates and announcements from Canvas | Cached in `chrome.storage.local` | Nobody. It is fetched from your Canvas server and shown to you. |
| Gradescope courses and deadlines (optional, off by default) | Cached in `chrome.storage.local` | Nobody. The extension reads gradescope.com pages using the sign-in you already have. It never sees or stores your Gradescope password. |
| Your settings: starred courses, done/dismissed items, notes, refresh interval, badge on/off | `chrome.storage.local` | Nobody |

## Network requests

The extension contacts only:
- the Canvas address you enter in Settings (for example `https://bcourses.berkeley.edu`), and
- `https://www.gradescope.com`, only if you turn on Gradescope.

Chrome asks you to allow each of these sites first. The extension has no analytics, ads, tracking or crash reporting, and no other network traffic.

## Sharing

We do not sell or transfer user data to third parties, use it for anything unrelated to showing your coursework agenda, or use it to determine creditworthiness or for lending purposes. No human reads your data.

The use of information received from Chrome APIs complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## Permissions

| Permission | Purpose |
|------------|---------|
| `storage` | Saves your settings, token and cached agenda on your device |
| `alarms` | Refreshes the agenda in the background (every 15 minutes at most) so the badge count stays current |
| Optional host access (`https://*/*`) | Canvas runs at a different address for each school, so the extension asks for access to **only the one address you enter** (and to gradescope.com, if you turn that on) when you save. It requests no other sites. |

## Deleting your data

Clear the token in Settings, or remove the extension; removing it deletes everything it stored. You can also revoke the token at any time in Canvas → Account → Settings → Approved Integrations.

## Contact

Email <tiramisu@gmail.com>, or open an issue at <https://github.com/fina3/canvas-tractor/issues>.

## Changes

Any change to this policy will update the date at the top.
