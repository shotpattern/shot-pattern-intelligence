---
name: lesson-prep
description: >-
  Lesson preparation brief from a golfer's Shot Pattern rounds: what has changed since the last lesson, the one or two
  leaks worth a lesson, the numbers a coach will ask for, and what needs a coach's eyes. For a coach preparing for a
  player, or a player preparing for their own lesson. Use when someone asks "I have a lesson tomorrow", "Prep me for
  my lesson with Sam", "What should I bring to my lesson?", "Lesson notes for Alex", "What has changed since my last
  lesson?" or "Get me ready for Thursday's session".
---

# Lesson prep

A lesson brief is short. A coach reads it in the minutes before a lesson. It says what moved since the last
lesson, where the next lesson's time is best spent, and which numbers back that up. The engine does the comparison;
you pick the split, make the calls and write up what they printed.

## Steps

1. **Who.** If a coach names a player, call `list_students` with `query` set to the name, then pass its
   `student_id` to every call. Never ask for an id. If several players match, ask which one. Then call
   `get_player_profile` (with the `student_id` for a coach). Note the tier, the units and the rounds' date range.
2. **Ask once, before any data call,** in one message:
   - "When was the last lesson?" Skip it if the date is already in the conversation. A weekday ("last Tuesday") is
     fine: turn it into a date and say which date you used.
   - If they haven't said, "What did you work on?" It picks the area for step 4. They may skip it.
3. **`build_leak_report`** with `split: "since"`, `since_date` set to the last lesson's date, `drill_packs: 2`.
   - Window: the default (the last 20 rounds) unless the player or coach names one. Pass `time_zone` if you know the
     player's home zone.
   - If the Groups line shows no rounds, or a group flagged thin (under 5 rounds), on either side, say so.
     - The before side short, and the profile shows older rounds: call once more with `last_n: 40`, and use that
       window for every call below.
     - The since side short: more rounds won't help. Say it is too early to tell what changed. For the leaks (write-up
       step 3), call `build_leak_report` once more on the same window with `split: "pooled"` (every round against
       the tier), and say that's where they come from: "With 2 rounds since the lesson, the leaks below come from
       all 20 rounds against Scratch." Never rest a leak on the thin since side.
   - No earlier lesson, or the first lesson: use `split: "recentVsEarlier"` (the default `recent_count` is 5).
4. **If they named what the last lesson worked on:** one `get_shot_breakdown` call on the same window and the same
   split for that area. For example:
   - putting from 4–15 ft: `category: "putt"`, `min_distance: 3.5`, `max_distance: 15.5` (the tables' bands end on
     the half foot), `group_by: "distanceBand"`;
   - iron play: `category: "approach"`, `group_by: "club"`;
   - chipping from the rough: `category: "aroundGreen"`, `lie_group: "rough"`.
   One call, not one per club or per band.
5. **`get_club_distances`** and **`get_stats_summary`** on the same window as step 3, so every number rests on the
   same rounds.
   - `get_club_distances` gives each club's total distance (p25–p75), never carry.
   - `get_stats_summary`'s "Putting speed control" section gives a speed verdict for each band over the whole window,
     both sides together.
   - If the lesson worked on putting, or a putting leak is one of the two, show speed on each side: the leak report's
     putting drill pack splits the speed table since against before. If no putting pack came back from the since call
     in step 3, call `build_leak_report` once more with the same window, `split: "since"` and `since_date`, plus the
     top putting candidate's `candidate_id` from that call (listed under "Other candidates"). Never take it from
     the pooled call: its pack has no since and before. With no putting candidate, quote the whole-window verdicts
     and say they cover both sides.
   - If the coach wants the numbers since the lesson alone, call `get_stats_summary` once more with `since` set to
     the lesson date. Say which window each figure comes from.

If a call answers "still loading", say so and call it again. Don't guess the numbers in the meantime.

## Reading the comparison

With `split: "since"` the **first group is the rounds since the lesson** and the second is the rounds before it.
Every "A → B" reads since → before. "Three-putts 2.1 → 1.4/rd" means 2.1 per round since the lesson, against 1.4
before it: more three-putts since, not fewer.

- The Gap line says "N strokes worse", "better", or "no real change".
- A candidate's strokes lost is strokes the rounds since the lesson lost against the rounds before it.
- In `get_shot_breakdown`, the change columns are the rounds since minus the rounds before. A positive SG/shot change
  means the player gains more per shot since the lesson.

## Write-up, in this order

1. **What it rests on.** One line: the lesson date, the rounds on each side and their dates, the tier. Quote the
   dates from the `Split:` header, which prints each side's round count and first and last date, and for a since
   split the time zone it was read in: `Since Sep 1 (2 rounds, Sep 13–Sep 14 (UTC)) vs Before Sep 1 (18 rounds,
   May 30–Aug 28 (UTC))`. Never work the dates out yourself.
