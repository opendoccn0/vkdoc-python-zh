# 五、相交

在这一章中，你将开发算法，告诉你线和平面与各种物体相交的位置。当您删除隐藏线和跟踪对象投射的阴影时，您开发的技术将会很有用。您还将学习如何用球体显示直线和平面的交点。正如您将看到的，没有一种神奇的算法可以满足所有情况；每一种都需要自己的方法。虽然您可能永远不需要这些算法中的一些，例如与扇形相交的直线，但是这些依赖于基于向量的几何的过程非常有趣，应该会为您提供在遇到不同情况时所需的工具。

除了使用向量，这些解中的许多可以通过分析得出。例如，与球体相交的直线的解可以通过将直线的方程与球体的方程结合起来得到。结果是一个二次方程，当求解时，产生入口和出口点。如果您处理的对象可以用简单的方程来表示，那么这种方法既快速又简单。然而，基于向量的过程虽然看起来更复杂，但实际上非常简单和直观。他们也可以更灵活，更能适应不同寻常的情况。您将在这里使用它们。

## 5.1 与矩形平面相交的直线

图 5-1 显示了与矩形平面相交的直线。你将开发算法和程序来寻找交点，称为命中点。这里你规定平面是有限的，但它不一定是有限的。通过分析，你会发现这里没有任何东西要求平面是有限的。你也可以从假设平面是矩形开始。它不一定是矩形的，但是现在，保持有限的矩形更容易。

![A456962_1_En_5_Fig1_HTML.jpg](img/A456962_1_En_5_Fig1_HTML.jpg)

图 5-1

Geometry of a line intersecting a rectangular plane

平面在 0、1、2 和 3 处有角。这些相对于`(xc，yc，zc)`处的旋转中心具有`(x0，y0，z0) - (x3，y3，z3)`的局部坐标。该线从`x[4]，y[4]，z[4]`开始，到`x[5]，y[5]，z[5]`结束。它在命中点与平面相交。

角 0 处有三个单位向量；③、`$$ \widehat{\mathbf{v}} $$`和`$$ \widehat{\mathbf{n}} $$`。单位矢量`$$ \widehat{\mathbf{v}} $$`从 0 角指向 1 角；③从 0 到 3。`$$ \widehat{\mathbf{n}} $$`是平面法线。`$$ \widehat{\mathbf{l}} $$`是指从 4 到 5 的直线上的单位向量。`Q_{45}` 是 4 到 5 的距离。`Q_{h}` 是 4 到命中点的距离。`Q_{n}` 是从 4 到平面的垂直距离。你的任务是确定击中点的位置`(xh，yh，zh)`。使用向量几何，您可以写出以下关系:

距离 4→5:`$$ a=x\left[5\right]-x\left[4\right] $$`(5-1)

`$$ b=y\left[5\right]-y\left[4\right] $$`

(5-2)

(5-3)

(5-4)

单位向量 4→5:

`$$ lx=\frac{a}{Q_{45}} $$`

(5-5)

`$$ ly=\frac{b}{Q_{45}} $$`

(5-6)

`$$ lz=\frac{c}{Q_{45}} $$`

(5-7)

`$$ \widehat{\mathbf{I}}= lx\widehat{\mathbf{i}}+ ly\widehat{\mathbf{j}}+ lz\widehat{\mathbf{k}} $$`

(5-8)

距离 0→3:`$$ a=x\left[3\right]-x\left[0\right] $$`(5-9)

`$$ b=y\left[3\right]-y\left[0\right] $$`

(5-10)

(5-11)

(5-12)

单位向量 0→3:

`$$ ux=\frac{a}{Q_{03}} $$`

(5-13)

`$$ uy=\frac{b}{Q_{03}} $$`

(5-14)

`$$ uz=\frac{c}{Q_{03}} $$`

(5-15)

`$$ \widehat{\mathbf{u}}= ux\widehat{\mathbf{i}}+ uy\widehat{\mathbf{j}}+ uz\widehat{\mathbf{k}} $$`

(5-16)

距离 0→1:`$$ a=x\left[1\right]-x\left[0\right] $$`(5-17)

`$$ b=y\left[1\right]-y\left[0\right] $$`

(5-18)

(5-19)

(5-20)

单位向量 0→1:

`$$ vx=\frac{a}{Q_{01}} $$`

(5-21)

`$$ vy=\frac{b}{Q_{01}} $$`

(5-22)

`$$ vz=\frac{c}{Q_{01}} $$`

(5-23)

`$$ \widehat{\mathbf{v}}= vx\widehat{\mathbf{i}}+ vy\widehat{\mathbf{j}}+ vz\widehat{\mathbf{k}} $$`

(5-24)

单位矢量`$$ \widehat{\mathbf{n}} $$`:

`$$ \widehat{\mathbf{n}}=\widehat{\mathbf{u}}\times \widehat{\mathbf{v}} $$`

(5-25)

`$$ =\left[\begin{array}{ccc}\widehat{\mathbf{i}}& \widehat{\mathbf{j}}& \widehat{\mathbf{k}}\\ {} ux& uy& uz\\ {} vx& vy& vz\end{array}\right] $$`

(5-26)

`$$ \widehat{\mathrm{n}}=\widehat{\mathbf{i}}\underset{nx}{\underbrace{\left( uy\cdotp vz- uz\cdotp vy\right)}}+\widehat{\mathbf{j}}\underset{ny}{\underbrace{\left( uz\cdotp vx- ux\cdotp vz\right)}}+\widehat{\mathbf{k}}\underset{nz}{\underbrace{\left( ux\cdotp vy- uy\cdotp vx\right)}} $$`

(5-27)

`$$ \widehat{\mathbf{n}}= nx\widehat{\mathbf{i}}+ ny\widehat{\mathbf{j}}+ nz\widehat{\mathbf{k}} $$`

(5-28)

`$$ nx= uy\cdotp vz- uz\cdotp vy $$`

(5-29)

![$$ ny= uz\cdotp vx- ux\cdotp vz $$](img/A456962_1_En_5_Chapter_Equ30.gif)

(5-30)

![$$ nz= ux\cdotp vy- uy\cdotp vx $$](img/A456962_1_En_5_Chapter_Equ31.gif)

(5-31)

向量 0→4:

![$$ {\mathbf{V}}_{04}=v{x}_{04}\widehat{\mathbf{i}}+v{y}_{04}\widehat{\mathbf{j}}+v{z}_{04}\widehat{\mathbf{k}} $$](img/A456962_1_En_5_Chapter_Equ32.gif)

(5-32)

![$$ v{x}_{04}=x\left[4\right]-x\left[0\right] $$](A456962_1_En_5_Chapter_Equ33.gif)

(5-33)

![$$ v{y}_{04}=y\left[4\right]-y\left[0\right] $$](A456962_1_En_5_Chapter_Equ34.gif)

(5-34)

![$$ v{z}_{04}=z\left[4\right]-z\left[0\right] $$](A456962_1_En_5_Chapter_Equ35.gif)

(5-35)

与平面垂直距离 4:

![$$ {Q}_n=\left|{\mathbf{V}}_{04}\cdotp \widehat{\mathbf{n}}\right| $$](img/A456962_1_En_5_Chapter_Equ36.gif)

(5-36)

命中点:

![$$ {Q}_n={Q}_h\kern0.1em \mathit{\cos}(p) $$](img/A456962_1_En_5_Chapter_Equ37.gif)

(5-37)

![$$ {Q}_h=\frac{Q_n}{\mathit{\cos}(p)} $$](img/A456962_1_En_5_Chapter_Equ38.gif)

(5-38)

