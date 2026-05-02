# -*- coding: utf-8 -*-

from django.db.models import permalink, signals

from google.appengine.ext import db

from ragendja.dbutils import cleanup_relations

class Category(db.Model):

name = db.StringProperty()

description = db.TextProperty()

created_at = db.DateTimeProperty(auto_now_add=True)

updated_at = db.DateTimeProperty(auto_now=True)

is_active = db.BooleanProperty(default=True)

class Meta:

verbose_name_plural = 'Categories'

def __unicode__(self):

return self.name

@permalink

def get_absolute_url(self):

return ('store_category', (), { 'category_key': self.key()})

@property

def products(self):

return Product.gql('WHERE category = :1', self.key())

class Product(db.Model):

name = db.StringProperty()

description = db.TextProperty()

created_at = db.DateTimeProperty(auto_now_add=True)

updated_at = db.DateTimeProperty(auto_now=True)

is_active = db.BooleanProperty(default=True)

CHAPTER 16 ■ DJANGO ON GOOGLE APP ENGINE

is_featured = db.BooleanProperty(default=False)

price = db.FloatProperty()

category = db.ReferenceProperty(Category)

def __unicode__(self):

return self.name

@permalink

def get_absolute_url(self):

return ('store_product', (), { 'product_key': self.key()})

如果你之前使用过 Django 模型，这应该看起来相当相似。只有几个不同之处。首先，请注意，我们的模型类是 db.Model 的子类，这是 App Engine 数据存储的基类。此外，我们在模型上声明的字段类型不同，并且特定于 App Engine。例如，对于较小的字符串值，你应该使用 db.StringProperty，就像 Django 模型上的 models.CharField 一样。同样，对于可能非常长的大量文本，你应该使用 db.TextProperty，它类似于 models.TextField。

App Engine 中没有对应于每个 Django 模型字段类型的字段类型，但基本类型都有，应该能满足你大部分需求。我们不得不做的一个小调整是，产品价格现在在模型上是一个浮点字段，而不是 Django 的十进制字段。

更重要的是，我们指定 Category 和 Product 模型之间关系的方式。不幸的是，App Engine 补丁还不支持使用管理界面在 Django 模型之间使用多对多关系（我希望能很快实现）。目前，为了保持简单，我在类别和产品之间创建了一个基本的单对多关系；也就是说，一个类别可以有多个产品，但每个产品只属于一个类别。

让我们看看如何使用 App Engine 语法来完成这项工作。为了理解它是如何工作的，我们需要对 App Engine db.Model 类有一些背景知识。在每个模型实例在 App Engine 的数据存储中保存后，为每个模型实例生成一个唯一键。这个键实际上是 google.appengine.db.Key 类的一个实例。每个键包含模型实例的 ID 字段、应用（例如，store）和模型类的组合名称，以及你的 Django 应用（例如，mybluedjango）的名称。因此，这个键保证了在所有模型实例中都是唯一的，不仅限于你的 App Engine 应用，还适用于其他所有应用。

你可以通过在实例上调用 key() 方法来获取模型实例的键实例。我们这样做是为了构建页面的 URL。在 URL 和模板的上下文中使用时，键实例会被转换为 unicode 字符串。你可能想知道为什么我们不直接使用具有关键词丰富 URL 的 slug 字段；原因是无法对 db.Model 字段应用唯一约束。创建一个作为 slug 字段的 StringProperty 字段是一个坏主意，因为它可能会导致多个模型实例具有相同的键。

为了创建关系，我们在 Product 模型上创建了一个 ReferenceProperty，它引用 Category 模型类。在每个 Product 实例上，这将作为一个外键字段，引用相关类别实例的键值。然后，在 Category 模型上，我们创建了一个名为 products 的自定义方法，它检索分配给该类别的所有产品。注意这个函数上的属性装饰器，所以这个方法实际上是不可调用的。

因为我们想通过 Django 管理界面使用这些模型，所以我们需要将这些模型注册到管理站点。为此，在你的 store 应用程序中创建一个名为 admin.py 的文件，并将以下代码输入其中：

from django.contrib import admin

from store.models import Product, Category

class CategoryAdmin(admin.ModelAdmin):

list_display = ('name', 'description', 'created_at', 'updated_at')

exclude = ('created_at', 'updated_at')

admin.site.register(Category, CategoryAdmin)

class ProductAdmin(admin.ModelAdmin):

list_display = ('name', 'description', 'created_at', 'updated_at')

exclude = ('created_at', 'updated_at')

admin.site.register(Product, ProductAdmin)

在继续之前，让我们创建网站左侧列中的类别列表。在 store 中创建一个名为 templatetags 的目录，并在其中添加两个文件：标准的 __init__.py 和一个 store_tags.py 文件。在后者中，添加以下内容：

from django import template

from google.appengine.ext import db

from store.models import Category

register = template.Library()

@register.inclusion_tag("store_category_list.html")

def category_list():

query = db.Query(Category)

query.filter('is_active = ', True)

query.order('name')

categories = query.fetch(20)

return {'categories': categories }

