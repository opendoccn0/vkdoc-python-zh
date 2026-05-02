# 测试是否真的有输入

if 'science' not in form:

science_flag = 'OFF'

else:

if form.getvalue('science'):

science_flag = 'ON'

Chapter 3 Using Cgi and python

else:

science_flag = 'OFF'

if 'english' not in form:

english_flag = 'OFF'

else:

if form.getvalue('english'):

english_flag = 'ON'

else:

english_flag = 'OFF'

data = """<form action="/cgi-bin/example3-10.py" method="post"> Science: <input type="checkbox" name="science"

value="on"/><br/>

English: <input type="checkbox" name="english"

value="on"/><br/><br/>

<input type="Submit" value="Select Subjects"/>

</form><br/><br/>

"""

data += '<h2>CheckBox Science is: ' + science_flag + '</h2>'

data += '<h2>CheckBox English is: ' + english_flag + '</h2>'

pagedict['content_right'] = data

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

