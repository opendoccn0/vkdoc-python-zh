# 第 8 章 实现产品搜索

自从互联网开始变得普遍以来，互联网上的商业一直被一个单一的概念所主导：搜索。随着万维网的普及和网站数量的激增，数量达到数百万，有创业精神的计算机思想家意识到，通过组织网络上的大量内容，使其对普通人可访问，可以从中获得丰厚的利润。新的搜索引擎层出不穷，都在试图将网络搜索变成一种商业。当然，在这个时候，谷歌公司成立了，从那时起，他们的名字就成为了网络搜索的同义词。

顾客会来到你的网站寻找要购买的东西，根据你的网站和你要销售的产品类型，其中一些人可能甚至不会使用我们在侧边栏中为他们提供的类别列表。他们直接就会点击搜索框，输入他们想要的内容，然后点击搜索，等待结果出现。

在本章中，我们将实现搜索功能，并设置一个非常基本的算法，该算法将搜索关键字与数据库中的产品匹配。我们还将了解 Django 如何通过自定义模型管理器类、一个特殊的分页类来帮助我们将大量结果分散到多个页面，以及 Django ORM API 如何让我们使用 Python 代码构建复杂查询。

## 即时搜索

目前，我将假设你对听我喋喋不休地谈论将使我们的搜索结果变得非常出色和干净的 Django 功能没有兴趣。我将想象你坐在一个即将到来的截止日期上，一些软件经理正在你的脖子上喘气，而你*只* *不关心* 任何事情，除了在 10 分钟内实现搜索功能。

按照你的意愿。

为了创建基本的搜索功能，你需要两样东西。首先，你需要在你的网站上某个地方放置一个搜索表单，最好在每一页上，这样用户就可以轻松地输入一些搜索文本并点击按钮。其次，你需要一个页面，列出包含与用户输入的搜索文本相似文本的字段的产品。

这可以非常容易地实现。以下是一个手写的表单，允许用户输入一些搜索文本并点击按钮：

```html
<form method="get" action="search/results/">
    <label for="q">
        <input type="text" name="q" id="q" />
        <input type="Submit" value="搜索" />
    </label>
</form>
```

如果用户输入“guitar tiddlywinks”，网站将向你的网站上的此路径发出 GET 请求：

`search/results/?q=guitar+tiddlywinks`

现在我们只需要创建一个可以处理此请求的视图函数。它只需要从 URL 中获取搜索文本，并在我们的 `Product` 模型上执行相当简单的查找。以下是一个简单的视图函数（较少的导入语句），它将给我们大致想要的结果：

```python
def results(request):
    search_text = request.GET.get('q','')
    results = Product.objects.filter(name__icontains=search_text)
    return results # 通过 render_to_response，当然
```

虽然它缺乏很多技巧，但这确实返回了一个匹配产品的列表，我们可以在模板中遍历。它使用 `icontains` 字段查找关键字参数检索产品。我们将在下一节中详细介绍这些语法，但评估前面的查询实际上执行了以下 SQL 语句的粗略等效：

```sql
SELECT * FROM products WHERE name LIKE '%search_text%';
```

它对搜索文本和产品名称进行不区分大小写的比较。如果产品名称中包含搜索文本的任何部分，则匹配。

从这些不起眼的开端，我们可以改进我们的方法，创建一些更有吸引力、更适合我们客户的东西。

## 搜索需求

虽然我们在上一节中创建的表单和视图与列出所有结果的模板配合得很好，但简单的 10 分钟或更少的方法有一些缺点。首先，结果并不像它们本可以那样准确。在我们的示例网站上有一个名为“Ruby Axe Guitar”的产品，如果用户输入“ruby”、“ruby axe”或“axe guitar”，它将出现在搜索结果中。如果用户以错误的顺序输入这些关键词，例如如果他们搜索“guitar ruby”，Ruby Axe Guitar 不会出现在搜索结果中，因为我们的解决方案没有在产品名称中找到这个确切短语。

更重要的是，除了产品名称之外，还有许多包含内容和关键词的字段。我们有描述、元关键词和描述，以及产品上的 SKU 字段，我们应该检查它们是否与匹配。

