# 8. 基于树莓派、使用 RPi 摄像头和图像处理算法的合格/不合格套件设计

## 引言

基于图像的推荐系统[[1]](#521757_1_En_8_Chapter.xhtml#Par20) [[2]](#521757_1_En_8_Chapter.xhtml#Par21)广泛应用于众多行业，用于验收成品并验证供应商提供的产品。这些消费行业共享规格，并且在许多情况下，它们共享精确的操作和测量工具，以确保产品质量。高质量产品具有较长的平均故障时间，这通常会增强客户和消费者的信任。不同行业的设备和产品各不相同，设计基于图像处理的推荐系统颇具难度。随着单板计算机的改进以及 Python 程序[[3]](#521757_1_En_8_Chapter.xhtml#Par22)的帮助，构建用于监控和验证生产活动的定制工具变得容易。

虽然肉眼进行视觉检查是可行的，但这通常容易出错且成本高昂：眼睛会疲劳，工作时间也很昂贵。另一方面，机械测试通常伴随着复杂的校准，这需要设置和调整所有软件和硬件参数以检测每一个错误。此外，产品或材料的变更需要重新校准。采用传统的基于规则的方法，程序员或图像处理人员必须为系统创建自定义规则，以解释如何检测错误。这是一项艰巨且常常无法完成的任务，因为错误种类繁多。所有这些都可能耗费大量的时间和金钱。质量检查应尽可能高效、简单、可靠且经济。

在人工视觉[[4]](#521757_1_En_8_Chapter.xhtml#Par23)领域，缺陷检测和分类是两个必须作为不同挑战来对待的课题。当研究人员试图用人工方法模仿或替代人类视觉和决策技术时，大多数数字图像处理挑战便随之而来。复制人类视觉的总体目标是检测和分类一个对象；这两个目标是相互依存的。人工视觉处理文献的两个主要领域是视觉处理算法（人类视觉的再现）和分类器（重新设计的人类决策方法）。本书涵盖了这两个类别。但是，本书并未全面概述所有视觉处理方法，而是侧重于与视觉处理方法密切相关的特定解决方案，即工业应用中金属、陶瓷和纺织品表面的视觉检测技术。

在工业生产线上，质量监控至关重要[[5]](#521757_1_En_8_Chapter.xhtml#Par24)。目前，有多种方法用于评估产品质量或过程结果。如图 8-1 所示，质量控制程序可分为破坏性和非破坏性两类，具体取决于用于发现表面或体积缺陷的方法。无损检测（NDT）在不取样或造成不可修复损伤的情况下观察部件以发现问题。无损检测的分类包括基于视觉的方法、染料渗透检测、射线照相术、超声波检测、涡流技术和热成像法。它们主要用于航空领域。

人工智能、模糊数学、专家系统和故障树分析是源自信号处理的经典故障检测方法。信号采集卡中嵌入的传感器限制了这些方法的数据质量。在现实场景中，热量、湿度和电磁辐射等外部因素会影响传感器。因此，传感器故障是工业机器人系统故障最常见的原因之一[[6]](#521757_1_En_8_Chapter.xhtml#Par25)。

在汽车行业，工业机器人用于焊接、喷涂、搬运等应用。对于每种类型的机器人，来自日本、德国、美国和中国的制造商提供了多种型号。机器人通信协议本质上是复杂的，并且不存在单一一致的标准。

此外，由于内部环境的电磁干扰屏蔽通常被忽视，热辐射和其他影响可能会导致嵌入在执行系统中的监控系统产生错误测量。除了信号干扰之外，导致机器人故障的其他变量包括设备老化、金属疲劳和缺乏维护。

工业机器人[[7]](#521757_1_En_8_Chapter.xhtml#Par26) [[8]](#521757_1_En_8_Chapter.xhtml#Par27)是智能制造和先进工业的重要生产工具。印度是一个重要的制造业国家，拥有大量正在使用的工业机器人。不幸的是，工业机器人在高强度、高负荷和长时间运行时可能会误伤周围工人，造成不可挽回的损失。典型的机器人缺陷检测方法主要依赖于传感器、信号处理和数学分析。

由于此类系统价格昂贵且对传感器读数敏感，其缺点如下：

*   外部环境可能干扰传感器数据。灰尘、水蒸气、电磁辐射、老化和外壳腐蚀可能导致传感器误判和故障。

*   不同类型机器人的通信协议复杂且不一致。工业机器人的形状、尺寸和品牌多种多样。由于每个制造商都设计了自己的通信协议，因此不可能设计出一种适用于大多数类型工业机器人的通用检测方法。

*   由于监控系统和执行系统相互连接，两个系统频繁交互，导致系统过大、混合和干扰。

*   工业机器人的电机、手臂、末端执行器和其他位置有许多传感器，导致机器人维修和维护成本高昂。

图 8-1 展示了一个基于工业 4.0 的规格验证系统。供应商的产品在传送带机构中移动，并在基于摄像头的腔室中进行验证。摄像头腔室连接到树莓派和 RPi 摄像头，用于拍摄供应商的产品。使用 OpenCV-Python 平台对产品进行拍照，并使用标准图像规格进行验证。本章以供应商为后续加工而铣削和钻孔的汽车配件为特色。

![](img/521757_1_En_8_Fig1_HTML.png)

一个基于工业 4.0 的验证系统示意图，包含操作员、传送带系统、基于图像处理的通止规套件和仪表板。

图 8-1

用于工业 4.0 的基于图像处理的通/止规套件

图 8-2 提供了用于使用标准尺寸硬币对钻孔进行分类的 GUI 设计和用户界面。接受工件的允许公差量为 0.9%。当基于图像的分类以 96% 的置信度识别出公差量时，输出通过 GPIO 引脚传送到伺服机构，以将工件进一步移入传送带系统进行额外的加工/组装。GUI 是使用 Tkinter 包设计的。图 8-2 显示了由分类模型测量的孔的大小。

![](img/521757_1_En_8_Fig2_HTML.jpg)

一个带有 GUI 设计和用户界面的新顶层窗口截图，用于使用标准尺寸硬币对钻孔进行分类。

图 8-2

使用 Python 的 GUI 设计

以下代码展示了用于尺寸验证的 Python 代码。

```
import sys
try:
    import Tkinter as tk
except ImportError:
    import tkinter as tk
try:
    import ttk
    py3 = False
except ImportError:
    import tkinter.ttk as ttk
    py3 = True
import industry_support

def vp_start_gui():
    '''Starting point when module is the main routine.'''
    global val, w, root
    root = tk.Tk()
    top = Toplevel1 (root)
    industry_support.init(root, top)
    root.mainloop()

w = None

def create_Toplevel1(rt, *args, **kwargs):
    '''Starting point when module is imported by another module.
    Correct form of call: 'create_Toplevel1(root, *args, **kwargs)' .'''
    global w, w_win, root
    #rt = root
    root = rt
    w = tk.Toplevel (root)
    top = Toplevel1 (w)
    industry_support.init(w, top, *args, **kwargs)
    return (w, top)

def destroy_Toplevel1():
    global w
    w.destroy()
    w = None

class Toplevel1:
    def __init__(self, top=None):
        '''This class configures and populates the toplevel window.
        top is the toplevel containing window.'''
        _bgcolor = '#d9d9d9'  # X11 color: 'gray85'
        _fgcolor = '#000000'  # X11 color: 'black'
        _compcolor = '#d9d9d9' # X11 color: 'gray85'
        _ana1color = '#d9d9d9' # X11 color: 'gray85'
        _ana2color = '#ececec' # Closest X11 color: 'gray92'
        top.geometry("600x450+342+122")
        top.minsize(116, 1)
        top.maxsize(1284, 782)
        top.resizable(1, 1)
        top.title("New Toplevel")
        top.configure(background="#d9d9d9")
        self.Canvas1 = tk.Canvas(top)
        self.Canvas1.place(relx=0.217, rely=0.067, relheight=0.518, relwidth=0.588)
        self.Canvas1.configure(background="#d9d9d9")
        self.Canvas1.configure(borderwidth="2")
        self.Canvas1.configure(insertbackground="black")
        self.Canvas1.configure(relief="ridge")
        self.Canvas1.configure(selectbackground="blue")
        self.Canvas1.configure(selectforeground="white")
        self.Label1 = tk.Label(top)
        self.Label1.place(relx=0.067, rely=0.778, height=21, width=100)
        self.Label1.configure(background="#d9d9d9")
        self.Label1.configure(disabledforeground="#a3a3a3")
        self.Label1.configure(foreground="#000000")
        self.Label1.configure(text='''GO COUNT   20''')
        self.Label1_1 = tk.Label(top)
        self.Label1_1.place(relx=0.7, rely=0.778, height=21, width=100)
        self.Label1_1.configure(activebackground="#f9f9f9")
        self.Label1_1.configure(activeforeground="black")
        self.Label1_1.configure(background="#d9d9d9")
        self.Label1_1.configure(disabledforeground="#a3a3a3")
        self.Label1_1.configure(foreground="#000000")
        self.Label1_1.configure(highlightbackground="#d9d9d9")
        self.Label1_1.configure(highlightcolor="black")
        self.Label1_1.configure(text='''NO- GO COUNT   1''')

if __name__ == '__main__':
    vp_start_gui()
```

代码清单 8-1
支持模块 1

以下代码展示了用于尺寸验证的 Python 代码支持模块。

![](img/521757_1_En_8_Fig3_HTML.png)

一个执行时间的条形图。值为估计值。(R p i 3 B, 4), (R p i 4 2 G B, 2.5), 和 (R p i 4 4 G B, 1.5)。

图 8-3

不同设备中的执行时间比较

```
# import the necessary packages
from scipy.spatial import distance as dist
from imutils import perspective
from imutils import contours
import numpy as np
import argparse
import imutils
import cv2

def midpoint(ptA, ptB):
    return ((ptA[0] + ptB[0]) * 0.5, (ptA[1] + ptB[1]) * 0.5)

# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to the input image")
ap.add_argument("-w", "--width", type=float, required=True,
    help="width of the left-most object in the image (in inches)")
args = vars(ap.parse_args())

# load the image, convert it to grayscale, and blur it slightly
image = cv2.imread(args["image"])
scale_percent = 60 # percent of original size
width = int(image.shape[1] * scale_percent / 100)
height = int(image.shape[0] * scale_percent / 100)
dim = (width, height)

# resize image
image = cv2.resize(image, dim, interpolation = cv2.INTER_AREA)
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
gray = cv2.GaussianBlur(gray, (7, 7), 0)

# perform edge detection, then perform a dilation + erosion to
# close gaps in between object edges
edged = cv2.Canny(gray, 50, 100)
edged = cv2.dilate(edged, None, iterations=1)
edged = cv2.erode(edged, None, iterations=1)

# find contours in the edge map
cnts = cv2.findContours(edged.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)

# sort the contours from left-to-right and initialize the
# 'pixels per metric' calibration variable
(cnts, _) = contours.sort_contours(cnts)
pixelsPerMetric = None

# loop over the contours individually
for c in cnts:
    # if the contour is not sufficiently large, ignore it
    if cv2.contourArea(c) < 100:
        continue

    # compute the rotated bounding box of the contour
    orig = image.copy()
    box = cv2.minAreaRect(c)
    box = cv2.cv.BoxPoints(box) if imutils.is_cv2() else cv2.boxPoints(box)
    box = np.array(box, dtype="int")

    # order the points in the contour such that they appear
    # in top-left, top-right, bottom-right, and bottom-left
    # order, then draw the outline of the rotated bounding
    # box
    box = perspective.order_points(box)
    cv2.drawContours(orig, [box.astype("int")], -1, (0, 255, 0), 2)

    # loop over the original points and draw them
    for (x, y) in box:
        cv2.circle(orig, (int(x), int(y)), 5, (0, 0, 255), -1)

    # unpack the ordered bounding box, then compute the midpoint
    # between the top-left and top-right coordinates, followed by
    # the midpoint between bottom-left and bottom-right coordinates
    (tl, tr, br, bl) = box
    (tltrX, tltrY) = midpoint(tl, tr)
    (blbrX, blbrY) = midpoint(bl, br)

    # compute the midpoint between the top-left and top-right points,
    # followed by the midpoint between the top-righ and bottom-right
    (tlblX, tlblY) = midpoint(tl, bl)
    (trbrX, trbrY) = midpoint(tr, br)

    # draw the midpoints on the image
    cv2.circle(orig, (int(tltrX), int(tltrY)), 5, (255, 0, 0), -1)
    cv2.circle(orig, (int(blbrX), int(blbrY)), 5, (255, 0, 0), -1)
    cv2.circle(orig, (int(tlblX), int(tlblY)), 5, (255, 0, 0), -1)
    cv2.circle(orig, (int(trbrX), int(trbrY)), 5, (255, 0, 0), -1)

    # draw lines between the midpoints
    cv2.line(orig, (int(tltrX), int(tltrY)), (int(blbrX), int(blbrY)), (255, 0, 255), 2)
    cv2.line(orig, (int(tlblX), int(tlblY)), (int(trbrX), int(trbrY)), (255, 0, 255), 2)

    # compute the Euclidean distance between the midpoints
    dA = dist.euclidean((tltrX, tltrY), (blbrX, blbrY))
    dB = dist.euclidean((tlblX, tlblY), (trbrX, trbrY))

    # if the pixels per metric has not been initialized, then
    # compute it as the ratio of pixels to supplied metric
    # (in this case, inches)
    if pixelsPerMetric is None:
        pixelsPerMetric = dB / args["width"]

    # compute the size of the object
    dimA = dA / pixelsPerMetric
    dimB = dB / pixelsPerMetric

    # draw the object sizes on the image
    cv2.putText(orig, "{:.1f}mm".format(dimA),
        (int(tltrX - 65), int(tltrY + 35)), cv2.FONT_HERSHEY_SIMPLEX, 0.65, (255, 255, 255), 2)
    cv2.putText(orig, "{:.1f}mm".format(dimB),
        (int(trbrX - 60), int(trbrY)), cv2.FONT_HERSHEY_SIMPLEX, 0.65, (255, 255, 255), 2)

# show the output image
cv2.imshow("Image", orig)
cv2.waitKey(0)
```

代码清单 8-3
尺寸验证模块

```
#! /usr/bin/env python
#  -*- coding: utf-8 -*-
#
# Support module generated by PAGE version 5.4
#  in conjunction with Tcl version 8.6
#    Dec 16, 2021 10:34:30 PM +0530  platform: Windows NT
import sys
try:
    import Tkinter as tk
except ImportError:
    import tkinter as tk
try:
    import ttk
    py3 = False
except ImportError:
    import tkinter.ttk as ttk
    py3 = True
def init(top, gui, *args, **kwargs):
    global w, top_level, root
    w = gui
    top_level = top
    root = top
def destroy_window():
    # Function which closes the window.
    global top_level
    top_level.destroy()
    top_level = None
if __name__ == '__main__':
    import APRESS9
    industry.vp_start_gui()
```

代码清单 8-2 支持模块 2

图 8-3 比较了代码在不同树莓派型号上的执行时间。配备 4 GB RAM 的树莓派 4 执行速度最快，而树莓派 3 的执行速度比其他型号慢。

下一章将讨论一个基于单板计算机的智能农业项目。还将讨论不同的水质传感器、与单板计算机的接口以及校准。