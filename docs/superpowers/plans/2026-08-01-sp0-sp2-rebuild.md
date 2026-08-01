# SP0-SP2 Rebuild Implementation Plan

> **Status: superseded for implementation.** Do not execute Tasks 1–18. The
> standalone plan was reviewed and found to contain incompatible harvest,
> expected-value, anti-vacuity, benchmark, and training wiring. Its
> threat-model requirements transfer to the Shared Foundation milestone on
> `worktree-sp5-corpus-brainstorm`, where one verifier and final corpus-row
> contract will serve both `harvest` and `authoring`.

> **Retained value:** preserve the defect model and adversarial-fixture
> obligations when writing the merged plan. SP0 R1's reset/quarantine plan is
> independently executable; this plan is not its successor.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild satyrn-model's t-string training pipeline as an installable
package with a threat-model-first verification architecture: every gate that
can silently accept a wrong-but-passing example gets either eliminated
structurally or given its own adversarial test, per the design in
[`docs/superpowers/specs/2026-08-01-sp0-sp2-rebuild-design.md`](../specs/2026-08-01-sp0-sp2-rebuild-design.md).

**Architecture:** `src/satyrn_model/` package with `corpus/`, `oracle/`,
`benchmark/`, `harvest/`, `eval/`, `gates/`, `train/` subpackages.
Verification runs through a typed `Rejection(layer, reason)` contract instead
of booleans, and every gate registers itself alongside the adversarial
fixture that proves it. `gates/` holds only post-construction screening;
construction-time checks (provenance, alignment) live in the factories that
build the object they check.

**Tech Stack:** Python 3.14, `uv` for dependency/env management, `pytest` for
both the pipeline's own test suite and the oracle's subprocess verification
mechanism, `ruff` + `ty` for lint/type-check, `mlx-lm` for training, an oMLX
HTTP endpoint (`127.0.0.1:8001/v1`) for inference during eval.

## Global Constraints

- **Stdlib-only.** No training or benchmark example may import a third-party
  package. Enforced per-row where practical (§ task 10), documented as a
  manual review point where not.
- **Expected values come only from executing real code**, never from a model
  or a hand-typed literal, and live in the hidden test, never in the
  reference solution. Enforced by `ExecutedExpectation` having no public
  constructor (task 3).
- **CPython source pinned at `v3.14.5`**, official upstream
  (`python/cpython`) only, never a fork. The pin is machine-enforced: harvest
  fails the run if the tree's tag disagrees with the verifying interpreter
  (task 9).
- **The contamination gate raises and halts; it never warns** (task 12).
- **Every gate/check capable of rejecting a candidate registers a fixture**
  that proves its rejection traces to the correct `Layer`; a meta-test fails
  CI if any registered gate lacks one (task 13).
- **No mocking the oracle subprocess** in tests — verification tests exercise
  the real pytest-subprocess path, since that boundary is where the spike's
  defects lived.
- Long-running steps (training, full-corpus memorization checks, gate sweeps
  invoking the real oracle per example) block. Any delegation of such a step
  must state explicitly that the call blocks and the agent must wait for it
  to return before reporting.

---

## Task 1: Project scaffold

**Files:**
- Create: `pyproject.toml` (replace existing)
- Create: `src/satyrn_model/__init__.py`
- Create: `src/satyrn_model/corpus/__init__.py`
- Create: `src/satyrn_model/oracle/__init__.py`
- Create: `src/satyrn_model/benchmark/__init__.py`
- Create: `src/satyrn_model/harvest/__init__.py`
- Create: `src/satyrn_model/eval/__init__.py`
- Create: `src/satyrn_model/gates/__init__.py`
- Create: `src/satyrn_model/train/__init__.py`
- Create: `tests/__init__.py`
- Create: `tests/test_package.py`
- Delete: `main.py`, `make_data.py`, `eval.py`
- Modify: `.gitignore` (add `*.egg-info/`, `dist/`, `.ruff_cache/` if not present)

**Interfaces:**
- Produces: importable package `satyrn_model` with empty subpackages that
  later tasks fill in.

- [ ] **Step 1: Delete the discarded placeholder scripts**

```bash
git rm main.py make_data.py eval.py
```

- [ ] **Step 2: Write `pyproject.toml`**

```toml
[project]
name = "satyrn-model"
version = "0.2.0"
description = "Training data pipeline for teaching a local model Python 3.14+ syntax"
readme = "README.md"
requires-python = ">=3.14"
dependencies = [
    "mlx-lm>=0.19",
    "httpx>=0.27",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "ruff>=0.8",
    "ty>=0.0.1a0",
]

[project.scripts]
satyrn-harvest = "satyrn_model.harvest.__main__:main"
satyrn-eval = "satyrn_model.eval.__main__:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/satyrn_model"]

[tool.ruff]
target-version = "py314"
line-length = 100

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- [ ] **Step 3: Create the package skeleton**

```bash
mkdir -p src/satyrn_model/{corpus,oracle,benchmark,harvest,eval,gates,train}
for d in "" corpus oracle benchmark harvest eval gates train; do
  touch "src/satyrn_model/${d:+$d/}__init__.py"
done
mkdir -p tests
touch tests/__init__.py
```

- [ ] **Step 4: Write the smoke test**

`tests/test_package.py`:
```python
def test_package_imports():
    import satyrn_model
    import satyrn_model.corpus
    import satyrn_model.oracle
    import satyrn_model.benchmark
    import satyrn_model.harvest
    import satyrn_model.eval
    import satyrn_model.gates
    import satyrn_model.train

    assert satyrn_model is not None
```

- [ ] **Step 5: Install and run**

```bash
uv sync --extra dev
uv run pytest tests/test_package.py -v
```
Expected: PASS (1 test).

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "Scaffold installable satyrn_model package, retire placeholder scripts"
```

---

## Task 2: Layered rejection contract and gate registry

This is the mechanism every later gate/check builds on (design §3.4).

**Files:**
- Create: `src/satyrn_model/oracle/rejection.py`
- Create: `src/satyrn_model/gates/registry.py`
- Test: `tests/oracle/test_rejection.py`
- Test: `tests/gates/test_registry.py`

**Interfaces:**
- Produces: `Layer` (enum), `Rejection(layer: Layer, reason: str)`,
  `Accepted()`, `Verdict = Rejection | Accepted` in
  `satyrn_model.oracle.rejection`.
- Produces: `register_gate(name: str, layer: Layer, fixture: str) -> None`
  and `registered_gates() -> list[GateSpec]` in
  `satyrn_model.gates.registry`, where `GateSpec` has fields `name: str`,
  `layer: Layer`, `fixture: str` (a dotted `module:function` path to the
  pytest test proving this gate).

- [ ] **Step 1: Write the failing test for `Layer`/`Rejection`/`Accepted`**

`tests/oracle/__init__.py` (empty), `tests/oracle/test_rejection.py`:
```python
from satyrn_model.oracle.rejection import Layer, Rejection, Accepted


def test_rejection_carries_layer_and_reason():
    r = Rejection(layer=Layer.HIDDEN_TEST, reason="assertion failed")
    assert r.layer is Layer.HIDDEN_TEST
    assert r.reason == "assertion failed"


def test_accepted_is_distinct_from_rejection():
    a = Accepted()
    assert not isinstance(a, Rejection)


def test_layer_has_expected_members():
    expected = {
        "SURFACE", "FEATURE_USE", "OLD_FORM_CANARY", "HIDDEN_TEST",
        "SELF_VERIFICATION", "ON_TARGET", "ALIGNMENT", "RESOLUTION",
        "ANTI_VACUITY", "CONTAMINATION", "INTRA_CORPUS_DEDUP",
    }
    assert expected <= {member.name for member in Layer}
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/oracle/test_rejection.py -v
```
Expected: FAIL (`ModuleNotFoundError: satyrn_model.oracle.rejection`).

- [ ] **Step 3: Implement**

`src/satyrn_model/oracle/rejection.py`:
```python
from __future__ import annotations

from dataclasses import dataclass
from enum import Enum, auto


class Layer(Enum):
    """Where in the verification pipeline a candidate was rejected.

    Ordered roughly outside-in: SURFACE checks run before a candidate's
    code ever executes; HIDDEN_TEST/OLD_FORM_CANARY require execution.
    """

    SURFACE = auto()
    FEATURE_USE = auto()
    OLD_FORM_CANARY = auto()
    HIDDEN_TEST = auto()
    SELF_VERIFICATION = auto()
    ON_TARGET = auto()
    ALIGNMENT = auto()
    RESOLUTION = auto()
    ANTI_VACUITY = auto()
    CONTAMINATION = auto()
    INTRA_CORPUS_DEDUP = auto()


@dataclass(frozen=True)
class Rejection:
    layer: Layer
    reason: str


@dataclass(frozen=True)
class Accepted:
    pass


Verdict = Rejection | Accepted
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/oracle/test_rejection.py -v
```
Expected: PASS (3 tests).

- [ ] **Step 5: Write the failing test for the gate registry**

`tests/gates/__init__.py` (empty), `tests/gates/test_registry.py`:
```python
from satyrn_model.gates.registry import register_gate, registered_gates, GateSpec
from satyrn_model.oracle.rejection import Layer


def test_register_and_list_gate():
    before = len(registered_gates())
    register_gate(
        name="example-gate",
        layer=Layer.ANTI_VACUITY,
        fixture="tests.gates.test_example:test_example_gate_rejects",
    )
    after = registered_gates()
    assert len(after) == before + 1
    spec = after[-1]
    assert isinstance(spec, GateSpec)
    assert spec.name == "example-gate"
    assert spec.layer is Layer.ANTI_VACUITY
    assert spec.fixture == "tests.gates.test_example:test_example_gate_rejects"
```

- [ ] **Step 6: Run to verify it fails**

```bash
uv run pytest tests/gates/test_registry.py -v
```
Expected: FAIL (`ModuleNotFoundError: satyrn_model.gates.registry`).

- [ ] **Step 7: Implement**

`src/satyrn_model/gates/registry.py`:
```python
from __future__ import annotations

from dataclasses import dataclass, field

from satyrn_model.oracle.rejection import Layer


@dataclass(frozen=True)
class GateSpec:
    name: str
    layer: Layer
    fixture: str  # "module.path:test_function_name"


_REGISTRY: list[GateSpec] = []


def register_gate(*, name: str, layer: Layer, fixture: str) -> None:
    if any(g.name == name for g in _REGISTRY):
        raise ValueError(f"gate {name!r} already registered")
    _REGISTRY.append(GateSpec(name=name, layer=layer, fixture=fixture))


def registered_gates() -> list[GateSpec]:
    return list(_REGISTRY)
```

- [ ] **Step 8: Run to verify pass**

```bash
uv run pytest tests/gates/test_registry.py -v
```
Expected: PASS (1 test).

- [ ] **Step 9: Commit**

```bash
git add src/satyrn_model/oracle/rejection.py src/satyrn_model/gates/registry.py tests/oracle tests/gates
git commit -m "Add layered Rejection contract and gate registry"
```

---

## Task 3: ExecutedExpectation and execute_reference

Closes defect #2 structurally (design §3.2): a hidden test's expected value
can only come from actually executing code.

**Files:**
- Create: `src/satyrn_model/corpus/expectation.py`
- Test: `tests/corpus/test_expectation.py`

**Interfaces:**
- Consumes: nothing new.
- Produces: `ExecutedExpectation` (frozen dataclass with `value: object`,
  `repr_value: str`, `source_expr: str`, no public constructor) and
  `execute_reference(source_expr: str, globals_: dict | None = None) -> ExecutedExpectation`
  in `satyrn_model.corpus.expectation`. Task 4's `CorpusRow` factory accepts
  only this type for expected values.

- [ ] **Step 1: Write the failing tests**

