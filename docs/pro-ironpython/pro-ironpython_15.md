# 从用户处获取几个数据值

firstName = raw_input("请输入您的名字：")

lastName = raw_input("请输入您的姓氏：")

**try:**

**age = int(raw_input("请输入您的年龄："))**

**except ValueError:**

**print "您，", firstName, lastName, "，需要输入一个有效的年龄**➥

**才能继续！"**

**HelloConditional()**

if age < 0:

print "您，", firstName, lastName, "，需要输入一个有效的年龄➥

才能继续！"

HelloConditional()

elif age > 150:

print "您，", firstName, lastName, "，需要输入一个有效的年龄➥

才能继续！"

HelloConditional()

elif age < 25:

print "您，", firstName, lastName, "，比作者年轻。"

elif age == 25:

print "您，", firstName, lastName, "，与作者同龄。"

else:

print "您，", firstName, lastName, "，比作者年长。"

HelloConditional()

第 2 章 n﻿ IronPython 语法

**25**

请输入您的名字：Alan

请输入您的姓氏：Harris

请输入您的年龄：25.1

您，Alan Harris ，需要输入一个有效的年龄才能继续！

请输入您的名字：

现在这友好多了。我们将可能出错的代码包裹在所谓的 **try-catch** **块**中。在 *try-catch* 块中，我们首先“尝试”执行 *try* 部分中的代码。如果抛出了异常，我们就 *catch*（捕获）它并执行一些操作。在某些情况下，您可能希望无论是否引发异常，都让一段代码在块的末尾执行。针对这些情况，还有一个额外的步骤，形成了所谓的 **try-catch-finally 块**。如果您添加了一个 *finally* 部分，那么其中的代码保证在退出 *try* 块后立即执行。稍后，当我们深入研究更高级的概念时，我们会了解到 *try-catch-finally* 块对于释放宝贵的系统资源至关重要，否则这些资源可能会因未处理的异常而陷入困境，导致内存泄漏和其他麻烦。清单 2-8 为异常处理程序添加了一个 *finally* 块。

**清单 2-8.** *带有 Finally 块的异常处理*

def HelloConditional():


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


