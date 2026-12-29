# Affinity design and implementation handoff

Can a Blood library encode a query and a passage locally with reproducible
token vectors? Start with Perplexity Late 0.6B on CPU. Keep the experiment
independent of a search index, application database and model service.

## Inference and reranking

| Owner | Responsibility |
| --- | --- |
| Fibril | Authorize passages, retain source identities, recheck access and freshness, paginate and present results. |
| Avidity | Retrieve lexical matches, select candidates within the authorized set, compute similarity and MaxSim, rerank, break ties and evaluate relevance. |
| Affinity | Validate and load models, tokenize inputs, run inference, produce embeddings and validate numerical accuracy. Any hardware acceleration belongs here. |

For example, Fibril can supply 25 authorized passages and display five.
Avidity ranks the candidate pool before applying the display limit. It can
score token vectors from Affinity or another compatible producer. Lexical
search works without a model or an Affinity dependency.

If we add a cross-encoder, Affinity will return a model score for each
query–passage pair it receives. Avidity will decide which pairs to score,
how to combine those scores with other signals and how to order the results.
Cross-encoder inference and hybrid score fusion are future work.

## Embedding contract v1

Affinity and Avidity test this interface independently. Lexical retrieval
requires neither an encoder nor a model. Encoding takes an explicitly
loaded model, a role and authorized text. The caller reads the files.
Reject empty effective input. Never fetch assets implicitly.

[Matrix](affinity/lib.blood) owns a dense row-major buffer. Pass positive
u64 rows and width, exactly rows × width finite f32 values and a u64 byte
limit. `Matrix.new` checks the borrowed slice before copying it.
`Matrix.from_vec` takes ownership of an existing vector. Both check the
element product and its four-byte scaling before accepting storage. The limit
covers logical scalar bytes only. Callers budget their input, spare capacity,
metadata and temporary buffers separately. Read dimensions with `rows()`
and `width()`, borrow the flat slice with `values()` or one row with
`row(index)?`. Invalid indices and rejected construction return `MatrixError`.

[Embedding.new](affinity/embedding.blood) consumes a Matrix and Metadata.
Read the validated pair through `matrix()` and `metadata()`. Invalid metadata
or normalization returns `EmbeddingError`. No partial result is exposed.

- `role` is `Role.Query` or `Role.Document`. Each retained row has one
  strictly increasing u64 entry in `positions`. Count from zero in the
  role-formatted sequence before filtering, including prefixes and special
  tokens and excluding padding. Gaps are valid. `truncated` reports clipping.
- Widen each component to f64 before squaring. Sum left to right per row
  and require absolute deviation from 1 of at most 0.00001. Preserve the
  original components. Neither side silently normalizes them.
- Supply nonempty strings for the side's `model_revision` and the pair's
  `space_id`. The latter identifies both encoder revisions, tokenizer,
  role preprocessing, projection and normalization. Avidity requires query
  then document, equal width and exact space ID equality before scoring.
  Reject incompatible pairs with typed errors and no partial scores.

Fibril checks authorization and freshness before embedding and before use.
Keep text, positions, vectors and search state local, unlogged and outside
replication. Discard stale results after relevant replay, revocation, source
or space changes. Regenerate only from currently authorized inputs with
pinned assets. Replay never restores grants or vectors.

### Shared synthetic examples

All examples use space `axes-v1`, revision `toy-1`, width 2 and
`truncated = false`. [Producer tests](affinity/embedding_tests.blood)
check the rows and metadata. Avidity independently sums the best f64 dot
product for each query row, including negative maxima.

| Role and example | Positions | Flat values | Expected signed MaxSim |
| --- | --- | --- | --- |
| Query | [1,3] | [1,0,0,1] | — |
| Document both | [2,5] | [1,0,0,1] | 2 |
| Document x | [2] | [1,0] | 1 |
| Document minus-x | [2] | [-1,0] | −1 |

### Design references

