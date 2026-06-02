---
name: paper-digest
description: "Turn a single research paper (PDF path, arXiv link, DOI, or URL) into a structured bilingual reading card — research question, method, key results, limitations, relevance, and quotable lines — then append it to a growing local literature library. Use when the user wants to read/summarize/digest a paper, take structured reading notes, build a literature database, or asks 速读, 论文速读, 读论文, 文献卡片, 精读笔记, 帮我看这篇论文, summarize this paper, digest this paper, reading notes."
metadata:
  version: "0.1.0"
  last_updated: "2026-06-02"
  status: active
  license: MIT
---

# Paper Digest — 论文速读卡

Turn one paper into a structured, reusable reading card and accumulate cards into a
local Markdown literature library. Complements writing/review skills by owning the
**read → distill → store** stage.

把一篇论文提炼成结构化「速读卡」，并累积成本地文献库。负责「读 → 提炼 → 沉淀」这一环。

## Quick Start

```
速读 ./papers/attention-is-all-you-need.pdf
Digest https://arxiv.org/abs/1706.03762
帮我看这篇论文：10.1038/nature14539
```

## Inputs accepted

| Type | Example | How to obtain text |
|------|---------|--------------------|
| Local PDF | `./papers/foo.pdf` | Read tool (PDF mode), page by page |
| arXiv | `https://arxiv.org/abs/1706.03762` | WebFetch the `/abs/` page for metadata + abstract |
| DOI | `10.1038/nature14539` | WebFetch `https://doi.org/<doi>` |
| Web URL | any article URL | WebFetch |

If the source cannot be retrieved (paywall, auth required), say so plainly and ask the
user to supply the PDF or paste the abstract — never fabricate content.

## Procedure

1. **Identify the source type** from the user's argument (PDF path / arXiv / DOI / URL).
2. **Retrieve the text**:
   - Local PDF → `Read` with `pages` (process in ≤20-page batches for long papers).
   - arXiv/DOI/URL → `WebFetch` with a prompt requesting title, authors, year, venue,
     abstract, and main contributions. Cross-host redirects: call WebFetch again on the
     returned URL.
3. **Detect language**: write the card in the paper's primary language, but always
   include a one-line Chinese gloss of the core contribution (双语核心句).
4. **Fill the card template** at `references/digest_template.md`. Leave a field as
   `—` (not a guess) when the source does not state it.
5. **Quote discipline**: every item under "Key results" and "Quotable lines" must be
   grounded in the retrieved text. No invented numbers. Page/section anchors where
   available.
6. **Relevance**: if the user has stated a research focus (this session or earlier),
   add a 2–3 sentence "Relevance to your work" note. Otherwise omit the section.
7. **Output the card**, then ask whether to append it to the library.

## Library

The literature library lives at `papers_library.md` in the user's working directory
(create it from `references/library_header.md` if absent).

- Append each new card under a `## ` heading: `## <CiteKey> — <Short Title>`.
- **CiteKey** = `<firstAuthorLastname><Year><firstTitleWord>`, lowercased
  (e.g. `vaswani2017attention`). If a key already exists, append `b`, `c`, … .
- Before appending, scan existing `## ` headings; if the same CiteKey is present,
  ask whether to overwrite or skip — do not duplicate silently.
- Keep an auto-updated index table at the top of the file (CiteKey | Title | Year | Tags).

## Output rules

- One card per paper. Concise — the card should fit on roughly one screen.
- Match the surrounding library's formatting when appending.
- Never invent authors, years, venues, DOIs, or results. Unknown → `—`.
- If asked to digest several papers, do them one at a time and update the index once
  at the end.

## Files

- `references/digest_template.md` — the card structure (fill this in).
- `references/library_header.md` — header + index scaffold for a new library file.
- `examples/vaswani2017attention.md` — a worked example card.
