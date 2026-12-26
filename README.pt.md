<p align="center">
  <img src="docs/assets/mark.png" alt="Dynamic Glass" width="108" />
</p>

<h1 align="center">Dynamic Glass</h1>

<p align="center">
  Uma ilha no topo da tela para controlar a reprodução, reunir arquivos e abrir widgets no Windows 10 e 11.<br/>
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
  <a href="README.pt.md"><img src="https://img.shields.io/badge/PT-Portugu%C3%AAs-235FC0?style=for-the-badge" alt="Português" /></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/ZH-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545D70?style=for-the-badge" alt="简体中文" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/JA-%E6%97%A5%E6%9C%AC%E8%AA%9E-545D70?style=for-the-badge" alt="日本語" /></a>
</p>

<p align="center">
  <a href="https://dynamicglass.jents.online/?lang=en">Demonstração interativa</a> · <a href="https://dynamicglass.jents.online/?lang=en#download">Baixar</a> · <a href="https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions">Acesso antecipado</a>
</p>

<p align="center"><sub>Capturas do Dynamic Glass 1.5 com dados de exemplo</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-player.webp"><img src="docs/assets/native-player.webp" alt="Player e espectro de áudio" width="100%" /></a>
      <br /><sub>Player e espectro de áudio</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-widgets.webp"><img src="docs/assets/native-widgets.webp" alt="Monitor do sistema e widgets" width="100%" /></a>
      <br /><sub>Monitor do sistema e widgets</sub>
    </td>
  </tr>
</table>

---

## Recursos

### Ilha, música e pesquisa

- **Dynamic** — Controle as sessões de mídia do Windows via SMTC. Ajuste a posição e o volume ou salve faixas nos favoritos. Escolha entre matriz 3D, espectro, ondas e letras sincronizadas quando disponíveis.
- **WebView2** — Pesquise aplicativos e arquivos, calcule expressões ou abra uma URL. O navegador integrado oferece histórico, favoritos e navegação privada.
- **Control Studio** — Escolha o monitor, a escala e a margem superior. Ajuste o desfoque e a transparência do Liquid Glass, use as cores da capa do álbum e ordene os indicadores de bateria, downloads, VPN e gravação. O modo Mini reduz a largura do player.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-search.webp"><img src="docs/assets/native-search.webp" alt="Pesquisa e calculadora" width="100%" /></a>
      <br /><sub>Pesquisa e calculadora</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-browser.webp"><img src="docs/assets/native-browser.webp" alt="Navegador integrado" width="100%" /></a>
      <br /><sub>Navegador integrado</sub>
    </td>
  </tr>
</table>

### Drop, área de transferência e eventos

- **Drop** — Reúna arquivos, pastas e links. Arraste vários itens de uma vez ou crie um arquivo ZIP temporário ou permanente.
- **Área de transferência** — Fixe textos, imagens, links e cores HEX. A aba Eventos exibe notificações do Windows e permite silenciar aplicativos específicos.

<p align="center">
      <a href="docs/assets/native-drop.webp"><img src="docs/assets/native-drop.webp" alt="Bandeja Drop" width="690" /></a>
      <br /><sub>Bandeja Drop</sub>
</p>

### Transferências na rede local

- **QR** — Inicie o compartilhamento e leia o código com um celular conectado à mesma rede confiável. Baixe arquivos do computador ou envie arquivos do celular para o computador.
- **VirtualBox** — Abra a URL completa da ponte com o token de sessão no navegador da máquina virtual. O modo NAT usa a porta `47821`. As duas funções usam HTTP. Mantenha o link em sigilo e encerre a sessão após a transferência.

### Widgets, captura e documentos

- **Widgets** — Monitore CPU, memória e rede. Acesse notas, tarefas, calendário, temporizador, previsão do tempo, tradutor, mixer de áudio e dispositivos.
- **Smart OCR** — Use o Windows OCR em uma região da tela, imagem ou PDF. Extraia conteúdo de DOCX, XLSX e PPTX. Copie tabelas em TSV, CSV ou Markdown.
- **MP4** — Grave a tela ou uma região em H.264 com o Media Foundation. O editor usa FFmpeg para cortar trechos e ajustar o volume.
- **AI** — A solicitação e os anexos selecionados são enviados ao provedor escolhido. Há suporte para Gemini, OpenAI, Claude, DeepSeek, Groq, OpenRouter, Ollama e servidores com API compatível com a OpenAI.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/native-recorder.webp"><img src="docs/assets/native-recorder.webp" alt="Gravação de tela" width="100%" /></a>
      <br /><sub>Gravação de tela</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/native-ocr.webp"><img src="docs/assets/native-ocr.webp" alt="Smart OCR · Texto e tabelas" width="100%" /></a>
      <br /><sub>Smart OCR · Texto e tabelas</sub>
    </td>
  </tr>
</table>

<p align="center">
      <a href="docs/assets/native-studio.webp"><img src="docs/assets/native-studio.webp" alt="Control Studio · Predefinições de vidro e visualizações" width="900" /></a>
      <br /><sub>Control Studio · Predefinições de vidro e visualizações</sub>
</p>

---

## Atalhos padrão

| Atalho | Ação |
| --- | --- |
| `Ctrl + Shift + Space` | Expandir ou recolher a ilha |
| `Ctrl + Alt + M` | Alternar o modo Mini |
| `Ctrl + Shift + S` | Selecionar uma região para OCR |

## Instalação

1. Escolha uma versão em [GitHub Releases](https://github.com/Jent12312/Dynamic_Glass/releases). As versões de teste ficam em [Acesso antecipado](https://github.com/Jent12312/Dynamic_Glass/releases#release-Beta_versions). Confira o número da versão no nome do arquivo.
2. Execute `DynamicGlass-Setup-1.5.0-x64.exe` no Windows 10 ou 11 x64. O navegador requer o Microsoft Edge WebView2 Runtime. Os idiomas de OCR dependem dos componentes de idioma instalados no Windows.

## Dados e licença

As configurações, o histórico da área de transferência, as notas e os chats ficam em `%APPDATA%\DynamicGlass`. O Windows DPAPI protege as chaves de API salvas. A previsão do tempo, as cotações e a verificação de atualizações podem gerar solicitações de rede na inicialização.

O Dynamic Glass é um software proprietário. Consulte a [licença](LICENSE) para conhecer os termos de uso e redistribuição.

[Privacidade](https://dynamicglass.jents.online/privacy.html?lang=en) · [Suporte](https://dynamicglass.jents.online/support.html?lang=en) · [support@jents.online](mailto:support@jents.online)
