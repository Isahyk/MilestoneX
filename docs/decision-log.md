# MilestoneX – Decision Log

This document records approved product and technical decisions for MilestoneX. Decisions that are still awaiting verification or implementation are identified as pending.

## Decision Records

### DEC-001: Development Network
- **Decision:** Base Sepolia.
- **Reason:** Provides an Ethereum-compatible test environment for MVP1.
- **Status:** Approved.

### DEC-002: Payment Token
- **Decision:** Use the existing CAPMAN ERC-20 test token.
- **Reason:** Reuse the token already created for the CapMan staking application.
- **Status:** Approved.
- **Pending verification:** Base Sepolia contract address, decimals, transfer behaviour and any owner, pause or blacklist powers.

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
- **Decision:** All project terms other than the resolver assignment, the configured CAPMAN token address, treasury address, fee rates and platform fee recipient are copied into each project and immutable after project creation. The contract assigns an eligible resolver from the approved registry in rotation at creation; the resolver address is provisional until funding and locks when funding succeeds.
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
- **Custody requirements:** Three independent signers must control separate keys; no person may control two signer keys. Hardware wallets are preferred. Recovery backups must be stored separately and securely. The deployer EOA must not retain any privileged role after deployment, and the backend must never hold signer keys or submit privileged transactions autonomously.
- **Recovery boundary:** Signer replacement or threshold changes must be approved through the Safe's existing threshold. There is no single-key recovery bypass or administrator override.
- **Reason:** Prevent one compromised or unavailable administrator key from independently changing privileged configuration while keeping MVP1 operations manageable.
- **Status:** Approved for MVP1 testnet.

### DEC-027: Contract Security and Administrative Safeguards
- **Decision:** Deploy a non-upgradeable escrow contract with no proxy, pause, emergency escrow withdrawal, configured-CAPMAN rescue, arbitrary transfer, delegatecall, self-destruct or dispute-outcome override functionality.
- **Implementation safeguards:** Use least-privilege access control; assign privileged roles to the 2-of-3 Safe; use OpenZeppelin SafeERC20 and ReentrancyGuard where appropriate; follow checks-effects-interactions; verify exact funding receipt; validate all roles, states, addresses, amounts, deadlines and fee bounds; bound loops by the milestone limit; and make all settlement transfers atomic.
- **Auditability:** Emit events for privileged role and resolver-registry changes, assignment/reassignment, submissions and all material state changes and settlements. Use unit, fuzz and invariant tests for authorization, state transitions, balance conservation, fee rounding, reentrancy and failure atomicity.
- **Reason:** Keep escrow funds outside unilateral administrator control and reduce common smart-contract failure modes without introducing upgrade or emergency powers that could undermine user trust.
- **Status:** Approved for MVP1 testnet; implementation and verification remain required before deployment.

## Future Decisions

The following areas have not yet been finalised and must be documented when decisions are made:
- Authentication design (signed-nonce format and session lifetime).
- Database schema and evidence upload limits and retention.
- Indexer confirmation threshold.
- Deployment and hosting infrastructure.
- Final CAPMAN, treasury and resolver configuration values.
- Safe signer identities and deployment-time role assignment.

Do not treat an item in this future-decision list as approved until it has been explicitly decided and recorded.
