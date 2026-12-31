# MilestoneX — Contract Specification

Phase 5 · Version 1.1 · 31 December 2026 · Approved MVP1 specification (dual-token amendment effective on merge)

Basis: Product Rules Draft 1.5, architecture function/test matrix and DEC-005–016, DEC-018, DEC-024–038. The project owner reviewed Draft 0.3 and delegated final technical decisions and corrections. This is the normative contract interface and safety specification for implementation, not an audit or deployment approval. Testnet Base Sepolia; one non-upgradeable escrow instance; two immutable approved ERC-20 test tokens (CAPMAN and MilestoneX Mock USDC). No pause, rescue, arbitrary withdrawal, upgrade or administrative dispute override.

## 1. State transitions

Project states (explicit enum values): Created=0, Accepted=1, Funded=2, Completed=3, Cancelled=4. Completed and Cancelled are terminal. Funded means active, including when one or more milestones are disputed. No project-level Disputed or separate Approved state. Unknown IDs must revert, not default to Created. Milestone states: Pending=0, Submitted=1, RevisionRequested=2, Disputed=3, Paid=4, Resolved=5, Cancelled=6. Last three are terminal. All calls validate existing IDs and role before effects; project must be Funded for milestone actions. No clock-driven state mutation or payment.

### 1.1 Project transitions

| Function | Caller | Preconditions | New state / effects | Final? |
|---|---|---|---|---|
| createProject | Client | Nonzero distinct freelancer; 1–10 positive amounts sum to budget; future project and milestone deadlines, milestone deadline <= project deadline; valid scope and milestone hashes; expectedTreasury equals current default; eligible resolver selected by registry rotation, distinct from parties, active and below capacity; selected token is one of the two approved addresses; configured treasury and fees | Created; all milestones Pending; immutable terms hash/schema and financial configuration; provisional resolver | No |
| acceptProject | Freelancer | Created; expectedResolver, expectedTermsHash and expectedAssignmentVersion equal stored values | Accepted | No |
| reassignResolver | Safe administrator | Created or Accepted; current resolver inactive or at capacity; expectedAssignmentVersion matches; different eligible active approved replacement below capacity and distinct from parties | Created; clear acceptance; increment assignmentVersion; terms unchanged | No |
| rejectProject | Freelancer | Created (invitation awaiting acceptance) | Cancelled; all milestones Cancelled; no funds | Yes |
| cancelUnfunded | Either party | Created or Accepted | Cancelled; all milestones Cancelled; no funds | Yes |
| fundProject | Client | Accepted; expectedAssignmentVersion matches; assigned resolver active, distinct and below 10 funded projects; full budget allowance and exact receipt of the project's stored token | Funded; lock resolver; increment capacity once | No |
| Internal completion after settlement | No independent caller | Funded; all milestones Paid, Resolved or Cancelled; remaining = 0 | Completed; decrement capacity once; close any outstanding proposal | Yes |

Assignment version starts at 1 and increments on every reassignment; it cannot wrap. Acceptance applies to that version only; funding requires the currently accepted assignment version. An expected treasury, resolver or version is an equality guard, never a way for the caller to choose a recipient. Creation alone requires future terms deadlines; acceptance, reassignment and funding may occur after a deadline (show overdue warnings; either party may cancel while unfunded). No automatic expiry of unfunded projects. Unfunded projects do not consume capacity. Suspension prevents new assignments and funding with that resolver, not resolution of existing funded assignments. No funded project can enter project-level Cancelled under Draft 1.5.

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

Every single-milestone mutation takes expectedVersion and requires it to equal the current milestone version before state changes. This includes submit, revision, approval, dispute opening and resolution. Version starts at 0 and increments once on every state change, including unfunded cancellation, with no wrap. A stale action must be refreshed and explicitly reconfirmed, not automatically retried. All dispute openings require a nonzero reason hash. Late submission is permitted before a dispute; transaction ordering decides races. If submission wins, a pending-dispute transaction with the old version reverts; the client can explicitly review and open a new dispute against the Submitted version. Retain initialSubmittedAt on first submission and latestSubmittedAt on every submission; initial lateness derives from initialSubmittedAt > deadline; each submission event has its own timestamp. Resubmission restarts review time. Other milestones remain independent. Evidence files remain off-chain. For MVP1 evidence uploads remain off-chain; there is no separate on-chain evidence submission function. Submission and decision hashes commit to relevant off-chain records. The three-day window is enforced for resolution on-chain and for evidence registration by the backend. Evidence may be registered during [openedAt, evidenceDeadline), by the two authenticated parties only. The API must finalize and verify uploaded objects before the cutoff (issuing a URL alone is not submission); expiration of an upload URL must not exceed the remaining window. Use confirmed canonical dispute identity, server receipt time and a fresh chain-state check; reject final registration at/after the on-chain deadline or when the dispute is no longer open. Preserve and audit accepted evidence, handle reorgs and distinguish upload-in-progress from accepted evidence. The resolver reads both participants' accepted evidence; the contract cannot guarantee evidence availability, timeliness off-chain or fairness. Resolver may decide only at or after evidence deadline. Dispute closes by resolution or accepted mutual cancellation; no reopening or appeal.

### 1.3 Funded cancellation proposal lifecycle

Separate from project and milestone state. Proposal ID/nonce identifies each proposal so a stale wallet transaction cannot accept a replacement proposal. Expiry convention: active while now < createdAt + 7 days; at equality expired. Stale proposals cannot be accepted; expiry/staleness can be recognized without a timer transaction.

| Function | Caller | Preconditions | Result | Final for proposal? |
|---|---|---|---|---|
| proposeCancellation | Either party | Funded; no live proposal; exactly one gross award and expected milestone version per unsettled milestone, 0 <= award <= amount; expected versions must match; no settled milestone included | Active; snapshot IDs, states, versions, allocations, proposer and expiry | No |
| acceptCancellation | Other party | Funded; expected proposal ID; active, unexpired; every covered state/version matches; escrow available | Accepted; settle all covered milestones; project Completed | Yes |
| rejectCancellation | Other party | Funded; expected proposal ID; active/unexpired | Rejected; no transfers or milestone changes | Yes |
| withdrawCancellation | Proposer | Funded; expected proposal ID; active/unexpired | Withdrawn; no transfers or milestone changes | Yes |
| Derived expiry/staleness | No caller needed | Time reached expiry or covered state/version changed | Invalid for acceptance; may be replaced by a new proposal | Yes for acceptance |

