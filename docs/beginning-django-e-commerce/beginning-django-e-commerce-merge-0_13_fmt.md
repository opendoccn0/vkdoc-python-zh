
# 第 14 章 Django 测试

为了便于生产高质量的代码（并保持开发者的理智），Django 配备了一个自动测试套件。编写完美的代码几乎是不可能的。虽然可以做到，但计算机键盘上为什么会有“退格”键：人们会犯错误。虽然可能有一些开发者喜欢认为自己具有超人般的能力，比如永远不会编写有错误的代码，但简单的事实是，我们都会在不经意间犯错误。

在本章中，我们将探讨 Django 测试套件以及如何使用它来确保您为网站编写的代码按预期运行。我们将编写两种类型的测试：单元测试和功能测试。对于大型网站，可能还会进行其他几种类型的测试，例如浏览器测试、回归测试、可用性测试、集成测试、验收测试、性能测试和压力测试。然而，为了简化本入门章节，我们只将坚持使用单元测试和功能测试。对于中小型网站，这两种类型的测试很可能捕捉到代码中可能引入的大多数错误。

Django 还提供了一种您可以编写的测试类型：文档测试。文档测试是一些类似于您可能在 Python 命令行中看到的交互式代码片段。您将这些测试放在模型上的文档字符串中，当测试运行器执行时，它将尝试执行文档字符串中的代码片段，并检查执行这些行时得到的结果是否与您在文档字符串中写下的结果相同。

在某些情况下，文档测试非常有用，但我不打算在本章中介绍它们。这主要是因为我从未遇到过我想做但无法使用 Django 测试框架而不是文档测试来做的测试类型。此外，冒着引发 Python 火花的危险，我认为文档测试是您应用程序文档字符串中的杂乱，而文档字符串的真正目的是作为描述代码应该做什么的注释。总的来说，我觉得深入专注于常规的 Django 测试框架而不是尝试包括文档测试基础知识会带来更高的投资回报。

虽然为 Django 网络应用程序编写测试并不特别困难，但学习如何管理测试的状态可能是一项困难的任务。我们将编写功能测试以确保界面按预期运行，编写单元测试以确保模型的运行方式按预期，最后，我们将编写一些基本的安全测试以确保第 12 章中采取的措施到位并且按预期工作。

为什么我们要进行测试

即使您是一位能够每天生产数百行无错误代码的超级开发者，您的网络应用程序的相互关联部分仍然存在问题。也就是说，一个应用程序中的依赖项依赖于在另一个应用程序中运行的代码。当然，您可以竭尽全力设计代码，以便所有单独的部分都是松散耦合的，但这并不能完全消除问题。测试使大型应用程序的维护变得更加容易。

当您编辑一个应用程序时，您可能会破坏网站上其他地方的代码，而且由于在您的大脑中管理所有这些依赖项并不切实际，您需要测试您的代码。

在理论上，这可能不是一个很大的问题，但随着您的应用程序复杂性的增加，测试的需求也会增加。想象一下，客户可以从产品页面、产品缩略图和愿望清单页面添加产品到购物车。您对如何将产品添加到购物车的方式进行了小的更改，并更新了产品页面和产品缩略图模板...但您忘记了愿望清单页面。一个月后（在这个故事中，没有多少人使用您的愿望清单页面），一位客户抱怨他们无法从愿望清单中添加产品到购物车，这让您不得不找出问题所在。

这里有一个问题。我不知道您是否如此，但我很难记住我一个小时前编写的代码的细节。我可以很容易地回忆起我所做的逻辑和记忆，但我仍然需要挖掘。一个月后，我无法从自己的脑海中恢复我所做的逻辑。在这种情况下，我必须像对待别人的代码一样对待我所编写的代码。我只需要阅读它并剖析它在做什么，这通常比在您的大脑中仍然清晰的情况下修复代码要困难得多。

教训是，如果及早发现新错误，它们就更容易处理，而不是晚些时候。理想情况下，每次您进行更改时，都应该运行所有自动化测试，在将代码检查到版本控制存储库之前，以确保您的更改没有破坏任何现有功能。许多编码方法，如敏捷开发实践，都将编写测试纳入程序。我真的不认为您的组织使用哪种编码方法；编写测试对于生产高质量代码非常有帮助，无论您的其他流程如何。

将自动化测试添加到您的代码可能是您已经进行的测试过程中的一步，每次您编写新网页的代码时，您首先做的事情就是在浏览器中打开页面，以确保一切格式正确，并按预期显示。编写 Python 代码来测试您应用程序的状态是这种手动测试的强化版。它更快、更彻底，也更简单。而且，当您费心使一个过程变得简单时，您更有可能去做它。

然而，我不想在本章中花费大量时间试图说服您为什么要编写测试。如果到这一点为止还没有激起您的兴趣，那么我可能无法做到。

理想情况下，我们本应从一开始就为我们的代码编写测试，将它们与应用程序中的每个部分一起添加，以确保我们对每个部分都有测试覆盖率。我选择不这样做，仅仅是因为如果我在每个章节中都包含测试，那么本书的流程可能会受到影响。然而，在现实世界的应用程序（也许是一本更完美的书）中，我会一直在我编写模型、视图和模板的过程中编写测试。

无论如何，现在开始总是比什么都不做要好。

如何测试代码

测试驱动开发方法的一个原则是，开发者应该首先编写测试代码，然后运行它，预期它会失败（因为实际的代码还不存在），然后编写实际的代码，最后再次运行测试，预期它会成功。我从未真正能够理解以这种方式编码...尽管在敏捷开发世界中，先编写测试是有意义的，尤其是如果您在没有书面规范的情况下编码。

在编写代码之前编写测试迫使您设计您将要编写的代码。尽管如此，我仍然认为先编写测试并不能完全取代前期编写规范的需要...但各花入各眼。

就我个人而言，我在有规范之后才开始编码，并在编写代码之后编写测试，但这并不意味着它总是 100%正确的方法。使用您认为有助于有效测试代码的技术。

编写测试主要是关于评估预期。当你编写的代码运行时，你期望会发生什么？在最基本的情况下，以下是你可以如何编写测试的方法：

1. 确定在采取任何行动之前事物的状态，列出特征，并对其进行测试。
2. 编写代码来执行所涉及的操作。
3. 确定第 2 步中的操作应该改变哪些特征，并测试它们是否已改变。

这个三步过程有点晦涩难懂。让我们考虑一个非常简单的案例来测试一个客户来到我们的网站并登录的情况。我们首先期望用户将不会被认证，因此我们检查他们的会话并确保它不包含任何认证数据。然后，我们模拟客户登录网站的事件。最后，我们检查客户的会话现在是否包含有效的认证数据。

虽然测试可能比这更复杂，你会在每个操作的“之前”和“之后”阶段测试多个事物，但基本策略保持不变：确定你的应用程序正在以你期望的方式响应输入。

