# Claims and evidence

Baseline revision of [affinity/lib.blood](affinity/lib.blood) is Git blob
`9df423bea1d1b5800816c233364e931bf633c6f9`. Blood 0.0.26, no package
dependencies. Replay with `blood run workflow.main -- verify`.

## Observed · Token matrix element count

For positive unsigned 64-bit dimensions the intended result is the exact
product if representable. Empty axes and overflowing products return None.
This relies on Blood's checked unsigned multiplication. The function performs
no allocation of matrix storage.

| Named test in [lib.blood](affinity/lib.blood) | Inputs and expected observations |
| --- | --- |
| three tokens of width 128 occupy 384 elements | 3 × 128 returns 384 |
| either empty axis is rejected | (0, 128), (1, 0) and (0, 0) return None |
| the largest count fits but the next power of two is rejected | MAX × 1 succeeds, 2³² × 2³² and MAX × 2 return None |

These seven examples cover selected boundaries. No exhaustive exploration
or formal proof has been run. Byte size, allocation limits and data length
remain unchecked by this helper.

## Open work

Model loading, tokenizer compatibility, CPU numerical parity, retrieval
quality and GPU performance have no evidence yet. Record independent fixture
provenance, assumptions, bounds and gaps before making claims.
