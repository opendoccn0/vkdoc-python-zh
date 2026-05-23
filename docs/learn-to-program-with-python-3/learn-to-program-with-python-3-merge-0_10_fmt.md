# 10. 互联网数据

在前两章中，我们讨论了获取和操作字符串的不同方法。这使得本章成为我们关于字符串的第三章。之前，我谈到了程序如何通过调用 `input` 从用户那里获取文本输入。在上一章中，我展示了程序如何从文件获取数据以及将数据保存到文件。但程序还有另一个获取文本数据的地方：互联网！

本章讨论以下主题：

*   请求/响应模型
*   获取股票价格
*   伪装成浏览器
*   API
*   带值的请求
*   API 密钥
*   使用 API 获取股票价格信息的示例程序
*   获取天气信息的示例程序
*   URL 编码

## 请求/响应模型

当你使用浏览器访问网站时，输入一个 URL（代表*统一资源定位符*），按下回车键，很快你就会看到一个格式精美的网页。我将解释当你以这种方式使用浏览器时幕后发生的事情（见图 10-1）。

![images/371269_2_En_10_Fig1_HTML.jpg](img/371269_2_En_10_Fig1_HTML.jpg)

图 10-1 客户端计算机向服务器发出请求

当你在任何设备（计算机、平板电脑、手机等）上使用任何浏览器访问网站时，你正在使用的系统称为*客户端*，而托管该网站的计算机称为*服务器*。输入 URL 后，当你按下回车键时，客户端上的浏览器会发出一个称为*请求*的查询，该查询通过互联网发送。假设 URL 格式正确，该请求将被发送到 URL 中指定网站的相应服务器。然后，客户端上运行的浏览器等待服务器对该查询的答复。

收到请求后，服务器会执行回答该请求所需的任何操作。对于显示网页的典型请求，它会准备并格式化其答案。该答案称为*响应*（见图 10-2）。

![images/371269_2_En_10_Fig2_HTML.jpg](img/371269_2_En_10_Fig2_HTML.jpg)

图 10-2 服务器向客户端计算机发送回响应

响应由文本组成，这些文本以称为 HTML（*超文本标记语言*）的语言格式化。此外，响应还可以包含其他数据，例如图片、声音、视频等。在本讨论中，我们将只关注响应的 HTML 部分。当响应准备好后，它会从服务器发送回客户端的浏览器。

浏览器读取返回的 HTML，格式化生成的页面，并在浏览器窗口中显示该页面。

这个序列通常被称为*请求/响应模型*。这里需要理解的关键点是，浏览器向服务器发送一个字符串（请求 URL），然后从服务器接收一个字符串（响应 HTML）。

如果你思考一下浏览器在做什么，这些步骤与我们进行函数调用的方式非常相似。主要区别在于，浏览器发出请求的动作不是调用自身程序中的函数，也不是调用其语言中的内置函数，而是类似于进行函数调用，但跨越了互联网。类似于你在 Python 中调用函数时调用者会等待直到函数完成的情况，浏览器会等待直到服务器返回响应。

### 注意

在本章中，我们将讨论许多互联网网站。在撰写本文时（2018 年夏季），所有示例和相关示例代码都能完美运行。但如果提供这些示例的公司更改了其网站上的运作方式，其中一些示例将来可能会失效。需要学习的是通用的基本概念。

## 获取股票价格

假设你想查找某家公司当前的股票价格。首先，你必须知道股票代码。（如果你不知道一家公司的股票代码，可以通过使用搜索引擎并输入“股票代码 xxx”来找到它，其中 xxx 是公司名称。）假设你想查找苹果公司的股票价格，其股票代码是 AAPL。有许多网站可以让你获取股票价格。其中一个非常有用的网站是纳斯达克证券交易所的网站。你可以使用任何浏览器输入以下 URL 来获取苹果股票的当前价格：

