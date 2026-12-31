---
name: affinity-blood
description: Use when working on local embedding inference.
---

# Working on Affinity

Start with the [model design](../../../DESIGN.md) and [scope](../../../docs/weftbook.md).
Keep model evaluation separate from ranking. Use invented inputs and
disposable fixtures. Keep weights and real data out of commits and logs.
If independent reference values are unavailable, report what ran and leave
numerical parity unverified.

Follow [project instructions](../../../AGENTS.md) for the installed Blood
skill and verification steps. This guide grants no access.

Use the target workspace's `workspace.blood` pin. Check `blood --version`
and read the matching installed release skill after verifying its `.version`.
Leave overrides and host defaults alone. Change pins only for an explicit
upgrade following [project instructions](../../../AGENTS.md).