![$$ \mathit{\cos}(p)=\widehat{\mathbf{l}}\cdotp \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_Equ39.gif)

(5-39)

![$$ = lx\cdotp nx+ ly\cdotp ny+ lz\cdotp nz $$](img/A456962_1_En_5_Chapter_Equ40.gif)

(5-40)

![$$ xh=x\left[4\right]+{Q}_h lx $$](A456962_1_En_5_Chapter_Equ41.gif)

(5-41)

![$$ yh=y\left[4\right]+{Q}_h ly $$](A456962_1_En_5_Chapter_Equ42.gif)

(5-42)

![$$ zh=z\left[4\right]+{Q}_h lz $$](A456962_1_En_5_Chapter_Equ43.gif)

(5-43)

您可以通过测试来查看命中点是否位于平面的边界内。图 5-2 显示了几何形状。向量 `V0h` 从 0 角运行到命中点 h，`up` 和 `vp` 分别是 `V0h` 在 03 和 01 方向上的投影。为了测试入界或出界命中，

如果 `up < 0` or `up > Q03` 命中出界

如果 `vp < 0` or `vp > Q01` 命中出界

以 `xh`、`yh`、`zh` 为命中点 h 的坐标，可以计算出 `up` 和 `vp` 如下:

![$$ a= xh-x\left[0\right] $$](A456962_1_En_5_Chapter_Equ44.gif)

(5-44)

![$$ b= yh-y\left[0\right] $$](A456962_1_En_5_Chapter_Equ45.gif)

(5-45)

![$$ c= zh-z\left[0\right] $$](A456962_1_En_5_Chapter_Equ46.gif)

(5-46)

![$$ \mathbf{V}\mathbf{0}\mathbf{h}=a\widehat{\mathbf{i}}+b\widehat{\mathbf{j}}+c\widehat{\mathbf{k}} $$](img/A456962_1_En_5_Chapter_Equ47.gif)

(5-47)

![A456962_1_En_5_Fig2_HTML.jpg](img/A456962_1_En_5_Fig2_HTML.jpg)

图 5-2

Out-of-bounds geometry

为了找到答案，你把 `V0h` 投影到 03 方向。要做到这一点，你需要 `V0h` 与:

![$$ up=a\cdotp ux+b\cdotp uy+c\cdotp uz $$](img/A456962_1_En_5_Chapter_Equ48.gif)

(5-48)的点积

求 `vp`，你取 `V0h` 与![$$ \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq7.gif) :

![$$ vp=a\cdotp vx+b\cdotp vy+c\cdotp vz $$](img/A456962_1_En_5_Chapter_Equ49.gif)

(5-49)的点积

如果你认为从 4 到 5 的线是有限的，你可以测试它是否足够长到平面。从图 5-1 、

、![$$ a= xh-x\left[4\right] $$](A456962_1_En_5_Chapter_Equ50.gif)、

、

、![$$ b= yh-y\left[4\right] $$](A456962_1_En_5_Chapter_Equ51.gif)、

、【5-51】、![$$ c= zh-z\left[4\right] $$](A456962_1_En_5_Chapter_Equ52.gif)、、【5-52】、

、

、【5-53】如果 `Q45 < Qh` 线太短，没有命中

所有这些都被合并到清单 5-1 中，该清单与第三章中的清单 3-5 具有相同的结构，尽管一些功能和操作被改变了。在该程序中，旋转方向和旋转量通过键盘输入。轮换是相加的；例如，如果系统首先旋转 `Rx=40` 度，然后旋转 `Rx=10` 度，则总角度为 50 度。`Ry` 和 `Rz` 的操作类似。

清单 5-1 中的一些数据是硬连接的，例如矩形平面和与之相交的直线的定义。它们显示在第 18–20 行的列表中。每个列表中有六个元素，编号为`[0]-[5]`: `[0]-[3]`是平面的四个角，而`[4]`和`[5]`是直线的起点和终点。它们与图 5-1 和 5-2 中的图相配合。要修改平面和直线，只需在列表中输入新的数字。例如，项目`[5]`是该行的结尾。要在+y 方向下拉，增加 `y[5]`。列表中的数字是相对于旋转中心(`xc`，`yc`，`zc`)的局部坐标，旋转中心位于平面的中心。第 14-16 行显示了这些值。

定义一个平面只需要三个点。这里你有一个四角矩形平面。如果您改变平面的角坐标，请确保它们位于同一平面。最简单的方法是从位于或平行于其中一个坐标平面的平面开始。稍后可以将其旋转出该坐标平面。在第 19 行，`y` 列表的前四个元素都是零。它描述了一个在 `y=0` 时平行于 `x`，`z` 平面的平面。此外，如果改变`[x]`或`[z]`列表，请确保平面保持矩形，因为在此分析中，命中点的计算假设是这样的。

围绕坐标方向旋转坐标的旋转函数 `rotx`、`roty` 和 `rotz` 包含在第 28-35 行中。它们与先前程序中使用的相同，因此没有列出。

线 45 在线与平面相交的命中点(`xhg`，`yhg`)处画出一个点。如果命中点位于平面的边界内，则圆点的颜色为红色；如果在外面，它就是蓝色的。如果从`[4]`到`[5]`的线太短，并且从未到达平面，则颜色变为绿色，并且在线的末端`[5]`处放置一个点。这如图 5-5 所示。命中点的计算由函数 `hitpoint(x，y，z)` 执行，该函数从第 53 行开始。该程序遵循上述方程 5-1 至 5-49 中的分析，应该是不言自明的。

数据输入发生在行 154-166。这类似于清单 3-5 。输出样本如图 5-3 、 5-4 和 5-5 所示。参数包含在标题中。

![A456962_1_En_5_Fig5_HTML.jpg](img/A456962_1_En_5_Fig5_HTML.jpg)

图 5-5

Example of a line too short, in which case a green dot appears at coordinate `[5]`: `x[4]=-40`, `y[4]=-20`, `z[4]=15`, `x[5]=-20`, `y[5]=-10`, `z[5]=0`, `Rx=30°`, `Ry=45°`, `Rz°=20`

![A456962_1_En_5_Fig4_HTML.jpg](img/A456962_1_En_5_Fig4_HTML.jpg)

图 5-4

Line intersecting the plane defined by a rectangle. The hit point lies outside the rectangle’s boundaries: `y[5]=-5`, `Rx=45°`, `Ry=45°`, `Rz°=20`.

![A456962_1_En_5_Fig3_HTML.jpg](img/A456962_1_En_5_Fig3_HTML.jpg)

图 5-3

Line intersecting the plane defined by a rectangle. The hit point lies within the plane’s boundaries: `y[5]=+5`, `Rx=45°`, `Ry=45°`, `Rz°=20`

