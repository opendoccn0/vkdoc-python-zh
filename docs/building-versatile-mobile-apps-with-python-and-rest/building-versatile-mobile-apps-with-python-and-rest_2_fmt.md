# 2. 让我们构建我们的后端 Web 应用

在本章中，我们将使用 Django 和 RESTful API 设计我们 Web 应用的后端。我们将构建 `pizzavspizza` Web 应用程序的后端部分。同时，我们将讨论 Django Web 应用的所有主要方面并实现 CRUD 操作。当你完成本章时，你将拥有一个可工作的 Django Web 应用程序。

## 设计你的 Django 应用

从上一章，你应该记得 Django 项目可以包含多个应用，这是整个项目的较小部分。其中一些是 Django 的默认内置应用，而其他的应用则可以由开发者创建和添加。与一个对象相关的所有 CRUD 操作都应该封装在一个单独的应用中。一般来说，你的代码是根据数据和目的来分离成应用的。

首先，让我们使用命令 `startapp` 创建一个新的内部 Django 应用。这个应用的目的将是收集、存储和操作比萨店的数据。我们将把这个应用命名为 `Stores`。在执行以下命令之前，请确保你的内部服务器没有运行，并且你位于 `manage.py` 文件所在的文件夹中。所有 Django 命令都是通过 `manage.py` 文件执行的，如下所示：

```
python manage.py startapp stores
```

运行 `startapp` 命令后，你应该在你的主项目目录中看到一个名为 `Stores` 的文件夹。`Stores` 文件夹是我们放置与我们的内部比萨店应用相关的所有代码的目录。在 `Stores` 应用内部，Django 已经创建了帮助我们实现 MVC 设计的必要文件。在我们仔细查看这些文件之前，我们需要将 `Stores` 应用添加到 `settings.py` 文件中的 `INSTALLED_APPS` 列表中。新手错误，开发者经常忘记将他们创建的应用添加到 `settings.py` 文件中的 `INSTALLED_APPS` 列表中（图 2-1）。如果你不小心跳过了这个步骤，Django 将无法看到该应用中的任何代码。这将是一个特别令人沮丧的经历，尤其是对于一个 Django 新手来说。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig1_HTML.jpg](img/492392_1_En_2_Fig1_HTML.jpg)

图 2-1：`Stores` 应用已添加到 `settings.py` 文件中的 `INSTALLED_APPS` 列表

如图 2-2 所示，我们的 `Stores` 应用文件夹包含六个文件和 `migrations` 文件夹。随着我们项目的进行，我会解释它们的作用。我们需要这些文件来保存我们的代码片段。然而，MVC 设计中有两个主要组件，我们希望立即开始。正如你可能猜到的，我正在谈论 `models.py` 和 `views.py`。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig2_HTML.jpg](img/492392_1_En_2_Fig2_HTML.jpg)

图 2-2：在 `Stores` 应用目录中默认创建的文件

`models.py` 是定义你的模型（包含相关数据的表）的文件。最佳实践是在一个应用中不要定义超过四到五个模型，在 `models.py` 文件中。记住，每个应用都应该处理整个项目的一个关键方面。例如，`Auth` 应用管理所有与用户、用户认证和权限相关的模型和方法。在我们的例子中，`Stores` 应用应该包含与每个比萨店相关的所有数据以及操作这些数据的方法。

`views.py` 处理 MVC 的控制器功能。这是你想要操作数据的地方。所有与从数据库检索和写入数据相关的操作都应该以函数或类的形式在这里完成。我们将实现创建、检索、写入和删除方法作为内置的通用类。作为一个黄金法则，没有内置的解决方案能比这更有效。随着我们的进展，我们将通过使用 Django REST 框架自定义基类来添加更多功能。通用视图涵盖了你需要开始你的 Web 应用的所有主要操作。

尽管 Django 已经为我们初始化了 `Store` 目录，并提供了必要的文件来保存我们的代码，但在我看来，还有一个主要的部分缺失。我指的是本地 URL 模式。为了将所有与我们的 `Stores` 应用相关的所有内容放在一个地方，我们需要有一个本地 URL 分发器。这种方法被认为是最佳实践，因为一个应用本身可以被视为一个独立的 Python 包，并且可能被用于多个 Django 项目。为了定义本地 URL 模式，我们需要在 `Stores` 目录中创建另一个名为 `urls.py` 的文件。我知道我们已经在主项目文件夹中有一个 `urls.py` 文件；然而，将本地 URL 单独保存是一个好主意。确保你位于 `Stores` 文件夹中，并使用 Linux 的 `touch` 命令（对于 Mac）或 Windows 的 `echo` 命令，或者通过你的文本编辑器创建 `urls.py` 文件。

