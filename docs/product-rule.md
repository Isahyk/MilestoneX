# MilestoneX MVP1 Product Rules

**Step 0.2 · Draft 1.5 · 31 December 2026**  
**Status:** Draft 1.5 — dual-token support aligned with contract specification v1.1; prior product safeguards retained

## 1. Scope

MilestoneX MVP1 is a testnet milestone-based escrow application operating exclusively on Base Sepolia. Payments use one of two explicitly approved test tokens per project: CAPMAN (CMT, 18 decimals expected) or self-deployed MilestoneX Mock USDC (mUSDC, 6 decimals). Neither token has real-money value; mUSDC is not official Circle USDC or dollar-backed. MilestoneX is not an audited protocol, legal escrow provider or production financial service.

| Setting | MVP1 rule |
|---|---|
| Network | Base Sepolia only |
| Payment tokens | CAPMAN (CMT) and MilestoneX Mock USDC (mUSDC), one immutable token per project |
| Participants | One client and one freelancer per project |
| Dispute resolver | One authorised resolver per project |
| Platform fee | 2% of freelancer gross award |
| Resolver fee | 1% of full disputed milestone amount |
| Milestones | 1–10 per project |
| Revision rounds | Maximum 2 per milestone |
| Client review period | 3 days |
| Additional response period | 7 days |
| Dispute evidence window | 3 days |
| Automatic payment or refund | Not supported |
| Mainnet | Out of scope |

## 2. Roles and Permissions

| Role | May | May not |
|---|---|---|
| Client | Create and fund projects, request revisions, approve milestones, open disputes and agree to cancellation | Withdraw escrow independently |
| Freelancer | Accept or reject projects, submit work, open disputes and agree to cancellation | Release payment to themselves |
| Resolver | Resolve eligible disputed milestones | Withdraw funds independently, resolve unrelated milestones or resolve their own projects |

Roles belong to each project. One wallet may be a client in one project and a freelancer in another.

The client, freelancer and resolver must be three different addresses.

No administrator may arbitrarily withdraw or move escrow funds. MVP1 has no pause function or administrative override for dispute outcomes.

## 3. Project Creation and Acceptance

1. The client creates the project on-chain and specifies the freelancer address. The contract selects an eligible resolver from the platform-controlled approved registry in rotation at project creation and obtains the treasury address from platform-controlled configuration; the client cannot choose or override either address.
2. Each project must have a title, description, project deadline and between 1 and 10 milestones.
3. Each milestone must have a title, deliverable, acceptance criteria, amount and deadline.
4. Every milestone amount must be greater than zero.
5. The project budget must equal the sum of all milestone amounts.
6. The project deadline and every milestone deadline must be valid future timestamps when the project is created. Every milestone deadline must be on or before the project deadline. The project deadline is the overall agreed target; milestone deadlines control milestone-level lateness and dispute eligibility. Neither deadline automatically releases funds, cancels work or changes a milestone state.
7. Client, freelancer and resolver addresses must be different.
8. At creation, the client selects exactly one of the two configured ERC-20 test-token addresses. The project records that token address, provisional resolver assignment, treasury address, platform fee rate and resolver fee rate. The token address, treasury address and fee rates are immutable from creation; the resolver assignment is provisional and may be changed only by the platform before funding under the reassignment rule below.
9. The freelancer must accept or reject the project on-chain.
10. The client cannot fund the project until the freelancer accepts.

A suspended resolver receives no new assignments but can still resolve disputes on projects already funded and assigned to them.

The platform maintains a registry of approved resolvers and may add or suspend resolver eligibility. MVP1 should begin with a target pool of three approved resolvers; this is an operational starting target, not a protocol-wide maximum. The contract assigns one eligible resolver from the approved registry in rotation when the project is created. The client cannot select or override the resolver. An authorized platform administrator may reassign the resolver before funding.

The assigned resolver and applicable fees must be visible to both parties before the freelancer accepts. The resolver must be different from the client and freelancer. Each resolver may have no more than 10 funded active projects at a time. An unfunded project does not consume resolver capacity. The resolver's funded-active count increases exactly once when the project is successfully funded and decreases exactly once when the funded project first becomes Completed or Cancelled. Rejected or otherwise cancelled unfunded projects do not affect the count. Duplicate state transitions must never cause a second decrement.