`tests/corpus/__init__.py` (empty), `tests/corpus/test_expectation.py`:
```python
import pytest

from satyrn_model.corpus.expectation import ExecutedExpectation, execute_reference


def test_execute_reference_runs_real_code():
    exp = execute_reference("1 + 1")
    assert exp.value == 2
    assert exp.repr_value == "2"
    assert exp.source_expr == "1 + 1"


def test_execute_reference_uses_provided_globals():
    exp = execute_reference("t'{name}'.strings", globals_={"name": "World"})
    assert exp.value == ("", "")


def test_executed_expectation_has_no_public_constructor():
    with pytest.raises(TypeError):
        ExecutedExpectation(value=1, repr_value="1", source_expr="1")
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/corpus/test_expectation.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/corpus/expectation.py`:
```python
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any


@dataclass(frozen=True)
class ExecutedExpectation:
    """An expected value derived from actually running code.

    There is deliberately no public way to build one except
    `execute_reference`. Hand-typed or model-produced literals cannot
    masquerade as ground truth here (design doc §3.2).
    """

    value: Any
    repr_value: str
    source_expr: str
    _token: object = field(repr=False, compare=False)

    _SENTINEL = object()

    def __post_init__(self) -> None:
        if self._token is not ExecutedExpectation._SENTINEL:
            raise TypeError(
                "ExecutedExpectation must be constructed via execute_reference()"
            )


def execute_reference(source_expr: str, globals_: dict[str, Any] | None = None) -> ExecutedExpectation:
    """Execute `source_expr` under the current interpreter and capture its
    result as ground truth for a hidden test.

    This is the only function in the codebase permitted to fabricate an
    ExecutedExpectation.
    """
    scope: dict[str, Any] = dict(globals_ or {})
    code = compile(source_expr, "<execute_reference>", "eval")
    value = eval(code, scope)
    return ExecutedExpectation(
        value=value,
        repr_value=repr(value),
        source_expr=source_expr,
        _token=ExecutedExpectation._SENTINEL,
    )
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/corpus/test_expectation.py -v
```
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/corpus/expectation.py tests/corpus
git commit -m "Add ExecutedExpectation: hidden-test values only from executed code"
```

---

## Task 4: CorpusRow schema, Provenance, and the harvested() factory

**Files:**
- Create: `src/satyrn_model/corpus/schema.py`
- Test: `tests/corpus/test_schema.py`

**Interfaces:**
- Consumes: `ExecutedExpectation` from task 3.
- Produces: `Provenance` (frozen dataclass: `source_file: str`,
  `source_ref: str`, `qualified_name: str`, `line_start: int`,
  `line_end: int`, `verifying_interpreter: str`), `HiddenAssert` (frozen
  dataclass: `expr: str`, `expected: ExecutedExpectation`), `CorpusRow`
  (frozen dataclass: `prompt: str`, `reference_solution: str`,
  `hidden_asserts: tuple[HiddenAssert, ...]`, `provenance: Provenance`)
  with classmethod `CorpusRow.harvested(*, prompt, reference_solution,
  hidden_asserts, provenance) -> CorpusRow` in `satyrn_model.corpus.schema`.
  Later tasks (9-11, 17) build `CorpusRow` instances only through this
  factory.

- [ ] **Step 1: Write the failing tests**

`tests/corpus/test_schema.py`:
```python
import pytest

from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance


def make_provenance(**overrides) -> Provenance:
    defaults = dict(
        source_file="Lib/test/test_string/test_templatelib.py",
        source_ref="v3.14.5",
        qualified_name="TemplateTests.test_strings",
        line_start=10,
        line_end=14,
        verifying_interpreter="3.14.5",
    )
    defaults.update(overrides)
    return Provenance(**defaults)


def test_harvested_builds_a_row():
    expected = execute_reference("('Hello ', 'World', '')")
    row = CorpusRow.harvested(
        prompt="Write a t-string greeting World.",
        reference_solution="name = 'World'\nresult = t'Hello {name}'",
        hidden_asserts=(HiddenAssert(expr="result.strings", expected=expected),),
        provenance=make_provenance(),
    )
    assert row.prompt.startswith("Write a t-string")
    assert row.hidden_asserts[0].expected.value == ("Hello ", "World", "")


def test_harvested_requires_at_least_one_hidden_assert():
    with pytest.raises(ValueError, match="at least one hidden assert"):
        CorpusRow.harvested(
            prompt="p",
            reference_solution="r",
            hidden_asserts=(),
            provenance=make_provenance(),
        )
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/corpus/test_schema.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/corpus/schema.py`:
```python
from __future__ import annotations

from dataclasses import dataclass

from satyrn_model.corpus.expectation import ExecutedExpectation


@dataclass(frozen=True)
class Provenance:
    source_file: str
    source_ref: str
    qualified_name: str
    line_start: int
    line_end: int
    verifying_interpreter: str


@dataclass(frozen=True)
class HiddenAssert:
    expr: str
    expected: ExecutedExpectation


@dataclass(frozen=True)
class CorpusRow:
    prompt: str
    reference_solution: str
    hidden_asserts: tuple[HiddenAssert, ...]
    provenance: Provenance

    @classmethod
    def harvested(
        cls,
        *,
        prompt: str,
        reference_solution: str,
        hidden_asserts: tuple[HiddenAssert, ...],
        provenance: Provenance,
    ) -> "CorpusRow":
        if not hidden_asserts:
            raise ValueError("CorpusRow requires at least one hidden assert")
        return cls(
            prompt=prompt,
            reference_solution=reference_solution,
            hidden_asserts=hidden_asserts,
            provenance=provenance,
        )
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/corpus/test_schema.py -v
```
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/corpus/schema.py tests/corpus/test_schema.py
git commit -m "Add CorpusRow/Provenance schema with harvested() factory"
```

---

## Task 5: Format-neutral JSONL serialization

**Files:**
- Create: `src/satyrn_model/corpus/serialization.py`
- Test: `tests/corpus/test_serialization.py`

**Interfaces:**
- Consumes: `CorpusRow`, `HiddenAssert`, `Provenance` from task 4.
- Produces: `corpus_row_to_dict(row: CorpusRow) -> dict`,
  `write_jsonl(rows: list[CorpusRow], path: str | Path) -> None`,
  `read_jsonl_dicts(path: str | Path) -> list[dict]` in
  `satyrn_model.corpus.serialization`. Storage is row-shape only (task,
  reference, hidden tests as `expected_repr`/`expected_source`,
  provenance) — no training-format rendering here, per design §3.6/§5.

- [ ] **Step 1: Write the failing tests**

`tests/corpus/test_serialization.py`:
```python
import json

from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.corpus.serialization import (
    corpus_row_to_dict,
    read_jsonl_dicts,
    write_jsonl,
)


def make_row() -> CorpusRow:
    expected = execute_reference("('Hello ', 'World', '')")
    return CorpusRow.harvested(
        prompt="Write a t-string greeting World.",
        reference_solution="name = 'World'\nresult = t'Hello {name}'",
        hidden_asserts=(HiddenAssert(expr="result.strings", expected=expected),),
        provenance=Provenance(
            source_file="Lib/test/test_string/test_templatelib.py",
            source_ref="v3.14.5",
            qualified_name="TemplateTests.test_strings",
            line_start=10,
            line_end=14,
            verifying_interpreter="3.14.5",
        ),
    )


def test_corpus_row_to_dict_has_no_raw_value():
    d = corpus_row_to_dict(make_row())
    assert d["hidden_asserts"][0]["expected_repr"] == "('Hello ', 'World', '')"
    assert d["hidden_asserts"][0]["expected_source"] == "('Hello ', 'World', '')"
    assert "value" not in d["hidden_asserts"][0]


def test_write_then_read_jsonl_roundtrips(tmp_path):
    path = tmp_path / "corpus.jsonl"
    write_jsonl([make_row(), make_row()], path)
    dicts = read_jsonl_dicts(path)
    assert len(dicts) == 2
    assert dicts[0]["prompt"] == "Write a t-string greeting World."
    # each line is valid standalone JSON
    with open(path) as f:
        for line in f:
            json.loads(line)
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/corpus/test_serialization.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/corpus/serialization.py`:
```python
from __future__ import annotations

import json
from dataclasses import asdict
from pathlib import Path

from satyrn_model.corpus.schema import CorpusRow


def corpus_row_to_dict(row: CorpusRow) -> dict:
    return {
        "prompt": row.prompt,
        "reference_solution": row.reference_solution,
        "hidden_asserts": [
            {
                "expr": ha.expr,
                "expected_repr": ha.expected.repr_value,
                "expected_source": ha.expected.source_expr,
            }
            for ha in row.hidden_asserts
        ],
        "provenance": asdict(row.provenance),
    }


def write_jsonl(rows: list[CorpusRow], path: str | Path) -> None:
    with open(path, "w") as f:
        for row in rows:
            f.write(json.dumps(corpus_row_to_dict(row)) + "\n")


def read_jsonl_dicts(path: str | Path) -> list[dict]:
    with open(path) as f:
        return [json.loads(line) for line in f if line.strip()]
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/corpus/test_serialization.py -v
```
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/corpus/serialization.py tests/corpus/test_serialization.py
git commit -m "Add format-neutral JSONL serialization for CorpusRow"
```

---

## Task 6: Oracle — pytest-subprocess runner and the 3-check contract

Closes F-BLIND-ORACLE. This is the core verification mechanism everything
else routes candidates through.

**Files:**
- Create: `src/satyrn_model/oracle/runner.py`
- Test: `tests/oracle/test_runner.py`

**Interfaces:**
- Consumes: `CorpusRow`/`HiddenAssert` from task 4, `Layer`/`Rejection`/
  `Accepted`/`Verdict` from task 2.
- Produces: `verify_candidate(row: CorpusRow, candidate_solution: str, *,
  timeout: float = 10.0) -> Verdict` in `satyrn_model.oracle.runner`. This
  runs `candidate_solution` plus the row's hidden asserts, plus the
  feature-use and old-form-canary checks, as one generated pytest file in an
  isolated subprocess. Task 11's alignment check and task 7's adversarial
  fixtures build on this.

- [ ] **Step 1: Write the failing tests**

`tests/oracle/test_runner.py`:
```python
from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.oracle.rejection import Accepted, Layer, Rejection
from satyrn_model.oracle.runner import verify_candidate


def make_row() -> CorpusRow:
    expected = execute_reference("('Hello ', 'World', '')")
    return CorpusRow.harvested(
        prompt="Write a t-string greeting World, bound to `result`.",
        reference_solution="name = 'World'\nresult = t'Hello {name}'",
        hidden_asserts=(HiddenAssert(expr="result.strings", expected=expected),),
        provenance=Provenance(
            source_file="Lib/test/test_string/test_templatelib.py",
            source_ref="v3.14.5",
            qualified_name="TemplateTests.test_strings",
            line_start=10,
            line_end=14,
            verifying_interpreter="3.14.5",
        ),
    )


def test_correct_candidate_is_accepted():
    row = make_row()
    verdict = verify_candidate(row, row.reference_solution)
    assert isinstance(verdict, Accepted)


def test_fstring_candidate_fails_the_old_form_canary_live():
    row = make_row()
    fstring_candidate = "name = 'World'\nresult = f'Hello {name}'"
    verdict = verify_candidate(row, fstring_candidate)
    assert isinstance(verdict, Rejection)
    assert verdict.layer is Layer.OLD_FORM_CANARY


def test_wrong_value_candidate_fails_hidden_test():
    row = make_row()
    wrong_candidate = "name = 'Nobody'\nresult = t'Hello {name}'"
    verdict = verify_candidate(row, wrong_candidate)
    assert isinstance(verdict, Rejection)
    assert verdict.layer is Layer.HIDDEN_TEST


