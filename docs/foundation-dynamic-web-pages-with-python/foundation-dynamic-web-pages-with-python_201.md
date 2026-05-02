# 测试是否真的有输入

if 'first_name' not in form:

first_name = ''

else:

first_name = form.getvalue('first_name')

if 'last_name' not in form:

last_name = ''

else:

last_name = form.getvalue('last_name')

data = """<form action="/cgi-bin/example3-9.py" method="get"> First Name: <input type="text" name="first_name"/><br/> Last Name: <input type="text" name="last_name"/><br/><br/>

<input type="Submit" value="Submit"/>

</form><br/><br/>

<h2>Hello """

Chapter 3 Using Cgi and python

pagedict['content_right'] = data + first_name + ' ' + last_name

+ '</h2>'

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

