<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  Eine Leiste am oberen Bildschirmrand für Mediensteuerung, Dateiablage und Widgets unter Windows 10 und 11.<br/>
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
  <a href="README.de.md"><img src="https://img.shields.io/badge/DE-Deutsch-235FC0?style=for-the-badge" alt="Deutsch" /></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-545D70?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">Interaktive Vorschau</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">Download</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">Vorabversionen</a>
</p>

<p align="center"><sub>Bildschirmfotos von Dynamic Glass 1.5 mit Beispieldaten</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="Player und Frequenzspektrum" width="100%" /></a>
      <br /><sub>Player und Frequenzspektrum</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="Systemmonitor und Widgets" width="100%" /></a>
      <br /><sub>Systemmonitor und Widgets</sub>
    </td>
  </tr>
</table>

---

## Funktionen

### Insel, Musik und Suche

- **Dynamic** — Windows-Mediensitzungen über SMTC steuern, die Abspielposition und Lautstärke ändern und Titel als Favoriten speichern. Zur Auswahl stehen 3D-Matrix, Spektrum, Wellen und synchronisierte Liedtexte, sofern verfügbar.
- **WebView2** — Die Suche findet lokale Programme und Dateien, berechnet Ausdrücke und öffnet URLs. Der integrierte Browser unterstützt Verlauf, Lesezeichen und private Sitzungen.
- **Control Studio** — Bildschirm, Skalierung und Abstand zum oberen Rand wählen. Unschärfe und Transparenz von Liquid Glass anpassen, Akzentfarben vom Albumcover übernehmen und Anzeigen für Akku, Downloads, VPN und Aufnahme anordnen. Der Mini-Player benötigt weniger Platz.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="Suche und Rechner" width="100%" /></a>
      <br /><sub>Suche und Rechner</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="Integrierter Browser" width="100%" /></a>
      <br /><sub>Integrierter Browser</sub>
    </td>
  </tr>
</table>

### Drop, Zwischenablage und Ereignisse

- **Drop** — Dateien, Ordner und Links sammeln, mehrere Elemente zusammen ziehen oder ein temporäres oder dauerhaftes ZIP-Archiv erstellen.
- **Zwischenablage** — Text, Bilder, Links und HEX-Farben anheften. Unter Ereignisse lassen sich Windows-Benachrichtigungen lesen und einzelne Apps stummschalten.

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Dateiablage Drop" width="690" /></a>
      <br /><sub>Dateiablage Drop</sub>
</p>

### Dateien im lokalen Netzwerk übertragen

- **QR** — Freigabe starten und den Code mit einem Smartphone im selben vertrauenswürdigen Netzwerk scannen. Dateien lassen sich in beide Richtungen übertragen.
- **VirtualBox** — Die vollständige Portaladresse samt Sitzungstoken im Browser des Gastsystems öffnen. NAT verwendet Port `47821`. Beide Verfahren nutzen HTTP. Den Link vertraulich behandeln und die Sitzung anschließend beenden.

### Widgets, Aufnahme und Dokumente

- **Widgets** — CPU, Arbeitsspeicher und Netzwerk überwachen. Notizen, Aufgaben, Kalender, Timer, Wetter, Übersetzer, Lautstärkemixer und Geräteverwaltung öffnen.
- **Smart OCR** — Windows OCR erkennt Text in Bildschirmbereichen, Bildern und PDFs. Inhalte aus DOCX, XLSX und PPTX extrahieren und Tabellen als TSV, CSV oder Markdown kopieren.
- **MP4** — Desktop oder Bildschirmbereich mit Media Foundation in H.264 aufnehmen. Für Schnitt und Lautstärkeänderungen benötigt der Editor FFmpeg.
- **AI** — Anfragen und ausgewählte Anhänge gehen an den gewählten Dienst. Unterstützt werden Gemini, OpenAI, Claude, DeepSeek, Groq, OpenRouter, Ollama und eigene Endpunkte mit OpenAI-kompatibler API.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="Bildschirmaufnahme" width="100%" /></a>
      <br /><sub>Bildschirmaufnahme</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · Text und Tabellen" width="100%" /></a>
      <br /><sub>Smart OCR · Text und Tabellen</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · Glasprofile und Visualisierungen" width="900" /></a>
      <br /><sub>Control Studio · Glasprofile und Visualisierungen</sub>
</p>

---

## Standardtastenkürzel

| Tastenkürzel | Aktion |
| --- | --- |
| `Ctrl + Shift + Space` | Insel aus- oder einklappen |
| `Ctrl + Alt + M` | Mini-Modus umschalten |
| `Ctrl + Shift + S` | Bildschirmbereich für OCR auswählen |

## Installation

1. Eine Version auf [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases) auswählen. Testversionen stehen unter [Vorabversionen](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions). Die genaue Versionsnummer ist im Dateinamen angegeben.
2. `DynamicGlass-Setup-1.5.0-x64.exe` unter Windows 10 oder 11 x64 ausführen. Der Browser benötigt die Microsoft Edge WebView2 Runtime. Die OCR-Sprachen hängen von den installierten Windows-Sprachkomponenten ab.

## Daten und Lizenz

Einstellungen, Zwischenablageverlauf, Notizen und Chats befinden sich in `%APPDATA%\DynamicGlass`. Windows DPAPI schützt gespeicherte API-Schlüssel. Wetter, Wechselkurse und Updateprüfung können beim Start Netzwerkanfragen auslösen.

Dynamic Glass ist proprietäre Software. Die [Lizenz](LICENSE) regelt Nutzung und Weitergabe.

[Datenschutz](https://dynamicglass.jents.online/privacy.html?lang=en) · [Support](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
