<div align="center">

<h1>DingClef Beta</h1>

<p><strong>面向 Apple Silicon macOS 的专业级离线双谱种识谱（五线谱 + 印刷数字简谱）与主流打谱软件直出工具</strong><br/>
<em>Offline Staff &amp; Numbered-Notation (Jianpu) OMR · Engraving-Grade Direct Export for Dorico, Sibelius, MuseScore 4, Finale &amp; DAWs</em></p>

<p>
  <img src="https://img.shields.io/badge/Version-v0.10.0--beta-d9a441?style=for-the-badge" alt="Version v0.10.0-beta" />
  <img src="https://img.shields.io/badge/macOS-14.0%2B%20Apple%20Silicon-181e1a?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/OMR-100%25%20Local%20Offline-2ea44f?style=for-the-badge" alt="100% Local Offline" />
  <img src="https://img.shields.io/badge/Public%20Beta-Until%202027--09--30-0969da?style=for-the-badge" alt="Public Beta Until 2027-09-30" />
</p>

<p>
  <a href="#-下载与快速安装macos"><strong>⬇️ 下载最新版 v0.10.0-beta</strong></a> ·
  <a href="#-v0100-beta-双谱种识谱与专业工作台升级亮点"><strong>🚀 v0.10.0 升级亮点</strong></a> ·
  <a href="#-历史版本更新记录changelog"><strong>📜 历史版本更新</strong></a> ·
  <a href="#-实机界面与打谱软件导入实测"><strong>🎼 实机导入效果</strong></a> ·
  <a href="#-基于-mac-原生架构apple-silicon深度调试与开发"><strong>🍎 Mac 原生架构</strong></a> ·
  <a href="#-与开源-omr-模型及其他-omr-产品的评测对比"><strong>⚖️ 大样本评测对比</strong></a> ·
  <a href="#-支持导出格式一览"><strong>📦 12 种导出格式</strong></a> ·
  <a href="#-问题反馈规范"><strong>🐛 提交测试反馈</strong></a>
</p>

</div>

![DingClef Beta v0.10.0-beta · Apple Silicon 原生双谱种离线识别，直出 Dorico、Sibelius 与演奏版多轨 MIDI](assets/social_banner_16x9.png)

---

### ✨ 为什么选择 DingClef Beta？

传统五线谱 OCR / OMR 工具在导入 **Dorico、Sibelius、MuseScore** 时，常常把十六分音符拆成零散的单个符尾、遇到休止符或切分就断梁、丢失强弱力度与渐强渐弱记号、把 `8va` 八度记号误认成谱上怪异高音，甚至把老版 PDF 乐谱字体的编码残片变成 `‰ Œ Ó`、`œœœ` 一类的乱码标记，人工修谱往往比重新打谱还要费时。

**DingClef Beta** 围绕**「直接进专业打谱软件少修谱」**而设计：全本地 Neural OMR 识别、制谱级拍组连梁算法、MusicXML 字形与字符编码清洗、以及原生 SwiftUI macOS 体验——**您的任何乐谱 PDF 与图片永不离开本机**。

---

### 🚀 v0.10.0-beta 双谱种识谱与专业工作台升级亮点

<p align="center">
  <img src="assets/v0100_upgrade_card.png" width="880" alt="DingClef Beta v0.10.0-beta 核心迭代总览（对比 v0.9.5-beta 六大升级）" /><br/>
  <sub><strong>v0.10.0-beta 六大核心升级对比</strong>（基于 Apple Silicon 同机实测：双谱种支持、12 格式演奏版 MIDI、Sibelius/Dorico 预设净化与原稿精准复核）</sub>
</p>

- **新增印刷数字简谱识谱与自动判别**：支持五线谱与印刷数字简谱混合批处理（自动抽查页面判别、支持手动覆盖），完整转换简谱调拍、散板、高低音点、减时线、连音数字、颤音线、力度楔形与本机歌词核对。
- **新增第 12 种导出目标（演奏版多轨 MIDI）与和弦指法图**：`midi_performance` 导出真实演奏速度变化、震音/颤音/波音/回音/倚音与多分支反复房子；全格式支持吉他和弦名、六弦指法图与局部 Capo。
- **Sibelius / Dorico 预设净化与 W3C MusicXML 4.0 合规**：移除 Sibelius/Finale 强制断行与内部标签干扰、消除 Dorico 重复标题，扩充 19 类中西乐器名称与 GM 音色映射。
- **macOS 原生复核工作台**：新增 `⌘K` 命令面板（44 命令）、`⌘J`/`⌘G` 原稿小节与细节高倍恒定框宽定位、`⌘S` 本机断点进度保存、整夹与替身导入，以及检查器「打开方式」直达本机打谱软件；零 PyTorch 安装包 `363 MiB`，冷启动中位 `626.2 ms`。[查看完整更新与历史版本](CHANGELOG.md)

