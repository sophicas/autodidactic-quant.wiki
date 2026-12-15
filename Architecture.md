# Architecture

Autodidactic Quant combines a role-filtered Python toolkit with reference guides for research workflow, market rules, methods, and decision ownership.

## Research flow

RD scopes and dispatches the question. RA develops the hypothesis; DE supplies dated inputs; QR freezes the comparison; QD implements and replays it; MV reviews the evidence independently. A supported trading claim proceeds to PM for portfolio comparison and RM for exposure review. PM records paper-book starts and restarts; QD operates and reconciles the approved version; RM monitors risk and can pause it. PRA prepares audience-cleared reports.

## Code map

| Area | Responsibility |
|---|---|
| `scripts/registry.toml`, `scripts/__main__.py` | Register operations and expose the JSON CLI: `list`, `describe`, `run`, and `replay` |
| `scripts/core/` | Contracts, dispatch, scope, handoff validation, performance, and replay |
| `scripts/data/`, `scripts/research/` | Point-in-time releases and quality; hypothesis, experiment, sample, and inference methods |
| `scripts/markets/`, `scripts/execution/` | Instrument terms, lifecycle, event simulation, fills, cash, and ledgers |
| `scripts/validation/` | Audits and independent reconstruction of market and ledger evidence |
| `scripts/portfolio/`, `scripts/risk/` | Funding, portfolio comparisons, allocation, limits, stress, and exit capacity |
| `scripts/reporting/` | Confidence summaries, metrics, and offline HTML reports |
| `scripts/memory/`, `scripts/workflow.py` | SQLite memory layers, task checkpoints, released receipts, and scoped retrieval |
| `scripts/control/` | Offline custodian desk, actor identities, grants, frozen jobs, signed requests, and audit |
| `references/` | Role runbooks, market profiles, methods, workflow, and memory architecture |

`scripts/registry.toml` maps each operation to its callable, role, input contract, supported markets and horizons, and version. The CLI validates that contract and returns a structured result with an evidence digest and dispatch outcome.

## Team, markets, and methods

The nine roles are RD, RA, DE, QR, QD, MV, PM, RM, and PRA. The [team guide](https://github.com/sophicas/autodidactic-quant/blob/main/references/TEAM_GUIDE.md) defines ownership and handoffs; the [role directory](https://github.com/sophicas/autodidactic-quant/blob/main/references/roles/INTERACTIONS.md) maps routes.

Market profiles cover `EQUITIES`, `INDICES`, `FUTURES`, `OPTIONS`, `CRYPTO_SPOT`, `PERPETUALS`, `PREDICTION`, and `FX`. Apply a profile to every instrument leg. The [method matrix](https://github.com/sophicas/autodidactic-quant/blob/main/references/methods/MATRIX.md) selects operations and evidence standards by role, market, and horizon; the [horizon guide](https://github.com/sophicas/autodidactic-quant/blob/main/references/methods/HORIZONS.md) separates observation, decision, execution, and outcome clocks.

## Memory and paper operations

Research memory separates working checkpoints, episodic records, reviewed semantic findings, and reviewed procedural methods. RD retrieves scoped context and records released receipts through the [workflow](https://github.com/sophicas/autodidactic-quant/blob/main/references/WORKFLOW.md). Stores are SQLite databases kept outside the checkout.

The control CLI runs an offline custody desk with scoped grants, frozen evidence jobs, signed worker requests, and audit history. Paper-book changes follow recorded PM decisions and risk review. The [memory architecture](https://github.com/sophicas/autodidactic-quant/blob/main/references/MEMORY_ARCHITECTURE.md) and [decision rules](https://github.com/sophicas/autodidactic-quant/blob/main/references/roles/STRUCTURE_RULES.md) describe these flows.
