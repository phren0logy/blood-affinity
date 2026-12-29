# Affinity

Affinity is an experimental in-process [Blood](https://github.com/anomalyco/blood)
library for producing token embeddings. The first target is
[Perplexity Late 0.6B](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b)
on CPU. [Avidity](https://github.com/phren0logy/blood-avidity) will use
the vectors to rank passages.

**Current scope** · Affinity validates finite row-major matrices and
[role-specific token embeddings](DESIGN.md#embedding-contract-v1). It checks supplied
[SafeTensors bytes](affinity/tensors.blood) and applies [Late byte-pair rules](affinity/late.blood)
to Unicode text or caller-normalized, pre-split pieces. A [scalar kernel](affinity/projection.blood)
projects and normalizes supplied hidden states. The [CPU stack](affinity/stack.blood)
runs two- and twelve-layer synthetic fixtures. An [opt-in CPU test](lab/model_tests.blood)
also matched independent Blood calculations on invented ASCII and Unicode inputs
with pinned weights. External runtime parity remains open.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

Follow the [Weftbook scope](docs/weftbook.md) when selecting inputs. Pass
only authorized excerpts. Keep document paths and provenance with the caller.

## Opt-in CPU inference

For a Git dependency, include `.Scheduler` in the executable's `caps` and
set `caps: [.Scheduler]` on the `Dep` for Affinity. With only the executable
grant, `blood check` rejects the external caller. Keep these grants in the
optional inference worker. Supply `std.tasks.PoolTasks` around encoding.

Read the [pinned assets](DESIGN.md#pinned-cpu-replay) locally. Pass the two
SafeTensors files in base, dense order and borrow the tokenizer JSON bytes.

```blood
let model = affinity.LateCpu.load(move base, move dense, tokenizer)?
provide { std.tasks.PoolTasks } {
    let query = model.encode(.Query, "café")?
    let passage = model.encode(.Document, "A café nearby.")?
}
```

Reuse the model. The [loader](affinity/cpu.blood) verifies lengths, SHA-256
and tensor inventory. It prepares text weights once. The caller controls
the [task budget](CLAIMS.md#observed--native-worker-task-budget). Set
`BLOOD_THREADS=4` in the child environment to match the full-document trial.
No I/O occurs in the library.
[Tokenization](DESIGN.md#unicode-input) applies Unicode 9 NFC and rejects
embedded markers. Rebuild disposable vectors for the new space ID. Check
`metadata().truncated` before use. See [CPU measurements](CLAIMS.md#observed--prepared-parallel-cpu).

## Verify

Use Blood 0.0.26 and a compatible Clang driver. Run from the workspace root.

```sh
blood run workflow.main -- verify
```

This verifies the dependency lock, checks the workspace, runs uncached tests
and lints both packages. No weights, model downloads or GPU are required.

- [Design and implementation handoff](DESIGN.md)
- [Claims and evidence](CLAIMS.md)
- [Project instructions](AGENTS.md)

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The [Blood skill](.agents/skills/blood/LICENSE)
has its own MIT notice. Model weights are distributed separately under
their respective terms.
