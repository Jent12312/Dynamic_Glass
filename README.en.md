<p align="center">
  <img src="Assets/DynamicGlassLogo.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  A live island at the top of the screen and a set of daily tools for Windows 10/11.<br/>
  Native C# / .NET 8 WPF.
</p>

<p align="center">
  <a href="https://github.com/Jent12312/Dynamic_Glass/releases">
    <img src="https://img.shields.io/github/v/release/Jent12312/Dynamic_Glass?label=Release&color=2C2F36&style=flat-square" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1C1C1E?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/.NET-8.0%20WPF-4A4E5A?style=flat-square" alt=".NET 8 WPF" />
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/RU-%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-6B7280?style=for-the-badge&logoColor=white" alt="Русский" /></a>
  &nbsp;
  <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-2563EB?style=for-the-badge&logoColor=white" alt="English" /></a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Assets/WhatsNew/island_dynamic_3d.png" alt="Dynamic Island — 3D Matrix" />
      <br /><sub>Dynamic Island — 3D Matrix</sub>
    </td>
    <td align="center" width="50%">
      <img src="Assets/WhatsNew/island_dynamic_dots.png" alt="Dynamic Island — Dot Spectrum" />
      <br /><sub>Dynamic Island — Dot Spectrum</sub>
    </td>
  </tr>
</table>

---

## Features

### Island, music, and quick search

- **Media and equalizer** — current track, playback controls, wheel volume, and two live equalizer styles (*3D Matrix* and *Dot Spectrum*).
- **Smart search and built-in browser** — instant launch of Windows apps, file search with full paths, inline calculator, and opening web queries right inside the island.
- **Doesn't get in the way during work and games** — hides into an unobtrusive top arrow and auto-collapses into a mini dot in fullscreen games.

<p align="center">
  <img src="Assets/WhatsNew/island_search.png" alt="Quick search in the island" width="560" />
</p>

### Drag & Drop, Clipboard, and Events

- **Drag & Drop** — temporary shelf for files, folders, and links, quick packing into `.zip`, sending by dragging into AI or OCR.
- **Smart clipboard** — history of text, images, HEX colors, and links with quick actions (open, download, pin).
- **Events** — unified Windows notification feed right in the island.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Assets/WhatsNew/island_clip.png" alt="Smart clipboard" />
      <br /><sub>Clipboard</sub>
    </td>
    <td align="center" width="50%">
      <img src="Assets/WhatsNew/island_events.png" alt="Events feed" />
      <br /><sub>Events</sub>
    </td>
  </tr>
</table>

### QR File Transfer

Send files, folders, and links to your phone over Wi-Fi — no cables, no sign-up.

<p align="center">
  <img src="Assets/qr_share.gif" alt="QR File Transfer" width="80%" style="border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<table>
  <tr>
    <td align="center" width="33%">
      <b>To phone and back</b><br/>
      <sub>Scan the QR with your camera — download PC files or send photos from your phone</sub>
    </td>
    <td align="center" width="33%">
      <b>Straight from Drag&Drop</b><br/>
      <sub>Click "To device" on any file, folder, or app</sub>
    </td>
    <td align="center" width="33%">
      <b>Via home Wi-Fi</b><br/>
      <sub>Transfer happens directly on your network — no cloud, accounts, or limits</sub>
    </td>
  </tr>
</table>

### Widgets, AI assistant, and OCR

- **Unified widget hub** — CPU / RAM / network monitoring on the left and quick launch of tools on the right: timer/stopwatch, notes, weather, translator, currencies, calendar, app mixer, audio devices, disks, and power.
- **Built-in AI assistant** — works out of the box without a key (free model), supports your own keys for **Gemini, OpenAI, Claude, DeepSeek, Groq, OpenRouter**, and local **Ollama**; accepts screenshots and documents.
- **Smart OCR** — offline recognition of Russian/English text, images, and tables from screenshots, PDF, Word, Excel, and PowerPoint.

<table>
  <tr>
    <td align="center" width="34%">
      <img src="Assets/WhatsNew/island_widgets.png" alt="Widget hub" />
      <br /><sub>Widgets</sub>
    </td>
    <td align="center" width="33%">
      <img src="Assets/WhatsNew/island_ai.png" alt="AI assistant" />
      <br /><sub>AI assistant</sub>
    </td>
    <td align="center" width="33%">
      <img src="Assets/WhatsNew/island_weather.png" alt="Weather widget" />
      <br /><sub>Weather</sub>
    </td>
  </tr>
</table>

### Control Studio and personalization

- **Dark and light glass themes**, 4 color palettes, black-and-white **Standard** mode, and color synchronization with the track cover.
- Monitor selection on a visual map, island scale, taskbar styling, and interface sound settings.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Assets/WhatsNew/studio_visual_dark.png" alt="Control Studio — dark theme" />
      <br /><sub>Dark theme</sub>
    </td>
    <td align="center" width="50%">
      <img src="Assets/WhatsNew/studio_visual_light.png" alt="Control Studio — light theme" />
      <br /><sub>Light theme</sub>
    </td>
  </tr>
</table>

---

## VirtualBox Bridge

Quick file and text exchange between Windows and a VirtualBox VM without port forwarding and without Guest Additions:

1. Start the VM — the bridge turns on automatically (or enable it manually in *Settings → VirtualBox Bridge*).
2. Drag a file/folder onto the **Drag & Drop** shelf and click **“To VM”** (folders are packed into `.zip`, temporary files are cleaned up automatically).
3. Open the portal port address in a browser inside the VM (copied with the **URL** button — usually `http://10.0.2.2:47821/` for NAT).
4. Download files from the host or send files and text from the VM back to Windows.

---

## Hotkey

| Shortcut         | Action                          |
| ---------------- | ------------------------------- |
| `Ctrl + Alt + I` | Open / collapse Dynamic Island  |

---

## Installation and updates

1. Download the latest installer `DynamicGlass-Setup-x.y.z-x64.exe` from the [**Releases**](https://github.com/Jent12312/Dynamic_Glass/releases) page.
2. Run the installation — `.NET` is included, so nothing needs to be installed separately.

**Updates:** built-in check for new versions in *Settings → Updates* and in the tray menu. During an update, all your settings, AI chats, and API keys in `%APPDATA%\DynamicGlass` are preserved.
