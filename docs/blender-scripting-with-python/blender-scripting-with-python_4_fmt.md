# 4. 高级网格建模

在第 3 章中，你学习了如何通过使用 Python 设置和组织对象来自动化建模会话的准备工作，以及访问和编辑顶点、边和面的基础知识。在本章中，你将学习如何使用 Python 自动化网格的轮廓和细化步骤，以及完成模型后执行清理任务。

我将向你展示如何编写 Python 函数来构建网格的一般结构，使用边缘环，并自动化常见的建模任务，如合并、分割、旋转和缩放网格的一部分。你还将练习通过在 Python 中斜切和内嵌网格元素来添加细节和微调网格。为了结束本章，你将学习如何编写脚本函数来执行清理任务，例如纠正模型的法线、删除重复和松散的顶点。

## 运行本章的示例

本书的源代码可在 GitHub 上通过位于 [www.apress.com/979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5) 的书籍产品页面获取。我已经为这一章的示例准备了两个版本。第一个版本旨在在文本编辑器中运行。第二个版本作为扩展插件安装。两个版本都包含相同的 Python 网格编辑示例。

权衡是，在文本编辑器版本中，你可以更改参数值（例如，环滑动距离），并查看它们如何影响结果，但更改要调用的函数（除非修改脚本）以及它们的调用顺序很麻烦。

在扩展版本中，由于你可以在 UI 中按按钮来调用它们作为操作员，因此很容易访问示例；但是，你不能更改它们的参数值（它们太多，无法设置，尝试这样做会减损本章的目的）。

首先，我将指导你如何安装和运行每个版本，然后，我将概述两个版本之间的主要差异。最后，我们将查看两种版本如何以不同的方式导入脚本文件。

### 设置/运行脚本版本

转到脚本工作区，在文本编辑器中打开`/Ch4/text_editor/mesh_editing_ops.py`以运行它。文件底部已经设置了一个块（如列表 4-1 中所示的部分摘录），它调用本章中测试网格编辑示例的函数。你可以选择性地注释它们以控制哪些函数被调用。

```
if __name__ == "__main__":
    test_create_loop_stack(bpy.context)
    test_create_cylinder_bmesh(bpy.context)
    test_create_cone_bmesh(bpy.context)
    # ---- SNIPPED ----
```

列表 4-1
来自`/Ch4/text_editor/mesh_editing_ops.py`的测试块摘录

### 安装/运行扩展插件版本

前往编辑➤首选项…➤获取扩展，点击右上角的蓝色向下箭头“v”展开菜单，然后点击 *从磁盘安装…*。导航到下载源中的 `Ch4/extension/test_mesh_editing/` 文件夹，并选择文件 `test_mesh_editing-2.0.0.zip`。包含本章示例的插件将被安装并自动启用，如图 4-1 所示。

![](img/636976_1_En_4_Fig1_HTML.jpg)

显示安装扩展过程的 Blender 首选项窗口。步骤 1 突出显示左侧菜单中的“获取扩展”。步骤 2 显示“存储库”下拉菜单，其中“从磁盘安装”被选中。步骤 3 表示从文件安装扩展。底部图像显示“已安装”部分，其中列出了“GeoNode Shape Keys”和“Test Mesh Editing”。

图 4-1

安装包含本章示例的 Test Mesh Editing 扩展。前往编辑➤首选项…，(1)点击左侧的“获取扩展”，然后(2)点击右上角的“v”以展开菜单，(3)点击“从磁盘安装…”，并导航到下载源中的`/Ch4/extension`文件夹，并选择`test_mesh_editing.zip`。你应该在“已安装”列表中看到“Test Mesh Editing”。

一旦安装，你可以在 3D 视图窗口的 *属性* 面板（N 键）➤ *工具* 选项卡中访问“Test Mesh Editing”插件，如图 4-2 所示。每个按钮都会调用本章中不同类别的网格编辑示例。

![](img/636976_1_En_4_Fig2_HTML.jpg)

一个名为“TEST_MESH_EDITING”的用户界面面板显示了一个 3D 建模软件中的网格编辑选项列表。选项包括“Test Create Primitives with BMesh”、“Test Extrusion”、“Test Bridge Edge Loops”、“Test Offset & Cut Loop Slide”、“Test Merge”、“Test Rip Verts”、“Test Inset & Bevel”、“Test Join & Split Faces”、“Test Remove Loose Verts”、“Test Get and Select Edge Loops”和“Config Viewport Debug Settings”。每个选项都有一个对应的按钮用于执行。

图 4-2

您可以在视图中通过属性面板（N 键）➤工具选项卡访问 Test Mesh Editing 插件

### 源级别脚本与插件

如果您同时打开 `Ch4/text_editor/mesh_editing_ops.py` 和 `Ch4/extension/test_mesh_editing/__init__.py` 并比较它们，您会发现它们只在两个方面有所不同。第一个是它们导入 `creating_and_editing_mesh_objs.py` 的方式。第二个是 `mesh_editing_ops.py` 使用列表 4-1 在文本编辑器中点击运行时调用测试函数，而 `__init__.py` 包含操作类（它们调用测试函数），这些类被组装成一个 UI 面板。

### 从其他脚本导入函数

为了帮助设置网格编辑实验的几何形状，我们从 `creating_and_editing_mesh_objs.py`（第 3 章的脚本）导入函数 `get_placeholder_mesh_obj_and_bm`。该文件在 `Ch4/text_editor/` 和 `Ch4/extension/test_mesh_editing/` 下都有单独的副本，以便两个示例版本都可以从中导入。

我们调用 `get_placeholder_mesh_obj_and_bm` 来创建具有空网格数据的占位符对象，然后使用各种 `bmesh.ops` 函数填充它们，并在这些网格上练习 Python 中的网格编辑，例如沿着圆柱体切割和滑动边环。

#### 在文本编辑器中运行时的导入

当在文本编辑器中运行时，Blender 的内置 Python 不会自动查找您的活动 `*.py` 文件所在的目录进行导入。您必须推导出目录的路径并将其添加到 Blender 内置 Python 将扫描的路径列表中，如列表 4-2 所示。

```
import os, sys
script_dir = ""
if bpy.context.space_data and bpy.context.space_data.text:
    script_filepath = bpy.context.space_data.text.filepath
    if script_filepath:
        script_dir = os.path.dirname(script_filepath)
if not script_dir in sys.path:
    sys.path.append(script_dir)
from creating_and_editing_mesh_objs import get_placeholder_mesh_obj_and_bm
```

列表 4-2

在文本编辑器中运行时从活动文件目录导入其他 `*.py` 文件

由于您在文本编辑器中运行脚本，`bpy.context.space_data` 是文本编辑器，`bpy.context.space_data.text` 是活动文本数据块，`bpy.context.space_data.text.filepath` 是活动文本数据块的文件路径（请注意，此路径可能尚未有效——如果您创建了一个新的数据块并且尚未将其保存到磁盘，这将是一个零长度的字符串）。

您可以使用 `os.path.dirname` 提取 `bpy.context.space_data.text.filepath` 的目录部分。如果此目录尚未在 `sys.path` 中（Blender 的内置 Python 将扫描导入），则将其附加。（请注意，您需要在脚本顶部 `import os, sys` 以使用 `os.path.dirname` 和 `sys.path`）。

将活动块的目录附加到 `sys.path` 后，您可以从该目录导入任何 `*.py` 文件作为模块。要从文件 `<module>.py` 导入名为 `<function>` 的函数，您将执行 `from <module> import <function>`。

例如，要从 `creating_and_editing_mesh_objs.py` 导入函数 `get_placeholder_mesh_obj_and_bm`，您将执行：

```
from creating_and_editing_mesh_objs import get_placeholder_mesh_obj_and_bm
```

然后，您可以在活动脚本中调用导入的函数，就像它在同一文件中一样。

## 将脚本导入插件以打包

如“源级别脚本与插件”部分所述，当 `Ch4/text_editor/mesh_editing_ops.py` 转换为插件时，它被重命名为 `__init__.py` 并移动到 `/test_mesh_editing/`（一个以插件命名的目录）。`creating_and_editing_mesh_objs.py` 保持不变，并复制到 `/test_mesh_editing/` 中与 `__init__.py` 一起。

列表 [4-3] 显示了您如何在 `__init__.py` 文件顶部导入 `*.py` 文件。代码检查 Blender 是否已经在运行（`if "bpy" in locals()`），如果是，则重新加载先前导入的模块以反映任何更改。否则，它简单地从同一目录导入模块（`from . import creating_and_editing_mesh_objs`）。

```
if "bpy" in locals():
    import importlib
    importlib.reload(creating_and_editing_mesh_objs)
else:
    from . import creating_and_editing_mesh_objs
```

列表 [4-3]

为插件导入 `__init__.py` 文件顶部的其他 `*.py` 文件

在 `__init__.py` 中，然后您可以调用导入的函数，使用 `<module>.<function>`。例如，`creating_and_editing_mesh_objs.get_placeholder_mesh_obj_and_bm`。

### 将脚本转换为插件

要开发自己的操作符，你通常会从编写一个 Python 函数并在文本编辑器中运行它开始。在你确信函数工作正常后，你将其转换为操作符类，并将其（与其他操作符一起）集成到插件中。在本节中，我将使用本章的扩展来简要说明这个过程。有关如何构建操作符和插件的更多详细信息，请参阅第 2 章。

例如，要将 `Ch4/extension/test_mesh_editing/__init__.py` 中的函数 `test_extrude(context)` 转换为操作符，你需要创建一个类似于图 4-4 中所示的操作符类，它从 `Operator`（`bpy.types.Operator`）派生，具有 `bl_idname`（操作符的唯一标识符）和 `bl_label`（用于在 UI 中显示的操作符名称），并重写 `execute(self, context)` 方法，在其中调用 `test_extrude(context)`。

```
class TestExtrusionOperator(Operator):
    bl_idname = "mesh.test_extrusion"
    bl_label = "Test Extrusion"
    """Test Extrusion"""
    def execute(self, context):
        test_extrude(context)
        self.report({'INFO'}, "Test Extrusion")
        return {'FINISHED'}
```

列表 [4-4]

将函数 `test_extrude(context)` 转换为操作符类 `TestExtrusionOperator`

提示

你可以在操作符的 `execute(self, context)` 方法中调用多个函数。你还可以直接在 `execute` 中实现操作符的动作（而不是调用一个函数）。将动作委托给函数的优点是可以在其他地方重用该函数。

图 4-5 显示了 `Ch4/extension/test_mesh_editing/__init__.py` 中的面板类的一个片段。Blender 期望面板类的名称和 `bl_idname` 包含子串“`_PT_`”。由于面板将被插入到*属性*架➤*工具*选项卡，因此类具有 `bl_space_type = 'VIEW_3D'`、`bl_region_type = 'UI'` 和 `bl_category = 'Tool'`。

要将操作符转换为按钮（以便按下按钮时调用操作符），你只需这样做：

```
.operator(, icon=)
```

例如，要为图 4-4 中的 `TestExtrusionOperator` 创建按钮，你会调用：

```
box0.operator("mesh.test_extrusion", icon='MESH_DATA')
```

如图 4-5 所示。在面板的 `draw` 方法开始时，它创建一个包含一个列（`col0`）及其下方的框（`box0`）的布局。按钮被插入到这个框中。

```
class TEST_MESH_EDITING_PT_ToolPanel(bpy.types.Panel):
    bl_idname = "TEST_MESH_EDITING_PT_ToolPanel"
    bl_label = "TEST_MESH_EDITING"
    bl_space_type = 'VIEW_3D'
    bl_region_type = 'UI'
    bl_category = 'Tool'
    """Test Mesh Editing Tool"""
    def draw(self, context):
        layout = self.layout
        col0 = layout.column()
        box0 = col0.box()
        # --- SNIPPED ---
        box0.label(text="Test Extrusion")
        box0.operator("mesh.test_extrusion", icon='MESH_DATA')
        # --- SNIPPED ---
```

