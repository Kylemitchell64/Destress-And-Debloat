# Destress & Debloat

Practical, safety-first tools for a faster, quieter, less bloated home: AI-agent prompts, scripts and guides for home networks, smart homes and over-stuffed devices.

Everything here follows the same rules: **measure before you change, change one thing at a time, and always know how to undo it.**

## Contents

| Category | Tool | What it does |
|---|---|---|
| Network | [Wi-Fi & Home Network Speed: Diagnostic Deep Dive](prompts/network/wifi-speed-deep-dive.md) | Agent prompt that isolates the bottleneck layer by layer (RF, client stack, router, WAN line, DNS) and applies ranked, reversible fixes, including bufferbloat/SQM tuning. |

More categories planned: smart-home hygiene (IoT segmentation, local control, cloud-dependency audits), OS debloating (Windows, macOS, Android, smart TVs), and privacy/telemetry reduction.

## Repository layout

```
prompts/        Copy-paste prompts for AI agents and assistants, grouped by topic
  network/      Wi-Fi, LAN, router and ISP diagnostics and tuning
scripts/        (planned) Standalone scripts, read-only by default
guides/         (planned) Human-readable how-tos and reference material
```

## Using a prompt

1. Open the prompt file and copy the block under **The prompt**.
2. Paste it as the first message to an AI agent running on the affected device. A terminal agent that can run shell commands gets the most out of it. Chat-only assistants work if you paste command output back.
3. Follow along. The prompts are built to observe first, present a plan, and wait for your approval before touching anything.

## Safety principles

Every contribution must:

- **Read before write.** Diagnose and measure before changing anything.
- **Ask before acting.** No changes, installs or privileged commands without explicit user approval.
- **Be reversible.** Every change ships with its rollback.
- **Protect secrets.** Never ask for passwords, keys or tokens in chat or logs.
- **Stay legal.** No regulatory-domain spoofing, no bypassing provider or vendor locks, no targeting devices you don't own.
- **Avoid myths.** No snake-oil "optimizers" or registry-tweak packs. Claims should be backed by a mechanism and a measurement.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). To report an unsafe instruction privately, see [SECURITY.md](SECURITY.md).

## Disclaimer

These tools change settings on your devices and network. Review what an agent or script proposes before approving it. Provided as-is, with no warranty (see [LICENSE](LICENSE)).

## License

[MIT](LICENSE)