The resolver assigned at project creation is provisional until funding. If that resolver becomes unavailable or reaches capacity before funding, only an authorized platform administrator may reassign the project to another approved eligible resolver. Any reassignment must be recorded on-chain and visible to both parties. Reassignment returns the project to Created and clears the freelancer's prior acceptance; the project cannot be funded until the freelancer accepts again. The resolver assignment becomes immutable once funding succeeds. Funding must revert if the assigned resolver is inactive, conflicts with a participant, or already has 10 funded active projects. The platform must not bypass the capacity check.

All other project terms, fee rates, token address and treasury address are immutable after creation. The resolver address may change only under the pre-funding reassignment rule above.

To change terms or payment token before funding, the project must be cancelled and recreated and accepted again. The token remains immutable for the entire project; every milestone, fee, refund and settlement uses that token. The client cannot use an unapproved address, mix tokens, switch payment tokens, or fund via ETH. The two token addresses are fixed in the escrow constructor; no administrator may add, remove or replace them. Additional work requires a new project.

## 4. Funding

1. Only the client may fund the project.
2. Funding is permitted only after freelancer acceptance.
3. The client must approve the required allowance of the project's selected token.
4. The client must fund the entire project budget in one transaction.
5. Partial and excess funding are not supported.
6. The contract must pull only the selected token using its stored address; approval for the other token does not authorize funding.
7. The contract must verify that the exact required amount was received.
8. Funding can happen only once.
9. Work may begin only after funding is confirmed on-chain.

A failed funding transaction must not mark the project as funded.

## 5. Milestone Workflow

| Current state | Permitted next states |
|---|---|
| Pending | Submitted, Disputed, Cancelled |
| Submitted | Paid, Revision Requested, Disputed, Cancelled |
| Revision Requested | Submitted, Disputed, Cancelled |
| Disputed | Resolved, Cancelled |
| Paid | None — final |
| Resolved | None — final |
| Cancelled | None — final |

Rules:

- Only the freelancer may submit milestone work.
- A submission must contain a work description and evidence reference.
- Only the client may approve work or request revisions.
- Approval and payment happen in the same transaction.
- A disputed milestone cannot be paid through ordinary approval.
- Milestones may be submitted and settled in any order.
- A milestone can be settled only once.
- Paid, Resolved and Cancelled milestones are final.
- A paid or resolved milestone cannot be reversed or modified by later cancellation.

## 6. Revisions

1. A revision request must explain what is missing or incorrect against the agreed acceptance criteria.
2. Revision requests are recorded on-chain.
3. A maximum of two revision rounds is allowed per milestone.
4. After two revision rounds, the client may approve or dispute the milestone but cannot request another revision.
5. New features or additional scope are not revisions.

## 7. Inactivity and Review Periods

Inactivity does not automatically release, refund or transfer escrow funds. It only makes a dispute eligible under the following rules.

| Situation | When a dispute may be opened |
|---|---|
| No work submitted by milestone deadline | Client may dispute 7 days after the deadline |
| Submitted work not reviewed | Freelancer may dispute 10 days after submission |

For an unreviewed submission, the 10-day period consists of the 3-day client review period plus the additional 7-day response period.

The platform should send reminders when relevant deadlines or review periods pass.

A missed milestone deadline does not automatically change a milestone's state or prevent later submission. While a funded milestone remains Pending and no dispute has been opened, the freelancer may still submit work after its deadline. The submission must record its timestamp and be visibly marked late when submitted after the milestone deadline. Once the client opens a deadline-based dispute, the milestone is Disputed and further submission is blocked; the resolver then considers the evidence. If a late submission is made before a dispute transaction is confirmed, the milestone becomes Submitted and the client may review or dispute the submitted work under the normal rules. Transaction order on-chain determines which action succeeds.

The project deadline does not independently block submissions or create a project-wide dispute. It is an overall schedule boundary validated against all milestone deadlines; enforcement and remedies remain milestone-specific.

## 8. Disputes and Resolution

