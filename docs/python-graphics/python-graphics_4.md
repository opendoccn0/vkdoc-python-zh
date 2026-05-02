# 7. 着色

在本章中，你将学习如何为三维物体着色。着色能产生更逼真的外观，并增强三维立体感。其基本思路是：首先确定照射到被照明物体上的光线方向，然后确定光线对物体表面产生的着色效果。以接下来要讨论的盒子为例，其表面由六个平面组成。这些平面相对于光线方向的朝向，将决定每个平面上的着色程度。为了模拟着色效果，可以用点或线来填充这些平面。通过改变点或线的颜色强度以及进行颜色混合，可以获得不同强度的着色效果。

通常情况下，被绘制的物体会显示在白色背景上。如果使用了背景色（如图 7-13 所示），则可以用点或线来绘制背景。回顾第 1 章的内容，新点会覆盖旧点，新线总是覆盖点和旧线。这意味着，无论着色是由点还是线构成的，如果背景是用点绘制的，它们都会覆盖背景色。使用点作为背景色的缺点是，用点填充背景需要花费大量时间。在这方面，线是更好的选择，如果物体可以用线来构建，则优先使用线。如果你必须使用点来为物体着色，那么你也必须使用点来绘制背景色。

着色程序的核心是强度函数，该函数将平面的着色程度与该平面相对于入射光方向的朝向联系起来。你不需要指定光源的位置，只需指定从该光源发出的光线照射到物体上的方向。例如，假设程序计算出某个平面与入射光线之间的夹角为 50 度。强度函数会将该角度转换为着色强度，用于改变线条或点的颜色强度。

为了生成更逼真的计算机绘制图像，人们对着色理论进行了大量研究。这些图像通常为每种原色（红、绿、蓝）设置独立的着色函数，并考虑入射光的颜色以及表面材料的反射率和物理特性。光滑表面反射率高，而粗糙、有纹理的表面会使入射光发生散射，产生更高的漫射度。在你这里的工作中，将保持简单，只使用一个着色函数，并忽略可能影响表面反射率和漫射度的表面特征差异——尽管这些差异很容易引入到程序中。此外，你假设表面的着色仅取决于该表面相对于光源的朝向，而不取决于其相对于观察者的朝向，按照惯例，观察者位于 -z 方向。

## 为盒子着色

图 7-1 至 7-7 展示了清单 7-1 的输出示例。它们显示了一个旋转到不同方向、表面带有着色的盒子。这些着色是单色黑色，强度从黑色到灰色再到白色不等。

![](img/456962_2_En_7_Fig7_HTML.jpg)

一个浅色着色的长方体盒子示意图，其最大面朝左。盒子向左倾斜。

图 7-7
由清单 7-1 生成的着色盒子，Io=.4

![](img/456962_2_En_7_Fig6_HTML.jpg)

一个着色长方体盒子示意图，其最大面朝左。盒子向左倾斜。

图 7-6
由清单 7-1 生成的着色盒子，Io=.6

![](img/456962_2_En_7_Fig5_HTML.jpg)

一个着色长方体盒子示意图，其最大面朝左。盒子向左倾斜。

图 7-5
由清单 7-1 生成的着色盒子，Io=.8

![](img/456962_2_En_7_Fig4_HTML.jpg)

一个着色长方体盒子示意图，其最大面朝左。盒子向左倾斜。

图 7-4
由清单 7-1 生成的着色盒子，Io=1.0

![](img/456962_2_En_7_Fig3_HTML.jpg)

一个着色长方体盒子示意图，其最大面朝上。盒子向右倾斜。

图 7-3
由清单 7-1 生成的着色盒子，Io=1.0

![](img/456962_2_En_7_Fig2_HTML.jpg)

一个着色长方体盒子示意图，其最大面朝前。盒子一角着地。

图 7-2
由清单 7-1 生成的着色盒子，Io=1.0

![](img/456962_2_En_7_Fig1_HTML.jpg)

一个着色长方体盒子示意图，其最大面朝上。盒子向左上角倾斜。

图 7-1
由清单 7-1 生成的着色盒子，Io=.8

