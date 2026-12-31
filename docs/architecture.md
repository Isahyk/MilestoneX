# MilestoneX MVP1 — System Architecture

**Phase 2 · Draft 0.3 · 31 December 2026**  
**Status:** Revised architecture draft — roadmap diagrams, function-level events/tests and trust boundaries expanded; approved technology choices recorded. Contract implementation follows [Contract Specification v1.1](contract-spec.md) and DEC-032–038 for the final ABI, stale-state checks, settlement, resolver rotation and dual-token accounting.

## 1. Architecture Goals

- Keep escrow and settlement logic enforceable on-chain.
- Keep private user information, evidence files and application-only data off-chain.
- Make confirmed blockchain state authoritative for financial operations.
- Separate user-interface concerns from contract permissions and validation.
- Keep MVP1 limited to Base Sepolia and two fixed ERC-20 test token deployments, CAPMAN and MilestoneX Mock USDC (mUSDC).

## 2. High-Level Components

| Component | Responsibility | Authority |
|---|---|---|
| Next.js + TypeScript frontend | User interface for clients, freelancers, resolvers and administrators | No authority over escrow or contract permissions |
| Wallet | Holds user keys, connects to the app and signs transactions | User-controlled transaction approval |
| Smart contracts | Project lifecycle, milestone states, escrow accounting, fees, resolver registry and settlement | Authoritative for on-chain rules and funds |
| CAPMAN and Mock USDC ERC-20s | Two immutable approved payment tokens (CMT 18 decimals expected, mUSDC 6); one per project | Each token contract controls its own transfer behaviour; mock is not official USDC or redeemable |
| Backend services (Next.js Route Handlers) | Wallet-signature authentication, off-chain application operations and notification delivery | Must not override confirmed contract state |
| Database | User profiles, application records, notification state and indexed references | Read model; not authoritative for funds |
| Evidence storage (Cloudflare R2) | Stores off-chain evidence files in a private bucket; access is issued through short-lived authorised upload/download URLs | Off-chain content source; contract stores only required references or hashes |
| Blockchain event indexer (self-hosted Node.js worker using viem) | Polls Base Sepolia contract logs, waits for the configured confirmation threshold and updates PostgreSQL read models | Derived data; must be replayable from canonical chain events |
| Base Sepolia RPC | Reads blockchain data and submits signed transactions | Blockchain access layer, not an independent source of truth |

## 3. Trust Boundaries

1. **User device and frontend:** Treat all user input and displayed client-side state as untrusted. Validate inputs again in trusted services and contracts.
2. **Wallet:** The application must never request or store seed phrases or private keys. Users approve transactions in their wallet.
3. **Backend and database:** Treat as potentially stale or unavailable. They must not authorise escrow transfers or decide contract outcomes.
4. **Evidence storage:** Apply access controls to private evidence. Do not put personal or confidential information directly on-chain.
5. **Smart contracts:** Enforce roles, project and milestone states, funding conditions, resolver eligibility and capacity, fee calculations, and settlement rules.
6. **External token and RPC services:** Verify both configured token addresses, their expected decimals and deployed code and handle failed, delayed or inconsistent RPC responses safely.
7. **Administrator authority:** Restrict administrators to resolver-registry management, permitted pre-funding reassignment and treasury configuration for new projects. Admin functions must not withdraw, redirect, pause or override escrow settlement. Enforce role checks on-chain and emit auditable events. Administrator custody is governed by DEC-026 (Safe 2-of-3, with the documented temporary testnet solo-custody exception); signer replacement requires the existing Safe threshold. A compromised funded resolver key has no emergency reassignment path in MVP1. Suspending a resolver prevents new assignments only; it does not revoke that resolver's authority over already-funded projects.
8. **Wallet identity and signed nonces:** Treat a connected wallet address as unverified until the backend validates a domain-bound, expiring, single-use signed nonce. Bind the challenge to the intended domain, wallet address, chain/application context and expiry; consume the nonce atomically after successful verification. A backend session must never substitute for contract-level wallet authorization.
9. **Event indexing and chain reorganisations:** Treat indexed data as a replayable read model. Process canonical confirmed logs idempotently using a unique key such as chain ID, transaction hash and log index; track block hashes and confirmation status. If a reorganisation removes a processed block, roll back or mark its derived records non-canonical and replay the replacement canonical chain. Never trigger irreversible off-chain actions from unconfirmed logs.

## 4. Financial Source of Truth

The deployed contracts on Base Sepolia are authoritative for:

- Project and milestone states.
- Freelancer acceptance and project funding.
- Escrow balances and settlement transfers.
- Platform and resolver fee calculations and recipients.
- Resolver assignment and funded-active capacity accounting.
- Dispute outcomes and cancellation settlement.

PostgreSQL stores application profiles, off-chain records and the indexer's searchable read model. The database and indexer may make on-chain information easier to search and display, but must not be used to invent or override financial status. The interface must distinguish pending transactions from confirmed transactions.

## 5. Main Data Flows

### 5.1 Project creation and funding

1. The client connects a wallet and selects Base Sepolia.
2. The frontend reads the fixed allowed token addresses/metadata, requires client selection of exactly one, parses amounts in that token's smallest unit, validates the project form and asks the wallet to sign the project-creation transaction.
3. The contract validates the terms and selected token against the immutable allowlist, assigns an eligible resolver and records the project token immutably. A versioned canonical terms hash is required under DEC-029.
4. The freelancer reviews and accepts or rejects the project on-chain.
5. The client approves the required allowance on the project's stored token address and funds the exact project budget.
6. The contract applies funding and resolver-capacity state effects, performs `transferFrom`, verifies the exact amount received and emits the funding event. Any failure reverts the entire transaction, including the earlier state and counter updates.
7. Confirmed contract events are indexed for application views and notifications.

### 5.2 Milestone settlement

1. An authorised participant initiates the relevant action through the frontend.
2. The wallet signs the transaction.
3. The contract checks caller permissions, project and milestone state, available escrow for the stored token, per-token liability and fee rules.
4. The contract applies the relevant state and accounting effects before external token calls, then performs all required token transfers atomically.
5. The frontend shows success only after confirmation; failed transactions are shown as failed.
6. The indexer updates the read model from confirmed events.

### 5.3 Evidence and off-chain records

1. An authenticated participant requests an upload URL from a Next.js Route Handler. The handler verifies project access and issues a short-lived, object-specific upload URL for the private Cloudflare R2 bucket.
2. The backend checks access rights and enforces file size, allowed content types and safe object-key rules before authorising upload.
3. The upload completes directly to R2; the backend records the opaque object key and metadata in PostgreSQL.
4. The relevant reference or content hash is linked to the on-chain project or dispute where required.
5. The bucket must remain private. Downloads require a fresh, short-lived URL issued only after checking that the requester is a project participant or the assigned resolver. Never expose R2 credentials or permanent public object URLs in the browser.

## 6. Initial Technology Decisions

| Area | Decision | Status |
|---|---|---|
| Frontend framework and language | Next.js + TypeScript | Approved |
| Smart contract framework | Foundry | Approved |
| Blockchain network | Base Sepolia | Approved |
| Payment tokens | CAPMAN (CMT) and locally self-deployed MilestoneX Mock USDC (mUSDC); fixed pair, one per project | Approved; both Base Sepolia deployments require verification |
| Wallet integration library | wagmi + viem | Approved |
| Backend implementation | Next.js Route Handlers (API routes) | Approved for MVP1 |
| Database | PostgreSQL | Approved for MVP1; schema and hosting pending |
| Evidence storage | Cloudflare R2 Standard with a private bucket | Approved for MVP1; account setup and access implementation pending |
| Event indexing | Self-hosted Node.js worker using viem and PostgreSQL | Approved for MVP1; runtime hosting and confirmation threshold configuration pending |
| Hosting and deployment | To be decided | Pending |

## 7. MVP1 Architecture Constraints

- No mainnet deployment.
- No private-key custody by MilestoneX.
- No backend-controlled escrow transfers.
- No financial decision based solely on database records or frontend state.
- No direct storage of confidential evidence or personal information on-chain.
- No automatic payment or refund caused by inactivity.
- No administrative function that can arbitrarily withdraw or redirect escrow funds.

## 8. Implementation Decision Reference

The consolidated list of pending implementation and architecture decisions is maintained in Section 13. Section 6 is the single source for technology-choice status.

---

## 9. Architecture Diagrams

### 9.1 System context

```mermaid
graph LR
    C["Client"] --> WEB["Browser app"]
    F["Freelancer"] --> WEB
    R["Resolver"] --> WEB
    A["Administrator"] --> WEB
    WEB --> W["Wallet"]
    W --> WEB
    WEB --> API["Application API"]
    W --> RPC["Base Sepolia"]
    WEB --> RPC
    API --> DB["PostgreSQL"]
    API --> STORE["Private file storage"]
    IDX["Event indexer"] --> RPC
    IDX --> DB
    RPC --> ESC["Escrow contract"]
    ESC --> RPC
    ESC -->|CMT projects| CMT["CAPMAN ERC-20"]
    CMT --> ESC
    ESC -->|mUSDC projects| MUSDC["Mock USDC ERC-20"]
    MUSDC --> ESC
```