Reject and withdraw also require a live, non-stale proposal. A new proposal supersedes an expired or stale one. No proposer self-acceptance. Every relevant milestone mutation increments its version, including any future on-chain evidence reference updates if introduced. Previously settled milestones are excluded and never changed. Off-chain uploads alone do not mutate contract state. Completion leaves the latest accepted/closed proposal record intact; any otherwise active proposal is now derived Stale (or Expired if time elapsed), never executable. Only latest proposal storage is required; prior proposals remain in events.

### 1.4 Registry transitions

Safe only: addResolver registers a nonzero previously unregistered address as active; suspendResolver changes an existing active resolver to suspended. Neither moves funds or changes locked assignments. MVP implementation: suspension is irreversible for that registered address; no reinstatement function; gas-bounded registry selection as specified in Section 6. Safe may also update the default treasury for future projects only. Initial target three approved resolvers, not a protocol maximum. Rotation must skip ineligible addresses and fail safely if none available; no unbounded gas assumption. Safe 2-of-3 testnet custody exception per DEC-026; no independent-control claim. No deployer/backend privilege. Resolver identity visible to parties before acceptance.

## 2. Accounting

### 2.1 Payment-token model (DEC-038)

Exactly two distinct immutable ERC-20 addresses are configured in the escrow constructor: CAPMAN (CMT, expected 18 decimals) and a self-deployed MilestoneX Mock USDC (mUSDC, 6 decimals). mUSDC is a test token, not official Circle USDC, not dollar-backed or redeemable, and has no monetary value. Both local token deployments must be verified on Base Sepolia before escrow deployment. Reuse the CAPMAN contract design previously deployed on Ethereum Sepolia; deploy it on Base Sepolia rather than reusing its Ethereum Sepolia address. Implement mUSDC as a standard, non-upgradeable ERC-20 with 6 decimals and a fixed positive initial supply minted once to a specified nonzero distribution wallet; use smallest units in its constructor. No post-deployment mint, freeze, blacklist, transfer fee, rebasing, proxy, admin or arbitrary balance edit. Testers receive tokens by ordinary test-token transfers; a faucet is not required. Supply and actual distribution/deployment addresses are deployment values.

The escrow validates the selected token against its fixed two-address allowlist at project creation, stores it immutably, and includes it in the existing canonical terms hash. All milestones, funding, fee payments, refunds and cancellation allocations of that project use that token; no token change, mixed-token project, swap, exchange rate, price oracle, native currency or third-party token listing. The Safe cannot modify the token allowlist. The same project state machine, resolver registry (capacity across both tokens combined), fees, and treasury apply. Verify decimals and contract code on deployment; constructor requires both tokens have code and return the expected distinct decimal counts. Do not treat name, symbol or decimals alone as proof of compatible token code. Every financial action uses the exact stored token address; display only verified token metadata. Gas is still Base Sepolia test ETH.

### 2.2 Conservation and settlement

All amounts in the selected project's token smallest units; no native ETH settlement. Per project track budget B, total funded F, cumulative freelancer net N, client refunds C, platform fees P, resolver fees R, remaining escrow E, final milestone count and funded-active capacity membership. Per milestone track immutable amount M, state, version, revision count, latest submission timestamp/hash, dispute timing/reason, and final distribution amounts. Counters may be derived instead of stored if equivalent and bounded; storage layout is deferred.

Invariant after every successful transaction:

    F = E + N + C + P + R
    F in {0, B}
    E = sum of unsettled milestone amounts if Funded, otherwise 0
    B = sum of all milestone amounts

For unfunded cancellation F = E = N = C = P = R = 0. For Completed F = B and E = 0. Each funded final milestone has exactly one settlement whose recipient amounts sum to M; unfunded Cancelled milestones have zero distribution. finalCount equals the number of terminal milestones even on unfunded cancellation. A project is Funded iff it has received its budget and retains at least one unsettled milestone; the final settlement must atomically complete it. All totals nonnegative; no cross-project borrowing. For each supported token address T independently, L[T] = sum of E across projects whose stored token is T, and IERC20(T).balanceOf(escrow) >= L[T]. Maintain `mapping(address => uint256) totalLiability` privately; never sum raw amounts across tokens or use one token's balance to cover another token's deficit. Unsolicited transfers are surplus for that particular token, not project credit, and cannot be rescued under MVP1 (including unsupported tokens accidentally sent directly). Track L[T] incrementally, not by iterating all projects. A deficit in T blocks fund movement for T, but does not block healthy projects in the other token; it is an invariant violation, not authorization to use other balances. No actual-value equivalence between the tokens is assumed.

| Path | Freelancer net | Client refund | Treasury | Resolver |
|---|---:|---:|---:|---:|
| approveAndPay | M - p | 0 | p = floor(M * 200 / 10000) | 0 |
| resolveDispute | g - p | M - r - g | p = floor(g * 200 / 10000) | r = floor(M * 100 / 10000) |
| acceptCancellation (each milestone) | g - p | M - g | p = floor(g * 200 / 10000) | 0 |

