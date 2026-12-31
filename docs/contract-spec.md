# MilestoneX — Contract Specification

Phase 5 · Draft 0.3 · 31 December 2026 · For review, not implementation approval

Basis: Product Rules Draft 1.4, architecture function/test matrix and DEC-005–016, DEC-018, DEC-024–031. This review draft covers all Phase 5 documentation deliverables; independent approval remains pending. Testnet Base Sepolia; one non-upgradeable escrow instance; configured CAPMAN only. No pause, rescue, arbitrary withdrawal, upgrade or administrative dispute override.

## 1. State transitions

Project states: Created, Accepted, Funded, Completed, Cancelled. Completed and Cancelled are terminal. Funded means active, including when one or more milestones are disputed. No project-level Disputed or separate Approved state. Unknown IDs must revert, not default to Created. Milestone states: Pending, Submitted, RevisionRequested, Disputed, Paid, Resolved, Cancelled. Last three are terminal. All calls validate existing IDs and role before effects; project must be Funded for milestone actions. No clock-driven state mutation or payment.

### 1.1 Project transitions

| Function | Caller | Preconditions | New state / effects | Final? |
|---|---|---|---|---|
| createProject | Client | Nonzero distinct freelancer; 1–10 positive amounts sum to budget; future project and milestone deadlines, milestone deadline <= project deadline; valid scope and milestone hashes; eligible resolver selected by registry rotation, distinct from parties, active and below capacity; configured token, treasury and fees | Created; all milestones Pending; immutable terms hash/schema and financial configuration; provisional resolver | No |
| acceptProject | Freelancer | Created; expectedResolver and expectedTermsHash equal stored values | Accepted | No |
| reassignResolver | Safe administrator | Created or Accepted; current resolver inactive or at capacity (on-chain interpretation of unavailable; review operational policy); different eligible active approved replacement below capacity and distinct from parties | Created; clear acceptance; terms unchanged | No |
| rejectProject | Freelancer | Created (invitation awaiting acceptance) | Cancelled; all milestones Cancelled; no funds | Yes |
| cancelUnfunded | Either party | Created or Accepted | Cancelled; all milestones Cancelled; no funds | Yes |
| fundProject | Client | Accepted; assigned resolver active, distinct and below 10 funded projects; full budget allowance and exact receipt of configured CAPMAN | Funded; lock resolver; increment capacity once | No |
| Internal completion after settlement | No independent caller | Funded; all milestones Paid, Resolved or Cancelled; remaining = 0 | Completed; decrement capacity once; close any outstanding proposal | Yes |

Unfunded projects do not consume capacity. Suspension prevents new assignments and funding with that resolver, not resolution of existing funded assignments. No funded project can enter project-level Cancelled under Draft 1.4.

### 1.2 Milestone transitions

| Function | Caller | Preconditions | New state / effects | Final? |
|---|---|---|---|---|
| submitMilestone | Freelancer | Pending or RevisionRequested; nonzero submission hash committing to description/evidence | Submitted; record timestamp; late flag derived from timestamp > deadline; increment version | No |
| requestRevision | Client | Submitted; revision count < 2; nonzero reason hash | RevisionRequested; increment count and version | No |
| approveAndPay | Client | Submitted; full milestone escrow available | Paid; distribute net award and platform fee atomically; increment version; check completion | Yes |
| openDispute | Client | Pending and now >= deadline + 7 days; nonzero dispute reason hash | Disputed; record opening time and evidence deadline; increment version | No |
| openDispute | Client | Submitted; nonzero dispute reason hash | Disputed; same effects | No |
| openDispute | Freelancer | Submitted and now >= latest submission time + 10 days; nonzero dispute reason hash | Disputed; same effects | No |
| openDispute | Either party | RevisionRequested; nonzero dispute reason hash | Disputed; same effects | No |
| resolveDispute | Locked assigned resolver | Disputed; now >= opening time + 3 days; nonzero reason hash; gross award within post-resolver-fee balance | Resolved; atomic distribution; increment version; check completion | Yes |
| acceptCancellation | Counterparty | Valid funded cancellation proposal as below | Every covered unsettled milestone Cancelled; atomic distribution; increment versions; check completion | Yes |

