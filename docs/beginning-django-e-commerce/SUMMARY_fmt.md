
# Django 入门指南
[Companion](beginning-django-e-commerce_000.md)
[其他注释代码在此处。](beginning-django-e-commerce_001.md)
[其他注释代码在这里](beginning-django-e-commerce_002.md)
[其他 urlpatterns 定义在这里](beginning-django-e-commerce_003.md)
[适应 Windows 的 hack](beginning-django-e-commerce_004.md)
[Uncomment the next two lines to enable the admin:](beginning-django-e-commerce_005.md)
[Uncomment the next line to enable the admin:](beginning-django-e-commerce_006.md)
[sets values for how the admin site lists your products](beginning-django-e-commerce_007.md)
[sets up slug to be generated from product name](beginning-django-e-commerce_008.md)
[registers your product model with the admin site](beginning-django-e-commerce_009.md)
[将 slug 设置为从类别名称生成](beginning-django-e-commerce_010.md)
[其他注释代码在此处。](beginning-django-e-commerce_011.md)
[List of processors used by RequestContext to populate the context.](beginning-django-e-commerce_012.md)
[Each one should be a callable that takes the request object as its](beginning-django-e-commerce_013.md)
[仅参数并返回一个字典以添加到上下文中。](beginning-django-e-commerce_014.md)
[Cookie 名称。这可以是任何你想要的内容。](beginning-django-e-commerce_015.md)
[存储会话数据的模块。](beginning-django-e-commerce_016.md)
[Cookie 的有效期，以秒为单位（默认：2 周）。](beginning-django-e-commerce_017.md)
[当 Web 浏览器关闭时，用户的会话 cookie 是否过期](beginning-django-e-commerce_018.md)
[是否会话 cookie 应该安全（仅 https）。](beginning-django-e-commerce_019.md)
[重写默认的 __init__ 方法以便我们可以设置请求](beginning-django-e-commerce_020.md)
[自定义验证以检查 cookie](beginning-django-e-commerce_021.md)
[...更多代码在这里…](beginning-django-e-commerce_022.md)
[某人正在添加到购物车…在这里做些事情。](beginning-django-e-commerce_023.md)
[只是一个普通的 GET 请求](beginning-django-e-commerce_024.md)
[...等等…](beginning-django-e-commerce_025.md)
[获取当前用户的购物车 ID，如果为空则设置新的一个](beginning-django-e-commerce_026.md)
[返回当前用户购物车中的所有商品](beginning-django-e-commerce_027.md)
[向购物车添加商品](beginning-django-e-commerce_028.md)
[从 POST 数据中获取产品 slug，如果为空则返回空字符串](beginning-django-e-commerce_029.md)
[获取添加的数量，如果为空则返回 1](beginning-django-e-commerce_030.md)
[获取产品或返回一个找不到页面的错误](beginning-django-e-commerce_031.md)
[获取购物车中的产品](beginning-django-e-commerce_032.md)
[检查商品是否已经在购物车中](beginning-django-e-commerce_033.md)
[如果找到，更新数量](beginning-django-e-commerce_034.md)
[创建并保存一个新的购物车项](beginning-django-e-commerce_035.md)
[返回用户购物车中商品的总数](beginning-django-e-commerce_036.md)
[这部分内容放在文件顶部，在其他导入之后](beginning-django-e-commerce_037.md)
[新的产品视图，具有 POST 与 GET 检测](beginning-django-e-commerce_038.md)
[需要评估 HTTP 方法](beginning-django-e-commerce_039.md)
[添加到购物车…创建绑定表单](beginning-django-e-commerce_040.md)
[检查提交的数据是否有效](beginning-django-e-commerce_041.md)
[添加到购物车并重定向到购物车页面](beginning-django-e-commerce_042.md)
[if test cookie worked, get rid of it](beginning-django-e-commerce_043.md)
[it’s a GET, create the unbound form. Note request as a kwarg](beginning-django-e-commerce_044.md)
[将隐藏输入赋值为产品 slug](beginning-django-e-commerce_045.md)
[在第一次 GET 请求上设置测试 cookie](beginning-django-e-commerce_046.md)
[更新单个项目的数量](beginning-django-e-commerce_047.md)
[从购物车中删除单个项目](beginning-django-e-commerce_048.md)
[获取当前购物车的总费用](beginning-django-e-commerce_049.md)
[生成根节点。](beginning-django-e-commerce_050.md)
[向根节点添加一个属性](beginning-django-e-commerce_051.md)
[将此根节点添加到文档中](beginning-django-e-commerce_052.md)
[创建另一个节点，将其附加到根节点](beginning-django-e-commerce_053.md)
[将 XML 文档返回给调用它的函数](beginning-django-e-commerce_054.md)
[在此处运行更多代码。](beginning-django-e-commerce_055.md)
[其他导入省略此处。](beginning-django-e-commerce_056.md)
[这个视图将以安全方式提供服务](beginning-django-e-commerce_057.md)
[而这个视图则不会以安全方式提供服务](beginning-django-e-commerce_058.md)
[在部署到生产环境之前改为 true](beginning-django-e-commerce_059.md)
[每个个体状态](beginning-django-e-commerce_060.md)
[可能的订单状态集合](beginning-django-e-commerce_061.md)
[订单信息](beginning-django-e-commerce_062.md)
[联系信息](beginning-django-e-commerce_063.md)
[发货信息](beginning-django-e-commerce_064.md)
[账单信息](beginning-django-e-commerce_065.md)
[网关测试信用卡将无法通过此验证](beginning-django-e-commerce_066.md)
[覆盖默认属性](beginning-django-e-commerce_067.md)
[从结账模块返回 URL](beginning-django-e-commerce_068.md)
[交易结果](beginning-django-e-commerce_069.md)
[如果订单保存成功](beginning-django-e-commerce_070.md)
[为每个购物车项创建订单项](beginning-django-e-commerce_071.md)
[所有设置完成，清空购物车](beginning-django-e-commerce_072.md)
[返回新的订单对象](beginning-django-e-commerce_073.md)
[轻量级安全检查 -- 确保 redirect_to 不是垃圾。](beginning-django-e-commerce_074.md)
[*etc.*](beginning-django-e-commerce_075.md)
[返回新的订单对象](beginning-django-e-commerce_076.md)
[将搜索文本存储到数据库中](beginning-django-e-commerce_077.md)
[如果搜索词至少有三个字符长，则存储到数据库中](beginning-django-e-commerce_078.md)
[获取匹配搜索文本的产品](beginning-django-e-commerce_079.md)
[遍历关键词](beginning-django-e-commerce_080.md)
[移除常见词汇，限制为 5 个词](beginning-django-e-commerce_081.md)
[获取当前搜索短语](beginning-django-e-commerce_082.md)
[获取当前页码。如果缺失或无效，则设置为 1](beginning-django-e-commerce_083.md)
[检索匹配的产品](beginning-django-e-commerce_084.md)
[生成分页对象](beginning-django-e-commerce_085.md)
[存储搜索](beginning-django-e-commerce_086.md)
[常规操作…](beginning-django-e-commerce_087.md)
[从存储的搜索中获取常用词](beginning-django-e-commerce_088.md)
[从数据库中获取最近的 10 次搜索。](beginning-django-e-commerce_089.md)
[将所有搜索合并成一个字符串。](beginning-django-e-commerce_090.md)
[返回搜索中频率最高的三个单词](beginning-django-e-commerce_091.md)
[将字符串转换为 Python 列表](beginning-django-e-commerce_092.md)
[根据频率给每个单词分配一个排名](beginning-django-e-commerce_093.md)
[根据频率降序排序单词](beginning-django-e-commerce_094.md)
[返回单词列表，频率最高的排在前面](beginning-django-e-commerce_095.md)
[客户已查看的产品。](beginning-django-e-commerce_096.md)
[产品模型类定义在此处](beginning-django-e-commerce_097.md)
[检查我们确实得到了一个响应](beginning-django-e-commerce_098.md)



