# CodeTrace: Measuring Context Loss in Agentic Software Engineering

CodeTrace studies whether coding agents lose task-relevant repository information between
code exploration and patch generation, and whether explicit evidence preservation
improves software engineering outcomes.

It separates four quantities that are usually conflated:

1. **Discovery**: did the agent ever view the code that a correct fix depends on?
2. **Retention**: was that code still in the agent's accessible context when it wrote the patch?
3. **Utilization**: did the patch actually depend on that evidence?
4. **Correctness**: does the patch resolve the issue without regressions, as judged by the
   official benchmark evaluator?

## How it works

- **Benchmark**: [SWE-bench Lite](https://huggingface.co/datasets/SWE-bench/SWE-bench_Lite),
  pinned to a fixed Hugging Face revision. Resolution is decided only by the official
  SWE-bench evaluation harness.
- **Information hiding**: the agent receives an `AgentTaskView` (repository, base commit,
  issue text) and nothing else. Reference patches, test patches, test names, and hints
  are held in a separate evaluator-only record. Repositories are exported at the base
  commit into a fresh single-commit git repository, so later history (including the
  upstream fix) is not reachable.
- **Harness**: a small, inspectable tool-use loop with read, search, and edit tools.
  There is no shell tool; agent-generated commands are never run on the host.
- **Tracing**: every run writes a JSONL trace of model requests and responses, token
  usage, tool calls and results, every code span made visible to the agent, context
  snapshots before each edit and submission, context resets, and the final patch.
- **Context model**: history is append-only within a segment. When the context limit is
  reached, the harness starts a new segment and logs exactly which code spans left the
  agent's context. This makes "evidence available before patch generation" a precisely
  defined, checkable quantity.

## Agent configurations

| ID | Configuration | Status |
|---|---|---|
| A | Standard agent baseline | Implemented and exercised in offline simulation |
| B | Agent with a structured evidence ledger | Planned |
| C | Evidence ledger plus targeted evidence retrieval | Planned |

The comparison protocol holds model, task set, tools, environment, and budgets constant
across configurations. See [project status](docs/STATUS.md) for completed validation and
the latest recorded blockers. No live model results are recorded.

## Repository layout

```
src/codetrace/
  dataset.py          SWE-bench loading, information-hiding split, task selection
  workspace.py        sanitized repository snapshots and patch extraction
  tools.py            sandboxed repository tools
  agent.py            agent loop with trace instrumentation
  trace.py            trace schema, writer, validator
  evaluation.py       predictions file, official evaluator command, report parsing
  validation.py       known-answer checks of the official evaluator
  evidence.py         evidence-unit annotations, edit-site extraction, agreement
  metrics.py          discovery, retention, and context-loss metrics from traces
  annotation_package.py  blinded review packages for human annotators
  pricing.py          versioned token pricing and request cost reservations
  freeze.py           frozen single-run experiment configuration
  pilot.py            simulation and official-evaluation orchestration
  verify.py           independent run verification and aborted-trace recovery
  models/             model interface, Anthropic adapter, offline scripted models
configs/              experiment configurations
eval_bundles/         prediction sets for evaluator validation
annotations/          evidence annotations (evaluator side; never visible to agents)
docs/                 methodology, metric definitions, protocol, resources
schemas/              exported JSON schema for traces
tests/                unit and integration tests (offline, CPU only)
```

## Quick start

Requires [uv](https://docs.astral.sh/uv/) and git. Runs on Apple Silicon and Linux; no GPU needed.

```bash
uv sync --group dev
uv run pytest                 # offline test suite
uv run ruff check . && uv run mypy

# Deterministic pipeline smoke run (no API calls): explores real SWE-bench Lite
# repositories with a scripted policy and writes traces and predictions.
uv run codetrace run --config configs/smoke_heuristic.yaml
```

Each experiment writes `runs/<experiment_id>/` containing an experiment manifest (code
commit, dataset revision, environment), per-run traces and patches, predictions in the
official SWE-bench format, and an `evaluate.sh` script that invokes the official evaluator.
Paid runs must start from a clean, committed working tree.

```bash
bash runs/<experiment_id>/evaluate.sh                       # official SWE-bench evaluator
uv run codetrace collect-eval --experiment-dir runs/<experiment_id>
```

Before outcomes are trusted, a known-answer bundle checks the evaluator on the target
host: reference patches must resolve, and a comment-only negative control must apply
without resolving.

```bash
uv sync --extra eval
uv run codetrace validate-harness --bundle eval_bundles/harness_validation_v1 \
    --out runs/harness_validation_v1
```

Context-loss metrics need evidence annotations. Edit sites are derived automatically from
the reference patch; support units are labelled by two annotators following
[docs/ANNOTATION_GUIDE.md](docs/ANNOTATION_GUIDE.md).

```bash
uv run codetrace annotate init --instance-ids <ids>
uv run codetrace annotate validate --check-files annotations/<set>/*.yaml
uv run codetrace annotate package        # blinded packages for two human reviewers
uv run codetrace annotate agreement annotations/<a>/<id>.yaml annotations/<b>/<id>.yaml
uv run codetrace analyze --experiment-dir runs/<experiment_id>   # adjudicated set, tau 0.5
```

Evaluation with Docker needs an x86_64 host and substantial disk space; see
[docs/RESOURCES.md](docs/RESOURCES.md). A manually triggered GitHub Actions workflow runs
the known-answer check on a hosted x86_64 runner.

## Frozen single-task pilot

The v2 pilot targets `pytest-dev__pytest-11143` with configuration A. For the
mock-transport simulation, use a checkout with the pinned task and base repository
already cached:

```bash
uv sync --locked --extra anthropic
HF_HUB_OFFLINE=1 uv run codetrace pilot \
  --config experiments/pilot_A_pytest-11143_v2/experiment.yaml \
  --simulate experiments/pilot_A_pytest-11143_v2/simulation.json
```

Append `--evaluate-docker` to grade the simulated patch with the official evaluator.
Install both extras with `uv sync --locked --extra anthropic --extra eval` before
grading. The Docker preflight requires a running daemon, 15 GiB of free disk, and the
exact amd64 pytest evaluator image recorded in the freeze. The latest recorded
preflight stopped because that image was missing.

For a paid run, follow [the frozen pilot procedure](docs/PILOT.md). It requires a
clean checkout, a successful Docker preflight, Anthropic credentials, and explicit
paid authorization. The v2 configuration uses a $5 application-level estimate
to guard requests. Provider billing may differ from that estimate.

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): components and data flow
- [docs/PROTOCOL.md](docs/PROTOCOL.md): experimental protocol and metric definitions
- [docs/TRACE_SCHEMA.md](docs/TRACE_SCHEMA.md): trace event reference
- [docs/ANNOTATION_GUIDE.md](docs/ANNOTATION_GUIDE.md): evidence annotation procedure
- [docs/REVIEWER_INSTRUCTIONS.md](docs/REVIEWER_INSTRUCTIONS.md): instructions sent to human reviewers
- [docs/DATASET.md](docs/DATASET.md): dataset provenance, licensing, and task selection
- [docs/RESOURCES.md](docs/RESOURCES.md): compute, disk, and cost requirements
- [docs/PILOT.md](docs/PILOT.md): frozen pilot, offline simulation, cost controls, and recovery
- [docs/STATUS.md](docs/STATUS.md): planned, executed, and verified results

## Scope

Findings from Python repositories in SWE-bench Lite do not establish behavior on other
languages, proprietary codebases, or industrial-scale systems.
