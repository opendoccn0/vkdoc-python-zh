# 5. 相交

在本章中，你将开发一些算法，这些算法能告诉你直线和平面如何与各种对象相交。你将要开发的技术在后续移除隐藏线和追踪物体投射的阴影时会很有用。你还将学习如何展示直线和平面与球体的相交。正如你将看到的，没有一种神奇的算法能适用于所有情况；每种情况都需要其独特的方法。虽然你可能永远不需要其中某些算法，例如直线与扇形区域的相交，但这些基于向量几何的步骤很有趣，并且应该能为你提供在遇到不同情况时所需的工具。

这些解决方案中的许多都可以用解析方法推导，而不是使用向量。例如，直线与球体相交的解可以通过将直线方程与球体方程结合得到。结果是一个二次方程，求解后能得到入射点和出射点。只要你处理的是可以用简单方程表示的对象，这种方法可能既快速又简单。然而，基于向量的步骤虽然看起来更复杂，但实际上相当简单直观。它们也可以更加通用，更能适应不寻常的情况。你将在这里使用它们。

## 直线与矩形平面相交

图 5-1 展示了一条直线与一个矩形平面相交的情形。你将开发一个算法和程序来找到交点，即所谓的*命中点*。这里我们假设平面是有限的，但并非必须如此。经过分析后，你会发现这里没有任何条件要求平面必须是有限的。我们最初也假设平面是矩形的。它不一定是矩形，但就目前而言，将其保持为有限且矩形会更简单。

![](img/456962_2_En_5_Fig1_HTML.jpg)

一个正方形的示意图，顶点标记为 0 到 4，左侧标有 3 个坐标轴，中心有一个命中点，一条对角线 Q h 穿过命中点，对角线的左右两端分别标记为 4 和 5。

图 5-1

直线与矩形平面相交的几何结构

该平面的角点位于 0、1、2 和 3。它们相对于旋转中心 `(xc,yc,zc)` 的局部坐标为 `(x0,y0,z0)` - `(x3,y3,z3)`。直线从 `x[4],y[4],z[4]` 开始，到 `x[5],y[5],z[5]` 结束。它在命中点处与平面相交。

在角点 0 处有三个单位向量：`û`、`v̂` 和 `n̂`。单位向量 `v̂` 从角点 0 指向 1；`û` 从 0 指向 3。`n̂` 是平面的法向量。`l̂` 是沿直线从 4 指向 5 的单位向量。`Q[45]` 是从 4 到 5 的距离。`Q[h]` 是从 4 到命中点的距离。`Q[n]` 是从 4 到平面的垂直距离。你的目标是确定命中点 `(xh,yh,zh)` 的位置。利用向量几何，你可以写出以下关系式：

距离 4 → 5：

```
a=x[5]-x[4]
```

(5-1)

```
b=y[5]-y[4]
```

(5-2)

```
c=z[5]-z[4]
```

(5-3)

```
Q₄₅=√(a²+b²+c²)
```

(5-4)

单位向量 4 → 5：

```
lx=a/Q₄₅
```

(5-5)

```
ly=b/Q₄₅
```

(5-6)

```
lz=c/Q₄₅
```

(5-7)

```
l̂= lxî+ lyĵ+ lzķ
```

(5-8)

距离 0 → 3：

```
a=x[3]-x[0]
```

(5-9)

```
b=y[3]-y[0]
```

(5-10)

```
c=z[3]-z[0]
```

(5-11)

```
Q₀₃=√(a²+b²+c²)
```

(5-12)

单位向量 0 → 3：

```
ux=a/Q₀₃
```

(5-13)

```
uy=b/Q₀₃
```

(5-14)

```
uz=c/Q₀₃
```

(5-15)

```
û= uxî+ uyĵ+ uzķ
```

(5-16)

距离 0 → 1：

```
a=x[1]-x[0]
```

(5-17)

```
b=y[1]-y[0]
```

(5-18)

```
c=z[1]-z[0]
```

(5-19)

```
Q₀₁=√(a²+b²+c²)
```

(5-20)

单位向量 0 → 1：

```
vx=a/Q₀₁
```

(5-21)

```
vy=b/Q₀₁
```

(5-22)

```
vz=c/Q₀₁
```

(5-23)

```
v̂= vxî+ vyĵ+ vzķ
```

(5-24)

单位向量 `n̂` ：

![$$ \hat{\mathbf{n}}=\hat{\mathbf{u}}\times \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_Equ25.png)

(5-25)

