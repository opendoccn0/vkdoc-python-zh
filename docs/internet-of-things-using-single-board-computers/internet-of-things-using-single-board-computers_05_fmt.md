# 5. 通过树莓派实现物联网

## 引言

树莓派是一款优雅、低成本的单板计算机，主要用于快速原型设计和构建小型物联网应用 [1]。结合传感器和其他通信模块，它可以在智能环境中做出决策方面发挥重要作用。图 5-1 展示了不同的树莓派配置、通信模块和可用端口。

![图 5-1](img/521757_1_En_5_Fig1_HTML.png)

树莓派配置与通信模块及可用端口的同心圆图。

图 5-1 不同版本的树莓派配置与功能

单个树莓派 (`RPi`) 可以组合成一个集群，从而分配工作并加快计算速度。本章重点介绍如何使用树莓派创建基本的集群计算。

## 使用树莓派 Zero W 进行集群计算

### 消息传递接口 (MPI)

消息传递接口 (`MPI`) [2] 是一种用于并行编程的通信接口。它允许多台通过网络连接的机器并行运行应用程序。消息传递应用程序通常在许多处理器上执行相同的代码，然后这些处理器通过属于几个大类的库调用相互交互。

*   用于启动、管理和结束通信的调用
*   两个不同操作之间的通信请求（点对点）
*   一组进程之间的通信请求（集合）
*   创建自定义数据类型的方法

在本章中，
*   将创建一个简单的双节点树莓派 W 集群。
*   讨论使用 Python 进行 `MPI` 编程。
*   在两个集群中执行简单的 `MPI` 负载，并监控性能。

### 使用树莓派进行网络连接以运行简单 MPI 脚本

并行计算 [3] 需要集群计算机 [4] 之间的通信。这可以通过有线或无线以太网实现。对于集群通信 [5]，我们使用了 `Raspberry Pi Zero W` 的无线局域网。根据工作负载的不同，可能会传输大量数据，并在节点之间进行大量通信；在这种情况下，使用能提供更高吞吐量的专用有线连接可能更可取。例如，你可以使用千兆以太网交换机在树莓派之间建立有线连接。在这种情况下，应该使用合适的树莓派型号，例如新的 `4B` 型号，它配备了用于有线通信的千兆以太网接口。树莓派通信已在之前的章节中介绍过。

本章使用动态主机配置协议（`DHCP`）配置。

`SSH` 密钥生成通过以下命令完成。

```
ssh-keygen -t rsa
```

密钥共享通过异构主机使用公钥进行。

```
ssh-copy-id
```

必须将主机的公钥复制到所有客户端。在每个客户端上运行上述命令即可完成此操作。每个客户端的 `IP` 地址都在主机上给出，并且每个客户端的 `IP` 地址都会返回给主机。

通过运行以下脚本来安装 `MPI`。

```
sudo apt install mpich python3-mpi4py
```

以下命令测试配置。

```
mpiexec -n 1 hostname
```

在上述命令中，`hostname` 在每个节点上运行，并返回结果。`ifconfig` 命令用于查找两个树莓派的 `IP` 地址。

需要在两个树莓派上运行以下命令以完成测试。

```
mpiexec -n 2 --host   hostname
```

### 简单的 MPI 编程

本节介绍一个简单的 `MPI` 编程示例，具体来说，是一个使用 `MPI` 算法的简单 Blink 和 Hello World 程序。

在 C 语言中，`MPI_Init` 和 `MPI_Finalize` 分别用于初始化和关闭进程间通信。在这两者之间，执行并行算法任务以及使用 `MPI` 结构——例如 `size`（集群中的节点数）、`rank`（你在集群中的位置，可作为 ID）和 `node name`（节点名称）。

下面的代码片段展示了简单的 `MPI` 编程。

```c
//C 代码
#include 
#include 
int main(int argc, char *argv[])
{
int siz, r, length;
char name[MPI_MAX_PROCESSOR_NAME];
#if defined(MPI_VERSION) && (MPI_VERSION>=2)
int provided;
MPI_Init_thread(&argc, &argv, MPI_THREAD_MULTIPLE, & provided);
#else
MPI_Init(&argc, &argv);
#endif
MPI_Comm_size(MPI_COMM_WORLD, &siz);
MPI_Comm_rank(MPI_COMM_WORLD, &r);
MPI_Get_processor_name(name, & length);
printf("Hello, World! I am process %d of %d on %s.\n", r, siz, name);
MPI_Finalize();
return 0;
}
```

代码清单 5-1 简单的 `MPI` C 程序

展示 `MPI` 程序的代码片段。

```python
# Python 脚本
from mpi4py import MPI
import sys
siz = MPI.COMM_WORLD.Get_size()
r = MPI.COMM_WORLD.Get_rank()
name = MPI.Get_processor_name()
sys.stdout.write("IoT, I am process %d of %d on %s.\n" %(r,siz,name))
```

```bash
$ mpiexec -n 2 --host 191.168.1.110,191.168.1.111 python3 mpiiot.py
IoT, I am process 0 of 2 on proto0.
IoT, I am process 1 of 2 on proto1.
```

代码清单 5-2 简单的 `MPI` Python 程序

## 集群计算中的通信类型

每条通信都带有标签 [6]，这些标签为接收方提供了一种识别消息的方式，以便其决定如何操作。客户端之间的两种通信类型是*阻塞式*和*非阻塞式*。其区别取决于你希望它们如何工作。大多数情况下，集群中系统之间使用的通信类型是阻塞式。这些函数会阻塞调用者，直到接收方没有发回并行发送的数据。因此，发送方程序在等待其继续运行所需的结果时，不会继续执行。

