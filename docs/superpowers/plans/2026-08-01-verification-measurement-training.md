# Verification, Measurement, and Training Provider Implementation Plan

**Status:** Planned and executable. This replaces the standalone SP0–SP2
implementation plan; none of that plan's harvest tasks are carried forward.

Each task is test-first: add the named failing contract/adversarial test, make
the smallest implementation pass, run the task's focused suite, then run the
full provider suite. Do not begin Task 8 scale training until Tasks 0–7 and
Task 5B are green and the data project has published eligible snapshots.

## Goal

Build the provider that accepts externally produced training datasets, verifies
their task contracts, checks them against an independent benchmark, trains
models from versioned dataset snapshots, and reports comparable evaluation and
memorization results.

This effort does **not** acquire t-string sources, extract CPython tests, author
seeds, generate examples, or choose corpus composition. Those responsibilities
belong to the t-string-data effort on `worktree-sp5-corpus-brainstorm`.

## Provider/consumer boundary

The provider publishes a versioned contract consumed by the t-string-data
project:

```text
t-string-data project                         provider project
---------------------                         ----------------
source manifests and pins  ─┐
seed/pattern authoring       ├─ dataset snapshot ─▶ ingest + qualify
t-string policy + cases      ┘                         │
                                                       ├─ contamination
benchmark fingerprint  ◀───────────────────────────────┤
                                                       ├─ train
dataset slices 500/2k/5k ─────────────────────────────▶├─ evaluate
                                                       └─ report
```

The dataset snapshot contains prompts, reference programs, declarative checks,
policy identifiers, provenance, and a manifest. It does **not** contain a
caller-fabricated trusted expected value. The provider executes the reference
program under the verifying interpreter and derives each expected value from
the resulting namespace.

## Non-negotiable invariants

- Reference and candidate execution use isolated subprocesses with timeouts.
- A subprocess error, assertion failure, policy rejection, and timeout are
  distinct stages; no non-zero exit is treated as a semantic failure by guess.
- Expected values are derived from reference execution, never trusted because
  a public constructor or serialized field claims they were executed.
- Feature requirements are task policy, not a universal `Template` check. A
  `convert()` task may be valid without constructing a `Template`.
- Adversarial cases are data-driven registry entries with an expected stage.
  The coverage test executes them; it does not merely check that a test
  function with a matching name exists.
- Benchmark/corpus contamination halts the run. Intra-corpus duplication is a
  dataset-build failure reported back to the producer.
- Training format, loss masking, model identity, dataset fingerprint, and
  benchmark fingerprint are recorded with every run.

## Public handoff contract

The two worktrees integrate through installed Python APIs and JSON fixtures,
not copied dataclasses or imports from one checkout into the other:

```python
load_snapshot(path: Path) -> DatasetSnapshot
materialize_reference(task: TaskRecord, *, cache: CacheMode) -> ReferenceOutcome
qualify_task(task: TaskRecord, *, cache: CacheMode) -> QualificationOutcome
verify_candidate(task: TaskRecord, candidate: str, *, cache: CacheMode) -> VerificationOutcome
check_contamination(snapshot: DatasetSnapshot, benchmark: BenchmarkRef) -> ContaminationReport
```

`ReferenceOutcome`, `QualificationOutcome`, and `VerificationOutcome` are
closed unions containing `Accepted`, `Rejection(stage, reason, evidence)`, or
`InfrastructureFailure(stage, reason)`. They never collapse infrastructure
errors into semantic rejection. `CheckSpec` is a closed tagged union of
provider-interpreted observations; it contains no arbitrary Python and no
expected-value field. `PolicyRef(id, version, config)` resolves only through a
trusted, explicitly registered implementation. Dataset files cannot ship code.

The provider repository owns the canonical fixture snapshot and expected JSON
round-trip. Once this branch lands, the data branch merges or rebases onto it
and runs the same fixture as a consumer. Cross-worktree filesystem imports are
not an integration mechanism.

## Task 0: Reset and quarantine

Retire `main.py`, `make_data.py`, `eval.py`, and their generated JSONL only
after preserving all 24 legacy examples byte-for-byte as `QuarantineRecord`s.
Quarantine has no conversion to the provider's dataset contract.

Acceptance:

- exactly 24 records survive with unique IDs and `provenance="unverified"`;
- the contaminating header survives only inside the inert historical payload;
- no quarantine type is accepted by dataset ingest;
- the package imports from a clean `uv sync`.

