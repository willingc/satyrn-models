# SP0–SP2 Rebuild: Measurement Spine + Stdlib Harvest, Threat-Model-First

Status: Decision record retained after convergence on 2026-08-01. Its
threat-model requirements are mandatory, but its standalone implementation is
superseded by the Shared Foundation milestone on
`worktree-sp5-corpus-brainstorm`. Do not implement this as a separate pipeline.

Input documents, required reading:

- [Spike findings](../research/2026-07-31-spike-findings.md) — what the
  throwaway build (`worktree-overnight-tstrings-spike`) established as fact,
  the recurring bug class, and the open questions this design answers.
- [Corpus-authoring brief](../research/2026-07-31-corpus-authoring-brief.md) —
  SP5's brief; informs scope boundary below but SP5 itself is out of scope
  here.
- [Original workflow spec](2026-07-30-dataset-workflow-design.md) — decisions
  §3.1–3.8 this rebuild inherits unless amended below.
- [Roadmap](../../roadmap.md) — SP0/SP1/SP2/SP5 rung definitions.

## Implementation disposition

This document remains the source for the defect model: cross-module resolution
must be deleted, expected values must be produced from executed reference code,
and every rejection path needs an adversarial witness. The implementation
cannot proceed from this document alone, however. It must be reconciled with
SP5's `Seed`/`Exercise`/`Property` rendering model into one shared corpus row,
verifier, provenance, and contamination contract.

The reviewed standalone plan is therefore non-executable. In particular, its
public `CorpusRow`/`ExecutedExpectation` construction, generic AST-mutant
anti-vacuity check, harvest extraction path, and incomplete training/evaluation
wiring must be redesigned in the merged plan rather than repaired locally.

## 1. Scope

**In scope**: SP0 (scaffold + oracle), SP1 (measurement spine — benchmark,
contamination gate, baseline ladder, base-model decision), SP2 (stdlib-only
harvest, first training run). Treated as **one combined rebuild**, not three
separate spec/plan cycles — the spike ran them as one closed loop, and they
share one threat model.

**Out of scope**: SP5's authoring-specific seed, pattern, review, and scale
work. It is no longer a later consumer of this rebuild: the two tracks meet in
the Shared Foundation, then share its corpus-row schema and gate contracts.

**Explicitly discarded**: `main.py`, `make_data.py`, `eval.py` in their
current form, per the original spec §2. The spike's code is also not carried
forward, per its own findings doc — only its judgment.

## 2. Package layout

An installable package, replacing the three loose scripts entirely:

```
src/satyrn_model/
  corpus/    # row schema, provenance, ExecutedExpectation, format-neutral serialization
  oracle/    # pytest-subprocess verifier, 3-check contract
  benchmark/ # held-out tasks, disjointness enforcement
  harvest/   # CPython call-site extraction, self-verification, on-target filter, pin enforcement
  eval/      # baseline ladder (zero-shot, docs-in-context, fine-tune), oMLX client
  gates/     # contamination, anti-vacuity, memorization-check — post-construction screening only
  train/     # mlx-lm training wrapper
tests/       # pipeline's own pytest suite, including the adversarial fixtures in §3
```