列表 [4-5]

在 UI 中作为面板的一部分将操作符公开为按钮

如第 2 章所述，为了完成插件以便 Blender 可以安装它，你必须创建 `register()` 和 `unregister()` 函数来注册和注销插件中包含的类，以及 `init_scene_vars()` 和 `delete_scene_vars()` 函数来初始化和删除插件使用的任何场景变量。

## BMesh 与 bpy.ops.mesh 操作符在网格编辑中的比较

Blender API 提供了两个模块用于以编程方式生成和编辑网格：`BMesh` 和 `bpy.ops.mesh`。在本节中，我们将探讨使用每个模块的一些优缺点。

`BMesh` 是 Blender 自 2.63 以来的网格编辑系统，具有支持 N-gons、刀片工具（编辑模式中的 K 键）利用 N-gons 以及从环切和细分中获得更干净的拓扑等主要改进。`BMesh` 模块通过 Blender 的 Python API 公开，允许脚本访问网格元素（顶点、边、面）及其连接数据。通过 `bmesh.ops` 模块，还可以通过 `BMesh` 模块提供网格编辑功能，如分割、连接、溶解等。

另一方面，你可以使用 `bpy.ops.mesh` 模块，它包含你在视图中通过快捷键或菜单点击手动调用的相同网格编辑操作。与其他 `bpy.ops` 操作符一样，`bpy.ops.mesh` 操作符仅返回一个包含表示其退出状态的标志的集合，如 `{'FINISHED'}`、`{'CANCELLED'}` 等。由于 `bpy.ops.mesh` 操作符不返回对可能已创建的任何附加几何形状的引用，例如从撕裂顶点或细分面的结果，因此你不能通过连续调用这些操作符来对网格的同一部分进行多次编辑，使用一个操作符的返回值作为下一个操作符的输入。例如，撕裂和移动顶点的操作符 `bpy.ops.mesh.rip_move` 不会返回撕裂产生的两个顶点；因此，如果你想要在它们之间创建一个边，你将不知道选择哪两个顶点。

此外，由于 `bpy.ops.mesh` 操作符旨在根据用户输入交互式地工作，你必须明确选择操作符要编辑的网格部分。在视图中查看网格并通过手动选择进行选择是直接的；然而，在脚本中执行相同的操作可能具有挑战性，特别是如果网格边界不是由明确的规则定义的话。

使用 `bpy.ops.mesh` 操作符的好处是，它们在脚本中的行为和产生的结果与手动建模时使用相应命令时相同。在某些情况下，这可以使它们比 `BMesh` 函数更容易学习和使用。

与 `bpy.ops.mesh` 操作符不同，`BMesh` 函数如分割、连接和溶解返回对新创建或已删除的网格数据的引用，因此你可以链式调用一系列 `BMesh` 方法调用，每个调用都引用并建立在其前一个调用结果的基础上。

`BMesh` 方法允许你传递一个输入网格元素列表（顶点、边或面），你打算让这些方法对其进行编辑，而不是像 `bpy.ops.mesh` 操作符那样必须事先逐个选择它们。

此外，`bmesh.ops`和`bmesh.utils`模块提供了与`bpy.ops.mesh`相同的大多数网格编辑操作。你可以使用`bmesh.utils`逐个操作网格元素，例如分割边、撕裂顶点等，而`bmesh.ops`提供了对一次操作较大网格部分的更高层次例程，例如桥接环、平滑顶点、内嵌区域等。

好消息是，你可以在同一脚本中使用`bpy.ops.mesh`和`bmesh`；然而，请注意，`bpy.ops.mesh`操作符有时可能会使`bmesh`依赖的一些引用无效，这需要更新或完全重新初始化`bmesh`实例。

## 使用 bmesh.ops 操作符创建原语

在本节中，我们将探讨如何使用`bmesh.ops`函数生成原语，如圆柱体、圆锥体、圆形、网格和立方体。如果您正在跟随文本编辑器进行操作，可以修改`mesh_editing_ops.py`以运行每个列表。如果您使用的是示例的扩展版本，只需按下“测试创建原语 BMesh”按钮即可一次性运行本节的所有列表。

在第一个示例中，我们将编写一个名为`create_cylinder_bmesh`的函数，如列表 4-6 所示，以生成圆柱体原语。`create_cylinder_bmesh`通过调用`get_placeholder_mesh_obj_and_bm`来创建一个具有空网格数据的占位符对象，并创建一个用于编辑的`bmesh`实例`bm`，然后通过`bm`调用`bmesh.ops.create_cone`向对象添加圆柱体。

```
def create_cylinder_bmesh(context, name="cylinder_bmesh", 
location=(0, 0, 0), radius1=1.5, radius2=1, 
segments=16, height=1):
bm, obj = get_placeholder_mesh_obj_and_bm(context, 
name, location)
bmesh.ops.create_cone(bm, cap_ends=True, 
cap_tris=False, segments=segments, 
radius1=radius1, radius2=radius2, depth=height)
bm.edges.ensure_lookup_table()
return bm, obj
Listing 4-6
使用 bmesh.ops.create_cone 生成圆柱体原语
```

让我们更详细地看看`bmesh.ops.create_cone`的参数。`cap_ends`设置为`True`，因此圆柱体的两端被面填充（而不是留下开口）。`cap_tris`设置为`False`，因此两端用 n-边形填充而不是三角形。`segments`控制用于近似圆形端盖的多边形边数，`radius1`和`radius2`决定它们的大小。`depth`控制圆柱体的高度。

由于`create_cylinder_bmesh`的调用者可能会在创建后访问圆柱体的边缘，因此在此处调用`bm.edges.ensure_lookup_table()`确保初始化并准备好`bm`的边缘查找表（`bm.edges`），以便进行索引。（回想一下，必须在第一次使用`bm.edges[<index>]`获取边缘以及通过`bm`进行编辑后调用`bm.edges.ensure_lookup_table()`，以避免出现`IndexError`。）

您可以通过将`radius1`或`radius2`的参数值设置为`0`来通过调用`create_cylinder_bmesh`生成圆锥体，如列表 4-7 中的示例所示。

```
def create_cone_bmesh(context, name="cone_bmesh", 
location=(0, 0, 0), radius=1, segments=16, height=1):
bm, obj = create_cylinder_bmesh(context, 
name=name, location=location, 
radius1=radius, radius2=0, 
segments=segments, height=height)
return bm, obj
Listing 4-7
通过将 radius2 设置为 0 使用 bmesh.ops.create_cone 生成圆锥体原语
```

您还可以编写一个函数，通过将`bmesh.ops.create_cone`的调用替换为`bmesh.ops.create_circle`的调用来生成圆形，如下所示：

```
bmesh.ops.create_circle(bm, cap_ends=True, segments=segments, 
radius=radius)
```

当`cap_ends`设置为`True`时，参数`cap_ends`填充圆形以形成一个 n-边形。

类似地，您可以通过在`bmesh.ops.create_cone`的位置调用`bmesh.ops.create_grid`来创建网格。例如，以下调用从 12x12 Blender 单位正方形创建一个 5x10 的网格：

```
bmesh.ops.create_grid(bm, x_segments=5, y_segments=10, size=6)
```

在此处，网格的`size`参数类似于圆形的半径，即从网格原点到任何一边的距离。`x_segments`和`y_segments`指定每个方向中的网格单元格数。`size`为 6 时，网格的每边有 12 个顶点，因此每个网格单元格是 12/5 x 12/10 单位或 2.4 x 1.2 单位。

最后，要生成立方体，您可以在`bmesh.ops.create_cone`的位置调用`bmesh.ops.create_cube`。例如，您可以通过以下方式创建每边为四个 Blender 单位的立方体：

```
bmesh.ops.create_cube(bm, size=4)
```

## 使用边缘环编辑网格

*边缘环*是一系列连接的边缘，如图 4-3 左侧所示。边缘环中的每个顶点都具有四个价（或度数）（有四个边缘连接到它）。*边缘环*由*极点*终止，极点是具有奇数价的顶点。*面环*由两个相邻边缘环之间的面形成。*边缘环*与边缘环类似，但由平行而不是串联的边缘组成。请注意，尽管它们被称为环和环，但这些术语更多的是一种惯例而不是定义，因为边缘或面的路径不必回到闭合的圆圈中。您可以在图 4-3 中看到边缘环、边缘环和面环的示例。

![](img/636976_1_En_4_Fig3_HTML.jpg)

三面板图像显示 3D 建模过程。第一面板，标记为“1”，显示一个带有突出显示边缘的几何形状。第二面板，标记为“2”，显示更多突出显示的边缘，表示进一步的细化。第三面板，标记为“3”，具有一个填充橙色调的区域，表示一个完成的区域。第二张图像中的面板“4”和“5”突出显示特定的顶点或感兴趣的点。该序列演示了 3D 网格编辑或建模的步骤。

图 4-3

边缘环、边缘环、面环、极点和价（度数）为 4 的顶点的示例。此处使用的网格是 Suzanne，可以在“添加”（Shift-A）➤“网格”➤“猴子”在对象模式或“网格”➤“猴子”在编辑模式下找到

当网格选择模式设置为边缘时，您可以使用 Alt 点击选择边缘环，使用 Ctrl-Alt 点击选择边缘环。当选择模式设置为面时，您可以使用 Alt 点击选择面环。

在建模有机形状时，特别是那些旨在进行动画的人体和动物，将边缘环结构化以遵循主题的自然轮廓和肌肉流动，将允许网格变形得更干净、更自然。例如，围绕人类网格的嘴巴排列同心边缘环将允许嘴巴更容易地扩张和收缩，以模仿言语动画中的唇部运动。

边缘环还允许建模者（或脚本！）快速选择和隔离网格的一部分进行编辑。例如，如果您有围绕眼窝的环，如图 4-3 中的 Suzanne 的情况，您可以通过 Shift-Alt 点击每个环上的一个边缘来选择环，然后使用 Smooth 平滑该区域。您还可以使用 Loop Cuts（Ctrl-R）在现有边缘环之间创建额外的边缘环以添加更多细节。

此外，您可以通过选择其横截面的环并从其重复拉伸来系统地扩展结构。例如，您可以通过选择肩部孔的环并沿手臂长度拉伸来创建手臂。

在本节中，我将向您展示如何使用 Python 中的边缘环自动化几个网格编辑任务，从选择边缘环开始，然后是连接相邻环、从所选环拉伸以及切割和滑动环。

### 选择边环和环

虽然可以通过逐个选择边来选择边环（例如，通过迭代`BMesh`顶点和它们的`link_edges`序列），但调用内置操作符`bpy.ops.mesh.loop_multi_select`来一次性选择所需的边环或环要容易得多。

你可以编写一个类似于列表 4-8 中所示的`select_edge_loops`函数，该函数选择给定列表`ref_edges`中每个边所包含的所有边环（或环）。

```
def select_edge_loops(bm, ref_edges, select_rings=False):
    bpy.ops.mesh.select_all(action='DESELECT')
    for re in ref_edges:
        re.select = True
    bpy.ops.mesh.loop_multi_select(ring=select_rings)
    loop_edges = []
    for e in bm.edges:
        if e.select:
            loop_edges.append(e)
    return loop_edges
```

**Listing 4-8**
使用 `bpy.ops.mesh.loop_multi_select` 选择边环

回想一下，你可以通过 Alt 点击属于边环的一个边来选择该边环（或通过 Ctrl-Alt 点击来选择边环），按住 Shift 将允许你选择多个边环或环，或添加到现有选择。`select_edge_loops`的行为就像你在`ref_edges`中的每个边都进行了 Shift-(Ctrl)-Alt 点击。

