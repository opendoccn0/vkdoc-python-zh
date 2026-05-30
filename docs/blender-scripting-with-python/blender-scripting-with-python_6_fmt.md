# 6. 雕塑和重拓扑

数字雕塑是一种技术，让你可以像使用粘土一样创建模型。使用 Blender 雕塑模式中的各种画笔，你可以抓取、捏取和刮擦网格以塑造其轮廓，同时使用 Dyntopo（动态拓扑）在飞行中添加更多几何形状。然而，要在需要高帧率和基于变形动画的应用程序（如游戏）中使用雕塑模型，你必须重新创建相同网格的低多边形版本，具有更干净的边缘流，以接近其高分辨率版本的外观——我们称这个过程为重拓扑。

在本章中，你将学习如何开发 Python 工具来自动化雕塑和重拓扑的一些步骤，使这两个过程更容易。你将从编写 Python 工具开始，以多种方式设置参考照片作为图像空对象。然后，你将开发允许用户使用 Grease Pencil（GP）在雕塑网格上绘制以标记雕刻、内凹和外凸区域的工具。在此之后，从流行的“RetopoFlow”插件中汲取灵感，你将学习如何构建自己的简化版本，允许用户使用 GP 在网格上标记要自动重拓扑的区域。在这个过程中，你将学习如何使用`BMesh`连接数据来分析拓扑，例如找到极点和隔离具有锐角或钝角的顶点。到本章结束时，你将把编写的一些工具组合成一个雕塑重拓扑工具包扩展。

## 运行本章示例

本书的源代码可在 GitHub 上通过位于 [www.apress.com/979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5) 的产品页面获取。本章的示例分为两部分——第一部分由两个 Python 脚本组成，这些脚本应在文本编辑器中运行，第二部分是从磁盘安装的扩展。我们将介绍如何设置这些内容。

### 设置/运行脚本

在下载的源代码中，导航到`/Ch6/text_editor`文件夹，在那里你可以找到两个脚本：`reference_image.py`和`mesh_connectivity.py`。随着你跟随本章的内容，打开内置文本编辑器中指示的文件。每个脚本的底部都有一个已经设置好的块，用于调用代码列表和示例参数。

### 安装/运行雕塑重拓扑工具包扩展

转到编辑➤首选项…➤获取扩展，点击右上角的蓝色向下箭头以展开菜单，然后点击*从磁盘安装…*。如果你正在运行 Blender 4.2（4.3），请导航到下载源中的`Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/`文件夹，并选择文件`sculpt_retopo_toolkit-2.0.0.zip`。扩展“Sculpt Retopo Toolkit”将被安装并自动启用。安装后，你可以在 3D 视图窗口的*属性*架（N 键）➤*工具*选项卡中访问扩展。

### 从第 3 章和第 4 章导入

本章的代码从第 3 章导入`creating_and_editing_mesh_objs.py`脚本，从第 4 章导入`mesh_editing_ops.py`脚本。这些导入已在下载的源代码中为你设置好。有关在文本编辑器中以及打包的扩展中处理导入的详细信息，请参阅第 4 章。

## 自动设置参考图像

在文本编辑器中打开`/Ch6/text_editor/reference_image.py`以跟随本节代码示例。

在深入雕塑之前，让我们考虑一个在所有建模风格中都常用的工具——参考图像。许多艺术家发现，在创建模型时，在视图中显示从不同角度描绘主题的参考图像很有帮助。逐个设置这些图像很繁琐。幸运的是，你可以编写 Python 脚本来自动化此过程。

在 Blender 中，参考图像可以以几种不同的方式设置——作为参考图像、背景图像或图像空对象。让我们先试试这个。转到 3D 视图窗口，通过添加（Shift-A）➤图像➤参考添加一个参考图像。你应该在视图中看到一个名为“Empty”的新图像空对象，它位于 3D 光标中心，并在信息编辑器中记录以下行：

```
bpy.ops.object.empty_image_add(filepath=, align='VIEW', location=(0, 0, 0), rotation=(1.26932, -1.13991e-06, 1.48998), scale=(1, 1, 1), background=False)
```

回到视图窗口，移动 3D 光标，这次通过添加（Shift-A）➤图像➤背景添加一个背景图像，这将创建另一个名为“Empty.001”的图像空对象。

```
bpy.ops.object.empty_image_add(filepath=, align='VIEW', location=(0, -6, 0), rotation=(1.26932, -1.13991e-06, 1.48998), scale=(1, 1, 1), background=True)
```

请注意，相同的操作符`bpy.ops.object.empty_image_add`被调用以创建参考（`background=False`）和背景图像空对象（`background=True`）。如果你在属性编辑器➤对象选项卡下比较这两个空对象，如图 6-1 所示，你会看到它们是相同的，除了两个设置：深度，它控制哪些其他对象将遮挡图像，和侧面，它控制图像在空对象哪一侧显示。

参考图像的深度设置为默认，这意味着它将遮挡（阻止）其后面的其他对象，侧面设置为两侧，这意味着图像将在两侧显示（背面图像镜像）。

另一方面，背景图像的深度设置为背面，因此它始终“位于”其他对象后面（换句话说，其可见性在优先级上低于其他对象——就像发送到背面的视图层），侧面设置为前面，因此图像只在前侧显示，不在背面，如图 6-2 所示。

提示

在信息编辑器中，你可以左键单击一行，然后 Ctrl-C（或右键单击➤复制）将其复制到剪贴板。

问题是，你无法控制由`bpy.ops.object.empty_image_add`创建的空对象名称——Blender 默认将其设置为“Empty”（对于后续调用，如果之前的实例未重命名，则为“Empty.001”、“Empty.002”等）。你可以通过编写一个像`rename_empty`（见列表 6-1）这样的函数来解决这个问题，在创建空对象后立即将其重命名。

```
def rename_empty(context, name):
    active_obj = context.view_layer.objects.active
    if active_obj and active_obj.type == 'EMPTY':
        active_obj.name = name
    else:
        num_objs = len(context.view_layer.objects)
        for i in range(num_objs - 1, -1, -1):
            obj = context.view_layer.objects[i]
            if obj.type == 'EMPTY':
                obj.name = name
                context.view_layer.objects.active = obj
                break
```

列表 6-1 重命名给定的空对象（见`/Ch6/text_editor/reference_image.py`）

![](img/636976_1_En_6_Fig1_HTML.jpg)

图 6-1 背景和参考图像的空对象除了深度和侧面设置不同之外是相同的。左侧：背景图像。右侧：参考图像

问题在于你不能控制由`bpy.ops.object.empty_image_add`创建的空对象的名称。

`rename_empty`首先检查是否存在类型为`'EMPTY'`的活动对象——如果存在，则对其进行重命名。否则，它以创建顺序的相反顺序遍历视图层中的对象（从索引`num_objs - 1`到`0`），并重命名找到的第一个空对象（这将是最后创建的空对象）。

综合以上，你可以编写一个类似于列表 6-2 中的`load_reference_or_background_image`函数，该函数使用上下文覆盖调用`bpy.ops.object.empty_image_add`以创建参考或背景空对象，然后立即调用`rename_empty`（列表 6-1）以重命名空对象。

```
def load_reference_or_background_image(context, filepath, ↩︎
name, location, rotation_degrees=(90,0,0), ↩︎
is_background=False):
rotation_rads = [radians(d) for d in rotation_degrees]
context_override = get_context_override(context, 'VIEW_3D', ↩︎
'WINDOW')
with bpy.context.temp_override(**context_override):
bpy.ops.object.empty_image_add(filepath=filepath, ↩︎
relative_path=False, align='VIEW', ↩︎
location=location, ↩︎
rotation=rotation_rads, scale=(1,1,1), ↩︎
background=is_background)
rename_empty(context, name)
```

Listing 6-2
使用给定的名称、位置和旋转创建参考或背景图像空对象（见`/Ch6/text_editor/reference_image.py`）

我在`rotation_degrees`参数中设置了旋转角度（因为它更符合人类的习惯），然后在`rotation_rads = [radians(d) for d in rotation_degrees]`这一行将其转换为弧度，使用 Python 的`math`模块中的`radians`函数，该函数在`reference_image.py`的顶部导入。

`load_reference_or_background_image`调用第 4 章中的`get_context_override`，以便它可以假装从视口调用`bpy.ops.object.empty_image_add`。当`is_background`为`True`时，将创建背景图像（当为`False`时创建参考图像）。之后立即调用`rename_empty`以重命名新创建的空对象。

![](img/636976_1_En_6_Fig2_HTML.jpg)

一个 3D 建模软件界面显示了两个穿着紫色衬衫、长着深色头发女性的图像。左侧图像有一个灰色立方体遮挡她的脸部，而右侧图像显示她正在微笑。下面，一个 3D 场景包括一个带有她图像的平面和两个立方体，展示了纹理映射。衬衫上的文字写着“渲染未来 SIGGR。”

图 6-2

深度和侧面设置对图像空对象的影响。顶部和底部显示了相同的一对图像空对象。左侧：背景。右侧：参考。每个空对象后面都有一个立方体网格。背景图像出现在立方体后面，而参考图像遮挡了立方体。参考空对象的背面显示了图像的镜像版本，而背景空对象的背面则没有。

除了参考和背景图像，你也可以创建一个显示类型为‘Image’的空对象，并在创建后设置其图像数据。你可以在视口中这样做，在对象模式下使用添加（Shift-A）➤空对象➤图像。在底层，这调用操作符`bpy.ops.object.empty_add(type='IMAGE', align="WORLD", location=<3D Cursor location>, scale=(1, 1, 1))`并创建一个名为“Empty”的新空对象。

选择空对象后，然后转到属性编辑器➤数据选项卡以设置其图像。对于我们的目的，即使用 Python 设置建模参考照片，这不是一个更好的解决方案，因为它比我们之前使用`bpy.ops.object.empty_image_add`的尝试涉及更多步骤。

显然，调用`bpy.ops`操作符创建空对象然后重命名它们不是最佳方案。列表 6-3 显示了改进的解决方案，其中我们放弃了`bpy.ops`操作符，而是直接使用我们想要的名称创建空对象，设置其图像数据，并在单个函数中配置其选项。

```
def load_image_empty(context, name, image_file_path, ↩︎
location, rotation_degrees, depth, side, transparency):
empty = bpy.data.objects.new(name, None)
empty.empty_display_type = 'IMAGE'
empty.data = bpy.data.images.load(image_file_path)
empty.location = location
empty.rotation_euler = Euler((radians(d) for d in ↩︎
rotation_degrees), 'XYZ')
empty.empty_image_depth = depth
empty.empty_image_side = side
empty.color[3] = transparency
empty.empty_display_size = 5
context.collection.objects.link(empty)
```

Listing 6-3
创建一个新的类型为'IMAGE'的空对象，加载其图像数据，并配置其选项（见`/Ch6/text_editor/reference_image.py`）

要创建空对象，你需要使用`bpy.data.objects.new`并使用`object_data`作为`None`的参数。然后设置空对象的`empty_display_type`为`'IMAGE'`以使其成为图像空对象，并调用`bpy.data.images.load`从磁盘加载图像作为空对象的`data`。空对象的旋转通过使用围绕 X、Y 和 Z 的弧度角度列表创建的`Euler`实例（来自`mathutils`模块）来设置。

要使空对象成为背景图像，你可以按照以下方式设置其深度和侧面选项（这会重新创建图 6-1 的左侧）：

```
empty.empty_image_depth = 'BACK'
empty.empty_image_side = 'FRONT'
```

要使空对象成为参考图像，你可以按照以下方式设置其深度和侧面选项（这会重新创建图 6-1 的右侧）：

```
empty.empty_image_depth = 'DEFAULT'
empty.empty_image_side = 'DOUBLE_SIDED'
```

你可以选择通过将空对象的 alpha 设置为小于 1 的值来使图像半透明，例如：

```
empty.color[3] = 0.75
```

回想一下，空对象的颜色指定为四个值的列表（RGBA），其中 alpha 在最后一个索引。

我发现`empty.empty_display_size`的默认值 1 使得图像太小——通过实验，5 似乎是一个好的值。最后，在配置空对象设置后，你会通过`context.collection.objects.link(empty)`将其添加到场景集合中。

请注意，无论通过`bpy.ops`操作符还是从头开始创建，例如在列表 6-3 中，图像默认位于空对象的`location`处——这是由于空对象的`empty_image_offset`变量具有默认值[-0.5, -0.5]。你可以更改`empty_image_offset`以使图像与空对象的`location`以不同的方式对齐。例如，你可以在列表 6-3 中添加以下行以使图像的左下角与空对象的`location`对齐：

```
empty.empty_image_offset[0] = 0
empty.empty_image_offset[1] = 0
```

注意

也可以通过添加图像网格平面（在对象模式下，添加（Shift-A）➤图像➤网格平面）来创建参考图像，解包其 UV（UV（或 U 键）➤编辑模式中的解包），然后使用使用参考照片作为其图像的材质节点来设置它。由于我们尚未在本点之前讨论 Python 中的 UV 解包，因此我没有包括它。此外，使用图像空对象更方便。

## 实现 Sculpt Retopo Toolkit 扩展

使用铅笔工具在网格上绘制是一个直观的选择方法。在复杂的网格上，这比选择单个边要容易。在本章的剩余部分，我将向您展示如何创建一个名为 Sculpt Retopo Toolkit 的扩展，它包含一系列使用铅笔工具输入的雕刻和重拓扑相关工具，例如一个允许用户在网格上绘制形状以切割的工具。您可以在任何 IDE 中打开脚本`/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`以便跟随（尽管由于导入设置，它无法在内置文本编辑器中运行）。您还可以从文件`/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/sculpt_retopo_toolkit-2.0.0.zip`安装 Blender 4.2（或 4.3）版本的扩展，并尝试工具包中的各种操作。

### 使用 Sculpt Retopo Toolkit

让我们更详细地了解如何使用 Sculpt Retopo Toolkit 中的工具。安装扩展后，转到 3D 视图 ➤ 属性栏（N 键）➤ 工具选项卡，在那里您将找到 Sculpt Retopo Toolkit，如图 6-3 所示。单击“编辑网格”下拉菜单右侧的滴管以在视图中选择要编辑的网格对象（或单击以展开下拉菜单并从列表中选择网格）。

要在网格上雕刻一个洞，单击“使用 GP 绘制”以召唤 GP，在网格上绘制所需的形状（如果您想形状切割到背面，请勾选“切割通过”框），然后单击“雕刻”以切割。同样，要内/外扩选择，使用 GP 在网格上绘制形状，使用“内/外扩量”滑块指定量（正值外扩（凸出），而负值内缩）并单击内/外扩按钮。勾选“切割通过”框将同时内/外扩网格的背面。您可以在图 6-4 中看到使用*雕刻*和*内/外扩*工具编辑网格的示例。

工具包还包含一个重拓扑工具，它根据当前选择生成符合网格表面的网格。要使用重拓扑工具，使用滴管工具选择要编辑的网格，通过单击“使用 GP 绘制”召唤 GP，并在网格上绘制一系列垂直线以标记要重拓扑的区域。使用“网格线”滑块指定要生成网格的横向线条数，然后单击“绘制网格”。您可以在图 6-4 中看到使用“绘制网格”工具的示例。

![](img/636976_1_En_6_Fig3_HTML.jpg)

该图像显示了“SCULPT RETOPO Toolkit”界面，其中包含用于编辑 3D 模型的可选设置。它包括“重置 GP”和“使用 GP 绘制”按钮，以及一个“雕刻工具”部分，其中包含“切割通过”和“雕刻”等选项。有一个可调整的“内/外扩量”设置为 0.10。在“重拓扑工具”部分包括设置为 5 的“网格线”和一个“绘制网格”按钮。

**Figure 6-3**

SCULPT RETOPO Toolkit 扩展的 UI 面板，位于属性栏（N 键）➤ 工具选项卡

现在您已经熟悉了扩展中的各种工具，在接下来的几个部分中，我们将深入了解这些工具是如何作为操作员在 Python 中实现的，以及如何组装成扩展。

![](img/636976_1_En_6_Fig4_HTML.jpg)

该图像显示了软件界面中的一系列 3D 建模步骤。顶部一行有两个标记为 1 和 2 的灰色立方体，第二个立方体有一个切割形状。左下角显示了一个带有标记 3、4 和 5 的环面，表示不同的切割或修改。右上角显示了一个带有标记 6 和 7 的头部的 3D 模型，展示了网格细化的不同阶段。该图像展示了 3D 建模的各种技术，包括切割、塑形和网格细化。

**Figure 6-4**

使用 Sculpt Retopo Toolkit 编辑网格。 (1) 使用 GP 在网格上绘制以选择要编辑的网格部分。 (2) 未勾选“切割通过”的雕刻。 (3) 外扩量为 0.10。 (4) 勾选“切割通过”的雕刻。 (5) 内缩量为-0.05。 (6) 使用 GP 在网格上绘制垂直线以选择要重拓扑的网格部分。 (7) 根据(6)使用网格线=5 绘制网格。

### 创建用户输入小部件作为场景变量

在本节中，我们将简要介绍如何为 Sculpt Retopo Toolkit 扩展创建输入小部件。列表 6-4 显示了扩展的`init_scene_vars()`函数的实现，其中定义了所有场景变量。

```
def init_scene_vars():
bpy.types.Scene.select_mesh_dropdown = ↩︎
bpy.props.PointerProperty(
name="Edit Mesh",
type=bpy.types.Object,
poll=poll_select_mesh_dropdown_filter)
bpy.types.Scene.cut_thru_checkbox = BoolProperty(
name="Cut Through",
description="Whether to cut thru the mesh to the other ↩︎
side with Carve and In/Outset.",
default=False)
bpy.types.Scene.inoutset_amount = FloatProperty(
name="In/Outset Amount",
description="Amount to inset(+) or outset(-).",
default=0.1)
bpy.types.Scene.num_grid_lines = IntProperty(
name="Grid Lines",
description="Number of horizontal grid lines ↩︎
to make from GP strokes.",
default=5,
min=2)
```

**Listing 6-4**
Initialize scene variables for the Sculpt Retopo Toolkit (see `/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`)

#### 创建用于在 3D 视图中选择网格对象的输入

由于场景中可能有多个对象，因此用户打算使用铅笔工具绘制哪个网格可能是不明确的。我们可以通过让用户显式选择一个网格进行编辑来解决这个问题，使用`bpy.props.PointerProperty`的一个实例，它使用户可以选择在视图中使用滴管工具选择对象，或者从下拉菜单中选择，如图 6-3 所示。我们在列表 6-4 中的`init_scene_vars()`顶部初始化一个`PointerProperty`实例并将其分配给场景变量，如下所示：

```
bpy.types.Scene.select_mesh_dropdown = ↩︎
bpy.props.PointerProperty(
name="Edit Mesh",
type=bpy.types.Object,
poll=poll_select_mesh_dropdown_filter)
```

设置`type=bpy.types.Object`将填充`PointerProperty`下拉菜单中的对象。由于工具包仅对网格进行操作，我们希望进一步过滤列表，只包含网格对象。为此，我们将自定义的`poll_select_mesh_dropdown_filter`（列表 6-5）传递给`poll`参数的`bpy.types.Scene.select_mesh_dropdown`。自定义的`poll`函数简单地检查给定对象的类型是否为`'MESH'`。

```
def poll_select_mesh_dropdown_filter(self, object):
return object.type=='MESH'
```

**Listing 6-5**
Writing a custom poll function for a `PointerProperty` instance to filter the type of objects in the drop-down

**提示**

