# 2. 二维图形

在本章中，你将学习如何使用点和线构建二维图像。你在第 1 章中学习了使用 Python 创建图像的基本工具。在本章中，你将在此基础上进行扩展，学习在二维中创建、平移和旋转形状的方法。你还将学习相对坐标的概念，这将在本书的其余部分中广泛使用。像往常一样，你将通过示例程序来探索这些概念。



## 用点绘制线条

你已经了解了如何使用以下命令创建线条：

```
plt.plot([x1,x2],[y1,y2],attributes)
```

该命令会从 (x1,y1) 到 (x2,y2) 绘制一条直线，其中 *attributes* 用于指定线条的宽度、颜色和样式。有时，我们可能希望使用点来构建线条，而不是使用上述的线条函数。图 2-1 和图 2-2 展示了其几何原理：一条从点 1 开始到点 2 结束的倾斜直线，其长度为 Q。图 2-2 中直线上的点 p 的坐标为 (x, y)。要绘制这条直线，你需要从点 1 开始，逐步向点 2 前进，在每一步计算点 p 的坐标，并使用 `scatter()` 函数绘制一个点。此分析利用了向量，后续将广泛使用。

请注意，这些模型中并没有坐标轴。此分析是通用的，适用于任何二维正交坐标方向。

![](img/456962_2_En_2_Fig2_HTML.jpg)

一张示意图展示了从起点到中点的水平测量值 L 乘以 u x。水平线上方有一条从水平线起点开始的斜线。斜线上从起点到中点标记了长度 L。两点之间的距离为 L 乘以 u y。

图 2-2
用点创建线条的几何原理 (b)

![](img/456962_2_En_2_Fig1_HTML.jpg)

一张示意图展示了长度为 A 的水平线、高度为 B 的垂直线以及连接这两者的对角线 Q。左侧标记了一个小三角形，其底边为 u x，垂直边为 u y，斜边为 u。

图 2-1
用点创建线条的几何原理 (a)

要从点 1 向点 2 前进，首先必须确定从点 1 到点 2 的方向。这将以单位向量 **û** 的形式表示（单位向量将以粗体加帽号表示；完整向量以粗体表示），如下所示：

![$$ \hat{\mathbf{u}}= ux\hat{\mathbf{i}}+ uy\hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_Equ1.png)

(2-1)

其中 ![$$ \hat{\mathbf{i}} $$](img/456962_2_En_2_Chapter_TeX_IEq1.png) 和 ![$$ \hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_IEq2.png) 分别是 x 方向和 y 方向的单位向量，而 ux 和 uy 是 **û** 在 x 方向和 y 方向上的*标量*分量。

ux 是 **û** 与 x 轴之间夹角的余弦值；uy 是 **û** 与 y 轴之间夹角的余弦值。ux 和 uy 通常被称为方向余弦。很容易证明它们是余弦值：**û** 与 x 轴之间夹角的余弦值为 ux/|**û**|，其中 |**û**| 是 **û** 的标量大小。由于 **û** 是单位向量，|**û**|=1，因此该夹角的余弦值即为 ux/(1)=ux。uy 同理。

务必记住：

![$$ \left|\hat{\mathbf{u}}\right|=1 $$](img/456962_2_En_2_Chapter_TeX_Equ2.png)

(2-2)

因为这一特性使你能够将 **û** 乘以一个标量大小来获得一个位置向量。例如，如图 2-1 和图 2-2 所示，你可以通过将 **û** 乘以 L 来创建一个从点 1 到点 p 的向量 **v1p**，其中 L 是从点 1 到点 p 的距离。L 赋予向量大小，**û** 赋予其方向。那么，从点 1 到点 p 的向量为：

![$$ \mathbf{vlp}=L\left( ux\;\hat{\mathbf{i}}+ uy\;\hat{\mathbf{j}}\right) $$](img/456962_2_En_2_Chapter_TeX_Equ3.png)

(2-3)

你可以根据坐标值计算 ux 和 uy，如下所示：

![$$ ux=A/Q=\left(x2\hbox{-} x1\right)/Q $$](img/456962_2_En_2_Chapter_TeX_Equ4.png)

(2-4)

![$$ uy=B/Q=\left(y2\hbox{-} y1\right)/Q $$](img/456962_2_En_2_Chapter_TeX_Equ5.png)

(2-5)

其中 (x1,y1) 和 (x2,y2) 分别是点 1 和点 2 的坐标，并且：

![$$ Q=\sqrt{{\left(x2\hbox{-} x1\right)}²+{\left(y2\hbox{-} y1\right)}²} $$](img/456962_2_En_2_Chapter_TeX_Equ6.png)

(2-6)

清单 2-1 给出了两个用点绘制线条的示例。结果如图 2-3 所示。更小的点和更近的间距将产生更精细的线条（绿色），其效果几乎与使用 `plt.plot([x1,x2],[y1,y2])` 函数获得的线条一样好。

![](img/456962_2_En_2_Fig3_HTML.jpg)

一张图表展示了 2 条递增的对角线，分别用实线和虚线标记。实线对角线从 (20, 40) 到 (120, 20)，而虚线对角线从 (20, 43) 到 (120, 24)。数值为近似值。

图 2-3
由清单 2-1 创建的点线

```
1   """
2   DOTLINE
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np

8   plt.axis([-20,130,80,-20])

10  plt.axis('on')
11  plt.grid(True)

13  plt.arrow(0,0,20,0,head_length=4,head_width=3,color='k')
14  plt.arrow(0,0,0,20,head_length=4,head_width=3,color='k')
15  plt.text(15,-3,'x')
16  plt.text(-5,15,'y')

18  #———————————————————绿色线条
19  x1=20
20  x2=120
21  y1=40
22  y2=20

24  q=np.sqrt((x2-x1)**2+(y2-y1)**2)
25  ux=(x2-x1)/q
26  uy=(y2-y1)/q

28  for l in np.arange(0,q,.5):
29        px=x1+l*ux
30        py=y1+l*uy
31        plt.scatter(px,py,s=1,color='g')

33  #———————————————————————————————————————————蓝色线条
34  x1=20
35  x2=120
36  y1=45
37  y2=25

39  q=np.sqrt((x2-x1)**2+(y2-y1)**2)
40  ux=(x2-x1)/q
41  uy=(y2-y1)/q

43  for l in np.arange(0,q,2):
44        px=x1+l*ux
45        py=y1+l*uy
46        plt.scatter(px,py,s=1,color='b')

48  plt.show()
清单 2-1
程序 DOTLINE
```

该程序应不言自明，因为其定义与之前的分析一致。



## 点阵艺术

通过将点排列成几何图案，可以创造出有趣的图形。图 2-4 展示了一些示例。在这三种情况下，点都排列在二维的 x,y 矩阵中。你可以调整点的大小、颜色以及矩阵的 x 和 y 范围。每个矩阵都是通过嵌套的 `for` 循环创建的，如代码清单 2-2 的第 20-22、25-35 和 40-45 行所示。这些嵌套循环先在 x 方向扫描，然后在每个 x 位置沿 y 方向扫描，从而填充出一个矩形区域。蒙德里安风格由三个独立的点阵矩形加上一个大的红点组成。

![](img/456962_2_En_2_Fig4_HTML.jpg)

一幅示意图展示了 65 个点，排列成 5 列 13 行，并标注为“修拉”。一个垂直矩形，其上半部分有一个水平矩形并带有一个点，标注为“蒙德里安”。一个带有马赛克图案的垂直矩形，标注为“克利”。

图 2-4
由代码清单 2-2 创建的点阵艺术

在第 7 行，你导入了 `random`。这是一个随机函数库，你在第 42、43 和 44 行中使用它来生成随机的红、绿、蓝三原色分量。这些分量在第 45 行混合。你使用了 `random` 的 `random.randrange(a,b,c)` 函数来获取随机值。你也可以使用 `numpy` 中包含的随机函数，尽管语法略有不同。这里使用 `random` 库是为了说明除了 `numpy` 之外还有其他数学库。

`random.randrange(a,b,c)` 返回一个介于 a 和 b 之间、步长为 c 的随机整数。请注意，a、b 和 c 必须是整数。为了获得广泛的随机数选择，在第 42-44 行中，令 a=1、b=100、c=1。但第 42 行中的 rr 必须在 0 到 1.0 之间，因此你在第 42 行将其除以 100。这为 rr（颜色混合中的红色分量）提供了一个介于 0 和 1.0 之间的随机值。第 43 和 44 行中的 rg 和 rb（绿色和蓝色分量）也是如此。如你所见，克利风格的结果非常有趣。

```
1   """
2   DOTART
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np
7   import random

9   plt.axis([10,140,90,-10])

11  plt.axis('off')
12  plt.grid(False)

14  plt.arrow(0,0,20,0,head_length=4,head_width=3,color='k')
15  plt.arrow(0,0,0,20,head_length=4,head_width=3,color='k')
16  plt.text(15,-3,'x')
17  plt.text(-5,15,'y')

19  #————————————————————————————————————————————-绘制修拉风格
20  for x in np.arange(20,40,4):
21        for y in np.arange(10,60,4):
22              plt.scatter(x,y,s=8,color='b')

24  #————————————————————————————————————————————–绘制蒙德里安风格
25  for x in np.arange(60,80,1):
26        for y in np.arange(10,40,1):
27              plt.scatter(x,y,s=8,color='y')

29  for x in np.arange(60,80,1):
30        for y in np.arange(40,60):
31              plt.scatter(x,y,s=8,color='g')

33  for x in np.arange(65,80,1):
34        for y in np.arange(25,30,1):
35              plt.scatter(x,y,s=8,color='b')

37  plt.scatter(70,30,s=50,color='r')

39  #————————————————————————————————————————————绘制克利风格
40  for x in np.arange(100,120,2):
41        for y in np.arange(10,60,2):
42              rr=random.randrange(0,100,1)/100 #–随机红色 0<=rr<=1
43              rg=random.randrange(0,100,1)/100 #–随机绿色 0<=rg<=1
44              rb=random.randrange(0,100,1)/100 #–随机蓝色 0<=rb<=1
45        plt.scatter(x,y,s=25,color=(rr,rg,rb))

47  #————————————————————————————————————————————标签
48  plt.text(105,67,'Klee')
49  plt.text(60,67,'Mondrian')
50  plt.text(21,67,'Seurat')

52  plt.show()
代码清单 2-2
程序 DOTART
```

## 用点绘制圆弧

代码清单 2-3 使用点绘制了一条圆弧。这是你第一个涉及圆形坐标、角度和三角函数的程序。代码清单 2-3 所使用的几何模型如图 2-5 所示。输出结果如图 2-6 所示。

代码清单 2-3 的第 25-31 行绘制了圆弧。曲率中心位于 (xc,yc)，如第 20 和 21 行所定义。曲率半径为第 22 行中的 r。圆弧从点 1 开始，该点相对于 x 轴的角度为 p1。它结束于点 2，该点的角度为 p2。这两个角度分别为 20 度和 70 度，在第 25 和 26 行中设置，并转换为弧度，这是 `np.sin()` 和 `np.cos()` 所需的单位。在后续程序中，你将使用 `radians()` 函数，该函数将参数从度转换为弧度。圆弧上的点以角度增量 dp 间隔分布，如第 27 行所示。dp 设置为圆弧所跨的总角度 (p2-p1) 除以 100。更大的间距，例如 (p2-p1)/20，尤其是在结合更小的点大小时，会产生更粗糙的圆弧。从第 28 行到第 31 行的循环使用 `arange()` 函数，以增量 dp 推进每个点的角度。第 29 和 30 行计算每个点相对于*全局* x,y 坐标系的坐标，该坐标系的原点为 (0,0)。全局坐标是用于绘图的坐标。`xp=r*np.cos(p)` 和 `yp=r*np.sin(p)` 是圆弧上点 p 相对于其曲率中心 (xc,yc) 的坐标。这些是*局部*坐标。必须将曲率中心 (xc,yc) 的坐标加到局部坐标上，才能获得相对于 x=0,y=0 的全局坐标。这在第 29 和 30 行中完成。第 31 行使用全局坐标在每个位置绘制一个大小为 1 的绿点。结果如图 2-6 所示，代码如代码清单 2-3 所示。

![](img/456962_2_En_2_Fig6_HTML.jpg)

一张图表，垂直轴范围从 0 到 80（从上到下），水平轴范围从 0 到 140（从左到右），绘制了一条从 (30, 59)（标记为 x 2, y 2）到 (59, 30)（标记为 x 1, y 1）的向上凹的曲线。数值为估计值。

图 2-6
使用 np.scatter() 点创建的圆弧

![](img/456962_2_En_2_Fig5_HTML.jpg)

一张圆弧的示意图。在此表示中，使用点沿着 R sin 和 R cos 轴创建圆弧的形状。这是一个二维模型，通过以特定方式放置点来形成圆弧。

图 2-5
用于使用 scatter() 点创建圆弧的几何模型，由代码清单 2-4 创建

```
1   """
2   PARC
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt

8   plt.axis([-10,140,90,-10])

10  plt.axis('on')
11  plt.grid(True)

13  #————————————(缩短行以使“axes”在同一行)———————————————坐标轴
14  plt.arrow(0,0,20,0,head_length=4,head_width=3,color='k')
15  plt.arrow(0,0,0,20,head_length=4,head_width=3,color='k')

17  plt.text(16,-3,'x')
18  plt.text(-5,17,'y')

20  xc=20
21  yc=20
22  r=40

24  #——————————————(缩短)————————————————————————————绘制圆弧
25  p1=20*np.pi/180
26  p2=70*np.pi/180
27  dp=(p2-p1)/100
28  for p in np.arange(p1,p2,dp):
29      x=xc+r*np.cos(p)
30      y=yc+r*np.sin(p)
31      plt.scatter(x,y,s=1,color='g')

33  #—————————————————————————(缩短)——————————————————标签
34  plt.text(61,34,'(x1,y1)')
35  plt.text(16,60,'(x2,y2)')
36  plt.scatter(xc,yc,s=10,color='k')
37  plt.text(xc+4,yc-4,'(xc,yc)',color='k')

39  plt.show()
代码清单 2-3
程序 PARC
```

（代码清单 2-4 展示了创建图 2-5 的程序。）

