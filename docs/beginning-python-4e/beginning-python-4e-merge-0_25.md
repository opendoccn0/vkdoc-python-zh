# 25. 活动一：使用 Pandas、Matplotlib 和 Seaborn 进行数据分析

在本章中，我们将开始一系列的应用示例——涉及吸引 Python 社区日益关注的话题和应用的活动的活动。我们不会开发像项目章节中那样完整、更广泛的程序。相反，我们将以增量方式使用 Python 进行实际分析和探索，这通常是您在专业或学术环境中处理问题的方法。在这个第一个活动中，我们将明显改变方向。Python 及其所有库不仅限于作为开发工具（如 Java、C++、PHP 等）；它也是一个出色的交互式分析和计算工具，就像专门的 R 和 Matlab 语言一样。这就是我们将开始的地方——一些适当的数据分析。

## Jupyter Notebook

对于开发包含许多或较长的源代码文件的项目，我们使用了 Spyder，尽管我们也可以使用任何其他 IDE。从本章开始，我们将采取不同的方法，重点关注各种类型数据的分析、处理和可视化。活动分为几个阶段，只需要少量代码片段。在每一步中，我们都会操作数据并检查获得的结果。每个这些片段都可以多次重新执行，从而影响后续步骤中片段的结果。这些结果可能是纯文本输出，但通常它们将以图表、图表或表格的形式出现。我们希望能够在实时、交互式地监控一切。完成之后，我们希望能够轻松地将我们的工作转换为报告和文档。

对于这种交互式活动，标准的 IDE 可能不是合适的工具。相反，我们可以使用 Jupyter Notebook，这是一个交互式、基于 Web 的环境，允许您创建和共享包含源代码、描述性文本、方程和可视化的文档。它是数据科学家、研究人员和程序员进行数据分析、原型算法和以清晰和交互式方式分享结果的热门选择。

笔记本的内容组织成单元格，可以包含源代码（通常在 Python 中，但也可以在其他支持的语言中），使用 Markdown 格式化的文本，或使用 LaTeX 的方程。您可以单独运行单个代码单元格或整个笔记本，这允许您逐步查看结果并在实时中进行更改。

图表和表格可以直接在您的笔记本中显示，这使得审查结果变得容易。您还可以将笔记本导出为各种格式，如 HTML、PDF 或交互式演示文稿，这使得与他人共享变得容易。

注意

尽管 Python 是最常用的，但 Jupyter 还支持其他语言，如 R、Julia 等。

要正确理解这些概念，没有比直接操作它们更好的方法了。按照附录 C 中的程序安装 Jupyter 环境。

安装完成后，您可以从终端启动 Jupyter Notebook。

```
$ jupyter notebook
```

在您的默认浏览器中，将打开一个网页（`http://localhost:8888/tree`），显示 Jupyter 文件管理器，如图 25-1 所示。

注意

如果您的浏览器未配置为系统上 HTML 文件的默认应用程序，您可能会得到一个文本编辑器或类似的东西弹出。打开的 HTML 文件应该有一个带有 URL 的链接，您可以在浏览器中复制并使用它来访问您的 Jupyter 实例。

![](img/118156_4_En_25_Fig1_HTML.jpg)

Google Chrome Jupyter 主页的截图。它选择了文件选项卡，并突出显示了来自具有重命名和删除选项的目录中的 titanic underscore 数据集文件。它还有一个顶部的工具栏，包含文件、视图、设置和帮助选项。

图 25-1

Jupyter Notebook 文件管理器

为这项活动创建一个专门的目录。在右上角的菜单中，选择“新建”➤“新建文件夹”，并将新目录命名为“chapt25”，如图 25-2 所示。导航到新目录，然后通过选择“新建”➤“笔记本”创建一个新的笔记本。

![](img/118156_4_En_25_Fig2_HTML.jpg)

新选项菜单的裁剪截图。它有笔记本、终端、控制台、新文件和新文件夹选项，其中新文件夹选项被突出显示。

图 25-2