![$$ =\left[\begin{array}{ccc}\hat{\mathbf{i}}&amp; \hat{\mathbf{j}}&amp; \hat{\mathbf{k}}\\ {} ux&amp; uy&amp; uz\\ {} vx&amp; vy&amp; vz\end{array}\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ26.png)

(5-26)

![$$ \hat{\mathrm{n}}=\hat{\boldsymbol{i}}\underset{nx}{\underbrace{\left( uy\cdotp vz- uz\cdotp vy\right)}}+\hat{\boldsymbol{j}}\underset{ny}{\underbrace{\left( uz\cdotp vx- ux\cdotp vz\right)}}+\hat{\boldsymbol{k}}\underset{nz}{\underbrace{\left( ux\cdotp vy- uy\cdotp vx\right)}} $$](img/456962_2_En_5_Chapter_TeX_Equ27.png)

(5-27)

![$$ \hat{\boldsymbol{n}}= nx\hat{\boldsymbol{i}}+ ny\hat{\boldsymbol{j}}+ nz\hat{\boldsymbol{k}} $$](img/456962_2_En_5_Chapter_TeX_Equ28.png)

(5-28)

![$$ nx= uy\cdotp vz- uz\cdotp vy $$](img/456962_2_En_5_Chapter_TeX_Equ29.png)

(5-29)

![$$ ny= uz\cdotp vx- ux\cdotp vz $$](img/456962_2_En_5_Chapter_TeX_Equ30.png)

(5-30)

![$$ nz= ux\cdotp vy- uy\cdotp vx $$](img/456962_2_En_5_Chapter_TeX_Equ31.png)

(5-31)

向量 0 → 4：

![$$ {\boldsymbol{V}}_{04}=v{x}_{04}\hat{\boldsymbol{i}}+v{y}_{04}\hat{\boldsymbol{j}}+v{z}_{04}\hat{\boldsymbol{k}} $$](img/456962_2_En_5_Chapter_TeX_Equ32.png)

(5-32)

![$$ v{x}_{04}=x\left[4\right]-x\left[0\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ33.png)

(5-33)

![$$ v{y}_{04}=y\left[4\right]-y\left[0\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ34.png)

(5-34)

![$$ v{z}_{04}=z\left[4\right]-z\left[0\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ35.png)

(5-35)

点 4 到平面的垂直距离：

![$$ {Q}_n=\left|{\boldsymbol{V}}_{04}\cdotp \hat{\boldsymbol{n}}\right| $$](img/456962_2_En_5_Chapter_TeX_Equ36.png)

(5-36)

交点：

![$$ {Q}_n={Q}_h\mathit{\cos}(p)=v{x}_{04} nx+v{y}_{04} ny+v{z}_{04} nz $$](img/456962_2_En_5_Chapter_TeX_Equ37.png)

(5-37)

![$$ {Q}_h=\frac{Q_n}{\mathit{\cos}(p)} $$](img/456962_2_En_5_Chapter_TeX_Equ38.png)

(5-38)

![$$ \mathit{\cos}(p)=\hat{\boldsymbol{l}}\cdotp \hat{\boldsymbol{n}} $$](img/456962_2_En_5_Chapter_TeX_Equ39.png)

(5-39)

![$$ = lx\cdotp nx+ ly\cdotp ny+ lz\cdotp nz $$](img/456962_2_En_5_Chapter_TeX_Equ40.png)

(5-40)

![$$ xh=x\left[4\right]+{Q}_h lx $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ41.png)

(5-41)

![$$ yh=y\left[4\right]+{Q}_h ly $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ42.png)

(5-42)

![$$ zh=z\left[4\right]+{Q}_h lz $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ43.png)

(5-43)

方程 5-41、5-42 和 5-43 给出了命中点相对于点 0 的坐标。

你可以测试命中点是否位于平面边界内。图 5-2 展示了其几何结构。向量`V0h`从角点 0 延伸到命中点 h。`up`和`vp`分别是`V0h`在 03 方向和 01 方向上的投影。要测试命中点是否在边界内或外：

如果`up < 0`或`up > Q03`      命中点超出边界

如果`vp < 0`或`vp > Q01`      命中点超出边界

设`xh`、`yh`、`zh`为命中点 h 的坐标，你可以按如下方式计算`up`和`vp`：

![$$ a= xh-x\left[0\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ44.png)

(5-44)

![$$ b= yh-y\left[0\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ45.png)

(5-45)

![$$ c= zh-z\left[0\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ46.png)

(5-46)

![$$ \mathbf{V}\mathbf{0}\mathbf{h}=a\hat{\mathbf{i}}+b\hat{\mathbf{j}}+c\hat{\mathbf{k}} $$](img/456962_2_En_5_Chapter_TeX_Equ47.png)

(5-47)

![](img/456962_2_En_5_Fig2_HTML.jpg)

一幅展示边界外几何结构的示意图，图中一条直线与一个矩形平面相交。该平面由四个点定义，分别标记为 0、1、2 和 3。一条对角线在标记为 h 的点处与平面相交。在顶点 0 和点 h 之间绘制了一条直线`V0h`。

图 5-2

边界外几何结构

为了求`up`，你需要将`V0h`投影到 03 方向上。为此，你需要计算`V0h`与`û`的点积：

![$$ up=a\cdotp ux+b\cdotp uy+c\cdotp uz $$](img/456962_2_En_5_Chapter_TeX_Equ48.png)

(5-48)

为了求`vp`，你需要计算`V0h`与![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq7.png)的点积：

![$$ vp=a\cdotp vx+b\cdotp vy+c\cdotp vz $$](img/456962_2_En_5_Chapter_TeX_Equ49.png)

(5-49)

如果你认为从 4 到 5 的线段是有限的，你可以测试它是否足够长以到达平面。根据图 5-1，

![$$ a= xh-x\left[4\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ50.png)

(5-50)

![$$ b= yh-y\left[4\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ51.png)

(5-51)

![$$ c= zh-z\left[4\right] $$](images/456962_2_En_5_Chapter/456962_2_En_5_Chapter_TeX_Equ52.png)

(5-52)

![$$ Q4h=\sqrt{a²+{b}²+{c}²} $$](img/456962_2_En_5_Chapter_TeX_Equ53.png)

(5-53)

如果 `Q45 < Qh`，线段过短，无命中。

所有这些都已整合到清单 5-1 中，其结构与第 3 章的清单 3-5 相同，尽管某些函数和操作已作修改。与那个程序一样，旋转方向和角度通过键盘输入。旋转是可叠加的；例如，如果系统先绕 `Rx` 旋转 40 度，再绕 `Rx` 旋转 10 度，则总角度为 50 度。`Ry` 和 `Rz` 的操作方式类似。

清单 5-1 中硬编码了一些数据，例如矩形平面及其相交直线的定义。这些数据在清单的第 18-20 行中显示。每个列表中有六个元素，编号为 `[0]`-`[5]`：`[0]`-`[3]` 是平面的四个角点，而 `[4]` 和 `[5]` 是直线的起点和终点。它们与图 5-1 和图 5-2 中的示意图相协调。要修改平面和直线，只需在列表中放入新的数值即可。例如，元素 `[5]` 是直线的终点。要将其沿 +y 方向降低，请增加 `y[5]`。列表中的数值是相对于旋转中心 `(xc,yc,zc)` 的局部坐标，该旋转中心位于平面的中心。这些值在第 14-16 行中显示。

确定一个平面只需要三个点。这里有一个四角矩形平面。如果你要修改平面的角点坐标，请确保它们位于同一平面内。最简单的方法是，从一个位于坐标平面内或与之平行的平面开始。之后可以将其旋转出该坐标平面。在第 19 行，`y` 列表的前四个元素都是零。这描述了一个平行于 `x,z` 平面、位于 `y=0` 处的平坦平面。此外，如果修改 `x` 或 `z` 列表，请确保平面保持矩形，因为本分析中撞击点的计算是基于此假设的。

旋转函数 `rotx`、`roty` 和 `rotz` 用于绕坐标方向旋转坐标，它们包含在第 28-35 行。这些函数与之前程序中使用的一致，因此未列出。

第 45 行在直线与平面的交点 `(xhg,yhg)` 处绘制一个点。如果该交点位于平面边界内，点的颜色为红色；如果在边界外，则为蓝色。如果从 `[4]` 到 `[5]` 的线段太短，从未到达平面，则颜色变为绿色，并在线段端点 `[5]` 处绘制一个点。如图 5-5 所示。交点坐标的计算由函数 `hitpoint(x,y,z)` 完成，该函数从第 53 行开始。程序遵循上述分析中的公式 5-1 至 5-49，应是不言自明的。

数据输入在第 154-166 行进行。这与代码清单 3-5 类似。输出样本如图 5-3、5-4 和 5-5 所示。参数包含在图注中。

![](img/456962_2_En_5_Fig5_HTML.jpg)

图示展示了一个矩形，其上方有一条带虚线端点的线段。

图 5-5

线段过短的示例，此时在坐标 `[5]` 处出现一个绿点：`x[4]=-40`, `y[4]=-20`, `z[4]=15`, `x[5]=-20`, `y[5]=-10`, `z[5]=0`, `Rx=30°`, `Ry=45°`, `Rz°=20`

![](img/456962_2_En_5_Fig4_HTML.jpg)

图示展示了一个矩形，一条对角线穿过该矩形。矩形外绘制了一个点。

图 5-4

与矩形定义的平面相交的直线。交点位于矩形边界之外：`y[5]=-5`, `Rx=45°`, `Ry=45°`, `Rz°=20`

![](img/456962_2_En_5_Fig3_HTML.jpg)

图示展示了一个矩形，其正面标记了一个点，一条对角线穿过该点。

图 5-3

与矩形定义的平面相交的直线。交点位于平面边界之内：`y[5]=+5`, `Rx=45°`, `Ry=45°`, `Rz°=20`

```
# LRP

```python
import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

# 用起始坐标填充列表
xg = []
yg = []
zg = []

xc = 80  # 中心坐标
yc = 40
zc = 40

x = [-40, -40, 40, 40, -40, 50]  # 系统（平面和直线几何）
y = [0, 0, 0, 0, -20, 3]
z = [-10, 10, 10, -10, 15, -10]

for i in range(len(x)):
    xg.append(x[i] + xc)
    yg.append(y[i] + yc)
    zg.append(z[i] + zc)

# 定义旋转函数
def rotx(xc, yc, zc, xp, yp, zp, Rx):
    (与之前程序相同)

def roty(xc, yc, zc, xp, yp, zp, Ry):
    (与之前程序相同)

def rotz(xc, yc, zc, xp, yp, zp, Rz):
    (与之前程序相同)

# 绘制平面、直线和交点
def plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor):
    plt.plot([xg[0], xg[1]], [yg[0], yg[1]], color='k')  # 绘制平面
    plt.plot([xg[1], xg[2]], [yg[1], yg[2]], color='k')
    plt.plot([xg[2], xg[3]], [yg[2], yg[3]], color='k')
    plt.plot([xg[3], xg[0]], [yg[3], yg[0]], color='k')
    plt.plot([xg[4], xg[5]], [yg[4], yg[5]], color='b')  # 绘制直线

    if hitcolor == 'g':  # 在[5]处绘制交点
        plt.scatter(xg[5], yg[5], s=20, color=hitcolor)
    else:  # 在 h 处绘制交点
        plt.scatter(xhg, yhg, s=20, color=hitcolor)

    plt.axis([0, 150, 100, 0])  # 重新绘制坐标轴和网格
    plt.axis('on')
    plt.grid(False)
    plt.show()  # 绘制最新旋转结果

# 查找交点坐标和颜色
def hitpoint(x, y, z):
    a = x[5] - x[4]
    b = y[5] - y[4]
    c = z[5] - z[4]
    Q45 = sqrt(a*a + b*b + c*c)  # 点 4 到 5 的距离

    lx = a / Q45  # 点 4 到 5 的单位向量分量
    ly = b / Q45
    lz = c / Q45

    a = x[3] - x[0]
    b = y[3] - y[0]
    c = z[3] - z[0]
    Q03 = sqrt(a*a + b*b + c*c)  # 0 到 3 的距离

    ux = a / Q03  # 0 到 3 的单位向量
    uy = b / Q03
    uz = c / Q03

    a = x[1] - x[0]
    b = y[1] - y[0]
    c = z[1] - z[0]
    Q01 = sqrt(a*a + b*b + c*c)  # 0 到 1 的距离

    vx = a / Q01  # 0 到 1 的单位向量
    vy = b / Q01
    vz = c / Q01

    nx = uy*vz - uz*vy  # 法向单位向量
    ny = uz*vx - ux*vz
    nz = ux*vy - uy*vx

    vx1b = x[4] - x[0]  # 0 到 4 的向量分量
    vy1b = y[4] - y[0]
    vz1b = z[4] - z[0]

    Qn = (vx1b*nx + vy1b*ny + vz1b*nz)  # 点 4 到平面的垂直距离

    cosp = lx*nx + ly*ny + lz*nz  # 角 p 的余弦值
    Qh = abs(Qn / cosp)  # 点 4 到交点的距离

    xh = x[4] + Qh*lx  # 交点坐标
    yh = y[4] + Qh*ly
    zh = z[4] + Qh*lz

    xhg = xh + xc  # 全局交点坐标
    yhg = yh + yc
    zhg = zh + zc

    # 边界检查
    a = xh - x[0]  # 向量 V0h 的分量
    b = yh - y[0]
    c = zh - z[0]

    up = a*ux + b*uy + c*uz  # 点积
    vp = a*vx + b*vy + c*vz

    hitcolor = 'r'  # 如果在边界内，绘制红色交点
    if up < 0 or up > Q03:
        hitcolor = 'b'

    if vp < 0 or vp > Q01:
        hitcolor = 'b'

    a = x[5] - x[4]
    b = y[5] - y[4]
    c = z[5] - z[4]
    Q45 = sqrt(a*a + b*b + c*c)

    if Q45 < Qh:
        hitcolor = 'g'

    return xh, yh, xhg, yhg, hitcolor

# 转换坐标并绘制
def plotx(xc, yc, zc, Rx):  # 转换并绘制 Rx 系统
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotx(xc, yc, zc, x[i], y[i], z[i], Rx)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)  # 返回 xh, yh, xhg, yhg

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)  # 绘制

def ploty(xc, yc, zc, Ry):  # 转换并绘制 Ry 系统
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = roty(xc, yc, zc, x[i], y[i], z[i], Ry)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

def plotz(xc, yc, zc, Rz):  # 转换并绘制 Rz 系统
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotz(xc, yc, zc, x[i], y[i], z[i], Rz)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

# 输入数据并绘制系统
while True:
    axis = input('x, y or z?: ')  # 输入旋转轴（小写）
    if axis == 'x':  # 如果是 x 轴
        Rx = radians(float(input('Rx Degrees?: ')))  # 输入角度（度）
        plotx(xc, yc, zc, Rx)  # 调用函数 plotx
    if axis == 'y':
        Ry = radians(float(input('Ry Degrees?: ')))  # 输入角度（度）
        ploty(xc, yc, zc, Ry)
    if axis == 'z':
        Rz = radians(float(input('Rz Degrees?: ')))  # 输入角度（度）
        plotz(xc, yc, zc, Rz)
    if axis == "":
        break  # 退出程序
```

代码清单 5-1
程序 LRP
```

## 直线与三角形平面的相交

几乎任何平面都可以由一系列三角形平面构成，而曲面也可以通过三角形平面来近似（想想测地穹顶），因此我们对三角形平面很感兴趣。

图 5-6 展示了直线与三角形平面相交的几何图形。清单 5-3 中使用的算法与清单 5-1 中的算法基本相同。一个区别是，由于三角形少了一个角，列表的长度自然更短。另一个区别是，判断交点是否位于三角形内部或外部的检查方法不同。

![](img/456962_2_En_5_Fig6_HTML.jpg)

一个三角形的示意图，顶点标记为 0、1 和 2。一条对角线穿过交点与三角形平面相交，形成一个角度 p。

图 5-6

直线与三角形平面相交的几何图形

在继续介绍清单 5-3 之前，你将开发一种简单的方法来判断交点是在三角形内部还是外部。图 5-7 展示了用于越界计算的几何图形。清单 5-2 生成的输出如图 5-8 所示，修改定义点 3 坐标的列表后，输出如图 5-9 所示。在图 5-8 中，交点在边界外；在图 5-9 中，交点在三角形内部。

图 5-7 展示了三个三角形。黑色的那个由点 0、1 和 2 定义，是基础三角形，也就是你关心的那个。它的面积为 A。由点 0、1 和 3（交点）定义的三角形面积为 A1。第三个三角形位于点 0、3 和 2 之间，面积为 A2。很容易看出，如果 A1+A2>A，则交点在边界外；如果 A1+A2<A，则交点在边界内。如果你能计算出这三个三角形的面积，就能轻松判断交点是在基础三角形内部还是外部。为此，你需要依赖一个简单的三角形面积计算公式：

![$$ s=\left(a+b+c\right)/2 $$](img/456962_2_En_5_Chapter_TeX_Equ54.png)

(5-54)

![$$ A=\sqrt{s\left(s-a\right)\left(s-b\right)\left(s-c\right)} $$](img/456962_2_En_5_Chapter_TeX_Equ55.png)

(5-55)

其中 a、b、c 是三角形三条边的长度，A 是其面积。这就是著名的海伦公式，以亚历山大的海伦（约公元 10 年 - 公元 70 年的希腊工程师和数学家）命名。

这个关系式在清单 5-2 以及后面的清单 5-3 中得到了应用。在清单 5-2 中，程序的大部分工作涉及计算图 5-7 中所示线段的长度。然后使用海伦公式计算三个面积：A、A1 和 A2。判断交点是在基础三角形内部还是外部的决策在清单 5-2 的第 114-117 行中做出。它生成了图 5-8。程序 THT2（未显示）与 THT1（清单 5-2）相同，但调整了列表，使交点位于三角形内部。它生成了图 5-9。调整后的列表为：

```
x=[40,30,80,55]
y=[60,10,60,45]
z=[0,0,0,0]
```

![](img/456962_2_En_5_Fig9_HTML.jpg)

一个图形显示了一个钝角三角形，其顶点为 1、0 和 2，点 3 标记在三角形内部。三角形标记为 A = 1000，A1 = 450，A2 = 300，A1 + A2 = 750。

图 5-9

边界内，由修改后的清单 5-2 产生的交点

![](img/456962_2_En_5_Fig8_HTML.jpg)

一个图形显示了一个钝角三角形，其顶点为 1、0 和 2，点 3 标记在三角形外部。三角形标记为 A = 1000，A1 = 975，A2 = 400，A1 + A2 = 1375。

图 5-8

边界外，由清单 5-2 产生的无交点

![](img/456962_2_En_5_Fig7_HTML.jpg)

一个图形显示了一个钝角三角形，其顶点为 1、0 和 2，点 3 标记在三角形外部。连接顶点到点 3 的线段标记为 Q03、Q13 和 Q23。边标记为 Q01、Q02 和 Q12。

图 5-7

越界测试模型

从这些列表中可以看出，交点已被移动到 (55,45,0)。

```
清单 5-2
程序 THT1
```

清单 5-3 绘制了直线与三角形的交点。该清单与清单 5-1 类似，不同之处在于它使用了上文开发的内外测试方法。输出示例如图 5-10、5-11 和 5-12 所示。一个值得注意的区别在于单位向量 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq8.png) 的计算，该向量垂直于三角形所在平面。在清单 5-1 中，这是通过计算 **û** 与 **v** 的叉积得到的。由于 **û** 与 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq9.png) 之间的夹角为 90^(*°*)，因此得到的单位向量垂直于两者，即垂直于平面，且模长为 1。这是因为 ![$$ \left|\hat{\boldsymbol{u}}\times \hat{\boldsymbol{v}}\right|=\left|\hat{\boldsymbol{u}}\right|\left|\hat{\boldsymbol{v}}\right|\mathit{\sin}\left(\alpha \right) $$](img/456962_2_En_5_Chapter_TeX_IEq10.png)，其中 *α* 是 **û** 与 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq11.png) 之间的夹角。当 *α* 等于 90^(*°*) 时，![$$ \left|\hat{\boldsymbol{u}}\times \hat{\boldsymbol{v}}\right|=(1)(1)(1)=1 $$](img/456962_2_En_5_Chapter_TeX_IEq12.png)。

![](img/456962_2_En_5_Fig12_HTML.jpg)

一幅图显示了一条从坐标 (50, 40) 到 (100, 40) 的水平线，线上有一个点位于 (80, 40)。线上方有一条从 (40, 20) 到 (50, 38) 的对角线。数值为估算值。

图 5-12

直线过短，未命中。`x[3]=-40`, `x[4]=-10`, `y[3]=-20`, `y[4]=-5`, `z[3]=15`, `z[4]=0`, `Rx=0`, `Ry=0`, `Rz=0`（由清单 5-3 生成）

![](img/456962_2_En_5_Fig11_HTML.jpg)

一幅图显示了一个三角形，上面有两个点，一个在三角形边上，另一个在三角形外部。一条水平线穿过三角形并与该点相交。

图 5-11

越界命中。`x[3]=-60`, `x[4]=40`, `y[3]=-20`, `y[4]=5`, `z[3]=15`, `z[4]=0`, `Rx=-90`, `Ry=45`, `Rz=20`（由清单 5-3 生成）

![](img/456962_2_En_5_Fig10_HTML.jpg)

一幅图显示了一个三角形，两条边上各有一个点，一条水平对角线穿过其中一个点。

图 5-10

界内命中。`x[3]=-60`, `x[4]=70`, `y[3]=-20`, `y[4]=20`, `z[3]=15`, `z[4]=0`, `Rx=-90`, `Ry=45`, `Rz=20`（由清单 5-3 生成）

然而，对于一般的`非直角三角形`，夹角并非 90^(*°*)，因此叉积得到的向量虽然垂直于平面，但其模长不为 1；换句话说，它不是一个`单位`向量。第 88 行到第 91 行之间的算法通过归一化 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq13.png) 的分量来进行修正。具体做法是将每个分量除以 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq14.png) 的模长。在第 88 行中，`magn` 是向量分量归一化`之前` ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq15.png) 的模长。根据夹角 *α* 的不同，其值介于 0 到 1 之间。将 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq16.png) 的每个分量除以 `magn`，即可使 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq17.png) 成为单位向量。