```
1   """
2   PARCGEOMETRY
3   """



5   import numpy as np
6   import matplotlib.pyplot as plt

8   plt.axis([-10,140,90,-10])

10  plt.axis('off')
11  plt.grid(False)

13  #——————————————————————————(缩短)———————————坐标轴
14  plt.arrow(0,0,20,0,head_length=4,head_width=3,color='k')
15  plt.arrow(0,0,0,20,head_length=4,head_width=3,color='k')

17  #————————————————————————————(缩短)———————————————标签
18  plt.text(16,-3,'x')
19  plt.text(-5,17,'y')

21  #————————————————————————————(缩短)———————————主弧
22  xc=20
23  yc=20
24  r=40
25  plt.scatter(xc,yc,color='b',s=5)

27  phi1=20*np.pi/180.
28  phi2=70*np.pi/180.
29  dphi=(phi2-phi1)/20.
30  for phi in np.arange(phi1,phi2,dphi):
31       x=xc+r*np.cos(phi)
32       y=yc+r*np.sin(phi)
33       plt.scatter(x,y,s=2,color='g')

35  plt.plot([xc,xc+r*np.cos(phi1)],[yc,yc+r*np.sin(phi1)],color='k')

37  x1=xc+(r+3)*np.cos(phi1)
38  x2=xc+(r+10)*np.cos(phi1)
39  y1=yc+(r+3)*np.sin(phi1)
40  y2=yc+(r+10)*np.sin(phi1)
41  plt.plot([x1,x2],[y1,y2],color='k')

43  x1=xc+(r+3)*np.cos(phi2)
44  x2=xc+(r+30)*np.cos(phi2)
45  y1=yc+(r+3)*np.sin(phi2)
46  y2=yc+(r+30)*np.sin(phi2)
47  plt.plot([x1,x2],[y1,y2],color='k')

49  plt.plot([xc,xc+r*np.cos(phi2)],[yc,yc+r*np.sin(phi2)],color='k')

51  phihalf=(phi1+phi2)*.5
52  phi3=phihalf-dphi/2
53  phi4=phihalf+dphi/2

55  plt.plot([xc,xc+r*np.cos(phi3)],[yc,yc+r*np.sin(phi3)],color='k')
56  plt.plot([xc,xc+r*np.cos(phi4)],[yc,yc+r*np.sin(phi4)],color='k')

58  x1=xc+(r+3)*np.cos(phi3)
59  x2=xc+(r+15)*np.cos(phi3)
60  y1=yc+(r+3)*np.sin(phi3)
61  y2=yc+(r+15)*np.sin(phi3)
62  plt.plot([x1,x2],[y1,y2],color='k')

64  x1=xc+(r+3)*np.cos(phi4)
65  x2=xc+(r+15)*np.cos(phi4)
66  y1=yc+(r+3)*np.sin(phi4)
67  y2=yc+(r+15)*np.sin(phi4)
68  plt.plot([x1,x2],[y1,y2],color='k')

70  #——————————————————————————(缩短)—————————————————P1 弧
71  dphi=(phi3)/100.
72  for phi in np.arange(0,phi1/2-3.2*np.pi/180,dphi):
73       x=xc+(r+5)*np.cos(phi)
74       y=yc+(r+5)*np.sin(phi)
75       plt.scatter(x,y,s=.1,color='k')

77  for phi in np.arange(phi1/2+3.3*np.pi/180,phi1,dphi):
78       x=xc+(r+5)*np.cos(phi)
79       y=yc+(r+5)*np.sin(phi)
80       plt.scatter(x,y,s=.1,color='k')

82  #———————————————————————————————(缩短)—————————————P2 弧
83  dphi=(phi3)/100.
84  for phi in np.arange(0,phi2/2-3.2*np.pi/180,dphi):
85       x=xc+(r+25)*np.cos(phi)
86       y=yc+(r+25)*np.sin(phi)
87       plt.scatter(x,y,s=.1,color='k')

89  dphi=(phi3)/100.
90  for phi in np.arange(phi2/2+3.2*np.pi/180,phi2,dphi):
91       x=xc+(r+25)*np.cos(phi)
92       y=yc+(r+25)*np.sin(phi)
93       plt.scatter(x,y,s=.1,color='k')

95  #—————————————————————————————(缩短)———————————————P 弧
96  dphi=(phi3)/100.
97  for phi in np.arange(0,phi3/2-.5*np.pi/180,dphi):
98       x=xc+(r+13)*np.cos(phi)
99       y=yc+(r+13)*np.sin(phi)
100      plt.scatter(x,y,s=.1,color='k')

102 dphi=(phi3)/100.
103 for phi in np.arange(phi3/2+9.*np.pi/180,phi3,dphi):
104      x=xc+(r+13)*np.cos(phi)
105      y=yc+(r+13)*np.sin(phi)
106      plt.scatter(x,y,s=.1,color='k')

108 #—————————————————————————————————(缩短)———————dp 弧
109 dphi=(phi3)/100.
110 for phi in np.arange(phi3+5*dphi,phi3+25*dphi,dphi):
111      x=xc+(r+13)*np.cos(phi)
112      y=yc+(r+13)*np.sin(phi)
113      plt.scatter(x,y,s=.1,color='k')

115 plt.plot([xc,100],[yc,yc],'k')
116 plt.plot([xc,xc],[yc,80],'k')

118 #——————————————————————————(缩短)——————————————标签
119 plt.text(71,58,'p2',size='small')
120 plt.text(66,44,'p',size='small')
121 plt.text(63,29,'p1',size='small')
122 plt.text(45,66,'dp',size='small')
123 plt.text(41,26,'r')
124 plt.text(3,17,'(xc,yc)',size='small')
125 plt.plot([xc+r*np.cos(phi3),xc+r*np.cos(phi3)],[yc-8,yc+r*np.sin(phi3)],'k:')
126 plt.plot([xc,xc],[yc-2,yc-8],'k:')
127 plt.text(25,17,'R*cos(p)',size='small')

129 plt.plot([xc-8,xc+r*np.cos(phi3)],[yc+r*np.sin(phi3),yc+r*np.sin(phi3)],'k:')
130 plt.plot([xc-2,xc-8],[yc,yc],'k:')
131 plt.text(13,27,'R*sin(p)',size='small',rotation=90)

133 plt.text(49,30,'(x1,y1)',size='small')
134 plt.text(20,62,'(x2,y2)',size='small')
135 plt.text(51,49,'(xp,yp)',size='small')

137 #—————————————————————————————(缩短)—————————————箭头
138 plt.arrow(47,79,-2,1,head_length=3,head_width=2,color='k')
139 plt.arrow(62,53,-2,2,head_length=2.9,head_width=2,color='k')
140 plt.arrow(64,31,-.9,3,head_length=2,head_width=2,color='k')
141 plt.arrow(52,63,3,-3,head_length=2,head_width=2,color='k')

143 plt.show()
清单 2-4
程序 PARCGEOMETRY

## 由线段构成的圆弧

除了使用 `np.scatter()` 在弧线上绘制点之外，你还可以通过点之间的直线段来创建更精细的圆弧。如果将清单 2-3 中从第 24 行开始的“绘制弧线”例程替换为：

```
24  #—————————————————————————————————绘制弧线
25  p1=20*np.pi/180
26  p2=70*np.pi/180
27  dp=(p2-p1)/100
28  xlast=xc+r*np.cos(p1)
29  ylast=yc+r*np.sin(p1)
30  for p in np.arange(p1+dp,p2,dp):
31        x=xc+r*np.cos(p)
32        y=yc+r*np.sin(p)
33        plt.plot([xlast,x],[ylast,y],color='g')
34        xlast=x
35        ylast=y
```

你将得到图 2-7 所示的弧线。在上述代码的第 28 和 29 行中，你定义了 `xlast` 和 `ylast`。这些是前一个线段末端绘制的最后一个 x 和 y 坐标值。由于你刚刚开始在循环之前绘制弧线，因此这些值最初被设置为弧线的起点，即 p=p1 处。在第 33 行绘制第一个弧线段时，你将需要它们。参数 p、p1、p2 和 dp 与之前相同。想象一下循环 30-35 刚开始运行。第 31 和 32 行计算了第一个线段*终点*的全局坐标，该点位于弧线上距离起点 dp 处。使用先前在第 28 和 29 行中设置的 `xlast` 和 `ylast` 值（即该线段起点的坐标），第 33 行绘制了第一个线段。第 34 和 35 行将第一个线段的终点坐标更新为 `xlast` 和 `ylast`。这些将用作第二个线段的起点坐标。循环继续到弧线的末端，使用前一个线段的终点作为下一个线段的起点。注意在第 30 行中，循环从 p1+dp 开始，即第一个线段的终止角度。这实际上并非必要，循环的起点也可以像之前一样设置为 p1，在这种情况下，第一个线段的长度将为零。循环将像之前一样继续到弧线的末端。

![](img/456962_2_En_2_Fig7_HTML.jpg)

一张图表，垂直轴范围从 0 到 80（从上到下），水平轴范围从 0 到 140（从左到右），绘制了一条从 (30, 59)（标记为 x2, y2）到 (59, 30)（标记为 x1, y1）的向上凸起的曲线。数值为估计值。

图 2-7

使用 `plt.plot()` 线段创建的圆弧

在未来的工作中，你有时会使用由点构成的曲线而不是线段。尽管点的效果不如线段精细，但它们避免了使绘图算法复杂化，而复杂的算法有时会掩盖脚本的逻辑。然而，线段确实能产生更优的结果，因此你也会使用它们。



## 圆形

一个完整的圆就是一段 360^(*°*) 的弧。你可以通过将上一节中弧的起始角度和结束角度分别设为 p1=0 和 p2=360 度来绘制一个完整的圆。这在清单 2-5 的第 24 和 25 行中完成。输出结果如图 2-8 所示。三个圆和一个实心圆盘绘制在不同的位置。它们具有不同的颜色和线宽。绿色圆的一半用实线段绘制，另一半用虚线绘制（第 29-37 行）。绘制实线还是虚线的决定由第 32 行到第 35 行之间的 `if` 逻辑做出。这改变了第 33 行中的 `linestyle` 属性。蓝色实心圆盘是通过绘制半径从 r1=0 到圆盘外半径 r2 的同心圆来制作的。当然，你也可以使用 `np.scatter()` 函数来制作实心圆盘。通过检查清单 2-5 中的脚本，你应该能够理解这里用于创建各种圆的逻辑。

这个程序本可以通过使用函数来缩短。为了清晰起见，它通过使用复制粘贴来重复冗余代码段，保持了原样。

```
1   """
2   CIRCLES
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt

8   plt.axis([-75,75,50,-50])

10  plt.axis('on')
11  plt.grid(True)

13  plt.arrow(0,0,20,0,head_length=4,head_width=3,color='k')
14  plt.arrow(0,0,0,20,head_length=4,head_width=3,color='k')

16  plt.text(16,-3,'x')
17  plt.text(-5,17,'y')

19  #——————————————————————————————————–green circle
20  xc=0
21  yc=0
22  r=40

24  p1=0*np.pi/180
25  p2=360*np.pi/180
26  dp=(p2-p1)/100
27  xlast=xc+r*np.cos(p1)
28  ylast=yc+r*np.sin(p1)
29  for p in np.arange(p1,p2+dp,dp):
30        x=xc+r*np.cos(p)
31        y=yc+r*np.sin(p)
32        if p > 90*np.pi/180 and p < 270*np.pi/180:
33             plt.plot([xlast,x],[ylast,y],color='g',linestyle=':')
34        else:
35             plt.plot([xlast,x],[ylast,y],color='g')
36        xlast=x
37        ylast=y

39  plt.scatter(xc,yc,s=15,color='g')

41  #————————————————————————————————(shorten)————————red circle
42  xc=-20
43  yc=-20
44  r=10

46  p1=0*np.pi/180
47  p2=360*np.pi/180
48  dp=(p2-p1)/100
49  xlast=xc+r*np.cos(p1)
50  ylast=yc+r*np.sin(p1)
51  for p in np.arange(p1,p2+dp,dp):
52        x=xc+r*np.cos(p)
53        y=yc+r*np.sin(p)
54        plt.plot([xlast,x],[ylast,y],linewidth=4,color='r')
55        xlast=x
56        ylast=y

58  plt.scatter(xc,yc,s=15,color='r')

60  #——————————————————————————————(shorten)———————————purple circle
61  xc=20
62  yc=20
63  r=50

65  p1=0*np.pi/180
66  p2=360*np.pi/180
67  dp=(p2-p1)/100
68  xlast=xc+r*np.cos(p1)
69  ylast=yc+r*np.sin(p1)
70  for p in np.arange(p1,p2+dp,dp):
71        x=xc+r*np.cos(p)
72        y=yc+r*np.sin(p)
73        plt.plot([xlast,x],[ylast,y],linewidth=2,color=(.8,0,.8))
74        xlast=x
75        ylast=y

77  plt.scatter(xc,yc,color=(.5,0,.5))

79  #———————————————————————————(shorten)————————————————blue disc
80  xc=-53
81  yc=-30
82  r1=0
83  r2=10
84  dr=1

86  p1=0*np.pi/180
87  p2=360*np.pi/180
88  dp=(p2-p1)/100
89  xlast=xc+r1*np.cos(p1)
90  ylast=yc+r1*np.sin(p1)
91  for r in np.arange(r1,r2,dr):
92        for p in np.arange(p1,p2+dp,dp):
93              x=xc+r*np.cos(p)
94              y=yc+r*np.sin(p)
95              plt.plot([xlast,x],[ylast,y],linewidth=2,color=(0,0,.8))
96              xlast=x
97              ylast=y

99  plt.show()
清单 2-5
程序 CIRCLES
```

![](img/456962_2_En_2_Fig8_HTML.jpg)

一张图表，垂直轴范围从顶部到底部为 -40 到 40，水平轴范围从左到右为 -60 到 60，绘制了一个圆、一个从 -20 到 60 的半圆，以及另外两个小圆。数值为估计值。

图 2-8

由清单 2-5 创建的圆

## 点阵圆盘

图 2-9 展示了使用不同点阵模式创建的两个圆盘。标记为“r,p”的圆盘是通过在传统的极坐标 r,p 阵列中放置点来绘制的，其中 r 是距中心的半径，p 是角度。该算法从清单 2-6 的第 21 行开始。清单 2-6 中的脚本应该是不言自明的。这个图唯一的问题是点不是均匀分布的，而是随着半径的增加而越来越稀疏。这在某些情况下可能是不希望的。

![](img/456962_2_En_2_Fig9_HTML.jpg)

一张图表，垂直轴范围从顶部到底部为 0 到 100，水平轴范围从左到右为 0 到 140，绘制了一个 r p 图，显示了一个具有实心中心、散点线和等弧长的形状。

图 2-9

由清单 2-6 中不同点阵模式创建的圆盘，其中“r,p”包含简单的极坐标，“equal arc”包含修改后的极坐标

从第 38 行开始的“等弧长”圆盘在视觉上看起来更好。与“r,p”圆盘一样，点在径向方向上是等距分布的。然而，在“等弧长”圆盘中，随着半径的增加，每个径向位置在圆周方向上的点数会增多，从而保持点之间的圆周弧长恒定。所使用的模型如图 2-10 所示。dc 是圆盘外边缘 rmax 处点 a 和 b 之间的圆周间距。dp 是到 a 和 b 的半径之间的角度间距。为了在圆盘上实现更均匀的间距，你在所有半径上保持 dc 恒定。一个典型的径向位置显示在 r=rmax/2 处。此半径处的 dc 与 rmax 处的 dc 相同，等于 dc。为了适应这种间距，相邻点之间的角度必须增加到 drp。

在清单 2-6 的第 44 行，圆盘的外半径设置为 20。径向间距在第 45 行设置为 2。请记住，圆弧上两点之间的圆周间距是 r*×*dp，其中 r 是半径，dp 是两点之间的角度，第 46 行计算了 dc，这里你任意地将 rmax 处的点数设置为每 *π* 弧度 40 个（整个圆周上 80 个）。从第 48 行开始的循环从 r=dr 开始，以步长 dr 沿径向方向推进到 rmax。在每个 r 值处，计算保持圆周间距等于 dc 所需的点间角度 dpr（第 49 行）。然后，从第 50 行开始的循环在圆周方向上放置点。

![](img/456962_2_En_2_Fig10_HTML.jpg)

一张图表，垂直轴范围从顶部到底部为 -20 到 80，水平轴范围从左到右为 -20 到 120，绘制了类似蜘蛛网的图案以及用于测量距离的线条。

图 2-10

清单 2-6 使用的“等弧长”圆盘模型

```
1   """
2   DOTDISCS
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np
7   import random as rnd

9   plt.axis([0,150,100,0])

11  plt.axis('off')
12  plt.grid(False)

14  plt.arrow(0,0,20,0,head_length=4,head_width=3,color='k')
15  plt.arrow(0,0,0,20,head_length=4,head_width=3,color='k')

17  plt.text(16,-3,'x')
18  plt.text(-5,17,'y')

20  #————————————————————————————(shorten)—————————————simple r,p dot pattern
21  xc=40
22  yc=25

24  p1=0
25  p2=2*np.pi
26  dp=np.pi/20

28  rmax=20
29  dr=2

31  for r in np.arange(dr,rmax,dr):
32        for p in np.arange(p1,p2,dp):
33              x=xc+r*np.cos(p)
34              y=yc+r*np.sin(p)
35              plt.scatter(x,y,s=2,color='k')

37  #—————————————————————————————————————————equal arc length dot pattern
38  xc=40
39  yc=70

41  p1=0
42  p2=2*np.pi

44  rmax=20
45  dr=2
46  dc=np.pi*rmax/40



48  for r in np.arange(dr,rmax,dr):
49       dpr=dc/r
50       for p in np.arange(p1,p2,dpr):
51            x=xc+r*np.cos(p)
52            y=yc+r*np.sin(p)
53            plt.scatter(x,y,s=2,color='k')

55  #—————————————————————————(缩短———————————————————————————标签
56  plt.text(38,66,'r,p')
57  plt.text(95,66,'等弧')

59  plt.show()
清单 2-6
程序 DOTDISCS
```

## 椭圆

椭圆如图 2-12 所示，由清单 2-7 绘制。清单 2-7 所使用的模型如图 2-11 所示，该图由清单 2-8 绘制。尺寸 a 称为半长轴，因为它指的是较大宽度的一半；b 是半短轴。2a 和 2b 分别是长轴和短轴尺寸。

我们都很熟悉的椭圆方程为

![$$ \frac{x²}{a²}+\frac{y²}{b²}=1 $$](img/456962_2_En_2_Chapter_TeX_Equ7.png)

(2-7)

在 a=b=r 的特殊情况下，它退化为一个圆，如

![$$ {x}²+{y}²={r}² $$](img/456962_2_En_2_Chapter_TeX_Equ8.png)

(2-8)

其中 r 是半径。

绘制椭圆时可采用的一种策略是，从 x=-a 开始，沿 +x 方向前进，利用公式 2-7 计算每个 x 对应的 y 值，然后像之前所做的那样，从上一步的位置绘制一个点或一条线段。y 坐标很容易从公式 2-7 推导得出：

![$$ y=b\sqrt{1-\frac{x²}{a²}} $$](img/456962_2_En_2_Chapter_TeX_Equ9.png)

(2-9)

这看起来相当简单。图 2-12 中的绿色椭圆就是通过这种方式绘制的。然而，存在一个问题。请看清单 2-7 的第 48、49 和 50 行；当 x 接近 +a 时，公式 2-9 和第 48 行中的平方根会给出不确定的结果，因为第 48 行试图对一个非常接近零的数取平方根。这是由于 Python 计算中的舍入误差造成的。其表现是在椭圆的 +a 侧出现了一个缺口。在绘制绿色椭圆的算法中，这个缺口通过第 54 和 55 行来闭合。用这种方法可以得到一个不错的椭圆，但必须小心处理。

另一种方法是使用极坐标，如图 2-11 所示。你需要确定椭圆上一点 (xp,yp) 作为角度 p 函数的坐标。通过改变 p，你将获得绘制椭圆所需的信息。为了确定 (xp,yp) 与 p 的关系，请注意该点位于椭圆与径向线的交点上。该点用红点表示。顺便提一下，如图所示，这个点看起来并不完全位于交点上。这是因为清单 2-8 第 8 行中用于调整 x 轴数值的比例因子略有偏差。该比例因子是通过用尺子粗略测量，然后对计算结果进行四舍五入得到的。由此产生的微小误差在此显现出来。该直线的方程可由下式确定：

![$$ xp=r\;\mathit{\cos}(p) $$](img/456962_2_En_2_Chapter_TeX_Equ10.png)

(2-10)

![$$ yp=r\;\mathit{\sin}(p) $$](img/456962_2_En_2_Chapter_TeX_Equ11.png)

(2-11)

结合以上两式，

![$$ \frac{yp}{xp}=\frac{r\;\mathit{\sin}(p)}{r\;\mathit{\cos}(p)}=\mathit{\tan}(p) $$](img/456962_2_En_2_Chapter_TeX_Equ12.png)

(2-12)

![$$ yp= xp\;\mathit{\tan}(p) $$](img/456962_2_En_2_Chapter_TeX_Equ13.png)

(2-13)

你知道 (xp,yp) 位于直线与椭圆的交点上。这意味着 xp 和 yp 同时满足直线和椭圆的方程。你可以通过将公式 2-13 代入公式 2-7 来确定该点的坐标，

![$$ \frac{xp²}{a²}+\frac{xp²{\mathit{\tan}}²p}{b²}=1 $$](img/456962_2_En_2_Chapter_TeX_Equ14.png)

(2-14)

由此可推导出



![$$ xp= ab{\left[{b}²+{a}²{\mathit{\tan}}²(p)\right]}^{-\frac{1}{2}} $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ15.png)

(2-15)

![$$ yp= ab{\left[{a}²+{b}²\frac{1}{{\mathit{\tan}}²(p)}\right]}^{-\frac{1}{2}} $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ16.png)

(2-16)

![](img/456962_2_En_2_Fig11_HTML.jpg)

一张图表，垂直轴范围从 -40 到 40（自上而下），水平轴范围从 -60 到 60（自左至右），绘制了一个椭圆，中心处有 x 轴和 y 轴，以及两者之间的一条对角线 r。

图 2-11

由代码清单 2-8 创建，并被代码清单 2-7 使用

公式 2-15 和 2-16 在代码清单 2-7 中实现，用于绘制第 20 至 36 行的红色椭圆、第 39 至 55 行的绿色椭圆以及第 58 至 69 行的蓝色椭圆。输出结果如图 2-12 所示。绘制绿色椭圆时，程序从 -a 循环到 +a，并使用公式 2-9 计算 y 值。如前所述，这会在椭圆靠近 x=+a 的端点处导致舍入误差，从而在椭圆上留下一个缺口。第 54 和 55 行对此进行了修正，通过绘制短线段来闭合缺口。请注意，蓝色椭圆是填充的。这是通过第 69 行实现的，该行从椭圆顶部到底部绘制垂直线。

![](img/456962_2_En_2_Fig12_HTML.jpg)

一张图表，垂直轴范围从 -40 到 40（自上而下），水平轴范围从 -60 到 60（自左至右），在中心标记的水平 x 轴和垂直 y 轴上绘制了 3 个椭圆。

图 2-12

由代码清单 2-7 创建的椭圆

```
1   """
2   ELLIPSES
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt

8   plt.axis([-75,75,50,-50])

10  plt.axis('on')
11  plt.grid(True)

13  plt.arrow(0,0,60,0,head_length=4,head_width=3,color='k')
14  plt.arrow(0,0,0,45,head_length=4,head_width=3,color='k')

16  plt.text(58,-3,'x')
17  plt.text(-5,44,'y')

19  #————————————————(shorten)————————————————————————red ellipse
20  a=40
21  b=20.
22  p1=0
23  p2=180*np.pi/180
24  dp=.2*np.pi/180

26  xplast=a
27  yplast=0
28  for p in np.arange(p1,p2,dp):
29          xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
30          yp=np.abs(a*b*(a*a+b*b/(np.tan(p)**2.))**-.5)
31          if p > np.pi/2:
32               xp=-xp
33          plt.plot([xplast,xp],[yplast,yp],color='r')
34          plt.plot([xplast,xp],[-yplast,-yp],color='r')
35          xplast=xp
36          yplast=yp

38  #————————————————————————(shorten)————————————————green ellipse
39  a=20.
40  b=40.
41  xp1=-a
42  xp2=a
43  dx=.1

45  xplast=-a
46  yplast=0
47  for xp in np.arange(xp1,xp2,dx):
48       yp=b*(1-xp**2./a**2.)**.5
49       plt.plot([xplast,xp],[yplast,yp],linewidth=1,color='g')
50       plt.plot([xplast,xp],[-yplast,-yp],linewidth=1,color='g')
51       xplast=xp
52       yplast=yp

54  plt.plot([xplast,a],[yplast,0],linewidth=1,color='g'
55  plt.plot([xplast,a],[-yplast,0],linewidth=1,color='g'

57  #——————————————————————————(shorten)———————————blue ellipse
58  a=5.
59  b=15.
60  p1=0
61  p2=180*np.pi/180
62  dp=.2*np.pi/180

64  for p in np.arange(p1,p2,dp):
65        xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
66        yp=np.abs(a*b*(a*a+b*b/(np.tan(p)**2.))**-.5)
67        if p > np.pi/2:
68             xp=-xp
69        plt.plot([xp,xp],[yp,-yp],linewidth=1,color='b')

71  plt.show()
代码清单 2-7
程序 ELLIPSES
```

（代码清单 2-8 用于创建图 2-11。）

```
1   """
2   ELLIPSEMODEL
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt

8   plt.axis([-75,75,50,-50])

10  plt.axis('on')
11  plt.grid(True)

13  plt.arrow(0,0,60,0,head_length=4,head_width=3,color='k')
14  plt.arrow(0,0,0,40,head_length=4,head_width=3,color='k')

16  plt.text(58,-3,'x')
17  plt.text(-5,40,'y')

19  #——————————————————————————(shorten)        ————————————ellipse
20  a=50.
21  b=30.
22  p1=0.
23  p2=180.*np.pi/180.
24  dp=(p2-p1)/180.

26  xplast=a
27  yplast=0
28  for p in np.arange(p1,p2+dp,dp):
29        xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
30        yp=np.abs(a*b*(a*a+b*b/(np.tan(p)**2.))**-.5)
31        if p > np.pi/2:
32             xp=-xp
33        plt.plot([xplast,xp],[yplast,yp],color='k')
34        plt.plot([xplast,xp],[-yplast,-yp],color='k')
35        xplast=xp
36        yplast=yp

38  #———————————————————————(shorten)————————————————————line
39  plt.plot([0,40],[0,40],color='k')

41  #———————————————————————(shorten————————————————————point
42  p=45.*np.pi/180.
43  xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
44  yp=np.abs(a*b*(a*a+b*b/(np.tan(p)**2.))**-.5)
45  plt.scatter(xp,yp,s=20,color='r')

47  #———————————————————————(shorten)——————————————————labels
48  plt.text(23,-3,'a',color='k')
49  plt.text(-5,15,'b',color='k')
50  plt.text(32,28,'(xp,yp)')
51  plt.text(30,12,'p')
52  plt.text(10,18,'r')

54  #—————————————————————————(shorten)—————————————————p arc
55  p1=0
56  p2=45*np.pi/180
57  dp=(p2-p1)/180
58  r=30
59  for p in np.arange(p1,p2,dp):
60        x=r*np.cos(p)
61        y=r*np.sin(p)
62        plt.scatter(x,y,s=.1,color='r')

64  plt.arrow(25,17.5,-1,1,head_length=3,head_width=2,color='r')