```
touch urls.py
```

现在你的 `Store` 目录应该有一个 `urls.py` 文件，如图 2-3 所示。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig3_HTML.jpg](img/492392_1_En_2_Fig3_HTML.jpg)

图 2-3：添加了 `urls.py` 文件后的 `Stores` 应用目录

请务必注意，尽管有两个 `urls` 文件名称相同，但它们将包含不同的 URL 模式。通用或主文件存储在 `pizzaproject` 目录中，作为整个 Django 项目的 URL 分发器；另一个是放置在 `Stores` 应用的本地 URL 模式。稍后，我们将将它们连接起来。客户端请求首先会击中 `pizzaproject` 中的全局 `urls.py`，然后会被重定向到应用的 URL 文件。

## 定义模型

任何应用程序的基石都是一个模型。模型是一组数据的集合。在模型中，你将对象的全部属性定义为字段，类似于 SQL 表模式。不用说，在开始编码之前，你必须有一个清晰的模型蓝图。所有的小细节都必须提前考虑，以避免在道路上遇到障碍。

在定义模型之前，应该考虑所有技术细节，例如应该允许地名字段有多少个字符。例如，网络应用程序是否只接受美国地址格式，或者我们应该允许所有国际格式？如果只有美国客户，那么我们需要有一个包含所有 50 个州的列表。但如果有人在加拿大，也想在我们这里注册呢？我们应该有一个加拿大省和地区的列表，还是只留下这个字段为空，并允许用户在州字段中写任何内容？关于国际用户呢？当网络应用程序要求输入州才能注册，而你所在的国家没有州时，这会非常令人沮丧。我以前见过这种情况。这将是一个糟糕的用户体验的例子。

稍后可以更改模型；然而，在设计阶段考虑到所有这些小事情会更好，以避免以后用一句众所周知的话“这不是错误，这是一个特性”来解释你的失误。

Django 模型被设计为一个具有与数据库相关字段的类。你可以把它看作是一个表。这非常方便；无论连接什么数据库，你总是使用 Django 字段，不必担心 SQL 语法。

让我们先从伪代码开始，为存储比萨店名称、地址、联系详情和场所本身的照片的主要模型制定一个蓝图。

正如我之前提到的，每个模型都在 `models.py` 模块中定义为一个类，所有字段都是该类的属性。简而言之，每个比萨店都是一个具有许多特征的物体，例如它所在的城市。

在我们的商店应用程序中，我们需要创建一个名为 `Pizzeria` 的类，并添加以下字段：

*   比萨店名称：名称不应超过 200 个字符。字段不能为空。名称不一定是唯一的。
*   街道：最多 400 个字符，或可以为空。
*   城市：最多 200 个字符，不能为空。
*   州：目前，让我们只关注美国比萨店，并添加所有州的列表。
*   邮编：应为五位数字，我们可以将其留空，默认值为 0。
*   网站：应为 URL，或可以为空。
*   电话号码：格式应为十位数字，没有括号或破折号。
*   比萨店描述：应为纯文本，或可以为空。
*   比萨店图片或标志：附加 `png` 或 `jpg` 文件，存储在特殊文件夹 – `pizzariaImages` – 可以留空。我们将放置一个默认图片。
*   电子邮件：此字段可以为空，或最多 200 个字符。

我还通常添加一个 `active` 字段，作为一个布尔值，以便以后通过当前记录进行筛选。如果比萨店停业，我们将将其标记为不活跃。

在有一个稳固的计划后，我们可以将其转换为代码。作为我们的指南，我们可以使用 Django 模型字段参考.^(¹³) Django 文档提供了所有可能选项和字段类型的列表。每个字段都设计为一个类，其中你可以指定字符数、是否可以留空以及其他一些基于字段类型的东西。逐字段进行，我们可以在 `models.py` 文件中编写代码，如图 2-4 所示。

