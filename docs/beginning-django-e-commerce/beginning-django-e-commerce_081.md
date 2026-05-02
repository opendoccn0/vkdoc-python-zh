# 移除常见词汇，限制为 5 个词

def *prepare*words(search_text):

words = search_text.split()

for common in STRIP_WORDS:

if common in words:

words.remove(common)

return words[0:5]

首先，这段代码定义了一个 STRIP_WORDS 常量，这是一个包含非常常见词汇的列表，我们可以在执行搜索之前轻松地从实际搜索文本中移除，而几乎不会影响结果的质量或准确性。

第一个函数定义只是将搜索查询存储在数据库中，只要结果本身至少有三个字符长。如果有人出于某种原因搜索字母“s”，对我们来说几乎毫无用处或兴趣，所以我们只会费心存储短语，如果它至少是一个完整的单词。

■ **注意** 在第 10 章中，我们将向搜索表单添加一些 JavaScript，以防止客户提交长度小于三个字符的搜索。

跳到最后的函数：*prepare*words()。这个代码块只是将搜索文本分割成 Python 列表中的每个单独的单词，移除我们在 STRIP_WORDS 中定义的常见单词，然后返回单词列表。如果我们移除常见单词后剩余的单词超过五个，我们只返回前五个。这主要是为了确保较长的查询（如果有任何客户实际上为搜索输入了超过五个关键词），不会过度降低搜索查询的性能。虽然我们将其值设置为最大五个，但您可以根据需要调整此值。

中间的函数，products()，是我们用来获取与搜索文本匹配的产品的方法。首先，它将搜索文本传递给*prepare*words()函数，以获取搜索关键词作为 Python 列表。然后，我们使用活动的 Product manager 类创建网站上的所有产品列表，以及声明一个空的 Python 字典来保存我们的结果集。然后，我们遍历关键词列表，为我们在其中查找搜索关键词的每个字段创建一个过滤器，使用 Django Q 对象。

在为每个对象创建此过滤器后，我们使用 Python 的内置 update()方法将此查询添加到结果字典中。请注意，结果字典不包含每个产品的条目。相反，它只有一个条目，称为 products，其中包含描述我们即将发送到数据库的查询的 QuerySet。然后，最后，我们将结果字典返回给调用代码。

那些对数据库优化有所关注的人可能会对检索所有产品结果并将所有这些过滤器逐个应用于它们的性能影响感到有些担忧。构建此查询的函数的惊人之处在于，它只执行单个 SQL 查询。就一个而言。你信不过我？我们可以使用连接模块查看我们函数的原始 SQL。在项目根目录中从 Python shell 中进入，并输入以下内容：

$ python manage.py shell

>>> from ecomstore.search import search

>>> from django.db import connection

>>> connection.queries

[ ]

>>> search.products('ruby axe guitar')

{'products': [<Product: Groovy-Guitar>, <Product: Ruby Axe Guitar>]}

>>> len(connection.queries)

这是使用 Django 语法动态构建查询的伟大之处。你可以花尽可能多的时间构建它们，但直到你调用函数来评估结果，比如在模板中显示它们，你的查询都不会击中数据库。

在完善自己的搜索查询的过程中，django.db.connection 对象可以非常有帮助，它允许你通过调用 queries 对象并查看它返回的列表来查看 Django ORM 发送到数据库的原始 SQL 输出。

搜索模板标签

在我们跳入创建视图函数和模板来存放产品搜索结果之前，我们将创建一些模板包含标签。首先，我们需要创建一个将出现在网站每页左侧列中的搜索框。我们还将创建一个标签来处理结果页上的分页控件，以便如果搜索结果有多页，用户将能够点击到其他页面。

首先，让我们编写搜索框的表单类代码。在您的 search 应用目录中创建一个名为 forms.py 的新文件，并将以下表单类定义输入其中：

from ecomstore.search.models import SearchTerm

from django import forms

class SearchForm(forms.ModelForm):

class Meta:

model = SearchTerm

def __init__(self, *args,* *kwargs):

super(SearchForm, self).__init__(*args,* *kwargs)

default_text = 'Search'

self.fields['q'].widget.attrs['value'] = default_text

self.fields['q'].widget.attrs['onfocus'] =

"if (this.value=='" + default_text + "')this.value = ''"

include = ('q',)

这个简单的搜索表单，与我们在前面定义的 SearchTerm 模型相关联，仅包含模型中的一个字段：q 字段。当表单渲染时，如果表单未绑定，将显示“Search”文本。当用户点击搜索框时，如果文本为“Search”，则文本将消失，以便用户可以输入新的搜索文本。然而，我们已将其定义为，如果用户点击包含搜索文本的框，则不会清除框。

现在，我们将定义处理两个模板标签的函数。在您的 search 应用中创建一个名为 templatetags 的新目录，并创建两个文件：__init__.py 和 search_tags.py。打开后者文件，并输入以下代码：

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

第一个函数将当前请求对象作为参数。如果搜索框检测到 URL 中存在提交的查询，则将表单绑定到该搜索文本，在表单中渲染搜索字符串。否则，它将回退到我们在表单类中指定的默认文本“Search”。

第二个函数定义接受两个参数，当前请求对象和当前分页对象，我们将在稍后的视图函数中创建它。这个函数做了很多事情；我们需要从 URL 参数中复制参数，以便稍后使用它们在分页标签中构建超链接。从这些参数中，我们提取出如果存在于 URL 中的当前页码。如果它不在 URL 中，我们默认为第一页。然后，我们从分页器检索当前页对象。

然后，对于分页超链接，如果存在，我们从 URL 参数中删除页码，然后对剩余的参数进行 URL 编码。在大多数情况下，这将是 q 参数，但我们将其保持灵活，以防我们以后需要向结果页面添加其他参数。

现在，这两个模板包含标签函数依赖于它们对应的模板文件的存在，我们将现在创建这些文件。在您的项目模板目录中添加一个名为 tags 的新目录，并添加两个文件。首先，创建 search_box.html 并将其添加到文件中：

<form id="search" action="{% url search_results %}" method="get">

<h3><label for="id_q">Search</label></h3>

<div style="text-align:right;">

{{ form.q }}

<input type="submit" value="Search" />

</div>

</form>

然后，创建 pagination_links.html 并将其添加到文件中：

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

分页 _links.html 模板文件利用了 Paginator 类提供的许多不同方法。首先，整个模板的内容都包含在一个{% if %}块中，这样链接只有在我们的 Paginator 实例中存在其他页面时才会出现。然后，我们检查是否可以提供上一页和下一页，如果可以，则渲染一些指向相应页面的“Previous”和“Next”超链接。如果这些不可用，它们将简单地以文本形式渲染。在这两者之间，我们显示当前页码和总页数，并使用熟悉的行：“Page 1 of 5。”

搜索视图和模板

现在我们已经处理了底层结构，我们可以回到表面并创建将此新搜索功能投入使用的模板。首先，让我们定义一个常量变量。打开您的项目 settings.py 文件，并在其中添加以下行：

PRODUCTS_PER_PAGE = 12

此数字可以是任何您想要的。目前，我们的产品缩略图 div 的 CSS 应该自动限制每行的缩略图数量为四个，因此任何四的倍数都应该返回具有完整行的结果数量。

接下来，在 search 应用的 views.py 中打开并添加视图函数的代码，该函数将实际执行查询并将结果集返回给用户：

from django.shortcuts import render_to_response

from django.template import RequestContext

from django.core.paginator import Paginator, InvalidPage, EmptyPage

from ecomstore.search import search

from ecomstore import settings

def results(request, template_name="search/results.html"):



