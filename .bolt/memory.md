# Project memory

## Product intent & audience

- **KirayaHub Admin Registry**: an admin-facing web app for registering and managing administrators.
- Core features: a registration form to create admins, a list of created admins, and block/delete actions with confirmation popups.
- Audience: internal administrators of the KirayaHub platform.

## Brand personality & voice

- Not yet inferred; no explicit brand guidance given so far.

## Visual design & UX direction

- Admin-dashboard style layout: form input plus a displayed registry list.
- Uses confirmation modal/popups for destructive actions (block, delete) — destructive actions are never immediate.
- Built as a single-page app running through Vite.

## Decisions, constraints & rationale

- The preview was blank because the project lacked `package.json` (nothing to install/run); missing setup files were added and dependencies installed; the app now builds cleanly.
- App connects to the user's own external Firebase project for persisting admins. Connection errors in the admin list depend on the Firebase project's settings, not the app code.
- Firebase credentials/config are stored in the project's environment/secure config, not hardcoded in memory.

## Open questions & assumptions

- Assumed: Vite + single-page structure is the intended stack (inferred from tooling setup).
- Unknown: whether other KirayaHub modules beyond admin registration are planned.
- Unknown: Firebase security rules / admin role requirements — may need verification if list fails to load.