图 7-9 展示了清单 7-1 使用的模型。光源显示在左上角。你不需要明确说明其位置，只需指定从光源发出的光线方向。通过指定 lx、ly 和 lz 来实现，它们是单位向量 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq1.png) 的分量，该向量与光线方向对齐。请记住，![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq2.png) 是一个单位向量，因此必须满足其分量之间的以下关系：

![$$ \sqrt{lx²+{ly}²+{lz}²}=1 $$](img/456962_2_En_7_Chapter_TeX_Equ1.png)

(7-1)



观察由角点 0、1、2、3 定义的盒体顶面，可以在角点 0 处看到一个单位法向量 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq3.png)。该向量垂直于平面向外。通过绘制从 B 到 E、横跨整个平面宽度的线条（以蓝色显示）来为盒体着色。这些线条从边 0,1 绘制到边 3,2，然后沿平面向下延伸，从而完成着色。每个面上的线条强度取决于 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq4.png) 与 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq5.png) 的相对方向。通过计算 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq6.png) 与 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq7.png) 的点积来获得此方向。如果 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq8.png) 朝向 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq9.png)，点积为负，线条强度较低，意味着色调更亮；如果 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq10.png) 背向 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq11.png)，点积为正，线条强度较高，色调则更暗。

图 7-10 展示了这一点，该图显示了着色强度 I 与 ![$$ \hat{\mathbf{n}}\cdot \mathbf{l} $$](img/456962_2_En_7_Chapter_TeX_IEq12.png) 的关系。这是一种线性关系。正如你将在下一节中看到的，使用非线性关系以及混合 r、g、b 颜色可以获得更好的效果。通过观察，可以得到这个线性强度函数的方程：

![$$ I=\frac{Io}{2}+\frac{Io}{2}\hat{\mathrm{n}}\cdot \hat{\mathrm{l}} $$](img/456962_2_En_7_Chapter_TeX_Equ2.png)

(7-2)

![$$ \boxed{I=\frac{Io}{2}\left(1+\hat{\mathrm{n}}\cdot \hat{\mathrm{l}}\right)} $$](img/456962_2_En_7_Chapter_TeX_Equ3.png)

(7-3)

注意参数 Io。它通过增加或减少颜色的强度来控制着色区域的暗度。从 B 到 E 的线条使用 `plt.plot()` 函数绘制，该函数包含属性 `alpha`。通过设置 `alpha`=I，可以控制颜色的强度。`alpha` 值越高，强度越大，使着色区域看起来更暗；`alpha` 值越低，强度越小，从而产生看起来更亮的区域。请注意，`alpha` 的取值范围是 0 到 1，因此 I 也被限制在相同的取值范围内。根据公式 7-3，这意味着 Io 的最大值为 1。Io=1 将产生最暗、最强烈的色调。为了用更微妙的色调柔化图像，将 Io 降低到小于 1。要进一步修改函数，可以提升左侧部分，这将使亮部变暗。如果函数是水平的，那么所有着色将是均匀的。为了观察 Io 对着色的影响，图 7-2 到 7-4 的 Io=1.0。图 7-1、7-5、7-6 和 7-7 的 Io 分别为 .8、.8、.6 和 .4。颜色不必是黑色或原色；它们可以混合。图 7-8 展示了使用 color=(r,g,b) 且 r=.5, g=0, b=.5 的结果，

![$$ color=\left(.5,,0,,.5\right) $$](img/456962_2_En_7_Chapter_TeX_Equ4.png)

(7-4)

![](img/456962_2_En_7_Fig12_HTML.jpg)

一个通用平面模型的示意图。它是一个矩形平面，顶点按顺时针方向标记为 a 到 d。向量 u 沿 a d 边。向量 v 沿 a b 边。一条着色线距离 a b 边为 h。

图 7-12

平面 1,5,6,2

![](img/456962_2_En_7_Fig11_HTML.jpg)

一个通用平面模型的示意图，描绘了向量 n 朝向光源。这会产生较亮的着色。向量 n 背向光源则产生较暗的着色。

图 7-11

清单 7-1 中使用的通用平面模型

![](img/456962_2_En_7_Fig10_HTML.jpg)

