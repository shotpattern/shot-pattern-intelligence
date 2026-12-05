---
name: progress-check
description: >-
  Progress check on one golfer's Shot Pattern rounds: whether their game, or one part of it, has changed since a
  date, from one season to the next, or over their recent rounds, with the statistical signal behind each change.
  For a player or their coach. Use when someone asks "Am I getting better?", "Has my putting improved since my
  lesson?", "This season vs last", "Is my driving better since I changed drivers?", "Have I improved since June?",
  "Is Sam's short game trending up?" or "Show my progress".
---

# Progress check

A progress check answers "has this changed?". The engine compares two groups of rounds, or blocks of rounds over
time, and tests each change. You pick the comparison, make the calls and quote the changes it printed, with their
signal. You never subtract two numbers yourself.

## Steps

1. **Who.** Call `get_player_profile`. If a coach names a player, call `list_students` with `query` set to the name
   first, then pass its `student_id` to every call. Never ask for an id. If several players match, ask which one.
2. **Pick the comparison** from the question. Ask once, in one message, only if it isn't clear.

   | The question | Window | Split on every call |
   |---|---|---|
   | Since a date (a lesson, new clubs, a change) | the default (see step 3 if the before side is short) | `split: "since"`, `since_date` |
   | This season against last | `seasons` with both years, such as `["2025", "2026"]` | `split: "season"` |
   | Recent rounds against earlier ones, or "am I getting better?" with no date and no area | `last_n` (up to 40) | `split: "recentVsEarlier"`, `recent_count` (half the window, at most 20) |
   | A trend over time in one area, no date | a long window: `last_n: 40`, `since` or `seasons` | none: `group_by: "roundBlock"`, pooled |

   Pass the same window and `time_zone` (if you know the player's home zone) to every call below, and the same split
   to `build_leak_report` and `get_shot_breakdown`. `list_rounds` takes the window only.
3. **`build_leak_report`** with that window and split, for the whole game: the Gap line, the categories and the
   round counters, each with its signal. Skip it for a trend; `roundBlock` has no split.
   - Since a date: read the Groups line. If the before side has no rounds or fewer than 5, the date is further back
     than the window reaches: call once more with `last_n: 40`, and use that window for every call below. If the
     since side is the short one, more rounds won't help: it is too early to tell. If you name a leak in "What
     next", take it from one more `build_leak_report` call on the same window with `split: "pooled"` (every round
     against the tier), and say that's where it comes from.
4. **`get_shot_breakdown`** for the area asked about, once:
   - with the split: the same split, the area's `category` and filters, and a grouping that fits, such as
     `group_by: "distanceBand"` for putting or `"club"` for approaches;
   - for a trend: `group_by: "roundBlock"`, pooled (any other split is refused). `rounds_per_row` only if the player
     asks for blocks of a given size.
   With no area named, skip it, or use one call on the category the leak report shows changing most.
   - **Putting speed, for "has my putting improved".** With a split, the leak report's putting drill pack has the
     speed-control table for each side. If none of the packs that came back is a putting one, call
     `build_leak_report` once more with the same window and split (and `since_date` or `seasons`), plus the top
     putting candidate's `candidate_id` from that call (listed under "Other candidates"). Without the split the
     id is looked up in the best-against-worst report instead. With no putting candidate, or for a trend, call
     `get_stats_summary` on the window: its "Putting speed control" section gives each band's verdict over the
     whole window, both sides together, so it shows no change. Say which you quote.
5. **`list_rounds`** on the same window, only if the player wants to see round by round: the date, the score and the
   stored strokes gained per round. It is a list to show, never a sample to average or fit a trend to.

If a call answers "still loading", say so and call it again. Don't guess the numbers in the meantime.

## Reading the comparison

The **first group is always the newer or subject side**: the rounds since the date, the newer season, the recent
rounds. Every "A → B" reads newer → older. "Putts from 4–6 ft: 71 % → 58 % made" means 71 % now against 58 % before.

- **The Gap line** for these splits says "N strokes worse", "better", or "no real change".
- **A candidate's strokes lost** is strokes the newer side lost against the older one: where the player got worse.
- **The breakdown's change columns** are the newer side minus the older one, already computed. A positive SG/shot
  change or "+6 pts" means the newer side is better. Each has its own signal.
- **The trend** is the "Trend:" note under a `roundBlock` table: the newest half of the rounds against the oldest
  half, with a signal. Read the direction from it, never from comparing two rows by eye.

## Write-up, in this order

