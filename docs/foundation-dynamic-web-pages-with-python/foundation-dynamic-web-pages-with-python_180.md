# 创建可替换的内容

pagedict = dict()

pagedict['title'] = 'Example3-7'

pagedict['titleleft'] = 'Signals'

pagedict['main_menu'] = '<a href="/">&nbsp;Home&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu2&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu3&nbsp;

</a>&nbsp;'

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

![图像 15](img/index-106_1.png)

章节 3 使用 Cgi 和 python

