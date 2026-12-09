# Design brief: final

**Status:** the look is approved: option 6 ("Recommended") with the round
badge, in light and dark. Home and Stats are fully designed for phone, and
Home for desktop. Every other page is built from the same parts, as described
below. When a page isn't mocked up, follow these notes and the existing parts
rather than inventing new styles.

## What to look at
| File | Shows |
|---|---|
| `docs/mockups/home-mobile-light.html` / `-dark` | Phone Home, 390 px |
| `docs/mockups/stats-mobile-light.html` / `-dark` | Phone Stats, 390 px, one player row open |
| `docs/mockups/home-desktop-light.html` / `-dark` | Desktop Home, 1440 px |
| `docs/mockups/screens/*.png` | Screenshots of all of the above |
| `brand/BRAND.md` | Logo use, colours, type |
| `brand/css/brand.css` | All colour variables, light and dark |

The mockup HTML is for reference only: inline styles and sample numbers. Rebuild
it as clean templates and CSS classes; don't copy it as is.

## Global layout
- **Widths:** content max 1200 px, 16 px side padding on phones, 32 px from 900 px up.
- **Breakpoint:** one column below 900 px. From 900 px, Home uses a main column
  (about 2/3) and a side column (about 1/3), as in the desktop mockup.
- **Radius:** 10 px for cards, 12 px for large panels. Borders are 1 px `--mb-line`.
- **Type scale:** page title is Barlow Condensed 700, 30 px on phone and 34 px on
  desktop, uppercase. Section titles are 24 px and 28 px. Body text is Barlow
  15–17 px. Big stat numbers are Barlow Condensed 700, 40–56 px.

### Header (every page)
- Background is the `--mb-sky` gradient, with the Sleeping Giant scene
  (`brand/scenes/giant-sunrise.svg` light, `giant-moonset.svg` dark) at the
  bottom edge.
- On phone: badge (58 px), "MASTERS BASKETBALL", a red rule with "THUNDER BAY ·
  season", the sun/moon button, then the nav row underneath.
- On desktop: everything sits on one row, with a bigger badge (84 px) and the
  scene stretched full width. See the desktop mockup.
- **Nav:** Home · Schedule · Stats · Teams · Archive. The active tab has a 3 px
  coral underline. There's no hamburger menu; on phone the nav row wraps if it
  has to.
- The sun/moon button is a real `<button>` with an `aria-label` and a 44 px
  target. It flips `data-theme` and saves the choice.

### Footer (every page)
The Giant silhouette in `--mb-footer` colour, then the footer band: wordmark B
(`masters-wordmark-type-dark.svg`), links (Teams, Past seasons, Score sheets,
League rules, and Contact the league once `contact_url` is set) and "Masters
Basketball League · Thunder Bay, Ontario".

### Components (all in the mockups)
- **Result card:** both teams with colour chips and scores, with the winner in
  bold. Below a divider: "Top: [player] [pts]" and a "Box score ›" link.
- **Next game panel:** `--mb-panel` background, date, gym, and one row per game
  with its time, plus a bye line.
- **Standings table:** rank, team colour chip and name, then PTS (bold: what
  the table is ranked by), W, L, T, QW, PCT, PF, PA, DIFF, all on every screen
  size, with a one-line note under it on how points work. On phones the table scrolls sideways
  inside its card and the team column stays fixed. There is no separate
  standings page: Home always shows the full table, with every team and no
  link to another page.
- **Leader card:** small uppercase label, big number in `--mb-accent`, player,
  team. The PPG card has a `--mb-hot` top edge; the FT% card has `--mb-accent`.
