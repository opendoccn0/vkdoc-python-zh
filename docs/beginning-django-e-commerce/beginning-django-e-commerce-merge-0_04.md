# 第 4 章 **购物车**

任何做过网上或线下购物的人都会理解购物车的概念。它允许顾客浏览你的产品，从你的目录中聚集一些产品，然后，一旦他们得到了他们想要购买的所有东西，就可以带着购物车中的所有商品进行结账。

在本章中，我们将创建一个购物车，用户可以将其目录中的产品添加到购物车中。我们将创建购物车页面，用户可以查看他们的选择，调整任何购买数量，或删除任何商品，然后再开始结账过程。

在这个过程中，我们将更深入地了解 Django 模板系统，以及您如何通过自己的自定义模板过滤器和模板标签来扩展 Django 的模板系统。

购物车需求

在我们编写购物车模型和创建模板之前，让我们快速编写一个规范，概述我们的购物车需求的基本内容，并简要谈谈会话的目的。

我将快速编写一份文档，作为我们购物车所需功能概述。请随意编写自己的文档，并记住，由于许多不同的原因，您的文档可能最终会与我的大不相同。我唯一要给你的一些建议是，将您的购物车称为“购物车”。虽然您可能认为提出一个适合您网站特定主题的不同隐喻是个好主意，但我强烈建议您不要这样做。

我记得在一个卖工具和园艺设备的电商网站上购物，他们把购物车称为“手推车”。当然，这很可爱，但大多数网络购物者都熟悉购物车隐喻。当他们购物完毕并准备结账时，他们会扫描您的网站以找到购物车，以便完成他们的购买，但如果他们看到的是“手推车”，总有可能让其中一些人对此感到困惑。五金店不会给你一个手推车来购物，那么我们为什么还要在网上商店中发挥创意呢？

如果您想摆脱常规名称并选择一个稍微有点古色古香的名字，我相信“篮子”是“购物车”的第二个选择。

无论如何，这里是我对购物车需求的快速概述。就像第一章一样，我的功能规范不受任何组织正式程序或官僚程序的约束，所以它可能听起来像是不成体系的胡言乱语。然而，为了自卫，我想指出，我的规范是非常*易于阅读的胡言乱语*：

“购物车链接必须出现在每个页面上。此链接应包含关于购物车中有多少商品的快速总结，也许是一个小型的购物车图标？这需要在每个页面上，这样无论用户在哪个页面上，他们都能快速而无需任何困惑地找到结账的方法。一旦他们点击购物车链接，他们应该被带到购物车页面，在那里他们可以查看他们的商品并编辑数量或删除单个商品。只有当购物车不为空时，才应出现结账链接。重要提示：用户，即使是未注册或未登录的匿名用户，也应该能够将商品添加到他们的购物车中。”

非常简单直接。如果您的规范比这更复杂，您可能需要将其分解成几个部分。

正如我在上一章中提到的，从数据开始，设置模型的架构和关系，然后从这个基础上开发其余的网站通常是您最好的选择。在我们跳入模型之前，关于网站如何跟踪匿名访客的快速理论是必要的。

会话简介

您知道什么是会话以及为什么网络开发者使用它们吗？您知道吗？好吧，您已经摆脱了困境，请随意跳到下一节，您应该不会遇到任何问题理解正在发生的事情。其他人将不得不阅读以下故事。

我住在加利福尼亚州，这里是世界上剩余的 98%的仍在使用的 1970 年代花饰大众 VW 面包车的家园。让我们想象一下，有一天，一辆面包车的司机在高速公路上挡住了我，我对此感到非常气愤。我决定给州长写封信，让他知道我认为他应该禁止 VW 面包车在加利福尼亚州的公路和高速公路上行驶，如果只是为了让我感到无聊并抱怨，这也是一个原因。

因此，我给阿诺德·施瓦辛格州长（是的，我不得不查找如何拼写这个名字）写了一封信，告诉他那些讨厌的 VW 面包车多么让我烦恼，并给他一些我的想法。我在信封上写上他的地址，然后把信扔进邮箱，然后坐在我的手上一边耐心地等待他的回复。

一周后，施瓦辛格先生的回信出现在我的邮箱里，我急切地打开它。

不，他回信说，他不会禁止 1970 年代的 VW 面包车，这是他听过的最愚蠢的事情。他还恳求我找一份工作，这样我就不会担心路上是什么类型的汽车了。

现在，我可能对他们的回复有点不高兴，并想告诉他我对这件事的看法。但请注意，我唯一能做的就是给他再写一封信。这时，通信线路已经结束。通信已经完成。我已经向他发送了一个请求，他已经回复了，现在我的整个消除 VW 面包车的计划几乎已经失败。我唯一能尝试重新启动整个流程的方法是从头开始，再写一封信。

然而，让我们想象一下，阿诺德·S 每天都会收到大量的信件，他会给每一封信都写一封私人回复。在回复每一封信后，他会立即扔掉原始信件，并忘记发送给他的人的名字。他只是不费心保留任何信息。这就是互联网的工作方式。整个系统都是基于客户端和服务器之间的请求-响应系统，有点像我给阿诺德写 VW 故事。当你输入 http://www.google.com/到你的浏览器地址栏并按 Enter 键时，你正在向 Google（作为服务器）发送一个请求（作为客户端），Google 将接收你的请求，然后给你一个响应。

想想看，就像把一个橡皮弹球扔到墙上：球不会静止，直到它回到你的手中。

这不应该太令人震惊，因为这就是上一章中你的视图函数所做的事情。它们接受一个名为“请求”的参数，然后返回一个“响应”。在响应之后，不再有任何开放的通信线路。这是为了节省服务器连接。Web 服务器通常对其可以打开的并发连接数有限制。如果每个网站访客都从 Web 服务器获得自己的专用连接，服务器的性能就不会很好。此外，只打开足够长的时间来传输信息，然后尽快关闭连接，可以节省带宽，这是互联网上昂贵且非常有限的资源。

与您在 Windows 上安装并使用的常规桌面程序（如 Excel）进行对比。当您使用安装在您本地机器上的东西时，并且不在浏览器中运行它时，您和程序之间存在直接的通信线路。您将数据输入几个单元格，程序就会立即接受它。这就像我给阿诺德打电话并直接和他说话一样（假设他没有立即挂断我的电话）。

万维网没有这些开放的线路，而必须依赖于请求-响应的通信方式。如果您想听起来像一个非常技术性和知识渊博的人，您可以将互联网上的这个原则称为*HTTP 的无状态性*。大量无名的请求涌入，服务器对它们进行回复，但服务器没有一种方法来聚合来自一台特定机器的所有请求。

回到阿诺德在加利福尼亚州的宝座上。为了竞选连任，他决定开始建立一个档案系统。他根据发送信件的人的名字和地址将收到的信件归档，而不是随意扔掉它们。这样，对于每一封信，他都可以检查写信的人是否曾经给他写过信。这使得他能够针对特定的人定制他的回复。

所以当我在下个月给他写信，告诉他我多么讨厌棕榈树，以及我认为我们应该在加利福尼亚州消除所有的棕榈树时，他可以回信给我说：“你好，吉姆，不，我们不会这样做。这比您上个月提到的消除所有 VW 面包车的想法还要愚蠢。请重新考虑您关于寻求有偿工作的建议。真诚地，阿诺德。”你看？通过这个回复，他不仅针对我发送的信，还针对之前的那封信进行了回复。这个回复感觉更个人化，就像他真的在听我说，我真的有一种印象，他*在乎*。

您希望您的客户认为，并知道，您在乎。网络开发者已经使用了一种技术来识别和跟踪来自网络浏览者的所有匿名请求，这种技术已经使用了很长时间，那就是*cookie*。cookie 是一个小的文本文件，您可以通过用户的浏览器将其写入每个用户的计算机，其中包含一些您可以用来在计算机上唯一识别该用户的信息。我们可以使用这个来为我们的网站量身定制用户体验的所有 sorts。

这种方法的美妙之处在于，它允许未注册或未登录的顾客仍然在我们的网站上购物，将商品添加到他们的购物车中，以便最终结账。这是最好的方法，因为您希望尽可能让您的用户感到方便，尤其是新用户。如果您在用户甚至开始在网上购物之前就让他们注册，您可能会惹恼他们，他们可能会离开。仅仅因为先注册再购物的方法对 Costco 有效，并不意味着它对您的网站也是一个好主意。

我们将使用此 cookie 信息来帮助跟踪购物车数据。当用户第一次将商品添加到他们的购物车时，我们将创建一个长而疯狂的随机字符字符串，该字符串将唯一标识他们的购物车及其中的商品，并将其写入他们的浏览器中的 cookie。然后我们将存储这个长字符串以及相关的购物车商品在模型中。每当他们与他们的购物车互动或向其中添加其他商品时，我们将引用此标识符以从数据库中检索相应的购物车商品。

这里有一个重要的区别需要指出，关于我们如何使用会话信息。

互联网上到处都是使用 Django 会话框架的示例，虽然这些示例在程序上正确，但它们是架构上的噩梦，如果实施，将根本无法扩展。

假设您想限制网站上的产品评论为每位客户每件产品一次，您决定使用 Django 会话框架来跟踪用户已经评论过的产品，以防止他们为任何给定产品发布多条评论。现在，您*不*想为用户评论的每个产品写一个 cookie 并跟踪它们。您应该写入每个用户浏览器的 cookie 的数量是有限的，实际上，它可能在 30 到 50 个 cookie 之间。（事实上，您实际使用的 cookie 数量可能比这要少得多。）由于用户可能会写几百条产品评论（理论上），在用户的机器上填充几百个相应的 cookie 是糟糕的架构。

诚然，这是一个糟糕的例子，因为您更有可能使用电子邮件或用户账户来跟踪用户的评论。我的唯一观点是，会话是 Django 武器库中的工具之一，它们可以用来跟踪匿名用户，您当然不希望开始将大量详细的信息存储在其中。那是您的数据库的作用。

购物车模型

让我们继续本章，快速回顾一下设置模型，就像我们在上一章中做的那样。在我们开始之前，我想提醒您，如果您想节省一些键盘上的里程，可以从 Apress 网站下载本章的源代码。

首先，我们将在我们的项目中创建一个新的应用程序来存放所有购物车信息。我将我的应用程序命名为 cart。

从您的项目根目录开始，运行以下命令：

$ python manage.py startapp cart

这将创建一个包含默认 Django 应用程序文件的目录，这与第三章一样，我不会在这里再次列出列表。

首先，让我们谈谈我们需要为购物车模型做什么。您需要存储哪些数据？事实证明，这需要比产品数据更多的思考，而且我再次欢迎您绘制出您想象中的购物车应该是什么样子的草图，并从这里开始。这里有一个提示：不要在购物车模型中存储与产品直接相关的信息（如价格）或任何需要*计算*的信息（如扩展价格）。

对于我简单的购物车模型，我想出了四个需要存储在用户购物车中的每个商品中的东西：

1. 我们唯一的购物车 ID 值

2. 产品 ID

3. 产品添加到购物车的日期

4. 购物车中的数量

这很简单。极其简单。它如此直接，以至于我们只需要一个模型来存储这些信息。打开您新购物车应用程序中的 models.py 文件，并添加以下代码以添加您的购物车商品类：

from django.db import models

from ecomstore.catalog.models import Product

class CartItem(models.Model):

cart_id = models.CharField(max_length=50)

date_added = models.DateTimeField(auto_now_add=True)

quantity = models.IntegerField(default=1)

product = models.ForeignKey('catalog.Product', unique=False)

class Meta:

db_table = 'cart_items'

ordering = ['date_added']

def total(self):

return self.quantity * self.product.price

def name(self):

return self.product.name

def price(self):

return self.product.price

def get_absolute_url(self):

return self.product.get_absolute_url()

def augment_quantity(self, quantity):

self.quantity = self.quantity + int(quantity)

self.save()

如您所见，CartItem 类及其相关方法从相关的 Product 模型中借鉴了很多。当我们调用名称、价格和购物车商品的链接时，我们实际上是在调用我们在模型中设置为外键的相关产品上的那些项。购物车页面上的项目将是可链接的，但项目将链接到产品页面，因为它们没有自己的专用模板。还有一个名为 total()的方法，它返回扩展价格，该价格是根据产品的价格和购物车商品的数量计算得出的。

现在我们已经添加了一个新的模型，我们需要确保将新应用程序添加到我们的 settings.py 文件中，并运行 manage.py syncdb 以创建数据库表。打开您的 settings.py 文件，并在 INSTALLED_APPS 部分添加以下行：

'ecomstore.cart',

然后，在您的系统外壳中，在您的项目中运行以下命令：

$ python manage.py syncdb

CartItem 模型类的数据库表现在应该已创建并准备好开始存储购物车商品。

让我们退一步：为什么我们只使用一个模型而不是两个？在一个包含多个商品的购物车中，我们将要在多个地方存储该用户的购物车 ID。在一个正确规范化的数据库中，您试图尽可能减少冗余，因为您想确保当需要更改数据时，您只需记住在其中一个地方更改它。考虑到这一点，给购物车 ID 自己的表并与其包含的项目建立一对一关系更有意义。

我选择将购物车数据合并到一个表中，并可能跨多个记录存储冗余的购物车 ID，原因有两个。首先，购物车 ID 将是一个来自会话 cookie 的大块字符数据，它不会改变。唯一可能发生的事情是客户清除他们的 cookie，或更换计算机或浏览器，在这种情况下，我们将为他们分配一个新的购物车 ID。

但更重要的是，当您将模型信息拉入您的视图以显示给用户时，两个包含购物车信息的单独表将做两件事之一。它要么要求您对购物车 ID 进行查询，然后对购物车中的相关项目进行第二次查询，在这种情况下，您已经执行了一个额外的查询，要么您必须对两个表进行*连接*，以便一次性获取所需的信息。查询很昂贵，并且对多个表进行查询以从多个表查询数据也很昂贵。1 然而，在我们的情况下，第二个表不包含任何其他信息，除了购物车 ID。

最后一个方法，augment_quantity()，将由我们的网站使用，以防有人将商品添加到他们的购物车中，并且由于某种奇怪的原因，他们找到了回到该产品页面的方法，并将完全相同的商品再次添加到他们的购物车中。我们不会再次添加它，而是调整数量。

1 在数据库表上正确使用索引的情况下，连接可能比具有多个列的表便宜。请参阅第 13 章了解更多关于索引的信息。

Django 会话概述

那么 Django 的 cookie 会持续多久？一旦您识别了一个用户，并且他们开始将商品添加到他们的购物车中，这个购物车在他们的浏览器中会持续多久？我能给出的最好答案是直接指向答案所在的地方：Django 全局配置文件。我们在上一章中看到了这个文件。它被称为 global_settings.py，它位于您的开发机器上的 Django 安装文件夹中。

打开此文件并导航到由许多井号（#）符号包围的标签为 SESSIONS 的部分。您应该看到大约 10 个与 cookie 相关的配置设置，它们具有自我描述的名称和注释，应该有助于您了解每个设置的目的。如果您不想自己打开文件，以下是最重要的几个：

# Cookie 名称。这可以是任何你想要的内容。

SESSION_COOKIE_NAME = 'sessionid'

# 存储会话数据的模块。

SESSION_ENGINE = 'django.contrib.sessions.backends.db'