All dispute openings require a nonzero reason hash (proposed input convention). Late submission is permitted before a dispute; transaction ordering decides races. Resubmission restarts review time. Other milestones remain independent. Evidence files remain off-chain. For MVP1 evidence uploads remain off-chain; no separate on-chain evidence submission function is proposed. Submission and decision hashes commit to relevant off-chain records. The three-day window is enforced for resolution on-chain and for evidence upload by the backend. Resolver may decide only at or after evidence deadline. Dispute closes by resolution or accepted mutual cancellation; no reopening or appeal.

### 1.3 Funded cancellation proposal lifecycle

Separate from project and milestone state. Proposal ID/nonce identifies each proposal so a stale wallet transaction cannot accept a replacement proposal. Proposed expiry convention: active while now < createdAt + 7 days; at equality expired. Stale proposals cannot be accepted; expiry/staleness can be recognized without a timer transaction.

| Function | Caller | Preconditions | Result | Final for proposal? |
|---|---|---|---|---|
| proposeCancellation | Either party | Funded; no live proposal; exactly one gross award per unsettled milestone, 0 <= award <= amount; no settled milestone included | Active; snapshot IDs, states, versions, allocations, proposer and expiry | No |
| acceptCancellation | Other party | Funded; expected proposal ID; active, unexpired; every covered state/version matches; escrow available | Accepted; settle all covered milestones; project Completed | Yes |
| rejectCancellation | Other party | Funded; expected proposal ID; active/unexpired | Rejected; no transfers or milestone changes | Yes |
| withdrawCancellation | Proposer | Funded; expected proposal ID; active/unexpired | Withdrawn; no transfers or milestone changes | Yes |
| Derived expiry/staleness | No caller needed | Time reached expiry or covered state/version changed | Invalid for acceptance; may be replaced by a new proposal | Yes for acceptance |

A new proposal supersedes an expired or stale one (proposed lifecycle detail). No proposer self-acceptance. Every relevant milestone mutation increments its version, including any future on-chain evidence reference updates if introduced. Previously settled milestones are excluded and never changed. Off-chain uploads alone do not mutate contract state. Completion closes any outstanding proposal without further distributions.

### 1.4 Registry transitions

Safe only: addResolver registers a nonzero previously unregistered address as active; suspendResolver changes an existing active resolver to suspended. Neither moves funds or changes locked assignments. Proposed MVP implementation: no reinstatement function; gas-bounded registry selection as specified in Section 6. Safe may also update the default treasury for future projects only. Initial target three approved resolvers, not a protocol maximum. Rotation must skip ineligible addresses and fail safely if none available; no unbounded gas assumption. Safe 2-of-3 testnet custody exception per DEC-026; no independent-control claim. No deployer/backend privilege. Resolver identity visible to parties before acceptance.

## 2. Accounting

All amounts in CAPMAN smallest units; no native ETH settlement. Per project track budget B, total funded F, cumulative freelancer net N, client refunds C, platform fees P, resolver fees R, remaining escrow E, final milestone count and funded-active capacity membership. Per milestone track immutable amount M, state, version, revision count, latest submission timestamp/hash, dispute timing/reason, and final distribution amounts. Counters may be derived instead of stored if equivalent and bounded; storage layout is deferred.

Invariant after every successful transaction:

    F = E + N + C + P + R
    F in {0, B}
    E = sum of unsettled milestone amounts if Funded, otherwise 0
    B = sum of all milestone amounts

For unfunded cancellation F = E = N = C = P = R = 0. For Completed F = B and E = 0. Each funded final milestone has exactly one settlement whose recipient amounts sum to M. All totals nonnegative; no cross-project borrowing. Global accounted liability L = sum of E across projects; actual configured-token balance >= L. Unsolicited transfers are surplus, not project credit, and cannot be rescued under MVP1. Track L incrementally, not by iterating all projects. A deficit is an invariant violation, not authorization to use other project balances.

| Path | Freelancer net | Client refund | Treasury | Resolver |
|---|---:|---:|---:|---:|
| approveAndPay | M - p | 0 | p = floor(M * 200 / 10000) | 0 |
| resolveDispute | g - p | M - r - g | p = floor(g * 200 / 10000) | r = floor(M * 100 / 10000) |
| acceptCancellation (each milestone) | g - p | M - g | p = floor(g * 200 / 10000) | 0 |

