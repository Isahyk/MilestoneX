# MilestoneX – Decision Log

This document records approved product and technical decisions for MilestoneX. Decisions that are still awaiting verification or implementation are identified as pending.

## Decision Records

### DEC-001: Development Network
- **Decision:** Base Sepolia.
- **Reason:** Provides an Ethereum-compatible test environment for MVP1.
- **Status:** Approved.

### DEC-002: Payment Token (original decision; amended by DEC-038)
- **Original decision:** Reuse the CAPMAN ERC-20 design from the CapMan staking application.
- **Reason:** Avoid inventing a new design for CAPMAN.
- **Status:** CAPMAN remains approved; single-token exclusivity is superseded by DEC-038, which adds a self-deployed mock USDC. Actual Base Sepolia deployments and compatibility remain pending.

### DEC-003: Smart Contract Development Framework
- **Decision:** Foundry.
- **Reason:** Supports Solidity compilation, automated testing and deployment.
- **Status:** Approved.

### DEC-004: Project Participants
- **Decision:** One client and one freelancer per project.
- **Reason:** Keep MVP1 simple and reduce contract complexity.
- **Status:** Approved.
- **Constraint:** The client, freelancer and resolver must be three different addresses.

### DEC-005: Dispute Resolution and Resolver Assignment
- **Decision:** The platform maintains an approved resolver registry and assigns one resolver to each project. The client cannot select, replace or override the resolver.
- **Initial operating target:** Begin MVP1 operations with three approved resolvers. This is a launch target, not a hard-coded global maximum; the platform may approve additional resolvers as demand grows.
- **Capacity:** Each resolver may have no more than 10 funded active projects. Unfunded projects do not consume capacity.
- **Assignment:** The contract assigns an eligible resolver from the approved registry in rotation at project creation. An authorized platform administrator may reassign the resolver before funding. Reassignment must be recorded on-chain, returns the project to Created, clears prior freelancer acceptance and requires the freelancer to accept again before funding. The resolver assignment locks when funding succeeds.
- **Accounting:** Increase the resolver's funded-active count exactly once on successful funding; decrease it exactly once when the funded project first reaches Completed or Cancelled. Rejected or cancelled unfunded projects do not affect the count. Prevent duplicate decrements.
- **Funding guard:** Funding must revert if the assigned resolver is inactive, conflicts with the client or freelancer, or already has 10 funded active projects.
- **Reason:** Avoid a single-resolver bottleneck, prevent client-controlled selection and limit individual resolver workload.
- **Status:** Approved.
- **Constraint:** Only the resolver address recorded for that funded project may resolve its disputes. A resolver cannot withdraw funds independently or resolve unrelated milestones.

### DEC-006: Platform Fee
- **Decision:** 2% of the freelancer's gross milestone award.
- **Recipient:** Configured MilestoneX treasury.
- **Applies to:** Ordinary milestone approval, dispute resolution and mutual cancellation after funding.
- **Status:** Approved for MVP1.

### DEC-007: Resolver Fee
- **Decision:** 1% of the full disputed milestone amount.
- **Recipient:** Authorised resolver.
- **Applies to:** Dispute resolution only, including when the freelancer's award is zero.
- **Status:** Approved for MVP1.

### DEC-008: Milestone Settlement
- **Decision:** Milestones are settled individually.
- **Reason:** Allow completed milestones to be paid without waiting for the entire project.
- **Status:** Approved.

### DEC-009: Project Scope
- **Decision:** MVP1 is testnet-only on Base Sepolia and has no mainnet release.
- **Reason:** Validate functionality and security before considering production deployment.
- **Status:** Approved.

### DEC-010: Project Terms and Platform Configuration
- **Decision:** All project terms other than the resolver assignment are copied into each project and immutable after creation, including its selected approved token address (DEC-038), treasury address, fee rates and platform fee recipient. The contract assigns an eligible resolver from the approved registry in rotation at creation; the resolver address is provisional until funding and locks when funding succeeds.
- **Reassignment:** An authorized platform administrator may reassign the resolver before funding. Reassignment must be recorded on-chain, returns the project to Created, clears prior freelancer acceptance and requires the freelancer to accept again before funding. No resolver reassignment is permitted after funding.
- **Reason:** Protect the accepted settlement terms while allowing the platform to manage resolver eligibility and capacity before funds are committed.
- **Status:** Approved.
- **Implication:** Other project terms cannot be changed after creation. Resolver changes before funding must follow the controlled reassignment and re-acceptance process.

