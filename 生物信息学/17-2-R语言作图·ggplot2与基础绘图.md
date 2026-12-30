# 17-2 R 语言作图 · `ggplot2` 图形语法与基础绘图

> 系列：[[17-1-学术图表规范与图表类型选择]] · [[17-3-Python作图·Matplotlib基础]] · [[05-3-结构与组学数据·PDB与单细胞]]

> 课件来源：南开大学数学科学学院 高建召《R 作图》第 27–56 页（`ggplot2` 与其他 R 作图）、第 77–112 页（R 基本作图自学）

---

## 53.1 推荐 R 绘图生态包

| R 包 | 核心用途 |
|---|---|
| `ggplot2` | 基于图形语法（*The Grammar of Graphics*，Wilkinson 2005；Hadley Wickham 实现）的图层化作图包；数据映射与图形细节解耦，扩展生态极丰富 |
| `esquisse` | 交互式拖拽生成 `ggplot2` 代码（`devtools::install_github("dreamRs/esquisse")` 或 `install.packages("esquisse")`） |
| `ggsci` | 提供经典期刊配色主题（如 *Nature*、*Science*、*NEJM*、*Lancet*） |
| `Cairo` | 高质量抗锯齿渲染输出矢量图（`PDF`、`SVG`）和位图（`TIFF`、`PNG`、`JPEG`） |
| `ggthemes` | 提供 `theme_economist()`、`theme_wsj()`、`theme_excel()`、`theme_few()`、`theme_solarized()`、`theme_stata()`、`theme_tufte()` 等扩展主题 |

---

## 53.2 `ggplot2` 核心语法（图层叠加）

`ggplot2` 的核心思想是**用 `+` 逐层叠加**，通常包含：数据（`data`）→ 美学映射（`aes`）→ 几何对象（`geom_*`）→ 统计变换（`stat_*`）→ 标尺（`scale_*`）→ 坐标系（`coord_*`）→ 分面（`facet_*`）→ 主题（`theme_*`）。

### 准备示例数据集（`diamonds` 抽样）

```r
library(ggplot2)
data(diamonds)
set.seed(100)
small <- diamonds[sample(nrow(diamonds), 100), ]
head(small)
# 列含义：carat(克拉), cut(切工), color(颜色), clarity(净度),
#         depth(深度), table(宽度), price(价格), x/y/z
```

### 1. 快速绘图 `qplot()`（了解即可，新版本已弃用）

```r
set.seed(100)
x <- 1:100; y <- rnorm(100)
qplot(x, y, main = "plot by qplot()")

theme_set(theme_bw())
# 提示：ggplot2 >= 3.4.0 已弃用 qplot()，日常建议直接写 ggplot()
qplot(x = carat, y = price, data = small, color = cut, shape = cut,
      main = "qplot function", size = I(2))
qplot(carat, price, data = small, color = cut, geom = "smooth", main = "smooth")
# geom 可取: "point", "line", "smooth", "boxplot", "histogram", "density", "bar"
```

### 2. 美学映射（`aes`）与几何对象（`geom_*`）

```r
# 映射：x, y, 形状, 颜色
p <- ggplot(data = small, mapping = aes(x = carat, y = price, shape = cut, colour = color))
p + geom_point()

# 直方图（堆叠 / 并列）
p <- ggplot(small)
p + geom_histogram(aes(x = price))
p + geom_histogram(aes(x = price, fill = cut))
p + geom_histogram(aes(x = price, fill = cut), position = "dodge")

# 核密度图
p + geom_density(aes(x = price, colour = cut))

# 分组箱线图
p + geom_boxplot(aes(x = cut, y = price, fill = color))
```

常用 `geom_*` 函数速查：
- 点/线：`geom_point`, `geom_jitter`, `geom_line`, `geom_path`, `geom_step`, `geom_smooth`, `geom_segment`, `geom_abline`, `geom_hline`, `geom_vline`
- 分布：`geom_histogram`, `geom_bar`, `geom_density`, `geom_boxplot`, `geom_violin`, `geom_dotplot`, `geom_freqpoly`, `geom_rug`
- 误差与区间：`geom_errorbar`, `geom_errorbarh`, `geom_crossbar`, `geom_linerange`, `geom_pointrange`, `geom_ribbon`
- 二维与区域：`geom_bin2d`, `geom_hex`, `geom_density2d`, `geom_contour`, `geom_tile`, `geom_raster`, `geom_area`, `geom_polygon`, `geom_rect`, `geom_map`, `geom_text`, `geom_quantile`, `geom_blank`

