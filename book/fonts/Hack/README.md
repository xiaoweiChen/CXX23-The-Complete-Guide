# Hack

Hack 是由 Source Foundry 维护的开源等宽字体，主要面向源代码阅读和编写。本项目用它排版英文正文、C++ 代码、命令行及程序输出。

- 官方项目：[source-foundry/Hack](https://github.com/source-foundry/Hack)
- 本目录版本：**3.003**，版本号取自字体内部信息。
- 文件格式：TrueType（`.ttf`）。
- 文件来源：官方仓库的 [v3.003 版本](https://github.com/source-foundry/Hack/tree/v3.003/build/ttf)，字体文件未经修改。

## 所含字形

| 文件 | 字形 |
|---|---|
| `Hack-Regular.ttf` | 常规体 |
| `Hack-Bold.ttf` | 粗体 |
| `Hack-Italic.ttf` | 斜体 |
| `Hack-BoldItalic.ttf` | 粗斜体 |

四种字形分别供正文、强调文字、斜体文字和代码高亮等场景使用。

## 在本项目中的使用

字体目录中的 [fontspec.cfg](../fontspec.cfg) 通过 `book.tex` 中的文件路径映射，由 fontspec 宏包按原有顺序自动读取，在首次选择 Hack 之前指定本目录及四种字形文件。随后，`book/ccs.tex` 中的 `\setmainfont{Hack}` 和 `ctex.cfg` 中的 `\setmonofont{Hack}` 都直接读取项目自带的字体。

字体路径为 `book/fonts/Hack/`，相对于项目根目录；从项目根目录构建，无需在系统中另外安装 Hack。

## 许可证

Hack 包含 Source Foundry 的 MIT 许可，以及继承的 Bitstream Vera 许可等信息；DejaVu 的相关贡献以公有领域形式提供。完整版权与许可声明保存在本目录的 [LICENSE.md](LICENSE.md)，来自相同的官方版本。