### DEC-011: Project and Milestone Limits
- **Decision:** Each project contains between 1 and 10 milestones. Every milestone has a positive amount, and the project budget equals the sum of milestone amounts.
- **Decision:** A maximum of two revision rounds is allowed per milestone.
- **Status:** Approved.

### DEC-012: Review and Dispute Time Windows
- **Decision:** The client review period is 3 days, followed by a 7-day additional response period for an unreviewed submission.
- **Decision:** A client may dispute a Pending milestone 7 days after its deadline if work has not been submitted. A freelancer disputing a Submitted milestone because it remains unreviewed must wait until 10 days after submission.
- **Decision:** Both parties have a 3-day evidence window after a dispute is opened; the resolver may decide only after that window closes.
- **Status:** Approved.

### DEC-013: Funding and Automatic Settlement
- **Decision:** The client funds the exact full project budget in one transaction after freelancer acceptance. Partial funding and excess funding are not supported.
- **Decision:** No automatic payment, refund or release occurs because of inactivity or a missed deadline.
- **Reason:** Funds move only through an explicitly authorised settlement action.
- **Status:** Approved.

### DEC-014: Cancellation
- **Decision:** Either participant may independently cancel an unfunded project. Freelancer rejection of an invitation permanently cancels the project and all its milestones; no escrow funds are transferred. Rejection is a terminal cancellation, not merely a declined invitation.
- **Decision:** After funding, cancellation requires a proposal from one participant and on-chain acceptance by the other within 7 days.
- **Decision:** The proposal specifies the freelancer's gross award for every unsettled milestone. The 2% platform fee applies; no resolver fee applies.
- **Decision:** A rejected proposal closes without distributing funds; the project remains active.
- **Status:** Approved.

### DEC-015: Project Completion
- **Decision:** A funded project becomes Completed only when every milestone is Paid, Resolved or Cancelled.
- **Decision:** An unfunded project cancelled by either participant becomes Cancelled independently of its milestone states.
- **Status:** Approved.

### DEC-016: Settlement Transfers and Failure Handling
- **Decision:** Settlement uses direct token transfers to the appropriate recipients; there is no separate withdrawal or claim function.
- **Decision:** A settlement that includes multiple transfers must be atomic. If any transfer fails, the entire transaction reverts and no related milestone or project state changes.
- **Status:** Approved.

### DEC-017: Frontend Framework
- **Decision:** Use Next.js with TypeScript for the MilestoneX MVP1 frontend.
- **Reason:** Provides a single TypeScript-based application foundation for the user interface and future application services.
- **Status:** Approved.

### DEC-018: Suspended Resolver Authority on Funded Projects
- **Decision:** Suspending a resolver prevents the resolver from receiving new project assignments only. The resolver remains authorized to resolve eligible disputes on projects already funded and assigned to that resolver.
- **Reason:** Avoid silently changing an agreed resolver assignment or locking disputed funds solely because the resolver was suspended from new assignments.
- **Security qualification:** Suspension is not a compromised-key recovery mechanism. Any emergency process for a confirmed compromised resolver key requires a separate explicit decision and safeguards; it must not silently redirect escrow funds.
- **Status:** Approved.

### DEC-019: Wallet Connection and Transaction Libraries
- **Decision:** Use wagmi and viem for wallet connection, account and network state, contract reads and transaction interactions in the Next.js + TypeScript frontend.
- **Reason:** Provides a TypeScript-friendly wallet and Ethereum interaction stack that integrates with the approved frontend architecture.
- **Status:** Approved.

### DEC-020: MVP1 Backend Implementation
- **Decision:** Use Next.js Route Handlers (API routes) as the backend API for MVP1, within the Next.js + TypeScript application.
- **Scope:** Handle wallet-signature authentication, off-chain application operations and notification delivery. Backend services must not authorise escrow transfers or override confirmed contract state.
- **Qualification:** This decision does not select the event-indexing worker/runtime or hosting provider. Signed-nonce challenge details, session lifetime and authentication design remain pending.
- **Reason:** Keep the MVP1 application architecture simple by using the approved Next.js foundation rather than introducing a separate backend application.
- **Status:** Approved.

