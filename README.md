# 方程绘图

[打开在线版](https://luckyaladdin.github.io/equation-grapher/)

一个单文件 HTML 数学图像应用，支持：

- 二维和三维隐式方程，例如 `x^2 + y^2 = 4`、`x^2 + y^2 + z^2 = 4`
- 显式曲面 `z = x^2 - y^2`
- 绝对值与嵌套绝对值，例如 `|x| + |y| = 2`、`||x| - 1| + |y| = 1`
- 二维和三维参数曲线（元组或分行写法），并用 `t ∈ [a, b]` 指定范围
- LaTeX 花括号写法：`\frac{x^2}{4}`、`\sqrt{x^2 + y^2}`、`\left( \frac{x}{2} \right)`、`{}` 分组
- `\begin{cases}...\end{cases}`、`\begin{array}{l}...\end{array}`、`aligned` 等大括号方程组，按行展开为多个方程
- 应用内数学键盘，含基本、函数和模板标签页
- 2D 平移/缩放、3D 拖动旋转/缩放、坐标范围调整和本地保存

参数曲线示例：

```text
(x, y) = (cos(t), sin(t))
t ∈ [0, 2π]
```

三维螺旋线：

```text
(x, y, z) = (cos(t), sin(t), t / pi)
t ∈ [0, 4π]
```

LaTeX 分数椭圆：

```text
\frac{x^2}{4} + \frac{y^2}{9} = 1
```

LaTeX 大括号方程组（每一行需要是一个完整方程）：

```text
\begin{cases}
x^2 + y^2 = 4 \\
y = x
\end{cases}
```

Three.js 通过公共 CDN 加载；首次打开 3D 图像需要联网。
