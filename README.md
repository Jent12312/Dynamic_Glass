<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  A desktop island for Windows 10 and 11. Control media, stage files and open widgets at the top of the screen.<br/>
  Rust · Win32 · Direct2D · DirectComposition
</p>

<p align="center">
  <a href="https://github.com/Jent12312/Dynamic_Glass/releases"><img src="https://img.shields.io/badge/Dynamic_Glass-1.5.0-355FBD?style=flat-square" alt="Dynamic Glass 1.5.0" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1C1C1E?style=flat-square" alt="Windows 10 / 11 x64" />
  <img src="https://img.shields.io/badge/Rust-Win32-4A4E5A?style=flat-square" alt="Rust / Win32" />
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-235FC0?style=for-the-badge" alt="English" /></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/RU-%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-545D70?style=for-the-badge" alt="Русский" /></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/FR-Fran%C3%A7ais-545D70?style=for-the-badge" alt="Français" /></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/ES-Espa%C3%B1ol-545D70?style=for-the-badge" alt="Español" /></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/DE-Deutsch-545D70?style=for-the-badge" alt="Deutsch" /></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-545D70?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">Interactive preview</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">Download</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">Early access</a>
</p>

<p align="center"><sub>Screenshots of Dynamic Glass 1.5 with sample data</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="Player and audio spectrum" width="100%" /></a>
      <br /><sub>Player and audio spectrum</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="System monitor and widgets" width="100%" /></a>
      <br /><sub>System monitor and widgets</sub>
    </td>
  </tr>
</table>

---

## Features

### Island, media and search

- **Dynamic** — Control Windows media sessions (SMTC), seek, change volume and save tracks. Switch between a 3D matrix, spectrum, waves and synchronized lyrics when available.
- **WebView2** — Search local apps and files, evaluate expressions or enter a URL. The built-in browser supports history, bookmarks and private sessions.
- **Control Studio** — Choose the display, scale and top offset. Adjust Liquid Glass blur and opacity, match accents to album art and arrange indicators for battery, downloads, VPN and recording. Mini uses a narrower player.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="Search and calculator" width="100%" /></a>
      <br /><sub>Search and calculator</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="Built-in browser" width="100%" /></a>
      <br /><sub>Built-in browser</sub>
    </td>
  </tr>
</table>

### Drop, clipboard and events

- **Drop** — Stage files, folders and links. Drag several items out together or create a temporary or persistent ZIP archive.
- **Clipboard** — Pin text, images, URLs and HEX colors. The Events tab lists Windows notifications and lets you mute individual apps.

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Drop shelf" width="690" /></a>
      <br /><sub>Drop shelf</sub>
</p>

### Local transfers

- **QR** — Start sharing, then scan the code from a phone on the same trusted network. Download staged files or upload files to the PC.
- **VirtualBox** — Open the bridge in the guest browser using the complete session URL, including its token. The NAT endpoint uses port `47821`. Both transfers use HTTP. Keep the link private and stop the session when finished.

### Widgets, capture and documents

- **Widgets** — Check CPU, RAM and network activity. Open notes, tasks, calendar, timer, weather, translator, audio mixer or device controls.
- **Smart OCR** — Use Windows OCR on a selected region, image or scanned PDF. Extract content from DOCX, XLSX and PPTX. Copy tables as TSV, CSV or Markdown.
- **MP4** — Record the desktop or a region in H.264 with Media Foundation. The editor uses FFmpeg for cutting and volume changes.
- **AI** — Send a prompt and selected attachments to a configured provider such as Gemini, OpenAI, Claude, DeepSeek, Groq or OpenRouter. Ollama and custom OpenAI-compatible endpoints are supported.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="Screen recorder" width="100%" /></a>
      <br /><sub>Screen recorder</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · Text and tables" width="100%" /></a>
      <br /><sub>Smart OCR · Text and tables</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · Glass presets and visualizers" width="900" /></a>
      <br /><sub>Control Studio · Glass presets and visualizers</sub>
</p>

---

## Default shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + Shift + Space` | Expand or collapse the island |
| `Ctrl + Alt + M` | Toggle Mini |
| `Ctrl + Shift + S` | Select a screen region for OCR |

## Installation

1. Choose a build in [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases). Test builds are listed under [Early access](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions). Check the installer filename for the exact version.
2. Run `DynamicGlass-Setup-1.5.0-x64.exe` on Windows 10 or 11 x64. Browser features require Microsoft Edge WebView2 Runtime. OCR languages depend on installed Windows language components.

## Data and license

Settings, clipboard history, notes and chats are stored in `%APPDATA%\DynamicGlass`. Windows DPAPI protects saved API keys. Weather, rates and update checks can contact external services at startup.

Dynamic Glass is proprietary software. See the [License](LICENSE) for use and redistribution terms.

[Privacy](https://dynamicglass.jents.online/privacy.html?lang=en) · [Support](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
