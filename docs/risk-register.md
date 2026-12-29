# MilestoneX – Risk Register

This document tracks potential risks that could affect the security, reliability and successful delivery of MilestoneX MVP1.

| ID | Risk | Impact | Mitigation | Status |
|---|---|---|---|---|
| R-001 | Smart contract vulnerabilities | Loss or permanent locking of escrow funds | Apply security best practices, comprehensive testing and independent security review before mainnet | Open |
| R-002 | CAPMAN token incompatibility | Failed or incorrect payments | Verify ERC-20 compliance, decimals and transfer behaviour before integration | Open |
| R-003 | Resolver unavailability | Disputed funds may remain locked | Clearly disclose resolver limitations and support mutual settlement | Open |
| R-004 | Incorrect fee calculations | Incorrect distribution of funds | Implement precise fee calculations and automated tests | Open |
| R-005 | Reentrancy attacks | Unauthorised fund withdrawals | Apply reentrancy protection and checks-effects-interactions | Open |
| R-006 | Wallet connection failures | Users cannot interact with the platform | Test wallet connection, network detection and transaction handling | Open |
| R-007 | Backend or storage failure | Evidence or application data may become unavailable | Use reliable storage, backups and input validation | Open |
| R-008 | Incorrect access control | Unauthorised project actions | Enforce permissions and state transitions inside smart contracts | Open |
| R-009 | Network congestion or transaction failure | Delayed project operations | Handle failed and pending transactions properly in the frontend | Open |
| R-010 | Evidence availability or privacy issues | Disputes may lack reliable evidence or expose sensitive information | Store evidence off-chain, validate access and avoid putting personal data on-chain | Open |

## Risk Management Rules

1. Risks must be reviewed throughout development.
2. New risks must be added when discovered.
3. Critical security risks must be resolved before mainnet consideration.
4. Testnet success does not guarantee production security.
5. Risk status must be updated as mitigation work progresses.