# 8. 二维数据绘图

在本章中，你将学习绘制二维数据的样式和技巧。你将先从一些简单的图表开始，然后逐步过渡到在同一张图上包含多组数据的图表。虽然 Python 内置了专门的函数，可以非常高效地完成这项工作，通常只需要几行代码，但你会发现，通过采用更手动的方式并发挥创意，用简单的 Python 命令补充这些专用函数，可以让你的图表更加精美。例如，图 8-1 中的图表在完成设置和输入数据后，仅需三行专用代码。而另一方面，图 8-5 如果仅使用专门的 Python 命令来创建则颇具挑战性，但清单 8-5 正是这样实现的。使用简单的命令，再加上一点创意，往往能让工作变得更容易，并产生更好的效果。在学习了简单的数据图表之后，你将进入线性回归部分，即用一条直线拟合数据集。然后，你将看到如何用非线性数学函数来拟合数据。最后要探索的是样条曲线。样条曲线是一条平滑的曲线，它穿过每一个数据点。

图 8-1 展示了一个数学函数的图表。该图表由清单 8-1 创建。其中，第 13 行设置了 x 轴的数值范围，本例中从 0 到 150，步长为 1。这意味着函数将在这个范围内绘制。第 8 行的坐标轴定义具有相同的范围，但它们也可以不同。例如，如果第 8 行是 `plt.axis([0,200,0,100])`，绘图区域的宽度将是 200，但函数仍然会从 0 绘制到 150。这种组合会将函数图定位在绘图区域的左侧。第 8 行指定的 y 轴上限是 100。正如第 1 章所解释的，过去我们希望 x 轴的范围是 y 轴的 150%。这是为了确保正方形显示为正方形而非矩形，圆形显示为正圆而非椭圆。但在数据绘图中，通常没有正方形或圆形，因此可能没有必要这样做。

被绘制的函数在第 14 行定义。这是一个简单的指数函数 `y1` 相对于 `x`。第 17 行用蓝色绘制它，并附加标签 `y1`，该标签将被第 20 行的 `legend()` 函数使用。在第 20 行，`loc` 等于图例的位置，可以是上、中、下与左、中、右的任意组合。这里使用的是 `'upper left'`。如果指定 `'best'`，Python 将自动确定最佳位置。如你所见，第 13、14 和 17 行基本上构成了整个绘图操作。

![](img/456962_2_En_8_Fig1_HTML.jpg)

一个图表显示了一条温度曲线，该曲线呈凹形递增，大致介于 (0, 10) 和 (127, 100) 之间。

图 8-1

由清单 8-1 生成的数据图

```
1  """
2  DATAPLOT1
3  """

5  import matplotlib.pyplot as plt
6  import numpy as np

8  plt.axis([0,150,0,100])
9  plt.axis('on')
10 plt.grid(True)

12 #——————————定义函数 y1 vs x
13 x=np.arange(0,150,1)
14 y1=10+np.exp(.035*x)

16 #——————————绘制 y1 vs x
17 plt.plot(x, y1,'b',label='y1')

19 #——————————–绘制图例
20 plt.legend(loc='upper left')

22 plt.show()
清单 8-1
程序 DATAPLOT1
```