66  plt.show()
代码清单 2-8
程序 ELLIPSEMODEL
```



## 二维平移

在二维空间中，一个物体具有三个独立的自由度：它可以绕垂直于平面的一个轴方向旋转，也可以在平面内沿两个方向（x 和 y）平移。纯平移意味着物体移动而不旋转；纯旋转意味着物体旋转而不平移。图 2-13 中的物体是纯平移的示例。三角形（黑色）已向右平移（移动）到绿色位置（未旋转），然后向下平移至红色位置。使用 Python 实现这一点很简单，尤其是在使用列表时，如代码清单 2-9 所示。例如，要将物体向右移动 dx 量，只需将 dx 加到 x 坐标上并重新绘制即可。类似地，对于 y 方向，只需将 Δy dy 加到 y 坐标上并重新绘制。蓝色小方块通过从第 45 行开始的循环中将 x 坐标递增 10 个单位，从而在绘图区域内平移。

![](img/456962_2_En_2_Fig13_HTML.jpg)

一张图表，垂直轴范围从 0 到 80（从上到下），水平轴范围从 0 到 140（从左到右），绘制了 3 个三角形和 13 个小正方形。

图 2-13

由代码清单 2-9 创建的平移示例

```
1   """
2   二维平移
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt

8   x1=-10
9   x2=140
10  y1=90
11  y2=-10
12  plt.axis([x1,x2,y1,y2])

14  plt.axis('on')
15  plt.grid(True)

17  plt.title('平移')

19  #—————————————————————————————————————————————————三角形
20  x=[20,30,40,20]
21  y=[40,20,40,40]
22  plt.plot(x,y,color='k')
23  plt.plot(x,y,color='k')
24  plt.plot(x,y,color='k')

26  #——————————————————————————————————————平移三角形 dx=60
27  x=[60,70,80,60]
28  plt.plot(x,y,color='g')
29  plt.plot(x,y,color='g')
30  plt.plot(x,y,color='g')

32  #——————————————————————————————————————平移三角形 dy=40
33  y=[80,60,80,80]
34  plt.plot(x,y,color='r')
35  plt.plot(x,y,color='r')
36  plt.plot(x,y,color='r')

38  #——————————————————————————————————————————————————————方块
39  x=[0,0,5,5,0]
40  y=[55,50,50,55,55]
41  plt.plot(x,y,'b')

43  #————————————————————————————————————————————平移方块
44  y=[55,50,50,55,55]
45  for x in np.arange(0,130,10):
46       x=[x,x,x+5,x+5,x]
47       plt.plot(x,y,'b')

49  plt.show()
代码清单 2-9
程序 二维平移
```

## 二维旋转

到目前为止，本章已经介绍了如何使用点和线在二维平面上构建图像。在本节中，您将学习如何在其自身平面内旋转二维平面物体。您可能想要旋转的二维物体可以是矩形，或者更复杂的形状，这些形状通常由任意数量的点和线组成。当然，线由其端点定义，或者如果由点构成，则由一系列点定义。正如您所见，曲线也可以由线段或点构成。如果您能确定如何旋转一个点，那么您就能旋转任何由点定义的平面物体。在第 3 章中，您将把这些概念扩展到三维物体绕三个坐标方向的旋转。

图 2-14 显示了三个坐标系：蓝色的 xg,yg 系统是*全局*坐标系。其数值大小和全局原点 (xg=0, yg=0) 的位置由 `plt.axis([x1,x2,y1,y2])` 语句中的值定义。这是您在绘图时使用的系统。所有绘图坐标都应与此系统相关。例如，如果编写 `plt.scatter(xg,yg)`，那么 xg 和 yg 应相对于图中所示的蓝色 xg,yg 系统。

![](img/456962_2_En_2_Fig14_HTML.jpg)

一张图表，直观展示了二维旋转模型，描绘了物体在二维空间中旋转时的变换过程。该图说明了绕中心点旋转物体的概念。

图 2-14

二维旋转模型

黑色的 x,y 系统是*局部*系统。局部系统中的位置 (xp,yp) 相当于全局系统中的 (xc+xp, yc+yp)。您使用局部系统通过指定构成形状的点的坐标来构建形状。例如，如果您想在绘图区域中的某处绘制一个圆，可以将 (xc,yc) 放在圆心，计算围绕该圆心定义圆的点（参考黑色局部系统），然后通过将每个点平移 xc 和 yc，将它们转换回 xg,yg（蓝色）系统进行绘图。

图 2-14 显示了一个点 P，它顺时针旋转角度 Rz 到达新位置 P^′。红色坐标系旋转了角度 Rz。P 随之旋转。P^′ 在旋转后的坐标系中的坐标 (xp,yp) 与在局部坐标系中的坐标相同。然而，在全局坐标系中，它们显然不同。您现在目标是确定 P^′ 在局部坐标系中的坐标，然后确定其在全局坐标系中的坐标，以便进行绘制。

我使用术语 Rz 来表示角度，因为在 x,y 平面内的顺时针旋转实际上是绕 z 方向的旋转，z 方向指向纸面内部。这在第 1 章中已说明。第 3 章将更详细地解释这一点。

图 2-14 显示了点 P 在未旋转时的位置。它相对于局部 x,y 系统（黑色）的坐标是 (xp,yp)。其位置由向量 **P** 定义，

![$$ \mathbf{p}= xp\hat{\mathbf{i}}+ yp\hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_Equ17.png)

(2-17)

其中 ![$$ \hat{\mathbf{i}} $$](img/456962_2_En_2_Chapter_TeX_IEq3.png) 和 ![$$ \hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_IEq4.png) 分别是 x 和 y 方向的单位向量。

**P** 旋转角度 Rz 后，到达新位置 P′（红色），相对于 x,y（黑色）系统的坐标为 (x^′,y^′)。P′ 由向量 **P′**（红色）定义，如下：

![$$ {\mathbf{p}}^{\prime }=x{p}^{\prime}\hat{\mathbf{i}}+y{p}^{\prime}\hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_Equ18.png)

(2-18)



P^′ 在旋转后的 x^′、y^′ 坐标系中的坐标为 (xp, yp)。因此，P^′ 的位置也可由向量

![$$ {\mathbf{p}}^{\prime }= xp{\hat{\mathbf{i}}}^{\prime }+ yp{\hat{\mathbf{j}}}^{\prime } $$](img/456962_2_En_2_Chapter_TeX_Equ19.png)

(2-19)

定义，其中 ![$$ {\hat{\mathbf{i}}}^{\hbox{'}} $$](img/456962_2_En_2_Chapter_TeX_IEq5.png) 和 ![$$ {\hat{\mathbf{j}}}^{\hbox{'}} $$](img/456962_2_En_2_Chapter_TeX_IEq6.png) 分别是 x^′ 和 y^′ 方向上的单位向量。

此分析假设 x 轴指向右方，y 轴指向下方，z 轴指向屏幕内部。如果 y 轴指向上方，则 z 轴将指向屏幕外部，此时需要采用不同的分析方法。详情请参见附录 D。

你现在的任务是确定 ![$$ {\hat{\mathbf{i}}}^{\hbox{'}} $$](img/456962_2_En_2_Chapter_TeX_IEq7.png) 和 ![$$ {\hat{\mathbf{j}}}^{\hbox{'}} $$](img/456962_2_En_2_Chapter_TeX_IEq8.png) 相对于 ![$$ \hat{\mathbf{i}} $$](img/456962_2_En_2_Chapter_TeX_IEq9.png) 和 ![$$ \hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_IEq10.png) 的关系，然后将它们代入方程 2-19。这将给出 P^′ 在局部 x、y 坐标系中的坐标。只需加上 xc 和 yc，即可得到 P^′ 在全局坐标系中的坐标，这正是绘图所需的。

在 (xc, yc) 处显示了四个单位向量。![$$ \hat{\mathbf{i}} $$](img/456962_2_En_2_Chapter_TeX_IEq11.png) 和 ![$$ \hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_IEq12.png) 指向 x 和 y 方向；![$$ {\hat{\mathbf{i}}}^{\hbox{'}} $$](img/456962_2_En_2_Chapter_TeX_IEq13.png) 和 ![$$ {\hat{\mathbf{j}}}^{\hbox{'}} $$](img/456962_2_En_2_Chapter_TeX_IEq14.png) 指向 x^′ 和 y^′ 方向。通过观察图 2-14，你可以看到方程 2-21 中的第一个 j’ 应该像上面的 î 一样带有帽子符号。

![$$ {\hat{\mathbf{i}}}^{\prime }=\underset{X\; component}{\underbrace{\mathit{\cos}(Rz)}}\kern0.24em \hat{\mathbf{i}}+\underset{Y\; component}{\underbrace{\mathit{\sin}(Rz)}}\kern0.24em \hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_Equ20.png)

(2-20)

![$$ {\hat{\mathbf{j}}}^{\prime }=\underset{X\; component}{\underbrace{\hbox{-} \mathit{\sin}(Rz)}}\kern0.24em \hat{\mathbf{i}}+\underset{Y\; component}{\underbrace{\mathit{\cos}(Rz)}}\kern0.24em \hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_Equ21.png)

(2-21)

将这些代入方程 2-19，得到

![$$ {\mathbf{p}}^{\hbox{'}}= xp\left[\mathit{\cos}(Rz)\hat{\mathbf{i}}+\mathit{\sin}(Rz)\hat{\mathbf{j}}\right]+ yp\left[-\mathit{\sin}(Rz)\hat{\mathbf{i}}+\mathit{\cos}(Rz)\hat{\mathbf{j}}\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ22.png)

(2-22)

这可以分解为 x 和 y 分量，

![$$ {\mathbf{p}}^{\prime }=x{p}^{\prime}\hat{\mathbf{i}}+y{p}^{\prime}\hat{\mathbf{j}} $$](img/456962_2_En_2_Chapter_TeX_Equ23.png)

(2-23)

其中

![$$ x{p}^{\prime }= xp\left[\mathit{\cos}(Rz)\right]+ yp\left[-\mathit{\sin}(Rz)\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ24.png)

(2-24)

![$$ y{p}^{\prime }= xp\left[\mathit{\sin}(Rz)\right]+ yp\left[\mathit{\cos}(Rz)\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ25.png)

(2-25)

最后这两个方程就是将一个点从 (xp, yp) 旋转角度 Rz 到新坐标 (xp^′, yp^′) 所需的全部内容。请注意，这两组坐标 (xp, yp) 和 (xp^′, yp^′) 都是相对于局部 x、y 轴的。然后，可以轻松地通过 xc 和 yc 进行平移，以在全局坐标系中获得它们用于绘图。

在 yp=0 的特殊情况下，即旋转前的 P 位于 x 轴上且 x=xp 时，方程 2-24 和 2-25 退化为

![$$ x{p}^{\prime }= xp\;\mathit{\cos}(Rz) $$](img/456962_2_En_2_Chapter_TeX_Equ26.png)

(2-26)

![$$ y{p}^{\prime }= xp\;\mathit{\sin}(Rz) $$](img/456962_2_En_2_Chapter_TeX_Equ27.png)

(2-27)

这可以从图 2-14 中轻松验证。当然，你关心的是旋转一个最初位于 x、y 平面内任意位置的通用点，因此你需要方程 2-24 和 2-25 中包含的完整公式。这些公式可以用矩阵形式表示为

![$$ \left[\begin{array}{c}x{p}^{\prime}\\ {}y{p}^{\prime}\end{array}\right]=\left[\begin{array}{cc}\mathit{\cos}(Rz)&amp; \hbox{-} \mathit{\sin}(Rz)\\ {}\mathit{\sin}(Rz)&amp; \mathit{\cos}(Rz)\end{array}\right]\left[\begin{array}{c} xp\\ {} yp\end{array}\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ28.png)

(2-28)

可以简写为

![$$ \left[{P}^{\prime}\right]=\left[ Rz\right]\left[P\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ29.png)

(2-29)

[P^′] 和 [P] 矩阵通常被称为*列向量*，因为它们包含了向量 **P** 和 **P′** 的分量。[Rz] 是一个变换矩阵；它将 **P** 向量变换为 **P′** 向量，在此例中是通过旋转角度 Rz 实现的。这些向量如图 2-15 所示，其中 **P** 定义了未旋转点 P1（黑色）的位置，而旋转后的点 P^′（红色）位于 P3。你可以将 [Rz] 重写为

![$$ \left[ Rz\right]=\left[\begin{array}{cc}C\left(1,1\right)&amp; C\left(1,2\right)\\ {}C\left(2,1\right)&amp; C\left(2,2\right)\end{array}\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ30.png)

(2-30)

![$$ C\left(1,1\right)=\mathit{\cos}(Rz) $$](img/456962_2_En_2_Chapter_TeX_Equ31.png)

(2-31)

![$$ C\left(1,2\right)=-\mathit{\sin}(Rz) $$](img/456962_2_En_2_Chapter_TeX_Equ32.png)

(2-32)

![$$ C\left(2,1\right)=\mathit{\sin}(Rz) $$](img/456962_2_En_2_Chapter_TeX_Equ33.png)

(2-33)

![$$ C\left(2,2\right)=\mathit{\cos}(Rz) $$](img/456962_2_En_2_Chapter_TeX_Equ34.png)

(2-34)

方程 2-31 到 2-34 中的定义将用于后续的 Python 程序中。它们表示在 x、y 平面内顺时针方向的旋转，并使用负的 Rz 值进行逆时针旋转。请注意，[Rz] 纯粹是旋转角度 Rz 的函数。

要将 xp^′ 和 yp^′ 转换为 xg 和 yg，只需将 xc 加到 xp^′ 上，将 yc 加到 yp^′ 上，如下所示：

![$$ xg= xc+x{p}^{\prime } $$](img/456962_2_En_2_Chapter_TeX_Equ35.png)

(2-35)

![$$ yg= yc+y{p}^{\prime } $$](img/456962_2_En_2_Chapter_TeX_Equ36.png)

(2-36)

用矩阵形式表示为：

![$$ \left[\begin{array}{c} xg\\ {} yg\end{array}\right]=\left[\begin{array}{c} xc\\ {} yc\end{array}\right]+\left[\begin{array}{cc}\mathit{\cos}(Rz)&amp; \hbox{-} \mathit{\sin}(Rz)\\ {}\mathit{\sin}(Rz)&amp; \mathit{\cos}(Rz)\end{array}\right]\left[\begin{array}{c} xp\\ {} yp\end{array}\right] $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ37.png)

(2-37)

可以简写为



![$$ \underset{global}{\underbrace{\left[ Pg\right]}}=\underset{center}{\underbrace{\left[C\right]}}+\left[ Rz\right]\underset{local}{\underbrace{\left[P\right]}} $$](images/456962_2_En_2_Chapter/456962_2_En_2_Chapter_TeX_Equ38.png)

(2-38)

或以向量形式表示，如图 2-15 所示，

![$$ \mathbf{P}g=C+{\mathbf{P}}^{\prime } $$](img/456962_2_En_2_Chapter_TeX_Equ39.png)

(2-39)

![](img/456962_2_En_2_Fig15_HTML.jpg)

一张图，其垂直轴范围从 0 到 80（自上而下），水平轴范围从 0 到 140（自左向右），绘制了一条水平轴 P 和一条垂直轴，垂直轴上标记了若干个点，这些点与左上角另一组点相连。

图 2-15

点 P1 从 Rz=0°（黑色）旋转至 Rz=30°（绿色）、60°（红色）和 90°（灰色）。从 xg=0, yg=0 到 Rz=60° 的点 3 所绘制的向量，阐释了公式 2-38。由代码清单 2-10 绘制。

作为上述概念的示例，代码清单 2-10 将点 P1 围绕 (xc,yc) 从其原始未旋转位置 (xp,yp)=(60,0) 以 30 度为增量进行旋转。结果如图 2-15 所示。旋转中心 (xc,yc) 的坐标在第 16 和 17 行设置。

代码清单 2-10 的第 28-37 行定义了一个函数 `rotz(xp1,yp1,Rz)`，该函数使用公式 2-31 至 2-34 中变换矩阵 [Rz] 的元素以及旋转角度 Rz 来计算并返回变换后（旋转并平移）的坐标 (xg,yg)。函数 `rotz` 中的第 35 和 36 行将局部坐标关联到 xg,yg 系统以便绘图。请注意，`rotz` 旋转每个点，并在第 35 和 36 行同时将其平移 xc 和 yc。这将坐标置于*全局*系统中，以便绘图。您将点旋转四次：Rz=0,30,60,90。使用函数 `rotz(xp,yp,Rz)` 使您无需为每个点编写变换代码。

第 39 和 40 行将 P 的原始坐标设置为 (60,0)。需要注意的是，这些坐标是相对于旋转中心 (xc,yc) 的。第 43 行开始计算第一个点。此时 Rz=0。第 44 行将 Rz 从度转换为弧度。稍后，我将展示如何使用 `radians()` 函数来完成此操作。第 45 行调用函数 `rotz(xp,yp,Rz)`。xp 和 yp 在第 39 和 40 行设置；Rz 在第 43 行设置。该函数在第 37 行返回旋转点的坐标 (xg,yg)。由于在此第一次变换中 Rz 为零，因此它们与未旋转点 P1 的坐标相同。

点 P2 的绘制从第 50 行开始。您在第 50 行将旋转角度设置为 30 度。流程与之前相同，P2 绘制为灰色点。部分 P3 和 P4 将 Rz 增加到 60 度和 90 度，绘制红色点和最后一个灰色点。

第 74、77、80 和 83 行展示了在绘图上使用 Latex 打印文本。例如，查看第 74 行，

```
plt.text(28,6,r'$\mathbf{C}$',color='k')
```

文本从坐标 xg=28, yg=6 开始。如第 1 章所述，**r** 告诉 Python 将字符串视为原始字符串。这保留了 Latex 代码在美元符号之间所需的反斜杠；在此例中，为 `$\mathbf{C}$`**。** `\mathbf{}` 使花括号 {} 内的内容变为粗体。在第 80 行，`^{\prime}` 在 P 旁边放置了一个上标撇号。如果不包含前缀 `r`，这将无法生效。

```

2   """
3   2DROT1
4   """
5   import matplotlib.pyplot as plt
6   import numpy as np

8   plt.axis([-10,140,90,-10])
9   plt.axis('on')
10  plt.grid(True)

12  #————————————————————————–坐标轴
13  plt.arrow(0,0,40,0,head_length=4,head_width=2,color='b')
14  plt.arrow(0,0,0,40,head_length=4,head_width=2,color='b')

16  xc=40
17  yc=10

19  plt.plot([xc-30,xc+90],[yc,yc],linewidth=1,color='k') #—-X
20  plt.plot([xc,xc],[yc-5,yc+75],linewidth=1,color='k') #—-Y

22  plt.text(30,-2,'Xg',color='b')
23  plt.text(-7,33,'Yg',color='b')
24  plt.scatter(xc,yc,s=20,color='k')
25  plt.text(xc+3,yc-2,'(xc,yc)')

27  #—————————————————–定义旋转矩阵 rz
28  def rotz(xp,yp,rz): #——–xp,yp=相对于 xc,yc 的未旋转坐标
29       c11=np.cos(rz)
30       c12=-np.sin(rz)
31       c21=np.sin(rz)
32       c22=np.cos(rz)
33       xpp=xp*c11+yp*c12 #—-xpp,ypp=相对于 xc,yc 的旋转后坐标
34       ypp=xp*c21+yp*c22
35       xg=xc+xpp #—-xg,yg=相对于 xg,yg 的旋转后坐标
36       yg=yc+ypp
37       return [xg,yg]

39  xp=60 #————————————-第一个点 P1 相对于 xc,yc 的坐标
40  yp=0

42  #——————————————————————————————P1
43  rz=0
44  rz=rz*np.pi/180
45  [xg,yg]=rotz(xp,yp,rz)
46  plt.scatter(xg,yg,s=30,color='k' )
47  plt.text(xg+1,yg+6,'P1',color='k')

49  #——————————————————————————————————P2
50  rz=30
51  rz=rz*np.pi/180
52  [xg,yg]=rotz(xp,yp,rz)
53  plt.scatter(xg,yg,s=30,color='grey')
54  plt.text(xg+1,yg+6,'P2',color='grey')

56  #——————————————————————————————————P3
57  rz=60
58  rz=rz*np.pi/180
59  [xg,yg]=rotz(xp,yp,rz)
60  plt.scatter(xg,yg,s=30,color='r')
61  plt.text(xg+1,yg+6,'P3',color='r')
62  xpp3=xg #——保存以供第 76 行使用
63  ypp3=yg

65  #——————————————————————————————————P4
66  rz=90
67  rz=rz*np.pi/180
68  [xg,yg]=rotz(xp1,yp1,rz)
69  plt.scatter(xg,yg,s=30,color='grey')
70  plt.text(xp2+1,yp2+6,'P4',color='grey')

72  #————————————————————————————————————————————————绘制向量
73  plt.arrow(0,0,xc-4,yc-1,head_length=4,head_width=2,color='k')
74  plt.text(28,6,r'$\mathbf{C}$',color='k')

76  plt.arrow(0,0,xpp3-3,ypp3-3,head_length=4,head_width=2,color='b')
77  plt.text(45,50,r'$\mathbf{Pg}$',color='b')

79  plt.arrow(xc,yc,xpp3-2-xc,ypp3-5-yc,head_length=4,head_width=2,color='r')
80  plt.text(61,40,r'$\mathbf{P^{\prime}}$',color='r')

82  plt.arrow(xc,yc,xp-4,yp,head_length=4,head_width=2,color='k')
83  plt.text(80,yc-2,r'$\mathbf{P}$',color='k')

85  plt.show()
代码清单 2-10
程序 2DROT1
```

![](img/456962_2_En_2_Fig16_HTML.jpg)

一张图，其垂直轴范围从 0 到 100（自上而下），水平轴范围从 0 到 140（自左向右），绘制了一条水平轴和一条垂直轴。坐标轴中心与一个水平矩形和一个倾斜矩形重叠。

图 2-16

根据代码清单 2-11，围绕其中心旋转一个矩形

接下来，您将围绕其中心旋转一个矩形，如图 2-16 所示。旋转中心是位于 (xc,yc) 的点 c。黑色矩形显示了矩形未旋转时的方向。其角点编号为 1-4，如图所示。该程序绘制未旋转的矩形，然后将其围绕点 c 旋转到旋转后的位置，并以红色显示。

由于矩形由其角点定义，您可以通过围绕 c 旋转角点来旋转它。该方法在代码清单 2-11 中有详细说明。首先，绘制未旋转的矩形（黑色）。其四个角点的局部坐标在第 42-49 行中指定，相对于旋转中心 c。这些点在第 51-58 行中被标记并绘制为点，其中局部坐标通过在第 55-58 行添加 xc 和 yc 转换为全局坐标。

接下来，用线条连接角点。第 61-68 行通过 xc 和 yc 平移局部角点坐标。这些点被标记为 xg 和 yg，以指示它们相对于全局绘图轴。它们在第 70 和 71 行被设置为列表，然后在第 73 行绘制，该行在连续的 xg,yg 对之间绘制线条。



请注意第 70 行和第 71 行中坐标对的顺序。当调用第 73 行时，它会将 (xg1,yg1) 连接到 (xg2,yg2)，然后将 (xg2,yg2) 连接到 (xg3,yg3)，依此类推。但当到达角点 4 时，为了闭合矩形，必须将角点 4 连接回角点 1；因此，在第 70 行和第 71 行的末尾，你将 (xg4,yg4) 连接到了 (xg1,yg1)。

旋转矩形的绘制从第 76 行开始。`Rz` 是旋转角度。此处设置为 45 度，然后在第 77 行从度数转换为弧度（你也可以使用 `radians()` 函数来完成此操作）。

函数 `rotz(xp,yp,Rz)` 在第 29-38 行中定义。公式 2-31 到 2-34 中所示的旋转变换矩阵的元素在第 30-33 行中计算。`xp` 和 `yp` 是未旋转点的坐标。`xpp` 和 `ypp`（即 xp^′ 和 yp^′）是旋转系统中的坐标，在第 34 和 35 行中使用公式 2-24 和 2-25 进行计算。`xg` 和 `yg` 是旋转和平移后全局系统中的坐标，在第 36-37 行中根据公式 2-35 和 2-36 进行计算。请注意，这些行旋转了点，并同时将它们相对于点 c 进行了平移。转换后的坐标在第 38 行作为列表返回。

第 80-101 行通过调用函数 `rotz(xp,yp,Rz)` 逐一转换每个角点的坐标。例如，第 80-83 行将角点 1 从局部未旋转坐标 xp1,yp1 转换为全局坐标 xg 和 yg。其余三个点以相同方式转换。连接这些角点的线在第 104-107 行中使用列表以红色绘制。

```
1   """
2   2DROTRECTANGLE
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np

