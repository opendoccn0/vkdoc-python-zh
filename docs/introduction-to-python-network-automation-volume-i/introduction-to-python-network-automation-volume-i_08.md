# 仅从 show version 输出中匹配 Cisco Catalyst 型号。
rtr_model = re.findall(r'C\d{4}[^\s]+', read_file)
print(rtr_model)
router_model = rtr_model[0]
print(router_model)
jdoe@u22s1:~/ex_regex$ python3 ex9.4_sh_ver.py
['C8300-1N1S-6T']
C8300-1N1S-6T
清单 9-4
在 Linux 上编写正则表达式的 Python 代码

正则表达式分解：`r'C\d{4}[^\s]+'`

| `r` | 添加 `r` 前缀，将反斜杠视为字面字符，而非转义序列。 |
| `C` | 字面匹配字符 `C`。 |
| `\d{4}` | `\d` 是匹配任意数字（0-9）的简写，`{4}` 指定应精确匹配四个连续数字。 |
| `[^\s]+` | `[^\s]` 匹配任何非空白字符。方括号内的 `^` 对字符类取反，因此匹配除空白外的任何字符。`+` 号表示前面的字符类（`[^\s]`）应匹配一次或多次。 |

### 方法 3：利用互联网学习正则表达式

学习正则表达式最有效的方法之一，是使用网页浏览器访问互联网上的正则表达式内容和资源。许多网站提供免费的正则表达式练习。有些网站可能偏爱某种编程语言，但请尽量寻找与编程语言无关的平台，并进行更多练习。当你对正则表达式有了信心后，就可以开始使用前面提到的前两种 Python `re` 方法。使用 Python 的 `re` 模块进行练习至关重要，因为这是你在 Python 中使用正则表达式的方式。一个特别有价值的正则表达式练习平台是 `regex101`（[`https://regex101.com/`](https://regex101.com/)），如图 9-5 所示。

![](img/492721_2_En_9_Fig5_HTML.jpg)

一张 Google Chrome 窗口的截图，打开了正则表达式页面。其中包含正则表达式数据、几行测试字符串、解释、匹配信息和快速参考。

图 9-5

正则表达式练习网站

如果你经常奔波在外但仍想练习正则表达式，可以在你的 Android 或 Apple iOS 设备上方便地进行。有专门的移动应用程序——例如 Android 设备的 RegexH 和 iOS 设备的 RegEx Lab——旨在帮助用户直接在各自的移动平台上练习和试验正则表达式。这些应用程序为用户提供了一种友好的方式，以增强他们对正则表达式的了解、进行测试并在移动中磨练技能。无论你使用的是装有 RegexH 的 Android 设备还是装有 RegEx Lab 的 iOS 设备，你都有机会通过这些应用程序提供的交互功能深入研究正则表达式、进行测试并提高熟练度。

要开始使用，只需将 RegexH（适用于 Android 手机）或 RegEx Lab（适用于 iOS 设备）或类似的替代应用下载到你的移动设备上。这些应用程序提供了一种便捷的方式，用于快速、随时随地进行正则表达式练习，让你随时随地都能与正则表达式互动，如图 9-6 所示。

![](img/492721_2_En_9_Fig6_HTML.jpg)

一张移动屏幕的截图，显示了 Regex H 页面，其中有用于输入正则表达式和文本的输入框。下方有一系列信息，其中文本 C 8300 1 N 1 S 6 T 被高亮显示。

图 9-6

Android 正则表达式应用示例

## 正则表达式操作：基础

正则表达式使用元字符来匹配静态或动态数据字符串。“元”（meta）一词源自拉丁语（希腊语），意为超越、之后或背后。当在编程语言中使用时，元字符具有与其字面表示不同的特殊含义，本质上充当了具有隐藏含义的字符。Python 中使用的元字符包括以下集合：

```
.  ^  $  *  +  ?  \  |  ( )  [ ]  { }
```

这些元字符中的每一个，在正则表达式中使用时，都带有特定的特殊含义。最后六个字符成对出现，因此在正则表达式中括号必须成对使用。让我们从最简单的正则表达式开始，逐步建立你的理解。此外，如果你想将这些字符表示为单个的字面字符，可以将元字符括在方括号（`[ ]`）中，或使用反斜杠（`\`）对其进行转义。但是，需要特别注意元字符 `^`（称为脱字符）。这个字符不能直接使用方括号方法进行匹配，你还必须在方括号内使用转义反斜杠。详情请参考表 9-1。

表 9-1

正则表达式元字符

| 元字符 | 术语 | 使用 \ 转义 | 使用 [ ] 字面匹配 |
| --- | --- | --- | --- |
| `.` | 点号 | `\.` | `[.]` |
| `^` | 脱字符 | `\^` | `[\^]` |
| `$` | 美元符 | `\$` | `[$]` |
| `*` | 星号 | `\*` | `[*]` |
| `+` | 加号 | `\+` | `[+]` |
| `?` | 问号 | `\?` | `[?]` |
| `\` | 反斜杠 | \\ | `[\\]` |
| `&#124;` | 管道符 | \&#124; | `[&#124;]` |
| `( )` | 圆括号 | \( \) | `[(] [)]` |
| `[ ]` | 方括号 | \[ \] | `[[][]]` |
| `{ }` | 花括号 | \{ \} | `[{] [}]` |

要使用 `^` 和 `\` 的字面匹配方法，你可以在方括号内附加一个反斜杠，如 `\^` 和 `\\`。打开你的 Python 解释器了解更多，如清单 9-5 所示。

```
>>> import re
>>> expr = " . ^ $ * + ? \ | ( ) [ ] { }"
>>> re.search(r'[\^]', expr)

>>> re.search(r'[\\]', expr)

清单 9-5
使用方括号 ([ ]) 匹配元字符 ^ 和 \
```

提示

**通过 Python 解释器进行交互式学习**

与之前所有章节一样，为了全面理解正则表达式的概念，建议你打开 Python 解释器，并输入每个清单中以粗体标记的内容。这包括三个大于号（`>>>`）之后的所有内容。

当 `^` 或 `\` 在方括号集合内使用时，有必要在这些元字符前加上一个转义反斜杠。此要求有特定目的。在方括号内，`^` 用于对其后紧跟的字符取反。为了更好地理解，请将清单 9-6 中提供的代码输入到你的 Python 解释器中并仔细研究。`[^a]` 表示匹配除 `a` 之外的所有字符。在清单 9-6 中，观察发现除了字母 `a` 之外，所有字符都被匹配了。

```
>>> import re
>>> re.findall('[^a]', 'abracadabra')
['b', 'r', 'c', 'd', 'b', 'r']
清单 9-6
[^a] 的含义
```

放置在括号 `[]` 内的反斜杠会带来一个小问题，因为正则表达式会将反斜杠解释为对右方括号 `]` 本身的取反字符。因此，要对反斜杠取反，你需要添加一个额外的反斜杠。请看清单 9-7，其中使用了一个反斜杠来同时匹配反斜杠和右方括号 `]`。

```
>>> import re
>>> re.search(r"[\\]", r"match \ or ]")

>>> re.search(r"[\]]", r'match \ or ]')

清单 9-7
[\]] 的含义
```

### 字符类 ([ ])



让我们从学习第一个元字符开始，即**字符类元字符**。通常，使用字符类构建的正则表达式定义在左方括号（`[`）和右方括号（`]`）之间。字符类允许包含方括号 `[ ]` 内的所有字符。

例如，像 `[aei]` 这样的正则表达式将匹配元音字母 a、e 或 i 中的任意一个。让我们考虑一些与警报相关的真实单词：ding、buzz、beep、clang。

| 正则表达式 | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `[aei]` | ding | d**i**ng | 精确匹配字符 *i*（区分大小写）。 |
| buzz | buzz | 无匹配；*buzz* 不包含 *a*、*e* 或 *i* |
| beep | b**ee**p | 匹配字符 *e* 两次。 |
| clang | cl**a**ng | 精确匹配字符 *a*。 |

当连字符（`-`）与字母或数字一起在方括号内使用时，它作为表示范围的简写。例如，`[a-z]` 包含所有小写字母，而 `[A-Z]` 包含从 A 到 Z 的所有大写字母。正如你可能已经推断出的，要包含所有大小写字母，正则表达式变为 `[a-zA-Z]`。你也可以使用正则表达式 `[[:alpha:``]]` 代替 `[a-zA-Z]`，尽管 `[a-zA-Z]` 更常用。

一个用于匹配 0 到 9 之间单个数字的常见正则表达式是 `[0-9]`，它表示从 0 到 9 的范围，本质上就是 `[0 1 2 3 4 5 6 7 8 9]`。此外，要捕获使用十六进制数的 MAC 地址，你可以使用 `[0-9a-fA-F]`，它包含所有整数以及从 a 到 f 或 A 到 F 的大小写字母。在正则表达式中，大小写很重要，你稍后会看到这一点，但若要忽略大小写，你可以在搜索表达式中附加 `re.IGNORECASE`。

几乎任何有效字符都可以在方括号 `[ ]` 内使用，唯一的例外是脱字符（`^`）符号（`^` 元字符）。当 `^` 在方括号内使用时，它会对表达式取反，实际上表示“非”。例如，如果你想创建一个排除所有整数的表达式，你可以使用 `[⁰-9]`。类似地，要避免匹配大写字母，你可以使用 `[^A-Z]`。

对于像 `[0-9]` 和 `[a-zA-Z]` 这样常用的正则表达式，有一些特定的简写表达式可以节省你的时间并提高正则表达式的可读性。这些内容在此列表供你参考：

| 正则表达式 | 可互换的表达式 | 说明 | 示例 |
| --- | --- | --- | --- |
| `\d` | `[0-9]` | 匹配从 0 到 9 的整数。 | `import re``re.findall(r'\d', 'Match 123 and 456')`输出：`['1', '2', '3', '4', '5', '6']` |
| `\D` | `[⁰-9]` | 匹配除整数外的所有字符。 | `import re``re.findall(r'\D', 'Match 123 and 456')`输出：`['M', 'a', 't', 'c', 'h', ' ', ' ', 'a', 'n', 'd', ' ']` |
| `\s` | `[ \t\n\r\f\v]` | 匹配所有类型的空白字符。包含空白。 | `import re``re.findall(r'\s', 'Match\twhite spaces\nand\rnewline\fand\vvertical tab')`输出：`['\t', ' ', '\n', '\r', '\x0c', '\x0b', ' ']` |
| `\S` | `[^ \t\n\r\f\v]` | 匹配除空白字符外的所有字符。 | `import re``re.findall(r'\S', 'Match\twhite spaces\nand\rnewline\fand\vvertical tab')`输出：`['M', 'a', 't', 'c', 'h', 'w', 'h', 'i', 't', 'e', 's', 'p', 'a', 'c', 'e', 's', 'a', 'n', 'd', 'n', 'e', 'w', 'l', 'i', 'n', 'e', 'a', 'n', 'd', 'v', 'e', 'r', 't', 'i', 'c', 'a', 'l', 't', 'a', 'b']` |
| `\w` | `[a-zA-Z0-9]` | 匹配所有字母数字字符。 | `import re``re.findall(r'\w', 'Match 123 and $pecial characters')`输出：`['M', 'a', 't', 'c', 'h', '1', '2', '3', 'a', 'n', 'd', 'p', 'e', 'c', 'i', 'a', 'l', 'c', 'h', 'a', 'r', 'a', 'c', 't', 'e', 'r', 's']` |
| `\W` | `[^a-zA-Z0-9]` | 不匹配字母数字字符。匹配所有符号，例如 `% # @`。 | `import re``re.findall(r'\W', 'Match 123 and $pecial characters')``输出：``[' ', ' ', ' ', '$', ' ']` |

