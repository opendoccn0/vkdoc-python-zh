# 测试 HTTP 状态码是否为 "OK"

self.assertEqual(response.status_code, httplib.OK)

现在，如果你回到并运行目录应用的测试，你应该会得到一些有趣的结果。

当测试数据库仍在创建和运行测试时，你应该会看到一个消息，关于测试套件在尝试加载其中一个类别时遇到的失败。这是因为我们的测试数据库默认是空的。虽然类别表确实存在，但它不包含任何类别数据。因为我们试图在空的结果集上获取零索引，所以尝试获取类别时引发了 IndexError。

在没有数据的情况下测试数据驱动的动态网站对我们的目的来说是不够的。为了在测试方法中引用一些实际数据来填充你的测试数据库模式，你可以在 setUp() 方法中从头开始创建新对象，使用标准的 Django ORM 方法。然而，这需要你做很多额外的输入，并且会使你的测试类充斥着大量代码，这些代码除了创建一些基本类之外几乎不做任何事情。

加载初始数据的一个更好的方法是使用 *fixtures*。Fixtures 是位于你的项目应用文件夹中的测试文件，包含符合你数据库表模式的 JSON 或 YAML 格式的数据。

Django 提供了一种方法，让你可以从你的测试数据库创建 fixtures，只需简单地转储你一直用于开发的数据库中的数据即可。如果你在这个时候的产品数据库已经包含数千个产品，你可能不想运行这个命令，因为它可能需要一段时间。如果是这种情况，只需选择另一个包含少量数据的应用，并运行以下命令：

$ python manage.py dumpdata catalog --indent=2

这将生成一些格式良好的 JSON 文本，我们可以将其用作测试用例中的 fixtures。默认情况下，dumpdata 命令转储 JSON 数据，但你也可以选择 YAML 作为输出的格式

第 14 章 ■ DJANGO 测试

if you’d prefer. 在你的目录应用中，创建一个名为 fixtures 的新子目录。然后，返回并运行以下命令将数据转储到该目录，到一个名为 initial_data.json 的文件中：

$ python manage.py dumpdata catalog --indent=2 > catalog/fixtures/initial_data.json

这将创建一个 fixtures 文件，其中包含我们开发数据库中当前的所有类别、产品和产品评论。文件名 initial_data（后跟 Django 支持的任何 fixtures 数据格式扩展名，例如 .json 或 .yaml）意味着测试运行器将在创建测试数据库并在运行任何测试方法之前将此数据加载到测试数据库中。

你可以手动编辑此文件。事实上，为了测试我们的 ActiveProductManager 是否正常工作，我们应该确保 fixtures 文件中的至少一个产品将 is_active 字段设置为 False。打开新的 initial_data.json 文件，选择 catalog.product 模型记录中的一个，并确保至少有一个将 is_active 设置为 0，这在 JSON 中是 False。 (在此阶段，我假设你的数据库中有多于一个产品。) 当你运行 Django 测试时，任何在应用中找到的 fixtures 都会被加载到数据库中。Fixtures 在每个测试运行之前都会被加载，因此你可以在其中一个测试方法中清除所有现有数据，即使后续的其他测试方法可能依赖于这些数据。例如，给定一个包含 Product 模型数据的 fixtures 的 initial_data.json 文件，以下两个测试成功：

from ecomstore.catalog.models import Product

class MyTestCase(TestCase):

def test_delete_all(self):

for p in Product.objects.all():

p.delete()

