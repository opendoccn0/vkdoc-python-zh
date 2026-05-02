# 从 URL 条目中获取 template_name 参数

url_entry = urlresolvers.resolve(category_url)

template_name = url_entry[2]['template_name']

