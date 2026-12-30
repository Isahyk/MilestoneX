# MilestoneX MVP1 — System Architecture

**Phase 2 · Draft 0.1 · 30 December 2026**  
**Status:** Initial architecture draft — frontend framework approved; remaining implementation choices pending.

## 1. Architecture Goals

- Keep escrow and settlement logic enforceable on-chain.
- Keep private user information, evidence files and application-only data off-chain.
- Make confirmed blockchain state authoritative for financial operations.
- Separate user-interface concerns from contract permissions and validation.
- Keep MVP1 limited to Base Sepolia and the existing CAPMAN test token.

## 2. High-Level Components

| Component | Responsibility | Authority |
|---|---|---|
| Next.js + TypeScript frontend | User interface for clients, freelancers, resolvers and administrators | No authority over escrow or contract permissions |
| Wallet | Holds user keys, connects to the app and signs transactions | User-controlled transaction approval |
| Smart contracts | Project lifecycle, milestone states, escrow accounting, fees, resolver registry and settlement | Authoritative for on-chain rules and funds |
| CAPMAN ERC-20 | Payment token used by the escrow contract | Token contract controls token transfer behaviour |
| Backend services | Wallet-signature authentication, off-chain application operations and notification delivery | Must not override confirmed contract state |
| Database | User profiles, application records, notification state and indexed references | Read model; not authoritative for funds |
| Evidence storage | Stores off-chain evidence files and controls access | Off-chain content source; contract stores only required references or hashes |
| Blockchain event indexer | Reads contract events and builds searchable project and transaction history | Derived data; must be replayable from chain events |
| Base Sepolia RPC | Reads blockchain data and submits signed transactions | Blockchain access layer, not an independent source of truth |

## 3. Trust Boundaries

1. **User device and frontend:** Treat all user input and displayed client-side state as untrusted. Validate inputs again in trusted services and contracts.
2. **Wallet:** The application must never request or store seed phrases or private keys. Users approve transactions in their wallet.
3. **Backend and database:** Treat as potentially stale or unavailable. They must not authorise escrow transfers or decide contract outcomes.
4. **Evidence storage:** Apply access controls to private evidence. Do not put personal or confidential information directly on-chain.
5. **Smart contracts:** Enforce roles, project and milestone states, funding conditions, resolver eligibility and capacity, fee calculations, and settlement rules.
6. **External token and RPC services:** Verify the configured CAPMAN address and handle failed, delayed or inconsistent RPC responses safely.

## 4. Financial Source of Truth

The deployed contracts on Base Sepolia are authoritative for:

- Project and milestone states.
- Freelancer acceptance and project funding.
- Escrow balances and settlement transfers.
- Platform and resolver fee calculations and recipients.
- Resolver assignment and funded-active capacity accounting.
- Dispute outcomes and cancellation settlement.

The database and indexer may make this information easier to search and display, but must not be used to invent or override financial status. The interface must distinguish pending transactions from confirmed transactions.

## 5. Main Data Flows

### 5.1 Project creation and funding

1. The client connects a wallet and selects Base Sepolia.
2. The frontend validates the project form and asks the wallet to sign the project-creation transaction.
3. The contract validates the terms, assigns an eligible resolver and records the project.
4. The freelancer reviews and accepts or rejects the project on-chain.
5. The client approves the required CAPMAN allowance and funds the exact project budget.
6. The contract verifies the transfer and updates funding and resolver-capacity state atomically.
7. Confirmed contract events are indexed for application views and notifications.

### 5.2 Milestone settlement

1. An authorised participant initiates the relevant action through the frontend.
2. The wallet signs the transaction.
3. The contract checks caller permissions, project and milestone state, available escrow and fee rules.
4. The contract performs all required token transfers and state updates atomically.
5. The frontend shows success only after confirmation; failed transactions are shown as failed.
6. The indexer updates the read model from confirmed events.

### 5.3 Evidence and off-chain records

1. An authenticated participant uploads evidence to the selected storage service.
2. The backend checks access rights and validates file metadata and limits.
3. The storage service returns a reference.
4. The relevant reference or content hash is linked to the on-chain project or dispute where required.
5. Private evidence access is restricted to authorised participants and the assigned resolver.

## 6. Initial Technology Decisions

| Area | Decision | Status |
|---|---|---|
| Frontend framework and language | Next.js + TypeScript | Approved |
| Smart contract framework | Foundry | Approved |
| Blockchain network | Base Sepolia | Approved |
| Payment token | Existing CAPMAN ERC-20 test token | Approved; deployment details require verification |
| Wallet integration library | wagmi + viem | Proposed; pending approval |
| Backend implementation | To be decided | Pending |
| Database | PostgreSQL proposed | Pending |
| Evidence storage | Private object storage proposed | Pending |
| Event indexing | Dedicated indexer or backend event worker to be decided | Pending |
| Hosting and deployment | To be decided | Pending |

## 7. MVP1 Architecture Constraints

- No mainnet deployment.
- No private-key custody by MilestoneX.
- No backend-controlled escrow transfers.
- No financial decision based solely on database records or frontend state.
- No direct storage of confidential evidence or personal information on-chain.
- No automatic payment or refund caused by inactivity.
- No administrative function that can arbitrarily withdraw or redirect escrow funds.

## 8. Open Architecture Decisions

The following must be resolved before implementation:

1. Wallet connection and transaction library selection.
2. Backend responsibilities and authentication design.
3. Database schema and ownership of off-chain records.
4. Evidence storage provider, access model and retention.
5. Blockchain event indexing and confirmation strategy.
6. Hosting, secrets management, monitoring and deployment.
7. Contract-to-frontend interface and generated ABI/type workflow.

---

**Document owner:** MilestoneX Project  
**Version:** Draft 0.1  
**Date:** 30 December 2026