```
class Pizzeria(models.Model):
    pizzeria_name = models.CharField(max_length=200, blank=False)
    street = models.CharField(max_length=400, blank=True)
    city = models.CharField(max_length=400, blank=True)
    state = models.CharField(max_length=2, null=True, blank=True)
    zip_code = models.IntegerField(blank=True, default=0)
    website = models.URLField(max_length=420, blank=True)
    phone_number = models.CharField(validators=[RegexValidator(regex=r'^\1?\d{9,10}$')],max_length=10,blank=True)
    description = models.TextField(blank=True)
    logo_image = models.ImageField(upload_to='pizzariaImages', blank=True, default="pizzariaImages/pizzalogo.png")
    email = models.EmailField(max_length=245, blank=True)
    active = models.BooleanField(default=True)
```

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig4_HTML.jpg](img/492392_1_En_2_Fig4_HTML.jpg)

图 2-4：`models.py` 文件中的 `Pizzeria` 模型

对于电话号码，我使用了 `RegexValidator` 来验证电话号码的输入。将所有电话号码存储在相同的格式中是一个好主意。稍后，你可能想在应用程序中添加一个呼叫按钮；人们可以触摸按钮进行拨号，这将有助于将电话号码存储为十位数字，不带破折号或圆括号。

`RegexValidator` 是一个基于简单正则表达式的内置功能，它可以帮助你在将数据写入数据库之前进行验证。你所要做的就是从 `django.core.validators`^(¹⁴)导入它，并创建一个匹配的正则表达式。在我们的情况下，我们的验证器将确保我们得到确切的十位数字。

我们的 `logo_image` 字段使用 Django `ImageField` 类，默认情况下需要 `Pillow` 库。`Pillow` 是一个用于处理图像的 Python 库。

我们需要使用熟悉的 `pip` 命令将 `Pillow` 库添加到我们的项目中：

```
pip install Pillow
```

安装 `Pillow` 后，不要忘记将其添加到 `requirements.txt` 中，就像我们总是对新添加的包那样做。

```
pip freeze > requirements.txt
```

作为一个经验法则，每次你在 `models.py` 中设计一个新的模型或更改现有的模型时，你都必须执行两个命令：`makemigrations` 然后 `migrate`。

```
python manage.py makemigrations
```

如果一切顺利，并且你在 `models.py` 中没有拼写错误，你应该会看到一个类似于图 2-5 的 `Migrations` 消息。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig5_HTML.jpg](img/492392_1_En_2_Fig5_HTML.jpg)

图 2-5：运行 `makemigrations` 命令后的成功消息

`makemigrations` 命令为我们的表创建了一个数据库蓝图，并保留了我们应用程序中迁移的历史记录。不要弄错，我们的模型还没有在数据库中；`makemigrations` 是一个中间步骤。在 `migrations` 文件夹中，你会看到 `0001_initial.py` 文件，其中包含我们模型的蓝图。如果你稍后想查看所有迁移的历史记录，你可以在迁移目录中找到它们作为单独的文件存储。如果你仔细查看这个文件，你会看到 Django 自动添加了一个 `id` 字段。这是一个主键，一个唯一的标识符；稍后我们将使用它来获取我们模型中特定记录的所有信息（图 2-6)。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig6_HTML.jpg](img/492392_1_En_2_Fig6_HTML.jpg)

图 2-6：在新生成的 `0001_initial.py` 中的 `Pizzeria` 模型的初始迁移

在我们为模型创建了一个蓝图之后，我们需要实际在数据库 `db.sqlite3` 中创建一个表，使用一个熟悉的命令 `migrate`。

```
python manage.py migrate
```

运行 `migrate` 命令后，你应该会看到一个消息（图 2-7)，表明 Django 应用了我们的迁移。现在我们的数据库已经准备好了，我们可以向其中写入数据。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig7_HTML.jpg](img/492392_1_En_2_Fig7_HTML.jpg)

图 2-7：所有迁移都已成功应用，并在数据库中创建了模型

在第 1 章中，我们已经与 Django 管理界面进行了交互；现在我们可以在 `admin.py` 文件中注册我们的模型，以便访问数据库。在我们添加前端解决方案之前，这将非常有用。内置的 `Admin` 模板将帮助我们添加和更新数据库中的信息。

转到文件 `admin.py`，并在文件顶部导入我们的模型 `Pizzeria`。

```
from .models import Pizzeria
```

在我们导入语句中的 `models` 前的点表示 `app` 文件夹。请记住，如果我们想在其他地方导入我们的 `Pizzeria` 模型，例如在不同的应用或其原生 `Stores` 应用之外的任何文件中，我们需要提供完整的路径，如下所示：

```
from stores.models import Pizzeria
```

`admin.site.register` 命令将在 Admin 界面中为模型创建一个表单。现在使用 Admin 界面注册 `Pizzeria` 模型（图 2-8）。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig8_HTML.jpg](img/492392_1_En_2_Fig8_HTML.jpg)