- **Ranked player row:** rank, name, a line with team · pts · GP, the number,
  and a chevron. Tapping opens the expanded row (FTM-FTA, FT%, season high,
  points-by-game-day bars with the latest game in `--mb-hot`, and a "Full
  player page" link).
- **Segmented control:** PPG / Points / FT % on the Stats page.
- **Team filter chips:** All plus one per team, with colour dots.

## Pages
Built from the parts above, in this order.

1. **Home** (`/`): as mocked up, phone and desktop.
2. **Stats** (`/stats/`): as mocked up. Add a full sortable table view behind
   "See all as a table", with columns GP, PTS, PPG, FTM, FTA, FT%, a sticky
   name column, and sort by any column. The team chips filter both views.
   Rank 1 is the card and the list starts at rank 2 ("Showing 7 of 50" counts
   the card). The FT % view only ranks players with the minimum attempts and
   says so; the PPG view likewise only ranks players with enough games when
   the season sets `ppg_min_games` (a note under the controls says so, and a
   player page shows "Not ranked yet · Ranked after 3 games"). Without JavaScript: the card, the list (each player links to their
   page) and the full table. Desktop isn't mocked: the same single column,
   left-aligned, 760 px wide. Ends with a short "How stats are counted".
3. **Schedule** (`/schedule/`): weeks newest first, with a sticky week heading
   ("Week 8 · Thu Dec 3"). Played games use result cards; upcoming games use
   rows like the next-game panel's (teams, time; there are no courts). Byes are listed under
   the week. The next game day is highlighted.
4. **Teams** (`/teams/`): five team cards, each with a colour chip, name, W-L
   and rank. **Team page** (`/teams/<id>/`): team name with a colour bar,
   record, rank, then the roster as ranked player rows (PPG, with FT% in the
   sub-line), then that team's games as result cards and upcoming rows.
5. **Player page** (`/players/<id>/`): name, team, a big PPG number with GP,
   PTS, FTM-FTA and FT% beside it, the points-by-game bars, and a game log table
   (date, opponent, PTS, FTM-FTA) linking to box scores.
6. **Box score** (`/games/<game_id>/`): a header with the final score (result
   card, but larger), then one table per team: player, PTS, FTM, FTA, with a
   team totals row. Add a "Score sheet photo" link if the photo exists.
7. **Archive** (`/archive/`): list of seasons. Each **season page**
   (`/archive/<season>/`) shows final standings, playoff results and the season
   leaders (PPG and FT%), using the same components.
8. **404:** the header, "Page not found", and a link home.

## Behaviour
- While `sample_data: true` in `_config.yml`, every page reads the sample season
  and shows a slim banner under the header: "Preview with sample data. Real
  results start after the first game day." On the hidden preview copy at
  `/preview/` (`preview_site`) the banner reads "Preview with sample data.
  Made-up numbers, for trying out changes." with a "Go to the live site" link
  (44 px tap area).
- The current season is the default everywhere. A season switcher only lives in
  the Archive.
- All dates in Eastern time, written "Thu Dec 10", with times like "7:00 PM".
- Sorting and expanding rows are progressive enhancements: with JS off, the
  ranked list is just a list, and each player links to their player page.

## Open questions (use placeholders until answered)
The live list is [`docs/open-questions.md`](open-questions.md). Of the ones
first listed here, the domain and GitHub organization, the gym (St. Pat's, no
courts), the team names and colours, the playoff format and the score sheet
layout (MBL-SS6) are answered; the tiebreakers are still open.

## Decisions made while building the remaining pages (step 4)
The brief didn't cover these. They are in the code now; change any of them here
and in the templates together.

**Schedule**
- Upcoming game days come first, soonest first, with the next game day
  highlighted (its games in the blue next-game panel). Results follow, newest
  week first. One newest-first list would have put next March at the top. A
  week that is only partly played sits under Upcoming and shows both kinds of
  game.
- Week headings are sticky inside their own week. The gym is shown once in each
  week heading; there is no court column. Playoff weeks read "Playoffs".

**Box score**
- The header is the result card, larger and not a link; team names, player
  names and top scorers in it link. Top scorers (ties included) get a "Top"
  badge and a tinted row. Every table has a team totals row. Names link only
  for the season the site is showing.
- "Score sheet photo" shows only when `score_sheet_links: true` in
  `_config.yml` and the photo exists. It is off.

**Player page**
- The big card is points per game with the player's rank ("No. 3 of 50
  players"); beside or below it are GP, PTS, FTM-FTA and FT%. The bars are
  regular-season games only. The game log is newest first, includes playoff
  games (badged "Playoff") and shows the result under the opponent's name.
- Subs are marked with a "Sub" badge on their page, in team rosters and in box
  scores.
- A player with no games shows "No games played yet".

**Teams**
- Team cards show the colour as a top bar, the W-L record and the rank, or "No
  games yet". The team page header has the colour as a bar on the left.
- The roster lists everyone on the team in `players.yml`: players with games
  as ranked rows (PPG, with FT% in the sub-line, ranked in order within the
  team), the rest below as "No games yet". Results are result cards, newest
  first; upcoming games are rows with their dates.
- Team names in the Home standings link to team pages. Result cards stay
  whole-card links to the box score, so the names inside them aren't links.

**Archive**
- The Archive lists the season being shown (badged "Current") and every past
  season, newest first, each with who tops the standings. With only the
  current season it says past seasons will appear once a season has finished.
- A season page shows "Standings so far" (current) or "Final standings"
  (past), the playoff games as result cards (no round names or champion, as
  the playoff format isn't decided), and the PPG and FT% leaders.
- Past seasons have box scores (their playoff cards link to them) but no
  player or team pages, so their names don't link.

**Other**
- 404: header, "Page not found" and a "Back to Home" button.
- New reusable parts: badge, button, surface card, tap link (a name that is also
  a 44 px target), game row, week heading, team card, season card, large result
  card.
- A link check (html-proofer) runs after the site is built and fails the
  deploy on a broken link, image, script or anchor. External links aren't
  checked.

## Changes from the full-site QA (step 5)

See `docs/qa/report.md` for the full list. None of these change the approved look:
- A "Skip to content" link is the first thing a keyboard user reaches. It stays
  off screen until it has focus, then shows over the header's top-left corner.
- The page is a column with the footer at the bottom of the window. On a short
  page (an empty schedule, the 404) the footer no longer stops halfway up with
  page background below it.
- Every page has its own `<title>` and meta description. Box score titles
  include the date, because the same two teams meet more than once a season.
  Share tags (Open Graph and Twitter) use the page's description and the
  social card.

## Changes for the real 2026-27 season

- Games are Saturday mornings, so "game night" is now "game day" everywhere
  ("Next game day", "Points by game day"). The mockups still say "night";
  that's the only difference.
- The league has no home team (one gym, "A vs B" on the printed schedule), so
  the player game log always says "vs", never "at".
- Cancelled games (`status: cancelled` in `schedule.csv`) reuse the game row
  and the existing `.badge`: muted names and a "Cancelled" badge where the time
  would be. A game day that is cancelled outright is headed by its date and the
  badge, with no week number and no bye line, and sits under Results.
- Team calendars: an "Add to your calendar" section on each team page and at
  the end of the Schedule page.
  - **Team page:** a **Calendar** pill beside the team name (icon only, in a
    44 px circle, under 480 px wide) jumps to the section. The section is a
    blue panel like Next game day: a one-line promise ("updates by itself"),
    two white buttons (**Apple Calendar**: webcal://, also works in Outlook;
    **Google Calendar**: Google's add-by-URL screen), how-to lines per device,
    and a small "download the file" link (a one-time copy).
  - **Schedule page:** the same panel without buttons, then a game row per
    team plus "Every game" with **Apple**, **Google** and **Download** links
    (under the name on phones).
- Playoff games whose teams aren't decided show as printed: the round in bold,
  then the placeholders ("**Semifinal (G42)** · 2nd vs 3rd"), in the same game
  row and next-game panel. Playoff weeks are headed "Playoffs · Sat Apr 24".
- Score sheets on the Schedule page (reusable include `score-sheet-links.html`):
  - Each game day still to play gets **Score sheet (PDF)** (the league's paper
    sheet, MBL-PS1, Letter) and a muted **Other layouts** disclosure (a
    `<details>`, so it works without JavaScript) with the MBL-SS6 sheet:
    landscape Legal, Letter and Tabloid, and portrait Letter and Legal.
    Both are `link-more` text links with 44 px tap areas. A link is only drawn
    when its PDF was generated, so past days and TBD playoff games get none.
  - A **Score sheets** section at the bottom lists the four blank layouts,
    with one line: print double-sided, page 2 has the instructions and the overflow.

## League rules, footer links and technical fouls

- **Footer:** Teams · Past seasons · **Score sheets** (to the blank sheets on
  the Schedule page) · **League rules** · Contact (when set). The links wrap on
  phones; each is a 44 px target.
- **League rules page** (`/rules/`): Markdown in `rules/index.md`, drawn by the
  reusable `text` layout. "Last updated …" (or "Draft" while `updated` is
  blank), then an "On this page" contents card (`.rules-toc`: the two
  documents, each with its numbered rules, two columns from 600 px, 44 px
  targets on touch), then the text in a readable column (`.prose`, 68
  characters wide). The page has two `#` headings, League Rules and Player
  Code of Conduct, styled like the page title (`heading_in_content: true`
  leaves out the layout's own title); `##` rules use the section-title style.
  Each document ends with "Back to the contents". It's in the footer only,
  not the header nav.
- **Technical fouls:**
  - **Player page:** a fifth tile, **Techs**. It's one row of five on phones,
    and beside the points card on desktop. A line under the tiles appears when
    some came in the playoffs. Games with one get a red **Tech** badge (or "2
    techs") in the game log.
  - **Stats page:** a **Technical fouls** list at the very bottom, reusing the
    rank row. It shows number, name, team and games, with the count on the
    right, and "No technical fouls yet." when there are none.
  - **Personal fouls** are recorded but shown nowhere.

## Jersey numbers

- Wherever a player is named, a known jersey number comes first: "#23 Dave M."
  (reusable include `player-name.html`; `stats.js` draws the No. 1 card the
  same way). The `#23` is a `.player-num` span in the muted text colour, with
  tabular figures, so the name stays the stronger of the two. On the blue
  panels it uses the panel's muted colour. A player without a number shows
  just the name.
- Places: result cards ("Top:"), leader cards, the Stats ranked list, No. 1
  card, FT card and table, rank rows (team rosters, technical fouls), box
  scores and the player page heading. Captions, page titles and alt-style
  text keep the plain name.
- Score sheet links on the Schedule page lead with **the league's paper sheet**
  (MBL-PS1); MBL-SS6 (landscape Legal first) is under Other layouts.

## Quarters and standings points

- Standings are by points: PTS is the first number column, in bold; QW
  (quarters won) follows L; GB is gone. A note under the table: "PTS: 1 for
  each quarter won (QW) and 3 for a win, so up to 7 a game."
- **Teams page:** each team card reads "6-1 · 37 pts" (the points smaller, in
  the text colour). **Team page:** four tiles: Record, PTS, Rank, DIFF.
- **Box score:** a "Score by quarter" table (reusable include
  `line-score.html`) between the result card and the box scores: team, Q1-Q4,
  OT when played, Final and PTS (regular season only). The higher score in
  each quarter is bold, with "won the quarter" for screen readers.
- **Flagrant fouls:** not on the Stats page or the player pages (the league's
  decision, October 2026): they have their own page,
  `/flagrant/` (`flagrant/index.html`), which nothing links to. It has a "By
  player" ranked list (rank rows, as Technical fouls on Stats) and "Every
  flagrant foul": a table of game (date, linking to the box score, and
  opponent), player and team, quarter, and the note from the score sheet,
  newest first.

## Score sheet entry page (`/enter/`)

A tool, not a reading page: unlisted (no nav entry; `noindex` like every page)
and the one page that needs JavaScript (it says so without it). Designed for a
laptop, usable on a phone.

- **Width:** the wide tool wrapper (`.wrap--tool`, 1400 px), not the 760 px
  text column. From 1100 px the sheet takes the left column and a 380 px side
  column holds Photo, Checks and Save, sticky and scrolling on its own. Below
  that, Photo (sticky at the top while open) and Checks come before the sheet,
  and Save after it.
- **The sheet echoes the printed form:** game details, then each team's
  roster under a navy bar ("HOME · Westfort"): #, Here, player, the free-throw
  circles in groups of five, five foul boxes and the two red T boxes; the
  score boxes (from the spec's `score_boxes`) and the quarter lines under it;
  Notes; then the running score in the paper's columns (scorer #, PTS, scorer
  #), with the paper layout picked from the spec's layouts. Every count comes
  from `sheet-spec.json`. The roster scrolls sideways in its own box on a
  phone, with the # column fixed.
- **Box size:** `--box` is 30 px with a mouse and 44 px for touch
  (`pointer: coarse`), so the sheet stays compact on a laptop and meets the
  44 px target on a phone.
- **Marks:** filled circle = made, slashed circle = missed, slashed box = foul
  or T, ✓ = Here, as on paper (all in `--mb-text`; T boxes in `--mb-hot`).
- **Problems on their boxes,** in both themes: errors get a 3 px `--mb-hot`
  ring and a red tint; boxes flagged for review a 3 px `--mb-accent` ring and a
  blue tint; warnings a dashed `--mb-text` outline. Each message is listed
  under its row or section (Error / Check / Warning label, the box's name in
  bold), shows beside a running-score or score box while it's focused, and is
  in the Checks panel, where tapping it jumps to the box.
- **Checks panel:** counts (errors, flags to check, warnings), then Errors,
  To check against the paper (each with Mark as checked), Warnings, and
  "Points from the sheet": a table per team (player, PTS, FTM, FTA, team row)
  with the running score's last total and the Final box under it.
- **Save:** Checked by, then Save as final (disabled, with the reason, while
  anything blocks it) and Save anyway as a draft (always). The save dialog has
  the file path, numbered steps, Save to GitHub / Download .yml / Copy, and the
  file itself behind "Show the file".

## Ties and forfeits (league rules 4 and 24)

- **Ties:** the standings have a **T** column after L, and the note under them
  ends "Overtime and ties (T) give none." Records read "5-2-1" once a team has
  a tie (team cards, the team page's Record tile, season cards). A tied game's
  result card bolds neither team and shows a "Tie" badge before "Top:". A
  player's game log shows "T 58–58".
- **Forfeits:** the result card shows the 4-0 score, the winner in bold, and
  "Forfeit by <team>" in place of the top scorer. The box score keeps the
  score by quarter (1-0 each) and replaces the two player tables with one
  line: who forfeited, how it's recorded, and that no player stats count. On
  the entry page, a **Forfeit** button in the bar swaps the sheet for a
  "team that forfeited" choice (and back).

## Sponsors

The league's sponsor, Boston Pizza (`_data/sponsors.yml`, logo in
`assets/img/sponsors/`), shows in two places:

- **Header, every page:** the logo of the sponsor with `header: true`. On
  phones it sits between the title and the theme button (38 px; the club badge
  shrinks to 48 px and the gaps tighten so "Masters Basketball" and the season
  line stay on one line from 390 px; at 360 px they wrap). From 900 px it sits
  just right of the title (64 px), the nav and theme button at the right; from
  900 to 1119 px the nav takes a second row so nothing wraps on its own.
- **Home page, last section:** **Sponsors**, a card per sponsor (logo and the
  league's thanks, `sponsor-card.html`), across both columns on desktop.

Logos aren't links (the league's decision). The logo is the sponsor's own
artwork, so its colours aren't `--mb-*` variables; it reads on the blue header
and in both themes.

### News

`news` in `_config.yml` is one short sentence from the league (e.g. "The games
on December 12 are cancelled."). When it is set, the home page opens with a
**News** card (`news-card.html`: a small label and the sentence, in the Next
game day panel's colours and the sentence in its date's type, so it stands out): first on phones, at the top of the left column on desktop,
as wide as the Standings card. Blank (`""`) shows nothing.

