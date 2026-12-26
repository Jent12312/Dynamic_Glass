<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  Un îlot en haut de l’écran pour piloter la lecture, regrouper des fichiers et accéder aux widgets sous Windows 10 et 11.<br/>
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
  <a href="README.fr.md"><img src="https://img.shields.io/badge/FR-Fran%C3%A7ais-235FC0?style=for-the-badge" alt="Français" /></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/ES-Espa%C3%B1ol-545D70?style=for-the-badge" alt="Español" /></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/DE-Deutsch-545D70?style=for-the-badge" alt="Deutsch" /></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-545D70?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">Démo interactive</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">Télécharger</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">Accès anticipé</a>
</p>

<p align="center"><sub>Captures de Dynamic Glass 1.5 avec des données de démonstration</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="Lecteur et spectre audio" width="100%" /></a>
      <br /><sub>Lecteur et spectre audio</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="Moniteur système et widgets" width="100%" /></a>
      <br /><sub>Moniteur système et widgets</sub>
    </td>
  </tr>
</table>

---

## Fonctionnalités

### Îlot, musique et recherche

- **Dynamic** — Pilotez les sessions multimédias Windows via SMTC. Réglez le volume, déplacez la tête de lecture et ajoutez des titres aux favoris. Le lecteur affiche une matrice 3D, un spectre, des ondes ou les paroles synchronisées si elles sont disponibles.
- **WebView2** — Recherchez un fichier ou une application, évaluez une expression ou ouvrez une URL. Le navigateur intégré propose un historique, des favoris et une navigation privée.
- **Control Studio** — Choisissez l’écran, l’échelle et la marge supérieure. Ajustez le flou et la transparence de Liquid Glass, reprenez les couleurs de la pochette et placez les indicateurs de batterie, de téléchargement, de VPN et d’enregistrement. Le mode Mini réduit la largeur du lecteur.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="Recherche et calculatrice" width="100%" /></a>
      <br /><sub>Recherche et calculatrice</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="Navigateur intégré" width="100%" /></a>
      <br /><sub>Navigateur intégré</sub>
    </td>
  </tr>
</table>

### Drop, presse-papiers et événements

- **Drop** — Regroupez fichiers, dossiers et liens. Faites glisser plusieurs éléments à la fois ou créez une archive ZIP temporaire ou permanente.
- **Presse-papiers** — Épinglez du texte, des images, des liens et des couleurs HEX. L’onglet Événements regroupe les notifications Windows et permet de masquer celles de certaines applications.

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Zone de dépôt Drop" width="690" /></a>
      <br /><sub>Zone de dépôt Drop</sub>
</p>

### Transferts sur le réseau local

- **QR** — Lancez le partage et scannez le code avec un téléphone sur le même réseau de confiance. Vous pouvez récupérer des fichiers du PC ou lui en envoyer.
- **VirtualBox** — Dans le navigateur de la machine virtuelle, ouvrez l’URL complète du portail avec son jeton de session. Le mode NAT utilise le port `47821`. Les deux transferts passent par HTTP. Gardez le lien confidentiel et fermez la session après le transfert.

### Widgets, capture et documents

- **Widgets** — Surveillez le processeur, la mémoire et le réseau. Accédez aux notes, tâches, calendrier, minuteur, prévisions, traducteur, mélangeur audio et périphériques.
- **Smart OCR** — Reconnaissez le texte d’une zone, d’une image ou d’un PDF avec Windows OCR. Extrayez le contenu des fichiers DOCX, XLSX et PPTX. Copiez les tableaux au format TSV, CSV ou Markdown.
- **MP4** — Enregistrez l’écran ou une zone en H.264 avec Media Foundation. Le montage et le réglage du volume nécessitent FFmpeg.
- **AI** — Le service choisi reçoit la requête et les pièces jointes sélectionnées. Gemini, OpenAI, Claude, DeepSeek, Groq, OpenRouter, Ollama et les API compatibles avec OpenAI sont pris en charge.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="Enregistrement de l’écran" width="100%" /></a>
      <br /><sub>Enregistrement de l’écran</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · Texte et tableaux" width="100%" /></a>
      <br /><sub>Smart OCR · Texte et tableaux</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · Préréglages du verre et visualisations" width="900" /></a>
      <br /><sub>Control Studio · Préréglages du verre et visualisations</sub>
</p>

---

## Raccourcis par défaut

| Raccourci | Action |
| --- | --- |
| `Ctrl + Shift + Space` | Déployer ou réduire l’îlot |
| `Ctrl + Alt + M` | Activer ou désactiver le mode Mini |
| `Ctrl + Shift + S` | Sélectionner une zone pour l’OCR |

## Installation

1. Choisissez une version sur [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases). Les versions de test figurent dans la rubrique [Accès anticipé](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions). Vérifiez la version dans le nom du fichier.
2. Exécutez `DynamicGlass-Setup-1.5.0-x64.exe` sous Windows 10 ou 11 x64. Le navigateur nécessite Microsoft Edge WebView2 Runtime. Les langues de l’OCR dépendent des composants linguistiques installés dans Windows.

## Données et licence

Les réglages, l’historique du presse-papiers, les notes et les conversations sont dans `%APPDATA%\DynamicGlass`. Windows DPAPI protège les clés API enregistrées. La météo, les taux de change et les mises à jour peuvent entraîner des requêtes réseau au démarrage.

Dynamic Glass est un logiciel propriétaire. La [licence](LICENSE) précise les conditions d’utilisation et de redistribution.

[Confidentialité](https://dynamicglass.jents.online/privacy.html?lang=en) · [Assistance](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
