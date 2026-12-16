# KianNet Admin 2.4

Persian RTL admin panel for KianNet VPN.

## Current integration branch

The `connect-central-api` branch contains the in-progress integration with the central Cloudflare Worker API. It uses the admin login endpoint to obtain an 8-hour bearer session; the browser does not hard-code the API secret.

Connected panel actions:
- Load live users and quotas from the API.
- Create a user using a Telegram numeric ID (optional device ID).
- Block or unblock users.
- Edit free/purchased daily minutes and subscription expiry.
- Load purchases and approve or reject pending purchases.
- Read and update global default free minutes.
- Read and update app version policy.
- Read and update ad placement settings.

## Not production-ready yet

This is a review branch, not the production panel. It still needs:
- A dedicated device enrollment and authentication workflow for the Android app.
- App access/usage endpoints and end-to-end quota enforcement tests.
- A configurable plan catalog and complete subscription history UI.
- Better structured user editing instead of browser prompts.
- Responsive browser testing and security review.
- End-to-end verification against a staging D1 database before production rollout.

Do not change the minimum supported app version to 2.4.6 until the 2.4.6 APK has been built, released, and verified. Do not merge or deploy the review branch until the remaining integration work is complete.
