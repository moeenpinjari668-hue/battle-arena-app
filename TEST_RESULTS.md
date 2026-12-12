# Test Results — Current Local Patch

| Test | Result | Notes |
|---|---|---|
| Backend domain unit tests | PASS (7/7) | `tests/backend.unit.test.js` |
| Flutter/backend contract tests | PASS (6/6) | `tests/flutter_backend_contract.test.js` |
| Combined Node test suite | PASS (13/13) | `npm test` |
| Functions JavaScript syntax | PASS | `npm run lint:backend` |
| JSON configuration parse | PASS | Firebase, package, indexes and Google Services JSON |
| Firebase App ID consistency | PASS | `FirebaseOptions.appId` matches `google-services.json` |
| Flutter/Dart analyze and tests | NOT TESTED | SDK unavailable in this environment |
| Android APK/AAB build | NOT TESTED | Flutter SDK unavailable |
| Firestore Rules Emulator | NOT TESTED | Firebase CLI/emulator test dependencies unavailable |
| Live Firebase Functions | NOT TESTED | No deployment performed |
| Production data migration | NOT RUN | No production data touched |

PASS results apply only to tests that were actually executed. See `PATCH_AUDIT_REPORT.md` and `DEPLOYMENT_AND_RECOVERY.md`.