2. **What changed since the last lesson.** From the fact sheet's By category and Round counters, and the breakdown
   for the area they worked on.
   - Quote each change with its printed signal.
   - Lead with clear and likely changes. Then the area the lesson worked on, whatever its signal.
   - "Not enough data" is not "no change". With three rounds since the lesson, say it is too early to tell.
   - A "no real difference" row: quote the figures and the signal, and describe no direction.
   - Never put a change down to the lesson or to what it worked on, for better or worse. You may ask the coach
     whether the two are related.
3. **The one or two leaks worth a lesson.** From the leak report's candidates, clear or likely first (from the
   pooled report when the since side is thin, step 3). For each:
   - the strokes per round and how often it comes up;
   - the evidence line from its why pack;
   - the shot and the outcome to move ("fewer 56° approaches that finish well short"), never how to fix it.
   Never more than two.
4. **The numbers a coach will ask for.** A short table, every rate with the tier's printed figure beside it:
   - the strokes gained per round by category;
   - fairways and greens in regulation;
   - the putting make rates from 4–24 ft and each band's speed verdict;
   - up and down from the rough;
   - the p25–p75 total distance from `get_club_distances`, with its confidence, for the clubs the brief mentions
     only. Not the whole bag.
5. **What needs a coach's eyes.** One to three lines: what the data shows but cannot explain. Setup, putter fit, the
   stroke, contact and the swing are for the coach to see. Ask the coach to look; never name one of them as the
   cause.

Keep the whole brief to about a page. No doubles section, and no section the order above doesn't list.

## Rules for this task

These are restated because this skill can load without the server's instructions.

- **A benchmark beside every rate.** Never quote a make %, GIR % or fairway % without the tier's figure the tool
  printed beside it. Name the tier once. Quote only benchmark figures a tool prints. When the tool prints no tier
  figure for a rate, say so beside it: "the tool prints no Scratch figure for this".
- **Strokes gained signs.** Positive is gained, negative is lost; never flip it. Within ±0.10 per round is neutral.
  Strokes gained is the distance to the tier, not a grade.
- **The signal words decide what is a finding.** "Clear" and "likely" come from a real test. "No real difference"
  means the two sides are within noise: quote its figures and signal, and never describe a direction. "Not enough
  data" is not a finding either way.
- **Name the big-miss definition you quote.** Each table prints its own: the tee tables use strokes gained of −0.7
  or worse, the fact sheet's counter under −0.3. "0.5 → 2.0 big misses per round" needs which one it is.
- **No causal links.** Never say one figure explains, causes or accounts for another. Quote each with its own cost
  and frequency. The one exception is a link the tool prints, such as a leak candidate's "Upstream:" line.
- **A change since the lesson is not the lesson's doing.** Never say the lesson, or what it worked on, caused,
  helped or hurt a change. You may ask the coach whether they're related.
- **Practice lines name the shot and the outcome, never the fix.** Never assume contact, strike or pressure: the
  data shows none of them.
- **Never add the doubles causes together.** Quote each cause's "could save up to" from `get_stats_summary` as
  printed.
- **Speed first on putting, band by band.** Quote each band's verdict from the "Putting speed control" section
  ("speed fine", "leaving short", "lag below benchmark", "lag better than benchmark", "not enough data") before its
  make rate. Start line or face may come up only for a band whose verdict is "speed fine" or "lag better than
  benchmark", and then it is left to the coach; every other band stays speed-first. If the section says speed was
  not checked, say so. Never judge speed from leave distances or three-putts.
- **Never compare clubs from the tee as if they were played on the same holes.** Each club's row holds only the
  holes it was chosen for.
- **No hole layout or weather inferences.** The data has no hole width, hazards, wind, elevation, lie quality, swing
  or ball flight. For approaches that finished well short, list what to check (contact, then club selection, then
  wind, cold or a back pin) as questions for the lesson, never as the cause.
- **No swing types.** The data doesn't record full or partial swings. Never say a club is "mostly a partial-swing
  club" or that shots "may not be full swings".
- **Club distances are total distance.** `get_club_distances` prints total distance; never call its spreads carry.
- **Numbers the tools print, not your own arithmetic.** Never subtract two figures yourself: the tools print each
  change. Never compute from `list_holes` or `list_shots` rows. If you must calculate, say it is your own
  calculation.
- **A two-chip or three-putt is not an aggression problem by default.** It may be skill. The data can't show which.

## What not to do

- Don't call a tool once per round, per club or per lesson. One call per step.
- Don't loop over a roster. A coach with several lessons today asks for one player at a time; for a team picture,
  use the `team-report` skill.
- Don't sweep courses or plan holes.
- Don't prescribe drills, swing changes or equipment. Name the leak and the numbers; the coach decides the lesson.
- For a printable brief, use the `style-report` skill if it is installed. Otherwise call `get_report_style` first.
