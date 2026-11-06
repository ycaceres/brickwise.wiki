# NordicTrack EXP 5i protocol

Everything comes from qdomyos-zwift's `nordictrack_treadmill_exp_5i` profile ([source](https://github.com/cagnulein/qdomyos-zwift/blob/master/src/devices/proformtreadmill/proformtreadmill.cpp)), built from a real capture of an EXP 5i ([issue #2502](https://github.com/cagnulein/qdomyos-zwift/issues/2502)). The message format is in [ianchi/ifit](https://github.com/ianchi/ifit/blob/main/docs/IFIT_PROTOCOL.md). Code: [`src/devices/treadmill/nordictrack-exp5i/`](https://github.com/training-bricks/training-bricks.github.io/blob/main/src/devices/treadmill/nordictrack-exp5i).

- **Activation:** 25 packets. They include command `0x90` with a 36-byte code; without it, the treadmill ignores commands.
- **Polling:** a 6-packet cycle every 200 ms. Speed and incline are only sent on step 2.
- **Speed:** `ff 0d 02 04 02 09 04 09 02 01 01 <lo> <hi> 00 <cs>`, in km/h×100, with `cs = lo + hi + 0x11`.
- **Incline:** the same packet with `02` in byte 10, in %×100, with `cs = lo + hi + 0x12`.
- **Responses:** they arrive in several packets (`fe 02 <length> <n>`, then `00 12 …`, `01 12 …`, `ff …`). They are reassembled and decoded according to the fields the request asked for.
- **Polling cycle:**
  - The first message asks for fields 7, 11, 22, 103 and 116 (uptime, paused time…).
  - The second asks for fields 0, 1, 4, 9, 10, 12, 15, 16, 20, 21, 46, 52, 71, 75, 76 and 96. Among them are the requested and actual speed, incline, distance, pulse, mode, time and calories.
  - Its response is 50 bytes long and starts with `00 12 01 04 02 2e`, the packet qdomyos-zwift filters on.
- **Mode:** 1 idle, 2 running, 3 paused, 4 summary, 8 safety key missing, 10 warm-up.
- **Equipment info:** on connect, the firmware, serial number, model and the list of supported fields are read.
- **Limits:** on connect, the treadmill's minimum and maximum speed and incline are read (fields 27, 28, 30 and 31), and commands are clamped to them.
- **Actual speed:** on the EXP 5i (firmware 0.1.06122017.0908), field 16 is always 0. With the console running, the requested speed (field 0) is used, which the treadmill confirms in every response.
- **Speed 0:** the EXP 5i rejects it with code 4, so pausing uses Mode = 3 (as the console's pause button does).
- **Background tab:** timers run in a Web Worker, so the polling cycle does not slow down when the tab is hidden.