通用的 Python 对象可以通过 `send()`、`recv()` 和 `sendrecv()` 方法相互通信。另一方面，像 `Send()` 和 `Recv()` 这样的方法用于发送和接收大型数据数组，例如 `NumPy` 数组。某些类型的计算可能需要更快地完成，这可以通过确保系统之间无需等待响应即可通信来实现。这意味着它们可以在不等待回复的情况下发送和共享数据进行计算。

`MPI` 也提供了不阻塞此类通信的函数。一个调用-接收函数启动该操作，一个控制函数让你能够确定此类请求是否已完成。用于获取调用的函数是 `Isend()` 和 `Irecv()`。这些函数返回一个 `Request` 对象，这是一种标识所请求操作的独特方式。一旦此操作被发送，你可以使用 `Request` 类中的控制函数，如 `Test()`、`Wait()` 和 `Cancel()`，来查看其执行效果。

### 持久通信

非阻塞通信请求会重复运行，因为它们位于循环中。在这些情况下，使用持久通信可以提高代码的性能。`Send_init()` 和 `Recv_init()` 是 `mpi4py` 模块中负责此任务的函数。它们是 `Comm` 类的一部分，当它们返回一个请求对象时，会创建一个持久请求。

## 广播

在广播中，主节点将数据通信给所有其他连接的节点。图 5-2 展示了相同的数据副本被通信到集群中所有节点的情况。

![图 5-2](img/521757_1_En_5_Fig2_HTML.png)

一个数据从处理器 A 到 C 通信到集群 A 和 B 中所有节点的模型。

图 5-2 在集群中广播数据

代码清单 5-3 是用于广播的代码。

```python
from mpi4py import MPI
com = MPI.COMM_WORLD
r = comm.Get_rank()
if r == 0;
info={'key1': [1, 2, 1+2j],
'key2':('111','aaa')}
else:
info = None
info = com.bcast(data, root=0)
print('from'+str(r))
print(info)
```

代码清单 5-3 `Broadcasting.py`

必须将此代码复制到网络中的所有集群成员，以广播数据。

## 散播

散播是主节点分解数据结构（如列表）并将每个部分作为单独消息发送给集群中不同系统的一种方式。图 5-3 展示了集群之间的数据散播。

![图 5-3](img/521757_1_En_5_Fig3_HTML.png)

一个数据在集群 A 和 B 之间从处理器 A 到 C 进行散播的模型。

图 5-3 向集群散播数据

必须将代码清单 5-4 中的代码复制到网络中的所有集群成员。

```
from mpi4py import MPI
com = MPI.COMM_WORLD
siz = comm.Get_size()
r = comm.Get_rank()
if r == 0;
info = [(i+1)**2 for i in range(siz)]
else:
info = None
info = com.scatter(info, root=0)
assert info == (r+1)**2
代码清单 5-4
Scatter.py
```

### 收集

收集几乎与散播完全相反。在此情况下，主节点被初始化，并从所有其他集群节点接收数据。图 5-4 展示了集群中的收集机制。

![](img/521757_1_En_5_Fig4_HTML.png)

一个集群 A 和 B 中从处理器 A 到 C 的收集机制模型。

图 5-4

集群中的收集概念

代码清单 5-5 收集了所有集群成员。

```
from mpi4py import MPI
com = MPI.COMM_WORLD
siz = comm.Get_size()
r = comm.Get_rank()
info = (r+1)**2
info = com.gather(info, root=0)
if r == 0;
for i in range(siz);
assert info[i] == (i+1)**2
else:
assert info is None
代码清单 5-5
Gather.py
```

## 基于 Flask 服务器的简易 Web 服务家庭自动化

由于不需要任何特定的工具或库，Flask 被称为*微框架* [7]。它没有数据库抽象层、表单验证以及第三方库通常提供的其他组件。不过，Flask 提供了扩展，可以像内置功能一样扩展应用程序的功能。

本章使用树莓派作为本地 Web 服务器，通过一个简单的网页来操作其三个被编程为输出（作为执行器）的 GPIO 引脚，并监控两个被编程为输入（作为传感器）的 GPIO 引脚。

下图展示了基于简单本地网络的 GPIO 激活与自动化。

![](img/521757_1_En_5_Fig5_HTML.png)

一个本地网络的流程图，包含一个网页、输出到执行器的 GPIO 以及从传感器输入的 GPIO。

图 5-5

使用本地网络进行自动化

接下来安装 Flask。

```
apt-get install python3-flask
```

创建一个包含以下内容的文件夹树。

```
/rpiWbserver
/stat
/templ
```

运行清单 5-6 中所示的 Python 脚本，以检查 Flask Web 服务器中的按钮按下情况。

```
// 模板代码

{{ title }}

{{ title }}
按钮按下:  {{ button }}

清单 5-7
简单的 Flask HTML 程序
```

```
import RPi.GPIO as GPIO
from flask import Flask, render_template
app = Flask(__name__)
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
but = 20
but = GPIO.LOW
GPIO.setup(but, GPIO.IN)
@app.route("/")
def index():
# 读取传感器状态
but = GPIO.input(but)
templateData = {
'title' : 'GPIO 状态',
'button'  : but,
}
return render_template('index.html', **templateData)
if __name__ == "__main__":
app.run(host='0.0.0.0', port=80, debug=True)
清单 5-6
简单的 Flask Python 程序
```

图 5-6 显示了代码的输出。

![](img/521757_1_En_5_Fig6_HTML.jpg)

树莓派中代码输出的 GPIO 状态截图，中央窗格显示文本“按钮按下: true”。

图 5-6

浏览器中的输出