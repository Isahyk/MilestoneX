# MilestoneX – Decision Log

This document records important product and technical decisions made during MilestoneX development.

## Decision Records

### DEC-001: Development Network
- **Decision:** Base Sepolia.
- **Reason:** Provides an Ethereum-compatible test environment for MVP1.
- **Status:** Approved.

### DEC-002: Payment Token
- **Decision:** Use the existing CAPMAN ERC-20 token.
- **Reason:** Reuse the token already created for the CapMan staking application.
- **Status:** Approved.
- **Pending:** Verify contract address, decimals and token behaviour.

### DEC-003: Smart Contract Development Framework
- **Decision:** Foundry.
- **Reason:** Solidity compilation, automated testing and deployment support.
- **Status:** Approved.

### DEC-004: Project Participants
- **Decision:** One client and one freelancer per project.
- **Reason:** Keep MVP1 simple and reduce contract complexity.
- **Status:** Approved.

### DEC-005: Dispute Resolution
- **Decision:** One authorised resolver per project.
- **Reason:** Keep dispute handling straightforward in MVP1.
- **Status:** Approved.

### DEC-006: Platform Fee
- **Decision:** 2% of the freelancer's gross milestone award.
- **Recipient:** MilestoneX treasury.
- **Status:** Approved for MVP1.

### DEC-007: Resolver Fee
- **Decision:** 1% of the full disputed milestone amount.
- **Recipient:** Authorised resolver.
- **Status:** Approved for MVP1.

### DEC-008: Milestone Settlement
- **Decision:** Milestones are settled individually.
- **Reason:** Allow completed milestones to be paid without waiting for the entire project.
- **Status:** Approved.

### DEC-009: Project Scope
- **Decision:** MVP1 is testnet-only on Base Sepolia.
- **Reason:** Validate functionality and security before considering mainnet deployment.
- **Status:** Approved.

## Future Decisions

Decisions about frontend architecture, backend technology, indexing, storage and deployment infrastructure will be recorded as those areas are finalised.