从 Jupyter 的“新建”菜单创建文件的命令

在您的浏览器中打开一个新页面，您首先会被要求选择要使用的内核类型。保留默认选项“Python 3 (ipykernel)”选中，如图 25-3 所示，然后点击“选择”按钮。

![](img/118156_4_En_25_Fig3_HTML.jpg)

Jupyter 网页的裁剪截图，有选择内核对话框。下拉菜单中有“选择内核”为 untitled dot i p y n b，Python 3 被选中。还有一个始终启动首选内核复选框和没有内核和选择按钮。

图 25-3

在创建笔记本时选择内核

下一步是为笔记本命名。点击“未命名”，将出现一个对话框，您可以在其中输入新名称，然后是`.ipynb`，这是 Jupyter Notebook 文件的扩展名（见图 25-4）。例如，命名为“Chapter 25.ipynb”，然后点击“重命名”按钮。

![](img/118156_4_En_25_Fig4_HTML.jpg)

Jupyter 网页的裁剪截图，有重命名文件对话框，顶部突出显示了 untitled。对话框中有文件路径和新名称输入框以及取消和重命名按钮。

图 25-4

为 Jupyter Notebook 分配名称

现在您有一个空白的笔记本可以开始工作，其中有一个准备接收您的代码或文本的单元格。例如，让我们先给文档添加一个标题，并附上简短描述。就像在程序代码中添加注释一样重要，在这种类型的应用程序中添加信息性文本也很重要。您可以使用 Markdown 和 HTML 格式添加文本，图像，链接到其他笔记本，甚至多媒体文件。

让我们通过将列表 25-1 中的文本复制到笔记本的第一个单元格来实际操作一下。（请注意空行——它们很重要！）

```

# Activity 1 - Data Analysis with pandas and matplotlib
*Author - Nelli Fabio*
1st-Dec-2023

In this notebook, we will demonstrate a series of examples using libraries such as pandas and matplotlib.

For further information, I suggest consulting the documentation on the official sites:
- Pandas (https://pandas.pydata.org/)
- Matplitlib (https://matplotlib.org/)
$\rm\LaTeX$ powered!
$e^{i\pi} + 1 = 0$
Listing 25-1
An Introduction Markup Text for Jupyter Notebook
```

在输入完简介文本后，我们需要执行单元格内容。首先通过选择下拉菜单中的 Markdown 设置单元格内容类型。然后按三角形（“播放”）按钮执行单元格内容，如图 25-5 所示。

![](img/118156_4_En_25_Fig5_HTML.jpg)

第 25 章 dot i p y n b 标签的截图，突出显示了播放按钮和 Markdown 下拉选项。背景面板中有几行代码和描述。

图 25-5

声明单元格的内容类型及其执行

一旦单元格执行完毕，您应该看到 Jupyter 如何解释标记文本，源代码被格式化后的结果显示在图 25-6 中。如果您想回到编辑模式并做出进一步更改或添加，只需双击单元格即可再次显示标记文本。

![](img/118156_4_En_25_Fig6_HTML.jpg)

活动 1 使用 pandas 和 matplotlib 进行数据分析的窗口截图，有一个 3D Python 标志。标志上方有作者名称和日期，下面有描述和 URL。

图 25-6

标记文本生成的描述部分的示例

注意，在新描述下方，为您添加了一个新的单元格，以便继续输入文本或代码。要添加新的单元格，只需按键盘上的 B 键或点击工具栏上的带有+符号的按钮。

现在我们已经为笔记本添加了描述，让我们继续安装我们将在此活动中使用的库。

## Pandas 库

Pandas 是一个强大且灵活的开源库，用于数据处理和分析。它提供了专门的数据结构和工具，旨在简化常见的数据分析任务。

想象一下，你有一个大型表格格式的数据集，就像电子表格一样。Pandas 为你提供了两种主要的数据结构来管理这类信息：序列和数据框。序列是一维带标签的数组，而数据框是二维类似于表格的结构，按列和行组织，带有标签以便于访问数据。

