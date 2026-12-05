---
name: full-game-review
description: >-
  Full review of one golfer's game from their Shot Pattern rounds: how far they are from their benchmark tier, where
  the strokes go, what their double bogeys cost, each part of the game from tee to green, and the one or two things
  worth working on. Use when a player or coach asks "Review my game", "Where am I losing strokes?", "What should I
  work on?", "Give me a full review", "What's costing me the most?", "Break down my last 20 rounds" or "Review Sam's
  game".
---

# Full game review

A full review answers "where do my strokes go, and what should I do about it?". The engine has already done the
statistics. `build_leak_report` ranks the leaks; the other tools add the evidence. You make the calls in order and
write up what they printed.

## Steps

1. **Who.** Call `get_player_profile`. If a coach names a player, call `list_students` with `query` set to the name
   first, then pass its `student_id` to every call. Never ask for an id. If several players match, ask which one.
   - Note the tier, the units and the date range of the rounds.
   - If the profile prints a Benchmark fit line, mention it once, in the player's words, near the top.
2. **The window.** Use the window the player names ("this season", "since June", "my last 30 rounds"). If they name
   no window, leave the window arguments out; the default is the last 20 complete rounds. Pass the same window
   arguments, and `time_zone` if you know the player's home zone, to every call below, so the numbers agree.
3. **`get_stats_summary`** on the window. It gives the strokes gained per round against the tier by category, the
   driving, approach, short game and putting tables, the doubles with what fixing each cause could save, and the
   "Putting speed control" section: a speed verdict for each putting band over the whole window. Take the speed
   verdicts from that section, not from the leak report's putting pack, which splits them best against worst.
4. **`build_leak_report`** on the window, with the default split (best rounds against worst) and `drill_packs: 2`
   (the default). Its candidates are the ranking; the two why packs are the evidence for the top two.
   - Want the pack for a third candidate? Call again with its `candidate_id`. Once, not for every candidate.
5. **`list_holes`** with `outcome: "doubleOrWorse"` on the window. It shows the worst holes, their costliest shot
   and, in the totals line, how many holes the rate rests on.
6. **`get_club_distances`** on the window. It shows each club's total-distance spread (p25–p75) and its
   confidence. These are total distances, never carry. It tests no cause: if one club group's approaches finish well
   short while the others are fine, say the spreads are worth checking with a coach, never that a gap explains it.
7. **Only if the player raises pressure**, the mental game, the back nine or what happens after a bad hole: call
   `get_hole_sequences` on the window. Otherwise skip it.
8. **Only for a number no table above has:** one `get_shot_breakdown` call, such as rough approaches inside 175
   yards grouped by club. Not a call per club, per round or per category.

If a call answers "still loading", tell the player and call it again. Don't guess the numbers in the meantime.

## Write-up, in this order

1. **Distance to the goal.** The SG total per round against the tier, from `get_stats_summary`: "You lose 4.2 strokes
   per round to Scratch." This is the gap to the player's target, not a grade on how they play. Keep it apart from
   the sum of the weaknesses: strengths offset weaknesses, so the potential saving can be larger than the gap.
2. **Strengths and weaknesses.** The categories by strokes gained per round, best first. Then the leak report's
   candidates in its order, each with:
   - strokes per round and its signal;
   - how often it comes up (attempts per round) as well as how big it is.
   Four bad shots in 25 rounds are rarely a priority.
3. **Doubles.** The causes and counts from `get_stats_summary`, each with its printed "could save up to" figure.
   Then two or three holes from `list_holes` with their costliest shot.
   - Quote each cause's saving on its own. One double can have several causes, so never add the figures together.
   - If the doubles point somewhere the leak report doesn't, say so and set the two side by side on what was
     printed: which costs more per round, and which comes up more often. Stop there. Never call one the "main
     reason" for the other, or both "the same problem".