### 3. 标尺（`scale_*`）

控制坐标刻度的变换与颜色等视觉属性的映射方式：

```r
p <- ggplot(small)
p + geom_point(aes(x = carat, y = price, shape = cut, colour = color)) +
  scale_y_log10() +
  scale_colour_manual(values = rainbow(7))
```

### 4. 统计变换（`stat_*`）与全局/局部映射陷阱

```r
# ✅ 正确：aes(x, y) 写在 ggplot() 里作为全局映射，geom_point 与 stat_smooth 都能读到
p <- ggplot(small, aes(x = carat, y = price))
p + geom_point() + scale_y_log10() + stat_smooth()

# ❌ 报错：aes(x, y) 只写在 geom_point() 里属于局部映射，stat_smooth() 找不到 x 和 y
ggplot(small) + geom_point(aes(x = carat, y = price)) + scale_y_log10() + stat_smooth()
```

常用 `stat_*`：`stat_identity`, `stat_bin`, `stat_bin2d`, `stat_binhex`, `stat_density`, `stat_density2d`, `stat_boxplot`, `stat_smooth`, `stat_summary`, `stat_summary2d`, `stat_summary_hex`, `stat_qq`, `stat_ecdf`, `stat_quantile`, `stat_function`, `stat_sum`, `stat_unique`, `stat_contour`, `stat_bindot`, `stat_abline`, `stat_hline`, `stat_vline`, `stat_spoke`。

### 5. 坐标系统（`coord_*`）

```r
# 横纵轴翻转（柱状图 → 条形图）
ggplot(small) + geom_bar(aes(x = cut, fill = cut)) + coord_flip()

# 极坐标（堆叠柱状图 → 饼图）
ggplot(small) + geom_bar(aes(x = factor(1), fill = cut)) + coord_polar(theta = "y")
```

### 6. 分面（`facet_*`）与主题（`theme_*`）

```r
# 按 cut 分组画子图
ggplot(small, aes(x = carat, y = price)) +
  geom_point(aes(color = cut)) +
  facet_wrap(~ cut)

# 标题与坐标轴标签
p <- ggplot(small) + geom_boxplot(aes(x = cut, y = price, fill = color))
p + ggtitle("Price vs Cut") + xlab("Cut") + ylab("Price")

# 白色背景（内置于 ggplot2，无需 ggthemes）
p + theme_bw()
p + theme_classic()
```

---

## 53.3 其他常见 R 特色作图

### 蝴蝶曲线（参数方程 + `geom_path`）

```r
theta <- seq(0, 24 * pi, length = 2000)
radius <- exp(cos(theta)) - 2 * cos(4 * theta) + sin(theta / 12)^5
dd <- data.frame(x = radius * sin(theta), y = radius * cos(theta))
ggplot(dd, aes(x, y)) + geom_path() + xlab("") + ylab("")
```

### 韦恩图（`VennDiagram`）

```r
library(VennDiagram)
mydat <- list(A = 1:10, B = 3:8, C = 6:9)
venn.diagram(mydat, fill = c("red", "green", "blue"), filename = "venn.tiff")
# 其他可用包：venneuler (最多 5 组)、gplots (5 组)、limma (3 组)
# 安装 Bioconductor 包请使用现代方式：BiocManager::install("limma")
```

### 网络图（`igraph`）

```r
install.packages("igraph")
library(igraph)

g1 <- graph(edges = c(1, 2, 2, 3, 3, 1), n = 3, directed = FALSE)
plot(g1)

emptyg <- make_empty_graph(10); plot(emptyg)
fullg  <- make_full_graph(10);  plot(fullg)
trg    <- make_tree(10, children = 2, mode = "undirected"); plot(trg)
```

### 课件作业（第 56 页）：展示 R 中所有 `pch` 点符号

`pch = 0:25` 为内置 26 种几何符号（其中 `21:25` 可通过 `bg=` 单独指定填充色），此外也可传入单个 ASCII 字符（如 `"a"`, `"*"`, `"+"`）。

```r
# 简洁展示 pch = 0:25 与部分字符符号
plot(0:25 %% 6, 4 - 0:25 %/% 6, pch = 0:25, col = "red3", bg = "slateblue3",
     cex = 2, xlim = c(-0.5, 5.5), ylim = c(-0.5, 4.5), axes = FALSE, xlab = "", ylab = "",
     main = "Plot symbols in R (pch = 0:25)")
text(0:25 %% 6 - 0.35, 4 - 0:25 %/% 6, labels = 0:25, cex = 0.9)
```

---

## 53.4 R 基础作图（Base Graphics）速查