# LTP

```python
"""
LTP
"""

import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

#——————————————用起始坐标填充列表
xg = []
yg = []
zg = []

xc = 80  #————————中心坐标
yc = 40
zc = 40

x = [-10, -30, 20, -40, -10]
y = [0, 0, 0, -20, -5]
z = [0, 30, 0, 15, 0]

for i in range(len(x)):
    xg.append(x[i] + xc)
    yg.append(y[i] + yc)
    zg.append(z[i] + zc)

#—————————————————–定义旋转函数
def rotx(xc, yc, zc, xp, yp, zp, Rx):
    (与先前程序相同)

def roty(xc, yc, zc, xp, yp, zp, Ry):
    (与先前程序相同)

def rotz(xc, yc, zc, xp, yp, zp, Rz):
    (与先前程序相同)

#———————————————-定义系统绘图函数
def plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor):
    plt.plot([xg[0], xg[1]], [yg[0], yg[1]], color='k')  #—————绘制平面
    plt.plot([xg[1], xg[2]], [yg[1], yg[2]], color='k')
    plt.plot([xg[2], xg[0]], [yg[2], yg[0]], color='k')
    plt.plot([xg[3], xg[4]], [yg[3], yg[4]], color='g')  #———绘制线段
    plt.scatter(xc, yc, s=10, color='k')  #———绘制旋转中心

    if hitcolor == 'g':
        plt.scatter(xg[4], yg[4], s=20, color=hitcolor)
    else:
        plt.scatter(xhg, yhg, s=20, color=hitcolor)  #——————绘制命中点

    plt.axis([0, 150, 100, 0])  #———重新绘制坐标轴和网格
    plt.axis('on')
    plt.grid(True)
    plt.show()  #———绘制最新旋转结果

#————————————-计算命中点坐标和颜色
def hitpoint(x, y, z):
    a = x[4] - x[3]
    b = y[4] - y[3]
    c = z[4] - z[3]
    Q34 = sqrt(a*a + b*b + c*c)  #———点 3 到点 4 的距离

    lx = a / Q34  #———点 3 到点 4 的单位向量分量
    ly = b / Q34
    lz = c / Q34

    a = x[2] - x[0]
    b = y[2] - y[0]
    c = z[2] - z[0]
    Q02 = sqrt(a*a + b*b + c*c)  #———点 0 到点 2 的距离

    ux = a / Q02  #———点 0 到点 2 的单位向量
    uy = b / Q02
    uz = c / Q02

    a = x[1] - x[0]
    b = y[1] - y[0]
    c = z[1] - z[0]
    Q01 = sqrt(a*a + b*b + c*c)  #———点 0 到点 1 的距离

    vx = a / Q01  #———点 0 到点 1 的单位向量
    vy = b / Q01
    vz = c / Q01

    nx = uy*vz - uz*vy  #———法向单位向量
    ny = uz*vx - ux*vz
    nz = ux*vy - uy*vx
    #——————————–修正单位向量 ^n 的模长
    magn = sqrt(nx*nx + ny*ny + nz*nz)
    nx = nx / magn
    ny = ny / magn
    nz = nz / magn
    #——————————————————————
    a = x[3] - x[0]  #———点 0 到点 3 的向量分量
    b = y[3] - y[0]
    c = z[3] - z[0]

    Qn = (a*nx + b*ny + c*nz)  #———点 3 到平面的垂直距离

    cosp = lx*nx + ly*ny + lz*nz  #———角 p 的余弦值
    Qh = abs(Qn / cosp)  #———点 4 到命中点的距离

    xh = x[3] + Qh*lx  #———命中点坐标
    yh = y[3] + Qh*ly
    zh = z[3] + Qh*lz

    xhg = xh + xc  #———全局命中点坐标
    yhg = yh + yc
    zhg = zh + zc

    #————————————————————越界检查
    a = x[1] - x[2]
    b = y[1] - y[2]
    c = z[1] - z[2]
    Q12 = sqrt(a*a + b*b + c*c)

    a = x[1] - xh
    b = y[1] - yh
    c = z[1] - zh
    Q1h = sqrt(a*a + b*b + c*c)

    a = x[2] - xh
    b = y[2] - yh
    c = z[2] - zh
    Q2h = sqrt(a*a + b*b + c*c)

    a = x[0] - xh
    b = y[0] - yh
    c = z[0] - zh
    Q0h = sqrt(a*a + b*b + c*c)

    s = (Q01 + Q12 + Q02) / 2  #—面积 A
    A = sqrt(s * (s - Q01) * (s - Q12) * (s - Q02))

    s1 = (Q01 + Q0h + Q1h) / 2  #———面积 A1
    A1 = sqrt(s1 * (s1 - Q01) * (s1 - Q0h) * (s1 - Q1h))

    s2 = (Q02 + Q2h + Q0h) / 2  #—面积 A2
    A2 = sqrt(s2 * (s2 - Q02) * (s2 - Q2h) * (s2 - Q0h))

    hitcolor = 'r'  #———若在边界内，绘制红色命中点

    if A1 + A2 > A:  #———若越界，绘制蓝色命中点
        hitcolor = 'b'

    a = x[4] - x[3]
    b = y[4] - y[3]
    c = z[4] - z[3]
    Q34 = sqrt(a*a + b*b + c*c)

    if Q34 < Qh:  #———若线段过短，在线段末端绘制绿色点
        hitcolor = 'g'

    return xh, yh, xhg, yhg, hitcolor

#————————————————变换坐标并绘图
def plotx(xc, yc, zc, Rx):  #———变换并绘制 Rx 系统
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotx(xc, yc, zc, x[i], y[i], z[i], Rx)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)  #———返回 xh, yh, xhg, yhg

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)  #———绘制平面、线段、命中点

def ploty(xc, yc, zc, Ry):  #———变换并绘制 Ry 系统
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = roty(xc, yc, zc, x[i], y[i], z[i], Ry)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

def plotz(xc, yc, zc, Rz):  #———变换并绘制 Rz 系统
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotz(xc, yc, zc, x[i], y[i], z[i], Rz)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

#——————————————————输入数据并绘制系统
while True:
    axis = input('x, y or z?: ')  #———输入旋转轴（小写字母）
    if axis == 'x':  #—若为 x 轴
        Rx = radians(float(input('Rx Degrees?: ')))  #———输入旋转角度（度）
        plotx(xc, yc, zc, Rx)  #–调用函数 plotx
    if axis == 'y':
        Ry = radians(float(input('Ry Degrees?: ')))  #———输入旋转角度（度）
        ploty(xc, yc, zc, Ry)
    if axis == 'z':
        Rz = radians(float(input('Rz Degrees?: ')))  #———输入旋转角度（度）
        plotz(xc, yc, zc, Rz)
    if axis == "":
        break  #———退出程序
```

清单 5-3
程序 LTP

## 线段与圆相交

判断线段与圆所在平面的交点是否位于圆内是简单的。如图 5-13 所示，如果从圆心到命中点的距离大于圆的半径，则命中点在圆外：

![](img/456962_2_En_5_Fig13_HTML.jpg)

一张图显示了一个位于中心的圆，命中点标记在其右侧的(110, 40)处。圆心标记在(70, 40)处。箭头 r h 连接圆心和命中点，圆的半径标记为 r。

图 5-13

圆的越界检测模型

`if rh > r      未命中`

我不打算为此单独编写一个程序。你应该能够通过修改清单 5-1 或清单 5-3 自行完成。只需用定义圆周长度的点和线段坐标填充`x[ ]`、`y[ ]`和`z[ ]`列表，并修改`plotsystem`和`hitpoint`函数即可。

## 直线与圆形扇区相交

在本节中，你将开发一个程序，用于判断一条与圆形扇区平面相交的直线的交点位于扇区内部还是外部。图 5-14 展示了该扇区。其圆心位于点 0，半径为 r。交点为点 3。rh 是从点 0 到交点的距离。你的目标是判断该交点位于扇区内部还是外部。（我们不会在此开发完整的三维程序；你只需了解内部/外部算法的运作方式。）该算法可以轻松集成到前述任何程序中，例如代码清单 5-3。

![](img/456962_2_En_5_Fig14_HTML.jpg)

一张图表显示了一条从 (40, 60) 到 (80, 60) 的水平线，标记为 0 和 2。从点 0 出发有一条斜线，从 (40, 60) 延伸到 (60, 23)，末端标记为 1。点 1 和点 2 通过一条弧线连接，在形成的三角形内部，标记了点 3，并与点 0 相连。

**图 5-14**

用于判断直线与圆形扇区相交点是否在边界内的模型。3 = 交点

在点 0 处有五个单位向量：**û** 从点 0 指向点 2；![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq18.png) 从点 0 指向点 1；**ĥ** 从点 0 指向交点 3。![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq19.png) 是垂直于扇区平面的单位向量。由于它垂直于平面向上，因此未在图中显示。![$$ \hat{\mathbf{u}}\times \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq20.png) 是 **û** 与 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq21.png) 叉积的结果；![$$ \hat{\mathbf{n}}\times \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq22.png) 是 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq23.png) 与 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq24.png) 叉积的结果。

你的策略是首先判断 `Rh > r` 是否成立，如果成立，则交点在径向方向上位于扇区外部。然后，回顾两个向量的点积给出了一个向量在另一个向量上的投影，你计算 **ĥ** 与 ![$$ \hat{\mathbf{u}}\times \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq25.png) 的点积。这给出了 **û** 在 **û** × **n̂** 上的投影。如果结果为正，则它们指向相同方向；如果为负，则指向相反方向。如果结果为正，则交点在 0-2 侧位于扇区外部。然后，在扇区的另一侧，你计算 **ĥ** 与 ![$$ \hat{\mathbf{n}}\times \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq26.png) 的点积。如果结果为正，则交点在 0-1 侧超出边界。

在代码清单 5-4 中，局部坐标（相对于点 0）在第 14-16 行的列表中定义。列表中的最后一个元素定义了交点（点 3）的坐标。第 18-20 行中的 `xc`、`yc` 和 `zc` 是点 0 的全局坐标。命中测试算法从第 23 行开始。基于前面的讨论，大部分代码应该是不言自明的。请注意第 52-58 行。这里通过计算 **û** 与 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq28.png) 的叉积来评估法向量 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq27.png)。如前所述，只有当 **û** 和 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq29.png) 相互垂直时，这才会产生一个单位向量（模长为 1）。由于在一般扇区中，它们之间的夹角不一定是 90 度，因此必须对该向量进行归一化。这发生在第 55-58 行。![$$ \hat{\mathbf{u}}\times \hat{\mathbf{n}} $$](img/456962_2_En_5_Chapter_TeX_IEq30.png) 与 **ĥ** 的点积在第 64 行计算，![$$ \hat{\mathbf{n}}\times \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq31.png) 与 **ĥ** 的点积在第 70 行计算。第 72 行假设命中颜色为红色，这意味着命中点在扇区内部。如果 A 为正，则交点位于扇区外部，此时命中颜色在第 74 行更改为蓝色。第 76 和 77 行对扇区的另一侧执行相同的测试。第 79 和 80 行检查交点是否在径向方向上位于扇区外部。图 5-15 和 5-16 展示了两个示例运行结果。你可以通过更改第 14-15 行列表中点 3 的坐标来自由移动交点。你只需更改交点的 x 和 y 坐标，因为假定它（以及扇区）位于 z=0 平面内。

![](img/456962_2_En_5_Fig16_HTML.jpg)

一张图表显示了一个顶点为 0、1 和 2 的三角形，以及一个标记在三角形外部的点，大约位于 (43, 38)。

**图 5-16**

由代码清单 5-4 生成的边界内/外测试结果：红色=内，蓝色=外

![](img/456962_2_En_5_Fig15_HTML.jpg)

一张图表显示了一个顶点为 0、1 和 2 的三角形，以及一个标记在三角形内部的点，位于 (60, 40)。

**图 5-15**

由代码清单 5-4 生成的边界内/外测试结果：红色=内，蓝色=外