图 2-8

在 `admin.py` 中注册 `Pizzeria` 模型

```
admin.site.register(Pizzeria)
```

在我们将 `Pizzeria` 模型注册到 `admin.py` 之后，我们可以使用常规的 `runserver` 命令启动我们的内部服务器。

```
python manage.py runserver
```

在浏览器中，导航到

```
http://127.0.0.1:8000/admin
```

如果管理员要求您输入凭据，请输入您的用户名和密码；如果没有，则将直接带您进入主 Admin 界面（图 2-9）。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig9_HTML.jpg](img/492392_1_En_2_Fig9_HTML.jpg)

图 2-9

包含 `Pizzeria` 模型的 Admin 界面

在我们的应用 `Stores` 下，我们将找到模型 `Pizzeria`。通过点击添加按钮，我们可以将几个披萨店写入数据库。我们稍后会用到它们。为了构建检索方法，我们需要从数据库中检索一些数据。

我已经在我的数据库中添加了三个披萨店；然而，我的 Admin 界面将它们显示为 `Pizzeria` 对象（图 2-10）。为了看到地点和城市的名称，我们需要将我们的 `Pizzeria` 模型的一些字段转换为字符串。在我们的 `Pizzeria` 模型下的 `models.py` 文件中，添加方法 `__str__()`。此方法使用 Python 字符串的 `format()` 方法将 `pizzeria_name` 和 `city` 字段转换为字符串（图 2-11）。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig11_HTML.jpg](img/492392_1_En_2_Fig11_HTML.jpg)

图 2-11

定义 `Pizzeria` 模型的新 `__str__()` 方法

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig10_HTML.jpg](img/492392_1_En_2_Fig10_HTML.jpg)

图 2-10

添加了三个新披萨店后的 Admin 界面

```
def __str__(self):
    return "{}, {}".format(self.pizzeria_name, self.city)
```

在您刷新浏览器中的 Admin 网页后，您应该看到每个披萨店和城市的名称（图 2-12）。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig12_HTML.jpg](img/492392_1_En_2_Fig12_HTML.jpg)

图 2-12

在 `Pizzeria` 模型中添加了 `__str__()` 方法后，`pizzeria_name` 和 `city` 属性已转换为字符串

## 编写 CRUD 视图

现在我们已经在我们的数据库中添加了一些记录，我们可以开始编写 CRUD 模式的视图。我们的检索功能将通过两个视图来展示：列表视图，显示数据库中的所有披萨店，和详情视图，获取对象的全部详情。在我们的案例中，这些将包括街道地址、联系信息、描述等。我们将从列表视图开始。

将视图添加到应用的过程每次都差不多。要创建一个新的视图，请遵循以下三个步骤。

第一步是在 `serializers.py` 中设计一个序列化器。第二步是在 `views.py` 中编写视图本身。第三步是在本地 `urls.py` 中的 URL 分派器中添加一个新的 URL 模式。

列表视图将检索我们的 `Pizzeria` 模型的所有记录，并以 JSON 格式渲染它们。为了将我们的对象序列化为 JSON，我们需要 Django REST 的帮助。Django REST 框架自带内置序列化器，可以将 Django 对象转换为 JSON。¹⁵ 序列化器易于使用，通常它们被定义为表单，可以选择使用模型的所有字段或添加自定义字段。我们将采用一个简单的选项 - `ModelSerializer`，它将类似于我们的 `Pizzeria` 模型。保持代码干净整洁始终是一个好习惯；因此，我们需要为我们的序列化器创建一个单独的文件。在我们的 `Stores` 目录中，使用 Linux 命令 `touch` 或通过您的文本编辑器创建名为 `serializers.py` 的文件。

```
touch serializers.py
```

在新建的 `serializers.py` 文件中，从 Django REST 导入类 `serializers`，并从 `models.py` 导入 `Pizzeria` 模型。

接下来，定义一个新的类 `PizzeriaListSerializer`（图 2-13）。我们的新序列化器将继承 `ModelSerializer`，并将 `Pizzeria` 模型中的 `pizzeria_name`、`city` 和邮编字段作为列表包含在内。我们将使用 `PizzeriaListSerializer` 在列表视图中渲染数据库中的所有披萨店。列表视图通常包含有限数量的详细信息，我认为最重要的是名称、城市和一些其他主要属性。它还包括 `id` 字段。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig13_HTML.png](img/492392_1_En_2_Fig13_HTML.png)

