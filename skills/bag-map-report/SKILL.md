---
name: bag-map-report
description: >-
  Bag mapping or gapping report from a golfer's launch monitor sessions, with on-course totals beside them if the
  player wants: how far each club goes on typical swings, shown as a spread, and whether the gaps between clubs are
  too tight, just right or too wide. Use when a player or coach asks "Create a bag mapping report", "gapping
  report", "how far do I hit each club", "yardage chart for my bag", "do I have gaps in my bag", "map my bag since
  my new irons", or "bag map for Sam".
---

# Bag map report

A bag map shows how far each club goes on its typical shots, as a spread with its median inside it, and how big the
gap is between neighbouring clubs. `get_bag_map` does every filter, trim, spread and gap verdict. You ask the question, make
the call and write up what it printed.

## Steps

1. **Who.** Call `get_player_profile`. If a coach names a player, call `list_students` first and pass its
   `student_id` to every call. Never ask for an id. If several players match, ask which one.
2. **Ask once, before any data call.** Put everything in one message:
   - "Use your on-course shots as well as your launch monitor sessions?" Skip this if the player has already said.
   - If the player mentions new clubs (new irons, a new driver, a re-shaft) without a date, ask when they got them.
     If they give a date, use it.
3. **One call to `get_bag_map`.**
   - `include_course: true` only if they said yes. Otherwise leave it out (it defaults to false).
   - Window: pass the same window arguments as the rest of the conversation. If they name none, leave the window
     arguments out; the default is the last 12 months for both sources, not the last 20 rounds. For new clubs, pass
     `since` with that date, which sets both sources.
   - Use `session_ids` only when the player names particular range sessions. It changes the range only.
   - Pass `time_zone` if you know the player's home zone.
4. **Act on the last line.**
   - It asks about on-course totals and you haven't asked yet: ask, and call again only if they say yes.
   - "No launch monitor sessions in this window": ask whether to build the map from on-course shots, then call again
     with `include_course: true`. If they want range numbers, they can attach a launch monitor export in Claude chat
     (web, desktop or mobile app) and import it first.
   - A loader cap was hit: say so as the tool does, and offer to narrow with `since` or `session_ids`.
5. **For a PDF, slides or printable page:** use the style-report skill if it is installed: its `template.html` has the
   bag-map page. Otherwise call `get_report_style` and draw its bag-map pattern on one landscape page:
   - left, a stack, longest club on top: a circle per club in its colour, the median large with the spread beside
     it, and a bar per spread on a shared axis with a tick at the median;
   - carry solid with the total lighter behind it; course totals, if asked for, a thin grey bar under the row, never
     merged;
   - each gap between its pair of circles as the printed number and unit only ("17.9 yds"), never the verdict word
     on the page: a solid red pill for too tight, too wide or inverted, a green outline for just right, a grey
     dashed outline for unrated or the driver; no gap where the tool printed "not measured";
   - a club with too few shots in the source shown (on the not-enough-shots line for it, and in no other table of
     it) keeps its row: a grey circle, "–" for the median, its shots and how many more it needs;
   - every range table goes on the one page, one stack and one map in bag order, with no carry-condition label; a
     club in two tables takes the row with more kept shots, and there is no gap pill between two tables' clubs;
   - right, a top-down map from one source (range carry if there is a range table, else course totals): per club an
     oval as wide as its printed offline p5…p95 and as deep as its printed spread;
   - a footnote for the data caveats, opening with "A spread is the middle half of the club's typical shots." and
     the gap colour key: "Gap colours: green, a good gap · red, too tight, too wide or the wrong way round · grey,
     not rated." Scoring zone and driver notes stay off the page; the chat write-up keeps the verdict words.

Never call the tool once per club, per session or per round. One player at a time: for a team, ask the coach which
player to start with, and never loop over a roster.

## Write-up, in this order

1. **What it rests on, in one line.** The range sessions (how many, dates, devices) and the course rounds, if
   included. Name a range-ball or normalised table here, and say if the gaps are unrated.
2. **The table.**
   - One table per carry condition, as printed, largest first. Keep range-ball, normalised and total-only tables
     separate and say which is which.
   - For each club: carry spread and total spread, each with its median as printed ("150–162 · median 156"), then
     kept / eligible. Offline goes after them as a secondary column.
   - Course columns sit beside the range columns, never folded into them.
3. **Gaps and overlaps.** Quote each gap cell's verdict word and number as printed: too wide, too tight, just right,
   inverted, unrated, not rated (driver), not measured.
   - Lead with inverted, too wide and too tight. Say when a too-wide gap is in the scoring zone.
   - Say when a wood or hybrid pair's trajectory isn't checked.
   - Two printed spreads that overlap may be named as overlapping. Don't put a number on the overlap.
4. **Where range and course totals differ.** Set the two printed total spreads side by side, club by club. The tool
   explains why they are never combined (ball, turf and roll). Don't claim which of those explains this player's
   difference.
5. **Take it to their coach.** One line: the gaps worth raising with a coach or fitter, named by the clubs either
   side of them.
6. **More shots needed, last and short.** The clubs on the not-enough-shots line, with how many more each needs, and
   the rows whose confidence says more shots are needed, as printed. Add what would firm the map up: a session that
   includes a 7 iron (it sets the target gap), or a real target typed on the import. Say "not enough shots" or "more
   shots needed", never "thin".

## Rules for this task

These are restated because this skill can load without the server's instructions.

- **Never a median without its spread.** Every club is a spread. Quote a median only as printed, with its spread
  beside it ("150–162 · median 156"), never alone, never a midpoint, never "you hit your 7 iron 150".
- **Never combine range and course totals.** No averages across them, no single blended column.
- **Never compute a number the tool didn't print.** That means no subtracting spreads, no gap of your own, no
  rating an unrated gap against 10 yards or any other yardstick, and no converting units. If a number isn't printed,
  say the tool doesn't give it.
- **Normalised carry is not a measured carry.** It is TrackMan's sea-level, no-wind, premium-ball figure. Say so
  when you quote it, and never compare it with a measured-carry table as if the two were alike. Range-ball sessions
  are flagged: say so too.
- **Name a gap, never a fix.** You may say "the gap from your 9 iron to your gap wedge is too wide" and that it is
  worth raising with a coach or fitter. Never suggest a club to add or drop, a loft, a bend or a product.
- **"Not enough shots" is not a finding.** A club under 12 shots, or a gap marked not measured, says nothing about
  whether a gap exists. Never read it as "no gap".
- **Distances are in the player's units**, as printed.
- **No benchmark exists for launch monitor data.** Say so once, and print none.

## What not to do

- No strokes-gained claims from range data, and no claims about scoring or what a gap costs. The bag map has no
  strokes gained in it.
- No causes the data can't show: strike, swing, lofts, shafts, ball, weather or altitude. The tool shows how far the
  ball went, not why.
- No hole-by-hole or course-strategy advice from the bag map.
- Don't drop the spread to make a cleaner yardage card. If the player wants a card, give the spreads.