### 9.2 Container view

```mermaid
flowchart TB
    subgraph Client
        WEB[Next.js + TypeScript]
        WALLET[Browser wallet]
    end
    subgraph Application services
        API[Next.js Route Handlers]
        IDX[Event indexer]
        DB[(PostgreSQL)]
        STORE[(Private Cloudflare R2 bucket)]
    end
    subgraph Base Sepolia
        ESC[Milestone escrow contract]
        CMT[CAPMAN ERC-20]
        MUSDC[Mock USDC ERC-20]
    end
    WEB -->|connect and request signatures| WALLET
    WALLET -->|signed transaction response| WEB
    WEB -->|HTTPS| API
    WEB -->|wagmi + viem| ESC
    WEB -->|approve for CMT project| CMT
    WEB -->|approve for mUSDC project| MUSDC
    API --> DB
    API --> STORE
    IDX -->|confirmed logs| ESC
    IDX --> DB
    ESC -->|CMT transfers| CMT
    ESC -->|mUSDC transfers| MUSDC
```

### 9.3 Project lifecycle

```mermaid
graph TD
    A[Project created] --> B[Created]
    B -->|Freelancer accepts| C[Accepted]
    C -->|Resolver reassigned before funding| B
    B -->|Either party cancels or freelancer rejects| D[Cancelled]
    C -->|Either party cancels| D
    C -->|Client funds project| E[Funded]
    E -->|All milestones reach a final state| F[Completed]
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
    participant T as Project token (CMT or mUSDC)
    participant E as Escrow
    C->>W: Fund project
    W->>T: approve(escrow, budget)
    T-->>W: approval confirmed
    W->>E: fundProject(projectId, expectedAssignmentVersion)
    E->>E: check caller, acceptance version, resolver and capacity
    E->>E: apply funding state and resolver count effects
    E->>T: transferFrom(client, escrow, budget)
    E->>E: verify exact amount received
    E-->>W: ProjectFunded event
    W-->>C: Show funded after confirmation
```

The contract must revert atomically if the token transfer or exact-receipt check fails. The sequence follows checks-effects-interactions; a revert also rolls back the earlier state and counter effects.


### 9.6 Submit work sequence

```mermaid
sequenceDiagram
    actor F as Freelancer
    participant WEB as Web app
    participant API as Backend API
    participant STORE as Private storage
    participant W as Wallet
    participant E as Escrow contract
    F->>WEB: Prepare work description and evidence
    WEB->>API: Request upload authorization
    API->>API: Verify signed session and project access
    API-->>WEB: Upload authorization
    WEB->>STORE: Upload evidence
    STORE-->>WEB: Evidence reference
    WEB->>W: Request submitMilestone(projectId, milestoneId, expectedVersion, submissionHash)
    W->>E: Signed transaction
    E->>E: Check freelancer, funded project and milestone state/version
    E->>E: Record submissionHash and timestamp
    E-->>WEB: MilestoneSubmitted event
    WEB-->>F: Show submitted after confirmation
```

Evidence upload is an off-chain operation. The contract submission transaction records only the submissionHash and timestamp; descriptions, evidence files and communications remain off-chain. A failed or reverted transaction must not show the milestone as submitted.

### 9.7 Release payment sequence

```mermaid
sequenceDiagram
    actor C as Client
    participant WEB as Web app
    participant W as Wallet
    participant E as Escrow contract
    participant T as Project token (CMT or mUSDC)
    C->>WEB: Review submitted milestone and allocation
    WEB-->>C: Show gross award, 2% fee and net payment
    C->>W: Approve milestone payment
    W->>E: approveAndPay(projectId, milestoneId, expectedVersion)
    E->>E: Check client, Submitted state/version and escrow accounting
    E->>E: Calculate platform fee and net payment
    E->>E: Mark milestone Paid and update project completion
    E->>T: Transfer freelancer net amount
    E->>T: Transfer platform fee to treasury
    E-->>WEB: MilestonePaid event
    WEB-->>C: Show payment after confirmation
```

The contract operation is atomic. State/accounting effects must follow checks-effects-interactions; if either transfer fails, the complete transaction reverts and the milestone remains Submitted.

### 9.8 Resolve dispute sequence

