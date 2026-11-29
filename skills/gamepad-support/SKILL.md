---
name: gamepad-support
description: Guide a developer through adding polished, cross-platform USB and Bluetooth gamepad support to any web app, desktop app, mobile app, or game. Covers control mapping UX (controller glyphs, confirm/cancel conventions, on-screen legends, toasts, rebinding, menu focus, haptics, local multiplayer), choosing between native APIs and minimalist open-source libraries, cross-OS and cross-browser hardware quirks, and verification without a controller. Use when the user asks to "add gamepad support", "add controller support", "make this work with a PC gamepad, a Steam Deck, or an Xbox/PlayStation/Switch controller", "design controller controls", or presses the Gamepad support card.
license: MIT
allowed-tools: [Read, Write, Edit, Bash, Grep, Glob]
---

# Gamepad Support

Add responsive, cross-platform USB and Bluetooth controller support to any app or game without breaking existing keyboard, mouse, or touch controls.

This is for PC as much as for consoles. The pad in someone's hands may be a plain PC gamepad (Logitech, 8BitDo, Hori, an unbranded one), a Steam Deck or other handheld PC, a Steam Controller, an arcade stick, or an Xbox, PlayStation or Nintendo pad plugged into a computer. Design for all of them, and never assume a console pad.

Work in five stages: inspect the app, agree on the control map and UX, pick the lightest right foundation, implement with the platform quirks handled, and verify.

If the project already has a gamepad notes file (for example `docs/gamepad.md`) or a control map in its agent instructions, read it first. That file holds the project's own choices. This skill holds the general method. When a change would help any app, it belongs in this skill. When it is specific to one project, it belongs in that project's file.

## 1. Inspect the app first

Before proposing controls or libraries, read the project to understand:

