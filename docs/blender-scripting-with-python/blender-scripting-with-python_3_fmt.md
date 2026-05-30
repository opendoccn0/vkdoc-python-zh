# 3. 网格建模基础

网格建模是一个复杂且通常耗时的工作过程。如果您每次创建新模型时都重复相同的步骤，例如配置特定的修改器序列或创建相同的材质堆栈，自动化这些任务可以节省您的时间并使过程更加愉快。

利用 Blender Python API，您可以快速自动化创建低多边形资产，用于原型设计游戏关卡或电影项目。如果您是有限访问艺术家的独立开发者，通过编程方式编辑或生成模型可以帮助您获得启动项目所需的基本资产。

在本章中，我将向您展示如何使用 Blender Python API 内置模块 `BMesh` 和 `bpy.ops` 访问、创建和编辑网格对象。到本章结束时，您将使用 Python 从头开始生成自己的自定义桶形网格，并通过更改脚本参数产生许多有趣的变体。

## 访问网格对象

当你想要创建用于操作网格的脚本时，第一步是获取你想要编辑的对象的引用。每次运行插件时，都会传递一个 `context` 变量，其中包含一些背景信息，例如插件调用的屏幕区域以及与当前工作区中可访问的对象相关的数据。例如，如果你打开了默认的启动 `*.blend` 文件，你可以通过 `context` 从当前场景获取名为 `"Cube"` 的对象的引用，并将其存储在一个名为 `cube` 的变量中，以便稍后访问该对象。

```
cube = context.scene.objects["Cube"]
```

然而，如果你试图查找的对象不存在，你会得到一个 `KeyError`。因此，在使用 `find` 方法首先验证具有给定名称的对象是否存在于容器中，然后再检索它是一个好主意，如列表 3-1 所示。（记住，如果你要在操作类之外（例如，在内置的 Python 控制台中）尝试这两行代码，你必须使用 `bpy.context` 而不是仅仅使用 `context`。）

```
if context.scene.objects.find("Cube") >= 0:
    cube = context.scene.objects["Cube"]
```

如果找到了具有给定名称的对象，`find` 将返回该对象在场景中的索引（从 0 开始编号）。如果没有匹配项，`find` 将返回-1。

虽然使用 `find` 是验证对象存在的好方法——你不应该**存储** `find` 返回的对象索引并在稍后使用它来访问对象，因为当 Blender 运行时，对象的索引可能会改变，例如，当向同一容器添加、重命名或删除其他对象时。

引用对象最安全的方法是调用 `find` 以验证对象的存在，然后使用对象名称或 `find` 返回的索引在调用 `find` 并将引用分配给变量后立即获取对该对象的引用，通过该变量访问或修改对象，直到你的插件或操作调用结束。

一旦你获得了对象的引用，你就可以通过该引用访问其属性，例如使用点符号访问其名称，如 `cube.name`。一个重要的属性是 `<object>.type`，它告诉你对象持有的数据类型。例如，一个包含网格数据的对象将具有类型 `'MESH'`。其他可能的类型是 `'CURVE'`、`'CAMERA'`、`'EMPTY'` 等等。基本上，你在对象模式（*Shift-A*）中看到的*添加*菜单中的所有内容都是 Blender 中可能的对象类型。

你可以通过 `bpy.data` 模块以非常类似于通过 `bpy.context.scene` 的方式访问对象，如列表 3-2 所示。

```
if bpy.data.objects.find("Cube") >= 0:
    cube = bpy.data.objects["Cube"]
```

`bpy.data` 包含来自 `.blend` 文件的所有内容，包括当前未使用的那些，例如未应用于任何模型的材质。相比之下，`bpy.context.scene` 只包含你在场景中当前交互的对象。

因此，使用 `bpy.data` 或 `bpy.context.scene` 来访问对象的选择将取决于你的脚本需要完成什么。例如，如果你正在制作一个帮助用户在 3D 视图中交互式编辑对象的插件，你将想要使用 `bpy.context.scene` 来访问对象。另一方面，如果你正在制作一个生成网格的插件，用户可以在稍后将其添加到场景中，你将保存网格对象到 `bpy.data`。

## 选择对象和设置对象交互模式

在建模会话期间，有时你必须切换到不同的交互模式，以便访问 Blender 中的不同功能集，例如*编辑模式*用于环切或*雕刻模式*用于添加多分辨率细节。此外，某些建模任务只能在某些模式下执行；例如，你只能在对象模式下应用修改器或变换。因此，在开发插件时了解如何在 Python 中切换模式很重要。

更改对象交互模式的一个简单方法是使用操作 `bpy.ops.object.mode_set(mode=<mode>)`，其中 `<mode>` 是一个 `Enum` 字符串，指示要切换到的模式，例如 `'EDIT'`、`'OBJECT'`、`'SCULPT'` 等等。`bpy.ops.object.mode_set` 操作符，像大多数 `bpy` 操作符一样，作用于活动对象以及场景中当前选中的任何其他对象。