### 高水平作图 vs 低水平作图

- **高水平作图**（新建画布）：`plot()`, `hist()`, `boxplot()`, `pie()`, `barplot()`, `pairs()`, `qqnorm()`, `stripchart()`, `dotchart()`, `contour()`, `persp()`
- **低水平作图**（在已有图形上叠加修饰）：`points()`, `lines()`, `abline()`, `rug()`, `arrows()`, `text()`, `title()`, `legend()`, `axis()`, `box()`, `qqline()`（`curve(..., add = TRUE)` 也可作为低水平函数）

### `plot()` 核心参数表

| 参数 | 含义 | 常用取值 |
|---|---|---|
| `main=` | 主标题 | 字符串 |
| `xlab=, ylab=` | x、y 轴标签 | 字符串 |
| `xlim=, ylim=` | x、y 轴显示范围 | `c(min, max)` |
| `type=` | 图形类型 | `"p"` 点, `"l"` 线, `"b"` 点线不穿点, `"o"` 线穿过点, `"h"` 垂直线 |
| `bty=` | 边框样式 | `"o"`, `"l"`, `"7"`, `"c"`, `"n"`(无框) |
| `pch=` | 点符号样式 | `0:25` 或单字符 |
| `cex=` | 缩放倍数 | 数值（默认 `1`） |
| `lty=` | 线型 | `1` 实线, `2` 虚线, `3` 点线 等 |
| `lwd=` | 线宽 | 数值 |
| `col=` | 颜色 | `"red"`, `rgb(0,0.5,0)`, 十六进制色值 |

### 典型基础作图示例汇总

#### 1. 双曲线叠加与 `ylim` 截断坑

```r
autos <- read.table("autos.dat", header = TRUE)
cars <- autos$cars; trucks <- autos$trucks

# 坑：直接先 plot(cars) 会按 cars 范围固定 y 轴，导致 trucks 顶点 12 被截断！
max_range <- range(cars, trucks)
plot(cars, type = "o", col = "blue", ylim = max_range, axes = FALSE, ann = FALSE)
axis(1, at = 1:5, labels = month.name[1:5])
axis(2, las = 1, at = 4 * (0:(max_range[2] %/% 4)))
box()
lines(trucks, type = "o", pch = 22, lty = 2, col = "red")
title(main = "Autos", col.main = "red", font.main = 4)
title(xlab = "Months", ylab = "Total", col.lab = rgb(0, 0.5, 0))
legend("topleft", c("cars", "trucks"), col = c("blue", "red"), pch = 21:22, lty = 1:2)
```

#### 2. 命令行保存图片

```r
png(filename = "figure.png", height = 295, width = 300)
plot(cars, type = "b", col = "blue", main = "Autos for PNG")
dev.off()
# 同理可用 pdf("fig.pdf"), postscript("fig.eps"), tiff("fig.tif", res=600, compression="lzw"), jpeg("fig.jpg")
```

#### 3. 单样本分布：统计量、直方图、密度、经验分布、茎叶图、Q-Q 图、箱线图

```r
# 常用单总体统计特征
mean(x)      # 均值（注意：课件第 78 页错写成 median()）
median(x)    # 中位数
var(x)       # 方差
sd(x)        # 标准差
quantile(x)  # 分位数
summary(x); fivenum(x) # 概况与五数

# 直方图 + 核密度 vs 正态理论密度
stu.weight <- c(75.0, 64.0, 47.4, 66.9, 62.2, 62.2, 58.7,
                63.5, 66.6, 64.0, 57.0, 69.0, 56.9, 50.0, 72.0)
hist(stu.weight, freq = FALSE, main = "Histogram of stu.weight")  # freq=F 表示密度/频率
lines(density(stu.weight), col = "blue", lty = 3, lwd = 3)
xg <- seq(min(stu.weight), max(stu.weight), length.out = 200)
lines(xg, dnorm(xg, mean(stu.weight), sd(stu.weight)), col = "red", lty = 4, lwd = 3)
legend("topleft", c("density of stu.weight", "density of normal distribution"),
       col = c("blue", "red"), lty = 3:4)

# 经验分布函数 (ECDF) vs 正态 CDF
plot(ecdf(stu.weight), verticals = TRUE, col = "blue", lwd = 3)
lines(xg, pnorm(xg, mean(stu.weight), sd(stu.weight)), col = "red", lwd = 3)

# 茎叶图、正态 Q-Q 图、箱线图
stem(stu.weight)
qqnorm(stu.weight, col = "blue"); qqline(stu.weight, col = "red")
boxplot(stu.weight)
```

