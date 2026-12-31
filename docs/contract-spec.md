# MilestoneX — Contract Specification

Phase 5 · Draft 0.1 · 31 December 2026 · For review, not implementation approval

Basis: Product Rules Draft 1.4, architecture function/test matrix and DEC-005–016, DEC-018, DEC-024–031. This initial draft covers transitions, accounting, errors and events only. Testnet Base Sepolia; one non-upgradeable escrow instance; configured CAPMAN only. No pause, rescue, arbitrary withdrawal, upgrade or administrative dispute override.

## 1. State transitions

Project states: Created, Accepted, Funded, Completed, Cancelled. Completed and Cancelled are terminal. Funded means active, including when one or more milestones are disputed. No project-level Disputed or separate Approved state. Unknown IDs must revert, not default to Created. Milestone states: Pending, Submitted, RevisionRequested, Disputed, Paid, Resolved, Cancelled. Last three are terminal. All calls validate existing IDs and role before effects; project must be Funded for milestone actions. No clock-driven state mutation or payment.

### 1.1 Project transitions

| Function | Caller | Preconditions | New state / effects | Final? |
|---|---|---|---|---|
| createProject | Client | Nonzero distinct freelancer; 1–10 positive amounts sum to budget; future project and milestone deadlines, milestone deadline <= project deadline; valid scope and milestone hashes; eligible resolver selected by registry rotation, distinct from parties, active and below capacity; configured token, treasury and fees | Created; all milestones Pending; immutable terms hash/schema and financial configuration; provisional resolver | No |
| acceptProject | Freelancer | Created; expectedResolver and expectedTermsHash equal stored values | Accepted | No |
| reassignResolver | Safe administrator | Created or Accepted; current resolver unavailable or at capacity; different eligible active approved replacement below capacity and distinct from parties | Created; clear acceptance; terms unchanged | No |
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
| openDispute | Client | Pending and now >= deadline + 7 days | Disputed; record opening time and evidence deadline; increment version | No |
| openDispute | Client | Submitted; nonzero dispute reason hash | Disputed; same effects | No |
| openDispute | Freelancer | Submitted and now >= latest submission time + 10 days | Disputed; same effects | No |
| openDispute | Either party | RevisionRequested; nonzero dispute reason hash | Disputed; same effects | No |
| resolveDispute | Locked assigned resolver | Disputed; now >= opening time + 3 days; nonzero reason hash; gross award within post-resolver-fee balance | Resolved; atomic distribution; increment version; check completion | Yes |
| acceptCancellation | Counterparty | Valid funded cancellation proposal as below | Every covered unsettled milestone Cancelled; atomic distribution; increment versions; check completion | Yes |

All dispute openings require a nonzero reason hash (proposed input convention). Late submission is permitted before a dispute; transaction ordering decides races. Resubmission restarts review time. Other milestones remain independent. Evidence files remain off-chain. Proposed optional on-chain submitEvidenceReference: either party, Disputed, now < evidence deadline, nonzero reference hash; record reference/event and increment version; no state change. Exact evidence-reference interface and storage limits remain for review. Resolver may decide only at or after evidence deadline. Dispute closes by resolution or accepted mutual cancellation; no reopening or appeal.

### 1.3 Funded cancellation proposal lifecycle

Separate from project and milestone state. Proposal ID/nonce identifies each proposal so a stale wallet transaction cannot accept a replacement proposal. Proposed expiry convention: active while now < createdAt + 7 days; at equality expired. Stale proposals cannot be accepted; expiry/staleness can be recognized without a timer transaction.

| Function | Caller | Preconditions | Result | Final for proposal? |
|---|---|---|---|---|
| proposeCancellation | Either party | Funded; no live proposal; exactly one gross award per unsettled milestone, 0 <= award <= amount; no settled milestone included | Active; snapshot IDs, states, versions, allocations, proposer and expiry | No |
| acceptCancellation | Other party | Funded; expected proposal ID; active, unexpired; every covered state/version matches; escrow available | Accepted; settle all covered milestones; project Completed | Yes |
| rejectCancellation | Other party | Funded; expected proposal ID; active/unexpired | Rejected; no transfers or milestone changes | Yes |
| withdrawCancellation | Proposer | Funded; expected proposal ID; active/unexpired | Withdrawn; no transfers or milestone changes | Yes |
| Derived expiry/staleness | No caller needed | Time reached expiry or covered state/version changed | Invalid for acceptance; may be replaced by a new proposal | Yes for acceptance |

