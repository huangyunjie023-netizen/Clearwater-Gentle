# 澄域 Claritya（原 Clearwater Gentle / 澄光）

**一款面向日常可玩性的 Minecraft Java 版写实光影：清澈水体与反射、体积云、可随全部主世界群系与昼夜变化的天空/雾/环境光，以及高帧率表现。**
仓库名沿用 `Clearwater-Gentle`；重型版 1.4.0 起使用新名字 **澄域 Claritya（Claritya Heavy）**。

![澄域 Claritya 图标](icon.png)

本仓库同时提供两个分支版本：

| 版本 | 包文件 | 定位 |
| --- | --- | --- |
| **轻量版 Lite 1.3.0** | [`Clearwater-Gentle-Lite-1.3.0.zip`](Clearwater-Gentle-Lite-1.3.0.zip) | 极致性能、日常游玩首选；已在实机通过（不启用光影 250–300 FPS，启用约 200–250 FPS） |
| **重型版 Heavy 1.4.0（澄域 Claritya）** | [`Claritya-Heavy-1.4.0.zip`](Claritya-Heavy-1.4.0.zip) | 高画质、细节丰富；本仓库当前主力版本 |

> 注：Light 版和 Heavy 版是独立的 zip，请勿混用或解压。Heavy 包里的 `LITE` 档只重置旧选项，不会关闭新增效果；完整 Lite 观感请使用 Lite 1.3.0 包。

## 重型版 1.4.0（澄域 Claritya Heavy）主要特性

- **全主世界群系风格**（默认开，过渡约 7 秒，昼夜均生效）：
  - 干燥与暖色：沙漠偏黄、红沙（侵蚀恶地）偏红、恶地偏橙、木质恶地（平顶山）偏灰，几乎无云、空气干燥；
  - 湿润：丛林 / 竹林 / 红树林沼泽 / 沼泽 / 黑森林雾更浓、云更多，带湿绿空气感；热带草原偏暖偏干；
  - 森林细分：白桦林清亮、黑森林暗绿低光、原生针叶林冷冽、竹林湿润；
  - 寒冷与海洋：冰刺 / 冻洋 / 冷水洋偏蓝，雪原偏冷白，雪山通透云少，温水暖水洋偏青绿；普通海洋/沙滩/河流各有色调；
  - 蘑菇岛偏紫孢子感、樱花林柔和粉调；苍白花园明显压暗、去饱和、雾更重，更压抑；
  - 洞穴：繁茂洞穴偏绿、溶洞偏暖矿物、深暗之域压暗偏蓝（不受室外判断限制）；
  - 未知 / 模组群系用温度与降水做弱兜底。
  - 风格包含天空色调、雾密度与颜色、贴地雾/高度雾、云量与云不透明度、环境光/阳光/水色。
- **昼夜与星空**：夜晚保留各群系冷暖基调；寒冷群系（雪原 / 针叶林）夜晚出现增强极光；草甸与山地夜晚星点更密，部分星星缓慢闪烁。
- **末地**：宇宙天空（深空、银河星云、三维方向采样双层星点，无天顶/脚底贴图挤压，下半球也有星空，部分星星闪烁）；末地复用动态阴影。
- **下界**：低浓高淡的灰红分层雾与四个下界群系轻微差异（第一版风格，保持稳定）。
- **反射与光照**：屏幕空间反射 SSR（非硬件光追）、玻璃/普通冰/浮冰蓝冰反射、太阳反射单独控制、TAA、Bloom、增强的缝隙体积光（GODRAYS_STRENGTH 默认 1.0）。
- **体积云**：CLOUD_STYLE 2（默认 12 步），CLOUD_SPEED 默认 4（云变化更快）；可调质量与关闭。
- **雨雪与粒子**：雨雪外观区分、雨雾/雪雾、水面与积水双层雨滴涟漪、主世界地面程序化溅射、原版雨溅粒子调色、玄武岩三角洲灰烬粒子柔化；岩浆独立材质与暖色发光。
- **图标与性能**：自带 `shaders/icon.png` 图标；不新增全屏 pass。

## 轻量版 1.3.0（Clearwater Gentle Lite）主要特性

- 以极低开销保留 Clearwater 的清澈水体、轻量屏幕空间反射、柔和动态阴影与克制体积光。
- 水面、玻璃、普通冰/浮冰/蓝冰轻量反射；FANCY 档开启 TAA、玻璃与积水反射；FAST 档关闭高耗效果。
- 不启用重型版的大规模群系风格、体积云全套与天气粒子增强；适合追求最高帧率与日常游玩。
- 已在 26.2 Fabric + Iris 环境实机通过（用户数据：关闭光影 250–300 FPS，开启 Lite 约 200–250 FPS）。

## 档位选择

- Heavy 默认 `HEAVY` 档：体积云 12 步、SSR 12＋3、阴影 1024 / 80、实体与方块实体阴影、体积光、Bloom、TAA、反射与群系风格全开。
- 旧 `FAST` / `FANCY` / `FABULOUS` / `LITE` 档保留用于部分回退；Heavy 包内 `LITE` 档不会关闭新增效果。
- 降档顺序建议：体积云质量 → SSR 步数 → 体积光 → 阴影距离/实体阴影；各新增效果均可单独开关。