### DEC-021: MVP1 Database
- **Decision:** Use PostgreSQL as the application database for MVP1.
- **Scope:** Store user profiles, off-chain application records, notification state and indexed blockchain references/history. PostgreSQL is a read and application-data store; confirmed contract state remains authoritative for escrow funds, financial balances and project/milestone financial status.
- **Qualification:** The database schema, migration approach and hosting provider remain pending.
- **Reason:** Provides a relational data store for the platform's structured application records and searchable blockchain read model.
- **Status:** Approved.

### DEC-022: MVP1 Evidence Object Storage
- **Decision:** Use Cloudflare R2 Standard object storage with a private bucket for project submissions and dispute evidence.
- **Access model:** Next.js Route Handlers authenticate the user, verify project membership or assigned-resolver access, and issue short-lived, object-specific presigned upload/download URLs. The browser must never receive R2 account credentials. Do not make the evidence bucket public.
- **Controls:** Enforce file-size and content-type allowlists, use opaque non-guessable object keys, store object metadata in PostgreSQL, and apply a documented retention/deletion policy. Store only necessary references or hashes on-chain; do not put private evidence content on-chain.
- **Free-tier rationale:** Cloudflare's published R2 Standard free allowance includes 10 GB-month storage, 1 million Class A operations and 10 million Class B operations per month, with no egress charge. The free allowance is limited to Standard storage; usage beyond it is billable.
- **Qualification:** This is the MVP1 provider choice. Account setup, exact upload limits, retention period and implementation remain to be completed and tested.
- **Reason:** R2 offers an S3-compatible object-storage service with a useful free allowance and no egress fees, while keeping private evidence separate from the relational database.
- **Status:** Approved.

### DEC-023: MVP1 Blockchain Event Indexing
- **Decision:** Use a self-hosted Node.js background worker built with viem to index MilestoneX contract events from Base Sepolia into PostgreSQL.
- **Processing:** Poll contract logs, wait for a configurable confirmation threshold, and maintain a persistent indexing cursor. Use chain ID, transaction hash and log index as an idempotency key.
- **Reorganisation handling:** Persist block hashes, detect non-canonical processed blocks, roll back affected derived records and replay the replacement canonical chain. Never trigger irreversible off-chain actions from unconfirmed logs.
- **Scope boundary:** The indexer is a read-model and notification input only. It cannot authorise or initiate escrow transfers; contract state remains authoritative.
- **MVP constraint:** Start with one worker process and database locking to prevent concurrent duplicate processing. Avoid a paid indexing service or separate indexing platform for MVP1.
- **Qualification:** Hosting, monitoring and the actual confirmation threshold must be configured and tested before deployment.
- **Reason:** Reuses viem and PostgreSQL already selected for the stack, avoids another vendor dependency and is sufficient for MVP1's expected event volume.
- **Status:** Approved.

### DEC-024: Late Milestone Submissions
- **Decision:** A freelancer may submit a milestone after its deadline while the funded milestone remains Pending and no dispute has been opened. The submission records its on-chain timestamp and is visibly marked late when its timestamp is later than the milestone deadline.
- **Race handling:** If the client opens an eligible deadline-based dispute first, the milestone becomes Disputed and submission is no longer permitted. If the freelancer's submission is confirmed first, the milestone becomes Submitted and the client may review or dispute it under the normal submitted-work rules. On-chain transaction order decides the race.
- **Reason:** Avoid forfeiting payment solely because of lateness while preserving the client's right to dispute prolonged non-delivery and ensuring a deterministic on-chain outcome.
- **Status:** Approved.

### DEC-025: Project and Milestone Deadline Relationship
- **Decision:** Every milestone deadline must be on or before the project deadline. Both must be future timestamps at project creation.
- **Enforcement:** The project deadline is an overall schedule boundary and informational summary. It does not independently block submissions, open disputes or change project/milestone states. Late handling and remedies are milestone-specific.
- **Reason:** Keep one coherent project schedule without introducing a second competing timeout or project-wide dispute mechanism.
- **Status:** Approved.

