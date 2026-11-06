# Troubleshooting

## The Debug tab
Open the page with `?debug=true` (for example https://training-bricks.github.io/?debug=true) and go to the **Debug** tab.

1. **Look at Devices first.** The treadmill's **belt** and **mode** tell you whether the console is running, paused or missing the key. The equipment info confirms that activation got a response.
2. **Then open the Communication log,** tick **Show TX/RX packets**, and use **Download log**. The log includes:
   - every decoded response (`= {…}` lines);
   - mode changes;
   - `Accepted: {"Kph":…}` when the treadmill confirms a speed;
   - a warning with the status code when it rejects one;
   - every HR control decision, with its reason.

## The treadmill does not respond
The most likely culprit is the activation code: qdomyos-zwift captured it on a different EXP 5i. In that case you need to capture your unit's code, either with `ifit discover-activation` from the [`ifit`](https://pypi.org/project/ifit/) package, or with an Android HCI log while using the iFit app. See [NordicTrack EXP 5i protocol](NordicTrack-EXP-5i-protocol).

## The smart trainer does not take commands
Close Zwift, the trainer's own app, or any other app connected to it: only one app can control an FTMS trainer. The log shows the Control Point answers.

## A device does not reconnect
After a drop, Brickwise retries by itself. If that has not worked after 30 s, the session bar shows a **Reconnect…** button for that device: tap it and pick the device again. A device that was turned off, or a computer whose Bluetooth was off, usually needs the button. The Debug log shows every attempt (`reconnection attempt…`).

## The belt kept running after a reload
Do not count on the page to stop the belt when it closes or reloads: stop it from the console ([#61](https://github.com/training-bricks/training-bricks.github.io/issues/61)). On the next visit the Debug log has one line on how far the pause got, for example `Page closed … at 8 km/h: 1 of 2 pause packets written`. Add that line to the issue.

## The page does not load locally
Use `npm start` (`tools/serve.py`), not `python3 -m http.server`: on macOS the latter drops some module downloads. If a download still fails, the page reloads itself up to twice and then shows a notice.

## When reporting a problem
Attach the downloaded log and the session CSV. The CSV has one row per second, with the control columns (`step`, `hr_lo`, `hr_hi`, `hr_adjust`, `reason`) that explain every change. Say which version you ran: the commit is in **Configuration › Version**.