图 2-13

在 `serializers.py` 文件中的 `PizzeriaListSerializer`

在 `PizzeriaListSerializer` 中，我们定义了一个名为 `Meta` 的内部元数据类。`Meta` 类将所有信息从我们的模型传输到 Django REST。您可以将它视为一个函数或装饰器。在类 `Meta` 中，您可以定义与模型相关的任何其他特定细节，如排序和其他约束。

```
class PizzeriaListSerializer(serializers.ModelSerializer):
    class Meta:
        model = Pizzeria
        fields = [
            'id',
            'logo_image',
            'pizzeria_name',
            'city',
            'zip_code',
            'absolute_url'
        ]
```

下一步是在 `views.py` 中定义列表视图。在我们自定义视图之前，我们可以从通用视图开始，它们非常适合 CRUD 方法。从 Django REST 导入 `generics`。¹⁶

之后，导入 `Pizzeria` 模型并定义 `PizzeriaListAPIView`。最佳实践是将模型名称和继承的视图名称组合为一个类名。这种命名约定在您有多个模型和每个模型的一堆视图时非常有用。在我们的 `PizzeriaListAPIView` 中，我们需要至少定义一个查询集和序列化器类。如果需要，查询集可以包含过滤器或从模型中查找特定对象；它与 SQL 查询非常相似。在我们的列表视图中，我们将查询集保留为 `all()`，这意味着我们想要从 `Pizzeria` 模型获取所有对象。序列化器类需要一个与列表视图相关的序列化器；在我们的案例中，它将是 `PizzeriaListSerializer`。您可以在多个视图中使用相同的序列化器；然而，为每个视图定义特定的序列化器会更清晰。不要忘记从 `serializers.py` 中导入 `PizzeriaListSerializer`（图 2-14）。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig14_HTML.jpg](img/492392_1_En_2_Fig14_HTML.jpg)

图 2-14

在 `views.py` 文件中的 `PizzeriaListAPIView` 展示了 `Stores` 应用中 `Pizzeria` 模型的所有对象

## 如何为应用程序设计 URL

剩下的步骤是在我们的 URL 分发器中设置 URL 模式。我们 `Stores` 应用程序中的所有与视图关联的模式都将保存在 `Stores` 目录下的本地 `urls.py` 文件中。

在 `Stores` 目录中的 `urls.py` 文件中，添加以下代码：

```
from django.urls import path
```

`path` 函数包含一个 URL 模式并调用相应的视图。我们可以逐个导入每个视图，或者一次性导入所有视图。通常，我会导入整个 `Views` 模块，以免担心未来可能添加的视图。

```
from . import views
```

所有模式都将保存在 `urlpatterns` 列表中：

```
urlpatterns = [ path('', views.PizzeriaListAPIView.as_view(), name="pizzeria_list"), ]
```

空路径 `''` 表示如果没有其他输入，将调用 `PizzeriaListAPIView`，借助 `as_view()` 方法，如果用户输入的是域名或开发服务器的本地地址 `http://127.0.0.1:8000/`，则将调用该视图。换句话说，我们的主页上将显示披萨店的列表。我们还需要添加一个名为“name”的参数，它只是一个标签，我们可以在以后用它来引用我们的 URL（图 2-15)。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig15_HTML.jpg](img/492392_1_En_2_Fig15_HTML.jpg)

图 2-15

在 `Stores` 应用程序中的 `urls.py` 文件中添加 URL 架构

我们的本地 `urls.py` 必须连接到全局 URL 分发器，即 `pizzaproject` 目录中的 `urls.py`。为了连接它们，我们需要将 `include` 函数导入到 `Stores` 应用程序的 URL 中，到主 `urls.py` 文件。将 `include` 函数添加到 `django.urls` 中的 `path` 如此：

```
from django.urls import path, include
```

之后，将 `Stores` 应用程序的 `urls.py` 的根路径添加到 `urlpatterns` 列表中（图 2-16)：

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig16_HTML.jpg](img/492392_1_En_2_Fig16_HTML.jpg)

图 2-16

在 `pizzaproject` 目录的全局 `urls.py` 中包含 `Stores` 应用程序的 URL

```
path('', include('stores.urls')),
```

带有空模式的 `path` 将处理请求并将其重定向到 `Stores` 应用程序中的 `urls.py` 文件，遵循 `include` 函数中的参数‘stores.url’。这基本上就是我们的列表视图。每次我们在 `views.py` 文件中添加一个视图时，我们都需要遵循以下步骤：编写视图并在应用程序内的本地 `urls.py` 文件中添加 URL 模式。