Dispute: 0 <= g <= M - r. Cancellation: 0 <= g <= M. Use overflow-safe integer fee calculation with rounding down. For stored token T, funding increases F and E by B once and L[T] by B; no fees. Before any funding or settlement, require IERC20(T).balanceOf(escrow) >= current L[T]. Verify exact increase B in T after safe transferFrom; any mismatch reverts. After settlement require exact decrease of T equal to total settled amounts and balance >= new L[T]. Never read or transfer the other payment token in these operations. A deficit or balance-delta mismatch reverts rather than moving another project's funds. These checks complement, not replace, the requirement to deploy verified standard ERC-20 test tokens. Each settlement reduces E and L[T] by M, increments N/C/P/R by exact recipient amounts, marks terminal and checks completion before external transfers. Skip zero transfers. Use full-precision floor multiplication/division (or an equivalent overflow-safe computation). Zero fees from rounding are valid. Treasury may coincide with a participant or resolver; track amounts by accounting category and aggregate expected balance deltas per address in tests; the three project roles still must be distinct. No recipient may be the escrow itself. Use SafeERC20, nonReentrant and checks-effects-interactions on fund-moving paths. Any failed recipient transfer reverts all transfers, state, counters and events, including earlier successful transfers in the same transaction. Direct transfers avoid separate claims/withdrawals and outstanding credit accounting, but one failing recipient blocks the entire settlement; no administrative bypass. Verify both tokens' compatibility (no fee-on-transfer/rebase or incompatible controls) before deployment. Compute fees in integer smallest units, not binary floating point. Example: 100 CMT = 100 × 10^18 units and 100 mUSDC = 100 × 10^6 units; ordinary payment pays 98 tokens and 2 tokens in the selected currency. The UI uses exact decimal parsing/formatting, rejects excess fractional digits, and displays separate balances/totals by token, never combined dollar or token totals.

## 3. Errors and events

Stable error names and event ABI conventions for MVP1. All state-changing functions revert on unauthorized role, invalid IDs/states or invalid input; no silent success on duplicate settlement. Token/library errors may bubble up. Every successful transition emits its event after effects; reverted transactions retain no logs. Index projectId and milestoneId where present, plus one relevant actor where useful (maximum three indexed fields for nonanonymous events). Include actor, relevant hashes/timestamps, state/version and amounts in data as appropriate. Never emit private evidence contents or access URLs.

### 3.1 Custom-error catalogue and mapping

| Error | Functions / condition |
|---|---|
| UnauthorizedCaller | All role-restricted mutations; wrong participant, resolver or Safe |
| UnknownProject / UnknownMilestone | All functions taking respective IDs |
| InvalidProjectState / InvalidMilestoneState | All lifecycle mutations requiring a particular state |
| InvalidAddress / ParticipantConflict | createProject, addResolver, reassignResolver, fundProject, setTreasury as applicable; zero address or overlapping project roles |
| InvalidMilestoneCount / InvalidAmount / BudgetMismatch / InvalidDeadline | createProject; InvalidAmount also resolveDispute, proposeCancellation and fundProject as applicable |
| InvalidHash | createProject, acceptProject (hash mismatch separately below), submitMilestone, requestRevision, openDispute, resolveDispute |
| NoEligibleResolver / ResolverInactive / ResolverCapacityReached | createProject, reassignResolver, fundProject as applicable |
| ResolverAlreadyRegistered / UnknownResolver | addResolver, suspendResolver, reassignResolver |
| ResolverMismatch / TermsHashMismatch | acceptProject |
| UnsupportedToken | createProject and getTotalLiability; address not in immutable two-token allowlist |
| InvalidTokenConfiguration | Constructor; duplicate/zero/escrow-self token address, absent token code or incompatible expected decimals |
| IncorrectFundingAmount / AlreadyFunded | fundProject; exact receipt and duplicate funding guards |
| RevisionLimitReached | requestRevision |
| DisputeNotEligible / EvidenceWindowOpen | openDispute / resolveDispute as applicable |
| AlreadySettled / InsufficientProjectEscrow | approveAndPay, resolveDispute, acceptCancellation; terminal milestone or insufficient isolated balance |
| ActiveProposalExists / InvalidAllocation | proposeCancellation; live proposal or missing, duplicate, settled or out-of-range allocation |
| UnknownProposal / ProposalMismatch / ProposalExpired / ProposalStale / InvalidProposalState | acceptCancellation, rejectCancellation, withdrawCancellation as applicable; stale acceptance always reverts |
| SelfAcceptance | acceptCancellation |
| AccountingInvariantViolation | Internal settlement/completion/capacity guards; pre-existing token deficit or incorrect outgoing escrow balance delta |
| StaleMilestoneVersion | All single-milestone actions and proposal creation when expected version differs |
| StaleAssignmentVersion | acceptProject, fundProject, reassignResolver |
| TreasuryMismatch | createProject; expected default treasury no longer matches |
| InvalidRegistryIndex / ResolverAlreadySuspended / ResolverReassignmentNotNeeded / InvalidRecipient | Registry read, duplicate suspension, unnecessary reassignment or escrow itself as recipient |

### 3.2 Event catalogue and function mapping

Exact event signatures below use the listed field order. IDs, amounts, versions, counts, fee bps, deadlines and timestamps are uint256; addresses are address; hash fields are bytes32; *State* values are uint8 enum values; acceptanceCleared is bool. Fields marked `*` are indexed; array fields are unindexed. Each non-anonymous event has at most three indexed fields. These names and payloads are stable; the implementation may use typed enums whose ABI is uint8. Events always refer to the actual actor (`msg.sender`) where applicable.

