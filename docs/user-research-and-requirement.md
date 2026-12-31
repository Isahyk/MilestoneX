MilestoneX Phase 1: Users, Journeys and Requirements
MVP1 · Draft 1.5 · 31 December 2026
Reference: Product Rules Draft 1.5
1. Overview
MilestoneX is a milestone-based freelance escrow platform. It allows clients to reserve either CAPMAN (CMT) or MilestoneX Mock USDC (mUSDC) test tokens in an escrow contract and pay freelancers as agreed milestones are completed. Clients choose one token for the entire project. mUSDC is self-deployed, not official Circle USDC, dollar-backed or redeemable.
MVP1 operates exclusively on Base Sepolia. Its test tokens are not intended to represent real-money value.
This document defines the platform's primary users, their needs, critical user journeys, functional and non-functional requirements, and feature priorities.
2. Primary Users
User	Needs	Main concern
Client	Funds released only under agreed conditions	Paying for work that is never delivered
Freelancer	Proof that funds are committed before starting work	Completing work without receiving payment
Dispute Resolver	A transparent and constrained process for reviewing disagreements	Making an unfair decision based on incomplete evidence
A visitor without a connected wallet must also be able to understand the product, its purpose and its testnet-only status.
3. Research and Assumptions
No formal user interviews have been conducted yet. Therefore, the following are assumptions to validate, not established research findings.
Assumption	Question to investigate	Status
Visible escrow makes freelancers more comfortable starting work	What proof of payment security would you need before starting?	Not tested
Clients are willing to fund the full project budget upfront	Would you deposit the entire agreed budget before work begins? Why or why not?	Not tested
Three days is sufficient for reviewing submitted work	How much time do you normally need to review completed work?	Not tested
Two revision rounds are reasonable	How many revision rounds do you typically expect?	Not tested
The proposed 2% platform and 1% resolver fees are acceptable	Are these fees reasonable, and how should they be applied?	Not tested
Users can manage wallets and test tokens	Have you used a Web3 wallet before? Where would you need help?	Not tested
Research plan:
    • Interview at least two or three potential clients or freelancers.
    • Ask about their existing payment and milestone-management experiences.
    • Identify their biggest trust, payment and dispute concerns.
    • Record actual responses separately from assumptions.
    • Update this section when interviews are completed.