```py
"""
LRP
"""

import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

# fill lists with starting coordinates
xg = []
yg = []
zg = []

xc = 80  # center coordinates
yc = 40
zc = 40

x = [-40, -40, 40, 40, -40, 50]  # system (plane and line geometry)
y = [0, 0, 0, 0, -20, 3]
z = [-10, 10, 10, -10, 15, -10]

for i in range(len(x)):
    xg.append(x[i] + xc)
    yg.append(y[i] + yc)
    zg.append(z[i] + zc)

# define rotation functions
def rotx(xc, yc, zc, xp, yp, zp, Rx):
    (same as in prior programs)

def roty(xc, yc, zc, xp, yp, zp, Ry):
    (same as in prior programs)

def rotz(xc, yc, zc, xp, yp, zp, Rz):
    (same as in prior programs)

# plot plane, line and hit point
def plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor):
    plt.plot([xg[0], xg[1]], [yg[0], yg[1]], color='k')  # plot plane
    plt.plot([xg[1], xg[2]], [yg[1], yg[2]], color='k')
    plt.plot([xg[2], xg[3]], [yg[2], yg[3]], color='k')
    plt.plot([xg[3], xg[0]], [yg[3], yg[0]], color='k')
    plt.plot([xg[4], xg[5]], [yg[4], yg[5]], color='b')  # plot line

    if hitcolor == "g":  # plot hit point at [5]
        plot.scatter(xg[5], yg[5], s=20, color=hitcolor)
    else:  # plot hit point at h
        plt.scatter(xhg, yhg, s=20, color=hitcolor)

    plt.axis([0, 150, 100, 0])  # replot axes and grid
    plt.axis('on')
    plt.grid(False)
    plt.show()  # plot latest rotation

# find hit point coordinates and color
def hitpoint(x, y, z):
    a = x[5] - x[4]
    b = y[5] - y[4]
    c = z[5] - z[4]
    Q45 = sqrt(a*a + b*b + c*c)  # distance point 4 to 5

    lx = a / Q45  # unit vector components point 4 to 5
    ly = b / Q45
    lz = c / Q45

    a = x[3] - x[0]
    b = y[3] - y[0]
    c = z[3] - z[0]
    Q03 = sqrt(a*a + b*b + c*c)  # distance 0 to 3

    ux = a / Q03  # unit vector 0 to 3
    uy = b / Q03
    uz = c / Q03

    a = x[1] - x[0]
    b = y[1] - y[0]
    c = z[1] - z[0]
    Q01 = sqrt(a*a + b*b + c*c)  # distance 0 to 1

    vx = a / Q01  # unit vector 0 to 1
    vy = b / Q01
    vz = c / Q01

    nx = uy*vz - uz*vy  # normal unit vector
    ny = uz*vx - ux*vz
    nz = ux*vy - uy*vx

    vx1b = x[4] - x[0]  # vector components 0 to 4
    vy1b = y[4] - y[0]
    vz1b = z[4] - z[0]

    Qn = (vx1b*nx + vy1b*ny + vz1b*nz)  # perpendicular distance 4 to plane

    cosp = lx*nx + ly*ny + lz*nz  # cos of angle p
    Qh = abs(Qn / cosp)  # distance 4 to hit point

    xh = x[4] + Qh*lx  # hit point coordinates
    yh = y[4] + Qh*ly
    zh = z[4] + Qh*lz

    xhg = xh + xc  # global hit point coordinates
    yhg = yh + yc
    zhg = zh + zc

    # out of bounds check
    a = xh - x[0]  # components of vector V0h
    b = yh - y[0]
    c = zh - z[0]

    up = a*ux + b*uy + c*uz  # dot products
    vp = a*vx + b*vy + c*vz

    hitcolor = 'r'  # if inbounds plot red hit point
    if up < 0:  # change color to blue if hit point out of bounds
        hitcolor = 'b'

    if up > Q03:
        hitcolor = 'b'

    if vp < 0:
        hitcolor = 'b'

    if vp > Q01:
        hitcolor = 'b'

    a = x[5] - x[4]
    b = y[5] - y[4]
    c = z[5] - z[4]
    Q45 = sqrt(a*a + b*b + c*c)

    if Q45 < Qh:
        hitcolor = 'g'

    return xh, yh, xhg, yhg, hitcolor

# transform coordinates and plot
def plotx(xc, yc, zc, Rx):  # transform & plot Rx system
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotx(xc, yc, zc, x[i], y[i], z[i], Rx)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)  # returns xh, yh, xhg, yhg

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)  # plot

def ploty(xc, yc, zc, Ry):  # transform & plot Ry system
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = roty(xc, yc, zc, x[i], y[i], z[i], Ry)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

def plotz(xc, yc, zc, Rz):  # transform & plot Rz system
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotz(xc, yc, zc, x[i], y[i], z[i], Rz)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

# input data and plot system
while True:
    axis = input('x, y or z?: ')  # input axis of rotation (lower case)
    if axis == 'x':  # if x axis
        Rx = radians(float(input('Rx Degrees?: ')))  # input degrees
        plotx(xc, yc, zc, Rx)  # call function plotx
    if axis == 'y':
        Ry = radians(float(input('Ry Degrees?: ')))  # input degrees
        ploty(xc, yc, zc, Ry)
    if axis == 'z':
        Rz = radians(float(input('Rz Degrees?: ')))  # input degrees
        plotz(xc, yc, zc, Rz)
    if axis == "":
        break  # quit the program
Listing 5-1 Program LRP
```

## 5.2 与三角形平面相交的直线

几乎任何平面都可以由一组三角形平面构成，而曲面可以用三角形来近似，因此我们对三角形平面感兴趣。

图 5-6 显示了一条线与一个三角形平面相交的几何图形。清单 5-3 中使用的算法与清单 5-1 中使用的算法基本相同。一个区别是列表的长度当然更短，因为三角形少了一个角。另一个原因是对命中点是在三角形内还是在三角形外的检查是不同的。

在继续列出 5-3 之前，你将开发一个简单的方法来确定一个命中点是在三角形内还是在三角形外。图 5-7 显示了用于越界计算的几何图形。列表 5-2 产生如图 5-8 所示的输出，并修改定义点 3 坐标的列表，如图 5-9 所示。在图 5-8 中，击球出界；在图 5-9 中，它在三角形内。

![A456962_1_En_5_Fig6_HTML.jpg](img/A456962_1_En_5_Fig6_HTML.jpg)

图 5-6

Geometry of a line intersecting a triangular plane

图 5-7 显示了三个三角形:由点 0、1 和 2 定义的黑色三角形是基础三角形，也就是你所关心的三角形。它的面积为 a。由点 0、1 和 3(命中点)定义的三角形的面积为 A1。点 0、3 和 2 之间的第三个三角形的面积为 A2。很容易看出，如果 A1+A2 > A，命中点出界；如果 A1+A2 < A，则在界内。如果你能计算出三个三角形的面积，你将有一个简单的方法来确定命中点是在基本三角形之内还是之外。为此，你依靠一个简单的表达式来确定三角形的面积:

![$$ s=\left(a+b+c\right)/2 $$](img/A456962_1_En_5_Chapter_Equ54.gif)

【5-54】

![$$ A=\sqrt{s\left(s-a\right)\kern0.1em \left(s-b\right)\kern0.1em \left(s-c\right)} $$](img/A456962_1_En_5_Chapter_Equ55.gif)

【5-55】其中 A、b 和 c 是三角形三条边的长度，A 是它的面积。这就是众所周知的赫伦公式，以亚历山大的英雄命名，他是一位大约公元 10-70 年的希腊工程师和数学家。

这种关系在清单 5-2 和随后的清单 5-3 中使用。在清单 5-2 中，程序的大部分都与评估图 5-7 中所示线条的长度有关。然后使用 Heron 公式计算三个区域:A、A1 和 A2。清单 5-2 的第 114-117 行决定命中点是在基本三角形的内部还是外部。它产生图 5-8 。程序 THT2(未显示)与 THT1(列表 5-2 )相同，但调整了列表，将命中点放在三角形内。产生图 5-9 。调整后的列表包括

```
x=[40，30，80，55]
y=[60，10，60，45]
z=[0，0，0，0]
```

从这些列表中可以看到，生命值被移到了(55，45，0)。

![A456962_1_En_5_Fig9_HTML.jpg](img/A456962_1_En_5_Fig9_HTML.jpg)

图 5-9

In bounds, hit produced by modified Listing 5-2

![A456962_1_En_5_Fig8_HTML.jpg](img/A456962_1_En_5_Fig8_HTML.jpg)

