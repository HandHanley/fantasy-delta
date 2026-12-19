# PRE-REGISTRATION — Crowd Values From The Vote Page

**Written:** 11 November 2026. **Status: LOCKED** by the commit that adds this document with `study/crowd_values.py`,
its two frozen data files and the simulation results, before any vote has been read for this purpose.

**Steve's calls, 11 Nov:**

- "yes I agree with you on 1, let's do it for order only": the crowd sets the order, and DELTA's history sets the
  price of each spot.
- "I think the 20% cap sounds right."
- Gimme check yes; no speed penalty ("The chooser is set up for quick picking").
- 30 votes before a player gets a value.
- "keep the trade calc as it currently is for a while until we can import the whole new system over."

---

## Plain-English Summary (For Steve)

**What the votes decide.** The order: who the crowd would rather have, and where it's a coin flip.

**What they don't decide.** How much each spot in line is worth. That comes from DELTA's own value curve, which is
built from history and frozen today: the 1st spot is 10,000, the 10th about 7,900, the 50th 3,420 and the 150th 820.
If the crowd puts Bowers 8th, he gets the 8th spot's price. No market numbers are used anywhere.

**When it's usable.** A player needs 30 real votes. The board is called "steady" once two random halves of the voters
produce boards that agree at 0.85 or better. That's a progress marker only: the Trade Calc doesn't change.

## 1. The Data

- **Source:** `vote_picks` in Supabase, exported as a CSV from the Table Editor. The columns are the ones in
  `supabase/vote-picks.sql`.
- **The board:** `study/data/crowd-board-2026-11-10.json`, the 159 items exactly as `vote/index.html` serves them. That
  is DELTA Value's top 150 (12-team superflex, full PPR, 10 Nov) plus nine 2027 pick tiers, each with the slot the page
  pairs by.
- **Skips** (an empty pick) are counted and reported, never used in the fit.
- **Votes for players not on the board** are left out. A future board gets a new `board` value and its own run.

## 2. Weights

1. **Gimme check.** A device that has seen at least 3 gimme pairs and missed more than 1 in 3 has all its votes count
   half. A miss is picking the side with the worse page slot.
2. **No speed penalty.** The time per pick is stored but never used.
3. **Owner cap.** For each player, the weight of owner-tagged votes involving him is scaled down, if needed, to at most
   20% of all the weight on that player. A vote between two players takes the smaller of their two scale factors.
4. **Everything else counts 1.**

## 3. The Fit And The Board

- **Strengths:** a weighted Bradley-Terry fit, which finds the strengths that best explain every pick at once.
  - Each item also plays one pretend win and one pretend loss against an average item, so a player who has won every
    vote so far doesn't run off to infinity.
  - It's solved with the standard iterative method until it stops changing.
- **Who gets a value:** an item with at least **30** real (non-skip) votes, of any tag.
- **Order:** qualifying items sorted by strength.
- **Price:** the k-th qualifying item gets the k-th entry of `study/data/crowd-price-list-2026-11-10.json`.
  - That list is DELTA's new value for its 372 site players (2026 week 9, full PPR, 12-team superflex, Contract
    Security on), sorted, with the top at 10,000.
  - Only the prices are used; no player's own value is.
  - Picks share the same price list.
- **Everyone else** shows "Not Enough Votes Yet" with their vote count.

## 4. Steadiness (A Progress Marker, Deciding Nothing)

- Split the devices into two random halves, 200 times.
- Fit a board from each half, and measure the rank agreement over items that qualify in both halves. Splits with fewer
  than 10 such items are skipped.
- **Steady** means the median agreement is at least **0.85**. The Trade Calc stays on its current values regardless
  (Steve, 11 Nov).

## 5. Reported With Every Run

- Votes and skips.
- Devices.
- Votes by tag.
- Devices put on half weight by the gimme check.
- Items with a value.
- Steadiness.
- The board itself (`study/out/crowd_board.csv`).

## 6. Simulation Before Lock (`study/out/crowd_values_simulation.json`)

**The planted world:** a known true order, where strength falls with the page slot. Voters pick by that truth plus
noise. Pairs are drawn as the page draws them, over 150 devices.

| Votes | Items With A Value (Of 159) | Agreement With The Truth | Two Halves Agree |
|---|---|---|---|
| 1,000 | 0 | — | — |
| 2,500 | 94 | 0.91 | — |
| 5,000 | 159 | 0.96 | 0.87 (steady) |
| 10,000 | 159 | 0.99 | 0.94 |

**Read it as a best case.** Real voters disagree more than this planted crowd does, so expect to need more votes than
the table says. Even so, the first full board needs about 5,000 votes.

