# 将树写入 XML 文件
tree.write("fruits.xml")
列表 11-17
创建具有层次内容的 XML 文件
```

通过运行列表 11-18 中的代码，将在你的工作目录中创建一个 `fruits.xml` 文件。

提示

使用浏览器查看 XML 文件的内容是一个好方法。树以缩进显示每个级别，并且可以在任何级别最小化标签以隐藏较低级别的内容，从而只显示相关部分。

现在我们已经有一个包含层次数据的 XML 文件，我们可以使用列表 11-18 中报告的代码读取内容。

```
import xml.etree.ElementTree as ET
tree = ET.parse('fruits.xml')
root = tree.getroot()
def print_element(element, indent=""):
print(f"{indent}Tag: {element.tag}, Attributes: {element.attrib}, Text: {element.text}")
for child in element:
print_element(child, indent + " ")
print_element(root)
列表 11-18
读取 XML 文件的内容
```

运行代码将给出以下结果：

```
Tag: fruits, Attributes: {}, Text: None
Tag: fruit, Attributes: {'name': 'apples'}, Text: None
Tag: location, Attributes: {'type': 'home'}, Text: None
Tag: amount, Attributes: {}, Text: 14
Tag: location, Attributes: {'type': 'shop'}, Text: None
Tag: amount, Attributes: {}, Text: 6
Tag: fruit, Attributes: {'name': 'pears'}, Text: None
Tag: location, Attributes: {'type': 'home'}, Text: None
Tag: amount, Attributes: {}, Text: 11
Tag: location, Attributes: {'type': 'shop'}, Text: None
Tag: amount, Attributes: {}, Text: 8
```



XML 文件通常不会这么小。它们通常具有非常复杂的结构，包含多层嵌套的层次结构，以及多个属性，其中并非所有属性都有值。然而，`xml` 模块非常强大，提供了一系列用于不同任务的工具。例如，如果我们想修改标签树中的特定值，有一个 `find` 方法接受一个搜索路径作为参数。这是一个类似于在文件系统中使用的字符串，但也可以接受属性描述。这个最后的功能可以用来避免如果你只使用标签可能会得到冗余的结果。在列表 11-19 中，我们有一些示例代码来说明这一点。

```
import xml.etree.ElementTree as ET
tree = ET.parse('fruits.xml')
root = tree.getroot()
element = root.find(".//fruit[@name='pears']/location[@type='shop']/amount")
if element is not None:
element.text = '0'
tree.write('fruits.xml')
Listing 11-19
在 XML 文件中查找特定元素并修改其值
```

运行此代码，你将得到如图 11-9 所示的更新后的 XML 文件。只有梨的数量已被修改。

![](img/118156_4_En_11_Fig9_HTML.jpg)

一个 x m l 文件的截图显示了家庭和商店中苹果和梨的不同数量。商店位置的 0 个梨的数量在文件底部突出显示。

图 11-9

XML 文件中的修改值

## HTML 文件

XML 是一个非常通用、可扩展的语言，其中可以自由发明标签。与 XML 有相关血统但具有固定、定义良好的标签集的特定格式是 HTML（超文本标记语言）。XML 文件的内容可以在浏览器中很好地查看，这并非巧合。事实上，这些是理解此类语言非常强大和高效的工具。XML 和 HTML 都是 SGML 的后代（XML 以其定义）。HTML 的早期版本在技术上是以 XML 的术语定义的，但当前版本不是。HTML 是一种用于创建和结构化 Web 内容的标记语言，它以 .xhtml 文件的形式保存或动态生成。

作为一个工作示例，我们可以使用本章开头看到的工具生成并读取一个简单的 HTML 文件，如图 11-20 中的代码所示。

```
with open('example.xhtml', 'w') as file_html:
file_html.write("""
Document

Hello! This is an example
This is a paragraph of the HTML page.

""")
with open('example.xhtml', 'r') as file_reading:
content_html = file_reading.read()
print(content_html)
Listing 11-20
创建和读取 HTML 文件
```

运行此代码，你将得到 HTML 文件的确切内容。

```

Document

Hello! This is an example
This is a paragraph of the HTML page.

```

也有用于处理 HTML 文件的工具。其中之一是 BeautifulSoup4。要安装它，请在终端中运行以下命令：

```
$ pip install beautifulsoup4
```

此模块允许我们在 HTML 文件中执行各种操作，直接对特定的标签、属性或值进行操作。在列表 11-21 中有向现有 HTML 页面添加具有特定内容的 `<div>` 标签的代码。

```
from bs4 import BeautifulSoup