在编程世界中，反斜杠（`\`）通常用于否定其后表达式的含义。例如，`d` 是字母表中的一个字母，但当它与反斜杠结合成为 `\d` 时，它就具有了不同的含义。此外，带有大写字母的反斜杠表达式总是与其小写版本的含义相反。

### 点号（.）：匹配单个字符

正则表达式 `.`（点号）匹配除换行符（如 `\n`）之外的任何单个字符。有趣的是，正则表达式提供了一种包含 `\n` 的方法，你将在后面的示例中看到。通过使用 `re.DOTALL` 选项，`.`（点号）也可以匹配换行符 `\n`。

研究以下正则表达式示例。

| 正则表达式 | 说明 |
| --- | --- |
| `d.g` | 匹配 `d`，然后匹配任意单个字符，然后匹配字母 `g`*。*（例如，dog、dig 和 dug 将被匹配。） |

指定的任何字符都必须匹配。例如，字母 `d` 必须在第一个位置匹配，字母 `g` 必须在第三个位置匹配。中间的字符可以匹配除换行符 `\n` 之外的任何字符。

| 正则表达式 | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `d.g` | dog | d**o**g | 匹配所有字符 *d*、*o* 和 *g*。 |
| d%g | d**%**g | 匹配所有字符 *d*、% 符号和 *g*。 |
| d\ng | 无 | 不匹配，*n* 被忽略且不匹配。*d* 和 *g* 被匹配，但 *n* 被忽略，因此 *d\ng* 不匹配。 |

如果点号字符位于方括号 `[ ]` 之间呢？

| 正则表达式 | 说明 |
| --- | --- |
| `d[.]g` | 括号之间的点号字符取其字面含义，即一个单独的点号（.）。因此，它只会匹配 d.g，而不会匹配 dog 或 d%g。 |

## 星号（*）：重复

让我们快速浏览一下这个，看看下面的正则表达式。

| 正则表达式 | 说明 |
| --- | --- |
| `zo*m` | 如果星号前面的字符出现零次、一次或多次，则匹配。匹配前面的表达式。在这种情况下，是字母 *o*。 |



元字符 `*` 表示重复，可以匹配前一个表达式零次、一次或几乎无限次。当尝试匹配不可预测的出现次数时，`*` 特别有用，因为某个字符可能出现也可能不出现，从而允许灵活匹配。最常用的正则表达式之一是 `.*`；这种点号后跟星号的组合可以匹配任意长度的任意字符。

以下所有示例均能被 `*` 元字符匹配。

| 正则表达式 | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `zo*m` | zm | zm | 匹配 *o* 零次。即使没有 *o*，zm 也能被匹配。 |
| zom | zom | 匹配 *o* 一次。 |
| zoom | zoom | 匹配中间的 *oo*。 |

## 加号 (+)：重复

加号 (`+`) 是另一个与重复相关的元字符。它与星号 (`*`) 类似，但略有不同，因为零次不被视为匹配。使用 `+` 元字符时，必须至少匹配一个字符。我们再次使用相同的字符进行说明。

| 正则表达式 | 说明 |
| --- | --- |
| `zo+m` | 匹配字母 *o*（如果出现一次或多次）。 |

`+` 元字符匹配某些单词。

| 正则表达式 | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `zo+m` | zm | 无 | 中间没有 o，因此不匹配。 |
| zom | zom | 匹配 *z*、*o* 和 *m*。 |
| zoom | zoom | 匹配 *z*、*oo* 和 *m*。 |

## {m, n}：重复

使用元字符 `{m, n}`，你可以匹配重复的次数。字母 `m` 是匹配计数的起始值，`n` 是匹配计数的结束值。例如，`o{1, 3}` 表示匹配字符 *o* 一至三次。另一个例子是 `o{3, }`，表示前置字符 *o* 的重复必须至少匹配三次或更多。再比如 `o{, 3}`，它将匹配相同的字符 *o* 最多三次。因此，正则表达式 `{0,}` 等同于 `+`，而 `{1,}` 等同于 `*`。我们先通过一些示例来学习 `{m, n}`。

### {m}

参考字母或 `m` 是匹配前置字符所需的确切重复次数。看一个简单的例子和说明。

| 正则表达式 | 说明 |
| --- | --- |
| `Zo{1}e` | 匹配第一个字母 *Z*，然后匹配字母 *o* `m` 次（m=1），此处仅一次，最后匹配字母 *e*。因此，预期的匹配字母是 Zoe。注意，正则表达式是区分大小写的。 |

让我们看更多示例来帮助理解。如果你能边看书边在电脑键盘上输入这些内容，你会学到更多。

| 正则表达式 {m} | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `o{2}` | oo | oo | 匹配字符 *oo*。 |
| zoo | zoo | 匹配字符 *oo*。 |
| boom | boom | 匹配字符 *oo*。 |
| `zo{2}m` | zm | 无 | 缺少 *oo*，因此不匹配。 |
| zom | 无 | 缺少 *oo*，因此不匹配。 |
| zoom | zoom | 匹配字符 *z*、*oo* 和 *m*。 |

### {m, n}

第一个参考数字 `m` 是最小重复次数，第二个参考数字 `n` 是最大重复次数。首先，简单说明 `{m, n}` 的工作原理。

| 正则表达式 | 说明 | 示例 |
| --- | --- | --- |
| `o{2, 5}` | 匹配字符 *oo*、*ooo*、*oooo* 或 *ooooo*。匹配字母 *o* 出现二到五次。 | **import re****x = 'zooooom'****re.findall(r'o{2,5}', x)**`输出:``['ooooo']`**import re****t = "Look at the balloons: o, oo, ooo, oooo, ooooo"****re.findall(r'o{2,5}', t)**`输出:``['oo', 'oo', 'oo', 'ooo', 'oooo', 'ooooo']` |

现在让我们看一些简单的例子。

| 正则表达式 {m, n} | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `zo{1,3}m` | zm | 无 | 不匹配，*o* 匹配了 0 次。 |
| zoom | zoom | 匹配 *z*、*oo* 和 *m*。 |
| zoooom | 无 | 不匹配，多了一个 o。 |

### ?（问号：重复）

元字符 `?` 与 `{0, 1}` 含义相同，可以互换使用。再次使用一个简单的例子，进一步说明 `?` 在正则表达式中的工作方式。

| 正则表达式 | 说明 |
| --- | --- |
| `Zoe?` | 匹配 *Zo* 或 *Zoe*。问号前的字符 *e* 变为可选。因此，即使字符串是 Zo，正则表达式仍会匹配该单词。这可以写成 `Zoe{0, 1}`。 |

使用与之前相同的例子来更好地理解 `?`。

| 正则表达式 ? | 单词（字符串） | 匹配结果 | 说明 |
| --- | --- | --- | --- |
| `zo?m` | zm | zm | 匹配 z 和 m。字母 *o* 是可选的，因此不必匹配。 |
| zom | zom | 匹配 *z*、*o* 和 *m*。 |
| zoom | 无 | 不匹配，因为只期望一个 *o*。 |

如前所述，`*`、`+` 和 `?` 元字符可以被 `{m, n}` 方法替代，但使用 `*`、`+` 和 `?` 能使正则表达式更易于阅读和理解，因此只要可能，尽量使用 `*`、`+` 和 `?` 而不是 `{m, n}` 格式。

## Python 的 re 模块

如前所述，Python 通过一个名为 `re`（Regular Expression 的缩写）的标准模块提供对正则表达式的内置支持。当你在操作系统上安装 Python 时，该模块作为标准 Python 库的一部分预装。当你开始使用 Python `re` 模块时，了解使用该模块编写 Python 代码时可以使用的不同风格非常重要。你可以灵活地保持脚本结构简单、标准或结构化。

在简单风格中，你可以用一行代码表达正则表达式，如表 9-2 中的示例所示。使用标准风格时，无需使用 `re.compile` 语句，但你可以通过分隔字符串和正则表达式语句来提高代码的可读性。对于那些追求代码更高一致性的人来说，可以采用编译器风格，使用 `re.compile` 语句。这些编码风格中的任何一种都能产生预期的结果，但值得注意的是，使用 `re.compile` 语句具有明显的优势。它为你的代码提供了更多的控制和结构，从而使代码外观更加一致和风格化。

表 9-2

在 Python 中使用 re 模块的不同方式

| 风格 | 示例 |
| --- | --- |
| 简单 | `>>>` **import re**`>>>` **m = re.findall(r'\dx\d{4}', "Configuration register is 0x2102")** `# re.findall 返回一个字符串列表``>>>` **print(m[0])** `# 输出列表的第一个元素`**0x2102** |
| 标准 | `>>>` **import re**`>>>` **expr = "Configuration register is 0x2102"** `# expr 代表表达式``>>>` **m = re.findall(r'\dx\d{4}', expr)** `# m 代表匹配结果``>>>` **print(m[0])****0x2102** |
| 编译器 | `>>>` **import re**`>>>` **expr = "Configuration register is 0x2102"** `# expr 代表表达式``>>>` **p = re.compile(r'\dx\d{4}')** `# p 代表模式``>>>` **m = p.findall(expr)** `# m 代表匹配结果``>>>` **print(m[0])****0x2102** |

*注意：思科设备中的 "Configuration register is 0x2102" 表示它们将使用存储在 NVRAM 中的启动配置以 9600 bps 控制台速度启动。另一方面，"Configuration register 0x2142" 表示设备在不使用启动配置的情况下启动，便于密码恢复。*



让我们通过检查每个示例（使用 Cisco IOS 寄存器字符串 `"Configuration register is 0x2102"`）来快速比较这三种风格。正则表达式 `\dx\d{4}` 用于匹配文本中的模式。它匹配一个数字（`\d`），然后匹配字面量 `x`，然后根据 `\d{4}` 精确匹配四个数字。所有三个示例都会产生相同的结果——`0x2102`——但会以三种不同的风格编写。在你的 Python 解释器上尝试每个示例。

在 Python 中，字符串字面量前的 `r` 前缀表示“原始”字符串字面量。原始字符串字面量将反斜杠（`\`）视为字面字符，而不是将其解释为转义字符。使用原始字符串字面量（`r'...'`）可以确保反斜杠不会被 Python 解释，而是直接传递给正则表达式引擎，使其能够按预期解释 `\d`，表示一个数字。简而言之，在 Python 中使用正则表达式时，使用原始字符串字面量（`r'...'`）是一种良好的实践，可以确保正则表达式引擎正确解释特殊字符。

在第三种编译风格中，你为编译语句指定一个单独的变量 `p`，其中包含用于匹配所需的正则表达式。随后，使用变量 `m` 来执行匹配函数，并使用 `expr` 和 `p` 作为变量。如果你预计会使用编译后的正则表达式超过两次，那么采用这种方法比更简单的方法更有优势。需要注意的是，Python 允许使用快捷方式，这可能会减少代码长度，但会牺牲结构和风格。相反，使用更多行代码可以提供更好的控制和结构，尽管代价是需要编写额外的行来实现相同的结果。在我看来，在这种情况下没有绝对的对错；选择主要取决于你的风格和偏好。

## Python re 字符串方法

接下来需要学习四种基本类型的正则表达式搜索方法。首先，你将简要探索这些方法，然后通过在 Python 解释器中进行实际练习来巩固你的理解。请参考表 9-3。

表 9-3

re 字符串方法

| 方法 | 说明 |
| --- | --- |
| `re.match()` | **在第一行搜索正则表达式模式**并返回匹配对象。（仅限于第一行。）如果未找到匹配，则返回 `None`。 |
| `re.search()` | 搜索正则表达式模式并**返回第一个匹配项**。与 `re.match()` 不同，此方法检查所有行。如果未找到匹配，则返回 `None`。 |
| `re.findall()` | 搜索正则表达式模式并**匹配所有出现**。与 `re.match()` 或 `re.search()` 不同，此方法**将字符串中所有不重叠的模式匹配作为字符串列表返回。** |
| `re.finditer()` | **搜索正则表达式模式并返回一个迭代器，该迭代器生成字符串 `re` 模式中所有不重叠匹配的** `MatchObject` **实例。** |

### re.match( )

清单 9-8、9-9 和 9-10 在使用 `re.match()` 方法时，通过三种不同的编码风格产生了相同的匹配结果。分析它们的方法。在编程中，多条路径可以通向同一个目标。

```
>>> import re
>>> expr = '0x2142 Configuration register is 0x2102'
>>> p = re.compile(r'\d\w\d{4}')
>>> m = p.match(expr)
>>> print(m)

清单 9-10
re.match() 方法 3
```

```
>>> import re
>>> expr = '0x2142 Configuration register is 0x2102'
>>> re.match(r'\d\w\d{4}', expr)

清单 9-9
re.match() 方法 2
```

```
>>> import re
>>> re.match(r'\d\w\d{4}', '0x2142 Configuration register is 0x2102')

清单 9-8
re.match() 方法 1
```

让我们再做一次 `re` 匹配练习。在清单 9-11 中，返回的匹配对象带有 span，指示匹配字符串的起始和结束位置。相反，在清单 9-12 中，当未找到匹配对象时，返回值为 `None`。在 Python 中，`None` 的作用类似于其他编程语言中的 `null`，表示未找到匹配。

```
>>> import re
>>> p = re.compile('[a-z]+')
>>> expr = "5 regular expressions"
>>> m = p.match(expr)
>>> print(m)
None
清单 9-12
re.match() 练习 2
```

```
>>> import re
>>> p = re.compile('[a-z]+')
>>> expr = "five regular expressions"
>>> m = p.match(expr)
>>> print(m)

