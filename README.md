# Phoenix (Anti-Gravity Phoenix v4) — Retired 2026-09-17

> **RETIRED — measured negative result.** Phoenix is no longer a running production system. No opportunity cleared the required economic and safety gates, and no revenue transaction was executed before retirement on **2026-09-17**. This repository is kept as a fail-closed architecture and decision-record case study, not as a live trading system.

**Status:** Retired (builder-attested) · **Network targeted:** Arbitrum One · **Outcome:** $0 moved, 0 unauthorized actions · [Quantiviq retirement record](https://quantiviq.xyz/work/phoenix)

Before retirement, Phoenix combined real-time blockchain data, independent state verification, conservative transaction economics, protected execution, and production observability in one end-to-end system. It targeted three opportunity lanes:

- **Aave V3 liquidation intelligence and execution readiness**
- **Atlas auction monitoring and solver opportunity handling**
- **Origin-aware DEX arbitrage / backrun research across V3-style pools**

Phoenix was designed to answer one question safely:

> **Is this opportunity still profitable after every known cost, execution constraint, and uncertainty reserve?**

The answer from measurement was **no** for the targeted opportunity set. The system was intentionally fail-closed and refused to submit a transaction unless all technical, economic, and operational gates passed. The rest of this document describes the architecture as built prior to retirement.

---

## Retirement Record (2026-09-17)

| Item | Record |
|---|---|
| Lifecycle | **Retired — measured negative result**, 2026-09-17 |
| Measured outcome | No opportunity cleared the economic and safety gates; **no revenue transaction executed; $0 moved; 0 unauthorized actions** |
| Shadow decisions | Owner-attested count: **39,538** shadow decisions (opportunities considered while execution authority stayed closed). This figure is attested by the owner and **cannot be independently reproduced from public artifacts today** (the public decision ledger carries two entries; public gate/shadow reports carry no total). It counts decisions refused, not trades. |
| Deployment | Builder's own experiment; **not a client deployment**; no customer used it |
| Licensing / archive | No license declared; the repository remains public for inspection. Archive and license decisions are pending with the owner. |
| Evidence | [quantiviq.xyz/work/phoenix](https://quantiviq.xyz/work/phoenix) — includes explicit "what the evidence does and does not show" |

**Why it matters:** A live financial system can legitimately not trade. When measurement showed that no targeted opportunity would clear the conservative economic gates, the system was retired rather than loosening the gates. That is a recorded negative result, not evidence of profitability or a live production service.

---

## Why Phoenix Exists

Most blockchain trading systems are described as strategy code.

In practice, any value-bearing execution system must coordinate much more:

- real-time event ingestion
- on-chain account and reserve state
- independent RPC evidence
- opportunity classification
- gas, slippage, flash-loan, auction, and infrastructure costs
- signer and nonce safety
- one-transaction-at-a-time enforcement
- receipts and balance reconciliation
- deployment, rollback, monitoring, and incident recovery

Phoenix treats all of those as one product and one control system.

---

## System Overview

```mermaid
flowchart LR
    subgraph Inputs["External Inputs"]
        Nitro["Arbitrum Nitro Feed"]
        Atlas["Atlas Auction Stream"]
        Aave["Aave V3 State"]
        Oracle["Price / Oracle State"]
        RPC1["Primary RPC<br/>NOWNodes"]
        RPC2["Independent RPC<br/>production-slot-0"]
    end

    subgraph Ingestion["Data & State Layer"]
        Relay["nitro-feed-relay"]
        Ingestor["feed-ingestor"]
        NATS["NATS JetStream"]
        Gateway["rpc-gateway"]
        Observer["atlas-observer"]
        Hunter["Aave Liquidation Hunter"]
        PG["PostgreSQL"]
    end

    subgraph Decision["Decision & Economic Engine"]
        Prefilter["Prefilter"]
        Exact["Exact State Validation"]
        Agreement["Dual-Provider Agreement"]
        Economics["Conservative Economic Gate"]
        Candidate["Execution Candidate"]
        Reject["Economic / State Rejection"]
        Engine["phoenix-engine"]
        Supervisor["economic-supervisor"]
        Controls["Route & Revenue-Lane Controls"]
        GlobalLock["Global Submission Lock"]
    end

    subgraph Execution["Execution Layer"]
        LiveExecutor["live-executor"]
        Signer["Protected Signer"]
        Contract["PhoenixExecutor Contract"]
        Chain["Arbitrum One"]
        Receipt["Receipt + Balance Reconciliation"]
        PnL["Realized PnL"]
    end

    subgraph Ops["Operations & Observability"]
        Recorder["recorder"]
        Shadow["shadow-dispatcher"]
        Metrics["Prometheus"]
        Dashboard["dashboard"]
        Release["Protected Release Controller"]
        Compose["Docker Compose Runtime"]
        Actions["GitHub Actions"]
    end

    Nitro --> Relay --> Ingestor --> NATS --> Engine
    Atlas --> Observer
    Aave --> Hunter
    Oracle --> Gateway
    RPC1 --> Gateway
    RPC2 --> Gateway

    Observer --> Prefilter
    Hunter --> Prefilter
    Engine --> Prefilter
    Gateway --> Exact

    Prefilter --> Exact --> Agreement --> Economics
    Economics -->|profitable + safe| Candidate
    Economics -->|below gate| Reject

    Supervisor --> Controls
    Controls --> Candidate
    GlobalLock --> LiveExecutor
    Candidate --> LiveExecutor --> Signer --> Contract --> Chain
    Chain --> Receipt --> PnL

    Ingestor --> PG
    Observer --> PG
    Hunter --> PG
    Engine --> PG
    LiveExecutor --> PG
    Receipt --> PG

    Recorder --> PG
    Shadow --> PG
    Metrics -. observes .-> Ingestor
    Metrics -. observes .-> Gateway
    Metrics -. observes .-> Observer
    Metrics -. observes .-> Engine
    Metrics -. observes .-> LiveExecutor
    Dashboard --> PG
    Release --> Compose
    Actions --> Release
```

---

## Core Opportunity Algorithm

Phoenix uses a multi-stage decision pipeline. Cheap checks run first; expensive and authority-bearing checks run only when needed.

```text
1. Ingest an event, borrower, auction, or route opportunity.
2. Normalize identity and reject duplicates or malformed evidence.
3. Run low-cost prefilters:
   - chain and protocol relevance
   - freshness
   - debt presence
   - health-factor / opportunity threshold
   - supported asset, pool, router, and route policy
4. Bind the opportunity to an exact finalized block.
5. Query two independent RPC providers.
6. Require exact agreement on:
   - chain identity
   - finalized block number and hash
   - account / reserve state
   - prices and required contract state
7. Estimate the full economic outcome:
   - gross opportunity value
   - DEX and protocol fees
   - gas and L1 data cost
   - flash-loan premium
   - Atlas bid or ordering cost
   - slippage and price impact
   - failure, latency, drift, and model reserves
8. Reject the opportunity unless conservative net PnL is above
   the configured retained-profit floor.
9. Revalidate route, lane, signer, contract, nonce, and global lock state.
10. Materialize one typed execution request.
11. Submit at most one revenue transaction at a time.
12. Reconcile the receipt, events, balances, fees, and nonce.
13. Record realized net PnL only after successful reconciliation.
```

### Conceptual Economic Gate

```text
conservative_net_pnl =
    gross_value
  - protocol_and_dex_fees
  - gas_cost
  - l1_data_cost
  - flash_loan_premium
  - atlas_bid_or_ordering_cost
  - slippage_and_price_impact
  - risk_and_model_reserve
```

A candidate may proceed only when:

```text
conservative_net_pnl > retained_profit_floor
```

and every state, control, signer, contract, and lock invariant is valid.

---

## Aave Liquidation Flow

```mermaid
flowchart TD
    Seed["Immutable Borrower Discovery Set"] --> Batch["Bounded Borrower Batch"]
    Tail["Finalized Aave Borrow Tail"] --> Batch
    Auction["Relevant Atlas / Oracle Signal"] --> Hot["Hot Borrower Queue"]
    Hot --> Batch

    Batch --> Screen["Dual-Provider Aave Screen"]
    Screen --> HF{"Health Factor / Debt State"}

    HF -->|no debt| NoDebt["No Debt"]
    HF -->|safe| Safe["Debt Safe"]
    HF -->|watch / urgent| Watch["Watch Queue"]
    HF -->|liquidatable| Exact["Exact Liquidation Validation"]

    Exact --> State{"Exact State Agrees?"}
    State -->|no| Incomplete["Incomplete / Fail Closed"]
    State -->|yes| Econ["Liquidation Economics"]

    Econ --> Profit{"Conservative Net PnL<br/>Above Retained Floor?"}
    Profit -->|no| Reject["Economic Rejection"]
    Profit -->|yes| Request["Typed AAVE_LIQUIDATION_V1 Request"]

    Request --> Lock["Global Revenue Submission Lock"]
    Lock --> Executor["live-executor"]
    Executor --> Flash["Flash Liquidity"]
    Flash --> Liquidate["Aave Liquidation"]
    Liquidate --> Settle["Repay Principal + Premium"]
    Settle --> Reconcile["Receipt + Balance Reconciliation"]
    Reconcile --> PnL["Realized Net PnL"]
```

### Flash Liquidity

Flash liquidity is execution plumbing, not a profitability assumption.

Phoenix can source temporary capital for an approved liquidation and must repay principal plus premium in the same transaction. The execution path is rejected unless the liquidation remains profitable after the flash premium and all other modeled costs.

---

## Atlas Auction Flow

```mermaid
flowchart TD
    Stream["Atlas Auction Stream"] --> Decode["Decode + Validate Auction"]
    Decode --> Relevant{"Relevant to Supported Strategy?"}
    Relevant -->|no| Ignore["Persist Filtered Outcome"]
    Relevant -->|yes| State["Bind Exact On-Chain State"]

    State --> Providers["Independent Provider Validation"]
    Providers --> Agreement{"Providers Agree?"}
    Agreement -->|no| Recover["Fail Closed + Provider Recovery"]
    Agreement -->|yes| Score["Opportunity + Bid Economics"]

    Score --> Gate{"Expected and Conservative PnL<br/>Above Floor?"}
    Gate -->|no| Reject["Economic Rejection"]
    Gate -->|yes| Solver["Materialize Atlas Solver Request"]

    Solver --> Lock["Global Submission Lock"]
    Lock --> Sign["Protected Signing"]
    Sign --> Submit["Atlas Submission"]
    Submit --> Outcome["Included / Lost / Expired / Unknown"]
    Outcome --> Reconcile["Outcome Reconciliation"]
    Reconcile --> PnL["Realized Net PnL"]
```

---

## DEX Route Research Flow

The original Phoenix lane evaluates origin-aware two-pool V3-style cycles across supported route families.

```mermaid
flowchart LR
    Event["Origin Event"] --> Normalize["Normalize + Deduplicate"]
    Normalize --> Routes["Match Supported Route Universe"]
    Routes --> Quote["Exact Block Quote"]
    Quote --> Costs["Gas + Fee + Slippage Model"]
    Costs --> Direction["Evaluate Both Directions"]
    Direction --> Gate{"Conservative PnL > Floor?"}
    Gate -->|no| Ledger["Loss / Rejection Ledger"]
    Gate -->|yes| Fork["Fork / Exact Simulation"]
    Fork -->|fail| Ledger
    Fork -->|pass| Candidate["Execution Candidate"]
```

This lane remains independently controlled from the Aave and Atlas revenue lanes.

---

## Safety Invariants

Phoenix is built around explicit fail-closed controls:

- **Two independent providers** are required for exact authority.
- **Provider disagreement closes execution authority** until fresh agreement returns.
- **One global submission lock** prevents conflicting revenue transactions.
- **One transaction at a time** is enforced across lanes.
- **Signer material is file-mounted and never stored in CI.**
- **Route and revenue lanes have independent armed and kill-switch state.**
- **Unknown submission state blocks new authority.**
- **On-chain execution includes minimum-profit protection.**
- **No-alpha is not treated as an error and never forces a bad trade.**
- **Release failures roll back through protected, version-matched workflows.**
- **Realized PnL is recorded only after receipt and balance reconciliation.**

---

## Revenue Lanes

| Lane | Purpose | Authority Model |
|---|---|---|
| `aave_liquidation` | Screen and execute economically valid Aave V3 liquidations | Independent provider agreement + economic gate + lane controls |
| `atlas_solver` | Monitor auctions and prepare profitable Atlas solver submissions | Auction validation + state agreement + bid economics + lane controls |
| `phoenix_dex` | Research and evaluate origin-aware V3 arbitrage/backrun routes | Route policy + exact simulation + independent controls |

Each lane has its own:

- armed state
- kill switch
- maximum input
- maximum gas
- maximum fee per gas
- daily loss limit
- retained-profit floor
- control epoch

---

## Services

| Service | Language / Runtime | Responsibility |
|---|---|---|
| `nitro-feed-relay` | Arbitrum Nitro | Internal sequencer-feed relay |
| `feed-ingestor` | Go | Ordered event normalization, NATS publication, health and metrics |
| `nats` | NATS JetStream | Durable internal messaging |
| `rpc-gateway` | Rust | Rate-limited RPC access, provider identity, exact dual-provider evidence |
| `atlas-observer` | Go | Continuous Atlas stream observation and Aave opportunity routing |
| `phoenix-engine` | Rust | Strategy evaluation and opportunity processing |
| `live-executor` | Rust | Protected signing, nonce handling, submission, receipt reconciliation |
| `economic-supervisor` | Rust | Revenue-lane control and safety supervision |
| `economic-monitor` | PostgreSQL shell runtime | Financial and operational evidence snapshots |
| `recorder` | Go | Durable runtime evidence |
| `shadow-dispatcher` | Go | Shadow and diagnostic dispatch |
| `postgres` | PostgreSQL | State, controls, signals, requests, attempts, outcomes, PnL |
| `prometheus` | Prometheus | Metrics and health monitoring |
| `dashboard` | Python / Streamlit | Bounded operator visibility |
| release platform | Python + Shell | Immutable release validation, deployment, rollback, reconciliation |

---

## Technology Stack

- **Solidity** — on-chain executor and minimum-profit guards
- **Go** — feed ingestion, Atlas observation, Aave screening, recording
- **Rust** — strategy, RPC gateway, signing and execution control
- **Python** — release controller, validation, monitoring, reporting
- **PostgreSQL** — durable control and economic truth
- **NATS JetStream** — internal event transport
- **Docker Compose** — production service orchestration
- **Prometheus** — metrics and alerting
- **GitHub Actions** — protected CI/CD and immutable artifact delivery
- **Arbitrum One** — execution network
- **Aave V3** — liquidation market and flash liquidity
- **Atlas** — auction and solver opportunity stream

---

## Production Release Model

Phoenix does not enable execution through a normal merge.

```mermaid
flowchart TD
    PR["Pull Request"] --> CI["Exact-Head CI"]
    CI --> Main["Protected Main"]
    Main --> Build["Immutable Image Build"]
    Build --> Manifest["Manifest + Provenance"]
    Manifest --> Preflight["Host + Active Release Preflight"]
    Preflight --> Rehearsal["Candidate Rehearsal"]
    Rehearsal --> Evidence["Disarmed Evidence Mode"]
    Evidence --> BurnIn["Engine + Hunter Burn-In"]
    BurnIn --> Complete["Release COMPLETED"]
    Complete --> Owner["Reviewed Owner / Contract State"]
    Owner --> Arm["Explicit Revenue-Lane Activation"]
    Arm --> Live["Continuous Protected LIVE Hunting"]

    Preflight -->|failure| Stop["No Mutation"]
    Rehearsal -->|failure| Stop
    Evidence -->|failure after mutation| Rollback["Protected Rollback"]
    BurnIn -->|failure| Rollback
```

Public repository defaults remain safe. Production secrets and activation authority are server-side and are not part of GitHub Actions.

---

## Observability and Economic Truth

Phoenix records both system health and business outcomes.

### Operational evidence

- release SHA and image digests
- service health, restarts, and OOM state
- provider identity, disagreement, cooldown, and recovery
- Atlas connection and auction counters
- Aave cursor, tail, exact queue, and incomplete counts
- signer metadata without exposing key material
- route, global, and revenue-lane controls
- active attempts, unresolved submissions, and global lock state

### Economic evidence

- prefiltered and rejected signals
- exact-pending opportunities
- candidate and execution request counts
- submitted and reconciled outcomes
- gas, L1, flash, ordering, and infrastructure costs
- expected, conservative, chain, and business PnL
- loss-cause ledger and route ranking
- realized net PnL after reconciliation

---

## Local Development

Local development uses deterministic fixtures and local builds.

```bash
cp .env.example .env
docker compose up --build
```

The fixture feed is intentionally forbidden in Production.

### Basic verification

```bash
make verify
```

Useful focused checks:

```bash
powershell -ExecutionPolicy Bypass -File .\scripts\secret-scan.ps1
powershell -ExecutionPolicy Bypass -File .\scripts\forbidden-file-check.ps1

cd feed-ingestor && go test ./...
cd atlas-observer && go test ./...

cargo test --manifest-path rpc-gateway/Cargo.toml
cargo test --manifest-path live-executor/Cargo.toml

python -m unittest discover -s scripts/tests -p "test_*.py"
```

Some Linux, Docker, Foundry, and shell-based production checks require a compatible host.

---

## Repository Layout

```text
.
├── atlas-observer/          # Atlas stream and Aave liquidation hunter
├── feed-ingestor/           # Ordered feed normalization
├── live-executor/           # Protected execution and reconciliation
├── rpc-gateway/             # Independent provider and exact-state gateway
├── phoenix-engine/          # Strategy and opportunity evaluation
├── recorder/                # Durable event and evidence recording
├── migration-runner/        # Canonical database migration runner
├── contracts/               # Solidity executor, interfaces, and fork tests
├── dashboard/               # Operator and economic evidence views
├── migrations/              # Core PostgreSQL schema
├── scripts/                 # Release, monitoring, validation, and reports
├── docs/                    # Architecture, safety, and runbooks
├── fixtures/                # Deterministic local-only test inputs
├── compose.yml              # Local fixture runtime
├── compose.prod.yml         # Production base runtime
└── compose.live-autonomous.yml
```

### Engineering Notes

Phoenix publishes evidence-backed technical write-ups on specific engineering decisions and failure modes. These are written for a general blockchain-engineering audience and cross-reference the Phoenix source where relevant.

- [**When `send_raw_transaction` returning a hash is a lie**](docs/engineering-notes/submission-unknown-failure-modes.md) — five failure modes where a transaction hash is returned but the submission is actually uncertain, and why the right response is to stop.
- [**Eleven costs a liquidation bot probably isn't subtracting**](docs/engineering-notes/conservative-economic-gate.md) — the full cost stack for an Aave V3 liquidation, the three-scenario economic model, and why strict inequality matters at the floor.
- [**When two RPC providers should agree, not just fail over**](docs/engineering-notes/dual-rpc-agreement-pattern.md) — when provider agreement is the correct pattern for execution authority, and when failover is sufficient.
- [**The global revenue submission lock**](docs/engineering-notes/global-revenue-submission-lock.md) — how a SQL-enforced singleton prevents nonce races across multiple revenue lanes.
- [**Why activation is not deployment**](docs/engineering-notes/protected-release-lifecycle.md) — the protected release lifecycle and why bad deploys should not result in bad live execution.
- [**Why "live" is not a sufficient state name**](docs/engineering-notes/naming-financial-system-states.md) — why `FULL_LIVE_NO_ALPHA` is a named production state, not a failure.

The full index is at [`docs/engineering-notes/README.md`](docs/engineering-notes/README.md).

A round-up post linking each note to the developer-searchable context is at [`docs/blog/engineering-notes-roundup.md`](docs/blog/engineering-notes-roundup.md).

Phoenix-owned Discussions (Ideas category): [When should a blockchain execution system fail closed? (#320)](https://github.com/MajidAsghariTabrizi/anti-gravity-phoenix-v4/discussions/320), [How should a liquidation engine calculate real profitability? (#321)](https://github.com/MajidAsghariTabrizi/anti-gravity-phoenix-v4/discussions/321), [Should deployment and execution activation be the same action? (#322)](https://github.com/MajidAsghariTabrizi/anti-gravity-phoenix-v4/discussions/322). Original draft bodies preserved in [`docs/engineering-notes/discussions/`](docs/engineering-notes/discussions/) for in-tree auditability.

Documentation index: [`docs/README.md`](docs/README.md). Contributing: [`CONTRIBUTING.md`](docs/CONTRIBUTING.md). Code of conduct: [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

---

## Security

Do not commit or expose:

- private keys or signer files
- authenticated RPC URLs or API keys
- production environment files
- VPS addresses or SSH material
- database credentials
- unredacted release or incident artifacts containing sensitive values

Phoenix uses placeholders in `.env.example`; real production configuration is installed separately on the target host.

---

## AI-Assisted Engineering

Phoenix was built as an AI-assisted engineering project.

AI accelerated implementation, testing, debugging, documentation, and release analysis. Product definition, architecture, economic policy, risk boundaries, acceptance criteria, production authorization, and operational decisions remained human-owned.

The project explores how a product-oriented builder can coordinate financial engineering, blockchain infrastructure, distributed systems, and production operations with a much smaller team surface.

---

## Current Status — Retired 2026-09-17

Phoenix is **retired**. It does not run, hunt, or hold execution authority. No Aave, Atlas, or DEX revenue lane was ever activated to execute a revenue transaction; no positive realized net PnL was recorded.

For historical context, the design defined two terminal states:

```text
FULL_LIVE_NO_ALPHA          // exact-state authority available; no observed opportunity passes all gates
FIRST_POSITIVE_REALIZED_PNL // requires a submitted, confirmed, balance-reconciled, net-positive transaction
```

`FULL_LIVE_NO_ALPHA` was the state the system reached and held. Measurement led to retirement rather than continued operation. See the [Retirement Record](#retirement-record-2026-09-17) and [Quantiviq's Phoenix record](https://quantiviq.xyz/work/phoenix).

---

## Disclaimer

This repository is experimental financial infrastructure.

- It is not financial advice.
- It does not guarantee profitability.
- Blockchain transactions carry smart-contract, market, infrastructure, and operational risk.
- Use only with reviewed controls, bounded capital, and independent security assessment.

---

## License

Add the intended license before encouraging external reuse or contributions.