图 5-8

Out of bounds, no hit produced by Listing 5-2

![A456962_1_En_5_Fig7_HTML.jpg](img/A456962_1_En_5_Fig7_HTML.jpg)

图 5-7

Model for out-of-bounds test

```markdown
# THT1

```py
"""
THT1
"""

import matplotlib.pyplot as plt
import numpy as np
from math import sin, cos, radians, sqrt

plt.axis([0,150,100,0])

plt.axis('on')
plt.grid(True)

x=[40,30,80,75] #———plane
y=[60,10,60,40]
z=[0,0,0,0]

plt.plot([x[0],x[1]],[y[0],y[1]],color='k') #——plot plane A
plt.plot([x[1],x[2]],[y[1],y[2]],color='k')
plt.plot([x[2],x[0]],[y[2],y[0]],color='k')
plt.scatter(x[3],y[3],s=20,color='r')

plt.plot([x[0],x[3]],[y[0],y[3]],linestyle=':',color='r') #plot planes
plt.plot([x[1],x[3]],[y[1],y[3]],linestyle=':',color='r')
plt.plot([x[2],x[3]],[y[2],y[3]],linestyle=':',color='r')

plt.text(35,63,'0') #——label corners
plt.text(25,10,'1')
plt.text(83,63,'2')
plt.text(x[3]+2,y[3],'3')

a=x[1]-x[0] #——calculate dimensions
b=y[1]-y[0]
c=z[1]-z[0]
Q01=sqrt(a*a+b*b+c*c)

a=x[2]-x[1]
b=y[2]-y[1]
c=z[2]-z[1]
Q12=sqrt(a*a+b*b+c*c)

a=x[2]-x[0]
b=y[2]-y[0]
c=z[2]-z[0]
Q02=sqrt(a*a+b*b+c*c)

a=x[1]-x[3]
b=y[1]-y[3]
c=z[1]=z[3]
Q13=sqrt(a*a+b*b+c*c)

a=x[2]-x[3]
b=y[2]-y[3]
c=z[2]-z[3]
Q23=sqrt(a*a+b*b+c*c)

a=x[0]-x[3]
b=y[0]-y[3]
c=z[0]-z[3]
Q03=sqrt(a*a+b*b+c*c)

s=(Q01+Q12+Q02)/2 #——calculate areas A, A1 and A2
A=sqrt(s*(s-Q01)*(s-Q12)*(s-Q02))

s1=(Q01+Q03+Q13)/2
A1=sqrt(s1*(s1-Q01)*(s1-Q03)*(s1-Q13))

s2=(Q02+Q23+Q03)/2
A2=sqrt(s2*(s2-Q02 )*(s2-Q23)*(s2-Q03))

plt.arrow(70,55,10,15,linewidth=.5,color='grey') #——label area A
plt.text(82,73,'A',color='k')

plt.text(100,40,'A=') #——plot output
dle='%7.0f'%  (A)
dls=str(dle)
plt.text(105,40,dls)

plt.text(100,45,'A1=',color='r')
dle='%7.0f'% (A1)
dls=str(dle)
plt.text(105,45,dls)

plt.text(100,50,'A2=',color='r')
dle='%7.0f'% (A2)
dls=str(dle)
plt.text(105,50,dls)

plt.text(91,55,'A1+A2=',color='r')
dle='%7.0f'%  (A1+A2)
dls=str(dle)
plt.text(106,55,dls)

plt.text(100,40,'A=')
dle='%7.0f'%  (A)
dls=str(dle)
plt.text(105,40,dls)

plt.text(100,45,'A1=',color='r')
dle='%7.0f'% (A1)
dls=str(dle)
plt.text(105,45,dls)

plt.text(100,50,'A2=',color='r')
dle='%7.0f'% (A2)
dls=str(dle)
plt.text(105,50,dls)

plt.text(91,55,'A1+A2=',color='r')
dle="%7.0f'% (A1+A2)
dls=str(dle)
plt.text(106,55,dls)

if A1+A2 > A:
     plt.text(100,63,'OUT, NO HIT')
else:
     plt.text(100,63,'IN, HIT')

plt.show()
```

**Listing 5-2** Program `THT1`

清单 5-3 描绘了一条线和一个三角形之间的点击点。它与清单 5-1 相似，除了它使用上面开发的内部或外部测试。输出示例如图 5-10 、 5-11 和 5-12 所示。值得注意的一个区别是单位矢量 $\widehat{\mathbf{n}}$ 的计算，它垂直于三角形的平面。在清单 5-1 中，这是通过取 $\widehat{\mathbf{u}}$ 与 $\widehat{\mathbf{v}}$ 的叉积找到的。由于 $\widehat{\mathbf{u}}$ 和 $\widehat{\mathbf{v}}$ 之间的角度为 90°，这产生了一个垂直于两者的单位矢量，这意味着垂直于平面，并且大小为 1。这是因为 $\left|\widehat{\mathbf{u}}\times \widehat{\mathbf{v}}\right|=\left|\widehat{\mathbf{u}}\right|\kern0.1em \left|\widehat{\mathbf{v}}\right|\kern0.1em \sin \left(\alpha \right)$ 中 $\alpha$ 是 $\widehat{\mathbf{u}}$ 和 $\widehat{\mathbf{v}}$ 之间的角度。当 $\alpha$ 等于 90°时，$\left|\widehat{\mathbf{u}}\times \widehat{\mathbf{v}}\right|=(1)(1)(1)=1$。

![A456962_1_En_5_Fig12_HTML.jpg](img/A456962_1_En_5_Fig12_HTML.jpg)

**图 5-12** Line too short, no hit. `x[3]=-40`, `x[4]=-10`, `y[3]=-20`, `y[4]=-5`, `z[3]=15`, `z[4]=0`, `Rx=0`, `Ry=0`, `Rz=0` (produced by Listing 5-3)

![A456962_1_En_5_Fig11_HTML.jpg](img/A456962_1_En_5_Fig11_HTML.jpg)

**图 5-11** Out-of-bounds hit. `x[3]=-60`, `x[4]=40`, `y[3]=-20`, `y[4]=5`, `z[3]=15`, `z[4]=0`, `Rx=-90`, `Ry=45`, `Rz=20` (produced by Listing 5-3)

![A456962_1_En_5_Fig10_HTML.jpg](img/A456962_1_En_5_Fig10_HTML.jpg)

**图 5-10** In-bounds hit. `x[3]=-60`, `x[4]=70`, `y[3]=-20`, `y[4]=20`, `z[3]=15`, `z[4]=0`, `Rx=-90`, `Ry=45`, `Rz=20` (produced by Listing 5-3)
```

然而，对于一般的非直角三角形，角度不是 90°，因此由叉积产生的向量虽然垂直于平面，但不具有值 1；换句话说，它不是一个单位向量。第 88 行和第 91 行之间的算法通过规范化 $\widehat{\mathbf{n}}$ 的组件来进行修正。这是通过将它们除以 $\widehat{\mathbf{n}}$ 的幅度来实现的。在第 88 行，`magn` 是矢量分量归一化之前 $\widehat{\mathbf{n}}$ 的大小。根据角度 `α`，其值将在 0 和 1 之间。将 $\widehat{\mathbf{n}}$ 的每个分量除以 `magn`，使 $\widehat{\mathbf{n}}$ 成为一个单位向量。