一个着色函数的示意图，描绘了向量 n 朝向光源。这会产生较亮的着色。向量 n 背向光源则产生较暗的着色。

图 7-10

着色函数

![](img/456962_2_En_7_Fig9_HTML.jpg)

一个长方体着色模型，角点从顶面开始按顺时针方向标记为 0 到 7。三个向量 n、v 和 u 沿坐标轴方向标出。一条线 B E 将顶面分割。

图 7-9

清单 7-1 使用的着色模型

![](img/456962_2_En_7_Fig8_HTML.jpg)

一个紫色长方体盒子的图示，其最大侧面朝左。盒子向左倾斜。

图 7-8

清单 7-1 生成的着色盒体，(r,g,b)=(.5,0.,5) 颜色混合，Io=1.0

这是一种由等量红色和蓝色混合而成的紫色。回想一下，在 r、g、b 混合中，红色、绿色和蓝色各自的值必须在 0 和 1 之间。

到目前为止，你一直将着色强度 I 应用于单色。即使使用 r、g、b 颜色混合，它仍然是单色着色，尽管不是原色。此方法的一个扩展是将单独的强度应用于三种原色中的每一种。例如，当艺术家绘制肖像时，他们可能会将脸部的受光面渲染成浅粉色。为了使阴影面变暗，他们通常会在混合色中添加红色的互补色——绿色。如果你仔细观察一位技艺精湛的艺术家的肖像画，你会发现这通常是他们的做法。很少有人会通过添加黑色来使颜色变暗。事实上，许多画家的调色板上甚至没有黑色颜料；他们通过将色调与其互补色混合来获得更暗的颜色。红色的互补色是绿色；黄色的互补色是紫色。当然，绘画中的颜色混合并非如此简单，但这是基本思想。要在你的编程中实现这一点，假设你正在使用 r、g、b 颜色混合为一个红色盒子着色。不是将强度因子应用于红色以增加其强度（从而模拟变暗），而是将强度因子应用于绿色，增加其在 r、g、b 混合中的贡献，从而使红色变暗。目前，在清单 7-1 中，你将保持简单，通过增加暗部颜色的强度来模拟着色，而不是使用颜色混合。这对于单色黑色图像效果很好，尽管对于彩色物体有其局限性。

清单 7-1 中盒体的定义包含在第 10、11 和 12 行的列表中。第 14、15 和 16 行打开了用于存储全局坐标的列表，这些坐标由旋转函数 `rotx`、`roty` 和 `rotz` 返回。它们的长度与由 `len(x)` 指定的 x、y、z 列表的长度相同。



在清单 7-1 的第 54 至 84 行定义了一个名为 `shade()` 的新函数。`shade()` 在第 54 行接收的参数如图 7-11 所示。当为特定平面调用 `shade()` 时，盒子的角点必须遵循图 7-11 所示的顺序。例如，平面 1、5、6、2 的排序如图 7-12 所示。可能需要一些视觉上的技巧来定向盒子的六个平面，使其符合图 7-11 中的顺序。这六个平面分别通过六次调用函数 `shade()` 来绘制和着色。它们列在第 88 至 93 行。调用参数分别是点 a、b、c、d 的 x、y、z 坐标。函数 `shade()` 在第 55 至 61 行计算单位向量 **û** 的分量，在第 62 至 68 行计算 **v** 的分量。单位向量 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq13.png) 的分量在第 69 至 71 行计算。![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq14.png) 与入射光线单位向量 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq15.png)（其分量在第 23 至 25 行指定）的点积在第 72 行计算为 ndotl；着色强度在第 73 行计算。如果 nz<=0（即 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq16.png) 指向位于 -z 方向的观察者），则面的边缘在第 75 至 78 行绘制，面在第 79 至 84 行的循环中着色。第 79 行将图 7-11 中所示的 h 从 0 遍历到 qad（即从角点 a 到 d 的距离，在第 58 行计算），步长为 1。第 80 至 81 行计算线段起点的 x 和 y 坐标；第 82 和 83 行获取线段终点的坐标。第 84 行绘制线段。在第 84 行中，`alpha` 等于第 73 行确定的着色强度。盒子的颜色等于 `clr`，在第 27 行指定；例如，`color='k'` 将生成一个黑色盒子。另一种方法是像第 28 行所示那样混合原色。这会生成图 7-8 中所示的紫色盒子。要获得这种颜色，只需移除第 28 行中表示注释的 `#`；否则，着色将以黑色进行。我将在下一节更详细地讨论颜色混合。最大强度 Io 在第 29 行指定。该值可以是 0 到 1 之间的任意值。如果 nz>0（即 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq17.png) 指向远离观察者的方向），则不绘制该面。清单 7-1 的其余部分应该是熟悉的。