### DEC-026: Administrator Key Custody
- **Decision:** Use a Safe 2-of-3 multisignature wallet on Base Sepolia for all privileged contract administration, including resolver approval, suspension and pre-funding reassignment.
- **Intended custody:** Three independent signers must control separate keys; no person may control two signer keys. Hardware wallets are preferred. Recovery backups must be stored separately and securely.
- **Temporary testnet exception:** Until two additional trusted independent signers are available, one operator may control all three separately generated and separately stored keys. This is only a testnet operating convenience and provides no independent control: one person can satisfy the 2-of-3 threshold. It must not be described as a secure independent multisig or used with real-value funds. Three independent signers, with no person controlling two keys, are mandatory before any mainnet release.
- **Other custody requirements:** The deployer EOA must not retain any privileged role after deployment, and the backend must never hold signer keys or submit privileged transactions autonomously.
- **Recovery boundary:** Signer replacement or threshold changes must be approved through the Safe's existing threshold. There is no single-key recovery bypass or administrator override.
- **Reason:** Prevent one compromised or unavailable administrator key from independently changing privileged configuration while keeping MVP1 operations manageable.
- **Status:** Approved for MVP1 testnet.

### DEC-027: Contract Security and Administrative Safeguards
- **Decision:** Deploy a non-upgradeable escrow contract with no proxy, pause, emergency escrow withdrawal, token rescue, arbitrary transfer, delegatecall, self-destruct or dispute-outcome override functionality.
- **Implementation safeguards:** Use least-privilege access control; assign privileged roles to the 2-of-3 Safe; use OpenZeppelin SafeERC20 and ReentrancyGuard where appropriate; follow checks-effects-interactions; verify exact funding receipt; validate all roles, states, addresses, amounts, deadlines and fee bounds; bound loops by the milestone limit; and make all settlement transfers atomic.
- **Auditability:** Emit events for privileged role and resolver-registry changes, assignment/reassignment, submissions and all material state changes and settlements. Use unit, fuzz and invariant tests for authorization, state transitions, balance conservation, fee rounding, reentrancy and failure atomicity.
- **Reason:** Keep escrow funds outside unilateral administrator control and reduce common smart-contract failure modes without introducing upgrade or emergency powers that could undermine user trust.
- **Status:** Approved for MVP1 testnet; implementation and verification remain required before deployment.

### DEC-028: Single Escrow Contract for MVP1
- **Decision:** Deploy one non-upgradeable MilestoneX escrow contract instance on Base Sepolia. The instance manages all MVP1 projects and their milestones through project IDs and internal accounting; do not deploy a separate escrow contract per project or introduce a factory.
- **Reason:** A single reviewable code path and shared resolver registry simplify deployment, testing, indexing and administration for the MVP1 scope.
- **Security boundary:** Every project must maintain isolated accounting and state. A project's settlement must never use another project's escrow balance.
- **Status:** Approved for MVP1 testnet.

### DEC-029: Versioned Project Terms Hash
- **Decision:** Store a bytes32 terms hash and a terms-schema version for every project. The full human-readable agreement remains off-chain; the hash commits to the exact terms presented to the parties.
- **Canonical format:** Use a documented, versioned Solidity abi.encode schema and keccak256. Hash the project scope text fields and the ordered milestone terms. Each milestone commitment includes its stable index, amount, deadline, deliverables and acceptance-criteria content hashes. The project commitment includes the schema version, client and freelancer addresses, project deadline, project-scope content hash, ordered milestone commitments, total budget, selected approved token address (DEC-038), treasury address and both fee rates. Use UTF-8 bytes for text before hashing. Do not use ambiguous string concatenation or JSON serialization as the on-chain canonical encoding.
- **Acceptance:** acceptProject must require the freelancer to supply the expected stored terms hash and current expected resolver address; both must match the project values. Resolver reassignment before funding must clear acceptance and require the freelancer to accept the current resolver again. The terms hash and schema version are immutable after creation.
- **Reason:** Give both parties a stable commitment to the terms they reviewed without putting private or lengthy agreement text on-chain.
- **Status:** Approved for MVP1 testnet; canonical schema must be implemented and tested exactly as documented.

### DEC-030: Expected Resolver Check on Acceptance
- **Decision:** acceptProject must include an expectedResolver argument and revert unless it equals the project's current provisional resolver. It must also verify the expected terms hash under DEC-029.
- **Reason:** Prevent a wallet confirmation from silently accepting a project after its provisional resolver has changed.
- **Status:** Approved for MVP1 testnet.

