---
name: team-report
description: >-
  Team report for a golf coach from the Shot Pattern rounds of the players on their Coach Center roster: one row per
  player, strokes gained by category or for one kind of shot, a team row, and change since a date, season against
  season or first half against second. Use when a coach asks "How's my team doing?", "Compare my varsity players",
  "Who loses the most putting from 4–8 ft?", "How has the team done since Oct 1?", "Compare my players' 2025 and
  2026", "Who is improving?" or "Team report for my JV group".
---

# Team report

A team report puts a coach's players side by side in one table. `compare_players` builds it in one call, for up to
50 players: one row per player and a pooled team row. You pick the players and the measure, make the call and
write up what it printed.

This skill is for coaches. If the signed-in account coaches nobody, `list_students` prints an empty roster: say so,
and offer a review of the player's own game instead.

## Steps

1. **Who is in it.** Call `list_students`.
   - If the coach names a group ("varsity", "my JV players"), pass it as `tag`. The note lists the coach's tag
     names, so a near miss ("Varsity A") can be matched.
   - If the coach names a few players, call `list_students` with no arguments (or with `query` for one name) and
     take their `student_id` values. Never ask for an id. If a name matches several players, ask which one.
   - More than 50 players: ask the coach for a smaller group (a tag, or a list of names). One call per group the
     coach picks, never one per player.
2. **Pick the measure.**
   - The team in general ("how's my team doing", "compare my players"): `measure: "categories"`. Strokes gained per
     18 by category, the SG total and score to par per 18, from the round records.
   - One kind of shot ("who loses the most putting from 4–8 ft", "who hits the most fairways"): `measure: "shots"`
     with `category` (`"tee"`, `"approach"`, `"aroundGreen"` or `"putt"`) and the filters the coach named. Putts are
     in feet, other shots in yards; `max_distance` is exclusive. The tables' putting bands end on the half foot, so
     "4–8 ft" is `min_distance: 3.5`, `max_distance: 8.5`.
3. **Pick the comparison**, only if the coach asks about change:
   - since a date: `compare: "since"`, `since_date`;
   - season against season: `compare: "season"`, `seasons` with exactly two years;
   - each player's newer half of rounds against their older half: `compare: "halves"`.
   Otherwise leave `compare` out.
4. **Set a common period when it matters.** By default each player's window is their own last 20 rounds, so two
   players' rows can cover different months. For "this season" or "since the fall", pass `since`, `until` or
   `seasons`. Pass `time_zone` for the team's home zone.
5. **One call to `compare_players`** with `tag` or `student_ids` (or neither, for the whole roster), the measure,
   the comparison and the window. `sort_by` if the coach asks for an order ("worst putters first":
   `sort_by: "putting"`).
6. **Act on what it prints.**
   - "Still loading N of M players": say so and make the same call again. Never split it into calls per player.
   - Refused over 50 players or the shot budget: ask the coach for a smaller group.
   - Players named in a note (no rounds, fewer than 5 rounds a side, an account that no longer exists, a benchmark
     misfit): name them once.

## Write-up, in this order

1. **What it covers.** The players (the tag or the count), the window, and the comparison. Say if the rows cover
   different periods.
2. **The table, as printed.** Keep the columns the question needs: Player, Tier, Rounds, the figures asked about,
   and Signal. Keep the Team (pooled) row last.
3. **Three observations.** Each with the printed figure and its signal.
   - Lead with "clear" and "likely" rows.
   - A "no real difference" row: quote the figures and the signal, and describe no direction.
   - With 10 players or more, chance alone gives about one "clear" in 20. The tool's note says so; repeat it when a
     single clear row is the headline.
   - With `compare`, say who changed, in which direction, and with what signal. Never put a change since a date down
     to a lesson, a practice plan or anything else the table doesn't show; you may ask the coach whether they're
     related.
4. **Who to look at one by one next.** One to three players, each with the reason from the table. Offer a full
   review or a lesson brief for one of them. That is a new question, one player at a time.

## Reading the table

- **Each row is measured against that player's own tier.** A 15-tier player at −1.0 and a Scratch-tier player at
  −3.0 are each that far from their own goal. Never rank them as if the strokes gained were on one scale. To par /18
  doesn't depend on the tier, so it compares players directly. The team row's Tier reads "mixed" when tiers differ.
- **With `compare`, "after" is the newer side and "before" the baseline.** Each change column is after minus
  before. A positive SG change is strokes gained; a positive To par change is more strokes, so it is worse.
- **With `measure: "shots"`**, the tier's rate (Tier Made %, Tier GIR %, Tier Fairway %) is at each player's own
  tier. Quote it beside the player's rate.

## Rules for this task

These are restated because this skill can load without the server's instructions.

- **A benchmark beside every rate.** Never quote a player's make %, GIR % or fairway % without the tier's figure
  printed in the same row. Quote only benchmark figures the tool prints. When the tool prints no tier figure for a
  rate, say so beside it.
- **Strokes gained signs.** Positive is gained, negative is lost; never flip it. Within ±0.10 per 18 is neutral.
- **The signal words decide what is a finding.** "Clear" and "likely" come from a real test. "No real difference"
  and "not enough data" are not findings. A player with 3 rounds has no signal, whatever the figure. A "no real
  difference" row has no direction: quote its figures and signal only.
- **No causal links.** Never say one column explains, causes or accounts for another, for a player or the team.
  Quote each figure on its own.
- **Practice lines name the shot and the outcome, never the fix.** "Fewer three-putts from 20 ft and beyond", not
  "lag drills" or "putting under pressure". Never assume contact, strike or pressure: the data shows none of them.
- **Never add the doubles causes together**, if a one-player review follows.
- **Speed first on putting, band by band.** A team table shows make rates, not speed. Before saying a player has a
  putting problem, say that the speed verdicts come from a one-player review: `get_stats_summary`'s "Putting speed
  control" section gives one per band. There, start line or face may come up only for a band whose verdict is
  "speed fine" or "lag better than benchmark", and then it is for a coach; every other band stays speed-first.
  Never judge speed from make rates, leave distances or three-putts.
- **Never compare clubs from the tee as if they were played on the same holes**, for a player or across players.
- **No hole layout or weather inferences.** Players' rounds come from different courses, tees and days. The data has
  no hole width, hazards, wind, elevation or swing data; never explain a row with them.
- **No swing types.** The data doesn't record full or partial swings; never guess them.
- **Numbers the tool prints, not your own arithmetic.** No team averages, ranks or differences of your own. The team
  row and the change columns are printed; quote them.

## What not to do

- **Never loop over the roster.** No `get_shot_breakdown`, `build_leak_report`, `list_shots` or
  `get_player_profile` call per player to build a team table. One `compare_players` call answers the team question.
- Don't call `compare_players` once per category or once per player. One call per group, with the measure the
  question needs.
- Don't sweep courses or rounds.
- Don't rank players for selection or say who should play. Show the table; the coach decides.
- For a printable team report, use the `style-report` skill if it is installed. Otherwise call `get_report_style`
  first.