在清单 8-2 中，你在同一张图上绘制了两个函数 `y1` 和 `y2`。第 18 和 19 行执行绘图操作。你添加了标签 `Temperature` 和 `Pressure`，它们将被 `legend()` 函数使用。在第 25 行，你添加了 `marker='s'`，这会在温度曲线的每个数据点处绘制一个方块；第 26 行的 `marker='*'` 会在压力曲线的每个点处绘制一个星号。其他可用的标记样式请参见 [`https://matplotlib.org/api/markers_api.html`](https://matplotlib.org/api/markers_api.html)。

在图 8-2 中，请注意数据图的水平范围 (20-140) 小于 x 轴的绘图宽度 (0-150)。让数据不触及图表的边缘有时可以使图表更易读。要让数据图跨越图表的整个宽度，只需将第 8 行改为 `plt.axis([20,140,0,100])`。类似地，y 值的范围也可以更改。

![](img/456962_2_En_8_Fig2_HTML.jpg)

一个图表有两条波动且相交的线，分别代表温度和压力。温度线经过 (20, 30)、(40, 50)、(60, 30)、(100, 70)、(120, 42) 和 (140, 80)。压力线经过 (20, 45)、(60, 40)、(80, 60)、(100, 60) 和 (140, 70)。数值为近似值。

图 8-2

由清单 8-2 生成的数据图

```
1  """
2  DATAPLOT2
3  """

5  import matplotlib.pyplot as plt
6  import numpy as np

8  plt.axis([0,150,0,100])
9  plt.axis('on')
10 plt.grid(True)

12 #—————————————定义数据点
13 x=[20,40,60,80,100,120,140]
14 y1=[30,50,30,45,70,43,80]
15 y2=[45,35,40,60,60,55,70]

17 #—————————————绘制带标签的线条
18 plt.plot(x,y1,'b',label='Temperature')
19 plt.plot(x,y2,'r',label='Pressure')

21 #—————————————图例
22 plt.legend(loc='upper left')

24 #—————————————添加标记
25 plt.scatter(x,y1,color='b',marker='s')
26 plt.scatter(x,y2,color='r',marker='*',s=50)

28 plt.show()
清单 8-2
程序 DATAPLOT2
```

在清单 8-2 中，你针对同一个 y 轴显示了两个函数：`temperature` 和 `pressure`。当然，这假设 y 轴上的值同时适用于 T 和 p。但如果压力值远大于或远小于温度值呢？压力图可能会超出图表范围，或者小到难以辨认。这时你需要两个垂直刻度，一个用于温度，另一个用于压力。

在清单 8-3 中，你降低了压力值，如第 14 行所示。如果使用与温度相同的垂直刻度绘制，它们会在图表上显得过低。你可以通过引入第二个垂直轴来解决这个问题，温度在左侧，压力在右侧。第 17-20 行绘制温度数据。第 20 行允许你将垂直刻度线的颜色更改为任意颜色，此处为红色。第 21 行在左上角绘制一个图例。第 24-27 行在图表的右侧绘制第二个刻度。第 24 行建立了一个“孪生”绘图轴。这个孪生轴包含已建立的水平 x 轴以及右侧的一个新垂直 y 轴。该组中的其余命令都指向这第二个 y 轴。第 26 行将此轴标记为 `Pressure`。第 27 行将刻度线和数字改为蓝色。第 28 行在右上角绘制第二个图例。如果你尝试为温度和压力绘制单个图例，你会发现结果取决于你在代码中放置 `legend()` 函数的位置。如果你像这里一样使用两个单独的 `legend()`，并将它们放在同一位置（例如左上角），其中一个会覆盖另一个。如果你尝试在代码末尾只使用一个 `legend()`，它只会显示一个仅包含压力的图例。见图 8-3。在下一个程序中，你将看到解决这个问题的方法。

![](img/456962_2_En_8_Fig3_HTML.jpg)

一张温度和压力随时间变化的双轴图包含两条上升曲线。温度曲线从 (20, 30) 延伸至 (140, 86)。压力曲线从 (20, 2) 延伸至 (140, 9.6)。两者在 (120, 70) 处相交。数值均为近似值。

图 8-3

由代码清单 8-3 生成的数据图

```
1  """
2  DATAPLOT3
3  """

5  import matplotlib.pyplot as plt
6  import numpy as np

8  plt.axis([0,140,0,100])
9  plt.axis('on')
10 plt.grid(True)

12 t=[20,40,60,80,100,120,140] #———时间
13 T=[30,33,37.5,44,55,70,86] #———温度
14 p=[1.8,2.3,3,4,5.4,7.3,9.6] #———压力

16 #———————在左侧纵轴上用红色绘制 T 与 t 的关系图。
17 plt.plot(t,T,color='r',label='Temperature')
18 plt.xlabel('Time')
19 plt.ylabel('Temperature',color='r')
20 plt.tick_params(axis='y',labelcolor='r')
21 plt.legend(loc='upper left')

23 #———————在右侧纵轴上用蓝色绘制 P 与 t 的关系图。
24 plt.twinx()
25 plt.plot(t,p,color='b',label='Pressure')
26 plt.ylabel('Pressure', color='b')
27 plt.tick_params(axis='y', labelcolor='b')
28 plt.legend(loc='upper right')

30 #———————为图表添加标题
31 plt.title('Test Results')

33 plt.show()
```

代码清单 8-3
程序 `DATAPLOT3`

在代码清单 8-4 中，你尝试解决在前一个程序中遇到的 `legend()` 问题。第 12 行创建了一个名为 `ax1` 的绘图对象，它将包含一个子图。第 14 行绘制网格。第 8-10 行设置数据列表。第 16 行标记 x 轴。第 18 行用红色绘制温度曲线并将其命名为 `l1`。第 20 行设置左侧纵轴的刻度范围，该范围将从 0 到 100。第 21 行用红色标记该轴。第 23 行创建一个 `twin()` 第二纵轴（包含 x 轴）作为 `ax2`。第 25 行用蓝色绘制曲线 `l2`。第 27 行将刻度范围设置为 0-10。第 28 行标记该轴。第 30 和 31 行指定要显示在图例中的曲线。第 32 行绘制图例。语法看起来有点晦涩，但它是有效的，如图 8-4 所示。

![](img/456962_2_En_8_Fig4_HTML.jpg)

一张温度和压力随时间变化的双轴图包含两条上升曲线。温度曲线从 (0, 28) 延伸至 (120, 86)。压力曲线从 (0, 1.8) 延伸至 (120, 9.5)。两者在 (85, 60) 处相交。数值均为近似值。

图 8-4

由代码清单 8-4 生成的数据图

```
1  """
2  DATAPLOT4
3  """

5  import matplotlib.pyplot as plt
6  import numpy as np

8  t=[0,20,40,60,80,100,120]
9  T=[28,30,35,43,55,70,85]
10 p=[1.8,2.3,3,4,5.4,7.3,9.6]

12 fig, ax1 = plt.subplots() #———创建一个包含子图的绘图对象 ax1

14 plt.grid(True) #———绘制网格

16 ax1.set_xlabel('Time (hrs)') #———标记 ax1 的 X 轴

18 l1=plt.plot(t,T,'r',label='Temperature') #———用红色绘制温度曲线作为曲线 l1

20 ax1.set_ylim([0,100]) #———设置 ax1 的 Y 轴范围
21 ax1.set_ylabel(r'Temperature (° K)', color='r') #———标记 ax1 的 Y 轴

23 ax2 = ax1.twinx() #———将 ax2 设置为 ax1 的双轴

25 l2=plt.plot(t, p, 'b',label='Pressure') #———用蓝色绘制压力曲线作为曲线 l2

27 ax2.set_ylim([0,10]) #———设置 ax2 的 Y 轴范围
28 ax2.set_ylabel('Pressure (psi)', color='b') #———标记 ax2 的 Y 轴

30 line1,=plt.plot([1],label='Temperature',color='r') #———图例的第 1 行
31 line2,=plt.plot([2],label='Pressure',color='b') #———图例的第 2 行
32 plt.legend(handles=[line1,line2],loc='upper left') #———绘制图例

34 plt.title('Test Data')
```

代码清单 8-4
程序 `DATAPLOT4`

在代码清单 8-5 中，你绘制了多条曲线，并为每条曲线提供了各自的垂直刻度。第 12-14 行定义了时间、温度和压力数据的列表。在第 15 行，你引入了第三个因变量 `volume v`。第 17 行创建了一个名为 `pp=[ ]` 的新列表，该列表将用于垂直缩放压力数据。你可以直接缩放并替换 `p=[ ]` 中的元素，但这样会破坏原始值。在这个程序中这不成问题，但保留原始值不变是一种好习惯，以防你之后需要修改它们。第 18-19 行将 `p` 中包含的原始压力值缩放 10 倍，并将结果追加到 `pp` 中。第 21-23 行对 `v` 执行相同操作，将体积数据缩放 100 倍。第 25-28 行绘制曲线并绘制图例。第 30-33 行用蓝色在右侧 y 轴上绘制压力刻度。第 35-37 行标记三个轴。第 39-43 行用绿色绘制体积刻度值。第 45-46 行绘制绿色的垂直轴。这是通过将字符 `|` 作为文本沿右侧向上绘制来实现的。通常你会希望从垂直体积轴的顶部到底部绘制一条单线，但 Python 不允许在主绘图区域之外绘制线条或散点。不过，它允许绘制文本。因此，你通过一系列 `|` 标记构建了一条垂直线。如果需要，你可以用这种方式添加更多垂直轴。见图 8-5。

这个程序中使用的方法比以前的方法更偏手动操作。之前的程序主要依赖专门的 Python 语法。这种方法的好处是它有效、非常灵活，并且不需要增加太多代码行。这种 Python 语法与创造性手动操作技术的结合实际上非常强大。有时，跳出固有思维模式是值得的。

![](img/456962_2_En_8_Fig5_HTML.jpg)

一张温度、压力和体积随时间变化的双轴图包含两条上升曲线和一条下降曲线。温度曲线从 (20, 30) 延伸至 (120, 85)，压力曲线从 (20, 2) 延伸至 (120, 9.8)，体积曲线从 (20, 0.6) 延伸至 (120, 0.2)。数值均为近似值。

图 8-5

由代码清单 8-5 生成的数据图

```
1  """
2  DATAPLOT5
3  """
4
5  import matplotlib.pyplot as plt
6  import numpy as np
7
8  plt.axis([0,140,0,100])
9  plt.axis('on')
10 plt.grid(True)
11
12 t=[20,40,60,80,100,120] #———时间
13 T=[30,35,43,55,70,85] #———温度
14 p=[2,3,4,5.3,7.3,9.6] #———压力
15 v=[.6,.58,.54,.46,.35,.2] #———体积
16
17 pp=[ ] #———用于存储缩放后压力值以便绘图的列表
18 for i in np.arange(0,len(p),1):
19       pp.append(p[i]*10) #———将 p 缩放 10 倍
20
21 vv=[ ] #———用于存储缩放后体积值以便绘图的列表
22 for i in np.arange(0,len(v),1):
23       vv.append(v[i]*100) #———将体积缩放 100 倍
24
25 plt.plot(t,T,color='r',label='Temperature',marker='o') #———绘制温度曲线
26 plt.plot(t,pp,color='b',label='Pressure',marker='s') #———绘制缩放后的压力曲线
27 plt.plot(t,vv,color='g',label='Volume',marker='d') #———绘制缩放后的体积曲线
28 plt.legend(loc='upper left')
29
30 for y in np.arange(0,100+1,20): #———绘制压力刻度值
31      a=y/10
32      a=str(a) #———转换为字符串以便作为文本绘制
33      plt.text(142,y,a,color='b')
34
35 plt.xlabel('Time (hrs)') #———标记坐标轴
36 plt.ylabel('Temperature °K',color='r')
37 plt.text(151,65,'Pressure (psi)',rotation=90,color='b')
38
39 for y in np.arange(100,-1,-20): #———绘制体积刻度值
40      a=y/100
41      a=str(a)
42      plt.text(162,y,a,color='g')
43      plt.text(159,y+2,'_',color='g')
44
45 for y in np.arange(1,99,3):
46      plt.text(157,y,'—',color='g')
47
48 plt.text(170,65,r'Volume (cm3)',rotation=90,color='g') #———标记体积刻度
49
50 plt.title('Compression Test Results') #—标题
51
52 plt.show()
```

代码清单 8-5
程序 `DATAPLOT5`

## 线性回归

线性回归是将一条最佳直线拟合到一组数据点的过程。这里的*最佳*意味着该直线与数据点的误差最小。参考图 8-6 和图 8-7，目标是确定一条直线的参数 `A` 和 `B`，

![$$ y= Ax+B $$](img/456962_2_En_8_Chapter_TeX_Equ1.png)

(8-1)

使得该直线与数据点达到最佳拟合。`B` 是直线在 `y` 轴上的截距，`A` 是其斜率。每个数据点 `i` 的坐标为 `x[i]`, `y[i]`。每个数据点相对于直线都有误差 `e[i]`。直线与数据点的最佳拟合将出现在 `A` 和 `B` 满足以下条件时：

![$$ \sum \limits_{i=1}^n{e}_i²= minimum $$](img/456962_2_En_8_Chapter_TeX_Equ2.png)

(8-2)

其中 `e(i)` 是数据点 `i` 到回归直线的垂直偏差，如图 8-7 所示，`n` 是数据点的数量。这等价于将 RMS 误差降至最低。在公式 8-2 中对 `e[i]` 进行平方，是为了处理 `e[i]` 的负值。可以证明，当满足以下条件时，公式 8-2 成立：

![$$ A=\frac{C_3-{nC}_1{C}_2}{C_4-{nC}_1{C}_1} $$](img/456962_2_En_8_Chapter_TeX_Equ3.png)

(8-3)

![$$ B={C}_2-{AC}_1 $$](img/456962_2_En_8_Chapter_TeX_Equ4.png)

(8-4)

![$$ {C}_1=\frac{1}{n}\sum \limits_{n=1}^n{t}_i $$](img/456962_2_En_8_Chapter_TeX_Equ5.png)

(8-5)

![$$ {C}_2=\frac{1}{n}\sum \limits_{n=1}^n{v}_i $$](img/456962_2_En_8_Chapter_TeX_Equ6.png)

(8-6)

![$$ {C}_3=\sum \limits_{n=1}^n{v}_i{t}_i $$](img/456962_2_En_8_Chapter_TeX_Equ7.png)

(8-7)

![$$ {C}_4=\sum \limits_{n=1}^n{t}_i{t}_i $$](img/456962_2_En_8_Chapter_TeX_Equ8.png)

(8-8)

在代码清单 8-6 中，回归例程被添加到代码清单 8-5 中，从第 52 行开始。它将一条回归直线拟合到绿色的 `Volume` 曲线。第 55-60 行计算了上面定义的系数 `C1`-`C4`。第 55 行的 `np.sum()` 对列表 `t` 中的元素求和。第 57 行的 `np.multiply()` 将列表 `v` 和 `t` 中的元素逐个相乘，生成列表 `a`。然后第 58 行对 `a` 中的元素求和。第 62 和 63 行根据公式 8-3 和 8-4 计算 `A` 和 `B`。第 65-68 行使用散点绘制回归直线；第 66 行计算 `v` 相对于 `t` 的值作为 `vp`，即 `v` 的绘图值；第 67 行将 `vp` 缩放 100 倍以便绘图；第 68 行执行绘图操作。

公式 8-2 指出，最小化 `e(i)²` 等价于最小化 RMS 值。RMS 值为：

![$$ RMS={\left[\frac{\sum_{1=1}^ne{(i)}²}{n}\right]}^{\frac{1}{2}} $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ9.png)

(8-9)

这在第 71-76 行中计算。第 73 行计算 `e(i)`。第 74 行将其平方为 `ee`，然后在第 75 行求和为 `sumee`，得到公式 (8-9) 中的分子。第 76 行根据公式 8-9 计算 RMS。显然，最小化 `Σe(i)²` 等价于最小化 RMS 值。

程序的其余部分在图上放置标签和数值。第 83 行减少了 `vp1`（回归直线的起始值）的位数；第 84 行将其绘制出来。第 86-88 行绘制了结束值。`A` 和 `B`（`Ap` 和 `Bp`）在第 90-96 行中类似地绘制。

除了第 83 行使用的语法外，Python 中还有其他减少位数的方法。但是，如果要缩短的数字为负数，减号可能不会出现在输出中。这在某些 Python 版本中可能是一个问题。

![](img/456962_2_En_8_Fig6_HTML.png)

图 8-6

由代码清单 8-6 生成的体积曲线的直线拟合

![](img/456962_2_En_8_Fig7_HTML.jpg)

图 8-7

代码清单 8-6 使用的模型，显示了数据点 1,2,3,4…i 及其直线拟合。`e[i]`=数据点 `i` 相对于直线的误差

```
# REGRESSION1

## 与 DATAPLOT5 相同

### 对 Volume v 与 t 进行直线拟合

```python
n=len(v)

c1=np.sum(t)/n #———对列表 t 的值求和并除以 n，= t 的平均值
c2=np.sum(v)/n #———对列表 v 的值求和并除以 n，= v 的平均值
a=np.multiply(v,t) #———将列表 v 与 t 逐个元素相乘 = 列表 a
c3=np.sum(a) #———对 a 的元素求和
a=np.multiply(t,t) #———将列表 t 与 t 逐个元素相乘 = 列表 a
c4=np.sum(a) #———对 a 的元素求和

A=(c3-n*c1*c2)/(c4-n*c1*c1) #———直线参数 A 和 B
B=c2-A*c1

for tp in np.arange(t[0],t[5],2): #———用散点绘制直线
     vp=A*tp+B
     vp=vp*100 #———缩放 vp 以便绘图
     plt.scatter(tp,vp,color='g',s=1)

#—————————————————————计算 RMS 误差
sumee=0
for i in range(len(t)):
     e=(v[i]-(A*t[i]+B))
     ee=e*e
     sumee=sumee+ee
     rms=np.sqrt(sumee/n)

#—————————————————标签
plt.text(60,28,'v=At+B',color='g')
plt.arrow(78,30,6,6,head_length=3,head_width=1.5,color='g',linewidth=.5)

vp1=A*t[0]+B #——————直线的起始 v 值
vp1='%7.4f'%(vp1) #——————减少小数位数
plt.text(2,64,vp1,color='g') #———绘图

vp2=A*t[5]+B #——————直线的结束 v 值
vp2='%7.4f'%(vp2)
plt.text(122,25,vp2,color='g')

Ap='%7.5f'%(A)
plt.text(65,18,'A=',color='g')
plt.text(72,18,Ap,color='g') #———打印 A 的值

Bp='%7.5f'%(B)
plt.text(65,12,'B=',color='g')
plt.text(73,12,Bp,color='g') #———打印 B 的值

rms='%7.3f'%(rms)
plt.text(95,3,'RMS error=',color='g')
plt.text(123,3,rms,color='g') #———打印 RMS 误差

plt.show()
```

代码清单 8-6
程序 REGRESSION1

## 函数拟合

在代码清单 8-6 中，你绘制了一条直线来拟合代表体积随时间变化测量值的数据点。你很幸运，这个问题有一个解析解，如公式 8-2、8-3 和 8-5 所示。在本节中，你将用一个任意函数来拟合同一数据集。该函数是用户自定义的；也就是说，你可以指定任何你想要的函数，只要你认为它能给出良好的拟合效果。在代码清单 8-7 中，你将尝试以下关系式：

![$$ v={Ax}²+B $$](img/456962_2_En_8_Chapter_TeX_Equ10.png)

(8-10)

与上一节一样，你的任务是找到能使该函数最佳拟合数据点的 A 和 B 的值。由于你希望能够使用任意函数，因此为每个你想尝试的函数推导出问题的闭式数学解显然是不省时的。这里你将使用一种暴力方法，该方法涉及在 A 和 B 的预期范围内，针对许多 A 和 B 的值计算公式 8-10 中的参数 A 和 B，从而得到使均方根误差最小的值。这是一种实践方法；需要对问题有一定的洞察力。例如，观察图 8-8 中的 `v(t)` 曲线和公式 8-10 表明，公式 8-10 中的参数 B（即 `t=t[0]` 处的 V 轴（绿色）截距）应位于 0.5 和 0.7 之间。类似地，你可以假设 A 会非常小，因为公式 8-10 涉及 t 的平方，其值最大可达 `t[5]=120`。你还可以通过观察看出 A 应为负数。因此，你可以尝试 A 的范围为 -0.001 到 0。计算 B 在 0.5 到 0.7 之间、A 在 -0.001 到 0 之间的许多组合的误差。这将为你提供在这些范围内对应几乎最低误差的 A 和 B。我说“几乎”最低误差，是因为在 A 和 B 的预期范围内循环时，你是以小步长进行的。步长越精细，最终解就越精确。虽然你可以使用自动迭代技术，但这里描述的过程编码更简单，但需要用户手动迭代。其工作原理如下：在猜测了 A 和 B 的初始范围后，当你得到结果时，你可以通过缩小、扩大或移动范围来使用精炼后的值再次运行。你还可以更改搜索增量 `dB`（第 61 行）和 `dA`（第 64 行）。只需进行几次这样的手动迭代，你应该就能得到满足任何精度要求的解。

参考代码清单 8-7，其大部分内容与代码清单 8-6 相同。第 59-64 行定义了搜索例程的界限 `B1` 和 `B2`，它们是 B 范围的起点和终点；以及 A 范围的 `A1` 和 `A2`。`dB` 和 `dA` 是增量。较小的增量会得到更精确的结果，但需要更多的处理时间。从第 70 行和第 71 行开始的两个嵌套循环首先搜索 B 范围，然后对于 B 的每个值，搜索 A 范围。在 A 和 B 的每个组合处，从第 73 行开始的循环遍历所有数据点，`len(t)` (=len(v))。第 74 行计算每个数据点与假设函数公式 8-10 之间的误差；第 75 行将其平方，第 76 行根据公式 8-2 对误差的平方求和。该总和在第 72 行初始设置为零。第 77 行表示，如果当前 A 和 B 组合产生的平方和小于先前计算的总和，则将该值替换为当前值，并将当前的 A 和 B 值设置为 `Amin` 和 `Bmin`，即对应于当前最低误差的值。当 A 和 B 循环首次运行时，第 76 行中的 `eemin` 是未知的。它在第 56 行被设置为一个非常高的值。这确保了第一个 `eemin` 会更小。在第一次循环之后，它将采用对应于产生 `sumee` 最低值的 A 和 B 最新组合的值。所有这些的最终结果是产生数据点与假设函数之间最低误差的 A 和 B 值。它们是 `Amin` 和 `Bmin`。第 86-89 行使用第 87 行中的 `Amin` 和 `Bmin` 绘制函数。第 92-97 行计算相应的均方根误差。

图 8-6 显示了 `v(t)` 的直线近似以及均方根误差 0.042，如该图上打印所示。使用非线性函数 `Ax²+B`，均方根误差为 0.0132，这要低得多。

程序的其余部分在图上放置标签。从图 8-8 中可以看出，在第 59-64 行设置的 A 和 B 的界限在图上以黑色打印为 `A1`、`A2`、`B1` 和 `B2`。程序找到的导致最低误差的值以绿色打印为 `Amin` 和 `Bmin`。使用本例中假设的 `A1`、`A2`、`B1` 和 `B2` 值，`Amin` 和 `Bmin` 落在假设范围内，因此你可以确信已经找到了接近最佳的值。但是，假设其中一个参数（例如 `B1`）选择不正确。也就是说，假设你选择了 `B1=.65` 且 `B2=.7`。程序计算出的 `Bmin` 结果将是 `B1=.65`；也就是说，它会触及 B 的下限。这将告诉你 `B1` 太高了，你应该在下次运行时降低它。类似地，如果你选择了 `B1=.5` 且 `B2=.6`，`Bmin` 会触及 B 的上限，表明你应该提高 `B2`。

还有其他可用的曲线拟合函数，类似于你在这里开发的这个；请访问 [`https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html)。通过互联网搜索可以找到其他函数。你在这里开发的这个函数具有开放、简单、易于使用的优点，而且你可以控制它。