| Function | Event (fields in order; * = indexed) |
|---|---|
| Constructor | ConfigurationInitialized(capmanToken\*, mockUsdcToken\*, admin\*, treasury, platformBps, resolverBps, schemaVersion) |
| createProject | ProjectCreated(projectId\*, client\*, freelancer\*, resolver, token, treasury, platformBps, resolverBps, budget, projectDeadline, scopeHash, termsHash, schemaVersion, milestoneCount, assignmentVersion); ResolverAssigned(projectId\*, resolver\*, assignmentVersion); MilestoneCreated(projectId\*, milestoneId\*, amount, deadline, deliverablesHash, acceptanceCriteriaHash) per ordered milestone |
| acceptProject | ProjectAccepted(projectId\*, freelancer\*, resolver\*, termsHash, assignmentVersion) |
| reassignResolver | ResolverReassigned(projectId\*, oldResolver\*, newResolver\*, administrator, acceptanceCleared, assignmentVersion) |
| rejectProject | ProjectRejected(projectId\*, freelancer\*); ProjectCancelled(projectId\*, actor\*); MilestoneCancelled per milestone (zero amounts, proposalId=0) |
| cancelUnfunded | ProjectCancelled(projectId\*, actor\*); MilestoneCancelled per milestone (zero amounts, proposalId=0) |
| fundProject | ProjectFunded(projectId\*, client\*, resolver\*, token, amount, assignmentVersion); ResolverCapacityChanged(resolver\*, fundedActiveCount) |
| submitMilestone | MilestoneSubmitted(projectId\*, milestoneId\*, freelancer\*, submissionHash, timestamp, version) |
| requestRevision | RevisionRequested(projectId\*, milestoneId\*, client\*, reasonHash, revisionCount, version) |
| approveAndPay | MilestonePaid(projectId\*, milestoneId\*, client\*, freelancerNet, platformFee, version) |
| openDispute | DisputeOpened(projectId\*, milestoneId\*, actor\*, reasonHash, openedAt, evidenceDeadline, version) |
| resolveDispute | DisputeResolved(projectId\*, milestoneId\*, resolver\*, reasonHash, grossAward, freelancerNet, clientRefund, platformFee, resolverFee, version) |
| proposeCancellation | CancellationProposed(projectId\*, proposalId\*, proposer\*, expiresAt, supersededProposalId, milestoneIds, grossAwards, states, versions) |
| acceptCancellation | CancellationAccepted(projectId\*, proposalId\*, counterparty\*); MilestoneCancelled(projectId\*, milestoneId\*, actor\*, proposalId, grossAward, freelancerNet, clientRefund, platformFee, version) per covered milestone |
| rejectCancellation | CancellationRejected(projectId\*, proposalId\*, actor\*) |
| withdrawCancellation | CancellationWithdrawn(projectId\*, proposalId\*, actor\*) |
| addResolver | ResolverAdded(resolver\*, administrator\*) |
| suspendResolver | ResolverSuspended(resolver\*, administrator\*) |
| setTreasury | TreasuryUpdated(oldTreasury\*, newTreasury\*, administrator\*) |
| Internal completion | ProjectCompleted(projectId\*, F, N, C, P, R); ResolverCapacityChanged(resolver\*, fundedActiveCount), emitted once |

Array types in CancellationProposed are uint256[] milestoneIds, uint256[] grossAwards, uint8[] states and uint256[] versions; arrays have matching lengths and sorted milestone IDs. SupersededProposalId is zero on the first proposal and the previous proposal ID on replacement (regardless of its final status). MilestoneCancelled always uses the signature shown for acceptCancellation, including unfunded cancellation; no resolver fee. On reassignment, acceptanceCleared is true precisely if the old project state was Accepted. ProjectCompleted implies E=0; compute F, N, C, P, R from the final accounting. Settlement events plus immutable project token and recipient addresses reconstruct every distribution. The indexer must resolve token from ProjectCreated/getProject for every settlement log; amounts have meaning only alongside the token address. ProjectCreated and ProjectFunded include the token; no need to duplicate it in every milestone event. ERC-20 Transfer logs are supplemental. Expiry/staleness is derived; no event is emitted merely because time passes. Emit aggregate project completion and its capacity event after operation-specific settlement logs; all logs and state roll back if any transfer fails. Emitting logs before token transfers is permitted provided all state effects precede the transfer and any revert discards logs.

## 4. Contract interface specification

Normative write/read ABI for MVP1; concrete Solidity structs and return tuples must preserve the listed types and field order. This is a specification, not implementation. All mutations external, nonpayable; no payable receive/fallback. Use uint256 project IDs starting at 1, zero-based uint256 milestone IDs, monotonically increasing uint256 proposal IDs per project starting at 1. All timestamps uint256 seconds, amounts uint256, hashes bytes32. Terms deadlines must be at most uint64.max (checked at creation) to make grace-period arithmetic safe; perform all time arithmetic in uint256. Boolean flags use bool, enums uint8 ABI representation; monotonic IDs/versions never wrap. Enums use explicit existence checks; default values are never valid records. The two permitted token addresses, their expected decimals (18/6 respectively), Safe administrator and fee constants are fixed at deployment. The Safe may update the default treasury for future projects only via setTreasury; each project snapshots its treasury at creation and never changes it.

### 4.1 Write interface

Role, state, effects and events are normative in Sections 1–3. All four fund-moving functions use nonReentrant and SafeERC20. Other mutations make no external calls and must not be reachable during token callbacks; apply the same reentrancy guard to all external mutations for a simple uniform boundary. Internal helpers are not public.

| Signature | Additional input validation / result |
|---|---|
| constructor(address capmanToken, address mockUsdcToken, address treasury, address admin) | Nonzero addresses; token addresses distinct and not escrow itself; both token contracts and admin have deployed code; validate IERC20Metadata.decimals() returns 18 for CAPMAN and 6 for mUSDC (revert InvalidTokenConfiguration on missing/mismatched metadata); admin is intended deployed Safe (verify threshold, owners and enabled modules operationally); treasury/admin not escrow itself; fixed 200/100 bps; emit ConfigurationInitialized |
| createProject(address freelancer, uint256 projectDeadline, bytes32 scopeHash, uint256 budget, address token, address expectedTreasury, MilestoneTerms[] terms) returns (uint256 projectId) | Caller client; reject unsupported token; snapshot selected token; schema version fixed to 1; derive terms hash internally; validate length 1–10 before iterating, hashes and checked sum; assign resolver; return new ID |
| acceptProject(uint256 projectId, address expectedResolver, bytes32 expectedTermsHash, uint256 expectedAssignmentVersion) | Match both commitments and assignment version; no acceptance on behalf of another |
| rejectProject(uint256 projectId) | Freelancer only while Created |
| cancelUnfunded(uint256 projectId) | Either participant while Created/Accepted |
| reassignResolver(uint256 projectId, address replacement, uint256 expectedAssignmentVersion) | Safe only; replacement eligible and distinct; no post-funding reassignment |
| fundProject(uint256 projectId, uint256 expectedAssignmentVersion) | No user amount or token input: pull exactly stored budget in stored project token from client; verify receipt |
| submitMilestone(uint256 projectId, uint256 milestoneId, uint256 expectedVersion, bytes32 submissionHash) | Nonzero commitment; timestamp from block |
| requestRevision(uint256 projectId, uint256 milestoneId, uint256 expectedVersion, bytes32 reasonHash) | Nonzero commitment; enforce two rounds |
| approveAndPay(uint256 projectId, uint256 milestoneId, uint256 expectedVersion) | Full gross award M; no amount or recipient override |
| openDispute(uint256 projectId, uint256 milestoneId, uint256 expectedVersion, bytes32 reasonHash) | Role-specific timing in Section 1; nonzero hash |
| resolveDispute(uint256 projectId, uint256 milestoneId, uint256 expectedVersion, uint256 grossAward, bytes32 reasonHash) | Bound gross award; nonzero decision hash; only locked resolver |
| proposeCancellation(uint256 projectId, Allocation[] allocations) returns (uint256 proposalId) | Validate length 1–10 before iterating; sorted ascending milestone IDs; exact coverage of unsettled milestones; no duplicates; snapshot states and versions |
| acceptCancellation(uint256 projectId, uint256 proposalId) | Match current proposal ID and snapshots; settle atomically |
| rejectCancellation(uint256 projectId, uint256 proposalId) | Match current proposal ID; counterparty only |
| withdrawCancellation(uint256 projectId, uint256 proposalId) | Match current proposal ID; proposer only |
| addResolver(address resolver) | Safe only; nonzero, not previously registered, not escrow itself |
| suspendResolver(address resolver) | Safe only; currently active |
| setTreasury(address treasury) | Safe only; nonzero, not escrow itself; update default for future projects only; emit TreasuryUpdated(oldTreasury, newTreasury, administrator); no escrow movement |