4. Critical User Journeys
4.1 Journey overview
Journey	Main actions	Failure conditions
J1 — Discover	Visit landing page, understand the product and testnet status	User misunderstands the product or testnet limitations
J2 — Enter	Connect wallet, switch to Base Sepolia and sign a nonce-based message	Connection rejected, wrong network, expired or reused nonce
J3 — Agree	Client selects project token, creates project and freelancer accepts or rejects	Invalid project details, wrong wallet or rejected invitation
J4 — Fund	Client approves allowance of the project's selected token and funds escrow	Insufficient balance, allowance or failed transaction
J5 — Deliver	Freelancer submits work and client reviews or requests revision	Invalid evidence reference, revision limit reached or no response
J6 — Get paid	Client approves milestone and payment is executed	Failed transfer, incorrect amount or duplicate settlement
J7 — Dispute	Participant opens dispute, parties submit evidence and resolver decides	Invalid dispute, missed evidence window or resolver unavailable
J8 — Cancel	Cancel before funding or propose a mutual split after funding	Proposal rejected, expired, withdrawn or invalidated
4.2 Client journey
The client selects CMT or mUSDC and creates the project using a platform-assigned resolver and the configured treasury, commits the funds and authorizes milestone payments. The client cannot select or override either address. The resolver assignment is provisional before funding and can be changed only by the platform under the documented reassignment rule; reassignment is recorded and requires the freelancer to accept again. The resolver assignment is locked when funding succeeds. The treasury address is copied into the project at creation and remains immutable.
```mermaid
flowchart TD
    A[Visit MilestoneX] --> B[Connect wallet]
    B --> C[Switch to Base Sepolia]
    C --> D[Sign nonce message]
    D --> E[Choose token and define project milestones]
    E --> F[Freelancer reviews invitation]
    F --> G{Accepted?}
    G -->|No| H[Project rejected or cancelled]
    G -->|Yes| I[Approve project token allowance]
    I --> J[Fund full escrow budget]
    J --> K[Review submitted milestone]
    K --> L{Satisfied?}
    L -->|No| M[Request revision]
    M --> K
    L -->|Yes| N[Approve and pay milestone]
    N --> O[Verify transaction]
```
4.3 Freelancer journey
The freelancer reviews the project terms, accepts the invitation, completes the work and receives payment.
```mermaid
flowchart TD
    A[Receive project invitation] --> B[Review scope, milestones, token and fees]
    B --> C{Accept invitation?}
    C -->|No| D[Reject invitation]
    C -->|Yes| E[Wait for escrow funding]
    E --> F{Funding confirmed?}
    F -->|No| G[Wait; do not treat pending as funded]
    G --> F
    F -->|Yes| H[Start milestone work]
    H --> I[Submit work and evidence reference]
    I --> J{Client response}
    J -->|Revision requested| K[Make corrections]
    K --> I
    J -->|Approved| L[Verify payment receipt]
    J -->|Disputed| M[Participate in dispute]
    M --> N[Receive settlement if awarded]
```
4.4 Dispute journey
The client may dispute submitted work when dissatisfied. A freelancer disputing a Submitted milestone because it remains unreviewed must wait until 10 days after submission. The resolver reviews the evidence and applies an outcome permitted by the contract.
```mermaid
flowchart TD
    A[Eligible participant opens dispute] --> B[Milestone becomes Disputed]
    B --> C[Three-day evidence window]
    C --> D[Client and freelancer submit evidence]
    D --> E[Evidence window closes]
    E --> F[Resolver reviews terms and evidence]
    F --> G[Resolver chooses freelancer gross award]
    G --> H[Resolver fee deducted]
    H --> I[Platform fee deducted from freelancer award]
    I --> J[Client and freelancer receive their allocations]
    J --> K[Milestone becomes Resolved]
```
4.5 Dispute Resolver journey
The resolver acts only after the evidence window closes and can settle only the disputed milestone assigned to them.
```mermaid
flowchart TD
    A[Receive dispute notification] --> B[Wait for evidence window to close]
    B --> C[Review project terms and both parties' evidence]
    C --> D[Choose freelancer gross award within permitted limit]
    D --> E[Record resolution reason]
    E --> F[Submit resolution transaction]
    F --> G{Transaction confirmed?}
    G -->|No| H[Show failure; dispute remains unresolved]
    G -->|Yes| I[Resolver fee and platform fee distributed]
    I --> J[Freelancer and client receive allocations]
    J --> K[Milestone becomes Resolved]
```
Journey rules:
    • A pending transaction must never be displayed as a confirmed success.
    • Resolver assignment is controlled by the platform from an approved resolver registry; the client cannot select or change it.
    • A milestone approval and its payment happen in the same transaction.
    • A disputed milestone cannot be paid through ordinary approval.
    • Other eligible milestones can continue while one milestone is disputed.
    • Resolver unavailability does not automatically release escrow funds.
    • The platform may suspend a resolver from receiving new assignments; this does not change resolver assignments on funded projects.
    • A failed on-chain transaction must not change the milestone's confirmed state.
5. User Stories and Acceptance Criteria
For every on-chain action, the contract must enforce the caller's authorization and the current state. The UI must distinguish pending transactions from confirmed transactions. A reverted transaction must leave the relevant state and balances unchanged.
US-01 — Connect wallet and authenticate (P0)
Story: As a user, I want to prove ownership of my wallet so that I can access my off-chain account features.
    • Who: Any wallet holder.
    • Success: Connect wallet, switch to Base Sepolia, sign a single-use nonce-based message and receive an authenticated session.
    • Failures: Connection rejected, signature rejected, wrong network, expired nonce or reused nonce.
    • Authorization: The signature must verify against the connected wallet.