![](img/456962_2_En_8_Fig8_HTML.png)

温度、压力和体积随时间变化的双轴图有一条上升曲线和一条下降曲线。温度曲线介于 (20, 30) 和 (120, 85) 之间，压力曲线介于 (20, 2) 和 (120, 9.8) 之间，体积曲线介于 (20, 0.618) 和 (120, 0.215) 之间。值为估计值。

图 8-8

由代码清单 8-7 生成的体积曲线函数拟合
```

```
"""
REGRESSION2
"""
#——————————与 REGRESSION1 相同————————————

#———————————————————对 v 与 t 进行抛物线拟合
n = len(v)
eemin = 10**10 #———eemin 的初始值，故意设得很大

#—————————————循环参数
B1 = .5
B2 = .7
dB = .001
A1 = -.001
A2 = 0.
dA = .0000001

#—————————————遍历 A 和 B 的所有组合
#—————————————范围由循环参数定义
#—————————————寻找能产生最佳拟合的 Amin, Bmin
#—————————————使函数与数据点拟合
for B in np.arange(B1, B2, dB):
    for A in np.arange(A1, A2, dA):
        sumee = 0
        for i in range(len(t)):
            e = (v[i] - (A * t[i] * t[i] + B)) #———数据点 i 在 A, B 下的误差
            ee = e * e #———误差平方
            sumee = sumee + ee #———误差平方和
            if sumee < eemin: #———如果当前和小于当前最小值 eemin 则
                eemin = sumee #———设置新的最小值 = sumee
                Amin = A #———设置新的 Amin = A
                Bmin = B #———设置新的 Bmin = B

