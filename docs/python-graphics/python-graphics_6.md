# 9. 三维数据绘图

将第 8 章中开发的用于生成二维样条曲线的技术外推到三维空间是很容易的：你只需要在程序中添加几行代码。这些代码行是清单 9-1（程序 SPLINE3D）中加粗高亮显示的行，特别是函数 `plotspline()` 中从第 89 行到第 161 行的部分。它们以与 x 和 y 坐标基本相同的语法引入了 z 坐标。

清单 9-1 的控制流程从第 175 行开始。第一组数据点由第 175-177 行的列表 x、y 和 z 定义。这些列表已被 `#` 符号注释掉，但保留在原位，以便你使用。它们生成图 9-1。第 179-181 行中的活动列表生成图 9-2 至 9-4。第 183 行的 `nop` 是数据点的数量。它等于 `len(x)`，当然也等于 `len(y)` 和 `len(z)`。第 85 行的列表 g 保存了旋转函数 `rotx()`、`roty()` 和 `rotz()` 返回的值。旋转中心 xc、yc 和 zc 的坐标在第 187-189 行定义。

第 191-193 行的旋转角度 Rxd、Ryd 和 Rzd 需要一些解释。参考图 9-5，右侧的坐标系定义了数据点和样条曲线在其旋转 (Rxd,Ryd,Rzd) 和平移 (xc,yc,zc) 后的方向。左侧的坐标系显示了全局坐标系，这是在指定旋转时应使用的坐标系。x 和 y 方向由第 9 行的 `plt.axis()` 函数定义。由于这是一个右手坐标系，+z 方向指向屏幕*外*。例如，绕 z 方向的正旋转 Rzd 将使右侧的图形沿*逆时针*方向旋转。

网格线主要作为定位 xc、yc、zc 的辅助工具显示在图上。当坐标轴（如图 9-4 中的 x 轴和 z 轴）位于绘图平面内时，它们可以用作数据点和样条曲线坐标值的度量。然而，当图形旋转时（如图 9-3 所示），它们不能提供真实的度量，但可以作为定位中心 xc、yc、zc 的辅助工具。

第 200-210 行通过调用从第 33 行到第 43 行的函数 `plotaxis()` 来绘制定义数据点和样条曲线的坐标轴。每个坐标轴长度为 30 个单位。第 43 行的列表 g 保存了每个坐标轴端点的坐标。第 202 行绘制 x 轴；y 轴和 z 轴类似。

在没有旋转的情况下（即 Rxd=Ryd=Rzd=0），坐标轴将如图 9-5 左侧所示。在绘制数据时，我们通常认为 z 是 x 和 y 的函数（即 z=z(x,y)），并且我们更希望 z 轴指向上方。为了实现这一点，我们必须旋转坐标系，使 z 轴指向上方。例如，在图 9-4 中，Rx=-90, Ry=0, Rz=0。这些值显示在图的右上角。这将原本在未旋转状态下指向屏幕外的 +z 轴，绕 x 轴逆时针旋转，使其现在指向上方。+y 现在指向屏幕内部。这是一个良好的起始方向。围绕此方向进行后续旋转可以获得三维视图。但请记住，此程序已固定为按 Rx、Ry、Rz 的顺序进行旋转。例如，在从第 46 行开始的函数 `plotdata()` 中，第 51 行执行 Rx 旋转。接下来是第 55 行的 Ry 旋转，然后是第 59 行的 Rz 旋转。



数据点在第 213 行绘制，该行调用了函数 `plotdata()`。这个函数很直接。每个数据点依次在第 51、55 和 59 行绕 Rx、Ry 和 Rz 轴旋转。每个点在第 66 行被绘制为绿色的散点。第 64 行将第一个点绘制为红色。第 68-86 行从每个点向下绘制灰色线条到 x,y 平面。每条线的顶端具有与数据点 g[0]、g[1] 相同的全局绘图坐标。z 坐标 g[3] 在绘图时不需要。每条线底端的局部坐标与数据点具有相同的局部 x、y 坐标，但现在局部 z 坐标如第 72 行所指定为零。你需要这些局部坐标来旋转每条线的底端点。第 73、77 和 81 行执行旋转操作。第 83 行将第一个点绘制为红色；第 86 行将其余点绘制为黑色，线条绘制为灰色。

接下来，样条曲线在第 217 行绘制，该行调用了函数 `plotspline()`。颜色在第 216 行设置。此函数与前一章中使用的样条曲线绘制算法相同，唯一的区别是在程序清单中以粗体添加了 z 轴线条。

接下来，通过在第 221 行调用函数 `plotbottomspline()`，用样条曲线连接垂直线的底端。颜色在第 220 行设置。`plotbottomspline()` 为每个点的 x、y 和 z 坐标创建列表：xbottom[ ]、ybottom[ ] 和 zbottom[ ]。每个列表中的项初始设置为零。在第 168-171 行，它们被赋值为数据点的 x 和 y 坐标。由于 z 坐标位于 x,y 平面内，因此在第 171 行将其设置为零。这些都是局部坐标。第 172 行调用函数 `plotspline()`，该函数曾用于绘制主样条曲线，其参数是底端点的局部坐标。和之前一样，`plotspline()` 将执行旋转并绘制样条曲线。程序的其余部分在图表上打印数据和标签。

```
1   """
2   SPLINE3D
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np
7   from math import sqrt, radians, sin, cos

9   plt.axis([0,150,0,100])
10  plt.axis('on')
11  plt.grid(True)

#=================================================旋转变换
14  def rotx(xp,yp,zp,Rx):
15      g[0]=xp+xc
16      g[1]=yp*cos(Rx)-zp*sin(Rx)+yc
17      g[2]=yp*sin(Rx)+zp*cos(Rx)+zc
18      return[g]

20  def roty(xp,yp,zp,Ry):
21      g[0]=xp*cos(Ry)+zp*sin(Ry)+xc
22      g[1]=yp+yc
23      g[2]=-xp*sin(Ry)+zp*cos(Ry)+zc
24      return[g]

26  def rotz(xp,yp,zp,Rz):
27      g[0]=xp*cos(Rz)-yp*sin(Rz)+xc
28      g[1]=xp*sin(Rz)+yp*cos(Rz)+yc
29      g[2]=zp+zc
30      return[g]

32  #==========================================================绘制坐标轴
33  def plotaxis(xp,yp,zp,Rx,Ry,Rz):
34      rotx(xp,yp,zp,Rx) #—Rx 旋转
35      xp=g[0]-xc
36      yp=g[1]-yc
37      zp=g[2]-zc
38      roty(xp,yp,zp,Ry) #—Ry 旋转
39      xp=g[0]-xc
40      yp=g[1]-yc
41      zp=g[2]-zc
42      rotz(xp,yp,zp,Rz) #—Rz 旋转
43      return[g]

45  #===============================================绘制数据点
46  def plotdata(x,y,z,Rx,Ry,Rz):
47      for i in range(0,nop):
48          xp=x[i]
49          yp=y[i]
50          zp=z[i]
51          rotx(xp,yp,zp,Rx)
52          xp=g[0]-xc
53          yp=g[1]-yc
54          zp=g[2]-zc
55          roty(xp,yp,zp,Ry)
56          xp=g[0]-xc
57          yp=g[1]-yc
58          zp=g[2]-zc
59          rotz(xp,yp,zp,Rz)
60          xp=g[0]-xc
61          yp=g[1]-yc
62          zp=g[2]-zc
63          if i==0: #———绘制第一个点为红色
64              plt.scatter(g[0],g[1],s=25,color='r')
65          else:
66              plt.scatter(g[0],g[1],s=25,color='g')
67          #———————从数据点向 x,y 平面绘制垂直线
68          xt=g[0] #-全局线条顶端坐标=旋转后的数据点坐标
69          yt=g[1]
70          xp=x[i] #—旋转前线条底端坐标（zp=0）
71          yp=y[i]
72          zp=0
73          rotx(xp,yp,zp,Rx) #———旋转底端坐标
74          xp=g[0]-xc
75          yp=g[1]-yc
76          zp=g[2]-zc
77          roty(xp,yp,zp,Ry)
78          xp=g[0]-xc
79          yp=g[1]-yc
80          zp=g[2]-zc
81          rotz(xp,yp,zp,Rz)
82          if i==0: #———————绘制第一个底端点为红色
83              plt.scatter(g[0],g[1],s=25,color='r')
84          else:
85              plt.scatter(g[0],g[1],s=25,color='k')
86          plt.plot([xt,g[0]],[yt,g[1]],color='grey') #———绘制线条

88  #====================================================绘制样条曲线
89  def plotspline(x,y,z,Rx,Ry,Rz,clr):
90      q=[0]*nop
91      mx=[0]*nop
92      my=[0]*nop
93      mz=[0]*nop
94      cx=[0]*nop
95      cy=[0]*nop
96      cz=[0]*nop
97      dx=[0]*nop
98      dy=[0]*nop
99      dz=[0]*nop
100     bx=[0]*nop
101     by=[0]*nop
102     bz=[0]*nop
103     ax=[0]*nop
104     ay=[0]*nop
105     az=[0]*nop

107     for i in range(1,nop): #———弦长 q(i)
108         a=x[i]-x[i-1]
109         b=y[i]-y[i-1]
110         c=z[i]-z[i-1]
111         q[i-1]=sqrt(a*a+b*b+c*c) #———nop=6 得到 q[5]

113     mx[0]=(x[1]-x[0])/q[0] #———mx[0]
114     my[0]=(y[1]-y[0])/q[0] #———my[0]
115     mz[0]=(z[1]-z[0])/q[0] #———mx[0]

117     for i in range(1,nop-1): #———平均 m[i]
118         mx[i]=((x[i]-x[i-1])/q[i-1]+(x[i+1]-x[i])/q[i])*.5
119         my[i]=((y[i]-y[i-1])/q[i-1]+(y[i+1]-y[i])/q[i])*.5
120         mz[i]=((z[i]-z[i-1])/q[i-1]+(z[i+1]-z[i])/q[i])*.5

122     mx[nop-1]=(x[nop-1]-x[nop-2])/q[nop-2] #—mx[nop-1]
123     my[nop-1]=(y[nop-1]-y[nop-2])/q[nop-2] #—my[nop-1]
124     mz[nop-1]=(z[nop-1]-z[nop-2])/q[nop-2] #—mz[nop-1]

126     #————————————计算系数
127     for i in range(0,nop-1):
128         dx[i]=x[i]
129         dy[i]=y[i]
130         dz[i]=z[i]
131         cx[i]=mx[i]
132         cy[i]=my[i]
133         cz[i]=mz[i]
134         bx[i]=(3*x[i+1]-2*cx[i]*q[i]-3*dx[i]-mx[i+1]*q[i])/(q[i]*q[i])
135         by[i]=(3*y[i+1]-2*cy[i]*q[i]-3*dy[i]-my[i+1]*q[i])/(q[i]*q[i])
136         bz[i]=(3*z[i+1]-2*cz[i]*q[i]-3*dz[i]-mz[i+1]*q[i])/(q[i]*q[i])
137         ax[i]=(mx[i+1]-2*bx[i]*q[i]-cx[i])/(3*q[i]*q[i])
138         ay[i]=(my[i+1]-2*by[i]*q[i]-cy[i])/(3*q[i]*q[i])
139         az[i]=(mz[i+1]-2*bz[i]*q[i]-cz[i])/(3*q[i]*q[i])



141     #————————————绘制数据点之间的样条曲线
142     for i in range(0,nop-1):
143         for qq in np.arange(0,q[i],2):
144             xp=ax[i]*qq*qq*qq+bx[i]*qq*qq+cx[i]*qq+dx[i]
145             yp=ay[i]*qq*qq*qq+by[i]*qq*qq+cy[i]*qq+dy[i]
146             zp=az[i]*qq*qq*qq+bz[i]*qq*qq+cz[i]*qq+dz[i]
147             rotx(xp,yp,zp,Rx) #———Rx 旋转
148             xp=g[0]-xc
149             yp=g[1]-yc
150             zp=g[2]-zc
151             roty(xp,yp,zp,Ry) #———Ry 旋转
152             xp=g[0]-xc
153             yp=g[1]-yc
154             zp=g[2]-zc
155             rotz(xp,yp,zp,Rz) #———Rz 旋转
156             if qq==0: #—绘制第一个点为红色
157                 xplast=g[0]
158                 yplast=g[1]
159             plt.plot([xplast,g[0]],[yplast,g[1]],linewidth=.7,color=clr)
160             xplast=g[0]
161             yplast=g[1]

163 #=============================================绘制底部样条曲线
164 def plotbottomspline(x,y,z,Rx,Ry,Rz,clr):
165     xbottom=[0]*nop
166     ybottom=[0]*nop
167     zbottom=[0]*nop
168     for i in range(0,nop):
169         xbottom[i]=x[i]
170         ybottom[i]=y[i]
171         zbottom[i]=0
172     plotspline(xbottom,ybottom,zbottom,Rx,Ry,Rz, clr)

174 #=================================================控制
175 #x=[20,40,60,80] #—局部坐标-图(3D 样条曲线 1)
176 #y=[30,30,30,30]
177 #z=[15,33,28,17]

179 x=[10,30,65,60,80,95,130,140 #–局部坐标-图(3D 样条曲线 2,3 和 4)
180 y=[20,35,50,32,60,50,65,60]
181 z=[42,30,22,28,45,55,55,55]

183 nop=len(x) #—数据点数量

185 g=[0]*3 #—由 rotx, roty 和 rotz 返回的全局绘图坐标

187 xc=80 #—X,Y,Z 坐标系的原点
188 yc=20
189 zc=10

191 Rxd=-100 #—X,Y,Z 系统的旋转角度（度）
192 Ryd=-135
193 Rzd=8

195 Rx=radians(Rxd) #———X,Y,Z 系统的旋转角度（弧度）
196 Ry=radians(Ryd)
197 Rz=radians(Rzd)

199 #———————————————————绘制 X,Y,Z 轴
200 plotaxis(30,0,0,Rx,Ry,Rz) #—绘制 X 轴
201 plt.plot([xc,g[0]],[yc,g[1]],linewidth=2,color='k')
202 plt.text(g[0]-5,g[1]-1,'X')

204 plotaxis(0,30,0,Rx,Ry,Rz) #—绘制 Y 轴
205 plt.plot([xc,g[0]],[yc,g[1]],linewidth=2,color='k')
206 plt.text(g[0],g[1]-5,'Y')

208 plotaxis(0,0,30,Rx,Ry,Rz) #—绘制 Z 轴
209 plt.plot([xc,g[0]],[yc,g[1]],linewidth=2,color='k')
210 plt.text(g[0]-2,g[1]+3,'Z')

212 #———————————————————绘制数据
213 plotdata(x,y,z,Rx,Ry,Rz)

215 #———————————————————绘制样条曲线
216 clr='g' #—————————–样条曲线颜色
217 plotspline(x,y,z,Rx,Ry,Rz,clr)

219 #———————————————————绘制底部样条曲线
220 clr='b' #——————————底部样条曲线颜色
221 plotbottomspline(x,y,z,Rx,Ry,Rz,clr)

223 #————————————————————标签
224 plt.text(120,90,'Rx=')
225 Rxd='%7.1f'%(Rxd)
226 plt.text(132,90,Rxd)

228 plt.text(120,85,'Ry=')
229 Ryd='%7.1f'%(Ryd)
230 plt.text(132,85,Ryd)

232 plt.text(120,80,'Rz=')
233 Rzd='%7.1f'%(Rzd)
234 plt.text(132,80,Rzd)

236 plt.text(90,90,'xc=')
237 xc='%7.1f'%(xc)
238 plt.text(100,90,xc)

240 plt.text(90,85,'yc=')
241 yc='%7.1f'%(yc)
242 plt.text(100,85,yc)

244 plt.text(90,80,'zc=')
245 zc='%7.1f'%(zc)
246 plt.text(100,80,zc)

248 plt.text(4,90,'x')
249 plt.text(7,90,x)
250 plt.text(4,85,'y')
251 plt.text(7,85,y)
252 plt.text(4,80,'z')
253 plt.text(7,80,z)

255 plt.title('3D 样条曲线 4')

257 plt.show()
清单 9-1
程序 SPLINE3D
```

![](img/456962_2_En_9_Fig5_HTML.jpg)

一个图表显示了一条三维样条曲线，两侧各有 8 条垂直线连接两条波动的曲线。右上角的值为 x c = 120, y c = 20, z c = 10, R x = -100, R y = -130, R z = 8。

图 9-5

清单 9-1 使用的旋转模型

![](img/456962_2_En_9_Fig4_HTML.jpg)

一个图表显示了一条三维样条曲线，包含一条水平线和 8 条垂直线连接顶部的一条波动曲线。右上角的值为 x c = 5, y c = 5, z c = 10, R x = -90, R y = 0, R z = 0。

图 9-4

由清单 9-1 生成的样条曲线

![](img/456962_2_En_9_Fig3_HTML.jpg)

一个图表显示了一条三维样条曲线，两侧各有 8 条垂直线连接两条波动的曲线。右上角的值为 x c = 90, y c = 37, z c = 10, R x = -110, R y = -135, R z = 14。

图 9-3

由清单 9-1 生成的样条曲线

![](img/456962_2_En_9_Fig2_HTML.jpg)

一个图表显示了一条三维样条曲线，两侧各有 8 条垂直线连接两条波动的曲线。右上角的值为 x c = 140, y c = 34, z c = 10, R x = -110, R y = 190, R z = 3。

图 9-2

由清单 9-1 生成的样条曲线

![](img/456962_2_En_9_Fig1_HTML.jpg)

一个图表显示了一条三维样条曲线，包含一条水平线、4 条垂直线，顶部有一个倒置的抛物线。右上角的值为 x c = 110, y c = 34, z c = 10, R x = -110, R y = 190, R z = 3。

图 9-1

由清单 9-1 生成的样条曲线



## 3D 曲面

在上一节中，你了解了如何在三维空间中用样条连接数据点。在本节中，你将使用这些技术来创建一个三维曲面。图 9-6 展示了一个曲面 z=z(x,y)。它由 x,y,z 空间中的 16 个数据点定义。为了呈现曲面的外观，这些点通过样条相互连接。绿色样条连接 y 方向上的点，蓝色样条连接 x 方向上的点。既然你已经知道如何在三维空间中创建样条，问题就变成了如何以正确的顺序排列数据点。

清单 9-2 与清单 9-1 类似，但为了简化，删除了该程序的一些功能：你不再从数据点向 x,y 平面绘制垂直线，也不再绘制样条在 x,y 平面上的投影。

清单 9-2 的核心包含在从第 140 行开始的“控制”部分。图 9-6 中显示的 16 个数据点由第 168-182 行的列表定义。第 168-170 行列表中的第一组点定义了第一条 y 方向样条（绿色）中显示的数据点。该样条位于 x=0 的 y,z 平面内。`x1[ ]`、`y1[ ]`、`z1[ ]` 指向该样条内的四个点；`x2[ ]`、`y2[ ]`、`z2[ ]` 指向第二条样条内的点，依此类推。第一条样条的第一个点位于 (0,0,0)。这些坐标在第 168-170 行中指定为 `x1[0]`、`y1[0]`、`z1[0]`。第一条样条中的第二个点位于 (0,10,43)。这些坐标指定为 `x1[1]`、`y1[1]`、`z1[1]`。类似地，`x1[2]`、`y1[2]`、`z1[2]` 和 `x1[3]`、`y1[3]`、`z1[3]` 指向第一条 y 方向样条中的第三个和第四个点。第 187-190 行通过调用函数 `plotdata()`，以这些列表为参数绘制数据点。第 194-197 行调用函数 `plotspline()`，同样以这些列表为参数，绘制第一条 y 方向样条。第 172-174 行以及第 188 和 195 行绘制了 x=20 处的数据点和第二条绿色样条，对于 x=40 和 x=60 处的剩余两条样条也是如此。要绘制 x 方向样条，你需要执行相同的操作，只是必须首先重新定义坐标列表。这发生在第 200-214 行。蓝色样条在第 218-221 行绘制。

当然，每个坐标列表可以包含超过四个项目。第 170-184 行列表中定义的数据点都位于一个网格中。但它们并非必须如此。

虽然可行，但这里用于排列数据以进行绘图的方法非常繁琐，并且需要大量编码。此处这样做是为了说明所使用的过程。通过使用数组可以大大缩短代码量，你将在下一节中使用数组。

![](img/456962_2_En_9_Fig6_HTML.jpg)

一个图表显示了三维平面中的一个曲面，有 16 个点，编号从 0 到 15。右上角的值为 R x = 负 100，R y = 负 135，R z = 8。

图 9-6

由清单 9-2 生成的曲面

```
1   """
2   SURFACE3D
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np
7   from math import sqrt, radians, sin, cos

9   plt.axis([0,150,0,100])
10  plt.axis('on')
11  plt.grid(True)

#===================================================rotation transformations
14  def rotx(xp,yp,zp,Rx):
15      g[0]=xp+xc
16      g[1]=yp*cos(Rx)-zp*sin(Rx)+yc
17      g[2]=yp*sin(Rx)+zp*cos(Rx)+zc
18      return[g]

20  def roty(xp,yp,zp,Ry):
21      g[0]=xp*cos(Ry)+zp*sin(Ry)+xc
22      g[1]=yp+yc
23      g[2]=-xp*sin(Ry)+zp*cos(Ry)+zc
24      return[g]

26  def rotz(xp,yp,zp,Rz):
27      g[0]=xp*cos(Rz)-yp*sin(Rz)+xc
28      g[1]=xp*sin(Rz)+yp*cos(Rz)+yc
29      g[2]=zp+zc
30      return[g]

32  #============================================================plot axis
33  def plotaxis(xp,yp,zp,Rx,Ry,Rz):
34      rotx(xp,yp,zp,Rx) #———Rx rotation
35      xp=g[0]-xc
36      yp=g[1]-yc
37      zp=g[2]-zc
38      roty(xp,yp,zp,Ry) #———Ry rotation
39      xp=g[0]-xc
40      yp=g[1]-yc
41      zp=g[2]-zc
42      rotz(xp,yp,zp,Rz) #———Rz rotation
43      return[g]

45  #======================================================plot data
46  def plotdata(x,y,z,Rx,Ry,Rz):
47      for i in range(0,nop):
48          xp=x[i]
49          yp=y[i]
50          zp=z[i]
51          rotx(xp,yp,zp,Rx)
52          xp=g[0]-xc
53          yp=g[1]-yc
54          zp=g[2]-zc
55          roty(xp,yp,zp,Ry)
56          xp=g[0]-xc
57          yp=g[1]-yc
58          zp=g[2]-zc
59          rotz(xp,yp,zp,Rz)
60          xp=g[0]-xc
61          yp=g[1]-yc
62          zp=g[2]-zc
63          plt.scatter(g[0],g[1],s=25,color='g')

65  #========================================================plotspline( )
66  def plotspline(x,y,z,Rx,Ry,Rz,clr):
67      q=[0]*nop
68      mx=[0]*nop
69      my=[0]*nop
70      mz=[0]*nop
71      cx=[0]*nop
72      cy=[0]*nop
73      cz=[0]*nop
74      dx=[0]*nop
75      dy=[0]*nop
76      dz=[0]*nop
77      bx=[0]*nop
78      by=[0]*nop
79      bz=[0]*nop
80      ax=[0]*nop
81      ay=[0]*nop
82      az=[0]*nop

84      for i in range(1,nop): #—chords q(i)
85          a=x[i]-x[i-1]
86          b=y[i]-y[i-1]
87          c=z[i]-z[i-1]
88          q[i-1]=sqrt(a*a+b*b+c*c) #—nop=6 gives q[5]

90      mx[0]=(x[1]-x[0])/q[0] #—mx[0]
91      my[0]=(y[1]-y[0])/q[0] #—my[0]
92      mz[0]=(z[1]-z[0])/q[0] #—mx[0]

94      for i in range(1,nop-1): #—average m[i]
95          mx[i]=((x[i]-x[i-1])/q[i-1]+(x[i+1]-x[i])/q[i])*.5
96          my[i]=((y[i]-y[i-1])/q[i-1]+(y[i+1]-y[i])/q[i])*.5
97          mz[i]=((z[i]-z[i-1])/q[i-1]+(z[i+1]-z[i])/q[i])*.5

99      mx[nop-1]=(x[nop-1]-x[nop-2])/q[nop-2] #—mx[nop-1]
100     my[nop-1]=(y[nop-1]-y[nop-2])/q[nop-2] #—my[nop-1]
101     mz[nop-1]=(z[nop-1]-z[nop-2])/q[nop-2] #—mz[nop-1]

103     #————————————calculate coefficients
104     for i in range(0,nop-1):
105         dx[i]=x[i]
106         dy[i]=y[i]
107         dz[i]=z[i]
108         cx[i]=mx[i]
109         cy[i]=my[i]
110         cz[i]=mz[i]
111         bx[i]=(3*x[i+1]-2*cx[i]*q[i]-3*dx[i]-mx[i+1]*q[i])/(q[i]*q[i])
112         by[i]=(3*y[i+1]-2*cy[i]*q[i]-3*dy[i]-my[i+1]*q[i])/(q[i]*q[i])
113         bz[i]=(3*z[i+1]-2*cz[i]*q[i]-3*dz[i]-mz[i+1]*q[i])/(q[i]*q[i])
114         ax[i]=(mx[i+1]-2*bx[i]*q[i]-cx[i])/(3*q[i]*q[i])
115         ay[i]=(my[i+1]-2*by[i]*q[i]-cy[i])/(3*q[i]*q[i])
116         az[i]=(mz[i+1]-2*bz[i]*q[i]-cz[i])/(3*q[i]*q[i])

118     #——————————————plot splines between data points
119     for i in range(0,nop-1):
120         for qq in np.arange(0,q[i],2):
121             xp=ax[i]*qq*qq*qq+bx[i]*qq*qq+cx[i]*qq+dx[i]
122             yp=ay[i]*qq*qq*qq+by[i]*qq*qq+cy[i]*qq+dy[i]
123             zp=az[i]*qq*qq*qq+bz[i]*qq*qq+cz[i]*qq+dz[i]
124             xp=g[0]-xc
125             yp=g[1]-yc
126             zp=g[2]-zc
127             roty(xp,yp,zp,Ry) #—Ry rotation
128             xp=g[0]-xc
129             yp=g[1]-yc
130             zp=g[2]-zc
131             rotz(xp,yp,zp,Rz) #—Rz rotation
132             if qq==0:
133                 xplast=g[0]
134                 yplast=g[1]
135             plt.plot([xplast,g[0]],[yplast,g[1]],linewidth=.7,color=clr)
136             xplast=g[0]
137             yplast=g[1]

139 #==================================================control
140 g=[0]*3 #—global plotting coords returned by rotx, roty and rotz

142 xc=80 #—origin of X,Y,Z coordinate system
143 yc=20
144 zc=10

146 Rxd=-100 #–rotations of X,Y,Z system degrees
147 Ryd=-135
148 Rzd=8

150 Rx=radians(Rxd) #—rotations of X,Y,Z system radians
151 Ry=radians(Ryd)
152 Rz=radians(Rzd)

154 #—————————————————————plot X,Y,Z axes
155 plotaxis(60,0,0,Rx,Ry,Rz) #—plot X axis
156 plt.plot([xc,g[0]],[yc,g[1]],linewidth=2,color='k')
157 plt.text(g[0]-5,g[1]-1,'X')



159 plotaxis(0,60,0,Rx,Ry,Rz) #—绘制 Y 轴
160 plt.plot([xc,g[0]],[yc,g[1]],linewidth=2,color='k')
161 plt.text(g[0],g[1]-5,'Y')

163 plotaxis(0,0,60,Rx,Ry,Rz) #—绘制 Z 轴
164 plt.plot([xc,g[0]],[yc,g[1]],linewidth=2,color='k')
165 plt.text(g[0]-2,g[1]+3,'Z')

167 #————————-定义 4 组不同 X 值下的数据点
168 x1=[0,0,0,0] #———局部坐标
169 y1=[0,10,20,30]
170 z1=[50,43,30,14]

172 x2=[20,20,20,20]
173 y2=y1
174 z2=[25,23,19,12]

176 x3=[40,40,40,40]
177 y3=y1
178 z3=[14,15,13,9]

180 x4=[60,60,60,60]
181 y4=y1
182 z4=[7,10,10,9]

184 nop=len(x1) #———数据点数量

186 #—————————————————————绘制数据点
187 plotdata(x1,y1,z1,Rx,Ry,Rz)
188 plotdata(x2,y2,z2,Rx,Ry,Rz)
189 plotdata(x3,y3,z3,Rx,Ry,Rz)
190 plotdata(x4,y4,z4,Rx,Ry,Rz)

192 #——————————————————绘制 Y 方向样条曲线
193 clr='g' #——————————样条曲线颜色
194 plotspline(x1,y1,z1,Rx,Ry,Rz,clr)
195 plotspline(x2,y2,z2,Rx,Ry,Rz,clr)
196 plotspline(x3,y3,z3,Rx,Ry,Rz,clr)
197 plotspline(x4,y4,z4,Rx,Ry,Rz,clr)

199 #——————————重新定义不同 y 值下的数据点
200 xx1=[0,20,40,60]
201 yy1=[y1[3],y2[3],y3[3],y4[3]]
202 zz1=[z1[3],z2[3],z3[3],z4[3]]

204 xx2=xx1
205 yy2=[y1[2],y2[2],y3[2],y4[2]]
206 zz2=[z1[2],z2[2],z3[2],z4[2]]

208 xx3=xx1
209 yy3=[y1[1],y2[1],y3[1],y4[1]]
210 zz3=[z1[1],z2[1],z3[1],z4[1]]

212 xx4=xx1
213 yy4=[y1[0],y2[0],y3[0],y4[0]]
214 zz4=[z1[0],z2[0],z3[0],z4[0]]

216 #——————————————————绘制 X 方向样条曲线
217 clr='b' #——————————样条曲线颜色
218 plotspline(xx1,yy1,zz1,Rx,Ry,Rz,clr)
219 plotspline(xx2,yy2,zz2,Rx,Ry,Rz,clr)
220 plotspline(xx3,yy3,zz3,Rx,Ry,Rz,clr)
221 plotspline(xx4,yy4,zz4,Rx,Ry,Rz,clr)

223 #————————————————————————标签
224 plt.text(120,90,'Rx=')
225 Rxd='%7.1f'%(Rxd)
226 plt.text(130,90,Rxd)

228 plt.text(120,85,'Ry=')
229 Ryd='%7.1f'%(Ryd)
230 plt.text(130,85,Ryd)

232 plt.text(120,80,'Rz=')
233 Rzd='%7.1f'%(Rzd)
234 plt.text(130,80,Rzd)

236 plt.title('3D 曲面')

238 plt.show()
清单 9-2
程序 SURFACE3D

## 3D 曲面着色

在上一节中，你通过样条曲线连接数据点构建了一个曲面。当时没有使用数组，而是依赖一套繁琐的编号系统。虽然这保持了过程的开放性和易理解性，但也导致了过多的代码行。在本节中，你将使用相同的数据集，但有两个不同之处：首先，你将用直线连接数据点；其次，你将使用数组来组织绘图。当你看到使用数组是多么简单和优雅时，你可能会质疑哪种方法在编码和可读性上更简单。

使用与上一节相同的三维数据集，定义数据的数组为：![](img/456962_2_En_9_Figa_HTML.gif) 数组的数学表示。A = n p 点数组，包含 (0, 0, 50), (0, 10, 43), (0, 20, 30), (0, 30, 14), (20, 0, 25), (20, 10, 23), (20, 20, 19), (20, 30, 12), (40, 0, 14), (40, 10, 15), (40, 20, 13), (40, 30, 9), (60, 0, 7), (60, 10, 10), (60, 20, 10), 和 (60, 30, 9)。          (9-1)

清单 9-3 使用该数组生成了图 9-7。用于将 A 与曲面点关联起来的编号方案如图 9-8 所示。

![](img/456962_2_En_9_Fig8_HTML.jpg)

一个图表显示了一个三维平面中的曲面，其中有 10 个数据点，编号为 0、1、2、3、4、7、8、11、12 和 15。数组标记为 A[0]、A[1]、A[2]和 A[3]。右上角的值为 R x = -100，R y = -135，R z = 8。

图 9-8

清单 9-3 中使用的数据点编号方案

![](img/456962_2_En_9_Fig7_HTML.jpg)

一个图表显示了一个三维平面中的三维着色曲面，坐标轴为 X、Y 和 Z。右侧的值为 R x = -100，R y = -135，R z = 8，I x = 0，I y = -0.7，I z = 0，I A = 0.01，I B = 1，I C = 2.8。

图 9-7

由清单 9-3 生成的着色 3D 曲面

A 中的每个元素都是一个列表。共有 16 个列表：A[0]到 A[15]。列表 i 通过 A[i]引用，其中 i=0→15。例如，A[3]=[0,30,14]。每个列表 i 定义了数据点 i 的 x、y、z 坐标。即

![$$ A\left[i,1\right]=x(i) $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equ2.png)

(9-2)

![$$ A\left[i,2\right]=y(i) $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equ3.png)

(9-3)

![$$ A\left[i,3\right]=z(i) $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equ4.png)

(9-4)

例如，第一个点，点 0，其坐标为

![$$ A\left[0,1\right]=x(0)=0 $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equ5.png)

(9-5)

![$$ A\left[0,2\right]=y(0)=0 $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equ6.png)

(9-6)

![$$ A\left[0,3\right]=z(0)=50 $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equ7.png)

(9-7)

这种方法取代了上一节中使用的列表编号系统。

参考图 9-8，要获取第四个数据点（编号为 3）的 z 坐标，你通过令 i=3, j=2 来访问数组 A 的*第四个*列表中的第三个元素。与列表一样，数组内元素的编号从 0 开始，因此第四个数据点的坐标包含在列表 i=3 中。z 分量是该列表中的第三个元素，即 j=2。因此，第四个数据点的 z 坐标为 A[3,2]，所以

```
print(A[3,2])