清单 9-11
re.match() 练习 1
```

前面的清单对于塑造你的 Python 正则表达式脚本流程结构至关重要。观察返回值后，一个建议是以以下格式构建你的 Python `re` 脚本，确保仅在找到匹配时脚本才继续执行，否则打印 `"Match not found"`：

| 第 9 章推荐的正则表达式脚本格式 |
| **import re** `# 导入 're' 模块`**p = re.compile("在此处输入正则表达式")** `# 编译一个模式` **p**`，'p' 代表 pattern`**expr = '在此处输入要搜索的字符串'** `# 数据或表达式` **expr**`，'expr' 代表 expression`**m = p.match(expr)** `# 使用模式进行匹配` **m**`，'m' 代表 match`**if m:** `# 仅在找到匹配时执行`    **print('找到匹配: ', m.group())****else:**    **print('未找到匹配')** |

### re.search( )

如前所示，你可以使用 `re.search()` 方法执行匹配操作，在清单 9-13 中，当正则表达式匹配目标字符串并返回第一个匹配对象时，返回的结果与 `re.match()` 相同。正则表达式 `[a-z]+` 匹配一个或多个范围在 a 到 z 之间的小写字母。但是，在这种情况下，它只会匹配字符串 `'five'`，因为你正在使用 `re.search()` 方法。

```
>>> import re # 导入 're' 模块
>>> p = re.compile('[a-z]+') # 使用 re.compile 方法编写你的正则表达式
>>> expr = "five regular expressions" # 添加你想要执行搜索的字符串
>>> m = p.search(expr) # 使用 re.search() 匹配第一个项目
>>> print(m)

>>> print(m[0])
five
清单 9-13
re.search() 练习 1
```

让我们将此代码应用于一个实际示例，如下所示：

```
>>> import re
>>> p = re.compile(r"(\S+) (\d) (\S+) (\S+) (\w)")
>>> arp = "33.33.33.1 0 b3:a9:5a:ff:c8:35 VLAN#33 L"
>>> m = p.search(arp)
>>> m.group()
'33.33.33.1 0 b3:a9:5a:ff:c8:35 VLAN#33 L'
>>> m.group(1)
'33.33.33.1'
>>> m.group(2)
'0'
>>> m.group(3)
'b3:a9:5a:ff:c8:35'
>>> m.group(4)
'VLAN#33'
>>> m.group(5)
'L'
```

另一方面，在清单 9-14 中，与清单 9-12 中的 `re.match()` 方法不同，`re.search()` 方法的正则表达式跳过了数字 5，移动到下一个匹配项，并返回匹配的字符串 `'regular'`。因此，**`match()` 方法通常用于从字符串开头搜索时，而 `search()` 方法可用于通过搜索整个字符串来查找第一个实例。**

```
>>> import re
>>> p = re.compile('[a-z]+') # 模式
>>> expr = "5 regular expressions" # 表达式
>>> m = p.search(expr) # 匹配
>>> print(m)

清单 9-14
re.search() 练习 2
```

### re.findall( )

这次，让我们练习使用 `findall()` 方法，并使用相同的正则表达式模式。在 Python 解释器控制台中输入每一行，以获得更多实践经验。与前两种方法不同，`findall()` 方法将匹配的对象作为列表返回。在清单 9-15 中，每个单词都已作为单独的字符串以列表形式返回。



```
>>> import re
>>> p = re.compile('[a-z]+')
>>> expr = "five regular expressions"
>>> m = p.findall(expr)
>>> print(m)
['five', 'regular', 'expression']
代码清单 9-15
re.findall() 练习 1
```

在代码清单 9-16 中，`findall()` 匹配所有满足正则表达式条件的字符串，但忽略了数字 5。该方法会尝试匹配并以列表形式返回所有匹配到的对象。

```
>>> import re
>>> p = re.compile('[a-z]+')
>>> expr = "5 regular expressions"
>>> m = p.findall(expr)
>>> print(m)
['regular', 'expression']
代码清单 9-16
re.findall() 练习 2
```

### re.finditer( )

下一个练习聚焦于 `finditer()` 方法。和之前一样，输入代码并通过练习进行实践（参考代码清单 9-17 和 9-18）。`finditer()` 方法返回的结果与 `findall()` 方法类似，但它为字符串中所有不重叠的正则表达式模式匹配提供了一个迭代器。虽然它可以是文本处理的一个强大工具，但 `finditer()` 方法的使用场景相当有限。

```
>>> import re
>>> p = re.compile('[a-z]+')
>>> expr = "5 regular expression"
>>> m = p.finditer(expr)
>>> print(m)

>>> for r in m: print(r) # 单行循环语句虽然简洁，但可能令人困惑。
...

代码清单 9-18
re.finditer() 练习 2
```

```
>>> import re
>>> p = re.compile('[a-z]+')
>>> expr = "five regular expressions"
>>> m = p.finditer(expr)
>>> print(m)

>>> for r in m:
...     print(r) # 别忘了在 print 语句前添加四个空格
...

代码清单 9-17
re.finditer() 练习 1
```

## 匹配对象方法

之前，你观察到了使用 `match` 和 `search` 方法进行正则表达式匹配后返回的对象。然而，关于匹配到的字符串及其具体工作方式，仍存在一些问题。为了更好地理解这些返回对象的属性，在执行 `match` 和 `search` 方法之后，你可以依靠匹配对象方法来寻找问题的答案。首先，让我们快速学习一下表 9-4 中的 `re` 匹配对象方法。

表 9-4

re 匹配对象方法

| 匹配方法 | 说明 |
| --- | --- |
| `group()` | 返回匹配到的字符串。 |
| `start()` | 返回匹配到的字符串的起始位置。 |
| `end()` | 返回匹配到的字符串的结束位置。 |
| `span()` | 以元组格式返回匹配到的字符串的起始和结束位置。 |

现在你对可用的匹配对象方法有了一定了解，让我们通过练习来学习这些方法，以验证返回的对象。在第一个涉及 match 方法的练习中，你将分别使用 group、start、end 和 span 匹配方法来访问匹配对象的属性。你将继续使用推荐的 `re` 格式，以使学习更有条理。为了充分利用这个练习，请将代码清单 9-19 中提供的 Python 代码行输入到解释器中，并交互式地检查结果。

```
>>> import re
>>> p = re.compile('[a-z]+') # 模式
>>> expr = "automation" # 表达式
>>> m = p.match(expr) # 匹配
>>> print(m)

>>> m.group()
'automation'
>>> m.start() # 第一个匹配位置是 0，Python 中索引从 0 开始

>>> m.end() # 该对象（单词）有 10 个字符（索引 0-9），因此结束位置是 10（或 n-1）

>>> m.span() # span 会显示匹配对象的起始和结束位置
(0, 10)
代码清单 9-19
re.match()
```

在代码清单 9-20 演示的 search 匹配方法中，如果你想确定匹配对象在内存中的精确位置，可以使用不带末尾圆括号的 `group`、`start`、`end` 和 `span`。不过，主要关注点应放在 `group()`、`start()`、`end()` 和 `span()` 方法的结果上，以访问匹配对象的属性。

```
>>> import re
>>> p = re.compile('[a-z]+') # 编译以匹配字母 'a-z'
>>> expr = "5 regular expressions"
>>> m = p.search(expr)
>>> print(m)

>>> m.group # 使用不带括号的方法来显示属性

>>> m.group() # group 匹配第一个对象 'regular'
'regular'
>>> m.start() # 'regular' 中的起始 'r' 索引为 2

>>> m.end() # 'regular' 中的结束 'r' 索引为 9

>>> m.span # 使用不带括号的方法来显示属性

>>> m.span() # 要以友好的格式查看属性，请添加圆括号
(2, 9)
代码清单 9-20
re.search()
```

## 编译选项

在编译正则表达式时，你可以选择在表达式中包含特定的修饰符。首先，让我们快速概览一下这些选项。使用这些正则表达式选项时，你可以使用完整的描述性选项名称，如 `re.DOTALL`、`re.IGNORECASE`、`re.MULTILINE` 和 `re.VERBOSE`，或者选择它们的缩写形式，如 `re.S`、`re.I`、`re.M` 和 `re.X`。更多详情请参考表 9-5。

表 9-5

re 编译选项

| 选项 | 缩写 | 说明 |
| --- | --- | --- |
| `DOTALL` | **S** | 匹配任何字符，包括换行符 `\n`。 |
| `IGNORECASE` | **I** | 使正则表达式不区分大小写或忽略大小写。所有主流正则表达式引擎默认区分大小写；`I` 模式禁用大小写敏感性。 |
| `MULTILINE` | **M** | `^` 和 `$` 将匹配行的开头和结尾，而不是整个字符串。它使正则表达式引擎能够处理由多行组成的输入字符串。 |
| `VERBOSE` | **X** | 允许使用详细模式。空白字符将被忽略。空格、制表符和回车符不会作为空格、制表符和回车符进行匹配。 |

如果你已经查看了此表并准备好进行实践学习，请记住“不劳无获”这句话。继续将以下练习输入到 Python 解释器中，以便从提供的示例中获得宝贵的见解。

### re.DOTALL (re.S)

`DOTALL` 选项用于在匹配字符串中包含换行符。现在让我们看看 `DOTALL` 选项在实际场景中是如何运作的。你可以参考代码清单 9-21 和 9-22 以进一步了解其实际应用。

```
>>> import re
>>> expr = 'a\nb' # 表达式
>>> p = re.compile('a.b') # 模式
>>> m = p.match(expr) # 匹配
>>> print(m)
None # 由于使用了换行符 '\n'，未找到匹配
代码清单 9-21
未使用 re.DOTALL()
```

在代码清单 9-21 中，`\n` 字符字面意思表示换行，因此仅凭正则表达式 `'a.b'` 无法匹配 `'a\nb'`。

```
>>> import re
>>> expr = 'a\nb' # 定义一个包含换行符的字符串。
>>> p = re.compile('a.b', re.DOTALL) # 使用 DOTALL 选项编译正则表达式。
>>> m = p.match(expr) # 尝试匹配该表达式。
>>> m
 # 匹配对象成功捕获了 'a\nb'。
>>> print(m[0]) # 打印匹配到的子字符串，其中包含换行符。
a
b
代码清单 9-22
re.DOTALL()
```



在清单 9-22 中，当你使用 `re.DOTALL` 激活 `DOTALL` 选项时，可以清楚地看到，即使是 `\n` 字符也被视为匹配字符串的一部分。通常，你不会直接使用 `DOTALL` 选项来匹配换行符。相反，它主要用于匹配跨越多行的字符串，同时忽略其中的换行符。我相信你已经开始理解这一点，并且你在正则表达式方面的专业知识正在逐步形成。

### re.IGNORECASE (re.I)

当 `IGNORECASE` 选项被激活时，它会使正则表达式不区分大小写。这意味着无论字母是大写还是小写，都会被匹配。为了实际理解 `re.IGNORECASE`（或 `re.I`）的工作原理，让我们做一些练习。请参考清单 9-23 中的演示。

```
>>> import re
>>> expr1 = 'automation'
>>> expr2 = 'Automation'
>>> expr3 = 'AUTOMATION'
>>> p = re.compile('[a-z]+', re.IGNORECASE)
>>> m1 = p.match(expr1)
>>> print(m1)

>>> m2 = p.match(expr2)
>>> print(m2)

>>> m3 = p.match(expr3)
>>> print(m3)

清单 9-23
re.IGNORECASE()
```

让我们将这个代码应用到一个简单的网络示例中。仅使用 `re.IGNORECASE` 提取接口信息。

```
import re
log_data = """
ERROR: Interface Gi1/0/0 DOWN
Error encountered on interface gi1/0/1
WARNING: INTERFACE GI2/0/1 DOWN
"""
pattern = r'interface gi\d+/\d/\d?'
matches = re.findall(pattern, log_data, re.IGNORECASE)
print("接口名称的匹配结果:", matches)
输出:
接口名称的匹配结果: ['Interface Gi1/0/0', 'interface gi1/0/1', 'INTERFACE GI2/0/1']
```

