# 返回单词列表，频率最高的排在前面

return [p[0] for p in sorted_words]

让我们从上到下逐步分析这一系列事件。第一个函数负责检索产品。首先，它调用 frequent_search_words()以获取一个 Python 列表，其中包含出现频率最高的前三个单词。此函数检索客户在网站上输入的最近的 10 次搜索，将它们合并成一个字符串，并将其传递给 sort_words()函数。sort_words()将字符串拆分为单独的单词。然后，我们创建一个包含每个单词及其在所有搜索中出现的频率的列表。然后，我们排序列表，并将从高到低频率的单词返回给 frequent_search_words()，它取前三个并发送给 recommended_from_search()。

回到顶部，recommended_from_search()对这三个单词中的每一个执行简单的产品搜索。通过这些搜索，只要结果数量小于我们刚刚设置的 PRODUCTS_PER_ROW 变量，它就将结果追加到名为 matching 的列表中。

基于视图的推荐

假设我们给用户提供了足够的产品信息，使他们可以轻松地确定他们感兴趣的产品（让我们希望我们正在这样做），我们可以假设如果一个客户查看产品 A、B 和 C 的页面，那么另一个查看产品 B 的客户也可能对产品 A 和 C 感兴趣。如果我们跟踪每个客户选择查看的产品页面，我们可以确定我们的产品之间的相似性，并据此做出推荐。

因此，让我们创建一个模型来记录每个客户的页面浏览记录。在您新的 stats 应用中的 models.py 中，添加以下模型代码：

from django.db import models

from django.contrib.auth.models import User

from ecomstore.catalog.models import Product

class PageView(models.Model):

class Meta:

abstract = True

date = models.DateTimeField(auto_now=True)

ip_address = models.IPAddressField()

user = models.ForeignKey(User, null=True)

tracking_id = models.CharField(max_length=50, default='')

class ProductView(PageView):

product = models.ForeignKey(Product)

在这里，我们为记录页面浏览创建了一个抽象基类。它存储了任何其他我们可能想要跟踪的页面的通用信息。目前，我们只创建了一个模型来存储任何数据：ProductView。但稍后，如果我们想要跟踪其他信息——比如说，如果我们想要跟踪每个客户查看的分类——我们可以轻松地创建另一个继承自 PageView 的模型。

现在您已经设置了新的模型，运行 manage.py syncdb 以创建新的数据库表。

■ **注意** 您可能会想，“太好了！让我们跟踪每个客户查看的每个页面，这样我们就可以了解每个人在做什么！”虽然这听起来是个好主意，但请稍后再做。在第 11 章中，我们将探讨如何使用 Google Analytics 跟踪用户页面浏览。

回到 stats.py 中，添加以下导入和函数定义来处理基于产品页面浏览的产品推荐：