创建测试数据库

Django 测试运行器不应该在您的开发或生产数据库上运行测试。通常，您会想运行测试，这些测试在数据库中执行创建、操作或删除大量数据，而且您不希望在测试套件运行后保留所有这些更改。因此，Django 创建了一个单独的数据库来运行您项目的测试。这个数据库与您的开发数据库具有相同的名称，前面加上 test_。

当 Django 测试运行器尝试访问测试数据库时，它将使用为您的生产数据库存储的相同凭据。目前，我们 settings.py 文件中的 MySQL 用户没有权限创建名为 test_ecomstore 的新数据库，更不用说创建表和开始对数据进行操作了。为了使这可行，我们首先需要确保我们的项目使用的 MySQL 登录具有创建和操作测试数据库的权限。在 MySQL 内部，运行以下两个命令：

```sql
mysql> CREATE DATABASE test_ecomstore;
mysql> GRANT ALL ON test_ecomstore.* TO 'ecomstore'@'localhost';
```

现在测试数据库已创建，并且当运行测试时，我们的项目将允许访问它。

Python & Django 测试方法

为了帮助测试，Python 和 Django 提供了默认的测试方法，允许你在测试运行时检查应用程序的条件。这些方法允许你在任何给定点断言某些事情是真实的，或者如果测试的条件未满足，则使测试失败。

在基本的 Python `unittest.TestCase` 实例上可用的某些更常见和有用的测试方法列在表 14-1 中。

| **方法名称** | **描述** |
| --- | --- |
| `assertEqual(actual, expected)` | 断言两个值相等。 |
| `assertFalse(expression)` | 断言表达式为假。 |
| `assertNotEqual(actual, expected)` | 断言两个值不相等。 |
| `assertRaises(ExceptionClass, method)` | 断言调用方法时引发指定的异常。 |
| `assertTrue(expression)` | 断言表达式为真。 |
| `failIf(expression)` | 如果表达式为真，则失败。 |
| `failIfEqual(actual, expected)` | 如果两个值相等，则失败。 |
| `failUnless(expression)` | 如果表达式为假，则失败。 |
| `failUnlessEqual(actual, expected)` | 如果两个值不相等，则失败。 |

其中一些在功能上是等效的。例如，使用 `failUnless()` 和 `assertTrue()` 都是测试你传递的参数是否评估为 True。任何评估为 False 的 Python 值都会导致测试失败。当有多个选项可供选择时，请使用最适合给定情况的一个。作为一个简单的指南，尽量避免双重否定。例如，而不是这样：

```python
self.failUnless(not logged_in)
```

只需反转过程的逻辑。如果你真的期望 `logged_in` 变量的值为 False：

```python
self.assertFalse(logged_in)
```

这将大大提高你的测试代码的可读性。所有这些方法在必需的参数之后都接受一个可选的字符串参数，这是一个在表达式失败时将显示的消息。例如：

```python
self.assertFalse(logged_in, '用户已登录！')
```

还有增强的 Django `TestCase` 类上的可用测试方法，它继承自 Python `unittest.TestCase` 类。这些额外的方法旨在帮助你使用 Python `unittest` 基础类来编写测试，这些测试检查特定于 Web 环境的条件，例如页面之间的流程、给定无效输入的表单错误以及用于渲染视图响应的模板：

| **方法名称** | **描述** |
| --- | --- |
| `assertRedirects(response, url)` | 断言响应重定向到指定的 URL。 |
| `assertFormError(response, form, field, [error1, error2…])` | 断言表单响应包含指定的错误。 |
| `assertTemplateUsed(response, template_name)` | 断言响应使用了指定的模板。 |
| `assertTemplateNotUsed(response, template_name)` | 断言响应没有使用指定的模板。 |
| `assertContains(response, value)` | 断言响应包含指定的值。 |
| `assertNotContains(response, value)` | 断言响应不包含指定的值。 |

好消息是，如果你是一名 Python 开发者，并且一直使用 `unittest` 基类来编写单元测试，那么开始使用 Django `TestCase` 子类进行 Web 测试对你来说将是一个非常容易的过渡。如果此时 Django `TestCase` 方法对你来说仍然不太理解，请继续阅读。我们将在这个章节中用到的所有方法都会进行介绍。

测试类的结构

因此，当你创建测试类时，你应该把它们放在哪里呢？如果你至少使用 Django 1.1，最简单的事情就是将它们放在 Django 在你的项目中的每个应用内部创建的 `tests.py` 文件中。如果你使用的是 Django 的早期版本，你可以轻松地为你的应用手动创建 `tests.py` 文件。当你运行测试运行器时，它将在你的 `INSTALLED_APPS` 目录中的每个目录中查找，并加载它找到的 `tests.py` 文件中的任何测试类。

在这些文件中，你定义继承自 Django `TestCase` 类的测试类，并在每个测试类中创建方法。当你运行测试运行器时，每个类都会被实例化，并且类中的每个测试方法都会运行。以下是你定义的示例测试类的可能外观：

```python
class MyTestClass(TestCase):
    def test_something(self):
        pass

    def test_something_else(self):
        pass
```

测试方法以 `test_` 开头。测试类可以包含其他不以 `test_` 开头的辅助方法，这些方法可以被测试方法调用，但测试运行器不会直接调用它们。在测试方法的上下文中，`pass` 占位符关键字对于空 Python 块具有逻辑上更字面的意义。

当你编写测试时，如果给它们起一个描述性的名字，可以精确地描述它们测试的应用程序的部分以及你期望的响应的性质，这将非常有帮助。这样，当你运行测试时，如果其中一个测试方法失败，你只需阅读失败的测试方法名称，就能了解遇到的问题的上下文。

测试产品目录

让我们先为我们的应用程序编写一些小的示例测试，看看测试方法和 Django 测试类是如何设计的。我们将要编写的这些测试在严格意义上并不是真正的单元测试。它们更像是功能测试，因为我们正在测试当用户浏览产品目录时，我们的应用程序是否按预期工作。我们将在稍后编写一些基本模型单元测试。

在本节中，在为新的客户访问主页编写了一些基本的测试之后，我们将看看如何运行 Django 测试。我们还将看看如何在测试类上覆盖 `setUp()` 和 `tearDown()` 方法，通过提供一种简单的方法来定义在每次方法前后运行的代码，从而减少测试中的重复。

编写功能测试

首先，让我们考虑最简单的情况：一个新用户来到网站，未登录，并加载目录主页。在这种情况下，我们可以期待发生什么？嗯，我们期望主页可以无错误地加载，因此我们可以检查响应的状态码，并确保它是表示成功的 200。打开你的目录应用的 `tests.py` 文件。如果其中已经有 Django 创建应用时添加的任何占位符代码，你可以将其全部删除，并用以下内容替换：

