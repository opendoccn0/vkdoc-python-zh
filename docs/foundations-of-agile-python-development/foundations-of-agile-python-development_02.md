# 包结构

packages=find_packages('src'),
package_dir={'':'src'},

)

一个最简单的 setup.py 必须包含足够的信息来创建一个 egg 文件。这包括 egg 文件的名字、版本、包含在 egg 文件中的包，以及包含这些包的目录。

name 属性应该是唯一的，并且能够清楚地标识你的项目。它不应该包含空格。在这个例子中，它是 RSReader。

version 属性用于标记生成的包。版本不是一个不透明的数字。

Setuptools 会尽力去解释它，并且做得相当不错，使用它来区分同一包的不同版本。在从远程仓库安装时，它通过版本号来确定最新的 egg 文件；在安装依赖项时，它使用版本号来定位兼容的 egg 文件。代码甚至可以请求导入特定版本的包。

9810ch04.qxd 5/19/08 3:59 PM Page 88

**88**

第 4 章 **■** SETUPTOOLS：驯服你的代码

一般来说，版本号分为开发和发布。5.6 和 0.1 都被认为是基础版本。它们是给定版本的最早发布的构建版本。基础版本按照顺序排列，并且按照你预期的顺序排列。版本 5.6 晚于版本 1.1.3，版本 1.1.3 晚于版本 0.2。

版本 5.6a 是 5.6 的开发版本，它早于基础版本。5.6p1 是比 5.6 更晚的发布版本。一般来说，基础版本后面跟着一个从 *a* 到 *e* 的字符串被认为是开发版本。基础版本后面跟着以 *f*（代表 *final*）或更高开头的字符串被认为是比基础版本更晚的发布版本。例外是像 5.6rc4 这样的版本，它被认为与 5.6c4 相同。

还有一个注意事项：破折号后面的附加版本号被认为是开发版本。也就是说，5.6-r33 被认为比 5.6 更早。这个方案通常用于版本控制的开发。Setuptools 的启发式算法相当不错，你必须付出很大的努力才能制作出一个它无法合理解释的版本。

packages 指令列出了要添加的包。它命名了包，但它并不确定它们在目录结构中的位置。可以显式指定包路径，但每次添加、删除或更改不同版本时，都需要更新这些值。像所有手动过程一样，这容易出错。使用 find_packages 函数消除了手动步骤。

find_packages 在一组目录中搜索，寻找包。它通过它们根目录中的 __init__.py 文件来识别它们。默认情况下，它在这些项目的顶层搜索这些文件，但对于 RSReader 来说，这是不合适的，因为包位于 src 子目录中。find_packages 需要知道这一点，因此 find_packages('src')。你可以在一个项目中包含任意多的包目录，但我尽量将它们保持在绝对最小。我将顶层保留为构建工具文件——添加源目录会在顶层造成混乱，而几乎没有好处。

find_packages 函数还接受一个排除文件列表。这个列表通过关键字参数 exclude 指定。它由特定名称和正则表达式的组合组成。目前，没有排除任何内容，但这个特性将在第 8 章设置单元测试时使用。

package_dir 指令将包名称映射到目录。映射通过字典指定。键是包名称，值是相对于项目顶层目录指定的目录。所有 Python 包的根都是用空字符串 ("") 指定的；在这个项目中，它位于目录 src 中。

**构建项目**

简单的 setup.py 足以构建项目。构建项目会在顶层创建一个名为 build 的工作目录。完成的构建工件放置在这里。

$ python ./setup.py build

running build

running build_py

creating build

creating build/lib

creating build/lib/rsreader

9810ch04.qxd 5/19/08 3:59 PM Page 89

第 4 章 **■** SETUPTOOLS：驯服你的代码

**89**

要更容易地解释构建输出，你需要了解 Setuptools 和 Distutils 的结构。命令 build 作为 Setuptools 中的一个模块实现。setup 函数定位命令，然后执行它。所有命令都可以直接从 setup.py 运行，但许多可以通过其他 Setuptools 命令调用，这里就是这样做的。

当 Setuptools 执行一个命令时，它会打印消息 running command_name。输出显示 build 命令调用 build_py。build_py 知道如何构建纯 Python 包。还有一个名为 build_ext 的另一个构建模块，它知道如何构建 Python 扩展，但在这个例子中没有构建扩展，所以 build_ext 没有被调用。

随后的输出来自 build_py。你可以看到它创建了 build、build/lib 和 build/lib/rsreader 目录。你还可以看到它将文件 __init__.py 和 app.py 复制到适当的目的地。

到此为止，项目已构建，但它对整个系统来说不可用。要安装包，你运行 python setup.py install。这会将 rsreader 安装到本章前面配置的本地 site-packages 目录中。