我们只需要将全局 URL 分发器与本地/app `urls.py` 连接一次，为每个可能添加到 Django 项目的应用程序。

到这一点，我们可以将我们的代码用于测试，并使用 `runserver` 命令重新启动开发服务器。

```
python manage.py runserver
```

如果您收到错误消息，请仔细检查您的代码；大多数情况下，这是拼写错误或遗漏内容的问题。

Django REST 框架有自己的内置 HTML 模板。当我们在浏览器中打开 `http://127.0.0.1:8000/` 时，我们可以看到我们数据库中迄今为止的所有披萨店列表（图 2-17)。内置的 HTML 模板是一个非常实用的功能；我们可以在创建自己的前端解决方案之前测试我们的代码。所有来自数据库的信息都是以 JSON 格式传入的。我们刚刚创建的列表视图可以用作 API 端点。在 GET 请求下，我们的服务器可以将这些数据发送到我们的移动应用程序。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig17_HTML.jpg](img/492392_1_En_2_Fig17_HTML.jpg)

图 2-17

`Pizzeria` API 列表视图以 JSON 格式渲染 `Pizzeria` 模型的所有数据

## 详细视图

详细视图或检索视图与列表视图类似；唯一的区别是我们需要将一个唯一的标识符传递到 URL 中，以查询我们的数据库并获取包含所有详细信息的对象。在我们的例子中，我们会使用 `id` 字段；然而，如果您构建一个博客或社交媒体平台，可以使用 `slug`。对于内部公司应用程序，人们可能会使用员工 id 来查询公司数据库。

与之前的例子类似，我们从 Detail 视图的序列化器开始。我们可以将其称为 `PizzeriaDetailSerializer`。与我们的 List 序列化器相比，`PizzeriaDetailSerializer` 将包含 `Pizzeria` 模型中的所有字段（图 2-18)。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig18_HTML.png](img/492392_1_En_2_Fig18_HTML.png)

图 2-18

在 `Stores` 应用程序中的 `serializers.py` 文件中设计 `PizzeriaDetailSerializer`

不要忘记将您的 `PizzeriaDetailSerializer` 导入到 `views.py` 中。对于详细视图，我们会使用来自通用集合的 `RetrieveAPIView` 类。

我们的 `PizzeriaRetrieveAPIView` 类名将包含我们继承的类的名称和模型的名称（图 2-19)。对于唯一标识符，我们需要添加一个 `lookup_field` 属性来指定用于查询模型的字段。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig19_HTML.png](img/492392_1_En_2_Fig19_HTML.png)

图 2-19

在 `Stores` 应用程序中的 `views.py` 文件中的 `PizzeriaRetrieveAPIView`

我们会使用 `id` 字段来查询数据库，并将它分配为 “id” 到 `lookup_field`。如果您在 `models.py` 中尝试查找 `id` 字段，您将看不到它。任何模型都会默认创建一个主键或 `id` 字段，您不需要手动添加它。如果您仔细查看 `migrations` 文件夹中的第一个迁移，您会看到 `id` 字段是我们模型模式中的第一个。

查询集和模型属性将与之前的列表视图相同。

作为设置详细视图的最后一步，我们需要在 `Stores` 应用程序的 `urls.py` 文件中的 `urlpatterns` 架构列表中添加一个路径（图 2-20)。

```
path('/', views.PizzeriaRetrieveAPIView.as_view(), name="pizzeria_detail"),
```

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig20_HTML.jpg](img/492392_1_En_2_Fig20_HTML.jpg)

图 2-20

在 `Stores` 应用程序中的 `urls.py` 文件中的 `PizzeriaRetrieveAPIView` 的 URL 模式

‘`<int:id>/`’ 是一个整数模式，也是我们需要在域名或 IP 地址后传递的字段名称，以获取特定对象的详细信息。我们需要添加我们想要调用的视图，`PizzeriaRetrieveAPIView`，并为这个视图想出一个标签名称。通常，名称将反映视图的目的，对我来说，“pizzeria_detail”听起来就很好。对于您的未来项目，您可以在 Django 文档的 URL 分发器部分找到更多 URL 模式示例^(¹⁷)。

确保您的开发服务器正在运行，并在浏览器中测试此视图。由于我数据库中只有三个披萨店，我会打开 `http://127.0.0.1:8000/3/`，ID 为 3，这是我的数据库中的第三条记录（图 2-21)。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig21_HTML.jpg](img/492392_1_En_2_Fig21_HTML.jpg)