一个练习就足以理解 `re.IGNORECASE` 或 `re.I` 的用法。在清单 9-23 中，相同的模式被使用了三次，以匹配三个不同表达式（字符串）中的模式。你使用了三种不同的大小写风格（全小写、首字母大写和全大写表达式）作为目标字符串。由于在正则表达式模式中激活了 `re.I` 选项，它成功匹配了所有三个字符串，无论它们的大小写如何。我相信你正在掌握这个概念，并且你在正则表达式方面的能力正在提高。

### re.MULTILINE (re.M)

接下来，让我们更仔细地了解 `re.MULTILINE`（或 `re.M`）选项如何与正则表达式元字符 `^` 和 `$` 结合使用。如前所述，`^` 元字符用于表示字符串的开头，而 `$` 用于表示字符串的结尾。简单来说，像 `^Network` 这样的正则表达式意味着第一个字符串必须以单词 `"network"` 开头，而 `automation$` 意味着最后一个字符串必须以单词 `"automation"` 结尾。同样，你可以通过实际操作来理解 `MULTILINE` 选项。请跟随清单 9-24 和 9-25 来掌握 `re.M` 字符串匹配。

```
>>> import re
>>> expr = '''Regular Engineers
... Regular Network Engineers
... Regular but not so Regular Engineers'''
>>> p = re.compile('^R\w+\S', re.MULTILINE) # 匹配每行开头以 'R' 开头，并在多个行中第一个非空白字符处结束
>>> m = p.findall(expr)
>>> print(m)
['Regular', 'Regular', 'Regular'] # 匹配了三行中的三个子字符串
清单 9-25
^ 和 re.MULTILINE()
```

```
>>> import re
>>> expr = '''Regular Engineers
... Regular Network Engineers
... Regular but not so regular Engineers'''
>>> p = re.compile('^R\w+\S') # 匹配字符串开头以 'R' 开头，并在第一个非空白字符处结束
>>> m = p.findall(expr)
>>> print(m)
['Regular'] # 仅匹配第一行中的第一个子字符串
清单 9-24
不使用 re.MULTILINE()
```

在两个提供的清单中，数据（表达式）由三行组成，每行都以单词“Regular”开头。每一行都以这个单词开头，正则表达式 `^R\w+\S` 旨在仅匹配第一个单词，该单词以大写 R 开头，后跟字母数字字符，直到第一个非空白字符（`\S`）。在清单 9-24 中，未启用 `re.MULTILINE` 选项，搜索操作仅匹配单词“Regular”的第一次出现。相反，在清单 9-25 中，激活了 `re.MULTILINE` 选项，搜索可以匹配输入多行中每一行开头的单词“Regular”。我相信这些信息对你有所启发，并且你在正则表达式方面的熟练程度正在提高。

提示

**从 GitHub 访问清单**

尽量多动手输入，并保持工作的准确性。如果你需要检查拼写错误，可以从我的 GitHub 下载本章中使用的练习。如有必要，你也可以选择复制并粘贴所需信息。

网址：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch09`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch09)

### re.VERBOSE (re.X)

本章介绍的大多数正则表达式示例，与生产就绪脚本中使用的正则表达式相比，都相对基础。现在，考虑清单 9-26 和 9-27 中给出的两个示例；尽管它们在外观上有所不同，但实际上是返回相同结果的相同脚本。该正则表达式旨在共同尝试匹配所有数字（包括逗号），然后将它们作为数字列表返回。

```
>>> import re
>>> expr = 'I was born in 2,009 and I am 15 years old. I started my primary school in 2,015'
>>> # 定义一个带有注释的正则表达式模式
>>> p = re.compile(r"""
... [1-9] # 匹配一个介于 1 到 9 之间的数字
... (?:\d{0,2}) # 匹配一个介于 0-9 的数字，重复 0 到 2 次
... (?:,\d{3})* # 匹配一个逗号，后跟 3 个数字，重复零次或多次
... (?:\.\d*[1-9])? # 匹配一个点，后跟数字（可选），以非零数字结尾（可选）
... | # 或者
... 0?\.\d*[1-9] # 匹配 0 一次或不匹配，然后一个点，后跟数字（可选），以非零数字结尾
... | # 或者
... 0 # 匹配单个 0
... """, re.VERBOSE)
>>> m = p.findall(expr)
>>> print(m)
['2,009', '15', '2,015']
清单 9-27
使用 re.VERBOSE
```

```
>>> import re
>>> expr = 'I was born in 2,009 and I am 15 years old. I started my primary school in 2,015'
>>> p = re.compile(r'1-9(?:,\d{3})*(?:\.\d*[1-9])?|0?\.\d*[1-9]|0')
>>> m = p.findall(expr)
>>> print(m)
['2,009', '15', '2,015']
清单 9-26
不使用 re.VERBOSE
```



对于正则表达式接触不多的 Python 新手来说，第一个例子中编译后的正则表达式 `(r'1-9(?:,\d{3})*(?:\.\d*[1-9])?|0?\.\d*[1-9]|0')` 可能看起来毫无意义。这个复杂的正则表达式旨在匹配与日期相关的数字，包括单独的数字以及带有千位分隔逗号的数字。第一个例子是你目前已经熟悉的写法。然而，第二个例子利用了 `re.VERBOSE` 选项，通过添加注释和说明来阐明正则表达式的工作原理，从而增强了可读性。虽然两个例子产生的结果相同，但后者显著提高了可读性，即使对于最初编写该正则表达式的人来说也是如此。借助 `re.VERBOSE`（或 `re.X`）选项，你可以揭开正则表达式的神秘面纱，并加入可选注释来增强其可理解性和可读性。希望这些信息能让你有所领悟，并且你掌握正则表达式的技能正在稳步提升。

## \：令人困惑的反斜杠字符

在 Python 中，反斜杠 `\` 赋予元字符特殊含义。它在 Python 字符串和最终处理你模式的正则表达式引擎中都充当转义字符。在 Python 正则表达式引擎中使用反斜杠有时会导致混淆，不清楚需要多少个转义字符才能精确匹配数据中的目标字符串。为了消除这种混淆，在 Python 中编译正则表达式时，**你可以在正则表达式之前立即添加 `r`（原始字符串表示法）。这有助于确保反斜杠被按字面意义处理，并且不需要额外的转义。**

让我们通过清单 9-28 和 9-29 中展示的两个例子来审视这个概念。在第一个例子中，没有使用原始字符串表示法，而第二个例子使用了它。在提供的代码中，使用了各种正则表达式来测试输入字符串 `'Our team \scored three goals\'`，该字符串包含转义字符（反斜杠）。目的是找出子字符串 `"\scored"` 的匹配项。

```
>>> import re
>>> expr = 'Our team \scored three goals\\'
>>> p1 = re.compile('\scored')
>>> p2 = re.compile('\\scored')
>>> p3 = re.compile('\\\scored')
>>> p4 = re.compile('\\\\scored')
>>> p5 = re.compile('\\\\\scored')
>>> print(p1.findall(expr))
[] # 无匹配，返回空列表
>>> print(p2.findall(expr))
[]
>>> print(p3.findall(expr))
['\\scored']
>>> print(p4.findall(expr))
['\\scored']
>>> print(p5.findall(expr))
[]
清单 9-28
未使用原始字符串表示法的反斜杠
```

需要记住的一个关键点是，在 Python 中使用正则表达式时，必须仔细管理反斜杠，考虑到它们在 Python 字符串和正则表达式模式中都充当转义字符。在许多情况下，选择原始字符串表示法（在正则表达式模式前添加 `r`）可以简化反斜杠的处理并增强模式的可读性。

在清单 9-29 中，包含三个反斜杠和四个反斜杠的编译后正则表达式都匹配并返回了相同的结果。这种情况可能令人困惑，让你不确定应该使用三个还是四个反斜杠才能成功匹配带有字面反斜杠字符的单词 `"\scored"`。

```
>>> import re
>>> expr = 'Our team \scored three goals\\'
>>> p1 = re.compile(r'\scored')
>>> p2 = re.compile(r'\\scored')
>>> p3 = re.compile(r'\\\scored')
>>> p4 = re.compile(r'\\\\scored')
>>> print(p1.findall(expr))
[] # 无匹配，返回空列表
>>> print(p2.findall(expr))
['\\scored']
>>> print(p3.findall(expr))
[]
>>> print(p4.findall(expr))
[]
清单 9-29
使用原始字符串表示法的反斜杠
```

清单 9-30 使用了原始字符串表示法 `r`，结果清楚地表明你需要使用两个反斜杠来匹配目标字符串 `"\scored"`。在原始字符串表示法中，使用一个、三个或四个反斜杠都无法成功匹配目标字符串。

```
>>> import re
>>> expr = 'Our team \scored three goals\\'
>>> p2 = re.compile(r'\\scored')
>>> m = p2.findall(expr)
>>> print(m)
['\\scored']
>>> n = m[0] # 将列表 m 的第一个元素赋值给变量 n。
>>> n
'\\scored'
>>> for x in n:
...     print(x, end=")
...
\scored
清单 9-30
使用原始字符串表示法的反斜杠
```

在清单 9-30 中，原始字符串匹配方法被有效使用。它匹配输入字符串中的两个反斜杠（`\\`），并将匹配到的字符串 `"\scored"` 作为列表返回。要将此列表中的特定项存储到变量中，你可以使用索引方法，如 `n = m[0]` 所示。这个过程不同于**类型转换**，类型转换是将一种数据类型转换为另一种。例如，考虑 `s = "123"`，它可以转换为 `n = int(x)`。这个转换将字符串 `'123'` 变成了数值 `123`。

## 正则表达式：简要回顾与更多内容

本节将快速回顾你目前所学的内容，然后探讨一些额外的元字符和正则表达式方法，例如分组、前瞻搜索和后顾搜索。如果你已经完成了每个清单中的练习，并且已经读到了本章的后半部分，那么你进步神速，已经成功了一半。我花了整整三个月才写完这一章，所以如果你能在一两周内消化这些信息，你做得比我好。在阅读本章时，让你的手指动起来（多动手实践）。

### 探索更多元字符

虽然我已经介绍了最常用的元字符，但还有几个你需要了解以加深理解。这些额外的元字符与本章前面讨论的元字符相比，表现出略微不同的行为。你已经学习了像 `+`、`*`、`[ ]` 和 `{ }` 这样的元字符，它们在匹配字符串中改变位置时执行单次搜索。现在，让我们通过引入一些新的元字符来扩展你的元字符库。之后，你将学习分组、前瞻和后顾的例子。

#### 或运算符 (|)

在正则表达式中，`|`（管道）元字符的含义与 `OR` 相同。正则表达式 `a|b` 在功能上类似于 `[ab]`，但它们的操作方式不同。`|` 和 `[ ]` 都充当 `OR` 运算符，尝试匹配字符串中的特定字符。然而，匹配的结果及其解释略有不同。为了精确理解 `|` 和 `[ ]` 之间的区别，请学习清单 9-31 和 9-32 中演示的例子。

```
>>> import re
>>> re.findall('a[bc]', 'a, ab, ac, abc, acb, ad')
['ab', 'ac', 'ab', 'ac']
清单 9-31
a[bc]
```

在清单 9-31 中，使用了正则表达式 `[ ]` 来匹配 `'b'` 或 `'c'`。此正则表达式返回的值也包含前导的 `'a'`。

```
>>> import re
>>> re.findall('a(b|c)', 'a, ab, ac, abc, acb, ad')
['b', 'c', 'b', 'c']
清单 9-32
a(b|c)
```

然而，清单 9-32 将 `[ ]` 替换为 `|`，返回的值仅包含匹配到的 `'b'` 或 `'c'`，不包含前导的 `'a'`。因此，`[ ]` 和 `|` 之间的关键区别在于它们如何处理匹配中的前导字符，一个返回前导字符，另一个则不返回。



现在，当你查看清单 9-33 和清单 9-34 时，这种区别通过正则表达式的范围选项得到了进一步强调，使得一个显示首字符而另一个不显示这一事实更加明显。

```
>>> re.findall('3(a|b|c|d|e|f)', '3, 3a, 3c, 3f, 3g')
['a', 'c', 'f']
清单 9-34
3(a|b|c|d|e|f)
```

```
>>> re.findall('3[a-f]', '3, 3a, 3c, 3f, 3g')
['3a', '3c', '3f']
清单 9-33
3[a-f]
```

清单 9-35 和清单 9-36 提供了关于 `|`（`OR`）运算符的简单示例，使用了单词“apple”和“raspberry”。