# Cookie 的有效期，以秒为单位（默认：2 周）。

SESSION_COOKIE_AGE = 60 *60* 24 *7* 2

# 当 Web 浏览器关闭时，用户的会话 cookie 是否过期

SESSION_EXPIRE_AT_BROWSER_CLOSE = False

# 是否会话 cookie 应该安全（仅 https）。

SESSION_COOKIE_SECURE = False

正如您所看到的，cookie 在用户浏览器中过期前会持续两周。在这两周的空闲活动期间，如果用户返回您的网站，他们的购物车看起来会像是空的，即使他们之前已经用 10 种不同的口琴和班卓琴弦填充了它。

最后一个值是检查最重要的一个，因为它提出了一个非常重要的观点：

*cookie 是不安全的*。 cookie 的安全性仅取决于它们所发送的传输协议，而普通的 HTTP 是不安全的。我们讨论了不要在 cookie 中存储大量复杂信息，但您绝对不希望在它们中存储任何敏感信息。作为一个过于明显的例子，不要在 cookie 中存储客户信用卡信息。

■ **注意** 将您的 SESSION_COOKIE_SECURE 值设置为 True 并不会以任何方式确保您的 cookie 安全。这只意味着除非用户通过 SSL 浏览您的网站，否则它们将无法在您的 Web 项目中工作。（我将在第 5 章中更详细地讨论 SSL。）最后，请注意，虽然数据库默认用于存储会话信息，但您可以更改此配置以使用其他选项之一。您的项目可以使用项目目录中的一个文件来跟踪用户会话信息。由于数据库方法在性能上更优越，我们在这本书中不会使用文件方法，但您确实有这个选项，以防您的项目没有使用数据库。

如果您觉得需要更改这些默认设置，我的建议是不要编辑此全局设置配置文件。事实上，就更改而言，不要修改 Django 源代码。

像任何计算机代码一样，源代码中的一个更改可能会意外地破坏其他地方的东西。这不应该成为您的问题，因为您可以通过在项目的 settings.py 文件中添加相同的配置设置来覆盖全局设置文件中的任何设置。



例如，如果您想设置 cookie，使其持续 90 天而不是两周，您可以将此行代码添加到您的 settings.py 文件中：

SESSION_COOKIE_AGE = 60 * 60 * 24 * 90

或者，如果您想让它对任何没有计算器的人来说都不可读：

SESSION_COOKIE_AGE = 7776000 # 90 天的秒数

这两个功能上是等效的。您希望购物车持续多长时间完全取决于您和您的需求。我将设置我的 cookie 持续 90 天，以便我的用户有足够的时间考虑他们的购买决定。如果您想测试这个设置，将其设置为一些荒谬的低值，比如三秒，添加一个商品到购物车中，然后观察您开始刷新购物车页面后它消失得多快。

启用和使用会话

好消息是您已经启用了会话。在第三章中，当您在 settings.py 文件中的 INSTALLED_APPS 部分取消注释此行代码时：

'django.contrib.sessions',

您的数据库需要跟踪会话的表会在您在 shell 中运行 syncdb 命令后立即创建。此外，您的项目在 MIDDLEWARE_CLASSES 部分还配备了另一批代码。

request.session 对象是特殊 SessionStore 类的实例，它在概念上类似于您可以在 Django 代码中使用来存储和检索每个请求的会话信息的 Python 字典对象。因此，当用户在产品页面上添加商品到购物车时，您想设置他们的购物车 ID，您可以使用以下代码：

request.session['cart_id'] = 'cart_id_value_here'

稍后，当您想检索它时，您也可以同样容易地获取它：

request.session['cart_id']

语法很简单，但在您尝试在设置它之前访问用户的购物车 ID 之前，事情会变得有点棘手，并且您不能每次访问时都设置值，因为您只是覆盖了已经存在的值。为了解决这个问题，我们将检查购物车 ID 的存在，如果不存在则设置它，然后返回该值。

以下是我们的购物车模块中购物车 ID 的函数（我们还没有创建购物车模块）：

def *cart*id(request):

if 'cart_id' in request.session:

request.session['cart_id'] = _generate*cart*id()

return request.session['cart_id']

如您所见，我们使用 Python 字典的 get()方法检查购物车 ID，如果找不到键 cart_id，则返回空字符串，并调用我们的 _generate*cart*id()方法为我们创建一个。

那么我们的购物车 ID 将是什么样子呢？在我们的项目中，我们将生成一个由五十个字母、数字和其他非字母数字字符组成的随机字符串。以下是我们的生成随机购物车 ID 的函数实现：

import random

def _generate*cart*id():

cart_id = ''

characters = 'ABCDEFGHIJKLMNOPQRQSTUVWXYZabcdefghij

klmnopqrstuvwxyz1234567890!@#$%^&*()'

cart_id_length = 50

for y in range(cart_id_length):

cart_id += characters[random.randint(0, len(characters)-1)]

return cart_id

我应该指出，random 模块实际上并不足够“随机”，以用于严肃的安全目的，但对我们来说足够随机，以确保两个可怜的购物者不会得到完全相同的购物车 ID。我们生成的每个购物车 ID 长度为 50 个字符，对于每个 50 个字符，有 72 个可能的字符，因此有 5072 个可能的购物车 ID……这真的是很多购物车 ID。这使得碰撞的可能性*极低*。

当然，我们无法绝对肯定地说不会有两个客户最终得到相同的购物车 ID，但可能性如此之小，对于实际用途来说，我们不需要担心它。您可以放心，试图购买死亡金属失真踏板的那个家伙不会在他的购物车中得到一个口琴，反之亦然。

使用 Django 表单

当您真正深入到这一点时，Web 开发者可能喜欢创建、设计和测试表单的可用性，就像用户喜欢点击它们一样。它们笨拙、尴尬，而且没有太多创意空间。它们是一个功能需求。您的用户必须能够将商品添加到购物车并给出他们的订单信息，否则您将无法赚钱。

Django 处理表单的方法很有趣：创建一个 Python 类，就像您创建模型一样，它代表一个表单，在您的视图代码中实例化一个，并将其传递给模板，就像您传递任何其他变量一样。

如果您听起来有点奇怪，不要担心。这是一种创建表单的独特方法，但一旦您习惯了它，您会对使用它们来创建用户界面的表单所拥有的灵活性感到惊讶。我们将创建的第一个表单将是产品页面上“添加到购物车”的表单。它只是一个婴儿，只有一小部分输入。

添加到购物车表单

我在本章前面提到了 cookie 的使用。一个注意事项是，cookie 默认情况下并不总是在用户的浏览器中启用。用户很容易将其关闭，以便网站无法将 cookie 值写入他们的机器。

我们的网站要求客户在浏览我们的网站之前必须将他们的浏览器配置为接受 cookie。由于我们的网站要求在任何人可以将任何东西添加到购物车之前必须启用 cookie，因此我们需要检查 cookie 是否已启用，如果已禁用，则向客户显示一条消息，让他们知道在使用我们的网站之前他们需要在浏览器中启用 cookie。

这听起来可能有点像“打开你的 cookie，否则就走开”，我理解您的担忧。您不希望惹恼任何人，但如果我是您，我不会太担心。如今，几乎*每个人*都启用了 cookie，几乎*每个网站*都需要它们。如果您不相信我，请尝试关闭您自己的 cookie，然后浏览网络一段时间。您几乎会从每个有登录或购物车的信誉良好的网站上收到错误消息。



总的来说，这不应该成为您的问题，但您确实想确保如果任何超级——偏执、害怕黑客的客户试图将东西添加到他们的购物车中，他们会得到一些反馈，说明为什么他们添加到购物车的尝试没有成功。

事实上，Django 已经内置了测试 cookie 是否可用的管道。您可以在用户的浏览器中写入一个测试 cookie，然后您可以检查它是否存在，并在使用完毕后删除它。

要写入这个虚拟测试 cookie，我们使用以下行代码：

request.session.set_test_cookie()

然后，当您需要在代码中检查该 cookie 的存在时，您使用以下函数，该函数将检查 cookie 并返回如果找到它则为 True：

request.session.test_cookie_worked()

最后，您可以使用以下代码销毁这个虚拟 cookie：

request.session.delete_test_cookie()

我们将在表单代码中使用这三个方法来检查 cookie 是否已启用，如果未启用，则让用户知道他们必须启用 cookie 才能从我们的网站上购买任何东西。

回到您的目录应用目录中，找到名为 forms.py 的文件。打开它，在 ProductAdminForm 类下方添加以下“添加到购物车”表单的类定义：

from django import forms #此导入应已在顶部

class ProductAddToCartForm(forms.Form):

quantity = forms.IntegerField(widget=forms.TextInput(attrs={'size':'2',

'value':'1', 'class':'quantity', 'maxlength':'5'}),

error_messages={'invalid':'请输入有效的数量。'}),

min_value=1)

product_slug = forms.CharField(widget=forms.HiddenInput())

# 重写默认的 __init__ 方法以便我们可以设置请求

def __init__(self, request=None, *args, *kwargs):

self.request = request

super(ProductAddToCartForm, self).__init__(*args, *kwargs)

# 自定义验证以检查 cookie

def clean(self):

if self.request:

if not self.request.session.test_cookie_worked():

raise forms.ValidationError("Cookies 必须启用。")

return self.cleaned_data

表单类中的每个字段定义都分配了一个给定的字段类型，这取决于您要求用户输入的数据类型。这些字段接受一个“小部件”参数，允许您控制输入在页面上的渲染方式。正如您所看到的，这是一个非常简单的表单，它只接受用户可以输入的数量，以及一个代表我们的产品短语的隐藏输入字段，以标识正在添加到购物车的产品。

数量字段将以文本框输入的形式呈现给用户，并带有一些额外的属性，如大小、值和类。我们还指定了一个自定义的错误消息，如果用户尝试提交包含无效值的表单，将显示给用户。



隐藏输入永远不会显示，所以我们不需要在我们的大脑中浪费宝贵的 CPU 周期来确定它在页面上的外观。我们只需在我们的视图代码中为其分配一个值，就在我们将它传递给模板之前。

在字段定义之后是两个函数定义。第一个函数定义重写了我们的表单的默认*构造函数*，使用它自己的 __init__() 函数定义，这使得我们可以将当前请求对象传递到我们的表单实例中，以便我们可以检查 cookie 是否启用。

第二个函数定义，clean()，是在我们的表单上调用来实际执行验证的。如果用户的浏览器中禁用了 cookie，并且 test_cookie_worked() 返回 False，那么我们将引发一个 ValidationError，并给出一个简短的消息，让用户知道他们需要启用 cookie 才能在我们的网站上购物。

处理表单

HTTP 协议，将网页从服务器发送到世界各地的客户端机器，使用不同的动词来处理请求。有两种动词在广泛使用：GET 和 POST。这些动词与其说是动词，不如说是*副词*，因为它们定义了我们的请求方式，而不是改变动作本身。大多数情况下，GET 动词是被使用的。当你点击超链接并加载带有一些本地新闻的网页时，你就是在做这件事：你正在 GET 某物。

现在，POST 动词用于当你想要做某事时。它告诉服务器在服务器上创建或修改某些资源，而不是只是被动地请求一个网页。通常，为了向页面发出 POST 请求，你必须用鼠标点击某个东西，比如提交表单到服务器的按钮。

那么这与我们的“添加到购物车”表单有什么关系呢？想想你将如何实现添加到购物车的表单。你可能认为它最终会看起来像这样：

<form action="/add/to*cart*product_slug/" method="post">…等等

这种方法的问题是你有一个奇怪的 URL，你将向其发送表单，这意味着你需要设置该 URL 并将其映射到视图函数，这甚至不是一个真正的视图函数，因为没有人会看到它。它只是将处理添加到购物车，并在完成后重定向到购物车页面。

我们将通过在产品页面上将“添加到购物车”表单提交回产品页面本身来避免这种混乱。就像《奥兹国大魔法师》中的稻草人一样，我们将给我们的视图函数一个*大脑*，这样它就可以根据传入的请求是 GET 还是 POST 来区分它所做的事情。这里有一个大致的想法：def show_product(request, product_slug):

# …更多代码在这里…

if request.method == 'POST':

# 某人正在添加到购物车…在这里做些事情。

else:

# 只是一个普通的 GET 请求

# …等等…

所以如果收到一个 POST 请求，我们假设有人刚刚尝试将我们的产品添加到购物车，然后，嗯…添加它，并将他们发送到购物车页面。如果它只是一个无聊的旧 GET，那么我们就做现在视图所做的事情，并显示产品页面。这个过程可能很难理解，因为你在第一次尝试时跳过了一大块，所以整个过程看起来并不线性。

现在不要担心将此代码添加到你的视图中。我们稍后会处理它。



整合所有内容

好吧，现在，为了使我们的“添加到购物车”表单工作，以便您可以开始测试您的代码，我们必须跳来跳去，同时一次性实现许多小事情。如果您到目前为止一直在浏览本章的其余部分，请坐直身体并注意听。这不会花很长时间。

让我们先快速设置购物车应用的 URL，以及一个用于在添加到购物车后显示的虚拟“购物车”模板。打开根目录中的 urls.py 文件，并将以下行添加到您的模式元组中：

(r'^cart/', include('cart.urls')),

然后在您的购物车应用中创建一个 urls.py 文件，并将以下代码添加到其中：

from django.conf.urls.defaults import *

urlpatterns = patterns('ecomstore.cart.views',

(r'^$', 'show_cart', {'template_name': 'cart/cart.html'}, 'show_cart'),

)

现在，我们需要为这个 URL 创建一个模板，以免在第二章末尾出现 TemplateNotFound 异常。我们传递一个名为 template_name 的变量，就像在上章中一样，以指定购物车页面将使用的模板。

在您的项目模板目录中，创建一个 cart 子目录和一个 cart.html 文件，其中包含以下简单的代码：

{% extends "catalog.html" %}

{% block content %}

<h1>购物车页面在这里</h1>

购物车项目数量：{{ cart_item_count }}

{% endblock %}

最后，在 views.py 中创建视图函数：

from django.shortcuts import render_to_response

from django.template import RequestContext

from ecomstore.cart import cart

def show_cart(request, template_name="cart/cart.html"):

cart_item_count = cart.cart_item_count(request)

page_title = '购物车'

return render_to_response(template_name, locals(), context_instance=RequestContext(request))

它还远未完成，但现在，当我们添加“添加到购物车”功能时，它至少有一个地方可以去。现在，我们将创建我们之前提到过的所有有趣的购物车函数。

使用您的项目购物车应用目录，创建一个新文件，并将其命名为 cart.py。将以下代码添加到该文件中：

from ecomstore.cart.models import CartItem

from ecomstore.catalog.models import Product

from django.shortcuts import get_object_or_404

from django.http import HttpResponseRedirect

import decimal # 目前不需要但以后会用到

import random

CART_ID_SESSION_KEY = 'cart_id'

# 获取当前用户的购物车 ID，如果为空则设置新的一个

def *cart*id(request):

if request.session.get(CART_ID_SESSION_KEY,'') == '':

request.session[CART_ID_SESSION_KEY] = _generate*cart*id()

return request.session[CART_ID_SESSION_KEY]

def _generate*cart*id():

cart_id = ''

characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghij

klmnopqrstuvwxyz1234567890!@#$%^&*()'

cart_id_length = 50

for y in range(cart_id_length):

