# 莫奈花园 · Monet Garden

基于 Unity 与 3D Gaussian Splatting 的沉浸式艺术探索体验。

## Windows x64 · 2026-12-19

**[下载 Windows 键鼠版（132 MB）](https://github.com/Elena9931/monet-garden-vr/releases/download/v0.2.0/MonetGarden-Windows-x64-20261219.zip)** · [发布页](https://github.com/Elena9931/monet-garden-vr/releases/tag/v0.2.0) · [SHA-256 校验清单](https://github.com/Elena9931/monet-garden-vr/releases/download/v0.2.0/SHA256SUMS.txt)

完整解压后运行 `MonetGarden.exe`，保留同目录下的所有文件和文件夹。无需头显。

从地球上选择吉维尼，跟随莫奈的英文对话走进水园。试着在清晨、正午和黄金时刻观察池塘，再走到岸边的金色观察点，面向日本桥保持视角约 3 秒。花园会逐渐变成与所选光线对应的画作，随后自动返回地球。

- WASD 移动，鼠标转向，Shift 奔跑，Esc 暂停。
- 按 T 打开光线钟盘，或按 1 / 2 / 3 切换光线。按 X 可再次打开导览。

**本次仅更新 Windows 体验包。** 新交互尚未移植到 PICO 4 Ultra，也未进行本次更新的头显实测。

## 历史版本与源码

- [PICO 4 APK · 2026-10-11](https://github.com/Elena9931/monet-garden-vr/releases/download/v0.2.0/MonetGarden_PICO4_FieldFix_20261011.apk) 为 0.1.2-fieldfix（ARM64）。原有真机记录仅适用于该 APK。详见 [PICO 说明](PICO/README.md) 和 [设备记录](Documentation/PICO_READINESS.md)。
- [Windows 与 PICO 源码快照 · 2026-10-25](https://github.com/Elena9931/monet-garden-vr/releases/download/v0.2.0/MonetGarden_Windows_and_PICO_Source_2026-10-25.zip) 不包含 12 月的 Windows 更新。重建旧工程需恢复有许可的 3DGS-VFX、PICO SDK 和集成配置。

## PICO 头显版（历史版本）

从同一Releases下载 `MonetGarden_PICO4_FieldFix_20261011.apk`（0.1.2-fieldfix，ARM64）。独立工程在 [PICO/](PICO/README.md)，具有头部追踪、控制器射线与世界空间引导。左摇杆移动/入口旋转，右摇杆30°转向，扳机选择，A/X重新居中或开关引导。

作者已确认完成PICO适配与真机验证；保存日志记录了一次完整设备循环，原作停留10.0449秒。本次没有重新连接头显录屏，以下16张新截图全部属于Windows111。PICO版使用262144点移动端副本，不能把桌面画面直接当作头显画质。[完整状态](Documentation/PICO_READINESS.md)。

## Windows 111 历史档案 · 2026-10-25

> 以下流程、按键、截图和构建说明仅对应 10 月工程。测试环境为 Windows、RTX 4070 Laptop GPU、Direct3D 12。12 月的体验请参考页首说明。

![10 月 Windows 体验画面](Documentation/Screenshots111/07_Explore.png)

## Windows 完整体验顺序

1. 拖动地球，松开后有惯性减速。点击法国吉维尼发光红点，查看地点卡片。
2. 点击卡片进入水上花园，约 2.4 秒交叉淡入。
3. 阅读右侧三页引导：花园介绍、印象派、寻找观察点。第一页可滚动，按 Continue 翻页，第三页按 Confirm 确认任务。
4. 使用 WASD 沿岸边探索。任务确认后还需实际移动，再寻找岸边金色光点。近似观察点靠近起始区域。
5. 返回观察区域、面向日本桥并调整俯仰；出现 `Hold your gaze` 后保持位置和视角约 3 秒。无需额外按键触发。
6. 自动播放约 7 秒的场景点化、颜料散开和画作重组。期间镜头与移动锁定。
7. 完整原作按比例展示约 10 秒，随后约 2.4 秒淡回地球，可再次进入。

观察点是用于体验的近似构图位置，未经历史资料认证。作品使用工程提供的桥梁原图，具体作品名、年份与收藏机构尚未确认。

```mermaid
flowchart TD
 A[地球入口] --> B[选择吉维尼地点卡]
 B --> C[淡入花园]
 C --> D[三页引导并 Confirm]
 D --> E[自由探索]
 E --> F[观察位置与方向对齐并保持3秒]
 F --> G[7秒高斯点化与颜料重组]
 G --> H[完整原作展示10秒]
 H --> I[淡回地球]
 I --> A
 E -->|M 返回地图| A
 E -->|R 重置引导和出生点| D
 E -->|Guide 重读| D
 A --> J[其他地点仅为未来扩展]
```

## 操作

| 输入 | 实际作用 |
|---|---|
| 地球上鼠标拖动 | 旋转地球，松开后惯性减速 |
| 点击吉维尼红点，再点击卡片 | 选择地点并进入花园 |
| Continue / Previous / Confirm | 引导翻页、返回、确认观察任务 |
| WASD / 左 Shift | 行走 / 加速（探索阶段） |
| 鼠标 | 捕获鼠标后调整视角 |
| Tab | 切换视角操作与 UI 交互；UI 模式会暂停移动和观察计时 |
| Esc | 释放鼠标并进入 UI 交互；用 Tab 恢复探索 |
| Guide / − / × | 重开 / 收起 / 关闭引导；关闭不能替代 Confirm |
| R | 探索时回到出生点，重新开始三页引导和探索任务 |
| M | 探索时返回地球 |
| G | 探索时切换附加动态环境层 |
| Alt+F4 | 关闭 Windows 程序 |

转化和原作展示期间，R / M / G 不作为跳过操作。没有发现多结局或额外可进入的目的地。

## 真实流程截图

所有正式截图来自本次 `111` 的 Unity Play 实际运行，1920×1080；没有生成、修饰或替换游戏画面。使用普通鼠标键盘完成路线，临时编辑器观察器仅记录画面和状态，没有移动玩家或改变时间。完整 16 张、操作说明和原始帧校验见 [截图对应表](Documentation/SCREENSHOT_INDEX_111.md)。

| 地球与卡片 | 引导与观察 |
|---|---|
| ![地球](Documentation/Screenshots111/01_Globe.png) | ![引导](Documentation/Screenshots111/04_GuideGarden.png) |
| ![地点卡](Documentation/Screenshots111/02_GivernyCard.png) | ![观察](Documentation/Screenshots111/09_ObserveBridge.png) |

| 转化中段 | 画作重组 |
|---|---|
| ![颜料散开](Documentation/Screenshots111/11_PigmentScatter.png) | ![重组](Documentation/Screenshots111/12_PaintingAssembly.png) |

![完整原作](Documentation/Screenshots111/14_OriginalPainting.png)

## 工程查看与构建

源码使用 Git LFS 保存 PLY。克隆后执行 `git lfs pull`，避免导入文本指针。安装 Unity 2022.3.62f3c1 和 Windows Build Support，恢复有许可的 **3DGS-VFX 2.0.0** 依赖后，打开 `Assets/Scenes/MonetGarden_Prototype.unity`。其余 SampleScene 是示例，不是本次入口。

第三方插件源码因其许可限制未随公开仓库提供；直接下载 Windows 包即可体验。[依赖恢复说明](Documentation/DEPENDENCIES_111.md) 记录了插件和本项目 HLSL 的集成要求。源码不是零依赖开箱即用工程。

使用菜单 `Tools > Monet Garden > Build Windows Demo` 构建到工程内 `Builds/MonetGarden111/MonetGardenVR.exe`。发布副本的 Build Settings 已选中原型场景；原始 `111` 的默认 Build Settings 仍为 SampleScene，本次构建明确指定真实入口。

## 核对材料

- [版本差异与更新方案](Documentation/VERSION_COMPARISON_111.md)
- [本次运行测试记录](Documentation/VERIFICATION_2026-10-25.md)
- [截图对应表](Documentation/SCREENSHOT_INDEX_111.md)
- [依赖与源码限制](Documentation/DEPENDENCIES_111.md)
- [第三方资源声明](THIRD_PARTY_NOTICES.md)

旧交接文档、Validation、ProcessShots 和 ROUND2 报告保留为开发历史；其中历史通过数量、旧截图和日期不代表本次重新验证结果。以以上本次核对材料为准。
