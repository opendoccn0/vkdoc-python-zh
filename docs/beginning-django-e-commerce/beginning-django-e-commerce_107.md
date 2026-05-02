# 测试内容

包括 fixture 文件扩展名是可选的。在这种情况下，测试运行器将查找任何具有有效 fixture 扩展名（例如 .json 或 .yaml）的文件，并在运行该类的任何测试方法之前将它们加载到测试数据库中。

第 14 章 ■ DJANGO 测试

类别测试

因此，现在我们已经设置了 fixtures，让我们回到我们之前试图进行的类别测试。在你的目录应用的 tests.py 中，向我们在上一节中创建的测试类中添加以下行：class NewUserTestCase(TestCase):

... 代码省略 ...

def test_view_category(self):

category = Category.active.all()[0]

category_url = category.get_absolute_url()

