# 7. Spanner 入门

现在我们已经了解了 Cloud Spanner 的基本概念、其各种特性以及处理数据的方式，让我们开始使用它。

在本章中，我们将介绍：

*   使用 Cloud Console 操作 Spanner

*   创建一个以 Spanner 为数据库的 Python 程序

让我们从配置我们的实例开始。我们现在知道，实例是为在实例内创建的数据库所使用的资源分配。

## 配置 Cloud Spanner 实例

导航到 URL `https://console.cloud.google.com/`。如果尚未登录，请使用您的 Google 帐户登录，并确保在项目下拉菜单中选择了您的项目。为了运行 Cloud Spanner 的所有练习，我们创建了一个名为 `DemoSpanner` 的项目。图 7-1 显示了所选项目。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig1_HTML.jpg](img/489070_1_En_7_Fig1_HTML.jpg)

图 7-1 项目选择

接下来，我们打开左侧导航菜单，在“存储”部分下方选择“Spanner”，如图 7-2 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig2_HTML.jpg](img/489070_1_En_7_Fig2_HTML.jpg)

图 7-2 “存储”部分下的 Spanner

或者，我们可以在搜索栏中输入“spanner”，然后从下拉菜单中选择“Spanner”，如图 7-3 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig3_HTML.jpg](img/489070_1_En_7_Fig3_HTML.jpg)

图 7-3 搜索栏中的 Spanner（顶部面板）

这将带我们进入 Cloud Spanner API 页面，如图 7-4 所示。点击**启用**。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig4_HTML.jpg](img/489070_1_En_7_Fig4_HTML.jpg)

图 7-4 Cloud Spanner API 页面

### 注意

该页面仅在首次访问时显示，后续访问将直接跳转到 Cloud Spanner 页面。

启用 API 需要几秒钟时间，之后我们会重定向到 Cloud Spanner 页面。图 7-5 展示了该页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig5_HTML.jpg](img/489070_1_En_7_Fig5_HTML.jpg)

图 7-5 Cloud Spanner 页面

您会看到*创建实例*按钮。点击*创建实例*。这将带我们进入如图 7-6 所示的表单，其中包含了设置实例所需的所有信息。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig6_HTML.jpg](img/489070_1_En_7_Fig6_HTML.jpg)

图 7-6 Cloud Spanner 创建实例页面

让我们从实例标识开始。第一部分允许我们为实例提供名称和 ID。我们首先指定一个用户友好的名称，这仅用于显示目的。我们将实例命名为 `DemoCloudSpanner`。接下来，我们指定实例 ID，该标识符不仅用于唯一标识实例，还将用于与实例的任何通信。我们将其命名为 `democloudspanner`。

接下来，我们选择配置。这为我们提供了两个选项：区域和多区域。选择区域选项会显示已配置的区域，如图 7-7 所示，使我们能够选择最适合我们读写工作负载的区域。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig7_HTML.jpg](img/489070_1_En_7_Fig7_HTML.jpg)

图 7-7 区域配置

多区域选项会显示已配置的大洲，使我们能够选择最能覆盖我们工作负载区域的大洲。图 7-8 显示了可用大洲的列表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig8_HTML.jpg](img/489070_1_En_7_Fig8_HTML.jpg)

图 7-8 多区域配置

对于此示例，我们选择区域选项，并选择 `asia-east1` 区域。当我们进行选择时，可以在右侧面板中查看配置详情，如图 7-9 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig9_HTML.jpg](img/489070_1_En_7_Fig9_HTML.jpg)

图 7-9 配置详情

接下来，我们为实例分配节点。我们知道，节点决定了实例在其所有区域中可用的服务和存储资源。在选择时，我们可以参考 GCP 提供的节点指南，如图 7-10 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig10_HTML.jpg](img/489070_1_En_7_Fig10_HTML.jpg)

图 7-10 节点指南

对于此示例，我们保留默认分配的一个节点。所有输入就绪后，创建实例页面如图 7-11 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig11_HTML.jpg](img/489070_1_En_7_Fig11_HTML.jpg)

图 7-11 已填写所有输入的创建实例页面

检查费用，并根据需要调整。点击创建，等待几秒钟，Google 会为我们配置实例。实例创建成功后，我们将重定向到实例详情页面，如图 7-12 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig12_HTML.jpg](img/489070_1_En_7_Fig12_HTML.jpg)

图 7-12 Spanner 实例详情页面

让我们花点时间熟悉一下页面上可用的选项。所有可能的实例操作都显示在顶部面板中。

编辑实例选项允许我们调整分配的节点。实际上，无需预先规划和预测所需资源，而是可以使用编辑选项随时更改节点。图 7-13 显示了编辑实例页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig13_HTML.jpg](img/489070_1_En_7_Fig13_HTML.jpg)

图 7-13 编辑实例页面

此外，此选项还允许我们随时更改实例名称。在编辑实例选项旁边，我们有选项可以在实例内的数据库中导入/导出数据。

### 注意

虽然 Google 的高可用性声明可能保证您不会因硬件或数据库故障而丢失任何数据，但我们仍应具备备份能力，以防止人为错误（例如意外删除表）、破坏/间谍活动、应用程序缺陷等。因为高可用性保证不能替代完善的备份策略。Cloud Spanner 提供了导入/导出选项，允许我们将数据库备份为 Avro 格式。

点击导出，填写所需信息，例如目标 Google Cloud Storage 存储桶、要导出的数据库。数据库将以 Avro 格式备份到 Google Cloud Storage。图 7-14 显示了导出页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig14_HTML.jpg](img/489070_1_En_7_Fig14_HTML.jpg)

图 7-14 导出数据页面

要恢复数据库，请使用导入选项，填写输入信息，例如要从中恢复数据的 Google Cloud Storage 文件夹、要恢复数据的数据库名称。图 7-15 显示了导入数据页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig15_HTML.jpg](img/489070_1_En_7_Fig15_HTML.jpg)

图 7-15 导入数据页面

### 注意

实际的导出和导入是使用 Google Cloud DataFlow 完成的，我们将为此 DataFlow 操作付费。

要使导出选项生效，我们必须在实例中创建数据库。

导入选项将数据恢复到新数据库。

除了上述选项，我们还有创建数据库和删除实例本身的选项。此外，我们还有一个概览选项卡和一个监控选项卡。概览选项卡提供实例的摘要视图，而监控选项卡使我们能够监控实例的性能和使用情况，如图 7-16 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig16_HTML.jpg](img/489070_1_En_7_Fig16_HTML.jpg)

图 7-16 监控选项卡

如图所示，当前小时被选中，但它允许我们更改时间过滤器并查看最近 30 天的数据。

请随意探索实例详情页面以熟悉它。现在我们已经配置了 Spanner 实例，让我们开始使用它。我们将从访问实例并使用 Cloud Console 开始。让我们开始使用 Cloud Console。

## Cloud Console 入门

本演练将连接到 Spanner 实例 `democloudspanner`，创建数据库和表，将数据加载到创建的表中，并运行一些示例查询。

### 连接到 Spanner 实例

登录 Google Web 控制台后，与其他活动一样，首先确保选择了我们的 Spanner 项目 `DemoSpanner`。接下来，通过在存储部分下选择 Spanner 来导航到 Spanner 实例页面。这将带我们进入 Spanner 页面，该页面列出了项目中创建的 Spanner 实例。图 7-17 显示了实例页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig17_HTML.jpg](img/489070_1_En_7_Fig17_HTML.jpg)