```python
from django.test import TestCase, Client
from django.core import urlresolvers
import httplib

class NewUserTestCase(TestCase):
    def test_view_homepage(self):
        client = Client()
        home_url = urlresolvers.reverse('catalog_home')
        response = client.get(home_url)
        # 检查我们确实得到了一个响应
        self.failUnless(response)
        # 检查响应的状态码是否表示成功
        self.assertEqual(response.status_code, httplib.OK)
```

在这个新的测试类中，我们创建了一个 Django 客户端测试类 `Client` 的新实例，`Client` 被设计用来帮助模拟用户的行为。我们使用测试客户端实例的 `get()` 方法来请求我们的主页。你可以在测试客户端实例上调用两种方法来在测试方法中向你的网站页面发出请求：`get()` 和 `post()`。每个方法都使用相应的 HTTP 动词发出请求，并且两者都接受你网站上页面的 URL 路径。

我们主要将使用 `get()` 来模拟目录浏览，但稍后我们将使用 `post()` 来测试表单提交。

我们检查是否返回了响应，并且状态码表示成功。注意，我们在导航到主页之前使用 `urlresolvers` 模块来获取主页的 URL 路径。这非常有用，就像在我们的实际 Web 应用程序中一样，使我们的代码更不容易因为简单的拼写错误而出现 404 页面未找到错误。此外，如果我们选择更新我们的 URL 条目为不同的内容，测试也不会因此而中断。

也请注意，我们不是将 200 的值硬编码来检查状态码，而是回退到 `httplib` 模块来为我们提供数值 HTTP 状态码，通过它们的枚举名称来查找。表 14-3 显示了你在测试应用程序时最频繁使用的状态码名称。

| **状态** | **描述** |
| --- | --- |
| 200 | 成功 |
| 404 | 未找到 |
| 500 | 内部服务器错误 |

在这个例子中，我们使用了 `httplib.OK` 来表示 200 状态码，而不是直接使用数字 200。这样做可以提高代码的可读性，并使代码更容易维护。

```sql
mysql> CREATE DATABASE test_ecomstore;
mysql> GRANT ALL ON test_ecomstore.* TO 'ecomstore'@'localhost';
```

现在测试数据库已创建，并且当运行测试时，我们的项目将允许访问它。

Python & Django 测试方法

为了帮助测试，Python 和 Django 提供了默认的测试方法，允许你在测试运行时检查应用程序的条件。这些方法允许你在任何给定点断言某些事情是真实的，或者如果测试的条件未满足，则使测试失败。

在基本的 Python `unittest.TestCase` 实例上可用的某些更常见和有用的测试方法列在表 14-1 中。

| **方法名称** | **描述** |
| --- | --- |
| `assertEqual(actual, expected)` | 断言两个值相等。 |
| `assertFalse(expression)` | 断言表达式为假。 |
| `assertNotEqual(actual, expected)` | 断言两个值不相等。 |
| `assertRaises(ExceptionClass, method)` | 断言调用方法时引发指定的异常。 |
| `assertTrue(expression)` | 断言表达式为真。 |
| `failIf(expression)` | 如果表达式为真，则失败。 |
| `failIfEqual(actual, expected)` | 如果两个值相等，则失败。 |
| `failUnless(expression)` | 如果表达式为假，则失败。 |
| `failUnlessEqual(actual, expected)` | 如果两个值不相等，则失败。 |

其中一些在功能上是等效的。例如，使用 `failUnless()` 和 `assertTrue()` 都是测试你传递的参数是否评估为 True。任何评估为 False 的 Python 值都会导致测试失败。当有多个选项可供选择时，请使用最适合给定情况的一个。作为一个简单的指南，尽量避免双重否定。例如，而不是这样：

```python
self.failUnless(not logged_in)
```

只需反转过程的逻辑。如果你真的期望 `logged_in` 变量的值为 False：

```python
self.assertFalse(logged_in)
```

这将大大提高你的测试代码的可读性。所有这些方法在必需的参数之后都接受一个可选的字符串参数，这是一个在表达式失败时将显示的消息。例如：

```python
self.assertFalse(logged_in, '用户已登录！')
```

还有增强的 Django `TestCase` 类上的可用测试方法，它继承自 Python `unittest.TestCase` 类。这些额外的方法旨在帮助你使用 Python `unittest` 基础类来编写测试，这些测试检查特定于 Web 环境的条件，例如页面之间的流程、给定无效输入的表单错误以及用于渲染视图响应的模板：

| **方法名称** | **描述** |
| --- | --- |
| `assertRedirects(response, url)` | 断言响应重定向到指定的 URL。 |
| `assertFormError(response, form, field, [error1, error2…])` | 断言表单响应包含指定的错误。 |
| `assertTemplateUsed(response, template_name)` | 断言响应使用了指定的模板。 |
| `assertTemplateNotUsed(response, template_name)` | 断言响应没有使用指定的模板。 |
| `assertContains(response, value)` | 断言响应包含指定的值。


## HTTP 状态码

`httplib.OK` 200

`httplib.MOVED_PERMANENTLY` 301

`httplib.FOUND` 302

`httplib.FORBIDDEN` 403

`httplib.NOT_FOUND` 404

为了运行这些测试并确保用户实际上可以加载我们的主页，现在让我们对测试运行器进行测试。要为项目中的单个应用运行测试，您可以使用以下语法：

`manage.py test [应用名称]`。在您的 shell 中运行以下命令：

```
$ python manage.py test catalog
```

您应该会看到大量代码输出，这些代码正在创建测试数据库的所有表和索引，然后是一些关于测试成功的输出。如果您的代码语法中存在任何错误，测试运行器将无法启动。您不能测试在正常情况下无法运行的项目。

**注意** 当您第一次运行测试时，您可能会收到一个错误，关于测试数据库已经存在，并提示您是否应该尝试创建它。这是因为我们在本章前面手动创建了数据库 `test_ecomstore`。记住，测试数据库在每个运行开始时创建，然后在结束时删除。如果您在测试运行器有机会到达最后一步之前中断它（例如，通过使用 Ctrl-C），那么它下次启动时会感到困惑，因为它没有预料到数据库已经存在。作为一种礼貌，它在覆盖现有数据库之前会提示您。在大多数情况下，包括这个情况，您只需键入“是”即可。

您可以通过在 shell 中省略此调用中的应用名称来为整个项目运行测试。如果您运行此命令，那么这可能需要一些时间，因为除了您自己的测试之外，还会运行与 Django 打包的所有测试：

```
$ python manage.py test
```

在我们进一步讨论之前，我应该指出一个非常重要的测试方法，即 Python 和 Django 测试用例提供的 `setUp()` 方法。当您运行测试时，Django 测试运行器将在运行任何测试方法之前调用每个测试类实例的 `setUp()` 方法。这在您想要创建将在多个测试方法中使用的变量时非常有用。

