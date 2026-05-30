# 睡眠 30 秒

```python
time.sleep(30)

if __name__ == '__main__':

    try:

        main()

    except (KeyboardInterrupt, SystemExit) as err:

        print("\nbye!\n")

        sys.exit(0)
```

列出 14-5 `test_thingspeak.py` 脚本的完整代码

请注意，我们用于传递数据到 `upload_data()` 函数的字典。在这里，我们使用 `field1` 作为频道字段的键。实际上，我们必须使用 `field1`、`field2` 等作为字段键名，无论我们在频道中如何命名它们。虽然这可能有点奇怪，但您应该养成按顺序列出字典中字段的习惯。

**注意**

务必将 API 密钥替换到标记的位置。如果不这样做，将导致运行时错误。

现在，您已经输入了所有代码，让我们测试脚本并查看它是否工作。

## 测试脚本

要运行脚本，请输入以下命令。在用 `Ctrl+C` 中断主循环之前，让脚本运行几轮。列表 14-6 展示了在 `ThingSpeak` 类中未启用调试时应该看到的输出示例。

**注意**

如果您的网络断开或失去连接，您可能会看到重试尝试。

```
欢迎使用 ThingSpeak Raspberry Pi Pico 演示！

按 CTRL+C 停止。

连接到 Snapper1...

已连接！

生成随机数：3

连接到 ThingSpeak...已连接。

发送数据...完成。

数据上传完成。

生成随机数：7

连接到 ThingSpeak...已连接。

发送数据...完成。

数据上传完成。

生成随机数：14

连接到 ThingSpeak...已连接。

发送数据...完成。

数据上传完成。

生成随机数：9

连接到 ThingSpeak...已连接。

发送数据...完成。

...

生成随机数：13

连接到 ThingSpeak...已连接。

发送数据...完成。

再见！
```

列表 14-6 示例控制台输出（无调试）

如果连接非常慢，您可能会遇到每隔一次或每隔 N 次尝试时得到除 200 以外的错误代码的情况。如果是这种情况，您可以在 `loop()` 函数中增加超时以延迟进一步处理。这可能有助于一些非常慢的连接，但这并不是解决不良或间歇性连接的方法。

在您访问 ThingSpeak 之前，让草图运行大约三分钟。一旦草图运行了一段时间，导航到 ThingSpeak，登录，然后点击您的频道页面，然后点击 *私有视图* 选项卡。我们使用私有视图，因为频道默认是私有的。您应该看到与图 14-5 中所示类似的结果。

![图 14-5 示例频道数据（Python）](img/514495_1_En_14_Fig5_HTML.jpg)

如果您没有看到类似的数据，请返回并检查上一次项目中讨论的返回代码。您应该看到返回代码为 200（成功）。检查并纠正网络连接、语法或脚本中的逻辑错误，直到它成功运行几轮（所有样本存储返回代码 200）。

如果您看到类似的数据，恭喜！您现在知道如何使用两个不同的平台生成数据并将其保存到云端。

如果您开启调试，您将看到更多类似列表 14-7 中所示的数据。如果您在上传数据时遇到问题，您可能需要开启调试。请注意，它会打印出您的 API 密钥，因此在公共区域使用时请谨慎。

```
欢迎使用 ThingSpeak Raspberry Pi Pico 演示！

按 CTRL+C 停止。

连接到 Snapper1...

已连接！

DNS 解析 'api.ThingSpeak.com' 到 3.224.210.136

生成随机数：4

参数：{'field1': 4}

连接到 ThingSpeak...已连接。

POST 头：

POST /update HTTP/1.1

Host: api.ThingSpeak.com

Accept: */*

Content-Length: 44

Content-Type: application/json

{"field1": 4, "api_key": "XXXXXXXXXXXXXXXXXXXX"}

发送数据...完成。

响应中获取 646 字节。

头：

HTTP/1.1 200 OK

日期：Mon, 27 Dec 2021 21:24:17 GMT

Content-Type: text/plain; charset=utf-8

Content-Length: 2

连接：keep-alive

状态：200 OK

X-Frame-Options: SAMEORIGIN

Access-Control-Allow-Origin: *

Access-Control-Allow-Methods: GET, POST, PUT, OPTIONS, DELETE, PATCH

Access-Control-Allow-Headers: origin, content-type, X-Requested-With

Access-Control-Max-Age: 1800

ETag: W/"b17ef6d19c7a5b1ee83b907c595526dc"

Cache-Control: max-age=0, private, must-revalidate

X-Request-Id: 3a8821ed-352e-450c-a541-be36d57d25a6

X-Runtime: 0.033155

X-Powered-By: Phusion Passenger 4.0.57

服务器：nginx/1.9.3 + Phusion Passenger 4.0.57

数据上传完成。

再见！
```

