# Typora ChatGPT

[English](README.md) · **[下载主题 ZIP](https://github.com/MiemieMethod/typora-chatgpt/archive/refs/heads/main.zip)** · [中文示例](sample.zh-CN.md)

适合中英文、代码与数学公式混排的 Typora 主题。这个分支基于 [Suehn/typora-chatgpt](https://github.com/Suehn/typora-chatgpt)，Windows 参照 Codex 桌面端的对话正文排版，macOS 保留 Suehn 原版的字体设置。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/windows-zh-CN-dark.png">
  <img src="assets/screenshots/windows-zh-CN-light.png" alt="Windows 排版示例，包含中英文表格、居中公式、引用和 Python 代码高亮" width="832">
</picture>

[浅色预览](assets/screenshots/windows-zh-CN-light.png) · [深色预览](assets/screenshots/windows-zh-CN-dark.png) · [英文示例](sample.md)

## 安装与更新

1. [下载这个分支的 ZIP](https://github.com/MiemieMethod/typora-chatgpt/archive/refs/heads/main.zip) 并解压。
2. 在 Typora 中打开 **偏好设置 → 外观 → 打开主题文件夹**。各平台的入口可查阅 [Typora 主题指南](https://support.typora.io/About-Themes/)。
3. 将 **`typora-chatgpt.css` 文件**和 **`typora-chatgpt` 文件夹**一起复制到主题目录。更新时，如果你改过主题，请先备份自己的改动，再替换这两项。
4. 重启 Typora，在 **主题** 菜单中选择 **Typora Chatgpt**，打开解压目录中的 [sample.zh-CN.md](sample.zh-CN.md) 检查效果。

CSS 文件与同名资源文件夹应当并列放在主题目录下。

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

## 字体与行距

| 平台 | 正文字号 / 行高 | 字体选择 |
| --- | --- | --- |
| Windows | 14px / 22.75px | 英文和数字使用 Segoe UI，代码使用 Consolas。中日韩文字按语言和上下文选字，测试环境中的简体中文正文使用 Noto Sans SC。 |
| macOS | 16px / 26px | 沿用 Suehn 原版的系统字体和等宽字体顺序，保留标题、表格、代码等元素的字号设置。 |

Windows 优先使用本机字体。缺少相应的 Noto 字体时，主题按需读取同名文件夹中的 WOFF2 文件。日文和韩文文件分别覆盖假名和谚文，公式中的中文衬线文字使用 Noto Serif SC。无需联网、安装插件或修改系统字体。

## 公式与表格

- 在公式前后各用一行 `$$`，渲染后的独立公式会居中。与文字同段的行内公式保留在原处。如果 `$x$` 仍显示为源码，请在 **偏好设置 → Markdown** 中启用[行内公式](https://support.typora.io/Math/)，然后重启 Typora。
- 表格分隔行中的 `:---`、`:---:` 和 `---:` 分别指定左对齐、居中和右对齐。表格或公式过宽时，可在对应区域内横向滚动。

预览图在 Windows 上使用 Chromium 和 Typora 1.14.18 的基础样式渲染。macOS 字体规则已在 Windows 上的 Chromium 和 WebKit 18.2 中与原版 CSS 逐项对照，尚未在 Mac 实机验证。不同系统的符号选字可能有差异。Typora 使用 MathJax，Codex 使用 KaTeX，矩阵间距和公式编号的位置可能略有不同。

## 来源与许可

主题基于 [Suehn 的原作](https://github.com/Suehn/typora-chatgpt)，沿用 [MIT 许可](LICENSE)。随附的 [Noto CJK](https://github.com/notofonts/noto-cjk) 字体单独适用 [SIL 开放字体许可 1.1](typora-chatgpt/OFL.txt)。

本项目由社区独立维护，与 OpenAI 和 Typora 官方无隶属关系。
