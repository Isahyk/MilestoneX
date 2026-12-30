# MilestoneX – Risk Register

This document tracks risks that could affect the security, reliability, privacy and successful delivery of MilestoneX MVP1.

Risk status describes whether the risk has been fully addressed, not whether the mitigation has merely been planned. Risks remain Open until the mitigation is implemented and verified.

| ID | Risk | Impact | Mitigation | Status |
|---|---|---|---|---|
| R-001 | Smart contract vulnerabilities | Loss or permanent locking of escrow funds | Use established Solidity security practices, checks-effects-interactions, reentrancy protection, comprehensive tests and independent security review before any production deployment | Open |
| R-002 | CAPMAN token incompatibility or unusual token behaviour | Failed, incomplete or incorrect payments | Verify the Base Sepolia token address, decimals, ERC-20 transfer behaviour and whether the token has transfer fees, rebasing, pause, blacklist or owner controls before integration | Open |
| R-003 | Assigned resolver unavailability or lost resolver key | Disputed funds may remain locked | Maintain an approved resolver pool; suspend unavailable resolvers from new assignments; secure resolver keys; disclose that funded projects retain their assigned resolver; allow mutual cancellation where applicable | Open |
| R-004 | Incorrect fee calculations or rounding | Incorrect distribution of funds | Implement fee calculations using CAPMAN's smallest unit, round down consistently and test boundary cases, zero awards and maximum awards | Open |
| R-005 | Reentrancy or unsafe token interactions | Unauthorised or repeated fund movement | Apply reentrancy protection, checks-effects-interactions and safe token-transfer handling; test malicious or non-standard token behaviour where practical | Open |
| R-006 | Wallet connection or network failures | Users cannot interact with the platform or may submit transactions on the wrong network | Validate wallet connection and chain ID; clearly display Base Sepolia; handle rejected, pending and failed transactions | Open |
| R-007 | Backend, database or storage failure | Evidence or application data may become unavailable | Select reliable infrastructure, implement backups and recovery procedures, validate inputs and avoid making off-chain storage the authority for financial state | Open |
| R-008 | Incorrect access control or state transitions | Unauthorised project actions or invalid settlement | Enforce roles, caller permissions and milestone/project state transitions inside the smart contract; test unauthorized callers and invalid transitions | Open |
| R-009 | Network congestion, RPC outage or transaction failure | Delayed project operations or misleading transaction status | Handle pending, reverted and dropped transactions; use reliable RPC infrastructure and show success only after confirmation | Open |
| R-010 | Evidence availability, integrity or privacy issues | Disputes may lack reliable evidence or expose sensitive information | Keep evidence off-chain; validate access; store only necessary references or hashes on-chain; Evidence is kept in a private R2 bucket and accessed through short-lived authorised URLs. Anyone holding a valid URL can use it until it expires. | Open |
| R-011 | Resolver authority creates a central point of trust within each project | Biased, mistaken or unavailable resolution may affect users and lock funds | Use an approved resolver pool; restrict each resolver to assigned funded projects; require recorded reasons; preserve evidence; disclose that one resolver makes the final MVP1 decision for each dispute | Open |
| R-012 | Compromised treasury, resolver or participant wallet | Funds may be sent to an unintended or attacker-controlled address | Validate addresses at project creation, make the treasury recipient immutable from creation and lock the resolver recipient at funding, encourage wallet security practices and verify recipient details before signing | Open |
| R-013 | Full upfront funding creates a high initial commitment | Clients may be unwilling or unable to fund the entire project before work begins | Clearly disclose the full-funding requirement before project creation and acceptance; explain that partial funding is not supported in MVP1 | Open |
| R-014 | Authentication nonce replay or session compromise | An attacker may impersonate a wallet holder in off-chain features | Use cryptographically secure, single-use, expiring nonces; verify signatures server-side; protect sessions and never request private keys or seed phrases | Open |
| R-015 | Event indexing delay, duplication or reorganisation | Project history or notifications may be stale or duplicated | Treat confirmed on-chain state as authoritative; make event processing idempotent, support replay and show indexing delays clearly | Open |
| R-016 | Cancellation or dispute edge cases are implemented incorrectly | Funds may be allocated incorrectly or become stuck | Test proposal expiry, withdrawal, rejection, invalidation, evidence-window boundaries, zero awards and atomic settlement failures | Open |
| R-017 | Testnet assumptions are mistaken for production readiness | Users may assume the application or token is safe for real funds | Label MVP1 as Base Sepolia testnet-only, state that CAPMAN has no real-money value and do not enable mainnet use without a separate security and launch review | Open |
| R-018 | Resolver capacity is exceeded or funded-active counts become inaccurate | A resolver may be overloaded, or funding may be incorrectly blocked or accepted | Enforce a maximum of 10 funded active projects per resolver; unfunded projects do not consume capacity; increment exactly once on successful funding and decrement exactly once on the first transition to Completed or Cancelled; test capacity boundaries, failed funding, reassignment and duplicate terminal transitions | Open |
| R-019 | Platform resolver registry or assignment authority is compromised or misused | Projects may be assigned to an unqualified, conflicted or malicious resolver | Restrict resolver-management permissions; validate eligibility and participant conflicts; emit auditable assignment/reassignment events; require renewed freelancer acceptance after pre-funding reassignment; prohibit reassignment after funding; test privileged functions | Open |

## Risk Management Rules

1. Review the risk register at each major development milestone and whenever a new risk is discovered.
2. Keep each risk Open until its mitigation has been implemented and verified; planning alone does not close a risk.
3. Resolve critical security issues before any production deployment.
4. Testnet success does not guarantee production security.
5. Do not treat MVP1 as audited or suitable for real funds.
6. Record material changes to risk status and the evidence supporting closure.