---

### 📸 实机界面与打谱软件导入实测

<p align="center">
  <img src="assets/app_main_v0100.png" width="880" alt="DingClef Beta v0.10.0-beta 五线谱总谱原稿定位复核界面" /><br/>
  <sub><strong>DingClef Beta v0.10.0-beta 主界面（五线谱复核视图）</strong>：左侧混合队列筛选、中间原稿高倍定位高亮圈选（<code>⌘J</code> / <code>⌘G</code>）、右侧体检报告与快捷导出</sub>
</p>

<p align="center">
  <img src="assets/app_jianpu_export_v0100.png" width="880" alt="DingClef Beta v0.10.0-beta 印刷数字简谱自动判别与 12 格式导出设置" /><br/>
  <sub><strong>DingClef Beta v0.10.0-beta 简谱自动判别与 12 目标导出配置</strong>：自动判别印刷数字简谱、一键勾选 Dorico / Sibelius / MuseScore / 演奏版多轨 MIDI（<code>midi_performance</code>）与直接「打开方式」</sub>
</p>

<details open>
<summary><strong>🎼 点击展开 / 收起 Dorico 6 与 Sibelius 实机导入对比截图</strong></summary>

<p align="center">
  <img src="assets/dorico6_chinese_score.png" width="880" alt="Dorico 6 实机导入中文标题乐谱" /><br/>
  <sub><strong>Dorico 6 实机导入</strong>：中文标题《欢乐歌（第一小提琴分谱）》准确居中、<code>8va</code> 零误识、符尾规范整洁</sub>
</p>

<p align="center">
  <img src="assets/dorico6_flute_cadenza.png" width="880" alt="Dorico 6 实机导入莫扎特长笛华彩扫描谱" /><br/>
  <sub><strong>Dorico 6 实机导入莫扎特长笛华彩扫描谱</strong>：密集十六分与三十二分音符自动按拍组连梁、零字体乱码</sub>
</p>

<p align="center">
  <img src="assets/sibelius_engraving_showcase.png" width="880" alt="Sibelius 实机导入综合制谱兼容性测试" /><br/>
  <sub><strong>Sibelius 实机导入综合测试</strong>：十六分 4+4+4+4、八分 4+4、附点 hook、三/六/七连音、带空拍切分、6/8 与双声部对齐</sub>
</p>

</details>

---

### 🎹 核心产品能力

1. **100% 本地离线识谱，零隐私上传**
   - 全部 PDF 光栅化、五线谱视觉识别、声部绑定与工程文件生成均在您的 Mac 本地 Apple Silicon（ONNX / CoreML / CPU 自动调度）离线完成。
   - **绝不上传**任何乐谱文件、截图、文件名或音符数据；无需登录账号。

2. **制谱级智能连音符尾（Beaming）与跨软件预设**
   - 基于精确有理数拍位算术自动生成标准 MusicXML 4.0 `<beam>`（`begin` / `continue` / `end` / `forward hook` / `backward hook`）与 `<tuplet>` 括号标记：
     - **规则拍型**：`4/4`、`3/4`、`2/4` 十六分按拍 `4+4+4+4` 分组，三十二分细分 `4+4`；`4/4` 与 `2/2` 纯八分按半小节合并（不跨越中线）；`6/8` / `9/8` / `12/8` 按附点四分音符拍分组（十六分支持 `2+2+2` 细分）；
     - **复杂节奏与多连音**：附点八分+十六分半连 `hook`、**3 / 5 / 6 / 7 / 9 连音**、切分节奏（`s+e+s`）、带内部空拍的切分与多连音、跨小节连线、倚音透明不打断主干连梁、弱起（Anacrusis）小节对齐；
     - **软件差异化预设**：针对 **Sibelius** 与 **Dorico 5/6** 的导入引擎习惯分别优化连梁跨越休止符策略、标题标签及自动排版标记，防止导入后产生断裂符尾或重复双标题。

3. **传统乐谱字体乱码清洗 + 中文标题保真 + `8va` 防误识**
   - **防乱码引擎**：精准拦截老版乐谱 PDF 文本层泄漏的 MacRoman / SMuFL 符号码位（如 `‰ Œ Ó`、`œœœ`、`˙`、`∑`）与异常控制字符，保证导入 Dorico / Sibelius 后谱面干净可读。
   - **中文标题与文本层**：按水平行聚类的从左到右文本重组与全链路 Unicode `NFC` 归一化，避免中文标题字符错序，并隔离首页主标题与页眉文字，不再泄漏为第 1 小节速度文字。
   - **`8va` / `8vb` / `15ma` 防误识**：结合 PDF 文本锚框与无符干/无加线极端高音孤立点视觉过滤，抑制八度记号被误认为谱上超高音符头，同时完整保留真实高把位加线音符。