`gates/` holds only **post-construction** screening of already-built
candidates or corpus rows. Any check that runs *during* construction (e.g.
the harvest span check in §3, `ExecutedExpectation`'s enforcement) lives in
`corpus/`/`harvest/` as part of the factory that builds the row — so it
cannot be bypassed by calling a lower-level constructor directly. This
boundary was explicitly decided to prevent structural fixes from drifting
into "just another gate" for implementation convenience.

Conventions: `src/` layout, `pyproject.toml`-driven, CLI entry points per
stage, following this project's `python`/`uv`/`ruff`/`ty`/`testing` skill
conventions during implementation.

## 3. Threat-model-first gate architecture

Each of the spike's three recurring-defect instances gets a fix matched to
whether it is structurally preventable or only gateable. This section is the
core of the design; everything else builds on it.

### 3.1 Defect #1 — resolver binds the wrong same-named symbol

**Structural, for the cross-module case.** `harvest/` contains no
cross-module dependency inlining at all — deleted outright, not fixed.
Function-level harvest handles only same-file/stdlib trivial closures.

**Not fully structural for the same-file case**, and the design says so
explicitly rather than overclaiming: same-file resolution (shadowed names,
comprehension/`match` scoping, decorator rebinding, "is this `Template` from
`string.templatelib` or a local shadow") is a narrowed but still-real
instance of the same ambiguity class. It gets the same adversarial-fixture
obligation as any gate (§3.4) — a shadowed-name fixture is a first-class test
in `tests/`, not an afterthought.

### 3.2 Defect #2 — hidden test with no real expected value

**Structural, via a provenance-typed factory.** `CorpusRow` is built only
through a factory (`CorpusRow.harvested(...)`, later `.synthesized(...)`)
whose hidden-test builder accepts only an `ExecutedExpectation` — a type with
**no public constructor**, produced solely by an `execute_reference()` call
in `corpus/` that actually runs the code and captures its result. A
hand-typed or hallucinated literal cannot masquerade as one.

This closes the *self-referential* vacuity that defect #2 was
(candidate-value compared to candidate-value) but does **not** close
*degenerate* vacuity (a ground-truth, executed, still-weak assertion like
`assert isinstance(result, Template)`) — that residual risk is explicitly the
anti-vacuity gate's job (§3.3), not the factory's. The design states this
division of labor rather than implying the factory closes both.

The factory must also guarantee the code it executes actually ran under the
pinned interpreter — a silently-skipped execution (e.g. a swallowed import
error) must not be able to produce an `ExecutedExpectation` at all. This
closes "defect #2's ghost": an empty/default literal that looks legitimate
because nothing failed loudly.

### 3.3 Defect #3 — the anti-vacuity gate itself was blind

**Stays a gate** — anti-vacuity is inherently a claim about a test's
discriminating power, not eliminable. Fix is ordering plus a dedicated
adversarial test, made concrete via a typed rejection contract (§3.4):
degenerate candidates must carry a dummy t-string so they reach the hidden
test, and their rejection must trace to the hidden-test/canary layer, not a
surface check.

### 3.4 The layered-rejection mechanism (what makes §3.1–3.3's fixtures real)

Every rejection anywhere in the pipeline — oracle, canary, anti-vacuity,
contamination, same-file resolver — is a typed `Rejection(layer, reason)`,
never a bare boolean. Each gate's adversarial fixture asserts on `.layer`,
not just on truthiness, so "rejected, but for the wrong reason" (exactly
defect #3's shape) becomes a catchable test failure instead of an accident of
check ordering.

A **meta-test** enumerates every registered gate/check and asserts each has a
corresponding fixture in `tests/`. A future gate added without one fails CI,
not review — this is what makes "gates need their own adversarial tests" an
enforced rule rather than a restated goal.

This layered obligation explicitly covers the **oracle itself**, which the
spike's own gates never treated as a threat surface: a fixture proves a
subprocess non-zero exit is never misread as pass, alongside the harvested-execution
fixture from §3.2.

### 3.5 Prompt↔solution alignment (harvest-scoped, not one of the three defects)

Same "silent poisoning" shape, addressed for harvest specifically: prompt and
reference solution are derived from the *same* extracted AST node in a single
extraction pass — no second, independently-authored prompt string that could
drift. The mechanical check (a construction-time assertion in `harvest/`,
per the `gates/` boundary in §2) confirms the prompt's source span and the
solution's source span share the same origin (file, qualified name, line
range) before a row is constructed. Scoped explicitly to harvest; SP5's
harder version (generated prompts can drift from generated solutions
independently) is out of scope here.

## 4. Benchmark & baseline ladder

**Size and composition.** Grown beyond the spike's n=11 (0/11 carries a ~25%
rule-of-three upper confidence bound — too thin to discriminate a later
non-zero result from noise). Target ~30–40 tasks, which tightens the UCB to
roughly 7–9%. Composition spans three shapes so the gate cannot be satisfied
by memorizing one pattern: authoring t-strings, consuming/introspecting
templates (`.strings`, `.interpolations`, `format_spec`), and the
`Interpolation`/`convert()` constructor API. All tasks stdlib-only, authored
directly against `string.templatelib` rather than derived from any harvest
source, so disjointness from the training corpus is trivial to prove.

**Disjointness enforcement** reuses §3.4's mechanism: the contamination gate
(in `gates/`, post-construction) is itself a gate with a `Rejection(layer,
reason)` contract and an adversarial fixture — a planted near-duplicate that
must be caught.

**Retrieval arm, strengthened.** The with-docs baseline moves from the
spike's weak arm (8-line comment summary, base non-instruct model, single
greedy sample) to a real one: the instruct-tuned model variant, a genuine PEP
750 excerpt (not a paraphrase), at least one worked example, and few-shot
prompting. Lives in `eval/` alongside zero-shot and fine-tuned, scored by the
same harness. This is what entitles the rebuild to an actual "fine-tune beats
retrieval" verdict, rather than one scoped to a deliberately weak baseline.

**Base model.** Stays Qwen2.5-Coder-7B for this slice — proven clean
substrate, machinery already validated on it. Recorded explicitly as a
deliberate scope decision: this pipeline's eventual deployment target is
expected to be a different model, so this slice proves the *pipeline and the
data*, not the shipping model. That decoupling is written down so it is not
later mistaken for skipped base-model due diligence.

