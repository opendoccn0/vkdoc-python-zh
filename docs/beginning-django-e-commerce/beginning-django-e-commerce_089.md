# 从数据库中获取最近的 10 次搜索。

searches = SearchTerm.objects.filter(tracking_id=

tracking_id(request)).values('q').order_by('-search_date')[0:10]