1. A dispute applies to one milestone only.
2. Other eligible milestones continue normally.
3. The client may dispute a Submitted milestone when they believe the agreed requirements have not been met.
4. A freelancer disputing a Submitted milestone because it remains unreviewed must wait until 10 days have passed since submission. The freelancer cannot open this inactivity-based dispute earlier.
5. Either party may dispute a Revision Requested milestone.
6. A Pending milestone may be disputed by the client only after the eligibility period in Section 7.
7. Both parties have three days from dispute opening to submit evidence.
8. Evidence may include deliverables, revision history, communication records and proof of missed deadlines.
9. The resolver may decide only after the evidence window closes.
10. The resolver must record a reason for the decision.
11. The resolver's decision is final within MVP1.

### 8.1 Dispute allocation

The resolver determines the freelancer's gross award from the amount remaining after the resolver fee.

The calculation is:

1. Disputed milestone amount = full milestone amount.
2. Resolver fee = 1% of the full disputed milestone amount.
3. Amount remaining = disputed milestone amount minus resolver fee.
4. Freelancer gross award = amount chosen by the resolver, between zero and the remaining amount.
5. Client refund = amount remaining minus freelancer gross award.
6. Platform fee = 2% of the freelancer gross award.
7. Freelancer net payment = freelancer gross award minus platform fee.

The recipients are:

- Resolver receives the resolver fee.
- Treasury receives the platform fee.
- Freelancer receives the freelancer net payment.
- Client receives the remaining refund.

The resolver fee is deducted before the dispute allocation, even when the freelancer receives no award.

Both fees are calculated using integer arithmetic in the project's selected token's smallest unit, with fractions rounded down. Total distributions must never exceed the disputed milestone's escrow balance.

The resolver fee applies only to dispute resolution. It does not apply to ordinary milestone approval or mutual cancellation.

Only the resolver address recorded for the project may resolve its disputes. The resolver cannot be the client or freelancer of that project.

The resolver cannot independently withdraw funds or settle unrelated milestones.

If the resolver is unavailable, disputed funds remain locked until the resolver becomes available or the parties reach an accepted mutual cancellation agreement.

## 9. Cancellation and Refunds

### 9.1 Before funding

Either the client or freelancer may cancel an unfunded project independently. If the freelancer rejects the project invitation, the project immediately enters the permanent Cancelled state.

- The project becomes permanently Cancelled.
- No escrow funds are transferred because the project has not been funded.
- No further acceptance, funding or milestone activity is allowed.

### 9.2 After funding

A funded project may end through mutual agreement.

1. Either party may propose a cancellation.
2. The proposal must specify the freelancer's gross award for every unsettled milestone.
3. The other participant must accept or reject the proposal on-chain.
4. The proposer cannot accept their own proposal.
5. Only one active cancellation proposal is allowed per project.
6. The other participant has seven days to respond.
7. The proposer may withdraw the proposal before acceptance.
8. The proposal expires after seven days if it is not accepted.
9. The proposal becomes invalid if an affected milestone changes state.
10. Previously Paid or Resolved milestones are excluded.
11. If the other participant rejects the proposal, the proposal is closed, no funds are distributed and the project remains active. The parties may continue the project or use the dispute process where applicable.
12. The accepted allocations are executed atomically through the cancellation transaction. If any transfer fails, the entire transaction reverts and no milestone or project state is changed.
13. After successful settlement, every previously unsettled milestone included in the proposal becomes Cancelled.

For each unsettled milestone:

- Freelancer gross award is the amount agreed in the proposal.
- Client receives the remaining milestone balance.
- Platform fee is 2% of the freelancer gross award.
- Freelancer receives the gross award minus the platform fee.
- Treasury receives the platform fee.
- No resolver fee applies.

A full refund before work begins is a proposal in which the freelancer's gross award is zero.

If the parties cannot agree, the affected milestones must use the dispute process.

## 10. Project Completion and Final Status

A project is **Completed** when every milestone is in one of these final states:

- Paid
- Resolved
- Cancelled

This rule applies whether the project ends through normal milestone settlement or mutual cancellation after funding.

A project is **Cancelled** when either participant cancels it before funding, or when the freelancer rejects the invitation. Freelancer rejection permanently cancels the project and all its milestones; no escrow funds are transferred.

Once a project is Completed or Cancelled:

