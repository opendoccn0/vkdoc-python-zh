# spin() 只是让 Python 保持运行，直到该节点被停止

```python
rospy.spin()

if __name__ == '__main__':
    listener()
```

该节点与 `listener.cpp` 类似。我们初始化节点并在 `/chatter` 话题上创建一个订阅者。订阅话题后，它会等待 ROS 消息。等待是通过 `rospy.spin()` 函数完成的。在 `callback()` 函数中，消息被打印出来。

### 执行 Python 节点

在本节中，我们将了解如何执行这些节点。无需编译 Python 节点。我们可以直接使用以下命令执行它们。您可以从图 5-14 中看到命令的输出。

![](img/453257_2_En_5_Fig14_HTML.jpg)

图 5-14 talker 和 listener Python 节点的输出

```
# 启动 roscore
$ roscore

# 启动 talker.py
$ rosrun hello_world talker.py

# 启动 listener.py
$ rosrun hello_world listener.py
```

### 创建启动文件

本节讨论如何为 C++ 和 Python 节点编写启动文件。ROS 启动文件的优点在于，我们可以通过单个命令运行任意数量的节点。

我们可以在包内创建一个名为 `launch` 的文件夹，并将启动文件保存在该文件夹中。

以下是 `talker_listener.launch`，它可以运行 C++ 可执行文件：

该启动文件可以一次性运行 talker 和 listener 节点。节点的包名位于 `pkg=` 字段中，可执行文件的名称位于 `type=` 字段中。您可以为节点指定任意名称。最好与可执行文件名相似。

将启动文件保存到 `launch` 文件夹后，您可能需要更改可执行文件的权限。以下展示了如何操作：

```
$ hello_world/launch$ sudo chmod +x talker_listener.launch
```

以下是执行此启动文件的命令。我们可以从任何终端路径执行它。

```
$ roslaunch hello_world talker_listener.launch
```

在 `roslaunch` 命令之后，使用包名，然后是启动文件名。

图 5-15 显示了输出。

![](img/453257_2_En_5_Fig15_HTML.jpg)

图 5-15 talker_listener.launch 文件的输出

要启动 Python 节点，请使用以下启动文件。您可以将其保存为 `launch/talker_listener_python.launch`。

保存后，也更改该文件的权限：

```
$ hello_world/launch$ sudo chmod +x talker_listener_python.launch
```

然后使用 `roslaunch` 命令执行启动文件：

```
$ roslaunch hello_world talker_listener_python.launch
```

输出与 C++ 节点相同。我们可以通过在运行启动文件的终端中按 `Ctrl+C` 来停止启动文件。

## 可视化计算图

您是否想看看启动文件执行时发生了什么？`rqt_graph` GUI 工具可以可视化 ROS 计算图。

使用我们在上一节中创建的任何启动文件：

```
$ roslaunch hello_world talker_listener.launch
```

然后在另一个终端中运行以下命令：

```
$ rqt_graph
```

图 5-16 显示了此 GUI 工具的输出。

![](img/453257_2_En_5_Fig16_HTML.jpg)

图 5-16 rqt_graph 工具的输出

在图中，您可以看到 `talker_node`，这是在启动文件中为 `talker` 指定的名称。`listener_node` 是 `listener` 节点的名称。`/chatter` 是 `talker_node` 发布的话题。它被 `listener_node` 订阅。

