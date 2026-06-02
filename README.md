# paper-digest

A [Claude Code](https://docs.claude.com/en/docs/claude-code) **Skill** that turns a single
research paper into a structured, bilingual reading card — and accumulates cards into a
growing local literature library.

It owns the **read → distill → store** stage of a research workflow: give it a paper,
get back a one-screen card (research question, method, key results, limitations,
relevance, quotable lines), then optionally append it to `papers_library.md`.

> 把一篇论文提炼成结构化「速读卡」，并累积成本地文献库。中英双语。

## Demo

```
速读 ./papers/attention-is-all-you-need.pdf
Digest https://arxiv.org/abs/1706.03762
帮我看这篇论文：10.1038/nature14539
```

See [`examples/vaswani2017attention.md`](examples/vaswani2017attention.md) for a worked card.

## Inputs

| Type | Example |
|------|---------|
| Local PDF | `./papers/foo.pdf` |
| arXiv | `https://arxiv.org/abs/1706.03762` |
| DOI | `10.1038/nature14539` |
| Web URL | any article URL |

## Install

Clone into your Claude Code skills directory:

```bash
# Project-level (this repo only)
git clone https://github.com/<you>/paper-digest.git .claude/skills/paper-digest

# Or user-level (all projects)
git clone https://github.com/<you>/paper-digest.git ~/.claude/skills/paper-digest
```

Then in Claude Code, just ask it to digest a paper — the skill triggers on the keywords
in its description (`速读`, `digest this paper`, `reading notes`, …).

## What it will and won't do

- ✅ Grounds every result and quote in the retrieved text — no invented numbers.
- ✅ Leaves unknown fields as `—` rather than guessing.
- ✅ Asks before overwriting an existing library entry.
- ❌ Won't bypass paywalls or fabricate content it can't retrieve — it will ask you for the PDF instead.

## Structure

```
paper-digest/
├── SKILL.md                       # the skill definition (frontmatter + procedure)
├── references/
│   ├── digest_template.md         # the card structure
│   └── library_header.md          # scaffold for a new library file
└── examples/
    └── vaswani2017attention.md    # worked example
```

## License

[MIT](LICENSE)