列表 14-7 示例控制台输出（有调试）

提示

您在向您的频道上传数据时遇到的大部分问题都可以通过确保您有要更新的频道的正确写入密钥来解决。如果您有问题，请首先仔细检查密钥。

如果您遇到问题或想再次运行`test_thingspeak.py`脚本，您可以通过点击*频道设置*选项卡并滚动到页面底部然后点击*清除频道*按钮来删除您频道中的所有数据，如图 14-6 所示。一旦确认清除，您频道中的所有数据都将被删除。

![](img/514495_1_En_14_Fig6_HTML.jpg)

图 14-6

删除频道中的所有数据

现在，让我们将注意力转向如何修改我们的示例项目，重新配置它们以将数据上传到 ThingSpeak。

注意

ThingSpeak 免费账户的限制为四个频道。如果您计划实施许多项目，您可能需要删除一个或多个频道或升级到付费订阅。

## 示例项目：物联网环境监控器

本节包括之前章节中的一个项目，我们将更新该项目以将数据发送到 ThingSpeak 进行可视化。我们将使用第 12 章的环境监控器项目。如果您尚未实现此项目，您可能希望在尝试以下示例之前先实现它。

以下部分以高级别概述了详细信息，并且为了简洁起见，省略了原始项目的许多细节。相反，我们将看到创建频道的详细信息，如何准备和修改源文件，然后是执行项目的演示。让我们从硬件开始。

### 必需组件

本项目所需的硬件与第 12 章相同，但我们将不使用 Grove Shield 连接 Pi Pico。相反，我们将使用 Pico Omnibus，以便我们可以添加 RTC 和 Pico 无线套件。

遗憾的是，这意味着我们将没有 Grove 连接器来连接我们的 Grove 模块阵列。然而，有两种方法可以克服这一限制，即使用 Grove 电缆，并通过跳线将 Pico Omnibus 连接到 Pico Grove Shield。