```py
"""
LTP
"""

import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

#——————————————fill lists with starting coordinates
xg = []
yg = []
zg = []

xc = 80  #————————center coordinates
yc = 40
zc = 40

x = [-10, -30, 20, -40, -10]
y = [0, 0, 0, -20, -5]
z = [0, 30, 0, 15, 0]

for i in range(len(x)):
    xg.append(x[i] + xc)
    yg.append(y[i] + yc)
    zg.append(z[i] + zc)

#—————————————————–define rotation functions
def rotx(xc, yc, zc, xp, yp, zp, Rx):
    (same as in prior programs)

def roty(xc, yc, zc, xp, yp, zp, Ry):
    (same as in prior programs)

def rotz(xc, yc, zc, xp, yp, zp, Rz):
    (same as in prior programs)

#———————————————-define system plotting functions
def plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor):
    plt.plot([xg[0], xg[1]], [yg[0], yg[1]], color='k')  #—————plot plane
    plt.plot([xg[1], xg[2]], [yg[1], yg[2]], color='k')
    plt.plot([xg[2], xg[0]], [yg[2], yg[0]], color='k')
    plt.plot([xg[3], xg[4]], [yg[3], yg[4]], color='g')  #———plot line
    plt.scatter(xc, yc, s=10, color='k')  #———plot center of rotation

    if hitcolor == 'g':
        plt.scatter(xg[4], yg[4], s=20, color=hitcolor)
    else:
        plt.scatter(xhg, yhg, s=20, color=hitcolor)  #——————plot hit point

    plt.axis([0, 150, 100, 0])  #———replot axes and grid
    plt.axis('on')
    plt.grid(True)
    plt.show()  #———plot latest rotation

#————————————-calculate hit point coordinates and color
def hitpoint(x, y, z):
    a = x[4] - x[3]
    b = y[4] - y[3]
    c = z[4] - z[3]
    Q34 = sqrt(a*a + b*b + c*c)  #———distance point 3 to 4

    lx = a / Q34  #———unit vector components point 3 to 4
    ly = b / Q34
    lz = c / Q34

    a = x[2] - x[0]
    b = y[2] - y[0]
    c = z[2] - z[0]
    Q02 = sqrt(a*a + b*b + c*c)  #———distance 0 to 3

    ux = a / Q02  #———unit vector 0 to 3
    uy = b / Q02
    uz = c / Q02

    a = x[1] - x[0]
    b = y[1] - y[0]
    c = z[1] - z[0]
    Q01 = sqrt(a*a + b*b + c*c)  #———distance 0 to 1

    vx = a / Q01  #———unit vector 0 to 1
    vy = b / Q01
    vz = c / Q01

    nx = uy*vz - uz*vy  #———normal unit vector
    ny = uz*vx - ux*vz
    nz = ux*vy - uy*vx
    #——————————–correct magnitude of unit vector ^n
    magn = sqrt(nx*nx + ny*ny + nz*nz)
    nx = nx / magn
    ny = ny / magn
    nz = nz / magn
    #——————————————————————
    a = x[3] - x[0]  #———vector components 0 to 3
    b = y[3] - y[0]
    c = z[3] - z[0]

    Qn = (a*nx + b*ny + c*nz)  #———perpendicular distance 3 to plane

    cosp = lx*nx + ly*ny + lz*nz  #———cos of angle p
    Qh = abs(Qn / cosp)  #———distance 4 to hit point

    xh = x[3] + Qh*lx  #———hit point coordinates
    yh = y[3] + Qh*ly
    zh = z[3] + Qh*lz

    xhg = xh + xc  #———global hit point coordinates
    yhg = yh + yc
    zhg = zh + zc

    #————————————————————out of bounds check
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

    s = (Q01 + Q12 + Q02) / 2  #—area A
    A = sqrt(s * (s - Q01) * (s - Q12) * (s - Q02))

    s1 = (Q01 + Q0h + Q1h) / 2  #———area A1
    A1 = sqrt(s1 * (s1 - Q01) * (s1 - Q0h) * (s1 - Q1h))

    s2 = (Q02 + Q2h + Q0h) / 2  #—area A2
    A2 = sqrt(s2 * (s2 - Q02) * (s2 - Q2h) * (s2 - Q0h))

    hitcolor = 'r'  #———if within bounds plot red hit point

    if A1 + A2 > A:  #———if out of bounds plot blue hit point
        hitcolor = 'b'

    a = x[4] - x[3]
    b = y[4] - y[3]
    c = z[4] - z[3]
    Q34 = sqrt(a*a + b*b + c*c)

    if Q34 < Qh:  #———if line too short plot green at end of line
        hitcolor = 'g'

    return xh, yh, xhg, yhg, hitcolor

#————————————————transform coordinates and plot
def plotx(xc, yc, zc, Rx):  #———transform & plot Rx system
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotx(xc, yc, zc, x[i], y[i], z[i], Rx)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)  #———returns xh, yh, xhg, yhg

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)  #———plot plane, line, hit point

def ploty(xc, yc, zc, Ry):  #———transform & plot Ry system
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = roty(xc, yc, zc, x[i], y[i], z[i], Ry)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

def plotz(xc, yc, zc, Rz):  #———transform & plot Rz system
    for i in range(len(x)):
        [xg[i], yg[i], zg[i]] = rotz(xc, yc, zc, x[i], y[i], z[i], Rz)
        [x[i], y[i], z[i]] = [xg[i] - xc, yg[i] - yc, zg[i] - zc]

    xh, yh, xhg, yhg, hitcolor = hitpoint(x, y, z)

    plotsystem(xg, yg, zg, xh, yh, xhg, yhg, hitcolor)

#——————————————————input data and plot system
while True:
    axis = input('x, y or z?: ')  #———input axis of rotation (lower case)
    if axis == 'x':  #—if x axis
        Rx = radians(float(input('Rx Degrees?: ')))  #———input degrees of rotation
        plotx(xc, yc, zc, Rx)  #–call function plotx
    if axis == 'y':
        Ry = radians(float(input('Ry Degrees?: ')))  #———input degrees of rotation
        ploty(xc, yc, zc, Ry)
    if axis == 'z':
        Rz = radians(float(input('Rz Degrees?: ')))  #———input degrees of rotation
        plotz(xc, yc, zc, Rz)
    if axis == "":
        break  #———quit the program

Listing 5-3 Program LTP
```

## 5.3 与圆相交的线

确定与圆平面相交的直线的命中点是否在圆内是微不足道的。如图 5-13 所示，如果圆心到命中点的距离大于圆的半径，则位于圆外:

如果 `rh > r` 未命中

![A456962_1_En_5_Fig13_HTML.jpg](img/A456962_1_En_5_Fig13_HTML.jpg)

图 5-13

Model for out-of-bounds test for a circle

我们不会写一个单独的程序来演示这一点。您应该能够通过修改清单 5-1 或清单 5-3 来自己完成这项工作。只需用定义圆的周长和线坐标的点填充 `x[ ]`、`y[ ]`、`z[ ]`，并修改函数 `plotsystem` 和 `hitpoint`。

## 5.4 与扇形相交的直线

在本节中，您将开发一个程序来确定与圆的扇形平面相交的直线的命中点是在扇形内部还是外部。图 5-14 所示为扇形。它的圆心在 0 点，半径为 `r`，命中点在 3 点。`rh` 是从 0 到击中点的距离。你的目标是确定命中点是在扇区内还是扇区外。(我们不会在这里开发一个完整的三维程序；您将看到内部或外部算法是如何工作的。)它可以很容易地合并到前面的任何程序中，比如清单 5-3 。

![A456962_1_En_5_Fig14_HTML.jpg](img/A456962_1_En_5_Fig14_HTML.jpg)

图 5-14

Model for determining whether a line intersecting a circular sector is in or out of bounds. 3=hit point.