```mermaid
sequenceDiagram
    actor R as Assigned resolver
    participant WEB as Resolver interface
    participant W as Wallet
    participant E as Escrow contract
    participant T as Project token (CMT or mUSDC)
    R->>WEB: Review evidence and choose gross award
    WEB-->>R: Show 1% resolver fee, 2% platform fee and allocations
    R->>W: Confirm resolution
    W->>E: resolveDispute(projectId, milestoneId, expectedVersion, grossAward, reasonHash)
    E->>E: Check assigned resolver, Disputed state/version and closed evidence window
    E->>E: Validate award and calculate all allocations
    E->>E: Mark milestone Resolved and update project completion
    E->>T: Transfer resolver fee
    E->>T: Transfer freelancer net award
    E->>T: Transfer platform fee
    E->>T: Transfer client refund
    E-->>WEB: DisputeResolved event
    WEB-->>R: Show resolution after confirmation
```

The resolver fee is 1% of the full disputed milestone amount and is deducted before allocation. The platform fee is 2% of the freelancer gross award. All transfers and state changes must succeed or revert atomically.

### 9.9 Dispute lifecycle

```mermaid
stateDiagram-v2
    [*] --> EligibleState: Pending / Submitted / RevisionRequested
    EligibleState --> Disputed: eligible party opens dispute
    Disputed --> EvidenceWindow: record dispute and start 3-day window
    EvidenceWindow --> AwaitingDecision: evidence window closes
    EvidenceWindow --> Cancelled: accepted mutual cancellation
    AwaitingDecision --> Resolved: assigned resolver decides
    AwaitingDecision --> Cancelled: accepted mutual cancellation
    Disputed --> Cancelled: accepted mutual cancellation
    Resolved --> [*]
    Cancelled --> [*]
```

The diagram describes the dispute overlay on an individual milestone. The underlying milestone enters Disputed when the dispute opens. The resolver cannot decide before the three-day evidence window closes. Inactivity and elapsed deadlines do not automatically release or refund funds.

### 9.10 Deployment view

```mermaid
flowchart TB
    DEV[Developer workstation] -->|push and pull request| GIT[Git repository]
    GIT --> CI[CI checks: build, tests, static analysis]
    CI -->|approved deployment workflow| DEPLOY[Deployment operator / wallet]
    DEPLOY -->|deploy and configure| RPC[Base Sepolia RPC]
    RPC --> ESC[MilestoneX escrow contract]
    ESC <--> CMT[CAPMAN ERC-20]
    ESC <--> MUSDC[Mock USDC ERC-20]
    USERS[Client, freelancer, resolver and admin browsers] --> HOST[Hosted Next.js frontend]
    HOST -->|wallet-signed transactions and reads| RPC
    HOST -->|HTTPS| API[Backend API]
    API --> DB[(PostgreSQL)]
    API --> STORE[(Private evidence storage)]
    IDX[Event indexer / worker] -->|canonical confirmed logs| RPC
    IDX --> DB
```

Deployment order: deploy/verify CAPMAN and mUSDC on Base Sepolia and deploy/verify the Safe, then deploy the escrow once with both immutable token addresses, treasury and Safe. Distribute test balances through ordinary ERC-20 transfers. This is a logical deployment view, not a final vendor or hosting selection. Frontend/API hosting, database hosting, indexer runtime hosting, CI provider, deployment-key custody and monitoring remain pending decisions. The administrator/deployer must not gain a path to withdraw or redirect escrow funds.

### 9.11 Event Indexing Operation
- Run the indexer as a separate Node.js worker process, not inside a user-facing Next.js request.
- Use viem to read MilestoneX contract logs from the Base Sepolia RPC and PostgreSQL to persist the indexing cursor, processed logs and derived read models.
- Process only logs behind a configurable confirmation threshold. Do not send notifications or trigger other irreversible off-chain actions from unconfirmed logs.
- Make processing idempotent with a unique key based on chain ID, transaction hash and log index. Persist the source block number and block hash.
- Before advancing the cursor, verify canonical block hashes. On a detected reorganisation, mark affected derived records non-canonical, roll back affected projections and replay logs from the last known canonical checkpoint.
- Keep the contract as the financial source of truth. The indexer must never initiate or authorise escrow transfers.
- Start with a single worker instance for MVP1; use database locking or an advisory lock to prevent two instances from processing the same chain range concurrently.

## 10. Data Ownership