## 5. Harvest, contamination gate, memorization check, training

**Harvest** stays call-site-based per the original spec's already-corrected
architecture (§3.5 of the original spec): a real CPython test function
becomes a task — its docstring/intent as prompt, its t-string-bearing body as
reference solution, its own assertions rewritten into the hidden test as
plain asserts (not imported from the private `test.test_string._support`
helpers). Source is the pinned `v3.14.5` official-upstream checkout; the pin
is machine-enforced — harvest fails the run if the tree's tag disagrees with
the verifying interpreter. On-target filter and self-verification
(via `ExecutedExpectation`, §3.2) apply to every harvested row before it is
corpus-eligible.

**Contamination gate**, in `gates/`: dual-axis similarity (prompt-text and
normalized-code, separate thresholds — a shared threshold "provably closes
nothing," per the spike). **Raises and halts the run; never warns.** Given
harvest's tiny scale (dozens of rows), intra-corpus near-duplicate detection
is included now rather than deferred — O(n²) is cheap at n≈30–50, and the
spike found this genuinely missing. The known blind spot (semantic
duplicates scoring low on both axes, as in the spike's `bench-sql-params`
case) is a **documented residual risk**, not solved here — closing it is
explicitly deferred to whichever track needs it at scale (likely SP5).

**Memorization check** becomes a standard post-training step: every
training-corpus prompt (not a 5-of-20 sample, as the spike ran) goes back
through the fine-tuned model, and the regurgitation rate is reported
alongside the held-out benchmark score. This is what distinguishes "pipeline
broken" from "corpus too small," and is cheap at this corpus's scale.

**Training** uses `mlx-lm` directly, not Unsloth's MLX backend (unverified
rank/alpha handling and prompt-token loss masking, per the original spec
§3.7). Corpus storage stays format-neutral; FIM-vs-chat rendering happens at
training time and stays deliberately deferred (original spec §3.6). Iteration
count is computed from corpus size × a target-epoch parameter, not accepted
as a raw iteration count — closing the spike's own trap (1000-iteration
default on n≈24 is hundreds of epochs of pure memorization) so it cannot
recur silently.

## 6. Skills, testing strategy, completion criteria

**Skills** (original spec §3.8, written when the convention they encode is
first established, not speculatively): `harvest-corpus` (extraction rules,
stdlib-only rule, pin enforcement, provenance), `verify-example` (the layered
oracle + gate contract of §3.4), `eval-run` (baseline ladder, results,
contamination gate).

**Testing strategy.** Per §3.4, every check capable of rejecting a candidate
before its terminal layer needs an adversarial fixture proving rejection
traces to the right layer, plus the meta-test asserting every registered
gate/check has one. Ordinary unit tests cover the rest (schema, provenance
serialization, pin enforcement). Verification tests run the real
pytest-subprocess path — no mocking the oracle, since that subprocess
boundary is precisely where the spike's defects lived.

**Long-running work.** Training runs, full-corpus memorization checks, and
gate sweeps that invoke the real oracle per example are genuinely long. Any
delegation of these to a subagent must state explicitly that the call blocks
and the agent must wait for it to return before reporting — the spike lost
two recovery cycles to a subagent backgrounding a long run and reporting done
prematurely.

## 7. Completion criteria

- Benchmark (§4) is provably disjoint from every corpus via the halting
  contamination gate.
- The oracle is demonstrated live-rejecting a planted f-string solution.
- Three baseline numbers exist — base zero-shot, strengthened docs-in-context,
  fine-tuned — all through one harness.
- Base model choice is recorded with the deployment-decoupling rationale
  (§4).
- The harvested corpus draws from the pinned `v3.14.5` tree with per-row
  provenance and a machine-enforced pin.
- One training run is scored against the baselines; the original spec's §3.2
  gate is adjudicated at whatever scale this rebuild's harvest reaches, or
  explicitly recorded as still-anchor-only if that scale is insufficient to
  adjudicate meaningfully — matching the spike's own honest framing rather
  than manufacturing a verdict. This is independent of the contamination
  gate in §5, which always halts on a detected duplicate regardless of
  corpus scale; "anchor-only" describes the §3.2 fine-tune-vs-retrieval
  verdict, never a relaxation of contamination enforcement.
- Every gate in `gates/`, plus the oracle and the same-file resolver, has a
  passing adversarial fixture, and the meta-test enforcing that coverage
  passes.
- The memorization check runs over the full training set, not a sample.
- The three skills exist and encode the conventions actually built.

**Non-criterion**, inherited from the original spec: beating the baseline is
not required. A well-measured negative result — including "the §3.2 gate
cannot be adjudicated at this scale" — closes this spec successfully.
