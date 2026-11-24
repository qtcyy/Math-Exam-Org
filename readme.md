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
│   ├── 2013/main.tex
│   ├── 2014/main.tex
│   ├── 2015/main.tex
│   ├── 2016/main.tex
│   ├── 2017/main.tex
│   ├── 2018/main.tex
│   ├── 2019/main.tex
│   ├── 2020/main.tex
│   ├── 2021/main.tex
│   ├── 2022/main.tex
│   ├── 2023/main.tex
│   ├── 2024/main.tex
│   ├── 2025/main.tex
│   └── 2026/main.tex
├── math-2/
│   ├── 2009/main.tex
│   ├── 2010/main.tex
│   ├── 2011/main.tex
│   ├── 2012/main.tex
│   ├── 2013/main.tex
│   ├── 2014/main.tex
│   ├── 2015/main.tex
│   ├── 2016/main.tex
│   ├── 2017/main.tex
│   ├── 2018/main.tex
│   ├── 2019/main.tex
│   ├── 2020/main.tex
│   ├── 2021/main.tex
│   ├── 2022/main.tex
│   ├── 2023/main.tex
│   ├── 2024/main.tex
│   ├── 2025/main.tex
│   └── 2026/main.tex
└── math-3/
    ├── 2009/main.tex
    ├── 2010/main.tex
    ├── 2011/main.tex
    ├── 2012/main.tex
    ├── 2013/main.tex
    ├── 2014/main.tex
    ├── 2015/main.tex
    ├── 2016/main.tex
    ├── 2017/main.tex
    ├── 2018/main.tex
    ├── 2019/main.tex
    ├── 2020/main.tex
    ├── 2021/main.tex
    ├── 2022/main.tex
    ├── 2023/main.tex
    ├── 2024/main.tex
    ├── 2025/main.tex
    └── 2026/main.tex
