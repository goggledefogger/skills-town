---
name: gamepad-support
description: Guide a developer through adding polished, cross-platform USB and Bluetooth gamepad support to any web app, desktop app, or game. Covers control mapping UX (controller glyphs, on-screen legends, toasts, invert-Y and rebinding), choosing between native APIs and popular minimalist open-source libraries, cross-OS/cross-browser hardware quirks, and automated verification. Use when the user asks to "add gamepad support", "add controller support", "make this work with an Xbox/PlayStation/Switch controller", "design controller controls", or presses the Gamepad support card.
license: MIT
allowed-tools: [Read, Write, Edit, Bash, Grep, Glob]
---

# Gamepad Support

Add responsive, cross-platform USB and Bluetooth controller support to any app or game without breaking existing keyboard, mouse, or touch controls.

Guide the user through five crisp stages: inspect the app, agree on the control map and UX, pick the lightest right foundation, implement cross-platform input cleanly, and verify both feel and edge cases.

## 1. Inspect the app first

Before proposing controls or libraries, read the project to understand:

- **Stack and target platform:** browser/WebGL (vanilla JS, TypeScript, React, Three.js, Babylon, Phaser, Pixi), desktop wrapper (Electron, Tauri), native (Rust, Python, C/C++), or engine (Godot, Unity, Unreal)
- **Loop and input architecture:** existing `requestAnimationFrame` / tick loop, event bus, keyboard/mouse/touch handlers, camera rig (`OrbitControls`, pointer-lock FPS, 2D pan/zoom), or focusable UI/menu system
- **Modes and state:** every distinct mode the user enters (e.g. orbit vs first-person walk, gameplay vs pause/menu, editor vs preview) and how user preferences are stored (`localStorage`, config file, settings store)

Summarize what you found in 2–4 plain lines so the user knows you are tailoring the controls to their actual app.

## 2. Design the control mapping and UX (confirm before coding)

Good gamepad support feels invisible because it respects player muscle memory and gives clear visual feedback. Propose a concise control table covering each mode in the app, and ask once for confirmation or tweaks before writing code.

### Mapping defaults that feel natural

- **Left stick:** move, pan, or steer (2D/3D) or navigate lists/grids
- **Right stick:** look, aim, orbit camera, or scroll secondary panes
- **Triggers (LT / RT):** analog zoom, vertical elevation (down / up), throttle/brake, or sprint/fire
- **Bumpers (LB / RB):** speed boost, tab/page switching, or tool cycling
- **Face buttons (W3C standard positions):**
  - Bottom (`A` / `✕` / `B` on Nintendo): primary action, confirm, jump, or enter mode
  - Right (`B` / `○` / `A` on Nintendo): back, cancel, or cycle view/floor
  - Left (`X` / `□` / `Y` on Nintendo): secondary action. In 3D look/fly apps, consider making this a one-press **Invert Y-axis** toggle (persisted in settings)
  - Top (`Y` / `△` / `X` on Nintendo): tertiary toggle (audio, map, inventory, inspector)
- **D-pad:** discrete stepping (rooms, presets, menu focus, grid cells, floors)
- **Start / Options & Back / Share:** pause/info panel and secondary preset (lighting, camera mode)
- **L3 / R3 (stick clicks):** sprint toggle or level horizon / reset camera view

### Control mapping UX checklist

Design these into the app alongside the input code, scaled to the app's weight:

