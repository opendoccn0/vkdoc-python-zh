# include "std_msgs/Int64.h"

`std_msgs` 功能包中消息类型的完整列表请参见 [`http://wiki.ros.org/std_msgs`](http://wiki.ros.org/std_msgs)。

在 Python 中，我们必须导入模块来创建 ROS 节点。我们需要导入的 ROS 模块是：

```python
import rospy
```

`rospy` 包含了所有重要的 ROS 函数。要导入消息类型，我们必须像在 C++ 中那样导入特定的模块。

以下是在 Python 中导入字符串消息类型的示例：

```python
from std_msgs.msg import String
```

我们必须使用 `package_name.msg` 并导入所需的消息类型。

## 初始化 ROS 节点

在启动任何 ROS 节点之前，第一个调用的函数是初始化节点。这是任何 ROS 节点中的强制步骤。

在 C++ 中，我们使用以下代码行进行初始化：

```cpp
int main(int argc, char **argv)
{
    ros::init(argc, argv, "name_of_node")
    .....................
}
```

在 `int main()` 函数之后，我们必须包含 `ros::init()`，它会初始化 ROS 节点。我们可以将 `argc, argv` 命令行参数传递给 `init()` 函数以及节点名称。这是 ROS 节点名称，我们可以通过 `rosnode list` 检索其列表。

在 Python 中，我们使用以下代码行：

```python
rospy.init_node('name_of_node', anonymous=True);
```

第一个参数是节点名称，第二个参数是 `anonymous=True`，这意味着该节点可以在多个实例上运行。

## 在 ROS 节点中打印消息

ROS 提供了用于记录消息的 API。这些消息是可读的字符串，用于传达节点的状态。

在 C++ 中，以下函数用于记录节点的消息：

```cpp
ROS_INFO(string_msg,args): 记录节点信息
ROS_WARN(string_msg,args): 记录节点警告
ROS_DEBUG(string_msg ,args): 记录调试消息
ROS_ERROR(string_msg ,args): 记录错误消息
ROS_FATAL(string_msg ,args): 记录致命消息

例如：ROS_DEBUG("Hello %s","World");
```

在 Python 中，有不同的函数用于日志记录操作：

```python
rospy.logdebug(msg, *args)
rospy.logerr(msg, *args)
rospy.logfatal(msg, *args)
rospy.loginfo(msg, *args)
rospy.logwarn(msg, *args)
```

## 创建节点句柄

初始化节点后，我们需要创建一个 `NodeHandle` 实例，该实例用于启动 ROS 节点以及其他操作，例如发布/订阅话题。我们将使用 `ros::NodeHandle` 实例来创建这些操作。

在 C++ 中，创建 `ros::NodeHandle` 实例的方法如下：

```cpp
ros::NodeHandle nh;
```

节点中的其余操作都使用 `nh` 实例。在 Python 中，我们不需要创建句柄；`rospy` 模块会在内部处理它。

## 创建 ROS 消息定义

在发布话题之前，我们必须创建 ROS 消息定义。消息定义通过以下方法创建。

在 C++ 中，我们可以使用以下代码行创建 ROS 消息的实例；例如，这是创建 `std_msgs/String` 实例的方法：

```cpp
std_msgs::String msg;
```

创建 ROS 消息实例后，我们可以使用以下代码行添加数据：

```cpp
msg.data = "String data"
```

在 Python 中，我们使用以下代码行向字符串消息添加数据：

```python
msg = String()
msg.data = "string data"
```

## 在 ROS 节点中发布话题

本节展示如何在 ROS 节点中发布话题。

在 C++ 中，我们使用以下语法：

```cpp
ros::Publisher publisher_object = node_handle.advertise("topic_name",1000)
```

创建 `publisher` 对象后，`publish()` 命令通过话题发送 ROS 消息：

```cpp
publisher_object.publish(message)

示例：
ros::Publisher chatter_pub = nh.advertise("chatter", 1000);
chatter_pub.publish(msg);
```

在此示例中，`chatter_pub` 是 ROS `publisher` 实例，它将发布一个话题，消息类型为 `std_msgs/String`，话题名称为 `chatter`。队列大小为 1000。

在 Python 中，发布语法如下：

```python
语法：
publisher_instance = rospy.Publisher('topic_name', message_type, queue_size)

示例：
pub = rospy.Publisher('chatter', String, queue_size=10)
pub.publish(hello_str)
```

此示例发布一个名为 `chatter` 的话题，消息类型为 `std_msgs/String`，队列大小为 10。

## 在 ROS 节点中订阅话题

发布话题时，我们必须创建消息类型并通过话题发送。订阅话题时，消息是从话题接收的。

在 C++ 中，订阅话题的语法如下：

```cpp
ros::Subscriber subscriber_obj = nodehandle.subscribe("topic_name", 1000, callback function)
```

订阅话题时，我们不需要指定话题消息类型，但需要指定话题名称和回调函数。回调函数是一个用户定义的函数，当通过话题接收到 ROS 消息时执行。在回调函数内部，我们可以操作 ROS 消息——打印它或根据消息数据做出决策。（回调函数将在下一节讨论。）

以下是订阅 `"chatter"` 话题并指定 `"chatterCallback"` 回调函数的示例：

```cpp
ros::Subscriber sub = n.subscribe("chatter", 1000, chatterCallback);
```

以下展示了如何在 Python 中订阅话题：

```python
rospy.Subscriber("topic_name",message_type,callback funtion name")
```

以下展示了如何订阅 `"chatter"` 话题，消息类型为字符串，并指定一个 `callback` 函数。在 Python 中，我们必须在 `Subscriber()` 函数中指定消息类型。

```python
rospy.Subscriber("chatter", String, callback)
```

## 在 ROS 节点中编写回调函数

当我们订阅一个 ROS 话题并且该话题有消息到达时，回调函数会被触发。你可能已经在订阅函数中看到了回调函数的提及。以下是 C++ 中回调函数的语法和示例：

```cpp
void callback_name(const ros_message_const_pointer &pointer)
{
    // 访问数据
    pointer->data
}
```

以下展示了如何处理 ROS 字符串消息并打印数据：

```cpp
void chatterCallback(const std_msgs::String::ConstPtr& msg)
{
    ROS_INFO("I heard: [%s]", msg->data.c_str());
}
```

以下展示了如何在 Python 中编写回调函数。它非常类似于一个 Python 函数，该函数有一个参数用于保存消息数据。

```python
def callback(data):
    rospy.loginfo(rospy.get_caller_id() + "I heard %s", data.data)
```

## ROS 节点中的 ROS 旋转函数

在启动订阅或发布之后，我们可能需要调用一个函数来处理订阅和发布的请求。在 C++ 节点中，发布话题后应调用 `ros::spinOnce()` 函数；如果只订阅话题，则应调用 `ros::spin()` 函数。如果两者都做，请使用 `spinOnce()` 函数。

在 Python 中，没有 `spin()` 函数，但可以在发布后使用 `rospy.sleep()` 函数，或者如果只有话题订阅，则使用 `rospy.spin()` 函数。

## ROS 节点中的 ROS 休眠函数

如果我们想在节点内部的循环中保持恒定速率，可以使用 `ros::Rate`。我们可以创建一个 `ros::Rate` 实例并指定所需的速率。创建实例后，我们必须调用其内部的 `sleep()` 函数以使速率生效。

以下是在 C++ 中实现 10Hz 的示例：

```
ros::Rate r(10); // 10 赫兹
r.sleep();
```

以下是在 Python 中的实现方法：

```
rate = rospy.Rate(10) # 10 赫兹
rate.sleep()
```

## 设置和获取 ROS 参数

在 C++ 中，我们使用以下代码行在代码中访问参数。基本上，我们需要声明一个变量，并使用 `node_handle` 中的 `getParam()` 函数来访问所需的参数。

```
std::string global_name;
if (nh.getParam("/global_name", global_name))
{
    ...
}
```

以下展示了如何设置 ROS 参数。名称和值应在 `setParam()` 函数中指定。

```
nh.setParam("/global_param", 5);
```

在 Python 中，我们可以使用以下代码行完成相同的操作：

```
global_name = rospy.get_param("/global_name")
rospy.set_param('~private_int', '2')
```

## 使用 ROS 的 Hello World 示例

在本节中，你将创建一个名为 `hello_world` 的基本包，以及一个发布者节点和一个订阅者节点，用于发送“Hello World”字符串消息。你还将学习如何用 C++ 和 Python 编写节点。

### 创建 `hello_world` 功能包

在 ROS 中，程序是以功能包的形式组织的。因此，在编写任何程序之前，我们必须先创建一个 ROS 功能包。

要创建一个 ROS 功能包，我们需要为其命名，然后指定依赖的功能包，这些依赖包有助于编译功能包内的程序。例如，如果你的功能包包含 C++ 程序，你需要添加 `roscpp` 作为依赖；如果是 Python 程序，则需要添加 `rospy` 作为依赖。

在创建功能包之前，首先切换到 `src` 文件夹：

```
$ catkin_ws/src
$ catkin_create_pkg hello_world roscpp rospy std_msgs
```

图 5-7 展示了执行此命令后的输出。

![](img/453257_2_En_5_Fig7_HTML.jpg)

图 5-7 `catkin_create_pkg` 的输出

现在我们可以探索创建的不同文件。第一个重要的文件是 `package.xml`。如前所述，该文件包含有关功能包及其依赖项的信息。

`package.xml` 文件的定义如图 5-8 所示。实际上，当我们创建功能包时，它也会包含一些注释代码。此处已移除所有注释，使其更清晰。

![](img/453257_2_En_5_Fig8_HTML.jpg)

图 5-8 `package.xml` 定义

你可以编辑此文件，向功能包添加依赖项、功能包信息和其他信息。你可以在 [`http://wiki.ros.org/catkin/package.xml`](http://wiki.ros.org/catkin/package.xml) 了解更多关于 `package.xml` 的信息。

图 5-9 展示了 `CMakeLists.txt` 文件的内容。

![](img/453257_2_En_5_Fig9_HTML.jpg)

图 5-9 `CMakeLists.txt` 定义

在此文件中，构建功能包所需的最低 CMake 版本和项目名称位于文件顶部。

`find_package()` 用于查找此功能包的必要依赖项。如果这些依赖包不可用，我们将无法构建此功能包。`catkin_package()` 是一个由 catkin 提供的 CMake 宏，用于向构建系统指定 catkin 特定的信息。

你可以在 [`http://wiki.ros.org/catkin/CMakeLists.txt`](http://wiki.ros.org/catkin/CMakeLists.txt) 了解更多关于 `CMakeLists.txt` 的信息。

创建 ROS 功能包的一个很好的参考位于 [`http://wiki.ros.org/ROS/Tutorials/catkin/CreatingPackage`](http://wiki.ros.org/ROS/Tutorials/catkin/CreatingPackage)。

### 创建 ROS C++ 节点

创建功能包后，下一步是创建 ROS 节点。C++ 代码保存在 `src` 文件夹中。

以下是第一个 ROS 节点。它是一个用于发布“Hello World”字符串消息的 C++ 节点。你可以将其保存为 `src/talker.cpp`。

```
#include "ros/ros.h"
#include "std_msgs/String.h"
#include <sstream>

int main(int argc, char **argv)
{
    ros::init(argc, argv, "talker");
    ros::NodeHandle n;
    ros::Publisher chatter_pub = n.advertise<std_msgs::String>("chatter", 1000);
    ros::Rate loop_rate(10);
    int count = 0;
    while (ros::ok())
    {
        std_msgs::String msg;
        std::stringstream ss;
        ss << "hello world" << count;
        msg.data = ss.str();
        ROS_INFO("%s", msg.data.c_str());
        chatter_pub.publish(msg);
        ros::spinOnce();
        loop_rate.sleep();
        ++count;
    }
    return 0;
}
```

代码不言自明。基本上，它创建了一个新的字符串消息实例和一个发布者实例。创建两者后，它将数据连同计数一起添加到字符串消息中。添加数据后，它发布话题 `"/chatter"`。你还可以在此处看到 `ros::spinOnce()` 函数的用法。代码会一直执行，直到你按下 Ctrl+C。

接下来，你将看到 `listener.cpp`，它订阅了由 `talker.cpp` 发布的话题。从话题获取数据后，它会打印该消息。

```
#include "ros/ros.h"
#include "std_msgs/String.h"

void chatterCallback(const std_msgs::String::ConstPtr& msg)
{
    ROS_INFO("I heard: [%s]", msg->data.c_str());
}

int main(int argc, char **argv)
{
    ros::init(argc, argv, "listener");
    ros::NodeHandle n;
    ros::Subscriber sub = n.subscribe("chatter", 1000, chatterCallback);
    ros::spin();
    return 0;
}
```

在`listener.cpp`中，订阅了`"chatter"`话题，并为该话题注册了一个回调函数，即`chatterCallback`。该回调在代码开头定义。每当有消息到达`"chatter"`话题时，就会执行此回调。在回调内部，会打印消息中的数据。

`ros::spin()`执行订阅回调，并帮助节点保持等待状态，因此除非你按下 Ctrl+C，否则它不会退出。

### 编辑 CMakeLists.txt 文件

将两个文件保存到`hello_world/src`文件夹后，需要编译节点以创建可执行文件。为此，我们必须编辑`CMakeLists.txt`文件，这并不复杂。我们需要向`CMakeLists.txt`添加四行代码。图 5-10 显示了需要插入的额外代码行。

![](img/453257_2_En_5_Fig10_HTML.jpg)

图 5-10

在 CMakeLists.txt 中添加构建指令

你可以看到我们正在向`CMakeLists.txt`添加`add_executable()`和`target_link_libraries()`。`add_executable()`从源代码创建可执行文件。第一个参数是可执行文件名，该名称与库链接。如果这两个过程成功，我们将获得可执行的节点。

### 构建 C++节点

保存`CMakeLists.txt`后，我们可以构建源代码。构建节点的命令是`catkin_make`。只需切换到工作空间文件夹并执行`catkin_make`命令。

要切换到`catkin_ws`文件夹，假设工作空间位于`home`文件夹中：

```
$ cd ~/catkin_ws

执行 catkin_make 命令来构建节点

$ catkin_make
```

如果一切正确，你会收到一条消息，表明构建成功（见图 5-11）。

![](img/453257_2_En_5_Fig11_HTML.jpg)

图 5-11

在终端中构建消息

因此，我们已经成功构建了节点。接下来呢？我们可以执行这些节点，对吧？这将在下一节中介绍。

### 执行 C++节点

构建节点后，可执行文件会生成在`catkin_ws/devel/lib/hello_world/`文件夹内（见图 5-12）。

![](img/453257_2_En_5_Fig12_HTML.jpg)

图 5-12

生成的可执行文件

创建可执行文件后，我们可以在 Linux 终端上运行它。

打开三个终端，并逐一执行每个命令：

```
启动 roscore

$ roscore
```

以下命令启动 talker 节点。我们可以使用`rosrun`命令来启动节点。

```
$ rosrun hello_world talker
```

该节点在终端上打印消息。使用以下命令检查系统中的 ROS 话题列表：

```
$ rostopic list
```

你会看到以下话题：

```
/chatter

/rosout

/rosout_agg
```

`/chatter`是由`talker`节点发布的话题。`/rosout`话题用于日志记录目的。当我们执行`roscore`命令时，它开始发布。

listener 节点可以在另一个终端中启动：

```
$ rosrun hello_world listener
```

图 5-13 显示了来自`/chatter`话题的消息数据。

![](img/453257_2_En_5_Fig13_HTML.jpg)

图 5-13

talker 和 listener C++ 节点的输出

你可以通过按 Ctrl+C 组合键关闭每个终端。

接下来，我们将介绍 Python 版本的 talker 和 listener 节点。

### 创建 Python 节点

我们可以在包内创建一个名为 `script` 的文件夹，并将 Python 脚本保存在该文件夹中（例如 `scripts/talker.py`）。我们将要讨论的第一个程序是 `talker.py`。

```python
import rospy

from std_msgs.msg import String

def talker():

    rospy.init_node('talker', anonymous=True)

    pub = rospy.Publisher('chatter', String, queue_size=10)

    rate = rospy.Rate(10) # 10hz

    while not rospy.is_shutdown():

        hello_str = "hello world %s" % rospy.get_time()

        rospy.loginfo(hello_str)

        pub.publish(hello_str)

        rate.sleep()

if __name__ == '__main__':

    try:

        talker()

    except rospy.ROSInterruptException:

        pass
```

在 `talker.py` 代码的开头，我们可以看到导入了 `rospy` 模块和 ROS 消息模块。在 `talker()` 函数中，我们可以看到 ROS 节点的初始化以及一个新的 ROS 发布者的创建。初始化节点后，我们使用一个 `while` 循环向 `/chatter` 话题发布一个名为“Hello World”的字符串消息。该节点的工作方式与我们之前讨论过的 `talker.cpp` 相同。

订阅节点名为 `listener.py`，应保存在 `scripts/listener.py` 中：

```python
import rospy

from std_msgs.msg import String

def callback(data):

    rospy.loginfo(rospy.get_caller_id() + "I heard %s", data.data)

def listener():
```