Pandas 最强大的功能之一是其高效地加载、操作和分析数据的能力。你可以从广泛的来源读取数据，例如 CSV 文件、Excel、SQL 数据库，甚至是网页。将数据加载到数据框后，Pandas 提供了许多功能来执行过滤、聚合、排序、合并以及其他许多操作。

Pandas 还简化了缺失数据的管理，并提供了一系列高级数据可视化工具，包括与 Matplotlib 和 Seaborn 等库的集成，用于创建图表（本章也有介绍）。

要在你的系统上安装它，可以从终端运行以下命令：

```
$ pip install pandas
```

你可以在 Jupyter Notebook 内直接访问终端。选择文件➤新建➤终端，然后在浏览器中打开一个包含终端的页面，如图 25-7 所示。

![](img/118156_4_En_25_Fig7_HTML.jpg)

Windows Powershell 终端窗口的截图，下方有目录路径，顶部有工具栏。工具栏有文件、视图、设置和帮助选项。

图 25-7

浏览器中的终端会话

## Matplotlib 和 Seaborn 库

如果 Pandas 负责数据，Matplotlib 就负责其可视化。这个库提供了创建图表、图形和其他数据可视化的广泛功能。它是探索数据并有效地传达结果洞察的必备工具。Matplotlib 提供了广泛的图表类型，如散点图、直方图、饼图等。它也非常灵活，让你可以详细控制图表的每个方面。你可以自定义颜色、样式、轴标签以及许多其他参数。

要从终端安装 Matplotlib，输入以下命令：

```
$ pip install matplotlib
```

Seaborn 是一个扩展 Matplotlib 的数据可视化库，旨在简化图表的生产并提高结果的外观。用户可以用几行代码生成图表，比 Matplotlib 提供的样式和颜色更吸引人。Seaborn 还增强了与 Pandas 数据框的支持。

你可以用通常的方式安装它。

```
$ pip install seaborn
```

## 我们的数据来源：Kaggle

基于 Web 的数据源在 Pandas 生态系统中扮演着至关重要的角色，提供了快速便捷地访问广泛信息的途径。这些来源包括网页数据、API 服务、在线数据存储等等。一方面，Web 数据源让 Pandas 用户能够访问实时数据，保持分析和可视化更新。这对于快速变化的行业，如金融、新闻或社交媒体情感分析特别有用。网络是关于广泛主题数据的无穷无尽的来源，Pandas 可以用来从各种网页或 API 中提取、转换和分析数据，打开信息世界的大门。

提示

你还可以使用 Requests 和 BeautifulSoup 等库进行网络爬取，如第 29 章所述。