```
1   """
2   SHADEBOX
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt
7   from math import sin, cos, radians, sqrt

9   #—————————————————————————lists
10  x=[-20,20,20,-20,-20,20,20,-20]
11  y=[-10,-10,-10,-10,10,10,10,10]
12  z=[5,5,-5,-5,5,5,-5,-5]

14  xg=[0]*len(x)
15  yg=[0]*len(x)
16  zg=[0]*len(x)

18  #———————————————————————parameters
19  xc=75 #———center coordinates
20  yc=50
21  zc=50

23  lx=.707 #———light ray unit vector components
24  ly=.707
25  lz=0

27  clr='k' #———use this for black monochrome images, or use another color
28  #clr=(.5,0,.5) #———use this to mix colors, this mix produces purple
29  Io=.8 #———max intensity, must be 0 < 1

#=====================================================define rotation functions
32  def rotx(xc,yc,zc,xp,yp,zp,Rx):
33       xpp=xp
34       ypp=yp*cos(Rx)-zp*sin(Rx)
35       zpp=yp*sin(Rx)+zp*cos(Rx)
36       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
37       return[xg,yg,zg]

39  def roty(xc,yc,zc,xp,yp,zp,Ry):
40       xpp=xp*cos(Ry)+zp*sin(Ry)
41       ypp=yp
42       zpp=-xp*sin(Ry)+zp*cos(Ry)
43       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
44       return[xg,yg,zg]

46  def rotz(xc,yc,zc,xp,yp,zp,Rz):
47       xpp=xp*cos(Rz)-yp*sin(Rz)
48       ypp=xp*sin(Rz)+yp*cos(Rz)
49       zpp=zp
50       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
51       return[xg,yg,zg]

53  #==============================================================shading
54  def shade(ax,ay,az,bx,by,bz,cx,cy,cz,dx,dy,dz):
55       a=dx-ax
56       b=dy-ay
57       c=dz-az
58       qad=sqrt(a*a+b*b+c*c)
59       ux=a/qad
60       uy=b/qad
61       uz=c/qad
62       a=bx-ax
63       b=by-ay
64       c=bz-az
65       qab=sqrt(a*a+b*b+c*c)
66       vx=a/qab
67       vy=b/qab
68       vz=c/qab
69       nx=uy*vz-uz*vy
70       ny=uz*vx-ux*vz
71       nz=ux*vy-uy*vx
72       ndotl=nx*lx+ny*ly+nz*lz
73       I=.5*Io*(1+ndotl)
74       if nz<=0:
75            plt.plot([ax,bx],[ay,by],color='k',linewidth=1)
76            plt.plot([bx,cx],[by,cy],color='k',linewidth=1)
77            plt.plot([cx,dx],[cy,dy],color='k',linewidth=1)
78            plt.plot([dx,ax],[dy,ay],color='k',linewidth=1)
79            for h in np.arange(0,qad,1):
80                 xls=ax+h*ux
81                 yls=ay+h*uy
82                 xle=bx+h*ux
83                 yle=by+h*uy

plt.plot([xls,xle],[yls,yle],linewidth=2,alpha=I,
color=clr)

86  #=============================================================
87  def plotbox(xg,yg,zg):

shade(xg[0],yg[0],zg[0],xg[1],yg[1],zg[1],xg[2],yg[2],zg[2],xg[3],yg[3],zg[3])

shade(xg[7],yg[7],zg[7],xg[6],yg[6],zg[6],xg[5],yg[5],zg[5],xg[4],yg[4],zg[4])

shade(xg[0],yg[0],zg[0],xg[3],yg[3],zg[3],xg[7],yg[7],zg[7],xg[4],yg[4],zg[4])

shade(xg[1],yg[1],zg[1],xg[5],yg[5],zg[5],xg[6],yg[6],zg[6],xg[2],yg[2],zg[2])

shade(xg[3],yg[3],zg[3],xg[2],yg[2],zg[2],xg[6],yg[6],zg[6],xg[7],yg[7],zg[7])

shade(xg[4],yg[4],zg[4],xg[5],yg[5],zg[5],xg[1],yg[1],zg[1],xg[0],yg[0],zg[0])

95       plt.axis([0,150,100,0]) #———plot axes and grid
96       plt.axis('off')
97       plt.grid(False)
98       plt.show() #———plot latest rotation

100 #============================================================
101 def plotboxx(xc,yc,zc,Rx): #——————transform and plot Rx
102      for i in range(len(x)):

[xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)
104           [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

106           plotbox(xg,yg,zg) #—————plot

108 def plotboxy(xc,yc,zc,Ry):
109      for i in range(len(x)): #——————transform and plot Ry
110           [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)
111           [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

113           plotbox(xg,yg,zg)

115 def plotboxz(xc,yc,zc,Rz):
116      for i in range(len(x)): #——————transform and plot Rz
117           [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)
118           [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

120           plotbox(xg,yg,zg)

122 #————————————————————————-input
123 while True:
124      axis=input('x, y or z?: ') #———input axis of rotation (lower case)
125      if axis == 'x': #–if x axis

Rx=radians(float(input('Rx Degrees?: '))) #———input degrees
127           plotboxx(xc,yc,zc,Rx) #———call function plotboxx
128      if axis == 'y':

Ry=radians(float(input('Ry Degrees?: '))) #———input degrees
130           plotboxy(xc,yc,zc,Ry)
131      if axis == 'z':

Rz=radians(float(input('Rz Degrees?: '))) #———input degrees
133           plotboxz(xc,yc,zc,Rz)
134      if axis == ":
135           break
清单 7-1
SHADEBOX 程序
```



