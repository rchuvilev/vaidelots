# vaidelots

Storage for portable **Agent Skills** — self-contained folders of instructions
and resources that an agent loads on demand.

Skills here are **universal**, not tied to any single host application. A skill
is a directory containing a `SKILL.md` with YAML frontmatter, plus optional
bundled resources.

## Layout

```
agents/         one folder per agent, each with its own instructions
  mcp-servers/    skills for Model Context Protocol servers
boilerplate/    starter skills, by category
  cli-tools/      skills that drive command-line tools
  swm-model/      skills for SWM model work
  3rd-party/      skills vendored from external sources
vibecoding_tg/  skills harvested from the @vibecoding_tg channel
FrontendPortal/ skills harvested from the @FrontendPortal channel (last 2 years)
```

[`TOPICS.md`](TOPICS.md) clusters every `SKILL.md` in the repository into 30
topics; [`topics.json`](topics.json) is the same data with full membership.

`agents/` holds the actors; the remaining folders hold the skills those actors
can load. See [`agents/README.md`](agents/README.md) for the agent layout.

Each category holds one directory per skill:

```
<category>/<skill-name>/
├── SKILL.md          # required: frontmatter + instructions
├── references/       # optional: docs read on demand
├── scripts/          # optional: executable helpers
└── assets/           # optional: templates, fixtures
```

## SKILL.md format

```markdown
---
name: skill-name
description: What it does and when to use it. This is the primary
  triggering mechanism, so be specific about the situations that
  should activate the skill.
---

# Skill Name

Instructions for the agent.
```

`name` and `description` are required. `description` is what an agent matches
against to decide whether to load the skill, so write it to describe both the
capability and its trigger conditions.

## Conventions

- One skill per directory; the directory name is the skill identifier.
- Keep `SKILL.md` focused — move long material into `references/` and link it,
  so the agent reads it only when needed.
- Skills in `3rd-party/` keep their upstream licence and attribution.

## Portability note

Some hosts discover skills only at the top level of a skills directory and do
not recurse into category folders. When installing into such a host, link or
copy the individual skill directory rather than a category directory.