在我们开始匹配多个字段并处理包含多个单词的搜索文本之前，让我们快速看一下我们迄今为止在模型上执行的查询。

## 模型管理器

正如我们所见，Django 帮助您减少需要编写的重复代码量。在编写查询时，一个可以帮助您创建查询的显著功能是创建 Django 模型管理器类。

为了说明这一点，让我们以查询产品数据为例。要获取我们网站上所有的产品，我们可以轻松地创建一个查询，如下所示：

```python
Product.objects.all()
```

此查询将返回我们存储在数据库中的所有 `Product` 模型实例的列表。

然而，每次我们调用查询来加载网站上产品列表时，我们总是对结果应用一个过滤器，以确保我们得到的产品在数据库中都被标记为“活动状态”：`Product.objects.filter(is_active=True)`

到目前为止，我们在几个地方做了这件事。每个页面的导航侧边栏中的类别列表是通过上下文处理器加载的，使用与前面的调用类似的调用。不幸的是，随着时间的推移，网站的增长，这种类型的代码最终会在几个地方重复，这有点愚蠢，因为我们真正做的只是对模型应用一个过滤器。

对模型上的 `objects` 的调用实际上是对模型默认管理器的调用。默认情况下，所有模型都有一个名为 `objects` 的管理器，它映射到该模型的表中的每条记录。

但是，可以覆盖默认管理器并创建自己的，以自定义返回的记录。由于我们将要在几个地方查询我们的 `Category` 和 `Product` 类，并将它们过滤以仅包含活动记录，因此让我们为每个创建自定义管理器类。

进入以下类定义，在 `models.py` 文件中 `Product` 模型类之上：

```python
class ActiveProductManager(models.Manager):
    def get_query_set(self):
        return super(ActiveProductManager, self).get_query_set().filter(is_active=True)
```

然后，在 `Product` 模型类内部，添加以下两行以连接新的管理器类：

```python
objects = models.Manager()
active = ActiveProductManager()
```

有了 `active` 管理器类，现在对 `Product` 类的以下查询是合法的，并返回标记为活动的那些产品：

```python
Product.active.all()
```

连接自己的自定义模型管理器类很有用，但每次你这样做时，你都需要确保你也包括一个明确的默认 `objects` 管理器声明。这是因为一旦你添加了自己的自定义管理器，Django 就不再默认提供 `objects` 管理器。由于我们的一些 Web 项目仍然依赖于 `objects`，我们需要确保它仍然可用。

这是一个很好的例子，比如我们的管理界面，我们仍然希望能够访问和编辑产品，无论它们是否活跃。

在继续之前，让我们将相同的增强功能添加到 `Category` 模型类中。在该模型之上添加以下类定义：

```python
class ActiveCategoryManager(models.Manager):
    def get_query_set(self):
        return super(ActiveCategoryManager, self).get_query_set().filter(is_active=True)
```

然后，在 `Category` 模型类内部，添加以下两行以连接新的管理器类，以及提供默认：

```python
objects = models.Manager()
active = ActiveCategoryManager()
```

现在，无论你在网站上哪里调用 `Category` 类的 `objects` 管理器来过滤掉不活跃的记录，你都可以通过调用 `active` 管理器类来更新它。现在就打开 `catalog_tags.py` 文件并编辑 `category_list()` 函数定义。

自定义管理器类在 Django 中非常有用，但它们可能会被误用。在我们的情况下，我们只想获取活动产品记录，使用管理器来获取我们想要的行是有逻辑意义的。你不希望使用管理器检索或操作单个记录返回的数据。在这些情况下，你只需在模型类定义中使用方法即可，就像我们的 `get_absolute_url()` 方法一样。

## 使用 Q 进行复杂查找

Django 有一些很有用的机制来构建查询。尽管所有的原始 SQL 都被 Django 的 ORM 抽象化了，但我们仍然有很多选项可以调整和调整我们做出的查询，以便得到我们想要的确切结果。快速回顾一下上一节中我们做的例子，以获取与搜索文本匹配的产品的例子：

```python
results = Product.objects.filter(name__icontains=search_text)
```