1. **Controller-family glyphs:** detect Xbox (`A/B/X/Y`), PlayStation (`✕/○/□/△`), and Nintendo layouts from the device name/vendor ID so on-screen prompts match the controller in the user's hands. Note Nintendo's swapped confirm/cancel physical labels if supporting Switch controllers.
2. **Adaptive HUD / legend:** keep keyboard/mouse hints as the default; switch the hint bar to compact controller prompts automatically when a pad connects, and restore keyboard hints on disconnect.
3. **Subtle status toasts:** announce connect/disconnect (`Controller connected · X flips Y-axis`) and key toggles (`Y-axis inverted`, `View reset`) in an accessible `aria-live="polite"` pill or transient HUD banner.
4. **Remapping and comfort settings:**
   - Persist comfort toggles (Invert Y, stick sensitivity, deadzone) immediately so users never re-toggle every visit.
   - For games or power-user apps where users want custom bindings, offer a simple **"Press any button to rebind"** capture flow with a "Reset to defaults" button and conflict handling (swap or clear duplicates).
   - For UI-heavy web apps, ensure clear focus rings and D-pad/left-stick spatial navigation so every interactive control is reachable without grabbing the mouse.
5. **Coexist with mouse, keyboard, and touch:** moving a stick should smoothly take over from automated camera tours or idle animations without fighting `OrbitControls` or dragging state, and mouse/keyboard should still work at any moment.

## 3. Choose native API vs a minimalist open-source library

Read `references/libraries.md` in this skill's folder before recommending a package.

- **Default to zero dependencies** when the platform's built-in API already fits cleanly (e.g. a single-player Three.js/Canvas/web app with fixed controls using the native W3C Gamepad API, or a Godot/Unity/Unreal project using the engine's own input system).
- **Recommend one popular, minimalist open-source library** when it eliminates real boilerplate (multiplayer slot tracking, runtime rebinding UI, WebXR parity, event callbacks outside a render loop, or native desktop OS/HID normalization via `SDL_GameControllerDB`).
- Present the recommendation in 2 lines (what it is, why it fits, license/size) and get a quick yes before adding any dependency.

## 4. Handle cross-platform and cross-browser quirks

Read `references/cross-platform-quirks.md` in this skill's folder and apply every item that fits the target stack:

- **Cross-OS & cross-browser coverage:** USB and Bluetooth across macOS, Windows, and Linux (and Chrome, Safari, Edge, Firefox for web; check `Permissions-Policy: gamepad=*` if embedded in an iframe or webview).
- **Non-standard HID fallbacks (web):** prefer `mapping === 'standard'`, capture resting axis values on connect, and safely handle pads whose triggers rest at `-1` (common on Linux/Firefox Xbox and macOS/Firefox DualShock/DualSense) or whose D-pad reports via hat-switch axes (`axes[6,7]` or `axes[9]`).
- **Analog feel:** apply a radial deadzone (~`0.15`), a gentle nonlinear response curve (e.g. `Math.pow(lin, 1.35)` for fine small movements with full rim speed), and frame-rate-independent exponential smoothing (`1 - Math.exp(-dt * k)`).
- **Edge-triggered actions:** track previous button and D-pad state (`pressed && !prevPressed`) so holds do not spam toggles; guard async mode transitions with a busy flag.
- **Safety and cleanup:** zero all stick velocities and held-button states on window `blur`, `visibilitychange`, and `gamepaddisconnected` so characters or cameras never drift endlessly. Unlock audio on first button press if the app has sound.

## 5. Implement and verify

1. Keep gamepad logic isolated in a clean module or clearly bounded section so it is easy to maintain and test.
2. **Test without needing a physical controller on the desk:** add or run a lightweight verification test (for web apps, stub `navigator.getGamepads()` in a unit test or headless browser run) that exercises:
   - connect detection, controller family detection, and adaptive legend/toast
   - stick movement, deadzone filtering, and look pitch clamping
   - edge-triggered buttons (including Invert Y toggle + persistence)
   - non-standard trigger/hat fallback parsing
   - disconnect and window-blur velocity reset
3. **If the user has a real controller handy:** walk them through a 30-second live check (plug in or pair over Bluetooth, press a face button to wake the browser API, test sticks, triggers, D-pad, Invert Y, and disconnect).

## Done

Finish by summarizing:
- the final control map (table by mode)
- which native API or library was used and where the code lives
- what was verified (automated test and/or physical controller) and any platform caveats
