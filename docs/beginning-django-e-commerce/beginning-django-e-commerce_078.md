# 如果搜索词至少有三个字符长，则存储到数据库中

if len(q) > 2:

term = SearchTerm()

term.q = q

term.ip_address = request.META.get('REMOTE_ADDR')

term.user = None

if request.user.is_authenticated():

term.user = request.user

term.save()