| Data | Authority | Application copy | Notes |
|---|---|---|---|
| Participants, resolver, treasury, token and fee rates | Smart contract | Database/indexer | Resolver is provisional until funding |
| Project and milestone states | Smart contract | Database/indexer | Confirmed chain state is authoritative |
| Amounts, deadlines and revision count | Smart contract | Database/indexer | Use stored token address, raw integer smallest units (precision by token) and Unix timestamps |
| Submission, dispute and cancellation timestamps | Smart contract | Database/indexer | Used for time-window eligibility |
| Project title, description, deliverables and acceptance criteria | Off-chain agreement plus on-chain terms hash | PostgreSQL and private R2 as applicable | Versioned canonical terms hash commits to the exact ordered terms; full content remains off-chain |
| Evidence files | Private Cloudflare R2 bucket | PostgreSQL object key and metadata | Authorise each upload/download; store only necessary reference/hash on-chain |
| Profiles, skills, email and notification settings | Database | None | Never store on-chain |
| Sessions and authentication nonces | Backend/database | None | Expiring, single-use and signature-verified |

**Approved terms hash (DEC-029):** store the human-readable project agreement off-chain and a versioned `keccak256(abi.encode(...))` commitment on-chain. The schema includes the schema version; client and freelancer; project deadline; hash of project scope text; ordered milestone commitments (stable index, amount, deadline, deliverables hash and acceptance-criteria hash); total budget; selected approved token address; treasury; and both fee rates. Hash UTF-8 text bytes before inclusion. Do not use ambiguous concatenation or JSON serialization. The contract stores the hash and schema version at creation; both are immutable. The freelancer accepts only by supplying the expected terms hash and expected current resolver, each checked against stored project values. Resolver reassignment clears acceptance and requires renewed acceptance.

## 11. Contract Function Map

The table lists the MVP1 state-changing entry points, expected event evidence and minimum function-level tests. The final ABI and event signatures are normative in [Contract Specification v1.1](contract-spec.md). This matrix summarizes behavior; the specification controls exact arguments and payloads. Read-only getters are omitted.

