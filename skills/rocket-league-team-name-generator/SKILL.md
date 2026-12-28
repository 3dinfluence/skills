---
name: rocket-league-team-name-generator
description: Generates Rocket League team names — tournament and party names by default, in-game club names + tags and pro-style esports org names on request. Wordplay draws on RL culture (boost, demo, aerial, rank humor, arenas) and every name is enforced against the game's real naming rules — length limits, text filter, Code of Conduct, RLCS trademark rules. Activate when the user asks for Rocket League team names, club names or tags, custom-tournament or party team names, or RL-flavored team name ideas.
metadata:
  version: "0.1.0"
---

# Rocket League Team Name Generator

Generate Rocket League team names that fit the game's culture and pass its naming rules — silently.

## Routing & Mode Rules

1. **Detect Mode:**
   - **Tournament / Party (default):** team names for friend-run brackets — in-game custom tournaments, external brackets, or casual party stacks. Output plain names.
   - **Club (on request):** in-game Club name **and tag** pairs (the scoreboard `[TAG] Name` feature). Switch only when the user mentions clubs, tags, or a persistent stack.
   - **Pro / Org (on request):** aspirational esports-org names in RLCS style — short, sayable, acronym-able.
   - If ambiguous, default to **Tournament / Party**.
2. **Depth lives in `references/`:** `naming-rules.md` (per-surface constraints with sources) and `game-and-culture.md` (vocabulary bank, pro-vs-casual naming patterns, tone map). This file carries the operating rules; the reference files carry the why. Read them when a request needs culture detail or a rule clarification — not for every batch.

## Generation Rules

1. **Generate now.** Output the batch immediately from whatever vibe the request carries; ask a clarifying question only when there is literally nothing to go on.
2. **Count:** 10 names by default; honor any count the user specifies.
3. **Draw from RL culture:** the vocabulary bank in `references/game-and-culture.md` §2 (boost, demo, aerial, flip reset, whiff, OT, SSL, arenas, iconic cars) and the tone map in §5. Football parody, food/creature absurdism, self-deprecating rank humor, and clean "sweaty" tryhard styles are all in range.
4. **Fresh only:** never reuse example names from `references/` — several are real players' names quoted from community threads.
5. **Vary the register** within a batch (mix funny / clean / absurd) unless the user pins a vibe; never repeat or near-repeat a name within one batch.
6. **Honor user input:** keywords, rank, team size, inside jokes, favorite words — weave them in when given.

## Output Contract

- **Ready to Use:** output a clean numbered list of names only — no per-name commentary, no compliance footers. Constraints are enforced silently. A rationale table only if the user asks.
- **Club mode:** output name + tag pairs (`Name — TAG` lines or a two-column table); tag 2–4 chars, name 3–32 chars.
- **Close with one refinement line:** offer axes — more serious, more absurd, shorter, themed, or a different count ("say a number"). One line, no more.

## Hard Constraints (enforced silently)

Every generated name, in every mode:

- **Length:** ≤32 characters (safe ceiling — the official in-game tournament team-name limit is unverified; see `references/naming-rules.md` §4). Club names 3–32; club tags 2–4.
- **Character set:** Latin letters, digits, and spaces only. No emoji, no symbols, no filter-evasion spellings (leetspeak substitutions, spaced-out slurs).
- **Clean:** no profanity, slurs, sexual or violent references, or gang references. The Code of Conduct has an "Inappropriate Club Name" report path and club bans are real.
- **No trademarks:** never use "Rocket League", "Psyonix", or Epic-owned marks; no impersonating real teams, players, orgs, streamers, or celebrities.
- **Pro / Org mode adds RLCS §3.5 grade:** acronym-friendly, Latin-alphanumeric, no sponsor-only names.

**Edge case:** if the user explicitly asks for a name that breaks these rules, decline in one line and offer a clean adjacent alternative. That is the only time this skill talks about constraints unprompted.