# 输出网页。

我使用了 `string.replace()`、`string.split()` 和 `string.rstrip()` 方法，利用输入文件名并去除 `.txt` 后缀，为页面生成了合适的输出文件名和标题。

脚本主体中的文本处理由 `re.sub()` 执行。这里的挑战在于，要在源文本中找到合适的模式，既能精确匹配以避免匹配到不需要的文本部分，又要足够通用以匹配所有我们想要处理的文本实例。清单 7-2 展示了一种特别不优雅的实现方式。只要稍加巧思，我相信你一定能改进我在清单 7-2 中使用的正则表达式。结果如图 7-1 所示。

***清单 7-2.** txt2html.py*

"""

将文本文件转换为 HTML 页面

"""

import re

input_filename = eval(input('输入文件名:-> '))

output_filename = input_filename.replace('.txt', '.html')

title = input_filename.split('/')

title = title[-1].rstrip('.txt').title()

header = """<html>

<head>

<title>{0!s}</title>

</head>

<body>

<h1>{0!s}</h1>

<p>

Download at WoweBook.Com

第 7 章 ■ 文本处理

""".format(title)

footer = """

</p>

</body>

</html>

"""