#—————————————上述 Amin, Bmin 将产生最佳拟合

#—————————————绘制最佳拟合函数及散点图
#—————————————从 t[0] 到 t[5]，步长为 2
for tp in np.arange(t[0], t[5], 2):
    vp = Amin * tp * tp + Bmin
    vp = vp * 100 #—缩放以便绘图
    plt.scatter(tp, vp, color='g', s=1)

#—————————————————计算 RMS 误差
sumee = 0
for i in range(len(v)):
    e = (v[i] - (Amin * t[i] * t[i] + Bmin)) #———每个数据点的误差
    ee = e * e #———误差平方
    sumee = sumee + ee #———误差平方和
    rms = np.sqrt(sumee / n) #———RMS 误差

#————————————————————————标签
plt.text(100, 50, 'v=At+B', color='g')
plt.arrow(99, 50, -6.5, -6.5, head_length=3, head_width=1.5, color='g', linewidth=.5)

A = Amin
B = Bmin

vp1 = A * t[0] * t[0] + B
vp1 = '%7.3f' % (vp1)
plt.text(2, 63, vp1, color='g')

vp2 = A * t[5] * t[5] + B
vp2 = '%7.3f' % (vp2)
plt.text(119, 22, vp2, color='g')

Ap = '%8.6f' % (A)
plt.text(59, 18, 'Amin=', color='g')
plt.text(74, 18, Ap, color='g')

