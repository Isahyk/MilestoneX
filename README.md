# MilestoneX

A milestone-based decentralized freelance escrow platform designed to facilitate secure payments between clients and freelancers.

## Project Status

Under development — Testnet MVP.

- **Network:** Base Sepolia
- **Token:** CAPMAN (CMT), ERC-20
- **Environment:** Testnet only

## Main Features

- Project creation and acceptance
- Milestone-based escrow funding
- Work submission and approval
- Dispute resolution
- Payment release and refunds

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Next.js Route Handlers |
| Blockchain | Solidity, Base Sepolia |
| Smart contract development | Foundry |
| Wallet integration | Wagmi, Viem |
| Event indexer | Node.js, TypeScript |
| Database | PostgreSQL |
| Evidence storage | Cloudflare R2 |
| Package management | pnpm |
| Testing | Vitest, Foundry |
| CI | GitHub Actions |

## Repository Structure

```text
MilestoneX/
├── apps/
│   ├── web/           # Web application and API
│   └── api/           # Blockchain event indexer
├── packages/
│   └── shared/        # Shared types and utilities
├── contracts/         # Solidity smart contracts
├── docs/              # Project documentation
└── .github/workflows/ # Automated quality checks
```

## Prerequisites

- Git
- Node.js 22.22.0
- pnpm 10.34.11
- Foundry 1.8.3

## Local Setup

Clone the repository:

```bash
git clone --recurse-submodules https://github.com/Isahyk/MilestoneX.git
cd MilestoneX
```

Install pnpm and project dependencies:

```bash
npm install -g pnpm@10.34.11
pnpm install --frozen-lockfile
```

Start the web application:

```bash
pnpm dev
```

Visit http://localhost:3000.

Environment variable names are documented in `.env.example`. Never commit real credentials or private keys.

## Development Commands

| Command | Purpose |
|---|---|
| `pnpm dev` | Start the web application |
| `pnpm build` | Build workspace packages |
| `pnpm lint` | Check code quality |
| `pnpm format` | Format source code |
| `pnpm typecheck` | Check TypeScript types |
| `pnpm check` | Build shared package and run combined quality checks |
| `pnpm test` | Run application tests |
| `pnpm test:watch` | Run tests in watch mode |

`pnpm check` automatically builds the shared package before running linting, formatting checks and type-checking. Before running `pnpm typecheck` or starting development on a fresh clone, run `pnpm --filter @milestonex/shared build` if the shared package output has not been generated.

## Smart Contract Development

```bash
cd contracts
forge fmt --check
forge build
forge test
```

The Solidity compiler is pinned to version 0.8.28.

Implementation must follow [Contract Specification v1.0](docs/contract-spec.md) and the [Decision Log](docs/decision-log.md). Phase 5 documents the contract before coding; compilation of the placeholder project does not verify the escrow implementation. The Base Sepolia CAPMAN address, deployed Safe and contract security tests remain pre-deployment requirements.

## Contribution Workflow

1. Create a feature or fix branch.
2. Implement and test changes locally.
3. Commit and push the branch.
4. Open a pull request targeting `main`.
5. Ensure all required CI checks pass.
6. Squash and merge the pull request.

## Security

- Automated application and smart contract quality checks.
- Dependency vulnerability scanning.
- Gitleaks secret scanning in CI.
- Repository secret protection.
- Protected main branch.
- No private keys or credentials committed to the repository.

## Important Notice

MilestoneX is currently a testnet-only project. No real funds are involved. The application and smart contracts are under development and are not production-ready.