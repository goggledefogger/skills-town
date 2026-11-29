# Cross-Platform & Cross-Browser Gamepad Quirks

Hardware and OS drivers do not agree on axis indices, resting values, or connect events. Handle these up front so controllers work cleanly over both USB and Bluetooth on macOS, Windows, and Linux.

## 1. W3C Standard Mapping (`pad.mapping === 'standard'`)

Most modern browsers (Chrome, Edge, Safari, and Firefox on common pads) expose the standard 16-button / 4-axis layout:

- **Axes:** `[0]` Left X (`-1` left .. `+1` right), `[1]` Left Y (`-1` up .. `+1` down), `[2]` Right X, `[3]` Right Y
- **Buttons:**
  - `0` Bottom face (`A` / `✕`) · `1` Right face (`B` / `○`) · `2` Left face (`X` / `□`) · `3` Top face (`Y` / `△`)
  - `4` LB / L1 · `5` RB / R1 · `6` LT / L2 (analog `.value` `0..1`) · `7` RT / R2 (analog `.value` `0..1`)
  - `8` Back / Share / Select · `9` Start / Options / Menu
  - `10` L3 (left stick click) · `11` R3 (right stick click)
  - `12` D-pad Up · `13` D-pad Down · `14` D-pad Left · `15` D-pad Right

## 2. Browser wake-up & permissions

- **Press to wake:** Browsers hide connected controllers until the user presses a button or moves an axis while the tab is focused (anti-fingerprinting rule). Always poll `navigator.getGamepads()` inside the tick loop as well as listening for `gamepadconnected` / `gamepaddisconnected`, because a pad already plugged in before page load may appear on poll without re-firing connect.
- **Secure context / iframe:** Modern browsers restrict the Gamepad API in cross-origin iframes unless `allow="gamepad"` and `Permissions-Policy: gamepad=*` are set.
- **Audio autoplay:** On web, unlock/resume `AudioContext` or `<audio>` on the first edge-triggered button press, just like a pointer click.

## 3. Non-standard HID / Bluetooth fallbacks

When `pad.mapping !== 'standard'`, capture `restAxes = Array.from(pad.axes)` on connect and apply safe fallbacks:

- **Linux / Firefox Xbox pads:** triggers often live on `axes[2]` and `axes[5]` resting at `-1` (`-1` released .. `+1` full press), shifting the right stick to `axes[3]` and `axes[4]`. Detect via `restAxes[2] < -0.75 && restAxes[5] < -0.75` and normalize triggers as `clamp((ax + 1) * 0.5, 0, 1)`.
- **macOS / Firefox DualShock / DualSense:** triggers often rest at `-1` on `axes[4]` and `axes[5]`, with right stick on `axes[2]` and `axes[3]`. Detect via `restAxes[4] < -0.75 && restAxes[5] < -0.75`.
- **Hat-switch D-pads:** when `buttons[12..15]` stay false on a non-standard pad:
  - 2-axis D-pad on `axes[6]` (X) and `axes[7]` (Y) if both rest near `0`
  - Single-axis HID hat switch on `axes[9]` (macOS/Chrome): `-1` up, `-0.43` right, `+0.14` down, `+0.71` left, `>1.2` centered

## 4. Selecting the active controller

- Filter `navigator.getGamepads()` for non-null entries with `g.connected && g.axes.length >= 2`.
- Prefer pads with `mapping === 'standard'` when multiple devices report (some virtual HID devices, RGB keyboards, or foot pedals show up as unmapped joysticks).
- Break ties by highest `timestamp` so the controller the user actually touched wins.

## 5. Controller family detection (for button glyphs)

Inspect `pad.id.toLowerCase()`:
- **PlayStation (`✕ ○ □ △`):** matches `dualshock|dualsense|playstation|054c|^wireless controller` (and does NOT match `xbox|045e`)
- **Nintendo (`B/A/Y/X` or `A/B/X/Y` with layout note):** matches `nintendo|pro controller|joy-con|057e`
- **Xbox / default (`A B X Y`):** everything else

## 6. Analog feel: deadzone, curve, smoothing

```js
function shapeStick(rawX, rawY, deadzone = 0.15, exponent = 1.35) {
  const x = Number.isFinite(rawX) ? rawX : 0;
  const y = Number.isFinite(rawY) ? rawY : 0;
  const mag = Math.hypot(x, y);
  if (mag < deadzone) return [0, 0, false];
  const lin = Math.min(1, (mag - deadzone) / (1 - deadzone));
  const curved = Math.pow(lin, exponent);
  const scale = curved / mag;
  return [x * scale, y * scale, true];
}
```

- **Use a radial deadzone** (not per-axis), so diagonal movement feels smooth without snapping to cardinal axes.
- **Smooth velocity frame-rate-independently:** `v += (target - v) * (1 - Math.exp(-dt * responsiveness))` (typical `responsiveness`: `6` for gliding camera, `9–11` for crisp first-person movement/look).
- **Clamp `dt`** (e.g. `Math.min(dt, 0.05)`) so tab switches do not launch the camera across the map.

## 7. Focus loss, disconnect, and camera coexistence

- Reset velocities, look inertia, and held button arrays on `blur`, `visibilitychange` (when hidden), and `gamepaddisconnected`.
- In Three.js with `OrbitControls`, if the right stick pitches the camera above the horizon, ensure `controls.maxPolarAngle` does not snap the camera back down on the next `controls.update()`.
- On first stick/trigger movement, cleanly cancel any running intro tour or fly-to tween so the controller takes over immediately without fighting the animation.

## 8. Automated testing without physical hardware

For browser apps, verify your full controller pipeline in Playwright or a unit test by overriding `navigator.getGamepads`:

1. Inject a mock gamepad object (`connected: true`, `mapping: 'standard'`, 4 axes, 16 buttons, increasing `timestamp`).
2. Dispatch `new Event('gamepadconnected')` or tick a few frames and assert the connected toast and controller HUD legend appear.
3. Set `buttons[2].pressed = true` for one frame (then `false`) and assert Invert Y toggles once (edge-triggered) and persists in `localStorage`.
4. Push `axes[0..3]` past deadzone for several frames and assert camera/player position and yaw/pitch move in the expected direction (and flip pitch when Invert Y is on).
5. Test a second mock pad with `mapping: ''` and `axes: [0, 0, -1, 0, 0, -1]` to prove non-standard trigger calibration reads `0` at rest and `1` when pressed.
6. Clear the mock pad, dispatch `gamepaddisconnected` (and test `window.dispatchEvent(new Event('blur'))`), and assert velocity zeroes and keyboard hints return.