```
>>> re.match('apple|raspberry', 'raspberry pie')

清单 9-35
apple|raspberry
```

在清单 9-35 中，正则表达式 `'apple|raspberry'` 与 `re.match` 一起使用，以在文本“raspberry pie”中查找单词“raspberry”的匹配项，并且它成功找到了匹配。

```
>>> print(re.findall('apple|raspberry', 'raspberry and apple pie'))
['raspberry', 'apple']
清单 9-36
apple|raspberry
```

在清单 9-36 中，相同的正则表达式 `'apple|raspberry'` 与 `re.findall` 一起使用，以在文本“raspberry and apple pie”中搜索“raspberry”和“apple”的出现。它识别出这两个单词并将它们作为列表返回。

#### ^ 和 $（锚点）

在正则表达式中，`^`（脱字符）字符被称为“脱字符锚点”，因为它用于查找从字符串第一个字符开始的匹配项。类似地，`$` 字符被称为“美元锚点”，用于查找字符串末尾的匹配项。当与 `re.MULTILINE` 或 `re.M` 选项结合使用时，这些锚点使正则表达式能够在数据或字符串中的每个换行符处进行操作。为了更好地理解，让我们使用 Python 解释器进行一些练习。请查看清单 9-37 和清单 9-38。

```
>>> re.findall('^Start', 'Start to finish')
['Start']
清单 9-37
^Start
```

在清单 9-37 中，`^` 字符指示正则表达式 `'^Start'` 在字符串开头查找并匹配单词 `'Start'`。

```
>>> re.findall('finish$', 'Start to finish')
['finish']
清单 9-38
finish$
```

在清单 9-38 中，`$` 字符指示正则表达式在字符串末尾搜索并匹配单词 `'finish'`。

```
>>> re.findall('^S.+sh$', 'Start to finish')
['Start to finish']
清单 9-39
^S.+sh$
```

清单 9-40 探讨了 `^` 和 `$` 的组合示例。正则表达式 `'^S.+sh$'` 旨在匹配一个以 `'S'` 开头并以 `'sh'` 结尾的精确字符串，在给定的示例中它正是这样做的，匹配了整个字符串 `'Start to finish'`。

```
>>> re.findall('^S.+sh$', 'Start to finish\nSpecial fish\nSuper fresh', re.MULTILINE)
['Start to finish', 'Special fish', 'Super fresh']
清单 9-40
^S.+sh$ 和 re.M
```

在清单 9-40 中，通过使用 `re.MULTILINE` 模块，你成功匹配了三行字符串，它们都以 `'S'` 开头并以 `'sh'` 结尾。

现在，让我们通过另一个练习来探索一个简化的实际示例。你可以从我的 GitHub 网站访问此练习所需的 [`Listing 9-40\. sh ip int brief.txt`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch09) 文件。更多详情请查看清单 9-41。

```
>>> import re
>>> expr = '''
... sydcbdpit-st01#sh ip int brief # '... ' 不是表达式的一部分。
... Interface              IP-Address      OK? Method Status      Protocol
... Vlan1                  unassigned      YES NVRAM  up                up
... Vlan50                 10.50.50.11     YES NVRAM  up                up
... FastEthernet0          unassigned      YES NVRAM  down            down
... GigabitEthernet1/0/1   unassigned      YES unset  down            down
... GigabitEthernet1/0/2   unassigned      YES unset  up                up
... GigabitEthernet1/0/3   unassigned      YES unset  up                up
... '''
>>> p1 = re.compile('^Gig.+down$', re.MULTILINE) # 查找以 Gig 开头并以单词 'down' 结尾的行。
>>> m1 = p1.findall(expr) # 匹配 1
>>> print(m1)
['GigabitEthernet1/0/1   unassigned      YES unset  down             down']
>>> p2 = re.compile('^Gig.+up$', re.MULTILINE) # 改为 'up' 以查找在线的 Gig 接口
>>> m2 = p2.findall(expr) # 匹配 2
>>> for up_gint in m2: # 使用 for 循环将每个项目打印在单独的行上
...     print(up_gint)
...
GigabitEthernet1/0/2   unassigned      YES unset  up                    up
GigabitEthernet1/0/3   unassigned      YES unset  up                    up
清单 9-41
^Gig.+up$ 和 re.M
```

你可以轻松地将这个概念应用于实际场景，例如当你需要从网络设备的 `show` 命令中提取接口信息时。清单 9-41 通过使用 Cisco 交换机的 `show ip interface brief` 命令的输出行说明了这一点。借助正则表达式 `'^Gig.+up$'` 或 `'^Gig.+down$'`，你可以高效地识别出状态为 up 或 down 的千兆以太网接口。虽然这个示例为了演示目的而过度简化，但在你管理数百甚至数千个交换机端口接口的实际环境中，正则表达式的强大功能对于处理收集到的数据变得不可或缺。思考一下你可以在哪些情况下利用这些正则表达式与 Python 结合的能力，并根据你的实践知识和经验进一步探索它们。

#### \A 和 \Z

`\A` 匹配字符串的开头，仅在字符串的最开始处定位匹配项。它通常用于指定一个模式应从字符串的开头开始。相反，`\Z` 匹配字符串的结尾，仅在字符串的结尾处识别匹配项。它用于指示一个模式应在字符串的结尾处结束。在单行字符串匹配中，`^` 和 `\A` 的行为相同。然而，在尝试匹配多行字符串时，它们的行为会有所不同，如清单 9-42 和清单 9-43 所示。

```

# 匹配以 'S' 开头并以 'sh' 结尾的行，但仅当它位于整个单行字符串的开头时。
>>> re.findall('\AS.+sh', 'Start to finish')
['Start to finish']
清单 9-43
\AS.+sh
```

```

# 在单行字符串中匹配以 'S' 开头并以 'sh' 结尾的行。
>>> re.findall('^S.+sh', 'Start to finish')
['Start to finish']
清单 9-42
^S.+sh
```

类似地，在尝试匹配多行字符串时，`$` 和 `\Z` 的行为也是如此，如清单 9-44 所示。当启用 `re.M` 或 `re.MULTILINE` 选项时，`^` 可以匹配字符串开头以及每个换行符之后的位置，而 `\A` 仅匹配字符串的开头，如清单 9-45 所示。

```

# 匹配以 'S' 开头并以 'sh' 结尾的行，但仅当它位于多行字符串中每行的开头时。
>>> re.findall('\AS.+sh', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Start to finish']
清单 9-45
\AS.+sh 与 re.MULTILINE
```

```



# 匹配以 'S' 开头并以 'sh' 结尾的行，其中 'S' 可以出现在 'sh' 之前的任意位置，且跨越多行。
>>> import re
>>> re.findall('^S.+sh', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Start to finish', 'Super special fish', 'Super fresh fish', 'Super smelly fish']
清单 9-44
^S.+sh 与 re.MULTILINE
```

此外，`$` 既可以匹配字符串的结尾，也可以匹配每个换行符之前的位置，如清单 9-46 所示。相比之下，`\Z` 仅匹配字符串的结尾，如清单 9-47 所示。

```

# 匹配以 'sh' 结尾的行，其中 'S' 可以出现在 'sh' 之前的任意位置，但仅当它们是整个字符串（而非部分字符串）时，且跨越多行。
>>> re.findall('S.+sh\Z', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Super smelly fish']
清单 9-47
S.+sh\Z 与 re.MULTILINE
```

```

# 匹配以 'sh' 结尾的行，其中 'S' 可以出现在 'sh' 之前的任意位置，且跨越多行。
>> re.findall('S.+sh$', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Start to finish', 'Super special fish', 'Super fresh fish', 'Super smelly fish']
清单 9-46
S.+sh$ 与 re.MULTILINE
```

以下练习说明了 `^` 或 `\A` 与 `$` 或 `\Z` 的联合使用如何影响匹配返回的结果。我通过用 `\n` 分隔每一行来有意引入换行符，以模拟换行效果。为了加深理解，请创建你自己的示例并尝试使用这些元字符。通过一次性在 Python 解释器中运行代码，按照清单 9-48、9-49、9-50 和 9-51 中的示例，获得更多见解。

```

# 尝试匹配以 'S' 开头并以 'sh' 结尾的行，但无法找到完整匹配，结果返回空列表。
>>> re.findall('\AS.+sh\Z', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
[]
清单 9-51
\AS.+sh\Z 与 re.M
```

```

# 匹配以 'S' 开头并以 'sh' 结尾的行，但仅当它们是整个字符串（而非部分字符串）时。
>>> re.findall('^S.+sh\Z', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Super smelly fish']
清单 9-50
^S.+sh\Z 与 re.M
```

```

# 匹配以 'S' 开头并以 'sh' 结尾的行，但仅在整个字符串的开头处。
>>> re.findall('\AS.+sh$', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Start to finish']
清单 9-49
\AS.+sh$ 与 re.M
```

```

# 匹配以 'S' 开头并以 'sh' 结尾的行，且跨越多行。
>>> re.findall('^S.+sh$', 'Start to finish\nSuper special fish\nSuper fresh fish\nSuper smelly fish', re.M)
['Start to finish', 'Super special fish', 'Super fresh fish', 'Super smelly fish']
清单 9-48
^S.+sh$ 与 re.M
```

#### \b 和 \B（正则表达式中的单词边界）

在正则表达式中，`\b` 表示单词边界。在一个句子中，这些边界对应于单词之间的空格，其中一侧是单词字符（例如 `\w`），另一侧则不是（例如空格或字符串开头）。

| 单词边界 | 描述 |
| --- | --- |
| `\b` | 匹配一侧是单词字符（如 `\w`），另一侧不是单词字符的位置。它类似于锚点 `^` 和 `$`，通常表示单词的开头或结尾。 |
| `\B` | `\b` 的否定形式，`\B` 匹配 `\b` 不匹配的位置。它对于查找被单词字符包围的模式非常有用。 |

为避免混淆，在正则表达式中使用 `\b` 时，请始终使用原始字符串表示法（`r`），因为在字面量表示法中 `\b` 是一个退格字符。

清单 9-52 尝试匹配单词“`computers`”。该模式包含开头的 `\b` 和结尾的 `\b` 以指定单词边界。这确保了当该单词被空格包围时能够匹配，并返回预期结果。

```
>>> import re
>>> expr = "Small computers include smartphones."
>>> p = re.compile(r'\bcomputers\b')
>>> m = p.search(expr)
>>> print(m)

清单 9-52
\b(word)\b 匹配成功
```

在清单 9-53 中，单词 `'microcomputers'` 包含术语 `'computers'`，但以 `'micro'` 开头，这意味着当 `'computers'` 跟在 `'micro'` 之后时，单词边界 `\b` 无法匹配。因此，预期结果为 `None`。

```
>>> import re
>>> expr = "Microcomputers include smartphones."
>>> p = re.compile(r'\bcomputers\b')
>>> m = p.search(expr)
>>> print(m)
None
清单 9-53
\b(word)\b 匹配失败
```

在清单 9-54 中，正则表达式中的第一个 `\b` 被省略，现在它成功匹配了目标单词 `'computers'`，并返回预期结果。

```
>>> import re
>>> expr = "Microcomputers include smartphones."
>>> p = re.compile(r'computers\b')
>>> m = p.search(expr)
>>> print(m)

清单 9-54
(word)\b 匹配成功
```

`\B` 与 `\b` 含义相反，用于实现相反的效果。在清单 9-55 中，目标是匹配单词 `'computer'`，但不包含末尾的复数 `s`。为此，你使用开头的 `\B` 和结尾的 `\B` 来精确定位并匹配该单词。

```
>>> import re
>>> expr = "Microcomputers include smartphones."
>>> p = re.compile(r'\Bcomputer\B')
>>> m = p.search(expr)
>>> print(m)

清单 9-55
\B(word)\B 匹配成功
```

#### 分组

假设你有一个表示路由器上链路抖动状态的字符串。你想要查找并匹配连续的“up”状态。识别出这些序列后，你可以使用 `group()` 选项来检索并打印输出，如清单 9-56 所示。要在正则表达式中创建一个分组，你需要将模式括在圆括号 `( )` 中。虽然这个例子可能看起来不太实用，但它旨在介绍正则表达式分组的概念。在下一个例子中，你将探索一个更实际的应用。

```
>>> import re
>>> expr = "downupupupdowndownupdowndown"
>>> p = re.compile("(up)+")
>>> m = p.search(expr)
>>> print(m)

>>> print(m.group(0))
upupup
清单 9-56
分组练习 1
```