## 球体着色

在上一节中，你使用了一个简单的线性关系来为立方体着色，其中着色强度 I 与点积 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq18.png) 呈线性关系。在本节中，你将混合三种原色，并使用非线性着色函数控制每种颜色的强度。结果如图 7-13 所示，该图由代码清单 7-2 生成。

![](img/456962_2_En_7_Fig13_HTML.jpg)

一幅在深色背景中展示三维着色球体的插图。

图 7-13
通过颜色混合与非线性强度函数对球体进行着色（由代码清单 7-2 生成）

非线性着色函数如图 7-14 中的红色、绿色和蓝色曲线所示；线性函数则为黑色。非线性函数能更精细地控制着色效果，并产生更逼真的效果。它们允许你通过放大和扩展较亮的着色区域，同时加快强度向较暗区域的过渡，来控制着色。线性着色函数与代码清单 7-1 中使用的函数类似，区别在于它现在从 I=IA 开始，其中 IA 可能大于零。曲线从 I=IA 开始，在 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq19.png) =+1 处终止于 I=IB。IA 和 IB 是可在代码清单 7-2 中调整的参数。IA>0 会使亮部变暗。这有时是必要的，因为当 I=0 或接近 0 时，色调可能无法良好过渡到 I 的较高区域；有时可以观察到不连续性。为了纠正这一点，将强度函数起始于某个大于 0 的较小 IA 值。增加 IA 也可以作为降低亮部亮度的一种技巧。

注意图 7-14 中 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}}p $$](img/456962_2_En_7_Chapter_TeX_IEq20.png) 与 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq21.png) 的区别。为了得到 I 与 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq22.png) 的关系，我们令函数形式为

![$$ I={C}_1+{C}_2{\left(\hat{\mathrm{n}}\cdot \hat{\mathrm{l}}p\right)}^n $$](img/456962_2_En_7_Chapter_TeX_Equ5.png)

(7-5)

其中 C[1] 和 C[2] 是常数，n 是一个参数。n 可以在程序中更改。注意到在 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}}p=0 $$](img/456962_2_En_7_Chapter_TeX_IEq23.png) 时，I=IA，