### DEC-031: Milestone Version Counters for Cancellation Proposals
- **Decision:** Maintain a monotonically increasing version counter for each milestone. Increment it whenever a milestone transition or update can affect whether a funded cancellation proposal remains valid. A cancellation proposal snapshots the version and state of every unsettled milestone it covers. acceptCancellation must verify that every covered milestone still has the recorded version and state; otherwise, the proposal is stale and must revert.
- **Reason:** Prevent a cancellation proposal from settling against milestone state that changed after the proposal was created, while avoiding invalidation from unrelated milestones.
- **Status:** Approved for MVP1 testnet.

### DEC-032: Bounded Resolver Rotation and Suspension
- **Decision:** Maintain a circular doubly linked eligible-resolver queue with a cursor; members are exactly registered active resolvers with fewer than 10 funded active projects. At creation select the first non-conflicting address starting at the cursor, inspect at most three distinct entries and advance to the selected successor. Append newly eligible addresses at the tail; handle removal/reinsertion in constant time. Keep indexed registry history separately, without a global cap.
- **Reassignment:** Safe only before funding if the old resolver is suspended/inactive or full. Off-chain unavailability requires Safe suspension. Reassignment clears acceptance; suspension is permanent for that registered address but preserves authority for its existing funded projects. No reinstatement or post-funding replacement. Capacity alone does not suspend a resolver.
- **Trade-off:** Deterministic rotation does not prove resolver independence or prevent multi-wallet manipulation. Screen resolver identities operationally and disclose selection/trust limits.
- **Status:** Approved for MVP1 by delegated final specification review; implementation/invariant and gas tests pending.

### DEC-033: Transaction Intent and Stale-State Protection
- **Decision:** Initialise assignmentVersion to 1 and increment upon each pre-funding reassignment. Require expectedAssignmentVersion at acceptProject, fundProject and reassignResolver; acceptance also checks expected resolver and terms hash. Creation checks expectedTreasury against current configured default without allowing caller override.
- **Milestones:** Initialise version to 0 and increment on every transition. Single-milestone writes require expectedVersion, and cancellation proposal creation requires the expected version for every allocation, in addition to acceptance snapshot checks. Delayed actions must revert when version mismatches; frontend must refresh and explicitly reconfirm, never silently retry.
- **Reason:** Stop a delayed approval/revision/dispute from acting on different work, stop old assignment approvals from being reused even if the resolver address returns, and stop unreviewed cancellation allocations or treasury changes from being used.
- **Status:** Approved for MVP1; race and stale-transaction tests pending.

### DEC-034: Cancellation Proposal Identity and Time Boundaries
- **Decision:** Monotonic per-project proposal IDs start at 1. Accept/reject/withdraw require the current ID, live state and authorized counterparty/proposer. Require exact sorted coverage of all unsettled milestones and their expected versions at creation. Expiry is inclusive at createdAt+7 days, acceptance requires strictly earlier time; changed milestone version/state makes proposal stale. Derived expiry takes precedence over staleness, but recorded terminal status takes precedence over both. New proposals can replace closed, expired or stale records; previous IDs remain auditable in events.
- **Other timing:** Dispute eligibility and resolution begin at their respective threshold timestamps. Initial and latest submission times are recorded; review resets at each resubmission. Creation alone requires future deadlines; funding and acceptance may occur later with overdue warnings and no automatic time-based transfers.
- **Status:** Approved for MVP1; implementation and boundary tests pending.

### DEC-035: Evidence Boundary and Canonical Commitments
- **Decision:** No standalone on-chain evidence submission in MVP1. Submission/revision/dispute/resolution transactions use nonzero bytes32 commitments; party evidence is retained and authorized off-chain. Evidence registration finalizes before the three-day deadline, not merely when an upload URL is issued. Resolver cannot decide before on-chain window closes. Backend controls, manifest serialization, data retention and reorg handling must be specified/tested before evidence integration; on-chain rules do not prove evidence fairness or availability.
- **Terms:** Canonical schema 1 is exact UTF-8 text hashing and ordered abi.encode + keccak256 in contract-spec.md. Initial reference vector is recorded there; Solidity and viem independently reproduce it in implementation tests. Retain and verify immutable source bytes; never commit to expiring URLs.
- **Status:** Approved for MVP1; evidence integration and cross-language implementation tests pending.