让我们探讨一个示例，你需要提取国家名称以及技术支持中心的完整电话号码，具体针对美国。目标是编写一个正则表达式，能够准确匹配整个字符串，从国家名称开始，接着是技术支持中心的电话号码。有关实际演示，请参考代码清单 9-57。

```
>>> import re
>>> expr = "United States 1 408 526 1234"
>>> p = re.compile(r"\w+\s\w+\s\d\s\d{3}\s\d{3}\s\d+")
>>> m = p.search(expr)
>>> print(m)

Listing 9-57
分组练习 2
```

在代码清单 9-57 中，使用了简写字符的组合——例如 `\w` 表示字母数字字符，`\s` 表示空白字符，`\d` 表示数字，以及重复限定符 `{n}`——来匹配字符串中的各种字符。然而，此示例中捕获的数据并未得到充分利用。要从匹配的字符串中提取特定信息，你可以使用分组。

假设目标是仅提取国家名称，如代码清单 9-58 所示。

```
>>> import re
>>> expr = "United States 1 408 526 1234"
>>> p = re.compile(r"(\w+\s\w+)\s\d?\s\d{3}\s\d{3}\s\d+")
>>> m = p.search(expr)
>>> print(m)

>>> country = m.group(1)
>>> country
'United States'
Listing 9-58
分组练习 3
```

代码清单 9-58 使用 `group(1)` 方法从整个匹配字符串中分离出特定信息。现在，这个提取出的数据可以作为变量使用，或整合到脚本中。为了更好地理解正则表达式分组是如何编号的，请花点时间查看 `group()` 方法的索引。请参考表 9-6 以进一步了解。

表 9-6

分组方法索引含义

| 分组索引 | 说明 |
| --- | --- |
| `group(0)` | 整个匹配的字符串 |
| `group(1)` | 匹配的第一个分组 |
| `group(2)` | 匹配的第二个分组 |
| `group(3)` | 匹配的第三个分组 |
| `group(n)` | 匹配的第 n 个分组 |

为了更好地理解分组方法的索引，请查看实际示例，如代码清单 9-59 和 9-60 所示。

```
>>> import re
>>> expr = "United States 1 408 526 1234"
>>> p = re.compile(r"(\w+\s\w+)\s((\d?)\s(\d{3})\s(\d{3}\s\d+))")
>>> m = p.search(expr)
>>> m.group(0)
'United States 1 408 526 1234'
>>> m.group(1)
'United States'
>>> m.group(2)
'1 408 526 1234'
>>> m.group(3)
'1'
>>> m.group(4)
'408'
>>> m.group(5)
'526 1234'
Listing 9-60
分组方法索引练习 2
```

```
>>> import re
>>> expr = "United States 1 408 526 1234"
>>> p = re.compile(r"(\w+\s\w+)\s(\d?\s\d{3}\s\d{3}\s\d+)")
>>> m = p.search(expr)
>>> print(m)

>>> phone_number = m.group(2)
>>> phone_number
'1 408 526 1234'
Listing 9-59
分组方法索引练习 1
```

在代码清单 9-59 中，`group(1)` 捕获国家名称，而 `group(2)` 获取电话号码。代码清单 9-60 进一步分解了分组，允许你访问匹配字符串的特定组成部分，如图 9-7 所示。

![](img/492721_2_En_9_Fig7_HTML.jpg)

一个框图，顶部有一个组 0 的块，连接到各种字符串。该块进一步连接到组 1 和组 2 的块，而组 2 又连接到组 3、4 和 5 的块。

图 9-7

正则表达式示例中的分组索引

在代码清单 9-61 中，分组被进一步划分为更小的片段，允许你单独提取国家代码 1、区号 408 和本地号码 526 1234。这展示了正则表达式分组的灵活性和强大功能。

想象一下在真实网络自动化场景中的众多可能性和应用。凭借精确捕获和分析来自生产路由器和交换机数据的能力，你可以基于收集和处理的信息获得宝贵的洞察力，并对设备进行控制。自动化和网络管理的潜力是无限的。

```
>>> import re
>>> expr = "Did you know that that 'that', that that person used in that sentence, is wrong."
>>> p = re.compile(r'(\bthat)\s+\1') # 匹配 "that" 后跟空格和相同的 "that"。
>>> m = p.search(expr)
>>> print(m)

>>> m = p.search(expr).group()
>>> print(m)
that that
Listing 9-61
引用分组字符串
```

分组索引提供了简写引用的优势，例如 +\1。在正则表达式 `(\bthat)\s+\1` 中，`+` 匹配与前一个分组相同的字符串，而 `\1` 重新引用组 1。对于第二个分组，则使用 `\2` 进行引用。

#### 正则表达式命名分组

在处理涉及复杂正则表达式的项目时，解码并理解表达式试图匹配的内容可能变得具有挑战性，尤其是在处理大量分组时。这种复杂性类似于在网络中处理访问控制列表（ACL）和命名访问控制列表（NACL）。为了提高清晰度和便利性，正则表达式提供了使用命名分组的选项。当正则表达式中有大量分组时，命名分组特别有用。它们允许你为分组附加有意义的名称，使数据处理更加直接。这在执行高级搜索和替换操作时非常方便，确保你的代码保持可读性和可维护性。

考虑一个示例，你需要从路由器 `show version` 命令输出的一行中提取信息。这一行包含路由器的名称和运行时间信息，指定了设备已运行的年限、周数、天数、小时数和分钟数。

```
expr = "SYD-GW1 uptime is 1 year, 9 weeks, 2 days, 5 hours, 26 minutes"
```

要使用正则表达式分组单独匹配并提取这些组件，表达式乍看之下可能令人生畏，但不必惊慌。你很快就会分解并理清每个分组。

```
(\w+[-]\w+)\s.+((\d+\sy\w+),\s(\d+\sw\w+),\s(\d+\sd\w+),\s(\d+\sh\w+),\s(\d+\sm\w+))
```

在现实场景中，当面对众多复杂的分组并试图理解他人包含多个正则表达式分组的代码时，这可能会非常困难，尤其是当你对正则表达式的了解有限时。有关所涉及复杂性的直观表示，请参考图 9-8。

![](img/492721_2_En_9_Fig8_HTML.jpg)

一个框图，从上到下依次有组 3、4、5、6 和 7 的块，组 1 和组 2 的块，以及组 0 的块，顶部有一系列字符串：SYD-GW1, uptime is 1 year, 9 weeks, 2 days, 5 hours, and 26 minutes。

图 9-8

正则表达式多个编号分组示例

现在，让我们深入一个实际练习，了解这个正则表达式在 Python 中如何工作。按照处理正则表达式的推荐流程，你将编译正则表达式并将其应用于提供的字符串。正如预期，你可以将路由器名称 `SYD-GW1` 提取为组 1，通过访问组 2 打印整个运行时间，然后查看嵌套在组 2 内的更小分组，包括组 3（年）、组 4（周）、组 5（天）、组 6（小时）和组 7（分钟）。

如果你此时还没有感到困惑，那说明你确实取得了极好的进展。请充满信心地继续探索代码清单 9-62。



```
>>> import re
>>> expr = "SYD-GW1 uptime is 1 year, 9 weeks, 2 days, 5 hours, 26 minutes"
>>> p = re.compile(r'(\w+[-]\w+)\s.+((\d+\sy\w+),\s(\d+\sw\w+),\s(\d+\sd\w+),\s(\d+\sh\w+),\s(\d+\sm\w+))')
>>> m = p.search(expr)
>>> print(m.group(0))
SYD-GW1 uptime is 1 year, 9 weeks, 2 days, 5 hours, 26 minutes
>>> print(m.group(1))
SYD-GW1
>>> print(m.group(2))
1 year, 9 weeks, 2 days, 5 hours, 26 minutes
>>> print(m.group(2), sep=' | ')
1 year, 9 weeks, 2 days, 5 hours, 26 minutes # 单个分组，仅分组 2
>>> print(m.group(3))
1 year
[...omitted for brevity]
>>> print(m.group(7))
26 minutes
>>> print(m.group(3), m.group(4), m.group(5), m.group(6), m.group(7), sep=' | ')
1 year | 9 weeks | 2 days | 5 hours | 26 minutes # 从 3 到 7 的五个分组
清单 9-62
多编号分组练习
```

为了简化复杂的正则表达式分组并增强灵活性，正则表达式提供了一种名为*命名分组*的宝贵特性。你可以使用语法 `?P<group_name>` 在分组开头轻松为分组指定名称，从而通过该名称引用分组。在前一个示例的上下文中，提供分组名称会改变表达式，如清单 9-63 所示。为分组命名增加了它们所匹配数据的清晰度和含义，无需对正则表达式进行大量解读。

```
>>> import re
>>> expr = "SYD-GW1 uptime is 1 year, 9 weeks, 2 days, 5 hours, 26 minutes"
>>> p_named = re.compile(r'(?P<hostname>\w+[-]\w+)\s.+(?P<uptime>(?P<years>\d+\sy\w+),\s(?P<weeks>\d+\sw\w+),\s(?P<days>\d+\sd\w+),\s(?P<hours>\d+\sh\w+),\s(?P<minutes>\d+\sm\w+))')
>>> m = p_named.search(expr)
>>> print(m.group("hostname"))
SYD-GW1
>>> print(m.group("uptime"))
1 year, 9 weeks, 2 days, 5 hours, 26 minutes
>>> print(m.group("years"), m.group("weeks"), m.group("days"), m.group("hours"), m.group("minutes"), sep=" | ")
1 year | 9 weeks | 2 days | 5 hours | 26 minutes
清单 9-63
命名分组练习
```

当你结合字符串数据审视此处演示的命名分组时，这些分组将如图 9-9 所示。

![](img/492721_2_En_9_Fig9_HTML.jpg)

一个框图包含从上到下的年份、周数、天数、小时数和分钟数、主机名和运行时间以及分组 0 的块，顶部有一系列字符串，对应 S Y D G W 1、uptime is 1 year、9 weeks、2 days、5 hours 和 26 minutes。

图 9-9

正则表达式命名分组示例

请注意命名分组如何与你打算匹配的信息直接相关，从而在多个分组中最大限度地减少混淆。你无需花时间解读他人创建的晦涩正则表达式，而是可以将宝贵的工作时间用于处理关键任务或改善客户支持体验。

### 前瞻断言与后顾断言

在进入本节之前，坦诚地说很重要。如果你是正则表达式新手，**前瞻**和**后顾**的概念可能不会立即引起你的兴趣或让你记住。为了促进你的学习体验并激发你对这个主题的热情，我准备了一些实用且易于理解的练习。尽管如此，完全理解这个概念可能需要几次迭代。一旦你掌握了正则表达式中的前瞻和后顾概念，它们将把你的正则表达式技能提升到一个新的水平，以至于你会发现自己想广泛使用它们。

#### 前瞻、后顾与非捕获分组

前瞻和后顾，统称为*环视*，常常让正则表达式初学者感到困惑。它们最初可能看起来令人困惑，因为它们都以 `?` 开头。它们之间的区别通过使用第二个和第三个元字符变得明显。一旦你熟练掌握了它们的应用，它们就会成为简化正则表达式的宝贵工具。不要因为第一次阅读后没有掌握本节而感到压力；慢慢学习环视。将本节视为未来的参考点。共有四种类型的环视和一个非捕获分组，它们都以 `?` 符号开头。

在继续之前，快速提醒一下，表 9-7 提供了环视的简要概述以及基本示例。

表 9-7

re 前瞻、后顾与非捕获分组

| 环视 | 名称 | 字符串 | 示例 | 说明 |
| --- | --- | --- | --- | --- |
| `?=` | 前瞻 | `abc` | `a(?=b)` | 肯定前瞻仅当“a”后面跟着“b”时才匹配“a”。 |
| `?!` | 否定前瞻 | `abc` | `a(?!b)` | 否定前瞻仅当“a”后面*不*跟着“b”时才匹配“a”。 |
| `?<=` | 后顾 | `abc` | `(?<=a)b` | 肯定后顾仅当“b”前面是“a”时才匹配“b”。 |
| `?<!` | 否定后顾 | `abc` | `(?<!a)b` | 否定后顾仅当“b”前面*不*是“a”时才匹配“b”。 |
| `?:` | 非捕获分组 | `abc` | `a(?:b)` | 非捕获分组 (?:b) 匹配“ab”，但不会在正则表达式匹配结果中将其捕获为单独的分组。 |