你可以使用几种不同的方法来过滤结果。这些特殊关键字参数的构造格式为模型上的字段名，后面跟着两个下划线，然后是 Django 提供的一个关键字，以确定参数值与模型上相应的字段匹配。

你可以使用一些不同的关键字来创建这些查询：`contains`、`exact`、`startswith` 和 `endswith`。所有这些都完全符合它们的名称，并且每个都可以用小写字母 `i` 开头，以便进行不区分大小写的比较。`icontains` 是最有用的，因为它执行不区分大小写的匹配，以查看传入的值是否与字段中的任何部分匹配。

当然，有了这种力量，就会带来性能权衡；`icontains` 也是比较运算符中最计算量最大的。

现在问题变成了，我们如何使用所有这些来创建一个将匹配多个字段的查询？在我们的第一个过于简化的例子中，我们仅仅匹配了产品名称，虽然有用，但没有充分利用我为每个产品生成的大量内容，例如描述。

Django 允许你使用以下语法链接你的过滤器：

```python
Product.active.all().filter(name__icontains=text).filter(description__icontains=text)
```

你可以使用这种语法在任意多个字段上链接任意多个过滤器，只要你喜欢。

然而，这不是我们想要的。这段代码的问题在于它太排他性了。当它被评估时，它将查找名称和描述中都有搜索文本的产品，以及我们添加到过滤器链中的任何其他字段。可能有一个产品名称中包含“ruby”，但如果“ruby”这个词不在描述中，那么这个产品就不会匹配。这当然不是用户搜索时预期的行为。

我们想要的做的是使用更包容的方式查询产品结果。我们希望如果产品的*名称*包含“ruby”或*描述*包含“ruby”，以及所有其他字段，那么如果任何一个包含单词“ruby”，产品就会匹配查询。

在 Django 中，通过一系列 `Q` 对象来实现这一点是最简单的方法，它允许你使用 `icontains` 关键字进行相同的查询，但给你选择使用哪个运算符的选项。所以，你可以指定 `OR` 而不是 `AND`。例如，要将前面的查询重构为包括搜索关键字存在于我们指定的任何字段中的产品，我们可以使用以下代码：

```python
Q(name__icontains=word) | Q(description__icontains=word) | Q(… etc …)
```

在这个例子中，管道字符（`|`）是 `OR` 运算符。如果你愿意，可以使用反斜杠字符（`&`）来使用 `AND` 语法过滤查询结果，类似于我们之前通过链接过滤器得到的结果。

现在我们只需要评估我们想在 `Product` 模型上匹配哪些字段。产品名称和描述是肯定的。我们不妨包括元关键词和描述标签的内容，因为它们可能包含有关产品的相关信息。让我们也包含品牌名称，因为人们可能会在搜索中包含产品的品牌名称。最后，有些人可能会根据 SKU 号搜索产品，所以如果搜索词恰好匹配 SKU，我们将返回一个产品。

以下代码块将很好地实现这一点：

```python
word = 'ruby'
products = Product.active.all()
products = products.filter(Q(name__icontains=word) |
                           Q(description__icontains=word) |
                           Q(sku__iexact=word) |
                           Q(brand__icontains=word) |
                           Q(meta_description__icontains=word) |
                           Q(meta_keywords__icontains=word))
```

最后一件事情是要确保我们可以为用户在搜索查询中输入的每个单词都这样做。例如，此示例假设用户在搜索框中输入了一个单词“ruby”。这很好，但请记住，我们需要做的一件事是确保我们的搜索算法可以处理多个单词，以便查询“guitar ruby”仍然会返回 Ruby Axe Guitar，即使列出的字段中没有一个包含特定短语“guitar ruby”。

Python 使这变得非常简单。我们只需要使用内置的 `split()` 方法将查询拆分。在 Python shell 中，这看起来像：

```python
>>> search_text = 'guitar ruby axe'
>>> search_text.split()
['guitar','ruby','axe']
```

这返回了一个单词列表，我们可以遍历并对搜索短语中的每个单词执行前面的查询。

## 搜索结果分页