点 0 处有五个单位向量:③从 0 到 2 的点；![$$ \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq18.gif)从 0 到 1 分；和ĥ从 0 到 3 的生命值。![$$ \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_IEq19.gif)是垂直于扇形平面的单位矢量。因为它向上指向平面外，所以没有显示。![$$ \widehat{\mathbf{u}}\times \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_IEq20.gif)是③与![$$ \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_IEq21.gif)叉积的结果；![$$ \widehat{\mathbf{n}}\times \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq22.gif)来自![$$ \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_IEq23.gif)和![$$ \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq24.gif)的叉积。

您的策略是首先确定 `Rh>r`，在这种情况下，命中点在径向方向的扇区之外。然后你拿ĥ和![$$ \widehat{\mathbf{u}}\times \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_IEq25.gif)的点积。如果结果是肯定的，则命中点在 0-2 侧的扇区之外。然后你拿ĥ和![$$ \widehat{\mathbf{n}}\times \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq26.gif)的点积。如果为正，则命中点在 0-1 侧出界。

在清单 5-4 中，第 14-16 行的列表中定义了局部坐标(相对于点 0)。列表中的最后一个元素定义了命中点(点 3)的坐标。第 18-20 行中的 `xc`、`yc` 和 `zc` 是点 0 的全局坐标。命中测试算法从第 23 行开始。基于前面的讨论，大部分应该是不言自明的。请注意第 52-58 行。这就是法向矢量![$$ \widehat{\mathbf{n}} $$](img/A456962_1_En_5_Chapter_IEq27.gif)的计算方法，它是通过取与![$$ \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq28.gif)的叉积。如前所述，只有当和![$$ \widehat{\mathbf{v}} $$](img/A456962_1_En_5_Chapter_IEq29.gif)相互垂直时，才会产生一个单位矢量(大小为 1)。由于在一般扇区中它们之间的角度不一定是 90 度，所以矢量必须被归一化。发生在第 55-58 行。与ĥ的点积发生在第 64 行，与ĥ的点积发生在第 70 行。第 72 行假设命中颜色是红色，这意味着命中在扇区内。如果 `A` 为正，则它位于扇区之外，在这种情况下，第 74 行中的命中颜色变为蓝色。第 76 行和第 77 行对扇区的另一侧执行相同的测试。第 79 行和第 80 行检查在径向方向上位于扇区外部的命中点。图 5-15 和 5-16 显示了两次样品运行。你可以通过改变第 14-15 行列表中第 3 点的坐标来移动生命值。您只需更改击中点的 `x` 和 `y` 坐标，因为它被假定位于 `z=0` 平面上，就像扇形一样。

![A456962_1_En_5_Fig16_HTML.jpg](img/A456962_1_En_5_Fig16_HTML.jpg)

图 5-16

In-bounds or out-of-bounds test produced by Listing 5-4: red=in, blue=out

![A456962_1_En_5_Fig15_HTML.jpg](img/A456962_1_En_5_Fig15_HTML.jpg)

图 5-15

In-bounds or out-of-bounds test produced by Listing 5-4: red=in, blue=out

## 5.5 与球体相交的线

清单 5-5 的输出图 5-17 ，显示了一条与球体相交的线。入口点和出口点显示为红色。图 5-18 为清单 5-5 使用的型号。这条线从 B 开始，到 e 结束。

![A456962_1_En_5_Fig18_HTML.jpg](img/A456962_1_En_5_Fig18_HTML.jpg)

图 5-18

Model for a line intersecting a sphere

![A456962_1_En_5_Fig17_HTML.jpg](img/A456962_1_En_5_Fig17_HTML.jpg)

图 5-17

Line intersecting a sphere, produced by Listing 5-5

要找到入口撞击点，从 B 开始，沿着直线向 e 逐渐移动点 p。在每一步，计算 `Qpc`，即 p 和 c 之间的距离。如果 `Qpc` 小于或等于球体的半径 `rs`，则表示您已经接触到球体，并绘制出红点。你继续沿着球内的线移动 p，不画任何东西(你可以画一条虚线)，一边移动一边计算 `Qpc`，直到 `Qpc` 等于或大于 `rs`。在这一点上，p 离开球体，并绘制另一个红点。p 继续沿着 E 线移动，一路上画出黑点。您可以像以前的程序那样使用短线段，而不是用点画线。

要沿线移动 p，您需要使用参数 t，它是 B 到 p 的距离。要获得 p 的坐标，您需要构造单位向量，它沿线指向

![$$ a= xe- xb $$](img/A456962_1_En_5_Chapter_Equ56.gif)

【5-56】

![$$ b= ye- yb $$](img/A456962_1_En_5_Chapter_Equ57.gif)

【5-57】

![$$ c= ze- zb $$](img/A456962_1_En_5_Chapter_Equ58.gif)

【5-58】

![$$ Qbe=\sqrt{a²+{b}²+{c}²} $$](img/A456962_1_En_5_Chapter_Equ59.gif)

【5-59】

![$$ ux=a/ Qbe $$](img/A456962_1_En_5_Chapter_Equ60.gif)

【5-60】

![$$ uy=b/ Qbe $$](img/A456962_1_En_5_Chapter_Equ61.gif)

【5-66】p 的坐标是这样的

![$$ xp= xb+ uxt $$](img/A456962_1_En_5_Chapter_Equ63.gif)

(5-63)

![$$ yp= yb+ uyt $$](img/A456962_1_En_5_Chapter_Equ64.gif)

(5-64)

![$$ zp= zb+ uzt $$](img/A456962_1_En_5_Chapter_Equ65.gif)

(5-65)

`Qpc` 很容易确定:

![$$ a= xc- xp $$](img/A456962_1_En_5_Chapter_Equ66.gif)

(5-66)

![$$ b= yc- yp $$](img/A456962_1_En_5_Chapter_Equ67.gif)

(5-67)

![$$ c= zc- zp $$](img/A456962_1_En_5_Chapter_Equ68.gif)

(5-68)

![$$ Qpc=\sqrt{a²+{b}²+{c}²} $$](img/A456962_1_En_5_Chapter_Equ69.gif)

(5-69)

在清单 5-5 中，球体的中心坐标设置在第 18-20 行。球体由经度(垂直)线和纬度(水平)线组成。第 10-16 行中的列表包含经度的局部和全局坐标。这些列表的初始填充发生在第 25-38 行，它们在 `z=0` 平面上创建了一个半圆。如图 5-19 所示，点 p 位于圆周上坐标 `xp`，`yp`，`zp` 处，其中

![$$ xp= rs\kern0.1em \mathit{\cos}\left(\phi \right) $$](img/A456962_1_En_5_Chapter_Equ70.gif)

(5-70)