来自这两个节点的所有调试消息都会发送到 `/rosout`。调试消息是我们使用 ROS 调试函数（[`http://wiki.ros.org/roscpp/Overview/Logging`](http://wiki.ros.org/roscpp/Overview/Logging)）打印的消息。我们已经讨论过这些函数。`/rqt_gui` 节点也会向 `/rosout` 发送调试语句。

这就是 ROS 计算图的工作方式。

## 使用 rospy 编程 turtlesim

我们已经完成了 C++ 和 Python 中的“Hello World”ROS 示例。在本节中，我们将使用一个更有趣的应用程序。我们在 ROS 中看到了 turtlesim 应用程序。现在我们来看看如何使用 rospy 对 turtlesim 进行编程。我们使用 rospy 进行演示，因为它非常易于原型设计。在 turtlesim 中，有一只乌龟，我们可以在工作空间中移动它。

### 移动 turtlesim

本节讨论如何通过编程让 turtlesim 在其工作空间中移动。

你已经知道如何启动 turtlesim 应用程序。以下是需要运行的命令列表：

```
# 启动 roscore
$ roscore

# 在另一个终端中运行 turtlesim 节点
$ rosrun turtlesim turtlesim_node

# 以下是 turtlesim_node 正在发布的话题列表
$ rostopic list
/rosout
/rosout_agg
/turtle1/cmd_vel
/turtle1/color_sensor
/turtle1/pose
```

要在 turtlesim 应用程序中移动乌龟，需要将线速度和角速度发布到 `/turtle1/cmd_vel` 话题。

使用以下命令检查 `/turtle1/cmd_vel` 话题的类型：

```
$ rostopic type /turtle1/cmd_vel
geometry_msgs/Twist
```

这意味着 `/cmd_vel` 话题具有 `geometry_msgs/Twist` 消息类型，因此我们必须向该话题发布相同类型的消息才能移动机器人。

要查看 `geometry_msgs/Twist` 的定义，请使用以下命令：

```
$ rosmsg show geometry_msgs/Twist
```

该命令的输出如图 5-17 所示。

![](img/453257_2_En_5_Fig17_HTML.jpg)

图 5-17 geometry_msgs/Twist 消息的定义

twist 消息包含两个子部分：线速度和角速度。

如果我们设置机器人的线速度分量，它会向前或向后移动。在 turtlesim 中，我们只能设置 `linear.x` 分量，因为它只能沿 x 方向移动；y 和 z 方向没有运动。此外，我们可以设置 `angular.z` 分量来让机器人绕其轴旋转。其他分量没有效果。

关于此消息的更多信息，请访问 [`http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html`](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)。

如何通过命令行移动话题？使用 `rostopic`。以下命令将 `linear.x = 0.1` 的速度发布到 turtlesim 节点：

```
$ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist "linear:
  x:0.1
  y:0
  z:0
angular:
  x:0
  y:0
  z:0"
```

**注意**：你不需要输入完整的命令。使用 Tab 键可以自动补全命令。只需输入 `rostopic pub /turtle1/cmd_vel`，然后使用 Tab 键自动补全其他字段。

如何在 Python 节点中移动乌龟？

我们将创建一个名为 `move_turtle` 的新节点，并向 turtlesim 节点发布一个 twist 消息。图 5-18 显示了这两个节点之间的通信。

![](img/453257_2_En_5_Fig18_HTML.jpg)

图 5-18 move_turtle 节点和 turtlesim 节点的计算图

以下是 `move_turtle.py` 节点的代码。你可以阅读代码中的注释，以更好地理解每一行代码。

```python
#!/usr/bin/env python

import rospy
# 导入 Twist 消息：用于向 Turtlesim 发送速度
from geometry_msgs.msg import Twist
# 处理命令行参数
import sys

# 移动乌龟的函数：线速度和角速度作为参数
```

def move_turtle(lin_vel,ang_vel):

    rospy.init_node('move_turtle', anonymous=False)

    #`/turtle1/cmd_vel` 是我们需要发送 Twist 消息的话题

    pub = rospy.Publisher('/turtle1/cmd_vel', Twist, queue_size=10)

    rate = rospy.Rate(10) # 10hz

    #创建 Twist 消息实例

    vel = Twist()

    while not rospy.is_shutdown():

        #向消息中添加线速度和角速度

        vel.linear.x = lin_vel

        vel.linear.y = 0

        vel.linear.z = 0

        vel.angular.x = 0

        vel.angular.y = 0

        vel.angular.z = ang_vel

        rospy.loginfo("线速度 = %f: 角速度 = %f",lin_vel,ang_vel)

        #发布 Twist 消息

        pub.publish(vel)

        rate.sleep()

if __name__ == '__main__':

    try:

        #通过命令行提供线速度和角速度

        move_turtle(float(sys.argv[1]),float(sys.argv[2]))

    except rospy.ROSInterruptException:

        pass

```

这段代码通过命令行获取线速度和角速度。我们可以使用 Python 的 `sys` 模块在代码中获取命令行参数。一旦获取了线速度和角速度，它就会调用 `move_turtle()` 函数，该函数将这两个速度插入到 twist 消息中并发布。

你可以将代码保存为 `move_turtle.py`，并将其权限更改为可执行。

以下展示了如何运行它：

```
# 启动 roscore
$ roscore

# 启动 turtlesim 节点
$ rosrun turtlesim turtlesim_node
```

运行 `move_turtle.py` 节点，并附带命令行参数 `0.2` 和 `0.1`。即，线速度 = `0.2` m/s，角速度 = `0.1` rad/s。

```
$ rosrun hello_world move_turtle.py 0.2 0.1
```

如果你运行这段代码，会得到如图 5-19 所示的输出。它会画出一个圆。

![](img/453257_2_En_5_Fig19_HTML.jpg)

图 5-19

`move_turtle.py` 的输出

## 打印机器人的位置

你已经了解了如何发布海龟的速度。现在，你将学习如何从 `/turtle1/pose` 话题获取海龟的当前位置。

重新启动 `turtlesim_node` 并关闭 `move_turtle.py`。使用 `rostopic` 回显 `/turtle1/pose` 话题。海龟的当前位置如图 5-20 所示。

![](img/453257_2_En_5_Fig20_HTML.jpg)

图 5-20

来自话题 `/turtle1/pose` 的海龟位姿

```
$ rostopic echo /turtle1/pose
```

你会看到机器人当前的 `(x, y, theta)` 值以及海龟当前的线速度和角速度。

如果你想在 Python 节点中获取这个位置，你必须订阅名为 `/turtle1/pose` 的话题。为此，并从消息中获取数据，你需要知道 ROS 消息类型。以下命令可以找到消息类型：

```
$ rostopic type /turtle1/pose
turtlsim/Pose
```

如果你想知道消息定义，请使用以下命令：

```
$ rosmsg show turtlesim/Pose
```

如图 5-21 所示，消息内部包含五个术语：`x`、`y`、`theta`、线速度和角速度。

![](img/453257_2_En_5_Fig21_HTML.jpg)

图 5-21

`turtlesim/Pose` 的 ROS 消息定义

要了解更多关于此消息的信息，请参考 [`http://docs.ros.org/api/turtlesim/html/msg/Pose.html`](http://docs.ros.org/api/turtlesim/html/msg/Pose.html)。

让我们修改现有的 `move_turtle.py`，并添加订阅 `/turtle1/pose` 话题的选项。将此代码保存为 `move_turtle_get_pose.py`。

图 5-22 展示了程序的工作方式。它同时向 `turtlesim` 节点发布速度并订阅位置。

![](img/453257_2_En_5_Fig22_HTML.jpg)

图 5-22

`move_turtle_get_pose.py` 代码

```python
#!/usr/bin/env python

import rospy

from geometry_msgs.msg import Twist

from turtlesim.msg import Pose

import sys

#/turtle1/Pose 话题回调函数

def pose_callback(pose):

    rospy.loginfo("Robot X = %f : Y=%f : Z=%f\n",pose.x,pose.y,pose.theta)

def move_turtle(lin_vel,ang_vel):

    rospy.init_node('move_turtle', anonymous=True)

    pub = rospy.Publisher('/turtle1/cmd_vel', Twist, queue_size=10)

    #创建新的订阅者：话题名= /turtle1/pose: 回调函数名: pose_callback

    rospy.Subscriber('/turtle1/pose',Pose, pose_callback)

    rate = rospy.Rate(10) # 10hz

    vel = Twist()

    while not rospy.is_shutdown():

        vel.linear.x = lin_vel

        vel.linear.y = 0

        vel.linear.z = 0

        vel.angular.x = 0

        vel.angular.y = 0

        vel.angular.z = ang_vel

        rospy.loginfo("Linear Vel = %f: Angular Vel = %f",lin_vel,ang_vel)

        pub.publish(vel)

        rate.sleep()

if __name__ == '__main__':

    try:

        move_turtle(float(sys.argv[1]),float(sys.argv[2]))

    except rospy.ROSInterruptException:

        pass
```

这段代码不言自明。你可以看到添加了订阅 `/turtle1/pose` 话题代码的注释。

使用以下命令运行代码。图 5-23 显示代码正在打印机器人的位置和速度。

![](img/453257_2_En_5_Fig23_HTML.jpg)

图 5-23

`move_turtle_get_pose.py` 代码的输出

```
# 启动 roscore
$ roscore

# 重新启动 turtlesim 节点
$ rosrun turtlesim turtlesim_node

# 运行 move_turtle_get_pose.py 代码
$ rosrun hello_world move_turtle_get_pose.py 0.2 0.1
```

如果我们能同时获取位置和速度，我们就可以简单地命令机器人移动到特定距离，对吧？下一个例子是使用距离反馈移动机器人。

该代码是对 `move_turtle_get_pose.py` 代码的修改。

## 使用位置反馈移动机器人

我们可以将此代码保存为 `move_distance.py`。该节点与 `turtlesim` 之间的通信如图 5-24 所示。

![](img/453257_2_En_5_Fig24_HTML.jpg)

图 5-24

`move_distance.py` 与 `turtlesim` 的通信

这个节点很简单。我们可以将线速度、角速度和距离（全局距离）作为命令行参数传递给它。

在向海龟发布速度的同时，它会检查移动的距离。当到达目的地时，海龟或机器人会停止。你可以阅读代码中的注释来理解代码内部发生的事情。

```python
#!/usr/bin/env python

import rospy

from geometry_msgs.msg import Twist

from turtlesim.msg import Pose

import sys

robot_x = 0

def pose_callback(pose):

    global robot_x
```

```python
rospy.loginfo("Robot X = %f\n", pose.x)

robot_x = pose.x

def move_turtle(lin_vel, ang_vel, distance):
    global robot_x

    rospy.init_node('move_turtle', anonymous=True)

    pub = rospy.Publisher('/turtle1/cmd_vel', Twist, queue_size=10)

    rospy.Subscriber('/turtle1/pose', Pose, pose_callback)

    rate = rospy.Rate(10)  # 10hz

    vel = Twist()

    while not rospy.is_shutdown():
        vel.linear.x = lin_vel
        vel.linear.y = 0
        vel.linear.z = 0
        vel.angular.x = 0
        vel.angular.y = 0
        vel.angular.z = ang_vel

        #rospy.loginfo("Linear Vel = %f: Angular Vel = %f", lin_vel, ang_vel)

        #检查机器人距离是否大于命令距离
```