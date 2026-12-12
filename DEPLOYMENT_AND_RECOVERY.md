# Battle Arena — deployment and recovery checklist

## What the screenshots mean

- `firebase_functions/not-found` from `ensureProfile` or `adminSaveMatchSecrets` means the callable name was not found in the selected Firebase project/region. In this source the region is `asia-south1`. The source file cannot make a callable available until Functions are deployed to the Firebase project.
- `cloud_firestore/permission-denied` during deposit/withdrawal is expected when the app still attempts client-side writes blocked by the secure Firestore Rules. The updated Flutter flows now call `submitDeposit`, `submitWithdrawal`, `adminReviewDeposit`, and `adminReviewWithdrawal`.
- “Player profile is not ready” was caused by the old client-side Match Join transaction expecting a profile document. The updated app calls `ensureProfile` at app startup and after login, and Match Join now uses `joinMatch`.

## Before deployment

1. Confirm the Firebase Console project is `moeen-3fe9f`.
2. Confirm the Android app registration package is `com.example.moeen.app` and its `google-services.json` matches the `FirebaseOptions.appId` in `lib/main.dart`.
3. Use a Blaze billing project for Cloud Functions. Do not deploy from a machine without the owner's authorization.
4. Install Node.js 20, Firebase CLI, Flutter SDK and dependencies.
5. Run `npm test` and `npm run lint:backend` at the repository root.
6. Run the Firestore Rules Emulator tests before deploying Rules. The current environment did not include Firebase CLI or Flutter SDK, so those suites are not reported as executed here.
7. Back up and review production data before any migration. Migration scripts are dry-run by default; inspect output before using `--apply`.

## Deployment sequence (requires explicit owner approval)

The updated app depends on callable functions. Deploy Functions before releasing the updated app. Do not deploy Rules alone while old clients remain active, because old clients perform direct wallet and match writes that the secure Rules intentionally deny.

```bash
firebase use moeen-3fe9f
cd functions && npm install && npm test && npm run lint
cd ..
firebase deploy --only functions
```

Only after Functions are live, emulator tests pass, and the owner approves the migration/release:

```bash
firebase deploy --only firestore:rules,firestore:indexes
```

Admin provisioning is a separate privileged operation. Obtain the intended Auth UID from Firebase Console and run the existing script using a private service-account JSON kept outside this repository:

```bash
GOOGLE_APPLICATION_CREDENTIALS=/secure/path/service-account.json node scripts/provision-admin-claim.js AUTH_UID
```

The admin must refresh the ID token by signing out and signing back in. Never use an email address or a password embedded in the APK as proof of admin authorization.

## Data safety

- No production data, Firestore Rules, Auth claims, Cloud Functions or Firebase configuration was deployed/changed by this local patch.
- Do not run `migrate-match-secrets.js --apply --strip-legacy` until each copied secret has been checked and the updated app is ready.
- Legacy match entries without a valid `walletDebit` cannot be automatically refunded safely. Reconcile them from the original passbook/transaction records; do not guess the bucket breakdown.
- Existing wallet and passbook records are not deleted by these source changes.