`select_edge_loops`首先取消选择所有（A 键），然后选择`ref_edges`中的每个边，在调用`bpy.ops.mesh.loop_multi_select`以选择当前选定的边所包含的所有边环之前。注意，当`ring`为`False`时，操作符将选择边环，否则选择边环。

尽管`bpy.ops.mesh.loop_multi_select`不返回所选边环所属的边，但你可以在`bpy.ops.mesh.loop_multi_select`调用之后迭代所有边，并将选中的边累积到一个列表中。

列表 4-9 中的示例显示了如何使用`select_edge_loops`来选择由列表 4-6 中的`create_cylinder_bmesh`生成的圆柱体两端的边环。如果你正在运行示例的扩展版本，请按“测试获取和选择边环”按钮来运行列表 4-9 和 4-10。

```
def test_select_edge_loops(context):
    context.tool_settings.mesh_select_mode = [False, True, False]
    bm, obj = create_cylinder_bmesh(context,
        name="test_select_edge_loops",
        location=(0, 0, 0), radius1=1.5,
        radius2=1, segments=8, height=2)
    loop_edges = select_edge_loops(bm,
        ref_edges=[bm.edges[0], bm.edges[1]],
        select_rings=False)
    bmesh.update_edit_mesh(obj.data)
```

**Listing 4-9**
选择圆柱体两端的边环

由于边#0 是围绕圆柱体底部的环的一部分，而边#1 是围绕圆柱体顶部的环的一部分，因此`select_edge_loops`将选择这两个环，如图 4-4 的左侧所示。你可以通过使用垂直边和`select_rings=True`来选择围绕圆柱体筒身的边环（如图 4-4 的右侧所示）：

![img/636976_1_En_4_Fig4_HTML.jpg](img/636976_1_En_4_Fig4_HTML.jpg)

该图像显示了建模软件界面中的两个 3D 多边形形状。左侧形状是一个实心、棕色圆柱体，边缘突出显示为黄色，顶点编号。右侧形状是类似圆柱体的线框视图，也带有黄色边缘和编号顶点。两个形状都位于一个带有红色和绿色轴的网格上。

**图 4-4**

边环（左侧）和边环（右侧）作为运行列表 4-9 的结果被选中

```
select_edge_loops(bm, ref_edges=[bm.edges[2]],
    select_rings=True)
```

**提示**

回想一下，在第 3 章中，一旦你已检查了编辑➤首选项…➤界面➤开发者额外选项，你将有权访问启用显示所选顶点、边和/或面索引的选项（此选项位于网格编辑模式叠加➤开发者➤索引）。我们还在第 3 章中讨论了如何使用 Python 启用此选项。

你可以使用`select_edge_loops`来选择由边环包围的网格部分（例如，Suzzane 的眼窝）以准备调用作用于当前所选网格部分的另一个操作符，如`bpy.ops.mesh.vertices_smooth()`。你还可以直接操作`select_edge_loops`返回的所选边，例如缩放它们。

`select_edge_loops`返回一个未排序的边列表，这些边是所选边环的一部分；然而，你不知道哪些边属于哪个环。这提出了一个问题，因为有时你需要按环逐个编辑，而不是一次性编辑所有环。

你可以编写一个类似于列表 4-10 中的`get_edge_loops`函数，该函数一次选择一个环，因此它可以记录每个环中的哪些边。

```
def get_edge_loops(bm, ref_edges, select_rings=False):
    loops = []
    for re in ref_edges:
        bpy.ops.mesh.select_all(action='DESELECT')
        re.select = True
        bpy.ops.mesh.loop_multi_select(ring=select_rings)
        this_loop = []
        for e in bm.edges:
            if e.select:
                this_loop.append(e)
        loops.append(this_loop)
        bpy.ops.mesh.select_all(action='DESELECT')
    return loops
```

**Listing 4-10**
按环逐个检索边环的构成边

对于你想要找到的每个环中的边，在选中该边之前取消选择所有边，以确保它是唯一被选中的，然后使用`bpy.ops.mesh.loop_multi_select`来选择该边所属的环（或环）。由于此时环是唯一被选中的，因此找到环中的边与找到所选边相同——因此，我们通过迭代所有边并将选中的边累积到列表中（`this_loop`）来实现。然后，我们将环（`this_loop`）添加到所有环的列表（`loops`）中，并重复此过程以处理其余给定的边（`ref_edges`）。

以下示例（列表 4-11）显示了如何使用`get_edge_loops`（列表 4-10）来检索并打印由列表 4-6 中的`create_cylinder_bmesh`创建的圆柱体顶部和底部的环的边的索引。

```
def test_get_edge_loops(context):
    bm, obj = create_cylinder_bmesh(context,
        name="test_get_edge_loops",
        location=(0, 0, 0), radius1=1.5, radius2=1,
        segments=8, height=2)
    bmesh.update_edit_mesh(obj.data)
    loops = get_edge_loops(bm, ref_edges=[bm.edges[0],
        bm.edges[1]], select_rings=False)
    for l in loops:
        print(str([e.index for e in l]))
```

**Listing 4-11**
使用 `get_edge_loops` 获取圆柱体两端两个边环的索引

在运行列表 4-11 之后，你应该在系统控制台（窗口➤切换系统控制台）中看到类似以下内容：

```
[0, 4, 7, 10, 13, 16, 19, 22]
[1, 5, 8, 11, 14, 17, 20, 23]
```

你可以验证这两个索引列表与图 4-4 左侧所示的两个所选边环相匹配，顺序为从底部到顶部。

通过按环逐个检索一组边环，你可以控制如何单独调整每个环，以及相对于彼此的相对比例，同时保持整个区域由该组边环整体表示的比例。例如，当你正在塑造角色上的手臂时，你可以通过编辑每个区域的环来精细调整二头肌、前臂和手腕的轮廓，同时保持整个手臂的相对比例。

### 桥接边缘环

通常，对于更复杂的模型，我们会将主题分解成部分，并分别对各个部分进行建模。将两个组成网格拼接在一起的一种常见方法是通过调整每个部分的边界顶点数量以匹配，然后通过桥接边缘环将两个部分连接起来。在本节中，我们将探讨如何通过利用 `bpy.ops` 和 `bmesh.ops` 模块中的内置操作来编写桥接边缘环的脚本函数。

#### 生成边缘环堆栈

为了设置桥接环的几何形状，我编写了一个名为 `create_loop_stack` 的函数，该函数生成垂直堆叠的圆形边缘环，如图 4-12 所示。

```
def create_loop_stack(context, name="loop_stack_bmesh", location=(0, 0, 0), radius=1, num_loops=2, loop_segments=16, level_height=1):
    bm, obj = get_placeholder_mesh_obj_and_bm(context, name, location)
    for i in range(num_loops):
        bmesh.ops.create_circle(bm, cap_ends=False, segments=loop_segments, radius=radius)
    bm.verts.ensure_lookup_table()
    for i in range(1, num_loops, 1):
        for v in bm.verts[loop_segments*i:loop_segments*(i+1)]:
            v.co[2] += level_height*i
    bm.edges.ensure_lookup_table()
    return bm, obj
```

Listing 4-12 生成边缘环堆栈

该函数使用 `get_placeholder_mesh_obj_and_bm` 来创建一个具有空网格数据和 `bmesh` 实例 `bm` 的占位符对象，以便对其进行编辑，然后通过 `bm` 向对象添加指定数量的未填充圆圈，每个圆圈具有给定的段数（`loop_segments`）和 `radius`。

目前，这些圆圈都位于相同的位置，相互重叠，所以下一步是将它们分开并排列成垂直堆栈。我们将保持第一个环（索引为 0 的圆圈）在原地，并将其余的环向上移动，通过偏移每个环中顶点的 Z 坐标（`v.co[2]`）来实现，根据环在堆栈中的级别（`i`）以及每个级别的高度（`level_height`）。

环（圆圈）是通过 `bm` 顺序添加的，因此其组成顶点也按顺序列在 `bm.verts` 中。由于每个环具有相同数量的段数，我们可以根据环的索引推断出每个环组成顶点的索引。例如，如果每个环有八个段，那么第一个环（索引 `i = 0`）有 `bm.verts[0]` 到 `bm.verts[7]` 或 `bm.verts[0:8]`，第二个环（索引 `i = 1`）有 `bm.verts[8]` 到 `bm.verts[15]` 或 `bm.verts[8:16]`，依此类推。最后，调用 `bm.edges.ensure_lookup_table()` 确保已初始化 `bm.edges` 并准备好进行查找。

图 4-13 展示了如何使用 `create_loop_stack` 创建由五个边缘环组成的网格，每个环的半径为 1.5 Blender 单位，有八个段，相邻的每一对环相距两个 Blender 单位。如果您正在运行示例的扩展版本，可以按“测试创建 BMesh 原始形状”按钮来运行图 4-13。图 4-13 的结果如图 4-5 所示。

![](img/636976_1_En_4_Fig5_HTML.jpg)

一系列四个 3D 六边形形状在深色网格背景上垂直排列。每个六边形用橙色勾勒，并带有蓝色编号的顶点，指示在 3D 建模软件中进行潜在操作或编辑的点。六边形似乎处于不同的位置或方向，表明了一种进展或转换。

图 4-5 调用图 4-13 的结果——一个由五个边缘环组成的网格对象，这些环相距两个 Blender 单位。每个环的半径为 1.5 Blender 单位，有 8 个段

```
def test_create_loop_stack(context):
    _, obj = create_loop_stack(context, name="loop_stack_bmesh", location=(0, 0, 0), radius=1.5, num_loops=5, loop_segments=8, level_height=2)
    bmesh.update_edit_mesh(obj.data)
```

Listing 4-13 通过调用 `create_loop_stack` 生成边缘环堆栈的示例

一旦生成了环堆栈，您可以通过桥接环来制作一个圆柱体，作为所有具有底层圆柱轮廓的模型的基座，例如建筑柱子、桶、可乐瓶、沙漏、手臂和腿等。您还可以修改 `create_loop_stack` 以使用除圆形以外的形状作为堆栈的单位，或者为每个环添加 X 和 Y 偏移量，而不是仅仅垂直堆叠，以制作螺旋、瀑布等。

#### 使用 bmesh 和 bpy 操作桥接边环

Blender 提供了通过 `bmesh` 和 `bpy` 模块桥接边环的内置操作符。我们将首先通过 `bmesh` 举例说明。列表 4-14 中的 `bridge_loops_bmesh` 函数使用 `bmesh.ops.bridge_loops` 来桥接边环并检索新创建的几何体。

```
def bridge_loops_bmesh(bm, ref_edges):
    edges_in_loops = select_edge_loops(bm, ref_edges)
    new_geom = bmesh.ops.bridge_loops(bm, edges=edges_in_loops)
    return new_geom['faces'], new_geom['edges']
```

Listing 4-14 通过调用 `bmesh.ops.bridge_loops` 桥接边环

`bridge_loops_bmesh` 接受两个参数——第一个是 `bm`，你想要编辑的对象的 `BMesh` 实例；第二个是 `ref_edges`，它是一个表示你想要桥接的环的边列表（每个环至少有一个组成边）。

在这里，我们使用了列表 4-8 中的 `select_edge_loops` 函数来选择环并检索它们的边，这些边随后被传递给 `bmesh.ops.bridge_loops` 以执行桥接。

`bmesh.ops.bridge_loops` 通过 Python 字典（`new_geom`）返回桥接过程创建的新几何体，其中 `new_geom['faces']` 是新面的列表，`new_geom['edges']` 是新边的列表。

列表 4-15 展示了如何使用 `bridge_loops_bmesh` 将 `create_loop_stack`（列表 4-12）生成的环堆叠对象转换为开口圆柱。如果你正在运行示例的扩展版本，你可以按“测试桥接边环”按钮来调用列表 4-15 和 4-16。

