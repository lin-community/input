# input

[English](README.md) | 简体中文

纯 [Lin](https://github.com/linlang-dev/lin) 零依赖、确定性的输入动作映射状态机，面向游戏与交互式应用，与任何渲染后端解耦。

源码不引入 `std.net`、`std.fs`、`std.time` 或任何 FFI，可直接编译至 Native、`wasm32` 与 `js`。

## 核心特性

- **动作映射（`InputMap`）**：支持为同一动作绑定多个键盘按键与手柄按钮，自动去重并校验动作/绑定数量上限。
- **帧步进边沿生命周期（`InputState`）**：
  - `Down`、`Pressed`、`Released` 状态严格免疫操作系统按键连发（key repeat）。
  - 多键同绑引用计数：仅当该动作关联的最后一个按键/按钮松开时才触发 `Released`。
  - 同帧点按（按下并松开）在 `EndFrame()` 前同时保留 `Pressed` 与 `Released`，`Down` 为 `false`。
  - 快照隔离：`InputState.New(map)` 时构建内部快照，后续修改 `InputMap` 不影响运行中的状态机。
- **零分配热路径**：`0..511` 按键码使用直接索引 CSR 表，无需哈希查找；`EndFrame()` 通过稀疏脏列表按 `O(dirty)` 清理边沿标志；触摸与手柄轴采用有界扁平数组。
- **摇杆死区归一化**：`ApplyDeadzone` 将原始值钳制到 `[-1.0, 1.0]`，死区（默认 `0.15`）以内归零，死区以外按原符号线性重映射到 `[0.0, 1.0]`（`NaN` 返回 `0.0`）。
- **鼠标与多点触摸**：鼠标坐标跨帧保持、滚轮增量帧内累加并在 `EndFrame()` 清零、快速与扩展鼠标按键以及有界多点触摸跟踪。
- **跨波次契约**：`InputEvent` 全部 12 个变体与载荷类型为稳定契约，供 `replay` 直接序列化回放。

## 安装

```toml
[dependencies]
"lin-community/input" = ">=0.1.5"
```

需要 Lin `>=0.22.0`。

## 快速开始

```lin
import input

let map = input.InputMap.New()
_ = map.BindKey("left", input.KEY_A)
_ = map.BindKey("left", input.KEY_LEFT)
_ = map.BindKey("right", input.KEY_D)
_ = map.BindKey("jump", input.KEY_SPACE)
_ = map.BindPadButton("jump", 0, input.PAD_BUTTON_SOUTH)

let state = input.InputState.New(map)

// 第 1 帧：按下空格、推左摇杆并滚动滚轮
state.Feed(.KeyDown(input.KEY_SPACE))
state.Feed(.PadAxis(0, input.PAD_AXIS_LEFT_X, 0.50))
state.Feed(.MouseWheel(0.0, 1.5))

// state.Down("jump") == true, state.Pressed("jump") == true
// state.PadAxis(0, input.PAD_AXIS_LEFT_X) == (0.50 - 0.15) / 0.85
// state.Wheel().y == 1.5

state.EndFrame()

// 第 2 帧：重复 KeyDown 不会重新触发 Pressed，滚轮增量已清零
state.Feed(.KeyDown(input.KEY_SPACE))
// state.Down("jump") == true, state.Pressed("jump") == false
// state.Wheel().y == 0.0
```

## API 概览

- **错误类型**：`InputErrorKind`（`InvalidAction`、`InvalidConfig`）、`InputError`（`New`、`ToString`）。
- **事件枚举**：`InputEvent` — `KeyDown(I32)`、`KeyUp(I32)`、`MouseMove(F64, F64)`、`MouseDown(I32)`、`MouseUp(I32)`、`MouseWheel(F64, F64)`、`TouchStart(I64, F64, F64)`、`TouchMove(I64, F64, F64)`、`TouchEnd(I64)`、`PadButtonDown(I32, I32)`、`PadButtonUp(I32, I32)`、`PadAxis(I32, I32, F64)`。
- **常量与辅助函数**：`DEFAULT_DEADZONE`（`0.15`）、`KEY_*`、`MOUSE_*`、`PAD_BUTTON_*`、`PAD_AXIS_*`、`Vec2`（`New`、`Zero`）、`InputConfig`（`Default`）、`IsFiniteF64`、`ApplyDeadzone`。
- **`InputMap`**：`New`、`NewWithLimits`、`BindKey`、`BindPadButton`、`ActionCount`、`BindingCount`。
- **`InputState`**：`New`、`NewWithConfig`、`Feed`、`EndFrame`、`Down`、`Pressed`、`Released`、`Axis`、`MousePos`、`MouseDown`、`Wheel`、`TouchCount`、`TouchPos`、`PadAxis`。

## 性能基准（Performance Baselines）

测试环境：`Lin 0.22.0-rc.1`（`aarch64-macos`），命令：`lin bench --opt speed --samples 5 --time 200ms .`（`warmup=50ms`）：

| 基准项 | `0.1.4` 基线 | `0.1.5` 优化后 | 加速比 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedKeyEvents10k` | 133.1 us | **104.9 us** | **1.27×** | 0 B | 0 |
| `BenchAxisDeadzone10k` | 52.1 us | **34.4 us** | **1.51×** | 0 B | 0 |
| `BenchEndFrame` | 63.3 ns | **37.0 ns** | **1.71×** | 0 B | 0 |
| `BenchActionLookup` | 217.7 us | **76.1 us** | **2.86×** | 0 B | 0 |

## 已知限制（Known Limitations）

- 仅提供纯逻辑输入状态机，不含平台窗口事件循环接入与输入法（IME）组合文本处理。
- 不含手势识别（捏合/滑动/双击）及二维圆形摇杆死区（当前按单轴独立归一化）。
- `InputState` 在创建时对 `InputMap` 做快照；若需改键，请重新构造 `InputState`。
- 并发使用时应共享只读 `InputMap`，每个协程/线程持有独立的 `InputState` 实例。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
