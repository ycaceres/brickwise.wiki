# Code structure

Static ES modules, no build step and no dependencies. `npm test` runs the hardware-free tests (`node --test`). Branches start from `main` and go by pull request to `release`; `main` takes pull requests from `release` only. How to add a device driver: [`src/devices/README.md`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/devices/README.md). How to add a language: [`src/i18n/README.md`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/i18n/README.md).

## Files

| File | What it does |
|---|---|
| `index.html` | The shell: sidebar, header with the device pills, footer and the startup scripts |
| `manifest.webmanifest`, `sw.js`, `icons/` | Installable app (PWA): name, colors and icons. The service worker serves the latest version from the network, and the cached copy when offline. `tools/icons.sh` renders the PNG icons from the SVGs |
| `pages/*.html` | One file per page (home, config, profile, workouts, workout, run, ride, debug) |
| `src/main.js`, `src/lib/pages.js` | Startup: loads every page in parallel, then calls each UI module's `init…()` and loads the data |
| `src/components/` | Reusable custom elements (light DOM, so `css/app.css` and the palettes apply): `bw-icon`, `bw-user-card` (Home and Profile), `bw-zone-table` (running and cycling), `bw-workout-list` (Home and library), `bw-chart` (workout page, Run and Ride), `bw-session-bar` (Run and Ride). Data goes in through properties; actions come out as bubbling events (`bw-select`, `bw-refresh`, `bw-signout`) |
| `src/state.js` | App-wide state (profile and zones, the workout picked, connected devices, account) with change events; no DOM |
| `src/ui/format.js` | UI text without the DOM (account stats, zone tables): pure functions, tested in Node |
| `src/ui/tabs.js` | Which tab or page is shown |
| `src/ui/config.js` | Configuration tab: color palette and language |
| `src/i18n/` | Interface text by language: `t()` with placeholders and plurals, `data-i18n` attributes, languages loaded on demand, English as the fallback; `format.js` formats numbers and dates in the interface language |
| `css/app.css` | Page styles |
| `src/ui/devices.js`, `src/ui/device-menu.js` | Device pills and their menus: connect, simulator, disconnect |
| `src/ui/profile.js` | Profile tab: the manual profile, the Intervals.icu account, the zones, the threshold tests and the aerobic sessions |
| `src/ui/home.js` | Home: the day's planned workouts, date and sport filter |
| `src/ui/library.js` | Training library and its filters |
| `src/ui/selection.js` | The workout picked: turns it into steps for the current zones and options, remembers library picks |
| `src/ui/workout.js` | Workout page: options, steps table, totals and preview |
| `src/ui/run.js` | Run tab: pace and incline with their + and − buttons, the treadmill's notes, pausing the belt when the page closes |
| `src/ui/ride.js` | Ride tab: power, cadence, ERG ± 5 W and resistance on a free ride, the trainer's notes |
| `src/ui/session-screen.js` | What Run and Ride share: the plan on the session's time line, the chart update, the `<bw-session-bar>` values (distance, time, HR, α1) and buttons (▶ / ⏸, ■ with its confirmation), export (CSV, TCX) and upload |
| `src/ui/confirm.js` | An in-app confirmation (a modal `<dialog>`), not the browser's `confirm()`: ■ and ▶ over an unsaved session |
| `src/ui/debug.js` | Debug tab: communication log and device state |
| `src/ui/version.js`, `version.js` | Configuration's Version card. `version.js` says `dev`; the deploy workflow writes the commit and time into the published copy |
| `src/ui/voice.js` | Voice cues: says the session's cues with the voice settings, and the voice part of Configuration |
| `src/ui/recovery.js` | The card that offers to continue or end a session left by a reload or a closed tab |
| `src/ui/zone-check.js` | The cards on Home and in Profile that warn when the HR zones disagree with VT1 |
| `src/ui/session-chart.js` | Chart of the actual data over the workout by zones (SVG, no libraries) |
| `src/ui/chart-axes.js` | The chart's left axis, one object per kind (pace for runs, power for bike workouts): zones, domain, block heights, ticks, unit, current zone, tooltip |
| `src/session/runner.js` | Runs the session: steps, device commands, samples, HR and α1 adjustments, threshold test, aerobic metrics. No DOM or UI imports: it reports through events (`change`, `tick`, `log`, `note`, `beep`, `active`, `test`, `run`), and `tick(now)` takes the clock, so it runs in Node tests |
| `src/session/policies.js` | How each sport drives its device: a run drives the treadmill (speed, incline, belt), a ride the smart trainer (power, pedaling) |
| `src/session/hr-control.js` | Adjustment by HR, per actuator (speed, incline, watts): projection, proportional correction and the α1 guard |
| `src/session/live.js` | Live device readings: speed, incline, trainer data, HR, console state, RR intervals and α1 |
| `src/session/test-history.js` | Threshold test history (newest first, 20 kept) and how a result reads |
| `src/session/run-history.js` | Aerobic run and ride history (newest first, 50 kept) and how an entry reads |
| `src/session/wake-lock.js` | Keeps the screen on during a session |
| `src/session/recovery.js` | Saves the session as it goes (IndexedDB), so a reload or a closed tab does not lose it |
| `src/session/closing.js` | Notes how far the belt's pause got when the page closed, and logs it on the next visit (#61) |
| `src/session/feedback.js` | RPE and Feel at the end of a session, sent to the activity after the upload |
| `src/session/summary.js` | The session summary for the activity description, in the interface language |
| `src/session/voice-cues.js` | What each voice cue says, from the runner's `cue` events, and which setting it belongs to |
| `src/session/zone-check.js` | Whether the HR zones agree with the VT1 estimated by α1 |
| `src/devices/reconnect.js` | Reconnection after a drop: retries with backoff while the session needs the device, and asks for a tap after 30 s |
| `src/devices/registry.js`, `src/devices/types.js` | Every device driver by kind (treadmill, trainer, HR…) and the contract they follow |
| `src/devices/ble/` | Shared Web Bluetooth helpers: GATT connect with a timeout, notifications, write queue with retries |
| `src/devices/ftms/` | What FTMS treadmills and trainers share: features, Control Point, Machine Status, and the connection (`openFtms`) |
| `src/devices/treadmill/treadmill.js`, `src/devices/trainer/trainer.js` | Base classes: modes, clamping, ERG ramps |
| `src/devices/treadmill/nordictrack-exp5i/` | The EXP 5i: Web Bluetooth driver (write queue, retries), iFit protocol packets (init and activation, polling cycle, speed and incline), and full message decoding (table from [ianchi/ifit](https://github.com/ianchi/ifit)). See [NordicTrack EXP 5i protocol](NordicTrack-EXP-5i-protocol) |
| `src/devices/treadmill/ftms/` | Generic FTMS treadmill (unit tested; **not yet tested on a real treadmill**) |
| `src/devices/trainer/ftms/` | Generic FTMS smart trainer: Indoor Bike Data, target power, resistance and simulation (tested on a Wahoo KICKR CORE) |
| `src/devices/treadmill/simulated/`, `src/devices/trainer/simulated/` | Simulators with the same interface (and simulated RR), drivers like any other (debug only) |
| `src/devices/sensors/hr-strap/` | Standard Bluetooth heart rate strap: HR, contact and RR intervals |
| `src/physiology/zones.js` | Profile, HR and pace zones, cycling power and HR zones, the HR range of each step, resolution of relative paces |
| `src/physiology/hrv.js` | RR intervals: artifact cleanup and DFA α1 |
| `src/physiology/thresholds.js` | VT1 and VT2 from the threshold test (α1 vs HR fit, flat-equivalent speed) |
| `src/physiology/ride-speed.js` | A ride's virtual speed: what the watts would hold on a flat road for the athlete's weight |
| `src/physiology/aerobic.js` | Steady aerobic runs and rides: Pa:HR / Pw:HR decoupling, HR at VT1 from α1 and its trend per sport |
| `src/workouts/steps.js` | Turns the Intervals.icu `workout_doc` into steps (the shared walk: repeats, labels, durations, incline). Targets are the plan as written; the session clamps what it sends to the device |
| `src/workouts/run.js`, `src/workouts/ride.js` | Step targets per sport: speed and HR caps or targets for running, watts, power zones and HR for cycling |
| `src/workouts/format.js` | Pace and duration formatting |
| `src/workouts/info.js` | A workout's approximate length, and whether HR can steer it |
| `src/workouts/library.js` | Turns `data/library.json` into workouts for every duration and level |
| `data/library.json` | The workout library (data, edited by hand). See [Workout library format](Workout-library-format) |
| `src/export/fit.js` | Builds the FIT activity with no dependencies: one lap per step, RR intervals, indoor sub-sport, calories on rides. It is what goes to Intervals.icu |
| `src/export/tcx.js`, `src/export/csv.js` | Build the session TCX and CSV |
| `src/export/altitude.js` | Altitude climbed at each sample (distance × incline), shared by FIT and TCX |
| `src/services/intervals.js` | Intervals.icu API calls from the browser: workouts, zones, wellness and activity upload, with the API key stored in the browser |
| `src/lib/timer.js` | Timers in a Web Worker, which keep running with the tab in the background |
| `src/lib/settings.js`, `src/lib/storage.js` | Every stored setting in one list (see below), and the raw `localStorage` access behind it |
| `src/lib/events.js` | Tiny event emitter used by the app state and the session |
| `src/lib/dom.js`, `src/lib/sound.js` | DOM helpers and beeps |
| `src/lib/speech.js` | Says short sentences one at a time with `speechSynthesis`, dropping any that waited too long |
| `src/lib/idb.js` | A minimal key-value store on IndexedDB, for the saved session |
| `src/lib/log-buffer.js` | Caps the Debug log: when it is full, old Bluetooth traffic goes first |
| `tools/serve.py` | Static server for local development (not deployed) |
| `.github/workflows/` | `test.yml` runs the tests on every pull request; `deploy.yml` tests and publishes to GitHub Pages on every push to `main`; `from-release.yml` lets `main` take pull requests from `release` only |
| `.github/dependabot.yml` | Monthly updates of the workflows' actions, as pull requests to `release` |
| `tests/` | Hardware-free tests by area (`*.test.mjs`, shared data in `fixtures.mjs`, session harness in `tests/session/`) |

## Stored settings

Everything the app keeps in the browser is listed in [`src/lib/settings.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/lib/settings.js), and saved with the `brickwise.` prefix. Nothing is sent anywhere, except the API key to Intervals.icu.

| Setting | What |
|---|---|
| `closing` | How far the belt's pause got when the page last closed |
| `uploadSummary`, `voice`, `zoneCheck` | Session summary on or off, voice cue settings, zone warnings dismissed per sport |
| `profile`, `athlete`, `wellness`, `tests`, `runs` | Threshold pace / LTHR / max HR and cycling settings, the Intervals.icu account, the latest wellness, the threshold test history, the aerobic run and ride history |
| `tab`, `workout`, `libFilter`, `homeSport`, `lastDevice` | Last tab, last library workout, library filters, Home sport filter, last device |
| `theme`, `lang` | Color palette and language |
| `intervalsKey` | The Intervals.icu API key (**secret**: never logged or shown) |
| `loadRetry` | Retries when app files fail to download (this visit only) |
