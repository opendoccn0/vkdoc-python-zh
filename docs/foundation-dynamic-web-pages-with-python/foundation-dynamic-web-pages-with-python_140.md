# "/var/www/cgi-bin"应该更改为你的 ScriptAliased CGI 目录存在的地方，如果你已经配置了它。

#

<Directory "/var/www/cgi-bin">

AllowOverride None

Options None

Require all granted

</Directory>

<IfModule mime_module>

#