Bp = '%8.6f' % (B)
plt.text(59, 12, 'Bmin=', color='g')
plt.text(75.2, 12, Bp, color='g')

rms = '%7.4f' % (rms)
plt.text(95, 3, 'RMS error=', color='g')
plt.text(120, 3, rms, color='g')

A1 = '%8.6f' % (A1)
plt.text(60, 90, 'A1=')
plt.text(69, 90, A1)

A2 = '%8.6f' % (A2)
plt.text(60, 85, 'A2=')
plt.text(70.2, 85, A2)

B1 = '%8.6f' % (B1)
plt.text(60, 75, 'B1=')
plt.text(70.2, 75, B1)

B2 = '%8.6f' % (B2)
plt.text(60, 70, 'B2=')
plt.text(70.2, 70, B2)

plt.show()
```

清单 8-7
程序 `REGRESSION2`

## 样条曲线

图 8-9 中显示的曲线称为样条曲线。它们的特点是穿过各自的数据点（以圆点表示）。每条曲线也是“自然”样条曲线，因为端点处没有扭曲。用微积分的术语来说，端点的二阶导数为零。

![](img/456962_2_En_8_Fig9_HTML.jpg)

`y` 与 `x` 的关系图显示了两条相交的样条曲线。虚线曲线穿过 `(20, 80)`、`(40, 35)`、`(60, 70)`、`(80, 30)`、`(100, 60)` 和 `(120, 40)`。实线曲线穿过 `(20, 30)`、`(40, 45)`、`(60, 18)`、`(80, 65)`、`(100, 50)` 和 `(120, 80)`。数值为近似值。

图 8-9

由清单 8-8 生成的样条曲线

由薄木条构成的样条曲线曾一度广泛应用于造船业，因为需要制造光滑的船体形状。在放样车间，工人会将钉子钉入地板，然后将薄木条弯曲环绕在钉子周围。随后，弯曲木条的形状会被描摹到下方的纸张或胶合板上。这个形状被用来切割全尺寸模具，用于建造过程。“样条”一词被认为源自丹麦语 *splind* 或北弗里斯兰语 *splinj*，两者都是古老的造船地区。二战后，在造船和飞机设计与制造中，机械样条的使用被数学推导的曲线所取代。

你将在此使用的样条曲线的数学关系称为三次样条曲线。其形式为

![$$ x={Axq}³+{Bxq}²+ Cxq+ Dx $$](img/456962_2_En_8_Chapter_TeX_Equ11.png)

(8-11)

由于样条曲线上的每个点都由两个坐标 `x` 和 `y` 定义，因此你需要公式 8-11 的两个版本：

![$$ x={Axq}³+{Bxq}²+ Cxq+ Dx $$](img/456962_2_En_8_Chapter_TeX_Equ12.png)

(8-12)

![$$ y={Ayq}³+{Byq}²+ Cyq+ Dy $$](img/456962_2_En_8_Chapter_TeX_Equ13.png)

(8-13)

你的任务是确定系数 `Ax` → `Cx` 和 `Ay` → `Cy`。一旦得到它们，你就能绘制样条曲线。为此，你需要在各个分段内（即相邻数据点之间）为 `x` 和 `y` 分别拟合一个方程。例如，点 2 和点 3 之间的区域是一个分段；点 3 和点 4 之间是另一个分段。你还需要使用每个分段左右两侧数据点的信息。

图 8-10 显示了一组数据点及其编号方案。第 21 行中的 `nop` 是数据点的**数量**。这里有六个数据点，所以 `nop=6`。有五个点间分段。你将使用列表来跟踪所有内容。请记住，Python 希望列表从第 `[0]` 个元素开始。在点 `[3]`（即第四个数据点，`i=3`）处，你可以看到左侧的长度 `q[2]` 和右侧的长度 `q[3]`。每个都是弦长，即从一个点到下一个点的直线距离。

![](img/456962_2_En_8_Fig10_HTML.jpg)

一个图表显示了一条波浪形的样条曲线，有 6 个点，标记为 `i = 0, 1, 2, 3, 4` 和 `5`。它穿过 `(20, 30)`、`(40, 45)`、`(60, 35)`、`(80, 55)`、`(100, 50)` 和 `(120, 80)`。标记为 `q 2` 和 `q 3` 的直线分别位于 `i = 2` 和 `3` 之间，以及 `i = 3` 和 `4` 之间。数值为近似值。

图 8-10

清单 8-8 使用的模型

现在仅参考公式 8-12 中的 `x` 方程，你可以将点 `[3]` 处的“斜率” `mx[3]` 定义为

![$$ mx\left[3\right]=\left(\frac{x\left[3\right]-x\left[2\right]}{q\left[2\right]}+\frac{x\left[4\right]-x\left[3\right]}{q\left[3\right]}\right)\ast .5 $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ14.png)

(8-14)

这是左侧和右侧“斜率”在点`[3]`处的平均值。我之所以给“斜率”加上引号，是为了强调它并非传统意义上的斜率（如`∆y/∆x`），而是每个`∆x`（x 的增量）除以弦长`q[]`。对于任意点`[i]`，

![$$ mx\left[i\right]=\left(\frac{x\left[i\right]-x\left[i-1\right]}{q\left[i-1\right]}+\frac{x\left[i+1\right]-x\left[i\right]}{q\left[i\right]}\right)\ast .5 $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ15.png)

(8-15)

`my[i]`的方程与之类似。由于`mx[i]`和`my[i]`依赖于`i`点前后的坐标值，因此对于第一个点和最后一个点，即`mx[0]`和`mx[nop-1]`，需要单独的方程：

![$$ mx\left[0\right]=\left(x\left[1\right]-x\left[0\right]\right)/q\left[0\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ16.png)

(8-16)

![$$ my\left[0\right]=\left(y\left[1\right]-y\left[0\right]\right)/q\left[0\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ17.png)

(8-17)

![$$ mx\left[ nop-1\right]=\left(x\left[ nop-1\right]-x\left[ nop-2\right]\right)/q\left[ nop-2\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ18.png)

(8-18)

![$$ my\left[ nop-1\right]=\left(y\left[ nop-1\right]-y\left[ nop-2\right]\right)/q\left[ nop-2\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ19.png)

(8-19)

根据这些定义，可以证明：

![$$ dx\left[i\right]=x\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ20.png)

(8-20)

![$$ dy\left[i\right]=y\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ21.png)

(8-21)

![$$ cx\left[i\right]= mx\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ22.png)

(8-22)

![$$ cy\left[i\right]= my\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ23.png)

(8-23)

![$$ bx\left[i\right]=\left(3x\left[i+1\right]-2 cx\left[i\right]q\left[i\right]-3 dx\left[i\right]- mx\left[i+1\right]q\left[i\right]\right)/q\left[i\right]q\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ24.png)

(8-24)

![$$ by\left[i\right]=\left(3y\left[i+1\right]-2 cy\left[i\right]q\left[i\right]-3 dy\left[i\right]- my\left[i+1\right]q\left[i\right]\right)/q\left[i\right]q\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ25.png)

(8-25)

![$$ ax\left[i\right]=\Big( mx\left[i+1\right]-2 bx\left[i\right]q\left[i\right]- cx\left[i\right]/3q\left[i\right]q\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ26.png)

(8-26)

![$$ ay\left[i\right]=\Big( my\left[i+1\right]-2 by\left[i\right]q\left[i\right]- cy\left[i\right]/3q\left[i\right]q\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ27.png)

(8-27)

这些系数基于以下要求：在数据点处的样条段交点，样条的位置及其斜率必须从一个分段到下一个分段保持一致。此外，斜率的变化率（二阶导数）也必须匹配；否则样条形状会出现角度不连续。在样条的起始点（`i=0`），没有相邻分段，因此要求该点处斜率的变化率（挠度的二阶导数）为零。这意味着，如果样条从第一个点向左延伸，它将是一条直线，其斜率与该点处样条段的斜率相同。在梁的力学中，称为`M`的弯矩会产生斜率`y`的变化率；即`d²y/dx² ≈ M`。弯矩`M`会使该点处的样条弯曲，从而产生斜率变化。由于样条两端没有任何东西产生弯矩，因此`d²y/dx² = 0`，斜率不会改变。这很直观；如果造船工人正在将一根木样条安装到一组钉在地板上的钉子上，并且他们使用的木样条条太长，多余的长度会以与最后一颗钉子处样条末端相同的角度笔直地延伸出去。同样的论点也适用于`i=nop-1`处的样条末端；其斜率没有约束，因此二阶导数为 0。这就提供了一种“自然”样条。你也可以指定其他端点条件，例如夹紧或扭转，在这种情况下，上述系数会有所不同。

以下方程用于定位点`[i]`和`[i+1]`之间样条上的点`xp, yp`：

![$$ xp= ax\left[i\right]{qq}³+ bx\left[i\right]{qq}²+ cx\left[i\right] qq+ dx\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ28.png)

(8-28)

![$$ yp= ay\left[i\right]{qq}³+ by\left[i\right]{qq}²+ cy\left[i\right] qq+ dy\left[i\right] $$](images/456962_2_En_8_Chapter/456962_2_En_8_Chapter_TeX_Equ29.png)

(8-29)

其中`qq`是弦`i`的长度。

当代码清单 8-8 绘制样条时，它会逐段绘制，从点`[0]`开始，一直到点`[nop-1]`。再次参考图 8-10，如果`i=3`，上述方程将绘制从点`[3]`到点`[4]`的样条段。要绘制从点`[0]`到`[5]`的整个样条，程序会从`[0]`开始绘制各个分段，一直到`[nop-1]`。也就是说，程序会自动绘制从`[0] → [1]`、`[1] → [2]`、...、`[5] → [6]`的分段。

参考代码清单 8-8，计算和绘图由函数`spline`执行，从第 17 行开始。在该函数的参数中，`x`和`y`是列表，在第 73 和 74 行定义。每个`x,y`对都是一个数据点的坐标。`clr`是样条的颜色，`ls`是线型。数据点在第 19 行绘制。第 21 行的`nop`是数据点的数量。第 23-33 行是长度为`nop`的零列表。你通过逐项计算值来填充这些列表。你也可以先定义空列表，然后稍后追加元素。通过现在定义列表长度，可以避免追加。两种方法都可行；这只是个人偏好问题。

第 35-38 行计算弦长`q[i]`。第 40 和 41 行计算样条起始处的斜率。第 43-45 行计算`0<i<nop-1`处的平均斜率。第 47-48 行计算样条末端处的斜率。第 51-59 行计算方程 8-28 中的系数。第 62-70 行将样条绘制为线段。

程序的控制流程位于第 73-83 行。此处绘制了两条样条曲线。第一条样条曲线的数据点集包含在第 73 和 74 行的列表中。所需的颜色和线型在第 75 和 76 行设置。第 77 行调用了函数`spline`。第二条样条曲线以类似的方式在第 79-83 行创建。通过添加更多此类例程，可以增加更多样条曲线。

打印样条曲线段范围内的 x、y 值是一件简单的事情。例如，假设你想要点 [2] 和 [3] 之间线段内的点坐标。在第 71 行插入以下代码：

```python
if i==2:
print(xp,yp)
```

这将打印直到点 [3] 的坐标值，此时 i 将变为等于 3。

```python
1  """
2  SPLINE2D
3  """