cart_id += characters[random.randint(0, len(characters)-1)]

return cart_id

# 返回当前用户购物车中的所有商品

def get*cart*items(request):

return CartItem.objects.filter(cart_id=*cart*id(request))

# 向购物车添加商品

def add_to_cart(request):

postdata = request.POST.copy()

# 从 POST 数据中获取产品 slug，如果为空则返回空字符串

product_slug = postdata.get('product_slug','')

# 获取添加的数量，如果为空则返回 1

quantity = postdata.get('quantity',1)

# 获取产品或返回一个找不到页面的错误

p = get_object_or_404(Product, slug=product_slug)

# 获取购物车中的产品

cart_products = get*cart*items(request)

product_in_cart = False

# 检查商品是否已经在购物车中

for cart_item in cart_products:

if cart_item.product.id = p.id:

# 如果找到，更新数量

cart_item.augment_quantity(quantity)

product_in_cart = True

if not product_in_cart:

# 创建并保存一个新的购物车项

ci = CartItem()

ci.product = p

ci.quantity = quantity

ci.cart_id = *cart*id(request)

ci.save()

# 返回用户购物车中商品的总数

def cart_distinct_item_count(request):

return get*cart*items(request).count()

第四章 购物车

这段代码的实际长度几乎是所需的两倍，因为我给它加了太多的注释。

我通常在注释上非常宽松，因为一周后，当我需要回来修改它时，我不必解码所有内容。此外，这也有助于我的同事在使用我的代码时。 (至少我认为是这样。)

注释代码的艺术并不难掌握。我的第一个想法是说要注释得宽松，但你可能会过度。注释代码的目的不是详尽地记录它，而是向阅读你代码的人解释你的代码中可能不是立即显而易见的事情。当有疑问时，当你需要解释为什么你要做某事时，就注释你的代码，并避免过多地解释你的代码正在做什么。

在上一章中，我没有在我的代码中使用很多注释，因为发生的事情中逻辑并不多。有一些 Django 模型和视图，没有更多。但看看 add_to_cart()函数。对我来说它很合理，因为我刚刚写了它，但对于其他阅读这本书的人来说，没有注释的话，它就是一个大杂烩。欢迎。

首先，你会注意到我们两个函数的名字以下划线开头。如果你来自 Java 或 C#阵营，你可能熟悉*访问修饰符*。这些是你放在函数定义之前的关键字，如 public、private、protected 等，它们决定了什么代码可以调用你的函数。例如，private 关键字确保函数只能由同一类中的代码调用。

在 Python 中，没有这样的访问修饰符，但在实践中，如果你在函数名前加一个下划线，你是在告诉其他开发者这个函数只打算在同一个模块中使用。所以，这两个函数，虽然它们*可以*从其他文件中调用，但只打算从 cart.py 文件中的其他代码中访问。

现在，回到 add_to_cart()方法。你会看到我们创建了一个通过 POST 请求进入 request 对象的数据的副本。我们请求产品（如果请求的产品找不到，则返回 404），并请求用户购物车中的所有产品。我们遍历购物车内容以查看产品是否已经在购物车中。如果是，我们只需将数量加到现有数量上。如果不是，我们创建一个新的购物车项，并保存它。接下来，我们需要调整 catalog 应用目录中的 views.py 文件，以便它可以处理我们希望从热情填满购物车的购物者那里收到的突发大量 POST 请求。打开该文件，并在产品页面视图函数中添加以下导入语句和额外的行。根据需要自由注释。

# 这部分内容放在文件顶部，在其他导入之后

from django.core import urlresolvers

from ecomstore.cart import cart

from django.http import HttpResponseRedirect

from ecomstore.cart.forms import ProductAddToCartForm

# 新的产品视图，具有 POST 与 GET 检测

def show_product(request, product_slug, *template_name="catalog/product.html"* ):

p = get_object_or_404(Product, slug=product_slug)

categories = p.categories.all()

page_title = p.name

meta_keywords = p.meta_keywords

meta_description = p.meta_description

# 需要评估 HTTP 方法

if request.method == 'POST':

# 添加到购物车…创建绑定表单

postdata = request.POST.copy()

form = ProductAddToCartForm(request, postdata)

# 检查提交的数据是否有效

if form.is_valid():

# 添加到购物车并重定向到购物车页面

# if test cookie worked, get rid of it

if request.session.test_cookie_worked():

request.session.delete_test_cookie()

url = urlresolvers.reverse('show_cart')

return HttpResponseRedirect(url)

else:

# it’s a GET, create the unbound form. Note request as a kwarg

form = ProductAddToCartForm(request=request, label_suffix=':')

# 将隐藏输入赋值为产品 slug

form.fields['product_slug'].widget.attrs['value'] = product_slug

# 在第一次 GET 请求上设置测试 cookie

request.session.set_test_cookie()

return render_to_response(“catalog/product.html”, locals(),

context_instance=RequestContext(request))

在这里，我们将之前编写的新的产品页面表单投入实际应用。你会注意到我们创建了一个新的变量，简单地称为 form。如果这个请求来自 POST 请求，我们将随附的 POST 数据传递给表单变量的创建，这将绑定用户提交的值到表单。一个未绑定的表单将具有“1”的值（我们在本章前面编写表单类代码时指定了这一点），但一个绑定的表单将显示用户提交的值。因此，如果他们输入“5”并提交表单，则将保留“5”的值，而不是将其重置为“1”。在这种情况下，这只有在出现验证错误并且页面重新显示给用户时才会很重要。

然后，我们通过调用 form.is_valid()方法来请求 Django 验证表单。如果用户输入了任何不是数字的值，或者如果用户禁用了 cookies，那么我们的表单类将引发一个“无效”错误并显示我们的自定义错误消息。

然而，如果表单是有效的，我们将删除测试 cookie，将项目添加到购物车中，然后重定向用户到购物车页面。我们使用内置的 Django 函数来完成此操作：url = urlresolvers.reverse(‘show_cart’)

这个 reverse()方法会遍历你的项目 URL 列表，并返回匹配的 URL。show_cart 值对应于你的 URL 中的第四个参数，即在字典之后的一个。在这种情况下，我们的视图函数的名称也是 show_cart……但是 reverse()方法正在查看你的 urls.py 模块中的第四个参数。

最后，无论 HTTP 请求动词是 GET 还是 POST，我们都在我们的表单中将隐藏输入设置为与产品 slug 匹配。

form.fields['product_slug'].widget.attrs['value'] = product_slug

因此，现在你可以放心地知道你可以以编程方式访问和操作表单的值。

好吧，我们差不多完成了。最后一步是将表单变量添加到你的产品模板中。

打开你模板目录中的 catalog 目录下的 product.html 文件，找到读取[添加到购物车按钮]的行。用以下代码替换该代码：

<form method="post" action="." class="cart">

{{ form.as_p }}

<br />

<input type="submit" value="Add To Cart" name="submit" alt="Add To Cart" />

</form>

<div class="cb"></div>

![](img/index-117_1.jpg)

第 4 章 购物车

这就是你需要做的。注意，整个表单并不是为我们构建的……我们仍然需要创建打开和关闭表单元素，并且输入仍然需要手动添加。但对于其他输入，你只需在表单变量上调用 as_p()方法（注意，在模板中调用变量的方法时省略了括号）即可以你指定的“小部件”参数的方式渲染表单类中的输入。

这里有趣的是，从可访问性的角度来看，Django 已经“完全正确”地做了。使用屏幕阅读器和其他辅助技术的用户可能会遇到以下表单中的 HTML：

<p>数量：<input type="text" value="1" *><*p>

这个 HTML 的问题在于屏幕阅读器完全没有办法弄清楚紧挨着“数量：”文本的输入文本框是数量输入。当然，用户可以猜测，但他们真的没有确定的方法。而且这还没有考虑到在单个页面上有数十个输入字段的情况，所有这些都挤在一个混乱的 HTML 表中，屏幕阅读器正在向可怜的用户阅读所有这些垃圾，用户必须真正努力才能弄清楚哪个输入是哪个。

解决方案是使用以下语法：

<label for=”quantity”>数量</label><input type="text" id="quantity" value="1" /> 在这个例子中，标签的 for 属性和输入的 id 属性匹配，以便屏幕阅读器可以清楚地向用户传达他们正在使用哪个输入。正如你在产品页面源代码中看到的那样，Django 正是使用这种语法构建了数量表单输入。耶！

![](img/index-118_1.jpg)

第 4 章 购物车

所以，继续添加你的产品到购物车。你应该会被带到购物车页面，并看到购物车中有一个项目。你可以返回并测试添加尽可能多的项目。只需记住，如果你继续添加相同的产品，这个计数不会增加，因为它是在购物车中计算产品类型，而不是单个项目。

确保你也尝试输入一个无效的数字，或者在浏览器中禁用 cookies，然后点击“添加到购物车”按钮。你应该会看到产品页面重新显示，并显示错误消息，告诉你要输入有效的数量。这里的问题是消息并没有真正显示出来，因为它只是黑色文本在白色背景上。它看起来和产品页面的其他部分一样。

如果你查看错误消息的源代码，你应该会看到：

<ul class="errorlist">

<li>请输入有效的数量。</li>

</ul>

嗯，我们可以通过样式化它来解决这个问题。打开你项目的 CSS 文件，并添加以下 CSS 代码：

/* Django 错误消息的样式 */

ul.errorlist {

background-color:Red;color:White;

}

现在，你的错误消息应该会真正地跳出来，如图 4-2 所示。新的样式将使用户意识到需要解决的问题。

***图 4-2。**新样式错误消息的显示。*

购物车表单代码回顾

好吧，所以我们刚刚跳来跳去，在许多不同的地方添加了代码。我完全不会惊讶如果你完全迷失了方向。当然，也许你的代码正在工作，但你可能并不完全清楚*如何*。或者也许它没有工作，而你几乎没有开始调试它的线索。

让我们快速回顾一下用户体验的步骤：

1.  用户从其他地方通过 GET 请求导航到产品页面。

创建了一个未绑定的表单，并将其传递到模板中，以默认值 1 显示给用户。在这个时候，我们还向浏览器写入了一个虚拟的测试 cookie。

2.  用户因为小时候头部多次撞到地上，将“B”输入到数量框中并尝试添加到购物车。我们的产品视图检测到 POST，但表单无效，因为“B”不是表单中 IntegerField 的有效值。错误消息被显示。

3.  用户纠正了他们的错误，添加了“2”的数量并重新提交。产品视图检测到 POST，验证表单，然后调用我们的 cart.py 模块中的 add_to_cart()函数，传入我们的产品 slug。

4.  “添加到购物车”请求当前用户的购物车 ID。因为它不存在，所以生成一个新的并设置在会话中。它将此返回给正在进行的添加到购物车的操作。

5.  项目添加到购物车后，用户被重定向到购物车页面。现在，他们只能看到购物车中的产品数量。

如果你遇到任何错误，请尝试跟踪代码的流程，并找到错误发生的地方。

错误正在发生。尝试注释掉你认为错误发生区域周围的代码块，看看是否可以抛出一个*不同*的错误，这可能会提供关于问题所在的一些额外线索。

否则，让我们继续前进，编写购物车页面的视图代码。

创建购物车页面

就大部分而言，我们的购物车将只是一个用于显示购物车中项目列表的单个 HTML 表格。虽然 HTML 表格很久以前就已经被淘汰，不再用于网站布局，以追求简单性、可维护性和（最重要的是）可访问性，但在需要在一个网页上显示信息网格时，HTML 表格仍然是最佳选择。

尽管单个 HTML 表格仍然相当简单，但为了使购物车页面尽可能地对每个人来说都*可访问*，我们将在表格的标记中添加一些你可能以前从未见过的东西。我们的购物车表格将有六个列，看起来可能像这样：<table summary="您的购物车" id="shopping_cart">

<caption>您的购物车</caption>

<thead>

<!-- 表头信息在这里 -->

<th scope="col">产品</th>

<!-- …等等… -->

</thead>

<tfoot>

<!-- 页脚信息在这里 -->

</tfoot>

<tbody>

<! - - 在这里循环遍历购物车项目 -->

</tbody>

</table>

我们在这里使用了三样东西。首先，我们在表格内创建了一个标题元素，以便它正式被标记。这类似于每个表单输入的 <label for=""></label> 标记。这有助于使用辅助技术的用户识别表格内容为他们的购物车。



此外，表格中的每个 th 元素都将其 scope 属性设置为 col。这样，当屏幕阅读器读取表格内容时，它们将在每个单元格的内容之前加上标题信息。因此，当它读取购物车项目时，它将听起来像：“产品。Ruby Axe 吉他。价格。$249.99。”这是对我们表格的一个非常小的添加，有助于使我们的购物车页面更加易于使用。

最后，我们使用 thead、tfoot 和 tbody 元素，以便在标记中明确标识表格的标题、页脚和内容信息。

Django 模板的‘if’和‘for’标签

在前一章中，我们已经看到了这两个模板标签的实际应用，作为一个程序员，你可能已经直觉地熟悉了它们的工作方式。设计师可能没有编程背景。如果这种情况发生，至少需要图形设计师/CSS 专家理解 Django 模板语法，以及{% if %}和{% for %}标签的作用。

Django {% if %}标签允许你的模板处理条件逻辑。这通常用于检查变量的存在，如果存在，则在页面上显示它。在我们的购物车页面上，我们将使用{% if %}语句标签在几个地方进行检查。首先，我们将检查用户的购物车中是否有任何项目。如果有，我们将列出它们。如果没有，我们将显示一个友好的“嗨，您的购物车为空”消息，告诉他们他们还没有添加任何东西。

此外，如果你回顾一下本章开头我提到的功能规范，你会注意到我们只想在购物车中有项目时显示结账页面的链接。同样，{% if %}标签在这里也会派上用场。还有一个相应的{% else %}标签，你可以在{% if %}标签块中使用。

Django {% for %}标签用于遍历项目集。我们的购物车项目列表就是这样一组我们想要逐个运行并通过表格中的行展开的项目。

除此之外，没有更多的事情了。稍后，我们将看到这两个标签在实际中的应用。

Django 模板/HTML 代码用于我们的购物车页面。

自定义模板过滤器

Django *模板过滤器*是我们直接在模板代码中控制输出外观的强大方式。Django 默认附带了许多模板过滤器，非常值得您花时间查看 Django 文档，以便了解哪些过滤器可供您使用。其中一些更重要的是用于编码或删除 HTML（以防止跨站脚本攻击）、将文本转换为全大写或小写、对集合或组进行操作或格式化字符串的过滤器。我们在上一章已经使用了一个这样的过滤器，即根据数值（例如，产品页面上的“category”与“categories”）自定义单词显示的复数化过滤器。

如果默认过滤器不能满足您的需求，您可以自由创建自己的。由于我们正在创建一个电子商务网站，我已经感觉到自己在网站上到处都是美元符号（$），这可能目前还可行，但当我们想要在其他国家销售商品时，这可能会给我们带来问题。为了确保我们的网站按需传播，我们将创建一个自定义的“货币”过滤器来显示价格信息。

为了创建一个自定义模板过滤器，我们只需要创建一个 Python 函数定义，该函数接受一个值作为参数，并返回一个要在模板中显示的字符串。这个函数只需要位于一个名为 templatetags 的目录中，该目录位于我们项目的一个已安装应用中。请创建一个名为 catalog app 的目录，并在其中创建两个文件：__init__.py 和 catalog_filters.py。

