# 2. 从操作符和附加组件开始

在本章中，您将从零开始构建您的第一个附加组件。我们将涵盖从寻找灵感、制定设计到编写操作符并将它们组装成附加组件的各个方面。到本章结束时，您将创建一个包含自定义 UI 面板的简单附加组件。

本章的第一部分将向您展示如何从高层次上制定附加组件设计，并解释如何使用 Python 自动化您手动执行的任务。本章的第二部分将逐步引导您构建您的第一个附加组件。我们将从 Blender 操作符的基本结构开始，这是一个执行基本工作单元的 Python 类，然后介绍如何使用一个或多个操作符来组合附加组件。我们将继续讨论不同类型的附加组件用户界面及其实现方式。最后，我们将总结如何为发布准备附加组件。

## 制定自动化任务的计划

从用户的角度来看，附加组件大致分为两类：辅助工具和生成工具。*辅助工具*通过为您执行日常或重复性任务或自动化手工难以正确完成的任务来使生活变得更轻松。*生成工具*可以从输入数据中独立创建部分或完整的资产，无论是否有用户配置的参数——例如，从现有模型中创建骨架或从照片中创建纹理。

观察您自己的或另一位艺术家的工作流程，寻找那些往往重复且具有可预测输入的任务，是产生设计新工具灵感的好方法。一旦出现模式，请考虑如何使用 Python 运算符重现您手动执行的动作（参见第 1 章“找到与命令对应的脚本函数”部分）。尝试将参数或设置与动作本身分开。例如，如果当前任务是将网格缩放到其大小的 80%，则*缩放*是动作，而 80%是*参数*。这一步骤将帮助您决定哪些设置应该使您的附加组件用户可配置。

以下是高层次的附加组件构建方法的总结：

1.  考虑您手动执行任务时经历的步骤序列。

2.  查找与这些步骤对应的 Blender Python API 函数或变量。

3.  通过在内置 Python 控制台中调用这些函数或将值分配给这些变量进行实验，使用一组示例参数。

4.  考虑不同参数值如何改变任务的结果，并考虑您希望附加组件用户能够更改哪些参数。

5.  根据步骤 3 和 4 中绘制的草图实现附加组件。

6.  运行、调试并确认附加组件具有所需的行为并产生正确的结果。

## 访问附加组件

我们将从附加组件的类型概述开始，包括如何安装/卸载和启用/禁用它们，如何定位实现附加组件的源文件，以及组成附加组件的一般文件类型。

### 传统附加组件与扩展附加组件

我们将 Blender 4.2 之前的附加组件称为传统附加组件，这包括可以在*编辑* ➤ *首选项...* ➤ *附加组件*下启用的内置附加组件，以及由第三方或用户自己实现的附加组件，这些附加组件可以从`*.zip`文件本地安装。

Blender 4.2 引入了扩展，包括最终用户可以从在线存储库安装的附加组件和主题（尽管也可以从用户磁盘上的本地存储库或 zip 文件中安装它们）。

传统附加组件和扩展附加组件在它们的元数据编写方式上有所不同。传统附加组件在`__init__.py`中有一个`bl_info`结构，包含其 id、版本、名称、描述等，而扩展附加组件将此类数据存储在`blender_manifest.toml`文件中。此外，扩展存储库必须托管一个*.JSON 文件，该文件根据其`blender_manifest.toml`文件列出所有可用的包。

在本章的后面部分，我们将探讨如何为传统附加组件编写`bl_info`结构，并将其转换为扩展的`blender_manifest.toml`文件。

### 启用内置传统附加组件

您可以在*编辑* ➤ *首选项...* ➤ *附加组件*下找到与您的 Blender 版本一起提供的传统附加组件，如图 2-1 所示。要启用（禁用）附加组件，只需勾选（取消勾选）其复选框。您还可以通过单击附加组件复选框前面的尖括号来展开其列表，以找到附加组件的在线文档链接和卸载按钮。

![](img/636976_1_En_2_Fig1_HTML.jpg)

Blender 首选项窗口显示附加组件部分。列出了三个附加组件：“BioVision 运动捕捉（BVH）格式”、“FBX 格式”和“gITF 2.0 格式”，每个都有启用复选框。在 BVH 格式下展开“Cycles 渲染引擎”选项。FBX 格式部分包括到“docs.blender.org”的网站链接以及反馈选项、类型、维护者姓名和版本号 5.12.4 等详细信息。界面包括左侧侧边栏上的导航选项，如界面、视口和主题。

图 2-1

