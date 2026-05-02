# 在部署到生产环境之前改为 true

ENABLE_SSL = False

现在，我们可以在我们的 URL 中使用这个 ENABLE_SSL 布尔变量。这样，当我们部署到生产环境并准备好通过 HTTPS 开始服务页面时，我们只需将这个值简单地改为 True，它就会应用到我们指定的位置。

DRY 模型和表单

到目前为止，我们已经为我们的数据创建了模型，并在上一章创建了一个表单来添加产品到购物车。这很简单，大部分表单到模型的交互都是由我们的 Django 管理界面处理的。当你开始做更重要的工作，比如创建一个用于捕获订单数据的结账表单，这些数据最终会进入订单模型时，你会发现你重复了很多工作。

例如，订单数据和表单的模型都将包含运输和账单地址信息。这意味着在模型上，你可能会创建一些字段来存储这些数据，然后在表单中，你会创建一些字段，这些字段可能具有完全相同的名称。当你从表单实例中获取用户数据时，你最终会将这些值从每个表单字段复制到模型上的字段。

4 http://www.djangosnippets.org/snippets/85/

第 5 章 站点结账与订单

显然，这比我们应该做的要多。Django 的创建者意识到了这一点，并通过使用 ModelForm 提供了一种非常实用的解决方案。一旦你定义了一个模型，你就可以创建一个基于你的模型中列出的字段创建的表单。你可以排除模型中你不希望显示在表单上或进行验证的字段，为你的表单添加不在模型中的字段，并轻松地将你的模型的一个实例保存到用户发送给你的表单中。

让我们快速看一下这个是如何工作的。回顾一下上一章的代码。我们的 CartItem 模型和我们的 ProductAddToCartForm 是两个具有重叠的类。它们都定义了一个名为 quantity 的字段，这些字段指的是相同的数据。表单应该从用户那里获取它，然后通过一些 Python 代码，我们将其放入模型的实例中。

现在，*不要*实际坐在那里开始修改我们在上一章中编写的代码，因为我们在上一章中编写的代码是*好的*。但是，让我们通过这种方式来了解 ModelForm 的使用方法。

以下是我们的 CartItem 模型类的摘要，省略了导入语句、方法、属性和 Meta 类：

class CartItem(models.Model):

cart_id = models.CharField(max_length=50)

date_added = models.DateTimeField(auto_now_add=True)

quantity = models.IntegerField(default=1)

product = models.ForeignKey(Product, unique=False)

现在，假设我们想要充分利用我们的 ModelForm 选项。我们会创建一个继承自 ModelForm 的表单类，并在内部 Meta 类中指定其关联的模型：

class ProductAddToCartForm(forms.ModelForm):

class Meta:

model = CartItem

fields = ('quantity',)

现在，因为我们已经从 ModelForm 中派生出来，并将其附加到 CartItem 模型上，所以表单将包含模型中的字段。我们可以在产品页面上创建这个表单的实例，在这种情况下，它将只包含 quantity 字段，因为我们已经在我们的 Meta 类中明确说明了这一点。

当你有一个具有十几个或更多字段且需要表单来反映模型中的字段时，这种方法可以节省你很多时间。

棘手的部分在于当我们想要将填充的表单实例从我们的 POST 请求中取出并保存到模型的实例中时。ModelForm 的表单子类实例有一个名为 save()的方法，它返回并存储数据库中的模型实例。

您应该在尝试在表单上调用 save()之前确保表单是有效的：

if my_form.is_valid():

cart_item = my_form.save()

现在，对表单实例上的 is_valid()方法的调用将不起作用，并引发 ValueError 异常。尽管*表单*是有效的，但*模型*要求在将数据保存到数据库之前，cart_id 和 product 字段必须具有值。因此，您需要在保存之前在模型上操作字段。

save()方法接受一个名为 commit 的可选关键字参数。默认情况下，这是 True，但如果你明确将其值设置为 False，那么 save()将等待你在调用 save()第二次之前实际上将其存储在数据库中。在这两次调用 save()方法之间，您可以更改模型上字段的值，使其成为您想要的任何值：

cart_item = CartItem()

my_form = ProductAddToCartForm(request, request.POST, instance=cart_item)

if my_form.is_valid():

cart_item = my_form.save(commit=False)

cart_item.cart_id = get*cart*id_function()

cart_item.product = Product.objects.get(slug=product_slug)

cart_item.save()

