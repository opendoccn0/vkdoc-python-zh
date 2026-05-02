# 创建可替换的内容

pagedict = dict()

pagedict['title'] = 'Example3-11'

pagedict['titleleft'] = ''

pagedict['main_menu'] = '<a href="/">&nbsp;Home&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu2&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu3&nbsp;

</a>&nbsp;'

pagedict['content_left'] = ''

if form.getvalue('textdata'):

textdata = form.getvalue('textdata')

else:

textdata = "Nothing to display!"

data = """<p>The input text is as follows:</p>"""

data += textdata

data +="""<br/><br/><form action="/cgi-bin/example3-11.py"

method="post">

Chapter 3 Using Cgi and python

<textarea name="textdata" cols="40" rows="10"> Type your text here:

</textarea><br/>

<input type="submit" value="Submit"/>

</form>"""

pagedict['content_right'] = data

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

本例与上一个例子的主要区别在于对 data 变量的赋值。获取文本数据并将其传递给程序所需的所有内容都直接出现在对 data 变量的赋值中。

在此需要注意的是，传递的数据中的 crlf 字符会被 HTML 处理器忽略。如果您需要将它们展示给用户，您需要在将 textdata 变量赋值给 data 变量之前，将这些 crlf 字符替换为 HTML <br/>标签。

图 3-7 展示了数据将如何展示给用户。

![Image 20](img/index-127_1.jpg)

Chapter 3 Using Cgi and python

***图 3-7.*** 列表 3-15 的输出

此前的例子很简单，但展示了在通过提交按钮输入文本并将其传递给程序后，数据是如何展示给用户的。显然，textdata 区域可以容纳大量文本，这就是为什么我们需要确保我们使用 POST 方法将数据传递给脚本。GET 方法只能传递大约 1,024 字节的数据，而 textarea 可以容纳更多的数据。

Chapter 3 Using Cgi and python

**使用下拉框的 POST**

下一个例子展示了如何利用 HTML 下拉框。下拉框是列表框的紧凑替代品，甚至可以用作一组单选按钮的替代品。列表 3-16 展示了我们处理下拉框的 Python CGI 脚本示例。

***列表[3-16].*** 在 CGI 程序中使用下拉框

