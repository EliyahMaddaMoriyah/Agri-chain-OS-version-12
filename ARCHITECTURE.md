# STOREAD architecture and production gates

## Logical modules

- Identity: accounts, sessions, recovery, MFA, device management.
- Writing: diary entries, novels, chapters, versions, media.
- Social: conversations, membership, messages, content-sharing grants, blocks/reports.
- Wallet: external wallet linking, signature challenges, managed-wallet provider integration.
- Commerce: fee quotes, payment intents, provider webhooks, refunds, receipts, idempotency.
- Digital assets: content publication consent, metadata snapshots, mint jobs, ownership index, native transfers.
- Interoperability: bridge route discovery, quotes, transfer state machine, reconciliation and incident handling.

## Security boundaries

1. Private writing is never placed on-chain by default. Public NFT metadata should contain only content the user explicitly approves, or a content hash with private content kept off-chain.
2. Treat on-chain data as public and effectively permanent. Require an explicit, recorded consent step before minting.
3. Encrypt private content before storage. Use envelope encryption with per-user or per-document data keys protected by a managed KMS. Plan key rotation, recovery, and deletion semantics before production.
4. Authenticate every API request and authorize every object access by ownership or explicit share grant. Never trust a user ID supplied in request headers or bodies.
5. Built-in wallets require a vetted custody/MPC/key-management provider, clear custody disclosures, recovery controls, transaction limits and operational monitoring. Never store plaintext private keys in PostgreSQL.
6. External wallet signing must use chain-specific signing standards and verify the signed payload, chain ID/network, destination and transaction intent.
7. Payment and blockchain workflows are asynchronous state machines. Use idempotency keys, signed provider webhooks, retry policies, reconciliation and immutable audit events.
8. A bridge route is enabled only after verifying supported source/destination chains, token standards, custody/lock-burn-mint mechanics, provider security, failure recovery and independent review.

## NFT content model

Keep the canonical writing record separate from a mint snapshot. The snapshot captures the exact approved title, description, media references, content hash, creator attribution and publication consent at mint time. Do not silently mutate metadata after minting. Keep current ownership distinct from creator attribution.

## Cross-chain state machine

`QUOTED -> USER_APPROVED -> SOURCE_SUBMITTED -> SOURCE_FINALIZED -> DESTINATION_PENDING -> DESTINATION_CONFIRMED`

Failure states must include `EXPIRED`, `REJECTED`, `REFUND_PENDING`, `REFUNDED`, and `MANUAL_REVIEW`. A UI must never display “completed” until destination ownership is independently verified. Do not promise universal NFT portability.

## Production release gates

- Threat model and privacy impact assessment completed.
- Authentication, recovery, authorization and abuse controls tested.
- Encryption and key lifecycle reviewed by security specialists.
- Database backups and restore drills demonstrated.
- Payment webhook signatures and idempotency tested.
- Each chain adapter tested on testnet and independently reconciled.
- Smart contracts and bridge integrations independently audited where applicable.
- Incident response, customer support and asset recovery procedures documented.
- Legal review for launch jurisdictions completed, including privacy, consumer, payments and custody obligations.
