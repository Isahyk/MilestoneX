# MilestoneX – Release Checklist

This checklist must be reviewed before every MVP1 release.

## 1. Smart Contracts
- [ ] Contracts compile successfully.
- [ ] All unit and integration tests pass.
- [ ] Access control is verified.
- [ ] Reentrancy protection is implemented where required.
- [ ] Fee calculations are tested.
- [ ] No double payments or unauthorised withdrawals are possible.
- [ ] Dispute and cancellation workflows are tested.

## 2. Token Integration
- [ ] CAPMAN contract address is verified.
- [ ] Token decimals are confirmed.
- [ ] Token transfer behaviour is verified.
- [ ] Allowance and approval flows work correctly.

## 3. Frontend
- [ ] Wallet connection works.
- [ ] Base Sepolia network detection works.
- [ ] All project and milestone workflows function correctly.
- [ ] Transaction success and failure messages work.
- [ ] Users can view their project and payment statuses.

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

## 6. Deployment
- [ ] Correct network selected.
- [ ] Environment variables configured.
- [ ] Deployment completed successfully.
- [ ] Contract addresses documented.
- [ ] Frontend connected to the correct contracts.

## 7. Final Approval
- [ ] Release notes prepared.
- [ ] Known limitations documented.
- [ ] Final testing completed.
- [ ] Release approved.

**Important:** A testnet release does not mean the application is safe for real funds or mainnet use.