4. **Category by category.** Only the categories with something to say. See the guidance below.
5. **One or two priorities.** Take them from the leak report's clear or likely candidates. Name each tag the tool
   printed (highest value per swing, highest frequency). Name the shot and the outcome to move ("fewer 56°
   approaches that finish well short"), and how the next review will show whether it moved. Never how to fix it.
   Never more than two.
6. **Take it to your coach.** One or two lines: what the data shows, in figures, and what only a coach can see by
   watching (contact, setup, the stroke). Ask the coach to look; never name one of them as the cause, and never
   add pressure.

### Category guidance

- **Tee.** With high penalty or recovery rates, big misses and aim are worth checking with a coach. They are
  questions; the data doesn't show which, so never state either as the cause.
  - Each table prints its own big-miss definition. The tee tables use strokes gained of −0.7 or worse; the fact
    sheet's counter uses under −0.3. Name the one you quote.
  - If driver distance is at or below the tier's figure printed beside it, speed training is the usual answer. Name
    no product.
  - "Tee club on par 4s and 5s" holds each club only on the holes it was chosen for. Never compare a 3 wood with the
    driver as if both were hit on the same holes.
- **Approach.** For approaches that finished well short (under 90 % of the distance to the target), list what to
  check, in order: contact (a thin or heavy strike), then club selection, then wind, cold or a back pin. These are
  questions for the player and coach. The data shows none of them, so never state one as the cause.
  - One club group short while the others are fine: the gapping is worth checking in `get_club_distances`. Never
    say a gap explains it.
  - Write "approaches that finished well short", never "short approaches".
- **Short game.** A two-chip or three-putt may be skill, not aggression. You may ask the player to look within and
  guide from there; you may not conclude for them.
- **Putting.** Speed first, band by band. Quote each band's verdict from `get_stats_summary`'s "Putting speed
  control" section: "speed fine", "leaving short", "lag below benchmark", "lag better than benchmark" or "not enough
  data". Then the 4–24 ft make rates and the lag, never the putt count.
  - For a band whose verdict is "speed fine" or "lag better than benchmark", you may raise start line or face for
    that band, and then point to a coach: setup, putter fit and the stroke need a coach's eyes. Every other band
    stays speed-first.
  - If the section says speed was not checked, say so. Never judge speed from leave distances or three-putts.

## Rules for this task

These are restated because this skill can load without the server's instructions.

- **A benchmark beside every rate.** Never quote a make %, GIR % or fairway % without the tier's figure the tool
  printed beside it: "56 % from 4–6 ft; Scratch makes 68 %". Name the tier once. Quote only benchmark figures a tool
  prints; the benchmark tables themselves aren't available. When the tool prints no tier figure for a rate (up and
  down, putts finishing inside 6 ft), say so beside it: "the tool prints no Scratch figure for this".
- **Strokes gained signs.** Positive is gained, negative is lost; never flip it. Within ±0.10 per round is neutral.
- **The signal words decide what is a finding.** "Clear" and "likely" come from a real test. "No real difference"
  and "not enough data" are not findings, whatever the numbers look like. Say when a pattern rests on few rounds,
  holes or shots.
- **"No real difference" has no direction.** For such a row, quote the figures and the signal. Never say it is
  drifting, sliding or trending, or ask whether a slide is real.
- **No causal links.** Never say one figure explains, causes or accounts for another, or that two are the same
  problem. Quote each with its own cost and frequency. The one exception is a link the tool prints, such as a leak
  candidate's "Upstream:" line. What the category guidance says to check (aim, contact, gapping) stays a question.
- **Practice lines name the shot and the outcome, never the fix.** "Fewer 56° approaches that finish well short",
  not "work on distance control" or "short-putt reps under pressure". Never assume contact, strike or pressure: the
  data shows none of them.
- **Never add the doubles causes together.** Quote each cause's "could save up to" as printed.
- **Speed first on putting, band by band.** Read each band's verdict from the "Putting speed control" section. Start
  line or face may come up only for a band whose verdict is "speed fine" or "lag better than benchmark", and then
  it is for a coach; every other
  band stays speed-first. If speed was not checked, say so; never infer it from leaves or three-putts.
- **Never compare clubs from the tee as if they were played on the same holes.** Each club's row holds only the
  holes it was chosen for, so a gap between two clubs mixes the club with the hole.
- **No hole layout or weather inferences.** The data has no hole width, hazards, wind, elevation, lie quality, swing
  or ball flight. Never write "on tight holes", "into the wind" or "from a bad lie".
- **No swing types.** The data doesn't record full or partial swings. Never say a club is "mostly a partial-swing
  club" or that shots "may not be full swings".
- **Numbers the tools print, not your own arithmetic.** Never compute a rate, an average or a difference from
  `list_holes` or `list_shots` rows. If no tool prints a number, say so. If you must calculate, say it is your own
  calculation before you give it.
- **Distances are in the player's units**, as printed; putts in feet or metres.

## What not to do

- Don't call a tool once per round, per club or per hole. Don't loop over a roster: one player at a time.
- Don't sweep courses. If the player asks about one course, one `get_course_report` call with its `course_id`.
  Never improvise a hole-by-hole strategy.
- Don't start from `list_shots`. It is evidence for a finding, not the place to look for one.
- No equipment advice, no products, no upsell. You support a coach; you never replace one.
- For a PDF, slides or a printable page, use the `style-report` skill if it is installed. Otherwise call
  `get_report_style` first.
