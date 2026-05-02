# 将 XML 文档返回给调用它的函数

return doc.toxml()

你可以继续这样操作，创建新的元素节点，并将它们作为子节点附加到现有的节点上，深度可以是你想要的任何层次。这段代码将生成并返回以下 XML 输出：

<?xml version="1.0"?>

<checkout-shopping-cart>

<shoppingcart />

</checkout-shopping-cart>

在这种情况下，shoppingcart 元素是一个自闭合标签，因为它不包含任何子节点或文本。然而，这份文档除了语义标记外，没有任何内容，其用途大约和公牛的乳腺一样。然而，作为一个工作示例，它非常有用。

使用这段代码，我们创建完整 XML 文档所需的所有方法都在。我们可以创建文档，添加节点，并添加属性。

第 5 章 ■ 网站结账与订单

还有其他库可以用来构建 XML。我使用 ElementTree3 库有很好的体验，但 Python 的标准 XML 库对我们的目的来说已经足够了。如果你有其他想要用来构建文档的库，请随意使用。

在 Python 中进行 HTTP 请求

拼图中的下一部分是在 Python 代码中生成 HTTP 请求，并将其发送到指定的 URL。Python 内置了一个名为 urllib2 的库，用于发送这些 HTTP 请求，我们将在这里使用它来将订单数据发送到 Google 的 Checkout API。

以下 Python 代码演示了构造 POST 请求的基本原理（请勿输入此代码，因为代码本身无法运行）：

import urllib2

from urllib2 import Request, urlopen

def make_dummy_request():
    my_url = 'http://checkout.google.com/whatever/url/to/checkout/'
    # 调用另一个本地函数获取 XML 购物车

    cart_xml = get*cart*xml()
    # 使用 cart_xml 构建请求

    req = Request(url=my_url, data=cart_xml)
    # 添加一个包含 contenttype 的头信息

    req.add_header('ContentType', 'application/xml; charset=UTF-8')
    # 将响应数据读取到本地变量以进行处理

    response_data = urlopen(req).read()

这里的重头戏是 urlopen() 函数，它实际上将请求及其对应的数据发送到我们指定的 URL，并读取响应。来自 Google Checkout API 的响应数据将是一个包含我们应将用户重定向到的 URL 的 XML 文档。

Python 内置了一种通过使用 try 关键字来检测可能发生的异常的方法。如果你预计某些代码可能会引发特定的异常，你可以使用以下语法来预测错误：

try:
    # 可能引发 HTTPError 异常的代码
except HTTPError, err:
    raise err
else:
    # 如果没有遇到异常，



