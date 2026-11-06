# Competitive analysis and improvements

*November 2, 2026. Based on public sources:*
- *repositories;*
- *the forums of Intervals.icu, Zwift, TrainerRoad, TrainerDay and Slowtwitch;*
- *reviews (DC Rainmaker, the5krunner, RoadTrailRun, BikeRadar, Cyclists Hub, TechRadar);*
- *vendor pages.*

*Competitor features are as described by those sources. They were not tested hands-on, and vendor claims are marked as such. All sources are at the end.*

**Contents**
1. [What Brickwise does today](#1-what-brickwise-does-today)
2. [The landscape](#2-the-landscape)
3. [What users ask for and complain about](#3-what-users-ask-for-and-complain-about)
4. [Where Brickwise stands out](#4-where-brickwise-stands-out)
5. [Improvements](#5-improvements)
6. [Suggested order](#6-suggested-order)
7. [Sources](#7-sources)

## 1. What Brickwise does today

| Area | Features |
|---|---|
| Platform | Static PWA, no build step, no server. Web Bluetooth (Chrome, Edge; Bluefy on iOS). Installable and offline. en/es/fr, light/dark themes. |
| Devices | NordicTrack EXP 5i (proprietary protocol), generic FTMS treadmill (https://github.com/training-bricks/training-bricks.github.io/issues/26), generic FTMS smart trainer (https://github.com/training-bricks/training-bricks.github.io/issues/7, tested on a Wahoo KICKR CORE). HR strap with RR intervals. Simulated treadmill and trainer (`?debug=true`). |
| Workouts | Intervals.icu calendar (today's planned workouts). Built-in library: 214 run and ride recipes in 3 durations × 5 levels, plus featured workouts. Free sessions. |
| Control | Pace or ERG targets per step, ramps, ±0.5 km/h or ±5 W per step. **HR control** of the treadmill speed and the trainer watts (https://github.com/training-bricks/training-bricks.github.io/issues/8, https://github.com/training-bricks/training-bricks.github.io/issues/10): projection, deadbands, spacing, rise caps. **DFA α1 guard** (no rises under 0.75, drops). Cool-down from the last speed or watts. Gentle stop of the belt. Auto-pause and resume (belt stopped, or 2 s without pedaling). |
| Physiology | Live DFA α1 with artifact filtering. α1 ramp test on the treadmill (VT1 / VT2). Aerobic metrics after steady Z1–Z2 sessions (https://github.com/training-bricks/training-bricks.github.io/issues/4): Pa:HR (runs) and Pw:HR (rides) decoupling, VT1 by α1, with a trend per sport. |
| Output | Live chart with zones, plan blocks, HR and α1 ribbon. Second-by-second CSV with the reasons for every control change. TCX (Running / Biking with watts and cadence). Upload to Intervals.icu. |

## 2. The landscape

| Product | Kind | Notable features (what Brickwise lacks) |
|---|---|---|
| **TrainerRoad** | Paid, cycling-first | Adaptive Training: plans adapt using a post-workout survey of effort. PowerMatch: the bike's power meter drives the trainer. Workout intensity scaling. Huge workout library. |
| **Zwift** | Paid, cycling and running | Virtual worlds, social and racing. ERG *bailout* when the rider stops pedaling. Intensity scaling. Smart treadmill speed and incline control. Strava and Garmin sync. Footpod pace (much complained about, see §3). |
| **TrainerDay** | Free / paid | **HR+ mode**: power adjusted gradually to hold an HR zone, aimed at Z2 (vendor description). **Mixed-mode workouts**: ERG, slope, resistance and HR per segment. Workout editor. Intervals.icu integration. |
| **Wahoo SYSTM / KICKR RUN** | Paid, multi-sport | Structured runs with automatic pace and grade on the KICKR RUN, nudge paddles to fine-tune pace. RPE scale when there is no power. Workouts sent to Wahoo head units. Uploads to Strava, Garmin Connect, TrainingPeaks, Final Surge and Today's Plan. |
| **iFit ActivePulse** (NordicTrack, ProForm) | Paid, treadmill | Speeds the treadmill up or down to hold an HR zone, on iFit classes only (not manual workouts). Max HR from the profile or a test (vendor description). |
| **QZ (qdomyos-zwift)** | Paid app, open source | Bridge: rebroadcasts the machine as an FTMS device to Zwift or Peloton, and HR as a separate service. Auto speed and incline from Peloton classes. "Auto follow workout based on HR". Intervals.icu planned workouts in, activities out. Apple Watch. Virtual gearing. |
| **Kinomap / Rouvy / FulGaz** | Paid, video routes | Route video with automatic incline (and pace on some treadmills) over FTMS. Some brands do not let Kinomap control the speed, for safety. RUNN sensor for non-FTMS treadmills. |
| **MyWhoosh** | Free | 700+ workouts, 39 plans, workout builder, ERG. Strava, TrainerDay, TrainingPeaks and Today's Plan integrations (v5.7, 2026). |
| **Auuki** (formerly Flux) | Free, open source, **web app** | The closest architecture to Brickwise: static PWA, Web Bluetooth, Web Components, no dependencies. .zwo workouts, .fit courses, ERG, slope and resistance, FTMS and FE-C over BLE. No iOS in the browser: the developer is building native apps. |
| **RideWatts** | Free, beta (iOS, macOS, Android) | Intervals.icu workout to trainer in one tap. Keeps recording in the background. Sends power rises early so the trainer has time to ramp. Releases to resistance mode when ERG is off. Settings from Intervals. |
| **BreakAway** | Free with ads (iOS) | Intervals.icu workout of the day, or the whole week. Pairs planned with completed workouts. Power ramps. Workout cues from Intervals. |
| **FatMaxxer / HRV Logger / alphaHRV** | α1 tools | Live DFA α1 with the Polar H10 (FatMaxxer on Android, HRV Logger on both platforms, alphaHRV as a Garmin data field). They display α1; they **do not control** any machine. |
| **tp2intervals** | Open source | Copies TrainerRoad and TrainingPeaks workouts and plans to Intervals.icu. No ramp steps. |

## 3. What users ask for and complain about

- **HR-controlled ERG for Z2 is a long-standing request.**
  - Zwift forum threads have asked for it for more than 10 years: "ERG should adjust wattage to keep me in zone 2", "ERG mode should be like cruise control". There is no official response or shipped feature.
  - TrainerRoad's "perfect Z2" request remains unanswered, with users replying that power alone is enough.
  - TrainerDay's HR+ has transition bugs, reported in its forum. Switching from ERG to HR+ after a hard segment computed a 220 bpm target. An HR segment after an ERG one started from the previous HR segment's watts.
- **ERG "spiral of death"** at low cadence.
  - TrainerRoad users request a resistance cut-out below ~50 rpm.
  - Zwift's answer is *bailout* (neutral resistance) when the rider stops.
  - A Zwift thread reports a KICKR CORE stuck at 40–50 W after stopping in ERG.
  - After a pause, ERG does not always re-engage.
- **Treadmill pace accuracy.**
  - It is the most repeated complaint in Zwift running: the footpod disagrees with the treadmill, needs repeated calibration, and shows speed spikes.
  - Zwift's own article recommends smart treadmills that send their speed.
  - Even treadmills report a speed that differs from the real belt speed.
- **Intervals.icu workouts on a treadmill:**
  - users look for apps that accept them, and are pointed to QZ;
  - HR-target steps start at a fixed 1 mph, because Intervals sends no starting speed.
- **Connection drops** and recording when the app is in the background are the main reliability topics. RideWatts lists background recording as a feature.
- **α1 quality:** the Polar H10 is the reference strap, and readings with more than ~5 % artifacts are unreliable. Polar watches do not share in-activity HRV with third-party apps.
- **iOS:** browsers on iOS have no Web Bluetooth. Auuki moved to native apps for it.

## 4. Where Brickwise stands out

1. **HR control with a DFA α1 guard, on both the treadmill and the trainer.**
   - No other product found drives a machine from α1.
   - The HR-controlled products (iFit ActivePulse, TrainerDay HR+, QZ) use HR alone.
   - Brickwise also writes the reason for every change in the CSV, and handles the transitions that TrainerDay users report as broken: cool-down from the last value, no rises before α1 is trusted, drops spaced out.
2. **Intervals.icu HR-target steps on a treadmill start at a sensible speed**, estimated from the zones. Users of other apps report a fixed 1 mph start.
3. **Aerobic metrics per session** (Pa:HR / Pw:HR, VT1 by α1, trend per sport), computed live from the machine. Elsewhere this is post-hoc, in Intervals.icu or AI Endurance.
4. **No install, no account, no server.** It is free and open, like Auuki, but it is the only one of these with treadmills.
5. **Treadmill and trainer in one app**, which makes the *brick* (bike then run) indoors possible ([#42](https://github.com/training-bricks/training-bricks.github.io/issues/42)).

## 5. Improvements

> **Status, 2026-11-06:** the high-priority items #33–#41 shipped in [PR #53](https://github.com/training-bricks/training-bricks.github.io/pull/53), with follow-ups in #62–#69. Some acceptance criteria still wait for real hardware; each issue says what is left. The rest of this page is the analysis as of 2026-11-02.

### High priority (high value, low or medium effort)

| # | Issue | What | Why (evidence) |
|---|---|---|---|
| 1 | [#33](https://github.com/training-bricks/training-bricks.github.io/issues/33) | **FIT export:** one lap per step, RR intervals (`hrv` messages), indoor or virtual sub-sport | Fixes the "Cycling" instead of "VirtualRide" import (https://github.com/training-bricks/training-bricks.github.io/issues/7). Intervals pairs the intervals with the plan and computes its own HRV / α1. Native format of Garmin, Strava and TrainingPeaks; what SYSTM, TrainerRoad, Zwift and QZ upload. |
| 2 | [#34](https://github.com/training-bricks/training-bricks.github.io/issues/34) | **RPE and Feel at the end**, sent to the Intervals.icu activity | The basis of TrainerRoad's Adaptive Training and of Intervals' load and wellness views. Cheap. |
| 3 | [#35](https://github.com/training-bricks/training-bricks.github.io/issues/35) | **Session summary in the activity description** | Pa:HR, VT1, HR control actions, pauses. Open item of https://github.com/training-bricks/training-bricks.github.io/issues/4. |
| 4 | [#36](https://github.com/training-bricks/training-bricks.github.io/issues/36) | **Recover the session after a reload or a closed tab** (IndexedDB) | A web app cannot record in the background (RideWatts' native strength). Today a reload loses the session. |
| 5 | [#37](https://github.com/training-bricks/training-bricks.github.io/issues/37) | **Automatic reconnection** of the trainer, treadmill and strap mid-session | Drops are among the most common complaints in every forum. |
| 6 | [#38](https://github.com/training-bricks/training-bricks.github.io/issues/38) | **Voice cues** (next step, countdown, HR control changes) in en/es/fr | Common in other apps; today only beeps. Safer on a treadmill. |
| 7 | [#39](https://github.com/training-bricks/training-bricks.github.io/issues/39) | **Global intensity scaling** (90–110 %) | TrainerRoad and Zwift. Today ± applies to one step only. |
| 8 | [#40](https://github.com/training-bricks/training-bricks.github.io/issues/40) | **α1 threshold test on the bike** (second half of https://github.com/training-bricks/training-bricks.github.io/issues/8) | Real rides on 2026-11-01 showed VT1 ≈ 120 bpm on the bike, against Z2 at 130. |
| 9 | [#41](https://github.com/training-bricks/training-bricks.github.io/issues/41) | **Warn when the HR zones disagree with the VT1 by α1** | Uses data Brickwise already has. Prevents HR-controlled Z2 from drifting into Z3. |

### Medium priority

| # | Issue | What | Why (evidence) |
|---|---|---|---|
| 10 | [#42](https://github.com/training-bricks/training-bricks.github.io/issues/42) | **Brick sessions:** trainer then treadmill in one session, with a T2 timer | The app's name. No competitor found does it indoors. |
| 11 | [#43](https://github.com/training-bricks/training-bricks.github.io/issues/43) | **Treadmill speed calibration with a footpod**, per treadmill | The number one complaint in Zwift running. It affects pace, distance, HR control and Pa:HR. |
| 12 | [#44](https://github.com/training-bricks/training-bricks.github.io/issues/44) | **Running power (Stryd) and treadmill control by power** | Fixes https://github.com/training-bricks/training-bricks.github.io/issues/31. Power reacts faster than HR. |
| 13 | [#45](https://github.com/training-bricks/training-bricks.github.io/issues/45) | **Mixed control modes** (ERG / resistance / slope / HR) and **cadence targets** | TrainerDay's mixed-mode workouts. Intervals' cadence targets are ignored today. |
| 14 | [#46](https://github.com/training-bricks/training-bricks.github.io/issues/46) | **ERG soft resume** (release on low cadence, ramp back) | The most repeated ERG complaint. Deferred by the owner on 2026-11-01; low priority. |
| 15 | [#47](https://github.com/training-bricks/training-bricks.github.io/issues/47) | **Weekly calendar and completed workouts** | BreakAway and RideWatts. Today only the day is shown. |
| 16 | [#48](https://github.com/training-bricks/training-bricks.github.io/issues/48) | **Morning wellness** (HRV, resting HR) suggests an easier session | Wellness is already downloaded and unused. |
| 17 | [#49](https://github.com/training-bricks/training-bricks.github.io/issues/49) | **α1 quality** in the exports and on the VT1 estimates | The ~5 % artifact limit (FatMaxxer and the α1 literature). Noisy sessions should not weigh in the trend. |
| 18 | [#50](https://github.com/training-bricks/training-bricks.github.io/issues/50) | **Safety:** a max HR cap for every session, and explicit behavior when HR is lost | Today the max HR stop only applies to test steps, and losing HR silently freezes HR control. iFit and QZ drive machines from HR too. |
| 19 | [#51](https://github.com/training-bricks/training-bricks.github.io/issues/51) | **Big-screen mode and keyboard shortcuts** | The screen is 1–2 m away on a treadmill or trainer. Zwift and TrainerRoad have shortcuts. |

### Low priority or large (no issue yet)

| # | What | Note |
|---|---|---|
| 20 | Grade simulation from GPX, Power Match, FE-C | Already https://github.com/training-bricks/training-bricks.github.io/issues/5 and https://github.com/training-bricks/training-bricks.github.io/issues/9. Needs hardware. |
| 21 | Workout builder and push to the Intervals.icu calendar | Intervals' own builder is good. Little gain. |
| 22 | Records and weekly summary (best 20 min power, best paces) | Motivation without social features. |
| 23 | iOS without Bluefy | iOS browsers have no Web Bluetooth. Needs a native wrapper (e.g. Capacitor), as Auuki went native. |
| 24 | Rebroadcast the machine to a Garmin watch or to Zwift (like QZ) | **Not possible from a browser:** Web Bluetooth cannot advertise. The FIT export ([#33](https://github.com/training-bricks/training-bricks.github.io/issues/33)) covers the need to have the activity on Garmin. |
| 25 | Direct upload to Strava | Needs a server to keep the OAuth client secret, which a static app cannot have. Intervals.icu cannot forward to Strava (Strava API terms). Manual FIT upload meanwhile. |
| 26 | Automated end-to-end tests with Chrome's Bluetooth emulation, or a real-Bluetooth fake treadmill | Protects what was verified on hardware. |

## 6. Suggested order
1. **[#33](https://github.com/training-bricks/training-bricks.github.io/issues/33), [#34](https://github.com/training-bricks/training-bricks.github.io/issues/34), [#35](https://github.com/training-bricks/training-bricks.github.io/issues/35):** better data in Intervals.icu for every session. Closes open items of https://github.com/training-bricks/training-bricks.github.io/issues/4 and https://github.com/training-bricks/training-bricks.github.io/issues/7.
2. **[#36](https://github.com/training-bricks/training-bricks.github.io/issues/36), [#37](https://github.com/training-bricks/training-bricks.github.io/issues/37), [#38](https://github.com/training-bricks/training-bricks.github.io/issues/38):** a real session is not lost, and does not need the screen.
3. **[#40](https://github.com/training-bricks/training-bricks.github.io/issues/40), [#41](https://github.com/training-bricks/training-bricks.github.io/issues/41):** strengthen what only Brickwise does (α1).
4. **[#42](https://github.com/training-bricks/training-bricks.github.io/issues/42) (brick sessions):** the largest product differentiator.

## 7. Sources

**HR-controlled training**
- TrainerDay: [control modes (ERG, slope, resistance, HR)](https://home.trainerday.com/blog/understanding-control-modes-erg-slope-resistance-and-hr-in-trainerday) · [target modes guide](https://blog.trainerday.com/guide-to-target-modes-power-hr-slope-feel) · [Zone 2 with HR+](https://trainerday.com/blog/the-ultimate-way-zone-2-training) · [mixed-mode workouts](https://home.trainerday.com/blog/enhancing-indoor-cycling-with-mixed-mode-workouts) · [forum: HR targets after ERG segments](https://forums.trainerday.com/t/solved-hr-targets-not-working-after-erg-segments-in-custom-workouts/68935?page=3)
- iFit: [introducing ActivePulse and SmartAdjust](https://www.ifit.com/blog/move/introducing-activepulse-and-smartadjust) · [NordicTrack: iFit ActivePulse](https://www.nordictrack.com/blog/ifit-activepulse)
- Zwift forums: [workouts request (HR zones in ERG)](https://forums.zwift.com/t/workouts-request/652728) · [heart rate training](https://forums.zwift.com/t/heart-rate-training/55855) · [ERG mode should be like cruise control](https://forums.zwift.com/t/erg-mode-should-be-like-cruise-control/669768) · [zone-capped ERG](https://forums.zwift.com/t/zone-capped-erg-mode-free-riding-within-a-power-zone/665655)
- TrainerRoad forum: [feature request, perfect Z2 training](https://www.trainerroad.com/forum/t/feature-request-new-way-to-do-perfect-z2-training/79229)

**ERG behavior**
- [Spiral of death workarounds (TrainerRoad)](https://www.trainerroad.com/forum/t/any-work-around-for-the-spiral-of-death-when-cadence-drops/105662) · [ERG resistance cut-out request (TrainerRoad)](https://www.trainerroad.com/forum/t/erg-resistance-cutout-to-prevent-spiral-of-death-at-low-cadence-feature-request/20059) · [KICKR CORE stuck after stopping in ERG (Zwift)](https://forums.zwift.com/t/kickr-core-gets-stuck-at-40-50-w-after-stopping-in-erg-disabling-zwift-click-virtual-shifting-fixes-it/670644) · [Wahoo: guide to ERG mode](https://support.wahoofitness.com/hc/en-us/articles/4402565516946) · [BikeRadar: ERG mode explained](https://www.bikeradar.com/advice/fitness-and-training/getting-the-most-out-of-erg-mode-on-zwift)
- [Power Match and ERG (TrainerRoad forum)](https://www.trainerroad.com/forum/t/power-match-and-erg-mode/2632) · [TrainerRoad mobile app and PowerMatch 2.0](https://www.trainerroad.com/blog/?p=68622) · [Cora Health: TrainerRoad comparison (a competitor)](https://www.corahealth.app/compare/trainerroad)

**Treadmills**
- [Zwift: smart treadmills vs footpods](https://www.zwift.com/us/news/19339-smart-treadmills-vs-footpods) · [inaccurate running speed](https://forums.zwift.com/t/inaccurate-running-speed/3870) · [pace accuracy with a Garmin footpod](https://forums.zwift.com/t/pace-accuracy-issue-w-garmin-footpod/225695)
- [Treadmill that accepts Intervals workouts (Intervals forum)](https://forum.intervals.icu/t/treadmill-that-will-accept-intervals-workouts-as-training-plans/118156)
- [QZ explained (the5krunner)](https://the5krunner.com/2026/05/07/qz-qdomyos-zwift-app/) · [QZ and Intervals.icu (forum)](https://forum.intervals.icu/t/qz-qdomyos-zwift-intervals-icu-full-workout-integration-is-here/116804) · [QZ on the App Store](https://apps.apple.com/us/app/qz-qdomyos-zwift/id1543684531?uo=4)
- [Kinomap and Spirit Fitness](https://spiritfitness.com/kinomap) · [Kinomap: RUNN sensor](https://support.kinomap.com/hc/en-us/articles/360037591271-How-to-add-the-RUNN-sensor)
- [Wahoo KICKR RUN in-depth review (RoadTrailRun)](https://www.roadtrailrun.com/2026/04/wahoo-kickr-run-in-depth-test-review.html) · [DC Rainmaker: KICKR RUN questions](https://dcrainmaker.com/2024/01/wahoo-kickr-treadmill.html) · [Wahoo: planned workout mode (run)](https://support.wahoofitness.com/hc/en-us/articles/20803826763410)
- [RunBridge for Garmin](https://the5krunner.com/2026/03/03/runbridge-garmin-treadmill/) · [Garmin Virtual Run](https://www.garmin.com/en-US/blog/fitness/virtual-run-feature-for-at-home-training/) · [FTMS workout app for Wear OS (Intervals forum)](https://forum.intervals.icu/t/ftms-workout-app-for-android-wear-os/112806)

**Intervals.icu apps**
- [RideWatts beta](https://forum.intervals.icu/t/seeking-beta-testers-for-an-intervals-icu-trainer-control-app/132331) · [page 2](https://forum.intervals.icu/t/seeking-beta-testers-for-an-intervals-icu-trainer-control-app/132331?page=2) · [apps for a smart trainer](https://forum.intervals.icu/t/apps-for-smart-trainer/19354.md)
- [BreakAway](https://forum.intervals.icu/t/breakaway-indoor-training-app-now-with-intervals-icu-calendar-integration-workout-of-the-day/4950/26) · [indoor training app summary](https://forum.intervals.icu/t/indoor-training-app-summary/22448/6)
- [Auuki / Flux (GitHub)](https://github.com/dvmarinoff/Flux) · [Auuki and Intervals.icu (forum)](https://forum.intervals.icu/t/auuki-com-intervals-icu-integration/87105?page=3) · [tp2intervals (GitHub)](https://github.com/freekode/tp2intervals)

**Platforms and reviews**
- [MyWhoosh review (Cyclists Hub)](https://www.cyclistshub.com/mywhoosh-review) · [MyWhoosh 5.7](https://www.bike-magazin.de/en/training/fitness/mywhoosh-5-7-updates-free-training-now-also-with-strava-trainerday-and-bikecontrol/) · [Zwift alternatives (Cyclingnews)](https://www.cyclingnews.com/features/zwift-alternatives/) · [Zwift vs Wahoo SYSTM (Cyclists Hub)](https://www.cyclistshub.com/zwift-vs-wahoo-systm/)
- [Wahoo SYSTM guide (BikeRadar)](https://www.bikeradar.com/advice/buyers-guides/wahoo-systm-guide/) · [SYSTM RPE scale](https://support.wahoofitness.com/hc/en-us/articles/4405354850834)

**DFA α1**
- [FatMaxxer (GitHub)](https://github.com/IanPeake/FatMaxxer) · [FatMaxxer review](http://www.muscleoxygentraining.com/2021/06/fatmaxxer-new-app-for-real-time-dfa-a1.html) · [HRV Logger](https://www.hrv4training.com/blog2/heart-rate-variability-hrv-logger-for-android) · [AI Endurance: DFA α1 apps](https://aiendurance.com/blog/dfa-alpha-1-app-to-track-your-heart-rate-variability-thresholds) · [DFA α1 setups compared](https://www.thefitfuturist.com/en/training-analysis/dfa-alpha-1-setup-garmin-apple-watch-chest-strap/)