图 2-21.

## 创建视图

所有其他视图的逻辑都将是相同的，设计一个视图并添加相应的 URL 模式。也不要忘记序列化器。

正如我们之前讨论的，序列化器可以在不同的视图中重复使用。

我想我们想要添加到数据库中的每家新比萨店都会有相同的属性。我们已有的 `PizzeriaDetailSerializer`，对于创建视图来说是一个完美的选择。我们需要所有 `Pizzeria` 模型字段来创建一个新的个人资料。

检索视图和创建视图之间的主要区别将是不同的 HTTP 方法。之前，我们从服务器获取数据。我们的列表和详情视图使用了 `GET` 方法。现在，我们将发布数据，方法将是 `POST`。这就是我们谈论 RESTful 架构时所说的意思。每个端点都与一个特定的方法或操作相关联。无需进一步说明，使用通用的视图 `CreateAPIView`，在 `views.py` 中创建一个新的类，命名为 `PizzeriaCreateAPIView`。我们仍然会使用相同的模型 `Pizzeria` 和 `PizzeriaDetailSerializer`，如图 2-22 所示。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig22_HTML.jpg](img/492392_1_En_2_Fig22_HTML.jpg)

图 2-22

在 Stores 应用 `views.py` 文件中的 `PizzeriaCreateAPIView`

因此，我们将在 Stores 应用的 `urls.py` 文件中添加一个相关的 URL 模式到 URL 分发器中（图 2-23）。考虑到我们将向数据库添加新记录，我们不需要 `id` 字段。Django 默认为我们写入数据库的每个对象创建一个新的 `id`。一个用于调用创建视图的唯一 URL 模式将包含单词“create”。再次强调，“create”不是一个魔法词，你可以为 URL 模式选择任何其他内容。在我看来，“create”足以完成任务。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig23_HTML.jpg](img/492392_1_En_2_Fig23_HTML.jpg)

图 2-23

在 Stores 应用 `urls.py` 文件中的 `PizzeriaCreateAPIView` 的 URL 模式

像往常一样，使用 `runserver` 命令运行你的代码以启动开发服务器。

使用新构建的创建视图，通过`http://127.0.0.1:8000/create/` URL 调用（图 2-24）。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig24_HTML.jpg](img/492392_1_En_2_Fig24_HTML.jpg)

图 2-24

使用 URL 模式`http://127.0.0.1:8000/create/`启动 `PizzeriaCreateAPIView`

```
python manage.py runserver
```

我们的创建视图正在运行，我们可以向数据库添加一个新的比萨店。请注意标题中的警告消息“方法‘GET’不允许。”和表单下的“POST”按钮。这意味着由于我们从继承的通用 `CreateAPIView` 的性质，`PizzeriaCreateAPIView` 只接受 `POST` 操作。

为了测试我们的视图，填写此表单并上传你比萨店的图片。完成后，你应该会看到你的记录已成功创建（图 2-25），然后你可以通过调用你的列表视图（如图所示）在列表中看到它。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig25_HTML.jpg](img/492392_1_En_2_Fig25_HTML.jpg)

图 2-25

成功创建了一个新的比萨店

## 更新视图

此时，你可能已经查看了 Django REST 框架文档或猜测必须有一个通用的 `UpdateAPIView`，而且你是对的，确实有一个。然而，在我看来，`UpdateAPIView` 并不十分用户友好。如果我们考虑在数据库中更新记录的过程，有两个操作：首先，你需要通过 `id` 检索一个对象，然后更新信息。通用 `UpdateAPIView` 执行第二个操作；它提供了一个表单来更新对象。看到你正在更新的信息会很有帮助，而不仅仅是空字段。这就是为什么我们会选择 `RetrieveUpdateAPIView`。主要区别体现在名称本身。`RetrieveUpdateAPIView` 首先检索对象；你可以检查所有详细信息，然后更新它们。我们即将编写的代码与我们的详情视图非常相似。

在 `views.py` 文件中，定义一个新的类，命名为 `PizzeriaRetrieveUpdateAPIView`（图 2-26）。在我们进行任何更改之前，我们需要定义一个 `lookup_field` 来在数据库中查找单个对象。`PizzeriaRetrieveUpdateAPIView` 的其他属性与之前相同，我们还可以再次使用 `Pizzeria` 模型和 `PizzeriaDetailSerializer`。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig26_HTML.jpg](img/492392_1_En_2_Fig26_HTML.jpg)