Dispute: 0 <= g <= M - r. Cancellation: 0 <= g <= M. Use overflow-safe integer fee calculation with rounding down. Funding increases F and E by B once and L by B; no fees. Verify exact balance delta after safe transferFrom; any mismatch reverts. Each settlement reduces E and L by M, increments N/C/P/R by exact recipient amounts, marks terminal and checks completion before external transfers. Skip zero transfers. Use SafeERC20, nonReentrant and checks-effects-interactions on fund-moving paths. Any failed recipient transfer reverts all transfers, state, counters and events, including earlier successful transfers in the same transaction. Direct transfers avoid separate claims/withdrawals and outstanding credit accounting, but one failing recipient blocks the entire settlement; no administrative bypass. Verify token compatibility (no fee-on-transfer/rebase or incompatible controls) before deployment.

## 3. Errors and events

Proposed names and payloads, not final ABI. All state-changing functions revert on unauthorized role, invalid IDs/states or invalid input; no silent success on duplicate settlement. Token/library errors may bubble up. Every successful transition emits its event after effects; reverted transactions retain no logs. Index projectId and milestoneId where present, plus one relevant actor where useful (maximum three indexed fields for nonanonymous events). Include actor, relevant hashes/timestamps, state/version and amounts in data as appropriate. Never emit private evidence contents or access URLs.

### 3.1 Custom-error catalogue and mapping

| Error | Functions / condition |
|---|---|
| UnauthorizedCaller | All role-restricted mutations; wrong participant, resolver or Safe |
| UnknownProject / UnknownMilestone | All functions taking respective IDs |
| InvalidProjectState / InvalidMilestoneState | All lifecycle mutations requiring a particular state |
| InvalidAddress / ParticipantConflict | createProject, addResolver, reassignResolver, fundProject, setTreasury as applicable; zero address or overlapping project roles |
| InvalidMilestoneCount / InvalidAmount / BudgetMismatch / InvalidDeadline | createProject; InvalidAmount also resolveDispute, proposeCancellation and fundProject as applicable |
| InvalidHash / UnsupportedTermsSchema | createProject, acceptProject (hash mismatch separately below), submitMilestone, requestRevision, openDispute, resolveDispute |
| NoEligibleResolver / ResolverInactive / ResolverCapacityReached | createProject, reassignResolver, fundProject as applicable |
| ResolverAlreadyRegistered / UnknownResolver | addResolver, suspendResolver, reassignResolver |
| ResolverMismatch / TermsHashMismatch | acceptProject |
| UnsupportedToken / InvalidFeeConfiguration | Deployment/config validation; createProject/fundProject only if a token or fee argument is exposed; fixed-token design does not need a user token argument |
| IncorrectFundingAmount / AlreadyFunded | fundProject; exact receipt and duplicate funding guards |
| RevisionLimitReached | requestRevision |
| DisputeNotEligible / EvidenceWindowOpen | openDispute / resolveDispute as applicable |
| AlreadySettled / InsufficientProjectEscrow | approveAndPay, resolveDispute, acceptCancellation; terminal milestone or insufficient isolated balance |
| ActiveProposalExists / InvalidAllocation | proposeCancellation; live proposal or missing, duplicate, settled or out-of-range allocation |
| UnknownProposal / ProposalMismatch / ProposalExpired / ProposalStale / InvalidProposalState | acceptCancellation, rejectCancellation, withdrawCancellation as applicable; stale acceptance always reverts |
| SelfAcceptance | acceptCancellation |
| AccountingInvariantViolation | Internal settlement/completion/capacity guards |

### 3.2 Event catalogue and function mapping

