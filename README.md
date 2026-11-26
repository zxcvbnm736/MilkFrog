# 奶蛙桌宠 · MilkFrog

> 一个会陪你打字的透明桌面宠物 —— 你敲键盘，它就笑起来。
>
> Windows 10 / 11 x64 · .NET Framework 4.8 · WPF · 无网络依赖

![设置面板预览](settings-preview.png)

奶蛙来自一段 `奶蛙大小.mp4`：把视频里的奶蛙逐帧抠成透明序列，再用光流补帧重建出连续的笑与收笑动作，最后交给 WPF 透明窗口渲染成桌面宠物。**它不是 Live2D，也不是骨骼动画**，而是一条视频衍生的、可随时打断的逐帧动作时间轴。

---

## 目录

- [功能特性](#功能特性)
- [效果与交互](#效果与交互)
- [技术栈](#技术栈)
- [动作系统是怎么做的](#动作系统是怎么做的)
- [参考的开源项目](#参考的开源项目)
- [与 Live2D 的关系](#与-live2d-的关系)
- [源码结构](#源码结构)
- [快速开始](#快速开始)
- [构建与重新生成素材](#构建与重新生成素材)
- [测试与验证](#测试与验证)
- [隐私说明](#隐私说明)
- [声明](#声明)

---

## 功能特性

### 键盘驱动的情绪反应

- 在其他软件里敲键盘时，奶蛙会**逐渐笑起来**并持续循环大笑；按住按键产生的重复输入同样能触发。
- 停止打字 **0.85 秒**后开始收笑：
  - **简单笑** —— 抱肚子大笑，幅度较小，**3.2 秒**内逐渐收回表情与动作；
  - **难绷** —— 使用视频后半段的弯腰、捂头、后仰、笑倒等完整动作，按当前姿势增加复位时间，笑倒后约 **9 秒**才回到第一帧。
- **恢复过程中再次输入会沿当前姿态接着笑**，不会闪回第一帧；循环接缝处减速，避免姿势跳变。
- 安静时有轻微呼吸起伏。

### 桌面互动

| 操作 | 效果 |
| --- | --- |
| 拖动奶蛙 | 移动到桌面其他位置 |
| 在奶蛙身上滚动滚轮 | 调整大小（80–520，默认 160，记住上次选择） |
| 单击奶蛙 | 摸摸、摇摆和爱心 |
| 双击奶蛙 | 挠痒痒并大笑 |
| 右键奶蛙 | 互动、休息、笑声、设置、隐藏、退出 |
| 双击托盘图标 | 打开设置 |
| `Ctrl + Alt + F` | 显示 / 隐藏奶蛙 |
| `Ctrl + Alt + S` | 打开设置 |

### 桌面行为

- **窗口不抢焦点**：奶蛙始终不会抢走其他软件的键盘焦点。
- **置顶 / 鼠标穿透**：开启穿透后鼠标操作会落到奶蛙后面的窗口，从托盘菜单可关闭。
- **休息模式**：停止响应键盘与鼠标，但手动摸摸等仍可用。
- **托盘常驻**：关闭设置面板只收起面板，桌宠继续陪你；真正退出用右键或托盘菜单。
- **单实例**：运行期间重复打开 exe，会直接唤出设置。
- **可选的视频原声**：默认关闭，开启后音量随笑容强度淡入淡出。

### 界面

设置面板采用**液态玻璃风格**：透明叠层、圆润边缘、高光与系统背景模糊。Windows 11 使用系统 Acrylic（`DWMWA_SYSTEMBACKDROP_TYPE` / `DWMSBT_TRANSIENTWINDOW`），旧版系统回退到兼容的模糊效果。可调「大小」「收笑」「等待」，切换「笑声」「鼠标互动」「置顶」「穿透」「休息」。

---

## 技术栈

| 层 | 使用的技术 |
| --- | --- |
| 运行环境 | **.NET Framework 4.8**（Windows 10 / 11 通常已内置），单文件 exe，无安装包 |
| UI / 渲染 | **C# + WPF**（`PresentationFramework`、`PresentationCore`、`WindowsBase`），`AllowsTransparency` 透明置顶窗口，逐帧 `WriteableBitmap` 显示 |
| 桌面集成 | **Win32 P/Invoke**：全局键盘活动监听、系统托盘、窗口样式与鼠标穿透、DWM 背景材质 |
| 动画控制 | 自研连续动作时间轴 + Hermite 缓动（开始 / 循环 / 结束 / 中途打断），帧解码缓存上限 72 帧 |
| 素材生成（离线） | **Python 3.10+**：Pillow、NumPy、**OpenCV**（GrabCut 白底抠图、双向光流补帧） |
| 构建 | **PowerShell**（`build.ps1`，调用 Windows .NET Framework 编译器）+ `MilkFrog.csproj`（Visual Studio 工程） |

> 运行 exe **不需要** Python、Node、浏览器或任何开发工具，**也不需要联网**。Python 与 OpenCV 只在重新处理原始视频时使用。

---

## 动作系统是怎么做的

整段视频的 **462 帧全部被利用**，最终生成为 **988 帧 / 60 fps** 的透明序列：

```text
开头（凝视）      → 平静与入笑
连续笑声片段      → 循环大笑
后半段            → 弯腰、捂头、后仰、笑倒
末尾              → 切回站立，作为平静时的小动作
```

- 白底用 **GrabCut** 分离，浅色肚皮与牙齿会保留；再用**双向光流补帧**把 462 帧扩成 60 fps 的连续动作。
- 避开原视频 **15.167 秒**处的剪辑跳变（`sceneCutSourceFrame: 455`）。
- 音频取原视频约 **2.05–4.35 秒**片段，转成 44.1 kHz 单声道 WAV，首尾各做约 50 ms 淡化。
- 关键帧索引记录在 [`assets/animation.json`](assets/animation.json)：`loopStart: 126`、`simpleEnd: 208`、`intenseEnd: 908`、`idleStart: 923` / `idleCount: 65`。

动作被抽象为三段（`Start` / `Loop` / `End`）加一条连续位置曲线，因此「笑到一半停下」「恢复途中再输入」都能接得上，而不是重新播一遍。

---

## 参考的开源项目

开发前检索了 GitHub 上的同类桌面宠物项目，主要借鉴**架构分层与动作组织思路**。详见 [RESEARCH.md](RESEARCH.md)，其中记录了检索时的固定提交链接。

### 1. VPet — 主要架构参考

- 仓库：<https://github.com/LorisYounger/VPet>
- 检索时提交：`2dc1fadd65748d1f725ce25b6f97dd727453d795`
- 许可：**Apache-2.0**（自带动画有独立素材声明）
- 参考点：
  - `VPet-Simulator.Windows` / `Core` / `Tool` 的分层，以及 **WPF 宿主 + PNGAnimation + GraphCore + 交互显示层**的组织方式；
  - `GraphInfo` 把动作拆成 **`A_Start` / `B_Loop` / `C_End`**，`IGraph` 维护播放与结束行为 —— 本项目沿用这个**动作分段**思路，并用连续位置 + Hermite 缓动解决「途中停止 / 再次输入」。
- 本项目**未打包**其源码、库或角色素材，也不以其作为运行依赖。

参考源文件：
[`Graph/GraphInfo.cs`](https://github.com/LorisYounger/VPet/blob/2dc1fadd65748d1f725ce25b6f97dd727453d795/VPet-Simulator.Core/Graph/GraphInfo.cs) ·
[`Graph/IGraph.cs`](https://github.com/LorisYounger/VPet/blob/2dc1fadd65748d1f725ce25b6f97dd727453d795/VPet-Simulator.Core/Graph/IGraph.cs) ·
[`README.md`](https://github.com/LorisYounger/VPet/blob/2dc1fadd65748d1f725ce25b6f97dd727453d795/README.md)

### 2. BongoCat Next — 功能组织参考

- 仓库：<https://github.com/liwenka1/bongo-cat-next>
- 检索时提交：`c88ec564ff18e689bb1725f3cf6a11d211a17172`
- 许可：**MIT**
- 参考点：Tauri 2 + Next.js 的方案，以及**键盘驱动、透明窗口、独立设置窗、系统托盘、置顶与鼠标穿透**的功能安排；`src/hooks/use-keyboard.ts` 把系统输入事件与角色动作处理**解耦**的做法。
- 未采用其路线的原因：它的原生模式依赖 **Live2D 模型资产**（`.model3.json`、`.moc3`、纹理），而本项目只有一段 MP4。Windows 端的输入监听与显示代码均为独立实现。

参考源文件：
[`README.md`](https://github.com/liwenka1/bongo-cat-next/blob/c88ec564ff18e689bb1725f3cf6a11d211a17172/README.md) ·
[`src/hooks/use-keyboard.ts`](https://github.com/liwenka1/bongo-cat-next/blob/c88ec564ff18e689bb1725f3cf6a11d211a17172/src/hooks/use-keyboard.ts)

### 3. Petto — 调研后未采用

- 仓库：<https://github.com/funnycups/petto>
- 许可：**GPL-3.0**
- 主要围绕 Live2D 助手、Kage / Live2DViewerEX 模型渲染接入、语音与聊天。本项目不需要语音识别、聊天服务或外部模型渲染器，因此**没有选用**其运行架构。

### 借鉴与独立性说明

本项目为**独立实现**：仅参考上述项目的**分层结构与交互设计思路**，没有直接复制其代码或角色素材，也没有把 VPet 作为运行依赖。发布包中的奶蛙图像与笑声均由用户提供的视频生成。

---

## 与 Live2D 的关系

这版是**视频衍生的透明逐帧 2D 桌宠**：

- **不是** Cubism 骨骼模型，**不包含** `.moc3` / `.model3.json` 加载器；
- 当前未包含分层绘图或 Live2D 模型，只提供 MP4 衍生素材；
- 平静终点确实使用视频第一帧；摸摸与跳跃则是额外的位移、旋转和爱心叠加。

如果后续要做原生 Live2D 版，只需提供奶蛙的 Cubism 模型及表情参数 —— 现有的输入监听、托盘和动作状态管理可以继续使用，**只需把渲染层替换为 Cubism**。

---

## 源码结构

> ⚠️ **说明**：本仓库当前发布的是**可运行版本 + 素材 + 文档**，`src/` 与 `tools/` 下的源码尚未包含在内。下面列出的是完整工程的目录组织，供了解实现结构。

```text
src/Motion.cs          连续动作控制、笑容恢复与中途打断
src/Native.cs          Windows 键盘 / 鼠标活动监听
src/PetWindow.cs       透明窗口、显示、托盘、拖动、互动与音频
src/SettingsWindow.cs  陪伴设置（玻璃面板）
src/Preferences.cs     本地选项与位置保存
src/FrameStore.cs      完整视频动画、最多 72 帧的解码缓存
src/Program.cs         程序入口与单实例
src/SelfTest.cs        动作连续性验证
tools/prepare_assets.py  视频抠图与双向光流补帧
tools/make_preview.py    根据实际动作控制器时间轴生成 GIF
tools/RenderCheck.cs     离屏界面和动画资源检查
build.ps1             使用 Windows .NET Framework 编译器构建
MilkFrog.csproj       Visual Studio 项目
assets/               透明逐帧序列、animation.json、笑声 WAV
release/              构建输出目录（由 build.ps1 生成，已在 .gitignore 中忽略）
```

> 本仓库根目录已附带可运行的 `奶蛙桌宠.exe` 及其依赖的 `assets/`、`frog.ico`。

---

## 快速开始

1. 打开本仓库根目录的 `奶蛙桌宠.exe`（自己构建时则位于 `release/`）。
2. **不要把 exe 单独移走** —— 同目录的 `assets`、`frog.ico` 和配置文件需要保留；压缩包须先完整解压。
3. 若之前启动的测试版还在运行，先从托盘菜单选「退出奶蛙」，再打开最终版。

运行环境为 .NET Framework 4.8，Windows 10 / 11 通常已包含。

> 设置与位置保存在 `%LOCALAPPDATA%/MilkFrog/settings.json`。

---

## 构建与重新生成素材

已有素材时，在项目目录执行：

```powershell
.\build.ps1 -OutputDirectory "$PWD\release\"
```

需要重新处理视频时，用 Python 3.10+ 安装 `tools/requirements.txt`，然后：

```powershell
python tools/prepare_assets.py 'D:\508\奶蛙大小.mp4'
```

该步骤会把 PNG 和图标输出到 `release`。视频白底用 GrabCut 分离，浅色肚皮与牙齿得到保留。最终发布包已包含所需音频，无需重新转换。

---

## 测试与验证

测试入口为 `奶蛙桌宠.exe --self-test`，结果写入程序同目录的 `self-test-results.txt`。`--diagnostics` 仅用于开发排查，输出当前动作、帧位置及活动次数，**不写入按键内容**；正常启动不生成该文件。

已完成的验证：

- 最终程序编译成功，无编译警告。
- 连续输入 15 秒仍循环大笑，循环无姿势跳变。
- 3.2 秒收回笑容，准确回到开头姿态。
- 恢复过程中再次输入不跳帧。
- 两分钟不规律输入和多次打断保持连续。
- 难绷循环到达最后笑倒的姿势，后半段动作均可播放。
- 在难绷的后段姿势中切换为简单笑，姿势保持连续。
- 笑倒后缓慢复位，不会立即切回站立。
- 暂停输入监听效果与手动互动规则通过。
- 完整视频及待机过渡帧全部解码成功；玻璃设置界面已完成离屏渲染检查。
- 最小尺寸 80 生效，图像缓存上限为 72 帧。
- 首次运行时观测到真实键盘活动计数增加、进入 `Laughing` 状态，之后返回 `Calm` / 第 0 帧。

实机界面测试中，用户按 Esc 停止了界面控制，因此没有继续执行完整的拖动、穿透、多显示器及原声播放交互验收。修改后的最终版使用离屏渲染和动作测试验证；系统模糊效果未再次进行实机截图验收。

`settings-preview.png` 是玻璃面板的离屏渲染预览，底图为用于检查透明度的示意渐变，不是桌面截图。

---

## 隐私说明

程序**只检查「发生了按键」的事件**，不解析按键代码，**不读取、不记录、不上传**输入文字，也不联网。

---

## 声明

- 角色形象与笑声素材来自使用者自行提供的视频，版权归原权利人所有，本仓库仅作技术演示。
- 参考项目版权归各自作者所有：VPet（Apache-2.0）、BongoCat Next（MIT）、Petto（GPL-3.0）。本项目为独立实现，未包含上述项目的代码或素材。
- 本仓库尚未添加开源许可证；如需转载或商用，请先联系作者。
