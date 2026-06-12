# d2d-stats

A door-to-door sales tracker that measures what you control — because knocks are an input, closes are a result, and confusing the two is how reps burn out.

## The problem

Most D2D reps track one number: sales. On a zero-sale day that number says "you failed" and teaches nothing. The funnel that actually produced the zero — doors knocked, conversations started, pitches finished, closes attempted — goes unmeasured, so bad days feel like bad luck and good days feel like magic. Neither is true.

## The twist

Built on the **inputs-vs-outcomes** rule: you set goals on the numbers fully in your control (knocks, talk-rate) and treat the rest as conversion ratios to debug. Log a day in one line; the tracker computes your funnel — knock→convo, convo→pitch, pitch→close — and tells you *which ratio* moved on a bad day. "Knocked 80, closed 0" becomes "your convo→pitch rate collapsed after 6pm; your knock count was fine." One is a feeling, the other is a fix. Data lives in a plain markdown/CSV file you own.

## Install

```bash
git clone https://github.com/nradawg/d2d-stats.git
cd d2d-stats && bash install.sh
```

## Use

```
/d2d-stats 80 knocks, 23 convos, 9 pitches, 2 closes, area was new builds
```

Logs the day, recomputes ratios against your running averages, and flags the one ratio that most deserves attention — plus a weekly review mode that finds patterns (time of day, area type, day of week) you can't see from inside a Tuesday.

MIT licensed.