4. **双声部高精度守卫，杜绝“声部碰撞与游离休止符”**
   - 采用严格对向符干与水平重叠度检验，避免单声部高低音起伏旋律被误拆为两个相互碰撞的声部；对真实多声部小节按上一声部实发总时值精确计算 `<backup>`，确保声部拍位零错位。

5. **双谱种混合识别：五线谱 + 印刷数字简谱 & 多声部四重奏总谱直出**
   - 支持**单声部中西器乐分谱**（含 19 类乐器映射）、**双手钢琴大谱表**、**多声部弦乐四重奏/室内乐总谱**以及**印刷数字简谱**（自动抽查判别并支持手动覆盖）；内置吉他和弦与六弦指法图（含局部 Capo）、低对比度淡扫增强与非乐谱封面页自动拦截。

6. **原生原稿定位复核与直达工作台（`⌘K` / `⌘J` / `⌘G` / `⌘S`）**
   - 导出后即时给出总小节数、音符数、**拍值守恒率**及待核对小节清单；支持 `⌘J`/`⌘G`/`⌥←→` 在原稿高倍视野下按恒定细框聚焦目标小节、弧线或简谱字框，支持 `⌘K` 原生命令面板（44 条命令）、`⌘S` 本机断点进度保存与「打开方式」一键交付本机打谱软件。

---

### 📦 支持导出格式一览

| 软件 / 格式 | 文件扩展名 | 预设专项优化 |
| :--- | :--- | :--- |
| **Dorico 5 / 6** | `.mxl` | 保留 Dorico 智能铸版流、生成居中规范标题 `<credit>` 与干净音轨映射 |
| **Sibelius** | `.musicxml` | 显式谱号/调号/拍号属性、规避跨休止连梁撕裂与双标题叠加 |
| **MuseScore 4** | `.mxl` | 完整 MusicXML 4.0 `<beam supports="yes">` 与复合多小节休止支持 |
| **Finale** | `.musicxml` | MusicXML 4.0 Partwise 标准兼容与安全连梁策略 |
| **Guitar Pro / Notion / StaffPad** | `.mxl` | 多声部配器与标准乐器音色映射 |
| **Standard MusicXML 4.0** | `.musicxml` | 通用制谱软件无损交换格式 |
| **DAW 多轨 MIDI（Logic Pro / Cubase 等）** | `.mid` | Standard MIDI File Type 1，自动匹配弦乐/键盘 GM 音色与独立通道 |
| **演奏版多轨 MIDI（Performed MIDI）** | `.mid` | 含共享速度变化、装饰音/震音实音展开与反复跳转的演奏轨道 |
| **LilyPond** | `.ly` | LilyPond 2.24 规范可编译文本源 |
| **ABC 记谱法** | `.abc` | ABC 2.1 标准文本格式 |
| **MEI 学术编码** | `.mei` | Music Encoding Initiative 5.0 XML |
| **全格式一键打包** | `.zip` | 一键打包全部所选格式与导出说明文件（绝不含内部中间数据） |

---

### 🍎 基于 Mac 原生架构（Apple Silicon）深度调试与开发

不同于将 Web/Electron 或跨平台桌面壳层直接打包进 macOS 的方案，**DingClef Beta 从桌面交互层、模型训练环境到离线推理后端，均围绕 Mac（Apple Silicon `arm64`）原生架构深度开发与联合调优**：

- **纯原生 macOS 桌面应用（零 Electron / 零 JVM / 零浏览器内核）**：桌面端采用 **Swift 5 + SwiftUI + AppKit + PDFKit** 原生编译为 Apple Silicon `arm64` 可执行程序，直接调用 macOS 原生图形与 PDF 光栅化管线，启动轻量流畅、内存占用低，并针对 Retina 屏幕显示清晰度与制谱工作区视觉对比度进行专项调校。
- **Apple Silicon 统一内存 + Metal (MPS) 全链路训练调优**：从全分辨率音符/记号空间定位网络、节奏上下文与多连音判别模型，到重度历史扫描件抗退化蒸馏与联合时值精修模型，全部在 Apple Silicon 统一内存与 Metal (MPS) GPU 环境下完成实机训练、数值误差校准与多谱型回归压测。
- **ARM64 原生高速离线推理管线**：全栈神经网络导出为通用 ONNX（Opset 17，实测导出与训练权重最大数值偏差 `<= 1.86e-5`），在苹果芯片上通过 `arm64` NEON / CoreML / CPU 后端高效调度，常见单页高清器乐分谱端到端识谱约 **5–6 秒**即可直出工程文件。
- **深度适配 macOS 文件系统编码习惯**：针对 APFS 文件系统默认使用 `NFD` 组合字符储存中文文件名的特性，从文件名读取、PDF 标题抽取到 MusicXML 输出全程执行 Unicode `NFC` 归一化，避免中文乐谱标题导入 Dorico / Sibelius 时出现字形分裂或偏旁错序。