## 7. Prior Looks

- No vote has been exported or read for this study.
- Steve has voted on the page (about 150 of the first 600 votes) and has seen its pair percentages. That is how the
  page works, and his votes are capped by §2.

## 8. Not Licensed Here

- **The Trade Calc:** unchanged.
- **The site, the DELTA Score and the Own Value Scale.**
- **A new board, recency weighting, or adaptive pairing.** Each needs its own dated amendment before it's used.

## 9. Amendments

**A1 (11 Nov 2026, before any vote was read; Steve: "yeah let's do 1 first"): the page favours players with fewer
votes.**

- **The change:** when choosing a pair, an item with v real votes on this board is drawn with weight (1 + v)^−1.5.
  This applies to the first item, and to the second in close and random pairs. Gimme pairs are unchanged.
- **Where the counts come from:** a new Supabase function, `item_vote_counts(board)`, which returns counts only and
  never who won. The page loads it on open and refreshes every 25 votes. Without it, every item is equally likely, as
  before.
- **Why the fit is unaffected:** the order in which pairs are shown depends only on how many votes items already
  have, never on the outcomes. So the fit in §3 stands as written.
- **Why it's worth doing:** it gets more items to the 30-vote minimum sooner.
- **Votes cast before A1** stay in, exactly as they are.