在我们开始实现搜索之前，我们需要确定如何将大量结果分散到多个页面。基本的搜索适用于较小的网站，但迟早，你的网站可能会增长到拥有数百甚至数千个产品。如果用户输入一个非常常见的搜索词，例如“guitar”，你的网站可能会被迫构建一个非常大的搜索结果页面，包含超过一百个产品缩略图。在这样做之后，他们将被迫坐下来等待，因为你的服务器在努力构建这个巨大的页面，将其发送给他们，然后他们必须坐下来等待，直到最后一个缩略图图像加载完成。

这是完全不能接受的，但幸运的是，Django 提供了一个解决方案，使得将结果集分散到多个页面的过程非常简单：`Paginator` 类。Django `Paginator` 类允许我们限制我们查询的结果数量，每页显示一定数量的结果，允许我们一次获取一页的结果，并提供一些属性，使得构建一系列 HTML 链接变得非常简单，用户可以通过这些链接轻松地浏览结果页面。

对于 Django 开发者来说，使用 `Paginator` 对象是相当简单和容易理解的。

要创建一个，只需传入一个可迭代的对象列表和每页要显示的对象数量：

```python
pager = Paginator(Product.active.all(), 20)
```

然后，如果你想要获取第二页的结果，考虑到每页 20 个产品，这将是从 21 到 40 的结果，你可以进行以下调用：

```python
second_page = pager.page(2)
```

我们实际要编写的代码将更加动态，我们不会为每个页面声明一个单独的变量（例如，`second_page`）。

还有一件事：许多网站在搜索结果页面上包含找到的总结果数。这是一个简单的操作；你只需将以下代码的结果分配给一个变量，然后在页面上某个地方显示它：

```python
matching.count()
```

对于本书中的示例搜索结果页面，我们不会在模板中包含总结果数的计数。但是，如果你想向你的客户展示这个，它只是一个简单的变量，需要包含在模板中。

## 实现搜索

现在我们已经解决了所有这些小问题，我们只需要将这些事情组合起来，使我们的网站可搜索。在本节中，我们将创建一个模型来存储我们的客户在我们的网站上搜索的短语。然后，我们将创建我们的界面搜索表单类。然后，我们将编写代码，它将使用搜索文本检索每个关键字输入的匹配产品结果。最后，我们将创建搜索结果页面的视图函数和模板，它将包括逻辑，通过将大量结果分散到多个结果页面来保持搜索结果页面精简。

首先，让我们创建一个新应用程序来存放我们即将创建的所有这些华丽的新搜索代码：

```shell
$ python manage.py startapp search
```

不要忘记将此新应用程序添加到 `settings.py` 文件中的 `INSTALLED_APPS` 部分。

现在，我们通常首先从模型开始，但在这个案例中，我们不会使用任何模型，对吧？实际上，为了保持我们对客户的脉搏，我们将创建一个非常瘦的模型，该模型将存储每个客户在我们的网站上输入的搜索。即使目前你没有市场营销人员，市场营销人员也会感谢你。

如果你是开发者，并且你有市场营销人员，给他们一个包含网站上已输入的搜索列表的大列表是一个很好的方法来让他们忙碌起来，远离你，这样他们就不会那么频繁地打扰你关于其他事情。

在你的新应用程序中的 `models.py` 文件中，添加以下简单的模型定义：

```python
from django.db import models
from django.contrib.auth.models import User

class SearchTerm(models.Model):
    q = models.CharField(max_length=50)
    search_date = models.DateTimeField(auto_now_add=True)
    ip_address = models.IPAddressField()
    user = models.ForeignKey(User, null=True)

    def __unicode__(self):
        return self.q
```

现在，为了能够查看这些存储的搜索短语，创建一个 `admin.py` 文件，并向其中添加以下代码：

```python
from django.contrib import admin
from ecomstore.search.models import SearchTerm

class SearchTermAdmin(admin.ModelAdmin):
    list_display = ('__unicode__','ip_address','search_date')
    list_filter = ('ip_address', 'user', 'q')
    exclude = ('user',)

admin.site.register(SearchTerm, SearchTermAdmin)
```

现在你可以通过管理界面查看每个存储的搜索，并通过搜索短语、用户或搜索起源的 IP 地址钻取结果。这是一种非常简陋的聚合方法，最终将变成大量数据，但它又快又简单。重要的是数据在那里，这样你就可以在需要时使用它，无论何时何地。

