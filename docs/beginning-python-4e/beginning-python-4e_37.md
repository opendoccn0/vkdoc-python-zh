# 向 body 添加一个新的标签
new_tag = soup.new_tag('div')
new_tag.string = 'This is the new tag!'
soup.body.append(new_tag)
