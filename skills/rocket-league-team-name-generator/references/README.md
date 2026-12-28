# Rocket League Team Name References: index & shared context

Evidence base for the `rocket-league-team-name-generator` skill: a research spike (Dec 27, 2026) covering the game, the culture around team names, and the rules that constrain them. Two topic files; every claim carries a citation and a verification marker.

## The files

| File | What's in it |
|---|---|
| [naming-rules.md](naming-rules.md) | The hard constraints: player display names, club names/tags, in-game tournament names, RLCS esports naming rules (§3.5), Code of Conduct / text-filter enforcement |
| [game-and-culture.md](game-and-culture.md) | The game in brief (incl. the full extra-modes tiers), rank/mode vocabulary, pro-team naming patterns, casual & club naming culture, the word bank a generator can draw from |

## Verification markers

Per-claim, not per-file (same convention as the `dcc-character-voices` skill):

- 🟢 = **confirmed** against a primary or near-primary source read directly (official patch notes, official rules PDF, official site, Wikipedia, MediaWiki-API wikitext).
- 🟡 = **partially confirmed**: search-snippet only, single source, fan commentary, or analysis/synthesis rather than a cited fact.

## Source discipline (learned the hard way, mostly)

1. **Reddit is unfetchable** (403 through the relay, consistent with the DCC skill's finding). Reddit material here comes from search-result snippets only and is marked 🟡 fan commentary, never treated as authoritative.
2. **The Rocket League Fandom wiki works via the MediaWiki API** (`rocketleague.fandom.com/api.php?action=parse&pageid=…&prop=wikitext`), same technique as the DCC skill; the plain HTML route 404s/Cloudflare-challenges. Patch v1.50 and Code of Conduct wikitext were pulled this way; these are the load-bearing rule sources.
3. **Liquipedia is 403** through the relay. Pro-team names came from search snippets (Liquipedia pages surfaced as results) plus the official RLCS rules PDF; the team list is therefore 🟡-grade even where the underlying fact is solid.
4. **The RLCS 2026 Official Rules PDF** (epicgames graphassets URL) is the primary esports-rules source; §3.5 was read in full via paginated fetch.
5. **Nothing uncited is a rule.** Where a limit couldn't be verified (e.g., in-game tournament team-name length), it's listed under Open questions in [naming-rules.md](naming-rules.md) rather than guessed.

## Source index (shared)

- Wikipedia. Rocket League (game overview, modes, ranks, F2P, RLCS): https://en.wikipedia.org/wiki/Rocket_League
- Rocket League official. "Clubs: A Closer Look" (Aug 23, 2018; club creation, name/tag, filtering, verification): https://www.rocketleague.com/news/clubs-a-closer-look
- Rocket League official. Patch Notes v1.50 (Progression Update; club name 3-32 chars, tag 2-4 chars, weekly rename, real-time text filter scope): https://www.rocketleague.com/news/patch-notes-v1-50-progression-update · full wikitext via Fandom MediaWiki API (pageid 10252)
- Rocket League Fandom. Code of Conduct (wikitext via MediaWiki API, pageid 17297): https://rocketleague.fandom.com/wiki/Code_of_Conduct · official text: https://www.rocketleague.com/news/rocket-league-code-of-conduct/
- Rocket League Fandom. game modes (wikitext via MediaWiki API, incl. official Psyonix synopses): Heatseeker (debut Apr 16, 2020): https://rocketleague.fandom.com/wiki/Heatseeker · Spike Rush (Radical Summer 2019): https://rocketleague.fandom.com/wiki/Spike_Rush · Limited Time Mode (full LTM roster): https://rocketleague.fandom.com/wiki/Limited_Time_Mode · Arcade Playlist (weekly rotation): https://rocketleague.fandom.com/wiki/Arcade_Playlist
- Rocket League official. Patch Notes v2.34 (Arcade playlists added, Dec 5, 2023; snippet): https://www.rocketleague.com/news/patch-notes-v2-34
- Notebook Check. RL 10th-anniversary event rotating modes (Jul 2025; snippet): https://www.notebookcheck.net/Rocket-League-celebrates-10th-anniversary-with-in-game-event-returning-modes-and-vinyl-drops.1056952.0.html
- Epic Games. display name rules ("3 and 16 characters", content restrictions): https://www.epicgames.com/help/c-45487929/c-42947264/what-are-the-rules-for-creating-my-display-name-a14584514
- Epic Games. Community Rules: https://legal.epicgames.com/epicgames/community-rules
- RLCS 2026 Season Official Rules PDF. §3.5 Player and Team Names (3.5.1-3.5.7), read in full: https://us-west-2-epicgames.graphassets.com/cm84mjx3f0a0j08n79wol8l1l/cmh9d0nrw07at07obchd59ls4
- Esports Earnings. top RL teams by earnings: https://www.esportsearnings.com/games/409-rocket-league/top-teams
- Perfectly Nintendo. RL software-update archive (corroborates club name/tag limits from official patch notes): https://www.perfectly-nintendo.com/rocket-league-software-updates-archives-launch-december-2018/
- Reddit (snippets only, 🟡): r/RocketLeagueEsports "Can we talk about RLCS team names?" · r/RocketLeague "Funniest name or memorable names?", "What is the funniest name you've seen in Rocket League?", "Rocket League Team Names Ideas Please!", "2 Years of Rocket League Club Names for Your Consideration", "Tournament Names, Names in General", "Offensive team names are apparently allowed"
- Liquipedia (403; surfaced via snippets): RLCS pages, rankings, team lists
- Rank explainers (corroborate rank ladder): https://rocketleague.blast.tv/news/rocket-league-ranks-explained · https://esportsinsider.com/rocket-league-ranks · https://boostingmarket.com/blogs/rocket-league-ranks-explained/