A new proposal supersedes an expired or stale one (proposed lifecycle detail). No proposer self-acceptance. Every relevant milestone mutation increments its version, including on-chain evidence reference updates if supported. Previously settled milestones are excluded and never changed. Off-chain uploads alone do not mutate contract state. Completion closes any outstanding proposal without further distributions.

### 1.4 Registry transitions

Safe only: addResolver registers a nonzero previously unregistered address as active; suspendResolver changes an existing active resolver to suspended. Neither moves funds or changes locked assignments. Reinstatement and bounded registry-selection implementation are not specified in approved rules; resolve before coding. Initial target three approved resolvers, not a protocol maximum. Rotation must skip ineligible addresses and fail safely if none available; no unbounded gas assumption. Safe 2-of-3 testnet custody exception per DEC-026; no independent-control claim. No deployer/backend privilege. Resolver identity visible to parties before acceptance.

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
| InvalidAddress / ParticipantConflict | createProject, addResolver, reassignResolver, fundProject; zero address or overlapping project roles |
| InvalidMilestoneCount / InvalidAmount / BudgetMismatch / InvalidDeadline | createProject; InvalidAmount also resolveDispute, proposeCancellation and fundProject as applicable |
| InvalidHash / UnsupportedTermsSchema | createProject, acceptProject (hash mismatch separately below), submitMilestone, requestRevision, openDispute, resolveDispute, optional evidence reference |
| NoEligibleResolver / ResolverInactive / ResolverCapacityReached | createProject, reassignResolver, fundProject as applicable |
| ResolverAlreadyRegistered / UnknownResolver | addResolver, suspendResolver, reassignResolver |
| ResolverMismatch / TermsHashMismatch | acceptProject |
| UnsupportedToken / InvalidFeeConfiguration | Deployment/config validation; createProject/fundProject only if a token or fee argument is exposed; fixed-token design does not need a user token argument |
| IncorrectFundingAmount / AlreadyFunded | fundProject; exact receipt and duplicate funding guards |
| RevisionLimitReached | requestRevision |
| DisputeNotEligible / EvidenceWindowClosed / EvidenceWindowOpen | openDispute / optional submitEvidenceReference / resolveDispute respectively |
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
| optional submitEvidenceReference | EvidenceReferenceSubmitted(actor, referenceHash, timestamp, version) |
| resolveDispute | DisputeResolved(resolver, reasonHash, grossAward, freelancerNet, clientRefund, platformFee, resolverFee, version) |
| proposeCancellation | CancellationProposed(proposalId, proposer, expiresAt, covered milestone IDs, awards, states, versions) |
| acceptCancellation | CancellationAccepted(proposalId, counterparty), MilestoneCancelled per covered milestone (proposalId, grossAward, freelancerNet, clientRefund, platformFee, version; resolver fee zero) |
| rejectCancellation | CancellationRejected(proposalId, actor) |
| withdrawCancellation | CancellationWithdrawn(proposalId, actor) |
| addResolver | ResolverAdded(resolver, administrator) |
| suspendResolver | ResolverSuspended(resolver, administrator) |
| Internal completion | ProjectCompleted(projectId), ResolverCapacityChanged(resolver, count), emitted once; proposal closure reflected in completion/state |
| Deployment | Proposed ConfigurationInitialized(admin, token, treasury, fee rates) |

Settlement events plus immutable recipient addresses must reconstruct every distribution. ERC-20 Transfer logs are supplemental, not a replacement for escrow events. Expiry/staleness is derived; no event is emitted merely because time passes. Proposed replacement proposal logs identify the superseded ID if needed for indexing.

## Review boundary

This is not the Phase 5 exit gate. Proposed choices requiring review: exact ABI/error precedence, proposal ID and expiry/replacement semantics, evidence-reference function and bounds, registry rotation scalability/reinstatement, canonical terms encoding details and read interfaces. Approved business rules are unchanged. Next review must walk every transition, including wrong caller/state, boundary timestamps, duplicate settlement, stale proposal, failed transfers and resolver capacity, then complete diagrams and full interface specification. No Solidity code or deployment is authorized by this draft.
