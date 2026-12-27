# FrontendPortal

Skills mentioned in the Telegram channel [@FrontendPortal](https://t.me/FrontendPortal),
over the **last 2 years**.

| | |
|---|---|
| channel | https://t.me/FrontendPortal |
| full history available | 2,796 messages (2023-10-31 → 2026-12-24) |
| window applied | 2024-12-27 → 2026-12-27 (last 2 years) |
| messages in window | 1,341 |
| content links in window | 609 (excluding the channel's own join links) |
| **skills extracted** | **2** |
| SKILL.md files vendored | 39 |

Layout and `source.json` schema are identical to [`../vibecoding_tg/`](../vibecoding_tg/).

## Contents

| skill | ★ | SKILL.md | what it is |
|---|---|---|---|
| [`hyperframes`](hyperframes/) | 114,748 | 31 | Agent Skill for making videos with HTML/CSS/JS |
| [`chrome-devtools-mcp`](chrome-devtools-mcp/) | 64,838 | 8 | DevTools skills: memory leaks, a11y debugging, LCP |

## Why only 2, when vibecoding_tg gave 153

This is a **frontend** channel, not an agent-tooling one, and the difference is
not a matter of volume — it changes what the evidence means.

Of 1,341 messages in the window, 16 contain *skill/скилл/навык*. Reading them
shows the word almost always means **"improve your skills"** — challenge
platforms, interview prep, roadmaps:

> Нашел классную штуку для практики — BigDevSoon. Это платформа с 100
> челленджами для **прокачки навыков**. — [/1981](https://t.me/FrontendPortal/1981)

Applying vibecoding_tg's keyword rule unchanged would import BigDevSoon,
Frontend Mentor, BFE.dev and YeaHub as "skills". So the word alone is not
accepted here; it must sit in an agent-skill context or in the URL.

### One rejection worth recording

The first pass included `mcp` as an agent-context signal and returned 4
candidates. Reading each post demoted two:

| candidate | post says | verdict |
|---|---|---|
| `gemini-cli` | "опенсорс AI-агент … можно прикрутить любой MCP сервер" | agent, ships no skill |
| `open-seo` | "SEO-аудиты и MCP для ИИ-агентов" | MCP server, not a skill |

An MCP server is a different artefact from a skill, however adjacent, so `mcp`
was removed from the pattern. The automated matcher ranked by the same word
overlap the search uses — which is exactly why each label was confirmed by
reading the post rather than trusting the score.

Both survivors are explicit in the channel's own words: HyperFrames is
introduced as *"один Agent Skill"*, and chrome-devtools-mcp is described as
shipping *"Skill для обнаружения утечек памяти / отладки доступности /
оптимизации LCP"* — the skills are the subject, not the server.
