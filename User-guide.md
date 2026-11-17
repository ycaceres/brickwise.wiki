# User guide

How to use [Brickwise](https://training-bricks.github.io/) day to day. Installation, deployment and the Intervals.icu API key are in the [README](https://github.com/training-bricks/training-bricks.github.io#readme).

## Navigation

The page has a vertical bar of icons on the left:
- at the top, **Home** and **Training library**;
- at the bottom, **Configuration** and **User profile**;
- between them, contextual buttons: **Run** for treadmill workouts, **Ride** for bike workouts on a smart trainer, and **Debug**.

Run and Ride have the same shape: the chart, a bar with the session buttons, and the controls of their device. The first visit opens on Home; after that, on the last tab used.

- **Home (house):**
  - your Intervals.icu account (name, city, weight, sleep, resting HR, HRV);
  - the runs and rides planned for a day, filtered by sport.
- **Workout page** (no button): opens when you pick a workout in Home or the library; the sidebar leads back.
- **Profile (person):** works like a sign-in.
  - Signed out, you either paste your Intervals.icu API key and press **Sign in**, or enter threshold pace, LTHR and max HR by hand. Without LTHR it is estimated as 91 % of max HR.
  - Signed in, you see:
    - your Intervals.icu name, photo and city;
    - your key data: threshold pace, LTHR, max HR, resting HR and weight;
    - the running and cycling zone tables;
    - the threshold tests and the aerobic sessions;
    - **Refresh** and **Sign out**.
  - Signing out deletes the key and keeps the data as a manual profile.
- **Training library (clipboard):** the [library](https://github.com/training-bricks/training-bricks.github.io/blob/main/data/library.json), with three dropdowns to filter by duration (30, 45 or 60 min), type and level (1–5).
  - Workouts are in % of threshold pace (or FTP) and zones, so they adapt to the profile. Intervals workouts also use the profile's threshold when their steps are in % or zones.
  - On the workout page you choose the pace within the zone, the base incline, and whether speed (or watts) is adjusted by HR.
- **Run (runner):**
  - a bar with distance, time, HR and α1;
  - the buttons ▶ start (⏸ pause while the session runs), ⏭ skip step, ■ finish, download (CSV, FIT or TCX) and upload to Intervals.icu;
  - the workout intensity, 70–120 % (see [During a session](#during-a-session));
  - incline and pace with their + and − buttons (0.5 % and 0.5 km/h);
  - below, a line with the session status and the chart.
- **Ride (bike):**
  - the same bar (`<bw-session-bar>`, shared with Run);
  - power (ERG target ± 5 W) and cadence;
  - on a free ride, resistance ± 5 % by hand: the line under the cadence then shows the resistance.
- **Debug (bug):** only shows when the page is opened with `?debug=true`. It has the device state and the communication log.

**Configuration** has:
- the color palette: System, Light, Dark, Monochrome, Vivid;
- the language: System (the browser's), English, Spanish or French;
- **Voice cues** (off by default): which cues to say, the volume, and a button to try them;
- **Uploads:** whether the session summary goes into the activity description;
- **Version:** the commit the page is running, and when it was published (`dev` when run locally).

Palette and language are kept in `localStorage` (`brickwise.theme`, `brickwise.lang`). The palette changes only the app chrome: chart and training zone colors are the same in every palette.

## Running on the treadmill

1. Turn on the treadmill and attach the safety key. On the **Run** tab, press the **Treadmill** pill at the top and choose **Connect treadmill**. A NordicTrack shows up as `I_TL…`, and activation takes ~10 s.
2. Optional: press the **HRM** pill to connect any standard Bluetooth heart rate monitor. α1 needs a chest strap that sends RR intervals.
3. Pick the workout in **Home** or the **Training library**. On its page, press ▶ (top right, next to its name) to go to **Run**.
4. Press **▶ (start)**, then **START on the console**. The workout begins when the belt moves, pauses when it stops for more than 2 s, and resumes when it moves again. **⏸** slows the belt down and pauses it; START on the console resumes.
5. When done, you can give the session an RPE (1–10) and a Feel (1–5); both are optional. Then use the **upload to Intervals.icu** icon (needs the API key) or the **download** icon (CSV, FIT or TCX).
   - The upload is a FIT file: one lap per step, RR intervals with a chest strap, and a treadmill sub-sport. RPE and Feel go to the activity, and a session summary to its description, unless it is turned off in Configuration.
   - Library workouts are uploaded unpaired.

**Steps that need a note:**
- A run step written with power targets (an athlete whose default target is power) gets a speed: a power zone becomes the pace zone in the same position, and % of FTP the same % of threshold pace. Absolute watts leave the step free.
- A step whose name says walk or recovery (walk, recover, camin, recup, récup, march) and that is not a ramp starts at 3 km/h when its speed comes from a zone or a percentage. A pace written in the workout is kept. The next walk starts where the last one ended, changes on the console included.

## Riding on a smart trainer

Bike workouts (Intervals.icu rides and the library's bike types) run on the **Ride** page. Any smart trainer that speaks Bluetooth **FTMS** works: Wahoo KICKR, Elite, Saris, Zwift Hub, recent Tacx… Close Zwift or the trainer's app first: only one app can control it. Tested on a Wahoo KICKR CORE ([#7](https://github.com/training-bricks/training-bricks.github.io/issues/7)).

1. On **Ride**, press the **Trainer** pill → **Connect smart trainer**. Press the **HRM** pill for a strap.
2. Pick a bike workout in Home or the library (or none, for a free ride) and press **▶ (start)**.
3. Start pedaling: the session begins above 20 rpm, and pauses after 2 s below that.
4. In **ERG** the trainer holds each step's watts. A change is spread over 2.5 s, so a big jump does not stall the legs. Steps shorter than 20 s ramp in 1 s, so a short effort is not spent ramping.
   - During a workout, **+ / −** shift the step by 5 W.
   - On a free ride they set the target directly (from 100 W if you are not pedaling yet).
5. **⏸** releases the trainer and holds the session, even while you pedal; ▶, or stopping and pedaling again, resumes it with the step's watts. **■** pauses and asks before ending the session and releasing the trainer. Download or upload as on Run: the FIT is a virtual ride with power and cadence on every point.

**Speed, distance and calories:** a trainer in ERG reports its flywheel speed, which follows cadence, not power. Brickwise shows instead the speed the watts would hold on a flat road, without wind, for your Intervals.icu weight (75 kg without one). Distance comes from that speed, and calories are the kJ of work, about the same number in kcal.

With **Adjust watts by HR** on the workout page, the watts follow HR: see [HR control and DFA α1](HR-control-and-DFA-alpha1#watts-by-hr-hr-controlled-erg).

On iPhone or iPad, Web Bluetooth needs a browser like Bluefy.

## During a session

- **Intensity:** the session bar scales the whole workout from 70 to 120 %. It shows on the chart and in the CSV. Cool-downs never go above 100 %.
- **Voice cues** (Configuration, off by default), in the interface language:
  - the next step 10 s before it, with its pace said in words;
  - a 3-2-1 countdown instead of the beeps;
  - HR control changes and the α1 guard, and when HR has taken all it may from a step;
  - pause, resume and end;
  - connection lost and back.
- **Pause and finish:**
  - ⏸ pauses the session by hand: on a treadmill the belt slows down 0.5 km/h every 2 s and pauses, and the session stays paused until START on the console; on a trainer the load is released, and ▶ resumes;
  - ■ pauses first and asks: **End** cannot be undone (the session can be downloaded or uploaded, not continued), while **Keep it paused** leaves it as ⏸ would;
  - ▶ after a finished session that was not uploaded or downloaded asks before discarding it.
- **Reconnection:** after a Bluetooth drop, the treadmill, the trainer and the strap are retried with growing waits for as long as the session needs them. After 30 s without success the session bar shows **Reconnect the treadmill**, **Reconnect the trainer** or **Reconnect the strap**: tap it to choose the device again. The target is sent again only once the belt or the pedals move. A device that was really turned off, or a computer whose Bluetooth was off, usually needs the button (2026-11-06).
- **After a reload or a closed tab:** the session is saved in the browser as it goes. On the next visit, a card offers to **Continue** it, paused, after connecting the device again, or to end it there and still export or upload it.
- **Zone check:** when the VT1 that α1 estimates disagrees with your HR zones, a card on Home and in Profile says so, with a link to the Intervals.icu settings. It only warns; HR control does not change.

## Simulators

The Treadmill and Trainer pill menus offer simulators, only with `?debug=true`. They test everything without hardware, including a simulated HR (with RR) when no strap is connected. The trainer simulator starts pedaling from its pill menu.

## See also
- [Session chart](Session-chart)
- [HR control and DFA α1](HR-control-and-DFA-alpha1)
- [Threshold test and aerobic metrics](Threshold-test-and-aerobic-metrics)
- [Workout library format](Workout-library-format)
- [Troubleshooting](Troubleshooting)
