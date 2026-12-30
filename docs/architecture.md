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
3. The contract validates the terms, assigns an eligible resolver and records the project. A canonical terms hash is an optional proposal pending Product Rules approval.
4. The freelancer reviews and accepts or rejects the project on-chain.
5. The client approves the required CAPMAN allowance and funds the exact project budget.
6. The contract applies funding and resolver-capacity state effects, performs `transferFrom`, verifies the exact amount received and emits the funding event. Any failure reverts the entire transaction, including the earlier state and counter updates.
7. Confirmed contract events are indexed for application views and notifications.

### 5.2 Milestone settlement

1. An authorised participant initiates the relevant action through the frontend.
2. The wallet signs the transaction.
3. The contract checks caller permissions, project and milestone state, available escrow and fee rules.
4. The contract applies the relevant state and accounting effects before external token calls, then performs all required token transfers atomically.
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


## 9. Architecture Diagrams

### 9.1 System context

```mermaid
flowchart LR
    C[Client] --> WEB[Browser app]
    F[Freelancer] --> WEB
    R[Resolver] --> WEB
    A[Administrator] --> WEB
    WEB <--> W[Wallet]
    WEB <--> API[MilestoneX API]
    W -->|signed transactions| RPC[Base Sepolia RPC]
    WEB -->|read contract state| RPC
    API --> DB[(PostgreSQL)]
    API --> STORE[(Private evidence storage)]
    IDX[Event indexer] -->|reads confirmed logs| RPC
    IDX --> DB
    RPC <--> CH[MilestoneX contracts]
    CH <--> TKN[CAPMAN ERC-20]
```

### 9.2 Container view

```mermaid
flowchart TB
    subgraph Client
        WEB[Next.js + TypeScript]
        WALLET[Browser wallet]
    end
    subgraph Application services
        API[Backend API]
        IDX[Event indexer]
        DB[(PostgreSQL)]
        STORE[(Private evidence storage)]
    end
    subgraph Base Sepolia
        ESC[Milestone escrow contract]
        TOKEN[CAPMAN ERC-20]
    end
    WEB <--> WALLET
    WEB -->|HTTPS| API
    WEB -->|wagmi + viem proposed| ESC
    WEB -->|approve| TOKEN
    API --> DB
    API --> STORE
    IDX -->|confirmed logs| ESC
    IDX --> DB
    ESC -->|token transfers| TOKEN
```

### 9.3 Project lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Accepted: freelancer accepts
    Accepted --> Created: resolver reassigned before funding
    Created --> Cancelled: cancel or reject
    Accepted --> Cancelled: cancel
    Accepted --> Funded: client funds
    Funded --> Completed: all milestones final
```

A dispute applies to an individual milestone; there is no separate project-level Disputed state. A funded project reaches Completed when all milestones are Paid, Resolved or Cancelled.

### 9.4 Milestone lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Submitted
    Submitted --> Paid
    Submitted --> RevisionRequested
    RevisionRequested --> Submitted
    Pending --> Disputed
    Submitted --> Disputed
    RevisionRequested --> Disputed
    Disputed --> Resolved
    Pending --> Cancelled
    Submitted --> Cancelled
    RevisionRequested --> Cancelled
    Disputed --> Cancelled
```

Submission and later transitions require a funded project. Before funding, project cancellation cancels its pending milestones.

### 9.5 Funding sequence

```mermaid
sequenceDiagram
    actor C as Client
    participant W as Web app
    participant T as CAPMAN
    participant E as Escrow
    C->>W: Fund project
    W->>T: approve(escrow, budget)
    T-->>W: approval confirmed
    W->>E: fundProject(projectId)
    E->>E: check caller, acceptance, resolver and capacity
    E->>E: apply funding state and resolver count effects
    E->>T: transferFrom(client, escrow, budget)
    E->>E: verify exact amount received
    E-->>W: ProjectFunded event
    W-->>C: Show funded after confirmation
```