$ python setup.py install

running install

running bdist_egg

running egg_info

creating src/RSReader.egg-info

writing src/RSReader.egg-info/PKG-INFO

writing top-level names to src/RSReader.egg-info/top_level.txt

writing dependency_links to src/RSReader.egg-info/dependency_links.txt writing manifest file 'src/RSReader.egg-info/SOURCES.txt'

writing manifest file 'src/RSReader.egg-info/SOURCES.txt'

installing library code to build/bdist.macosx-10.3-fat/egg

running install_lib

running build_py

creating build

creating build/lib

creating build/lib/rsreader

copying src/rsreader/__init__.py -> build/lib/rsreader

copying src/rsreader/app.py -> build/lib/rsreader

creating build/bdist.macosx-10.3-fat

creating build/bdist.macosx-10.3-fat/egg

creating build/bdist.macosx-10.3-fat/egg/rsreader

9810ch04.qxd 5/19/08 3:59 PM Page 90

第 4 章 **■** SETUPTOOLS：驯服你的代码

copying build/lib/rsreader/__init__.py -> build/bdist.macosx-10.3-fat/egg/rsreader copying build/lib/rsreader/app.py -> build/bdist.macosx-10.3-fat/egg/rsreader byte-compiling build/bdist.macosx-10.3-fat/egg/rsreader/__init__.py to __init__.pyc byte-compiling build/bdist.macosx-10.3-fat/egg/rsreader/app.py to app.pyc creating build/bdist.macosx-10.3-fat/egg/EGG-INFO

copying src/RSReader.egg-info/PKG-INFO -> build/bdist.macosx-10.3-fat/egg/**➥**

EGG-INFO

copying src/RSReader.egg-info/SOURCES.txt -> build/bdist.macosx-10.3-fat/egg/**➥**

EGG-INFO

copying src/RSReader.egg-info/dependency_links.txt -> build/bdist.macosx-10.3-fat/**➥**

egg/EGG-INFO

copying src/RSReader.egg-info/top_level.txt -> build/bdist.macosx-10.3-fat/egg/**➥**

EGG-INFO

zip_safe flag not set; analyzing archive contents...

creating dist

creating 'dist/RSReader-0.1-py2.5.egg' and adding 'build/bdist.macosx-10.3-fat/**➥**

egg' to it

removing 'build/bdist.macosx-10.3-fat/egg' (and everything under it)

Processing RSReader-0.1-py2.5.egg

Copying RSReader-0.1-py2.5.egg to /Users/jeff/Library/Python/2.5/site-packages Adding RSReader 0.1 to easy-install.pth file

Installed /Users/jeff/Library/Python/2.5/site-packages/RSReader-0.1-py2.5.egg Processing dependencies for RSReader==0.1

Finished processing dependencies for RSReader==0.1

你可以看到 install 调用了四个命令：bdist_egg、egg_info、install_lib 和 build_py：

**running install**

**running bdist_egg**

**running egg_info**

creating src/RSReader.egg-info

...

installing library code to build/bdist.macosx-10.3-fat/egg

**running install_lib**

**running build_py**

creating build

...

install 使用 bdist_egg 为包生成二进制分发。bdist_egg 调用 egg_info 和 install_lib。后者反过来调用 build_py 生成要捆绑和安装的新包版本。

egg_info 生成 egg 的描述。egg_info 生成的文件包括依赖项列表和列出 egg 中所有文件的清单。install_lib 将 build_py 的产物复制到一个组装区域，然后由 bdist_egg 将它们打包。最后，egg 被移动到适当的位置。

9810ch04.qxd 5/19/08 3:59 PM Page 91

第 4 章 **■** SETUPTOOLS：驯服你的代码

**91**

当过程完成后，你会在顶层留下一个新的 dist 目录。它包含新构建的 egg 文件以及任何先前构建的版本。

每个步骤都可以从命令行调用，并且可以独立配置。这是通过一个名为 setup.cfg 的文件完成的。在本章的后面部分，这个文件将用于修改安装位置。

**安装可执行文件**

RSReader 应用程序已安装到 site-packages。可以使用 Python 的 -m 选项执行它，就像上一节中那样。你想要的是一个可执行文件。可执行文件在 setup.py 中通过 entry_points 指定，它还可以指定插件的 rendezvous 点。

entry_points 属性描述了入口点。它是一个列表的字典。键表示入口点的类型，值命名入口点并将它们映射到每个 Python 函数。可执行文件用 console_scripts 和 gui_scripts 键表示。

setup.py 现在看起来像这样：

from setuptools import setup, find_packages

setup(



