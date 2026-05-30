# 从用户处获取几个数据值

`firstName = raw_input("请输入您的名字：")`

`lastName = raw_input("请输入您的姓氏：")`

`age = int(raw_input("请输入您的年龄："))`

## 第 2 章 IronPython 语法

**23**

```python
if age < 0:
    print "您，", firstName, lastName, "，需要输入一个有效的年龄才能继续！"
    HelloConditional()
elif age > 150:
    print "您，", firstName, lastName, "，需要输入一个有效的年龄才能继续！"
    HelloConditional()
elif age < 25:
    print "您，", firstName, lastName, "，比作者年轻。"
elif age == 25:
    print "您，", firstName, lastName, "，与作者同龄。"
else:
    print "您，", firstName, lastName, "，比作者年长。"
    HelloConditional()
```

请输入您的名字：Alan
请输入您的姓氏：Harris
请输入您的年龄：-1
您，Alan Harris ，需要输入一个有效的年龄才能继续！

请输入您的名字：

太棒了！现在我们的程序对什么是有效的输入范围有了一些了解。但它仍然可能出错。再次运行程序，并输入一个小数值（例如 25.1）作为年龄。您将看到类似下面的内容。

请输入您的名字：Alan
请输入您的姓氏：Harris
请输入您的年龄：25.1

回溯（最近一次调用）：
文件 `'c:\python\HelloConditional.py'`，第 20 行，位于 `c:\python\HelloConditional.py` 文件 `'c:\python\HelloConditional.py'`，第 4 行，位于 `HelloConditional`
`ValueError`: 无效的整数字面量

哎呀！我们甚至没有被再次询问姓名和年龄。程序直接崩溃了！这就是一个**异常**的例子。当程序执行严重偏离轨道时，就会发生异常。一个很常见的例子是除以 0。许多

**24**

## 第 2 章 IronPython 语法

语言（例如 C#）甚至内置了 `DivideByZero` 异常来处理这类情况。事实上，IronPython 已经告诉您它在遇到错误时抛出了哪种类型的异常：一个 `ValueError` 异常。我们可以检查这些类型的异常并相应地处理它们。

### Try-Catch-Finally

如果我们能把潜在的不安全操作包裹在某种代码块中，当事情变得非常糟糕时，这个代码块能通知我们，那该多好啊？IronPython 提供了一个完全适合此目的的构造，但有一些注意事项，我们将在查看一个示例（清单 2-7）后讨论这些注意事项。

**清单 2-7.** 使用错误处理和异常处理获取用户输入

```python
def HelloConditional():
```