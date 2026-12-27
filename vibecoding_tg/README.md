# vibecoding_tg

Skills mentioned in the Telegram channel [@vibecoding_tg](https://t.me/vibecoding_tg),
harvested from its full history.

| | |
|---|---|
| channel | https://t.me/vibecoding_tg |
| messages scanned | 4,218 (id 1 → 4767) |
| history covered | 2021-09-04 → 2026-12-27 |
| skills extracted | **153** |
| with a site | 77 |
| published on npm | 23 |
| first/last mention | 2025-06-25 → 2026-12-26 |

## Layout

Each entry is a folder holding provenance only — the upstream code is **not**
vendored here:

```
<skill-name>/
├── source.json   # repo / site / npm + where the channel mentioned it
└── README.md     # upstream description + quoted posts
```

### source.json

```json
{
  "name": "...", "title": "...", "description": "...",
  "repo": "https://github.com/...",
  "site": "https://...",
  "npm":  "https://www.npmjs.com/package/...",
  "discoveredVia": { "channel": "...", "posts": ["https://t.me/vibecoding_tg/<id>"],
                     "firstMentioned": "YYYY-MM-DD", "evidence": "url|text|url+text" },
  "repoMeta": { "stars": 0, "license": "...", "archived": false, "lastPush": "..." }
}
```

`repo`, `site` and `npm` are `null` when that source does not exist —
absence is recorded explicitly rather than by omission.

## How the list was selected

Of 880 distinct links in the channel, a link is kept as a *skill* when either:

- **the URL names it** — `/skill`, `/skills`, `-skill` in the path (64 hits), or
- **a focused post calls it one** — the post uses skill/скилл/навык *and* links
  to at most 3 things, so the word and the link are unambiguously the same project.

The link-count cap matters: 9 posts are "top repos this week" round-ups where
"skills" describes a *neighbouring* link. Without it, `microsoft/markitdown`,
`block/buzz` and `citrolabs/ego-lite` are pulled in as skills. 40 of 130
text-only candidates were rejected this way; the filter was verified in both
directions (the five canonical vendor repos — anthropics, openai, huggingface,
cloudflare, vercel-labs — all survive it).

Every repo was then re-fetched from the GitHub API: **153/153 resolve**, so
`stars`/`license`/`archived` are measured, not copied from the posts.

## Most starred

| skill | ★ | description |
|---|---|---|
| [`skills`](skills/) | 358,206 | Skills for Real Engineers. Straight from my .agents directory. |
| [`everything-claude-code`](everything-claude-code/) | 329,913 | The agent harness performance optimization system. Skills, instincts,  |
| [`deepseek-harness`](deepseek-harness/) | 300,881 | DeepSeek Harness: Everything is a Plugin. |
| [`andrej-karpathy-skills`](andrej-karpathy-skills/) | 243,360 | A single CLAUDE.md file to improve Claude Code behavior, derived from  |
| [`anthropics-skills`](anthropics-skills/) | 212,612 | Public repository for Agent Skills |
| [`ui-ux-pro-max-skill`](ui-ux-pro-max-skill/) | 173,337 | An AI skill that provides design intelligence for building professiona |
| [`claude-code`](claude-code/) | 160,608 | Claude Code is an agentic coding tool that lives in your terminal, und |
| [`taste-skill`](taste-skill/) | 133,980 | Agent skills that give coding agents taste: art direction, reference i |
| [`impeccable`](impeccable/) | 131,401 | The design vocabulary for your coding agent. Steer with polish and bol |
| [`agent-skills`](agent-skills/) | 126,915 | Production-grade engineering skills for AI coding agents. |