# Django电子商务项目测试指南

## 检查响应的状态码是否表示成功
## (httplib.OK = 200)
## 检查我们确实得到了响应
## 检查响应的状态码是否成功
## 测试加载分类页面
## 测试我们是否得到了响应
## 测试 HTTP 状态码是否为 "OK"
## 检查数据
## 测试内容
## 测试加载类别页面
## 测试是否得到了响应
## 测试 HTTP 状态码是否为 "OK"
## 测试是否在响应中使用了 category.html 模板
## 检查产品页面响应中是否有购物车表单
## 检查购物车表单是否是正确的表单类实例
## 加载用于渲染产品页面的模板文件
## 加载默认的 Django 404 模板文件名称
## 其他代码在此处
## 检查在请求带有购物车框的页面后，会话中是否设置了 cart_id
## `self.failUnless(self.client.session.get(cart.CART_ID_SESSION_KEY,''))`
## 将计数存储在 cart_count 变量中
## 断言购物车项计数为零
## 执行添加到购物车的 post 操作
## 断言重定向到购物车页面 - 302 然后 200
## 断言购物车项计数增加了一个
## 断言最新的购物车项数量为两个
## 断言最新的购物车项是正确的产品
## 其他测试方法在此处
## 需要将 min_value 连接到包含 %s 的 error_text
## 需要首先创建一个包含购物车的客户
## 其他测试方法
## 执行添加到购物车的 post 操作
## 由于缺少 CSRF 输入导致的禁止错误
## `.wsgi 文件所在目录的路径 ('apache/')`
## 项目根目录的路径（'apache/'的父目录）
## 将项目目录添加到系统 PATH
## 将 settings.py 文件添加到系统 PATH
## 明确定义 DJANGO_SETTINGS_MODULE
## ServerName 对于虚拟主机是必需的
## DocumentRoot 对于虚拟主机是必需的
## 可能的值包括：debug、info、notice、warn、error、crit、alert、emerg。
## `{ 'document_root' : os.path.join(settings.CURRENT_PATH, 'static') })`
## `-*- coding: utf-8 -*-`
## `-*- coding: utf-8 -*-`