```py
"""
LCSTEST
"""

import matplotlib.pyplot as plt
import numpy as np
from math import sin, cos, radians, degrees, sqrt, acos

plt.axis([0,150,100,0])

plt.axis('on')
plt.grid(True)

x=[0,20,40,5]
y=[0,-35,0,-25]
z=[0,0,0,0]

xc=40
yc=60
zc=0

#——————————————hit test
a=x[3]-x[0]
b=y[3]-y[0]
c=z[3]-z[0]
rh=sqrt(a*a+b*b+c*c)

a=x[3]-x[0]
b=y[3]-y[0]
c=z[3]-z[0]
Q0h=sqrt(a*a+b*b+c*c)
hx=a/Q0h #———unit vector 0 to hit point
hy=b/Q0h
hz=c/Q0h

a=x[2]-x[0]
b=y[2]-y[0]
c=z[2]-z[0]
Q02=sqrt(a*a+b*b+c*c)
ux=a/Q02 #———unit vector 0 to 3
uy=b/Q02
uz=c/Q02

a=x[1]-x[0]
b=y[1]-y[0]
c=z[1]-z[0]
Q01=sqrt(a*a+b*b+c*c)
vx=a/Q01 #———unit vector 0 to 1
vy=b/Q01
vz=c/Q01

a=uy*vz-uz*vy #———vector uˆxvˆ normal to plane
b=uz*vx-ux*vz
c=ux*vy-uy*vx
Quxv=sqrt(a*a*b*b+c*c) #———normalize uˆxvˆ
nx=a/Quxv
ny=b/Quxv
nz=c/Quxv

uxnx=uy*nz-uz*ny #———unit vector uˆxvˆ
uxny=uz*nx-ux*nz
uxnz=ux*ny-uy*nx

A=uxnx*hx+uxny*hy+uxnz*hz #———dot product uˆxvˆ with hˆ

nxvx=ny*vz-nz*vy #———unit vector uˆxvˆ
nxvy=nz*vx-nx*vz
nxvz=nx*vy-ny*vx

B=nxvx*hx+nxvy*hy+nxvz*hz #———dot product uˆxvˆ with hˆ

hitcolor='r'
if A>0:  #—out
     hitcolor='b'

if B>0: #—out
     hitcolor='b'

if rh>r: #—out
    hitcolor='b'

plt.scatter(x[3]+xc,y[3]+yc,s=20,color=hitcolor)

#————————————-plot   arc
r=40
phi1=0
phi2=-radians(60)
dphi=(phi2-phi1)/180
xlast=xc+r
ylast=yc+0
for phi in np.arange(phi1,phi2,dphi):
    x=xc+r*cos(phi)
    y=yc+r*sin(phi)
    plt.plot([xlast,x],[ylast,y],color='k')
    xlast=x
    ylast=y


#————————————-labels
print('rh=',rh)
print('r=',r)
plt.arrow(xc,yc,40,0)
plt.arrow(xc,yc,20,-35,linewidth=.5,color='k')
plt.text(33,61,'0')
plt.text(52,27,'1')
plt.text(82,65,'2')

plt.show()
```

Listing 5-4 Program LCSTEST

![$$ yp= rs\kern0.1em \mathit{\sin}\left(\phi \right) $$](img/A456962_1_En_5_Chapter_Equ71.gif)

(5-71)

![$$ zp=0 $$](img/A456962_1_En_5_Chapter_Equ72.gif)

(5-72)

它们被设置在第 30-32 行。`ϕ`是围绕 `z` 方向的角度。从-90 到+90 运行。你不需要经度的后半部分，所以它们不会被标绘。这个半圆将围绕 `y` 方向旋转，以创建椭圆形经度。它们相隔 10 个<sup>如 74 行中设定的 ??。因为它们只绕 `y` 方向旋转，所以程序只包含旋转函数 `roty`:在这个模型中不需要 `rotx` 和 `rotz`。经度的绘制发生在第 72-77 行。</sup>

纬度绘制在 80-97 行。图 5-21 显示了球体在 `x`，`y` 平面内的前视图。每个纬度本质上是一个半径为 `R1` 的圆，其中

![$$ xl= rs\kern0.1em \mathit{\cos}\left(\phi \right) $$](img/A456962_1_En_5_Chapter_Equ73.gif)

(5-73)

这是在程序的第 89 行计算的。从前面看，纬度显示为一条直线，因为在这个程序中您没有旋转球体。

从第 88 行开始的`ϕ`循环以 10 的增量将`ϕ`从-90 调整到+ 90 。每增加一次，就绘制一个新的纬度。其半径由上面的公式 5-73 给出。从第 92 行开始的`α`循环以 10 的增量从`α=0` 到 180 扫过圆形纬度的正面。图 5-22 对此进行了说明，该图显示了从 `x`、`z` 平面向下看的俯视图。

![A456962_1_En_5_Fig22_HTML.jpg](img/A456962_1_En_5_Fig22_HTML.jpg)

图 5-22

Sphere latitude - x,z view

![A456962_1_En_5_Fig21_HTML.jpg](img/A456962_1_En_5_Fig21_HTML.jpg)

图 5-21

Sphere latitude - x,y view

![A456962_1_En_5_Fig20_HTML.jpg](img/A456962_1_En_5_Fig20_HTML.jpg)

图 5-20

x,y view of sphere longitude rotated by `Ry=60°`

![A456962_1_En_5_Fig19_HTML.jpg](img/A456962_1_En_5_Fig19_HTML.jpg)

图 5-19

x,y view of sphere longitude shown at starting position `Ry=0`. Rotation around the `y` direction in 10° increments will produce longitudes.

```py
"""
LS
"""

import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt

#—————————————————————————lists
x=[ ]
y=[ ]
z=[ ]

xg=[ ]
yg=[ ]
zg=[ ]

xc=80 #——sphere center
yc=50
zc=0

rs=40 #———sphere radius

#————————————————————fill longitude lists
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

#==============================================define rotation function
def roty(xc,yc,zc,xp,yp,zp,Ry):
     a=[xp,yp,zp]
     b=[cos(Ry),0,sin(Ry)] #———————[cx11,cx12,cx13]
     xpp=np.inner(a, b)
     b=[0,1,0] #—————[cx21,cx22,cx23]
     ypp=np.inner(a,b) #——————–scalar product of a,b
     b=[-sin(Ry),0,cos(Ry)] #—————[cx31,cx32,cx33]
     zpp=np.inner(a,b)
     [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
     return[xg,yg,zg]

#=========================================================
def plotsphere(xg,yg,zg):
     lastxg=xg[0]
     lastyg=yg[0]
     for i in range(len(x)):
           if i < len(x)/2:
                 plt.plot([lastxg,xg[i]],[lastyg,yg[i]],linewidth=1,color='k')
           else:
                 plt.plot([lastxg,xg[i]],[lastyg,yg[i]],linewidth=1,color='k')
     lastxg=xg[i]
     lastyg=yg[i]

#================================================transform coordinates
def plotspherey(xc,yc,zc,Ry):
     for i in range(len(x)): #—————transform and plot Ry sphere
           [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)

plotsphere(xg,yg,zg)  #———plot rotated coordinates

#—————————————————plot longitudes
Ry1=radians(0)
Ry2=radians(180)
dRy=radians(10)

for Ry in np.arange(Ry1,Ry2,dRy):
     plotspherey(xc,yc,zc,Ry)

#————————————————–plot latitudes
alpha1=radians(0)
alpha2=radians(180)
dalpha=radians(10)

phi1=radians(-90)
phi2=radians(90)
dphi=radians(10)

for phi in np.arange(phi1,phi2,dphi):
     r=rs*cos(phi) #————————latitude radius
     xplast=xc+r
     yplast=yc+rs*sin(phi)
     for  alpha  in  np.arange(alpha1,alpha2,dalpha):
          xp=xc+r*cos(alpha)
          yp=yplast
          plt.plot([xplast,xp],[yplast,yp],color='k')
          xplast=xp
          yplast=yp

#—————————————————line and hit points
xb=-60 #—line beginning
yb=-30
zb=-20

xe=60 #——line end
ye=30
ze=-40

a=xe-xb
b=ye-yb
c=ze-zb
Qbe=sqrt(a*a+b*b+c*c)  #———line length
ux=a/Qbe #—unit vector uˆ
uy=b/Qbe
uz=c/Qbe

dt=1
for t in np.arange(0,Qbe,dt):
     xp=xb+ux*t
     yp=yb+uy*t
     zp=zb+uz*t
     Qpc=sqrt(xp*xp+yp*yp+zp*zp)
     if Qpc > rs:
          plt.scatter(xp+xc,yp+yc,s=5,color='k')
     if Qpc <= rs:
          plt.scatter(xp+xc,yp+yc,s=80,color='r')
     tlast=t
     break

for t in np.arange(tlast,Qbe,dt):
     xp=xb+ux*t
     yp=yb+uy*t
     zp=zb+uz*t
     Qpc=sqrt(xp*xp+yp*yp+zp*zp)
     if Qpc >= rs:
          plt.scatter(xp+xc,yp+yc,s=80,color='r')
     tlast=t
     break

for t in np.arange(tlast,Qbe,dt):
     xp=xb+ux*t
     yp=yb+uy*t
     zp=zb+uz*t
     Qpc=sqrt(xp*xp+yp*yp+zp*zp)
     if Qpc >= rs:
          plt.scatter(xp+xc,yp+yc,s=5,color='k')

plt.axis([0,150,100,0]) #–plot axes and grid
plt.axis('off')
plt.grid(False)

plt.show()
```

