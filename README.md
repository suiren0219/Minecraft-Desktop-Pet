# Minecraft 桌宠 · 一体化陪伴版

让一个 Minecraft 风格的小人待在桌面上，跟着鼠标转头、陪你敲键盘，并可选开启进程内 AI 陪伴大脑与头顶木板告示牌气泡对话。

> 本仓库基于 [DLmember/Minecraft-Desktop-Pet](https://github.com/DLmember/Minecraft-Desktop-Pet)（上游原版由 **GPT 6 Astra** 制作）二次开发，在保留原有桌面宠物功能的基础上，为 Windows 原生版加入了进程内 AstrBot 陪伴大脑、木板气泡分段播报与 LLM 三开关控制，并将本分支开源协议调整为 **AGPL-3.0**。
>
> **免责声明**：本项目是独立粉丝作品，与 Mojang Studios 或 Microsoft 无关联，未获其授权、赞助或官方认可。Minecraft 名称及相关商标归其各自权利人所有。

## 目录

- [基础桌宠功能](#基础桌宠功能)
- [本分支新增：一体化陪伴桌宠（Windows）](#本分支新增一体化陪伴桌宠windows)
- [获取与使用](#获取与使用)
- [隐私与网络](#隐私与网络)
- [从源码构建](#从源码构建)
- [人员与致谢](#人员与致谢)
- [许可](#许可)

---

## 基础桌宠功能

完整操作细节见 [使用说明.md](使用说明.md)（Windows）与 [macos/使用说明-macOS.md](macos/使用说明-macOS.md)（macOS）。

- **皮肤与披风**：导入本地 PNG 皮肤（支持经典/纤细手臂、64×32 旧版及高清皮肤、外层开关），或输入 Java 版正版用户名 / UUID 拉取官方皮肤与披风。
- **姿态与自定义**：支持站立、坐下，以及分别保存的自定义站姿/坐姿（身体与四肢三轴旋转，不做肘膝弯曲）。
- **头部跟随**：头部跟随鼠标转动，水平/垂直灵敏度、范围、中心点与整体角度均可调。
- **键鼠互动**：站立按住 Shift 潜行；坐姿随全局按键敲击键盘（精准按键 / 双手交替），长按保持手位、打字短暂压低幅度可调；点击鼠标挥动主手（可切换左右手）。
- **桌面体验**：支持置顶、缩放、自由摆放、开机自启与完全鼠标穿透（穿透时鼠标移到可见区域会在约 0.15 秒内淡至 25% 不透明度）；30 / 60 / 90 / 120 / 144 / 165 / 240 FPS 七档，无持续动画时静止停止绘制。
- **扩展交互**：可选 **hyp 快速队伍聊天**（输入半角 `#` 自动替换为 `/p chat `，不自动发送），支持音乐音符本机音频会话响应。

> **首次启动提示**：默认开启「完全鼠标穿透」。请双击任务栏托盘图标打开控制台；需要拖动桌宠时，先取消勾选「完全鼠标穿透」（图标可能收在任务栏的隐藏图标区域）。

---

## 本分支新增：一体化陪伴桌宠（Windows）

本分支将陪伴逻辑直接内置进 Rust 主进程（`native/src/companion.rs`、`native/src/bubble.rs`、`native/src/bridge.rs`），无需常驻外部 Python 包装进程。**未配置 `companion.json` 时陪伴功能默认关闭，完全不影响基础桌宠运行。**

### 1. 进程内陪伴大脑与 LLM 三开关

在数据目录 `%APPDATA%\minecraft-desktop-pet\` 下新建 `companion.json` 即可启用陪伴功能：

```json
{
  "base_url": "http://127.0.0.1:6185",
  "key": "abk_your_api_key",
  "enabled": true,
  "auto": true,
  "poke": true,
  "clipboard_chat": true,
  "tts": true,
  "wood": "oak",
  "text_color": "#2f2f2f",
  "feed": true,
  "feed_port": 6186,
  "feed_key": "your_feed_key"
}
```

右键桌宠或托盘菜单中的 **「陪伴：开 / 关」** 子菜单可直接切换三项开关（实时写回 `companion.json`）：

| 菜单项 | 配置键 | 作用 |
| --- | --- | --- |
| 启用陪伴（AstrBot） | `enabled` | 陪伴功能总开关 |
| 自动搭话：切窗口 / 发呆 / 定时 | `auto` | 根据前台窗口切换（同应用 10 分钟防抖、LLM 最小间隔 5 分钟）、25/60 分钟发呆与 25–55 分钟定时触发搭话；**关闭后不再自动消耗 token** |
| 双击对话：读剪贴板回应 | `poke` | 0.4 秒内双击桌宠主动对话；配合 `clipboard_chat`（默认开启）可读取剪贴板文本（≤500 字且不重复）作为对话内容 |

- **接口兼容**：向 `<base_url>/api/v1/chat` 发送请求，兼容一次性 JSON 与 SSE 流式返回，自动剥离 `<think>` 等思考过程标签。
- **可选语音播报**：开启 `tts`（默认 `true`）时，通过 Windows `System.Speech` 合成临时音频并播放。

### 2. 木板告示牌气泡与分段播报

- 在桌宠头顶绘制 Minecraft 风格木板气泡，支持 12 种木板材质（`oak`、`spruce`、`birch`、`jungle`、`acacia`、`dark_oak`、`mangrove`、`cherry`、`bamboo`、`crimson`、`warped`、`pale_oak`）与自定义文字颜色（`text_color`，支持 `#RRGGBB` 或 `[R, G, B]`）。
- 长句回复按中文标点自动切分（每段不超过 60 字），逐段停留并平滑滚动播报。

### 3. 信息流轮询与本地桥接

- **信息流轮询**（`feed`，默认开启）：每 2.5 秒向 `http://<host>:<feed_port>/events?key=<feed_key>&since=<seq>` 拉取增量消息并转为气泡显示；非 JSON 响应会周期性记录到调试日志以便排查。
- **本地 TCP 桥接**：启动时仅在回环地址监听 `127.0.0.1:9528`，接收 `{"kind":"say"|"msg"|"reply","text":"...","secs":4.5}` JSON 推送并投递到气泡队列。
- **调试日志轮转**：诊断日志写入 `%TEMP%\xiaoya-pet-debug.log`，超过 1 MB 自动轮转为 `.log.1`。

---

## 获取与使用

- **使用本分支陪伴版（Windows）**：推荐按下方[从源码构建（Windows）](#从源码构建windows)自行编译 `minecraft-pet.exe`。
- **仅使用上游基础版**：可前往上游 [DLmember/Minecraft-Desktop-Pet Releases](https://github.com/DLmember/Minecraft-Desktop-Pet/releases/latest) 下载便携版（支持 Windows 10/11 x64 与 macOS 12+，无需安装 Electron 或 Java）。

---

## 隐私与网络

- **基础模式（未配置 `companion.json` 或关闭陪伴总开关）**：
  - 日常互动完全在本机处理，不记录输入文本、不上传按键。
  - 仅在主动使用「正版 ID 获取皮肤」时连接 Mojang 账号资料与纹理服务，点击「检查更新」时连接 GitHub；开启音乐音符时仅在本机查询音频会话，不录音、不上传音频。
- **陪伴模式（用户主动配置 `companion.json` 并开启对应开关）**：
  - 开启「自动搭话」时，会读取当前前台窗口进程名/标题与系统空闲时长，并发送至用户自行配置的 `base_url`；
  - 开启「双击对话」且 `clipboard_chat` 为 `true` 时，会在双击桌宠时读取剪贴板纯文本并发送至 `base_url`；
  - 开启 `feed` 时会向配置的 `feed_port` 轮询事件；本地桥接端口 `127.0.0.1:9528` 仅监听本机回环地址。
  - 以上地址与密钥完全由用户本地配置决定，项目不包含任何硬编码第三方上报服务。

---

## 从源码构建

### 从源码构建（Windows）

Windows 原生 Rust + Win32 实现，使用 CPU 绘制透明方块模型，不包含浏览器运行时。

1. 安装 Rust 的 `stable-x86_64-pc-windows-gnu` 工具链。
2. 安装 x86_64 UCRT 版 [LLVM-MinGW](https://github.com/mstorsjo/llvm-mingw/releases)（需要 `clang++.exe`、`windres.exe` 和 `x86_64-w64-mingw32-gcc.exe`）。
3. 建议将项目放在不含中文或空格的路径，运行：

```powershell
rustup toolchain install stable-x86_64-pc-windows-gnu
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build.ps1 -ToolchainBin C:\llvm-mingw\bin
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build.ps1 -Action test -ToolchainBin C:\llvm-mingw\bin
```

产物位于 `native/target/release/minecraft-pet.exe`。脚本使用 `Cargo.lock` 锁定的依赖；首次构建需联网下载依赖，可通过 `-RustToolchain` 指定已安装的 GNU 工具链版本。

目录说明：核心源码位于 `native/src`；首次启动默认配置位于 `native/default-settings.json`；内置皮肤、图标与木板贴图位于 `assets` 及 `native/assets`。

### 从源码构建（macOS）

macOS 端口继承自上游实现，复用 Rust 渲染、皮肤与动画，通过 Swift / AppKit 提供透明窗口、菜单栏、控制台、全局键盘互动及可选的 hyp 快速队伍聊天（需辅助功能授权），支持 macOS 12+（Apple Silicon / Intel 通用架构）。完整说明见 [macos/使用说明-macOS.md](macos/使用说明-macOS.md)。

构建需要 Xcode Command Line Tools、Swift 和 Rust stable：

```bash
rustup target add aarch64-apple-darwin x86_64-apple-darwin
cargo test --manifest-path native/Cargo.toml --lib --locked
scripts/build-macos.sh /absolute/path/to/output
```

默认产物为 `release/macos/Minecraft桌宠.app` 及 ZIP（脚本使用本地临时签名，未进行 Apple 公证）。

---

## 人员与致谢

- **上游项目**：[DLmember/Minecraft-Desktop-Pet](https://github.com/DLmember/Minecraft-Desktop-Pet)（原版由 GPT 6 Astra 制作）
- **上游核心维护者**：`@DLmember`（owner）、`@vanillaQAQ`（macOS 版维护者）、`@H0mble`（Linux 版贡献者）
- **上游其他贡献者**：B站@汐颜摸大鱼、B站@星蓝想睡觉、`@zsyghxf`、`@RuiShu1024`、`@Kevae12138`，以及众多提出 bug、协助测试与排查的用户
- **本分支陪伴版维护**：`@suiren0219`

---

## 许可

本分支应用代码及项目原创示例皮肤采用 **[GNU Affero General Public License v3.0](LICENSE)**（AGPL-3.0）开源。

简单说：你可以自由使用、学习、修改、分发（含商业用途），但**分发修改版，或以网络服务形式向他人提供本应用（含修改版）时，必须同样以 AGPL-3.0 公开完整对应源代码**。协议全文见 [LICENSE](LICENSE)。

第三方依赖许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 和 `native/licenses/`，各自保持原协议。用户导入的皮肤不受本项目许可证覆盖，请尊重原作者授权。
