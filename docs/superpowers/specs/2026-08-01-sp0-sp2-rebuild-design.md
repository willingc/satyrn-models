# Verification, Measurement, and Training Provider: Threat-Model-First Design

Status: Decision record retained after the provider/consumer split on
2026-08-01. Its threat-model requirements are mandatory. Source acquisition
and corpus construction have moved to the t-string-data project; this record
now describes only the provider side of that boundary.

Input documents, required reading:

- [Spike findings](../research/2026-07-31-spike-findings.md) — what the
  throwaway build (`worktree-overnight-tstrings-spike`) established as fact,
  the recurring bug class, and the open questions this design answers.
- [Corpus-authoring brief](../research/2026-07-31-corpus-authoring-brief.md) —
  SP5's brief; informs scope boundary below but SP5 itself is out of scope
  here.
- [Original workflow spec](2026-07-30-dataset-workflow-design.md) — decisions
  §3.1–3.8 this rebuild inherits unless amended below.
- [Historical roadmap](../roadmap.md) — earlier rung definitions, superseded on
  this branch by the provider plan and on SP5 by the reconciled roadmap.

## Implementation disposition

This document remains the source for the defect model: source resolvers do not
belong in the provider, expected values must be produced from executed reference
code, and every rejection path needs an executable adversarial witness. The
provider publishes the task, provenance, verification, contamination,
benchmark, training, and evaluation contracts. The t-string-data project
supplies source-specific rows, its policy implementation, and policy-specific
adversarial cases.

The reviewed standalone plan is therefore non-executable. In particular, its
public `CorpusRow`/`ExecutedExpectation` construction, generic AST-mutant
anti-vacuity check, harvest extraction path, and incomplete training/evaluation
wiring are replaced by the provider plan. Harvest extraction itself moves to
the t-string-data project.

## 1. Scope

**In scope**: SP0 reset and verification contracts, SP1 measurement spine,
dataset ingest and common gates, training rendering/running, memorization, and
evaluation.

**Out of scope**: all t-string-data production: CPython/PEP and third-party
literal source acquisition, pinning, extraction, seeds, properties, patterns,
composition, and dataset slice publication. Those live in the SP5 data effort,
which consumes the provider contract.

**Explicitly discarded**: `main.py`, `make_data.py`, `eval.py` in their
current form, per the original spec §2. The spike's code is also not carried
forward, per its own findings doc — only its judgment.

## 2. Package layout

An installable package, replacing the three loose scripts entirely:

```
src/satyrn_model/
  contracts/ # versioned task, check, policy, provenance, and snapshot schemas
  execution/ # isolated reference/candidate execution and observation materialization
  oracle/    # task qualification and candidate verification
  benchmark/ # held-out tasks, disjointness enforcement
  policies/  # trusted policy registry/protocol; domain implementations are external
  eval/      # baseline ladder (zero-shot, docs-in-context, fine-tune), oMLX client
  gates/     # contamination, duplication, and dataset eligibility
  train/     # mlx-lm training wrapper
tests/       # pipeline's own pytest suite, including the adversarial fixtures in §3
```

The provider never imports a source extractor, seed model, or pattern registry.
It begins at a versioned `DatasetSnapshot`. Producer-supplied policy IDs resolve
only through an explicit trusted registry; a dataset cannot ship executable
policy code. A policy version analyzes reference/candidate source and supplies
the required intent-derived degenerates for qualification. Internally
materialized expectations are evidence, not wire types, and are never accepted
by ingest.

Conventions: `src/` layout, `pyproject.toml`-driven, CLI entry points per
stage, following this project's `python`/`uv`/`ruff`/`ty`/`testing` skill
conventions during implementation.

## 3. Threat-model-first gate architecture

Each of the spike's three recurring-defect instances gets a fix matched to
whether it is structurally preventable or only gateable. This section is the
core of the design; everything else builds on it.

### 3.1 Defect #1 — resolver binds the wrong same-named symbol

**Structural inside the provider, not end to end.** The provider contains no
source resolver or dependency inliner. It accepts a complete reference program
and declarative checks, so cross-module name resolution cannot reappear here as
an ingest convenience.

The remaining extraction risk belongs to the t-string-data project. Same-file
scope, shadowing, and span fidelity are not claimed closed; that project owns
their adversarial fixtures. Provider self-verification catches many malformed
references, but it is not mislabeled as proof that extraction selected the
intended symbol.

### 3.2 Defect #2 — hidden test with no real expected value

