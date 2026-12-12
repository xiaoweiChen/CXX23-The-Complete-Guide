# 思源宋体（Source Han Serif）

思源宋体是 Adobe 的开源泛中日韩衬线字体项目。本目录收录的是简体中文版本（SC）的 **SemiBold（半粗体）** 字重，用于本项目的中文排版。

- 官方项目：[adobe-fonts/source-han-serif](https://github.com/adobe-fonts/source-han-serif)
- 本目录版本：**2.003**，版本号取自字体内部信息。
- 字体标识：`SourceHanSerifSC-SemiBold`。
- 文件格式：OpenType（`.otf`）。
- 文件来源：官方仓库的 [SimplifiedChinese 字体目录](https://github.com/adobe-fonts/source-han-serif/tree/release/OTF/SimplifiedChinese)，字体文件未经修改。

## 所含文件

| 文件 | 用途 |
|---|---|
| `SourceHanSerifSC-SemiBold.otf` | 简体中文 SemiBold 字体 |
| `LICENSE.txt` | 字体的版权与许可声明 |

这里采用的字重与参考项目《执剑与执棋》的中文正文字体设置一致。

## 在本项目中的使用

字体目录中的 [ctex.cfg](../ctex.cfg) 通过 `book.tex` 中的文件路径映射，由 ctex 宏包按原有顺序自动读取，为 `SourceHanSerifSC-SemiBold` 指定 `Path=book/fonts/SourceHanSerif/` 和 `Extension=.otf`。

随后，`book/ccs.tex` 中的 `\setCJKmainfont{SourceHanSerifSC-SemiBold}` 选择它作为中文正文字体；`ctex.cfg` 同时用它设置中文等宽字体。

字体路径相对于项目根目录；从项目根目录构建，无需在系统中另外安装这款中文字体。

## 许可证

字体采用 **SIL Open Font License 1.1（OFL 1.1）**。完整版权、保留名称与许可条款保存在本目录的 [LICENSE.txt](LICENSE.txt)，来自官方项目。
