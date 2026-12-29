# Affinity

Affinity is an experimental in-process [Blood](https://github.com/anomalyco/blood)
library for producing token embeddings. The first planned target is
[Perplexity Late 0.6B](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b)
on CPU. [Avidity](https://github.com/phren0logy/blood-avidity) will use
the vectors to rank passages.

**Current scope** · Affinity validates finite row-major matrices and
[role-specific token embeddings](DESIGN.md#embedding-contract-v1). It checks supplied
[SafeTensors bytes](affinity/tensors.blood) and applies [Late byte-pair rules](affinity/late.blood)
to ASCII or caller-normalized, pre-split text. A [scalar kernel](affinity/projection.blood)
projects and normalizes supplied hidden states. The private [CPU stack](affinity/stack.blood)
runs two- and twelve-layer synthetic fixtures. An [opt-in CPU test](lab/model_tests.blood)
also matched an independent Blood calculation on two invented ASCII inputs
with pinned weights. External runtime parity remains open.
[Unicode normalization](DESIGN.md#unicode-16-nfc-experiment)
is confined to an opt-in experiment.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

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
