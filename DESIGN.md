# Affinity design and implementation handoff

Can a Blood library encode a query and a passage locally with reproducible
token vectors? Start with Perplexity Late 0.6B on CPU. Keep the experiment
independent of a search index, application database and model service.

## Boundaries

| Owner | Responsibility |
| --- | --- |
| Fibril | Select authorized passages, retain source identities, recheck access and present evidence |
| Avidity | Lexical retrieval, MaxSim, ranking, tie-breaking and retrieval evaluation |
| Affinity | Validate model assets, tokenize by role, execute the model and return token vectors |

Avidity can exercise MaxSim with invented vectors while Affinity works on
numerical correctness. Keep the lexical path usable without Affinity or
weights. Agree on exported Blood types with Avidity before integration.

## Proposed encoder contract

The caller supplies an explicitly loaded model, a role (query or document)
and text. Keep file access in the loader. Encoding uses only supplied inputs.
Never fetch weights automatically or log text, token IDs or vectors.

Return a dense row-major matrix of retained token vectors. Include the row
count, width, role, model revision and a compatibility identifier covering
the embedding space and preprocessing. Record the mapping from retained rows
to token positions. Preserve token order. Make truncation explicit. Reject
unsupported roles, empty effective input, invalid shapes, nonfinite values
and incompatible model metadata with typed errors.

The first target is 128 components per retained token. Check the pinned model
configuration before accepting it. Test shape handling independently with
other widths. Avidity checks compatibility before scoring. Equal width alone
does not establish that two encoders share a space.

## Next thread

1. **Matrix storage.** Start in [affinity/lib.blood](affinity/lib.blood).
   The existing helper checks element counts only. Add a validated matrix
   constructor over supplied values. Check byte arithmetic and memory budgets
   before allocation. Reject short and trailing buffers, NaN and infinity.
   For a 2 by 3 matrix containing 1 through 6, require the second row to
   equal 4, 5, 6. Test an invalid row without trapping.
2. **Local assets.** Pin a model revision and inventory its configuration,
   tokenizer and required tensors. Evaluate first-party Blood packages before
   implementing helpers. Read tiny invented SafeTensors fixtures first.
   Validate lengths, offsets, overlaps, shapes, dtypes and required keys
   before exposing any tensor. Keep actual weights outside the checkout.
3. **Tokenizer.** Compare exact IDs, role prefixes, special tokens, truncation
   and document punctuation masking against independent reference cases.
   Include whitespace, composed Unicode and long inputs. Record the source
   and revision for every reference fixture.
4. **CPU reference.** Verify the selected model's layer order and dimensions.
   Test attention, recurrent updates, projection and normalization separately
   on small hand-computed examples. Compare intermediate outputs and final
   vectors with independently published or user-supplied reference data.
   Set absolute and relative tolerances per precision before comparing.
   Record discrepancies and leave parity inconclusive if evidence is missing.
5. **Integration.** Pin a tested revision in Avidity and compare rankings
   against its synthetic MaxSim baseline and frozen lexical evaluation.
   Avidity owns the proposed adoption gate of a ten percentage point gain
   in top-five source recall on at least 50 held-out paraphrased questions.
   Fibril separately verifies scope, revocation and lifecycle behavior.

## Performance and later experiments

Keep a scalar CPU reference. Compare SIMD and parallel implementations on
identical inputs after numerical checks pass. Record model revision, compiler,
hardware, precision, token counts, cold and warm latency, throughput and
memory. Separate model load from encoding and account for temporary buffers.

Explore GPU acceleration only after CPU parity and a viable Blood backend.
Keep the CPU implementation available. Evaluate Late 9B document encoding
with 0.6B queries only after testing compatibility and measuring the added
cost. Defer image encoding, persistent caches and general model support.

## Verification

Use [AGENTS.md](AGENTS.md) and update [CLAIMS.md](CLAIMS.md) with each
material change. Keep normal verification tiny and independent of weights.
Use separate opt-in Blood workflows for real-model comparisons and profiling.
A passing shape test says nothing about a model's numerical accuracy.