| Function | Events and essential payload (in addition to IDs) |
|---|---|
| createProject | ProjectCreated(client, freelancer, resolver, token, treasury, fee rates, budget, deadline, termsHash, schemaVersion); ResolverAssigned(resolver); milestone terms commitments/amounts/deadlines in creation logs or readable state |
| acceptProject | ProjectAccepted(freelancer, resolver, termsHash) |
| reassignResolver | ResolverReassigned(oldResolver, newResolver, administrator, acceptanceCleared) |
| rejectProject | ProjectRejected(freelancer), ProjectCancelled(actor), MilestoneCancelled per milestone (zero distribution) |
| cancelUnfunded | ProjectCancelled(actor), MilestoneCancelled per milestone (zero distribution) |
| fundProject | ProjectFunded(client, token, amount, resolver), ResolverCapacityChanged(resolver, count) |
| submitMilestone | MilestoneSubmitted(freelancer, submissionHash, timestamp, version) |
| requestRevision | RevisionRequested(client, reasonHash, revisionCount, version) |
| approveAndPay | MilestonePaid(client, freelancerNet, platformFee, version) |
| openDispute | DisputeOpened(actor, reasonHash, openedAt, evidenceDeadline, version) |
| resolveDispute | DisputeResolved(resolver, reasonHash, grossAward, freelancerNet, clientRefund, platformFee, resolverFee, version) |
| proposeCancellation | CancellationProposed(proposalId, proposer, expiresAt, covered milestone IDs, awards, states, versions) |
| acceptCancellation | CancellationAccepted(proposalId, counterparty), MilestoneCancelled per covered milestone (proposalId, grossAward, freelancerNet, clientRefund, platformFee, version; resolver fee zero) |
| rejectCancellation | CancellationRejected(proposalId, actor) |
| withdrawCancellation | CancellationWithdrawn(proposalId, actor) |
| addResolver | ResolverAdded(resolver, administrator) |
| suspendResolver | ResolverSuspended(resolver, administrator) |
| setTreasury | TreasuryUpdated(oldTreasury, newTreasury, administrator) |
| Internal completion | ProjectCompleted(projectId), ResolverCapacityChanged(resolver, count), emitted once; proposal closure reflected in completion/state |
| Deployment | Proposed ConfigurationInitialized(admin, token, treasury, fee rates) |

Settlement events plus immutable recipient addresses must reconstruct every distribution. ERC-20 Transfer logs are supplemental, not a replacement for escrow events. Expiry/staleness is derived; no event is emitted merely because time passes. Proposed replacement proposal logs identify the superseded ID if needed for indexing.

## 4. Contract interface specification

Proposed ABI for review, not Solidity implementation. All mutations external, nonpayable; no payable receive/fallback. Use uint256 project IDs starting at 1, zero-based uint256 milestone IDs, monotonically increasing uint256 proposal IDs per project starting at 1. All timestamps uint256 seconds, amounts uint256, hashes bytes32. Enums use explicit existence checks; default values are never valid records. The token, Safe administrator and fee constants are fixed at deployment. The Safe may update the default treasury for future projects only via setTreasury; each project snapshots its treasury at creation and never changes it.

### 4.1 Write interface

Role, state, effects and events are normative in Sections 1–3. All four fund-moving functions use nonReentrant and SafeERC20. Other mutations make no external calls and must not be reachable during token callbacks; apply the same reentrancy guard to all external mutations for a simple uniform boundary. Internal helpers are not public.

| Signature (proposed) | Additional input validation / result |
|---|---|
| constructor(address token, address treasury, address admin) | Nonzero addresses; token has code; admin is intended deployed Safe (verify threshold and ownership operationally); treasury/admin not escrow itself; fixed 200/100 bps; emit ConfigurationInitialized |
| createProject(address freelancer, uint256 projectDeadline, bytes32 scopeHash, uint256 budget, MilestoneTerms[] terms) returns (uint256 projectId) | Caller client; schema version fixed to 1; derive terms hash internally; validate hashes and sum; assign resolver; return new ID |
| acceptProject(uint256 projectId, address expectedResolver, bytes32 expectedTermsHash) | Match both commitments; no acceptance on behalf of another |
| rejectProject(uint256 projectId) | Freelancer only while Created |
| cancelUnfunded(uint256 projectId) | Either participant while Created/Accepted |
| reassignResolver(uint256 projectId, address replacement) | Safe only; replacement eligible and distinct; no post-funding reassignment |
| fundProject(uint256 projectId) | No user amount or token input: pull exactly stored budget from client; verify receipt |
| submitMilestone(uint256 projectId, uint256 milestoneId, bytes32 submissionHash) | Nonzero commitment; timestamp from block |
| requestRevision(uint256 projectId, uint256 milestoneId, bytes32 reasonHash) | Nonzero commitment; enforce two rounds |
| approveAndPay(uint256 projectId, uint256 milestoneId) | Full gross award M; no amount or recipient override |
| openDispute(uint256 projectId, uint256 milestoneId, bytes32 reasonHash) | Role-specific timing in Section 1; nonzero hash |
| resolveDispute(uint256 projectId, uint256 milestoneId, uint256 grossAward, bytes32 reasonHash) | Bound gross award; nonzero decision hash; only locked resolver |
| proposeCancellation(uint256 projectId, Allocation[] allocations) returns (uint256 proposalId) | Sorted ascending milestone IDs; exact coverage of unsettled milestones; no duplicates; snapshot states and versions |
| acceptCancellation(uint256 projectId, uint256 proposalId) | Match current proposal ID and snapshots; settle atomically |
| rejectCancellation(uint256 projectId, uint256 proposalId) | Match current proposal ID; counterparty only |
| withdrawCancellation(uint256 projectId, uint256 proposalId) | Match current proposal ID; proposer only |
| addResolver(address resolver) | Safe only; nonzero, not previously registered, not escrow itself |
| suspendResolver(address resolver) | Safe only; currently active |
| setTreasury(address treasury) | Safe only; nonzero, not escrow itself; update default for future projects only; emit TreasuryUpdated(oldTreasury, newTreasury, administrator); no escrow movement |