MilestoneTerms = (uint256 amount, uint256 deadline, bytes32 deliverablesHash, bytes32 acceptanceCriteriaHash). Allocation = (uint256 milestoneId, uint256 grossAward, uint256 expectedVersion). Milestone title is included in the off-chain deliverables commitment; scope includes project title and description. Use an agreed UTF-8 text format and publish exact bytes to both parties before acceptance; no private text on-chain. Canonical text convention: UTF-8 of exact displayed text, no normalization or trimming; title and body separately hashed and combined using abi.encode(bytes32,bytes32). For scope combine title and description; for deliverables combine title and deliverable text. Acceptance criteria hash is keccak256 of its exact UTF-8 bytes.

Canonical schema v1 (DEC-029): for each ordered milestone i compute keccak256(abi.encode(uint256(i), uint256(amount), uint256(deadline), bytes32(deliverablesHash), bytes32(acceptanceCriteriaHash))). Then compute keccak256(abi.encode(uint256(1), address(client), address(freelancer), uint256(projectDeadline), bytes32(scopeHash), bytes32[](orderedMilestoneHashes), uint256(budget), address(token), address(projectTreasurySnapshot), uint256(200), uint256(100))). Resolver excluded from terms hash because it is provisional; checked separately on acceptance. The token address was already part of schema 1 and now commits to the selected approved token, so the encoding and existing test vector stay unchanged. A change to only the selected token must produce a different termsHash. The user must cancel/recreate an unfunded project to change token and obtain fresh acceptance. A fixed reference vector follows below; implementation must independently reproduce it with Solidity and viem before deployment. Nonzero hashes do not prove off-chain content validity. Never hash a URL that expires; commit to immutable content bytes (or a stable manifest of content hashes), retain those exact bytes off-chain, and verify the returned content against the commitment before displaying it as verified. For dispute/revision/decision reasons hash exact UTF-8 text; a submission commits to a retained immutable manifest of description and evidence content hashes. Define that off-chain manifest's versioned serialization in the evidence/API implementation before integrating; it is an opaque bytes32 to the contract. Public hashes are not encryption; avoid confidential on-chain metadata and disclose that low-entropy content can be guessed.

#### 4.1.1 Canonical terms reference vector

For ABI schema 1, use test fixture addresses `0x1111111111111111111111111111111111111111` (client), `0x2222222222222222222222222222222222222222` (freelancer), `0x3333333333333333333333333333333333333333` (token), `0x4444444444444444444444444444444444444444` (treasury). Project deadline 2000000200, budget 300 smallest units, project title `Demo`, description `Build UI`. Ordered milestones: (0, 100, 2000000000, `Design`, `Wireframe`, `Two screens`); (1, 200, 2000000100, `Build`, `Prototype`, `All links work`). These are synthetic fixture values, not deployment addresses. Expected Keccak-256 outputs:

| Field | Expected bytes32 |
|---|---|
| scopeHash | `0x7f28c86eab020a948c01a65160c6ad229f65125608ad4afefd82f68fb9fab3dc` |
| deliverablesHash0 | `0xb291ea1cda7c700a15c5ce078bc48da8deee93d9f45ac5141d99cd08b51a5fc8` |
| acceptanceCriteriaHash0 | `0x4ed785303a0ddec94811ae55cf606b4e99d31900d7e0261c4da05a3f4363cb2b` |
| deliverablesHash1 | `0x85a018b0d69259c8ccc48a4a478a31997f91fa200512770cfef640f82239696e` |
| acceptanceCriteriaHash1 | `0x2456164364862ca82e7699d7e6a1e2f29ef4ea88059caf7f2058e7005235c2aa` |
| milestoneHash0 | `0x2460019684d3283deaf9a4aac6f396065dacb26a018696575aa93735eb9f55d5` |
| milestoneHash1 | `0xa78a1f6f27ae6dd372c2cbf3eccdcc7bc33b1fe8e3c7d1ea9aa461256b3bcd1d` |
| termsHash | `0x308bd7eca1cd7856be2c3e8a88379a3aae4e376ca75922d3e21ed89837987355` |

Dual-token binding fixture: keep every field and raw amount above identical, changing only `token` to synthetic address `0x5555555555555555555555555555555555555555`. Expected termsHash is `0xb9cff420800a96149549b82b888d0dfc631091d802c4fa200f7d54c3fe8475a3`; the first fixture hash must not match this second project. These are raw-unit fixtures, not equivalent human-readable values across currencies.

