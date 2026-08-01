# satyrn-model

Verification, measurement, training, and evaluation infrastructure for
teaching code models post-cutoff Python features.

## Provider rebuild (in progress, this branch)

**What it is.** A rebuild of the package that verifies externally produced
datasets, guards an independent benchmark, trains models, and evaluates the
result. It replaces `make_data.py`, `main.py`, and `eval.py` with versioned
provider contracts and reproducible run artifacts.

It does not harvest CPython, extract literals, author seeds, generate patterns,
or decide corpus composition. The t-string-data effort on
`worktree-sp5-corpus-brainstorm` owns those jobs and publishes versioned dataset
snapshots for this provider to ingest.

**Why it's needed.** A throwaway spike (branch
`worktree-overnight-tstrings-spike`, not merged) already ran a version of
this pipeline end-to-end and proved the underlying loop works: the base model
emits zero t-strings, a LoRA fine-tune on a small corpus learns to reproduce
its own training prompts, and n=24 examples produce no generalization to
held-out tasks (memorization, not transfer). But the spike also surfaced a
recurring bug class — three separate defects, all "wrong, but passes its own
test," none caught by the test suite, only by someone actively trying to
break it. One of them appeared *inside* the gate built to stop its
predecessor. This rebuild exists to fix that class structurally rather than
carry the spike's code forward. Full history:
[spike findings](docs/superpowers/research/2026-07-31-spike-findings.md).

**How it will work.** Dataset producers provide reference programs,
declarative checks, policy IDs, and provenance—not trusted expected literals.
The provider executes each reference in a fail-closed OS-level sandboxed
subprocess, derives the
expected observations, and verifies candidates with typed failure stages.
Executable adversarial cases prove every stage. The same provider owns
contamination checks, the benchmark, model baselines, training rendering and
loss masking, fine-tuning, memorization measurement, and final evaluation.

The current design record is the
[SP0–SP2 rebuild spec](docs/superpowers/specs/2026-08-01-sp0-sp2-rebuild-design.md).
The executable successor is the
[provider implementation plan](docs/superpowers/plans/2026-08-01-verification-measurement-training.md).

## Pipeline (current `main`, being replaced by the rebuild above)

```bash
# 1. Generate verified training data (requires Python 3.14+)
python make_data.py

# 2. Train
python main.py

# 3. Evaluate the trained model
python eval.py
```

## Scripts

### `make_data.py` — generate and validate training data

Every candidate example is executed on the live interpreter and only written to
`data/pep750.jsonl` if it runs cleanly. Add new examples to the `EXAMPLES` list
at the top of the script.

```bash
python make_data.py                    # validate all examples, write JSONL
python make_data.py --validate-only    # validate all examples, no file write
python make_data.py -c "t'Hello {name}'"            # validate a single snippet
python make_data.py -c "..." -l "my test"           # with a custom label
```

| Flag | Description |
|------|-------------|
| `-v`, `--validate-only` | Run all examples through the interpreter, report pass/fail, don't write JSONL |
| `-c`, `--code` | Validate a single ad-hoc code snippet instead of built-in examples |
| `-l`, `--label` | Label for `--code` output (default: `<snippet>`) |

### `main.py` — train the model

Loads the JSONL via `datasets`, applies LoRA with Unsloth's MLX backend, and
trains with `MLXTrainer`. Saves the adapter to `./qwen2.5-coder-pep750/`.

```bash
python main.py
```

### `eval.py` — evaluate the trained model

Loads the fine-tuned adapter and generates code from prompts, then validates
each completion against the live Python 3.14 interpreter.

```bash
python eval.py                          # run all built-in eval prompts
python eval.py -p "..."                 # single ad-hoc prompt
python eval.py -n 3                     # first 3 built-in prompts only
python eval.py --no-validate            # skip validation, just print generations
python eval.py --max-tokens 512         # increase generation length
```

| Flag | Description |
|------|-------------|
| `-p`, `--prompt` | Single ad-hoc prompt to evaluate |
| `-n`, `--num-prompts` | Number of built-in prompts to evaluate (default: all) |
| `--no-validate` | Skip `exec()` validation — just print generated code |
| `--max-tokens` | Max tokens to generate (default: 256) |