Listing 5-5 Program `LS`

## 5.6 与球体相交的平面

在本节中，您将学习一种绘制与球体相交的平面矩形的技术。图 5-23 显示了清单 5-6 的输出；图 5-24 显示了该清单使用的模型。

这里的策略是使用上一节中开发的算法，将与球体相交的直线作为基本元素。通过将平面表示为一系列平行线，可以很容易地找到平面与球体的交点。图 5-23 显示了拐角 1 处的单位矢量。和以前一样，这从第一行的开始指向结束。在角 1 也有单位矢量`$\widehat{\mathbf{v}}$`。这指向角 3。通过沿着从 1 到 3 的线一小步一小步地前进，你可以构建与从 1 到 2 的第一条线平行的线。沿着每一条线，以 `t` 为增量，你可以找到平面上各点的坐标。为了在`$\widehat{\mathbf{v}}$`方向前进，您引入参数 `s`，它是从角 1 到新线起点的距离。要得到那条线的终点的坐标，使用 `vˇ` 和 `s` 从点 2 开始执行相同的操作，如在

`$xe=x2+ vx\cdotp s$`

【5-74】

`$ye= yr+ vy\cdotp s$`

【5-75】

`$ze=z2+ vz\cdotp s$`

【5-76】中，`xe`、`ye` 和 `ze` 是线的终点的坐标；`x2`、`y2` 和 `z2` 是点 2 的坐标；而 `vx`，`vy`，`vz` 是单位矢量`$\widehat{\mathbf{v}}$`的分量。

使用参数 `t` 和 `s` 在平面上向下和横向递增，允许您扫过平面的表面。在每个点 `p`，你计算从 `p` 到球心的距离。如果它等于或小于球体的半径，你就击中了。

我不会列出产生图 5-23 的整个程序，因为它与清单 5-5 非常相似，除了增加了一个在`$\widehat{\mathbf{v}}$`方向扫过的 `s` 循环。程序的控制从第 27 行开始。第 27-37 行定义了平面拐角 1、2 和 3 的坐标。在第 39-53 行建立单位向量 `u` 和`$\widehat{\mathbf{v}}$`。第 55 和 56 行设置 `dt` 和 `ds` 中的扫描增量。循环 57-64 在`$\widehat{\mathbf{v}}$`方向扫描，建立每条线的起点和终点坐标。从第 1 行开始的函数 `plane` 确定每一行和球体是否有命中。对于每个 `s`，从第 3 行开始的循环在 `{\\ F2 }` 方向沿着该行前进，计算沿着该行的每个点 `p` 的坐标 `xp`、`yp`、`zp`。第 10 行计算 `p` 到球体中心的距离。第 11 行说，如果距离大于球体的半径，画一个黑点。如果它小于或等于半径，第 18 行绘制一个无色点。直到第 24 行的其余逻辑确定该线是否从球体中出现，在这种情况下，黑点的绘制继续。结果如图 5-23 所示。

![A456962_1_En_5_Fig24_HTML.jpg](img/A456962_1_En_5_Fig24_HTML.jpg)

图 5-24

Model for Listing 5-6

![A456962_1_En_5_Fig23_HTML.jpg](img/A456962_1_En_5_Fig23_HTML.jpg)

图 5-23

Plane intersecting a sphere produced by Listing 5-6

```py
"""
PS
"""
import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt
.

(similar to Program LS)
.

    #===================================================plane
1   def plane(xb,yb,zb,xe,ye,ze,Q12,dt):
2        hit='off'
3        for t in np.arange(0,Q12,dt): #———B to hit
4             xp=xb+ux*t
5             yp=yb+uy*t
6             zp=zb+uz*t
7             xpg=xc+xp
8             ypg=yc+yp
9             zpg=zc+zp
10            Qpc=sqrt(xp*xp+yp*yp+zp*zp)
11            if Qpc>=rs:
12                 plt.scatter(xpg,ypg,s=.5,color='k')
13            if Qpc<=rs:
14                 if hit=='off':
15                       hit='on'
16            if Qpc<rs:
17                 if hit=='on':
18                       plt.scatter(xpg,ypg,s=10,color=")
19            if Qpc>=rs:
20                 if hit=='on':
21                      hit='off'
22            if Qpc>rs:
23                 if hit=='off':
24                      plt.scatter(xpg,ypg,s=.5,color='k')
25
26  #———————————————————scan  across  plane
27  x1=-40
28  y1=-30
29  z1=-20
30
31  x2=60
32  y2=25
33  z2=-35
34
35  x3=-65
36  y3=-20
37  z3=-50
38
39  a=x2-x1
40  b=y2-y1
41  c=z2-z1
42  Q12=sqrt(a*a+b*b+c*c)
43  ux=a/Q12
44  uy=b/Q12
45  uz=c/Q12
46
47  a=x3-x1
48  b=y3-y1
49  c=z3-z1
50  Q13=sqrt(a*a+b*b+c*c)
51  vx=a/Q13
52  vy=b/Q13
53  vz=c/Q13
54
55  dt=.7 #————————————scan increment
56  ds=.7
57  for s in np.arange(0,Q13,ds):
58       sbx=x1+s*vx
59       sby=y1+s*vy
60       sbz=z1+s*vz
61       sex=x2+s*vx
62       sey=y2+s*vy
63       sez=z2+s*vz
64       plane(sbx,sby,sbz,sex,sey,sez,Q12,dt)
65
66  plt.axis([0,150,100,0]) #–replot axes and grid
67  plt.axis('off')
68  plt.grid(False)
69
70  plt.show() #–plot latest rotation

Listing 5-6Program PS
```

## 5.7 总结

在本章中，您学习了如何预测三维直线或平面是否会与三维曲面或立体相交。为什么要为此烦恼呢？因为这是消除隐藏线的基础，你会在第六章看到。在绘制可能位于另一个曲面或对象 `B` 后面的曲面 `A` 时，可以一小步一小步地进行，在每一步绘制一个分散点(或一小段线段)。如果 `A` 上的点被 `B` 隐藏，则不要绘制它。为了确定它是否被观察者隐藏，你画一条从 `A` 点到观察者的假想线(即在 `-z` 方向)。如果你能确定从 `A` 开始的那条线是否与它前面的一个表面或物体 `B` 相交，那么你就知道它是否被隐藏了。虽然您不能为每一种可能的情况开发隐藏线算法(您在这里开发了矩形平面、三角形平面、圆形扇形、圆形和球形)，但是通过了解如何为这些对象开发隐藏线算法，您应该能够利用一点创造力为其他表面和对象开发自己的隐藏线算法。也许线三角形平面是最有用的，因为复杂的表面和物体通常可以用三角形的集合来近似。你会在第六章中看到更多。