第一个当然是必要的空文件，它只是将您的目录标识为 Python 包。

第二个将包含我们的代码。将以下内容添加到 catalog_filters.py 中：



from django import template

import locale

register = template.Library()

@register.filter(name='currency')

def currency(value):

try:

locale.setlocale(locale.LC_ALL,'en_US.UTF-8')

except:

locale.setlocale(locale.LC_ALL,'')

loc = locale.localeconv()

return locale.currency(value, loc['currency_symbol'], grouping=True)

我正在使用 Python 标准库中的一个非常有用的部分，称为 locale，它用于根据我们的代码设置的 locale 来格式化和显示货币值。前面的函数定义将使用逗号分隔千位数的美元值，并使用美元符号作为货币符号。我们使用装饰器使用 Python 装饰器语法将我们的过滤器注册到模板系统中，并将其命名为 currency。

我必须承认，在我发现 Python 中的 locale 模块之前，我花了大约半小时试图设计自己的自定义解决方案来解决这个问题。永远不要低估 Python 社区的创造力。请记住，如果您挖掘得足够深，您可能在网上找到解决您问题的方法。

■ **注意** locale 模块依赖于与您的操作系统配置的 locale。如果您遇到前面代码的问题，您可能需要采取明确的步骤在您的系统上设置这些。

在 Unix 系统上，您可能需要以 root 权限运行以下命令来配置 locale：locale-gen en_US.UTF-8。

为了在模板中使用过滤器，我们只需要在模板文件中加载它，在文件顶部添加以下代码行（但请确保它在*以下* extends 指令。这必须始终是第一位的！）: {% load catalog_filters %}

load 指令是 Django 模板中 Python 文件顶部 import 语句的等价物。它扫描在您的项目已安装应用列表中找到的所有 templatetags 子目录，并加载它找到的任何自定义模板标签或过滤器。

完成购物车页面后，返回到您的产品页面模板文件，并添加您的

新货币过滤器。您只需添加 {% load %} 指令并将过滤器添加到页面上显示的任何价格即可。

创建购物车页面

打开您的 CSS 文件，为您的购物车表格添加以下样式定义：

/* 购物车页面样式 */

table#shopping_cart {

width:100%;

border-collapse:collapse;

color:#616161;

}

h1,caption {

text-align:left;

font-size:x-large;

margin-bottom:15px;

color:Black;

}

th,td {

text-align:left;

padding:3px;

}

thead th {

color:White;

background-color:#616161;

}

tfoot th {

height:40px;

}

table#shopping_cart th.right, td.right {

text-align:right;

}

a.cart {

color:DarkOrange;

}

然后，打开您之前创建的购物车模板，并用以下标记替换其中的内容：

{% extends "catalog.html" %}

{% load catalog_filters %}

{% block content %}

<table summary="您的购物车" id="shopping_cart">

<caption>您的购物车</caption>

<thead>

<tr>

<th scope="col">产品</th>

<th scope="col">价格</th>

<th></th>

<th></th>

<th></th>

<th scope="col" class="right">总计</th>

</tr>

</thead>

<tfoot>

<tr>

<th class="right" colspan="5">

购物车小计：

</th>

<th class="right">

{{ cart_subtotal|currency }}

</th>

</tr>

{% if cart_items %}

<tr>

<th class="right" colspan="6">

<a href="/url/to/checkout/">立即结账</a>

</th>

</tr>

{% endif %}

</tfoot>

<tbody>

{% if cart_items %}

{% for item in cart_items %}

<tr>

<td>

<a href="{{ item.get_absolute_url }}" class="cart">

{{ item.name }}

</a>

</td>

<td>{{ item.price|currency }}</td>

<td class="right">

<form method="post" action="." class="cart">

<label for="quantity">数量:</label>

<input type="text" name="quantity" value="{{ item.quantity }}" id="quantity"

size="2" class="quantity" maxlength="5" />

<input type="hidden" name="item_id" value="{{ item.id }}" />

</td>

<td>

<input type="submit" name="submit" value="更新" />

</form>

</td>

<td>

<form method="post" action="." class="cart">

<input type="hidden" name="item_id" value="{{ item.id }}" />

<input type="submit" name="submit" value="删除"/>

</form>

</td>

<td class="right">{{ item.total|currency }}</td>

</tr>

{% endfor %}

{% else %}

<tr>

<td colspan="6" style="height:30px;">

您的购物车为空。

</td>

</tr>

{% endif %}

</tbody>

</table>

{% endblock %}

![](img/index-124_1.jpg)

第四章 购物车

此代码的缩进有些混乱，为了节省空间。您可以看到，我们正在使用我们新的货币过滤器函数定义来处理所有价格。在您开始尝试输入之前，先看看图 4-3，以便了解它应该是什么样子。

注意，对于每一行项目，我们都有两个表单，它们使用 POST 方法将数据发送回购物车页面。这意味着我们将处理这些请求，在我们的视图函数中，对吗？没错。

***图 4-3.** 我们的商品页面，带有准备购买的商品。

在模板和相应的样式就绪后，我们现在可以将注意力转向我们需要编写的最后一部分代码，即我们的视图代码和 cart.py 模块中的相应函数。

打开您的 views.py 文件，将 show_cart() 视图函数更改为以下内容：

def show_cart(request, template_name="cart/cart.html"):

if request.method == 'POST':

postdata = request.POST.copy()

if postdata['submit'] == 'Remove':

cart.remove_from_cart(request)

if postdata['submit'] == 'Update':

cart.update_cart(request)

cart_items = cart.get*cart*items(request)

page_title = 'Shopping Cart' cart_subtotal = cart.cart_subtotal(request)

return render_to_response(template_name, locals(),

context_instance=RequestContext(request))

最后，将以下四个函数定义添加到 cart.py 模块中，以便我们的视图代码实际上有一些相应的代码可以调用：

def get_single_item(request, item_id):

return get_object_or_404(CartItem, id=item_id, cart_id=*cart*id(request))

# 更新单个项目的数量

def update_cart(request):

postdata = request.POST.copy()

item_id = postdata['item_id']

quantity = postdata['quantity']

cart_item = get_single_item(request, item_id)

if cart_item:

if int(quantity) > 0:

cart_item.quantity = int(quantity)

cart_item.save()

else:

remove_from_cart(request)

# 从购物车中删除单个项目

def remove_from_cart(request):

postdata = request.POST.copy()

item_id = postdata['item_id']

cart_item = get_single_item(request, item_id)

if cart_item:

cart_item.delete()

# 获取当前购物车的总费用

def cart_subtotal(request):

cart_total = decimal.Decimal('0.00')

cart_products = get*cart*items(request)

for cart_item in cart_products:

cart_total += cart_item.product.price * cart_item.quantity

return cart_total

您应该开始理解这里的流程了，并且希望前面的代码对您来说有些意义。我们 cart.py 模块中的大部分代码原本可能会被放入一个名为“购物车”的模型中，如果我们选择创建两个独立的模型的话。例如，前面提到的其中一个方法，cart_subtotal()，是返回用户购物车的子总金额，以便在页面上显示。从逻辑上讲，如果创建了一个模型，这个方法就会放在模型中，并且我们会调用这个方法来获取我们用户购物车的实例。

看看购物页面的表单。在这里，我选择从头开始构建它们，而不是编写 Django 表单类来为我们创建它们。其中一个表单接受一个数量输入，非常类似于我们的产品页面，并更新购物车中的数量。如果在更新提交时数量为零，则我们简单地从购物车中删除该商品。另一个表单包含一个“删除”输入，用于从购物车中删除商品。

添加自定义模板标签

我们需要添加的最后一件事情是在页面顶部某个位置添加一个链接到购物车，这样我们的浏览用户就可以随时查看购物车。我们将创建一个自定义 Django 模板标签来包含我们的“购物车链接”框。我们将在这个绝对定位的 div 元素中，在横幅的右上角显示这些信息。在您的项目模板的 tags 目录中创建一个新的模板文件，名为 cart_box.html。向其中添加以下标记：

{% with cart_item_count as cart_count %}

<a href="{% url show_cart %}">

购物车

<br />

{{ cart_count }} 项目{{ cart_count|pluralize }}

</a>

{% endwith %}

第四章 购物车

记住我们使用内置的 urlresolvers.reverse()方法来获取购物页面的 URL 位置吗？结果发现，您可以使用 Django 模板{% url %}标签在模板中实现相同的功能。我们传递给它字符串 show_cart，它会在我们的 urls.py 模块中找到相应的 URL 定义。很酷，对吧？

我们还使用了一个新的 Django 标签：{% with %}。Django {% with %}标签允许您给变量一个别名并将其缓存在模板中，这样每次新页面加载时，您的数据库就不会因为查询购物车中的商品数量而受到打击。在这里，我们将 cart_item_count 的值分配给一个名为 cart_count 的变量，并在实际的模板代码中使用该变量。

最后，在模板方面，我们需要加载我们的新模板并在适当的位置插入标签。在您的模板顶部附近添加以下行：

{% load catalog_tags %}

然后将其添加到 catalog.html 中的 cart_box div：

<div class="cart_box">

**{% cart_box request %}**

</div>

在这里，我们调用我们的新 cart_box 模板标签并将当前请求对象作为变量传递。现在我们来到了真正的 Django 魔法。在您的 catalog 应用 templatetags 目录中，与您的 catalog_filters.py 模块并列，创建一个新的模块，名为 catalog_tags.py。此文件将包含模板标签的函数。打开 catalog_tags.py 并添加以下 Django 代码：

from django import template

from ecomstore.cart import cart

register = template.Library()

@register.inclusion_tag("tags/cart_box.html")

def cart_box(request):

cart_item_count = cart.cart_distinct_item_count(request)

return {'cart_item_count': cart_item_count }

在 inclusion_tag()函数调用中，您传递要使用的模板文件的名称，在我们的情况下是刚刚创建的 cart_box.html 文件。我们的模板函数将请求对象作为参数标记（我们在模板中使用标签时传递的），然后返回一个 Python 字典，其中包含模板将能够使用的变量。您可以看到，这就是我们的模板如何获取我们在实际模板文件中别名为 cart_item_count 并使用的 cart_item_count 变量。

通过这些简单的更改，我们现在在网站的每个页面上都有一个指向购物车页面的链接，这还告诉用户他们的购物车中有多少不同的产品。我们还很好地使用了 Django pluralize 模板过滤器以及出色的{% with %}标签。

![](img/index-127_1.png)

第四章 购物车

重新创建分类列表标签

保持新的 catalog_tags.py 文件打开，因为我们还没有完成它。我们可以将这种模板标签逻辑应用于我们正在每个页面的侧边栏中使用的分类列表，同时，同时进行一些改进。首先，我们可以使用这个新的{% with %}标签来缓存我们的分类列表并节省每次对每个分类的数据库访问。除此之外，我们还将设置一些逻辑，以便如果用户目前正在分类页面上，我们将禁用链接，给用户一个小的视觉提示，告诉他们他们所在的位置。

只要文件是打开的，请将以下代码添加到您的 catalog_tags.py 文件中：

from ecomstore.catalog.models import Category

@register.inclusion_tag("tags/category_list.html")

def category_list(request_path):

active_categories = Category.objects.filter(is_active=True)

return {

'active_categories': active_categories,

'request_path': request_path

}

现在，打开您在第三章中创建的 category_list.html 文件，并更改其内容如下：

<h3>分类</h3>

<ul id="categories">

{% with active_categories as cats %}

{% for c in cats %}

<li>

{% ifequal c.get_absolute_url request_path %}

{{ c.name }}<br />

{% else %}

<a href="{{ c.get_absolute_url }}" class="category">{{ c.name }}</a><br />

{% endifequal %}

</li>

</ul>



# 生成根节点。

root = doc.createElement('checkout-shopping-cart')

# 向根节点添加一个属性

root.setAttribute('xmlns', 'http://checkout.google.com/schema/2')

# 将此根节点添加到文档中

doc.appendChild(root)

# 创建另一个节点，将其附加到根节点

shopping_cart = doc.createElement('shoppingcart')

root.appendChild(shopping_cart)

# 将 XML 文档返回给调用它的函数

return doc.toxml()

你可以继续这样操作，创建新的元素节点，并将它们作为子节点附加到现有的节点上，深度可以是你想要的任何层次。这段代码将生成并返回以下 XML 输出：

<?xml version="1.0"?>

<checkout-shopping-cart>

<shoppingcart />

</checkout-shopping-cart>

在这种情况下，shoppingcart 元素是一个自闭合标签，因为它不包含任何子节点或文本。然而，这份文档除了语义标记外，没有任何内容，其用途大约和公牛的乳腺一样。然而，作为一个工作示例，它非常有用。

使用这段代码，我们创建完整 XML 文档所需的所有方法都在。我们可以创建文档，添加节点，并添加属性。



还有其他库可以用来构建 XML。我使用 ElementTree3 库有很好的体验，但 Python 的标准 XML 库对我们的目的来说已经足够了。如果你有其他想要用来构建文档的库，请随意使用。

在 Python 中进行 HTTP 请求

拼图中的下一部分是在 Python 代码中生成 HTTP 请求，并将其发送到指定的 URL。Python 内置了一个名为 urllib2 的库，用于发送这些 HTTP 请求，我们将在这里使用它来将订单数据发送到 Google 的 Checkout API。

以下 Python 代码演示了构造 POST 请求的基本原理（请勿输入此代码，因为代码本身无法运行）：

import urllib2

from urllib2 import Request, urlopen

def make_dummy_request():
    my_url = 'http://checkout.google.com/whatever/url/to/checkout/'
    # 调用另一个本地函数获取 XML 购物车

    cart_xml = get*cart*xml()
    # 使用 cart_xml 构建请求

    req = Request(url=my_url, data=cart_xml)
    # 添加一个包含 contenttype 的头信息

    req.add_header('ContentType', 'application/xml; charset=UTF-8')
    # 将响应数据读取到本地变量以进行处理

    response_data = urlopen(req).read()

这里的重头戏是 urlopen() 函数，它实际上将请求及其对应的数据发送到我们指定的 URL，并读取响应。来自 Google Checkout API 的响应数据将是一个包含我们应将用户重定向到的 URL 的 XML 文档。

Python 内置了一种通过使用 try 关键字来检测可能发生的异常的方法。如果你预计某些代码可能会引发特定的异常，你可以使用以下语法来预测错误：

try:
    # 可能引发 HTTPError 异常的代码
except HTTPError, err:
    raise err
else:
    # 如果没有遇到异常，

# 在此处运行更多代码。

当我们尝试将我们的请求打开到 Google Checkout 时，我们预计会出现几种可能的异常：HTTPError 和 URLError。我们需要检查负责连接到 Google Checkout 的代码块，以检查这两种类型的异常，并按此顺序引发它们。最后，在我们的实际请求到 Google 时，我们将附加到我们的请求中的一个头信息需要是一个 base64 编码的字符串。虽然这不应该特别令人畏惧，下面是编码字符串的代码：

3 http://docs.python.org/library/xml.etree.elementtree.html

![](img/index-139_1.jpg)



import base64

encoded_string = base64.encodestring(my_string)

让我们回到用户友好的 Google Checkout 商户主页，并开始将这些组件组合起来。

您的 Google 商户 ID 和密钥

