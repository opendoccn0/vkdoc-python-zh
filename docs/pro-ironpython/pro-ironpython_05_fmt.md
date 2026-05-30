# 创建一个字符串变量，其内容为 Hello World!

```python
greeting = "Hello World!"

print greeting

HelloWorld()
```

现在，打开一个控制台窗口，进入你安装 IronPython 的目录。输入`ipy c:\python\HelloWorld.py`并按回车键。如果一切顺利，你应该会看到如图 2-1 所示的结果。

**图 2-1.** Hello World, IronPython 风格

让我们仔细看看究竟发生了什么。我们定义了一个名为`HelloWorld`的方法，它不接受任何参数。为了我们自己和未来的维护程序员（可能也包括你！）的利益，我们添加了一条注释，描述了为什么下面的代码以特定方式构建。然后，我们将一个字符串值赋给一个名为`greeting`的变量，并将其显示在屏幕上。最后一行调用我们的`HelloWorld`方法并执行我们的指令。

## 第 2 章 IronPython 语法

### 整数

尝试了字符串之后，让我们来试试整数值。你可能还记得数学课上的内容，整数是可以表示为没有分数或小数部分的整数。例如，1 是整数，1.1 不是。IronPython 恰好可以很好地充当计算器，所以让我们让它工作起来（清单 2-2）。

**清单 2-2.** Hello Math!

```python
def HelloMath():
```