**Structural at the producer/provider boundary.** `TaskRecord` and `CheckSpec`
have no field for a trusted expected value. A producer supplies a reference
program and a closed, declarative observation specification. The provider runs
that exact reference under the verifying interpreter and materializes the
comparison observations internally.

This replaces the earlier `ExecutedExpectation` constructor claim. A private
or provenance-typed constructor is not a security boundary in Python, and a
serialized object could still forge its fields. The airtight property is
negative: ingest has no representation that can carry a caller-asserted trusted
value, and candidate verification accepts only provider-materialized evidence
keyed to the task content and execution environment.

This closes the *self-referential* vacuity that defect #2 was
(candidate-value compared to candidate-value) but does **not** close
*degenerate* vacuity (a ground-truth, executed, still-weak assertion like
`assert isinstance(result, Template)`) — that residual risk is explicitly the
anti-vacuity gate's job (§3.3), not the wire contract's. The design states this
division of labor rather than implying the boundary closes both.

Reference parse, import, execution, observation collection, serialization,
timeout, and interpreter mismatch are distinct failures. No partial or default
observation is materialized. This closes "defect #2's ghost": an empty value
that looks legitimate because execution failed quietly.

### 3.3 Defect #3 — the anti-vacuity gate itself was blind

**Stays a gate** — anti-vacuity is inherently a claim about a check's
discriminating power, not eliminable. The domain policy supplies intent-derived
degenerate candidates; the provider executes them during **every task's
qualification**, not only in a registry test. Each required degenerate must
pass parse and policy stages and then fail at the semantic-check stage. A crash,
timeout, or earlier policy rejection means vacuity was untested and the task is
ineligible.

### 3.4 The layered-rejection mechanism (what makes §3.1–3.3's fixtures real)

Outcomes are a closed union: `Accepted`, `Rejection(stage, reason, evidence)`,
or `InfrastructureFailure(stage, reason)`. Reference failures, candidate parse,
policy, candidate execution, semantic check, timeout, and contamination retain
distinct stages. Infrastructure failure is never converted into candidate or
dataset rejection.

Adversarial coverage is a data-driven registry of case ID, task, candidate,
and expected outcome/stage. One parametrized test executes every registry
entry. A missing expected stage or an unexecuted registry entry fails CI. Test
function names are not used as evidence of coverage.

This obligation explicitly covers the **executor itself**, which the spike's
own gates never treated as a threat surface: fixtures prove that assertion
failure, import/collection failure, timeout, and an abnormal subprocess exit
cannot be conflated.

### 3.4.1 Execution confinement is a release contract

Subprocess isolation and a timeout bound resource use; neither confines
untrusted code. Before a provider release may accept externally produced
references or candidates, execution must be fail-closed inside a versioned
OS-level sandbox profile. The profile denies network access, exposes no host
secrets or writable host mounts, uses a read-only runtime plus an empty,
quota-limited scratch directory, and applies process/CPU/memory/time limits.
The provider records the sandbox backend and profile version in execution
evidence. If the required profile cannot be established, it returns an
`InfrastructureFailure`, not an unsandboxed fallback result.

The contract fixture and adversarial registry cover attempted network access,
host-file access, child-process escape, and a deterministic side effect. This
is a provider execution guarantee, complementary to the producer's stricter
AST safety filter for third-party literals.

### 3.5 Prompt↔solution alignment

This is a producer responsibility, not a provider structural claim. The
t-string-data project projects prompt, reference program, checks, and policy
requirements from one `Property` intent and runs a cross-projection gate. The
provider verifies the reference against its checks and policy, but cannot infer
whether prose asked the intended question. The dataset manifest records the
producer's alignment-policy version so later audits can identify affected rows.

## 4. Benchmark & baseline ladder

**Size and composition.** Grown beyond the spike's n=11 (0/11 carries a ~25%
rule-of-three upper confidence bound — too thin to discriminate a later
non-zero result from noise). Before any baseline runs, the benchmark contains
30–40 complete tasks: at least ten authoring t-strings, ten consuming or
introspecting templates, and ten using `Interpolation`/`convert()`. At least
twelve are naturalistic completion tasks authored without consulting corpus
patterns. All are stdlib-only and independently authored. Independence reduces
risk; the contamination gate, not provenance alone, proves disjointness.

**Disjointness enforcement** reuses §3.4's mechanism. Prompt and normalized-code
similarity use separately calibrated thresholds, and exact task IDs/code hashes
are checked first. Any conflict halts dataset eligibility; it is never silently
dropped or reduced to a warning. A planted exact duplicate and a planted
near-duplicate must both halt at the contamination stage.

