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

