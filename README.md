# input

English | [简体中文](README.zh-CN.md)

Pure-[Lin](https://github.com/linlang-dev/lin) zero-dependency deterministic input action-mapping state machine for games and interactive applications.

No `std.net`, `std.fs`, `std.time`, or FFI imports — compiles cleanly for Native, `wasm32`, and `js`.

## Features

- **Action Mapping (`InputMap`)**: bind multiple keyboard keys and gamepad buttons to named actions with duplicate-binding deduplication and configurable budgets.
- **Frame-Stepped Edge Lifecycle (`InputState`)**:
  - `Down`, `Pressed`, and `Released` edges immune to OS key repeat.
  - Multi-key reference counting so an action stays `Down` until the last bound key/button releases.
  - Same-frame tap preserves both `Pressed` and `Released` until `EndFrame()`.
  - Snapshot isolation: mutating `InputMap` after `InputState.New(map)` does not disturb active state.
- **Zero-Allocation Hot Paths**: direct CSR table lookup for key codes `0..511`, sparse dirty lists for `O(dirty)` `EndFrame()`, flat bounded touch contact pool, and flat gamepad axis array.
- **Analog Axes & Deadzone**: `ApplyDeadzone` clamps raw values to `[-1.0, 1.0]`, zeros values inside `deadzone` (default `0.15`), and rescales the remainder linearly preserving sign (`NaN` maps to `0.0`).
- **Mouse & Multi-Touch**: cursor position persistence, fast + extended mouse buttons, per-frame accumulated scroll wheel deltas reset on `EndFrame()`, and bounded multi-touch tracking.
- **Cross-Wave Contract**: `InputEvent` (12 variants) is a stable contract shared verbatim with `replay`.

## Installation

```toml
[dependencies]
"lin-community/input" = ">=0.1.7"
```

Requires Lin `>=0.22.0`.

## Quick Start

```lin
import input

let map = input.InputMap.New()
_ = map.BindKey("left", input.KEY_A)
_ = map.BindKey("left", input.KEY_LEFT)
_ = map.BindKey("right", input.KEY_D)
_ = map.BindKey("jump", input.KEY_SPACE)
_ = map.BindPadButton("jump", 0, input.PAD_BUTTON_SOUTH)

let state = input.InputState.New(map)

// Frame 1: press Space and move analog stick
state.Feed(.KeyDown(input.KEY_SPACE))
state.Feed(.PadAxis(0, input.PAD_AXIS_LEFT_X, 0.50))
state.Feed(.MouseWheel(0.0, 1.5))

// state.Down("jump") == true, state.Pressed("jump") == true
// state.PadAxis(0, input.PAD_AXIS_LEFT_X) == (0.50 - 0.15) / 0.85
// state.Wheel().y == 1.5

state.EndFrame()

// Frame 2: OS key repeat does NOT retrigger Pressed; wheel delta is reset
state.Feed(.KeyDown(input.KEY_SPACE))
// state.Down("jump") == true, state.Pressed("jump") == false
// state.Wheel().y == 0.0
```

## API Overview

- **Errors**: `InputErrorKind` (`InvalidAction`, `InvalidConfig`), `InputError` (`New`, `ToString`).
- **Events**: `InputEvent` — `KeyDown(I32)`, `KeyUp(I32)`, `MouseMove(F64, F64)`, `MouseDown(I32)`, `MouseUp(I32)`, `MouseWheel(F64, F64)`, `TouchStart(I64, F64, F64)`, `TouchMove(I64, F64, F64)`, `TouchEnd(I64)`, `PadButtonDown(I32, I32)`, `PadButtonUp(I32, I32)`, `PadAxis(I32, I32, F64)`.
- **Constants & Helpers**: `DEFAULT_DEADZONE` (`0.15`), `KEY_*`, `MOUSE_*`, `PAD_BUTTON_*`, `PAD_AXIS_*`, `Vec2` (`New`, `Zero`), `InputConfig` (`Default`), `IsFiniteF64`, `ApplyDeadzone`.
- **`InputMap`**: `New`, `NewWithLimits`, `BindKey`, `BindPadButton`, `ActionCount`, `BindingCount`.
- **`InputState`**: `New`, `NewWithConfig`, `Feed`, `EndFrame`, `Down`, `Pressed`, `Released`, `Axis`, `MousePos`, `MouseDown`, `Wheel`, `TouchCount`, `TouchPos`, `PadAxis`.

## Performance Baselines

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`, `warmup=50ms`):

| Benchmark | `0.1.4` Baseline | `0.1.5` Optimized | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedKeyEvents10k` | 133.1 us | **104.9 us** | **1.27×** | 0 B | 0 |
| `BenchAxisDeadzone10k` | 52.1 us | **34.4 us** | **1.51×** | 0 B | 0 |
| `BenchEndFrame` | 63.3 ns | **37.0 ns** | **1.71×** | 0 B | 0 |
| `BenchActionLookup` | 217.7 us | **76.1 us** | **2.86×** | 0 B | 0 |

## Known Limitations

- Pure logic state machine only; window-system event pumping and IME composition text are out of scope.
- No gesture recognition (pinch/swipe/double-tap) or radial 2D stick deadzone (axes are normalized independently per axis).
- `InputState` snapshots `InputMap` at creation time; rebinding requires constructing a new `InputState`.
- `InputState` is designed for single-owner frame updates (share read-only `InputMap` across tasks, keep one `InputState` per owner).

## License

Apache-2.0 — see [LICENSE](LICENSE).
