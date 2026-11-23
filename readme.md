# 考研数学真题整理

本项目使用 LaTeX 重制历年考研数学试卷。各年份的源码放在 `yearly-paper/<年份>/`，每份试卷可以独立编译。

## 目录

```text
yearly-paper/
├── preamble.tex      # 中文排版、数学公式和插图的公共设置
└── 2019/
    └── main.tex      # 首份试卷的录入骨架
```

## 编译

使用包含 XeLaTeX、latexmk 和 ctex 的 TeX 发行版，例如 MacTeX 或 TeX Live。从项目根目录运行以下命令。

```sh
cd yearly-paper/2019
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=build main.tex
```

生成的 PDF 位于 `yearly-paper/2019/build/main.pdf`。

## 新增试卷

1. 在 `yearly-paper/` 下创建对应年份的目录，复制 `2019/main.tex`，并按原卷修改标题和科目。一年有多套卷时，各套使用独立入口，例如 `math1.tex`、`math2.tex`、`math3.tex`。
2. 按原卷录入题型、题号、题干、选项、分值和插图，并根据原卷调整分节。插图可以放在当年目录的 `figures/` 下。
3. 在当年目录编译对应入口，提交 LaTeX 源码和试卷使用的插图。编译产物统一放在 `build/`。