```



图 9-8 中的编号方案从点 0 开始，该点位于曲面在 x=0、y=0、z=50 处的上角，并沿 y 方向延伸，共包含 4 个数据点。随后，它前进到新的 x 值，再取另一组 4 个 y 方向点。这样总共得到 16 个数据点。也可以采用其他编号方案。例如，你可以从同一点开始，但先沿 x 方向而非 y 方向推进。或者，你也可以从曲面的另一个角开始。正如你将看到的，无论选择哪种编号方案，它都会对该数据的后续操作产生影响。

该曲面由四边形组成，这些四边形被称为*面片*。你将对这些面片进行着色。每个面片由四个数据点定义。由于这些点位于三维空间中，面片通常不会是平坦的。此外，由于边长可以任意，面片也不一定是矩形。前面章节中使用的基本着色技术（即通过绘制线条穿过面片来为其着色）仍将沿用，但必须对该技术进行修改。

图 9-9 展示了该模型。这是一个通用的斜角面片，由编号为 0→3 的四个角定义。q03 和 q12 分别是边 0→3 和边 1→2 的长度。如前所述，这些边是三维的，并且不一定平行。按照前面关于着色的章节的做法，你通过绘制穿过四边形的线条来填充面片的颜色。图中所示的蓝色线条即为示例。如图 9-10 和图 9-11 所示，你在此处开发的算法将适用于任何四边形。

要绘制这些线条，你只需确定每条线在边 0,3 上的起始位置 S 和在边 1,2 上的结束位置 E。由于这些边的长度可能不同，点 S 沿边 0,3 到点 0 的距离 q，与点 E 沿边 1,2 到点 1 的距离并不相同。线条的起点 S 从面片的顶部（角 0）开始，此时 q=0，然后向下延伸至底部，此时 q=q03。要得到 E 沿边 1,2 向下的对应位置，你需要将距离 q 按比例 q12/q03 进行缩放。然后在 S 和 E 之间绘制一条线。图 9-9 中所示的蓝色线条分别位于面片两侧向下 70%、80%和 90%的位置。

图 9-9 中所示的单位向量![$$ \hat{\mathbf{n}} $$](img/456962_2_En_9_Chapter_TeX_IEq1.png)在绘制线条时并非必需，但在确定着色强度时会用到。这通过将![$$ \hat{\mathbf{n}} $$](img/456962_2_En_9_Chapter_TeX_IEq2.png)与光源单位向量![$$ \hat{\mathbf{l}} $$](img/456962_2_En_9_Chapter_TeX_IEq3.png)进行点积运算来完成，与之前的方法相同。

在代码清单 9-3 中，图 9-9 中通用面片的角编号 0→3，被替换为曲面阵列 A 中每个面片对应的编号。该阵列在控制部分的第 164-167 行定义。第 169 行给出了 A 中的数据点数量，该数量等于列表的数量，每个列表定义了一个点的位置。在此例中，nop=16。数据点在第 172-194 行绘制。这个简单的例程展示了使用阵列的一个好处，它替代了先前程序中使用的数据绘制函数。第 178-185 行使用第 177 行指定的颜色`clr`的线条连接四个 y 方向点。函数`plotline()`负责绘制线条。第 188-194 行在 x 方向执行相同操作。

![](img/456962_2_En_9_Fig9_HTML.jpg)

一个四边形，带有 3 条水平线和 2 条垂直线，标记为 q 和 q 星号（q12 除以 q3）。角从 0 到 3 编号。0 处的向量为 u hat、n hat 和 v hat。1 处的向量为 w hat。

图 9-9

代码清单 9-3 中使用的面片模型

面片在第 197-205 行通过调用函数`shade()`进行着色，该函数从第 65 行开始。参数被安排为与图 9-9 中所示的通用面片角相对应。第 197-199 行对 y 方向的第一行面片进行着色。第一个面片的左上角位于 A[0,0]，第二个面片位于 A[1,0]，依此类推。在循环的第一次迭代中，i=0，第 198 和 199 行给出了以下面片角坐标，这些坐标在调用函数 shade 时用作参数：

*   *A*[0*,* 0] = *x*[0] = *x*0 = 0 *角* 0
*   *A*[0*,* 1] = *y*[0] = *y*0 = 0
*   *A*[0*,* 2] = *z*[0] = *z*0 = 50
*   *A*[1*,* 0] = *x*[1] = *x*1 = 0 *角* 1
*   *A*[1*,* 2] = *y*[1] = *y*1 = 10
*   *A*[1*,* 3] = *z*[1] = *z*1 = 43
*   *A*[5*,* 0] = *x*[5] = *x*2 = 0 *角* 2
*   *A*[5*,* 1] = *y*[5] = *y*2 = 20
*   *A*[5*,* 2] = *z*[5] = *z*2 = 30
*   *A*[4*,* 0] = *x*[4] = *x*3 = 0 *角* 3
*   *A*[4*,* 1] = *y*[4] = *y*3 = 30
*   *A*[4*,* 2] = *z*[4] = *z*3 = 14

在函数`shade()`中，第 65 行的参数与上述面片角 0、1、2 和 3 相对应：

![$$ \left(\overset{A\left[0\right]}{\overbrace{\underset{corner\kern0.83em 0}{\underbrace{x0,\kern0.83em y0,\kern0.83em z0,}}}}\overset{A\left[1\right]}{\overbrace{\underset{corner\kern0.83em 1}{\underbrace{x1,\kern0.83em y1,\kern0.83em z1,}}}}\overset{A\left[5\right]}{\overbrace{\underset{corner\kern0.83em 2}{\underbrace{x2,\kern0.83em y2,\kern0.83em z2,}}}}\overset{A\left[4\right]}{\overbrace{\underset{corner\kern0.83em 3}{\underbrace{x3,\kern0.83em y3,\kern0.83em z3,}}}}\right) $$](images/456962_2_En_9_Chapter/456962_2_En_9_Chapter_TeX_Equa.png)

当 i=1 时，这些相同的程序行给出了 y 方向下一个面片的角坐标，该面片的角为 1、2、6 和 5。它们对应于通用面片的角 0、1、2 和 3。循环的剩余迭代对 y 方向剩余的两个面片进行着色。第 200-202 行和第 203-205 行在 x 方向推进并执行相同操作，从而对所有九个面片进行着色。

你可能想知道为什么第 197 行的`for`循环`for i in range(0,3):`使用了索引*3*而不是*2*。毕竟，只有三个 y 方向的面片需要着色；0→3 似乎会给出四个。这与`range()`函数的工作方式有关。通常，其语法是`range(start, stop, step)`。如果未指定`step`，则默认为 1。Range 将从`start`开始，以`step`为步长到达`stop`，但*不会*返回`stop`处的值。在第 197 行中，0 是`start`值，3 是`stop`值。这将返回 i=0、1 和 2，但*不*包括 3。这在第 1 章中已解释过。你可以自己尝试一下：

```
for i in range(0,3):
print(i)

```

人们很容易将`stop`视为要返回的值的数量，但事实并非如此。例如：

```
for i in range(1,3):
print(i)

```

如果未指定`start`值，则自动设置为 0：

```
for i in range(3):
print(i)

```

在本文中，为了清晰起见，我通常包含`start`值，但除非`step`值不等于 1，否则我通常不指定它。

在函数`shade()`中，第 66-92 行计算单位向量![$$ \hat{\mathbf{u}} $$](img/456962_2_En_9_Chapter_TeX_IEq4.png)、![$$ \hat{\mathbf{v}} $$](img/456962_2_En_9_Chapter_TeX_IEq5.png)、![$$ \hat{\mathbf{w}} $$](img/456962_2_En_9_Chapter_TeX_IEq6.png)和![$$ \hat{\mathbf{n}} $$](img/456962_2_En_9_Chapter_TeX_IEq7.png)。



第 94-96 行指定了入射光方向单位向量 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_9_Chapter_TeX_IEq8.png) 的分量，这与之前的着色程序相同。第 98 行计算了 ![$$ \hat{\mathbf{n}} $$](img/456962_2_En_9_Chapter_TeX_IEq9.png) 与 ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_9_Chapter_TeX_IEq10.png) 的点积。第 100-103 行定义了着色函数，并确定了作用于该面片的光强 I。第 105 行混合了 r、g、b 颜色值。第 107-115 行绘制了跨越该面片的线条。第 117 行绘制了这些线条。请注意，这些线条的颜色由第 105 行设定。

![](img/456962_2_En_9_Fig11_HTML.jpg)

该图展示了一个四边形形状的着色斜平面。四个角点大致位于 (38, 60)、(100, 70)、(80, 20) 和 (42, 10)。

图 9-11
着色斜平面

![](img/456962_2_En_9_Fig10_HTML.jpg)

该图展示了一个四边形着色斜平面。四个角点大致位于 (42, 60)、(100, 64)、(90, 10) 和 (42, 20)。

图 9-10
着色斜平面

```
1   """
2   SHADEDSURFACE3D
3   """

5   import matplotlib.pyplot as plt
6   import numpy as np
7   from math import sqrt, radians, sin, cos

9   plt.axis([0,150,0,100])
10  plt.axis('on')
11  plt.grid(True)

13  #=========================================旋转变换

15  #————————与程序 SURFACE3D（清单 9-2）相同———————

17  #========================================================绘制坐标轴

19  #————————与程序 SURFACE3D（清单 9-2）相同———————

21  #=======================================================绘制点
22  def plotpoint(xp,yp,zp,Rx,Ry,Rz,clr):
23      rotx(xp,yp,zp,Rx)
24      xp=g[0]-xc
25      yp=g[1]-yc
26      zp=g[2]-zc
27      roty(xp,yp,zp,Ry)
28      xp=g[0]-xc
29      yp=g[1]-yc
30      zp=g[2]-zc
31      rotz(xp,yp,zp,Rz)
32      plt.scatter(g[0],g[1],s=10,color=clr)

34  #=======================================================绘制线段
35  def plotline(xb,yb,zb,xe,ye,ze,Rx,Ry,Rz,clr):
36      rotx(xb,yb,zb,Rx) #———旋转线段起点坐标
37      xb=g[0]-xc
38      yb=g[1]-yc
39      zb=g[2]-zc
40      roty(xb,yb,zb,Ry)
41      xb=g[0]-xc
42      yb=g[1]-yc
43      zb=g[2]-zc
44      rotz(xb,yb,zb,Rz)
45      xb=g[0]
46      yb=g[1]
47      zb=g[2]

49      rotx(xe,ye,ze,Rx) #———旋转线段终点坐标
50      xe=g[0]-xc
51      ye=g[1]-yc
52      ze=g[2]-zc
53      roty(xe,ye,ze,Ry)
54      xe=g[0]-xc
55      ye=g[1]-yc
56      ze=g[2]-zc
57      rotz(xe,ye,ze,Rz)
58      xe=g[0]
59      ye=g[1]
60      ze=g[2]

62  plt.plot([xb,xe],[yb,ye],linewidth=.7,color=clr)

64  #================================================着色
65  def shade(x0,y0,z0,x1,y1,z1,x2,y2,z2,x3,y3,z3,Rx,Ry,Rz,clr):
66      a=x3-x0
67      b=y3-y0
68      c=z3-z0
69      q03=np.sqrt(a*a+b*b+c*c)
70      ux=a/q03
71      uy=b/q03
72      uz=c/q03

74      a=x1-x0
75      b=y1-y0
76      c=z1-z0
77      q02=sqrt(a*a+b*b+c*c)
78      vx=a/q02
79      vy=b/q02
80      vz=c/q02

82      a=x2-x1
83      b=y2-y1
84      c=z2-z1
85      q12=np.sqrt(a*a+b*b+c*c)
86      wx=a/q12
87      wy=b/q12
88      wz=c/q12

90      nx=uy*vz-uz*vy
91      ny=uz*vx-ux*vz
92      nz=ux*vy-uy*vx

94      lx=0
95      ly=-.7
96      lz=0

98      ndotl=nx*lx+ny*ly+nz*lz

100     IA=.01
101     IB=1
102     n=2.8
103     I=IA+(IB-IA)*((1-ndotl)/2)**n

105     clr=(1-I,.4*(1-I),.6*(1-I))

107     r=q12/q03
108     dq=q03/50
109     for q in np.arange(0,q03+1,dq):
110        xb=x0+ux*q
111        yb=y0+uy*q
112        zb=z0+uz*q
113        xe=x1+wx*q*r
114        ye=y1+wy*q*r
115        ze=z1+wz*q*r

117        plotline(xb,yb,zb,xe,ye,ze,Rx,Ry,Rz,clr)

119     plt.text(121,70,'lx=')
120     lx='%7.3f'%(lx)
121     plt.text(130,70,lx)

123     plt.text(121,65,'ly=')
124     ly='%7.3f'%(ly)
125     plt.text(130,65,ly)

127     plt.text(121,60,'lz=')
128     lz='%7.3f'%(lz)
129     plt.text(130,60,lz)

131     plt.text(121,50,'IA=')
132     IA='%7.3f'%(IA)
133     plt.text(130,50,IA)

135     plt.text(121,45,'IB=')
136     IB='%7.3f'%(IB)
137     plt.text(130,45,IB)

139     plt.text(121,40,'n=')
140     n='%7.3f'%(n)
141     plt.text(130,40,n)

143 #======================================================控制
144 g=[0]*3 #———由 rotx、roty 和 rotz 返回的全局绘图坐标

146 xc=80 #———X、Y、Z 坐标系原点
147 yc=20
148 zc=10

150 Rxd=-100 #——–X、Y、Z 系统的旋转角度（度）
151 Ryd=-135
152 Rzd=8

154 Rx=radians(Rxd) #———X、Y、Z 系统的旋转角度（弧度）
155 Ry=radians(Ryd)
156 Rz=radians(Rzd)

158 #—————————————————————绘制 X、Y、Z 轴

160 #————————与程序 SURFACE3D（清单 9-2）相同———————

162 #———————————————定义数据点数组 A

164 A=np.array([ [0,0,50],  [0,10,43],  [0,20,30],  [0,30,14],
165              [20,0,25], [20,10,23], [20,20,19], [20,30,12],
166              [40,0,14], [40,10,15], [40,20,13], [40,30,9],
167              [60,0,7],  [60,10,10], [60,20,10], [60,30,9] ])

169 nop=len(A) #———数据点数量

171 #—————————————————————绘制数据点
172 clr='k'
173 for i in range(0,16):
174     plotpoint(A[i,0],A[i,1],A[i,2],Rx,Ry,Rz,clr)

176 #——————————————–沿 Y 方向连接数据点
177 clr='k' #——————————线条颜色
178 for i in range(0,3):
179     plotline(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],Rx,Ry,Rz,clr)
180 for i in range(4,7):
181     plotline(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],Rx,Ry,Rz,clr)
182 for i in range(8,11):
183     plotline(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],Rx,Ry,Rz,clr)
184 for i in range(12,15):
185     plotline(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],Rx,Ry,Rz,clr)

187 #———————————————沿 X 方向连接数据点
188 clr='k' #——————————线条颜色
189 for i in range(0,4):
190     plotline(A[i,0],A[i,1],A[i,2],A[i+4,0],A[i+4,1],A[i+4,2],Rx,Ry,Rz,clr)
191 for i in range(4,8):
192     plotline(A[i,0],A[i,1],A[i,2],A[i+4,0],A[i+4,1],A[i+4,2],Rx,Ry,Rz,clr)
193 for i in range(8,12):
194     plotline(A[i,0],A[i,1],A[i,2],A[i+4,0],A[i+4,1],A[i+4,2],Rx,Ry,Rz,clr)

196 #——————————————————————对面片进行着色
197 for i in range(0,3):
198     shade(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],A[i+5,0],
199         A[i+5,1],A[i+5,2],A[i+4,0],A[i+4,1],A[i+4,2],Rx,Ry,Rz,clr)
200 for i in range(4,7):
201     shade(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],A[i+5,0],
202         A[i+5,1],A[i+5,2],A[i+4,0],A[i+4,1],A[i+4,2],Rx,Ry,Rz,clr)
203 for i in range(8,11):
204     shade(A[i,0],A[i,1],A[i,2],A[i+1,0],A[i+1,1],A[i+1,2],A[i+5,0],
205         A[i+5,1],A[i+5,2],A[i+4,0],A[i+4,1],A[i+4,2],Rx,Ry,Rz,clr)

207 #————————————————————————标签
208 plt.text(121,90,'Rx=')
209 Rxd='%7.1f'%(Rxd)
210 plt.text(130,90,Rxd)

212 plt.text(121,85,'Ry=')
213 Ryd='%7.1f'%(Ryd)
214 plt.text(130,85,Ryd)

216 plt.text(121,80,'Rz=')
217 Rzd='%7.1f'%(Rzd)
218 plt.text(130,80,Rzd)

220 plt.title('着色 3D 曲面')

222 plt.show()
清单 9-3
程序 SHADEDSURFACE3D
```



## 总结

在本章中，你学习了如何在三维空间中绘制数据。为此，你将坐标轴的常规方向（z 轴指向屏幕内）更改为 z 轴指向上方，而 x 轴和 y 轴位于水平面内。这是显示数据的常见方式，其中 Pz = f(Px, Py)，而 Px、Py 和 Pz 是数据点的坐标。在代码清单 9-1 中，你通过样条曲线连接了数据点。为了辅助可视化，你将样条曲线投影到了 x,y 平面上。将其投影到其他坐标平面也并非难事。你使用的三维样条算法是对第 8 章中介绍的二维样条算法的外推。在代码清单 9-2 中，你通过在 x 和 y 方向上用样条曲线连接点来构建了一个曲面。然后，你对这个三维曲面进行了着色。这需要改用直线而非样条曲线来连接数据点。结果得到了一组倾斜的曲面片，这些曲面片不一定是平面的；每个曲面片都可能发生扭曲。你学习了如何通过对每个曲面片进行着色来为整个曲面着色。这需要开发一种能够对非平面倾斜四边形进行着色的算法。着色是通过在每个曲面片表面绘制线条来完成的；颜色的强度由曲面片相对于入射光线方向的朝向决定。

# 10. 演示：土星

在本章中，你将应用前几章开发的一些技术来生成土星这颗行星的一些有趣图像。这些图像将让你了解利用 Python 图形学加上一点创造性几何学所能实现的效果。

## 土星

土星以其光环而闻名。虽然木星、天王星和海王星也有光环，但土星的光环是我们太阳系中最大、最亮且最著名的。它们由小至尘埃、大至巨砾的粒子组成。人们认为这些光环起源于一颗彗星或一颗大型小行星与土星的一颗卫星相撞，将两者都撞成了碎片。土星自古以来就为人所知，但伽利略在 1610 年首次用望远镜观测到了它。这颗行星以罗马农业之神萨图尔努斯（Saturn）命名，就像我们的第六天星期六（Saturday）是土星日（Saturn's Day）一样。

代码清单 10-1 建立在第 7 章中代码清单 7-2 的早期程序 `SHADESPHERE` 之上。该程序在此处基本保持不变，只是引入了构建土星光环以及行星投射在光环上的阴影的算法。创建光环的模型如图 10-6 所示。

图 10-1 至 10-5 展示了由代码清单 10-1 生成的图像。它们处于不同的朝向角度，这些角度已在图注中列出。同时还列出了入射光线的单位向量分量。例如，`lx=+.707, ly=+.707, lz=0` 表示光线来自左上象限的光源；如果 `lx` 为负，例如 `lx=-1, ly=0, lz=0`，则表示光线来自右侧。在指定 `lx`、`ly` 和 `lz` 时，请确保它们符合前面提到的单位向量。

在图像中，请注意行星投射在光环上的阴影，尤其是在图 10-5 中，该图显示了行星本体的曲率。实现这一效果的几何原理如图 10-7 所示。

图 10-8 展示了放大图像是多么容易。只需更改几行代码，你就可以创建出望远镜般的图像。

作为对比，一张由喷气推进实验室和美国国家航空航天局提供的土星摄影图像，可以在 [`www.jpl.nasa.gov/spaceimages/?search=saturn&category=#submit`](http://www.jpl.nasa.gov/spaceimages/%253Fsearch%253Dsaturn%2526category%253D%2523submit) 找到。

![](img/456962_2_En_10_Fig5_HTML.jpg)

土星及其光环在深色背景上的三维示意图。行星向右倾斜，其阴影朝向左上方。

图 10-5

带光环和阴影的土星 5：Rx=20, Ry=0, Rz=30, lx=-1, ly=0, lz=0（由代码清单 10-1 生成）

![](img/456962_2_En_10_Fig4_HTML.jpg)

土星及其光环在深色背景上的三维示意图。行星向右倾斜，其阴影朝向左上方。

图 10-4

带光环和阴影的土星 4：Rx=-10, ry=0, Rz=25, lx=-.707, ly=-.707, lz=0（由代码清单 10-1 生成）

![](img/456962_2_En_10_Fig3_HTML.jpg)

土星及其光环在深色背景上的三维示意图。行星向右倾斜，其阴影朝向右下方。

图 10-3

带光环和阴影的土星 3：Rx=-20, Ry=0, Rz=25, lx=.707, ly=.707, lz=0（由代码清单 10-1 生成）

![](img/456962_2_En_10_Fig2_HTML.jpg)

土星及其光环在深色背景上的三维示意图。行星向右倾斜，其阴影朝向右下方。

图 10-2

带光环和阴影的土星 2：Rx=-8, Ry=0, Rz=30, lx=.707, ly=.707, lz=0（由代码清单 10-1 生成）

![](img/456962_2_En_10_Fig1_HTML.jpg)



一幅土星及其光环的 3D 示意图，背景为深色。行星向左倾斜，其阴影朝向右上方。

图 10-1

土星及其光环与阴影 1：Rx=-20, Ry=0, Rz=-10, lx=1, ly=0, lz=0（由清单 10-1 生成）

图 10-6 展示了用于构建光环的模型。在第 7 章中，你通过先创建一个直立球体来开发阴影球体算法。也就是说，经线是垂直的，纬线是水平的（即平行于 x,z 平面）。从这个初始方向开始，你围绕 x、y 和 z 轴旋转球体。这里对光环也做了类似处理。你创建了平行于 x,z 平面的水平光环，然后将其与球形行星体一起，以相同的角度进行旋转。这些光环位于一个穿过球心的平面内，因此球体和光环具有相同的旋转中心。从某种意义上说，光环附着在行星体上，两者作为一个整体旋转。

![](img/456962_2_En_10_Fig6_HTML.jpg)

一个几何示意图，包含一个带有两层的圆，最内层代表土星，最外层代表其光环。图中有一个 Z 与 X 的平面，标有三个半径：r、r1 和 r2。半径 r 与 X 轴成α角。

图 10-6

光环模型：俯视 x,z 平面上的行星与光环，此时 Rx=0, Ry=0, Rz=0

光环带被绘制成一系列相邻的同心圆，每个圆由短线段组成。参考图 10-6 和清单 10-1，程序第 42 行和第 43 行设置了光环的内外半径。第 44 行设置了圆之间的间距。光环被分为七个环形带（图 10-6 中未显示），以适应不同的颜色；它们的宽度由第 45 行的`deltar`定义。

这些环带由短线段组成。每个线段被单独旋转并绘制。第 48 行开始一个从 r1 到 r2 的径向循环，用于绘制圆环线段。第 49 行开始一个沿圆周方向绘制的循环。第 50-61 行执行旋转操作，在第 62 和 63 行生成全局绘图坐标 xpg 和 ypg。旋转函数`rotx`、`roty`和`rotz`与之前的程序相同。

接下来，你设置线段的颜色。光环被排列成不同颜色的环带，这是其物理成分的结果，正如 NASA 图像中所见。这在第 66-75 行中完成。第一个环带，范围从 r=r1 到 r1+`deltar`，颜色`clr`为(.63,.54,.18)，其余环带以此类推。你省略了第五个环带，它是空的；背景色会透出来。第六个环带的宽度是其他环带的两倍。这样就为七个环带提供了颜色。

对于给定的光照方向，在大多数朝向下，行星体会在光环上投下阴影。参考图 10-7，你的目标是确定环带上的点 p 是否位于行星阴影区域内。球形行星会投下一个圆形阴影。阴影的直径将等于行星的大小，或者更准确地说，等于球体的“大圆”。这是通过一个平面穿过球心切割球体所能得到的最大圆。就像把一个橙子切成两半；你看到的就是橙子的大圆。在图 10-7 中，阴影也可能由同样大小的圆盘引起，就像球形行星一样；无论哪种情况，阴影的大小都相同。土星大圆的侧视图显示为穿过平面中心的粗线。从图 10-7 的几何关系可以看出，如果 p 的位置使得 *|***B***|* > rs（rs 是土星的半径），则 p 位于阴影区域之外；如果 *|***B***|* < rs，则 p 位于阴影区域之内。一旦你确定了 p 的位置，如果它在阴影区域内，当你绘制光环时，你会将该点着色为灰色。如果它在阴影区域外，你将为其赋予第 66-75 行中设置的某个环带颜色。

![](img/456962_2_En_10_Fig7_HTML.jpg)

一个几何示意图，包含一个圆，其大圆侧视图为一条向右倾斜的垂直线。右侧区域标记为阴影区域。图中还标注了 B、i 帽、u 帽、p、v 和 rs 的各种尺寸。

图 10-7

阴影模型

你现在的工作是获取给定位置 p 的|B|。从图 10-7 中你可以看到

![$$ \mid \mathrm{B}\mid =\mid \mathrm{V}\mid \mathit{\sin}\left(\phi \right) $$](img/456962_2_En_10_Chapter_TeX_Equ1.png)

(10-1)

你知道

![$$ \mathrm{V}\times \hat{\mathrm{u}}=\mid \mathrm{V}\Big\Vert \hat{\mathrm{u}}\mid \mathit{\sin}\left(\phi \right) $$](img/456962_2_En_10_Chapter_TeX_Equ2.png)

(10-2)

其中

**û** =- ![$$ \hat{\mathbf{l}} $$](img/456962_2_En_10_Chapter_TeX_IEq1.png) ![$$ \hat{\mathbf{1}} $$](img/456962_2_En_10_Chapter_TeX_IEq2.png) 。结合上述方程，且 | **û** |=1

![$$ \mathrm{B}=\mathrm{V}\times \hat{\mathrm{u}} $$](img/456962_2_En_10_Chapter_TeX_Equ3.png)

(10-3)

![$$ \mid \mathrm{B}\mid =\mid \mathrm{V}\times \hat{\mathrm{u}} $$](img/456962_2_En_10_Chapter_TeX_Equ4.png)

(10-4)



在清单 10-1 中，第 78 行确立了入射光向量的长度，即![$$ \hat{\mathbf{l}} $$](img/456962_2_En_10_Chapter_TeX_IEq3.png)**。**该值应为 1，但如果第 23-25 行输入的向量分量计算结果不为 1（即![$$ \sqrt{lx²+{ly}²+{ly}²}\ne 1 $$](img/456962_2_En_10_Chapter_TeX_IEq4.png)），则可能不等于 1。随后第 79-81 行通过缩放分量，在必要时重新确立其值。第 82-84 行确立向量**V**的分量。第 85-87 行计算**B**的分量。第 88 行给出其大小 magB=*|***B***|*。第 89 行判断点 p 是否位于阴影区内。若是，则执行第 90 行。该行计算**V**与![$$ \hat{\mathbf{l}} $$](img/456962_2_En_10_Chapter_TeX_IEq5.png)![$$ \hat{\mathbf{1}} $$](img/456962_2_En_10_Chapter_TeX_IEq6.png)的点积。它用于判断点 p 是否位于行星朝向光源的一侧，若如此，则点 p 位于行星的背光面之外，不在阴影区内。这一判断是必要的，因为第 78-89 行的阴影算法并未区分此情况。如果点 p 确实位于背光面且处于阴影区内，则第 91 行将颜色设置为中灰色。

你会在上图中注意到光环内有一条暗带。这是因为土星环在该带内存在空隙：没有粒子反射光线；你所看到的是背景色`'midnightblue'`透出的效果。这会产生一个问题，因为阴影颜色会覆盖该空隙中的背景色。第 93 和 94 行将其重新设置为`'midnightblue'`。

现在，光环的颜色已确定，你可以绘制光环了。这是通过绘制短线段来实现的。第 97-99 行计算第一条线段的起始位置。参考图 10-6，第 100-101 行判断线段是否位于行星前方，若是则绘制该线段。第 103-108 行判断线段是否位于行星后方，若是则不绘制。这是通过计算点的全局坐标到行星中心的距离 c 来实现的。第 107 行指出，如果 c 大于球体半径乘以 1.075，则绘制该线段。引入系数 1.075 是为了防止线段侵入球体边缘。但有时这会导致间隙过大，因此必要时可以减小该系数。必须执行上述逻辑；否则，位于球体半径范围内的前方可见线段将不会被绘制。

关于清单 10-1 生成的上述图像，有两点值得注意。首先是颜色。NASA 的摄影图像显示为灰色调，几乎无色。但许多土星观测者将其描述为金色调，因此我选择了这种颜色。正如任何摄影师所知，在摄影图像中捕捉物体的真实颜色是困难的；这在很大程度上取决于入射光的颜色和图像捕捉介质。或许最好依赖观星者的观测结果。如果你不同意清单 10-1 生成的图像颜色，可以通过修改程序中的`clr`定义来调整它们。第二点需要注意的是图 10-5 中阴影的曲率，它遵循了行星的曲率。这表明阴影算法按预期工作。

关于程序的使用，你可以在第 23-25 行更改入射光的方向，并在第 31-33 行更改旋转角度。清单 10-1 运行需要一些时间，请耐心等待。

```
1   """
2   SATURN
3   """

5   import numpy as np
6   import matplotlib.pyplot as plt
7   from math import sin, cos, radians, sqrt

9   plt.axis([0,150,100,0])
10  plt.axis('off')
11  plt.grid(False)

13  print('running')
14  #—————————————————parameters
15  g=[0]*3

17  xc=80 #———sphere center
18  yc=50
19  zc=0

21  rs=25 #———sphere radius

23  lx=-1 #———light ray unit vector components
24  ly=0
25  lz=0

27  IA=0
28  IB=.8
29  n=2

31  Rx=radians(-20)
32  Ry=radians(0)
33  Rz=radians(30)

35  #————————same as SHADESPHERE—————–

37  #———————————————————rings
38  alpha1=radians(-10)
39  alpha2=radians(370)
40  dalpha=radians(.5)

42  r1=rs*1.5
43  r2=rs*2.2
44  dr=rs*.02
45  deltar=(r2-r1)/7 #———ring band width

47  #—————————————rotate ring point p which is at r, alpha
48  for r in np.arange(r1,r2,dr):
49      for alpha in np.arange(alpha1,alpha2,dalpha):
50          xp=r*cos(alpha)
51          yp=0
52          zp=-r*sin(alpha)
53          rotx(xc,yc,zc,xp,yp,zp,Rx)
54          xp=g[0]-xc
55          yp=g[1]-yc
56          zp=g[2]-zc
57          roty(xc,yc,zc,xp,yp,zp,Ry)
58          xp=g[0]-xc
59          yp=g[1]-yc
60          zp=g[2]-zc
61          rotz(xc,yc,zc,xp,yp,zp,Rz)
62          xpg=g[0]
63          ypg=g[1]

65  #—————————————————select ring band color
66      if r1 = zc: #–back
104         a=xpg-xc
105         b=ypg-yc
106         c=sqrt(a*a+b*b)
107         if c > rs*1.075: #——plot only the visible portion of rings
108             plt.plot([xstart,xpg],[ystart,ypg],linewidth=2,color=clr)
109         xstart=xpg
110         ystart=ypg

112 plt.show()
清单 10-1
程序 SATURN
```