记住，你需要运行 `manage.py syncdb` 来创建相应的数据库表。

### 搜索模块

现在，让我们创建处理查询的实际代码。在新的应用程序中创建一个名为 `search.py` 的新文件，并向其中添加以下代码：

```python
from ecomstore.search.models import SearchTerm
from ecomstore.catalog.models import Product
from django.db.models import Q

STRIP_WORDS = ['a','an','and','by','for','from','in','no','not',
               'of','on','or','that','the','to','with']
```

# 将搜索文本存储到数据库中

## 存储搜索词函数

```python
def store(request, q):
    # 如果搜索词至少有三个字符长，则存储到数据库中
    if len(q) > 2:
        term = SearchTerm()
        term.q = q
        term.ip_address = request.META.get('REMOTE_ADDR')
        term.user = None
        if request.user.is_authenticated():
            term.user = request.user
        term.save()
```

## 获取匹配产品函数

```python
def products(search_text):
    words = prepare_words(search_text)
    products = Product.active.all()
    results = {}
    results['products'] = []
    # 遍历关键词
    for word in words:
        products = products.filter(Q(name__icontains=word) |
                                   Q(description__icontains=word) |
                                   Q(sku__iexact=word) |
                                   Q(brand__icontains=word) |
                                   Q(meta_description__icontains=word) |
                                   Q(meta_keywords__icontains=word))
    results['products'] = products
    return results
```

## 准备关键词函数

```python
def prepare_words(search_text):
    words = search_text.split()
    for common in STRIP_WORDS:
        if common in words:
            words.remove(common)
    return words[0:5]
```

首先，这段代码定义了一个 `STRIP_WORDS` 常量，这是一个包含非常常见词汇的列表，我们可以在执行搜索之前轻松地从实际搜索文本中移除，而几乎不会影响结果的质量或准确性。

第一个函数定义只是将搜索查询存储在数据库中，只要结果本身至少有三个字符长。如果有人出于某种原因搜索字母“`s`”，对我们来说几乎毫无用处或兴趣，所以我们只会费心存储短语，如果它至少是一个完整的单词。

■ **注意** 在第 10 章中，我们将向搜索表单添加一些 JavaScript，以防止客户提交长度小于三个字符的搜索。

跳到最后的函数：`prepare_words()`。这个代码块只是将搜索文本分割成 Python 列表中的每个单独的单词，移除我们在 `STRIP_WORDS` 中定义的常见单词，然后返回单词列表。如果我们移除常见单词后剩余的单词超过五个，我们只返回前五个。这主要是为了确保较长的查询（如果有任何客户实际上为搜索输入了超过五个关键词），不会过度降低搜索查询的性能。虽然我们将其值设置为最大五个，但您可以根据需要调整此值。

中间的函数，`products()`，是我们用来获取与搜索文本匹配的产品的方法。首先，它将搜索文本传递给 `prepare_words()` 函数，以获取搜索关键词作为 Python 列表。然后，我们使用活动的 `Product` manager 类创建网站上的所有产品列表，以及声明一个空的 Python 字典来保存我们的结果集。然后，我们遍历关键词列表，为我们在其中查找搜索关键词的每个字段创建一个过滤器，使用 Django `Q` 对象。

在为每个对象创建此过滤器后，我们使用 Python 的内置 `update()` 方法将此查询添加到结果字典中。请注意，结果字典不包含每个产品的条目。相反，它只有一个条目，称为 `products`，其中包含描述我们即将发送到数据库的查询的 `QuerySet`。然后，最后，我们将结果字典返回给调用代码。

那些对数据库优化有所关注的人可能会对检索所有产品结果并将所有这些过滤器逐个应用于它们的性能影响感到有些担忧。构建此查询的函数的惊人之处在于，它只执行单个 SQL 查询。就一个而言。你信不过我？我们可以使用连接模块查看我们函数的原始 SQL。在项目根目录中从 Python shell 中进入，并输入以下内容：

```bash
$ python manage.py shell
```

