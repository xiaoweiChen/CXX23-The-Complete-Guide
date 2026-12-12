# C++23 - The Complete Guide

 <a href=""><img src="book/cover.png" height="256px" align="right"></a>

* 作者：Nicolai M. Josuttis
* 译者：陈晓伟
* 版本：2026-08-25

> 翻译是译者用自己的思想，换一种语言，对原作者想法的重新阐释。鉴于我的学识所限，误解和错译在所难免。如果你能买到本书的原版，且有能力阅读英文，请直接去读原文。因为与之相较，我的译文可能根本不值得一读。
>
> <p align="right"> — 云风，程序员修炼之道第2版译者</p>

## 本书概述

C++23的所有新语言和库特性(对于那些了解之前C++以前版本的人)。

C++23是现代C++编程的下一代发展，现在最新版的主要C++编译器g++、Clang和Visual C++都已几乎完全支持。C++23包含了大量新的语言特性和库，本书对它们的动机和用法逐一进行了讨论，让你能够亲自使用这些特性。

C++23的若干新特性是对C++20引入的关键特性的补充。本书不要求你已经了解C++20的所有方面，作者会在需要时讲解理解本书所必需的C++20基础知识。关于这些C++20基础的细节，推荐阅读作者的《C++20 – The Complete Guide》(见 https://www.cppstd20.com )。

#### 关键特性

本书主要讨论了C++23引入的对C++的更改。这既适用于语言和库特性，也适用于影响日常应用程序编程的特性和复杂的(基础)库实现的特性，而更一般的情况和例子通常需要首先去了解。

不同的章节进行了分组，这里会先介绍可能会在后面章节会使用的功能。不过，读者们可以按任何顺序阅读这些章节。若将不同章节的特征组合在一起，就会有相应的交叉引用。



## 适读人群

要从本书中获得最大的收获，应该已经熟悉C++。应该熟悉类和引用，并且应该能够使用C++标准库的组件(如IOStreams和容器)编写C++代码。还应该熟悉现代C++的基本特性，例如auto或基于范围的for循环，以及C++11、C++14、C++17和C++20引入的特性。

但不必成为专家，本书的目标是让普通C++程序员能够理解这些内容，因为他们不一定知道所有的细节或所有的最新特性。我将在这讨论基本特性，并在需要时回顾更微妙的问题。

这确保了专家级和中级程序员都可以理解本书中的内容。


## 本书相关

* Github地址：https://github.com/xiaoweiChen/CXX23-The-Complete-Guide

* 原书地址：https://leanpub.com/cpp23

> [!NOTE]
> 译版 PDF 计划在项目 Release 中提供下载；当前可使用项目根目录中的中文 PDF。若需要其他格式，请自行安装第三方工具（比如：Calibre）进行转换。

> [!TIP]
> 译文的 LaTeX 环境配置：https://www.cnblogs.com/1625--H/p/11524968.html
>
>  * 禁用拼写检查：https://blog.csdn.net/weixin_39278265/article/details/87931348
>
>  * 在项目根目录的 PowerShell 中执行以下命令。`TEXMF_OUTPUT_DIRECTORY` 用于让 MiKTeX 的 minted 正确读取构建目录：
>
>    ```powershell
>    New-Item -ItemType Directory -Path build -Force | Out-Null
>    $env:TEXMF_OUTPUT_DIRECTORY = (Resolve-Path build).Path
>    xelatex -synctex=1 -interaction=nonstopmode -shell-escape -8bit -output-directory=build "book".tex
>    ```
>
>  * 首次构建时连续执行 XeLaTeX 命令三次，使代码高亮、目录和页码稳定；之后按编译日志的提示重新编译。生成的 PDF 位于 `build/book.pdf`。
>
>  * 中文字体（[思源宋体](https://github.com/notofonts/noto-cjk/releases)）和英文字体（[Hack](https://github.com/source-foundry/Hack)）及其许可证分别放入 `book/fonts/SourceHanSerif/` 和 `book/fonts/Hack/`，构建时直接加载，无需单独安装。字体路径分别配置在 `book/fonts/ctex.cfg` 和 `book/fonts/fontspec.cfg` 中。
>
> vscode 中配置 LaTeX：https://blog.csdn.net/Ruins_LEE/article/details/123555016
