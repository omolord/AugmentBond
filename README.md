# AugmentBond

Tokenized derivatives enabling on-chain exposure to human augmentation and cybernetic enhancement technologies via oracle-fed innovation indices.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Innovation Indices](#innovation-indices)
- [Installation](#installation)
- [Usage Examples](#usage-examples)
- [Contract Functions](#contract-functions)
- [Deployment Guide](#deployment-guide)
- [Security Notes](#security-notes)
- [Error Codes](#error-codes)
- [License](#license)

---

## Overview

AugmentBond is a decentralized derivatives protocol built on the Stacks blockchain using Clarity smart contracts. It enables users to gain leveraged exposure to innovation indices tracking emerging human augmentation technologies including neural interfaces, bionic systems, gene editing, nanomedicine, and sensory enhancement sectors.

The protocol operates through oracle-fed price data, allowing traders to open long or short positions on various augmentation technology indices with configurable leverage (1x-10x) and duration parameters.

---

## Features

- **Multiple Innovation Indices**: Trade exposure to five distinct human augmentation technology sectors
- **Leveraged Positions**: Support for 1x to 10x leverage on derivative positions
- **Long and Short Positions**: Profit from both upward and downward price movements
- **Oracle-Fed Pricing**: Real-time price updates from authorized oracle addresses
- **Collateral Management**: Deposit and withdraw STX collateral for trading
- **Position Tokenization**: Fungible bond tokens (augment-bond) represent open positions
- **Protocol Fee System**: Configurable fee structure with treasury management
- **Position Expiration**: Time-bounded positions with configurable duration limits
- **Admin Controls**: Comprehensive governance functions for protocol management

---

## Technical Specifications

| Parameter | Value |
|-----------|-------|
| Blockchain | Stacks |
| Language | Clarity |
| Token Standard | SIP-010 Fungible Token |
| Price Precision | 6 decimals (micro-units) |
| Default Protocol Fee | 0.5% (50 basis points) |
| Maximum Protocol Fee | 5% (500 basis points) |
| Minimum Position Duration | ~24 hours (144 blocks) |
| Maximum Position Duration | ~30 days (4,320 blocks) |
| Maximum Leverage | 10x |
| Maximum Positions per User | 20 |

---

## Innovation Indices

AugmentBond tracks five distinct innovation indices representing key sectors in human augmentation technology:

| Index ID | Name | Description | Initial Price |
|----------|------|-------------|---------------|
| 1 | NeuralTech Index | Neural interfaces and brain-computer interfaces | 1.000000 |
| 2 | BionicSystems Index | Prosthetics and bionic limbs | 0.850000 |
| 3 | GeneEdit Index | Gene editing and CRISPR technologies | 1.200000 |
| 4 | NanoMed Index | Nanomedicine and nanorobotics | 0.750000 |
| 5 | SensoryPlus Index | Sensory enhancement (vision, hearing) | 0.950000 |

---

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Stacks CLI](https://docs.stacks.co/docs/cli/) - Command line interface for Stacks
- Node.js 16+ (for testing and deployment scripts)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/your-org/AugmentBond.git
cd AugmentBond
```

2. Install Clarinet (if not already installed):
```bash
# macOS
brew install clarinet

# Linux/Windows - download from GitHub releases
# https://github.com/hirosystems/clarinet/releases
```

3. Verify installation:
```bash
clarinet --version
```

4. Run contract checks:
```bash
cd AugmentBond_contract
clarinet check
```

5. Run tests:
```bash
clarinet test
```

---

## Usage Examples

### Depositing Collateral

Before opening positions, users must deposit STX collateral:

```clarity
;; Deposit 1000 STX as collateral
(contract-call? .AugmentBond deposit-collateral u1000000000)
```

### Opening a Long Position

Open a leveraged long position on the NeuralTech Index:

```clarity
;; Open a 5x leveraged long position on Neural Index
;; Parameters: index-id, position-type, collateral, leverage, duration
(contract-call? .AugmentBond open-position
    u1              ;; INDEX-NEURAL
    u1              ;; POSITION-LONG
    u100000000      ;; 100 STX collateral
    u5              ;; 5x leverage
    u288            ;; ~48 hours duration
)
```

### Opening a Short Position

Open a short position betting against the GeneEdit Index:

```clarity
;; Open a 3x leveraged short position on GeneEdit Index
(contract-call? .AugmentBond open-position
    u3              ;; INDEX-GENETIC
    u2              ;; POSITION-SHORT
    u50000000       ;; 50 STX collateral
    u3              ;; 3x leverage
    u720            ;; ~5 days duration
)
```

### Closing a Position

Close an existing position to realize profits or losses:

```clarity
;; Close position with ID 1
(contract-call? .AugmentBond close-position u1)
```

### Withdrawing Collateral

Withdraw available collateral:

```clarity
;; Withdraw 500 STX
(contract-call? .AugmentBond withdraw-collateral u500000000)
```

### Reading Position Data

```clarity
;; Get position details
(contract-call? .AugmentBond get-position u1)

;; Get user's collateral balance
(contract-call? .AugmentBond get-collateral-balance tx-sender)

;; Calculate current PnL for a position
(contract-call? .AugmentBond calculate-pnl u1)

;; Get all index prices
(contract-call? .AugmentBond get-all-indices)
```

---

## Contract Functions

### Public Functions

#### User Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `deposit-collateral` | `(amount uint)` | Deposit STX collateral for trading |
| `withdraw-collateral` | `(amount uint)` | Withdraw available collateral |
| `open-position` | `(index-id uint) (position-type uint) (collateral-amount uint) (leverage uint) (duration uint)` | Open a new derivative position |
| `close-position` | `(position-id uint)` | Close and settle an existing position |

#### Oracle Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `update-index-price` | `(index-id uint) (new-price uint) (new-volatility uint)` | Update index price (oracle only) |

#### Admin Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `initialize-indices` | None | Initialize all innovation indices |
| `set-oracle` | `(new-oracle principal)` | Set the oracle address |
| `set-protocol-fee` | `(new-fee-bps uint)` | Set protocol fee (max 500 bps) |
| `set-index-status` | `(index-id uint) (is-active bool)` | Pause or unpause an index |
| `withdraw-treasury` | `(amount uint) (recipient principal)` | Withdraw protocol fees |

### Read-Only Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `get-index` | `(index-id uint)` | Get index data |
| `get-all-indices` | None | Get all index data |
| `get-position` | `(position-id uint)` | Get position details |
| `get-collateral-balance` | `(user principal)` | Get user's collateral balance |
| `get-user-positions` | `(user principal)` | Get user's position IDs |
| `calculate-pnl` | `(position-id uint)` | Calculate profit/loss for a position |
| `get-protocol-stats` | None | Get protocol statistics |
| `get-oracle` | None | Get oracle address |
| `is-position-expired` | `(position-id uint)` | Check if position is expired |
| `get-bond-balance` | `(user principal)` | Get user's bond token balance |
| `get-total-bond-supply` | None | Get total bond token supply |

---

## Deployment Guide

### Testnet Deployment

1. Configure your Clarinet.toml for testnet:
```toml
[network]
name = "testnet"
```

2. Deploy the contract:
```bash
clarinet deployments apply -p deployments/default.testnet-plan.yaml
```

3. Initialize the indices (as contract owner):
```bash
# Using Stacks CLI
stx call_contract_func <contract-address> AugmentBond initialize-indices --testnet
```

4. Set the oracle address:
```bash
stx call_contract_func <contract-address> AugmentBond set-oracle <oracle-principal> --testnet
```

### Mainnet Deployment

1. Ensure thorough testing on testnet
2. Audit the contract code
3. Configure mainnet deployment settings
4. Deploy with appropriate gas settings:
```bash
clarinet deployments apply -p deployments/default.mainnet-plan.yaml
```

### Post-Deployment Checklist

- [ ] Initialize all innovation indices
- [ ] Set authorized oracle address
- [ ] Configure protocol fee (if different from default)
- [ ] Verify all read-only functions return expected values
- [ ] Test collateral deposit/withdrawal flow
- [ ] Test position opening/closing on testnet first

---

## Security Notes

### Access Control

- **Contract Owner**: Full administrative access including oracle configuration, fee management, and treasury withdrawal
- **Oracle Address**: Authorized to update index prices; must be a trusted off-chain oracle service
- **Users**: Can only manage their own collateral and positions

### Risk Considerations

1. **Leverage Risk**: Higher leverage amplifies both gains and losses. Maximum 10x leverage can result in significant losses.

2. **Oracle Dependency**: The protocol relies on accurate oracle price feeds. Oracle manipulation could affect position valuations.

3. **Position Expiration**: Positions have mandatory expiration dates. Users must close positions before expiration or risk unfavorable settlement.

4. **Collateral Requirements**: Ensure sufficient collateral is deposited before opening positions. Undercollateralized positions may result in losses.

5. **Smart Contract Risk**: As with any smart contract, there are inherent risks. Users should only deposit funds they can afford to lose.

### Security Best Practices

- The contract owner should be a multi-signature wallet for mainnet deployments
- Oracle addresses should implement proper key management and signing procedures
- Protocol fee changes are capped at 5% to prevent excessive extraction
- Position durations are bounded to prevent indefinite positions

### Audit Status

This contract should undergo professional security audit before mainnet deployment. Key areas for review:
- PnL calculation logic
- Collateral management
- Position settlement mechanics
- Access control implementation

---

## Error Codes

| Error Code | Constant | Description |
|------------|----------|-------------|
| u100 | ERR-NOT-AUTHORIZED | Caller is not authorized for this action |
| u101 | ERR-ORACLE-NOT-SET | Oracle address has not been configured |
| u102 | ERR-INVALID-INDEX | Specified index ID does not exist |
| u103 | ERR-INSUFFICIENT-BALANCE | Insufficient collateral balance |
| u104 | ERR-INVALID-AMOUNT | Invalid amount specified |
| u105 | ERR-POSITION-NOT-FOUND | Position ID does not exist |
| u106 | ERR-INDEX-PAUSED | Index is currently paused |
| u107 | ERR-INVALID-PRICE | Invalid price value (must be > 0) |
| u108 | ERR-POSITION-EXPIRED | Position has expired |
| u109 | ERR-INVALID-DURATION | Duration outside allowed range |

---

## License

This project is licensed under the MIT License. See the LICENSE file for details.

---

## Contributing

Contributions are welcome. Please submit pull requests with comprehensive test coverage and documentation updates.

## Support

For questions and support, please open an issue in the GitHub repository.
