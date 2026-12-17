# Typora ChatGPT

[简体中文](README.zh-CN.md) · **[Download ZIP](https://github.com/MiemieMethod/typora-chatgpt/archive/refs/heads/main.zip)** · [Sample document](sample.md)

A Typora theme for notes that mix prose, code and mathematics. This fork of [Suehn/typora-chatgpt](https://github.com/Suehn/typora-chatgpt) follows the Codex desktop reading layout on Windows and keeps Suehn’s original typography on macOS.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/windows-en-dark.png">
  <img src="assets/screenshots/windows-en-light.png" alt="A Windows preview with a bilingual table, a centered equation, a quotation and highlighted Python code" width="832">
</picture>

[Light preview](assets/screenshots/windows-en-light.png) · [Dark preview](assets/screenshots/windows-en-dark.png) · [Chinese sample](sample.zh-CN.md)

## Install or update

1. [Download this fork](https://github.com/MiemieMethod/typora-chatgpt/archive/refs/heads/main.zip) and extract the ZIP.
2. In Typora, open **Preferences → Appearance → Open Theme Folder**. See [Typora’s theme guide](https://support.typora.io/About-Themes/) for platform details.
3. Copy **both** `typora-chatgpt.css` and the **`typora-chatgpt` folder** into the theme folder. When updating, back up any local edits, then replace both items.
4. Restart Typora and choose **Themes → Typora Chatgpt**. Open [sample.md](sample.md) from the extracted folder to check the result.

Keep the stylesheet and its resources side by side, one level below the theme folder.

```text
themes/
├── typora-chatgpt.css
└── typora-chatgpt/
    ├── sans-sc.woff2
    ├── sans-jp.woff2
    ├── sans-kr.woff2
    ├── serif-sc.woff2
    └── OFL.txt
```

## Typography

| Platform | Body size / line height | Font selection |
| --- | --- | --- |
| Windows | 14px / 22.75px | Segoe UI for Latin text, Consolas for code and language-aware fallback for CJK characters. Simplified Chinese uses Noto Sans SC on the reference system. |
| macOS | 16px / 26px | Suehn’s original system and monospace font stacks, including the original heading, table and code sizes. |

Windows uses installed fonts first. When a matching Noto family is missing, the theme can load the corresponding local WOFF2 file. The Japanese and Korean files cover kana and Hangul. Chinese serif text in formulas uses Noto Serif SC. No plugin, network connection or system font installation is required.

## Equations and tables

- Put `$$` on separate lines around display math. The theme centers the rendered block and keeps inline math within its paragraph. If `$x$` appears as plain text, enable [Inline Math](https://support.typora.io/Math/) under **Preferences → Markdown** and restart Typora.
- Use `:---`, `:---:` or `---:` in a table’s separator row to choose the alignment. Wide tables and equations can scroll horizontally inside the reading column.

The previews use the Windows theme with Typora 1.14.18 styles in Chromium. The macOS font rules were checked against the upstream CSS in Chromium and WebKit 18.2 on Windows. Testing on macOS hardware is still pending. Symbol fallback can vary by system, and Typora’s MathJax can space matrices and equation labels differently from Codex’s KaTeX.

## Credits and licenses

The theme builds on [Suehn’s original work](https://github.com/Suehn/typora-chatgpt) under the [MIT License](LICENSE). The bundled [Noto CJK](https://github.com/notofonts/noto-cjk) fonts are covered separately by the [SIL Open Font License 1.1](typora-chatgpt/OFL.txt).

This independent community project has no affiliation with OpenAI or Typora.
