# Eye-Strain & Posture Buddy

A single-file web app that uses your webcam to track how often you blink and how you sit, and alerts you when you start to strain. It is a browser port of the original Python/OpenCV script (`eye_buddy.py`).

Everything runs locally in your browser. No video is recorded, uploaded or sent anywhere.

## Features

- **Start page** with a short walkthrough and a preview of the position you'll be asked to hold.
- **Automatic calibration:** a dashed oval appears over your camera feed. Fit your face inside it and hold still for 3 seconds. Live hints guide you ("Move back a little", "Centre your face", "Level your head").
- **Target box:** after calibration, a faint dashed box stays on screen showing your good-posture position.
- **Blink tracking:** counts total blinks and a rolling blinks-per-minute rate over the last 60 seconds.
- **Posture checks:** detects sitting too close, slouching and head tilt compared with your calibrated position.
- **Alerts:**
  - Slouching plays a slap sound after 2 seconds (repeats at most every 8 seconds).
  - Sitting too close for 4 seconds, or a low blink rate, plays a beep (at most every 25 seconds).
- **Session log:** a row is recorded every 10 seconds and can be downloaded as `session_log.csv`.
- **Session summary:** duration, total blinks, average blinks/min and good-posture score.

## How to run

1. Save `eye_buddy.html` anywhere on your computer.
2. Open it in a current version of Chrome, Edge or Firefox (double-click is fine).
3. Click **Start session** and allow camera access when asked.
4. Fit your face in the dashed oval and hold still until the countdown finishes.
5. Work as normal. Click **Stop & summary** (or press **Q**) when you're done.

**Requirements:** a webcam, sound turned on, and an internet connection (the face-tracking model, its runtime and the slap sound are loaded online).

## Controls

| Control | Action |
| --- | --- |
| Start session | Loads the model, opens the camera and begins calibration |
| C / Recalibrate | Restarts the guided calibration |
| Q / Stop & summary | Ends the session and shows your summary |
| Download CSV | Saves the 10-second log |
| Back to start page / New session | Shown after a session ends |

## Status messages

**Posture**

| Message | Meaning |
| --- | --- |
| Calibrating | Waiting for your face to be in position |
| Posture: GOOD | Matches your calibrated position |
| TOO CLOSE! Move back | Face is more than 22% larger than at calibration |
| SLOUCHING! Sit upright | Face has dropped noticeably below the calibrated position |
| HEAD TILTED (N deg) | Head tilt is more than 12 degrees |
| No face detected | The camera can't see your face |

**Eyes**

| Message | Meaning |
| --- | --- |
| Warming up (Ns) | First 60 seconds, collecting blink data |
| Eye Strain: Low (Healthy) | Blink rate is 10 per minute or higher |
| LOW BLINK RATE! Look 20ft away (20s) | Blink rate is below 10 per minute; take a short break |

## CSV format

`Timestamp, Total_Blinks, Blinks_Per_Min, Posture, Eye_Status`

## Settings

Tunable values are at the top of the `<script>` block in `eye_buddy.html`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `MIN_HEALTHY_BPM` | 10 | Blinks/min below this triggers a warning |
| `ALERT_COOLDOWN` | 25 | Seconds between beeps |
| `WARMUP_SECONDS` | 60 | Warm-up before blink rate is judged |
| `BAD_POSTURE_SECONDS` | 4 | Time too close before a beep |
| `SLOUCH_SECONDS` | 2 | Time slouching before the slap sound |
| `SLAP_COOLDOWN` | 8 | Seconds between slap sounds |
| `TOO_CLOSE_RATIO` | 1.22 | How much larger the face can get before "too close" |
| `SLOUCH_RATIO` | 0.25 | How far the face can drop before "slouching" |
| `TILT_LIMIT_DEG` | 12 | Maximum head tilt |
| `EAR_CLOSED` | 0.21 | Eye-openness threshold for a blink; raise it if blinks are missed, lower it if you get false blinks |
| `HOLD_SECONDS` | 3 | How long to hold still for auto-calibration |

## Differences from the Python version

- Face and eye tracking uses MediaPipe Face Landmarker instead of OpenCV Haar cascades. Blinks are detected from how closed the eye is, which is more reliable than the eye disappearing from view.
- Calibration is automatic and guided instead of a manual key press.
- Alerts use the browser's audio instead of `winsound`, so it works on any operating system.
- The log is a CSV download instead of a file written next to the script.

## Tips for best results

- Use even lighting with your face clearly lit from the front.
- Position the camera at about eye level.
- If you wear glasses, avoid strong screen glare on the lenses.
- Recalibrate (press **C**) if you move your chair or camera.

## Troubleshooting

- **Camera won't start:** allow camera access in the browser's address bar and close other apps that are using the webcam.
- **Nothing happens or the model fails to load:** check your internet connection.
- **No slap sound:** make sure sound is on. If the sound can't load, a beep plays instead.
- **Blinks not counted or counted too often:** adjust `EAR_CLOSED` (see Settings).

## Credits

- Face tracking: [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe) (loaded from jsDelivr, model from Google).
- Slap sound: "slap sound effect funny memes" from [Myinstants](https://www.myinstants.com/en/instant/slap-sound-effect-funny-memes-29378/).
