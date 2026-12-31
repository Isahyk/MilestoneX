# MilestoneX – Release Checklist

This checklist must be reviewed before every MVP1 release.

## 1. Smart Contracts
- [ ] Contracts compile successfully.
- [ ] All unit and integration tests pass.
- [ ] Access control is verified.
- [ ] Resolver registry and privileged resolver-management permissions are verified.
- [ ] Resolver assignment and pre-funding reassignment are platform-only, recorded on-chain and require renewed freelancer acceptance.
- [ ] Resolver assignment cannot be changed after funding.
- [ ] Client, freelancer and resolver addresses are distinct.
- [ ] Each resolver is limited to 10 funded active projects; unfunded projects do not consume capacity.
- [ ] Resolver capacity increments once on successful funding and decrements once on first Completed or Cancelled transition.
- [ ] Funding is blocked for inactive, conflicted or full-capacity resolvers.
- [ ] Freelancer rejection permanently cancels the unfunded project and all its milestones.
- [ ] Fee calculations are tested.
- [ ] No double payments or unauthorised withdrawals are possible.
- [ ] Dispute and cancellation workflows are tested.

## 2. Token Integration
- [ ] CAPMAN and self-deployed MilestoneX Mock USDC are deployed on Base Sepolia before escrow; both distinct addresses, code and decimals (18 / 6) are verified.
- [ ] Mock USDC is fixed supply, minted once to a distribution wallet, with no post-deployment mint, proxy, freeze, blacklist or fee/rebase controls; explicitly labelled test-only and not official USDC.
- [ ] Token transfer behaviour is verified for both contracts; testers can obtain both by distribution transfers.
- [ ] Escrow constructor fixes the approved pair; unsupported tokens are rejected, each project has one immutable selected token committed in terms hash.
- [ ] Allowance and exact full-budget funding use the project's stored token; wrong-token approval cannot fund.
- [ ] Unit/fuzz/invariant tests cover both token precisions, fee rounding, all settlement paths, independent liabilities, cross-token isolation, exact in/out deltas and failed transfers.
- [ ] Resolver capacity is enforced across projects in both tokens combined.

## 3. Frontend
- [ ] Wallet connection works.
- [ ] Base Sepolia network detection works.
- [ ] All project and milestone workflows function correctly.
- [ ] Transaction success and failure messages work.
- [ ] Users can view their project and payment statuses; select CMT or mUSDC at creation, see the locked token before acceptance/funding/settlement, correctly parse 18/6 decimals and see separate balances/totals and labelled history. No real USD/official USDC claim or cross-token aggregation.

## 4. Backend and Storage
- [ ] Wallet signature authentication works.
- [ ] Input validation is implemented.
- [ ] Evidence uploads and retrieval work.
- [ ] Sensitive information is protected.

## 5. Security
- [ ] Critical and high-severity issues are resolved.
- [ ] Contract permissions are verified.
- [ ] No private keys or secrets are exposed.
- [ ] Deployment addresses and configurations are checked.
- [ ] Initial resolver pool is populated with at least three approved resolvers, or the launch decision is explicitly revised.

## 6. Deployment
- [ ] Correct network selected.
- [ ] Environment variables configured.
- [ ] Deployment completed successfully.
- [ ] Both test token addresses, Safe, treasury and single escrow deployment address documented; environment addresses match the immutable on-chain configuration.
- [ ] Frontend connected to the correct contracts.

## 7. Final Approval
- [ ] Release notes prepared.
- [ ] Known limitations documented.
- [ ] Final testing completed.
- [ ] Release approved.

**Important:** A testnet release does not mean the application is safe for real funds or mainnet use.