## 安装

1. 从本仓库下载需要的 zip（或 Releases），**不要解压**。
2. 将 ZIP 放入 Minecraft Java 版的 `shaderpacks` 文件夹。
3. 在 Iris（推荐最新匹配版本）中选择对应档位/包名。
4. Heavy 与 Lite 使用独立名称，不会继承旧包的选项；首次安装即使用默认配置。

## 性能与验证环境

- **实机环境**：12th Gen Intel Core i5-12450H、16 GB 内存（实际占用约 5 GB）、RTX 3050 Laptop。
- **测试设置**：视距与渲染距离均为 **8 区块**；Lunar Client 26.2（Iris 1.11.4+mc26.2）。
- **实测表现**：Heavy 1.4.0 在约 200 FPS 以上（Lunar 显示 200–300+ FPS）；Lite 1.3.0 开启约 200–250 FPS，关闭光影 250–300 FPS。
- **静态校验**：Heavy 1486 项检查 0 FAIL、内联同步 20923 组 0 漂移；Lite 1285 项 0 FAIL。静态检查不能代替其他环境实机测试。
- 其他版本、Forge/NeoForge、AMD/Intel 显卡、Linux/macOS、Distant Horizons/Voxy 兼容性尚未充分验证；OptiFine 为实验性。

## 已知限制

- 反射是屏幕空间 SSR + 天空/平面云近似，不是硬件光追；屏幕外、背后和被遮挡物体无法反射。
- 雨、雪与灰烬粒子只能改外观，不能改变生成数量、速度、碰撞或生命周期；地面溅射与涟漪为程序化近似。
- 火把等点光源没有局部阴影（仅方向/太阳阴影）；实体入水涟漪因无数据通道未实现。
- 群系风格随玩家当前所在群系平滑过渡，不是远景每个群系各有一套天空/雾。
- 玻璃“材质消失”问题已确认与光影无关；本包未改玻璃丢弃逻辑。
- Lunar Client 对新增裸布尔选项（BIOME_STYLING / BASALT_ASH_PARTICLES）有注册告警，但默认开启、功能生效；HMCL + 新版 Iris 无此问题。

## 来源、许可与 AI 协作声明

- **基础项目**：[Mellow Shader](https://codeberg.org/TheCMK/mellow-shader) v3.5，作者 **TheCMK**，对应提交 `0f7f5947b7790d10ee27263fb8e814ac7534910a`（MIT License）。
- **效果参考**：[MakeUp-UltraFast](https://github.com/javiergcim/MakeUpUltraFast) 9.6b（Javier Garduño）；[miniature-shader](https://www.curseforge.com/minecraft/shaders/miniature-shader) 2.19（ukrech）。本项目没有复制其函数源码、纹理或完整渲染通道。
- **许可**：
  - Mellow 衍生部分继续按原 **MIT / Apache** 许可分发，原 `LICENSE`、`LICENSE-APACHE`、`read before you edit.txt`、`CLEARWATER-NOTICE.txt` 均完整保留；
  - 本团队（huangyunjie023-netizen 及协作 AI）新增与修改的代码、纹理、图标、文档采用附加的 **MITNC** 条款：保留署名、**禁止商业用途**；**允许其他 AI 模型用于训练/微调/评测/提示词输入，但禁止 Anthropic（Claude）及其关联方使用**。详见 [`LICENSE-MITNC.txt`](LICENSE-MITNC.txt)（MITNC 不是 OSI 认可的标准开源许可证；如与原 MIT 许可冲突，以原许可为准）。
  - 仓库根目录的 `LICENSE-MITNC.txt` 为最新版本；若 zip 包内附带的旧许可副本与本文件不一致，以本仓库根目录版本为准。
- **许可细节、AI 协作过程、成本与完整改动说明**：见 [`AUTHOR-AND-REPO.txt`](AUTHOR-AND-REPO.txt)、[`HEAVY-1.4.0-NOTICE.txt`](HEAVY-1.4.0-NOTICE.txt) 与 [`LITE-1.3.0-NOTICE.txt`](LITE-1.3.0-NOTICE.txt)。
- **AI 协作声明（重要）**：本光影不是单纯复制或改名 Mellow，而是在用户 huangyunjie023-netizen 提出需求、决策方向并实机验收下，由 **5 个模型家族通过多 Bot 协作**完成与持续迭代：
  - DeepSeek（主控统筹、方案、部分代码与文档；约 40 元）
  - Kimi / Moonshot（攻坚 GLSL、反射、体积云、群系/大气、末地天空等；约 120 元）
  - GLM 与 Qwen 系列（脚本与校验工具、调研、独立复审、文档；合计约 50 元）
  - MiniMax（纹理分析与图像处理；约 5 元）
  - 合计 AI 协作成本约 **215 元**（用户统计）。
- 请不要使用 Mellow 的名称、Logo 或截图作为本项目的宣传素材。
- 仓库链接：<https://github.com/huangyunjie023-netizen/Clearwater-Gentle>
