# Opening Gap Fib Levels — ES / NQ / YM

TradingView **Pine Script v6** indicator (`opening_gap_fibs.pine`) that measures the
overnight gap on the US index futures and projects a fib grid across it.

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
