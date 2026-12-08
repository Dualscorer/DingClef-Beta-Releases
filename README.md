# DingClef Beta — 公开测试分发仓（仅安装包，无源码）

**DingClef Beta** 是一款面向 **Apple Silicon (M1/M2/M3/M4/M5) macOS** 的离线五线谱光学识别（OMR）与主流打谱软件直出工具。

> ⚠️ **公测有效期提示**：本公测版统一设置试用截止日期为 **`2027-03-31 23:59:59 (UTC+8)`**。程序仅在启动与识谱前通过多源 HTTPS `HEAD` 请求核验标准网络时间（防本地时钟回拨），**您的任何乐谱 PDF / 图片与识别结果 100% 在本机离线处理，绝不上传至任何服务器**。

## 下载最新公测版

请前往右侧 **[Releases](https://github.com/Dualscorer/DingClef-Beta-Releases/releases)** 页面下载最新版 `.dmg` 安装包与 `.sha256` 校验文件：

- **当前版本**：`v0.9.1-beta`（macOS 14.0+ · Apple Silicon `arm64`）
- **安装包**：`DingClef-Beta-0.9.1-macos-arm64.dmg`

### 校验安装包完整性（可选）
```bash
shasum -a 256 -c DingClef-Beta-0.9.1-macos-arm64.dmg.sha256
```

## 安装与首次打开说明（macOS）

由于当前处于免费公测阶段、尚未上架 Mac App Store（待公测稳定后将接入 Apple Developer ID 公证与上架）：
1. 双击打开 `DingClef-Beta-0.9.1-macos-arm64.dmg`，将 **`DingClef Beta.app`** 拖入 `应用程序（Applications）` 文件夹。
2. 如首次双击时 macOS 提示“无法验证开发者”或“已损坏/来自未知开发者”，请在终端运行以下单行命令移除下载隔离标记后即可正常打开：
   ```bash
   xattr -cr "/Applications/DingClef Beta.app"
   ```
   （或在「系统设置 → 隐私与安全性」底部点击「仍要打开」。）

## 核心特性

- **直出主流打谱软件与 DAW 工程**：
  - **Dorico** (`.mxl`) · **Sibelius** (`.musicxml`) · **MuseScore 4** (`.mxl`) · **Finale** (`.musicxml`) · **Guitar Pro / Notion** (`.mxl`)
  - **Standard MusicXML 4.0** · **多轨 MIDI Type 1** (`.mid`) · **LilyPond 2.24** (`.ly`) · **ABC 2.1** (`.abc`) · **MEI 5.0** (`.mei`) · 一键全格式 `.zip` 打包
- **制谱级连音符尾与防乱码**：
  - 自动按拍组输出规范 `<beam>`（十六分 4+4+4+4 拍组、4/4 与 2/2 半小节八分、6/8 复合拍、附点半连 hook、三/五/六/七/九连音与连音括号、切分、带空拍切分与带空拍多连音、倚音透明、弱起小节对齐）；
  - 完整过滤传统 PDF 乐谱字体 MacRoman/SMuFL 码位泄露，导入 Dorico / Sibelius 不再出现乱码记号。
- **多声部总谱与真实扫描件优化**：支持四重奏/室内乐多声部自动分谱、淡扫与畸变页纠偏，以及非乐谱页面自动拦截。

## 许可与隐私

- 授权协议：闭源专有公测许可（详见 [LICENSE](LICENSE)），仅限个人评估使用至 `2027-03-31`，禁止逆向工程、反编译或再分发。
- 隐私声明：详见 [PRIVACY.md](PRIVACY.md)。
- 问题反馈：欢迎在本仓库 **[Issues](https://github.com/Dualscorer/DingClef-Beta-Releases/issues)** 提交测试反馈与截图（请勿上传受版权保护的完整出版乐谱）。