图 10-8 显示了一张放大并偏离中心的土星图像。这只需更改清单 10-1 中的几行输入规格即可轻松实现。图 10-1 至 10-5 是通过在清单 10-1 中使用不同的旋转角度 Rx、Ry 和 Rz 值生成的。此外，土星的中心被放置在大致绘图区域的中心。第 23-25 行由 lx、ly 和 lz 指定的光线方向来自右侧。那么，我们是如何得到图 10-8 中行星中心偏离中心的放大望远镜图像的呢？

![](img/456962_2_En_10_Fig8_HTML.jpg)

一张在深色背景上放大的土星及其光环的 3D 示意图。

图 10-8

放大的土星：Rx=20, Ry=0, Rz=30, lx=-1, ly=0, lz=0（由清单 10-1 生成，并按下述脚本进行了修改）



只需修改清单 10-1 中的几行代码即可。以下用粗体标出了这些修改。在第 9 行中，`plt.axis`函数中的数值已更改为`([0,75,50,0])`**。**在之前的土星图像中，这些数值为`([0,150,100,0])`；此处数值是之前的一半。`plt.axis()`函数决定了绘图区域的*数值*尺寸（即 x 轴和 y 轴的长度）。它不会改变显示器上绘图区域的*物理*尺寸。通过将坐标轴*数值*减半，实际上相当于将图像内部的尺寸放大了一倍。当然，这假设定义绘图区域*内部*图像的数值保持不变。请注意，第 9 行中 x 轴的长度为 75，比 y 轴的长度 50 大 50%。这保持了 150%的比例，从而消除了变形，使球体呈现正圆而非椭圆。这一点已在第 1.17.2 节中讨论过。从第 23-25 行可以看出，光线方向从右向左，沿 x 轴负方向。土星本体的半径为第 21 行中的**rs=25**。你可以看到，如果像这样减小 x 轴和 y 轴的数值，一个半径数值保持为 25 的球体看起来会更大。Rs 与之前土星的图像相比没有变化。在第 17 和 18 行中，行星的中心已偏离中心位置。显然，图像中有一部分位于绘图区域之外，但会被绘图区域的边界裁剪掉。幸运的是，Python 不会绘制或处理位于绘图区域之外的内容，因此，即使程序要求绘制超出边界的内容，Python 也会忽略它。程序运行需要几分钟时间，所以如果你和我一样没有耐心，第 13 行会提示你程序正在运行。当不同操作启动时，还会打印一些其他注释。程序运行完毕后，土星的图像会弹出在屏幕上（见图 10-9）。如果你想创建不同的放大倍数，只需更改第 9 行；减小数值以增加放大倍数，增大数值以减小放大倍数，从而获得更远的视角。请记住在第 9 行中保持 x 为 y 的 150%。

![](img/456962_2_En_10_Fig9_HTML.jpg)

一张三维空间示意图显示，土星及其光环位于右侧，一个被裁剪的卫星位于左下角，地球位于左上角的远处群星之中。被裁剪的卫星上有一个类似蠕虫的东西。

图 10-9

Python 欣赏着从土星第六大卫星——土卫二（Enceladus）上看到的景色。土卫二被一层纯净的冰层覆盖，使其成为我们太阳系中反射率最高的天体之一。冰层之下被认为存在水，这使得这颗卫星备受科学界关注。该图像由清单 10-2 生成。

```
9   plt.axis([0,75,50,0])
10  plt.axis('off')
11  plt.grid(False)

13  print('running')
14  #—————————————————parameters
15  g=[0]*3

17  xc=80 #———sphere center
18  yc=50
19  zc=0

21  rs=25 #———sphere radius

23  lx=-1 #———light ray unit vector components
24  ly=0
25  lz=0
26 # ————————same as SHADESPHERE—————–
```

清单 10-2 使用了之前章节中开发的代码。土星与之前相同，只是位置偏离中心，并且坐标轴定义已更改（增大）以产生更远的视角。远处的地球只是一个大的浅蓝色散点。土卫二使用了与土星相同的球体生成算法，但没有光环。远处的恒星只是随机放置和调整大小的白色散点。每次运行程序时，图案都会改变。生成它们的代码段如下：

```
for ns in np.arange(1,20):               #--------20 stars
x = random.randint(0,300)            #--------random x position of each star
y = random.randint(0,175)            #--------random y position of each star
t=[.5,1,1.5,2,2.5,3,3.5,4,4.5,5,5.5]       #-------size picked at random from this list
ss = random.choice(t)
plt.scatter(x,y,s=ss,color='white')
```

绿色的 Python（蛇）是使用第 8 章所示的样条曲线生成的。设置好样条曲线后，一条线穿过已指定的点。线条粗细等于 7。这产生了一条相当平滑的曲线。



```
#------------从土卫二看土星
import numpy as np
import matplotlib.pyplot as plt
from math import sin, cos, radians, sqrt
import random
plt.axis([0,300,200,0])
plt.axis('off')
plt.grid(False)
print('running')
#-------------列表
g=[0]*3
xc=250               #---球心
yc=100
zc=0
rs=25               #---球体半径
lx=1             #---光线单位向量分量
ly=0
lz=0
IA=0
IB=.8
n=2
Rx=radians(-20)
Ry=radians(0)
Rz=radians(-20)
#--背景颜色
print('  背景颜色')
for x in range(0,300,4):
for y in range(0,200,4):
plt.scatter(x,y,s=50,color='k')
#-------------遥远的地球与恒星
plt.scatter(60,40,s=100,color='lightblue')
#====================旋转函数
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
#-------------经线
print('  土星经线')
phi1=radians(-92)
phi2=radians(92)
dphi=radians(2)
alpha1=radians(0)
alpha2=radians(360)
dalpha=radians(.5)
for alpha in np.arange(alpha1,alpha2+dalpha,dalpha):  #----经线
for phi in np.arange(phi1,phi2+dphi,dphi):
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
a=xpg-xc
b=ypg-yc
c=zpg-zc
qp=sqrt(a*a+b*b+c*c)
nx=a/qp
ny=b/qp
nz=c/qp
ndotl=nx*lx+ny*ly+nz*lz
I=IA+(IB-IA)*((1+ndotl)/2)**n
if phi == phi1:
xpglast=xpg
ypglast=ypg
if nz = zc:        #--背面
a=xpg-xc
b=ypg-yc
c=sqrt(a*a+b*b)
if c > rs*1.090: #-----仅绘制环的可见部分
plt.plot([xstart,xpg],[ystart,ypg],linewidth=2,color=clr)
xstart=xpg
ystart=ypg
#--------------卫星
xc=50              #---球心
yc=400
zc=50
rs=240               #---球体半径
Rx=radians(-20)
Ry=radians(0)
Rz=radians(-20)
#---------     --------------土卫二经线
print('  卫星经线')
phi1=radians(-92)
phi2=radians(92)
dphi=radians(2)
alpha1=radians(0)
alpha2=radians(360)
dalpha=radians(.5)
for alpha in np.arange(alpha1,alpha2+dalpha,dalpha):  #----土卫二经线
for phi in np.arange(phi1,phi2+dphi,dphi):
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
a=xpg-xc
b=ypg-yc
c=zpg-zc
qp=sqrt(a*a+b*b+c*c)
nx=a/qp
ny=b/qp
nz=c/qp
ndotl=nx*lx+ny*ly+nz*lz
I=IA+(IB-IA)*((1+ndotl)/2)**n
if phi == phi1:
xpglast=xpg
ypglast=ypg
if nz < 0:
plt.plot([xpglast,xpg],[ypglast,ypg],linewidth=4,color=(.90*(1-I),.9*(1-I),.9*(1-I)))
xpglast=xpg
ypglast=ypg
#----卫星纬线
print('  卫星纬线')
for phi in np.arange(phi1,phi2+dphi,dphi):   #----纬线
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
a=xpg-xc
b=ypg-yc
c=zpg-zc
qp=sqrt(a*a+b*b+c*c)
nx=a/qp
ny=b/qp
nz=c/qp
ndotl=nx*lx+ny*ly+nz*lz
I=IA+(IB-IA)*((1+ndotl)/2)**n
if alpha == alpha1:
xpglast=xpg
ypglast=ypg
if nz < 0:
plt.plot([xpglast,xpg],[ypglast,ypg],linewidth=4,color=(.90*(1-I),.9*(1-I),.9*(1-I)))
xpglast=xpg
ypglast=ypg
#------------python
print('  python')
#Listing 8-8\. SPLINE2D
def spline(x,y,clr,ls):
nop=len(x)
plt.scatter(x,y,s=5,color=clr)
q=[0]*nop
mx=[0]*nop
my=[0]*nop
cx=[0]*nop
cy=[0]*nop
dx=[0]*nop
dy=[0]*nop
bx=[0]*nop
by=[0]*nop
ax=[0]*nop
ay=[0]*nop
for i in range(1,nop):            #---弦长 q(i); nop=6 得到 q[5]
a=x[i]-x[i-1]
b=y[i]-y[i-1]
q[i-1]=sqrt(a*a+b*b)
mx[0]=(x[1]-x[0])/q[0]            #---mx[0]
my[0]=(y[1]-y[0])/q[0]            #---my[0]
for i in range(1,nop-1):                  #---平均 m[i]
mx[i]=((x[i]-x[i-1])/q[i-1]+(x[i+1]-x[i])/q[i])*.5
my[i]=((y[i]-y[i-1])/q[i-1]+(y[i+1]-y[i])/q[i])*.5
mx[nop-1]=(x[nop-1]-x[nop-2])/q[nop-2]   #---mx[nop-1]
my[nop-1]=(y[nop-1]-y[nop-2])/q[nop-2]   #---my[nop-1]
#----计算系数
for i in range(0,nop-1):
dx[i]=x[i]
dy[i]=y[i]
cx[i]=mx[i]
cy[i]=my[i]
bx[i]=(3*x[i+1]-2*cx[i]*q[i]-3*dx[i]-mx[i+1]*q[i])/(q[i]*q[i])
by[i]=(3*y[i+1]-2*cy[i]*q[i]-3*dy[i]-my[i+1]*q[i])/(q[i]*q[i])
ax[i]=(mx[i+1]-2*bx[i]*q[i]-cx[i])/(3*q[i]*q[i])
ay[i]=(my[i+1]-2*by[i]*q[i]-cy[i])/(3*q[i]*q[i])
#--------------绘制样条曲线
xplast=x[0]
yplast=y[0]
for i in range(0,nop-1):
for qq in np.arange(0,q[i],2):
xp=ax[i]*qq*qq*qq+bx[i]*qq*qq+cx[i]*qq+dx[i]
yp=ay[i]*qq*qq*qq+by[i]*qq*qq+cy[i]*qq+dy[i]
plt.plot([xplast,xp],[yplast,yp],linewidth=7,color='#698B69',linestyle=ls)
xplast=xp
yplast=yp
if i==2:
print(i,xp,yp)
plt.scatter(52,160,s=10,color='#698B69')
plt.scatter(94,143,s=5,color='#698B69')
plt.plot([43,40],[156,168],linewidth=2,color='#698B69')
plt.plot([46,40],[156,168],linewidth=2,color='#698B69')
plt.plot([44,40],[156,168],linewidth=2,color='#698B69')
#plt.plot([70,80],[165,165],linewidth=1,color='g')
plt.scatter(59,154,s=37,color='#698B69')
plt.scatter(44,156,s=24,color='#698B69')
#-----------控制点
x=[60,65,75,80,85,85,94]
y=[155,161,164,163,164,145,143]
clr='g'
spline(x,y,clr,ls='--')
#-------------恒星
print('  恒星')
for ns in np.arange(1,20):
x = random.randint(0,300)
y = random.randint(0,175)
t=[.5,1,1.5,2,2.5,3,3.5,4,4.5,5,5.5]
ss = random.choice(t)
plt.scatter(x,y,s=ss,color='white')
#-----------显示
print('  正在显示（请稍候）')
plt.show()
print('  即将完成')
Listing 10-2
从土卫二看土星
```

## 总结

在本章中，你了解了一些关于土星及其环形成过程的知识。你看到了如何构建土星本体，并像第 7 章程序`SHADESHERE`（清单 7-2）中那样为其添加阴影。添加环很简单：你通过环形圈创建了它们，这些环形圈的平面穿过行星本体的中心。在所有旋转角度为零的情况下，你首先创建了平行于 x,z 平面的环。当你旋转或平移行星本体时，环也随之旋转和平移。从某种意义上说，本体和环作为一个整体运作。然后，利用简单的几何知识，你构建了一个算法来显示土星本体投射在环上的阴影。你还学会了如何通过简单地更改`plt.axis()`函数中的几个数值来轻松放大或缩小图像。这会改变坐标轴数值比例的定义，而描述土星及其环的数值保持不变。其效果是放大图像，如图 10-8 所示，使其看起来更近。通过反向操作可以使图像变小，在这种情况下，图像看起来会更远，如图 10-9 所示。在清单 10-2 中，你使用了随机函数来定位遥远的恒星，并使用了第 8 章讨论的样条曲线来创建正在土卫二上欣赏风景的 Python 图标。土卫二是使用与创建土星相同的算法创建的，尽管卫星中心的位置（位于绘图区域之外）、卫星的半径和颜色经过精心选择，以呈现出所见的冰冷灰色图像。



# 11. 电子、光子与氢

我们为何关注电子、光子和氢？正如你将在本章和第 12 章中看到的，太阳主要由氢组成，其电子产生的光子撞击我们的星球，为其加热（有时甚至热得过头）。我们需要理解电子如何产生光子，以及它们如何赋予光子不同的频率，从而构成电磁能的光谱。你在第 10 章中已经看到了一些相关内容，当时你了解了马克斯·普朗克的光谱。在本次关于原子活动的讨论中，我们将以氢原子为模型，它是最简单的原子，是宇宙中最丰富的元素，也是最轻的元素，并且多年来已被深入研究。此外，氢构成了太阳的大部分质量。其产生光子的电子几乎负责了太阳的全部能量输出。

我们基本上都知道原子长什么样；但真的知道吗？一个原子由一个原子核和围绕其周围的电子组成。氢（H）只有一个电子。氢的原子核包含一个质子，没有中子。所有其他原子核都同时包含质子和中子。**原子序数**是原子核中的质子数。由于氢只有一个质子，其原子序数为 1。原子的**质量数**是原子核中质子数加中子数。由于氢的原子核中没有中子，只有一个质子，其质量数等于 1。其原子序数也是 1。

质子和中子由**胶子**和**夸克**组成；两者都被认为是不可分割的。如果你想知道“夸克”这个名字从何而来，它可以追溯到詹姆斯·乔伊斯的小说《芬尼根的守灵夜》中的一句话：

> *“为马斯特·马克喊三声夸克。”*

原子核通过强大的分子内核吸引力紧密结合成一个紧密的包。现在人们认为，所有原子粒子（质子、中子、电子以及其他所有粒子）并非简单的质点，而是同时表现出粒子和波的特性，这被称为波-物质。原子核与周围电子之间的区域是空的空间。

我们许多人记忆中教科书上的原子图片，通常在描绘原子核相对于原子整体大小方面是错误的。原子核通常被画得太大。如果我们能把一个原子放大到一个足球场那么大，原子核大约只有球场中央一颗弹珠那么大。原子的几乎所有质量都集中在原子核中，其密度极大，约为 10¹⁷ kg/m³。当然，这不是它的总质量；而是其单位体积的质量密度。用人话来说，相当于将 60 亿辆重 4000 磅的汽车压缩到一个边长一英尺的盒子里，其密度才与原子核相当。电子像小卫星一样绕原子核旋转的旧概念也是错误的，你将会看到这一点。

人类对物质结构的探究经历了无数次迭代，从公元前 450-550 年的希腊哲学家开始，一直到我们目前对原子的理解，即所谓的**标准模型**。几个世纪以来，许多敬业且技艺精湛的研究人员参与了这一演变过程。由于他们的工作常常相互重叠，很难确切指出某个突破发生在何时以及由谁负责。在整个探索过程中，大量兴趣都集中在电子上，因为它是负责化学反应以及产生为我们提供光和热的光子的粒子。

以下是原子研究的简要时间线：

*   大约在公元前 450 年，一位名叫德谟克利特的希腊哲学家认为所有物质都由微小的、不可分割的粒子组成，他称之为 *atomos*，我们现在称之为原子。

*   一百年后，亚里士多德认为德谟克利特关于 atomos 的想法是错误的。他相信宇宙分为两部分：我们星球上的陆地区域和太空的天体区域。他认为宇宙中的所有物质都是由连续的多种物质组成的。在陆地区域，所有物质都由四种物质的组合构成：*土*、*火*、*气*和*水*；在宇宙的外部区域，他认为一切都是由他称之为*第五元素*的第五种物质构成的。亚里士多德的观点又持续了 1000 年。

*   在 17 世纪早期，一位名叫约翰·道尔顿的英国科学家，基于他对化合物和气体行为的研究，重新提出了原子的概念。没有其他概念能够解释他在实验室中观察到的现象。然而，他认为原子是微小的固体粒子的想法是有缺陷的。当然，我们现在知道它们并非如此。

*   在 17 世纪末，另一位英国物理学家 J. J. 汤姆逊发现了电子，并为其命名。他意识到，由于原子是电中性的，必须存在某种东西来抵消电子的负电荷。他的想法是，原子是一个带正电的球形物质团块，其中散布着微小的带负电的电子，就像布丁里的葡萄干。毫不奇怪，这被称为“葡萄干布丁模型”。汤姆逊还发现电是带负电粒子的流动。这在当时很重要，因为当时的主流观点认为电流类似于光。

*   到 19 世纪末，科学家们意识到原子非常小，无法通过光学手段观察。利用当时已了解较多的热力学定律，他们得出结论：原子的直径大约为 1x10^(-8) 厘米。

*   1861 年，苏格兰物理学家兼数学家詹姆斯·克拉克·麦克斯韦发表了他著名的描述电场和磁场的方程组的早期形式。这些方程构成了经典场论（也称为电动力学）的基础。虽然这是一组重要的方程，但后来被证明是通过量子力学发展起来的理论的近似。

*   1888 年，一位名叫约翰内斯·里德伯的瑞典物理学家开发了一个公式，该公式与观测到的碱金属光谱线波长相符。他的公式中引入了一个称为里德伯常数的常数，该常数使其公式能够非常精确地校准到观测到的谱线。

*   1899 年，新西兰物理学家欧内斯特·卢瑟福通过发现原子核，推翻了汤姆逊的葡萄干布丁模型。他通过用带正电的粒子（他称之为 α 粒子）照射一层薄金箔做到了这一点。他发现大多数 α 粒子直接穿过了金箔，而有些则被弹了回来。这使他想到，原子的大部分是空的空间，一个带正电的原子核被微小的带负电的电子包围。他预言了中子的存在，但从未发现它。他认为电子像行星绕太阳运行一样，在随机的圆形轨道上绕原子核旋转。卢瑟福的模型被称为行星模型。我们现在知道这个模型过于简单；实际情况要复杂得多。

*   1900 年 12 月 14 日，德国物理学家马克斯·普朗克提出了他的黑体辐射理论，这在此前一直困扰着科学家们。普朗克方程（你将在第 12 章中看到更多内容）描述了光和其他形式电磁辐射的功率谱。它基于这样一个观点：光并非像麦克斯韦所断言的那样是连续的，而是由光子组成的，光子是独立的能量包，具有粒子和波的双重特性。你很快就会看到，光子是由电子改变其能量状态产生的。



*   2013 年，希格斯玻色子（又称希格斯粒子，或简称希格斯粒子）在瑞士日内瓦附近的欧洲核子研究中心（CERN）被发现。人们认为希格斯粒子赋予了其他粒子质量。

如今，我们对原子的理解到了哪一步？目前，我们停留在标准模型上。尽管它运行良好，与实验结果高度吻合，但仍未能解答所有问题。有时它还会得出奇怪的结果。它似乎有点过于复杂、过于脆弱、过于拼凑。即使你不是专业的粒子物理学家，也能感觉到它似乎不太对劲。

许多物理学家并不完全接受标准模型是最终答案。因对量子力学和量子电动力学做出贡献而闻名的诺贝尔物理学奖得主保罗·狄拉克曾说过：“**我们尚未解决这个问题**。”另一方面，圈量子引力理论的创始人之一卡洛·罗韦利则这样评价标准模型：“**它可能不太优雅，但确实有效。也许是我们还没有学会从正确的角度去看待它。**”

尽管这个主题引人入胜，但我们无需担心标准模型的细节。我们只需要关注原子在产生光、热及其他形式的电磁辐射时所扮演的角色，而这归根结底是要理解电子、它的能态，以及它在光子产生过程中的作用。

1925 年，埃尔温·薛定谔针对物质-波二象性中的波动性，推导出了一个偏微分方程，该方程描述了一个波函数，这个波函数是所有原子粒子波动性的核心。这个方程是量子力学的基本假设，在我们理解电子及所有原子粒子的发展过程中发挥了核心作用。

他的方程基于这样一个概念：电子实际上是环绕原子核的驻物质波。想象一根钢琴弦：最低的谐波，即琴弦的基本固有频率，具有最长的波长。现在，想象一根原子尺度的钢琴弦缠绕在原子核上。它的基波将模拟最低频率，即其能量的基态。基波具有最低的能量。更高的振动谐波对应于钢琴弦上更高的音符，如果将其缠绕在原子核上，则会模拟更高的能级。只有波长正确的波才能均匀地环绕原子核。这意味着谐波，以及能级，只能取离散值。

薛定谔的波不像钢琴弦那样的弦，而是环绕原子核的三维波。他的波动方程的解，称为本征函数，定义了这些驻波。该方程有不止一个解，因此可能存在不止一个本征函数。每一个都定义了一个**量子态**。这些波处于持续运动中，因此我们无法说出电子在任何特定时刻的位置。我们所能确定的，只是它在某个特定时间出现在某个特定地点的*概率*。

薛定谔关于电子以波的形式存在的提议，后来被马克斯·玻恩解释为概率幅，其平方等于概率密度。这引出了**概率云**这个术语。这并不是说电子是一朵云；而是说，在空间中某个特定点找到电子的概率，在图像上看起来像一朵云。我们无法确切地说出电子在任何一个特定瞬间位于那朵云中的哪个位置。我们只能说它就在云里的某个地方。

图 11-1 显示了一个氢原子及其原子核（红色）。在这张图中，原子核被描绘得比实际大得多。环绕它的是它的一个电子，在其最低能态（称为*基态*）的概率云（灰色）内运动。这被称为 **1s** 轨道，“s”表示它是球形的，“1”表示它处于第一个且最低的能态。电子就生活在这个概率云中。它大约有 90% 的时间会待在这里，大部分时间更靠近原子核。颜色较深的区域是电子最常出现的地方；也就是说，在深色区域找到它的概率，比在远离原子核的浅色阴影区域更高。这是有道理的，因为原子核带正电荷，而电子带负电荷，所以它们相互吸引。清单 11-1 中的代码绘制了图 11-1。

![](img/456962_2_En_11_Fig1_HTML.jpg)

一张 1s 轨道图，具有圆形结构，深色电子层，中心是不同颜色的原子核。

图 11-1
一个氢原子，其电子处于 1s 能态，称为基态，即最低能态。

```
#----------------------------------program 1s orbital
import numpy as np
import matplotlib.pyplot as plt
plt.axis([-75,75,-50,50])
plt.axis('off')
plt.grid(False)
plt.scatter(0,0,s=25,color='r') #-------nucleus
r1=3
r2=16
dr=1
phi1=0
phi2=360.*np.pi/180.
dphi=2.*np.pi/180.
for r in np.arange(r1,r2,dr):
for phi in np.arange(phi1,phi2,dphi):
x=r*np.cos(phi)
y=r*np.sin(phi)
clr=(r-r1)/(r2-r1) #intensity decreases linearly
#from the nucleus
plt.scatter(x,y,s=5,color=(clr,clr,clr))
plt.text(20,20,'1s orbital')
plt.show()
Listing 11-1
Program 1s orbital
```

在清单 11-1 中，`scatter()` 函数里的 r、g、b 颜色与变量 CLR 等比例混合。当 r=r1 时，它们都为零，显示为黑色；当它们都等于 1 时，则显示为白色。（参见第 1 章关于颜色混合的部分。）图中显示的概率分布是从原子核开始线性变化的。这里为了图示效果而如此描绘。

图 11-2 显示了下一个更高能态的轨道。这是 2s 能级，意味着它是球形的，并且处于第二能级。它比 1s 态延伸得更远离原子核。注意它仍然是球形的，如标签中的“s”所示，但由于能量更高，它离原子核更远。这张图由清单 11-2 绘制。

![](img/456962_2_En_11_Fig2_HTML.jpg)

一张 2s 轨道图，具有大型圆形结构，深色电子层，中心是不同颜色的原子核。

图 11-2
一个带有一个 2s 能量电子的氢原子。它与 1s 轨道相似，但由于能量更高，其概率云更大。生成此图的清单与清单 11-1 类似，只是 CLR 的定义不同；概率云外缘的半径增大了。

还存在 3s、4s 以及更高的球形电子态，每个都对应着越来越高的能级。电子离原子核越远，其能量就越高。打个比方，一块离地面 10 英尺的砖头，比一块 2 英尺高的砖头具有更多的势能。将一块砖头提升到 10 英尺高需要能量。正如你将看到的，在我们的原子中，如果我们把电子想象成一块砖头，那么提升其能量所需的能量将由撞击的光子提供。



重要的是要认识到，如图 11-1、11-2 和 11-3 所示的能态概率云*并非*电子；它是一个可用的能态，即一个轨道概率云。它仅仅显示了如果电子占据该能态，最有可能在何处找到它。这些不同的概率云展示了当电子能量升高时，可供其占据的能态。

如果我们从能层的角度来思考，第一层有一个可用的能态，即 1s 轨道，如图 11-1 所示。第二层有四个：2s 轨道如图 11-2 所示，再加上三个（x, y, z）p 轨道，如图 11-3 所示（如果我们把未显示的 z 轴轨道也算在内的话）。这并不意味着氢原子的唯一电子会同时占据所有四个可能的轨道；它仅仅意味着，如果电子具有适当的能量，这四个轨道对它来说是*可用*的。如果处于 1s 基态的电子获得了足够的额外能量，它可能会跃迁到 2s 轨道*或*三个 p 轨道之一。这就像你入住一家酒店，二楼有四个空房间，而你只需要其中一个。

你可能会问，一个电子有多少个可用的能级？答案是：理论上没有限制。当然，这并不意味着氢原子中可以存在无限多个电子。我们讨论的是，如果氢原子的唯一电子被推升到更高的能级，它*可能*占据的*可能*能态。实际上，如果电子获得足够能量，它可能会脱离其宿主原子核。如图 11-5 所示，这被称为逸出能，并由此产生了光电效应。

我们可能会认为各能态之间的能级差是相等的，但事实并非如此。在低能级，电子唯一可用的轨道是 1s 态，即基态。随着其能量增加，2s、3s、4s 以及更高的球形轨道变得可用。但在第二能级，p 轨道也变得可用。图 11-3 展示了两个第二能级的 p 轨道，简写为 2p（2 表示能级，p 表示构型）。

![](img/456962_2_En_11_Fig3_HTML.jpg)

一个 2p 轨道的示意图，具有花朵状结构，四个深色花瓣代表电子分布在四个方向，原子核位于中心，颜色不同。

图 11-3

由代码清单 11-2 生成的 px 和 py 轨道。两者都是 2p 轨道，表示它们处于第二能级且为 p 构型。在此能级上还有一个 pz 轨道可用，但未显示。此图由代码清单 11-2 生成。

```
#--------------------------------------------2p orbitals
import numpy as np
import matplotlib.pyplot as plt
plt.axis([-75,75,50,-50])
plt.axis('off')
plt.grid(False)
plt.scatter(0,0,s=40,color='r') #---------------nucleus
#----------------------------------------bottom orbital
a=4.
b=15.
xp1=-a
xp2=a
dx=.2
for xp in np.arange(xp2,xp1,-dx):
yp1=b*(1-xp**2./a**2.)**.5
yp2=-yp1
for yp in np.arange(yp2,yp1,dx):
clr=1-(-yp+b+4)/(2*b+4)
plt.scatter(xp,yp+b+5,s=60,color=(clr,clr,clr))
#-------------------------------------------top orbital
a=4.
b=15.
xp1=-a
xp2=a
dx=.2
for xp in np.arange(xp2,xp1,-dx):
yp1=b*(1-xp**2./a**2.)**.5
yp2=-yp1
for yp in np.arange(yp2,yp1,dx):
cl=1-(yp+b+4)/(2*b+4)
plt.scatter(xp,yp-b-5,s=60,color=(cl,cl,cl))
#------------------------------------------left orbital
a=15.
b=4.
xp1=-a
xp2=a
dx=.2
for xp in np.arange(xp1,xp2,dx):
yp1=b*(1-xp**2./a**2.)**.5
yp2=-yp1
for yp in np.arange(yp1,yp2,-dx):
clr=1-(xp+a+4.)/(2.*a+4.)
plt.scatter(xp-a-5.,yp,s=60,color=(clr,clr,clr,clr))
#--------------------------------------right orbital
a=15.
b=4.
xp1=-a
xp2=a
dx=.2
for xp in np.arange(xp2,xp1,-dx):
yp1=b*(1-xp**2./a**2.)**.5
yp2=-yp1
for yp in np.arange(yp2,yp1,dx):
clr=(xp+a+4.)/(2.*a+4.)
plt.scatter(xp+a+5.,yp,s=60,color=(clr,clr,clr))
#------------------------------------------------axes
plt.arrow(37,0,10,0)
plt.arrow(0,37,0,10)
plt.text(42,-3,'x')
plt.text(3,43,'y')
plt.text(20,-30,'2p orbitals')
plt.show()
Listing 11-2
Program 2p Orbital
```

pz 轨道可以与 py 和 px 轨道同时存在。它们会沿 z 轴排列，但在图中未显示。电子首先流入能量最低、最靠近原子核的轨道。然后，随着能量增加，它们再填充更高的轨道。

这里展示的轨道被称为*主量子数*，用字母 n 表示。还有其他轨道：*轨道角动量*，l，以及*磁量子数*，m。它们都有各自的能态，并且当电子从一个能态跃迁到较低能态时，会释放出一个光子。

随着能级的增加，轨道构型会迅速变得非常复杂。在处理多原子分子时，情况会更加复杂。这里要强调的主要几点是：电子被描绘成概率云或能态；云本身不是电子，只是概率云，并且这些云随着能量增加而呈现不同形状；各能态之间的差值不是恒定的，而是随能量增加而减小，如图 11-5 所示。

绕原子核运行的电子数量始终是整数（即 1, 2, 3, ...）。电子可以在能态之间跃迁。如果某个已有的电子被一个光子撞击，它可能会跃迁到下一个能态，同时入射光子被湮灭，其能量用于将现有电子推升到更高的能级，如图 11-4 (b)所示，这符合能量守恒原理。

电子的能态既可以升高也可以降低。当一个电子跃迁到较低能态时，它会发射一个光子，该光子的能量等于电子原先所处能级与跃迁后能级之间的差值。参见代码清单 11-3。如图 11-4 (a)所示。

![](img/456962_2_En_11_Fig4_HTML.jpg)

两个标记为 A 和 B 的示意图，各有 6 条水平线。在两个图中，线条在起始处排列较紧密，然后逐渐间隔增大。两个图中，在第四和第五条线上都有颜色渐变的点，并带有表示 n+1 和 n 的箭头符号。

图 11-4



在图(a)中，一个电子跃迁到较低能级并发射出一个光子。电子损失的能量转移到了发射出的光子中。在图(b)中，一个入射光子撞击电子，将其提升到下一个更高能级。光子的能量转移给了电子，而光子本身则被湮灭。