The contract must revert atomically if the token transfer or exact-receipt check fails. The sequence follows checks-effects-interactions; a revert also rolls back the earlier state and counter effects.

## 10. Data Ownership

| Data | Authority | Application copy | Notes |
|---|---|---|---|
| Participants, resolver, treasury, token and fee rates | Smart contract | Database/indexer | Resolver is provisional until funding |
| Project and milestone states | Smart contract | Database/indexer | Confirmed chain state is authoritative |
| Amounts, deadlines and revision count | Smart contract | Database/indexer | Use token smallest units and Unix timestamps |
| Submission, dispute and cancellation timestamps | Smart contract | Database/indexer | Used for time-window eligibility |
| Project title, description, deliverables and acceptance criteria | Pending decision | Database proposed | A `termsHash` may be stored on-chain; requires explicit Product Rules and Requirements approval |
| Evidence files | Private object storage proposed | Storage metadata | Store only necessary reference/hash on-chain |
| Profiles, skills, email and notification settings | Database | None | Never store on-chain |
| Sessions and authentication nonces | Backend/database | None | Expiring, single-use and signature-verified |

**Terms hash proposal:** if approved, serialize all agreed project and milestone terms in a versioned canonical format, store the document off-chain and record its `keccak256` hash on-chain. The freelancer must verify the hash against the exact terms displayed before accepting. Define field order, encoding, number representation and optional fields. This changes the current data-ownership assumption and must not be implemented until Product Rules and Requirements are reconciled.

## 11. Contract Function Map

| Function | Caller | Main preconditions | Main effect |
|---|---|---|---|
| `createProject` | Client | Valid terms, 1–10 positive milestones, eligible resolver | Creates project and provisional resolver assignment |
| `acceptProject` | Freelancer | Project Created; expected resolver matches | Records acceptance |
| `rejectProject` | Freelancer | Project Created | Permanently cancels unfunded project |
| `reassignResolver` | Administrator | Unfunded project; new resolver eligible | Records reassignment, resets to Created and clears acceptance |
| `fundProject` | Client | Accepted; exact budget; resolver active, distinct and below capacity | Funds project, locks resolver and increments capacity once |
| `submitMilestone` | Freelancer | Funded; milestone Pending or RevisionRequested | Records submission |
| `requestRevision` | Client | Submitted; fewer than two rounds used | Records revision request |
| `approveAndPay` | Client | Funded; milestone Submitted | Pays freelancer and treasury; marks milestone Paid |
| `openDispute` | Eligible participant | Dispute eligibility rules satisfied | Marks milestone Disputed |
| `resolveDispute` | Locked resolver | Disputed; evidence window closed; award within permitted limit | Distributes funds and marks milestone Resolved |
| `proposeCancellation` | Either participant | Funded; no active proposal; valid awards | Opens mutual cancellation proposal |
| `acceptCancellation` | Other participant | Proposal active and not stale/expired | Settles unsettled milestones and marks them Cancelled |
| `addResolver`, `suspendResolver` | Administrator | Valid resolver address | Updates resolver registry |
| `setTreasury` | Administrator | Non-zero address | Changes treasury for new projects only |

All fund-moving functions must use reentrancy protection and safe token transfers. Apply checks-effects-interactions and ensure a failed transfer reverts the complete operation. The completion check decrements the resolver's funded-active count exactly once.

**Accounting invariant:** for each funded project, `budget = total distributed + sum of unsettled milestone amounts`. The contract balance must cover the sum of unsettled milestone amounts across all funded projects. Unsolicited token transfers may create surplus but must not be attributed to a project.

**Proposed safeguards:** have `acceptProject` include the expected resolver address to prevent an unnoticed reassignment race. Consider per-milestone version counters for cancellation proposals; only changes to milestones covered by a proposal should invalidate it.

## 12. Threat Model

