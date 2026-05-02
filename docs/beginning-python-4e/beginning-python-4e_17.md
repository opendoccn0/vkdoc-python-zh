# reverseargs.py
import sys
args = sys.argv[1:]
args.reverse()
print(' '.join(args))
```

如你所见，我复制了`sys.argv`。您可以修改原始的，但通常来说，不修改它是更安全的，因为程序的其他部分可能也依赖于`sys.argv`包含原始参数。请注意，我也跳过了`sys.argv`的第一个元素——脚本的名称。我用`args.reverse()`反转了列表，但我不能打印这个操作的结果。这是一个原地修改，它返回`None`。另一种方法是以下内容：

```
print(' '.join(reversed(sys.argv[1:])))
```

最后，为了使输出更美观，我使用了`join`字符串方法。让我们尝试一下结果（假设是`bash`或其他 shell）。

```
$ python reverseargs.py this is a test
test a is this
```

我们已经看到了如何使用 IDLE 中的“运行模块”来运行`.py`文件，而不会中断我们正在工作的 Python 会话。但如果我们想添加与之前案例相同的参数怎么办？再次从`.py`文件的编辑器窗口中，这次从菜单中选择“运行”➤“运行...自定义”。将出现一个窗口，您可以在其中取消选中“重启 Shell”复选框，并在文本字段中输入参数，如图 10-2 所示。

![](img/118156_4_En_10_Fig2_HTML.png)

截图包含以下文本。s y s dot a r g v 的命令行参数。

图 10-2

在 IDLE 中带有参数运行程序

通过单击“确定”按钮，您将获得与之前案例相同的输出，但它在 IDLE Python 会话中。




### os

`os` 模块为您提供了访问多个操作系统服务的权限。`os` 模块功能丰富；本节仅描述了其中一些最实用的函数和变量，详见表 10-3。此外，`os` 和其子模块 `os.path` 包含了检查、构建和删除目录和文件，以及操作路径（例如，`os.path.split` 和 `os.path.join` 允许您在大多数情况下忽略 `os.pathsep`）的函数。有关此功能的更多信息，请参阅标准库文档。在那里，您还可以找到 `pathlib` 模块的描述，该模块提供了路径操作的对象化接口。

表 10-3

`os` 模块中的一些重要函数和变量

| **函数/变量** | **描述** |
| --- | --- |
| `environ` | 包含环境变量的映射 |
| `system(command)` | 在子 shell 中执行操作系统命令 |
| `sep` | 路径中使用的分隔符 |
| `pathsep` | 用于分隔路径的分隔符 |
| `linesep` | 行分隔符（`'\n'`、`'\r'` 或 `'\r\n'`） |
| `urandom(n)` | 返回 `n` 字节具有加密强随机数据 |

映射 `os.environ` 包含了本章前面描述的环境变量。例如，要访问环境变量 `PYTHONPATH`，您可以使用表达式 `os.environ['PYTHONPATH']`。此映射还可以用于更改环境变量，尽管并非所有平台都支持此功能。

`os.system` 函数用于运行外部程序。还有其他用于执行外部程序的函数，包括 `execv`，它退出 Python 解释器，将控制权交给执行的程序，以及 `popen`，它创建与程序类似文件的连接。

有关这些函数的更多信息，请参阅标准库文档。

提示

查看 `subprocess` 模块。它收集了 `os.system`、`execv` 和 `popen` 函数的功能。

模块变量 `os.sep` 是在路径名中使用的分隔符。UNIX（以及 macOS 命令行版本的 Python）的标准分隔符是 `/`。Windows 的标准是 `\\`（Python 语法中的单个反斜杠），而在旧 macOS 中是 `:`。（在某些平台上，`os.altsep` 包含一个备用的路径分隔符，例如 Windows 中的 `/`。）

当您在 `PYTHONPATH` 中组合多个路径时，会使用 `os.pathsep`。`pathsep` 用于分隔路径名：UNIX/macOS 中的 `:` 和 Windows 中的 `;`。

模块变量 `os.linesep` 是在文本文件中使用的行分隔符字符串。在 UNIX/macOS 中，这是一个单独的换行符（`\n`），而在 Windows 中，它是回车和换行的组合（`\r\n`）。

`urandom` 函数使用系统依赖的“真实”（或至少是加密强）随机数据源。如果您的平台不支持它，您将得到一个 `NotImplementedError`。

作为一个例子，考虑启动网络浏览器的问题。`system` 命令可以用来执行任何外部程序，这在像 UNIX 这样的环境中非常有用，您可以从命令行执行程序（或 *命令*）来列出目录内容、发送电子邮件等。但它也可以用于启动具有图形用户界面的程序——例如网络浏览器。在 UNIX 中，您可以这样做（假设您有一个位于 `/usr/bin/firefox` 的浏览器）：

```
os.system('/usr/bin/firefox')
```

这是一个 Windows 版本（再次假设您已安装了一个浏览器）：

```
os.system(r'C:\"Program Files (x86)"\"Mozilla Firefox"\firefox.exe')
```

请注意，我已经小心地将 `Program Files` 和 `Mozilla Firefox` 用引号括起来；否则，底层 shell 会因为空格而拒绝执行。（这也许对您的 `PYTHONPATH` 中的目录也很重要。）请注意，您必须在这里使用反斜杠，因为 shell 会因为正斜杠而困惑。如果您运行此命令，您会注意到浏览器试图打开一个名为 `Files"\Mozilla...` 的网站——命令中空格后面的部分。另外，如果您尝试从 IDLE 运行此命令，会出现一个 DOS 窗口，但浏览器不会启动，直到您关闭该 DOS 窗口。总的来说，这并不是一个完美的行为。

