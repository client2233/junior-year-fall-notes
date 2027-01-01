# 17-3 Python 作图 · Matplotlib 基础

> 系列：[[17-1-学术图表规范与图表类型选择]] · [[17-2-R语言作图·ggplot2与基础绘图]] · [[05-2-Python序列处理·从DNA到蛋白质]]

> 课件来源：南开大学数学科学学院 高建召《R 作图》第 57–76 页

`matplotlib` 是 Python 最基础的 2D 科学绘图库，安装与导入：

```bash
pip install matplotlib
# 或 conda install matplotlib
```

```python
import matplotlib.pyplot as plt
import numpy as np
```

---

## 54.1 `pyplot` 常用辅助方法

| 方法 | 作用 |
|---|---|
| `plt.xlabel()` / `plt.ylabel()` | 设置 x、y 轴标签 |
| `plt.xlim()` / `plt.ylim()` | 设置 x、y 轴显示范围 |
| `plt.title()` | 设置图标题 |
| `plt.legend()` | 显示图例（需配合绘图时的 `label=` 参数） |
| `plt.text(x, y, s)` | 在任意坐标位置添加文字标注 |
| `plt.axhline(y)` / `plt.axvline(x)` | 添加水平 / 垂直参考线 |
| `plt.cla()` / `plt.clf()` / `ax.clear()` | 清除当前坐标轴 / 清除整张画布（现代 `pyplot` 无 `plt.clear()`） |
| `plt.savefig("fig.png", dpi=600)` | 保存图片（须在 `plt.show()` **之前**调用，否则可能存成空白图） |
| `plt.show()` | 在屏幕上显示图像 |

---

## 54.2 常见图形代码速查

### 1. 折线图（Line Graph）

若只传一个序列给 `plt.plot([1, 2, 3, 4])`，`matplotlib` 会默认它为 **y 值**，并自动生成 `x = [0, 1, 2, 3]`。

```python
# 双曲线 + 样式定制
x = [1, 2, 3, 4, 5, 6]
y = [2, 4, 1, 5, 2, 6]
plt.plot(x, y, color='green', linestyle='dashed', linewidth=3,
         marker='o', markerfacecolor='blue', markersize=12, label='series 1')
plt.xlim(1, 8); plt.ylim(1, 8)
plt.xlabel('x - axis'); plt.ylabel('y - axis')
plt.title('Some cool customizations!')
plt.legend()
plt.savefig('line.png', dpi=300)
plt.show()
```

### 2. 绘制数学函数曲线（配合 `numpy`）

```python
x = np.arange(0, 2 * np.pi, 0.1)
y = np.sin(x)
plt.plot(x, y, color='green')
plt.axhline(0, color='gray', linewidth=0.8)
plt.axvline(0, color='gray', linewidth=0.8)
plt.show()
```

### 3. 柱状图与条形图（`bar` / `barh`）

```python
names = ['one', 'two', 'three', 'four', 'five']
height = [10, 24, 36, 40, 5]

# 竖向柱状图
plt.bar(names, height, width=0.8, color=['red', 'green'])
plt.xlabel('x - axis'); plt.ylabel('y - axis')
plt.title('My bar chart!')
plt.show()

# 横向条形图
plt.barh(names, height, color='yellowgreen')
plt.show()
```

### 4. 直方图（`hist`）

```python
ages = [2, 5, 70, 40, 30, 45, 50, 45, 43, 40, 44, 60, 7, 13, 57, 18, 90, 77, 32, 21, 20, 40]
plt.hist(ages, bins=10, range=(0, 100), color='green', histtype='bar', rwidth=0.8, alpha=0.8)
plt.xlabel('age'); plt.ylabel('No. of people')
plt.title('My histogram')
plt.show()
```

- `bins`：分箱数量（分为多少组）；
- `alpha`：透明度（`0 ~ 1`），多组直方图叠加时尤为重要。

### 5. 散点图（`scatter`）

```python
x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
y = [2, 4, 5, 7, 6, 8, 9, 11, 12, 12]
plt.scatter(x, y, label='stars', color='green', marker='*', s=30)
plt.xlabel('x - axis'); plt.ylabel('y - axis')
plt.title('My scatter plot!')
plt.legend()
plt.show()
```

### 6. 饼图（`pie`）

```python
activities = ['eat', 'sleep', 'work', 'play']
slices = [3, 7, 8, 6]
colors = ['r', 'y', 'g', 'b']
plt.pie(slices, labels=activities, colors=colors,
        startangle=90, shadow=True, explode=(0, 0, 0.1, 0),
        radius=1.2, autopct='%1.1f%%')
plt.legend()
plt.show()
```

---

## 54.3 Python 进阶可视化生态

| 库 | 特点与网址 |
|---|---|
| `seaborn` | 基于 `matplotlib` 的统计绘图库，默认配色美观，擅长箱线图、小提琴图、热力图、成对关系图：`https://seaborn.pydata.org/` |
| `pandas.DataFrame.plot` | 直接从表格快速出图：`https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.html` |
| `plotly` | 交互式、网页级开源绘图库：`https://plotly.com/python/` |

---

## 订正

1. **课件第 69 页 `plt.bar(left, height, ...)` 已失效且变量未定义**：① 示例代码里未定义 `left`；② Matplotlib 3.x 已移除 `left` 参数名，应直接写 `plt.bar(names, height, ...)` 或 `plt.bar(range(len(names)), height, tick_label=names, ...)`。
2. **课件第 70 页变量名遮蔽内置函数**：`range = (0, 100)` 会覆盖 Python 内置的 `range()`，建议改名（如 `val_range = (0, 100)`）或直接以关键字参数传入 `range=(0, 100)`。
3. **课件第 72 页弯引号报错**：`color=“blue"` 使用了中文左双引号，直接粘贴运行会报 `SyntaxError`，应为英文直引号 `color="blue"`。
4. **课件第 62 页 `clear()` 方法提醒**：`pyplot` 顶层没有 `plt.clear()` 函数；清除当前坐标轴请用 `plt.cla()`，清除整张图请用 `plt.clf()`（面向对象 API 中为 `ax.clear()`）。

---

系列：[[17-1-学术图表规范与图表类型选择]] · [[17-2-R语言作图·ggplot2与基础绘图]] · [[05-2-Python序列处理·从DNA到蛋白质]]
