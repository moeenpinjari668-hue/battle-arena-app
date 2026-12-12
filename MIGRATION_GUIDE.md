# Battle Arena security implementation & migration guide

## Important deployment boundary

This repository update is local only. No Firebase project was contacted, no Rules/Functions were deployed, and no production documents or Auth users were modified by this work.

**Cloud Functions require the Firebase Blaze plan (billing account attached).** The callable functions in `functions/index.js` are required for secure profile creation, match joining, wallet writes, referrals, match room release, refunds, and result settlement. On Spark, those trusted callable operations cannot be deployed. GitHub Actions can run scheduled/asynchronous jobs, but it is not a real-time callable backend and is not a substitute for these operations.

## What is implemented in source

- Firestore Rules deny client profile creation, wallet/stat mutations, deposit/withdrawal writes, match-entry writes, and private administrative collection writes.
- Admin access is checked using the Firebase Auth custom claim `admin: true`; client-side email/password strings are not authorization.
- `ensureProfile` creates a player profile, a unique referral code index, a hashed phone claim, and (when the supplied referral code maps to an active referrer) the 5-coin referral bonus plus passbook and notification in one transaction.
- `joinMatch` serializes joins on the match document, checks legacy and deterministic entries, deducts system -> deposit -> winning balance, stores the exact wallet debit breakdown, and creates passbook/roster/operation records atomically.
- Deposit request submission globally claims a normalized UTR hash, enforces an 8-per-24-hour rolling limit, and creates both legacy-compatible request collections and an operation record in one transaction.
- Withdrawal submission reserves winning balance and creates the request/passbook/operation in one transaction; admin rejection refunds once.
- Admin deposit approval/rejection, wallet adjustment, match cancellation/refunds, and result settlement are trusted callable operations with deterministic idempotency markers.
- Room secrets are moved to `match_secrets`. Players fetch them through `getMatchSecret`, which checks the deterministic or legacy player entry and server time from T-5 minutes through T+5 minutes. Firestore direct reads of `match_secrets` are admin-only.
- Leaderboard reads a minimal `leaderboard` projection. Match participant screens read the safe `match_roster` projection rather than private `match_entries`.
- Notification query is constrained by `userId in [uid, ALL]` and `createdAt >= users/{uid}.createdAt`; Rules enforce the same lower bound for global notifications.
- My Matches hides soft-deleted matches. Match documents, entries, passbook and wallet history are not hard-deleted.

## Required one-time setup

1. Install Flutter/Dart and Node.js 20. Run `flutter pub get`, install root packages with `npm install`, and install function packages with `cd functions && npm install`.
2. Attach a billing account (Blaze) before deploying Functions. Do not deploy until separately approved by the project owner.
3. In Firebase Console > Authentication > Users, copy the intended administrator's exact Auth UID.
4. Download a service-account JSON for the correct Firebase project and keep it outside this repository. Set `GOOGLE_APPLICATION_CREDENTIALS=/absolute/private/path/service-account.json`.
5. Provision the claim locally when authorized:
   `node scripts/provision-admin-claim.js YOUR_AUTH_UID`
   The script sets `admin: true`, updates an existing profile role, and removes the user from the leaderboard. The administrator must sign out/in or force-refresh the ID token.
6. Run the migration scripts in dry-run mode first. Review all conflicts before using `--apply`:
   - `node scripts/backfill-account-created-at.js`
   - `node scripts/backfill-referral-codes.js`
   - `node scripts/backfill-phone-claims.js`
   - `node scripts/backfill-utr-claims.js`
   - `node scripts/backfill-safe-projections.js`
   - `node scripts/migrate-match-secrets.js`
7. After review and explicit approval, run the applicable scripts with `--apply`. Do not strip legacy room fields until the copied `match_secrets` documents have been verified and the updated client/backend rollout is ready:
   `node scripts/migrate-match-secrets.js --apply --strip-legacy`
   This removes only the legacy `roomId` and `roomPassword` fields from each verified `matches` document; it does not delete the match or its room secret.
8. Deploy `firestore.rules`, indexes and Functions only after a separate deployment approval. New app code relies on the callable functions and custom claims; deploying Rules alone before Functions and the updated app would break player writes.

## Migration safety notes

- All `backfill-*` and `migrate-*` data migration scripts are dry-run by default. `provision-admin-claim.js` is an explicit administrative action and changes Auth claims/profile when invoked. No provisioning or migration script was run as part of this implementation.
- `backfill-utr-claims.js` reports duplicate historical UTRs and does not silently resolve them. Review duplicates before enabling new deposit submissions.
- `backfill-phone-claims.js` reports duplicate phone numbers. Resolve conflicts before relying on phone uniqueness.
- `backfill-referral-codes.js` reports code collisions; do not award referral credit based on ambiguous codes.
- `backfill-safe-projections.js` copies only safe roster fields; it stores a per-match SHA-256 player key rather than the raw Auth UID and never writes email, game UID, wallet fields, or FCM tokens to `match_roster`. Leaderboard document IDs are also hashed.
- Legacy match documents without a valid `scheduledAt` timestamp cannot be joined or have room secrets released until an Admin edits the match schedule. The backend intentionally does not guess dates from display text.
- `adminCancelMatch` intentionally refuses a legacy match entry without a `walletDebit` breakdown. Do not guess the original wallet source. Reconcile from trusted passbook history first; old passbook rows remain untouched.
- `adminSettleMatch` refuses a legacy `RESULTED` match that has no `result_settlements/{matchId}` marker, preventing accidental duplicate payouts. Reconcile before retrying.
- New settlement is capped at 80 unique participants per atomic transaction (the current tournament layouts are smaller). Larger events need a chunked settlement design with a parent lock/manifest before use.
- The screenshot proof remains in Firestore Base64 for compatibility, capped at 800,000 characters. Firebase Storage migration is not included.
- Enable Firestore TTL on `operation_dedup.expireAt` in the Firebase Console to clean the short-lived duplicate-submit guards; if TTL is not enabled, the guard documents remain but do not affect transaction correctness.
- The existing GitHub Actions notification workflow remains scheduled/asynchronous. A real-time FCM dispatcher is not included in this change; in-app notifications are stored and filtered, while push delivery still depends on the existing worker/credentials.

## Tests

- Pure backend-domain unit tests: `npm run test:unit`.
- Firestore Rules Emulator tests: `npm run test:rules` (requires installed Firebase CLI, `@firebase/rules-unit-testing`, Firebase JS SDK, and Java).
- Backend syntax: `npm run lint:backend`.
- Flutter static/build checks: `flutter analyze` and `flutter test` after installing the Flutter SDK.

The test report included with this ZIP distinguishes executed tests from tests that could not run in the build environment. Do not interpret a test file existing as a passing test.
