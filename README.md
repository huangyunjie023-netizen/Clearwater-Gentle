# Clearwater Gentle（澄光）

**一款以清澈水体、柔和光影和轻量反射为特色的 Minecraft Java 版光影。**

Clearwater Gentle 由 **Kimi（Moonshot AI）创建**，基于 **Mellow Shader v3.5** 修改，并根据用户的实机反馈持续调整、构建和调试。它以 Mellow 的整体风格为基础，加入参考 MakeUp 的柔和阴影与可见但不过强的缝隙光束，以及参考 miniature 的水面倒影；同时支持玻璃和冰面的轻量反射。

当前版本：**1.2.1**。

## 主要效果

- **柔和光影**：保留 Mellow 的配色与环境光，使用低分辨率动态阴影和旋转柔影，避免过强的明暗对比。
- **清澈水体**：不读取原版水纹理，保留 Mellow 水色、轻微程序化波纹和透明感。
- **真实倒影**：使用屏幕空间反射呈现岸上景物，并带有天空反射、边缘淡出与视角加权。
- **克制的体积光**：面向太阳并透过树叶、窗框或建筑缝隙观察时，可以看到不遮挡视野的光束。
- **玻璃与冰面反射**：原版玻璃、染色玻璃、玻璃板和冰面支持柔和反射。
- **低开销设计**：复用 Mellow 的渲染管线与缓冲，不新增全分辨率倒影纹理或额外阴影贴图；FAST 档位会关闭多项高耗效果。

## 安装

1. 从仓库 Releases 下载 `Clearwater-Gentle-1.2.1.zip`，**不要解压**。
2. 将 ZIP 放入 Minecraft Java 版的 `shaderpacks` 文件夹。
3. 在光影加载器中选择 **Clearwater-Gentle-1.2.1**。推荐使用与游戏版本匹配的最新 **Iris**。
4. 从 1.2 升级时，请重新选择一次 FANCY 或 FAST，或重置光影设置，以应用新的水体与光束参数。

## 档位选择

| 档位 | 定位 | 主要配置 |
| --- | --- | --- |
| **FANCY（推荐）** | 日常完整效果 | 512 阴影贴图、96 阴影距离、10＋3 反射步进与细化、3 次体积光采样、TAA、玻璃与冰面反射 |
| **FAST** | 优先流畅度 | 512 阴影贴图、64 阴影距离、8＋2 反射；关闭体积光、TAA、Bloom、玻璃反射和积水反射 |
| **FABULOUS** | 更高画面精度 | 1024 阴影贴图、16＋4 反射、6 次体积光采样；性能开销更高 |

如果帧率不足，建议先关闭玻璃与冰面反射，再关闭体积光或积水，最后切换 FAST。单纯降低倒影强度主要改变画面亮度，并不会明显减少采样开销。

## 兼容与验证

- 仅面向 **Minecraft Java 版**，不支持基岩版。
- **1.2** 已由用户在 **Minecraft 26.2＋Fabric、RTX 3050、16 GB 系统内存**环境确认整体画面效果；**1.2.1 的微调尚未实机复测**。
- 其他 26.x、1.21.x、1.20.x 及更早版本，以及 Forge／NeoForge、AMD／Intel 显卡、Linux／macOS 均未充分验证，不应视为正式支持。
- OptiFine 为实验性选择；Distant Horizons、Colorwheel、Voxy 等模组兼容性尚未验证。
- 当前构建已通过 ZIP 完整性、包结构、344 处 include 检查及 **128／128 项 GLSL 静态编译检查**，但这不能代替游戏内测试。
- 实际帧率、内存与显存占用取决于游戏版本、分辨率、视距、模组和场景，不承诺固定性能表现。

## 已知限制

- 屏幕空间反射无法完整显示屏幕外或被遮挡的物体。
- 模组玻璃未逐一适配。
- 体积光主要在面向太阳并透过缝隙观察时出现；太阳位于镜头后方或画面外时不会生成这种光束。
- 少量光束采样可能产生轻微闪烁，FANCY 的 TAA 会对其抑制。

## 来源与许可

- 基础项目：[Mellow Shader](https://codeberg.org/TheCMK/mellow-shader) v3.5，作者 **TheCMK**，对应提交 `0f7f5947b7790d10ee27263fb8e814ac7534910a`。
- 效果参考：[MakeUp-UltraFast](https://github.com/javiergcim/MakeUpUltraFast) 9.6b，作者 **Javier Garduño**；[miniature-shader](https://www.curseforge.com/minecraft/shaders/miniature-shader) 2.19，作者 **ukrech**。
- 本项目没有复制 MakeUp 或 miniature 的函数源码、纹理或完整渲染通道，运行时也无需另外安装它们。
- Mellow 的 MIT 许可、原始许可文件和编辑说明均已保留。再发布或二次修改时，请保留包内 `LICENSE`、`LICENSE-APACHE`、`CLEARWATER-NOTICE.txt` 和 `read before you edit.txt`，并遵守其中的条款。
- 请不要使用 Mellow 的名称、Logo 或截图作为本项目的宣传素材；仓库宣传图应使用自己的实机截图。

## 创作者说明

**这个光影由 Kimi（Moonshot AI）根据用户需求创建、修改、构建与调试，并在用户的实机反馈下持续迭代。**