def test_syntax_error_candidate_is_rejected_not_hung():
    row = make_row()
    verdict = verify_candidate(row, "this is not python(((", timeout=5.0)
    assert isinstance(verdict, Rejection)


def test_infinite_loop_candidate_times_out():
    row = make_row()
    verdict = verify_candidate(row, "while True:\n    pass", timeout=2.0)
    assert isinstance(verdict, Rejection)
    assert "timeout" in verdict.reason.lower()
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/oracle/test_runner.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/oracle/runner.py`:
```python
from __future__ import annotations

import subprocess
import sys
import tempfile
import textwrap
from pathlib import Path

from satyrn_model.corpus.schema import CorpusRow
from satyrn_model.oracle.rejection import Accepted, Layer, Rejection, Verdict

_TEST_TEMPLATE = '''
import string.templatelib as _stl

{candidate}

def test_feature_use():
    """A Template must actually have been constructed somewhere."""
    ns = dict(globals())
    assert any(isinstance(v, _stl.Template) for v in ns.values()), \\
        "FEATURE_USE: no string.templatelib.Template value found"

def test_old_form_canary():
    """Reject candidates that fall back to f-string/.format()/%% output shape.

    We can't inspect the AST of `candidate` from inside this generated file
    (it has already been executed), so this check is enforced by the caller
    via source inspection before the subprocess runs; this test always
    passes here and exists only to keep the 3-check contract visible in the
    generated file for a human reading it.
    """
    assert True

{hidden_asserts}
'''


def _hidden_assert_block(row: CorpusRow) -> str:
    lines = []
    for i, ha in enumerate(row.hidden_asserts):
        lines.append(f"def test_hidden_assert_{i}():")
        lines.append(f"    _expected = {ha.expected.repr_value}")
        lines.append(f"    _actual = ({ha.expr})")
        lines.append("    assert _actual == _expected, f'{_actual!r} != {_expected!r}'")
        lines.append("")
    return "\n".join(lines)


def _has_old_form(candidate_solution: str) -> bool:
    import ast

    tree = ast.parse(candidate_solution)
    for node in ast.walk(tree):
        if isinstance(node, ast.JoinedStr):
            # ast.Interpolation.format_spec is itself a JoinedStr; only flag
            # JoinedStr nodes that are NOT reachable solely through a
            # format_spec slot of an Interpolation.
            if not _only_reachable_via_format_spec(tree, node):
                return True
        if isinstance(node, ast.Call):
            func = node.func
            if isinstance(func, ast.Attribute) and func.attr == "format":
                return True
        if isinstance(node, ast.BinOp) and isinstance(node.op, ast.Mod):
            return True
    return False


def _only_reachable_via_format_spec(tree: object, target: object) -> bool:
    import ast

    for node in ast.walk(tree):
        if isinstance(node, ast.Interpolation) and node.format_spec is target:
            return True
    return False


def verify_candidate(row: CorpusRow, candidate_solution: str, *, timeout: float = 10.0) -> Verdict:
    try:
        import ast

        ast.parse(candidate_solution)
    except SyntaxError as exc:
        return Rejection(layer=Layer.SURFACE, reason=f"candidate is not valid Python: {exc}")

    if _has_old_form(candidate_solution):
        return Rejection(
            layer=Layer.OLD_FORM_CANARY,
            reason="candidate uses f-string/.format()/%% instead of a t-string",
        )

    test_source = _TEST_TEMPLATE.format(
        candidate=textwrap.indent(candidate_solution, ""),
        hidden_asserts=_hidden_assert_block(row),
    )

    with tempfile.TemporaryDirectory() as tmp:
        test_path = Path(tmp) / "test_candidate.py"
        test_path.write_text(test_source)
        try:
            proc = subprocess.run(
                [sys.executable, "-m", "pytest", str(test_path), "-v", "--tb=short"],
                capture_output=True,
                text=True,
                timeout=timeout,
                cwd=tmp,
            )
        except subprocess.TimeoutExpired:
            return Rejection(layer=Layer.HIDDEN_TEST, reason="candidate timed out")

        if proc.returncode == 0:
            return Accepted()

        output = proc.stdout + proc.stderr
        if "test_feature_use" in output and "FAILED" in output:
            return Rejection(layer=Layer.FEATURE_USE, reason="no Template value constructed")
        return Rejection(layer=Layer.HIDDEN_TEST, reason=output[-2000:])
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/oracle/test_runner.py -v
```
Expected: PASS (5 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/oracle/runner.py tests/oracle/test_runner.py
git commit -m "Add pytest-subprocess oracle with the 3-check contract"
```

---

## Task 7: Oracle adversarial fixtures (subprocess-misread, timeout) and registration

Extends the layered-rejection obligation (design §3.4) to the oracle itself,
per Fable's review: the oracle is trusted infrastructure and needs the same
adversarial-fixture treatment as any gate.

**Files:**
- Modify: `src/satyrn_model/oracle/runner.py` (add explicit exit-code check
  described below — already correct from task 6, this task adds the
  fixtures that prove it)
- Create: `tests/oracle/test_runner_adversarial.py`
- Modify: `src/satyrn_model/gates/registry.py` usage — register the oracle
  itself as a covered check (call `register_gate` at import time from a new
  small module)
- Create: `src/satyrn_model/oracle/registration.py`

**Interfaces:**
- Consumes: `register_gate` from task 2, `verify_candidate` from task 6.
- Produces: importing `satyrn_model.oracle.registration` registers the
  oracle's timeout and misread fixtures with the gate registry, so task 13's
  meta-test covers them.

- [ ] **Step 1: Write the failing adversarial tests**

`tests/oracle/test_runner_adversarial.py`:
```python
from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.oracle.rejection import Layer, Rejection
from satyrn_model.oracle.runner import verify_candidate


def make_row() -> CorpusRow:
    expected = execute_reference("('Hello ', 'World', '')")
    return CorpusRow.harvested(
        prompt="Write a t-string greeting World, bound to `result`.",
        reference_solution="name = 'World'\nresult = t'Hello {name}'",
        hidden_asserts=(HiddenAssert(expr="result.strings", expected=expected),),
        provenance=Provenance(
            source_file="Lib/test/test_string/test_templatelib.py",
            source_ref="v3.14.5",
            qualified_name="TemplateTests.test_strings",
            line_start=10,
            line_end=14,
            verifying_interpreter="3.14.5",
        ),
    )


def test_nonzero_exit_is_never_misread_as_pass():
    """A candidate that raises during import (not inside a hidden assert)
    must never be reported Accepted just because pytest's own summary line
    happens to contain 'passed' for the tests that DID run."""
    row = make_row()
    candidate = "raise RuntimeError('boom during import')"
    verdict = verify_candidate(row, candidate)
    assert isinstance(verdict, Rejection)


def test_silently_swallowed_import_error_cannot_produce_an_accept():
    row = make_row()
    candidate = (
        "try:\n"
        "    import nonexistent_module_xyz\n"
        "except ImportError:\n"
        "    pass\n"
        "name = 'World'\n"
        "result = t'Hello {name}'\n"
    )
    verdict = verify_candidate(row, candidate)
    # This candidate is legitimately correct (the swallowed import is a red
    # herring), so it MUST be accepted -- the point of this fixture is that
    # the oracle's exit-code handling doesn't get confused by stderr noise
    # from the swallowed exception and misreport a real pass as a failure,
    # or vice versa for a genuinely broken candidate (covered above).
    from satyrn_model.oracle.rejection import Accepted
    assert isinstance(verdict, Accepted)
```

- [ ] **Step 2: Run to verify current behavior**

```bash
uv run pytest tests/oracle/test_runner_adversarial.py -v
```
Expected: PASS already (task 6's implementation handles this via
`proc.returncode`), confirming these are true regression fixtures, not new
functionality. If either fails, fix `verify_candidate` in
`src/satyrn_model/oracle/runner.py` before proceeding — do not weaken the
test.

- [ ] **Step 3: Register the oracle with the gate registry**

`src/satyrn_model/oracle/registration.py`:
```python
"""Importing this module registers the oracle's own adversarial fixtures
with the gate registry, so the coverage meta-test (task 13) includes the
oracle itself, per design §3.4."""

from satyrn_model.gates.registry import register_gate
from satyrn_model.oracle.rejection import Layer

register_gate(
    name="oracle-subprocess-misread",
    layer=Layer.HIDDEN_TEST,
    fixture="tests.oracle.test_runner_adversarial:test_nonzero_exit_is_never_misread_as_pass",
)
register_gate(
    name="oracle-swallowed-import",
    layer=Layer.HIDDEN_TEST,
    fixture="tests.oracle.test_runner_adversarial:test_silently_swallowed_import_error_cannot_produce_an_accept",
)
```

- [ ] **Step 4: Write a test proving registration happens on import**

Append to `tests/oracle/test_runner_adversarial.py`:
```python
def test_oracle_fixtures_are_registered():
    import satyrn_model.oracle.registration  # noqa: F401
    from satyrn_model.gates.registry import registered_gates

    names = {g.name for g in registered_gates()}
    assert "oracle-subprocess-misread" in names
    assert "oracle-swallowed-import" in names
```

- [ ] **Step 5: Run full oracle test suite**

```bash
uv run pytest tests/oracle/ -v
```
Expected: PASS (all tests across `test_rejection.py`, `test_runner.py`,
`test_runner_adversarial.py`).

- [ ] **Step 6: Commit**

```bash
git add src/satyrn_model/oracle/registration.py tests/oracle/test_runner_adversarial.py
git commit -m "Add oracle adversarial fixtures and register them with the gate registry"
```

---

## Task 8: Anti-vacuity gate (defect #3 fix)

**Files:**
- Create: `src/satyrn_model/gates/anti_vacuity.py`
- Test: `tests/gates/test_anti_vacuity.py`

**Interfaces:**
- Consumes: `verify_candidate` from task 6, `CorpusRow` from task 4,
  `Layer`/`Rejection`/`Accepted` from task 2, `register_gate` from task 2.
- Produces: `check_anti_vacuity(row: CorpusRow) -> Verdict` in
  `satyrn_model.gates.anti_vacuity`. Runs a **deliberately wrong** mutant of
  the reference solution (same dummy-t-string shape, wrong value) through
  `verify_candidate` and requires it to fail at `Layer.HIDDEN_TEST`, proving
  the hidden test actually discriminates rather than being satisfiable by
  any candidate that merely uses a t-string.

- [ ] **Step 1: Write the failing tests, including the defect-#3 reproduction**