```
#----------------------------------程序模拟光子发射(a)与吸收(b)
import numpy as np
import matplotlib.pyplot as plt
plt.axis([-150,150,-100,100])
plt.axis('off')
plt.grid(False)
#------------------------------------------(a) 能级
plt.arrow(-100,66,75,0)
plt.arrow(-100,60,75,0)
plt.arrow(-100,50,75,0)
plt.arrow(-100,35,75,0)
plt.arrow(-100,15,75,0)
plt.arrow(-100,-15,75,0)
#------------------------------------------(b) 能级
plt.arrow(25,66,75,0)
plt.arrow(25,60,75,0)
plt.arrow(25,50,75,0)
plt.arrow(25,35,75,0)
plt.arrow(25,15,75,0)
plt.arrow(25,-15,75,0)
#---------------------(a) 电子下降一个能级
plt.scatter(-62.5,35,s=50,color='k')
plt.scatter(-62.5,35,s=40,color='white')
plt.scatter(-62.5,15,s=50,color='k')
plt.scatter(-62.5,15,s=40,color='b')
#-----------------------(b) 电子上升一个能级
plt.scatter(62.5,35,s=50,color='k')
plt.scatter(62.5,35,s=40,color='b')
plt.scatter(62.5,15,s=50,color='k')
plt.scatter(62.5,15,s=40,color='white')
#------------------------------------------箭头与标签
plt.scatter(-100,25,s=39,color='r')
plt.arrow(-100,25,-20,0,head_length=4,head_width=5,color='r')
plt.scatter(100+15,25,s=39,color='r')
plt.arrow(100+15,25,-20,0,head_length=4,head_width=5,color='r')
plt.text(-10,35,'n+1')
plt.text(-4,15,'n')
plt.arrow(-62.5,30,0,-7,head_length=4,head_width=5,color='r')
plt.arrow(62.5,17,0,7,head_length=6,head_width=5,color='r')
plt.text(-69,-50,'(a)')
plt.text(59,-50,'(b)')
plt.show()
清单 11-3
光子的发射与吸收
```

图 11-4 由清单 11-3 绘制。该清单应易于理解。不过，有一个特点值得注意。表示电子初始状态的空心白色圆圈是通过先绘制一个黑色的`scatter()`点，然后在其上覆盖一个直径稍小的白色点来实现的。这会在白色点周围留下一个黑色环。在第 1 章中，你了解到新点会覆盖旧点，因此这是一种在白色背景下显示白色点的简便方法。

电子只能占据某些称为*定态*的稳定轨道。每个轨道都有一个与之相关的能量，称为其*能态*。最低的能态是*基态*。当电子的能量高于基态时，称其处于激发态。当一个电子从能量为 En 的能态 n 跃迁到能量为 En-1 的较低能态 n-1 时，它会发射出一个能量量子ΔE=En-En-1，该能量等于两个能态的能量差。这个能量包成为一个光子，并以电磁能量单位的形式从原子中发射出来。如图 11-4(a)所示。这一现象由马克斯·普朗克于 1900 年以及爱因斯坦于 1905 年预见。相反，当一个电子被一个具有恰好正确能量的光子撞击时，它会跃迁到更高的能态，如图 11-4(b)所示。

能量守恒要求发射出的光子的能量必须等于电子从一个能态跃迁到另一个能态时能量的变化。相反，当被光子撞击时，电子能量的增加等于入射光子的能量，而该光子在此过程中被湮灭。根据爱因斯坦通过著名方程 E=Mc²建立的质能等价关系，撞击光子的质量 M 被转化为将电子提升到下一个能级所需的能量。

有时，电子可能会被一个光子猛烈撞击，从而被推至*逸出能*以上。这可能导致电子从其宿主原子核中挣脱。在这种情况下，电子的多余能量转化为动能，迫使其飞离宿主原子核。这就产生了光电效应。

电子的能级并非均匀分布。如图 11-5 所示，在较高能量处，能级间距变得更小。这是因为能量之间的关系由下式给出：

![$$ {\mathrm{E}}_{\mathrm{n}}=\frac{{\mathrm{E}}_{\mathrm{n}=1}}{{\mathrm{n}}²} $$](img/456962_2_En_11_Chapter_TeX_Equ1.png)

(11-1)

其中 E[n=1] = -13.6，即基态。因此我们得到以下数据：

| 量子数 |   | 能量 |
| --- | --- | --- |
| 1 | E[1] = -13.6/1 | -13.6 |
| 2 | E[2] = -13.6/4 | -3.4 |
| 3 | E[3] = -13.6/9 | -1.5 |
| 4 | E[4] = -13.6/16 | -.85 |
| 6 | E[5] = -13.6/25 | -.54 |

例如，你可以看到，一个电子从能态 3 跃迁到能态 2 所产生的光子能量为(-1.5)-(-3.4) = 1.9 eV，其中 1 eV（电子伏特）等于

6x10^(-19) J                     (11-2)

该方程基于约翰内斯·里德伯于 1888 年和尼尔斯·玻尔的工作。

![](img/456962_2_En_11_Fig5_HTML.jpg)

一张图表绘制了逸出能和氢电子基态的虚线和实线，y 轴范围在 0 到-15 之间，x 轴范围在 0 到 80 之间。基态线在 y 轴上分别对应 n=5、4、3、2、1 的值，位于-0.54、-0.85、-1.51、-3.4 和-13.6 处。

图 11-5

氢原子电子的能级图，显示了基态和逸出能。该图由清单 11-4 生成。

```
#-----------------------------------------------------图 11-6
import numpy as np
import matplotlib.pyplot as plt
plt.axis([0,100,-20,10])
plt.axis('on')
plt.grid(True)
#-------------------------------------------氢原子基态
plt.arrow(20,-13.6,60,0)
#--------------------------------------------较高能态
plt.arrow(25,-3.4,55,0)
plt.arrow(30,-1.511,50,0)
plt.arrow(35,-.85,45,0)
plt.arrow(40,-.544,40,0)
plt.arrow(45,-.378,35,0)
plt.arrow(50,-.278,30,0)
plt.text(82,-13.6,'-13.6   n=1')
plt.text(82,-3.4,'-3.4     n=2')
plt.text(82,-1.51,'-1.51   n=3')
plt.text(82,1.,'  -.85   n=4')
plt.text(82,2.5,'  -.54   n=5')
plt.arrow(80,2.3,2,0)
plt.arrow(80,2.3,-10,-2.3)
plt.text(23,-13,'    氢电子基态')
plt.arrow(0,0,40,0,color='b',linewidth=2,linestyle=':')
plt.text(8,.6,'逸出能')
#---------------------------------------------------------边框
plt.plot([0,0],[-20,10],linewidth=3,color='k')
plt.plot([0,100],[10,10],linewidth=3,color='k')
plt.plot([100,100],[10,-20],linewidth=3,color='k')
plt.plot([100,0],[-20,-20],linewidth=3,color='k')
plt.show()
清单 11-4
氢原子电子的能量
```

那么发射出的光子的频率呢？这决定了我们看到的可见光的颜色，以及我们看不到的“颜色”，如紫外线和红外线。我们可以计算电子从一个能级跃迁到另一个能级时发射出的光子的波长（等效于频率），公式如下：

![$$ v=\frac{\Delta E}{h} $$](img/456962_2_En_11_Chapter_TeX_Equ2.png)

(11-3)

其中 h 是普朗克常数。

波长的单位通常是纳米（1 nm = 10^(−9) m）。因此，你可以看到光子的能量取决于电子从一个能态跃迁到另一个能态时释放的能量。当然，这是能量守恒原理的结果。你还可以看到，发射出的光子的波长（或频率）也取决于电子的能量下降值。



## 总结

你已经了解了氢原子、原子结构以及光子是如何产生的，还有光子能量的来源及其频率。你还看到了如何使用 Python 图形来生成电子概率云的图像。你大概能猜到这一切将引向何方。在第 12 章中，你将看到太阳因其数量庞大的氢原子和电子能态变化而发射出的光子，是如何产生照射地球的太阳能的。

# 12. 演示：太阳

本章演示了如何使用 Python 绘制并标注代表数学函数的曲线。我们的关注焦点将是太阳。我们将绘制马克斯·普朗克的辐射光谱，用它来表示太阳发出的能谱。然后，我们将计算太阳的总功率输出以及到达地球的能量，这个量被称为*太阳常数*。本节涉及的科学方面相当有趣，其发展历史也同样引人入胜。从 Python 编程的角度来看，主要收获是了解如何使用 Python 设置绘图、执行数值积分、显示数值数据，以及在图表上添加标签和注释。此外，你还会学到一些关于太阳物理的有趣知识。本章大部分内容都与光子有关，这在第 11 章中已经讨论过。本章中的所有插图均使用 Python 生成。

## 地日模型

清单 12-1 用于生成图 12-1。

```
"""
EARTHSUN
"""
import matplotlib.pyplot as plt
import numpy as np
from math import radians, sin, cos, sqrt
plt.axis([-100,150,-100,150])
plt.grid(False)
plt.axis('off')
sfx=2.5/3.8
#———————————————————————background
for x in range(-100,150,2):
for y in range(-100,150,2):
plt.scatter(x,y,s=40,color='midnightblue')
phimin=0.
phimax=2.*np.pi
dphi=phimax/100.
rs=40.
re=20.
ys=15.
ye=2.
xos=50.
yos=0.
zos=0.
#———————————————————Sun's core
plt.scatter(xos,yos,s=4300,color='yellow')
#———————————————————Sun horizontals
rx=radians(20)
for ys in np.arange(-rs,rs,5):
for phi in np.arange(phimin,phimax,dphi):
rp=np.sqrt(rs*rs-ys*ys)
xp=rp*np.sin(phi)
yp=ys
zp=rp*np.cos(phi)
px=xos +sfx*xp*1\. +yp*0\. +zp*0.
py=yos +xp*0\. +yp*np.cos(rx) -zp*np.sin(rx)
pz=zos +xp*0\. +yp*np.sin(rx) +zp*np.cos(rx)
if pz > 0 :
plt.scatter(px,py,s=1,color='red')
#————————————————————Sun verticals
alphamin=0.
alphamax=2.*np.pi
dalpha=alphamax/30.
for alpha in np.arange(alphamin,alphamax,dalpha):
for phi in np.arange(phimin,phimax,dphi):
xp=rs*np.sin(phi)*np.sin(alpha)
yp=rs*np.cos(phi)
zp=rs*np.sin(phi)*np.cos(alpha)
px=xos +sfx*(xp*1\. +yp*0\. +zp*0.)
py=yos +xp*0\. +yp*np.cos(rx) -zp*np.sin(rx)
pz=zos +xp*0\. +yp*(np.sin(rx)) +zp*np.cos(rx)
if pz > 0 :
plt.scatter(px,py,s=1,color='red')
#——————————————————————Earth's clouds
xoe=-50.
yoe=20.
zoe=-10.
plt.scatter(xoe,yoe,s=800,color='white')
#———————————————————— Earth horizontals
rx=20.*np.pi/180.
dphi=phimax/100.
for ys in np.arange(-re,re,2):
for phi in np.arange(phimin,phimax,dphi):
rp=np.sqrt(re*re-ys*ys)
xp=rp*np.sin(phi)
yp=ys
zp=rp*np.cos(phi)
px=xoe +sfx*(+xp*1\. +yp*0\. +zp*0.)
py=yoe +xp*0\. +yp*np.cos(rx) -zp*np.sin(rx)
pz=zoe +xp*0\. +yp*(np.sin(rx)) +zp*np.cos(rx)
if pz > 0 :
plt.scatter(px,py,s=.1,color='#add8e6')
#—————————————————————Earth verticals
alphamin=0.
alphamax=2.*np.pi
dalpha=alphamax/30.
for alpha in np.arange(alphamin,alphamax,dalpha):
for phi in np.arange(phimin,phimax,dphi):
xp=re*np.sin(phi)*np.sin(alpha)
yp=re*np.cos(phi)
zp=re*np.sin(phi)*np.cos(alpha)
px=xoe +sfx*(xp*1\. +yp*0\. +zp*0.)
py=yoe +xp*0\. +yp*np.cos(rx) -zp*np.sin(rx)
pz=zoe +xp*0\. +yp*(np.sin(rx)) +zp*np.cos(rx)
if pz > 0 :
plt.scatter(px,py,s=.1,color='#add8e6')
plt.arrow(xos-rs*sfx-3,yos+2,xoe-(xos-rs*sfx)+re+3,yoe-yos-6.2,color='r',
head_length=4.,head_width=3.)
plt.text(-14,16,'1 AU',color='white')
plt.text(80,-29,'Sun',color='white')
plt.text(-84,10,'Earth',color='white')
#———————————————————————front orbit
deltamin=0.*np.pi/180.
deltamax=195.*np.pi/180.
ddelta=deltamax/60.
for delta in np.arange(deltamin,deltamax,ddelta):
r=108./sfx
xp=r*np.cos(delta)
yp=0.
zp=r*np.sin(delta)
px=xos +sfx*(xp*1\. +yp*0\. +zp*0.)
py=yos +xp*0\. +yp*np.cos(rx) -zp*np.sin(rx)
pz=zos +xp*0\. +yp*(np.sin(rx)) +zp*np.cos(rx)
plt.scatter(px,py,s=1,color='white')
#———————————————————————back orbit
deltamin=220.*np.pi/180.
deltamax=360.*np.pi/180.
for delta in np.arange(deltamin,deltamax,ddelta):
r=108./sfx
xp=r*np.cos(delta)
yp=0.
zp=r*np.sin(delta)
px=xos +sfx*xp*1\. +yp*0\. +zp*0.
py=yos +xp*0\. +yp*np.cos(rx) -zp*np.sin(rx)
pz=zos +xp*0\. +yp*(np.sin(rx)) +zp*np.cos(rx)
plt.scatter(px,py,s=1,color='white')
#———————————————————Ap disc
xoc=xoe+re*sfx
yoc=yoe-2.5
zoc=zoe
rc=.83*re
phi1=0
phi2=2*np.pi
dphi=(phi2-phi1)/200
ry=-25*np.pi/180
for phi in np.arange(phi1,phi2,dphi):
xc=xoc
yc=rc*np.sin(phi)
zc=rc*np.cos(phi)
px=xoc+zc*np.sin(ry)
py=yoc+yc
pz=zoc+zc*np.cos(ry)
plt.scatter(px,py,s=.03 ,color='white')
plt.scatter(xoe+re*sfx,yoe-2,s=6,color='white')
plt.arrow(-20,60,(xoe+re*sfx)+24,(yoe+re/2)-60-2,color='white',
linewidth=.5,head_width=2.,head_length=3)
plt.text(-18,60,'Ap',color='white')
plt.show()
清单 12-1
程序 EARTHSUN
```

![](img/456962_2_En_12_Fig1_HTML.jpg)

地球绕太阳运行的示意图。地球表面朝向太阳的圆形圆盘 Ap 上一点到太阳的距离为 1 个天文单位。

图 12-1

由清单 12-1 生成的地日模型。AU，即地球到太阳的距离，被称为天文单位。Ap 是一个假想的圆形圆盘，其直径与地球相同。它用于确定地球接收到的太阳能量。



## 关于太阳的事实

太阳的直径约为 1392×10³公里，即约 86.5 万英里。相比之下，地球的平均直径为 12,742 公里（7,918 英里），约为太阳的 109 分之一。我们使用*平均直径*这一术语，是因为地球并非完美的球体。由于地球绕其自转轴旋转产生的离心力，地球从北极到南极略微扁平。这使得赤道直径为 12,756 公里（7,926 英里），而极地直径为 12,714 公里（7,898 英里）。从体积上看，太阳比地球大 1,303,782 倍。

太阳距离地球约 9300 万英里，如图 12-1 所示。以光速（约每秒 18.6 万英里）计算，太阳发出的辐射大约需要 500 秒（即 8 分钟）才能到达地球。

太阳是一颗恒星，但它并非宇宙中最大的恒星。红巨星的直径是太阳的 10 到 40 倍。也存在大小仅为太阳十分之一的恒星。如果太阳是空心的，我们可以在其中容纳 6400 万个月球。

我们的太阳以及其他恒星，主要由氢组成。太阳中含有大量的氢：约 4.4 乘以 10 的 30 次方磅。氢是元素周期表中最轻的元素，也是宇宙中最丰富的化学物质。大多数活跃的恒星，如我们的太阳，主要由等离子态的氢组成。等离子体是宇宙中最常见的物质形态之一，它是一种奇特的电中性介质，由未束缚的正负带电粒子在汤状混合物中旋转搅动而成。

太阳的中心是一个等离子体核心。这是由周围氢气的引力作用产生的巨大压力造成的，这种引力将物质向内拉向中心。在核心深处，温度高达约 1500 万开尔文甚至更高，压力比地球表面大一百万倍，每秒钟有 6 亿吨等离子体通过多步质子-质子聚变链式反应转化为氦，同时产生氦以及巨大的热量和能量。核心从中心向外延伸，约占太阳半径的 25%。在太阳表面，温度约为 5800 开尔文。

核心内的巨大热量使粒子发射出光子。每个光子在被另一个分子吸收之前，只能传播很短的距离（约一微米）。这会导致该分子能量增加，从而激发另一个光子的释放，以此类推。当光子迁移到距离太阳表面约 20%的位置时，剩余的路程主要通过对流传输。原始光子需要经过大约 10 万年的发射与吸收过程，才能迁移到太阳表面，在那里逃逸并最终辐射到太空中。

太阳的辐射并非恒定不变。太阳耀斑可能发生，它会向太空喷射出由电子、离子和原子组成的云团。一次爆发释放的能量约为 1600 亿兆吨 TNT 当量。这些云团可能在一两天后到达地球，干扰无线电和电视传输，并且一些人认为，它们还会导致全球变暖和气候变化。

## 光子与太阳

太阳与所有辐射体一样，以光子的形式发射电磁能。我们知道，光子以不同的频率（或等效地，以不同的波长）发射——波长与频率成反比，如公式所示：

![$$ \lambda =\frac{s_m}{v} $$](img/456962_2_En_12_Chapter_TeX_Equ1.png)

(12-1)

其中 *λ* 是波长，s[*m*] 是介质中的光速，ν 是在该介质中传播的波的频率。由于我们主要关注光在真空中传播（即从太阳到地球），因此 *s*[*m*]=c，其中 c 是真空中的光速，公式 12-1 因此变为：

![$$ \lambda =\frac{c}{v} $$](img/456962_2_En_12_Chapter_TeX_Equ2.png)

(12-2)

像太阳功率这样的函数，当在一系列频率或波长上表示时，被称为*频谱*。对于电磁辐射，我们主要关心不同频率（或等效地，不同波长）下的光功率。这被称为*功率谱*。一个例子是图 12-2 中所示的曲线，其中*功率谱密度*（通常简称为*功率谱*）S(*λ*) 相对于波长 *λ* 绘制。该曲线源自公式 12-3。

![](img/456962_2_En_12_Fig2_HTML.jpg)

S(λ) 相对于波长的折线图，展示了马克斯·普朗克的太阳光谱。它绘制了一条右偏的钟形曲线。峰值附近 0.390 至 0.700 之间的垂直区域标记为可见光，其左侧为紫外线，右侧为长波红外线。发射率 = 0.984。

图 12-2

由程序清单 12-3 的 PLANCKSSOLARSPECTRUM 程序生成的马克斯·普朗克太阳光谱

太阳发射的大部分频率，范围从高频、短波长的紫外线（UV）到低频、长波长的红外线，都是我们人眼不可见的。我们只能看到光谱中很小的一部分，幸运的是，这部分恰好位于太阳发射功率谱的峰值附近。这一定让我们的狩猎采集祖先感到高兴，因为它使他们能够在一天中更早和更晚的时间进行狩猎和采集。虽然我们可以将此归功于太阳功率谱的形状，但这同样是我们眼睛生物学特征的结果。如果我们相信查尔斯·达尔文，那么眼睛很可能通过自然选择进化而来，以在太阳最大功率输出附近的频率上达到最佳状态。我们的眼睛还进化出了将不同频率视为不同颜色的能力。唯一无法看到颜色的动物是一种叫做鳐鱼的鱼类，这是一种生活在海底的扁平鱼类。这是因为它的眼睛里没有视锥细胞。



## 马克斯·普朗克的黑体辐射

如你所见，光就是光子。但光子究竟是什么？我们知道，光子是电磁能量的量子化形式。然而在 19 世纪末，这仍是一个未解之谜。当时有许多尝试，试图解释受热材料发出的光谱。例如，当我们加热一根铁棍时，起初看不到任何颜色变化，但当达到一定温度后，我们就能观察到它发出一系列颜色的光：暗红、亮红、橙、黄、白、蓝，最后是紫。这些颜色对应着物体发出的不同频率的电磁辐射。早期解释这一现象的尝试，都基于当时被称为麦克斯韦方程组的经典理论。该理论描述了一个电磁场，其中电磁能量被假定为平滑的连续体。尽管尝试众多，这种方法始终无法解释实际观测到的现象。

当时许多科学家都为此问题所困扰。随后在 1900 年，德国物理学家马克斯·普朗克给一位同事寄了一张明信片。他在明信片背面写了一个能精确描述该光谱的方程。普朗克的突破在于，他假设电磁场并非能量的连续体，这与当时的主流理论相悖。相反，他猜想电磁能量是以离散的“包”的形式存在，而非像麦克斯韦方程组所假设的那样是连续场。这一假设引出了他的突破性公式，如方程 12-3 所示。他于 1900 年 12 月 14 日向德国物理学会提出了这一想法，这一天后来被称为量子力学的诞生之日。他的方程被称为*黑体辐射公式*。稍后你将看到更多相关内容。

1901 年，普朗克在《物理学年鉴》上发表了一篇文章，阐述了他的研究成果。他在文中假设，电磁能量只能以离散的能量包的形式从太阳或热铁棍等源中释放，而非以连续波的形式。由于已知光具有波动特性，阿尔伯特·爱因斯坦在 1905 年扩展了这一观点，提出普朗克的离散“包”只能以离散的“*波*包”形式存在。他将这种包称为*Lichtquant*，即“光量子”。后来在 1928 年，阿瑟·康普顿使用了“光子”一词，该词源于希腊语中表示“光”的单词*Phos*。Phos 也是希腊神话中金星之神的名字，金星是清晨太阳升起使其暗淡之前，天空中最为明亮的行星。卡斯特将军的美洲原住民侦察兵称他为“*晨星之子*”，这很可能是因为他偏爱在日出时发动攻击，而此时金星仍在清晨的天空中清晰可见。

普朗克还假设，波包的来源是受热激发的电荷，每个电荷都会以特定频率发射一个电磁能量包，即一个光子。在相同频率下发射光子的电荷越多，该频率下发射光的功率就越大。他进一步提出理论，认为波包的能量只能存在于特定的固定能级或状态中。

光子从何而来？原子有一个原子核，周围环绕着电子。电子存在于离散的能量状态中。当电子因某种原因跃迁到能量较低的状态时，原子就会发射一个光子。根据能量守恒定律，电子状态改变导致原子损失的能量，就表现为光子能量的发射。

回到 1900 年，普朗克写在明信片背面的方程，用于预测黑体发出的光功率谱 S(*λ*)，如下所示：

![$$ S\left(\lambda \right)=\frac{2\pi {c}²h}{\lambda⁵}\frac{\varepsilon }{e^{\frac{hc}{\lambda kT}}-1}\kern1em J/s/{m}³=W/{m}³ $$](img/456962_2_En_12_Chapter_TeX_Equ3.png)

(12-3)

其中，c 是光速（m/s），h 是普朗克常数（J·s），*λ* 是波长（m），k 是玻尔兹曼常数（J/K），T 是温度（K），*ε* 是辐射体表面的发射率。*ϵ* 本质上是衡量表面辐射能力有效性的指标，其取值范围为 0 到 1。可以想象，这个方程的推导背后凝聚了大量的思考。

在过去的一百多年里，这个关系式经受住了时间的考验，并能给出非常精确的结果。如图 12-2 所示，它通常被称为*普朗克黑体辐射公式*。该公式同样适用于所有辐射体，包括太阳。尽管太阳看起来*不像*一个黑体，但就其辐射特性而言，它的行为就像一个黑体——一个温度极高的黑体。打个比方，你可以把太阳想象成一个温度极高（约 5800*°*K）、发出耀眼光芒的黑色炉子。

图 12-2 显示了由方程 12-3 预测的太阳输出光谱（红色曲线）。这被称为功率谱密度，或简称为功率谱。曲线上的每个点都给出了对应波长*λ*处的功率密度 S(*λ*)。图 12-2 中显示的绿色波段将在后面解释。



## 太阳的总功率输出

图 12-2 中展示的量 S(*λ*) 是一个*功率密度*。什么是*功率密度*？它与简单的功率有何不同？请注意，在公式 12-3 中，S(*λ*) 的单位是每立方米体积的功率。这些是密度的单位。你可以将这个“密度”类比为质量密度，其单位是每立方米体积的质量。对于 S(*λ*)，你处理的是功率密度 J/s/m³ = W/m³。

公式 12-3 中，使得该功率谱类似于太阳输出（而非任何其他黑体）的特征是温度 T。对于太阳，T 约为 5800*°*K。要获得太阳在带宽 *λ*[1] 到 *λ*[2] 上发射的功率 P(*λ*)，需要对该波段内的 S(*λ*) 进行求和。在微积分中，这相当于对 S 相对于 *λ* 进行积分，也就是求 S(*λ*) 曲线在这两个界限之间的面积。

![$$ {P}_{\lambda_1\to {\lambda}_2}=\int_{\lambda_1}^{\lambda_2}S\left(\lambda \right) d\lambda J/s/{m}²=W/{m}² $$](img/456962_2_En_12_Chapter_TeX_Equ4.png)

(12-4)

结合公式 12-3，上式变为

![$$ {P}_{\lambda_1\to {\lambda}_2}=2\pi {c}²h\int_{\lambda_1}^{\lambda_2}\frac{\lambda^{-5}\varepsilon }{e^{\frac{hc}{\lambda kT}}-1} d\lambda J/s/{m}²=W/{m}² $$](img/456962_2_En_12_Chapter_TeX_Equ5.png)

(12-5)

公式 12-5 给出了太阳在带宽 *λ*[1] 到 *λ*[2] 上发射的功率。它等于 S(*λ*) 乘以该范围内无穷小的带宽 d*λ* 的积分。换句话说，如果你在 S(*λ*) 曲线上选取一点（如图 12-3 所示），将其乘以 d*λ*，然后将从 *λ*[1] 到 *λ*[2] 的所有这些值求和（积分），你就得到了该波段 *λ*[1] 到 *λ*[2] 内波长发射的总电磁功率。这就是 S(*λ*) 曲线下从 *λ*[1] 到 *λ*[2] 的面积。

要获得整个太阳光谱产生的功率，你需要对公式 12-5 从 *λ*=0 到 *λ*=*∞* 的波长进行积分。对于那些希望从数学上对公式 12-5 进行积分的人，我在附录 B：普朗克辐射定律和斯特藩-玻尔兹曼方程中展示了如何操作。斯特藩-玻尔兹曼方程是对普朗克方程（12-3）从零到无穷大积分的闭式解。积分就是求 S(*λ*) 曲线下的面积。

为了进行数值积分，将无穷小的波段 d*λ* 替换为有限宽度的小波段 Δ*λ*，并将积分替换为求和，如下所示：

![$$ P\left(\lambda \right)=2\pi {c}²h\sum \limits_{i=1}^{i=N}\frac{1}{\lambda_i⁵}\frac{\varepsilon }{e^{\frac{hc}{\lambda_i kT}}-1}\Delta \lambda \kern1.33em J/s/{m}²=W/{m}² $$](img/456962_2_En_12_Chapter_TeX_Equ6.png)

(12-6)

其中 i 指的是以 *λ*[*i*] 为中心的第 i^(*th*) 个波段，N 是 *λ*[*i*] 和 *λ*[*N*] 之间宽度为 Δ*λ* 的波段数量。图 12-3 中展示了一个典型的宽度为 Δ*λ* 的波段。为了说明，图中波段的宽度被夸大了。实际上，它应该看起来窄得多。

![](img/456962_2_En_12_Fig3_HTML.jpg)

S(λ) 相对于波长的折线图，展示了马克斯·普朗克太阳光谱的波段积分。它绘制了一条下凹的递减曲线。在 λ = 1.5 处有一个垂直波段，其 S(λ)Δλ = 1.164e+07 兆瓦/立方米。

图 12-3

在 λ[i]=1.5 处，跨度为 0.01 μm 的波段[i]发射的功率 S(λ)dλ 的数值积分（由代码清单 12-2 生成）

