# GEO Checkup — manual edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/geo-checkup-skill)](https://skills.sh/WinSoftLabs30/geo-checkup-skill)

A free agent skill for auditing a web page's chances of being cited by AI answer engines
(ChatGPT, Perplexity, Google AI Overviews) and rewriting it to be more citable.

This is the **manual edition**: a scored checklist, fix recipes and hard rules that any
agent can apply in chat, with no scripts and no dependencies. It is MIT-0 licensed — use
it, change it, ship it.

## Install

```
npx skills add WinSoftLabs30/geo-checkup-skill
```

Or copy or symlink this folder into your agent's skills directory (the folder containing
`SKILL.md`). Works with agents that read SKILL.md files, including OpenCode, Claude Code
and Cursor.

## What it does

When you ask something like "will ChatGPT cite this page?" or "audit my page for AI
search", the skill walks the agent through ten weighted checks (totalling 100), asks for
the buyer questions you care about, and produces:

- a verdict line with a 0–100 score and band (Strong / Good / Needs work / Poor);
- a per-check table with pass / partial / fail and the exact fix;
- a per-question keyword coverage table;
- the heading outline an AI engine sees;
- copy-paste recipes for FAQPage JSON-LD, meta title/description and an answer-first
  paragraph, built only from facts already on the page.

## Checks at a glance

| Check | Weight |
| --- | --- |
| Answer-first structure | 15 (20 without questions) |
| FAQ / Q&A content | 10 |
| Structured data (JSON-LD) | 15 |
| Factual density | 10 |
| Citations & outbound links | 10 |
| Freshness | 10 |
| Author / entity trust | 10 |
| Crawlability & metadata | 10 |
| Chunkability | 5 |
| Query coverage | 5 when questions are given, otherwise folded into structure |

## The paid edition

**GEO Checkup** ([Agensi listing](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/chatgpt-seo-audit-get-your-page-cited-by-ai-search)) is the CLI by the same creator, WinSoftLabs. It automates the same audit from a
saved HTML file: it validates every JSON-LD block with a real parser, computes keyword
coverage for each supplied question, checks the metadata and trust signals, and prints
the 0–100 score with the three fix snippets. Offline, zero runtime dependencies, one
command. This manual edition stands on its own; the CLI saves you the hand-scoring.

## Limits

- It is a checklist, not a ranking oracle. No one can promise a citation.
- It cannot tell whether your facts are true.
- The manual version can only check what the agent can see (visible text and, if you
  provide it, the raw HTML).
- Keyword matching is English-centred.

## License

MIT No Attribution (MIT-0), Copyright 2026 WinSoftLabs. See `LICENSE`.
