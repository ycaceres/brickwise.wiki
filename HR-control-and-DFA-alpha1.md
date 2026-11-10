# HR control and DFA α1

Code:
- [`src/session/hr-control.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/session/hr-control.js): the decision;
- [`src/session/runner.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/session/runner.js): timing and limits;
- [`src/physiology/hrv.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/physiology/hrv.js): α1.

The tuning history and the real sessions behind it are in the GitHub project *Adaptative*, starting with [#10](https://github.com/training-bricks/training-bricks.github.io/issues/10) and [#8](https://github.com/training-bricks/training-bricks.github.io/issues/8).

## Heart rate variability (DFA α1)

With a chest strap that sends RR intervals (the time between beats), the page computes the **DFA α1** of the last 2 minutes every 5 s. Nearly all straps send them: Polar H9/H10, Garmin HRM, Wahoo TICKR.

- **> 0.75:** below the aerobic threshold (aerobic). **0.5–0.75:** transition. **< 0.5:** above the anaerobic threshold.
- It shows to the right of HR in the bar, and as a **color ribbon under the chart**. Gray means either:
  - computing (~90 beats needed);
  - or a signal with more than 5 % artifacts (missed or double beats; common with a dry strap).
- **CSV:** it stores `alpha1` and each second's RRs (`rr_ms`, separated by `;`). The **FIT** upload carries every RR in `hrv` messages, so Intervals.icu can compute its own HRV and α1. TCX has no field for them.
- **The CSV also says what the control did:**
  - `step`;
  - the HR range followed (`hr_lo`, `hr_hi`);
  - what HR added or removed (`hr_adjust`: km/h on a run, W on a ride);
  - the `reason`, on the second the target changed;
  - on a ride, also `power_w`, `cadence_rpm` and `target_w`.
  - One row per second of session time.
- With an optical sensor or no strap nothing shows. The simulators generate test RRs.

## Zones

On load, the running HR and pace zones are read from Intervals.icu (the running sport-settings) and shown on the workout card. The cycling zones (FTP, power and HR, from the Ride sport-settings) are shown in Profile and used for bike workouts.

- Z1 starts halfway from resting HR to the start of Z2, not at 0.
- An HR ramp (for example Z1→Z2) climbs from the bottom of its range to the top, zone by zone.
- When the VT1 estimated by α1 disagrees with the zones, Home and Profile show a warning ([#41](https://github.com/training-bricks/training-bricks.github.io/issues/41)).

## Which workouts HR can steer

HR responds 1–2 minutes late, so it only helps on long, steady steps. Those workouts get a **♥ HR** tag in the lists, and only they show the **Adjust speed (watts) by HR** checkbox:

- **Library:** the ones with `"hrControl": true` in `data/library.json`: Aerobic Z2, Tempo intervals, Z2 walk by incline, Z2 heart rate run, Endurance ride (Z2), Z2 ride by heart rate. VO2max, threshold, hills, strides and run-walk keep their pace.
- **Intervals.icu:** judged by their steps. They qualify with an HR target, or with steps of 5 min or more in Z1–Z3 and only easy steps (Z1–Z2) in between.

A second option, **Use the α1 guard**, is on by default. Off, only the HR range counts.

**With the checkbox on:**
- Steps of 5 min or more in pace (or power) Z1–Z4 change their target to the **HR zone in the same position** (pace Z3 → HR Z3).
- The speed starts at the planned pace and then follows HR.
- From Z3 up, the step is left alone for the first 2.5 min while HR climbs.
- Shorter steps (recoveries, strides) keep their pace with no HR control.
- The warm-up and the cooldown keep the HR cap.

The steps table and the chart show the HR range of the converted steps.

## How speed follows HR

- **Projection:** while HR climbs, it is projected 30 s ahead with its slope over the last 30 s. So speed drops while HR is still heading up, instead of after it got there. A falling HR is not projected, so a short dip does not ask for more speed.
- **Proportional corrections:** 0.1 km/h per bpm off target, between 0.1 and 0.5 km/h when slowing down, and at most 0.2 km/h when speeding up, because HR answers a rise 1–2 min later.

**By step:**
- **Steps with a pace target:**
  - the HR cap is that of the HR zone in the same position (pace Z2 → HR Z2);
  - if HR is heading above that cap, speed drops, up to 2 km/h in total;
  - once HR is 5 bpm below the cap and no longer rising, the removed speed returns, 0.2 km/h at a time;
  - steps shorter than 2 min (1 min reps, strides) have no cap: HR is still answering the step before, and the cap would only act in their last seconds;
  - in a recovery (a Z1 step), speed does not drop while HR is still coming down (more than 3 bpm/min), for HR or α1: in 2 min it rarely gets under the top of Z1. Once HR levels off above it, speed drops;
  - what the cap took stays in that step: the next step with a pace of its own starts from its plan (see [Where a step starts](#where-a-step-starts)).
- **Steps with an HR target:**
  - the starting speed comes from the matching pace zone;
  - then speed moves to keep HR in the **middle** of the range (±3 bpm), not at its top, between +1.5 km/h and −2 km/h;
  - in Z1–Z2 it aims lower, at 40 % of the range (Z2 135–150 → 141), because VT1 tends to sit near the middle of Z2;
  - speed never rises while HR is still climbing;
  - a step with no planned speed (HR only) **searches** for it: rises may come every 30 s while HR is far under the aim, up to 12 km/h at most;
  - a step that sits inside Z1 is an easy one: it only slows down above its top, since HR may still be coming down from the step before.
- **α1 guard on aerobic steps** (Z1–Z2, not the warm-up nor the cool-down), with a chest strap:
  - once the median α1 of the last minute is below 0.75, the effort is above the aerobic threshold, even when HR is still in its zone;
  - while the guard is on, speed is **never raised**, even with HR in Z1;
  - with HR above Z1 it also **drops 0.2 km/h**, at most every 90 s, because the 2-minute α1 window needs that long to show a change;
  - it turns off only once the median α1 of a minute is above 0.80;
  - α1 is only trusted after the first 2 minutes and with a clean signal. Early in exercise and at easy effort it is not in steady state and reads low, which is why it does not slow down a warm-up or HR in Z1.
- **At the limit:** when a step has already come down 2 km/h (40 W on a ride) and HR still asks for less, a note under the controls says so until HR stops asking, and the voice says it once per step. Slow down on the console (or lower the intensity on a ride) if you need to.
- **Warm-up ramps end early** when the next step is aerobic (Z1–Z2): once HR has been at or above the top of Z1 for 5 s, the warm-up is over. Before harder steps the whole warm-up is kept.

## Where a step starts

- **The zone's last pace** (under HR control): a step with an HR target, a ramp, or the cool-down starts at the speed, or watts, that the last step ending in its start zone ended at, up or down. For example:
  - a Z2 step after a warm-up ramp Z1→Z2 starts where the ramp ended;
  - the first Z4 interval starts from its plan, and the next one where the first ended;
  - each Z2 recovery starts where the last Z2 step ended;
  - a cool-down ramp Z2→Z1 starts where the last Z2 step ended.
  
  That pace is a new base for the step, so HR keeps its whole range from there, and an HR cap does not give back the difference. With the α1 guard on, a Z1–Z2 step does not start above its plan. Without HR control, or in a zone not run yet, the step starts from its plan.
- **A step with a flat pace of its own** (intervals and recoveries written with a pace) starts from its plan every time. What its HR cap took stays in that step, and returns there once HR comes down. On 2026-11-10, carrying it over took six 1 min reps at 10 km/h down to 8, and the rests between them from 7 to 4.2.
- **Cool-down** (marked as such in the workout): it starts where the last step in its start zone ended, for example the warm-up or the last Z2 step, even when a slower rest came just before it (2026-11-10). With no such step, or without HR control, it never starts faster than the step before ended. It never starts above its plan.
- **Repetitions:** an HR-target step identical to an earlier one starts where that one ended.
- **Walks** start where the last walk ended (see the [User guide](User-guide#running-on-the-treadmill)).
- **Changes on the console** become part of the step: the next HR move, and the next step, start from the speed set on the console, not from the plan. A command that the console does not show yet is not taken for a change.

## The HR signal

- Decisions read a 10 s mean of HR, and HR is only projected when it is really rising.
- A strap that reports no skin contact, whose RR intervals stop, or whose recent RR intervals are mostly artifacts, is not believed: its HR counts as lost.
- **HR lost:** the target holds. After 10 s the athlete is told; after 60 s the step goes back to its plan. When HR comes back, control resumes after its grace time.

## Timing

- The same correction must be asked for 10 s in a row.
- At least 25 s pass between adjustments, and 60 s between two rises.
- Nothing is adjusted in the first 45 s of each step (2.5 min on HR-zone steps from Z3 up), because HR takes time to respond.
- Every adjustment is logged with its reason.

## Z2 walk by incline

The speed stays fixed (a brisk walk), and the **incline** follows HR to keep it in the middle of Z2, with the same decision as the speed (projection, middle of the range, α1 guard).
- Each correction moves 0.5 % (1 % when HR is far off), within 0–10 %.
- Corrections are at least 40 s apart, because the incline motor is slow.
- Walking, 1 % weighs about as much as 0.9 km/h.

## Watts by HR (HR-controlled ERG)

With **Adjust watts by HR** on a bike workout, the watts follow HR with the same rules as the treadmill's speed:
- projection;
- aim at 40 % of Z2;
- proportional corrections;
- the α1 guard;
- the same grace and spacing, since HR is what lags.

Only the actuator changes:
- about **2.5 W per bpm**, between 3 and 15 W per correction;
- at most **+5 W** per rise;
- **5 W** per α1 drop;
- within **−40 / +30 W** of the step.

A step with an HR target (the library's *Z2 ride by heart rate*) starts from the power zone in the same position. Power steps get the HR zone in the same position, as a cap, or as a target on long aerobic steps. Bike workouts use the cycling zones (FTP, power and HR zones from Intervals.icu's Ride settings).
