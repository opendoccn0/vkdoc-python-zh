# http://effbot.org/zone/element-lib.htm#prettyprint
...
tree = etree.ElementTree(root)
tree.write(path, encoding=encoding)
```

The below element tree methods and functionalities are used in the snippet:

1.  `ElementTree.Element(tag, attrib={}, **extra)`:

Creates a new element with the specified tag and attributes

2.  `ElementTree.SubElement(parent, tag, attrib={}, **extra)`:

Creates a new element as a child of the specified parent element

3.  `ElementTree.ElementTree(element)`:

Creates an `ElementTree` object from the specified element

4.  `ElementTree.ElementTree.write(file, encoding="us-ascii", xml_declaration=None, default_namespace=None, method="xml")`:

Writes the element tree to a file, with options for encoding, XML declaration, and method

5.  `Element.insert(index, subelement)`:

Inserts a subelement at the specified position in the parent element

6.  `Element.text`:

Sets or gets the text content of an element

In the provided code snippet, the `xml.etree.ElementTree` module is used to generate a GraphML XML file. The process begins by importing the module and registering the GraphML namespace to ensure proper XML formatting. The root element `<graphml>` is created, and key elements defining node labels and edge weights are inserted. A `<graph>` element is then added as a child of the root, with attributes indicating whether the graph is directed or undirected. The code iterates over the nodes and edges of the graph, creating corresponding `<node>` and `<edge>` elements and adding `<data>` elements to store node labels and edge weights. Finally, the constructed XML tree is written to a file using the `ElementTree.write` method, completing the export process.

## Conclusion

Data serialization and persistence are crucial aspects of modern software development, enabling the storage and retrieval of complex data structures. Throughout this chapter, we explored various serialization formats such as JSON, pickle, shelve, marshal, XML, and CSV. Each of these formats has its own strengths and weaknesses, making them suitable for different use cases. However, it is important to exercise caution when parsing untrusted data with any of these modules, as they can pose security risks if not handled properly.

Beyond the discussed serialization formats, Python also offers robust file-handling capabilities and built-in support for SQLite, providing a lightweight and efficient solution for data persistence. Additionally, the `dbm` family of modules offers a simple interface for key–value storage, similar to GNU DBM. For those seeking alternative formats, external libraries such as PyYAML can be used to work with YAML, offering more flexibility and human-readable data serialization.



# 18. 上下文管理器和 Contextlib

在前一章中，我们探讨了如何使用 JSON、pickle 等格式以及其他内置工具来序列化和持久化数据——当数据需要超出程序的生命周期或在系统之间移动时，这是必不可少的。

现在，我们将注意力转向上下文管理器——Python 中管理文件、网络连接和锁等资源的一种基本功能。上下文管理器通过自动处理这些步骤来简化设置和撤销资源的流程。它们通常与 `with` 语句一起使用，确保无论操作是否成功完成或引发异常，清理代码都会运行。例如，当我们使用 `with` 打开文件时，Python 保证文件会被正确关闭，即使发生错误。

Python 的 `contextlib` 模块提供了构建和自定义上下文管理器的强大工具，使我们能够编写更干净、更易于维护的代码。在本章中，我们将探讨上下文管理器的工作原理、如何创建自己的上下文管理器以及 `contextlib` 如何帮助我们更有效地使用这种模式。

## 标准库中的上下文管理器

除了 `contextlib` 模块之外，Python 还提供了一些内置的上下文管理器，我们可以使用它们。让我们看看其中一些最常见的一个。

### 文件处理

当处理文件时，我们希望确保在使用后正确关闭它们，以防止潜在的文件损坏或内存泄漏。Python 的内置 `open()` 函数返回一个上下文管理器，它会自动执行此操作：

```
with open('my_file.txt', 'w') as f:
f.write('Hello, world!')
