# satyrn-model

Verification, measurement, training, and evaluation infrastructure for
teaching code models post-cutoff Python features.

## Provider rebuild

This branch rebuilds the package that verifies externally produced datasets,
guards an independent benchmark, trains models, and evaluates results. It
replaces the retired placeholder scripts with versioned provider contracts and
reproducible run artifacts.

It does not harvest CPython, extract literals, author seeds, generate patterns,
or decide corpus composition. The t-string-data project owns those jobs and
publishes versioned dataset snapshots for this provider to ingest.

The throwaway spike proved a small corpus could memorize prompts without
generalizing, and exposed a recurring “wrong, but passes its own test” defect
class. This rebuild makes those failures structurally impossible where it can
and gives every remaining gate an executable adversarial witness. See the
[spike findings](docs/superpowers/research/2026-07-31-spike-findings.md).

Dataset producers provide reference programs, declarative checks, policy IDs,
and provenance—not trusted expected values. The provider executes each
reference in a fail-closed OS-sandboxed subprocess, derives observations, and
verifies candidates with typed failure stages. It owns contamination checks,
the benchmark, model baselines, training rendering and loss masking,
fine-tuning, memorization measurement, and evaluation.

The current design record is the
[SP0–SP2 rebuild spec](docs/superpowers/specs/2026-08-01-sp0-sp2-rebuild-design.md).
The implementation sequence is the
[provider plan](docs/superpowers/plans/2026-08-01-verification-measurement-training.md).

## Layout

- `src/satyrn_model/` — provider package
- `corpus/quarantine/` — retired examples of unverified provenance; seed
  material only, never corpus rows or benchmark tasks
- `docs/superpowers/{specs,plans,research}/` — design record
- `tests/` — pytest suite

## Development

```bash
uv sync
uv run pytest
uv run ruff check
uv run ty check
```

Requires Python 3.14+: t-strings do not parse on earlier interpreters.
