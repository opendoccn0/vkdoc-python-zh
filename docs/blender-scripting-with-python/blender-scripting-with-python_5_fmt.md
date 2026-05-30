# 5. 程序化生成风格化的消防栓

在本章中，我将向你展示如何结合你迄今为止学到的技术来开发一个生成风格化消防栓网格的算法。你将使用你处理边环的知识来形成消防栓的轮廓，然后内凹和斜切模型的各个部分以添加细节。你还将学习如何使用第 4 章中生成喇叭网格的相同技术来添加俏皮的之字形，以使模型风格化。

## 运行本章的示例

本书的源代码可在 GitHub 上通过本书的产品页面获取，位于 [www.apress.com/979-8-8688-1126-5](http://www.apress.com/979-8-8688-1126-5))。我已经为这一章的示例准备了两个版本。第一个版本旨在在文本编辑器中运行。第二个版本作为扩展插件安装。两个版本都包含相同的 Python 示例。我将在本章末尾详细介绍如何在扩展中实现用户输入。

### 设置/运行脚本版本

转到脚本工作区，在文本编辑器中打开`/Ch5/text_editor/fire_hydrant_generator.py`。在该文件的底部已经设置了一个块，当你点击运行按钮时，它会调用`test_gen_fire_hydrant(bpy.context)`，并使用不同的参数值调用生成例程`gen_stylized_fire_hydrant` 12 次，以生成图 5-16 和图 5-17 中显示的 12 个模型。我们将在本章中详细讨论`gen_stylized_fire_hydrant`。

```
if __name__ == "__main__":
    test_gen_fire_hydrant(bpy.context)
```

### 安装/运行扩展插件版本

转到编辑➤首选项…➤获取扩展，点击右上角的蓝色向下箭头以展开菜单，然后点击*从磁盘安装…*。导航到下载源中的`Ch5/extension/fire_hydrant_generator/`文件夹，并选择文件`fire_hydrant_generator-2.0.0.zip`。包含本章示例的插件“Fire Hydrant Generator”将被安装并自动启用。安装后，你可以在 3D 视图端口*属性*架（N 键）➤*工具*选项卡中访问该插件。

插件面板中的输入对应于函数`gen_stylized_fire_hydrant`的参数，我们将在本章中详细讨论。要生成一个模型，将 3D 光标移动到你想出现模型的位置，通过滑块和复选框调整各种生成参数，然后点击“生成”按钮。

面板底部的“使用预设生成”按钮调用`test_gen_fire_hydrant(bpy.context)`，该函数使用不同的参数值调用生成例程`gen_stylized_fire_hydrant` 12 次，以生成图 5-16 和图 5-17 中显示的 12 个模型。点击“使用预设生成”与运行文本编辑器版本的效果相同。

### 从第 3 章和第 4 章导入

本章的代码从第 3 章导入脚本`creating_and_editing_mesh_objs.py`，从第 4 章导入`mesh_editing_ops.py`。这两个导入已在示例的两个版本中为你设置好。有关如何在文本编辑器中运行的脚本和打包的扩展中处理导入的详细信息，请参阅第 4 章。

## 设计生成算法

在深入代码之前，让我们从高层次上回顾一下我是如何构思本章生成算法的。就像手工建模一样，第一步是找到一张或多张主题的参考照片，最好是从不同角度描绘的，比如我在维基百科上找到的消防栓照片，如图 5-1 所示。研究完照片后，就是时候考虑保留哪些细节以及如何抽象化以制定设计。例如，我决定底座、柱子、圆顶和盖子足以捕捉消防栓的印象，而侧面的铆钉和连接件可以省略以简化设计。

![img/636976_1_En_5_Fig1_HTML.jpg](img/636976_1_En_5_Fig1_HTML.jpg)

一个鲜红色的消防栓站在一座浅色石质立面的建筑前，其前有一个湿漉漉的红砖人行道和一扇关闭百叶窗的窗户。

图 5-1

消防栓建模的参考照片示例。来自维基百科：[*https://commons.wikimedia.org/wiki/File:Downtown_Charlottesville_fire_hydrant.jpg*](https://commons.wikimedia.org/wiki/File:Downtown_Charlottesville_fire_hydrant.jpg)。弗吉尼亚州夏洛茨维尔市中心广场上的消防栓。（照片由 Ben Schumin 于 2006 年 12 月 25 日拍摄）

### 将生成过程分解为阶段

一旦我为消防栓制定了一个总体设计，我就尝试手工建模，并发现可以将生成过程分解为以下阶段：

1.  创建圆柱形底座。

2.  向上挤出以添加柱子和顶部带，并通过挤出横截面（E 键然后 Esc）和沿法线缩放（Alt-S）来塑造它们。

3.  继续向上挤出并塑造以形成圆顶和盖子的基础。

4.  完成盖子的轮廓并关闭模型的顶部。

5.  添加细节，如圆顶和柱子底部的凹槽。关闭底座的底部并进行清理（例如，通过纠正法线）。

在测试建模设计时，我密切关注信息编辑器，以便我可以看到哪些操作被执行以及它们的参数如何随着我在视图中进行编辑而变化。当我完成时，我已经积累了一个我可以用来实现算法的操作列表。

为了使算法更加灵活，我有了在柱子、顶部带和圆顶上添加之字形的设计选项的想法，这是一种从第 4 章中看到的角建模示例中借用的技巧。通过在形成柱子、顶部带和圆顶时交替添加正负 X/Y 偏移量来实现之字形。每个挤出还添加了一个小于 1 的缩放因子，这样每个挤出段就会随着时间的推移而逐渐变小，增加了模型的怪异性。这种效果的示例如图 5-2 所示。

![img/636976_1_En_5_Fig2_HTML.jpg](img/636976_1_En_5_Fig2_HTML.jpg)

图像显示了每行五个 3D 模型的两行，编号为 1 到 5。顶行具有不同顶部的圆柱形，从平环开始，逐渐发展到更复杂的结构。底行与顶行相似，但具有扭曲或倾斜的相同形状。每个模型都标有与其在序列中位置相对应的数字。

图 5-2

消防栓模型生成阶段，从（1）到（5）逐步进行。底行是顶行的风格化对应物

### 决定哪些参数应该可调整

生成算法就绪后，下一步是决定哪些参数应该可调整，以便它们可以用来改变生成的模型的外观。在本节的其余部分，括号中引用的名称是我们在下一节中将要查看的消防栓生成算法实现中的参数。

以图 5-2 为指南，让我们考虑一下我们有什么参数可供选择。底座、柱子、顶部带、圆顶和盖子各自有三个参数：半径、高度和段数。然而，由于这些组件是垂直连接的，它们需要相互配合，以便整个模型的比例看起来美观，并且相对保持消防栓的形状。如果你看图 5-1 中的参考照片，柱子和圆顶的半径大致相同，而底座和顶部带从柱子中突出的大致相同。因此，你可以调整柱子半径（`pole_radius`），然后推导出底座和顶部带的半径，如图 5-3 所示。调整柱子半径上下将使消防栓整体变宽或变细，并保持其整体比例。

![img/636976_1_En_5_Fig3_HTML.jpg](img/636976_1_En_5_Fig3_HTML.jpg)

从两个角度显示了圆柱形物体的 3D 模型：左边的侧视图和右边的俯视图。侧视图标有尺寸 A、B 和 C，表示物体的不同部分。俯视图分为 16 个编号段，呈圆形排列。该模型看起来很技术性，可能代表机械或建筑组件。

图 5-3

可调整参数如何影响生成的模型的外观。左：前视图。右：俯视图。左：A，`pole_radius`；B，`num_dome_levels`；C，`num_pole_levels`。右：当`num_cir_segments`为 16 时的结果。参数名称来自列表 5-1 到 5-5 中的函数`gen_stylized_fire_hydrant`

通过改变向上挤出底座的次数（`num_pole_levels`）来形成柱子是一种直观的方式来控制柱子的高度。同样，圆顶中挤出的环数（`num_dome_levels`）与圆顶的高度自然相关。正如你将在稍后查看代码时看到的那样，我已经将柱子和圆顶每个“级别”（即挤出）的高度从`pole_radius`中推导出来，这减少了所需的参数总数，并有助于我们保持整个模型的比例。

通过调整用于近似圆形横截面的段数（`num_cir_segments`）来控制生成的模型的顶点数是一种简单的方法。为了简化设计，我将圆顶和柱子底部的凹槽与每隔一个段绑定，而不是使凹槽的间隔可调整或保持一定数量的凹槽，尽管总段数。你可以在图 5-4 中看到这种效果。一旦用`num_cir_segments`段生成圆柱形底座，当你从底座向上连续挤出以形成柱子、顶部带、圆顶和盖子时，所有这些组件都将共享相同的段数，这保持了拓扑的整洁，沿着消防栓侧面的边缘环不间断。

![img/636976_1_En_5_Fig4_HTML.jpg](img/636976_1_En_5_Fig4_HTML.jpg)

在网格背景上并排显示了三个 3D 渲染的灰色棋子。每个棋子都有一个圆柱形底座和独特形状的顶部，展示了不同的设计变化。照明突出了模型的平滑和详细表面。

图 5-4

消防栓使用不同数量的圆形段生成。从左到右：8、16 和 32 个段。请注意，由于每隔一个段添加了内嵌细节，当段数为奇数时，一对相邻段会被内嵌。

为了使用于风格化模型的锯齿形状更易于控制，我添加了两个参数，`pole_bent_factor`和`dome_bent_factor`，当调整（向上或向下）时，分别增加（减少）柱子、顶部带和圆顶的锯齿程度，如图 5-5 所示。这些参数是简单的浮点数，它们与应用于创建锯齿部分的挤出物的 X/Y 偏移量和缩放因子相乘，如前节所述。为了使算法能够生成规则和风格化的模型，我添加了一个参数`stylize`，当设置为`False`时，将 X/Y 偏移量置零，并将缩放因子返回到 1，导致挤出物垂直向上而不是锯齿状。

![](img/636976_1_En_5_Fig5_HTML.jpg)

两种抽象的波浪形棋车设计并排显示在深色网格背景上。每个棋子都有一个扭曲的圆柱形身体，顶部膨胀，底部圆形，展示了传统棋子的现代艺术诠释。

图 5-5

使柱子和圆顶的锯齿形状可调节。左：`pole_bent_factor = 1`和`dome_bent_factor = 1`。右：`pole_bent_factor = 2`和`dome_bent_factor = 2`

为了增加便利性，我还添加了一个`subsurf`参数来控制是否将子表面修改器添加到生成的模型中，以及`subsurf_level`用于指定细分级别（我用于预览和渲染的级别相同。当然，你可以在自己的设计中使用两个输入——一个用于控制预览级别，另一个用于控制渲染级别）。

由于我们正在生成消防栓，这是一种硬表面模型，我们希望有选项来防止子表面修改器过度圆滑尖锐边缘，从而使模型不再显得坚固。实现这一目标的一种方法是在尖锐边缘的两侧切割一个边环，并将额外的环推到它旁边。例如，为了保持消防栓底座看起来像冰球（短封闭圆柱），你想要在圆柱的顶部和底部端盖环周围切割额外的边环。

是否保留尖锐边缘实际上取决于你打算如何使用生成的模型。没有唯一的正确答案。如果你追求更逼真的外观，你可能会希望保持硬表面模型看起来坚固。然而，如果你追求一种异想天开的外观，你可能实际上更喜欢圆润的外观。因此，我通过一个布尔参数`add_geo_for_sharp_loops`使额外的环切割可控制，这样你可以自己实验并比较。

### 生成底座

在生成算法制定后，让我们深入了解 Python 实现。按照图 5-2 中的分解，在接下来的几节中，我们将逐个阶段地介绍生成过程，总共五个生成阶段（从列表 5-1 到 5-5）。列表 5-1 显示了函数`gen_stylized_fire_hydrant`的开始，该函数生成消防栓的底座。

```python
def gen_stylized_fire_hydrant(context, name, location=(0, 0, 0), ↩︎
num_cir_segments=16, pole_radius=3, num_pole_levels=3, ↩︎
num_dome_levels=3, stylize=False, pole_bent_factor=1, ↩︎
dome_bent_factor=1, subsurf=False, subsurf_level=2, ↩︎
add_geo_for_sharp_loops=True):
bm, fh_obj = get_placeholder_mesh_obj_and_bm(context, ↩︎
name=name, location=location)
if subsurf:
fh_subsurf_mod = fh_obj.modifiers.new( ↩︎
"subsurf_mod", 'SUBSURF')
fh_subsurf_mod.levels = subsurf_level
fh_subsurf_mod.subdivision_type = 'CATMULL_CLARK'
ratio_base_to_pole = 1.5
base_radius = pole_radius*ratio_base_to_pole
base_height = pole_radius*0.5
loops_to_add_geo = []
bmesh.ops.create_cone(bm, cap_ends=False, cap_tris=False, ↩︎
segments=num_cir_segments, radius1=base_radius, ↩︎
radius2=base_radius, depth=base_height)
bm.edges.ensure_lookup_table()
bm.faces.ensure_lookup_table()
base_ref_edges = []
loop_cut_ref_edge = None
for e in bm.faces[0].edges:
if e.verts[0].co[2] == e.verts[1].co[2]:
base_ref_edges.append(e)
else:
loop_cut_ref_edge = e
base_loops = get_edge_loops(bm, base_ref_edges, ↩︎
select_rings=False)
loops_to_add_geo.extend(base_loops)
loop_cut_slide(context, loop_cut_ref_edge, ↩︎
num_cuts=2, slide_distance=0)
bm.edges.ensure_lookup_table()
for f in bm.faces:
num_edges_selected = sum([1 if f.edges[i].select ↩︎
else 0 for i in range(4)])
if num_edges_selected >= 2:
f.select = True
context.tool_settings.mesh_select_mode = [False, False, True]
bpy.ops.mesh.extrude_region_move( ↩︎
TRANSFORM_OT_translate={"value": Vector((0,0,0))})
bpy.ops.transform.resize(value=(1.05, 1.05, 1.0), ↩︎
orient_type='GLOBAL')
bm.faces.ensure_lookup_table()
if add_geo_for_sharp_loops:
base_ridge_loop_ref_edges = []
for f in bm.faces:
if f.select:
for e in f.edges:
if e.verts[0].co[2] == e.verts[1].co[2]:
base_ridge_loop_ref_edges.append(e)
break
bpy.ops.mesh.select_all(action='DESELECT')
select_edge_loops(bm, base_ridge_loop_ref_edges, ↩︎
select_rings=False)
bpy.ops.mesh.bevel(offset=0.1, segments= 2, ↩︎
loop_slide=False)
bpy.ops.mesh.select_all(action='DESELECT')
context.tool_settings.mesh_select_mode = [False, True, False]
bm.edges.ensure_lookup_table()
top_loop_edge = base_ref_edges[0] if ↩︎
base_ref_edges[0].verts[0].co[2] > ↩︎
base_ref_edges[1].verts[0].co[2] else base_ref_edges[1]
select_edge_loops(bm, [top_loop_edge], select_rings=False)
bpy.ops.mesh.extrude_region_move( ↩︎
TRANSFORM_OT_translate={"value": Vector((0, 0, 0))})
ratio_pole_to_base = 1 / ratio_base_to_pole
bpy.ops.transform.resize(value=(ratio_pole_to_base, ↩︎
ratio_pole_to_base, 1), orient_type='GLOBAL')
```

列表 5-1

函数`gen_stylized_fire_hydrant`，第 1 部分（共 5 部分），生成消防栓底座

我们通过创建一个带有空白网格数据和`BMesh`实例`bm`的占位符网格对象`fh_obj`来开始生成底座，用于编辑它，使用的是第 3 章中的`get_placeholder_mesh_obj_and_bm`（列表 3-9）。如果`subsurf`参数为`True`，则可选地添加一个子表面修改器，并指定细分数量（`subsurf_level`）和细分类型设置为 Catmull Clark。

接下来，我们为保持消防栓各部分之间的比例关系设置一些内部参数。由于并非每个生成参数都暴露给用户（会有太多），我们将从用户直接指定的参数中计算出未直接指定的参数。由于用户输入的是杆的半径（而不是底座），而底座应该比杆大（以保持整体比例和模型的美观），我们使用 1.5 的比率（因此底座的半径是杆半径的 1.5 倍）。同样，我们将底座的高度设为杆半径的一半。我们还创建了一个名为`loops_to_add_geo`的列表，以跟踪我们想要通过后来切割额外环来保持锐度的环。

确定了底座和杆的比例后，我们调用`bmesh.ops.create_cone`，通过`bm`将一个开口圆柱体添加到`fh_obj`中，该圆柱体具有给定的段数（`num_cir_segments`），半径比`pole_radius`大 50%，高度是`pole_radius`的 50%，如图 5-6 中的(1)所示。

接下来，我们想要检索圆柱两端的面环，以便将它们添加到要保留锐度的边列表（`loops_to_add_geo`）中。为此，我们调用第 4 章中的`get_edge_loops`（列表 4-10），使用两个参考边，每个边环属于一个边。由于在这个阶段圆柱是开口的，其所有四边形面都朝外从侧面展开，我们可以取面#0（或任何其他面）并查看其四个边——一个边将是圆柱顶部边环的一部分，一个边将是底部的一部分（而其他两个边将连接顶部和底部）。属于顶部或底部环的边将水平放置，其两个端点的 Z 坐标相同（`e.verts[0].co[2] == e.verts[1].co[2]`）。我们找到两个这样的边（`base_ref_edges`）来调用`get_edge_loops`，并将返回的环（`base_loops`）保存到要切割额外环以保持锐度的环列表（`loops_to_add_geo`）中。

我们还需要（任何）一个垂直边将圆柱的顶部环连接到底部，这样我们就可以将其用作参考来制作底座中凸起脊的细节的环切。注意，我们在检查面#0 时已经找到了这个——其两个端点之一位于另一个（Z）之上的任何边都符合标准。我们选择具有最高索引的边（`loop_cut_ref_edge`）作为参考，并调用`loop_cut_slide`来切割两个不带滑动的环，结果如图 5-6 中的(2)所示。

接下来，我们想要将切割之间的面环向外沿圆柱的法线挤出，以在底座中创建凸起细节。由于`loop_cut_slide`不返回切割的边环，而只是将它们选中，我们必须自己找到面环。我们遍历圆柱的面，并选择那些有两个选中边的面（这表明它们属于环切，因为它们是切割后唯一被选中的）。我们调用`bpy.ops.mesh.extrude_region_move`来挤出面环，并使用`bpy.ops.transform.resize`调整挤出的大小，使其从圆柱的侧面向外突出（结果如图 5-6 中的(3)所示）。

挤出后，脊的前面环仍然被选中，我们可以利用这一点并遍历以找到脊的顶部和底部边环（通过类似于底座圆柱顶部和底部环的过程，通过定位具有相同 Z 坐标的两个端点的边）。我们将这些环倒角，以产生从两侧切割额外环并滑动靠近的效果（如图 5-6 中的(4)所示）。

接下来，我们想要部分封闭底座的顶部，使其准备好在第二代阶段挤出以形成杆。我们重用之前推导出的两个参考边来选择圆柱的顶部和底部环（`base_ref_edges`），并比较它们第一个端点的 Z 坐标（`base_ref_edges[0].verts[0].co[2]`和`base_ref_edges[1].verts[0].co[2]`）——顶部环中的边（`top_loop_edge`）将具有较大的 Z 坐标，我们将其用作参考来选择顶部边环（如图 5-6 中的(5)所示）。

选择了圆柱的顶部环后，我们将其挤出（通过调用`bpy.ops.mesh.extrude_region_move`），并根据杆和底座的比例沿 XY 平面缩放挤出，回忆一下，我们之前使用`ratio_base_to_pole = 1.5`确定了这一点，这使得底座半径是杆半径的 1.5 倍。由于我们是将底座的顶部向杆挤出，我们需要从大到小进行缩放——因此按`1/ratio_base_to_pole`缩放）。您可以在图 5-6 中的(6)看到这一步骤的结果。

![](img/636976_1_En_5_Fig6_HTML.jpg)

该图像显示了一个 3D 建模界面，其中包含六个标记为 1 到 6 的圆形对象。每个对象显示边缘环选择和挤出的不同阶段。对象 1 到 3 位于底部行，以黄色突出显示不同级别的挤出。对象 4 到 6 位于顶部行，显示了建模过程的进一步进展。网格背景表示 3D 工作空间环境。

图 5-6

生成消防栓的底座。（1）通过调用`bmesh.ops.create_cone`在`fh_obj`中通过`bm`添加圆柱。（2）使用`loop_cut_slide`切割两个边环。（3）选择新切割的边环之间的面，然后沿 XY 方向挤出并缩放它们，以在底座中形成凸起的脊细节。（4）倒角凸起脊的边缘以创建额外的环，以在 subsurf 下保持锐度。（5）选择圆柱顶部的边环。（6）挤出并缩放圆柱顶部的边环，以形成底座的部分盖子

### 添加底座和顶部带

我们继续生成过程，通过从底座向上挤出，使用`gen_stylized_fire_hydrant`的第二部分来形成底座和顶部带，如图 5-2 所示。

```python
bm.edges.ensure_lookup_table()
pole_bottom_loop = []
for e in bm.edges:
    if e.select:
        pole_bottom_loop.append(e)
ref_edge = pole_bottom_loop[0]
loops_to_add_geo.append(pole_bottom_loop)
context.tool_settings.mesh_select_mode = [False, False, True]
edge_loops_pole_cross_sections = []
pole_level_height = pole_radius*1.5
face_loop_pole_bottom = []
for i in range(num_pole_levels+1):
    z_offset = pole_level_height if i = num_pole_levels-1:
        loops_to_add_geo.append(extrusion)
        bpy.ops.mesh.extrude_region_move( ↩︎
            TRANSFORM_OT_translate={"value": Vector((0,0,0))})
        bpy.ops.transform.resize(value=(ratio_base_to_pole, ↩︎
            ratio_base_to_pole, 1), orient_type='GLOBAL')
```

Listing 5-2
函数`gen_stylized_fire_hydrant`，第 5 部分的第 2 部分，添加底座和顶部带

在上一节的结尾，我们向上挤出并缩放了底座圆柱的顶部边缘环。由于这个环仍然被选中，为了找到它，我们只需遍历`bm.edges`并排队选中边缘（`pole_bottom_loop`）。我们将这个环添加到要切割额外环的列表中，以保持边缘的锐度（`loops_to_add_geo`）。我们还获取这个环的第一个边缘（`pole_bottom_loop[0]`），用作挤出柱子第一层（底部）的参考。

由于每根柱子的高度不是一个用户可编辑的参数，我们将其计算为柱子半径的 1.5 倍（`pole_level_height = pole_radius*1.5`）。我们还创建了一个列表来跟踪柱子的底部面环（`face_loop_pole_bottom`），这样我们可以在稍后内嵌它们。

接下来，我们向上挤出柱子`num_pole_levels`次加一次，最后一次挤出用于形成顶部带（圆顶底部的“帽檐”），如图 5-7 中的步骤（1）和（2）以及（4）和（5）所示。注意，每个柱子层的挤出方向由`stylize`控制，当`True`时，通过在 X 和 Y 方向添加`pole_radius*0.5*pole_bent_factor`位移来扭曲挤出，交替使用+X+Y 和-X-Y，形成类似锯齿的形状，类似于我们在第 4 章（列表 4-20）中看到的示例。我们还添加了一个交替于 X 和 Y 的 0.85 的缩放因子。如果`stylize`是`False`（关闭），则每个柱子层的挤出简单地向上进行，不进行缩放，形成圆柱形状。

![](img/636976_1_En_5_Fig7_HTML.jpg)

一系列六个 3D 建模步骤，展示了圆柱形物体的转换。步骤 1 描述了一个带有突出顶部面的直圆柱。步骤 2 显示了顶部面向上挤出。在第 3 步中，顶部面向右倾斜。步骤 4 说明了具有弯曲中间部分的圆柱。步骤 5 显示了进一步的弯曲，步骤 6 显示了倾斜和弯曲增加的圆柱。每个步骤在上面的模型上方编号从 1 到 6。

图 5-7

从底座向上挤出以创建柱子和顶部带。（1）挤出`num_pole_levels`次以形成柱子。（2）额外向上挤出一次以形成顶部带。（3）沿其法线挤出额外层并放大。（4）、（5）和（6）显示了风格化生成的相同三个步骤。

柱子的每一层都是通过调用`extrude_edge_loop_copy_move`（列表 4-19）来挤出的，它创建前一次挤出的顶部边缘环的副本，将其移动并按给定的方向和缩放比例进行缩放，然后将其连接到前一次挤出。每次挤出都能通过参考边缘查找前一次挤出的顶部环——这是该环的任何边缘，但我们使用第一个边缘（边缘编号#0）以方便起见。

在形成柱子底部层的第一次挤出结束时，我们将该层的每个其他面排队到一个列表中（`face_loop_pole_bottom`），这样我们可以在稍后内嵌这些面以创建细节。在“奖金”层（即，超出柱子顶部故意挤出的“+”一层，以形成顶部带），我们还添加顶部边缘环到列表中，以额外环绕以保持锐度（`loops_to_add_geo`）。

柱子完全形成后，我们挤出并缩放奖金层的面环以形成顶部带，其尺寸与消防栓的底座相匹配（如图 5-7 中的步骤（3）和（6）所示）。

### 添加穹顶和帽底基础

进入`gen_stylized_fire_hydrant`的第 3 部分，如列表 5-3 所示，我们继续从顶部带向上挤出，以形成穹顶和帽底的基础。

```python
bm.faces.ensure_lookup_table()
face_loop_pole_top = []
for f in bm.faces:
    if f.select:
        face_loop_pole_top.append(f)
face_loops_dome = []
face_loops_dome_cap = []
dome_radius = pole_radius
dome_height = pole_level_height
dome_level_height = dome_height/num_dome_levels
pcrt_of_sphere_for_dome = 0.75
r_prev_level = pole_radius
for i in range(num_dome_levels+4):
    if i < num_dome_levels:
        z_offset = (dome_radius/num_dome_levels)*(i+1)* \
            pcrt_of_sphere_for_dome
        theta = asin(z_offset/pole_radius)
        r_at_level = pole_radius*cos(theta)
        level_scale_factor = r_at_level/r_prev_level
        scale = Vector((level_scale_factor, \
            level_scale_factor, 1))
        skew = dome_radius*0.2*dome_bent_factor if \
            stylize else 0
        direction = Vector((skew, skew, dome_level_height)) \
            if i%2 == 0 else \
            Vector((-skew, -skew, dome_level_height))
    else:
        z_offset = pole_radius*0.2
        direction = Vector((0, 0, z_offset))
        scale = Vector((1, 1, 1))
    extrusion = extrude_edge_loop_copy_move(bm, ref_edge, \
        direction, scale)
    edge_loops_pole_cross_sections.append(extrusion)
    ref_edge = extrusion[0]
    r_prev_level = r_at_level
    bm.faces.ensure_lookup_table()
    if i < num_dome_levels:
        face_idx = 0
        for f in bm.faces:
            if f.select:
                if face_idx%2 == 0:
                    face_loops_dome.append(f)
                face_idx += 1
    else:
        cur_loop = []
        for f in bm.faces:
            if f.select:
                cur_loop.append(f)
        face_loops_dome_cap.append(cur_loop)
```

Listing 5-3
Function `gen_stylized_fire_hydrant`, part 3 of 5, generating the dome and the basis for the cap

在这里，我们的生成策略与列表 5-2 相似——我们向上进行`num_dome_levels`次挤出以构建穹顶，可选地添加 X/Y 偏移（通过`dome_bent_factor`产生倾斜）和沿路进行缩放以进行风格化。之后，我们再向上挤出四次以形成帽底，每次挤出使用固定的`z_offset`而不进行风格化（这是有意为之，因为底座和帽底没有进行风格化）。您可以在图 5-9 中看到列表 5-3 的结果。

在构建穹顶的过程中，我们记录了每个挤出层的每个面的另一个面在列表`face_loops_dome`中，以便我们稍后对其进行内嵌。我们还排队将每个挤出帽环的面放入一个列表（`cur_loop`）中，并将该列表附加到主列表`face_loops_dome_cap`中，这样我们就可以在稍后独立编辑每个帽环。

我们现在将更详细地查看穹顶挤出过程。穹顶被生成为一个不完整的半球（将`pcrt_of_sphere_for_dome`的百分比设置为 75%）。我已将其设置为穹顶的整体高度与一个杆级别的高度相匹配（`dome_height = pole_level_height`），因为这会产生一个很好的比例。然后，每个穹顶级别的高度就是穹顶高度除以穹顶级别的数量：

```
dome_level_height = dome_height/num_dome_levels
```

图 5-8 显示了每个穹顶级别`level_scale_factor`的 XY 缩放因子是如何根据上述参数计算的。直观地说，当你沿着半球向上移动时，随着你上升级别，水平横截面会变小。由于我们是自穹顶底部向上挤出，因此我们必须在每个级别上缩小横截面。

请注意，我们没有将`dome_height`限制为等于穹顶底部的`dome_radius`；因此，生成的穹顶可能不一定是半球，而可能是压扁或拉长的半球。我们将从最简单的情况开始，其中`dome_height`等于`dome_radius`。从穹顶底部测量的级别高度 h 然后是

*   h = (level number) * (`dome_radius` / `num_dome_levels`)

例如，如果圆顶半径为 15，并且有 3 个圆顶层级，那么相邻层级之间的距离为 15/3 = 5 个单位，第二层将从圆顶底部测量 5*2 个单位。

让我们称图 5-8 中与 h 相对的角为θ（theta）。由此可知，sin(θ) = h/r，其中 r 是圆顶半径。然后我们可以计算出θ：

*   θ = arcsin(h/r)

因此，层级横截面的半径 r’可以计算为

*   r’ = r * cos(theta)

现在我们可以计算圆顶每个层级的 r’，并将其与上一层的 r’进行比较。

让我们回顾一下列表 5-3，看看我们上面的推导步骤与代码中的哪一行相对应。在列表 5-3 中，h 在这一行被计算为`z_offset`：

```
z_offset = (dome_radius/num_dome_levels)*(i+1)* \
    pcrt_of_sphere_for_dome
```

θ在这一行被计算为`theta`：

```
theta = asin(z_offset/pole_radius)
```

每个层级的 r’被计算为`r_at_level`，在这一行：

```
r_at_level = pole_radius*cos(theta)
```

回想一下，我们的挤出过程是

1.  复制上一挤出层的最顶层循环。

2.  计算 XY 缩放因子，并使用它来缩放副本以匹配当前层级的横截面大小。

3.  将缩放后的副本移动到正确的位置（更新的层级高度，加上任何水平偏斜）。

4.  将当前层级的横截面与上一层级连接起来。

换句话说，每个层级都是从它前面的层级复制并缩放的，这就是为什么在代码中，我们计算并保存每个层级的横截面半径（`r_prev_level = r_at_level`），以便我们可以使用它来计算下一层级的 XY 缩放因子。

![img/636976_1_En_5_Fig8_HTML.jpg](img/636976_1_En_5_Fig8_HTML.jpg)

说明圆形段中几何关系的图。该段有一个标记为“r”的半径和一个标记为“h”的高度。在段内形成一个直角三角形，角度标记为“90”和“θ”，边标记为“r”和“r'”。从底部到段顶部的垂直距离标记为“r*0.75。”

图 5-8

计算圆顶挤出每层的 XY 缩放因子

记住，我们通过将`dome_height`设置为`dome_radius`来简化了数学计算。即使它们不同，同样的过程仍然可以给出非常好的缩放因子`level_scale_factor`的估计。因此，无论`dome_height`和`dome_radius`之间的比例如何，我们都以相同的方式计算`level_scale_factor`，并且简单地根据`dome_level_height`（基于`dome_height`）移动每个层级。

圆顶的 XY 偏斜应用方式与极点相同；更多细节，请参阅“添加极点和顶部带”部分中的列表 5-2。

在列表 5-3 的`for`循环中，我们总共挤出`num_dome_levels`加上四次，最后四次形成盖子的基础。对于盖子挤出部分，我们每次向上挤出固定量（`pole_radius*0.2`），不进行缩放，总共四次。我们将在下一节修改这四个面环，以形成消防栓的盖子。

![](img/636976_1_En_5_Fig9_HTML.jpg)

显示四个圆柱形物体的 3D 模型，每个编号从 1 到 4。模型 1 显示一个基本圆柱形状，顶部和底部呈喇叭形。模型 2 类似，但边缘更清晰。模型 3 在中间部分引入了扭曲，模型 4 的扭曲更加明显。这些模型展示了形状和结构的渐进修改。

图 5-9

生成圆顶和盖子的基础。（1）生成三个圆顶层级。（2）在圆顶上方生成四个额外的盖子层级，这些层级将被修改成消防栓的盖子。（3）和（4）显示了与（1）和（2）相同的两个步骤，但`stylize = True`

### 塑形盖子

在列表 5-3 的末尾，我们开始用四层开口圆柱体构建盖子。在本节中，我们将通过在第四部分`gen_stylized_fire_hydrant`中给盖子添加轮廓并封闭顶部来完成盖子，如列表 5-4 所示。

```
new_face_loops_dome_cap = []
dome_cap_scale_factors = {1:0.8, 2:1.3, 3:0.3}
for i in range(1, 4, 1):
    bpy.ops.mesh.select_all(action='DESELECT')
    for f in face_loops_dome_cap[i]:
        f.select = True
    bpy.ops.mesh.extrude_region_move(
        TRANSFORM_OT_translate={"value": Vector((0,0,0))})
    scale_factor = dome_cap_scale_factors[i]
    bpy.ops.transform.resize(value=(scale_factor,
        scale_factor, 1), orient_type='GLOBAL')
    new_face_loop_this_level = []
    bm.faces.ensure_lookup_table()
    for f in bm.faces:
        if f.select:
            new_face_loop_this_level.append(f)
    new_face_loops_dome_cap.append(new_face_loop_this_level)
    bpy.ops.mesh.select_all(action='DESELECT')
    select_edge_loops(bm, [ref_edge], select_rings=False)
    bpy.ops.mesh.edge_collapse()
```

列表 5-4

函数`gen_stylized_fire_hydrant`，第 5 部分的第 4 部分，塑形盖子和封闭顶部

回想一下，在列表 5-3 的末尾，我们将为盖子保留的四个水平面环记录在一个列表中（`face_loops_dome_cap`）。在这段代码中，我们将编辑从底部开始的第二、第三和第四个面环，以给盖子添加轮廓，然后在封闭盖子的顶部之前，如图 5-10 所示。

从底部到顶部，盖子将凹陷，凸起，然后再次凹陷到螺栓。为了实现这些效果，我分别使用了缩放因子 0.8、1.3 和 0.3，并将它们存储在一个字典中，以便在迭代盖子层级时查找（`dome_cap_scale_factors = {1:0.8, 2:1.3, 3:0.3}`）。这些只是我偶然发现的美观值。我鼓励你通过更改这些值或将它们设置为扩展的用户输入来实验。

我们从底部到顶部迭代盖子面环。对于`for`循环的每次迭代，我们选择一个面环，调用`bpy.ops.mesh.extrude_region_move`以原地挤出它，然后调用`bpy.ops.transform.resize`以使用该层级的缩放因子来调整挤出的大小（`dome_cap_scale_factors[i]`）。`for`循环的三个迭代在图 5-10 中的（2）、（3）和（4）中可视化，它们在索引#1、#2 和#3 处挤出和缩放盖子层级。

回想一下，我们一直在将我们想要围绕切割额外环以保留锐度的边保存到列表`loops_to_add_geo`中（参见列表 5-1 和列表 5-2 及其相关部分）。我们希望盖子的不同层级也保持锐度，因此我们想要保存一个包含盖子塑形中新挤出边环的列表。

在每个`for`循环迭代结束时，由于选择在缩放后仍然存在，我们可以排队选择的面，以找到该层级的新的面环`new_face_loop_this_level`。所有层级的环都保存在主列表`new_face_loops_dome_cap`中。

在塑形所有盖子层级之后，我们使用`select_edge_loops`（列表 4-8）选择盖子的最顶层边环，并通过调用`bpy.ops.mesh.edge_collapse()`来折叠其边，以封闭洞。结果如图 5-10 中的（5）所示。由于设计上没有对盖子应用风格化，因此常规和风格化模型的盖子比例相同，如图 5-11 所示。

![](img/636976_1_En_5_Fig11_HTML.jpg)

两个圆柱形物体的 3D 模型并排显示在一个网格背景上。左侧的模型具有光滑、锥形的设计，中间环绕着一宽条。右侧的模型具有相似的形状，但带有波浪图案和突出的角度带。两个模型都有一个小的圆柱形顶部。

图 5-11

灭火器网格在盖子被塑形后的示例

![](img/636976_1_En_5_Fig10_HTML.jpg)

五个 3D 建模的瓶颈并排展示，从左到右编号为 1 到 5。每个瓶颈的设计略有不同，顶部和中部的形状和大小都有所变化。背景是一个网格图案，暗示着设计或建模软件界面。

图 5-10

在列表 5-4 中塑形盖子并关闭其顶部。（1）列表 5-3 末尾的网格。（2）从底部拉伸并缩放第二个盖子环，使其向内凹。（3）从底部拉伸并缩放第三个盖子环，使其突出。（4）拉伸并缩放顶部盖子环，使其向内凹。（5）折叠顶部的边缘以关闭盖子

### 添加细节和完成

当我们继续到`gen_stylized_fire_hydrant`的第五和最后一部分，如列表 5-5 所示，我们的目标是使用嵌套细节来完善模型，关闭底座的底部，切割边缘以在 subsurf 下保持锐度，并纠正法线。

```
bmesh.ops.inset_region(bm, faces=face_loop_pole_top, thickness=0.3, depth=0.1)
bmesh.ops.inset_individual(bm, faces=face_loop_pole_bottom, thickness=0.1, depth=-0.15)
bmesh.ops.inset_region(bm, faces=face_loops_dome, thickness=0.1, depth=-0.15)
bpy.ops.mesh.select_all(action='DESELECT')
bot_base_loop = base_loops[0]
if base_loops[0][0].verts[0].co[2] < base_loops[1][0].verts[0].co[2]
else base_loops[1]
for e in bot_base_loop:
e.select = True
bpy.ops.mesh.edge_face_add()
bpy.ops.mesh.select_all(action='DESELECT')
if add_geo_for_sharp_loops:
for l in loops_to_add_geo:
for e in l:
e.select = True
bpy.ops.mesh.bevel(offset=0.1, segments=2, loop_slide=False)
bpy.ops.mesh.select_all(action='DESELECT')
for nfldc in new_face_loops_dome_cap:
bpy.ops.mesh.select_all(action='DESELECT')
f0 = nfldc[0]
nfldc_loop_ref_edges = []
for e in f0.edges:
if e.verts[0].co[2] == e.verts[1].co[2]:
nfldc_loop_ref_edges.append(e)
select_edge_loops(bm, nfldc_loop_ref_edges, select_rings=False)
bpy.ops.mesh.bevel(offset=0.1, segments=2, loop_slide=False)
bpy.ops.mesh.select_all(action='DESELECT')
bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
bmesh.update_edit_mesh(fh_obj.data)
bpy.ops.object.mode_set(mode='OBJECT')
```

列表 5-5
函数`gen_stylized_fire_hydrant`，第 5 部分，添加细节，关闭底部，切割额外环以保持锐度，并纠正法线

我们将首先为顶部带、圆顶和柱子添加细节，如图 5-12 所示。首先，我们为顶部带添加一个凸出（`depth` > 0），使其看起来圆润（回想一下，我们在列表 5-2 中记录了面列表`face_loop_pole_top`）。然后，我们为柱子底部面环的每个其他部分添加一个凹槽（参见列表 5-2 中的`face_loop_pole_bottom`）。最后，我们为圆顶的每个其他部分添加凹槽（参见列表 5-3 中的`face_loops_dome`）。请注意，`bmesh.ops.inset_region`用于凹槽圆顶，因此属于圆顶不同水平面环的同一部分的面对象会自动分组在一起进行凹槽。

接下来，我们将关闭底座的底部，如图 5-13 所示。回想一下，我们将底座的顶部和底部边缘环保存在列表`base_loops`中（列表 5-1）。由于我们不确定哪个环是底部，我们通过比较两个环的第一个边的第一个端点的 Z 坐标（`base_loops[0][0].verts[0].co[2]`和`base_loops[1][0].verts[0].co[2]`）来确定——Z 坐标较小的那个是底部。我们选择这个环（通过迭代和选择每个边），并调用`bpy.ops.mesh.edge_face_add()`来填充它。

记住我们一直在跟踪的边列表（`loops_to_add_geo`），我们想要围绕这些边添加额外的边环以保持其在子表面下的尖锐？如果参数`add_geo_for_sharp_loops`为`True`，我们在这里执行此操作，通过一次选择`loops_to_add_geo`中的一个边环，并使用两个段调用`bpy.ops.mesh.bevel`。图 5-14 显示了所有切割的额外边环的可视化，包括底部的顶部和底部（来自列表 5-1 的`base_loops`），极底部的边环连接到底部（来自列表 5-2 的`pole_bottom_loop`），以及顶部和底部带环（极挤出`for`循环的最后两次迭代，在列表 5-2 中的`i >= num_pole_levels - 1`）。

此外，我们还想保持盖子尖锐。回想一下，我们从列表 5-4 中保存了盖子的面环到`new_face_loops_dome_cap`。由于我们保存了面环，我们必须首先从每个面环中获取顶部/底部边环，然后我们才能对其进行斜切。为此，我们获取每个面环的第一个面，并找到具有相同 Z 端点的边，并使用它们作为参考来调用`select_edge_loops`（列表 4-8）。然后我们使用两个段使用`bpy.ops.mesh.bevel`对其进行斜切，如图 5-15 所示。

我们通过调用`bmesh.ops.recalc_face_normals`来完成生成，以重新计算法线以确保它们都朝外。然后我们调用`bmesh.update_edit_mesh`将所有`bmesh`编辑刷新到`fh_obj`的网格数据，并将`fh_obj`切换到对象模式。

![](img/636976_1_En_5_Fig15_HTML.jpg)

该图像显示了圆柱形物体的两个 3D 模型视图，顶部有齿轮状结构。左侧视图突出显示带有白色箭头的侧面，箭头指向边缘，指示感兴趣或修改的区域。右侧视图显示顶部视角，箭头指向中央圆柱特征，表明关注顶部结构。模型显示在网格背景上，这是 3D 建模软件的典型背景。

图 5-15

在子表面下保持尖锐的边环周围的额外边环切割。白色箭头指出顶部三个盖子级别顶部和底部的边环，其中切割了额外的边环

![](img/636976_1_En_5_Fig14_HTML.jpg)

一个柱状底座的 3D 模型，以线框视图显示，展示了五个不同的部分，分别用数字 1 到 5 标记。该模型具有多层的圆柱形底部。箭头指向结构的特定部分，指示感兴趣或修改的区域。背景由网格组成，这是 3D 建模软件的典型背景，提供了比例和视角感。

图 5-14

在子表面下保持尖锐的边环周围的额外边环切割。（1）和（2）：底部的顶部和底部边环（`base_loops`）。（3）极底部的边环，连接到底部（`pole_bottom_loop`）。（4）顶部带环的底部边环（极挤出`for`循环中的`i == num_pole_levels-1`）。（5）顶部带环的顶部边环（极挤出`for`循环中的`i == num_pole_levels`）

![](img/636976_1_En_5_Fig13_HTML.jpg)

3D 建模软件界面显示了几何对象的两个视图。在左侧，线框视图显示了一个空心圆柱形形状，具有一系列同心环和多边形面。在右侧，实心视图以平面圆形形状呈现相同的对象。背景有一个网格，表示建模工作空间。

图 5-13

通过选择底部边环并调用`bpy.ops.mesh.edge_face_add()`来填充 n-gon 来关闭底部的底部

![](img/636976_1_En_5_Fig12_HTML.jpg)

图像显示了并排的两个 3D 模型，每个模型都有编号的部分。左侧模型具有锥形圆柱形状，底部较宽，标记为“1”，顶部较窄，标记为“2”。右侧模型显示了一个带有突出显示部分的直圆柱，标记为“3”。两个模型都是用多边形段构建的，突出显示的区域用橙色勾勒出来，表示已选择或强调的区域。背景由网格组成，这是 3D 建模软件的典型背景。

图 5-12

通过外凸和内凹来创建细节。（1）外凸（正深度内凹）顶部带。（2）内凹穹顶的每隔一个面。（3）内凹极底部级别的每隔一个面

### 通过改变参数生成各种消防栓

在本节中，我们将探讨如何通过改变`gen_stylized_fire_hydrant`（列表 5-1 至 5-5）的输入值来影响生成的网格，以了解我们可以实现的各种变化类型。图 5-16 和 5-17 展示了在章节示例的文本编辑器版本中调用`test_gen_fire_hydrant`生成的网格（或在扩展版本的“使用预设生成”按钮中按下）。这些函数调用过于冗长，难以在文本中列出和阅读，所以我会留给你在下载的源代码中查看它们，并鼓励你进一步实验。

![](img/636976_1_En_5_Fig16_HTML.jpg)
```

六种不同的消防栓设计在行中展示的 3D 渲染。每个消防栓都有独特的形状和细节，如不同的高度、宽度和喷嘴设计，展示了从简单到更复杂形式的多种风格。背景是一个典型的 3D 建模软件中的深色网格。

图 5-16

通过在章节示例的文本编辑器版本中调用`test_gen_fire_hydrant`或在扩展版本的“使用预设生成”按钮中按下生成的各种非风格化消防栓

注意图 5-16 中，从右到左的前四个模型是使用以下参数生成的：

1.  默认参数（16 段，无 subsurf）

2.  默认参数带有 subsurf 但*没有*保留锐利边缘（`subsurf=True`，`add_geo_for_sharp_loops=False`）

3.  默认参数带有 subsurf 和锐利边缘（`subsurf=True`，`add_geo_for_sharp_loops=True`）

4.  三十二段，带有三个级别的 subsurf 和锐利边缘（`num_cir_segments=32`，`subsurf=True`，`subsurf_level=3`，`add_geo_for_sharp_loops=True`）

你可以看到，切割额外的边缘环对于保持边缘锐利非常有效，即使在三个级别的 subsurf 下（图 5-16 中从右数第四个模型）。

![](img/636976_1_En_5_Fig17_HTML.jpg)

一组在 3D 建模环境中展示的六个抽象、波浪形的棋子。这些棋子的形状和高度不同，具有夸张的曲线和扭曲，类似于传统的棋子，但带有现代、艺术化的转折。背景显示一个网格，表明数字工作空间。

图 5-17

通过在章节示例的文本编辑器版本中调用`test_gen_fire_hydrant`或在扩展版本的“使用预设生成”按钮中按下生成的各种风格化消防栓

图 5-17 展示了六个具有不同数量柱子和圆顶级别以及柱子和圆顶弯曲因子的风格化模型。从左数第三个模型比默认值有 2.5 倍的柱子和圆顶弯曲因子，而从左数第五个模型有 1.5 倍的柱子弯曲因子和 1.25 倍的圆顶弯曲因子。

你可以看到，随着弯曲因子的提高，不仅弯曲更加明显，圆顶似乎也远离柱子，向顶部带的对面一侧移动。在没有 subsurf（从左数第一个、第四个、第五个和第六个模型）的情况下，模型看起来更机械，而有 subsurf（从左数第二个和第三个模型）的情况下，模型看起来更有机、更富有想象力。

## 将生成算法转换为扩展

在本节中，我将简要介绍如何将章节源代码的文本编辑器版本（`fire_hydrant_generator.py`）转换为扩展。我们将探讨如何将`gen_stylized_fire_hydrant`的参数设置为输入小部件，如何创建操作员以使用小部件值调用生成例程，以及如何将操作员暴露给用户在 UI 面板中。

### 将生成参数作为用户输入公开

扩展的目的是为用户提供一个界面来输入参数值并启动生成。现在你已经熟悉了`gen_stylized_fire_hydrant`，你将能够通过找到每个参数对应的`bpy.props`类型（例如，`num_cir_segments`作为`IntProperty`实例）来轻松规划这一点。我们将在本节中一起探讨这一点。

#### 使用 3D 光标作为输入指定位置

用户可能会希望在同一个场景中生成多个模型，因此他们能够指定每个网格的位置是有意义的。有几个可能的方法可以从用户那里获取位置`Vector`。一种方法是将它作为字符串输入（通过一个`StringProperty`，`subtype='NONE'`，正如我们在第 2 章中看到的）。这不是一个好的选择，因为用户输入向量的格式不明确（是否带括号？用逗号分隔数字？）。此外，你还需要将字符串转换为数字。更好的选择是让用户分别输入三个数字，在三个`FloatProperty`（或`IntProperty`）实例中（我们已经在第 2 章中看到了这些）。这仍然不是理想的，因为对于这样一个数量来说，需要管理很多单独的字段。

指定位置的一种直观方法是定位 3D 光标在视图中——这就是我在扩展中点击“生成”按钮时获取模型放置位置输入的方式。

让我们转到内置的 Python 控制台，并输入以下行来访问 3D 光标的当前位置：

```
>>> bpy.context.scene.cursor.location
Vector((0.0, 0.0, 0.0))
```

你可以尝试在视图中移动 3D 光标，并在控制台中再次访问此值以查看它如何改变。

即使 3D 光标在视图中隐藏（要隐藏 3D 光标，请取消选中“视图覆盖”下的“3D 光标”框），你也能以这种方式获取 3D 光标位置的合法`Vector`。

#### 为生成参数创建输入小部件

在处理完`location`参数后，`gen_stylized_fire_hydrant`的其余参数分别是字符串、整数、十进制数和布尔值，它们分别对应于`StringProperty`、`IntProperty`、`FloatProperty`和`BoolProperty`实例，如表 5-1 所示。

表 5-1

将`gen_stylized_fire_hydrant`的参数映射到`bpy.props`类型

| StringProperty | IntProperty | FloatProperty | BoolProperty |
| --- | --- | --- | --- |
| name | num_cir_segments | pole_radius | stylize |
|   | num_pole_levels | pole_bent_factor | subsurf |
|   | num_dome_levels | dome_bent_factor | add_geo_for_sharp_loops |
|   | subsurf_level |   |   |

现在，我们可以在`init_scene_vars()`函数中将每个参数实现为其对应的`bpy.props`类型场景变量，该函数将在`register()`中调用。由于我们已经从第 2 章的表 5-1 中了解了`bpy.props`类型，我们将在列表 5-6 中查看每种类型的一个示例。您可以回顾第 2 章以获取有关`init_scene_vars()`和`register()`在插件中用途的更多详细信息。

```
def init_scene_vars():
    bpy.types.Scene.fh_object_name = StringProperty(
        name="Object Name",
        description="火栓对象的名称",
        default="fire_hydrant",
        subtype="NONE")
    bpy.types.Scene.num_cir_segments = bpy.props.IntProperty(
        name="Num Segments",
        description="横截面的段数",
        default=16,
        max=64,
        min=8)
    bpy.types.Scene.pole_radius= bpy.props.FloatProperty(
        name="Pole Radius",
        description="火栓杆的半径",
        default=3.0,
        max=50.0,
        min=1.0)

    bpy.types.Scene.subsurf = bpy.props.BoolProperty(
        name="Subsurf",
        description="是否向生成的网格添加 subsurf 修改器",
        default=True)
```

列表 5-6
将参数实现为场景变量（除了）

您会注意到，我在列表 5-6 中的属性定义中使用了与`gen_stylized_fire_hydrant`的键值参数相同的默认值。例如，`num_cir_segments=16`和`bpy.types.Scene.num_cir_segments`的`default=16`。请注意，`bpy.types.Scene.fh_object_name`的默认值为`"fire_hydrant"`，当扩展加载时将显示在文本输入字段中；然而，这并不能阻止用户删除字符串并留下文本字段为空，在这种情况下，Blender 将抛出空字符串并将生成的对象的名称默认为“Object”。

虽然`gen_stylized_fire_hydrant`的参数没有限制，但我已在列表 5-6 中对`IntProperty`和`FloatProperty`实例的`max`和`min`值进行了限制，因为在用户界面中这样做通常是一个好主意，以防止用户意外输入无效或不合理的值（例如，会导致崩溃或使网格在视口中交互式编辑过于昂贵）。例如，对于`bpy.types.Scene.num_cir_segments`，我设置了`min`值为 8，以防止用户输入过多的段数用于火栓的横截面（您需要至少 3 个绝对最小值来生成有效的多边形，而 8 是一个合理的最小值）。

回想一下，`description`是在鼠标光标悬停在 UI 小部件上时显示的工具提示中的字符串。我建议您始终为`description`输入一个值，因为它有助于用户了解参数控制网格生成的哪个方面，以及其值可能如何影响生成的模型。

### 创建一个操作员以使用小部件值调用生成例程

下一步是创建一个名为`GenerateFireHydrantOperator`的操作员，它将使用场景变量（UI 小部件）的值调用`gen_stylized_fire_hydrant`，如列表 5-7 所示。

```
class GenerateFireHydrantOperator(Operator):
    bl_idname = "mesh.generate_fire_hydrant"
    bl_label = "Generate"
    """使用用户输入值生成消防栓网格"""
    def execute(self, context):
        gen_stylized_fire_hydrant(context, 
            context.scene.fh_object_name, 
            location=context.scene.cursor.location, 
            num_cir_segments=context.scene.num_cir_segments, 
            pole_radius=context.scene.pole_radius, 
            num_pole_levels=context.scene.num_pole_levels, 
            num_dome_levels=context.scene.num_dome_levels, 
            stylize=context.scene.stylize, 
            pole_bent_factor=context.scene.pole_bent_factor, 
            dome_bent_factor=context.scene.dome_bent_factor, 
            subsurf=context.scene.subsurf, 
            subsurf_level=context.scene.subsurf_level, 
            add_geo_for_sharp_loops=context.scene.add_geo_for_sharp_loops)
        self.report({'INFO'}, "使用用户输入值生成消防栓网格。")
        return {'FINISHED'}
```

列表 5-7：实现一个操作员以使用 UI 小部件的值调用生成例程

回想一下，要从场景变量`bpy.types.Scene.<variable>`访问值，您将使用`context.scene.<variable>`。例如，要在您的操作员中访问`bpy.types.Scene.num_cir_segments`的值，您将使用`context.scene.num_cir_segments`。

如前所述，在“使用 3D 光标作为输入以指定位置”部分中，我们通过`context.scene.cursor.location`访问 3D 光标的当前位置，并将其用作`location`参数的值。

### 在 UI 面板中显示输入小部件和操作员

现在，我们将添加输入小部件和用于调用生成例程的操作员到附加组件的 UI 面板中。列表 5-8 显示了扩展 UI 面板`FIRE_HYDRANT_GENERATOR_PT_ToolPanel`的实现摘录，该面板设置了面板布局并添加了`bpy.types.Scene.fh_object_name`（列表 5-6）作为文本输入小部件和操作员`GenerateFireHydrantOperator`（列表 5-7）作为按钮。

```
class FIRE_HYDRANT_GENERATOR_PT_ToolPanel(bpy.types.Panel):
    bl_idname = "FIRE_HYDRANT_GENERATOR_PT_ToolPanel"
    bl_label = "FIRE_HYDRANT_GENERATOR"
    bl_space_type = 'VIEW_3D'
    bl_region_type = 'UI'
    bl_category = 'Tool'
    """消防栓生成工具"""
    def draw(self, context):
        layout = self.layout
        col0 = layout.column()
        box0 = col0.box()
        box0.label(text="生成参数:", icon='TEXT')
        r = box0.row(align=True)
        r.prop(context.scene, "fh_object_name")
        
        box0.operator("mesh.generate_fire_hydrant", icon='MESH_DATA')
```

列表 5-8：消防栓生成扩展的 UI 面板摘录

要将场景变量`bpy.types.Scene.<variable>`作为 UI 小部件添加，你将在面板布局下的一个框中创建一个行，如下所示：

```
r = box0.row(align=True)
```

然后，将场景变量作为小部件添加到行中，如下所示：

```
r.prop(context.scene, "")
```

例如，你可以将`bpy.types.Scene.fh_object_name`添加到行中，如下所示：

```
r.prop(context.scene, "fh_object_name")
```

要将操作员作为按钮添加到面板中，你将使用操作员的`bl_idname`。例如，要添加调用我们的生成例程的操作员`GenerateFireHydrantOperator`（列表 5-7），你将使用其`bl_idname`的值，即`mesh.generate_fire_hydrant`，如下所示：

```
box0.operator("mesh.generate_fire_hydrant", icon='MESH_DATA')
```

将显示在按钮上的文本是操作员的`bl_label`，对于`GenerateFireHydrantOperator`是`"Generate"`。你可以在图 5-18 中看到扩展的完成 UI 面板。

![img/636976_1_En_5_Fig18_HTML.jpg](img/636976_1_En_5_Fig18_HTML.jpg)

该图像显示了一个“消防栓生成器”工具的软件界面。它包括调整参数的选项，例如将“段数”设置为 16，“柱半径”为 3.00，“柱级别数”和“圆顶级别数”都设置为 3。已选中“Subsurf”选项，并设置为 2 级，同时选中“为 Subsurf 切割额外环”。还有标记为“Generate”和“使用预设生成”的按钮。该界面是 3D 建模软件的一部分，还有影响原点、位置和父级的变换选项。

图 5-18：消防栓生成扩展的 UI 面板。（1）将场景变量`bpy.types.Scene.fh_object_name`添加为文本输入小部件。（2）将操作员`GenerateFireHydrantOperator`添加为按钮

### 完成扩展实现

回想一下，在第 2 章中，为了完成扩展的实现，你需要创建一个`del_scene_vars()`函数，该函数删除由`init_scene_vars()`（在这种情况下，我们为`gen_stylized_fire_hydrant`的参数创建的一对一 UI 小部件）定义的每个场景变量，如列表 5-9 所示。

你还需要创建一个`register()`函数，该函数调用`init_scene_vars()`来初始化场景变量，以及`bpy.utils.register_class`来注册你为附加组件实现的每个操作员类。还需要一个`unregister()`函数来撤销`register()`所做的所有操作，分别调用`del_scene_vars()`和`bpy.utils.unregister_class`。当用户安装（卸载）你的扩展时，Blender 会在你的附加组件的`__init__.py`文件中调用`register()`（`unregister()`）函数。

最后，作为一个提醒，你还需要创建一个“blender_manifest.toml”文件，该文件包含你的扩展的元数据，并将其放置在与扩展包同名的文件夹中与`__init__.py`一起。你可以回顾第 2 章以获得更新。

```
def del_scene_vars():
    del bpy.types.Scene.fh_object_name
    del bpy.types.Scene.num_cir_segments
    del bpy.types.Scene.pole_radius
    del bpy.types.Scene.num_pole_levels
    del bpy.types.Scene.stylize
    del bpy.types.Scene.subsurf_level
    del bpy.types.Scene.add_geo_for_sharp_loops
    del bpy.types.Scene.pole_bent_factor
    del bpy.types.Scene.dome_bent_factor

classes = [GenerateFireHydrantOperator,
           GenerateFireHydrantsWithPresetsOperator,
           FIRE_HYDRANT_GENERATOR_PT_ToolPanel]

def register():
    for c in classes:
        bpy.utils.register_class(c)
    init_scene_vars()

def unregister():
    for c in classes:
        bpy.utils.unregister_class(c)
    del_scene_vars()
```

Listing 5-9 通过定义 `del_scene_vars()`、`register()` 和 `unregister()` 函数来完成扩展的实现

## 摘要

在本章中，你基于第 3 章和第 4 章中学到的技能，开发了你第一个过程式生成算法，用于生成风格化的消防栓网格。从一个具有空网格数据和用于修改它的 `bmesh` 实例的占位符对象开始，你首先添加了一个圆柱原语来形成基础，然后通过连续拉伸和塑形将消防栓向上生长。

你还学会了利用从先前的 `bpy.ops.mesh` 操作（例如从消防栓帽上的拉伸面环）中留下的网格选择，来链式执行另一个编辑，或将新几何体保存到列表中以供以后修改。

此外，你还学会了根据其构成边的相对位置识别边环的几种方法。例如，你发现你可以通过获取每个环的第一个边并比较其端点的 Z 坐标来确定两个环中哪个在顶部。你还学会了通过剖析其中一个面并找到具有相等 Z 坐标端点的该面的边来提取包围面环的边环。

添加 `Subsurf` 修改器是快速细化生成网格的好方法；然而，它也倾向于过度圆润化硬表面模型并使其失去锐利边缘。通过使用你学到的识别和选择环的技术，你能够在生成过程结束时将你打算保持锐利的边保存到列表中，并在它们周围切割额外的环。

为了完成模型，你通过内嵌和外嵌面并在清理时纠正法线来创建消防栓柱和圆顶的细节。你还探讨了如何更改参数设置影响生成的结果。

最后但并非最不重要的是，你学会了如何通过创建允许用户输入生成参数的小部件和调用生成例程的操作员的按钮，将你开发的过程式生成例程转换为扩展。