1. **The comparison.** What is compared with what, the rounds and dates on each side, and the tier. Quote the
   dates from the `Split:` header, which prints each side's round count and first and last date:
   `Last 5 rounds (5 rounds, Aug 8–Sep 14) vs Earlier rounds (15 rounds, May 30–Aug 5)`. Since and season splits
   also name the time zone the cut-off was read in: `Since Sep 1 (2 rounds, Sep 13–Sep 14 (UTC))`. Never work the
   dates out yourself.
2. **The answer to the question asked.** If it named an area, start there: the breakdown's printed change and its
   signal, with the tier's rate beside each rate.
3. **The whole game** (split comparisons only). The Gap line, then each category and round counter that moved with
   a clear or likely signal. Quote each printed change. Name the categories with no real difference in one line.
   For a trend there is no Gap line: say the trend covers the one area asked about, and offer a whole-game check of
   recent rounds against earlier ones.
4. **What can't be told yet.**
   - "Not enough data" is not "no change": say how many rounds or shots it rests on, and what would settle it (more
     rounds since the date, say).
   - "No real difference" means no change the data can confirm. It doesn't prove nothing changed. Quote the figures
     and the signal, and describe no direction: never "drifting down", "sliding" or "whether the slide is real".
5. **What next.** One line. Keep going, or a different area to look at: from the leak report's candidates, or for a
   trend, from the Trend line's direction. Name the shot and the outcome to move, never how to fix it.

## Rules for this task

These are restated because this skill can load without the server's instructions.

- **Quote the printed change; never subtract by hand.** The breakdown prints each row's change and its signal, and
  the Trend line prints the direction. Never compute a difference between two printed figures, between two calls, or
  from `list_rounds` rows. If you must calculate, say it is your own calculation before you give it.
- **A benchmark beside every rate.** Quote the tier's printed rate beside the player's on each side ("71 % now,
  58 % before; Scratch makes 68 %"). Name the tier once. Quote only benchmark figures a tool prints. When the tool
  prints no tier figure for a rate, say so beside it: "the tool prints no Scratch figure for this".
- **Strokes gained signs.** Positive is gained, negative is lost; never flip it. Within ±0.10 per round is neutral.
  Strokes gained is the distance to the tier: a move toward zero is progress toward the goal.
- **The signal words decide what is a finding.** "Clear" and "likely" come from a real test; "no real difference"
  and "not enough data" don't. A "no real difference" row has no direction: quote its figures and signal only.
- **No causal links.** Never say one figure explains, causes or accounts for another ("well-short approaches
  explain the drop in greens"). Quote each change on its own. The one exception is a link the tool prints, such as
  a leak candidate's "Upstream:" line.
- **Never put a change down to a lesson.** Never say a lesson, or what it worked on, caused, helped or hurt a
  change since its date. You may ask the player or coach whether they're related.
- **Practice lines name the shot and the outcome, never the fix.** Never assume contact, strike or pressure: the
  data shows none of them.
- **Never add the doubles causes together.** If you quote what fixing doubles could save, quote each cause as
  printed by `get_stats_summary`.
- **Speed first on putting, band by band.** For "has my putting improved", quote each band's speed verdict
  ("speed fine", "leaving short", "lag below benchmark", "lag better than benchmark", "not enough data") before its
  make rates. Start line or face may come up only for a band whose verdict is "speed fine" or "lag better than
  benchmark", and then it is for a coach; every other band stays speed-first. If the tool says speed was not
  checked, say so. Never judge speed from leave distances or three-putts. Judge 4–24 ft make rates and lag, never
  putt count.
- **Never compare clubs from the tee as if they were played on the same holes.** A new driver's row holds only the
  holes it was chosen for. Compare the driver before and after with the split, not one club against another.
- **No hole layout or weather inferences.** Two seasons can mean different courses and conditions, but the data
  shows neither. Never explain a change with wind, firm ground, hole width or a lie.
- **No swing types.** The data doesn't record full or partial swings; never guess them.
- **Club distances are total distance.** If you quote `get_club_distances`, its spreads are total distance, never
  carry.

## What not to do

- **Never call a tool once per round, per month or per season.** One call with a split or `group_by:
  "roundBlock"` answers "has it changed". Two seasons are one call with `split: "season"`, not two calls.
- Don't compare two separate calls' figures. Put both sides in one call with a split.
- Don't loop over a roster. For a team's progress, use the `team-report` skill with `compare`.
- Don't sweep courses.
- No equipment verdicts: say how the numbers moved since new clubs, never whether the clubs were a good buy.
- For a printable page, use the `style-report` skill if it is installed. Otherwise call `get_report_style` first.