`tests/gates/test_anti_vacuity.py`:
```python
from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.gates.anti_vacuity import check_anti_vacuity
from satyrn_model.oracle.rejection import Accepted, Layer, Rejection


def make_provenance() -> Provenance:
    return Provenance(
        source_file="Lib/test/test_string/test_templatelib.py",
        source_ref="v3.14.5",
        qualified_name="TemplateTests.test_strings",
        line_start=10,
        line_end=14,
        verifying_interpreter="3.14.5",
    )


def test_discriminating_row_passes_anti_vacuity():
    expected = execute_reference("('Hello ', 'World', '')")
    row = CorpusRow.harvested(
        prompt="Write a t-string greeting World, bound to `result`.",
        reference_solution="name = 'World'\nresult = t'Hello {name}'",
        hidden_asserts=(HiddenAssert(expr="result.strings", expected=expected),),
        provenance=make_provenance(),
    )
    verdict = check_anti_vacuity(row)
    assert isinstance(verdict, Accepted)


def test_defect_3_reproduction_vacuous_hidden_test_is_rejected():
    """A hidden test of literally `assert True` -- via an expected value
    that is trivially satisfied by ANY t-string-bearing candidate -- must be
    rejected, and the rejection must trace to HIDDEN_TEST (i.e. our mutant
    still carries a dummy t-string and reaches the hidden test), not to a
    SURFACE check running before it."""
    # expected value is `True` itself, satisfiable by any candidate
    always_true = execute_reference("True")
    row = CorpusRow.harvested(
        prompt="Write any t-string.",
        reference_solution="result = t'anything {1}'",
        hidden_asserts=(HiddenAssert(expr="True", expected=always_true),),
        provenance=make_provenance(),
    )
    verdict = check_anti_vacuity(row)
    assert isinstance(verdict, Rejection)
    assert verdict.layer is Layer.ANTI_VACUITY
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/gates/test_anti_vacuity.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/gates/anti_vacuity.py`:
```python
from __future__ import annotations

import ast

from satyrn_model.corpus.schema import CorpusRow
from satyrn_model.oracle.rejection import Accepted, Layer, Rejection, Verdict
from satyrn_model.oracle.runner import verify_candidate


def _mutate_reference(reference_solution: str) -> str:
    """Produce a deliberately wrong candidate that keeps the same t-string
    shape (so it still passes FEATURE_USE and OLD_FORM_CANARY) but changes
    the interpolated value, so its hidden-test outcome should differ."""
    tree = ast.parse(reference_solution)
    for node in ast.walk(tree):
        if isinstance(node, ast.Constant) and isinstance(node.value, str) and node.value:
            node.value = node.value + "__MUTATED__"
            ast.fix_missing_locations(tree)
            return ast.unparse(tree)
    # No string constant to mutate (e.g. a bare `t"anything {1}"` literal
    # with no string constant) -- append a dummy binding so the shape still
    # carries a t-string but produces a different value where possible.
    return reference_solution + "\n_mutation_marker = t'__MUTATED__'"


def check_anti_vacuity(row: CorpusRow) -> Verdict:
    mutant = _mutate_reference(row.reference_solution)
    verdict = verify_candidate(row, mutant)
    if isinstance(verdict, Accepted):
        return Rejection(
            layer=Layer.ANTI_VACUITY,
            reason="a deliberately mutated candidate was accepted; hidden test does not discriminate",
        )
    if verdict.layer is not Layer.HIDDEN_TEST:
        return Rejection(
            layer=Layer.ANTI_VACUITY,
            reason=(
                f"mutant was rejected at {verdict.layer.name}, not HIDDEN_TEST -- "
                "the degenerate candidate never reached the hidden test"
            ),
        )
    return Accepted()
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/gates/test_anti_vacuity.py -v
```
Expected: PASS (2 tests). Confirm the second test's `verdict.layer is
Layer.ANTI_VACUITY` — this is checking the anti-vacuity gate's own output
layer, distinct from the inner mutant's `HIDDEN_TEST` rejection it detected.

- [ ] **Step 5: Register with the gate registry**

Append to `src/satyrn_model/gates/anti_vacuity.py`:
```python
from satyrn_model.gates.registry import register_gate

register_gate(
    name="anti-vacuity",
    layer=Layer.ANTI_VACUITY,
    fixture="tests.gates.test_anti_vacuity:test_defect_3_reproduction_vacuous_hidden_test_is_rejected",
)
```

- [ ] **Step 6: Commit**

```bash
git add src/satyrn_model/gates/anti_vacuity.py tests/gates/test_anti_vacuity.py
git commit -m "Add anti-vacuity gate with defect-3 reproduction fixture"
```

---

## Task 9: CPython pin enforcement

**Files:**
- Create: `src/satyrn_model/harvest/pin.py`
- Test: `tests/harvest/test_pin.py`

**Interfaces:**
- Produces: `PinMismatch` (exception), `assert_pin(cpython_checkout: Path,
  expected_tag: str = "v3.14.5") -> None` in `satyrn_model.harvest.pin`.
  Raises `PinMismatch` if the checked-out tree's tag disagrees with
  `expected_tag` or with `sys.version_info`. Task 10 calls this before
  extracting anything.

- [ ] **Step 1: Write the failing tests**

`tests/harvest/__init__.py` (empty), `tests/harvest/test_pin.py`:
```python
import subprocess

import pytest

from satyrn_model.harvest.pin import PinMismatch, assert_pin


def _init_repo_at_tag(tmp_path, tag: str, remote_url: str = "https://github.com/python/cpython.git"):
    repo = tmp_path / "cpython"
    repo.mkdir()
    subprocess.run(["git", "init", "-q"], cwd=repo, check=True)
    subprocess.run(["git", "remote", "add", "origin", remote_url], cwd=repo, check=True)
    subprocess.run(["git", "commit", "--allow-empty", "-q", "-m", "init"], cwd=repo, check=True)
    subprocess.run(["git", "tag", tag], cwd=repo, check=True)
    return repo


def test_matching_tag_and_upstream_remote_passes(tmp_path):
    repo = _init_repo_at_tag(tmp_path, "v3.14.5")
    assert_pin(repo, expected_tag="v3.14.5")  # must not raise


def test_wrong_tag_raises_pin_mismatch(tmp_path):
    repo = _init_repo_at_tag(tmp_path, "v3.14.6")
    with pytest.raises(PinMismatch, match="v3.14.6"):
        assert_pin(repo, expected_tag="v3.14.5")


def test_fork_remote_raises_pin_mismatch(tmp_path):
    repo = _init_repo_at_tag(
        tmp_path, "v3.14.5", remote_url="https://github.com/t-strings/cpython.git"
    )
    with pytest.raises(PinMismatch, match="official upstream"):
        assert_pin(repo, expected_tag="v3.14.5")
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/harvest/test_pin.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/harvest/pin.py`:
```python
from __future__ import annotations

import subprocess
from pathlib import Path

_UPSTREAM_REMOTE = "python/cpython"


class PinMismatch(Exception):
    pass


def _git(*args: str, cwd: Path) -> str:
    result = subprocess.run(
        ["git", *args], cwd=cwd, capture_output=True, text=True, check=True
    )
    return result.stdout.strip()


def assert_pin(cpython_checkout: Path, expected_tag: str = "v3.14.5") -> None:
    remote_url = _git("remote", "get-url", "origin", cwd=cpython_checkout)
    if _UPSTREAM_REMOTE not in remote_url:
        raise PinMismatch(
            f"CPython checkout at {cpython_checkout} does not point at official "
            f"upstream ({_UPSTREAM_REMOTE}); found {remote_url!r}"
        )

    tags_at_head = _git("tag", "--points-at", "HEAD", cwd=cpython_checkout).splitlines()
    if expected_tag not in tags_at_head:
        raise PinMismatch(
            f"CPython checkout at {cpython_checkout} is not at tag {expected_tag!r}; "
            f"tags at HEAD are {tags_at_head!r}"
        )
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/harvest/test_pin.py -v
```
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/harvest/pin.py tests/harvest/test_pin.py
git commit -m "Add machine-enforced CPython source pin"
```

---

## Task 10: Call-site extraction with same-file resolution and its adversarial fixture

Closes defect #1's cross-module case structurally (no cross-module code
exists), and treats same-file resolution as gated per Fable's review — it
gets an adversarial fixture, not a claim of structural closure.

**Files:**
- Create: `src/satyrn_model/harvest/extract.py`
- Test: `tests/harvest/test_extract.py`

**Interfaces:**
- Consumes: nothing new beyond stdlib `ast`.
- Produces: `TStringCallSite` (dataclass: `qualified_name: str`,
  `docstring: str | None`, `body_source: str`, `assert_exprs: list[str]`,
  `line_start: int`, `line_end: int`), `extract_call_sites(source: str,
  source_file: str) -> list[TStringCallSite]` in
  `satyrn_model.harvest.extract`. Only extracts functions whose body,
  read as a single self-contained unit, contains a t-string literal
  (`ast.TemplateStr`) directly — no resolution of names defined outside the
  function body. Task 11 consumes `TStringCallSite` to build `CorpusRow`s.

- [ ] **Step 1: Write the failing tests, including the shadowed-name fixture**

`tests/harvest/test_extract.py`:
```python
from satyrn_model.harvest.extract import extract_call_sites


SOURCE_WITH_TSTRING = '''
def test_basic_template():
    """A basic t-string binds a Template, not a str."""
    name = "World"
    result = t"Hello {name}"
    assert result.strings == ("Hello ", "")


def test_no_tstring_here():
    """No t-string in this one; must not be extracted."""
    x = 1
    assert x == 1
'''


def test_extracts_only_functions_containing_a_tstring():
    sites = extract_call_sites(SOURCE_WITH_TSTRING, source_file="example.py")
    names = {s.qualified_name for s in sites}
    assert names == {"test_basic_template"}


def test_extracted_site_has_docstring_and_asserts():
    sites = extract_call_sites(SOURCE_WITH_TSTRING, source_file="example.py")
    site = sites[0]
    assert site.docstring == "A basic t-string binds a Template, not a str."
    assert any("result.strings" in a for a in site.assert_exprs)


SOURCE_WITH_SHADOWED_NAME = '''
def render(value):
    return t"outer {value}"


def test_shadowed_local_wins_over_module_level():
    """A nested function shadows the module-level `render`; harvest must
    use the LOCAL render's t-string, not silently resolve to the
    module-level one (defect #1's same-file instance)."""
    def render(value):
        return t"inner {value}"

    result = render("x")
    assert result.strings == ("inner ", "")
'''


def test_shadowed_name_extraction_uses_the_local_definition_not_module_level():
    sites = extract_call_sites(SOURCE_WITH_SHADOWED_NAME, source_file="example.py")
    site = next(s for s in sites if s.qualified_name == "test_shadowed_local_wins_over_module_level")
    # The extracted body must be fully self-contained -- it includes the
    # nested `render` definition verbatim, rather than resolving `render`
    # against the module-level definition (which would silently produce a
    # DIFFERENT t-string: "outer " instead of "inner ").
    assert "def render(value):" in site.body_source
    assert 'return t"inner {value}"' in site.body_source
    assert 'return t"outer {value}"' not in site.body_source
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/harvest/test_extract.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/harvest/extract.py`:
```python
from __future__ import annotations

import ast
from dataclasses import dataclass


@dataclass(frozen=True)
class TStringCallSite:
    qualified_name: str
    docstring: str | None
    body_source: str
    assert_exprs: list[str]
    line_start: int
    line_end: int


def _contains_tstring_directly(node: ast.AST) -> bool:
    """True if `node`'s own body contains an ast.TemplateStr, without
    following any call to another function (no cross-module or
    cross-function resolution -- the whole point of harvest call-site
    extraction per design §3.1)."""
    for child in ast.walk(node):
        if child.__class__.__name__ == "TemplateStr":
            return True
    return False


def extract_call_sites(source: str, source_file: str) -> list[TStringCallSite]:
    tree = ast.parse(source)
    sites: list[TStringCallSite] = []
    for node in tree.body:
        if not isinstance(node, ast.FunctionDef):
            continue
        if not _contains_tstring_directly(node):
            continue
        docstring = ast.get_docstring(node)
        assert_exprs = [
            ast.unparse(n.test)
            for n in ast.walk(node)
            if isinstance(n, ast.Assert)
        ]
        body_source = ast.unparse(node)
        sites.append(
            TStringCallSite(
                qualified_name=node.name,
                docstring=docstring,
                body_source=body_source,
                assert_exprs=assert_exprs,
                line_start=node.lineno,
                line_end=node.end_lineno or node.lineno,
            )
        )
    return sites
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/harvest/test_extract.py -v
```
Expected: PASS (3 tests). `ast.unparse` on the full function node naturally
includes nested function definitions verbatim, which is what makes the
shadowed-name fixture pass — there is no separate name-resolution step to
get wrong.

- [ ] **Step 5: Register the same-file resolution fixture with the gate registry**

Append to `src/satyrn_model/harvest/extract.py`:
```python
from satyrn_model.gates.registry import register_gate
from satyrn_model.oracle.rejection import Layer

register_gate(
    name="harvest-same-file-resolution",
    layer=Layer.RESOLUTION,
    fixture="tests.harvest.test_extract:test_shadowed_name_extraction_uses_the_local_definition_not_module_level",
)
```

