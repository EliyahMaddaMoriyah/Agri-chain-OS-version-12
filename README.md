# STOREAD — product foundation

A responsive writing and digital-legacy platform foundation. This repository contains the first design-system implementation, a Next.js web shell, a NestJS API starter, Prisma data model, and local PostgreSQL/Redis services.

## Product decisions

- Official name: **STOREAD**
- Web + mobile direction: Next.js web; React Native/Expo mobile is a planned workspace, not included in this starter.
- Daily diary, novels, and chat are free product areas.
- NFT minting is pay-per-mint.
- Wallet model: external wallets plus an audited built-in wallet provider.
- Networks in rollout plan: Hedera, Stellar, Algorand, XRP Ledger, TRON, Flare.
- Privacy: private by default; publication requires explicit consent.

## Included now

- Responsive web application shell with Diary, Novels, Chat, NFT Library, and Wallet views.
- Visual design tokens and mobile navigation.
- NestJS API with health endpoint and initial diary create/list/read endpoints.
- Prisma schema for users, diary, novels, chat, wallets, NFTs, mint jobs, transfers, bridge jobs, payments, and audit logs.
- Docker Compose for local PostgreSQL and Redis.

## Important status and limitations

This is an **engineering starter**, not a production-ready service. The web screens currently use in-memory preview state; they are not yet connected to the API. Chat, payments, wallets, minting, and bridging are UI placeholders. Authentication, account recovery, production encryption/key management, authorization guards, payment provider integration, blockchain adapters, bridge routing, monitoring, backups, and security audits must be implemented before handling real users or assets.

The API diary routes currently use a clearly marked development-only `x-dev-user-id` header as a temporary identity placeholder. Do not deploy this API publicly until it is replaced with verified authentication and authorization guards. Diary `bodyCiphertext` is expected to be encrypted client-side; no encryption implementation or key management is included yet.

## Requirements

- Node.js 20+
- npm 10+
- Docker Desktop or Docker Engine with Compose

## Local setup

1. Copy `.env.example` to `.env` in the repository root.
2. Start local dependencies:

   ```bash
   docker compose up -d
   ```

3. Install workspace dependencies:

   ```bash
   npm install
   ```

4. Generate Prisma client and create the initial database migration:

   ```bash
   npm run db:generate
   npm run db:migrate
   ```

5. Start the API in one terminal:

   ```bash
   npm run dev:api
   ```

6. Start the web app in another terminal:

   ```bash
   npm run dev:web
   ```

- Web: http://localhost:3000
- API health: http://localhost:4000/api/v1/health

## API starter

- `GET /api/v1/health`
- `POST /api/v1/diary`
- `GET /api/v1/diary`
- `GET /api/v1/diary/:id`

For local-only diary endpoint testing, create a test user row in the database and pass its UUID in `x-dev-user-id`. This bypass is only a temporary development aid and must be removed before deployment.

## Repository layout

```text
apps/
  web/       Next.js responsive interface
  api/       NestJS API and Prisma schema
packages/
  shared/    shared contracts (future)
docs/        architecture and security notes
```

## Next engineering milestones

1. Add real authentication (OIDC/passkeys or a vetted auth provider), session rotation, CSRF protections where applicable, and ownership guards.
2. Implement client-side encryption and secure key lifecycle; add media upload scanning and signed URLs.
3. Connect web and mobile clients to diary/novel APIs; implement autosave and version history.
4. Add chat with membership authorization, WebSocket gateway, moderation, block/report, and encryption design.
5. Add payment provider, immutable idempotency ledger, price quotes, refunds, and receipts.
6. Add wallet adapters and audited custody provider; never persist raw private keys.
7. Implement one network adapter at a time, test on testnets, verify mint/transfer state independently.
8. Integrate only bridge providers/routes that explicitly support the relevant NFT standards and assets; perform threat modelling and independent audits.

See `docs/ARCHITECTURE.md` for the implementation boundaries and production gates.
