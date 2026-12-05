# OpenTrace
### Transparent Contributions. Accountable Funding. Verifiable Distributions.

**Every contribution counts. Every distribution is transparent.**

[Live Demo](https://opentrace-oregon.onrender.com) | [GitHub Repository](https://github.com/expertX221/BLOCKCHAIN)

---

## 🌍 Overview

Open-source projects depend on contributions from developers, designers, researchers, and participating organizations. However, recognizing individual contributions and distributing project funds fairly can be challenging.

**OpenTrace is a blockchain-powered contribution tracking and transparent fund distribution platform** designed to make this process more accountable, traceable, and efficient.

It provides a centralized platform where organizers can register projects, manage participating organizations and developers, assess contributions, calculate proposed payouts, and execute approved distributions through MetaMask and Ethereum smart contracts.

By combining AI-assisted assessment, backend-based distribution calculations, and blockchain-based settlement, OpenTrace creates a transparent workflow from contribution assessment to fund distribution.

> OpenTrace is a prototype for transparent contribution tracking and test-network payouts. It does not independently verify the accuracy of submitted contribution data.

## 🎯 Problem Statement

Traditional project funding and contribution management can face several challenges:

- **Lack of transparency:** Contributors may not have clear visibility into how funds are allocated.
- **Unclear contribution assessment:** Evaluating individual contributions can be subjective and inconsistent.
- **Centralized control:** Distribution decisions often depend entirely on organizers or administrators.
- **Limited traceability:** It can be difficult to independently review how approved funds were distributed.
- **Trust concerns:** Contributors may have limited ways to verify completed payouts.

## 💡 Our Solution

OpenTrace addresses these challenges through a structured contribution assessment and blockchain-based distribution system.

The platform enables organizers to:

1. Register projects and participating organizations.
2. Maintain developer profiles and contribution records.
3. Assess contributions and use AI-assisted analysis.
4. Generate proposed payout distributions through a trusted backend.
5. Review and approve distribution manifests.
6. Execute approved payouts through MetaMask and Ethereum Sepolia smart contracts.
7. Maintain an on-chain transaction trail for distribution activities.

## ⚙️ How OpenTrace Works

The platform follows a six-stage workflow:

**1. Project Registration**

Organizers create projects and register participating organizations and developers.

**2. Contribution Assessment**

Contribution information is recorded and evaluated to determine the proposed allocation for each participant.

**3. AI-Assisted Analysis**

A server-side Gemini integration assists with contribution analysis, providing additional intelligence to the assessment process.

**4. Distribution Calculation**

The Express backend calculates proposed payouts based on the submitted assessment data.

**5. Approval and Blockchain Execution**

The approved distribution is processed through MetaMask and the OpenTraceDistribution smart contract on Ethereum Sepolia.

**6. Transparent Settlement**

Blockchain transactions provide a verifiable record of the executed distributions, allowing users to inspect settlement activity on-chain.

## ✨ Key Features

| Feature | Description |
|---|---|
| Project Management | Register and manage multiple projects |
| Organization Management | Record participating organizations |
| Developer Profiles | Maintain contributor information |
| Contribution Assessment | Record and evaluate contributions |
| AI-Assisted Analysis | Gemini-powered contribution analysis |
| Automated Calculations | Backend-based proposed payout calculations |
| Manifest-Committed Payouts | Associate distributions with committed payout data |
| MetaMask Integration | Connect wallets and authorize blockchain transactions |
| Smart Contract Settlement | Execute approved distributions on Ethereum Sepolia |
| Data Persistence | Local JSON storage with optional Supabase integration |

## 🔗 Blockchain Architecture

OpenTrace uses Ethereum Sepolia to demonstrate transparent and verifiable fund distribution.

### Smart Contracts

**1. OpenTraceDistribution.sol**

The primary distribution contract supports:

- Distribution creation
- Fund deposits and escrow
- Distribution approval
- Payout execution
- Batch payouts
- Distribution cancellation
- Refunds of unused funds

It uses a manifest-committed payout workflow to associate a distribution with its approved payout data.

**2. OpenTraceTestToken.sol**

A custom ERC-20 test token called **OTINR** is included for demonstrating token-based transactions.

It is intended exclusively for test-network use and has no real monetary value.

### Blockchain Workflow

```text
Project & Developer Data
          |
          v
Contribution Assessment
          |
          v
Backend Payout Calculation
          |
          v
Distribution Manifest
          |
          v
Organizer Approval
          |
          v
       MetaMask
          |
          v
OpenTraceDistribution.sol
          |
          v
Ethereum Sepolia
          |
          v
Verifiable Transactions
```

**Why blockchain?**

- Provides a public record of executed transactions.
- Reduces dependence on private payout records.
- Enables independent inspection of on-chain settlement activity.
- Makes distribution execution more transparent.

Note: Blockchain verifies recorded transactions and contract execution, not the truthfulness of the original contribution assessments.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Backend | Node.js, Express, TypeScript |
| Blockchain | Solidity, Ethereum Sepolia |
| Wallet Integration | MetaMask, ethers.js |
| Database | Local JSON persistence, Supabase |
| AI Integration | Google Gemini API |
| Smart Contracts | OpenTraceDistribution, OpenTraceTestToken |

## 🏗️ Project Architecture

```text
OpenTrace
│
├── Frontend
│   ├── React Components
│   ├── Application Views
│   └── Reusable Hooks
│
├── Backend
│   ├── Express API
│   ├── Distribution Calculations
│   ├── Validation
│   └── Gemini Integration
│
├── Blockchain
│   ├── OpenTraceDistribution.sol
│   ├── OpenTraceTestToken.sol
│   └── MetaMask Integration
│
├── Data Layer
│   ├── Local JSON Store
│   └── Optional Supabase
│
└── Tests
    └── Automated Test Suite
```

## 🚀 Getting Started

### Prerequisites

Before running OpenTrace locally, ensure you have:

- Node.js and npm installed.
- MetaMask browser extension.
- An Ethereum Sepolia RPC connection.
- Sepolia test ETH for blockchain transactions.
- Optional Supabase credentials.
- Optional Google Gemini API key.

### Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/expertX221/BLOCKCHAIN.git
cd BLOCKCHAIN
```

**Step 2: Install dependencies**

```bash
npm install
```

**Step 3: Configure environment variables**

Create a `.env` file using `.env.example` as a reference.

```env
PORT=3000
APP_URL=http://localhost:3000

SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

OPEN_TRACE_GEMINI_API_KEY=
```

Keep all secret keys on the server. Never expose service-role credentials or Gemini API keys in frontend code.

**Step 4: Start the application**

```bash
npm run dev
```

The application starts using the Express backend and Vite frontend. The default development port is 3000.

## 📜 Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run lint` | Run TypeScript checks |
| `npm run test` | Execute automated tests |
| `npm run build` | Build the production frontend |
| `npm run preview` | Preview the production build |

Before deployment, run:

```bash
npm run lint
npm run test
npm run build
```

## 🔐 Security and Reliability

OpenTrace follows several important development practices:

- Sensitive API keys remain server-side.
- Distribution calculations and validation are handled by the backend.
- Browser-submitted information and AI-generated outputs are treated as untrusted input.
- Blockchain transactions require wallet authorization.
- Contract addresses and network configurations should be verified before transactions.
- Automated tests help identify regressions in application behavior.

For production deployments, shared persistent storage and distributed rate limiting should be used instead of relying on local JSON persistence and per-process request limits.

## 🧠 AI Integration

OpenTrace integrates Google Gemini through a server-side API.

AI-assisted analysis is designed to support the contribution assessment process.

The application uses `gemini-3.5-flash-lite` by default and implements local request pacing of five requests per minute per server process.

AI output is intended as decision-support information, not an independent verification of contribution authenticity or an automatic guarantee of fair payouts.

## 🗄️ Data Persistence

OpenTrace supports two persistence approaches:

**Local JSON Storage**
- Stores application data in `.data/opentrace-db.json`.
- Works without configuring an external database.
- Suitable for local development and demonstrations.

**Supabase Integration**
- Optional external database integration.
- Uses server-side credentials.
- Provides a foundation for shared data persistence.

For multi-instance deployments, use a shared persistence layer.

## 🔮 Future Scope

OpenTrace can be extended with:

- GitHub integration for retrieving contribution activity.
- More structured and objective contribution scoring.
- Multi-organizer approval mechanisms.
- Contributor dashboards with payout history.
- Real-time distribution tracking.
- Cross-project contributor analytics.
- Additional blockchain network support.
- Enhanced fraud detection and contribution verification.

## ⚠️ Important Disclaimer

OpenTrace is an experimental prototype developed to demonstrate transparent contribution tracking and blockchain-based payout settlement.

- All blockchain demonstrations use Ethereum Sepolia.
- OTINR is a test token with no monetary value.
- Contribution assessments depend on submitted information.
- AI-generated analysis may contain errors.
- Blockchain transactions do not independently establish whether a contribution is genuine or fairly valued.

Do not use the prototype to distribute real funds without appropriate security audits, operational safeguards, and legal review.

## 👥 Project Information

**Project:** OpenTrace  
**Category:** Blockchain | FinTech | AI  
**Network:** Ethereum Sepolia  
**Purpose:** Transparent contribution tracking and fund distribution

---

### Every contribution deserves recognition. Every distribution deserves transparency.

**OpenTrace — Making project funding more accountable, one contribution at a time.**
