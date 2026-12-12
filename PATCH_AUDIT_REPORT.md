# Battle Arena — Patch Audit Report

## Scope

This report describes the local source patch made after reviewing the supplied ZIP and the six screenshots. It is not a production deployment report.

## Screenshot diagnosis

1. `firebase_functions/not-found` in `SecureBackend.ensureProfile` and `SecureBackend.adminSaveMatchSecrets` means the client cannot find the callable in the selected Firebase project/region. The source declares `asia-south1`; the matching functions must be deployed to project `moeen-3fe9f`.
2. `cloud_firestore/permission-denied` on deposit/withdrawal is consistent with the old client-side writes being denied by the restrictive Firestore Rules.
3. The old Match Join UI performed a direct Firestore transaction and emitted “player profile is not ready” when the profile document was missing or inaccessible.

## Local code changes

- Login now invokes idempotent `ensureProfile` for existing accounts as well as new registrations.
- App startup no longer creates a user document or initializes wallet balances from the client. It calls `ensureProfile` and only then loads the player's profile.
- Match joining now calls `joinMatch`; wallet deduction, slot reservation, passbook entry and match-entry writes are server-side and atomic.
- Deposit submission now calls `submitDeposit`; client-side duplicate/rate-limit reads and direct request writes were removed.
- Withdrawal submission now calls `submitWithdrawal`; direct wallet deduction and passbook writes were removed.
- Admin deposit/withdrawal approval and rejection now call the corresponding trusted backend functions.
- Admin wallet adjustment now calls `adminAdjustWallet`.
- Match result settlement now calls `adminSettleMatch` instead of directly changing player statistics and wallet balances.
- Player room credentials now load through `getMatchSecret`; direct client reads from `match_secrets` were removed.
- Room credentials are no longer embedded in match push-notification messages.
- Admin room-secret editing preloads values through `adminGetMatchSecret`.
- Player-facing participant lists, match history and leaderboard now use `match_roster` and `leaderboard` safe projections rather than unrestricted reads from `match_entries` or `users`.
- Hardcoded Admin Panel, deposit and withdrawal passwords were removed from the Flutter source. The UI checks the refreshed Firebase Auth custom claim; backend functions independently enforce `admin: true`.
- FirebaseOptions Android App ID now matches `android/app/google-services.json` for Firebase project `moeen-3fe9f`; the App ID was copied from the supplied Google Services JSON.
- Android Gradle no longer requires release keystore environment variables just to configure/debug the project. A distributable release still needs the owner's private signing key.
- Callable errors are reduced to concise user-facing messages rather than exposing a long platform stack trace.
- Added `DEPLOYMENT_AND_RECOVERY.md` and contract tests for the integrated Flutter/backend flows.

## Tests actually run in this environment

- Backend domain unit tests: 7 PASS.
- Flutter/backend contract tests: 6 PASS.
- Combined Node tests: 13 PASS, 0 FAIL.
- Functions JavaScript syntax checks: PASS.
- JSON configuration parse checks: PASS.
- FirebaseOptions App ID vs Google Services JSON comparison: PASS.
- Direct client reference to `match_secrets`: none found.

## Not run / not verified

- Flutter `dart analyze`, `flutter analyze`, `flutter test`, Android debug/release build: NOT TESTED; Flutter/Dart SDK is not installed in this environment.
- Firestore Rules Emulator tests: NOT TESTED; Firebase CLI and emulator test dependencies are not installed here.
- Cloud Functions deployment and live callable availability: NOT TESTED; no production Firebase deployment was performed.
- Custom Claims provisioning: NOT TESTED; no Auth UID or service-account credentials were used.
- Migration scripts and production data: NOT RUN.

## Deployment blockers

- The `not-found` screenshot will persist until the Functions in `functions/index.js` are deployed to the correct Firebase project and `asia-south1` region. A source ZIP cannot deploy them by itself.
- The new app requires Functions before release. Do not deploy Firestore Rules alone while older app versions still rely on direct client wallet/match writes.
- Existing legacy match entries without `walletDebit` cannot safely be refunded by the new cancellation callable without manual reconciliation.
- Legacy matches need a valid Firestore `scheduledAt` timestamp before secure joining and timed room-secret release can work.
- The intended admin account must receive the `admin: true` custom claim using the existing provisioning script.

## Production safety

No Firebase Rules, Functions, Auth claims, documents, wallet balances, passbook records, or production data were deployed or changed during this patch.