```
def test_bridge_loops_bmesh(context):
    num_loops = 5
    num_segments = 8
    bm, stack_obj = create_loop_stack(context, name="test_bridge_loops_bmesh", location=(0, 0, 0), radius=1.5, num_loops=num_loops, loop_segments=num_segments, level_height=2)
    loop_ref_edges = [bm.edges[i*num_segments] for i in range(num_loops)]
    resulted_faces, resulted_edges = bridge_loops_bmesh(bm, loop_ref_edges)
    bmesh.update_edit_mesh(stack_obj.data)
```

Listing 4-15 使用 `bridge_loops_bmesh` 桥接由 `create_loop_stack` 生成的环

由于每个环都有相同数量的段，第一个环（索引 0）有边 `bm.edges[0:num_segments]`，第二个环（索引 1）有 `bm.edges[num_segments:2*num_segments]`，依此类推。因此，以下行

```
loop_ref_edges = [bm.edges[i*num_segments] for i in range(num_loops)]
```

抓取每个环的第一个边并将它们累积到一个列表（`loop_ref_edges`）中，然后作为参考传递给 `bridge_loops_bmesh` 以桥接环（在这种情况下，所有环）。

请注意，`bridge_loops_bmesh` 按照环给出的顺序创建面和边（在这种情况下，从下往上）。你可以通过索引的增加方式来判断这一点，因为索引反映了面和边创建的顺序（较小的索引先创建）。

如果你不需要访问桥接过程创建的面和边，你可以使用 `bpy.ops.mesh.bridge_edge_loops` 来执行桥接，如列表 4-16 所示，这相当于使用 Alt-click 选择边环，然后选择 *Edge* ➤ *Bridge Edge Loops*。

```
def bridge_loops_bpy(bm, ref_edges):
    select_edge_loops(bm, ref_edges)
    bpy.ops.mesh.bridge_edge_loops()
```

**Listing 4-16**
通过调用 `bpy.ops.mesh.bridge_edge_loops` 桥接边环

要测试列表 4-16，你只需将列表 4-15 中的以下行

```
resulted_faces, resulted_edges = bridge_loops_bmesh(bm, loop_ref_edges)
```

替换为

```
bridge_loops_bpy(bm, loop_ref_edges)
```

运行列表 4-15 的结果如图 4-6 左侧所示。将列表 4-15 中的 `bridge_loops_bmesh` 调用替换为 `bridge_loops_bpy` 的结果如图 4-6 右侧所示。你可以看到这两个是相同的。

![](img/636976_1_En_4_Fig6_HTML.jpg)

在深色背景上并排显示了两个带有网格覆盖的 3D 圆柱模型。每个圆柱被分割成多个矩形面，蓝色数字表示每个面上的顶点索引。圆柱的边缘用黄色突出显示，强调几何结构。场景看起来像是来自 3D 建模软件，展示了圆柱的详细网格拓扑。

**图 4-6**

左侧：运行列表 4-15 的结果。右侧：将列表 4-15 中的 `bridge_loops_bmesh` 调用替换为 `bridge_loops_bpy` 的结果。你可以看到这两个是相同的

#### 扩展边环

扩展是一种很好的方法，可以将具有沿长度方向形状相似的横截面的网格“生长”，例如那些大致呈圆柱形或管状的，如消防栓或号角。在本节中，我将向您展示如何通过利用两个内置操作符在 Python 中实现扩展，并通过使用扩展生成一个有趣的锯齿形号角状网格来应用这些概念。如果你正在跟随示例的扩展版本，你可以按“测试扩展”按钮来调用本节中的列表 4-18 和 4-20。

##### 使用 `bpy.ops.mesh` 操作符进行挤出

如果你只是想沿着给定方向挤出边环一次，而不进行缩放或旋转，最简单的方法是使用内置操作符 `bpy.ops.mesh.extrude_region_move`，如列表 4-17 所示。

```
def loop_extrude_region_move(bm, ref_edge, direction):
    select_edge_loops(bm, [ref_edge], select_rings=False)
    bpy.ops.mesh.extrude_region_move(
        TRANSFORM_OT_translate={"value": direction})
```

**Listing 4-17**
如何使用 `bpy.ops.mesh.extrude_region_move` 进行挤出

该函数使用列表 4-8 中的 `select_edge_loops` 来选择 `ref_edge` 所属的边环，然后使用 `bpy.ops.mesh.extrude_region_move` 沿给定的 `direction`（一个 `Vector`）挤出环。按照我们之前的惯例，`bm` 是你打算编辑的对象的 `BMesh` 实例。

列表 4-18 展示了如何使用 `loop_extrude_region_move` 将圆挤出成圆柱。

```
def test_loop_extrude_region_move(context):
    bm, obj = create_circle_bmesh(context,
        name="test_loop_extrude_region_move",
        location=(0, 0, 0), radius=1, segments=8)
    loop_extrude_region_move(bm, ref_edge=bm.edges[0],
        direction=Vector((1, 1, 2)))
    bmesh.update_edit_mesh(obj.data)
```

**Listing 4-18**
如何使用 `loop_extrude_region_move` 将圆挤出成圆柱

创建一个圆（如“使用 `bmesh.ops` 操作符创建原语”部分所述），然后沿 `Vector((1, 1, 2))` 的方向挤出，使圆向上移动两个单位，并在 X 和 Y 方向上水平移动一个单位。请注意，圆的边——在本例中，第一个边 `bm.edges[0]`（但可以是任何其他边）——用于识别我们希望挤出的环。你可以看到运行列表 4-18 的结果如图 4-7。

![](img/636976_1_En_4_Fig7_HTML.jpg)

3D 建模软件界面在网格上显示三个几何形状。在左侧，一个扁平的六边形形状位于网格上。在中间，一个倾斜的圆柱形状，其底部为六边形，并以编号顶点突出显示。在右侧，一个高而曲折的结构向上延伸，由连接的角段组成。背景是暗的，强调形状。

**图 4-7**

左侧：挤出前的 `create_circle_bmesh` 创建的圆。中间：调用 `loop_extrude_region_move` 沿给定向量挤出圆的结果（列表 4-18）。右侧：通过重复移动圆的副本、缩放和连接环进行挤出的结果（列表 4-20）

##### 通过移动环的副本并将其连接到它进行挤出

如果你想要更精细地控制挤出过程，例如有选项可以缩放每个挤出段，你可以编写一个类似于列表 4-19 中的 `extrude_edge_loop_copy_move` 函数，该函数将过程分解为几个步骤——复制环，对副本执行所需的变换，然后将原始环连接到副本。

```
def extrude_edge_loop_copy_move(bm, ref_edge, direction,
                                scale_factor):
    select_edge_loops(bm, [ref_edge], select_rings=False)
    bpy.ops.mesh.duplicate()
    bpy.ops.transform.translate(value=direction)
    bpy.ops.transform.resize(value=scale_factor)
    new_edge_loop = []
    for e in bm.edges:
        if e.select:
            new_edge_loop.append(e)
    bridge_loops_bpy(bm, [new_edge_loop[0], ref_edge])
    for e in new_edge_loop:
        e.select = False
    return new_edge_loop
```

**Listing 4-19**
通过移动边环的副本、缩放并将其连接到原始环进行挤出

该函数使用列表 4-8 中的 `select_edge_loops` 来选择打算挤出的环，通过 `bpy.ops.mesh.duplicate()`（与 Shift-D 相同）复制环的副本，然后沿给定的 `direction`（`bpy.ops.transform.translate(value=direction)`）移动副本，并根据给定的 `scale_factor`（`bpy.ops.transform.resize(value=scale_factor)`）缩放它。

此时，环副本是唯一被选择的东西；因此，你可以通过迭代所有边并查找选中的边来找到环的边。

通过使用列表 4-16 中的 `bridge_loops_bpy` 函数将原始环连接到副本来形成挤出。

通过重复调用列表 4-19 并使用不同的方向和缩放，你可以生成一些有趣的形状。列表 4-20 中的例子就是这样，通过交替方向和减小缩放，形成了锯齿状、角状形状。

```
def test_extrude_edge_loop_copy_move(context):
    bm, obj = create_circle_bmesh(context,
        name="test_extrude_copy_move",
        location=(0, 3, 0), radius=1, segments=8)
    ref_edge = bm.edges[0]
    num_extrusions = 5
    for i in range(num_extrusions):
        direction = Vector((1,1,1.5)) if i%2 == 0 \
            else Vector((1,-1,1.5))
        scale = Vector((0.75,0.5,1)) if i%2 == 0 \
            else Vector((0.5,0.75,1))
        new_loop = extrude_edge_loop_copy_move(bm,
            ref_edge,direction,scale)
        ref_edge = new_loop[0]
    bmesh.update_edit_mesh(obj.data)
```

**Listing 4-20**
重复挤出和编辑在先前挤出顶部形成的新环

创建一个圆（如“使用 `bmesh.ops` 操作符创建原语”部分所述），并将其用作初始横截面进行挤出。

每次我们想要挤出一个新的部分时，我们都会从先前挤出顶部最上面的环中抓取一个边（在本例中是第一个边，但可以是任何其他边）来指示我们想要从哪里开始挤出。对于第一次挤出，要挤出的环是初始圆。

为了使挤出的段看起来像锯齿状，我们在每次挤出之间交替正负 Y 方向的方向。为了使它们像角状，我们使用小于 1.0 的缩放因子，因此每次挤出横截面都会变小。你可以看到运行列表 4-20 的结果在图 4-7 的右侧。

#### 移动、添加和滑动环

环切割和滑动非常适合添加细节和调整网格的轮廓。每个边环或环就像网格相邻部分之间的控制点或关节。你可以旋转或缩放环和环来调整底层网格的曲率。如果你在需要编辑的地方没有边可以工作，你可以通过在相邻环之间进行环切割来添加更多环，或者将环上下滑动到所需的位置。在本节中，我将向你展示如何通过利用两个内置操作符从脚本函数中执行环切割和滑动。如果你正在跟随示例的扩展版本，请按“Test Offset Cut Loop Slide”按钮来运行列表 4-22 和 4-24。

##### 偏移循环滑动

您可以使用如列表 4-21 中所示的 `offset_loop_slide` 函数来偏移并从现有循环滑动。

```python
def offset_loop_slide(context, bm, ref_edge, slide_distance):
    select_edge_loops(bm, [ref_edge], select_rings=False)
    context_override = get_context_override(context,
        'VIEW_3D', 'WINDOW')
    with bpy.context.temp_override(**context_override):
        bpy.ops.mesh.offset_edge_loops_slide(
            TRANSFORM_OT_edge_slide={"value": slide_distance})
```

列表 4-21
使用 `bpy.ops.mesh.offset_edge_loops_slide` 执行偏移循环滑动

列表 4-8 中的 `select_edge_loops` 用于选择要滑动的边循环，内置操作符 `bpy.ops.mesh.offset_edge_loops_slide` 用于根据给定的 `slide_distance` 滑动循环。请注意，`bpy.ops.mesh.offset_edge_loops_slide` 的 `poll` 方法需要上下文覆盖，以便在从文本编辑器和其他 Blender 区域（我们将在列表 4-23 中更详细地查看 `get_context_override`）运行时，使其看起来像是从 3D 视口调用的操作符。

列表 4-22 展示了一个示例，通过使用函数 `create_loop_stack`（列表 4-12）和 `bridge_loops_bmesh`（列表 4-14）创建一个圆柱体，然后调用 `offset_loop_slide`（列表 4-21）从圆柱底部的第一个边循环滑动 0.2 Blender 单位。您可以在图 4-8 中可视化列表 4-22 的运行结果。

![img/636976_1_En_4_Fig8_HTML.jpg](img/636976_1_En_4_Fig8_HTML.jpg)