图 7-17 列出了 `DemoCloudSpanner` 的 Spanner 实例页面

点击实例以打开实例详情页面。

### 创建数据库

在实例详情页面，点击顶部面板中的“创建数据库”。这将跳转到“创建数据库”页面，如图 7-18 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig18_HTML.jpg](img/489070_1_En_7_Fig18_HTML.jpg)

图 7-18 在 Spanner 中创建数据库（第一步）

这是一个两步过程。第一步，我们为数据库命名。在本例中，我们将其命名为 `songs`。点击“继续”。图 7-19 展示了第二步。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig19_HTML.jpg](img/489070_1_En_7_Fig19_HTML.jpg)

图 7-19 在 Spanner 中创建数据库（第二步）

第二步（也是可选步骤）会提示我们指定模式，即为数据库创建表和索引。现在，我们先创建一个空数据库，保持此步骤不变，然后点击“创建”。几秒钟后，数据库将创建完成，我们会重定向到数据库详情页面，如图 7-20 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig20_HTML.jpg](img/489070_1_En_7_Fig20_HTML.jpg)

图 7-20 数据库详情页面

此页面使我们能够创建模式并针对数据库执行其他操作。请随意浏览此页面以熟悉它。我们将在后续内容中探索其中的一些选项。由于数据库创建时未定义任何模式，我们可以看到在“表”部分下，目前不存在任何表。

### 创建模式

接下来，我们继续创建模式。在本例中，我们将模拟一个音乐应用，并创建两个表。第一个表 `Album` 存储专辑详情，包含歌手姓名、专辑发行日期等字段。第二个表存储专辑的评分详情。

让我们开始吧。在实例详情页面中，点击数据库名称，导航到“数据库详情页面”。图 7-21 显示了实例详情页面，在数据库部分下列出了 `song` 数据库。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig21_HTML.jpg](img/489070_1_En_7_Fig21_HTML.jpg)

图 7-21 列出 `Songs` 数据库的实例详情页面

点击该数据库，我们将重定向到数据库详情页面，如上文图 7-20 所示。点击“表”部分下的“创建表”。我们将重定向到“创建表”表单，如图 7-22 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig22_HTML.jpg](img/489070_1_En_7_Fig22_HTML.jpg)

图 7-22 在 `Songs` 数据库中创建表

如我们所见，有两种指定模式的选项。第一种是使用 GUI，如图 7-22 所示。另一种选项是使用 DDL 命令。要启用另一种选项，我们只需切换“以文本形式编辑”开关。这将启用一个界面，如图 7-23 所示，允许我们输入 DDL 命令。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig23_HTML.jpg](img/489070_1_En_7_Fig23_HTML.jpg)

图 7-23 使用 DDL 命令在 `Songs` 数据库中创建表

在本例中，我们将使用第一个选项——GUI 界面来定义我们的模式。再次切换“以文本形式编辑”选项，我们将回到 GUI 界面。

我们从第一个表开始。使用 GUI 创建表是一个三步过程。第一步提示我们指定名称，本例中我们将其命名为 `album`。点击“继续”。图 7-24 展示了第二步，它允许我们添加列详情。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig24_HTML.jpg](img/489070_1_En_7_Fig24_HTML.jpg)

图 7-24 创建表（第二步）添加列

点击“添加列”。它会提示我们指定名称、数据类型以及该列是否可为空，如图 7-25 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig25_HTML.jpg](img/489070_1_En_7_Fig25_HTML.jpg)

图 7-25 添加新列

我们可以通过点击“类型”下拉菜单来查看支持的数据类型。图 7-26 列出了支持的数据类型。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig26_HTML.jpg](img/489070_1_En_7_Fig26_HTML.jpg)

图 7-26 支持的数据类型

让我们创建第一个列 `albumId`。图 7-27 显示了为 `AlbumId` 填写的所有详情。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig27_HTML.jpg](img/489070_1_En_7_Fig27_HTML.jpg)

图 7-27 为列 `AlbumId` 填写的详情

点击“完成”。图 7-28 显示了新添加的列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig28_HTML.jpg](img/489070_1_En_7_Fig28_HTML.jpg)

图 7-28 新列已添加

类似地，我们将使用“添加列”选项添加所有其他列。添加完所有列后，屏幕将如图 7-29 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig29_HTML.jpg](img/489070_1_En_7_Fig29_HTML.jpg)

图 7-29 `Album` 表的列

如有需要，我们可以随时点击列旁边的编辑选项来修改列详细信息。图 7-30 展示了列标题的编辑界面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig30_HTML.jpg](img/489070_1_En_7_Fig30_HTML.jpg)

图 7-30 编辑列

这不仅让我们能够编辑列详细信息，还可以在需要时通过点击蓝色栏中的删除图标来删除列。或者，我们也可以将鼠标悬停在列名上，选择删除图标来删除列。图 7-31 展示了将鼠标悬停在“年份”列上时显示的删除图标。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig31_HTML.jpg](img/489070_1_En_7_Fig31_HTML.jpg)

图 7-31 鼠标悬停时删除

指定完列详细信息后，点击“继续”。这将带我们进入最后一步，如图 7-32 所示，用于设置主键。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig32_HTML.jpg](img/489070_1_En_7_Fig32_HTML.jpg)

图 7-32 设置主键

默认选中“单列主键”，并且“列”下拉菜单中已选中表的第一列，如图 7-32 所示。要指定包含多列的主键，请在“键类型”下选择“复合”选项。图 7-33 展示了选中“复合列”选项的情况，默认已添加表的第一列作为其中一个键列。可以使用“添加列”选项来添加更多列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig33_HTML.jpg](img/489070_1_En_7_Fig33_HTML.jpg)

图 7-33 复合主键

图 7-34 展示了“添加列”选项，我们可以在其中选择列并指定排序方向。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig34_HTML.jpg](img/489070_1_En_7_Fig34_HTML.jpg)

图 7-34

复合主键 – 添加列

已添加的列也可以进行编辑，我们可以完全移除该列，或者更改列详细信息及其排序方向，如图 7-35 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig35_HTML.jpg](img/489070_1_En_7_Fig35_HTML.jpg)

图 7-35

复合主键 – 编辑列

与列详细信息类似，我们也可以将鼠标悬停在列上直接删除列，如图 7-36 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig36_HTML.jpg](img/489070_1_En_7_Fig36_HTML.jpg)

图 7-36

复合主键 – 鼠标悬停删除

在本示例中，我们保留默认的“单列主键”类型选项，并在“列”下拉菜单中选择 `AlbumId`。图 7-37 展示了为 `Album` 表填写的所有详细信息。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig37_HTML.jpg](img/489070_1_En_7_Fig37_HTML.jpg)

图 7-37

`Album` 表详细信息

此时，我们可以查看生成的 DDL。切换“以文本形式编辑”选项。图 7-38 展示了生成的 DDL。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig38_HTML.jpg](img/489070_1_En_7_Fig38_HTML.jpg)

图 7-38

`Albums` 创建 DDL 语句