```

数学一、数学二、数学三分别使用 `math-1`、`math-2`、`math-3`。试卷和做题本均采用这两级科目目录。

## 编译

使用包含 XeLaTeX、latexmk、ctex、TikZ、enumitem、needspace 和 hyperref 的 TeX 发行版，例如 MacTeX 或 TeX Live。从项目根目录运行以下命令。

```sh
cd yearly-paper/math-1/2019
latexmk -xelatex -synctex=1 -interaction=nonstopmode -halt-on-error -outdir=. -auxdir=. main.tex
```

PDF、SyncTeX 和辅助文件生成在对应年份的 `main.tex` 同级目录。VS Code 工作区的 LaTeX Workshop 也使用该目录。在 PDF 中点击题号数字，可在题面和同题解析之间来回跳转。

## 做题本

数学一、数学二、数学三均已整理 2009–2026 年的做题本。源码位于 `yearly-practice-version/<科目>/<年份>/main.tex`。选择题、填空题和解答题下方分别留有约 2.5、2.2 和 6.5 厘米的空白。在对应年份目录用同一命令编译，PDF 和 SyncTeX 文件均生成在源码同级。

## 2009 年数学（一）来源

题面据《2009年考研数学一真题及答案.pdf》录入，并重绘第 2、3 题图形。第 17 题按切点所在截面计算有界立体体积，第 20 题补全通解的自由参数。

## 2010 年数学（一）来源

题面据《2010shuxue1.doc》录入，核对文档中嵌入的 MathType 公式，答案解析按题号重新推导。

## 2011 年数学（一）来源

以完整题解 PDF 的题面为底本，和闽南师范大学数学与统计学院存档交叉核对，解析重新推导。对流传稿有差异的题目，第 5 题采用交换第 2、3 行，第 14 题求 $E(XY^2)$，第 20 题采用 $\beta_1=(1,1,1)^{\mathsf T}$、$\beta_3=(3,4,a)^{\mathsf T}$，第 21 题保留实对称条件。 [题面及参考解析](https://github.com/swjtuhub/SWJTU-Courses/blob/main/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/%E7%9C%9F%E9%A2%98/%E6%95%B0%E4%B8%80%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%901987-2019/2011%E8%80%83%E7%A0%94%E6%95%B0%E4%B8%80%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%90.pdf) · [闽南师范大学存档](https://math.mnnu.edu.cn/__local/7/00/3E/A46976E9E64B42E98F3CB02ADAD_E4C691A8_61205.pdf?e=.pdf)

## 2012 年数学（一）来源

依据同期参考题解 PDF 的图文题面，与数学一历年题库交叉核对，解析重新推导。第 3 题保留分母中的绝对值，第 14 题使用条件概率 $P(AB\mid\overline C)$。第 20 题在 $a=1$ 时方程组无解，仅 $a=-1$ 时有无穷多解。 [中国考研网参考题解](https://www.chinakaoyan.com/up_files/FCK/File/news/2012/01/12/2012shuxueyishitidaan01.pdf) · [数学一历年题库](https://www.csgraduates.com/study_methods/math/math1/2012/)

## 2013 年数学（一）来源

综合海文版题解、完整题卷与历年题库核对题面，逐题重新推导解析。第 2 题 B 项采用 $x+y+z=0$，第 4 题 D 项采用 $I_4$。第 21 题第一个平方项的系数采用 $2$，第 22 题的密度采用 $x^2/9$。 [海文版题解](https://doc.kmf.com/ky_material/ef/f3/eff3b03c974dc2c918e3d3ba1ccda495.pdf) · [数学一历年题库](https://www.csgraduates.com/study_methods/math/math1/2013/)

## 2014 年数学（一）来源

对照高校存档、考研资料下载中心题解和 Markdown 题面重制，解析逐题重新推导。第 2 题 C、D 项采用 $f^{\prime\prime}(x)\ge0$，第 4 题 A 项采用 $2\sin x$，第 11 题采用初值 $y(1)=\mathrm e^3$，第 14 题的密度区间为 $(\theta,2\theta)$。第 17 题右端采用 $(4z+\mathrm e^x\cos y)\mathrm e^{2x}$，第 20 题矩阵第二行为 $(0,1,-1,1)$，第 23 题指数采用 $-x^2/\theta$。 [闽南师范大学存档](https://math.mnnu.edu.cn/__local/B/99/5C/17AC7083D4D0C629146818CC457_49CA4FC7_6CC43.pdf?e=.pdf) · [考研资料下载中心题解](https://doc.kmf.com/ky_material/77/a2/77a25f193cfa52d46d8c504e15e96620.pdf) · [Markdown 题面](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2014%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md)

## 2015 年数学（一）来源

依据闽南师范大学存档与参考题解重制，解析逐题重新推导。第 1 题按存档用 TikZ 重绘二阶导数图，保留左侧相切、原点两侧异号及右侧穿过横轴。第 7 题 C、D 项右端依参考题解的推导及 Markdown 题面采用 $(P(A)+P(B))/2$。第 19 题依存档和参考题解采用 $(x^2+y^2)$ 作为 $\mathrm dz$ 的系数。 [闽南师范大学存档](https://math.mnnu.edu.cn/__local/D/FE/D0/199C0F5C4FE2C428F02457504F2_E045ABD2_72799.pdf?e=.pdf) · [金程考研参考题解](https://27812730.s21i.faiusr.com/61/ABUIABA9GAAg8ICgigYovLXwmAY.pdf) · [Markdown 题面](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2015%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md)

## 2016 年数学（一）来源

以新东方同期试卷为底本，并用 Markdown 题面复核题干、选项及分值。选择题沿用新东方版的题号和选项顺序，解析逐题推导。第 2 题核对原函数在 $x=1$ 处的拼接条件，第 22 题分开计算 $U=0$ 和 $U=1$ 两个事件对分布函数的贡献。 [新东方同期试卷](https://file.xdf.cn/uploads/151228/124_151228165345iuBbx7Mn8g2DSO7R.pdf) · [Markdown 题面](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2016%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md)

## 2017 年数学（一）来源

以新东方图版为底本，结合 Markdown 题面核对公式、选项与分值。第 4 题按图版重绘实线、虚线和三块阴影，按位移差求得追及时间为 $25$ 秒。第 9 题保留分母 $1+x^2$，第 11 题保留分子中的 $-ay$，第 15 题按二阶链式法则计算。 [新东方试卷图版](https://kaoyan.xdf.cn/202310/13540317.html) · [Markdown 题面](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2017%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md)

## 2018 年数学（一）来源

按公开题面整理全卷 23 题，解析重新推导。第 3、7、8 题的选项沿用文都完整版和 Markdown 题面。第 17 题参照高教社参考解析，采用曲面前侧及 $(y^3+2)\,\mathrm{d}z\,\mathrm{d}x$。 [文都完整版](https://www.wendu.com/uploadfile/2018/0104/20180104035039693.pdf) · [Markdown 题面](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2018%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md) · [高教社参考解析](https://oss0.changxianggu.com/book/chapter/269_9787040659313.pdf)

## 2019 年数学（一）来源

试题主要据中国教育在线网页各分页的图片录入。第 13–16 题的题面在原图中缺失，参考启航教育版补齐。答案解析按题号重新推导，第 3 题采用 D，第 11 题采用 $\cos\sqrt{x}$，第 19 题修正原图推导中形心公式代入时颠倒的分子和分母。 [中国教育在线原图](https://kaoyan.eol.cn/shiti/shuxue/201812/t20181224_1638381.shtml) · [启航教育补充资料](https://www.scqihangky.com/zl/2019sx1.pdf)

## 2020 年数学（一）来源

综合考后图文版与完整排版稿核对 23 道题，答案解析重新推导。第 2 题采用题库与 Markdown 排版稿的选项顺序，C 项的分母为 $\sqrt{|x|}$。第 8 题 C、D 两项采用 $0.2$，第 15 题按「求极值」整理，第 18 题保留环形投影范围及曲面的下侧取向。 [中国教育在线考后图文版](https://kaoyan.eol.cn/shiti/shuxue/201912/t20191222_1700487.shtml) · [排版稿 PDF](https://kernel-cdn.niconi.org/2023-02-11/1676109498-853434-2020.pdf) · [数学一历年题库](https://www.csgraduates.com/study_methods/math/math1/2020/) · [Markdown 排版稿](https://github.com/TsekaLuk/Kaoyan-Math1-Papers/blob/main/papers/2020%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%28%E4%B8%80%29%E7%9C%9F%E9%A2%98.md)

## 2021 年数学（一）来源

以西安外事学院存档核对题序和题面，用同期题解复核公式及分值。第 6 题采用“两两正交”，第 7 题 C 项右下块依据新文道同期题解和 Markdown 题面采用 $AA^{\mathsf T}$，第 21 题第二问按高校存档求正定矩阵。 [西安外事学院存档](https://edu.xaiu.edu.cn/__local/A/82/2F/B6321C9DAB14C18B56BADCD4A3F_F5BD7903_60505.pdf) · [新文道同期题解](https://oss.hbxinwendao.com/website/upfiles/2021/0912/20210912094342981.pdf) · [新东方解答题](https://file.xdf.cn/uploads/210102/1113_210102103626gMIVAkvD4AfOThoW.pdf)

## 2022 年数学（一）来源

以启航完整题卷核对题序、公式和分值，并与西安外事学院存档、新东方图版交叉核对。第 9 题采用样本 $X_1,\ldots,X_n$，第 21 题的三问按完整卷归在同一题下。答案逐题推导，第 19 题用全微分和三段坐标平面边界计算。 [启航完整题卷](https://jixun.iqihang.com/uploadfile/2022/0320/20220320053234117.pdf) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/5/09/6C/520748F56A9FEA39FF2D0848179_68F496B1_5CC4F.pdf) · [新东方试卷图版](https://kaoyan.xdf.cn/202310/13540287.html)

## 2023 年数学（一）来源

以郑州工商学院存档图版为底本，与启航同期题解交叉核对题序、公式和分值。第 2 题 C 项取 $a=0,b>0$，第 5 题 C 项取 $r_3\le r_1\le r_2$，第 9 题第二组样本方差分母取 $m-1$，第 19 题保留 $xz\cos y$ 与 $3yz\sin x$。 [郑州工商学院存档](https://www.ztbu.edu.cn/uploadfile/files/2023/05/07/20230507174051089.pdf) · [启航同期题解](https://jixun.iqihang.com/uploadfile/2022/1226/20221226025206810.pdf)

## 2024 年数学（一）来源

以郑州工商学院存档和新东方图版核对题面和分值。第 2 题保留 $x,y\ge0$ 及曲面上侧取向，投影积分统一记为区域 $D$。第 5 题用 TikZ 重绘，突出三个平面的公共交线。第 19 题据西安外事学院存档核对 $f'(0)=f'(1)$、$|f''(x)|\le1$ 和两问的绝对值。 [郑州工商学院存档](https://gjb.ztbu.edu.cn/2024_09/10_16/content-64823.html) · [新东方图版](https://cfiles.xdf.cn/contentaudit/upload/file/bead439db1ea4371908a43fab72a206e.pdf) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/2/44/D5/335CC768F01FC88CDE7A9F247F4_7E8D3961_4C7E6.pdf)

## 2025 年数学（一）来源

交叉核对三份题卷。第 3 题采用西安外事学院存档的区间 $[0,+\infty)$，第 17–22 题的分值以掌上考研题卷为准。第 20 题由旋转轴与母线的夹角求得底面半径 $\sqrt{2/3}$，重新计算外向通量。第 21、22 题各保留两问，第 21 题的非零条件为 $2u-s-t\ne0$。 [郑州工商学院存档](https://gjb.ztbu.edu.cn/2025_09/02_17/content-64824.html) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/F/34/3C/E53427A7070AE155EC2FF88073B_9EAE259B_511D6.pdf) · [掌上考研题卷](https://static.kaoyan.cn/file/question/2024/12/22/133d026c1ceb3798d3f36569763a7a98.pdf)

## 2026 年数学（一）来源

以启航题卷为底本，与新东方图版及掌上考研题卷交叉核对。第 3 题差商的区间为 $[-1,1)$，第 4 题 A、B 项保留柱坐标体积元中的 $r$。第 19 题保留 $y\cos^4 y$，按半椭圆区域的面积计算曲线积分。第 21 题 $\alpha_4$ 末项采用 $+1$，与 $\alpha_4=\alpha_1-\alpha_2$ 一致。 [启航题卷](https://19654776.s21i.faiusr.com/61/ABUIABA9GAAgwaiiygYorNXS4Ac.pdf) · [新东方图版](https://mtoutiao.xdf.cn/kaoyan/202512/15055489.html) · [掌上考研题卷](https://static.kaoyan.cn/file/question/2025/12/27/f3a552ec0d163308d2ac28dc7a10bbd0.pdf)

## 2009 年数学（二）来源

以完整题卷 PDF 为底本，对照考研资料下载中心版与当年图版核对题面。第 6 题的题干图和四幅选项图用 TikZ 重绘。解析重新推导，第 20 题说明拼接点的右二阶导数约定，第 22 题给出含两个自由参数的完整 $A^2\xi_3=\xi_1$ 解集。 [完整题卷 PDF](https://raw.githubusercontent.com/swjtuhub/SWJTU-Courses/main/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/%E7%9C%9F%E9%A2%98/%E6%95%B0%E4%BA%8C%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%901989-2019/2009%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%E4%BA%8C%E8%AF%95%E9%A2%98%E5%8F%8A%E7%AD%94%E6%A1%88%E8%A7%A3%E6%9E%90.pdf) · [考研资料下载中心版](https://doc.kmf.com/ky_material/8b/1a/8b1ac02f8091b6be3d76dba35f00bfdc.pdf) · [当年参考答案图版](https://edu.sina.com.cn/kaoyan/2009-01-13/1644183671.shtml)

## 2010 年数学（二）来源

采用完整题卷 PDF 的题面和分值，并与研招网图版、闽南师范大学存档核对。第 15、17 题在转载版本中分值有差异，本卷分别采用 11、10 分。第 18 题的油罐截面图按参考图用 TikZ 重绘，答案解析重新推导。 [完整题卷 PDF](https://raw.githubusercontent.com/swjtuhub/SWJTU-Courses/main/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/%E7%9C%9F%E9%A2%98/%E6%95%B0%E4%BA%8C%E7%9C%9F%E9%A2%98%E5%8F%8A%E8%A7%A3%E6%9E%901989-2019/2010%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%E4%BA%8C%E8%AF%95%E9%A2%98%E5%8F%8A%E7%AD%94%E6%A1%88%E8%A7%A3%E6%9E%90.pdf) · [研招网同期图版](https://yz.chsi.com.cn/kyzx/kp/201001/20100112/61499663.html) · [闽南师范大学存档](https://math.mnnu.edu.cn/__local/B/DE/A2/A53030CE78143D8754E9407FB31_DE2CEF50_5B80C.pdf?e=.pdf) · [第 18 题参考图](https://www.csgraduates.com/images/math/2010B1.png)

## 2011–2020 年数学（二）来源

各卷的解析重新推导，题面和分值以可核对的历年存档及同期出版版本为准。具体取舍见各年试卷源码的开头注释。[SWJTU-Courses 数学二题卷目录](https://swjtuhub.cn/%E8%80%83%E7%A0%94%E8%B5%84%E6%96%99/%E6%95%B0%E5%AD%A6/) · [数学二历年题库](https://www.csgraduates.com/study_methods/math/math2/)

| 年份 | 交叉核对来源与版本说明 |
| --- | --- |
| 2011 | 重绘第 20 题的容器截面。[考研资料下载中心题卷](https://doc.kmf.com/ky_material/93/dd/93dd71e5b134cd8e0fb77b866153fb64.pdf) |
| 2012 | 第 17 题采用由曲线 $L$ 与弦 $AB$ 围成的区域，第 22 题核正方程有无穷多解的参数。[中国考研网同期题卷](https://www.chinakaoyan.com/up_files/FCK/File/news/2012/01/12/2012shuxueershiti01.pdf) · [浙江科技大学存档](https://lxy.zust.edu.cn/__local/B/50/BC/3729F48C95787C4C970EC771FC8_A925FF5E_5511A.pdf?e=.pdf) |
| 2013 | 校对第 6、9、18、20、23 题的符号和条件。第 19 题采用 10 分，与卷首解答题 94 分一致。[浙江科技大学存档](https://lxy.zust.edu.cn/__local/C/FD/56/2ED4557F87D89AC233FDD7A55B2_D3A87FBA_27A68E.pdf?e=.pdf) · [第 19 题分值来源](https://doc.kmf.com/ky_material/2c/15/2c15fad6e34f340613589e0bd8a79f57.pdf) |
| 2014 | 第 22 题矩阵 $A$ 第 3 行第 4 列采用 $-3$。[2014 年数学二题库](https://www.csgraduates.com/study_methods/math/math2/2014/) |
| 2015 | 重绘第 4 题图形。第 3 题 A 项采用 $\alpha-\beta>1$，第 6 题选项按 SWJTU-Courses 排序。[闽南师范大学存档](https://math.mnnu.edu.cn/__local/9/6C/06/E40CA58379CB232AEBF10076867_080F66DF_608BF.pdf?e=.pdf) |
| 2016 | 重绘第 4 题图形，解析补全第 16 题的分段及第 19 题的拼接条件。[新东方同期题卷](https://file.xdf.cn/uploads/151228/124_151228170532e5Y1wqxy5kiH4SBz.pdf) |
| 2017 | 重绘第 6 题速度曲线，并核对第 4–6 题的选项与推导。[考研帮题卷](https://doc.kmf.com/ky_material/e0/03/e003c6b91ae0dd2628f8b44aa17c90d4.pdf) |
| 2018 | 第 19 题采用 10 分，解答题合计 94 分。[同期题卷](https://edu.sina.com.cn/kaoyan/2017-12-24/doc-ifypxrpp3665822.shtml) · [考研帮题卷](https://cdn1.kybimg.com/ohr/2017/12/24/175523_5a3f798b8251d.pdf) |
| 2019 | 第 6 题采用「极限等于零是相切且曲率相等的何种条件」的问法，第 19 题保留指数衰减及区间上限。[中国教育在线图文版](https://kaoyan.eol.cn/shiti/shuxue/201812/t20181224_1638327.shtml) · [第 6 题交叉核对题面](https://kmath.cn/math/Share_Paper.aspx?paperid=904&t=share) |
| 2020 | 以扫描题面核对公式及分值，第 21 题在解析说明面积比适用的范围。[2020 年数学二扫描卷](https://images.eduego.com/Uploads/file/20231226/e2e44b3accc5cdd49dd39739e01c45ba.pdf) |

## 2021–2026 年数学（二）来源

每卷有 10 道选择题、6 道填空题和 6 道解答题，满分 150 分。题面和分值按以下版本交叉核对，解析按题号重新推导。

| 年份 | 交叉核对来源与版本说明 |
| --- | --- |
| 2021 | 第 3 题表面积计入两个底面，第 10 题矩阵右下角采用 $-5$，第 14 题求一阶导数。[郑州工商学院存档](https://www.ztbu.edu.cn/uploadfile/files/2023/05/24/20230524103602360.pdf) · [新文道题解](https://oss.hbxinwendao.com/website/upfiles/2021/0912/20210912094405950.pdf) |
| 2022 | 核对第 1、7 题选项，第 12 题保留隐式方程中的 $y^3$。[同期题卷及答案](https://images.eduego.com/Uploads/Ueditor/file/20220111/2022011116.pdf) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/9/26/B1/1B744E5956E50BF06607B2CC4A4_08C6ED3E_4FCA5.pdf) |
| 2023 | 第 2、5、8 题按同期图版校对选项，第 12 题保留根号内的 $3-t^2$，第 21 题第二问保留二阶导数的绝对值。[中国教育在线同期图版](https://www.eol.cn/m/kaoyan/202212/t20221227_2263122.shtml) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/A/C2/D0/CF5ACDE51A289DB2016C0321764_EA19C3CF_5C0F5.pdf) |
| 2024 | 第 18 题采用 $x^2y''+xy'-9y=0$。[中国教育在线同期图版](https://kaoyan.eol.cn/shiti/shuxue/202312/t20231226_2551145.shtml) · [天津仁爱学院存档](https://www.tjrac.edu.cn/sxjxb/info/1340/1482.htm) |
| 2025 | 校对第 7 题四个极限的绝对值位置，第 22 题保留为同一解答题的两问。[完整题卷](https://images.eduego.com/Uploads/file/20250408/e1698c659b970657caf1f84289461d39.pdf) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/3/0D/19/B4D5520F03FC57305C10AE7A14F_A8C628A7_45CE3.pdf) |
| 2026 | 第 6 题积分上限采用 $x^3$，第 7 题积分区域采用单位正方形，第 17 题内层积分下限采用 $|x|$，第 22 题 $\alpha_4$ 的末项采用 $+1$。[环球网校完整题解](https://oss-hqwx-video.hqwx.com/%E3%80%90%E5%AE%8C%E6%95%B4%E3%80%912026%E5%B9%B4%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%EF%BC%88%E4%BA%8C%EF%BC%89%E7%9C%9F%E9%A2%98%E5%8F%8A%E7%AD%94%E6%A1%88%E8%A7%A3%E6%9E%90_b66a6384117a91413863746ed9bec2997330fdb1.pdf) · [掌上考研题卷](https://static.kaoyan.cn/file/question/2025/12/27/f2d851eb315f540c31acc1b434c494c0.pdf) |

## 2009 年数学（三）来源

按完整图版录入 23 道题，并与历年题解核对分值和答案。第 4 题重绘题干图及四幅选项图。第 5 题采用图版的选项顺序，第 7 题保留 A、D 项中两个事件各自的补集，第 12 题按收入对价格的变化率估算，第 20 题给出两组方程的完整解集。 [2009 年数学三图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2009) · [历年题解 PDF](https://lvjr.bitbucket.io/course/kysx/Math3Solution.pdf)

## 2010 年数学（三）来源

对照研招网同期图版、新东方完整图版与考研帮题卷重制 23 道题，答案解析逐题推导。第 2 题保留两个线性组合的条件，第 3 题采用 $g''(x)<0$，第 5 题 D 项采用 $r>s$，第 9 题右端被积函数采用 $x\sin(t^2)$。 [研招网题面及参考答案](https://yz.chsi.com.cn/kyzx/math/201001/20100112/61510700.html) · [新东方完整图版](https://kaoyan.xdf.cn/202310/13540619.html) · [考研帮题卷](https://doc.kmf.com/ky_material/e2/fa/e2fa786709b3ebf7c112d4c4f97944c3.pdf)

## 2011 年数学（三）来源

以新东方完整图版为底本，对照同期图版、高校存档和历年题库核对，解析逐题推导。第 5 题采用互换第 2、3 行，第 10 题取点 $(1,1)$，第 19 题采用三角形区域及 $f(t)$ 作为右端被积函数，并计 10 分，使解答题共 94 分。第 20 题保留 $\beta_1=(1,1,1)^{\mathsf T}$、$\beta_3=(3,4,a)^{\mathsf T}$，第 21 题保留实对称条件。 [新东方完整图版](https://kaoyan.xdf.cn/202310/13540609.html) · [研招网同期图版](https://yz.chsi.com.cn/kyzx/math/201101/20110117/160840353.html) · [闽南师范大学存档](https://math.mnnu.edu.cn/__local/4/8D/20/6138AEF137C4E17027F6DF93187_49C2C14E_618A8.pdf?e=.pdf) · [第 19 题分值](https://www.csgraduates.com/study_methods/math/math3/2011/#19)

## 2012 年数学（三）来源

以新东方完整图版为底本，对照文都同期题卷和历年题解。第 3 题 C、D 项保留图版的积分下限，内层微分采用 $\mathrm{d}x$。第 4 题 D 项为 $3/2<\alpha<2$，第 10 题在 $x=\mathrm e$ 处求导，第 16 题保留 $y$ 轴边界，第 22 题采用联合分布表并求协方差。第 19、23 题分别计 10、11 分。 [新东方完整图版](https://kaoyan.xdf.cn/202310/13540607.html) · [文都同期题卷](https://www.chinakaoyan.com/up_files/FCK/File/news/2012/01/12/2012shuxuesanshiti01.pdf) · [历年题解](https://lvjr.bitbucket.io/course/kysx/Math3Solution.pdf)

## 2013 年数学（三）来源

以新东方图版为底本，对照跨考题卷和逐题图版。第 3、7 题补全图版中缺失的不等号，第 6 题 D 项采用 $a=2$、$b$ 为任意常数。第 18 题按新东方和逐题图版采用固定成本 60,000 元，跨考题卷记为 6,000 元。第 22 题第 (3) 问求 $P(X>2Y)$。 [新东方图版](https://kaoyan.xdf.cn/202310/13540605.html) · [跨考题卷](https://doc.kmf.com/ky_material/e1/00/e100ea6157e4c89151d225c827052ab1.pdf) · [逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2013)

## 2014 年数学（三）来源

以新东方图版为底本，对照逐题图版补全第 4、16、19、23 题的不等号。第 1 题 D 项保留 $a_n<a+1/n$。第 17 题等式右端按两份图版采用 $(4z+\mathrm e^x\cos y)\mathrm e^x$，历年题解的这一因子采用 $\mathrm e^{2x}$。 [新东方图版](https://kaoyan.xdf.cn/202310/13540601.html) · [逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2014) · [历年题解](https://lvjr.bitbucket.io/course/kysx/Math3Solution.pdf)

## 2015–2020 年数学（三）来源

各卷收录 23 题，共 150 分，解析逐题推导。题面以新东方图版为底本，公式、条件及选项与同期题卷和逐题图版交叉核对。 [历年逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89)

| 年份 | 交叉核对来源与版本说明 |
| --- | --- |
| 2015 | 重绘第 2 题二阶导函数图。第 4 题 B 项采用 $1/\sqrt n$，C 项分子采用 $(-1)^n+1$，第 9 题在 $x\to0$ 时取极限。[新东方图版](https://kaoyan.xdf.cn/202310/13540588.html) · [闽南师范大学存档](https://math.mnnu.edu.cn/__local/D/A1/DA/A84718DB997AF16E6FD59E8382C_7BA1EC3D_73895.pdf?e=.pdf) |
| 2016 | 重绘第 1 题导函数图，补全第 3、12 题的区域不等号及第 22 题 $U=1$ 的条件 $X\le Y$。[新东方图版](https://kaoyan.xdf.cn/202310/13540585.html) · [2016 年逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2016) |
| 2017 | 补全第 1 题 $x\le0$、第 8 题 $n\ge2$、第 22 题 $Y\le E(Y)$。第 15 题被积函数采用 $\sqrt{x-t}\,\mathrm e^t$。[新东方图版](https://kaoyan.xdf.cn/202310/13540583.html) · [2017 年逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2017) |
| 2018 | 第 7 题 D 项采用 $0.6$，第 8 题 $S^*$ 定义中根号内的分母采用 $n$。第 13 题按新东方图版求实特征值，同期点评也记载线代填空考查特征值。文都版第 13 题给出另一组条件并求行列式。[新东方图版](https://kaoyan.xdf.cn/202310/13540578.html) · [文都同期题解](https://www.wendu.com/uploadfile/2017/1225/20171225045335466.pdf) · [沈阳新东方同期点评](https://kaoyan.xdf.cn/201712/10746897.html) |
| 2019 | 第 8 题保留 $P(\lvert X-Y\rvert<1)$ 的绝对值。第 17 题采用 $y(1)=\sqrt{\mathrm e}$。第 20 题末问将 $\beta_3$ 用 $\alpha_1,\alpha_2,\alpha_3$ 线性表示。[新东方图版](https://kaoyan.xdf.cn/202310/13540576.html) · [新东方同期题解](https://kaoyan.xdf.cn/201812/10837291.html) · [2019 年逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2019) |
| 2020 | 第 1 题取 $x\to a$。第 4 题保留「收敛区间」，解析说明端点需另行判断。第 11 题采用成本函数 $C(Q)=100+13Q$，并核对第 12、19、20 题的不等号。[新东方图版](https://kaoyan.xdf.cn/202310/13540570.html) · [新东方题解 PDF](https://file.xdf.cn/uploads/200428/675_200428103252CO1UX48uYO9PQhvu.pdf) · [2020 年逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2020) |

## 2021–2026 年数学（三）来源

各卷含 10 道选择题、6 道填空题和 6 道解答题，共 150 分。按下列题源核对题面和分值，解析逐题推导。

| 年份 | 交叉核对来源与版本说明 |
| --- | --- |
| 2021 | 第 7 题核定矩阵右下角为 $-5$，第 13 题采用 $\sqrt x\sin(\pi x)$，第 17、18 题分别保留 $(1+\lvert x\rvert)^{1/x}$ 和 $2\ln\lvert x\rvert$。[新东方题解](https://file.xdf.cn/uploads/210102/1113_210102113107hJ1MybsGoBOxaCNw.pdf) · [郑州工商学院存档](https://www.ztbu.edu.cn/uploadfile/files/2023/05/24/20230524103613832.pdf) · [逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2021) |
| 2022 | 核对第 10 题联合分布表的行序，A 项采用 $-0.6$。[掌上考研题卷](https://static.kaoyan.cn/file/question/2022/11/21/ea56dcdee0a6c11644b67392eb61371f.pdf) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/E/BB/88/9350F2C7F6E4E6FD703232CAD3D_4EBBBC5D_56B56.pdf) · [启航同期版](https://jixun.iqihang.com/uploadfile/2021/1227/20211227102808167.pdf) |
| 2023 | 第 5 题采用 $A,B$ 可逆及分块矩阵左下为 $O$，第 15 题第一个行列式的中央元素为 $a$，第 20 题第 (2) 问保留 $f''$ 的绝对值。[新东方图版](https://mtoutiao.xdf.cn/kaoyan/202310/13540220.html) · [郑州工商学院存档](https://www.ztbu.edu.cn/uploadfile/files/2023/05/24/20230524103841880.pdf) |
| 2024 | 第 11 题分母采用 $1+\cos^2t$，第 18 题保留 $-y\ln(1+z^2)$，第 22 题采用 $T_c=cX_{(n)}$。[中国教育在线同期图版](https://kaoyan.eol.cn/shiti/shuxue/202312/t20231226_2551149.shtml) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/5/BB/C6/021099EEDB95E6436FF134C55A1_5223C927_453D5.pdf) · [逐题图版](https://github.com/lx-ruc/kaoyanshuxue/tree/main/kaoyan_math_images/%E6%95%B0%E5%AD%A6%E4%B8%89/2024) |
| 2025 | 第 1 题 C 项保留根号，第 7 题保留行列式，第 14 题被积函数保留因子 $x$。按启航版题号将第 21、22 题各保留为两问，第 22 题泊松参数采用 $8$。[启航同期题卷](https://aged-jixun-cdn.iqihang.com/2024/1224/20241224094332295.pdf) · [西安外事学院存档](https://edu.xaiu.edu.cn/__local/7/01/C1/8DC571F8909CFAB3A06A15FE5A2_FE2F8339_43011.pdf) · [掌上考研题卷](https://static.kaoyan.cn/file/question/2024/12/22/f4c0c1bef763f04787bc0a6350d4722e.pdf) |
| 2026 | 第 3 题积分上限按新东方版取 $x^3$，补全掌上考研题卷中缺失的第 12 题极限。第 21 题 $\alpha_4$ 末项取 $+1$，第 22 题保留 $E(\widehat\theta)=\theta$。[新东方图版](https://mtoutiao.xdf.cn/kaoyan/202512/15055475.html) · [掌上考研题卷](https://static.kaoyan.cn/file/question/2025/12/27/000fde2e45f4bafcc0bde33b16b8647b.pdf) |

## 新增试卷

1. 在 `yearly-paper/<科目>/` 下创建对应年份的目录，参考 `yearly-paper/math-1/2019/main.tex` 将完整试题和答案解析写入同一份 `main.tex`。做题本使用 `yearly-practice-version/<科目>/<年份>/main.tex`。
2. 按原卷录入题型、题号、题干、选项、分值和插图，并根据原卷调整分节。插图可以放在当年目录的 `figures/` 下。
3. 在当年目录编译对应入口，提交 LaTeX 源码和试卷使用的插图。编译产物留在 LaTeX 入口的同级目录，由 Git 忽略。