在我们开始编写代码之前，我们需要将一些东西放入我们的项目中。当我们使用 Google Checkout 注册我们的沙盒账户时，我们得到了两样东西：一个商户 ID 和一个商户密钥。如果您点击页面顶部的“设置”选项卡，然后点击页面左侧的“集成”链接，您就可以找到这两样东西，如图 5-2 所示。

***图 5-2.** 您的 Google 商户 ID 和密钥。请保密密钥！*

打开此页面后，打开您的 settings.py 模块，并向其中添加以下行：

GOOGLE_CHECKOUT_MERCHANT_ID = '在此处输入您的 ID'

GOOGLE_CHECKOUT_MERCHANT_KEY = '在此处输入您的密钥'

GOOGLE_CHECKOUT_URL = 'https://sandbox.google.com/checkout/api/v2/merchantCheckout/Merchant/' + GOOGLE_CHECKOUT_MERCHANT_ID

在 settings.py 文件中添加这些条目后，您现在可以编写与 Google Checkout 集成的必要代码。如果您有可能会更改的值，如商户密钥或 ID，或者与您的代码的逻辑流程或处理没有直接关系的值，您不想直接将这些值放在 Python 函数中。将这些值存储在配置文件中的常量中会更好。这样，以后如果这些值中的任何一个发生变化，您就不需要更新任何 checkout 包中的 Python 代码。您只需更新 settings.py 文件中的常量即可。

Python 属性装饰器

在我们实现结账之前，我还要指出最后一件事。看看以下代码，它访问了 CartItem 模型实例上的属性：

item = CartItem()

quantity = item.quantity

product = item.product

price = item.price()



最后一项看起来有点不合适。我们必须这样做，因为对 price 的调用实际上是对名为 price()的方法的调用，我们是在模型中定义的：def price(self):

return self.product.price

这仅仅是一种获取 CartItem 相关产品价格的方法。这有点奇怪，因为虽然 price()是一个方法，但直观上它更像是一个属性，就像模型中的其他字段一样。

我们可以在 price()方法定义上显式使用@property 装饰器，这样我们就可以像调用属性一样调用它。所以将方法更改为：

@property

def price(self):

return self.product.price

实际上使以下对模型实例的调用有效：

price = item.price

虽然这不是必需的，但这是一种很好的技巧，可以使代码更加一致和逻辑。请注意，属性是只读的，并且仅作为“获取器”属性。此外，这将破坏任何使用 item.price()方法语法的现有调用。如果我们现在更改它，这不会影响我们，因为我们调用此方法的唯一地方是在我们的模板中，在那里我们省略了方法调用中的括号。

因此，请将@property 装饰器添加到 CartItem 模型上的 total()、name()和 price()方法，以及 Product 模型上的 sale_price()方法。

创建结账应用

在您的项目 shell 中，创建一个名为 checkout 的新应用：

$ python manage.py startapp checkout

当然，您需要将此新应用添加到 settings.py 文件中的 INSTALLED_APPS：

'ecomstore.checkout',

在这个新应用中，我们将创建一个新文件，该文件将包含构建 XML 购物车并将购物车提交给 Google Checkout 的代码。创建一个名为 google_checkout.py 的文件，并向其中添加以下代码：

from xml.dom.minidom import Document

from xml.dom import minidom

from django.http import HttpRequest, HttpResponseRedirect

from urllib2 import Request, urlopen, HTTPError, URLError

import base64

from ecomstore.cart.models import CartItem

from ecomstore.cart import cart

from ecomstore import settings

def get_checkout_url(request):

redirect_url = ''

req = *create*google_checkout_request(request)

try:

response_xml = urlopen(req).read()

except HTTPError, err:

raise err

except URLError, err:

raise err

else:

redirect_url = *parse*google_checkout_response(response_xml)

return redirect_url

def *create*google_checkout_request(request):

url = settings.GOOGLE_CHECKOUT_URL

cart = *build*xml_shopping_cart(request)

req = Request(url=url,data=cart)

merchant_id = settings.GOOGLE_CHECKOUT_MERCHANT_ID

merchant_key = settings.GOOGLE_CHECKOUT_MERCHANT_KEY

key_id = merchant_id + ':' + merchant_key

authorization_value = base64.encodestring(key_id)[:-1]

req.add_header('Authorization', 'Basic %s' % authorization_value)

req.add_header('ContentType','application/xml; charset=UTF-8')

req.add_header('Accept','application/xml; charset=UTF-8')

return req

def *parse*google_checkout_response(response_xml):

redirect_url = ''

xml_doc = minidom.parseString(response_xml)

root = xml_doc.documentElement

node = root.childNodes[1]

if node.tagName == 'redirect-url':

redirect_url = node.firstChild.data

if node.tagName == 'error-message':

raise RuntimeError(node.firstChild.data)

return redirect_url

def *build*xml_shopping_cart(request):

doc = Document()

root = doc.createElement('checkout-shopping-cart')

root.setAttribute('xmlns', 'http://checkout.google.com/schema/2')

doc.appendChild(root)

shopping_cart = doc.createElement('shoppingcart')

root.appendChild(shopping_cart)

items = doc.createElement('items')

shopping_cart.appendChild(items)

cart_items = cart.get*cart*items(request)

for cart_item in cart_items:

item = doc.createElement('item')

items.appendChild(item)



item_name = doc.createElement('item-name')

item_name_text = doc.createTextNode(str(cart_item.name))

item_name.appendChild(item_name_text)

item.appendChild(item_name)

item_description = doc.createElement('item-description')

item_description_text = doc.createTextNode(str(cart_item.name))

item_description.appendChild(item_description_text)

item.appendChild(item_description)

unit_price = doc.createElement('unit-price')

unit_price.setAttribute('currency','USD')

unit_price_text = doc.createTextNode(str(cart_item.price))

unit_price.appendChild(unit_price_text)

item.appendChild(unit_price)

quantity = doc.createElement('quantity')

quantity_text = doc.createTextNode(str(cart_item.quantity))

quantity.appendChild(quantity_text)

item.appendChild(quantity)

checkout_flow = doc.createElement('checkout-flow-support')

root.appendChild(checkout_flow)

merchant_flow = doc.createElement('merchant-checkout-flow-support')

checkout_flow.appendChild(merchant_flow)

shipping_methods = doc.createElement('shipping-methods')

merchant_flow.appendChild(shipping_methods)

flat_rate_shipping = doc.createElement('flat-rate-shipping')

flat_rate_shipping.setAttribute('name','FedEx Ground')

shipping_methods.appendChild(flat_rate_shipping)

shipping_price = doc.createElement('price')

shipping_price.setAttribute('currency','USD')

flat_rate_shipping.appendChild(shipping_price)

shipping_price_text = doc.createTextNode('9.99')

shipping_price.appendChild(shipping_price_text)

return doc.toxml(encoding='utf-8')

我们编写的代码应该对您有意义。它可能有一英里半长，但真正长的是*build*xml_shopping_cart()函数，这是我们创建的用于在 XML 中构建购物车的 Python 代码块。购物车中的项目通过 Python for 循环逐个添加到 items 元素中，该循环遍历所有购物车项目并为每个项目构建一个子 item 元素。

请注意，我们在 XML 购物车中添加了一个运输选项：每个订单 9.99 美元的 FedEx Ground。用户将能够从您在 shipping-methods 元素中指定的选项中选择。在我们的情况下，我们只创建了一个选项，因此每个用户都将被迫选择此运输方法。

这可能不是您想要的，但创建一个包含您希望向客户提供的不同运输类型的 ShippingOptions 模型的操作非常简单，并使用第二个 for 循环将其添加到 XML 中。

其他函数是负责将请求提交给 Google Checkout 并解析我们需要的 URL，将客户从 API 发送回我们的响应中转出的函数。我们创建了一个 Request 对象，它接受 Google Checkout API 的 URL 和购物车 XML 作为关键字参数。然后，在提交到 API 之前，我们在请求中添加三个头信息，详细说明了我们请求的授权、我们请求中的内容类型以及我们将接受的内容类型。

然后我们提交请求，使用 Python try 块。如果我们请求过程中没有遇到任何异常，我们将响应的内容读入一个名为 response_xml 的变量中。然后我们解析此请求以获取 Google Checkout 发送回我们的 URL。以下是我们返回的 XML 示例，其中包含 URL：

<?xml version="1.0" encoding="UTF-8"?>

<checkout-redirect

serial-number="981283ea-c324-44bb-a10c-fc3b2eba5707">

<redirect-url>

https://checkout.google.com/view/buy?o=shoppingcart&amp;shoppingcart=8572098456

</redirect-url>

</checkout-redirect>

如您所见，我们的代码仅解析了 redirect-url 节点中的文本。这是一个我们将其分配给名为 redirect_url 的变量的字符串，然后将其返回给调用函数的字符串。我们将在视图函数中使用此字符串将用户重定向到正确的 Google Checkout 页面。

如果我们从 Google 收到错误，我们将检测到 error-message 节点而不是 redirect-url，并将错误详情（位于 error-message 节点中）作为 RuntimeError 引发。

接下来，在您的项目 checkout 应用中创建一个名为 checkout.py 的文件，并添加以下代码行：

from ecomstore.checkout import google_checkout

def get_checkout_url(request):

return google_checkout.get_checkout_url(request)

这段简单的代码调用了我们在另一个 google_checkout.py 文件中创建的 get_checkout_url()函数，这是我们将在视图中调用的函数。这样，如果我们以后决定更改第三方订单处理器，或者当我们想让我们的客户在我们的网站上结账时，我们可以更改此函数而无需触及任何视图。

现在，我们需要回到购物车页面，在那里我们将在模板中添加“结账”按钮，并在购物车视图中添加逻辑来处理有人点击它。在您的 templates/cart 目录中，打开 cart.html 文件，并找到以下代码块，用于结账链接：

<a href="/url/to/checkout/">结账</a>

此链接仅在客户购物车中有项目时显示。修改此模板代码块，使其如下所示：

<form method="post" action=".">

<input type="hidden" name="submit" value="Checkout" />

<input type="image" name="Google Checkout" alt="通过 Google 快速结账"

src="http://sandbox.google.com/checkout/buttons/checkout.gif?merchant_id={{ merchant_id }}

&w=180&h=46&style=white&variant=text&loc=en_US" height="46" width="180" />

</form>

Google Checkout API 的使用条款之一是您必须在您的网站上显示许多 Google Checkout 按钮之一（它们基本上看起来都一样，但大小不同）作为“结账”按钮。我个人认为这不是一件坏事。（我开始听起来像经理了吗？）每当您出于任何原因即将将用户从您的网站上发送出去时，向他们提供一个 MASSIVE 视觉提示非常重要，这样他们就知道他们将离开您的网站。Google Checkout 按钮非常适合这个，我选择了最大的一个，这样它就可以清晰地显示，并清楚地表明按下该按钮将带他们去哪里。

请求“结账”按钮的图像需要将您的商户 ID 作为变量传递到购物车模板中，因此我们确保将其添加到视图中。

在您的购物车应用中，打开 views.py 文件，并更改 show_cart()函数，使其如下所示（我已将添加到文件中的代码用粗体表示）：

# 其他导入省略此处。

**from django.http import HttpResponseRedirect**

**from ecomstore.checkout import checkout**

## **from ecomstore import settings**

def show_cart(request, template_name):

if request.method == 'POST':

postdata = request.POST.copy()

if postdata['submit'] == 'Remove':

cart.remove_from_cart(request)

if postdata['submit'] == 'Update':

cart.update_cart(request):

**if postdata['submit'] == 'Checkout':**

**checkout_url = checkout.get_checkout_url(request)**

**return HttpResponseRedirect(checkout_url)**

cart_items = cart.get*cart*items(request)

page_title = 'Shopping Cart'

cart_subtotal = cart.cart_subtotal(request)

## **# for Google Checkout button**

**merchant_id = settings.GOOGLE_CHECKOUT_MERCHANT_ID**

return render_to_response(template_name, locals(),

context_instance=RequestContext(request))

正如您所看到的，这段代码只是处理了当有人在我们的模板中点击“结账”按钮时的事件。如果它检测到表单中的提交值是“结账”，则它将调用我们的 checkout.py 模块以获取用户应重定向到的 URL。checkout.py 实际上调用 google_checkout.py 模块以获取 URL，并将当前请求对象传递给处理链。google_checkout.py 返回 URL 并将其发送回处理链，我们的视图使用 Django 的 HttpResponseRedirect 实用工具将用户发送到 Google Checkout。

现在，请在浏览器中打开您的网站，添加一个产品到购物车，看看现在的购物车页面。您应该在购物车页面上看到 Google Checkout 按钮，就像我在图 5-3 中展示的那样。

![](img/index-145_1.jpg)

**图 5-3.** 带有 Google Checkout 按钮的我们的购物车页面。

现在我们已经设置好了，让我们来测试一下。您只需要另一个 Google 账户，这个账户不同于您注册 Google Checkout 商户时使用的账户。为了使用沙盒账户测试结账，Google 提供了四张测试信用卡，您可以使用这些信用卡下订单，而实际上没有人会被收取任何费用。它们仅用于确保您正确地编写了所有代码。在我撰写本文时，以下是您可以使用的四张虚拟信用卡，列在表 5-1 中。

**表 5-1.** 用于您的沙盒 Google Checkout 账户的测试信用卡

**卡类型**

**卡号**

**CVC**

## **到期日期**

### 美国运通

3782 8224 6310 005

任意四位数字

任意未来日期

发现卡

6011 1111 1111 1117

任意三位数字

任意未来日期

万事达卡

5555 5555 5555 4444

任意三位数字

任意未来日期

维萨卡

4111 1111 1111 1111

任意三位数字

任意未来日期

现在让我们来了解一下，这样你就能对顾客将要看到的内容有所了解。点击现在装饰你购物车页面的那个又大又闪亮的“Google Checkout”按钮，你应该会被重定向到 Google Checkout 过程的第一个步骤，其中应该有购物车内容的摘要。在我的电脑上，我已经登录到我的个人 Google 账户进行测试，并被提示输入信用卡和账单信息。

如果你偶然还登录了你之前用作商家的 Google 账户，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊优惠。注意，他们可以在图 5-5 中选择接收来自你网站的促销优惠。

**图 5-5.** 注意“促销电子邮件”框已被勾选。

图 5-5 中的细节可能会让你感到困惑，因为我使用的假客户“Ship to”信息碰巧与供应商相同，供应商信息是“Django ECommerce”而不是“Modern Musician”。在现实世界中，“Ship to”信息将是你的客户信息，你的地址将出现在顶部。

点击“现在下单”按钮。你将被带到“谢谢！”页面，该页面向客户显示返回你网站的链接以及他们如何跟踪订单的信息。Google Checkout 甚至会发送一封电子邮件，其中包含有关他们在你网站上放置的订单的详细信息。

![](img/index-147_1.jpg)

![](img/index-147_2.jpg)

**第 5 章** 站点结账与订单

**图 5-6.** 使用 Google Checkout 完成后的“谢谢！”页面。

现在客户已经下单，作为供应商的你需要履行订单。Google Checkout Merchant 系统使整个过程相当简单。使用你刚刚放置测试订单的个人 Google 账户注销，然后登录到你用作商家的 Google 账户。

