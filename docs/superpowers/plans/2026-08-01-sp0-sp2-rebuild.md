# SP0–SP2 Rebuild Implementation Plan (Superseded)

**Status:** Do not execute.

This standalone 18-task plan mixed provider infrastructure with CPython source
extraction and contained three unsafe implementation claims:

- a Python type with a non-public constructor was treated as proof that an
  expected value came from execution;
- anti-vacuity coverage was tested at registry level but not required during
  every task's qualification;
- benchmark authoring stopped at 9 tasks while completion required 30–40.

The full reviewed plan remains in git history at commit `ad5d8d3`. Its defect
analysis is retained in the provider design record, but none of its code
sketches should be copied.

Execute the
[verification, measurement, and training provider plan](2026-08-01-verification-measurement-training.md)
instead. CPython/PEP harvest, source pinning, seed extraction, pattern
generation, composition, and dataset publication belong to the t-string-data
plan on `worktree-sp5-corpus-brainstorm`.