| Threat | Main control | Verification test | Risk register |
|---|---|---|---|
| Unauthorised release or invalid transition | Contract caller, role and state checks | Test every role against every state-changing function | R-008 |
| Reentrancy or malicious token | Reentrancy guard, checks-effects-interactions and SafeERC20 | Reentrant and failing-token mocks | R-005 |
| Double payment | One-way milestone states and exact-once accounting | Repeat settlement and terminal transitions | R-008 |
| Wrong token or amount | Fixed token address and exact received-amount check | Wrong-token and fee-on-transfer mocks | R-002 |
| Paused or blacklisted token | Verify CAPMAN controls; atomic revert | Failed-transfer tests | R-002 |
| Resolver abuse or collusion | Approved registry, assigned resolver, bounded award and recorded reason | Wrong-resolver and award-boundary tests | R-011 |
| Resolver capacity exceeded or inaccurate counter | Enforce the 10 funded-active-project cap on-chain; increment once at funding and decrement once at first terminal project state | Capacity boundary, failed funding and duplicate terminal-transition tests | R-018 |
| Compromised administrator | No escrow access; restricted permissions and auditable events | Confirm admin cannot move or redirect funds | R-019 |
| Signature replay/session compromise | Domain-bound, expiring, single-use nonce | Reuse, expiry and wrong-domain tests | R-014 |
| False transaction success | Wait for receipt and expected event | Reverted, dropped and replaced transaction tests | R-009 |
| Duplicate or reorganised events | Idempotent event keys and block-hash tracking | Replay and reorganisation tests | R-015 |
| Evidence or terms tampering | Content hashes and verified terms hash if approved | Hash mismatch and access-control tests | R-010 |
| Malicious links or uploads | Safe rendering, file limits and per-project access | Unsafe URL, oversized file and cross-project access tests | R-010 |
| Timestamp boundary errors | Explicit inclusive/exclusive rules and block timestamp tests | Test exact deadline and window boundaries | R-016 |
| Backend/database compromise | Least privilege; no financial authority off-chain | Tamper with read model and verify chain remains authoritative | R-007, R-014 |
| Leaked secrets | Environment variables, secret scanning and restricted access | CI secret scan | R-012 |

**Known resolver limitation:** an unavailable or compromised resolver key can leave disputed funds locked. Current product rules imply suspension prevents new assignments but does not silently change existing funded assignments. Confirm whether a suspended resolver may still resolve existing disputes; if not, define a safe recovery process before implementation.

## 13. Technology Status and Open Decisions

| Area | Current position | Status |
|---|---|---|
| Frontend | Next.js + TypeScript | Approved |
| Smart contracts | Solidity + Foundry | Approved |
| Network | Base Sepolia | Approved |
| Payment token | Existing CAPMAN ERC-20 | Approved; address and behaviour require verification |
| Wallet integration | wagmi + viem | Proposed |
| Backend | Node.js API | Proposed |
| Database | PostgreSQL | Proposed |
| Evidence storage | Private object storage | Proposed |
| Event indexing | Dedicated indexer or backend event worker | Pending |
| Hosting and deployment | To be decided | Pending |

Before implementation, resolve:
1. Wallet connection and transaction library.
2. Backend responsibilities and authentication design.
3. Database schema and ownership of off-chain records.
4. Evidence storage provider, access model and retention.
5. Event indexing and confirmation strategy, including reorganisation recovery.
6. Hosting, secrets management, monitoring and deployment.
7. Contract-to-frontend ABI and generated-type workflow.
8. Whether to approve the single escrow contract, terms hash, expected-resolver check and per-milestone version counters.
9. Whether a suspended resolver may resolve disputes on already-funded projects, and the recovery path for a compromised key.
10. Whether milestone submissions remain allowed after their deadline until a dispute is opened.
11. Whether milestone deadlines must be on or before the project deadline.
12. Who holds the administrator key and how it is protected.

## 14. Architecture Exit Gate

- [ ] Architecture diagrams reviewed and approved.
- [ ] Data ownership matrix approved.
- [ ] Threat model reviewed against the risk register.
- [ ] Every fund-moving function has a caller, preconditions, state changes, event and test plan.
- [ ] Open architecture decisions resolved and recorded.
