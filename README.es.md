<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  Una isla en la parte superior de la pantalla para controlar la reproducción, agrupar archivos y abrir widgets en Windows 10 y 11.<br/>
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
  <a href="README.es.md"><img src="https://img.shields.io/badge/ES-Espa%C3%B1ol-235FC0?style=for-the-badge" alt="Español" /></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/DE-Deutsch-545D70?style=for-the-badge" alt="Deutsch" /></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-545D70?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">Vista previa interactiva</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">Descargar</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">Acceso anticipado</a>
</p>

<p align="center"><sub>Capturas de Dynamic Glass 1.5 con datos de ejemplo</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="Reproductor y espectro de audio" width="100%" /></a>
      <br /><sub>Reproductor y espectro de audio</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="Monitor del sistema y widgets" width="100%" /></a>
      <br /><sub>Monitor del sistema y widgets</sub>
    </td>
  </tr>
</table>

---

## Funciones

### Isla, música y búsqueda

- **Dynamic** — Controla las sesiones multimedia de Windows mediante SMTC. Ajusta la posición y el volumen o guarda pistas favoritas. Elige entre matriz 3D, espectro, ondas y letras sincronizadas cuando estén disponibles.
- **WebView2** — Busca aplicaciones y archivos, calcula expresiones o abre una URL. El navegador integrado incluye historial, marcadores y navegación privada.
- **Control Studio** — Selecciona el monitor, la escala y el margen superior. Ajusta el desenfoque y la transparencia de Liquid Glass, usa los colores de la portada y ordena los indicadores de batería, descargas, VPN y grabación. El modo Mini reduce el ancho del reproductor.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="Búsqueda y calculadora" width="100%" /></a>
      <br /><sub>Búsqueda y calculadora</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="Navegador integrado" width="100%" /></a>
      <br /><sub>Navegador integrado</sub>
    </td>
  </tr>
</table>

### Drop, portapapeles y eventos

- **Drop** — Agrupa archivos, carpetas y enlaces. Arrastra varios elementos a la vez o crea un archivo ZIP temporal o permanente.
- **Portapapeles** — Fija texto, imágenes, enlaces y colores HEX. La pestaña Eventos muestra notificaciones de Windows y permite silenciar aplicaciones.

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Bandeja Drop" width="690" /></a>
      <br /><sub>Bandeja Drop</sub>
</p>

### Transferencias en la red local

- **QR** — Inicia el intercambio y escanea el código desde un teléfono conectado a la misma red de confianza. Descarga archivos del PC o envíalos desde el teléfono.
- **VirtualBox** — Abre en el navegador de la máquina virtual la URL completa del puente con el token de sesión. El modo NAT usa el puerto `47821`. Ambas funciones utilizan HTTP. Mantén el enlace en privado y cierra la sesión al terminar.

### Widgets, captura y documentos

- **Widgets** — Consulta el uso de CPU, RAM y red. Abre notas, tareas, calendario, temporizador, pronóstico, traductor, mezclador de audio y controles de dispositivos.
- **Smart OCR** — Reconoce texto de una región, una imagen o un PDF con Windows OCR. Extrae contenido de DOCX, XLSX y PPTX. Copia tablas en TSV, CSV o Markdown.
- **MP4** — Graba el escritorio o una región en H.264 con Media Foundation. El editor utiliza FFmpeg para recortar segmentos y ajustar el volumen.
- **AI** — La consulta y los archivos adjuntos se envían al proveedor elegido. Se admiten Gemini, OpenAI, Claude, DeepSeek, Groq, OpenRouter, Ollama y servidores con API compatible con OpenAI.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="Grabación de pantalla" width="100%" /></a>
      <br /><sub>Grabación de pantalla</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · Texto y tablas" width="100%" /></a>
      <br /><sub>Smart OCR · Texto y tablas</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · Ajustes de cristal y visualizaciones" width="900" /></a>
      <br /><sub>Control Studio · Ajustes de cristal y visualizaciones</sub>
</p>

---

## Atajos predeterminados

| Atajo | Acción |
| --- | --- |
| `Ctrl + Shift + Space` | Expandir o contraer la isla |
| `Ctrl + Alt + M` | Alternar el modo Mini |
| `Ctrl + Shift + S` | Seleccionar una región para OCR |

## Instalación

1. Elige una versión en [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases). Las versiones de prueba aparecen en [Acceso anticipado](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions). Comprueba la versión en el nombre del archivo.
2. Ejecuta `DynamicGlass-Setup-1.5.0-x64.exe` en Windows 10 u 11 x64. El navegador requiere Microsoft Edge WebView2 Runtime. Los idiomas de OCR dependen de los componentes instalados en Windows.

## Datos y licencia

La configuración, el historial del portapapeles, las notas y los chats se guardan en `%APPDATA%\DynamicGlass`. Windows DPAPI protege las claves de API guardadas. El tiempo, las divisas y las actualizaciones pueden generar solicitudes de red al iniciar la aplicación.

Dynamic Glass es software propietario. Consulta las condiciones de uso y redistribución en la [licencia](LICENSE).

[Privacidad](https://dynamicglass.jents.online/privacy.html?lang=en) · [Soporte](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