如果需要任何更改，我们可以直接在 DDL 文本中编辑，或者切换回 GUI 界面进行必要的修改。确认详细信息无误后，我们点击“创建”。几秒钟内表即创建完成，控制权将重定向到表详细信息页面，如图 7-39 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig39_HTML.jpg](img/489070_1_En_7_Fig39_HTML.jpg)

图 7-39

`Album` 表详细信息页面

这使我们能够对创建的表执行操作，例如创建二级索引、执行查询、编辑模式、插入数据等。请随意探索可用的选项。目前，我们保持该表不变，继续创建下一个表 `Rating`。

导航回歌曲数据库详细信息页面，再次点击“创建表”。这次，除了其他选项外，我们还有一个*交错到另一个表中*的选项。图 7-40 展示了带有交错选项的创建表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig40_HTML.jpg](img/489070_1_En_7_Fig40_HTML.jpg)

图 7-40

使用交错选项创建表

由于 `Rating` 表存储的是对 `Album` 表中存在的专辑的评分，这两个表很可能会被一起查询，因此我们在此选择交错选项。

让我们创建表。首先为表命名，此处我们将其命名为 `rating`。选择*交错到另一个表中*选项。一旦我们选择该选项，系统将提示我们选择此表要交错到的目标表。`Album` 作为默认选项被选中，因为它是唯一已创建的表。我们保留此选择。接下来，我们选择“删除父-子行”选项，因为我们的需求是当删除一个专辑时，同时删除关联的评分。输入所有信息后，屏幕将如图 7-41 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig41_HTML.jpg](img/489070_1_En_7_Fig41_HTML.jpg)

图 7-41

创建表 `Rating` 步骤 1

点击*继续*以添加列详细信息。由于表是交错的，父表的主键列会被继承并作为子表（`rating`）列列表的一部分添加，如图 7-42 所示。正如我们所见，此列不可编辑，这意味着父表的主键列不能被移除或更改。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig42_HTML.jpg](img/489070_1_En_7_Fig42_HTML.jpg)

图 7-42

交错表 – 父表的主键列

与我们之前为 `albums` 表所做的操作类似，点击*添加列*来添加所有相关列。图 7-43 展示了为 `rating` 表添加的所有列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig43_HTML.jpg](img/489070_1_En_7_Fig43_HTML.jpg)

图 7-43

`Rating` 列详细信息

接下来点击*继续*以指定主键。由于是交错表，父表的主键会被继承并添加到主键列列表中，如图 7-44 所示。键类型设置为*复合*且不可编辑，因为该键将是父表和子表的组合，并且始终包含多个列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig44_HTML.jpg](img/489070_1_En_7_Fig44_HTML.jpg)

图 7-44

`Rating` 主键 – 继承的父表键

点击*添加列*以添加将成为主键一部分的子表列。在此处，我们选择 `RatingId` 并保留默认排序，即升序。图 7-45 展示了键的列选择。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig45_HTML.jpg](img/489070_1_En_7_Fig45_HTML.jpg)

图 7-45

`Rating` 复合主键

点击*完成*。所有输入就绪后，表单如图 7-46 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig46_HTML.jpg](img/489070_1_En_7_Fig46_HTML.jpg)

图 7-46

`Rating` 表详细信息

点击 *以文本形式编辑*，查看使用 Cloud Spanner 数据定义语言生成的等效命令。图 7-47 展示了生成的 DDL 语句。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig47_HTML.jpg](img/489070_1_En_7_Fig47_HTML.jpg)

图 7-47

评分表 DDL 语句

点击 *创建*。几秒钟后，表将被创建，与之前一样，我们将被重定向到其表详情页面，如图 7-48 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig48_HTML.jpg](img/489070_1_En_7_Fig48_HTML.jpg)

图 7-48

评分表详情页面

左侧面板显示数据库层级结构，如图 7-49 所示。其中列出了在此实例上创建的数据库以及每个数据库下的表详情。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig49_HTML.jpg](img/489070_1_En_7_Fig49_HTML.jpg)

图 7-49

左侧面板列出数据库及其表

完成上述步骤后，我们创建了一个实例，其中包含数据库 `Songs`，该数据库包含两个表：`Album` 和 `Ratings`。

### 读取和写入数据

现在表已就绪，让我们向其中加载一些示例数据。导航到数据库详情页面，点击顶部面板或左侧面板中的 *查询*，如图 7-50 高亮所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig50_HTML.jpg](img/489070_1_En_7_Fig50_HTML.jpg)

图 7-50

数据库详情页面中的查询选项

这将打开查询控制台，如图 7-51 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig51_HTML.jpg](img/489070_1_En_7_Fig51_HTML.jpg)

图 7-51

查询控制台

首先，我们使用下面的 `insert` 命令将数据加载到 `album` 表中。

```
insert into album(albumid,title,year,singer)
values
('a1','something to remember',1981,'four tops'),
('a2','just cant get enough',1981,'Depeche mode'),
('a3','foolish beat',1987,'Debbie gibson'),
('a4','moments in love',1984,'ArtofNoise'),
('a5','HeadToToe',1987,'Lisa'),
('a6','eternal flame',1988,'The Bangles'),
('a7','money for nothing',1985,'dire Straits')
```

将命令粘贴到文本区域后，点击 *运行查询*。几秒钟后，数据将被插入到表中，如图 7-52 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig52_HTML.jpg](img/489070_1_En_7_Fig52_HTML.jpg)

图 7-52

在专辑表中插入的行

为了验证，点击左侧面板中的 *Album* 表，然后在表详情页面点击 *数据选项卡*。我们将能够看到插入的数据，如图 7-53 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig53_HTML.jpg](img/489070_1_En_7_Fig53_HTML.jpg)

图 7-53

专辑表数据选项卡

除了使用上述方法，我们还可以使用 *数据选项卡* 中的 *插入* 按钮在表中插入行。接下来，我们使用下面的 *insert* 命令将数据插入到 *rating* 表中。

```
insert into rating(albumid,ratingid,user,ratinggivenon,rating)
values
('a1',1,'demo1','2019-01-01',4.5),
('a1',2,'demo2','2019-02-11',4.0),
('a7',3,'demo3','2019-01-21',3.5),
('a1',4,'demo4','2019-06-01',1.5),
('a4',5,'demo5','2019-05-19',2.5),
('a5',6,'demo1','2019-01-03',4.0),
('a3',7,'demo4','2019-01-05',4.5),
('a2',8,'demo6','2019-01-08',3.5),
('a1',9,'demo7','2019-01-10',3.0),
('a6',10,'demo1','2019-04-13',4.5),
('a7',11,'demo1','2019-01-21',4.0),
('a1',12,'demo8','2018-12-31',2.5),
('a3',13,'demo0','2019-02-14',1.5),
('a2',14,'demo11','2019-01-12',4.5),
('a5',15,'demo1','2019-09-18',4.0),
('a4',16,'demo15','2019-01-01',3.0),
('a1',17,'demo19','2019-01-05',2.0),
('a2',18,'demo1','2019-08-10',1.0),
('a3',19,'demo9','2019-10-12',4.5),
('a4',20,'demo18','2019-06-30',4.0),
('a5',21,'demo19','2019-01-02',4.0),
('a6',22,'demo12','2019-01-05',3.5),
('a7',23,'demo14','2019-06-08',2.0)
```

点击 *运行查询* 将数据插入表中。图 7-54 显示了插入表中的记录。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig54_HTML.jpg](img/489070_1_En_7_Fig54_HTML.jpg)

