# 考研数学真题整理

本项目使用 LaTeX 重制历年考研数学试卷。试卷源码按科目和年份放在 `yearly-paper/<科目>/<年份>/`，每份试卷使用一个 LaTeX 入口，先排完整试题，再另起一页排答案解析。

## 目录

```text
yearly-paper/
├── math-1/
│   ├── preamble.tex
│   ├── 2009/main.tex
│   ├── 2010/main.tex
│   ├── 2011/main.tex
│   ├── 2012/main.tex
│   ├── 2018/main.tex
│   ├── 2019/main.tex
│   └── 2020/main.tex
└── math-2/
    ├── 2009/main.tex
    └── 2010/main.tex
```

数学一使用 `math-1`，数学二使用 `math-2`。试卷和做题本均采用这两级科目目录。

## 编译

使用包含 XeLaTeX、latexmk、ctex、TikZ、enumitem、needspace 和 hyperref 的 TeX 发行版，例如 MacTeX 或 TeX Live。从项目根目录运行以下命令。

```sh
cd yearly-paper/math-1/2019
latexmk -xelatex -synctex=1 -interaction=nonstopmode -halt-on-error -outdir=. -auxdir=. main.tex
```

PDF、SyncTeX 和辅助文件生成在对应年份的 `main.tex` 同级目录。VS Code 工作区的 LaTeX Workshop 也使用该目录。在 PDF 中点击题号数字，可在题面和同题解析之间来回跳转。

## 做题本

数学一已整理 2009、2010、2011、2012、2018、2019、2020 年的做题本，数学二已整理 2009、2010 年。源码位于 `yearly-practice-version/<科目>/<年份>/main.tex`。选择题、填空题和解答题下方分别留有约 2.5、2.2 和 6.5 厘米的空白。在对应年份目录用同一命令编译，PDF 和 SyncTeX 文件均生成在源码同级。

## 2009 年数学（一）来源

题面据《2009年考研数学一真题及答案.pdf》录入，并重绘第 2、3 题图形。第 17 题按切点所在截面计算有界立体体积，第 20 题补全通解的自由参数。

## 2010 年数学（一）来源

题面据《2010shuxue1.doc》录入，核对文档中嵌入的 MathType 公式，答案解析按题号重新推导。

## 2011 年数学（一）来源