# LCSTEST

```python
import matplotlib.pyplot as plt
import numpy as np
from math import sin, cos, radians, degrees, sqrt, acos

plt.axis([0, 150, 100, 0])
plt.axis('on')
plt.grid(True)

x = [0, 20, 40, 5]
y = [0, -35, 0, -25]
z = [0, 0, 0, 0]

xc = 40
yc = 60
zc = 0

#——————————————hit test
a = x[3] - x[0]
b = y[3] - y[0]
c = z[3] - z[0]
rh = sqrt(a*a + b*b + c*c)

a = x[3] - x[0]
b = y[3] - y[0]
c = z[3] - z[0]
Q0h = sqrt(a*a + b*b + c*c)
hx = a / Q0h  #———unit vector 0 to hit point
hy = b / Q0h
hz = c / Q0h

a = x[2] - x[0]
b = y[2] - y[0]
c = z[2] - z[0]
Q02 = sqrt(a*a + b*b + c*c)
ux = a / Q02  #———unit vector 0 to 3
uy = b / Q02
uz = c / Q02

a = x[1] - x[0]
b = y[1] - y[0]
c = z[1] - z[0]
Q01 = sqrt(a*a + b*b + c*c)
vx = a / Q01  #———unit vector 0 to 1
vy = b / Q01
vz = c / Q01

a = uy*vz - uz*vy  #———vector u xv normal to plane
b = uz*vx - ux*vz
c = ux*vy - uy*vx
Quxv = sqrt(a*a*b*b + c*c)  #———normalize u xv
nx = a / Quxv
ny = b / Quxv
nz = c / Quxv

uxnx = uy*nz - uz*ny  #———unit vector u xv
uxny = uz*nx - ux*nz
uxnz = ux*ny - uy*nx

A = uxnx*hx + uxny*hy + uxnz*hz  #———dot product u xv with h

nxvx = ny*vz - nz*vy  #———unit vector u xv
nxvy = nz*vx - nx*vz
nxvz = nx*vy - ny*vx

B = nxvx*hx + nxvy*hy + nxvz*hz  #———dot product u xv with h

hitcolor = 'r'
if A > 0:  #—out
    hitcolor = 'b'

if B > 0:  #—out
    hitcolor = 'b'

if rh > r:  #—out
    hitcolor = 'b'

plt.scatter(x[3] + xc, y[3] + yc, s=20, color=hitcolor)

#————————————-plot   arc
r = 40
phi1 = 0
phi2 = -radians(60)
dphi = (phi2 - phi1) / 180
xlast = xc + r
ylast = yc + 0
for phi in np.arange(phi1, phi2, dphi):
    x = xc + r*cos(phi)
    y = yc + r*sin(phi)
    plt.plot([xlast, x], [ylast, y], color='k')
    xlast = x
    ylast = y

#————————————-labels
print('rh=', rh)
print('r=', r)
plt.arrow(xc, yc, 40, 0)
plt.arrow(xc, yc, 20, -35, linewidth=.5, color='k')
plt.text(33, 61, '0')
plt.text(52, 27, '1')
plt.text(82, 65, '2')

plt.show()
```

代码清单 5-4

程序 `LCSTEST`


## 直线与球体相交

图 5-17 展示了直线与球体相交的情况，该图由代码清单 5-5 生成。入点和出点以红色显示。图 5-18 展示了代码清单 5-5 所使用的模型。直线从 B 点开始，到 E 点结束。

![](img/456962_2_En_5_Fig18_HTML.jpg)

一个三维球体，有一条对角线穿过其中心，并标有其他若干带点的线条。

图 5-18
直线与球体相交的模型

![](img/456962_2_En_5_Fig17_HTML.jpg)

一个三维球体，有一条对角线穿过其中。

图 5-17
由代码清单 5-5 生成的直线与球体相交图

为了找到入点，你从 B 点开始，沿着直线向 E 点逐步移动一个点 `p`。在每一步，你都要计算 `Qpc`，即 `p` 点与 `c` 点之间的距离。如果该距离小于或等于球体半径 `rs`，则表示已与球体接触，并绘制一个红点。你继续沿着球体内部的直线移动 `p` 点，但不绘制任何内容（你可以绘制一条虚线），同时持续计算 `Qpc`，直到 `Qpc` 变得大于或等于 `rs`。此时，`p` 点离开球体，并绘制另一个红点。`p` 点继续沿着直线向 E 点移动，沿途绘制黑点。与使用点来绘制直线不同，你也可以像之前的程序那样使用短线段。

为了沿直线移动 `p` 点，你需要使用参数 `t`，它表示从 B 点到 `p` 点的距离。要获取 `p` 点的坐标，你需要构造一个指向直线方向的单位向量 `û`。

![$$ a= xe- xb $$](img/456962_2_En_5_Chapter_TeX_Equ56.png)

(5-56)

![$$ b= ye- yb $$](img/456962_2_En_5_Chapter_TeX_Equ57.png)

(5-57)

![$$ c= ze- zb $$](img/456962_2_En_5_Chapter_TeX_Equ58.png)

(5-58)

![$$ Qbe=\sqrt{a²+{b}²+{c}²} $$](img/456962_2_En_5_Chapter_TeX_Equ59.png)

(5-59)

![$$ ux=a/ Qbe $$](img/456962_2_En_5_Chapter_TeX_Equ60.png)

(5-60)

![$$ uy=b/ Qbe $$](img/456962_2_En_5_Chapter_TeX_Equ61.png)

(5-61)

![$$ uz=c/ Qbe $$](img/456962_2_En_5_Chapter_TeX_Equ62.png)

(5-62)

其中 `Qbe` 是沿直线从 B 点到 E 点的距离，`ux`、`uy` 和 `uz` 是 `û` 的分量。因此，`p` 点的坐标为：

![$$ xp= xb+ uxt $$](img/456962_2_En_5_Chapter_TeX_Equ63.png)

(5-63)

![$$ yp= yb+ uyt $$](img/456962_2_En_5_Chapter_TeX_Equ64.png)

(5-64)

![$$ zp= zb+ uzt $$](img/456962_2_En_5_Chapter_TeX_Equ65.png)

(5-65)

`Qpc` 很容易确定：

![$$ a= xc- xp $$](img/456962_2_En_5_Chapter_TeX_Equ66.png)

(5-66)

![$$ b= yc- yp $$](img/456962_2_En_5_Chapter_TeX_Equ67.png)

(5-67)

![$$ c= zc- zp $$](img/456962_2_En_5_Chapter_TeX_Equ68.png)

(5-68)

![$$ Qpc=\sqrt{a²+{b}²+{c}²} $$](img/456962_2_En_5_Chapter_TeX_Equ69.png)

(5-69)

在代码清单 5-5 中，球心坐标在第 18-20 行设置。球体由经线（垂直线）和纬线（水平线）构成。第 10-16 行的列表包含经线的局部坐标和全局坐标。这些列表的初始填充在第 25-38 行进行，该过程在 `z=0` 平面创建了一个半圆。如图 5-19 所示，点 `p` 位于圆周上，其坐标为 `xp`、`yp`、`zp`，其中：

![$$ xp= rscos\left(\phi \right) $$](img/456962_2_En_5_Chapter_TeX_Equ70.png)

(5-70)

![$$ yp= rssin\left(\phi \right) $$](img/456962_2_En_5_Chapter_TeX_Equ71.png)

(5-71)

![$$ zp=0 $$](img/456962_2_En_5_Chapter_TeX_Equ72.png)

(5-72)

这些坐标在第 30-32 行设置。`ϕ` 是绕 z 方向的角度，其范围从 -90^(*°*) 到 +90^(*°*)。不需要经线的后半部分，因此不进行绘制。这个半圆将绕 y 方向旋转，以创建椭圆形的经线。它们之间的间隔为 10^(*°*)，如第 74 行所设。由于仅绕 y 方向旋转，程序中只包含旋转函数 `roty`：此模型中不需要 `rotx` 和 `rotz`。经线的绘制在第 72-77 行进行。

纬线在第 80-97 行绘制。图 5-21 展示了球体在 x,y 平面上的正视图。每条纬线本质上是一个半径为 `rl` 的圆，其中：

![$$ xl= rscos\left(\phi \right) $$](img/456962_2_En_5_Chapter_TeX_Equ73.png)

(5-73)

该值在程序的第 89 行计算。从正面看，由于在此程序中未旋转球体，纬线显示为一条直线。

从第 88 行开始的 `ϕ` 循环以 10^(*°*) 为增量，将 `ϕ` 从 -90^(*°*) 遍历到 +90^(*°*)。每增加一个增量，就绘制一条新的纬线。其半径由上述公式 5-73 给出。从第 92 行开始的 `α` 循环以 10^(*°*) 为增量，从 `α`=0^(*°*) 到 180^(*°*) 扫过圆形纬线的前部。这一点在图 5-22 中进行了说明，该图展示了在 x,z 平面上的俯视图。

![](img/456962_2_En_5_Fig22_HTML.jpg)

一个垂直轴和水平轴在中心 c 点相交的示意图。水平轴下方绘制了一个半圆，其上有一条纬线。纬线上有一个点 p，一条对角线穿过该点，与 x 轴形成角度 alpha，并标记了两个箭头 r s cos phi 和 r s。

图 5-22
球体纬线，x,z 视图

![](img/456962_2_En_5_Fig21_HTML.jpg)

一个垂直轴和水平轴在中心 c 点相交的示意图。中心有一个圆，其上有一条纬线和点 p。从中心出发的一条对角线穿过纬线，与 X 轴形成角度 phi。

图 5-21
球体纬线，x,y 视图

![](img/456962_2_En_5_Fig20_HTML.jpg)

一个垂直轴和水平轴在中心 c 点相交的示意图。垂直轴右侧的第一和第四象限绘制了一个半圆。

图 5-20
经线绕 Ry=60° 旋转后的 x,y 视图

![](img/456962_2_En_5_Fig19_HTML.jpg)

一个垂直轴和水平轴在中心 c 点相交的示意图。垂直轴右侧的第一和第四象限绘制了一个半圆，标记为经线，ry=0。从中心出发的一条对角线穿过半圆上的点 p，与 x 轴形成角度 phi。

图 5-19
球体经线在起始位置 Ry=0 时的 x,y 视图。绕 y 方向以 10° 增量旋转将生成经线

```python
"""

LS

"""

import numpy as np

import matplotlib.pyplot as plt

from math import sin, cos, radians, sqrt

#—————————————————————————列表

x=[ ]

y=[ ]

z=[ ]

xg=[ ]

yg=[ ]

zg=[ ]

xc=80 #——球心

yc=50

zc=0

rs=40 #———球体半径

#————————————————————填充经线列表

phi1=radians(-90)

phi2=radians(90)

dphi=radians(10)

for phi in np.arange(phi1,phi2,dphi):

    xp=rs*cos(phi)

    yp=rs*sin(phi)

    zp=0

    x.append(xp)

    y.append(yp)

    z.append(zp)

    xg.append(xp)

    yg.append(yp)

    zg.append(zp)
```

## 平面与球体相交

在本节中，你将学习绘制一个与球体相交的矩形平面的技术。图 5-23 展示了代码清单 5-6 的输出结果；图 5-24 展示了该代码清单所使用的模型。

这里的策略是将上一节开发的直线与球体相交算法作为基本元素。通过将平面表示为一系列平行直线，你可以轻松找到平面与球体的交线。图 5-23 显示了角点 1 处的单位向量 **û**。与之前一样，该向量从第一条线的起点指向终点。角点 1 处还有单位向量 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq32.png)，它指向角点 3。通过沿从 1 到 3 的直线以小步长前进，你可以构建出与第一条线（从 1 到 2）平行的直线。沿着这些直线中的每一条，以 `t` 的小增量前进，你可以找到平面上各点的坐标。为了沿 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq33.png) 方向前进，引入参数 `s`，它表示从角点 1 到新直线起点的距离。要获得该直线终点的坐标，你从点 2 开始，使用 **v** 和 `s` 执行相同的操作，如下所示：

![$$ xe=x2+ vx\cdotp s $$](img/456962_2_En_5_Chapter_TeX_Equ74.png)

(5-74)

![$$ ye= yr+ vy\cdotp s $$](img/456962_2_En_5_Chapter_TeX_Equ75.png)

(5-75)

![$$ ze=z2+ vz\cdotp s $$](img/456962_2_En_5_Chapter_TeX_Equ76.png)

(5-76)

其中，`xe`、`ye` 和 `ze` 是直线终点的坐标；`x2`、`y2` 和 `z2` 是点 2 的坐标；`vx`、`vy` 和 `vz` 是单位向量 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq34.png) 的分量。

使用参数 `t` 和 `s` 在平面上向下和横向递增，可以让你扫过整个平面表面。在每个点 `p` 处，计算从 `p` 到球心的距离。如果该距离小于或等于球体半径，则判定为命中。

