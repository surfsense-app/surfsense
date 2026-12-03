<div align="center">

  <img alt="SurfSense: air-gapped, private AI for confidential documents" src="www/public/homepage/banner.png" />

  <h1>SurfSense</h1>

  <p>
    <b>Air-gapped, private AI for confidential documents.</b>
    <br />
    Open-source NotebookLM alternative that runs on your computer.
  </p>

  <p>
    <a href="#what-it-does-with-each-format">Formats</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="#how-it-compares">Compare</a> ·
    <a href="#plugins">Plugins</a>
  </p>

</div>

**Redline a contract with tracked changes and comments**

https://github.com/user-attachments/assets/88326b9d-e763-46db-9635-75f9df9e8682

**Add sources from the web, then turn them into a web page**

https://github.com/user-attachments/assets/073577b7-f055-4f59-8540-330bd764aeb0

SurfSense is a free, open-source desktop app for confidential documents. A private, NotebookLM-style AI agent that researches, transforms and edits your documents, on your machine. The index stays on your disk, you pick the model, local or remote, and there is no account.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [SurfSense-Setup.7z](../../releases) | Run installer → launch SurfSense |
| **Linux x64** | [SurfSense-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [SurfSense-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Quick start

1. Install SurfSense and do the initial onboarding setup.
2. Drop your files or folders in your sources.
3. Ask the agent to search or extract or edit your files.

## What it does with each format

| Format | Research (cited answers) | Create | Edit (as a copy) | Transform |
|---|---|---|---|---|
| **PDF** | ✓ scanned pages too³ | ✓ | Fill and flatten forms; stamp watermarks, page numbers, headers, footers | Merge, split, extract, rotate, reorder pages |
| **Word** `.docx` | ✓ | ✓ or from your own `.docx` as a template | ✓ body text, as tracked changes and comments | To PDF¹ |
| **Excel** `.xlsx` | ✓ the agent also reads formulas | ✓ with formulas and native charts | ✓ cell values and formulas | Analyse with pandas, chart the results |
| **PowerPoint** `.pptx` | ✓ | ✓ or from your own `.pptx` as a template | Replace text on slides and notes; delete or duplicate slides | To PDF¹ |
| **CSV** | ✓ | — | — | Analyse with pandas, chart the results |
| **Images** PNG, JPEG, TIFF, BMP, WebP | ✓ text read by OCR³ | Images and infographics, edited by instruction² | — | Place in new documents |
| **Markdown**, plain text | ✓ | ✓ Markdown | — | — |
| **HTML** | ✓ | ✓ web page | — | — |
| **Books** EPUB, MOBI, AZW3 | ✓ without DRM | — | — | — |
| **Recordings** WAV, MP3, FLAC, Ogg Vorbis | ✓ transcribed on your machine | — | — | — |
| **Podcast** (audio) | — | ✓ with a transcript, voiced on your machine by default | — | — |
| **Mind maps, flashcards, quizzes** | — | ✓ in the app | — | — |

<sub>¹ With Office support (LibreOffice), turned on in Settings; it is never in the installer. ² Needs an image model, local or remote; none is chosen by default. ³ OCR reads Latin, Chinese and Japanese script.</sub>

Edits, conversions and PDF tools always make a new file; your original is never changed. PDF, Word and Excel do the most today, and support for the other formats keeps improving.

## Plugins

Connect them in **Settings › Plugins**: MCP servers from the plugin registry, such as DeepWiki and Notion, or any you add by URL. They stay off until you allow them.

**Built in, free:** the agent and **Add from the web**, in Sources, search the web through a SearXNG server you add in Settings › Network, and read pages and YouTube transcripts on your own connection, with no plugin and no license.

## How it compares

| | NotebookLM (now Gemini Notebook) | SurfSense |
|---|---|---|
| Runs offline / air-gapped | No | **Yes** |
| Your documents leave your machine | Yes | **No**, unless you pick a remote model |
| Can edit your files | No | **Yes** |
| Open source | No | **Apache-2.0** |
| Models | Gemini only | Any OpenAI-compatible API, or a local one |

## License

Apache-2.0. See LICENSE.
