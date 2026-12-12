# Battle Arena implementation notes

The security implementation is documented in `MIGRATION_GUIDE.md`.

Key files:
- `firestore.rules` — least-privilege Firestore access rules.
- `functions/index.js` — trusted callable backend and leaderboard projection trigger.
- `functions/domain.js` — pure wallet/UTR/rate-limit validation helpers.
- `lib/secure_backend.dart` — Flutter callable client.
- `tests/firestore.rules.test.js` — Firestore Emulator allow/deny cases.
- `tests/backend.unit.test.js` — Node unit tests for transaction-domain helpers.

No production deployment or migration was performed.