US-02 — Create project (P0)
Story: As a client, I want to define the project and milestones so that both parties understand the agreed work.
    • Who: Any connected wallet, which becomes the client.
    • Success:
    • Project contains 1–10 valid milestones.
    • Total project budget equals the sum of milestone amounts.
    • Client, freelancer and assigned resolver addresses are different.
    • Client selects one payment token from the fixed two-address allowlist (CMT or mUSDC). Selected token address, fee rates, treasury address, provisional resolver assignment and versioned canonical terms hash are recorded; no token change or mixed-token milestones.
    • Platform fee is 2%; resolver fee is 1%.
    • Treasury address, token address and fee rates are immutable after project creation. The resolver is assigned by the contract in rotation at creation and locks when funding succeeds; an authorized administrator may reassign it before funding only. Reassignment returns the project to Created, clears prior acceptance and requires the freelancer to accept again before funding.
      
    • Validation:
        ◦ Every milestone amount must be greater than zero.
        ◦ The project budget must equal the sum of all milestone amounts.
        ◦ The project deadline and every milestone deadline must be future timestamps at creation.
        ◦ Every milestone deadline must be on or before the project deadline.
        ◦ Client, freelancer and resolver addresses must be different.
        ◦ The selected allowed token, treasury and fee rates must be recorded for the project. Use its exact smallest units and reject excess fractional digits (CMT 18 decimals expected, mUSDC 6).
        ◦ The contract assigns an eligible resolver from the approved platform registry in rotation at project creation; the client cannot choose or override the assignment.
        ◦ The assigned resolver must differ from the client and freelancer.
        ◦ An authorized platform administrator may reassign the resolver before funding only; reassignment must be recorded on-chain, returns the project to Created and clears the freelancer's prior acceptance. The project cannot be funded until the freelancer accepts again.
        ◦ Once funded, the resolver assignment is immutable.
    • Failures: Missing information, invalid addresses, zero amounts, invalid deadlines, unsupported token, excessive precision or inconsistent budget.
    • Authorization: Only the creating wallet becomes the client.
US-03 — Accept or reject invitation (P0)
Story: As a freelancer, I want to review the project before accepting the work.
    • Who: The freelancer named in the project.
    • Success: View the exact project terms, milestones, token-denominated budget, payment token, platform-assigned resolver and fees, then accept or reject. Acceptance supplies the expected current resolver address and stored terms hash; both must match the project before acceptance is recorded and funding becomes available. Rejection immediately and permanently changes the project and every milestone to Cancelled; it is not a temporary decline, and no escrow transfer occurs.
    • Failures: Wrong wallet, project already answered, project cancelled or invalid project state. If the platform reassigns the resolver before funding, the previous acceptance is invalidated and the freelancer must accept the updated assignment again.
    • Authorization: Only the named freelancer can accept or reject.
US-04 — Fund escrow (P0)
Story: As a client, I want to fund the full agreed budget so that the freelancer can verify that the funds are reserved.
    • Who: The project client, after freelancer acceptance.
    • Success: Approve the required allowance for the project's stored token and fund exactly the full project budget. The contract records the received amount and marks the project as funded.
    • Validation:
        ◦ Only the stored project token is pulled from the client. An allowance or balance in the other approved token cannot fund this project.
        ◦ The received amount must equal the required budget.
        ◦ Partial and excess funding are not supported.
        ◦ Funding is allowed only once and after acceptance.
    • Failures: Insufficient balance, insufficient allowance, incorrect token, failed transfer, already funded or unaccepted project.
    • Authorization: Only the client can fund the project.
US-05 — Submit milestone work (P0)
Story: As a freelancer, I want to submit my work and evidence so that the client can review it.
    • Who: The project freelancer, on a Pending or Revision Requested milestone.
    • Success: Submit a work description and evidence reference. The milestone becomes Submitted.
    • Validation: The submission must reference the correct project and milestone. A freelancer may submit after the milestone deadline while the funded milestone remains Pending and no dispute has been opened. The on-chain submission timestamp is authoritative, and the interface must visibly mark an initial submission as late when it occurs after the milestone deadline. If an eligible client dispute is confirmed first, submission is blocked; if submission is confirmed first, the milestone becomes Submitted and the client may review or dispute it under the normal rules. Transaction order on-chain decides this race.
    • Failures: Project not funded, empty description, invalid evidence reference, wrong milestone state or failed submission.
    • Authorization: Only the freelancer can submit.
MVP1 note: Manual evidence references are sufficient for P0. A dedicated evidence-upload feature can be delivered in P1.
US-06 — Request revision (P0)
Story: As a client, I want to request corrections against the agreed acceptance criteria.
    • Who: The project client, on a Submitted milestone.
    • Success: Record the revision reason, increment the revision count and move the milestone to Revision Requested.
    • Validation: Maximum two revision rounds per milestone.
    • Failures: Missing reason, revision limit reached, wrong caller or milestone not Submitted.
    • Authorization: Only the client can request revisions.
