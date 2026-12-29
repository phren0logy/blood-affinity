# Joint query and passage scoring

The opt-in [pair-xy-v1 scorer](pair.blood) demonstrates the cross-encoder
operation on one supplied pair. It has a fixed two-symbol vocabulary and
invented weights. It reads no files, retrieves no candidates and makes no
ordering decisions. Avidity owns ranking. This lab provides no trained
relevance scores or public API.

## Replay

Use a disposable workspace copy with Blood 0.0.26. Copy `lab/pair.blood`
and [its tests](pair_tests.blood) into `affinity/`, then run
`blood test -k 'pair ' --engine native` followed by
`blood run workflow.main -- verify`. The tests require native execution
for the task pool.

## Independent score calculation

The model accepts nonempty strings of `x` and `y`. Three zero rows mark
the start, query boundary and passage end. The eight-row budget leaves
five content slots. Keep all query tokens, rejecting queries longer
than four bytes. Keep the passage prefix that fits and report clipping.
Validate every passage byte, including the discarded suffix.

Each query row carries a sign in channel one. Passage rows carry a sign
in channel two and one in channel three. The signs of `x` and `y` are
+1 and −1. Three dense projections select those channels respectively
for queries, keys and values in a single unmasked attention head.
The scalar head doubles the mean over query outputs and subtracts one.

For a query of length *n*, a query row with *m* matching and *d*
different retained passage tokens has total passage weight
`W = m × e + d / e`. The query and special rows have total weight
`n + 3` and contribute zero value. The row output is
`W / (n + 3 + W)`. The tests evaluate this expression independently
for both signs and a swapped pair with unequal input lengths.

A trained reranker still needs a pinned model, its own tokenizer and
pair format, independent reference scores, and a separate relevance,
latency and memory evaluation before adoption.
