# 创建可替换的内容

pagedict = dict()

pagedict['title'] = 'Example3-12'

pagedict['titleleft'] = ''

pagedict['main_menu'] = '<a href="/">&nbsp;Home&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu2&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu3&nbsp;

</a>&nbsp;'

pagedict['content_left'] = ''

if form.getvalue('dropdown'):

subject = form.getvalue('dropdown')

else:

subject = "Nothing to display!"

data = "<p>The selected subject was: " + subject + "</p>"

data +="""<br/><br/><form action="/cgi-bin/example3-12.py"

method="post">

<select name="dropdown">

<option value="Science" selected>Science</option>

<option value="English">English</option>

</select><br/><br/>

<input type="submit" value="Submit"/>

</form>"""

![Image 21](img/index-129_1.jpg)

Chapter 3 Using Cgi and python

pagedict['content_right'] = data

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

使用 getvalue()方法很容易从表单中获取下拉框的选择。我们只需要传递分配给下拉框的名称。然后我们可以在代码的后面显示选择。

图 3-8 展示了将展示给用户的 HTML。

***图 3-8.*** 列表 3-16 中代码的输出

这个简单的例子就足够获取用户的选项。下拉框可以容纳许多可能的条目，因此它可以节省 HTML 页面上的大量空间，从而为用户提供更简洁的设计。

**CGI 中的 Cookies**

HTTP 协议是一种所谓的无状态协议。服务器不维护任何将用户与一系列事务连接起来的数据。一旦 CGI 程序结束一个事务，服务器就会丢失所有关于已传输数据的记忆；换句话说，HTTP 服务器无法在 CGI 事务之间与用户保持会话。

为了解决这个问题，现代网页设计师使用 cookies 来记住事务之间传递的内容。这为用户浏览器和 HTTP 服务器之间提供了“伪”会话状态信息。这对于记住用户的数据库登录信息、文件信息、购物车中的项目或任何其他事务所需的信息特别有用。

**从服务器发送 Cookies**

Cookies 始终来自 HTTP 服务器，而不是浏览器。

当服务器向浏览器发送 cookie 时，浏览器可以接受或拒绝 cookie 信息。通常，这个决定是由用户做出的。

如果 cookie 被接受，它将被浏览器保存。当用户将信息发送回服务器时，浏览器会将之前发送的 cookie 与新 CGI 事务一起发送。服务器可以按照它选择的方式利用这些信息。

Cookies 以纯文本形式作为 HTML 返回给用户浏览器的 HTTP 头的一部分发送。它必须出现在 Content-type 头语句之前。列表 3-17 展示了如何构造一个 cookie。

Chapter 3 Using Cgi and python

***列表[3-17].*** 从 HTTP 服务器发送 Cookie

#!/usr/bin/python3

cookie = """Set-Cookie:UserID = myuserid;\r\n Set-Cookie:Password = mypassword;\r\n

Set-Cookie:Expires = Monday, 4-April-2020 17:30:00 GMT;\r\n Set-Cookie:Domain = www.holmes4.com;\r\n

Set-Cookie:Path = /home/myuserid;\r\n

Set-Cookie:name1 = value1;\r\n

Content-type:text/html\r\n\r\n"""



