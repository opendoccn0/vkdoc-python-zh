# *etc.*

假设你已经正确地从订单模型中切除了所有字段，你应该能够运行

manage.py syncdb 而没有任何效果。在这个阶段，从实际应用的角度来看，你的模型定义并没有

真正发生变化。你只是将信息移动到了另一个类中。

确保你不会将用户字段从订单类移动到基类中。虽然用户将作为订单和配置文件模型中使用的 ForeignKey 字段，但在配置文件模型中的声明将大不相同，即每个用户实例只允许有一个配置文件。虽然一个用户可以有多个订单（我们当然希望我们的用户每人都有很多订单！），但我们将数据库约束为每个用户只能创建一个配置文件。这将会非常类似于一对一的关系。

这实际上为我们创建用户配置文件模型留下了很少的工作要做。打开

你新账户应用中的 models.py 模块，创建以下模型定义：

from django.db import models

from django.contrib.auth.models import User

from ecomstore.checkout.models import BaseOrderInfo

class UserProfile(BaseOrderInfo):

user = models.ForeignKey(User, unique=True)

def __unicode__(self):

return 'User Profile for: ' + self.user.username

我们在这里唯一奇怪的事情是为用户字段定义添加了 unique=True 关键字参数，这实际上将数据库约束为每个用户只允许有一个 UserProfile 类的实例。因为我们从 BaseOrderInfo 类继承，所以这个配置文件模型将包含我们想要存储的所有其他关于订单信息的数据字段。

最后一件事：打开你的 settings.py 文件，并将配置文件模型添加为配置模块到你的

项目：

AUTH_PROFILE_MODULE = ‘accounts.userprofile’

这是包含模型定义的应用的名称，以及模型本身的名称，全部使用小写。有了这个定义，从你的 shell 中运行 manage.py syncdb，以创建新的用户配置文件表。一旦表创建完成，我们就可以继续创建我们的 UI 和其他处理用户配置文件数据的逻辑。

订单信息页面

我们首先需要的是一种捕捉用户想要输入的联系人、配送和账单信息的方法。为此，我们需要创建一个表单类。由于我们的表单严格基于我们模型的一部分数据，我们将子类化 ModelForm。在账户应用中创建一个名为 forms.py 的文件，并添加以下内容：167

第 6 章 ■ 创建用户账户

from django import forms

from ecomstore.accounts.models import UserProfile

class UserProfileForm(forms.ModelForm):

class Meta:

model = UserProfile

exclude = ('user',)

和之前一样，我们只是绑定了模型名称并排除了一个用户字段，这样编辑表单的用户就不能操作这个字段的值。现在，我们需要检索我们的用户配置文件数据的功能，并在它们在我们的小表单中输入后设置它。在账户应用中，创建一个名为 profile.py 的新文件，并输入以下两个函数定义：从 ecomstore.accounts.models 导入 UserProfile

从 ecomstore.accounts.forms 导入 UserProfileForm

def retrieve(request):

'''注意，在尝试调用它之前需要认证用户'''

try:

profile = request.user.get_profile()

except UserProfile.DoesNotExist:

profile = UserProfile(user=request.user)

profile.save()

return profile

def set(request):

profile = retrieve(request)

profile_form = UserProfileForm(request.POST, instance=profile)

profile_form.save()

这两个简洁的函数充当了用户配置文件的简单获取和设置方法（不是官方 Python 意义上的）。retrieve() 尝试获取当前认证用户的配置文件。如果用户的配置文件尚未创建并且找不到，我们捕获 DoesNotExist 异常，并借此机会为用户创建和保存配置文件实例。注意，在野外调用此函数之前，我们需要确保我们正在处理一个通过 user.is_authenticated() 方法认证的用户。

第二个方法，set()，检索当前用户的配置文件，将来自 POST 请求的数据绑定到用户的配置文件数据实例，并将其保存到数据库。这也应该只在用户登录时调用，因为没有认证的用户调用 retrieve() 方法将导致错误。

接下来，我们只需要创建一个视图函数来将这些功能组合在一起。将以下

视图添加到 accounts/views.py 模块：

from ecomstore.accounts.forms import UserProfileForm

from ecomstore.accounts import profile

@login_required

def order_info(request, template_name="registration/order_info.html"):

if request.method == 'POST':

postdata = request.POST.copy()

form = UserProfileForm(postdata)

if form.is_valid():

profile.set(request)

url = urlresolvers.reverse('my_account')

return HttpResponseRedirect(url)

else:

user_profile = profile.retrieve(request)

form = UserProfileForm(instance=user_profile)

page_title = 'Edit Order Information'

return render_to_response(template_name, locals(), context_instance=RequestContext(request))

现在，由于我们已经从本章的第一部分获得了 URL，我们现在需要做的就是创建相应的模板文件。在 templates/registration 目录中创建 order_info.html，并添加以下模板代码：

{% extends "catalog.html" %}

{% block content %}

<h1>Edit Order Information</h1>

{{ response }}

{% if error_message %}

<ul class="errorlist">

<li>{{ error_message }}</li>

</ul>

{% endif %}

<form action="." method="post">

<table>

{{ form.as_table }}

</table>

<table>

<tr>

<th colspan="2">

<input type="submit" value="Save Information" class="submit" />

</th>

</tr>

</table>

</form>

{% endblock %}

为了节省空间，并确保模板代码不会扩展到两页，我决定只将表单渲染为 HTML 表格。然而，在您可以从 Apress 网站下载的源代码中，我重新使用了上一章的 {% form_table_row %} 包含标签。

更新结账页面

现在，注册用户可以存储订单信息了，我们需要将这个新功能连接到结账流程中。首先需要做的是，如果客户已认证，将存储的订单信息绑定到结账表单中。这需要对 show_checkout() 视图函数进行小小的调整。

打开 views.py 模块，并在请求不是 POST 的情况下，在 else 块中添加以下内容：

error_message = 'Correct the errors below'

else:

**if request.user.is_authenticated():**

CHAPTER 6 ■ CREATING USER ACCOUNTS

**user_profile = profile.retrieve(request)**

**form = CheckoutForm(instance=user_profile)**

**else:**

**form = CheckoutForm()**

page_title = 'Checkout'

然后，我们需要更新 create_order() 函数，以便如果订单成功提交并且用户已登录，我们将自动将信息存储在用户配置文件中。这样，下次他们在我们的网站上下单时，我们已经有他们的过去订单信息存储了。

在 checkout.py 模块中，在 return 行之前添加以下内容到 create_order() 函数中：

cart.empty_cart(request)

**# save profile info for future orders**

**if request.user.is_authenticated():**

## **from ecomstore.accounts import profile**

**profile.set(request)**