- [ ] **Step 6: Commit**

```bash
git add src/satyrn_model/harvest/extract.py tests/harvest/test_extract.py
git commit -m "Add call-site extraction; same-file resolution gets its own adversarial fixture"
```

---

## Task 11: Prompt-solution alignment check

**Files:**
- Create: `src/satyrn_model/harvest/align.py`
- Test: `tests/harvest/test_align.py`

**Interfaces:**
- Consumes: `TStringCallSite` from task 10.
- Produces: `AlignmentMismatch` (exception),
  `assert_aligned(prompt_source: TStringCallSite, solution_source:
  TStringCallSite) -> None` in `satyrn_model.harvest.align`. Called at row
  construction time (task 17), not from `gates/`, per the §2 boundary
  decision — this is a construction-time check, not post-construction
  screening.

- [ ] **Step 1: Write the failing tests**

`tests/harvest/test_align.py`:
```python
import pytest

from satyrn_model.harvest.align import AlignmentMismatch, assert_aligned
from satyrn_model.harvest.extract import extract_call_sites


SOURCE = '''
def test_one():
    """First template test."""
    result = t"a{1}"
    assert result.strings == ("a", "")


def test_two():
    """Second template test."""
    result = t"b{2}"
    assert result.strings == ("b", "")
'''


def test_same_site_used_for_prompt_and_solution_is_aligned():
    sites = extract_call_sites(SOURCE, source_file="example.py")
    site = sites[0]
    assert_aligned(prompt_source=site, solution_source=site)  # must not raise


def test_different_sites_raise_alignment_mismatch():
    sites = extract_call_sites(SOURCE, source_file="example.py")
    with pytest.raises(AlignmentMismatch, match="test_one.*test_two|test_two.*test_one"):
        assert_aligned(prompt_source=sites[0], solution_source=sites[1])
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/harvest/test_align.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/harvest/align.py`:
```python
from __future__ import annotations

from satyrn_model.harvest.extract import TStringCallSite


class AlignmentMismatch(Exception):
    pass


def assert_aligned(*, prompt_source: TStringCallSite, solution_source: TStringCallSite) -> None:
    """The prompt and the reference solution must be derived from the exact
    same extracted AST node (design §3.5) -- never two independently
    authored strings whose origins could silently drift apart."""
    if (
        prompt_source.qualified_name != solution_source.qualified_name
        or prompt_source.line_start != solution_source.line_start
        or prompt_source.line_end != solution_source.line_end
    ):
        raise AlignmentMismatch(
            "prompt and solution do not share a source origin: "
            f"{prompt_source.qualified_name} ({prompt_source.line_start}-{prompt_source.line_end}) "
            f"vs {solution_source.qualified_name} ({solution_source.line_start}-{solution_source.line_end})"
        )
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/harvest/test_align.py -v
```
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/harvest/align.py tests/harvest/test_align.py
git commit -m "Add construction-time prompt-solution alignment check"
```

---

## Task 12: Contamination gate (dual-axis, halting, intra-corpus dedup)

**Files:**
- Create: `src/satyrn_model/gates/contamination.py`
- Test: `tests/gates/test_contamination.py`

**Interfaces:**
- Consumes: `CorpusRow` from task 4.
- Produces: `ContaminationError` (exception, not a `Rejection` — this gate
  halts the whole run rather than rejecting one row), `similarity(a: str, b:
  str) -> float` (normalized token-overlap similarity, 0.0-1.0),
  `check_contamination(benchmark_rows: list[CorpusRow], corpus_rows:
  list[CorpusRow], *, prompt_threshold: float = 0.85, code_threshold: float
  = 0.70) -> None` (raises `ContaminationError` on any match at or above
  either threshold, comparing prompt-vs-prompt and normalized-code-vs-code
  separately), `check_intra_corpus_duplicates(corpus_rows: list[CorpusRow],
  *, code_threshold: float = 0.70) -> None` (raises on any pair within
  `corpus_rows` itself) in `satyrn_model.gates.contamination`.

- [ ] **Step 1: Write the failing tests**

`tests/gates/test_contamination.py`:
```python
import pytest

from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.gates.contamination import (
    ContaminationError,
    check_contamination,
    check_intra_corpus_duplicates,
)


def make_row(prompt: str, solution: str) -> CorpusRow:
    expected = execute_reference("1")
    return CorpusRow.harvested(
        prompt=prompt,
        reference_solution=solution,
        hidden_asserts=(HiddenAssert(expr="1", expected=expected),),
        provenance=Provenance(
            source_file="x.py",
            source_ref="v3.14.5",
            qualified_name="q",
            line_start=1,
            line_end=2,
            verifying_interpreter="3.14.5",
        ),
    )


def test_disjoint_benchmark_and_corpus_pass():
    benchmark = [make_row("Write a template greeting a user by name.", "t'Hi {name}'")]
    corpus = [make_row("Explain what .strings returns for a two-hole template.", "t'{a}{b}'.strings")]
    check_contamination(benchmark, corpus)  # must not raise


def test_planted_near_duplicate_halts():
    benchmark = [make_row("Write a template greeting a user by name.", "name = 'x'\nresult = t'Hello {name}'")]
    # near-identical prompt AND code -- planted duplicate
    corpus = [make_row("Write a template that greets a user by their name.", "name = 'x'\nresult = t'Hello {name}'")]
    with pytest.raises(ContaminationError):
        check_contamination(benchmark, corpus)


def test_intra_corpus_duplicates_are_caught():
    corpus = [
        make_row("Write a template greeting World.", "name = 'World'\nresult = t'Hello {name}'"),
        make_row("Write a template that says hello to World.", "name = 'World'\nresult = t'Hello {name}'"),
    ]
    with pytest.raises(ContaminationError):
        check_intra_corpus_duplicates(corpus)
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/gates/test_contamination.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/gates/contamination.py`:
```python
from __future__ import annotations

import re
from itertools import combinations

from satyrn_model.corpus.schema import CorpusRow


class ContaminationError(Exception):
    pass


def _tokens(text: str) -> set[str]:
    return set(re.findall(r"[A-Za-z_][A-Za-z0-9_]*", text.lower()))


def similarity(a: str, b: str) -> float:
    ta, tb = _tokens(a), _tokens(b)
    if not ta and not tb:
        return 1.0
    if not ta or not tb:
        return 0.0
    return len(ta & tb) / len(ta | tb)


def check_contamination(
    benchmark_rows: list[CorpusRow],
    corpus_rows: list[CorpusRow],
    *,
    prompt_threshold: float = 0.85,
    code_threshold: float = 0.70,
) -> None:
    for bench in benchmark_rows:
        for row in corpus_rows:
            prompt_sim = similarity(bench.prompt, row.prompt)
            code_sim = similarity(bench.reference_solution, row.reference_solution)
            if prompt_sim >= prompt_threshold or code_sim >= code_threshold:
                raise ContaminationError(
                    f"corpus row overlaps benchmark row "
                    f"(prompt_sim={prompt_sim:.2f}, code_sim={code_sim:.2f}): "
                    f"benchmark={bench.prompt!r} corpus={row.prompt!r}"
                )


def check_intra_corpus_duplicates(
    corpus_rows: list[CorpusRow], *, code_threshold: float = 0.70
) -> None:
    for a, b in combinations(corpus_rows, 2):
        code_sim = similarity(a.reference_solution, b.reference_solution)
        if code_sim >= code_threshold:
            raise ContaminationError(
                f"near-duplicate rows within corpus (code_sim={code_sim:.2f}): "
                f"{a.prompt!r} / {b.prompt!r}"
            )
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/gates/test_contamination.py -v
```
Expected: PASS (3 tests).

- [ ] **Step 5: Register with the gate registry**

Append to `src/satyrn_model/gates/contamination.py`:
```python
from satyrn_model.gates.registry import register_gate
from satyrn_model.oracle.rejection import Layer

register_gate(
    name="contamination-benchmark-vs-corpus",
    layer=Layer.CONTAMINATION,
    fixture="tests.gates.test_contamination:test_planted_near_duplicate_halts",
)
register_gate(
    name="contamination-intra-corpus",
    layer=Layer.INTRA_CORPUS_DEDUP,
    fixture="tests.gates.test_contamination:test_intra_corpus_duplicates_are_caught",
)
```

- [ ] **Step 6: Commit**

```bash
git add src/satyrn_model/gates/contamination.py tests/gates/test_contamination.py
git commit -m "Add halting contamination gate with intra-corpus dedup"
```

---

## Task 13: Gate coverage meta-test

Closes the "restated goal, not a mechanism" gap Fable flagged: a future gate
added without a fixture must fail CI.

**Files:**
- Create: `tests/gates/test_coverage.py`
- Modify: `tests/conftest.py` (new file, ensures all gate modules are
  imported before the meta-test runs)

**Interfaces:**
- Consumes: `registered_gates()` from task 2, plus every gate module from
  tasks 6-12.

- [ ] **Step 1: Write `conftest.py` to import every gate-registering module**

`tests/conftest.py`:
```python
"""Ensures every module that calls register_gate() has been imported before
tests run, so satyrn_model.gates.registry.registered_gates() is complete."""

import satyrn_model.oracle.registration  # noqa: F401
import satyrn_model.gates.anti_vacuity  # noqa: F401
import satyrn_model.gates.contamination  # noqa: F401
import satyrn_model.harvest.extract  # noqa: F401
```

- [ ] **Step 2: Write the failing meta-test**

`tests/gates/test_coverage.py`:
```python
import importlib

import pytest

from satyrn_model.gates.registry import registered_gates


def test_every_registered_gate_has_a_resolvable_fixture():
    gates = registered_gates()
    assert gates, "expected at least one registered gate by this point in the build"

    for gate in gates:
        module_name, func_name = gate.fixture.split(":")
        module = importlib.import_module(module_name)
        assert hasattr(module, func_name), (
            f"gate {gate.name!r} declares fixture {gate.fixture!r} but "
            f"{func_name!r} does not exist in {module_name!r}"
        )
        fixture_fn = getattr(module, func_name)
        assert callable(fixture_fn)


def test_every_registered_gate_has_a_unique_name():
    gates = registered_gates()
    names = [g.name for g in gates]
    assert len(names) == len(set(names))
```

- [ ] **Step 3: Run**

```bash
uv run pytest tests/gates/test_coverage.py -v
```
Expected: PASS (2 tests), given tasks 6-12's registration calls already ran.
If it fails with an empty `gates` list, check that `tests/conftest.py`
imports every gate-registering module from tasks 6-12.

- [ ] **Step 4: Commit**

```bash
git add tests/conftest.py tests/gates/test_coverage.py
git commit -m "Add gate coverage meta-test enforcing every gate has a fixture"
```

---

## Task 14: Benchmark schema, loader, and initial task set

**Files:**
- Create: `src/satyrn_model/benchmark/schema.py`
- Create: `src/satyrn_model/benchmark/tasks.py`
- Test: `tests/benchmark/test_schema.py`
- Test: `tests/benchmark/test_tasks.py`

**Interfaces:**
- Produces: `BenchmarkTask` (dataclass wrapping a `CorpusRow` plus a
  `shape: str` field, one of `"authoring"`, `"introspection"`,
  `"constructor_api"`), `BENCHMARK_TASKS: list[BenchmarkTask]` in
  `satyrn_model.benchmark.tasks`, and `load_benchmark() ->
  list[BenchmarkTask]` in `satyrn_model.benchmark.schema`.

Target size for this rebuild is ~30-40 tasks per the design (§4); this task
ships an initial set of 9 (3 per shape) as a concrete, fully-verified
foundation, and records the remaining count as follow-up authoring using the
same pattern and the same `verify_candidate` self-check — not a placeholder,
but an explicitly bounded first increment of ongoing content work.

- [ ] **Step 1: Write the failing schema test**

`tests/benchmark/__init__.py` (empty), `tests/benchmark/test_schema.py`:
```python
from satyrn_model.benchmark.schema import BenchmarkTask, load_benchmark


