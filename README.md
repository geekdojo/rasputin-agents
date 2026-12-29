# rasputin-agents

Install and operate [Rasputin](https://rasputin.geekdojo.com), an open-source
homelab cluster system in beta, with one skill for Claude Code and Codex.

This repository is licensed under [AGPL-3.0](LICENSE).

## Claude Code

```
/plugin marketplace add geekdojo/rasputin-agents
/plugin install rasputin@geekdojo
```

Then ask Claude to "install Rasputin on my homelab" — the `rasputin:rasputin-setup`
skill drives the flash (dry-run first, always), verifies checksums and signatures,
polls the cluster's health probe, and hands off the passkey step to you.

## OpenAI Codex (and other Agent Skills clients)

```
git clone https://github.com/geekdojo/rasputin-agents
cd rasputin-agents && codex
```

Codex auto-discovers the skill from `.agents/skills/` and reads `AGENTS.md` — then ask it
to install Rasputin. Any agent supporting the open
[Agent Skills](https://agentskills.io) format works the same way.

## No agent at all

Everything the skill does is plain shell against documented endpoints:
[Install with an AI agent](https://rasputin.geekdojo.com/docs/agents/) is the
human-readable contract, and
[Get in the first time](https://rasputin.geekdojo.com/docs/get-in-the-first-time/) is
the one-time trust and passkey path.

## Layout

```
.claude-plugin/marketplace.json          this repo as a Claude Code plugin marketplace
.claude-plugin/plugin.json               the "rasputin" plugin (repo root = plugin root;
                                         its `skills` field points at .agents/skills/)
.agents/skills/rasputin-setup/SKILL.md   the ONE canonical skill — Codex finds it here by
                                         convention, the Claude Code plugin by manifest
AGENTS.md                                instructions for agents working in this repo
CLAUDE.md                                imports AGENTS.md for Claude Code (which doesn't read
                                         AGENTS.md natively)
```

## AI-assisted development

This project is developed by a human maintainer working with AI coding assistants;
AI-assisted commits carry `Co-Authored-By` trailers naming the model. Per-process levels:
[AI-DECLARATION.md](AI-DECLARATION.md). Approach, accountability, and provenance:
[AI_DISCLOSURE.md](AI_DISCLOSURE.md).

## Trust

The Rasputin root CA (release-signature trust anchor, also baked into every image) is
published at https://rasputin.geekdojo.com/rasputin-root-ca.pem. Its SHA-256 fingerprint,
mirrored here as a second channel:

```
67:7E:57:06:13:87:3E:08:A3:2C:F5:F4:52:76:10:33:8D:57:5A:C4:E9:67:5C:CD:91:C4:43:FE:BD:27:C1:B9
```

The flasher (`bootstrap.sh`) carries the same fingerprint in its own source and refuses a
root CA that does not match it, so a first flash does not depend on anyone comparing this
by eye. This mirror is for a human who wants a second channel.

It's beta. Starting with 2026.12.1, a cluster can update to newer stable releases
without reflashing. Read the release notes before updating: if a release requires
installing another one first, they will say so. Issues → [rasputin-control-plane](https://github.com/geekdojo/rasputin-control-plane/issues).
