# Headcount

A live arrival forecaster for catered events. It reads a check-in stream while the event is running and turns it
into two things: a projected final headcount with a band, and a kitchen instruction (hold the next batch, plate half
of it, or start it now).

Built for Goa Buildathon 27, round 1, by team nerdex.

## Run it

Open `index.html` in a browser. No build step, no server, no dependencies. Press **Run the arrivals** to replay the
sample event at speed; press **Run the backtest** to score the model on 30 synthetic events.

## The model

Cumulative arrivals are modelled as a logistic curve

    A(t) = K / (1 + exp(-r (t - t0)))

where `K` is the final headcount, `r` the arrival rate and `t0` the midpoint. It is refitted from scratch on every
scan by a coarse-to-fine grid search on the three parameters.

Two things make the fit usable rather than decorative:

- **`K` is bounded below by domain facts.** Attendance cannot come from outside the list, and a free event that
  shows under about 55% of its list is not the normal case. Without that bound the fit on the first 50 scans runs
  away to a low `K`, because the rising limb of a logistic is consistent with almost any final total.
- **The band is the spread of fits that also explain the scans so far**, not a confidence interval from an assumed
  noise model. It is the honest version of "we do not know yet", and it narrows as the event runs.

## What the backtest says

Thirty synthetic events, list of 520, true attendance 300 to 520, arrival midpoints 20 to 80 minutes after doors,
arrival rates 0.05 to 0.11 per minute. The baseline is the number a kitchen plans from today: the list times the
venue's historical show rate, 77% (416 plates).

| Point in the run | Median error, model | Median error, list x 77% | Model closer |
| --- | --- | --- | --- |
| Half the crowd arrived | 11.0% | 13.2% | 16 of 30 |
| 70% of the crowd arrived | 5.0% | 13.2% | 23 of 30 |

The model is not magic at the halfway point. It becomes clearly better once two thirds of the crowd is in, which is
the window where a kitchen can still act on it.

## What this is not

- It is **not** fitted to a real venue. No kitchen has given us its check-in data. The sample event and the backtest
  are synthetic, generated from known curves so the forecast can be scored against the truth.
- It does **not** include walk-ins, weather, table turns or cancellations. Those are the next three things that would
  break it in a real room.
- The kitchen rule (batches of 100, 12 plates of headroom) is a placeholder for a caterer's own numbers.

## Sources used in the pitch

- PheedLoop, Event Data Lab Report #05, April 2026: median no-show rate about 20% across 1,070+ events, about 28% at
  free events, about 37% at free events with 10-49 expected attendees.
  https://pheedloop.com/blog/event-data-lab-report-5

## Built with

AI coding assistance, during the hackathon. The model, the bounds, the backtest and the kitchen rule are the
decisions that matter, and they are all in `index.html`, readable in one file.
