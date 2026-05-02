# 获取当前页码。如果缺失或无效，则设置为 1

try:

CHAPTER 8 ■ 实现产品搜索

page = int(request.GET.get('page', 1))

except ValueError:

page = 1

