# 如果大于，则停止节点

```python
if(robot_x >= distance):
    rospy.loginfo("Robot Reached destination")
    rospy.logwarn("Stopping robot")
    break
    pub.publish(vel)
    rate.sleep()

if __name__ == '__main__':
    try:
        move_turtle(float(sys.argv[1]),float(sys.argv[2]),float(sys.argv[3]))
    except rospy.ROSInterruptException:
        pass
```

我们可以使用以下命令运行代码。你可以在图 5-25 中看到输出。

![图 5-25 move_distance.py 的输出](img/453257_2_En_5_Fig25_HTML.jpg)

```bash
# 启动 roscore
$ roscore

# 启动 turtlesim 节点
$ rosrun turtlesim turtlesim_node
```

我们已经在 `turtlesim` 中使用 ROS 话题做了很多事情。现在，我们可以使用 ROS 服务和 ROS 参数。下一个例子简单地重置 `turtlesim` 工作区并随机更改背景颜色。工作区重置通过 ROS 服务完成，颜色更改通过 ROS 参数完成。当工作区重置时，机器人的位置会重置到初始位置，并且海龟模型会改变。

```bash
# 运行 move_distance.py。指定线速度、角速度以及机器人应行驶的全局距离。
$ rosrun hello_world move_distance.py 0.2 0.0 8.0
```

## 重置与更改背景颜色

以下代码展示了如何从 Python 代码中调用服务与参数。

以下命令可获取 `turtlesim` 节点中的服务列表（见图 5-26）：

![图 5-26 turtlesim 节点服务列表](img/453257_2_En_5_Fig26_HTML.jpg)

```bash
$ rosservice list
```

这里有多个服务，但我们需要的服务是 `/reset`。调用该服务后，工作区将被重置。

我们可以通过以下主题获取服务的类型：

```bash
$ rosservice type /reset
std_srvs/Empty
```

`std_srvs/Empty` 是 ROS 内置的服务，它不包含任何字段。

以下命令可显示对应主题的字段：

```bash
$ rossrv show std_srvs/Empty
```

我们还可以列出 ROS 参数。你可以看到 `turtlesim` 的背景颜色由三个参数控制。如果更改这些参数，颜色就会改变。设置颜色后，必须重置工作区才能显示新颜色（见图 5-27）。

![图 5-27 turtlesim 节点参数列表](img/453257_2_En_5_Fig27_HTML.jpg)

```bash
$ rosparam list
```

以下命令可获取每个参数的值：

```bash
$ rosparam get /background_b
```

以下主题会发布背景颜色（见图 5-28）：

![图 5-28 发布颜色的主题](img/453257_2_En_5_Fig28_HTML.png)

```bash
$ rostopic echo /turtle1/color_sensor
```

以下代码设置了背景颜色的参数，并通过调用 `/reset` 服务重置了工作区：

```python
#!/usr/bin/env python
import rospy
import random
from std_srvs.srv import Empty

def change_color():
    rospy.init_node('change_color', anonymous=True)
    # 在颜色参数中设置 0-255 的随机值
    rospy.set_param('/turtlesim/background_b',random.randint(0,255))
    rospy.set_param('/turtlesim/background_g',random.randint(0,255))
    rospy.set_param('/turtlesim/background_r',random.randint(0,255))
    # 等待服务 /reset
    rospy.wait_for_service('/reset')
    # 调用 /reset 服务
    try:
        serv = rospy.ServiceProxy('/reset',Empty)
        resp = serv()
        rospy.loginfo("Executed service")
    except rospy.ServiceException as e:
        rospy.loginfo("Service call failed: %s" %e)
    rospy.spin()

if __name__ == '__main__':
    try:
        change_color()
    except rospy.ROSInterruptException:
        pass
```

我们可以将代码保存为 `turtle_service_param.py`。以下命令用于启动 ROS 节点（见图 5-29）：

![图 5-29 重置工作区并更改颜色](img/453257_2_En_5_Fig29_HTML.jpg)

```bash
# 启动 roscore
$ roscore

# 启动 turtlesim_node
$ rosrun turtlesim turtlesim_node

# 执行 turtle_service_param.py 代码
$ rosrun hello_world turtle_service_param.py
```

你已经成功完成了 `turtlesim` 练习。这只海龟实际上就是一个机器人。你可以对实体机器人执行所有对海龟执行过的操作。下一节将解释如何在实际机器人上执行此操作。这只是一个仿真，但使用了与真实硬件相同的流程。

## 使用 rospy 编程 TurtleBot 仿真