三个 3D 圆柱模型显示在网格背景上。左侧的圆柱体用橙色突出显示，并标有编号的顶点，表示在 3D 建模软件中的选择。中间和右侧的圆柱体为灰色，用蓝色数字标记顶点。黄色线条围绕每个圆柱体，显示边循环。场景说明了 3D 建模中的顶点和边选择。

图 4-8

左侧和中间：列表 4-22 中的偏移循环滑动前后的圆柱体。右侧：列表 4-25 中的循环切割和滑动后的圆柱体。

```python
def test_offset_loop_slide(context):
    num_loops = 5
    num_segments = 8
    bm, stack_obj = create_loop_stack(context,
        name="test_offset_loop_slide", location=(0, 0, 0),
        radius=1.5, num_loops=num_loops,
        loop_segments=num_segments, level_height=2)
    loop_ref_edges = [bm.edges[i*num_segments] for i in
        range(num_loops)]
    resulted_faces, resulted_edges = bridge_loops_bmesh(
        bm, loop_ref_edges)
    bmesh.update_edit_mesh(stack_obj.data)
    offset_loop_slide(context, bm,
        ref_edge=loop_ref_edges[1], slide_distance=0.2)
    bmesh.update_edit_mesh(stack_obj.data)
```

列表 4-22
对圆柱底部的第一个循环执行偏移循环滑动

##### 覆盖上下文

一些 `bpy.ops.mesh` 和 `bpy.ops.transform` 操作符具有 `poll` 方法，需要传入的上下文满足某些条件，例如当前屏幕区域类型是 3D 视口，或活动对象处于编辑模式等。通常，当您手动建模时，这不是问题，因为您只能在 3D 视口内的编辑模式下访问这些操作符；因此，上下文始终是操作符所期望的。然而，当您尝试在脚本中使用相同的操作符来自动化网格编辑任务时，您可能从任何地方调用它们，例如从文本编辑器中打开的脚本，从 Python 控制台中输入的代码，或从 UV 编辑器中的插件。如果没有适当的上下文，您将遇到错误。

为了解决这个问题，我们将编写辅助函数 `get_context_override`，如列表 4-23 中所示，以创建上下文的修改版本，并将其传递给 `bpy.ops.mesh` 和 `bpy.ops.transform` 操作符，以满足它们的 `poll` 方法的期望。

```python
def get_context_override(context, area_type, region_type):
    override = context.copy()
    for area in override['screen'].areas:
        if area.type == area_type:
            override['area'] = area
            break
    for region in override['area'].regions:
        if region.type == region_type:
            override['region'] = region
            break
    return override
```

列表 4-23
创建上下文覆盖的辅助函数

`get_context_override` 创建传入的 `context` 的副本，作为创建 `override` 的基础，然后设置覆盖的激活区域为给定的区域类型，并设置覆盖的激活区域为给定的区域类型。例如，以下对 `get_context_override` 的调用创建了一个具有 3D 视口作为活动屏幕区域的上下文覆盖：

```python
get_context_override(context, 'VIEW_3D', 'WINDOW')
```

然后，您可以使用修改后的上下文调用操作符，以满足其 `poll` 方法的需求。例如，如您在列表 4-21（部分复制如下）中看到的，要从 Blender 的除 3D 视口以外的区域调用 `bpy.ops.mesh.offset_edge_loops_slide` 操作符，您必须创建一个具有 3D 视口作为活动区域的上下文覆盖，如下所示：

```python
context_override = get_context_override(context,
    'VIEW_3D', 'WINDOW')
with bpy.context.temp_override(**context_override):
    bpy.ops.mesh.offset_edge_loops_slide(
        TRANSFORM_OT_edge_slide={"value": slide_distance})
```

##### 循环切割与滑动

为了对给定距离进行循环切割并滑动新切割的环，你可以编写一个类似于列表 4-24 中所示的 `loop_cut_slide` 函数。

```
def loop_cut_slide(context, ref_edge, num_cuts, slide_distance):
    context_override = get_context_override(context, 'VIEW_3D', 'WINDOW')
    with bpy.context.temp_override(**context_override):
        bpy.ops.mesh.loopcut_slide(MESH_OT_loopcut={
            "number_cuts": num_cuts, "object_index": 0,
            "edge_index": ref_edge.index,
            "mesh_select_mode_init": (False, True, False)},
            TRANSFORM_OT_edge_slide={"value": slide_distance})

Listing 4-24
执行指定数量的循环切割，并将切割滑动到指定距离
```

内置操作符 `bpy.ops.mesh.loopcut_slide`（在编辑模式下相当于 `Ctrl-R`）用于执行切割（`s`）并在给定 `slide_distance` 后滑动新环。请注意，`bpy.ops.mesh.loopcut_slide` 还有一个 `poll` 方法，它需要一个上下文覆盖来使其看起来像是从 3D 视口调用的，当从文本编辑器和其他 Blender 区域运行时（参见列表 4-23 中的 `get_context_override`）。`num_cuts` 是要执行的循环切割次数，`ref_edge` 是最接近且 *垂直* 于应进行循环切割的位置的边。`slide_distance` 是滑动新环的距离。

列表 4-25 展示了使用 `loop_cut_slide`（列表 4-24）在拉伸圆柱网格上执行循环切割和滑动的示例。您可以在图 4-8 的右侧可视化列表 4-25 的结果。

```
def test_loop_cut_slide(context):
    num_segments = 8
    bm, obj, loops = create_cylinder_by_extrusion(context,
        name="test_loop_cut_slide", location=(0, -7, 0),
        radius=2, segments=num_segments, num_levels=3)
    bpy.ops.mesh.select_all(action='DESELECT')
    ref_edge_index = loops[1][-1].index + 1
    loop_cut_slide(context, ref_edge=bm.edges[ref_edge_index],
        num_cuts=2, slide_distance=0.3)
    bmesh.update_edit_mesh(obj.data)

Listing 4-25
通过调用 loop_cut_slide（列表 4-24）在拉伸圆柱网格上执行循环切割和滑动
```

我们首先以类似于列表 4-20 的方式创建一个圆柱网格——我们反复复制基圆，将其向上移动，然后将其与前面的圆桥接起来。这次，我们不是对拉伸的每个“级别”进行缩放和方向改变，而是向上拉伸而不进行缩放以创建一个基本圆柱。我们将在下一节更详细地查看 `create_cylinder_by_extrusion`。现在，只需知道我们想以这种方式拉伸圆柱，这样我们就可以跟踪横截面边环的位置，因此可以轻松确定在哪里进行循环切割。

当你执行循环切割时，`ref_edge` 需要是与预期切割最接近的 *垂直* 边；因此，为了在两个横截面环之间添加水平切割，你需要 `ref_edge` 是这两个环之间的垂直边，这正是 `loops[1][-1].index + 1` 所做的——因为 `loops[1]` 是从底部起的第二个环，`loops[1][-1]` 是该环的最后一个边，当你偏移其索引时，你得到一个位于两个环之间的垂直边。

有了 `ref_edge`，要执行循环切割和滑动，你只需调用 `loop_cut_slide`（列表 4-24）并指定所需的 `num_cuts` 和 `slide_distance`。

###### 通过使用 extrude_edge_loop_copy_move 重复拉伸圆来生成圆柱网格

我们将更详细地查看列表 4-26 中的函数 `create_cylinder_by_extrusion`，我们在上一节中使用它来创建一个圆柱网格以进行循环切割实验。

我们首先创建一个圆（如“使用 `bmesh.ops` 操作符创建原语”部分所述），并将其用作第一个横截面环以拉伸。在每一步中，我们复制前一次拉伸的顶部环，沿着方向 `Vector((0, 0, level_height))` 移动副本，如果需要，则缩放副本，然后将副本桥接到前一次拉伸以形成新的部分。

在这个例子中，方向 `Vector((0, 0, level_height))` 指向正 Z 方向，缩放均匀为 1 (`Vector((1, 1, 1))`)，因此对于每个新的部分，我们只是复制圆，向上移动一个固定的距离（`level_height`），然后将其桥接到前面的圆，因此创建了一个基本圆柱。

```
def create_cylinder_by_extrusion(context,
    name="cylinder_extruded_bmesh", location=(0, 0, 0),
    radius=1, segments=8, num_levels=2, level_height=2):
    bm, obj = create_circle_bmesh(bpy.context, name=name,
        location=location, radius=radius, segments=segments)
    bm.verts.ensure_lookup_table()
    seed_edge = bm.edges[0]
    direction = Vector((0, 0, level_height))
    scale = Vector((1, 1, 1))
    loops = []
    for i in range(num_levels):
        new_loop = extrude_edge_loop_copy_move(bm,
            seed_edge, direction, scale)
        seed_edge = new_loop[0]
        loops.append(new_loop)
    bm.edges.ensure_lookup_table()
    return bm, obj, loops

Listing 4-26
通过在 +Z 方向上以固定间隔重复复制和移动圆来创建基本圆柱网格
```

如前所述，通过拉伸生成网格可以使你跟踪横截面环的位置，例如，形成角色的手臂的环；因此，你将知道在哪里执行循环切割和滑动来对网格的该部分进行塑形。

## 合并和分割网格元素

有时你可能需要通过撕裂一些顶点在网格中创建一个开口，以便将其连接到另一个部分或通过合并它们来消除冗余顶点。面也可以有策略地连接或分割，以重新引导边流以获得更干净的拓扑。

### 合并顶点

在本节中，我将向您展示如何使用 `BMesh` 和 `bpy` 操作符在 Python 中合并顶点。如果您正在跟随示例的扩展版本，您可以按“Test Merge Verts”按钮运行本节中的所有示例。

#### 使用 bmesh.ops.weld_verts 合并顶点

我们将首先查看用于合并顶点的内置操作符 `bmesh.ops.weld_verts`，它有两个参数，一个 `BMesh` 实例 `bm`，用于指定要合并顶点的对象，以及一个 Python 字典 `targetmap`，它规定了哪些顶点要合并到哪些顶点，如列表 4-27 所示。

```
def test_merge_verts_bmesh(context):
    bm, obj = create_grid_bmesh(context,
        name="test_merge_verts_bmesh",
        location=(-5, 0, 0), x_segments=5,
        y_segments=6, size=3)
    context.tool_settings.mesh_select_mode = [True, False, False]
    bm.verts.ensure_lookup_table()
    from_list = [bm.verts[i] for i in range(1, 4, 1)]
    to_list = [bm.verts[i] for i in range(6, 9, 1)]
    target_map = {from_list[i]: to_list[i] for i in range(3)}
    bmesh.ops.weld_verts(bm, targetmap=target_map)
    bmesh.update_edit_mesh(obj.data)

Listing 4-27
使用 bmesh.ops.weld_verts 合并顶点
```

我们首先创建一个网格（通过使用列表 4-6 中的 `create_cylinder_bmesh` 的变体，但调用 `bmesh.ops.create_grid` 代替），以便有一些顶点可以操作。将网格选择模式更改为顶点，以便在合并后可以看到顶点索引。由于我们将在创建后第一次引用这些顶点，因此调用 `bm.verts.ensure_lookup_table()` 确保顶点查找表 `bm.verts` 已初始化并准备好索引。

接下来，我们将形成字典 `target_map` 来规定哪些顶点将合并到哪些顶点——在这种情况下，顶点 1 合并到顶点 6，2 合并到 7，3 合并到 8。换句话说，字典的 *键* 是我们要合并的顶点，而 *值* 是我们要合并到的顶点。然后，剩下的只是调用 `bmesh.ops.weld_verts` 并传递 `target_map` 来执行合并。您可以在图 4-9 中看到运行列表 4-27 的结果。

![](img/636976_1_En_4_Fig9_HTML.jpg)

该图像显示在深色背景上有编号的正方形网格。左边的网格总共有 32 个正方形，底部左角缺少一个角落正方形，而右边的网格是一个完整的 5x5 网格，有 25 个正方形。每个正方形按顺序编号从 0 到 49，从每个网格的底部左角开始。网格用橙色勾勒，交叉处有蓝色点。