def test_load_benchmark_returns_tasks_with_all_three_shapes():
    tasks = load_benchmark()
    shapes = {t.shape for t in tasks}
    assert shapes == {"authoring", "introspection", "constructor_api"}
    assert len(tasks) >= 9
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/benchmark/test_schema.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement the schema**

`src/satyrn_model/benchmark/schema.py`:
```python
from __future__ import annotations

from dataclasses import dataclass

from satyrn_model.corpus.schema import CorpusRow


@dataclass(frozen=True)
class BenchmarkTask:
    row: CorpusRow
    shape: str  # "authoring" | "introspection" | "constructor_api"

    def __post_init__(self) -> None:
        allowed = {"authoring", "introspection", "constructor_api"}
        if self.shape not in allowed:
            raise ValueError(f"shape must be one of {allowed}, got {self.shape!r}")


def load_benchmark() -> list[BenchmarkTask]:
    from satyrn_model.benchmark.tasks import BENCHMARK_TASKS

    return list(BENCHMARK_TASKS)
```

- [ ] **Step 4: Write the initial task set**

`src/satyrn_model/benchmark/tasks.py`:
```python
from __future__ import annotations

from satyrn_model.benchmark.schema import BenchmarkTask
from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance

_PROV = Provenance(
    source_file="benchmark/tasks.py",
    source_ref="hand-authored",
    qualified_name="benchmark",
    line_start=0,
    line_end=0,
    verifying_interpreter="3.14.5",
)


def _row(prompt: str, solution: str, expr: str, expected_expr: str, globals_: dict | None = None) -> CorpusRow:
    expected = execute_reference(expected_expr, globals_=globals_)
    return CorpusRow.harvested(
        prompt=prompt,
        reference_solution=solution,
        hidden_asserts=(HiddenAssert(expr=expr, expected=expected),),
        provenance=_PROV,
    )


BENCHMARK_TASKS: list[BenchmarkTask] = [
    # --- authoring: write a t-string that produces a given shape ---
    BenchmarkTask(
        shape="authoring",
        row=_row(
            prompt="Bind `result` to a t-string that greets a `name` variable set to 'Ada'.",
            solution="name = 'Ada'\nresult = t'Hello {name}'",
            expr="result.strings",
            expected_expr="('Hello ', '')",
        ),
    ),
    BenchmarkTask(
        shape="authoring",
        row=_row(
            prompt="Bind `result` to a t-string with two interpolations: `a` then `b`, separated by ' and '.",
            solution="a, b = 'x', 'y'\nresult = t'{a} and {b}'",
            expr="result.strings",
            expected_expr="('', ' and ', '')",
        ),
    ),
    BenchmarkTask(
        shape="authoring",
        row=_row(
            prompt="Bind `result` to a t-string using a format spec `.2f` on a float variable `pi`.",
            solution="pi = 3.14159\nresult = t'{pi:.2f}'",
            expr="result.interpolations[0].format_spec",
            expected_expr="'.2f'",
        ),
    ),
    # --- introspection: inspect an already-built Template ---
    BenchmarkTask(
        shape="introspection",
        row=_row(
            prompt="Given `tmpl = t'{x}-{y}'`, bind `result` to the number of interpolations it has.",
            solution="x, y = 1, 2\ntmpl = t'{x}-{y}'\nresult = len(tmpl.interpolations)",
            expr="result",
            expected_expr="2",
        ),
    ),
    BenchmarkTask(
        shape="introspection",
        row=_row(
            prompt="Given `tmpl = t'{value!r}'`, bind `result` to the interpolation's conversion character.",
            solution="value = 'x'\ntmpl = t'{value!r}'\nresult = tmpl.interpolations[0].conversion",
            expr="result",
            expected_expr="'r'",
        ),
    ),
    BenchmarkTask(
        shape="introspection",
        row=_row(
            prompt="Given `tmpl = t'Hello ' + t'World'`, bind `result` to `tmpl.strings`.",
            solution="tmpl = t'Hello ' + t'World'\nresult = tmpl.strings",
            expr="result",
            expected_expr="('Hello World',)",
        ),
    ),
    # --- constructor_api: use Interpolation/convert() directly ---
    BenchmarkTask(
        shape="constructor_api",
        row=_row(
            prompt=(
                "Using string.templatelib.convert, bind `result` to the "
                "`!r`-converted form of the string 'hi'."
            ),
            solution="from string.templatelib import convert\nresult = convert('hi', 'r')",
            expr="result",
            expected_expr="repr('hi')",
        ),
    ),
    BenchmarkTask(
        shape="constructor_api",
        row=_row(
            prompt=(
                "Construct a Template directly via string.templatelib.Template and "
                "Interpolation, equivalent to t'{1}', and bind it to `result`."
            ),
            solution=(
                "from string.templatelib import Template, Interpolation\n"
                "result = Template(Interpolation(1, '1'))"
            ),
            expr="result.values",
            expected_expr="(1,)",
        ),
    ),
    BenchmarkTask(
        shape="constructor_api",
        row=_row(
            prompt="Bind `result` to the renderer output of `t'{1:d}'` using convert() and format_spec together.",
            solution=(
                "from string.templatelib import convert\n"
                "tmpl = t'{1:d}'\n"
                "interp = tmpl.interpolations[0]\n"
                "result = format(convert(interp.value, interp.conversion), interp.format_spec)"
            ),
            expr="result",
            expected_expr="format(1, 'd')",
        ),
    ),
]
```

- [ ] **Step 5: Write the failing task-set test**

`tests/benchmark/test_tasks.py`:
```python
from satyrn_model.benchmark.tasks import BENCHMARK_TASKS
from satyrn_model.oracle.rejection import Accepted
from satyrn_model.oracle.runner import verify_candidate


def test_every_benchmark_task_reference_solution_passes_its_own_oracle():
    """Self-verification (design §3.2): a benchmark task whose own reference
    solution doesn't pass its own hidden test would be broken from birth."""
    for task in BENCHMARK_TASKS:
        verdict = verify_candidate(task.row, task.row.reference_solution)
        assert isinstance(verdict, Accepted), f"{task.row.prompt!r} failed self-verification: {verdict}"
```

- [ ] **Step 6: Run everything**

```bash
uv run pytest tests/benchmark/ -v
```
Expected: PASS (all tests, including all 9 tasks self-verifying).

- [ ] **Step 7: Commit**

```bash
git add src/satyrn_model/benchmark tests/benchmark
git commit -m "Add benchmark schema and initial 9-task set across 3 shapes"
```

---

## Task 15: Strengthened baseline ladder (zero-shot + real docs-in-context arm)

**Files:**
- Create: `src/satyrn_model/eval/client.py`
- Create: `src/satyrn_model/eval/ladder.py`
- Test: `tests/eval/test_client.py`
- Test: `tests/eval/test_ladder.py`

**Interfaces:**
- Produces: `OMLXClient` (class wrapping `httpx`, method
  `complete(prompt: str, *, model: str, few_shot: list[tuple[str, str]] |
  None = None) -> str`) in `satyrn_model.eval.client`.
- Produces: `PEP750_EXCERPT: str`, `WORKED_EXAMPLE: tuple[str, str]`,
  `run_zero_shot(tasks, client, *, model) -> dict`,
  `run_docs_in_context(tasks, client, *, model) -> dict` in
  `satyrn_model.eval.ladder`, each returning `{"pass_rate": float,
  "results": list[Verdict]}`. These integration tests are marked `slow` and
  skipped unless `SATYRN_OMLX_URL` is set, since they need a live endpoint.

- [ ] **Step 1: Write the failing client test (mocked transport, no live server needed)**

`tests/eval/__init__.py` (empty), `tests/eval/test_client.py`:
```python
import httpx
import pytest

from satyrn_model.eval.client import OMLXClient


def test_complete_sends_prompt_and_returns_text():
    def handler(request: httpx.Request) -> httpx.Response:
        assert request.url.path == "/v1/completions"
        return httpx.Response(200, json={"choices": [{"text": "t'Hello {name}'"}]})

    transport = httpx.MockTransport(handler)
    client = OMLXClient(base_url="http://127.0.0.1:8001", transport=transport)
    out = client.complete("Write a t-string.", model="qwen2.5-coder-7b")
    assert out == "t'Hello {name}'"


def test_complete_includes_few_shot_examples_in_the_prompt():
    captured = {}

    def handler(request: httpx.Request) -> httpx.Response:
        captured["body"] = request.read().decode()
        return httpx.Response(200, json={"choices": [{"text": "ok"}]})

    transport = httpx.MockTransport(handler)
    client = OMLXClient(base_url="http://127.0.0.1:8001", transport=transport)
    client.complete(
        "Write a t-string.",
        model="qwen2.5-coder-7b",
        few_shot=[("Q: greet Ada", "A: t'Hi {name}'")],
    )
    assert "greet Ada" in captured["body"]
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/eval/test_client.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement the client**

`src/satyrn_model/eval/client.py`:
```python
from __future__ import annotations

import httpx


class OMLXClient:
    def __init__(self, base_url: str, transport: httpx.BaseTransport | None = None):
        self._http = httpx.Client(base_url=base_url, transport=transport)

    def complete(
        self,
        prompt: str,
        *,
        model: str,
        few_shot: list[tuple[str, str]] | None = None,
        max_tokens: int = 512,
    ) -> str:
        full_prompt = ""
        for question, answer in few_shot or []:
            full_prompt += f"{question}\n{answer}\n\n"
        full_prompt += prompt

        response = self._http.post(
            "/v1/completions",
            json={
                "model": model,
                "prompt": full_prompt,
                "max_tokens": max_tokens,
                "temperature": 0.0,
            },
        )
        response.raise_for_status()
        return response.json()["choices"][0]["text"]
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/eval/test_client.py -v
```
Expected: PASS (2 tests).

- [ ] **Step 5: Write the failing ladder test (structure only, marked slow for live calls)**

`tests/eval/test_ladder.py`:
```python
import os

import pytest

from satyrn_model.benchmark.tasks import BENCHMARK_TASKS
from satyrn_model.eval.client import OMLXClient
from satyrn_model.eval.ladder import PEP750_EXCERPT, WORKED_EXAMPLE, run_zero_shot, run_docs_in_context


def test_pep750_excerpt_is_real_prose_not_a_comment_summary():
    # A real excerpt is long-form prose, not an 8-line comment block --
    # closes the "weak retrieval arm" finding from the spike.
    assert len(PEP750_EXCERPT) > 500
    assert "Template" in PEP750_EXCERPT


def test_worked_example_is_a_question_answer_pair():
    question, answer = WORKED_EXAMPLE
    assert "t'" in answer or 't"' in answer


@pytest.mark.skipif(not os.environ.get("SATYRN_OMLX_URL"), reason="requires a live oMLX endpoint")
def test_zero_shot_ladder_runs_against_live_endpoint():
    client = OMLXClient(base_url=os.environ["SATYRN_OMLX_URL"])
    result = run_zero_shot(BENCHMARK_TASKS[:1], client, model="qwen2.5-coder-7b")
    assert 0.0 <= result["pass_rate"] <= 1.0


@pytest.mark.skipif(not os.environ.get("SATYRN_OMLX_URL"), reason="requires a live oMLX endpoint")
def test_docs_in_context_ladder_uses_instruct_model_and_worked_example():
    client = OMLXClient(base_url=os.environ["SATYRN_OMLX_URL"])
    result = run_docs_in_context(
        BENCHMARK_TASKS[:1], client, model="qwen2.5-coder-7b-instruct"
    )
    assert 0.0 <= result["pass_rate"] <= 1.0
