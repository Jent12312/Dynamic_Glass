<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  在 Windows 10 和 11 的屏幕顶部控制媒体播放、暂存文件并打开小组件。<br/>
  Rust · Win32 · Direct2D · DirectComposition
</p>

<p align="center">
  <a href="https://github.com/Jent12312/Dynamic_Glass/releases"><img src="https://img.shields.io/badge/Dynamic_Glass-1.5.0-355FBD?style=flat-square" alt="Dynamic Glass 1.5.0" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1C1C1E?style=flat-square" alt="Windows 10 / 11 x64" />
  <img src="https://img.shields.io/badge/Rust-Win32-4A4E5A?style=flat-square" alt="Rust / Win32" />
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-545D70?style=for-the-badge" alt="English" /></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/RU-%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-545D70?style=for-the-badge" alt="Русский" /></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/FR-Fran%C3%A7ais-545D70?style=for-the-badge" alt="Français" /></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/ES-Espa%C3%B1ol-545D70?style=for-the-badge" alt="Español" /></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/DE-Deutsch-545D70?style=for-the-badge" alt="Deutsch" /></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-545D70?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-235FC0?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">交互预览</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">下载</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">抢先体验</a>
</p>

<p align="center"><sub>Dynamic Glass 1.5 界面截图，使用示例数据</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="播放器与音频频谱" width="100%" /></a>
      <br /><sub>播放器与音频频谱</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="系统监控与小组件" width="100%" /></a>
      <br /><sub>系统监控与小组件</sub>
    </td>
  </tr>
</table>

---

## 功能

### 悬浮岛、音乐与搜索

- **Dynamic** — 通过 SMTC 控制 Windows 媒体会话，调整播放进度和音量，收藏曲目。可切换 3D 点阵、频谱和波形视图。有同步歌词时可显示当前歌词。
- **WebView2** — 查找本地应用和文件、计算表达式或打开网址。内置浏览器支持历史记录、书签和隐私浏览。
- **Control Studio** — 选择显示器、缩放比例及顶部间距。调整 Liquid Glass 的模糊程度与透明度，按专辑封面匹配主题色，并排列电量、下载、VPN 和录制指示器。Mini 模式采用更窄的播放器。

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="搜索和计算器" width="100%" /></a>
      <br /><sub>搜索和计算器</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="内置浏览器" width="100%" /></a>
      <br /><sub>内置浏览器</sub>
    </td>
  </tr>
</table>

### Drop、剪贴板与事件

- **Drop** — 暂存文件、文件夹和链接。一次拖出多个项目，或创建临时或长期保留的 ZIP 压缩包。
- **剪贴板** — 固定文本、图片、链接和 HEX 颜色值。在“事件”选项卡中查看 Windows 通知，或将指定应用的通知静音。

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Drop 文件暂存区" width="690" /></a>
      <br /><sub>Drop 文件暂存区</sub>
</p>

### 局域网传输

- **QR** — 启动共享，在同一可信网络中用手机扫码。可将文件从电脑下载到手机，也可从手机上传到电脑。
- **VirtualBox** — 在虚拟机浏览器中打开包含会话令牌的完整地址。NAT 模式使用端口 `47821`。两种传输方式均使用 HTTP。请勿公开链接，传输完成后请结束会话。

### 小组件、屏幕录制与文档

- **小组件** — 查看 CPU、内存和网络使用情况。打开笔记、任务、日历、计时器、天气、翻译、音量混合器和设备管理面板。
- **Smart OCR** — 使用 Windows OCR 识别屏幕选区、图片或 PDF 中的文字。提取 DOCX、XLSX 和 PPTX 文件内容，以 TSV、CSV 或 Markdown 格式复制表格。
- **MP4** — 通过 Media Foundation 将桌面或指定区域录制为 H.264 视频。编辑器使用 FFmpeg 剪辑片段和调整音量。
- **AI** — 请求和选定的附件将发送至指定的服务。支持 Gemini、OpenAI、Claude、DeepSeek、Groq、OpenRouter、本地 Ollama 和兼容 OpenAI API 的自定义服务。

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="屏幕录制" width="100%" /></a>
      <br /><sub>屏幕录制</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · 文本和表格" width="100%" /></a>
      <br /><sub>Smart OCR · 文本和表格</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · 玻璃效果预设与音频可视化" width="900" /></a>
      <br /><sub>Control Studio · 玻璃效果预设与音频可视化</sub>
</p>

---

## 默认快捷键

| 快捷键 | 操作 |
| --- | --- |
| `Ctrl + Shift + Space` | 展开或收起悬浮岛 |
| `Ctrl + Alt + M` | 切换 Mini 模式 |
| `Ctrl + Shift + S` | 选择屏幕区域进行 OCR |

## 安装

1. 在 [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases) 选择安装包。测试版本位于“[抢先体验](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions)”。请核对文件名中的版本号。
2. 在 Windows 10 或 11 x64 上运行 `DynamicGlass-Setup-1.5.0-x64.exe`。浏览器需要 Microsoft Edge WebView2 Runtime。OCR 可用语言取决于已安装的 Windows 语言组件。

## 数据与许可

设置、剪贴板历史、笔记和聊天记录保存在 `%APPDATA%\DynamicGlass`。保存的 API 密钥受 Windows DPAPI 保护。启动时，天气、汇率和更新检查可能会向外部服务发送请求。

Dynamic Glass 是专有软件。使用和再分发条款见[许可协议](LICENSE)。

[隐私政策](https://dynamicglass.jents.online/privacy.html?lang=en) · [支持](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