图 4-9

将顶点 1、2 和 3 合并到顶点 6、7 和 8。合并前的网格显示在右侧，合并后的结果显示在左侧

请注意，在图 4-9 中，合并后顶点的索引 ***没有*** 保留（换句话说，合并后顶点的索引已更改，无论顶点是否参与合并）。一般来说，请注意，许多移除或引入新几何形状的网格操作都可能导致索引发生变化。因此，而不是将顶点的索引存储在变量中以供以后引用，您应该查找顶点，将顶点本身存储在变量中，并在以后通过该变量引用，如下面的假设示例所示：

```
v0 = bm.verts[0]
# 在这里通过 bm 进行一些编辑…
v0.co[2] += 5
```

我们查找索引为 0 的顶点并将其存储在变量 `v0` 中，这样我们就可以使用 `v0` 而不是将其作为 `bm.verts[0]`（其索引可能不再是 0）来引用该顶点。

#### 使用 `bpy.ops.mesh.merge` 合并顶点

您还可以使用 `bpy` 操作符 `bpy.ops.mesh.merge` 来编写合并顶点的函数，如列表 4-28 中所示的 `merge_verts_bpy`。

```
def merge_verts_bpy(target_map, merge_type='CENTER'):
    for v_from, v_to in target_map.items():
        bpy.ops.mesh.select_all(action='DESELECT')
        v_from.select = True
        v_to.select = True
        bpy.ops.mesh.merge(type=merge_type)
```

列表 4-28
使用 `bpy.ops.mesh.merge` 合并顶点

与列表 4-27 类似，`merge_verts_bpy` 借用了使用字典 (`target_map`) 来描述要合并的顶点对的概念。与许多 `bpy.ops` 操作符一样，`bpy.ops.mesh.merge` 在当前选中的网格部分上执行其操作。因此，对于要合并的每一对顶点，我们首先取消选择所有内容，然后选择 `v_from` 和 `v_to`（要合并的顶点），以确保它们是唯一被选中的。然后，我们使用给定的 `merge_type` 调用 `bpy.ops.mesh.merge`。

`merge_type 'CENTER'` 等同于使用 Shift 点击选择要合并的顶点，然后选择 *合并*（M 键）➤ *在中心*。您可以在 Blender Python API 文档中查找其他可能的合并类型，例如 `'CURSOR'` 或 `'COLLAPSE'`。

使用 `bpy.ops.mesh.merge` 的问题之一是它不太可预测哪个顶点被合并到哪个顶点——根据我的实验，它似乎会选择 *将具有较大索引的顶点合并到具有较小索引的顶点*，而不管您指定的顺序如何。例如，如果 `v_from` 的索引为 2，而 `v_to` 的索引为 5，它将选择将 `v_to` 合并到 `v_from` 并删除 `v_to`。

要测试 `merge_verts_bpy`，您可以将列表 4-27 中的 `bmesh.ops.weld_verts` 调用替换为

```
merge_verts_bpy(target_map, merge_type='CENTER')
```

由于列表 4-27 中的其他内容没有更改，`merge_verts_bpy` 将合并相同的顶点对（1 和 6、2 和 7、3 和 8），但与图 4-9 中的 `bmesh.ops.weld_verts` 不同，`merge_verts_bpy` 将每个顶点对合并到它们的中心，如图 4-10 所示。

![](img/636976_1_En_4_Fig10_HTML.jpg)

一个 3D 建模网格，显示两个相邻的矩形网格，带有编号的顶点。左边的网格有一个扭曲的左下角，而右边的网格是一个规则的矩形。每个网格通过橙色线条分割成更小的正方形，蓝色点标记顶点。数字范围从 1 到 34，表示顶点位置。

图 4-10

左：将列表 4-27 中的 `bmesh.ops.weld_verts` 调用替换为 `merge_verts_bpy(target_map, merge_type="CENTER")` 的结果。顶点 6、7 和 8 与顶点 1、2、3 在其中心合并。右：合并前的网格，以供比较

### 拆分顶点

你可以编写一个类似于 `rip_verts_bmesh` 的函数，如列表 4-29 中所示，从面的一个角顶点拆分出来，并获取对新创建的角顶点的引用，以便连接到另一个网格，用作通过拉伸创建更多细节的起点，等等。

```
def rip_verts_bmesh(rip_map, offset):
    ripped_verts = []
    for f, rip_corner_index in rip_map.items():
        v = bmesh.utils.face_vert_separate(
            f, f.verts[rip_corner_index])
        v.co += offset
        ripped_verts.append(v)
    return ripped_verts
```

列表 4-29
对于每个给定的面，拆分一个指定的顶点

由于每个面至少有三个角，该函数期望一个以 Python 字典 (`rip_map`) 形式的映射，描述了对于每个面（*键*），应该拆分哪个角（*值*）。对于每个面和角-索引配对，内置操作符 `bmesh.utils.face_vert_separate` 执行拆分并返回面松散角处的顶点 `v`。通过将给定的 `offset`（一个 `Vector`）添加到 `v` 的坐标中，将角移动。所有松散角都累积在一个列表 `ripped_verts` 中，以便返回。

你可以使用列表 4-30 中所示的 `test_rip_verts_bmesh` 函数测试 `rip_verts_bmesh` 的效果。如果你正在跟随示例的扩展版本，你可以按“测试拆分顶点”按钮来运行列表 4-30。

```
def test_rip_verts_bmesh(context):
    bm, obj = create_grid_bmesh(context,
        name="test_rip_verts_bmesh",
        location=(-7, 0, 0), x_segments=10,
        y_segments=4, size=6)
    context.tool_settings.mesh_select_mode = [False, False, True]
    bm.faces.ensure_lookup_table()
    offset = Vector((1, 0.75, 1.25))
    rip_map = {bm.faces[10]: 0, bm.faces[12]: 1, bm.faces[14]: 2,
        bm.faces[16]: 3}
    rip_verts_bmesh(rip_map, offset)
    bmesh.update_edit_mesh(obj.data)
```

列表 4-30
对于每个给定的面，拆分一个指定的顶点

我们首先使用列表 4-6 中的 `create_cylinder_bmesh` 的变体（但调用 `bmesh.ops.create_grid`）来创建一个网格，以便有一些顶点可以操作。然后我们将网格选择模式设置为面，以便在拆分后可以看到所选面的索引，以验证 `rip_verts_bmesh` 是否按预期工作。调用 `bm.faces.ensure_lookup_table()` 确保面查找表 `bm.faces` 已初始化并准备好索引。通过 `offset`（一个 `Vector`）指定要应用于拆分顶点的偏移量，并创建一个字典，指示每个面要拆分的哪个角（`rip_map`），在这种情况下：面 #10 的角 0，面 #12 的角 1，等等。最后，调用 `rip_verts_bmesh` 来拆分并移动面角。你可以在图 4-11 中看到运行列表 4-30 的结果。

![](img/636976_1_En_4_Fig11_HTML.jpg)

该图像显示两个并排的网格，每个网格都填充有编号的正方形。左边的网格在编号为 10 到 16 的正方形中切割出扭曲的形状，而右边的网格是均匀的。两个网格都从 0 到 39 编号，数字从下到上、从左到右递增。背景是暗的，网格线是橙色的。

图 4-11

左：运行列表 4-30 的结果，拆分面 #10 的角 0、面 #12 的角 1、面 #14 的角 2 和面 #16 的角 3。每个拆分的角都偏移了 (1, 0.75, 1.25)。右：拆分前的网格

### 分割和连接面

在清理或简化网格的过程中，有时将某些相邻的面连接起来以减少几何形状是有帮助的。在其他情况下，你可能会有策略地分割一些面，以改变边流的方向，引入新的边环，或消除极点以改善网格的拓扑结构。

`BMesh` 模块提供了内置函数 `bmesh.utils.face_join` 用于连接一系列面，以及 `bmesh.utils.face_split` 用于在给定面的两个顶点之间分割给定面。这两个函数的使用示例在列表 4-31 中说明。如果你正在跟随示例的扩展版本，你可以按“测试连接分割面”按钮来运行列表 4-31。

```
def test_join_split_faces_bmesh(context):
    bm, obj = create_grid_bmesh(context,
                                name="test_join_faces_bmesh",
                                location=(-7, 0, 0), x_segments=10,
                                y_segments=4, size=6)
    context.tool_settings.mesh_select_mode = [True, False, True]
    bm.faces.ensure_lookup_table()
    faces_to_join = bm.faces[0:9]
    face_to_split = bm.faces[13]
    joined_face = bmesh.utils.face_join(faces_to_join)
    split_face = bmesh.utils.face_split(face_to_split,
                                        face_to_split.verts[0], face_to_split.verts[2])
    joined_face.select = True
    split_face[0].select = True
    bmesh.update_edit_mesh(obj.data)
```

列表 4-31

连接和分割面

用于测试面角拆分的列表 4-30 中的相同网格用于设置示例。这次，我们将选择模式设置为顶点和面，这将有助于我们理解连接和分割后产生的新几何形状。我们设置了一个要连接的面列表，在这种情况下，跨越网格的底部行，面 #0 ~ #8 (`faces_to_join`），并存储对面 #13 (`face_to_split`) 的引用，该面将在连接操作后分割。我们之所以将面 #13 存储在一个变量中以便稍后引用，是因为连接操作将导致面索引发生变化，使索引 13 过时。

使用 `bmesh.utils.face_join` 将面列表 (`faces_to_join`) 连接起来，并返回结果 `joined_face`。然后，使用 `bmesh.utils.face_split` 将面 `face_to_split` 在两个给定的角之间分割——在这种情况下，第一个顶点（索引 0）和第三个（索引 2）。连接和分割的结果如图 4-12 所示。

![](img/636976_1_En_4_Fig12_HTML.jpg)

3D 建模界面显示两个由矩形面组成的网格。左边的网格有一个带有橙色线和顶点的突出显示部分，显示所选面和边。数字标记顶点，突出显示区域中心有一个大数字 "32"。右边的网格未选择，显示均匀的网格模式。背景是暗的，强调网格布局。

图 4-12

左：运行列表 4-31 的结果，连接底部行的面，并在中心的面通过其第一个（索引 0）和第三个（索引 2）顶点进行分割。右：分割前的网格以进行比较

请注意，连接后，网格底部的顶点行被留下。另一件需要注意的事情是，`bmesh.utils.face_split` 返回一个包含两个值的列表——由分割创建的新面 (`split_face[0]`) 和描述新面一个角的 `BMLoop` 对象 (`split_faces[1]`)。你可以在图 4-13 中看到这些，以及连接的面。

![](img/636976_1_En_4_Fig13_HTML.jpg)

一个网格图，说明了 3D 建模概念。顶部部分显示一个带有标记点和线的网格，包括 "split_face[0] == split_face[1].face"、"split_face[1].edge" 和 "split_face[1].vert。"。底部部分突出显示了一个更大的区域，标记为 "joined_face"，表示合并的表面。网格坐标编号以供参考。

图 4-13

`bmesh_utils.face_join` 和 `bmesh_utils.face_split` 的返回值

## 旋转和缩放网格对象（对象模式）

在本节中，我们将探讨如何在 Python 中旋转和缩放网格对象，就像在 3D 视图中使用 R 和 S 键一样。要开始，请打开默认的启动 `*.blend` 文件，确保立方体处于活动状态且在对象模式中，然后转到 Python 控制台。

立方体当前以欧拉格式存储的旋转在它的 `rotation_euler` 变量中，可以通过以下方式访问：

```
>>> cube = bpy.context.scene.objects["Cube"]
>>> cube.rotation_euler
Euler((0.0, 0.0, 0.0), 'XYZ')
```