```python
>>> from ecomstore.search import search
>>> from django.db import connection
>>> connection.queries
[ ]
>>> search.products('ruby axe guitar')
{'products': [<Product: Groovy-Guitar>, <Product: Ruby Axe Guitar>]}
>>> len(connection.queries)
```

这是使用 Django 语法动态构建查询的伟大之处。你可以花尽可能多的时间构建它们，但直到你调用函数来评估结果，比如在模板中显示它们，你的查询都不会击中数据库。

在完善自己的搜索查询的过程中，`django.db.connection` 对象可以非常有帮助，它允许你通过调用 `queries` 对象并查看它返回的列表来查看 Django ORM 发送到数据库的原始 SQL 输出。

## 搜索模板标签

在我们跳入创建视图函数和模板来存放产品搜索结果之前，我们将创建一些模板包含标签。首先，我们需要创建一个将出现在网站每页左侧列中的搜索框。我们还将创建一个标签来处理结果页上的分页控件，以便如果搜索结果有多页，用户将能够点击到其他页面。

首先，让我们编写搜索框的表单类代码。在您的 `search` 应用目录中创建一个名为 `forms.py` 的新文件，并将以下表单类定义输入其中：

```python
from ecomstore.search.models import SearchTerm
from django import forms

class SearchForm(forms.ModelForm):
    class Meta:
        model = SearchTerm

    def __init__(self, *args, **kwargs):
        super(SearchForm, self).__init__(*args, **kwargs)
        default_text = 'Search'
        self.fields['q'].widget.attrs['value'] = default_text
        self.fields['q'].widget.attrs['onfocus'] = \
            "if (this.value=='" + default_text + "')this.value = ''"
        include = ('q',)
```

这个简单的搜索表单，与我们在前面定义的 `SearchTerm` 模型相关联，仅包含模型中的一个字段：`q` 字段。当表单渲染时，如果表单未绑定，将显示“Search”文本。当用户点击搜索框时，如果文本为“Search”，则文本将消失，以便用户可以输入新的搜索文本。然而，我们已将其定义为，如果用户点击包含搜索文本的框，则不会清除框。

现在，我们将定义处理两个模板标签的函数。在您的 `search` 应用中创建一个名为 `templatetags` 的新目录，并创建两个文件：`__init__.py` 和 `search_tags.py`。打开后者文件，并输入以下代码：

```python
from django import template
from ecomstore.search.forms import SearchForm
import urllib

register = template.Library()

@register.inclusion_tag("tags/search_box.html")
def search_box(request):
    q = request.GET.get('q','')
    form = SearchForm({'q': q })
    return {'form': form }

@register.inclusion_tag('tags/pagination_links.html')
def pagination_links(request, paginator):
    raw_params = request.GET.copy()
    page = raw_params.get('page',1)
    p = paginator.page(page)
    try:
        del raw_params['page']
    except KeyError:
        pass
    params = urllib.urlencode(raw_params)
    return {'request': request,
            'paginator': paginator,
            'p': p,
            'params': params }
```

第一个函数将当前请求对象作为参数。如果搜索框检测到 URL 中存在提交的查询，则将表单绑定到该搜索文本，在表单中渲染搜索字符串。否则，它将回退到我们在表单类中指定的默认文本“Search”。

第二个函数定义接受两个参数，当前请求对象和当前分页对象，我们将在稍后的视图函数中创建它。这个函数做了很多事情；我们需要从 URL 参数中复制参数，以便稍后使用它们在分页标签中构建超链接。从这些参数中，我们提取出如果存在于 URL 中的当前页码。如果它不在 URL 中，我们默认为第一页。然后，我们从分页器检索当前页对象。

然后，对于分页超链接，如果存在，我们从 URL 参数中删除页码，然后对剩余的参数进行 URL 编码。在大多数情况下，这将是 `q` 参数，但我们将其保持灵活，以防我们以后需要向结果页面添加其他参数。

现在，这两个模板包含标签函数依赖于它们对应的模板文件的存在，我们将现在创建这些文件。在您的项目模板目录中添加一个名为 `tags` 的新目录，并添加两个文件。首先，创建 `search_box.html` 并将其添加到文件中：

