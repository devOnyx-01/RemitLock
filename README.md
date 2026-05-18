# RemitLock
**Time-Locked Cross-Border Escrow for Freelancers on Stellar**

RemitLock is a trustless escrow protocol built on **Stellar using Soroban smart contracts**. It enables clients and international remote workers to transact with confidence — funds are deposited into a Soroban contract, locked against agreed milestones, and released automatically when conditions are met. If a dispute arises, the contract triggers an on-chain arbitration window backed by decentralized oracle consensus. No intermediaries, no wire fees, no trust required.

The project solves the problem of payment insecurity in cross-border freelance work — where clients fear non-delivery and workers fear non-payment — by replacing trust with cryptographic guarantees. RemitLock is designed for developers, freelance platforms, and DAOs building open, composable payment infrastructure for the global remote workforce.

---

## 🚀 Core Features

- Non-custodial escrow via Soroban smart contracts
- USDC and Stellar fiat anchor support for cross-border payments
- Milestone-based fund release with on-chain state machine tracking
- Time-locked multi-sig structure — early release requires both parties to sign
- Automatic fund return to client on missed deadlines or failed milestones
- On-chain arbitration window triggered by dispute declaration
- Decentralized oracle consensus for dispute resolution
- Transient and persistent storage for gas-efficient milestone state management
- Web interface for contract creation, milestone tracking, and dispute management

---

## 🏗 Architecture Overview

- **Frontend (`apps/web`)**
  Next.js application for creating escrow contracts, tracking milestone progress, signing releases, declaring disputes, and monitoring arbitration outcomes.

- **Backend (`apps/api`)**
  Node.js API for off-chain services: indexing contract events, tracking milestone deadlines, sending payment and dispute notifications, managing user metadata, and aggregating escrow analytics.

- **Smart Contracts (`contracts/`)**
  Soroban smart contracts written in Rust that manage all escrow logic — fund custody, milestone state machines, time-lock enforcement, multi-sig release, dispute declaration, arbitration windows, and oracle-based resolution.

- **Oracle Service (`oracle/`)**
  Off-chain oracle that monitors dispute states, aggregates resolution signals from designated arbitrators, and submits verified consensus decisions to the on-chain arbitration contract.

---

## 📁 Repository Structure

```text
/
├── apps/
│   ├── web/                  # Next.js frontend
│   └── api/                  # Node.js backend API
├── contracts/
│   ├── escrow/               # Core escrow and milestone state machine
│   ├── multisig/             # Time-locked multi-sig release logic
│   └── arbitration/          # Dispute and oracle resolution contract
├── oracle/                   # Off-chain arbitration oracle service
├── packages/                 # Shared utilities and types
├── scripts/                  # Deployment and automation scripts
├── tests/                    # Integration and E2E tests
└── README.md
```

---