| Function | Caller | Main preconditions | Main effect | Event | Minimum test plan |
|---|---|---|---|---|---|
| `createProject` | Client | Valid terms; 1–10 positive milestones; valid future deadlines; distinct participants; approved selected token; expected treasury; eligible resolver | Creates project with immutable selected token and provisional resolver assignment | `ProjectCreated` | Both allowed tokens; unsupported token fails; invalid milestone count/amount/deadline; budget mismatch; participant collision; no eligible resolver; token and other event fields match stored state |
| `acceptProject(projectId, expectedResolver, expectedTermsHash, expectedAssignmentVersion)` | Freelancer | Project Created; caller is nominated freelancer; expected resolver, terms hash and assignment version match current stored values | Records acceptance | `ProjectAccepted` | Correct freelancer and matching values succeed; wrong caller, stale resolver or mismatched terms hash fail; repeat acceptance fails |
| `rejectProject` | Freelancer | Project Created; caller is nominated freelancer | Permanently cancels unfunded project and all milestones | `ProjectRejected`, `ProjectCancelled` | Correct freelancer succeeds; wrong caller/state fails; all milestones become Cancelled; no token transfer or resolver counter change; cannot accept/fund afterwards |
| `cancelUnfunded` | Client or freelancer | Project not funded and not final; caller is a project participant | Independently cancels unfunded project and its milestones | `ProjectCancelled` | Either participant succeeds; unrelated caller fails; funded/final project fails; all milestones become Cancelled; no token transfer or resolver counter change |
| `reassignResolver` | Administrator | Project unfunded; current resolver inactive or full; expected assignment version matches; replacement approved, active, below capacity and distinct from participants | Changes provisional resolver, returns project to Created and clears freelancer acceptance | `ResolverReassigned` | Unauthorized caller fails; invalid/inactive/full/conflicting resolver fails; funded project cannot be reassigned; prior acceptance cleared; event emitted |
| `fundProject` | Client | Accepted; expected assignment version matches; exact full budget; correct token; resolver active, distinct and below capacity | Transfers exact budget, marks project funded, locks resolver and increments resolver capacity once | `ProjectFunded` | Exact funding succeeds in either stored token; partial/excess receipt, wrong-token allowance, inactive resolver or full capacity fail; failed or fee-on-transfer token reverts all state/counter changes; duplicate funding fails; exact event values; count increments once |
| `submitMilestone` | Freelancer | Funded project; milestone Pending or RevisionRequested; valid submissionHash; if Pending after deadline, no dispute has been opened | Records submission hash and timestamp; description and evidence remain off-chain | `MilestoneSubmitted` | Correct freelancer succeeds; wrong caller/state fails; zero/invalid hash fails; late Pending submission succeeds before dispute and is marked late from the on-chain timestamp; dispute-first race blocks submission; submission-first race moves milestone to Submitted; duplicate submission fails |
| `requestRevision` | Client | Milestone Submitted; fewer than two rounds used | Records revision request and increments revision count | `RevisionRequested` | Correct client succeeds; wrong caller/state fails; maximum two rounds enforced; event count and state match |
| `approveAndPay` | Client | Funded project; milestone Submitted; sufficient escrow | Pays freelancer net award and treasury fee; marks milestone Paid | `MilestonePaid` | Correct client succeeds; wrong caller/state fails; 2% fee and rounding boundaries; exact recipients/amounts; transfer failure rolls back all transfers and state; duplicate payment fails; event matches transfers |
| `openDispute` | Eligible client or freelancer under Product Rules | Milestone and caller meet the applicable dispute trigger | Marks milestone Disputed and starts evidence window | `DisputeOpened` | Each allowed role/state/time condition; forbidden role and early boundary fail; duplicate dispute fails; evidence deadline and event timestamp correct |
| `resolveDispute` | Locked assigned resolver | Disputed; evidence window closed; award between zero and amount remaining after resolver fee | Pays resolver, freelancer, treasury and client; marks milestone Resolved | `DisputeResolved` | Only assigned resolver succeeds; before evidence close fails; award lower/upper boundaries; 1% resolver fee and 2% platform fee including zero award; rounding; all recipients/amounts; any transfer failure rolls back every transfer and state; duplicate resolution fails |
| `proposeCancellation` | Client or freelancer | Funded active project; no active proposal; valid gross awards for all unsettled milestones | Opens proposal and records per-milestone allocations, expiry, current state and version snapshots after validating supplied expected versions | `CancellationProposed` | Either participant may propose; invalid awards/settled milestones/active proposal fail; proposal contents, seven-day expiry and each affected milestone's state/version recorded |
| `acceptCancellation` | Other participant | Active, unexpired and non-stale proposal; caller is not proposer; all covered milestone state/version snapshots still match | Atomically distributes agreed allocations and marks included unsettled milestones Cancelled | `CancellationAccepted`, `MilestoneCancelled`, `ProjectCompleted` when applicable | Only counterparty succeeds; expired/stale/proposer calls fail; changed state/version on any covered milestone makes proposal stale; 2% fee and no resolver fee; exact recipients/amounts; failed transfer reverts all changes; settled milestones unchanged; resolver count decremented once if project first becomes final |
| `rejectCancellation` | Other participant | Active proposal; caller is counterparty | Closes proposal without distributions; project remains active | `CancellationRejected` | Only counterparty succeeds; proposer/unrelated caller fails; proposal closes; no token transfer or milestone changes; new proposal may subsequently be opened |
| `withdrawCancellation` | Proposal creator | Active proposal; caller is proposer; proposal not accepted or expired | Closes proposal without distributions | `CancellationWithdrawn` | Proposer succeeds; counterparty/unrelated caller fails; inactive/expired proposal fails or is treated as already closed; no token transfer or milestone changes |
| `addResolver` | Administrator | Valid non-zero address not already approved | Adds resolver to approved registry | `ResolverAdded` | Unauthorized/zero/duplicate address fails; registry state and event match |
| `suspendResolver` | Administrator | Resolver exists and is currently active | Prevents resolver receiving new assignments; existing funded assignments remain valid | `ResolverSuspended` | Unauthorized/unknown/already suspended resolver fails; existing funded resolver can still resolve an eligible dispute; suspended resolver receives no new assignments; no escrow movement or reassignment; event emitted |
| `setTreasury` | Administrator | Non-zero address | Sets treasury for projects created subsequently | `TreasuryUpdated` | Unauthorized/zero address fails; existing projects retain recorded treasury; new projects use new treasury; event emitted |

**Fund-moving functions and required atomicity:** `fundProject`, `approveAndPay`, `resolveDispute` and `acceptCancellation` move only the selected project's token (CMT or mUSDC). Their tests must assert both token balances and contract state before and after success and failure. A failure in any token transfer must revert the entire operation, including every earlier transfer, milestone/project state change and resolver-capacity update. Assert emitted event values against actual transfer amounts.

