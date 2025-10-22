# OrangeVault Protocol

> **Next-generation Bitcoin-native lending infrastructure powered by Stacks Layer 2**

---

## 🧭 Overview

**OrangeVault** is a decentralized, Bitcoin-native lending protocol built on the **Stacks** Layer 2 network. It enables permissionless, over-collateralized borrowing using **STX tokens** as collateral. With robust risk management systems, autonomous liquidation mechanisms, and institutional-grade configuration capabilities, OrangeVault represents a leap forward in Bitcoin DeFi — combining security, scalability, and capital efficiency.

The protocol allows users to deposit STX, borrow against it, and participate in a secure and transparent lending marketplace. All core operations are managed on-chain via Clarity smart contracts, ensuring censorship resistance, predictable execution, and composability with other Bitcoin DeFi applications.

---

## ⚙️ System Architecture

OrangeVault’s architecture is structured to ensure **robust collateral management**, **safe lending**, and **swift liquidation** under adverse conditions.

### 🔐 Core Components

* **Collateral Vault**: Holds all user-deposited STX tokens securely.
* **Borrowing Engine**: Issues loans based on configurable collateral ratios and protocol parameters.
* **Risk Controller**: Governs liquidation thresholds and adjusts protocol settings.
* **Liquidation Engine**: Triggers automated liquidation when a user's position falls below the safety margin.
* **User Portfolio Tracker**: Maps each user's total deposits, borrowings, and active loans.

### Key Contracts and Features

| Component          | Functionality                               |
| ------------------ | ------------------------------------------- |
| `deposit()`        | Deposit STX as collateral                   |
| `borrow(amount)`   | Borrow STX using collateral                 |
| `repay(amount)`    | Repay outstanding loans                     |
| `withdraw(amount)` | Withdraw STX (subject to ratio constraints) |
| `liquidate(user)`  | Liquidate undercollateralized positions     |
| Admin Functions    | Adjust core protocol parameters             |

---

## 🔩 Contract Architecture

### Constants

* `MAX-COLLATERAL-RATIO`: 500%
* `MIN-COLLATERAL-RATIO`: 110%
* `MAX-PROTOCOL-FEE`: 10%

### State Variables

* `minimum-collateral-ratio`: Default 150%
* `liquidation-threshold`: Default 130%
* `protocol-fee`: Default 1%
* `total-deposits`: Aggregated collateral in the system
* `total-borrows`: Total borrowed STX from the protocol

### Data Structures

* **`loans` Map**:

  * Stores loan metadata: borrower, collateral, borrowed amount, interest, etc.
* **`user-positions` Map**:

  * Tracks per-user totals for collateral and borrowings.

### Core Logic

* Collateral ratios are computed to ensure borrowings are safe.
* Borrow operations are only allowed if post-borrow ratio exceeds `minimum-collateral-ratio`.
* Liquidations are permitted when a user’s ratio drops below the `liquidation-threshold`.
* Protocol owner can configure thresholds, ratios, and fees securely.

---

## 🔁 Data Flow (Simplified)

```mermaid
graph TD

User[User Wallet]
Vault[OrangeVault Smart Contract]
Admin[Protocol Owner]

User -->|1. deposit()| Vault
User -->|2. borrow(amount)| Vault
User -->|3. repay(amount)| Vault
User -->|4. withdraw(amount)| Vault
Vault -->|5. calculate ratio| Vault
Vault -->|6. check thresholds| Vault
Vault -->|7. liquidate(user)| Liquidator
Admin -->|8. set-protocol-fee() / set-thresholds()| Vault
```

* **Step 1-4**: User interacts with the contract to manage collateral/loan.
* **Step 5-6**: Smart contract enforces ratio checks for safety.
* **Step 7**: If the health ratio falls, another actor (e.g., Liquidator) can trigger liquidation.
* **Step 8**: Protocol owner can tune risk and fee parameters.

---

## 🔐 Risk Management

* **Collateral Ratio Enforcement**: No borrowing is allowed below the defined ratio.
* **Liquidation Threshold**: Automatically flags and clears risky positions.
* **Fee Governance**: Maintains protocol sustainability through adjustable fees.
* **Hard Caps**: Maximums on collateral ratio and fee levels to prevent abuse.

---

## ✅ Features

* 🛡️ **Security-first Design**: Built on Clarity for predictable, auditable execution.
* ⚡ **Flash-Liquidation Ready**: Enables instant liquidation of risky positions.
* 📊 **Real-time Protocol Stats**: Transparent access to live metrics.
* 🔧 **Admin Configurability**: Governance-controlled risk parameters.
* 🔗 **Bitcoin Native**: Leveraging Stacks Layer 2 for Bitcoin-based lending markets.

---

## 📖 Read-Only Functions

| Function                  | Description                                               |
| ------------------------- | --------------------------------------------------------- |
| `get-user-position(user)` | Returns user’s collateral, borrow balance, and loan count |
| `get-protocol-stats()`    | Returns global protocol parameters and total metrics      |

---

## 🔐 Admin Functions

| Function                                   | Description                        |
| ------------------------------------------ | ---------------------------------- |
| `set-minimum-collateral-ratio(new-ratio)`  | Updates borrowing safety threshold |
| `set-liquidation-threshold(new-threshold)` | Updates liquidation trigger level  |
| `set-protocol-fee(new-fee)`                | Adjusts protocol revenue fee       |

> All admin functions are restricted to `CONTRACT-OWNER` and enforce bounds.

---

## 🛠️ Developer Notes

* **Interest Model**: Interest calculation is included but can be extended for variable-rate lending.
* **Loan Mapping**: Loans are indexed by ID but not exposed in the current version — enabling future support for multiple loans per user.
* **Fee Distribution**: Protocol fee accrual is recorded but not yet distributed. Can be enhanced for treasury contracts.

---

## 🧪 Testing & Audits

> *Security audits and thorough testing are essential prior to mainnet deployment.*

Areas to focus during testing:

* Collateral ratio enforcement edge cases
* Liquidation logic under fluctuating collateral values
* Admin privilege misuse prevention
* Integer overflows or underflows
* Replay resistance and double-spend scenarios

---

## 📝 License

MIT License – Open-source and free to use.

---

## 🧡 Built for Bitcoiners

OrangeVault is part of a broader mission to unlock **Bitcoin's full financial potential** — securely, transparently, and trustlessly. By leveraging the Clarity smart contract language and the Stacks Layer 2 network, we're building infrastructure for **Bitcoin DeFi at scale**.
