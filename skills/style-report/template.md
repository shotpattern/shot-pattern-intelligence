# Shot Pattern report template

The code block below is a complete HTML page in the Shot Pattern house style. Copy it, from the doctype line to the
closing html tag, into a new HTML file, then fill it as SKILL.md says. Keep the CSS as it is.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>{{Report title}} · {{Player name}}</title>
<!--
  Shot Pattern report template (house style version 2026-11-29, the same text get_report_style returns).
  Fill every {{…}} with what the tools printed, delete the example sections you do not use, and keep the CSS as it is.
  Numbers, signs and wording come from the tools, never from this file.
-->
<style>
/* The house style's CSS block, line for line. */
@import url("https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,400..900&family=IBM+Plex+Mono:wght@500;600&display=swap");
:root{--ink:#0b1526;--green:#1e7f45;--bright:#4bd67c;--red:#e0523e;--body:#5c6c79;--muted:#7b8b98;--line:rgba(11,21,38,.1)}
@page{margin:.6in;@bottom-center{content:"Data: Shot Pattern Intelligence · page " counter(page);font:9pt Archivo,Helvetica,sans-serif;color:#7b8b98}}
body{font:10.5pt/1.45 Archivo,Helvetica,Arial,sans-serif;color:var(--body);background:#fff}
h1,h2,h3{color:var(--ink);font-weight:800;font-variation-settings:"wdth" 88;letter-spacing:-.025em}
.label{font:600 8.5pt "IBM Plex Mono",Menlo,monospace;letter-spacing:.2em;text-transform:uppercase;color:var(--green)}
.label::before{content:"";display:inline-block;width:22px;border-top:1px solid;margin-right:8px;vertical-align:middle}
.band{background:var(--ink);color:#fff;padding:18pt 22pt;border-radius:14px}
table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}
th{background:#edefee;font:600 8pt "IBM Plex Mono",Menlo,monospace;text-transform:uppercase;text-align:left;padding:5pt 6pt}
td{border-top:1px solid var(--line);padding:5pt 6pt}
td.num,th.num{text-align:right}.gain{color:var(--green)}.loss{color:var(--red)}
.card{border:1px solid var(--line);border-radius:14px;padding:12pt}.key{background:#eef4ef}
section,table,figure{break-inside:avoid}

/* Template layout, in the same tokens. */
body{margin:0;-webkit-print-color-adjust:exact;print-color-adjust:exact}
section{margin:18pt 0}
figure{margin:0}
h1{font-size:22pt;line-height:1.1;margin:4pt 0 2pt}
h2{font-size:15pt;line-height:1.15;margin:4pt 0 8pt}
p{margin:0 0 6pt}
.muted{color:var(--muted)}
.neutral{color:#c6ced4}
.light{background:#f3f5f3}
.band{display:flex;align-items:center;gap:18pt}
.band h1{color:#fff}
.band p{color:#fff;margin:0}
.band .label{color:var(--bright)}
/* The badge, from the Shot Pattern website: at least 0.75 in across. If it cannot load, the <object> shows the text wordmark inside it. */
.badge{flex:none;width:.85in;height:.85in}
.wordmark{display:flex;align-items:center;justify-content:center;height:100%;font:800 11pt/1.1 Archivo,Helvetica,Arial,sans-serif;letter-spacing:.04em;color:#fff;text-align:center}

/* Bag map (house style "Charts", bag-map pattern): its own landscape page, the club stack left, the map right. */
@page bagmap{size:landscape}
.bag-page{page:bagmap}
.bag-page .band{padding:8pt 18pt}
.bag-page .band h1{font-size:19pt;margin:1pt 0 0}
.bag-page .badge{width:.75in;height:.75in}
.bm{display:grid;grid-template-columns:1fr 3.9in;column-gap:.25in;margin-top:10pt;break-inside:avoid}
.bm h2{font-size:12.5pt;margin:0 0 4pt}
.bm-head,.bm-row{display:grid;grid-template-columns:64pt 24pt 46pt 70pt 1fr;column-gap:6pt;align-items:center}
.bm-head{font:600 6.5pt "IBM Plex Mono",Menlo,monospace;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);padding-bottom:3pt;border-bottom:1px solid var(--line)}
.bm-stack{height:4.3in;display:flex;flex-direction:column}
.bm-row{flex:1;position:relative}
.bm-row::before{content:"";position:absolute;left:82pt;top:0;bottom:0;border-left:1.5pt solid #c6ced4}
.bm-row:first-child::before{top:50%}
.bm-row:last-child::before{bottom:50%}
.bm-row.none::before{border-left-style:dashed}
.bm-dot{justify-self:center;width:21pt;height:21pt;border-radius:50%;display:flex;align-items:center;justify-content:center;font:800 9pt/1 Archivo,Helvetica,Arial,sans-serif;font-variation-settings:"wdth" 88;color:#fff;position:relative}
.bm-dot.dark{color:var(--ink)}
.bm-dot.none{background:#c6ced4;color:var(--ink)}
.bm-median{font:800 15pt/1 Archivo,Helvetica,Arial,sans-serif;font-variation-settings:"wdth" 88;color:var(--ink);letter-spacing:-.02em}
.bm-median small{font:500 7pt "IBM Plex Mono",Menlo,monospace;color:var(--muted);margin-left:2pt;letter-spacing:0}
.bm-ends{font:500 7.5pt/1.35 "IBM Plex Mono",Menlo,monospace;color:var(--body);font-variant-numeric:tabular-nums}
.none .bm-median,.none .bm-ends{color:var(--muted)}
.bm-track{position:relative;height:18pt;background:repeating-linear-gradient(90deg,var(--line) 0 1px,transparent 1px var(--tick))}
.bm-total,.bm-carry,.bm-course{position:absolute;border-radius:2px}
.bm-total{top:3pt;height:9pt;opacity:.35}
.bm-carry{top:3pt;height:9pt}
.bm-course{top:14pt;height:3pt;background:var(--muted)}
.bm-tick{position:absolute;top:1pt;height:13pt;width:1.5pt;margin-left:-.75pt;background:var(--ink)}
.bm-gap{height:0;position:relative;z-index:1}
.bm-gap span{position:absolute;left:12pt;width:48pt;transform:translateY(-50%);font:600 7.5pt/1.2 "IBM Plex Mono",Menlo,monospace;text-align:center;padding:2pt 0;border:1pt dashed var(--muted);border-radius:8pt;background:#fff;color:var(--muted)}
.bm-gap span::after{content:"";position:absolute;left:100%;top:50%;width:22pt;border-top:1pt solid #c6ced4}
.bm-gap.flag span{background:var(--red);border:1pt solid var(--red);color:#fff}
.bm-gap.right span{border:1pt solid var(--green);color:var(--green)}
.bm-axis{display:flex;justify-content:space-between;margin-left:228pt;padding-top:3pt;border-top:1px solid var(--line);font:500 7pt "IBM Plex Mono",Menlo,monospace;color:var(--muted)}
.bm-map svg{display:block;width:3.9in;height:auto;border-radius:10px;background:#f3f5f3}
.bm-map text{font:600 9px "IBM Plex Mono",Menlo,monospace}
.bm-map .axis{font-weight:500;font-size:8px;fill:#7b8b98}
.bm-key{margin-top:6pt;padding:7pt 10pt;font-size:9pt;line-height:1.35}
.bm-key b{color:var(--ink)}
.bm-note{margin-top:8pt;padding-top:4pt;border-top:1px solid var(--line);font-size:7.5pt;line-height:1.4;color:var(--muted)}
</style>
</head>
<body>

<!-- Page 1 opens with the navy band. -->
<header class="band">
  <object class="badge" data="https://shotpattern.app/hubfs/Circle%20Logo%20-%20No%20Background%20-%20Most%20Used.png" type="image/png" aria-label="Shot Pattern">
    <span class="wordmark">SHOT<br>PATTERN</span>
  </object>
  <div>
    <div class="label">{{Report type, e.g. Game review}}</div>
    <h1>{{Report title}}</h1>
    <p>{{Player name}} · {{Date range}} · {{Benchmark tier}} benchmark</p>
  </div>
</header>

<!-- The one key finding, on mint. -->
<section class="card key">
  <div class="label">Key finding</div>
  <h2>{{One sentence a player could act on}}</h2>
  <p>{{The printed figures behind it, with their signs and the benchmark}}</p>
</section>

<!-- A table: header in mono, numbers right-aligned, the benchmark beside the player's figure, every sign printed. -->
<section>
  <div class="label">{{Section label}}</div>
  <h2>{{Section heading}}</h2>
  <table>
    <thead>
      <tr><th>{{Category}}</th><th class="num">{{You}}</th><th class="num">{{Benchmark}}</th><th class="num">{{SG per round}}</th></tr>
    </thead>
    <tbody>
      <tr><td>{{Row}}</td><td class="num">{{value}}</td><td class="num">{{value}}</td><td class="num gain">+{{0.00}}</td></tr>
      <tr><td>{{Row}}</td><td class="num">{{value}}</td><td class="num">{{value}}</td><td class="num loss">−{{0.00}}</td></tr>
    </tbody>
  </table>
</section>

<!-- A light section for context or notes. -->
<section class="card light">
  <div class="label">{{Section label}}</div>
  <h2>{{Section heading}}</h2>
  <p>{{Text}}</p>
</section>

<!--
  Bag map: a report of its own, on one landscape page. Use this whole block as the page: delete the band at the top of
  the file and the other example sections. Every figure is one get_bag_map printed.

  Range data: every range table the tool printed (measured, range balls, normalised, total only) goes on this one
  page, in one stack and one map, in bag order, with no label for its carry condition. A club in more than one range
  table takes the row with more kept shots.

  The stack (left), one .bm-row per club, longest on top, with a .bm-gap between each pair:
  - Club colours, in bag order from the longest club, repeating after twelve: #4bd67c #007aff #ff9500 #af52de #e0523e
    #30b0c7 #5856d6 #ff2d55 #a2845e #32ade6 #00c7be #ffcc00. Add class "dark" to the .bm-dot of #4bd67c, #ff9500,
    #30b0c7, #32ade6, #00c7be and #ffcc00 (navy lettering).
  - A club with too few shots in the source the stack shows (on the not-enough-shots line for it, and in no other
    table of it) keeps its place in the bag as a "bm-row none" row: a "bm-dot none" circle (it
    takes no colour, so the others keep theirs), "–" for the median, its shots and how many more it needs in .bm-ends,
    an empty track, and no gap on either side.
  - .bm-median: the median printed inside the rated spread (carry on the range; total for course only or total only).
    Never a median without its spread beside it in .bm-ends.
  - Axis: start and end on multiples of 50 around every spread; --tick = 100% / the number of 50-yard steps. For each
    bar, left = (low − start) / (end − start) × 100 and width = (high − low) / (end − start) × 100; the .bm-tick's
    left is the same sum for the large median. .bm-axis prints one label per 50.
  - Range: .bm-total (range total, lighter, behind) then .bm-carry (carry). With on-course totals, .bm-course below,
    grey and thin, its spread on its own line in .bm-ends. Course only: the course total spread in .bm-carry, no
    .bm-total or .bm-course, and the head says "Total".
  - Gaps: the number as printed and the unit ("17.9 yds", "−3.0 yds"), never the verdict word; the colour says it,
    with the key in the footnote. class "bm-gap flag" for too tight, too wide or inverted; "bm-gap right" for just
    right; "bm-gap" for unrated and the driver's gap. No gap where the tool printed none ("not measured", or two
    neighbours from different range tables).

  The map (right), one source: range carry when there is a range table, else course totals. Never both.
  - Yards in: lateral −H…H across (H = the widest offline end × 1.2, up on a 5; at least 25), floor F…top T up
    (F = shortest low − 10, T = longest high + 10, both on a 5). sx = 150 / H, sy = 330 / (T − F).
  - The group's transform: translate(150 330) scale(sx −sy) translate(0 −F). Text: translate(x y) scale(1/sx −1/sy).
  - One ellipse per club, longest first, from the printed numbers: cx = (p5 + p95) / 2, rx = (p95 − p5) / 2,
    cy = (low + high) / 2, ry = (high − low) / 2. Its label at (cx, cy).
  - Gridlines every 50 yards, and the offline lines at 20 and 35 either side, each only when it is within H.

  The footnote (.bm-note) holds what the data rests on: the legend, the gap colour key, why gaps are not rated (if
  so), the clubs whose confidence says more shots are needed, and trajectory not checked beside woods and hybrids.
-->
<div class="bag-page">
<header class="band">
  <object class="badge" data="https://shotpattern.app/hubfs/Circle%20Logo%20-%20No%20Background%20-%20Most%20Used.png" type="image/png" aria-label="Shot Pattern">
    <span class="wordmark">SHOT<br>PATTERN</span>
  </object>
  <div>
    <div class="label">Bag map · {{source, e.g. measured carry, premium balls}}</div>
    <h1>{{Report title}}</h1>
    <p>{{Player name}} · {{Date range}} · {{sessions and rounds}}</p>
  </div>
</header>

<div class="bm">
  <figure>
    <h2>{{Stack heading, e.g. Your bag, longest club on top}}</h2>
    <div class="bm-head"><span>Gap</span><span></span><span>Median</span><span>{{Carry · total}}</span><span>Middle half, {{yd}}</span></div>
    <div class="bm-stack" style="--tick:calc(100% / {{steps}})">
      <div class="bm-row"><span></span><div class="bm-dot dark" style="background:#4bd67c">{{Club}}</div><div class="bm-median">{{median}}<small>{{yd}}</small></div><div class="bm-ends">carry {{low}}–{{high}}<br>total {{low}}–{{high}}<br>course {{low}}–{{high}}</div>
        <div class="bm-track">
          <div class="bm-total" style="left:{{L}}%;width:{{W}}%;background:#4bd67c"></div>
          <div class="bm-carry" style="left:{{L}}%;width:{{W}}%;background:#4bd67c"></div>
          <div class="bm-course" style="left:{{L}}%;width:{{W}}%"></div>
          <div class="bm-tick" style="left:{{M}}%"></div>
        </div></div>
      <div class="bm-gap flag"><span>{{N}} {{yd}}</span></div>
      <div class="bm-row"><span></span><div class="bm-dot" style="background:#007aff">{{Club}}</div><div class="bm-median">{{median}}<small>{{yd}}</small></div><div class="bm-ends">carry {{low}}–{{high}}<br>total {{low}}–{{high}}</div>
        <div class="bm-track">
          <div class="bm-total" style="left:{{L}}%;width:{{W}}%;background:#007aff"></div>
          <div class="bm-carry" style="left:{{L}}%;width:{{W}}%;background:#007aff"></div>
          <div class="bm-tick" style="left:{{M}}%"></div>
        </div></div>
      <div class="bm-row none"><span></span><div class="bm-dot none">{{Club}}</div><div class="bm-median">–</div><div class="bm-ends">{{N}} shots<br>{{N}} more needed</div>
        <div class="bm-track"></div></div>
    </div>
    <div class="bm-axis"><span>{{axis start}}</span><span>{{…}}</span><span>{{axis end}} {{yd}}</span></div>
  </figure>

  <figure class="bm-map">
    <h2>{{Map heading, e.g. Where each club lands on the range}}</h2>
    <svg viewBox="0 0 300 330" role="img" aria-label="Each club's middle half of distance by its offline 5th to 95th percentile, as ovals">
      <g transform="translate(150 330) scale({{sx}} -{{sy}}) translate(0 -{{F}})" fill="none">
        <g stroke="#c6ced4" stroke-width=".8">
          <line x1="-{{H}}" x2="{{H}}" y1="{{every 50}}" y2="{{every 50}}" vector-effect="non-scaling-stroke"/>
          <line x1="-20" x2="-20" y1="{{F}}" y2="{{T}}" stroke-dasharray="3 3" vector-effect="non-scaling-stroke"/>
          <line x1="20" x2="20" y1="{{F}}" y2="{{T}}" stroke-dasharray="3 3" vector-effect="non-scaling-stroke"/>
          <line x1="-35" x2="-35" y1="{{F}}" y2="{{T}}" stroke-dasharray="3 3" vector-effect="non-scaling-stroke"/>
          <line x1="35" x2="35" y1="{{F}}" y2="{{T}}" stroke-dasharray="3 3" vector-effect="non-scaling-stroke"/>
          <line x1="0" x2="0" y1="{{F}}" y2="{{T}}" stroke="#7b8b98" stroke-dasharray="5 4" vector-effect="non-scaling-stroke"/>
        </g>
        <g stroke-width="1.5" fill-opacity=".14">
          <ellipse cx="{{cx}}" cy="{{cy}}" rx="{{rx}}" ry="{{ry}}" stroke="#4bd67c" fill="#4bd67c" vector-effect="non-scaling-stroke"/>
          <ellipse cx="{{cx}}" cy="{{cy}}" rx="{{rx}}" ry="{{ry}}" stroke="#007aff" fill="#007aff" vector-effect="non-scaling-stroke"/>
        </g>
        <g text-anchor="middle" dominant-baseline="central" fill="#0b1526">
          <text transform="translate({{cx}} {{cy}}) scale({{1/sx}} -{{1/sy}})">{{Club}}</text>
        </g>
        <g class="axis" text-anchor="start" dominant-baseline="central">
          <text transform="translate(-{{H − 1}} {{every 50 + 4}}) scale({{1/sx}} -{{1/sy}})">{{every 50}}</text>
        </g>
        <g class="axis" text-anchor="middle" dominant-baseline="central">
          <text transform="translate(-35 {{F + 6}}) scale({{1/sx}} -{{1/sy}})">L 35</text>
          <text transform="translate(-20 {{F + 6}}) scale({{1/sx}} -{{1/sy}})">L 20</text>
          <text transform="translate(20 {{F + 6}}) scale({{1/sx}} -{{1/sy}})">R 20</text>
          <text transform="translate(35 {{F + 6}}) scale({{1/sx}} -{{1/sy}})">R 35</text>
        </g>
      </g>
    </svg>
    <div class="bm-key card key"><b>{{Key finding: the gap or overlap worth taking to a coach or fitter}}</b> {{the printed gap numbers behind it, no verdict words}}</div>
  </figure>
</div>

<p class="bm-note">A spread is the middle half of the club's typical shots; the bar's tick and the large figure are its median. Ovals are as wide as the club's 5th–95th percentile offline (left and right of the aim line) and as tall as its spread. Gap colours: green, a good gap · red, too tight, too wide or the wrong way round · grey, not rated. {{Target gap line, or why gaps are not rated}}. {{More shots would firm up: club about N}}. {{Range and course totals are never combined}}.</p>
</div>

</body>
</html>
```