市面上有多种完全基于 ROS 和 Ubuntu 运行的机器人。TurtleBot 系列是用于教育和研究的低成本机器人。你可以在 [TurtleBot 3 规格](https://emanual.robotis.com/docs/en/platform/turtlebot3/features/#specifications) 了解更多关于 TurtleBot 3 机器人的信息。如果你想查看 TurtleBot 的最新版本，请访问 [TurtleBot 3 概述](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)。

在本节中，我们将对 TurtleBot 3 进行编程。我们将介绍 TurtleBot 3 软件包的安装方法，以及如何在 Gazebo 中启动仿真。我们为 `turtlesim` 开发的代码同样适用于 TurtleBot 3 机器人。第一步是安装 TurtleBot 3 软件包。

## 安装 TurtleBot 3 软件包

TurtleBot 软件包已存在于 ROS 仓库中，因此我们只需安装它们即可。

第一步是使用以下命令更新软件包列表：

```bash
$ sudo apt-get update
```

安装 TurtleBot 仿真软件包：

```bash
$ sudo apt install ros-noetic-turtlebot3
$ sudo apt install ros-noetic-turtlebot3-simulations
```

这些软件包将在 Ubuntu 20.04 LTS 中安装 TurtleBot 仿真环境。

## 启动 TurtleBot 仿真

安装完 TurtleBot 软件包后，使用以下命令启动 TurtleBot 3 的仿真：

```bash
$ roslaunch turtlebot3_gazebo turtlebot3_world.launch
```


# 注意

在 Gazebo 中加载环境可能需要一些时间。最初，Gazebo 窗口可能是黑色的，因为正在下载一些 3D 网格文件。下载完成所需的时间取决于你的网速。如果你觉得 Gazebo 卡住了，只需按 `Ctrl+C` 取消，然后重新启动即可。

此命令从 `turtlebot_gazebo` 软件包启动一个 ROS 启动文件。如果仿真加载成功，你将得到一个如图 5-30 所示的窗口。

![](img/453257_2_En_5_Fig30_HTML.png)

图 5-30 TurtleBot 3

## Gazebo 仿真

如果你想在环境中移动机器人，请打开一个新终端并启动以下命令：

```
$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
```

运行此命令后，你将在终端上看到以下消息。使用鼠标点击终端，然后按下终端上提到的按键。你可以使用 `W` 和 `X` 键移动机器人。要向右或向左移动机器人，请分别按 `A` 和 `D` 键。要停止机器人，请按 `S` 键（见图 5-31）。

![](img/453257_2_En_5_Fig31_HTML.jpg)

图 5-31 TurtleBot 3 远程操作应用

如果你想停止机器人，请按空格键；如果你想停止仿真或远程操作，只需按 `Ctrl+C`。

## 使用 Python 节点移动固定距离

在本节中，我们将使用之前用于 turtlesim 的节点，将机器人移动至固定距离。我们可以修改 `move_distance.py` 节点。

对于 turtlebot，速度 Twist 消息主题为：`/cmd_vel_mux/input/teleop`：消息类型：`geometry_msgs/Twist`

机器人位置反馈主题：`/odom` ：消息类型：`nav_msgs/Odometry`

我们通过以下命令获取里程计的定义：

```
$ rosmsg show nav_msgs/Odometry
```

这是 ROS 中的内置消息类型。

我们需要导入这些消息的模块。机器人移动的逻辑与 turtlesim 中的相同。距离是全局距离。机器人的初始原点为 `0,0,0`。

```python
#!/usr/bin/env python

import rospy

from geometry_msgs.msg import Twist

from nav_msgs.msg import Odometry

import sys

robot_x = 0

def pose_callback(msg):

    global robot_x

    #从 Odometry 消息中读取 x 位置

    robot_x = msg.pose.pose.position.x

    rospy.loginfo("Robot X = %f\n",robot_x)

def move_turtle(lin_vel,ang_vel,distance):

    global robot_x

    rospy.init_node('move_turtlebot', anonymous=False)

    #Twist 主题为 /cmd_vel

    pub = rospy.Publisher('/cmd_vel/teleop', Twist, queue_size=10)

    #位置主题为 /odom

    rospy.Subscriber('/odom',Odometry, pose_callback)

    rate = rospy.Rate(10) # 10hz

    vel = Twist()

    while not rospy.is_shutdown():

        vel.linear.x = lin_vel

        vel.linear.y = 0

        vel.linear.z = 0

        vel.angular.x = 0

        vel.angular.y = 0

        vel.angular.z = ang_vel

        #rospy.loginfo("Linear Vel = %f: Angular Vel = %f",lin_vel,ang_vel)

        if(robot_x >= distance):

            rospy.loginfo("Robot Reached destination")

            rospy.logwarn("Stopping robot")

            vel.linear.x = 0

            vel.linear.z = 0

            break

        pub.publish(vel)

        rate.sleep()

if __name__ == '__main__':

    try:

        move_turtle(float(sys.argv[1]),float(sys.argv[2]),float(sys.argv[3]))

    except rospy.ROSInterruptException:

        pass
```

我们可以通过以下命令运行此代码：

```
$ roslaunch turtlebot3_gazebo turtlebot3_world.launch
```

启动 TurtleBot 仿真。如果你正在启动一个文件，则无需启动 `roscore`，因为 `roslaunch` 已经运行了 `roscore`。

使用命令行参数运行移动距离节点（参见图 5-32）：

![](img/453257_2_En_5_Fig32_HTML.png)

图 5-32 TurtleBot 3 从其原点移动 1 米

```
$ rosrun hello_world move_turtlebot.py 0.2 0 1
```

## 寻找障碍物

使用相同的逻辑，我们可以找到 TurtleBot 周围的障碍物。你可以订阅 TurtleBot 的激光扫描主题，该主题提供机器人周围的障碍物范围。

主题：`/scan`

消息类型：`sensor_msgs/LaserScan`

此外，你可以通过以下命令获取此消息内的所有字段：

```
$ rosmsg show sensor_msgs/LaserScan
```


一个很好的练习是在 ROS 中创建一个避障应用程序。

## 使用 ROS 对嵌入式板进行编程

你已经了解了如何在 ROS 中对机器人进行编程，并且已经了解了机器人仿真。现在让我们讨论如何创建机器人硬件并使用 ROS 进行编程。

机器人的核心组件之一是微控制器平台。微控制器本质上是一个芯片，我们可以在其上编写自己的代码。我们还可以配置芯片的引脚。微控制器用于各种应用。在机器人技术中，控制器用于连接传感器，例如超声波距离传感器、红外传感器等，以及调整机器人电机的速度。微控制器还可以通过串行通信与 PC 通信。

在本节中，你将了解一些与流行微控制器平台的基本连接，例如 Arduino ([`www.arduino.cc`](http://www.arduino.cc/)) 和 Tiva-C Launchpad ([`www.ti.com/tool/EK-TM4C123GXL`](http://www.ti.com/tool/EK-TM4C123GXL))，以及单板计算机，例如 Raspberry Pi 3 板 ([`www.raspberrypi.org`](http://www.raspberrypi.org))。

让我们从 Arduino 板开始。

## 将 Arduino 与 ROS 接口连接

Arduino 板卡基于微控制器平台，使用类似 C++ 的编程语言进行编程。市面上有多种 Arduino 板卡可供选择 ([`www.arduino.cc/en/Main/Products`](http://www.arduino.cc/en/Main/Products))。我们将使用 Arduino Mega，该板卡可在 [`https://store.arduino.cc/usa/arduino-mega-2560-rev3`](https://store.arduino.cc/usa/arduino-mega-2560-rev3) 购买。

图 5-33 展示了 Arduino Mega 2560 Rev3 板卡。

![图 5-33 Arduino Mega 2560 板卡](img/453257_2_En_5_Fig33_HTML.jpg)

你可以通过将 Arduino 板卡连接到电脑来对其进行编程。你可以从 [`www.arduino.cc/en/Main/Software`](https://www.arduino.cc/en/Main/Software) 下载 Arduino IDE。

当你启动 IDE 时，首先会看到如图 5-34 所示的窗口。

![图 5-34 Arduino IDE](img/453257_2_En_5_Fig34_HTML.png)

在 Arduino 编程语言中（与 C++ 类似），有许多可用的库来简化任务。例如，有用于与 PC 通信的库、用于向电机驱动器发送速度指令的库等等。

还有一个用于与 ROS 接口连接的库。使用这个库，Arduino 可以向 PC 发送/接收消息。这些消息在 PC 端会被转换为话题（topics）。Arduino 可以发布数据和订阅数据，类似于一个 ROS 节点。实际上，Arduino 扮演着 ROS 硬件节点的角色。

首先，让我们学习如何创建一个用于与 ROS 系统通信的 Arduino 库。

我们必须安装一个 ROS 包来创建这个库。命令如下：

```bash
$ sudo apt install ros-noetic-rosserial-arduino
```

这将安装将 Arduino 与 ROS 接口连接所需的必要包。

下一步是打开 Arduino IDE。选择文件菜单 ➤ 首选项。你会得到如图 5-35 所示的窗口。

![图 5-35 Arduino 首选项窗口](img/453257_2_En_5_Fig35_HTML.jpg)

打开一个新终端，并切换到首选项窗口中提到的“项目文件夹”路径。当你切换到该文件夹时，可以找到另一个名为 `libraries` 的文件夹。然后切换到 `libraries` 文件夹并执行以下命令（见图 5-36）：

![图 5-36 为 Arduino 创建 ROS 库](img/453257_2_En_5_Fig36_HTML.jpg)

```bash
$ rosrun rosserial_arduino make_libraries.py .
```

当你运行上述命令时，可以在终端上看到打印出的消息。这实际上是在为 ROS 创建 Arduino 库。

完成该过程后，检查 `libraries` 文件夹。`ros_lib` 文件夹就是为 ROS 创建的 Arduino 库。

关闭 Arduino IDE 并重新启动。然后转到 文件 ➤ 示例 ➤ `ros_lib`。你会看到一系列使用 Arduino 和 ROS 的示例。让我们讨论一个基本示例：Blink。

Blink 基本上是 Arduino 的 Hello World 示例。当 Arduino 与 ROS 接口连接时，我们会得到一个话题。当我们向该话题发布消息时，LED 亮起；当我们再次发布消息时，LED 熄灭。这就像 LED 的切换。

图 5-37 展示了 Blink 示例。

![图 5-37 Arduino Blink 示例](img/453257_2_En_5_Fig37_HTML.jpg)

代码的工作原理不言自明。我们创建一个节点并订阅一个名为 `/toggle_led` 的话题。当有消息到达该话题时，LED 亮起；当下一个数据到达该话题时，LED 熄灭。

让我们将代码上传到 Arduino。为此，将 Arduino 插入笔记本电脑。

使用 `dmesg` 命令查找 Arduino 的串口（见图 5-38）：

![图 5-38 dmesg 命令的输出](img/453257_2_En_5_Fig38_HTML.jpg)

```bash
$ dmesg
```

Arduino 的串口设备是 `/dev/ttyACM0`。

使用以下命令更改设备的权限：

```bash
$ sudo chmod 777 /dev/ttyACM0
```

之后，从 Arduino IDE 中选择此串口设备：

```
转到 工具->端口->ttyACM0
```

现在我们可以编译此示例并将代码上传到板卡。

上传代码后，我们必须执行以下命令才能看到来自 Arduino 的话题。在每个单独的终端中执行每条命令。

启动 `roscore`：

```bash
$ roscore
```

在 PC 上启动 ROS 串行服务器。该节点负责话题与 Arduino 之间的转换。

```bash
$ rosrun rosserial_python serial_node.py /dev/ttyACM0
```

向 `/toggle_led` 话题发布一个值：

```bash
$ rostopic pub toggle_led std_msgs/Empty --once
```

这将点亮板卡上的 LED。如果我们再次执行，它会熄灭。

图 5-39 显示了输出结果。

![](img/453257_2_En_5_Fig39_HTML.jpg)

图 5-39

LED 切换命令

更多关于 ROS/Arduino 接口连接的示例，请访问 [`http://wiki.ros.org/rosserial_arduino/Tutorials`](http://wiki.ros.org/rosserial_arduino/Tutorials)。

## 在树莓派上安装 ROS

树莓派计算机是 DIY 项目和机器人技术中流行的板卡。该板卡成本低廉，其规格非常适合 DIY 项目。最新的树莓派 4 板卡具有以下规格：

*   *SoC 名称*：Broadcom BCM2711B0 四核 A72 (ARMv8-A) 64 位，主频 1.5GHz
*   *GPU*：Broadcom VideoCore VI
*   *网络*：2.4GHz 和 5GHz 802.11b/g/n/ac 无线局域网
*   *RAM*：1GB、2GB 或 4GB LPDDR4 SDRAM
*   *蓝牙*：蓝牙 5.0 和低功耗蓝牙 (BLE)
*   *GPIO*：40 针 GPIO 排针，已安装
*   *存储*：microSD
*   *端口*：两个 × micro-HDMI 2.0、3.5 mm 模拟音视频插孔、两个 × USB 2.0、两个 × USB 3.0、千兆以太网、显示串行接口 (DSI)、摄像头串行接口 (CSI)
*   *尺寸*：88 mm × 58 mm × 19.5 mm，46 g

树莓派 4 如图 5-40 所示。

![](img/453257_2_En_5_Fig40_HTML.jpg)

图 5-40

树莓派 4 板卡

那么，如何在此板卡上安装操作系统，然后再安装 ROS 呢？

下一节将解释安装操作系统和 ROS 的步骤。

## 将 Ubuntu Mate 镜像烧录到 Micro SD 卡

要在树莓派 4 上安装操作系统，你需要购买一张大于 16GB 的 micro SD 卡。Class 10 的 micro SD 卡是 Pi 的绝佳选择。

你可以在 [`http://a.co/1HyY8qr`](http://a.co/1HyY8qr) 购买 micro SD 卡。

你还需要购买一个 micro SD 读卡器或 SD 卡适配器来插入你的笔记本电脑。

你可以使用以下 GUI 工具将操作系统安装到 SD 卡中：

*   Balena Etcher ([`www.raspberrypi.org/software/`](http://www.raspberrypi.org/software/))
*   树莓派 Imager ([`www.raspberrypi.org/software/`](http://www.raspberrypi.org/software/))

我们将在树莓派 4 上安装 Ubuntu Mate。你可以从 [`https://ubuntu-mate.org/download/`](https://ubuntu-mate.org/download/) 下载 Ubuntu Mate 操作系统文件。从列表中选择树莓派选项。下载 64 位镜像文件，然后打开上述任一工具，将下载的文件写入你的 SD 卡。

完成写入过程后，你可以从 PC 上卸载 SD 卡，并将其插入树莓派 4。

## 启动进入 Ubuntu

插入 SD 卡后，将 5V、3A 电源适配器连接到树莓派 4，并将 Pi 连接到 HDMI 显示器。同时，通过 USB 连接键盘和鼠标。

系统启动，你会看到 Ubuntu Mate 桌面。

## 在树莓派上安装 ROS

你可以按照 [`http://wiki.ros.org/noetic/Installation/Ubuntu`](http://wiki.ros.org/noetic/Installation/Ubuntu) 上的 ROS 安装说明进行操作。这些说明对于 armhf 平台是相同的，因此在树莓派 4 上也能很好地工作。

## 总结

本章讨论了使用 ROS 进行编程。我们首先讨论了创建 ROS 工作区，了解了如何创建工作区以及如何创建 ROS 软件包。创建软件包后，我们学习了如何使用 C++和 Python 编写 ROS 节点，并分别用这两种语言编写了一个示例 ROS 节点。我们还讨论了 ROS 启动文件以及如何将节点包含在启动文件中。我们创建了一组与 ROS 中的 turtlesim 交互的示例，并使用了 TurtleBot 3 的 Gazebo 仿真。在本章末尾，我们学习了如何使用 ROS 对 Arduino 和 Raspberry Pi 等嵌入式板卡进行编程，这在创建机器人时非常有用。

下一章将讨论如何使用 ROS 创建轮式机器人的硬件和软件。

# 6. 使用 ROS 的机器人项目

上一章讨论了使用 ROS 客户端库（如 rospy 和 roscpp）进行编程。在本章中，你将看到如何将这些知识应用到真实的机器人上。你将了解如何制作一个与 ROS 兼容的低成本差速驱动机器人，以及如何在机器人上使用 ROS 执行航位推算。通过完成这个项目，你将更清晰地理解 ROS 概念及其应用场景。

你将应用前几章学到的知识，因此需要清晰理解前五章的内容才能完成本项目。你将学习如何组装机器人硬件、如何使用 Arduino 连接传感器、如何通过蓝牙接口连接 ROS 电脑与机器人、如何在 ROS 中创建机器人模型，以及最后如何编写节点来驱动机器人并执行航位推算。

## 轮式机器人入门

轮式机器人是移动机器人中很受欢迎的一类。顾名思义，这类机器人使用轮子进行运动。差速驱动是轮式机器人中最常见且最简单的配置类型。在这种配置中，有两个主动轮驱动机器人，以及一个或多个从动轮来支撑主动轮。主动轮具有驱动能力，而从动轮则没有。在本章中，你将学习如何构建差速驱动机器人的硬件，并编写与 ROS 交互的软件。通过本章，你将获得关于如何将机器人连接到 ROS 的基础概念。

## 差速驱动机器人运动学

我们将构建一个如图 6-1 所示的差速轮式机器人。

![](img/453257_2_En_6_Fig1_HTML.jpg)

图 6-1

差速驱动配置

在差速驱动中，机器人上的两个轮子以相反方向连接。这些轮子连接到执行器，通电后执行器会带动轮子旋转。通过调节电机速度，可以使机器人向不同方向移动。

如果两个电机以相同速度同向旋转，机器人则向前或向后移动。如果左轮静止而右轮转动，机器人会绕左轮旋转，反之亦然。如果两个轮子以相同速度但相反方向旋转，机器人会绕其轴心自转。调节轮子电机的速度会改变机器人的位置和朝向。

在这个项目中，我们试图将差速机器人从 A 点移动到 B 点。如何实现呢？为此，我们必须根据轮速计算机器人的精确位置和朝向。如何计算机器人轮子的速度？通过使用一种称为*轮式编码器*的传感器。轮式编码器会计算每个轮子的转数。这个计数可以用来计算速度，进而计算机器人的位移和朝向。

机器人的位置和朝向可以用(x, y, z)和(roll, pitch, yaw)表示。x, y, z 代表机器人的三维坐标。*Roll*是机器人的侧向旋转，*pitch*是机器人的前后旋转，*yaw*通常被称为机器人的*航向*。

考虑一个在二维平面上的机器人。我们只需要关注三个分量来表示机器人的位置，即(x, y, θ)，其中θ(theta)是机器人的偏航角或航向。

x、y 和θ的示意图如图 6-2 所示。

![](img/453257_2_En_6_Fig2_HTML.jpg)

图 6-2

机器人在全局坐标系中的位置(x, y, θ)

为了分析机器人的运动，例如在机器人移动时计算其当前位置和朝向，我们必须求解机器人的运动学方程。机器人运动学是研究机器人运动而不考虑其成因的学科。运动学方程有两种类型：正向运动学和逆向运动学。运动学方程因机器人类型而异。

在差速驱动机器人中，正向运动学定义如下：(x, y, θ)是机器人的当前位置，t 是当前时间。运动学方程可以在已知 V 左和 V 右值的情况下，求出机器人在 t+δt 时刻的下一个位置(x', y', θ')，其中δt 是微小的时间间隔，V 左和 V 右分别是左轮和右轮的速度。

那么，如何求出(x', y', θ')呢？为了找到机器人的未来位置，我们可以分析一个差速驱动机器人模型。图 6-3 展示了对差速驱动机器人模型的分析。

![](img/453257_2_En_6_Fig3_HTML.jpg)

图 6-3

差速驱动配置分析

图 6-3 展示了机器人的一些参数。两个轮子之间的距离为 l。两个轮子的速度分别为 Vr 和 Vl。这里引入了三个新术语：R、ICC（瞬时旋转中心）和ω。ICC 是两个轮子的假想旋转中心点。R 是从 ICC 到机器人中心的距离。ω是角速度（2π/180）（弧度/秒）。

图 6-4 是移动机器人配置的另一个示意图。ωδt 是机器人在一个称为δt 的时间步长内的角位移。

![](img/453257_2_En_6_Fig4_HTML.jpg)

图 6-4

分析差速驱动机器人的运动

图 6-5 展示了计算(x', y', θ')的公式，以及 R、ωδt 和 ICC 的计算公式。

![](img/453257_2_En_6_Fig5_HTML.jpg)

图 6-5

正向差速运动学方程

在公式中，n[r]和 n[l]是来自每个轮子的编码器计数。而 step 是对应于编码器每计数一次轮子所覆盖距离的值。因此，基本上，我们可以根据机器人的当前位置、编码器脉冲数以及固定测量值（如步进距离和轮距）来计算机器人的下一个位置。

你将在后续章节中看到如何在 ROS 中实现这些方程。

## 构建机器人硬件

本节讨论差速驱动机器人的完整构建过程。

我们并非从头开始制造机器人；相反，我们可以购买一个低成本的机器人平台，并集成所有传感器使其工作。我们将使用标准的双轮驱动（2WD）平台，如图 6-6 所示。

![](img/453257_2_En_6_Fig6_HTML.jpg)

图 6-6

2WD 机器人套件

## 购买机器人组件

以下列出了你需要购买的完整机器人套件组件。

### 机器人底盘

该 2WD 套件包含一个塑料底盘、一对塑料减速电机、一个万向轮（自由轮）、一个编码盘以及必要的螺母、螺栓和螺钉。

图 6-7 展示了该套件中的组件。

![](img/453257_2_En_6_Fig7_HTML.jpg)

图 6-7

2WD 机器人套件组件

这是一个常见的平台，可在大多数在线机器人网站上找到，包括[`https://robu.in/product/transparent-robot-smart-car-chassis/`](https://robu.in/product/transparent-robot-smart-car-chassis/)。

该机器人套件售价约为 12 美元。

### 附加电机与车轮

我们可以使用套件自带的电机和车轮，也可以选择特定配置的电机和车轮。这里，我们使用的是转速为 100 RPM、车轮直径为 6.5 厘米的电机。

电机和车轮可在[`http://a.co/7XyvdKh`](http://a.co/7XyvdKh)购买。

### 电机驱动器

电机驱动器是一种电子电路板，通过输入脉宽调制（PWM）信号来调节电机速度。我们为本机器人使用的电机驱动器如图 6-8 所示。

![](img/453257_2_En_6_Fig8_HTML.jpg)

图 6-8

L-298 电机驱动器

该电机驱动板采用 L298N 芯片（[`www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf`](http://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf)），输入电压范围为 5 伏至 35 伏，最大驱动电流可达 2 安培。一个电机驱动器可控制两个电机的速度，因此本机器人仅需一个电机驱动器。

该板可在[`http://a.co/0a3dJR8`](http://a.co/0a3dJR8)购买。此板很受欢迎，如果该网站无法访问，您可以通过谷歌搜索该板以查找其他网站。

### 光学编码器

需要一个重要的传感器来测量机器人每个车轮行进的距离。市场上有不同类型的车轮编码器。光学编码器和正交编码器是常用的类型。在光学编码器中，使用红外 LED 检测车轮旋转，而磁性正交编码器则使用霍尔效应传感器检测旋转。正交编码器可以检测车轮的前进和后退运动；例如，如果车轮向前移动，计数值增加；如果向后移动，计数值减少。然而，在大多数光学编码器中，我们必须使用自己的逻辑来判断车轮方向。

在本机器人中，我们使用一个简单的光学编码器。我们可以使用一个光学编码器和一个可安装在车轮轴上的编码盘。图 6-9 展示了传感器的外观以及如何将光盘连接到电机轴上。

![](img/453257_2_En_6_Fig9_HTML.jpg)

图 6-9

单个车轮的光学编码器套件。左图：光学编码器。右图：编码盘

我们为本项目选择了一个低成本的光学编码器套件。图 6-9 展示了编码器包。它包含一个光盘和一个用于单个车轮的光学编码器传感器。我们的项目需要一对这样的套件。

图 6-10 展示了如何连接车轮光盘和编码器。务必检查编码盘是否位于编码器槽内。魔术师机器人套件中预留了安装光学编码器的位置。

![](img/453257_2_En_6_Fig10_HTML.jpg)

图 6-10

将光盘和传感器安装到车轮轴上

编码器对的价格低于 10 美元。

您可以在[`https://robokits.co.in/motors/bo-motor/bo-motor-wheel-encoder-disc-encoder-sensor-combo`](https://robokits.co.in/motors/bo-motor/bo-motor-wheel-encoder-disc-encoder-sensor-combo)购买该套件。

以下网站提供了关于编码器类型的更多信息：[`www.anaheimautomation.com/manuals/forms/encoder-guide.php#sthash.6YmwLmvD.dpbs`](http://www.anaheimautomation.com/manuals/forms/encoder-guide.php%2523sthash.6YmwLmvD.dpbs)。

### 微控制器板

我们使用 Arduino Mega 2560 板来控制机器人电机并获取传感器数据。该板可在许多在线商店购买，包括[`www.robotshop.com/en/arduino-mega-2560-microcontroller-rev3.html`](http://www.robotshop.com/en/arduino-mega-2560-microcontroller-rev3.html)。

### 蓝牙扩展板

我们通过蓝牙接口与机器人通信，特别使用一种名为 HC-05 Bluelink 5V TTL 的流行低成本模块（见图 6-11）。该模块与 Arduino 直接兼容。市场上还有其他扩展板，但它们工作在 3.3V 电平，因此您可能需要使用电平转换器才能使其正常工作。

![](img/453257_2_En_6_Fig11_HTML.jpg)

图 6-11

Bluelink 蓝牙模块

您可以在[`www.rhydolabz.com/wireless-bluetooth-ble-c-130_132/hc05-bluelink-5v-ttl-p-1726.html`](http://www.rhydolabz.com/wireless-bluetooth-ble-c-130_132/hc05-bluelink-5v-ttl-p-1726.html)订购此模块。

### 夏普红外测距传感器

我们使用一种流行的低成本夏普红外传感器（GP2Y0A41SK0F），其测量范围为 4–30 厘米，用于机器人中的障碍物检测（见图 6-12）。该传感器输出的电压与测量的距离成正比。借助微控制器内部的 ADC，可以将传感器输出的电压转换为相应的数字值。然后，该值可以与距离进行校准，并用于检测障碍物。

![](img/453257_2_En_6_Fig12_HTML.jpg)

图 6-12

夏普红外传感器（GP2Y0A41SK0F）

您可以通过以下链接购买夏普红外传感器：[`https://robu.in/product/sharp-ir-distance-measuring-sensor-unit-4-30-cm-cable/`](https://robu.in/product/sharp-ir-distance-measuring-sensor-unit-4-30-cm-cable/)。

### 机器人框图

图 6-13 展示了我们将要搭建的机器人框图。

![](img/453257_2_En_6_Fig13_HTML.jpg)

图 6-13

带引脚排列的移动机器人框图

两个电机连接到一个 L-298 H 桥（[`www.build-electronic-circuits.com/h-bridge/`](http://www.build-electronic-circuits.com/h-bridge/)）。你可以将一个电机的极性反接，因为每个电机连接在机器人的两端。

要控制 H 桥，需要在 H 桥和 Arduino 之间建立若干连接。主要连接包括使能引脚和两个输入引脚。使能引脚用于激活当前 H 桥，两个 IN 引脚决定电机的旋转方向。控制两个电机总共需要六个引脚。Arduino 向这些引脚发送适当的信号来控制电机运动。

接下来需要连接的传感器是轮式编码器。轮式编码器有三个引脚：VCC、GND 和输出。VCC 和 GND 可以连接到 Arduino 的 VCC 和 GND，两个编码器的输出可以连接到 Arduino 的 **3** 和 **2** 引脚。

蓝牙模块有四个引脚：VCC、GND、TX 和 RX。TX 和 RX 分别是发送和接收引脚。你需要将蓝牙 TX 引脚连接到 Arduino RX1 引脚，蓝牙 RX 引脚连接到 Arduino TX1 引脚。Arduino Mega 上有三个串行连接；我们使用的是 Arduino 的第二个串行连接。VCC 和 GND 是 5 伏，与编码器类似。

Sharp 测距仪有三个引脚：VCC、GND 和 Vo。Vo 引脚将输出与距离对应的模拟电压。可以使用 Arduino ADC 将模拟电压转换为数字值。

我们来讨论一下每个组件的电压分配。电机的工作电压在 5 到 9 伏之间，因此电机驱动器应在此范围内供电。所有其他组件在 5 伏电压下工作。因此，你应该能够以这样的方式分配电源，使每个组件获得足够的电力；所有组件的 GND 也应该是共用的。我们可以通过电池或 7 伏或 9 伏直流适配器为机器人供电。有线电源适合用于测试机器人。

## 组装机器人硬件

完全组装好的机器人如图 6-14 所示。Arduino、电机驱动器、蓝牙和红外测距传感器已完全接线并安装在机器人顶部。你可以根据自己的逻辑将组件组合在一起。

![](img/453257_2_En_6_Fig14_HTML.jpg)

图 6-14

组装好的轮式机器人

## 使用 URDF 创建 3D ROS 模型

我们已经完成了机器人的组装，现在可以开始为其编程了。第一步是在 ROS 中制作机器人模型，这被称为 URDF（统一机器人描述格式）。URDF 包含机器人 3D 模型、机器人关节、连杆、机器人传感器、执行器、控制器等的所有信息。

我们将为我们的机器人创建一个 URDF 模型，其中包含机器人的 3D 表示、关节和连杆列表。

URDF 基本上是一个 XML 文件，其中包含用于表示关节和连杆的 XML 标签（[`http://wiki.ros.org/urdf`](http://wiki.ros.org/urdf)）。URDF 的另一种表示形式称为 Xacro（[`http://wiki.ros.org/xacro`](http://wiki.ros.org/xacro)）。在 Xacro 表示中，我们可以使用 URDF 创建宏定义。它可以使我们的 URDF 代码更短且可重用。

URDF 教程列表可在 ROS 维基上找到，网址为 [`http://wiki.ros.org/urdf/Tutorials`](http://wiki.ros.org/urdf/Tutorials)。

以下描述了 URDF 中标签的基本用法：

```

在 `<link> </link>` 标签内，我们可以定义机器人连杆的属性，其中包含惯性参数、碰撞参数和视觉表示。机器人连杆的形状在 `visual` 标签中提及。`visual` 标签可以包含原始形状或 3D 网格文件。

使用 URDF 创建的机器人模型通常保存在 ROS 包中；它被命名为“`robot_name_description`”。

移动机器人的 URDF 包保存在名为“`mobile_robot_description`”的包中。你可以在第 [6](http://dx.doi.org/10.1007/978-1-4842-3405-1_6) 章的代码文件夹中找到这个包。URDF 文件位于 `mobile_robot_description/urdf/robot_model.xacro`。

以下解释了 `robot_model.xacro` 中的一个重要部分：

```
........................

```

URDF 或 Xacro 是 XML 文件，因此头部是 XML 版本，如前面的代码片段所示。

现在，我们可以在 `<robot> </robot>` 标签内定义机器人模型。机器人的连杆和关节定义位于此标签内。

在前面的代码中，你可以看到 `base_footprint` 的连杆定义和一个名为 `base_joint` 的关节定义。通常，我们创建一个名为 `base_footprint` 的虚拟连杆，它作为其他连杆的参考。

在“`base_footprint` 连杆”之后，你可以看到关节定义。关节是两个连杆的连接。这两个连杆是“`base_footprint`”和“`base_link`”。“`base_link`”的定义如下所示。

在“`base_link`”定义中，我们可以看到连杆的视觉和碰撞参数的定义，以及惯性参数。在“`visual`”定义中，你可以看到提到了一个网格文件，这意味着它显示为一个连杆。还提到了连杆的原点和方向。网格文件位于我们的机器人模型中。此部分中的网格文件是一个没有轮子的机器人底盘。

以下代码片段展示了如何定义轮式关节。轮式关节是一个旋转关节，但在这个项目中，它是一个固定关节。以下仅用于可视化目的。

以下代码展示了如何将原始形状作为视觉元素放入我们的模型中。ROS 中有几种可用的原始形状。其中一种模型是圆柱体。

机器人模型可以在 Rviz 中可视化。要可视化模型，请将“`mobile_robot_description`”包复制到你的 `catkin_ws/src` 文件夹，并使用 `catkin_make` 构建包。

使用以下命令在 Rviz 中查看机器人模型：

```
$ roslaunch mobile_robot_description view_robot.launch
```

图 6-15 显示了 Rviz 中的机器人 URDF 模型。你可以使用鼠标更改相机视角，以便从不同角度观察机器人。

![](img/453257_2_En_6_Fig15_HTML.jpg)

图 6-15 Rviz 中的机器人模型

我们也可以检查启动文件以在 Rviz 中可视化机器人。它位于 `mobile_robot_description/launch/view_robot.launch`。

启动文件的第一步是将 Xacro 文件加载为名为“`robot_description`”的 ROS 参数。

`robot_state_publisher` 节点将机器人模型的关节状态发布到 `/tf`（[`http://wiki.ros.org/tf`](http://wiki.ros.org/tf)）话题。`/tf` 话题对于进行更高级别的处理很有用。

下一行代码启动 Rviz，并加载 `mobile_robot_description/config` 文件夹中保存的配置文件。

## 使用机器人固件

本节将讲解如何对 Arduino Mega 进行编程，以读取机器人传感器数据并控制电机。我们已经将传感器和电机连接到相应的 Arduino 引脚上。同时，我们也将蓝牙分线板连接到了图 6-13 所示的对应引脚。在第 5 章中，我们已经了解了如何使用 `rosserial` 对 Arduino Mega 进行编程，以及如何发布/订阅 ROS 话题。在本项目中，我们将使用 `rosserial` 来发布传感器数据并订阅电机速度。

完整的 Arduino 固件位于 `chapter_6/Arduino_Firmware/final_code` 文件夹中。

让我们来看一下 Arduino 固件代码。图 6-16 展示了固件代码中的主要逻辑。

![](img/453257_2_En_6_Fig16_HTML.jpg)

图 6-16 Arduino 固件代码

首先要讨论的 Arduino 代码部分是 Arduino 的 `setup()` 函数。在 `setup()` 函数中，我们实际上是在使用串口和波特率初始化 ROS Arduino 节点。

在初始化 ROS 节点的同时，我们还需要设置发布者和订阅者。此外，我们还需要配置电机和编码器的引脚。串口引脚与蓝牙模块相连，因此，如果任何设备（如 PC 或智能手机）与该蓝牙模块配对，该设备就能读取机器人的所有数据，并向 Arduino 发送命令。我们使用 PC 与机器人中的 Arduino 进行通信。

以下代码片段展示了 `setup()` 函数的结构。蓝牙板的默认波特率是 9600。可以使用以下步骤更改蓝牙板的波特率（[`www.rhydolabz.com/wiki/?p=8956`](http://www.rhydolabz.com/wiki/%253Fp%253D8956.)）。如果更改了波特率，则可以从 9600 更改为 115200。

```
void setup()
{
  //将 Serial1 和蓝牙设置为通过蓝牙进行通信的默认串口
  nh.getHardware()->setPort(&Serial1);
  nh.getHardware()->setBaud(9600);
  //初始化 ROS 节点
  nh.initNode();
  //设置发布者
  nh.advertise(l_enc_pub);
  nh.advertise(r_enc_pub);
  nh.advertise(sharp_distance_pub);
  //设置订阅者
  nh.subscribe(left_speed_sub);
  nh.subscribe(right_speed_sub);
  nh.subscribe(reset_sub);
}
```

在 `void loop()` 函数中，Arduino 发布左右编码器的值、发布红外传感器的值、订阅电机速度，并向电机驱动器更新信号。

以下是 `loop()` 函数的代码片段；Arduino 将以 10Hz 的频率发布编码器和红外传感器的值，并持续订阅左右电机的速度以更新电机速度：

```
void loop()
{
  unsigned long currentMillis = millis();
  if (currentMillis - previousMillis >= interval)
  {
    previousMillis = currentMillis;
    l_encoder_msg.data = pulses1;
    r_encoder_msg.data = pulses2;
    l_enc_pub.publish(&l_encoder_msg);
    r_enc_pub.publish(&r_encoder_msg);
    update_IR();
  }
  update_Motor();
  nh.spinOnce();
  delay(20);
}
```

在编译并将机器人固件上传到 Arduino 后，我们现在可以通过蓝牙将机器人连接到 PC。你可以拔掉用于向 Arduino 上传代码的 USB 线；相反，你可以直接使用电池通过直流电源插孔为 Arduino 供电。

## 使用 ROS 对机器人进行编程

一旦你将 Arduino 连接到直流电源插孔并为机器人的所有传感器供电，现在就可以测试机器人了。

第一步是将机器人的蓝牙连接到 PC。你可以通过进入 Ubuntu 设置 ➤ 蓝牙轻松完成此操作。确保 PC 上的蓝牙已打开；然后你可以找到 HC-05 设备，即图 6-17 中所示的机器人蓝牙。

![](img/453257_2_En_6_Fig17_HTML.jpg)

图 6-17 机器人蓝牙

当你点击蓝牙设备时，它会要求输入 PIN 码。默认 PIN 码是 1234。你也可以更改此 PIN 码。你可以在更改蓝牙波特率时更改 PIN 码。点击**确认**按钮与机器人蓝牙配对，如图 6-18 所示。

![](img/453257_2_En_6_Fig18_HTML.jpg)

图 6-18 配对蓝牙

配对后，HC-05 将显示已连接。一旦连接成功，你可以输入以下命令通过串口启动蓝牙通信。为了启动串口连接，我们需要知道蓝牙的 MAC 地址；你可以从蓝牙设置中找到它。

```
$ sudo rfcomm connect /dev/rfcomm0 '20:16:04:18:61:60'
```

如果连接正常，你将看到如图 6-19 所示的内容。如果连接成功，我们可以启动 `rosserial` Python 节点，该节点将通过串口 `/dev/rfcomm0` 连接机器人和 PC。

启动 `roscore`

```
$ roscore
```

使用以下命令启动 `rosserial` 节点。你可以在此命令中指定蓝牙串口和波特率。`serial_node.py` 充当 ROS 和 Arduino 之间的桥接节点（[`http://wiki.ros.org/rosserial_python`](http://wiki.ros.org/rosserial_python)）。

```
$ rosrun rosserial_python serial_node.py _port:=/dev/rfcomm0 _baud:=9600
```

![](img/453257_2_En_6_Fig19_HTML.jpg)

**图 6-19**

连接到串口

当你启动上述命令时，你可以看到 Arduino 中的发布者和订阅者。你可以在图 6-20 中找到输出。

![](img/453257_2_En_6_Fig20_HTML.jpg)

**图 6-20**

`rosserial` Python 节点的输出

启动 `rosserial` Python 节点后，你可以使用以下命令检查 `rostopic` 的输出：

```
$ rostopic list
```

![](img/453257_2_En_6_Fig21_HTML.jpg)

**图 6-21**

`rostopic list` 的输出

图 6-20 显示了 `rostopic list` 命令的输出。Arduino 订阅的话题是电机的左右速度和复位命令。Arduino 发布的话题是机器人编码器数据和测距传感器数据。图 6-22 显示了机器人使用 `rosserial` 节点发布和订阅的 ROS 话题。

![](img/453257_2_En_6_Fig22_HTML.jpg)

**图 6-22**

ROS 串行节点发布者和订阅者列表

你可以使用以下指令启动蓝牙节点：

```
# 启动 roscore
$ roscore

# 启动蓝牙驱动节点
$ rosrun rosserial_python serial_node.py _port:=/dev/rfcomm0 _baud:=9600
```

## 遥控操作节点

键盘遥控操作节点的目的是使用键盘按键驱动机器人。这用于验证机器人是否正常工作并沿正确方向移动。它类似于 `turtlesim` 中使用的遥控操作节点。

键盘遥控操作节点位于 `chapter_6/mobile_robot_pkg/scripts/robot_teleop_key`。这是一个 Python 代码，遥控操作节点如图 6-23 所示。

![](img/453257_2_En_6_Fig23_HTML.jpg)

**图 6-23**

遥控操作节点

## Twist 消息到电机速度节点

Twist 到电机速度节点订阅 ROS twist 消息（`geometry_msgs/Twist`）并发布左右电机速度（`std_msgs/Int32`）。你可以在 `chapter_6/mobile_robot_pkg/scripts/twist_to_motors.py` 找到该代码。

图 6-24 显示了该节点的输入和输出。该节点实现了运动学方程，将 ROS Twist 消息转换为电机速度。

![](img/453257_2_En_6_Fig24_HTML.jpg)

**图 6-24**

Twist 到电机速度节点

## 差速到 TF 节点

里程计节点是航位推算项目中的一个重要 ROS 节点。该节点订阅左右编码器的脉冲数，并计算里程计数据。里程计数据是机器人的局部位置，即机器人相对于其起始位置的位置。我们将使用这些里程计数据来移动机器人，并将其旋转到所需角度。里程计节点实现了运动学方程来计算机器人的位置，这就是我们从 `/odom` 话题获取的里程计数据（见图 6-25）。

![](img/453257_2_En_6_Fig25_HTML.jpg)

**图 6-25**

差速到 TF 节点

左右脉冲数是 `std_msgs/Int32` 消息，`/odom` 是 `nav_msgs/Odometry` 消息。你可以在 `mobile_robot_pkg/scripts/diff_tf.py` 找到该节点。

## 航位推算节点

航位推算是本项目讨论的最后一个节点。该节点订阅三个话题：用于获取机器人位置的 `odom`、用于避免机器人碰撞的障碍物检测，以及作为机器人目的地的 `/move_base_simple/goal`。

图 6-26 展示了航位推算节点的工作原理。

![](img/453257_2_En_6_Fig26_HTML.jpg)

**图 6-26**

航位推算节点

在计算出要行驶的距离后，该节点向机器人发送适当的指令速度以到达该位置。目标位姿是从 Rviz 控制面板获取的。Rviz 中有一个专用按钮用于指令目标位置。

该节点的工作方式如下。当该节点到达目标点 `(x, y, theta)` 时，它会发送一个 `twist` 消息来旋转机器人，使其对准目标点。旋转是通过从 `odom` 话题获取反馈来完成的。在与目标机器人对准后，它会发送一个线速度指令，使机器人直线移动，同时从 `/odom` 话题获取反馈以确保到达目的地。如果到达目的地，机器人就会停止。

目前，我们为目标点添加了一些容差。机器人可能不会精确地停在目标点——可能会有一些漂移，因此在操作过程中会添加目标位置的容差。

如果机器人前方有障碍物，该节点会将指令速度设为零，使机器人停在那个位置。

## 最终运行

在本节中，你将了解如何测试机器人。确保蓝牙驱动节点工作正常并能获取话题。如果工作正常，请按照以下步骤开始操作机器人。

将 PC 蓝牙与机器人配对，并启动蓝牙驱动以验证连接是否正常。之后，退出该节点并启动以下启动文件以启动所有节点：

```
# 在 PC 上启动机器人独立启动文件
$ roslaunch mobile_robot_pkg robot_standalone.launch
```

此命令将启动所有节点，并使用以下命令启动 Rviz：

```
$ rosrun rviz rviz
```

打开位于`mobile_robot_description/config/robot.rviz`的配置文件。这将显示机器人模型，与图 6-27 所示非常相似。

![](img/453257_2_En_6_Fig27_HTML.jpg)

图 6-27

Rviz 中的机器人模型可视化

现在，你可以使用 Rviz 面板顶部的“2D Nav Goal”按钮在 Rviz 中指令机器人的目标位置（见图 6-28）。

![](img/453257_2_En_6_Fig28_HTML.jpg)

图 6-28

在 Rviz 中设置目标位置

图 6-29 中的框图展示了航位推算项目中节点的详细互连。

![](img/453257_2_En_6_Fig29_HTML.jpg)

图 6-29

节点互连

如果你只想简单地运行机器人，可以启动`roslaunch mobile_robot_pkg keyboard_teleop.launch`。

该启动文件会启动蓝牙驱动、`twist`到电机节点以及键盘遥控节点，从而使用键盘移动机器人。

## 总结

本章讨论了一个使用 ROS 的机器人项目。本章的主要目的是让你在真实机器人上获得 ROS 的实践经验。该项目是关于创建一个由 ROS 接口指令的差速驱动机器人。

本章首先讨论了构建项目所需的硬件。你看到了原型机器人硬件的基本组件。所有硬件组件都可以在市场上以低成本获得。在正确连接机器人组件后，你了解了如何创建用于移动机器人的 ROS 软件。你了解了如何创建机器人的 URDF 模型以及如何编写用于控制机器人的嵌入式代码。之后，你用 Python 编写了 ROS 节点，用于接收来自嵌入式板的值并在 Rviz 工具中显示。最后，你了解了如何使用 Rviz 移动机器人。

## 索引

### A
访问修饰符
Arduino Mega 2560 开发板

### B
蓝牙模块
蓝牙驱动节点
配置文件
航位推算节点
互连节点
里程计节点
配对节点
发布者与订阅者列表
rosserial 节点
rosserial Python 节点
串口
遥控节点
扭力转电机速度节点

### C
C++ 语言
Bjarne Stroustrup
Boost 库
CMake (cmake.org)
GCC/G++ 编译器
GDB 参见 GNU 项目调试器 (GDB)
安装
Linux
Makefile
主代码
make 命令
OOP 参见面向对象编程 (OOP)
Python 源代码
Ubuntu Linux
验证
客户端库
回调函数
概念
getParam() 函数
头文件与模块
Hello World
构建 C++ 节点
CMakeLists.txt
定义
计算图
编辑 CMakeLists.txt 文件
启动文件
节点执行
包创建
Python 节点创建
Python 节点执行
日志操作
消息定义
NodeHandle
创建
节点
打印消息
publish() 命令
roscpp 与 rospy
ROS CPP 与 ROS Py
sleep 函数
roslisp
rospy
setParam() 函数
sleep() 函数
spin() 函数
订阅
TurtleBot 参见 TurtleBot
仿真 (ROSPy)
TurtleSim 参见 TurtleSim
编程 (rospy)
命令行界面 (CLI)
命令行工具，talker 与 listener 节点
跨平台
Makefile (CMake)

### D, E, F
数据隐藏
Debian 软件包
差速轮式机器人
分析
角位移
配置
全局坐标系
运动学方程
参数
轮式编码器
磁盘操作系统 (DOS)

### G
Gazebo 仿真器
GNU 项目调试器 (GDB)
编译过程
调试器工具
gdb 命令
gedit 文本编辑器
hello_world.cpp 代码
Linux 系统
命名空间 std
Ubuntu Linux
验证

### H
Hokuyo 激光雷达

### I, J
集成开发环境 (IDEs)
Intel NUC
Intel RealSense

### K
运动学方程

### L, M
Linux 内核
长期支持版 (LTS)

### N
NVIDIA TX1/TX2

### O
面向对象编程 (OOP)
访问修饰符
类/对象
数据类型
异常处理
文件/流
fstream 头文件
函数定义
继承
派生类/基类
派生类 public/protected/private
源代码
继承 (C++)，public/protected/private
命名空间概念
对象
读/写
程序
STL
结构体/类
Odroid XU4
开源机器人基金会

### P, Q
包创建，(ROS)
catkin_create_pkg
CMakeLists.txt
package.xml
src 文件夹
可编程逻辑控制器 (PLC)
编程嵌入式开发板
Arduino
闪烁命令
dmesg 命令
IDE
LED 切换命令
mega 2560 开发板
偏好设置窗口
ROS 库创建
ROS 包安装
树莓派 3 开发板，规格
启动/Ubuntu
ROS 安装
规格
开发板
Ubuntu Mate 镜像/微型 SD 卡
脉宽调制 (PWM)

### Python
编程语言
类
代码缩进
计算机视觉
跨平台语言
执行
文件
函数定义
基本概念
处理
异常处理
串口
Hello World 程序
IDE
输入/条件语句
安装
解释器
循环
机器学习/深度学习
模块
概述
PySerial 安装
机器人学
科学计算/可视化
脚本方法
分号
静态与动态类型
Ubuntu 16.04 LTS
变量

### R
树莓派 3 开发板
REEM-C
Robonaut 2
机器人应用
机器人项目
蓝牙
构建
硬件组装
框图
蓝牙模块
断磁编码器
微控制器板
电机驱动
电机/轮子
机器人底盘
Sharp 红外传感器
2WD 机器人套件
航位推算节点
差速轮式机器人
3D ROS 模型 (URDF)
固件
过程
互连节点
键盘遥控节点
loop() 函数
里程计节点
setup() 函数
扭力转电机速度节点
轮式机器人
机器人操作系统 (ROS) 参见 机器人编程
架构
执行器与传感器
通信
进程间通信
发布者/订阅者节点
原子单元
能力
命令行工具
通用平台/机器人应用
社区
计算
概念
计算平台
发行版
生态系统/社区支持
方程
广泛工具/仿真器
文件系统
hello world，talker/listener 节点
高级编程语言
安装
添加密钥
ARM 开发板
二进制安装
发行版
环境
Kinetic Kame
Kinetic 软件包
操作系统
OS X
软件包依赖
平台
rosdep
单板计算机
软件/更新
应用
source.list
Ubuntu/Linux
Ubuntu 仓库
更新软件包列表
版本
进程间通信
消息传递接口
消息类型描述
现成算法
操作系统
软件包清单
软件包
项目历史
原型设计
机器人 参见 传感器/机器人，ROS
ROS 2.0
roscore
消息
ROS 仓库
Rviz/Rqt
自动驾驶汽车
服务类型定义
第三方库
turtlesim 参见 TurtleSim
机器人编程
执行器/传感器
社区支持
组件
C++/Python
定义
易于原型设计
通用框图
高级面向对象编程
工业应用
输入设备
进程间通信
底层设备控制
PC/SBC 与微控制器/PLC
性能
编程语言
机器人软件框架
自主决策
第三方库
线程
Rviz/Rqt

### S
传感器/机器人，ROS
Hokuyo 激光雷达
Intel RealSense
Pepper
流行
REEM-C
Robonaut 2
TeraRanger
TurtleBot 2
通用机器人臂
Velodyne
工作流程
Xsense MTi IMU
ZED 相机

### Shell 命令
apt-get 命令
cd 命令
cp 命令
dmesg 命令
dpkg 命令
htop 命令
kill 命令
ls 命令
lspci 命令
lsusb 命令
手册页 (ls)
mkdir 命令
mv 命令
nano 命令
poweroff 命令
ps 命令
pwd 命令
reboot 命令
rm 命令
rmdir 命令
sudo 命令
终端命令

### 标准模板库 (STL)

### T
TeraRanger
TurtleBot 2
TurtleBot 仿真，ROSPy
教育/研究
嵌入式开发板
启动过程命令
Gazebo 仿真
遥控应用
turtlebot_gazebo 包
move_distance.py 节点
障碍物范围
TurtleBot 3
软件包安装
TurtleSim
命令
参数列表
屏幕
服务列表
方形路径
遥控节点
话题
乌龟移动
2D 仿真器
TurtleSim 编程 (rospy)
背景颜色
move_distance.py
移动选项命令
计算图
geometry_msgs/Twist 消息
节点
输出窗口
Python 节点源代码
机器人位置消息定义
move_turtle_get_pose.py 代码
打印选项
乌龟位姿
turtlesim 节点
服务
两轮驱动 (2WD) 平台

### U
Ubuntu 操作系统
应用
Debian 架构
下载选项
文件系统
GNU/Linux
图形用户界面
安装
PC 要求
机器人学
Shell 命令 参见 Shell 命令
UNetbootin
设置
VirtualBox 参见 VirtualBox
虚拟机
统一机器人描述格式 (URDF)
连杆定义
连杆/关节定义
robot_model.xacro
Rviz
源代码
3D 模型
教程
可视化
Xacro
Unity Launcher
通用机器人臂

### V
Velodyne
VirtualBox
磁盘镜像 (VDI)
VirtualBox 虚拟机
添加选项
配置
DVD 镜像配置
客户机操作系统
光驱
共享文件夹
系统设置
动态分配/固定大小
客户操作系统安装
RAM 分配
启动按钮
Ubuntu 安装
桌面
空闲空间/硬盘
键盘布局
登录信息
选项
重启选项
根分区
其他选项
交换分区
第三方软件
时区设置
虚拟硬盘
虚拟机/客户机
Windows 主机
虚拟硬盘 (VHD)
虚拟机磁盘 (VMDK)

### W
工作空间/包 (ROS)
bashrc 文件
构建
文件/文件夹
构建系统
catkin_init_workspace
catkin 工作空间
catkin_ws
devel 文件夹
install 文件夹
make 命令
包
src 文件夹
轮式机器人

### X, Y
Xsense MTi IMU

### Z
ZED 相机