5  import matplotlib.pyplot as plt
6  import numpy as np
7  from math import sqrt

9  plt.axis([0,140,0,100])
10 plt.axis('on')
11 plt.grid(True)

13 plt.xlabel('x')
14 plt.ylabel('y')
15 plt.title('2D Splines')

17 def spline(x,y,clr,ls):

19      plt.scatter(x,y,s=30,color=clr)

21      nop=len(x)

23      q=[0]*nop
24      mx=[0]*nop
25      my=[0]*nop
26      cx=[0]*nop
27      cy=[0]*nop
28      dx=[0]*nop
29      dy=[0]*nop
30      bx=[0]*nop
31      by=[0]*nop
32      ax=[0]*nop
33      ay=[0]*nop

35      for i in range(1,nop): #———弦长 q(i)
36           a=x[i]-x[i-1]
37           b=y[i]-y[i-1]
38           q[i-1]=sqrt(a*a+b*b)

40      mx[0]=(x[1]-x[0])/q[0]
41      my[0]=(y[1]-y[0])/q[0]

43      for i in range(1,nop-1): #———平均 m[i]
44           mx[i]=((x[i]-x[i-1])/q[i-1]+(x[i+1]-x[i])/q[i])*.5
45           my[i]=((y[i]-y[i-1])/q[i-1]+(y[i+1]-y[i])/q[i])*.5