8   plt.axis([-10,150,100,-10])
9   plt.axis('on')
10  plt.grid(True)

12  #————————————————————————————————————————————————————–axes
13  plt.arrow(0,0,40,0,head_length=4,head_width=2,color='b')
14  plt.arrow(0,0,0,40,head_length=4,head_width=2,color='b')
15  plt.text(30,-3,'Xg',color='b')
16  plt.text(-8,34,'Yg',color='b')

18  xc=75 #————————————————–center of rotation
19  yc=50
20  plt.plot([xc-40,xc+60],[yc,yc],linewidth=1,color='grey') #—-X
21  plt.plot([xc,xc],[yc-40,yc+45],linewidth=1,color='grey') #—-Y
22  plt.text(127,48,'X')
23  plt.text(70,90,'Y')

25  plt.scatter(xc,yc,s=20,color='k') #—plot center of rotation
26  plt.text(70,49,'c')

28  #———————————————————————————————————————————-define function rotz
29  def rotz(xp,yp,rz):
30      c11=np.cos(rz)
31      c12=-np.sin(rz)
32      c21=np.sin(rz)
33      c22=np.cos(rz)
34      xpp=xp*c11+yp*c12 #————-relative to xc,yc
35      ypp=xp*c21+yp*c22
36      xg=xc+xpp #—-relative to xg,yg
37      yg=yc+ypp
38      return [xg,yg]

40  #——————————————————————————————————————————–plot unrotated rectangle
41  #—————————————————–rectangle corner coordinates in X,Y system
42  xp1=-20
43  xp2=+20
44  xp3=+20
45  xp4=-20
46  yp1=-5
47  yp2=-5
48  yp3=+5
49  yp4=+5

51  plt.text(50,45,'1') #——————-label
52  plt.text(97,45,'2')
53  plt.text(97,57,'3')
54  plt.text(50,57,'4')
55  plt.scatter(xp1+xc,yp1+yc,s=10,color='k')
56  plt.scatter(xp2+xc,yp2+yc,s=10,color='k')
57  plt.scatter(xp3+xc,yp3+yc,s=10,color='k')
58  plt.scatter(xp4+xc,yp4+yc,s=10,color='k')

60  #——————————————————————————–plot unrotated rectangle
61  xg1=xc+xp1 #——————–corner coordinates in Xg,Yg system
62  yg1=yc+yp1
63  xg2=xc+xp2
64  yg2=yc+yp2
65  xg3=xc+xp3
66  yg3=yc+yp3
67  xg4=xc+xp4
68  yg4=yc+yp4

70  xg=[xg1,xg2,xg3,xg4,xg1]
71  yg=[yg1,yg2,yg3,yg4,yg1]

73  plt.plot((xg),(yg),color='k')

75  #———————————————————————–rotate rectangle corner coordinates
76  rz=45
77  rz=rz*np.pi/180

79  #———————————————————————————————————–point 1
80  xp=xp1
81  yp=yp1
82  [xg,yg]=rotz(xp,yp,rz)
83  [xg1,yg1]=[xg,yg]

85  #———————————————————————————————————–point 2
86  xp=xp2
87  yp=yp2
88  [xg,yg]=rotz(xp,yp,rz)
89  [xg2,yg2]=[xg,yg]

91  #———————————————————————————————————–point 3
92  xp=xp3
93  yp=yp3
94  [xg,yg]=rotz(xp,yp,rz)
95  [xg3,yg3]=[xg,yg]

97  #———————————————————————————————————–point 4
98  xp=xp4
99  yp=yp4
100 [xg,yg]=rotz(xp,yp,rz)
101 [xg4,yg4]=[xg,yg]

103 #———————————————————————————————————–plot rotated rectangle
104 xg=[xg1,xg2,xg3,xg4,xg1]
105 yg=[yg1,yg2,yg3,yg4,yg1]

107 plt.plot(xg,yg,color='r')

109 plt.show()
Listing 2-11
Program 2DROTRECTANGLE
```

总结一下这个过程：首先，使用位于局部 x,y 系统中坐标 xp,yp 的点来构建对象，这里是一个简单的矩形。这是通过指定相对于旋转中心 c 的坐标来完成的。接下来，指定 `Rz`，计算变换矩阵的元素，通过 `Rz` 变换每个坐标，将旋转后的点平移 xc,yc 以将所有点纳入全局 xg,yg 系统，然后进行绘制。变换由函数 `rotz(xp,yp,rz)`** 执行，该函数同时将坐标旋转和平移到 xg,yg 系统中以便绘制。在这个例子中，你首先变换了所有坐标，然后在最后使用列表进行绘制。在某些程序中，你会在变换后立即绘制点或线。

接下来，你将一个矩形绕其左下角旋转。如图 2-17 所示。执行此操作的程序（未列出）与清单 2-11 类似，只是旋转中心更改为

![$$ xc=55 $$](img/456962_2_En_2_Chapter_TeX_Equ40.png)

(2-40)

![$$ yc=55 $$](img/456962_2_En_2_Chapter_TeX_Equ41.png)

(2-41)

并且角点坐标更改为

![$$ xp1=0 $$](img/456962_2_En_2_Chapter_TeX_Equ42.png)

(2-42)

![$$ xp2=+50 $$](img/456962_2_En_2_Chapter_TeX_Equ43.png)

(2-43)

![$$ xp3=+50 $$](img/456962_2_En_2_Chapter_TeX_Equ44.png)

(2-44)

![$$ xp4=0 $$](img/456962_2_En_2_Chapter_TeX_Equ45.png)

(2-45)

![$$ yp1=-10 $$](img/456962_2_En_2_Chapter_TeX_Equ46.png)

(2-46)

![$$ yp2=-10 $$](img/456962_2_En_2_Chapter_TeX_Equ47.png)

(2-47)

![$$ yp3=+0 $$](img/456962_2_En_2_Chapter_TeX_Equ48.png)

(2-48)

![$$ yp4=+0 $$](img/456962_2_En_2_Chapter_TeX_Equ49.png)

(2-49)

这些尺寸是相对于旋转中心 (xc,yc) 的。

![](img/456962_2_En_2_Fig17_HTML.jpg)

一张图表，垂直轴范围从 0 到 100（从上到下），水平轴范围从 0 到 140（从左到右），绘制了一条水平轴和一条垂直轴。轴的中心是一个对角矩形和一个水平矩形的起始点。

图 2-17

矩形绕一个角点的旋转

旋转中心 c 不必与对象相连；只要相对于旋转中心的角点坐标得到更新，你可以将其放在任何位置。

图 2-18 展示了一个构建和旋转圆形对象的示例。显然，如果没有一些显著特征，你将无法判断一个圆是否被旋转了，因此你将起始圆的上半部分设为绿色，下半部分设为红色。你还在直径上添加了一条横条，两端各有一个点。图 2-19 展示了清单 2-12 用于生成图 2-18 所使用的模型。



如图 2-19 和 2-18 所示，并参考代码清单 2-12，你在程序第 41 和 42 行构建了起始圆，其圆心位于 xcc,ycc。该圆半径为 r=10，在第 43 行设定。角度 p 从 p1=0 开始，以步长 dp 递增至 p2=2*π*，见第 45-47 行。请注意，此处未使用角度定义 Rz，因为 p 是围绕点 xcc,ycc（圆心）的局部角度，而非围绕旋转中心 xc,yc。圆周上各点的坐标在第 55 和 56 行以局部坐标计算。当`alpha`=0 时，即生成起始圆。

第 57 行函数调用中使用的`alpha`表明，你可以为角度使用任意名称，即使第 29 行函数定义中使用了 Rz。你只是将函数调用中的一个数值传递给函数。两端使用什么名称无关紧要；函数接收到的值将与调用该函数时传入的值相同。

![](img/456962_2_En_2_Fig18_HTML.jpg)

一张图表，垂直轴范围从 0 到 100（自上而下），水平轴范围从 0 到 140（从左到右），绘制了一条水平轴和一条垂直轴。轴心周围有 5 个圆，其中右侧的圆被标记为起始圆。

图 2-18
从代码清单 2-12 中围绕点 c 旋转的圆

![](img/456962_2_En_2_Fig19_HTML.jpg)

一张图表，垂直轴范围从 0 到 100（自上而下），水平轴范围从 0 到 140（从左到右），绘制了一条水平轴和一条垂直轴，并有两个标记为起始圆和旋转圆的圆。还有若干其他文本描述坐标。

图 2-19
代码清单 2-12 使用的模型

当`alpha`*>*0 时，会绘制另外四个圆。从第 53 行开始的`alpha`循环将圆心(xcc,ycc)以步长`dalpha`（第 51 行设定）顺时针绕旋转中心移动。第 57 行通过调用`rotz`对局部坐标进行变换。在`rotz`函数调用中包含`alpha`的效果是使圆绕其自身圆心(xcc,ycc)旋转。第 58-61 行判断每个圆周点是否位于 p=0 和 p=*π*之间。如果是，则该点绘制为红色，否则为绿色。因此，圆的上半部分为红色，下半部分为绿色。第 62-70 行绘制直径线和端点。

这种方法的一个重要特点是，不仅圆的圆心以步长`dalpha`绕点 c 旋转，而且每个圆本身也绕其自身圆心旋转，这可以从旋转圆中红色和绿色扇区以及直径线的重新定向看出。在下一个程序中，你将使每个圆的圆心绕点 c 旋转，同时保持每个圆不绕其自身圆心旋转。

为什么在这个演示中我要使用圆？主要是为了说明如何在相对于旋转中心的任意位置构建圆形形状并旋转它们。同时，我也在说明了解旋转中心位置的重要性；它不一定与圆心相同。

在本例中，你是在圆的平面内进行旋转，这诚然不太直观。但稍后，当我演示如何在三维空间中旋转物体（例如圆）时，这些概念将变得非常有用。以圆为例，当它在其平面外旋转时，会生成一个椭圆，这对于在三维空间中描绘圆柱体和球体等圆形和球形物体至关重要。只需将一个圆绕某个坐标方向旋转出平面，你就会得到一个椭圆。

```
1   """
2   2DROTCIRCLE1
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np

8   plt.axis([-10,150,100,-10])
9   plt.axis('on')
10  plt.grid(True)

12  #————————————————————————————————————————————————————–axes
13  plt.arrow(0,0,40,0,head_length=4,head_width=2,color='b')
14  plt.arrow(0,0,0,40,head_length=4,head_width=2,color='b')
15  plt.text(30,-3,'Xg',color='b')
16  plt.text(-8,34,'Yg',color='b')

18  xc=80 #————————————————–center of rotation
19  yc=30
20  plt.plot([xc-50,xc+60],[yc,yc],linewidth=1,color='grey') #—-X
21  plt.plot([xc,xc],[yc-35,yc+60],linewidth=1,color='grey') #—-Y
22  plt.text(xc+50,yc-2,'X')
23  plt.text(xc-5,yc+55,'Y')

25  plt.scatter(xc,yc,s=20,color='k') #—plot center of rotation
26  plt.text(xc-5,yc-3,'c')

28  #———————————————————————————————————————–define rotation matrix Rz
29  def rotz(xp,yp,rz):
30       c11=np.cos(rz)
31       c12=-np.sin(rz)
32       c21=np.sin(rz)
33       c22=np.cos(rz)
34       xpp=xp*c11+yp*c12 #—-rotated coordinates relative to xc,yc
35       ypp=xp*c21+yp*c22
36       xg=xc+xpp #—-rotated coordinates relative to xg,yg
37       yg=yc+ypp
38       return [xg,yg]

40  #——————————————————————————————————————————————————plot circles
41  xcc=25 #–xcc,ycc=center of starting circle in local X,Y system
42  ycc=0
43  r=10 #—radius

45  p1=0 #——–p1,p2=angles around circle center
46  p2=2*np.pi
47  dp=(p2-p1)/100

49  alpha1=0 #—–angles around xc,yc
50  alpha2=2*np.pi
51  dalpha=(alpha2-alpha1)/5

53  for alpha in np.arange(alpha1,alpha2,dalpha):
54        for p in np.arange(p1,p2,dp):
55             xp=xcc+r*np.cos(p) #——xp,yp=coordinates relative to local X,Y system
56             yp=ycc+r*np.sin(p)
57             [xg,yg]=rotz(xp,yp,alpha)
58             if p < np.pi:
59                  plt.scatter(xg,yg,s=1,color='r') #——plot lower half red
60             else:
61                  plt.scatter(xg,yg,s=1,color='g') #——plot upper half green
62             xp1=xcc+r #——plot diameter bars and bar end points
63             yp1=0
64             [xg1,yg1]=rotz(xp1,yp1,alpha)
65             xp2=xcc-r
66             yp2=0
67             [xg2,yg2]=rotz(xp2,yp2,alpha)
68             plt.plot([xg1,xg2],[yg1,yg2],color='b')
69             plt.scatter(xg1,yg1,s=10,color='b')
70             plt.scatter(xg2,yg2,s=10,color='b')

72  plt.text(xc+31,yc-13,'starting circle')
73  plt.arrow(xc+31,yc-13,-3,2,head_length=2,head_width=1)

75  plt.show()
代码清单 2-12
程序 2DROTCIRCLE1
```

如图 2-20 所示，代码清单 2-13 以角度`dalpha`为增量旋转起始圆，同时保持每个圆的方向不变。该程序与前一个程序类似，不同之处在于，只有每个圆的局部圆心绕点 c 旋转，而由起始圆定义的圆周点则保持不旋转。该程序应不言自明。

请注意代码清单 2-12 和 2-13 之间的区别。在代码清单 2-12 中，旋转发生在第 53-70 行。在每个角度`alpha`处，圆周上各点的坐标在第 55 和 56 行确定。然后，这些坐标在第 57 行使用函数`rotz(xp,yp,alpha)`进行变换。也就是说，圆周上的每个点都旋转了角度`alpha`。这具有旋转整个圆的效果，如图 2-18 所示。然而，在代码清单 2-13 中，绘图在第 41-68 行完成。这里只有圆心在第 50 和 51 行被旋转。在第 55 行，`rotz(xp,yp,0)`在其参数中使用了角度 p=0。这具有不旋转圆本身、仅旋转其圆心的效果，如图 2-20 所示。

![](img/456962_2_En_2_Fig20_HTML.jpg)



一个垂直轴范围从 0 到 100（自上而下）、水平轴范围从 0 到 140（从左到右）的图形绘制了一条水平轴和一条垂直轴。轴心周围环绕着 5 个圆，其中右侧的圆被标记为起始圆。

图 2-20

圆心围绕点 c 旋转的圆（来自清单 2-13）

你应该使用哪种旋转方法：图 2-18 所示的方法还是图 2-20 所示的方法？这取决于你的应用场景。在一种情况下，你可能希望整个物体（包括构成它的点）围绕一个中心旋转；而在另一种情况下，你可能只希望物体的中心旋转，而物体本身保持其原始方向。见图 2-21。

![](img/456962_2_En_2_Fig21_HTML.jpg)

一个垂直轴范围从 0 到 100（自上而下）、水平轴范围从 0 到 140（从左到右）的图形绘制了一条水平轴和一条垂直轴，并带有两个分别标记为“起始圆”和“旋转圆”的圆。还给出了其他一些标记和细节。

图 2-21

清单 2-13 使用的模型

```
1   """
2   2DROTCIRCLE2
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np

8   plt.axis([-10,150,100,-10])
9   plt.axis('on')
10  plt.grid(True)

12  #————————————————————————(shorten)————————————————————————————–axes
13  plt.arrow(0,0,40,0,head_length=4,head_width=2,color='b')
14  plt.arrow(0,0,0,40,head_length=4,head_width=2,color='b')
15  plt.text(30,-3,'Xg',color='b')
16  plt.text(-8,34,'Yg',color='b')

18  xc=80 #—————————————————center of rotation
19  yc=30
20  plt.plot([xc-50,xc+60],[yc,yc],linewidth=1,color='grey') #—-X
21  plt.plot([xc,xc],[yc-35,yc+60],linewidth=1,color='grey') #—-Y
22  plt.text(xc+50,yc-2,'X')
23  plt.text(xc-5,yc+55,'Y')

25  plt.scatter(xc,yc,s=20,color='k') #—plot center of rotation
26  plt.text(xc-5,yc-3,'c')

28  #————————————————————————————————————————define rotation matrix Rz
29  def rotz(xp,yp,rz):
30       c11=np.cos(rz)
31       c12=-np.sin(rz)
32       c21=np.sin(rz)
33       c22=np.cos(rz)
34       xpp=xp*c11+yp*c12 #—-relative to xc,yc
35       ypp=xp*c21+yp*c22
36       xg=xc+xpp #—-relative to xg,yg
37       yg=yc+ypp
38       return [xg,yg]

40  #————————————————————————shorten————————————————————plot circles
41  p1=0
42  p2=2*np.pi
43  dp=(p2-p1)/100

45  alpha1=0
46  alpha2=2*np.pi
47  dalpha=(alpha2-alpha1)/5

49  for alpha in np.arange(alpha1,alpha2,dalpha):
50        xcc=25*np.cos(alpha)
51        ycc=25*np.sin(alpha)
52        for p in np.arange(p1,p2,dp):
53             xp=xcc+r*np.cos(p)
54             yp=ycc+r*np.sin(p)
55             [xg,yg]=rotz(xp,yp,0)
56             if p < np.pi:
57                  plt.scatter(xg,yg,s=1,color='r')
58             else:
59                  plt.scatter(xg,yg,s=1,color='g')
60             xp1=xcc+r
61             yp1=ycc+0
62             [xg1,yg1]=rotz(xp1,yp1,0)
63             xp2=xcc-r
64             yp2=ycc+0
65             [xg2,yg2]=rotz(xp2,yp2,0)
66             plt.plot([xg1,xg2],[yg1,yg2],color='b')
67             plt.scatter(xg1,yg1,s=10,color='b')
68             plt.scatter(xg2,yg2,s=10,color='b')

70  plt.text(xc+34,yc-10,'starting circle')
71  plt.arrow(xc+34,yc-10,-2,2,head_length=1,head_ width=1)

73  plt.show()
清单 2-13
程序 2DROTCIRCLE2
```

## 总结

在本章中，你了解了如何使用点和线在二维空间中构建形状。你学习了相对坐标的概念，特别是*局部坐标系*，它用于构建相对于某个中心的坐标值图像，该中心在旋转时可用作旋转中心；以及用于绘图的*全局坐标系*。你了解了局部坐标必须转换为全局坐标系才能进行绘图，全局坐标系的原点通过`plt.axes()`函数定义。你了解了如何用点构建线；如何将彩色点排列成艺术图案；以及如何使用点和线段绘制弧线、圆盘、圆和椭圆。然后你学习了平移（简单）和旋转（不那么简单）的概念。你将所有这些应用于点、矩形和圆。在下一章中，你将把这些概念扩展到三维空间。

# 3. 三维图形

在本章中，你将学习如何在三维空间中创建、平移和旋转三维物体。你还将学习如何将它们投影并显示在计算机屏幕的二维表面上。通常，物体的移动同时涉及平移和旋转。我在前一章中讨论了二维情况。你了解到二维平移非常简单：只需在 x 坐标上加减一个量即可在 x 方向平移，y 方向同理。在三维空间中，平移仍然很简单，尽管现在你可以在第三个维度（z 方向）上进行平移，只需在物体的 z 坐标上加减一个量即可。然而，旋转则是另一回事。其分析方法遵循你在二维中使用的方法，但由于现在你可以围绕三个坐标方向旋转物体，因此情况变得复杂。在本章中，我将不再进一步讨论三维平移，而是集中讨论三维旋转。



## 三维坐标系

在之前关于二维旋转的讨论中，你是在二维的 x、y 平面内旋转二维物体。现在，通过引入第三个轴——z 轴，你将把这些概念扩展到三维空间，如图 3-1 所示。请注意，z 轴指向屏幕内部，而非外部。这并非随意选择。我们遵循的是*右手定则*，即通过将 x 轴向 y 轴旋转它们之间较小的角度来确定正 z 轴的方向。正 z 轴将指向一个右旋螺钉按此方式旋转时前进的方向。在这种情况下，螺钉将旋入屏幕内部；这也就是正 z 轴的方向。我们也可以基于左手系构建一整套数学理论，但最普遍采用的约定是右手系。有些书籍和论文将坐标轴标记为 x1、x2、x3。遵循右手定则，x3 的方向可通过将 x1 旋转至 x2 来确定，如上所述。在本书中，我们将继续使用 x、y、z 来表示方向。

![](img/456962_2_En_3_Fig1_HTML.jpg)

一张电脑显示器的插图，屏幕上显示着一个图形。这个三维图形有 X、Y、Z 轴，并绘制了一个长方体，其顶点位于原点和坐标为 (x, y, z) 的点 p 之间。

图 3-1

点 P 坐标为 (x,y,z) 的三维坐标轴

现在应该清楚为什么我在之前讨论二维旋转时使用了符号 Rz；它指的是绕 z 轴的旋转。当 x 轴向右、y 轴向下时，这在 xy 平面内表现为顺时针旋转。如果 x 轴向右、y 轴向上，那么 z 轴将指向屏幕外，绕 z 轴的正向旋转将表现为逆时针。

沿用二维旋转分析中使用的方法，在本章的剩余部分，我将讨论分别绕 x、y、z 轴的旋转，然后讨论绕所有三个轴的组合旋转。顺便提一下，例如，当我说“绕 x 轴旋转”时，我暗示这等同于“绕 x *方向*旋转”，对于 y 和 z 方向也是如此。虽然绕一条平行于 x 轴的假想轴旋转与绕 x 轴旋转并不完全相同，但正如你将看到的，其区别仅在于平移。我将互换使用“绕 x 轴”和“绕 x 方向”这两个术语，除非可能引起混淆。

图 3-2 展示了右手 xyz 系统。想象你站在原点，沿着 x 轴方向向外看。如果你顺时针转动一个右旋螺钉，它将沿着正 x 轴方向前进。双箭头是表示右手旋转方向 Rx 的常规方式；Ry 和 Rz 同理。

为什么我选择将坐标系定向为如图 3-2 所示？标准的 `matplotlib` 使用了不同的方向，例如在 [`https://matplotlin.org/mpl_toolkits/mplot3d/tutorial.html#scatter-plots`](https://matplotlin.org/mpl_toolkits/mplot3d/tutorial.html%2523scatter-plots) 中所示。

