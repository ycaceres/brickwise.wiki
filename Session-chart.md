# Session chart

A single area in the style of [Auuki](https://github.com/dvmarinoff/Auuki), on the workout page, Run and Ride ([`src/ui/session-chart.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/ui/session-chart.js), [`src/ui/chart-axes.js`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/ui/chart-axes.js), SVG with no libraries). The **?** button explains the colors.

- **In the background, the whole workout:** one block per step.
  - Width is the duration, height the target speed (or watts), color the zone.
  - The finished part is dimmed, and a vertical bar marks progress.
- **On top, the actual data:** pace, HR and incline on a run; power and HR on a ride (a trainer's speed is virtual, so it is not drawn). The lines grow as you go.
- **Axes:**
  - left: pace in min/km;
  - right: HR in bpm.
  - Both columns are shaded with each zone's color. With zones in the profile they line up: the HR scale is stretched piecewise, so the top of each HR zone lands at the height of the top of the same pace zone.
  - The current zone shows above each column.
- **Bike workouts and free rides:** the left axis is power in W, shaded by power zone, with the current power zone above it.
  - Block height is the target watts: ramps slope, steady steps sit in the middle of their range.
  - HR lines up with the power zones the same way.
  - Ticks start at 0 W. A low HR at the start may sit below it, so its line is not clipped.
- **Zone colors:** Z1 gray, Z2 blue, Z3 green, Z4 yellow, Z5 orange, Z6 red, Z7 violet.
- **Dashed lines** mark the plan: each step's HR cap (or goal) and the planned incline.
- **The α1 ribbon** under the chart colors each moment by DFA α1 (see [HR control and DFA α1](HR-control-and-DFA-alpha1)).
- **Download** (the icon next to ■): second-by-second CSV, FIT or TCX, enabled when the session ends.