US-07 — Approve and pay milestone (P0)
Story: As a client, I want to approve a completed milestone and pay the freelancer in one action.
    • Who: The project client, on a Submitted milestone.
    • Success: Review the gross milestone amount, platform fee, net freelancer amount and recipient addresses before signing. The payment is executed and the milestone becomes Paid.
    • Payment calculation:
        ◦ Gross award = milestone amount.
        ◦ Platform fee = 2% of the gross award.
        ◦ Freelancer receives the gross award minus the platform fee.
        ◦ Treasury receives the platform fee.
    • Failures: Already paid, disputed, invalid state, incorrect amount or failed token transfer.
    • Authorization: Only the client can approve and trigger ordinary milestone payment.
US-08 — View transaction history (P0)
Story: As a client or freelancer, I want to verify payments and project transactions.
    • Who: Project participants. Public blockchain transactions remain publicly viewable.
    • Success: Display transaction type, amount, applicable fee, status, timestamp and blockchain explorer link.
    • Failures: Network or indexing delay must show a clear notice and retry option. The UI must not display an unconfirmed transaction as successful.
    • Authorization: Project-specific private or off-chain information is visible only to authorized users.
US-09 — Cancel before funding (P0)
Story: As a client or freelancer, I want to cancel an unfunded project if we decide not to proceed.
    • Who: Either project participant.
    • Success: The project becomes permanently Cancelled. All milestones become Cancelled. No escrow funds are transferred because the project is unfunded. Freelancer rejection also causes this outcome and must be treated as a permanent cancellation, not merely a declined invitation.
    • Failures: Project already funded or already cancelled.
    • Authorization: Either the client or freelancer can cancel independently before funding.
US-10 — Open dispute (P1)
Story: As an eligible participant, I want to dispute a milestone when we cannot agree on its outcome.
    • Who: The client or freelancer, subject to the dispute rules.
    • Success: Record the dispute reason and move the eligible milestone to Disputed.
    • Eligibility:
        ◦ The client may dispute a Submitted milestone when the submitted work does not meet the agreed requirements.
        ◦ A freelancer may dispute a Submitted milestone only when it remains unreviewed for 10 days after submission; the freelancer cannot use this inactivity ground earlier.
        ◦ Either party may dispute a Revision Requested milestone.
        ◦ Only the client may dispute a Pending milestone, and only after 7 days have passed since its deadline with no work submitted.
    • Failures: Dispute opened too early, milestone already settled, already disputed, invalid state or caller not a participant.
    • Authorization: Only the project client or freelancer can open a dispute.
US-11 — Submit dispute evidence (P1)
Story: As a client or freelancer, I want to submit evidence so that the resolver can consider both sides.
    • Who: Either project participant, within three days of dispute opening.
    • Success: Evidence references are stored off-chain and linked to the relevant project and milestone.
    • Failures: Evidence window closed, invalid reference, unsupported file or caller not a participant.
    • Authorization: Only the client and freelancer can submit evidence for their dispute.
US-12 — Resolve dispute (P1)
Story: As the resolver, I want to settle a disputed milestone within the limits of the agreed rules.
    • Who: The resolver address recorded for the project, after the evidence window closes.
    • Success: The resolver records a reason and the freelancer's gross award, which may range from zero to the remaining amount after the resolver fee.
    • Payment calculation:
        1. Resolver fee = 1% of the full disputed milestone amount.
        2. Deduct the resolver fee before allocating the remaining amount.
        3. The resolver specifies the freelancer's gross award from the remaining amount.
        4. The client receives the balance remaining after that award.
        5. Platform fee = 2% of the freelancer's gross award.
        6. The freelancer receives their gross award minus the platform fee.
        7. Treasury receives the platform fee, and the resolver receives the resolver fee.
    • Validation: Fees use integer arithmetic in the project's token smallest unit, with rounding down. The allocation must never exceed the disputed milestone balance.
    • Failures: Too early, not disputed, award exceeds the available remainder, invalid reason or wrong wallet.
    • Authorization: Only the configured resolver can resolve the dispute. The resolver cannot be the client or freelancer of that project.
    • Restrictions: Resolver authority cannot be used to withdraw funds independently or settle unrelated milestones.