```html
<form id="search" action="{% url search_results %}" method="get">
    <h3><label for="id_q">Search</label></h3>
    <div style="text-align:right;">
        {{ form.q }}
        <input type="submit" value="Search" />
    </div>
</form>
```

然后，创建 `pagination_links.html` 并将其添加到文件中：

```html
{% if p.has_other_pages %}
    {% if p.has_previous %}
        <a href="{{ request.path }}?{{ params }}&page={{ p.previous_page_number }}">
            &laquo; Previous
        </a>
    {% else %}
        &laquo; Previous
    {% endif %}
    | Page {{ p.number }} of {{ paginator.num_pages }} |
    {% if p.has_next %}
        <a href="{{ request.path }}?{{ params }}&page={{ p.next_page_number }}">
            Next &raquo;
        </a>
    {% else %}
        Next &raquo;
    {% endif %}
{% endif %}
```

`pagination_links.html` 模板文件利用了 `Paginator` 类提供的许多不同方法。首先，整个模板的内容都包含在一个 `{% if %}` 块中，这样链接只有在我们的 `Paginator` 实例中存在其他页面时才会出现。然后，我们检查是否可以提供上一页和下一页，如果可以，则渲染一些指向相应页面的“Previous”和“Next”超链接。如果这些不可用，它们将简单地以文本形式渲染。在这两者之间，我们显示当前页码和总页数，并使用熟悉的行：“Page 1 of 5。”

## 搜索视图和模板

现在我们已经处理了底层结构，我们可以回到表面并创建将此新搜索功能投入使用的模板。首先，让我们定义一个常量变量。打开您的项目 `settings.py` 文件，并在其中添加以下行：

```python
PRODUCTS_PER_PAGE = 12
```

此数字可以是任何您想要的。目前，我们的产品缩略图 div 的 CSS 应该自动限制每行的缩略图数量为四个，因此任何四的倍数都应该返回具有完整行的结果数量。

接下来，在 `search` 应用的 `views.py` 中打开并添加视图函数的代码，该函数将实际执行查询并将结果集返回给用户：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from django.core.paginator import Paginator, InvalidPage, EmptyPage
from ecomstore.search import search
from ecomstore import settings

def results(request, template_name="search/results.html"):
    # 获取当前搜索短语
    q = request.GET.get('q', '')
    # 获取当前页码。如果缺失或无效，则设置为 1
    try:
        page = int(request.GET.get('page', 1))
    except ValueError:
        page = 1
    # 检索匹配的产品
    matching = search.products(q).get('products')
    # 生成分页对象
    paginator = Paginator(matching, settings.PRODUCTS_PER_PAGE)
    try:
        results = paginator.page(page).object_list
    except (InvalidPage, EmptyPage):
        results = paginator.page(1).object_list
    # 存储搜索
    search.store(request, q)
```

# 常规操作…

`page_title = '搜索结果：' + q`

`return render_to_response(template_name, locals(), context_instance=RequestContext(request))`

这里针对单个视图有很多代码，所以让我们一步步来看一下发生了什么。首先，我们从 URL 中获取页码和搜索文本。我们尝试将页码解析为整数，如果出现任何错误，则回退到第一页。如果没有页码，我们也默认为第一页。

然后，我们从之前构建的查询函数中获取查询结果，并使用它来创建一个新的分页器实例。使用我们刚刚解析出的页码，我们在分页器对象上获取当前页，并检索相应的 `object_list`，这是我们匹配产品的列表。

我们存储搜索词，然后返回当前模板给用户。

接下来，我们需要连接 URL。在你的新搜索应用中创建一个名为 `urls.py` 的新文件，并添加以下代码：

```python
from django.conf.urls.defaults import *

urlpatterns = patterns('ecomstore.search.views',
    (r'^results/$','results',{'template_name': 'search/results.html'}, 'search_results'),
)
```

然后在项目根目录中的 `urls.py` 文件内，向 `urlpatterns` 添加以下行：

```python
(r'^search/', include('search.urls')),
```

当然，我们还没有创建这个模板，所以让我们添加这个文件，以便我们的客户能够真正看到产品搜索结果。在你的模板目录中，创建一个新的子目录并命名为 `search`，以对应我们的新应用，并创建一个名为 `results.html` 的新文件：

```html
{% extends "catalog.html" %}
{% load search_tags %}