MilestoneTerms = (uint256 amount, uint256 deadline, bytes32 deliverablesHash, bytes32 acceptanceCriteriaHash). Allocation = (uint256 milestoneId, uint256 grossAward). Milestone title is included in the off-chain deliverables commitment; scope includes project title and description. Use an agreed UTF-8 text format and publish exact bytes to both parties before acceptance; no private text on-chain. Proposed canonical text convention: UTF-8 of exact displayed text, no normalization or trimming; title and body separately hashed and combined using abi.encode(bytes32,bytes32). For scope combine title and description; for deliverables combine title and deliverable text. Acceptance criteria hash is keccak256 of its exact UTF-8 bytes.

Canonical schema v1 (DEC-029): for each ordered milestone i compute keccak256(abi.encode(uint256(i), uint256(amount), uint256(deadline), bytes32(deliverablesHash), bytes32(acceptanceCriteriaHash))). Then compute keccak256(abi.encode(uint256(1), address(client), address(freelancer), uint256(projectDeadline), bytes32(scopeHash), bytes32[](orderedMilestoneHashes), uint256(budget), address(token), address(projectTreasurySnapshot), uint256(200), uint256(100))). Resolver excluded from terms hash because it is provisional; checked separately on acceptance. Publish cross-language test vectors before implementation approval. Nonzero hashes do not prove off-chain content validity.

### 4.2 Read interface

All view calls have no role restriction; blockchain data is public. No unbounded project enumeration. Index events off-chain. Proposed explicit getters (avoid unintended public mapping getters):

| Signature | Return |
|---|---|
| getConfiguration() | token, treasury, admin, platformBps, resolverBps, schemaVersion |
| getProject(uint256 projectId) | client, freelancer, resolver, token, treasury, platformBps, resolverBps, state, deadline, budget, termsHash, schemaVersion, milestoneCount, finalCount, locked status |
| getProjectAccounting(uint256 projectId) | F, E, N, C, P, R |
| getMilestone(uint256 projectId, uint256 milestoneId) | immutable terms, state, version, revisionCount, submissionHash/time, latest revision reason, dispute opening/deadline/reason, resolution reason, settlement amounts |
| getCancellation(uint256 projectId) | current proposal ID, proposer, expiry, derived status, allocations and state/version snapshots (max 10) |
| getResolver(address resolver) | registered, active, fundedActiveCount |
| getResolverCount() | registry length |
| getResolverAt(uint256 index) | resolver address; reject out-of-range |
| getTotalLiability() | L |
| getProjectCount() | number of created projects |

No separate claim, withdraw, release, pause, rescue, emergency or upgrade interface. No on-chain evidence upload or separate evidence-reference write in this draft. Backend enforces authenticated evidence access and upload window; on-chain resolver timing cannot prove that all off-chain evidence was considered.

### 4.3 Error and event refinements

Add InvalidRegistryIndex (getResolverAt), ResolverAlreadySuspended (suspendResolver), ResolverReassignmentNotNeeded (reassignResolver when current resolver is still eligible), and InvalidRecipient (constructor/createProject/addResolver/reassignResolver/setTreasury as applicable: reject escrow itself as a participant, treasury or resolver). UnknownProject/UnknownMilestone also apply to reads. UnsupportedTermsSchema, UnsupportedToken and IncorrectFundingAmount are not user-selectable arguments in this ABI: schema/token fixed; exact receipt mismatch uses IncorrectFundingAmount. InvalidFeeConfiguration is a deployment invariant rather than a reachable user input error. InvalidHash covers zero hashes; TermsHashMismatch covers acceptance mismatch. Error precedence is not an API promise; tests isolate each violated guard.