这引用了一个尚不存在的模板文件。在 templatetags 旁边，应该还有一个名为 templates 的目录。这是我们放置 store 应用程序所有模板文件的地方。在它里面，创建一个名为 store_category_list.html 的文件，并添加以下代码用于链接：<h3>类别</h3>

<ul id="category_list">

{% for category in categories %}

<li>

<a href="{{ category.get_absolute_url }}">

{{ category.name }}

</a>

</li>

{% endfor %}

</ul>

这里没有什么新的内容。对于那些注意到我们刚刚创建的模板目录不是我们项目中的 TEMPLATE_DIRS 元组的一部分的人：这是一个很好的观察。但是，不要担心这个问题。我将在我们创建每个应用程序的模板文件时进一步讨论这个问题。

让我们回到 category_list() 函数的实际代码。db.Query(Category) 生成一个 google.appengine.db.Query 的实例，它表示所有 Category 实例，我们可以从中查询 Category 实例。类似于 Django 语法，你还可以使用一个名为 filter() 的方法来根据你指定的某些标准来缩小查询对象的结果集。我们之前使用的 filter() 方法创建了一个只返回 is_active 为 True 的类别的查询对象。

你还可以使用 order() 方法并传递一个字段名来指定查询对象将如何排序其结果。就像 Django 一样，你可以在字段名前加一个连字符 (-) 来反转顺序：>>> query.order('-name')

一旦你有了查询对象，你需要调用一个实际执行你刚才构建的查询的方法。例如，在查询对象上调用 get() 方法将返回一个结果：它找到的第一个结果。因为有多于一个的类别，这显然是不够的。

当你对一系列结果感兴趣时，你应该使用 fetch() 方法。fetch() 方法是...




方法要求您传入一个整数值，表示您希望返回的结果数量。在我撰写本文时，使用 fetch() 方法可以查询的最大结果数量为 1,000。您不能简单地查询数据存储中的每个模型实例。

在项目中正确使用 fetch() 方法需要使用第二个可选参数，您可以传递一个表示偏移量的参数。使用它，您可以在多个页面上分页显示结果，就像我们在第 8 章构建搜索结果页面时做的那样。第一个结果的偏移量始终为零。因此，要获取前 20 个结果，您可以执行以下查询：>>> query.fetch(20, 0)

默认情况下，偏移量为零，因此这与调用 query.fetch(20) 相同。现在，如果您想获取下一个 20 个结果，您将使用以下内容：>>> query.fetch(20, 20)

这将检索 20 个实例，从第 21 个结果开始。要获取第三页，从第 41 个结果开始，您将使用偏移量 40：

>>> query.fetch(20, 40)

以此类推。您可以使用基于您要检索的记录页码的非常简单的数学方法来自动化此过程。偏移量使用以下公式计算：

OFFSET = RESULTS_PER_PAGE * (PAGE_NUMBER - 1)

对于本章中的简单示例，我将限制我的查询到前 20 个结果，并将 20 的值硬编码在我的 fetch() 方法中。然而，对于任何规模较大的项目，您应该付出额外的努力来实现分页系统，这样结果数量就不会散布在您网站上的所有 fetch() 方法调用中。

为了完成基本模板文件，我们需要添加一些 CSS，以美化我们刚刚创建的基本模板。在您的项目中，应该有一个名为 media 的目录。打开该目录中的 look.css 文件，清空内容，并替换为以下 CSS：*{padding:0;margin:0;}

body{font-family:Verdana;font-size:0.9em;}

.bn{border:none;border:0;}

.fl{float:left;}.fr{float:right;}

.cb{clear:both;}

div#main{width:100%; }

div#middle{width:900px;

margin: 0 auto; }

第 16 章 ■ DJANGO 在 GOOGLE APP ENGINE

div#banner{height:100px;

background-color:green;

position:relative; }

div#banner h1{padding-top:25px;

padding-left:10px; }

div#banner h1 a{color:White;

text-decoration:none;

font-size:2em; }

div#navigation{position:absolute;

bottom:0;

right:0;

padding:5px; }

div#navigation a{color:yellow;

font-weight:bold; }

div#sidebar{float:left;

width:200px;

padding-top:10px;

text-align:left; }

h3{background-color:Maroon;

color:White;

font-size:1.0em;

padding:3px;

font-weight:bold; }

div#content{float:left;

width:700px; }

div#padderIEcontent{padding:10px;

padding-left:30px; }

h1, summary{font-size:1.3em;

font-weight:bold; }

ul#category_list{list-style:None;

padding:0;

margin:0;

padding-left:5px; }

ul#category_list li a{color: Maroon;

text-decoration:None;

font-weight:bold; }

ul#category_list li a:hover{text-decoration:underline; }

布鲁贝克购物车应用

我们几乎完成了关于使用 Python 编程语言和 Django 创建网站的一本书，到目前为止，还没有提到老式爵士乐手或约翰·克利斯托夫的引用。我为这一点道歉。作为一种悔改的行为，我将使用我最喜欢的爵士乐手之一戴夫·布鲁贝克的名字来命名我们将用于在 App Engine 上管理购物车信息的购物车应用。

在您的项目中创建一个名为 brubeck 的应用。您现在肯定知道了这个步骤；我们将从在 models.py 中创建一些模型类开始：