47      mx[nop-1]=(x[nop-1]-x[nop-2])/q[nop-2]
48      my[nop-1]=(y[nop-1]-y[nop-2])/q[nop-2]

50 #———————————-计算系数
51      for i in range(0,nop-1):
52           dx[i]=x[i]
53           dy[i]=y[i]
54           cx[i]=mx[i]
55           cy[i]=my[i]
56           bx[i]=(3*x[i+1]-2*cx[i]*q[i]-3*dx[i]-mx[i+1]*q[i])/(q[i]*q[i])
57           by[i]=(3*y[i+1]-2*cy[i]*q[i]-3*dy[i]-my[i+1]*q[i])/(q[i]*q[i])
58           ax[i]=(mx[i+1]-2*bx[i]*q[i]-cx[i])/(3*q[i]*q[i])
59           ay[i]=(my[i+1]-2*by[i]*q[i]-cy[i])/(3*q[i]*q[i])

61 #————————————绘制样条曲线
62      xplast=x[0]
63      yplast=y[0]
64      for i in range(0,nop-1):
65           for qq in np.arange(0,q[i],4):
66                xp=ax[i]*qq*qq*qq+bx[i]*qq*qq+cx[i]*qq+dx[i]
67                yp=ay[i]*qq*qq*qq+by[i]*qq*qq+cy[i]*qq+dy[i]
68                plt.plot([xplast,xp],[yplast,yp],linewidth=1,color=clr,
linestyle=ls)
69                xplast=xp
70                yplast=yp

72 #—————————————————控制
73 x=[20,40,60,80,100,120]
74 y=[80,35,70,30,60,40]
75 clr='b'
76 ls='–'
77 spline(x,y,clr,ls)

79 x=[20,40,60,80,100,120]
80 y=[30,45,18,65,50,80]
81 clr='g'
82 ls='-'
83 spline(x,y,clr,ls)

85 plt.show()
```

清单 8-8 程序 `SPLINE2D`

## 总结

本章涵盖了一系列数据绘图技术：绘制简单点和函数、在同一张图上绘制多个函数、为多函数图标注坐标轴、对数据集进行线性回归拟合直线、对数据集进行用户自定义函数拟合，以及绘制通过每个数据点的平滑曲线（样条曲线）。虽然 Python 社区中有许多数据绘图例程（你可以通过互联网搜索找到），但这里的方法更侧重于动手实践。通过理解如何自行实现，再加上一点创造力，你可以制作出满足自身需求的定制化图表。在第 9 章中，你将把这里所学的内容扩展到三维空间。