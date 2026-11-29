# Minimalist Open-Source Gamepad Libraries

Pick the lightest tool that actually saves work. When the platform's own API is already clean, prefer zero dependencies over a wrapper. Licenses and activity were checked 2026-11. Re-check before recommending, because small libraries go quiet.

## Web (JavaScript / TypeScript)

| Need | Pick | License & notes |
| --- | --- | --- |
| A loop already exists, fixed controls | **Native [W3C Gamepad API](https://w3c.github.io/gamepad/)** (`navigator.getGamepads()`) | Built-in, 0 KB. Pair with the deadzone, fallback, and family helpers in `cross-platform-quirks.md`. |
| Local multiplayer, runtime rebinding, press/release transitions, rumble | **[Joymap](https://github.com/nkzw-tech/joymap)** (`npm i @nkzw/joymap`) | MIT, TypeScript, maintained (released 2026-11). Poll it in your loop (`poll()`), or with no loop use `onPoll` + `start()`. Per-player controllers, thresholds, deadzones, hysteresis. |
| Three.js / Babylon.js / WebXR | **[gamepad-wrapper](https://github.com/felixtrz/gamepad-wrapper)** (`npm i gamepad-wrapper`) | MIT, tiny. Per-frame `update()` with `standard` and `xr-standard` button and axis enums. Quiet since 2024. |
| Event-driven UI, no loop, simplest possible | **[joypad.js](https://github.com/ArunMichaelDsouza/joypad.js)** | MIT, zero deps, connect/press/axis events. Last release 2023, so prefer Joymap for anything new that may grow. |
| React | **[react-ts-gamepads](https://github.com/nogiszd/react-ts-gamepads)** (`npm i react-ts-gamepads`) | MIT. Typed `useGamepads` hook and provider. Keep game-loop logic out of React state, which re-renders too often for per-frame input. |
| Button prompt art (generic pads, keyboard and mouse, Steam Deck, Steam Controller, Xbox, PlayStation, Nintendo, touch) | **[Kenney Input Prompts](https://kenney.nl/assets/input-prompts)** | CC0. Or draw a few inline SVG glyphs. Match the active family and the Button style setting, and use the generic set for a pad you cannot name. |

Mobile web: iOS Safari and Android Chrome support the Gamepad API, so the web picks above work there too.

## Cross-language mapping standard

- **[SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB)** (zlib): a community text database (`gamecontrollerdb.txt`) mapping thousands of USB and Bluetooth controllers on Windows, macOS, Linux, and Android to one Xbox-style layout. SDL, GLFW, gilrs, Godot, raylib, and Ebitengine load or bundle it.

## Native and desktop

### Rust
- **[gilrs](https://gitlab.com/gilrs-project/gilrs)** (MIT / Apache-2.0): gamepad-only crate for Linux/BSD, Windows, macOS, and Wasm, with hotplug and SDL_GameControllerDB mappings. Rumble works on Linux and Windows, not macOS. Bevy uses it.

### Python
- **[PySDL3](https://github.com/Aermoss/PySDL3)** (MIT) or **[PySDL2](https://github.com/py-sdl/py-sdl2)** (public domain): bindings to SDL's gamepad API with full SDL_GameControllerDB support. PySDL3 is still in beta.
- **[pygame-ce](https://github.com/pygame-community/pygame-ce)** (LGPL): use `pygame._sdl2.controller` for standard-layout gamepads and rumble. Plain `pygame.joystick` gives raw joystick indices with no standard layout. Events need the display started, so set `SDL_VIDEODRIVER=dummy` when headless.
- **[pyglet](https://github.com/pyglet/pyglet)** `pyglet.input` (BSD): `ControllerManager` with standard names and hotplug.
- Avoid `inputs` for modern apps. It often misses PlayStation, Switch, and Bluetooth pads.

### C / C++
- **[SDL3](https://wiki.libsdl.org/SDL3/CategoryGamepad)** (`SDL_INIT_GAMEPAD`, zlib), or SDL2 (`SDL_INIT_GAMECONTROLLER`): the strongest choice when broad hardware, rumble, gyro, LEDs, touchpads, and button labels matter. SDL3 also reports the controller type and per-button labels.
- **[GLFW](https://www.glfw.org/docs/latest/input_guide.html)** (zlib): if it already does your windowing, its gamepad API reads SDL_GameControllerDB mappings. No rumble.
- **[minigamepad](https://github.com/ColleagueRiley/minigamepad)** (zlib): single-header C (XInput, DirectInput, evdev, IOKit, Wasm) for tiny builds. Young and small, so test your target pads.
- **raylib** has built-in gamepad support with SDL_GameControllerDB mappings.

### Platform APIs (no library needed)
- **Swift (iOS, iPadOS, macOS, tvOS):** Apple's [GameController framework](https://developer.apple.com/documentation/gamecontroller) (`GCController`), with Xbox, PlayStation, and MFi support, glyph names (`sfSymbolsName`), and haptics.
- **Android (Kotlin/Java):** [`InputDevice` and `KeyEvent`/`MotionEvent`](https://developer.android.com/develop/ui/views/touch-and-input/game-controllers).
- **Windows (C++/C#):** [XInput](https://learn.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput) for Xbox-style pads, or GameInput on newer SDKs. Use SDL for PlayStation and Nintendo pads.

### Other languages and frameworks
- **Flutter:** [`gamepads`](https://pub.dev/packages/gamepads) (flame-engine, MIT).
- **Go:** [Ebitengine](https://ebitengine.org) has built-in gamepad support with a standard layout.
- **C# / .NET:** [MonoGame](https://monogame.net) `GamePad`, [SDL3-CS](https://github.com/flibitijibibo/SDL3-CS) bindings, or [Silk.NET](https://github.com/dotnet/Silk.NET) input.
- **Java:** libGDX [gdx-controllers](https://github.com/libgdx/gdx-controllers).
- **Lua:** LÖVE has built-in gamepad support with SDL_GameControllerDB.
- **React Native:** no library we would vouch for. Bridge to the platform API above (GameController on iOS, InputDevice on Android).

### Game engines and desktop shells
- **Godot:** built-in [`InputMap`](https://docs.godotengine.org/en/stable/tutorials/inputs/controllers_gamepads_joysticks.html) with action remapping, deadzones, and hotplug, and it bundles SDL_GameControllerDB.
- **Unity:** the [Input System](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest) package (action maps, control schemes, device switching, rebinding UI).
- **Unreal:** the [Enhanced Input](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine) plugin.
- **Electron / Tauri:** the Gamepad API inside the renderer or webview (see "Desktop shells" in `cross-platform-quirks.md`, including the Tauri-on-Linux fallback to gilrs).

## Selection rule of thumb

1. In Godot, Unity, or Unreal? Use the engine's input system.
2. A native platform app (Swift, Android)? Use the platform API.
3. A web app with a loop and fixed controls? The native Gamepad API plus the helpers in `cross-platform-quirks.md`.
4. A web app needing rebinding, local multiplayer, or no loop? One library, usually Joymap.
5. A native desktop app? A library backed by SDL_GameControllerDB (SDL3, gilrs, PySDL3, GLFW).