#### 4. 列联表、多样本与高维基础图形

```r
# 边际频数与边际频率
caff <- matrix(c(652, 1537, 598, 242, 36, 46, 38, 21, 218, 327, 106, 67),
               nrow = 3, byrow = TRUE)
colnames(caff) <- c("0", "1-150", "151-300", ">300")
rownames(caff) <- c("Married", "Prev.married", "Single")
margin.table(caff, 1); margin.table(caff, 2)  # 行和 / 列和
prop.table(caff, 1);   prop.table(caff, 2)    # 行比例 / 列比例
barplot(caff)

# 平行箱线图（必须用公式 ~）
data(iris)
boxplot(Sepal.Length ~ Species, data = iris)

# 矩阵散点图、点图与三维图形
data(mtcars)
pairs(~ mpg + disp + drat + wt, data = mtcars)
# 或 lattice::splom(~ mtcars[1:4])
dotchart(t(autos), col = 1:3, main = "Dotchart of Autos", cex = 0.8)

# 多子图布局（保存并恢复原参数）
opar <- par(mfrow = c(2, 2))
# ... 绘制 3~4 张子图 ...
par(opar)

# 等高线与静态 3D 曲面
x <- y <- seq(-2 * pi, 2 * pi, pi / 15)
z <- outer(x, y, function(x, y) sin(x) * sin(y))
contour(x, y, z, col = "blue")
persp(x, y, z, theta = 30, phi = 30, expand = 0.7, col = "lightblue")

# 交互 3D（rgl）
library(rgl)
plot3d(mtcars[1:3], col = "blue", size = 3)
```

---

## 53.5 参考资源（课件第 110–111 页）

- `https://www.r-graph-gallery.com/all-graphs/`（R 图形画廊，最推荐）
- `http://www.cyclismo.org/tutorial/R/plotting.html`
- `http://www.harding.edu/fmccown/r/#autosdatafile`
- `http://addictedtor.free.fr/graphiques/`

---

## 订正

1. **R 区分大小写，课件多处首字母误大写**：`Set.seed(100)` → `set.seed(100)`（第 31 页）；`Require(ggthemes)` → `require(ggthemes)`（第 51 页）；`Install.packages("igraph")` → `install.packages("igraph")`（第 55 页）；`Par(mfrow=c(a,b))` → `par(mfrow=c(a,b))`（第 103 页）；`Barplot()` → `barplot()`（第 100 页）。
2. **课件第 32 页 `qplot(..., cex=2)` 写法有误**：`qplot` 中控制点大小应使用 `size = I(2)`（`cex` 是基础作图参数，传入 `qplot` 会被当作图例美学映射，图中右侧多出了无意义的 `size: 2` 图例）。另外 `qplot()` 在 `ggplot2 >= 3.4.0` 中已弃用。
3. **课件第 51 页误导**：`theme_bw()` 与 `theme_classic()` **内置于 `ggplot2`**，并不需要安装 `ggthemes`。
4. **课件第 54 页 Bioconductor 安装方式已过时**：`source("http://www.bioconductor.org/biocLite.R"); biocLite("limma")` 已停用多年，现代 R 中须使用 `BiocManager::install("limma")`。
5. **课件第 55 页代码被裁切**：`mode="undirec` 完整应为 `mode = "undirected"`。
6. **课件第 78 页严重概念错误**：`均值 median()` —— **`median()` 是中位数**，**均值是 `mean()`**！且「标准方差」规范说法为「标准差」。
7. **课件第 96 页两处错误**：① `aatach(iris)` 拼写错误，应为 `attach(iris)`（更推荐使用 `data = iris` 参数避免污染命名空间）；② **`boxplot(Sepal.Length, Species)` 并不会按物种分组**，而是把两列各自画成一个箱线图——分组箱线图必须用公式 `Sepal.Length ~ Species`。
8. **课件第 91、86–87、45、108 页小问题**：第 45 页 `coordinante` → `coordinate`；第 86–87 页 `Heat Coloar` → `Heat Color`；第 91 页 `distirbution` → `distribution`，且 `x <- min:max` 步长为 1 会使理论正态曲线发折，应改用 `seq(min, max, length.out = 200)`；第 108 页 `xlim=, ylim=` 漏写了 `and y-limits`；第 106 页 `require(onion) data(bunny)` 之间缺少换行或分号。

---

系列：[[17-1-学术图表规范与图表类型选择]] · [[17-3-Python作图·Matplotlib基础]] · [[05-3-结构与组学数据·PDB与单细胞]]