**Resolver capacity accounting:** increment exactly once on successful funding; decrement exactly once when a funded project first becomes Completed or Cancelled. A project must not decrement once per milestone or on repeated final-state calls. Cover ordinary completion, dispute resolution that completes the project, mutual cancellation, and any final transition that can cancel a funded project.

**Accounting invariant:** for each funded project, `budget = total distributed + sum of unsettled milestone amounts`. For each supported token separately, balanceOf(escrow) must cover the sum of unsettled milestone amounts across funded projects in that same token; incrementally maintain L[token]. Unsolicited transfers may create surplus for one token but must not be attributed to a project or used as cross-token cover.

**Approved safeguards:** DEC-028 selects one non-upgradeable escrow contract instance to manage all MVP1 projects through isolated project IDs and accounting; no per-project child contracts or factory. DEC-029 specifies the versioned canonical terms hash. DEC-030 requires the expected resolver and expected terms hash on freelancer acceptance. DEC-031 requires per-milestone version counters and state/version snapshots for every unsettled milestone covered by a cancellation proposal; acceptance reverts if any covered milestone changed.
 
**Phase 5 refinements (DEC-032–038):** `createProject` requires expected treasury equality; `acceptProject`, `fundProject` and `reassignResolver` require the current assignment version. Every single-milestone mutation requires `expectedVersion`; `proposeCancellation` requires every allocation's expected version and proposal acceptance requires the current ID and unchanged snapshots. The UI must re-read and explicitly reconfirm stale actions, not silently retry. All fund movements verify coverage of per-token liability and exact escrow-balance deltas for the stored project token. Constructor fixes the two allowed addresses; createProject includes selected token and expected treasury; getTotalLiability(token) is token-specific. UI uses exact integer parsing with per-token decimals and separate totals, including in the dashboard, creation wizard, funding/approval dialogs and payment history. Indexer derives token address from project creation/read state, stores raw integer base units with chain and token address, groups/filters by token, and never sums or converts raw values across different tokens. Mock USDC is labelled as a self-deployed test asset, not USD or actual Circle USDC. Resolver rotation uses the bounded eligible queue described in the contract specification. Evidence is finalized off-chain before the deadline; uploads alone emit no on-chain event. The specific read/write/event ABI, exact canonical hash schema and test vector are defined in the contract specification.

## 12. Threat Model

| Threat | Main control | Verification test | Risk register |
|---|---|---|---|
| Unauthorised release or invalid transition | Contract caller, role and state checks | Test every role against every state-changing function | R-008 |
| Reentrancy or malicious token | Reentrancy guard, checks-effects-interactions and SafeERC20 | Reentrant and failing-token mocks | R-005 |
| Stale wallet transaction or reassignment ABA | Expected milestone/assignment versions, treasury equality, proposal ID and per-milestone snapshots | Delay approval across revision/resubmission; reassignment A→B→A; stale proposal creation/acceptance; default treasury race | R-023 |
| Double payment | One-way milestone states and exact-once accounting | Repeat settlement and terminal transitions | R-008 |
| Wrong token or amount | Fixed two-address allowlist, immutable project token, exact received-amount check | Unsupported token, wrong-token allowance, both precisions and fee-on-transfer mocks | R-002 |
| Cross-token liability, display or precision error | Independent per-token accounting, immutable selection, exact integer parsing/formatting | Fund/settle interleaved CMT/mUSDC projects; deficit in one does not block healthy token; reject excess decimal precision; show separate totals | R-026 |
| Paused or blacklisted token | Verify both tokens' controls; atomic revert | Failed-transfer tests | R-002 |
| Resolver abuse or collusion | Approved registry, assigned resolver, bounded award and recorded reason | Wrong-resolver and award-boundary tests | R-011 |
| Resolver capacity exceeded or inaccurate counter | Enforce the 10 funded-active-project cap on-chain; increment once at funding and decrement once at first terminal project state | Capacity boundary, failed funding and duplicate terminal-transition tests | R-018 |
| Compromised administrator | On-chain role checks; least privilege; no escrow access, pause, override or arbitrary transfer function; auditable events | Non-admin calls fail; admin cannot withdraw, redirect, pause or override escrow; only permitted registry/configuration actions succeed | R-019 |
| Administrator scope escalation | Restrict each admin entry point to its documented operation; treasury changes affect new projects only; resolver reassignment is pre-funding only | Test every admin function against funded projects, existing project treasury snapshots and escrow balances | R-019 |
| Wallet identity spoofing or nonce replay | Domain-bound, expiring, single-use signed nonce; verify recovered signer and consume nonce atomically | Wrong signer/domain/chain, expired nonce, reused nonce and concurrent replay tests | R-014 |
| Indexer duplicate processing or chain reorganisation | Idempotent event key, canonical block-hash tracking, confirmation policy and rollback/replay | Replay same log; process replacement block after reorg; verify no duplicate notification/payment record and correct canonical read model | R-015 |
| Signature replay/session compromise | Domain-bound, expiring, single-use nonce | Reuse, expiry and wrong-domain tests | R-014 |
| False transaction success | Wait for receipt and expected event | Reverted, dropped and replaced transaction tests | R-009 |
| Duplicate or reorganised events | Idempotent event keys and block-hash tracking | Replay and reorganisation tests | R-015 |
| Evidence or terms tampering | Content hashes and verified terms hash | Hash mismatch and access-control tests | R-010 |
| Malicious links or uploads | Safe rendering, file limits and per-project access | Unsafe URL, oversized file and cross-project access tests | R-010 |
| Timestamp boundary errors | Explicit inclusive/exclusive rules and block timestamp tests | Test exact deadline and window boundaries | R-016 |
| Backend/database compromise | Least privilege; no financial authority off-chain | Tamper with read model and verify chain remains authoritative | R-007, R-014 |
| Leaked secrets | Environment variables, secret scanning and restricted access | CI secret scan | R-012 |

