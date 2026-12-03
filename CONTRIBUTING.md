# Contributing

Thanks for helping make homes and devices calmer and leaner.

## What fits here

- **Prompts** for AI agents/assistants that diagnose, tune or debloat something (network, smart home, OS, apps, TVs, routers).
- **Scripts** that audit or clean up, read-only by default, with any write actions behind an explicit flag or confirmation.
- **Guides** with reproducible, evidence-based steps.

## Requirements for every contribution

1. **Safety principles.** Follow the rules in the [README](README.md#safety-principles): read before write, ask before acting, reversible changes, no secrets, stay legal, no myths.
2. **Generic and anonymous.** No personal names, emails, addresses, network names, MACs, IPs or screenshots containing them. Prompts are written in a neutral first person ("my network") so anyone can paste them as-is.
3. **Cross-platform where it applies.** Cover macOS, Windows and Linux (or say which platforms are supported).
4. **Accurate commands.** Test commands on the platforms you list. Mark anything that needs admin rights.
5. **Header table.** Prompt files start with a short description and the header table (Audience, Needs, Platforms, Time, Changes made), followed by **How to use**, **The prompt** (in a `text` code block) and **Notes**.

## File layout and naming

- `prompts/<topic>/<kebab-case-name>.md`
- `scripts/<topic>/<kebab-case-name>.<ext>`
- `guides/<topic>/<kebab-case-name>.md`

Add a row for the new tool to the **Contents** table in the README.

## Process

1. Fork, then create a branch: `add/<topic>-<short-name>` or `fix/<short-name>`.
2. Make your change and fill in the pull request checklist.
3. One tool per pull request, please.
4. The maintainer reviews every pull request. Nothing reaches `main` without approval.

By contributing, you agree that your work is licensed under the repository's [MIT License](LICENSE) and that you follow the [Code of Conduct](CODE_OF_CONDUCT.md).
