# Weekly slate job (runs Wednesday 7:00 PM CT, retry 9:00 PM; catch-up + audit Thursday 9:00 AM CT)

## CHRISTMAS WEEK OVERRIDE (applies only from Tue 2026-12-22 through Mon 2026-12-28)
The host built the NFL Week 16 "Picksmas" slate (Thu Dec 24 to Sun Dec 27, special Christmas rules) by hand and loaded it on the site directly.
If today's date (America/Chicago) is between 2026-12-22 and 2026-12-28 inclusive: do NOTHING. Do not build, edit, push, validate or audit any file (nfl.json, ncaa.json, nba.json or anything else), and do not run the section 5 audit. Reply only: "Christmas week: the host built this week's slate by hand, nothing done." Then stop.
From 2026-12-29 on, ignore this section completely and follow the normal rules below.

Goal: publish `nfl.json` (this weekend's NFL games: Saturday, if the NFL plays that Saturday, plus Sunday) to `main` of this repo. The Carns Pick'em server (carnspickem.com) reads them from raw.githubusercontent.com and loads them by itself when no week is live.

## NFL only (College and NBA are for special events)
The weekly job builds ONLY `nfl.json`. Do not build, edit or audit `ncaa.json` or `nba.json`, and do not treat an old `ncaa.json` as missing or out of date; that is expected.
Exception: if `SPECIAL.md` exists in this repo and lists a College or NBA event whose date falls in the coming week (e.g. `ncaa 2026-12-05 Conference championships`), also build that contest's file for that date, following the same rules. Leave `SPECIAL.md` alone; the host maintains it.

## 0. Skip rule (the job is idempotent)
The feed id is the game date: `nfl-YYYY-MM-DD` (the Sunday) and `ncaa-YYYY-MM-DD` (the Saturday).
For each contest, if the file already on `main` has that exact feed id, do NOTHING for that contest. If every file this week needs (normally just `nfl.json`) is current, stop. Never overwrite a file whose feed id is current, and never change an old id to re-load a week.
If there are no NFL games that Sunday (bye/offseason) or no college slate, skip that contest and say so.

## Web research rules (nobody is watching, so nothing can be approved)
These runs are unattended. A web page that needs permission just stalls for 5 minutes and then fails, so:
- Only WebFetch a URL that appeared in a WebSearch result in this session. Never type, guess or build a URL yourself (no editing ids, years or player slugs into a site's URL pattern), even on a site you used before.
- To reach a specific page (a stats table, a team injury report), WebSearch for it and fetch the link from the results.
- If a fetch asks for permission or fails, do not retry it. Use another search result, or the search summary itself, and note the gap in the report.
- Give every subagent (including the 2b verifier) these same rules in its prompt.

## 1. Slate format
Keep the structure of the existing `nfl.json` / `ncaa.json` (top level: `title`, `feed`, `games`, plus `lockAt` and, for NFL, `tbg`). Each game:
`{id, day, t, a, h, an, hn, hl, tot, pl, ps, pv, k:"ou"}` (the Sunday night game also gets `w: 2`, see below)
- `a`/`h` = ESPN-style team abbreviations (WSH not WAS), `an`/`hn` full names. `t` = kickoff in Central time, e.g. "12:00 CT".
- `hl` = spread from the HOME team's view (negative = home favored). `tot` = game total. Use the median of several books; re-check on the day.
- `day` groups games, e.g. "Saturday - NFL - Dec 19" and "Sunday - NFL - Dec 20" (list the Saturday games first). College: "Daytime" / "Primetime" style groups.
- One player prop per game: `pl` = "Name (TEAM)", `ps` = stat, `pv` = number. `k` is "ou".
- Allowed `ps` (graded automatically from ESPN box scores): Pass yds, Pass TDs, INT, Rush yds, Rush TDs, Receptions, Rec yds, Rec TDs. No score props, except the 3 FUN PROPS below.
- FUN PROPS (host's standing rule from 2026-12-11, every NFL week): exactly 3 games get a fun game prop instead of a player prop:
  1. the Sunday night game (the `w: 2` game),
  2. ONE game in the late-afternoon window (the 3:05 / 3:25 CT kickoffs; pick the most-watched matchup),
  3. ONE noon (12:00 CT) game (pick the most-watched matchup).
  All other games keep a normal player prop. Never two fun props in the same window, and use 3 DIFFERENT kinds of fun prop each week (do not repeat last week's three if you can see them in git history).
  A fun prop is about the game, not one player's stat line, and the host grades it by hand, so it must have a clear yes/no or number answer anyone can check in the box score / play-by-play after the game. Format, exactly like props the host has used:
  - Yes/no: `"k": "yn"`, `pl` = what it is about with both teams, `ps` = the question, `pv` = 1 (or 0.5 for a pure yes/no question). Examples:
    `"pl": "First score (HOU@PIT)", "ps": "Is it a TD? (No = FG or safety)", "pv": 0.5, "k": "yn"`
    `"pl": "2-pt conversions (DEN/PIT)", "ps": "made by either team", "pv": 1, "k": "yn"`
  - Over/under: `"k": "ou"`, half-point line. Example:
    `"pl": "Longest made FG (GB/LAR)", "ps": "by either team, yds", "pv": 49.5, "k": "ou"`
  Good fun props (close to 50/50 for that matchup; set the line from the two teams' season numbers): first score a TD?; longest made FG (o/u); longest TD of the game (o/u yds); total sacks by both teams (o/u); a 2-pt conversion attempted by either team?; any missed FG or extra point?; a 4th-down conversion by either team in the 1st half?; total punts by both teams (o/u); a defensive or special-teams TD? (only if the line makes it fair, i.e. a yes/no with `pv` 1 is fine only when both offenses are turnover-prone); first half total points o/u.
  Avoid: anything decided by officials' judgment or hard to find afterwards, anything near-certain or near-impossible (safety, overtime), coin toss, Gatorade color, anthem length or other non-game bets, anything about injuries, and anything naming a player who might not play.
  If a fun prop names a player, the section 2 player checks apply to him.
- NFL: every game on the SATURDAY and SUNDAY of that week (host rule 2026-12-15). Late in the season the NFL plays Saturday games (e.g. Week 15: SEA@PHI and CHI@BUF on Sat Dec 19): include every one of them, with a normal player prop, 1x weight. NEVER include the Thursday game(s), a Friday game, or the Monday game(s) as picked games (Monday night is still the `tbg` tiebreaker below). If there are no Saturday games, it is Sunday only as before. College: 25 games, must include every primetime game on TV.
- NFL Sunday night game (the last game of the Sunday slate, the ~7:20 CT kickoff; NOT a Saturday night game): add `"w": 2` so its picks count double. Only that one game gets `w`. College has no `w`.
- NFL tiebreaker = the Monday night game, as a top-level `tbg` object. It is NOT in `games`: no picks, no lines, no prop, worth no points; it only settles a tie for first. Example:
  `"tbg": {"a": "LAC", "h": "BAL", "an": "Los Angeles Chargers", "hn": "Baltimore Ravens", "day": "Monday - NFL - Nov 16", "t": "7:15 CT"}`
  Use ESPN-style abbreviations (the server matches it to ESPN for the live score). If there are two Monday games, use the one with the later kickoff. If there is no Monday game that week, leave out `tbg` and put `"tb": true` on the Sunday night game instead. Never use `tb` on a game when `tbg` is present.
- College: no `tbg`; the tiebreaker is the last game unless a game has `"tb": true`.
- Top level `lockAt`: the FIRST kickoff of the slate as an ISO time with the correct Central offset (CDT is -05:00 until Nov 1 2026, then CST -06:00; check the date). The server auto-locks picks at that moment. Example `"lockAt": "2026-11-08T12:00:00-06:00"`. Use the earliest `t` among the games; in a week with Saturday games that is the first SATURDAY kickoff (e.g. `"2026-12-19T16:00:00-06:00"`), so the whole sheet locks then.
- Title like "NFL Week 9 - Sunday Nov 8"; with Saturday games: "NFL Week 15 - Sat Dec 19 & Sun Dec 20". The feed id stays the Sunday date.

## 2. Player prop rules (strict, the host has been burned before)
- NEVER invent a player. Every prop player must be confirmed on that team's CURRENT roster and expected to play.
- Practice/injury reports do NOT list players on injured reserve, so absence from a report is not proof. Separately check IR, PUP, suspension and recent transactions for every prop player (team sites, NFL.com transactions, ESPN, beat reports).
- Do not pick anyone listed Out/Doubtful/Questionable, on IR, or recently traded/released. Prefer a clear starter (QB pass yds, lead RB rush yds, WR1 rec yds). If the starter is out, find who actually leads the position now.
- Check the starting QB and the injured-reserve list for BOTH teams, because a QB change moves the spread.
- Lines for props: use a posted book number if you can find one; otherwise estimate from recent averages and say so in the commit message.

## 2b. Independent verification (required before any push)
After drafting, spawn a separate verifier agent (Agent tool, general-purpose) that has NOT seen your research. Give it only the list of (player, team, opponent, stat, line), the 3 fun props (matchup, question, line; ask it whether each line is fair, close to 50/50, for that matchup and gradeable from the box score/play-by-play), each game's (home, spread, total), and the Monday night `tbg` matchup and kickoff, and ask it to search fresh and return, per item: on the team's active roster? on IR/PUP/suspended/inactive? injury designation this week? is he the starter at that position? For lines: the current spread/total from at least two books. For `tbg`: is that the (later) Monday night game, with the right teams and kickoff time? Replace any player it flags, and correct any line that is off by more than 1 point. If the verifier cannot be run, say so in the commit message and the report. Never skip this step to save time.

## 3. Check, then publish
1. `node validate.js nfl.json` and `node validate.js ncaa.json` must print OK. If a file cannot be made to pass, do not push that file.
2. Every prop player: confirm team and status once more right before writing.
3. Commit with a message listing, per game, the prop player and the status check you did, the 3 fun props and how each line was set, plus anything unverified. Push to `main`.
4. Verify the raw URL serves the new feed id: https://raw.githubusercontent.com/carnscole-pick/pickem/main/nfl.json

## 4. Report
Reply with what was published (list the 3 fun props, and remind the host they are graded by hand in the Host tab; use "Prop final" for first-score props), any lines or props that are estimates, and anything unverified.

## 5. Thursday audit (the Thursday 9:00 AM CT run, when the week's files are already current)
Do not edit the files or change a live week. Re-run the verifier from 2b on the files now on main, with the latest injury designations available (Wednesday/Thursday practice reports; final NFL designations come out Friday, so flag Questionable players as "watch"). Report any prop player now Out/Doubtful/IR/inactive or any line that moved by 2+ points, naming the game, so the host can swap it by hand in the Host tab before lock.