![$$ IA={C}_1+{C}_2{(0)}^n $$](img/456962_2_En_7_Chapter_TeX_Equ6.png)

(7-6)

![$$ {C}_1= Ia $$](img/456962_2_En_7_Chapter_TeX_Equ7.png)

(7-7)

在 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}}p $$](img/456962_2_En_7_Chapter_TeX_IEq24.png) = +2 时（即 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq25.png) = +1），I=IB，

![$$ IB= IA+{C}_2{(2)}^n $$](img/456962_2_En_7_Chapter_TeX_Equ8.png)

(7-8)

![$$ {C}_2=\frac{IB- IA}{2^n} $$](img/456962_2_En_7_Chapter_TeX_Equ9.png)

(7-9)

由于 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}}p=\hat{\mathbf{n}}\cdot \hat{\mathbf{l}}+\mathbf{1}, $$](img/456962_2_En_7_Chapter_TeX_IEq26.png)

![$$ I= IA+\left( IB- IA\right){\left(\frac{\hat{\mathrm{n}}\cdot \hat{\mathrm{l}}+1}{2}\right)}^n $$](img/456962_2_En_7_Chapter_TeX_Equ10.png)

(7-10)

方程 7-10 就是你的强度函数 ![$$ \mathrm{I}\left(\hat{\mathbf{n}}\cdot \hat{\mathbf{l}}\right) $$](img/456962_2_En_7_Chapter_TeX_IEq27.png)。因此，你有三个参数来调整 I：IA，用于调节最亮区域的强度；IB，用于调节最暗区域的强度；以及 n，用于调节从亮到暗的过渡。n 值越大，过渡越快。图 7-14 展示了 n=1、2、3 和 4 时的曲线。当 n=1 时，曲线变为线性。n、IA 和 IB 没有确定值；应通过反复试验进行调整，以获得视觉上令人满意的效果。

关于颜色，图 7-13 中显示的背景色是 `'midnightblue'`。一个获取颜色样本的好来源是 `#`[`https://matplotlib.org/examples/color/named_colors.html`](https://matplotlib.org/examples/color/named_colors.html)`.`。

代码清单 7-2 通过绘制经线和纬线来创建球体，就像你在代码清单 6-4 中所做的那样。在代码清单 6-4 中，这些线间隔 6 度。为了在代码清单 7-2 中执行着色，你将使经线和纬线靠得更近，间隔 2 度。这将在经线和纬线之间创建 180x180=32,400 个表面片。假设每个片是平坦的。每个片的颜色强度将取决于该片局部单位法向量 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq28.png) 与表面上每一点的光源单位向量 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq29.png) 之间的夹角。然后，这将用于控制颜色混合中相对的红、绿、蓝分量贡献。和之前一样，你通过计算点积 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq30.png) 来建立这个关系。每个点上的 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq31.png) 可以通过获取从球心到球面上该点的向量，然后除以球体半径 rs 来简单确定。例如，假设你在球面上的一点 p，其坐标为 xp, yp, zp。从球心 (xc, yc, zc) 到 p 的向量 **Vp** 为

![$$ \mathbf{Vp}=\left( xp- xc\right)\hat{\mathbf{i}}+\left( yp- yc\right)\hat{\mathbf{j}}+\left( zp- zc\right)\hat{\mathbf{k}} $$](img/456962_2_En_7_Chapter_TeX_Equ11.png)

(7-11)

**Vp** 在 p 点垂直于表面。那么单位法向量 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq32.png) 为

![$$ \hat{\mathbf{n}}=\left(\frac{xp- xc}{rs}\right)\hat{\mathbf{i}}+\left(\frac{yp- yc}{rs}\right)\hat{\mathbf{j}}+\left(\frac{zp- zc}{rs}\right)\hat{\mathbf{k}} $$](img/456962_2_En_7_Chapter_TeX_Equ12.png)

(7-12)

其中 rs 是球体半径。将方程 7-12 中的 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq33.png) 与入射光单位向量 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq34.png) 进行点积运算，即可得到 ![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq35.png)，这是你根据方程 7-10 确定 I 所必需的。