The [inference trial](https://github.com/phren0logy/blood-language-experiments/blob/35bd6fb1749dd78eba8d8f3c74858fad2036f040/docs/inference.md)
identifies Heddly as the application predecessor. Its
[Context provider](https://github.com/phren0logy/heddly/blob/cf0a18234c72e40829770033c46b265235dfc3d3/src/embed.rs)
checks batch shape and normalizes one 1,024-component vector per input.
Its [semantic tests](https://github.com/phren0logy/heddly/blob/cf0a18234c72e40829770033c46b265235dfc3d3/tests/semantic.rs)
exercise invalid, zero and wrong-width responses. Keep explicit shape and
numeric checks. Leave provider fallback, cache management and ranking
outside Affinity. A Context index cannot supply Late token vectors.

Perplexity Late 0.6B is the target format. Its
[module sequence](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/modules.json)
applies a [1,024 to 128 projection](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/1_Dense/config.json),
a [document punctuation mask](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/2_MultiVectorMask/config.json)
and normalization. Retain position gaps and check each row independently.
A retained row costs 512 scalar bytes at this width. Moving the flat Blood
buffer into the embedding avoids another payload copy as token counts grow.
The generic matrix accepts other widths for independent experiments.
LateCpu fixes the configuration in code and checks three file identities.

## Next thread

1. **Local assets.** The opt-in CPU test checks full payloads, pinned
   configuration hashes and tensor inventory. Keep weights outside the checkout.
2. **Tokenizer.** Compare exact IDs, role prefixes, special tokens, truncation
   and document punctuation masking against independent reference cases.
   Include whitespace, composed Unicode and long inputs. Record the source
   and revision for every reference fixture.
3. **CPU reference.** Verify the selected model's layer order and dimensions.
   Test attention, recurrent updates, projection and normalization separately
   on small hand-computed examples. Compare intermediate outputs and final
   vectors with independently published or user-supplied reference data.
   Set absolute and relative tolerances per precision before comparing.
   Record discrepancies and leave parity inconclusive if evidence is missing.
4. **Integration.** Pin a tested revision in Avidity and compare rankings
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
Keep native CPU available. First measure a batched dense projection with
resident weights against the scalar reference, including upload and readback.
WebGPU is a candidate if a Blood compute path becomes available. Treat
Wasm32 as a separate portable CPU target. Blood 0.0.26 runs it on one
thread and the complete F32 files alone exceed 2 GiB. Test memory limits
and loading separately before promising browser support.
Evaluate Late 9B document encoding
with 0.6B queries only after testing compatibility and measuring the added
cost. Defer image encoding, persistent caches and general model support.

## Verification

Use [AGENTS.md](AGENTS.md) and update [CLAIMS.md](CLAIMS.md) with each
material change. Keep normal verification tiny and independent of weights.
Use separate opt-in Blood workflows for real-model comparisons and profiling.
A passing shape test says nothing about a model's numerical accuracy.

## Asset boundary and ownership review

At producer revision `434e31a`, [Avidity's joint caller](https://github.com/phren0logy/blood-avidity/blob/3c39df1fd4d5140281b142b34d2f908e7376b740/lab/axes_tests.blood)
moves values through Matrix.from_vec and borrows the checked Embedding for
scoring. Keep Matrix.new for borrowed subranges whose owner may reuse the
input. Both paths share validation. Only Embedding checks row norms and
positions. No consumer conversion or ranking logic belongs in the loader.

[Tensors.open](affinity/tensors.blood) takes ownership of supplied bytes,
an exact trusted TensorSpec inventory and a header byte limit. File access
and total file budgeting belong to the caller. Blood's GGUF package handles
another format. The standard little-endian reader and strict JSON cursor
suffice for this [SafeTensors subset](https://github.com/huggingface/safetensors#format).
Read dimensions and offsets directly from cursors, validate complete coverage
in offset order and return borrowed raw byte slices by name. Require positive
rank and axes, F32, F16 or BF16 and unique names. Reject extra fields except
the optional string metadata map. The parser checks structure only. Numeric
decoding and finite checks belong to the future tensor consumer.

Pin Late 0.6B at `7bba8e7cf2075dec747fa8557f41eb90e70361ed`.
The [text configuration](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/config.json)
lists 12 alternating linear/full attention layers with hidden size 1,024.
Use the explicit layer list when resolving the interval field of 4.
The repository separates model.safetensors and 1_Dense/model.safetensors.
The header-only inventory below checks their keys and stored dtypes.

## Late tokenizer milestone

[Late.load](affinity/late.blood) takes trusted, caller-supplied
[tokenizer.json](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/resolve/7bba8e7cf2075dec747fa8557f41eb90e70361ed/tokenizer.json)
bytes for the pinned revision. It checks the ByteLevel alphabet and builds
a ranked pair table. The parser drops the string vocabulary after loading.
It does not authenticate the asset or interpret arbitrary tokenizer settings.
The [synthetic caller](affinity/late_tests.blood) and
[pinned probe](lab/tokenizer_tests.blood) both use encode_pieces. Supply
one NFC-normalized regex match per piece, preserving spaces. General Unicode processing, NFC
and recognition of embedded special tokens remain separate open work.
The scalar merge loop rescans each piece and may take quadratic time.
Use bounded experimental inputs.

The [role prompts](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/config_sentence_transformers.json)
are atomic `[Q] ` and `[D] ` tokens with trailing spaces. Their IDs are
248077 and 248078. The [length settings](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/sentence_bert_config.json)
give 1024 and 4096 respectively. Keep full IDs separate from retained
positions so document punctuation still participates in contextualization.
Pending independent runtime evidence, count and retain the prefix, truncate
on the right, omit padding, mask only single ASCII punctuation IDs for
documents and reject a prefix with no remaining content. No automatic EOS.

To replay the optional native probe in a disposable checkout, place only
the pinned tokenizer JSON at `.affinity-lab/tokenizer.json`, copy
`lab/tokenizer_tests.blood` into `affinity/` and run
`blood test -k 'pinned vocabulary' --engine native`. Keep this probe and
asset out of ordinary verification.

## Scalar projection review

[project](affinity/projection.blood) borrows checked hidden states and
bias-free weights in output-by-input order. The caller transfers the retained
positions directly from tokenization into Metadata. A row-local projection
can skip masked positions after contextualization because one output row
never depends on another. The [joint fixture](affinity/projection_tests.blood)
exercises this boundary. Reuse the embedding metadata checks before indexing
and the public Embedding constructor at output. Keep one f64 scratch row
and move the f32 result into Matrix. The budget covers these two payloads,
excluding input storage, metadata, spare capacity and allocator overhead.
This is a scalar reference for supplied matrices. It assumes no weight
encoding and performs no model loading.

## ASCII input and Unicode decision

The pinned probe and synthetic tests now use both raw ASCII and caller-split
pieces. Keep one merge implementation. Late.load compiles the exact isolated
pattern from the pinned tokenizer once with Blood's first-party regex package
and records added-token strings. Late.encode_ascii rejects non-ASCII and
embedded added tokens across the entire input before clipping. It passes
each matched slice directly to the same byte-pair step as encode_pieces.
The latter requires trusted NFC-normalized, correctly split ordinary pieces.
No implicit fallback. Avidity needs no change to its borrowed interface.

Blood 0.0.26 [regex](https://github.com/anomalyco/blood/tree/v0.0.26/pkg/regex)
uses Unicode 16.0 categories. The [standard text API](https://github.com/anomalyco/blood/blob/v0.0.26/std/unicode.blood)
has no public general NFC operation. Domain-specific IDNA mappings would
alter ordinary text. Prefer an upstream NFC primitive matching the reference
Unicode version. See the version difference below.

### Unicode 16 NFC experiment

The pinned package catalog and a search for maintained Blood packages
turned up no general NFC implementation. Blood has no central registry.
The [opt-in Blood experiment](lab/nfc_tests.blood) uses Unicode 16.0
to match the regex tables. It recursively decomposes canonical mappings,
stably orders combining marks and recomposes unblocked pairs with full
composition exclusions. Hangul uses [UAX 15](https://www.unicode.org/reports/tr15/)
arithmetic. Insertion ordering can take quadratic time for long combining
runs. Keep this implementation confined to short lab inputs. Both paths
share the private scanner, special-token checks, merges and masks.

In a disposable checkout place UnicodeData.txt, DerivedNormalizationProps.txt
and NormalizationTest.txt from the [Unicode 16.0 directory](https://www.unicode.org/Public/16.0.0/ucd/)
under `.affinity-lab/ucd16/` and the pinned tokenizer at
`.affinity-lab/tokenizer.json`. Copy `lab/nfc_tests.blood` into `affinity/`
and run `BLOOD_NO_VERDICT_CACHE=1 blood test -k 'Unicode 16 NFC' --dev --engine native --timeout 120`.
Blood checks all four SHA-256 digests before parsing their respective files.
No Unicode data ships here. Preserve the [Unicode License v3 notice](https://www.unicode.org/license.txt)
if distributing data later. Confirm the reference runtime's Unicode version
and compare its token IDs before adopting tables in the library.

## Attention review

The [Qwen3.5 implementation in Transformers 5.4.0](https://github.com/huggingface/transformers/blob/v5.4.0/src/transformers/models/qwen3_5/modeling_qwen3_5.py)
provides comparison equations for scaled attention and recurrent gated delta
updates. The [scalar kernels](affinity/attention.blood) stay private until a
model caller defines the layer boundary. They share widened dot products
and logical payload checks with projection. One head takes unpadded rows.
Full attention includes every key and reuses one max-shifted softmax row.
The causal kernel starts at zero, decays state, predicts the current value,
writes a gated residual along the key and reads with the scaled query.
It takes prepared queries, keys and post-activation gate fractions.
This isolates the recurrence from convolution, rotary encoding, head
grouping, normalization and learned projections. The private stack combines them.

## Header-only inventory and comparison plan

For [Late 0.6B revision 7bba8e7](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/tree/7bba8e7cf2075dec747fa8557f41eb90e70361ed)
the following file lengths and SHA-256 identifiers come from Git LFS
pointers. The opt-in CPU test matched both complete files against these records.

| Asset | File bytes | Header bytes | F32 tensors | LFS SHA-256 |
| --- | ---: | ---: | ---: | --- |
| model.safetensors | 2377321184 | 34776 | 305 | 107eaae48d026ea20458b30dd755a0f1475b34fcf5a1895123ad67a2385b9d6b |
| 1_Dense/model.safetensors | 524376 | 80 | 1 | ea18dae8901decaf9533aaeda9123a52770c8b65680f17e37d15ff6fce085172 |

Read bytes 0–7 only, enforce a 1 MiB header ceiling and require HTTP 206.
Read exactly bytes 8–34783 and 8–87 respectively with matching hard byte
limits. Save those JSON slices as base.json and dense.json under
`.affinity-lab/`. Copy [the probe](lab/header_tests.blood) into affinity/
in a disposable checkout and run `blood test -k 'pinned header'`.
Its schema covers the entire file, including visual tensors that text
inference will omit. Text weights span 1,974,914,816 payload bytes.
The token table alone occupies 1,017,118,720 bytes. For a future GPU trial
check adapter storage limits, split large bindings, reuse resident weights
and time transfers, including cold startup. Keep a CPU fallback.

### Pinned CPU replay

In a disposable checkout copy [model_tests.blood](lab/model_tests.blood)
into `affinity/` and run
`BLOOD_NO_VERDICT_CACHE=1 blood test -k 'pinned CPU' --dev --engine native --timeout 300`.
Supply the ten named assets under `$HOME/.cache/blood-affinity/<full revision>/`
with their original relative paths. The test reads local files only. It
checks lengths and SHA-256 against LFS records for weights and tokenizer
and against the seven inspected configuration files for the pinned revision.
Allow memory for both files, hashing and concurrent buffers in addition to
the 96 MiB per-operation limit for encode (4096 × 6144 F32 values).
The short residual probe uses 32 MiB per operation. Neither limit bounds
process memory. LateCpu holds both files and returns checked Embeddings.

The untruncated query `a!` uses IDs [248077,64,0] and retains [0,1,2].
Document `a!1` uses [248078,64,0,16] and retains [0,1,3]. The independent
Blood calculation confirmed these assumptions. Compare F32
residuals after layers 1, 2, 6 and 12 for all seven positions at width 1024
(114,688 bytes), then six normalized rows at width 128 (3,072 bytes).
That is 117,760 bytes before metadata. Keep Avidity's repair holdout sealed
pending external parity and a joint trial freeze.

To replay the [independent comparison](CLAIMS.md#observed--blind-blood-comparison)
set `AFFINITY_REFERENCE` to the absolute private directory containing the
frozen REFERENCE.md and ten little-endian row-major files. The filenames
use q or d followed by 1, 2, 6, 12 or final and the .bin extension. The
test checks the manifest digest and each file digest. Without the variable
the opt-in test runs only the original smoke check. The reference code and
outputs stay outside Git. The lab calls run_layer for residuals and run_stack
for the final result, keeping instrumentation out of the library.

### Independent reference gap

The [LiteRT conversion](https://huggingface.co/litert-community/pplx-embed-v2-late-0.6b)
reports rounded scores. [Semantero](https://github.com/standard-model-lagrangian/Semantero/blob/e95cd0ded224cfc93dc2a09d0849d3f0b3384d0b/pplx/README.md)
describes generating a reference locally. Neither supplied matching F32
token vectors for these inputs in the independent search.

No independently published output vectors were identified in the
[model card](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b/blob/7bba8e7cf2075dec747fa8557f41eb90e70361ed/README.md)
or [technical report](https://arxiv.org/abs/2610.29523). Require independent
invented query and document cases with asset hashes, tokenizer and Unicode
versions, runtime revision, precision, exact IDs, masks, positions and
layer outputs. Before comparison, require finite values and exact shapes.
For F32 reference activations use a screening threshold of absolute error
≤ 1e−5 + 1e−4 × absolute reference value per component. The floor covers
near-zero roundoff and the relative term scales with activation magnitude.
This provisional diagnostic threshold establishes no accuracy bound.
Leave lower precision unassessed until separate tolerances are declared.

Avidity's [joint caller](https://github.com/phren0logy/blood-avidity/blob/f2e34189dbdcc09ce2d46f22f14930329921a17e/lab/interop/joint/axes_tests.blood)
uses the retained positions for x!y. Restoring the masked row changes the
score from −1 to +1. Avidity owns moving those positions into Metadata
after assertions. Keep a single borrowed TokenView and independent consumer
validation because callers can construct views outside Affinity.

## Miniature layer

The private [grouped layer](affinity/layer.blood) consumes checked
matrices. It applies offset RMSNorm, packed query and output gate projection,
key and value projection, query and key normalization, full attention,
sigmoid gating, output projection and a residual. A second offset RMSNorm
feeds SwiGLU and the second residual. The existing project function handles
final row selection and normalization. Keep all input rows until mixing ends.
The byte limit applies per matrix operation, including attention scratch,
and excludes other live matrices. The original two-row oracle uses zero rotary dimensions.
The full hybrid stack remains open.

## Token lookup review

The private [lookup](affinity/lookup.blood) feeds the miniature layer from
a validated tensor table. Retain checked shape and dtype in each index entry
so equal byte lengths cannot reinterpret an F16 table as F32. Borrow the
payload and decode requested little-endian rows directly into one output
matrix. Repeated IDs remain repeated. Look up every contextual token before
applying the document mask. The input byte vector still owns the whole file.

## Text rotary encoding

The miniature now rotates normalized queries and keys before attention.
The pinned text configuration gives a 256-wide head, partial factor 0.25
and base 10,000,000. Pair the first 32 channels with the next 32. For
contiguous unpadded text all axes share the same position, so their
interleaving does not change the angle. Reuse local query and key storage.
A failure discards these temporary matrices and leaves caller inputs intact.
No image, cache-offset or mixed-position handling is assumed.

## Grouped attention

The miniature and grouped fixtures now share one full-attention kernel.
Infer head width from query normalization weights and require matching
key normalization. Each query head has adjacent query and gate blocks.
Normalize and rotate each head separately. Query head h reads key and
value head floor(h / group size). Keep K and V compact, reuse one score
row and concatenate results in query order before the output projection.
The one-head case uses the same indexing. No changes to Avidity.

## Learned recurrent layer

[DeltaLayer](affinity/recurrent.blood) shares the residual SwiGLU block
with full attention. It assumes equal counts and widths of query, key and
value heads as in the pinned text configuration. Project normalized tokens
into contiguous Q, K and V blocks. Traverse rows backwards for in-place
causal depthwise convolution so earlier taps remain readable. Apply SiLU
and L2-normalize only Q and K with epsilon inside the square root.

Project the update and decay controls separately. Combine the learned
log rate and log softplus before exponentiation to handle opposing extreme
values. For arguments outside ±36 the softplus tails use their limiting
forms. Each head starts from zero and runs the existing delta recurrence.
The output norm applies direct gain and a SiLU gate before output projection.
The residual stream uses offset gains. Keep both layer types private until
the pinned loader and complete sequence of layers are exercised.

## Synthetic depth check

The same serialized fixture builder now supplies one or six pairs.
The stack validates selected positions before lookup and keeps every row
through the final layer. Standalone projection shares the selection check.

For the six-pair fixture let a be the first component of each RMS-normalized
row. Use epsilon 1e−6 inside every normalization root except final L2.
Set k = SiLU(2a) / √(SiLU(2a)² + ε) and v = SiLU(a). Reset state to zero
per delta layer. For each row halve state, then add k(v − k·state)/2.
With r = k·state add v·r/√(r² + ε) to the original first component.
Average the RMS-normalized updated rows and add half this mean with
components swapped to each row. Repeat six times. Final projection
normalizes (2x, −y). Check intermediate residuals separately because
final normalization can hide scale errors.

## Passage comparison

The [optional lab](lab/passage_tests.blood) uses the same CPU model and
comparator. The first two cases call the public encoder. The last one
checks public rejection and feeds both accent spellings through the
experimental NFC implementation, scanner and shared inference path.

| Input | Role | IDs | Retained positions |
| --- | --- | --- | --- |
| red fox? | Query | 248077, 1114, 37550, 30 | 0, 1, 2, 3 |
| red fox! | Document | 248078, 1114, 37550, 0 | 0, 1, 2 |
| café 2. | Document | 248078, 895, 56868, 220, 17, 13 | 0, 1, 2, 3, 4 |

To replay, prepare the [NFC inputs](#unicode-16-nfc-experiment) and
[model cache](#pinned-cpu-replay) in a disposable checkout. Copy
`lab/{model,nfc,passage}_tests.blood` into `affinity/`. Set
`AFFINITY_PASSAGES` to the private directory containing the second frozen
REFERENCE.md, q.bin, a.bin and b.bin. Run
`BLOOD_NO_VERDICT_CACHE=1 blood test -k 'independent CPU passage' --engine native --dev --timeout 300`.

The [Python Tokenizers 0.23.3 lock](https://github.com/huggingface/tokenizers/blob/v0.23.3/bindings/python/Cargo.lock#L1181-L1184)
pins unicode-normalization-alignments 0.1.12. Its [tables](https://docs.rs/unicode-normalization-alignments/0.1.12/src/unicode_normalization_alignments/tables.rs.html#18)
declare Unicode 9.0.0. Our lab uses Unicode 16.0. The checkpoint alone
does not identify an exact runtime build. [Added token extraction](https://github.com/huggingface/tokenizers/blob/v0.23.3/tokenizers/src/tokenizer/added_vocabulary.rs#L494-L515)
handles unnormalized markers before normalizing remaining spans. Affinity
rejects embedded markers. The [Sentence Transformers 6.0 mask](https://github.com/huggingface/sentence-transformers/blob/v6.0.0/sentence_transformers/multi_vector_encoder/modules/multi_vector_mask.py#L92-L152)
compares token IDs after contextualization. Only exact skiplist IDs are
removed for documents. The prefix and composite punctuation tokens remain.

## CPU profiling and dense projections

[The timing entry](lab/profile.blood) mirrors the invented inputs from
[Avidity ba49a06](https://github.com/phren0logy/blood-avidity/blob/ba49a0683927d5c9e6aa9f878628477019a38299/lab/interop/joint/paraphrase_tests.blood).
Use a disposable checkout with the private model cache. Copy the entry and
[benchmark](lab/dense_bench.blood) into affinity/. Temporarily set
`entry: "affinity.main"` and `caps: [.Env,.Fs,.Clock,.Stdio]` in the affinity
package. Build with `blood build affinity.main --opt 1 --symbols -o candidate`.
Repeat with the same driver against d066906 for the baseline. Run the two
binaries in baseline, candidate, candidate, baseline order. Compare the
stdout SHA-256 over all 15 final row buffers. Timings go to stderr.
Run `blood profile --bin ./candidate --runs 1 --warmup 0` for each binary
and `blood bench -k dense --samples 5 --warmup-ms 150 --min-ms 120` for
each source. The benchmark uses the compiler's release settings.

The first query follows file reads, hash checks, tokenizer setup and model
loading. Repeat it three times, then retain all twelve document embeddings
and encode B, C and E. These are process starts with uncontrolled filesystem
cache state. They do not measure a cold disk or ranking. The final probe
times a separate weight materialization and projection on seven input rows.
It is a kernel sample, not a breakdown of all layer time.

For widths of at least 128, four tokens share a traversal of each dense
weight row. Pack input features as four f64 lanes and broadcast each weight.
Duplicate the last active row for unused lanes and write only active results.
Each lane accumulates in original feature order. Scratch costs 32 bytes per
feature. Use the scalar loop for one row, smaller widths or insufficient
scratch space. The caller's output budget and the embedding space stay fixed.
