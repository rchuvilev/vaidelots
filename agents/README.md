# agents

One directory per agent: `agents/<agentName>/`.

A *skill* (see the category folders at the repository root) is a capability an
agent may load. An *agent* is the actor that loads them — its own instructions,
its own resources, and the set of skills it is expected to have available.

## Layout

```
agents/<agent-name>/
├── AGENT.md          # required: frontmatter + instructions
├── skills/           # optional: skills owned by this agent
├── references/       # optional: docs read on demand
├── scripts/          # optional: executable helpers
└── assets/           # optional: templates, fixtures
```

The sub-folder names deliberately mirror the skill layout, so the same
conventions apply in both places and nothing has to be learned twice.

## Conventions

- One agent per directory; the directory name is the agent identifier.
- Prefer a shared skill in a root category over a copy under `agents/*/skills/`.
  Put a skill under an agent only when it is genuinely specific to that agent.
- Keep `AGENT.md` focused — move long material into `references/` and link it,
  so it is read only when needed.

## Contents

| agent | description |
|---|---|
| `assistant` | _structure only — no content yet_ |
| `boss` | _structure only — no content yet_ |