图 2-26

在 Stores 应用 `views.py` 文件中的 `PizzeriaRetrieveUpdateAPIView`

通常，我们必须构建一个新的 URL 模式，该模式可以通过 `id` 检索对象。在我们的 Stores `urls.py` 文件中（图 2-27），我们已经有了一个带有 `id` 的 URL；为了区分比萨店详情 URL 和调用 `PizzeriaRetrieveUpdateAPIView` 的 URL，我们需要添加一个子 URL 前缀，如下所示：

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig27_HTML.jpg](img/492392_1_En_2_Fig27_HTML.jpg)

图 2-27

在 Stores 应用 `urls.py` 文件中的 `PizzeriaRetrieveUpdateAPIView` 的 URL 模式

```
path('update/<int:pk>/', views.PizzeriaRetrieveUpdateAPIView.as_view(), name="pizzeria_update"),
```

之后，我们可以切换到开发服务器模式，并尝试使用以下 URL 在浏览器中更新我们的一个对象：`http://127.0.0.1:8000/update/3/`（图 2-28）。只需确保你使用的是现有的对象 `id`；否则，你会得到一个错误。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig28_HTML.jpg](img/492392_1_En_2_Fig28_HTML.jpg)

图 2-28

更新 `id` 为 3 的比萨店

在我们的标题中，我们看到所有允许与 `PizzeriaRetrieveUpdateAPIView` 一起使用的 HTTP 方法，`GET`、`PUT` 和 `PATCH`。内置的 Django REST HTML 模板使用 `PUT` 方法，如图所示，页面底部的蓝色按钮。`PUT` 方法通常指一个现有的对象，与 `POST` 方法相比，`POST` 会将任何数据发送到服务器。

你可以尝试更改一些内容。如果你的请求成功，你将立即在本页顶部看到更新的信息以 JSON 格式显示。

## 删除视图

最后但绝对不是最不重要的是删除视图。在 Django REST 中，这个功能是通过通用 `DestroyAPIView` 实现的。人们使用 `delete` 和 `destroy` 可以互换，要说出哪种约定更可取将是一个难题。由于 HTTP 方法 `delete` 的名字，我会投票支持“delete”这个术语。`DestroyAPIView` 允许你只发送 `DELETE` 请求。

在我们的 `views.py` 中，让我们创建一个 `PizzeriaDestroyAPIView` 类，它将继承自通用 `DestroyAPIView`。我们不需要将序列化器作为这个类的属性，只需要一个 `lookup_field` 和查询集（图 2-29)。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig29_HTML.jpg](img/492392_1_En_2_Fig29_HTML.jpg)

图 2-29

`PizzeriaDestroyAPIView` 在 Stores 应用 `views.py` 文件中的位置

我们的 URL 模式将包括关键字“delete”和我们要删除的对象的 `id`（图 2-30)。

![../images/492392_1_En_2_Chapter/492392_1_En_2_Fig30_HTML.jpg](img/492392_1_En_2_Fig30_HTML.jpg)

图 2-30

Stores 应用 `urls.py` 文件中 `PizzeriaDestroyAPIView` 的 URL 模式

```
path('delete/<int:pk>/', views.PizzeriaDestroyAPIView.as_view(), name="pizzeria_delete")
```

当你在这个 URL 中运行浏览器（`http://127.0.0.1:8000/delete/3`），你应该会看到一个消息，表示 `GET` 方法不被允许，因为 `PizzeriaDestroyAPIView` 只接受 `DELETE` 方法。从内置的 HTML 页面发送这种类型请求的唯一方法是在右下角点击红色按钮“删除”。随后，你应该会收到一个警告消息，提示你即将从数据库中删除一个对象。这是 Django 的一个标准功能，所以你不会意外地删除重要的东西。如果你不再需要 `id` 为 3 的对象，你可以继续操作，`PizzeriaDestroyAPIView` 将从这个数据库中删除这个对象。删除对象后，如果你刷新`http://127.0.0.1:8000/`页面，你将看不到它出现在列表中。

在本章中，我们构建了一个简单的 Django 后端应用。这个 Web 应用执行所有 CRUD 操作，并为本书的下一章提供了我们将使用的 API 端点。Django REST 框架帮助我们实现了 RESTful 架构。

尽管我们有一个完全功能的应用，但我们还没有完成。随着我们阅读本书，我们将向我们的核心应用添加不同的功能，例如身份验证。

脚注 1 2 3 4 5