另一个更适合这项工作的函数是 Windows 特有的 `os.startfile` 函数。

```
os.startfile(r'C:\Program Files (x86)\Mozilla Firefox\firefox.exe')
```

如您所见，`os.startfile` 接受一个纯路径，即使它包含空格（也就是说，不要像在 `os.system` 示例中那样将 `Program Files` 用引号括起来）。

请注意，在 Windows 中，您的 Python 程序在通过 `os.system`（或 `os.startfile`）启动外部程序后仍然继续运行；在 UNIX 中，您的 Python 程序会等待 `os.system` 命令完成。

更好的解决方案：WEBBROWSER

`os.system` 函数对于许多事情都很有用，但对于启动网络浏览器的特定任务，还有一个更好的解决方案：`webbrowser` 模块。它包含一个名为 `open` 的函数，允许您自动启动网络浏览器以打开给定的 URL。例如，如果您想使您的程序在网页浏览器中打开 Python 网站（无论是启动一个新的浏览器还是使用已经运行的浏览器），您只需使用此：

```
import webbrowser
webbrowser.open('http://www.python.org')
```

页面应该会弹出。



### fileinput

在第 11 章节中，你将学习到关于从文件中读取和写入的很多知识，但这里先给你一个预览。`fileinput` 模块允许你轻松地遍历一系列文本文件中的所有行。如果你像这样调用你的脚本（假设使用 UNIX 命令行）：

```
$ python some_script.py file1.txt file2.txt file3.txt
```

你将能够依次遍历 `file1.txt` 到 `file3.txt` 的行。你也可以遍历提供给标准输入（`sys.stdin`，记得吗？）的行，例如，在 UNIX 管道中使用标准的 UNIX 命令 `cat`。

```
$ cat file.txt | python some_script.py
```

如果你使用 `fileinput`，在 UNIX 管道中使用 `cat` 调用你的脚本与将文件名作为脚本命令行参数提供一样有效。`fileinput` 模块最重要的功能在表 10-4 中描述。

表 10-4

`fileinput` 模块中的某些重要功能

| **功能** | **描述** |
| --- | --- |
| `input([files[, inplace[, backup]])` | 促进对多个输入流的行进行迭代 |
| `filename()` | 返回当前文件的名称 |
| `lineno()` | 返回当前（累积）行号 |
| `filelineno()` | 返回当前文件中的行号 |
| `isfirstline()` | 检查当前行是否是文件中的第一行 |
| `isstdin()` | 检查最后一行是否来自 `sys.stdin` |
| `nextfile()` | 关闭当前文件并移动到下一个 |
| `close()` | 关闭文件序列 |

`fileinput.input` 是这些功能中最重要的一个。它返回一个对象，你可以在 `for` 循环中遍历它。如果你不希望使用默认行为（其中 `fileinput` 会找出要迭代的文件），你可以向此函数提供一个或多个文件名（作为一个序列）。你还可以将 `inplace` 参数设置为真值（`inplace=True`）以启用就地处理。对于你访问的每一行，你需要打印出一个替换文本，该文本将被放回当前输入文件。可选的 `backup` 参数为从原始文件创建的备份文件提供文件扩展名，当你进行就地处理时。

函数 `fileinput.filename` 返回你当前所在的文件名（即包含你当前正在处理的行的文件）。

函数 `fileinput.lineno` 返回当前行的编号。这个计数是累积的，所以当你完成一个文件并开始处理下一个文件时，行号不会重置，而是从上一个文件的最后行号加一开始。

函数 `fileinput.filelineno` 返回当前文件中当前行的编号。每次你完成一个文件并开始处理下一个文件时，文件行号会重置并重新从 1 开始。

函数 `fileinput.isfirstline` 如果当前行是当前文件的第一行，则返回一个真值；否则，返回一个假值。

函数 `fileinput.isstdin` 如果当前文件是 `sys.stdin`，则返回一个真值；否则，返回假值。

函数 `fileinput.nextfile` 关闭当前文件并跳到下一个。你跳过的行不计入行数。这可能在你知道你已完成当前文件时很有用——例如，如果每个文件都包含按顺序排列的单词，而你正在寻找特定的单词。如果你已经通过了单词在排序顺序中的位置，你可以安全地跳到下一个文件。

函数 `fileinput.close` 关闭整个文件链并结束迭代。

以下是一个使用 `fileinput` 的示例。假设你编写了一个 Python 脚本，并且你想给行编号。因为你希望程序在完成这项工作后继续工作，你必须将行号添加到每行的右侧注释中。为了对齐，你可以使用字符串格式化。让我们允许每个程序行最多有 40 个字符，并在之后添加注释。列表 10-6 中的程序展示了使用 `fileinput` 和 `inplace` 参数以简单方式完成此操作的方法。

```