现在继续，将加粗标记的文本输入到你的 Python 解释器中，并观察返回的对象如何变化。在接下来的练习中，你将使用一个简化的 `print` 函数，结合正则表达式和目标字符串 `'abc'`。每个练习都附有详细说明。保持动力；在 Python 解释器中输入代码进行实际应用。积极参与能增强记忆。

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` **print(re.search('a(?=b)', 'abc'))**`<re.Match object; span=(0, 1), match="a">``>>>` **print(re.search('a(?=b)', 'xbc'))**`None` | 匹配 a，因为下一个字母是 b。无匹配，因为第一个字母不是 a 且后面没有字母 b。 |
| ② | `>>>` **print(re.search('a(?!b)', 'abc'))**`None``>>>` **print(re.search('a(?!b)', 'acd'))**`<re.Match object; span=(0, 1), match="a">` | 无匹配，因为下一个字母是 b。匹配 a，因为下一个字母不是 b（它是 c）。 |
| ③ | `>>>` **print(re.search('(?<=a)b', 'abc'))**`<re.Match object; span=(1, 2), match="b">``>>>` **print(re.search('(?<=a)b', 'xbc'))**`None` | 匹配 b，因为前一个字母是 a。无匹配，因为前一个字母不是 a。 |
| ④ | `>>>` **print(re.search('(?<!a)b', 'abc'))**`None``>>>` **print(re.search('(?<!a)b', 'xbc'))**`<re.Match object; span=(1, 2), match="b">` | 无匹配，因为前一个字母是 a。匹配 b，因为前一个字母不是 a。 |
| ⑤ | `>>>` **print(re.search('a(?:b)', 'abc'))**`<re.Match object; span=(0, 2), match="ab">``>>>` **print(re.search('a(?=b)', 'abc'))**`<re.Match object; span=(0, 1), match="a">` | 匹配 a 和 b，因为 b 后面跟着 a。ab 都被匹配。匹配 a，因为下一个字母是 b。（与练习 1 相同。） |
| ⑥ | `>>>` **import re**`>>>` **expr = "+1 408 526 1234"**`>>>` **p = re.compile(r"((?:(\+1)[ -])?\(?(\d{3})\)?[ -]?\d{3}[ -]?\d{4})")**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(0, 15), match='+1 408 526 1234'>``>>>` **print(m.group(2))**`+1` | ?: 表示非捕获分组。如果没有 `?:`，`+1` 和后面的空格会被捕获为一个分组。但是，当你使用 `?:` 时，正则表达式仍然匹配括号内的分组，但不会捕获它用于反向引用，这就是为什么它被称为非捕获分组。 |

扩展你的知识：

**访问 RexEgg 探索更多正则表达式概念！**



探索 RexEgg 网站，获取深入见解和更多正则表达式示例。这是一个宝贵的免费资源，能帮助你加深对正则表达式的理解。鉴于该网站提供的正则表达式知识极为丰富，你可能会在上面花上好几天时间！