您可以在*编辑* ➤ *首选项...* ➤ *附加组件*下找到内置的传统附加组件。（1）单击尖括号以展开附加组件列表以获取更多信息。（2）每个附加组件的列表都包括其在线文档的链接。尽管按钮上只写着“[docs.blender.org](http://docs.blender.org)”，但它实际上会将您带到当前 Blender 版本手册中特定于附加组件的页面。（3）要启用附加组件，只需勾选其复选框

### 安装扩展

您可以在*编辑* ➤ *首选项...* ➤ *获取扩展*下找到扩展，如图 2-2 所示。使用顶部的下拉菜单过滤显示的扩展类型（是附加组件还是主题）。安装的扩展首先列出，然后是根据右上角的下拉菜单下配置的存储库提供的可安装扩展列出。您可以通过展开安装列表中的条目，然后单击右上角的“v”，在菜单中单击卸载选项来卸载扩展。

![](img/636976_1_En_2_Fig2_HTML.jpg)

该图像显示 Blender 首选项窗口聚焦于“获取扩展”部分。界面显示已安装和可用的扩展列表。“Barrel PCG Demo”扩展突出显示，显示有关网站链接到“github.com”、维护者“Isabel Lupiani”、版本“1.0.0”和许可信息等详细信息。下拉菜单提供“查看详细信息”、“访问网站”或“卸载”等选项。左侧侧边栏包括导航选项，如界面、视口和灯光。“可用”部分列出了“Passpartout Slider”和“Node Pie”等扩展，每个都有“安装”按钮。

图 2-2

您可以在*编辑* ➤ *首选项...* ➤ *获取扩展*下安装扩展。（1）选择附加组件以过滤显示的扩展类型。（2）单击“存储库”下拉菜单以编辑用于填充可用扩展列表的存储库列表。（3）已安装扩展的列表。要卸载扩展，请单击扩展列表中右上角的“v”，然后单击菜单中的卸载选项。（4）可用扩展的列表。单击（6）安装按钮以安装扩展

注意

如果您通过*编辑* ➤ *首选项...* ➤ *获取扩展*安装扩展附加组件，它也会在*编辑* ➤ *首选项...* ➤ *附加组件*下显示。但是，您只能从*编辑* ➤ *首选项...* ➤ *获取扩展*卸载它。

## 检查附加组件源文件

学习编写脚本的最佳方法之一是研究现有的附加组件，通过拆解其源文件并逐部分检查代码，特别是如果您已经熟悉附加组件的行为。

传统附加组件和扩展附加组件的源文件结构相同，除了它们的元数据。此外，许多声誉良好且流行的附加组件在编写时尚未转换为扩展；因此，熟悉这两种类型的附加组件都很有价值。

### 在 Blender 安装下定位内置遗留插件源文件

我们将从定位在 *编辑* ➤ *首选项...* ➤ *插件* 下列出的插件的源文件（`*.py`）开始。让我们称您安装 Blender 的目录为 `<Blender dir>`。例如，如果您是 Windows 用户，并将 Blender 4.2 安装到默认目录，您的 `<Blender dir>` 将是一个类似以下路径：

```
C:\Program Files\Blender Foundation\Blender 4.2
```

然后您可以在以下位置找到插件源文件：

```
C:\Program Files\Blender Foundation\Blender 4.2\4.2\scripts\addons_core
```

换句话说，插件源文件将位于文件夹

```
\\scripts\addons_core
```

### 遗留插件包的结构

让我们以 Blender 附带的一个遗留插件为例，即 *VR 场景检查*。其源文件位于 `<Blender dir>\<Blender version>\scripts\addons_core\viewport_vr_preview` 文件夹中，如图 2-3 所示。您会注意到，在 *编辑* ➤ *首选项...* ➤ *插件* 下的插件名称 *VR 场景检查* 是一个面向人类友好的名称，这并不一定与插件的 Python 包名（也是其文件夹的名称）相匹配。

跨越多个文件的 Python 代码组织成 *包* 和 *模块* 的层次结构。您可以直观地认为包是一个包含 `__init__.py` 文件作为其入口点的文件夹，以及（可选的）其他 *.py 文件，这些文件实现了包使用的模块，每个 *.py 文件对应于同名模块。

注意

一般来说，`__init__.py` 文件用于标记目录包含 Python 包。这在您使用 Blender Python 或 Python 本身（在 Blender 之外）时都是正确的。

在 *viewport_vr_preview* 的情况下，其包是一级的，包含一个文件夹，该文件夹包含一个 `__init__.py` 文件以及其他实现其模块的 `*.py` 文件，如下所示：

```
# viewport_vr_preview

```
viewport_vr_preview          (顶级文件夹名称和 Python 包名称)
↪  __init__.py                      (包的入口点)
↪  action_map.py                  (实现名为 action_map 的模块)
↪ action_map_io.py           (实现名为 action_map_io 的模块)
↪  ...
```

![](img/636976_1_En_2_Fig3_HTML.jpg)

文件资源管理器窗口显示 Blender 4.2 目录中 "viewport_vr_preview" 文件夹的内容。该文件夹包含一个 "configs" 子文件夹和几个 Python 源文件，包括 `__init__.py`、`action_map.py`、`action_map_io.py`、`defaults.py`、`gui.py`、`operators.py`、`properties.py` 和 `versioning.py`，文件大小从 2 KB 到 75 KB 不等。这些文件的日期为 2024 年 6 月 5 日。

图 2-3

内置遗留插件 VR 场景检查的源文件。插件的 Python 包名为 `viewport_vr_preview`，这也与其包含 `__init__.py` 文件的文件夹名称相匹配。

在以下情况下

大多数跨越多个 `*.py` 文件的插件都是以这种方式打包的，其中 `__init__.py` 包含插件的主要结构，它反过来又引用了位于同一文件夹中的其他 `*.py` 文件中定义的操作符和函数。（尽管后者是可选的，但 `__init__.py` 也可以独立实现整个插件，而不引用其他 `*.py` 文件。）

除了包含主要结构并作为插件的入口点外，`__init__.py` 还将包含用于将插件注册/注销到 Blender 以及初始化和销毁插件使用的 `bpy.Scene` 变量的代码。

为了构建更复杂的插件，您可以使用多层嵌套包，每个级别都有一个 `__init__.py`，如下所示：

```
package
↪  __init__.py
↪  module_1.py
↪  ...
↪  sub-package_1
↪  ↪  __init__.py
↪  ↪  module_1_1.py
↪  ↪  ...
```

内置插件 *编辑* ➤ *首选项...* ➤ *插件* ➤ *glTF 2.0 格式* 是一个使用嵌套 Python 包的插件的例子，其顶级包为 `io_scene_gltf2`，每个子包都有一个 `__init__.py`。您可以在以下目录中找到 `io_scene_gltf2` 的源文件：

```
\\scripts\addons_core\io_scene_gltf2
```

随着我们完成本章，我们将更详细地研究构成插件的 `*.py` 文件的内部工作原理。

## 在磁盘上定位扩展插件源文件

让我们看看从 [extensions.​blender.​org](http://extensions.blender.org) 安装的插件，看看我们如何在磁盘上定位其源文件。为了演示，我已经将扩展 *GeoNode Shape Keys* 安装到默认目录。安装后，我可以在 *编辑* ➤ *首选项...* ➤ *获取扩展* ➤ *已安装* 下找到该插件，如图 2-4 所示。如果单击扩展名称旁边的 “>”，我可以展开其列表以显示 “路径”，这告诉我扩展在磁盘上的安装位置：

```
C:\Users\\AppData\Roaming\  ↩︎
Blender Foundation\Blender\  ↩︎
\extensions\blender_org\geonode_shapekeys
```

在这个目录下，我将找到 *GeoNode Shape Keys* 的源文件，如图 2-5 所示，它包含一个 `__init__.py` 文件和其他 `*.py` 文件，以及一个 `blender_manifest.toml` 文件，它取代了遗留插件中的 `bl_info`。文件夹名称 `geonode_shapekeys` 与扩展的 Python 包名称相匹配。

![](img/636976_1_En_2_Fig5_HTML.jpg)

文件资源管理器窗口显示 Blender 4.2 扩展目录中 "geonode_shapekeys" 文件夹的内容。列表包括一个名为 "__pycache__" 的文件夹和几个文件：`__init__.py`（Python 源文件，2 KB）、`blender_manifest.toml`（Toml 源文件，1 KB）、`geonodes.blend`（Blender 4.2，1,421 KB）、`operators.py`（Python 源文件，22 KB）、`prefs.py`（Python 源文件，3 KB）、`props.py`（Python 源文件，3 KB）、`README.md`（Markdown 源文件，3 KB）和 `ui.py`（Python 源文件，4 KB）。突出显示了 `blender_manifest.toml` 文件。

图 2-5

GeoNode Shape Keys 扩展的源文件，位于名为 `geonode_shapekeys` 的目录中，与它的 Python 包名称相匹配。请注意，该包包含一个 `blender_manifest.toml` 文件

![](img/636976_1_En_2_Fig4_HTML.jpg)

该图像显示 Blender 首选项窗口聚焦于 "获取扩展" 部分。已选择 "GeoNode Shape Keys" 扩展，显示有关网站（extensions.blender.org）、维护者（Demeter Dzadik）、版本（1.0.0）、大小（215.6KB）和许可证（GNU 通用公共许可证 v2.0 或更高版本）的详细信息。突出显示了存储库路径：`C:\Users\isabel\AppData\Roaming\Blender Foundation\Blender\4.2\extensions\blender_org\geonode_shapekeys`。界面还包括其他扩展，如 "Passpartout Slider" 和 "Node Pie"。

图 2-4

定位已安装扩展的源文件路径。转到 *编辑* ➤ *首选项...* ➤ *获取扩展*。在顶部 "已安装" 部分找到插件。（1）单击扩展名称旁边的 “>” 以展开其列表。（2）插件源文件的路径是列表中的最后一个条目

提示

要更改从存储库安装的扩展在磁盘上的目录，请转到 *编辑* ➤ *首选项...* ➤ *获取扩展*。展开右上角的 "存储库" 下拉菜单，单击要修改安装路径的存储库，然后转到底部的 "高级" 部分，以更改目录。

## 模板文件

学习 Python 脚本编写的另一个优秀资源是 Blender 内置的模板文件。在脚本工作区的文本编辑器下，点击 *模板* ➤ *Python* 以显示所有可用的脚本模板列表。这些模板涵盖了脚本开发的几个不同领域，包括各种 UI（用户界面）元素、文件输入/输出、模式操作员、网格编辑、游戏逻辑等。每个模板文件都是一个可运行的示例脚本，执行一个简单的任务。

例如，如果您点击 *模板* ➤ *Python* ➤ *操作文件导入* 将模板文件 `operator_file_import.py` 载入文本编辑器，并点击 *运行脚本* 按钮，它将打开一个文件导入对话框。如您所见，模板本身并没有做什么，但这没关系——因为它不是作为一个完整的插件，而是展示如何将文件输入作为脚本的一部分来使用。

探索模板的一个好方法是打开一个模板，运行它，观察输出（如果有），修改脚本的部分，然后再次运行以查看其行为是否如预期调整。如果您对插件或脚本有一个特定的想法，您也可以使用相关的模板文件作为起点。

您可以在以下目录下找到模板源文件：

```
\\scripts\templates_py
```

一旦您对脚本编写更加熟悉，您就可以创建并复制自己的 `*.py` 模板文件到这个目录，并在模板 ➤ Python 下使其在文本编辑器中可访问，与内置模板文件并列。

## Blender API 内置模块概述

在深入了解操作符和插件之前，让我们看看一些最常用的 API 模块及其功能。您将使用的功能大多在模块 `bpy`（您可能已经猜到，它代表 Blender Python！）中。在您的脚本中导入 `bpy` 将使您能够访问 `bpy` 下的所有子模块。

`bpy.ops` 子模块包含大多数内置操作符。操作符是 Blender 中执行小单元工作的工具，例如连接两个边环、按因子缩放对象等。`bpy.ops` 子模块进一步分为更多模块，例如包含网格编辑相关操作符的 `bpy.ops.mesh`，提供操纵骨架的操作符的 `bpy.ops.armature` 等。

`bpy.context` 模块提供对当前上下文的访问。Blender 中的上下文包含有关场景、对象、屏幕空间以及与鼠标光标当前悬停的 Blender 区域相关的工具设置的信息，例如 3D 视口、UV/图像编辑器等。一些操作符只能在某些上下文中工作。
```

`bpy.data` 模块使您能够访问当前 `*.blend` 文件中包含的所有数据，包括纹理（`bpy.data.textures`）、材质（`bpy.data.materials`）、网格（`bpy.data.meshes`）、图像（`bpy.data.images`）等。您可以通过使用 Python 控制台中的自动完成功能（在提示符中键入 `bpy.data.`，然后按 Console ➤ 自动完成）或查找 Blender API 文档中的 `bpy.data` 模块来查看通过 `bpy.data` 可访问的数据类型的完整列表。

随着我们继续阅读本书，我们将了解其他几个 API 模块。

### 操作符的基本结构

让我们拆解一个内置模板文件来研究操作符的基本结构。打开一个默认启动 `.blend` 文件，然后在文本编辑器的模板 ➤ Python 菜单中打开操作符简单模板文件。

如果您正在使用 Windows 并且没有打开系统控制台窗口，请使用 Window ➤ 切换系统控制台来调用一个。如果您在 Linux 或 OSX 上，您必须从打开的终端窗口启动 Blender。

我们首先运行脚本，找出它做了什么。在文本编辑器的顶部点击 *运行脚本* 按钮。在 3D 视口中似乎没有发生任何事情。然而，如果您查看系统控制台，您会注意到一些类似以下的消息已被打印出来：

脚本列出了当前场景中的对象及其在内存中的地址（上面以“0x”开头的字符串）。内存地址在您的系统上可能看起来不同。

现在您知道了操作符做了什么，让我们回到脚本 `operator_simple.py`，看看它是如何实现的。首先，您会注意到文件顶部通过以下行导入了模块 `bpy`：

```python
import bpy
```

让我们看看 `class SimpleOperator`，它部分复制在以下代码片段中。这是脚本负责操作符行为的部分。

```python
class SimpleOperator(bpy.types.Operator):
    """Tooltip"""
    bl_idname = "object.simple_operator"
    bl_label = "Simple Object Operator"
```

`SimpleOperator` 类从基类 `bpy.types.Operator` 继承。每个操作符都从 `bpy.types.Operator` 继承，这是一个内置的 Blender API 类型，它定义了所有操作符必须提供以正常工作的一组常见方法和数据。如果操作符的功能依赖于它们，它们可以继承额外的 `bpy` 类型。

除了定义其行为外，操作符的类还指定了操作符在菜单和工具提示中的外观以及（可选）操作符运行的上下文。注意，类内部的第一行是一个以三个双引号开始的注释。此注释定义了当您将鼠标悬停在操作符的菜单条目或 UI 元素（例如其按钮）上时显示的文本。

`bl_idname` 属性存储您用于在内部唯一标识操作符的名称。例如，如果您通过将几个操作符组合成按钮组来制作插件，您将使用 `bl_idname` 来控制哪个按钮调用哪个操作符。`bl_label` 属性指定在菜单或用于访问操作符的 UI 元素上显示的名称。例如，如果您创建一个每次按下都运行操作符的按钮，`bl_label` 将是按钮上显示的文本，除非指定了其他内容。请注意，`bl_label` 在不同的操作符之间不需要是唯一的。

您可以在 3D 视口内部打开搜索框并输入“simple”，通过名称查找 `SimpleOperator`。您应该看到“Simple Object Operator”这个名字出现，这与分配给它的 `bl_label` 的值相匹配。尝试将不同的字符串分配给 `bl_label`，点击 *运行脚本* 按钮，然后再次在搜索框中查找操作符——这次您应该看到条目出现，匹配您刚刚更改的 `bl_label` 字符串。

提示

回想一下，在第 1 章节中，您学习了您可以通过 *编辑* ➤ *首选项...* ➤ *键盘映射* 来配置调用上下文相关搜索框的键映射。

接下来，在 `operator_simple.py` 中向下滚动并查看 `SimpleOperator` 的 `poll` 方法，如下所示：

```python
@classmethod
def poll(cls, context):
    return context.active_object is not None
```

`poll` 方法是从 `bpy.types.Operator` 派生出来的，用于确定操作符运行所需的条件是否满足。如果条件满足，`poll` 应返回 `True`，否则返回 `False`。`poll` 也被 Blender 用于确定是否启用或禁用（灰色显示）操作符在菜单中。如果你在你的操作符类中省略了 `poll` 方法，Blender 将允许你的操作符始终运行。

`SimpleOperator` 的 `poll` 方法检查当前上下文（例如 3D 视口）是否有有效的活动对象。如果没有，`SimpleOperator` 将被禁用，并且直到你添加一个新对象，它都不会出现在搜索框中。

如果你在 `operator_simple.py` 中向下滚动一点，你会找到 `SimpleOperator` 类的 `execute` 方法，如下所示：

```python
def execute(self, context):
    main(context)
    return {'FINISHED'}
```

`execute` 方法是操作符执行大部分工作的地方。像 `poll` 一样，它也是从 `bpy.types.Operator` 继承而来的，并且可以被重写。由于 `SimpleOperator` 将场景对象的名称打印到系统控制台，你可能会合理地期望它的 `execute` 方法只是这样做——在这个例子中，任务通过调用 `main(context)` 转委托给 `main` 方法，而 `main` 方法通过 `for` 循环打印场景对象（`main` 方法，如下一节所示，位于 `operator_simple.py` 的顶部附近）。

请注意，`execute` 返回一个包含字符串 `'FINISHED'` 的集合，以让 Blender 知道脚本已成功运行。对于 Blender 操作符来说，返回一个包含字符串的集合，以指示执行结束时的状态，是一种惯例，例如 `{'FINISHED'}`（成功）、`{'RUNNING_MODAL'}`（保持操作符运行）、`{'CANCELED'}`（未采取行动）、`{'PASS_THROUGH'}`（事件传递到 Blender 的其他部分）和 `{'INTERFACE'}`（将事件作为接口处理，例如显示弹出菜单）。

注意

如果你有一个模态操作符，它在用户按下某个键时执行某些操作，并且你希望 Blender 的其他部分也能收到相同的按键通知，你会使用 `PASS_THROUGH`。否则，你的操作符将“捕获”按键，防止 Blender 的其他部分接收到它。例如，如果你在用户按下“K”键时显示消息，你仍然希望 Knife 工具在编辑模式下被触发，你会使用 `PASS_THROUGH`。

在 `operator_simple.py` 中接下来要看到的前两个方法是 `register` 和 `unregister`，如下面的代码片段所示。`register` 调用内置方法 `bpy.utils.register_class` 将 `SimpleOperator` 类注册到 Blender 中，并使其作为操作符对用户可用，而 `unregister` 则执行相反的操作。

在 Blender 4.2 版本的 `operator_simple.py` 中，`register` 和 `unregister` 还会将 `SimpleOperator` 添加到对象模式的对象菜单的末尾。由于将操作符添加到菜单相当复杂，我将把讨论推迟到下一节。

```python
def register():
    bpy.utils.register_class(SimpleOperator)
    bpy.types.VIEW3D_MT_object.append(menu_func)

def unregister():
    bpy.utils.unregister_class(SimpleOperator)
    bpy.types.VIEW3D_MT_object.remove(menu_func)
```

`register` 方法通常负责任何一次性的、与安装相关的设置，以确保插件或操作符正常工作。根据插件或操作符的不同，这可能包括将各种组件注册到 Blender 中，将内容插入菜单中等。当你通过 *编辑* ➤ *首选项...* 菜单启用插件时，Blender 会自动查找并调用该插件脚本文件中的 `register` 方法。同样，当插件被禁用（或卸载）时，Blender 会调用插件脚本中的 `unregister` 方法来撤销 `register` 所做的所有操作。

警告

`register` 和 `unregister` 是 Blender 将直接调用的你的操作符中的唯一两个方法。

最后，`operator_simple.py` 中的最后一块代码是为了测试目的提供的，这样你就可以从文本编辑器中运行脚本并注册操作符。这是为了解决 `operator_simple.py` 缺少通过 *编辑* ➤ *首选项...* 安装所需的元数据（对于旧插件是 `bl_info`，对于扩展插件是 `blender_manifest.toml`）的问题。`__main__` 是你的代码运行的最高级环境（可能是文本编辑器、Python 控制台等）的名称。因此，代码块只是简单地表示“无论你在哪里运行代码，都这样做...”。它首先调用 `register()` 来注册 `SimpleOperator` 类并使其在 Blender 中作为有效的操作符出现，然后通过调用 `bpy.ops.object.simple_operator()` 运行操作符（这也是你在 Python 控制台或从另一个脚本内部调用 `SimpleOperator` 的方式）。请注意，`SimpleOperator` 被归类在模块 `bpy.ops.object` 下。这是操作符的默认模块，除非有其他指定。

```python
if __name__ == "__main__":
    register()
    # 测试调用
    bpy.ops.object.simple_operator()
```

现在你已经了解了操作符的基本结构，让我们考虑如何将它们作为构建块来制作插件。

### 将操作符或插件添加到菜单

一旦你有了关于你的插件要做什么的想法，你需要决定在 Blender 界面中将其放在哪里。根据插件如何与用户交互、是否需要输入以及它在什么上下文中运行等因素，你会发现某些插件在某些菜单或工作区中比其他地方更合适。

在决定放置插件的位置时，我喜欢从用户的角度来考虑：如果我是用户，我会期望工具在哪里？一个网格编辑工具很可能适合放在编辑模式的网格（或顶点、面、边）菜单下。如果一个工具经常被运行，那么快捷键可能更方便。如果一个工具在多个交互模式下运行（例如，在编辑和对象模式下）或需要在运行之前让用户输入数据或配置设置，那么属性面板（工具可以“粘性”存在，不会在菜单点击或模式切换后消失）是理想的。

将操作符或插件添加到 Blender 菜单需要以下三个步骤：

1.  定义一个方法，创建操作符或插件的菜单条目，并带有所需的（和上下文适当的）图标，如果有。

2.  在 Blender Python API 中找到实现目标菜单的 Python 类的名称。

3.  在操作符或插件的 `register()` 方法中将第一步中创建的菜单条目添加到第二步中找到的菜单中。

我们将重新访问 `SimpleOperator` 并看看它是如何添加到对象菜单的，作为一个例子。

#### #1: 编写创建菜单条目的方法

第一步是编写一个创建菜单条目的方法。在方法内部，你将调用内置函数 `self.layout.operator` 来创建条目。对于 `SimpleOperator`，我们将创建一个名为 `menu_func` 的方法，该方法创建一个显示文本为 `"Simple Operator"` 并带有图标的菜单条目，如图 2-1 所示。

```python
def menu_func(self, context):
    self.layout.operator(SimpleOperator.bl_idname, text="Simple Operator", icon="OBJECT_DATA")
```

`self.layout.operator` 的第一个参数始终是操作符的 `bl_idname`，默认情况下它也是菜单条目中显示的文本（回想一下“操作符的基本结构”部分，`bl_idname` 是一个用于唯一标识每个操作符类的字符串变量）。如果你想将菜单文本更改为其他内容，可以提供可选的第二个参数 `text`，使用你想要显示的字符串，如这里所示。

你可以使用可选的第三个参数 `icon` 来指定要显示在菜单条目文本旁边的图标。`icon` 的值可以是 Blender Python 文档中 `bpy.types.UILayout.prop` 参数下列出的几个 `Enum` 字符串中的任何一个。在这个例子中，使用 `OBJECT_DATA` 来选择对象数据图标。

为了帮助你发现 Blender 中可用的图标以及了解每个图标关联的 `Enum` 字符串，我准备了一个示例脚本 `sample_builtin_icons_popup_display_operator.py`，该脚本实现了一个操作符，当运行时将显示每个 Blender 图标及其 `Enum` 值。本书的源代码可在 GitHub 上通过本书的产品页面获取，页面地址为 [www.​apress.​com/​979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5)。下载后，在文本编辑器中打开脚本，点击运行按钮，然后转到视口，按 *Space* 键打开搜索框。在搜索框中输入单词“icon”以查找操作符，并单击其名称，`Built-in Icons Pop-up Display Operator`，以运行它（如图 2-6 顶部所示）。你应该看到一个包含所有图标及其关联的 Enum 字符串的大窗口弹出（如图 2-6 底部所示）。

![img/636976_1_En_2_Fig6_HTML.jpg](img/636976_1_En_2_Fig6_HTML.jpg)

显示带有“icon”搜索词的搜索栏的软件界面截图。下面，下拉菜单显示“内置图标弹出显示”和“导入键配置”等选项。图像的下半部分显示一个图标和标签的网格，指示软件中的各种工具或功能。根据“断开头发”和“细分集”等术语，界面可能是与设计或 3D 建模应用程序相关的。

**Figure 2-6**

可视化 Blender 的内置图标。顶部：在文本编辑器中运行脚本后，调用搜索框，并输入搜索词“icon”以查找内置图标弹出显示，然后单击搜索结果中的它以运行。底部：运行操作符显示一个弹出对话框，显示 Blender 的内置图标及其名称

#### #2: 在 Blender Python API 中找到对应菜单的 Python 类

如果你将鼠标光标悬停在任何顶级（未展开）菜单项上，实现菜单的 Python 类将出现在工具提示中。例如，如果你将鼠标光标悬停在顶部栏的 *File* 上，将弹出一个工具提示，显示字符串 `TOPBAR_MT_file`（图 2-7）。因此，*File* 菜单的 Python 类是

![img/636976_1_En_2_Fig7_HTML.jpg](img/636976_1_En_2_Fig7_HTML.jpg)

显示 Blender 4.2 界面的截图，顶部菜单栏上有选项：文件、编辑、渲染、窗口、帮助、布局、建模、雕刻和 UV 编辑。建模选项卡被突出显示。一个工具提示显示文本“Python: TOPBAR_MT_file。”标题栏中的星号指示文件未保存。

**Figure 2-7**

将鼠标光标悬停在任何未展开的菜单项上，例如文件，以显示包含定义该项目的 Python 类名称的工具提示

```python
bpy.types.TOPBAR_MT_file
```

一旦你知道未展开菜单的类，任何其子菜单的类通常可以通过在类名后附加一个下划线和该子菜单名称的小写字母来推导出来。例如，使用此模式，*File* ➤ *Import* 的 Python 类因此是

```python
bpy.types.TOPBAR_MT_file_import
```

不幸的是，有一些例外。例如，在编辑模式下，*Mesh* 菜单的 Python 类是

```python
bpy.types.VIEW3D_MT_edit_mesh
```

然而，*Mesh* ➤ *Snap* 子菜单的 Python 类是

```python
bpy.types.VIEW3D_MT_snap
```

这与该规则不符。但没关系——在本章的“从其源文件找到菜单项的 Python 类”部分，我将向你展示一种通过查看实现该菜单父级的源文件来查找菜单 Python 类的替代方法。这是一个稍微复杂一些的技巧，但应该有助于在简单规则不适用的情况下。

回到我们的 `SimpleOperator` 示例，让我们看看我们如何可以将 `SimpleOperator` 添加到对象模式下的 *Object* 菜单，该类的名称是

```python
bpy.types.VIEW3D_MT_object
```

#### #3: 将条目添加到所需菜单

最后一步是将为您的操作符创建的新条目添加到菜单中。菜单按列表组织，因此要将条目添加到菜单的*底部*（或末尾），您需要在操作符的 `register` 方法中调用菜单类的 `append` 方法（在步骤#2 中找到），如下所示，见清单 2-2。

```python
def register():
    bpy.utils.register_class(SimpleOperator)
    bpy.types.VIEW3D_MT_object.append(menu_func)
```

如果您想将条目添加到菜单的*顶部*（或开头），您将调用该菜单的 `prepend` 方法：

```python
bpy.types.VIEW3D_MT_object.prepend(menu_func)
```

# 内置的`simply_operator.py`脚本将操作符添加到对象菜单的底部。在这里，我们将通过将其更改为该菜单的*顶部*（开头）来实验，如图 2-8 所示。为此，只需将调用从`bpy.types.VIEW3D_MT_object.append(menu_func)`更改为`bpy.types.VIEW3D_MT_object.prepend(menu_func)`，如清单 2-3 所示。

![](img/636976_1_En_2_Fig8_HTML.jpg)

Blender 4.2 在对象模式下的截图，显示建模选项卡下的“对象”菜单。菜单包括“简单操作符”、“变换”、“镜像”和“应用”等选项。一个工具提示显示简单操作符的 Python 命令：`bpy.ops.object.simple_operator()`。界面包括左侧的各种工具图标和一个右侧部分可见的 3D 工作区网格。

图 2-8

在对象模式下将 SimpleOperator 添加到对象菜单的顶部

```
def register():
    bpy.utils.register_class(SimpleOperator)
    bpy.types.VIEW3D_MT_object.prepend(menu_func)
```

清单[2-3]

通过在 `register()` 中调用 `prepend()` 将 SimpleOperator 添加到对象菜单的顶部（开头）

Lastly, you’ll need to remove the same menu entries previously added via `register` in the `unregister` function, so that when a user disables the add-on or operator, it doesn’t leave behind any invalid menu entries or cause an `AttributeError` or a `ValueError` (if you do run into these issues, restarting Blender will generally fix them).

To remove menu entries, you’ll call the `remove` method in the place of `append` or `prepend`. Listing 2-4 shows an example where `SimpleOperator`’s menu entry is removed in the `unregister` method.

```
def unregister():
    bpy.utils.unregister_class(SimpleOperator)
    bpy.types.VIEW3D_MT_object.remove(menu_func)
```

清单[2-4]

通过在 `unregister()` 中调用 `remove()` 从对象菜单中删除 SimpleOperator

## 向简单操作符添加弹出对话框

`SimpleOperator` 目前将场景对象的名称打印到系统控制台。虽然这是一种显示输出的有效方法，但不太熟悉 Blender 脚本的用户可能会错过它。在本节中，我们将探讨如何通过不同的、可能更易于访问的方法来显示相同的输出——一个弹出对话框。您可以修改自己的 `operator_simple.py` 副本来跟进。您还可以下载包含本节所有修改的脚本 `operator_simple_popup_dialog.py`。本书的源代码可在 GitHub 上通过位于 [www.​apress.​com/​979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5) 的书籍产品页面获取。

要将弹出对话框添加到 `SimpleOperator`，我们需要对 `SimpleOperator` 类进行两个更改。首先，我们需要添加一个 `invoke` 方法来启动对话框，其次，一个自定义的 `draw` 方法来显示我们想要在对话框中显示的信息。

`invoke` 方法通过 `bpy.types.Operator` 继承自所有操作符。当操作符运行时，Blender 首先调用其 `invoke` 方法，然后调用其 `execute` 方法。因此，您会在 `invoke` 中覆盖并放置所有必要的准备工作以使操作符准备就绪，然后在 `execute` 中实现操作符的主要任务。例如，如果您正在制作一个自动展开所选网格对象的操作符，您将在操作符的 `invoke` 方法中将对象切换到编辑模式（因为您只能在编辑模式下展开），然后在操作符的 `execute` 方法中展开对象。

与 `poll`、`invoke` 和 `execute` 一样，`draw` 方法是从 `bpy.types.Operator` 继承的，并且当操作符运行时，Blender 会自动调用它以渲染其 UI（用户界面）元素。

尝试将清单 2-5 中所示的 `invoke` 方法添加到 `operator_simple.py` 中的 `SimpleOperator` 类，位于 `execute` 下方。

```
def invoke(self, context, event):
    return context.window_manager.invoke_props_dialog(self)
```

`context.window_manager` 是一个对象，它跟踪当前打开的窗口以及 `context` 的其他 UI 相关数据。对 `invoke_props_dialog` 的调用创建了一个包含 OK 按钮的新弹出对话框。

在文本编辑器中再次运行脚本，然后在搜索框中查找 Simple Object Operator，点击其名称以运行——一个标题为“Simple Object Operator”的对话框应该出现，如图 2-9 所示，操作符的名称位于顶部（Blender 已自动从 `SimpleOperator` 的 `bl_label` 推断出）。

![](img/636976_1_En_2_Fig9_HTML.jpg)

一个标题为“Simple Object Operator”的对话框，其中包含一个空白的文本输入字段。字段下方有两个按钮：“OK”在左侧，“Cancel”在右侧。

图 2-9

使 SimpleOperator 弹出空对话框

由于我们还没有告诉 Blender 要显示什么，所以对话框是空的。我们将通过向 `SimpleOperator` 类添加一个自定义的 `draw` 方法来修复这个问题，以在对话框中显示场景对象的名称。清单 2-6 创建了一个由一个盒子组成的布局，该盒子位于一个单列中，盒子内打印了对象名称列表。

```
def draw(self, context):
    layout = self.layout
    col0 = layout.column()
    box0 = col0.box()
    # Display the names of the current scene objects.
    box0.label(text="Scene Objects:", icon='OBJECT_DATA')
    for ob in context.scene.objects:
        r = box0.row(align=True)
        r.label(text=str(ob.name))
```

清单[2-6]

向 SimpleOperator 添加自定义的 `draw()` 方法以显示场景对象的名称

所有 `bpy.types.Operator` 的子类（包括 `SimpleOperator`）都有一个 `self.layout` 变量，通过它定义了操作符 UI 元素的组织方式。我们首先创建一个单列并将其分配给 `col0` 变量。列是一个子布局，其中放置的 UI 元素是垂直堆叠的。接下来，我们在该列内部创建一个框。框是另一种类型的子布局，其中 UI 元素是垂直堆叠的，并且有一个单一的框状背景包围所有元素。

接下来的四行代码打印出 `box0` 内部场景对象名称的列表。首先，我们在框的顶部创建一个标签：第一个参数是要在标签上显示的文本，即 `"Scene Objects"`，第二个参数是可选的图标，它显示在文本旁边（在这种情况下，是 `Object Data` 图标）。接下来的 `for` 循环遍历当前场景中的对象列表。循环的每次迭代都会在框内部创建一个新的行，并创建一个标签来显示该行上对象的名称（`ob.name`）。

图 2-10 展示了运行修改后的 Simple Object Operator 以在弹出对话框中显示场景对象名称列表的结果。

![](img/636976_1_En_2_Fig10_HTML.jpg)

一个标记为 "Simple Object Operator" 的软件界面显示场景对象列表。列表包括 "box0.label" 和 "r.label"，分别位于 "Cube" 和 "Light" 类别下。界面有两个按钮："OK" 和 "Cancel"。注释指向图像右侧的 "box0" 和 "col0"。背景显示一个网格图案。

图 2-10

修改后的 Simple Object Operator，在弹出对话框中显示场景对象名称

### 在属性栏创建自定义 UI 面板

当你点击操作符或附加组件的菜单项时，它会根据当前上下文立即运行。例如，当你点击编辑模式中 *Edge* 菜单中的 *Bridge Edge Loops* 时，它会根据视口当前选定的网格立即运行。这种解决方案非常适合需要响应性、需要重复运行（连续运行）或不需要在运行之前提示用户输入的附加组件。

如果你的附加组件需要在运行之前允许用户校准其设置，你可以创建一个 UI 面板，将其放置在属性栏（视口中的 *N* 键）等区域。例如，在建模工作区中，如果你在工具栏中点击 Annotate 以激活 grease pencil，一个选项水平面板将出现在顶部栏下方，允许你在绘制之前配置设置，如笔触颜色。在属性栏（N 键）➤ 工具选项卡 ➤ 激活工具下还会出现另一个面板，它复制了顶部栏中的相同选项。

另一种适合 UI 面板的情况是，如果你的附加组件需要在多个对象交互模式下运行（对象模式、编辑模式等）。与用户切换到另一个模式时消失的菜单不同，你可以使 UI 面板保留其设置，并在多个模式下保持可见。例如，在建模工作区中，如果你在对象模式中将 Annotate 工具的笔触颜色更改为绿色，当切换到编辑模式、顶点着色模式等时，设置会持续存在。

让我们通过一个具体的例子来了解如何组织和组装一个用于用户交互的 UI 面板。您可以下载完整的脚本 `sample_panel_properties_shelf_tool_tab.py`，它将包含本节的所有修改，并放在一个文件中。本书的源代码可在 GitHub 上通过本书的产品页面获取，位于 [www.​apress.​com/​979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5)。

#### `bpy.types.Scene` 数据块和场景变量

`bpy.types.Scene` 数据块包含 Blender 场景的对象、动画数据和渲染设置。与只能由该操作符访问的操作符内部定义的变量不同，当你在一个脚本中在 `bpy.types.Scene` 下声明变量（我将它们称为 *场景变量*）时，它们对所有也位于该脚本中的附加组件和操作符都是可访问的。

当你设计一个由多个操作符组成的附加组件时，你通常会需要在这些操作符之间共享数据——这就是场景变量的用武之地。例如，你可能需要这些操作符共享对同一输入图像的访问权限，以便每个操作符都可以对其执行不同的单元工作。你可以在 `bpy.types.Scene` 下定义一个变量，如下所示：

```
bpy.types.Scene. = 
```

例如，为了创建一个名为 `input_image` 的场景变量来跟踪加载到 Blender 中的图像（一个图像数据块），你可以这样做：

```
bpy.types.Scene.input_image = 
```

接下来，我将向你展示如何定义处理一些最常见类型用户输入的属性。你将把这些属性作为场景变量存储，以便它们可以在组成附加组件的不同操作符之间共享。稍后，我还会向你展示如何将这些属性合并，以便在自定义 UI 面板中整洁地显示。

#### 将属性定义为场景变量

内置的 Blender 模块 `bpy.props` 有许多属性类型，你可以在你的附加组件中使用它们来接受和存储来自用户的不同类型的数据——`IntProperty`、`FloatProperty`、`StringProperty`、`EnumProperty` 和 `BoolProperty` 等等。每个都是设计用来以直观的方式处理其指定的数据类型。例如，用于整数或浮点值的属性允许你施加约束，如最小值和最大值，以防止用户将小部件拖动到其限制之外。

属性可以直接连接到 UI 面板，并准备好接收用户输入。根据每个属性的数据类型，将自动显示最直观的小部件，例如，对于 `BoolProperty` 是复选框，对于 `EnumProperty` 是下拉列表，等等。

我们将创建七个常用的小部件：一个文本输入、一个打开文件的对话框、一个复选框、一个下拉列表、一个整数滑块、一个百分比滑块和一个浮点数滑块。为了使用 `bpy` 模块及其属性类型，您需要在脚本文件顶部导入它们，以便将它们引入作用域，如下所示，列表 2-7 所示。

```
import bpy
from bpy.props import (
StringProperty,
BoolProperty,
EnumProperty,
IntProperty,
FloatProperty)
Listing 2-7
导入 bpy 属性
```

现在属性已导入，我们将在下一步为每个属性创建场景变量。

##### 使用 `StringProperty` 创建文本输入

首先，你需要创建一个名为 `init_scene_vars()` 的函数，在其中设置各种场景变量。在 `init_scene_vars()` 中创建的第一个属性是一个具有子类型 `'NONE'` 的 `StringProperty` 实例，如列表 2-8 所示，它将成为用户在 UI 中输入字符串的文本输入小部件，如图 2-11 所示。

请注意，到目前为止，我们还没有添加代码来绘制 UI 中的小部件，因此当你运行脚本时，你将看不到图 2-11 中的文本输入。目前，这些图只是给你一个关于小部件外观和与用户交互的印象。在本章末尾，我将向你展示如何将你将在下一节创建的所有小部件组合成一个面板，并在 UI 中显示它。

```
def init_scene_vars():
bpy.types.Scene.sample_text = StringProperty(
name="Text",
description="Sample text input",
maxlen=1024,
subtype='NONE')
Listing 2-8
使用 'NONE' 子类型初始化 StringProperty 实例以创建文本输入字段
```

![](img/636976_1_En_2_Fig11_HTML.jpg)

一个 3D 建模软件界面的截图，显示了带有突出显示的 Select Box 工具的 Active Tool 面板。界面包括调整工具、工作空间和示例面板的选项。一个标记为 "Text" 的文本输入字段显示，其工具提示显示 "Sample text input" 和一个 Python 代码片段：`Scene.sample_text bpy.data.scenes["Scene"].sample_text`。右侧的场景集合面板列出了相机、立方体和灯光等项目。

图 2-11

由列表 2-8 中的 `bpy.types.Scene.sample_text` 实现的文本输入小部件，它是一个具有子类型 `'NONE'` 的 `StringProperty` 实例。用户可以在此小部件中键入或粘贴字符串。

注意

Blender 遵循 PEP8 风格规范 Python 代码，有一些自定义，其中之一是用于指定 `Enum` 值的字符串字面量应使用单引号包围，而所有其他字符串应使用双引号包围。

例如，在列表 2-8 中，分配给 `subtype` 参数的 `'NONE'` 值是几个 `Enum` 值之一，因此应使用单引号包围。分配给 `name` 参数的 `"Text"` 值是一个非 `Enum` 字符串字面量，因此应使用双引号包围。

文本输入字段在需要用户输入任何类型文本时很有用，例如网格的名称。请注意，传递给 `name` 的值是显示在文本框左侧的文本，传递给 `description` 的值是在将鼠标光标悬停在文本框上时显示在工具提示内的文本（注意，每个这些字符串的末尾都自动添加了一个句号，如图 2-11 所示）。`maxlen` 参数指定可以输入框中的最大字符数。如果设置为 0，长度为无限。`subtype` 指定文本框期望的输入类型，当设置为 `'NONE'` 时表示纯文本。使用不同的子类型，你可以创建针对文件名（子类型 `'FILE_NAME'`）、密码（`'PASSWORD'`）等的文本框。

一般来说，所有属性类型都有一个 `name` 和一个 `description` 变量，它们的工作方式非常相似，其中 `name` 显示在属性小部件的左侧，而 `description` 显示在将鼠标光标悬停在小部件上时的小提示内。

在 `init_scene_vars()` 中创建的下一个属性是一个打开文件对话框，它与前面的例子几乎相同，只是子类型不同，并且有与加载文件相关的附加选项。将列表 2-9 中显示的代码块添加到 `init_scene_vars()` 的末尾，以创建一个名为 `bpy.types.Scene.sample_filename` 的 `StringProperty` 实例。

```
bpy.types.Scene.sample_filename = StringProperty(
name="Filename",
description="Sample filename input",
maxlen=1024,
subtype='FILE_PATH',
options={'SKIP_SAVE'})
```

Listing 2-9
使用 `'FILE_PATH'` 子类型初始化 `StringProperty` 实例以创建具有打开文件按钮的文本输入字段

子类型 `'FILE_PATH'` 创建一个带有按钮的文本输入框，当按下时将打开文件对话框。用户通过对话框选择文件后，文件路径将自动复制到文本框中（用户也可以键入文件路径）。此类输入对于处理导入/导出或需要用户加载图像或其他类型文件的插件很有用。`options` 参数是一组内置的 `Enum` 字符串，您可以使用它来配置与文件打开相关的选项。`'SKIP_SAVE'` 指定文件路径不应保存在预设中。您可以在图 2-12 中看到列表 2-9 创建的打开文件小部件的外观。

![](img/636976_1_En_2_Fig12_HTML.jpg)

图像显示了一个标记为 "Sample Panel" 的用户界面面板，其中包含两个输入字段："Text" 和 "Filename"。一个箭头指向 "Filename" 字段，其中显示了一个工具提示。工具提示中写道："Filename: Sample filename input. Python: Scene.sample_filename bpy.data.scenes['Scene'].sample_filename." 该面板是软件应用程序的一部分，可能与其相关，如 3D 建模或脚本。

图 2-12

由列表 2-9 中的 `bpy.types.Scene.sample_filename` 实现的带有打开文件按钮的文本输入小部件，它是一个具有子类型 `'FILE_PATH'` 的 `StringProperty` 实例。

### 使用 `BoolProperty` 创建复选框

对于简单的开/关类型设置，复选框是最佳选择。你可以轻松地使用 `BoolProperty` 实例创建自定义复选框。将列表 2-10 中显示的代码添加到你的 `init_scene_vars()` 方法末尾，以初始化一个名为 `bpy.types.Scene.sample_checkbox` 的 `BoolProperty` 实例。

```
bpy.types.Scene.sample_checkbox = bpy.props.BoolProperty(
name="Checkbox",
description="Sample checkbox",
default=True)
```

Listing 2-10
初始化 `BoolProperty` 实例以创建复选框小部件

与其他属性类型不同，`BoolProperty` 实例的名称显示在复选框的右侧，而不是左侧，如图 2-13 所示。如果 `default` 变量设置为 `True`，则复选框在首次加载时被选中。

![](img/636976_1_En_2_Fig13_HTML.jpg)

图像显示了一个软件界面，其中包含一个 "Sample Panel"，包含标记为 "Text" 和 "Filename" 的文本字段。一个标记为 "Checkbox" 的复选框被选中，由一个白色箭头指示。下面，一个工具提示显示访问复选框的 Python 代码："Scene.sample_checkbox bpy.data.scenes['Scene'].sample_checkbox."

图 2-13

由列表 2-10 中的 `bpy.types.Scene.sample_checkbox` 实现的复选框小部件，它是一个 `BoolProperty` 实例。由于 `default` 参数设置为 `True`，复选框在首次加载时被选中。

### 使用 `EnumProperty` 创建下拉列表

如果您需要让您的插件用户通过从几个选项中选择一个来配置设置，您可以通过定义一个包含可用选项的 `EnumProperty` 实例来创建一个下拉列表。例如，为了设置一个包含三个选项 `Apple`、`Pear` 和 `Banana` 的下拉列表，您将创建一个如列表 2-11 所示的 `EnumProperty` 实例。

```
bpy.types.Scene.sample_enum = bpy.props.EnumProperty(
name="Enum",
items=(('Apple', "Apple", "First fruit"),
('Pear', "Pear", "Second fruit"),
('Banana', "Banana", "Third fruit")),
description="Sample enum",
default='Apple')
```

Listing 2-11
初始化 `EnumProperty` 实例以创建下拉列表小部件

如果您仔细查看 `items` 参数，您会注意到下拉列表中的每个项都由一个包含该项内部 ID、其显示名称（如果您希望下拉列表显示与 ID 不同的内容）和其工具提示内容的三个元组指定，如图 2-14 所示。

![](img/636976_1_En_2_Fig14_HTML.jpg)

说明具有三个组件的下拉菜单结构：标记为 'Apple' 的 "内部 ID"，"下拉显示文本" 为 "Apple"，以及当在下拉列表中悬停于 "Apple" 上时显示为 "First fruit" 的 "工具提示内容"。

图 2-14

下拉列表中的每个项都指定为一个包含三个值的元组

`default` 参数指定当下拉列表首次加载时默认选择的项（如果没有明确给出默认值，则列表中的第一个项成为默认项）。您可以在图 2-15 中看到结果下拉列表的外观。

![](img/636976_1_En_2_Fig15_HTML.jpg)

该图像显示了两个软件界面的截图，标记为 "Sample Panel"。左侧面板具有空白的文本和文件名字段、一个勾选的复选框和一个设置为 "Apple" 的枚举下拉菜单。一个工具提示显示 "Sample enum: Apple" 和 "First fruit"，下面是一个 Python 代码片段。右侧面板具有文本字段中的 "asdf"、文件名字段中的文件路径以及相同的复选框和枚举设置。枚举下拉菜单已展开，显示选项："Apple"、"Pear" 和 "Banana"，其中 "First fruit" 被突出显示。

图 2-15

由列表 2-11 中的 `bpy.types.Scene.sample_enum` 实现的下拉小部件，它是一个 `EnumProperty` 实例。左侧：首次加载时，下拉列表显示由 `default` 参数指定的值（在这种情况下，`'Apple'`）。右侧：单击小部件展开列表。请注意，当您将鼠标悬停在 `'Apple'` 上时，工具提示显示来自其三个元组中的第三个位置（索引 2）的字符串 `"First fruit"`

### 使用 `IntProperty` 或 `FloatProperty` 创建滑动小部件

有时，让用户以整数增量指定设置是有意义的，例如细分数量或切割边环的数量。`IntProperty` 就是为此目的而设计的。当在 UI 面板中显示时，`IntProperty` 实例显示为一个滑动小部件，它同时也是一个可选的输入框，允许您输入数字，如图 2-16 所示。列表 2-12 显示了您如何初始化 `IntProperty` 实例：

![](img/636976_1_En_2_Fig16_HTML.jpg)

显示一个示例面板的软件界面，其中包含文本和文件名字段、一个勾选的复选框和一个标记为 "Enum" 并选择 "Apple" 的下拉菜单。下面，一个整数输入字段设置为 30，并带有白色边框突出显示。底部的一个工具提示提供了访问整数输入的 Python 代码："Scene.sample_int" 和 "bpy.data.scenes['Scene'].sample_int"。

图 2-16

由列表 2-12 中的 `bpy.types.Scene.sample_int` 实现的滑动小部件，它是一个 `IntProperty` 实例。由于 `default` 参数设置为 30，因此滑动器在首次加载时位于 30，并且只能在 20 和 40 之间滑动，分别由 `min` 和 `max` 分别指定，以整数增量进行

```
bpy.types.Scene.sample_int = bpy.props.IntProperty(
name="Integer",
description="Sample integer input",
default=30,
min=20,
max=40)
```

Listing 2-12
初始化 `IntProperty` 实例以创建整数滑动小部件

您会看到当滑动器首次加载时，它位于由`default`参数指定的值 30。`min`值为 20 和`max`值为 40 并未显示在小部件本身上，但当用户拖动（隐式）滑动器时，它最远可以滑到左侧 20，最远可以滑到右侧 40。如果用户尝试输入超出范围的数字，它将自动被限制。

除了具有`min`和`max`值，这些被称为硬最小值和硬最大值之外，滑动器还可以具有使用变量`soft_min`和`soft_max`设置的软最小值和最大值。您可能想知道这两者之间的区别。`soft_min`和`soft_max`值显示为滑动小部件的下限和上限约束，因此用户不能将其滑动到任一端；然而，用户仍然可以输入超出此范围的值以强制设置低于或高于范围的数字。例如，如果您将`soft_min`设置为 20 和`soft_max`设置为 40，则用户不能将小部件滑动到左侧超过 20 或右侧超过 40；然而，他们仍然可以输入 55。另一方面，`min`和`max`提供了刚性限制——用户不能将小部件滑动到任一端，也不能输入超出该范围的数字。例如，如果您将`min`设置为 20 和`max`设置为 40，并且用户输入 55，则输入的值将自动限制为 40，这是最近的限制。`min`/`max`和`soft_min`/`soft_max`值不必成对指定——您可以只指定范围的一端，而另一端保持开放。

值得一提的是，您只需向`IntProperty`实例添加子类型 `'PERCENTAGE'` 就可以创建一个百分比滑动小部件，如图 2-13 所示。

```
bpy.types.Scene.sample_int_pcrt = bpy.props.IntProperty(
name="Percentage",
description="Sample integer percentage input",
default=50,
min=10,
max=100,
subtype='PERCENTAGE')
```

Listing 2-13
初始化具有子类型 `'PERCENTAGE'` 的`IntProperty`实例以创建百分比滑动小部件

在代码方面，此小部件的设置与列表 2-12 中的`bpy.types.Scene.sample_int`完全相同，只是额外指定了一个`subtype`为`'PERCENTAGE'`，在输入字段右侧添加了百分号（%）。小部件显示一个蓝色的“进度条”，随着百分比的增加，从左向右增长，如图 2-17 所示。

![](img/636976_1_En_2_Fig17_HTML.jpg)

图中显示了一个标记为“Sample Panel”的软件界面，其中包含各种输入字段。它包括一个文本框、一个带有文件夹图标的文件名字段、一个标记为“Checkbox”的复选框和一个标记为“Enum”的下拉菜单，其中选中了“Apple”。下面有一个设置为 30 的整数输入和一个设置为 50%的百分比滑块。底部的一个工具提示显示“Sample integer percentage input”，后面跟着 Python 代码：“Python: Scene.sample_int_pcrt bpy.data.scenes['Scene'].sample_int_pcrt。”

图 2-17

在列表 2-13 中实现的`bpy.types.Scene.sample_int_pcrt`所使用的滑块百分比小部件，它是一个将`subtype`设置为`'PERCENTAGE'`的`IntProperty`实例

有时，对于用户来说，输入小数值来设置某些参数是有意义的，例如雕刻笔的强度或网格的缩放因子。列表 2-14 展示了一个`FloatProperty`实例的示例，它创建了一个支持小数的滑块小部件，如图 2-18 所示。

```
bpy.types.Scene.sample_float = bpy.props.FloatProperty(
name="Float",
description="Sample float input",
default=0.0,
soft_min=-5.0,
soft_max=5.0)
```

列表 2-14
使用子类型 `'PERCENTAGE'` 初始化`FloatProperty`实例以创建用于小数的滑块小部件

你会注意到，`FloatProperty`的参数和外观几乎与`IntProperty`的相同。唯一的区别是`FloatProperty`的数值参数和用户输入可以有小数点。

![](img/636976_1_En_2_Fig18_HTML.jpg)

一个标题为“Sample Panel”的用户界面面板显示了各种输入字段。它包括一个文本框、一个带有文件夹图标的文件名字段和一个复选框。一个标记为“Enum”的下拉菜单显示了选中的“Apple”。下面有“整数”设置为 30、“百分比”设置为 50%和“浮点数”设置为 0.00 的字段，带有白色边框突出显示。底部的一个工具提示显示“Sample float input. Python: Scene.sample_float bpy.data.scenes['Scene'].sample_float.” 该面板是软件界面的一部分，右侧还有其他图标。

图 2-18

在列表 2-14 中实现的`bpy.types.Scene.sample_float`所使用的浮点数滑块小部件，它是一个`FloatProperty`实例

接下来，我们将在工具选项卡下的属性栏（`N`键在 3D 视图中打开）中创建一个空的用户界面面板，稍后你将使用它来组装本章中创建的所有小部件。

### 在期望的屏幕位置创建空用户界面面板

要创建一个空用户界面面板，我们首先编写一个名为`SAMPLE_PT_Shelf`的类，该类从内置类型`bpy.types.Panel`继承。列表 2-15 显示了类的开头。

```
class SAMPLE_PT_Shelf(bpy.types.Panel):
bl_label = "Sample Panel"
bl_space_type = 'VIEW_3D'
bl_region_type = 'UI'
bl_category = 'Tool'
```

列表 2-15
创建一个从`bpy.types.Panel`继承的类以创建自己的用户界面面板

必须定义几个元数据字段，以便面板能够正确渲染和运行。`bl_label`指定显示在面板顶部的名称。`bl_space_type`、`bl_region_type`和`bl_category`分别定义了屏幕空间的嵌套层次结构（从外到内和从大到小），共同定义了面板的位置。

例如，在列表 2-15 中，你已将`bl_space_type`设置为`'VIEW_3D'`（3D 视图），它包围了属性栏（`bl_region_type = 'UI'`），属性栏又包围了属性栏内的工具选项卡（`bl_category = 'Tool'`），如图 2-19 所示。

![](img/636976_1_En_2_Fig19_HTML.jpg)

说明用户界面两种配置的图表。顶部部分显示了一个带有标签的通用布局：“bl_space_type”、“bl_region_type”和“bl_category”。底部部分指定这些为“bl_space_type = 'VIEW_3D'”、“bl_region_type = 'UI'”和“bl_category = 'Tool'”。注释表明 3D 视图、使用 N 键访问的属性栏以及属性栏内的工具选项卡。

图 2-19

不同类型的屏幕区域如何嵌套在一起。`bl_space_type`包围`bl_region_type`，后者又包围`bl_category`

#### 另一个示例：回顾`ui_panel_simple.py`

在第 1 章节中“编辑和运行脚本文件”部分，你运行了 Blender 的一个内置模板脚本，`ui_panel_simple_.py`，它在属性编辑器➤对象选项卡中产生了一个面板（如图 1-6 所示）。我在列表 2-16 中重现了`ui_panel_simple.py`中的片段，该片段定义了面板的屏幕位置。

```
class HelloWorldPanel(bpy.types.Panel):
"""创建对象属性窗口中的面板"""
bl_label = "Hello World Panel"
bl_idname = "OBJECT_PT_hello"
bl_space_type = 'PROPERTIES'
bl_region_type = 'WINDOW'
bl_context = "object"
```

列表 2-16
从`ui_panel_simple.py`中设置的`HelloWorldPanel`位置的片段

你可以从这个例子中看到，面板位于属性编辑器（`bl_space_type = 'PROPERTIES'`），它包围了一个带有多个选项卡的窗口（`bl_region_type = 'WINDOW'`），其中一个选项卡是对象选项卡（`bl_context = "object"`）。

### 在空面板内组装属性

完成 UI 面板的下一步是将属性组织到面板内的布局中。为此，我们将向 `SAMPLE_PT_Shelf` 类添加一个自定义的 `draw` 方法，如列表 2-17 所示。

```python
def draw(self, context):
    layout = self.layout
    col0 = layout.column()
    box0 = col0.box()
    r = box0.row(align=True)
    r.prop(context.scene, "sample_text")
    r = box0.row(align=True)
    r.prop(context.scene, "sample_filename")
    r = box0.row(align=True)
    r.prop(context.scene, "sample_checkbox")
    r = box0.row(align=True)
    r.prop(context.scene, "sample_enum")
    r = box0.row(align=True)
    r.prop(context.scene, "sample_int")
    r = box0.row(align=True)
    r.prop(context.scene, "sample_int_pcrt")
    r = box0.row(align=True)
    r.prop(context.scene, "sample_float")
    box1 = col0.box()
    box1.label(text="用户输入的值:", icon='TEXT')
    r = box1.row(align=True)
    r.label(text="文本: "+str(context.scene.sample_text))
    r = box1.row(align=True)
    r.label(text="文件名: "+str(context.scene.sample_filename))
    r = box1.row(align=True)
    r.label(text="复选框: "+str(context.scene.sample_checkbox))
    r = box1.row(align=True)
    r.label(text="枚举: "+str(context.scene.sample_enum))
    r = box1.row(align=True)
    r.label(text="整数: "+str(context.scene.sample_int))
    r = box1.row(align=True)
    r.label(text="百分比: "+str(context.scene.sample_int_pcrt)+"%")
    r = box1.row(align=True)
    r.label(text="浮点数: "+str(context.scene.sample_float))
    box2 = col0.box()
    box2.label(text="场景对象:", icon='OBJECT_DATA')
    for ob in context.scene.objects:
        r = box2.row(align=True)
        r.label(text = str(ob.name))
```

列表 2-17 创建了一个列 (`col0`)，然后在列中垂直堆叠了三个盒子，`box0`、`box1` 和 `box2`。顶部的盒子 (`box0`) 包含了我们之前章节中定义的七个属性，并按顺序将其排列在自己的行中。

中间的盒子 (`box1`) 显示每个属性的用户输入值，每个属性都在自己的行中显示，顺序与相应属性显示的顺序相同。请注意，要访问场景变量的当前值，您必须使用以下语法

```
context.scene.
```

例如，要访问场景变量 `bpy.types.Scene.sample_text` 的当前值，您将使用 `context.scene.sample_text`。

底部的盒子 (`box2`) 显示当前场景中对象的名称，每个对象都在自己的行中。完成的 UI 面板如图 2-20 所示。

![img/636976_1_En_2_Fig20_HTML.jpg](img/636976_1_En_2_Fig20_HTML.jpg)

该图像显示了一个软件应用程序的用户界面面板。面板包括标记为“样本面板”、“用户输入的值”和“场景对象”的节。在“样本面板”部分有文本输入字段、标记为“复选框”并已勾选的复选框，以及将“枚举”设置为“苹果”的下拉选项。它显示整数、百分比和浮点数值：分别为 30、50% 和 0.0。在“用户输入的值”部分确认了这些输入。在“场景对象”部分列出“立方体”、“灯光”和“相机”。

图 2-20

完成的 `SAMPLE_PT_Shelf`。 (1) 列表 2-17 中的 `box0` 包含了我们在本章中定义的七个输入小部件。 (2) `box1` 显示当前输入到小部件中的值。 (3) `box2` 显示当前场景中对象的名称，使用与“向简单操作员添加弹出对话框”部分相同的布局。

### 系统地设置和清理场景变量

当初始化大量场景变量时，我发现将所有初始化分组到一个函数中最为整洁，例如本章前面设置的 `init_scene_vars()`。然后，您只需在 `register()` 中调用 `init_scene_vars()`，如列表 2-18 所示，所有属性将一次性初始化并准备好，在您的插件运行之前。

```python
classes = [SAMPLE_PT_Shelf]
def register():
    for c in classes:
        bpy.utils.register_class(c)
    init_scene_vars()
```

列表 2-18 在 `register()` 中注册所有类和初始化所有场景变量

类似地，您可以创建一个方法，在同一个地方删除所有场景变量，我们将在 `del_scene_vars()` 中这样做，如列表 2-19 所示。

要删除变量，请使用 `del <变量名>`。例如，`del bpy.types.Scene.sample_text` 删除场景变量 `bpy.types.Scene.sample_text`。

```python
def del_scene_vars():
    del bpy.types.Scene.sample_text
    del bpy.types.Scene.sample_filename
    del bpy.types.Scene.sample_checkbox
    del bpy.types.Scene.sample_enum
    del bpy.types.Scene.sample_int
    del bpy.types.Scene.sample_int_pcrt
    del bpy.types.Scene.sample_float
```

列表 2-19 创建一个名为 `del_scene_vars()` 的函数，用于在同一个地方删除所有场景变量

然后，为了清理，您只需在 `unregister()` 中调用 `del_scene_vars()`，如列表 2-20 所示，以确保没有无效或未使用的场景变量被留下。

```python
def unregister():
    for c in classes:
        bpy.utils.unregister_class(c)
    del_scene_vars()
```

列表 2-20 在 `unregister()` 中取消注册所有类并删除所有场景变量

### 测试样本 UI 面板

类似于本章前面讨论的 `operator_simple.py`，您可以将列表 2-21 添加到 `sample_panel_properties_shelf_tool_tab.py` 中，在文本编辑器中运行它，并将其与 Blender 注册以测试它，而无需设置通过编辑➤首选项...安装所需的元数据（对于旧插件是 `bl_info`，对于扩展插件是 `blender_manifest.toml`）。回想一下，`__main__` 是您的代码运行的最高级环境名称，所以列表 2-21 简单地说，无论您从哪里运行代码，都调用 `register()`。

```python
if __name__ == "__main__":
    register()
```

列表 2-21 在文本编辑器中测试脚本时设置对 `register()` 的调用

### 从源文件中找到菜单项的 Python 类

在本章的早期部分，“在 Blender Python API 中查找与菜单对应的 Python 类”一节中，你了解到如果你知道一个菜单的 Python 类，你可以通过在子菜单名称的后面添加一个下划线并将其转换为小写来推导出其子菜单的类。虽然这个技巧在许多情况下都很好用，但不幸的是也有一些例外。在本节中，我将向你展示一种查找子菜单 Python 类的替代方法——通过查看在 Blender Python API 中实现其父菜单的源文件。

让我们回顾一下查找 Edit 模式 *Mesh* ➤ *Snap* 菜单的 Python 类的例子。第一步是让 Blender 检索实现父菜单—*Mesh*的源文件。右键单击*Mesh*，然后单击*Edit Source*。你应该会在 3D 视图窗口的底部看到消息*“See 'space_view3d.py' in the text editor”*，这是包含*Mesh*实现代码的源文件名称，同时该消息也会在信息编辑器中记录。切换到脚本工作区。在文本编辑器顶部的下拉菜单中选择`'space_view3d.py'`使其变为活动状态。在 Blender 4.2 中，你应该会看到光标自动滚动到以下行：

`layout.menu("VIEW3D_MT_edit_" + edit_object.type.lower())`

注意

回想一下，在第 1 章“二级脚本助手菜单”一节中，一旦你勾选了*Edit* ➤ *Preferences* ➤ *Interface* ➤ Developer Extras，你就可以在 UI 中任何项目的右键上下文中访问*Edit Source*功能，这允许你查看实现该项目的 Python 源代码（`*.py`文件）。

下一步是使用文本编辑器的搜索工具定位`space_view3d.py`中实现*Mesh* ➤ *Snap* 子菜单的代码部分。当鼠标光标在文本编辑器内部时，按*Ctrl-F*键以在右侧弹出查找与替换面板。在文本框中输入搜索词“snap”。确保取消选中匹配大小写，以使搜索不区分大小写（这样“snap”将匹配“Snap”、“SNAP”等——因为我们还不知道我们正在寻找的代码块中的大小写将是什么）。确保打开 Wrap，这样当搜索（向前方向）到达文件末尾时，它将自动从顶部再次开始。

现在你准备好开始搜索了。如果你按下“查找下一个”按钮，它将自动带你到文件中的下一个匹配项，在 Blender 4.2 中，它将落在以下行：

```
class VIEW3D_MT_snap(Menu):
```

恭喜！你刚刚找到了实现*Mesh* ➤ *Snap* 子菜单的类。为了双重检查，看看类内部——你会看到一些字符串与 UI 中*Mesh* ➤ *Snap*下的选项相匹配（例如，“Selection to Grid”），这证实了这正是你正在寻找的类。

## 准备您的插件以供发布

为了使您的插件准备好发布，还有两个项目需要完成。第一个是元数据，以 Python 字典的形式存储在`bl_info`中，对于扩展插件，则是`blender_manifest.toml`文件。第二个是详细说明插件许可要求的许可注释块。

### 为您的插件创建元数据

我们将首先介绍如何为旧插件创建元数据。

#### 在`bl_info`中为旧插件创建元数据

旧插件的元数据存储在`bl_info`中，它是一个 Python 字典，总结了插件的属性，以便于正确识别和安装。对于每个插件，Blender 读取其`bl_info`以在*Edit* ➤ *Preferences...* ➤ *Add-ons*下填充一个条目。

Blender 要求旧插件提交到官方 Blender 存储库时必须包含`bl_info`，即使你不想正式发布插件，仍然是一个好主意，因为它传达了重要信息，例如插件的功能以及它运行所需的最低 Blender 版本。在旧插件的`__init__.py`文件顶部包含`bl_info`。

以下是如何为`sample_panel_properties_shelf_tool_tab.py`创建`bl_info`的示例，如前节所示，请参阅列表 2-22。

```
bl_info = {
"name": "Sample UI Panel in the Properties Shelf > Tool tab",
"author": "Isabel Lupiani",
"version": (2, 0, 0),
"blender": (4, 2, 0),
"location": "Properties Shelf > Tool > Sample Panel",
"warning": "",
"description": "This add-on creates a sample UI Panel in ↩︎
the Properties Shelf > Tool tab",
"wiki_url": "",
"category": "Object"
}
列表[2-22]
如何为 sample_panel_properties_shelf_tool_tab.py 创建 bl_info
```

`"name"`是插件名称的字符串，`"version"`是插件的版本，以防你发布更新并需要版本号来区分它们。`"blender"`中的值是插件运行所需的*最低* Blender 版本（第三位数字指定 Blender 发布的子版本，对于插件来说并不重要，可以将其保留为 0）。`"location"`字段指定插件可以找到的菜单或屏幕区域。`"warning"`字段通常留空，除非你需要通知用户插件中可能存在的潜在错误或问题。当`"warning"`设置为非空字符串时，在*Edit* ➤ *Preferences...* ➤ *Add-ons*下显示插件条目的警告图标，并将警告消息显示在插件的`"description"`旁边，`"description"`是一个简短的字符串，描述插件的功能。`"wiki_url"`是插件在 Blender wiki 中的页面链接，如果插件要列入官方 Blender 存储库，则必须包含此链接。`"category"`表示插件要在*Edit* ➤ *Preferences...* ➤ *Add-ons*下的哪个类别中归档。

#### 在`blender_manifest.toml`中为扩展插件创建元数据

从 Blender 4.2 开始，扩展插件的元数据定义在名为`blender_manifest.toml`的文件中，该文件位于插件顶级`__init__.py`的同一文件夹中。你可以在列表 2-23 中看到为示例 UI 面板插件准备的`blender_manifest.toml`文件样本。

```
schema_version = "1.0.0"
id = "sample_ui_panel"
version = "2.0.0"
name = "Sample UI Panel in the Properties shelf > Tool tab"
tagline = "This add-on creates a sample UI Panel in ↩︎
the Properties shelf > Tool tab"
maintainer = "Isabel Lupiani "
type = "add-on"
tags = ["3D View"]
blender_version_min = "4.2.0"
license = [
"SPDX:GPL-2.0-or-later",
]
copyright = [
"2018-2024 Isabel Lupiani",
"2024 Apress",
]
列表[2-23]
为示例 UI 面板插件准备的 blender_manifest.toml 文件的内容
```

前六个字段（`id`、`version`、`name`、`tagline`、`maintainer`和`type`），以及`license`是必需的，而`tags`、`blender_version_min`和`copyright`是可选的。你可以很容易地看到字段`tagline`在`bl_info`中是`"description"`，`maintainer`是`"author"`，而`tags`对应于`"category"`，除了`tags`允许多个（你可以在[`docs.blender.org/manual/en/dev/advanced/extensions/tags.html`](https://docs.blender.org/manual/en/dev/advanced/extensions/tags.html)找到可用的`tags`列表）。请注意，`type`可以是“add-on”或“theme”，因为这是支持的扩展类型。

列表 2-23 仅显示了`blender_manifest.toml`文件中可用的可选字段的子集。你可以在[`docs.blender.org/manual/en/latest/advanced/extensions/getting_started.html#manifest`](https://docs.blender.org/manual/en/latest/advanced/extensions/getting_started.html%2523manifest)找到完整的列表。

#### 从旧版插件转换为扩展插件中的元数据

要将旧版插件的元数据转换为扩展插件，您需要从旧版插件的顶层 `__init__.py` 文件中删除 `bl_info`，根据 `bl_info` 中的值填写一个 `blender_manifest.toml` 文件，并将 `blender_manifest.toml` 文件放置在 `__init__.py` 文件相同的目录中。

### 添加许可证

Blender 4 使用 GNU GPLv3，2007 年 6 月 29 日，并且只允许与 GNU GPL v3.0 或更高版本兼容的插件提交到官方扩展平台。在提交您的插件之前，您应该准备一个许可证块并将其添加到插件`__init__.py`文件的顶部。您可以在列表 2-24 中找到一个示例，其中我为本章前面讨论的示例 UI 插件定制了一个 GNU GPLv3 块。

```
# ##### BEGIN GPL LICENSE BLOCK #####
#
# GNU GPLv3，2007 年 6 月 29 日
#
# 书籍 "Blender Scripting with Python" 的第 2 章中的示例。
#
# 此插件在属性栏的 > 工具选项卡中创建一个 UI 面板。
# 版权 (C) 2024  Isabel Lupiani，Apress。
#
# 此程序是自由软件：您可以重新分发它并/或修改它，
# 根据 GNU 通用公共许可证的条款，该许可证由自由软件基金会发布，
# 许可证的版本为 3，或者（根据您的选择）任何更高版本。
#
# 此程序以希望它将是有用的方式分发，但没有任何保证；
# 甚至没有适销性或特定用途的隐含保证。有关详细信息，
# 请参阅 GNU 通用公共许可证。
#
# 您应该已随此程序收到 GNU 通用公共许可证的副本。如果没有，
# 请参阅 。
#
# ##### END GPL LICENSE BLOCK #####
```

列表 2-24
为示例 UI 面板插件定制的 GNU GPLv3 许可证块

您可以在以下位置找到 Blender 当前版本官方扩展提交可接受的许可证类型：

[`docs.blender.org/manual/en/dev/advanced/extensions/licenses.html`](https://docs.blender.org/manual/en/dev/advanced/extensions/licenses.html)。

提示

您可以使用`#`开始 Python 中的单行注释，或者使用三引号包围多行注释块。

## 摘要

在本章中，您了解到插件主要分为两类。第一类是辅助工具，它们自动化重复性任务或执行手工难以正确完成的任务。第二类是生成工具，它们可以自动生成部分或完整的资产，无论是否有用户输入。您学习了如何通过检查您自己的或同事的流程来构思新的工具想法，然后通过将您通常手动执行的步骤转换为操作调用，从设计到插件进行转换。

您还学习了旧版插件和扩展插件（>= Blender 4.2）之间的区别以及它们在包结构上的差异。您还学习了如何定位这两种类型插件的示例源文件，以便进一步研究。

本章的下一部分带您深入了解操作符的内部工作原理，然后向您展示了如何从一个或多个操作符中组合插件，并设置场景变量以在它们之间共享数据。您使用`bpy.props`模块下的属性创建了几个常见的 UI 小部件，例如文本输入、文件打开、复选框和数字滑块，以及如何将它们组装成具有自定义布局的 UI 面板，以在所需的屏幕位置绘制。

最后，您学习了如何为发布准备您的插件：首先创建元数据（对于旧版插件为`bl_info`，对于扩展插件为`blender_manifest.toml`文件），然后添加与 Blender 插件提交要求兼容的适当许可证。