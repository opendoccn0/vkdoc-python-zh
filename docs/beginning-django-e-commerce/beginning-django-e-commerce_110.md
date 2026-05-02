# 测试 HTTP 状态码是否为 "OK"

self.assertEqual(response.status_code, httplib.OK)

**# 测试是否使用了响应中的 category.html 模板**

**self.assertTemplateUsed(response, "catalog/category.html")**

让我们快速看一下模板测试。我们一直在使用的其中一个测试方法是 assertTemplateUsed()，它接受一个响应和我们的模板目录中模板文件的路径作为参数。该方法检查指定的模板文件是否被视图函数在生成响应时使用。到目前为止，我们只是将模板文件名放入函数中以进行检查。虽然这可行，但并不理想，因为如果我们更改了 URL 使用的模板名称，即使我们正确更新了 URL 条目和视图函数的视图模板名称，测试也会失败。一个更好的解决方案是查找用于渲染响应的模板名称，通过在 URL 条目上使用 resolve() 方法检索 template_name 关键字参数。你可以在项目的 Python shell 中测试此方法：

>>> from django.core import urlresolvers

>>> urlresolvers.resolve('*product*something/*')

(<function show_product at 0x11e0488>, (),

{'template_name': 'catalog/product.html', 'product_slug': 'some-product'})

>>> urlresolvers.resolve('*product*something/*')[2]['template_name']

'catalog/product.html'

因此，我们可以重构现有的测试方法，查找 URL 条目上的 template_name 变量，并在检查使用的模板的行中使用该值：

## **from django.core import urlresolvers**

class NewUserTestCase(TestCase):