## 🛠 Setup Instructions

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) — [Download](https://nodejs.org/)
- **npm** or **yarn** — Comes with Node.js
- **Rust** (stable toolchain) — [Install](https://rustup.rs/)
- **Soroban CLI** — Instructions below
- **Stellar testnet account** — We'll create this in setup

### Installation Overview

1. Clone the repository
2. Set up smart contracts
3. Set up backend API
4. Set up oracle service
5. Set up frontend
6. Run tests

---

## 📦 1. Clone the Repository

```bash
git clone https://github.com/your-org/remitlock.git
cd remitlock
```

---

## 🔗 2. Smart Contracts Setup (Soroban)

### Install Soroban CLI

```bash
cargo install --locked stellar-cli --features opt
```

Or use the install script:

```bash
curl -fsSL https://github.com/stellar/stellar-cli/raw/main/install.sh | sh
```

Verify installation:

```bash
stellar --version
```

### Add WASM Target

```bash
rustup target add wasm32-unknown-unknown
```

### Configure Stellar Testnet

```bash
stellar network add --global testnet \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"
```

### Generate Identity & Fund Account

```bash
stellar keys generate --global deployer --network testnet
stellar keys address deployer
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"
stellar account balance --id deployer --network testnet
```

### Build Contracts

```bash
cd contracts
cargo build --target wasm32-unknown-unknown --release
```

### Deploy Contracts

Deploy the escrow contract:

```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/remitlock_escrow.wasm \
  --source deployer \
  --network testnet
```

Deploy the multi-sig contract:

```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/remitlock_multisig.wasm \
  --source deployer \
  --network testnet
```

Deploy the arbitration contract:

```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/remitlock_arbitration.wasm \
  --source deployer \
  --network testnet
```

**Save all three contract IDs** — you will need them for the backend, oracle, and frontend configuration.

### Initialize Contracts

Initialize the escrow contract:

```bash
stellar contract invoke \
  --id YOUR_ESCROW_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --multisig YOUR_MULTISIG_CONTRACT_ID \
  --arbitration YOUR_ARBITRATION_CONTRACT_ID \
  --usdc_token CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA \
  --platform_fee_bps 50
```

Initialize the multi-sig contract:

```bash
stellar contract invoke \
  --id YOUR_MULTISIG_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --escrow YOUR_ESCROW_CONTRACT_ID \
  --default_timelock_seconds 604800
```

Initialize the arbitration contract:

```bash
stellar contract invoke \
  --id YOUR_ARBITRATION_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --escrow YOUR_ESCROW_CONTRACT_ID \
  --arbitration_window_seconds 259200 \
  --oracle_threshold 3
```

---

## 🖥 3. Backend Setup (Node.js API)

```bash
cd apps/api
npm install
```

### Create Environment File

Create `.env` in `apps/api/`:

```env
PORT=3001
NODE_ENV=development

# Stellar Network
STELLAR_NETWORK=testnet
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
HORIZON_URL=https://horizon-testnet.stellar.org

# Contracts
ESCROW_CONTRACT_ID=YOUR_DEPLOYED_ESCROW_CONTRACT_ID
MULTISIG_CONTRACT_ID=YOUR_DEPLOYED_MULTISIG_CONTRACT_ID
ARBITRATION_CONTRACT_ID=YOUR_DEPLOYED_ARBITRATION_CONTRACT_ID

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/remitlock

# Optional
REDIS_URL=redis://localhost:6379

# Notifications
MILESTONE_DEADLINE_ALERT_HOURS=24
DISPUTE_ALERT_WEBHOOK_URL=YOUR_WEBHOOK_URL
```

### Run Database Migrations

```bash
npm run migrate
```

### Start Backend Server

```bash
npm run dev
```

Backend will be running at `http://localhost:3001`

### Verify Backend

```bash
curl http://localhost:3001/health
curl http://localhost:3001/api/escrows
```

---

## 🔮 4. Oracle Service Setup

```bash
cd oracle
npm install
```

### Create Environment File

Create `.env` in `oracle/`:

```env
PORT=3002
NODE_ENV=development

# Stellar
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
ORACLE_SIGNER_SECRET=YOUR_ORACLE_ACCOUNT_SECRET_KEY

# Contracts
ARBITRATION_CONTRACT_ID=YOUR_DEPLOYED_ARBITRATION_CONTRACT_ID

# Arbitration Config
ORACLE_THRESHOLD=3
ARBITRATION_POLL_INTERVAL_MS=15000
RESOLUTION_SUBMISSION_DELAY_MS=5000
```

### Start Oracle Service

```bash
npm run dev
```

Oracle service will be running at `http://localhost:3002`

---

## 🌐 5. Frontend Setup (Next.js)

```bash
cd apps/web
pnpm install
```

### Create Environment File

Create `.env.local` in `apps/web/`:

```env
NEXT_PUBLIC_BASE_URL=https://remitlock.app
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_HORIZON_PUBLIC_URL=https://horizon.stellar.org
NEXT_PUBLIC_HORIZON_TESTNET_URL=https://horizon-testnet.stellar.org

# Contracts
NEXT_PUBLIC_ESCROW_CONTRACT_ID=YOUR_DEPLOYED_ESCROW_CONTRACT_ID
NEXT_PUBLIC_MULTISIG_CONTRACT_ID=YOUR_DEPLOYED_MULTISIG_CONTRACT_ID
NEXT_PUBLIC_ARBITRATION_CONTRACT_ID=YOUR_DEPLOYED_ARBITRATION_CONTRACT_ID

# USDC Token
NEXT_PUBLIC_USDC_TOKEN=CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA

# Backend
NEXT_PUBLIC_API_URL=http://localhost:3001

# Community
NEXT_PUBLIC_DISCORD_URL=https://discord.gg/remitlock
NEXT_PUBLIC_TELEGRAM_URL=https://t.me/remitlock
NEXT_PUBLIC_GITHUB_URL=https://github.com/your-org/remitlock
```

### Run Development Server

```bash
pnpm dev
```

Frontend will be running at `http://localhost:3000`

### Build for Production

```bash
pnpm build
pnpm start
```

---

## 🧪 6. Running Tests

### Contract Tests

```bash
cd contracts
cargo test
```

Test individual contracts:

```bash
cargo test -p remitlock_escrow
cargo test -p remitlock_multisig
cargo test -p remitlock_arbitration
```

### Backend Tests

```bash
cd apps/api
npm test
```

Run with coverage:

```bash
npm run test:coverage
```

### Oracle Tests

```bash
cd oracle
npm test
```

### Frontend Tests

```bash
cd apps/web
npm test
```

Run E2E tests (requires running backend, oracle, and deployed contracts):

```bash
npm run test:e2e
```

### Integration Tests

From project root:

```bash
npm run test:integration
```

---

## 🌍 Network Configuration

### Testnet

- **Network Passphrase:** `Test SDF Network ; September 2015`
- **RPC URL:** `https://soroban-testnet.stellar.org:443`
- **Horizon URL:** `https://horizon-testnet.stellar.org`
- **Friendbot:** `https://friendbot.stellar.org`

### Contract Addresses (Testnet)

- **Escrow Contract:** `CXXXXXX...` *(Update after deployment)*
- **Multi-sig Contract:** `CXXXXXX...` *(Update after deployment)*
- **Arbitration Contract:** `CXXXXXX...` *(Update after deployment)*
- **USDC Token:** `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA`

---

## ⚙️ Protocol Parameters

| Parameter | Default Value | Description |
|---|---|---|
| Platform Fee | 50 bps (0.5%) | Fee deducted from released funds |
| Default Timelock | 604,800s (7 days) | Lock period before unilateral release is possible |
| Arbitration Window | 259,200s (3 days) | Time window for dispute resolution after declaration |
| Oracle Threshold | 3 | Minimum oracle votes required to resolve a dispute |
| Milestone Deadline Alert | 24 hours | Advance notice sent before a milestone deadline |
| Max Milestones per Escrow | 10 | Maximum number of milestones per contract |

---

## 🔄 Escrow Lifecycle

```
  CLIENT DEPOSITS FUNDS
          │
          ▼
  ┌───────────────────┐
  │   ESCROW ACTIVE   │  ◄── Funds locked, milestones defined
  └───────────────────┘
          │
     Milestone due
          │
    ┌─────┴─────┐
    │           │
 Both sign   Dispute
 release     declared
    │           │
    ▼           ▼
 FUNDS      ARBITRATION
 RELEASED   WINDOW OPENS
            │
      ┌─────┴──────┐
      │            │
  Oracle        Timeout
  resolves      (no resolution)
      │            │
      ▼            ▼
  PAYOUT TO    FUNDS
  WINNER       RETURNED
```

1. **Deposit** — Client deposits USDC or a supported fiat anchor into the escrow contract, defining milestones, amounts, and deadlines.
2. **Milestone Tracking** — The contract's persistent storage tracks the state of each milestone (pending, submitted, approved, disputed). Transient storage handles intermediate state updates efficiently without excessive ledger writes.
3. **Worker Submission** — Freelancer marks a milestone as complete. The contract moves it to an approval-pending state and starts the review window.
4. **Mutual Release** — If both client and worker sign the release transaction, the multi-sig contract unlocks and transfers the milestone funds immediately, regardless of the timelock.
5. **Timelock Expiry** — If the client does not respond within the timelock window after a worker submission, funds are automatically released to the worker.
6. **Dispute Declaration** — Either party can declare a dispute on an active milestone, pausing all fund movement and opening the arbitration window.
7. **Oracle Arbitration** — Designated arbitrators review the dispute off-chain and submit signed resolution votes to the arbitration contract. Once the oracle threshold is met, the contract executes the resolution automatically.
8. **Timeout Refund** — If the arbitration window closes without reaching oracle consensus, funds are returned to the client as a safe default.

---

## 👥 Supported Roles

| Role | Capabilities |
|---|---|
| **Client** | Create escrow, deposit funds, approve milestones, sign early release, declare disputes |
| **Worker** | Submit milestone completion, sign early release, declare disputes |
| **Arbitrator** | Submit dispute resolution votes via oracle service |
| **Admin** | Update protocol parameters, register arbitrators, pause contracts in emergency |

---

## 🐛 Troubleshooting

### Contract Deployment Fails

**Error:** `insufficient balance`

```bash
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"
```

### Frontend Can't Connect to Wallet

**Error:** `Failed to connect wallet`

1. Confirm Freighter is installed and set to Testnet
2. Verify `NEXT_PUBLIC_STELLAR_NETWORK=testnet` in `.env.local`

### Milestone Release Not Triggering

**Error:** `TimelockNotExpired`

1. The timelock window has not yet elapsed since the worker's submission
2. Both parties can bypass the timelock by submitting mutual release signatures via the multi-sig contract
3. Check `default_timelock_seconds` set during initialization

### Dispute Not Resolving

**Error:** `OracleThresholdNotMet`

1. Confirm the oracle service is running and funded on testnet
2. Verify `ORACLE_THRESHOLD` in `oracle/.env` matches the value set during contract initialization
3. Check that enough registered arbitrators have submitted votes within the arbitration window

### Oracle Not Submitting Votes

**Error:** `Oracle feed timeout`

1. Confirm `ORACLE_SIGNER_SECRET` is set and the account is funded
2. Verify `ARBITRATION_CONTRACT_ID` matches the deployed contract
3. Check `ARBITRATION_POLL_INTERVAL_MS` — reduce if disputes are being missed

### Contract Build Fails

**Error:** `wasm32-unknown-unknown target not found`

```bash
rustup target add wasm32-unknown-unknown
```

### Tests Failing

**Error:** `Network connection error`

Ensure all three contracts are deployed and environment variables are correctly set across `apps/api/.env`, `oracle/.env`, and `apps/web/.env.local`.

---

## 📚 Documentation & Resources

- **Stellar Documentation:** [developers.stellar.org](https://developers.stellar.org/docs/build/smart-contracts)
- **Soroban Docs:** [soroban.stellar.org/docs](https://soroban.stellar.org/docs)
- **Stellar Anchors (fiat on/off ramps):** [developers.stellar.org/docs/anchoring-assets](https://developers.stellar.org/docs/anchoring-assets)
- **Contract Architecture:** [contracts/README.md](./contracts/README.md)
- **Oracle Design:** [oracle/README.md](./oracle/README.md)
- **Milestone State Machine:** [docs/milestones.md](./docs/milestones.md)
- **Dispute & Arbitration Guide:** [docs/arbitration.md](./docs/arbitration.md)
- **Soroban Examples:** [github.com/stellar/soroban-examples](https://github.com/stellar/soroban-examples)

---

## 🤝 Contributing

See our detailed [CONTRIBUTING.md](CONTRIBUTING.md) for coding standards (Rust/Soroban, TypeScript), Git workflow, naming conventions, and the full PR process.

---

## 🗺 Roadmap

### Current Phase (Q2 2026)
- ✅ Core escrow and milestone state machine contract
- ✅ Time-locked multi-sig release logic
- 🚧 Arbitration contract and oracle integration
- 🚧 Milestone tracking dashboard UI

### Next Phase (Q3 2026)
- Fiat anchor integrations (NGN, KES, PHP anchors)
- Dispute history and resolution analytics
- Arbitrator reputation scoring
- Mobile app (Flutter)
- Mainnet deployment

### Future
- DAO-governed arbitrator registry
- Recurring payment schedules
- Cross-chain escrow support
- Reputation-based reduced collateral requirements
- Advanced analytics for freelance platforms

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- Stellar Development Foundation for the Soroban platform
- Kleros and Aragon Court for pioneering decentralized arbitration concepts
- Stellar Anchor Network for fiat on/off ramp infrastructure
- Drips Wave for grants and support
- Open-source contributors and testers

---

## 📞 Support

Need help? Here's how to get support:

1. Check the [Troubleshooting](#-troubleshooting) section
2. Search [existing issues](https://github.com/your-org/remitlock/issues)
3. Open a [new issue](https://github.com/your-org/remitlock/issues/new) with detailed information
4. Join our [Discord community](https://discord.gg/remitlock) *(if available)*

---

**Built with ❤️ on Stellar**