![](img/456962_2_En_3_Fig2_HTML.jpg)

一个带有 X、Y、Z 轴标签的三维笛卡尔坐标系。Rz 和 Ry 分别沿 Z 轴和 Y 轴，为顺时针旋转。Rx 沿 X 轴，为逆时针旋转。

图 3-2

显示绕每个坐标方向右手旋转的三维坐标轴

如前所述，图 3-2 中的方向更直观一些。被构建的物体位于由 x、y、z 轴定义的空间内部。在这种情况下，观察者位于该空间之外向内观察。物体可以随意平移和旋转，以提供任何所需的视角。你可以直视一个物体，或者从上方或下方观察它，如第 10 章中土星的图像所示。另一方面，`matplotlib` 的方向是数据绘图中常用的方向，也是你在第 9 章中为此目的将使用的方向；请查看图 9-1 至 9-5。如果你更喜欢标准的 `matplotlib` 系统，很容易切换到那个方向；只需将坐标轴旋转到你想要的任何方向即可，就像在第 9 章中所做的那样，为了让 z 轴指向上方，你绕全局 x 方向旋转 -100 度（使 z 轴略微前倾），绕全局 y 轴旋转 -135 度，并绕全局 z 方向旋转 +8 度（参见清单 9-1 中的第 191-193 行）。你可以通过绕全局轴进行小幅旋转来微调方向。完成本章后，你会发现，如果需要，可以轻松地为背景平面添加阴影，就像在 `matplotlib` 中所示的那样。只要遵循右手定则，你可以任意定向坐标轴。



## 投影到坐标平面

我们如何将三维物体显示在二维计算机显示器上？方法是将物体投影到三个二维坐标平面（x,y；x,z；y,z）中的任意一个上，然后将该图像绘制在显示器上。图 3-3 展示了一条从 A 到 B 的三维线段（黑色）。从绘图空间上方俯视 x,z 平面，你会看到它是一条红色线段，这是黑色线段在 x,z 平面上的投影。类似地，绿色线段显示的是它在 y,z 平面上的投影；蓝色线段则是它在 x,y 平面上的投影。我将只使用其中一种投影进行可视化，通常是 x,y 投影。

![](img/456962_2_En_3_Fig3_HTML.jpg)

一个三维笛卡尔坐标系绘制了一条从点 A (x A, y A, z A) 到点 B (x B, y B, z B) 的向下倾斜线段。三条代表不同视角的线段分别绘制在 (z A, x A) 与 (z B, x B)、(x A, y A) 与 (x B, y B) 以及 (z A, y A) 与 (z B, y B) 之间的各个平面上。

图 3-3

一条三维线段（黑色）在三个坐标平面上的投影：红色是 x,z 投影，绿色是 y,z 投影，蓝色是 x,y 投影

x,y 投影的获取方式很简单：在 x,y 平面中绘制点的 x 和 y 坐标；对于一条线段，你只需绘制连接其端点坐标的线段。以黑色线段为例，它从空间坐标 (xA,yA,zA) 延伸到 (xB,yB,zB)，你需要在 xA,yA 和 xB,yB 之间绘制一条线段：

```
plt.plot([xA,xB],[yA,yB],color='b')
```

注意在 x,y 平面中 z=0。

这样就得到了蓝色线段，即如图 3-4 所示的 x,y 平面投影。如果你想获得俯视图，则需要绘制黑色线段的 z,x 坐标。如果使用常规坐标轴绘图（x 从左到右，y 在左侧向下延伸），y 轴会替代 z 轴。这相当于绕 x 轴旋转 -90 度。然后在线段的 z 和 x 坐标之间进行绘制：

![](img/456962_2_En_3_Fig4_HTML.jpg)

一个二维笛卡尔坐标系，显示 x-y 平面的第四象限。一条向下倾斜的线段绘制在 (x A, y A) 与 (x B, y B) 之间。

图 3-4

一条三维线段在 x,y 平面上的投影

```
plt.plot([zA,zB],[xA,xB],color='r')
```

得到红色线段。要获得绿色的 y,z 投影，使用以下命令绘制 z 和 y 坐标：

```
plt.plot([zA,zB],[yA,yB],color='g')
```

在这种情况下，你必须重新调整屏幕坐标轴的方向，使得 +z 从屏幕顶部从左向右延伸，y 轴沿右侧向下延伸。这将从 x,y,z 坐标系的*外部*提供一个 z,y 视图。

请注意，在投影到 x,y 平面的情况下，你不会用到物体的 z 坐标。但执行旋转操作时仍然需要这些坐标。类似地，对于其他投影，虽然某个坐标在投影时不需要，但在旋转时却是必需的，因此必须将其纳入分析。

为了简化所有操作，在后续的大部分工作中你将使用 x,y 投影。正如你将看到的，绕三个坐标方向旋转物体，并将其 (x,y) 坐标投影到 x,y 平面上，就能生成一个三维视图。

三维物体在二维坐标平面上的投影被称为*等轴测投影*。它们常用于工程和制图领域。这些图像看起来与人眼所见或照片中的景象不同，因为缺少了艺术家所说的*透视缩短*（通常称为*透视*）。作为透视缩短（或透视）的一个例子，如果你沿着铁路旁一排伸向远方的电线杆看去，离你最近的电线杆看起来会比远处的更高，而铁轨在接近地平线时似乎会交汇在一起。是什么导致了这种现象？原因很简单，因为眼睛在远处需要覆盖的区域比近处更大。对于电线杆来说，这是因为远处的垂直空间更大，所以高度相同的电线杆只占据了其中较小的比例；对于铁轨来说，则是水平空间的扩展使得轨道之间的间距看起来缩小为零。见图 3-5。等轴测投影不考虑透视缩短，但在第 4 章讨论透视变换时将会涉及。

![](img/456962_2_En_3_Fig5_HTML.jpg)

两个图表展示了铁路沿线一排电线杆的等轴测视图和透视图。在等轴测视图中，整条铁路上的电线杆高度相同。在透视图中，电线杆的高度随着沿铁轨的距离增加而减小。

图 3-5

等轴测视图与透视图对比

虽然你已经了解了如何将一条简单的三维线段及其端点投影到三个坐标平面上，但你也可以处理由多个点和线段组成的更复杂的物体。正如你所见，即使是一个圆，也可以仅由点（点阵）或线段以任意所需的精细度构建，并投影到坐标平面上。

尽管这是一个简单的例子，但三维线段说明了你在后续工作中将使用的方法：在三维 x,y,z 空间中，用具有坐标 (x,y,z) 的点和线段来定义一个形状；通过旋转和平移对其进行操作；将其投影到 x,y 平面上；然后使用它们的 x 和 y 坐标进行绘制。这样，你就能够将一个三维物体投影到你的电脑显示器屏幕上。

在三维空间中旋转一个点，意味着绕 x、y 和 z 方向旋转它。你在前一章已经了解了如何绕 z 方向进行二维旋转，即 Rz。在这里，你将推导出绕 y、x 和 z 方向进行三维旋转的变换。



## 绕 y 轴旋转

图 3-6 展示了绕 y 轴旋转 Ry 的单位向量几何关系。这是从 x,y,z 系统顶部向下观察所看到的视图。y 轴垂直于纸面向里。

![](img/456962_2_En_3_Fig6_HTML.jpg)

X-Z 平面内单位向量绕 y 轴旋转的示意图。向量 k 和 i 分别位于第一象限的 Z 轴和 X 轴上。这些垂直向量从 X 轴开始顺时针旋转 Ry 角度，得到 k' 和 i'。

图 3-6

绕 y 轴旋转的单位向量。这是从绘图空间上方俯视的视图。y 轴垂直于纸面向里。

沿用第 2 章中使用的方法，一个初始位置由向量 **P** 定义的点被旋转到 **P**^′。在 x,y,z（未旋转）和 x',y',z'（已旋转）坐标系中，定义 P 和 P' 位置的向量分别为：

![$$ \mathbf{P}= xp\hat{\mathbf{i}}+ yp\hat{\mathbf{j}}+ zp\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ1.png)

(3-1)

![$$ {\mathbf{P}}^{\hbox{'}}={xp}^{\hbox{'}}\hat{\mathbf{i}}+{yp}^{\hbox{'}}\hat{\mathbf{j}}+{zp}^{\hbox{'}}\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ2.png)

(3-2)