---

### ⚖️ 与开源 OMR 模型及其他 OMR 产品的评测对比

<p align="center">
  <img src="assets/social_benchmark_card_3x4.png" width="760" alt="DingClef vs. homr 0.7.0 大样本客观盲测对比（93 份未见 PDF · 170 页 · 29,443 基准音 + 392 行 CC0）" />
</p>

以下对比数据全部在同一台 Apple Silicon Mac 上、完全相同的公开测试文档集合与统一评测脚本下真实跑分获得，累计覆盖 **3 个独立维度（共 497 个真值评估样本 / 223+ 页真实 PDF / 37,500+ 基准音符）**。

#### 1. 大样本未见真值乐谱全面盲测（93 份 PDF / 170 页 · 29,443 个基准音符 + 20 份历史扫描 + 16 份非乐谱干扰页）

我们在涵盖 **18 份多声部弦乐四重奏总谱（15,744 音符事件）**、**39 份跨中西排版单声部器乐分谱（13,699 音符事件）**、**20 份真实历史 IMSLP 扫描乐谱（无人工精校参考）** 以及 **16 份封面/目录/纯文本非乐谱干扰 PDF** 的 **93 份未见 PDF（共 170 页）** 上，对 **DingClef OMR 核心引擎** 与开源神经 OMR 代表 **`homr 0.7.0`** 进行了完整逐文件对照：

| 评测队列与样本规模 | 衡量指标 | `homr 0.7.0`（同集实测） | DingClef OMR 核心引擎（实测） | 关键差距分析 |
| :--- | :--- | :---: | :---: | :--- |
| **多声部：18 份未见弦乐四重奏总谱**<br/>*(15,744 个真值音符事件)* | **4 声部完整恢复率**<br/>音高微平均 F1 (Micro Pitch)<br/>节奏微平均 F1 (Micro Rhythm)<br/>**音高+时值联合 F1 (Micro Joint)**<br/>小节拍值守恒率<br/>谱号识别准确率 | 14 / 18 (77.8%)<br/>77.54%<br/>77.03%<br/>**74.79%**<br/>60.78%<br/>81.94% | **18 / 18 (100%)**<br/>**95.34%**<br/>**91.17%**<br/>**88.84%**<br/>**89.25%**<br/>**100.00%** | 四重奏联合 F1 领先 **+14.05 pp**；<br/>音高领先 **+17.80 pp**，拍值守恒领先 **+28.47 pp**；<br/>`homr` 在 4 份总谱上出现声部塌缩为单声部 |
| **真值全集总计：57 份多谱型有真值 PDF**<br/>*(18 份总谱 + 39 份分谱 · 约 29,443 基准事件)* | **全集音高微平均 F1**<br/>**全集节奏微平均 F1**<br/>**全集联合微平均 F1**<br/>平均小节拍值守恒率<br/>平均谱号识别准确率 | 87.17%<br/>85.70%<br/>84.09%<br/>78.75%<br/>94.30% | **92.44%**<br/>**89.42%**<br/>**86.98%**<br/>**83.26%**<br/>**100.00%** | 音高领先 **+5.27 pp**、节奏领先 **+3.72 pp**；<br/>联合准确度领先 **+2.89 pp**；<br/>谱号 **100% 零失误** |
| **实版器乐分谱集 `parts9`（9 份）**<br/>*(含中国传统与现代出版分谱)* | **音高+时值联合微平均 F1**<br/>音高微平均 F1<br/>`v0.9.2` 联合 F1（含 `8va` / 声部优化） | 77.29%<br/>78.17%<br/>— | **83.55%**<br/>**86.58%**<br/>**85.15%** | 联合 F1 领先 **+6.26 pp ~ +7.86 pp** |
| **真实历史扫描件：20 份未修图 IMSLP PDF**<br/>*(老旧油印、倾斜、模糊、密集排版)* | 合法 MusicXML 导出率<br/>**小节自洽拍值守恒率** | 20 / 20 (100%)<br/>54.31% | **20 / 20 (100%)**<br/>**57.24%** | 复杂历史扫描节奏自洽更高 **+2.93 pp** |
| **抗干扰拦截：16 份非乐谱 PDF**<br/>*(封面、目录、前言、版权文字页)* | **非乐谱误导入率**（越低越好）<br/>误识别出的幻觉假音符数 | 7 / 16 (43.8% 误导入)<br/>16 个幻觉音符 | **0 / 16 (0% 误导入)**<br/>**0 个** | **100% 自动拦截**非乐谱页，避免污染总谱结构 |

