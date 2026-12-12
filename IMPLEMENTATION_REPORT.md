# Battle Arena — Implementation Report

## Status

The project source has been updated locally with the proposed security architecture and Flutter integration. This is **not a deployment-ready verification sign-off**: Firestore Emulator tests and Flutter analysis/build could not be executed in this environment because the Firebase CLI, Flutter SDK, and Dart SDK are not installed.

No Firebase deployment, Auth claim provisioning, migration script, production document write, or production document deletion was performed.

## Main implementation

- `firestore.rules` denies client-side wallet/profile/stat creation and mutations, protects private match entries and Admin collections, and allows only owner-scoped reads or Admin custom-claim access.
- `functions/index.js` contains callable trusted operations for profile setup/referrals, match join, deposits, withdrawals, deposit/withdrawal review, wallet adjustment, match cancellation/refund, result settlement, match-secret release, and leaderboard projection.
- `functions/domain.js` contains pure validation, wallet debit, UTR normalization/hash, and rolling-rate-limit helpers.
- `lib/secure_backend.dart` is the Flutter callable client. Security-sensitive writes in `lib/main.dart` now route through it.
- `match_secrets` is read by players only through `getMatchSecret`; direct Firestore reads are Admin-only. The callable checks actual membership and server time in the inclusive T-5 to T+5 minute window.
- `match_roster` and `leaderboard` are privacy-reduced projections. Their document/player identifiers are hashed; the roster does not contain email, game UID, wallet data, FCM token, or raw Auth UID.
- Notifications are queried with both the recipient condition and the account `createdAt` lower bound.
- Match deletion remains soft-delete. My Matches hides deleted matches; existing match/passbook/wallet history is not hard-deleted.

## Compatibility report

| Existing feature | Local code compatibility | Important condition |
|---|---|---|
| Login | Firebase Auth sign-in flow retained | Existing profile metadata reconciliation calls `ensureProfile`; it is best-effort for existing accounts |
| Registration | Profile creation moved to trusted callable | Requires deployed Functions; on Spark, secure profile creation cannot run |
| Wallet | Existing profile balance reads retained; client wallet writes removed | Deposit/withdrawal/admin wallet operations require Functions |
| Deposit | Screenshot, UTR, amount and request fields retained; atomic submission and global UTR claim added | Backfill legacy UTR claims before rollout; Base64 screenshot limit is 800,000 characters |
| Withdrawal | Existing amount/UPI fields retained; balance reserve and request/passbook are atomic | Server enforces 5 requests per rolling 24 hours; Functions required |
| Match Join | Existing IGN/game UID/slot and wallet debit priority retained | Requires `scheduledAt`; legacy entries are checked; safe roster projection must be backfilled |
| Passbook | Existing read flow retained; old records untouched | New entries are created by trusted backend transactions |
| Leaderboard | Switched from private `users` collection to safe `leaderboard` projection | Run safe projection backfill and deploy the Firestore trigger |
| Admin Panel | Admin actions now require Firebase Auth `admin: true` custom claim; user blocking/unblocking is also a trusted callable | Provision each Admin UID with `scripts/provision-admin-claim.js` |
| Notifications | In-app query now filters global notifications from account creation time | Existing profiles need `createdAt`; use the backfill script |
| Match room details | Secret fields no longer read from public match docs by the updated app | Copy and verify `match_secrets`, then remove legacy fields only after approved rollout |
| Match deletion | Remains soft-delete; My Matches hides deleted records | Passbook and match history records remain intact |

## Existing files modified

1. `.gitignore` — excludes service-account credentials, environment files, Firebase local state, and Node modules.
2. `pubspec.yaml` — adds `cloud_functions` and `crypto`.
3. `lib/main.dart` — integrates secure callables; removes client-side wallet/referral/match-join writes; changes leaderboard/roster/notification reads; hides deleted My Matches; removes embedded Admin password checks; prevents room-secret reads from public match documents.

## New files

1. `.firebaserc` — local default Firebase project alias (`moeen-3fe9f`).
2. `firebase.json` — Firestore, Functions and Emulator configuration.
3. `firestore.rules` — complete proposed Firestore security rules.
4. `firestore.indexes.json` — required composite indexes.
5. `lib/secure_backend.dart` — Flutter callable-function wrapper.
6. `functions/index.js` — trusted Firebase Functions implementation.
7. `functions/domain.js` — pure backend validation and wallet helpers.
8. `functions/package.json` — Functions runtime/dependencies.
9. `package.json` — local unit/Emulator test scripts and development dependencies.
10. `scripts/provision-admin-claim.js` — Admin custom-claim provisioning/revocation.
11. `scripts/migrate-match-secrets.js` — dry-run-first secret copy/verify/optional legacy-field removal.
12. `scripts/backfill-account-created-at.js` — restores missing profile creation timestamps from Auth metadata.
13. `scripts/backfill-phone-claims.js` — backfills hashed unique phone claims and reports collisions.
14. `scripts/backfill-referral-codes.js` — backfills referral-code ownership and reports collisions.
15. `scripts/backfill-utr-claims.js` — backfills UTR claims from both legacy deposit collections and reports real duplicates.
16. `scripts/backfill-safe-projections.js` — backfills privacy-reduced leaderboard and match roster projections.
17. `tests/backend.unit.test.js` — pure Node unit tests.
18. `tests/firestore.rules.test.js` — Firestore Emulator allow/deny tests.
19. `MIGRATION_GUIDE.md` — setup, rollout order, billing and migration safety.
20. `README_IMPLEMENTATION.md` — implementation file index.
21. `TEST_RESULTS.md` — actual local test status.
22. `TEST_RESULTS_RAW.txt` — captured command output.
23. `IMPLEMENTATION_REPORT.md` — this file/compatibility inventory.

## Incomplete / requires separate rollout

- **Blaze required:** Firebase Cloud Functions deployment requires a billing account. Spark cannot deploy these trusted callable operations. GitHub Actions remains asynchronous and is not a real-time backend substitute.
- **No deployment performed:** Rules, indexes and Functions are only local files.
- **No migration performed:** Existing `matches.roomId` / `roomPassword` fields remain in production until a separately approved migration copies and verifies `match_secrets`, then strips only those legacy fields.
- **Legacy cancellation:** A legacy match entry without `walletDebit` is deliberately not refunded automatically; original wallet source must be reconciled rather than guessed.
- **Legacy results:** A match already marked `RESULTED` without a settlement marker is blocked from a second settlement until reconciled.
- **Projection backfill required:** Existing leaderboard and roster screens need the safe projection backfill before rollout.
- **Legacy UTR/referral/phone conflicts:** Backfill scripts report collisions and do not silently choose a winner.
- **Push delivery:** In-app notification storage/filtering is implemented. A new real-time FCM dispatcher is not included; the existing GitHub Actions workflow remains scheduled/asynchronous.

## Test status

See `TEST_RESULTS.md`. Only the pure Node helper tests and syntax/configuration checks actually ran. Firestore Emulator and Flutter checks are explicitly **NOT TESTED**.


## Independent review updates

See `FINAL_REVIEW_REPORT.md` for the exact local review changes, executed test results, and remaining NOT TESTED items. In particular, new match create/clone flows no longer write public room credential placeholders; Admin can retrieve the private room secret through an Admin-only callable; live match details refresh their scheduled time and slot state from the latest snapshot.
