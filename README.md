# Affinity

Affinity is an experimental in-process [Blood](https://github.com/anomalyco/blood)
library for producing token embeddings. The first target is
[Perplexity Late 0.6B](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b)
on CPU. [Avidity](https://github.com/phren0logy/blood-avidity) will use
the vectors to rank passages.

**Current scope** · Affinity validates finite row-major matrices and
[role-specific token embeddings](DESIGN.md#embedding-contract-v1). It checks supplied
[SafeTensors bytes](affinity/tensors.blood) and applies [Late byte-pair rules](affinity/late.blood)
to ASCII or caller-normalized, pre-split text. A [scalar kernel](affinity/projection.blood)
projects and normalizes supplied hidden states. The [CPU stack](affinity/stack.blood)
runs two- and twelve-layer synthetic fixtures. An [opt-in CPU test](lab/model_tests.blood)
also matched an independent Blood calculation on invented ASCII inputs
with pinned weights. External runtime parity remains open.
[Unicode normalization](DESIGN.md#unicode-16-nfc-experiment)
is confined to an opt-in experiment.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Opt-in CPU inference

Read the [pinned assets](DESIGN.md#pinned-cpu-replay) locally. Pass the two
SafeTensors files in base, dense order and borrow the tokenizer JSON bytes.

```blood
let model = affinity.LateCpu.load(move base, move dense, tokenizer)?
let query = model.encode(.Query, "a!")?
let passage = model.encode(.Document, "a!1")?
```

Reuse the model. The [loader](affinity/cpu.blood) verifies lengths, SHA-256
and tensor inventory. It performs no I/O. Raw inputs must be ASCII and free
of added tokens. Check `metadata().truncated` before using results. Budget
for both files and working buffers. Start with short inputs. See the [CPU measurements](CLAIMS.md#observed--four-row-cpu-projection).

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