公式 12-6 是公式 12-5 的近似，因为它假设 S(*λ*) 的值在每个波段 Δ*λ* 的宽度上是恒定的。然而，如果 Δ*λ* 选择得足够小，曲线 S(*λ*[*i*] *−* Δ*λ /*2) → S(*λ*[*i*] + Δ*λ /*2) 可以用带宽 Δ*λ* 上的恒定值 S(*λ*[*i*]) 来近似，在这种情况下，结果可以非常精确。使用这种简单的积分方案，波段内的功率等于该波段的矩形面积。虽然你可以使用更复杂的积分方案，但这个方案简单、易于编程，并且足以满足我们的目的。

让我们计算小波段 Δ*λ* 内波长发射的功率 P(*λ*)。图 12-3 展示了图 12-2 中以 *λ*=1.5 um 为中心的波段的放大图。这可以被认为是公式 12-4 中的一个典型波段。代码清单 12-2 计算了该带宽内波长产生的功率。曲线 S(*λ*) 是根据公式 12-3 生成的。根据这种简化的积分方案，该波段产生的功率（即其矩形面积）由下式给出：

![$$ P\left(\lambda \right)=S\left(\lambda \right)\Delta \lambda \kern3em J/s/{m}²=W/{m}² $$](img/456962_2_En_12_Chapter_TeX_Equ7.png)

(12-7)

在绘制图 12-3 的代码清单 12-2 中，波段的面积是根据公式 12-7 计算的。Δ*λ* 的大小是任意的。在程序中，它是参数 `dla`，设置为 .01x10^(*−*6) 米或 .01 *μ*m。无论 Δ*λ* 是大是小，它发射的功率将是该带宽内波长辐射的功率。更宽的带宽将产生成比例更多的功率，更窄的则更少。稍后，当你对整个 S(*λ*) 曲线下的面积进行数值积分，以获得太阳在其整个光谱上辐射的总功率时，选择较小的 Δ*λ* 值将得到更精确的结果。

在图 12-3 中，该波段显示以 *λ*=1.5 um 为中心。根据程序计算，S 的对应值为 1.164x10⁷ MW/m³。带宽为 .01 *μ*m，等于 1.0x10^(*−*8) 米，该波段产生的功率为 (1.164x10⁷)x(1x10^(*−*8))=.1164 MW/m²，大约相当于一个小型发电厂的发电量。

请注意，S(*λ*) 的单位将与输入参数的单位一致：光速、普朗克常数、玻尔兹曼常数和波长 *λ*。这些参数的单位应相互一致。为避免混淆，在本文中，当计算公式 12-3 时，你将所有这些量保持在米的空间维度上。那么 S(*λ*) 的单位将是 (J/s)/m³，与 W/m³ 相同。如果需要在其他功率维度（如 kW 或 MW）输出结果，可以在评估 S(*λ*) 之后，通过将 S(*λ*)（以瓦特为单位）乘以 10^(*−*3) 得到千瓦，或乘以 10^(*−*6) 得到兆瓦来进行转换。在计算跨波段的发射功率时，该波段的宽度 Δ*λ* 也应以米为单位。例如，1.5*μ*m 应指定为 1.5x10^(*−*6)m。稍后为了显示或其他目的，从米转换回微米 *μ*m，可以通过将 *λ*（米）乘以 10^(+6) 来实现。这在代码清单 12-2 的 `plot s curve` 部分中的 `lag=la*10**6` 一行有展示。



在图 12-3 中，S[*i*] 的值为 1.164x10⁷ MW/m³。S(*λ*) 轴显示的值为 11.64 MW/m³x10^(*−*6)，这表明为了显示方便，已将 11.64 乘以了 10^(*−*6)。因此其实际值为 11.64x10^(+6)，这与程序计算出的数值相等。该值在图中显示为 1.164x10^(+7) MW/m³。

在生成图 12-3 的代码清单 12-2 中，`plot S curve` 部分求解了方程 12-3，其中波长 la 的取值范围是从 la=lamin 到 lamax，步长为 `dla`。代码中的注释追踪了 S 的单位演变过程。如方程 12-3 所示，当参数如**建立参数**部分所指定时，S 的单位最初为焦耳/秒每立方米（请记住 S(*λ*) 是一个密度）。由于每秒一焦耳定义为瓦特，因此单位是瓦特每立方米。这些单位被转换为兆瓦每立方米，然后进行缩放，以便以 (MW/m³)x10^(*−*6) 为单位绘制在纵轴上，变量名为 sg。10^(*−*6) 因子表示实际值已乘以该数值。接下来，绘制绿色波段，并显示温度和发射率的值。

S(*λ*) 在 *λ*=1.5 处的值通过方程 12-3 计算得出，转换为 MW/m³，然后乘以带宽 dl=.01x10^(*−*6) 得到 pl MW/m²，即该带宽内的功率。程序的其余部分用于显示数据并完善图表。

```
"""
BANDINTEGRAL
"""
import numpy as np
import matplotlib.pyplot as plt
#---------------------------------------------------------- 设置坐标轴
ymax=20
plt.axis([1.,2.,0,ymax])
plt.xlabel('波长 $\lambda$ ($\mu$m)')
plt.ylabel('S($\lambda$) (MW/m$^{3}$) x 10$^{-6}$')
plt.grid(True)
plt.title('马克斯·普朗克的太阳光谱 - 波段积分')
#------------------------------------------------ 建立参数
c=2.9979*(10.**8)           # 真空中的光速 m/s
h=6.63*(10.**-34)           # 普朗克常数 J.s
kb=1.38*(10**-23)           # 玻尔兹曼常数 J/K
t=5800\.                     # 温度 K
e=1.0                       # 发射率
lamin=.01*10**-6            # 起始波长 m
lamax=2.*10**-6             # 结束波长 m
dla=.01*10**-6              # 波长增量 m
#———————————————————————————————————— 绘制 s 曲线
for la in np.arange(lamin,lamax,dla):
a1=2.*np.pi*c*c*h/(la**5.)
a2=h*c/(la*kb*t)
sl=e*a1/(np.exp(a2)-1.)                 # J/s/m³ = W/m³
sl=sl*10**-6                            # MW/m³
slg=sl*10**-6                           # 按 10^-6 比例缩放绘图
lag=la*10**6                            # 按 10⁶ 比例缩放绘图
plt.scatter(lag,slg,s=1,color='r')
#———————————————————————————————-———— 绘制波段
plt.plot([1.495,1.495],[0.,11.64],color='g')
plt.plot([1.4975,1.4975],[0.,11.64],color='g')
plt.plot([1.5,1.5],[0,11.64],color='g')
plt.plot([1.5025,1.5025],[0.,11.64],color='g')
plt.plot([1.5005,1.505],[0.,11.64],color='g')
#——————————————————————————————— 绘制温度和发射率
d=str(t)
plt.text(1.6,15,'T=')
plt.text(1.65,15,d)
plt.text(1.6,14,'e=')
d=str(e)
plt.text(1.65,14,d)
#———————————————————— 计算 lambda=1.5 处的 s 和波段功率 pl
la=1.5*10**-6
a1=2.*np.pi*c*c*h/(la**5.)
a2=h*c/(la*kb*t)
sl=e*a1/(np.exp(a2)-1.)  # J/s/m³ = W/m³
sl=sl*10**-6             # MW/m³
dl=.01*10**-6            # 带宽 m
pl=sl*dl
#———————————————————————————————— 绘制结果和标签
plt.plot([1.53,1.59],[11.6,11.6],'k')
plt.text(1.6,11.5,'si=')
d='%7.3e'%(sl)
plt.text(1.65,11.5,d)
plt.text(1.83,11.5,'MW/m³')
plt.arrow(1.4,5,.085,0,head_width=.5,head_length=.01,linewidth=.2)
plt.arrow(1.6,5,-.085,0,head_width=.5,head_length=.01,linewidth=.2)
plt.text(1.15,5,'$\Delta \lambda$=')
dle='%7.3e'% (dl)
dls=str(dle)
plt.text(1.18,5,dls)
plt.text(1.35,5,'m')')
plt.text(1.145,4,'=')
dl=dl*10**6
dle='%7.3e'%(dl)
dls=str(dle)
plt.text(1.18,4,dls)
plt.text(1.35,4,'um')
plt.text(1.35,16.5,'s($\lambda$)')
plt.text(1.52,2.5,'功率$_{i}$=')
pl='%7.3e'%(pl)
pl=str(pl)
plt.text(1.65,2.5,pl)
plt.text(1.823,2.5,'MW/m²')
plt.text(1.45,-1.1,'$\lambda_{i}$=1.5')
plt.show()
代码清单 12-2
程序 BANDINTEGRAL
```

接下来，让我们看看马克斯·普朗克的完整黑体光谱，如图 12-2 所示。其标题为“马克斯·普朗克的***太阳*** **光谱**”，因为所使用的温度是太阳的温度，约为 5800^(*°*) K。

生成此图的程序，即代码清单 12-3，遵循了前一个程序（代码清单 12-2）的逻辑，但在这里，您将 *λ*=.01x10^(*−*6) 到 10.x10^(*−*6) 米（.01*μ*m 到 10.*μ*m）（共 1000 个波段）的各个波段功率相加，以得到整个（几乎完整的）S(*λ*) 曲线下的面积。您在代码清单 12-2 中查看的波段显示在 *λ*=1.5 um 处。

这里使用的方法是简单地沿波长推进，计算每个波长处的 S(*λ*) 值，将其乘以 Δ*λ* 以得到该波段内的功率，然后根据方程 12-6 将每个波段产生的功率相加。这将得到所有波长发射的总功率。

您将积分范围扩展到 10x10^(*−*6) 米，以便更准确地测量 S(*λ*) 曲线下的总功率。这将是太阳表面每平方米发射的近似总光谱功率。然后，将其乘以太阳的球表面积，得到太阳发射的总功率，这被称为*太阳光度*。在图 12-3 中，它被称为*太阳总输出*。如图所示，程序计算出的值为 3.816x10²⁶ 瓦特。这与已发表的数值非常接近。互联网搜索发现数值范围在 3.83x10²⁶ 到 3.85x10²⁶ 瓦特之间。您的 3.81 这个值比 3.83 这个值低 1%。推测这是因为您在数值积分时截断了，没有将波长延伸到更接近无穷大。您延伸得越远，得到的数值就会越大。

许多研究人员使用 e=1.0 作为发射率，这是一种理想化假设，认为太阳是一个完美的辐射体（您可以假设它不是）。这里我们使用发射率 e=.984。当您使用普朗克光谱计算太阳常数（已通过卫星测量）时，您必须在计算中降低太阳的温度，或者将其发射率降低到小于 1.0，以使结果与测量值一致。如果您选择保持太阳温度为 5800*°*K，那么您必须将发射率降低到 .984 才能获得一致的结果。正如您将看到的，另一种选择是保持 e=1.0，并将太阳温度降低到 5777^(*°*) K。



```
"""
PLANCKSSOLARSPECTRUM
"""
import numpy as np
import matplotlib.pyplot as plt
#—————————————————————————————————————————————————— 设置坐标轴
ymax=100
plt.axis([0,3,0,ymax])
plt.xlabel('波长 λ (μm)')
plt.ylabel('S(λ) (MW/m^{3}) x 10^-6')
plt.grid(True)
plt.title('马克斯·普朗克太阳光谱')
#———————————————————————————————————————— 建立参数
c=2.9979*(10.**8)           # 真空光速 m/s
h=6.63*(10.**-34)           # 普朗克常数 J.s
kb=1.38*(10**-23)           # 玻尔兹曼常数 J/K
e=.984                      # 发射率
t=5800\.                     # 开尔文温度
lamin=.01*10**-6            # 米
lamax=10.*10**-6            # 米
dla=.01*10**-6              # 米
st=0\.                       # 将 S 曲线下方面积设为零
#—————————————————————————————— 绘制 S 曲线并计算面积
for la in np.arange(lamin,lamax,dla):
a1=2.*np.pi*c*c*h/(la**5.)
a2=h*c/(la*kb*t)
sl=e*a1/(np.exp(a2)-1.)                # W/m³
sl=sl*10**-6                           # MW/m³
bandarea=sl*dls                        # 波段面积 MW/m²
st=st+bandarea                         # 累加波段面积 MW/m²
slg=sl*10**-6                          # 缩放以绘图
lag=la*10**6                           # 缩放以绘图
plt.scatter(lag,slg,s=1,color='r')
#—————————————————————————————————— 乘以太阳表面积
ds=1.39*10**9                # 太阳直径 m
spas=np.pi*ds**2\.            # 太阳球面积 m²
to=spas*st                   # 太阳总输出功率 MW
to=to*10**6                  # 太阳总输出功率 W
#———————————————————————————————————————————————— 绘制结果
plt.text(.8,58.,'5800')
plt.text(1.05,58, '°K')
plt.plot([.39,.39],[-0.,100.],'b–')
plt.plot([.7,.7],[-0.,100.],'b–')
plt.text(.3,-10,'.390')
plt.text(.6,-10,'.700')
plt.text(.15,90.,'紫外')
plt.text(.8,90.,'长波红外')
plt.arrow(1.75,91.,.8,0.,head_width=1.,head_length=.1,color='r')
plt.text(1.2,40.,'太阳总输出功率 =')
so='dd=str(so)
plt.text(2.1,40,dd)
plt.text(2.7,40,'W')
plt.text(1.2,34,'发射率 =')
e=str(e)
plt.text(1.8,34,e)
plt.text(.5,75.,'v')
plt.text(.53,70.,'i')
plt.text(.5,65.,'s')
plt.text(.53,60.,'i')
plt.text(.5,55.,'b')
plt.text(.53,50.,'l')
plt.text(.5,45.,'e')
plt.plot([1.49,1.49],[0.,11.61],color='g')
plt.plot([1.5,1.5],[0.,11.61],color='g')
plt.plot([1.51,1.51],[0.,11.61],color='g')
#—————————————————— 计算 λ=1.5x10^-6 m 处的 S 值及波段功率 pband
laband=1.5*10**-6
a1=2.*np.pi*c*c*h/(laband**5.)
a2=h*c/(laband*kb*t)
sband=a1/(np.exp(a2)-1.)
sband=sband*10**-12
pband=sband*dla # MW/平方米
pband=pband*10**6 # W/平方米
#———————————————————————————————————————————————— 绘制波段
plt.plot([1.55,1.7],[12.5,15.],color='k')
plt.text(1.72,14.,' p=')
pband='pband=str(pband)
plt.text(1.9,14,pband)
plt.text(2.4,14,'MW/m²')
plt.arrow(1.35,5,.1,0,head_width=1, head_length=.05, ec='k', fc='k')
plt.arrow(1.65,5,-.1,0,head_width=1, head_length=.05, ec='k', fc='k')
plt.text(.82,4.9,' Δλ = :01μm' )
plt.show()
程序清单 12-3
PLANCKSSOLARSPECTRUM 程序
```

## 地球辐照度

图 12-4 展示了到达地球的太阳辐射光谱。图 12-1 显示了地球绕太阳运行的轨道。该模型用于计算地球拦截的太阳总输出功率，即*太阳常数*。两个球体之间的平均距离为 1 个天文单位，约 93,000,000 英里。该距离在轨道运行期间会发生变化。标记为 A[*p*] 的圆盘面积等于地球的横截面积。被 *A*[*p*] 拦截的太阳功率即为照射地球的功率，也是地球升温的原因。

![](img/456962_2_En_12_Fig4_HTML.jpg)

马克斯·普朗克太阳辐照度中 S(λ) 随波长变化的折线图。它绘制了一条右偏的钟形曲线。峰值附近 0.390 至 0.700 之间的垂直区域标记为可见光，其左侧为紫外，右侧为长波红外。太阳常数 = 1.383 e+ 00 kw/m²。

图 12-4

到达地球的太阳功率光谱，即地球的太阳辐照度，由程序清单 12-3 生成，并加入了公式 12-10 所示的平方反比定律

请注意，这些数值比图 12-2 中的数值低得多。这是因为太阳输出功率中到达地球并被 A[*p*] 拦截的*强度*，在从太阳到地球的距离上，根据平方反比定律而衰减：

![$$ {p}_p={p}_s{\left(\frac{r_s}{r_{es}}\right)}² $$](img/456962_2_En_12_Chapter_TeX_Equ8.png)

(12-8)

其中 *p*[*s*] 是太阳表面的功率强度，*p*[*p*] 是被 A[*p*] 拦截的*强度*，*r*[*s*] 是太阳半径，r[*es*] 是太阳到地球的距离。因此，A[*p*] 拦截的总功率为：

![$$ {P}_p={A}_p{p}_p $$](img/456962_2_En_12_Chapter_TeX_Equ9.png)

(12-9)

![$$ {P}_p={A}_p{p}_s{\left(\frac{r_s}{r_{es}}\right)}² $$](img/456962_2_En_12_Chapter_TeX_Equ10.png)

(12-10)

当公式 (12-8) 至 (12-10) 被纳入程序清单 12-3 的 PLANCKSSOLARSPECTRUM 程序后，光谱便缩减为图 12-4。再次注意，由于平方反比定律，这些数值比图 12-2 中的数值低得多。

*P*[*p*] 是到达地球大气层顶部的太阳功率，被称为*太阳常数*。然而，它并非真正的常数，因为地球绕太阳的轨道是椭圆而非圆形，因此地球到太阳的距离并非恒定。所有数值都经过平均处理，以得出太阳常数的数值。通过卫星测量，其值约为 **1361 W/m**^(**2**)。这相当于每平方米约 13 个 100W 灯泡。请注意，这是在卫星高度测量的，远高于地球大气层的影响。其中约 30% 通过反照率效应（如雪、冰、云和水）从地球表面和大气层反射出去。大量辐射被直接反射，尤其是在地球两极附近。剩余部分被地球吸收。但其中大部分又辐射回太空，使地球达到热平衡（与太阳一样，地球也是一个热（温暖）体，并向太空发出自身的热辐射）。然而，本应辐射回太空的部分热量被温室气体（包括二氧化碳、甲烷和水蒸气）阻挡。这种情况一直存在。若非如此，地球将是一个非常寒冷的地方。正是温室气体使地球保持在适宜居住的温度。问题是，近年来这些气体不断增加，导致地球全球温度上升。正如我们所知，气候研究人员正在积极研究这一切。

## 总结

在本章中，你学习了关于太阳、太阳内部能量产生的物理学、光子、太阳辐射、马克斯·普朗克黑体辐射方程、数值积分以及 Python 构建技术插图的能力。特别值得注意的是用于缩放变量以进行绘图的技巧。你还学习了太阳对地球的辐照及其对我们星球变暖的影响。你学习了如何构建如图 12-1 和图 12-2 所示的图像。



# 13. 气候变化

这个话题让人想起威廉·莎士比亚的《尤利乌斯·凯撒》中的一句台词：

> *“亲爱的布鲁图，错不在星辰，而在我们自己。”*

正如你在第 12 章中所见，地球持续受到太阳的辐射和加热。这当然是一件好事。如果没有持续的太阳辐射流入，为我们星球提供维持宜居温度所需的热能，地球将迅速冷却到无法居住的温度。地球上的生命将不复存在。我们将变成另一块在太空中漂流的冰冷岩石。因此，当我们谈论过度的“全球变暖”时，应该记住这并不完全是太阳的错；而是我们大气层的变化——据推测是人为造成的——导致过多的太阳能被温室气体困住。这反过来又导致全球气温升高、气候发生变化、海平面上升以及其他不良后果。我们的目标是理解这一现象及其成因。

首先，我们必须认识到，有许多人质疑全球变暖是由人类活动引起的观点，无论是太阳活动的结果，还是地球是否真的在变暖。有些人甚至说，即使地球在变暖，也不必担心，因为过去气候曾多次剧烈变化。那么，让我们审视一些历史证据和当代事实，看看它们能带给我们什么启示。

首先，我们来讨论全球变冷。地球在过去曾变冷，这是无可争议的。没有人质疑中世纪时期发生的“小冰期”，当时气温下降了高达 2 摄氏度（即 3.6 华氏度）。这一时期发生在中世纪，一直持续到 19 世纪。它导致维京人被困在格陵兰岛和冰岛，许多人因严寒而丧生。还有大量其他科学和轶事证据表明，地球此前曾经历过变冷时期。但这些时期大多相对短暂，持续数年而非数十年。它们主要是由火山活动和森林火灾注入大气的气溶胶引起的。气溶胶是污染物和灰烬的小颗粒，像无数微小的镜子一样，将入射的太阳辐射反射回太空。其结果是导致气温降低。

另一方面，当然有大量证据表明地球过去曾变暖，并且很可能仍在变暖。其中大部分是人为的，是人类活动的结果，主要是大量燃烧碳基燃料。

碳质燃料中的能量从何而来？这些我们一直热衷于开采和钻探的能源，其源头是什么？想象一下 5 亿年前的地球，当时第一批植物生命开始生长，可能以池塘浮渣的形式出现。动物生命被认为大约在同一时期开始。想象太阳在天空中照耀，其光子照射着植物的叶子、水中的池塘浮渣以及其他有机生命形式。以一片叶子作为典型植被为例，白天，太阳的光子撞击叶子，提升了构成叶子的有机分子的能量。夜晚，太阳落山后，叶子仍然温暖，甚至可能很热；但逐渐地，其分子中的能量消散，叶子冷却下来。到了早晨，它几乎恢复到前一天早晨的状态。但它保留了前一天获得的部分太阳能，主要以化学形式存在。这个循环日复一日、年复一年地重复。有机分子的能量持续增加。叶子死亡后，其残骸包含了其一生积累的太阳能。现在将这个循环乘以数十年、数百年、数万年，直到那片叶子以及无数类似叶子的残骸被淤泥、泥土、熔岩或任何构成地球外层的物质覆盖，在高温高压下，被压缩在数百数千英尺厚的泥土、污垢、岩石和沉积物之下，直到它们变成石油、可燃气体和煤炭——我们钻探、开采并燃烧这些东西。基本上，我们正在短短几个世纪内，钻探、开采并燃烧掉数十万年的太阳能。自 1740 年左右工业革命开始以来，这些燃烧产生的大部分副产品——二氧化碳、甲烷和其他温室气体——一直在我们星球的大气层中积累。

很难相信自 1740 年以来向大气中排放大量碳质物质不会对我们星球的气温产生影响。你可能会认为这没关系，我们有火山喷发和森林火灾气溶胶带来的冷却，也有温室气体带来的变暖，那问题出在哪里？它们难道不会相互抵消吗？不，它们不会。问题在于，气溶胶在大气中漂浮仅几年后就会返回地球，而温室气体则在高空停留并持续数十年。此外，火山喷发或重大森林火灾通常是短期的单次事件，而温室气体的排放是持续的，它们在大气中积累，导致温室气体水平不断升高，全球变暖程度也随之加剧。它们可以在大气中停留数十年。

在这个讨论中，一个重要的因素是地球的*反照率*。这个词的词源来自 19 世纪后期的拉丁语单词“*albus*”，意为“白色”。在气候研究的语境中，它指的是地球将太阳辐射反射回太空的能力。它是一个冷却因素。

## 气候变冷

让我们回顾一些导致气候变冷的因素。太阳的能量以光子的形式，穿越地球与太阳之间 9300 万英里的距离。它到达我们大气层的最外层。其中一部分能量被大气的各种特征（尤其是云层）反射回去。剩余部分到达地球表面。其中一部分被吸收，主要是被海洋吸收，而另一部分则通过反照率效应反射回太空。反射的总百分比约为到达外层大气能量的 30%。如果反照率更高，就会有更多能量被反射回太空；这将导致冷却效应。

### 反照率

反照率指的是地球各种特征的“白色度”或反射能力。表 13-1 列出了一些典型的反照率来源和数值。需要注意的是，影响南北极地区反照率的特征（雪、冰、海面）对行星反照率的影响较小，因为入射的太阳辐射以较浅的角度撞击这些区域；能量大多被掠射而过。出于同样的原因，这些地区地表反照率的变化（例如冰层融化）对行星反照率的影响也较小。虽然表 13-1 中的一些数值看起来很大，但它们对行星反照率的影响可能相对较小，因为它们覆盖的表面积较小或靠近两极。要根据这些数据计算行星反照率，我们需要知道每个特征覆盖的表面积以及太阳光线的入射角。任何这些特征的反照率显著增加都可能导致气候变冷，尤其是在赤道附近地区。另一方面，反照率降低则可能导致变暖。

表 13-1

各种地表特征的反照率

| 特征 | 反照率 % |
| --- | --- |
| 新雪 | 42-83 |
| 冰沙 | 32-3821-43 |
| 水域土壤森林沙漠云层植被 | 6-87-345-1427-2936-7811-24 |



### 太阳黑子

太阳黑子是气候变化的另一个可能来源。它们是太阳表面的暗区，以平均约 11 年为周期出现和消失。黑子出现的数量与太阳活动增强和太阳耀斑的时期相关。在 11 年周期的低点，通常会出现大约六个黑子，有时一个也没有。在高点，则可能出现大量黑子。问题是，太阳黑子本身是否会影响地球气候，还是它们只是某种确实会影响气候的其他太阳活动的预兆？

数百年来，甚至直到现在，人们一直试图在太阳黑子活动与股票及商品价格波动之类的事物之间建立关联。人们似乎会合乎逻辑地得出结论：巨大而黑暗的太阳黑子应该会减少太阳辐射出的能量，就像在灯泡侧面画上一个黑点一样。这似乎会部分阻挡一些辐射，并与地球气候的寒冷期相关。对于有投资头脑的人来说，这应该与低作物产量和高商品价格相关。反之，如果这个假设正确，人们会认为缺少黑子会让更多辐射从太阳逸出，这应该与地球的温暖期相关。然而，令人惊讶的是，在 1639 年至 1700 年这 61 年间，观测者没有报告任何太阳黑子，但这段时间却是近代史上最寒冷的时期之一——小冰期，该时期大致从 1300 年持续到 1850 年。这段没有太阳黑子活动的时期由天文学家 E.W.蒙德和 F.G.斯波勒报告，被称为“蒙德极小期”。

另一方面，通过测量树木年轮中碳 14（14C）含量进行的放射性碳定年法，确实与过去的太阳活动有很好的相关性。14C 是由宇宙射线在地球大气中产生的。它是碳的一种放射性同位素。它在有机物质中的存在是放射性碳定年法的基础。这受到太阳活动的影响。当太阳黑子处于极大期时，一些宇宙射线被阻挡，导致 14C 水平降低。反之，在太阳黑子活动低的时期，我们预计会发现大气中 14C 的产生量增加，并出现在树木年轮中。而事实确实如此。在中世纪暖期（大约公元 1110-1250 年），该时期仅比小冰期开始早 50 年，树木年轮中的 14C 水平下降，这意味着当时太阳黑子和太阳活动有所增加。奇怪的是，虽然“灯泡上的黑点阻挡光线”理论会预测温度下降，但实际情况恰恰相反。在公元 1100 年至 1710 年期间，树木年轮中发现的 14C 水平变化很大，在 1690 年达到峰值，这正好处于 1639-1700 年蒙德极小期（一个太阳黑子活动低的时期）的时间范围内。根据光线阻挡理论，我们本应预期一个变暖期，但再次出现了相反的情况：小冰期。

也许，太阳黑子作为太阳活动增强的预兆，确实预示着地球气候即将发生变化。但这些影响可能会被延迟一段时间。例如，寒冷期可能导致海冰增多，这些海冰随后向南漂移，冷却当地气候，但这需要时间。或者，温暖期可以融化极地冰盖，冷水随后向南流动，扰乱气候并改变洋流。这也需要时间。这些时间延迟的影响使得理解过去和现在气候变化的尝试变得复杂。这些都是当前研究的热点课题。

图 13-1 显示了一个名为 AR2529 的新巨型太阳黑子，其大小是地球的数倍。它出现在 2016 年春天。这张照片由太阳和日球层天文台（SOHO）拍摄。这个黑子能否预示一个太阳活动增强的新时期，并成为新一轮气候变化的开端？当你看到太阳黑子的大小，即使是像这样的庞然大物，也很难相信它本身能对我们的气候产生多大影响。

![](img/456962_2_En_13_Fig1_HTML.jpg)

一个圆形阴影盘的插图，右上角有一个小黑点。

图 13-1

太阳黑子 AR2529。它几乎看不见，但黑子就在大约 2:30 方向，距中心一半距离处。很难想象如此小的东西会影响我们的气候

那么，太阳黑子会影响我们的气候吗？虽然我们通过 14C 的历史记录看到了两者之间的相关性，但我们必须记住，相关性并不一定意味着因果关系。可能存在某种关系，但这种关系可能被其他影响所掩盖，尤其是在我们这个因二氧化碳、水蒸气和甲烷导致可测量的全球变暖的现代时代。



### 气溶胶

表 13-1 显示，地球的行星反照率受到冰、沙、水、植被等行星表面特征的影响。它也受到气溶胶的影响，这些气溶胶是大气中的微小颗粒，如煤烟、烟雾、尘埃和灰烬，它们会增加地球的反射率，从而提高其反照率。气溶胶就像微型镜子，将入射的阳光反射回太空。其典型来源包括生物质燃烧（如森林火灾）、干旱地区（如沙漠）的风吹尘埃，以及主要来自化石燃料燃烧的工业污染。海洋也是大气气溶胶的来源之一，其形式是从水面升起的气泡。当水在大气中蒸发时，微小的盐粒便悬浮在大气中。另一个非常大的贡献来自火山喷发。

大气中气溶胶的含量因地点而异。城市空气中每立方米可能含有 16 万个颗粒，主要是煤烟。陆地上空的洁净空气可能含有每立方米 3000 个颗粒。大气中的含量可低至每立方米 300 个颗粒。火山是气溶胶的主要来源。火山喷发时喷入空中的巨量物质会对气候产生非常强烈的影响。它们在几个月内会或多或少均匀地扩散到全球各地。

由大气气溶胶引起的生动色彩展示也可能来自人为源，例如城市上空的污染物。在 19 世纪末，煤炭是驱动工业革命的主要热源和能源。克劳德·莫奈是一位敏锐的大气效应观察者，这可以从他 1899 年的画作《查令十字桥，泰晤士河》中看出。他描绘伦敦上空五彩斑斓、浓如豌豆汤的雾气的画作，展示了煤炭不完全燃烧产生的烟雾颗粒的效果。

虽然这类气溶胶会产生显著的局部效应，但它们往往在随雨水从大气中清除并返回地面之前，停留在其来源附近，因此对全球范围内的降温贡献不大。看着莫奈画中阳光艰难地穿透阴霾，很容易理解气溶胶如何为我们遮挡太阳辐射。谁能想到煤烟也能如此美丽？

当颗粒状气溶胶上升到对流层时，它们可以作为水蒸气的凝结核。从上方看，这些液滴呈白色调。这些色调较浅的气溶胶也会增加反照率，但主要是在局部区域，这可能导致局部降温。然而，色调较深的颗粒物则可能相反，它们吸收太阳辐射，导致局部升温。气溶胶（其颜色、在大气中的高度、云的形成、局部反照率变化、局部水蒸气产生等）之间的相互作用非常复杂。对于它们在全球范围内对气候变化的净影响，目前几乎没有共识。唯一的例外是火山喷发释放的气溶胶，因为这些气溶胶会产生巨量颗粒，这些颗粒往往会上升到大气高层，并被高空气流携带到全球各地。

大多数气溶胶在大气中停留的时间不超过几年。除了火山气体和火山灰，它们对气候的影响主要是局部和短暂的。另一方面，火山喷发可能是过去一些更显著的降温期的原因。一次大喷发可能产生持续五年或更长时间的气候后果。如果几座火山接连喷发，其综合效应可能持续数十年。

### 火山

过去，火山喷发曾将巨量气溶胶注入大气高层，并且在地球历史上一直是造成全球大气扰动的主要原因。例如，1783 年冰岛拉基火山喷发导致美国东部气温下降 4.8°C，低于 225 年来的平均水平。这些极端气温下降被认为是由于释放了大量产生雾霾的 SO[2]所致。SO[2]中的硫与平流层中的水蒸气结合，形成浓密的硫酸液滴云。这些液滴充当微型镜子，将太阳辐射反射回太空。这些气溶胶可能需要数年才能沉降。在此期间，它们通过增加地球的反照率来降低全球平均温度。

1815 年，荷属东印度群岛（今印度尼西亚）松巴哇岛上的坦博拉火山发生大规模爆炸性喷发，被认为是过去一万年来最大的一次火山喷发。此次喷发造成 9.2 万人死亡。这次喷发在火山爆发指数（VEI）上被评为 7.0 级，该指数是衡量喷发爆炸强度的开放式指标。该指数是对数标度，因此数值每增加一级意味着强度增加 10 倍。坦博拉火山事件后，全球气温平均下降了 0.53°C，导致美国东部和欧洲出现大面积农作物歉收，以及所谓的“*无夏之年*”。接下来的 1816 年，是新罕布什尔州自 15 世纪以来有记录以来第二冷的年份。

1991 年 6 月 15 日，菲律宾的皮纳图博火山喷发，VEI 为 6.0 级。一个月后，智利南部的哈德逊火山喷发，VEI 为 5 级以上。接下来，阿拉斯加的斯珀火山喷发，VEI 为 4.0 级，随后智利的拉斯卡尔火山也以 VEI 4.0 级喷发。这些喷发产生的气溶胶羽流扩散到全球。在 1991 年上半年，平流层气溶胶水平急剧上升，导致全球平均气温下降近 1°C。

在 1452-1453 年，瓦努阿图的库瓦埃火山喷发，随后大约 1580 年比利·米切尔火山喷发，接着是 1600 年的瓦伊纳普蒂纳火山喷发。通常，一次火山喷发的降温效应只会扰动全球气候几年。但在从 1452 年到 17 世纪初的 150 年期间，这些接连发生的火山喷发造成的长期寒冷期，使得北大西洋的海冰得以形成并向南漂移。人们认为，这导致在火山气溶胶耗尽后很长一段时间内，海洋和气候条件仍保持寒冷，从而促成了当时的降温。

这些事件可能正是导致小冰期的原因，这是中世纪时期一次剧烈的降温事件。其严重程度足以将维京人从格陵兰岛和冰岛驱离。极端寒冷导致的农作物歉收，加上海冰漂移并堆积在格陵兰岛海岸，被认为是维京人口减少的因素。来自欧洲的船只无法突破新形成的海冰运送补给和进行救援。

人们提出了许多理论来解释小冰期，包括地球绕太阳轨道的变化、太阳活动的变化、洋流的变化、海冰的持续存在和移动，以及火山活动。看来，所有这些事件可能共同作用，并在不同程度上导致了那个时期的剧烈降温。大自然有时是复杂的。



伴随降温，气溶胶还能使大气外观产生戏剧性的视觉变化，尤其是绚丽的日落。在远离火山喷发的地区，风景画家捕捉到了许多这样的景象。1883 年喀拉喀托火山的大爆发——史上最大规模的火山喷发之一——向大气中喷射了大量气溶胶。此后，整个欧洲和西半球都出现了深红色的日落。人们认为这启发了爱德华·蒙克的画作《自然的呐喊》（*Der Schrei der Natur*），后来简称为《呐喊》。

蒙克在 1892 年的日记中写道：

> “一天傍晚，我正沿着一条小路散步，城市在一侧，峡湾在下方。我又累又病。我停下脚步，眺望峡湾，太阳正在落山，云彩变得血红。我感觉到一声呐喊穿过自然；在我看来，我仿佛听到了呐喊。我画下了这幅画，把云彩画成了真正的鲜血。色彩在尖叫。这就成了《呐喊》。”

喀拉喀托火山的爆发如此猛烈，以至于震破了 40 英里外巽他海峡船上水手的耳膜。3000 英里外都能听到它的声音。它向大气中释放了大约 2000 万吨硫，导致了全球性的寒冬。五年内，全球平均气温下降了 1.2°C。据估计，释放的能量相当于 2 亿吨 TNT 当量（长崎原子弹为 1.5 万吨）。随之而来的压力波被世界各地的测量仪记录下来。喷发出的火山灰被推入大气层，估计高度达 80 公里（50 英里）。

## 气候变暖

你已经看到了主要来自火山气溶胶的气候变冷的证据。现在你将看到一些关于气候变暖的事实。

虽然大气气溶胶（主要来自火山喷发）已被证明会导致大气变冷，但除非多次喷发接连发生，否则它们通常只会产生短期效应，持续数月或数年。另一方面，导致全球变暖的温室气体在大气中的积累可以持续数十年，甚至可能数个世纪。尽管除二氧化碳外还有其他温室气体，但我们重点关注二氧化碳，因为它是我们最能控制的一种。

为什么二氧化碳、甲烷和其他温室气体能储存如此多的能量，而氢等其他更简单的原子却不能？这是因为它们是更大、更复杂的分子；从地球表面升起的经过的光子有更大的目标。此外，当一个光子撞击到像甲烷这样的分子时，甲烷分子更复杂的结构有更多的机制来储存能量，这主要源于构成分子的各种原子在其分子内键上的拉伸和振动。

全球气温上升与二氧化碳相关性中的一个重要特征是，与气溶胶降温的短期效应不同，二氧化碳和全球气温上升是一个长期问题，因为大气中的二氧化碳不会在几十年（甚至可能几个世纪）内消失。以下是更多事实：

*   有记录以来最热的八个全球气温都发生在 2014 年之后。有记录以来最热的一年是 2016 年。
*   据估计，最接近地球表面的大气层（对流层底部）的温度从 1960 年到 1980 年代末上升了近 0.3°C。当人们将其与自上一个冰河时代以来总共 5°C 的全球变暖幅度相比较时，这令人震惊。
*   美国国家海洋和大气管理局的一位气候学家说：“要么我的数据集漏洞百出，要么就是正在发生某种剧烈变化。这太惊人了，热得难以置信。”
*   大气中的二氧化碳水平仅为约 421 ppm 或 0.04%。但人们普遍认为温室气体引起了最多的关注。我们继续大量生产它。其他温室气体如氮氧化物、甲烷、臭氧和氯氟烃也有贡献，但目前二氧化碳吸引了大部分注意力。
*   2016 年 5 月，印度录得了其有史以来的最高气温：124°F（约 51.1°C）。
*   2016 年夏季，美国中西部地区出现了一种被称为“热穹顶”的现象。许多人认为这可以归因于“玉米汗”。什么是玉米汗？像玉米这样的植物通过根部吸收地下水。这些水通过毛细作用被向上输送到植物体内，促进植物生长。其中大部分水从植物的叶子中逸出，通过一个称为**蒸腾作用**的过程进入大气。这增加了当地的 atmospheric 水蒸气（一种强效温室气体），再加上湖泊、河流和其他水面的蒸发。这些过程合起来被称为**蒸散**。为了说明这种效应的规模，一英亩在中西部随处可见的玉米植株，每天可以“出汗”3000 到 4000 加仑的水。这增加了湿度水平，使露点温度升高多达 5 到 10 华氏度。这加剧了该地区居民在炎热夏季的难受程度。玉米汗导致了一种局部的热量捕获形式，称为热穹顶。

## 测量气候数据

世界各地有一大批人正在收集数据以研究气候变化。仅举美国几例，我们有像夏威夷大岛上的莫纳罗亚天文台这样的观测站；在南北大洋采集的冰芯；在世界各地的海洋、海域和湖泊中采集的沉积物岩芯；以及像美国国家海洋和大气管理局、加利福尼亚的斯克里普斯研究所、马萨诸塞的伍兹霍尔海洋研究所、纽约的拉蒙特-多尔蒂地球观测站和美国国家航空航天局这样的机构和组织。

其中一个更有趣且令人惊讶的观测站是一艘通常你不会多看一眼的冰岛小型集装箱船。这就是“斯科加瀑布号”货轮，如图 13-2 所示。

![](img/456962_2_En_13_Fig2_HTML.jpg)

一幅描绘科德角运河航道上一艘集装箱船的画作。船左侧的陆地上有许多大型圆柱形储罐，右侧是一座桁架拱桥。

图 13-2

冰岛集装箱船“斯科加瀑布号”在科德角运河中向南航行。源自作者画作。

“斯科加瀑布号”是一艘小型冰岛集装箱船，设计用于服务加拿大海洋省份和美国东海岸沿线的小港口。它以冰岛斯科加河上的一个瀑布“斯科加瀑布”命名。请注意左舷的起重机，用于在没有集装箱装卸设施的小港口装卸集装箱。从她的母港雷克雅未克出发，她向南最远航行到佛罗里达，沿途可能运送冰岛鱼类，然后满载水果和蔬菜返回雷克雅未克。然后她周而复始地重复这个循环。我们对它感兴趣的原因是，它配备了一套广泛的科学设备，用于测量气候科学家感兴趣的环境参数。当“斯科加瀑布号”航行时，这些数据会实时发送给美国国家海洋和大气管理局。由于她通常沿着相同的航线航行，她的测量结果具有特殊的重要性，因为它们可以检测环境随时间的变化。非常聪明。我们可以假设还有其他船只，可能还有飞机，也在为美国国家海洋和大气管理局收集数据。



## 活塞取样管

海洋沉积物的岩心样本对气候科学家至关重要，因为它们可以揭示遥远过去的事件。标准的*活塞取样管*是在底栖环境中捕获和提取岩心的重要工具。它可靠、廉价，并且如果你的船上有能够将其从船舷放下至海底（即使在恶劣天气下），然后将其从沉积物中拔出并带回船上以便取出岩心样本供后续检测的船载机械，那么它也很容易使用。在海洋环境中，通常需要一艘大型船只。

当冰山沿着加拿大海岸漂浮时，偶尔会搁浅并切断水下通信或公用事业电缆。加拿大破冰电缆修理船“约翰·卡伯特号”的船首有一个大轮子和强大的绞车。它打捞起断裂电缆的断头，并将其重新拼接在一起。由于其能力，伍兹霍尔海洋研究所租用了这艘船，以帮助科学家尝试在北大西洋的沉积物中获取世界上最长的岩心样本。作者担任了此次考察的总工程师。沉积物岩心让我们有机会回顾过去；岩心越长，你能回溯的时间就越久远。

![](img/456962_2_En_13_Fig3_HTML.jpg)

活塞取样管操作的 2 张示意图。标注的部件为：连接船的缆绳、触发机构、重物、管筒、活塞、沉积物表面、水，以及充满沉积物的取样管筒。

图 13-3

由 Listing 13-1 生成的活塞取样管操作示意图

图 13-3 展示了一个典型的活塞取样管。它是一个简单但有效的装置，通过一根连接到上方船只的缆绳下放到海底。如左图所示，在穿透沉积物之前，一个夹具将取样管固定在此位置的缆绳上。管筒内的活塞靠近尖端。当取样管撞击海底时，一个触发机构释放将其固定在缆绳上的夹具，取样管随即下落。上方盒子内的重物将管筒推入沉积物中，使其充满沉积物。由于活塞被沉积物顶部的缆绳固定住，它停留在沉积物表面，在下落的管筒内部产生真空。这会将沉积物吸入管筒，而不是将其推向一旁。回收取样管后，取出管筒内塑料衬管中的沉积物样本，并将其切成两半，暴露出岩心，以便进行各种类型的测试和检测。

Listing 13-1 绘制了图 13-4。

```
#-----------------------------Listing 13-1, 活塞取样管
import numpy as np
import matplotlib.pyplot as plt
plt.axis([-75,75,50,-50])
plt.axis('off')
plt.grid(False)
#----------------------------------沉积物表面
for x in np.arange(-65,65,3):
plt.scatter(x,20,s=5,color="g")
#----------------------------------------左侧取样管
plt.arrow(-30,0,0,-10) #--------------重物
plt.arrow(-20,0,0,-10)
plt.arrow(-30,-10,10,0)
plt.arrow(-30,0,10,0)
plt.arrow(-27,0,0,20) #-----------------管筒
plt.arrow(-23,0,0,20)
plt.plot([-26.5,-24],[17,17],linewidth=3,color='k')  #--活塞
plt.arrow(-25,-10,0,-40,linewidth=.5)  #-------------缆绳
plt.arrow(-25,-10,0,27,linewidth=.5,linestyle=':')
plt.arrow(-25,-10,-10,-5) #-----触发机构
plt.plot([-35,-35],[-15,17],color='k')
plt.scatter(-35.04,17,s=20,color='k')
plt.text(-20,-40,'连接船的缆绳')#-----标签
plt.text(-18, -5,'重物')
plt.text(-20,9,'管筒')
plt.text(-20,18,'活塞')
plt.text(-64,-18,'触发')
plt.text(-64,-13,'机构')
#---------------------------------------右侧取样管
plt.arrow(30,20,0,-10) #--------------重物
plt.arrow(40,20,0,-10)
plt.arrow(30,10,10,0)
plt.arrow(30,20,10,0)
plt.arrow(33,20,0,20,linewidth=4,head_length=0) #-----------------管筒
plt.arrow(37,20,0,20,linewidth=4,head_length=0)
plt.plot([33.5,36],[21,21],linewidth=3,color='k')  #--活塞
plt.arrow(35,10,0,-60,linewidth=.5)  #-------------缆绳
plt.arrow(35,10,0,30,linewidth=.5,linestyle=':')
for y in np.arange(23,40,1): #-------------用沉积物填充管筒
plt.plot([33.5,36],[y,y],linewidth=3,color='g')
plt.text(44,25,'取样管筒')
plt.text(44,30,'充满')
plt.text(44,35,'沉积物')
plt.text(45,-10,'水', color='b')
plt.text(-65,25,'沉积物表面',color='g')
#-------------------------------------------标签
plt.arrow(-25,-10,-10,-5) #-----触发机构
plt.plot([-35,-35],[-15,17],color='k')
plt.scatter(-34.9,s=20,color='k')
plt.text(-20,-40,'连接船的缆绳')#-----标签
plt.text(-18, -5,'重物')
plt.text(-20,9,'管筒')
plt.text(-20,18,'活塞')
plt.text(-64,-18,'触发')
plt.text(-64,-13,'机构')
plt.show()
Listing 13-1
活塞取样管的操作
```



## 全球能量平衡

图 13-4 展示了地球全球能量平衡的基本原理。从左到右看，来自太阳的辐照量 q 照射到地球。当它到达大气层顶部时，等于太阳常数 q，约为 1.37x10³ W/m²。当它穿过大气层并照射到地球时，气溶胶、云层以及地球表面的各种反照率特征会将大约 30% 的 q 反射回太空。剩余的 70% 则加热地球。地球作为一个温暖/炽热的物体，会以红外辐射（IR）的形式重新辐射部分热能。因此，地球的能量流入量为：

![$$ \mathrm{INFLUX}=\pi a2\mathrm{q}\left(1-\mathrm{A}\right) $$](img/456962_2_En_13_Chapter_TeX_Equ1.png)

(13-1)

![](img/456962_2_En_13_Fig4_HTML.jpg)

全球能量平衡示意图。底部为地球表面，入射太阳辐射为 q，反射太阳辐射为 0.3 q。地球辐射的红外线穿过温室气体逃逸到太空，或少量被温室气体反射回地球表面。

图 13-4

全球能量平衡

其中 a=0.637x10⁷ 米是地球的平均半径，A=0.3 是平均反照率，q=1.37x10³ W/m²。A 是地球大气层光反射特性和地表反射特性的函数。例如，大气中的云、尘埃和其他气溶胶可能根据其具体特性反射或吸收光线。地表冰和雪反射光线，黑暗的丛林吸收光线，等等。表 13-1 显示了各种地表特征的值。综合来看，净效应是大约 30% 的入射光被反射回太空。这个数字已得到卫星的确认。

为了使地球的平均温度保持大致恒定，方程 13-1 中的流入量必须与等量的向外热辐射相平衡。根据斯特藩-玻尔兹曼定律，行星发出的热辐射为：

![$$ \mathrm{OUTFLUX}=4{\pi a}²{{\sigma T}_{\mathrm{e}}}⁴ $$](img/456962_2_En_13_Chapter_TeX_Equ2.png)

(13-2)

其中 σ 是斯特藩-玻尔兹曼常数 = 5.67x10^(-8) (瓦特/米²K⁴)，T[e] 是地球表面温度。

在方程 13-1 中，πa² 是地球的横截面积。这是面向太阳的区域，负责捕获太阳辐射。在方程 13-2 中，4πa² 是地球的总全球表面积；这是向太空辐射热能的区域。

由于在热平衡状态下流入量等于流出量，结合方程 13-1 和 13-2：

![$$ {\pi a}²\mathrm{q}\left(1\hbox{-} \mathrm{A}\right)=4{\pi a}²{{\sigma T}_{\mathrm{e}}}⁴ $$](img/456962_2_En_13_Chapter_TeX_Equ3.png)

(13-3)

重新整理后：

![$$ Te=\left(\frac{q\left(1-A\right)}{4\sigma}\right)1/4 $$](img/456962_2_En_13_Chapter_TeX_Equ4.png)

(13-4)

使用上述 q、σ 和 A 的值，方程 13-4 给出的地球平衡温度 T[e]=255°K。这是 -18°C，远低于冰点。然而，观测到的全球平均温度（按时间和地表面积平均）约为 +14°C 或 287°K。这比上述预测值高出 32°C。这种差异是由温室效应造成的。没有它，我们早就被冻僵了。另外，请注意，大气中的温室气体对构成入射太阳辐射的光频率比对向外热红外辐射更透明。

正如你在图 13-1 所示的简单模型中看到的，如果大气中没有温室气体、云层或气溶胶，红外线将直接进入太空，地球将达到一个比现在更低的热平衡温度。但温室气体捕获了部分试图离开的红外能量。因此，只有较少量的红外线穿过温室气体逃逸到外太空。被温室气体捕获的部分会激发其分子，使它们能够储存能量，就像微小的发光灯泡一样，将部分能量重新照射回地球。这就是部分能量被重新辐射回地球的机制。大气中一直存在温室气体。正是过去一个世纪中主要产生的过量温室气体，导致了返回地球的过量红外辐射。这就是导致全球变暖的原因。它导致到达地球表面的热量超过了维持过去全球平衡温度所需的水平。

清单 13-2 绘制了图 13-5。

*在图* *13-5**中，标识箭头的文字，当出现在箭头左侧时右对齐，而出现在右侧时左对齐。左对齐的行很容易。但如何实现右对齐呢？在下面脚本的“text”部分中，粗体行展示了方法。“s”表示要对齐的文本；“rjust”表示向右对齐，括号中的数字表示要留出的空格数。*

```
s='incident'
plt.text(-74,-40,s.rjust(10))
#---------------------------------全球能量平衡
import numpy as np
import matplotlib.pyplot as plt
plt.axis([-75,75,50,-50])
plt.axis('off')
plt.grid(False)
#--------------------------------------------------天空
for x in np.arange(-75,75,3):
for y in np.arange(-30,47,2):
plt.scatter(x,y,s=50,color='lightblue')
#-----------------------------------------------地面
for x in np.arange(-75,75,3):
for y in np.arange(50,47,-2):
plt.scatter(x,y,s=50,color='#A52A2A')
#-------------------------------------温室气体
for x in np.arange(-75,75,3):
for y in np.arange(0,-10,-2):
plt.scatter(x,y,s=50,color='lightgreen')
for x in np.arange(-75,75,3):
for y in np.arange(0,-10,-2):
plt.scatter(x,y,s=1,color='green')
#-----------------------------------------------箭头
plt.arrow(-50,-50,0,91,linewidth=5,head_length=3,head_width=2,color='r')
plt.arrow(-30,48,0,-85,linewidth=1,head_length=3,head_width=2,color='r')
plt.arrow(-0,48,0,-45,linewidth=1,head_length=3,head_width=2,color='r')
plt.arrow(-0,-10,0,-25,linewidth=1,head_length=3,head_width=2,color='r')
plt.arrow(30,0,0,20,linewidth=1,head_length=3,head_width=2,linestyle=':',color='r')
#-------------------------------------------------文本
plt.text(20,-33,'大气层顶部')
plt.text(10,-3,'温室气体')
plt.text(30,45,'地球表面')
s='入射'
plt.text(-74,-40,s.rjust(10))
s='太阳'
plt.text(-74,-35,s.rjust(12))
s='辐射'
plt.text(-74,-30,s.rjust(10))
plt.text(-74,-25,'q 瓦/平方米')
plt.text(-28,-40,'反射')
plt.text(-28,-35,'太阳')
plt.text(-28,-30,'辐射')
plt.text(-28,-25,'(反照率)')
plt.text(-28,-20,'0.3q')
plt.text(3,30,'地球辐射的')
plt.text(3,35,'红外线')
plt.text(32,10,'温室气体反射的')
plt.text(32,15,'红外线')
plt.text(2,-20,'逃逸到太空的')
plt.text(2,-15,'红外线')
plt.show()
清单 13-2
绘制图 13-5
```



## 不断上升的海洋

漂浮的冰山融化会导致海平面上升吗？不会。漂浮的冰山已经排开了海水；当它们融化时，只是从冰变回液态水。冰山露出水面的部分恰好补偿了冰相对于水密度较小的差异。当冰山融化时，它会减少露出水面的那部分体积，而不会增加水的总体积。真正的问题在于那些并非漂浮在海洋中，而是由陆地支撑的冰盖和冰川的融化。另一个导致海平面上升的重要因素是海水温度升高引起的热膨胀。在本节中，你将评估由于海水热膨胀，海平面预计会上升多少。

![](img/456962_2_En_13_Fig5_HTML.jpg)

一张从海底到海面的圆柱形水柱示意图，水柱在温跃层上方的高度为Δh。相应的水温图显示，温度从底部的 4 摄氏度上升到混合区温跃层上方的 18 摄氏度。

图 13-5

带有温跃层的水柱，显示了由水温升高引起的水位上升Δh。由 Listing 绘制 13-3

图 13-5 展示的是海洋学家所称的水柱。这是一个从海面到海底的假想水柱。红色部分代表温跃层以上的区域，温跃层是水温从温暖到寒冷快速变化的深度。是什么形成了温跃层？由于密度较低，较暖的水会上升到水柱顶部。这被称为混合区，因为波浪作用和表层洋流会混合该区域的水体。它主要因其较低的密度而与下方的水体分离。此外，波浪作用和表层洋流的混合效应仅影响靠近海面的水体。随着混合区水温升高，该区域的水会膨胀，导致海面水位上升。问题是，它会上升多少？

我们假设只有温跃层以上的水体受到影响。这是气候科学中的一个主要问题：全球变暖影响的水深是多少？水温会升高多少？我们暂时假设只有温跃层以上的水体受到影响，尽管温跃层的深度会因地理位置不同而变化很大。

水的体积热膨胀系数β表示水的体积随温度升高的增加量。它并非一个常数，而是随温度升高而增大。这意味着随着水温升高，其膨胀速率也会增加。在平均水温 18°C 时，海水的热膨胀系数约为 2.3x10^(-4)/°C。当温度高于 18°C 时，该系数会更大。由于海水中溶解了盐离子，海水的β值略高于淡水。这些离子倾向于相互排斥，从而增大了β值。

在加热之前，温跃层以上水体的体积为

![$$ Vo=\mathrm{Ah} $$](img/456962_2_En_13_Chapter_TeX_Equ5.png)

(13-5)

其中 Vo 是温跃层以上水体未加热时的体积，A 是水柱的横截面积，h 是从海面到温跃层的深度。加热后，体积变为 Vo+ΔV，其中ΔV 是体积变化量。体积变化量为

![$$ \varDelta V=\upbeta \mathrm{Vo}\Delta \mathrm{T}=\upbeta \mathrm{Ah}\Delta \mathrm{T} $$](img/456962_2_En_13_Chapter_TeX_Equ6.png)

(13-6)

其中ΔV 是体积变化量，ΔT 是温度变化量。由于水柱中的水体受到周围海水的约束（所有水体都在膨胀），ΔV 只能向上扩展，因此高度变化量Δh 为

![$$ \varDelta h=\frac{\Delta V}{A} $$](img/456962_2_En_13_Chapter_TeX_Equ7.png)

(13-7)

![$$ \varDelta h=\upbeta \mathrm{h}\Delta \mathrm{T} $$](img/456962_2_En_13_Chapter_TeX_Equ8.png)

(13-8)

将β=2.3x10^(-4)/°C 和ΔT=1.0°C 代入公式 13-8，我们得到不同温跃层深度 h 对应的海平面上升值如下：

| **假设的温跃层深度 h (米)** | **ΔT=1.0°C 时海平面上升 Δh (厘米)** |
| --- | --- |
| 75 | 1.7 |
| 200 | 4.6 |
| 1000 | 230 |

这个模型或计算本身并没有太多不确定性；它相当直接。唯一的问题是我们假设的温跃层深度。短期内，海洋在 1000 米（6000 英尺）深度处整体升温 1 摄氏度似乎不太可能。因此，如果我们预计在 200 米深度处升温 1°C，那么海平面将上升约 4.6 厘米。如果我们预计温跃层温度升高约 2°C，那么未来由于海水膨胀，海平面可能会上升 9-10 厘米。

别忘了，我们还需要应对气候变化最关键的效应之一：陆地上冰和雪的融化及其径流汇入海洋。在这方面，格陵兰岛似乎是一个特别成问题的区域。根据美国国家冰雪数据中心（NSIDC.org）的数据，格陵兰冰盖最厚处超过 3 公里（1.9 英里），包含约 290 万立方公里（69.6 万立方英里）的冰。如果整个格陵兰冰盖融化，并且融水流入海洋，海平面将上升约 7.4 米（24 英尺）。



```
plt.text(43,-22,r'18$^\circ$C (64$^\circ$F)',color='r')
^\circ 是温度符号。此行表示 18°C (64°F)
plt.text(-42,20,'water column',rotation=90,weight='bold',color='b')
rotation=90 属性将文本旋转 90 度。
weight=bold 属性使文本加粗。
plt.text(-70,-40,'\u0394h', weight='bold')
\u0394 是 Δ 的 Unicode 编码
#-----------------------------------------------清单 13-11 上升的海洋
import numpy as np
import matplotlib.pyplot as plt
plt.axis([-75,75,50,-50])
plt.axis('off')
plt.grid(False)
a=20
b=5
p1=0
p2=180*np.pi/180
dp=.2*np.pi/180
#----------------------------------------------------------椭圆
xplast=a
yplast=0
for p in np.arange(p1,p2,dp):
xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
yp=np.abs(a*b*(a*a+b*b/(np.tan(p))**2.)**-.5)
if p>np.pi/2.:
xp=-xp
plt.plot([xplast-40,xp-40],[yplast-40,yp-40],color='r')
plt.plot([xplast-40,xp-40],[-yplast-40,-yp-40],color='r')
xplast=xp
yplast=yp
#----------------------------------------------------------椭圆
xplast=a
yplast=0
for p in np.arange(p1,p2,dp):
xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
yp=np.abs(a*b*(a*a+b*b/(np.tan(p))**2.)**-.5)
if p>np.pi/2.:
xp=-xp
plt.plot([xplast-40,xp-40],[yplast-40+10,yp-40+10],color='b')
plt.plot([xplast-40,xp-40],[-yplast-40+10,-yp-40+10],color='b')
xplast=xp
yplast=yp
plt.plot([-60,-60],[-40,-30],color='r')
plt.plot([-20,-20],[-40,-30],color='r')
#----------------------------------------------------------椭圆
xplast=a
yplast=0
for p in np.arange(p1,p2,dp):
xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
yp=np.abs(a*b*(a*a+b*b/(np.tan(p))**2.)**-.5)
if p>np.pi/2.:
xp=-xp
plt.plot([xplast-40,xp-40],[yplast+40,yp+40],color='b')
plt.plot([xplast-40,xp-40],[-yplast+40,-yp+40],color='b')
xplast=xp
yplast=yp
plt.plot([-60,-60],[-30,40],color='b')
plt.plot([-20,-20],[-30,40],color='b')
plt.plot([-60,-60],[-30,40],color='b')
plt.plot([-20,-20],[-30,40],color='b')
#----------------------------------------------------------椭圆
xplast=a
yplast=0
for p in np.arange(p1,p2,dp):
xp=np.abs(a*b*(b*b+a*a*(np.tan(p))**2.)**-.5)
yp=np.abs(a*b*(a*a+b*b/(np.tan(p))**2.)**-.5)
if p>np.pi/2.:
xp=-xp
plt.plot([xplast-40,xp-40],[yplast-43,yp-43],linestyle='-.',color='r')
plt.plot([xplast-40,xp-40],[-yplast-43,-yp-43],linestyle='-.',color='r')
xplast=xp
yplast=yp
plt.plot([-60,-60],[-30,40],color='b')
plt.plot([-20,-20],[-30,40],color='b')
#------------------------------------------------------温度轴
plt.plot([20,20],[-40,40],color='k')
plt.arrow(20,-40,50,0,head_length=3,head_width=2,color='k')
#------------------------------------------------------温跃层
plt.plot([60,60],[-40,-30],linestyle='-.',color='r')
plt.plot([60,30],[-30,-25],linestyle='-.',color='r')
plt.plot([30,25],[-25,40],linestyle='-.',color='b')
#-----------------------------------------------------------标签
plt.text(25,-42,'water temperature',color='k')
plt.text(-15,-41,'water surface')
plt.text(25,-32,'mixing zone',weight='bold',color='r')
plt.text(-16,41,'ocean bottom')
plt.text(43,-22,r'18$^\circ$C (64$^\circ$F)',color='r')
plt.text(29,40,r'4$^\circ$C (39$^\circ$F)',color='b')
plt.text(-42,20,'water column',rotation=90,weight='bold',color='b')
plt.text(-14,-29,'thermocline',weight='bold', color='k')
plt.text(-67,-33,'h', weight='bold')
plt.text(-70,-40,'\u0394h', weight='bold')
plt.show()
清单 13-3
上升的海洋
```

## 全球气候模型

图 13-6 所示的简单全球气候模型将地球表示为一个具有均匀温度和均匀分布热特性的集总质量。尽管我们知道这些并非均匀分布，但若将其视为有效的全球平均值，这仍是一个合理的表示。我们假设地球已达到热平衡状态，其温度在现有大气中任何温室气体的影响下保持不变。但如果温室气体发生变化，地球的温度会改变多少呢？我们可以写出以下方程：

![$$ \mathrm{C}\frac{\varDelta T}{dt}+\lambda \varDelta T=\varDelta Q $$](img/456962_2_En_13_Chapter_TeX_Equ9.png)

(13-9)

![](img/456962_2_En_13_Fig6_HTML.jpg)

一幅示意图描绘了一个全球气候模型。中心阴影圆内有 C、ΔT，而左上和右上方向有两个箭头分别指向它，代表 ΔQ 反馈和 ΔGHGs。

图 13-6

一个简单的全球气候模型

C 是地球的热容量；ΔQ 是由温室气体变化引起的额外加热；ΔT 是由 ΔQ 引起的温度变化；λΔT 是反照率的影响。方程 13-10 表明，由温室气体变化引起的加热增量 *ΔQ* 一部分用于加热地球，另一部分则被反照率效应抵消。我强调*变化*一词是为了说明，在上述方程中，我们关注的是大气中温室气体水平和 T 的*变化*。重写 (13-10)

![$$ \mathrm{C}\frac{\varDelta T}{dt}=\varDelta Q-\lambda \varDelta T $$](img/456962_2_En_13_Chapter_TeX_Equ10.png)

(13-10)

量 λΔT 是一个反馈项。它代表了响应 ΔQ 而发生的反照率过程。当 λ 为正时，从方程 13-11 可以看出，λΔT 项从 ΔQ 中减去，从而减少加热并产生冷却效应。

如果我们将讨论限制在 CO[2] 是唯一会变化的温室气体，那么对于植被而言，大气中 CO[2] 的增加会导致植被额外生长，从而吸收 CO[2]。这将降低 CO[2] 水平并削弱温室效应（正 λ，负反馈）。如果 λ 为负，则会增加加热。例如，反射性冰雪的融化会暴露出其下更暗的物质，如冻原。这会产生变暖效应（负 λ，正反馈）。总 λ 是红外辐射和反照率的总和，

![$$ \uplambda ={\uplambda}_{IR}+{\uplambda}_{\mathrm{植被}\ \mathrm{生长}}+{\uplambda}_{\mathrm{云}\ \mathrm{覆盖}}+{\uplambda}_{\mathrm{冰雪}\ \mathrm{融化}}+\dots .. $$](img/456962_2_En_13_Chapter_TeX_Equ11.png)

(13-11)

表 13-2 显示了一些反照率值。这些数字应视为粗略估计，仅用于说明目的。随着进一步研究，这些数值有望得到修正，并且会有更多信息被了解。

表 13-2

反照率

| 特征 | 红外辐射 (W/m²)/°K | 反照率 λ (W/m²)/°K |
| --- | --- | --- |
| 向太空的红外辐射 | +3.7 |   |
| 水蒸气 | -1.3 | -.24 |
| 云覆盖 | 未知 | 未知 |
| 云顶高度 | 未知 | 未知 |
| 冰雪融化 | 未知 | -.26 |
| 植被生长 | 未知 | 未知 |
| **总计** | **+2.4** | **-.5** |



为什么温室气体增加导致的额外加热所产生的红外辐射进入太空的量没有更大？毕竟，太阳辐射的 30%被地球的反照率重新辐射回太空。为什么温室气体引起的温度升高所产生的红外再辐射如此之小？这是因为当红外辐射从地球表面上升时，其中一部分被温室气体反射回地面；它们将部分额外储存的热量反射回地球表面，在那里被重新辐射回温室气体，如此循环。这减少了离开地球的热量。

关于反照率效应的数据是零散的。例如，植被生长的反照率取决于植被类型、生长地点、一年中的季节以及其他因素。或许现在就对全球范围内的这种反照率给出一个平均值还为时过早。冰雪的情况也是如此。

地球的热容量 C 也是不确定的。地球将能量储存在大气、地面和水中，主要是海洋中。以下是一些数据：

| **组成部分** | **C (瓦特-年)/(米**^(**2**)**°K)** |
| --- | --- |
| 地面至 3 米深度 | .04 |
| 大气层 | .3 |
| 海洋：表面至 45 米深度 | 4.0 |
| 海洋：45-450 米深度 | 40 |
| 海洋：450 米至海底 | 300 |

海洋在储存能量方面扮演着非常重要的角色，并且远远超过其他组成部分。而这在很大程度上取决于我们假设储存能量的水深。如前所述，大部分海水加热发生在温跃层之上。如果我们假设这个深度为 45 米，我们将取 4.0 作为该组成部分的数值。因此，我们将使用的 C 值为

![$$ \mathrm{C}=.04+.3+4.0=4.34 $$](img/456962_2_En_13_Chapter_TeX_Equ12.png)

(13-12)

接下来，我们将关注ΔQ，即大气中 CO[2]水平增加所导致的额外大气加热。ΔQ 的单位是瓦特/平方米。1990 年，CO[2]的水平为 350 ppm。据估计，在 2030 年至 2080 年间的某个时候，它将增加到 600 ppm。如果我们以 2055 年作为达到该水平的年份，我们可以写出 CO[2]与时间 t（以年为单位）的如下关系式：

![$$ CO2\left(\mathrm{t}\right)=350+\frac{600-350}{65}\ \mathrm{t}=350+3.84\ \mathrm{t} $$](img/456962_2_En_13_Chapter_TeX_Equ13.png)

(13-13)

其中 t 是从 1990 年开始的年数。因此我们看到，根据上述估计，大气中 CO[2]的增加速率约为每年 3.84 ppm。众所周知，大气中捕获的额外热量随 CO[2]呈对数增长，

![$$ \varDelta Q=4=\mathrm{A}\ \ln \left(\frac{CO2(t)}{CO2\left(t=0\right)}\right)=\mathrm{A}\ \ln (2) $$](img/456962_2_En_13_Chapter_TeX_Equ14.png)

(13-14)

其中 A 是一个常数。同时，计算表明，CO[2]每翻一番，CO[2]的增加就会给ΔQ 增加约 4 瓦特/平方米。因此，

![$$ 4=\mathrm{A}\ \ln (2) $$](img/456962_2_En_13_Chapter_TeX_Equ15.png)

(13-15)

![$$ \mathrm{A}=5.77 $$](img/456962_2_En_13_Chapter_TeX_Equ16.png)

(13-16)

综合以上内容，方程 13-15 变为

![$$ \varDelta Q=5.77\ \ln \left(\frac{350+3.84t}{350}\right) $$](img/456962_2_En_13_Chapter_TeX_Equ17.png)

(13-17)

![$$ \varDelta Q=5.77\ \ln \left(1+.011\mathrm{t}\right) $$](img/456962_2_En_13_Chapter_TeX_Equ18.png)

(13-18)

重写方程(13-10)，

![$$ \frac{\varDelta T}{dt}+\frac{\lambda }{C}\varDelta T=\frac{\varDelta Q}{C} $$](img/456962_2_En_13_Chapter_TeX_Equ19.png)

(13-19)

结合方程(13-19)，

![$$ \frac{d\varDelta T}{d t}+\frac{\lambda }{C}\ \varDelta T=\frac{5.77}{C}\ln \left(1+.011\mathrm{t}\right) $$](img/456962_2_En_13_Chapter_TeX_Equ20.png)

(13-20)

在 100 年的时间跨度内，方程(13-21)右侧的函数 ln(1+.011t)几乎是线性的。它可以近似为

![$$ \ln \left(1+.011\mathrm{t}\right)\cong .00742\ \mathrm{t} $$](img/456962_2_En_13_Chapter_TeX_Equ21.png)

(13-21)

将(13-22)代入(13-21)，

![$$ \frac{d\varDelta T}{d t}+\frac{\lambda }{C}\ \varDelta T=.0428\ \frac{t}{C} $$](img/456962_2_En_13_Chapter_TeX_Equ22.png)

(13-22)

这个方程很容易通过拉普拉斯变换求解。对两边进行变换，

![$$ \mathrm{S}\ \varDelta T\left(\mathrm{s}\right)\hbox{--} \varDelta T(0)+\frac{\lambda }{C}\ \varDelta T\left(\mathrm{s}\right)\kern0.5em =\frac{.0428}{C}\ \frac{1}{s²} $$](img/456962_2_En_13_Chapter_TeX_Equ23.png)

(13-23)

ΔT(0)是时间=0（1990 年）时的温度变化，我们将其作为参考点，因此

![$$ \varDelta T(0)=0 $$](img/456962_2_En_13_Chapter_TeX_Equ24.png)

(13-24)

重新整理(3-24)得到

![$$ \varDelta T\left(\mathrm{s}\right)=\frac{.0428}{C}\ \mathrm{s}2\left(\mathrm{s}+\uplambda /\mathrm{C}\right) $$](img/456962_2_En_13_Chapter_TeX_Equ25.png)

(13-25)

通过部分分式对(13-26)求逆变换

![$$ T(t)=\frac{.0428{\tau}²}{C}\left[\ \frac{t}{\tau }-\left(1-\mathrm{e}-\mathrm{t}/\uptau \right)\ \right] $$](images/456962_2_En_13_Chapter/456962_2_En_13_Chapter_TeX_Equ26.png)

(13-26)

其中τ= C/λ是时间常数（年）。τ是衡量系统对输入响应快慢的指标。τ值越大意味着热惯性越大。例如，如果在时间 t=0 时温室气体加热激增，那么当 t=τ时，由此产生的温度变化ΔT 将达到其最终值的 63.2%。如果τ更大，系统达到该值所需的时间就更长。在我们的模型中，由方程 13-26 表示，τ=C/λ。地球的热容量越大，ΔT 达到其最终值所需的时间就越长，因为温室气体激增引起的更多热量输入被地球吸收，主要是被海洋吸收。为温跃层选择更大的深度会得到更大的 C 和更大的时间常数。

![](img/456962_2_En_13_Fig7_HTML.jpg)

温度变化ΔT 相对于时间（年）的折线图。它绘制了 10 条从原点辐射出的向上递增的线。顶部的 C=4 线呈线性上升。下方的其他曲线呈轻微的下凸趋势，底部的 C=200 曲线在右侧达到不同的点。

图 13-7

方程 13-26 的解，由代码清单 13-4 生成



图 13-7 展示了由代码清单 13-4 生成的方程 13-26 的解。C 是地球的热容量（单位：瓦-年/平方米-开尔文）。λ=1.9 是地球反照率的总和（单位：瓦/平方米-开尔文）。假设在 t=0 时刻，大气中的 CO[2] 浓度翻倍。CO[2] 的增加会额外带来约 4 瓦/平方米的全球变暖效应，从而产生全球温度增量 ΔT，如上图所示，对应不同的 C 值。例如，C=4 对应于海洋加热变化至温跃层深度 45 米的情况。20 年后，地球的全球平均温度预计将比 t=0 时的温度升高约 0.40°C。正如预期，对于更大的 C 值，地球温度变化响应更慢。因此，热容量 C 起到热惯性的作用；它减缓了变化过程。需要强调的是，由于几乎所有相关参数都缺乏可靠数据，本分析及其显示的结果具有很大的不确定性。此处进行分析是为了展示一种进行气候预测的简单方法。参见代码清单 13-4。

```
#-----------------------代码清单 13-12 显示方程 13-26
import numpy as np
import matplotlib.pyplot as plt
plt.axis('on')
plt.grid(True)
plt.axis([0,100,0,2])
#-----------------------------------------------------------------解
lam=1.9 #----lambda
for c in np.arange(4,200,20): #---c=地球热容量
tau=c/lam #------------------tau-时间常数
for t in np.arange(0,100,1):       #----t=时间
dt=(.0428*tau*tau/c)*((t/tau)-(1.0-np.exp(-t/tau))) #-温度变化
plt.scatter(t,dt,s=5,color='r')
#-----------------------------------------------------------标签
plt.xlabel('时间 (年)')
plt.ylabel('温度变化 \u0394T ($^\circ$C)')
plt.text(7,1.60,r'$\lambda$=1.9')
plt.title('方程 (13-27)')
plt.text(60,.24,'C=200')
plt.text(29,.8,'C=4')
plt.show()
代码清单 13-4
显示方程 13-26
```

## 总结

你回顾了地球温度波动的历史——变暖与变冷。你在过去艺术家的画作中看到了这方面的证据。你也了解了当今环境数据是如何收集的。你了解到全球变暖带来的最令人不安的威胁是格陵兰岛及其 1.9 英里厚的冰盖。当它融化，我们不得不应对 24 英尺的海平面上升时，会发生什么？我们可以尽可能多地学习，但我们将对此采取什么行动？这个问题的原因无可争议；它是人为的。看来解决方案也必须是人为的。减少排放到大气中的温室气体可能是一种解决方案，但已经存在于大气中的所有 CO[2]、甲烷和其他温室气体又该如何处理？电动汽车会有所帮助，但电力必须来自某个地方。风车和太阳能电池板会有所帮助，但当风不吹、太阳不照耀时会发生什么？必须为此类情况准备备用系统，或者准备大量电池，这意味着我们将不得不拥有可再生能源和燃料驱动的并行能源系统。这将导致电力价格大幅上涨，从根本上改变我们的生活方式。或者，这可能不可避免，我们可能不得不重新使用核能。由于问题是人为的，解决方案很可能也必须是人为的。

# 14. 种群动态

本章包含几个模拟种群生物学和生态学中种群动态的程序。它可以是人类、鲸鱼或蚜虫的种群，任何以离散步骤或连续过程经历增长的种群。

## 序贯增长

程序 GGROWTH 绘制了遵循序贯增长过程的种群规模变化。种群规模从一代到下一代的变化以离散步骤、按顺序发生，并且代际之间没有重叠。例如，美国的人口就不是序贯增长的例子，因为总体人口规模是连续变化的。多年生植物的种群是序贯增长的例子，因为每一代都在一个明确的生长季节内生长，代际之间的时间间隔为一年。

方程 14-1（一个几何方程）是一个可用于描述此类增长过程的基本模型：

![$$ \mathsf{N}\left(\mathsf{i}\right)=\left(\mathsf{ggr}\right)\mathsf{N}\left(\mathsf{i}-\mathsf{1}\right) $$](img/456962_2_En_14_Chapter_TeX_Equ1.png)

(14-1)

这表明第 i 代的种群规模仅仅是前一代（i-1）规模的倍数。量 ggr 被称为几何增长率。它等于从一代到下一代的出生数与死亡数之差：

![$$ \mathsf{ggr}=\mathsf{births}\hbox{--} \mathsf{deaths} $$](img/456962_2_En_14_Chapter_TeX_Equ2.png)

(14-2)

方程 14-1 和 14-2 构成了一个基本模型，因为它们假设

![](img/456962_2_En_14_Fig1_HTML.jpg)

一个种群数量与 0 到 10 代关系的折线图。它绘制了 GGR = 2.0 的 5 条上升曲线，GGR = 1 的一条水平线，以及 GGR = 0.2 的 4 条趋向于 0 的下降曲线。所有线条都从种群数量 = 500 开始。

图 14-1

10 个几何增长率（范围从 0.2 到 2.0，步长为 0.2）下的种群数量与世代的关系。起始种群数量为 500。当 GGR=1 时，种群数量随世代没有变化，因为我们根据方程 14-1 定义了 GGR。如果 GGR < 1，每一代都将比前一代小，因此种群最终会灭绝。对于 GGR > 1，种群将无限增长。从 GGR=2 的曲线可以看出，当 GGR=2 时，种群在一代内翻倍，从 500 增加到 1000。该图由代码清单 14-1 生成。

*   增长*率*不依赖于种群规模。
*   增长率不依赖于种群的年龄结构。
*   第 (i) 代的规模仅取决于 ggr 和第 (i-1) 代的规模。忽略了一年以上前各代的延迟效应。参见图 14-1。

在下面的“列表”部分中，定义了世代 `gen[]` 和种群 `pop[]` 列表。gen 有 11 个元素，包括初始的第 0 个元素。它们按顺序定义为 0, 1, 2……10。pop 列表具有相同数量的元素，但显示的值是占位符；它们仅用于定义 pop 列表中的元素数量，并将被替换。第一个循环使几何增长率 `ggr` 从 0.2 循环到 2.0，步长为 0.2。“列表”部分中 `for ggr` 循环显示的值是 2.01，而不是 2.0，因为 Python 会舍入误差，如果不将 0.01 加到 2.0 上，最终值将被遗漏。`pop[0]` 是起始种群数量。列表，包括使用列表绘图，在第一章 1 中讨论。该程序的核心是方程 `pop[i]=pop[i-1]*ggr`，它将种群从一代带到下一代。



```
#---------------------------------------------------列表 GGR
import numpy as np
import matplotlib.pyplot as plt
plt.axis([0,10,0,1000])
plt.axis('on')
plt.grid(True)
#--------------------------------------------列表
gen=[0,1,2,3,4,5,6,7,8,9,10]
pop=[0,1,2,3,4,5,6,7,8,9,10]
for ggr in np.arange(.2,2.01,.2): #10 个 GGR 值下种群数量与世代的关系
pop[0]=500                    #--初始种群数量
for i in np.arange(1,11):     #-计算 11 个世代的种群数量
pop[i]=pop[i-1]*ggr     #-----方程 (14-1)
plt.plot(gen,pop)    #--绘制 11 个 GGR 值下种群数量与世代的关系图
#---------------------------标签
plt.xlabel('世代')
plt.ylabel('种群数量')
plt.text(4.5,515,'GGR=1')
plt.text(.2,30,'GGR=.2')
plt.text(.2,900,'2.0')
plt.show()
列表 14-1
几何增长率
```

## 植物

植物生长是一个具有年龄依赖性的序贯生长示例。程序 PLANTS 绘制了每年再生的多年生植物种群数量的变化。这里的生长模型包含了前两代的影响，包括种子产量、存活率和发芽率的差异。该概念可以轻松扩展，以包含更多世代或遵循更复杂年龄依赖性属性的序贯生长模型的其他类型种群。

每年夏季的生长季节都会产生新一代植物。从初始种群 N(0) 开始，次年夏季你将拥有 N(1) 株植物。接下来的夏季，你将拥有 N(2) 株植物，依此类推，使得在第 i 个生长季节你将拥有 N(i) 株植物。这些都将成为 N[] 列表中的元素。

在每个夏季结束时，种群会留下每株植物的种子数量 **spr**。Spr 被称为种子产量率。在接下来的冬季，部分种子会因天气、疾病、捕食等其他环境因素而死亡。能够存活过冬的种子比例为 **wsr**，即冬季存活率。在接下来的春季，只有一部分存活下来的种子会发芽并产生新植物。这些是“一年生种子”。它们以每粒种子 **grl** 株植物的速率发芽。部分种子能存活两年。这些被称为“两年生种子”，它们以每粒种子 **gr2** 株植物的速率发芽并产生新植物。（假设超过两年的种子不会发芽。）

程序 PLANTS 针对上述参数的指定值，绘制植物种群的增长或衰退情况。它还绘制了每个夏季生长季节开始时可用于发芽的种子数量。

方程 14-3 是该过程的生长模型。它表达了第 i 个生长季节的植物数量 N(i) 与前两个季节的植物数量 N(i-1) 和 N(i-2) 之间的关系：

N(i) = (gr1)(wsr)(spr)N(i-1) + (gr2)(wsr)(1-gr1)(wsr)(spr)N(i-2)

= (一年生种子的贡献) + (两年生种子的贡献)     (14-3)

虽然方程 14-3 看起来复杂，但通过检查右侧的两项可以轻松理解。第一项是一年生种子（在第 (i-1) 年落入土壤的种子）对第 i 个生长季节植物种群的贡献。第二项是两年生种子（在第 (i-2) 年落入土壤的种子）的贡献。表 14-1 对此进行了解释。

表 14-1

方程解释

| (spr)N(i-1) | 上一个生长季节结束时植物产生的种子数量 |
| (wsr)(spr)N(i-1) | 存活过上一个冬季的种子数量（一年生种子） |
| (gr1)(wsr)(spr)N(i-1) | 在第 i 个生长季节发芽并产生新植物的一年生种子数量 |
| (spr)N(i-2) | 两个季节前产生的种子数量 |
| (wsr)(spr)N(i-2) | 两个冬季前存活过冬的种子数量 |
| (1-gr1)(wsr)(spr)N(i-2) | 两个冬季前存活过冬但未在下一个生长季节发芽的种子数量 |
| (wsr)(1-gr1)(wsr)(spr)N(i-2) | 这些种子中存活过下一个冬季的数量（两年生种子） |
| (gr2)(wsr)(1-gr1)(wsr)(spr)N(i-2) | 在第 i 个生长季节发芽并产生新植物的两年生种子数量 |

假设 spr（种子产量率）和 wsr（冬季存活率）对于第 (i-1) 代和第 (i-2) 代是相同的。发芽率 gr1 和 gr2 不同，因为可以预期较老的 gr2 种子发芽率较低。见图 14-2。

![](img/456962_2_En_14_Fig2_HTML.jpg)

N = 植物数量与 0 到 10 年的折线图。它绘制了一条向上凹的递增曲线，对应 spr = 3；一条逐渐趋于 0 的曲线，对应 spr = 1.8；以及一条急剧下降至 0 的曲线，对应 spr = 0.25。所有曲线均从 N = 100 开始。

图 14-2

三种不同种子产量率 (spr) 下植物种群的增长。冬季存活率 wsr=.8，前一代发芽率 gr1=.5，前两代发芽率 gr2=.25。曲线显示，当 spr = .25 时，种群将迅速灭绝；当 spr = 1.8 时，种群最终会灭绝；当 spr = 3 时，种群将增长。这些曲线取决于冬季存活率 (wsr) 和前两代的增长率 (gr1 和 gr2)。由列表 14-2 PLANTS 生成。

```
#-------------------------------------------------------------PLANTS
import numpy as np
import matplotlib.pyplot as plt
plt.axis([0,10,0,1200])
plt.axis('on')
plt.grid(True)
wsr=.8
gr1=.5
gr2=.25
#--------------------------------------------列表
gen=[0,1,2,3,4,5,6,7,8,9,10]
N=[0,1,2,3,4,5,6,7,8,9,10]
#----------------------------------------------------------spr=.25
spr=.25
N[0]=100
N[1]=spr*wsr*gr1*N[0]
N[2]=spr*wsr*gr1*N[1]+spr*wsr*wsr*gr2*(1-gr1)*N[0]
for i in np.arange(3,11,1):
N[i]=spr*wsr*gr1*N[i-1]+spr*wsr*wsr* gr2*(1-gr1)*N[i-2]
plt.plot(gen,N, color='g')
#----------------------------------------------------------spr=1.8
spr=1.8
N[0]=100
N[1]=spr*wsr*gr1*N[0]
N[2]=spr*wsr*gr1*N[1]+spr*wsr*wsr*gr2*(1-gr1)*N[0]
for i in np.arange(3,11,1):
N[i]=spr*wsr*gr1*N[i-1]+spr*wsr*wsr* gr2*(1-gr1)*N[i-2]
plt.plot(gen,N, color='g')
#----------------------------------------------------------spr=3
spr=3
N[0]=100
N[1]=spr*wsr*gr1*N[0]
N[2]=spr*wsr*gr1*N[1]+spr*wsr*wsr*gr2*(1-gr1)*N[0]
for i in np.arange(3,11,1):
N[i]=spr*wsr*gr1*N[i-1]+spr*wsr*wsr* gr2*(1-gr1)*N[i-2]
plt.plot(gen,N, color='g')
#---------------------------标签
plt.xlabel('年份')
plt.ylabel('N = 植物数量')
plt.text(6,515,'spr=3')
plt.text(4,90,'spr=1.8')
plt.text(1.1,13,'spr=.25')
plt.text(1,1000,'wsr=.8')
plt.text(1,900,'gr1=.5')
plt.text(1,800,'gr2=.25')
plt.title('PLANTS')
plt.show()
列表 14-2
程序 PLANTS
```



## 昆虫

在本节中，你将考虑一个遵循序贯增长模型的种群案例，其中净增长率（出生数减去死亡数）并非恒定，而是取决于种群规模。随着种群规模增大，个体间对食物的竞争加剧，捕食者的效率提高等，导致死亡率上升、出生率下降。因此，净出生率将会降低。例如，考虑一个遵循以下形式增长模型的蚜虫种群：

![$$ \mathsf{N}\left(\mathsf{i}+\mathsf{1}\right)=\mathsf{g}\left[\mathsf{N}\left(\mathsf{i}\right)\right]\ \mathsf{N}\left(\mathsf{i}\right) $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ3.png)

(14-4)

![$$ \mathsf{gr}\left[\mathsf{N}\left(\mathsf{i}\right)\right]=\mathsf{a}\hbox{--} \mathsf{bN}\left(\mathsf{i}\right) $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ4.png)

(14-5)

其中 gr[N(i)] 是净增长率（出生数减去死亡数），a 和 b 是常数。

如果种群规模对增长率*率* gr 没有影响，则 b 为零，a 将等于 ggr，即列表 14-1 中定义的几何增长率。这就是当种群规模对增长率没有影响时出现的*内在*增长率。方程 14-5 中的参数 b 用于解释种群规模对增长率的影响，通常大于零，这意味着净增长率随种群规模增大而降低。如果 b 为负，增长率将随种群规模增大而增加，这种情况可定义为爆炸性增长。b 通常远小于 a，因为在方程 14-5 中它乘以 N(i)，而 N(i) 通常是一个大数。将方程 14-5 代入方程 14-4 得到增长模型：

![$$ \mathsf{N}\left(\mathsf{i}+\mathsf{1}\right)=\left[\ \mathsf{a}-\mathsf{bN}\left(\mathsf{i}\right)\ \right]\ \mathsf{N}\left(\mathsf{i}\right) $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ5.png)

(14-6)

示例 1 如图 14-3 所示。

![](img/456962_2_En_14_Fig3_HTML.jpg)

一个双轴折线图，显示昆虫数量 N 和增长率随 0 到 10 代的变化。图中绘制了一条上升线和一条下降线，均带有波动。昆虫数量在 400 到 900 之间波动，增长率在 0.5 到 2.5 之间。两者均有尖锐的波峰和波谷。数值为估算值。

图 14-3

该图显示了遵循增长模型方程 14-5 和 14-6 的昆虫种群。由列表 14-3 生成。种群初始值为 500。当它增长到第一代时，方程 14-5 中的增长率 gr 降低，使得第一代之后种群数量减少。种群规模 N 以绿色显示，增长率 gr 以红色显示。随着 N 减少，增长率增加。然后种群恢复，循环再次开始。

此列表中值得关注的是设置和标注双纵轴的方法。相关行以粗体显示。

```
#--------------------------------------------------------INSECTS
import numpy as np
import matplotlib.pyplot as plt
plt.axis([0,10,0,1000])
plt.axis('on')
plt.grid(True)
#--------------------------------------------Lists
gen=[0,1,2,3,4,5,6,7,8,9,10]
N=[0,1,2,3,4,5,6,7,8,9,10]
gr=[0,1,2,3,4,5,6,7,8,9,10]
a=3.5
b=.0035
N[0]=500
gr[0]=a-b*N[0]
N[1]=gr[0]*N[0]
gr[1]=a-b*N[1]
N[2]=gr[1]*N[1]
plt.xlabel('Generations')
for i in np.arange(2,11,1):
gr[i-1]=a-b*N[i-1]
N[i]=gr[i-1]*N[i-1]
print(i,'gr[i-1]=',gr[i-1],N[i])
gr[10]=a-b*N[10]
plt.ylabel('N = number of insects', color='g')
plt.plot(gen,N,color='g')
plt.twinx()
plt.ylabel('Growth Rate',color='r')
plt.axis(ymax=6)
plt.plot(gen,gr,color='r')
#--------------------------------------------------------title
plt.title('INSECTS')
plt.show()
列表 14-3
程序 INSECTS
```

**示例 2：**

尝试另一次运行，但这次使用以下数值：

N[0] = 100

a=3.25

b=.0034

除了初始种群规模 N[0] 的大小外，这些数值与之前相同，但它们产生了截然不同的响应。见图 14-4。

![](img/456962_2_En_14_Fig4_HTML.jpg)

一个折线图，显示昆虫数量 N 和增长率随 0 到 10 代的变化。昆虫数量从 (0, 120) 上升，并在 420 到 860 之间波动；增长率从 (0, 3.1) 下降，并在 0.5 到 2 之间波动。两者均有尖锐的波峰和波谷。数值为估算值。

图 14-4

响应的性质从振荡型转变为仅在两代内快速上升至近乎稳态。然后继续呈现振荡型。由于此示例中的参数 a 和 b 与示例 1 几乎相同，可以推断你正接近某种过渡点。

**示例 3：**

这里将代数扩展到 50 代，并观察 a = 2.7、3.0、3.3 和 3.5 时的响应。见图 14-4 至 14-8。

![](img/456962_2_En_14_Fig8_HTML.jpg)

一个折线图，显示昆虫数量 N 和增长率随 0 到 50 代的变化。昆虫数量从 (0, 130) 上升到 (2, 600)。增长率从 (0, 2.6) 下降到 (2, 1)。两条曲线随后水平移动，带有尖锐的波峰和波谷，其振幅逐渐增大。数值为估算值。

图 14-8

这里，种群数量和增长率都逐渐增强为越来越大的振荡。

![](img/456962_2_En_14_Fig7_HTML.jpg)

一个折线图，显示昆虫数量 N 和增长率随 0 到 50 代的变化。昆虫数量从 (0, 130) 上升到 (2, 690)。增长率从 (0, 2.6) 下降到 (2, 0.9)。两者随后水平移动，波峰和波谷逐渐增大，然后保持恒定。数值为估算值。

图 14-7

这里 a=3.3。种群数量上升到约 680 的稳态，然后转变为剧烈振荡。

![](img/456962_2_En_14_Fig6_HTML.jpg)

一个折线图，显示昆虫数量 N 和增长率随 0 到 50 代的变化。昆虫数量从 (0, 130) 上升到 (3, 580)。增长率从 (0, 2.6) 下降到 (2, 1)。两条曲线随后水平移动，带有均匀的小波峰和波谷。数值为估算值。

图 14-6

这里 a=3.0。种群数量上升到围绕约 590 的稳态的轻微振荡。

![](img/456962_2_En_14_Fig5_HTML.jpg)

一个折线图，显示昆虫数量 N 和增长率随 0 到代数的变化。昆虫数量从 (0, 130) 上升到 (3, 520)。增长率从 (0, 2.4) 下降到 (3, 1)。两条曲线在初始微小波动后水平移动。数值为估算值。

图 14-5

这里 a=2.7。响应开始时呈振荡型，但逐渐衰减至稳态；增长率下降至 1 的稳态。正如预期，在稳态下，种群数量既不增加也不减少。

看来，种群规模的微小变化会与规模相关的增长率相互作用，从而在种群中诱发振荡。事实上，可以证明 a=3.0 的值是过渡点。当 a 高于 3.0 时，将导致振荡或混沌行为。当 a 小于 3.0 时，振荡可能不会发生，或者即使发生，最终也会消失。



## 鲸鱼

以下分析和数据取自 J.D. Murray 所著的 *《数学生物学》*（Springer-Verlag，纽约；1989 年）。国际捕鲸委员会通过以下方程对须鲸的种群动态进行建模：

![$$ \mathsf{N}\left(\mathsf{t}\right)=\left(\mathsf{1}-\mathsf{mr}\right)\mathsf{N}\left(\mathsf{t}-\mathsf{1}\right)+\mathsf{R}\left[\mathsf{N}\left(\mathsf{t}-\mathsf{TD}\right)\right]\mathsf{1} $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ6.png)

(14-7)

其中 N(t) 是时间 t 时性成熟鲸鱼的数量，mr 是死亡率，(1-mr)N(t-1) 是每年存活下来的鲸鱼比例。请注意，N(t) 并非须鲸的总种群数量；它仅指性成熟个体的数量。新生鲸鱼需要数年（TD 年）才能达到性成熟。右侧第二项是在 TD 年前出生、刚刚达到性成熟并在时间 t 时加入成年种群数量的鲸鱼数量。这一项在动态中引入了时间延迟 TD，其表达式为：

![$$ \mathsf{R}\left[\mathsf{N}\left(\mathsf{t}-\mathsf{TD}\right)\right]=\frac{1}{2}\ {\left(\mathsf{1}-\mathsf{mr}\right)}^{\mathsf{TD}}\mathsf{N}\left(\mathsf{t}-\mathsf{TD}\right)\ \left\{\ \mathsf{P}+\mathsf{Q}\left[\ \mathsf{1}-{\left(\frac{N\left(t- TD\right)}{K}\ \right)}^{\mathsf{z}}\ \right]\right\} $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ7.png)

(14-8)

其中

![$$ \left\{\ \mathsf{P}+\mathsf{Q}\left[\ \mathsf{1}-{\left(\frac{N\left(t- TD\right)}{K}\ \right)}^{\mathsf{z}}\ \right]\right\} $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ8.png)

(14-9)

是时间 t-TD 时雌性鲸鱼的*繁殖力*（每头成年雌性鲸鱼产生的后代数量）。K 是在无捕捞情况下会达到的平衡种群数量，P 是当 N(t-TD) = K 时出现的平衡繁殖力。Q 和 z 是解释繁殖力随种群数量变化的参数。当种群数量高于平衡值 K 时，繁殖力下降；当种群数量低于平衡值时，繁殖力上升。当种群数量降至非常低时，繁殖力达到最大值。

繁殖力乘以时间 t-TD 时成年鲸鱼种群中成年雌性鲸鱼的数量。假设雌雄数量相等，则为 N(t-TD)/2。因此，数量

![$$ \frac{N\left(t- TD\right)}{2}\ \left\{\ \mathsf{P}+\mathsf{Q}\ \left[\ \mathsf{1}-{\left(\frac{N\left(t- TD\right)}{K}\ \right)}^{\mathsf{z}}\ \right]\right\} $$](images/456962_2_En_14_Chapter/456962_2_En_14_Chapter_TeX_Equ9.png)

(14-10)

是在 t-TD 年产生的后代数量。由于这些幼鲸必须存活 TD 年才能在时间 t 达到性成熟，因此将上述结果乘以 (1-mr)^(TD) 即可得到存活至成熟并在第 t 年加入种群数量的幼鲸数量。

参数的典型数值为：

mr = .04

TD = 6

K = 600,000

Q = .9

P 并非独立参数，而是与 mr 和 TD 相关，因为在平衡状态下：

![$$ \mathsf{N}\left(\mathsf{t}\right)=\mathsf{N}\left(\mathsf{t}-\mathsf{1}\right)=\mathsf{K} $$](img/456962_2_En_14_Chapter_TeX_Equ10.png)

(14-11)

将方程 14-11 与方程 14-8 代入方程 14-7 可得：

![$$ \mathsf{P}=\mathsf{2}\mathsf{mr}{\left(\ \mathsf{1}-\mathsf{mr}\right)}^{-\mathsf{TD}} $$](img/456962_2_En_14_Chapter_TeX_Equ11.png)

(14-12)

使用上述数值，可得：

![$$ \mathsf{P}=.\mathsf{102} $$](img/456962_2_En_14_Chapter_TeX_Equ12.png)

(14-13)

清单 14-4 使用方程 14-12 自动计算 P。参见图 14-9。

![](img/456962_2_En_14_Fig9_HTML.jpg)

一张种群数量 N 与 0 到 100 年的折线图，绘制了 0.25、0.50、0.75 和 1.25 四条线。1.25 的线具有最高振幅的正弦波，而其他线则逐渐上升并保持水平，振幅依次递减。所有线在大约 0 到 3 年之间在 200 处有一段水平线。

图 14-9

此图由清单 14-4 绘制。它显示了在 TD=6 年后达到性成熟的须鲸种群的增长情况。N 是性成熟鲸鱼的数量。在此图中，假设它们在成长到成熟期间数量不变。这是从 0 到 TD（在清单 14-4 中为六年）的水平线。在那之后，它们加入鲸鱼种群的其余部分并为其增长做出贡献。参数 Q 和 z 决定了成年鲸鱼种群的繁殖力，即每头成年雌性鲸鱼产生的后代数量。如上所示，响应对于 z 非常敏感，随着 z 的增加，增长曲线从平滑（绿色和蓝色）过渡到振荡（红色和紫色）。这是可以预期的，因为 z 是方程 14-10 中的一个强参数，该方程给出了在 t-TD 年产生的后代数量。

```
#--------------------------------------------------------WHALES
import numpy as np
import matplotlib.pyplot as plt
plt.axis([0,100,0,1200])
plt.axis('on')
plt.grid(True)
#--------------------------------------------Lists
gen=[]
n=[]
for i in range(101):
gen.append(i)
n.append(i)
#------------------------------------------------parameters
mr=.04
TD=6
K=600
Q=.9
nstart=200
#------------------------------------------------axes
plt.axis([0,100,0,1200])
plt.axis('on')
plt.grid(True)
#------------------------------------------- starting values
for i in range(0,6,1):
gen[i]=i
n[i]=nstart
#------------------------------------------------analysis
p=2*mr*(1-mr)**-TD
z=.25
for i in np.arange(TD,101,1):
a=(1-mr)*n[i-1]
b=.5*n[i-TD]*(1-mr)**TD
c=p+Q*(1-(n[i-TD]/K)**z)
n[i]=a+b*c
gen[i]=i
plt.plot(gen,n,color='g')
z=.50
for i in np.arange(TD,101,1):
a=(1-mr)*n[i-1]
b=.5*n[i-TD]*(1-mr)**TD
c=p+Q*(1-(n[i-TD]/K)**z)
n[i]=a+b*c
gen[i]=i
plt.plot(gen,n,color='b')
z=.75
for i in np.arange(TD,101,1):
a=(1-mr)*n[i-1]
b=.5*n[i-TD]*(1-mr)**TD
c=p+Q*(1-(n[i-TD]/K)**z)
n[i]=a+b*c
gen[i]=i
plt.plot(gen,n,color='r')
z=1.25
for i in np.arange(TD,101,1):
a=(1-mr)*n[i-1]
b=.5*n[i-TD]*(1-mr)**TD
c=p+Q*(1-(n[i-TD]/K)**z)
n[i]=a+b*c
gen[i]=i
plt.plot(gen,n,color='purple')
#--------------------------------------------------------labels
plt.title('WHALES')
plt.xlabel('years')
plt.ylabel('N (population size)')
plt.text(24,1100,'z',size='large',fontweight='bold',color='k')
plt.text(22,1000,'0.25', fontweight='bold',color='g')
plt.text(22,925,'0.50', fontweight='bold',color='b')
plt.text(22,850,'0.75', fontweight='bold',color='r')
plt.text(22,775,'1.25', fontweight='bold',color='brown')
plt.show()
清单 14-4
程序 WHALES
```

## 总结

在本章中，您学习了如何对种群增长进行建模和绘图。开发了四个 Python 程序：GGROWTH 绘制遵循顺序增长过程的种群规模变化；PLANTS 根据具有年龄依赖性的顺序增长过程绘制增长图；INSECTS 涉及增长率依赖于种群规模的情况；WHALES 涵盖了须鲸种群增长率遵循国际捕鲸委员会指定动态的情况。您还了解了如何在具有两个纵轴的图表上绘制种群动态图。

# 15. 资源管理

本章是关于开发模拟各种资源管理原则和技术的程序，这些资源受到捕捞的影响。例如渔业、野生动物等。所有程序都假设种群呈逻辑斯蒂增长。


## 程序 LG：无收获的 Logistic 增长

本程序绘制遵循 Logistic 增长过程的种群规模变化图。该模型不涉及收获。假设增长是连续进行的，而非离散步骤。此类过程代表世代重叠的种群，而非仅在特定时间间隔内繁殖的种群。该过程的方程为：

![$$ \frac{dN}{dt}= RN\ \left(\ 1-\frac{N}{K}\ \right)=\mathrm{f}\left(\mathrm{N}\right) $$](img/456962_2_En_15_Chapter_TeX_Equ1.png)

(15-1)

其中 t 是时间，N 是物种单位的种群规模（如树木数量、生物量英亩数、鱼类数量等），R 是净内在增长率（出生数减去死亡数），K 是环境承载力。

程序 LG 绘制方程 (15-1) 中 N 随 t 变化的解。它还绘制了增长率函数 f(N)=dN/dt 随 N 变化的图。见图 15-1。

![](img/456962_2_En_15_Fig1_HTML.jpg)

2 条折线图。1. f(N) 随 N 变化的曲线呈钟形，从 (0,0) 开始，在 (600,0) 结束。2. 种群 N 随时间 t 变化的曲线从 (0, 160) 上升至 (2.2, 600)，然后几乎保持水平直至 (6, 600)。数值为估算值。

图 15-1

Logistic 增长率函数 f(N) 随 N 变化（绿色）及种群 N 随时间 t 变化（红色）的曲线图

图 15-1 由清单 15-1（程序 LG）绘制。该模型无收获（即在清单 15-2（程序 CHR）中 H=0）。正如你将在下一节中看到的，程序 CHR 确实包含了收获。此处的参数为 R=2，K=600，Nstart=100。N 增长至稳态值 600，此时 f(N) 等于 0。f(N)=0 意味着不再有向上或向下的增长。N 随 t 变化的曲线（红色）在 N≈300 处有一个拐点。这与 f(N) 随 N 变化的曲线（绿色）在 N=300 处从正斜率转变为负斜率是一致的。

```
#----------------------------------------------------------清单 LG
import numpy as np
import matplotlib.pyplot as plt
#------------------------------------------f(N) 随 N 变化
plt.axis([0,600,0,400])
plt.axis('on')
plt.grid(True)
R=2\.       #----种群增长率
K=600\.     #----环境承载力
for N in np.arange(0,600,1):
f=R*N*(1-N/K)                      #--------增长率函数 f(N)
plt.scatter(N,f,s=1,color='g')
plt.title('LG')
plt.ylabel('f (N)')
plt.xlabel('N')
plt.show()
#---------------------------------------N 随 t（时间）变化
plt.axis([0,6,0,1000])
plt.axis('on')
plt.grid(True)
Nstart=100\.    #----------------种群的起始规模
dt=.01          #---------------时间增量
tmax=10\.     #---------------最大时间
f=R*Nstart*(1-Nstart/K)         #------增长率函数的起始值
N=Nstart+f*dt                   #----------时间 dt 时的种群规模
for t in np.arange(dt,tmax,.01):
f=R*N*(1-(N)/K)
N=N+f*dt
plt.scatter(t,N,s=3,color='r')
plt.title('LG')
plt.ylabel('种群 N')
plt.xlabel('时间 t')
plt.show()
清单 15-1
程序 LG - Logistic 增长，无收获
```

## 程序 CHR：恒定速率收获的 Logistic 增长

图 15-2 显示了增长率函数 f(N) 随 N 变化（绿色）和种群 N 随时间 t 变化（红色）的曲线图，其中*恒定收获速率*为 100，如 f(N) 随 N 变化图中的水平红线所示。参数为 R=2，K=600，Nstart=100。该图由清单 15-2 中的代码（称为程序 CHR）绘制。

![](img/456962_2_En_15_Fig2_HTML.jpg)

2 条折线图。1. f(N) 随 N 变化的曲线呈钟形，从 (0,0) 开始，在 (600,0) 结束。一条位于 100 的水平线与曲线相交于两点。2. 种群 N 随时间 t 变化的曲线从 (0, 160) 上升至 (4, 470)，然后几乎保持水平直至 (6, 480)。数值为估算值。

图 15-2

由清单 15-2 绘制

什么是恒定速率收获？想象一艘渔船或一支船队在乔治斯浅滩（科德角和塞布尔岛之间大陆架上一个相对较浅的区域）捕捞鳕鱼。如果船队以大致恒定的速率累积捕鱼，那就是*恒定速率收获*。请注意，种群 N 并未达到环境承载力 K=600，而在上一节无收获的情况下它达到了。图 15-3 显示了 Nstart=120（小于 H=200）时的该程序。你可以看到种群迅速降至 0。这是因为种群从未达到克服收获率 H=200 所需的规模。

![](img/456962_2_En_15_Fig3_HTML.jpg)

2 条折线图。1. f(N) 随 N 变化的曲线呈钟形，从 (0,0) 开始，在 (600,0) 结束。一条水平线与曲线相交于两点。2. 种群 N 随时间 t 变化的曲线从 (0, 160) 下降至 (2.5, 0)。数值为估算值。

图 15-3

N1=126 是点 1 的 N 位置（左平衡点），N2=473 是右平衡点的 N 位置。这些值在程序内计算得出。设 Nstart = 120，略低于 N1（即点 1 左侧）。根据上述讨论，你在右侧看到种群如预期般走向灭绝

在 f(N) 随 N 变化的图中，黑点显示了增长函数（抛物线）与收获线 H 的交点。这是方程的一个图解：

![$$ RN\ \left(\ 1-\frac{N}{K}\ \right)=\mathrm{H} $$](img/456962_2_En_15_Chapter_TeX_Equ2.png)

(15-2)

其中左侧是抛物线，右侧是水平线。方程 15-2 可改写为二次方程：

![$$ \mathrm{N}2\hbox{--} KN+\frac{KH}{R}\ \mathrm{R}=0 $$](img/456962_2_En_15_Chapter_TeX_Equ3.png)

(15-3)

该方程有两个根，N1 和 N2。它们在程序中计算得出，并用于绘制两个黑点，表示两个解。它们代表收获*平衡点*。请注意，在 N 随时间变化的曲线中，种群稳定在约 N=545。这与第二个平衡点 N2 一致。

净增长率是内在增长率减去收获率：

![$$ Net\ \mathrm{Growth}\ \mathrm{Rate}= RN\ \left(\ 1-\frac{N}{K}\right)-\mathrm{H} $$](img/456962_2_En_15_Chapter_TeX_Equ4.png)

(15-4)



净增长率是绿色抛物线与红色收获线之间的差值。对于给定的起始种群数量 Nstart，最终达到哪个平衡点取决于初始种群数量的值以及 H 的值。如果起始数量低于左侧平衡点，净增长率为负，种群数量将减少至零。如果起始数量高于该水平，净增长率为正，种群数量将增长至右侧平衡点。左侧平衡点是不稳定的，因为无论种群数量低于还是高于该点，它都会要么降至灭绝，要么增长至右侧平衡点。右侧点是稳定的，因为即使围绕该点有微小扰动，也会使种群数量回归该点。这可以从公式 15-4 看出，其中净增长率可能为正，具体取决于内禀增长率和收获率的相对值。如果为正，N 将增加；如果为负，N 将减少。无论正负，N 始终会趋向第二个平衡点。在代码清单 15-2 中，参数 H 和 Nstart 已被更改，以生成图 15-3 中所示的图形。N1 和 N2 表示平衡点在 N 轴上的位置。

图 15-3 和 15-4 说明了第一个平衡点的*不稳定性*；图 15-5 和 15-6 则表明了第二个平衡点的*稳定性*。围绕第一个平衡点对 N 或 H 进行扰动，将导致种群要么灭绝，要么增长至第二个平衡点。围绕第二个平衡点进行扰动，则会导致种群回归该平衡点。

![](img/456962_2_En_15_Fig6_HTML.jpg)

2 个折线图。1. f(N) 与 N 的关系图绘制了一条钟形曲线，从 (0,0) 开始，到 (600,0) 结束。一条位于 200.0 的水平线与曲线相交于 1 和 2 两点。2. 种群数量 N 与时间 t 的关系图绘制了一条从 (0, 420) 上升到 (6, 480) 的线。数值为估算值。

图 15-6

这里从 Nstart=500 开始，略大于第二个平衡点的 N 值。正如预期，N 与 t 的关系图显示种群数量在减少，并再次向第二个平衡点移动。

![](img/456962_2_En_15_Fig5_HTML.jpg)

2 个折线图。1. f(N) 与 N 的关系图绘制了一条钟形曲线，从 (0,0) 开始，到 (600,0) 结束。一条位于 200.0 的水平线与曲线相交于 1 和 2 两点。2. 种群数量 N 与时间 t 的关系图绘制了一条从 (0, 450) 上升到 (6, 470) 的线。数值为估算值。

图 15-5

这里将注意力转移到第二个平衡点，其种群数量值为 N2=473。从 Nstart=440 开始，小于 N2（第二个平衡点的 N 值）。正如预期，N 与 t 的关系图显示种群最初试图弥补差距，并从 Nstart=440 向平衡值 473 移动。

![](img/456962_2_En_15_Fig4_HTML.jpg)

2 个折线图。1. f(N) 与 N 的关系图绘制了一条钟形曲线，从 (0,0) 开始，到 (600,0) 结束。一条位于 200.0 的水平线与曲线相交于 1 和 2 两点。2. 种群数量 N 与时间 t 的关系图绘制了一条从 (0, 170) 上升到 (6, 450) 的线。数值为估算值。

图 15-4

这里 Nstart 刚好位于 N1（第一个平衡点）的右侧（即大于 N1）。正如预期，在右侧图中，种群数量正在向第二个平衡点 N2=473 增长。

*个人轶事：如果你曾见过缅因州的佩诺布斯科特湾（长 40 英里，宽 20 英里），你会认为那里一定鱼群丰富。夏季，那里有大量的* *洄游鱼类* *（鲭鱼、蓝鱼和条纹鲈），但没有底栖鱼类（没有鳕鱼、黑线鳕，也没有比目鱼）。我曾在那里花了一天时间在岩石和岛屿间钓底栖鱼。一无所获，没有咬钩，甚至连鱼饵被碰一下都没有。那个地方似乎死气沉沉，美丽但毫无生机。几年后，我乘坐一艘纵帆船，在夏季宜人的西南风中顺湾而下。我问船长，为什么佩诺布斯科特湾没有鱼？他回答说：“因为那个地方多年前就被捕捞殆尽了。鱼没了，接着栖息地也毁了，两者都再也没有恢复过来。”不过，龙虾倒是很多。*

关于上述图形的并排布局，并非使用子图功能实现。子图并不总能产生令人满意的结果，而且使用起来可能很困难。采用传统方法通常更简单，效果也不错。在此处的并排图中，每对图形均由一个程序（LG 或 CHR）生成。Python 垂直打印两个图形，一个在上，一个在下。每个图形都单独保存为一个文件。为此，右键单击其中一个图形，选择“保存”，并指定文件名。对两个图形都执行此操作，并以不同的文件名保存。然后加载 MS Word 或类似的文字处理程序。本书全部使用 MS Word 编写。在 Word 中，将光标放在希望图形出现的位置并单击。选择“插入”，然后选择“表格”。在对话框矩阵的左上角选择两个框。这将得到一个一行两列的表格。Word 页面上会出现两个空框。单击其中一个。然后再次单击“插入”，并选择已保存的两个图形之一。图形出现在框架框中后，通过其周围的框架调整大小，通常通过拖动某个角点进行。然后对第二个图形执行相同操作，将其放入第二个框中。最后，如果要移除框架线，请单击表格左上角的图标，并选择对框架线进行相应操作。

参数 Nstart 和 H 已被更改，以生成上述各种图像。代码清单中的 N1 和 N2 行求解二次方程 15-3 以得到 N1 和 N2。要尝试不同的参数集，请在程序中更改其值。

```
#----------------------------------------------------------代码清单 CHR
import numpy as np
import matplotlib.pyplot as plt
import math
#------------------------------------------f(N) 与 N 的关系图
plt.axis([0,600,0,400])
plt.axis('on')
plt.grid(True)
R=2.
K=600.
H=200.
Nstart=500.
for N in np.arange(0,600,1):
f=R*N*(1-N/K)
plt.scatter(N,f,s=1,color='g')
plt.text(103,223,'1',fontweight='bold')
plt.text(475,223,'2',fontweight='bold')
#---------------------------------------收获线
plt.plot([0,600],[H,H],color='r')
a=1
b=-K
c=K*H/R
N1=(-b-(b*b-4*a*c)**.5)/(2*a)    #-----------参见公式 (15-3)
N2=(-b+(b*b-4*a*c)**.5)/(2*a)
N1=math.trunc(N1)  #-----trunc() 是上面导入的 math 库的一部分。
N2=math.trunc(N2)  #-----trunc() 移除小数位。
plt.scatter(N1,H,s=40,color='k')
plt.scatter(N2,H,s=40,color='k')
#-------------------------------------------标签
plt.title('CHR')
plt.ylabel('f (N)')
plt.xlabel('N')
#-------------------在图形上打印参数
plt.text(200,170,'H=')
plt.text(227,170,str(H))    #----str() 函数将
#----数值 H 转换为字符串，使其能够绘制在图形上。
plt.text(200,145,'K=')
plt.text(227,145,str(K))
plt.text(200,120,'R=')
plt.text(227,120,str(R))
plt.text(200,95,'Nstart=')
plt.text(275,95,str(Nstart))
plt.text(200,70,'N1=')
plt.text(238,70,str(N1))
plt.text(200,45,'N2=')
plt.text(238,45,str(N2))
plt.show()
#---------------------------------------N 与 t（时间）的关系图
plt.axis([0,6,0,1000])
plt.axis('on')
plt.grid(True)
dt=.01
tmax=6.
f=R*Nstart*(1-Nstart/K)
N=Nstart+f*dt
for t in np.arange(0,tmax,dt):
f=R*N*(1-N/K)-H
N=N+f*dt
plt.scatter(t,N,s=3,color='r')
#-------------------------------------------标签
plt.title('CHR')
plt.ylabel('种群数量 N')
plt.xlabel('时间 t')
plt.show()
代码清单 15-2
逻辑斯蒂增长 - 恒定速率收获
```



## 摘要

本章探讨了如何开发程序来模拟受捕捞管理的资源所涉及的各种原理与技术，例如渔业和野生动物管理。所有程序均假设种群呈逻辑斯蒂增长。我们开发了两个 Python 程序：程序 LG 绘制了遵循逻辑斯蒂增长过程的种群规模变化图，该模型不涉及捕捞，且假设增长是连续而非离散的。这种过程代表世代重叠的种群，而非仅在特定时间间隔繁殖的种群。程序 CHR 绘制了同样遵循逻辑斯蒂增长但受恒定捕捞率影响的种群规模变化图。该模型展示了两个平衡点：一个不稳定，另一个稳定。围绕不稳定平衡点的微小扰动可能导致种群灭绝或趋向稳定点，而围绕稳定平衡点的扰动则会使种群回归该点。这些是制定捕捞政策时必须理解的重要条件。

# 16. 生态多样性与蝴蝶

什么是生态多样性？生态多样性包含两个组成部分。第一个是物种*丰富度*，即群落或种群中存在的不同物种数量。例如，在一个蝴蝶种群中，这些物种可能是帝王蝶、黑燕尾蝶或赤蛱蝶，每种都被视为独立物种。特定环境中存在的物种越多，该环境的物种多样性就越丰富。生态多样性的第二个组成部分是相对*丰度*，指构成每个现存物种的个体数量。十只帝王蝶意味着帝王蝶这一物种的丰度为十。丰富度和丰度是生态多样性研究中经常遇到的术语。

许多生态多样性指数的研究仅关注物种丰富度（即种群中存在的不同物种数量）。健康的环境应能支持丰富的群落，即存在多种多样的物种。而恶劣的环境——无论是由于极端低温或高温、缺乏水分还是污染——可能只能支持少数耐受力强的物种。

蝴蝶是我们生态的重要组成部分。它们可能是生态系统健康的重要指标，能反映因当地开发、大气条件变化或气候变化导致的生态系统变化。蝴蝶与蜜蜂一样是授粉昆虫，负责生产全球三分之一的农作物。它们在适宜地点数量相对丰富，易于观察和识别，且通常在易获取的野外指南中有详细描述。追踪蝴蝶是一项极佳的爱好（至少著名鳞翅目学家弗拉基米尔·纳博科夫这么认为）。如果你从未见过蛹——那个肥胖、丑陋、绿色、像蜗牛一样的生物——在你眼前蜕变成美丽的帝王蝶，那你将大饱眼福。这几乎令人难以置信。首先，从黏液中弹出一只完全成型的翅膀，然后……

在本章中，你将开发一个名为 RANK-ABUNDANCE 的程序，该程序根据发现的丰富度和丰度显示采样结果。这些数值代表了环境的多样性。与生态学相关的术语*多样性*指：（1）群落中不同物种的数量，即丰富度；（2）每个物种的相对丰度，即个体数量在物种间的分布方式。在某些群落中，少数优势物种可能占据大部分个体，而在其他群落中，分布可能更为均匀或均衡。

例如，考虑一个淡水池塘。假设对池塘中鱼类进行采样，结果捕获了 50 条小口黑鲈和 5 条鳟鱼。尽管它们都是鱼，但黑鲈和鳟鱼代表不同物种。我们会说该池塘的鱼类种群丰富度不高，因为只发现了两种物种。我们还会说物种的相对丰度多样性不高，因为黑鲈的数量远超鳟鱼。一个更丰富、更多样化的种群可能是 50 条黑鲈、40 条鳟鱼、40 条太阳鱼、45 条河鲈和 20 条狗鱼。在这个例子中，我们有五个物种，且各物种组之间的鱼类数量分布更为均衡。

物种的等级并不一定代表其数量。它可以是其生物量、覆盖的地面面积、每英亩的贝类数量、每英亩的橡树数量等。



RANK-ABUNDANCE（等级-丰度）程序根据样本量，按降序等级绘制物种数量及其丰度。样本量是一个定义较为宽泛的变量，指的是*采样工作量*，例如采样的树木数量、土地面积、陷阱保持开启的时间长度、发现的黑燕尾蝶数量等等。在上面的池塘例子中，我们可能花了一天时间用网在池塘里拖拽，才得出所引用的鱼类数量。如果我们花了两天时间，我们大概会网到更多的鱼，并且物种在整个池塘种群中的分布也可能会发生变化。

![](img/456962_2_En_16_Fig1_HTML.jpg)

一张双轴折线图，展示了归一化丰度和丰度与物种等级的关系。它绘制了两条相近的向下倾斜的线，遵循阶梯式下降模式。丰度起初较高，但在物种等级 4 之后，低于归一化丰度。

图 16-1

典型的等级丰度图

图 16-1 可能源自一次前往当地草地的晨间实地考察，目的是寻找不同种类的蝴蝶并统计每种发现的数量。在水平轴上，数字代表按降序排列的物种等级。也就是说，编号 1，即最丰富的物种，可能代表帝王蝶。它的等级为 1，因为发现的帝王蝶数量多于任何其他物种。看左边第一个绿点和右侧的垂直轴，发现了 9 只帝王蝶。每个绿点按降序代表发现的其他物种。从水平轴可以看出，总共发现了 10 种不同的蝴蝶。这次考察发现的蝴蝶总数为 52 只。蓝色数据点代表归一化丰度；所有丰度值都除以最大值，在本例中除以 9，即帝王蝶的数量。程序会找出最丰富的物种，自动归一化其他数据，并绘制图表。

我们能从这张图表推断出什么？在不进行任何统计分析的情况下，我们可以看到丰富度还算不错；一次晨间散步就发现了 10 个物种。如果只发现了 3 个，那么丰富度就值得怀疑了。丰度也不差；总丰度 52 在 10 个物种之间分布得相当均衡。总的来说，我们可以说，如果归一化丰度曲线（蓝色）急剧下降，那么丰度在物种之间的分布就不均衡，因为总丰度 52 的大部分可能只由少数几个物种占据。如果曲线几乎是水平的，那就接近完美的丰度分布，因为每个物种的数量几乎相等，未归一化的绿色数据也是如此。

目前有多种指数可作为生态多样性的衡量标准，例如 Margalef 指数和 Menhinick 指数。虽然它们会给出一个数值，但或许从上面这样一个简单的等级-丰度图中一眼就能获取更多信息。

还有其他一些绘图程序在使用。一个流行的是 Whittaker 等级-丰度图。这与我们的等级-丰度图类似，区别在于它不绘制原始丰度数据，并且其归一化数据的绘图是对数形式的。

程序 RANK-ABUNDANCE 如代码清单 16-1 所示。`plt.axis([ .5,10.5,-.1,1.1 ])`定义了水平轴和左侧垂直轴的范围。水平 x 轴，即物种等级轴，定义了所考虑的物种数量；这里设置为 10。假设你想不止一次地去你的草地，比如连续去 10 天。你可能会发现比第一天发现的 10 个更多的物种，因此你可能想将等级数量翻倍到 20。每个物种的丰度也可能会增加，但这不会影响归一化丰度，因为最大值始终为 1。但这可能会影响右侧的绿色垂直刻度，该刻度显示每个物种的丰度。

这些列表保存了原始输入数据以及排序和归一化后的数据。如果你添加更多数据，就必须增加这些列表的大小。`R=[ ]`保存物种等级（水平轴）；`A=[ ]`保存丰度数据（右侧绿色垂直轴）；`SA=[ ]`是排序后的物种丰度；`NSA=[ ]`是归一化后的排序丰度数据（左侧蓝色垂直轴）。这些将是`A[ ]`数据按降序（从高到低）排序后的结果，通过语句`SA=sorted(A,reverse=True)`实现，然后通过操作符`maxa=max(A)`找到列表中的最大值，并将 SA 中的所有元素除以 maxa，得到`NSA[ ]`。

这些列表被设置为每个保存 10 个值。对于更大的样本，它们需要被增大。与其输入大量零来定义列表大小，不如使用像`A[0]*20`这样的结构，例如，它将 A 的大小设置为 20 并用零填充。

```
#-------------------------------------------------------等级-丰度
import numpy as np
import matplotlib.pyplot as plt
import math
plt.axis([.5,10.5,-.1,1.1])
plt.axis('on')
plt.grid(True)
plt.xticks(np.arange(1,11,1))
plt.xlabel('物种等级')
plt.ylabel('归一化丰度',color='b')
#----------------------------------------------------------------列表
R=[1,2,3,4,5,6,7,8,9,10] #------------------物种等级
A=[5,8,1,5,5,7,3,9,8,1] #----------------------------物种丰度
SA=[0,0,0,0,0,0,0,0,0,0]   #------------------排序后的物种丰度
NSA=[0,0,0,0,0,0,0,0,0,0]  #-------归一化后的排序物种丰度
#--------------------------------------将丰度按降序排序
SA=sorted(A,reverse=True) #------------------------------逆序
maxa=max(A) #-----------------------------------找到最大丰度
for i in range(0,10,1):
NSA[i]=SA[i]/maxa  #--------------------归一化排序后的丰度
for i in range(0,10,1):  #----------------------------------------绘图
plt.scatter(R[i],NSA[i],color='b')
plt.plot(R,NSA,color='b',linestyle=':')
#---------------------------在右侧垂直轴上绘制丰度
plt.twinx()
plt.ylabel('丰度',color='g')
for i in range(0,10,1):
plt.scatter(R[i],SA[i],color='g')
plt.plot(R,SA,color='g')
#------------------------------------------------------总丰度
TA=sum(A)
TA=str(TA)
plt.text(2,2,'总丰度 = ',color='g', fontweight='bold')
plt.text(5.1,2,TA,color='g',fontweight='bold')
#---------------------------------------------------------------标签
plt.title('等级-丰度')
plt.xlabel('物种等级')
plt.show()
代码清单 16-1
等级丰度
```

## 总结

通过这次对生态多样性领域的简要探索，你已经了解了*等级*和*丰度*的重要性。你已经看到如何构建一个带有两个垂直轴的图表；如何使用`sum(A)`获取列表中元素的总和；如何将数值变量（如**TA**）转换为字符串（使用`TA=str(TA)`）以便绘图；以及如何使用`SA=sorted(A)`将字符串（如`A`）按升序排序，或使用`SA=sorted(A,reverse=True)`按降序排序。你还了解了一些关于蝴蝶的知识，以及它们对我们环境的重要性——既是环境健康的指示器，又与蜜蜂一起在授粉中发挥作用。像弗拉基米尔·纳博科夫一样，你可能会决定尝试收集蝴蝶。我们不再把它们钉在板上了，我们用手机捕捉它们的影像。



索引 A 气溶胶 反照率 B 蝴蝶 组成部分 另见 生态多样性/蝴蝶 C 气候冷却 气溶胶 反照率 含碳燃料 含碳材料 地球 蒸散发 特征 全球气候模型 反照率 大气层 水平 组成部分 常数 方程 反馈项 红外辐射/反照率 拉普拉斯变换 程序代码 表示 解 全球能量平衡 全球变暖 温室气体 热穹 有趣/令人惊讶的 观测站 海洋水位 有机分子 活塞取样器 海平面上升 斯科加瀑布 太阳黑子 温度 *与* CO[2] 相关性 热平衡 热红外辐射 温跃层 蒸腾作用 火山 体积热膨胀 恒定速率收获 定义 平衡点 图形解 不稳定性/稳定性 内禀增长率 洄游鱼类 N 起始 参数 参数 程序代码 二次方程 Word 页面 D 数据绘图（二维） 指数函数 拟合函数 动手方法 legend() 函数 线性回归 数学函数 绘图 操作 压力值 程序代码 样条 温度曲线 测试结果 数据绘图（三维） 网格线 plotdata() 函数 plotspline() 函数 程序 打印 数据/标签 旋转函数 旋转模型 着色 曲面数组 数据差异 通用 倾斜 面片编号方案 面片 面片模型 程序代码 range() 函数 shade() 函数 样条模型 曲面 E, F 封装的 PostScript (.eps) 地球-太阳模型 生态多样性/蝴蝶 组成部分 程序代码 等级丰度图 RANK-ABUNDANCE 程序 原始输入数据 采样工作量 统计分析 电子/光子/氢 原子序数/质量数 原子研究 脱离能量 化合物 定义 电动力学 电磁辐射 能级 人类研究 纳米 轨道角动量/磁量子 轨道 钢琴弦 普朗克方程 行星模型 葡萄干布丁模型 主量子 概率云 程序代码 px/py 轨道 量子态 精华 scatter() 函数 标准模型 定态/能量态 太阳 热力学 G 图形 土星 三维物体 二维图像 H 太阳和日球层天文台 隐藏线消除 盒子 HLBOX 程序 len(x) 函数 向量 点/短线段 平面 金字塔 光线追踪技术 球体 拼接 定义 HLSPHERE 程序 纬度/经度 绘图命令 plt.plot() 函数 旋转 氢 电子 见 电子/光子/氢 基态 程序代码 球面电子态 太阳 I 相交 见 线相交 对象内隐藏线消除 见 隐藏线消除 等轴测投影 透视图 三维物体 J 联合图像专家组 (.jpg) K 喀拉喀托火山喷发 L 光量子 线性回归 数据点 定义 程序代码 回归例程 均方根误差 测试结果 线相交 圆 扇形 边界内/边界外测试 扇形内/扇形外 LCSTEST 程序 局部坐标 单位向量 矩形 平面 函数/操作 几何 LRP 程序 边界外几何 参数 旋转函数 单位向量 向量几何 球体 三角形 平面 几何 海伦公式 边界内计算 内部/外部测试 LTP 程序 非直角三角形 边界外计算 THT1 程序 逻辑斯蒂增长 过程 恒定速率收获 见 恒定速率收获 收获模型 程序代码 速率函数 M, N, O 麦克斯韦方程组 帝王蝶 P, Q 便携式网络图形 (.png) 透视图 暗箱 戏剧效果 几何 局部/全局坐标 摄影师 针孔相机 *与* 计算机投影 几何 原始相机 程序代码 投影几何 关系 z 方向距离 另见 等轴测投影 光子 电子 见 电子/光子/氢 普朗克黑体辐射 太阳 普朗克黑体辐射 平面相交 边 函数/参数 全局坐标 HLPLANES 程序 线 见 线相交 重叠球体 向量分析 绘图 区域 坐标轴标签 背景颜色 颜色 特征 强度 混合 程序代码 scatter(), plot(), 和 arrow() 函数 命令/函数 arange() 函数 箭头 线型 列表/元组/数组 点/点的颜色 range() 函数 scatter() 函数 文本 坐标轴 坐标系 框架/数值 函数/命令 图形库 网格布局 颜色选项 CUSTOM_GRID plt.grid(True)/plt.grid(False) 保存选项 scatter() 函数 linspace() 命令 叠加绘图 plothouse() 函数 编程风格 scatter() 函数 形状畸变 DISTORTED_CIRCLE 程序 plt.axis() 函数 比例因子 源代码 Spyder 正方形 TICK_MARKS 程序 标题语句 用户自定义刻度 绘图数据 二维 见 数据绘图（二维） 三维 见 数据绘图（三维） 种群动态 平衡 繁殖力 世代 昆虫 几何/内禀增长率 增长模型 振荡 程序代码 响应 序贯增长模型 植物生长 序贯增长过程 鲸鱼 质子 原子粒子 胶子和夸克 中子 波粒二象性 Python 编程 命令/函数 逻辑斯蒂增长过程 土星 太阳 R 资源管理 见 逻辑斯蒂增长过程 旋转模型（二维） 圆 顺时针方向 列向量 坐标系 角坐标 圆柱和球体 2DROT1 程序 2DROTCIRCLE1 程序 2DROTCIRCLE2 程序 2DROTRECTANGLE 程序 方程 局部系统 位置定义 原始坐标 点/线 rotz 函数 变换矩阵 单位向量 卢瑟福模型 S 土星 组成部分 土卫二 方程 水平 环 线段 放大 放大后的望远镜图像 美国宇航局 摄影图像 数值/物理尺寸 摄影图像 程序代码 环模型 阴影模型 太阳系 单位向量分量 序贯增长过程 着色程序 盒子 旋转 颜色混合 组成部分 定义 增加/减少 绘图强度函数 线性关系 单色 颜色 输出过程 SHADEBOX 程序 shade() 函数 计算机绘制图像 点/线 特征 强度函数 球体 组成部分 常数 强度函数 线性函数 非线性函数 参数 绘图 经度/纬度 SHADESPHERE 程序 单位向量 样条 分段 计算 系数 曲线 定义 方程 数学关系 编号方案 程序代码 造船/飞机设计 斜率 方程 斯特藩-玻尔兹曼方程 太阳 直径 地球的 辐射 地球-太阳模型 电磁能 引力 麦克斯韦方程组 光子 功率密度 BANDINTEGRAL 程序 方程 特征 输入参数 积分 数值积分 参数 PLANCKSSOLARSPECTRUM 程序 简化积分方案 太阳光度 太阳光谱 斯特藩-玻尔兹曼方程 太阳总输出 波长 功率谱 太阳常数 光谱 热平衡 紫外线 波包 太阳黑子 T, U 三维物体 坐标系 透视缩短/透视 函数式编程结构 等轴测 *与* 透视图 键盘数据输入 自底向上/自顶向下编程 函数式编程 input() 函数 KEYBOARDDATAENTRY 程序 Spyder 控制台 matplotlib 系统 矩阵拼接 绘图 见 数据绘图（三维） 投影 旋转 编号方案 plotbox 函数 投影 独立旋转 顺序旋转 变换函数 x 方向 y 方向 着色 二维图像 圆 数据 见 数据绘图（二维） 圆盘 点 arange() 函数 艺术创作 属性 圆弧 圆盘 几何模型 线 np.scatter() 点 正交坐标方向 PARCGEOMETRY 程序 PARC 程序 radians() 函数 标量分量 椭圆 线段 旋转 见 旋转模型（二维） 平移 V, W, X, Y 火山喷发 火山爆发指数 Z z 方向
