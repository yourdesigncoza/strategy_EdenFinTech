# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Investment education documentation for EdenFinTech's deep value turnaround investing system. 13 markdown files in a numbered sequence (00-11) plus a portfolio tracking document. No build system, no code — pure markdown content.

**Repo:** `git@github.com:yourdesigncoza/strategy_EdenFinTech.git` (branch: `main`)

## Structure

```
edenfintech-system/     # 12 numbered docs (00-11), sequential pedagogical flow
docs/project_notes/     # ADRs (decisions.md) and work log (issues.md)
edenfintech-portfolio-replication.md  # Live portfolio: holdings, targets, entry/exit log
```

## Naming Convention

- **"John"** — personal/narrative context (e.g., "John looks at...", "John's track record")
- **"EdenFinTech"** — methodology/system context (e.g., "the EdenFinTech system", "EdenFinTech's approach")

Never use "Kyler" — that was a previous fictional persona, fully replaced.

## Content Rules

- Audience is general public, not finance professionals. Explain terms simply (target: 12-year-old comprehension). Every technical term links to `09-GLOSSARY.md`.
- Use real-world analogies to explain abstract concepts (house fire = turnaround, restaurant = business value).
- `> **Key Idea:**` blockquotes mark critical concepts — preserve these, don't add frivolously.
- Cross-document links use relative paths: `[Link Text](filename.md)`.
- The numbered sequence (00→11) is a deliberate learning path. New documents should slot into this flow or be standalone.

## Portfolio Document

`edenfintech-portfolio-replication.md` contains live portfolio data (2,600+ lines of tables). When updating:
- Preserve table formatting exactly
- Entry/exit log entries include dates, prices, and thesis
- Performance figures must match source data from edenfintech.com

## Project Notes

- `docs/project_notes/decisions.md` — ADRs for significant content decisions
- `docs/project_notes/issues.md` — completed work log
- Log major content changes in both files
