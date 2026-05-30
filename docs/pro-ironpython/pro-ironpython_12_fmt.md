# 打印我们的问候语，后跟 spam 和 eggs 的和

`print greeting, spam + eggs`

`HelloDynamic()`

Hello World!

Hello World! 3

成功！使用逗号而不是加号告诉 IronPython，我们首先想要显示 `greeting` 变量的字符串值，然后想要显示将 `spam` 和 `eggs` 相加的整数结果。同样，如果你没有看到我描述的输出，请对照清单 2-4 中的代码检查你的语法，确保一切正确。

## 条件语句

既然我们已经取得了辉煌的胜利，我们需要给工作制造点麻烦。在“现实世界”中，很少有程序会从上到下运行而不改变应用程序流程。通常情况下，某些代码会根据给定条件执行，而其他代码则不执行。IronPython 如何让我们处理这些情况？答案是**条件语句**。条件语句允许我们设置一个标准（或条件），从而改变程序的执行方式。我们还将在这个程序中添加一点用户输入，以便用户对程序的执行方式有发言权（清单 2-5）。

### 清单 2-5. 获取用户输入

```python
def HelloConditional():
    firstName = raw_input("请输入您的名字: ")
    lastName = raw_input("请输入您的姓氏: ")
    age = int(raw_input("请输入您的年龄: "))
```

**20**

第 2 章 n﻿ IrONpYthON 语法