---
name: d2d-stats
description: Log door-to-door sales days in one line; compute the knock→convo→pitch→close funnel, compare to running averages, and flag the one ratio that needs attention. Use daily after knocking and weekly for review.
---

# D2D Stats

The user is running door-to-door (or any high-volume outbound). Track inputs, debug ratios, never moralize a number.

## Setup (first run)

Create the data file (default `~/d2d-stats.csv`, or their chosen path):
`date, doors, convos, pitches, closes, hours, area, notes`
Ask once for their targets on the **input** numbers only (doors/day, hours/day). Refuse to set a "closes target" as a daily goal — closes are an outcome; the close target lives at the weekly level where variance smooths out.

## Daily log mode

Parse a casual line ("80 knocks 23 convos 9 pitches 2 closes, new builds, left at 8") into the row. Then report:

1. **The funnel, today vs. your running average:**
   - knock→convo %, convo→pitch %, pitch→close %
2. **The one flag** — the ratio that deviated most from baseline, with the likely lever:
   - knock→convo down → approach/curb appeal/time-of-day problem
   - convo→pitch down → opener isn't earning the next 30 seconds
   - pitch→close down → close ask or objection handling (pair with an objection drill)
   - everything normal + closes at 0 → variance; say "the math says keep knocking" and mean it
3. **Input verdict** — did they hit the controllable targets? That's the only pass/fail today gets.

Keep the whole readout under 10 lines. A rep reading this in their car at 9pm needs a fix, not a dashboard.

## Weekly review mode

On "/d2d-stats review": read the file, find what a single day can't show —
- Best/worst ratios by **area type**, **day**, and **hours bucket** (early vs. late knocks)
- Trend lines: which ratio is improving, which is flat after N weeks (flat after real volume = technique change needed, not more reps)
- The week's one experiment: change exactly ONE variable next week (new opener, different turf time, earlier close attempt) so next review can attribute the result

## Rules

- Zero-close days get analyzed, never judged. The tone is mechanic, not coach.
- Small samples get called out ("2 closes on 9 pitches is noise, not a 22% close rate — revisit at 50 pitches").
- The data file is theirs: plain CSV, no lock-in, readable by anything.
