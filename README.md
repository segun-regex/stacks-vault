# 🏦 StacksVault Protocol

**StacksVault** is a **Bitcoin-secured yield optimization engine** for the Stacks Layer 2 ecosystem. It allows users to seamlessly deposit SIP-010 tokens, auto-compound rewards, and earn optimized APY across multiple DeFi protocols—secured by Bitcoin finality.

Built for **institutional-grade yield strategies**, StacksVault integrates **non-custodial architecture**, **MEV protection**, and **real-time APY rebalancing**, making it a robust foundation for Bitcoin-native DeFi.

---

## 📌 Key Features

* **Multi-Protocol Yield Farming** – Dynamically allocates liquidity across whitelisted protocols
* **SIP-010 Integration** – Supports standard fungible tokens on Stacks
* **Auto-Compounding** – Continuously optimizes user yield
* **Non-Custodial Architecture** – Users maintain full control over funds
* **MEV Protection** – Rate-limiting and anti-front-running measures
* **Institutional Safety Controls** – Emergency shutdown and protocol-level toggles
* **Real-Time APY Optimization** – Automated rebalancing to maximize TVL efficiency

---

## 🏗 System Overview

StacksVault is composed of three primary layers:

1. **User Layer**
   Users deposit and withdraw SIP-010 tokens, claim rewards, and interact with the protocol via Clarity contract calls.

2. **Vault Engine**
   The smart contract tracks user balances, calculates rewards, and manages protocol allocations in a fully non-custodial manner.

3. **Yield Optimizer**
   Dynamically rebalances funds across whitelisted protocols based on APY weightings, while enforcing safety and compliance limits.

---

## 📜 Contract Architecture

The contract is modular and organized into the following functional domains:

| **Module**                     | **Purpose**                                                                                  |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| **Authorization & Validation** | Ensures only contract owner can perform administrative actions, validates inputs and state.  |
| **Protocol Management**        | Add, update, activate, or deactivate yield protocols and APY rates.                          |
| **Token Management**           | Whitelists SIP-010 tokens, validates token metadata, and secures transfers.                  |
| **Deposit & Withdrawal**       | Handles user deposits, withdrawals, rate limits, and TVL accounting.                         |
| **Reward Engine**              | Calculates rewards using weighted APY, tracks pending/claimed rewards, and distributes them. |
| **Rebalancing Engine**         | Dynamically reallocates capital between protocols to optimize yield.                         |
| **Administrative Controls**    | Platform fee configuration, emergency shutdown, and system state toggles.                    |
| **Utilities & Helpers**        | Provides reusable internal checks for amounts, users, and contract state.                    |

---

## 📊 Key Data Structures

| **Map / Variable**     | **Purpose**                                                 |
| ---------------------- | ----------------------------------------------------------- |
| `user-deposits`        | Tracks each user's deposit amount and last deposit block.   |
| `user-rewards`         | Tracks pending and claimed rewards per user.                |
| `protocols`            | Stores registered protocols with status and APY.            |
| `strategy-allocations` | Stores allocation percentages for each protocol.            |
| `whitelisted-tokens`   | Maintains a list of approved SIP-010 tokens.                |
| `user-operations`      | Implements per-user rate limiting for anti-MEV protection.  |
| `total-tvl`            | Global metric tracking the total value locked in the vault. |

---

## 🔄 Data Flow (High-Level)

**Deposit Flow**

1. User calls `deposit()` with SIP-010 token and amount.
2. Contract validates token, user, and amount (min/max limits).
3. Funds are transferred from user → contract.
4. TVL is updated, user’s deposit record is stored.
5. `rebalance-protocols` is called to update yield allocations.

**Withdrawal Flow**

1. User calls `withdraw()` specifying amount.
2. Contract verifies user deposit balance and availability.
3. Funds are transferred from contract → user.
4. TVL is updated and user’s deposit record adjusted.

**Reward Claim**

1. User calls `claim-rewards()`.
2. Rewards are calculated based on deposit amount, time, and weighted APY.
3. Contract transfers rewards to user and resets pending rewards.

---

## 🛡 Security & Compliance

* **Non-Custodial:** Users always retain control of deposited tokens.
* **Emergency Shutdown:** Owner can pause operations if required.
* **Rate Limiting:** Prevents spam transactions and MEV exploits.
* **Max TVL & Deposit Caps:** Protects against overflow and runaway state growth.
* **Validated Token Whitelisting:** Ensures only compliant SIP-010 tokens can be deposited.

---

## 🧪 Testing & Deployment

1. **Local Development:**

   * Use [Clarinet](https://github.com/hirosystems/clarinet) to simulate and test.
   * Run `clarinet test` to execute unit tests.

2. **Deployment:**

   * Deploy the contract to the Stacks testnet for validation.
   * Whitelist approved tokens and protocols before going live on mainnet.

---

## 📅 Roadmap

* [ ] Protocol allocation rebalancing strategies (off-chain oracle integration)
* [ ] UI Dashboard for TVL, APY, and user rewards
* [ ] Governance for protocol addition/removal
* [ ] Cross-protocol liquidity routing

---

## ⚖️ License

MIT License – Free to use, modify, and distribute with attribution.
