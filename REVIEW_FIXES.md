# Independent code review fixes

## Match cancellation and refunds

The original `adminCancelMatch` attempted to process up to 300 entry documents in a single Firestore transaction. Each participant could require a user update plus refund, passbook, and notification writes. This could exceed Firestore's transaction write limit, and the query limit could silently omit additional entries.

The revised implementation:

1. Transitions the match to `CANCELLING` before reading participants. `joinMatch` accepts only `UPCOMING`, so new joins are rejected after this transition.
2. Pages through all matching entry documents using document-ID ordering.
3. Validates every entry's `walletDebit` buckets as present, numeric, and non-negative before any refund is issued.
4. Refuses to guess when a legacy entry has no auditable debit breakdown or when duplicate rows for one user conflict.
5. Refunds each distinct participant in an independent transaction with a deterministic `refund_operations` document ID. Retries do not refund a player twice.
6. Writes the user's wallet update, refund marker, passbook row, and notification atomically for that participant.
7. Marks the match `CANCELLED` only after all participant refunds complete. If processing stops partway through, the match remains `CANCELLING`; an admin can retry the same cancellation to continue safely.
8. Blocks result settlement while a match is `CANCELLING`.

## Validation limits

The added Node unit test verifies the wallet debit breakdown validator. It does not simulate Firestore transactions or prove concurrency behavior. Run the Firebase Emulator tests before deploying.

## Production warning

Do not deploy until old `matches` documents have been migrated so room credentials are removed from public-readable documents. The supplied migration script defaults to dry-run. Its `--apply --strip-legacy` mode writes production data and must only be run after a verified backup and a reviewed dry-run report.