以我们的测试 `Client` 类为例：随着我们开始添加测试方法，我们会发现自己需要在每个方法中创建这个类的实例。为了避免这种重复，我们可以在类的 `setUp()` 方法中一次性实例化 `Client` 类，将实例作为 *变量* 分配给测试类，并在我们的测试方法中使用这个客户端实例。所以，为了重构我们刚刚所做的：

```python
class NewUserTestCase(TestCase):
    def setUp(self):
        self.client = Client()
```

`setUp()` 方法可以包含断言和测试失败的代码。为了说明这一点，让我们添加一些代码来测试确保用户未认证。我们可以通过查看他们的会话数据来检查这一点。认证用户将在他们的会话字典中有一个名为 `*auth*user_id` 的条目，而匿名用户则还没有。我们可以通过从 Django auth 模块中获取 `SESSION_KEY` 常量来检索它：

```python
from django.contrib.auth import SESSION_KEY

class NewUserTestCase(TestCase):
    def setUp(self):
        self.client = Client()
        logged_in = self.client.session.has_key(SESSION_KEY)
        self.assertFalse(logged_in)
```

`setUp()` 方法在类中的每个测试方法之前运行。为了说明这一点，以下测试类将成功运行而没有任何失败：

```python
class ExampleTestCase(TestCase):
    def setUp(self):
        self.my_value = 1

    def test_setup_method(self):
        self.my_value = 0

    def test_setup_method_2(self):
        self.assertEqual(self.my_value, 1)
        self.failIfEqual(self.my_value, 0)
```

如果在运行 `setUp()` 方法的过程中，测试运行器在代码中遇到任何失败或异常，则测试将返回错误响应，并假定测试已失败。还有一个相应的 `tearDown()` 方法，它在所有测试方法之后运行，用于对您不需要的数据执行任何清理操作。

现在，请再次为 catalog 应用运行测试，以确保这些少量添加正确断言而没有出现任何意外问题。

使用固定值管理测试状态

现在让我们测试一些其他页面，这些页面可能比主页复杂得多。让我们添加一个测试方法来导航到活动分类页面。在您的 `tests.py` 文件中添加此方法：

```python
from ecomstore.catalog.models import Category

class NewUserTestCase(TestCase):
    ... 代码省略 ...
    def test_view_category(self):
        category = Category.active.all()[0]
        category_url = category.get_absolute_url()
        # 测试加载分类页面
        response = self.client.get(category_url)
        # 测试我们是否得到了响应
        self.failUnless(response)
        # 测试 HTTP 状态码是否为 "OK"
        self.assertEqual(response.status_code, httplib.OK)
```

现在，如果你回到并运行目录应用的测试，你应该会得到一些有趣的结果。

当测试数据库仍在创建和运行测试时，你应该会看到一个消息，关于测试套件在尝试加载其中一个类别时遇到的失败。这是因为我们的测试数据库默认是空的。虽然类别表确实存在，但它不包含任何类别数据。因为我们试图在空的结果集上获取零索引，所以尝试获取类别时引发了 `IndexError`。

在没有数据的情况下测试数据驱动的动态网站对我们的目的来说是不够的。为了在测试方法中引用一些实际数据来填充你的测试数据库模式，你可以在 `setUp()` 方法中从头开始创建新对象，使用标准的 Django ORM 方法。然而，这需要你做很多额外的输入，并且会使你的测试类充斥着大量代码，这些代码除了创建一些基本类之外几乎不做任何事情。

加载初始数据的一个更好的方法是使用 *fixtures*。Fixtures 是位于你的项目应用文件夹中的测试文件，包含符合你数据库表模式的 JSON 或 YAML 格式的数据。

Django 提供了一种方法，让你可以从你的测试数据库创建 fixtures，只需简单地转储你一直用于开发的数据库中的数据即可。如果你在这个时候的产品数据库已经包含数千个产品，你可能不想运行这个命令，因为它可能需要一段时间。如果是这种情况，只需选择另一个包含少量数据的应用，并运行以下命令：

```
$ python manage.py dumpdata catalog --indent=2
```

这将生成一些格式良好的 JSON 文本，我们可以将其用作测试用例中的 fixtures。默认情况下，`dumpdata` 命令转储 JSON 数据，但你也可以选择 YAML 作为输出的格式。

在你的目录应用中，创建一个名为 `fixtures` 的新子目录。然后，返回并运行以下命令将数据转储到该目录，到一个名为 `initial_data.json` 的文件中：

```
$ python manage.py dumpdata catalog --indent=2 > catalog/fixtures/initial_data.json
```

这将创建一个 fixtures 文件，其中包含我们开发数据库中当前的所有类别、产品和产品评论。文件名 `initial_data`（后跟 Django 支持的任何 fixtures 数据格式扩展名，例如 .json 或 .yaml）意味着测试运行器将在创建测试数据库并在运行任何测试方法之前将此数据加载到测试数据库中。

你可以手动编辑此文件。事实上，为了测试我们的 `ActiveProductManager` 是否正常工作，我们应该确保 fixtures 文件中的至少一个产品将 `is_active` 字段设置为 False。打开新的 `initial_data.json` 文件，选择 `catalog.product` 模型记录中的一个，并确保至少有一个将 `is_active` 设置为 0，这在 JSON 中是 False。 (在此阶段，我假设你的数据库中有多于一个产品。) 当你运行 Django 测试时，任何在应用中找到的 fixtures 都会被加载到数据库中。Fixtures 在每个测试运行之前都会被加载，因此你可以在其中一个测试方法中清除所有现有数据，即使后续的其他测试方法可能依赖于这些数据。例如，给定一个包含 `Product` 模型数据的 fixtures 的 `initial_data.json` 文件，以下两个测试成功：

```python
from ecomstore.catalog.models import Product

class MyTestCase(TestCase):
    def test_delete_all(self):
        for p in Product.objects.all():
            p.delete()
        # 检查数据
        self.assertEqual(Product.objects.all().count(), 0)

    def test_products_exist(self):
        self.assertTrue(Product.objects.all().count() > 0)
```

Fixtures 也可以在每个测试类中指定，通过将 fixture 文件名列表传递到测试类的 `fixtures` 属性。以下将扫描项目的 fixtures 目录以查找具有这些名称的任何 fixture 文件：

```python
class MyTestCase(TestCase):
    fixtures = ['products', 'categories']
    def test_something(self):
        # 测试内容
```

包括 fixture 文件扩展名是可选的。在这种情况下，测试运行器将查找任何具有有效 fixture 扩展名（例如 .json 或 .yaml）的文件，并在运行该类的任何测试方法之前将它们加载到测试数据库中。

类别测试

因此，现在我们已经设置了 fixtures，让我们回到我们之前试图进行的类别测试。在你的目录应用的 `tests.py` 中，向我们在上一节中创建的测试类中添加以下行：