我不会列出生成图 5-23 的完整程序，因为它与代码清单 5-5 大部分相似，只是增加了一个沿 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq35.png) 方向扫描的 `s` 循环。程序的控制从第 27 行开始。第 27-37 行定义了平面角点 1、2 和 3 的坐标。单位向量 **û** 和 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq36.png) 在第 39-53 行中建立。第 55 和 56 行设置了 `dt` 和 `ds` 的扫描增量。第 57-64 行的循环沿 ![$$ \hat{\mathbf{v}} $$](img/456962_2_En_5_Chapter_TeX_IEq37.png) 方向扫描，建立每条直线的起点和终点坐标。从第 1 行开始的函数 `plane()` 用于判断每条直线与球体是否命中。对于每个 `s`，从第 3 行开始的循环沿 **û** 方向向下推进直线，计算直线上每个点 `p` 的坐标 `xp`、`yp`、`zp`。第 10 行计算 `p` 到球心的距离。第 11 行表示，如果距离大于球体半径，则绘制一个黑点。如果距离小于或等于半径，第 18 行则绘制一个无色点。直到第 24 行的其余逻辑用于判断直线是否已从球体中穿出，如果穿出，则恢复绘制黑点。结果如图 5-23 所示。

![](img/456962_2_En_5_Fig24_HTML.jpg)

一个球体与一个对角平面相交的三维模型。在相交平面上有几个标记，如 `Qpc`、`rs` 等。

图 5-24

代码清单 5-6 的模型

![](img/456962_2_En_5_Fig23_HTML.jpg)

一个球体与一个对角平面相交的三维模型。

图 5-23

由代码清单 5-6 生成的平面与球体相交

```
#==============================================定义旋转函数

def roty(xc, yc, zc, xp, yp, zp, Ry):
    a = [xp, yp, zp]
    b = [cos(Ry), 0, sin(Ry)]  #———————[cx11,cx12,cx13]
    xpp = np.inner(a, b)
    b = [0, 1, 0]  #—————[cx21,cx22,cx23]
    ypp = np.inner(a, b)  #——————–标量积 a,b
    b = [-sin(Ry), 0, cos(Ry)]  #—————[cx31,cx32,cx33]
    zpp = np.inner(a, b)
    [xg, yg, zg] = [xpp + xc, ypp + yc, zpp + zc]
    return [xg, yg, zg]

#=========================================================

def plotsphere(xg, yg, zg):
    lastxg = xg[0]
    lastyg = yg[0]
    for i in range(len(x)):
        if i < rs:
            plt.scatter(xp + xc, yp + yc, s=5, color='k')
        if Qpc < rs:
            plt.scatter(xp + xc, yp + yc, s=80, color='r')
        tlast = t
        break

for t in np.arange(tlast, Qbe, dt):
    xp = xb + ux * t
    yp = yb + uy * t
    zp = zb + uz * t
    Qpc = sqrt(xp * xp + yp * yp + zp * zp)
    if Qpc >= rs:
        plt.scatter(xp + xc, yp + yc, s=5, color='k')

plt.axis([0, 150, 100, 0])  #–绘制坐标轴和网格
plt.axis('off')
plt.grid(False)

plt.show()
```

代码清单 5-5

程序 LS

```
import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

# (与程序 LS 类似)

#===================================================平面

def plane(xb, yb, zb, xe, ye, ze, Q12, dt):
    hit = 'off'
    for t in np.arange(0, Q12, dt):  #———从 B 到命中点
        xp = xb + ux * t
        yp = yb + uy * t
        zp = zb + uz * t
        xpg = xc + xp
        ypg = yc + yp
        zpg = zc + zp
        Qpc = sqrt(xp * xp + yp * yp + zp * zp)
        if Qpc >= rs:
            plt.scatter(xpg, ypg, s=.5, color='k')
        if Qpc < rs:
            if hit == 'off':
                hit = 'on'
                plt.scatter(xpg, ypg, s=80, color='r')
        if Qpc < rs:
            if hit == 'on':
                hit = 'off'
        if Qpc > rs:
            if hit == 'off':
                plt.scatter(xpg, ypg, s=.5, color='k')

#———————————————————扫描整个平面
x1 = -40
y1 = -30
z1 = -20

x2 = 60
y2 = 25
z2 = -35

x3 = -65
y3 = -20
z3 = -50

a = x2 - x1
b = y2 - y1
c = z2 - z1
Q12 = sqrt(a * a + b * b + c * c)
ux = a / Q12
uy = b / Q12
uz = c / Q12
```


47  `a=x3-x1`

48  `b=y3-y1`

49  `c=z3-z1`

50  `Q13=sqrt(a*a+b*b+c*c)`

51  `vx=a/Q13`

52  `vy=b/Q13`

53  `vz=c/Q13`

55  `dt=.7` #————————————扫描增量

56  `ds=.7`

57  `for s in np.arange(0,Q13,ds):`

58       `sbx=x1+s*vx`

59       `sby=y1+s*vy`

60       `sbz=z1+s*vz`

61       `sex=x2+s*vx`

62       `sey=y2+s*vy`

63       `sez=z2+s*vz`

64       `plane(sbx,sby,sbz,sex,sey,sez,Q12,dt)`

66  `plt.axis([0,150,100,0])` #–重新绘制坐标轴和网格

67  `plt.axis('off')`

68  `plt.grid(False)`

70  `plt.show()` #–绘制最新旋转结果

代码清单 5-6

程序 PS


## 总结

在本章中，你学习了如何预测一条三维直线或平面是否会与一个三维曲面或实体相交。为什么要费心做这个？因为这是移除隐藏线的基础，你将在第 6 章中看到这一点。在绘制曲面 A 时（该曲面可能位于另一个曲面或物体 B 的后面），你可能不希望显示 A 中被遮挡的部分。为了完成这项我称之为隐藏线移除的任务，你需要在每一步用散点或短线段来绘制 A。如果 A 上的某个点被 B 遮挡，你就不绘制它，或者可以用不同颜色的点或虚线来代替。要判断它是否被遮挡，你可以从 A 上的点向观察者（即沿-z 方向）画一条假想线。如果你能确定这条来自 A 的线是否与它前面的曲面或物体 B 相交，那么你就会知道它是否被遮挡。虽然你无法针对所有可能的情况都开发出隐藏线算法（这里我们处理了矩形平面、三角形平面、扇形、圆形和球体），但通过理解这些物体的处理方法，你应该能够发挥一点创造力，为其他曲面和物体开发出自己的隐藏线算法。也许线-三角形平面是最有用的，因为复杂的曲面和物体通常可以用三角形网格来近似。假设你用 n 个三角形平面来近似曲面 B。你需要将 A 中的每个点或线段与 B 中的 n 个三角形逐一进行检测。关于这一点，你将在第 6 章中了解更多。

# 6. 隐藏线移除

前面章节中使用的大多数模型本质上都是由点和线构成的线条图。当在三维空间中观察这些物体时，可以看到背面的线条，仿佛物体是透明的。本章主要讨论如何从物体上移除通常被隐藏的线条，使它们看起来是实心的。

本章将涵盖两种情况。第一种称为*物体内部*隐藏线移除。这指的是从单个物体（例如一个盒子）中移除隐藏线。我们假设大多数物体都是由平面构成的；例如盒子、棱锥体，以及可以用矩形或三角形平面近似的球面。你将使用的技术依赖于判断某个特定平面是朝向观察者（此时可见并被绘制）还是背离观察者（此时不可见且不被绘制）。

另一方面，*物体间*隐藏线移除指的是涉及多个物体的系统，例如两个平面，一个在另一个后面。这里的一般方法是使用上一章中开发的一些光线追踪技术来寻找线与曲面之间的交点。你首先用点或短线段绘制后面的物体。在每个点上，你构建一条指向观察者（位于-z 方向）的线（射线），并检查它是否与前面的物体相交。如果相交，则后面物体上的该点被遮挡，因此不被绘制；或者，如果你想在显示它的同时表明它被遮挡，也可以用不同的颜色绘制。

## 盒子

作为物体内部隐藏线移除的一个例子，让我们从一个简单的盒子开始，如图 6-1 和图 6-2 所示。它们是由代码清单 6-1 绘制的。图 6-3、6-4 和 6-5 展示了程序所使用的模型。

在图 6-3 中，你可以看到盒子有八个角，编号从 0 到 7。在角 0 处，有两个向量：`V01`（从角 0 到角 1）和`V03`（从角 0 到角 3）。首先观察 0、1、2、3 这个面，当盒子旋转时，策略是判断它是朝向位于-z 方向的观察者还是背离观察者。如果它朝向观察者，则绘制该面的边缘。如果它背离观察者，则不绘制。如何判断该面是否朝向观察者呢？叉积（向量积）`V03`×`V01` 给出了一个向量 `N`，该向量垂直于 0、1、2、3 这个面。

![$$ \mathbf{V}\mathbf{03}=V03x\hat{\mathbf{i}}+V03y\hat{\mathbf{j}}+V03z\hat{\mathbf{k}} $$](img/456962_2_En_6_Chapter_TeX_Equ1.png)

(6-1)

![$$ \mathbf{V}\mathbf{01}=V01x\hat{\mathbf{i}}+V01y\hat{\mathbf{j}}+V01z\hat{\mathbf{k}} $$](img/456962_2_En_6_Chapter_TeX_Equ2.png)

(6-2)

