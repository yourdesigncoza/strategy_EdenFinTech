# Architecture Decision Records

## ADR-001: Naming Convention for Identity Replacement

**Date:** 2026-02-27
**Status:** Accepted

**Context:** Documentation originally attributed to "Kyler" (fictional persona). Needed to replace with real founder identity (John Montgomery) across 13 files, 337 occurrences.

**Decision:**
- **"John"** for personal/narrative context (e.g., "John looks at...", "John's track record")
- **"EdenFinTech"** for methodology/system context (e.g., "the EdenFinTech system", "Step 5 of the EdenFinTech system")

**Result:** ~320 occurrences → "John", ~17 occurrences → "EdenFinTech". Reads naturally — personal voice preserved while system references feel institutional.

---

## ADR-002: Bio Rewrite Source of Truth

**Date:** 2026-02-27
**Status:** Accepted

**Context:** Original bio contained fictional details (age 25, wife Ayisha, uncle story, Boeing call option anecdote, golf, quit-job narrative). Needed factual replacement.

**Decision:** Source bio facts from edenfintech.com website:
- Founder: John Montgomery
- Trader + AI developer, 10+ yrs markets, 22+ yrs programming
- Built system for own portfolio, shares with members
- Trades own capital alongside members

**Removed:** All fictional personal details. Kept investment philosophy quotes and methodology intact. Generalized early-loss narrative without specific anecdotes.

---

## ADR-003: Git Repository Structure

**Date:** 2026-02-27
**Status:** Accepted

**Context:** Project had no version control.

**Decision:** Initialized git repo with `main` branch, remote at `git@github.com:yourdesigncoza/strategy_EdenFinTech.git`. All 13 documentation files committed as initial commit.