```python
class NewUserTestCase(TestCase):
    ... 代码省略 ...
    def test_view_category(self):
        category = Category.active.all()[0]
        category_url = category.get_absolute_url()
        # 测试加载分类页面
        response = self.client.get(category_url)
        # 测试是否得到了响应
        self.failUnless(response)
        # 测试 HTTP 状态码是否为 "OK"
        self.assertEqual(response.status_code, httplib.OK)
        # 测试是否使用了响应中的 `category.html` 模板
        self.assertTemplateUsed(response, "catalog/category.html")
```

让我们快速看一下模板测试。我们一直在使用的其中一个测试方法是 `assertTemplateUsed()`，它接受一个响应和我们的模板目录中模板文件的路径作为参数。该方法检查指定的模板文件是否被视图函数在生成响应时使用。到目前为止，我们只是将模板文件名放入函数中以进行检查。虽然这可行，但并不理想，因为如果我们更改了 URL 使用的模板名称，即使我们正确更新了 URL 条目和视图函数的视图模板名称，测试也会失败。一个更好的解决方案是查找用于渲染响应的模板名称，通过在 URL 条目上使用 `resolve()` 方法检索 `template_name` 关键字参数。你可以在项目的 Python shell 中测试此方法：

```python
>>> from django.core import urlresolvers
>>> urlresolvers.resolve('*product*something/*')
(<function show_product at 0x11e0488>, (),

{'template_name': 'catalog/product.html', 'product_slug': 'some-product'})
>>> urlresolvers.resolve('*product*something/*')[2]['template_name']
'catalog/product.html'
```

因此，我们可以重构现有的测试方法，查找 URL 条目上的 `template_name` 变量，并在检查使用的模板的行中使用该值：

```python
class NewUserTestCase(TestCase):
    # 其他测试方法
    def test_view_category(self):
        category = Category.active.all()[0]
        category_url = category.get_absolute_url()
        ...
        # 测试我们是否在响应中使用了 `category.html` 模板
        self.assertTemplateUsed(response, template_name)
```

这个测试方法相当不错，但到目前为止，它实际上只是在测试 Django 是否成功生成并返回了带有正确模板文件的响应。这里没有任何内容可以测试页面上的内容是否是我们预期的。这正是 `assertContains()` 方法的作用。

该方法需要两个必需的参数：一个响应对象和一个你期望出现在响应文档体中的字符串。如果测试方法在响应内容中找到该字符串，则测试成功。我们可以通过测试分类页面包含分类名称和分类描述来充分利用这一点：

```python
def test_view_category(self):
    category = Category.active.all()[0]
    category_url = category.get_absolute_url()
    # 从 URL 条目中获取 template_name 参数
    url_entry = urlresolvers.resolve(category_url)
    template_name = url_entry[2]['template_name']
    # 测试加载分类页面
    response = self.client.get(category_url)
    # 测试是否得到了响应
    self.failUnless(response)
    # 测试 HTTP 状态码是否为 "OK"
    self.assertEqual(response.status_code, httplib.OK)
```



# 测试是否在响应中使用了 category.html 模板

```python
self.assertTemplateUsed(response, template_name)
```

## 测试分类页面是否包含分类信息

```python
self.assertContains(response, category.name)
self.assertContains(response, category.description)
```

现在我们已经涵盖了测试方法中使用的基本方法，让我们使用所有这些方法来编写一个简短的测试方法，以确保我们的产品视图工作正常。将以下方法放在你的测试类中：

```python
def test_view_product(self):
    """ 测试产品视图加载 """
    product = Product.active.all()[0]
    product_url = product.get_absolute_url()
    url_entry = urlresolvers.resolve(product_url)
    template_name = url_entry[2]['template_name']
    response = self.client.get(product_url)
```

### DJANGO 测试

```python
self.failUnless(response)
self.assertEqual(response.status_code, httplib.OK)
self.assertTemplateUsed(response, template_name)
self.assertContains(response, product.name)
self.assertContains(response, product.description)
```

别忘了将 Product 模型添加到导入语句中，否则这不会工作！

### 注意

你的产品名称或描述可能包含 Django 在模板中渲染时会被转义的字符。我们将在本章后面编写搜索代码时看到如何在测试中解决这个问题。

你还会遇到一个与产品页面视图日志记录的错误。我们在第 9 章创建的 ProductView 模型用于跟踪客户查看的页面，它需要一个有效的 IP 地址...这是 Django 测试运行器在 Client 实例上不模拟的。因此，为了使我们的测试成功，我们需要在 stats.py 文件中的 log_product_view() 函数中添加一些额外的逻辑：

```python
v.ip_address = request.META.get('REMOTE_ADDR')
if not request.META.get('REMOTE_ADDR'):
    v.ip_address = '127.0.0.1'
v.user = None
```

测试类还可以包含其他仅作为测试方法辅助方法存在的方法。看看获取给定 URL 的模板文件名的代码行；执行此操作的代码可能在你的一些测试方法中重复。你可以通过简单地定义一个不以 test_ 开头的方法来创建此类方法，并使用 self 关键字从你的测试方法中调用它：

```python
def get_template_name_for_url(self, url):
    """ 获取 URL 的 template_name 参数 """
    url_entry = urlresolvers.resolve(url)
    return url_entry[2]['template_name']
```

测试类上的辅助方法也可以包含断言，如果断言失败，则会导致测试失败。然而，默认情况下，测试运行器不会调用它们。你必须从 setUp() 或你的测试方法中显式调用它们才能运行。因此，通常最好的做法是将你的断言留在测试方法中，仅使用辅助方法来减少常见任务的重复。

响应对象还配备了上下文属性。这对于测试你期望出现在返回响应中的变量非常有用。例如，我们的产品视图函数应该在每个产品页面响应中返回一个名为 form 的变量。我们可以通过断言该变量包含在响应上下文中，并检查它是否是正确的表单类实例来测试这一点：

```python
from ecomstore.catalog.forms import ProductAddToCartForm

# 检查产品页面响应中是否有购物车表单
cart_form = response.context[0]['form']
self.failUnless(cart_form)
# 检查购物车表单是否是正确的表单类实例
self.failUnless(isinstance(cart_form, ProductAddToCartForm))
```

产品页面视图中返回的其他变量我们也可以在响应上下文中测试。例如，每个产品页面应该返回一个名为 product_reviews 的变量。测试这个变量稍微有点棘手。例如，以下代码将不起作用：

```python
product_reviews = response.context[0]['product_reviews']
self.failUnless(product_reviews)
```

这将在我们确定我们为测试选择的产品至少有一个产品评论时起作用。然而，如果产品没有评论，则变量 product_reviews 将是一个空列表，这将导致前面的 failUnless() 方法失败。此外，如果变量 product_reviews 从字典中缺失，则前面的代码的第一行将引发 KeyError 异常。