> *客观说明：在 30 份干净排版软件直接导出的单声部测试片段上，`homr 0.7.0` 凭借其针对纯白净谱优化的序列架构可取得 94.7%–95.7% 的单谱表联合 F1（39 份单谱表合计联合 F1：homr 94.68% vs DingClef 84.78%）；但在**多声部总谱（18 份四重奏）**、**实际出版分谱**、**全集 57 份真值汇总**、**IMSLP 扫描鲁棒性**以及下方**“可编辑制谱语义完整度”**维度上，DingClef 具备大幅工程代差优势。*

#### 2. 同集 77 份真实乐谱的「可编辑制谱语义与防乱码」总审计（决定导回 Dorico / Sibelius 后的实际修谱工时）

对于真实打谱工作流而言，**只有光秃秃的音符远远不够**——没有标准 `<beam>` 连梁标签、多小节长休止、力度强弱、渐强渐弱楔形线和排练号，导回 Sibelius / Dorico 后仍需逐页手工重做排版。对上述 **77 份同集真实乐谱 PDF** 的 MusicXML 语义结构直接审计结果如下：

| 制谱核心要素（77 份乐谱输出全量统计） | `homr 0.7.0` 实测总产出 | **DingClef OMR 引擎实测总产出** | 对 Dorico / Sibelius 用户的直接收益 |
| :--- | :---: | :---: | :--- |
| **规范拍组连梁 `<beam>` 标签总量** | **0** *(0/77 文件声明支持)* | **37,270 个** *(76/77 乐谱，77/77 `<supports beam="yes">`)* | 导入即可维持 `4+4+4+4`、附点 hook、复合拍拍组连梁 |
| **力度记号（`<dynamics>`：`p / mf / f / sfz`）** | **0** | **368 个** | 演奏法与强弱层级直接带入 DAW 与总谱 |
| **渐强 / 渐弱楔形线（`<wedge>`）** | **0** | **34 个** | 乐句张力起伏记号自动还原 |
| **排练号与分段框（`<rehearsal>`）** | **0** | **47 个** | 总谱与分谱排练标记对齐 |
| **表情 / 速度术语文字（`<words>`）** | **0** | **692 个**（字体乱码泄漏：**0**） | 保留速度与演奏提示，且自动清洗老字体编码乱码 |
| **多小节长休止（`<multiple-rest>`）** | 61 个 | **192 个（3.1×）** | 管弦乐与四重奏分谱小节号不再错位 |
| **多连音结构（`<time-modification>`）** | 1,022 个 | **1,155 个** | 三连音及复杂细分节奏捕捉更全面 |

#### 3. 公开 CC0 清晰谱与扫描退化集（392 行 / 8,090 音）+ 分层多页谱（12 份 / 53 页）交叉对照

- **公开 CC0 基准与扫描退化压力集（392 个谱行 · 8,090 个音符，四子集汇总）**：

| 对比维度（392 行 / 8,090 音总计） | `homr 0.7.0`（同集基线） | **DingClef 核心引擎（同集实测）** | 实测提升 |
| :--- | :---: | :---: | :--- |
| 音高微平均 F1 (Micro Pitch F1) | 98.61% | **99.02%** | **+0.41 pp** |
| 音高 + 时值联合 F1 (Micro Joint F1) | 93.44% | **96.55%** | **+3.11 pp** |
| 音高编辑距离总错误数 (Total Pitch ED) | 160 | **108** | **总错误下降 32.5%** |
| 光栅化扫描退化压力子集（70 行 · 1,654 音）联合 F1 | 92.72% (ED 74) | **98.09% (ED 20)** | 扫描退化下联合 **+5.37 pp**，错误降 **73%** |

- **12 份复杂长文档（53 页 · 含交响/民乐总谱、低音谱号与打击乐分谱）实测**：DingClef 取得 **12 / 12 合法 XML**（`homr 0.7.0` 为 **10 / 12**，两份异常或崩溃）；同时还原 **215 vs 113** 个多小节休止、**160 vs 0** 力度、**29 vs 0** 楔形线、**205 vs 0** 排练号、**930 vs 0** 术语文字，以及 **198 vs 57（3.5×）** 多连音结构。

#### 4. 主流 OMR 开源方案与商业产品形态对比

