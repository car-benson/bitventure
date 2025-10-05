# 🪙 BitVenture Protocol

## Decentralized Startup Funding on Bitcoin

**BitVenture** is a milestone-based decentralized venture funding protocol built on the **Stacks** smart contract platform, anchored to the Bitcoin network. It enables **trustless startup fundraising** by allowing investors to fund campaigns in exchange for tokenized equity and governance rights.

* 🚀 **Founder-controlled campaigns**
* 🗳️ **Investor-governed milestone disbursement**
* 📈 **On-chain portfolio tracking**
* 🔐 **Trust-minimized capital flows**
* 💸 **Bitcoin-native fundraising without intermediaries**

---

## 🧠 System Overview

### Problem

Traditional venture capital suffers from opaque funding, centralized control, and lack of enforceable progress-based disbursement.

### Solution

**BitVenture** enables startups to create funding campaigns with **clearly defined milestones**, where funds are released **only upon investor approval**. Investors gain **governance tokens** proportional to their investment, allowing **on-chain voting** to approve or deny milestone completion.

---

## ⚙️ Contract Architecture

The BitVenture protocol is implemented entirely in **Clarity**, ensuring deterministic and auditable logic with no reliance on off-chain execution.

### Components

| Component                   | Description                                                |
| --------------------------- | ---------------------------------------------------------- |
| **Campaign Registry**       | Stores all campaign metadata, state, and deadlines         |
| **Investment Ledger**       | Tracks each investor's contributions and equity            |
| **Milestone Manager**       | Defines, tracks, and governs milestone lifecycle           |
| **Voting Engine**           | Handles milestone approval voting by investors             |
| **Portfolio Tracker**       | Aggregates per-investor activity across campaigns          |
| **Administrative Controls** | Platform-level settings (pause, fees, emergency overrides) |

---

## 🧩 Core Modules

### 1. Campaign Lifecycle

* `create-campaign(title, description, funding-goal, duration, milestone-count)`
* `invest-in-campaign(campaign-id, amount)`
* `close-campaign(campaign-id)`

Campaigns can only be closed after the deadline or when fully funded.

### 2. Milestone Management

* `create-milestone(campaign-id, milestone-id, title, description, funding-percentage, voting-duration)`
* `vote-on-milestone(campaign-id, milestone-id, approve)`
* `complete-milestone(campaign-id, milestone-id)`

Voting is token-weighted (equity-tokens) and milestones require >51% approval to complete.

### 3. Investor Governance

* Investors vote with their `equity-tokens`
* Voting power is proportional to investment
* Milestones can only be marked completed after vote approval and deadline expiration

### 4. Platform Admin

* `set-platform-fee(new-fee)`
* `toggle-pause()`
* `withdraw-platform-fees()`
* Emergency functions: `emergency-close-campaign`, `force-milestone-completion`

---

## 🧾 Data Flow Overview

```
Investor → invest-in-campaign → Campaign Receives STX
          ↓
Equity Tokens Minted → Used in milestone votes
          ↓
Founder creates milestones
          ↓
Investors vote → Milestone approval
          ↓
complete-milestone → Funds released to founder
```

---

## 🗂️ Key Data Structures

| Storage Name              | Type  | Purpose                                            |
| ------------------------- | ----- | -------------------------------------------------- |
| `campaigns`               | `map` | Stores metadata and state of each campaign         |
| `campaign-investments`    | `map` | Tracks investor contributions and equity tokens    |
| `campaign-milestones`     | `map` | Milestone definitions and vote tallies             |
| `milestone-votes`         | `map` | Per-investor milestone voting records              |
| `investor-portfolios`     | `map` | Aggregated investor statistics                     |
| `campaign-stats`          | `map` | Campaign-level analytics (investor count, average) |
| `platform-fee-percentage` | `var` | Adjustable platform fee (max 10%)                  |
| `total-platform-fees`     | `var` | Accumulated platform revenue (withdrawable)        |

---

## 📊 Tokenized Equity and Voting Power

* Equity tokens are not separate fungible tokens but tracked per investor in the investment map.
* Used for milestone governance only, non-transferrable.
* Calculated as:

  ```
  equity = (investment / funding-goal) * 10000 (basis points)
  ```

---

## 🔐 Security & Trust Assumptions

* **Immutable Rules**: Milestone completion is only possible with majority investor approval.
* **No Custody**: Funds go directly to founders and platform (no intermediary custody).
* **Admin Powers**: Limited to platform fee settings, contract pause, and emergency functions.
* **Investor Protection**: Fund disbursement is gated on verified milestone completion.

---

## 📁 Contract Deployment Notes

* **Stacks Network Compatibility**: Compatible with mainnet and testnet
* **Clarity Version**: Compatible with Clarity v2.1+
* **Auditing Status**: *[To be updated]*
* **Test Coverage**: *[To be updated with unit test suite]*

---

## ✅ Future Roadmap

* [ ] Support for third-party milestone oracles
* [ ] Tokenized secondary market for equity tokens
* [ ] DAO-based dispute resolution
* [ ] NFT milestone badges for investor reputation

---

## 📜 License

MIT License © 2025 BitVenture Contributors

---

## 👥 Contributors

Lead Smart Contract Developer: **[Your Name]**
Protocol Architect: **[Your Role / Team Name]**
Maintained by: **BitVenture DAO**

---

## 🧪 Testing and Development

To run and test this contract:

```bash
clarinet check
clarinet test
clarinet console
```

Use Clarinet ([https://docs.hiro.so/clarinet](https://docs.hiro.so/clarinet)) for local development and simulation.