{% block content %}
<h1>搜索结果：'{{ q }}'</h1>
{% for p in results %}
    {% include 'tags/product_thumbnail.html' %}
{% empty %}
    未找到与这些搜索词匹配的产品。
    ![](img/index-215_1.jpg)
    CHAPTER 8 ■ 实现产品搜索
{% endfor %}
<div class="cb">&nbsp;</div>
{% pagination_links request paginator %}
{% endblock %}
```

你可能还会考虑在没有任何匹配搜索词的情况下添加一些其他内容，例如特色产品或其他推荐商品。（我们将在下一章中探讨如何制作产品推荐。）

最后，我们需要添加的最后一件东西是搜索框本身，在左侧列中，以便客户可以从网站的每个页面进行搜索。打开你的网站目录.html 模板，在 `extends` 指令下方添加一行（但不在 `extends` 指令上方）来加载新的搜索标签：

```html
{% load search_tags %}
```

然后，找到方括号中的占位文本：

`[搜索框在此处]`

并将其替换为新的搜索框标签，传递当前请求对象：

```html
{% search_box request %}
```

现在我们已经在网站上启用了搜索功能。搜索框将出现在每个页面上，如果用户输入一些文本并点击搜索按钮，他们将被带到包含与查询匹配的产品缩略图的搜索结果页面。

如果你网站上还没有那么多产品，并且想测试产品分页是否正确工作，只需将 `PRODUCTS_PER_PAGE` 变量更改为一个远低于 1 或 2 的值，然后尝试进行搜索。如果你有超过一个或两个产品，并且你的查询匹配的数量超过这个数量，你应该能够看到分页链接正在起作用。

图 8-1. 完成的搜索结果页面，每页显示一个产品。

此外，你可能对查看查询发送到数据库的原始 SQL 输出感兴趣。为此，只需将以下代码片段添加到 `results()` 视图函数中，在创建结果 `QuerySet` 的调用下方：

`search_query = results.query`

然后在你的结果模板中，只需在结果下方某处输出变量 `{{ search_query }}`。这将允许你看到实际运行的 SQL 以获取搜索结果。

## 第三方搜索解决方案

我们的搜索解决方案对于小型到中型电子商务网站非常适用，因为它可以找到精确的结果和快速运行。然而，随着您的产品目录增长，您可能需要调整和升级您的搜索算法，以适应它。

我们实施的解决方案确实有一些局限性。最值得注意的是，它不根据单复数变化匹配单词。例如，搜索“rubys”或“rubies”不会匹配 Ruby Axe 吉他，尽管我们在产品名称字段中输入了一些“ruby”的变体。

对于更复杂的情况，例如这种情况，您可能希望实施一个包含全文搜索的解决方案，`MySQL` 和 `PostgreSQL` 数据库引擎都支持全文搜索。一个非常好的解决方案是查看 `django-sphinx`，它允许您将 Django ORM 和您的模型连接到 `Sphinx` 全文搜索引擎。

`django-sphinx` 确实需要您下载和编译 `Sphinx` 源代码。如果您感到不安，您可以考虑使用 `Haystack` 搜索包来代替您的 Django 应用程序。`Haystack` 是一个完全用 Python 实现的搜索解决方案，您可以将它连接到您的模型。

## 总结

在本章中，我们为网站上的产品创建了一个工作的内部搜索解决方案。在这个过程中，我们了解了一些 Django 为开发者提供的额外功能，帮助我们使网站更具可扩展性。`Paginator` 类是一个处理大量查询数据时极其有用的工具。

现在，您可以考虑回到分类页面并添加分页控件。我们还了解了如何使用自定义模型 `Manager` 类来减少 ORM 查询中的重复。

现在，我们已经从网站的不同地方收集了各种类型的数据，我们将在下一章中看看如何将其用于良好的用途，通过使用它来向客户推荐产品。

1 http://code.google.com/p/django-sphinx/
2 http://www.sphinxsearch.com/
3 http://haystacksearch.org/