### DEC-036: Fixed Contract Configuration and Isolated Settlement
- **Original decision (token count amended by DEC-038):** One fixed CAPMAN token, Safe administrator and fee constants (200/100 bps); Safe may update the default treasury only for new projects. Snapshot treasury and all financial terms at creation. Reject zero and escrow-self recipients, and allow treasury to coincide with another role with explicit separate accounting. No admin withdrawal or recovery functions.
- **Accounting:** Maintain liability incrementally per selected token (DEC-038); verify that token's actual escrow balance covers its liability before fund movement, exact incoming/outgoing escrow balance deltas, and post-transfer coverage. Use overflow-safe floor fee math, skip zero transfers, apply uniform nonReentrant protection to all external mutations. All token transfers atomic; failed recipient or incompatible token can block settlement with no admin bypass.
- **Status:** Approved for MVP1; token compatibility, role configuration and executable invariants pending.

### DEC-037: Contract Specification and Implementation Gate (amended by DEC-038)
- **Decision:** Adopt contract-spec.md Version 1.0 (superseded by Version 1.1 per DEC-038) as normative MVP1 contract interface, transition rules, event/custom-error catalogue, read views and implementation verification requirements. Use stable IDs, explicit enum values and getter field order; index events off-chain rather than enumerating all projects.
- **Review:** Owner reviewed Draft 0.3 and delegated final recommendations on 31 December 2026. Design walkthrough, reference arithmetic/role checks and reconciliation completed; final spec effective on normal PR merge. No implication of completed contract tests, independent external audit, production safety or deployment.
- **Status:** Approved for implementation after final documentation PR merges. Any future contract-rule changes require explicit specification and decision-log updates.

### DEC-038: Two Fixed Test Payment Tokens (CAPMAN and Mock USDC)
- **Decision:** Owner requested both CAPMAN (CMT, 18 decimals expected) and self-deployed MilestoneX Mock USDC (mUSDC, 6 decimals) before coding. Deploy both standard ERC-20 token contracts on Base Sepolia before deploying the single non-upgradeable escrow. The token addresses are distinct, verified and immutable at escrow deployment. This supersedes only the CAPMAN-exclusive portions of DEC-002 and DEC-036, and adopts Contract Specification v1.1 in place of v1.0 under DEC-037. No new administrator power.
- **Mock token:** Use the clearly labelled name MilestoneX Mock USDC and symbol mUSDC, with 6 decimals, standard ERC-20 transfers and a fixed positive initial supply minted once to a nonzero distribution wallet at construction (smallest units). Not official Circle USDC, not dollar-backed, redeemable or of real monetary value. No ongoing mint, proxy, pause, blacklist, fee-on-transfer, rebase, owner or privileged balance controls. Distribute test tokens by ordinary transfers; no faucet or price oracle required.
- **Project and settlement:** Client chooses one allowed token at creation; immutable throughout the project, included in existing schema-1 terms hash and all milestones/settlements. Funding pulls the stored token; no mixed-currency projects, token switching, swaps or exchange-rate logic. Fees remain 2%/1%, calculated in token smallest units. Resolver capacity of 10 funded active projects is shared across both tokens. Same treasury, same state machine, same cancellation/revision/dispute rules.
- **Accounting and integration:** Track and check liability independently for each token address, including exact incoming/outgoing balance delta, no cross-token cover or aggregation. Frontend validates chain/address/decimals and displays separate token-denominated totals with exact integer parsing; indexer resolves each project token and stores raw base units with token address. Retain existing canonical terms schema; test changing token changes the hash. Constructor validates distinct nonzero token addresses with deployed code and expected decimals; verify actual deployments and standard token behaviour operationally.
- **Status:** Approved design by owner request; documentation v1.1/v1.5 effective on merge. Implementation, exact supply and distribution wallet, both Base Sepolia token deployments, independent token and escrow tests, and UI design integration remain pending.

## Future Decisions

The following areas have not yet been finalised and must be documented when decisions are made:
- Authentication design (signed-nonce format and session lifetime).
- Database schema and evidence upload limits and retention.
- Indexer confirmation threshold.
- Deployment and hosting infrastructure.
- Final CAPMAN/mUSDC, treasury and resolver configuration values; mock initial supply/distribution wallet.
- Safe signer identities and deployment-time role assignment; independent signers are required before mainnet.
- CAPMAN and mUSDC Base Sepolia addresses, decimals, transfer behaviour, fixed-supply mock deployment and absence of incompatible privileged token controls.

Do not treat an item in this future-decision list as approved until it has been explicitly decided and recorded.
