# OpenTrace
### Transaction Archaeology for Open-Source Ecosystems
**Follow the money. Find the neglected dependency. Prove it with evidence.**

[Live Demo](https://opentrace-oregon.onrender.com) | [GitHub Repository](https://github.com/expertX221/BLOCKCHAIN)

Built by **Team THE CONSORTIUM** for **Clash of Commits** (IEEE RAS VIT Chennai) · Problem Statement **PS-BLK-03: Transaction Archaeology**

---

## 🌍 Overview

Modern software stands on open-source projects, yet funding rarely reaches the ones everything depends on. A tiny library can sit under thousands of applications while its maintainers are unpaid. Grants, treasury wallets and on-chain transfers exist, but they are scattered across GitHub, package registries, block explorers and grant portals, and nobody can easily connect them.

**OpenTrace is an economic intelligence engine that traces grants, treasuries, contributors and critical dependencies across an open-source ecosystem.** It joins four evidence streams into one explorable graph and answers a question no single source can:

> *Which critical dependencies are underfunded, who is funding (or not funding) them, and what happens if their maintainers walk away?*

Every claim in OpenTrace carries a **provenance label**, so a reader always knows whether a fact was proven on-chain, taken from a primary source, or inferred.

> OpenTrace is a hackathon prototype. It reports what its data sources say; it does not independently verify that those sources are correct.

## 🎯 Problem Statement (PS-BLK-03)

Open-source funding is hard to audit:

- **Money is invisible.** Treasury wallets and grant payouts are not linked to the repositories they are meant to support.
- **Dependencies hide risk.** A project can be critical to the ecosystem and still receive almost nothing.
- **Evidence is fragmented.** Repo activity, package graphs, wallet transfers and grant records live in different places.
- **Claims are unlabeled.** It is rarely clear what is verified and what is guesswork.

## 💡 Our Solution

OpenTrace builds a traceable economic map of an ecosystem:

1. **Search** any project in the ecosystem.
2. **Import its dependency graph** to see what it relies on.
3. **Link treasury wallets** to the project and pull their **EVM transfers**.
4. **Trace a grant** from source to recipient to the repositories it funded.
5. **Label every fact** with its provenance.
6. **Surface underfunded critical dependencies** by combining importance with funding received.
7. **Simulate a counterfactual** (what if this maintainer leaves?) to estimate maintenance risk.
8. **Export an evidence-linked report** where each finding points back to its proof.

## 🏷️ Provenance Labels

Every node, edge and finding in OpenTrace is tagged:

| Label | Meaning | Example |
|---|---|---|
| **On-chain verified** | Confirmed by a blockchain transaction anyone can inspect | A treasury wallet sent 2.5 ETH to a maintainer address (tx hash shown) |
| **Source verified** | Taken directly from a primary source such as a repo, registry or official grant record | `lodash` listed as a dependency in a `package.json` |
| **Inferred** | Derived by OpenTrace using heuristics or matching, not directly proven | A wallet linked to a project because its ENS name matches the org |

Inferred data is always visually distinct and never presented as fact.

## ⚙️ How OpenTrace Works

```text
 GitHub repos ─┐
 Package deps ─┼─►  Evidence Normalizer  ─►  Ecosystem Graph  ─►  Analysis  ─►  Evidence Report
 Wallet txns  ─┤     (provenance labels)     (projects, wallets,   (funding gap,
 Grants data  ─┘                              grants, people)       risk simulation)
```

| Stage | What happens | Evidence source |
|---|---|---|
| 1. Project discovery | Search and select a project | GitHub repository data |
| 2. Dependency import | Build the dependency graph | Package manifests / registries |
| 3. Treasury linking | Connect treasury wallets and fetch EVM transfers | Blockchain transactions |
| 4. Grant tracing | Follow funds from grant to recipient to repo | Grant and provenance records |
| 5. Gap detection | Rank dependencies by criticality vs. funding | Combined graph |
| 6. Counterfactual | Simulate loss of a maintainer and show impact | Graph + contributor data |
| 7. Reporting | Produce a report with links to every piece of evidence | All of the above |

## ✨ Key Features

| Feature | Description |
|---|---|
| Project Search | Find and open any project in the ecosystem |
| Dependency Graph | Interactive graph of what a project depends on |
| Treasury Wallet Linking | Attach wallets to projects and view EVM transfers |
| Grant Tracing | Follow a grant end to end across wallets and repos |
| Provenance Labels | On-chain verified / Source verified / Inferred on every fact |
| Underfunded Dependency Finder | Highlights critical dependencies with little or no funding |
| Maintenance-Risk Simulation | Counterfactual: "what if this contributor leaves?" |
| Evidence-Linked Report | Exportable report; every finding links to its source |
| Demo Mode | Full workflow runs on bundled demo data, no backend needed |

## 🔍 Demo Walkthrough

Follow this path to see the full scenario:

1. **Search** for a project from the home screen.
2. **Open its dependency graph** and spot the most-depended-on packages.
3. **Open the treasury view** to see linked wallets and their EVM transfers.
4. **Trace a grant** and watch it flow to the repositories it funded.
5. **Check provenance labels** on each link to see what is proven vs. inferred.
6. **Open the Underfunded Dependencies panel** to find the critical project that is missing funding.
7. **Run the counterfactual**: remove a key maintainer and view the change in risk.
8. **Generate the report** and follow any finding back to its evidence.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Node.js, Express, TypeScript |
| Blockchain data | EVM chains via ethers.js and public RPC / explorer data |
| Data modules | GitHub repo data, package dependency data, wallet transactions, grants and provenance evidence |
| Storage | Local JSON, optional Supabase free tier |
| Analysis | Rule-based scoring (primary); optional free-tier LLM summaries |

**Built within the challenge rules:** zero cost, free and open-source tooling only, no paid APIs, hosting or AI.

## 🏗️ Project Architecture

```text
OpenTrace
├── Frontend          Search, graph, treasury, grant trace, risk simulation, report
├── Backend API       Express endpoints, one per data module
│   ├── T1  GitHub repository data
│   ├── T2  Package dependencies
│   ├── T3  Blockchain transactions and wallets
│   └── T4  Grants and provenance evidence
├── Analysis layer    Funding-gap ranking, counterfactual simulation, report builder
├── Data layer        Local JSON demo data, optional Supabase
└── Tests             Automated test suite
```

The frontend runs on **demo data first**, so every screen works before any backend is connected. Each module can then be switched to its live endpoint independently.

## 🚀 Getting Started

### Prerequisites
- Node.js and npm
- (Optional) a free EVM RPC endpoint for live wallet data
- (Optional) free Supabase project

### Install and run

```bash
git clone https://github.com/expertX221/BLOCKCHAIN.git
cd BLOCKCHAIN
npm install
npm run dev
```

Open `http://localhost:3000`. The app starts in **demo mode** with no configuration.

### Environment variables (optional, for live data)

```env
PORT=3000
APP_URL=http://localhost:3000

SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# Optional: free-tier LLM summaries. The app works without it.
OPEN_TRACE_GEMINI_API_KEY=
```

Keep all secret keys on the server and never expose them in frontend code.

## 📜 Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run lint` | Run TypeScript checks |
| `npm run test` | Run automated tests |
| `npm run build` | Build the production frontend |
| `npm run preview` | Preview the production build |

## 🔐 Trust, Security and Limits

- Provenance labels are mandatory: nothing is shown without one.
- Inferred links are visually separated from verified ones.
- Browser input and any AI-generated text are treated as untrusted.
- Secrets stay server-side.
- Blockchain data proves a transfer happened, not why it happened or who truly controls a wallet.
- Risk scores and counterfactuals are estimates for decision support, not predictions.

For production use, replace local JSON with shared storage and add distributed rate limiting.

## 🔮 Future Scope

- More chains and L2 networks.
- Automated wallet-to-project attribution with confidence scores.
- Continuous monitoring and alerts for newly underfunded critical dependencies.
- Funder dashboards showing the real downstream impact of a grant.
- Community-submitted evidence with reviewer workflows.

## ⚠️ Disclaimer

OpenTrace is an experimental hackathon prototype. Demo data is illustrative. Inferred relationships may be wrong. Do not rely on it for real funding decisions without independent verification.

## 👥 Team

**Team:** THE CONSORTIUM · **Event:** Clash of Commits, IEEE RAS VIT Chennai
**Problem Statement:** PS-BLK-03 Transaction Archaeology
**Category:** Blockchain | Open Source | Economic Intelligence

---

### Follow the money. Protect what everything depends on.