如果你使用你之前用作商家的 Google 账户登录，你将看不到购物车中的任何内容。你需要点击回到你网站上的购物车页面，在另一个浏览器标签中注销那个 Google 账户，然后再次点击“Google Checkout”按钮。此外，如果你在重定向到 Checkout API 时遇到一些无法解释的问题，请尝试在 GOOGLE_CHECKOUT_URL 的末尾添加/diagnose。这是你可以用来调试问题的设置，并且在重定向后，Google Checkout 界面将显示一条简短的消息，解释错误的性质。

第一步，带有购物车摘要和账单信息，应该看起来像图 5-4。

![](img/index-146_1.jpg)

![](img/index-146_2.jpg)

**第 5 章** 站点结账与订单

**图 5-4.** 使用 Google Checkout 的步骤 1 截图。我已经登录。

输入表 5-1 中的测试信用卡之一的信息。由于你只是在测试，所以持卡人姓名、到期日期和 CVV 并不重要。提交这些信息后，你将被带到确认页面，你可以选择配送并选择特殊

# 这个视图将以安全方式提供服务

(r'^secure_data/$', 'secure_view', { 'SSL':True }, 'secure_view'),

# 而这个视图则不会以安全方式提供服务

(r'^not_so_secure/$', 'insecure_view', { 'SSL':False }, 'insecure_view'),

如果 SSL 变量没有传递给特定的 URL，那么它就不会以安全方式提供服务。因此，我们甚至不需要

确保我们为所有不需要 SSL 的视图添加 'SSL':False。只要我们将其设置为 True，并且

对于所有需要安全传输的视图，我们就可以设置好了。

至少，就我们的小型 Web 项目而言，我们已经设置好了。不幸的是，我们在书中一直

在书中玩弄的测试服务器*不*配备处理通过 SSL 提供页面。这是一个需要由实际的 HTTP Web 服务器来处理的大任务，例如 Apache。我们将在第 15 章中更详细地介绍我们项目的设置，当我们讨论部署时。

现在，让我们将 SSL 中间件 4 集成到我们的项目中。一旦你掌握了这段代码，请将其保存为名为 SSLMiddleware.py 的文件，并将其放在项目的根目录中。

然后，在你的 settings.py 文件的 MIDDLEWARE_CLASSES 部分，添加以下行：

'ecomstore.SSLMiddleware.SSLRedirect',

现在你可以在你的视图中使用 SSL 了。当我们还在 settings.py 中时，请前往文件的顶部，并添加以下代码行以定义一个常量：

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

# 每个个体状态

SUBMITTED = 1

PROCESSED = 2

SHIPPED = 3

CANCELLED = 4

# 可能的订单状态集合

ORDER_STATUSES = ((SUBMITTED,'已提交'),
(PROCESSED,'已处理'),
(CHAPTER 5 ■ 网站检查与订单),

(SHIPPED,'已发货'),
(CANCELLED,'已取消'),)

# 订单信息

date = models.DateTimeField(auto_now_add=True)

status = models.IntegerField(choices=ORDER_STATUSES, default=SUBMITTED)

ip_address = models.IPAddressField()

last_updated = models.DateTimeField(auto_now=True)

user = models.ForeignKey(User, null=True)

transaction_id = models.CharField(max_length=20)

# 联系信息

email = models.EmailField(max_length=50)

phone = models.CharField(max_length=20)

# 发货信息

shipping_name = models.CharField(max_length=50)

shipping_address_1 = models.CharField(max_length=50)

shipping_address_2 = models.CharField(max_length=50, blank=True)

shipping_city = models.CharField(max_length=50)

shipping_state = models.CharField(max_length=2)

shipping_country = models.CharField(max_length=50)

shipping_zip = models.CharField(max_length=10)

# 账单信息

billing_name = models.CharField(max_length=50)

billing_address_1 = models.CharField(max_length=50)

billing_address_2 = models.CharField(max_length=50, blank=True)

billing_city = models.CharField(max_length=50)

billing_state = models.CharField(max_length=2)

billing_country = models.CharField(max_length=50)

billing_zip = models.CharField(max_length=10)

def __unicode__(self):

return '订单编号 ' + str(self.id)

@property

def total(self):

total = decimal.Decimal('0.00')

order_items = OrderItem.objects.filter(order=self)

for item in order_items:

total += item.total

return total

class OrderItem(models.Model):

product = models.ForeignKey(Product)

quantity = models.IntegerField(default=1)

price = models.DecimalField(max_digits=9,decimal_places=2)

order = models.ForeignKey(Order)

@property

def total(self):

return self.quantity * self.price

@property

def name(self):

return self.product.name

@property

def sku(self):

return self.product.sku

def __unicode__(self):

return self.product.name + ' (' + self.product.sku + ')'

def get_absolute_url(self):

return self.product.get_absolute_url()

大部分内容应该看起来很熟悉。这里我们新添加的是在订单模型中为状态字段定义了四种可能的设置，通过逐个命名、分配整数值，然后以元组的形式列出所有这些设置。实际的状态字段是一个 IntegerField，用于存储相应的数字，我们通过传递一个 choices 关键字参数来给 UI 提供这个列表。我们还指定了一个默认值，所以当下单时，它将被设置为“已提交”。

以下是我们的状态含义：

- 已提交：信用卡有效，订单已保存。它已准备好供我们处理。
- 已处理：提交后的订单经过审查后，我们可以将其标记为已处理，让发货人员知道订单已准备好发货。
- 已发货：订单已由管理员（可能是你）处理和批准，因此可以正式准备并发货给客户（这可能是你）。
- 已取消：客户通过电子邮件或电话联系公司，决定不进行整个交易。

你应该根据自己的组织及其结账流程更改自己的状态，使其具有逻辑意义。

将此代码放入位置后，请回到您的 shell 并运行 manage.py syncdb 以创建新的数据库表。

结账表单

在花费了大量时间设置订单模型所需的众多字段之后，我们将从结账表单的相对简洁的表单类中受益。我们仍然会做一些事情来确保结账过程顺利进行，这需要我们进行一些自定义验证。我们可以做的第一件事是验证用户提供的信用卡号。实际上，我们可以不提交任何调用 Authorize.Net 或其他网关的请求来完成这项工作。

实际上，信用卡号并不是随机生成的数字。例如，你不能像大多数数字序列那样，通过将你的信用卡号最后一位加一来确定一个有效的信用卡号。你可以通过使用校验和来验证信用卡号是否有效。

这被称为 Luhn 算法。为了验证卡号，从数字序列的右侧开始，将每第二个数字的值加倍（因此，“8”将变成“16”）。然后，将所有数字相加（上述“16”将是“1+6”，或“7”）。如果结果的和能被 10 整除，则有一个有效的信用卡号。（当然，严格来说，校验和。这并不意味着客户实际上有一个有效的信用卡。）

这个校验和并不提供任何加密意义上的安全，但它可以在实际提交到支付网关之前捕获一些小错误。幸运的是，社区已经定义了一个 Python 函数，我们可以用于自己的验证。

我们还将验证客户提供的电话号码至少有 10 位数字。你可能已经注意到，在我们定义模型时，电话号码字段的数据类型是 CharField，而不是 PhoneNumberField。我选择这样做，以便在开始接收来自加拿大、墨西哥或其他地方的订单时，不会遇到问题，那里的电话号码格式可能与美国的电话号码格式大不相同。

- **注意** 虽然这里不会涉及相关内容，但 Django 实际上自带了一个名为 localflavor 的模块，用于处理其他国家表单信息的捕获：http://docs.djangoproject.com/en/dev/ref/contrib/localflavor/

我们的表单文件还需要构建一些自定义的下拉菜单，用于年份、从当前年份到未来 12 年的年份列表以及可能的信用卡类型列表。我们将实现这些作为单独的函数，我们的表单可以快速引用。

因此，在结账应用目录中，创建一个名为 forms.py 的新文件，并将以下代码插入其中：from django import forms from ecomstore.checkout.models import Order

import datetime

import re

def cc_expire_years():

current_year = datetime.datetime.now().year

years = range(current_year, current_year+12)

return [(str(x),str(x)) for x in years]

def cc_expire_months():

months = []

for month in range(1,13):

if len(str(month)) == 1:

numeric = '0' + str(month)

else:

numeric = str(month)

months.append((numeric, datetime.date(2009, month, 1).strftime('%B')))

return months

CARD_TYPES = (('Mastercard','Mastercard'),
('VISA','VISA'),
('AMEX','AMEX'),
('Discover','Discover'),)

def strip_non_numbers(data):

""" 移除所有非数字字符 """

non_numbers = re.compile('\D')

return non_numbers.sub('', data)

# 网关测试信用卡将无法通过此验证

def cardLuhnChecksumIsValid(card_number):

""" 检查卡号是否通过 Luhn mod-10 校验和 """

sum = 0

num_digits = len(card_number)

oddeven = num_digits & 1

for count in range(0, num_digits):

digit = int(card_number[count])

if not (( count & 1 ) ^ oddeven ):

digit = digit * 2

if digit > 9:

digit = digit - 9

sum = sum + digit

return ( (sum % 10) == 0 )

class CheckoutForm(forms.ModelForm):

def __init__(self, *args,* *kwargs):

super(CheckoutForm, self).__init__(*args,* *kwargs)

# 覆盖默认属性

for field in self.fields:

self.fields[field].widget.attrs['size'] = '30'

self.fields['shipping_state'].widget.attrs['size'] = '3'

self.fields['shipping_state'].widget.attrs['size'] = '3'

self.fields['shipping_zip'].widget.attrs['size'] = '6'

self.fields['billing_state'].widget.attrs['size'] = '3'

self.fields['billing_state'].widget.attrs['size'] = '3'

self.fields['billing_zip'].widget.attrs['size'] = '6'

self.fields['credit_card_type'].widget.attrs['size'] = '1'

self.fields['credit_card_expire_year'].widget.attrs['size'] = '1'

self.fields['credit_card_expire_month'].widget.attrs['size'] = '1'

self.fields['credit_card_cvv'].widget.attrs['size'] = '5'

class Meta:

model = Order

exclude = ('status','ip_address','user','transaction_id',)

credit_card_number = forms.CharField()

credit_card_type = forms.CharField(widget=forms.Select(choices=CARD_TYPES))

credit_card_expire_month =

forms.CharField(widget=forms.Select(choices=cc_expire_months()))

credit_card_expire_year =

forms.CharField(widget=forms.Select(choices=cc_expire_years()))

credit_card_cvv = forms.CharField()

第五章：站点结账与订单

def clean_credit_card_number(self):

cc_number = self.cleaned_data['credit_card_number']

stripped_cc_number = strip_non_numbers(cc_number)

if not cardLuhnChecksumIsValid(stripped_cc_number):

raise forms.ValidationError('您输入的信用卡信息无效。')

def clean_phone(self):

phone = self.cleaned_data['phone']

stripped_phone = strip_non_numbers(phone)

if len(stripped_phone) < 10:

raise forms.ValidationError('请输入带有区号的正确电话号码。（例如：555-555-5555）')

return self.cleaned_data['phone']

在这里，我们定义了一些辅助函数，在到达表单之前就已经定义好了。在我们到达表单类本身之前，让我们先了解一下这些函数。

cc_expire_years() 生成一个年份列表，我们可以用它来为信用卡到期年份下拉菜单提供选项。我们以当前年份为种子，创建一个列表，该列表延伸到未来 12 年，然后返回一个由每个年份的元组组成的 Python 列表。此函数的最后一行使用 Python *列表* *推导式* 来构建结果。调用此函数的输出（简化版）如下：[('2009', '2009'), ('2010', '2010'), … ] # 等等

cc_expire_months() 比较复杂，它创建一个表示每年各月的 Python 列表，其中每个元组包含一个两位数的字符串和月份的名称。我们通过迭代每个月的序数值，并在每个月的第一天调用 strftime(‘%B’) 来获取月份的完整名称。调用此函数返回以下（简化版）列表：

[('01', 'January'), ('02', 'February'), … ] # 等等

CARD_TYPES 是一个硬编码的元组，包含我们网站将接受的信用卡类型。顺便说一下，所有这些卡类型都有可以安全使用 Luhn 算法验证的数字。

strip_non_numbers() 函数接受一个字符串，删除所有非数字字符，并仅返回一个字符串。我们使用 Python 正则表达式模块来完成此操作，找到所有非数字数字，并将它们替换为空字符串。我们将使用此函数来验证信用卡号码和电话号码。

最后一个辅助方法是 cardLuhnChecksumIsValid()，它接受一个信用卡号码，如果该卡符合 Luhn mod 10 验证，则返回 true。您可以随时尝试解码这个 Python 小巧玲珑的宝贝，下次您厌倦了数独，想要为您的头脑找一个真正的挑战。

现在，我们来到了 CheckoutForm 类。这是一个 ModelForm 的子类，因此，由于与内部 Meta 类中的 Order 模型相关联，将具有 Order 模型中的所有字段。首先，我想明确设置每个表单字段的 size 属性，这样我就可以明确控制每个字段的显示方式。例如，询问州代码的输入，如果它只显示为几个字符长，就更有意义。

因此，我们覆盖了表单的默认构造函数来操作表单字段。我首先遍历所有字段，并给每个字段一个显式的 size 属性，其值为 30。然后，我评估其他字段，根据我们要求用户输入的类型，给它们一个合理的自定义大小值。

内部 Meta 类除了指定相应的模型类之外，还有一个 exclude 值。我们向 exclude 提供我们想要从表单中排除的值的列表。例如，我们不希望允许客户提交自己的 IP 地址。我们将在保存订单之前设置此值。

我们从表单中排除的值在调用表单实例的 is_valid() 方法时也不会被验证。因此，尽管这些字段由模型要求，但我们可以在客户提交订单表单时接受这些字段为空值。

接下来，我们向表单添加了五个字段，使我们能够捕获信用卡信息。这些字段不是模型的一部分，因为出于安全原因，我们不会将客户信用卡信息存储在我们的数据库中。然而，我们仍然需要让客户在提交订单信息的同时提交这些信息，这样我们就可以为他们销售的商品收费。

请注意，信用卡的三个字段实际上将以下拉菜单的形式在我们的表单中呈现，其中包含我们从之前创建的三个辅助方法中提取的值。

最后，在表单类内部，我们指定了两个自定义 clean_field_name() 方法，以检查用户提供的资料是否符合模型的规则。在这两个中，我们删除用户输入值中的所有非数字字符，并运行自己的验证。我们只是确保电话号码至少有 10 位数字，并且信用卡号码符合 Luhn mod 10 算法。

这就是表单的全部内容。在接下来的一秒钟内，当我们开始编写结账过程的模板时，您将看到使用 ModelForm 如何帮助我们节省大量时间。

授权和捕获

现在，让我们创建调用 Authorize.Net API 并在客户结账时获取资金的代码。一旦您从 Authorize.Net 收到电子邮件，告知他们已批准您的开发者测试账户，您应该看到一个登录名、密码和其他内容的列表。您需要记住的两个是 API Login 和 Transaction Key，这两个值是在进行测试调用时需要提供的两个值。

打开您的项目 settings.py 文件，并添加以下配置值：

AUTHNET_POST_URL = 'test.authorize.net'

AUTHNET_POST_PATH = '*gateway*transact.dll'

AUTHNET_LOGIN = [您的登录名]

AUTHNET_KEY = [您的交易密钥]

