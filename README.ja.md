<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  Windows 10 / 11 の画面上部でメディアの再生、ファイルの一時保管、ウィジェットの操作ができるデスクトップアプリです。<br/>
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
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-235FC0?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">操作デモ</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">ダウンロード</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">早期アクセス</a>
</p>

<p align="center"><sub>サンプルデータを使用した Dynamic Glass 1.5 の画面</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="プレーヤーとオーディオスペクトル" width="100%" /></a>
      <br /><sub>プレーヤーとオーディオスペクトル</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="システムモニターとウィジェット" width="100%" /></a>
      <br /><sub>システムモニターとウィジェット</sub>
    </td>
  </tr>
</table>

---

## 主な機能

### アイランド、音楽、検索

- **Dynamic** — SMTC 経由で Windows のメディアセッションを操作し、再生位置や音量の調整、曲のお気に入り登録ができます。3D マトリクス、スペクトル、波形の表示に対応し、同期歌詞がある場合は再生中の行を表示できます。
- **WebView2** — アプリやファイルの検索、数式の計算、URL の入力に対応します。内蔵ブラウザーでは履歴、ブックマーク、プライベートブラウズが使えます。
- **Control Studio** — モニター、表示倍率、上端からの距離を指定します。Liquid Glass のぼかしと透明度、ジャケットに合わせた配色、バッテリー、ダウンロード、VPN、録画の表示順を調整できます。Mini モードではプレーヤーの幅が狭くなります。

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="検索と電卓" width="100%" /></a>
      <br /><sub>検索と電卓</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="内蔵ブラウザー" width="100%" /></a>
      <br /><sub>内蔵ブラウザー</sub>
    </td>
  </tr>
</table>

### Drop、クリップボード、イベント

- **Drop** — ファイル、フォルダー、リンクを一時保管します。複数の項目をまとめてドラッグしたり、一時保存用または保管用の ZIP を作成したりできます。
- **クリップボード** — テキスト、画像、リンク、HEX カラーを固定できます。イベントタブでは Windows の通知を確認し、アプリごとに通知をミュートできます。

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Drop ファイル置き場" width="690" /></a>
      <br /><sub>Drop ファイル置き場</sub>
</p>

### ローカルネットワークでの転送

- **QR** — 共有を開始し、同じ信頼できるネットワーク上のスマートフォンでコードを読み取ります。PC からのダウンロードと PC へのアップロードに対応します。
- **VirtualBox** — ゲスト OS のブラウザーでセッショントークンを含む完全な URL を開きます。NAT ではポート `47821` を使います。どちらの転送も HTTP を使用します。リンクは公開せず、転送後にセッションを終了してください。

### ウィジェット、画面収録、文書

- **ウィジェット** — CPU、メモリ、ネットワークの使用状況を確認できます。メモ、タスク、カレンダー、タイマー、天気、翻訳、音量ミキサー、デバイス設定を開けます。
- **Smart OCR** — Windows OCR で選択範囲、画像、PDF の文字を認識します。DOCX、XLSX、PPTX から内容を抽出し、表を TSV、CSV、Markdown 形式でコピーできます。
- **MP4** — Media Foundation でデスクトップ全体または指定範囲を H.264 で録画します。編集時のカットと音量調整には FFmpeg が必要です。
- **AI** — 入力内容と選択した添付ファイルを指定先に送信します。Gemini、OpenAI、Claude、DeepSeek、Groq、OpenRouter、ローカルの Ollama、OpenAI 互換 API に対応します。

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="画面収録" width="100%" /></a>
      <br /><sub>画面収録</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · テキストと表" width="100%" /></a>
      <br /><sub>Smart OCR · テキストと表</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · ガラスのプリセットと視覚効果" width="900" /></a>
      <br /><sub>Control Studio · ガラスのプリセットと視覚効果</sub>
</p>

---

## 既定のショートカット

| キー | 操作 |
| --- | --- |
| `Ctrl + Shift + Space` | アイランドを展開または折りたたむ |
| `Ctrl + Alt + M` | Mini モードを切り替える |
| `Ctrl + Shift + S` | OCR の対象範囲を選択する |

## インストール

1. [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases) でビルドを選択します。テスト版は「[早期アクセス](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions)」にあります。ファイル名のバージョンを確認してください。
2. Windows 10 / 11 x64 で `DynamicGlass-Setup-1.5.0-x64.exe` を実行します。ブラウザーには Microsoft Edge WebView2 Runtime が必要です。OCR の対応言語は Windows にインストールした言語機能によって異なります。

## データとライセンス

設定、クリップボード履歴、メモ、チャットは `%APPDATA%\DynamicGlass` に保存されます。保存した API キーは Windows DPAPI で保護されます。起動時に天気、為替レート、更新の確認で外部サービスに接続することがあります。

Dynamic Glass はプロプライエタリソフトウェアです。使用と再配布の条件は[ライセンス](LICENSE)をご確認ください。

[プライバシー](https://dynamicglass.jents.online/privacy.html?lang=en) · [サポート](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