以完整题解 PDF 的题面为底本，和闽南师范大学数学与统计学院存档交叉核对，解析重新推导。对流传稿有差异的题目，第 5 题采用交换第 2、3 行，第 14 题求 $E(XY^2)$，第 20 题采用 $\beta_1=(1,1,1)^{\mathsf T}$、$\beta_3=(3,4,a)^{\mathsf T}$，第 21 题保留实对称条件。 [题面及参考解析](https://github.com/swjtuhub/SWJTU-Courses/blob/main/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/%E7%9C%9F%E9%A2%98/%E6%95%B0%E4%B8%80%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%901987-2019/2011%E8%80%83%E7%A0%94%E6%95%B0%E4%B8%80%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%90.pdf) · [闽南师范大学存档](https://math.mnnu.edu.cn/__local/7/00/3E/A46976E9E64B42E98F3CB02ADAD_E4C691A8_61205.pdf?e=.pdf)

## 2012 年数学（一）来源

依据同期参考题解 PDF 的图文题面，与数学一历年题库交叉核对，解析重新推导。第 3 题保留分母中的绝对值，第 14 题使用条件概率 $P(AB\mid\overline C)$。第 20 题在 $a=1$ 时方程组无解，仅 $a=-1$ 时有无穷多解。 [中国考研网参考题解](https://www.chinakaoyan.com/up_files/FCK/File/news/2012/01/12/2012shuxueyishitidaan01.pdf) · [数学一历年题库](https://www.csgraduates.com/study_methods/math/math1/2012/)

## 2018 年数学（一）来源

按公开题面整理全卷 23 题，解析重新推导。第 17 题保留曲面的前侧取向以及 $y^3+2$ 对应的 $\mathrm{d}z\,\mathrm{d}x$。 [Markdown 题面](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2018%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md) · [数学一历年题库](https://www.csgraduates.com/study_methods/math/math1/2018/)

## 2019 年数学（一）来源

试题主要据中国教育在线网页各分页的图片录入。第 13–16 题的题面在原图中缺失，参考启航教育版补齐。答案解析按题号重新推导，第 3 题采用 D，第 11 题采用 $\cos\sqrt{x}$，第 19 题修正原图推导中形心公式代入时颠倒的分子和分母。 [中国教育在线原图](https://kaoyan.eol.cn/shiti/shuxue/201812/t20181224_1638381.shtml) · [启航教育补充资料](https://www.scqihangky.com/zl/2019sx1.pdf)

## 2020 年数学（一）来源

综合考后图文版与完整排版稿核对 23 道题，答案解析重新推导。第 2 题采用题库与 Markdown 排版稿的选项顺序，C 项的分母为 $\sqrt{|x|}$。第 8 题 C、D 两项采用 $0.2$，第 15 题按「求极值」整理，第 18 题保留环形投影范围及曲面的下侧取向。 [中国教育在线考后图文版](https://kaoyan.eol.cn/shiti/shuxue/201912/t20191222_1700487.shtml) · [排版稿 PDF](https://kernel-cdn.niconi.org/2023-02-11/1676109498-853434-2020.pdf) · [数学一历年题库](https://www.csgraduates.com/study_methods/math/math1/2020/) · [Markdown 排版稿](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2020%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md)

## 2009 年数学（二）来源

以完整题卷 PDF 为底本，对照考研资料下载中心版与当年图版核对题面。第 6 题的题干图和四幅选项图用 TikZ 重绘。解析重新推导，第 20 题说明拼接点的右二阶导数约定，第 22 题给出含两个自由参数的完整 $A^2\xi_3=\xi_1$ 解集。 [完整题卷 PDF](https://raw.githubusercontent.com/swjtuhub/SWJTU-Courses/main/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/%E7%9C%9F%E9%A2%98/%E6%95%B0%E4%BA%8C%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%901989-2019/2009%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%E4%BA%8C%E8%AF%95%E9%A2%98%E5%8F%8A%E7%AD%94%E6%A1%88%E8%A7%A3%E6%9E%90.pdf) · [考研资料下载中心版](https://doc.kmf.com/ky_material/8b/1a/8b1ac02f8091b6be3d76dba35f00bfdc.pdf) · [当年参考答案图版](https://edu.sina.com.cn/kaoyan/2009-01-13/1644183671.shtml)

## 2010 年数学（二）来源

采用完整题卷 PDF 的题面和分值，并与研招网图版、闽南师范大学存档核对。第 15、17 题在转载版本中分值有差异，本卷分别采用 11、10 分。第 18 题的油罐截面图按参考图用 TikZ 重绘，答案解析重新推导。 [完整题卷 PDF](https://raw.githubusercontent.com/swjtuhub/SWJTU-Courses/main/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/%E7%9C%9F%E9%A2%98/%E6%95%B0%E4%BA%8C%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%901989-2019/2010%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%E4%BA%8C%E8%AF%95%E9%A2%98%E5%8F%8A%E7%AD%94%E6%A1%88%E8%A7%A3%E6%9E%90.pdf) · [研招网同期图版](https://yz.chsi.com.cn/kyzx/kp/201001/20100112/61499663.html) · [闽南师范大学存档](https://math.mnnu.edu.cn/__local/B/DE/A2/A53030CE78143D8754E9407FB31_DE2CEF50_5B80C.pdf?e=.pdf) · [第 18 题参考图](https://www.csgraduates.com/images/math/2010B1.png)

## 新增试卷

1. 在 `yearly-paper/<科目>/` 下创建对应年份的目录，参考 `yearly-paper/math-1/2019/main.tex` 将完整试题和答案解析写入同一份 `main.tex`。做题本使用 `yearly-practice-version/<科目>/<年份>/main.tex`。
2. 按原卷录入题型、题号、题干、选项、分值和插图，并根据原卷调整分节。插图可以放在当年目录的 `figures/` 下。
3. 在当年目录编译对应入口，提交 LaTeX 源码和试卷使用的插图。编译产物留在 LaTeX 入口的同级目录，由 Git 忽略。