您可以通过 `cube.rotation_euler` 来更改 `cube` 的旋转。例如，尝试在提示符中输入以下代码来将 `cube` 的旋转设置为围绕 X 轴 30 度、围绕 Y 轴 60 度和围绕 Z 轴 180 度。

```
>>> cube.rotation_euler = Euler((radians(30), radians(60),
                                radians(180)), 'XYZ')
```

旋转的结果如图 4-14 所示。如果您在 3D 视图中打开 *属性栏*（N 键）➤ *项目* 选项卡，您会看到 *变换* ➤ *旋转* 已更新以反映这些更改。

![](img/636976_1_En_4_Fig14_HTML.jpg)

一个 3D 建模软件界面，显示一个旋转的立方体。立方体用橙色轮廓突出显示并标记为 "1"。在右侧，一个标记为 "2" 的变换面板显示立方体的旋转值：X 轴 30 度，Y 轴 60 度，Z 轴 180 度。所有轴的缩放均为 1.000，每个轴的尺寸为 2 米。背景具有网格布局。

图 4-14

(1) 使用欧拉旋转将立方体旋转 30 度围绕 X 轴，60 度围绕 Y 轴，180 度围绕 Z 轴。 (2) 这些旋转已在属性栏（N 键）➤ 项目选项卡 ➤ 变换 ➤ 旋转中反映

注意

回想一下，内置的 Python 控制台为您导入了 `math` 和 `mathutils`。如果您正在编写脚本，您必须通过 `from math import radians` 和 `from mathutils import Euler` 来自己导入 `radians` 和 `Euler`。

您可以使用以下操作符调用应用 `cube` 的旋转（相当于 Ctrl-A ➤ 旋转），这将清除 *属性栏*（N 键）➤ 项目选项卡 ➤ 变换 ➤ 旋转下列出的数字，并重新建立 `cube` 的“基线”方向。这就像您想要在一个容器中称重一个物品，但不想计算容器的重量一样——您可以将容器放在秤上首先去皮（清除）读数。请注意，您只能在对象模式下应用变换。

```
>>> bpy.ops.object.transform_apply(location=False,
                                   rotation=True, scale=False)
{'FINISHED'}
```

要更改 `cube` 的缩放，您可以按轴分配缩放因子。以下示例将 X 缩放因子设置为 1，Y 缩放因子设置为 2，Z 缩放因子设置为 0.5，如图 4-15 所示：

![](img/636976_1_En_4_Fig15_HTML.jpg)

一个 3D 建模界面显示一个在网格上的扁平、矩形灰色对象。对象在左下角标记为 "1"。在右侧，一个面板显示变换设置，包括位置、旋转和缩放。缩放值是 X: 1.000，Y: 2.000，Z: 0.500，尺寸是 X: 3.37 米，Y: 5.46 米，Z: 1.55 米。背景具有网格和轴。

图 4-15

(1) 将立方体沿 X 轴缩放因子 1，沿 Y 轴缩放因子 2，沿 Z 轴缩放因子 0.5。 (2) 缩放已在属性栏（N 键）➤ 项目选项卡 ➤ 变换 ➤ 缩放中反映

```
>>> cube.scale[0] = 1
>>> cube.scale[1] = 2
>>> cube.scale[2] = 0.5
```

等效地，您可以使用 `Vector` 在所有三个轴上同时缩放，如下所示：

```
>>> cube.scale = Vector((1, 2, 0.5))
```

您可以使用下一个操作符调用应用 `cube` 的缩放，这将返回 *属性栏*（N 键）➤ 项目选项卡 ➤ 变换 ➤ 缩放下的所有轴的缩放为 1。

```
>>> bpy.ops.object.transform_apply(location=False, 
rotation=False, scale=True)
{'FINISHED'}
```

## 旋转和缩放网格对象（编辑模式）

有时，在建模过程中，您可能需要旋转或缩放网格的一部分，以便调整其轮廓或将其开口对齐到另一个网格，以便您可以将其缝合在一起。在本节中，我将向您展示如何使用 Python 旋转单个边以及网格上的选择。

### 旋转单个边

在对象模式下，使用添加（A 键）➤ 网格 ➤ 网格添加网格原语。然后，切换到编辑模式，以便我们有可以操作的边。转到 Python 控制台，创建一个用于修改网格对象的 `bmesh` 实例 `bm`，并调用 `bm.edges.ensure_lookup_table()`，因为我们将通过索引检索边。

```
>>> import bmesh
>>> grid = bpy.context.scene.objects["Grid"]
>>> bm = bmesh.from_edit_mesh(grid.data)
>>> bm.edges.ensure_lookup_table()
```

我们将调用 `bmesh.utils.edge_rotate` 来旋转网格上的单个边（在这个例子中，边 #103）逆时针旋转，如下所示：

```
>>> e = bm.edges[103]
>>> rotated_edge = bmesh.utils.edge_rotate(e, True)
>>> bm.edges.ensure_lookup_table()
>>> bmesh.update_edit_mesh(grid.data)
```

`bmesh.utils.edge_rotate` 的第二个参数是一个布尔值，当为 `True` 时，将给定边逆时针旋转（当为 `False` 时，顺时针旋转）。请注意，`bmesh.utils.edge_rotate` 将返回旋转过程中创建的新边。

边旋转的结果如图 4-16 所示。您可以看到，原始边似乎与其相邻的几何体断开连接，按给定方向旋转，然后重新连接到最近的邻居。实际上，发生的情况是，打算旋转的边被删除，并由新边替换。

![](img/636976_1_En_4_Fig16_HTML.jpg)

一个 3D 建模界面显示一个网格，中心点与对角线相连。网格通过黄色线分为更小的正方形，背景为深灰色。中心点突出显示，指示其在建模工作空间中的支点或原点。

图 4-16

旋转网格原语中间的单个边的结果逆时针

如果您有一系列边都需要以相同方向旋转，例如所有顺时针或所有逆时针，您可以使用 `bmesh.ops.rotate_edges` 代替，如下所示：

```
>>> edges_to_rotate = [bm.edges[162], bm.edges[166]]
>>> bmesh.ops.rotate_edges(bm, edges=edges_to_rotate, 
use_ccw=False)
{'edges': [, ]} 
>>> bmesh.update_edit_mesh(grid.data)
>>> bm.edges.ensure_lookup_table()
```

在上面的示例中，`bm` 是您想要编辑的对象的 `BMesh` 实例，`edges_to_rotate` 是通过 `bm` 要旋转的边的列表，而 `use_ccw` 当为 `True` 时，将边逆时针旋转，当为 `False` 时，顺时针旋转。

### 旋转和缩放网格上的选择

您还可以在 Python 中模拟按下 R 键以旋转网格上的选择的效果。首先，选择您想要旋转的网格部分，然后使用操作符 `bpy.ops.transform.rotate` 执行所需的旋转。例如，您可以将当前选择围绕全局 X 轴旋转 30 度，如下所示：

```
bpy.ops.transform.rotate(value=radians(30), orient_axis='X', 
orient_type='GLOBAL')
```

同样，您可以将当前选择均匀缩放到所有三个全局轴的 60%，如下所示：

```
bpy.ops.transform.resize(value=(0.6, 0.6, 0.6), 
orient_type='GLOBAL')
```

## 斜边和顶点

斜边是一种方便的方法，可以用来使建筑元素等物体的边缘和角落变得圆润。如果你只需要平滑角落或边缘，那么只斜边这些区域比细分整个网格更经济。将额外的几何形状限制在你需要的地方也有助于保持模型的整体轮廓，特别是对于有很多直线的模型，如桌子。

你可以编写一个名为 `bevel_bpy` 的函数（如列表 4-32 所示），该函数调用 `bpy.ops.mesh.bevel` 来斜边一系列边缘或顶点。

```
def bevel_bpy(edge_list, offset=0.15, segments=2, loop_slide=True, vertex_only=False):
bpy.ops.mesh.select_all(action='DESELECT')
for e in edge_list:
e.select = True
bpy.ops.mesh.bevel(offset=offset, segments=segments, loop_slide=loop_slide, affect='VERTICES' if vertex_only else 'EDGES')
```

列表 4-32 使用 `bpy.ops.mesh.bevel` 斜边给定的一系列边缘或顶点

由于 `bpy.ops.mesh.bevel` 的操作基于所选网格的任何部分，我们在选择要斜边的边缘列表之前先取消选择所有内容，以确保它们是唯一被选择的东西。

以下是 `bpy.ops.mesh.bevel` 参数的描述：`offset` 是一个数字，表示边缘应该斜边多少——你可以将其视为斜边后边缘的宽度。`segments` 是圆形边缘被分割的次数。当 `loop_slide` 为 `True` 时，Blender 将将段上下滑动以使其均匀。如果你想斜边边的两个端点而不是边本身，可以将 `vertex_only` 设置为 `True`。

列表 4-33 中的示例展示了如何使用 `bevel_bpy`（列表 4-32）来斜边原始立方网格上的给定一系列边缘。如果你正在跟随示例的扩展版本，你可以按“测试斜边”按钮来运行列表 4-33。

```
def test_bevel_bpy_edges(context):
bm, obj = create_cube_bmesh(context, name="test_bevel_bpy_edges", location=(0, 6, 3), size=5.0)
bm.edges.ensure_lookup_table()
bevel_bpy(edge_list=bm.edges[0:4], offset=1.0, segments=5, loop_slide=True, vertex_only=False)
bmesh.update_edit_mesh(obj.data)
```

列表 4-33 使用 `bevel.bpy`（列表 4-32）斜边立方原始网格上的给定一系列边缘的示例

我们首先制作一个立方体（通过使用列表 4-6 中的 `create_cylinder_bmesh` 的变体，但调用 `bmesh.ops.create_cube` 而不是 `create_cylinder_bmesh`），以便有一些边缘可以操作。使用 `bevel_bpy` 斜边边缘 #0 ~ #3，每个立方体的圆形侧面宽度被分成五个部分。启用 `loop_slide` 以使段均匀，并将 `vertex_only` 设置为 `False` 以斜边立方体的给定边缘而不是角落。你可以在图 4-17 中看到运行列表 4-33 的结果。我在同一张图中包含了将 `loop_slide` 设置为 `False` 的结果，以及通过将 `vertex_only` 设置为 `True` 来斜边立方体角落的结果。

![](img/636976_1_En_4_Fig17_HTML.jpg)

在网格背景上按行排列显示四个 3D 几何形状。从左到右：一个普通立方体、一个斜边边缘的立方体、一个更明显的斜边立方体和一个圆角立方体。这种进展说明了边缘修改的不同级别。

图 4-17

从左到右：（1）编辑前的立方体；（2）列表 4-33；（3）列表 4-33，其中 `loop_slide` 为 `False`；（4）列表 4-33，其中 `vertex_only` 为 `True`

## 内嵌面

内嵌和突出面是方便在网格表面上创建细节的方法，涉及凹入和凸出。如果手动完成，你会选择一个面或一组面，然后按 I 键，将光标移动到调整内嵌面的大小，然后左键单击以确认。然后你可以移动（按 G 键）内嵌面向内或向外到所需的深度或高度。

`BMesh` 模块提供了两个内置函数用于内嵌或突出面——`bmesh.ops.inset_individual` 内嵌一系列面，使得每个面都是独立内嵌的，而 `bmesh.ops.inset_region` 内嵌一系列面，使得相邻的面被分组在一起并整体内嵌。

我编写了一个名为 `test_inset_bmesh` 的函数（如列表 4-34 所示），以展示如何使用这两个函数来内嵌和突出网格部分的面。如果你正在跟随示例的扩展版本，你可以按“测试内嵌”按钮来运行列表 4-34。

