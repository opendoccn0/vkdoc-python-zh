# 输出角色表

我所需的最基本信息是每个角色的名字。我还想记录每个人的性别和奇幻种族，并留出空间用于简短描述，因此我创建了名为`Name`、`Desc`、`Gender`和`Race`的变量，用于以字符串形式存储这些值。然后，我可以使用`print()`函数以美观的格式输出这些值，如代码清单 3-1 所示。

Download at WoweBook.Com

第 3 章 ■ 变量与数据类型

**代码清单 3-1.** `chargen.py`

```python
"""
chargen.py

问题：为奇幻角色扮演角色生成描述。

目标用户：我和我的朋友们

目标系统：GNU/Linux

界面：命令行

功能需求：打印角色表

用户必须能够输入角色的

姓名、描述、性别和种族

测试：简单运行测试

维护者：maintainer@website.com
"""

__version__ = 0.1

Name = ""

Desc = ""

Gender = ""

Race = ""
```