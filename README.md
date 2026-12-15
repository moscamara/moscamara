# Jiraroj Praditcharoenkul

I maintain [SkillGuard](https://github.com/moscamara/hermes-agent-skills-toolkit), an open-source Python toolkit for reviewing AI agent skills before you enable them.

## SkillGuard

[![SkillGuard checks](https://github.com/moscamara/hermes-agent-skills-toolkit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/moscamara/hermes-agent-skills-toolkit/actions/workflows/ci.yml)
[v0.1.4 · Development preview](https://github.com/moscamara/hermes-agent-skills-toolkit/releases/tag/v0.1.4) · [MIT license](https://github.com/moscamara/hermes-agent-skills-toolkit/blob/main/LICENSE)

When a skill changes, I want to know which files changed and what deserves a closer look. SkillGuard runs locally without an API key and never executes the skill being inspected.

| Command | What it tells you |
| --- | --- |
| `check` | Which files have metadata issues or recognizable credential patterns? |
| `manifest` | What are the SHA-256 hashes of the files you reviewed? |
| `verify` | Which files were added, removed, or changed since that review? |

A clean scan cannot establish that a skill is safe to run. [Read the threat model and limits](https://github.com/moscamara/hermes-agent-skills-toolkit#threat-model-and-limits).

## Maintenance and security

My current focus is reliable file inspection across Linux, macOS, and Windows. I use Python, YAML, and GitHub Actions to test edge cases and verify release packages.

[Contributions](https://github.com/moscamara/hermes-agent-skills-toolkit/blob/main/CONTRIBUTING.md) are welcome. For a bug report, include your OS, Python version, and a small example with synthetic data. Please [report vulnerabilities privately](https://github.com/moscamara/hermes-agent-skills-toolkit/security/advisories/new) and keep real credentials out of reports.