```
def test_inset_bmesh(context):
    bm, obj = create_grid_bmesh(context, name="test_inset_indv", location=(-7, 0, 2), x_segments=10, y_segments=4, size=6)
    context.tool_settings.mesh_select_mode = [False, False, True]
    bm.faces.ensure_lookup_table()
    faces_indv_out = bm.faces[0:4]
    faces_indv_in = bm.faces[6:10]
    faces_region_out = bm.faces[20:24]
    faces_region_in = bm.faces[26:30]
    bmesh.ops.inset_individual(bm, faces=faces_indv_out, thickness=0.3, depth=0.5)
    bmesh.ops.inset_individual(bm, faces=faces_indv_in, thickness=0.5, depth=-0.2)
    bmesh.ops.inset_region(bm, faces=faces_region_out, thickness=0.3, depth=0.5)
    bmesh.ops.inset_region(bm, faces=faces_region_in, thickness=0.5, depth=-0.2)
    bmesh.update_edit_mesh(obj.data)
```

Listing 4-34
使用 bmesh 操作器内嵌/突出单个和组面的示例

我们首先制作一个网格（通过使用列表 4-6 中的 `create_cylinder_bmesh` 的变体，但调用 `bmesh.ops.create_grid` 而不是 `create_cylinder_bmesh`），以便有一些面可以操作。然后我们设置几个面列表，作为接下来操作调用输入的输入。

第一个调用 `bmesh.ops.inset_individual` 在网格左下角突出四个面，突出面距离其包围边界的每个方向 0.3 个单位（`thickness`）并向上抬起 0.5 个单位（`depth`）。

注意，当 `depth` 大于零时，内部面被制成向外突出（突出）。如果 `depth` 小于零，内部面被制成向内凹陷（内嵌）。如果 `depth` 为零，内部面与外部面齐平。

第二个调用 `bmesh.ops.inset_individual` 在网格右下角内嵌四个面。

接下来的两个调用 `bmesh.ops.inset_region` 分别突出和内嵌一系列面，使得相邻的面自动分组在一起并整体突出或内嵌。

你可以在图 4-18 中看到运行列表 4-34 的结果。`bmesh.ops.inset_individual` 在左下角突出四个面，在右下角内嵌四个面。在顶部第二行面中，`bmesh.ops.inset_region` 在左侧整体突出四个面，在右侧整体内嵌四个面。

![](img/636976_1_En_4_Fig18_HTML.jpg)

该图像显示了一个 3D 建模界面，其中有两个相邻的网格。左边的网格具有各种拉伸形状，包括阶梯和斜坡，而右边的网格保持平坦且未更改。网格被分成相等的矩形部分，说明了 3D 建模中的不同表面操作。

图 4-18

左：运行列表 4-34 中的 `test_inset_bmesh` 的结果。右：编辑前的网格以进行比较

## 编辑法线

面法线是垂直于面并指向面外的向量。顶点法线从顶点向外延伸，沿着从网格质心射出的射线。法线不仅对光照和着色模型很重要，而且在各种其他场景中也很有用。例如，你可以计算一组面的平均法线，并将其用作平滑它们的指南或对齐两个要拼接的网格。你还可以通过沿周围几何形状的平均法线拉伸或缩放来为网格的一部分添加细节。在本节中，我将向您展示如何使用 Python 访问和编辑法线。

### 配置视口设置以进行调试

为了帮助我们更好地可视化法线，我们首先编写一个辅助函数 `config_viewport_debug_settings`（列表 4-35），用于一次性配置几个对调试有用的视口设置。

```
def config_viewport_debug_settings(context, show_indices,
                                    show_vn, show_fn, normals_length, shading_type):
    for a in context.window.screen.areas:
        if a.type == 'VIEW_3D':
            for s in a.spaces:
                if s.type == 'VIEW_3D':
                    s.shading.type = shading_type
                    s.overlay.show_extra_indices = show_indices
                    s.overlay.show_vertex_normals = show_vn
                    s.overlay.show_face_normals = show_fn
                    s.overlay.normals_length = normals_length
    return
```

Listing 4-35
使用 Python 配置对调试有用的视口设置

与为第 3 章编写的 `display_mesh_element_indices` 函数类似，我们在传入的 `context` 下搜索嵌套屏幕空间中的 3D 视口。一旦找到视口空间（`s`），我们就可以使用 `s.shading.type` 设置着色，例如 `'WIREFRAME'`、`'SOLID'` 等。

在第 3 章中，我们已经看到显示网格元素索引（`show_extra_indices`）的选项是视口空间 `overlay` 的一部分。同样，显示顶点（`show_vertex_normals`）和面法线（`show_face_normals`）以及调整法线长度（`normals_length`）的选项在 `overlay` 下。

例如，你可以通过以下调用打开网格元素索引、顶点法线和面法线的显示，并将法线长度设置为 1.0，视口着色设置为 `'WIREFRAME'`（如果你正在运行示例的扩展版本，可以按“配置视口调试设置”按钮）：

```
config_viewport_debug_settings(bpy.context, True, True, True,
                               1.0, 'WIREFRAME')
```

此调用对默认立方体的影响如图 4-19 所示。

![](img/636976_1_En_4_Fig19_HTML.jpg)

该图像显示了两个在深色网格背景上的相同 3D 橙色立方体，每个立方体的顶点从 0 到 7 标记。立方体被彩色轴线相交：红色、绿色和蓝色分别代表 X、Y 和 Z 轴。立方体并排放置，说明了 3D 建模界面。

图 4-19

左：显示顶点和面索引以及面和顶点法线的默认立方体。右：调用`bm.faces[0].normal_flip()`后。你可以看到立方体顶部 #0 面的法线现在指向内部

### 访问和翻转法线

以下示例基于默认启动 blend 文件中的立方体对象。确保立方体处于活动状态，按 Tab 进入编辑模式，然后转到内置 Python 控制台。我们首先将网格选择模式设置为顶点和面，创建一个`BMesh`实例`bm`来编辑立方体，通过在 Python 控制台中输入以下代码：

```python
>>> bpy.context.tool_settings.mesh_select_mode = [True, False, True]
>>> cube = bpy.context.scene.objects["Cube"]
>>> import bmesh
>>> bm = bmesh.from_edit_mesh(cube.data)
>>> bm.verts.ensure_lookup_table()
>>> bm.faces.ensure_lookup_table()
```

你可以像这样访问一个顶点的法线，它是一种`Vector`类型：

```python
>>> bm.verts[0].normal
Vector((0.5773503184318542, 0.5773503184318542, 0.5773503184318542))
```

你可以以类似的方式访问一个面的法线：

```python
>>> bm.faces[0].normal
Vector((0.0, -0.0, 1.0))
```

Blender 会自动重新计算法线，因为你不断地对网格进行编辑。由于法线需要从面或顶点突出，Blender 会假设网格的哪一侧被认为是外部。有时，它会犯错误，将法线指向内部而不是外部。如果面法线方向错误，你可以使用`normal_flip()`翻转它，如下所示（在这里，我们故意翻转一个指向内部，如图 4-19 所示）：

```python
>>> bm.faces[0].normal_flip()
>>> bmesh.update_edit_mesh(cube.data)
```

你还可以使用操作员`bpy.ops.mesh.normals_make_consistent()`重新计算网格任何选中部分上的法线以纠正它们。例如，你可以选择整个`cube`并重新计算其所有法线，如下所示：

```python
>>> bpy.ops.mesh.select_all(action='SELECT')
{'FINISHED'}
>>> bpy.ops.mesh.normals_make_consistent()
{'FINISHED'}
```

现在，面 #0 的法线再次翻转向外。

## 删除重复项

建模会话结束时常见的清理任务是删除重复顶点——这些顶点之间的距离小于给定阈值，因此被认为是冗余的，因为它们太接近了。这些顶点被称为“重复项”。如果你在视口中有一个处于编辑模式的网格，你可以在内置 Python 控制台中输入以下代码来从网格中删除重复项。

```python
>>> bpy.ops.mesh.select_all(action='SELECT')
{'FINISHED'}
>>> bpy.ops.mesh.remove_doubles(threshold=0.02)
Info: Removed 0 vertices
{'FINISHED'}
```

如果你想要更多控制如何处理重复项，你可以使用`BMesh`操作员`bmesh.ops.find_doubles`获取一个映射，该映射表示距离小于给定阈值的顶点，而不必承诺删除或合并它们。你可以在 Python 控制台或脚本中输入以下代码来尝试它。`obj`是视口中处于编辑模式的任何网格对象。

```python
>>> import bmesh
>>> bm = bmesh.from_edit_mesh(obj.data)
>>> bm.verts.ensure_lookup_table()
>>> doubles = bmesh.ops.find_doubles(bm, verts=bm.verts, ↩︎
keep_verts=[], dist=0.2)
>>> doubles
{'targetmap': {: ↩︎
}}
```

`verts`是你想要检查重复项的顶点列表，`keep_verts`是你想要保留的顶点，以避免在合并中被吸收，`dist`是在哪个阈值下顶点被认为是重复项。

你还可以将上面`bmesh.ops.find_doubles`返回的值直接传递给操作员`bmesh.ops.weld_verts`，如下所示：

```python
>>> bmesh.ops.weld_verts(bm, targetmap=doubles['targetmap'])
>>> bmesh.update_edit_mesh(obj.data)
```

其中`bm`是通过它编辑`obj`的 BMesh 实例。

## 删除孤立顶点

有时，在编辑网格时，你可能不小心删除了一些几何形状的碎片，而留下了一些没有连接到任何东西的孤立顶点。你可以编写一个像`remove_loose_verts`这样的函数，如列表 4-36 中所示，来删除这些孤立顶点。

`remove_loose_verts`函数接受一个单一参数——一个用于编辑将要进行孤立顶点删除的对象的`BMesh`实例`bm`。对于每个顶点，该函数检查连接到它的边的数量是否为零（`len(v.link_edges) == 0`）。如果是这样，它就是一个孤立顶点，稍后会被添加到要删除的顶点列表`verts_to_remove`中。请注意，顶点没有在循环内部立即删除的原因是因为这样做会修改正在迭代的`bm.verts`序列，并导致错误。函数通过遍历要删除的顶点列表来结束，逐个删除它们。

```python
def remove_loose_verts(bm):
    verts_to_remove = []
    for v in bm.verts:
        if len(v.link_edges) == 0:
            verts_to_remove.append(v)
    for v in verts_to_remove:
        bm.verts.remove(v)
```

**提示**

你可以在编辑模式中按 Ctrl-右键创建孤立顶点（确保没有选择其他顶点，否则新创建的顶点将自动连接到它们）。

## 摘要

在本章中，你继续从第 3 章中构建你的网格编辑技能。你学习了使用`bpy`和`bmesh`操作符的优缺点以及何时使用哪个。操纵边环是塑造有机模型的一个重要方面，因为它们允许模型师干净自然地变形网格。你学习了如何使用`bmesh`创建边环作为横截面，然后通过旋转和缩放将其拉伸和塑形为不同的轮廓。之后，你学习了如何通过在网格的孤立部分切割和滑动环来细化拉伸的部分。

除了环之外，你还发现了如何在 Python 中合并和分割顶点和面，这些是重定向拓扑流和缝合网格片段的重要技术。然后，你尝试在 Python 控制台中旋转和缩放网格，这对于调整模型附件的比例或对齐相邻几何体非常有用。

为了向生成的网格添加额外细节，你学习了如何以编程方式斜切边和顶点，以及以各种方式内凹（和外凹）面。为了结束建模会话，你学习了使用 Python 纠正法线、删除双顶点和孤立顶点的一般技术，这些技术可以用来清理程序生成的片段，也可以用作手工建模者的辅助工具。

在这个过程中，你学习了如何从其他脚本中导入和重用函数，无论是用于在文本编辑器中运行还是用于结构化扩展。你还学习了如何将你一直在开发的 Python 函数转换为可以集成到插件部分的操作符。