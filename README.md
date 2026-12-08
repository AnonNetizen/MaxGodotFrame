# MaxGodotFrame

**简体中文** | [English](README.en.md)

面向 Godot 4.7+ .NET 的基础通用 C# 插件，专注提供两项零业务耦合的基础能力：**可精确保存与恢复的确定性随机数流**与**宿主驱动的音乐／音效播放**。不依赖其他插件或具体游戏逻辑，同时支持 C#（含纯 C# 规则核独立引用）与 GDScript，运行时无需启用编辑器插件。

## 功能一览

| 模块 | 核心能力 | 组件 |
|---|---|---|
| 确定性随机源（纯 C# 内核） | 独立实例、`xoshiro256**` + SplitMix64 播种、UTF-8 键控确定性子 Seed 派生、无取模偏差整数采样、32 字节完整状态导入／导出 | [RandomStream](core/RandomStream.cs) |
| Godot RNG 包装 | 面向 GDScript 与 Godot 节点的 Variant 兼容封装（有符号 `long` 位模式、子流派生与 `PackedByteArray` 状态） | [FrameRandom](runtime/FrameRandom.cs) |
| 音乐与音效播放 | 单通道背景音乐切换／保进度、带并发上限与树暂停语义的多声道音效池、总线路由与统一停止清理 | [FrameAudio](runtime/FrameAudio.cs) |

## 安装与编译

- **环境要求**：Godot 4.7.2 .NET 与 .NET 8 SDK。
- **接入方式**：将本仓库根目录放在宿主工程 `addons/max_godot_frame/`；宿主 `.csproj` 保留 Godot 默认源码包含规则与 `<EnableDynamicLoading>true</EnableDynamicLoading>`。
- **纯 C# 项目独立引用**：纯规则库或测试项目可直接引用 [`core/MaxGodotFrame.Random.csproj`](core/MaxGodotFrame.Random.csproj)。若 Godot 主工程已改用项目引用方式接入该内核，请在宿主 `.csproj` 中排除 `addons/max_godot_frame/core/**/*.cs` 以免重复编译，运行时包装（`runtime/`）仍随 Godot 主工程编译。

---

## 功能模块详解

### 1. 确定性随机源（`RandomStream` & `FrameRandom`）

- **算法与无偏采样**：[RandomStream](core/RandomStream.cs) 采用 `xoshiro256starstar-splitmix64-v1`，通过 SplitMix64 从 `ulong` 种子初始化独立实例；`NextInt(int exclusiveMaximum)` 在 `[0, exclusiveMaximum)` 内以拒绝采样消除取模偏差，要求上限大于 0。
- **完整快照恢复**：`ExportState()` 返回独立的 32 字节小端序状态副本；`ImportState(algorithm, state)` 会校验算法标识、字节长度与非全零状态，输入非法时抛出异常且保留原状态。恢复随机序列时需同时保存算法标识与 32 字节状态，不可只存初始种子。
- **确定性子 Seed 派生（`SubSeedDerivation`）**：`RandomStream.DeriveSeed(masterSeed, key)` 采用 `fnv1a64-splitmix64-v1`，根据主种子与非空 UTF-8 键名稳定派生 64 位子种子（不依赖进程级 `string.GetHashCode()`）；`CreateSubStream(masterSeed, key)` 与 `ReseedSub(masterSeed, key)` 可直接生成互不干扰的子流。
- **Godot / GDScript 包装**：[FrameRandom](runtime/FrameRandom.cs) 将种子暴露为有符号 `long`（保留完整 64 位比特）、将状态暴露为 `PackedByteArray`，并提供 `GetSubSeedDerivation()`、`DeriveSubSeed(masterSeed, key)`、`ReseedSub(masterSeed, key)` 与 `CreateSubStream(masterSeed, key)`；`RestoreState` 在参数无效时报错并返回 `false`。

```csharp
using MaxGodotFrame.Random;

var rng = new RandomStream(42);
byte[] saved = rng.ExportState();
int firstRoll = rng.NextInt(10);

var restored = new RandomStream(0);
restored.ImportState(RandomStream.Algorithm, saved);
// restored.NextInt(10) == firstRoll

var shopRng = RandomStream.CreateSubStream(42, "shop");
var combatRng = RandomStream.CreateSubStream(42, "combat");
```

```gdscript
var rng = load("res://addons/max_godot_frame/runtime/FrameRandom.cs").new()
rng.Reseed(42)
var saved: PackedByteArray = rng.ExportState()
var value: int = rng.NextInt(10)
assert(rng.RestoreState(rng.GetAlgorithm(), saved))
assert(rng.NextInt(10) == value)

var shop_rng = rng.CreateSubStream(42, "shop")
var combat_rng = rng.CreateSubStream(42, "combat")
assert(rng.DeriveSubSeed(42, "shop") != rng.DeriveSubSeed(42, "combat"))
```

> 同一个随机源实例不支持多线程并发调用；不同实例状态完全隔离。

### 2. 音乐与音效播放（`FrameAudio`）

[FrameAudio](runtime/FrameAudio.cs) 继承 `Node`（默认 `ProcessMode = Always`），加入场景树后即可使用：

- **背景音乐 `PlayMusic(AudioStream stream)`**：内部复用单个音乐 `AudioStreamPlayer`；传入相同且正在播放的资源时保持当前进度，是否循环由音频流自身设置决定；支持 `PauseMusic(bool paused)` 与 `StopMusic()`。
- **并发音效池 `PlayEffect(AudioStream stream, bool pauseWithTree = true)`**：按 `MaxVoices`（默认 `8`，允许范围 `1–32`）限制同时发声数量，超出时停止最早播放的音效并自动回收节点；`pauseWithTree = true` 随场景树暂停，`false` 适用于暂停菜单或设置界面的实时试听（GDScript 需显式传入两个参数）。
- **总线路由与清理**：通过 `MusicBus` / `EffectsBus` 指定宿主已配置的音频总线（默认均为 `Master`，插件不新建总线）；提供 `GetVoiceCount()`、`StopEffects()` 与 `StopAll()`，并在 `_ExitTree()` 自动停止播放与释放流引用。

```csharp
var audio = new MaxGodotFrame.FrameAudio { MusicBus = "Music", EffectsBus = "SFX", MaxVoices = 12 };
AddChild(audio);
audio.PlayMusic(musicStream);
audio.PlayEffect(clickSfx, pauseWithTree: false);
```

```gdscript
var audio = load("res://addons/max_godot_frame/runtime/FrameAudio.cs").new()
add_child(audio)
audio.PlayMusic(preload("res://music.wav"))
audio.PlayEffect(preload("res://click.wav"), false)
```

---

## 职责边界

- **RNG 与音频完全正交**：音频模块不读取 RNG，RNG 不持有全局静态流。
- **严格精简范围**：本插件不包含存档文件系统、用户设置面板、本地化字典、日志系统或默认音画资产；随机流用途、音频总线音量、静音与存档读写时机均由宿主工程负责。
- 建议引擎退出前调用 `StopAll()` 并预留一个混音周期，让音频线程干净释放循环流。

## 许可

采用 [MIT License](LICENSE)。算法来源与公共领域声明见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。随源码请保留 Godot 生成的 `.cs.uid` 文件。