[`https://www.nasdaq.com/symbol/aapl`](https://www.nasdaq.com/symbol/aapl)

当你按下回车键时，浏览器会发送请求。纳斯达克服务器接收请求并查找苹果股票的当前信息。然后，它构建适当的 HTML 代码发送回浏览器。浏览器将所有返回的 HTML 作为单个字符串接收，格式化信息，并在屏幕上显示页面。你会在页面顶部附近看到苹果股票的当前价格。你还会看到股票价格的变化和变化百分比、一些关键股票数据（例如最佳买入/卖出价、一年目标价、今日最高价等），以及一个历史价格交互式图表，甚至还有一些关于苹果的最新新闻。

构成任何网页的底层 HTML 代码都可以在浏览器中查看。在 Google Chrome 中，你可以通过右键单击任何网页，然后从上下文菜单中选择“查看源代码”来查看。在 Safari 中，你可以通过单击“开发”➤“显示页面源代码”来查看。

在页面源代码中，你可以看到此请求返回了大量文本——超过一千行文本。其中某处就是苹果股票的价格。

让我们记住我们刚刚做了什么，并将其与 Python 的世界联系起来。

## 伪装成浏览器

在 Python 中，我们可以编写一个程序，使其有效地伪装成浏览器。也就是说，我们可以编写一个 Python 程序来发起相同的请求，而不是由浏览器向纳斯达克（或其他类似网站）发送请求获取信息。响应——所有 HTML 文本——将返回给我们的程序，我们可以将所有文本保存到一个变量中。但与浏览器渲染整个页面不同，我们只需查找我们想要的具体信息：股票价格。

Python 有一个名为 `urllib` 的模块和一个名为 `request` 的子模块，它们提供了程序通过互联网发起请求所需的代码。与我们讨论过的其他包一样，你可以通过以下代码行将该包引入你的程序：

```
import urllib.request
```

完成此操作后，可以使用以下两行代码通过互联网发起请求：

```
connection = urllib.request.urlopen()
responseString = connection.read().decode()
```

首先，我们调用 `urllib.request.urlopen`，指定要连接的 URL。此调用返回的值类似于我们在第 9 章处理文件 I/O 时使用的文件句柄。在互联网上，此调用返回一个你可以视为连接的对象。假设调用成功，返回的连接值随后用于调用 `read` 函数，以从给定的 URL 获取数据。然而，我们还需要多一步操作。从网站读取的数据通常是*编码*的（我将在本章后面详细解释）。我们必须*解码*数据，将其转换为可以在 Python 程序中使用的字符串。生成的字符串存储到一个变量中。

例如，要获取苹果公司的股票报价信息，我们可以使用以下代码：

```
nasdaqAppleURL = 'https://www.nasdaq.com/symbol/aapl'
connection = urllib.request.urlopen(nasdaqAppleURL)
responseString = connection.read().decode()
```

当这些代码运行时，变量 `responseString` 被设置为浏览器在请求该页面时获得的完全相同的底层 HTML 信息。我们知道股票价格包含在返回的文本中的某个位置，因为当浏览器发起请求并得到响应时，我们会在屏幕上看到股票价格。如果我们花大量时间分析返回的 HTML，我们可以找到实际价格字符串前面的标识标签。在这种情况下，股票价格之前有一个 HTML 标签 `<div id="qwidget_lastsale" class="qwidget-dollar">`。知道 HTML 中存在这个标签后，我们可以编写一些代码，深入到长 HTML 字符串中，使用切片提取构成价格的字符。

这种技术被称为*屏幕抓取*。也就是说，我们获取原本用于在计算机屏幕上绘制数据的信息，并通读它以找到我们想要的一个或多个特定信息片段。

这种方法确实有效，但也可能失败。问题在于，查找特定信息片段的代码基于对页面当前屏幕布局的了解。拥有基础 URL 的公司（例如本例中的纳斯达克）可能随时决定更改页面的布局方式。此外，我们之所以能找到该信息，是因为我们注意到页面 HTML 中内置了特定的标签。响应请求的公司也可能随时更改内部标签——例如，改为 `<div id="qwidget_lastprice" class="qwidget-dollar">`。在这两种情况下，程序都会崩溃，因为页面的格式不再符合程序的预期。

归根结底，尽管这种技术（暂时）有效，但它*不是*一种将互联网信息获取到程序中的好方法。让我们来看一种更好的方法。

## API

希望共享数据的公司会发布一套更高效检索此类数据的指南，供计算机程序员使用。这些指南被称为 API。

### 定义

API（*应用程序编程接口*的缩写）是一组 URL 和参数，旨在供程序通过互联网调用。

其理念是，使用 API，程序员可以请求并仅获取他们想要的信息，并在程序中使用，而不是接收一整个用于显示的 HTML 页面。例如，一家名为 Alpha Vantage 的公司提供了一套 API，用于检索股票、实物和加密货币、股票指标以及行业表现的数据。其完整文档可在 [`www.alphavantage.co/documentation/`](http://www.alphavantage.co/documentation/) 找到。

要获取股票报价，有一个单一的 URL，你可以指定多个不同的参数。基础 URL 是 [`www.alphavantage.com/query`](http://www.alphavantage.com/query)。但为了发起一个有用的请求，你还必须指定一些额外的值。

## 带参数的请求

如果我们把请求/响应模型看作函数调用，那么如果我们能像调用 Python 函数时传递值一样，在请求中传递数据，这个模型会更加完整。事实证明，你完全可以做到这一点。然而，通过 URL 传递数据的语法与我们在 Python 中的做法不同。这种差异的原因是，互联网上的请求与编程语言无关。当通过 URL 传递数据时，必须有一种非常通用的语法。该语法如下所示：

```
http://?=&= 等等。
```

在基础 URL 的末尾，你添加一个问号以表示后面还有更多信息。在问号之后，你可以构建任意数量的 `参数名=值` 形式的序列（无空格）。每个分组通常被称为一个*名称/值对*。在第一个名称/值对之后，额外的 `参数名=值` 对必须用与号字符（`&`）分隔。这种语法与我们在 Python 中调用函数的方式不同，在 Python 中我们只是将参数作为变量或值传递。对于 URL 请求，你必须提供网站期望的每个参数的确切名称。这些参数的名称通常在 API 文档中给出。每个要传递的值必须是字符串，但不需要引号，因为整个 URL 被指定为一个长字符串。URL 中一些名称/值对的示例如下：

```
?firstname=Joe&lastname=Schmoe&age=36
```

这些名称/值对表示：对于 `firstname` 参数，使用值 `Joe`；对于 `lastname` 参数，使用值 `Schmoe`；对于 `age` 参数，使用值 36。

现在我们几乎准备好构建完整的 URL，以使用 Alpha Vantage API 获取股票报价。根据其文档，要获取股票报价，我们需要指定三条信息。前两条非常简单。

第一条信息告诉网站要执行什么“功能”。在这种情况下，我们想要一个股票报价（还有许多其他选项）。为了指明这一点，我们需要在 URL 中添加：

```
?function=BATCH_STOCK_QUOTES
```

接下来，我们需要指定要获取报价的股票代码。为此，我们像这样添加苹果公司的股票代码：

```
&symbols=AAPL
```

最后一条信息是一个称为 API 密钥的标识符。

## API 密钥

通过 API 提供数据的公司（及政府机构）通常会向使用其丰富 API 的程序员免费提供数据。但为了防止过度使用和/或潜在的恶意意图，组织通常要求你从他们那里获取一个识别密钥。*API 密钥*是一个唯一的字符串，用于标识你是发起请求的代码所属的个人。API 密钥通常通过填写在线表单免费获取。一旦获得 API 密钥，你需要在所有向该公司发起的 API 查询中使用它。如果你打算构建商业程序，或计划大量使用他们的 API，你可能需要向公司支付使用 API 密钥的费用。

从公司获取 API 密钥的过程通常非常简单。你可以在此网站从 Alpha Vantage 获取 API 密钥：[`www.alphavantage.co/support/#api-key`](http://www.alphavantage.co/support/#api-key)。表单中只需回答几个问题，如图 10-3 所示。

![images/371269_2_En_10_Fig3_HTML.jpg](img/371269_2_En_10_Fig3_HTML.jpg)

图 10-3 从 Alpha Vantage 请求 API 密钥

如果你填写表单并按下“获取免费 API 密钥”按钮，你应该很快就会收到一封包含约 16 个字符字符串的电子邮件。这就是你的 API 密钥。你可以使用该密钥向 Alpha Vantage 发起 API 请求。

作为最后的信息，你需要添加以下内容：

```
&apikey=
```

让我们把所有内容整合起来。为了获取苹果公司的股票价格，你需要构建如下 URL：

`https://www.alphavantage.co/query?function=BATCH_STOCK_QUOTES&symbols=AAPL&apikey=xxxxxxx`

其中 `xxxxxx` 是你从 Alpha Vantage 收到的 API 密钥。

## 使用 API 获取股票价格信息的示例程序

现在我们已经掌握了所有要素，可以构建一个使用 API 获取股票价格的程序了。如果我们使用刚才讨论的 API 并附带有效的 API 密钥进行调用，返回的答案将是一个如下所示的字符串：

```json
{
"Meta Data": {
"1. Information": "Batch Stock Market Quotes",
"2. Notes": "IEX Real-Time Price provided for free by IEX (https://iextrading.com/developer/).",
"3. Time Zone": "US/Eastern"
},
"Stock Quotes": [
{
"1. symbol": "AAPL",
"2. price": "177.8500",
"3. volume": "20536464",
"4. timestamp": "2018-04-18 16:30:20"
}
]
}
```

在下一章中，我将向你展示这些信息是如何以一种特殊的文本格式（称为 JSON）呈现的。现在，我们只需将这些信息视为一个长字符串。我们可以看到今天的股票价格是 177.8500。但为了通用地从该字符串中找出股票价格，我们需要编写代码来构建一个切片以提取它。在上述字符串中，我们看到价格前面是字符串 `"2. price":`，并以双引号结束。我们将编写一些代码来计算识别该切片所需的索引。

以下是我们完整的程序，用于发起请求、获取响应并提取价格信息，该程序基于用户输入的任何股票代码：

```python
# Getting a stock quote
import urllib.request
API_KEY = 'xxxxx'  ##
def getStockData(symbol):
    baseURL = 'https://www.alphavantage.co/query?function=BATCH_STOCK_QUOTES&symbols='
    ending = '&apikey=' + API_KEY
    fullURL = baseURL + symbol + ending
    print()
    print('Sending URL:', fullURL)

    # open the URL
    connection = urllib.request.urlopen(fullURL)

    # read and convert bytes to a string
    responseString = connection.read().decode()
    print('Response is: ', responseString)

    # Look for a prefix in the response
    prefixString = '"2. price": "'

    # do a little math to figure out the start and end index of the real price:
    prefixStringPosition = responseString.index(prefixString)
    prefixStringLength = len(prefixString)
    start = prefixStringPosition + prefixStringLength
    end = responseString.index('"', start)

    # extract the price using a slice, and return it
    price = responseString[start:end]
    return price

while True:
    print()
    userSymbol = input('Enter a stock symbol (or press ENTER to quit): ')
    if userSymbol == '':
        break
    thisStockPrice = getStockData(userSymbol)
    print()
    print('The current price of', userSymbol, 'is:', thisStockPrice)

print()
print('OK bye')
```

这个程序的代码非常直接。在底部，主代码有一个无限循环，我们在此询问用户输入股票代码。该代码被传递给 `getStockData()` 函数。该函数构建一个完整的 URL，包括我们要执行的操作、股票代码以及我们的 API 密钥。该函数使用该 URL 通过互联网发起请求。服务器返回一个如前所述的长字符串。（我保留了显示发送的 URL 和返回的响应字符串的 `print` 语句——如果需要，你可以注释掉或删除这些行。）然后，该函数通过计算适当切片的起始和结束索引来提取股票价格。最后，它将价格返回给调用者。

这里重要的一点是，公司构建这样的 API，是为了让计算机和设备上运行的程序能够快速获取它们所需的数据。有些 API 仅供公司员工使用。其他一些，如 Alpha Vantage 的股票 API，则向公众开放。与可能随时更改屏幕布局的屏幕抓取技术不同，API 被设计为不会更改，尽管随着公司了解其用户（程序员）如何使用其数据，它可能会选择修改某些 API 细节和/或添加新的 API 调用。

### 警告

API 存在被滥用的可能性。如果你每小时对某个 API 的调用次数过多，或者调用速度过快，你可能会被禁止进行此类调用。拥有 API 的网站所有者通常会在一定时间范围内对允许的调用次数进行*限流*。请不要用你的代码滥用 API。

## 获取天气信息的示例程序

OpenWeatherMap.org 上有一个很棒的网站，它允许程序员检索来自世界各地的各种天气数据。其 API 在 [`http://openweathermap.org/API`](http://openweathermap.org/API) 上有详细的文档说明。要使用任何 API，你必须先通过一个与你之前见过的类似的表单获取一个免费的 API 密钥。

你可以检索的天气信息类型和数量有很多选择。作为演示，我将向你展示如何获取任意城市的当前天气信息。我们更具体的目标是检索该城市的当前温度。

该 API 的工作方式如下：你向基础 API 发起一个调用，并作为数据提供你想要了解信息的城市、数据的返回格式以及你的 API 密钥。例如：

```
api.openweathermap.org/data/2.5/weather?q=Phoenix&mode=xml&APPID=xxxxx
```

使用该 URL，以下是返回的凤凰城当前天气信息示例：

```xml
<current>
    <city id="5308692" name="Phoenix">
        <coord lon="-112.07" lat="33.45"/>
        <country>US</country>
        <sun rise="2023-10-26T13:41:29" set="2023-10-27T00:28:36"/>
    </city>
    <temperature value="292.37" min="289.82" max="295.37" unit="kelvin"/>
    <humidity value="30" unit="%"/>
    <pressure value="1017" unit="hPa"/>
    <wind>
        <speed value="2.57" mps="2.57"/>
        <gusts/>
        <direction code="SSW" value="202.5004" name="SSW"/>
    </wind>
    <clouds value="1" name="clear sky"/>
    <visibility value="10000"/>
    <precipitation mode="no"/>
    <weather number="800" value="clear sky" icon="01d"/>
    <lastupdate value="2023-10-26T22:53:00"/>
</current>
```

那里有很多信息，可能看起来令人生畏。在下一章中，我将向你展示这些信息是如何以另一种名为 XML 的文本格式布局的。现在，我们只需将其视为一个长字符串。如果你仔细查看这个字符串，你会看到一个标签写着 `<temperature value="`。紧随其后的是实际温度。我们可以使用与获取股票数据相同的方法。也就是说，我们可以计算温度起始点和结束点的索引，并使用切片来提取我们想要的信息。

然而，这个程序为凤凰城生成的温度数据显示值为 292.37，即使对于凤凰城来说，这也显得相当热。在美国，我们使用华氏温标，而世界其他大部分地区使用摄氏温标，因此在报告温度时，OpenWeatherMap.org 决定使用第三种温标：开尔文温标。开尔文温标基于绝对零度的概念。为了让美国的读者更清楚地理解答案，我编写并使用了一个小函数，将温度从开尔文度转换为华氏度。转换后的华氏温度是更宜人的 66.866 度。

以下完整程序允许用户输入任何主要城市的名称。该程序进行 API 调用以获取该城市的所有天气信息。在服务器响应后，程序提取温度信息并将其转换为华氏度值，然后报告给用户：

```python
import urllib.request

# API 文档来自：http://openweathermap.org/API

# 示例，尝试：api.openweathermap.org/data/2.5/weather?q=Phoenix&mode=xml&APPID=xxxxx
API_KEY = 'xxxxx'  ##  <- 将 xxxxx 替换为你的 API 密钥

def getInfo(city):
    URL = 'http://api.openweathermap.org/data/2.5/weather?q=' + city + '&mode=xml'+ '&APPID=' + API_KEY
    print("URL 请求是：" + URL)
    print()

    # 发起请求并将响应保存为字符串。
    connection = urllib.request.urlopen(URL)
    responseString = connection.read().decode()
    print(responseString)
    print()

    prefixString = '<temperature value="'

    # 做一些简单的数学计算来确定温度的起始和结束索引：
    prefixStringLength = len(prefixString)
    prefixStringPos = responseString.index(prefixString)
    start = prefixStringPos + prefixStringLength
    end = responseString.index('"', start)

    # 提取温度并返回
    degreesK = responseString[start : end]  # 这是开尔文度
    degreesK = float(degreesK)
    return degreesK

# 从开尔文度转换为华氏度
def convertKToF(degreesK):
    degreesF = (1.8 * (degreesK - 273.)) + 32
    return degreesF

while True:
    city = input('你想查询哪个城市的温度？ ')
    if city == "":
        break
    tempK = getInfo(city)

    # 从开尔文度转换为华氏度
    tempF = convertKToF(tempK)
    print(tempF)
    print()

print('再见')
```

这个程序包含了 `print` 语句来显示创建的 URL 和返回的响应字符串。如果你注释掉这些行，典型的运行结果如下所示：

```
你想查询哪个城市的温度？ Phoenix
68.99000000000002
你想查询哪个城市的温度？ Boston
38.714000000000034
```

## URL 编码

当我们在 API 调用中使用参数值时，传入的值始终是字符串。对于大多数由标准字符组成的字符串来说，一切正常，但某些字符在用作参数值时会被视为“不安全”。最重要的是，*空格*字符被认为是不安全的。最初的原因与人们从一个地方读取值，然后将其输入到最终会出现在 URL 中的字段或表单有关。由于空格字符本质上是一个不可见字符，原始文本中的空格数量可能并不明确。

为了在参数值中包含空格，必须将空格字符转换为加号（+）或空格字符的数值。每个字符都被分配了一个唯一的数字。所有字符都可以用一个特殊的字符串来表示，该字符串以十六进制（基数为 16）数字的形式给出与该字符关联的数字。例如，空格字符的十六进制数字写作 `%20`。用另一个字符或字符序列替换一个字符的过程称为*编码*。

如果我们只想对空格字符进行编码，我们可以将任何可能用作 URL 参数值的字符串对其应用字符串 `replace()` 操作。例如：

```python
>>> originalString = 'New Jersey'
>>> encodedString = originalString.replace(' ', '+')
>>> print(encodedString)
New+Jersey
>>>
```

或者这样：

```python
>>> originalString = 'New Jersey'
>>> encodedString = originalString.replace(' ', '%20')
>>> print(encodedString)
New%20Jersey
>>>
```

这两种编码后的字符串版本都可以在 API 调用的 URL 中使用。当服务器接收到参数值时，任何加号或 `%20` 序列都会被解码回空格字符。

还有许多其他字符也被认为在 URL 中使用不安全，包括以下字符：

*   `"`（引号）
*   `<` 和 `>`（小于号和大于号）
*   `#`（井号）
*   `%`（百分号）
*   以及以下字符：`{`、`}`、`|`、`\`、`^`、`~`、`[`、`]`、`` ` ``

要记住这么多字符并找到它们的十六进制替换表示形式是很麻烦的。幸运的是，有一个内置的 Python 函数可以为我们完成这项工作。如果我们认为要在 URL 中传递的参数值可能包含任何这些字符，那么在将该值构建到 URL 之前，我们可以使用 `urllib` 包中的以下函数：

```python
import urllib.parse
encodedString = urllib.parse.quote_plus(originalString)
```

使用时，你传入原始字符串，它会返回一个可在 URL 中正常工作的编码版本字符串。例如，如果我们想发起一个 API 调用，其中要指定字符串 `'New Jersey'` 的值，我们可以这样编码：

```python
>>> import urllib.parse
>>> originalString = 'New Jersey'
>>> encodedString = urllib.parse.quote_plus(originalString)
>>> print(encodedString)
New+Jersey
>>>
```

这个调用将空格编码为加号，与你之前看到的字符串 `replace()` 操作方式相同。然而，调用 `urllib.parse.quote_plus()` 会为我们处理*所有*潜在不安全字符的编码。下面是一个例子：

```python
>>> import urllib.parse
>>> originalString = 'The sales tax of "New Jersey" is > 1%'
>>> encodedString = urllib.parse.quote_plus(originalString)
>>> print(encodedString)
The+sales+tax+of+%22New+Jersey%22+is+%3E+1%25
>>>
```

作为此调用的结果，除了将空格编码为加号外，双引号字符已被转换为其十六进制形式（`%22`），大于号已更改为 `%3E`，百分号已被替换为 `%25`。使用 `urllib.parse.quote_plus()` 完成此类编码后，你可以确保你的参数值在完整 URL 中传输到服务器是安全的。

## 总结

本章主要讨论如何通过互联网获取文本数据。我解释了请求/响应模型，该模型用于在计算机和服务器之间交换信息。然后，我向你展示了如何获取一个请求，并通过将参数值作为名称/值对添加到 URL 字符串的末尾来添加它们。在读取响应并解码后，响应字符串通常保存在一个 Python 变量中。我通过向你展示如何从金融网站获取股票价格来演示这一技术。我们构建了一个 Python 程序，它发出了与我们在浏览器中发出的相同的请求，并得到了浏览器得到的相同 HTML。然后我们提取了我们正在寻找的股票价格。虽然这是一个有趣的演示，但它并不是获取信息的正确方法，因为 HTML 是为在屏幕上显示而设计的。

通过互联网获取数据的正确方法是使用 API。使用 API 使我们能够以更简洁的方式获取我们正在寻找的数据。许多公司通过颁发并要求使用 API 密钥来确保其 API 不被过度使用或恶意使用。我解释了如何构建一个（用于 API 的）URL，该 URL 包含一个基础 URL 并在末尾添加参数。使用 API，我向你展示了如何获取给定股票的价格。我还展示了一个使用 API 获取任何给定城市天气信息的程序。

本章最后讨论了一种技术，用于确保潜在不安全的字符可以被编码，以便它们在请求中被正确传输。