网址：[`https://www.rexegg.com/`](https://www.rexegg.com/)

### 练习更多环视

要掌握这个概念，练习至关重要。让我们使用简单的字符串 `'abba'`，通过完整的编译方法来构建你的学习。虽然 `'abba'` 听起来像 70 年代标志性的瑞典流行乐队，但这个练习纯粹是为了学习目的，针对的是字面字符串 `'abba'`。

```
expr = 'abba'
```

要完全理解这个主题，练习是必不可少的。打开你的 Python 解释器，并在三个大于号后面输入以粗体标记的文本。光靠阅读是无法帮你记住信息的；请完成从 1 到 10 的所有练习。

| # | 练习 | 正则表达式 | 解释 |
| --- | --- | --- | --- |
| ① | `>>>` **import re**`>>>` **expr = 'abba'**`>>>` **p = re.compile('a(?=b)')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(0, 1), match="a">` | `a(?=b)` | 正向前瞻，查找后面跟着 'b' 的 'a'；仅当 'a' 后面跟着 'b' 时才匹配 'a'。 |
| ② | `>>>` **p = re.compile('b(?=b)')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(1, 2), match="b">` | `b(?=b)` | 正向前瞻，查找后面跟着 'b' 的 'b'；仅当 'b' 后面跟着另一个 'b' 时才匹配 'b'。 |
| ③ | `>>>` **p = re.compile('a(?!b)')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(3, 4), match="a">` | `a(?!b)` | 负向前瞻，查找后面不跟着 'b' 的 'a'；仅当 'a' 后面不跟着 'b' 时才匹配 'a'。 |
| ④ | `>>>` **p = re.compile('b(?!b)')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(2, 3), match="b">` | `b(?!b)` | 负向前瞻，查找后面不跟着 'b' 的 'b'；仅当 'b' 后面不跟着另一个 'b' 时才匹配 'b'。 |
| ⑤ | `>>>` **p = re.compile('(?<=a)b')**`>>>` **print(m)**`<re.Match object; span=(1, 2), match="b">` | `(?<=a)b` | 正向后顾，查找前面是 'a' 的 'b'；匹配字符串中前面是 'a' 的 'b'。 |
| ⑥ | `>>>` **p = re.compile('(?<=b)b')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(2, 3), match="b">` | `(?<=b)b` | 正向后顾，查找前面是 'b' 的 'b'；匹配字符串中前面是 'b' 的 'b'。 |
| ⑦ | `>>>` **p = re.compile('(?<!a)b')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(2, 3), match="b">` | `(?<!a)b` | 负向后顾，查找前面不是 'a' 的 'b'；匹配字符串中前面不是 'a' 的 'b'。 |
| ⑧ | `>>>` **p = re.compile('(?<!b)b')**`>>>` **m = p.search(expr)**`>>>` **print(m)**`<re.Match object; span=(1, 2), match="b">` | `(?<!b)b` | 负向后顾，查找前面不是 'b' 的 'b'；匹配字符串中前面不是 'b' 的 'b'。 |
| ⑨ | `>>>` **p1 = re.compile('a(?:b)')**`>>>` **m1 = p1.search(expr)**`>>>` **print(m1)**`<re.Match object; span=(0, 2), match="ab">` | `a(?:b)` | 非捕获组，用于 'ab'；匹配 'ab' 但不在括号中捕获它。 |
| ⑩ | `>>>` **p2 = re.compile('a(?=b)')**`>>>` **m2 = p2.search(expr)**`>>>` **print(m2)**`<re.Match object; span=(0, 1), match="a">` | `a(?=b)` | 正向前瞻，查找后面跟着 'b' 的 'a'；断言 'a' 后面跟着 'b'，但不将 'b' 包含在匹配中。 |

请注意，所有这些练习都使用 `expr = 'abba'` 以便更好地理解。

### 环视应用示例

对于当前和未来的 Python 编程语言工程师来说，有大量的知识值得探索。正则表达式的真正价值和威力可能直到你开始处理实际项目时才会显现。你已经通过练习了解了基本的正则表达式，逐步构建了你的正则表达式技能。然而，除非你每天都使用正则表达式，否则达到高级水平需要时间。你可以从本章学习基础知识，并通过在线额外资源以及阅读其他书籍来补充知识，以提升你的技能。

让我们用 Cisco TAC 的网址 [`http://www.cisco.com/techsupport`](http://www.cisco.com/techsupport) 来练习。参见示例 9-64。

```
>>> import re
>>> m = (re.search(r"\w{4,5}(?=:)", "http://www.cisco.com/techsupport"))
>>> print(m.group())
http
清单 9-64
仅使用前瞻方法打印 http
```

在清单 9-64 中，正则表达式 `\w{4,5}(?=:)` 匹配前面出现四到五次、且后面跟着冒号（`:`）的字母数字字符。

```
>>> import re
>>> m = (re.search(r"(?<=/)www\.\w+\.\w+(?=/)", "http://www.cisco.com/techsupport"))
>>> print(m.group())
www.cisco.com
清单 9-65
仅使用前瞻和后顾方法打印 www.cisco.com
```

为了只匹配 [`www.cisco.com`](http://www.cisco.com)，你使用了后顾方法（`?<=`），从正斜杠（`/`）开始，匹配了 `www` 格式。然后你使用了以 `/` 结尾的前瞻（`?=`）。环视允许快速而精确的字符串匹配。

以下表达式可以匹配任何文件扩展名类型的文件名，例如 `vlan.dat`、`sw1.bak`、`config.txt`，甚至是 Cisco 交换机 IOS-XE 文件，如 `cat9k_iosxe.16.12.01.SPA.bin`。在接下来的示例中，你将比较负向前瞻方法与 `^` 否定方法。

```
.*[.].*$
```

在 `expr`（表达式或字符串）中，请注意在文件名之间使用了 `\n` 来在单个字符串中创建换行效果。这也是为了简单和节省空间。每个练习后面都有解释。

清单 9-66 使用正则表达式 `.*[.].*$` 来匹配 `expr` 中的所有文件。

```
>>> import re
>>> expr = "vlan.dat\nsw1.bak\nconfig.txt\njdoe.dat\nsw1_old.bak\ncat9k_iosxe.16.12.01.SPA.bin"
>>> m = re.findall(".*[.].*$", expr, re.M)
>>> m
['vlan.dat', 'sw1.bak', 'config.txt', 'jdoe.dat', 'sw1_old.bak', 'cat9k_iosxe.16.12.01.SPA.bin']
清单 9-66
使用正则表达式 - .*[.].*$ 匹配所有文件类型
```

在清单 9-67 中，使用了 `^`（脱字符）方法来排除任何以 `.dat` 扩展名结尾的文件，并以列表形式返回所有匹配的文件名。请注意，此示例使用了你之前在本章中学到的 `re.findall` 和 `re.M (MULTILINE)` 方法。

```
>>> import re
>>> expr = "vlan.dat\nsw1.bak\nconfig.txt\njdoe.dat\nsw1_old.bak\ncat9k_iosxe.16.12.01.SPA.bin"
>>> m = re.findall(r".*[.][^d].*$", expr, re.M)
>>> m
['sw1.bak', 'config.txt', 'sw1_old.bak', 'cat9k_iosxe.16.12.01.SPA.bin']
清单 9-67
过滤文件扩展名不以字母 d 开头的文件（未使用环视方法）
```

清单 9-68 提供了一个负向前瞻示例，返回与清单 9-67 相同的结果。提取相同数据的方法通常不止一种。

```
>>> import re
>>> expr = "vlan.dat\nsw1.bak\nconfig.txt\njdoe.dat\nsw1_old.bak\ncat9k_iosxe.16.12.01.SPA.bin"
>>> m = re.findall(r".*..*$", expr, re.M)
>>> m
['sw1.bak', 'config.txt', 'sw1_old.bak', 'cat9k_iosxe.16.12.01.SPA.bin ']
清单 9-68
过滤文件扩展名不以字母 d 开头的文件（使用环视方法）
```

在清单 9-69 和 9-70 中，你使用了两种否定方法来排除任何以 `.dat` 或 `.bak` 结尾的文件名。尽管如此，如果文件扩展名以相同字母开头，或者扩展名的长度开始变化，后一种方法具有优势。

```
>>> import re
>>> expr = "vlan.dat\nsw1.bak\nconfig.txt\njdoe.dat\nsw1_old.bak\ncat9k_iosxe.16.12.01.SPA.bin"
>>> m = re.findall(r".*..*$", expr, re.M)
>>> m
['config.txt', 'cat9k_iosxe.16.12.01.SPA.bin']
清单 9-70
使用环视方法过滤任何以 dat 和 bak 结尾的文件
```



```
>>> import re
>>> expr = "vlan.dat\nsw1.bak\nconfig.txt\njdoe.dat\nsw1_old.bak\ncat9k_iosxe.16.12.01.SPA.bin"
>>> m = re.findall(r".*[.][^d|^b].*$", expr, re.M)
>>> m
['config.txt', 'cat9k_iosxe.16.12.01.SPA.bin']
代码清单 9-69
不使用环视方法过滤所有以 .dat 和 .bak 结尾的文件
```

在代码清单 9-71 和代码清单 9-72 中，返回的结果不同，因为代码清单 9-71 中使用的正则表达式过滤或排除了所有文件，而在代码清单 9-72 中，仅过滤了以 .`dat` 或 .`bak` 结尾的文件。

```
>>> import re
>>> expr = "file1.bak\nfile2.dat\nfile3.bakup\nfile4.data"
>>> m = re.findall(r".*[.][^d|^b].*$", expr, re.M)
>>> m
[] # 无匹配，返回空列表
代码清单 9-71
使用 ^ 否定方法过滤以 dat 或 bak 结尾的文件
```

如果你尝试在不使用代码清单 9-72 中的否定先行断言方法的情况下编写一个有效的正则表达式，该表达式会变得冗长且难以理解。在代码清单 9-72 中，使用否定先行断言方法，你只需在正则表达式中用 `|`（`OR`）符号附加确切的扩展名即可。

```
>>> import re
>>> expr = "file1.bak\nfile2.dat\nfile3.bakup\nfile4.data"
>>> m = re.findall(r".*..*$", expr, re.M)
>>> m
['file3.bakup', 'file4.data'] # 返回所有文件类型，排除 .dat 或 .bak 文件
代码清单 9-72
使用否定先行断言方法过滤以 dat 或 bak 结尾的文件
```

## sub 方法：替换字符串

使用正则表达式中的 `sub` 方法，你可以替换或交换匹配的字符串。让我们从一个练习开始，看看它的实际效果并检查结果。

### 使用 sub 替换字符串

在深入细节之前，我们先做一个练习。请参考代码清单 9-73。

```
>>> import re
>>> p = re.compile('HP|Juniper|Arista')
>>> p.sub('Cisco', 'Juniper router, HP switch, Arista AP and Palo Alto firewall')
'Cisco router, Cisco switch, Cisco AP and Palo Alto firewall'
代码清单 9-73
使用 sub 替换多个匹配词
```

代码清单 9-73 演示了使用 `sub` 方法将供应商 Juniper、HP 或 Arista 替换为 Cisco。然而，在代码清单 9-74 中，我们使用 `count=1` 参数控制替换次数，仅替换第一个匹配项。

```
>>> p.sub('Cisco', 'Juniper router, HP switch, Arista AP and Palo Alto firewall', count=1)
'Cisco router, HP switch, Arista AP and Palo Alto firewall'
代码清单 9-74
使用 sub 仅替换一次匹配词
```

假设你需要找出较长字符串中的替换次数。在这种情况下，你可以使用 `subn` 方法来完成此任务。代码清单 9-75 探讨了其工作原理。

```
>>> import re
>>> expr = '''Juniper router, HP switch, Palo Alto firewall, Juniper router, HP switch, Palo Alto firewall, Juniper router, HP switch, Palo Alto firewall, Juniper router, HP switch, Palo Alto firewall, Juniper router, HP switch, Palo Alto firewall, Juniper router, HP switch, Palo Alto firewall, and Arista router'''
>>> p = re.compile('HP|Juniper|Arista')
>>> p.subn('Cisco', expr)
('Cisco router, Cisco switch, Palo Alto firewall, Cisco router, Cisco switch, Palo Alto firewall, Cisco router, Cisco switch, Palo Alto firewall, Cisco router, Cisco switch, Palo Alto firewall, Cisco router, Cisco switch, Palo Alto firewall, Cisco router, Cisco switch, Palo Alto firewall, and Cisco router', 13)
代码清单 9-75
使用 subn 统计替换次数
```

你可以使用 `subn` 方法来替换字符串并统计替换次数。在代码清单 9-75 中，有 13 个字符串实例（如 HP、Juniper 和 Arista）被替换为单词 Cisco。

### 使用 sub 和 \g 交换位置

在正则表达式中使用 `sub` 方法时，可以结合相对组引用（`\g`）。假设你有一个字符串 `'Model Number: C8300-1N1S-6T'`，并且想要交换 `'C8300-1N1S-6T'` 和 `'Model Number'` 的位置，使其看起来像这样：

| 原始 |   | 目标 |
| --- | --- | --- |
| **Model Number : C8300-1N1S-6T** | ➔ | **C8300-1N1S-6T: Model Number** |

将每个练习中的代码输入到你的 Python 解释器中，以便更好地理解。在代码清单 9-76 中，你将匹配正则表达式编译为三个组，并使用 `sub` 方法在匹配每个组后反转了组的顺序。这些组保持在同一位置，但组 1 和组 3 互换了位置。

```
>>> import re
>>> expr = "Model Number : C8300-1N1S-6T"
>>> p = re.compile(r"(\w+\s\w+)(\s[:]\s)(\w+[-]\w+[-]\w+)") # (组 1)(组 2)(组 3)
>>> m = p.sub("\g<1>\g<2>\g<3>", expr)
>>> print(m)
C8300-1N1S-6T : Model Number
代码清单 9-76
使用 sub 和分组交换位置
```

在代码清单 9-77 中，你可以应用命名分组并为每个组提供有意义的名称来实现目标。这是一个命名组示例，实现了与之前相同的结果。请注意，该组没有被命名为类似 `(?P<comma>\s[:]\s`) 的形式，以演示你可以混合搭配命名组和编号组。

```
>>> import re
>>> expr = "Model Number : C8300-1N1S-6T"
>>> p = re.compile(r"(?P<model>\w+\s\w+)(\s[:]\s)(?P<number>(\w+[-]\w+[-]\w+))")
>>> m = p.sub("\g<number>\g<2>\g<model>", expr)
>>> print(m)
C8300-1N1S-6T : Model Number
代码清单 9-77
混合搭配编号组和命名组
```

在代码清单 9-78 中，你只使用了两个命名组，并省略了“逗号”组。然而，当你应用 `sub` 方法执行匹配时，你在替换表达式中包含了冒号（`:`）以达到预期结果。

```
>>> import re
>>> expr = "Model Number : C8300-1N1S-6T"
>>> p = re.compile(r"(?P<model>\w+\s\w+)\s[:]\s(?P<number>(\w+[-]\w+[-]\w+))")
>>> m = p.sub("\g<number> : \g<model>", expr)
>>> print(m)
C8300-1N1S-6T : Model Number
代码清单 9-78
使用 sub 和命名组方法交换位置
```

### 在 sub 方法中插入函数

在网络设计和运维中，你经常处理二进制、十进制和十六进制值。十六进制值常用于 MAC 地址和 IPv6 地址。理解如何在十六进制、二进制和十进制之间进行转换对于 IPv6 寻址至关重要。

在接下来的练习中，你将练习将函数与 `sub` 方法结合使用。在代码清单 9-79 中，你必须使用标准的 Python 方法将随机选择的十进制 IP 地址转换为二进制数。同样的转换也可以使用 `sub` 命令实现，如代码清单 9-80 所示。

```
>>> ip = '172.168.123.245'
>>> def dec2bin(match):
...     value = int(match.group())
...     return bin(value)
...
>>> p = re.compile(r'\d+')
>>> p.sub(dec2bin, ip)
'0b10101100.0b10101000.0b1111011.0b11110101' # '0b' 表示二进制数。
代码清单 9-80
使用 sub 方法将十进制转换为二进制
```

```
>>> ip = '172.168.123.245'
>>> print ('.'.join([bin(int(x)+256)[3:] for x in ip.split('.')]))
10101100.10101000.01111011.11110101
代码清单 9-79
使用 join 方法将十进制转换为二进制
```

当使用 `sub` 方法时，编译后的返回结果以 `0b` 开头，表示这是一个二进制数。



```
>>> ip = "00001010.11010110.10001011.10111101"
>>> ip1 = ip.replace(".", "") # 移除 . 字符
>>> ip1
'00001010110101101000101110111101'
>>> def bin2dec():
...     return ".".join(map(str, int(ip1, 2).to_bytes(4, "big")))
...
>>> bin2dec()
'10.214.139.189'
代码清单 9-81
使用 join 方法将二进制转换为十进制
```

在代码清单 9-81 中，你创建了一个名为 `dec2bin` 的函数，并在 `sub` 方法中使用它来将十进制 IP 地址转换为二进制数字。代码清单 9-81 选取了一个随机的二进制 IP 地址，并展示了如何使用 Python 的 `join` 方法将其从二进制转换为十进制数字。完成此转换后，该清单确认你正在查找的 IP 地址是 10.214.139.189。

```
>>> mac = "84:3d:c6:f5:c9:ba"
>>> mac1 = mac.replace(":", "")
>>> mac1
'843dc6f5c9ba'
>>> i = int(mac1, 16)
>>> str(i)
'145400865868218'
代码清单 9-82
十六进制转换为十进制数字
```

代码清单 9-82 捕获了一个交换机的 MAC 地址，并希望将这些十六进制数字转换为十进制数字。使用基本的 Python 方法，你可以轻松地将十六进制数字转换为十进制。这是一个很好的例子，展示了 Python 在数字进制转换方面的高效性。

```
>>> def hexrepl(match):
...     value = int(match.group())
...     return hex(value)
...
>>> p = re.compile(r"\d+")
>>> p.sub(hexrepl, 'MAC address: 145400865868218')
'MAC address: 0x843dc6f5c9ba' # '0x' 表示一个十六进制数字。
代码清单 9-83
十进制转换为十六进制
```

在代码清单 9-83 中，你编写了使用 `sub` 方法的 Python 代码，将十进制的 MAC 地址反向转换回十六进制数字，以供演示。数字开头的 `0x` 表示它是一个十六进制值。

至此，本章最后一个代码清单或练习结束。尽管正则表达式这个主题足以写成一本包含多个章节的书，但我已尽力将其精髓浓缩到这一章中。希望你享受了使用 Python 及其 `re` 模块掌握正则表达式概念的过程。如果你完整地完成了本章的学习，恭喜你。如前所述，仅通过一次阅读或练习可能不足以完全理解本章内容。如果你对某些部分仍有疑问，我建议你至少再复习本章一到两次。之后，思考一下在实际应用中，你可以在哪些地方发挥这些 Python 正则表达式的潜力，并根据你的工作经验进行更深入的探索。利用书本知识解决实际问题，正是 IT 专业人士保持专业能力的方式。

提示

**驯服正则表达式的便捷速查表**

对于正则表达式的新手来说，本章可能颇具挑战性。然而，掌握正则表达式在通用编程中是必不可少的；这不是一个可选的技能。

如需获取关于此主题的更多帮助，请查看以下正则表达式速查表：

1.  [`https://cheatography.com/davechild/cheat-sheets/regular-expressions/`](https://cheatography.com/davechild/cheat-sheets/regular-expressions/)

2.  [`https://web.mit.edu/hackl/www/lab/turkshop/slides/regex-cheatsheet.pdf`](https://web.mit.edu/hackl/www/lab/turkshop/slides/regex-cheatsheet.pdf)

3.  [`https://italchemy.wordpress.com/2020/07/09/regular-expression-cheatsheet/`](https://italchemy.wordpress.com/2020/07/09/regular-expression-cheatsheet/)（我的正则表达式速查表）

最后一个链接指向我个人的正则表达式速查表。然而，我认为最有价值的速查表是你根据自己的独特经验亲手制作的。因此，虽然上述速查表是极好的参考，但请努力创建属于你自己的个性化正则表达式速查表，以备将来参考。

另外，如果你想通过更多练习来巩固本书所学内容，可以从我的博客中找到更多练习题：[`https://wordpress.com/post/italchemy.wordpress.com/5830`](https://wordpress.com/post/italchemy.wordpress.com/5830)。

## 总结

本章深入探讨了用于网络自动化的正则表达式世界。它是掌握正则表达式这一多功能工具的基础指南。在本章中，读者发现了正则表达式作为编程语言通用钥匙的强大力量，解锁了计算中处理数据所必需的关键技能。本章探讨了三种不同的方法来理解正则表达式，包括使用 Notepad++、Linux shell 和在线资源。本章涵盖了正则表达式操作的基础知识，包括字符类、点号（匹配单个字符）、使用 `*`（星号）、`+` 和 `{m,n}` 进行重复，以及其他高级元字符。

Python 中的 `re` 模块占据了核心地位，提供了诸如 `re.match()`、`re.search()`、`re.findall()` 和 `re.finditer` 等方法，以及匹配对象方法和编译选项。本章掌握了关键的正则表达式概念，如 `DOTALL`、忽略大小写、多行模式和详细模式。令人困惑的反斜杠字符也得到了澄清。随着学习的深入，在回顾正则表达式基础之后，我们探索了更多的元字符，如 `OR` 运算符、锚点（`^` 和 `$`）以及单词边界（`\b` 和 `\B`）。本章介绍了分组以及使用命名组来提高正则表达式的可读性。

本章最后深入探讨了前瞻和后顾断言及其应用。探索了用于替换字符串的 `sub` 方法，使你能够有效地操作文本。通过掌握正则表达式，你将具备高效处理数据的宝贵技能，从而成为一名更熟练的程序员。