| 对比维度 | **DingClef Beta (`v0.10.0`)** | **Audiveris（开源 JVM）** | **oemer / homr（开源 CLI）** | **传统商业桌面 / 云端 OMR** |
| :--- | :--- | :--- | :--- | :--- |
| **软件形态与上手门槛** | **Apple Silicon 原生 `.dmg` 应用**（SwiftUI 图形界面，拖入即用） | Java 桌面应用（依赖 JVM 与系统环境配置，参数较繁复） | Python 命令行工具（需配置 Conda / Python / ONNX / TensorFlow 环境） | 桌面安装版或网页/App 端（部分老牌 macOS 产品跨平台界面较陈旧） |
| **隐私与完全离线处理** | **100% 本机离线识别**（乐谱永不离开您的 Mac） | 本地运行 | 本地运行 | 云端方案需上传 PDF/图片至远端服务器；本地商业版授权较重 |
| **多声部、连梁与制谱语义完整度** | **18/18 四重奏 100% 分谱对齐** + `37,270` 规范 `<beam>` + 力度/渐强/排练号/多小节休止完整导出 | 通用标准 MusicXML 导出，导回常需手动梳理连梁与跨页声部 | 无力度/渐强/排练号，`<beam>` 缺失，多声部易塌缩且常误认封面页 | 旗舰商业版本识别较好，中低端版本导入常见散碎符尾或字体乱码 |
| **中文标题与 `8va` 防误识** | **中文行聚类防乱序 + NFC + `8va` 文本/视觉双过滤** | 中文文本易漏识或受字体编码影响 | 不提取中文标题文本，`8va` 易误识为超高音音符 | 西文识别较好，多数方案对中文乐谱标题支持有限 |
| **非乐谱封面拦截与识别体检** | **0/16 误导入 + 小节级拍值守恒与复核提示** | 需人工提前剔除非乐谱页 | 经常强行识别封面或目录页（实测 7/16 误导入） | 部分支持多页分拣与错误高亮 |
| **使用成本** | **免费公测**（截止 `2027-09-30`，无功能阉割） | 免费开源（AGPL-3.0） | 免费开源 | 通常需高额一次性买断（数千元级）或持续年费订阅 |

---

### 📜 历史版本更新记录（Changelog）

如需追溯历次公测版本的详细改进、模型迭代与实测指标，请查阅完整更新日志：**[查看完整 CHANGELOG.md](CHANGELOG.md)**。

