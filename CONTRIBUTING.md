# Contributing to Órbita

Thanks for helping. Órbita is a non-custodial savings circle for informal
workers in Latin America, built on Stellar and Soroban: a group of 5 to 15
people who already know each other contributes a fixed amount every week,
and each week one member receives the full pot. The money is held by a
Soroban contract, never by the platform. Everything runs on **testnet**.

This guide is the one place that explains how to run each part of the
project locally and what the rules are. The [README](README.md) explains
what Órbita is and why; the package READMEs
([`apps/app-web/README.md`](apps/app-web/README.md),
[`contracts/README.md`](contracts/README.md)) go deeper on their own part.

## Requirements

You only need the tools for the part you touch:

| Part | You need |
|---|---|
| `apps/mobile`, `apps/app-web`, `backend` | Node 22.13 or newer (CI uses Node 24) and npm |
| `apps/landing` | Any static file server; Node only to run its calculator tests |
| `contracts` | Rust (stable) with the `wasm32v1-none` target, and the [Stellar CLI](https://developers.stellar.org/docs/tools/cli) |
| `backend` (optional) | PostgreSQL — only if you want a real database instead of the built-in PGlite (see below) |

There is no root `package.json` and no workspace tool: each package
installs and runs on its own, from its own folder.

## Repository layout

```
apps/mobile/     Mobile app (Expo + TypeScript), Android and iPhone
apps/app-web/    Web app (React + Vite + TypeScript), served at /app
apps/landing/    Static landing page (HTML, CSS, JavaScript, no build step)
backend/         API server (Hono + Drizzle + PostgreSQL/PGlite)
contracts/       Four Soroban contracts (circulo, garantia, reputacion, fondo)
integraciones/   Integration experiments (e.g. Blend)
docs/            Technical documentation
design/          Logo, brand and screen captures
```

## Running each package

### Mobile app — `apps/mobile`

```bash
cd apps/mobile
npm install
npm run typecheck   # TypeScript check
npm test            # Jest tests (domain logic and screens)
npm start           # Expo dev server; then press "a" for a connected Android
```

`npm run android`, `npm run ios` and `npm run web` start Expo targeting
that platform directly. The domain rules live in `src/domain/` and are
shared with the web app, so a change there affects both.

### Web app — `apps/app-web`

The web app needs the backend running first: Vite proxies `/api` to it so
the web app and the API share an origin and the session cookie works. In
development the email sign-in code is printed in the backend console.

```bash
cd backend && npm install && npm run dev   # terminal 1, API on http://127.0.0.1:8787
cd apps/app-web                            # terminal 2
npm install
npm run dev         # http://127.0.0.1:5174/app/
npm run typecheck
npm test            # Vitest
npm run build       # type-checks, then builds to dist/
```

### Backend — `backend`

```bash
cd backend
npm install
npm run dev         # API on http://127.0.0.1:8787 (tsx watch)
npm run typecheck
npm test            # Vitest
```

No database setup is needed for local development: without a
`DATABASE_URL`, the server uses PGlite (real PostgreSQL running inside
the process) stored in a local `.pglite/` folder, and applies the
migrations in `drizzle/` on startup. Set `DATABASE_URL` only when you
want to point it at a real PostgreSQL; then `npm run db:migrar` applies
pending migrations to that database, and `npm run db:generar` generates a
new migration after a schema change.

In development no credentials are required: the email code is printed to
the server console, and the Stellar settings default to the public
testnet deployment. Never commit real secrets, and never log personal
data (emails, names) or secrets.

### Landing page — `apps/landing`

Static, with no dependencies and no build step:

```bash
python3 -m http.server 8123 --directory apps/landing   # http://localhost:8123
node --test apps/landing/calculo.test.js               # calculator tests
```

Note that `apps/landing/calculo.js` repeats the fee calculations from
`apps/mobile/src/domain/`: if the fees change in the app, change them
there too. Publishing is manual (`npm run build:landing` in
`apps/app-web`, then `npx vercel --prod` in `apps/landing`) and is done
by the maintainers — a pull request never publishes anything.

### Contracts — `contracts`

```bash
cd contracts
cargo test                 # tests for the four contracts
stellar contract build     # compile to WebAssembly
```

Always build with `stellar contract build`, never `cargo build`:
`soroban-sdk` 28 refuses to compile a contract unless the Stellar CLI
invokes it, because the CLI does a post-processing step that `cargo`
alone does not.

**Do not change contract logic** in `contracts/contracts/*/src/lib.rs`.
It is maintained by the core team, and pull requests that modify it will
not be merged. Contract tests, documentation and tooling around the
contracts are welcome. Deploying to testnet
(`contracts/scripts/testnet.sh`) is also a maintainer task: every deploy
creates new contracts and replaces the deployed addresses.

## Branch and pull request rules

- Work on a branch in your fork and open the pull request against
  `main`.
- **One issue per pull request**, and reference that issue in the pull
  request description.
- CI must pass. [`.github/workflows/ci.yml`](.github/workflows/ci.yml)
  runs on every push to `main` and every pull request, with three jobs:
  the mobile app (`npm ci`, type-check, tests), the backend (`npm ci`,
  type-check, tests against PGlite and against a real PostgreSQL), and
  the contracts (`cargo test --workspace --locked` and
  `stellar contract build`).
- Before opening the pull request, run the same checks locally for the
  package you touched: `npm run typecheck` and `npm test` in that
  package (for contracts, `cargo test` and `stellar contract build`).
  Say in the pull request which commands you ran and on which OS.
- Keep the change scoped to the issue. If you find something else, open
  a separate issue instead of folding it into the same pull request.

## Product language rules

These rules are part of the product, not style preferences. They apply
to code, comments, UI text and documentation:

- Say **"circle"** (in Spanish, *círculo de ahorro* — a savings circle):
  an agreement between peers executed by software that none of the
  parties can alter.
- Never use the words **"tanda"**, **"cundina"**, **"caja de ahorro"**
  or **"seguro"**. They carry regulatory connotations in Mexico and evoke
  the organizer-holds-the-money model Órbita exists to replace. The
  protection mechanism is the *Fondo de Protección* (Protection Fund), a
  contingency fund, and must be described that way.
- The user never sees the words **wallet**, **gas**, **XLM** or **seed
  phrase** (in Spanish, *frase semilla*) in any screen. The user sees
  pesos, a wheel with everyone's turn, and a button.
- Spanish terms used in the code are explained the first time they
  appear in documentation. For example, *cuota* is the fixed weekly
  contribution each member makes, and *turno* is a member's turn to
  receive the pot.

## Safety rules

- Everything runs on testnet. Do not point code, scripts or examples at
  mainnet, and do not use real money or real personal data in tests,
  fixtures or screenshots.
- Never log personal data (emails, names) or secrets, and never commit
  credentials, keys or `.env` files.
- The platform never custodies user money. A change that would let
  Órbita (or any single party) move, hold or withdraw user funds breaks
  the legal basis of the product and will not be merged.