列表 3-3 中的 `change_obj_to_edit_mode` 函数显示了如何将具有给定名称的网格对象设置为活动对象并将其切换到*编辑模式*。你可以下载包含此函数的脚本文件 `change_obj_mode.py`。**本书的源代码可在 GitHub 上通过本书的产品页面获取，位于** [**www.apress.com/979-8-8688-1126-5**](http://www.apress.com/979-8-8688-1126-5)**]。**

```
def change_obj_to_edit_mode(mesh_obj_name: str):
    for obj in bpy.context.scene.objects:
        obj.select_set(False)
    if mesh_obj_name and \
            bpy.context.scene.objects.find(mesh_obj_name) >= 0:
        mesh_obj = bpy.context.scene.objects[mesh_obj_name]
        if mesh_obj.type == 'MESH':
            bpy.context.view_layer.objects.active = mesh_obj
            bpy.ops.object.mode_set(mode='EDIT')
```

由于 `bpy.ops.object.mode_set(mode=<mode>)` 将尝试在活动对象以及场景中当前选中的任何其他对象上切换模式，我们必须遍历场景中的所有对象，并通过 `obj.select_set(False)` 切换每个对象的选中状态。

接下来，使用 `if mesh_obj_name`，我们检查 `mesh_obj_name` 不是 `None`，然后调用 `bpy.context.scene.objects.find(mesh_obj_name)` 以查看是否存在具有该名称的对象（在场景中）——如果存在，`find` 返回的索引将大于等于 0，在这种情况下，我们继续获取对该对象的引用并将其存储在变量 `mesh_obj` 中。

在将 `mesh_obj` 切换到编辑模式之前，我们需要检查它是否是网格对象（`mesh_obj.type == 'MESH'`），因为尝试将非网格对象切换到编辑模式可能会导致 `TypeError`。

一旦我们知道 `mesh_obj` 是网格对象，我们就将其设置为活动对象，并调用 `bpy.ops.object.mode_set(mode='EDIT')` 将其切换到编辑模式。

注意

使用 `None` 参数调用 `find` 将导致 `SystemError`；因此，在调用 `find` 之前，你必须检查字符串是否为 `None`。

你会注意到，通过 Blender 的 UI（这是好事）切换到对象不存在的模式是不可能的。例如，在默认的启动 `*.blend` 文件中，如果你选择灯光，它是一个灯光对象，模式下拉菜单中只有对象模式可用；因此，不可能将灯光切换到编辑模式。

然而，在 Python 中，没有阻止你调用 `bpy.ops.object.mode_set(mode='EDIT')` 来切换没有编辑模式的对象；因此，你必须在使用 `bpy.ops.object.mode_set` 之前检查对象类型。

同样，在调用它们之前，你必须检查对象是否与 `bpy.ops` 操作符兼容（例如，对象是适当类型的，处于该操作符可以编辑的模式等）。

对于网格对象，您可以使用 `bpy.ops.object.editmode_toggle()` 在它当前的模式和编辑模式之间切换。这在建模过程中需要在两种模式之间来回切换时非常有用，例如切换到对象模式应用修改器，然后回到编辑模式对网格进行更多编辑，依此类推。

当然，您可以将 `change_obj_to_edit_mode` 通用化成一个函数，该函数将对象设置为任何给定模式，而不仅仅是编辑模式，通过引入两个额外的参数，`obj_type`（要切换模式的对象类型）和 `mode_to_set`（要切换到的模式），如示例 3-4 所示。

```
def change_obj_to_mode(obj_name: str, obj_type, mode_to_set):
    for obj in bpy.context.scene.objects:
        obj.select_set(False)
        if obj_name and bpy.context.scene.objects.find(obj_name) >= 0:
            obj = bpy.context.scene.objects[obj_name]
            if obj.type == obj_type:
                bpy.context.view_layer.objects.active = obj
                bpy.ops.object.mode_set(mode=mode_to_set)
```

**Listing 3-4**
将指定名称和类型的对象设置为活动对象，并切换到所需模式

您不需要检查要切换模式的对象类型是否为 `'MESH'`，而是检查它是否为传入的类型。您不需要使用 `bpy.ops.object.mode_set` 并将 `mode='EDIT'` 作为参数调用，而是使用 `mode=mode_to_set` 作为参数调用。

您可以在 Blender Python API 文档中查找 `obj_type` 的可能值，在 *Object Type Items* 下，在 `https://docs.blender.org/api/current/bpy_types_enum_items/object_type_items.html#rna-enum-object-type-items`。`mode_to_set` 的可能值在 *Object Mode Items* 下，在 `https://docs.blender.org/api/current/bpy_types_enum_items/object_mode_items.html#object-mode-items`。

**注意**

您应该避免使用 `bpy.ops.object.select_all` 操作符来切换场景中所有对象的选中状态，因为它需要非常严格的上下文才能运行（场景中的所有对象都必须在对象模式中）。

## 添加内置原生物体

有时，从 Blender 的内置原生物体之一开始建模会比你从头开始更方便。例如，当您正在建模一个其基本结构类似于原生物体的对象时，例如大致为圆柱形的消防栓或主要是球形的圣诞装饰品，从这些基本形状之一开始建模可能会节省您一些工作。当您只是想用简单的形状测试材料或需要快速创建一些粗糙的资产来填充原型游戏关卡时，原生物体也非常方便。

添加原生物体的内置操作符是

```
bpy.ops.mesh.primitive__add()
```

您可以在对象模式下的 *Add (Shift-A)* ➤ *Mesh* 菜单或编辑模式下的 *Mesh (Shift-A)* 菜单中使用任何可用的形状，只需将 `<type>` 替换为小写类型名称。

例如，您可以使用以下操作符调用将 *Suzanne* 网格（Blender 的吉祥物猴子）添加到当前场景：

```
bpy.ops.mesh.primitive_monkey_add()
```

当在对象模式下调用时，将创建一个新的网格对象，并带有匹配名称的新网格数据——例如，使用 `bpy.ops.mesh.primitive_monkey_add()` 添加猴子形状将创建名为 `bpy.context.scene.objects["Suzanne"]` 的对象，并带有名为 `bpy.data.meshes["Suzanne"]` 的网格数据。相比之下，当在编辑模式下调用并添加原生物体到当前活动对象的网格数据中时，不会创建对象。

由于原生物体添加操作符的所有参数都有默认值，因此当您不提供任何参数时调用它们，例如在先前的示例中，网格将创建在默认大小和配置中，并添加到视口中的 3D 光标当前位置（与通过在对象模式下的 *Add (Shift-A)* ➤ *Mesh* 或编辑模式下的 *Mesh (Shift-A)* 手动添加形状时相同）。

正如您将在本节后面看到的那样，向某些操作符提供可选参数将使您能够更好地控制创建的形状的轮廓和大小，例如环面内外半径。只需记住在这种情况下使用关键字参数，如 `location=(1, 2, 3)` 而不是 `(1, 2, 3)`。

跨不同原生物体添加操作符的常见参数是 `location` 和 `enter_editmode`。例如，您可以使用以下操作符调用添加一个名为 `"Icosphere"` 的 ico 球体（由三角形面组成的球体）和默认半径，位于 `(1, 2, 3)`：

```
bpy.ops.mesh.primitive_ico_sphere_add(location=(1, 2, 3),
                                      enter_editmode=True)
```

`location` 参数接受要创建网格的 X、Y 和 Z 坐标，可以是三个数字的元组，如 `(1, 2, 3)`，或 `Vector` 实例，如 `Vector((1, 2, 3))`（`Vector` 是 Blender Python 内置模块 `mathutils` 下的一个类型）。当在对象模式下调用操作符并 `enter_editmode` 设置为 `True` 时，网格将在创建后立即切换到编辑模式。使用这两个参数，您可以在所需位置创建一个原生物体，并通过一个操作符调用立即开始编辑它，这非常方便。

一些操作符有用于控制几何形状大小和密度的可选参数。以下是为创建一个名为 `"Cylinder"` 的圆柱体和一个名为 `"Sphere"` 的 uv 球体以及各种可选参数值的示例：

```
bpy.ops.mesh.primitive_cylinder_add(vertices=8, radius=2.0,
                                     depth=0.5, end_fill_type='NGON')
bpy.ops.mesh.primitive_uv_sphere_add(radius=3.5,
                                      segments=16, ring_count=8)
```

第一行创建了一个高度为 0.5 单位的圆柱体（`depth=0.5`），每个端盖都有八个顶点，半径为 2。第二行创建了一个半径为 3.5 的 uv 球体，由 16 个经向和 8 个纬向段组成。

您可以从先前的示例中看到，Blender 很不幸没有为原生物体遵循一致的命名约定——ico 球体默认命名为“Icosphere”，而 uv 球体默认命名为“Sphere”——因此请谨慎假设对它们的引用。幸运的是，您可以通过在对象模式下将它们添加到视口中并检查场景集合中出现的名称来轻松地找出原生物体的默认名称。

请记住，您也可以使用对象模式下的 *Add (Shift-A)* ➤ *Mesh* 或编辑模式下的 *Mesh (Shift-A)* 将原生物体添加到 3D 视口，并检查信息编辑器以查看调用的操作符及其关键字参数的名称和默认值。

如果在对象模式下多次调用相同的原生物体添加操作符，并且创建的对象保留其默认名称，则第一个之后的实例将默认采用 `<name of primitive>.xxx` 的命名约定，其中 `xxx` 是从 001 开始的三位数。例如，如果您连续三次添加一个立方体而不重命名它们，第一个立方体将命名为“Cube”，第二个“Cube.001”，第三个“Cube.002”，依此类推。

## 防止重复添加原语

让我们创建一个名为 `creating_and_editing_mesh_objs.py` 的新脚本文件，并输入列表 3-5 中的代码。我们将继续在本章的其余部分引用和构建此脚本。或者，您可以下载脚本的完整版本以供参考。本书的源代码可在 GitHub 上通过本书的产品页面获取，页面地址为 [www.apress.com/979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5)。首先，我们将导入 `add_cone_once()`（列表 3-5）以及其他我们在本章中编写的函数所需的各个模块。

```
import bpy
import bmesh
from mathutils import Vector
from math import cos, pi, radians, sin

def add_cone_once(context, location=(0, 0, 0), vertices=8,
                  radius1=2.0, depth=3.0):
    if context.scene.objects.find("Cone") < 0:
        if context.view_layer.objects.active is not None:
            bpy.ops.object.mode_set(mode='OBJECT')
        bpy.ops.mesh.primitive_cone_add(location=location,
                                        vertices=vertices,
                                        radius1=radius1,
                                        depth=depth)
```

**列表 3-5**
在添加圆锥原语之前检查场景中是否存在名为“Cone”的对象

`add_cone_once` 函数会在场景中不存在名为 `"Cone"` 的对象时向场景添加圆锥原语。函数首先调用 `find` 并检查返回的索引是否小于 0（表示不存在该名称的对象），在这种情况下，它将继续检查是否存在活动对象，如果存在，则将其切换到对象模式，以便可以调用 `bpy.ops.mesh.primitive_cone_add` 来创建一个新的圆锥对象（而不是向活动对象添加更多几何体）。`bpy.ops.mesh.primitive_cone_add` 使用关键字参数 `vertices`（指定组成圆锥底部的顶点数）、`radius1`（指定圆锥底部的半径）和 `depth`（指定圆锥的高度）进行调用。

注意

只有当场景中存在有效活动对象，并且对象模式是其可用交互模式之一时，您才能调用 `bpy.ops.object.mode_set(mode='OBJECT')`，否则您将收到错误 `RuntimeError: Operator bpy.ops.object.mode_set.poll() Context missing active object`。

您可以通过调用 `add_cone_once` 如下创建一个高度为 5.0 单位、底部由 16 个顶点组成、半径为 3.0 的圆锥：

```
add_cone_once(bpy.context, (1, 2, 3), 16, 3.0, 5.0)
```

注意

原语圆锥底部的半径关键字参数为 `radius1`，结尾的 1 不是笔误。圆锥是圆柱的退化情况，因此它只有一个半径而不是两个。

## 访问对象位置和移动对象

有时，您可能需要构建一个包含多个对象且彼此相对定位的场景。例如，您可能使用咖啡桌模型的定位作为放置沙发和灯具模型的参考点。为了动画化像宇宙飞船或战斗机这样的硬表面模型，您可能需要使用约束和对象之间的相对偏移来设置机械装置。

在本节中，我将向您展示如何使用 Python 访问对象位置、移动对象以及计算对象之间的方向偏移和中点。

让我们转到脚本工作区并确保视口处于对象模式。将以下代码输入到内置的 Python 控制台中，以向场景添加圆锥原语并显示其 `location`：

```
>>> bpy.ops.mesh.primitive_cone_add(location=(0, 0, 0), radius1=4, depth=5)
{'FINISHED'}
>>> cone = bpy.context.scene.objects["Cone"]
>>> cone.location
Vector((0.0, 0.0, 0.0))
```

对象的位置存储在其 `location` 变量下，作为一个 `Vector`。`Vector` 的三个元素分别代表其 X、Y 和 Z 坐标。内置的 Python 控制台自动为您导入 `Vector` 类型。如果您在 Python 控制台中向上滚动，您会看到以下行：

```
Convenience Imports:   from mathutils import *; from math import *
```

如果您在脚本中使用 `Vector`，则需要自己在文件顶部导入它，如下所示：

```
from mathutils import Vector
```

注意

根据 Blender Python 的官方建议，您应该仅从模块中导入所需的类型。例如，模块 `mathutils` 包含各种类型，如 `Euler`、`Matrix`、`Vector` 等。如果您只需要 `Vector` 用于脚本，您应该编写 `from mathutils import Vector` 以仅导入 `Vector` 类型，而不是使用通配符导入 `from mathutils import *`，这将导入 `mathutils` 中的所有内容。

您可以像使用 Python `list` 一样访问 `Vector` 的各个元素。例如，`Vector v` 的第一个元素是 `v[0]`，第二个是 `v[1]`，第三个是 `v[2]`。利用这一点，您可以通过对每个轴上的 `location` 添加偏移量来移动对象。

在 Python 控制台中输入以下行，将圆锥对象沿 X 轴移动 1.5 个单位，沿 Y 轴移动 -2.0 个单位，沿 Z 轴移动 3.0 个单位。在输入每一行时，观察视口中的效果：

```
>>> cone.location[0] += 1.5
>>> cone.location[1] -= 2
>>> cone.location[2] += 3
```

让我们看看移动后圆锥的位置。在提示符处输入变量名（不进行赋值）并按 Enter 键将简单地打印其当前值：

```
>>> cone.location
Vector((1.5, -2.0, 3.0))
```

您可以对 `Vector` 实例进行算术计算，就像对数字进行计算一样。您可以添加 `Vector` 实例，从它们中减去，或者甚至将一个 `Vector` 乘以一个数字以按该数字缩放 `Vector` 的长度。让我们创建两个 `Vector` 实例并将它们存储在变量 `v1` 和 `v2` 中，然后对它们进行一些数学运算。继续在 Python 控制台中输入以下行以查看其效果：

```
>>> v1 = Vector((1, 2, 3))
>>> v2 = Vector((4, 5, 6))
>>> v1 + v2
Vector((5.0, 7.0, 9.0))
>>> v1 - v2
Vector((-3.0, -3.0, -3.0))
>>> 5 * v1
Vector((5.0, 10.0, 15.0))
```

您会注意到 `v1 + v2` 以逐元素的方式将两个 `Vector` 实例相加，就像 `(1+4, 2+5, 3+6)`，同样 `v1 - v2` 结果为 `(1-4, 2-5, 3-6)`，而 `5 * v1` 将 `v1` 的每个元素乘以 `5`，就像 `(1*5, 2*5, 3*5)`。

`Vector` 实例使用一个包含三个数字的 `tuple` 作为单个参数进行初始化。因此，在创建 `Vector` 时，您必须使用两组括号——内括号定义 `tuple`，外括号定义 `Vector`。

注意

元组是 Python 中用于存储数据集合的类型。就像 Python 列表一样，元组是有序的，并且允许重复元素。不同之处在于，一旦初始化列表，就可以修改它（添加或删除元素），但无法对元组进行修改。元组以括号开始/结束，例如，`my_tuple = (1, 2, 3)`。列表以方括号开始/结束，例如，`my_list = [1, 2, 3]`。你可以使用索引访问元组或列表中的元素。第一个元素的索引为零，例如，`my_tuple[0]`。最后一个元素的索引为`<元组或列表长度>- 1`，例如，`my_tuple[2]`，但也可以使用`my_tuple[-1]`来访问。

利用以下事实：当两个`Vector`实例相加时，它们的元素在每轴上组合（一个`Vector`的零元素加到另一个的零元素上，依此类推），你可以定义一个位移`Vector`，以一次沿所有三个轴移动对象：

```
>>> cone.location
Vector((1.5, -2.0, 3.0))
>>> cone.location += Vector((-1.5, 2, -3))
>>> cone.location
Vector((0.0, 0.0, 0.0))
```

现在你已经学会了向量操作的基础知识，你可以使用向量数学来找到两个对象位置之间的中点。将以下代码输入 Python 控制台，向场景中添加第二个对象（一个原始的 uv 球体），并尝试一下：

```
>>> bpy.ops.mesh.primitive_uv_sphere_add(location=(1, 2, 3))
{'FINISHED'}
>>> sphere = bpy.context.scene.objects["Sphere"]
>>> cone.location = Vector((4, 5, 6))
>>> mid_point = (sphere.location+cone.location)/2.0
>>> mid_point
Vector((2.5, 3.5, 4.5))
```

你已经创建了一个位置为(1, 2, 3)的 uv 球体，并将`cone`移动到位置`(4, 5, 6)`。然后通过添加和平均它们的定位向量来计算两个对象的中点。

下一个示例展示了如何通过计算它们偏移`Vector`（即从另一个对象的位置减去一个对象的位置的结果）的长度来找到两个对象之间的距离。首先在场景中添加一个原始的`cylinder`对象到位置(-4, -5, -6)，将`cone`移动到(3, 2, 1)，然后从`cone`的位置减去`cylinder`的位置以获取两个对象之间的偏移`Vector` v：

```
>>> bpy.ops.mesh.primitive_cylinder_add(location=(-4, -5, -6))
{'FINISHED'}
>>> cylinder = bpy.context.scene.objects["Cylinder"]
>>> cone.location = Vector((3, 2, 1))
>>> v = cone.location - cylinder.location
>>> v
Vector((7.0, 7.0, 7.0))
```

`cone`和`cylinder`之间的距离等于`Vector v`的长度。很酷，不是吗？

```
>>> distance = v.length
>>> distance
12.12435565298214
```

由于`v`也是从`cylinder`到`cone`的偏移（或位移）向量，你可以将`v`加到`cylinder`的位置上，将`cylinder`移动到与`cone`相同的位置：

```
>>> cylinder.location += v
>>> cylinder.location
Vector((3.0, 2.0, 1.0))
>>> cone.location
Vector((3.0, 2.0, 1.0))
```

请注意，当你从向量中减去时，例如，`v3 = v1 - v2`，结果向量`v3`的方向是从`v2`到`v1`。

让我们通过从其`location`中减去`v`来将`cylinder`移回原来的位置：

```
>>> cylinder.location -= v
>>> cylinder.location
Vector((-4.0, -5.0, -6.0))
```

我们现在将计算从`cone`到`cylinder`的位移`Vector v_opp`：

```
>>> v_opp = cylinder.location - cone.location
>>> v_opp
Vector((-7.0, -7.0, -7.0))
```

`v_opp`的方向与`v`相反。然后你可以将`v_opp`加到`cone`的`location`上，将`cone`移动到与`cylinder`相同的位置：

```
>>> cone.location += v_opp
>>> cone.location
Vector((-4.0, -5.0, -6.0))
```

## 向对象添加修改器并更改修改器设置

*修改器*是 Blender 建模中的基本工具，它允许你以非破坏性的方式编辑网格对象，并在提交之前预览更改。有几种不同类别的修改器用于不同的任务，例如生成额外的几何形状、变形网格以及模拟布料和流体等粒子。你可以在 Python 中像这样向网格对象添加修改器：

```
modifier_instance = <object>.modifiers.new(<modifier instance name>, <MODIFIER TYPE>)
```

`<object>`是你添加修改器的网格对象，`<modifier instance name>`是一个字符串，用于命名修改器实例，以便以后可以引用它，`<MODIFIER TYPE>`是一个全部大写的`Enum`字符串，表示修改器类型，例如`'MIRROR'`、`'SUBSURF'`等。你可以在鼠标悬停在*属性编辑器*下*修改器选项卡*下的*添加* *修改器*菜单项的提示中找到`<MODIFIER TYPE>`，如图 3-1 所示。

![img/636976_1_En_3_Fig1_HTML.jpg](img/636976_1_En_3_Fig1_HTML.jpg)

该图像显示了 Blender 软件的两个面板界面。左面板突出显示了属性编辑器中的“添加修改器”按钮，编号为 2，左侧的工具栏标记为 1。右面板显示“添加修改器”下的下拉菜单，聚焦于“生成”类别，标记为 3。“Remesh”选项被选中，其工具提示解释了它添加了一个程序操作来生成新的网格拓扑，编号为 4。

图 3-1

查找修改器的`<MODIFIER TYPE> Enum`字符串。首先选择一个网格对象作为活动对象，然后（1）转到属性编辑器 ➤ 修改器选项卡。（2）点击添加修改器。（3）将鼠标光标悬停在“生成”上以展开它。（4）将鼠标光标悬停在 Remesh 上，将显示包含其`<MODIFIER TYPE> Enum`字符串的工具提示，在本例中为`'REMESH'`

一旦创建了一个修改器实例，就可以通过 Python 脚本来更改*属性编辑器* ➤ *修改器选项卡*中可见的每个设置。图 3-2 显示了查找与镜像修改器的*合并距离*对应的 Python 变量的示例。

![img/636976_1_En_3_Fig2_HTML.jpg](img/636976_1_En_3_Fig2_HTML.jpg)

该图像显示了 3D 建模软件界面的两个截图，重点关注“镜像”修改器设置。在左侧，已选中“合并”选项，距离为 0.001 米被突出显示。在右侧，显示了一个工具提示，解释“合并距离”为镜像顶点合并的距离，包括设置合并阈值的 Python 命令。

让我们通过几个使用 Python 创建和配置修改器的示例来工作。*镜像修改器*实例创建了一个网格的镜像副本，该副本跨越另一个对象或一个或多个给定的轴。它通常用于建模具有某种对称度的主题。

从默认的`*.blend`文件开始，打开脚本工作区，确保 3D 视图处于对象模式，然后在 Python 控制台中输入以下命令，向场景中添加一个原始的`cone`对象和一个镜像修改器：

```
>>> bpy.ops.mesh.primitive_cone_add(location=(0, 0, 0), radius1=4, depth=5)
{'FINISHED'}
>>> cone = bpy.context.scene.objects["Cone"]
>>> cone_mirror_mod = cone.modifiers.new("mirror_mod", 'MIRROR')
```

你可以转到*属性编辑器* ➤ *修改器选项卡*来验证是否已向`cone`添加了一个名为`mirror_mod`的镜像修改器实例。

由于您已将修饰符实例分配给变量 `cone_mirror_mod`，您可以通过它更改修饰符的设置。让我们尝试一下。在将以下每个命令输入到 Python 控制台时，请留意 *属性编辑器* ➤ *修饰符选项卡* 下的 `mirror_mod`。您应该会立即在 UI 中看到每个命令对应的设置更新。

```
>>> cone_mirror_mod.show_in_editmode = False
>>> cone_mirror_mod.use_clip = True
>>> cone_mirror_mod.use_axis[0] = False
>>> cone_mirror_mod.use_axis[1] = False
>>> cone_mirror_mod.use_axis[2] = True
```

通过 `cone_mirror_mod`，您已关闭在编辑模式下显示修饰符效果选项。然后，您勾选了“裁剪”复选框以启用裁剪，这样两个镜像的一半就不会穿过镜子，而是在它们的中线处被裁剪。此外，您将修饰符设置为关于 Z 轴镜像，但不关于 X 或 Y 轴。

另一种常用于网格建模的通用修饰符是细分曲面修饰符（Subsurf）。细分曲面是一种通过递归细分从较粗的网格计算平滑表面的技术。以下是如何在之前练习中的 `cone` 对象上设置细分曲面修饰符实例并配置其设置的示例：

```
>>> cone_subsurf_mod = cone.modifiers.new("subsurf_mod", 'SUBSURF')
>>> cone_subsurf_mod.subdivision_type = 'SIMPLE'
>>> cone_subsurf_mod.levels = 2
>>> cone_subsurf_mod.render_levels = 3
>>> cone_subsurf_mod.show_on_cage = True
```

我们向对象 `cone` 添加了一个名为 `"subsurf_mod"` 的细分曲面修饰符，并将修饰符实例分配给变量 `cone_subsurf_mod`，以便我们稍后可以引用它。细分算法设置为“简单”。在 3D 视口（“视口级别”）中预览的细分次数设置为 2，而在渲染时设置为 3（“渲染”）。调整编辑笼以匹配修饰符结果的选项已开启。

现在，您已经熟悉了使用现有对象和内置原语的基本方法，我将向您展示如何使用 Python 创建新的网格对象。

## 创建新的网格对象

有时，从现有网格的副本创建新对象是有意义的，这样新对象就可以独立编辑，而不会影响原始对象。您可能会使用这种设置的场景是，当您想创建几个相似但非相同对象，并且需要能够独立编辑这些对象时。例如，假设您正在创建一个游戏道具库，其中包括几把具有类似基本形状但不同手柄和装饰的剑。您可能首先制作一个简单的剑网格，然后基于简单的剑的副本制作一个更复杂的变体，依此类推。

图 3-6 中所示的 `get_object_hard_copy` 函数返回一个从传入对象网格数据硬拷贝创建的新对象。随后，新对象可以独立编辑，而不会影响原始对象。将此函数添加到您的 `creating_and_editing_mesh_objs.py` 复制中，或查找下载版本。

```
def get_object_hard_copy(context, obj):
    context.view_layer.objects.active = obj
    bpy.ops.object.mode_set(mode='OBJECT')
    obj_copy = bpy.data.objects.new(
        name=(obj.name+"_hard_copy"),
        object_data=obj.data.copy())
    context.collection.objects.link(obj_copy)
    return obj_copy
```

Listing 3-6
创建给定网格对象的硬拷贝（可以独立编辑），并将其链接到给定上下文的集合

在复制其网格数据之前，该函数将传入的对象`obj`设置为活动对象，以便将其切换到对象模式——这是因为如果`obj`之前处于编辑模式，则在将`obj`切换到对象模式时，所有编辑都将被强制执行，这确保了在复制时其网格数据是最新的。

接下来，我们调用`obj.data.copy()`来创建`obj`的网格数据的副本，并使用它来构建一个以`obj`命名并带有后缀“_hard_copy”的新对象。新对象被链接到给定上下文的集合，以便在视口中显示。最后，返回对象的硬拷贝。

请注意，`obj.data`是`bmesh.types.BMesh`类型；因此，当您调用`obj.data.copy()`时，您是在调用`bmesh.types.BMesh.copy`（不要与Python的`copy.copy()`混淆）。

例如，在您的脚本中，您可以添加一个原始的`cone`对象，然后调用`get_object_hard_copy`来制作其硬拷贝，如下所示：

```
add_cone_once(bpy.context)
cone_hard_copy = get_object_hard_copy(bpy.context,
    bpy.context.scene.objects["Cone"])
```

在创建后，`cone_hard_copy`将与`cone`完全相同。但是，如果您尝试编辑`cone`或`cone_hard_copy`中的任何一个，您会看到这两个对象是独立的，对其中一个所做的更改不会影响另一个。

在某些情况下，您可能想要创建多个指向相同网格数据的对象。当您通过这些对象中的任何一个编辑网格时，更改会自动传播到使用此网格数据的其余对象。

例如，假设您有一个打算放置在室内场景中各个位置的灯网格。您想要为房间产生一致的外观，因此所有灯的实例都应该看起来相同。通过创建多个共享相同网格数据的灯对象，您将能够一次性编辑灯网格，以反映场景中所有灯对象上的相同更改。

您可以将图3-6修改为使用给定对象的网格数据直接构建新对象（而不是使用其副本），如图3-7所示。

```
def get_object_soft_copy(context, obj):
    context.view_layer.objects.active = obj
    bpy.ops.object.mode_set(mode='OBJECT')
    obj_copy = bpy.data.objects.new(
        name=(obj.name+"_soft_copy"),
        object_data=obj.data)
    context.collection.objects.link(obj_copy)
    return obj_copy
```

Listing 3-7
创建给定网格对象的软拷贝（以便它共享相同的网格数据）并将其链接到给定上下文的集合

请注意，`obj.data`（即`obj`的网格数据）直接用作`bpy.data.objects.new`调用中的`object_data`参数。这创建了一个使用相同网格数据的新对象，其外观与`obj`完全相同。您对新对象网格所做的任何编辑都会自动传播到`obj`，反之亦然。

## 开始使用 BMesh

在本节中，我将向您展示三种使用Blender API内置模块`BMesh`的不同方法。第一种方法是编辑现有的网格数据，以便您可以在现有的模型上继续构建。第二种方法是从头创建网格，以便您可以按程序生成模型或在没有可借用网格数据的情况下进行。第三种方法是使用独立的`BMesh`实例作为草图板，以便在不立即将编辑应用到网格或作为快速替换多个对象网格数据的快捷方式。

### 访问或编辑现有网格

首先，我将向您展示如何根据现有网格数据初始化一个`BMesh`实例。您可以通过这种方式创建的`BMesh`实例添加和删除几何形状或对网格执行其他类型的编辑。

列表3-8定义了一个函数`bmesh_from_existing()`，该函数将一个原始的`cone`对象添加到场景中，然后通过`BMesh`实例`bm`创建其硬（独立）副本，然后对该副本进行缩放。将列表3-8添加到您的`creating_and_editing_mesh_objs.py`文件中，或者找到下载的脚本中的该函数。

```
def bmesh_from_existing():
    add_cone_once(bpy.context, (2, 3, 3), 16, 1.5, 5.0)
    cone = bpy.data.objects["Cone"]
    cone_copy = get_object_hard_copy(bpy.context, cone)
    cone_copy.location = cone.location + Vector((0, -6, 0))
    if bpy.context.view_layer.objects.active is not None:
        bpy.ops.object.mode_set(mode='OBJECT')
    bpy.context.view_layer.objects.active=cone_copy
    bpy.ops.object.mode_set(mode='EDIT')
    bm = bmesh.from_edit_mesh(cone_copy.data)
```

Listing 3-8
将一个原始的圆锥对象添加到场景中，创建一个硬（独立）副本，然后通过BMesh实例bm缩放副本

```
bmesh.ops.scale(bm, vec=(1, 2, 0.5), verts=bm.verts)
bmesh.update_edit_mesh(cone_copy.data)
bpy.ops.object.mode_set(mode='OBJECT')
```

该函数首先使用`add_cone_once`（来自列表3-5）在场景中添加一个原始的`cone`对象，然后使用`get_object_hard_copy`（来自列表3-6）创建`cone`的硬副本。如果已经有一个活动对象，则首先将其切换到对象模式，然后再创建`cone_copy`。

接下来，将`cone_copy`切换到编辑模式，并从其网格数据创建一个`BMesh`实例`bm`（注意，在您可以使用`bmesh.from_edit_mesh`与其网格数据一起调用之前，对象必须处于编辑模式）。您可以通过`bm`对`cone_copy`的网格执行任何类型的编辑。我们通过使用`BMesh`操作`bmesh.ops.scale`并使用比例因子1、2和0.5在X、Y和Z方向上缩放`cone_copy`来测试这一点。要缩放的顶点通过操作员的`verts`参数指定，该参数设置为`bm.verts`（`cone_copy`的所有顶点的序列），以整体缩放`cone_copy`。

通过`bm`对`cone_copy`执行的更改被缓存在`bm`上，直到您调用`bmesh.update_edit_mesh`以将更改刷新到`cone_copy.data`（这是`cone_copy`的网格数据）。您可以在编辑网格时增量调用`bmesh.update_edit_mesh`，或者完成所有更改后一次性调用它。

调用`bmesh_from_existing()`的结果如图3-3所示。左侧显示`cone`对象，右侧显示缩放的`cone_copy`。

![图3-3](img/636976_1_En_3_Fig3_HTML.jpg)

该图像显示在网格背景上有两个3D圆锥模型。左侧的圆锥更高且更窄，而右侧的圆锥更短且更宽。两个圆锥都具有光滑的灰色表面，并并排放置以进行比较。

图3-3
调用列表3-8中的`bmesh_from_existing()`的结果。左侧：原始`cone`对象。右侧：通过BMesh实例缩放200%的`cone`硬副本，Z方向缩放50%

### 从零开始构建网格

除了编辑现有网格外，您还可以使用`BMesh`从零开始生成网格。为此，您需要创建一个包含空占位符网格的对象，创建一个基于该占位符网格的`BMesh`实例，然后通过`BMesh`实例添加几何形状到网格——您可以将其视为在画架（对象）上设置画布（网格数据），然后使用画笔（`BMesh`实例）在画布上添加画笔触（顶点、边或面）。

这种技术与您想要通过放置单个顶点和边来手动创建模型非常相似——您首先添加一个内置的原始对象，然后删除所有顶点和边以设置空白对象，以便您可以逐个添加顶点。

我们将编写一个函数`get_placeholder_mesh_obj_and_bm()`，该函数创建一个包含空占位符网格的对象，以及一个用于修改它的`BMesh`实例，如列表 3-9 所示。

```python
def get_placeholder_mesh_obj_and_bm(context, name,
location=Vector((0, 0, 0))):
    mesh_placeholder = bpy.data.meshes.new(name=name)
    obj_placeholder = bpy.data.objects.new(name=name,
        object_data=mesh_placeholder)
    obj_placeholder.location = location
    context.collection.objects.link(obj_placeholder)
    for o in context.scene.objects:
        o.select_set(False)
    context.view_layer.objects.active = obj_placeholder
    bpy.ops.object.mode_set(mode='EDIT')
    bm = bmesh.from_edit_mesh(mesh_placeholder)
    return bm, obj_placeholder
```

列表 3-9
创建一个占位符网格对象和用于编辑它的`BMesh`实例

`get_placeholder_mesh_obj_and_bm()`首先创建一个空的网格数据块`mesh_placeholder`，然后使用它来创建一个新对象`obj_placeholder`，该对象具有`name`和`location`，这些值已传递进来。

接下来，该函数将`obj_placeholder`链接到场景，取消选择所有对象，然后将`obj_placeholder`设置为活动对象，并将其切换到编辑模式，以便可以创建一个用于编辑其网格数据的`BMesh`实例`bm`。之后，`bm`和`obj_placeholder`被返回。

有了创建占位符网格对象和用于编辑它的`BMesh`实例的函数，我们现在可以编写另一个函数`bmesh_from_scratch()`，以从头开始构建网格对象，如列表 3-10 所示。`bmesh_from_scratch()`展示了您如何通过其`BMesh`实例将几何形状添加到占位符对象。

```python
def bmesh_from_scratch():
    bm, obj_scratch = get_placeholder_mesh_obj_and_bm(
        bpy.context, "from_scratch", Vector((0,0,0)))
    bpy.ops.mesh.primitive_monkey_add(location=(0,-5,-5),
        rotation=(0,0,0), size=2.5)
    bpy.ops.mesh.primitive_monkey_add(location=(0,0,0),
        rotation=(0,0,radians(45)), size=2)
    bpy.ops.mesh.primitive_monkey_add(location=(0,5,5),
        rotation=(0,0,radians(90)), size=1.5)
    bmesh.update_edit_mesh(obj_scratch.data)
```

列表 3-10
创建一个占位符网格对象和用于编辑它的`BMesh`实例

`bmesh_from_scratch()`首先调用列表 3-9 中的`get_placeholder_mesh_obj_and_bm()`来创建一个空白网格对象`obj_scratch`和一个用于编辑它的`BMesh`实例`bm`。然后，通过`bm`，它通过调用`bpy.ops.mesh.primitive_monkey_add`在`obj_scratch`的网格数据中添加三个猴子原始对象，在不同的位置和旋转。

请注意，由于三次调用`bpy.ops.mesh.primitive_monkey_add`都是在编辑模式下进行的，因此它们将几何形状添加到活动对象（`obj_scratch`）。每个猴子的旋转由表示围绕 X、Y 和 Z 轴旋转的三个弧度值的元组指定。`radians(<deg>)`是 Python 内置`math`模块中的一个函数，您必须通过`from math import radians`导入以访问。`radians(<deg>)`接受一个角度（以度为单位）并返回其等效的弧度。调用`bmesh_from_scratch()`的结果如图 3-4 所示。

![img/636976_1_En_3_Fig4_HTML.jpg](img/636976_1_En_3_Fig4_HTML.jpg)

一个 3D 建模界面，显示了三个低多边形猴子头模型实例，称为"Suzanne"，它们位于网格上。一个模型位于中心，另一个位于右上角，第三个位于左下角。网格有水平和垂直线条，绿色水平轴和蓝色垂直轴在中心相交。

图 3-4

从列表 3-10 中调用`bmesh_from_scratch()`的结果，在 3D 视图中向下看+X 轴

### 将 BMesh 用作网格草图板

您还可以通过调用`bmesh.new()`创建一个不引用任何现有网格数据的独立`BMesh`实例。与使用`bmesh.from_edit_mesh(<some mesh data>)`创建的`BMesh`实例不同，后者只能用于编辑*特定网格*，使用`bmesh.new()`创建的`BMesh`实例就像一个草图板，您可以在其中添加几何形状并进行编辑，而不会影响任何现有网格。一旦完成编辑，独立`BMesh`实例的内容可以用来替换*任何*对象的网格数据。

列表 3-11 中显示的`bmesh_as_sketch_pad()`函数通过使用包含圆形几何形状的独立`BMesh`实例来替换两个圆锥对象的网格数据，演示了这种技术。

```python
def bmesh_as_sketch_pad():
    add_cone_once(bpy.context, (2, 5, 3), 16, 1.5, 5.0)
    cone = bpy.data.objects["Cone"]
    cone_copy_1 = get_object_hard_copy(bpy.context, cone)
    cone_copy_1.location = cone.location + Vector((0,-4,0))
    cone_copy_2 = get_object_hard_copy(bpy.context, cone)
    cone_copy_2.location = cone.location + Vector((0,-9,0))
    bm = bmesh.new()
    bmesh.ops.create_circle(bm, cap_ends=True, segments=8, radius=1)
    bm.to_mesh(cone_copy_1.data)
    bm.to_mesh(cone_copy_2.data)
```

列表 3-11

使用单个独立`BMesh`实例替换多个对象的网格数据

`bmesh_as_sketch_pad()`首先通过调用`add_cone_once`（列表 3-5）将一个`cone`对象添加到场景中，然后使用`get_object_hard_copy`（列表 3-6）创建两个硬拷贝。通过`bmesh.new()`创建一个不引用任何现有网格数据的独立`BMesh`实例`bm`，然后通过内置操作`bmesh.ops.create_circle`将圆形几何形状添加到`bm`中。接下来，使用`bm`替换`cone_copy_1`和`cone_copy_2`的网格数据，导致这两个对象都变成了圆形（注意，当调用`bm.to_mesh`时，接收对象必须处于对象模式）。您可以在图 3-5 中看到调用`bmesh_as_sketch_pad()`的结果，左侧是原始`cone`对象，中间和右侧分别显示了使用独立`BMesh`实例替换网格数据后的两个圆锥对象副本。

![img/636976_1_En_3_Fig5_HTML.jpg](img/636976_1_En_3_Fig5_HTML.jpg)

一个 3D 建模界面显示了左侧的圆锥，用橙色轮廓突出显示，右侧有两个扁平的八边形形状。背景是一个深色网格，表示设计工作区。

图 3-5

从列表 3-11 中调用`bmesh_as_sketch_pad()`的结果。左侧：原始`cone`对象。中间和右侧：使用独立`BMesh`实例替换网格数据后的两个圆锥对象副本

### 使用 BMesh 编辑和生成网格

在本节中，您将深入了解如何处理单个顶点、边和面。我将首先向您展示如何在视图中显示网格元素的索引，以便您可以看到它们在网格上布局的顺序，并验证网格生成脚本是否按预期工作。

接下来，我将向您展示如何通过`BMesh`实例在对象上添加、删除和查找顶点、边和面，以及通过移动顶点来变形网格。将所有概念结合起来，您将尝试从头开始生成桶形网格，并通过更改参数值创建有趣的变体。

#### 配置网格选择模式

当您制作一个网格编辑插件时，通常需要提示用户在网格上进行选择，以便插件进行修改。根据插件的性质，选择某种类型的网格元素可能比另一种类型更有意义——例如，操纵边环的插件应该提示用户进行边选择。

视图中（在编辑模式）顶部的顶点、边和面选择模式按钮允许您配置在单击网格时选择的元素类型。例如，如果启用了边选择，则当您左键单击或使用框（B 键）或圆圈（C 键）选择时，光标下最近的边（边）被选中。

您可以通过 Shift 单击多个选择模式按钮来同时启用多种类型的元素选择。例如，在图 3-6 中，顶点和边选择都被打开，因此当您单击网格时，最近的顶点和边都会被选中。

![](img/636976_1_En_3_Fig6_HTML.jpg)

该图像显示了 Blender 4.2 的编辑模式界面，突出显示了顶点、边和面的选择选项。顶部菜单栏包括视图、选择、添加、网格、顶点、边、面和 UV 等标签。左侧面板显示不同工具的图标，包括一个标有“用户视角（1）立方体”的立方体。

图 3-6

编辑模式中的选择模式按钮，用于在鼠标光标单击网格时选择最近的顶点、边或面。您可以通过同时单击多个选择模式按钮来启用多种选择模式。如图所示，顶点和边选择模式都被打开

可以使用 Python 通过内置变量`bpy.context.tool_settings.mesh_select_mode`配置网格选择模式，该变量包含三个布尔值，按顶点、边和面的顺序给出，其中`True`用于选择模式，`False`用于取消选择模式。例如，要将选择模式设置为顶点和边，您可以将变量设置为以下内容：

```
bpy.context.tool_settings.mesh_select_mode = [True, True, False]
```

#### 添加、删除和查找顶点、边和面

在本节中，我将向您展示如何通过`BMesh`实例从网格对象中添加和删除顶点、边和面，并使用它们的边界顶点查找边或面。打开脚本工作区，并确保 3D 视图处于对象模式。

使用您迄今为止学到的概念，创建一个空白网格对象`test_obj`和一个相关的`BMesh`实例`bm`，以便在 Python 控制台中对其进行编辑，如下所示：

```
>>> import bmesh
>>> test_mesh = bpy.data.meshes.new(name="test_mesh")
>>> test_obj = bpy.data.objects.new(name="test_obj", object_data=test_mesh)
>>> test_obj.location = (0, 0, 0)
>>> bpy.context.collection.objects.link(test_obj)
>>> bpy.context.view_layer.objects.active = test_obj
>>> bpy.ops.object.mode_set(mode='EDIT')
{'FINISHED'}
>>> bm = bmesh.from_edit_mesh(test_mesh)
```

接下来，通过`bm`在位置`(1, 2, 3)`处向`test_obj`添加一个新顶点，如下所示。（您将在调用`bmesh.update_edit_mesh(test_mesh)`后立即在视图中看到新顶点。）

```
>>> v1 = bm.verts.new(Vector((1, 2, 3)))
>>> bmesh.update_edit_mesh(test_mesh)
```

这创建了一个新的类型为`BMVert`的顶点。内部，`bm`将新创建的顶点添加到现有顶点列表的末尾。一个参数，`(1, 2, 3)`，是一个包含三个数字的元组，用于创建一个`Vector`实例，该实例又用于创建顶点`v1`。

注意

请记住，Python 控制台为您导入了`Vector`类型。要在脚本中使用`Vector`，您必须通过`from mathutils import Vector`自行导入它。

我们将创建更多顶点，以便我们可以使用它们稍后创建边和面：

```
>>> v2 = bm.verts.new(Vector((1, 2, 4)))
>>> v3 = bm.verts.new(Vector((2, 2, 4)))
>>>
>>> bmesh.update_edit_mesh(test_mesh)
```

要创建两个顶点`v1`和`v2`之间的新边，可以使用`bm.edges.new`，如下所示：

```
>>> e = bm.edges.new([v1, v2])
>>> bmesh.update_edit_mesh(test_mesh)
```

这创建了一个类型为`BMEdge`的新边`e`，连接`v1`和`v2`。同样，您也可以使用`bm.edges.new([v2, v1])`创建`e`，因为两个端顶点的顺序并不重要。但是，请确保您只创建一条边。如果您多次调用`bm.edges.new`使用相同的顶点，即使它们的顶点顺序不同，您也会得到一个错误。

`e`的端顶点存储在`e.verts`中，一个端顶点为`e.verts[0]`，另一个为`e.verts[1]`，这对应于创建`e`时传递给`bm.edges.new`的顶点的顺序（在这种情况下，`e.verts[0]`是`v1`，`e.verts[1]`是`v2`）。您可以使用`e.index`访问`e`的索引。

一个新面是通过定义三个或更多顶点的边界来创建的。例如，以下代码创建了一个类型为`BMFace`的面`f`，其边界顶点为`v1`、`v2`、`v3`和`v4`。

```
>>> f = bm.faces.new([v1, v2, v3, v4])
>>> bmesh.update_edit_mesh(test_mesh)
```

面`f`相当于在视图中手动选择序列中的每个顶点并通过按*F 键*填充创建的面。面边界序列中的顶点可以按*顺时针*或*逆时针*顺序排列，起始和结束顶点可以位于构成面边界的循环中的任何位置。因此，`f`的边界也可以指定为`[v3, v4, v1, v2]`、`[v4, v3, v2, v1]`、`[v3, v2, v1, v4]`等，如图 3-7 所示。差异在于，对于每种变化，结果面的顶点内部顺序都不同。

![](img/636976_1_En_3_Fig7_HTML.jpg)

两个标记有顶点 v1、v2、v3 和 v4 的四边形图。左图显示内部有一个逆时针箭头，而右图显示有一个顺时针箭头。两种形状都通过形成闭合循环的线条连接在一起。

图 3-7

在序列中定义面边界顶点的等效方式。左：顺时针，`[v1, v2, v3, v4]`、`[v2, v3, v4, v1]`等。右：逆时针，`[v4, v3, v2, v1]`、`[v3, v2, v1, v4]`等

请确保您只创建一次相同的面。如果您创建了两次相同的面，即使边界顶点顺序不同，您也会得到一个错误。

您也可以使用`f.index`访问`f`的索引，并使用`f.verts`获取其边界顶点的列表。您可以使用`len`函数找出`f`有多少个顶点：

```
>>> len(f.verts)
```

为了确保`bm.verts`的内部查找表正确初始化并保持最新，您需要在第一次按数值索引引用顶点之前以及添加或删除任何顶点之后调用内置方法`bm.verts.ensure_lookup_table()`。

```
>>> bm.verts.ensure_lookup_table()
```

同样，请记住在第一次按数值索引引用边和面之前以及添加或删除任何边或面之后调用`bm.edges.ensure_lookup_table()`和`bm.faces.ensure_lookup_table()`。

```
>>> bm.edges.ensure_lookup_table()
>>> bm.faces.ensure_lookup_table()
```

您可以使用数值索引以这种方式访问顶点、边和面：

```
>>> v = bm.verts[0]
>>> e = bm.edges[0]
>>> f = bm.faces[0]
```

这分别将我们创建的第一个顶点、第一个边和第一个面分配给变量`v`、`e`和`f`。当您创建一个元素时，您可以将它存储在一个具有意义的变量中，这样您就可以更容易地稍后引用它，如下所示：

```
>>> v_eyebrow_L_tip = bm.verts.new(Vector((2, 4, 6)))
>>> bmesh.update_edit_mesh(test_mesh)
>>> bm.verts.ensure_lookup_table()
```

您可以通过调用`bm.edges.get(<端顶点列表>)`通过其端顶点检索边，如下所示：

```
>>> edge_between_v1_and_v2 = bm.edges.get([v1,v2])
>>> fallback_edge = bm.edges[0]
>>> edge_between_v1_and_v2_with_fallback = bm.edges.get([v1,v2], fallback_edge)
```

与`bm.edges.new`类似，两个端顶点可以以任何顺序给出。`bm.edges.get`如果找不到相关的边，则返回`None`。有时，如果您不确定要查找的边是否存在，提供备用值，例如附近的替代边，可能是一个好主意。备用值可以作为第二个参数可选地指定为`bm.edges.get`的最后两行中的示例。

与边类似，您可以使用`bm.faces.get(<边界顶点列表>)`通过其边界顶点检索面，并在调用中指定备用值：

```
>>> face_v1234 = bm.faces.get([v1,v2,v3,v4])
>>> fallback_face = bm.faces[0]
>>> face_v1234_with_fallback = bm.faces.get([v1,v2,v3,v4], fallback_face)
```

要删除顶点`<vert>`，您可以调用`bm.verts.remove(<vert>)`。让我们尝试删除本节中较早创建的顶点`v_eyebrow_L_tip`：

```
>>> bm.verts.remove(v_eyebrow_L_tip)
>>> bmesh.update_edit_mesh(test_mesh)
```

请注意，**删除顶点也会删除该顶点所属的任何边或面**，因此请小心！正如您所猜测的，您可以使用`bm.edges.remove(<要删除的边>)`和`bm.faces.remove(<要删除的面>)`分别以类似的方式删除边或面。

#### 启用调试选项以显示所选顶点、边和/或面的索引

Blender 中另一个有用的调试选项是`show_extra_indices`，它允许你在视图中显示所选顶点、边和/或面的数值索引。如果你在编辑模式中（通过 Shift 点击）启用了多个*选择模式*，例如，顶点和边，边和面……，或者全部三个，所有这些选中的（无论类型如何）都将显示它们的索引。

要通过 Blender UI 访问`show_extra_indices`选项，首先确保你已经检查了*编辑* ➤ *首选项…* ➤ *界面* ➤ *显示* ➤ *开发者额外功能*。然后，在编辑模式中，点击 3D 视图窗口右上角的网格编辑模式覆盖按钮，如图 3-8 所示；在展开的菜单中，你会在顶部附近找到一个开发者*索引*复选框。勾选此复选框将启用`show_extra_indices`。图 3-9 显示了默认立方体对象的顶点和边索引的示例。

如果你将鼠标光标悬停在开发者*索引*复选框上，弹出的工具提示将显示以下 Python 属性：

```
bpy.data.screens["Modeling"].overlay.show_extra_indices
```

然而，如果你尝试在 Python 控制台中设置此属性，你会得到以下错误：

```
>>> bpy.data.screens["Modeling"].overlay.show_extra_indices = True
Traceback (most recent call last):
File "", line 1, in 
AttributeError: 'Screen' object has no attribute 'overlay'
```

不幸的是，Python 工具提示在这里没有帮助。你将在下一节中了解到如何通过 Python 访问`show_extra_indices`。

![](img/636976_1_En_3_Fig8_HTML.jpg)

显示网格编辑模式覆盖菜单的 Blender 界面。菜单包括“面”、“折痕”、“锐边”、“倒角”和“接缝”等选项。一个标记为“开发者”的复选框，其中有一个“索引”选项被突出显示。工具提示显示显示所选顶点、边和面的索引数字的 Python 命令：`View3DOverlay.show_extra_indices`和`bpy.data.screens["Modeling"].overlay.show_extra_indices`。右侧的场景集合面板列出了“相机”、“立方体”和“灯光”。

图 3-8

在网格编辑模式覆盖菜单中访问开发者索引复选框。 (1) 点击显示菜单的按钮。 (2) 勾选索引复选框以在视图中显示网格元素索引。 (3) 索引复选框的工具提示显示`bpy.data.screens["Modeling"].overlay.show_extra_indices`

注意

回想一下，如果你想在工具提示中看到与菜单项对应的 Python 函数或属性的名称，你必须转到*编辑* ➤ *首选项…* ➤ *界面* ➤ *显示* ➤ *工具提示*并勾选*用户工具提示*和*Python 工具提示*复选框。

![](img/636976_1_En_3_Fig9_HTML.jpg)

以线框视图显示的立方体 3D 模型的视图，顶点和边被突出显示。立方体的面被编号，前面上可见的数字为 1、2 和 3。背景显示一个网格，表示 3D 建模环境。

图 3-9

显示默认立方体对象的顶点和边索引。 (1) 索引为 7 的顶点。 (2) 索引为 0 的边。 (3) 索引为 5 的顶点。换句话说，边 0 有两个端点，分别是顶点 7 和顶点 5。

##### 在上下文中定位 3D 视图窗口覆盖

要访问`show_extra_indices`字段，你必须编写一个类似于`display_mesh_element_indices`（见列表 3-12）的函数，以遍历当前`context`下的嵌套窗口结构以定位 3D 视图窗口`overlay`。

```
def display_mesh_element_indices(context, status):
    for a in context.window.screen.areas:
        if a.type == 'VIEW_3D':
            for s in a.spaces:
                if s.type == 'VIEW_3D':
                    s.overlay.show_extra_indices = status
                    return
```

回想一下，`context`跟踪用户当前与 Blender 的交互位置。由于用户可以在任何给定时刻使用任何工作区类型（甚至是一个自定义工作区），你不能对当前打开的屏幕区域或它们在窗口下的顺序做出假设，这就是为什么你必须遍历当前屏幕下的嵌套结构的每一层以定位 3D 视图窗口。

图 3-10 显示了`context`下的嵌套窗口结构。在`context.window.screen`下有许多`areas`，每个`area`依次在其下有许多`spaces`。一些`space`类型有一个`overlay`。

3D 视图窗口有一个类型为`'VIEW_3D'`的`area`，在其下有一个类型为`'VIEW_3D'`的`space`，它又拥有一个`overlay`（类型为`View3DOverlay`），它有一个`show_extra_indices`属性。

![](img/636976_1_En_3_Fig10_HTML.jpg)

一个层次图，说明了窗口界面的结构。在顶部是“窗口”，分支到“屏幕”。在“屏幕”下方是多个“area”节点，每个节点代表屏幕的不同部分。最左边的“area”分支到“space”节点，它们进一步分支到“overlay”，表示空间内的分层元素。

图 3-10

给定上下文下的嵌套窗口结构。在`context.window.screen`下有许多区域，每个区域依次在其下有许多空间。一些空间类型也有一个`overlay`。

提示

在视图中显示边、顶点和面索引的`show_extra_indices`选项是调试网格生成脚本的一个很好的工具，因为你可以轻松地可视化元素添加和删除的顺序。

#### 移动顶点、边和面

现在你已经熟悉了如何通过`BMesh`实例向网格添加顶点、边和面，我将向你展示如何移动它们。在继续本节之前，请确保你的场景中有一个名为“Cube”的立方体对象，无论是通过使用默认启动`*.blend`文件，还是在对象模式下通过 *添加 (Shift-A)* ➤ *网格* ➤ *立方体* 来添加一个。将立方体切换到编辑模式，点击取消选择所有，然后通过按住 Shift 键并左击顶点和边按钮将网格选择模式更改为顶点和边。

我们将首先将立方体对象移动到原点（如果它还没有在那里的话），并创建一个`BMesh`实例`bm`以在 Python 控制台中访问它，如下所示：

```
>>> cube = bpy.context.scene.objects["Cube"]
>>> cube.location = (0, 0, 0)
>>> import bmesh
>>> bm = bmesh.from_edit_mesh(cube.data)
```

接下来，你将启用`show_extra_indices`，如前节“在上下文下定位 3D 视图覆盖”中所述，以便更容易地可视化`cube`的顶点和边的移动。

由于我们将通过它们的数值索引来引用`cube`的顶点和边，我们需要确保通过调用：

```
>>> bm.verts.ensure_lookup_table()
>>> bm.edges.ensure_lookup_table()
```

来正确初始化和准备`BMesh`实例的顶点和边的内部查找表，以便进行索引。

有了查找表就绪，你就可以通过在 Python 控制台中选中它来使顶点或边的索引在视图中显示。在查看器中输入以下命令，同时注意视图。你会看到索引为 2 的顶点被突出显示，其索引显示在其旁边，如图 3-11 的左侧所示。

![](img/636976_1_En_3_Fig11_HTML.jpg)

该图像显示了两个 3D 建模截图。左侧显示了一个带有突出显示顶点和边的立方体，由一个白色方块指示。右侧显示了相同的立方体，顶点被拉伸，形成了一个三角形扩展。背景中的网格线有助于说明 3D 空间方向。

图 3-11

通过`BMesh`实例移动顶点并在 3D 视图中使用`show_extra_indices`可视化它。左：索引为 2 的顶点在其原始位置(1.0, -1.0, 1.0)。右：相同的顶点（索引 2）移动到(2.0, -3.0, 4.0)

```
>>> v = bm.verts[2]
>>> v.select = True
>>> bmesh.update_edit_mesh(cube.data)
>>> bm.verts[2].select
True
```

你可以使用其`co`变量访问`BMesh`顶点的位置。尝试使用`v.co`：

```
>>> v.co
Vector((1.0, -1.0, 1.0))
```

接下来，尝试通过向`v.co`添加一个偏移`Vector`来移动`v`：

```
>>> v.co += Vector((1, -2, 3))
>>> v.co
Vector((2.0, -3.0, 4.0))
>>> bmesh.update_edit_mesh(cube.data)
```

你会在视图中看到索引为 2 的顶点移动了这么多，如图 3-11 的右侧所示。

另一种移动`v`的方法是将一个`Vector`赋给`v.co`，从而覆盖其位置：

```
>>> v.co = (2.5, -1, 2)
>>> bmesh.update_edit_mesh(cube.data)
>>> v.co
Vector((2.5, -1.0, 2.0))
```

请注意，`v.co = (2.5, -1, 2)`是`v.co = Vector((2.5, -1, 2))`的缩写。

`BMesh`边（类型为`BMEdge`）有两个端点，类型为`BMVert`。你可以这样找到边的两个端点的坐标——`verts[0]`和`verts[1]`：

```
>>> bm.edges[10].verts[0].co
Vector((-1.0, 1.0, 1.0))
>>> bm.edges[10].verts[1].co
Vector((1.0, 1.0, 1.0))
```

因此，你可以通过减去一个端点的位置来找到边的方向：

```
>>> edge_direction = bm.edges[10].verts[1].co - bm.edges[10].verts[0].co
>>> edge_direction
Vector((2.0, 0.0, 0.0))
```

`edge_direction`因此是从`bm.edges[10].verts[0]`到`bm.edges[10].verts[1]`的方向。

边`bm.edges[10]`的长度等于`edge_direction`的长度：

```
>>> edge_direction.length
2.0
```

使用相同的过程，你可以找到从任何顶点到任何其他顶点的`Vector`——这对于许多用途都很有用，例如测量任何一对顶点之间的距离或确定基于相邻几何形状拉伸边（或面）环的偏移。

通过移动一个或两个边的端点，可以移动、缩放或改变边的方向。例如，为了将边缩放为 50%，你可以将其中一个端点移动到边的中点。输入以下代码将边`bm.edges[2]`缩放到其长度的 50%，通过将第二个端点移动到中点：

```
>>> bm.edges[2].verts[1].co = (bm.edges[2].verts[0].co + bm.edges[2].verts[1].co) / 2.0
>>> bmesh.update_edit_mesh(cube.data)
```

我们通过平均两个端点的坐标来计算`bm.edges[2]`的中点，然后使用中点来替换`bm.edges[2]`的第二个端点的坐标。

要使边长加倍，你可以使用两个端点之间的位移`Vector`来偏移边的端点，如下所示：

```
>>> bm.edges[6].verts[1].co += (bm.edges[6].verts[1].co - bm.edges[6].verts[0].co)
>>> bmesh.update_edit_mesh(cube.data)
```

你还可以沿给定轴滑动边的端点。例如，你可以沿 X 轴滑动边`bm.edges[4]`的第二个端点，通过增加该顶点的 X 坐标，`verts[1].co[0]`，1：

```
>>> bm.edges[4].verts[1].co[0] += 1
>>> bmesh.update_edit_mesh(cube.data)
```

如果你将相同的偏移量应用到边的两端，则边会移动，但边的长度和方向会保持不变：

```
>>> offset = Vector((0, 0, -0.5))
>>> bm.edges[11].verts[0].co += offset
>>> bm.edges[11].verts[1].co += offset
>>> bmesh.update_edit_mesh(cube.data)
```

同样，你可以通过移动一个或多个面的边界顶点来操作面。例如，为了将面的角或侧面与另一个面对齐，以便进行合并。

还有一个内置的`BMFace`方法用于计算面面积，它返回面的面积作为小数：

```
>>> bm.faces[3].calc_area()
5.153882026672363
```

## 从零开始生成简单的桶形网格

现在你已经了解了使用 Python 进行网格操作的基础知识；在本节中，你将使用`BMesh`从头开始生成简单的桶形网格来测试你的技能。你将首先生成圆来布置桶的横截面，然后使用一些内置操作来形成桶的轮廓。

### 生成圆柱体的顶部、底部和横截面

许多熟悉的形状都是由可以轻松适应到网格生成脚本中的数学公式定义的。这些公式的参数可以通过 UI 小部件或从文件中读取的值暴露为用户输入的值，然后作为参数传递给脚本函数。

让我们看看一个例子。列表 3-13 中的`add_circle`函数通过沿着圆周行走，每次添加一个“饼片”，以`radius`为参数近似圆的形状，创建给定数量的段(`num_segments`)。这个过程的可视化如图 3-12 所示。

`add_circle`使用一个列表来跟踪添加到圆中的顶点，以便可以在以后使用顶点填充圆柱体的端盖。完成的圆网格通过`BMesh`实例`bm`添加，Z 偏移由参数`z`指定。

```
def add_circle(bm, radius, num_segments, z):
    verts_added = []
    v_prev = None
    v0 = None
    for segment in range(num_segments):
        theta = (segment/num_segments)*2*pi
        v = bm.verts.new(Vector((radius*cos(theta), radius*sin(theta), z)))
        verts_added.append(v)
        if segment == 0:
            v0 = v
        if v_prev:
            bm.edges.new([v_prev, v])
        if segment == num_segments - 1:
            bm.edges.new([v, v0])
        v_prev = v
    return verts_added
```

列表 3-13

将一个与 XY 平面平行的圆网格添加到给定的 bmesh 实例中的函数。圆是基于传入的半径、段数和 Z 偏移构建的

让我们更详细地看看`add_circle`的实现。为了创建圆，函数沿着圆周行走，一次创建一条边。根据总段数（`num_segments`），使用顶点的“饼片”处的角度`theta`计算沿着周长的每个顶点的坐标。如果你想象图 3-12 中的圆平行于 X（红色）-Y（绿色）平面，那么圆周上的每个顶点将具有以下坐标

```
(radius*cos(theta), radius*sin(theta), z),
```

其中`z`是传递给函数的 Z 轴偏移。函数将第一个顶点存储在一个变量`v0`中，以便在结束时将圆的最后一个顶点连接回开始。每一步，函数都会创建一个边来连接新创建的顶点到上一步创建的顶点。最后一个顶点也连接回第一个顶点。

请注意，因为圆的顶点是通过`BMesh`实例添加到现有对象中的，所以 Blender 会自动根据该对象的位置偏移它们的坐标。

![](img/636976_1_En_3_Fig12_HTML.jpg)

一个说明带有标记为 theta 的中央角度的圆的图表。圆被从中心到周长的半径线分割，形成一个直角三角形。水平边标记为"radius*cos(theta)"，垂直边标记为"radius*sin(theta)"。斜边标记为"radius"。图表包括一个带有红色和绿色轴相交于圆心的网格背景。蓝色点沿圆周标记。

图 3-12

在圆上找到一个顶点的坐标。你可以看到，如果半径是直角三角形的斜边（这是直角的对边），那么与 theta 相对的边是`radius * sin(theta)`，与 theta 相邻的边是`radius * cos(theta)`

### 使用圆形横截面程序生成圆柱体

接下来，我们将添加`generate_barrel`函数，如列表 3-14 所示，该函数通过使用`add_circle`（列表 3-13）的输出创建边环作为圆柱体的横截面，然后连接边环以形成圆柱体的整体轮廓来生成圆柱体网格。

```
def generate_barrel(context, name, radius_end, radius_mid, height, num_segments, center=Vector((0, 0, 0))):
bm, barrel_obj = get_placeholder_mesh_obj_and_bm(bpy.context, name, center)
bottom_cap_verts = add_circle(bm, radius_end, num_segments, -height/2.0)
add_circle(bm, radius_mid, num_segments, 0)
top_cap_verts = add_circle(bm, radius_end, num_segments, height/2.0)
bm.faces.new(top_cap_verts)
bm.faces.new(bottom_cap_verts)
bmesh.ops.bridge_loops(bm, edges=bm.edges)
bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.subdivide(smoothness=1.1)
bmesh.update_edit_mesh(barrel_obj.data)
bpy.ops.object.mode_set(mode='OBJECT')
context.view_layer.update()
```

列表 3-14 使用 BMesh 从头开始生成圆柱体网格

首先，`generate_barrel`通过调用列表 3-9 中的函数`get_placeholder_mesh_obj_and_bm`创建一个空白网格对象`barrel_obj`和一个用于编辑的`BMesh`实例`bm`。然后，通过使用列表 3-13 中的`add_circle`的输出添加三个边环，定义圆柱体的底部、中间和顶部横截面。

接下来，填充端盖面，并使用内置操作符`bmesh.ops.bridge_loops`将三个横截面连接起来。然后，重新计算法线以确保它们是一致的（所有都朝外）。最后，我们使用`bpy.ops.mesh.subdivide`以 1.1 的平滑度（由于操作符基于当前选择执行细分，因此首先选择所有）细分圆柱体。

让我们通过使用几个不同的参数值调用`generate_barrel`进行实验，以查看我们会得到什么类型的变体。第一组值使用`radius_mid=5`，这比`radius_end=3`大，`height=10`（是`radius_mid`的两倍），如列表 3-15 所示。这种比例产生了一个传统的圆柱体形状，轮廓圆润，中间最宽，平滑地过渡到两个宽端。生成的网格如图 3-13 所示。

![](img/636976_1_En_3_Fig13_HTML.jpg)

一个四步 3D 建模过程。步骤 1：在网格上绘制两个圆。步骤 2：填充圆以创建平面。步骤 3：拉伸表面并连接以形成一个锥形圆柱体形状。步骤 4：将形状平滑并细化成一个具有可见网格线的类似圆柱体对象。

图 3-13

调用`generate_barrel`时`radius_end=3, radius_mid=5, height=10, num_segments=16`（列表 3-15）的结果。步骤 1–4 显示了生成过程

```
generate_barrel(bpy.context, "test_barrel", radius_end=3, radius_mid=5, height=10, num_segments=16, center=Vector((0,0,5)))
```

列表 3-15 使用`generate_barrel`生成传统的圆柱体形状

我们将尝试的下一组值如列表 3-16 所示，`radius_mid=2`，这比`radius_end=1.5`略大，`height=15`，这比`radius_mid`大得多。这种比例产生了一个细长的柱状形状。生成的网格如图 3-14 所示。

![](img/636976_1_En_3_Fig14_HTML.jpg)

一个四步的 3D 建模过程在一个网格背景上展示。第一步显示一个带有顶点的圆形轮廓。第二步显示填充的圆形。第三步展示一个拉伸的圆柱形状。第四步展示一个中间部分锥形的修改过的圆柱，用橙色突出显示以表示选中的边缘。每个步骤在顶部从 1 到 4 编号。

图 3-14

调用`generate_barrel`函数的结果，参数为`radius_end=1.5, radius_mid=2, height=15, num_segments=16`（列表 3-16）。步骤 1 到 4 显示了生成的过程。

```
generate_barrel(bpy.context, "test_tall_slim_barrel", 
radius_end=1.5, radius_mid=2, height=15, 
num_segments=16, center=Vector((0,12,7.5)))
```

列表 3-16 使用`generate_barrel`生成一个高瘦的柱形

我们将尝试的第三组值，如列表 3-17 所示，是`radius_mid=2`，它小于`radius_end=5`，且`height=7`。这种比例会形成一个酒吧凳形状，而不是桶形状。生成的网格在图 3-15 中显示。

![](img/636976_1_En_3_Fig15_HTML.jpg)

图像显示了一个在网格背景上的四步 3D 建模过程。第一步显示两个线框圆形。第二步显示填充的圆形。第三步展示一个类似沙漏的灰色 3D 形状。第四步展示一个边缘突出显示的棕色 3D 沙漏形状。每个步骤从 1 到 4 编号。

图 3-15

调用`generate_barrel`函数的结果，参数为`radius_end=5, radius_mid=2, height=7, num_segments=16`（列表 3-17）。步骤 1 到 4 显示了生成的过程。

```
generate_barrel(bpy.context, "test_bar_stool", 
radius_end=5, 
radius_mid=2, height=7, 
num_segments=16, 
center=Vector((0,24,3.5)))
```

列表 3-17 使用`generate_barrel`生成一个酒吧凳形状

图 3-16 显示了调用列表 3-15，列表 3-16 和列表 3-17 的结果并排显示。你可以看到，通过实现一个单一代程生成函数并战略性地公开几个控制网格轮廓的关键参数，你可以通过以创造性的方式更改参数的值来创建有趣的变体，这些变体也非常不同。这个概念被称为参数化建模。

![](img/636976_1_En_3_Fig16_HTML.jpg)

三个 3D 几何形状在一个网格背景上显示。左边的形状类似于一个带有圆滑、多面体的桶。中间的形状又高又窄，具有对称的沙漏形状。右边的形状是一个顶部和底部平的圆锥体，类似于一个陀螺仪。场景以灰度渲染。

图 3-16

比较调用`generate_barrel`（列表 3-14）时不同参数值的结果。从左到右分别是列表 3-15，3-16 和 3-17 的结果

## 摘要

在本章中，你学习了如何使用内置模块`BMesh`和`bpy.ops`访问、创建和编辑网格对象。你从基础知识开始，例如通过名称查找对象、在模式之间切换对象，以及使用 Python 选择对象，就像你在 3D 视图中手动选择它们一样。

然后，你学习了如何利用`bpy.ops`操作员快速用各种内置原语填充场景，并使用这些原语移动对象和配置修改器，并练习了这些操作。

一旦你熟悉了操作现有网格对象，你学习了如何创建新对象并使用`BMesh`编辑和向它们添加几何形状。然后你深入了解，查看如何修改单个顶点、边和面以及如何在视图中显示它们的索引，以便你可以可视化随着时间的推移如何将网格元素添加到模型中。

将这些知识综合起来，你编写了第一个过程生成脚本以生成桶形网格，并学习了如何使用参数化建模技术公开控制生成过程关键方面的参数，以创建有目的和多样化的输出。