在清单 7-2 中，第 22-24 行设置了入射光单位向量的分量。第 26-28 行设置了强度函数的参数。这些值生成了图 7-13。第 37-39 行用点绘制了背景。第 61-101 行绘制了经线。请注意第 69 和 70 行，`dalpha`和`dphi`已被添加到`alpha2`和`phi2`中，因为`np.arange()`函数中的舍入误差有时会导致球体无法闭合；这确保了它能闭合。第 86-92 行确定了在当前`alpha`和`phi`值下![$$ \hat{\mathbf{n}} $$](img/456962_2_En_7_Chapter_TeX_IEq36.png)的分量。第 93 行计算了点积![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq37.png)；第 94 行计算了强度。

在第 99 行，属性`linewidth`已增加到 4。结合第 63 和 67 行中两度的角度间距，这确保了曲面上没有间隙。同样在第 99 行，颜色语句显示红色为 100%，绿色为 80%，蓝色为 40%。(I-1)因子反映了着色函数的影响。回想一下，当颜色混合为(0,0,0)时，产生黑色；反之，当混合为(1,1,1)时，产生白色。由于你希望 I 接近或等于 1（背向光源）的地方为暗色，(I-1)因子实现了这一点，因为当 I=1 时它等于 0，从而产生黑色。如果你不包含(I-1)因子，混合色(1,.8,.45)只会产生一个无阴影的圆形锈橙色圆盘。

在图 7-14 中提高 B 或降低 A 将增强阴影的视觉效果。反之则会减弱。

![](img/456962_2_En_7_Fig14_HTML.jpg)

一个非线性着色函数的示意图，描绘了面向光源的向量 n。它产生较浅的阴影。背向光源的向量 n 产生较深的阴影。图上的五条曲线表示 n 1 到 n 5。

图 7-14
非线性着色函数