![$$ {\mathbf{P}}^{\hbox{'}}= xp{\hat{\mathbf{i}}}^{\hbox{'}}+ yp\overset{\hat{\mkern6mu} \hbox{'}}{\mathbf{j}}+ zp\overset{\hat{\mkern6mu} \hbox{'}}{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ3.png)

(3-3)

其中，![$$ \hat{\mathbf{i}} $$](img/456962_2_En_3_Chapter_TeX_IEq1.png)、![$$ \hat{\mathbf{i}} $$](img/456962_2_En_3_Chapter_TeX_IEq2.png) 和 ![$$ \hat{\mathbf{i}} $$](img/456962_2_En_3_Chapter_TeX_IEq3.png) 是 x、y、z 方向的单位向量，而 ![$$ \hat{\mathbf{i}} $$](img/456962_2_En_3_Chapter_TeX_IEq4.png)、![$$ \hat{\mathbf{i}} $$](img/456962_2_En_3_Chapter_TeX_IEq5.png) 和 ![$$ \hat{\mathbf{i}} $$](img/456962_2_En_3_Chapter_TeX_IEq6.png) 是 x^′、y^′、z^′ 方向的单位向量。从图 3-6 可以看出：

![$$ {\hat{\mathbf{i}}}^{\hbox{'}}=\mathit{\cos}(Ry)\;\hat{\mathbf{i}}+(0)\hat{\mathbf{j}}-\mathit{\sin}(Ry)\;\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ4.png)

(3-4)

![$$ {\hat{\mathbf{j}}}^{\hbox{'}}=(0)\;\hat{\mathbf{i}}+(1)\hat{\mathbf{j}}+(0)\;\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ5.png)

(3-5)

![$$ {\hat{\mathbf{k}}}^{\hbox{'}}=\mathit{\sin}(Ry)\;\hat{\mathbf{i}}+(0)\hat{\mathbf{j}}+\mathit{\cos}(Ry)\;\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ6.png)

(3-6)

将它们代入方程 3-3 得到：

![$$ {\mathbf{P}}^{\hbox{'}}= xp\;\left[\mathit{\cos}(Ry)\;\hat{\mathbf{i}}-\mathit{\sin}(Ry)\;\hat{\mathbf{k}}\right]+ yp\hat{\mathbf{j}}+ zp\;\left[\mathit{\sin}(Ry)\;\hat{\mathbf{i}}+\mathit{\cos}(Ry)\;\hat{\mathbf{k}}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ7.png)

(3-7)

分离出 **i**、**j** 和 **k** 分量，得到：

![$$ {\mathbf{P}}^{\hbox{'}}=\underset{xp\hbox{'}}{\underbrace{\left[ xpcos(Ry)+ zp\;\mathit{\sin}(Ry)\right]}}\;\hat{\mathbf{i}}+\underset{yp\hbox{'}}{\underbrace{\left[ yp\right]}}\;\hat{\mathbf{j}}+\underset{zp\hbox{'}}{\underbrace{\left[- xp\;\mathit{\sin}(Ry)+ zp\;\mathit{\cos}(Ry)\right]}}\;\hat{\mathbf{k}} $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ8.png)

(3-8)

![$$ {xp}^{\hbox{'}}= xp\;\mathit{\cos}(Ry)+ zp\;\mathit{\sin}(Ry) $$](img/456962_2_En_3_Chapter_TeX_Equ9.png)

(3-9)

![$$ {yp}^{\hbox{'}}= yp $$](img/456962_2_En_3_Chapter_TeX_Equ10.png)

(3-10)

![$$ {zp}^{\hbox{'}}=- xp\;\mathit{\sin}(Ry)+ zp\;\mathit{\cos}(Ry) $$](img/456962_2_En_3_Chapter_TeX_Equ11.png)

(3-11)

方程 3-9 到 3-11 给出了旋转后的点在局部 x,y,z 坐标系中的坐标。当然，方程 3-10 中 yp′=yp，因为 y 坐标在绕 y 轴旋转时保持不变。

方程 3-9、3-10 和 3-11 可以用矩阵形式表示，如方程 3-12 所示：

![$$ \left[\begin{array}{c}{xp}^{\hbox{'}}\\ {}{yp}^{\hbox{'}}\\ {}{zp}^{\hbox{'}}\end{array}\right]=\left[\begin{array}{ccc}\mathit{\cos}(Ry)&amp; 0&amp; \mathit{\sin}(Ry)\\ {}0&amp; 1&amp; 0\\ {}-\mathit{\sin}(Ry)&amp; 0&amp; \mathit{\cos}(Ry)\end{array}\right]\;\left[\begin{array}{c} xp\\ {} yp\\ {} zp\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ12.png)

(3-12)

这可以简写为：

![$$ \left[{P}^{\hbox{'}}\right]=\left[ Ry\right]\;\left[P\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ13.png)

(3-13)

[Ry]，即 *y 轴旋转的变换矩阵*，为：

![$$ \left[ Ry\right]=\left[\begin{array}{ccc} Cy\left(1,1\right)&amp; Cy\left(1,2\right)&amp; Cy\left(1,3\right)\\ {} Cy\left(2,1\right)&amp; Cy\left(2,2\right)&amp; Cy\left(2,3\right)\\ {} Cy\left(3,1\right)&amp; Cy\left(3,2\right)&amp; Cy\left(3,3\right)\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ14.png)

(3-14)

![$$ Cy\left(1,1\right)=\mathit{\cos}(Ry) $$](img/456962_2_En_3_Chapter_TeX_Equ15.png)

(3-15)

![$$ Cy\left(1,2\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ16.png)

(3-16)

![$$ Cy\left(1,3\right)=\mathit{\sin}(Ry) $$](img/456962_2_En_3_Chapter_TeX_Equ17.png)

(3-17)

![$$ Cy\left(2,1\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ18.png)

(3-18)

![$$ Cy\left(2,2\right)=1 $$](img/456962_2_En_3_Chapter_TeX_Equ19.png)

(3-19)

![$$ Cy\left(2,3\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ20.png)

(3-20)

![$$ Cy\left(3,1\right)=-\mathit{\sin}(Ry) $$](img/456962_2_En_3_Chapter_TeX_Equ21.png)

(3-21)

![$$ Cy\left(3,2\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ22.png)

(3-22)

![$$ Cy\left(3,3\right)=\mathit{\cos}(Ry) $$](img/456962_2_En_3_Chapter_TeX_Equ23.png)

(3-23)

这些元素将在后续的程序中使用。



## 绕 x 方向旋转

图 3-7 展示了绕 x 方向旋转的单位向量几何关系。

![](img/456962_2_En_3_Fig7_HTML.jpg)

Z-Y 平面图，展示了绕 x 轴旋转的单位向量。向量 k 和 j 分别位于第三象限的 Z 轴和 Y 轴上。垂直向量从 Y 轴开始，逆时针向上旋转 Rx 角度，得到 k' 和 j'。

图 3-7

绕 x 方向旋转的单位向量。x 轴垂直于纸面向里

可以看到

![$$ {\hat{\mathbf{i}}}^{\hbox{'}}=(1)\;\hat{\mathbf{i}}+(0)\hat{\mathbf{j}}+(0)\;\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ24.png)

(3-24)

![$$ {\hat{\mathbf{j}}}^{\hbox{'}}=(0)\;\hat{\mathbf{i}}+\mathit{\cos}(Rx)\;\hat{\mathbf{j}}+\mathit{\sin}(Rx)\;\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ25.png)

(3-25)

![$$ {\hat{\mathbf{k}}}^{\hbox{'}}=(0)\;\hat{\mathbf{i}}-\mathit{\sin}(Rx)\;\hat{\mathbf{j}}+\mathit{\cos}(Rx)\;\hat{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ26.png)

(3-26)

按照上一节的方法，

![$$ {\mathbf{P}}^{\hbox{'}}= xp\overset{\hat{\mkern6mu} \hbox{'}}{\mathbf{i}}+ yp\overset{\hat{\mkern6mu} \hbox{'}}{\mathbf{j}}+ zp\overset{\hat{\mkern6mu} \hbox{'}}{\mathbf{k}} $$](img/456962_2_En_3_Chapter_TeX_Equ27.png)

(3-27)

![$$ {\mathbf{P}}^{\hbox{'}}= xp\;\hat{\mathbf{i}}+ yp\;\left[\mathit{\cos}(Rx)\;\hat{\mathbf{j}}+\mathit{\sin}(Rx)\;\hat{\mathbf{k}}\right]+ zp\;\left[-\mathit{\sin}(Rx)\;\hat{\mathbf{j}}+\mathit{\cos}(Rx)\;\hat{\mathbf{k}}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ28.png)

(3-28)

![$$ =\underset{xp\hbox{'}}{\underbrace{xp}}\;\hat{\mathbf{i}}+\underset{yp\hbox{'}}{\underbrace{\left[ yp\;\mathit{\cos}(Rx)- zp\;\mathit{\sin}(Rx)\right]}}\;\hat{\mathbf{j}}+\underset{zp\hbox{'}}{\underbrace{\left[ yp\;\mathit{\sin}(Rx)+ zp\;\mathit{\cos}(Rx)\right]}}\;\hat{\mathbf{k}} $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ29.png)

(3-29)

用矩阵形式表示为

![$$ \left[\begin{array}{c}{xp}^{\hbox{'}}\\ {}{yp}^{\hbox{'}}\\ {}{zp}^{\hbox{'}}\end{array}\right]=\left[\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; \mathit{\cos}(Rx)&amp; -\mathit{\sin}(Rx)\\ {}0&amp; \mathit{\sin}(Rx)&amp; \mathit{\cos}(Rx)\end{array}\right]\;\left[\begin{array}{c} xp\\ {} yp\\ {} zp\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ30.png)

(3-30)

可简写为

![$$ \left[{P}^{\hbox{'}}\right]=\left[ Rx\right]\;\left[P\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ31.png)

(3-31)

由此得到绕 x 方向旋转的变换矩阵为

![$$ \left[ Rx\right]=\left[\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; \mathit{\cos}(Rx)&amp; -\mathit{\sin}(Rx)\\ {}0&amp; \mathit{\sin}(Rx)&amp; \mathit{\cos}(Rx)\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ32.png)

(3-32)

![$$ \left[ Rx\right]=\left[\begin{array}{ccc} Cx\left(1,1\right)&amp; Cx\left(1,2\right)&amp; Cx\left(1,3\right)\\ {} Cx\left(2,1\right)&amp; Cx\left(2,2\right)&amp; Cx\left(2,3\right)\\ {} Cx\left(3,1\right)&amp; Cx\left(3,2\right)&amp; Cx\left(3,3\right)\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ33.png)

(3-33)

![$$ Cx\left(1,1\right)=1 $$](img/456962_2_En_3_Chapter_TeX_Equ34.png)

(3-34)

![$$ Cx\left(1,2\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ35.png)

(3-35)

![$$ Cx\left(1,3\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ36.png)

(3-36)

![$$ Cx\left(2,1\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ37.png)

(3-37)

![$$ Cx\left(2,2\right)=\mathit{\cos}(Rx) $$](img/456962_2_En_3_Chapter_TeX_Equ38.png)

(3-38)

![$$ Cx\left(2,3\right)=-\mathit{\sin}(Rx) $$](img/456962_2_En_3_Chapter_TeX_Equ39.png)

(3-39)

![$$ Cx\left(3,1\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ40.png)

(3-40)

![$$ Cx\left(3,2\right)=\mathit{\sin}(Rx) $$](img/456962_2_En_3_Chapter_TeX_Equ41.png)

(3-41)

![$$ Cx\left(3,3\right)=\mathit{\cos}(Rx) $$](img/456962_2_En_3_Chapter_TeX_Equ42.png)

(3-42)



## 绕 z 方向旋转

在第 2 章中，你推导了绕 z 方向二维旋转的变换矩阵。现在你将在三维空间中完成这一操作。重复第 2 章中的二维 Rz 矩阵（公式 3-43）：

![$$ \left[\begin{array}{c}{xp}^{\hbox{'}}\\ {}{yp}^{\hbox{'}}\end{array}\right]=\left[\begin{array}{cc}\mathit{\cos}(Rz)&amp; -\mathit{\sin}(Rz)\\ {}\mathit{\sin}(Rz)&amp; \mathit{\cos}(Rz)\end{array}\right]\;\left[\begin{array}{c} xp\\ {} yp\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ43.png)

(3-43)

在三维空间中，你得到以下公式：

![$$ \left[\begin{array}{c}{xp}^{\hbox{'}}\\ {}{yp}^{\hbox{'}}\\ {}{zp}^{\hbox{'}}\end{array}\right]=\left[\begin{array}{ccc}\mathit{\cos}(Rz)&amp; -\mathit{\sin}(Rz)&amp; 0\\ {}\mathit{\sin}(Rz)&amp; \mathit{\cos}(Rz)&amp; 0\\ {}0&amp; 0&amp; 1\end{array}\right]\;\left[\begin{array}{c} xp\\ {} yp\\ {} zp\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ44.png)

(3-44)

![$$ \left[ Rz\right]=\left[\begin{array}{ccc} Cz\left(1,1\right)&amp; Cz\left(1,2\right)&amp; Cz\left(1,3\right)\\ {} Cz\left(2,1\right)&amp; Cz\left(2,2\right)&amp; Cz\left(2,3\right)\\ {} Cz\left(3,1\right)&amp; Cz\left(3,2\right)&amp; Cz\left(3,3\right)\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ45.png)

(3-45)

![$$ Cz\left(1,1\right)=\mathit{\cos}(Rz) $$](img/456962_2_En_3_Chapter_TeX_Equ46.png)

(3-46)

![$$ Cz\left(1,2\right)=-\mathit{\sin}(Rz) $$](img/456962_2_En_3_Chapter_TeX_Equ47.png)

(3-47)

![$$ Cz\left(1,3\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ48.png)

(3-48)

![$$ Cz\left(2,1\right)=\mathit{\sin}(Rz) $$](img/456962_2_En_3_Chapter_TeX_Equ49.png)

(3-49)

![$$ Cz\left(2,2\right)=\mathit{\cos}(Rz) $$](img/456962_2_En_3_Chapter_TeX_Equ50.png)

(3-50)

![$$ Cz\left(2,3\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ51.png)

(3-51)

![$$ Cz\left(3,1\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ52.png)

(3-52)

![$$ Cz\left(3,2\right)=0 $$](img/456962_2_En_3_Chapter_TeX_Equ53.png)

(3-53)

![$$ Cz\left(3,3\right)=1 $$](img/456962_2_En_3_Chapter_TeX_Equ54.png)

(3-54)

你可以将二维矩阵方程扩展到公式 3-44 中的三维形式，只需观察：第一行中 xp′ 不依赖于 zp，因此 C(1,3)=0；第二行中 yp′ 也不依赖于 zp，因此 c(2,3)=0；第三行中 zp′ 既不依赖于 xp′ 也不依赖于 yp′，因此 C(3,1) 和 C(3,2) 都等于 0。C(3,3)=1，因为绕 z 轴旋转后 z 坐标保持不变。

三种变换总结如下：

![$$ \left[ Rx\right]=\left[\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; \mathit{\cos}(Rx)&amp; -\mathit{\sin}(Rx)\\ {}0&amp; \mathit{\sin}(Rx)&amp; \mathit{\cos}(Rx)\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ55.png)

(3-55)

![$$ \left[ Ry\right]=\left[\begin{array}{ccc}\mathit{\cos}(Ry)&amp; 0&amp; \mathit{\sin}(Ry)\\ {}0&amp; 1&amp; 0\\ {}-\mathit{\sin}(Ry)&amp; 0&amp; \mathit{\cos}(Ry)\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ56.png)

(3-56)

![$$ \left[ Rz\right]=\left[\begin{array}{ccc}\mathit{\cos}(Rz)&amp; -\mathit{\sin}(Rz)&amp; 0\\ {}\mathit{\sin}(Rz)&amp; \mathit{\cos}(Rz)&amp; 0\\ {}0&amp; 0&amp; 1\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ57.png)

(3-57)

## 绕坐标方向的独立旋转

图 3-8 展示了一个盒子 (a) 绕 x、y 和 z 方向的*独立*旋转。该图是使用清单 3-1 创建的。这些旋转是独立的，而非连续的。也就是说，盒子 (b) 是盒子 (a) 绕 Rx 旋转的结果；盒子 (c) 是 (a) 绕 Ry 旋转的结果；盒子 (d) 是 (a) 绕 Rz 旋转的结果。在这种情况下，旋转不是叠加的，这意味着 Ry *不会*加到 Rx 的结果上，Rz 也不会加到 Rx 和 Ry 的结果上；它们各自是对原始盒子 (a) 的独立旋转。这些旋转围绕盒子的中心进行。

![](img/456962_2_En_3_Fig8_HTML.jpg)

一个图表绘制了 XY 平面第四象限中一个盒子的 4 种不同投影。a、b、c 和 d。这些盒子的矩形投影中心分别位于大约 (25, 40)、(55, 40)、(85, 40) 和 (115, 40)，对应的 R = 0、Rx = 45 度、Ry = 30 度和 Rz = 30 度。

图 3-8

清单 3-1 的输出结果。(a) 未旋转盒子在 xy 平面上的投影，(b) 绕 x 方向旋转 Rx=45° 后的投影，(c) 绕 y 方向旋转 Ry=30° 后的投影，(d) 绕 z 方向旋转 Rz=30° 后的投影。红色双箭头表示使用右手定则的旋转方向。粗线表示顶部和底部。盒子绕其中心旋转，中心用黑点表示。

清单 3-1 使用了函数和列表。如果没有它们，程序的大小将增加一倍以上。使用它们可以大大减小程序规模。通过使用数组可以进一步缩短程序，但节省的空间微乎其微，并且往往会掩盖方法本身。

图 3-9 展示了清单 3-1 使用的角点编号方案。角点编号为蓝色。它们是 Python 列表编号，从 0 开始。通常我们将角点从 1 编号到 8。然而，在 Python 中，列表的第一个元素始终是 0。我们不必将第一个角点编号为 0；我们可以使用任何数字，但将其编号为 0 有助于提醒我们列表中的第一个元素是第 0 个元素。对于一个有八个角的盒子，最后一个角，即第八个角，是列表中的元素 7。例如，第一个点的 x 坐标是 x[0]，第二个点是 x[1]，依此类推。这就像把梯子的第一级横档称为第零级横档一样。令人困惑吗？是的。这要归咎于 C 编程语言，这个陷阱就是从它那里继承来的。避免问题的最佳方法或许是养成从 0 而不是从 1 开始编号的习惯，我在图 3-9 中就是这样做的。我本可以在图 3-9 中使用不同的编号排列方式，但从左上角开始顺时针进行似乎合乎逻辑（例如，我本可以从右上角前角而不是左上角开始编号）。只要所选方案与程序一致，这并不重要。

![](img/456962_2_En_3_Fig9_HTML.jpg)

一个 X 与 Y 的关系图绘制了一个薄长方体盒子，其顶点编号为 0 到 7，中心大约在 (37, 37)。顶点 0 到 7 的 x、y 和 z 值列在顶部。Delta x 等于 20，delta y 等于 20，delta z 等于 3。X c 等于 35，u c 等于 35，z c 等于 0。

图 3-9

清单 3-1 中盒子角点的编号方案。右上角的列表包含坐标值。它们与清单 3-1 第 14、15 和 16 行中的列表相同。中心坐标 xc、yc、zc 与清单 3-1 中使用的不同。z 轴未显示。



图中所示的列表定义了角点坐标。每个列表中有八个元素，因为盒子有八个角。角点 2，即列表中的*第三个*元素，其坐标为 x[3]=10, y[3]=-10, z[3]=3。这些是*局部*坐标；换句话说，它们是相对于盒子中心（即旋转中心）的坐标。

清单 3-1 首先在第 14-16 行定义了 [x]、[y] 和 [z] 的列表。这些行保存了盒子角点相对于其中心的坐标。第 18-20 行的 [xg]、[yg] 和 [zg] 将在旋转变换完成后保存全局绘图坐标。每个列表预留了八个位置，因为盒子有八个角。

接下来是旋转函数 `rotx`、`roty` 和 `rotz` 的定义。它们分别绕 x、y 和 z 方向旋转一个点的坐标 xp、yp、zp。每个函数返回一组新的坐标 xg、yg 和 zg，即旋转后点的全局坐标。这些坐标将用于绘图。

查看从第 23 行开始的 `rotx` 定义，当被调用执行绕 x 方向的变换时，`rotx` 接收盒子中心坐标 xc、yc、zc（在本例中即旋转中心），加上该点未旋转的坐标 xp、yp、zp，以及绕 x 方向的旋转角度 Rx。第 24 行的列表 `a=[xp,yp,zp]` 包含未旋转点的坐标。这实际上是一个从旋转中心指向点 xp、yp、zp 的向量。在第 25 行，`b=[1,0,0]` 是公式 3-55 中所示 Rx 变换矩阵第一行的列表。第 26 行 `xpp=np.inner(a,b)` 计算这些列表的点积或标量积。也可以使用 `np.dot(a,b)` 函数。对于简单的非复数向量，`np.inner(a,b)` 和 `np.dot(a,b)` 给出相同的结果。但对于更高维度的数组，结果可能不同。

为了说明绕 x 方向旋转时 ypp 的计算，你已经看到向量 **p**[**pp**]^′ 与 **p**[**p**] 的关系为

![$$ \left[\begin{array}{c} xp p\\ {} yp p\\ {} zp p\end{array}\right]=\left[\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; \mathit{\cos}(Rx)&amp; -\mathit{\sin}(Rx)\\ {}0&amp; \mathit{\sin}(Rx)&amp; \mathit{\cos}(Rx)\end{array}\right]\;\left[\begin{array}{c} xp\\ {} yp\\ {} zp\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ58.png)

(3-58)

其中 ypp（即 yp′）是旋转后点的 y 坐标。程序中的第 27 行是公式 3-57 的第二行。a 和 b 的标量积在第 28 行形成，产生 ypp (yp′)。即，

![$$ a=\left[ xp, yp, zp\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ59.png)

(3-59)

![$$ b=\left[0,\mathit{\cos}(Rx),-\mathit{\sin}(Rx)\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ60.png)

(3-60)

![$$ ypp= np.\mathrm{inner}\left(\mathrm{a},\mathrm{b}\right) $$](img/456962_2_En_3_Chapter_TeX_Equ61.png)

(3-61)

![$$ = xp(0)+ yp\left(\mathit{\cos}(Rx)\right)+ zp\left(-\mathit{\sin}(Rx)\right) $$](img/456962_2_En_3_Chapter_TeX_Equ62.png)

(3-62)

![$$ = ypcos(Rx)- zpsin(Rx) $$](img/456962_2_En_3_Chapter_TeX_Equ63.png)

(3-63)

这就是第 28 行。第 29 和 30 行使用公式 3-57 的第三行重复该过程，产生 zpp (zp′)。第 31 行将盒子中心坐标 xc、yc、zc 加到 xpp、ypp、zpp 上，从而将旋转后的点相对于全局坐标系原点进行平移，产生 [xg,yg,zg]，即全局绘图坐标。`roty` 和 `rotz` 遵循相同的结构，在其 b 列表中使用 [Ry] 和 [Rz] 的行。

接下来是第 56 行的函数 `plotbox`。该函数使用盒子的全局角点坐标 xg、yg 和 zg 来绘制盒子。从第 57 行开始的循环通过用线条连接前三条边（0-1、1-2、2-3）来绘制顶面。第 60 行通过在角点 3 和 0 之间绘制一条线来闭合顶面。这并未包含在循环中，因为循环被设置为将一个角点与下一个角点连接。当你尝试连接角点 3 和 0 时会出现问题；循环中的算法不起作用。可以修改它来处理这种情况，但添加第 60 行比使循环复杂化更容易。`plotbox` 的其余部分直到第 68 行完成了盒子的绘制。第 70 行在其中心绘制一个点。

第 72 行开始函数 `plotboxx`。该函数变换角点坐标，以便 `plotbox` 进行绘图。从第 73 行到第 74 行的循环通过调用 `rotx` 绕 x 方向旋转所有八个角点。第 76 行调用函数 `plotbox` 进行绘图。`plotboxy` 和 `plotboxz` 对绕 y 和 z 方向的旋转执行相同操作。

到目前为止，你一直在定义函数。你在此程序中使用函数，因为许多操作是重复的。如果你尝试使用单条语句编写此程序，其长度至少会翻倍。

程序的控制位于第 91 行到第 116 行之间。第 91-95 行绘制第一个盒子 (a)。由于第一个盒子 (a) 未旋转，你在第 91 行指定 Rx=0。你使用带有 Rx=0 参数的函数 `plotboxx` 进行绘图。你也可以使用 Ry=0 配合 `plotboxy` 或 Rz=0 配合 `plotboxz`。这无关紧要，因为旋转角度为 0。第 92-94 行指定盒子的中心坐标。第 95 行调用 `plotboxx`。结果如图 3-8 中的 (a) 所示。第 98-116 行生成旋转后的盒子 (b)、(c) 和 (d)。

以盒子 (b) 为例总结该过程，旋转角度在第 98 行设置；盒子中心坐标在第 99-101 行设置。然后，在第 102 行，调用函数 `plotboxx`。中心坐标和角度 Rx 作为参数传递。从第 72 行开始的 `plotboxx` 通过调用 `rotx` 旋转八个角点。`plotboxx` 不使用 xc、yc 和 zc，但将它们传递给需要它们的 `rotx`。`rotx` 旋转并平移坐标，生成 xg、yg、zg。第 76 行调用函数 `plotbox` 进行绘图。

在第 91、98、105 和 112 行，你使用了函数 `radians()`，该函数从第 7 行的 `math` 库中导入。（注意，你也可以使用 `numpy` 来实现此功能）。它将角度参数从度转换为弧度，这是 `sin()` 和 `cos()` 所要求的。在之前的程序中，你使用 `np.pi/180` 进行转换。

```
1   """
2   4BOXES
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt
7   from math import sin, cos, radians #–or use numpy

9   plt.axis([0,150,100,0])
10   plt.axis('on')
11   plt.grid(True)

13   #————————————————————————-lists
14   x=[-10,-10,10,10,-10,-10,10,10] #–un-rotated corner coordinates
15   y=[-10,-10,-10,-10,10,10,10,10] #–relative to box's center
16   z=[ -3, 3, 3, -3,-3, 3, 3,-3]

18   xg=[0,1,2,3,4,5,6,7] #–define global coordinates
19   yg=[0,1,2,3,4,5,6,7]
20   zg=[0,1,2,3,4,5,6,7]

22   #———————————————————–function definitions
23   def rotx(xc,yc,zc,xp,yp,zp,Rx):
24        a=[xp,yp,zp]
25        b=[1,0,0] #———————————-[cx11,cx12,cx13]
26        xpp=np.inner(a,b) #—–scalar product of a,b=xp*cx11+yp*cx12+ zp*cx13
27        b=[0,cos(Rx),-sin(Rx)] #—————[cx21,cx22,cx23]
28        ypp=np.inner(a,b)
29        b=[0,sin(Rx),cos(Rx)] #—————[cx31,cx32,cx33]
30        zpp=np.inner(a,b)
31        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
32        return[xg,yg,zg]



34   def roty(xc,yc,zc,xp,yp,zp,Ry):
35        a=[xp,yp,zp]
36        b=[cos(Ry),0,sin(Ry)] #——————–[cx11,cx12,cx13]
37        xpp=np.inner(a,  b)
38        b=[0,1,0] #—————[cx21,cx22,cx23]
39        ypp=np.inner(a,b) #——————–标量积 a,b
40        b=[-sin(Ry),0,cos(Ry)] #—————[cx31,cx32,cx33]
41        zpp=np.inner(a,b)
42        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
43        return[xg,yg,zg]

45   def rotz(xc,yc,zc,xp,yp,zp,Rz):
46        a=[xp,yp,zp]
47        b=[cos(Rz),-sin(Rz),0] #——————-[cx11,cx12,cx13]
48        xpp=np.inner(a, b)
49        b=[sin(Rz),cos(Rz),0] #—————[cx21,cx22,cx23]
50        ypp=np.inner(a,b)
51        b=[0,0,1] #—————[cx31,cx32,cx33]
52        zpp=np.inner(a,b) #———————标量积 a,b
53        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
54        return[xg,yg,zg]

56   def plotbox(xg,yg,zg): # –使用旋转后的坐标 xg,yg,zg 绘制盒子
57        for i in (0,1,2): #———————————————-绘制顶面
58              plt.plot([xg[i],xg[i+1]],[yg[i],yg[i+1]],linewidth=3, color='k')

60        plt.plot([xg[3],xg[0]],[yg[3],yg[0]],linewidth=3,color='k') #-闭合顶面

62        for i in (4,5,6): #——————————————-绘制底面
63              plt.plot([xg[i],xg[i+1]],[yg[i],yg[i+1]],linewidth=3,
color='k')

65        plt.plot([xg[7],xg[4]],[yg[7],yg[4]],linewidth=3,color='k')
#–闭合底面

67        for i in (0,1,2,3): #——————————————绘制侧面
68             plt.plot([xg[i],xg[i-4]],[yg[i],yg[i-4]],linewidth=1, color='k')

70        plt.scatter(xc,yc,s=5) #–在中心绘制一个点

72   def plotboxx(xc,yc,zc,Rx):
73        for i in (0,1,2,3,4,5,6,7): #————————–旋转八个角点
74              [xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)

76        plotbox(xg,yg,zg)

78   def plotboxy(xc,yc,zc,Ry):
79        for i in (0,1,2,3,4,5,6,7): #————————–旋转八个角点
80             [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)

82        plotbox(xg,yg,zg)

84   def plotboxz(xc,yc,zc,Rz):
85        for i in (0,1,2,3,4,5,6,7): #————————–旋转八个角点
86              [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)

88        plotbox(xg,yg,zg)

90   #——————————————————————–R=0 盒子(a)
91   Rx=radians(0)
92   xc=25 #—————盒子 (a) 中心坐标
93   yc=40
94   zc=20
95   plotboxx(xc,yc,zc,Rx) #–由于 Rx=0，也可以使用 plotboxy 或 plotboxz

97   #———————————————————————Rx 盒子(b)
98   Rx=radians(45)
99   xc=55
100   yc=40
101   zc=20
102   plotboxx(xc,yc,zc,Rx)

104   #——————————————————————–Ry 盒子 (c)
105   Ry=radians(30)
106   xc=85
107   yc=40
108   zc=20
109   plotboxy(xc,yc,zc,Ry)

111   #——————————————————————–Rz 盒子 (d)
112   Rz=radians(30)
113   xc=115
114   yc=40
115   zc=20
116   plotboxz(xc,yc,zc,Rz)

118   #————————————————————————-注释
119   plt.text(23,63,'(a)')
120   plt.text(53,63,'(b)')
121   plt.text(83,63,'(c)')
122   plt.text(112,63,'(d)')
123   plt.text(21,73,'R=0')
124   plt.text(47,73,'Rx=45°')
125   plt.text(77,73,'Ry=30°')
126   plt.text(107,73,'Rz=30°')
127   plt.arrow(42,40,25,0,head_width=2,head_length=3,color='r')
#–红色箭头
128   plt.arrow(42,40,28,0,head_width=2,head_length=3,color='r')
129   plt.arrow(85,25,0,27,head_width=2,head_length=2,color='r')
130   plt.arrow(85,25,0,29,head_width=2,head_length=2,color='r')
131   plt.plot([8,130],[8,8],color='k') #–坐标轴
132   plt.plot([8,8],[8,85],color='k')
133   plt.text(120,6,'X')
134   plt.text(3,80,'Y')
135   plt.scatter(115,40,s=30,color='r') #———–盒子 (d) 中心的红点

137   plt.show()
列表 3-1
程序 4BOXES
```

## 沿坐标方向的顺序旋转

在列表 3-1 中，你对第 14、15 和 16 行列表定义的盒子初始角坐标进行了操作。该程序产生了分别绕 x、y 和 z 坐标方向的***独立***旋转。在本节中，你从相同的角坐标集合开始，但进行***顺序***旋转。也就是说，在绕 x 方向旋转 Rx (b) 之后，旋转 Ry 被*添加*到 Rx 的结果上 (c)。然后 Rz 被*添加*到 Ry 和 Rx 的结果上。因此，这些旋转不像之前那样独立，而是累加的。为此，你在每次旋转后，用一组新的坐标替换第 14、15 和 16 行中的 x、y 和 z 定义。也就是说，盒子的角坐标在每次旋转后都会更新，以便下一次旋转从更新后的坐标开始。这可以通过简单地修改列表 3-1 中第 72-88 行之间的函数 `plotboxx`、`plotboxy` 和 `plotboxz` 来实现。在列表 3-2 中，添加了第 74b、80b 和 86b 行。它们通过在每次旋转后用变换后的坐标 xg、yg、zg 替换初始角坐标 x、y、z 来进行更新。该代码替换了列表 3-1 中的第 72-88 行。

![](img/456962_2_En_3_Fig10_HTML.jpg)

一张图显示了 X-Y 平面第四象限中一个薄长方体盒子的 4 个不同投影。a、b、c 和 d。这些盒子的投影中心分别位于 (25, 40)、(55, 40)、(85, 40) 和 (115, 40) 附近，对应的 R = 0、R x = 45 度、R y = 30 度和 R z = 30 度。

图 3-10

盒子的顺序旋转。盒子 (a) 旋转 Rx=30° 得到 (b)，然后额外旋转 Ry=30° 得到 (c)，再额外旋转 Rz=15° 得到 (d)。x 和 y 轴仅指示方向。坐标值由网格标示。

```

72   def plotboxx(xc,yc,zc,Rx):
73         for i in (0,1,2,3,4,5,6,7): #————————–旋转八个角点
74                [xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)
74b               [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

76         plotbox(xg,yg,zg)

78   def plotboxy(xc,yc,zc,Ry):
79         for i in (0,1,2,3,4,5,6,7): #————————–旋转八个角点
80                 [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)
80b                [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

82         plotbox(xg,yg,zg)

84   def plotboxz(xc,yc,zc,Rz):
85         for i in (0,1,2,3,4,5,6,7): #————————–旋转八个角点
86                [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)
86b               [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

88         plotbox(xg,yg,zg)

列表 3-2
程序 4BOXESUPDATE
```

变换参数在第 91-116 行通过旋转 Rx、Ry 和 Rz 的值以及盒子中心坐标 xc、yc、zc 来设置。

该程序中的旋转顺序是硬编码的，以生成图 3-10，其中 (a) 首先出现，然后是 (b)、(c) 和 (d)。在通用程序中，可以通过移动代码段或通过键盘输入序列，将旋转和中心坐标的序列及值设置为任何合适的值。你很快就会进行这两种操作。但首先，你将进行一个圆的顺序旋转。见图 3-11。

![](img/456962_2_En_3_Fig11_HTML.jpg)

一张图显示了 X-Y 平面第四象限中一个圆的 4 个不同投影。a、b、c 和 d。这些投影形成椭圆，中心分别位于 (25, 40)、(55, 40)、(85, 40) 和 (115, 40) 附近，对应的 R = 0、R x = 45 度、R y = 70 度和 R z = 90 度。

图 3-11



由代码清单 3-3 创建的圆的顺序旋转。圆(a)绕 Rx=45°旋转得到(b)，再绕 Ry=70°旋转得到(c)，最后绕 Rz=90°旋转得到(d)。红色表示圆的上半部分。x 轴和 y 轴仅指示方向，不表示坐标值，坐标值由网格显示。

代码清单 3-3 与之前代码清单 3-1 和 3-2 的修改版本类似，在那些版本中，你对一个盒子进行了顺序旋转。在那个程序中，盒子有八个角点，每次旋转都需要对这些角点进行变换和更新。而这里你有一个圆，它有更多的点需要变换和更新。

在第 23-38 行中，你在第 33 行到第 38 行之间填充了列表，这些列表包含了圆周上各点的局部坐标和全局坐标的初始值。这些点之间的间隔为 dphi=5°，如第 25 行所示。圆的半径为 10，如第 27 行所示。空列表已在第 14-20 行中预先定义。随着从第 29 行开始的循环以角度 phi 绕圆推进，第 30 到 32 行计算每个点的局部坐标。第 33-38 行使用`append()`函数将这些坐标添加到列表中，该函数用于向列表添加元素。例如，在循环的每次迭代中，第 33 行将当前角度 phi 下的局部坐标值 xp 追加（添加）到 x 列表中。由于此时你只是在填充列表，因此你也可以在第 36-38 行中使用 xp、yp、zp 来填充 xg、yg 和 zg 列表。请注意，在圆的这个初始定义中，zp=0（程序第 32 行）。也就是说，圆最初位于 x,y 平面内。

第 41-72 行定义了与之前相同的变换函数。圆的绘制函数从第 75 行延伸到第 86 行。使用线段来绘制圆。绘制循环从第 78 行运行到第 82 行。第 86 行在圆心处绘制一个点。

你没有对圆上的点数进行计数，而是使用`range(len(x))`函数来获取列表中的元素数量。由于所有列表的长度相同，你可以使用 x 的长度作为度量。第 79-82 行将上半部分绘制为红色，下半部分绘制为绿色。第 83-84 行更新最后使用的全局坐标 xg 和 yg，以便像之前一样绘制线段。这里不需要包含 zg，因为你在绘图时只使用 xg 和 yg。第 89-108 行按照代码清单 3-1 和 3-2 中的方式对坐标进行变换。不同之处在于，这里你需要处理长度为 len(x)的列表，而之前你只有八个角点。

```
1   """
2   SEQUENTIALCIRCLES
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt
7   from math import sin, cos, radians

9   plt.axis([0,150,100,0])
10   plt.axis('on')
11   plt.grid(True)

13   #——————————————————————定义列表
14   x=[]
15   y=[]
16   z=[]

18   xg=[]
19   yg=[]
20   zg=[]

22   #——————————————用起始坐标填充列表
23   phi1=radians(0)
24   phi2=radians(360)
25   dphi=radians(5) #–圆周点间隔 5 度

27   r=10 #–圆的半径

29   for phi in np.arange(phi1,phi2+dphi,dphi): # –建立圆周点的坐标
30         xp=r*cos(phi)
31         yp=r*sin(phi)
32   zp=0
33   x.append(xp)   #–填充列表
34   y.append(yp)
35   z.append(zp)
36   xg.append(xp)
37   yg.append(yp)
38   zg.append(zp)

40   #—————————————————–定义旋转函数
41   def rotx(xc,yc,zc,xp,yp,zp,Rx):
42        a=[xp,yp,zp]
43        b=[1,0,0] #———————————-[cx11,cx12,cx13]
44        xpp=np.inner(a,b) #—–a,b 的标量积=xp*cx11+yp*cx12+ zp*cx13
45        b=[0,cos(Rx),-sin(Rx)] #—————[cx21,cx22,cx23]
46        ypp=np.inner(a,b)
47        b=[0,sin(Rx),cos(Rx)] #—————[cx31,cx32,cx33]
48        zpp=np.inner(a,b)
49        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
50        return[xg,yg,zg]

52   def roty(xc,yc,zc,xp,yp,zp,Ry):
53        a=[xp,yp,zp]
54        b=[cos(Ry),0,sin(Ry)] #——————–[cx11,cx12,cx13]
55        xpp=np.inner(a, b)
56        b=[0,1,0] #—————[cx21,cx22,cx23]
57        ypp=np.inner(a,b) #——————–a,b 的标量积
58        b=[-sin(Ry),0,cos(Ry)] #—————[cx31,cx32,cx33]
59        zpp=np.inner(a,b)
60        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
61        return[xg,yg,zg]

63   def rotz(xc,yc,zc,xp,yp,zp,Rz):
64        a=[xp,yp,zp]
65        b=[cos(Rz),-sin(Rz),0] #——————-[cx11,cx12,cx13]
66        xpp=np.inner(a, b)
67        b=[sin(Rz),cos(Rz),0] #—————[cx21,cx22,cx23]
68        ypp=np.inner(a,b)
69        b=[0,0,1] #—————[cx31,cx32,cx33]
70        zpp=np.inner(a,b) #———————a,b 的标量积
71        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
72        return[xg,yg,zg]

74   #——————————————————定义圆的绘制函数
75   def plotcircle(xg,yg,zg):
76        lastxg=xg[0]
77        lastyg=yg[0]
78        for i in range(len(x)): #—–len(x)=所有列表的长度
79              if i < len(x)/2: #—–上半部分绿色
80                     plt.plot([lastxg,xg[i]],[lastyg,yg[i]],
linewidth=1,color='g')
81              else:
82                     plt.plot([lastxg,xg[i]],[lastyg,yg[i]], linewidth=1,color='r')
83        lastxg=xg[i]
84        lastyg=yg[i]

86        plt.scatter(xc,yc,s=5) #–在圆心绘制一个点

88   #———————————————–变换坐标并绘制
89   def plotcirclex(xc,yc,zc,Rx): #—————-变换并绘制 Rx 圆
90       for i in range(len(x)): #–for i in range(len(x)): 也可以
91               [xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)
92              [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

94       plotcircle(xg,yg,zg) #—————绘制

96   def plotcircley(xc,yc,zc,Ry):
97        for i in range(len(x)): #—————–变换并绘制 Ry 圆
98              [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)
99              [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

101        plotcircle(xg,yg,zg)

103   def plotcirclez(xc,yc,zc,Rz):
104        for i in range(len(x)): #—————–变换并绘制 Rz 圆
105              [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)
106              [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

108        plotcircle(xg,yg,zg)

110   #——————————————————————绘制圆
111   Rx=radians(0)
112   xc=25 #—————圆(a)的中心坐标
113   yc=40
114   zc=20
115   plotcirclex(xc,yc,zc,Rx) #–由于 R=0，也可以使用 plotcircley 或 plotcirclez

117   #—————————————————————–Rx 圆 (b)
118   Rx=radians(45)
119   xc=55
120   yc=40
121   zc=20
122   plotcirclex(xc,yc,zc,Rx)

124   #—————————————————————–Ry 圆 (c)
125   Ry=radians(70)
126   xc=85
127   yc=40
128   zc=20
129   plotcircley(xc,yc,zc,Ry)

131   #—————————————————————–Rz 圆 (d)
132   Rz=radians(90)
133   xc=115
134   yc=40
135   zc=20
136   plotcirclez(xc,yc,zc,Rz)

138   #——————————————————————-注释
139   plt.text(23,63,'(a)')
140   plt.text(53,63,'(b)')
141   plt.text(83,63,'(c)')
142   plt.text(112,63,'(d)')
143   plt.text(21,73,'R=0')
144   plt.text(47,73,'Rx=45°')
145   plt.text(77,73,'Ry=70°')
146   plt.text(107,73,'Rz=90°')
147   plt.arrow(42,40,25,0,head_width=2,head_length=3,color='r') #–红色箭头
148   plt.arrow(42,40,28,0,head_width=2,head_length=3,color='r')
149   plt.arrow(85,25,0,27,head_width=2,head_length=2,color='r')
150   plt.arrow(85,25,0,29,head_width=2,head_length=2,color='r')
151   plt.plot([8,130],[8,8],color='k') #–坐标轴
152   plt.plot([8,8],[8,85],color='k')
153   plt.text(120,6,'X')
154   plt.text(3,80,'Y')
155   plt.scatter(115,40,s=30,color='r') #———–盒子(d)中心的红点

157   plt.show()
代码清单 3-3
程序 SEQUENTIALCIRCLES
```



## 矩阵级联

对比图 3-12 与图 3-11，可以看到，尽管两图中 Rx、Ry 和 Rz 的值相同，但 (c) 和 (d) 中圆环的最终朝向却不同。这是因为图 3-11 中的旋转顺序是 Rx、Ry、Rz，而图 3-12 中的顺序是 Rx、Rz、Ry。显然，旋转的顺序至关重要。

![](img/456962_2_En_3_Fig12_HTML.jpg)

一张图展示了 XY 平面第四象限中一个圆环的四种不同投影。a、b、c、d。这些投影形成椭圆，其中心分别位于 (25, 40)、(55, 40)、(85, 40) 和 (115, 40) 附近，对应的 R = 0、Rx = 45 度、Rz = 90 度、Ry = 70 度。

图 3-12

圆环 (a) 依次旋转：先绕 Rx=45° 得到 (b)，再额外绕 Rz=90° 旋转得到 (c)，最后额外绕 Ry=70° 旋转得到 (d)。红色表示圆环的上半部分。x 轴和 y 轴仅指示方向，不表示坐标值，坐标值由网格显示。

你可以自己演示一下。拿一本书，正面朝上，平放在桌边，书顶朝右。假设桌边是从左到右的 x 方向。接着，将书绕 x 方向旋转 90 度，然后再绕 z 方向旋转 90 度。这是 RzRx。书会上下颠倒，正面朝向你。然后，像之前一样将书平放，颠倒顺序，先绕 z 方向旋转，再绕 x 方向旋转。这是 RxRz。如你所见，在这两种情况下，书的最终朝向不同。RzRx 和 RxRz 乍一看可能觉得 x 和 z 的顺序应该反过来。但这里使用的形式是正确的；在 RzRx 的情况下，表示 Rx 先作用于图像，然后是 Rz，而 RxRz 则相反。

虽然你通过在程序代码中排序并更新旋转后的坐标来执行顺序旋转，但从数学上讲，这相当于矩阵的乘法。例如，下面的等式先对向量 [P] 进行 Rx 旋转，再进行 Rz 旋转。两次旋转得到向量 [P′]。注意，在等式 (3-64) 中，Rx 先作用于 P。

![$$ \left[{P}^{\hbox{'}}\right]=\left[ Rz\right]\;\left[ Rx\right]\;\left[P\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ64.png)

(3-64)

[Rx] 作用于向量 [P]，然后 [Rz] 作用于 [Rx][P] 的结果。若要先进行 Rz 旋转，再进行 Rx 旋转：

![$$ \left[{P}^{\hbox{'}}\right]=\left[ Rx\right]\;\left[ Rz\right]\;\left[P\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ65.png)

(3-65)

一般来说，

![$$ \left[ Rx\right]\;\left[ Rz\right]\ne \left[ Rz\right]\;\left[ Rx\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ66.png)

(3-66)

我之前用过旋转书的例子。我也可以用二维矩阵的简单例子来展示这一点。考虑两个矩阵 A 和 B，其中

![$$ \left[A\right]=\left[\begin{array}{cc}a&amp; b\\ {}c&amp; d\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ67.png)

(3-67)

![$$ \left[B\right]=\left[\begin{array}{cc}e&amp; f\\ {}g&amp; h\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ68.png)

(3-68)

![$$ AB=\left[\begin{array}{cc}a&amp; b\\ {}c&amp; d\end{array}\right]\;\left[\begin{array}{cc}e&amp; f\\ {}g&amp; h\end{array}\right]=\left[\begin{array}{cc} ae+ bg&amp; af+ bh\\ {} ce+ dg&amp; cf+ dh\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ69.png)

(3-69)

![$$ BA=\left[\begin{array}{cc}e&amp; f\\ {}g&amp; h\end{array}\right]\;\left[\begin{array}{cc}a&amp; b\\ {}c&amp; d\end{array}\right]=\left[\begin{array}{cc} ae+ cf&amp; be+ df\\ {} ag+ ch&amp; bg+ dh\end{array}\right] $$](images/456962_2_En_3_Chapter/456962_2_En_3_Chapter_TeX_Equ70.png)

(3-70)

![$$ \therefore AB\ne BA $$](img/456962_2_En_3_Chapter_TeX_Equ71.png)

(3-71)

仅针对绕三个不同坐标方向的旋转，就有六种可能的变换序列组合：

![$$ RxRyRz $$](img/456962_2_En_3_Chapter_TeX_Equ72.png)

(3-72)

![$$ RxRzRy $$](img/456962_2_En_3_Chapter_TeX_Equ73.png)

(3-73)

![$$ RyRxRz $$](img/456962_2_En_3_Chapter_TeX_Equ74.png)

(3-74)

![$$ RyRzRx $$](img/456962_2_En_3_Chapter_TeX_Equ75.png)

(3-75)

![$$ RzRxRy $$](img/456962_2_En_3_Chapter_TeX_Equ76.png)

(3-76)

![$$ RzRyRx $$](img/456962_2_En_3_Chapter_TeX_Equ77.png)

(3-77)

这些组合中的每一种都涉及三次独立的旋转。你可以将等式 3-55、3-56 和 3-57 中所示的三个变换矩阵相乘，为每个组合得到一个单一的变换矩阵。然后你可以编写一个程序来执行这些组合中的每一个：选择一个组合，输入三个角度，然后得到最终的旋转。但如果你想要超过三次旋转，比如 RyRzRxRyRz 呢？那将需要大量的矩阵乘法！显然，通过将其编码到 Python 程序中并在每次变换后更新坐标来实现排序要容易得多，正如你在这里学到的。

为了生成图 3-12，清单 3-3 的第 110-136 行被替换为清单 3-4 中的代码。

```

110   #——————————————————————绘制圆环
111   Rx=radians(0)
112   xc=25 #—————圆环 (a) 中心坐标
113   yc=40
114   zc=20
115   plotcirclex(xc,yc,zc,Rx) #–由于 R=0，我们可以使用 plotcircley 或 plotcirclez

117   #—————————————————————–Rx 圆环 (b)
118   Rx=radians(45)
119   xc=55
120   yc=40
121   zc=20
122   plotcirclex(xc,yc,zc,Rx)

124   #—————————————————————–Rz 圆环 (d)
125   Rz=radians(90)
126   xc=85
127   yc=40
128   zc=20
129   plotcirclez(xc,yc,zc,Rz)

131   #—————————————————————–Ry 圆环 (c)
132   Ry=radians(70)
133   xc=115
134   yc=40
135   zc=20
136   plotcircley(xc,yc,zc,Ry)

清单 3-4
程序 SEQUENTIALCIRCLESUPDATE
```

这里你执行了 RxRzRy 操作，颠倒了最后两个变换的顺序。圆环 (a) 与之前一样，在第 111 行使用 Rx=0 绘制。同样，圆环 (b) 随后在第 118 行使用 Rx=45 度绘制。不同之处在于第 124-136 行，其中旋转 Ry 和 Rz 的顺序被颠倒，Rz 在 Ry *之前*绘制。角度值与之前相同。重新排列绘制顺序很容易；只需剪切并粘贴代码的相应部分即可。但一定要更新中心坐标 xc、yc 和 zc。你可以通过引入 `input()` 函数使程序更加用户友好，这将使你能够通过键盘输入变换的顺序。然后你可以按任意顺序输入旋转 Rx、Ry 或 Rz 及其角度和中心坐标。接下来你将实现这一点。



## 使用函数式程序结构进行键盘数据输入

正如你在矩阵串联的讨论中所见，在程序中重新排列旋转顺序是一个有用的选项。然而，正如你将在本节中看到的，通过键盘输入数据要令人满意得多。你还会使用一种函数式编程结构，其中几行代码控制着执行各种操作的多个预定义函数。这将为你控制程序提供极大的灵活性。

清单 3-5 产生了图 3-13 到图 3-16 所示的结果。第一张图显示了一个绕 x 方向旋转 0° 的圆；第二张图是绕 y 方向旋转 60°；第三张图是绕 x 方向旋转 45°；第四张图是绕 z 方向旋转 90°。所有旋转都是基于圆的前一个方向进行的。旋转轴和旋转量通过键盘输入。旋转方向的顺序无关紧要，旋转次数也无关紧要。

参考清单 3-5，第 111-113 行指定了圆的中心坐标。所有圆的中心坐标都相同。第 115 行的 `while True:` 语句保持数据输入循环运行，这样你就可以进行无限次数的连续旋转。第 116 行要求你在 Spyder 输出窗格中指定旋转轴。输入小写字母 x、y 或 z。要退出循环，请按 Enter 键。（**重要提示**：如果你使用的是 Spyder 控制台，请务必在输入任何内容之前，将鼠标光标点击到输出窗格中。如果你忘记并停留在程序窗格中，你很可能会在程序中的某个位置意外嵌入一个 x、y 或 z。如果发生这种情况，请转到屏幕顶部并打开一个新控制台。这基本上会重新启动程序。）。如果你输入 x（小写），第 118 行会要求输入旋转角度 Rx。以度为单位输入正角度或负角度。`input()` 函数返回一个字符串。`float` 命令将其转换为浮点数。然后第 119 行调用函数 `plotcirclex()`，该函数绘制旋转后的圆。Ry 和 Rz 旋转以类似方式执行。请注意，对旋转的顺序或次数没有限制。第 126 行检查你是否为 `axis` 输入了空白，如果是，则第 127 行退出程序。所有圆都围绕同一个中心 xc、yc、zc 旋转。如果你希望能够移动每个圆的中心，只需在第 115 行和第 116 行之间为圆心坐标添加 `input()` 行即可。

第 89-108 行旋转并更新圆上圆周点的坐标，就像在清单 3-3 中所做的那样。在函数 `plotcircle()` 中，第 71-86 行执行绘图操作。每次调用此函数时，都会重新绘制坐标轴和网格。第 86 行显示最新的绘图。

这个程序是程序控制的一个重要示例。仅第 115 行到第 127 行之间的几行代码就控制了程序的整个操作，并在控制操作顺序和使用的数据方面提供了极大的灵活性。在其他编程语言（如 Basic 和 Fortran）中，这被称为*自顶向下编程*。在这些语言中，*子程序*（相当于 Python 函数）通常放在底部，而控制代码放在顶部。在 Python 中，你通常将函数放在顶部，控制代码放在底部，这种风格称为*自底向上编程*。无论控制代码在顶部还是底部，这种程序结构都称为*函数式编程*，因为控制代码使用函数来执行各种操作。由于控制数据是通过键盘输入的，因此它提供了相当大的灵活性。

![](img/456962_2_En_3_Fig16_HTML.jpg)

一张图显示了图 3.15 中的圆绕 z 轴旋转 90 度后的结果。投影形成一个右倾椭圆，中心大约在 (75, 50)。

图 3-16
上一个圆绕 z 轴旋转了 90°

![](img/456962_2_En_3_Fig15_HTML.jpg)

一张图显示了图 3.14 中的圆绕 y 轴旋转 45 度后的结果。投影形成一个左倾椭圆，中心大约在 (75, 50)。

图 3-15
上一个圆绕 y 轴旋转了 45°

![](img/456962_2_En_3_Fig14_HTML.jpg)

一张图显示了一个绕 y 轴旋转 60 度的圆，其顶部和底部圆周为两种不同颜色。投影形成一个垂直椭圆，中心大约在 (75, 50)。

图 3-14
上一个圆绕 x 轴旋转了 60°

![](img/456962_2_En_3_Fig13_HTML.jpg)

一张图显示了一个圆，其顶部和底部圆周为两种不同颜色。圆心大约在 (75, 50)。

图 3-13
该圆绕 x 轴旋转了 0°

```
1   """
2   KEYBOARDDATAENTRY
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt
7   from math import sin, cos, radians

9   #——————————————————————-define  lists
10   x=[]
11   y=[]
12   z=[]

14   xg=[]
15   yg=[]
16   zg=[]

18   #——————————————fill lists with starting coordinates
19   phi1=radians(0)
20   phi2=radians(360)
21   dphi=radians(5) #–circumferential points spaced 5 degrees

23   radius=15 #–circle's radius

25   for phi in np.arange(phi1,phi2+dphi,dphi): #–establish coordinates of circumferential points
26         xp=radius*cos(phi)
27         yp=radius*sin(phi)
28         zp=0
29         x.append(xp) #–fill lists
30         y.append(yp)
31         z.append(zp)
32         xg.append(xp)
33         yg.append(yp)
34         zg.append(zp)

36   #—————————————————–define rotation functions
37   def rotx(xc,yc,zc,xp,yp,zp,Rx):
38        a=[xp,yp,zp]
39        b=[1,0,0] #———————————-[cx11,cx12,cx13]
40        xpp=np.inner(a,b) #—–scalar product of a,b=xp*cx11+yp*cx12+ zp*cx13
41        b=[0,cos(Rx),-sin(Rx)] #—————[cx21,cx22,cx23]
42        ypp=np.inner(a,b)
43        b=[0,sin(Rx),cos(Rx)] #—————[cx31,cx32,cx33]
44        zpp=np.inner(a,b)
45        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
46        return[xg,yg,zg]

48   def roty(xc,yc,zc,xp,yp,zp,Ry):
49        a=[xp,yp,zp]
50        b=[cos(Ry),0,sin(Ry)] #——————–[cx11,cx12,cx13]
51        xpp=np.inner(a, b)
52        b=[0,1,0] #—————[cx21,cx22,cx23]
53        ypp=np.inner(a,b) #——————–scalar product of a,b
54        b=[-sin(Ry),0,cos(Ry)] #—————[cx31,cx32,cx33]
55        zpp=np.inner(a,b)
56        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
57        return[xg,yg,zg]

59   def rotz(xc,yc,zc,xp,yp,zp,Rz):
60        a=[xp,yp,zp]
61        b=[cos(Rz),-sin(Rz),0] #——————-[cx11,cx12,cx13]
62        xpp=np.inner(a, b)
63        b=[sin(Rz),cos(Rz),0] #—————[cx21,cx22,cx23]
64        ypp=np.inner(a,b)
65        b=[0,0,1] #—————[cx31,cx32,cx33]
66        zpp=np.inner(a,b) #———————scalar product of a,b
67        [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
68        return[xg,yg,zg]

70   #———————————————–define circle plotting function
71   def plotcircle(xg,yg,zg):
72        lastxg=xg[0]
73        lastyg=yg[0]
74        for i in range(len(x)): #–for i in range(len(x)): ok too
75               if i < len(x)/2: #—–half green
76                      plt.plot([lastxg,xg[i]],[lastyg,yg[i]], linewidth=1  ,color='g')
77               else:
78                     plt.plot([lastxg,xg[i]],[lastyg,yg[i]], linewidth=1  ,color='r')
79        lastxg=xg[i]
80        lastyg=yg[i]

82        plt.scatter(xc,yc,s=5,color='k') #–plot a dot at the center
83        plt.axis([0,150,100,0]) #–replot axes and grid
84        plt.axis('on')
85        plt.grid(True)
86        plt.show() #–plot latest rotation



88   #————————————————坐标变换与绘图
89   def plotcirclex(xc,yc,zc,Rx): #—————变换并绘制 Rx 圆
90        for i in range(len(x)):
91                [xg[i],yg[i],zg[i]]=rotx(xc,yc,zc,x[i],y[i],z[i],Rx)
92               [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

94        plotcircle(xg,yg,zg) #—————绘图

96   def plotcircley(xc,yc,zc,Ry):
97         for i in range(len(x)): #——————变换并绘制 Ry 圆
98                [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)
99                [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

101        plotcircle(xg,yg,zg)

103   def plotcirclez(xc,yc,zc,Rz):
104        for i in range(len(x)): #——————变换并绘制 Rz 圆
105               [xg[i],yg[i],zg[i]]=rotz(xc,yc,zc,x[i],y[i],z[i],Rz)
106               [x[i],y[i],z[i]]=[xg[i]-xc,yg[i]-yc,zg[i]-zc]

108        plotcircle(xg,yg,zg)

110   #——————————————————————绘制圆形
111   xc=75 #–中心坐标
112   yc=50
113   zc=50

115   while True:
116        axis=input('x, y or z?: ') #–输入旋转轴（小写）
117        if axis == 'x': #–如果是 x 轴
118               Rx=radians(float(input('Rx degrees?: ')))
119               plotcirclex(xc,yc,zc,Rx) #–调用函数 plotcirclex
120        if axis == 'y':
121              Ry=radians(float(input('Ry degrees?: ')))
122              plotcircley(xc,yc,zc,Ry)
123        if axis == 'z':
124               Rz=radians(float(input('Rz degrees?: ')))
125               plotcirclez(xc,yc,zc,Rz)
126        if axis == ":
127               break
清单 3-5
程序 KEYBOARDDATAENTRY
```

## 本章小结

在本章中，你学习了如何构建三维坐标轴和三维形状，以及如何围绕三个坐标方向对其进行旋转和平移。这涉及围绕三个坐标方向推导旋转变换。你看到了从原始方向一次性旋转物体与分步顺序旋转物体之间的区别——后者每次后续旋转都以上一次旋转后的物体坐标为起点。你探讨了旋转顺序的重要性：`Rx,Ry,Rz`与`Rx,Rz,Ry`不会产生相同的结果。这一点通过书本类比和矩阵串联得到了证明。你学习了如何使用`append()`函数向列表添加元素，还学习了如何使用`range(len(x))`函数（该函数返回列表中的元素数量）。最后，你开发了一个程序，可以通过键盘输入顺序旋转，而无需在程序中指定它们。所有这些工作都涉及列表的使用。

# 4. 透视

我在前一章提到了等轴测视图与透视图之间的区别。现在你将开发一种变换，能够自动生成透视图。它的工作原理很像相机：从构成物体的各个点出发，将光线投射到一个平面上（你可以将其视为胶片平面）。图 4-1 展示了其几何原理。该物体是 x,y,z 空间中的一个三维盒子。x,y 平面代表*胶片*平面，之所以这样称呼，是因为它类似于老式相机中胶片所在的位置。此外，在 x,y 平面前方、x,y,z 空间之外还有一个*焦点*。从盒子的角点向焦点发出虚拟光线。通过连接光线击中胶片平面（即 xy 平面）的点，你可以构建出盒子的透视图。

![](img/456962_2_En_4_Fig1_HTML.jpg)

一个包含 X、Y、Z 三个坐标轴的示意图，左侧显示一个焦点，在 X 轴和 Y 轴之间的物体上投射出线条。

图 4-1

用于在 x,y 平面上投影物体透视图像的几何原理

如图 4-2 所示，可以通过在不透明薄片上开一个小孔来构建一个简易相机。这被称为针孔相机。来自物体的光线穿过这个小孔，会在胶片平面上产生类似照片的透视图像。胶片捕捉到这一图像。你将在本章中生成的透视变换将以类似的方式运作，只不过你将在计算机屏幕上追踪图像，而不是在胶片上。

![](img/456962_2_En_4_Fig2_HTML.jpg)

两幅示意图展示了针孔相机将光线散射到胶片平面上形成图像，而计算机则展示了一个焦点。

图 4-2

针孔相机与计算机投影几何原理对比

自维米尔时代（约 1650 年）以来，艺术家们就开始使用*暗箱*。它由一个足够大的箱子构成，艺术家可以坐在里面。箱子的内壁被涂成黑色，并确保没有光线从外部渗入。在其中一面墙上钻一个小孔。这个小孔正对着艺术家感兴趣的景象。光线从景象中射入，穿过小孔，投射到对面墙上附着的画布或纸张上，从而产生一个透视图，类似于我们在图 4-1 中看到的效果。图像可以很容易地在画布或纸张上直接描摹或绘制。针孔产生的图像质量并不理想，最终被镜头所取代。一位名叫安东尼·范·列文虎克的荷兰微生物学家与维米尔是同时代人，住在代尔夫特，离维米尔不远。他在镜头和光学方面做了大量实验，据称建造了第一台显微镜，以帮助他进行微生物学研究。也有人将第一台显微镜归功于 1585 年出生的眼镜制造商扎卡里亚斯·詹森。据推测，维米尔可能利用了列文虎克和詹森在光学方面的研究成果，创作出了那些细节精美、透视完美的作品。

暗箱的几何原理与我们的计算机模型相似，只是针孔几何会产生倒像。如果将焦点沿-z 方向向后移动很远，来自物体的光线将变得几乎平行，透视效果就会消失；图像会变得扁平。摄影师在使用长焦镜头拍摄时，对这一现象非常熟悉。物体会被放大，但也会变得扁平。奥地利画家古斯塔夫·克里姆特喜欢描绘远处物体的场景。但他的场景看起来是扁平的。据认为，他是通过望远镜（可能装有长焦镜头）进行观察并作画的。



图 4-3 和图 4-4 展示了用于构建变换的几何结构。图 4-3 显示了一个位于 x,y,z 空间内的三维物体。焦点位于该空间之外，其全局坐标为 (xfp,yfp,zfp)。它可以位于 x,y 平面前方（-z 方向）的任何位置。不同的位置会产生物体不同的视图，就像相机从不同位置拍摄物体时会产生不同的图像一样。

![](img/456962_2_En_4_Fig4_HTML.jpg)

一幅示意图展示了 Y 轴和 Z 轴。焦点位于 Y 轴左侧，而物点位于 Y 轴右侧。这些点通过一条线连接，其交点标记为命中点。

图 4-4

透视图像投影几何结构侧视图

![](img/456962_2_En_4_Fig3_HTML.jpg)

一幅透视图像投影几何结构的示意图，描绘了将三维场景投影到二维图像平面上的原理，并考虑了深度和透视效果。

图 4-3

透视图像投影几何结构

从盒子角落发出的假想射线穿过 x,y 平面，你可以将这个平面想象成你的电脑屏幕。每条射线在到达焦点（zh=0）的途中，都会在 x,y 平面上击中一个*命中点* (xh,yh,zh=0)，因为 x,y 平面位于 z=0 处。连接由构成物体的各点发出的射线所产生的命中点，将生成一幅透视图像。

物体上的一个典型点位于 (x,y,z)。参考图 4-3 和图 4-4，该点与焦点之间的距离为 Q。Qh 是从焦点到命中点的距离。|zfp|+z 是从焦点到物点的水平距离。|z| 是从焦点到命中点的水平距离。**û** 是一个从焦点指向物点的单位向量。利用这个几何结构，你可以推导出以下关系式：

![$$ a=x- xfp $$](img/456962_2_En_4_Chapter_TeX_Equ1.png)

(4-1)

![$$ b=y- yfp $$](img/456962_2_En_4_Chapter_TeX_Equ2.png)

(4-2)

![$$ c=z+\left| zfp\right| $$](img/456962_2_En_4_Chapter_TeX_Equ3.png)

(4-3)

由于在公式 4-3 中，zfp 是负值（它位于 x,y 平面前方），你使用其绝对值 |zfp|，因为它与 z 相加得到焦点与物点之间在 z 方向的总距离。当然，你也可以将公式 4-3 写为 c=z-zfp，这是等价的，但使用绝对值 |zfp| 会使后续分析更易于理解。此外，即使你忘记并为 zfp 输入了一个正的 z 值，这也不会造成问题。

![$$ Q=\sqrt{a²\;\left|+\right.\;{b}²+{c}²} $$](img/456962_2_En_4_Chapter_TeX_Equ4.png)

(4-4)

![$$ ux=a/Q $$](img/456962_2_En_4_Chapter_TeX_Equ5.png)

(4-5)

![$$ uy=b/Q $$](img/456962_2_En_4_Chapter_TeX_Equ6.png)

(4-6)

![$$ uz=c/Q $$](img/456962_2_En_4_Chapter_TeX_Equ7.png)

(4-7)

![$$ \hat{\mathbf{u}}= ux\hat{\mathbf{i}}+ uy\hat{\mathbf{j}}+ uz\hat{\mathbf{k}} $$](img/456962_2_En_4_Chapter_TeX_Equ8.png)

(4-8)

![$$ Qh=\frac{Q\;\left| zfp\right|}{z+\left| zfp\right|} $$](img/456962_2_En_4_Chapter_TeX_Equ9.png)

(4-9)

![$$ xh= ux\; Qh+ xfp $$](img/456962_2_En_4_Chapter_TeX_Equ10.png)

(4-10)

![$$ yh= uy\; Qh+ yfp $$](img/456962_2_En_4_Chapter_TeX_Equ11.png)

(4-11)

![$$ zh=0 $$](img/456962_2_En_4_Chapter_TeX_Equ12.png)

(4-12)

你可以通过以下推导证明 zh=0（即命中点位于 x,y 平面上，理应如此）：

![$$ \left| zh= uz\; Qh-\left| zfp\right|\right. $$](img/456962_2_En_4_Chapter_TeX_Equ13.png)

(4-13)

![$$ =\frac{c}{Q}\; Qh-\left| zfp\right| $$](img/456962_2_En_4_Chapter_TeX_Equ14.png)

(4-14)

![$$ =\left(z+\left| zfp\right|\right)\;\frac{Qh}{Q}-\left| zfp\right| $$](img/456962_2_En_4_Chapter_TeX_Equ15.png)

(4-15)

![$$ =\frac{\left(z+\left| zfp\right|\right)}{Q}\;\frac{Q\left| zfp\right|}{\left(z+\left| zfp\right|\right)}-\left| zfp\right| $$](img/456962_2_En_4_Chapter_TeX_Equ16.png)

(4-16)

![$$ =\left| zfp\right|-\left| zfp\right| $$](img/456962_2_En_4_Chapter_TeX_Equ17.png)

(4-17)

![$$ =0 $$](img/456962_2_En_4_Chapter_TeX_Equ18.png)

(4-18)

公式 4-13 中的负号是因为 |zfp| 始终为正，而你知道焦点始终位于 -z 位置。

清单 4-1 演示了上述模型的使用。它使你能够构建一个物体，对其进行旋转，然后以透视方式查看它。本例中的物体是一栋房子，在第 14-29 行定义。第 14-16 行以局部坐标建立角点坐标 x,y,z；也就是说，相对于点 xc,yc,zc，该点在第 18-20 行设置。这是房子的中心，也将是旋转的中心。第 22-29 行通过向第 22-24 行设置的空列表中添加元素，将 x,y,z 转换为全局坐标 xg,yg,zg。第 31-47 行通过用线连接角点来绘制房子。

第 50-63 行定义了一个函数，该函数绕 xc,yc,zc 旋转局部坐标，并将结果保存为 xg,yg,zg。它使用了函数 `roty`，该函数在第 54-63 行定义。此函数在先前的程序中使用过。它是本程序中唯一的旋转函数，这意味着你只能绕 y 方向旋转。接下来是透视变换 `perspective(xfp,yfp,zfp)`；它实现了上面推导的公式 4-1 到 4-12。从第 67 行开始的循环计算从物体的每个角点射向焦点的射线的命中点坐标。命中点（以全局坐标表示）保存在第 79-81 行。

程序的控制在第 83-95 行进行。第 83-85 行定义了焦点的位置；第 87-89 行定义了房子的中心点。第 91 行的 Ry 指定了绕 y 方向的旋转角度。然后第 93 行调用函数 `plothouse(xc,yc,zc,Ry)`，该函数旋转房子。第 94 行调用 `perspective(xfp,yfp,zfp)`，执行透视变换。第 95 行绘制房子。这本来可以合并到函数 `perspective` 中，但将其放在这里是为了说明操作顺序。

```
1   """
2   透视
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np
7   from math import sin, cos, radians

9   plt.axis([0,150,100,0])

11  plt.axis('on')
12  plt.grid(True)

x=[-20,-20,20,20,-20,-20,20,20,-20,20] #——–物体局部角点坐标
15  y=[-10,-10,-10,-10,10,10,10,10,-20,-20]
16  z=[5,-5,-5,5,5,-5,-5,5,0,0]

18  xc=30 #———————————————物体中心坐标
19  yc=50
20  zc=10

22  xg=[ ] #———————————————物体全局坐标
23  yg=[ ]
24  zg=[ ]

26  for i in np.arange(len(x)):
27        xg.append(x[i]+xc)
28        yg.append(y[i]+yc)
29        zg.append(z[i]+zc)



31  #————————————–绘图对象
32  def plothouse(xg,yg,zg):
33       plt.plot([xg[0],xg[3]],[yg[0],yg[3]],color='k')
34       plt.plot([xg[1],xg[2]],[yg[1],yg[2]],color='k')
35       plt.plot([xg[4],xg[7]],[yg[4],yg[7]],color='k')
36       plt.plot([xg[5],xg[6]],[yg[5],yg[6]],color='k')
37       plt.plot([xg[8],xg[9]],[yg[8],yg[9]],color='k')
38       plt.plot([xg[4],xg[0]],[yg[4],yg[0]],color='k')
39       plt.plot([xg[5],xg[1]],[yg[5],yg[1]],color='k')
40       plt.plot([xg[6],xg[2]],[yg[6],yg[2]],color='r')
41       plt.plot([xg[7],xg[3]],[yg[7],yg[3]],color='r')
42       plt.plot([xg[0],xg[8]],[yg[0],yg[8]],color='k')
43       plt.plot([xg[1],xg[8]],[yg[1],yg[8]],color='k')
44       plt.plot([xg[2],xg[9]],[yg[2],yg[9]],color='r')
45       plt.plot([xg[3],xg[9]],[yg[3],yg[9]],color='r')
46       plt.plot([xg[4],xg[5]],[yg[4],yg[5]],color='k')
47       plt.plot([xg[6],xg[7]],[yg[6],yg[7]],color='r')

49  #——————————————绕 Y 轴旋转对象
40  def plothousey(xc,yc,zc,Ry):
51       for i in range(len(x)): #—————旋转 10 个角点
52             [xg[i],yg[i],zg[i]]=roty(xc,yc,zc,x[i],y[i],z[i],Ry)

54  def roty(xc,yc,zc,x,y,z,Ry):
55       a=[x,y,z]
56       b=[cos(Ry),0,sin(Ry)]
57       xpp=np.inner(a,b)
58       b=[0,1,0]
59       ypp=np.inner(a,b)
60       b=[-sin(Ry),0,cos(Ry)]
61       zpp=np.inner(a,b)
62       [xg,yg,zg]=[xpp+xc,ypp+yc,zpp+zc]
63       return [xg,yg,zg]

65  #—————————————————————————————————————透视变换
66  def perspective(xfp,yfp,zfp):
67       for i in range(len(x)):
68             a=xg[i]-xfp
69             b=yg[i]-yfp
70             c=zg[i]+abs(zfp)
71             q=np.sqrt(a*a+b*b+c*c)
72             ux=a/q
73             uy=b/q
74             uz=c/q
75             qh=q*abs(zfp)/(zg[i]+abs(zfp))
76             xh=ux*qh+xfp
77             yh=uy*qh+yfp
78             zh=0
79             xg[i]=xh
80             yg[i]=yh
81             zg[i]=zh

83  xfp=80 #—————————————————————————焦点坐标
84  yfp=50
85  zfp=-100

87  xc=80 #——————————————重新定义中心坐标
88  yc=50
89  zc=50

91  Ry=radians(45)  #—————————————————————旋转角度

93  plothousey(xc,yc,zc,Ry)               #—-旋转
94  perspective(xfp,yfp,zfp)              #—-变换
95  plothouse(xg,yg,zg)                   #—-绘制

97  plt.show()
代码清单 4-1
程序 PERSPECTIVE

图 4-5 至 4-8 展示了代码清单 4-1 的输出结果。图 4-5 显示了房屋未旋转（Ry=0）时的方向。右侧为红色。焦点位于 xc=80, yc=50, -100。这与房屋中心对齐，但在 xy 平面前方 100 个单位。图 4-6 显示了房屋绕 y 方向旋转 45 度后的效果。透视效果显而易见。图 4-7 显示了相同设置下的房屋，但焦点从 zfp=-100 向后移至 zfp=-600。你可以看到图像如何被压平，透视效果基本消失。图 4-8 显示了一些随机设置下的房屋。按照代码清单 4-1 中的步骤，你应该能够相当轻松地创建更复杂的场景。

![](img/456962_2_En_4_Fig8_HTML.jpg)

从正面侧面视角展示的棚屋形房屋插图。

图 4-8

Ry=-60, zfp=-100, xc=40, yc=70, xfp=100, zfp=-80 时的透视图像

![](img/456962_2_En_4_Fig7_HTML.jpg)

从正面视角展示的棚屋形房屋插图。

图 4-7

Ry=45, zfp=-600 时的透视图像

![](img/456962_2_En_4_Fig6_HTML.jpg)

从侧面视角展示的棚屋形房屋插图。

图 4-6

Ry=45, zfp=-100 时的透视图像

![](img/456962_2_En_4_Fig5_HTML.jpg)

从正面视角展示的棚屋形房屋插图。

图 4-5

Ry=0, zfp=-100 时的透视图像

如果将焦点放得更靠近 xy 平面，比如 z=-70，你会获得更显著的透视效果。问题在于，焦点应该放在哪里？如果你将图像投影到 xy 平面上，显然它应该位于该平面的前方（即 -z 方向）。但焦点的 x、y 坐标呢？最佳结果，即最接近人眼所见的效果，是将焦点放在与房屋中心相同的 x、y 坐标上。当然，如果模型中有许多对象，例如更多的房屋和树木，那么焦点放在哪里就不那么明显了。所有摄影师和画家都面临这个困境：什么角度能产生最吸引人的视野？通常，将焦点置于 xy 平面前方，且坐标与模型的大致中心相对应，会获得最佳效果。这类似于将相机对准要拍摄场景的中心。维米尔在他的许多画作中都选择了这种结构。事实上，在他的一些画布上，艺术史学家在画布的消失点处发现了一个钉孔，所有平行线（如房间角落和地砖）都汇聚于此。这个钉孔大致位于场景的中心。据信，他将一根绳子系在画布背后木支架上钉入的钉子上，并用它来描绘汇聚线，就像你在算法中使用线条一样。你可以在维米尔的许多室内画作中看到这种结构。

## 总结

在本章中，你学习了如何构建透视视图。其几何原理基于一个简单的盒式相机。你将透视图像投影到了 xy 平面上。你也可以使用任何其他坐标平面，例如 xz 平面；其几何原理是相似的。你探讨了焦点放置位置的问题，这对应于观察者或相机的观察点。答案是，除非你在寻找一种不寻常的图像，否则应将其放置在模型中心相同或大致相同的 x、y 坐标上。这是维米尔在许多画作中使用的结构。它会把你的视线吸引到画作的中心。

