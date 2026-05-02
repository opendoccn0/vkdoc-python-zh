# 其他 urlpatterns 定义在这里

if settings.DEBUG:

urlpatterns += patterns('',

(r '^static/(?P<path>.*)', 'django.views.static.serve',

{ 'document_root' : '*home*smoochy/eclipse/workspace/ecomstore/static' }),

)

请注意，此代码块与第一个 urlpatterns 块分开，我们正在使用 += 操作符，它将静态 URL 模式添加到现有的 urlpatterns 块中。

您可以在 http://docs.djangoproject.com/en*dev*howto/static-files/ 上阅读更多有关此漏洞的建议。

![](img/index-57_1.jpg)

CHAPTER 2 ■ 创建 DJANGO 网站



## **在 Windows 上提供静态内容**

您刚刚设置的静态内容对于 Windows 用户来说可能会有一些不同。您可能需要使用以您的驱动器字母开头，并以与以下方式映射到目录的路径：

{ 'document_root': 'C:/Documents and Settings/Smoochy/Eclipse/Workspace/ecomstore/static' })

如前所述，请注意使用的是正斜杠而不是反斜杠。

现在，我们的 CSS 已经附加，请回到您的浏览器并刷新网站。您应该看到一个类似于图 2-2 的彩色布局。

***图 2-2.** 哇！我们的主页，可在 http://localhost:8000*catalog*.*上查看。*

我想重申一下我在第一章中提到的一个观点：我不是视觉设计师，我是一个程序员。

是的，编程代码是一种设计形式，但我对色彩理论一无所知，也无法告诉你这种橙色和绿色的颜色组合可能对我们的潜在客户产生什么心理影响。也许它会让他们发笑，也许这并不是一件好事。请记住，本书中的设计只是一个占位符。当您有资源和能力时，您可以雇佣一个设计师来重写您的 catalog.html 文件，使其看起来您想要的样子。

关于 CSS 的简要说明：对于非常大的网站，您可能希望将 CSS 拆分为多个文件，并将它们导入到您在网站 head 中的链接元素中。您可以将以下内容放入您的 css.css 文件中（必须是文件中的第一件事）：

@import 'layout.css';

@import 'styles.css';

@import 'links.css';

这三个其他文件的内容将与您的单个样式表一起下载。这对于划分 CSS 区域非常有用，尤其是在大型项目中，但请注意，您的每个@import 指令都会使您的网站加载需要额外的 HTTP 请求。为了性能优化，您不想“疯狂导入”并拥有 20 个导入，对于相对较小的文件。如果您的项目将非常小，就像我的项目一样，您可能最好像我一样，只使用一个 CSS 文件。

位置，位置，位置

在 settings.py 文件中，关于特定配置，我们重复了以下内容：在运行该项目的系统上的项目路径。例如，settings.py 中有两个地方，urls.py 中有一个地方包含以下路径：

*home*smoochy/eclipse/workspace/ecomstore…（等等）

显然，这并不理想，我们不仅希望这些信息在一个地方声明，而且它还应该根据项目环境在运行时自动确定。

事实上，Python 附带了一个非常简单的函数，该函数返回当前目录的路径作为字符串。以下代码将执行此操作，并返回 Unicode 字符串：

import os

os.path.abspath(os.path.dirname(__file__).decode('utf-8'))

简单来说。这种方法的一个问题是它不会在 Windows 上工作。如果您在 Windows 盒子上运行此函数，目录分隔符将是两个反斜杠：一个实际上是应该作为反斜杠的，另一个是转义反斜杠字符的。因此，我们可以通过将双反斜杠替换为单正斜杠来执行简单的查找和替换，以便在 Windows 盒子上正确地工作。

让我们在 settings.py 文件中设置一个常量，以封装此信息。在您的 settings.py 文件中，在文件顶部附近输入以下两行代码：

import os

