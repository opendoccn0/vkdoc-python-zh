# 创建可替换的内容

pagedict = dict()

pagedict['title'] = 'My Title'

pagedict['titleleft'] = 'My Left Title'

pagedict['main_menu'] = '<a href="/">&nbsp;Home&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu2&nbsp;

</a>&nbsp;' + \

'<a href="/">&nbsp;Menu3&nbsp;

</a>&nbsp;'

pagedict['content_left'] = 'Line 1<br/>' + \

'Line 2<br/>' + \

'Line 3<br/>' + \

'Line 4<br/>'

pagedict['content_right'] = """<h2>Welcome</h2><p>Welcome to the

<a href='/' target='_top'>

Dummy</a>

web site.</p>

Chapter 3 Using Cgi and python

<br/>x<br/>x<br/>x<br/>x<br/>x

<br/>x<br/>x

"""

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

