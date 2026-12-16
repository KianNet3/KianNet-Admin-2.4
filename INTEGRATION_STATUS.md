# KianNet Admin integration status

This branch contains the in-progress API-connected admin interface.

## Implemented
- Admin login exchanges the management secret for an 8-hour signed session.
- Live user, quota, purchase, settings, version and advertisement data are loaded from the central API.
- Create users by Telegram numeric ID with optional device ID.
- Block and unblock users.
- Edit free quota, purchased daily minutes, and subscription expiry.
- Approve or reject pending purchases.
- Configure global free daily quota and app version policy.
- Configure advertisement placements.
- Manage subscription plans: create, edit, enable and disable.
- Dynamic values are escaped before rendering in HTML tables and plan lists.
- Dashboard figures use API data rather than fabricated demo values.
- GitHub Pages deployment workflow is included; publishing is gated on merge to the main branch.

## Remaining before production
- Run and verify the clean SQLite migration workflow, including migration 0005 subscription plans.
- Apply migrations to a staging D1 database and deploy the API branch to a staging Worker.
- Complete Android device enrollment/authentication and app access/usage enforcement.
- Replace prompt-based quota edits with structured responsive forms.
- Run security and mobile browser review.
- Build and test APK 2.4.6. Keep minimum supported version at 2.4.5 until the new APK is released and verified.
- Connect the existing Telegram bot only after the app phase.

This branch is not production-deployed. Do not treat the panel as operational until the matching API is staged and the end-to-end tests pass.
