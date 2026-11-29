# Cross-Platform & Cross-Browser Gamepad Quirks

Hardware, drivers, and browsers disagree on axis indices, resting values, and connect events. Handle these up front so controllers work over USB and Bluetooth on macOS, Windows, Linux, and mobile.

## 1. W3C standard mapping (`pad.mapping === 'standard'`)

Chrome, Edge, Safari, and Firefox expose the [standard layout](https://w3c.github.io/gamepad/#remapping) for most common pads:

- **Axes:** `[0]` Left X (`-1` left .. `+1` right), `[1]` Left Y (`-1` up .. `+1` down), `[2]` Right X, `[3]` Right Y
- **Buttons (17):**
  - `0` Bottom face (`A` / `✕` / Nintendo `B`) · `1` Right face (`B` / `○` / Nintendo `A`) · `2` Left face (`X` / `□` / Nintendo `Y`) · `3` Top face (`Y` / `△` / Nintendo `X`)
  - `4` LB / L1 · `5` RB / R1 · `6` LT / L2 (analog `.value` `0..1`) · `7` RT / R2 (analog `.value` `0..1`)
  - `8` Back / Share / Select · `9` Start / Options / Menu
  - `10` L3 · `11` R3
  - `12` D-pad Up · `13` Down · `14` Left · `15` Right
  - `16` Home / Guide / PS
- Some pads report more (Chrome can add a DualSense touchpad button at `17`). Never assume a fixed length, and guard every index read.

## 2. Reading pads on the web

- **Re-read every frame.** Call `navigator.getGamepads()` at the top of each frame and never keep a `Gamepad` object between frames. Chrome returns frozen snapshots, Firefox returns live objects, so code that caches the object works in Firefox and freezes in Chrome.
- **Press to wake.** Browsers hide connected pads until the user presses a button or moves a stick while the page is focused (a fingerprinting protection). `gamepadconnected` then fires. Poll as well as listening, since some browsers are late or inconsistent with the event.
- **Secure context.** The Gamepad API only works on HTTPS or `localhost`. Testing on a phone or TV over `http://192.168.x.x` silently finds no pads. Use a tunnel or local HTTPS.
- **Iframes.** Gamepad access is allowed for the page's own origin by default. A cross-origin iframe needs `allow="gamepad"` on the `<iframe>`. A `Permissions-Policy` header only matters if the site already restricts `gamepad`.
- **Audio.** Unlock or resume `AudioContext` on the first edge-triggered button press, the same as a click.
- **Mobile web.** iOS Safari and Android Chrome support the Gamepad API with common Bluetooth pads (Xbox, DualSense, MFi).

## 3. Desktop shells

- **Electron:** Chromium renderer, so everything above applies. Input only arrives while the window is focused.
- **Tauri:** WebView2 on Windows and WKWebView on macOS support the Gamepad API. WebKitGTK on Linux depends on how it was built and may expose no pads. Check on the target distro, and if it fails, read input in the Rust core with [`gilrs`](https://gitlab.com/gilrs-project/gilrs) and send events to the webview.

## 4. Non-standard HID and Bluetooth fallbacks

When `pad.mapping !== 'standard'`:

- **Triggers resting at `-1`.** Common on Linux and in Firefox: Xbox pads may put triggers on `axes[2]` and `axes[5]` (right stick on `axes[3]`/`axes[4]`), DualShock/DualSense may use `axes[4]`/`axes[5]`. Do not trust rest values captured at connect: `gamepadconnected` fires on the first input, which may be the trigger press itself, and Linux axes often read `0` until first moved. Treat an axis as a `-1..1` trigger only after it has been seen below `-0.5`, then normalize with `clamp((ax + 1) / 2, 0, 1)`.
- **Hat-switch D-pads.** When `buttons[12..15]` never change:
  - Two-axis D-pad on `axes[6]` (X) and `axes[7]` (Y) when both rest near `0`
  - Single-axis hat (often `axes[9]` in Chrome on macOS): 8 positions in steps of 2/7, clockwise from up. Out of range means centered.

```js
function hat(v) {
  if (!(v >= -1.05 && v <= 1.05)) return null; // centered (often ~1.29)
  return ['up', 'up-right', 'right', 'down-right', 'down', 'down-left', 'left', 'up-left'][Math.round((v + 1) * 3.5) % 8];
}
```

- **Bluetooth sleep and reconnect.** Pads sleep after idle and fire a disconnect, and they often return on a different index. Match a returning pad by `id` plus its last index, never by index alone, and re-show the connect toast.

## 5. Selecting the active controller

- Keep non-null entries with `g.connected && g.axes.length >= 2`.
- Prefer `mapping === 'standard'`. Some keyboards, pedals, and virtual devices show up as unmapped joysticks.
- Break ties by the highest `timestamp`, so the pad the user actually touched wins. This also handles duplicate pads (see Steam Input).

## 6. Controller family detection (for glyphs)

Parse the vendor ID instead of matching words anywhere in the name. Chrome writes `… (STANDARD GAMEPAD Vendor: 054c Product: 0ce6)`, Firefox and Safari often write `054c-0ce6-Name`. Some pads report no vendor at all (XInput pads in Chrome on Windows), so fall back to the name.

```js
const FAMILY = { '054c': 'playstation', '057e': 'nintendo', '045e': 'xbox', '28de': 'steam' };
function family(id) {
  const m = id.match(/Vendor:\s*([0-9a-f]{4})/i) || id.match(/^([0-9a-f]{4})-[0-9a-f]{4}-/i);
  if (m && FAMILY[m[1].toLowerCase()]) return FAMILY[m[1].toLowerCase()];
  if (/dualsense|dualshock|playstation/i.test(id)) return 'playstation';
  if (/pro controller|joy-con|nintendo/i.test(id)) return 'nintendo';
  if (/xbox|xinput/i.test(id)) return 'xbox'; // XInput pads in Chrome on Windows carry no vendor
  return 'generic'; // most PC pads (8BitDo 2dc8, Logitech 046d, Hori 0f0d, PowerA 20d6) and anything unknown
}
```

`generic` draws position prompts (a diamond with one dot filled), which are right on any pad. A pad that only says XInput may still be a third-party PC pad with other letters printed on it, so pair this with a manual **Button style** setting (Generic, Xbox, PlayStation, Nintendo, Steam). Steam Input also makes every pad report as Xbox. On native SDL3, `SDL_GetGamepadType` answers this directly, and `SDL_GAMEPAD_TYPE_STANDARD` is the generic case.

## 7. Steam Input

When Steam is running, it can sit between the pad and your app:

- **Duplicate pads:** a virtual Xbox pad may appear beside the physical one, so one press arrives twice. Use one active pad (section 5) unless the app supports local multiplayer, and then let players join by pressing a button rather than by counting pads.
- **Mouse emulation:** Steam's desktop layout can turn the stick into a mouse and buttons into keys while the app also reads the pad. Tell users to turn Steam Input off for the app, or ship a Steam Input config for a Steam release.
- **Wrong family:** pads routed through Steam report as Xbox, so the Button style setting matters.

## 8. Analog feel: deadzone, curve, smoothing

```js
function shapeStick(rawX, rawY, deadzone = 0.15, exponent = 1.35) {
  const x = Number.isFinite(rawX) ? rawX : 0;
  const y = Number.isFinite(rawY) ? rawY : 0;
  const mag = Math.hypot(x, y);
  if (mag < deadzone) return [0, 0, false];
  const lin = Math.min(1, (mag - deadzone) / (1 - deadzone));
  const scale = Math.pow(lin, exponent) / mag;
  return [x * scale, y * scale, true];
}
```

- **Radial deadzone** (not per-axis), so diagonals stay smooth. Worn sticks drift, so make the deadzone a setting.
- **Triggers as buttons:** use a threshold with hysteresis (press above `0.5`, release below `0.4`) rather than `.pressed`, whose threshold varies by browser.
- **Smoothing:** `v += (target - v) * (1 - Math.exp(-dt * k))`, with `k` about `6` for a gliding camera and `9–11` for crisp movement. Smoothing adds lag: keep it light for aim and look, and never smooth menu navigation.
- **Clamp `dt`** (for example `Math.min(dt, 0.05)`) so a tab switch does not fling the camera.

## 9. Focus loss and coexistence

- Reset velocities, look inertia, and held-button state on `blur`, on `visibilitychange` when hidden, and on `gamepaddisconnected`.
- When controller input arrives, cancel any running automated camera move or tween so the two do not fight.
- If a camera library clamps angles (for example `OrbitControls.maxPolarAngle` in Three.js), apply stick input within those limits so the next `update()` does not snap it back.

## 10. Testing without hardware (web)

Override `navigator.getGamepads` in a unit test or with Playwright's `addInitScript`:

```js
const mock = {
  id: 'Mock (STANDARD GAMEPAD Vendor: 054c Product: 0ce6)', index: 0, connected: true, mapping: 'standard',
  timestamp: 1, axes: [0, 0, 0, 0],
  buttons: Array.from({ length: 17 }, () => ({ pressed: false, touched: false, value: 0 })),
};
navigator.getGamepads = () => [mock, null, null, null];
const ev = new Event('gamepadconnected');
Object.defineProperty(ev, 'gamepad', { value: mock }); // GamepadEvent rejects plain objects
window.dispatchEvent(ev);
```

Then, bumping `mock.timestamp` each frame:

1. Assert the connect toast appears and the prompts switch to the right family (PlayStation for the mock above). Run it again with an unknown vendor such as `2dc8` and assert generic prompts.
2. Press a mapped toggle for one frame, then release, and assert it fires once and its setting persists.
3. Push `axes[0..3]` past the deadzone for several frames and assert movement in the expected direction, and none inside the deadzone.
4. Swap in a pad with `mapping: ''` and `axes: [0, 0, -1, 0, 0, -1]`, and assert the triggers read `0` at rest and `1` at `+1`. Add a hat value of `0.142` and assert D-pad down.
5. Clear the pad, dispatch `gamepaddisconnected` and a window `blur`, and assert motion stops and keyboard hints return.