- No new submissions are allowed.
- No further milestone payments are allowed.
- No new disputes or cancellation proposals may be opened.
- Previously settled milestones remain unchanged.

A project cannot become final while any milestone remains Pending, Submitted, Revision Requested or Disputed.

## 11. Fees and Accounting

| Fee | Rate | Applied to | Recipient |
|---|---:|---|---|
| Platform fee | 2% | Freelancer gross award | Configured treasury |
| Resolver fee | 1% | Full disputed milestone amount | Resolver address locked at funding |

Fee rules:

1. No fee is charged for project creation or funding.
2. The platform fee applies to ordinary milestone approval, dispute resolution and mutual cancellation.
3. The resolver fee applies only to dispute resolution.
4. The resolver fee is calculated before the disputed amount is allocated.
5. Fee rates, the treasury address and the selected token address are recorded for each project and are immutable after project creation. The resolver address is provisional at creation and locks when funding succeeds; before funding, it may be changed only through the platform-controlled reassignment process.
6. All calculations use the selected token's smallest unit; CMT and mUSDC are not interchangeable accounting units. Display amounts, fees and balances with the correct token label and precision (18 or 6 decimals respectively). Track liability and compare escrow balances separately per token, never as one combined balance.
7. Rounding is always down.
8. Total distributions must not exceed the available milestone escrow balance.
9. Fee calculations and recipient amounts must be visible to users before they sign a settlement transaction.

## 12. Gas

Whoever sends an on-chain transaction pays the gas in Base Sepolia test ETH.

MilestoneX does not reimburse gas.

Evidence uploads and off-chain messages do not require an on-chain transaction.

## 13. Evidence, Access and Privacy

1. Evidence files and communications remain off-chain.
2. The contract stores only the necessary evidence reference or content hash.
3. Personal or confidential information must never be stored directly on-chain.
4. Evidence is kept in a private R2 bucket and accessed through short-lived authorised URLs. Anyone holding a valid URL can use it until it expires.
5. The backend verifies wallet ownership using a signed, single-use message.
6. The backend validates all off-chain input.
7. The contract independently enforces roles, permissions and state transitions.
8. Hiding a user-interface button is not access control.
9. Confirmed on-chain state is authoritative for all financial operations.

## 14. Security and Technical Rules

- Deploy a non-upgradeable escrow contract; no proxy, arbitrary delegatecall, self-destruct or administrative code-replacement path.
- Give privileged resolver-registry and pre-funding reassignment authority only to a Safe 2-of-3 multisig. The intended operating model is three independent signers, each controlling one key. For MVP1 testnet only, one operator may temporarily control three separately stored keys while independent signers are unavailable; this is not independent control and must never be described as such. Three independent signers are mandatory before any mainnet release. The deployer account must not retain privileged access after deployment, and the backend must never custody administrator keys.
- Keep the escrow contract non-upgradeable: no proxy, upgrade mechanism, pause function, emergency withdrawal, rescue of any token (including both configured payment tokens), arbitrary transfer, escrow redirection or dispute-outcome override functions in MVP1.
- Use least-privilege role checks and reject zero addresses, participant conflicts, invalid states, invalid deadlines, out-of-range fees and invalid amounts.
- Use OpenZeppelin SafeERC20 and ReentrancyGuard where appropriate; apply checks-effects-interactions to all token-moving paths.
- Verify exact token receipt and outgoing escrow deltas using the stored project token only, with liability coverage per token. Confirm both deployed tokens have no fee-on-transfer, rebasing or other incompatible behaviour.
- Make every settlement atomic. Update state before external token transfers; any failed transfer must revert the complete transaction and all state changes.
- Bound loops by the 1–10 milestone project limit and prevent duplicate funding, submission, dispute, settlement and resolver-capacity updates.
- Emit auditable events for role/registry changes, resolver assignment and reassignment, funding, submission (including submission time), review, dispute, on-chain evidence references, where submitted, resolution, cancellation and every settlement. Evidence files and uploads remain off-chain; do not imply that uploading a file emits an on-chain event.
- Use the project's token smallest unit for calculations, timestamps in seconds and explicit rounding-down rules.
- Never request or store users' private keys or seed phrases.

## 15. Known Limitations

