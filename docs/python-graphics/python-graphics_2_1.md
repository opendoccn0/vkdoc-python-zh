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

