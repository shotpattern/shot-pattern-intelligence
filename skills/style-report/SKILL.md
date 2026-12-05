---
name: style-report
description: >-
  Printable report, PDF, one-page summary or slide deck of a golfer's Shot Pattern data in the Shot Pattern house
  style: navy band with the Shot Pattern badge, signed green and red figures, tables and charts that print whole. Use
  when a player or coach asks "Make me a PDF", "Turn this into slides", "Printable report for my coach", "Make that a
  report I can print", "Export this as a PDF" or "Put my bag map on one page".
---

# Style report

This skill is the look, not the analysis. The numbers, signs and wording come from the Shot Pattern tools, through
the skill that fits the question. This skill turns them into a page that prints cleanly.

## Steps

1. **Get the content first.**
   - If the conversation already holds the tool output the user wants on the page, use it as printed. Don't call the
     tools again for the same window.
   - Otherwise, follow the skill that fits the question: `full-game-review`, `lesson-prep`, `team-report`,
     `progress-check` or `bag-map-report`. Without them, call the tools that question needs.
   - One player at a time. Never loop over rounds or a roster to fill a page.
2. **Take the style from `template.html` in this skill's folder.** It holds the house style's CSS line for line,
   the navy band, a key-finding card, a table and the bag-map page.
   - If you can't read `template.html`, call `get_report_style` and build the page from its CSS block. Use the text
     wordmark in that case.
   - If the user asks for another look (their team's colours, no branding), do what they ask.
3. **Fill the template.**
   - Replace every `{{…}}` with printed figures and words.
   - Delete the example sections you don't use. Add sections by copying the ones there.
   - Keep the CSS as it is.
   - The band holds the report title, the player's name, the date range and the benchmark tier.
4. **Place the badge (`logo.png` in this skill's folder).** The template loads `logo.png` from the page's own folder.
   If it can't load, the page shows the text wordmark "SHOT PATTERN" in its place, so there is always one mark.
   - **You write files** (Claude Code, Cowork): save the page, then copy `logo.png` next to it with a command.
   - **You can run code but the page must stand alone** (an artifact, a file to download): embed the badge as a
     `data:image/png;base64,` URI produced by a command, such as `base64 -i logo.png`. Never type base64 yourself.
   - **Neither:** leave `data="logo.png"` as it is. The wordmark shows.
   - Never redraw the badge in SVG or CSS, recolour it, stretch it or set it below 0.75 in across.
5. **Make the PDF.**
   - Where you can run Chrome: `chrome --headless --no-pdf-header-footer --print-to-pdf=report.pdf report.html`.
   - Otherwise, tell the user to open the page and choose Print, then Save as PDF, with "Background graphics" on.
   - Look at the result if you can. Each table and chart must sit whole on one page with its heading. If one splits,
     move it, or split the table into two titled parts.
6. **Slides.** 16:9, the same colours and type. The band opens the title slide. One table or chart per slide, with
   its heading. With a slide tool, use the colour and font values from the template's `:root` and the style text.

## Rules for this task

These are restated because this skill can load without the server's instructions.

- **Figures as printed.** Quote every number the way the tool printed it. Never compute a difference, total,
  average or percentage the tool didn't print, and never round a figure differently.
- **Always print the sign** (+0.32, −0.54), and never flip one. Green (`gain`) for gained or better than the
  benchmark, red (`loss`) for lost or worse. Never colour alone: the sign or a word carries the meaning too. The one exception is the bag map's gap pills: their
  fill or outline style and the footnote key carry it, with no word.
- **The benchmark beside the player's figure**, in its own column, for every rate.
- **Signal words as printed.** "Not enough data" is not "no change".
- **Bag maps are spreads.** One landscape page from the template's bag-map block: the club stack on the left, the
  oval map on the right. Every club gets a carry bar and, behind it, a total bar, with both ends printed beside its
  median. Course totals, if the player asked for them, go in a thin bar under the row and are never merged, and the
  map shows one source. Each gap goes between its circles as the printed number and unit only, coloured as the
  template says, with the colour key in the footnote, which opens with "A spread is the middle half of the club's
  typical shots." A club with too few shots in the source shown keeps a grey row. Every range table
  shares the one page. Never a median without its spread.
- **The footer** "Data: Shot Pattern Intelligence · page N" stays. Add no links, prices, offers or calls to action.

## What not to do

- Don't add a chart of numbers the tools didn't print, such as an invented trend line or a fitted curve.
- Don't infer hole layout, weather, lie quality or swing causes to fill out a page.
- Don't put more than one player on a page unless the tool compared them (`compare_players`).
- Don't shrink type below the template's sizes to squeeze a table onto a page. Split it instead.