- Dispute resolution remains centralised within each project: one assigned resolver makes the final MVP1 decision.
- Resolver inactivity or loss of the assigned resolver key can leave disputed funds locked unless the parties agree to mutual cancellation.
- The platform's resolver registry and assignment authority are privileged controls and must be protected; they cannot withdraw or redirect escrow funds.
- Resolver registry management must use restricted administrator access, emit events for approval, suspension and reassignment, and prevent a suspended resolver from receiving new assignments.
- Resolver capacity checks and counter updates must be enforced by the contract, not only by the frontend or backend.
- Resolver replacement after funding is not supported in MVP1; a lost or unavailable resolver key can therefore leave a dispute unresolved.
- Suspending a resolver prevents new assignments but does not silently replace the resolver on already funded projects.
- MVP1 has no administrative override for locked funds.
- Testnet data and deployments may be reset.
- Both CMT and mUSDC are test tokens with no real-money value. No dollar peg, redeemability, price feeds, exchange or currency conversion are provided. Gas still uses Base Sepolia test ETH.
- MVP1 is not an audited production financial service.

## 16. Pre-Deployment Checks

The approved [Contract Specification v1.1](contract-spec.md) and DEC-032–038 operationalize these rules, including the exact version guards, proposal identity and expiry, bounded resolver rotation, evidence cutoff, treasury snapshot checks and isolated liability per token. They do not change the fee rates, roles, permitted settlement paths or testnet scope. Stale wallet actions must be refreshed and explicitly reconfirmed.

Before contract deployment, confirm:

- [ ] CAPMAN and MilestoneX Mock USDC are deployed by the project operator on Base Sepolia before the escrow contract; verify both distinct addresses and code.
- [ ] Both contract addresses and decimals (CMT 18, mUSDC 6) are recorded and validated at escrow deployment.
- [ ] Both tokens have standard ERC-20 transfers with no transfer/burn fees or rebasing; mUSDC is fixed supply, non-upgradeable, and has no privileged mint/freeze/blacklist controls.
- [ ] Testers receive both tokens from the distribution wallet; UI identifies them as testnet-only.
- [ ] Two-address allowlist, unsupported-token rejection, immutable project selection, separate token liabilities, wrong-asset approval, per-token rounding and cross-token isolation are tested.
- [ ] Any token owner, pause or blacklist powers are documented.
- [ ] Treasury address and the approved resolver registry are configured.
- [ ] At least three approved resolvers are available for the initial operating target.
- [ ] Resolver eligibility, participant-conflict checks, reassignment-before-funding and the 10-funded-active-project cap are tested.
- [ ] Only authorized platform administrators can approve or suspend resolvers; these actions emit auditable events and cannot move escrow funds.
- [ ] Suspended resolvers cannot receive new assignments, and existing funded assignments cannot be silently changed.
- [ ] Resolver capacity is enforced on-chain, not solely by the application interface.
- [ ] Resolver counts increment only on successful funding and decrement once on first Completed or Cancelled transition.
- [ ] Fee calculations and rounding are covered by tests.
- [ ] Project completion and cancellation rules are covered by tests.
- [ ] All milestone transitions and role restrictions are covered by tests.
- [ ] Late submission before dispute, dispute-versus-submission transaction ordering, late flags and project/milestone deadline validation are covered by tests.
- [ ] The contract is non-upgradeable and has no pause, escrow withdrawal, token rescue or dispute override path.
- [ ] All privileged roles are assigned to the 2-of-3 Safe; the deployer has no residual privileged role.
- [ ] Safe signer independence, threshold operation, role restrictions and emitted admin events are verified.
- [ ] Stale milestone/assignment versions (including A→B→A), expected treasury and proposal IDs are tested; canonical terms reference vector matches Solidity and viem; per-token liability and exact outgoing balance delta are verified.
- [ ] Reentrancy, exact token receipt, atomic transfer failure, duplicate settlement, fee boundaries and resolver counter invariants are covered by unit, fuzz and invariant tests.

---

**Document owner:** MilestoneX Project  
**Version:** Draft 1.5  
**Date:** 31 December 2026  
**Reconciliation:** Reconciled with Phase 1 Users, Journeys and Requirements Draft 1.5