**Retrieval arm, strengthened.** The with-docs baseline moves from the
spike's weak arm (8-line comment summary, base non-instruct model, single
greedy sample) to a real one: the instruct-tuned model variant, a genuine PEP
750 excerpt (not a paraphrase), at least one worked example, and few-shot
prompting. Lives in `eval/` alongside zero-shot and fine-tuned, scored by the
same harness. This is what entitles the rebuild to an actual "fine-tune beats
retrieval" verdict, rather than one scoped to a deliberately weak baseline.

**Base model.** The spike's Qwen2.5-Coder-7B result remains an anchor, not an
unreviewed permanent choice. Before scale training, compare at least two
eligible bases on the frozen benchmark and record release/cutoff, tokenizer,
license, hardware fit, zero-shot result, and contamination rationale. If Qwen
remains the experimental substrate, record that deliberate decision separately
from any future deployment-model choice.

## 5. Dataset eligibility, memorization, and training

**Dataset ingest and qualification.** Ingest validates contract version,
content-derived IDs, provenance shape, policy availability/version, manifest
fingerprint, and duplicate IDs before executing anything. Each task then runs
reference materialization, reference-as-candidate self-verification, policy
checks, and all required anti-vacuity degenerates. A snapshot is eligible only
if every task qualifies and its manifest metrics reconcile with the records.

**Contamination and duplication.** Benchmark/corpus comparison is provider
owned and halting. Thresholds are re-calibrated on the 500-row pilot rather
than copied from the spike's 11×24 distribution. Comparison is indexed or
bucketed at low-thousands scale; an unbounded all-pairs implementation is not
accepted. Intra-dataset exact and structural duplication is reported by the
producer and independently rechecked by ingest. Semantic duplicates below both
similarity axes remain a documented residual risk.

**Memorization check** is a standard post-training step: every training prompt,
not a sample, goes back through the fine-tuned model. Semantic correctness on
those prompts and verbatim/near-verbatim regurgitation are reported separately
alongside held-out score.

**Training** uses `mlx-lm` directly, not Unsloth's MLX backend. The provider
chooses chat, FIM, or an explicit comparison before the first scale run and
tests prompt-token loss masking on the rendered token sequence. Iterations are
derived from rows, batch size, accumulation, and target epochs; a raw default
iteration count is not an accepted public configuration. Runs are keyed by
model revision, dataset/benchmark/render fingerprints, seed, adapter settings,
and decoding controls.

## 6. Skills, testing strategy, completion criteria

**Skills** are written only after their conventions exist: `verify-example`
for contract/outcome/task-qualification rules and `eval-run` for benchmark,
baseline, contamination, training, and artifact rules. Source harvesting has no
provider skill.

**Testing strategy.** Every rejecting stage has a live registry case asserting
the exact outcome kind and stage. Unit and contract tests cover schema,
provenance unions, fingerprints, policy lookup, and version drift. Execution
tests run real subprocesses; mocking is reserved for model endpoints, never the
boundary whose exit and timeout semantics are under test. One fixture snapshot
is validated from the provider checkout and, after provider changes land, from
the t-string-data checkout.

**Long-running work.** Training runs, full-corpus memorization checks, and
gate sweeps that invoke the real oracle per example are genuinely long. Any
delegation of these to a subagent must state explicitly that the call blocks
and the agent must wait for it to return before reporting — the spike lost
two recovery cycles to a subagent backgrounding a long run and reporting done
prematurely.

## 7. Completion criteria

- The versioned producer fixture validates without any caller-supplied expected
  value or executable policy payload.
- Every task is self-verified and anti-vacuity-qualified; planted wrong-stage,
  swallowed-execution, timeout, policy-bypass, and subprocess-misread cases
  fail at their exact expected outcomes.
- The frozen 30–40 task benchmark satisfies §4's composition and is disjoint
  from every eligible dataset via the halting contamination gate.
- Base zero-shot, strengthened docs-in-context, and fine-tuned results use one
  harness and identical decoding controls; base-model selection is recorded.
- A real smoke train reloads its adapter and scores through that harness.
- Composition-matched 500, 2k, and 5k snapshots are trained and evaluated with
  full-training-set memorization and complete run fingerprints.
- No provider module imports corpus-source, seed, pattern, or extraction code.
- Provider skills encode only conventions that were actually implemented.

**Non-criterion**, inherited from the original spec: beating the baseline is
not required. A well-measured negative result — including "the §3.2 gate
cannot be adjudicated at this scale" — closes this spec successfully.