在响应上下文中测试变量存在的一个更好的方法是通过使用 Python 字典上可用的 get() 函数来检查它们是否存在，如果对象不存在，则返回 Python 空值 None。然后，检查返回值是否不是 None：

```python
product_reviews = response.context[0].get('product_reviews', None)
self.failIfEqual(product_reviews, None)
```

测试 ActiveProductManager

我们对代码的一个假设是，非活动分类和产品不会返回到用户界面。我们可以通过尝试加载一个非活动产品并检查 Django 是否返回 404 页面未找到错误来简单地测试这一点。

将以下类添加到测试文件中并重新运行你的测试。请记住，确保你之前创建的 initial_data.json 固定文件中至少有一个产品设置为非活动状态：

```python
class ActiveProductManagerTestCase(TestCase):
    def setUp(self):
        self.client = Client()

    def test_inactive_product_returns_404(self):
        """ 测试非活动产品返回 404 错误 """
        inactive_product = Product.objects.filter(is_active=False)[0]
        inactive_product_url = inactive_product.get_absolute_url()
        # 加载用于渲染产品页面的模板文件
        url_entry = urlresolvers.resolve(inactive_product_url)
        template_name = url_entry[2]['template_name']
        # 加载默认的 Django 404 模板文件名称
        django_404_template = page_not_found.func_defaults[0]
        response = self.client.get(inactive_product_url)
        self.assertTemplateUsed(response, django_404_template)
        self.assertTemplateNotUsed(response, template_name)
```

在此处需要注意的一点是，我们无法测试 404 页面的 HTTP 状态码，因为当 Django 提供我们自定义的“页面未找到”页面时，它实际上使用的是 HTTP 状态码 200 而不是 404。因此，为了测试未激活的产品没有被加载，我们正在使用模板断言方法来检查行为。

产品目录模型测试

现在我们已经测试了一些接口的基本部分，让我们回到模型级别，并编写一些测试来检查我们模型类的配置。为您的模型创建 TestCase 类非常简单，因此您的测试代码应该为您的项目中定义的每个模型都有一个 TestCase 类。

编写单元测试以检查 Web 项目中的模型通常涉及编写测试来检查给定模型的创建、更新和删除操作。这些测试可以非常简单地进行定义。例如，当编写一个用于测试 Product 模型的测试类时，您只需检查在创建和删除操作前后数据库中产品的总数，确保每种情况下计数分别增加或减少一个。或者，您可以通过调用 save() 方法对模型实例进行更新，然后检查确保这些更改实际上已存储。

编写这些简单的测试来检查模型类的 CRUD 操作非常简单。您只需编写测试方法，这些方法练习您在本书其余部分使用过的 Django ORM 技巧。在我看来，对这些类型的测试是确保 Django 正在执行其应有的操作，而不是测试您为项目编写的特定代码。因此，我不会在本书中包含任何这些测试。

我们可以测试更多有趣的事情，以检查我们编写的代码。例如，在 Product 模型上，我们定义了一个名为 sale_price() 的模型方法，该方法将在模型上指定旧价格且大于价格字段时返回价格。这正是我们在编写测试类时应测试的逻辑类型。

在您的 catalog/tests.py 文件中，为 Product 模型添加以下测试类：

```python
from decimal import Decimal

class ProductTestCase(TestCase):
    def setUp(self):
        self.product = Product.active.all()[0]
        self.product.price = Decimal('199.99')
        self.product.save()
        self.client = Client()

    def test_sale_price(self):
        self.product.old_price = Decimal('220.00')
        self.product.save()
        self.failIfEqual(self.product.sale_price, None)
        self.assertEqual(self.product.sale_price, self.product.price)

    def test_no_sale_price(self):
        self.product.old_price = Decimal('0.00')
        self.product.save()
        self.failUnlessEqual(self.product.sale_price, None)
```

这定义了一个 setup() 方法，它为我们检索一个活动产品以供我们在所有测试方法中使用，并设置一个默认价格。在这种情况下，产品的实际价格并不重要；我们只需将其设置为一些有助于我们编写测试的值。测试方法检查 sale_price() 方法在旧价格小于价格字段时返回 None 值，并且当存在旧价格大于价格时，返回的价格与价格字段匹配。

我们还可以检查 Product 模型类上的其他方法。还有一个 __unicode__() 方法，它应该返回产品的名称，以及 get_absolute_url() 方法，对于活动产品，它应该返回一个有效的产品页面。将以下两个测试方法添加到 ProductTestCase 类中：

```python
def test_permalink(self):
    url = self.product.get_absolute_url()
    response = self.client.get(url)
    self.failUnless(response)
    self.assertEqual(response.status_code, httplib.OK)

def test_unicode(self):
    self.assertEqual(self.product.__unicode__(), self.product.name)
```

后两个案例相当直观。为 Category 模型类编写测试类类似，而且相当简单：

```python
class CategoryTestCase(TestCase):
    def setUp(self):
        self.category = Category.active.all()[0]
        self.client = Client()

    def test_permalink(self):
        url = self.category.get_absolute_url()
        response = self.client.get(url)
        self.failUnless(response)
        self.failUnlessEqual(response.status_code, httplib.OK)

    def test_unicode(self):
        self.assertEqual(self.category.__unicode__(), self.category.name)
```

我们还可以在模型级别检查任何预期的验证。截至本书编写时，Django 在模型级别不提供验证，但我们仍然可以在我们的应用程序中在模型级别测试一些非常基本的事情。例如，查看产品模型，我们知道如果没有在外键字段中设置有效的产品或用户，我们无法保存 ProductReview 实例。尝试在没有对应产品的孤儿产品评论上保存将引发 IntegrityError。为了测试这一点，我们可以在调用 save() 方法尝试保存无效实例后断言错误被引发：

```python
from ecomstore.catalog.models import ProductReview, Product
from django.db import IntegrityError

class ProductReviewTestCase(TestCase):
    def test_orphaned_product_review(self):
        pr = ProductReview()
        self.assertRaises(IntegrityError, pr.save)
```

ProductReview 模型定义中有几个字段设置了默认值：is_approved 和 rating。只要我们提供一个包含产品和用户的评论，保存应该成功，并且这两个字段应包含在模型字段上定义的默认值。为了确保这一点，我们可以创建一个新的评论，遍历模型上的所有字段，并检查具有默认值的字段是否回退到提供的默认值：

```python
from django.contrib.auth.models import User

class ProductReviewTestCase(TestCase):
    # 其他代码在此处

    def 测试产品评论默认值(self):
        用户 = User.objects.all()[0]
        产品 = Product.active.all()[0]
        pr = ProductReview(user=用户, 产品=产品)
        pr.save()
        for 字段 in pr._meta.fields:
            if 字段.has_default():
                self.assertEqual(pr.__dict__[字段.name], 字段.default)
```