对于这次数据分析活动，我们将使用 Kaggle ([`https://www.kaggle.com/`](https://www.kaggle.com/)) 作为数据源。Kaggle 是一个在线平台，汇集了大量数据科学家、研究人员和机器学习爱好者的社区。Kaggle 的一个关键特性是其丰富的数据集集合，使其成为数据分析和机器学习项目的可靠且多样化的数据源。

Kaggle 提供了不同主题的广泛数据集，从数据科学到生物学，从经济学到图像分析等等。用户不仅可以访问这些数据集，还可以分享他们的数据集并参与机器学习竞赛来解决现实世界的问题。

Kaggle 还简化了下载数据集的过程，提供了一个直观的用户界面，允许你直接以常见的格式，如 CSV 下载数据。甚至还有一个定制的 Python 模块，你可以用通常的方式安装。

```
$ pip install kaggle
```

此模块允许 Kaggle 用户通过命令行界面 (CLI) 与平台交互，而无需通过 Kaggle 网站。

要下载本例所需的示例数据集，首先在该网站上注册。然后点击图标并转到设置，如图 25-8 所示。

![](img/118156_4_En_25_Fig8_HTML.jpg)

一个带有设置选项的配置文件菜单截图，突出显示了一个边界框。它还有你的配置文件、注销和你的通知选项。

图 25-8

Kaggle 中你的配置文件设置

这将带你去一个包含所有个人信息的页面。查找 API 部分，并点击创建新令牌按钮（见图 25-9）。将开始下载 `kaggle.json` 文件。此文件包含你将用于使用 CLI 下载数据集的验证密钥。

![](img/118156_4_En_25_Fig9_HTML.jpg)

一个 API 窗口的截图，下面有描述，旁边有一个勾选标记以确保 kaggle dot j son 在正确的位置。它突出显示了底部的创建新令牌按钮，并带有边界框。

图 25-9

在系统中下载 kaggle.json 文件

重要

请妥善保管 `kaggle.json` 文件，因为它包含敏感信息。切勿与他人分享此文件或将它上传到公共存储库！

为了使文件可由 Kaggle 应用程序读取，你必须将其放置在特定的位置。

在 Windows 上：

```
C:\Users\\.kaggle\kaggle.json
```

在 Linux 上：

```
~/.kaggle/kaggle.json
```

在 macOS 上：

```
/Users//.kaggle/kaggle.json
```

完成这些后，你就有了一切开始实际活动的所需条件。

## 加载泰坦尼克号数据集

我们现在有一个用于与 Kaggle 交互的命令行工具。我们可以在终端中直接使用它来下载所需的文件，然后使用标准的`zip`命令解压缩它等。然而，我们也可以通过在前面加上感叹号来直接在 Jupyter 中执行 shell 命令！

如果笔记本已经关闭，请重新打开它，并在第一个单元中输入以下命令以从 Kaggle 下载一个名为泰坦尼克号的数据集：

```
!kaggle competitions download -c titanic
```

现在按单元格执行键。一个名为`titanic.zip`的文件将开始下载到您的当前工作区。下载完成后，我们可以使用标准的`unzip`命令解压缩它（再次使用感叹号，表示 shell 命令）。在下一个单元中，插入并执行以下代码：

```
!unzip titanic.zip
```

如果您想（或者由于某种原因，您的系统没有`unzip`命令），您也可以使用 Python 的`zipfile`库解压缩文件，如下所示（将`PATH`变量设置为笔记本所在目录的路径）：

```
from zipfile import ZipFile
PATH = 'C://users/yourusername/'
with ZipFile(PATH+'titanic.zip', 'r') as zip_ref:
zip_ref.extractall('titanic')
```

如果您现在去检查文件系统，应该会找到一个名为`titanic`的新目录，其中包含一个 CSV 文件，包含数据集。

注意

您也可以手动下载和解压缩文件，只要将其放在正确的位置即可。

我们只需要使用`pandas.read_csv`函数将其导入`DataFrame`。在另一个单元中，插入以下代码：

```
import pandas as pd
titanic_df = pd.read_csv('titanic/train.csv')
titanic_df.head()
```

运行此代码后，您应该会看到 DataFrame 的前五行，这是由于`head`方法，如图 25-10 所示。如您所见，Jupyter Notebook 对显示某些对象具有专门的支持，例如 DataFrame。这些以及表格数据通常以有吸引力的表格形式呈现。

![](img/118156_4_En_25_Fig10_HTML.jpg)

图[25-10]

使用 Jupyter Notebook 在 DataFrame 中可视化数据

此类数据集通常包含数百行。仅查看前五行就可以让您了解数据的内容和性质。泰坦尼克号数据集包含有关在使泰坦尼克号闻名的那次灾难性航行中旅行的人的信息。如您所见，对于每个人，我们都有描述性数据，例如性别、年龄、姓名、船舱号和等级，以及该人是否在悲剧事件中幸存。

另一种获取 DataFrame 结构信息的方法是查看列名和类型列表，如下所示：

```
titanic_df.info()
```

在新的单元中执行此操作应给出图 25-11 所示的输出。

![](img/118156_4_En_25_Fig11_HTML.jpg)

图[25-11]

使用 Jupyter Notebook 在 DataFrame 中列出列

## 数据分析：探索泰坦尼克号数据集

我们现在知道数据集由 891 行（条目）组成，并且数值已经从 CSV 文件中的纯文本转换为整数或浮点数，因此我们不需要自己进行任何转换——这通常是数据分析的第一步之一。一旦对数据集中各个字段的性质有了很好的了解，另一个重要的步骤就是删除无用数据。例如，许多数据集都有缺失值，这些缺失值不仅不携带任何信息，而且在我们的分析过程中可能会产生错误和不一致性。让我们看看泰坦尼克号数据集中有多少缺失值以及它们在哪里。

```
titanic_df.isnull().sum()
```

使用此命令可以获得一个列表，显示每个列的空值数量，如图 25-12 所示。

![](img/118156_4_En_25_Fig12_HTML.jpg)

图[25-12]

按单个列列出空字段

让我们看看我们得到的结果。从图 25-12 中的值来看，问题列是年龄和船舱。总共有 891 行，但其中 687 行没有任何船舱数据，这使得船舱列对我们的分析来说相当无用，我们可以将其从数据集中删除。至于年龄，177 个空值相当多。如果年龄对我们的分析至关重要，我们就必须考虑删除不包含此值的 177 行。其他列中的其他数据将会丢失，但这可能是一个可接受的权衡。在我们的情况下，没有特别的原因要优先考虑年龄信息，因此考虑年龄列无用，并将其删除。

```
columns_useless = ['Age', 'Cabin']
titanic_df = titanic_df.drop(columns=columns_useless)
titanic_df.head()
```

运行此单元格后，DataFrame 不再包含这两个列，如图 25-13 所示。

![](img/118156_4_En_25_Fig13_HTML.jpg)

图[25-13]

删除包含空值的列后的泰坦尼克号 DataFrame

DataFrame 准备就绪后，我们继续分析。我们首先可视化一些数据。例如，假设我们想调查生存率作为票等级的函数。为此，我们可以使用 Matplotlib 和 Seaborn 库：

```
import matplotlib.pyplot as plt
import seaborn as sns
plt.figure(figsize=(10, 6))
sns.countplot(x='Pclass', hue='Survived', data=titanic_df, palette='Set1')
plt.title('Survival Based on Ticket Class')
plt.xlabel('Ticket class')
plt.ylabel('Number of Passengers')
plt.legend(title='Survived', loc='upper right', labels=['No', 'Yes'])
plt.show()
```

如果您运行此代码，您将得到一个类似于图 25-14 的条形图。

![](img/118156_4_En_25_Fig14_HTML.jpg)

图[25-14]

不同票等级的幸存者和非幸存者数量的分组条形图

正如我们所见，当我们从三等舱移动到一等舱时，生存率急剧上升。这个结论很明显，即使没有实际数字在手也是如此。事实上，这可能比仅仅查看原始计数更加直观。这样，图表可以成为从数据集中获取有用信息的一个非常有用的工具。

现在让我们创建一个类似的图表，但基于性别，而不是旅行舱位。我们可以简单地复制之前的代码到另一个单元格中，修改感兴趣的列。

```
import matplotlib.pyplot as plt
import seaborn as sns
plt.figure(figsize=(10, 6))
sns.countplot(x='Sex', hue='Survived', data=titanic_df, palette='Set1')
plt.title('Survival Based on Sex')
plt.xlabel('Sex')
plt.ylabel('Number of Passengers')
plt.legend(title='Survived', loc='upper right', labels=['No', 'Yes'])
plt.show()
```

运行此代码将给出如图 25-15 所示的图形。

![](img/118156_4_En_25_Fig15_HTML.jpg)

一个分组条形图，标题为基于性别的生存情况，显示乘客数量与性别的关系。它绘制了生存与否，没有的男性乘客数量最多，而是的女性乘客数量最多。

图 25-15

根据性别比较生存者或非生存者的比率

从图中可以看出，女性的生存率远高于男性。这可能是由于疏散时遵循了**伯肯黑德演习**（“妇女和儿童优先”）吗？^(⁵¹) 这似乎非正式地证实了该假设的一半。我们也应该考虑另一半，检查生存率如何依赖于年龄！

在我们分析的前期，我们消除了年龄列。现在我们对此有所怀疑，因为我们发现了关于生存率的发现。我们该怎么办？嗯，我们运行过的代码片段仍然作为单元格可用。我们可以更改它们在笔记本中的位置或随时重新执行它们（即更改执行顺序）。要恢复年龄列，我们回到将数据集加载到 DataFrame 中的单元格。没有必要将代码复制到笔记本底部的空单元格中。我们只需选择单元格并再次运行它。

```
import pandas as pd
titanic_df = pd.read_csv('titanic/train.csv')
titanic_df.head()
```

此时，DataFrame 已恢复到原始状态。（如果我们有任何受此更改影响的单元格，我们通常会在此时重新执行它们。）我们现在添加一个新的单元格，其中包含删除 Cabin 列和 Age 列中无值的行的代码。这最后一点是通过 dropna 函数完成的。要获取新 DataFrame 的行数，我们使用`len`。

```
columns_useless = ['Cabin']
titanic_df = titanic_df.drop(columns=columns_useless)
titanic_df.dropna(subset=['Age'], inplace=True)
len(titanic_df)
```

如果操作成功，你应该得到 714 作为结果。现在让我们使用带有核密度估计的直方图来调查乘客年龄的分布。

```
sns.set(style="whitegrid")
plt.figure(figsize=(10, 6))
sns.histplot(titanic_df['Age'], bins=30, kde=True, color='skyblue')
plt.title('Passenger Age Distribution')
plt.xlabel('Age')
plt.ylabel('Frequency')
plt.show()
```

运行代码将给出如图 25-16 所示的图表。

![](img/118156_4_En_25_Fig16_HTML.jpg)

一个直方图和线图，标题为乘客年龄分布，显示频率与年龄的关系。它绘制了 20 至 40 岁年龄组的乘客频率最高，也绘制了峰值相同的线。值是估计的。

图 25-16

乘客年龄分布

此图有助于直观地了解乘客的年龄，平均年龄似乎在 30 岁左右，^(⁵²) 船上有很多孩子，特别是在 0 至 4 岁的年龄段。为了继续我们的分析，让我们用每个年龄组的生存信息来增强此图。将以下代码输入到新的单元格中并运行：

```
plt.figure(figsize=(12, 8))
sns.histplot(data=titanic_df, x='Age', hue='Survived', multiple='stack', bins=30, palette='Set1')
plt.title('Age Distribution According to Survival')
plt.xlabel('Age')
plt.ylabel('Number')
plt.show()
```

运行它将给出如图 25-17 所示的条形图。

![](img/118156_4_En_25_Fig17_HTML.jpg)

一个堆叠条形图，标题为根据生存的年龄分布，显示数量与年龄的关系。它绘制了生存 0 和 1。0 在所有年龄组中与 1 相比数量最多。

图 25-17

乘客个体年龄分布上的生存者百分比

直方图的总体形状相同，但现在每个条形都被分割成生存者（蓝色）和非生存者（红色）。正如我们所见，每个年龄的生存概率几乎为 50%，看起来似乎没有任何年龄组被明显青睐.^(⁵³) 这似乎表明伯肯黑德演习可能没有我们最初想象的那么严格。

## 进一步探索

在本章中，你进行了一个关于描述泰坦尼克号沉没的实时数据集的简单数据分析示例。网络上还有许多其他数据集等待你去研究和分析。如果你想了解更多关于这类内容，可以查看*Python Data Analytics with Pandas, NumPy and Matplotlib*，第 3 版（Apress 2023），它详细介绍了这些和其他主题，为你提供了进入数据分析这个美妙领域的各种方法。

### 接下来是什么？

在下一章中，我们将基于本章中使用过的概念，进入机器学习的世界。通过在 Jupyter Notebook 中进行的另一个活动，你将了解一些机器学习技术及其基本概念，所有这些都是在处理实时数据集的过程中完成的。

脚注 1   2   3