在这里，我们创建了一个新的空购物车项，一个“添加到购物车”表单的实例，该实例绑定到我们的 POST 数据和 cart_item 对象，检查表单是否有效，如果是，则使用带有 commit 设置为 False 的 save()方法将表单中的值填充到 cart_item 对象中。然后，在实际保存到数据库之前，我们设置 cart_id 和 product。

在这种情况下，使用 ModelForm 而不是像上一章那样将表单和模型类解耦，我们没有节省很多代码。当我们到达结账页面的订单表单时，使用这种方法将节省我们大量的工作。

记录在案，你不能像验证表单那样在代码中验证 Django 模型。5 没有可以在模型实例上调用以确保其包含的数据与模型约束一致的方法 is_valid()。因此，您需要手动跟踪和验证您计划在保存模型之前排除的任何必需模型字段。这有点容易出错，但对我们将在订单表单中使用的少量字段来说，这是一个我们可以轻松管理的小问题。

安全 HTTP 请求

在上一章的前半部分，我们使用 Python urllib2 模块提交了我们的 HTTP 请求到 Google Checkout。当我们提交信用卡数据时，它需要通过 HTTPS 安全地提交。

为了做到这一点，并且为了培养我们的 Python 技能，我们将从 urllib2 模块转向使用不同的模块来创建网络连接。

为了提交敏感数据，我们将使用 Python httplib 模块。它具有略微不同的语法，我们将在下面非常快速地介绍它。以下代码块创建了一个到 Authorize.Net 测试站点的安全连接，端口 443，创建并定义了远程站点的 post 方法和路径，添加了一些标题，发送请求，然后读取响应：

cn = httplib.HTTPSConnection('test.authorize.net',443)

cn.putrequest('POST','*gateway*transact.dll')

cn.putheader('contenttype','application/x-www-form-urlencoded')

cn.putheader('content-length', len(data))

cn.endheaders()

cn.send(data)

response = cn.getresponse()

return response.read()

不要担心我们还没有定义名为 data 的变量。在我们的实际调用中，它将包含我们参数的 URL 编码版本，这些参数将被处理。这段代码通过端口 443 安全地提交了一个到 https://test.authorize.net*gateway*transact.dll 的 POST 请求。

5 在我编写这个（Django 1.1）的时候，模型验证正在为未来的发布做准备。

第 5 章 站点结账与订单

我们可以通过利用 HTTPSConnection 对象的 request()方法来重构这段代码，如下所示：

cn = httplib.HTTPSConnection('test.authorize.net',443)

cn.request('POST', '*gateway*transact.dll', data, headers)

return cn.getresponse().read()

其中，变量 headers 是一个 Python 字典，定义了我们之前的两个请求标题。第一个代码块虽然更长，但在调试目的上可能很有用。

信用卡交易

在我们开始讨论集成支付网关之前，我们需要了解一下一些背景知识。

当你进行电子商务时，你可以使用几种类型的交易，而你选择使用哪种类型将取决于你的业务需求。以下是你应该熟悉的四个术语：

*授权:* 当你*授权*客户信用卡上的金额时，你正在检查客户在其账户上是否有足够的可用信用来覆盖你授权的金额。这在你想要检查客户在结账时是否有足够的信用来支付你的交易，然后稍后再次向他们收费时很有用。

*捕获:* *捕获*资金实际上启动了资金从客户账户转移到你的账户。捕获资金发生在授权之后。

*取消:* 在金额被授权或授权和捕获之后，你有权在资金转移发生之前*取消*交易。也就是说，在资金转移发生之前，如果你取消交易，整个交易都将取消。

*信用:* 可以对之前已结算的交易发出*信用*。因此，在你从客户那里收到钱之后，你可以通过支付网关进行退款。

我们将使用 Authorize.Net 作为处理我们的信用卡交易的支付网关，它使整个过程变得非常简单。在每次使用新的信用卡数据对他们的 API 进行初始调用之后，他们都会向我们颁发一个交易 ID，这是一个我们可以用于在随后的 API 调用中引用该交易的唯一值。

因此，我们可以通过调用 Authorize.Net 的 API 执行*授权*，他们将以成功代码响应并给我们一个交易 ID。稍后，当我们去*捕获*这些资金时，我们可以提交该交易 ID 到网关，他们将把我们当前的捕获与之前的授权关联起来。

在我们的示例中，事情实际上会简单得多。Authorize.Net 允许一次性进行授权和捕获资金，因此在本章中，我们不需要先授权，然后稍后捕获。我们将简单地在我们收到用户的订单信息时执行一个交易。

