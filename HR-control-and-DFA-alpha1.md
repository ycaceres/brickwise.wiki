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
- **CSV:** it stores `alpha1` and each second's RRs (`rr_ms`, separated by `;`). TCX has no field for RRs, so they do not reach Intervals.icu yet ([#33](https://github.com/training-bricks/training-bricks.github.io/issues/33) adds them in FIT).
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

## Which workouts HR can steer

HR responds 1–2 minutes late, so it only helps on long, steady steps. Those workouts get a **♥ HR** tag in the lists, and only they show the **Adjust speed (watts) by HR** checkbox:

- **Library:** the ones with `"hrControl": true` in `data/library.json`: Aerobic Z2, Tempo intervals, Z2 walk by incline, Z2 heart rate run, Endurance ride (Z2), Z2 ride by heart rate. VO2max, threshold, hills, strides and run-walk keep their pace.
- **Intervals.icu:** judged by their steps. They qualify with an HR target, or with steps of 5 min or more in Z1–Z3 and only easy steps (Z1–Z2) in between.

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
  - once HR is 5 bpm below the cap and no longer rising, the removed speed returns, 0.2 km/h at a time.
- **Steps with an HR target:**
  - the starting speed comes from the matching pace zone;
  - then speed moves to keep HR in the **middle** of the range (±3 bpm), not at its top, between +1.5 km/h and −2 km/h;
  - in Z1–Z2 it aims lower, at 40 % of the range (Z2 135–150 → 141), because VT1 tends to sit near the middle of Z2;
  - speed never rises while HR is still climbing.
- **α1 guard on aerobic steps** (Z1–Z2, not the warm-up nor the cool-down), with a chest strap:
  - once the median α1 of the last minute is below 0.75, the effort is above the aerobic threshold, even when HR is still in its zone;
  - while the guard is on, speed is **never raised**, even with HR in Z1;
  - with HR above Z1 it also **drops 0.2 km/h**, at most every 90 s, because the 2-minute α1 window needs that long to show a change;
  - it turns off only once the median α1 of a minute is above 0.80;
  - α1 is only trusted after the first 2 minutes and with a clean signal. Early in exercise and at easy effort it is not in steady state and reads low, which is why it does not slow down a warm-up or HR in Z1.
- **Cool-down:** it starts no faster than the previous step ended (when HR had brought that step down), and keeps its ramp from there without giving speed back.
- **Warm-up ramps end early** when the next step is aerobic (Z1–Z2): once HR has been at or above the top of Z1 for 5 s, the warm-up is over. Before harder steps the whole warm-up is kept.

**Timing:**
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