Reference calculated with a separate Keccak/ABI-word encoder (validated against known empty and ASCII `abc` Keccak digests); Solidity and TypeScript/viem cross-check is an implementation test, not executed here.

### 4.2 Read interface

All view calls have no role restriction; blockchain data is public. No unbounded project enumeration. Index events off-chain. Explicit getters (avoid unintended public mapping getters):

| Signature | Return |
|---|---|
| getConfiguration() | capmanToken, mockUsdcToken, treasury, admin, platformBps, resolverBps, schemaVersion |
| getTokenConfig(address token) | supported (bool), decimals (uint8); true/18 for CAPMAN, true/6 for mUSDC; false/0 otherwise |
| getProject(uint256 projectId) | client, freelancer, resolver, token, treasury, platformBps, resolverBps, state, deadline, budget, scopeHash, termsHash, schemaVersion, milestoneCount, finalCount, assignmentVersion, locked status |
| getProjectAccounting(uint256 projectId) | F, E, N, C, P, R |
| getMilestone(uint256 projectId, uint256 milestoneId) | immutable terms, state, version, revisionCount, latest submissionHash, initialSubmittedAt, latestSubmittedAt, latest revision reason, dispute opening/deadline/reason, resolution reason, settlement amounts |
| getCancellation(uint256 projectId) | current proposal ID, proposer, expiresAt, derived status, allocations and state/version snapshots (max 10); None/zero ID and empty arrays if absent |
| getResolver(address resolver) | registered, active, fundedActiveCount |
| getResolverCount() | registry length (including suspended) |
| getResolverAt(uint256 index) | resolver address; zero-based index; reject out-of-range |
| getTotalLiability(address token) | L[token]; reject unsupported addresses with UnsupportedToken |
| getProjectCount() | number of created projects |

No separate claim, withdraw, release, pause, rescue, emergency or upgrade interface. No state-changing fallback; direct ETH is not accepted (forced ETH, if any, is not accounted for or recoverable). No on-chain evidence upload or separate evidence-reference write. Backend enforces authenticated evidence access and upload window; on-chain resolver timing cannot prove that all off-chain evidence was considered.

### 4.3 ABI conventions and error behavior

Use parameterless custom errors named in Section 3.1, with slash-separated names denoting distinct errors. Token/library errors may bubble up. Error precedence is not an API promise; several guards may fail together, and tests should isolate each violated guard. For exact funding receipt use IncorrectFundingAmount; only the payment token at creation is caller-selectable from the fixed allowlist; schema/fee values cannot be changed. The constructor rejects zero addresses, duplicate token addresses, escrow itself as token/treasury/admin, absent token/admin code and invalid expected token decimals. Verify the configured addresses and deployed bytecode are the intended CAPMAN and MilestoneX Mock USDC and the admin is the intended Safe before deployment, not by trusting a reported name or symbol. No extra public mutation may be introduced outside Section 4.1 without updating this document and decision log.

Proposal status enum: None=0, Active=1, Accepted=2, Rejected=3, Withdrawn=4, Expired=5, Stale=6. Terminal recorded statuses take precedence over derived time/state statuses. For an otherwise Active proposal, Expired takes precedence over Stale; neither can be accepted, rejected or withdrawn. The latest proposal record is retained until replaced. No time-based transaction or fee applies to invalidation.

For read tuples, the field order is as listed; use uint256 for all amounts, IDs, counts, timestamps, bps, versions and schemaVersion, address for account/contract fields, bool for active/registered/locked flags, bytes32 for hash/reason commitments, uint8 for enums and token decimals. getMilestone returns MilestoneTerms first, then state, version, revisionCount, latestSubmissionHash, initialSubmittedAt, latestSubmittedAt, latestRevisionReasonHash, disputeOpenedAt, evidenceDeadline, disputeReasonHash, resolutionReasonHash, settlement (grossAward, freelancerNet, clientRefund, platformFee, resolverFee). Unset values are zero; milestone existence is checked separately. getCancellation returns proposalId, proposer, expiresAt, status, Allocation[] (expectedVersion is the snapshotted version), uint8[] state snapshots in matching order. The project getter's locked flag is true after successful funding, including Completed. getProjectAccounting order is F, E, N, C, P, R. A project or milestone read with unknown ID reverts; an unknown resolver read returns registered=false, active=false, count=0. Registry indexes outside length revert. No unbounded returns or iteration. For all reason and submission history, reconstruct prior versions from events.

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

The approved pool replaces the roadmap's illustrative single global resolver. Each funded project still trusts exactly one locked resolver. No hard-coded global or lifetime registry maximum, as required by Phase 1. Maintain a circular doubly linked list of active resolvers below capacity, with a rotation cursor; add eligible resolvers at the tail, remove on suspension or reaching capacity, reinsert at tail when capacity drops below ten if still active. Selection examines at most three distinct eligible entries because only the client and freelancer can conflict; if no nonconflicting entry exists, revert. Advance cursor to the selected entry's successor on creation. Maintain registered addresses separately for indexed reads; suspended entries remain registered. No reinstatement function; suspension is permanent for that address. A resolver whose capacity merely fills may reenter automatically when it drops below capacity, if still active. Use the cursor as head of the logical rotation queue; append before cursor (tail). First insertion sets cursor to itself; removal of cursor advances to its successor, or zero when last entry is removed. On selection advance cursor to selected successor (including wrap); inspecting skipped conflicts does not remove them. On pre-funding admin reassignment, validate the named replacement without advancing rotation. On transition 9→10 remove the resolver; on 10→9 reinsert only if active. On suspension remove if present, retain funded count; on funded completion decrement even if suspended. Every eligible address occurs exactly once; every inactive or full address occurs zero times; next/prev links are reciprocal and traversal closes at cursor. Selection examines min(3, eligible count) distinct entries, no unbounded scans. No registry-wide loop in a mutation. Keep registry length/eligible count and cursor consistent; verify list implementation with invariants and gas tests. Unfunded assignments reserve no capacity; funding rechecks eligibility and can fail if capacity changed. Safe can reassign only before funding when current resolver is unavailable (inactive) or full; off-chain unavailability while still active requires Safe suspension (even if the reason is temporary; no reinstatement in MVP1). Replacement is visible and acceptance cleared. Existing funded assignments survive suspension. Deterministic rotation is not random, Sybil-resistant or proof of independent beneficial ownership: colluding wallets may share control, and clients can influence the queue by creating/cancelling projects. Safe must screen resolver identities and conflicts operationally; display assigned resolver before any funds are committed. This is an accepted testnet limitation. Count is exact funded-active projects, never above ten; no decrement for unfunded cancellation.

