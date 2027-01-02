# Changelog

## 0.2.1 (2027-01-02)

- README: the package is on npm, so the "Not on npm yet" note and the GitHub tarball install are gone. No code changes.

## 0.2.0 (2026-12-02)

- Paystack: the result carries `keyId`, the `whk_…` key id of the `v1` entry that matched, so rotation can be watched in logs. Unknown header fields are explicitly tested as ignored, as Paystack's docs require.
- README: rechecked against Paystack's and Flutterwave's webhook docs on 2 December 2026; install instructions for the GitHub release tarball until the package is on npm.
- Docs: a browser [playground](https://robertpaschal.github.io/webhook-ledger/playground/) that signs and checks Paystack, Stripe and Flutterwave webhooks with Web Crypto. `tests/playground.test.ts` cross-checks it against the verifiers in both directions. Not part of the npm package.

## 0.1.0 (2026-11-23)

First release.

- Verifiers: Paystack `Paystack-Signature` (timestamped, `whsec_` signing secret, rotation) and the deprecated `X-Paystack-Signature`; Flutterwave `verif-hash`; Stripe `Stripe-Signature` with timestamp tolerance and rotation. Raw body only, constant-time comparisons.
- `Ledger.process()`: applies each event once using a unique `(provider, event_key)` row and a row lock; handler writes share the transaction; failures roll back and are recorded for retry.
- `recordPayment()` and the `payment_records` table.
- Express and Fastify adapters; framework-agnostic `handleWebhook()`.
- `webhook-ledger migrate` and `webhook-ledger reconcile` (provider API or exported JSON), with drift kinds and exit codes.
- Plain SQL migration (`sql/001_init.sql`) and Drizzle table definitions (`webhook-ledger/drizzle`).
