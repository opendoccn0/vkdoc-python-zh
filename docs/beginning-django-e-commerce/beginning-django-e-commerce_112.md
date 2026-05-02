# 测试我们是否在响应中使用了 category.html 模板

**self.assertTemplateUsed(response, template_name)**

这个测试方法相当不错，但到目前为止，它实际上只是在测试 Django 是否成功

生成并返回了带有正确模板文件的响应。这里没有任何内容可以测试页面上的内容是否是我们预期的。这正是 assertContains()方法的作用。

该方法需要两个必需的参数：一个响应对象和一个你期望出现在响应文档体中的字符串。如果测试方法在响应内容中找到该字符串，则测试成功。我们可以通过测试分类页面包含分类名称和分类描述来充分利用这一点：

def test_view_category(self):

category = Category.active.all()[0]

category_url = category.get_absolute_url()