| Actor | Authority | Explicitly prohibited |
|---|---|---|
| Safe administrator | Add/suspend resolver; eligible pre-funding reassignment; set default treasury for future projects | Moving escrow, changing locked resolver, overriding decision, pause/upgrade |
| Assigned resolver | Resolve its funded project's disputed milestone after window; choose bounded gross award and reason | Other milestones/projects, early decision, independent withdrawal, changing recipients or fees |
| Client/freelancer | Only their specified lifecycle actions and mutual settlement | Unilateral funded refund, self-acceptance, bypassing dispute rules |
| Backend/indexer | Off-chain authentication, evidence access and read model | Escrow authority or custody of admin keys |

UI disclosure: "Each project has one assigned resolver from the approved pool. That resolver makes the final testnet dispute decision within contract limits. The platform cannot override it or replace the resolver after funding. If the resolver is unavailable, disputed funds may remain locked unless both parties agree to cancellation. Testnet only; not audited or production-ready." Display resolver address, provisional/locked status, fee rates and any suspension status. Safe intended 2-of-3 independent signers; temporary solo custody of three separately stored keys is not independent control. Verify deployed Safe threshold and signers, no residual deployer privileges, and no backend custody before deployment. No emergency pause or withdrawal: limits administrator abuse but leaves no unilateral recovery for bugs or lost keys.

## 7. Exit-gate walkthrough and verification plan

Specification-level review below is a design check, not executable contract proof or independent security audit. For every row, test wrong caller, unknown IDs, wrong state and replay unless inapplicable. Assert rejected transactions preserve all state, balances, counters and logs.

| Transition / scenario | Required walkthrough and expected result |
|---|---|
| Creation | Reject zero/conflicting addresses, unsupported token, invalid hashes, 0/11 milestones, zero amounts, budget mismatch, nonfuture deadlines, milestone after project deadline, no eligible resolver; valid 1/10 milestones produce Created and zero liability |
| Acceptance | Wrong freelancer/hash/resolver/version fails; Created -> Accepted only once per assignment version; stale expected resolver/version and A→B→A reassignment replay fail |
| Reassignment | Safe only, eligible replacement, current inactive/full, unfunded only; Accepted -> Created; no capacity or balance change; old acceptance cannot fund; stale Safe transaction cannot affect a later assignment |
| Rejection / unfunded cancellation | Correct actors only; all milestones final Cancelled, no transfers or capacity decrement; later accept/fund fails |
| Funding | Only Accepted client; resolver active/distinct/count < 10; exact receipt; count 9 -> 10 succeeds, 10 fails; failed allowance/transfer/receipt rolls back; stale expected assignment version or second funding fails |
| Submission | Only freelancer; Pending/RevisionRequested; nonzero hash; late Pending succeeds before dispute; dispute-first blocks submission; latest timestamp resets review; initial timestamp retained |
| Revision | Client only, Submitted; rounds 0 -> 1 -> 2; third request fails; resubmission required before approval |
| Approval | Client only, Submitted; full isolated balance; atomic net/fee distribution; Paid terminal; repeat or disputed approval fails; approval of v1 cannot settle v3 resubmission |
| Pending dispute | Client only; one second before deadline+7d fails, equality succeeds; submission-first changes eligibility and stale dispute calldata reverts |
| Submitted dispute | Client may dispute immediately; freelancer one second before latest submission+10d fails, equality succeeds |
| Revision dispute | Either party may open; unrelated caller fails; duplicate dispute fails |
| Resolution | Locked resolver only, even if suspended; before 3d fails, equality succeeds; gross 0 and M-r valid, M-r+1 fails; reason required; other milestone unchanged; repeat fails |
| Proposal | Either party; exact sorted coverage of all unsettled milestones including disputed; missing/duplicate/settled ID, stale version or award > M fails; second live proposal fails |
| Accept proposal | Counterparty only; correct ID; before expiry; unchanged snapshots; changed milestone or replaced proposal fails; all covered settled atomically; prior Paid/Resolved unchanged |
| Reject / withdraw | Counterparty/proposer respectively; wrong actor/ID/expired fails; no transfer; new proposal permitted |
| Expiry / staleness | At expiry acceptance fails; version change invalidates even if state later returns to same value; new proposal gets distinct ID; no timer payment |
| Completion | Last terminal milestone only; E=0; count decreases once; no later mutations; ordinary/dispute/cancellation routes tested |
| Registry | Safe only; duplicate/zero/escrow address fails; suspended/full/conflicting skipped; rotation deterministic; list membership and cursor invariants hold; registry can exceed 64 entries; suspension does not alter funded authority |
| Treasury configuration | Safe only; reject zero/escrow address; existing projects retain treasury and terms hash; stale expectedTreasury fails; new projects snapshot updated treasury; no transfer or liability change |
| Isolation and transfer failures | Multiple projects in each supported token; settlement cannot exceed own E or use the other token; wrong-token allowance cannot fund project; unsolicited supported or unsupported tokens do not increase E; artificially induced deficit in one token blocks its funding/settlement but not the healthy token or unrelated nonfinancial operations; exact outgoing delta verified; fail each recipient transfer in turn and assert full rollback; malicious callback cannot reenter any mutation |
| Deployment and token immutability | Both expected decimals and distinct deployed tokens required; zero, duplicate, no-code, wrong/missing-decimal inputs fail; no add/remove/set/change-token ABI; selected token in project hash, events and getter remains immutable through every transition; resolver capacity combined across tokens |
| Unit and UI precision | Test 18 and 6 decimals, smallest-unit rounding, maximum accepted precision, excess fractional-digit rejection, token-address-specific balance/allowance lookup, and separate dashboard totals; unsupported-token lookups must not cause asset confusion |
| Rounding | Smallest-unit values, zero fee, full refund, maximum award, large uint256-safe calculations; each distribution sums to M |
| Read/event consistency | Unknown IDs revert; event amounts, IDs, timestamps, versions and recipients match state and token deltas; no logs on revert |