```
1   """
2   SHADESPHERE
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt
7   from math import sin, cos, radians, sqrt

9   plt.axis([0,150,100,0])
10  plt.axis('off')
11  plt.grid(False)

13  #—————————————————————————列表
14  g=[0]*3

16  #———————————————————————参数
17  xc=80 #———球心
18  yc=50
19  zc=0
20  rs=35 #———球体半径

22  lx=.707 #———光线单位向量分量
23  ly=.707
24  lz=0

26  IA=.01 #———定义曲线
27  IB=1
28  n=2.0

30  clrbg='midnightblue' #———背景颜色

32  Rx=radians(-15) #———球体旋转角度
33  Ry=radians(0)
34  Rz=radians(30)

36  #———————————————————绘制背景颜色
37  for x in np.arange(0,150,1):
38       for y in np.arange(0,100,1):
39            plt.scatter(x,y,s=10,color='clrbg')

#============================================================旋转函数
42  def rotx(xc,yc,zc,xp,yp,zp,Rx):
43       g[0]=xp+xc
44       g[1]=yp*cos(Rx)-zp*sin(Rx)+yc
45       g[2]=yp*sin(Rx)+zp*cos(Rx)+zc
46       return[g]

48  def roty(xc,yc,zc,xp,yp,zp,Ry):
49       g[0]=xp*cos(Ry)+zp*sin(Ry)+xc
50       g[1]=yp+yc
51       g[2]=-xp*sin(Ry)+zp*cos(Ry)+zc
52       return[g]

53  def rotz(xc,yc,zc,xp,yp,zp,Rz):
55       g[0]=xp*cos(Rz)-yp*sin(Rz)+xc
56       g[1]=xp*sin(Rz)+yp*cos(Rz)+yc
57       g[2]=zp+zc
58       return[g]

60  #————————————————————经线
61  phi1=radians(-90)
62  phi2=radians(90)
63  dphi=radians(2)

65  alpha1=radians(0)
66  alpha2=radians(360)
67  dalpha=radians(2)

69  for alpha in np.arange(alpha1,alpha2+dalpha,dalpha):
70       for phi in np.arange(phi1,phi2+dphi,dphi):
71            xp=rs*cos(phi)*cos(alpha)
72            yp=rs*sin(phi)
73            zp=-rs*cos(phi)*sin(alpha)
74            rotx(xc,yc,zc,xp,yp,zp,Rx)
75            xp=g[0]-xc
76            yp=g[1]-yc
77            zp=g[2]-zc
78            roty(xc,yc,zc,xp,yp,zp,Ry)
79            xp=g[0]-xc
80            yp=g[1]-yc
81            zp=g[2]-zc
82            rotz(xc,yc,zc,xp,yp,zp,Rz)
83            xpg=g[0]
84            ypg=g[1]
85            zpg=g[2]
86            a=xpg-xc
87            b=ypg-yc
88            c=zpg-zc
89            qp=sqrt(a*a+b*b+c*c)
90            nx=a/qp
91            ny=b/qp
92            nz=c/qp
93            ndotl=nx*lx+ny*ly+nz*lz
94            I=IA+(IB-IA)*((1+ndotl)/2)**n
95            if phi == phi1:
96                xpglast=xpg
97                ypglast=ypg
98            if nz < 0:

plt.plot([xpglast,xpg],[ypglast,ypg],linewidth=4,
color=((1-I),.8*(1-I),.45*(1-I))
100               xpglast=xpg
101               ypglast=ypg

103 #————————————————————纬线
104 for phi in np.arange(phi1,phi2+dphi,dphi):
105      r=rs*cos(phi)
106      for alpha in np.arange(alpha1,alpha2+dalpha,dalpha):
107            xp=r*cos(alpha)
108            yp=rs*sin(phi)
109            zp=-rs*cos(phi)*sin(alpha)
110            rotx(xc,yc,zc,xp,yp,zp,Rx)
111            xp=g[0]-xc
112            yp=g[1]-yc
113            zp=g[2]-zc
114            roty(xc,yc,zc,xp,yp,zp,Ry)
115            xp=g[0]-xc
116            yp=g[1]-yc
117            zp=g[2]-zc
118            rotz(xc,yc,zc,xp,yp,zp,Rz)
119            xpg=g[0]
120            ypg=g[1]
121            zpg=g[2]
122            a=xpg-xc
123            b=ypg-yc
124            c=zpg-zc
125            qp=sqrt(a*a+b*b+c*c)
126            nx=a/qp
127            ny=b/qp
128            nz=c/qp
129            ndotl=nx*lx+ny*ly+nz*lz
130            textbfI=IA+(IB-IA)*((1+ndotl)/2)**n
131            if alpha == alpha1:
132                xpglast=xpg
133                ypglast=ypg
134            if nz < 0:

plt.plot([xpglast,xpg],[ypglast,ypg],linewidth=4,
color=((1-I),.8*(1-I),.45*(1-I)))
136                xpglast=xpg
137                ypglast=ypg

139 plt.show( )
清单 7-2
程序 SHADESPHERE
```

## 总结

虽然添加背景色可以极大地增强物体的视觉效果，但着色也同样有效。在本章中，你学习了为物体着色的技术。着色意味着存在一个照明光源。在你的模型中，你使用了来自光源的光线的**方向**，但并未指定光源的**位置**。在清单 7-1 中，你探索了着色函数的概念，如图 7-10 所示，以及它如何确定平面上的着色强度。这取决于平面相对于入射光线方向的朝向，通过计算垂直于表面的单位向量![$$ \hat{\mathbf{n}}, $$](img/456962_2_En_7_Chapter_TeX_IEq38.png)与指向光线方向的单位向量![$$ \hat{\mathbf{l}} $$](img/456962_2_En_7_Chapter_TeX_IEq39.png)的点积来确定。在清单 7-2 中，你在球体上执行了相同的着色操作。该球体被假定由 32,400 个平面组成。然而，你改进了着色函数。在清单 7-1 中，你在着色强度与点积![$$ \hat{\mathbf{n}}\cdot \hat{\mathbf{l}}, $$](img/456962_2_En_7_Chapter_TeX_IEq40.png)之间使用了简单的线性关系，而在清单 7-2 中，你使用了非线性关系，如图 7-14 所示。这极大地改善了着色的外观。改变图 7-14 中 A 和 B 的垂直位置将增加或减少着色程度。你可以调整这些参数以获得你喜欢的任何着色程度。



