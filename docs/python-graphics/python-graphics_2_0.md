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
```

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