![$$ V03x=x\left[3\right]-x\left[0\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ3.png)

(6-3)

![$$ V03y=y\left[3\right]-y\left[0\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ4.png)

(6-4)

![$$ V03z=z\left[3\right]-z\left[0\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ5.png)

(6-5)

![$$ V01x=x\left[1\right]-x\left[0\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ6.png)

(6-6)

![$$ V01y=y\left[1\right]-y\left[0\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ7.png)

(6-7)

![$$ V01z=z\left[1\right]-z\left[0\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ8.png)

(6-8)

![$$ \mathbf{N}=\mathbf{V}\mathbf{03}\times \mathbf{V}\mathbf{01}=\left[\begin{array}{ccc}\hat{\mathbf{i}}&amp; \hat{\mathbf{j}}&amp; \hat{\mathbf{k}}\\ {}V03x&amp; V03y&amp; V03z\\ {}V01x&amp; V01y&amp; V01z\end{array}\right] $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ9.png)

(6-9)

![$$ \mathbf{N}= Nx\hat{\mathbf{i}}+ Ny\hat{\mathbf{j}}+ Nz\hat{\mathbf{k}} $$](img/456962_2_En_6_Chapter_TeX_Equ10.png)

(6-10)

![$$ {\displaystyle \begin{array}{c}\mathsf{N}=\hat{\boldsymbol{i}}\left[V03y\cdotp V01z-V03z\cdotp V01y\right]+\hat{\boldsymbol{j}}\left[V03z\cdotp V01x-V03x\cdotp V01z\right]\\ {}+\hat{\boldsymbol{k}}\underset{Nz}{\underbrace{\left[V03x\cdotp V01y-V03y\cdotp V01x\right]}}\end{array}} $$](images/456962_2_En_6_Chapter/456962_2_En_6_Chapter_TeX_Equ11.png)

(6-11)

你可以通过 `N` 的 z 分量 `Nz` 的值来判断平面是朝向观察者还是背离观察者。图 6-4 和图 6-5 展示了一个平面（蓝色）相对于观察者的位置。这是图 6-3 所示盒子其中一个面的侧视图。观察者位于坐标系的右侧，朝向 +z 方向。参考图 6-4，如果 `N` 的 z 分量，即公式 6-11 中的 `Nz`，小于 0（即指向 -z 方向），则该平面朝向观察者，对观察者可见，并会被绘制出来。如果 `Nz` 为正（即指向 +z 方向），如图 6-5 所示，则该面背离观察者倾斜，此时观察者看不到它，因此不会被绘制。请注意，你可以使用完整的向量 `V` 而非单位向量，因为你只关心 `Nz` 的符号。

其他面呢？4,5,6,7 面与 0,1,2,3 面平行，因此其朝外的法向量与 0,1,2,3 面的法向量方向相反。你需要对其法向量是指向 +z 方向（不绘制）还是 -z 方向（绘制）进行类似的检查。

其余的面以类似方式处理。1,2,6,5 面的法线与 0,3,7,4 面的法线方向相反；3,2,6,7 面的法线与 0,1,5,4 面的法线方向相反。

![](img/456962_2_En_6_Fig5_HTML.jpg)

一张图表，绘制了一条从大约 (60, 45) 到 (100, 35) 的向左倾斜的线，观察者在右侧。垂直轴 Y 和水平轴 Z 从线上的点 (80, 40) 处标出。N 以一个角度向上延伸，而 Nz 从 (80, 40) 向左延伸。Nz 大于零时不绘制。

图 6-5

清单 6-1 使用的盒子隐藏线消除模型

![](img/456962_2_En_6_Fig4_HTML.jpg)

一张图表，绘制了一条从大约 (60, 35) 到 (100, 45) 的向右倾斜的线，观察者在右侧。垂直轴 Y 和水平轴 Z 从线上的点 (80, 40) 处标出。N 以一个角度向上延伸，而 Nz 从 (80, 40) 向右延伸。Nz 小于零时绘制。

图 6-4

清单 6-1 使用的盒子隐藏线消除模型

![](img/456962_2_En_6_Fig3_HTML.jpg)

一个长立方体盒子的示意图，顶点编号为 0 到 7。在顶点 0 处标出了 3 个轴。N 等于 V03 乘以 V01 的轴从顶点 0 垂直向上延伸。V01 轴沿着 0 1 较长的顶边。V03 轴沿着 0 3 较短的顶边。

图 6-3

清单 6-1 使用的盒子隐藏线消除模型。`N` 未按比例绘制

![](img/456962_2_En_6_Fig2_HTML.jpg)

一张图表，显示一个细长倾斜的三维长方体盒子，位于 x 轴 60 到 100 之间，y 轴 30 到 70 之间。盒子的较短面上有一个标记点，大约在 (75, 50) 处，该面朝向前方。

图 6-2

隐藏线消除后的盒子：`Rx=30°`, `Ry=-60°`, `Rz=30°`（由清单 6-1 生成）

![](img/456962_2_En_6_Fig1_HTML.jpg)

一张图表，显示一个细长倾斜的三维长方体盒子，位于 x 轴 60 到 100 之间，y 轴 30 到 70 之间。盒子的较宽面上有一个标记点，大约在 (75, 50) 处，该面朝向前方。

图 6-1

隐藏线消除后的盒子：`Rx=45°`, `Ry=45°`, `Rz=30°`（由清单 6-1 生成）

清单 6-1 生成了图 6-1 和图 6-2。第 9、10 和 11 行的列表定义了未旋转盒子相对于其中心的坐标，该中心在第 124-126 行设置。第 13-15 行用零填充全局坐标列表。这些列表与列表 `x`（以及列表 `y` 和 `z`）长度相同，并由 `len(x)` 函数设置。

与之前的程序一样，第 124-140 行接受键盘输入。作为操作顺序的一个示例，假设你在第 129 行输入 `x`，然后输入一个以度为单位的角度。第 132 行调用函数 `plotboxx`，该函数从第 102 行开始。第 103-105 行旋转角点并更新局部和全局坐标列表。第 107 行调用函数 `plotbox`，该函数从第 40 行开始。此函数使用列表 `xg`、`yg` 和 `zg` 以新的旋转方向绘制盒子。从 0,1,2,3 面开始，第 41-47 行使用上述分析计算 `Nz`，即第 47 行法向量 `N` 的 z 分量。如果 `Nz<=0`，则在第 49-52 行绘制 0,1,2,3 面。如果该面不可见（即 `Nz>0`），则可知其对向面 4,5,6,7 必定可见，并在第 54-57 行绘制。其他面以类似方式处理。

```

# HLBOX

```python
import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians
```

## 定义列表

```python
x=[-20,20,20,-20,-20,20,20,-20]
y=[-10,-10,-10,-10,10,10,10,10]
z=[5,5,-5,-5,5,5,-5,-5]

xg=[0]*len(x) #—用 `len(x)` 个零填充 `xg`,`yg`,`zg` 列表
yg=[0]*len(x)
zg=[0]*len(x)
```

## 旋转函数

```python
def rotx(xc,yc,zc,xp,yp,zp,Rx):
    xpp=xp
    ypp=yp*cos(Rx)-zp*sin(Rx)
    zpp=yp*sin(Rx)+zp*cos(Rx)
    [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
    return[xg,yg,zg]

def roty(xc,yc,zc,xp,yp,zp,Ry):
    xpp=xp*cos(Ry)+zp*sin(Ry)
    ypp=yp
    zpp=-xp*sin(Ry)+zp*cos(Ry)
    [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
    return[xg,yg,zg]

def rotz(xc,yc,zc,xp,yp,zp,Rz):
    xpp=xp*cos(Rz)-yp*sin(Rz)
    ypp=xp*sin(Rz)+yp*cos(Rz)
    zpp=zp
    [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
    return[xg,yg,zg]
```

## 盒子绘制函数

```python
def plotbox(xg,yg,zg):
    v01x=x[1]-x[0] #———0,1,2,3 面
    v01y=y[1]-y[0]
    v01z=z[1]-z[0]
    v03x=x[3]-x[0]
    v03y=y[3]-y[0]
    v03z=z[3]-z[0]
    nz=v03x*v01y-v03y*v01x
    if nz<=0 :
        plt.plot([xg[0],xg[1]],[yg[0],yg[1]],color='k',linewidth=2)
        plt.plot([xg[1],xg[2]],[yg[1],yg[2]],color='k',linewidth=2)
        plt.plot([xg[2],xg[3]],[yg[2],yg[3]],color='k',linewidth=2)
        plt.plot([xg[3],xg[0]],[yg[3],yg[0]],color='k',linewidth=2)
    else: #—-绘制另一侧
        plt.plot([xg[4],xg[5]],[yg[4],yg[5]],color='k',linewidth=2)
        plt.plot([xg[5],xg[6]],[yg[5],yg[6]],color='k',linewidth=2)
        plt.plot([xg[6],xg[7]],[yg[6],yg[7]],color='k',linewidth=2)
        plt.plot([xg[7],xg[4]],[yg[7],yg[4]],color='k',linewidth=2)

    v04x=x[4]-x[0] #———0,3,7,4 面
    v04y=y[4]-y[0]
    v04z=z[4]-z[0]
    v03x=x[3]-x[0]
    v03y=y[3]-y[0]
    v03z=z[3]-z[0]
    nz=v04x*v03y-v04y*v03x
    if nz<=0 :
        plt.plot([xg[0],xg[3]],[yg[0],yg[3]],color='k',linewidth=2)
        plt.plot([xg[3],xg[7]],[yg[3],yg[7]],color='k',linewidth=2)
        plt.plot([xg[7],xg[4]],[yg[7],yg[4]],color='k',linewidth=2)
        plt.plot([xg[4],xg[0]],[yg[4],yg[0]],color='k',linewidth=2)
    else: #———绘制另一面
        plt.plot([xg[1],xg[2]],[yg[1],yg[2]],color='k',linewidth=2)
        plt.plot([xg[2],xg[6]],[yg[2],yg[6]],color='k',linewidth=2)
        plt.plot([xg[6],xg[5]],[yg[6],yg[5]],color='k',linewidth=2)
        plt.plot([xg[5],xg[1]],[yg[5],yg[1]],color='k',linewidth=2)

    v01x=x[1]-x[0] #—0,1,5,4 面
    v01y=y[1]-y[0]
    v01z=z[1]-z[0]
    v04x=x[4]-x[0]
    v04y=y[4]-y[0]
    v04z=z[4]-z[0]
    nz=v01x*v04y-v01y*v04x
    if nz<=0 :
        plt.plot([xg[0],xg[1]],[yg[0],yg[1]],color='k',linewidth=2)
        plt.plot([xg[1],xg[5]],[yg[1],yg[5]],color='k',linewidth=2)
        plt.plot([xg[5],xg[4]],[yg[5],yg[4]],color='k',linewidth=2)
        plt.plot([xg[4],xg[0]],[yg[4],yg[0]],color='k',linewidth=2)
    else: #———绘制另一面
        plt.plot([xg[3],xg[2]],[yg[3],yg[2]],color='k',linewidth=2)
        plt.plot([xg[2],xg[6]],[yg[2],yg[6]],color='k',linewidth=2)
        plt.plot([xg[6],xg[7]],[yg[6],yg[7]],color='k',linewidth=2)
        plt.plot([xg[7],xg[3]],[yg[7],yg[3]],color='k',linewidth=2)

    plt.scatter(xc,yc,s=5,color='k') #–在中心绘制一个点
    plt.axis([0,150,100,0]) #–重新绘制坐标轴和网格
    plt.axis('on')
    plt.grid(True)
    plt.show() #–绘制最新旋转结果
```

## 坐标变换与绘图函数

```python
def plotboxx(xc,yc,zc,Rx): #——————变换并绘制 `Rx` 盒子
    for i in range(len(x)):
        [xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)
```

# 程序 HLBOX

```python
105           [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

107     plotbox(xg,yg,zg) #—————绘图

109 def plotboxy(xc,yc,zc,Ry):

110      for i in range(len(x)): #——————变换并绘制 Ry 盒子

111           [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)

112           [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

114     plotbox(xg,yg,zg)

116 def plotboxz(xc,yc,zc,Rz):

117      for i in range(len(x)): #——————变换并绘制 Rz 盒子

118           [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)

119           [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

121      plotbox(xg,yg,zg)

123 #——————————————————————绘制盒子

124 xc=75 #–中心坐标

125 yc=50

126 zc=50

128 while True:

129      axis=input('x, y or z?: ') #———输入旋转轴（小写字母）

130      if axis == 'x': #–如果是 x 轴

Rx=radians(float(input('Rx Degrees?: '))) #———输入旋转角度（度）

132             plotboxx(xc,yc,zc,Rx) #———调用函数 plotboxx

133      if axis == 'y':

Ry=radians(float(input('Ry Degrees?: '))) #———输入旋转角度（度）

135             plotboxy(xc,yc,zc,Ry)

136      if axis == 'z':

Rz=radians(float(input('Rz Degrees?: '))) #———输入角度（度）

138             plotboxz(xc,yc,zc,Rz)

139      if axis == ":

104           break
```

## 金字塔

清单 6-2 用于绘制图 6-6 和图 6-7。所使用的模型如图 6-8 所示。其分析与上一节中盒子的分析类似。不同之处在于需要处理四个面，且这些面不像盒子那样相互平行，因此必须独立处理每个面，以判断它是朝向观察者还是背离观察者。隐藏线在程序第 54-56、67-69 和 77-79 行中以点线绘制。若要移除这些点线，请将这些行中的“:”替换为“ ”。清单 6-2 中的代码应是不言自明的。

![img/456962_2_En_6_Fig8_HTML.jpg](img/456962_2_En_6_Fig8_HTML.jpg)

一个金字塔示意图，顶点编号为 0 到 3。从顶部顶点 0 标记出 3 条轴。轴 `V01` 和 `V02` 沿边 01 和 02 向下延伸。轴 `N`（等于 `V01` 乘以 `V02`）从顶点 0 向上倾斜延伸。后边缘 13 用虚线标记。

图 6-8

清单 6-2 的模型。`N` 未按比例绘制

![img/456962_2_En_6_Fig7_HTML.jpg](img/456962_2_En_6_Fig7_HTML.jpg)

一个略微向右倾斜的金字塔图形。后方的边缘用虚线表示。前面的三角形面具有实线边缘，在右边缘附近（约 75, 50）处标记了一个点。

图 6-7

隐藏线已移除的金字塔：`Rx=30°`，`Ry=45°`，`Rz=-90°`（由清单 6-2 生成）

![img/456962_2_En_6_Fig6_HTML.jpg](img/456962_2_En_6_Fig6_HTML.jpg)

一个向左倾斜的金字塔图形。后方的边缘用虚线表示。前面的三角形面具有实线边缘，在底部边缘附近（约 75, 50）处标记了一个点。

图 6-6

隐藏线已移除的金字塔：`Rx=30°`，`Ry=45°`，`Rz=0°`（由清单 6-2 生成）

```python
1   """

2   HLPYRAMID

3   """

5   import numpy as np

6   import matplotlib.pyplot as plt

7   from math import sin, cos, radians

8   #————————————————————定义列表

9   x=[0,-10,0,10]

10  y=[-20,0,0,0]

11  z=[0,10,-15,10]

13  xg=[0]*len(x)

14  yg=[0]*len(x)

15  zg=[0]*len(x)

17  #============================================定义旋转函数

18  def rotx(xc,yc,zc,xp,yp,zp,Rx):

19       xpp=xp

20       ypp=yp*cos(Rx)-zp*sin(Rx)

21       zpp=yp*sin(Rx)+zp*cos(Rx)

22       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]

23       return[xg,yg,zg]

25  def roty(xc,yc,zc,xp,yp,zp,Ry):

26       xpp=xp*cos(Ry)+zp*sin(Ry)

27       ypp=yp

28       zpp=-xp*sin(Ry)+zp*cos(Ry)

29       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]

30       return[xg,yg,zg]

32  def rotz(xc,yc,zc,xp,yp,zp,Rz):

33       xpp=xp*cos(Rz)-yp*sin(Rz)

34       ypp=xp*sin(Rz)+yp*cos(Rz)

35       zpp=zp

36       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]

37       return[xg,yg,zg]

39  #======================================定义金字塔绘图函数

41  def plotpyramid(xg,yg,zg):

42       v01x=x[1]-x[0] #———0,1,2 面

43       v01y=y[1]-y[0]

44       v01z=z[1]-z[0]

45       v02x=x[2]-x[0]

46       v02y=y[2]-y[0]

47       v02z=z[2]-z[0]

48       nz=v01x*v02y-v01y*v02x

49       if nz<=0 :

50            plt.plot([xg[0],xg[1]],[yg[0],yg[1]],color='k',linewidth=2)

51            plt.plot([xg[1],xg[2]],[yg[1],yg[2]],color='k',linewidth=2)

52            plt.plot([xg[2],xg[0]],[yg[2],yg[0]],color='k',linewidth=2)

53       else:

54            plt.plot([xg[0],xg[1]],[yg[0],yg[1]],color='k',linestyle=':')

55            plt.plot([xg[1],xg[2]],[yg[1],yg[2]],color='k',linestyle=':')

56            plt.plot([xg[2],xg[0]],[yg[2],yg[0]],color='k',linestyle=':')

58       v03x=x[3]-x[0] #—0,2,3 面

59       v03y=y[3]-y[0]

60       v03z=z[3]-z[0]

61       nz=v02x*v03y-v02y*v03x

62       if nz<=0 :

63            plt.plot([xg[0],xg[2]],[yg[0],yg[2]],color='k',linewidth=2)

64            plt.plot([xg[0],xg[3]],[yg[0],yg[3]],color='k',linewidth=2)

65            plt.plot([xg[2],xg[3]],[yg[2],yg[3]],color='k',linewidth=2)

66       else:
```

# 坐标变换与绘图函数

```python
plt.plot([xg[0],xg[2]],[yg[0],yg[2]],color='k',linestyle=':')
plt.plot([xg[0],xg[3]],[yg[0],yg[3]],color='k',linestyle=':')
plt.plot([xg[2],xg[3]],[yg[2],yg[3]],color='k',linestyle=':')

nz=v03x*v01y-v03y*v01x #—0,2,3 面
if nz<=0 :
    plt.plot([xg[0],xg[1]],[yg[0],yg[1]],color='k',linewidth=2)
    plt.plot([xg[0],xg[3]],[yg[0],yg[3]],color='k',linewidth=2)
    plt.plot([xg[1],xg[3]],[yg[1],yg[3]],color='k',linewidth=2)
else:
    plt.plot([xg[0],xg[1]],[yg[0],yg[1]],color='k',linestyle=':')
    plt.plot([xg[0],xg[3]],[yg[0],yg[3]],color='k',linestyle=':')
    plt.plot([xg[1],xg[3]],[yg[1],yg[3]],color='k',linestyle=':')

v21x=x[1]-x[2] #———1,2,3 面
v21y=y[1]-y[2]
v21z=z[1]-z[2]
v23x=x[3]-x[2]
v23y=y[3]-y[2]
v23z=z[3]-z[2]
nz=v21x*v23y-v21y*v23x
if nz¡0:
    plt.plot([x[2],x[1]],[y[2],y[1]])
    plt.plot([x[1],x[3]],[y[1],y[3]])
    plt.plot([x[3],x[2]],[y[3],y[2]])

plt.scatter(xc,yc,s=5,color='k') #———在中心绘制一个点
plt.axis([0,150,100,0]) #———重新绘制坐标轴和网格
plt.axis('on')
plt.grid(True)
plt.show() #–绘制最新旋转结果
```

## 坐标变换与绘图函数

```python
def plotpyramidx(xc,yc,zc,Rx): #——————变换并绘制 Rx 金字塔
    for i in range(len(x)):
        [xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)
        [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]
    plotpyramid(xg,yg,zg) #—————绘图

def plotpyramidy(xc,yc,zc,Ry):
    for i in range(len(x)): #——————变换并绘制 Ry 金字塔
        [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)
        [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]
    plotpyramid(xg,yg,zg)

def plotpyramidz(xc,yc,zc,Rz):
    for i in range(len(x)): #——————变换并绘制 Rz 金字塔
        [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)
        [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]
    plotpyramid(xg,yg,zg)
```

## 绘制金字塔

```python
xc=75 #——中心坐标
yc=50
zc=50

while True:
    axis=input('x, y or z?: ') #———输入旋转轴（小写）
    if axis == 'x': #———如果是 x 轴
        Rx=radians(float(input('Rx Degrees?: '))) #———输入旋转角度（度）
        plotpyramidx(xc,yc,zc,Rx) #———调用函数 plotpyramidx
    if axis == 'y':
        Ry=radians(float(input('Ry Degrees?: '))) #———输入旋转角度（度）
        plotpyramidy(xc,yc,zc,Ry)
    if axis == 'z':
        Rz=radians(float(input('Rz Degrees?: '))) #———输入旋转角度（度）
        plotpyramidz(xc,yc,zc,Rz)
    if axis == "":
        break
```

程序清单 6-2

HLPYRAMID 程序

## 平面

接下来是一个物体间隐藏线消除的示例。图 6-9 展示了两个平面 (a) 和 (b)；图 6-10 展示了这两个平面部分重叠的情况。稍后您将看到，平面 (b) 实际上位于平面 (a) 下方，因此应被部分遮挡。图 6-11 展示了移除平面 (b) 隐藏线后的效果。图 6-12 展示了另一个示例。图 6-13 展示了一个平面 (a) 旋转后的示例。

在这个简单模型中，两个平面平行于 x-y 平面，且平面 (b) 位于平面 (a) 的后方（即沿 +z 方向更远）。您无需关心平面坐标的 z 分量，因为您不会将它们旋转出平面（即绕 x 或 y 方向旋转），尽管您会将平面 (a) 在其自身平面内绕 z 方向旋转，但为此您不需要 z 坐标。

图 6-14 展示了程序清单 6-3 所使用的模型。平面 (a) 以黑色绘制，平面 (b) 以蓝色绘制。单位向量 **î** 和 ![$$ \hat{\mathbf{j}} $$](img/456962_2_En_6_Chapter_TeX_IEq1.png) 显示在平面 (a) 的角点 0 处。您使用光线追踪技术来移除当平面 (b) 或其部分位于平面 (a) 后方且不可见时的隐藏线。您逐条边进行处理，从平面 (b) 的边 0-1 开始。从平面 (b) 的角点 0 出发，想象一条光线从该点射向位于 -z 方向并观察 x-y 平面的观察者。如果平面 (a) 没有干扰该光线（即没有遮挡该点），则绘制该点。如果平面 (a) 干扰了，则不绘制。因此，问题转化为求交点：确定从平面 (b) 某条边上的点发出的光线是否与平面 (a) 相交。

平面 (b) 的边被逐一处理。从角点 0 开始，沿着边 0-1 以小步长向角点 1 前进。向量 **H** 表示边 0-1 上点 h 的位置。程序清单 6-3 确定该点的位置，并判断它是否位于平面 (a) 下方（即从 h 发出的光线是否击中平面 (a)）。如果没有击中，则绘制点 p；如果击中，则不绘制 p。

在程序清单 6-3 中，第 14-18 行以*全局*坐标建立两个平面的坐标，以便绘图。第 21-32 行定义了函数 `dlinea`，用于绘制平面 (a) 的边线。它每次绘制一条边线。`dlinea` 不对平面 (a) 的边进行隐藏线检查，因为您规定平面 (a) 位于平面 (b) 之上。调用参数 `x1`、`x2`、`y1`、`y2` 是边线的起点和终点坐标。第 22 行的 `q` 是该线的长度；`uxa` 和 `uya` 是沿边线从 `x1`、`y1` 指向 `x2`、`y2` 的单位向量的 x 和 y 分量。第 27-32 行的循环以第 27 行设定的步长 0.2 将点沿直线从 `x1`、`y1` 推进到 `x2`、`y2`。第 28 和 29 行的 `hx` 和 `hy` 是点 h 沿直线的坐标。`hxstart` 和 `hystart` 允许通过短线段连接这些点，从而呈现出比将点绘制为点状更精细的外观。

第 35-38 行通过调用函数`dlinea`，并传入平面(a)四条边各自的起点和终点坐标，来绘制其边缘。第 40-42 行计算了从平面(a)的角点 0 到角点 3 的距离`qa03`。第 43 和 44 行中的`uxa`和`uya`是单位向量`û`的 x 和 y 分量，该向量从角点 0 指向角点 3。类似地，第 46-50 行给出了`$$ \hat{\mathbf{v}} $$`的分量，这是一个从角点 0 指向角点 1 的单位向量。它们将用于执行相交检查，就像前一章中处理直线/平面相交那样。

函数`dlineb`与`dlinea`类似，不同之处在于其调用参数现在包含了平面(a)角点 0 的坐标`agx[0]`和`agy[0]`。此外，该函数还包含了第 64 行到第 71 行之间的干涉检查，这被称为内部/外部检查。在第 64 行中，`a`是点`h`的 x 坐标与平面(a)角点 0 的 x 坐标之间的距离；第 65 行中的`b`是 y 方向上的距离。这些本质上就是向量`H`的 x 和 y 分量。在第 66 行中，`H`与单位向量`û`的点积（标量积）给出了`up`。这是`H`在平面(a)的 0-3 边上的投影。类似地，第 67 行中`H`与单位向量`$$ \hat{\mathbf{v}} $$`的点积给出了`vp`，即`H`在平面(a)的 0-1 边上的投影。随后的干涉检查很直接，并在第 68 行中进行了总结。如果第 68 行中的所有条件都为真，则该点在第 69 行以白色绘制，这意味着它是不可见的。如果第 68 行中的任一条件为假，则意味着该点未被平面(a)遮挡，第 71 行会以黑色绘制它。

但是，为什么要使用这种复杂的向量分析呢？为什么不直接像图 6-14 所示，根据平面(a)的水平边界和垂直边界来检查每个点的 x 和 y 坐标呢？如果两个平面都像图中那样与 x 轴和 y 轴对齐，你可以这样做。但是，通过使用向量方法，你可以让任意一个平面绕 z 方向旋转，如图 6-13 所示。

我通过指定平面(b)位于平面(a)下方，对这个模型进行了一些简化。通常，你可能不知道哪个平面离观察者更近，哪个应该是(a)，哪个应该是(b)。这可以通过对 z 坐标进行简单检查来实现。原则上，隐藏线移除的过程与你在此处所做的类似，尽管在尝试跟踪大量对象时，编程可能会变得复杂。

![](img/456962_2_En_6_Fig14_HTML.jpg)

图 6-14

清单 6-3 的模型

![](img/456962_2_En_6_Fig13_HTML.jpg)

图 6-13

两个平面，一个倾斜并与另一个重叠，通过清单 6-3 移除隐藏线

![](img/456962_2_En_6_Fig12_HTML.jpg)

图 6-12

两个平面，一个与另一个重叠，通过清单 6-3 移除隐藏线

![](img/456962_2_En_6_Fig11_HTML.jpg)

图 6-11

两个重叠的平面，通过清单 6-3 移除隐藏线

![](img/456962_2_En_6_Fig10_HTML.jpg)

图 6-10

两个平面，一个部分重叠另一个，未移除隐藏线。平面(b)在平面(a)下方

![](img/456962_2_En_6_Fig9_HTML.jpg)

图 6-9

两个平面

```
# HLPLANES

```python
import numpy as np
import matplotlib.pyplot as plt
from math import sqrt, sin, cos, radians

plt.axis([0,150,100,0])
plt.axis('off')
plt.grid(False)

#———————————————————-define lists
axg=[40,80,80,40]
ayg=[20,20,60,60]

bxg=[20,120,120,20]
byg=[30,30,55,55]

#================================================define function dlinea
def dlinea(x1,x2,y1,y2):
     q=sqrt((x2-x1)**2+(y2-y1)**2)
     uxa=(x2-x1)/q
     uya=(y2-y1)/q
     hxstart=x1
     hystart=y1
     for l in np.arange(0,q,.2):
            hx=x1+l*uxa #———global hit coordinates along the line
            hy=y1+l*uya
            plt.plot([hxstart,hx],[hystart,hy],color='k')
            hxstart=hx
            hystart=hy

#—————————————————————plane (a)
dlinea(axg[0],axg[1],ayg[0],ayg[1]) #———plot plane (a)
dlinea(axg[1],axg[2],ayg[1],ayg[2])
dlinea(axg[2],axg[3],ayg[2],ayg[3])
dlinea(axg[3],axg[0],ayg[3],ayg[0])

a=axg[3]-axg[0] #———unit vector u plane (a)
b=ayg[3]-ayg[0]
qa03=sqrt(a*a+b*b)
uxa=a/qa03
uya=b/qa03

a=axg[1]-axg[0] #———unit vector v plane (a)
b=ayg[1]-ayg[0]
qa01=sqrt(a*a+b*b)
vxa=a/qa01
vya=b/qa01

#=============================================================lineb( )
def dlineb(x1,x2,y1,y2,ax0,ay0):
     a=x2-x1 #———unit vector line
     b=y2-y1
     ql=sqrt(a*a+b*b)
     uxl=a/ql
     uyl=b/ql
     hxglast=x1
     hyglast=y1
     for l in np.arange(0,ql,.5):
           hxg=x1+l*uxl
           hyg=y1+l*uyl
           a=hxg-ax0 #———inside/outside check
           b=hyg-ay0
           up=a*uxa+b*uya
           vp=a*vxa+b*vya
           if 0<up<qa03 and 0<vp<qa01: #———is it inside (a)?
                plt.plot([hxglast,hxg],[hyglast,hyg],color='white')
           else:
                plt.plot([hxglast,hxg],[hyglast,hyg],color='k')
     hxglast=hxg
     hyglast=hyg

#———————————————————plot plane (b)
dlineb(bxg[0],bxg[1],byg[0],byg[1],axg[0],ayg[0])
dlineb(bxg[1],bxg[2],byg[1],byg[2],axg[0],ayg[0])
dlineb(bxg[2],bxg[3],byg[2],byg[3],axg[0],ayg[0])
dlineb(bxg[3],bxg[0],byg[3],byg[0],axg[0],ayg[0])

plt.show()
```

清单 6-3 程序 `HLPLANES`

## 球体

在第 5 章中，你绘制了一个球体，但没有旋转它。背面线条定义的平面被正面线条覆盖，因此不可见，所以消除隐藏线不成问题：很容易判断哪些线条在背面，只需不绘制它们即可。在本章中，你将绘制一个球体，并在旋转它的同时消除背面的隐藏线。

图 6-15 和图 6-18 展示了清单 6-4 的输出示例，该程序绘制了一个消除隐藏线的球体。图 6-15 和图 6-16 中的竖直线，即*经线*，以绿色绘制；水平的*纬线*以蓝色绘制。该程序使用的隐藏线消除方案与你之前用于盒子和棱锥的方案非常相似。如果垂直于某点的向量的 z 分量为正（即指向位于 -z 方向的观察者），则该点不绘制；否则绘制。

在清单 6-4 中，第 14 行将列表 `g[]` 的长度设置为 3。这将用于从旋转函数 `rotx`、`roty` 和 `rotz` 返回全局坐标 `xg`、`yg` 和 `zg`，这些函数在第 24-40 行定义（它们与之前程序中使用的函数相同）。经线在第 55-79 行绘制。该模型与第 5 章清单 5-5 中使用的模型相同。第 55 行到第 79 行之间的算法一次计算经线上每个点的位置，并对其进行旋转。也就是说，每个点都是单独建立和旋转的；除了 `g[]` 列表外，不使用其他列表。从第 55 行开始的 `alpha` 循环以 6 度为步长，从 *α* = 0 到 *α* = 360 扫描经线，如第 47-49 行所设置。在每个 *α* 步长上，由 *ϕ* 循环绘制一条经线，该循环从 -90 度开始，以 6 度为步长增加到 +90 度。第 57-59 行的几何结构取自清单 5-5。旋转前点的坐标 (`Rx=0`, `Ry=0`, `Rz=0`) 为 `xp`、`yp`、`zp`，如第 57-59 行所示。该点位于球体表面的球坐标 *α*、*ϕ* 处。第 60 行将该点绕 x 方向旋转角度 `Rx`。这会在第 61-63 行产生新的坐标 `xp`、`yp`、`zp`。第 64 行将这些新坐标处的点绕 y 方向旋转。第 68 行将其绕 z 方向旋转。这产生了点的最终位置。

接下来，你必须判断该点是否位于球体背面且被隐藏。如果是，则不绘制。第 73-79 行执行此功能。首先，在第 73-75 行，你建立连接第一个点和第二个点的线的起始坐标。你使用线条连接点而不是点，因为线条能呈现更好的外观。第 73 行询问 `phi` 是否等于 `phi1`，即 `phi` 循环中的起始角度。如果是，则将起始坐标 `xpglast` 和 `ypglast` 设置为循环计算的第一个坐标。接下来，在第 76 行，你询问 `nz`（从球心到该点的向量的 z 分量）是否小于 0。`nz` 在第 72 行计算。如果为真，则你知道该点对于位于 -z 方向的观察者是可见的；然后通过第 77 行将该点连接到前一个点。

第 77 行中的 `plt.plot()` 函数需要两组坐标：`xpglast`、`ypglast` 和 `xpg`、`ypg`。在循环的第一次迭代中，起始坐标 `xpglast`、`ypglast` 被设置为等于 `xpg`、`ypg`，这意味着第一个点连接到自身，因此绘制的第一条线长度为零。之后，前一个点的坐标在第 78-79 行设置。第 73 行判断是否为第一个点。如果第 76 行中的 `nz` 大于零，则该点位于旋转球体的背面且不可见，因此不绘制。坐标 `xpglast` 和 `ypglast` 仍必须更新，这在第 78-79 行完成。纬线的处理方式大致相同，尽管几何结构不同，如清单 5-5 所述。可以通过更改第 77 行和第 104 行中的 `color='color'` 值来更改经线和纬线的颜色。

运行此程序时，请记住旋转不是累加的，不像之前的一些程序。第 51-53 行中指定的旋转角度是球体最终所处的角度；它们不会添加到任何先前的旋转中。要将球体旋转到另一个方向，请更改第 51-53 行中的值。
```

正如在关于串联的讨论中提到的，旋转的顺序很重要。先 `Rx` 后 `Ry` 与先 `Ry` 后 `Rx` 得到的结果不同。此程序具有函数调用的顺序 `Rx`、`Ry`、`Rz`，如第 60、64 和 68 行（针对经线）以及第 87、91 和 95 行（针对纬线）所指定。要更改旋转顺序，请更改这些函数调用的顺序。

图 6-17 和图 6-18 中显示的球体具有黑色背景。要实现这一点，请在清单 6-4 中的任何其他绘图命令之前插入以下行，例如在第 12 行之后：

```python
#———————————————————绘制背景
for y in np.arange(1,100,1):
    plt.plot([0,150],[y,y],linewidth=4,color='k')
```

这会在绘图窗口中绘制从 `x=0` 到 `x=150` 以及从 `y=1` 到 `y=100` 的黑色线条。这会用黑色背景填充该区域。颜色可以更改为任何所需的颜色。`linewidth` 已设置为 4，以防止水平线之间出现间隙。必须在构建球体之前绘制背景，因为你正在使用线段来绘制背景。新线条会覆盖旧线条，因此按照此顺序，球体线段将覆盖背景线条；否则背景线条会覆盖球体。

在图 6-15 和图 6-16 中，程序第 77 行和第 104 行中的球体线宽设置为 0.5。这在清晰背景上效果良好，但当背景变为黑色时，线条过于暗淡。因此，除了插入上述两行代码外，清单 6-4 中的线宽应更改为更大的值，例如 1.0。图 6-17 和图 6-18 中显示的颜色是 `'lightgreen'`。某些颜色在黑色背景上效果不佳，但 `color='lightgreen'` 似乎可行；你只需进行试验。

```python
"""
HLSPHERE
"""

import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

plt.axis([0,150,100,0])
plt.axis('off')
plt.grid(False)

#———————————————————————列表
g=[0]*3

#—————————————————————参数
xc=80 #———球心
yc=50
zc=0

rs=40 #———球体半径

#=========================================================
def rotx(xc,yc,zc,xp,yp,zp,Rx):
    g[0]=xp+xc
    g[1]=yp*cos(Rx)-zp*sin(Rx)+yc
    g[2]=yp*sin(Rx)+zp*cos(Rx)+zc
    return[g]

def roty(xc,yc,zc,xp,yp,zp,Ry):
    g[0]=xp*cos(Ry)+zp*sin(Ry)+xc
    g[1]=yp+yc
    g[2]=-xp*sin(Ry)+zp*cos(Ry)+zc
    return[g]

def rotz(xc,yc,zc,xp,yp,zp,Rz):
    g[0]=xp*cos(Rz)-yp*sin(Rz)+xc
    g[1]=xp*sin(Rz)+yp*cos(Rz)+yc
    g[2]=zp+zc
    return[g]

#————————————————-经度和纬度
phi1=radians(-90)
phi2=radians(90)
dphi=radians(6)

alpha1=radians(0)
alpha2=radians(360)
dalpha=radians(6)

Rx=radians(45)
Ry=radians(-20)
Rz=radians(40)

for alpha in np.arange(alpha1,alpha2,dalpha):  #———经线
    for phi in np.arange(phi1,phi2,dphi):
        xp=rs*cos(phi)*cos(alpha)
        yp=rs*sin(phi)
        zp=-rs*cos(phi)*sin(alpha)
        rotx(xc,yc,zc,xp,yp,zp,Rx)
        xp=g[0]-xc
        yp=g[1]-yc
        zp=g[2]-zc
        roty(xc,yc,zc,xp,yp,zp,Ry)
        xp=g[0]-xc
        yp=g[1]-yc
        zp=g[2]-zc
        rotz(xc,yc,zc,xp,yp,zp,Rz)
        xpg=g[0]
        ypg=g[1]
        zpg=g[2]
        nz=zpg-zc
        if phi == phi1:
            xpglast=xpg
            ypglast=ypg
        if nz < 0:
            plt.plot([xpglast,xpg],[ypglast,ypg],linewidth=.5,
                     color='g')
        xpglast=xpg
        ypglast=ypg

for phi in np.arange(phi1,phi2,dphi):  #—————纬线
    r=rs*cos(phi)
    for alpha in np.arange(alpha1,alpha2+dalpha,dalpha):
        xp=r*cos(alpha)
        yp=rs*sin(phi)
        zp=-rs*cos(phi)*sin(alpha)
        rotx(xc,yc,zc,xp,yp,zp,Rx)
        xp=g[0]-xc
        yp=g[1]-yc
        zp=g[2]-zc
        roty(xc,yc,zc,xp,yp,zp,Ry)
        xp=g[0]-xc
        yp=g[1]-yc
        zp=g[2]-zc
        rotz(xc,yc,zc,xp,yp,zp,Rz)
        xpg=g[0]
        ypg=g[1]
        zpg=g[2]
        nz=zpg-zc
        if alpha == alpha1:
            xpglast=xpg
            ypglast=ypg
        if nz < 0:
            plt.plot([xpglast,xpg],[ypglast,ypg],linewidth=.5,
                     color='b')
        xpglast=xpg
        ypglast=ypg

plt.show()
```

程序清单 6-4
程序 `HLSPHERE`

![](img/456962_2_En_6_Fig18_HTML.jpg)

一个三维球体示意图，球体表面覆盖着明亮的网格线，背景为深色。球体的轴线向左倾斜，轴线顶部覆盖着一块亮斑。

图 6-18

隐藏线消除后的旋转球体：`Rx=60°`，`Ry=20°`，`Rz=10°`，黑色背景（由程序清单 6-4 生成）

![](img/456962_2_En_6_Fig17_HTML.jpg)

一个三维球体示意图，球体表面覆盖着明亮的网格线，背景为深色。球体的轴线向右倾斜，轴线顶部覆盖着一块亮斑。

图 6-17

隐藏线消除后的旋转球体：`Rx=40°`，`Ry=-20°`，`Rz=40°`，黑色背景（由程序清单 6-4 生成）

![](img/456962_2_En_6_Fig16_HTML.jpg)

一个三维球体示意图，球体表面覆盖着网格线。球体的轴线向右倾斜，轴线顶部覆盖着一块亮斑。

图 6-16

隐藏线消除后的旋转球体：`Rx=40°`，`Ry=-20°`，`Rz=40°`（由程序清单 6-4 生成）

![](img/456962_2_En_6_Fig15_HTML.jpg)

一个三维球体示意图，球体表面覆盖着网格线。球体的轴线向左倾斜，轴线顶部覆盖着一块亮斑。

图 6-15

隐藏线消除后的旋转球体：`Rx=55°`，`Ry=-20°`，`Rz=-40°`（由程序清单 6-4 生成）

## 总结

在本章中，你学习了如何从单个物体内部以及物体之间消除隐藏线。对于单个物体，例如立方体、棱锥和球体，你可以相对轻松地构建算法。当从分离的物体（例如两个平面）中消除隐藏线时，你依赖于一种技术：使用点或从一个点到另一个点的短线段来构建其中一个物体（即被隐藏或部分隐藏的物体）。无论哪种情况，你处理的仍然是点。从一个平面上的点出发，你向位于 `-z` 方向的观察者绘制一条假想线（即一条射线）。然后，你检查该射线是否与另一个平面相交。你使用了第 5 章中开发的线-面相交算法。如果确实相交，则该点被隐藏，并且该点（或与其相连的线段）不会被绘制出来。你使用两个平面来探索这种技术。你也可以使用第 5 章中处理过的任何其他形状。例如，你可以通过用点构建平面，并使用第 5 章的相交算法，轻松地从圆形段下方的平面中消除隐藏线。然而，你可能无法预先知道哪个物体覆盖了哪个物体。你可以进行粗略检查来回答这个问题。例如，在两个平面的情况下，如果一个平面所有四个角的 `z` 坐标都小于另一个平面，那么它更靠近观察者，在这种情况下，它可能会覆盖另一个平面的一部分。此时，应检查另一个平面是否存在隐藏线。