The resolver fee applies even when the freelancer receives no award. No resolver fee applies to ordinary milestone approval.
US-13 — Cancel after funding by mutual agreement (P1)
Story: As a client or freelancer, I want to end a funded project through an agreed distribution of unsettled funds.
    • Who: Either project participant can propose; the other participant must accept.
    • Success:
    • Either participant can propose a cancellation split.
    • The other participant must accept within seven days.
    • The proposal specifies the freelancer's gross award for every unsettled milestone.
    • The proposer can withdraw before acceptance.
    • An expired or invalidated proposal cannot be accepted.
    • Previously Paid or Resolved milestones remain unchanged.
    • A 2% platform fee is deducted from each freelancer gross award.
    • No resolver fee applies.
    • Every unsettled milestone becomes Cancelled after successful settlement.
    • The project becomes Completed when all milestones are Paid, Resolved or Cancelled.
    • 
    • Rules:
        ◦ Only one active cancellation proposal is allowed per project.
        ◦ The proposal must define the freelancer's award for every unsettled milestone.
        ◦ The other party has seven days to accept or reject.
        ◦ The proposer can withdraw the proposal before acceptance.
        ◦ The proposal expires after seven days.
        ◦ A proposal becomes invalid if an affected milestone changes state.
        ◦ The proposer cannot accept their own proposal.
        ◦ Previously Paid or Resolved milestones are not included.
        ◦ The 2% platform fee applies to each freelancer gross award.
        ◦ The resolver fee does not apply to mutual cancellation.
    • Failures: Another active proposal, expired proposal, invalidated milestone state, proposer attempting to accept or unauthorized caller.
    • Authorization: Only the other participant can accept the proposal.
US-14 — Notifications (P1)
Story: As a participant, I want to receive notifications when an action requires my attention.
    • Who: Authenticated project participants.
    • Success: Notifications for invitations, acceptance, funding, submissions, revisions, payments, disputes, evidence deadlines, cancellation proposals and approaching time limits.
    • Failures: Delayed or duplicated blockchain events must not create duplicate notifications.
    • Authorization: Users receive only notifications relevant to their own projects.
US-15 — Receive payment or refund (P0/P1)
Story: As a client or freelancer, I want to receive my allocated funds after an authorized settlement so that the agreed financial outcome is completed.
    • Who: The client, freelancer, treasury or resolver, depending on the settlement.
    • Success: The contract transfers the correct amounts in the selected project's token directly to the appropriate recipients as part of the settlement transaction.
    • Validation:
        ◦ Ordinary approval pays the freelancer and treasury.
        ◦ Dispute resolution pays the freelancer, client, treasury and resolver according to the calculated outcome.
        ◦ Mutual cancellation pays the client and freelancer according to their accepted allocations.
        ◦ A client refund must use the agreed allocation, not an arbitrary withdrawal.
    • Failures: Incorrect recipient, insufficient escrow balance or failed token transfer. The entire transaction must revert without partially completing the settlement.
    • Authorization: Transfers can only occur through the relevant authorized contract operation.
    • MVP1 payment design: Direct transfers are used. There is no separate freelancer withdrawal or claim function.
6. Functional Requirements
Area	The system shall	Stories
Access	Connect wallets, check the network and verify nonce-based signatures	US-01
Projects	Create, accept, reject, cancel, list and view projects	US-02, 03, 09
Escrow	Accept only the selected allowed token, validate funding and account for the full project budget with per-token liabilities	US-04
Milestones	Submit, revise, approve and pay milestones	US-05, 06, 07
Records	Show transaction history and confirmed project activity	US-08
Disputes	Open disputes, collect evidence and allow authorized resolution	US-10, 11, 12
Cancellation	Propose, withdraw, accept, reject and execute mutual cancellation	US-13
Payments	Calculate fees and distribute funds to the correct recipients	US-07, 12, 13, 15
Notifications	Notify users about relevant project events and deadlines	US-14
Project completion	Mark a funded project Completed when every milestone is Paid, Resolved or Cancelled. Mark an unfunded cancelled project Cancelled independently of milestone states. Prevent further activity on final projects.	US-09, US-13