### 7.1 Specification-level safety argument

Base case: creation allocates no funds and all milestones Pending. Only successful funding changes F from zero to B, and Accepted is no longer reachable after funding. Inductive step: only approveAndPay, resolveDispute and acceptCancellation reduce E; each requires a nonterminal eligible milestone, isolated balance and authorized caller. Each consumes its entire M once and marks a terminal state before external calls. Terminal states have no outgoing settlement transition. Cancellation snapshots and proposal IDs prevent stale or replaced acceptance; all covered milestones are checked before effects. Each distribution sums to M, preserving F = E + N + C + P + R and the liability L[T] for its immutable token; the other token's balances/liability are unchanged. Reentrancy guard prevents callback interleaving; failed transfer reverts the transaction. Completion requires all final and E=0 and occurs once, so capacity decrement cannot repeat. No other interface can move escrow. Treasury updates affect only future projects and never alter existing recipients. This argument assumes correct implementation, standard compatible token behavior, valid deployment configuration and atomic EVM execution. It does not establish liveness, resolver fairness or absence of implementation bugs.

### 7.2 Required implementation tests (next phase)

Unit tests for every walkthrough; fuzz amounts, award bounds, timestamp boundaries and role/state combinations; invariant handler across multiple projects and arbitrary valid/invalid action sequences checking conservation per project and per token, independent liability coverage, terminal monotonicity, exact capacity counts across both tokens, immutable terms/token and locked resolver. Exercise all lifecycle and settlement functions for both tokens, interleaved same-token and cross-token projects, invalid-token selection, exact receipt/delta checks, failing transfers at every recipient position, fee-on-transfer funding and reentrant token callbacks. Verify fixed supply and transfer compatibility of the deployed test-token designs, no post-deployment mint or privileged transfer restrictions in mUSDC, constructor checks, and wrong-asset approval/funding. Test the canonical terms hash differs when only token address changes. Verify canonical hash vectors in Solidity and TypeScript. Test constant-bounded eligible-list selection, list updates and ten-milestone cancellation gas. No claim that these contract tests have run: no Solidity implementation exists yet.

## 8. Phase 5 design exit gate

| Deliverable | Status |
|---|---|
| Contract interface specification | Complete, Sections 1–4 |
| Project/milestone/dispute and cancellation diagrams | Complete, Section 5 |
| Fund accounting model and transfer trade-offs | Complete, Section 2 |
| Event and custom-error catalogue | Complete, Sections 3–4 |
| Resolver permission model and trust disclosure | Complete, Section 6 |
| Transition walkthrough and safety argument | Complete at design level, Section 7 |

Project owner reviewed Draft 0.3 and authorized final MVP recommendations on 31 December 2026. Version 1.0 incorporated final corrections under DEC-032–037; Version 1.1 applies the owner's subsequent request to support CAPMAN and self-deployed mock USDC (DEC-038). The amendment reconciles token selection, immutable project terms, per-token accounting, errors/events, architecture, requirements and deployment checks with Product Rules 1.5 and Requirements 1.5; no lifecycle or fee changes. No independent external audit or implementation proof is claimed. This design review is complete subject to normal pull-request merge; corrections discovered during implementation must update the spec and decision log, not silently change product rules.

- [x] Document all project, milestone, dispute, proposal and registry transitions with authorized roles, guards, effects and finality.
- [x] Walk through permitted and forbidden transitions, assess replay/races and accounting, identify residual trust and liveness risks.
- [x] Resolve remaining Phase 5 technical choices and record them in the decision log; provide a canonical terms reference vector.
- [x] Specify event/error catalogues, read API, required unit/fuzz/invariant tests and deployment blockers.
- [ ] Merge dual-token amendment PR after required CI checks pass (repository gate, not a design decision).

Specification-level arithmetic/role sanity check: 84 representative integer distribution cases (including zero awards, threshold-sized amounts and uint256 maximum) and 1,050 milestone role/state/action/boundary/version combinations were evaluated in a small reference model; no failed assertions. For this dual-token amendment, an additional 112 representative integer fee/distribution cases across 6- and 18-decimal fixtures passed, the original terms hash was reproduced and the alternate-token hash computed, and a small reference-liability check demonstrated independent accounting and deficit isolation. These models check their own predicates/arithmetic, not Solidity code or all possible sequences. The inductive accounting argument is in Section 7.1. The owner reviewed the earlier draft; final diagram rendering has not been visually verified in this pass.

### Not part of Phase 5 completion

Implementation, pinned OpenZeppelin dependency, real Solidity/TypeScript hash-vector tests, unit/fuzz/invariant suites, independent security review, gas measurements, verified Base Sepolia deployments/decimals/behavior of CAPMAN and mUSDC, Safe deployment and real role addresses, backend evidence manifest/auth/access/retention, indexer confirmations and frontend integration belong to subsequent phases. None is assumed done. Earlier phases' separate interview, architecture/UI review and deployment tasks are not closed by this specification. Mainnet, upgrade, recovery, automatic payout and real funds remain out of scope.

### Reconciliation history

Draft 0.3 restored future-project treasury configuration and removed the erroneous global resolver cap. Version 1.0 approves bounded rotation, proposal IDs/expiry, off-chain dispute evidence, canonical text encoding, fixed token/admin/fees and explicit interfaces; adds expected assignment and milestone versions, the treasury equality guard, exact outgoing balance checks and an exact reference vector. No extra fee, automatic release or new privileged withdrawal path is introduced. Architecture administrator custody was corrected in Section 3, not Section 4. Version 1.1 changes the constructor, createProject, configuration event and token/liability views, but keeps canonical schema 1 (token already committed), one-token-per-project lifecycle and all settlement functions. This dual-token addition is design-only; no Solidity or deployment changes yet.
