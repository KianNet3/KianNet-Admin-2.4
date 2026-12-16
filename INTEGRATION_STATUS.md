# KianNet Admin integration status

This branch contains the in-progress API-connected admin interface.

## Implemented in this review branch
- Admin login exchanges the management secret for an 8-hour signed session.
- Live user and purchase lists load from the central API.
- Create users by Telegram numeric ID, with optional device ID.
- Block and unblock users.
- Edit daily free quota, purchased minutes, and subscription expiry.
- Approve or reject pending purchases.
- Read and update global free quota, app version policy, and ad settings.

## Still required before production
- Device enrollment/authentication and Android app access/usage endpoints.
- Configurable subscription plan catalog and full subscription history.
- Replace prompt-based edits with structured mobile-friendly forms.
- Test against a staging D1 database and run end-to-end app/panel workflows.
- Security review and responsive UI verification.

This is not deployed. Keep the minimum supported app version at 2.4.5 until the 2.4.6 APK is built, released, and verified. Do not deploy the panel before the matching API branch is validated.