您可以将列表 6-5 修改为检查不同的`object.type`（例如，`'CURVE'`，`'SURFACE'`，`'LIGHT'`，等）以创建缩小不同对象类型的过滤器。您可以在 Blender Python 在线文档中找到完整的对象类型列表，网址为[`https://docs.blender.org/api/current/bpy_types_enum_items/object_type_items.html#object-type-items`](https://docs.blender.org/api/current/bpy_types_enum_items/object_type_items.html%2523object-type-items)。

#### 实现切割通过复选框、内/外偏移量滑块和网格线滑块

列表 6-4 中的第二个小部件`bpy.types.Scene.cut_thru_checkbox`是一个使用`BoolProperty`实例实现的复选框，它允许用户控制*切割*操作是否穿过网格到另一侧。与切割通过框相同的*内/外偏移*框用于控制*内/外偏移*操作，您很快就会看到。`bpy.types.Scene.cut_thru_checkbox`的`default`参数为`False`，这意味着在首次加载时复选框将处于未选中状态。

列表 6-4 中的第三个小部件`bpy.types.Scene.inoutset_amount`是一个使用`FloatProperty`实例创建的十进制滑块，用于指定*内/外偏移*操作的偏移或外偏移量（正值将外偏移（凸出），而负值将内偏移）。

列表 6-4 中的第四个小部件`bpy.types.Scene.num_grid_lines`是一个使用`IntProperty`实例创建的整数滑块，用于输入在生成网格选择的重拓扑版本时使用的水平网格线数量。

### 在 Python 中访问和配置 grease pencil

接下来，我们将探讨如何在 Python 中访问和配置 grease pencil。函数 `reset_gp`（列表 6-6）创建了一个具有指定层和帧的 grease pencil 对象（简称 GP），其中扩展期望输入笔触——这简化了事情，因为扩展只需要处理这个特定层和帧中的笔触，并且用户可以自由使用此插件之外的其他层。此外，`reset_gp` 配置了 GP 笔触自动投影（“粘附”）到网格表面所需的设置。

请注意，Blender Python grease pencil 实现在 Blender 4.2 到 4.3 之间经历了显著的变化，并将继续在未来 4.X 版本中发展。在 4.3 中，我们之前所知的 GP 已成为遗留 GP (`bpy.types.GreasePencil`)，并引入了新的 GP 类型 `bpy.types.GreasePencilv3`。由于撰写本书时大多数插件仍在使用遗留 GP，而新的 GP 很可能继续变化，因此在本章中，我在代码列表中包含了使用遗留 GP 的 4.2 实现代码，并附加了说明如何根据需要将代码从 4.2 调整到 4.3 的额外部分。4.2 和 4.3 之间的所有剩余章节代码都是相同的。如前所述，在“安装/运行 Sculpt Retopo Toolkit 扩展”部分中，我在本书下载的源代码中包含了 Sculpt Retopo Toolkit 的 4.2 和 4.3 版本代码，以及可以安装和比较的扩展的打包版本。

列表 6-6 显示了 Blender 4.2 版本的 `reset_gp`。我们将在下一节中介绍如何将列表 6-6 中下划线的代码部分调整到 Blender 4.3。

```
srtk_gp_obj_name = "Sculpt_Retopo_Toolkit_GP"
def reset_gp(context, clear_strokes=False):
if bpy.data.grease_pencils.find("srtk_gp_data") < 0:
gp_data = bpy.data.grease_pencils.new("srtk_gp_data")
else:
gp_data = bpy.data.grease_pencils["srtk_gp_data"]
if gp_data.layers.find("srtk_gp_data_layer") < 0:
gp_data.layers.active = ↩︎
gp_data.layers.new(“srtk_gp_data_layer”)
else:
gp_data.layers.active = ↩︎
gp_data.layers["srtk_gp_data_layer"]
frame0_found = False
for f in gp_data.layers.active.frames:
if f.frame_number == 0:
if clear_strokes:
f.clear()
frame0_found = True
break
if not frame0_found:
gp_data.layers.active.frames.new(0)
context.scene.frame_set(0)
gp_data.layers.active.show_points = False
gp_data.layers.active.color = (0, 0.5, 0.5)
context.scene.tool_settings. ↩︎
gpencil_stroke_placement_view3d = 'SURFACE'
context.scene.grease_pencil = gp_data
gp_data.zdepth_offset = 0
existing_gp_obj_index = ↩︎
context.collection.objects.find( ↩︎
srtk_gp_obj_name)
if existing_gp_obj_index < 0:
gp_obj = bpy.data.objects.new( ↩︎
srtk_gp_obj_name, gp_data)
context.collection.objects.link(gp_obj)
else:
gp_obj = context.collection.objects[ ↩︎
existing_gp_obj_index]
gp_obj.data = gp_data
```

列表 6-6：在 Blender 4.2 中设置一个 GP 对象，用于接收输入笔触的指定层和帧（见 `/Ch6/extension/sculpt_retopo_toolkit_4.2/__init__.py`）

我们首先查找名为 `"srtk_gp_data"` 的 GP 数据块（如果尚不存在，则创建它），并将其设置为场景的 GP。然后，我们找到（或创建）名为 `"srtk_gp_data_layer"` 的层，并将其设置为 GP 块的活动层。在此层中，我们然后找到（或创建）帧 #0 作为活动帧，并可选地清除其笔触。场景的当前显示帧也设置为 #0，这样我们就可以在视口中看到它。在这里使用帧 #0 的选择是任意的。

接下来，我们配置 GP 数据块的显示选项。我们禁用绘制笔触中的单个点（`gp_data.layers.active.show_points = False`），使它们看起来像平滑的线条，并将笔触颜色设置为青色 `(0, 0.5, 0.5)`（默认为黑色）。请注意，这里的颜色指定为 RGB 值的三元组，每个值范围从 0 到 1。为了使 GP 笔触粘附到最近的网格表面，我们将变量 `context.scene.tool_settings.gpencil_stroke_placement_view3d` 设置为 `'SURFACE'`。

在配置 `gp_data` 后，接下来我们查找是否存在名为 `srtk_gp_obj_name` 的 GP 对象 `gp_obj`；如果不存在，我们创建它并将其链接到场景（由于此名称在扩展代码中多次引用，我将它存储在全局变量 `srtk_gp_obj_name = "Sculpt_Retopo_Toolkit_GP"` 中）。我们将 `gp_data` 设置为 `gp_obj` 的数据。

### 将 `reset_gp` 适配到 Blender 4.3

在列表 6-7 中，我们将介绍如何将列表 6-6 中的 `reset_gp` 适配到 Blender 4.3。在 4.3 版本中，移除了对旧版 GP 框架 (`bpy.types.GPencilFrame`) 的 `clear()` 方法。作为解决方案，当我们需要清除 GP 笔触（`clear_strokes` 为 `True`）时，我们只需简单地移除旧版 GP 层，并在随后的代码块中重新创建该层。

4.3 版本的另一个变化是，移除了旧版 GP 层集合 (`bpy.types.GreasePencilLayers`) 的 `active` 字段；因此，列表 6-6 中的 `gp_data.layers.active` 行不再有效。作为解决方案，我们设置层集合的 `active_index`：

```
gp_data.layers.active_index = ↩︎
gp_data.layers.find("srtk_gp_data_layer")
```

然后使用 `active_index` 来检索活动层的引用，并将其存储在变量 `active_layer` 中，如下所示：

```
active_layer = gp_data.layers[gp_data.layers.active_index]
```

然后，我们将列表 6-6 中所有 `gp_data.layers.active` 的出现替换为 `active_layer`。

接下来，由于在 4.3 版本的旧版 GP 层 (`bpy.types.GPencilLayer`) 中移除了 `show_points` 字段，因此移除了代码行 `gp_data.layers.active.show_points = False`。

下一个 4.3 版本的变化是，将 `context.scene.tool_settings.gpencil_stroke_placement_view3d` 重命名为 `context.scene.tool_settings.annotation_stroke_placement_view3d`。因此，将 GP 笔触设置为粘附到最近的网格表面的代码行变为

```
context.scene.tool_settings. ↩︎
annotation_stroke_placement_view3d = 'SURFACE'
```

最后，在 Blender 4.3 中，从旧版 GP (`bpy.types.GreasePencil`) 中移除了 `zdepth_offset` 设置。在列表 6-6 中，`gp_data` 是 `bpy.types.GreasePencil` 类型，因此，4.3 版本中不再有效且已移除的行 `gp_data.zdepth_offset = 0`。您可以在 `https://docs.blender.org/api/current/change_log.html` 找到 Blender Python API 的最新更改日志。

```
if clear_strokes:
    if gp_data.layers.find("srtk_gp_data_layer") >= 0:
        gp_data.layers.remove(
            gp_data.layers["srtk_gp_data_layer"])
    if gp_data.layers.find("srtk_gp_data_layer") < 0:
        new_layer = gp_data.layers.new("srtk_gp_data_layer")
        gp_data.layers.active_index = \
            gp_data.layers.find("srtk_gp_data_layer")
        active_layer = gp_data.layers[gp_data.layers.active_index]
        frame0_found = False
        for f in active_layer.frames:
            if f.frame_number == 0:
                frame0_found = True
                break
        if not frame0_found:
            active_layer.frames.new(0)
        context.scene.frame_set(0)
        active_layer.color = (0, 0.5, 0.5)
        context.scene.tool_settings. \
            annotation_stroke_placement_view3d = 'SURFACE'
        context.scene.grease_pencil = gp_data
```

列表 6-7

将 `reset_gp` 函数（列表 6-6）适配到 Blender 4.3（见 `/Ch6/extension/sculpt_retopo_toolkit_4.3/__init__.py`）

### 创建用于访问 reset_gp 的操作符

为了使 `reset_gp` 可供扩展用户使用，我们将创建一个操作符类 `BUTTON_OT_reset_gp`，如列表 6-8 所示，该类在运行时简单地调用 `reset_gp`。

```
class BUTTON_OT_reset_gp(Operator):
    bl_idname = "button.reset_gp"
    bl_label = "Reset GP"
    '''Reset GP'''
    def execute(self, context):
        reset_gp(context, clear_strokes=True)
        self.report({'INFO'},
            "Sculpt & Retopo Toolkit: Reset GP.")
        return {'FINISHED'}
```

列表 6-8

创建用于访问 `reset_gp` 的操作符类（见 `/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`）

稍后，我们将把这个操作符连接到扩展 UI 面板的绘制代码中的按钮，以便用户可以使用操作符擦除笔触或重新配置 GP 的设置。回想一下，操作符的 `bl_idname` 是我们将用于将其插入 UI 面板的，而其 `bl_label` 是将显示在按钮上的文本。

如您将很快看到的，`reset_gp` 也由扩展的其他操作符内部使用，以在处理完毕后擦除笔触或切换到正确的 GP、层和帧以查找输入。

### 创建用于召唤 GP 绘制的操作符（用 GP 绘制）

接下来，我们将探讨如何实现 Blender 4.2 的“用 GP 绘制”操作符（列表 6-9），该操作符重置（或初始化）GP 并将其切换到绘制模式。我们将在介绍列表 6-9 后立即介绍如何将其适配到 Blender 4.3。

```
class BUTTON_OT_draw_with_GP(Operator):
    bl_idname = 'button.draw_with_gp'
    bl_label = 'Draw with GP'
    '''Draw with GP'''
    def execute(self, context):
        # —--- SNIPPED —---
        gp_obj.select_set(True)
        context.view_layer.objects.active = gp_obj
        context_override = \
            mesh_editing_ops.get_context_override(
                context, 'VIEW_3D', 'WINDOW')
        with bpy.context.temp_override(**context_override):
            bpy.ops.object.mode_set(mode='PAINT_GPENCIL')
        self.report({'INFO'},
            'Sculpt & Retopo Toolkit: Draw with GP.')
        return {'FINISHED'}
```

列表 6-9

实现“用 GP 绘制”操作符（见 `/Ch6/extension/sculpt_retopo_toolkit_4.2/__init__.py`）

在 `execute` 中，操作符首先调用列表 6-6 (6-7) 中的 `reset_gp()`，该操作初始化（或重置）GP 的设置，但不擦除 GP 的笔触（`clear_strokes=False`）。请记住，此操作符的目的是为用户提供方便，召唤 GP（使其处于活动状态并处于正确的模式以进行绘制）——它不应擦除已绘制的笔触，以便用户可以从上次停止的地方继续。用户应使用列表 6-8 中实现的“Reset GP”按钮来擦除笔触。

接下来，操作符获取 GP 对象的引用，取消选择所有对象并选择 GP 并使其成为活动对象，然后使用上下文覆盖将其切换到绘制模式（`mode='PAINT_GPENCIL'`），假装从视口调用 `bpy.ops.object.mode_set`。

### 将“用 GP 绘制”操作符适配到 Blender 4.3

列表 6-10 显示了 `BUTTON_OT_draw_with_GP` 的摘录，其中 4.3 版本的代码更改用 **粗体** 标记。在 Blender 4.3 中，我们不再使用上下文覆盖将 GP 切换到绘制模式（如列表 6-9 中下划线部分所示），而是按工具栏中的注释按钮，使用行 `bpy.ops.wm.tool_set_by_id(name="builtin.annotate")`（如列表 6-10 中用 **粗体** 标记所示）。

```
class BUTTON_OT_draw_with_GP(Operator):
    bl_idname = "button.draw_with_gp"
    bl_label = "Draw with GP"
    '''Draw with GP'''
    def execute(self, context):
        # —--- SNIPPED —---
        gp_obj.select_set(True)
        context.view_layer.objects.active = gp_obj
        bpy.ops.wm.tool_set_by_id(name="builtin.annotate")
        # —--- SNIPPED —---
```

列表 6-10

将“用 GP 绘制”操作符适配到 Blender 4.3（见 `/Ch6/extension/sculpt_retopo_toolkit_4.3/__init__.py`）

## 为工具包实现雕刻和内外边缘功能

在雕刻（高多边形）网格上做出精确选择通常很困难，因为你不能像在低多边形网格上那样选择单个顶点和边。使用 GP 绘制选择的能力让你能够非常快速、轻松地做出相对准确的选择。*雕刻*操作符允许你使用 GP 在雕刻模型上绘制任意形状的孔，以定义你想要切割出的网格部分。在接下来的几节中，我们将深入了解*雕刻*是如何完成这一点的。

### 使用油墨笔划进行刀片投影

用户使用 GP 在所选网格上绘制形状以勾勒出要进行的切割后，第一步是创建基于 GP 划痕的网格上的边缘，这些边缘最终将成为孔的边界。为此，我们将 GP 划痕转换为曲线对象，然后使用曲线作为刀片投影（编辑模式下的 3D 视图，网格➤刀片投影）的“饼干切割器”对象，它就像将曲线投影到网格表面然后使用刀片工具追踪它一样。此过程在列表 6-11 中显示的 `gp_knife_project` 函数中实现。

```
def gp_knife_project(context, mesh_obj_to_edit):
    existing_gp_obj_index = context.collection.objects.find(srtk_gp_obj_name)
    gp_obj = context.collection.objects[existing_gp_obj_index]
    curve_data = bpy.data.curves.new(name="curve_data", type='CURVE')
    curve_data.dimensions = '3D'
    curve_obj = bpy.data.objects.new(name="curve_obj", object_data=curve_data)
    context.collection.objects.link(curve_obj)
    num_pts = 0
    layer = gp_obj.data.layers.active
    for f in layer.frames:
        for s in f.strokes:
            s_spline_data = curve_obj.data.splines.new(type='POLY')
            s_num_pts = len(s.points)
            if s_num_pts < 1:
                continue
            num_pts += s_num_pts
            s_spline_data.points.add(s_num_pts - 1)
            for i in range(s_num_pts):
                pi = s.points[i].co
                s_spline_data.points[i].co = [pi[0], pi[1], pi[2], 1]
            s_spline_data.points.add(1)
            p0 = s.points[0].co
            s_spline_data.points[-1].co = [p0[0], p0[1], p0[2], 1]
    if num_pts < 3:
        return False, None, num_pts
    for obj in context.view_layer.objects:
        obj.select_set(False)
    context.view_layer.objects.active = mesh_obj_to_edit
    mesh_obj_to_edit.select_set(True)
    curve_obj.select_set(True)
    context_override = mesh_editing_ops.get_context_override(context, 'VIEW_3D', 'WINDOW')
    with bpy.context.temp_override(**context_override):
        bpy.ops.object.mode_set(mode='EDIT')
    context.scene.tool_settings.mesh_select_mode[1] = True
    context_override = mesh_editing_ops.get_context_override(context, 'VIEW_3D', 'WINDOW')
    with bpy.context.temp_override(**context_override):
        bpy.ops.mesh.knife_project(cut_through=context.scene.cut_thru_checkbox)
    reset_gp(context, clear_strokes=True)
    return True, curve_obj, num_pts
```

**Listing 6-11**
使用基于 GP 划痕创建的曲线进行刀片投影（见`/Ch6/extension/sculpt_retopo_toolkit_4.2/__init__.py`）

我们首先查找扩展的 GP。然后，我们通过调用`bpy.data.curves.new`并使用`type='CURVE'`来创建一个空的曲线数据块`curve_data`，并将其维度设置为`'3D'`。然后，我们使用`curve_data`来创建一个新的曲线对象`curve_obj`并将其链接到场景。

在下一个代码块中，我们遍历 GP 活动层下的帧，并将每个划痕`s`转换为`curve_obj.data`下的新多边形样条块（`s_spline_data = curve_obj.data.splines.new(type='POLY')`）。多边形样条块在创建时有一个点，因此为了使其与划痕长度相同，我们在样条中添加（`s_num_pts - 1`）个点，其中`s_num_pts`是划痕`s`中的点数。然后，我们遍历 s 中的点并将划痕中每个点的坐标复制到多边形样条块中的对应点。请注意，多边形样条块中一个点的坐标有四个数字——我们复制划痕中对应点的坐标的前三个（即 X、Y 和 Z），并将 1 用于最后一个数字（`[pi[0], pi[1], pi[2], 1]`）。在我们将划痕的所有点的坐标复制到样条中之后，我们在样条的末尾添加一个额外的点并将划痕的第一个点的坐标复制过来——这是为了使样条成为一个封闭的环，这样刀片投影就能更好地切割。

在将 GP 划痕转换为样条的过程中，我们记录了来自所有样条的总点数`num_pts`。如果`num_pts`小于 3（因此不能构成有效的多边形），我们知道我们无法使用它进行切割，我们可以失败操作并提前返回。

将划痕转换为样条后，我们现在准备执行刀片投影。我们取消选择所有对象，将对象设置为执行刀片投影的对象（`mesh_obj_to_edit`）并激活它，然后选择`mesh_obj_to_edit`和`curve_obj`。然后，我们使用上下文覆盖调用`bpy.ops.mesh.knife_project`，使用切透复选框的值（见列表 6-4）作为其`cut_through`参数（`cut_through=context.scene.cut_thru_checkbox`）。

最后，我们通过使用`reset_gp`（列表 6-6 (6-7））并设置`clear_strokes`为`True`来删除 GP 划痕，并返回一个布尔值来指示刀片投影操作是否成功，以及从 GP 划痕转换而来的曲线对象和曲线中的点数。

### 将 `gp_knife_project` 适配到 Blender 4.3

要将`gp_knife_project`适配到 4.3，只需对列表 6-11 中的行进行一行更改，即将`layer = gp_obj.data.layers.active`替换为`layer = gp_obj.data.layers[gp_obj.data.layers.active_index]`。回想一下，在“将 `reset_gp` 适配到 Blender 4.3”部分，在 4.3 中，遗留 GP 层集合（`bpy.types.GreasePencilLayers`）的`active`字段被删除；因此，作为解决方案，我们使用层集合的`active_index`来查找活动层。

### 实现雕刻操作符

我们现在准备实现雕刻操作符，它基于 GP 划痕执行刀片投影，然后使用布尔修改器执行差集操作以切割形状。

由于雕刻需要选择一个网格对象进行编辑，并且用户已经使用 GP 绘制了要切割的形状，因此我们编写了一个辅助函数`gp_strokes_mesh_selection_check`（列表 6-12），该函数检查这些条件中的每一个，如果未满足则报告警告消息。由于我们在`reset_gp()`中将帧数默认设置为 0，因此我们检查划痕的数量。

```
def gp_strokes_mesh_selection_check(self, context, mesh_obj_to_edit):
    if len(context.scene.grease_pencil.layers.active.frames[0].strokes)==0:
        self.report({'WARNING'}, 'Sculpt & Retopo Toolkit: No GP strokes.')
        return False
    if not mesh_obj_to_edit:
        self.report({'WARNING'}, 'Sculpt & Retopo Toolkit: No mesh object selected to edit.')
        return False
    return True
```

**Listing 6-12**
检查是否已选择网格对象进行编辑以及用户是否已制作 GP 划痕的辅助函数（见`/Ch6/extension/sculpt_retopo_toolkit_4.2/__init__.py`）

#### 将 `gp_strokes_mesh_selection_check` 适配到 Blender 4.3

要将`gp_strokes_mesh_selection_check`适配到 Blender 4.3，在列表 6-12 中的第一个`if`语句中，我们将

```
context.scene.grease_pencil.layers.active
```

替换为

```
context.scene.grease_pencil.layers[↩︎
context.scene.grease_pencil.layers.active_index]
```

基本上是使用`active_index`查找 GP 活动层，而不是直接访问它。

##### 实现 Carve 运算符

我们现在可以深入探讨 Carve 运算符的实现，它显示在列表 6-13 中。我们首先从列表 6-6 (6-7)中调用`reset_gp()`，确保 GP 有效，并将 GP 设置为正确的层和帧，然后调用`gp_strokes_mesh_selection_check`（列表 6-12）来检查用户是否已经绘制了笔触并选择了一个网格对象进行编辑。如果是这样，我们调用`gp_knife_project`（列表 6-11）将 GP 笔触转换为曲线对象，并使用它对选定的网格进行刀片投影。

如果刀片投影失败，我们向用户报告一个警告；否则，我们尝试通过调用`bpy.ops.mesh.separate(type='SELECTED')`来分离网格上选定的部分（这些是由刀片投影创建的边缘），如果无法完成，刀片投影可能没有使用闭合回路进行投影；因此，没有必要继续进行，因为我们无法成功切割出孔。

我们现在准备好切割形状。我们向网格添加布尔修改器以进行编辑（`obj_to_be_carved`），将操作类型设置为`'DIFFERENCE'`，并将曲线（`hole_template_obj`）作为要与之进行差集的对象。然后，在上下文覆盖（就像从视口一样），我们将`obj_to_be_carved`切换到对象模式，在那里我们应用布尔修改器。

切割完成后，我们可以通过删除曲线（`hole_template_obj`）以及被切割的网格部分（布尔修改器差集的结果），即最后创建的对象（`context.scene.objects[-1]`）来清理。我们还通过`context.scene.select_mesh_dropdown = None`重置了编辑网格下拉菜单。

```python
class BUTTON_OT_carve(Operator):
bl_idname = "button.carve"
bl_label = "Carve"
'''Carve'''
def execute(self, context):
reset_gp(context, clear_strokes=False)
obj_to_be_carved = context.scene.select_mesh_dropdown
if not gp_strokes_mesh_selection_check(self, ↩︎
context, obj_to_be_carved):
return {'FINISHED'}
knife_project_success, hole_template_obj, num_pts = ↩︎
gp_knife_project(context, obj_to_be_carved)
if not knife_project_success:
if num_pts < 3:
self.report({'WARNING'},  ↩︎
'Sculpt & Retopo Toolkit: ↩︎
Carve - GP stroke does not ↩︎
define a polygon.')
else:
self.report({'WARNING'}, 'Sculpt & Retopo ↩︎
Toolkit: Carve - Knife project from ↩︎
GP strokes failed.')
return {'FINISHED'}
try:
bpy.ops.mesh.separate(type='SELECTED')
except:
self.report({'WARNING'}, 'Sculpt & Retopo ↩︎
Toolkit: Carve - Draw a hole to carve with ↩︎
a closed loop.')
return {'FINISHED'}
hole_template_obj.select_set(True)
if hole_template_obj != obj_to_be_carved and ↩︎
hole_template_obj.type == 'MESH':
boolean_mod = obj_to_be_carved.modifiers.new( ↩︎
"boolean_mod", 'BOOLEAN')
boolean_mod.object = hole_template_obj
boolean_mod.operation = 'DIFFERENCE'
context.scene.tool_settings. ↩︎
mesh_select_mode[1] = True
context_override = ↩︎
mesh_editing_ops.get_context_override( ↩︎
context, 'VIEW_3D', 'WINDOW')
with bpy.context.temp_override(**context_override):
bpy.ops.object.mode_set(mode='OBJECT')
bpy.ops.object.modifier_apply( ↩︎
modifier=boolean_mod.name)
bpy.data.objects.remove(hole_template_obj)
bpy.data.objects.remove(context.scene.objects[-1])
context.scene.select_mesh_dropdown = None
self.report({'INFO'}, 'Sculpt & Retopo Toolkit: ↩︎
Carve.')
return {'FINISHED'}
```

Listing 6-13
实现 Carve 运算符（见`/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`）

您可以在图 6-5 和 6-6 中看到使用 Carve 运算符在网格上切割 GP 绘制的形状的示例，其中 Cut Through 复选框未勾选（仅切割前侧）和勾选（切割到背面），分别。

![两个并排的圆柱形对象的三维渲染图，底部和顶部都有膨胀。左图显示了表面上的蓝色字母"L"轮廓。右图显示了相同的对象，上面用黑色雕刻了字母"L"。背景是一个网格图案，表明这是一个数字建模环境。](img/636976_1_En_6_Fig6_HTML.jpg)

图 6-6
当 Cut Through 复选框勾选时，Carve 切割通过网格到背面，如图右所示

![两个并排的猴子头三维线框模型。左图在额头上有星形轮廓，而右图在同一区域有星形凹槽。模型显示在网格背景上，突出了轮廓和凹槽星形的差异。](img/636976_1_En_6_Fig5_HTML.jpg)

图 6-5
网格上的 GP 笔触（左）被转换为曲线，然后用作刀片投影的“饼干切割器”对象，切割网格（右）。`cut_through`设置为`False`，因此只切割网格的近侧（笔触绘制的地方）

您可能已经注意到，您可以选择像`gp_strokes_mesh_selection_check`（列表 6-12）这样的辅助函数，并在 Carve 运算符的`execute`方法中调用它，而不是实现 Carve 的`poll`方法并做同样的检查，如列表 6-14 所示。

我选择列表 6-12 的原因是，如果任一条件不满足，您可以调用`self.report`来显示适当的警告消息。如果您像列表 6-14 中那样走`poll`方法路线，如果`poll`返回`False`（如果任一条件失败），则 Carve 按钮会变灰；然而，用户无法知道原因，因为在`poll`中*无法*调用`self.report`。

#### 实现进出集操作符

列表 6-15 中的进出集操作符接受一个 GP 绘制的形状，并根据进出集数量滑块的值将其用于进出网格。该操作符的起始方式与 Carve 相同：首先，调用 `reset_gp()`（列表 6-6 (6-7））以确保 GP 是有效的，并设置为正确的活动层和帧，然后调用 `gp_strokes_mesh_selection_check`（列表 6-12）以检查是否已选择网格进行编辑，并且用户已绘制 GP 线条，之后调用 `gp_knife_project`（列表 6-11）将 GP 线条转换为曲线对象，并使用它执行刀片投影。

如果刀片投影成功，进出集操作符随后将投影形状拉伸，并调用 `bpy.ops.transform.shrink_fatten` 通过收缩/膨胀（在编辑模式下，工具栏（T 键）➤ 收缩/膨胀或网格 ➤ 变换 ➤ 收缩/膨胀（Alt-S））创建内嵌或外扩效果，根据进出集滑块的值（`context.scene.inoutset_amount`）。最后，调用 `bpy.data.objects.remove` 来移除轮廓曲线对象（`hole_template_obj`），并通过 `context.scene.select_mesh_dropdown = None` 重置编辑网格下拉菜单。

```python
class BUTTON_OT_inset(Operator):
    bl_idname = "button.inset"
    bl_label = "内嵌"
    '''内嵌'''

    def execute(self, context):
        reset_gp(context, clear_strokes=False)
        obj_to_inset = context.scene.select_mesh_dropdown
        if not gp_strokes_mesh_selection_check(self,
                                               context, obj_to_inset):
            return {'FINISHED'}
        knife_project_success, hole_template_obj, _ = \
            gp_knife_project(context, obj_to_inset)
        if knife_project_success:
            bpy.ops.mesh.extrude_region_move(
                TRANSFORM_OT_translate={
                    'value': Vector((0, 0, 0))})
            bpy.ops.transform.shrink_fatten(
                value=context.scene.inoutset_amount)
            bpy.data.objects.remove(hole_template_obj)
            context.scene.select_mesh_dropdown = None
            self.report({'INFO'},
                        'Sculpt & Retopo Toolkit: In/Outset.')
        return {'FINISHED'}
```

列表 6-15

实现进出集操作符（见 `/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`）

您可以在图 6-7 中看到使用列表 6-15 来进出网格上 GP 绘制的选择示例，无论是否勾选了通过检查框，以及如何使用进出集操作符编辑网格。

![img/636976_1_En_6_Fig7_HTML.jpg](img/636976_1_En_6_Fig7_HTML.jpg)

一个包含四个 3D 建模图像的网格，显示一个猴头和一个带有突出显示部分的球体。图像 1：猴头的前额上有一个突出显示的曲线部分。图像 2：类似视图，前额上有不同的突出显示部分。图像 3：球体上有一个大型的突出显示的曲线部分。图像 4：球体上有较小的突出显示部分。每个图像的左上角都标有 1 到 4 的编号。

图 6-7

使用进出集操作符编辑网格。（1）未勾选通过检查框的 0.1 外扩。（2）勾选通过检查框的 0.13 外扩。注意苏珊娜头部的前后两侧都有心形突出部分。（3）未勾选通过检查框的 -0.05 内嵌。（4）勾选通过检查框的 -0.08 内嵌。注意球体两侧的 X 形凹痕。

### 重新拓扑

拓扑是指网格表面的顶点、边和面的组织。通常可以使用多个拓扑配置来定义相同的网格表面。对于旨在用于静态场景的网格，例如非活动物体或用于渲染静态图像的物体，它们的底层拓扑通常不会对渲染结果产生很大影响，除了可能由纹理拉伸到不均匀或问题三角形面引入的伪影。

然而，对于旨在通过变形进行动画的网格，其底层拓扑的影响要大得多。例如，当一个人张开嘴时，他的嘴唇和周围的肌肉会像扩大的一组同心圆一样向外径向扩张。如果边流违背这种变形趋势，产生的动画将看起来笨拙且不自然。因此，提前规划符合主题自然轮廓和肌肉收缩的有意边流非常重要。

在第 4 章节中，您学习了如何使用边环构建和编辑网格，以产生具有有意边流的模型，这些模型可以干净地变形和动画。您通过直接操纵网格一小部分的顶点、边和面，并通过添加环逐步构建模型来实现这一点。以这种方式构建模型允许您直接控制其底层拓扑。然而，许多人更喜欢雕刻，因为您可以在不陷入其底层结构的情况下专注于创建模型的轮廓，而其他人则发现雕刻是一种更直观和自然的建模方式，因为您可以利用您对处理真实粘土的了解。雕刻允许您创建具有复杂细节的高分辨率网格；然而，这些网格通常具有杂乱的拓扑，这阻止了它们干净地变形和动画，并且多边形计数过高，无法在实时应用中渲染和动画，例如需要高帧率（例如，60+ fps）且具有高响应性的游戏。为了解决这些问题，产生了重新拓扑。**重新拓扑**是指重新创建雕刻模型的低多边形版本，其边流遵循其主题的自然变形趋势，使低多边形模型适合动画和在需要高帧率（例如，60+ fps）且具有高响应性的实时应用（例如，游戏）中使用。

#### 制作“绘制网格”重拓扑辅助工具

我的下一个灵感来源于 Blender Market 上出售的 RetopoFlow 插件（[`https://blendermarket.com/products/retopoflow`](https://blendermarket.com/products/retopoflow)），这是一个重拓扑工具套件，它提供了从精细（到顶点级别）到粗糙（一次布局整个面环）的控制。我钦佩用户似乎能够毫不费力且直观地使用鼠标光标在高清模型表面布局简化后的几何形状。我还喜欢这样一个事实，即当你使用 RetopoFlow 向重拓扑网格添加新几何形状时，它将自动附着在原始高多边形表面的表面上。

由于我们在本章前面已经实现了 GP 功能，用于在网格表面绘制笔触，因此我们可以利用它创建一个受 RetopoFlow 启发的非常基本的绘制网格工具，形式为一个操作符，该操作符会自动创建一个网格，该网格根据你在网格上绘制的垂直 GP 笔触来符合网格的表面。如果你把 GP 笔触想象成吉他上的品位线，那么操作符将自动添加“弦”，以形成网格。

请注意，绘制网格在行为上与 RetopoFlow 的轮廓工具有些相似；区别在于绘制网格只允许你以单方向序列绘制笔触，并在原始网格的当前视图可见的侧面创建单个网格层，而轮廓允许你从任何方向、无序地绘制笔触，并在现有笔触之间添加更多笔触，同时创建围绕原始网格的新几何形状。另一个区别是绘制网格旨在与任何形状的网格一起使用，而轮廓旨在与大致呈圆柱形的网格一起使用。在输入方案方面，绘制网格和轮廓相似，因为它们都允许用户以类似绘画的、流畅的动作来表示要添加新边的位置；然而，绘制网格明确使用 GP 笔触，而轮廓使用鼠标光标。你还需要提前绘制所有你想添加更多边的位置，使用绘制网格。

我们将绘制网格作为操作符类添加到本章中一直在工作的雕刻和重拓扑工具包扩展中，如列表 6-16 所示。

```python
class BUTTON_OT_draw_grid(Operator):
    bl_idname = "button.draw_grid"
    bl_label = "Draw Grid"
    '''Draw Grid'''

    def execute(self, context):
        reset_gp(context, clear_strokes=False)
        obj_to_add_grid = context.scene.select_mesh_dropdown
        if not gp_strokes_mesh_selection_check(
                self, context, obj_to_add_grid):
            return {'FINISHED'}
        existing_gp_obj_index = context.collection. \
            objects.find(srtk_gp_obj_name)
        gp_obj = context.collection.objects[
            existing_gp_obj_index]
        for obj in context.view_layer.objects:
            obj.select_set(False)
        context.view_layer.objects.active = obj_to_add_grid
        obj_to_add_grid.select_set(True)
```


context_override = ↩︎

mesh_editing_ops.get_context_override( ↩︎

context, 'VIEW_3D', 'WINDOW')

with bpy.context.temp_override(**context_override):

bpy.ops.object.mode_set(mode = 'OBJECT')

context_override = ↩︎

mesh_editing_ops.get_context_override( ↩︎

context, 'VIEW_3D', 'WINDOW')

with bpy.context.temp_override(**context_override):

bpy.ops.object.transform_apply( ↩︎

location=True, rotation=True, scale=True)

bpy.ops.object.mode_set(mode = 'EDIT')

context_override = ↩︎

mesh_editing_ops.get_context_override( ↩︎

context, 'VIEW_3D', 'WINDOW')

with bpy.context.temp_override(**context_override):

bpy.ops.mesh.select_all(action='DESELECT')

context.scene.tool_settings.use_snap = True

context.scene.tool_settings.snap_elements = {'FACE'}

context.scene.tool_settings.snap_target = 'CLOSEST'

context.scene.tool_settings.use_snap_self = True

bm = bmesh.from_edit_mesh(obj_to_add_grid.data)

verts_prev_stroke = []

for s in gp_obj.data.layers.active.frames[0].strokes:

num_pts = len(s.points)

if num_pts  0:

num_verts_to_bridge = min( ↩︎

len(verts_prev_stroke), ↩︎

len(verts_cur_stroke))

for j in range(num_verts_to_bridge):

e = bm.edges.new([verts_prev_stroke[j], ↩︎

verts_cur_stroke[j]])

e.select = True

verts_prev_stroke = verts_cur_stroke

bpy.ops.mesh.edge_face_add()

bmesh.update_edit_mesh(obj_to_add_grid.data)

context.view_layer.update()

self.report({'INFO'}, ↩︎

'Sculpt & Retopo Toolkit: Draw Grid.')

context.scene.select_mesh_dropdown = None

reset_gp(context, clear_strokes=True)

return {'FINISHED'}

Listing 6-16

实现绘制网格操作符（见`/Ch6/extension/sculpt_retopo_toolkit_4.2/__init__.py`）

```
首先，我们调用`reset_gp()`（列表 6-6 (6-7))以确保 GP 有效并设置为正确的活动层和帧，然后调用`gp_strokes_mesh_selection_check`（列表 6-12)来检查是否已选择一个网格用于编辑（`obj_to_add_grid`）并且用户已经绘制了 GP 笔触。如果是这样，我们通过取消选择场景中的所有对象、将`obj_to_add_grid`设置为活动对象并选择它、然后将其更改为对象模式并应用所有变换（因此任何后续的吸附都将按预期工作）来准备`obj_to_add_grid`以添加新几何形状。然后我们将`obj_to_add_grid`切换到编辑模式并再次取消选择所有对象。

请注意，你需要使用一个上下文覆盖来切换到对象模式，然后创建另一个上下文覆盖来调用`bpy.ops.object.transform_apply`（而不是在同一个覆盖下调用它）。这是因为`bpy.ops.object.transform_apply`只在工作在对象模式下，因此我们需要基于模式切换后的上下文创建一个新的覆盖。同样，你需要在单个上下文覆盖下切换到编辑模式，然后创建另一个覆盖来调用`bpy.ops.mesh.select_all(action='DESELECT')`（这只能在编辑模式下工作）。

接下来，我们启用吸附到最近的表面（到对象本身），以便新几何形状附着在活动对象的表面上。然后我们从`obj_to_add_grid.data`创建一个`BMesh`实例`bm`，这样我们就可以开始向它添加几何形状。
```

我们进入一个循环，每次迭代将一条 GP 笔划转换为网格线。我们使用一个`IntProperty`（`context.scene.num_grid_lines`）让用户输入应该垂直切割 GP 笔划的网格线数量，以控制网格的多边形数量。如果一条笔划包含的点数少于垂直网格线的数量，则跳过该笔划。

我们通过将笔划中的点数除以垂直网格线的数量，并使用`floor`（来自 Python 模块`math`）向下取整到最接近的整数来计算每对相邻垂直网格线之间点的间隔。例如，如果一条笔划有 16 个点，而我们想要 5 条网格线穿过，那么你会在点#0、#3、#6 等处创建顶点，并使用边将每个顶点与其之前创建的顶点连接起来。

请注意，当你根据 GP 笔划中的点创建顶点时，你需要从该顶点所在的坐标中减去要添加顶点的对象的位置——这是因为该点的参考框架是全球坐标系（相对于视口的原点），而顶点的参考框架是对象的局部坐标系（相对于对象的位置）。例如，如果笔划点在（3，4，5）处，而你要添加顶点的对象位置在（0，1，2）处，那么你需要创建顶点在（3-0，4-1，5-2），即（3，3，3）。

我们创建时选择每个顶点和边，这样当我们完成网格时，整个网格都被选中，我们只需要调用一次`bpy.ops.mesh.edge_face_add()`（F 键）来填充所有网格面。我们还记录了从每个笔划创建的顶点，这样我们就可以按笔划连接顶点。请注意，由于每个笔划中的点数不同，我们只连接与较短的笔划允许的顶点数一样多的顶点。例如，如果我们正在连接一个有六个顶点的网格线和一个有四个顶点的网格线，我们只会在这两者之间连接四个顶点对。

最后，操作员通过`context.scene.select_mesh_dropdown = None`通过编辑网格清除选中的网格，并通过`reset_gp(context, clear_strokes=True)`清除 GP 笔划，以便将扩展返回到下一个编辑准备就绪的状态。

您可以在图 6-8 中看到使用不同数量的网格线使用 Draw Grid 操作员的示例。

![](img/636976_1_En_6_Fig8_HTML.jpg)

三张并排的 3D 球体模型图像显示了网格编辑的不同阶段。第一个球体有一个基本的线框，线条最少。第二个球体显示了一个更密集的线框，有额外的顶点和边。第三个球体显示了一个更复杂的线框，有突出显示的橙色顶点和边，表示进一步编辑的选中区域。背景是一个典型的 3D 建模软件的深色网格。

图 6-8

在细分二十面体（左）上使用 Draw Grid 操作员绘制五条（中间）和十条（右侧）网格线的示例。您可以看到生成的网格符合二十面体的表面

#### 将 Draw Grid 操作员适配到 Blender 4.3

我们只需要更改一行代码，就可以将 Draw Grid 操作员适配到 Blender 4.3。我们用以下代码替换列表 6-16 中的以下行：

```
for s in gp_obj.data.layers.active.frames[0].strokes:
```

为：

```
for s in gp_obj.data.layers[gp_obj.data.layers.active_index].frames[0].strokes:,
```


其中我们再次使用`active_index`来查找活动 GP 层而不是直接访问它。

#### 使用 BMesh 连接数据分析网格拓扑

在本节中，我将向您展示如何使用网格的连接数据来评估其拓扑质量。您将学习如何从任何顶点开始，找到与之相连的边，然后使用该概念快速找到网格上的问题区域，例如极点或角角度太尖锐（或太钝）的面。

##### 通过 BMesh 访问顶点的连接边

让我们通过一个示例来学习如何使用`BMesh`通过`link_edges`变量访问顶点的连接边。转到脚本工作区，并确保 3D 视图处于对象模式。在 Python 控制台中输入以下命令，将原始立方体对象添加到场景中（如果还没有的话），将其设置为活动对象，切换到编辑模式，取消选择所有对象，并为编辑创建一个`BMesh`实例`bm`。

```python
>>> bpy.ops.mesh.primitive_cube_add(location=(0, 0, 0))

{'FINISHED'}

>>> cube = bpy.context.scene.objects["Cube"]

>>> bpy.context.view_layer.objects.active = cube

>>> bpy.ops.object.mode_set(mode='EDIT')

{'FINISHED'}

>>> bpy.ops.mesh.select_all(action='DESELECT')

{'FINISHED'}

>>> import bmesh

>>> bm = bmesh.from_edit_mesh(cube.data)
```

我们还将切换到顶点和边选择：

```python
>>> bpy.context.tool_settings.mesh_select_mode = [True, True, False]
```

并启用网格元素索引显示，以便稍后当我们选择立方体上的顶点和其连接的边时，我们可以看到它们的索引。

提示

回想一下，从第 4 章，要启用选中网格元素索引的显示（例如，选中边的索引），您需要启用编辑➤首选项…➤界面➤显示➤开发者额外功能，然后在编辑模式下的 3D 视图中，转到网格编辑覆盖菜单（右上角，从左数第四个按钮），并检查开发者➤索引复选框。

您可以通过顶点的`link_edges`变量访问与顶点相连的边，如下所示：

```python
>>> bm.verts.ensure_lookup_table()

>>> bm.verts[5].link_edges

>>> bm.verts[5].link_edges[0]
```

这揭示了与顶点#5 相连的第一个边是边#8，其端点是#7 和#5。为了验证这一点，使用以下命令在`for`循环中选中顶点#5 的所有连接边，以在视图中显示它们（在输入每行`for`循环后按 Enter 键，并在循环的最后一行后额外按一次 Enter 键以标记其结束）。

```python
>>> for e in bm.verts[5].link_edges:

...     e.select = True

...     bmesh.update_edit_mesh(cube.data)

...
```

您应该在视图中看到与顶点#5 相连的三个边被选中，在 Blender 4.2 中，这些边是边#8、#9 和#11。Python 内置的`len`函数也可以用于`link_edges`以找到其长度，这告诉我们有多少边与该顶点相连：

```python
>>> len(bm.verts[5].link_edges)
```

类似地，您可以通过`link_faces`访问与顶点相连的面，如下所示：

```python
>>> bm.verts[5].link_faces

>>> len(bm.verts[5].link_faces)

>>> for f in bm.verts[5].link_faces:

...     print(f)

...
```

这告诉我们顶点#5 连接到三个四边形（具有四个顶点的面，`totverts=4`）：面#5、面#2 和面#3。

##### 通过顶点的链接边寻找极点

综合来看，让我们看看一个利用 `link_edges` 分析拓扑的例子。回想一下，极点是具有三个、五个或更多连接边的顶点。极点通常被认为是不理想的，因为它们终止边环。然而，由于通常无法完全避免极点，因此它们应该被谨慎且策略性地放置在网格上以重新导向边环。因此，在重新拓扑会话期间，跟踪极点所在位置及其在网格上的分布情况是有帮助的。

你可以编写一个类似于 `select_poles` 的函数，如列表 6-17 所示，以自动选择活动网格对象上的所有极点，这样你可以快速找到它们。从下载的源代码中打开 `/Ch6/text_editor/mesh_connectivity.py`，在内置文本编辑器中跟随。

```python
def select_poles(context):

obj = context.view_layer.objects.active

if obj is not None and obj.type=='MESH':

bpy.ops.object.mode_set(mode='EDIT')

bpy.ops.mesh.select_all(action='DESELECT')

context.tool_settings.mesh_select_mode = ↩︎

[True, False, False]

bm = bmesh.from_edit_mesh(obj.data)

for v in bm.verts:

valence = len(v.link_edges)

if valence == 3 or valence > 4:

v.select = True

bmesh.update_edit_mesh(obj.data)

context.view_layer.update()
```

列表 6-17

在活动网格对象上选择极点（具有 3 个或≥5 个连接边的顶点）（见 `/Ch6/text_editor/mesh_connectivity.py`）

首先，我们将创建一个变量 `obj` 来存储对当前场景（传入的上下文）中活动对象的引用，这样就可以减少输入量。在继续之前，我们将检查 `obj` 是否是一个有效的网格对象，然后切换到编辑模式，取消选择所有对象，设置选择模式为顶点，并创建一个 `BMesh` 实例 `bm` 以访问 `obj` 的网格数据 (`obj.data`)。

然后，我们进入一个 `for` 循环来遍历 `obj` 的顶点。对于每个顶点，我们检查连接到它的边的数量 (`len(v.link_edges)`)。如果它是 3 个、5 个或更多，那么根据定义，该顶点是一个极点，因此我们选择它。图 6-9 展示了调用 `select_poles` 来选择 Suzanne（内置的原始猴子网格）上所有极点的示例。

![img/636976_1_En_6_Fig9_HTML.jpg](img/636976_1_En_6_Fig9_HTML.jpg)

在一个 3D 建模软件界面中显示的低多边形猴子头 3D 模型。模型从两个角度显示：左前和右后。网格用橙色线条突出显示，指示边和顶点。背景是一个典型的 3D 建模环境中的深色网格。

图 6-9

使用列表 6-17 中的 `select_poles` 函数选择 Suzanne 上的极点

##### 寻找尖锐（或钝）的面角

在重新拓扑网格时，我们通常希望尽可能均匀地使面均匀，以减少在应用纹理时的拉伸或扭曲。为了帮助这个过程，我们可以编写一个函数来通过分析每个面顶点的连接边来识别具有异常尖锐（或钝）角的面。

###### 寻找两条边之间的角度

第一步是编写一个类似于 `get_angle_between_edges` 的函数（列表 6-18），以计算共享一个顶点的两条给定边之间的角度（我们稍后可以使用它来获取面的每个角的角度）。

```python
def get_angle_between_edges(e1, e2):

if e1.verts[0] in e2.verts:

vert_shared = e1.verts[0]

else:

vert_shared = e1.verts[1]

e1_end_v = e1.other_vert(vert_shared)

e2_end_v = e2.other_vert(vert_shared)

vector1 = e1_end_v.co - vert_shared.co

vector2 = e2_end_v.co - vert_shared.co

return get_angle_between_vectors(vector1, vector2)
```

列表 6-18

获取共享一个顶点的两条边之间的角度（见 `/Ch6/text_editor/mesh_connectivity.py`）

为了使事情简单，我们跳过了输入验证，并假设函数的调用者已经验证了传入的两个 `BMesh` 边 `e1` 和 `e2` 共享一个端点。我们的首要任务是找到这个共享顶点。为此，我们检查 `e1` 的第一个顶点是否也是 `e2` 的顶点之一（`if e1.verts[0] in e2.verts`）；如果是这样，那么那就是我们的共享顶点。否则，`e1` 的其他（第二个）顶点必须是共享顶点。

如图 6-10 所示，`e1` 和 `e2` 之间的角度 `theta` 可以从指向 `e1` 和 `e2` 远端点的 `vector1` 和 `vector2` 的点积中得出。由于我们已经知道 `vert_shared` 是 `e1` 的端点之一，我们可以使用 `BMEdge` 内置方法 `other_vert` 来找到 `e1` 的其他顶点 `e1_end_v`（`e1.other_vert(vert_shared)`），同样 `e2` 的其他顶点 `e2_end_v`。

然后，我们通过从共享顶点的坐标中减去 `e1` 的其他（远端）点的坐标来找到 `vector1`。我们可以以类似的方式找到 `vector2`。有了 `vector1` 和 `vector2`，我们将计算 `vector1` 和 `vector2` 之间角度的计算委托给函数 `get_angle_between_vectors`，如我们将在列表 6-19 中看到的。

![img/636976_1_En_6_Fig10_HTML.jpg](img/636976_1_En_6_Fig10_HTML.jpg)

说明从共享顶点 "vert_shared" 出发的两个向量，vector1 和 vector2 的图。vector1 指向 "e1.other_vert(vert_shared)"，vector2 指向 "e2.other_vert(vert_shared)"。向量之间的角度标记为 "theta"。向量是具有相交线和标记点的几何结构的一部分。

图 6-10

从共享一个顶点的两条边推导出它们之间的角度

### 寻找两个向量之间的角度

列表 6-19 中的 `get_angle_between_vectors` 函数计算两个给定 `Vector` 实例 `vector1` 和 `vector2` 之间的角度（以度为单位）。

```python
def get_angle_between_vectors(vector1, vector2):
    theta = math.acos(
        vector1.dot(vector2)/(vector1.length*vector2.length))
    return math.degrees(theta)
```

列表 6-19

计算两个 `Vector` 实例之间的角度（以度为单位）（见 `/Ch6/text_editor/mesh_connectivity.py`）

我们从 `vector1` 和 `vector2` 的点积中推导出 `vector1` 和 `vector2` 之间的角度。让我们一步一步地看看这个步骤。我们通过以下方式计算 `vector1` 和 `vector2` 的点积：

*dot(vector1, vector2) = |vector1|*|vector2|*cos(theta)*

这读作“向量 *vector1* 和 *vector2* 之间的点积等于两个向量长度的乘积乘以它们之间角度 *theta* 的余弦。”因此，在操纵这个方程后，两个向量之间的角度 *theta* 变为

*   *theta = arccos( dot(vector1, vector2) / (|vector1|*|vector2|) )* 

将这个公式转换为 Python，我们通过 `vector1.dot(vector2)` 计算点积；将其除以它们的长度乘积，`vector1.length * vector2.length`；然后调用 `math.acos` 来计算余弦弧度以获得 `vector1` 和 `vector2` 之间的角度 `theta`。在返回 `theta` 之前，我们使用 `math.degrees` 将其从弧度转换为度（转换为度是可选的，但我个人认为 90 度比 1.57 弧度更容易理解！）。

### 使用锐角（或钝角）过滤人脸

有了计算任何一对共享顶点的边之间的角度的能力，我们现在可以组合一个函数来过滤小于给定阈值的面角，例如列表 6-20 中所示的 `select_face_corners_less_than_angle`。

```python
def select_face_corners_less_than_angle(context,
                                        angle_in_degrees):
    obj = context.view_layer.objects.active
    if obj is not None and obj.type=='MESH':
        bpy.ops.object.mode_set(mode='EDIT')
        bpy.ops.mesh.select_all(action='DESELECT')
        context.tool_settings.mesh_select_mode = \
            [False, True, False]
        bm = bmesh.from_edit_mesh(obj.data)
        for v in bm.verts:
            num_edges = len(v.link_edges)
            for i in range(num_edges):
                e1 = v.link_edges[i]
                e2 = v.link_edges[0] if i == num_edges-1 \
                    else v.link_edges[i+1]
                if get_angle_between_edges(e1, e2) \
                        <= angle_in_degrees:
                    e1.select = True
                    e2.select = True
        bmesh.update_edit_mesh(obj.data)
        context.view_layer.update()
```

列表 6-20

选择角度小于或等于给定阈值的面角（见 `/Ch6/text_editor/mesh_connectivity.py`）

为了使事情简单，我们再次将操作的对象（`obj`）设置为传入的上下文中的活动对象。如果 `obj` 是一个有效的网格对象，我们将继续将其切换到编辑模式，取消选择所有对象，选择边选择，然后创建一个 `BMesh` 实例 `bm` 以访问 `obj.data`。

接下来，我们进入一个 `for` 循环来遍历 `obj` 的顶点（`bm.verts`）。对于每个顶点，我们想要使用 `get_angle_between_edges`（列表 6-18）计算其连接的每对相邻边的角度。对于索引为 i 的每个连接边，其相邻边位于索引 i+1，除了最后一个边（索引 `num_edges–1`），其相邻边是边 `0`。例如，如果一个顶点有三个连接的边（索引为 0、1 和 2），那么你会计算边#0 和#1、#1 和#2、以及边#2 和#0 之间的角度。如果一对边的角度小于或等于传入的阈值，那么我们选择该对中的两个边。

请注意，你可以将 `<=` 替换为 `>` 以使其选择大于阈值的角，因此选择的是钝角而不是窄角。你可以通过运行列表 6-20 来选择图 6-11 中内置猴子原语上小于或等于 60 度的面角，如图所示。

![img/636976_1_En_6_Fig11_HTML.jpg](img/636976_1_En_6_Fig11_HTML.jpg)

在一个 3D 建模软件界面中，以线框视图显示了一个低多边形猴子头的 3D 模型。该模型具有突出显示的边和顶点的几何形状，展示了模型的结构和设计。背景是一个典型的 3D 编辑环境中的深色网格。

图 6-11

使用列表 6-20 中的 `select_face_corners_less_than_angle` 在 Suzanne 上选择小于或等于 60 度的面角

## 完成扩展实现

在本节中，我们将通过创建一个 UI 面板并将所有输入小部件和操作符组装到其中来总结 Sculpt Retopo Toolkit 的实现。我们还将介绍创建 Blender 创建扩展所需的元素。

### 创建 UI 面板并向其中添加输入小部件和操作符

我们将创建一个名为 `SCULPTRETOPO_PT_ToolShelfPanel` 的 UI 面板类（列表 6-21）。为了将面板放置在属性栏（N 键）➤工具选项卡中，我们将设置 `bl_space_type` 为 `'VIEW_3D'`，`bl_region_type` 为 `'UI'`，`bl_category` 为 `'Tool'`。Blender 要求面板类的名称包含对应其位置的简称。例如，由于我们将面板放置在**属性栏**（N 键）➤**工具**选项卡中，面板类需要在其名称中包含 `"_PT_"`；因此，我们命名我们的类 `SCULPTRETOPO_PT_ToolShelfPanel`。

```python
class SCULPTRETOPO_PT_ToolShelfPanel(bpy.types.Panel):
    bl_idname = "SCULPT_RETOPO_PT_ToolShelfPanel"
```


`bl_label = "SCULPT RETOPO Toolkit"`

`bl_space_type = 'VIEW_3D'`

`bl_region_type = 'UI'`

`bl_category = 'Tool'`

'''A collection of grease pencil driven sculpt and retopo tools'''

`def draw(self, context):`

`layout = self.layout`

`col0 = layout.column()`

`col0.operator("button.reset_gp")`

`col0.operator("button.draw_with_gp")`

`col0.prop(context.scene, "select_mesh_dropdown")`

`box0 = col0.box()`

`box0.label(text="Sculpt Tools", icon='SCULPTMODE_HLT')`

`box0_row0 = box0.row(align=True)`

`box0_row0.prop(context.scene, "cut_thru_checkbox")`

`box0.operator("button.carve")`

`box0_row1 = box0.row(align=True)`

`box0_row1.prop(context.scene, "inoutset_amount")`

`box0.operator("button.inset", text="In/Outset")`

`box1 = col0.box()`

`box1.label(text="Retopo Tools", icon='MESH_GRID')`

`box1_row0 = box1.row(align=True)`

`box1_row0.prop(context.scene, "num_grid_lines")`

`box1.operator("button.draw_grid")`

Listing 6-21

实现绘制网格操作符（见`/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`）

```
col0 = layout.column()

box0 = col0.box()

box0_row0 = box0.row(align=True)
```

要添加操作符或场景变量`bpy.types.Scene.<variable>`作为 UI 小部件，你将在面板的`layout`下创建一个列、行或框，如下列来自列表 6-21 的代码：

```
col0 = layout.column()

box0 = col0.box()

box0_row0 = box0.row(align=True)
```

回想一下，框、列和行是`layout`下的嵌套 UI 元素，它们以不同的方式堆叠其中的项。你可以以相同的方式将操作符或场景变量添加到这些 UI 元素中的任何一个。

要将操作符作为按钮添加，你将使用带有要添加的操作符的`bl_idname`的列、行或框的`operator`方法。例如，要将 Carve 操作符（列表 6-13 中的`BUTTON_OT_carve`）添加到`box0`，你将使用其`bl_idname`，即`"button.carve"`，如下所示：

```
box0.operator("button.carve")
```

将显示在按钮上的文本是操作符的`bl_label`，对于 Carve 操作符（列表 6-13 中的`BUTTON_OT_carve`）是`"Carve"`。你可以在图 6-3*.*中看到扩展的完成 UI 面板。

要将场景变量添加到列、行、框等，你将使用该 UI 元素的`prop`方法调用变量的名称，如下所示：

```
.prop(context.scene, "")
```

例如，在列表 6-21 中，场景变量`bpy.types.Scene.select_mesh_dropdown`通过以下代码行添加到列`col0`，该行创建了一个“编辑网格”下拉列表：

```
col0.prop(context.scene, "select_mesh_dropdown")
```

#### 添加 `del_scene_vars()`、`register()` 和 `unregister()`

回顾第 2 章，为了完成扩展的实现，你需要创建一个 `del_scene_vars()` 函数来撤销在 `init_scene_vars()` 中定义的所有场景变量，一个 `register()` 函数来注册扩展中所有属于扩展的运算符类（Blender 在扩展安装期间会调用这些类），以及一个 `unregister()` 函数来撤销 `register()` 所做的所有操作（Blender 在扩展卸载期间会调用此函数）。Sculpt Retopo Toolkit 的这些函数实现如列表 6-22 所示。

最后，请记住，Blender 需要一个名为 “blender_manifest.toml” 的文件（其中包含扩展的元数据），并将其放置在以扩展包命名的文件夹中与 `__init__.py` 文件一起。参见第 2 章以刷新如何创建 “blender_manifest.toml” 文件。

```
def del_scene_vars():

    del bpy.types.Scene.select_mesh_dropdown

    del bpy.types.Scene.cut_thru_checkbox

    del bpy.types.Scene.inoutset_amount

    del bpy.types.Scene.num_grid_lines

classes = [BUTTON_OT_reset_gp, BUTTON_OT_draw_with_GP, 

           BUTTON_OT_carve, BUTTON_OT_inset, 

           SCULPTRETOPO_PT_ToolShelfPanel, BUTTON_OT_draw_grid]

def register():

    for c in classes:

        bpy.utils.register_class(c)

    init_scene_vars()

def unregister():

    for c in classes:

        bpy.utils.unregister_class(c)

    del_scene_vars()
```

Listing 6-22

添加 `del_scene_vars()`、`register()` 和 `unregister()` 以完成扩展（见 `/Ch6/extension/sculpt_retopo_toolkit_4.2(4.3)/__init__.py`）


## 摘要

在了解了第 3、4 和 5 章中关于编辑和生成网格的所有内容后，我们在这章将重点转向制作辅助工具，以满足我们的日常工作流程。你熟悉了在 Python 中设置参考照片的基本知识，使用参考图像、背景图像和图像空对象。然后，你学习了如何制作一个 `Carve` 运算符，允许用户在雕刻网格上使用铅笔绘制任意形状以进行切割。你还实现了一个 `In/Outset` 运算符，允许用户在网格上绘制形状，以使用 GP 凹陷或突出。

在第 2 个半章中，你转向开发拓扑工具，从“绘制网格”运算符开始，该运算符允许你通过连续绘制平行 GP 笔触来快速填充一个符合高多边形对象表面的网格。你还学习了如何编写 Python 函数来分析 `bmesh` 连接数据，然后使用这些数据检测极点和过滤具有锐角（或钝角）的面。

到本章结束时，你已经将本章中开发的三个运算符（`Carve`、`In/Outset` 和 `Draw Grid`）组合成一个雕刻和拓扑工具包扩展，包括视口属性架上的 UI 面板。

# 7. UV 映射

UV 映射（或“展开 UV 坐标”或简单地“展开”）是将 2D 图像纹理投影到 3D 模型表面的过程。UV 映射设置了网格上的哪些面与你在 2D 纹理上绘制的位置之间的关系，并告诉渲染器如何通过将法线贴图、环境遮挡贴图等内容应用于模型上的适当位置来着色模型。因此，展开是建模流程中的基本步骤，因为它为纹理化和着色准备网格。随着你对建模越来越熟悉，你可能会发现 UV 映射既是艺术又是科学。尽管通常没有关于如何缝合和展开模型的具体规则，但有一些一般性指南可以帮助你针对不同类别的模型获得干净的结果。

在本章中，我将向你展示如何编写 Python 函数来加速和简化你的 UV 映射工作流程。我将首先讨论展开的一个重要准备工作：接缝放置——它们是如何工作的，接缝如何影响 UV 的质量，以及为几种常用网格类型进行接缝的最佳实践。接下来，我将介绍在 Blender 中手动展开模型的过程，然后是使用 Python 自动化相同步骤。我会向你展示如何分割 Blender 屏幕区域以打开 UV/图像编辑器，如何配置常用的 UV 设置，以及如何在脚本中标记接缝和展开模型。你还将学习如何使用脚本函数在 3D 视图中创建并应用基本的 UV 网格纹理，以可视化展开 UV 的质量。我将通过展示如何编写脚本来自动化将图像数据块保存到磁盘和将 UV 布局导出到文件的任务来结束本章，以便用作在外部图像编辑软件中绘制纹理的模板。

## 运行本章的示例

本书的源代码可在 GitHub 上通过书的商品页面获取，位于 [`www.apress.com/979-8-8688-1126-5`](http://www.apress.com/979-8-8688-1126-5)。

### 设置/运行脚本

导航到下载源中的 `/Ch7` 文件夹。在跟随本章内容时，打开内置文本编辑器中指示的 `*.py` 文件。在每个脚本的底部，已经设置了一个用于调用代码列表的示例参数块。

#### 处理脚本之间的导入

本章的脚本从彼此导入函数。下载源中已为你设置了导入。

#### （可选）将您自己的脚本作为 Python 模块在 Blender 中可用

在 Text Editor 中运行时处理导入的另一种方法是。你不需要在每段脚本顶部包含列表 4-2 以使 Blender 扫描当前目录，你可以将你想要导入的脚本复制到 Blender 安装下的 `/scripts/modules/` 目录中，在

```
/Blender / 
/scripts/modules/
```

注意

回想一下，在第 4 章中，你学习了当在 Text Editor 中运行时，Blender 内置的 Python 并不会自动查找你的活动 `*.py` 文件所在的目录进行导入。你必须推导出目录的路径并将其添加到 Blender 的 Python 将要扫描的路径列表中，如列表 4-2 所示。

例如，对于安装在 Windows 默认目录的 Blender 4.2，如果你将下载源中的 `/Ch7` 文件夹复制到 `/scripts/modules`，你将得到以下类似的文件夹层次结构：

```
C:/Program Files/Blender Foundation/Blender 4.2/ 
4.2/scripts/modules/Ch7
```

然后，在 Text Editor 中工作时，`/Ch7` 中的所有脚本都将作为 Python 模块可用。例如，你可以使用以下代码行从 `/Ch7/apply_modifiers.py` 中导入函数 `apply_all_modifiers`：

```python
from Ch7.apply_modifiers import apply_all_modifiers
```

然后，你可以像该函数在相同脚本中定义一样调用 `apply_all_modifiers`。

由于此设置导入的方法依赖于修改你的 Blender 安装，因此它不适用于与他人共享脚本的目的；然而，它是一种方便的方法来设置你的 Blender Python 实验的导入。

## 在展开之前：标记接缝

虽然 Blender 在展开网格之前并不严格要求你标记接缝，但通常这是一个好主意，因为它几乎总是通过最小化纹理在模型表面的扭曲和拉伸来产生更好的纹理外观。

### 如何缝制？

我喜欢用两个比喻来思考在 3D 模型上标记缝的过程。第一个比喻是将一件衣服沿着缝线拆开，就像逆向工程一件成品服装回到其纸样。图 7-1 展示了两种常见的 T 恤纸样方法。

![img/636976_1_En_7_Fig1_HTML.jpg](img/636976_1_En_7_Fig1_HTML.jpg)

说明两种折叠 T 恤的方法的图示。顶部图像显示了一个基本的 T 恤。下面，两个单独的图示展示了不同的折叠技术。左边的图示显示了一种带有箭头的折叠方法，指示将袖子向内折叠，然后将衬衫垂直对折。右边的图示显示了一种带有箭头的折叠方法，指示将两侧向内折叠，然后将底部向上折叠。两种方法的目标都是创建一个紧凑的长方形形状。

图 7-1

从两种不同纸样缝制的同一件 T 恤

#### 缝对 UV 质量的影响

如果你想象试穿这些 T 恤，你可以看到由于缝的位置不同，它们在你身上的拉伸可能会有所不同。尽管衬衫的整体形状相同，但某些缝的位置会比其他位置更有意义。例如，你通常会希望将缝放在不太引人注目的地方，因为穿过衬衫前部的缝会吸引注意力，看起来不美观。如果你从在模型上标记缝的角度来考虑，这相当于在头网沿发际线或头部后面放置缝，那里不太明显。

尽管缝引入了可能不希望出现的间断，但它们也倾向于缓解压力。由一块无缝织物制成的服装部分需要更多地拉伸才能适应身体的轮廓，从而扭曲织物上打印的图形。同样，必须拉伸覆盖 3D 网格上更大或弯曲表面积的 2D 纹理的部分将产生更多的扭曲。

我喜欢的第二个比喻是将纸箱压回到其切割模板。想象你是一位工业设计师，试图想出最佳切割印刷卡纸的方法，使其折叠成盒子用于产品包装（我们在这里忽略一些现实主义，假装我们不需要额外的“唇”来粘合盒子的相邻侧面）。除了结构完整性之外，你可以以多种方式切割卡纸，使其折叠成相同的盒子。例如，图 7-2 中的四种切割图案最终折叠成相同的盒子形状，但每种图案都会产生略有不同的外观，因为不同的印刷卡纸部分被映射到盒子的不同面上。

![img/636976_1_En_7_Fig2_HTML.jpg](img/636976_1_En_7_Fig2_HTML.jpg)

顶部显示了一个 3D 立方体，其边缘用橙色突出显示。下面，显示了四个不同的立方体 2D 网格图，每个网格图都有编号的正方形代表立方体的面。箭头将 3D 立方体连接到每个网格图，说明立方体可以展开成这些平面图案。立方体和网格图上的数字从 0 到 11，表示面的位置。

图 7-2

四种折叠成相同盒子形状的切割图案

## 手动在 Blender 中进行 UV 映射

在深入研究脚本之前，让我们思考一下你通常会如何手动处理模型的 UV 展开。这将给你一个很好的想法，了解如何将步骤转换为脚本函数并自动化过程。

要在 Blender 中展开网格对象，你首先需要检查对象的修改器堆栈，看看是否有任何修改器可能会影响其几何形状，因此需要在展开之前应用。然后，选择对象并将其切换到编辑模式，在网格上重复选择边缘并按 `Ctrl-E` ➤ 标记缝的过程来标记缝。通常，在标记缝的过程中会选择连续的边缘流，可能需要使用边缘环（`Alt-click`）或最短路径（选择一个边缘，按住 `Ctrl`，然后选择边缘预定路径的另一端）的帮助。

一旦标记了缝，你就可以通过按 `A` 键切换选择整个网格来切换选择（Blender 只会展开已选择的网格部分），然后按 `U` 键 ➤ 展开展开的 UV 将出现在 UV 编辑器中（例如，在 UV 编辑工作区下）。然后，你可以手动调整 UV 以最小化拉伸，重新排列和打包 UV 岛以优化 texel 密度，等等。

## 使用 Python 自动化 UV 映射过程

这里是对 Blender 中 UV 映射过程主要阶段的快速回顾：

1. 在对象模式下，通过应用可能影响其几何形状并因此影响其 UV 的修改器来准备模型。

2. 在编辑模式下，标记缝并选择要展开的网格部分。

3. 展开模型。

4. 打开 UV 编辑器以检查和编辑 UV。

5. 创建一个材质节点，并使用图像纹理（如果适用）设置它并将其应用到模型上。

6. 如果适用，将 UV 布局导出为文件，以便在外部图像编辑程序中绘制。

在本节的剩余部分，我将向您展示如何使用 Blender Python API 自动化这些阶段，这样您就可以开始思考如何组合自己的扩展来自动化 UV 工作流程的部分。

### 在 Python 中应用修饰符

如果你使用了像镜像或固化这样的修饰符，它们会影响模型的几何形状，那么在展开之前应用它们可能是有意义的。例如，如果你在没有先应用的情况下使用镜像修饰符展开一个模型，Blender 将会自动镜像 UV，并防止你独立调整 UV 的各个部分而不影响彼此——如果你想要在映射的纹理中引入不对称性以增加真实感，这可能不是你想要的。

你可以编写一个像 `apply_all_modifiers` 这样的函数，如列表 7-1 所示，以应用对象修饰符堆栈上的所有修饰符。在文本编辑器中打开下载源中的文件 `/Ch7/apply_modifiers.py` 以便跟随。

```python
def apply_all_modifiers(context, obj_to_apply_modifier):

    for obj in context.view_layer.objects:

        obj.select_set(False)

    context.view_layer.objects.active = obj_to_apply_modifier

    obj_to_apply_modifier.select_set(True)

    context_override, override_succesful = ↩︎

        get_context_override(context, 'VIEW_3D', 'WINDOW')

    if override_succesful:

        with bpy.context.temp_override(**context_override):

            bpy.ops.object.mode_set(mode='OBJECT')

    context_override, override_succesful = ↩︎

        get_context_override(context, 'VIEW_3D', 'WINDOW')

    if override_succesful:

        with bpy.context.temp_override(**context_override):

            for m in obj_to_apply_modifier.modifiers:

                bpy.ops.object.modifier_apply( ↩︎

                    modifier=m.name)
```

列表 7-1

在给定对象的修饰符堆栈上应用所有修饰符

`apply_all_modifiers` 首先将给定 `context` 中的当前活动对象切换到对象模式，然后将 `obj_to_apply_modifier` 设置为新的活动对象，以便后续调用 `bpy.ops` 操作符与之交互。

由于修饰符只能在对象模式下应用，我们使用上下文覆盖（就像从视口一样）将 `obj_to_apply_modifier` 切换到对象模式；如果成功，我们遍历其修饰符，通过调用 `bpy.ops.object.modifier_apply` 逐个应用它们，再次使用上下文覆盖（就像从视口一样）。请注意，这里我们使用了一个更新的 `get_context_override` 版本（可以在 `/Ch7/view_fit.py` 中找到），它返回一个 `bool` 标志以指示上下文覆盖是否成功创建。我们将在本章后面更详细地查看此函数。

请注意，`<modifier>.name` 是修饰符的名称——这是可以通过修饰符框顶部的文本字段自定义的字符串。例如，图 7-3 中显示的修饰符名称是“subsurf_1”，这是一个类型为 `'SUBSURF'` 的修饰符。

![](img/636976_1_En_7_Fig3_HTML.jpg)

该图像显示了一个专注于细分表面修饰符设置的 Blender 界面。修饰符名称为 "subsurf_1"，并使用 Catmull-Clark 方法。视口和渲染级别分别设置为 1 和 2，"Optimal Display" 已选中。高级设置包括启用 "Use Limit Surface" 和 "Use Creases"，质量设置为 3。UV 平滑选项设置为 "Keep Boundaries"，边界平滑设置为 "All"。工具图标在左侧面板上突出显示。

Figure 7-3

你可以通过以下步骤编辑修饰符的名称：(1) 属性编辑器 ➤ 修饰符选项卡，然后点击修饰符框顶部的 (2) 文本字段。

提示

你可以从属性编辑器 ➤ 修饰符选项卡 ➤ 添加修饰符菜单中悬停在修饰符条目上时出现的工具提示中找到表示修饰符类型的字符串（你必须检查编辑 ➤ 首选项… ➤ 界面 ➤ 显示 ➤ 工具提示下的两个复选框以启用此功能）。

你不必一次性应用对象的整个修饰符堆栈，你可以修改 `apply_all_modifiers`（如列表 7-1 所示），以选择性地仅应用与给定类型和名称匹配的修饰符，如列表 7-2 中所示的 `apply_given_modifier` 函数。

```python
def apply_given_modifier(context, obj_to_apply_modifier,
                         modifier_type, modifier_name):
    for obj in context.view_layer.objects:
        obj.select_set(False)
    context.view_layer.objects.active = obj_to_apply_modifier
    obj_to_apply_modifier.select_set(True)
    context_override, override_succesful = \
        get_context_override(context, 'VIEW_3D', 'WINDOW')
    if override_succesful:
        with bpy.context.temp_override(**context_override):
            bpy.ops.object.mode_set(mode='OBJECT')
    context_override, override_succesful = \
        get_context_override(context, 'VIEW_3D', 'WINDOW')
    if override_succesful:
        with bpy.context.temp_override(**context_override):
            for m in obj_to_apply_modifier.modifiers:
                if m.type==modifier_type and \
                   m.name==modifier_name:
                    bpy.ops.object.modifier_apply(
                        modifier=m.name)
                    return
```

Listing 7-2

在对象上应用给定名称和类型的修饰符

`apply_given_modifier` 几乎与 `apply_all_modifiers` 相同，只是在遍历 `obj_to_apply_modifier` 的修饰符堆栈期间，`apply_given_modifier` 检查两件事：如果修饰符 `m` 的类型 (`m.type`) 和名称 (`m.name`) 与给定的类型和名称匹配；如果是这样，它将被应用，并且函数返回，因为它的任务已经完成。

请注意，某些修饰符在应用顺序不同时可能会有不同的效果。因此，在设计扩展时，始终检查对象修饰符的预期应用顺序是一个好主意。

### 从脚本函数标记接缝

接缝放置既是一门艺术，也是一门科学：通常没有明确的规则，接缝放置的位置往往高度依赖于主题的性质。例如，对于投影到服装网格上的纹理，引入明显的间断性的可见接缝可能是可接受的（甚至更可取），以匹配真实服装上看到的缝合线。另一方面，你希望在人体网格或其他有机形式（动物没有接缝！）上尽可能隐藏接缝。换句话说，对一类模型有意义的事情，可能与你对另一类模型想要做的事情相反。因此，很难，如果不是不可能的话，提出一个可以自动化所有类型模型接缝过程的扩展。好消息是，如果你知道你（或你的插件）预期要处理的模型的类别，你可以遵循一些一般性的经验法则。

对于刚体或非活动物体，一个好的经验法则是将它们视为最接近的原始形状。例如，对于大致呈矩形的建筑模型，你会像展开盒子一样放置接缝。对于服装模型，你可以将接缝放置在类似真实服装接缝的位置。

由于曲率增加，有机形式通常需要更战略性的接缝切割来缓解压力，防止拉伸，同时在不引人注目的地方隐藏接缝。例如，为了展开人头，一种流行的策略是在发际线上放置一条接缝，第二条接缝从发际线的中点开始，沿着头顶向下，穿过头部的中心背部。这种放置通常可以减少拉伸，同时将接缝隐藏在头发下。你可以在图 7-4 中看到这个例子（我用一些润滑笔的线条勾勒出接缝，使其更容易看到）。

![](img/636976_1_En_7_Fig4_HTML.jpg)

该图像显示了一个人头 3D 建模的过程。在左侧，一个蓝色的 UV 图在棋盘背景上显示，表示平铺纹理布局。中间和右侧部分展示了带有橙色线框的 3D 人头模型，显示了不同的角度：侧面和正面。线框说明了 3D 建模中使用的网格结构。

图 7-4

在人头网格上的良好接缝放置可以最小化拉伸

注意图 7-4 左侧展开的 UVs 在 UV 拉伸颜色视图中是蓝色的，这表明几乎没有拉伸。要启用拉伸颜色视图，请在 UV 编辑器中展开叠加菜单，并勾选 UV 拉伸框，如图 7-5 所示。你将看到展开 UV 的面以从蓝色（几乎没有扭曲或拉伸）到绿色、黄色、橙色和红色（最大拉伸）的颜色显示。我将在本章后面向你展示如何从 Python 启用此功能。

![](img/636976_1_En_7_Fig5_HTML.jpg)

该图像显示了一个 3D 建模应用程序中 UV 编辑的软件界面。在顶部，选择了“UV 编辑”选项卡。右侧的下拉菜单显示了包括网格设置和 UV 拉伸（不透明度为 0.900）在内的引导选项。界面包括几何和轮廓设置选项，其中“面”被勾选。编辑区域中可见蓝色方块。

图 7-5

启用 UV 拉伸颜色视图。 (1) 在 UV 编辑器窗口（如如图所示的 UV 编辑工作区下），(2) 点击右上角的叠加图标以展开叠加菜单，(3) 勾选 UV 拉伸复选框

#### 示例：在立方体上标记接缝

列表 7-3 中的 `generate_and_seam_cube` 函数演示了如何使用 `bmesh` 模块和 `bpy` 操作员生成一个立方体网格，然后标记其接缝。从下载的源代码中在文本编辑器中打开 `/Ch7/unwrap_model.py` 脚本，以进行操作。

```python
def generate_and_seam_cube(context, obj_name="cube_obj", side_length=1, center=(0, 0, 0)):
    if bpy.data.meshes.find("cube_mesh") >= 0:
        bpy.data.meshes.remove(bpy.data.meshes["cube_mesh"])
    cube_mesh = bpy.data.meshes.new(name="cube_mesh")
    if bpy.data.objects.find(obj_name) < 0:
        cube_obj = bpy.data.objects.new(name=obj_name, object_data=cube_mesh)
        context.collection.objects.link(cube_obj)
    else:
        cube_obj = bpy.data.objects[obj_name]
    cube_obj.data = cube_mesh
```

if `context.collection.objects.find(cube_obj)` < 0:
    `context.collection.objects.link(cube_obj)`

for `o` in `context.view_layer.objects`:
    `o.select_set(False)`

`context.view_layer.objects.active` = `cube_obj`
`cube_obj.select_set(True)`

`viewport_context_override`, `override_successful` = `get_context_override(context, 'VIEW_3D', 'WINDOW')`
if `override_successful`:
    with `bpy.context.temp_override(**viewport_context_override)`:
        `bpy.ops.object.mode_set(mode='EDIT')`
else:
    return

`bm` = `bmesh.from_edit_mesh(cube_mesh)`
`half_side_len` = `side_length` / 2
`bottom_z` = `center[2]` - `half_side_len`
`top_z` = `center[2]` + `half_side_len`

`verts` = []
`verts.append(bm.verts.new((center[0]+half_side_len, center[1]-half_side_len, bottom_z)))`
`verts.append(bm.verts.new((center[0]+half_side_len, center[1]+half_side_len, bottom_z)))`
`verts.append(bm.verts.new((center[0]-half_side_len, center[1]+half_side_len, bottom_z)))`
`verts.append(bm.verts.new((center[0]-half_side_len, center[1]-half_side_len, bottom_z)))`
`bottom_face` = `verts[0:4]`

`verts.append(bm.verts.new((center[0]+half_side_len, center[1]-half_side_len, top_z)))`
`verts.append(bm.verts.new((center[0]+half_side_len, center[1]+half_side_len, top_z)))`
`verts.append(bm.verts.new((center[0]-half_side_len, center[1]+half_side_len, top_z)))`
`verts.append(bm.verts.new((center[0]-half_side_len, center[1]-half_side_len, top_z)))`
`top_face` = `verts[4:]`

`bm.faces.new(verts[0:4])`
`bm.faces.new(verts[4:])`

for `i` in `range(3)`:
    `bm.faces.new([verts[i], verts[i+1], verts[i+1+4], verts[i+4]])`
`bm.faces.new([verts[3], verts[0], verts[4], verts[7]])`

`bm.edges.ensure_lookup_table()`
`edge_indices_to_select` = [1, 3, 5, 6, 7, 9, 10]
for `idx` in `edge_indices_to_select`:
    `bm.edges[idx].select` = True

`bpy.ops.mesh.mark_seam(clear=False)`

`viewport_context_override`, `override_successful` = `get_context_override(context, 'VIEW_3D', 'WINDOW')`
if `override_successful`:
    with `bpy.context.temp_override(**viewport_context_override)`:
        `bpy.ops.mesh.select_all(action='SELECT')`
        `bpy.ops.mesh.normals_make_consistent(inside=False)`
        `bpy.ops.mesh.select_all(action='DESELECT')`

### Listing 7-3

通过 `bmesh` 生成立方体网格，标记其接缝，并展开其 UVs

```
我们首先创建一个网格数据块`cube_mesh`，我们将很快向其中添加几何形状。`cube_mesh`作为网格对象`cube_obj`的数据块，其名称由用户指定（`obj_name`）。我们取消选择场景中的所有对象，将`cube_obj`设置为新的活动对象并选择它，然后使用上下文覆盖（就像从视口一样）将其切换到编辑模式，这样我们就可以创建一个`bmesh`实例`bm`来向其中添加几何形状。

接下来，我们计算立方体中心与任意一个面（稍后创建）之间的距离，这个距离等于传入的`side_length`的一半。然后，从上往下看时，以逆时针顺序创建底面的四个角点，接着以相同的顺序创建顶面的四个角点。此时，立方体的所有八个角点都已创建，我们继续填充面：首先填充底面，然后填充顶面，最后从上往下看以逆时针方向填充四个垂直面。接下来调用`bm.edges.ensure_lookup_table()`，这验证了立方体边界的内部查找索引，因为边是在填充立方体面时自动构建的。（如果你省略了这个调用，Blender 可能会抱怨边索引已过时。）到此，立方体网格的构建就完成了。在立方体上选择适当的边后，我们调用操作符`bpy.ops.mesh.mark_seam(clear=False)`来标记接缝（这相当于手动操作时 Ctrl-E ➤ 标记接缝）。

最后的代码块调用`bpy.ops.mesh.normals_make_consistent(inside=False)`以确保生成的网格上的法线是一致的且朝外。

你可能想知道我是如何想出要标记为接缝的边索引列表的——网格元素的内部索引（顶点、边、面）按创建顺序依次增加——例如，底面的角点是顶点#0、1、2、3 逆时针，顶面的角点是顶点#4、5、6、7。面和边的索引可以以类似的方式推导出来。
```

#### 生成和缝合箱形物体

你可以轻松地将`generate_and_seam_cube`（列表 7-3）修改为生成和缝合各种箱形物体（长方体），如矩形棱柱、梯形棱柱、平行四边形棱柱等。所有这些形状都有一个共同点——沿着长度方向有一个固定的箱形横截面。因此，它们都可以以类似于`generate_and_seam_cube`的方式生成，首先创建顶部和底部面，然后填充垂直面以连接两个面。箱形的变化可以被视为一个立方体，其顶部/底部面的两个角偏移或靠近。接缝可以以与立方体相同的模式放置在任何箱形变化上。

另一种方法是先创建一个面（顶部或底部），然后沿着形状的长度拉伸它。还有一种方法是先生成一个立方体，然后缩放立方体以创建变化。例如，沿着一个面法线方向拉伸立方体以创建矩形棱柱，或者选择立方体上的一个面并向上或向下缩放以制作梯形。选择立方体的一个面并水平拖动，你就可以得到一个平行四边形（参见第 3 章以复习如何在 Python 中拉伸和缩放对象）。

箱形物体本身可能并不那么令人兴奋。然而，好消息是它们可以用作创建许多有用模型的基座，例如板条箱、容器、建筑、家具物品等。所以，花些时间实验，看看你能想出什么！

### 使用 Python 打开 UV 或图像编辑器

在标记了模型的接缝后，你就可以展开它了。在这样做之前，你需要打开一个 UV 编辑器，以便展开的 UV 有地方去。通常，在处理 UV 时，最好同时打开 3D 视图和一个 UV 编辑器，这样你就可以在调整 UV 时看到模型上的效果，在你调整网格上的接缝时，可以立即展开并看到它如何改变 UV。

UV 编辑工作空间为你提供了一个 3D 视图和一个 UV 编辑器的组合；然而，有时你可能想从不同的工作空间工作，但同时又想方便地分割屏幕区域以添加你选择的编辑器——例如，当你从脚本工作空间调试 UV 映射脚本时，但想访问 UV 编辑器。

列表 7-4 中的`split_screen_area`函数将根据传入的上下文在`split_dir`（`'VERTICAL'`或`'HORIZONTAL'`）方向上以`split_ratio`（0.5 表示分成两半）分割屏幕，并将新区域设置为`type_of_new_area`（例如，对于图像编辑器，使用`'IMAGE_EDITOR'`）。可选标志`check_existing`指定是否返回与所需类型匹配的现有区域（当`check_existing=False`时，总是分割新区域）。在文本编辑器中打开下载源中的`/Ch7/split_screen_area.py`以跟进。

```

def split_screen_area(context, split_dir, split_ratio, type_of_new_area, ui_type_of_new_area, check_existing=False):
    existing_areas = list(context.screen.areas)
    if check_existing:
        for area in existing_areas:
            if area.type == type_of_new_area and area.ui_type == ui_type_of_new_area:
                return area
    bpy.ops.screen.area_split(direction=split_dir, factor=split_ratio)
    for area in context.screen.areas:
        if area not in existing_areas:
            area.type = type_of_new_area
            area.ui_type = ui_type_of_new_area
            return area

**Listing 7-4**

在指定的方向和比例下将传入上下文下的屏幕分割为给定类型的编辑器

`split_screen_area`首先复制现有的区域（稍后用于识别创建的新区域）。如果`check_existing`为`True`，它将遍历现有的区域以查看是否有任何匹配所需类型。如果是这样，它的任务就完成了，并返回现有的区域。否则，它将继续通过调用内置操作符`bpy.ops.screen.area_split`以给定的分割方向和比例分割活动区域。由于`bpy.ops.screen.area_split`不返回新创建区域的引用，我们必须遍历所有区域并检查每个区域是否是分割前的区域之一（如果不是，它就是新区域！）新区域被设置为指定的类型，并返回新区域的副本。

使用列表 7-4，你可以将屏幕垂直分成两半以创建一个 UV 编辑器，如下所示：

```python
new_uv_editor_vertical = split_screen_area(bpy.context, 'VERTICAL', 0.5, 'IMAGE_EDITOR', 'UV')
```

你可以将屏幕水平分成两半以创建一个图像编辑器，如下所示：

```python
new_image_editor_horizontal = split_screen_area(bpy.context, 'HORIZONTAL', 0.5, 'IMAGE_EDITOR', 'IMAGE_EDITOR')
```

请注意，UV 编辑器和图像编辑器具有相同的区域类型（`'IMAGE_EDITOR'`），但不同的区域 UI 类型（UV 编辑器的 UI 类型为`'UV'`，而图像编辑器的 UI 类型为`'IMAGE_EDITOR'`）。

#### 最大化屏幕区域

列表 7-5 中的函数`maximize_screen_area`展示了如何查找给定类型的屏幕区域，并调用`bpy.ops.screen.screen_full_area()`来最大化它。在文本编辑器中打开下载源中的`/Ch7/maximize_screen_area.py`，以了解如何操作。

```python
def maximize_screen_area(context, type_of_area_to_maximize):
    for window in context.window_manager.windows:
        for area in window.screen.areas:
            if area.type == type_of_area_to_maximize:
                for region in area.regions:
                    if region.type == 'WINDOW':
                        override = {'window': window, 'screen': window.screen, 'area': area, 'region': region}
                        with bpy.context.temp_override(**override):
                            bpy.ops.screen.screen_full_area()
                            break
```

**列表 7-5**

在传入的上下文中最大化给定类型的屏幕区域

回想一下，在 Blender 中，屏幕从外到内组织成嵌套的 UI 元素层次结构——窗口、屏幕、区域——`maximize_screen_area`遍历这个层次结构，直到找到与给定类型匹配的区域（例如，对于视口，为`'VIEW_3D'`）。Blender 中的每个区域进一步分为至少两个区域：一个是类型为`'HEADER'`的，它是菜单栏；另一个是类型为`'WINDOW'`的，它是执行编辑的主要编辑区域。例如，3D 视口（类型为`'VIEW_3D'`的区域）包含顶部的菜单栏（类型为`'HEADER'`的区域）以及实际编辑模型的 3D 视图区域（类型为`'WINDOW'`的区域）。

一旦`maximize_screen_area`定位到目标区域的`'WINDOW'`区域，它就组合一个包含 UI 层次结构的上下文覆盖，并使用它来调用`bpy.ops.screen.screen_full_area()`以最大化该区域。

回想一下第 4 章，当 Blender 操作员被调用时，它们默认会提供一个隐式上下文（以 Python 字典的形式），它告诉操作员操作员在 Blender 中的调用位置（例如，3D 视口），当前活动对象是什么，等等，因此操作员知道要在哪个对象或屏幕区域上执行其操作。

在这种情况下，`bpy.ops.screen.screen_full_area()`将默认最大化其被调用的区域。例如，如果你的插件位于 UV 编辑器内部，并且它调用`bpy.ops.screen.screen_full_area()`，UV 编辑器将被最大化。然而，如果你想改变这种行为并强制操作员最大化不同的区域（例如，3D 视口），你可以构建一个包含 3D 视口的上下文覆盖，并使用它来调用`bpy.ops.screen.screen_full_area()`，这样它就可以推断出要最大化的替代屏幕区域。

### 配置 UV 映射的常用设置

在本节中，我将向您展示如何在 Python 中配置 UV 映射的一些常用设置，这对于开发各种插件很有用，例如，如果您在您的流程中始终使用某些“预设”来映射 UV，例如用于解包游戏资源的选项集，以及用于解包静态室内场景模型的另一个选项集。您可以创建一个插件，自动加载这些预设。另一个例子可能是当您想自动化 UV 映射工作流程的一部分并需要某些选项开启或关闭而不需要用户输入时。

#### 获取 UV 编辑器的引用

UV 编辑器中的许多设置都是通过当前打开的 UV 编辑器屏幕区域的`SpaceUVEditor`实例在 Python 中配置的。列表 7-6 中的`get_uv_editor`展示了您如何检索给定上下文屏幕下第一个打开的 UV 编辑器的引用。在文本编辑器中打开下载源中的脚本`/Ch7/uv_settings.py`，以了解如何操作。

```python
def get_uv_editor(context, image_name=''):
    for area in context.screen.areas:
        if area.type == 'IMAGE_EDITOR' and area.ui_type == 'UV':
            for space in area.spaces:
                if space.type == 'IMAGE_EDITOR':
                    if len(image_name) == 0:
                        return area, space, space.uv_editor
                    else:
                        if space.image and space.image.name == image_name:
                            return area, space, space.uv_editor
```

**列表 7-6**

检索给定上下文屏幕下第一个找到的 UV 编辑器的引用

回想一下，Blender 按照从外到内的嵌套层次结构（从外到内）组织其 UI 元素——屏幕、区域和空间。`get_uv_editor`在给定上下文下遍历这个嵌套层次结构，直到找到第一个类型为`'IMAGE_EDITOR'`且`area.ui_type=='UV'`的区域。找到的第一个区域通常是“最旧的”区域（最长时间打开的区域），因为每次在 Blender 中打开一个新区域时，它都会被添加到打开区域列表的末尾。尽管用户可以同时打开任意数量的 UV 编辑器，但为了简化问题，`get_uv_editor`仅在找到第一个区域时停止。

`get_uv_editor`继续在给定区域的类型为`'IMAGE_EDITOR'`（这是一个`bpy.types.SpaceImageEditor`对象实例）的`space`下搜索一个`space`。UV 编辑器（`bpy.types.SpaceUVEditor`实例）存储在这个`space`下，可以通过`space.uv_editor`访问。

`get_uv_editor`返回它找到的区域、空间和`SpaceUVEditor`实例，如果没有找到则返回一个包含三个`None`的三元组。您将在本章后面查看如何使用 Python 设置 UV 编辑器设置时看到这些返回值为什么有用。

##### 获取图像编辑器的引用

请注意，您可以通过将列表 7-6 中的搜索从 UV 编辑器更改为图像编辑器来修改它，通过搜索`area.ui_type=='IMAGE_EDITOR'`，如列表 7-7 所示。

注意

UV 编辑器和图像编辑器都具有`area.type=='IMAGE_EDITOR'`和`space.type=='IMAGE_EDITOR'`。两者之间的唯一区别是 UV 编辑器具有`area.ui_type=='UV'`，而图像编辑器具有`area.ui_type=='IMAGE_EDITOR'`。

```python
def get_image_editor(context, image_name = ''):

    for area in context.screen.areas:

        if area.type=='IMAGE_EDITOR' and area.ui_type=='IMAGE_EDITOR':

            for space in area.spaces:

                if space.type=='IMAGE_EDITOR':

                    if len(image_name) == 0:

                        return [area, space]

                    else:

                        if space.image and space.image.name==image_name:

                            return [area, space]

    return [None, None]
```

列表 7-7

检索给定上下文屏幕下第一个找到的图像编辑器的引用

#### 区分多个打开的 UV 编辑器

如果有多个 UV 编辑器打开，并且您需要定位特定的一个，您可以修改`get_uv_editor`（列表 7-6）以检查额外的约束，例如检查区域是否位于屏幕的某个部分内，如下面的代码片段所示：

```python
if area.type=='IMAGE_EDITOR' and area.ui_type=='UV':

    if 100 <= area.x <= 250 and 0 <= area.y <= 200:
```

（`area.x`，`area.y`）是`area`左下角的 2D 屏幕位置。回想一下，在 Blender 中，屏幕的原点位于左下角，x 坐标水平向右增加，y 坐标垂直向上增加。行

`if 100 <= area.x <= 250 and 0 <= area.y <= 200`

检查`area`左下角的 x 坐标是否在 100 到 250 像素之间，y 坐标是否在 0 到 200 像素之间。

您可能还想用来识别特定 UV 编辑器区域的是当前打开的图像，这是一个类型为`bpy.types.Image`的数据块，可以通过`space.image`访问。图像的名称是存储在`space.image.name`中的字符串（如“face.jpg”）。如果有多个 UV 编辑器打开，您可能可以根据每个打开的 UV 编辑器中打开的图像的名称来区分它们。

#### 在 Python 中启用 UV 拉伸颜色视图

您可以通过调用 7-6 中的 `get_uv_editor` 来获取在传入的上下文中打开的（第一个）UV 编辑器的引用，并使用它来启用如下代码片段所示的 UV 拉伸颜色视图：

```python
uv_editor = get_uv_editor(bpy.context)[-1]

if uv_editor:

    uv_editor.show_stretch = True
```

这将显示 UV 映射中的拉伸量，颜色从蓝色到红色，如图 7-4 左侧所示示例。请注意，`get_uv_editor` 返回给定上下文下找到的第一个 UV 编辑器的区域、空间和 `SpaceUVEditor` 实例的层次结构，作为一个包含三个值的序列；因此，您必须使用这些值中的最后一个（索引 -1，`SpaceUVEditor` 实例）来访问 `show_stretch` 设置。

注意

请记住，`get_uv_editor` 只会返回在传入的上下文中打开的 UV 编辑器，所以如果您从脚本工作区内的文本编辑器中运行上述代码片段，您需要分割屏幕并在同一工作区中打开一个 UV 编辑器来查看代码片段运行的效果。

#### 启用实时展开

另一个实用的选项是实时展开（UV 编辑器中的 UV ➤ Live Unwrap），正如其名称所暗示的，当您在视图中更改相应网格的更改时，它会自动在 UV 编辑器中实时更新 UV。这在您尝试确定网格上的接缝位置时特别有用，因为您可以在移动接缝或切割额外的接缝的同时观察效果。

您可以通过 7-6 中返回的 `SpaceUVEditor` 实例启用实时展开，如下所示：

```python
uv_editor = get_uv_editor(bpy.context)[-1]

if uv_editor:

    uv_editor.use_live_unwrap = True
```

#### 保持 UV 和编辑模式网格选择同步

“UV 同步选择”是一个位于 UV 编辑器右上角的按钮，如图 7-6 所示。正如其名称所暗示的，当您在视图中展开的网格上选择顶点（或边/面）时，Blender 将自动选择该网格 UV 上的相应顶点（或边/面）。更好的是，您在 UV 上选择的任何内容也会在网格上被选中。这使得您可以快速识别和隔离 UV 上的问题区域。例如，如果您使用 UV 拉伸颜色视图看到有很多拉伸的区域，您可以选择该区域，并查看它在网格上的对应位置，调整接缝，然后立即检查拉伸是否有所改善。

![img/636976_1_En_7_Fig6_HTML.jpg](img/636976_1_En_7_Fig6_HTML.jpg)

该图像显示了一个 Blender 界面，其中包含两个面板。左侧面板显示了一个在编辑模式下的二十面体，突出显示了一个选定的面。右侧面板显示了 UV 编辑器，其中有一个蓝色的三角形网格，其中一个三角形被选中。编号标签表示：1 为 UV 编辑器按钮，2 为二十面体上的选定面，3 为 UV 编辑器中的选定三角形。

图 7-6

启用 UV 同步选择。（1）单击 UV 同步选择按钮以切换选项。（2）和（3）显示了视图中网格上选定的面及其在 UV 编辑器中对应的 UV

您必须通过 `scene.tool_settings` 在当前上下文中启用 UV 同步选择，而不是通过 `SpaceUVEditor` 实例，如下所示：

```python
bpy.context.scene.tool_settings.use_uv_select_sync = True
```

#### 将 UV 图像适配到视图

另一个我想指出的功能是视图适配（可以在 UV 编辑器中通过视图 ➤ 缩放 ➤ 缩放到适配访问）。视图适配会自动将 UV 编辑器中显示的图像或 UV 缩放到填充视图，无论编辑器当时的大小如何，如图 7-7 所示。

![img/636976_1_En_7_Fig7_HTML.jpg](img/636976_1_En_7_Fig7_HTML.jpg)

一个 3D 建模软件界面，显示了一个十字形状的 UV 映射，由六个相连的蓝色正方形组成，正方形用橙色勾勒。正方形以一个中心正方形和五个向外延伸的正方形形成十字形状。界面顶部和左侧包含各种工具选项。

图 7-7

UV 编辑器中的视图适配，将 UV 映射或图像缩放到尽可能填充 UV 编辑器，无论 UV 编辑器当时的大小如何

7-8 中的 `make_image_editor_fit_view` 函数显示了如何使用上下文覆盖调用 `bpy.ops.image.view_all`，使当前在 UV 或图像编辑器中显示的图像或 UV 映射缩放到填充视图。您可以在下载的源代码中的脚本 `/Ch7/view_fit.py` 中找到此函数。

```python
def make_image_editor_fit_view(context, editor_area_x=-1):

    image_editor_context_override, found_area_and_region = ↩︎
```

get_context_override(context, 'IMAGE_EDITOR', 'WINDOW', editor_area_x)

if found_area_and_region:
    with bpy.context.temp_override(image_editor_context_override):
        bpy.ops.image.view_all(fit_view=True)

Listing 7-8

将当前在 UV 或图像编辑器中显示的图像或 UV 映射缩放到填充视图

与 4 章节中的 `get_context_override` 版本一样，我们遍历嵌套的屏幕、区域和空间/区域以找到匹配的类型，但这次，如果 `space.type=='IMAGE_EDITOR'`（这意味着它是一个 UV 编辑器或图像编辑器），我们还会检查它是否显示了一个图像（`space.image` 不是 `None`）以及其名称是否与给定的 `image_name` 匹配（`space.image.name==image_name`）。如果适用，我们还会检查区域的 X 坐标（`area.x`）是否与给定的值匹配。

当 `axis_x` 给定为 -1 时，会跳过区域 X 坐标的匹配，当 `image_name` 给定为空字符串时，会跳过显示的图像的匹配。

### 在一般情况中配置 UV 设置

在这个阶段，你可能想知道，有这么多与 UV 相关的设置，在 Python 中逐个设置每个设置不会花费很长时间吗？幸运的是，有一个简单的模式来映射这些设置，我将在本节中向您展示。

当你在 UV 编辑器中的某个菜单项上悬停时，你会注意到它的工具提示将包含一行，显示以下三种方式之一：

1. Python: `SpaceImageEditor.<setting>`
2. Python: `SpaceUVEditor.<setting>`
3. Python: `ToolSettings.<setting>`

这告诉你在 Python 中如何配置设置。我将从每个类别中展示一个示例。

#### 工具提示类型 #1: Python: `SpaceImageEditor.<setting>`

当你看到一个工具提示显示为 `Python: SpaceImageEditor.<setting>`，例如图 7-8 中的工具提示，它显示

![](img/636976_1_En_7_Fig8_HTML.jpg)

一个软件界面，显示一个下拉菜单，其中“自动更新”选项被选中。下面，一条消息解释说此设置在交互操作（如变换）期间自动更新窗口空间。Python 代码片段：“`SpaceImageEditor.use_realtime_update bpy.data.screens['Scripting'] ... use_realtime_update`”被显示。

图 7-8

在 UV 编辑器中，视图 ➤ 自动更新的 Python 工具提示显示为 `Python: SpaceImageEditor.use_realtime_update`

`Python: SpaceImageEditor.use_realtime_update`，你将使用包围 UV 编辑器的屏幕空间（它是一个 `SpaceImageEditor` 实例）来访问该设置。

使用来自列表 7-6 的 `get_uv_editor`，你可以这样配置设置：

```python
area, image_editor, uv_editor = get_uv_editor(bpy.context)
if image_editor:
    image_editor.use_realtime_update = True
```

#### 工具提示类型 #2: Python: `SpaceUVEditor.<setting>`

当你看到一个工具提示显示为 `Python: SpaceUVEditor.<setting>`，例如图 7-9 中的工具提示，它显示

![](img/636976_1_En_7_Fig9_HTML.jpg)

图像显示了一个软件界面，其中“视图”选项卡下有一个下拉菜单。菜单包括“工具栏”、“侧边栏”和“显示元数据”等选项，用白色箭头突出显示。另一个箭头指向显示元数据的 Python 命令的工具提示：“`SpaceUVEditor.show_metadata`”。界面处于暗模式，焦点在元数据显示设置上。

图 7-9

在 UV 编辑器中，视图 ➤ 显示元数据的 Python 工具提示读取为 `Python: SpaceUVEditor.show_metadata`

`Python: SpaceUVEditor.show_metadata`，你将使用 UV 编辑器（它是一个 `SpaceUVEditor` 实例）来访问该设置。

使用来自列表 7-6 的 `get_uv_editor`，你可以这样配置设置：

```python
area, image_editor, uv_editor = get_uv_editor(bpy.context)
if uv_editor:
    uv_editor.show_metadata = True
```

正如我们之前所看到的，覆盖菜单中的 UV 拉伸选项和 UV ➤ Live Unwrap 是另外两个以相同方式访问的示例：

```python
area, image_editor, uv_editor = get_uv_editor(bpy.context)
if uv_editor:
    uv_editor.show_stretch = True
    uv_editor.use_live_unwrap = True
```

#### 工具提示类型 #3: Python: `ToolSettings.<setting>`

当你看到一个工具提示显示为 `Python: ToolSettings.<setting>`，例如图 7-10 中的工具提示，它显示

![](img/636976_1_En_7_Fig10_HTML.jpg)

图像显示了一个软件界面，顶部有一个工具栏，其中包含与 UV 编辑、纹理绘制和着色相关的各种图标。工具栏下方显示了一个标题为“粘性选择模式”的工具提示。它解释了使用“共享位置”扩展 UV 顶点选择的方法，并提供了一个 Python 命令：`ToolSettings.uv_sticky_select_mode`。

图 7-10

在 UV 编辑器中，粘性选择模式的 Python 工具提示读取为 `Python: ToolSettings.uv_sticky_select_mode`

`Python: ToolSettings.uv_sticky_select_mode`，你可以通过当前上下文下的 `scene.tool_settings` 访问该设置，如下所示：

```python
bpy.context.scene.tool_settings.uv_sticky_select_mode = 'SHARED_VERTEX'
```

正如我们之前所看到的，UV 同步选择（图 7-6）也可以以相同的方式访问：

```python
bpy.context.scene.tool_settings.use_uv_select_sync = True
```

### 在模型上可视化展开的 UV

在本节中，我们将探讨如何使用 Python 创建一个具有图像纹理的材料节点，并配置视口设置以在展开的模型上预览它。

#### 创建新的图像数据块

当你在 UV 或图像编辑器的顶部按下 `+新建` 按钮时，它将创建一个新的图像数据块。数据块是 Blender 中的基本数据单元，也是 `*.blend` 文件的主要构建块。它们有多种不同的类型，例如图像、网格、材质等。图像数据块存储在 `*.blend` 文件级别的 `bpy.data.images` 中，你可以通过名称查找图像，如下所示：

```python
bpy.data.images[]
```

列表 7-10 展示了如何编写一个名为 `create_image_data_block` 的函数来创建图像数据块，无论是通过从磁盘加载图像文件还是生成 UV 或颜色网格。在文本编辑器中打开下载源中的脚本 `/Ch7/create_and_save_images.py` 以进行操作。

```python
def create_image_data_block(context, name,
    image_type='UV_GRID', color=(0, 0, 0, 1),
    image_filepath='', display_image=True,
    area_ui_type='IMAGE_EDITOR'):
    image_block = None
    if bpy.data.images.find(name) < 0 or \
        not bpy.data.images[name].has_data:
        if os.path.isfile(image_filepath):
            image_block = bpy.data.images.load(image_filepath)
            image_block.name = name
        else:
```


```python
bpy.data.images.new(name=name, width=1024,
                    height=1024, alpha=True,
                    float_buffer=False, stereo3d=False)
image_block = bpy.data.images[name]
else:
    image_block = bpy.data.images[name]
    image_block.generated_color = color
    image_block.generated_type = image_type
    if not display_image:
        return image_block, None

[image_editor_area, image_editor_space, uv_editor] = [None, None, None]
if area_ui_type == 'IMAGE_EDITOR':
    [image_editor_area, image_editor_space] = get_image_editor(context, name)
else:
    [image_editor_area, image_editor_space, uv_editor] = get_uv_editor(context, name)

if image_editor_space:
    image_editor_space.image = image_block
else:
    image_editor_area = split_screen_area(context,
                                          'VERTICAL', 0.5, 'IMAGE_EDITOR', area_ui_type,
                                          False)
    for s in image_editor_area.spaces:
        if s.type == 'IMAGE_EDITOR':
            image_editor_space = s
            image_editor_space.image = image_block
            if area_ui_type == 'UV':
                uv_editor = s.uv_editor
                break

image_editor_context_override, override_successful = get_context_override(context, 'IMAGE_EDITOR',
                                                                          'WINDOW', image_editor_area.x, name)
if override_successful:
    with bpy.context.temp_override(image_editor_context_override):
        bpy.ops.image.view_all(fit_view=True)

return image_block, uv_editor
```

列表 7-10

通过从磁盘加载图像文件或生成 UV 或颜色网格创建新图像数据块的函数

该函数检查是否存在具有给定名称的图像，如果没有（`find`返回-1），则调用`bpy.data.images.load(image_filepath)`从`image_filepath`磁盘加载图像并创建一个新的图像块，然后将其分配给给定的`name`。如果没有有效的`image_filepath`，则函数调用`bpy.data.images.new`使用给定的`name`创建一个空白图像数据块。

`image_block.generated_color`通过一个 RGB-Alpha 值的四元组进行配置，例如，红色不透明度为 50%的是`(1, 0, 0, 0.5)`。`image_block.generated_type`可以是`'BLANK'`（从磁盘加载的图像）、`'UV_GRID'`（黑白网格）或`'COLOR_GRID'`（彩色网格）。由于图像块创建已完成，如果调用者指定不要在图像编辑器中显示图像（`not display_image`），则可以在这一点上返回。

接下来，根据传入的`area_ui_type`，该函数查找已打开的 UV 或图像编辑器，其中已加载与匹配名称的图像。如果找到，则将该编辑器的图像设置为`image_block`。如果没有找到，则调用列表 7-4 中的`split_screen_area`将屏幕垂直分成一半到适当的编辑器类型。然后，将`image_block`设置为新的编辑器的图像（`image_editor_space.image = image_block`）。最后，该函数调用带有上下文覆盖的`bpy.ops.image.view_all`以缩放`image_block`使其填充编辑器。

#### 使用图像纹理创建材质节点

在上一个章节中，我们学习了如何通过从磁盘加载文件或使用 UV（或颜色）网格生成一个来创建一个图像数据块。现在，我们将编写一个名为`create_material`（见列表 7-11）的函数，用于创建一个材质节点，使用图像纹理进行设置，并将其应用到指定的模型上。在文本编辑器中打开下载源中的脚本`/Ch7/unwrap_model.py`，以跟随操作。

```python
def create_material(obj, material_name, image):
    if bpy.data.materials.find(material_name) < 0:
        bpy.data.materials.new(material_name)
    material = bpy.data.materials[material_name]
    obj.data.materials.append(material)
    obj.active_material_index = obj.data.materials.find(material.name)
    material.use_nodes = True
    tcm_nodes = material.node_tree.nodes
    bsdf_index = tcm_nodes.find('Principled BSDF')
    node_bsdf = tcm_nodes.new(
        type='ShaderNodeBsdfPrincipled') if bsdf_index < 0 else tcm_nodes[bsdf_index]
    node_texture = tcm_nodes.new('ShaderNodeTexImage')
    node_texture.image = image
    node_output = tcm_nodes.new(
        type='ShaderNodeOutputMaterial')
    tcm_links = material.node_tree.links
    tcm_links.new(node_texture.outputs['Color'],
                  node_bsdf.inputs['Base Color'])
    tcm_links.new(node_bsdf.outputs['BSDF'],
                  node_output.inputs['Surface'])
```

列表 7-11

使用给定的图像作为纹理创建新的材质节点并将其应用到指定的对象上


我们首先查找具有给定`material_name`的材质（如果尚不存在，则创建一个），使用`obj.data.materials.append(material)`将其添加到给定`obj`的材质堆栈中，并将其设置为`obj`的活动材质（`obj.active_material_index = obj.data.materials.find(material.name)`）。我们还设置`material.use_nodes`为`True`以启用用于渲染`material`的着色器节点。

接下来，我们将编辑`material`的节点树下的着色器节点（`material.node_tree.nodes`）。我们在树中查找现有的 Principled BSDF 节点（如果不存在，则创建一个），然后创建一个图像纹理节点，并将传入的`image`作为图像纹理节点的图像连接起来。我们还创建了一个材质输出节点。

节点创建完成后，我们将接下来将它们连接起来。`material`的节点树中的节点之间的链接存储在`material.node_tree.links`下。当我们创建新的链接时，我们将它们添加到这个列表中。我们从一个图像纹理节点的颜色输出创建一个新的链接到 Principled BSDF 节点的基色输入。我们还从 Principled BSDF 节点的 BSDF 输出链接到材质输出节点的表面输入。图 7-11 显示了运行列表 7-11 将网格纹理应用到立方体网格上的示例。图 7-12 显示了图 7-11 中相同的材质，在属性编辑器➤材质选项卡中显示。

![](img/636976_1_En_7_Fig12_HTML.jpg)

该图像显示了 Blender 软件界面，专注于名为"test_cube_material"的 3D 对象的材质属性。该材质使用带有基色标签"uv_grid_texture"的 Principled BSDF 着色器。设置包括金属度为 0.000，粗糙度为 0.500，折射率（IOR）为 1.500，以及 alpha 为 1.000。该界面允许分配、选择和取消选择材质。

图 7-12

列表 7-11 生成的材质在属性编辑器➤材质选项卡中的显示

![](img/636976_1_En_7_Fig11_HTML.jpg)

3D 建模软件界面显示了一个带有棋盘纹理的立方体。立方体用橙色轮廓突出显示。下面，一个节点编辑器显示了一个连接到 Principled BSDF 着色器的纹理节点，该着色器连接到材质输出。着色器设置包括金属度、粗糙度和折射率（IOR）值的参数。界面包括对象和材质属性选项。

图 7-11

运行列表 7-11 生成的具有网格图像纹理的材质节点示例，在着色器工作区下显示

#### 配置视口设置以预览模型上的纹理

在模型上设置材质和图像纹理后，我们现在可以准备在视口中预览它。列表 7-12 显示了如何编写一个名为`config_viewport_materials`的函数来设置视口着色为材质预览并启用背面裁剪。您可以在下载源中的`/Ch7/unwrap_model.py`中找到此函数。

```python
def config_viewport_materials(context):

    for a in context.window.screen.areas:

        if a.type == 'VIEW_3D':

            for s in a.spaces:

                if s.type == 'VIEW_3D':

                    s.shading.show_backface_culling = True

                    s.shading.type = 'MATERIAL'
```

列表 7-12

配置视口着色为材质预览并启用背面裁剪

### 将其整合：自动展开给定网格的 UV

在缝合网格并配置 UV 设置后，下一步是选择您想要展开的网格部分，并选择适当的投影算法类型来执行映射（在编辑模式下的 3D 视口，按 U 键➤ UV 映射）。对于大多数目的和用途，您会选择整个网格（3D 视口中的 A 键）然后使用 U 键➤ 展开，为整个模型执行映射。

列表 7-13 中的 `unwrap_model` 函数接受一个已经缝合的网格，将其展开，并应用 UV 网格图像纹理以在 UV 编辑器和视口中预览。

从下载的源中在文本编辑器中打开 `/Ch7/unwrap_model.py` 文件以继续。

```python
def unwrap_model(context, model_name, ↩︎
                 num_min_stretch_iterations, ↩︎
                 uv_map_name=”uv_map”, ↩︎
                 image_block_name=”uv_grid_texture”):
    if context.scene.objects.find(model_name) < 0:
        return
    obj = context.scene.objects[model_name]
    if obj.type != 'MESH':
        return
    obj_mesh = obj.data
    if not obj_mesh:
        return False
    if len(uv_map_name) < 1:
        uv_map_name = "uv_map"
    uv_map_index = obj_mesh.uv_layers.find(uv_map_name)
    if uv_map_index < 0:
        obj_mesh.uv_layers.new(name=uv_map_name)
        uv_map_index = obj_mesh.uv_layers.find(uv_map_name)
    uv_map = obj_mesh.uv_layers[uv_map_name]
    obj_mesh.uv_layers.active_index = uv_map_index
    for o in context.view_layer.objects:
        o.select_set(False)
    context.view_layer.objects.active = obj
    obj.select_set(True)
    viewport_context_override, override_successful = ↩︎
        get_context_override(context, 'VIEW_3D', 'WINDOW')
    if override_successful:
        with bpy.context.temp_override( ↩︎
            viewport_context_override):
            bpy.ops.object.mode_set(mode='EDIT')
    else:
        return
    viewport_context_override, override_successful = ↩︎
        get_context_override(context, 'VIEW_3D', 'WINDOW')
    if override_successful:
        with bpy.context.temp_override( ↩︎
            viewport_context_override):
            bpy.ops.mesh.select_all(action='SELECT')
            bpy.ops.uv.unwrap(method=’ANGLE_BASED’, ↩︎
                              margin=0.001)
            bpy.ops.uv.minimize_stretch( ↩︎
                iterations=num_min_stretch_iterations)
    else:
        return
    uv_grid = None
    if bpy.data.images.find(image_block_name) < 0 or ↩︎
        not bpy.data.images[image_block_name].has_data:
        uv_grid, uv_editor = ↩︎
            create_image_data_block( ↩︎
                context, image_block_name, ↩︎
                image_type='UV_GRID', ↩︎
                color=(0, 0, 0, 1), ↩︎
                image_filepath='', ↩︎
                display_image=True, ↩︎
                area_ui_type='UV')
        uv_editor.use_live_unwrap = True
        uv_editor.show_stretch = True
    else:
        uv_grid = bpy.data.images[image_block_name]
    create_material(obj, model_name + "_material", uv_grid)
    bpy.ops.object.material_slot_assign()
    config_viewport_materials(context)
```

列表 7-13

展开给定网格并应用带有图像纹理的材质以进行预览

首先，该函数通过给定的`model_name`查找对象，并检查它是否为具有有效数据的网格对象（类型为`'MESH'`）。然后，它检查是否存在具有给定`uv_map_name`的UV映射槽（在属性编辑器➤数据选项卡➤UV映射下）——如果不存在，则创建它，并将活动UV索引设置为该槽的索引，以便在展开时将UV保存到此槽（`obj_mesh.uv_layers.active_index = uv_map_index`）。

然后，为了使对象（`obj`）准备好展开，我们取消选择所有对象，将`obj`设置为活动对象并选择它，然后使用上下文覆盖将其切换到编辑模式（就像从视口一样）。

我们现在将展开`obj`。我们使用`bpy.ops.mesh.select_all(action='SELECT')`选择`obj`的全部，然后调用`bpy.ops.uv.unwrap`来展开，并调用`bpy.ops.uv.minimize_stretch`来通过所需的迭代次数最小化拉伸。

接下来，我们将调用`create_image_data_block`（列表7-10）来创建一个UV网格图像块`uv_grid`，如果尚不存在，并在UV编辑器中显示它，启用实时展开和UV拉伸颜色视图。然后我们调用`create_material`（列表7-11）来创建一个具有`uv_grid`作为图像纹理的材质节点，并将其分配给`obj`，然后调用`config_viewport_materials`（列表7-12）来设置视口着色为材质预览并启用背面裁剪。图7-13显示了在立方体网格上运行列表7-13的结果。

![图7-13](img/636976_1_En_7_Fig13_HTML.jpg)

该图像显示了一个3D建模界面，其中包含纹理映射示例。在左侧，一个2D纹理映射在棋盘背景上显示一个蓝色十字形状。在右侧，一个3D立方体被相同的棋盘纹理包裹，展示了如何将2D映射应用于3D对象。立方体用橙色轮廓突出显示，表示它在界面中被选中。

图7-13

在立方体网格上运行列表7-13的结果

## 保存到文件

在本节中，您将学习如何将已展开的UV导出为图像文件，以及如何通常将图像数据块写入磁盘。

### 导出UV布局

如果您需要使用外部图像编辑软件来绘制纹理，Blender提供了一个方便的功能，允许您将UV布局导出到文件，用作“引导”画布，这样在绘制时，您可以看到图像的哪些部分将被映射到模型的哪些部分。为此，您可以编写一个简单的函数，例如Listing 7-14中所示的`export_uv_layout`。从下载的源代码中打开`/Ch7/unwrap_model.py`以便跟随。

```python
def export_uv_layout(context, name, dirpath):
    image_editor_context_override, override_successful = get_context_override(context, 'IMAGE_EDITOR', 'WINDOW')
    if override_successful:
        image_filepath = dirpath + '\\' + name + '.png'
        with bpy.context.temp_override(image_editor_context_override):
            bpy.ops.uv.export_layout(
                filepath=image_filepath,
                check_existing=True,
                export_all=False, modified=False,
                mode='PNG', size=(1024, 1024),
                opacity=0.25)
```

Listing 7-14

将UV布局导出到文件

该函数使用给定的文件名（`name`）和目录路径（`dirpath`）形成文件路径以写入图像（`image_filepath`）。然后，它调用操作符`bpy.ops.uv.export_layout`并使用上下文覆盖（就像从UV编辑器中调用一样）来执行导出。

让我们来看看`bpy.ops.uv.export_layout`的参数以及它们的作用。当`check_existing`为`True`时，在尝试覆盖现有文件时将触发警告。其余的参数值与在UV编辑器中点击UV ➤ 导出UV布局时文件打开对话框右侧显示的默认值相同，如图7-14所示。

![图7-14](img/636976_1_En_7_Fig14_HTML.jpg)

Blender文件视图界面的截图，显示“缩放”、“youtube-dl”和“工作”等文件夹。右侧面板显示UV布局的导出设置，包括格式（PNG图像）、大小（1024x1024）和填充不透明度（0.25）的选项。在右下角突出显示了“导出UV布局”按钮。

图7-14

在UV编辑器中点击UV ➤ 导出UV布局时出现的文件打开对话框。文件名以及右侧框中的选项与操作符`bpy.ops.uv.export_layout`的参数相对应

`export_all=False`（对应于未选中All UVs复选框）将仅导出UV的可见部分。`modified=False`（对应于未选中Modified复选框）表示不导出修改过的网格。`mode='PNG'`（对应于从下拉菜单中选择Format: PNG Image (.png)）创建一个`*.png`格式的文件。`size=(1024, 1024)`（两个大小滑块）使导出图像的大小为1024x1024，最后`opacity=0.25`（不透明度滑块）将导出布局的不透明度设置为25%。图7-15展示了通过调用Listing 7-14将一组UV导出为PNG文件的示例。

![图7-15](img/636976_1_En_7_Fig15_HTML.jpg)

一个扭曲的人脸线框插图，具有夸张的特征，包括大耳朵和宽阔、弯曲的头部。网格图案强调脸部的三维结构和轮廓，创造了一种超现实和抽象的外观。

图7-15

通过调用Listing 7-14使用`bpy.ops.uv.export_layout`的默认参数值将一组UV导出为PNG文件的示例

### 将图像数据块保存到文件

当您在UV或图像编辑器的顶部按下+New按钮时，它创建了一个新的图像数据块，该数据块仅存在于内存中。将数据块保存到磁盘上的独立图像文件是一个好主意，这样您也可以在Blender之外访问它。您可以编写一个类似于Listing 7-15中所示的`save_image_to_file`函数，该函数将具有给定名称的图像数据块写入给定的路径，格式为PNG。在文本编辑器中打开下载的源代码中的`/Ch7/create_and_save_images.py`以便跟随。

```python
def save_image_to_file(context, name, dirpath):
    if bpy.data.images.find(name) < 0:
        print("No image by the name " + name + " exists.")
        return
    image = bpy.data.images[name]
    image.filepath_raw = dirpath + '\\' + name + '.png'
    image.file_format = 'PNG'
    image.save()
```

Listing 7-15

将图像数据块保存到文件

调用 `save_image_to_file` 与 UV 或图像编辑器中的 Image ➤ Save As… 相同。该函数首先检查是否存在具有给定 `name` 的图像数据块（`image`）；如果存在，则将 `image.filepath_raw` 设置为由给定的目录路径（`dirpath`）和要写入的图像文件名（以 .png 扩展名）连接而成的文件路径。将 `image.file_format` 设置为 `'PNG'`，并通过 `image.save()` 将图像写入。

## 摘要

在本章中，您参观了 UV 映射工作流程的每个阶段，并学习了如何使用 Python 自动化其相关任务。在展开模型之前，通常最好战略性地切割接缝以最大限度地减少 UV 中的扭曲——您回顾了接缝位置对 UV 质量的影响，学习了如何编写 Python 函数以程序化生成立方体网格并切割其接缝，然后探讨了它如何可能被推广到生成和展开建筑、家具和其他立方体形状的模型。

使用 UV 的用户通常更喜欢同时打开多个 UV 编辑器和其他区域，以便他们可以查看网格的更改如何影响其 UV，反之亦然。您学习了如何编写脚本来在当前上下文中拆分屏幕区域以打开 UV 或图像编辑器并调整它们的设置。您还学习了如何区分多个打开的编辑器，如何将 UV 或图像缩放到编辑器的范围，以及如何最大化屏幕区域。

在本章的后半部分，您学习了如何编写展开模型、使用着色器节点创建材料并将图像纹理连接并应用到模型上，以及配置视口着色以预览它的函数。

最后，您学习了如何将 UV 布局导出到文件，以便可以在 Blender 之外进行绘制，并编写了从图像文件加载或生成 UV/彩色网格然后将其写入磁盘的函数来创建图像数据块。

# 8. 纹理绘制

在本章中，我将向您展示 Blender 中一个酷但可能不太为人所知的特性：通过从用于建模的相同参考照片中采样来为网格投影绘制纹理。我将首先介绍该过程的工作原理，然后通过手动执行该过程来引导您完成步骤。一旦您熟悉了手动过程，我将向您展示如何使用 Blender Python 自动化其关键阶段。为了结束本章，我将讨论使用投影绘制纹理与手工绘制纹理的优缺点，以及适合每种类型的场景。

## 运行本章的示例

本书的源代码可在 GitHub 上通过书的商品页面获取，位于 [www.apress.com/979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5)。本章的示例有两个版本。第一个版本设计为在文本编辑器中运行，第二个版本作为扩展插件安装。两个版本都包含我们在本章中讨论的投影绘制助手扩展的相同实现。

### 设置/运行文本编辑器版本

导航到下载的书籍源代码中的 `/Ch8/text_editor` 文件夹，然后根据您使用的是 Blender 4.2 还是 Blender 4.3，进入 `/4.2` 子文件夹或 `/4.3` 子文件夹。在跟随本章的过程中，打开内置文本编辑器中指示的 `*.py` 文件。在每个脚本的底部，都有一个 `if __name__ == "__main__"` 块已经设置好，用于调用代码列表，并带有示例参数。您可以通过更改这些参数轻松进行实验。

### 安装/运行扩展插件版本

前往编辑➤首选项…➤获取扩展，点击右上角的蓝色向下箭头以展开菜单，然后点击 *从磁盘安装…*。如果您使用的是 Blender 4.2（4.3），请导航到下载源中的 `Ch8/extension/projection_painting_helper_4.2(4.3)/` 文件夹，并选择文件 `projection_painting_helper-2.0.0.zip`。扩展“投影绘画助手”将被安装并自动启用。安装完成后，您可以在 3D 视图端口 *属性* 面板（N 键）➤ *工具* 选项卡中访问该扩展。

### 处理第 6 章和 7 章的导入

本章的脚本从第 6 章和 7 章导入函数。这些导入已在下载源中为您设置好。您可以回顾第 4 章以获取有关如何为从文本编辑器运行的脚本和打包的扩展结构化导入的详细说明。第 7 章描述了通过将脚本复制到您的 Blender 安装中以使它们作为模块可用，在文本编辑器中运行导入的替代方法。

## 利用参考图像进行纹理绘画

正如您可能已经意识到的，在纹理绘画模式下，您可以使用克隆笔刷从源图像采样以绘制纹理。根据使用的笔刷映射类型，在绘画过程中以不同的方式对源图像进行采样。投影绘画通过使用每张参考照片作为源图像，并使用相应的 UV 映射作为克隆笔刷的定制笔刷映射来实现。当您将克隆笔刷移动到 3D 模型表面时，Blender 使用指定的 UV 映射来确定在 2D 参考照片（源图像）上的哪个位置进行采样和复制像素。

例如，假设您正在为之前从两个参考照片（正面和侧面视图）建模的头网格创建纹理，并且您希望使用克隆笔刷从相同的两张照片中采样以绘制纹理。您将创建两个自定义笔刷映射，以确定照片的哪些部分对应于网格表面的哪些部分——通过从每个参考照片拍摄的角度投影展开网格——一次从正面，一次从侧面。如果您使用超过两张照片建模网格，可以创建任何从不同视图拍摄的图片的单独笔刷映射。

除了通过投影从视图创建 UV 映射外，您还需要以通常的方式缝合和展开模型，无论视图如何。从视图投影的 UV 提供了克隆笔刷从参考照片采样与 3D 网格表面的映射。无论视图如何展开的 UV 创建了一个映射，将您在 3D 网格上绘制的地方与您正在绘制的 2D 纹理联系起来。

## 手动进行投影绘画工作流程

现在您已经熟悉了投影绘画在概念层面的工作原理，让我们深入了解通过手动执行过程时的 Blender 菜单选项。总之，投影绘画工作流程包括以下三个步骤：

1.  标记网格的接缝并展开它以创建 UV 映射，该映射描述了您将要绘制的 2D 图像纹理将如何应用于 3D 网格的表面。

2.  通过使用“从视图投影”在每张照片拍摄的角度展开网格，为每张参考照片创建一个单独的 UV 映射。

3.  在纹理绘画模式下，使用克隆笔刷绘制 2D 纹理，使用每张参考照片作为源图像，并使用其相应的 UV 映射作为笔刷映射，该映射告诉 Blender 在移动克隆笔刷到 3D 网格表面时从参考照片的哪个位置采样像素。

让我们在接下来的几个部分中更详细地查看每个步骤。您可以使用自己的网格以及您也有建模参考照片的网格来跟随，或者使用下载源中的龟壳模型（`/Ch8/sample_model/tortoise_shell.blend`）及其相应的参考照片 `tortoise_front.jpg` 和 `tortoise_side.jpg`。

注意

示例模型和照片中的乌龟是 Tiddles，作者的宠物乌龟。Tiddles 要求您在没有她同意的情况下请不要在网上发布她的照片。

您可能会想跳到下一节以查看工作流程是如何自动化的——然而，如果您是第一次看到投影绘画或有一段时间没有做了，在深入研究代码之前，请确保至少完整地阅读这一节，因为这可能是一个难以掌握的过程。加载一个网格并按照您跟随的步骤尝试各种菜单选项——这真的会帮助您理解这个概念。

我们将首先前往 UV 编辑工作区，这将让您在展开过程中获得纹理、UV 和网格的并排视图。

### 第 #1 步：缝合和展开您的模型

第一步是在您的模型上标记接缝并展开它。在编辑模式下，确保边缘选择开启，选择要标记为接缝的边缘，并使用网格➤边缘（或 Ctrl-E）➤标记接缝来标记它们。切换 A 键以选择整个网格，并使用 U 键➤展开来展开。在 UV 编辑器中创建并命名一个新图像 `overall_uv_texture`，位于展开的 UV 下方——您将使用此图像稍后纹理化网格。转到属性编辑器➤数据选项卡➤UV 映射，双击左键将相应的 UV 映射槽从默认名称 `UVMap` 重命名为 `overall_uv`。图 8-1 显示了下载源中的龟壳网格的示例，其接缝已缝合和展开，UV 映射已重命名为 `overall_uv`。

![](img/636976_1_En_8_Fig1_HTML.jpg)

显示了一个 3D 建模软件界面，分为两个部分。在右侧，标记为“1”的是龟壳的 3D 模型，带有黄色线框覆盖。在左侧，标记为“2”的是模型的 UV 映射，显示在棋盘背景上的蓝色和黑色图案。在 UV 映射下方，标记为“3”的是面板，列出了不同的 UV 映射，其中“overall_uv”被选中。界面包括各种工具图标和选项。

图 8-1

（1）下载源中的龟壳网格（2）缝合和展开，其 UV 映射已重命名为 `overall_uv`（属性编辑器➤数据选项卡➤UV 映射的截图被裁剪和拼贴以显示 UV 槽）

提示

由于您将在投影绘画期间使用多个 UV 映射，请尝试为图像和 UV 映射提供描述性的名称，这样在绘画过程中更容易跟踪和区分它们。

### 第 2 步：通过“从视图投影”展开以为每个参考照片创建单独的 UV 图

第二步是为您想要使用投影绘制纹理的每个参考照片创建一个单独的 UV 图，这样 Blender 就知道当您将克隆笔刷移到模型上时，在照片的哪个位置采样像素。

在 3D 视图中切换到编辑模式。对于每个参考照片，您将创建一个新的 UV 图槽，然后通过从拍摄照片的相同视图投影来展开网格到槽中。转到属性编辑器➤数据选项卡➤UV 图，然后通过点击右侧的“+”按钮添加一个新的 UV 图槽。双击左键以将槽重命名为描述视图的名称，以便以后更容易识别——例如，`front_uv` 用于正面轮廓照片。确保槽被选中——选中的槽是下一个 UV 集将展开到的位置（如果选中，则突出显示，否则左键单击以选择它）。在 UV 编辑器中打开参考照片。将视图中网格的视图更改为与照片的视图角度匹配（例如，1 用于 Front 以匹配正面轮廓照片），同时使用 +/- 键根据需要放大/缩小。切换 A 键以选择整个网格，然后按 U 键➤从视图投影以展开——您应该在 UV 编辑器中的参考照片上看到一组新的 UV 出现，看起来像是在当前视图中的网格快照。

由于 Blender 将使用从视图展开的 UV 来将参考照片映射到网格表面，因此编辑 UV 以使它们与照片中的主题很好地对齐非常重要。在 UV 编辑器内部，按 Tab A 选择全部 UV，然后按 G 键抓取，将 UV 移动到主题中心，然后左键单击以确认。像编辑网格对象一样编辑 UV，使用诸如缩放（S）和旋转（R）等操作。为每个用于建模网格并打算在投影绘制期间从中采样的参考照片重复相同的步骤。图 8-2 显示了从左侧视图（Ctrl-Numpad 3）展开乌龟壳模型（`/Ch8/sample_model/tortoise_shell.blend`）并编辑相应的 UV 以匹配参考照片（`/Ch8/sample_model/tortoise_side.jpg`）的示例。

![](img/636976_1_En_8_Fig2_HTML.jpg)

显示乌龟壳 3D 建模三个阶段的合成图像。图像 1 显示一个乌龟壳的数字 3D 模型，在黑色背景上有黄色线框。图像 2 显示一只真实的乌龟，其壳上有橙色叠加，表示建模的区域。图像 3 显示乌龟，其壳上有更详细的橙色线框叠加，展示了建模过程的进一步进展。

图 8-2

（1）通过 U 键➤从视图投影在左侧视图（Ctrl-Numpad 3）中展开下载的源乌龟壳网格。（2）展开后的未编辑侧面 UV。（3）编辑后的侧面 UV 以匹配参考照片

### 第 3 步：使用克隆笔刷通过每个<参考照片，UV 图>配对进行投影绘制

最后一步是使用克隆笔刷绘制步骤#1 中的 `overall_uv_texture` 图像，每个参考照片作为源图像，从该照片的视图展开的 UV 作为笔刷映射。

首先，将 UV 编辑器中的图像切换到 `overall_uv_texture`，并将视图中网格对象切换到纹理绘制模式（或者，您可以从 UV 编辑工作区切换到纹理绘制工作区）。我们现在将配置克隆笔刷的“绘制目标”选项。在视图中，单击工具栏中的克隆笔刷按钮（T 键）以选择它。单击顶部图像菜单以展开它，如图 8-3 所示；在模式下拉菜单中，选择单个图像。在图像打开对话框中，打开 `overall_uv_texture` 作为图像（这是将要绘制的画布）。在下拉菜单中，选择 `overall_uv`，然后选择 Closest 作为插值方法。回想一下，`overall_uv` 是从整个模型中展开的 UV 集，而不管视图如何，`overall_uv_texture` 是我们将用于纹理模型的图像。

接下来，我们将配置克隆笔刷的采样源。在属性栏（N 键）➤工具选项卡中，找到克隆笔刷的设置，然后勾选“从绘制槽克隆”复选框，这将展开子菜单以显示两个更多选项：源克隆图像和源克隆 UV 图。这是将参考照片和从相应视图投影的 UV 配对的地方：正面参考照片与从正面视图投影的 UV 相匹配，依此类推。对于示例乌龟壳模型，您将使用配对 `<tortoise_front.jpg, front_uv>` 和 `<tortoise_side.jpg, side_uv>`。

为了在绘制时预览视图中模型的纹理，您需要创建一个具有 `overall_uv_texture` 作为图像纹理的材料并将其应用于网格。您可以通过选择网格，转到属性编辑器➤材质选项卡，并创建一个新材质来完成此操作，如图 8-4 所示。在新材质下，将表面设置为 Principled BSDF，单击基础颜色以展开菜单并单击图像纹理，然后打开 `overall_uv_texture` 作为图像。

我发现起始笔刷半径为 100 px，强度为 1.000，笔触设置为喷枪，速率为 1.000（如图 8-5 所示）对于投影绘制效果很好——因为我们不是进行详细工作，而是从参考图像中用粗笔触传输像素。您可以随意尝试这些设置，看看哪些最适合您的特定图像。

在克隆笔刷的所有设置就绪后，您现在可以尝试绘制。将笔刷移到 3D 网格上，并使用 LMB 进行绘制——您应该看到看起来像参考照片中的像素被喷绘到网格表面的笔触出现，就像参考照片的块状物被拉伸并平滑地覆盖在网格上。图 8-6 显示了使用乌龟壳网格（`tortoise.blend`）及其两个参考照片（`tortoise_front.jpg` 和 `tortoise_side.jpg`）和从相应视图（正面和左侧）展开的 UV 进行纹理投影绘制的示例。

![](img/636976_1_En_8_Fig6_HTML.jpg)

显示乌龟壳纹理映射过程的 3D 建模软件界面。在左侧，一个 UV 图显示壳上的纹理在棋盘背景上，有线框轮廓。在右侧，可见纹理化的乌龟壳 3D 模型，展示了逼真的细节和色彩。

图 8-6

使用示例乌龟网格的两个参考照片（`tortoise_front.jpg` 和 `tortoise_side.jpg`）和从相应视图（正面和左侧）展开的 UV 进行纹理投影绘制的 `overall_uv_texture`

![](img/636976_1_En_8_Fig5_HTML.jpg)

A screenshot of a 3D modeling software interface in texture paint mode. The top menu shows options for "Radius" set to 100 px and "Strength" set to 1.000\. A panel on the right displays stroke settings with "Airbrush" as the selected method, a "Rate" of 1.000, "Jitter" at 0.000, and "Input Samples" set to 1\. The "Stabilize Stroke" option is unchecked, with a "Radius" of 75 px and "Factor" of 0.900\. The left toolbar includes icons for various tools.

图 8-5

配置投影绘画的克隆笔刷大小和笔触设置。（1）笔刷半径 = 100 px。（2）强度 = 1.000。（3）在笔触菜单下，将笔触方法设置为喷枪，并将速率设置为 1.000

![](img/636976_1_En_8_Fig4_HTML.jpg)

A 3D modeling software interface showing a tortoise shell texture being edited. The interface includes a material panel labeled "tortoise_material" with a highlighted "Principled BSDF" surface. A dropdown menu displays various texture options, with "Image Texture" selected. The base color is linked to "overall_uv_texture." The tortoise shell is partially visible on the left side of the screen.

图 8-4

创建一个以 `overall_uv_texture` 作为图像纹理的材料并将其应用于网格。（1）转到属性编辑器➤材质选项卡，创建一个新的材质。（2）将表面设置为 Principled BSDF。（3）单击基础颜色以展开菜单，并选择图像纹理。（4）将 `overall_uv_texture` 作为纹理的图像打开

![](img/636976_1_En_8_Fig3_HTML.jpg)

A 3D modeling software interface displaying a tortoise shell texture. The interface includes various tools and settings: 1) a toolbar with options like "Texture Paint" and "Radius" set to 100 px, 2) a vertical tool menu with icons for different functions, 3) a panel showing the "overall_uv_texture" in "Single Image" mode, and 4) a section for brush settings with "Radius" and "Strength" values. The tortoise shell texture is visible at the bottom, with detailed patterns.

图 8-3

配置投影绘画的克隆笔刷映射（1）在视图中切换到纹理绘画模式。（2）在工具栏中单击克隆笔刷按钮以选择它。（3）单击顶部图像菜单以展开它；在模式下拉菜单中，选择单图像，并将 `overall_uv_texture` 作为图像打开（这是将要绘制到上面的画布）。在下拉菜单中，选择 `overall_uv`，然后选择 Closest 进行插值。（4）在属性栏（N 键）➤工具选项卡下，勾选“从绘画槽克隆”复选框；然后，对于源克隆图像和源克隆 UV 图，选择与从匹配视图投影的 UV 配对的参考照片

## 设计投影绘画助手扩展

现在你已经通过实验自己的网格或样本乌龟网格熟悉了投影绘画，是时候转换思路，思考如何使用 Blender Python API 设计一个可以简化此过程的扩展了。

### 扩展结构设计

在直接编写代码之前，我想暂停一下，向你展示我是如何处理插件设计的——通过分析手动工作流程，隔离适合自动化的任务，将这些任务转换为操作符，然后将操作符组装成插件。

#### 将任务划分为逻辑分组

回想一下，手动工作流程包括以下步骤——标记接缝并展开网格，从每个照片的视图投影展开，编辑 UV 以匹配，并从每个视图投影绘画。我们假设用户将自行标记接缝，并专注于展开和绘画的过程部分。我们将对性质相似的剩余任务进行分组，例如，将所有绘画任务放在一个组中，潜在的操作符将开始成形。采用这种策略，我们最终得到以下三个组：

1.  UV 映射任务组：整体展开，从前视图展开，从侧视图展开。

2.  UV 编辑组：编辑前视图 UV 以匹配前视图照片，编辑侧视图 UV 以匹配侧视图照片。

3.  绘画组：从前视图和侧视图进行投影绘画。

#### 评估哪些任务组适合自动化

你已经掌握了从第 7 章自动化的 UV 映射任务，所以我们正在朝着实现第一个组的目标迈进。除了在展开之前需要调整视口视图之外，“从视图展开”任务与其他任务类似。我将在本章后面向你展示如何进行。

由于 UV 编辑任务需要计算机视觉技术来识别照片中的特征及其位置和边界，因此它们难以自动化，我们可能无法达到所需的 UV 和照片对齐的精度，我们将让用户手动编辑 UV。然而，作为妥协，我们可以添加一些有用的功能，例如，在 UV 编辑器中自动显示与展开视图相对应的参考照片，如图 8-2 所示，这样用户就可以在插件展开 UV 后立即开始对齐 UV。

正如你在前面的部分中看到的那样，在开始投影绘画之前需要配置很多设置，例如在网格上设置材质和纹理，设置要绘画的目标纹理，选择克隆源图像和 UV，等等——如果插件可以处理这些设置，那么你只需要按几个按钮就可以开始绘画，这将非常方便。因此，我们将专注于实现绘画任务作为辅助工具，在绘画开始之前为你配置所有必需的设置。

#### 将任务制定为操作符

由于一次展开和编辑一组 UV 是有意义的，因此每个展开任务都应该实现为其自己的操作符。以这种方式组织操作符也允许用户通过调用其中一个操作符独立重置一组 UV，而不会影响已经编辑的其他 UV。

由于不同参考照片覆盖的视图之间几乎总是存在一些重叠——例如，面部的前视图和侧视图都可以看到额头——用户自然会在每次进行几笔的同时，在视图之间来回切换，并混合结果。用户需要不时检查在一个视图中放置的笔触在另一个视图中看起来如何。因此，从每个视图进行绘画作为自己的操作符是有意义的。由于许多模型具有横向对称性，使用 Suzanne 的方向（内置的猴子网格），我们假设网格将在左右视图之间镜像。考虑到这一点，有一个操作符可以方便地将视图从模型的一侧翻转到另一侧将是有用的。通过这种责任划分，我们最终得到如图 8-7 所示的设计五个操作符。

![](img/636976_1_En_8_Fig7_HTML.jpg)

流程图说明了 UV 映射和投影绘画的三步过程。第一步涉及使用特定操作符展开整体 UV 和前视图和侧视图的 UV。第二步需要编辑前视图和侧视图的 UV 以匹配参考照片，用户手动编辑。第三步涉及从前视图、侧视图和对面视图进行投影绘画，直到满意为止。每个步骤都包括执行特定操作符命令。

图 8-7

将投影绘画任务制定为操作符

##### 使用操作符的 `poll` 方法强制先决条件

你可以将图 8-7 中每个操作符组所做的工作视为其后组的先决条件。例如，你只能在从视图中展开网格之后从视图中进行绘制。你可以在操作符的 `poll` 方法中检查这些先决条件，如果未满足则禁用它。例如，你可以在 `BUTTON_OT_unwrap_overall` 操作符的 `poll` 方法中检查是否已选择了一个有效的网格，如果没有则返回 `False` 以通知 Blender 禁用操作符并使其按钮变灰。这种策略将防止操作符尝试展开不存在网格的错误，并向用户传达某些阻止操作符运行的因素，在使用之前需要解决。

### 扩展用户界面设计

在规划了附加组件的操作符后，让我们花点时间思考如何布局用于访问它们的 UI 组件。我们需要为每个操作符提供一个菜单条目或按钮，并为用户输入提供各种 `bpy.props` 属性类型实例。我们还需要一个滴管工具来选择视口中的网格进行展开。我们将决定哪些操作符参数应该是用户可配置的，并回顾将输入小部件和操作符添加到 UI 面板作为按钮的代码。

#### 决定哪些参数允许用户自定义

由于我们试图自动化的每个任务都有许多选项，而且它们无法全部放入 UI 面板，我们需要决定哪些保留，哪些删除——太多的选项会使附加组件变得繁琐或难以使用，而太少的选项会限制附加组件有用的场景类型。对于展开，我决定让用户指定迭代次数以最小化拉伸（UVs➤最小化拉伸或 Ctrl-V 在 UV 编辑器中），侧视图的方向（LEFT 或 RIGHT），以及要展开的三组 UV 的名称，如图 8-8 所示。

允许用户指定 UV 映射的名称是可选的，你可以使用更简单的设计；然而，它确实提供了一些优势——例如，用户可以防止默认名称与其他他们正在编辑的 UV 映射名称冲突，并确保名称与它们使用的约定一致。通过将默认名称指定为 `StringProperty` 实例的默认值，当附加组件加载时，它们将显示在文本框中，如图 8-8 所示，这也向用户传达了默认名称是什么。

假设在 Blender 中，“front”与主视图（数字键盘 1）对齐，那么“side”可以指左（Ctrl-数字键盘 3）或右（数字键盘 3）。由于不清楚是哪一个，我们将要求用户通过图 8-8 中的“Side Dir”下拉菜单显式选择方向，该下拉菜单实现为一个 `bpy.props.EnumProperty` 实例，我们在第 2 章节中见过。

![](img/636976_1_En_8_Fig8_HTML.jpg)

该图像显示了一个标题为“投影绘制辅助工具”的用户界面面板。它包括选择网格对象、前视图和侧参考图像以及设置侧方向为“LEFT”的选项。有一个“最小化拉伸迭代次数”字段设置为 10。UV 设置包括“overall_uv”、“front_uv”和“side_uv”。底部的按钮允许在不同的 UV 上进行展开和投影绘制。

图 8-8

投影绘制辅助工具扩展的用户界面。注意，由于它们的 `poll` 方法检测到没有选择网格，因此三个展开按钮变灰。由于没有展开 UV，因此三个投影绘制按钮也变灰。

#### 创建用于在 3D 视口中选择网格的滴管工具

要创建一个用于在视口中选择网格对象的控件，我们将使用 `bpy.props.PointerProperty` 实例（见列表 8-1）创建一个滴管工具，其中包含场景中对象（如我们在第 6 章节中看到的）的下拉列表。

def init_scene_vars():

bpy.types.Scene.select_mesh = bpy.props.PointerProperty(

name="Mesh to Unwrap",

type=bpy.types.Object,

poll=poll_select_mesh_filter)

列表 8-1

使用具有自定义 `poll` 函数的 `PointerProperty` 实例创建一个网格选择滴管工具，该工具还提供下拉列表（见 `/Ch8/extension/projection_painting_helpe_4.2(4.3)r/__init__.py`）。

`PointerProperty` 实例默认允许你选择任何类型的对象。由于我们希望用户选择一个网格进行展开，我们希望只允许网格——我们可以通过创建一个自定义 `poll` 函数（见列表 8-2）并将其分配给 `PointerProperty` 实例的 `poll` 参数来实现。

```python
def poll_select_mesh_filter(self, object):
    return object.type == 'MESH'
```

列表 8-2

自定义 `poll` 函数，检查传入的对象是否为网格（见 `/Ch8/extension/projection_painting_helpe_4.2(4.3)r/__init__.py`）。

#### 将输入小部件添加到 UI 面板

除了 `PointerProperty` 之外，我们还使用三种 `bpy.props` 类型来收集投影绘制辅助工具 UI 面板的输入：一个 `EnumProperty` 用于侧方向（Side Dir）下拉列表，一个 `IntProperty` 用于最小化拉伸迭代次数滑块，以及三个 `StringProperty` 实例用于输入 UV 映射名称。请回顾第 2、5 和 6 章节以获取有关如何使用这些 `bpy.props` 类型创建小部件的详细说明。

#### 将操作符添加到 UI 面板作为按钮

你可以使用以下语法将任何操作符作为按钮添加到 `bpy.types.Panel`：

```python
<sub-layout>.operator(<operator.bl_idname>, ↩︎
    text=<button_text>, ↩︎
    icon=<icon_type>)
```

`<sub-layout>` 是任何类型为 `bpy.types.UILayout` 的 UI 元素，如我们在第 2 章节中使用的框、行和列。默认情况下，操作符的 `bl_idname` 显示在按钮上，可以可选地替换为 `text` 参数。你可以通过可选的 `icon` 参数向按钮添加图标——要查看指定 `icon` 类型的所有 `Enum` 值列表，请参阅第 2 章节。

例如，我使用了以下代码行将 `BUTTON_OT_unwrap_overall` 操作符添加到投影绘制辅助工具扩展的 UI 面板 `PROJECTION_PAINTING_HELPER_PT_PANEL`，带有 UV 图标和文本“展开整体 UV”，如图 8-8 所示。

```python
box0.operator("button.unwrap_overall", ↩︎
    text="展开整体 UV", icon='UV')
```

图 8-8 中显示的所有其他按钮都以类似的方式添加到面板中。

### 创建展开所选网格的操作符

回想一下，在第 7 章节中，我们实现了 `unwrap_model` 函数（见列表 7-13），用于展开给定的网格并将其应用于 UV 网格纹理以在视口中预览。我们将重用此函数来实现 `BUTTON_OT_unwrap_overall`（见列表 8-6）操作符，并对我们在 UV 编辑器中设置要显示的图像的方式做一些修改。

#### 设置在（所有打开的）UV 编辑器中显示的图像

当一个网格在属性编辑器➤数据选项卡➤UV 映射下有多个未展开的 UV 时，您必须做出两个“活动”选择：第一个是活动 UV 映射索引，这是列表中突出显示的 UV 映射，第二个是活动渲染，这是带有“相机”图标开启的 UV 映射，如图 8-9 所示。这两个选择相互独立，这意味着您可以将它们设置为不同的 UV 映射。

活动 UV 映射索引告诉 Blender 在任何打开的 UV 编辑器中显示哪个 UV 映射（如果有多个 UV 编辑器打开，则所有编辑器都显示相同的 UV 映射）。活动渲染控制用于 3D 视口对象材质预览的 UV 映射。

为了投影绘画的目的，一旦我们将活动 UV 映射索引设置为相关视图的 UV，我们希望在任何 UV 编辑器下的 UV 下方显示相应的参考照片。当我们绘画时，我们希望将活动 UV 映射索引设置为 `overall_uv`，并将 UV 编辑器中的图像设置为 `overall_uv_texture`（我们正在绘画的纹理）。

列表 8-3 中的 `set_image_in_uv_editors` 函数接受一个给定的图像数据块，并将其设置为所有打开的 UV 编辑器中显示的图像。如果没有打开 UV 编辑器，`set_image_in_uv_editors` 将分割屏幕以打开一个，并将给定的图像设置为新打开的 UV 编辑器的图像。

```python
def set_image_in_uv_editors(context, image):
    override = context.copy()
    found_uv_editor = False
    for area in context.screen.areas:
        if area.type=='IMAGE_EDITOR' and area.ui_type=='UV':
            for space in area.spaces:
                if space.type=='IMAGE_EDITOR':
                    space.image = image
                    space.uv_editor.use_live_unwrap = True
                    space.uv_editor.show_stretch = True
                    found_uv_editor = True
            override['area'] = area
            for region in override['area'].regions:
                if region.type=='WINDOW':
                    override['region'] = region
                    break
            with bpy.context.temp_override(**override):
                bpy.ops.image.view_all(fit_view=True)
    if not found_uv_editor:
        uv_editor_area = split_screen_area(context, ↩︎
            'VERTICAL', 0.5, 'IMAGE_EDITOR', 'UV', False)
        override['area'] = uv_editor_area
        for s in uv_editor_area.spaces:
            if s.type=='IMAGE_EDITOR':
                s.image = image
                s.uv_editor.use_live_unwrap = True
                s.uv_editor.show_stretch = True
                break
        for region in override['area'].regions:
            if region.type=='WINDOW':
                override['region'] = region
                break
        with bpy.context.temp_override(**override):
            bpy.ops.image.view_all(fit_view=True)
```

列表 8-3

在所有打开的 UV 编辑器中设置给定图像为显示图像（或如果没有打开，则分割屏幕以打开一个）(见 `/Ch8/extension/projection_painting_helper_4.2(4.3)/unwrap_model.py`)。

从第 7 章节回顾，我们可以通过 `area.type=='IMAGE_EDITOR'` 和 `area.ui_type=='UV'` 来识别传递的上下文下的 UV 编辑器。该区域下类型为 `'IMAGE_EDITOR'` 的空间 `s` 是包含 UV 编辑器的空间（`s.uv_editor`）。我们可以通过 `s.image` 改变 UV 编辑器显示的图像（注意图像存储在空间 `s` 本身，而不是 `s.uv_editor` 下）。我们还可以通过 `s.uv_editor` 设置某些 UV 编辑器选项，例如 UV➤Live Unwrap（`s.uv_editor.use_live_unwrap`）和 Overlays➤UV Stretch（`s.uv_editor.show_stretch`）。

由于我们希望用户能够方便地直接编辑 UV 以匹配底下的参考照片，因此当我们在 UV 编辑器中设置要显示的图像时，图像也会自动缩放以适应每个编辑器的范围。因此，每次我们找到 UV 编辑器并设置其图像时，我们也会基于该编辑器编辑传递的上下文的副本，这样我们就可以使用它来调用 `bpy.ops.image.view_all(fit_view=True)` 并将图像缩放到适应该编辑器。

![img/636976_1_En_8_Fig9_HTML.jpg](img/636976_1_En_8_Fig9_HTML.jpg)

该图像显示了一个 3D 建模应用程序中管理 UV 映射的软件界面。面板列出了四个 UV 映射：“UVMap”、“front_uv”、“overall_uv”和“side_uv”，其中“side_uv”突出显示。右侧有添加和删除映射的图标。界面包括左侧的工具栏，其中包含各种工具图标。

Figure 8-9

在属性编辑器➤数据选项卡➤UV 映射下设置活动 UV 映射索引和活动渲染。在此示例中，活动 UV 映射索引设置为 `side_uv`，而活动渲染设置为 `front_uv`。

### 修改 `unwrap_model` 在 UV 编辑器中设置图像的方式

在实现 `set_image_in_uv_editors`（列表 8-3）之后，我们现在将使用它来自定义第 7 章节中的 `unwrap_model`，以便我们可以重用它来创建一个操作符。列表 7-13 中的 `unwrap_model` 的最后一段在列表 8-4 中重现，其中修改的内容用粗体标出。

```python
uv_grid = None

if bpy.data.images.find(image_block_name) < 0 or ↩︎
not bpy.data.images[image_block_name].has_data:
    uv_grid, _ = create_image_data_block(context, ↩︎
    image_block_name, image_type='UV_GRID', ↩︎
    color=(0, 0, 0, 1), image_filepath='', ↩︎
    display_image=False)
else:
    uv_grid = bpy.data.images[image_block_name]

set_image_in_uv_editors(context, uv_grid)
create_material(obj, model_name + "_material", uv_grid)
bpy.ops.object.material_slot_assign()
config_viewport_materials(context)

viewport_context_override, override_successful = ↩︎
get_context_override(context, 'VIEW_3D', 'WINDOW')
if override_successful:
    with bpy.context.temp_override( ↩︎
    viewport_context_override):
        bpy.ops.view3d.view_selected(use_all_regions=False)
```

**Listing 8-4**

`unwrap_model` 的摘录，其中我们修改了在 UV 编辑器中显示图像的方式，并调整了视口中选定网格的视图（见 `/Ch8/extension/projection_painting_helper_4.2(4.3)/unwrap_model.py`）。

我们在调用 `create_image_data_block`（列表 7-10）时传递 `display_image=False`，因此它不再处理 UV 编辑器中的图像显示。相反，我们调用 `set_image_in_uv_editors`（列表 8-3）来完成此操作。在 `unwrap_model` 的末尾，我们使用上下文覆盖调用 `bpy.ops.view3d.view_selected`（就像从视口一样），以便在视口中对当前选定的对象进行视图框定（在这种情况下，是刚刚展开的对象）。

### 向 `apply_all_modifiers` 添加运行时异常处理

从第 7 章节回顾，通常，我们应该在展开 UV 之前应用任何更改几何形状的修改器。为此，我们实现了 `apply_all_modifiers` 函数（列表 7-1），它工作得很好，除了当修改器无法应用时（例如，设置级别为 0 的 Sub surf 修改器）的情况。在这种情况下调用 `bpy.ops.object.modifier_apply` 将导致 `RuntimeError`。在列表 8-5 中，我们通过 `try`/`except` 块捕获 `RuntimeError`，然后跳过修改器并继续。

```python
for m in obj_to_apply_modifier.modifiers:
    try:
        bpy.ops.object.modifier_apply(modifier=m.name)
    except RuntimeError:
        continue
```

**Listing 8-5**

`apply_all_modifiers`（列表 [7-1]）的摘录，其中我们为无法应用的修改器添加了运行时异常处理（见 `/Ch8/extension/projection_painting_helper_4.2(4.3)/apply_modifiers.py`）。

> **注意**
>
> 某些修改器在几何级别上更改对象。如果在展开 UV 之前不应用它们，生成的 UV 可能无法准确反映修改器引入的网格更改。例如，如果在使用展开之前不应用 Solidify 修改器，UV 可能不会考虑到它为网格添加的额外厚度。

### 实现 `BUTTON_OT_unwrap_overall` 运算符

在准备好对 `apply_all_modifiers` 和 `unwrap_model` 的修改后，我们可以将这两个函数组合起来创建一个解包 UV 的运算符，如列表 8-6 所示。

```python
class BUTTON_OT_unwrap_overall(Operator):
    bl_idname = "button.unwrap_overall"
    bl_label = "Unwrap Overall UV"
    """为选定的网格解包整体 UV"""

    def execute(self, context):
        apply_all_modifiers(context, context.scene.select_mesh)
        unwrap_model(context,
        context.scene.select_mesh.name,
        context.scene.uv_min_stretch_iterations,
        context.scene.uv_name_overall,
        context.scene.uv_name_overall+"_texture")
        self.report({'INFO'},
        "投影绘制助手：网格整体 UV 已解包.")
        return {'FINISHED'}

    @classmethod
    def poll(cls, context):
        return True if context.scene.select_mesh else False
```

**列表 8-6**

实现解包整体 UV 的运算符（见 `/Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py`）。

首先，我们调用`apply_all_modifiers`（列表 8-5），对使用滴管工具选定的网格`context.scene.select_mesh`应用其堆栈上的所有修改器。然后，我们使用选定的网格的名称、从整数滑块中获取的 UV 拉伸迭代次数以及用户输入的整体 UV 名称调用`unwrap_model`（列表 8-4）。请注意，我们重写了`BUTTON_OT_unwrap_overall`的`poll`方法，使其在滴管工具选定的网格有效时返回`True`，否则返回`False`。

在`poll`方法上面的`@classmethod`行是必需的，因为它告诉 Python 在幕后调用`classmethod(poll)`——这使`poll`成为一个与类本身相关联的方法，而不是与单个实例相关联。类类型作为第一个参数传递，而不是`self`。

提示

列表 8-6 中的`@<function>`机制在 Python 中称为*装饰器*。当你将其放置在另一个函数定义（我们称之为`function1`）的上方时，它告诉 Python 在调用`function1`时调用`<function>(function1)`而不是`function1`。

### 通过“从视图投影”制作解包选定网格的运算符

接下来，你将实现两个运算符，分别用于从前视图和侧面（左侧或右侧）视图投影解包选定的网格。

#### 在函数中实现从视图解包运算符的核心功能

由于两个从视图解包运算符将具有几乎相同的功能，你将委托解包到函数`unwrap_by_projecting_from_view`（列表 8-7），然后从两个运算符中的每一个调用此函数，并传递相应的视图作为参数。

```python
def unwrap_by_projecting_from_view(context, 

obj_to_unwrap_name, view, uv_map_name, 

image_block_name):

    if bpy.data.objects.find(obj_to_unwrap_name) < 0:

        return False

    obj_to_unwrap = bpy.data.objects[obj_to_unwrap_name]

    if obj_to_unwrap.type != 'MESH':

        return False

    obj_mesh = obj_to_unwrap.data

    if not obj_mesh:

        return False

    if len(uv_map_name) < 1:

        uv_map_name = "uv_map"

    uv_map_index = obj_mesh.uv_layers.find(uv_map_name)

    if uv_map_index < 0:

        obj_mesh.uv_layers.new(name=uv_map_name)

        uv_map_index = obj_mesh.uv_layers.find(uv_map_name)

    uv_map = obj_mesh.uv_layers[uv_map_name]

    uv_map.active_render = True

    obj_mesh.uv_layers.active_index = uv_map_index

    apply_all_modifiers(context, obj_to_unwrap)

    override, co_successful = get_context_override( 

        context, 'VIEW_3D', 'WINDOW')

    if co_successful:

        with bpy.context.temp_override(**override):

            bpy.ops.object.mode_set(mode='EDIT')

    override, co_successful = get_context_override( 

        context, 'VIEW_3D', 'WINDOW')

    if co_successful:

        with bpy.context.temp_override(**override):

            bpy.ops.mesh.select_all(action='SELECT')

            bpy.ops.view3d.view_selected(use_all_regions=False)

    override, co_successful = get_context_override( 

        context, 'VIEW_3D', 'WINDOW')

    if co_successful:

        with bpy.context.temp_override(**override):

            bpy.ops.view3d.view_axis(type=view, 

                align_active=False)

    for a in context.window.screen.areas:

        if a.type=='VIEW_3D':

            for s in a.spaces:

                if s.type=='VIEW_3D':

                    s.region_3d.update()

    override, co_successful = get_context_override( 

        context, 'VIEW_3D', 'WINDOW')

    if co_successful:

        with bpy.context.temp_override(**override):

            bpy.ops.uv.project_from_view( 

                (camera_bounds=False, correct_aspect=True, 

                scale_to_bounds=False)

    override, co_successful = get_context_override( 

        context, 'VIEW_3D', 'WINDOW')

    if co_successful:

        with bpy.context.temp_override(**override):

            bpy.ops.uv.select_all(action='SELECT')

    uv_grid = None

    if bpy.data.images.find(image_block_name) < 0 or 

        not bpy.data.images[image_block_name].has_data:

        uv_grid, _ = create_image_data_block(context, 

            image_block_name, image_type='UV_GRID', 

            color=(0, 0, 0, 1), image_filepath='', 

            display_image=False)

    else:

        uv_grid = bpy.data.images[image_block_name]

    set_image_in_uv_editors(context, uv_grid)

    bpy.ops.object.material_slot_assign()

    config_viewport_materials(context)

    return True
```

列表 8-7

通过“从视图投影”解包给定的网格（见`/Ch8/extension/projection_painting_helper_4.2(4.3)/unwrap_by_project_from_view.py`）

`unwrap_by_projecting_from_view`有五个参数——上下文、要解包的对象的名称、视图、要解包到的 UV 图名称以及要在 UV 编辑器下显示的图像块名称。

函数首先检查要解包的对象是否存在，并且是一个具有有效数据的网格对象。如果是这样，它将继续根据给定的 UV 图名称查找 UV 图索引，这是我们将要解包到的 UV 槽。如果没有找到，将创建一个具有该名称的新槽。回想一下，UV 图索引是属性编辑器下属性表➤数据选项卡➤UV 图列表中的索引。请注意，如果给定的 UV 图名称是空字符串，则函数将其默认为“uv_map”。

接下来，你将通过 `obj_mesh.uv_layers[uv_map_name]` 获取 UV 映射本身的引用，而不是其槽索引，通过这个引用你可以将映射的 Active Render 设置为 `True`（这相当于在属性编辑器下的“相机”图标切换打开，路径为：属性编辑器 ➤ 数据选项卡 ➤ UV 映射）。你还可以通过 `obj_mesh.uv_layers.active_index = uv_map_index` 将此 UV 映射设置为当前活动状态，这样它将成为下一个展开的目标槽（这和在属性编辑器下的数据选项卡 ➤ UV 映射中高亮显示相同）。然后，你将调用 `apply_all_modifiers`（列表 7-1 和 8-5）来应用 `obj_to_unwrap` 栈上的修饰符。

配置 UV 槽后，通过上下文覆盖将对象切换到编辑模式，就像从视口切换一样；然后，在模式切换完成后，选择所有内容并调整视图以框架所选内容（`bpy.ops.view3d.view_selected`），使用单独的覆盖。之后，你将调用 `bpy.ops.view3d.view_axis(type=view, align_active=False)` 将视口设置为正确的视图，为展开做准备。对于我们的投影绘制目的，`view` 将是 `'FRONT'`、`'LEFT'` 或 `'RIGHT'`。请注意，你必须通过以下代码块强制视口更新，以便视图更改生效，其中你遍历传入上下文下的嵌套屏幕层次结构，定位视口下的空间 `s`，并调用 `s.region_3d.update()`。

现在，你可以通过调用 `bpy.ops.uv.project_from_view` 并使用上下文覆盖（就像从视口一样）来通过“从视图投影”展开。然后，你调用 `bpy.ops.uv.select_all(action='SELECT')` 以便 UV 被选中并准备好编辑。

展开之后，你将查找传入的图像块并调用 `set_image_in_uv_editors`（列表 8-3）以在 UV 编辑器中显示它。在不久的将来创建的两个从视图展开操作员中，图像块将是与你要投影展开的视图相对应的参考照片。如果参考照片不存在，将创建 UV 网格图像作为后备。在返回之前，你将确保材质已分配，视口配置为材质预览（`config_viewport_materials`，列表 7-12）。

### 实现从视图展开操作员

在 `unwrap_by_projecting_from_view`（列表 8-7）中实现了从给定视图展开的核心功能后，你现在可以创建两个操作员来从前面和侧面视图展开，只需通过调用列表 8-7 并使用相应的视图即可。我们将查看如何在列表 8-8 中创建从前面展开的操作员，然后修改它以创建其他操作员。

```python
class BUTTON_OT_unwrap_front(Operator):
    bl_idname = "button.unwrap_front"
    bl_label = "Unwrap Front UV"
    """从前面视图展开所选网格的 UV"""

    def execute(self, context):
        if len(context.scene.uv_name_front) < 1:
            context.scene.uv_name_front = "front_uv"
        front_empty = context.scene.image_empties[front_empty_name]
        front_image_name = front_empty.data.name if front_empty and front_empty.data else context.scene.uv_name_front+"_texture"
        unwrap_by_projecting_from_view(context, context.scene.select_mesh.name, 'FRONT', context.scene.uv_name_front, front_image_name)
        self.report({'INFO'}, "投影绘制助手：面网格前面 UV 已展开。")
        return {'FINISHED'}

    @classmethod
    def poll(cls, context):
        return True if context.scene.select_mesh else False
```

Listing 8-8

创建一个从前面视图展开的操作员（见 `/Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py`）

在下一节中，我们将调用 `load_image_empty`（列表 6-3）来实现用户加载参考照片的操作员，然后使用场景变量来跟踪它们，这样我们就可以简单地查找前面视图图像空（包含前面参考照片），并调用 `unwrap_by_projecting_from_view`（列表 8-7）与它一起。我们还在这里覆盖了 `poll` 方法，以便 `BUTTON_OT_unwrap_front` 仅在用户选定的网格有效时启用。图 8-10 显示了调用 `BUTTON_OT_unwrap_front` 从前面视图展开示例 tortoise shell 网格的示例。

要创建 `BUTTON_OT_unwrap_side` 操作员，你将修改列表 8-8 以查找侧面图像空。对于 `view` 参数，你传递用户通过“侧向方向”下拉菜单 `context.scene.uv_name_side` 选定的值。

```python
side_empty = context.scene.image_empties[side_empty_name]
side_image_name = side_empty.data.name if side_empty and side_empty.data else context.scene.uv_name_side+"_texture"
unwrap_by_projecting_from_view(context, context.scene.select_mesh.name, context.scene.side_dir, context.scene.uv_name_side, side_image_name)
```

![](img/636976_1_En_8_Fig10_HTML.jpg)

展示将 3D 模型应用于乌龟过程的三个部分图像。第一部分（1）显示计算机屏幕上黄色的壳体数字 3D 模型。第二部分（2）显示乌龟背部有橙色覆盖层的壳体设计。第三部分（3）展示了乌龟，其背部有更详细和贴合的橙色 3D 壳体覆盖层，表示最终设计应用。

图 8-10

（1）从下载源中获取的乌龟壳体网格（2）通过 U 键 ➤ 从视图投影在前视图中展开（Ctrl-Numpad 1）。（3）编辑前面 UV 以匹配参考照片

### 创建打开参考照片的操作符

为了提供用户导入参考照片的手段，您将使用 `load_image_empty`（见列表 6-3）来实现两个操作符——一个用于创建前视图空白（列表 8-9 中的 `IMPORT_OT_open_front_ref`）和一个用于创建侧面空白。

```python
class IMPORT_OT_open_front_ref(Operator, ImportHelper):
    bl_idname = "import.open_front_ref"
    bl_label = "打开前参考图像"
    """加载前参考图像文件。"""

    def execute(self, context):
        empty_loc = context.scene.select_mesh.location if context.scene.select_mesh else (0,0,0)
        if bpy.data.objects.find(front_empty_name) >= 0:
            bpy.data.objects.remove(bpy.data.objects[front_empty_name])
        load_image_empty(context, front_empty_name, self.filepath, empty_loc, [90,0,0], 'DEFAULT', 'DOUBLE_SIDED', 1.0)
        context.scene.image_empties[front_empty_name] = bpy.data.objects[front_empty_name]
```

context.scene.uv_name_overall)

uv_front_index = get_uv_map_index( ↩︎

context.scene.select_mesh, ↩︎

context.scene.uv_name_front)

uv_side_index = get_uv_map_index( ↩︎

context.scene.select_mesh, ↩︎

context.scene.uv_name_side)

if view == 'FRONT':

uv_index = uv_front_index

else:

uv_index = uv_side_index

bpy.ops.paint.texture_paint_toggle()

bpy.ops.paint.clone()

brush = bpy.context.scene.tool_settings.image_paint.clone

brush.image = context.scene.image_empties[front_empty_name].data if view == 'FRONT' else context.scene.image_empties[side_empty_name].data

brush.mask_image = context.scene.image_empties[front_empty_name].data if view == 'FRONT' else context.scene.image_empties[side_empty_name].data

brush.uv_layer = context.scene.uv_name_overall

brush.mask_uv_layer = context.scene.uv_name_overall

bpy.context.scene.tool_settings.image_paint.canvas = context.scene.select_mesh.data.uv_layers.active

列表 8-13

配置投影绘画设置（见 /Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py）

```

该函数首先将渲染引擎设置为 `CYCLES`，然后调用 `make_mesh_active_selected` 来确保正确的网格处于活动状态。接下来，它使用 `get_context_override` 获取一个上下文覆盖，以便在 `VIEW_3D` 区域中调用 `view_axis` 操作符来设置视图方向。然后，它获取整体、正面和侧面 UV 映射的索引，并根据当前视图选择相应的 UV 索引。之后，它切换到纹理绘制模式并激活克隆工具。最后，它配置克隆画笔，将其图像和遮罩图像设置为相应的图像空白，并设置其 UV 层和遮罩 UV 层为整体 UV 映射。画布被设置为所选网格的活动 UV 层。

#### 创建投影绘画操作符

现在，您已经准备好创建投影绘画操作符本身了。该操作符将调用 `ready_for_projection_painting` 来检查先决条件，如果满足，则调用 `setup_for_projection_painting` 来配置设置，最后执行投影绘画。

```

class PAINT_OT_projection_painting(bpy.types.Operator):

bl_idname = "paint.projection_painting"

bl_label = "Projection Painting"

bl_description = "Perform projection painting from the current view"

bl_options = {'REGISTER', 'UNDO'}

view: bpy.props.EnumProperty(

name="View",

description="The view to project from",

items=[

('FRONT', "Front", "Project from the front view"),

('SIDE', "Side", "Project from the side view"),

],

default='FRONT',

)

@classmethod

def poll(cls, context):

return ready_for_projection_painting(context, cls.view)

def execute(self, context):

setup_for_projection_painting(context, self.view)

return {'FINISHED'}

列表 8-14

投影绘画操作符（见 /Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py）

```

该操作符定义了一个 `view` 属性，用于指定投影的视图。`poll` 类方法调用 `ready_for_projection_painting` 来检查操作符是否可用。`execute` 方法调用 `setup_for_projection_painting` 来配置设置，然后返回 `{'FINISHED'}`。

### 总结

在本节中，您创建了投影绘画助手的扩展。您首先创建了用于展开网格和加载参考照片的操作符。然后，您创建了用于检查投影绘画先决条件、配置投影绘画设置以及执行投影绘画的操作符。最后，您将所有操作符和属性注册到 Blender 中。现在，您可以在 Blender 中使用投影绘画助手来简化投影绘画工作流程。

context.scene.uv_name_overall)

context.scene.select_mesh.data.uv_layers.active_index = uv_overall_index

for uv in context.scene.select_mesh.data.uv_layers:
    uv.active_render = False

context.scene.select_mesh.data.uv_layers[context.scene.uv_name_overall].active_render = True

bpy.ops.object.mode_set(mode='TEXTURE_PAINT')

context.scene.tool_settings.image_paint.mode = 'IMAGE'

context.scene.tool_settings.image_paint.use_clone_layer = True

context.scene.tool_settings.image_paint.interpolation = 'CLOSEST'

overall_texture = bpy.data.images[context.scene.uv_name_overall+"_texture"]

context.scene.tool_settings.image_paint.canvas = overall_texture

set_image_in_uv_editors(context, overall_texture)

bpy.ops.paint.brush_select(image_tool='CLONE')

empty_name = front_empty_name if view=='FRONT' else side_empty_name

context.scene.tool_settings.image_paint.clone_image = context.scene.image_empties[empty_name].data

context.scene.tool_settings.image_paint.use_symmetry_y = False if view=='FRONT' else True

context.scene.tool_settings.image_paint.use_symmetry_x = False

context.scene.tool_settings.image_paint.use_symmetry_z = False

uv_proj_name = context.scene.uv_name_front if view=='FRONT' else context.scene.uv_name_side

uv_proj_index = get_uv_map_index(context.scene.select_mesh, uv_proj_name)

bpy.ops.wm.context_set_int(data_path="active_object.data.uv_layer_clone_index", value=uv_proj_index)

context.scene.tool_settings.unified_paint_settings.size = 100

bpy.data.brushes["Clone"].strength = 1.0

bpy.data.brushes['Clone'].blend = 'MIX'

bpy.data.brushes["Clone"].use_accumulate = False

bpy.data.brushes["Clone"].use_alpha = False

bpy.data.brushes["Clone"].stroke_method = 'AIRBRUSH'

bpy.data.brushes["Clone"].rate = 1.0

列表 8-13

配置投影绘画所需的所有设置（见`/Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py`）

我们首先调用 `make_mesh_active_selected`（见列表 8-11）来取消选择所有对象，并使用户选择的网格变为活动状态并选中。然后，我们使用上下文覆盖调用 `bpy.ops.view3d.view_axis`（就像从视口调用一样）来将视口定位到指定的视图，在调用 `get_uv_map_index`（见列表 8-12）来通过名称查找传入的 UV 映射的索引，并将其设置为选中网格的 Active UV Map Index（在属性编辑器 ➤ 数据选项卡 ➤ UV 映射下高亮的槽位）。相同的 UV 槽位也将其 Active Render 开关打开。

接下来，我们将选中的网格切换到纹理绘画模式，并将绘画目标设置为单图像模式，插值方法设置为最近，并将纹理设置为绘制整体纹理（这些步骤相当于在图 8-3（3）中配置设置）。我们还调用 `set_image_in_uv_editors`（见列表 8-3）将 `overall_texture` 设置为在所有打开的 UV 编辑器中显示，并将图像缩放到适合每个编辑器的范围。

现在，我们将选择克隆笔刷。在 Blender 4.2 中，这是通过以下行完成的：

```
bpy.ops.paint.brush_select(image_tool='CLONE')
```

在 Blender 4.3 中，上述对 `bpy.ops.paint.brush_select` 的调用被以下片段替换，其中我们使用上下文覆盖调用 `bpy.ops.wm.tool_set_by_id` 和 `bpy.ops.wm.tool_set_by_brush_type`：

```
override, co_successful = get_context_override(context, 'VIEW_3D', 'WINDOW')
if co_successful:
    with bpy.context.temp_override(**override):
        bpy.ops.wm.tool_set_by_id(name="builtin_brush.Clone")
        bpy.ops.wm.tool_set_by_brush_type(brush_type="CLONE", space_type='VIEW_3D')
```

在下一块代码中，我们通过设置 `clone_image` 为基于给定视图的参考照片来设置克隆笔刷的源映射，如果从侧面绘画，则启用 Y 轴的对称性，并通过以下行设置克隆 UV 映射索引：

```
bpy.ops.wm.context_set_int(data_path="active_object.data.uv_layer_clone_index", value=uv_proj_index)
```

在最后一块代码中，我们将笔刷半径（`unified_paint_settings.size`）设置为 100，并将强度设置为 1.0。我们还设置笔触为混合（`'MIX'`），不累积也不使用 alpha。笔触方法设置为喷枪，速率为 1.0。实际上，这里我们配置了与图 8-5 中显示的相同设置。

### 从不同视图进行投影绘画的操作符

现在，你可以通过使用不同的 `view` 参数调用 `setup_for_projection_painting`（见列表 8-13）来实现所有三个投影绘画操作符（前视图、侧视图、对面视图）。你还可以在所有三个操作符的 `poll` 方法中调用 `ready_for_projection_painting`（见列表 8-10）来检查是否满足绘画的先决条件。在列表 8-14 中，我们将查看前视图投影绘画操作符 `BUTTON_OT_projection_paint_texture_front` 的实现。

```
class BUTTON_OT_projection_paint_texture_front(Operator):
    bl_idname = "button.projection_paint_texture_front"
    bl_label = "投影绘画纹理 - 前视图"
    """使用前视图 UV 和参考照片进行投影绘画纹理"""

    def execute(self, context):
        self.report({'INFO'}, "投影绘画助手：从前视图参考照片进行纹理投影绘画。")
        return {'FINISHED'}

    @classmethod
    def poll(cls, context):
        return ready_for_projection_painting(context, 'FRONT')

    def invoke(self, context, event):
```


setup_for_projection_painting(context, 'FRONT')

return self.execute(context)

列表 8-14

创建一个使用前视图 UV 和前视图参考照片进行投影绘画的操作符（见`/Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py`）

```
要实现 `BUTTON_OT_projection_paint_texture_side`，你只需将 `'FRONT'` 替换为用户在“侧视图方向”下拉菜单中选择的 `context.scene.side_dir`。对于 `BUTTON_OT_projection_paint_texture_oppo_side`，你也将使用 `context.scene.side_dir` 作为其 `poll` 方法的参数，因为它需要相同的 UV 集合。然而，当调用 `setup_for_projection_painting` 时，你将使用 `context.scene.side_dir` 的对面视图（例如，对于 `'RIGHT'`，使用 `'LEFT'`），以确保绘画视图正确，如列表 8-15 中所示。
```

```
@classmethod

def poll(cls, context):

return ready_for_projection_painting(context, ↩︎

context.scene.side_dir)

def invoke(self, context, event):

oppo_dir = 'LEFT' if context.scene.side_dir=='RIGHT' ↩︎

else 'RIGHT'

setup_for_projection_painting(context, oppo_dir)

return self.execute(context)
```

列表 8-15

`BUTTON_OT_projection_paint_texture_oppo_side` 的摘录（见`/Ch8/extension/projection_painting_helper_4.2(4.3)/__init__.py`）


### 完成投影绘画助手扩展的实现

在创建了所有操作符和 UI 小部件之后，要完成扩展的实现，只剩下完成 UI 面板类（`PROJECTION_PAINTING_HELPER_PT_PANEL`）的实现，并创建`init_scene_vars()`函数来将场景变量定义分组在一个地方，创建`del_scene_vars()`来撤销`init_scene_vars()`所做的所有操作，以及 Blender 在扩展安装和卸载期间分别需要的强制性的`register()`和`unregister()`函数。请参阅第 2、4、5 和 6 章以获取有关如何实现这些类和函数的更多详细信息。

## 投影绘画和纹理生成的优势及其适用场景

虽然投影绘画的纹理质量并不总是比手工绘制的好，但在某些场景下，你可以利用它们来加快生产速度或降低成本，通过减少艺术家参与度来获得优势——例如，在可以接受较低细节水平的情况下，如为背景人群进行低多边形模型的纹理处理，这些人群只出现片刻或不会引起太多注意。对于性能关键的应用，如游戏，可以使用较低分辨率的生成纹理来处理不太引人注目的项目，如背景中的项目或低于玩家视线水平的项目，或者不是游戏关键的项目，如非交互式道具。

除了投影绘画之外，一般过程生成的纹理非常适合为游戏增加重玩价值，因为它们可以在玩家每次重新访问关卡时为玩家创造新的视觉兴趣。在目标设备或分发平台的存储空间有限时，推迟纹理生成直到运行时是减少游戏大小的好方法。你还可以利用生成的图像快速为大量类似模型进行纹理处理，如游戏中或模拟中的背景风景植被。

当你想要快速了解某物的外观或快速组合几个渲染来比较它们时——例如，为室内设计可视化组合几个外观或在新游戏的早期阶段快速制作原型——生成纹理可能是一个解决方案。

除了将生成的纹理应用于模型之外，你还可以将它们用作手工绘制的基材，以简化你的工作流程。将投影绘画视为自动化手工绘画会话的开始阶段——纹理的主要区域的基色已经填充，你可以直接跳转到微调细节和添加个人风格。

## 总结

在本章中，你学习了如何使用 Blender 在建模网格时使用的相同参考照片，通过创建从参考照片与展开的 UV 对中创建的克隆画笔映射，在 Blender 中投影绘画纹理。然后，你学习了如何分析这个过程并将其分解为相关的任务块，并评估哪些任务适合自动化——你推断出设置参考图像、从给定视图展开和配置纹理绘画设置是很好的候选者，而将 UV 与底层参考照片对齐则不是，因为这需要计算机视觉技术来识别照片和 UV 中的特征，并将两者转换以匹配，这太复杂且不太可能产生令人满意的结果。

在确定总体设计后，你通过将每个组的核心功能提取到函数中并在几个操作符之间共享来实现投影绘画助手扩展，例如，编写一个函数`unwrap_by_projecting_from_view`（列表 8-7），通过从给定视图投影来展开，然后通过调用此函数来实现从正面和侧面视图展开的两个操作符。你还提炼了配置克隆画笔映射的代码到一个函数中（列表 8-13 中的`setup_for_projection_painting`），并使用它来实现三个操作符——投影绘画正面、侧面和对面视图。

最后但同样重要的是，你学习了投影绘画或过程生成的纹理可以有效地加快工作流程或降低生产成本，当它们用于背景对象或不太引人注目的对象时。它们还可以作为捷径来替换纹理绘画的开始阶段，让你直接跳转到自定义细节。

# 9. 展示和发布你的扩展和脚本

在本章中，你将学习如何将你的 Blender 脚本和插件从代码转换为产品。本章的第一部分，你将学习如何使用 Blender 命令行工具许可和打包扩展。然后，你将通过类似产品的案例研究制定高级营销计划，并分析你的潜在客户群。一旦你决定发布渠道，你将创建产品列表，权衡不同定价和订阅模式的利弊，并为发布后提供支持和建立社区制定计划。

在制定高级产品策略后，本章的第二部分，你将更深入地了解如何利用用户基础来推广插件和创建个人品牌，通过在视频或教程中展示插件和通过推荐信来提高销量。本章的第三和第四部分将向你展示如何利用 Blender Python API 创建营销材料。你将编写脚本函数来自定义视口的显示选项，隐藏干扰，并截图。你还将制作时间流逝演示，使用带有 3D 文本作为字幕的模式操作符来展示你的过程生成算法。最后，你将制作一个变体演示，其中用户使用下箭头键来推进网格生成阶段。

## 运行本章的示例

本书的源代码可在 GitHub 上通过位于 [www.apress.com/979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5) 的产品页面获取。本章的示例有两个版本。第一个版本设计为在文本编辑器中运行。第二个版本作为扩展插件安装。两个版本都包含本章将讨论的 *Barrel PCG Demo* 扩展的相同实现。

### 设置/运行文本编辑器版本

导航到下载的书籍源代码中的 `/Ch9/text_editor` 文件夹。随着你跟随本章，打开内置文本编辑器下脚本工作区中指示的 `*.py` 文件。

### 安装/运行扩展插件版本

转到编辑➤首选项…➤获取扩展，点击右上角的蓝色向下箭头以展开菜单，然后点击 *安装* *从磁盘…*。导航到下载的源代码中的 `Ch9/extension/barrel_pcg_demo/` 文件夹，并选择文件 `barrel_pcg_demo-1.0.0.zip`。将安装并自动启用插件“Barrel PCG Demo”。一旦安装，你可以在 3D 视图端口 *属性* 面板（N 键）➤ *工具* 选项卡中访问该插件。

### 处理从第 3 章导入

本章的脚本从第 3 章导入函数。这些导入已在下载的源代码中为您设置好了。您可以回顾第 4 章以获取有关如何为从文本编辑器运行的脚本和打包扩展设置导入的详细说明。第 7 章描述了通过将脚本复制到您的 Blender 安装中作为模块来设置导入以在文本编辑器中运行的替代方案。

## 从代码到产品

本章的第一部分，您将了解将扩展从代码转换为产品的整体流程。您首先通过许可和打包扩展来为发布做准备，然后选择发布渠道，并通过您最喜欢的插件案例研究和分析您的客户基础来制定高级营销策略。一旦您确定了产品的分发方式，您将创建产品列表，权衡不同定价模式的优缺点，并在发布后制定支持计划。

### 许可

回想一下，在第 2 章的结尾，您在源文件顶部包含了一个 GNU GPLv3 许可块，为插件发布做准备。Blender 基金会的官方说法是，任何调用 Blender API 的 Python 脚本都必须具有与 GNU GPLv3 兼容的许可，如果公开共享。这包括您是免费共享脚本或插件还是以商业方式销售。简而言之，根据 GPL，用户可以自由修改和分发您的脚本或插件，并免费用于任何目的。

如果您有嵌入调用 Blender API 的 Python 脚本的*.blend 文件，上述许可条款也适用。否则，由于*.blend 文件仅包含数据，它们被视为程序输出，因此它们本身是创建它们的 Blender 用户的独家版权。有关脚本、插件和*.blend 文件的更多许可细节，请查看[`www.blender.org/support/faq/`](https://www.blender.org/support/faq/)的常见问题解答部分。

### 打包您的扩展

为了准备扩展包，结构化您的插件的源文件，并创建一个`blender_manifest.toml`文件，其中包含如第 2 章所述的元数据，然后使用 Blender 命令行工具构建扩展包，在终端中输入以下命令：

```
blender --command extension build --source-dir <source_dir> --output-dir <output_dir>
```

例如，在我的 Windows 系统上，为了构建第 8 章的扩展包，我会打开一个命令提示符窗口并 cd 到 Ch8 插件源文件所在的目录，即

```
C:\blender_scripting_with_python_4.2\Ch8\extension\projection_painting_helper_4.2
```

在该目录中包含`__init__.py`、`blender_manifest.toml`和其他由扩展使用的源文件。为了构建扩展包并将 zip 文件输出到当前目录，我会在提示符中输入以下命令：

```
blender --command extension build --source-dir . --output-dir .
```

在构建过程中，命令行工具将检查扩展是否符合 Blender 的要求，例如，其`blender_manifest.toml`文件已正确填写和格式化，标语最长不超过 64 个字符。

如果一切顺利，工具将输出一个扩展的压缩包。在上面的例子中，工具将在当前目录中生成一个名为`projection_painting_helper-2.0.0.zip`的文件，并显示以下消息：

```
building: projection_painting_helper-2.0.0.zip
complete
created: ".\projection_painting_helper-2.0.0.zip", 12450
```

该 zip 文件可以通过编辑 ➤ 首选项… ➤ 获取扩展 ➤ 从磁盘安装…进行安装并测试。您可以在[`docs.blender.org/manual/en/latest/advanced/command_line/extension_arguments.html#command-line-args-extension-build`](https://docs.blender.org/manual/en/latest/advanced/command_line/extension_arguments.html%2523command-line-args-extension-build)的在线 Blender 手册中找到有关 Blender 命令行工具的更多信息。

如果`blender`不是一个有效的命令，您可能需要将 Blender 安装目录（`blender.exe`所在的文件夹）添加到系统中的`PATH`环境变量。如果您安装了多个 Blender 版本，您可以通过将那个版本的 Blender 路径添加到`PATH`变量来控制由`blender`命令调用的 Blender 命令行工具的版本。如果您有多个 Blender 版本安装，您可以通过将那个版本的 Blender 路径添加到`PATH`变量来控制由`blender`命令调用的 Blender 命令行工具的版本。您可以通过将那个版本的 Blender 路径添加到`PATH`变量来控制由`blender`命令调用的 Blender 命令行工具的版本。

请注意，为了确保您的扩展与目标 Blender 版本兼容，您必须使用该 Blender 版本命令行工具构建扩展包。例如，如果您需要您的扩展在 Blender 4.3 中运行，您必须使用 Blender 4.3 的命令行工具构建扩展包，通过将 Blender 4.3 安装目录添加到`PATH`环境变量。这是因为 Blender 命令行工具的版本将决定用于构建您的扩展包的 Blender Python API 版本。除非您确信 Blender Python API 中用于扩展的部分在 Blender 版本之间没有变化，否则总是安全第一。

#### 提交到 Blender 扩展平台

如果您决定将您的扩展提交到 Blender 扩展平台，请使用您的 Blender ID 和密码登录到[`extensions.blender.org/submit/`](https://extensions.blender.org/submit/)并上传上一节中描述的 Blender 命令行工具构建的 zip 文件。您的扩展将被放入扩展审批队列以供审查。

### 决定发布渠道

根据渠道，您可以发布 Python 脚本或 Blender 扩展插件。前者是松散的 Python 源文件 (`*.py` 文件)，它们要么提供一些功能，要么作为模块与函数或类一起使用，这些函数或类可以被其他 Python 代码导入。扩展插件，正如我们在整本书中看到的，是可安装的应用程序，旨在作为 Blender 的插件运行。您可以在自己的网站或像 Blender Market 这样的商业网站上发布付费和免费的脚本或插件。Blender 扩展平台仅接受经过官方审查过程的打包扩展插件，不接受脚本。在任何地方发布的插件和脚本都必须具有与 GNU GPLv3 兼容的许可。

如果您决定在自己的网站上托管免费脚本或插件，一个流行的选择是通过公共 GitHub 仓库直接托管。好处是您可以在一个地方轻松提供维基、文档或常见问题解答。此外，您可以轻松地持续发布更新，并且用户可以轻松查看您的其他项目。这是一种建立代码组合的好方法。

### 您最喜欢的附加组件的营销策略案例研究

在为您自己的附加组件制定营销计划之前，让我们花几分钟时间，对现有产品进行一些迷你案例研究，以激发您的创造力，并大致了解哪些方法有效，哪些无效。选择五个由 Blender 社区其他成员开发的您最喜欢的附加组件。查看每个附加组件的产品页面，并思考以下问题：

1. 您是如何第一次了解到这个附加组件的？（博客、论坛、作者网站、浏览 Blender 市场、社交媒体等）。

2. 您最喜欢的附加组件功能是什么？

3. 附加组件的产品页面或其他促销材料是否以清晰和吸引人的方式传达了您的最喜欢功能？为什么或为什么不？如果不，您能改进它吗？

4. 有什么让您犹豫购买附加组件？

5. 使用了哪些类型的媒体（照片、视频等）来描述附加组件？某些类型的媒体是否比其他类型更有效？

6. 什么影响了您购买附加组件的决定？（价格、评论、作者声誉、推荐信、产品列表的内容和质量、演示附加组件使用的教程、其他地方不可用的特定功能等）。

### 了解您的受众

通常想到的 Blender 扩展的受众是游戏或电影开发者。在本节中，我将尝试描述尽可能多样化的 Blender 用户基础，以便您可以考虑是否还有尚未触及的市场细分。

除了游戏开发者外，许多模拟（即严肃游戏）开发者也使用 3D 内容或依赖编辑 3D 内容的工具，例如用于驾驶模拟的车辆模型。许多研究人员也使用 Blender，既作为可视化工具，也用于在出版物中制作科学或工程渲染。希望为 3D 打印制作自己设计的 DIY 爱好者也使用 Blender，因为它入门成本低。那些没有 3D 打印机的人可以利用 Shapeways 和 Sculpteo 等在线 3D 打印服务，这些服务允许您上传设计，并将打印的模型邮寄给您。因此，任何对 3D 打印感兴趣的个体或公司都可以使用 Blender 创建打印模型，无论他们是否拥有打印模型的硬件。

许多建筑师、景观设计师和室内设计师利用 Blender 进行可视化。一个值得注意的例子是来自巴西的建筑师 Allan Brito，他使用 Blender 渲染设计并传达他的愿景。希望规划小型家庭翻新或装修项目的 DIY 爱好者也可能在 Blender 中这样做。

大学生通常选择 Blender，因为其入门成本低，最明显的是学习 3D 建模和动画的艺术学生。艺术和计算机科学学生可能在 Blender 中学习程序内容生成和生成艺术。计算机科学专业的学生也可能使用 Blender 来学习图形和计算几何等主题。工程学生可能使用 Blender 来为他们的电子、机器人学和车辆项目建模，而数学专业的学生可能使用 Blender 来创建分形和 3D 表面。教授这些主题领域的大学教师同样可能使用 Blender 来制作课程材料。如今，许多 K-12 教育工作者也将 Blender 整合到他们的课堂中，特别是用于教授 2D 和 3D 几何。

您的受众可能是上述一个或多个群体。如果是多个——太好了！您有更多的潜在客户；然而，这也意味着如果您跨越独特的市场细分，您需要考虑针对每个群体进行不同的营销。用户根据产品对他们特别有用的情况做出购买决定，因此您需要为每个群体制定定制的用例。

### 编写产品列表

用一句话总结您的附加组件或脚本做什么，用作列表的标语，并提醒自己产品最重要的卖点是什么。然后，为产品编写一个“电梯演讲”风格的摘要，简短到足以在电梯 ride 期间轻松阅读，但突出产品的独特性和主要功能。想象一下，如果您只有几秒钟的时间来与客户交谈，您会说什么来说服某人购买该产品？

错别字和语法错误会破坏专业感，并毁掉您精心制作的产品页面。记住，在公开之前，始终检查产品列表文本部分的拼写和校对。检查产品页面在桌面和移动浏览器上的外观始终是一个好主意。

#### 静态图像和视频

为产品页面准备一个“标题”图像，带有适当的品牌、标志和水印。研究和注意您选择的特定渠道的格式和布局。例如，如果市场在导入时裁剪照片的下三分之一，请确保那里没有东西。由于网络照片通常有大小限制，请确保您以可以承受调整大小和压缩并仍然看起来专业的分辨率拍摄截图。

在拍摄截图时，请注意光线并选择一种可以最小化干扰并使产品成为焦点的构图。您选择的静态图像应该是自解释的或只需要一句话的标题。如果您的附加组件有更好的视频来解释功能，请考虑上传视频或将视频链接添加到您的产品页面，以配合静态图像。不要被诱惑跳过静态图像或只使用视频。视频需要用户有更高的参与度，因此除非用户已经感兴趣并想了解更多信息，否则通常不会播放。大多数视频都没有索引，因此难以浏览。此外，用户通常没有足够的注意力和时间观看整个视频。因此，如果仅在视频中突出显示产品的功能，则产品功能可能会被忽视。静态图像和视频是相辅相成的，因为图像提供了对附加组件的鸟瞰图，并激发用户点击视频了解更多信息的兴趣。如果网站不允许视频，您可能可以在适当的情况下用动画 GIF 替换简短的视频剪辑。

#### 关键词或标签

将关键词视为您的潜在客户可能用作搜索术语来查找类似您产品的产品。产品属于哪些类别，产品提供哪些关键功能，以及与产品相关的热门词汇或趋势是什么？如果关键词有缩写，请考虑哪些是最普遍接受的（是否应该包含多个？）。

#### 示例结果和应用

对于编辑或生成内容的软件，如材质编辑工具或程序生成附加组件，包括示例结果截图和视频是有意义的，并描述它们有什么用途。考虑您的目标受众，并传达您的附加组件将如何节省他们的时间并简化他们的工作流程。务必突出附加组件相对于类似产品的独特功能或显著改进。

#### 演示视频

虽然照片可以很好地传达一些附加功能的功能，例如展示纹理生成工具的样本结果，但有些附加功能在演示其功能时更容易解释。这类附加功能的一个例子是我个人的最爱之一，一套名为 Loop Tools 的建模工具，它可以帮助你快速操作边和面环。

在视频中演示附加功能或脚本具有额外的优势，可以展示附加功能的易用性和响应速度。这也是总结附加功能有助于哪些场景的绝佳方式。如果你的附加功能使用快捷键，请确保获取 Screencast Keys 扩展程序，该程序可在官方 Blender 扩展平台获得：[`https://extensions.blender.org/add-ons/screencast-keys/`](https://extensions.blender.org/add-ons/screencast-keys/)。Screencast Keys 非常适合录制教程和演示视频，因为它会在你按下它们时自动在屏幕上显示按键和鼠标按钮。该工具还可以自定义以显示最后执行的操作。

请记住，对你来说明显的东西可能对别人来说并不明显。因此，在制作演示时，务必包括用户界面的快速浏览，并解释每个设置（这个按钮是做什么的？）。

#### 手册、常见问题解答和 Wiki

如果你为附加功能制作了演示或教程视频，你可能想放弃书面手册。然而，书面材料具有视频所不具备的优点，例如允许用户轻松搜索和定位菜单名称和快捷键。一些用户更喜欢书面格式而不是视频，因为你可以快速浏览并跳过与他们无关的部分。为了方便用户，你可以将一些最重要或常见的问题整理成常见问题解答，并将其包含在手册或产品页面上。

对于更复杂的附加功能，你可以开始一个 Wiki，让用户为知识库做出贡献，并分享他们使用附加功能完成的工作。你还可以提供有关如何自定义或扩展附加功能的技巧和窍门。

#### 发布后的支持

与所有软件产品一样，另一件需要考虑的事情是在销售后提供支持的程度。提前决定客户应使用哪种（些）联系方式——例如，通过附加功能的论坛帖子、专用电子邮件地址或产品页面上留下的评论？是否应该为不同性质的问题提供不同的沟通方式，如报告错误、获取设置帮助等？

如果你计划在未来发布附加功能的新版本，考虑一下你是否会为购买早期版本的客户提供免费或折扣的新版本访问权限。如果是这样，持续多长时间，以及通过什么渠道（通过电子邮件的下载链接、折扣代码等）？新版本可以意味着许多不同的事情，如新功能、对现有功能的改进或错误修复，以及与新的 Blender 版本兼容等。如果你确实决定提供这种优惠，请记住在产品列表中提及它！

### 定价

附加功能的定价因解决的问题而异。我的座右铭是研究，研究，再研究。类似产品的价格是多少？你的附加功能与现有产品有何不同？它是否更高效地执行相同的任务，是否更容易使用，或者是否提供了更多功能？如果是这样，你可以考虑为你的附加功能设定更高的价格。然而，请记住，价格越高，客户期望的越多。最终，销售附加功能与销售任何其他类型的商业软件没有区别。定价是一种微妙的艺术——正如你可以通过使附加功能更好从而收取更多费用来保持竞争力一样，以略低的价格提供类似的产品也可以吸引客户。如果你有几款相关的附加功能，你可以考虑捆绑它们，并提供比单独购买每个附加功能更优惠的价格。

如果你的附加功能解决了以前从未解决的问题，或者提供了任何现有附加功能中找不到的功能——恭喜你！你有一个革命性的产品。好处是你没有竞争，但坏处是更难确定具有竞争力和盈利能力的价格。考虑一下你的附加功能的潜在受众是谁。例如，如果附加功能自动化了动画任务，就与动画师交谈，如果它解决了建模问题，就与一些建模师聊天。记住，常识仍然适用——你的附加功能解决的问题越困难，或自动化的任务越复杂，潜在的价格就越高。任何独家功能也增加了吸引力。然而，供求关系也是一个因素。附加功能越贵，人们购买的可能性就越低。

#### 充分利用“免费”

即使你决定免费提供附加功能，你仍然可以利用它来建立追随者。如果你从博客或个人网站提供附加功能的下载，你可以要求用户注册免费账户或订阅邮件列表，然后你可以使用它来发送更新或附加功能的新版本可用时的通知。你可以利用相同的渠道宣布未来的产品，并招募志愿者测试附加功能以获取反馈或推荐。

除了订阅之外，你还可以要求用户在显示下载链接之前填写一次性的调查，以了解他们是如何了解你的网站、是什么让他们对附加功能感兴趣，以及他们希望看到哪些其他类型的附加功能，以收集未来项目的想法。或者，你可以实施按需付费模式或要求捐赠以支持未来项目的开发。

#### 付费订阅模式

你可以考虑使用类似“Patreon”的模式，提供多级付费会员资格，用户根据购买级别获得相应的福利。这种模式灵感来源于传统的艺术家驻留项目，艺术家和音乐家通过捐赠者的定期收入流得到支持，这使他们免于谋生的压力，并允许他们更自由地创作。Patreon 就是这样一种平台，它允许你设置艺术家驻留的现代版本，以便你可以从你的追随者那里收集定期捐赠。作为回报，订阅者会从你那里获得内容——订阅级别越高，福利越多。订阅可能还包括一个免费层，用户注册以接收新闻通讯，也许还有一个小奖品，仅作为对兴趣的表示。许多订阅还提供“纯捐赠”层，用户选择仅为了捐赠而支付低月费，而不需要任何回报。

除了提供稳定的收入流外，有订阅者期望定期更新会激励你生产更多内容，并使你保持常规。然而，如果您的创作过程不适合固定的时间表，期望可能会干扰您的创作过程。有时您可能会感到压力，需要推出您尚未准备好的内容，只是为了给订阅者提供新内容。

订阅模式只有在您已经建立声誉的情况下才有效，因为用户是在不知道将获得什么的情况下预先付费的。除非您有一个庞大的追随者群体，否则仅靠订阅模式可能无法为您带来足够的收入，因此迫使您同时处理几件事情——无论是付费合同、全职或兼职职位等。

另一方面，订阅模式提供了一个最低底线，如果您可以维持相对稳定的订阅者基础，您就可以依赖它。由于订阅者已经了解并喜爱你的作品，你可能会更有可能承担更多风险，并向他们展示更多实验性产品，而不是向一般受众展示。

#### 多级定价以针对不同客户群体

在 Blender Market 博客的一篇文章《产品定价的明智之道》中，Matthew Muldoon 建议，与其以单一价格销售产品，不如创建一个具有部分功能和较低价格的产品“轻量版”，以吸引那些认为标准版价格过高或只需要基本功能的客户。如果你有一个包含一系列相关功能的附加组件，这是一个扩大受众群体的策略。对于购买轻量版产品的客户，你可以提供升级折扣，让他们以后购买全功能版本。

## 推广您的附加组件

现在您已经有了引人注目的产品页面和具有竞争力的价格，下一步就是将消息传达给潜在受众。通过您的 Blender、3D 艺术或编程相关的博客、网站、YouTube 频道和社交媒体账户发布公告。询问个人或专业联系人是否愿意转发或撰写关于它的内容。如果有一些您经常访问的论坛，观众可能对您的附加组件感兴趣，您可以开始一个讨论线程并邀请人们查看。例如，如果您的附加组件生成网格或纹理，您可以在程序生成子 Reddit（[`https://www.reddit.com/r/proceduralgeneration/`](https://www.reddit.com/r/proceduralgeneration/)）或其他流行的 CG 社区如[blenderartists.org](http://blenderartists.org)或 CGSociety（`http://forums.cgsociety.org/`）上发布。

### 在视频或博客教程中使用附加组件

推广附加组件的另一种绝佳方式是在教程视频或博客文章中使用附加组件。例如，您可以在一个教授建模的 YouTube 视频中使用您开发的用于操纵边环的附加组件。您还可以撰写一篇讨论使用从您的附加组件生成的双足机器人骨架进行动画的顶点着色权重图的博客文章。这种方法有几个好处——观众可以看到附加组件的实际应用（眼见为实！），您可以回顾附加组件的功能并提供附加组件有用的示例场景。

请记住启用屏幕录制快捷键，以便观众可以轻松地看到在按下时使用的快捷键，并使用相关关键词标记视频或帖子，以便在搜索中显示。（有关如何获取屏幕录制快捷键扩展的更多详细信息，请参阅本章前面的“演示视频”部分。）

### 通过评论或推荐信提高销量

与书籍、电影和游戏一样，对您的附加组件的正面评论或推荐信可以大大提高客户的信心。如果您是新手，这甚至可能是他们是否购买的决定性因素。

是否有您钦佩的、在专业领域备受尊敬的 Blender 艺术家？尝试礼貌地给他们发消息，并免费提供您的附加组件以供试用。务必花时间跟进并感谢他们抽出时间。如果他们喜欢您的附加组件，他们可能会愿意提供推荐或推荐信，如果不喜欢，也会提供有关如何改进附加组件的宝贵反馈。

如果您从个人网站销售附加组件，您可以在附加组件目录页上让客户发布评论。您还可以询问客户是否希望在结账时选择接收您的通讯，并在购买后跟进以了解他们是否喜欢附加组件。

借鉴游戏开放测试版的想法，您可以考虑允许有限数量的用户测试您的附加组件的测试版，并通过这种方式征求反馈和推荐信。这些人可以是您的社交媒体或博客关注者或您经常访问的论坛的成员。通过这种方式征求反馈可以让您在附加组件仍在开发阶段时推广附加组件。就像与焦点小组一起测试游戏一样，测试附加组件也让您了解潜在受众对您的产品喜欢或不喜欢的地方，因此您可以在附加组件发布前找到并修复尽可能多的错误。

### 通过提供折扣吸引流量

如果您从个人网站销售附加组件或脚本，您可以提供假日促销或限时优惠券代码，并在论坛上发布或在社交媒体上传播。如果您有一个 Blender 博客或教程网站，您还可以为注册用户提供部分内容，并在注册时作为奖励提供购买附加组件的独家优惠券代码。一些 CG 内容商店如 Blender Market 允许卖家选择性地参与偶尔的全站促销。由于这些通常是网站流量高峰期，选择参与这些促销可以是一种有效提高曝光度的方法。

### 创建个人品牌

建立声誉需要时间。制作 Blender 教程视频、撰写博客文章、在论坛上对艺术作品进行评论或回答 Blender Stack Exchange 和其他 CG 艺术论坛上的问题都是创建个人品牌的好方法。想出一个独特的标志，您可以在在线发布时用作头像或作为照片的水印。尽量在不同的网站上使用一致的昵称，这样随着时间的推移，在线用户就可以开始将您的作品与您的品牌联系起来。创建一个专门的电子邮件地址，用于回答有关您的附加组件的问题以及发布后的支持票证和错误报告。通过邮件列表订阅来保留客户，以便接收有关未来发布的更新和信息。

您还可以自愿提供反馈或测试其他开发者的附加组件，以换取未来其他人可能帮助测试您的附加组件的机会。许多开发者还发现，在 CG 的特定领域（如材质、绑定等）建立声誉很有帮助，这有助于树立您是该领域的专家印象，尤其是如果您在该类别发布产品。

## 为您的附加组件创建营销材料

在本节中，我们将介绍如何收集和创建附加组件的营销材料，从通过隐藏干扰和自定义显示颜色来清理视口开始，然后使用 Blender Python 自动收集截图。在本节的第二部分，您将学习如何创建一个用于您的 PCG 算法的时间流逝演示，作为 Blender 扩展，该扩展根据用户输入的参数分阶段逐渐生成网格，并带有 3D 文字字幕。您还将学习如何修改此扩展，以便用户可以使用下箭头键而不是等待时间间隔来前进生成阶段。

### 定制视口视觉效果以捕获

无论是为交互式演示还是渲染设置场景，您都希望淡化那些不美观或分散注意力的对象，以便突出那些重要的对象。一些在建模过程中不可或缺的视觉指南可能会妨碍屏幕截图并使结果看起来杂乱——在本节中，您将学习如何在 Python 中隐藏其中的一些。此外，我将向您展示如何自定义顶点和边颜色。

#### 关闭 3D 视图引导

您可以在“视图覆盖”下找到视图引导的可见性复选框，例如地板，它控制是否在透视视图中显示网格。要在 Python 中编辑这些复选框，您可以遍历传入上下文下的嵌套屏幕层次结构，找到类型为`'VIEW_3D'`的区域`a`，然后找到类型为`'VIEW_3D'`的空间`s`，如列表 9-1 所示。覆盖层是`s`的一部分，您可以将`s.overlay.<guide>`设置为`True`以显示`<guide>`，或设置为`False`以隐藏`<guide>`。

```python
# 示例代码结构（根据上下文推断）
# context.screen.areas[a].spaces[s].overlay.floor = False
```

def set_viewport_guides_visibility(context, visibility):

for a in context.window.screen.areas:

if a.type == 'VIEW_3D':

for s in a.spaces:

if s.type == 'VIEW_3D':

s.overlay.show_ortho_grid = visibility

s.overlay.show_floor = visibility

s.overlay.show_axis_x = visibility

s.overlay.show_axis_y = visibility

s.overlay.show_axis_z = visibility

s.overlay.show_cursor = visibility

**Listing 9-1**

设置视图引导的可见性（见`/Ch9/extension/barrel_pcg_demo/utils.py`）

```
`s.overlay.show_ortho_grid`是控制是否在正交视图中显示网格的“网格”复选框。`s.overlay.show_floor`是控制是否在透视视图中显示网格的“地板”复选框。三个“`show_axis`”变量决定了 X、Y 和 Z 轴是否在视图中显示，对应于“视图覆盖”下的“轴”按钮。`s.overlay.show_cursor`设置 3D 光标的可见性，对应于“3D 光标”复选框。
```

#### 关闭 3D 视图覆盖

您可以使用列表 9-1 来单独设置视图引导的可见性或同时设置多个视图引导的可见性。但是，如果您只想暂时关闭所有引导（例如，为了截图）然后再次打开它们而不丢失之前配置的单独设置，您可以隐藏视图覆盖本身，如列表 9-2 中所示。

```
def set_viewport_overlays_visibility(context, visibility):

for a in context.window.screen.areas:

if a.type == 'VIEW_3D':

for s in a.spaces:

if s.type == 'VIEW_3D':

s.overlay.show_overlays = visibility
```

**Listing 9-2**

设置视图覆盖本身的可见性（见`/Ch9/extension/barrel_pcg_demo/utils.py`）

当您将`s.overlay.show_overlays`设置为`False`时，将保留如`s.overlay.show_floor`、`s.overlay.show_cursor`等单独的引导设置。您只需再次将`s.overlay.show_overlays`设置为`True`即可恢复它们。

#### 隐藏场景中的对象

列表 9-3 展示了如何隐藏（取消隐藏）当前场景下传入上下文中的所有对象，无论其类型如何，这相当于在视图中使用 A 键选择所有对象，然后使用 H（Alt-H）键隐藏（显示）它们。

```
def hide_scene_objects(context, hide=True):

for obj in context.scene.objects:

obj.hide_set(hide)
```

**Listing 9-3**

设置场景对象的可见性（见`/Ch9/extension/barrel_pcg_demo/utils.py`）

我们逐个遍历场景对象，对每个对象调用`hide_set(hide)`。`hide`作为`True`将隐藏对象，而`hide`作为`False`将取消隐藏（显示）它。

#### 自定义顶点和边在视图中的显示颜色

您可能已经注意到，我已经为了更好的对比度（以及个人喜好）自定义了一些网格视图显示颜色。这些值可以通过编辑➤首选项…➤主题➤3D 视图来更改，如图 9-1 所示。

您可以在 Python 中将视图顶点显示颜色更改为深蓝色，如下所示：

```
bpy.context.preferences.themes[0].view_3d.vertex = ↩︎
(0.1, 0.1, 0.8)
```

或更改视图边显示颜色为浅蓝色，如下所示：

```
bpy.context.preferences.themes[0].view_3d.wire_edit = ↩︎
(0.4, 0.7, 1.0)
```

请注意，颜色指定是一个介于 0.0 和 1.0 之间的三个数字的三元组，表示 RGB 颜色的每个组件，该颜色从 0 到 255 的范围映射到 0.0 到 1.0 的范围。例如，如果您有一个颜色`(100, 125, 56)`，您将将其每个组件除以 255 以将其映射到 0.0 到 1.0 的范围，如下所示：

```
(100/255, 125/255, 56/255) ➤ (0.39, 0.49, 0.22)
```

### 捕集屏幕截图

您可以使用`bpy.ops.screen.screenshot`调用在 Blender 中捕获屏幕截图，该调用捕获整个 Blender 应用程序窗口：

```
bpy.ops.screen.screenshot(filepath="C:\\My_Documents\\ss.png")
```

Windows 上的 Alt-Prt Sc 捕获当前聚焦的程序窗口的截图，因此具有相同的效果。请注意，`filepath`是您要写入的图像文件的完整路径，而不是目录路径。您可以在 Blender Python 文档中找到此操作的其他可选关键字参数。

![](img/636976_1_En_9_Fig1_HTML.jpg)

该图像显示了 Blender 首选项窗口，特别是主题部分。在左侧，一个垂直菜单列出了选项，如界面、视图和主题，其中主题被突出显示。主要区域显示 3D 视图的颜色设置，包括网格、裁剪边框和线框等选项，每个选项都有相应的颜色条。颜色从灰色阴影到鲜艳的橙色、绿色和蓝色等，表示不同的元素，如油性铅笔顶点、对象选中状态和顶点倒角。

**图 9-1**

在编辑➤首选项…➤主题➤3D 视图更改顶点和边显示颜色

#### 配置视口旋转和视图设置

回顾第 8 章，你学习了可以通过调用以下操作符并使用上下文覆盖（就像从视口一样）来模拟按下 Numpad 1 到 9 的视图变化：

```
bpy.ops.view3d.view_axis(type=view, align_active=False)
```

其中 `view` 可以是以下值之一：`'FRONT'`，`'BACK'`，`'LEFT'`，`'RIGHT'`，`'TOP'`，`'BOTTOM'` 和 `'CAMERA'` 用于相机视图。

如果你想以不与全局轴对齐的角度旋转视口呢？为此，你可以编写一个类似于列表 9-4 中的 `set_viewport_rotation` 函数，该函数通过给定的四元数 `wxyz` 旋转视口，切换视图为透视或正交，并设置视图距离为 `view_dist`。

```
def set_viewport_rotation(context, wxyz, view_persp, ↩︎
view_dist):

for a in context.window.screen.areas:

if a.type == 'VIEW_3D':

for s in a.spaces:

if s.type == 'VIEW_3D':

s.region_3d.lock_rotation = False

s.region_3d.view_location = ↩︎
Vector((0, 0, 0))

s.region_3d.view_rotation.w = wxyz[0]

s.region_3d.view_rotation.x = wxyz[1]

s.region_3d.view_rotation.y = wxyz[2]

s.region_3d.view_rotation.z = wxyz[3]

s.region_3d.view_perspective = view_persp

s.region_3d.view_distance = view_dist

s.region_3d.update()
```

**Listing 9-4**

通过给定的四元数旋转视口，切换视图（透视或正交），并调整视图距离（见 `/Ch9/extension/barrel_pcg_demo/utils.py`）

`wxyz` 是一个包含数字的四元组，例如 `(0.716, 0.439, 0.291, 0.459)`。`view_persp` 是 `'PERSP'`（透视）或 `'ORTHO'`（正交），而 `view_dist` 是一个数字。四元数是一种指定旋转的方法，可以避免万向节锁，这是欧拉角的一个问题，当某些轴对齐时，会丢失一个自由度。你付出的代价是直观性的损失——很难想象一个相对于轴或平面的旋转并将其转换为等效的四元数。然而，有一个简单的技巧——你可以编写一个类似于列表 9-5 中的 `get_viewport_rotation` 函数，其中当前视口旋转四元数作为字符串打印到系统控制台。

```
def get_viewport_rotation(context):
```


for a in context.window.screen.areas:
    if a.type == 'VIEW_3D':
        for s in a.spaces:
            if s.type == 'VIEW_3D':
                print("view_rotation = " + str(s.region_3d.view_rotation))

**Listing 9-5**

将视口旋转四元数打印到系统控制台（见`/Ch9/text_editor/get_viewport_rotation.py`）

在`get_viewport_rotation`中，你遍历传入的`context`下的嵌套屏幕层次结构，以定位`context` ➤ `area` (`'VIEW_3D'`) ➤ `space` (`'VIEW_3D'`) ➤ `region_3d`并打印其`view_rotation`，它是`mathutils.Quaternion`类型。在文本编辑器中打开包含此函数的脚本（`/Ch9/text_editor/get_viewport_rotation.py`），转到视口，按住鼠标中键并拖动鼠标以旋转视图，然后在文本编辑器中按播放按钮。如果你然后通过窗口 ➤ 系统控制台打开系统控制台，你会看到打印出的四元数值，类似于以下内容：

```
view_rotation = <Quaternion (w=0.xxxx, x=0.xxxx, y=0.xxxx, z=0.xxxx)>
```

你可以通过重复使用鼠标旋转视口并打印出相应的`Quaternion`值的过程来实验，以轻松找到可以调用`set_viewport_rotation`（列表 9-4）的旋转。

#### 在 Blender 启动时或在后台运行脚本

如果你有一个不需要用户输入的脚本，例如非交互式项目演示或教程，你可能希望脚本在 Blender 启动时自动加载并运行。为此，你可以使用以下命令从终端启动 Blender：

```
blender --python /path/to/script.py -- [arguments]
```

例如，要使用 120 和 True 作为参数运行`C:/my_docs/my_script.py`脚本，你可以在 Windows 的命令提示符中输入以下行：

```
blender --python C:/my_docs/my_script.py -- 120 True
```

如果系统上未识别`blender`命令，你需要将 Blender 安装目录添加到 PATH 环境变量（如“打包扩展”部分所述）或直接在命令行中键入`blender.exe`的完整路径。例如，对于 Windows 上的 Blender 4.2 默认目录安装，这是

```
"C:/Program Files/Blender Foundation/Blender 4.2/blender.exe" --python C:/my_docs/my_script.py -- 120 True
```

要使用 Blender 在后台运行相同的脚本，你可以在命令行参数中添加`--background`标志：

```
blender --background --python C:/my_docs/my_script.py -- 120 True
```

你还可以将`*.blend`文件作为脚本操作的输入数据作为命令行参数传递，如下所示：

```
blender my_data.blend --python C:/my_docs/my_script.py -- 120 True
```

你可以在脚本的`execute`方法或 Python 脚本末尾添加以下调用`bpy.ops.wm.save_as_mainfile`来将脚本的输出保存到`*.blend`文件：

```
bpy.ops.wm.save_as_mainfile(filepath="C:/my_docs/results.blend")
```

你可以通过复制`/Ch9/text_editor/utils.py`（让我们称它为`utils_copy.py`），在文件顶部添加`import sys`行，然后修改代码的最后一段来尝试此操作：

```
if __name__ == "__main__":
    set_viewport_guides_visibility(bpy.context, sys.argv[0].lower()=="true")
    set_viewport_overlays_visibility(bpy.context, sys.argv[1].lower()=="true")
    hide_scene_objects(bpy.context, sys.argv[2].lower()=="true")
    bpy.ops.wm.save_as_mainfile(filepath="C:/my_docs/results.blend")
```

`sys.argv`是作为字符串列表的命令行参数。由于在 Python 中没有直接将字符串转换为布尔值的方法，作为一个简单的解决方案，我们调用 Python 内置函数`lower()`将每个字符串参数转换为全部小写，然后将其与`"true"`（这将使“TRUE”，“True”，“true”，“tRue”等所有`True`）进行比较。我们还将通过添加对`bpy.ops.wm.save_as_mainfile`的调用从脚本中保存到`*.blend`文件。

现在，你可以在命令提示符窗口中输入以下命令进行实验：

```
blender my_data.blend --python utils_copy.py -- False True True
```

这将启动 Blender，打开你指定的输入 blend 文件，运行`utils_copy.py`并传递三个参数`False True True`（这些参数传递给上面的`if __name__ == "__main__"`块中的前三个函数调用），并将保存到`bpy.ops.wm.save_as_mainfile`传递的 blend 文件路径。

如果你在最后一个命令中添加`--background`标志，相同的序列事件将发生，但 Blender 将在后台静默运行。完成后，Blender 将自动退出，你将在命令提示符窗口中看到以下输出消息：

```
Blender 4.2.0 (hash a51f293548ad built 2024-07-16 06:29:33)
Read blend: C:/my_docs/results.blend
Info: Total files 0 | Changed 0 | Failed 0
Info: Saved C:/my_docs/results.blend
Blender quit
```


从命令行运行脚本的额外好处是，你可以将一系列脚本执行组合到 Linux shell 脚本或 Windows 批处理文件中，而不必每次都输入单个参数。这可以大大简化测试，以及你总是需要运行相同序列脚本的任务。

提示

如果你想要进行更多命令行处理，我鼓励你查看 Python 内置模块 `argparse` 用于解析参数 ([`https://docs.python.org/3/library/argparse.html`](https://docs.python.org/3/library/argparse.html))。

## 制作时间流逝演示

当看到程序内容生成（PCG）程序时，人们通常会问的第一个问题是 *它是如何工作的*？回答这个问题的最好方法就是展示生成过程。在本节中，我们将探讨如何创建一个 Blender 扩展来演示 PCG 算法，该算法允许用户配置生成参数，然后在视口中以时间流逝的阶段观看模型“生长”，每个阶段都有字幕解释在哪个阶段添加了哪些网格部分以及如何添加。

除了 PCG 算法之外，您还可以创建类似的扩展来演示正在编辑或生成的其他类型的内容，例如骨架、动画、材质、纹理等。您将在后面看到，您可以相对于其他对象定位用于字幕的 3D 文本，因此它们非常适合制作教程的注释。

要跟随本节的示例，请按照“运行本章示例”部分中描述的说明从下载的源代码中安装扩展“Barrel PCG Demo”。安装后，您将在视口中的属性栏（N 键）➤工具选项卡下找到该扩展。

### Barrel PCG Demo 扩展概述

在深入代码之前，让我们先了解一下 Barrel PCG Demo 的输入和操作模式，看看它们的作用。图 9-2 显示了属性栏（N 键）➤工具选项卡中的扩展 UI 面板。该扩展的底层 PCG 算法是第 3 章中的桶生成示例 `generate_barrel`（列表 3-14）。您将修改 `generate_barrel`，使其能够输出生成的中间阶段。扩展的 UI 允许用户输入生成模型的名称，以及桶的上/下半径、中间半径、高度和桶的段数。这些用户输入的参数值在三种操作模式中生效：***生成桶***，生成单个模型（与列表 3-14 相同）；***桶演示交互式***，显示生成的中间阶段，每个阶段通过向下箭头键前进；以及***桶演示时间流逝***，自动在时间间隔内显示相同的中间生成阶段。

![](img/636976_1_En_9_Fig2_HTML.jpg)

该图像显示了一个桶生成工具的用户界面。它包括“桶名称”字段，其值为“barrel_obj”，“上/下半径”设置为 5.00，“中间半径”为 7.00，“高度”为 8.00，“段数”为 16。有“生成桶”、“桶演示交互式”和“桶演示时间流逝”按钮。

图 9-2

Barrel PCG Demo 的 UI 面板在属性栏（N 键）➤工具选项卡下

### 实现输入小部件

扩展 UI 面板中输入桶名称的文本字段实现为 `bpy.props.StringProperty` 实例。接下来三个用于输入桶上/下半径、中间半径和高度的滑块使用 `bpy.props.FloatProperty` 实例实现。您可以回顾第 2、5、6 和 8 章，以刷新如何使用这些 `bpy.props` 类型实现输入小部件并将它们添加到自定义 UI 面板的 `draw` 方法。

### 实现生成桶操作符

在本节中，您将修改列表 3-14 中的 `generate_barrel` 函数，使其能够输出四个中间生成阶段之一以及完整的模型。然后，您将使用修改后的 `generate_barrel` 创建一个“生成桶”操作符，该操作符通过 UI 面板获取用户输入的参数值并输出一个完整的模型。

#### 修改 generate_barrel 函数以输出生成的中间阶段

为了修改 `generate_barrel` 以输出部分生成的模型，您首先定义一个枚举类 `BarrelGenSteps`（列表 9-6），以概述中间生成阶段。`BarrelGenSteps` 从内置 Python 类型 `enum.IntEnum` 派生，因此其成员是整数，可以在期望整数的地方使用。图 9-3 显示了列表 9-6 中对应于 `CrossSections`、`TopBottomFaces`、`BridgeLoops` 和 `SubdivSmooth` 的部分生成网格。`Before` 是在生成开始之前（因此没有网格），而 `Whole` 表示整个模型。“SubdivSmooth” 创建与 `Whole` 相同的网格。我将在后面解释为什么我们想要将 `Whole` 和 `SubdivSmooth` 作为单独的枚举值区分开来。

接下来，您将定义用于在两种演示模式“桶演示交互式”和“桶演示时间流逝”中描述每个生成阶段的字幕字符串。您只需创建一个字典 `demo_steps_msgs`，如列表 9-7 所示，其中 `BarrelGenSteps`（列表 9-6）值作为键，定义阶段的字幕字符串作为值。

```python
demo_steps_msgs = { 
    BarrelGenSteps.Before: "欢迎来到桶生成演示", 
    BarrelGenSteps.CrossSections: "创建圆形横截面", 
    BarrelGenSteps.TopBottomFaces: "填充顶部和底部面", 
    BarrelGenSteps.BridgeLoops: "用边环连接横截面", 
    BarrelGenSteps.SubdivSmooth: "细分平滑", 
    BarrelGenSteps.Whole: "完整模型" 
}
```

Listing 9-7

与桶生成阶段对应的字幕字符串（见/Ch9/extension/barrel_pcg_demo/__init__.py）

定义了表示生成阶段的枚举后，您就可以修改 `generate_barrel` 以可选地输出一个部分网格，该网格由 `BarrelGenSteps` 值指定的阶段，如列表 9-8 所示。

```python
default_barrel_name = "barrel_obj"

def generate_barrel(context, name, radius_end, ↩︎
                    radius_mid, height, num_segments, center, ↩︎
                    step):
    if len(name)  BarrelGenSteps.Before.value:
        bottom_cap_verts = add_circle(bm, radius_end, ↩︎
                                      num_segments, -height/2)
        add_circle(bm, radius_mid, num_segments, 0)
        top_cap_verts = add_circle(bm, radius_end, ↩︎
                                   num_segments, height/2)
    if step.value > BarrelGenSteps.CrossSections.value:
        bm.faces.new(top_cap_verts)
        bm.faces.new(bottom_cap_verts)
    if step.value > BarrelGenSteps.TopBottomFaces.value:
        bmesh.ops.bridge_loops(bm, edges=bm.edges)
        bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    if step.value > BarrelGenSteps.BridgeLoops.value:
        bpy.ops.mesh.select_all(action='SELECT')
        bpy.ops.mesh.subdivide(smoothness=1)
        bmesh.update_edit_mesh(barrel_obj.data)
```

Listing 9-8

修改 `generate_barrel` (Listing 3-14) 以可选地输出生成的中间阶段 (见 /Ch9/extension/barrel_pcg_demo/__init__.py)

Since `name` will be entered by the user through the text field, we check if it’s an empty string—if so, we substitute it with a default name “barrel_obj”. We then call `get_placeholder_mesh_obj_and_bm` from Chapter 3 (Listing 3-9) to create a new object, `barrel_obj`, with placeholder mesh data and a `bmesh` instance `bm` for modifying it. If the passed-in `step` is an intermediate stage (`step.value < BarrelGenSteps.Whole.value`), we want to name the output model with a suffix which includes the step’s number (`step.value`) and name (`step.name`). For example, if `name` is the default name and step is `BarrelGenSteps.BridgeLoops`, the output model’s name will be “barrel_obj_3_BridgeLoops”.

With metadata for the mesh set up, we can now proceed to add geometry to it through `bm`. The barrel generation part of the code is identical to Chapter 3’s version of `generate_barrel` (Listing 3-14), except here, we break it down into four blocks—depending on which `step` (`BarrelGenSteps` value) is given, we selectively run one to four out of four of the blocks. For example, if `step` is `BarrelGenSteps.BridgeLoops`, then the generation will conclude just *before* the block that starts with the line `if step.value > BarrelGenSteps.BridgeLoops.value:`, therefore completing three out of the four stages (note that `BarrelGenSteps.BridgeLoops`’ value is 3). If `step` is `BarrelGenSteps.Whole`, all four blocks will run. After completing the required number of stages, the function calls `bmesh.update_edit_mesh(barrel_obj.data)` to flush changes queued up on `bm` to `barrel_obj`’s mesh data before returning.

You might have noticed that a `step` value of `BarrelGenSteps.SubdivSmooth` and `BarrelGenSteps.Whole` will both run four out of four blocks of generation code and produce complete models. The reason we distinguish between the two is because when `step` is `BarrelGenSteps.Whole`, we name the output model directly using the `name` entered by the user through the text field, whereas when `step` is `BarrelGenSteps.SubdivSmooth`, we name the model `<name>_obj_4_SubdivSmooth` to indicate its stage of generation. The former is used when the user presses the “Generate Barrel” button outside of demo mode, and the latter is used for both the interactive and time-lapse modes which we’ll see shortly.

### Creating the `GenerateBarrelOperator` Class

We’ll start simple and implement the `GenerateBarrelOperator` class first (Listing 9-9), which just calls `generate_barrel` (Listing 9-8) to generate a whole barrel model. It is added to the UI panel as the “Generate Barrel” button.

```python
class GenerateBarrelOperator(Operator):

    bl_idname = "mesh.generate_barrel"

    bl_label = "Generate Barrel"

    """Unwrap Side UV for the Face Mesh from View"""

    def execute(self, context):

        generate_barrel(context, context.scene.barrel_name, ↩︎

                        context.scene.barrel_radius_ends, ↩︎

                        context.scene.barrel_radius_mid, ↩︎

                        context.scene.barrel_height, ↩︎

                        context.scene.barrel_segments, ↩︎

                        context.scene.cursor.location, ↩︎

                        BarrelGenSteps.Whole)

        self.report({'INFO'}, "Barrel generated.")

        return {'FINISHED'}

    def invoke(self, context, event):

        hide_all_meshes(context)

        set_view(context)

        return self.execute(context)
```

Listing 9-9

Operator to generate a complete barrel mesh based on the 3D Cursor position and user-entered parameter values (see `/Ch9/extension/barrel_pcg_demo/__init__.py`)

To hide the clutter in the viewport, in `GenerateBarrelOperator`'s `invoke` method, we call `hide_all_meshes` (Listing 9-10) to hide all mesh objects in the scene, then `set_view` (Listing 9-11) to set the viewport rotation and view distance. We then call `generate_barrel` (Listing 9-8) in `GenerateBarrelOperator`'s `execute` method with user-entered parameter values from the UI panel, plus the current 3D Cursor position, and `BarrelGenSteps.Whole` to indicate that we want to generate a whole model. Recall that we also used the 3D cursor position (`context.scene.cursor.location`) as the fire hydrant model's position in Chapter 5.

`hide_all_meshes` (Listing 9-10) is modified from `hide_scene_objects` (Listing 9-3), where we add the check for the object's type (`'MESH'`). `set_view` (Listing 9-11) is just a convenience function that calls `set_viewport_rotation` (Listing 9-4) with a fixed set of argument values.

```python
def set_view(context):
    utils.set_viewport_rotation(context,
                                context.scene.cursor.location,
                                wxyz=(0.716, 0.439, 0.291, 0.459),
                                view_persp='PERSP', view_dist=30.0)
```

Listing 9-11

辅助函数用于设置视口旋转和距离到固定视图 (见 `/Ch9/extension/barrel_pcg_demo/__init__.py`)

```python
def hide_all_meshes(context):
    for obj in context.scene.objects:
        if obj.type == 'MESH':
            obj.hide_set(True)
```

Listing 9-10

在给定上下文中隐藏场景中的所有网格对象 (见 `/Ch9/extension/barrel_pcg_demo/__init__.py`)

### 实现生成“Barrel Demo Timelapse”操作符

在本节中，我们将探讨如何实现 `BarrelDemoTimelapse` 操作符，当调用时，它将按一系列定时事件调用 `generate_barrel` (Listing 9-8) 以生成四个网格，这些网格对应于桶生成的中间阶段。该操作符将作为“Barrel Demo Timelapse”按钮添加到 UI 面板中。

#### 使用模态操作符实现定时事件

在 Blender Python 中，模态操作符是仅在检测到特定类型的事件时运行的操作符，例如，当计时器滴答或当用户按下或释放键盘上的某些键时。模态操作符有一个 `modal` 方法，该方法持续等待期望的 `event` 发生，而不是 `execute`。当 `modal` 方法看到传入的事件是正确的类型，并且可选地满足其他所需标准时，它执行其任务。模态操作符将连续运行，并从其 `modal` 方法返回 `{'RUNNING_MODAL'}` 以指示它当前处于事件检测循环中，或者当它完成时返回 `{'CANCELLED'}`。

列表 9-12 中的操作符类 `BarrelDemoTimelapse` 被实现为一个模态操作符。`BarrelDemoTimelaps` 在其 `invoke` 方法中创建一个计时器——每次滴答时，它创建一个 `event.type` 为 `'TIMER'` 的事件。当操作符的 `modal` 方法检测到此类事件时，它调用 `generate_barrel`（列表 9-8）以输出部分网格，每次计时器滴答时推进一个生成阶段，直到没有更多阶段为止，在这种情况下，`modal` 停止运行并返回 `{'FINISHED'}`。当操作符正在运行时，如果用户在任何时候按下键盘上的 Esc 键（从而触发 `event.type` 为 `'ESC'` 的事件），`modal` 停止运行并返回 `{'CANCELLED'}`。

```python
class BarrelDemoTimelapse(Operator):
    bl_idname = "modal.barrel_demo_timelapse"
    bl_label = "Barrel Demo Timelapse"
    """PCG Barrel Demo Timelapse"""

    def modal(self, context, event):
        if event.type == 'ESC':
            self.cancel(context)
            return {'CANCELLED'}
        if event.type == 'TIMER':
            if self._current_step == BarrelGenSteps.Whole:
                self.cancel(context)
                return {'FINISHED'}
            else:
                self._current_step = BarrelGenSteps(
                    self._current_step.value + 1)
                generate_barrel(context,
                                context.scene.barrel_name,
                                context.scene.barrel_radius_ends,
                                context.scene.barrel_radius_mid,
                                context.scene.barrel_height,
                                context.scene.barrel_segments,
                                context.scene.cursor.location,
                                self._current_step)
                update_text_obj(context,
                                demo_steps_msgs[self._current_step],
                                get_text_obj_loc(context))
                return {'RUNNING_MODAL'}

    def invoke(self, context, event):
        hide_all_meshes(context)
        set_view(context)
        wm = context.window_manager
        self._timer = wm.event_timer_add(
            time_step=1, window=context.window)
        wm.modal_handler_add(self)
        self._current_step = BarrelGenSteps.Before
        init_text_obj(context, demo_steps_msgs[
            self._current_step],
            get_text_obj_loc(context))
        self.report({'INFO'}, "Barrel Demo Timelapse: Invoke.")
        return {'RUNNING_MODAL'}

    def cancel(self, context):
        clear_text_obj(context)
        if self._timer:
            context.window_manager.event_timer_remove(self._timer)
            self._timer = None
```

Listing 9-12

The `BarrelDemoTimelapse` operator class (see `/Ch9/extension/barrel_pcg_demo/__init__.py`)

我们现在将更详细地查看`BarrelDemoTimelapse`的实现。`invoke`首先隐藏所有网格（列表 9-10）并设置所需的视图（列表 9-11）。然后，它使用对`context.window_manager`的引用来调用`event_timer_add`以创建一个每秒滴答一次的计时器（`time_step=1`）。`BarrelDemoTimelapse`通过`wm.modal_handler_add(self)`注册为`context.window_manager`的模态处理程序之一，这意味着每次发生事件时，`context.window_manager`都会调用`BarrelDemoTimelapse`的`modal`方法。计时器设置后，接下来创建一个变量`self._current_step`以跟踪我们当前处于哪个桶生成阶段，并将其初始化为`BarrelGenSteps.Before`。我们还调用`init_text_obj`（列表 9-13）来创建一个 3D 文本对象，该对象将在整个生成过程中提供“字幕”，我们将在稍后更详细地讨论。`invoke`通过返回`{'RUNNING_MODAL'}`以启动`modal`的事件检测循环来完成。

每次计时器滴答时，`context.window_manager`都会使用事件调用`BarrelDemoTimelapse`的`modal`方法。当`modal`检测到`event.type == 'TIMER'`时，它会检查是否处于桶生成的最终阶段（`BarrelGenSteps.Whole`）——如果是这样，它将调用`cancel`来清除 3D 文本对象并删除计时器，并返回`{'FINISHED'}`以指示操作符正在退出事件检测循环。如果不是，`modal`通过以下行推进到下一个生成阶段：

```
self._current_step = BarrelGenSteps(self._current_step.value+1)
```

我们将逐行分析此行。回想一下，在`invoke`方法中，`self._current_step`被初始化为`BarrelGenSteps.Before`。因此，`self._current_step.value`最初为 0。当我们增加此值时，我们得到一个比它大 1 的整数。`BarrelGenSteps(<integer>)`给你`BarrelGenSteps`中的枚举成员，该成员具有该整数值。例如，`BarrelGenSteps(1)`给你`BarrelGenSteps.CrossSections`。因此，`BarrelGenSteps(self._current_step.value+1)`给你`BarrelGenSteps`中紧接`self._current_step`的枚举成员。

生成步骤推进后，`modal`使用新步骤调用`generate_barrel`（列表 9-8），并在`demo_steps_msgs`（列表 9-7）中查找标题文本，以调用`update_text_obj`（列表 9-15）以更新 3D 文本字幕。

如果用户在任何时候（无论操作符当前处于哪个步骤）按下 Esc 键，`modal`都会使用事件被调用。当`modal`看到`event.type == 'ESC'`时，它将调用`cancel`来清除 3D 文本对象并删除计时器，并返回`{'CANCELLED'}`以指示操作符正在退出事件检测循环。

### 创建 3D 文本对象

现在我们将更详细地探讨`BarrelDemoTimelapse`（见列表 9-12）如何在 PCG 演示中管理字幕。列表 9-13 中的`init_text_obj`创建并初始化 3D 文本对象（`text_obj`）。由于`text_obj`仅由操作员内部使用，其名称并不重要，所以我们只使用硬编码的名称，`“modal_text_obj”`。我们还将只创建此对象一次，并在操作员运行之间重用它。

我们首先创建`text_obj`的底层曲线数据，其类型为`'FONT'`。我们将曲线的`fill_mode`设置为`'FRONT'`，其`body`设置为传入的`text`（字幕字符串），其 X 和 Y 对齐设置为`'CENTER'`。然后，如果`text_obj`尚不存在，我们使用曲线数据创建`text_obj`；设置其位置、字体大小（`text_obj.data.size`）和旋转；并将其链接到当前上下文的场景集合。

接下来，我们将设置字体颜色。为此，我们暂时将`text_obj`设置为活动对象，这样我们就可以创建一个新的材质`mat`并将其应用于`text_obj`。由于`bpy.ops.material.new()`不返回新材质，我们通过最后创建的材质查找它：`bpy.data.materials[-1]`，并在`text_obj`的名称后重命名它。我们将`mat`的漫反射颜色设置为所需的字体颜色，并将其应用于`text_obj`，通过向`text_obj`添加材质槽，将槽中的材质设置为`mat`（`text_obj.material_slots[-1].material = mat`），并将`mat`的槽设置为`text_obj`的活动材质槽。

最后，我们将活动对象设置回之前的状态，取消隐藏`text_obj`，并将`text_obj`分配给场景变量`bpy.types.Scene.text_obj`，以便两个演示操作员都可以访问它。

```python
modal_text_obj_name = "modal_text_obj"

def init_text_obj(context, text, location):
    curve_name = modal_text_obj_name + "_curve"
    curve_obj = bpy.data.curves[curve_name] if \
        bpy.data.curves.find(curve_name) >= 0 else \
        bpy.data.curves.new(curve_name, 'FONT')
    curve_obj.fill_mode = 'FRONT'
    curve_obj.body = text
    curve_obj.align_x = 'CENTER'
    curve_obj.align_y = 'CENTER'
    text_obj = bpy.data.objects[modal_text_obj_name] if \
        bpy.data.objects.find(modal_text_obj_name) >= 0 else \
        bpy.data.objects.new(modal_text_obj_name, curve_obj)
    text_obj.location = location
    text_obj.data.size = 1.5
    text_obj.rotation_euler = Euler((radians(d) for d \
        in [90,0,90]), 'XYZ')
    if context.collection.objects.find( \
        modal_text_obj_name) < 0:
        context.collection.objects.link(text_obj)
    cur_active_obj = context.view_layer.objects.active
    context.view_layer.objects.active = text_obj
    bpy.ops.material.new()
    mat = bpy.data.materials[-1]
    mat.name = modal_text_obj_name + "_mat"
    mat.diffuse_color = (1, 1, 1, 1)
    bpy.ops.object.material_slot_add()
    text_obj.material_slots[-1].material = mat
    text_obj.active_material_index = \
        text_obj.data.materials.find(mat.name)
    context.view_layer.objects.active = cur_active_obj
    text_obj.hide_set(False)
    bpy.types.Scene.text_obj = text_obj
```

列表 9-13

创建一个 3D 文本对象（类型为‘FONT’的曲线对象）（见`/Ch9/extension/barrel_pcg_demo/__init__.py`）

在演示过程中，由于我们希望字幕位于桶的上方，我们将根据 3D 光标的位置计算`text_obj`的位置，这也将是桶的位置，如列表 9-14 所示。由于桶的位置在其中心，我们添加了一个额外的 Z 偏移量，即桶高度的一半，再加上一点余量。`text_obj`字幕一个生成步骤的示例如图 9-4 所示。

```python
def get_text_obj_loc(context):
    z_offset = context.scene.barrel_height * 0.5 + 3
```

x, y, z = context.scene.cursor.location

return Vector((x, y, z+z_offset))

列表 9-14

根据 3D 光标位置和桶高度推导 `text_obj` 的位置（见`/Ch9/extension/barrel_pcg_demo/__init__.py`）

当演示操作员推进每个生成阶段时，它可以通过将`text_obj.data.body`设置为新的字符串来更新字幕，如列表 9-15 所示。

![](img/636976_1_En_9_Fig4_HTML.jpg)

一个 3D 建模软件界面显示了一个具有多个平面表面的几何形状，类似于桶。文本“通过边环连接横截面”叠加在图像上。右侧面板显示了各种工具选项，包括雕刻、重拓扑和桶生成的设置，以及半径、高度和段数等参数。工作区网格可见，表示用户视角视图。

图 9-4

3D 文本对象字幕桶生成步骤的示例。图中是第三步，对应于列表 9-6 中的`BarrelGenSteps.BridgeLoops`

```python
def update_text_obj(context, new_text, new_location):
    context.scene.text_obj.hide_set(False)
    context.scene.text_obj.data.body = new_text
    context.scene.text_obj.location = new_location
```

列表 9-15

使用新文本和位置更新 3D 文本对象（见`/Ch9/extension/barrel_pcg_demo/__init__.py`）

当演示操作员取消（无论是由于已耗尽生成阶段还是用户按下了“Esc”）时，它需要清除字幕。由于我们希望在操作员之间以及操作员运行之间重用`text_obj`，我们将`text_obj.data.body`设置为空字符串，然后隐藏它，直到操作员再次需要它，如列表 9-16 所示。

```python
def clear_text_obj(context):
    context.scene.text_obj.data.body = ""
    context.scene.text_obj.hide_set(True)
```

列表 9-16

清除 `text_obj` 的文本并隐藏它（见`/Ch9/extension/barrel_pcg_demo/__init__.py`）

### 实现“Barrel Demo Interactive”操作员

如果您希望用户能够更多地控制演示中何时触发下一个生成阶段，您可以将`BarrelDemoTimelapse`（见列表 9-12）中的定时事件替换为按键事件（即，当用户在键盘上按下和释放键时）。

#### 通过按键推进生成阶段

我们将修改列表 9-12 中的 `BarrelDemoTimelapse`，以创建一个交互式演示操作符 `BarrelDemoInteractive`（列表 9-17），允许用户通过按下向下箭头键来推进生成阶段。如您所见，除了新的 `bl_idname` 和 `bl_label`，对 `BarrelDemoTimelapse` 的修改最小，使其能够通过按键事件而不是定时器事件来触发阶段变化。我已经用粗体标出了修改的地方。首先，在 `invoke` 方法中，没有创建定时器，我们将标题更改为通知用户按下向下箭头键以推进。然后，`cancel` 方法被简化，它只调用 `clear_text_obj` 来重置 `text_obj`。最后的修改是在 `modal` 方法中，当检测到向下箭头键的释放（`event.type == 'DOWN_ARROW' and event.value == 'RELEASE'`）时，生成步骤被推进，并生成另一个部分网格。

```python
class BarrelDemoInteractive(Operator):
    bl_idname = "modal.barrel_demo_interactive"
    bl_label = "Barrel Demo Interactive"
    """PCG Barrel Interactive Demo"""

    def modal(self, context, event):
        if event.type == 'ESC':
            self.cancel(context)
            return {'CANCELLED'}
        if event.type == 'DOWN_ARROW' and event.value == 'RELEASE':
            if self._current_step == BarrelGenSteps.Whole:
                self.cancel(context)
                return {'FINISHED'}
            else:
                self._current_step = BarrelGenSteps(self._current_step.value+1)
                generate_barrel(context,
                                context.scene.barrel_name,
                                context.scene.barrel_radius_ends,
                                context.scene.barrel_radius_mid,
                                context.scene.barrel_height,
                                context.scene.barrel_segments,
                                context.scene.cursor.location,
                                self._current_step)
                update_text_obj(context,
                                demo_steps_msgs[self._current_step],
                                get_text_obj_loc(context))
        return {'RUNNING_MODAL'}

    def invoke(self, context, event):
        hide_all_meshes(context)
        set_view(context)
        context.window_manager.modal_handler_add(self)
        self._current_step = BarrelGenSteps.Before
        init_text_obj(context, demo_steps_msgs[self._current_step] + "\nPress Down Arrow to Continue and Esc to Quit.", context.scene.cursor.location)
        self.report({'INFO'}, "Barrel Demo Interactive: Invoke.")
        return {'RUNNING_MODAL'}

    def cancel(self, context):
        clear_text_obj(context)
```

列表 9-17

`BarrelDemoInteractive` 操作员类（见`/Ch9/extension/barrel_pcg_demo/__init__.py`）

## 摘要

在本章中，你学习了如何逐步将你的 Blender Python 工作转化为可销售的产品，从许可和打包扩展、制定营销计划，到分析定价模型，以及发布后的支持。在这个过程中，你发现了建立追随者和创建个人品牌的各种方法。

此外，你学习了如何利用 Blender Python 本身创建营销材料，通过使用 Python 操作符进行截图，并通过隐藏干扰和自定义显示选项来准备视口进行视频捕获。你还了解到如何从命令行启动 Blender，并使用可选的 blend 数据自动化脚本运行。

在章节的最后部分，你发现了如何使用模态操作符实现时间流逝演示作为扩展，以展示你的过程生成算法，该算法通过 3D 文本标题显示网格创建的中间阶段。你还学习了如何通过修改模态操作符，用按键事件而不是时间事件来触发下一个阶段，来创建演示的交互式版本。

## 索引

### A

添加扩展安装卸载遗留禁用启用安装卸载扩展设计评估哪些任务要自动化分解任务将任务转换为操作员使用轮询来强制执行先决条件自动完成

### B

背景图像 Blender 扩展平台 `blender_manifest.toml` `bmesh` 边缘通过索引访问通过 `bmesh` 实例访问边缘通过 `bmesh` 实例创建新边缘通过 `bmesh` 实例方向端点端点排序确保内部查找表已初始化并更新（`bm.edges.ensure_lookup_table()`）回退顶点长度中点移除缩放通过轴滑动端点移动面通过索引访问通过 `bmesh` 实例访问面通过 `bmesh` 实例边界顶点排序通过 `bmesh` 实例创建新面确保内部查找表已初始化并更新（`bm.faces.ensure_lookup_table()`）面面积回退顶点移除通过将编辑通过到网格对象（`bmesh.update_edit_mesh`）从头开始生成网格从现有网格数据（`bmesh.from_edit_mesh`）作为一个网格草图板（`bmesh.new()`）顶点通过索引访问通过 `bmesh` 实例访问顶点通过 `bmesh` 实例坐标通过 `bmesh` 实例创建新顶点确保内部查找表已初始化并更新（`bm.verts.ensure_lookup_table()`）回退顶点链接边缘链接面通过添加偏移向量移动通过替换其位置向量移动移除选择 `bpy` `bpy.context` `bpy.data` `bpy.ops` `bpy.props`（属性）布尔属性（复选框）枚举属性（下拉列表）浮点属性（十进制滑块）整型属性整数滑块子类型‘PERCENTAGE’（整数百分比滑块）指针属性自定义轮询函数用于过滤对象类型字符串属性（文本输入）子类型‘FILE_PATH’（带打开文件对话框的文本输入）子类型‘NONE’（纯文本输入）`bpy.types.Panel` `bpy.types.Scene`

### C

上下文 `bpy.context` 上下文覆盖可选匹配区域 X 可选匹配区域中显示的图像覆盖窗口管理器模式处理程序计时器便利变量横截面段数

### D

数据块图像数据块图像纹理保存到文件图像数据块（`bpy.data.images`）创建空白块从磁盘加载装饰器 `del_scene_vars()` Dyntopo

### E

边缘倒角 `bpy.ops.mesh.bevel` 旋转边缘组单个边缘边缘环桥接 `bmesh` `bpy.ops.mesh.collapse_loop_to_close_hole` 确定两个环的相对位置挤出 `bpy.ops.mesh.extrude_region_move` 通过复制、移动、桥接塑形（通过改变方向和缩放）从面环找到边缘环环生成移动、添加和滑动环环切割和滑动偏移环滑动极点一次性选择所有边缘选择（`bpy.ops.mesh`）基于环基础边缘环选择（`bpy.ops.mesh`）一次性选择所有边缘基于环基础元素索引显示空创建在 Python 中图像空背景图像，在 Python 中创建在 Python 中，没有图像数据引用图像，在 Python 中重命名错误处理 `RuntimeError` 事件键事件定时事件类型，‘DOWN_ARROW’（键）值，‘RELEASE’ 扩展受众 Blender 扩展平台案例研究常见问题解答作为免费软件公告、产品发布公告、更新通讯列表招募测试人员征求反馈征求证词调查导入安装许可 GPL 手册营销软件包 Blender 命令行工具 `blender_manifest.toml` 付费订阅好处关注点定价多级定价产品列表演示视频标签图像关键词样本结果屏幕截图键总结（电梯简报）标语视频促销创建个人品牌折扣、优惠券代码折扣、假日销售折扣、参与市场站内销售折扣、注册优惠开放测试征求反馈征求评论征求评论通过教程支持时间轴 UI 面板 Wiki 在位挤出

### F

面 内嵌单个区域连接法线访问翻转使一致起点单个区域撕裂角索引分割面环找到包围它的两个边缘环选择每隔一个面

### G，H

GitHub GPL Grease Pencil（GP）将笔划转换为曲线对象将笔划投影到表面上检查帧中的笔划数量

### I，J

图像空导入从其他脚本导入 `__init__` 中的插件用于在文本编辑器中运行信息编辑器复制内容整个历史记录多次操作调用单个操作调用 `init_scene_vars()` 内嵌单个面区域

### K

刀片项目

### L

列表位置 3D 光标循环切割

### M

材质创建材质图像纹理图像纹理材质节点创建图像纹理材质预览网格创建空（占位符）网格数据边缘选择模式面选择模式面选择模式单独顶点选择模式网格元素边缘边角之间边缘环，终止（通过极点）面找到面角角点捕捉顶点极点，找到极点建模参考照片图像空修改器访问名称访问类型应用修改器应用整个修改器堆栈应用给定名称和类型的修改器布尔修改器差异通过 Python 修改修改设置示例，镜像修改器示例，细分曲面修改器使用 Python 创建新实例查找修改器设置的对应 Python API 属性 `subsurf` 保留尖锐边缘

### N

法线面法线顶点法线

### O

对象复制对象创建硬拷贝（可以独立编辑的副本）创建软拷贝（更改一个副本会更改所有其他副本）隐藏对象对象模式旋转（欧拉）访问应用变换修改比例应用变换修改变换操作添加为按钮添加到面板作为按钮 `bpy.ops` 作为按钮 `ImportHelper` 文件路径网格编辑 `bmesh` `bpy.ops.mesh` 模态键事件返回值定时事件轮询 Outset 单个面覆盖重叠指南隐藏指南轴地板网格 3D 光标关闭重叠

### P，Q

参数化建模 PEP8 双字符串字面量单枚举字符串引号极点轮询装饰器 `@classmethod` 原始形状 `bmesh` 圆锥立方体圆柱网格程序内容生成（PCG）桶生成分阶段进行立方体，从头开始生成部分圆顶网格参数调整从用户输入派生的参数调整纹理应用程序程序生成纹理应用程序接缝时间轴 UV 映射投影绘画先决条件 Python 装饰器 `@unique` `enum` `IntEnum` 通过值查找枚举 Python 控制台将脚本复制为脚本 Python 模块将您的自己的添加到 Blender Python

### R

参考 Python 注册() 调整沿法线缩放重新拓扑网格（四边形网格）

### S

场景变量通过 `context.scene` 访问当前值将它们添加为 UI 输入小部件将它们添加到面板 `bpy.props` 浮点属性字符串属性删除（`del <变量名称>`）指针属性自定义轮询函数用于过滤对象类型截图屏幕空间 `bl_category` `bl_region` `bl_space_type` 脚本受众从命令行运行脚本参数背景标志解析参数将输出保存为 blend 文件脚本工作区雕刻接缝放置有机对象用于刚性对象接缝搜索框另请参阅上下文风格化之字形细分曲面保持尖锐通过切割额外环倒角使用 2 段系统控制台打印值到系统控制台

### T

模板文件创建您自己的文本对象清除文本创建曲线（类型“FONT”）对齐正文填充模式推导相对位置字体颜色（材质漫反射颜色）隐藏纹理程序生成纹理应用程序纹理绘制克隆画笔画笔半径从画笔槽克隆图像克隆索引单个图像笔划投影绘画操作 3D 光标工具生成工具辅助工具工具提示 Python 工具提示从工具提示复制 Python 函数拓扑变换收缩/膨胀元组

### U

UI 图像编辑器 `ImportHelper` 文件路径嵌套屏幕层次结构窗口、屏幕、区域、区域屏幕区域最大化屏幕区域拆分屏幕区域选择网格滴管工具 UV 编辑器注销() UV 映射活动渲染活动 UV 映射索引通过手动自动化管道活动图像编辑器设置编辑器中显示的图像步骤列表材料、着色器节点树创建节点编辑节点图像纹理链接节点从视图投影操作投影绘画应用程序检索 UV 映射索引保存到文件导出 UV 布局接缝放置 UV 编辑器获取 UV 编辑器的引用获取 UV 编辑器的引用，区分多个打开的 UV 编辑器实时展开设置编辑器中显示的图像设置配置在常规设置中配置在常规设置中，`SpaceImageEditor.<设置>`设置配置在常规设置中，`SpaceUVEditor.<设置>`设置配置在常规设置中，`ToolSettings.<设置>`设置拆分屏幕区域以创建 UV 编辑器粘性选择模式自动更新 UV 拉伸颜色视图 UV 同步选择视图适合 UV 编辑器区域类型区域 `ui_type` 空间类型视图适合

### V，W，X，Y，Z

向量向量之间角度位移位移方向将一个对象移动到另一个对象的位置使用它们之间的位移移动对象作为对象位置偏移沿轴（索引 0 是 X，索引 1 是 Y，索引 2 是 Z）顶点倒角 `bpy.ops.mesh.bevel` 双重，访问 `bmesh.ops.find_doubles` 双重，移除 `bmesh.ops.weld_verts` `bpy.ops.mesh.remove_doubles` 松散顶点移除合并 `bmesh.ops.weld_verts` `bpy.ops.mesh.merge` 法线访问极点视口，3D 视口显示颜色边缘顶点网格对象隐藏、取消隐藏对象隐藏取消隐藏视图访问旋转作为四元数透视或正交旋转通过四元数视图与全局轴对齐（数字键盘 1 到 9）视图距离 3D 视口、视口调整视图以帧选择背面裁剪更改视图轴帧视图在所选内容上材质预览着色材质预览设置调整法线长度着色显示面法线显示网格元素索引显示顶点法线