| 版本 | 发布日期 | 核心更新摘要 | 下载与 SHA-256 校验 |
| :--- | :---: | :--- | :--- |
| **`v0.10.0-beta`** *(Latest)* | `2027-01-02` | **双谱种识谱与原生复核工作台大升级**：新增印刷数字简谱识谱与自动判别、第 12 目标演奏版多轨 MIDI、Sibelius/Dorico 预设净化与 19 类中西乐器映射、吉他指法图/Capo、原稿小节/细节定位与 `⌘K`/`⌘S` 工作台；DMG `363 MiB`，冷启动 `626.2 ms` | [下载 v0.10.0-beta](https://github.com/Dualscorer/DingClef-Beta-Releases/releases/tag/v0.10.0-beta) (`e2f9dc69...`) |
| **`v0.9.5-beta`** | `2026-12-26` | **PDF 文字层与字体清洗专项升级**：字符序列重构防叠字、保留伪粗体叠印与词内连字、过滤 `U+FFFE`/CMap 非字符与 `?## .`/`& b`/`Ï`/`<b>` 等音乐字体漏词、清理纯扫描件 `"tempo"`/`"expression"` 占位词；DMG `350 MiB`，冷启动 `359.8 ms` | [下载 v0.9.5-beta](https://github.com/Dualscorer/DingClef-Beta-Releases/releases/tag/v0.9.5-beta) (`2649aa71...`) |
| **`v0.9.4-beta`** | `2026-12-15` | **零 PyTorch 瘦身架构 + 多声部合唱/三谱号**：DMG `576→351 MiB (-39.1%)`、App `1.0G→452M (-55%)`、冷启动 `4.04×`、三谱号四重奏恢复 4 声部、SATB 合唱与男高音 8vb、纯简谱 `0/15` 误导入、公测延至 `2027-09-30` | [下载 v0.9.4-beta](https://github.com/Dualscorer/DingClef-Beta-Releases/releases/tag/v0.9.4-beta) (`0280fcf4...`) |
| **`v0.9.3-beta`** | `2026-12-09` | **钢琴大谱表专项升级（R32）**：宽间距配对 100%、缺手率 `44.95%→0.06%`、行首幽灵小节 `71.26%→7.21%`、调号跳变 `-91.4%`、音符 `imgpos` 坐标、`rhythm_v3c` + `stem_voice_v2` | [下载 v0.9.3-beta](https://github.com/Dualscorer/DingClef-Beta-Releases/releases/tag/v0.9.3-beta) (`04ee429b...`) |
| **`v0.9.2-beta`** | `2026-12-09` | **零弹窗公测体验**：彻底移除 Keychain 授权弹窗、DMG 内置 `Applications` 快捷安装、Sibelius & Dorico 6 实机导入验证、93 份 PDF + 392 行 CC0 大样本基准发布 | [下载 v0.9.2-beta](https://github.com/Dualscorer/DingClef-Beta-Releases/releases/tag/v0.9.2-beta) (`1ff22a3d...`) |
| **`v0.9.0 / v0.9.1-beta`** | `2026-12-08` | **独立公测版上线**：Apple Silicon 原生架构、11 种导出格式、制谱级 `<beam>` 连梁与防乱码引擎 | 参见 [CHANGELOG.md](CHANGELOG.md) |

---

### ⬇️ 下载与快速安装（macOS）

#### 系统要求
- **处理器**：Apple Silicon Mac（M1 / M2 / M3 / M4 / M5 系列，`arm64` 架构）
- **系统版本**：macOS 14.0 Sonoma 或更高版本
- **网络说明**：仅启动与开始识谱时需联网核对公测截止期（纯轻量 `HEAD` 请求，不传输任何文件）

#### 安装步骤
1. 前往本仓库右侧 **[Releases](https://github.com/Dualscorer/DingClef-Beta-Releases/releases)** 页面下载最新安装包（`v0.9.5-beta` / `v0.9.4-beta` / `v0.9.3-beta` / `v0.9.2-beta` 历史公测版本继续完整保留）：
   - **当前公测版**：`v0.10.0-beta`（印刷数字简谱识谱、12 格式演奏版 MIDI、Sibelius/Dorico 预设净化、原稿定位复核与原生命令工作台，公测期至 `2027-09-30`）
   - **安装包**：`DingClef-Beta-0.10.0-macos-arm64.dmg`（约 `363 MiB` · `380,433,912 bytes`）
2. *（可选）校验安装包 SHA-256 完整性*：
   ```bash
   shasum -a 256 -c DingClef-Beta-0.10.0-macos-arm64.dmg.sha256
   ```
   `v0.10.0-beta` 预期校验码：
   ```text
   e2f9dc69a9ef5a5ec5334172ce7dc1b939ef7957d8d5d3754b8d263461b11a67  DingClef-Beta-0.10.0-macos-arm64.dmg
   ```
   *(保留历史版本：`v0.9.5-beta` `2649aa71216b2ed233c782a0cabb9ac66036519f64ac028cce64f7d6a8a57bcf`；`v0.9.4-beta` `0280fcf42732f1acb31acb071eaf1ec56434e6910e07a7f65962435cd5128e0c`；`v0.9.3-beta` `04ee429b0be812d3c5a034f3a8d89b18495830b101d48adf86409e74ed2416d1`；`v0.9.2-beta` `1ff22a3de8e9c823ec1b48fd575495491cfbf3cedccd7cc1f3f4007c2ae8d55b`)*
3. 双击 `.dmg` 镜像，将 **`DingClef Beta.app`** 拖入 `应用程序（Applications）` 文件夹。
4. **公测阶段首次打开指引**

   如果首次打开收到「无法验证开发者」或「Apple 无法检查此 App 是否包含恶意软件」的提示，请先确认安装包来自本仓库的 Releases，且 SHA-256 校验通过。在尝试打开 App 后，前往「系统设置 → 隐私与安全性」的「安全性」区域，点击「仍要打开」，然后在确认提示中选择「打开」。如果提示 App 已损坏或会损害电脑，请停止安装。[Apple 支持：在 Mac 上安全地打开 App](https://support.apple.com/zh-cn/102445)

---

### 🔒 公测有效期与隐私声明

- **公测试用截止期**：**`2027-09-30 23:59:59 (UTC+8)`**（到期前 30 天内提供应用内提醒，支持从旧版平滑升级）。
- **隐私与数据安全**：所有乐谱 PDF 与图片均在您本地设备内存与本地目录中完成光栅化、识别与格式转换，**绝不会上传任何乐谱文件、音符内容或个人信息**；程序仅在启动与识谱前通过轻量 HTTPS `HEAD` 请求读取公共网络时间响应头以核对公测截止期。自愿「一键反馈此页」仅在用户确认后于本机生成单页 ZIP，绝不自动上传。
- 详情请查阅 [PRIVACY.md](PRIVACY.md) 与 [LICENSE](LICENSE)。

---

### ❓ 常见问题（FAQ）

<details>
<summary><strong>1. 为什么在部分极低清或手写扫描谱上，某些小节被标注了“建议复核”？</strong></summary>

当扫描件墨迹极淡、局部粘连或小节实得拍值与拍号存在轻微出入时，DingClef Beta 会保留识谱结果并在体检区高亮对应小节号与页码，方便您在 Dorico / Sibelius 中优先核对这几小节，而不是默默掩盖异常。
</details>

<details>
<summary><strong>2. 导入 Dorico 或 Sibelius 后，为什么 6/8 拍的六个十六分音符有时还是会连成一长串？</strong></summary>

MusicXML 文件本身已严格输出了 `2+2+2` 的二级细分 `<beam>` 标签；但 Dorico 与 Sibelius 在各自软件默认的“导入与制谱偏好设置（Engraving / Beam Grouping Rules）”下，可能会按打谱软件本身的默认拍型重新合并同一拍内连梁，您可在对应打谱软件的制谱选项中自由切换。
</details>

<details>
<summary><strong>3. 可以导出用于商业演出的大编制总谱吗？支持哪些页数范围？</strong></summary>

公测版支持多页 PDF 批处理、整夹/访达替身拖入及自定义页码范围；五线谱分谱/钢琴大谱表/弦乐四重奏总谱与印刷数字简谱均已完整支持，更大规模交响总谱与更高分辨率历史扫描适配仍在持续迭代中。
</details>

---

### 🐛 问题反馈规范

如您在真实打谱过程中遇到任何识谱异常、特定记号丢失或打谱软件导入问题，欢迎前往 **[Issues](https://github.com/Dualscorer/DingClef-Beta-Releases/issues)** 提交反馈！建议附上：
1. 系统版本与机型（例如：`macOS 15.x · M3 Max`）；
2. 导入的目标软件（例如：`Dorico 6.0` / `Sibelius 2024` / `MuseScore 4`）；
3. 导出异常区域的**局部截图**与异常表现说明（为尊重版权，**请勿上传受版权保护的完整出版乐谱整本 PDF**）。

---

### 🌐 English Summary

**DingClef Beta** is an offline, privacy-first Sheet Music OMR & notation export tool engineered natively for **Apple Silicon macOS (14.0+)** — built with **Swift 5 / SwiftUI / AppKit / PDFKit** and trained/calibrated natively on Apple Silicon Unified Memory & Metal (MPS) for fast ONNX `arm64` inference (zero Electron, zero JVM). It converts PDF/image scores into ready-to-edit projects for **Dorico, Sibelius, MuseScore 4, Finale, Guitar Pro, DAWs (SMF Type 1 MIDI & Performed MIDI), LilyPond, ABC, and MEI** completely on-device.

In controlled Apple Silicon benchmarks against representative open-source neural OMR (`homr 0.7.0`) across **93 unseen PDFs (170 pages · 29,443 ground-truth events)** plus **392 CC0 lines (8,090 notes)**, **DingClef** outperforms `homr 0.7.0` by **+14.05 pp** in joint pitch+duration F1 on 18 unseen string quartets (**88.84% vs. 74.79%**, with **18/18 vs. 14/18** exact 4-part recovery), **+2.89 pp** overall across all 57 GT PDFs (**86.98% vs. 84.09%**, **92.44% vs. 87.17%** pitch F1, **100% vs. 94.30%** clef accuracy), **+3.11 pp** on the 8,090-note CC0 benchmark (**96.55% vs. 93.44%**, **32.5% fewer pitch edit errors**), and **0/16 vs. 7/16** false imports on non-score documents — while emitting **37,270** engraving `<beam>` tags (**vs. 0**), **368** dynamics (**vs. 0**), **34** wedges (**vs. 0**), **47** rehearsals (**vs. 0**), **692** words (**vs. 0**), and **3.1×** multirests. Now in **`v0.10.0-beta`** (`2027-01-02`, see [CHANGELOG.md](CHANGELOG.md)), packaged as a **`363 MiB`** (`380,433,912 bytes`) zero-PyTorch ONNX + NumPy installer (`626.2 ms` median cold start, valid until `2027-09-30`), DingClef Beta introduces **printed numbered notation (Jianpu) recognition** with automatic notation-type detection, a 12th export target (**Performed MIDI** with shared tempo clock, ornaments, tremolos, and volta jumps), **Sibelius/Dorico preset cleanup** (no forced breaks or duplicate titles) with 19 instrument profiles and guitar chord frames/Capo, **W3C MusicXML 4.0 XSD** validation, and a native macOS review workbench (`⌘K` command palette, `⌘J`/`⌘G` source-page bar/detail inspection, `⌘S` local progress checkpoints, folder/alias import, and direct "Open With" handoff to installed notation editors). Previously, **`v0.9.5-beta`** (`2026-12-26`) delivered PDF text-layer & faux-bold hygiene, **`v0.9.4-beta`** (`2026-12-15`) cut DMG size by `-39.1%` with 3-clef quartet & SATB lyrics support, and **`v0.9.3-beta`** (`2026-12-09`) shipped the Piano Grand Staff upgrade (**100%** pairing, **0.06%** missing hand).