- **Stack and target platform:** web (vanilla JS/TS, React, Three.js, Babylon, Phaser, Pixi, plain DOM UI), desktop shell (Electron, Tauri), mobile (Swift, Kotlin, Flutter, React Native), native (Rust, Python, C/C++, C#, Go), or engine (Godot, Unity, Unreal)
- **Loop and input architecture:** an existing frame or tick loop, or an event-driven UI with no loop. Existing keyboard, mouse, and touch handlers, camera or scroll controls, and the focus system for menus and forms
- **Modes and state:** every distinct mode (gameplay vs pause/menu, editor vs preview, list vs detail, camera modes) and where user preferences are stored

Summarize what you found in 2–4 plain lines so the user knows the controls fit their actual app.

## 2. Design the control mapping and UX (confirm before coding)

Propose a concise control table covering each mode, and ask once for confirmation or tweaks before writing code.

### Mapping defaults

Pick from these by app type. Leave a control unbound rather than inventing a use for it.

- **Left stick:** move, steer, pan, or move menu focus
- **Right stick:** look, aim, orbit a camera, or scroll the focused pane
- **Triggers (LT / RT):** analog actions (zoom, throttle/brake, fire, elevation)
- **Bumpers (LB / RB):** previous/next tab, page, tool, or category
- **Face buttons, by position (W3C standard mapping and SDL are positional).** Name them bottom, right, left and top in code and docs. The letters and shapes differ by maker, and many PC pads print their own:
  - Bottom (`A` / `✕` / Nintendo `B`): confirm or primary action
  - Right (`B` / `○` / Nintendo `A`): back or cancel
  - Left (`X` / `□` / Nintendo `Y`): secondary action
  - Top (`Y` / `△` / Nintendo `X`): tertiary action or a panel toggle
- **D-pad:** discrete steps (menu focus, grid cells, presets, inventory slots)
- **Start / Menu:** pause or open settings. **Back / Select / Share:** a secondary panel (map, help)
- **L3 / R3 (stick clicks):** optional extras (sprint, reset camera). Never required

**Confirm and cancel.** Positional mapping means button 0 is the bottom button on every pad, which is labelled `B` on Nintendo controllers. Nintendo players expect the right button (`A`) to confirm. Default to bottom = confirm, offer a **Swap confirm/cancel** setting, and make every prompt follow the current setting. On native SDL3, read `SDL_GetGamepadType` and `SDL_GetGamepadButtonLabel` instead of guessing from the device name.

### Free-camera movement styles

An app where the player moves a free camera through 3D space (a model viewer, a map, a flythrough, a spectator camera) should offer two styles and a saved setting to switch between them:

- **Level flight:** left stick moves on the horizontal plane wherever the camera points, right stick looks, and height is its own control (one trigger down, the other up). Good for inspecting. It is steady and predictable, and the camera never drifts up or down by accident.
- **Fly where you look:** right stick aims, and left stick moves along the full aim direction including pitch, so looking up and pushing forward rises. Everything is on the two sticks. This is the first-person spectator or noclip feel. Keep the triggers as a straight up and down nudge so no control is lost when switching.

Rules for both:

- Pick the default by what the app is for (level flight for inspecting, fly where you look for exploring) and say which one you picked.
- Make it a setting next to invert Y, saved like the other pad settings, and switchable without a reload. Show the current style in the on-screen hints.
- Strafe stays horizontal, along the camera's right vector, in both styles.
- Keep speed the same in both so switching does not feel like a speed change.
- A walking mode on a floor stays level in either style. The setting only applies to free flight.

### Control mapping UX checklist

Design these alongside the input code, scaled to the app's weight:

1. **Button prompts that match the pad:** detect the maker from the vendor ID (see `references/cross-platform-quirks.md`) and show its own prompts: Xbox (`A B X Y`), PlayStation (`✕ ○ □ △`), Nintendo, or Steam Deck and Steam Controller. For every other pad, which is most PC gamepads, show **generic** prompts that mark the position (a diamond of 4 dots with one filled, plus plain names for sticks, triggers and bumpers). Generic prompts are never wrong, and Xbox letters on a pad that prints something else are. Offer a manual **Button style** setting with all of these, since third-party pads and Steam Input often report as Xbox.
2. **Prompts follow the last-used device:** keep keyboard and mouse hints as the default and draw them with the same care as the pad prompts (key caps, mouse buttons, the scroll wheel). Switch the hint bar to controller prompts on controller input, and switch back on real mouse or key input. Switching only on connect leaves the wrong hints showing.
3. **Status toasts:** announce connect, disconnect, and setting toggles in an `aria-live="polite"` pill or a brief HUD banner. Keep them short and do not stack them.
4. **Settings and rebinding:**
   - Persist comfort settings immediately: stick sensitivity, deadzone, invert Y (for look or camera apps), stick swap, and vibration on/off.
   - Offer hold or toggle for held actions (sprint, aim, crouch), and never require pressing two buttons at once.
   - Where users want custom bindings, offer **Press a button to rebind** with **Reset to defaults**, and handle conflicts by swapping the two actions or clearing the old one. Keep Start/Menu and Back from being rebound away so nobody locks themselves out of the menu.
   - Make every action reachable by remapping, so single-switch and adaptive controllers (such as the Xbox Adaptive Controller) can play.
5. **Menus and UI focus:**
   - Every interactive element is reachable by D-pad or left stick, with a visible focus ring. Move real DOM or UI focus so screen readers follow.
   - Use spatial navigation (nearest element in the pressed direction), falling back to tab order.
   - D-pad and stick repeat: a first delay of about 400 ms, then about 100 ms per step.
   - Confirm activates, Back closes the open dialog or goes up a level, and focus stays inside open dialogs.
   - Pause gamepad shortcuts while a text field has focus.
6. **Haptics:** rumble on meaningful moments only, behind a setting, and never as the only signal. On web, `gamepad.vibrationActuator.playEffect('dual-rumble', {...})` works in Chrome, Edge, and Safari but not Firefox, so feature-detect it.
7. **Local multiplayer (if the app has it):** press a button to join, tie each player to a device rather than a slot number, pause with a reconnect prompt when a player's pad disconnects, and let keyboard and mouse be a player too.
8. **Coexist with mouse, keyboard, and touch:** every input works at any moment. Controller input cleanly takes over from any running animation or automated camera move, and on-screen touch controls hide while a pad is in use.

## 3. Choose a native API or one minimalist library

Read `references/libraries.md` before recommending a package.

- **Default to zero dependencies** when the platform's own API fits (the W3C Gamepad API in a web app with a loop, the engine's input system in Godot, Unity, or Unreal, Apple's GameController framework in a Swift app).
- **Recommend one minimalist open-source library** only when it removes real work: multiplayer slot tracking, runtime rebinding, WebXR parity, polling without a render loop, or native HID normalization through `SDL_GameControllerDB`.
- Present the recommendation in 2 lines (what it is, why it fits, license) and get a yes before adding any dependency.

## 4. Handle cross-platform quirks

Read `references/cross-platform-quirks.md` and apply every item that fits the target stack. The ones that bite most often:

- **Web:** re-read `navigator.getGamepads()` every frame and never keep a `Gamepad` object (Chrome returns snapshots). The API only works on HTTPS or localhost. A cross-origin iframe needs `allow="gamepad"`. Pads stay hidden until the user presses a button.
- **Non-standard pads:** prefer `mapping === 'standard'`. Otherwise handle triggers that rest at `-1` and D-pads reported as hat-switch axes, without trusting rest values captured at connect.
- **Analog feel:** a radial deadzone (about `0.15`), a gentle response curve, and frame-rate-independent smoothing for camera or movement only. Never smooth menu navigation.
- **Edge-triggered actions:** act on `pressed && !wasPressed` so a held button does not repeat toggles.
- **Safety:** zero all velocities and held states on window blur, when the page is hidden, and on disconnect, so nothing drifts. Bluetooth pads sleep and come back on a new index.
- **Steam Input:** it can add a duplicate virtual pad, turn the stick into a mouse, and make every pad report as Xbox.

## 5. Implement and verify

1. Keep gamepad logic in one clearly bounded module: polling, shaping, the action map, and the glyph and legend logic.
2. **Test without a controller:**
   - Web: stub `navigator.getGamepads()` in a unit test or a headless browser run (recipe in `references/cross-platform-quirks.md`).
   - Other stacks: test the input-shaping and action-mapping functions directly with fake axis and button values.
   - Cover: connect and family detection (including an unknown PC pad getting generic prompts), prompts switching both ways, deadzone and curve, one action per press, a non-standard trigger and hat-switch pad, disconnect/blur resetting motion, and for a free camera both movement styles (same stick input with a pitched camera: the vertical component is zero in level flight and non-zero in fly where you look).
3. **With a real controller:** a 30-second check. Pair over Bluetooth or plug in USB, press a face button to wake the API, then try the sticks, triggers, D-pad, a toggle, menu navigation, and a disconnect.

## Done

Summarize:
- the final control map (a table by mode)
- the native API or library used, and where the code lives
- what was verified (automated and/or a real controller) and any platform caveats
- if the project keeps its own gamepad notes file, update it with the final map in the same turn
