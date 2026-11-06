# Threshold test and aerobic metrics

## Threshold test (α1)

The featured **Threshold test (α1)** finds your aerobic (VT1) and anaerobic (VT2) thresholds from DFA α1, without going to exhaustion. It needs a chest strap that sends RR intervals. There is a treadmill version and a bike version.

1. An 8′ warm-up jog.
2. **Ramp:** an easy jog at 75 % of threshold pace while the incline rises 1 % per minute up to 10 %. Then the speed rises by 3 % of threshold every minute. A ramp by incline is gentler than one by speed, and its steps are finer.
3. The ramp **ends by itself** once α1 stays below 0.45 for 20 s (just past VT2), or when HR gets within 2 bpm of max HR. You can also end it with ■. The log notes when α1 crosses 0.75 and 0.5.
4. A 5′ cooldown.

**Analysis** ([`src/physiology/thresholds.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/physiology/thresholds.js), after Rogers et al., 2021):
- Every α1 is paired with the mean HR and the mean flat-equivalent speed of its own 2-minute window.
- A straight line α1 = f(HR) is fitted over the α1 values between 0.3 and 1.1.
- **VT1** is where the line crosses 0.75, and **VT2** where it crosses 0.5. VT2 HR is close to LTHR.
- Speed with incline is turned into flat-equivalent speed with the ACSM running equation, v · (1 + 4.5 · grade).
- If α1 did not quite reach 0.5, VT2 is extrapolated (up to 0.1) and marked with *.

**On the bike** (*Threshold test on the bike (α1)*, on a smart trainer in ERG): after the warm-up the watts rise 5 % of FTP per minute from 50 % (about 10 W per minute with an FTP of 200 W). It ends by itself the same way as on the treadmill: α1 below 0.45 for 20 s, near max HR, or with ■. VT1 and VT2 come out in watts and bpm, from the same α1 = f(HR) line.

Results are kept in **Profile › Threshold tests**: the last 20, in this browser.
- A button there uses the latest VT2 as LTHR and threshold pace for the profile.
- This only changes the Brickwise profile. With Intervals.icu connected, also update its settings there, or **Refresh** brings its values back.
- Repeat the test every 4–6 weeks, rested and at the same time of day, to compare.

## Aerobic runs and rides: decoupling and VT1 ([#4](https://github.com/training-bricks/training-bricks.github.io/issues/4))

At the end of a **steady aerobic session**, the note and **Profile → Aerobic sessions** show the results ([`src/physiology/aerobic.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/physiology/aerobic.js)). A session counts when:
- every step that is not the warm-up or the cool-down is in Z1–Z2, and none is a test (a free session counts too);
- it has at least 20 min of steady part.

The metrics:
- **Pa:HR decoupling** (runs): how much efficiency (flat-equivalent speed ÷ HR) falls from the first half of the steady part to the second.
  - The steady part leaves out the warm-up, the cool-down, pauses, and the first 5 min of the main steps.
  - Under 5 % the aerobic base held for that pace; 5–10 % is moderate; over 10 % the pace was too much that day.
  - With HR control, HR stays flat, so the decoupling shows as the speed dropping.
  - Intervals.icu computes its own decoupling over the whole activity, so the numbers differ.
- **Pw:HR decoupling** (rides on a smart trainer): watts ÷ HR instead of flat-equivalent speed, because a trainer's speed is virtual. The steady part counts only the seconds with pedaling (≥ 20 rpm) and watts.
- **HR at VT1 of the session** (chest strap with RR): where α1 crosses 0.75 on a straight line α1 = f(HR), as in the threshold test.
  - The warm-up's rise gives the line its slope.
  - The line is fitted on the median α1 of each 3 bpm band, so the long minutes at the session's HR do not outweigh the rest.
  - It needs at least 5 bands over 15 bpm, and r² ≥ 0.6. Otherwise only the median α1 at the session's HR is shown.
- **It is an estimate, not a test:** α1 also falls with time and fatigue, and varies from day to day.
  - Profile shows the **trend**: the median VT1 of the last 5 sessions that have one, **per sport**. HR at VT1 is lower on the bike than running (2026-11-01: α1 under 0.75 from ≈ 120 bpm on the bike).
  - If the trend drifts away from your zones, repeat the threshold test or review the zones ([#41](https://github.com/training-bricks/training-bricks.github.io/issues/41)).

The last 50 runs and rides are kept in the `runs` setting.