**A2 (26 Nov 2026, after the first read of 2,595 votes; Steve: "I'm good with updating how players get picked so they
are paired against neighbors in the crowd's current order").** The first read showed "close" pairs, drawn from the
page's original order, never test a player who beats everyone near him: Jordyn Tyson was 30–0 with no opponent above
16th, and the fit put him 3rd.

- **What changes:** "close" pairs are now an item and items within 12 places of it in the crowd's **current** order, a
  quick Bradley-Terry order of every pick so far, with 2 pretend games per item against an opponent at its page slot
  (strength e^(−slot/30)) so that thin evidence stays near the page's order. Source: a new Supabase function,
  `pair_results(board)` (totals per pair only), loaded with the counts and refreshed every 25 votes. Until it exists or
  if it fails, the page pairs exactly as before.
- **Unchanged:** the pair-type mix (6% gimme, 20% random, the rest close), gimme pairs on the page slot (the quality
  check the fit reads), the fewer-votes weighting, the fit, weights, the 30-vote threshold, prices and steadiness.
- **Why the fit is unaffected:** which pairs are shown may depend on earlier picks; the Bradley-Terry fit uses only
  the picks made, so the order it finds is still the crowd's.
- **Votes cast before A2** stay in, exactly as they are.
- **Fix, 29 Nov 2026 (no rule change):** the database returns at most 1,000 rows per request. Once votes covered more
  than 1,000 distinct pairs (2,789 by 28 Nov), the page read only the first 1,000 pairs, so A2's "current order" came
  from roughly a third of the votes (1,462 of about 4,100 shown on Your Rankings on 29 Nov). From 29 Nov the page
  reads every page of results. Pairing between about 26 Nov and 29 Nov was therefore based on a partial order. The
  fit is unaffected for the same reason as above: it uses the picks made, read from the full export.

**A3 (30 Nov 2026, written before any vote on the new items; Steve: "Yeah let's do it"): three 2028 picks join the
list.** At 4,302 votes, the list had 2027 picks only. Dynasty trades use 2028 picks all the time, the market numbers
DELTA shows already price them, and the crowd market will need a number for them when it replaces DELTA Value.

- **The new items:** `2028 1st`, `2028 2nd`, `2028 3rd`. One per round, no early/mid/late, because nobody knows a
  2028 pick's place in its round yet. File: `study/data/crowd-board-a3-2028-picks.json`. The frozen 159-item file is
  not edited; the study adds these three to it.
- **Their page slots:** where DELTA Value puts the MID pick of that round (2028 Mid 1st 4,446, Mid 2nd 2,862, Mid 3rd
  2,117), read against the 2027 picks, whose slots and DELTA Values are both known: straight-line between the two
  2027 tiers either side. 2028 1st → 66.5 (between 2027 Late 1st 4,828 at 58.5 and Early 2nd 3,732 at 82.5);
  2028 2nd → 119.5 (between Late 2nd 3,087 at 112.5 and Early 3rd 2,568 at 128.5); 2028 3rd is below the last 2027
  tier (Late 3rd 2,212 at 149.5), so → 150.5, the end of the list.
- **Unchanged:** the board id (`2026-11-10`), every rule in §2–§5, the 30-vote threshold, prices (picks share the price
  list), A1's fewer-votes weighting and A2's pairing. The new items start with no votes, so A1 shows them often until
  they catch up. A simulation with the 30 Nov counts: a 2028 pick in 18 of the first 30 pairs, 11 of the next 30, then
  about 1 pair in 4 to 6; roughly 15 votes each after 120 votes, so about 250 site-wide votes to reach 30 each.
- **Why the fit is unaffected:** adding items adds rows to the same Bradley-Terry fit; every existing pick is used
  exactly as before. An item with under 30 votes stays off the board, as for any other item.
- **Not added:** 2029 picks. The market data DELTA uses has none to compare against, and they come in naturally at the
  spring refresh, when the 2027 picks become players.

**A4 (12 Dec 2026, written before any vote from the game; Steve: "I think I'm good with these changes and we should
take live"): votes on the Time Machine Draft's results screen.** The first full read (10 Dec, 5,010 votes,
`claude/CROWD-BOARD-READ-2026-12-10.md`) passed the steadiness marker, but most voters are a handful of regulars. The
game is DELTA's most-shared page, so its results screen now asks for votes.

- **Where:** `draft/index.html`, after the reveal, using `delta-vote.js` (same board, same device id, same saving,
  same Your Rankings). Test addresses (`#autoplay` and the like) never save a vote.
- **Which pairs, per visit to the results screen:**
  1. Votes 1 and 2: **two of this season's rookies.** The rookie list is fixed in `delta-vote.js` (`ROOKIES`): the 21
     items on this board that are 2026 rookies. The first is drawn with A1's fewer-votes weight; the second is a rookie
     within 12 places of it in A2's current order (fewer-votes weight), or the nearest rookie if none is that close.
  2. Vote 3: **a rookie against a veteran next to him.** The rookie is drawn as above; the other side is a non-rookie
     player (not a pick) within 12 places in the current order, fewer-votes weight, or the nearest one.
  3. Vote 4 on: **the vote page's own pairing** (`pickPair`, unchanged: gimme, random, close).
  - No item is shown in two pairs in a row, as on the vote page.
- **Saved as:** `pair_type = 'game'` for votes 1 to 3; votes 4 on keep `pickPair`'s type. Adding `'game'` needs one
  change to the table's check (`supabase/vote-picks.sql`, 12 Dec section). Until it runs, a `'game'` vote is refused
  and the screen moves straight to the vote page's own pairing.
- **Unchanged:** weights (§2), the gimme check (reads `'gimme'` only), the fit, the 30-vote threshold, prices,
  steadiness, A1, A2, A3, the board id.
- **Why the fit is unaffected:** which pairs are shown depends on vote counts and the current order, never on how the
  pair being shown will come out; the fit uses only the picks made, as for A1 and A2. What A4 does change is who votes
  on which pairs: rookies get more votes, and from game players. Rookie items can be compared with and without
  `'game'` votes later, as a check; that comparison decides nothing by itself.
- **The results screen also shows** the share of voters who agree (as the vote page does), a "Hot Take" tag when under
  30% agree with 10 or more votes on the pair, and a counter to the 25 votes Your Rankings needs (Steve, 12 Dec: a
  counter is fine here, worded "more votes until your rankings are ready", never "unlock"). None of these touch the
  fit.

**A5 (19 Dec 2026, written before this cap was run on any vote; Steve: "I think we should have a cap limit on ALL
people so their votes don't sway too heavily", then "yes let's do it" to 20% for every voter, owner included).** The
19 Dec export (5,682 votes, 90 devices) showed one device, not the owner's, holding 25% of all votes: a careful voter
(79 of 79 gimmes right), but over 20% of the votes on 138 of 162 items and up to 67% on one. Before this amendment only
the owner was capped. What was seen before writing it: that device's share of each item's votes, and the 10 Dec
sensitivity check (the board without that device); the capped board was not computed.

- **The rule (§2, item 3, now for every device):** for each item, the weight of any one device's votes involving it is
  scaled down, if needed, to at most **20%** of all the weight on that item. A vote between two items takes the smaller
  of its device's two scale factors. Each device is measured against everyone else's weight after the gimme check and
  before any cap (one pass, as the owner cap was).
- **The owner** is now covered by the same rule, at the same 20%; the separate owner cap is folded into it.
- **Unchanged:** the gimme check, the fit, the 30-vote threshold (it still counts real votes, not weight), prices,
  steadiness, A1–A4, the board id. Pairing on the page is unaffected (it never used weights).
- **Why now:** no crowd board has been frozen, so this applies to the first freeze. Reported with every run from here:
  how many devices the cap touched and the largest single-device share left on any item.
