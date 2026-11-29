# Minimalist Open-Source Gamepad Libraries

Pick the lightest tool that actually saves work. When the built-in API is already clean (e.g. a single-player web canvas/Three.js app with a `requestAnimationFrame` loop, or a game engine with its own input mapper), prefer zero dependencies over adding a wrapper.

## Web (JavaScript / TypeScript)

| Need | Pick | License & notes |
| --- | --- | --- |
| Single-player 3D/2D loop, fixed controls | **Native W3C Gamepad API** (`navigator.getGamepads()`) | Built-in, 0 KB. Pair with ~120 lines of deadzone, curve, and non-standard HID fallback logic (see `cross-platform-quirks.md`). |
| Modern TS game loop, multiplayer slots, runtime rebinding | **`@nkzw/joymap`** (`npm i @nkzw/joymap`) | MIT. Deterministic per-frame polling (`poll()`), `isJustPressed`, slot tracking, rebinding, deadzones, rumble. |
| Three.js / Babylon.js / WebXR + standard pads | **`gamepad-wrapper`** (`npm i gamepad-wrapper`) | MIT. Tiny per-frame `update()` wrapper supporting both `standard` and `xr-standard` mappings with `BUTTONS`/`AXES` enums. |
| Event-driven web UI / no render loop | **`joypad.js`** or **`@flyskypie/joypad-ts`** / **`gamecontroller.js`** | MIT, <6 KB, zero deps. Emits connect, button press, and axis events so standard web apps do not need a manual `rAF` loop. |
| React apps | **`react-ts-gamepads`** (`npm i react-ts-gamepads`) | MIT. Typed `useGamepads` hook and `<GamepadsProvider>` context. |
| Button prompt icons (Xbox / PS / Nintendo) | **Kenney Input Prompts** (CC0) or minimal inline SVG glyphs | CC0 / custom SVG. Keep glyphs crisp and matched to the active controller family. |

## Desktop & Native

### Cross-language mapping standard
- **`SDL_GameControllerDB`** (`mdqinc/SDL_GameControllerDB`, zlib): community plain-text database (`gamecontrollerdb.txt`) mapping thousands of USB and Bluetooth controllers across Windows, macOS, Linux, and Android to a consistent Xbox-style layout. Most strong native libraries bundle or load it directly.

### Rust
- **`gilrs`** (MIT / Apache-2.0): lightweight, gamepad-only crate covering Linux/BSD (`evdev`), Windows, macOS, and Wasm. Hotplugging, rumble, and built-in `SDL_GameControllerDB` mappings without pulling in a full engine.

### Python
- **`PySDL3` / `PySDL2`** (zlib / public domain): lean bindings to SDL's Gamepad API with full `SDL_GameControllerDB` support.
- **`pygame.joystick`** (LGPL): dependable SDL-backed controller + rumble support; `pygame.joystick.init()` works without opening a window on desktop, though headless servers/Pis may need `SDL_VIDEODRIVER=dummy`.
- **`pyglet.input`** (BSD): clean `ControllerManager` with normalized names and hotplugging.
- *Avoid `inputs` for modern multi-controller apps:* pure-Python and minimal, but commonly misses modern PlayStation/Switch/Bluetooth pads.

### C / C++
- **`minigamepad`** (`ColleagueRiley/minigamepad`, zlib): single-header pure C (XInput, DirectInput, `evdev`, IOKit, Wasm) for tiny footprints.
- **`GLFW`** (zlib): if already used for windowing, its gamepad API natively parses `SDL_GameControllerDB` strings (note: no built-in rumble).
- **`SDL3` / `SDL2`** (`SDL_INIT_GAMEPAD`, zlib): the gold standard when broad Bluetooth/USB hardware compatibility, rumble, gyro, LEDs, and touchpads matter.

### Game engines & desktop shells
- **Godot:** built-in `InputMap` (supports action remapping, deadzones, and joypad hotplug out of the box; bundles `SDL_GameControllerDB`).
- **Unity:** built-in **Input System** package (action maps, control schemes, automatic device switching, rebinding API).
- **Unreal:** built-in **Enhanced Input** plugin.
- **Electron / Tauri:** uses the browser's Gamepad API inside the renderer/webview; verify the window has focus and check `Permissions-Policy` if loading inside iframes.

## Selection rule of thumb

1. Already in Godot, Unity, or Unreal? Use the engine's built-in input system.
2. Simple single-player web app with an animation loop? Native Gamepad API with the cross-platform helpers in `cross-platform-quirks.md`.
3. Web app needing rebinding, local multiplayer, or no render loop? Pick one minimalist library (`@nkzw/joymap`, `gamepad-wrapper`, or `@flyskypie/joypad-ts`).
4. Native desktop app? Pick a library backed by `SDL_GameControllerDB` (`gilrs`, `SDL3`, `PySDL3`, `GLFW`).