图 7-54

在评分表中插入的行

与 *Album* 类似，点击 *rating* 表，并在表详情页面选择 *数据选项卡*，以验证数据是否已插入，如图 7-55 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig55_HTML.jpg](img/489070_1_En_7_Fig55_HTML.jpg)

图 7-55

评分表数据选项卡

数据就绪后，现在让我们开始查询这些表。通过点击左侧面板中数据库下方的 *查询* 导航到查询控制台。这将打开查询控制台。

让我们从一个非常简单的查询开始，我们希望查看按专辑划分的评分详情。执行以下查询。

```
SELECT *
FROM Album A, Rating R
WHERE A.AlbumId = R.AlbumId
```

此查询将按专辑显示迄今为止提供的所有评分，如图 7-56 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig56_HTML.jpg](img/489070_1_En_7_Fig56_HTML.jpg)

图 7-56

按专辑统计的评分

现在，假设我们想从已加载的数据中回答以下问题。

*   每年发行了多少张专辑？

*   请给出发行数量最多的两个年份。

*   每张专辑有多少用户进行了评分？

*   显示评分高于某个数值（例如大于 2）的专辑。

*   按收到的平均评分降序显示专辑，并且将评分最高的专辑排在首位。

*   显示平均评分大于或等于 4 的专辑。

*   显示特定歌手（例如 Lisa）的平均评分。

让我们开始使用 SQL 查询来逐一解答这些问题。

**查询 1：每年发行了多少张专辑？**

```
select year, count(*) albumsreleased
from album
group by year;
```

输出结果如图 7-57 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig57_HTML.jpg](img/489070_1_En_7_Fig57_HTML.jpg)

图 7-57

每年发行的专辑数量

**查询 2：请给出发行数量最多的两个年份？**

为了回答这个问题，我们将在上述查询中添加排序和限制子句。需要在控制台中执行的查询如下：

```
select year, count(*) albumsreleased
from album
group by year
order by 2 desc limit 2;
```

输出结果是发行数量最多的两个年份，如图 7-58 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig58_HTML.jpg](img/489070_1_En_7_Fig58_HTML.jpg)

图 7-58

发行数量最多的两个年份

**查询 3：每张专辑有多少用户进行了评分？**

```
select a.title, count(r.user) RatingsRecieved
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
```

输出结果如下方图 7-59 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig59_HTML.jpg](img/489070_1_En_7_Fig59_HTML.jpg)

图 7-59

按专辑统计的投票数

**查询 4：显示评分高于 2 的专辑。**

此查询是上述查询的扩展，我们通过投票数过滤数据，并排除投票数小于 2 的专辑。需要执行的查询如下：

```
select a.title, count(r.user) RatingsRecieved
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
having count(r.user)>2
```

输出结果如图 7-60 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig60_HTML.jpg](img/489070_1_En_7_Fig60_HTML.jpg)

图 7-60

投票数大于 2 的专辑

我们可以看到，专辑 `eternal flame` 没有显示在输出中，因为它是唯一一张评分数为 2 的专辑。

**查询 5：按收到的平均评分降序（从高到低）显示专辑列表**

```
select a.title, avg(r.rating) avgrating
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
order by 2 desc
```

输出结果如图 7-61 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig61_HTML.jpg](img/489070_1_En_7_Fig61_HTML.jpg)

图 7-61 按专辑统计的平均评分

## 查询 6：显示平均评分大于或等于 4 的专辑

```
select a.title, avg(r.rating) avgrating
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
having avg(r.rating)>=4
```

输出结果如下方图 7-62 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig62_HTML.jpg](img/489070_1_En_7_Fig62_HTML.jpg)

图 7-62 平均评分大于或等于 4 的专辑

## 查询 7：显示特定歌手（例如 Lisa）的平均评分

最后一个查询是显示给定歌手/艺人的所有专辑的平均评分。这里涉及的艺人是 Lisa。为了回答这个问题，我们执行以下查询：

```
select avg(r.rating) avgrating
from album a inner join rating r
on a.albumid=r.albumid
where a.singer='Lisa'
```

输出结果如下方图 7-63 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig63_HTML.jpg](img/489070_1_En_7_Fig63_HTML.jpg)

图 7-63 Lisa 的平均评分

现在我们已经熟悉了如何使用 Cloud Console 操作 Spanner，接下来让我们开始使用 Spanner 进行编程。

## Python 程序 – Feast Out

Feast Out 程序是我们用 Python 编写的程序，在第 3 章中我们使用 CloudSQL 作为数据库开发了它。该程序维护已注册餐厅的列表，并在用户访问时捕获反馈以及用户详细信息。现在让我们使用 Spanner 作为数据库重新开发这个程序。重申一下，该程序允许用户执行以下操作：

*   注册一家新餐厅
*   捕获用户对到访餐厅的反馈
*   捕获用户详细信息
*   更新用户详细信息
*   注销一家现有餐厅
*   找出评分最高的餐厅
*   根据指定参数（例如食物质量）找出排名前 2 的餐厅
*   找出生日在指定日期一周内的用户
*   找出其任何特殊纪念日在指定月份内的用户

在开始编程之前，我们首先要做的是在 Spanner 中创建数据库。为此，我们将使用之前创建的 `DemoSpanner` 项目和 `democloudspanner` 实例。

### 数据库模式

与之前类似，我们先创建一个名为 *eatout* 的空数据库。图 7-64 展示了 *eatout* 数据库的创建表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig64_HTML.jpg](img/489070_1_En_7_Fig64_HTML.jpg)

图 7-64 创建数据库 eatout

数据库创建完成后，我们接着创建数据表。与之前一样，打开创建数据表表单，但这次我们不使用图形用户界面选项，而是使用 DDL 命令。如我们所知，要输入 DDL 语句，需切换 *Edit as Text* 选项。

用于创建 *restaurant* 表的 Spanner DDL 如下所示。

```
CREATE TABLE restaurant (
id STRING(10) NOT NULL,
name STRING(50) NOT NULL,
cuisine STRING(50) NOT NULL,
region STRING(50) NOT NULL,
location STRING(50) NOT NULL,
) PRIMARY KEY (id)
```

图 7-65 展示了粘贴了 *restaurant* 表 DDL 命令的创建数据表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig65_HTML.jpg](img/489070_1_En_7_Fig65_HTML.jpg)

图 7-65 创建 restaurant 表

用于创建 *userdetails* 表的 DDL 如下所示。

```
CREATE TABLE userdetails (
id STRING(10) NOT NULL,
name STRING(50) NOT NULL,
phonenumber STRING(50) NOT NULL,
emailid STRING(50),
birthday DATE,
spousebirthday DATE,
anniversary DATE,
) PRIMARY KEY (id);
CREATE UNIQUE INDEX phoneindex ON userdetails (phonenumber);
```

图 7-66 展示了粘贴了 *userdetails* 表 DDL 命令的创建数据表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig66_HTML.jpg](img/489070_1_En_7_Fig66_HTML.jpg)

图 7-66 创建 UserDetails 表

最后，以下是用于创建 *userfeedback* 表的 DDL。

