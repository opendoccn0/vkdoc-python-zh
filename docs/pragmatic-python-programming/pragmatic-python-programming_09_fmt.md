# 请保留这两个部分之间的原始内容

```python
extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.napoleon',
]
```

清单 6-33

Sphinx 的 `conf.py` 文件

```rst
.. toctree::
   :maxdepth: 2
   :caption: 目录:

   docs/userguide
   docs/modules
```

清单 6-32

Sphinx 的 `index.rst` 文件

```rst
用户指南
=====================

这是对 *模块* 的描述。
```

清单 6-31

包含模块描述的文件

## 关键要点

*   函数、类和其他定义可以组织到模块中，以便于在它们之间导航。一个 Python 源文件本身就是一个模块。包是一个包含更多子模块的模块。模块必须先导入才能使用。

*   包通常以文件形式存储。如果一个包不包含在 Python 内置库中，则必须以某种方式将包文件复制到你的工作环境中。这个问题可以通过名为 `pip` 的包管理器解决，它可以下载包并将其复制到你的工作环境中。你的程序所使用的第三方包被称为程序的*依赖项*，建议将它们列在一个文件（例如 `requirements.txt`）中。

*   当你在开发一个 Python 程序时，你拥有大量可以为你提供帮助的内置包。如果这还不够，Python 生态系统还提供了大量的第三方包。

## 索引

A 绝对值 抽象基类（ABC 类） 访问对象 活动图 `all()` 函数 注解 参数 ASCII 码 断言语句 赋值表达式 异步行为 异步功能 异步生成器 异步迭代器 `asyncio` 包 属性 `await` 语句 B `BaseException` 类 大端序 二进制表示 位 块 布尔表达式 布尔类型对象 布尔类型 `break` 语句 字节 C 字符，特殊含义 类 ABC 数据类 定义 图 标识 方法 不可变对象 继承 实例变量 实例化 嵌套类 对象 实践 关系 职责 特殊方法 变量 类方法 协作者 注释 复数类 复数 复数类型 拼接 概念可替代性 并发 并发执行 条件表达式 包含 上下文管理器类 `continue` 语句 `copy()` 函数 复制序列 协程 CRC 卡 自定义异常类 D 数据类 数据结构 装饰器 字典 字典推导式 文档 Python 文档 文档字符串（`docstring`） 鸭子类型 E 省略号字面量 `else` 关键字 事件循环 `ExceptionBase` 异常类 异常处理 异常 表达式 布尔类型 复数 条件表达式 浮点数 完全括号表达式 逻辑/数学关系 数字（整数）与运算符 运算顺序 字符串类型对象 变量名 表达式树 外部工具 外部变量 F 外观设计模式 浮点数 浮点数 `float` 类型 `for` 循环 `for` 语句 格式化字符串字面量（f-字符串） `frozenset` 类型 函数 参数 异步函数 主体 调用 装饰器 定义 定义 关键字参数 `lambda` 表达式 命名空间 嵌套函数 对象 参数 实践 编程语言 作用域 副作用 变量名 可变参数 `yield` 语句 G 基于生成器的协程 生成器函数 泛型类型 `getcontext()` 函数 H 哈希函数 I, J `if` 关键字 `if` 语句 虚数值 `index_numbers` 继承 实例变量 整数 集成开发环境（IDE） `isinstance()` 函数 可迭代生成器对象 可迭代对象 K 关键字参数 关键字 仅关键字参数 L `lambda` 表达式 语言特定行为 `len()` 内置函数 `list()` 表达式 产品列表 布尔列表 数字列表 字面量 小端序 局部命名空间 循环 M `map()` 函数 `match` 语句 元类 混合类型对象 模型 模块 Python 中的模块描述 多行注释 多行字符串 多字节 多重性属性 N 名称 命名空间 原生协程 原生协程执行 原生协程函数 嵌套类 嵌套函数 `None` 对象 O 对象图符号 对象建模技术（OMT） 面向对象开发 面向对象编程 对象 概念 创建 元素 实例变量和方法 实例化 P, Q 包管理命令 包 包版本 `pandas` 包 并行执行 `path` 变量 仅位置参数 `prec` 变量 运算符优先级 `print()` 函数 产品类 `product_names` 产品对象 产品类型对象 属性 协议类型 Python Python 代码 Python 代码格式化工具 Python 生态系统 Python 增强提案（PEP） Python 环境 Python 语言 Python 语言类型系统 Python 包 Python 程序 Python 项目 Python 脚本 Python 源代码 Python 版本 R 可读属性 `readline()` 方法 `read_next` 变量 `read(n)` 方法 递归 参考手册风格 `remove(x)` 方法 返回值 四舍五入值 r-字符串 S 销售抽象基类 脚本 `seek(n)` 方法 `self` 参数 序列图 集合类型 `setuptools` 包 `site-packages` 目录 切片 源代码 Sphynx 语句 静态分析命令 静态方法 `StopIteration` 字符串 `struct` 包 同步行为 T `tell()` 方法 第三方包 `try` 语句 元组 类型注解（类型提示） U 统一建模语言（UML） `unittest.mock` 包 `unittest` 包 UTF-8 标准 V `ValueError` 异常 变量名 虚拟环境 W, X, Y, Z 海象运算符 `while` 语句 可写属性 `write(v)` 方法