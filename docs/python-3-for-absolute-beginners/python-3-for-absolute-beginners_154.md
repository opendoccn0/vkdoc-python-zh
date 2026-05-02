# 在字母和逗号后的换行处添加 <br> 标签。

text = re.sub('([a-z,;])\n', '\\1<br />\n', text)