6.1 Project lifecycle requirements
    • A project must be created before it can be accepted or funded.
    • The freelancer must accept before the client can fund.
    • If the freelancer rejects the invitation, the project and all its milestones must immediately and permanently become Cancelled; no funding or escrow transfer is permitted.
    • Funding must cover the exact full project budget.
    • Project terms cannot be changed after creation, except that the platform may reassign the resolver before funding under the controlled reassignment rule in US-02; the freelancer must accept the updated assignment, and no resolver change is permitted after funding.
    • A funded project can become Completed only when every milestone is Paid, Resolved or Cancelled.
    • An unfunded project can become Cancelled independently of its milestone states and has no escrow balance.
    • A funded project can be cancelled through the agreed mutual cancellation process.
    • Already Paid or Resolved milestones must not be altered by later cancellation.
6.2 Milestone lifecycle requirements
The contract must enforce these permitted transitions:
    • Pending → Submitted, Disputed or Cancelled.
    • Submitted → Paid, Revision Requested, Disputed or Cancelled.
    • Revision Requested → Submitted, Disputed or Cancelled.
    • Disputed → Resolved or Cancelled.
    • Paid, Resolved and Cancelled are final states.
No unauthorized or duplicate transition may be allowed.
6.3 Payment and fee requirements
    • All project payments, fees and refunds use the immutable selected token (CMT or mUSDC). No swaps, native ETH settlement, mixed currencies or USD price conversion.
    • The platform fee is 2% of the freelancer's gross award.
    • The resolver fee is 1% of the full disputed milestone amount. The contract assigns each project an eligible resolver from the approved platform registry in rotation at creation; the client cannot select or override the assignment. MVP1 targets an initial pool of three approved resolvers, with no hard-coded global maximum. Each resolver may have at most 10 funded active projects. Unfunded projects do not consume capacity. Increment the resolver's count exactly once on successful project funding and decrement exactly once when the funded project first becomes Completed or Cancelled. Funding must fail if the assigned resolver is inactive, conflicts with a project participant or already has 10 funded active projects. Before funding, an authorized platform administrator may reassign a resolver; the reassignment must be recorded on-chain, returns the project to Created and clears prior acceptance. The project cannot be funded until the freelancer accepts again. The resolver locks at funding.
    • The resolver fee is deducted before the disputed amount is allocated.
    • The resolver fee does not apply to ordinary milestone approval or mutual cancellation.
    • Fee rates, treasury address and token address are recorded for each project and are immutable after project creation. The resolver address locks when funding succeeds; before funding it may change only through the controlled reassignment process.
    • All calculations use the selected token's smallest unit and must handle rounding consistently. Persist raw integer amounts with token address; never add CMT to mUSDC totals.
    • No settlement may distribute more than the milestone's available escrow balance.
7. Non-Functional Requirements
Security
    • The contract must enforce role permissions and valid state transitions.
    • Privileged resolver-registry and pre-funding reassignment functions must be controlled by a Safe 2-of-3 multisig. The intended operating model is three independent signers, each controlling one key. For MVP1 testnet only, while independent signers are unavailable, one operator may temporarily control three separately stored keys; this is explicitly not independent control and must never be represented as such. Three independent signers are mandatory before any mainnet release.
    • The escrow contract must be non-upgradeable and must not include a proxy, pause function, emergency escrow withdrawal, token rescue, arbitrary transfer or dispute-outcome override.
    • Store a versioned canonical terms hash on-chain for each project; keep the full human-readable agreement off-chain. The freelancer must accept the stored hash and expected current resolver address.
    • Maintain milestone version counters and reject cancellation acceptance if any covered milestone's state or version differs from the proposal snapshot.
    • Follow Contract Specification v1.1 and DEC-032–038: equality-check expected treasury at creation, assignment versions for acceptance/funding/reassignment and milestone versions for single-milestone actions and cancellation creation. Use unique proposal IDs; refresh and explicitly reconfirm stale transactions rather than silently retry. Show the assigned resolver, fees, overdue dates and the testnet trust limitations before funding.
    • No private keys or seed phrases must ever be requested or stored.
    • Contract functions must protect against reentrancy and duplicate settlement.
    • Only the platform-assigned resolver recorded for the funded project may settle disputes. Resolver assignments come from an approved platform registry; clients cannot choose or override them. Each resolver may have no more than 10 funded active projects. Unfunded projects do not consume capacity. Increment the count once on successful funding and decrement it once on the first transition to Completed or Cancelled. Reassignment is permitted only by the platform before funding, must be recorded, and requires renewed freelancer acceptance. The assignment is immutable after funding.
    • Administrative functions must not permit arbitrary escrow withdrawals.
    • Token transfers and balance changes must be validated.