显然，您将需要在上述代码的上一行中插入自己的有效 API Login 和 Transaction key。一旦您有了它，请保留该电子邮件，因为它包含您在提交测试订单时需要使用的测试信用卡值。

在您的结账应用目录中，创建一个新文件，并将其命名为 authnet.py。此文件将包含一个执行单个授权和资金捕获的功能：

from ecomstore import settings

import httplib

import urllib

def do*auth*capture(amount='0.00', card_num=None, exp_date=None,card_cvv=None):

delimiter = '|'

raw_params = {

'x_login':settings.AUTHNET_LOGIN,

'x_tran_key':settings.AUTHNET_KEY,

'x_type':'AUTH_CAPTURE',

'x_amount':amount,

'x_version':'3.1',

'x_card_num':card_num,

'x_exp_date':exp_date,

'x_delim_char':delimiter,

'x_relay_response':'FALSE',

'x_delim_data':'TRUE',

'x_card_code':card_cvv

}

params = urllib.urlencode(raw_params)

headers = { 'contenttype':'application/x-www-form-urlencoded',

'content-length':len(params) }

post_url = settings.AUTHNET_POST_URL

post_path = settings.AUTHNET_POST_PATH

cn = httplib.HTTPSConnection(post_url,httplib.HTTPS_PORT)

cn.request('POST',post_path,params,headers)

return cn.getresponse().read().split(delimiter)

我们的单个函数 do*auth*capture() 是确保您因辛勤工作而获得稳定工资的函数。让我们看看它在做什么。

首先，我们指定一个分隔符字符。当 Authorize.Net 返回交易结果时，它将使用我们指定的字符或字符组来分隔它们。使用管道（|）字符相对安全，因为响应数据不应该包含这些字符之一。

接下来，我们指定我们将与请求一起发布的所有参数。这包括 API 凭证，例如 API Login 和 Transaction Key、信用卡信息以及我们想要从客户的账户中捕获的金额。我们还指定了交易类型，在这种情况下，是 'AUTH_CAPTURE'。

然后，我们对参数进行 URL 编码，以便进行实际的 POST 请求，这仅仅给它们典型的 URL 格式：x_login=api_login_here&x_tran_key=transaction_key_here&。等等。这种方式的 URL 编码还将某些 URL 不合法字符转换为以 % 字符为前缀的两位十六进制等效字符。最常见的例子是空格字符，它不允许在 URL 中使用，但用 %20 来表示。

然后，我们为请求准备一个标题字典，并设置两个变量，其中包含我们将要发布的 URL 和路径。然后我们到达实际处理连接、请求和读取响应的几行代码。

响应将以我们在请求中指定的相同字符分隔。它发送回许多参数，但我们只关心两个：第一个是响应代码，第七个是唯一的事务 ID，该 ID 识别此交易，以便在将来对 API 的任何调用（例如，对订单发出取消或信用交易）。

因此，我们得到的响应将是一个看起来像这样的字符串：

'1|1|1|4… #等等'

我们调用 split() 方法来调用此字符串，传递分隔符，这样我们就得到一个返回给我们这些值的 Python 列表：

['1','1','1','4', …] # 等等

有关 Authorize.Net 在每次交易尝试后返回给您的响应的更多信息，请参阅高级集成方法 (AIM) 实施指南，您可以从 http://developer.authorize.net/guides/ 下载。现在，我将介绍我们将利用处理代码中的几个要点。

9 请参阅 http://www.w3schools.com/TAGS/ref_urlencode.asp 以获取字符编码的完整列表。并非所有这些字符都需要在 URL 中进行编码。

第五章：站点结账与订单

订单处理

现在，让我们准备一个模块，它将处理大量逻辑，并将直接由我们的视图调用。打开我们在本章中创建的 checkout.py 模块，其中包含孤独的 get_checkout_url() 函数。修改该函数，并向文件添加以下两个：

from ecomstore.checkout import google_checkout

from ecomstore.cart import cart

from ecomstore.checkout.models import Order, OrderItem

from ecomstore.checkout.forms import CheckoutForm

from ecomstore.checkout import authnet

from ecomstore import settings

from django.core import urlresolvers

import urllib

# 从结账模块返回 URL

def get_checkout_url(request):

return urlresolvers.reverse('checkout')

def process(request):

# 交易结果

APPROVED = '1'

DECLINED = '2'

ERROR = '3'

HELD_FOR_REVIEW = '4'

postdata = request.POST.copy()

card_num = postdata.get('credit_card_number','')

exp_month = postdata.get('credit_card_expire_month','')

exp_year = postdata.get('credit_card_expire_year','')

exp_date = exp_month + exp_year

cvv = postdata.get('credit_card_cvv','')

amount = cart.cart_subtotal(request)

results = {}

response = authnet.do*auth*capture(amount=amount,

card_num=card_num,

exp_date=exp_date,

card_cvv=cvv)

if response[0] == APPROVED:

transaction_id = response[6]

order = create_order(request, transaction_id)

results = {'order_number':order.id,'message':''}

if response[0] == DECLINED:

results = {'order_number':0,

‘message':'您的信用卡存在问题。'}

if response[0] == ERROR or response[0] == HELD_FOR_REVIEW:

results = {'order_number':0,'message':'处理您的订单时发生错误。'}

return results

def create_order(request,transaction_id):

order = Order()

checkout_form = CheckoutForm(request.POST, instance=order)

order = checkout_form.save(commit=False)

order.transaction_id = transaction_id

order.ip_address = request.META.get('REMOTE_ADDR')

order.user = None

order.status = Order.SUBMITTED

order.save()

# 如果订单保存成功

if order.pk:

cart_items = cart.get*cart*items(request)

for ci in cart_items:

# 为每个购物车项创建订单项

oi = OrderItem()

oi.order = order

oi.quantity = ci.quantity

oi.price = ci.price # 现在使用 @property

oi.product = ci.product

oi.save()

# 所有设置完成，清空购物车

cart.empty_cart(request)

# 返回新的订单对象

return order

这三个函数中有很多事情在进行。第一个函数我们仅仅做了修改，使其通过使用 urlresolvers 模块返回结账页面的位置（我们还没有创建这个页面）。

第二个函数 process()将在我们确定订单结账表单有效时被我们的视图调用，以实际处理信用卡。我们首先设置了四个常量，代表我们可能从 API 调用中得到的四种可能的响应代码。“批准”表示一切顺利，我们将毫无问题地拿到他们的钱。“拒绝”表示客户的信用卡处理失败，最后两个，“错误”和“待审查”，基本上是错误代码，让我们知道出了点问题。

接下来，我们从表单的 POST 数据中提取信用卡数据，并获取购物车的小计，这是我们打算向客户收取的金额。然后我们调用我们在上一节中设置的 do*auth*capture()函数，返回一个包含交易如何进行的所有信息的 Python 列表。我们查看列表的第一个索引中的响应代码：

response[0]

我们将它与可能的响应列表进行比较。如果状态是批准的，我们从响应中获取交易 ID，调用创建订单的函数，并准备一个名为 results 的 Python 字典，包含两个条目以返回给用户界面进行处理。其他三个交易代码也构建一个包含相同两个条目的 Python 字典，这些条目的值将根据我们的 API 调用的结果而有所不同，并且我们的视图将分别处理它们。

最后，create_order()函数只是简单地遍历创建从我们之前创建的表单创建的 Order 模型实例的过程。然后，在我们实际保存订单之前，我们更新模型上的一些值，即远程 IP 地址、当前用户（目前为 None）和订单状态，默认设置为已提交。

如果订单保存正确，那么我们遍历购物车中的所有项目，并为每个项目创建一个 OrderItem 实例，将其连接到新的 Order 实例，并依次保存每个实例。

然后，我们清空购物车，清除用户刚刚购买的项目会话。显然，我们只想在确定他们已经提供了有效的结账信息后清空购物车，所以这发生在整个结账流程的非常晚的阶段。

我们正在调用 cart.py 模块中的一个函数，该函数尚不存在，用于清除客户的购物车。在您的购物车应用目录中打开 cart.py，并添加以下两个方法：

def is_empty(request):

return cart_item_count(request) == 0

def empty_cart(request):

user_cart = get*cart*items(request)

user_cart.delete()

第一个方法返回一个简单的 True 或 False，我们可以用它来检查购物车是否为空，我保证，当我们到达结账视图函数时，我们会使用它。第二个方法是当我们准备好清除用户购物车中的对象时调用的函数。

结账视图和 URL

目前，当客户点击我们的购物车页面时，他们仍然会看到一个 Google Checkout 按钮，该按钮将他们从我们的网站上重定向到结账页面。有了这个新代码，我们准备进行更改。让我们进行一些更改，以使我们的网站上能够进行结账。

首先，让我们更改 cart.html 文件中的按钮。您可以注释掉生成 Google Checkout 按钮的大量代码，并用以下输入替换它：

<input type="submit" name="submit" value="结账" alt="结账" /> 因为购物车视图函数正在调用 get_checkout_url()函数，而且因为我们已经在上一节中修改了这个函数，所以我们不需要对购物车视图函数进行任何更改。

然而，现在是时候设置我们需要的两个 URL 和视图，以便进行结账。我们将需要两个视图来处理我们的结账流程：一个结账订单表单页面，以及一个显示订单信息并告知客户我们已经成功处理了他们的订单的收据页面。您会注意到，我们不会创建一个“确认您的订单”页面，这个页面通常位于订单表单和收据页面之间，允许客户在提交之前查看他们的订单信息。我们不会在这个示例中包含这一步骤，以保持示例简单，但您可能需要进行自己的研究，看看您的客户在结账过程中是否欣赏确认页面。

在您的项目结账应用目录中创建一个新的 urls.py 模块，并将以下两个 URL 定义输入其中：

```python
from django.conf.urls.defaults import *
from ecomstore import settings
urlpatterns = patterns('ecomstore.checkout.views',
    (r'^$', 'show_checkout', {'template_name': 'checkout/checkout.html',
        'SSL': settings.ENABLE_SSL }, 'checkout'),
    (r'^receipt/$', 'receipt', {'template_name': 'checkout/receipt.html',
        'SSL': settings.ENABLE_SSL },'checkout_receipt'),
)
```

请注意，这两个 URL 都设置为利用我们在本章早期连接的 SSL 中间件。当我们部署并设置 ENABLE_SSL 值为 True 时，这两个 URL 将通过 HTTPS 安全地提供服务。

现在，打开您的结账应用目录中的 views.py 模块，并添加以下导入和两个视图函数：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from django.core import urlresolvers
from django.http import HttpResponseRedirect
from ecomstore.checkout.forms import CheckoutForm
from ecomstore.checkout.models import Order, OrderItem
from ecomstore.checkout import checkout
from ecomstore.cart import cart

def show_checkout(request, template_name='checkout/checkout.html'):
    if cart.is_empty(request):
        cart_url = urlresolvers.reverse('show_cart')
        return HttpResponseRedirect(cart_url)
    if request.method == 'POST':
        postdata = request.POST.copy()
        form = CheckoutForm(postdata)
        if form.is_valid():
            response = checkout.process(request)
            order_number = response.get('order_number',0)
            error_message = response.get('message','')
            if order_number:
                request.session['order_number'] = order_number
                receipt_url = urlresolvers.reverse('checkout_receipt')
                return HttpResponseRedirect(receipt_url)
            else:
                error_message = 'Correct the errors below'
        else:
            form = CheckoutForm()
        page_title = 'Checkout'
        return render_to_response(template_name, locals(), context_instance=RequestContext(request))

def receipt(request, template_name='checkout/receipt.html'):
    order_number = request.session.get('order_number','')
    if order_number:
        order = Order.objects.filter(id=order_number)[0]
        order_items = OrderItem.objects.filter(order=order)
        del request.session['order_number']
    else:
        cart_url = urlresolvers.reverse('show_cart')
        return HttpResponseRedirect(cart_url)
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))
```

首先，当某人首次访问结账页面时，我们会检查他们的购物车是否为空。如果为空，我们会立即将他们重定向回购物车页面，在那里他们可以看到他们的空购物车。由于访问结账页面的唯一方式是在购物车页面上点击“结账”按钮，而这个按钮只有在购物车中有物品时才会显示，因此这种情况不太可能发生。这是一个很好的措施，以防止任何人尝试使用空购物车结账。

接下来，如果页面是通过典型的 GET 请求访问的，我们将显示空购物车表单。

然而，如果是一个 POST 请求，我们假设用户正在尝试提交他们的信息并下订单。

在这个代码块中，我们检查提交的表单中是否有有效数据。如果没有，则不会执行处理，并重新显示带有错误信息的表单，供客户在重新提交之前进行更正。

如果表单中没有验证错误，我们将把我们的请求传递给结账模块中的 process()函数。我们解析出函数发送回我们的响应字典中的订单号。

如果处理订单时出现任何问题，订单号将有一个值为 0，我们将重新显示带有 process()函数返回的任何错误信息的表单。

如果订单号是一个有效的非零数字，我们可以假设账单信息已正确处理，并将用户重定向到收据页面。在此之前，我们将订单号存储在客户的会话中，这样我们就可以在收据页面上显示订单详情。

在 receipt()视图函数中，我们尝试从客户的当前会话中检索订单号。如果找到该号码，我们将检索订单信息，这些信息将在收据页面上显示。如果没有找到，我们假设有人没有刚刚下订单就手动输入了收据页面 URL。就像结账页面和空购物车的客户一样，我们将把没有订单号的客户重定向到购物车页面。

请注意，在 receipt()函数中，我们还明确删除了用户会话中的 order_number 会话变量。最好在不再需要它们时立即清理并删除会话变量。会话信息存储在您的数据库中，如果未经检查，可能会变得非常大。如果表变得太大，可能会阻碍您网站的性能。

顺便说一句，如果您想清除*所有*旧会话信息，您可以使用 Django 在系统 shell 中提供的命令：

```bash
$ python manage.py cleanup
```

这将删除任何设置 expire_date 为过去某个时间的会话记录。

结账模板和订单表单

现在，我将采取不同的方法来构建我们的结账页面。它将显示一个订单，这将是我们在前面创建的 CheckoutForm 的渲染实例。但是，我们不会简单地调用表单实例的 as_p()并让 Django 自动为我们生成整个表单。我们希望尽可能多地控制表单的外观，因为当销售额开始下降时，这可能会引起管理层的极大关注。因此，您的订单表单页面可能会经历几次重新设计。为了应对这种情况，我们将手动创建它。

然而，我们不想完全手动创建整个页面。我们不想手动构建每个表单元素，因为我们将在表单的多个字段中重复自己。

因此，我们将在这两者之间找到一个舒适的平衡。表单的每个字段都将使用我们自己的自定义包含标签进行渲染，我们将在现在创建它。在您的项目模板/标签目录中创建一个新的文件，并将其命名为 form_table_row.html。将以下 HTML 和 Django 模板代码放入其中：

```html
<tr>
    <th>
        {% if form_field.field.required %}*{% endif %}
        {{ form_field.label_tag }}
    </th>
    <td>
        {% if form_field.errors %}
        <ul class="errorlist">
            {% for error in form_field.errors %}
            <li>{{ form_field.label }}: {{ error }}</li>
            {% endfor %}
        </ul>
        {% endif %}
        {{ form_field }}
    </td>
