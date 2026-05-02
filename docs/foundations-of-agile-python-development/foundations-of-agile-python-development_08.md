# 安装 rsreader 可执行文件

entry_points = {

'console_scripts': [

'rsreader = rsreader.app:main'

]

},

**install_requires = [**

**'docutils == 0.4',**

**],**

)

$ python setup.py install

9810ch04.qxd 5/19/08 3:59 PM Page 93

C H A P T E R 4 **■** 设置工具：驯服你的代码

**93**

正在运行安装

正在运行 bdist_egg

...

已安装 /Users/jeff/Library/Python/2.5/site-packages/RSRead**➥**

er-0.1-py2.5.egg

**处理 RSReader==0.1 的依赖**

**搜索 docutils==0.4**

[**读取 http://pypi.python.org/simple/docutils/**](http://pypi.python.org/simple/docutils)

[**读取 http://docutils.sourceforge.net/**](http://docutils.sourceforge.net)

**最佳匹配：docutils 0.4**

[**下载 http://prdownloads.sourceforge.net/docutils/docu➥**](http://prdownloads.sourceforge.net/docutils/docu�)

**tils-0.4.tar.gz?download**

**处理 docutils-0.4.tar.gz**

运行 docutils-0.4/setup.py -q bdist_egg --dist-dir /tmp/easy_install-ebwmnZ/**➥**

docutils-0.4/egg-dist-tmp-UqTwxP

"optparse" 模块已存在；忽略 extras/optparse.py。

"textwrap" 模块已存在；忽略 extras/textwrap.py。

zip_safe 标志未设置；分析存档内容...

docutils.parsers.rst.directives.misc: 模块引用 __file__

docutils.writers.html4css1.__init__: 模块引用 __file__

docutils.writers.newlatex2e.__init__: 模块引用 __file__

docutils.writers.pep_html.__init__: 模块引用 __file__

docutils.writers.s5_html.__init__: 模块引用 __file__

将 docutils 0.4 添加到 easy-install.pth 文件

将 rst2html.py 脚本安装到 /Users/jeff/bin

将 rst2latex.py 脚本安装到 /Users/jeff/bin

将 rst2newlatex.py 脚本安装到 /Users/jeff/bin

将 rst2pseudoxml.py 脚本安装到 /Users/jeff/bin

将 rst2s5.py 脚本安装到 /Users/jeff/bin

将 rst2xml.py 脚本安装到 /Users/jeff/bin

已安装 /Users/jeff/Library/Python/2.5/site-packages/docu**➥**

tils-0.4-py2.5.egg

完成处理 RSReader==0.1 的依赖

第一行以粗体显示 Setuptools 正在处理你的 RSReader 包的依赖。接下来显示它正在搜索你指定的依赖项。它在 pypi.python.org 上搜索该包。pypi.python.org 贮存 Python 模块，但它不存储它们。它对每个模块的下载站点有引用。

Setuptools 不搜索其他目录，这表明它已在 pypi.python.org 上找到了包的描述。相反，它遵循对 docutils.sourceforge.net 的引用，并在那里搜索正确的文件版本的下载链接。它找到了该链接，并从 [`prdownloads.sourceforge.net.`](http://prdownloads.sourceforge.net) 下载文件。请注意输出中的 URL；它将在下一节中非常重要。

9810ch04.qxd 5/19/08 3:59 PM Page 94

C H A P T E R 4 **■** 设置工具：驯服你的代码

**94**

一旦文件下载完成，Setuptools 会宣布处理该包。文件名 docutils-0.4.tar.gz 表明该文件是一个使用 gzip 算法压缩的 TAR 存档。输出显示它被自动解压缩、解包并使用 Docutils 的 own setup.py 安装。中间产品存储在一个临时目录中，在处理结束后被删除。

此版本的 Docutils 没有必需的依赖项，但有可选的依赖项。输出表明这些可选依赖项（optparse 和 textwrap）已存在。有一些警告信息，然后是一系列安装信息，作为一组可执行文件被安装。这些可执行文件将 RST 文本格式转换为其他文档格式。

**■注意** 你已经多次看到消息 zip_safe 标志未设置；分析存档内容...。这是一个警告信息。它表明 Setuptools 不会创建一个 zipped egg。虽然 Setuptools 可以这样做而不是产生展开的目录树，但这个特性有时会导致问题，并且默认情况下它是关闭的。

**全局思考，本地安装**

Setuptools 在网络上查找包做得很好。有时我害怕它做得有多好，但有时它会失败。作者的下载服务器可能已经离线。包可能被删除。你依赖的版本可能不再可用，取而代之的是损坏的版本。作者可能用一个版本替换了另一个版本，这个版本与相同版本号略有不同。更常见的是，你的互联网连接可能出了问题。

所有这些情况都有相同的结果：构建无法复制。项目甚至可能无法构建。这些都不是学术情况——在过去的两周内这发生在我身上。

解决方案使用依赖包的本地副本。该副本与项目代码一起存入源代码管理。然后，Setuptools 被指示使用 --find-links 选项使用该副本。

我将在项目中创建一个名为 thirdparty 的目录。文件 docutils-0.4.tar.gz 从 URL http://prdownloads.sourceforge.net/docutils/ (http://prdownloads.sourceforge.net/docutils) (http://prdownloads.sourceforge.net/docutils) 下载到 thirdparty 中。

docutils-0.4.tar.gz?download。此位置是从 python setup.py install 的输出中获得的。

$ mkdir thirdparty

$ cd thirdparty

$ [curl -L -o docutils-0.4.tar.gz http://prdownloads.sourceforge.net/docutils**➥**](http://prdownloads.sourceforge.net/docutils�)

/docutils-0.4.tar.gz?download

% Total % Received % Xferd Average Speed Time Time Time Current Dload

Upload Total Spent Left Speed

100 1208k 100 1208k 0 0 72013 0 0:00:17 0:00:17 --:--:-- 73992

9810ch04.qxd 5/19/08 3:59 PM Page 95

C H A P T E R 4 **■** 设置工具：驯服你的代码

**95**

f$ ls -lF

total 2424

-rw-r--r-- 1 jeff jeff 1237801 Nov 8 13:34 docutils-0.4.tar.gz

**删除现有包：撤销你的辛勤工作**

为了演示存储库，有必要反复删除 Docutils 模块。不幸的是，这是使用 Setuptools 最困难的事情——该过程只部分受支持。它有三个步骤：必须从 site-packages/easy_install.pth 中删除指定默认版本的条目，必须从 site-packages 中删除 egg，并且必须删除已安装的二进制文件。

使用 python setup.py easy_install 命令删除 site-packages/easy_install.pth 中的条目：

$ python setup.py easy_install -m 'docutils==0.4'

running easy_install

Searching for docutils==0.4

最佳匹配：docutils 0.4

处理 docutils-0.4-py2.5.egg

从 easy-install.pth 文件中删除 docutils 0.4

将 rst2html.py 脚本安装到 **/Users/jeff/bin**

将 rst2latex.py 脚本安装到 **/Users/jeff/bin**

将 rst2newlatex.py 脚本安装到 **/Users/jeff/bin**

将 rst2pseudoxml.py 脚本安装到 **/Users/jeff/bin**

将 rst2s5.py 脚本安装到 **/Users/jeff/bin**

将 rst2xml.py 脚本安装到 **/Users/jeff/bin**

使用 **/Users/jeff/Library/Python/2.5/site-packages/docutils-0.4-py2.5.egg** 因为这个发行版是作为 --multi-version 安装的，在你可以**➥**

导入此包的模块到应用程序之前，你需要 'import**➥**

pkg_resources' 并使用一个类似于以下示例的 'require()' 调用**➥**

来选择所需的版本：

pkg_resources.require("docutils") # 最新安装的版本 pkg_resources.require("docutils==0.4") # 此确切版本 pkg_resources.require("docutils>=0.4") # 此版本或更高版本 处理 docutils 的依赖

完成处理 docutils 的依赖

-m 选项以多版本模式重新安装包。在这种模式下，所有程序都必须明确请求所需的包版本，但它有一个副作用，即从 site-packages/easy_install.pth 中删除此包的条目。它还有一个**➥**

好的副作用，即告诉你接下来两个步骤中需要做什么。它告诉你 egg 的位置，已安装的脚本是什么，以及它们安装在哪里。

egg 被删除：

$ rm -rf /Users/jeff/Library/python/2.5/site-packages/doc**➥**

utils-0.4-py2.5.egg

然后删除二进制文件：

$ rm /Users/jeff/bin/rst2html.py

$ rm /Users/jeff/bin/rst2latex.py

$ rm /Users/jeff/bin/rst2newlatex.py

$ rm /Users/jeff/bin/rst2pseudoxml.py

$ rm /Users/jeff/bin/rst2s5.py

$ rm /Users/jeff/bin/rst2xml.py

**从本地副本安装**

我将使用 easy_install 命令演示此过程。easy_install 是 Setuptools 组件，用于安装 eggs。

$ cd ..

$ python setup.py easy_install --find-links thirdparty 'docutils==0.4'

running easy_install

Searching for docutils==0.4

最佳匹配：docutils 0.4

处理 docutils-0.4.tar.gz

运行 docutils-0.4/setup.py -q bdist_egg --dist-dir**➥**

/tmp/easy_install-LMZVog/docutils-0.4/egg-dist-tmp-Xkl2d6

"optparse" 模块已存在；忽略 extras/optparse.py。

"textwrap" 模块已存在；忽略 extras/textwrap.py。

zip_safe 标志未设置；分析存档内容...

docutils.parsers.rst.directives.misc: 模块引用 __file__

...

已安装 /Users/jeff/Library/Python/2.5/site-packages/docutils-0.4-py2.5.egg

处理 docutils==0.4 的依赖

完成处理 docutils==0.4 的依赖

输出显示没有外部搜索。相反，文件是从本地存储库中取出的，这正是你想要的。然而，有一个问题：此参数仅适用于 easy_install。没有类似的命令行选项用于 install 命令，但还有一个机制可以工作。

9810ch04.qxd 5/19/08 4:51 PM Page 97

C H A P T E R 4 **■** 设置工具：驯服你的代码

**97**

**使用 setup.cfg 修复选项**

Setuptools 使用一个名为 setup.cfg 的可选配置文件来配置选项的值。在此文件中设置的值，如果用户直接调用命令或通过另一个命令间接调用，则有效。

setup.cfg 文件位于项目的根目录中。格式是标准的 Windows 选项文件，具有括号内的节名。节名与它们配置的命令相同。

在这种情况下，命令名是 easy_install，选项名是 find-links，值是 thirdparty。这可以通过手动添加，或通过 Setuptools 本身：$ python setup.py setopt --command easy_install --option find_links**➥**

--set-value thirdparty

running setopt

写入 setup.cfg

$ cat setup.cfg

[easy_install]

find_links = thirdparty

文件可以手动编辑，但使用 Setuptools 有优势。Setuptools 将属性设置合并到现有的 setup.cfg 中，因此手动或脚本设置的现有设置保持不变。

该文件应放在版本控制下并签入。开发人员可能需要不时进行临时自定义，但这些不应签入。如果此类修改被签入，则通常会被持续构建系统（下一章的主题）捕获。

**引导 Setuptools**

你已经投入了大量精力来轻松且可重复地设置新的开发环境。然而，有一个小问题：当项目同步到完全干净的 Python 安装时，在运行你的构建脚本 setup.py 之前，必须使用 ez_setup.py 安装 Setuptools。

幸运的是，Setuptools 提供了一种绕过此问题的方法。将 ez_setup.py 程序复制到项目的顶层目录中，并在 setup.py 的最顶部添加以下行：

from ez_setup import use_setuptools

use_setuptools(version='0.6c7')

9810ch04.qxd 5/19/08 4:51 PM Page 98

C H A P T E R 4 **■** 设置工具：驯服你的代码

**98**

在此阶段，运行 setup.py 将下载并安装 Setuptools（如果尚未安装）。你仍然依赖于网络连接，但你也可以解决这个问题。如果 ez_setup.py 在当前目录中找到 Setuptools egg，则它将从中安装。

将 Setuptools egg 从 site-packages 复制到顶层项目目录就足够了：

$ cp -rp ~/Library/Python/2.5/site-packages/setuptools-0.6c7-py2.5.egg

确实可以通过删除 site-packages 中的所有内容，然后运行 python setup.py install 来测试整个过程。实际上，下一章的构建系统将执行此操作。第一次运行后，顶层目录应类似于以下内容：$ ls -lF

drwxr-xr-x 4 jeff jeff 136 Nov 7 13:51 build/

drwxr-xr-x 3 jeff jeff 102 Nov 7 13:51 dist/

-rw-r--r-- 1 jeff jeff 8960 Oct 27 23:20 ez_setup.py

-rw-r--r-- 1 jeff jeff 9189 Nov 7 13:50 ez_setup.pyc

-rw-r--r-- 1 jeff jeff 40 Nov 8 23:05 setup.cfg

-rw-r--r-- 1 jeff jeff 1201 Nov 8 22:56 setup.py

-rw-r--r-- 1 jeff jeff 322831 Oct 27 23:40 setuptools-0.6c7-**➥**

py2.5.egg

drwxr-xr-x 5 jeff jeff 170 Nov 7 13:51 src/

drwxr-xr-x 4 jeff jeff 136 Nov 8 13:34 thirdparty/

**颠覆 Subversion：不应该版本化的内容**

**版本化**

构建已创建目录和文件，这些目录和文件不应由 Subversion 管理。构建和 dist 目录包含由 Setuptools 生成的临时构建工件。这些可以在任何时候重新生成。开发人员期望自定义 setup.cfg，并且他们的个人更改不应签入。文件中的必需值无论如何都是由 setup.py 生成的。

这些文件由 svn status 报告。它们可以忽略，但它们会弄乱输出，而弄乱的输出很难理解。编译的 Python 文件也被报告。svn status 使用 ? 前缀这些未版本化的文件。

$ svn status

**?**

**build**

**?**

**dist**

?

ez_setup.py

**?**

**ez_setup.pyc**

?

setuptools-0.6c7-py2.5.egg

?

setup.py

?

setup.cfg

9810ch04.qxd 5/19/08 3:59 PM Page 99

C H A P T E R 4 **■** 设置工具：驯服你的代码

**99**

?

thirdparty/docutils-0.4.tar.gz

?

configure.py

...

在 CVS 中，这些可以通过 .cvsignore 文件忽略。Subversion 不使用文件来跟踪此信息。其系统基于一个更通用的机制，称为 *属性*。属性将元数据与文件和目录关联。元数据由键/值对组成。在这种情况下，元数据键是 svn:ignore，值是按换行符分隔的模式列表。

换行符使设置属性变得复杂。从命令行设置多个 svn:ignore 值的最清晰方法是使用临时文件。在此示例中，它是 /tmp/，它有以下三行：

build

dist

*.pyc

然后使用 svn propset 设置 svn:ignore 属性，并将文件通过 -F 选项馈入 svn propset。最后，删除临时文件 /tmp/ignore.txt。

$ svn proplist .

$ svn propset svn:ignore -F /tmp/ignore.txt .

$ rm /tmp/ignore.txt

$ svn status

**M**

**.**

?

ez_setup.py

?

setuptools-0.6c7-py2.5.egg

?

setup.py

?

thirdparty/docutils-0.4.tar.gz

...

$ svn status --no-ignore

I

build

I

dist

I

ez_setup.pyc

svn:ignore 列表附加到顶级项目目录。属性更改必须像任何其他文件修改一样提交。由于更改在源代码管理中，因此它们会影响所有其他开发人员。当其他开发人员使用 svn update 更新他们的工作副本时，build、dist 和 *.pyc 文件将消失在 Subversion 的报告中：$ svn commit -m "将 build、dist 和 *.pyc 添加到 svn:ignore" .

发送 .

提交修订版 16。

![Image 52](img/index-124_1.jpg)

9810ch04.qxd 5/19/08 3:59 PM Page 100

C H A P T E R 4 **■** 设置工具：驯服你的代码

**100**

**使用 Eclipse 的简单方法**

可以使用 Eclipse 和 Subversive 进行相同的更改。在 Package Explorer 中突出显示要忽略的文件或目录，然后弹出上下文菜单。Team **➤**

“添加到 svn:ignore”被选中，并弹出图 4-1 所示的窗口。

**图 4-1**。 *将文件添加到 svn:ignore*

选定的单选按钮“按名称选择资源”是所需的选择，因为它选择文件的完整名称。然后您可以单击“确定”将选定的文件添加到 svn:ignore。如果您选择了文件 ez_setup.pyc，则“通配符扩展名”选项将添加模式 *.pyc 到 svn:ignore，而“自定义模式”选项将添加在文本框中指定的模式。

Subversive 将每个新设置与先前的设置合并


