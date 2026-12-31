## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Planned MVP deployment

Follow the [Contract Specification v1.1](../docs/contract-spec.md) and [release checklist](../docs/release-checklist.md). The escrow implementation and deployment script are not present yet. On Base Sepolia only:

1. Deploy/verify CAPMAN (CMT, expected 18 decimals) and MilestoneX Mock USDC (mUSDC, 6 decimals, fixed supply), and deploy/verify the Safe administrator.
2. Verify deployed addresses and token compatibility, then deploy one escrow instance with `(capmanToken, mockUsdcToken, treasury, admin)`; both approved token addresses are immutable.
3. Record addresses and validate the on-chain configuration; distribute test tokens by ordinary transfers. mUSDC is not official USDC, dollar-backed, or redeemable.
4. Run both-token and cross-token isolation tests and the remaining release checks before making the testnet app available.

Do not paste or commit private keys; use an approved secure signer for deployment. Actual deploy scripts and commands will be documented in the implementation phase.

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