For every event in Section 3 use uint256 IDs and amounts, address actors, bytes32 hashes, uint256 timestamps and versions, and explicit enum state values. Project events index projectId and relevant actor(s); milestone events index projectId, milestoneId and relevant actor; proposal events index projectId, proposalId and proposer/counterparty where applicable; registry events index resolver and administrator where applicable. ConfigurationInitialized indexes token, treasury, admin. ProjectCreated must include scopeHash and milestone count; emit MilestoneCreated(projectId, milestoneId, amount, deadline, deliverablesHash, acceptanceCriteriaHash) per milestone. CancellationProposed also includes superseded proposal ID (0 if none). ProjectCompleted includes final accounting totals or makes them available in getProjectAccounting. Use explicit reason hashes for all dispute openings. Evidence uploads produce no escrow event. Revision and dispute histories are reconstructable from events even when latest values overwrite storage.

## 5. State diagrams

### 5.1 Project

```mermaid
stateDiagram-v2
    [*] --> Created: createProject
    Created --> Accepted: freelancer accepts matching terms and resolver
    Created --> Created: Safe reassigns eligible replacement
    Accepted --> Created: Safe reassigns and clears acceptance
    Created --> Cancelled: reject or either party cancels
    Accepted --> Cancelled: either party cancels
    Accepted --> Funded: client funds exact budget
    Funded --> Completed: all milestones final and balance zero
    Completed --> [*]
    Cancelled --> [*]
```

### 5.2 Milestone

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Submitted: freelancer submits
    Submitted --> RevisionRequested: client requests revision
    RevisionRequested --> Submitted: freelancer resubmits
    Submitted --> Paid: client approveAndPay
    Pending --> Disputed: client after deadline plus 7 days
    Submitted --> Disputed: client or eligible freelancer
    RevisionRequested --> Disputed: either party
    Disputed --> Resolved: assigned resolver after evidence window
    Pending --> Cancelled: unfunded cancellation or mutual settlement
    Submitted --> Cancelled: mutual settlement
    RevisionRequested --> Cancelled: mutual settlement
    Disputed --> Cancelled: mutual settlement
    Paid --> [*]
    Resolved --> [*]
    Cancelled --> [*]
```

### 5.3 Dispute lifecycle

```mermaid
stateDiagram-v2
    [*] --> EvidenceWindow: eligible openDispute
    EvidenceWindow --> AwaitingDecision: 3 days elapsed
    EvidenceWindow --> Cancelled: mutual cancellation accepted
    AwaitingDecision --> Cancelled: mutual cancellation accepted
    AwaitingDecision --> Resolved: locked resolver settles
    Resolved --> [*]
    Cancelled --> [*]
```

EvidenceWindow and AwaitingDecision are derived phases of the same Disputed milestone, not independent stored states. Time alone never moves funds.

### 5.4 Cancellation proposal

```mermaid
stateDiagram-v2
    [*] --> Active: proposeCancellation
    Active --> Accepted: counterparty accepts matching snapshots
    Active --> Rejected: counterparty rejects
    Active --> Withdrawn: proposer withdraws
    Active --> Expired: expiry reached
    Active --> Stale: covered milestone changes
    Accepted --> [*]
    Rejected --> [*]
    Withdrawn --> [*]
    Expired --> [*]
    Stale --> [*]
