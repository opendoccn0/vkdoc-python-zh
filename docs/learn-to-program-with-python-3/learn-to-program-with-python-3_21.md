# 找到温度标签，然后获取其中的 value 属性
temperatureInfo = tree.find('temperature')
degrees = temperatureInfo.attrib['value']
```

第一行将服务器返回的响应字符串转换为一个 XML 树。下一行深入生成的 XML 树结构，并找到 `temperature` 组。
在该组内，最后一行找到 `value` 属性。如果需要，我们现在可以获取 XML 树中的任何其他数据片段。

`etree` 包中还有更多可用的函数。关于解析 XML 文档的所有可用函数的更多信息，请参阅官方 Python 文档：[`https://docs.python.org/3/library/xml.etree.elementtree.html`](https://docs.python.org/3/library/xml.etree.elementtree.html)。

JSON 和 XML 是解决同一问题（表示任意层次结构数据）的两种方案。大多数情况下，这两种格式用于在两台计算机之间传输数据。JSON 更加简洁，更接近 Python 风格，或者说更 *Pythonic*。在纯 Python 中，JSON 很容易访问，因为 JSON 格式的数据可以使用 Python 列表和字典进行解析。XML 更具描述性，因为它拥有内置于数据结构本身、用于标识数据的标签。正因如此，等效的 XML 格式数据往往要长得多。此外，在尝试读取 XML 格式数据时，必须使用 `xml` 包中定义的一组调用来编写代码。

访问 JSON 和 XML 中的重复分组

有时，API 返回的数据包含重复分组。例如，假设你向某个网站发送请求，以获取某个乐队所有成员的信息。作为响应，你会收到一组数据块，每个数据块包含乐队一位成员的信息——例如，该成员的姓名、年龄和演奏的乐器。我将展示这种数据结构在 JSON 格式和 XML 格式下可能的样子。我还将展示如何使用 Python 访问每位乐队成员的数据：

```

