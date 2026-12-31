# Affinity restart handoff

Last verified source revision was `f152ee5f580e0800b4970e693f0b3201d997ab57`
on pinned Blood 0.0.27 (#b574eb11). Frozen fetch, check, 110 uncached
tests, lint and both Bandage scans passed. The optional native tokenizer
probe passed and forced newer composition failed the intended assertion.
See [evidence](CLAIMS.md#observed--worker-text-and-source-ranges).

Fibril 6361804 shortens display rows only. Its optional worker receives
whole selected passages with line breaks flattened. The complete frame
has a 4096-byte limit. Token positions are separate from source byte ranges.
Avidity owns ranking and display retry. No API or pin change is pending.

## Open checks

- Oath 0.7.5 proved and replayed the punctuation predicate on Blood
  0.0.27 BIR 33. The [matrix and index checks](lab/oath/README.md#matrix-and-index-checks)
  remain inconclusive. No workspace or shared tool change is needed.
- The 9B boundary comparison still has a layer discrepancy. Keep model
  parity claims scoped to [recorded cases](CLAIMS.md). No GPU path ships.
- No unfinished source changes or active Affinity delegates at shutdown.
  Mac and Strix delegates retained their evidence and removed their own
  temporary outputs. The coordinator owns the separate experiments checkout.

## Resume

1. Check `git status -sb` and `git log -2 --oneline`. This handoff follows
   the tested revision. Read [AGENTS.md](AGENTS.md) and [DESIGN.md](DESIGN.md).
2. Confirm `blood --version` matches `workspace.blood` and load the matching
   installed skill as described in [AGENTS.md](AGENTS.md).
3. Run [the pinned verification workflow](README.md#verification) from the root. The normal suite
   needs no weights. Use only disposable fixtures for optional probes.
   Do not restart model, GPU or live desktop trials automatically.