</tr>
```

如您所见，我们的表单的每个字段都将位于自己的表格行中，有两列：第一列用于

标签元素与输入相关，第二个用于实际输入元素。如果你仔细观察，这里还有其他两件事在进行。首先，我们列出了与每个字段相关的表单错误，就在请求它们的输入上方。因此，一个鲜红色的消息将直接显示在任何有验证错误的字段上方，让客户可以轻松找到并纠正它们。

但是看看阅读{% if form_field.field.required %}*{% endif %}这一行。通常，

互联网上的表单通过星号(*)标记必填字段。这通常要求表单创建者和负责维护数据库的人（在较小的组织中，这两个人可能是一个人）一起合作，确定哪些字段是必填的，然后表单开发者会在每个必填字段旁边放置一个星号。

然而，在我们的案例中，模型类包含有关数据库约束的信息。它知道哪些字段是必填的，哪些不是。由于我们的表单类直接基于模型，我们可以实际使用这个{% if %}块，让星号字符自动出现在每个必填字段名称旁边，完全独立。这会自动发生，如果模型定义发生变化，我们就不需要更新模板。

当然，为了让这个包含标签正常工作，我们需要创建实际的函数定义，以便我们的模板可以加载和使用这个标签。在你的 checkout 应用目录中创建一个名为 templatetags 的子目录，并创建必要的 __init__.py 文件以及一个名为 checkout_tags.py 的模块。

将以下代码输入到 checkout_tags.py 中：

```python
from django import template

register = template.Library()

@register.inclusion_tag("tags/form_table_row.html")
def form_table_row(form_field):
    return {'form_field': form_field}
```

现在，当我们在 checkout 订单表单模板中使用这个标签时，我们只需传递我们想要渲染的字段。

接下来，让我们进入最后一步：创建模板本身。在你的模板目录中，创建一个名为 checkout 的新子目录，用于存放我们应用程序的所有模板文件。

在这里创建两个文件：checkout.html 和 receipt.html。打开 checkout.html 并输入以下模板代码：

```html
{% extends "catalog.html" %}
{% load checkout_tags %}

{% block content %}
<h1>结账</h1>{% if error_message %}
<ul class="errorlist">
    <li>{{ error_message }}</li>
</ul>
{% endif %}
<form action="." method="post">
    <fieldset class="checkout">
        <legend>联系信息</legend>
        <table>
            {% form_table_row form.email %}
            {% form_table_row form.phone %}
        </table>
    </fieldset>
    <fieldset class="checkout">
        <legend>配送信息</legend>
        <table>
            {% form_table_row form.shipping_name %}
            {% form_table_row form.shipping_address_1 %}
            {% form_table_row form.shipping_address_2 %}
            {% form_table_row form.shipping_city %}
            {% form_table_row form.shipping_state %}
            {% form_table_row form.shipping_zip %}
            {% form_table_row form.shipping_country %}
        </table>
    </fieldset>
    <fieldset class="checkout">
        <legend>账单信息</legend>
        <table>
            {% form_table_row form.billing_name %}
            {% form_table_row form.billing_address_1 %}
            {% form_table_row form.billing_address_2 %}
            {% form_table_row form.billing_city %}
            {% form_table_row form.billing_state %}
            {% form_table_row form.billing_zip %}
            {% form_table_row form.billing_country %}
        </table>
    </fieldset>
    <fieldset class="checkout">
        <legend>信用卡信息</legend>
        <table>
            {% form_table_row form.credit_card_number %}
            {% form_table_row form.credit_card_type %}
            {% form_table_row form.credit_card_expire_month %}
            {% form_table_row form.credit_card_expire_year %}
            {% form_table_row form.credit_card_cvv %}
        </table>
    </fieldset>
    <table>
        <tr>
            <th colspan="2"><input type="submit" value="提交订单" class="submit" *><*th> </tr>
        </table>
    </form>
{% endblock %}
```

正如你所看到的，从非常高的层面来看，我们使用 HTML 将表单组织成不同的部分。

fieldset 元素，每个元素都有一个图例来描述分组，以及一个表格，我们在其中使用一个{% for_table_row %}标签来显示表单上每个字段。每个标签将渲染一个 HTML 表格行元素，其中包含标签、输入框以及错误信息区域，如果表单提交时存在任何验证错误。

在其上方，我们还定义了一个小的{% if %}块，用于检查 error_message 变量的存在并向用户显示。

现在打开 receipt.html 文件，并输入以下简单的模板代码：

第 5 章 站点结账与订单

{% extends "catalog.html" %}

{% load catalog_filters %}

{% block content %}

<table id="receipt">

<caption>您的订单已提交！<br *><br* >

您的订单编号是：{{ order.id }}

</caption>

<thead>

<tr>

<th scope="col">名称</th>

<th scope="col">价格</th>

<th scope="col">数量</th>

<th class="right" scope="col">总计</th>

</tr>

</thead>

<tfoot>

<tr>

<td colspan="4" class="right" style="height:30px;">

订单总计：{{ order.total|currency }}</td>

</tr>

</tfoot>

<tbody>

{% for item in order_items %}

<tr>

<td>{{ item.name }}</td>

<td>{{ item.price|currency }}</td>

<td>{{ item.quantity }}</td>

<td class="right">{{ item.total|currency }}</td>

</tr>

{% endfor %}

</tbody>

</table>

{% endblock %}

这是一个基本的表格，让客户知道他们的订单已成功提交，以及他们的订单摘要。

在我们将此代码在浏览器中测试运行之前，还有最后一件事。打开您的 css.css 文件，并输入以下几个用于结账表单的样式：

fieldset.checkout {

padding-bottom:15px;

margin-bottom:15px;

}

fieldset.checkout legend {

font-weight:bold;

color:Black;

margin-left:15px;

}

![](img/index-171_1.jpg)

第 5 章 站点结账与订单

fieldset.checkout table {

border-collapse:collapse;

width:100%;

}

fieldset.checkout table th {

text-align:right;

width:200px;

font-weight:normal;

}

fieldset.checkout input {

font-family:Courier;

font-size:Large;

}

table#receipt {

width:100%;

border-collapse:collapse;

}

现在让我们在浏览器中查看这个网站。运行 manage.py runserver，并在浏览器中查看网站。将一些产品添加到您的购物车中，然后点击新的结账按钮。您应该被带到结账页面，它应该如图 5-9 所示。

***图 5-9.** 结账页面上的订单表单.*

如果您想知道，是的，结账表单上的字体是 Courier。我选择这个字体是因为它是一种等宽字体，这意味着所有字母都获得相同数量的水平空间。我曾经为一家做结账表单的公司工作，我经常输入公司的地址来在我们的网站上放置测试订单。街道的名字是“Castilian Dr.”让我们用一个小字体来看看；我想让你告诉我我是否拼写正确：Castilian Dr

我的猜测是，你可能不得不仔细查看才能确定我是否拼对了字母的数量和正确的字母。我几乎每次都要眯起眼睛才能确保我拼对了。（毕竟，那只是*测试订单*。）但当我写这篇文章的时候，我即将 27 岁。我的视力不是很好，但如果*我*在确保正确拼写那个街道名字时都有困难，那么我确信有些人可能很难轻松阅读那段文字。

![](img/index-172_1.jpg)

第 5 章 站点结账与订单

它可能看起来很丑，但对最广泛的用户来说很方便。我非常怀疑结账表单上的字体会让人如此厌恶，以至于他们会停止结账过程，所以最好的做法是至少选择一个对最广泛的用户来说最易读的字体。

请继续填写完整的订单表单。当您到达账单信息时，使用您在通过 Authorize.Net 电子邮件收到的测试信用卡号码之一。

被批准。你可以尝试留空一些必填字段，或者提交电话号码时数字过少，以测试验证。

如果你在提交这些测试卡之一时遇到错误，关于你的信用卡无效，

你可能需要取消注释使用 Luhn mod 10 算法验证卡号的代码行，

因为测试信用卡号码可能无法通过这个校验和。

当你最终点击“提交订单”按钮并带有有效的订单信息时，

你应该会被重定向到一个看起来像图 5-10 的收据页面。

***图 5-10.** 感谢客户订购的收据页面。

现在，我们可以通过访问 Authorize.Net 网站来检查是否正确地放置了此订单。快速在心里记下你提交订单进行处理的时刻，然后，回到 Authorize.Net 发来的邮件，提到他们批准了你的申请。找到这封邮件中标记为“登录”和“密码”的两个值。这些是你将要用来登录开发者测试站的凭证。

前往 https://test.authorize.net/（或邮件中提供的链接）并使用你的测试账户登录和密码登录，然后点击报告。现在，你使用的测试账户凭证很可能不仅仅是你一个人在用。它们与其他拥有测试账户的开发者共享，所以你可能在日期和时间下拉菜单中看到的交易列表可能并不都是你放置测试订单的时间。如果你记下了放置测试订单的时间，这将帮助你确定运行交易列表时要选择哪个日期和时间。

一旦你找到一个与放置测试订单时间匹配的交易，点击“运行报告”，你应该会得到一个交易列表，其中应该有一个是你放置的，金额与你的订单相同，测试信用卡值也相同，如图 5-11 所示。

![](img/index-173_1.jpg)

第 5 章 网站结账与订单

***图 5-11.** Authorize.Net 按日期/时间显示的交易列表。

点击交易 ID 以查看订单的详细信息，包括日期、金额和交易类型。你还会注意到这个界面有一个“退款”按钮，你可以用它来退还客户的款项。如果不是测试订单，你需要退款，你可以很容易地通过 Authorize.Net 网站进行退款。

请注意，还有许多其他与客户信息相关的空字段，例如账单和发货信息，在这个屏幕上是空的。可选地，我们可以在提交信用卡详情进行处理时提交这些值。为了简化我们的示例，我们没有列出每一个。然而，你可以轻松地回去并很容易地向 Authorize.Net 发送更多信息。

至少，你可能考虑发送账单 ZIP 代码，因为 Authorize.Net 会验证这个值与账单信息的其他部分，这为你提供了一点额外的验证，并为你网站上的欺诈订单提供了保险。

订单管理

最后一部分是要让我们的员工能够实际浏览订单并在订单到来时完成它们。我们将把我们的订单和订单项模型连接到 Django 管理界面，这样我们就可以轻松浏览它们，通过状态或日期，或通过客户姓名或电子邮件来查找它们。

在你的结账应用目录中创建一个名为 admin.py 的新文件，并将以下代码放入此文件：

from django.contrib import admin

from ecomstore.checkout.models import Order, OrderItem

class OrderItemInline(admin.StackedInline):

model = OrderItem

extra = 0

class OrderAdmin(admin.ModelAdmin):

list_display = ('__unicode__','date','status','transaction_id','user')

list_filter = ('status','date')

search_fields = ('email','shipping_name','billing_name','id','transaction_id')

inlines = [OrderItemInline,]

fieldsets = (

('Basics', {'fields': ('status','email','phone')}),

![](img/index-174_1.jpg)

第 5 章 网站结账与订单

('Shipping', {'fields':('shipping_name','shipping_address_1',

'shipping_address_2','shipping_city','shipping_state',

'shipping_zip','shipping_country')}),

('Billing', {'fields':('billing_name','billing_address_1',

'billing_address_2','billing_city','billing_state',

'billing_zip','billing_country')}))

admin.site.register(Order, OrderAdmin)

在这里，我们采取了稍微不同的方法来连接模型。订单的详细信息应该完全显示在一页上。也就是说，订单应该与联系信息、账单信息和发货信息一起显示，所有相应的订单项都在一个页面上，而不是分开。

因此，我们使用 Django 管理界面的一项功能，允许我们显示（并编辑）与当前模型实例相关联的模型，这些模型通过外键或多对多关系相关联。由于订单项模型有一个与订单模型相关的外键，我们可以启用我们的管理界面来显示与每个订单一起的订单项。

首先，我们创建一个从 InlineModelAdmin 类继承的类。这里我们可以使用两个可能的值：TabularInline 和 StackedInline。我们将选择后者，创建一个名为 OrderItemInline 的类。我们引用我们想要显示的内联的模型。当我们配置它时，我们有选项在页面上留空表单，以便为订单创建新的订单项。因为我们不需要这个功能，所以我们也将 extra 字段设置为零。

然后，当我们通过 OrderAdmin 类连接 Order 模型时，我们使用两个新技巧。我们通过 inlines 字段连接 OrderItemInline 类。这将确保相关的订单项实例将在每个订单页面上显示。

此外，我们使用了一个名为 list_filter 的新属性，并指定了订单模型上的两个字段。有了这个，我们将能够通过状态和日期字段浏览订单，轻松地深入查找我们正在寻找的特定订单。除此之外，我们还指定了一些字段为 search_fields，这样在管理界面上的订单就可以通过搜索匹配这些字段中的任何一个文本来找到。

我们还在使用 fieldsets 属性通过分区我们的订单来在管理界面中显示，这允许我们将订单的详细信息分成逻辑分组，以便信息在瞬间更容易阅读。

一旦你将此代码放好，登录到管理界面。你应该在你的管理主页界面下看到一个名为“结账”的新部分，有一个链接可以浏览你网站上的订单。点击它，你应该会看到一个列表，其中包含你放置的每个测试订单，如图 5-12 所示。

***图 5-12.** 网站上放置的测试订单列表。

![](img/index-175_1.jpg)

第 5 章 网站结账与订单

点击这些订单之一，你应该会看到一个列出订单详细信息的页面。

在底部，你会看到订单中包含的项目列表，如图 5-13 所示。

***图 5-13.** 客户订单中包含的项目列表。

这很好。现在，随着订单在结账过程中向下移动，你可以根据需要更新每个订单的状态，将每个订单从“已提交”移动到“已处理”，最后到“已发货”（或者，你可能已经为你的流程自定义了这些步骤）。你的仓库的承运人可以使用管理界面查看每个订单的详细信息，使他们能够为发货准备包裹。

重要的是要指出，Django 的创建者警告说不要使用管理界面来

太多。这对于基本数据录入来说非常方便，但它并不是为了执行各种疯狂订单处理功能而构建的。对于不想立即开发自己的大型定制解决方案的组织，管理界面是一个很好的占位符。

只需记住，如果你发现自己正在尝试开发一种让 Django 管理界面打印出运货标签的方法，那么你可能已经到了应该考虑为订单处理创建自己的管理界面的地步。

现在，随着我们的测试凭据一切正常工作，切换到使用 Authorize.Net 处理真实支付变得极其简单。你只需要获取一些生产账户的实际凭据，然后将你的交易提交到 secure.authorize.net 作为主机值。

总结

本章非常注重 Python，充满了将我们的网站与支付网关集成的各种小技巧和提示，但这一切都值得麻烦。现在我们有一个完全功能性的网站，一旦我们切换开关并使订单处理上线，我们就可以用它来产生实际收入。无论你连接的是 Google Checkout 还是 Authorize.Net，现在你已经完成了本章的学习，你的网站现在可以作为一个电子商务网站运行。

本章的内容大量使用了 Python 的网络编程能力。如果你对如何使用 Python 进行网络编程感兴趣，可以查看 John Georzen 的《Python 网络编程基础》（Apress，2004）。这是一本关于该主题的优秀且全面的指南。

在下一章中，我们将连接由框架提供的 Django 认证系统，这样我们的用户就可以注册客户账户，在多个订单中重复使用他们的账单和发货信息，并在我们的网站上查看他们的订单历史。

