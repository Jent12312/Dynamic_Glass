<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  Островок в верхней части экрана Windows 10 и 11 для управления музыкой, файлами и виджетами.<br/>
  Rust · Win32 · Direct2D · DirectComposition
</p>

<p align="center">
  <a href="https://github.com/Jent12312/Dynamic_Glass/releases"><img src="https://img.shields.io/badge/Dynamic_Glass-1.5.0-355FBD?style=flat-square" alt="Dynamic Glass 1.5.0" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1C1C1E?style=flat-square" alt="Windows 10 / 11 x64" />
  <img src="https://img.shields.io/badge/Rust-Win32-4A4E5A?style=flat-square" alt="Rust / Win32" />
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-545D70?style=for-the-badge" alt="English" /></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/RU-%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-235FC0?style=for-the-badge" alt="Русский" /></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/FR-Fran%C3%A7ais-545D70?style=for-the-badge" alt="Français" /></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/ES-Espa%C3%B1ol-545D70?style=for-the-badge" alt="Español" /></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/DE-Deutsch-545D70?style=for-the-badge" alt="Deutsch" /></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-545D70?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=ru">Интерактивное превью</a> · <a href="https://dynamicglass.jents.online/?lang=ru#download">Скачать</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">Ранний доступ</a>
</p>

<p align="center"><sub>Снимки интерфейса Dynamic Glass 1.5 с тестовыми данными</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="Плеер и спектр" width="100%" /></a>
      <br /><sub>Плеер и спектр</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="Мониторинг системы и виджеты" width="100%" /></a>
      <br /><sub>Мониторинг системы и виджеты</sub>
    </td>
  </tr>
</table>

---

## Возможности

### Островок, музыка и поиск

- **Dynamic** — Управление медиасессиями Windows через SMTC, перемотка, громкость и избранное. Для визуализации доступны 3D-матрица, спектр и волны. Если у трека есть синхронизированный текст, островок показывает текущую строку.
- **WebView2** — В строке поиска можно найти приложение или файл, вычислить выражение и открыть URL. Во встроенном браузере есть история, закладки и приватный режим.
- **Control Studio** — Выберите монитор, масштаб и отступ от верхнего края. Настройте размытие и прозрачность Liquid Glass, цвет по обложке трека и порядок индикаторов заряда, загрузок, VPN и записи. В режиме Mini плеер занимает меньше места.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="Поиск и калькулятор" width="100%" /></a>
      <br /><sub>Поиск и калькулятор</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="Встроенный браузер" width="100%" /></a>
      <br /><sub>Встроенный браузер</sub>
    </td>
  </tr>
</table>

### Drop, буфер обмена и события

- **Drop** — Соберите на полке файлы, папки и ссылки. Перетащите несколько объектов за один раз или создайте временный либо постоянный ZIP-архив.
- **Буфер обмена** — Закрепляйте текст, изображения, ссылки и цвета HEX. На вкладке «События» можно просмотреть уведомления Windows и отключить отдельные источники.

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Полка Drop" width="690" /></a>
      <br /><sub>Полка Drop</sub>
</p>

### Передача по локальной сети

- **QR** — Запустите обмен и отсканируйте код телефоном в той же доверенной сети. Страница на телефоне позволяет скачать файлы с ПК или отправить их обратно.
- **VirtualBox** — Откройте в браузере гостевой системы полный адрес моста вместе с токеном сеанса. Для NAT используется порт `47821`. Оба способа передачи работают по HTTP. Не публикуйте ссылку и остановите сеанс после обмена.

### Виджеты, захват экрана и документы

- **Виджеты** — Мониторинг процессора, памяти и сети, заметки и задачи, календарь, таймер, погода, переводчик, микшер приложений и управление устройствами.
- **Smart OCR** — Windows OCR распознаёт текст в выделенной области, на изображениях и страницах PDF. Доступно извлечение данных из DOCX, XLSX и PPTX. Таблицы можно скопировать в TSV, CSV или Markdown.
- **MP4** — Запись экрана или области в H.264 через Media Foundation. Для обрезки и изменения громкости в редакторе нужен FFmpeg.
- **AI** — Запрос и выбранные вложения передаются указанному провайдеру. Доступны Gemini, OpenAI, Claude, DeepSeek, Groq, OpenRouter, локальная Ollama и собственный сервер с API, совместимым с OpenAI.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="Запись экрана" width="100%" /></a>
      <br /><sub>Запись экрана</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · Текст и таблицы" width="100%" /></a>
      <br /><sub>Smart OCR · Текст и таблицы</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · Пресеты стекла и визуализации" width="900" /></a>
      <br /><sub>Control Studio · Пресеты стекла и визуализации</sub>
</p>

---

## Горячие клавиши по умолчанию

| Сочетание | Действие |
| --- | --- |
| `Ctrl + Shift + Space` | Раскрыть или свернуть островок |
| `Ctrl + Alt + M` | Переключить режим Mini |
| `Ctrl + Shift + S` | Выделить область экрана для OCR |

## Установка

1. Выберите сборку в [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases). Тестовые сборки находятся в разделе «[Ранний доступ](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions)». Сверьте номер версии в имени файла.
2. Запустите `DynamicGlass-Setup-1.5.0-x64.exe` в Windows 10 или 11 x64. Для браузера нужен Microsoft Edge WebView2 Runtime. Языки OCR зависят от установленных языковых компонентов Windows.

## Данные и лицензия

Настройки, история буфера, заметки и чаты хранятся в `%APPDATA%\DynamicGlass`. Сохранённые ключи API защищены Windows DPAPI. При запуске возможны запросы прогноза погоды, курсов валют и обновлений.

Dynamic Glass — проприетарное приложение. Условия использования и распространения указаны в [лицензии](LICENSE).

[Конфиденциальность](https://dynamicglass.jents.online/privacy.html?lang=ru) · [Поддержка](https://dynamicglass.jents.online/support.html?lang=ru) · [support@jents.online](mailto:support@jents.online)
