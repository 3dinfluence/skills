# Rocket League naming rules — the constraints

Everything that legally/technically constrains a team name in Rocket League, by surface. Markers: 🟢 confirmed against a primary source read directly; 🟡 snippet/secondary/analysis. Dates are as of the Dec 27, 2026 research spike.

## 1. Club names & tags (the in-game "team" system)

Clubs are Rocket League's persistent team feature (Patch v1.50, Aug 29, 2018). When two full clubs face each other, a **Club Match** activates and the club name replaces "Blue Team"/"Orange Team" on the scoreboard and in goal announcements 🟢 ([Patch v1.50](https://www.rocketleague.com/news/patch-notes-v1-50-progression-update), wikitext via Fandom MediaWiki API; [Clubs: A Closer Look](https://www.rocketleague.com/news/clubs-a-closer-look)).

| Field | Limit | Notes |
|---|---|---|
| Club Name | **3–32 characters** | Not unique — any club may reuse a name 🟢 |
| Club Tag | **2–4 characters** | Shown before the username on banners/scoreboards, e.g. `[PSY] Devone`; not unique 🟢 |
| Rename cadence | **Once per week** (name & tag) | Club owner only 🟢 |
| Membership | Up to 20 members | 🟢 |

Corroborated three ways: official patch notes v1.50, the [Perfectly Nintendo update archive](https://www.perfectly-nintendo.com/rocket-league-software-updates-archives-launch-december-2018/) quoting them, and the official Clubs blog post 🟢.

**Verified clubs** (esports orgs, "friends of Rocket League", notable community members): their name and tag are unique *among verified clubs*; changing name or tag forfeits verification 🟢 (both official sources above).

## 2. Text filtering & the Code of Conduct

- Since Patch v1.50, a **real-time text filter** applies to: player names, club names & tags, and **tournament names and team names** 🟢 (v1.50 patch notes). Psyonix describes it as actively filtering "inappropriate Club Names and Tags during the creation phase" 🟢 ([Clubs: A Closer Look](https://www.rocketleague.com/news/clubs-a-closer-look)). The filter's wordlist is not public 🟢 (absence of source).
- The Code of Conduct has a dedicated report reason — **"Inappropriate Club Name"** — for club names/tags that are "threatening, harassing, racist, demeaning, or otherwise toxic" 🟢 ([Code of Conduct](https://rocketleague.fandom.com/wiki/Code_of_Conduct), wikitext via MediaWiki API).
- Consequences ladder includes **Club Bans** (cannot create/join clubs), chat bans, and account/game bans; enforcement aligns with Epic Games' Community Rules 🟢.
- **Impersonation** of players, streamers, celebrities, officials, or Psyonix/Epic staff is prohibited 🟢 (Code of Conduct).
- Community reality check: players routinely complain that edgy names slip the filter (e.g., r/RocketLeague threads on offensive tournament team names, 2021–2025) 🟡 fan commentary — the filter is imperfect, but "it got past the filter once" is not a safety argument for a generator.

## 3. Player display names (context, not team names)

- Epic display names: **3–16 characters**; may not contain vulgarity, hate speech, or offensive/derogatory terms 🟢 ([Epic Games help](https://www.epicgames.com/help/c-45487929/c-42947264/what-are-the-rules-for-creating-my-display-name-a14584514)). Rocket League uses the Epic display name 🟡 (corroborated by a name-generator site restating the 3–16 rule and by community answers).
- Relevant because club tags render next to player names (`[TAG] Name`) — a name generator that outputs tag + example rendering should respect both limits.

## 4. In-game custom tournaments

- Team names in (community-created) tournaments are covered by the same real-time text filter 🟢 (v1.50).
- **Character limits for tournament team names: not verified** — no official source found. Treat as unknown; keep outputs ≤ 32 chars to be safe inside club-name limits 🟡 (analysis). See Open questions.

## 5. RLCS / official esports rules (2026 Season Official Rules, §3.5)

Read in full from the [official rules PDF](https://us-west-2-epicgames.graphassets.com/cm84mjx3f0a0j08n79wol8l1l/cmh9d0nrw07at07obchd59ls4) 🟢:

- **3.5.1** — All team and individual player names "must only include Latin alphanumeric characters" and follow the Code of Conduct; Epic and Tournament Administrators may restrict or change any tag or screen name **for any reason**.
- **3.5.2** — Names may not include or make use of the terms "Rocket League", "Psyonix", or any other Epic-owned/licensed trademark, trade name, or logo.
- **3.5.3** — No impersonation of another team, player, streamer, celebrity, government official, Tournament Administrator, or Psyonix/Epic employee.
- **3.5.4** — Teams and players must keep the same name for the entire tournament.
- **3.5.5** — Administrators may prohibit/restrict any name, including third-party copyrighted material that suggests affiliation.
- **3.5.6** — Teams reaching Open GSL Stages/Majors/World Championship must supply a logo (.png plus .psd/.ai); otherwise a standard tournament logo is substituted.
- **3.5.7** — Names may not consist of sponsors or branding from prohibited categories; other sponsor mentions in team names need approval; Psyonix may prohibit or edit any team name.

**Interpretation note (🟡):** read literally, 3.5.1's "Latin alphanumeric characters" would exclude spaces and punctuation — yet real RLCS teams have spaces ("Team BDS", "Moist Esports", "Gen.G Mobil1 Racing" — the last with a period). The practical reading is *Latin-script letters and digits only* (i.e., no CJK/Cyrillic/emoji), with spaces tolerated. Flagged, not resolved; a pro-oriented generator should prefer plain Latin letters/digits/spaces and avoid symbols regardless.

## 6. Practical checklist for generated names

Synthesized from the above (analysis, not a cited rule):

1. Club name: 3–32 chars; tag: 2–4 chars (suggest both together, tag renders as `[TAG]`).
2. Latin letters/digits/spaces only; no emoji, no symbols beyond what a tag realistically allows (letters/digits — tags like `[PSY]` are alphanumeric in practice 🟡).
3. No profanity, slurs, sexual/violent references, gang references, or filter-evasion spellings — the Code of Conduct report path exists and club bans are real.
4. No "Rocket League"/"Psyonix"/Epic trademarks in the name (esports rule; sensible everywhere).
5. No impersonation of real teams/players/orgs.
6. Remember the weekly rename cooldown — a name people will live with.

## Open questions

| Item | Status |
|---|---|
| In-game tournament team-name character limits | Unverified — no official source found |
| Exact filter wordlist / behavior (leetspeak, spacing evasion) | Not public; community threads show gaps 🟡 |
| Whether RLCS 3.5.1 literally bans spaces | Unresolved interpretation (see §5 note) |
| Epic display-name change cooldown | Not researched (irrelevant to team names) |
| Current club-limit changes post-2018 | v1.50 limits (3–32 / 2–4) are the newest official statement found; no later patch note contradicts them as of Dec 2026 🟡 |