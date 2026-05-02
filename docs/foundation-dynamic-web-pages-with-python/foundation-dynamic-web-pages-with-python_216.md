# the rest of the HTML header information would follow

The general form of a cookie statement is as follows: Set-Cookie:name = value;

The first four statements listed earlier are standard for cookies, while the last statement is the more general form. The following defines the standard statements:

• UserID: The user ID of the user. This is usually used for identification purposes for either the system and/or the database.

• Password: The password for the user ID listed previously.

• Expires: The date the cookies will expire. This date is based on the browser’s location and not the HTTP server’s location. If blank, the cookie will expire at the end of the browser’s session with the server.

• Domain: The domain name of the HTTP server.

Chapter 3 Using Cgi and python

• Path: The path of the directory or web page that sets the cookie. This can be blank if you want to retrieve the cookie from a directory page or page.

• Secure: If this field contains the word secure, then the cookie may only be retrieved with a secure server using the HTTPS protocol. If it is blank, no such restriction exists.

• Name=value: All cookies have this general form of name-value pairs. You are free to choose your own names provided they do not override the ones listed previously.

All of the standard name-value pairs listed are optional and do not need to appear in a cookie. This is useful when setting temporary cookies.

All Set-Cookie statements should appear *before* the Content-type:text/html/r/n/r/n line in the HTTP header.

**Retrieving Cookies**

Cookies may be retrieved easily. They are stored in the CGI environment variable HTTP_COOKIE, and they have the following form: Name1=value1;name2=value2;...;namen=valuen;

You should note this is the same form as the QUERY_STRING environment variable value. The code excerpt in Listing 3-18 should provide an example to help you retrieve cookie information.

Chapter 3 Using Cgi and python

***Listing 3-18.*** How to Extract Cookie Key-Value Pairs in Python

#!/usr/bin/python3

from os import environ

import cgi, cgitb

userid = None

password = None

if environ.has_key('HTTP_COOKIE'):

for cookie in map(strip, split(environ['HTTP+COOKIE'], ';')): (key, value) = split(cookie, '=')

if key == 'UserID':

userid = value

if key == 'Password':

password = value