This task absorbs the SP0 R1 reset plan. It is provider-owned because it
establishes the package and deletes the old verification/training scripts; the
data project may later inspect quarantine records as seed candidates through an
explicit export, never by treating quarantine as a task.

## Task 1: Versioned dataset and policy contracts

Define the public consumer API before implementing either side:

- `DatasetSnapshot` — immutable manifest plus ordered task records;
- `TaskRecord` — prompt, reference program, declarative checks, policy ID,
  completion mode, provenance, and stable content ID;
- `CompletionSpec` — closed candidate-assembly mode (initially complete Python
  program), kept separate from later chat/FIM training rendering;
- `CheckSpec` — a closed tagged union of whitelisted namespace observations,
  comparisons, and expected-exception observations, with no trusted
  expected-value field and no arbitrary source expression;
- `FeaturePolicy` — trusted domain protocol with versioned reference analysis,
  candidate analysis, and intent-derived degenerate-candidate generation;
- `Provenance` — source-kind-tagged union supporting harvested and generated
  rows without fictional fields;
- `DATASET_CONTRACT_VERSION` and `EXECUTION_CONTRACT_VERSION`.

The t-string-data project supplies a `TStringPolicy` implementation and records
whose checks use this contract. The provider owns parsing, validation, and
version compatibility.

Acceptance:

- malformed, unknown-version, duplicate-ID, ID/content mismatch, unregistered
  policy, policy-version mismatch, and unknown completion mode fail ingest;
- direct serialized expected values are rejected;
- harvested and generated provenance round-trip without lossy coercion;
- one canonical contract fixture round-trips byte-identically and, after the
  provider branch lands, validates from the consumer checkout.

Target files: `src/satyrn_model/contracts/`,
`tests/contracts/test_snapshot.py`, and `tests/fixtures/contracts/v1/`.

## Task 2: Reference execution and expectation materialization

Implement a versioned, fail-closed OS-sandboxed subprocess protocol that:

1. executes the reference program;
2. evaluates every `CheckSpec` against its resulting namespace;
3. returns typed, serialization-safe observations with interpreter provenance;
4. refuses partial results when collection, import, or execution failed.

The sandbox profile denies network access, host secrets and writable host
mounts; it supplies a read-only runtime, empty quota-limited scratch directory,
and process/CPU/memory/time limits. Every execution evidence record carries the
sandbox backend and profile version. If the required sandbox is unavailable,
return `InfrastructureFailure`; never run unsandboxed as a fallback.

Materialized observations are internal evidence keyed by task content,
interpreter, lockfile, timeout, and contract version. They are not public row
constructors and are never accepted from a dataset producer as trusted input.
`ReferenceOutcome` may expose serialization-safe observation copies for
facts-first authoring, but ingest never accepts those copies back as evidence;
it derives or retrieves evidence from the provider-owned environment key.

Acceptance includes planted swallowed-import, partial-execution, timeout,
non-evaluable-repr, interpreter-mismatch, network attempt, host-file attempt,
child-process escape attempt, and deterministic side-effect cases. The canonical
consumer fixture asserts the sandbox profile/version field.

Target files: `src/satyrn_model/execution/reference.py`,
`src/satyrn_model/execution/protocol.py`, and
`tests/execution/test_reference.py`. Tests invoke the real subprocess.

## Task 3: Candidate oracle and typed stages

Run candidate source against the materialized observations and feature policy.
Infrastructure failure remains its own outcome kind; rejection stages include
at least candidate parse, policy, candidate execution, semantic check, and
timeout.

The old-form check is provided by the t-string policy; the runner only invokes
the policy and preserves its stage. This keeps the provider reusable without
pretending t-string AST rules are generic.

Acceptance:

- planted f-string fallback reaches the policy stage;
- wrong semantic output reaches the semantic-check stage;
- syntax, import, collection, and timeout failures retain their own stages;
- a correct `convert()`-only task passes without a universal Template check.

Add `qualify_task`: the reference must pass as its own candidate, and every
policy-required degenerate must reach and fail the semantic-check stage. A
degenerate rejected at parse/policy, crashing, or timing out makes the task
ineligible as `vacuity_untested`. This qualification runs for every ingested
task, not only adversarial fixtures.

Target files: `src/satyrn_model/oracle/verify.py`,
`src/satyrn_model/oracle/qualify.py`, `src/satyrn_model/policies/registry.py`,
and `tests/oracle/`.

## Task 4: Executable adversarial registry

Replace import-time gate registration with declarative adversarial cases:

```text
case ID + TaskRecord + candidate + expected outcome kind and stage
```