请注意，为了确保此代码能够无错误地运行，您需要确保为您的站点创建一些固定数据。我们可以将 Django auth 应用程序的数据导出到我们自己的应用程序的 fixtures 子目录中，以便至少有一个 User 实例存在于数据库中，以便测试运行器。尽管我们目前只测试目录应用程序，但在测试运行器开始运行测试之前，会加载所有应用程序的固定数据。因此，要将 auth 数据和用户登录信息导出到我们项目的 accounts 目录中的 accounts/fixtures 目录，请使用以下命令：

```bash
$ mkdir accounts/fixtures
$ python manage.py dumpdata auth --indent=2 > accounts/fixtures/initial_data.json
```

您应该为您的每个模型创建一个 TestCase 子类，并测试其特定于应用程序的逻辑。您应该关注的是通过用户界面公开的模型的部分。一旦您从模型类创建了一个 Django ModelForm，那么您就想开始测试该表单实例是否强制执行所有这些规则。如果您的模型之间存在关系，或者任何字段是必需的，则在调用实例的 save() 时测试 IntegrityError 异常。

测试表单和购物车

现在我们知道用户可以无技术困难地到达产品页面，让我们测试一下客户是否可以将产品添加到他们的购物车中。在这个简单的操作中实际上有很多事情要做。用户正在提交一个包含非常基本数据的表单，并通过 POST 请求将数据提交到我们需要验证的产品页面。如果数据有效，那么我们需要创建新的购物车项并将用户重定向到购物车页面。

让我们看看模拟一个成功的添加到购物车操作，以及测试我们对该过程的前后期望。在您的购物车应用程序中，将以下测试代码添加到 tests.py：

```python
from ecomstore.catalog.models import Product
from ecomstore.cart.models import CartItem
from ecomstore.cart import cart
from django.test import TestCase, Client
from django.core import urlresolvers
from django.db import IntegrityError
from django.contrib import csrf
from django.conf import settings
import httplib

class 购物车TestCase(TestCase):
    def setUp(self):
        self.client = Client()
        self.product = Product.active.all()[0]

    def 测试*购物车*id(self):
        home_url = urlresolvers.reverse('catalog_home')
        self.client.get(home_url)
        # 检查在请求带有购物车框的页面后，会话中是否设置了 cart_id
```


# 测试添加产品

def 测试添加产品(self):

    数量 = 2

    产品_url = self.product.get_absolute_url()

    response = self.client.get(产品_url)

    self.assertEqual(response.status_code, httplib.OK )

    # 将计数存储在 cart_count 变量中

    购物车项计数 = self.get*购物车*项计数()

    # 断言购物车项计数为零

    self.failUnlessEqual(购物车项计数, 0)

    # 执行添加到购物车的 post 操作

    cookie = self.client.cookies[settings.SESSION_COOKIE_NAME]

    csrf_token = csrf.middleware.make_token(cookie.value)

    postdata = {'product_slug': self.product.slug,

    'quantity': 数量,

    'csrfmiddlewaretoken': csrf_token }

    response = self.client.post(产品_url, postdata )

    # 断言重定向到购物车页面 - 302 然后 200

    购物车_url = urlresolvers.reverse('show_cart')

    self.assertRedirects(response, 购物车_url, 状态代码=httplib.FOUND,

    目标状态代码=httplib.OK)

    # 断言购物车项计数增加了一个

    self.assertEqual(self.get*购物车*项计数(), 购物车项计数 + 1)

    购物车_id = self.get*购物车*id()

    最后一项 = CartItem.objects.filter(购物车_id=购物车_id).latest('date_added')

    # 断言最新的购物车项数量为两个

    self.failUnlessEqual(最后一项.quantity, 数量)

    # 断言最新的购物车项是正确的产品

    self.failUnlessEqual(最后一项.product, self.product)

def get*购物车*项计数(self):

    购物车_id = self.get*购物车*id()

    return CartItem.objects.filter(购物车_id=购物车_id).count()

def get*购物车*id(self):

    return self.client.session.get(cart.CART_ID_SESSION_KEY)

# 查看test_add_product()方法

您会注意到，在我们实际向产品页面发送 POST 请求并期望成功之前，我们必须添加隐藏输入以确保表单有效。在第 12 章，我们向我们的项目添加了一个中间件类，以帮助减少跨站请求伪造攻击的可能性。这确保了我们通过带有表单的网站发出的每个 POST 请求都经过检查，以确保请求有效，通过检查它是否在名为 csrfmiddlewaretoken 的隐藏表单输入中具有有效的哈希值。因为我们手动生成 POST 数据，所以我们需要手动生成此值并将其添加到字典中。

这个过程很简单。我们首先使用设置模块中的值从测试客户端的会话中检索 cookie。请注意，在这种情况下，我们是从 django.conf 导入设置，而不是从我们的项目根目录导入。然后，我们调用 CSRF 中间件类的 make_token() 函数，传入 cookie 值。我们只需将此调用的返回值添加到 POST 请求的数据中。如果您从表单中省略此值，您的 HTTP 状态代码将不会是您期望的 200 OK，而将是一个 403 禁止错误。

现在我们已经涵盖了购物车中成功的添加，让我们看看当用户提交表单时可能会出错的事情列表。数量可能为空，或者它可能包含一个无效的整数值。我们很容易添加一些测试方法到我们的类中，以检查这些错误：

from ecomstore.catalog.forms import ProductAddToCartForm

class 购物车(TestCase):

    # 其他测试方法在此处

    def 测试添加产品空数量(self):

        产品_url = self.product.get_absolute_url()

        postdata = {'product_slug': self.product.slug, 'quantity': '' }

        response = self.client.post(产品_url, postdata )

        expected_error = unicode(ProductAddToCartForm.
        base_fields['quantity'].error_messages['required'])

        self.assertFormError(response, "form", "quantity", [expected_error])

    def 测试添加产品零数量(self):

        产品_url = self.product.get_absolute_url()

        postdata = {'product_slug': self.product.slug, 'quantity': 0 }

        response = self.client.post(产品_url, postdata )

        # 需要将 min_value 连接到包含 %s 的 error_text

        error_text = unicode(ProductAddToCartForm.
        base_fields['quantity'].error_messages['min_value'])

        min_value = ProductAddToCartForm.base_fields['quantity'].min_value

        expected_error = error_text % min_value

        self.assertFormError(response, "form", "quantity", [expected_error])

    def test_add_product_invalid_quantity(self):

        product_url = self.product.get_absolute_url()

        postdata = {'product_slug': self.product.slug, 'quantity': 'bg' }

        response = self.client.post(product_url, postdata )

        expected_error = unicode(ProductAddToCartForm.
        base_fields['quantity'].error_messages['invalid'])

        self.assertFormError(response, "form", "quantity", [expected_error])