对于 Grove 电缆选项，我们将使用两组不同的 Grove 电缆和一个面包板。为了将 Grove 模块直接连接到 Pico，我们使用 Grove – 4 针母头到 Grove 4 针转换电缆（[`www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-PAck.html`](http://www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-PAck.html)），如图 14-7 所示。

![](img/514495_1_En_14_Fig7_HTML.jpg)

图 14-7

带有母头的 Grove 分线电缆（由 seeedstudio.com 提供）

我们可能还需要使用名为 Grove – 4 针公头到 Grove 4 针转换电缆（[`www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html`](http://www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html)）的公版本，以便使用面包板将地线和电源线连接在一起，因为 Pico GPIO 头上的这些引脚非常少。图 14-8 显示了分线电缆的公版本。

![](img/514495_1_En_14_Fig8_HTML.jpg)

图 14-8

带有公头的 Grove 分线电缆（由 seeedstudio.com 提供）

对于跳线选项，我们将使用 M/F 跳线将 Pico Omnibus 上的 GPIO 头连接到 Grove Shield。概念是我们将“跳过”Grove Shield 所使用的所有引脚，从 Omnibus 跳到 Grove Shield。这将模仿使用连接到 Grove Shield 的 Pico（我们将保持 Pico 安装在 Pico Omnibus 上）。

由于使用 Grove 分线电缆可能会很麻烦，并且需要使用面包板将地线和电源线连接在一起，因此我们将跳过 Pico Omnibus 的 GPIO 头到 Grove Shield。虽然这将需要许多跳线，但这是最容易实现的选项。然而，如果您觉得 Grove 分线电缆选项更适合您，欢迎使用。

### 设置硬件

您应该获取并设置第 12 章中列出的所有模块。如果您决定使用 3D 打印的安装板或您已经完成了这项工作，您可以保留所有模块安装并连接到安装板上，并将其插入 Grove Shield。在开始连接到 Pico Omnibus 之前，您只需从 Grove Shield 上移除 Pico。图 14-9 显示了假设您在第 12 章中实现了项目时的硬件起点。

![](img/514495_1_En_14_Fig9_HTML.jpg)

图 14-9

第 12 章的硬件，已移除 Pico

将 Grove Shield 连接到 Pico Omnibus 最简单的方法是使用 40 M/F 跳线。连接它们非常简单。只需将每个跳线的公针连接到 Pico Omnibus，注意引脚编号，然后使用母针将其插入 Grove Shield 上相应的引脚。如果您想避免完成后的“鸟巢”般的线团，您可以选择购买已经连接在一起的 M/F 跳线。SparkFun 和 Adafruit 等多个供应商提供这些跳线，如果您购买一套包含 20 根连接在一起的跳线，这将使连接 Pico Omnibus 和 Grove Shield 更容易，也更整洁。

例如，SparkFun 有 Jumper Wires – Connected 6” (M/F, 20 pack)。由于它们是 20 根连接在一起的，因此我们需要 2 套来完成项目。每套的价格为 1.95 美元。图 14-10 显示了来自 SparkFun 的连接跳线。

![](img/514495_1_En_14_Fig10_HTML.jpg)

图 14-10

连接的 M/F 跳线（由 sparkfun.com 提供）

使用这些跳线的最佳方法是将其分成 10 根一组。首先将每组 10 根连接到 Pico Omnibus，然后连接到 Grove Shield。当您连接到 GPIO 头侧时，交错设置这些组，以最大限度地减少应力。务必将引脚完全推入，因为很容易有 1 个或多个引脚部分插入。

使用一组 10 根跳线还有一个好处。每组有 10 种颜色，因此您可以通过视觉检查颜色来确保引脚按顺序连接。这有助于减少检查每个 GPIO 头上每个引脚的需要——这是一个耗时且具有挑战性的任务！使用连接在一起的一组 10 根跳线将使连接更容易。

注意

务必仔细检查所有连接，以确保所有电线都连接到正确的引脚。在您验证所有连接之前，不要给 Pico 加电。

完成连接后，您应该看到类似于图 14-11 的布局。

![](img/514495_1_En_14_Fig11_HTML.jpg)

图 14-11

Grove Shield 连接到 Pico Omnibus

确保所有电缆都已连接的最佳方法是返回第 12 章，并将项目文件上传到您的 Pico，然后运行第 12 章的`main.py`脚本。图 14-12 显示了您至少应该在`project6`文件夹中拥有的文件。我们将在稍后的步骤中创建一个`project9`文件夹。您可以从您的 PC 上的 Thonny 运行`main.py`。

![](img/514495_1_En_14_Fig12_HTML.jpg)

图 14-12

Pico 上的环境监控文件

现在我们已经设置了硬件，让我们创建 ThingSpeak 通道。

### 创建 ThingSpeak 通道

本项目的数据包含数值数据和分类数据（以字符串的形式）。我们将捕获原始数据而不是标签（分类）。生成的数据包括温度、气压、粉尘浓度和空气质量。因此，我们需要一个通道，每个传感器一个字段，总共四个字段。

登录到您的 ThingSpeak 账户，点击*New Channel*。我们将命名通道为*IoT Environment Monitor*。使用图 14-13 中显示的信息填写表格，然后点击表格底部的*Save Channel*，或者按*Enter*，这将为您保存通道。请注意，您需要勾选字段 2 和 3 的复选框，以便它们可以接受输入。

![](img/514495_1_En_14_Fig13_HTML.jpg)

图 14-13

IoT 环境监控通道设置

回想一下，我们需要记住字段的顺序。在这里，我们定义了*Temperature*、*Pressure*、*Dust Concentration* 和 *Air Quality*，它们将在我们的代码中分别作为字段 1、字段 2、字段 3 和字段 4 进行引用。

现在我们已经创建了通道，转到*API Keys*选项卡，并记录 API 密钥。您将在下一步需要这些信息。图 14-14 显示了您将需要哪个密钥。

![](img/514495_1_En_14_Fig14_HTML.png)

图 14-14

天气 IoT 通道 API 密钥

### 准备项目文件

对于这个项目，在你的 Pico 上创建一个名为`project9`的新文件夹，并从第 12 章上传项目文件（`air_monitor.py`，`bmx280x.py`，`dust_sensor.py`，`mcp9808.py`和`ssd1306.py`）。有关一些文件源代码的详细信息，请参阅第 12 章。

这些文件中的大多数不需要修改。但是，我们需要在`air_monitor.py`文件中将所有`project6`的实例更改为`project9`，如下所示：

```