Reliability
    • Confirmed blockchain state is the source of truth for financial operations.
    • Pending transactions must not be represented as completed.
    • Failed transactions must not partially change escrow balances or milestone states.
    • Event indexing must support replay without creating duplicate records.
Usability
    • Critical workflows must work on mobile and desktop.
    • Every transaction must show loading, pending, success or failure states.
    • Users must see the correct Base Sepolia network and token before financial actions. Project creation wizard includes a CMT/mUSDC choice, details and invitations show the locked choice, allowance/funding/settlement/cancellation dialogs show that token and amounts, transaction history labels the token, and dashboard totals/balances are grouped or filtered separately by token. No combined total or real USD label. Show mUSDC as a mock/test asset; gas uses Base Sepolia test ETH. The existing Figma prototype should be updated when design resumes to reflect these small UX changes; no new lifecycle screen is required.
    • Important fees and payment allocations must be visible before signing.
Accessibility
    • Forms must have labelled inputs.
    • Critical actions must be keyboard accessible.
    • Status must not be communicated through colour alone.
    • Error messages must explain what went wrong and how to proceed.
Privacy
    • Personal and confidential information must never be stored directly on-chain.
    • Evidence files and communications remain off-chain.
    • Only evidence references or hashes necessary for verification should be stored on-chain.
    • Public blockchain data must not be presented as private.
Maintainability and Testing
    • Contract functions must be covered by unit and integration tests.
    • Critical financial operations must have tests for unauthorized callers, invalid states, failed transfers and duplicate execution.
    • The system must be tested on Base Sepolia before public beta.
    • Contract events must provide enough information for reliable transaction indexing.
    • Financial integrity: Fee calculations, rounding and fund distributions must be accurate. Total distributions must never exceed the available escrow balance. Failed transfers must revert the entire settlement transaction.
    • Resolver registry changes, resolver assignment, pre-funding reassignment, participant-conflict checks, capacity limits and exactly-once capacity accounting must be tested.
8. Prioritized Backlog
Priority	Features
P0 — Must ship	Wallet connection, network validation, nonce authentication, project creation, freelancer acceptance, milestone definition, CMT or mUSDC selection, approval and funding, submission, revision, approval, payment, transaction history, pre-funding cancellation and Base Sepolia deployment
P1 — Before public beta	Dispute workflow, evidence upload, resolver interface, mutual cancellation after funding, notifications, event indexing, responsive UI polish and clear error states
P2 — Later	Reputation, advanced analytics, gas sponsorship, account abstraction, multi-chain support and public marketplace
Important implementation note: Dispute and funded-cancellation states must be accounted for in the initial contract architecture, even if their complete user interfaces are delivered in P1.
9. Exit Gate
Phase 1 is complete only when the following conditions are satisfied:
    • ☑ Primary users identified.
    • ☑ Initial user assumptions documented.
    • ☑ Critical user journeys identified.
    • ☑ User stories drafted.
    • ☑ Initial acceptance criteria documented.
    • ☑ Features prioritized into P0, P1 and P2.
    • ☑ Main success and failure paths documented.
    • ☐ Journey diagrams reviewed and approved.
    • ☑ Payment, fee, resolver, rejection and cancellation requirements reconciled with Product Rules Draft 1.5.
    • ☐ At least two or three potential users interviewed and research findings updated.
    • ☑ Every P0 workflow has a defined success path, failure path and authorization rule.
    • ☑ No unresolved token-policy contradictions remain between this document and Product Rules Draft 1.5; implementation and UI verification remain pending.
Phase 1 completion decision: Pending user interviews and journey-diagram review. Reconciliation, contradiction review and P0 workflow definition are complete.

Document owner: MilestoneX Project
Status: Draft 1.5 — Under review