# 测试结账表单

接下来，我们将为网站的一个重要方面编写一些测试：结账流程。我不会详细讲解结账，但我们将快速查看如何检查表单字段上的错误，而无需按名称列出每个字段。虽然检查像“添加到购物车”这样的小表单上的特定字段上的错误很好，该表单只包含一个数量字段，但我们真的希望能够检查所有字段是否都经过了验证，而无需为每个字段硬编码一个检查。这很容易做到。

在我们开始编写结账测试之前，还有一个最后的重要点需要记住：用户需要至少在购物车中有一个项目才能成功访问结账页面。否则，网站将把他们重定向回购物车页面。因此，作为基本 setUp() 方法的一部分，我们需要创建一个包含购物车中项目的 Client 实例。

在你的结账目录中，将以下测试类添加到 tests.py：

from django.test import TestCase, Client

from django.core import urlresolvers

from ecomstore.checkout.forms import CheckoutForm

from ecomstore.checkout.models import Order, OrderItem

from ecomstore.catalog.models import Category, Product

from ecomstore.cart import cart

from ecomstore.cart.models import CartItem

import httplib

class CheckoutTestCase(TestCase):

    def setUp(self):

        self.client = Client()

        home_url = urlresolvers.reverse('catalog_home')

        self.checkout_url = urlresolvers.reverse('checkout')

        self.client.get(home_url)

        # 需要首先创建一个包含购物车的客户

        self.item = CartItem()

        product = Product.active.all()[0]

        self.item.product = product

        self.item.cart_id = self.client.session[cart.CART_ID_SESSION_KEY]

        self.item.quantity = 1

        self.item.save()

    def test_checkout_page_empty_cart(self):

        """ 空购物车应重定向到购物车页面 """

        client = Client()

        cart_url = urlresolvers.reverse('show_cart')

        response = client.get(self.checkout_url)

        self.assertRedirects(response, cart_url)

    def test_submit_empty_form(self):

        """ 空表单应在必填字段上引发错误 """

        form = CheckoutForm()

        response = self.client.post(self.checkout_url, form.initial)

        for name, field in form.fields.iteritems():

            value = form.fields[name]

            if not value and form.fields[name].required:

                error_msg = form.fields[name].error_messages['required']

                self.assertFormError(response, "form", name, [error_msg])

# 安全测试

安全性是任何网络应用程序的一个重要方面，就像我们网站的其他重要部分一样，我们应该对其进行测试。我们可以在测试类中添加一些非常简单的测试，以确保我们的网站正在执行基本的安全措施。

首先，任何用户输入在页面上显示时，我们都期望 Django 会转义模板变量标签中找到的任何 HTML，以消除跨站脚本攻击的可能性。我们可以通过添加一个简单的测试类来测试这一点，该类执行基本搜索并确保搜索文本以 HTML 编码的形式出现在结果页面上。在你的搜索应用中，将以下代码添加到 tests.py 文件：

from django.test import TestCase, Client

from django.core import urlresolvers

from django.utils import html

import httplib

class SearchTestCase(TestCase):

    def setUp(self):

        self.client = Client()

        home_url = urlresolvers.reverse('catalog_home')

        response = self.client.get(home_url)

        self.failUnless(response.status_code, httplib.OK)

    def test_html_escaped(self):

        search_term = '<script>alert(xss)</script>'

        search_url = urlresolvers.reverse('search_results')

        search_request = search_url + '?q=' + search_term

        response = self.client.get(search_request)

        self.failUnlessEqual(response.status_code, httplib.OK)

        escaped_term = html.escape(search_term)

        self.assertContains(response, escaped_term)

# 检查未由我们的 CSRF 中间件签名的表单数据 POST 请求失败

在你的 CartTestCase 类中，添加以下方法以检查缺少验证输入字段时 POST 请求失败，并返回 HTTP 403 禁止错误状态码：

class CartTestCase(TestCase):

    # 其他测试方法

    def test_add_to_cart_fails_csrf(self):

        quantity = 2

        product_url = self.product.get_absolute_url()

        response = self.client.get(product_url)

        self.assertEqual(response.status_code, httplib.OK )

        # 执行添加到购物车的 post 操作

        postdata = {'product_slug': self.product.slug,

        'quantity': quantity }

        response = self.client.post(product_url, postdata )



# 由于缺少 CSRF 输入导致的禁止错误

```python
self.assertEqual(response.status_code, httplib.FORBIDDEN)
```

最后，我们还可以测试确保我们在第 12 章为信用卡数据创建的加密和解密方法按预期工作。在 `billing/tests.py` 中，添加以下单个测试类：

```python
from django.test import TestCase, Client
from ecomstore.billing.passkey import encrypt, decrypt

class EncryptionTestCase(TestCase):

    def test_encrypt_decrypt(self):
        to_encrypt = 'Some text here'
        self.failUnlessEqual(to_encrypt, decrypt(encrypt(to_encrypt)))
        self.failIfEqual(to_encrypt, encrypt(to_encrypt))
```

这个测试类实际上并没有做任何事情来测试我们使用的实际密文的*安全性*。它只是测试加密和解密函数是否按预期工作，以及密文不等于明文。

虽然你当然可以在你的网站上执行其他安全测试，并且肯定有其他地方可以应用这两个测试用例，但为了简洁起见，这些就是我在这本书中要包含的所有安全测试。然而，安全测试是编写 Web 应用程序测试的重要（并且经常被忽视）方面。

总结

务必记住，仅仅因为为你的应用程序编写了测试，并且能够运行所有测试而没有任何失败，并不意味着你的应用程序是完美的。如果你忘记测试应用程序的某个部分，那么如果该部分的网站因为某种原因而出现问题，你将不会检测到任何失败。当然，这些测试只检查应用程序预期*功能*的错误。如果你的网站界面是糟糕的 HTML 混乱，任何客户都无法忍受，那么你在这章中编写的测试当然不会捕捉到这个问题。（这就是*可用性*测试的作用。）当你开始为 Django 项目编写测试，并且每晚都做噩梦，担心你的测试是否足够覆盖以检查应用程序中可能出现的每一个可能的失败（我只是在开玩笑...有点），你会发现你开始更深入地了解 Django 能提供什么。如果你从一开始就考虑测试，我坚信你最终会得到一个更好的应用程序，这将大大减少你的维护烦恼。

就我个人而言，我发现编写测试对我来说是一种非常有用的代码审查形式。我们经常在我们的应用程序逻辑中犯一些愚蠢的小错误，而编写测试迫使我重新审视我最初工作的思维过程和假设。它们在你创建那些难以通过人工手段测试的应用程序部分时也非常有帮助。

现在测试已经编写，并且运行无误，我们准备向世界展示这本书其他部分我们所做的工作。让我们把这个家伙部署到网络上，这样我们就可以开始销售产品了。