One parametrized test discovers and executes every registered case. A case
without an expected stage is invalid; a registered but unexecuted case fails
coverage. The registry includes the spike's wrong-but-passing incidents and
provider-boundary failures.

Acceptance requires live failures for candidate-vs-candidate checks, vacuous
checks, wrong-stage rejection, subprocess non-zero misread, and policy bypass.

The provider registry owns executor and generic-contract cases. A registered
domain package contributes t-string cases through a documented entry point;
the provider test runner executes the combined registry. Mere discovery without
execution does not satisfy coverage.

## Task 5: Dataset gates and independent benchmark

Implement provider-owned dataset gates:

- exact and near contamination against a versioned benchmark snapshot;
- intra-corpus duplicate detection over stable fingerprints;
- dataset manifest/fingerprint verification;
- quarantine exclusion;
- deterministic report output.

Build the independent t-string benchmark as a provider-owned measurement
artifact. Before Task 6 begins it contains 30–40 complete tasks, at least ten
in each of authoring, consuming/introspection, and constructor/`convert`
shapes, with at least twelve naturalistic completion tasks authored without
consulting corpus patterns. "Add the rest later" is not an accepted completion
state. Freeze and fingerprint it before recording baselines.

This task has two explicit gates to avoid a provider/data circular dependency:

- **5A, before pattern authoring:** freeze the complete benchmark, implement
  exact matching and a conservative provisional near-match policy, and record
  the fingerprint. This unblocks independent baseline work and lets SP5 build a
  qualified pilot.
- **5B, after the SP5 500-row pilot:** calibrate prompt/code thresholds against
  planted and reviewed pilot pairs, version the policy, and rerun the pilot.
  No final snapshot is eligible and no training starts before 5B passes.

Acceptance requires exact and near planted duplicates to halt, validates that
the similarity implementation does not use an unbounded corpus-all-pairs loop,
and records the benchmark/policy fingerprints used by every subsequent run. Do
not inherit the spike's 11×24 thresholds without evidence.

## Task 6: Baseline ladder

First compare at least two eligible base models on the frozen benchmark and
record release/cutoff, tokenizer, license, hardware fit, zero-shot score, and
contamination rationale. Then provide one scoring path for:

- base zero-shot;
- instruct model with a verbatim, cited PEP 750 excerpt and worked examples;
- fine-tuned adapter;
- optionally fine-tuned adapter plus documentation.

All comparable arms use identical decoding controls and the same oracle. Raw
completions, model identifiers, prompts, and verdicts are retained. Live
endpoint tests may be separately marked, but completion of this task requires
actual baseline artifacts rather than skipped tests. The exact PEP 750 excerpt,
citation, worked examples, prompt renderer, and chosen-model decision are
versioned inputs.

## Task 7: Training renderer and runner

Choose and document the first deployment format before training: chat, FIM, or
both as an explicit comparison. Implement rendering from the format-neutral
dataset snapshot, verify prompt-token loss masking, and invoke `mlx-lm`
directly.

Optimizer-step count uses
`ceil(corpus_size / (batch_size * gradient_accumulation)) * target_epochs`; no
raw 1000-iteration default is permitted. Every run records batch size,
accumulation, rank, alpha, masking, seed, model revision, dataset fingerprint,
and rendered-data fingerprint.

Acceptance includes a short real smoke train, adapter reload, and one scored
completion through the same evaluation path.

## Task 8: Dataset-scale experiment

Consume the data project's published, composition-matched 500, 2k, and 5k
snapshots. The provider—not the data project—trains and evaluates each point.
Report:

- held-out score on the fixed benchmark;
- full-training-set memorization rate;
- effective-diversity metrics supplied by the dataset manifest;
- training configuration and fingerprints;
- comparison with base and docs-assisted baselines.

The final verdict may be fine-tuning wins, retrieval wins, corpus correlation,
or task-distribution bias. Any evidence-backed verdict completes the effort.
Run the full-training-set semantic score and verbatim/near-verbatim
regurgitation report at each scale; do not label one as the other.

## Final verification

- SP0 R1 reset checks pass.
- Provider unit, contract, subprocess, and adversarial suites pass.
- After provider changes land into the consumer branch, the canonical contract
  fixture validates there without a cross-worktree path import.
- Every ingested task passes reference self-verification and per-task
  anti-vacuity qualification.
- A planted benchmark duplicate halts ingest.
- Baseline artifacts and at least one real smoke-train artifact exist.
- No provider module imports corpus-source, seed, or pattern-authoring code.
- Loading a registered t-string policy plugin does not import the producer's
  authoring package or source/generation dependencies.