```

- [ ] **Step 6: Implement the ladder**

`src/satyrn_model/eval/ladder.py`:
```python
from __future__ import annotations

from satyrn_model.benchmark.schema import BenchmarkTask
from satyrn_model.eval.client import OMLXClient
from satyrn_model.oracle.rejection import Accepted, Verdict
from satyrn_model.oracle.runner import verify_candidate

PEP750_EXCERPT = """\
PEP 750 introduces template string literals, written t"...", which produce a
string.templatelib.Template instance instead of a str. A Template exposes
.strings (the literal string segments) and .interpolations (a tuple of
Interpolation objects, one per {expr} hole). Each Interpolation has .value
(the evaluated expression), .expression (its source text), .conversion
(None, 'r', 's', or 'a'), and .format_spec (a string, itself potentially
containing nested interpolations). Unlike an f-string, a t-string does NOT
eagerly render to a str -- the caller decides how to combine .strings and
.interpolations, typically via string.templatelib.convert(value, conversion)
to apply !r/!s/!a, followed by format(converted, format_spec). Template
supports __add__ with another Template, collapsing adjacent string segments
when no interpolation separates them.
"""

WORKED_EXAMPLE = (
    "Q: Write a t-string that greets a `name` variable and bind it to `result`.",
    "A: result = t'Hello {name}'",
)


def _score(tasks: list[BenchmarkTask], completions: list[str]) -> dict:
    results: list[Verdict] = [
        verify_candidate(task.row, completion) for task, completion in zip(tasks, completions)
    ]
    pass_rate = sum(isinstance(v, Accepted) for v in results) / len(results) if results else 0.0
    return {"pass_rate": pass_rate, "results": results}


def run_zero_shot(tasks: list[BenchmarkTask], client: OMLXClient, *, model: str) -> dict:
    completions = [client.complete(task.row.prompt, model=model) for task in tasks]
    return _score(tasks, completions)


def run_docs_in_context(tasks: list[BenchmarkTask], client: OMLXClient, *, model: str) -> dict:
    completions = []
    for task in tasks:
        prompt = f"{PEP750_EXCERPT}\n\n{task.row.prompt}"
        completion = client.complete(prompt, model=model, few_shot=[WORKED_EXAMPLE])
        completions.append(completion)
    return _score(tasks, completions)
```

- [ ] **Step 7: Run the non-live tests**

```bash
uv run pytest tests/eval/ -v
```
Expected: PASS for `test_client.py` (2 tests) and the two non-skipped
`test_ladder.py` tests; the two `@pytest.mark.skipif` tests SKIP unless
`SATYRN_OMLX_URL` is set.

- [ ] **Step 8: Commit**

```bash
git add src/satyrn_model/eval/client.py src/satyrn_model/eval/ladder.py tests/eval
git commit -m "Add oMLX client and strengthened zero-shot/docs-in-context baseline arms"
```

---

## Task 16: Training wrapper with iteration-from-epochs guard

**Files:**
- Create: `src/satyrn_model/train/mlx_train.py`
- Test: `tests/train/test_mlx_train.py`

**Interfaces:**
- Produces: `TrainConfig` (dataclass: `corpus_size: int`, `target_epochs:
  float = 8.0`, `batch_size: int = 1`), `compute_iterations(config:
  TrainConfig) -> int`, `build_mlx_lm_args(config: TrainConfig, *,
  corpus_path: str, output_dir: str) -> list[str]` in
  `satyrn_model.train.mlx_train`. Note this task builds the CLI-arg
  construction and the iteration guard; invoking the actual `mlx_lm.lora`
  subprocess is deliberately left to a thin script (not unit-tested here,
  since it's a genuinely long-running external process) documented in the
  `eval-run` skill written in task 18.

- [ ] **Step 1: Write the failing tests**

`tests/train/__init__.py` (empty), `tests/train/test_mlx_train.py`:
```python
import pytest

from satyrn_model.train.mlx_train import TrainConfig, build_mlx_lm_args, compute_iterations


def test_iterations_computed_from_corpus_size_and_epochs():
    config = TrainConfig(corpus_size=24, target_epochs=8.0, batch_size=1)
    assert compute_iterations(config) == 192  # 24 * 8 / 1


def test_default_1000_iterations_is_never_silently_used():
    """Regression fixture for the spike's own trap: mlx-lm's raw default of
    1000 iterations on a small corpus is hundreds of epochs of pure
    memorization. compute_iterations must always derive from corpus size,
    never fall back to a hardcoded 1000."""
    config = TrainConfig(corpus_size=24)
    assert compute_iterations(config) != 1000
    assert compute_iterations(config) < 1000


def test_build_mlx_lm_args_includes_computed_iterations():
    config = TrainConfig(corpus_size=24, target_epochs=8.0, batch_size=1)
    args = build_mlx_lm_args(config, corpus_path="data/corpus.jsonl", output_dir="out/")
    assert "--iters" in args
    idx = args.index("--iters")
    assert args[idx + 1] == "192"


def test_zero_corpus_size_raises():
    with pytest.raises(ValueError, match="corpus_size"):
        compute_iterations(TrainConfig(corpus_size=0))
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/train/test_mlx_train.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement**

`src/satyrn_model/train/mlx_train.py`:
```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class TrainConfig:
    corpus_size: int
    target_epochs: float = 8.0
    batch_size: int = 1


def compute_iterations(config: TrainConfig) -> int:
    if config.corpus_size <= 0:
        raise ValueError(f"corpus_size must be positive, got {config.corpus_size}")
    steps_per_epoch = max(1, config.corpus_size // config.batch_size)
    return round(steps_per_epoch * config.target_epochs)


def build_mlx_lm_args(config: TrainConfig, *, corpus_path: str, output_dir: str) -> list[str]:
    iterations = compute_iterations(config)
    return [
        "--train",
        "--data", corpus_path,
        "--adapter-path", output_dir,
        "--batch-size", str(config.batch_size),
        "--iters", str(iterations),
    ]
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/train/test_mlx_train.py -v
```
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add src/satyrn_model/train/mlx_train.py tests/train
git commit -m "Add mlx-lm arg builder with iteration-from-epochs guard"
```

---

## Task 17: End-to-end harvest pipeline and memorization check

**Files:**
- Create: `src/satyrn_model/harvest/pipeline.py`
- Create: `src/satyrn_model/eval/memorization.py`
- Test: `tests/harvest/test_pipeline.py`
- Test: `tests/eval/test_memorization.py`

**Interfaces:**
- Consumes: `assert_pin` (task 9), `extract_call_sites` (task 10),
  `assert_aligned` (task 11), `CorpusRow.harvested`/`ExecutedExpectation`
  (tasks 3-4), `verify_candidate` (task 6), `check_contamination`/
  `check_intra_corpus_duplicates` (task 12).
- Produces: `HarvestDropped` (dataclass: `qualified_name: str`, `reason:
  str`), `harvest_corpus(cpython_checkout: Path, test_file: str, *,
  benchmark_rows: list[CorpusRow]) -> tuple[list[CorpusRow],
  list[HarvestDropped]]` in `satyrn_model.harvest.pipeline`. Wires: pin
  check → extract → self-verify via oracle (drop loudly on failure) →
  on-target filter (must contain `TemplateStr` or `Template`-consuming code)
  → alignment check → contamination check against the benchmark →
  intra-corpus dedup.
- Produces: `run_memorization_check(training_rows: list[CorpusRow], client,
  *, model: str) -> dict` (returns `{"regurgitation_rate": float,
  "results": list[Verdict]}`) in `satyrn_model.eval.memorization`, running
  over the **full** training set per design §5, not a sample.

- [ ] **Step 1: Write the failing pipeline tests**

`tests/harvest/test_pipeline.py`:
```python
import subprocess

import pytest

from satyrn_model.harvest.pipeline import harvest_corpus


def _init_pinned_cpython_checkout(tmp_path, source_text: str):
    repo = tmp_path / "cpython"
    repo.mkdir()
    subprocess.run(["git", "init", "-q"], cwd=repo, check=True)
    subprocess.run(
        ["git", "remote", "add", "origin", "https://github.com/python/cpython.git"],
        cwd=repo, check=True,
    )
    test_dir = repo / "Lib" / "test" / "test_string"
    test_dir.mkdir(parents=True)
    (test_dir / "test_templatelib.py").write_text(source_text)
    subprocess.run(["git", "add", "-A"], cwd=repo, check=True)
    subprocess.run(["git", "commit", "-q", "-m", "seed"], cwd=repo, check=True)
    subprocess.run(["git", "tag", "v3.14.5"], cwd=repo, check=True)
    return repo


GOOD_AND_BAD_SOURCE = '''
def test_good():
    """Greets World with a t-string."""
    name = "World"
    result = t"Hello {name}"
    assert result.strings == ("Hello ", "")


def test_no_tstring():
    """No t-string; must be filtered by the on-target check, never reach harvest."""
    x = 1
    assert x == 1


def test_broken_reference():
    """A t-string is present, but the assertion is simply wrong for the code above it --
    self-verification must drop this loudly rather than emit a broken row."""
    name = "World"
    result = t"Hello {name}"
    assert result.strings == ("WRONG", "")
'''


def test_harvest_corpus_accepts_good_row_and_drops_bad_ones(tmp_path):
    repo = _init_pinned_cpython_checkout(tmp_path, GOOD_AND_BAD_SOURCE)
    corpus, dropped = harvest_corpus(
        repo, "Lib/test/test_string/test_templatelib.py", benchmark_rows=[]
    )
    accepted_names = {row.provenance.qualified_name for row in corpus}
    assert accepted_names == {"test_good"}

    dropped_names = {d.qualified_name for d in dropped}
    assert "test_broken_reference" in dropped_names
    # test_no_tstring never becomes a candidate row at all -- extract_call_sites
    # (task 10) already filters it, so it should not appear in either list.
    assert "test_no_tstring" not in accepted_names
    assert "test_no_tstring" not in dropped_names


def test_harvest_corpus_raises_on_wrong_pin(tmp_path):
    repo = _init_pinned_cpython_checkout(tmp_path, GOOD_AND_BAD_SOURCE)
    subprocess.run(["git", "tag", "-d", "v3.14.5"], cwd=repo, check=True)
    subprocess.run(["git", "tag", "v3.14.6"], cwd=repo, check=True)

    from satyrn_model.harvest.pin import PinMismatch

    with pytest.raises(PinMismatch):
        harvest_corpus(repo, "Lib/test/test_string/test_templatelib.py", benchmark_rows=[])
```

- [ ] **Step 2: Run to verify failure**

```bash
uv run pytest tests/harvest/test_pipeline.py -v
```
Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement the pipeline**

`src/satyrn_model/harvest/pipeline.py`:
```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path

from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.gates.contamination import check_contamination, check_intra_corpus_duplicates
from satyrn_model.harvest.align import assert_aligned
from satyrn_model.harvest.extract import TStringCallSite, extract_call_sites
from satyrn_model.harvest.pin import assert_pin
from satyrn_model.oracle.rejection import Accepted
from satyrn_model.oracle.runner import verify_candidate


@dataclass(frozen=True)
class HarvestDropped:
    qualified_name: str
    reason: str


def _build_row(site: TStringCallSite, source_file: str) -> CorpusRow | None:
    if not site.assert_exprs:
        return None
    provenance = Provenance(
        source_file=source_file,
        source_ref="v3.14.5",
        qualified_name=site.qualified_name,
        line_start=site.line_start,
        line_end=site.line_end,
        verifying_interpreter="3.14.5",
    )
    hidden_asserts = tuple(
        HiddenAssert(expr=expr, expected=execute_reference(expr, globals_={}))
        for expr in [site.assert_exprs[0]]
    )
    prompt = site.docstring or f"Reproduce the behavior of {site.qualified_name}."
    return CorpusRow.harvested(
        prompt=prompt,
        reference_solution=site.body_source,
        hidden_asserts=hidden_asserts,
        provenance=provenance,
    )


