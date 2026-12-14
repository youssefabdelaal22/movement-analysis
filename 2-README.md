# Movement Check

A single static page for tracking a squat and a squat jump from one phone camera. Open it on an Android phone, prop the phone up 2 to 3 m away, allow the camera, and the page draws a skeleton over you, shows joint angles live, and counts reps or jumps.

No build step, no server, no upload, no login. Everything runs in the browser on the phone.

Live page: https://youssefabdelaal22.github.io/movement-analysis/

## Modes

**Squat** counts reps from the knee angle crossing thresholds, and shows for each rep:

- time down (standing to the deepest point)
- time up (deepest point back to standing)
- knee range of motion in degrees

It also shows live knee, hip and torso angles, and a short cue when the rep came up short of the target depth or the torso leaned past the threshold.

**Squat jump** tracks the same angles plus arm swing, and finds:

- the take-off moment and the landing moment
- flight time
- jump height, worked out from flight time only: `h = g·t²/8`, with `g = 9.81 m/s²`
- the knee angle at take-off, and the highest arm angle during the jump
- best jump of the session

Take-off is called when the hips rise and the feet leave the ground line at the same time, after a countermovement dip. Both thresholds are fractions of leg length, so they hold at any camera distance. A flight longer than 1.1 s, or a height over 130 cm, is treated as lost tracking and not counted.

## What the numbers are and are not

Joint angles come from a 3D pose model (MediaPipe Pose Landmarker) reading a single phone camera, and jump height comes from flight time alone. Neither is a lab measurement. Use the page to track a player against himself over time, not to compare against absolute standards.

There is no form score out of 100. It does not exist here on purpose.

## Tuning

Every threshold is a named constant in the `CFG` block at the top of `index.html`:

| constant | meaning |
| --- | --- |
| `STAND_ANGLE` | knee angle above which you count as standing (160°) |
| `DOWN_ANGLE` | knee angle that counts as clearly in the hole (100°) |
| `DEPTH_TARGET` | a rep whose lowest knee angle stays above this is called short (110°) |
| `LEAN_MAX` | torso lean past this gets a cue (35°) |
| `MIN_REP_MS` | anything faster than this is not a rep (600 ms) |
| `LIFT` / `FOOT_LIFT` | hip and foot rise, as a fraction of leg length, that means the feet are off the ground |
| `DIP` | hip drop that arms the jump detector |
| `MAX_FLIGHT_MS` / `MAX_HEIGHT_CM` | sanity caps that throw away tracking errors |
| `TAKEOFF_KNEE_MIN` / `ARM_SWING_MIN` | thresholds behind the take-off cues |

`window.__mc` exposes the live state, the counters and `CFG` for tuning from the browser console.

## How it is built

- `index.html` is the whole app: layout, styles and one ES module.
- Pose tracking: [MediaPipe Tasks Vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) 1.4.0 from jsDelivr, with the `pose_landmarker_lite` model from Google's model CDN.
- Camera: `getUserMedia`, rear camera preferred, with readable messages for a denied permission, a missing camera and a non-HTTPS page.
- The page must be served over HTTPS (or localhost) for the camera to work. GitHub Pages does that.

Camera permission is the only thing the page asks for. Video never leaves the phone.