```
CREATE TABLE userfeedback (
id STRING(10) NOT NULL,
userid STRING(10) NOT NULL,
visitdate DATE NOT NULL,
foodquality INT64 NOT NULL,
servicequality INT64 NOT NULL,
ambience INT64 NOT NULL,
livemusic INT64 NOT NULL,
valueformoney INT64 NOT NULL,
cleanliness INT64 NOT NULL,
foodvariety INT64 NOT NULL,
feedbackid STRING(10) NOT NULL,
) PRIMARY KEY (id, feedbackid), INTERLEAVE IN PARENT restaurant ON DELETE CASCADE
```

图 7-67 展示了粘贴了 *userfeedback* 表 DDL 命令的创建数据表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig67_HTML.jpg](img/489070_1_En_7_Fig67_HTML.jpg)

图 7-67 创建 userfeedback 表

左侧面板中显示的数据库和模式如图 7-68 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig68_HTML.jpg](img/489070_1_En_7_Fig68_HTML.jpg)

图 7-68 eatout 模式

现在模式已就绪，我们将开始进行环境准备工作。我们首先配置虚拟机实例，后续将在此实例上执行 Python 程序。

### 配置计算实例

配置步骤与我们在 CloudSQL 中执行的步骤类似，唯一的区别在于它是在 DemoSpanner 项目中配置的。重申一下步骤：

*   导航至 Cloud Console 左侧导航菜单
*   在计算部分下方选择虚拟机实例选项
*   点击创建实例。
*   在后续屏幕上，选择新建虚拟机实例。提供名称，此处我们将其命名为 `feastingspanner`。将启动磁盘更改为 Ubuntu 18.04 LTS Minimal。其余配置保持不变。输入所有信息后，表单如图 7-69 所示。

    ![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig69_HTML.jpg](img/489070_1_En_7_Fig69_HTML.jpg)

    图 7-69 创建虚拟机 `feastingspanner`

*   点击创建以配置虚拟机。虚拟机配置完成后，它将列在虚拟机实例页面中，如图 7-70 所示。

    ![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig70_HTML.jpg](img/489070_1_En_7_Fig70_HTML.jpg)
