---
type: agent-guide
description: Rules for agents working in iot-esphome, the repo of per-device ESPHome configurations, and how to check a device.
tags: [agent-guidance, esphome, iot]
---

# AGENTS.md — iot-esphome

ESPHome configurations for the household's devices, one `*.yaml` per device.

## Checks

CI compiles only the devices in the `matrix` of `.github/workflows/build.yaml`. For any other device a
green CI says nothing. Check the device you changed:

```bash
esphome config <device>.yaml >/dev/null
```

- **Keep the redirect.** Without it the command prints every secret in clear text. Errors still appear,
  and the exit code is then 2.
- It needs a `secrets.yaml`, which git ignores, with every name the device uses. For
  `interactive-map.yaml` the placeholders that `build.yaml` writes are enough.

## Design history

Which app a device talks to, the MQTT topics and REST endpoints it uses, and why the configs look the
way they do live in a private knowledge base, not in this repo. Use the global `knowledge-base` skill
before changing how a device integrates with the rest of the homelab.

## Doc frontmatter

Every `.md` in this repo starts with YAML frontmatter:

- `type` (required, one value): `repository`, `agent-guide`, `component`, `reference`, `guide` or `proposal`.
- `description` (required): one sentence on what the doc covers today.
- `tags`: lowercase kebab-case list of capabilities and systems the doc covers in a section of its
  own (e.g. `esphome`, `iot`, `mqtt`). Reuse existing tags before adding new ones.
- `component`: the unit's published name, only when `type: component`.