```

Expired and Stale are derived statuses; no automatic transfer. If both apply, report Expired first; final project closure prevents further proposal actions. A new proposal uses a new ID.

## 6. Resolver governance and trust disclosure

The approved pool replaces the roadmap's illustrative single global resolver. Each funded project still trusts exactly one locked resolver. No hard-coded global or lifetime registry maximum, as required by Phase 1. Proposed implementation: maintain a circular doubly linked list of active resolvers below capacity, with a rotation cursor; add eligible resolvers at the tail, remove on suspension or reaching capacity, reinsert at tail when capacity drops below ten if still active. Selection examines at most three distinct eligible entries because only the client and freelancer can conflict; if no nonconflicting entry exists, revert. Advance cursor to the selected entry's successor on creation. Maintain registered addresses separately for indexed reads; suspended entries remain registered. No reinstatement function in this draft. List updates must be constant-time and preserve cursor validity; exact list implementation and invariant tests required. Unfunded assignments reserve no capacity; funding rechecks eligibility and can fail if capacity changed. Safe can reassign only before funding when current resolver is unavailable (inactive) or full; off-chain unavailability while still active requires suspension or a separately approved rule. Replacement is visible and acceptance cleared. Existing funded assignments survive suspension. Count is exact funded-active projects, never above ten; no decrement for unfunded cancellation.

| Actor | Authority | Explicitly prohibited |
|---|---|---|
| Safe administrator | Add/suspend resolver; eligible pre-funding reassignment; set default treasury for future projects | Moving escrow, changing locked resolver, overriding decision, pause/upgrade |
| Assigned resolver | Resolve its funded project's disputed milestone after window; choose bounded gross award and reason | Other milestones/projects, early decision, independent withdrawal, changing recipients or fees |
| Client/freelancer | Only their specified lifecycle actions and mutual settlement | Unilateral funded refund, self-acceptance, bypassing dispute rules |
| Backend/indexer | Off-chain authentication, evidence access and read model | Escrow authority or custody of admin keys |

UI disclosure: "Each project has one assigned resolver from the approved pool. That resolver makes the final testnet dispute decision within contract limits. The platform cannot override it or replace the resolver after funding. If the resolver is unavailable, disputed funds may remain locked unless both parties agree to cancellation. Testnet only; not audited or production-ready." Display resolver address, provisional/locked status, fee rates and any suspension status. Safe intended 2-of-3 independent signers; temporary solo custody of three separately stored keys is not independent control. Verify deployed Safe threshold and signers, no residual deployer privileges, and no backend custody before deployment. No emergency pause or withdrawal: limits administrator abuse but leaves no unilateral recovery for bugs or lost keys.

## 7. Exit-gate walkthrough and verification plan

Author's specification-level review below is not independent approval or executable proof. For every row, test wrong caller, unknown IDs, wrong state and replay unless inapplicable. Assert rejected transactions preserve all state, balances, counters and logs.

| Transition / scenario | Required walkthrough and expected result |
|---|---|
| Creation | Reject zero/conflicting addresses, invalid hashes, 0/11 milestones, zero amounts, budget mismatch, nonfuture deadlines, milestone after project deadline, no eligible resolver; valid 1/10 milestones produce Created and zero liability |
| Acceptance | Wrong freelancer/hash/resolver fails; Created -> Accepted only once; stale expected resolver after reassignment fails |
| Reassignment | Safe only, eligible replacement, current inactive/full, unfunded only; Accepted -> Created; no capacity or balance change; old acceptance cannot fund |
| Rejection / unfunded cancellation | Correct actors only; all milestones final Cancelled, no transfers or capacity decrement; later accept/fund fails |
| Funding | Only Accepted client; resolver active/distinct/count < 10; exact receipt; count 9 -> 10 succeeds, 10 fails; failed allowance/transfer/receipt rolls back; second funding fails |
| Submission | Only freelancer; Pending/RevisionRequested; nonzero hash; late Pending succeeds before dispute; dispute-first blocks submission; latest timestamp resets review |
| Revision | Client only, Submitted; rounds 0 -> 1 -> 2; third request fails; resubmission required before approval |
| Approval | Client only, Submitted; full isolated balance; atomic net/fee distribution; Paid terminal; repeat or disputed approval fails |
| Pending dispute | Client only; one second before deadline+7d fails, equality succeeds; submission-first changes eligibility |
| Submitted dispute | Client may dispute immediately; freelancer one second before latest submission+10d fails, equality succeeds |
| Revision dispute | Either party may open; unrelated caller fails; duplicate dispute fails |
| Resolution | Locked resolver only, even if suspended; before 3d fails, equality succeeds; gross 0 and M-r valid, M-r+1 fails; reason required; other milestone unchanged; repeat fails |
| Proposal | Either party; exact sorted coverage of all unsettled milestones including disputed; missing/duplicate/settled ID or award > M fails; second live proposal fails |
| Accept proposal | Counterparty only; correct ID; before expiry; unchanged snapshots; changed milestone or replaced proposal fails; all covered settled atomically; prior Paid/Resolved unchanged |
| Reject / withdraw | Counterparty/proposer respectively; wrong actor/ID/expired fails; no transfer; new proposal permitted |
| Expiry / staleness | At expiry acceptance fails; version change invalidates even if state later returns to same value; new proposal gets distinct ID; no timer payment |
| Completion | Last terminal milestone only; E=0; count decreases once; no later mutations; ordinary/dispute/cancellation routes tested |
| Registry | Safe only; duplicate/zero/escrow address fails; suspended/full/conflicting skipped; rotation deterministic; list membership and cursor invariants hold; registry can exceed 64 entries; suspension does not alter funded authority |
| Treasury configuration | Safe only; reject zero/escrow address; existing projects retain treasury and terms hash, new projects snapshot updated treasury; no transfer or liability change |
| Isolation and transfer failures | Two projects with same token; settlement cannot exceed own E; unsolicited tokens do not increase E; fail each recipient transfer in turn and assert full rollback; malicious callback cannot reenter any mutation |
| Rounding | Smallest-unit values, zero fee, full refund, maximum award, large uint256-safe calculations; each distribution sums to M |
| Read/event consistency | Unknown IDs revert; event amounts, IDs, timestamps, versions and recipients match state and token deltas; no logs on revert |

### 7.1 Specification-level safety argument

Base case: creation allocates no funds and all milestones Pending. Only successful funding changes F from zero to B, and Accepted is no longer reachable after funding. Inductive step: only approveAndPay, resolveDispute and acceptCancellation reduce E; each requires a nonterminal eligible milestone, isolated balance and authorized caller. Each consumes its entire M once and marks a terminal state before external calls. Terminal states have no outgoing settlement transition. Cancellation snapshots and proposal IDs prevent stale or replaced acceptance; all covered milestones are checked before effects. Each distribution sums to M, preserving F = E + N + C + P + R and global liability. Reentrancy guard prevents callback interleaving; failed transfer reverts the transaction. Completion requires all final and E=0 and occurs once, so capacity decrement cannot repeat. No other interface can move escrow. Treasury updates affect only future projects and never alter existing recipients. This argument assumes correct implementation, standard compatible token behavior, valid deployment configuration and atomic EVM execution. It does not establish liveness, resolver fairness or absence of implementation bugs.

### 7.2 Required implementation tests (next phase)

Unit tests for every walkthrough; fuzz amounts, award bounds, timestamp boundaries and role/state combinations; invariant handler across multiple projects and arbitrary valid/invalid action sequences checking conservation, liability coverage, terminal monotonicity, exact capacity counts, immutable terms and locked resolver. Mock failing transfers at every recipient position, fee-on-transfer funding and reentrant token callbacks. Verify canonical hash vectors in Solidity and TypeScript. Test constant-bounded eligible-list selection, list updates and ten-milestone cancellation gas. No claim that these tests have run: no Solidity implementation exists yet.

## 8. Review and exit gate

| Deliverable | Status |
|---|---|
| Contract interface specification | Drafted, Section 4 |
| Project/milestone/dispute state diagrams | Drafted, Section 5; rendered review pending |
| Fund accounting model | Drafted, Section 2 |
| Event and custom-error catalogue | Drafted, Sections 3–4 |
| Resolver permission model and trust disclosure | Drafted, Section 6 |
| Transition walkthrough and safety argument | Author draft, Section 7; independent review pending |

Review decisions introduced by this draft: fixed token/admin/fee configuration with mutable default treasury, gas-bounded eligible resolver list without global cap and no reinstatement, proposal IDs and expiry equality, off-chain-only dispute evidence submissions, exact text commitment encoding, explicit read interfaces and event refinements. These are proposed implementation choices, not amendments to approved product rules. Review any mismatch against Product Rules Draft 1.4 and DEC-005–031; resolve before coding. In particular confirm eligible-list rotation semantics, evidence handling and pre-funding reassignment eligibility. Deployment addresses and token compatibility remain pre-deployment blockers, not verified facts.

- [ ] Independent reviewer walks every transition and checks authorization, preconditions, finality and accounting.
- [ ] Reviewer approves proposed choices and rendered diagrams; canonical encoding agreed.
- [ ] All contradictions and ambiguities resolved; specification approved and PR merged.

Phase 5 documentation is ready for review, not formally closed. No Solidity coding or deployment performed.

### Draft 0.3 reconciliation

Corrected two actual mismatches found on re-review: Phase 1 explicitly prohibits a hard-coded global resolver maximum, and architecture explicitly requires setTreasury for future projects. Removed the lifetime cap and restored the treasury setter with immutable per-project snapshots. The bounded eligible-list design is proposed for review; no claim of implemented gas or security verification. Architecture Section 4 administrator custody wording still called custody open despite DEC-026; corrected separately on this branch.