**Resolver-key recovery limitation:** suspension alone does not recover a compromised resolver key. A separate emergency recovery policy for a confirmed compromised key remains a security and governance consideration; it must not silently redirect funds or change existing assignments. Do not implement an emergency reassignment mechanism without an explicit, reviewed decision and safeguards.

## 13. Pending Architecture Decisions

Section 6 is the single source of truth for technology-choice status. The following implementation decisions remain open and must be resolved before the relevant implementation work begins:

1. Signed-nonce challenge format, session lifetime and authentication design. The Next.js Route Handlers implementation is approved; authentication details remain open.
2. PostgreSQL schema and ownership of off-chain records.
3. R2 account setup, upload/download authorisation implementation, upload limits and retention policy.
4. Indexer runtime hosting and operational monitoring; set and verify the Base Sepolia confirmation threshold before deployment.
5. Frontend/API hosting, database hosting, secrets management, monitoring and deployment workflow.
6. Contract-to-frontend ABI and generated-type workflow.
7. CAPMAN and mock USDC Base Sepolia deployments, expected decimals, transfer behaviour and privileged token controls; mock fixed-supply amount and initial distribution wallet.

The following decisions are approved and must be implemented consistently:
- Late submission is allowed while a funded milestone remains Pending and no dispute has been opened; on-chain transaction order resolves a submission/dispute race. Submissions after the milestone deadline are marked late.
- Every milestone deadline must be on or before the project deadline. The project deadline is a schedule boundary only; late handling is milestone-specific.
- Privileged administration uses a Safe 2-of-3 multisig. Three independent signers are the required operating model. Until two additional trusted signers are available, one operator may temporarily control three separately stored keys for testnet only; this provides no independent control and is not acceptable for real-value funds. Three independent signers are mandatory before mainnet. The deployer must have no residual privileged role, and the backend must not custody administrator keys.
- The single escrow contract is non-upgradeable and has no proxy, upgrade path, pause, emergency withdrawal, token rescue, arbitrary transfer or dispute override. Use least-privilege access control, SafeERC20, ReentrancyGuard where appropriate, checks-effects-interactions, exact funding receipt checks, atomic settlement, bounded loops, comprehensive events and unit/fuzz/invariant testing.

Do not treat proposed technologies or safeguards as approved until the relevant decision is explicitly recorded in the decision log. The deployment diagram in Section 9.10 is logical and does not select hosting or infrastructure vendors.

## 14. Architecture Exit Gate

- [ ] System context, container, project/milestone state, funding, submit-work, release-payment, resolve-dispute, dispute-lifecycle and deployment diagrams reviewed and approved.
- [ ] Data ownership matrix approved.
- [ ] Threat model reviewed against the risk register.
- [ ] Every state-changing function has a caller, preconditions, state changes, event and test plan; each fund-moving function has atomic success/failure and balance assertions.
- [ ] Open architecture decisions resolved and recorded.

---

**Document owner:** MilestoneX Project  
**Version:** Draft 0.3  
**Date:** 31 December 2026  
**Reconciliation:** Architecture draft expanded against Product Rules Draft 1.5 and Phase 1 Requirements Draft 1.5. Remaining open infrastructure and payment-token verification items are listed in Section 13.
