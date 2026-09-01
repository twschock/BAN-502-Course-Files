# TradingView indicators

Pine Script v6 indicators.

| File | What it does |
|---|---|
| `opening_gap_fibs.pine` | Fib grid across the 4:14 pm → 9:30 am opening gap on ES / NQ / YM |
| `prior_month_levels.pine` | High, Low and Close of the last two completed months, as labelled grey lines |

---

# Opening Gap Fib Levels — ES / NQ / YM

Measures the overnight gap on the US index futures and projects a fib grid across it.

## What it measures

| Anchor | Time (ET) | Why |
|---|---|---|
| Prior session close | **16:14** | Last minute of CME equity index trading before the 16:15 halt — the "4:14 pm close" |
| RTH open | **09:30** | Cash open |

`gap = 09:30 open − prior 16:14 close`

By default **0.0 sits on the 4:14 close** (a full gap fill) and **1.0 sits on the 9:30
open**, so every ratio in between is a retracement into the gap and anything past 1.0 is
gap expansion. `Anchor 0.0 at the 9:30 open` flips it if you draw the fib the other way.

If no bar prints at exactly 16:14 (holiday early close, thin tape), the last print at or
before that minute is used.

## Default fib ratios

`0 · 0.125 · 0.25 · 0.375 · 0.5 · 0.6255 · 0.75 · 0.875 · 1`

Twelve slots are exposed — the nine above are on, plus three spares (`-0.5`, `1.5`, `2.0`)
that are off by default. Every slot has its own on/off, ratio and colour.

## Install

1. TradingView → **Pine Editor** → paste `opening_gap_fibs.pine` → **Add to chart**.
2. Chart a CME index future: `ES1!`, `NQ1!`, `YM1!` (or `MES1!` / `MNQ1!` / `MYM1!`).
3. Use a timeframe of **15 minutes or lower** — 1-minute reproduces the 16:14 close
   exactly. Higher timeframes print a warning on the chart because their bars straddle
   the 16:14 boundary.

Extended-hours data may be on or off; overnight bars are ignored either way.

## Settings

**1 · Gap session** — time zone, RTH open (`0930`), prior close (`1614`), minimum gap
size in ticks, and the anchor flip.

**2 · Fib ratios** — twelve `on | ratio | colour` rows.

**3 · Drawing** — sessions kept on the chart, how far the levels run
(*Regular session* / *Next 9:30 open* / *Gap fills*), line style and width, thicker
0.0 / 0.5 / 1.0, gap-zone shading, level labels.

**4 · Dashboard** — gap in points, ticks, percent and dollars per contract (from the
symbol's own point value, so ES/NQ/YM are each correct), fill status, plus fill rate and
average gap size across every session loaded on the chart.

**5 · Alerts** — optional alert on every level touch (once per ratio per session).

## Alerts

Ready-made conditions: **New opening gap**, **Opening gap filled**, **50% gap
retracement**. For per-level touches, enable *Fire an alert on every level touch* and
create an alert using **Any alert() function call**.

Four hidden plots (`Gap fill price`, `Session open`, `Gap size (pts)`, `Filled flag`) are
exposed for screeners or other scripts.


---

# Prior Month Levels — H / L / C

`prior_month_levels.pine` draws the **High, Low and Close of the two completed
months** behind the current one, each as a labelled grey horizontal line:

```
August Month High     August Month Low     August Month Close
July Month High       July Month Low       July Month Close
```

The month names come from the monthly bars themselves, so they roll forward on
their own — in October the pair becomes September / August.

## Behaviour

- Values come from **confirmed** monthly bars (`request.security` on the closed
  bar with `lookahead_on`), so nothing repaints once a month is in the books.
- Each month is named from the **midpoint** of its monthly bar. A futures month
  opens the evening before — ES September opens 31 Aug 17:00 CT — so naming from
  the opening timestamp alone would label it as the wrong month.
- Works on any timeframe below monthly. The two months simply need to exist in
  the loaded history; a level with no data is skipped.

## Settings

**1 · Which levels** — previous month and/or two months ago, and which of
High / Low / Close to draw.

**2 · Style** — a colour per month (both default to grey, the older one a shade
darker), line width, and separate line styles for High/Low and for Close.

**3 · Line extent** — where each line begins (*start of that month* by default,
so you can see where the level came from; or the start of the current month, or
the left edge of the chart) and how far past the last bar it runs.

**4 · Labels** — on/off, whether to append the price, label size, and whether to
add the year when it differs from the current one (in January that turns
"December Month High" into "December 2025 Month High").

## Outputs

Six hidden plots — `Previous month High/Low/Close` and `2 months ago
High/Low/Close` — are exposed for alerts, screeners, or other scripts.
