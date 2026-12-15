# Getting Started

## Requirements

- Python 3.11 or later; run commands from the repository root.
- The research CLI uses the Python standard library. The optional custody CLI uses PyNaCl; install the control dependencies with `python -m pip install -r requirements-control.txt`. Windows custody workflows require Python 3.13 or later.
- SQLite with FTS5 is required for the research memory store.

## Discover and run operations

```shell
git clone https://github.com/sophicas/autodidactic-quant.git
cd autodidactic-quant
python -m scripts list --role RD
python -m scripts describe handoff_check
```

`scripts/registry.toml` defines each operation's inputs, owner, market, horizon, and version. Use `describe` for the exact contract, then run with schema-matched JSON:

```shell
python -m scripts run handoff_check --input PATH --workflow PROFILE.json
python -m scripts replay --input PATH --workflow PROFILE.json
```

Use `--market CODE` for each instrument leg and `--horizon CLOCK` when selecting compatible operations. Commands return structured JSON; `--output PATH` writes full results to a new file.

## Research memory

Create one private SQLite store per authorized sharing group, outside the checkout:

```shell
python -m scripts.memory --store ABSOLUTE_PATH.sqlite3 init
python -m scripts.workflow --workflow PROFILE.json begin
python -m scripts.workflow --workflow PROFILE.json context
```

The profile binds the store, scope, study, version, topic, actor, role, and task. See the [research workflow](https://github.com/sophicas/autodidactic-quant/blob/main/references/WORKFLOW.md) for profile fields, receipts, and handoffs.

## Custody and reporting

```shell
python -m scripts.control describe --topic desk
python -m scripts run final_report --input SPEC.json --html REPORT.html --workflow PROFILE.json
```

Install `requirements-control.txt` before using the offline custody desk. It manages operator grants, frozen inputs, signed worker requests, decisions, and audit records. The report command creates an offline HTML report from released study evidence.

Keep profiles, databases, source data, and study artifacts in their designated private locations.