![](img/index-154_1.jpg)

第 5 章 站点结账与订单

使用 Django 进行订单结账

在我们深入研究代码之前，我们需要做的第一件事是在我们的支付网关中为处理信用卡交易申请一个测试账户。正如我提到的，我们将使用 Authorize.Net 作为我们的支付网关，在您开始真正测试我们将要实施的结账过程之前，您需要先申请一个账户。

由于有些人可能在我们真正开始编码之前会阅读本章的其余部分，我建议您在开始阅读之前现在就去申请测试账户。

在过去的几年里，我多次为 Authorize.Net 申请了测试账户，每次都需要大约一天的时间才能批准我的账户并发送一些我可以用来放置测试订单的凭据。因此，我强烈建议您现在就去申请，等到您真正开始编写代码时，您将有一些可用的测试凭据。

申请 Authorize.Net 测试账户

您可以在 http://developer.authorize.net/testaccount/申请 Authorize.Net 测试账户。与 Google Checkout 一样，您将需要提供一些个人信息，以及一些关于您的公司及其基本信息的简要描述，以及您计划如何使用账户的简要说明。

***图 5-8.** 在 Authorize.Net 申请测试账户.*

当您到达要求您选择测试账户类型的部分时，您想要选择“无卡（CNP）”。在互联网上发生的信用卡交易，当你不能轻易验证使用卡的人实际上是否拥有该卡时，被称为无卡交易。CNP 交易与在零售店发生的 Card Present 交易不同，在 Card Present 交易中，持卡人和卡都在场，因为 CNP 交易的风险更高。它们更有可能被欺诈。

与 Google Checkout 一样，Authorize.Net 并非完全免费。在使用此服务之前，您应该了解生产账户适用的费用，并确保您遵守服务条款。但是，请放心，在您使用测试账户期间，您不会收取任何费用。

一旦您的账户被批准，Authorize.Net 将发送一份您可以用来放置测试订单的虚拟信用卡列表。

在您完成注册并发送请求后，您可以坐下来等待接受电子邮件到达您的收件箱。不，等等，你不能，因为我们还有很多工作要做。把这件事放在一边，让我们开始编写我们的模型。

第 5 章 站点结账与订单

订单信息模型

如果您已经走到这一步，我们在创建订单模型时将不会遇到很多新的概念。我们将为订单信息创建两个模型：Order 和 OrderItem。

Order 将包含我们处理订单所需的所有信息，例如与订单相关的运输、账单和其他联系信息。我们还将花时间存储日期、IP 地址，如果用户已登录，则引用用户。在下一章设置用户账户之前，所有订单都将是无名的，不与账户相关联，但我们将设置它以便在信息可用时捕获信息。

对于每个订单的 ID，我们将默认使用数据库设置的 ID 字段。这可能不是你想要的，所以你可以自由地创建自己的生成顺序订单号的方法。

此外，我们将为 Orders 提供一个状态字段，该字段将描述订单在结账步骤列表中的位置。这将是我们模型定义中的枚举类型，将有四个值，类似于 Python 常量变量。通常，Python 中的常量使用全部大写字母命名的名称定义，就像我们在 settings.py 中创建的变量一样。以这种方式在模型上定义状态可以使我们的代码对开发人员来说更容易阅读。稍后，如果我们需要编写一行代码来检查订单是否已取消，我们可以编写以下代码来开始 if 块：if order.status == Order.CANCELLED:

这比在 if 块中使用字符串要好得多。例如，像这样的代码：

if order.status == 'Cancelled':

更容易出错，因为你可能会拼错“cancelled”这个词，或者使用不一致的大小写策略。将已取消订单的值定义一次，并使用模型定义中的值来评估它们，可以使代码更加健壮。

每个状态都映射到一个相应的整数值。状态将存储在名为 status 的字段中，该字段将存储在数据库中，但当我们在我们用户界面中引用它时，我们将看到更友好的状态文本。

OrderItem 将包含与购物车中的每个项目相关的信息。这基本上只是逐个复制我们上一章创建的 CartItem 模型类。然而，我们将为每个订单项存储产品的价格。这样，如果产品的价格在 Product 模型中发生变化，我们仍然有产品在订单放置时的价格。OrderItem 将有一个外键引用其父 Order 实例。

打开位于结账应用目录中的 models.py 文件，并输入以下两个模型定义：

from django.db import models

from django import forms

from django.contrib.auth.models import User

from ecomstore.catalog.models import Product

import decimal

class Order(models.Model):