```

图 7-70

虚拟机实例列表

### 设置 Python 开发环境

现在虚拟机已配置完成，与我们在 `CloudSQL` 中一样，我们来设置开发环境。重申一下步骤：

*   导航至虚拟机实例页面。打开我们 `feastingspanner` 实例旁边的 `SSH` 下拉菜单。选择在浏览器窗口中打开。这将建立与系统的连接并显示命令提示符。

*   使用以下命令安装软件包和库。在出现提示时，输入 `Y`（表示是）并按 `Enter` 键确认。

    ```
    architectbigdata@feastingspanner:~$ sudo apt-get update
    architectbigdata@feastingspanner:~$ sudo apt-get install python3-pip
    architectbigdata@feastingspanner:~$ pip3 install google-cloud-spanner==1.7.1
    architectbigdata@feastingspanner:~$ mkdir spannercode
    ```

开发环境准备就绪后，接下来我们在虚拟机上配置 `Cloud SDK`。

### 安装并配置 Cloud SDK

在命令行中执行以下命令来安装 `Cloud SDK`。正如我们所知，`Cloud SDK` 包含了我们将在命令行中用于操作 `GCP` 产品和服务的工具。

```
architectbigdata@feastingspanner:~$ echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
architectbigdata@feastingspanner:~$ curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
architectbigdata@feastingspanner:~$ sudo apt-get update && sudo apt-get install google-cloud-sdk
architectbigdata@feastingspanner:~$ sudo apt-get install google-cloud-sdk-app-engine-python
architectbigdata@feastingspanner:~$ sudo apt-get install google-cloud-sdk-app-engine-python-extras
```

当系统提示时，输入 `Y`（表示是）并按回车键确认。安装好 `Cloud SDK` 后，我们来运行配置 `gcloud` 的命令。输入命令：

```
architectbigdata@feastingspanner:~$ gcloud init
```

这会提供一些配置选项。它从网络诊断开始。网络诊断检查完成后，会提示选择 `Google` 账户，如下所示。

```
architectbigdata@feastingspanner:~$ gcloud init
欢迎！此命令将引导您完成 gcloud 的配置。
您的当前配置已设置为：[default]
下次您可以使用以下标志跳过诊断：
gcloud init --skip-diagnostics
网络诊断会检测并修复本地网络连接问题。
正在检查网络连接...完成。
可达性检查通过。
网络诊断通过（1/1 检查通过）。
请选择您要用于执行此配置操作的账户：
[1] 426492330137-compute@developer.gserviceaccount.com
[2] 使用新账户登录
请输入您的数字选择： 2
```

我们选择 `使用新账户登录`。当系统提示时，输入 `Y` 并按回车键。它会生成一个链接，供我们获取验证码，这需要在下一步中输入。与 `CloudSQL` 类似，点击链接，从那里获取验证码，并将其粘贴到 `输入验证码` 提示符处。验证完成后，它会确认您的登录信息，如下所示，并提示我们选择要使用的云项目。

```
您正在 Google Compute Engine 虚拟机上运行。
建议您使用服务账户进行身份验证。
如有必要，您可以运行：
$ gcloud config set account `ACCOUNT`
来切换账户。
您的凭据可能对有权访问此虚拟机的其他人可见。
您确定要使用个人账户进行身份验证吗？
是否要继续 (Y/n)？ Y
请在浏览器中访问以下链接：
https://accounts.google.com/o/oauth2/auth?code_challenge=uQ4WLgakxQhwxuAvkCKIdukreruoKhYJiAror8LMpP8&prompt=select_account&code_challenge_method=S256&access_type=offline&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id=32555940559.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fappengine.admin+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcompute+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Faccounts.reauth
输入验证码： 4/qwECVPrVzz7A1ffR9eXHKdFslzSMJDlUxj_qwGGpmEJDRzkOshZKqzg
要参与一项快速匿名调查，请运行：
$ gcloud alpha survey
您已登录为：[architectbigdata@gmail.com]。
请选择要使用的云项目：
[1] demospanner-251710
[2] demotsdb
[3] mysql-ha-project
[4] 创建新项目
请输入数字选择或文本值（必须与列表项完全匹配）： 1
```

我们选择我们的 Spanner 项目 `demospanner-251710`。这会设置我们的项目，并提示配置默认的计算区域和可用区，输入 `N`，我们就完成了 `Cloud SDK` 的配置，如下所示：

```
您的当前项目已设置为：[demospanner-251710]。
您是否要配置默认的计算区域和可用区？ (Y/n)？ n
已在 [/home/architectbigdata/.boto] 创建了默认的 .boto 配置文件。有关配置 Google Cloud Storage 的更多信息，请参阅此文件和
[https://cloud.google.com/storage/docs/gsutil/commands/config]。
您的 Google Cloud SDK 已配置完毕，可以开始使用！
* 需要身份验证的命令将默认使用 architectbigdata@gmail.com
* 命令将默认引用项目 `demospanner-251710`
运行 `gcloud help config` 了解如何更改单个设置
此 gcloud 配置称为 [default]。如果您使用多个账户和/或项目，则可以创建其他配置。
运行 `gcloud topic configurations` 了解更多信息。
接下来可以尝试的一些操作：
* 运行 `gcloud --help` 查看您可以与之交互的云平台服务。并运行 `gcloud help COMMAND` 获取任何 gcloud 命令的帮助。
* 运行 `gcloud topic --help` 了解 SDK 的高级功能，如参数文件和输出格式
```

现在我们已经配置好了 `Cloud SDK`，接下来生成应用程序默认凭据。输入命令：

```
architectbigdata@feastingspanner:~$ gcloud auth application-default login
```

在出现提示的任何地方，输入 `Y`（是）并按回车键。这将生成一个链接供我们获取验证码，像上一步那样访问该 URL，在提示符处输入验证码，这样就完成了。凭据将保存到一个文件中，如下所示。

```
architectbigdata@feastingspanner:~$ gcloud auth application-default login
您正在 Google Compute Engine 虚拟机上运行。
与此虚拟机关联的服务凭据
将自动被应用程序默认凭据使用，
因此无需使用此命令。
如果您仍要继续，您的用户凭据可能对有权访问此虚拟机的其他人可见。
您确定要使用个人账户进行身份验证吗？
是否要继续 (Y/n)？ Y
请在浏览器中访问以下链接：
https://accounts.google.com/o/oauth2/auth?code_challenge=Eo-8KWxS7INxhpRdktwJS2Ic2HMA8KXEXB_8a2pe21c&prompt=select_account&code_challenge_method=S256&access_type=offline&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id=764086051850-6qr4p6gpi6hn506pt8ejuq83di341hur.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Faccounts.reauth
输入验证码： 4/qwGt9I5qyVE7Rx5girQSl1bS_Jj1--hmfjeCRhzJWX9649qAG0fsZjU
凭据已保存到文件：[/home/architectbigdata/.config/gcloud/application_default_credentials.json]
这些凭据将被任何请求应用程序默认凭据的库使用。
要为其他用途生成访问令牌，请运行：
gcloud auth application-default print-access-token
```

配置好 SDK 后，接下来我们开始编写 Python 代码。为此，我们假设您熟悉 Python 编程。

### Python 程序

首先，我们将导入以下库

```python
import json
import random as r
from google.cloud import spanner
```

接下来，我们通过以下代码行与 Spanner 数据库建立连接。

```python
spanner_client = spanner.Client()
instance = spanner_client.instance("democloudspanner")
database = instance.database("eatout")
```

随后，我们列出用户可操作的所有选项。针对每个选项，我们创建一个方法。

```python
print("Select the operations to perform:")
print("1\. Register Restaurant")
print("2\. Load User Feedback")
print("3\. Fetch the top rated restaurant")
print("4\. Top 2 basis on my input")
print("5\. List users with birthdays in next 7 days from the date specified")
print("6\. List users with any of there occasion in given month")
print("7\. Delete Restaurant")
print("0\. Exit")
operation = input()
if(operation=='1' or operation == 1):
print("Selected: Register Restaurant")
register_restaurant()
if(operation == '2' or operation == 2):
print("Selected: Load User Feedback")
user_input()
if(operation == '3' or operation== 3):
print("Selected: Fetch top rated restaurant")
query_1()
if (operation == '4' or operation == 4):
print("Selected: Top 2 on the basis of input")
query_2()
if (operation == '5' or operation == 5):
print("Selected: List users with birthday")
query_3()
if (operation == '6' or operation == 6):
print("Selected: List users with any occassion")
query_4()
if (operation == '7' or operation == 7):
print("Selected: Delete Restaurant")
delete_restaurant()
if( operation == '0' or operation == 0):
print("Thank You")
break
```

完成上述设置后，主函数如下所示。

```python
if __name__ == "__main__":
try:
# instance_id = input("Enter the Instance Id of Spanner:  ")
# database_id = input("Enter the Database Id of Spanner Instacne:  ")
spanner_client = spanner.Client()
instance = spanner_client.instance("democloudspanner")
database = instance.database("eatout")
while True:
print("Select the operations to perform:")
print("1\. Register Restaurant")
print("2\. Load User Feedback")
print("3\. Fetch the top rated restaurant")
print("4\. Top 2 basis on my input")
print("5\. List users with birthdays in next 7 days from the date specified")
print("6\. List users with any of there occasion in given month")
print("7\. Delete Restaurant")
print("0\. Exit")
operation = input()
if(operation=='1' or operation == 1):
print("Selected: Register Restaurant")
register_restaurant()
if(operation == '2' or operation == 2):
print("Selected: Load User Feedback")
user_input()
if(operation == '3' or operation== 3):
print("Selected: Fetch top rated restaurant")
query_1()
if (operation == '4' or operation == 4):
print("Selected: Top 2 on the basis of input")
query_2()
if (operation == '5' or operation == 5):
print("Selected: List users with birthday")
query_3()
if (operation == '6' or operation == 6):
print("Selected: List users with any occassion")
query_4()
if (operation == '7' or operation == 7):
print("Selected: Delete Restaurant")
delete_restaurant()
if( operation == '0' or operation == 0):
print("Thank You")
break
except Exception as e:
print(e)
```

接下来，我们将查看各个方法。先从注册餐厅方法开始。该方法读取一个文件输入，并将数据加载到餐厅表中。

```python
def register_restaurant():
    try:
        f_name = input("Enter File name to upload Restaurant Data      ")
        with open(f_name, 'r') as json_file:
            line = json_file.readline()
            count = 1
            while line:
                input_json1 = json.loads(line)
                uid = generate_uuid()
                r_rname = str(input_json1["name"])
                r_cuisine = str(input_json1["cuisine"])
                r_region = str(input_json1["region"])
                r_location = str(input_json1["location"])
                def insert_restaurant(transaction):
                    row_ct = transaction.execute_update("""INSERT Restaurant (Id,Name,Cuisine,Region,Location) VALUES ("%s", "%s", "%s", "%s", "%s") """ % (
                        uid, r_rname, r_cuisine, r_region, r_location))
                database.run_in_transaction(insert_restaurant)
                print("Record No - " + str(count) + "  Insertion Successful for Restaurant name -- " + r_rname)
                count = count + 1
                line = json_file.readline()
    except Exception as e:
        print(e)
```

我们可以看到其中引用了一个用于生成唯一标识符的函数。该函数如下所示；我们生成一个 5 字符的随机标识符。

```python
def generate_uuid():
    "'Function generating random unique id of 5 digit'"
    random_string = ""
    random_str_seq = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    uuid_format = 5
    for n in range(uuid_format):
        random_string += str(random_str_seq[r.randint(0, len(random_str_seq) - 1)])
    return random_string
```

在创建新用户和输入反馈数据时，我们也将使用相同的函数来生成 `UserId` 和 `FeedbackId`，稍后我们会看到这一点。

接下来，我们查看加载用户反馈数据的方法。正如我们在 `CloudSQL` 中看到的，电话号码是唯一的，用于检查用户是否存在。如果用户存在，则更新数据，否则创建一个新用户。使用创建的 `UserId`，将反馈数据加载到用户反馈表中。

```
def user_input():
    try:
        f_name = input("请输入要上传用户详情和反馈数据的文件名      ")
        with open(f_name, 'r') as json_file:
            line = json_file.readline()
            count = 1
            while line:
                input_user = json.loads(line)
                pno = str(input_user["pno"])
                def read_then_write(transaction):
                    results = transaction.execute_sql("""SELECT Id FROM UserDetails WHERE phonenumber='%s'""" % (pno))
                    ud_id = False
                    for result in results:
                        ud_id = result[0]
                    if ud_id:
                        user_update(input_user,transaction)
                        user_feedback(input_user, ud_id,transaction=transaction)
                    else:
                        ud_id = generate_uuid()
                        fb_id = generate_uuid()
                        user_details(input_user, ud_id,transaction=transaction)
                        user_feedback(input_user, ud_id,fb_id,transaction=transaction)
                database.run_in_transaction(read_then_write)
                print(str(count) + " 条记录已成功插入/更新")
                count = count + 1
                line = json_file.readline()
    except Exception as e:
        print(e)

def user_update(input_json,transaction):
    try:
        pno = str(input_json["pno"])
        us_name = str(input_json["name"])
        us_eid = str(input_json["emailid"])
        us_selfdob = str(input_json["selfdob"])
        us_spdob = str(input_json["spousedob"])
        us_ma = str(input_json["anniversary"])
        row_ct = transaction.execute_update("""UPDATE UserDetails SET Name = '%s' , Emailid='%s', birthday='%s', SpouseBirthday='%s', Anniversary='%s' where phonenumber='%s'""" % (
            us_name, us_eid, us_selfdob, us_spdob, us_ma, pno,))
        print("用户记录更新成功 ")
    except Exception as e:
        print(e)

def user_details(input_json=None, ud_id=None,transaction=None):
    try:
        user_id = ud_id
        ud_rname = str(input_json["name"])
        ud_pn = str(input_json["pno"])
        ud_eid = str(input_json["emailid"])
        ud_selfdob = str(input_json["selfdob"])
        ud_spdob = str(input_json["spousedob"])
        ud_ma = str(input_json["anniversary"])
        row_ct = transaction.execute_update("""INSERT UserDetails (Id,Name,phonenumber,Emailid,birthday,Spousebirthday,Anniversary) VALUES ("%s", "%s", "%s", "%s", "%s","%s","%s")""" % (
            user_id, ud_rname, ud_pn, ud_eid, ud_selfdob, ud_spdob, ud_ma))
        print("用户详情记录插入成功")
    except Exception as e:
        print(e)

def user_feedback(input_json=None, us_id=None,fb_id=None,transaction=None):
    try:
        fb_dov = str(input_json["dateofvisit"])
        fb_resid = str(input_json["restid"])
        fb_fq = int(input_json["foodquality"])
        fb_sq = int(input_json["servicequality"])
        fb_amb = int(input_json["ambience"])
        fb_music = int(input_json["music"])
        fb_vfm = int(input_json["valueformoney"])
        fb_clean = int(input_json["cleanliness"])
        fb_fv = int(input_json["foodvariety"])
        row_ct = transaction.execute_update("""INSERT userfeedback (feedbackid,UserId,VisitDate, id,FoodQuality,ServiceQuality,Ambience,LiveMusic,ValueForMoney,Cleanliness,FoodVariety) VALUES
        ("%s","%s", "%s", "%s", %s, %s,%s,%s,%s,%s,%s)""" % (fb_id,us_id, fb_dov, fb_resid, fb_fq, fb_sq, fb_amb, fb_music, fb_vfm, fb_clean, fb_fv))
        print("反馈记录插入成功")
    except Exception as e:
        print(e)
```

下一个方法用于删除餐厅；与其他选项类似，我们读取一个包含待删除餐厅 ID 的文件。

```
def delete_restaurant():
    try:
        f_name = input("请输入要删除餐厅数据的文件名      ")
        with open(f_name, 'r') as json_file:
            line = json_file.readline()
            while line:
                input_json1 = json.loads(line)
                restid = str(input_json1["id"])
                data = (restid,)
                def delete_restaurant(transaction):
                    row_ct = transaction.execute_update("""DELETE Restaurant WHERE Id = '%s'"""%(data))
                database.run_in_transaction(delete_restaurant)
                print(" 餐厅已成功删除")
                line = json_file.readline()
    except Exception as e:
        print(e)
```

现在我们来查看查询方法。第一个查询用于获取评分最高的餐厅，如下所示。

```
def query_1():
    try:
        def query1(transaction):
            results = transaction.execute_sql("select r1.name from (select id, avg(((foodquality+servicequality+ambience+livemusic+valueformoney+cleanliness+foodvariety)*1.0)/7) avgratingacrossall from userfeedback group by id order by 1 desc limit 1)tbla, Restaurant r1 where tbla.id=r1.id")
            for result in results:
                print(result,"\n")
        database.run_in_transaction(query1)
    except Exception as e:
        print(e)
```

第二个方法如下所示，能够根据食物质量和服务质量来获取餐厅。此输入选择将由用户提供。

```
def query_2():
    try:
        print("请输入用于比较餐厅的参数  :")
        parameter = input()
        if parameter == 'foodquality':
            def query2(transaction):
                results = transaction.execute_sql(
                    "select r1.name from (select id, avg(foodquality) avgratingselected from userfeedback group by id order by 1 desc limit 2)tbla, Restaurant r1 where tbla.id=r1.id")
                for result in results:
                    print(result, "\n")
            database.run_in_transaction(query2)
        if parameter == 'servicequality':
            def query2(transaction):
                results = transaction.execute_sql(
                    "select r1.name from (select Id, avg(servicequality) avgratingselected from userfeedback group by id order by 1 desc limit 2)tbla, Restaurant r1 where tbla.id=r1.Id")
                for result in results:
                    print(result, "\n")
            database.run_in_transaction(query2)
    except Exception as e:
        print(e)
```

第三个和第四个查询是从餐厅角度出发的，其中第三个查询能够找出未来 7 天内过生日的用户。

```
def query_3():
    try:
        print("请输入要检查生日的日期 :")
        date_input = input()
        def query3(transaction):
            results = transaction.execute_sql(
                """select Name, phonenumber, Emailid from UserDetails where EXTRACT(MONTH FROM birthday) =EXTRACT(MONTH FROM DATE '%s') and EXTRACT(DAY FROM birthday) between EXTRACT(DAY FROM DATE '%s') and EXTRACT(DAY FROM DATE '%s')+7""" % (
                    date_input, date_input, date_input))
            for result in results:
                print(result, "\n")
        database.run_in_transaction(query3)
    except Exception as e:
        print(e)
```

而第四个查询则返回在指定日期所在月份有任何纪念日（如生日、结婚纪念日）的用户。

```
def query_4():
    try:
        print("请输入要检查纪念日的日期 :")
        date_input = input()
        def query4(transaction):
            results = transaction.execute_sql(
                """select Name, PhoneNumber, emailId from UserDetails where EXTRACT(MONTH FROM birthday) =EXTRACT(MONTH FROM DATE '%s') or EXTRACT(MONTH FROM SpouseBirthday) =EXTRACT(MONTH FROM DATE '%s') and EXTRACT(MONTH FROM Anniversary) =EXTRACT(MONTH FROM DATE '%s')""" % (
                    date_input, date_input, date_input))
            for result in results:
                print(result, "\n")
        database.run_in_transaction(query4)
    except Exception as e:
        print(e)
```

为简单起见，列名、数据库名称和凭据都是硬编码的。综合以上所有内容，完整代码可在 [`https://github.com/architectbigdata/cloudspanner`](https://github.com/architectbigdata/cloudspanner) 下载。

现在代码已经就绪，让我们执行并验证。

### 运行与验证

在执行之前，我们先连接到数据库并检查所有表。导航到 `eatout` 数据库下的查询工具，并逐一执行以下查询。

```
select count(*) from restaurant;
select count(*) from userdetails;
select count(*) from userfeedback;
```

数据库显示我们的表是空的，如下图所示。图 7-71 显示了 `restaurant` 表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig71_HTML.jpg](img/489070_1_En_7_Fig71_HTML.jpg)

