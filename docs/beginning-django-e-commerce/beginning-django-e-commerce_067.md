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



