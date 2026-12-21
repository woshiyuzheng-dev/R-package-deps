# Windows R 4.6 依赖下载

[所有附件和 SHA-256 校验值](https://github.com/woshiyuzheng-dev/R-package-deps/releases/tag/win-r46-20261221) · [上游来源与许可证](SOURCES.md)

用于手动补装 BAPC、INLA 和部分已归档或在 GitHub 发布的 R 包。Windows x64、R 4.6.0 下验证。只下载需要的 ZIP，保留原文件名，无需解压。安装前重启 R，避免文件被占用。

| 包名 | 版本 | 下载 |
|---|---|---|
| BAPC | 0.0.37 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/BAPC_0.0.37.zip) |
| condsurv | 1.0.0 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/condsurv_1.0.0.zip) |
| dietaryindex | 2.1 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/dietaryindex_2.1.zip) |
| do | 2.0.0.1 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/do_2.0.0.1.zip) |
| epitools | 0.5-10.1 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/epitools_0.5-10.1.zip) |
| INLA | 26.08.07 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/INLA_26.08.07.zip) |
| nih.joinpoint | 0.1.0.9004 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/nih.joinpoint_0.1.0.9004.zip) |
| nomogramFormula | 1.2.0.0 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/nomogramFormula_1.2.0.0.zip) |
| plotRCS | 0.1.5 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/plotRCS_0.1.5.zip) |
| regplot | 1.1 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/regplot_1.1.zip) |
| tmcn | 0.2-13 | [Windows ZIP](https://github.com/woshiyuzheng-dev/R-package-deps/releases/download/win-r46-20261221/tmcn_0.2-13.zip) |

## BAPC 与 INLA

GBD 课程必须安装 BAPC 和 INLA。新版课程初始配置脚本会自动检查并补装两者。手动补装 INLA 时，下载上表的 INLA ZIP，在 R 中运行下面两行，选择刚下载的文件。

```r
install.packages(file.choose(), repos = NULL, type = "win.binary")
stopifnot(requireNamespace("INLA", quietly = TRUE))
```

如果从空库开始，先安装下列 CRAN 依赖，再分别选择 BAPC 和 INLA 两个文件。

```r
install.packages(c("caTools", "Epi", "fanplot", "colorspace", "fmesher",
                   "lifecycle", "rlang", "withr", "MatrixModels"),
                 repos = "https://cloud.r-project.org", type = "win.binary")
install.packages(file.choose(), repos = NULL, type = "win.binary") # BAPC
install.packages(file.choose(), repos = NULL, type = "win.binary") # INLA
library(BAPC)
library(INLA)
```

## 其他依赖

本地 ZIP 不会自动补齐上游依赖。已有常规依赖时，按上面相同的方式逐个选择 ZIP。列线图的三个归档包按 `tmcn`、`do`、`nomogramFormula` 顺序安装。已装好的包无需重装。

附件还提供对应源码。GitHub 的自动生成 Source code 只含本仓库文档。其他 R 版本或系统请查看上游说明。
