# Affinity

Affinity is an experimental [Blood](https://github.com/anomalyco/blood)
library that turns a query or passage into normalized token vectors in
process. Its CPU encoder targets [Perplexity Late 0.6B](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b).
You can use it without a search index.

Fibril’s [optional local worker](https://github.com/phren0logy/blood-fibril/blob/cc1ebce6c465bec93e65bf74725bf502f7d2117b/lab/worker/main.blood)
encodes authorized passages with Affinity and passes the vectors to Avidity
for MaxSim ranking. Fibril rechecks access and source revisions before
display. Word search skips the worker. Affinity itself depends
on [Blood’s regex package](affinity/package.blood) and can run without
either project or a GPU. See [how the Blood projects fit together](docs/blood-ecosystem.md).

For a single ASCII query–passage pair, the separate [MiniLM scorer](lab/PAIR.md)
returns a raw score and a clipping flag. The Fibril worker uses Late 0.6B.
[Comparing MiniLM against Avidity’s MaxSim ranking](DESIGN.md#outstanding-work)
remains open.

## Try the embedding contract

From the workspace root with Blood 0.0.26 and a compatible Clang driver, run

```sh
blood pkg fetch --frozen
blood test -k 'axes-v1'
```

The [fixture](affinity/embedding_tests.blood) checks a query and three
documents with invented two-component vectors. It preserves signed values,
roles and gaps in token positions. See the [expected MaxSim scores](DESIGN.md#shared-synthetic-examples)
for Avidity's side of the handoff. No weights or GPU are needed.

For the full [verification workflow](workflow/main.blood), run
`blood run workflow.main -- verify`. It checks the lock, checks both
packages, runs uncached tests and lints the workspace.

## Opt-in CPU inference

For a Git dependency, include `.Scheduler` in the executable's `caps` and
set `caps: [.Scheduler]` on the `Dep` for Affinity. With only the executable
grant, `blood check` rejects the external caller. Keep these grants in the
optional inference worker. Supply `std.tasks.PoolTasks` around encoding.

The caller reads `model.safetensors`, `1_Dense/model.safetensors` and
`tokenizer.json` locally. The [loader](affinity/cpu.blood) checks their sizes
and SHA-256 digests before parsing. Move both weight buffers in base, dense
order and borrow the tokenizer bytes. Reuse the loaded model.

```blood
let model = affinity.LateCpu.load(move base, move dense, tokenizer)?
provide { std.tasks.PoolTasks } {
    let query = model.encode(.Query, "café")?
    let passage = model.encode(.Document, "A café nearby.")?
}
```

Pass only [selected text](docs/weftbook.md). Check both results for
`metadata().truncated` before scoring. The [Fibril worker](https://github.com/phren0logy/blood-fibril/blob/cc1ebce6c465bec93e65bf74725bf502f7d2117b/lab/worker/main.blood#L76-L84)
rejects the whole request on clipping. The caller sets the [task budget](CLAIMS.md#observed--native-worker-task-budget).

## What the evidence covers

- The [CPU replay](DESIGN.md#pinned-cpu-replay) checks seven additional
  configuration files. With pinned weights and invented inputs, [independent
  Blood calculations](CLAIMS.md#observed--independent-passage-vectors)
  agreed on tested passages. [Upstream F32 replay](CLAIMS.md#sampled--upstream-f32-replay)
  passed two pinned inputs. [Twelve Unicode examples](lab/tokenizer_tests.blood)
  also matched upstream content IDs for both roles.
- Affinity supplies a [synthetic CPU projection](affinity/signed_projection_tests.blood)
  for a [WebGPU comparison](CLAIMS.md#sampled--webgpu-projection-and-readback). The [9B study](DESIGN.md#bounded-9b-feasibility)
  includes a [document](CLAIMS.md#sampled--9b-document-replay) and
  [four-row](CLAIMS.md#sampled--9b-query-replay) and
  [nine-row](CLAIMS.md#sampled--9b-tile-boundary) queries with streamed layers.
  The [65-row probe](CLAIMS.md#observed--9b-attention-boundary) exceeded
  the error limit at layer 32.
  An [RTX 4090 experiment](CLAIMS.md#observed--persistent-9b-gpu-buffers)
  reused 16 layers of feed-forward weights across short queries. Retaining
  all 32 layers exhausted GPU memory.
  The public encoder remains CPU-only and 0.6B.
  The [hybrid layer trial](CLAIMS.md#sampled--hybrid-06b-layer-on-rtx-4090)
  kept attention on CPU and ran seven dense operations on GPU.
  The [persistent worker trial](CLAIMS.md#sampled--persistent-gpu-worker)
  checks repeated queries and documents with changing lengths.

See the [embedding contract](DESIGN.md#embedding-contract-v1),
[claims and measurements](CLAIMS.md) and [project instructions](AGENTS.md).

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The [Blood skill](.agents/skills/blood/LICENSE)
has its own MIT notice. Model weights are distributed separately under
their respective terms.