图 7-71

餐厅选择

图 7-72 显示了 `userdetails` 表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig72_HTML.jpg](img/489070_1_En_7_Fig72_HTML.jpg)

图 7-72

用户详情选择

而图 7-73 显示了 `userfeedback` 表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig73_HTML.jpg](img/489070_1_En_7_Fig73_HTML.jpg)

图 7-73

用户反馈选择

现在开始执行我们的程序。登录到已配置的虚拟机。

### 注意

代码保存在虚拟机的 `spannercode` 目录中，文件名为 `spanner.py`。

在 Ubuntu 提示符下输入以下命令：

```
architectbigdata@feastingspanner:~/spannercode$ python3 spanner.py
```

这将显示如下输出：

```
Select the operations to perform:
1. Register Restaurant
2. Load User Feedback
3. Fetch the top rated restaurant
4. Top 2 basis on my input
5. List users with birthdays in next 7 days from the date specified
6. List users with any of there occasion in given month
7. Delete Restaurant
0. Exit
```

我们首先选择选项 1 来创建餐厅数据。

```
Selected: Register Restaurant
Enter File name to upload Restaurant Data
```

系统会提示输入文件名；我们指定文件名为 `restaurants.txt`。

### 注意

所有数据文件都已复制到 `spannercode` 目录中。其内容与我们在 CloudSQL 中使用的相同。