def harvest_corpus(
    cpython_checkout: Path,
    test_file: str,
    *,
    benchmark_rows: list[CorpusRow],
) -> tuple[list[CorpusRow], list[HarvestDropped]]:
    assert_pin(cpython_checkout, expected_tag="v3.14.5")

    source = (cpython_checkout / test_file).read_text()
    sites = extract_call_sites(source, source_file=test_file)

    accepted: list[CorpusRow] = []
    dropped: list[HarvestDropped] = []

    for site in sites:
        try:
            row = _build_row(site, test_file)
        except Exception as exc:  # noqa: BLE001 - deliberately broad: any
            # construction failure must be a loud drop, never a silent skip.
            dropped.append(HarvestDropped(qualified_name=site.qualified_name, reason=str(exc)))
            continue

        if row is None:
            dropped.append(
                HarvestDropped(qualified_name=site.qualified_name, reason="no assertions to harvest")
            )
            continue

        assert_aligned(prompt_source=site, solution_source=site)

        verdict = verify_candidate(row, row.reference_solution)
        if not isinstance(verdict, Accepted):
            dropped.append(
                HarvestDropped(
                    qualified_name=site.qualified_name,
                    reason=f"self-verification failed at {verdict.layer.name}: {verdict.reason}",
                )
            )
            continue

        accepted.append(row)

    if accepted:
        check_contamination(benchmark_rows, accepted)
        check_intra_corpus_duplicates(accepted)

    return accepted, dropped
```

- [ ] **Step 4: Run to verify pass**

```bash
uv run pytest tests/harvest/test_pipeline.py -v
```
Expected: PASS (2 tests).

- [ ] **Step 5: Write the failing memorization-check test**

`tests/eval/test_memorization.py`:
```python
from satyrn_model.corpus.expectation import execute_reference
from satyrn_model.corpus.schema import CorpusRow, HiddenAssert, Provenance
from satyrn_model.eval.memorization import run_memorization_check


class _FakeClient:
    """Returns the reference solution verbatim for every prompt -- simulates
    a perfectly memorizing model, so regurgitation_rate must be 1.0."""

    def complete(self, prompt: str, *, model: str, few_shot=None) -> str:
        return self._by_prompt[prompt]

    def __init__(self, by_prompt: dict[str, str]):
        self._by_prompt = by_prompt


def make_row(prompt: str, solution: str) -> CorpusRow:
    expected = execute_reference("1")
    return CorpusRow.harvested(
        prompt=prompt,
        reference_solution=solution,
        hidden_asserts=(HiddenAssert(expr="1", expected=expected),),
        provenance=Provenance(
            source_file="x.py", source_ref="v3.14.5", qualified_name="q",
            line_start=1, line_end=2, verifying_interpreter="3.14.5",
        ),
    )


def test_memorization_check_covers_full_training_set_not_a_sample():
    rows = [make_row(f"prompt {i}", f"result = t'{i}'") for i in range(20)]
    client = _FakeClient({row.prompt: row.reference_solution for row in rows})
    result = run_memorization_check(rows, client, model="fine-tuned")
    assert len(result["results"]) == 20
    assert result["regurgitation_rate"] == 1.0
```

- [ ] **Step 6: Implement**

`src/satyrn_model/eval/memorization.py`:
```python
from __future__ import annotations

from satyrn_model.corpus.schema import CorpusRow
from satyrn_model.oracle.rejection import Accepted
from satyrn_model.oracle.runner import verify_candidate


def run_memorization_check(training_rows: list[CorpusRow], client, *, model: str) -> dict:
    """Run every row in the FULL training corpus back through the fine-tuned
    model and report the regurgitation rate (design §5: not a sample, per
    the spike's own 5-of-20 shortcut)."""
    results = []
    for row in training_rows:
        completion = client.complete(row.prompt, model=model)
        results.append(verify_candidate(row, completion))
    regurgitation_rate = (
        sum(isinstance(v, Accepted) for v in results) / len(results) if results else 0.0
    )
    return {"regurgitation_rate": regurgitation_rate, "results": results}
```

- [ ] **Step 7: Run everything**

```bash
uv run pytest tests/harvest/ tests/eval/ -v
```
Expected: PASS across all files.

- [ ] **Step 8: Commit**

```bash
git add src/satyrn_model/harvest/pipeline.py src/satyrn_model/eval/memorization.py tests/harvest/test_pipeline.py tests/eval/test_memorization.py
git commit -m "Wire end-to-end harvest pipeline and full-corpus memorization check"
```

---

## Task 18: Project-local skills

**Files:**
- Create: `.claude/skills/harvest-corpus/SKILL.md`
- Create: `.claude/skills/verify-example/SKILL.md`
- Create: `.claude/skills/eval-run/SKILL.md`

Written last, encoding the conventions as actually built (design §6, spec
§3.8) — not speculatively.

- [ ] **Step 1: Write `harvest-corpus`**

`.claude/skills/harvest-corpus/SKILL.md`:
```markdown
---
name: harvest-corpus
description: Use when extracting t-string training examples from CPython's test suite or other stdlib sources for satyrn-model.
---

# Harvest Corpus

## Rules

- **Stdlib-only.** No harvested example may import a third-party package.
  Harvest sources are the pinned CPython checkout (`v3.14.5`, official
  upstream `python/cpython` only) and PEP 750/What's New material.
- **Pin is machine-enforced.** `satyrn_model.harvest.pin.assert_pin` must run
  before any extraction; it raises `PinMismatch` on tag or remote mismatch.
  Never bypass it or trust a written claim about what a checkout contains.
- **Call sites, not callees.** `extract_call_sites` only accepts a function
  whose own body contains a t-string literal directly — no cross-module or
  cross-function symbol resolution. This is deliberate: cross-module
  inlining was the source of a resolver bug in the spike and was deleted,
  not fixed.
- **Every row is self-verified before it's corpus-eligible.**
  `harvest_corpus` runs each candidate row's own reference solution through
  `verify_candidate` and drops it loudly (recorded in `HarvestDropped`) if
  it fails — never silently.
- **Prompt and solution must share a source origin.** `assert_aligned`
  enforces this at construction time, in `harvest/`, not as a post-hoc gate.
- **Run the contamination gate against the benchmark, and intra-corpus
  dedup, on every harvest run.** Both raise (`ContaminationError`) rather
  than warn.

## Usage

```python
from pathlib import Path
from satyrn_model.harvest.pipeline import harvest_corpus
from satyrn_model.benchmark.tasks import BENCHMARK_TASKS

corpus, dropped = harvest_corpus(
    Path("~/projects/pauleveritt/cpython-3.14.5").expanduser(),
    "Lib/test/test_string/test_templatelib.py",
    benchmark_rows=[t.row for t in BENCHMARK_TASKS],
)
for d in dropped:
    print(f"DROPPED {d.qualified_name}: {d.reason}")
```
```

- [ ] **Step 2: Write `verify-example`**

`.claude/skills/verify-example/SKILL.md`:
```markdown
---
name: verify-example
description: Use when verifying a candidate solution against a corpus row or benchmark task's hidden test in satyrn-model.
---

# Verify Example

## The oracle contract

`satyrn_model.oracle.runner.verify_candidate(row, candidate_solution,
timeout=10.0) -> Verdict` runs three checks against an isolated pytest
subprocess, never in-process `exec`:

1. **Feature use** — a `string.templatelib.Template` must actually be
   constructed. Rejects at `Layer.FEATURE_USE`.
2. **Old-form canary** — an f-string/`.format()`/`%` fallback is rejected
   before the hidden test even runs, at `Layer.OLD_FORM_CANARY`.
3. **Hidden asserts** — the row's `hidden_asserts`, each comparing an
   `ExecutedExpectation` (ground truth from actually running code, never a
   hand-typed or model-produced literal) against the candidate's output.
   Rejects at `Layer.HIDDEN_TEST`.

`Verdict` is `Accepted() | Rejection(layer, reason)` — never a bare boolean.
Every gate that can reject a candidate before its terminal layer must have
an adversarial fixture registered via
`satyrn_model.gates.registry.register_gate`, proving rejection traces to the
correct layer. `tests/gates/test_coverage.py` fails CI if a gate lacks one.

## Building an ExecutedExpectation

Only `satyrn_model.corpus.expectation.execute_reference(source_expr,
globals_=None)` can produce one. Never hand-construct hidden-test expected
values.

## `gates/` boundary

`gates/` holds only post-construction screening (anti-vacuity,
contamination, memorization-check). Construction-time checks (alignment,
`ExecutedExpectation` enforcement) live in the factory that builds the
object, in `corpus/`/`harvest/`.
```

- [ ] **Step 3: Write `eval-run`**

`.claude/skills/eval-run/SKILL.md`:
```markdown
---
name: eval-run
description: Use when running or reading satyrn-model's baseline ladder, training a fine-tune, or checking for memorization.
---

# Eval Run

## The baseline ladder

Three arms, same harness, same benchmark (`satyrn_model.benchmark.tasks`):

1. `satyrn_model.eval.ladder.run_zero_shot` — base model, no docs.
2. `satyrn_model.eval.ladder.run_docs_in_context` — instruct model, real
   PEP 750 excerpt (`PEP750_EXCERPT`, not a comment summary), one worked
   example, few-shot. This arm was deliberately strengthened from the
   spike's weak version so a "fine-tune beats retrieval" verdict is fair.
3. Fine-tuned arm: score `run_zero_shot`-shaped scoring against a model
   served with the trained adapter — reuses `_score` internally via the same
   `verify_candidate` oracle.

Requires a live oMLX endpoint; set `SATYRN_OMLX_URL` to enable the
integration tests in `tests/eval/test_ladder.py` (skipped otherwise).

## Training

`satyrn_model.train.mlx_train.compute_iterations` derives `--iters` from
corpus size × target epochs — **never** pass mlx-lm's raw default (1000
iterations is hundreds of epochs of memorization on a small corpus; this was
the spike's own trap). Long-running: training blocks. If delegating a
training run to a subagent, state explicitly that the call blocks and the
agent must wait for it to return before reporting.

## Memorization check

Run `satyrn_model.eval.memorization.run_memorization_check` over the
**entire** training corpus after every fine-tune, not a sample. Report
`regurgitation_rate` alongside the held-out benchmark score — this is what
distinguishes "pipeline broken" from "corpus too small."

## Contamination

`satyrn_model.gates.contamination.check_contamination` and
`check_intra_corpus_duplicates` both raise `ContaminationError` and halt —
never warn. A known blind spot (semantic duplicates scoring low on both
prompt and code similarity) is a documented residual risk, not solved by
this gate.
```

- [ ] **Step 4: Commit**

```bash
git add .claude/skills/harvest-corpus .claude/skills/verify-example .claude/skills/eval-run
git commit -m "Add harvest-corpus, verify-example, eval-run skills"
```

---

## Final verification

- [ ] **Run the full test suite**

```bash
uv run pytest tests/ -v
```
Expected: all tests PASS (integration tests requiring `SATYRN_OMLX_URL` skip
cleanly rather than error).

- [ ] **Run lint and type-check**

```bash
uv run ruff check src/ tests/
uv run ty check src/
```

- [ ] **Confirm the design's completion criteria (spec §7)**

Walk `docs/superpowers/specs/2026-08-01-sp0-sp2-rebuild-design.md` §7 line
by line against what's built; anything unmet either gets a follow-up task or
an explicit note in the roadmap about why it's deferred (e.g. live baseline
numbers and a real training run require the actual oMLX endpoint and CPython
checkout, and are the next session's work once this plan's tasks land).