程序执行时，会显示状态消息，成功完成后，会再次显示操作选择，如下所示。

我们来验证一下数据。在查询控制台中，对`restaurant`表运行`select`命令。它会显示我们上面插入的数据。图 7-74 显示了`select`查询的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig74_HTML.jpg](img/489070_1_En_7_Fig74_HTML.jpg)

图 7-74

已插入的餐厅数据

餐厅数据加载完成后，接下来我们加载用户反馈数据。我们选择选项 2。与选项 1 一样，系统会提示输入文件名。我们指定文件名为`userfeedback1.txt`。数据插入时，会显示如下状态。

```
Selected: Load User Feedback
Enter File name to upload User Detail and Feedback Data      userfeedback1.txt
User Detail Record Insertion Successful
Feedback Record Insertion Successful
1 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
2 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
3 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
4 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
5 Record Successfully Inserted/Updated
Select the operations to perform:
1\. Register Restaurant
2\. Load User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit
```

如上所示，操作成功。我们通过对`userdetails`和`userfeedback`表运行`select`来验证这些表。图 7-75 显示了`userdetails`的数据。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig75_HTML.jpg](img/489070_1_En_7_Fig75_HTML.jpg)

图 7-75

已插入的`userdetails`数据

图 7-76 显示了`userfeedback`的数据。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig76_HTML.jpg](img/489070_1_En_7_Fig76_HTML.jpg)

图 7-76

已插入的`userfeedback`数据

让我们再次选择选项 2，并使用不同的文件名`userfeedback2.txt`。

```
已选择：加载用户反馈
请输入上传用户详细信息和反馈数据的文件名      userfeedback2.txt
用户记录更新成功
反馈记录插入成功
1 条记录成功插入/更新
用户详细信息记录插入成功
反馈记录插入成功
2 条记录成功插入/更新
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出
```

这里我们有一个新用户和一个现有用户提供反馈。如上所示，我们可以看到更新记录已成功执行。让我们在两个表上运行查询。图 7-77 显示了`userdetails`的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig77_HTML.jpg](img/489070_1_En_7_Fig77_HTML.jpg)

图 7-77

`userdetails`数据

图 7-78 显示了`userfeedback`的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig78_HTML.jpg](img/489070_1_En_7_Fig78_HTML.jpg)

图 7-78

`userfeedback`数据

我们可以看到`Kishore Kumar`是现有用户，他的数据已更新，而新用户`Mickey Sharma`的数据已创建。两个用户的反馈也已保存。

数据就位后，我们来查询数据。我们选择选项 3 来显示评分最高的餐厅，输出如下。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：获取评分最高的餐厅
['Barbeque Nation']
```

接下来我们选择选项 4。这会提示输入参数。我们输入`Food Quality`。输出如下：

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：根据输入获取前 2 名
请输入用于比较餐厅的参数：
foodquality
['Barbeque Nation']
['Haldiram']
```

接下来我们选择查询，显示从日期`2019-08-12`起未来 7 天内过生日的用户，输出如下：

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：列出过生日的用户
请输入需要检查生日的日期：
2019-08-12
['Mickey Sharma', '9999993421', 'mickey@gmail.com']
```

接下来，让我们列出在八月份有任何特殊日期的用户。输出如下：

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：列出有纪念日的用户
请输入需要检查纪念日的日期：
2019-08-01
['Radhey Shyam', '8774563421', 'ak@gmail.com']
['Mickey Sharma', '9999993421', 'mickey@gmail.com']
```

最后，让我们取消注册 Bikaner 的餐厅条目。我们选择选项 7 并指定文件 `delete.txt`。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：删除餐厅
请输入要删除餐厅数据的文件名      delete.txt
餐厅删除成功
餐厅删除成功
```

输出显示数据已被删除。让我们通过在餐厅表上运行查询来验证。图 7-79 显示了查询的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig79_HTML.jpg](img/489070_1_En_7_Fig79_HTML.jpg)

图 7-79

餐厅数据

我们可以看到 Bikaner 的条目已不存在。最后，我们通过输入 0 退出程序。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

谢谢
architectbigdata@feastingspanner:~/spannercode$
```

在愉快地使用 Spanner 之后，现在是时候收尾了。

## 收尾工作

我们需要确保进行清理以节省宝贵的资源。这是一个非常简单的步骤，只需点击实例名称进入相应的实例详情页面，然后点击删除实例即可。

图 7-80 显示了虚拟机实例页面。选择虚拟机实例旁边的 `删除` 选项。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig80_HTML.jpg](img/489070_1_En_7_Fig80_HTML.jpg)

图 7-80

虚拟机实例选择删除

这会提示确认，如图 7-81 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig81_HTML.jpg](img/489070_1_En_7_Fig81_HTML.jpg)

图 7-81

虚拟机实例删除确认

点击 `删除`。图 7-82 显示了 Spanner 实例详情页面。点击 `删除实例` 按钮。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig82_HTML.jpg](img/489070_1_En_7_Fig82_HTML.jpg)

图 7-82

Spanner 实例详情页面，选择删除实例

这会提示我们通过输入实例名称来确认删除，如图 7-83 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig83_HTML.jpg](img/489070_1_En_7_Fig83_HTML.jpg)

图 7-83

Spanner 删除确认

输入实例名称并点击 `删除`。几秒钟内实例将被删除，所有相关资源将被释放并清除。

### 注意

不删除这些实例将导致您的账户因云资源使用而产生按小时计费的费用。

## 总结

在本章中，我们使用控制台和 Python 程序操作了 Spanner 实例。至此，我们完成了 Spanner 实例的使用。最后，让我们在下一章中了解使用 Cloud SQL 和 Spanner 的最佳实践。