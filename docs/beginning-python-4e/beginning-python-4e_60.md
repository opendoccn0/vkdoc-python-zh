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

# 26. 活动二：使用 scikit-learn 进行机器学习

在本章中，你将在 Jupyter 笔记本中执行一个机器学习活动。Python 是机器学习的完美语言；甚至可以说，它是这类事情必不可少的工具。这要归功于像 scikit-learn 这样的库，它为这类活动提供了各种有用的功能。通过两个经典问题的简单示例——分类和回归——你将了解机器学习是如何工作的以及如何使用它。



## 什么是机器学习？

首先，有必要了解什么是机器学习以及它由什么组成。机器学习是人工智能（AI）的一个分支，它涉及开发算法和模型，使计算机能够从过去的数据中学习，自动提高其性能，而无需明确编程来执行特定任务。机器学习的主要目标是开发能够从以往经验中学习以改进未来特定任务性能的系统。

机器学习过程通常包括以下步骤：

1.  **数据收集：** 第一步是收集与您要解决的问题相关的数据。这些数据必须包括模型需要学习的情境或行为的代表性示例。

2.  **数据预处理：** 收集到的数据被处理并准备用于机器学习模型。这可能包括删除缺失数据、归一化特征和处理任何异常值。

3.  **模型选择：** 选择最适合特定问题的机器学习模型。模型可以从简单的线性回归算法到复杂的神经网络模型。

4.  **模型训练：** 使用训练数据“训练”模型，在此过程中，模型试图学习数据中的关系和模式。

5.  **模型评估：** 训练后，使用模型从未见过的数据（测试数据）来评估其对新数据的泛化能力。

6.  **优化和调整：** 如果需要，调整模型的参数以提高其性能。

机器学习可以分为几个类别，包括监督学习（模型在标记数据上训练）、无监督学习（模型试图在不标记数据的情况下识别模式）和强化学习（模型通过环境的反馈进行学习）。该领域有广泛的应用，从图像分类到天气预报到在线产品推荐。它由一系列技术和方法组成，允许您对复杂数据进行各种分析和任务。一些主要用途包括分类问题，其中对象被放置到已分类的类别或组中；回归问题，其中试图根据一组训练预测预测连续变量；以及聚类，其中根据各种特征将相似对象分组，而无需在训练数据上预先标记。

## scikit-learn 库

scikit-learn 是一个开源的机器学习 Python 库，已成为构建预测模型的开发人员和数据科学家的重要工具之一。基于简单性、效率和一致性的原则，scikit-learn 提供了广泛的机器学习算法、数据预处理工具和性能评估指标，所有这些都被封装在一个用户友好的界面中。

其成功的关键在于两个主要因素。首先，它易于使用。界面被设计成直观、简单和简洁，具有一致的语法，使得使用不同的算法变得容易。大多数模型和技术遵循类似的编程模式，采用“拟合-转换-预测”方法。这样，模型的建设和使用对于所有方法几乎都是相同的。这使得学习这个库和维持开发的代码变得更加容易。

其次，由于 scikit-learn 已经成为许多机器学习操作者的参考工具，他们在过去的时间里为改进这个库所做的贡献是巨大的，通过算法、模型和功能丰富了它。该库持续更新，使其尽可能与专门的机器学习文献保持最新。

要在您的系统中安装此库，请在终端中运行以下命令：

```
$ pip install scikit-learn
```

## 分类问题

机器学习被用于解决的主要问题之一是分类。

在分类问题中，目标是分配一个输入实例到一个预定义的类别、类别或标签。换句话说，分类模型学习根据训练数据将输入映射到其输出类别。预期的结果通常是表示输入实例所属类别的类标签。

分类数据集通常由两个主要组件组成：

*   特征

*   目标

特征是用于进行预测的输入变量或属性。数据集中的每个实例都由一个特征向量描述。例如，在医疗环境中，特征可以是肿瘤大小、细胞形状等变量的测量。数据集的每一行代表一个具有特定特征值的实例。列代表不同的特征。

目标是模型试图预测或分类的变量。在二元分类问题中，目标可以取两个值之一（例如，0 或 1，恶性或良性）。在多类分类问题中，可以有多个类别。目标通常在数据集中表示为单列。

一个完全反映此描述、免费提供且易于使用的数据集是威斯康星乳腺癌（诊断）数据集。这个数据集在机器学习领域被广泛使用，尤其是在分类问题中。这个数据集最初是为了诊断乳腺癌而创建的，来自对乳腺组织抽吸物（FNA）的数字图像的分析。从这些图像中提取了多达 30 个特征，收集在数据集的 30 列中。输出值（目标）是诊断结果：恶性或良性。

使用机器学习进行分类分析的主要目标是构建一个模型，该模型可以根据从数字图像中提取的特征预测肿瘤是恶性还是良性。

我们首先使用以下代码从库中加载数据：

```
from sklearn.datasets import load_breast_cancer
cancer = load_breast_cancer()
X = cancer.data  #特征
y = cancer.target
cancer.DESCR
```

如果我们运行此代码片段，作为 scikit-learn 库一部分的数据将被加载，如图 26-1 所示。

![](img/118156_4_En_26_Fig1_HTML.jpg)

一个 Jupyter Notebook 单元，其中包含从 scikit-learn 数据集导入加载乳腺癌数据集的 Python 代码。该代码加载数据集并打印其描述，包括实例数量为 569 和属性为 30 的详细信息，以及乳腺癌数据集的属性信息。

图 26-1

威斯康星乳腺癌数据集的描述



## 数据分类前的数据分析

要获取数据集的概览，使用可视化是一个好方法。这种数据分析的可视化方法使我们能够快速提取信息，并以非常具体的方式呈现。我们可以使用前一章讨论的想法，结合 Pandas 和 Matplotlib 等库。让我们先看一个图表，它表示数据集中正负目标之间的关系。

```
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
df = pd.DataFrame(data=cancer.data, columns=cancer.feature_names)
df['target'] = cancer.target
plt.figure(figsize=(6, 4))
sns.countplot(x='target', data=df, palette='viridis', hue='target')
plt.title('数据集中类别的分布')
plt.xlabel('诊断（0 = 良性，1 = 恶性）')
plt.ylabel('计数')
plt.show()
```

运行代码，你得到一个如图 26-2 所示的图形。

![](img/118156_4_En_26_Fig2_HTML.jpg)

条形图绘制了数据集中类别的分布。y 轴表示计数。x 轴表示诊断，0 = 良性，1 = 恶性。恶性病例（350 以上）比良性病例（约 200）多。图表包括目标类别的图例。

图 26-2

数据集中良性病例和恶性病例之间的比率

一个更复杂但信息更丰富的可视化是特征之间的相关矩阵。相关矩阵是数据分析中的一个有用工具，用于理解数据集中不同变量之间的关系。相关度衡量两个变量之间线性关系的强度和方向。这个矩阵是一个视觉表示，其中每个单元格表示特定变量对之间的相关度。让我们在笔记本的一个单元中编写以下代码：

```
plt.figure(figsize=(14, 10))
sns.heatmap(df.corr(), annot=True, cmap='coolwarm', fmt='.2f')
plt.title('特征之间的相关矩阵')
plt.show()
```

运行代码你获得一个相关矩阵，如图 26-3 所示。

![](img/118156_4_En_26_Fig3_HTML.jpg)

数据集特征的相关矩阵。值范围从-1 到 1，红色表示强正相关，蓝色表示强负相关。对角线值为 1，表示完美的自相关。目标变量与几个特征高度相关。

图 26-3

数据集中存在的特征的相关矩阵

相关计算通常基于皮尔逊相关系数，其值介于-1 和 1 之间。1 表示完美的正相关（变量同时增加），-1 表示完美的负相关（变量方向相反），0 表示没有线性相关。图 26-3 中的图形显示小于 0 的值以蓝色渐变表示，大于 0 的值以红色渐变表示。在对角线上，你可以看到所有值都是红色，值为 1，即完美的正相关；这是特征与其自身的相关性，这总是完美的。

相关矩阵非常有用。它有助于识别变量之间的线性关系，指导机器学习模型中的特征选择，提供关于多重共线性（独立变量之间的强相关性）的存在信息，并指导探索性数据分析。通过热图可视化这个矩阵提供了数据集中变量之间关系的清晰视觉表示。

在分析此类数据集时，另一个可能有用的可视化是配对图，如下所示：

```
sns.pairplot(df, hue='target', vars=['mean radius', 'mean texture', 'mean perimeter', 'mean area', 'mean smoothness'])
plt.suptitle('相关特征的对数图')
plt.show()
```

执行代码会产生一系列图表，如图 26-4 所示。

![](img/118156_4_En_26_Fig4_HTML.jpg)

数据集中相关特征的对数图，包括散点图和直方图。每个散点图比较两个特征，直方图表示单个特征的分部。数据点根据目标着色，0 = 蓝色，1 = 橙色，以区分特征之间的关系。

图 26-4

按目标划分的不同特征的对数图

这一系列图表显示了某些选定特征之间的关系，区分了恶性和良性类别。从这些图表中可以立即清楚地看到，不同的特征在哪个值域将恶性病例与良性病例分开。



## 分类模型的训练

现在我们从数据分析转向机器学习。训练模型的方法基于将数据集分为两部分：一个训练集，用于学习模型，另一个测试集，用于评估新训练的模型。在训练集的情况下，模型将评估各种特征对相应目标值的影响。在这种情况下，我们有两个类别（0 和 1）。在测试集中，只包含将用于训练模型的特征。例如，在下面的代码中，通过`train_test_split`函数，将数据集的 20%分配给测试集，而 80%将作为训练集。

```
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

一旦使用训练集训练了模型，模型将被要求预测测试集中不同元素的目标值（类别）。将获得一系列预测值，对应于训练集中的每个条目是否属于类别 0，即良性，或属于类别 1，即恶性。然后，将这些预测值与测试集中目标变量的真实值进行比较。从这个比较中，我们获得模型的准确率，这对应于正确预测的百分比。这个值是对模型将如何预测未来目标是否代表良性或恶性肿瘤的估计。让我们编写以下代码来执行这一系列操作：

```
model = RandomForestClassifier()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
accuracy = accuracy_score(y_test, predictions)
print(f'Model accuracy: {accuracy}')
```

运行代码后，你会得到训练模型的准确率值。

```
Model Accuracy: 0.9649122807017544
```

这意味着模型正确预测了大约 96%的测试案例，并且它可能对未来类似案例具有类似的准确率。

我们还可以在图中突出显示从训练模型中获得的另一种类型的信息，即每个特征对正确目标预测的重要性程度。我们可以很容易地理解这种信息对于从头开始重新制定新模型非常有用，我们只在这些真正有助于正确预测的特征上训练模型。

```
import matplotlib.pyplot as plt
feature_importances = model.feature_importances_
plt.bar(range(len(feature_importances)), feature_importances)
plt.xlabel('Feature Index')
plt.ylabel('Importance')
plt.title('Importance of Features in Breast Cancer Classification')
plt.show()
```

运行代码后，你会得到图 26-5 所示的结果。

![](img/118156_4_En_26_Fig5_HTML.jpg)

乳腺癌分类特征重要性的条形图显示了重要性相对于特征索引 0 到 30 的关系。特征索引 6 的重要性最高，约为 0.13，其次是索引 21、23、24 和 25，具有显著值。其他特征的重要性较低。

图 26-5

不同特征的重要性

## 回归问题

回归是一个更复杂的问题。这类机器学习问题侧重于预测连续值，而不是分类问题中进行的离散类别标签。在回归问题中，目标是构建一个模型，可以理解输入变量之间的关系，并预测数值结果。

这些问题可以采取多种形式，每种都需要特定的方法。解决这些挑战需要深入了解具体问题和数据特征。模型选择、特征管理和适当的数据管理都是构建有效回归模型过程的关键部分。所有这些方法以及何时以及如何实施它们的知识超出了本书的范围，但我们仍然可以提供一个例子，至少让你了解它是什么。

为此，我们可以使用另一个更适合回归问题的数据集。一个有趣的数据集是加利福尼亚房价数据集。这个数据集来自 1990 年美国人口普查，包含加利福尼亚各个地区房屋的信息，考虑了各种地区的平均收入、建筑年龄、房间数量、位置和其他旨在预测房屋可能价值的特征。

这个数据集通常用于回归练习，其目标是根据数据中的其他特征预测中值房价。它是探索回归技术和评估机器学习模型预测能力的经典数据集。

让我们像以前一样将数据加载到我们的笔记本中，并将其以 80%到 20%的比例分为训练集和测试集。

```
import panda as pd
import numpy as np
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
housing = fetch_california_housing()
data = pd.DataFrame(data=np.c_[housing['data'], housing['target']], columns=housing['feature_names'] + ['target'])
X = data.drop('target', axis=1)
y = data['target']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

到这一点，我们就可以开始创建线性回归模型，在训练集上训练它，并在训练后对其进行评估。

```
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score
model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
mse = mean_squared_error(y_test, predictions)
r2 = r2_score(y_test, predictions)
print(f'Mean Square Error(MSE): {mse}')
print(f'Coefficient of Determination (R2): {r2}')
```

执行代码会得到以下结果：

```
Mean Square Error (MSE): 0.555891598695244
Coefficient of Determination (R2): 0.5757877060324511
```

使用了两个指标来评估模型，提供了有关回归模型预测准确性和质量的信息：均方误差（MSE）和确定系数（R²）。

均方误差（MSE）是模型预测与测试数据集中实际值之间平方误差的平均值。从数学上讲，它是预测值与实际值之间差异的平方和除以观察总数。较低的 MSE 表示模型精度更高。MSE 为零表示完美的预测，其中预测与实际值完全匹配。



决定系数，通常称为 R²，衡量模型解释响应数据变异性的比例。本质上，它表明模型拟合数据的好坏。R² 的范围从 0 到 1。R² 为 1 表示模型与数据的完美拟合，而 R² 为 0 表示模型根本无法解释响应数据的变异性。R² 越高，表示模型越好。然而，需要注意的是，高 R² 并不一定保证模型是合适的，因为它可能存在过拟合的问题。

从结果中我们可以看出，我们选择的模型并不完全适用于获得可靠的预测。为了提高结果，我们可能需要用另一个模型替换它，或者将此模型应用于更大的数据集。

另一种评估线性回归的方法是将预测值和实际值之间的关系以图形的形式可视化。因为我们使用的是线性回归，所以所有点理想情况下都应该位于 45° 直线上（预测值 = 实际值）。点越接近这条线，预测就越好。让我们编写代码来显示模型在这样一张图上做出的预测。

```
import matplotlib.pyplot as plt
plt.figure(figsize=(8, 8))
plt.scatter(y_test, predictions)
plt.plot([0, 6], [0, 6], linestyle='--', color='red', linewidth=2)
plt.xlabel('True Values')
plt.ylabel('Predictions')
plt.title('True Values vs. Predictions in California Housing Regression')
plt.xlim(0, 6)
plt.ylim(0, 6)
plt.show()
```

运行代码将给出类似于图 26-6 所示的图形。

![](img/118156_4_En_26_Fig6_HTML.jpg)

这是加利福尼亚住房回归模型中真实值与预测值的散点图。y 轴代表预测值，x 轴代表真实值。点围绕虚线聚集，这表明完美的预测 y = x，但存在一定的分散，表示预测误差。

图 26-6

线性回归模型做出的预测分布

虚线代表理想情况，即预测值与实际值完全一致。位于线上的点表示预测值高于实际值，而位于线下的点表示预测值低于实际值。围绕理想线的紧密聚集表示预测与现实的良好匹配。本质上，这种类型的图形有助于快速评估回归模型的准确性。靠近 45 度线的点表示良好的预测，而与真实值的分散可能表明模型存在误差。

在图 26-6 中，我们可以看到，模型以线性方式近似正确预测（尽管存在一定的误差，许多点与红线之间的距离表示），对于 0 到 3 的值。对于更高的值，预测值低于正确值。换句话说，模型似乎能够以合理的准确性预测房价在 10 万到 30 万美元之间；超过这个范围，模型显著低估了正确值。

## 进一步探索

这项活动带你进入了一个全新的探索世界。仅用一章的篇幅是不可能涵盖机器学习的，但本章的目的在于对该领域进行快速介绍。如果你想深入了解这些主题，你应该查阅 *Python Data Analytics*，第 3 版（Apress 2023），它对机器学习和相关主题进行了更详细的介绍。

### 接下来是什么？

在下一章中，我们将完全改变主题。我们将进行一个使用 Flask 框架开发 Web 应用的活动。这个主题在 Python 社区中也非常流行，你真的应该至少了解它的工作原理和它提供的功能。

# 27. 活动三：使用 Flask 构建一个 Web 应用

你已经在第 15 章中简要地接触过 Flask。简单来说，它是一个用于在 Python 中开发 Web 应用的框架。到目前为止分配的空间并不能完全体现它的价值。然而，Flask 允许你快速、轻松地开发 Web 应用，这使得它非常受 Python 程序员的欢迎。在这个活动中，我们将更深入地了解这个框架，并查看一系列示例，帮助你熟悉它。然后，你可以根据自己的需要决定是否深入研究，通过查阅文档或阅读关于该主题的许多书籍。

## Flask：Web 应用的轻量级微框架

Flask 是一个用于在 Python 中开发 Web 应用的轻量级框架，旨在简单且可扩展。其模块化结构和简约设计使其成为寻求在构建 Web 应用时具有灵活性和控制力的开发者的热门选择。当我们说 Flask 是一个小型、轻量级的框架时，这意味着它旨在为 Web 应用开发提供基本功能，而不增加太多复杂性或强加严格的架构。由于它非常简单，Flask 对初学者来说非常易于上手。学习曲线比一些更复杂的框架要平缓，它允许开发者快速开始构建 Web 应用，而无需一开始就处理大量高级内容。

要安装 Flask，你只需打开终端并输入以下命令：

```
$ pip install flask
```

安装完成后，打开 Jupyter Notebook（见第 2 章），从文件管理器创建一个 `chapt27` 文件夹，并在其中创建一个新的笔记本。一旦进入新创建的笔记本，让我们测试 Flask 安装是否正确。在一个新的单元中，输入以下内容并执行。

注意

在这里，我们使用感叹号来表示 shell 命令。如果你想，你可以在终端中执行命令，而不使用感叹号。

```
!flask --version
```

结果，你应该得到类似于以下文本的内容，显示相关组件的当前安装版本。

```
Python 3.11.6
Flask 3.0.0
Werkzeug 3.0.1
```

Werkzeug ([`https://werkzeug.palletsprojects.com`](https://werkzeug.palletsprojects.com)) 是 Flask 用于通过 Web 服务器网关接口 (WSGI) 与 Web 服务器通信的低级实用程序库。

因此，你已经验证了 Flask 的正确安装；现在你准备好开始使用了。你可以创建一个新的 Python 文件，导入 Flask，并开始定义你的 Web 应用。然而，为了进一步扩展你对开发项目和应用程序选项的了解，以及进行更多互动活动，让我们看看另一个工具！




## JupyterLab

JupyterLab 通过提供基于组件的界面扩展了笔记本概念，允许您灵活地组织和管理工作流程的数据分析和开发。它结合了我们在以文件为中心的 IDE（如 Spyder）中看到的所有功能，以及笔记本的逐步、可视化方法。与 Jupyter Notebook 一样，JupyterLab 也运行在浏览器中，并允许您创建笔记本`.ipynb`文件，但在同一环境中，它还为您提供了 Python 脚本`.py`文件的开发工具，如 Spyder 中的编辑器和文件管理器。JupyterLab 是`jupyter`包的一部分，因此如果您已经使用过 Jupyter Notebook，您已经安装了 JupyterLab。否则，您始终可以按照以下步骤安装它。

```
$ pip install jupyterlab
```

要运行它，只需在终端中执行以下命令：

```
$ jupyter lab
```

您的浏览器应该会打开 URL `http://localhost:8888`，加载如图 27-1 所示的应用程序。

![](img/118156_4_En_27_Fig1_HTML.jpg)

Jupyter Lab 界面的截图。在左侧，文件浏览器显示在 Python 目录中名为 first dot p y 的文件，修改于 7 分钟前，大小为 160 B。在右侧，启动器提供了打开笔记本、控制台、终端、文本文件、Markdown 文件或 Python 文件的选项。

Figure 27-1

JupyterLab

应用程序中有几个面板和工具栏，您将在本章的后续内容中熟悉它们。默认显示的第一个面板是启动器，它显示一系列与各种工具对应的图标。我们有终端来启动命令，Python File 来启动用于编辑`.py`文件的文本编辑器，Python 3（在笔记本下）来创建一个新的笔记本（`.ipynb`）文件，以及 Python 3（在控制台下）来启动一个 IPython 会话。

让我们首先创建一个文件夹，例如，您可以将其命名为`chapt27`。在上面的工具栏中，点击带有+号的文件夹图标，然后在文件管理器中命名新创建的文件夹，如图 27-2 所示。

![](img/118156_4_En_27_Fig2_HTML.jpg)

JupyterLab 文件浏览器截图。在顶部突出显示了新建文件夹按钮。目录 Documents Python E d 4 包含文件夹 chapter 25、chapter 26、chapter 27 和一个未命名的文件夹。已选择 chapter 27 文件夹，它于 19 分钟前被修改。

Figure 27-2

创建活动目录

现在我们已准备好开始构建我们的 Flask 应用程序。

## Flask 入门

Flask 被认为是一个轻量级框架。让我们看看生成一个带有简单、静态消息的网页有多容易。我们需要首先了解的概念是*路由*。这个术语指的是如何将 URL 映射到处理程序，或*视图函数*，当客户端（通常是浏览器）请求该 URL 时执行。本质上，URL 的路由（或 URL 规则）定义了 Web 应用程序应该如何响应对该 URL（或与 URL 规则匹配的任何 URL）的 HTTP 请求。

在许多 Python Web 应用程序中，包括 Flask，路由通常使用接受路径（或更通用的模式）作为参数的装饰器来定义。正如本书前面所看到的，装饰器是一个修改另一个函数行为的函数。让我们看看它是如何工作的。

从启动器面板中，点击 Python File 图标以创建一个 Python 脚本（`.py`文件）。将列表 27-1 中的代码输入到编辑器中，并将其保存为`chapt27`目录中的`first.py`，如图 27-3 所示。

```
from flask import Flask
app = Flask(__name__)
@app.route('/')
def home():
return 'Welcome to Flask!'
if __name__ == '__main__':
app.run(debug=True)
Listing 27-1
一个简单的路由（first.py）
```

从代码中可以看出，首先创建了一个`Flask`类的实例。`__name__`参数代表当前模块的名称，`Flask`使用它来确定应用程序的根。然后，将路径`/`路由到处理程序，或视图函数`hello`。当应用程序收到对路径`/`的 HTTP 请求时，会调用`home`函数，它返回消息`<h1>Welcome to Flask!</h1>`。

最后，如果 Python 文件直接执行（即，不是作为另一个脚本中的模块导入），则使用`app.run(debug=True)`启动 Flask 应用程序。`debug=True`参数启用了调试模式，这在开发期间非常有用。

![](img/118156_4_En_27_Fig3_HTML.jpg)

带有左侧文件浏览器和右侧编辑器的 JupyterLab 界面。浏览器有 Python 目录中的 first dot p y 文件。编辑器显示 first dot p y 的内容，这是一个简单的 Flask 应用程序，它定义了一个返回“Welcome to Flask!”的 home 路由。

Figure 27-3

使用 JupyterLab 开发 Python 程序

简而言之，此代码创建了一个非常简单的 Flask Web 应用程序，它将单个路径（`/*`）路由到返回欢迎消息的视图函数。转到启动器面板，并点击终端图标。将出现一个新的面板，其中包含一个终端。从那里启动程序：

```
$ python first.py
```

输出将显示一条消息，表明一个新的 Flask Web 服务器已激活，正在端口 5000 上监听，如图 27-4 所示。

![](img/118156_4_En_27_Fig4_HTML.jpg)

带有 first dot p y 文件选中的 JupyterLab 界面。在右侧，一个终端使用 Flask 运行 first dot p y。服务器以调试模式在 127.0.0.1 ratio 5000 上运行，日志指示对根和 favicon 路径的请求。

Figure 27-4

在端口 5000 上监听的 Flask 服务器

为了查看路由的结果，我们需要从浏览器中调用它。我们将使用装饰器设置的路径；只需将`/`添加到服务器名称（`http://localhost:5000`）中，即可看到应用程序的实际运行情况。结果如图 27-5 所示。

![](img/118156_4_En_27_Fig5_HTML.jpg)

打开到 localhost colon 5000 的 Web 浏览器的截图。页面以大号、粗体文本显示 Welcome to Flask!，表明 Flask Web 服务器正在运行并正确地提供 home 路由。

Figure 27-5

home 处理程序的结果

如图所示，文本正确显示。这就是 Flask 的工作方式：URL 被路由到生成和返回页面的函数。简单、快速、直观！




## 向前迈出几步

现在，让我们通过两个额外的页面扩展简单的起始示例。首先，我们扩展了`first.py`的代码，如列表 27-2 所示。

```
from flask import Flask, render_template, request, redirect, url_for, session, flash
app = Flask(__name__, template_folder='htmls')
app.config['SECRET_KEY'] = 'secret_key'
@app.route('/')
def home():
return 'Welcome to Flask!' \
'Go to my first page'
@app.route('/page')
def page():
return render_template('page.xhtml', title='Flask Page',
content='This is the content of the page.')
@app.route('/form', methods=['GET', 'POST'])
def form():
if request.method == 'POST':
name = request.form['name']
session['user'] = name
flash(f'Ciao, {name}! You have filled out' \
' the form successfully.', 'success')
return redirect(url_for('form'))
return render_template('form.xhtml')
if __name__ == '__main__':
app.run(debug=True)
列表 27-2
first.py 的扩展版本
```

首先，我们导入了一些新事物：

*   `render_template`函数使用 Jinja 模板系统（包含在 Flask 中）来填充源文件（例如 HTML）中的占位符，这些占位符由动态提供的值填充。

*   我们使用`request`来获取有关传入 HTTP 请求的信息。

*   `redirect`函数用于创建 HTTP 重定向响应。

*   `url_for`用于从路径构造完整的 URL。

*   `session`用于会话处理，在请求之间存储信息。

*   `flash`用于在当前会话中存储临时消息，用于下一个请求。

导入之后，我们再次构建我们的 app 对象，这次添加了一个关键字参数，告诉它在哪里可以找到模板文件。然后我们添加一个密钥，它作为会话处理的一部分使用。

注意

在实际应用中，你会用一些安全、随机的字符串替换`secret_key`。

我们通过添加链接扩展了主页，并为其他两个路由`/page`和`/form`添加了视图函数。第一个只是渲染一个用于普通网页的 HTML 模板，拼接`title`和`content`参数。（我们稍后会回到实际的模板文件。）第二个稍微复杂一些，本质上根据如何访问它扮演两个不同的角色。通常，当直接在浏览器中访问（使用 HTTP GET 方法）时，它将渲染模板文件`form.xhtml`，其中包含用户需要填写的 HTML 表单。但是，如果作为表单的操作访问（通过 HTTP POST 方法），它将存储提交的名称到当前会话中，存储一条消息给用户，然后重定向回正常的表单页面，此时消息现在作为模板渲染的一部分显示。（这种模式称为 Post/Redirect/Get，或简称 PRG。）

通过选择菜单中的文件➤保存 Python 文件来保存所做的更改。参见列表 27-3。

```

{{ title }}

{{ title }}
{{ content }}
请填写表格

列表 27-3
Flask 应用中的网页（page.xhtml）
```

现在，让我们为两个新路由创建 HTML 模板文件。如列表 27-3 所示，它主要由普通 HTML 组成，但它也包含用双大括号包围的字段（如`{{field}}`）。这些将在渲染时用我们提供的值替换。

从启动器中，点击文本文件图标。在新文本编辑器面板中，输入列表 27-3 中的代码。然后右键单击面板顶部的文件名以打开上下文菜单。选择重命名文本。然后输入名称`page.xhtml`并单击重命名按钮，如图 27-6 所示。将 HTML 文件移动到`htmls`目录。

![](img/118156_4_En_27_Fig6_HTML.jpg)

编辑 HTML 文件的截图。文件最初命名为 untitled dot t x t，通过重命名文件对话框重命名为 page dot h t m l。右键单击上下文菜单中已选择重命名文本。

图 27-6

编写和保存 HTML 文件

用列表 27-4 中的 HTML 代码做同样的事情，将其保存为`form.xhtml`（同样在`htmls`目录中）。

```

Flask 表单

填写表格
{% with messages = get_flashed_messages() %}
{% if messages %}

{% for message in messages %}
{{ message }}
{% endfor %}

{% endif %}
{% endwith %}

姓名：

发送

列表 27-4
Flask 应用中的表单页面（form.xhtml）
```

我们的表单页面的代码稍微复杂一些。它也有看起来像`{% like this %}`的字段，这些字段用于模板渲染中的简单编程。在这里，我们正在获取在当前请求之前保存到会话中的任何消息（使用`flash`），如果有，我们将遍历它们并在无序列表中显示它们。

一旦完成，你的文件管理器应该看起来像图 27-7 所示。

提示

由于文件路径直接对应于函数调用，因此保持 Web 服务器文件结构井井有条非常重要。Web 服务器可能管理许多文件，很容易出错，导致 404 错误等问题。

![](img/118156_4_En_27_Fig7_HTML.jpg)

Jupyter Lab 文件管理器的截图。在 27 章文件夹中，有一个名为 htmls 的子文件夹和一个修改了 7 分钟的 first dot p y 文件。在 htmls 文件夹中，有 form dot h t m l 和 page dot h t m l，修改了 23 分钟。htmls 文件夹正在重命名。

图 27-7

JupyterLab 文件管理器中的文件

在 JupyterLab 中，有不同方式查看文件内容，并非所有都在启动器中直接可用。例如，如果你在文件管理器中右键单击一个 HTML 文件，你会发现两种不同的查看模式：HTML 查看器和编辑器。如果你选择编辑器，HTML 文件将以语法高亮显示——这种颜色使区分不同的语法元素更容易——就像编辑 Python 代码时一样（见图 27-8)。

![](img/118156_4_En_27_Fig8_HTML.jpg)

JupyterLab 的截图，文件浏览器显示 chapter 27 目录中的 first dot p y 和 page dot h t m l。page dot h t m l 的上下文菜单有选项以 HTML 查看器打开。page dot h t m l 文件在编辑器中打开，显示基本的 HTML 内容。

图 27-8

HTML 编辑器以不同颜色显示文本

如果你选择 HTML 查看器，你将获得 HTML 页面的预览，就像在普通浏览器中一样。请注意，这将文件视为纯静态 HTML，模板字段被视为纯文本。不会创建或显示动态内容（见图 27-9)。

![](img/118156_4_En_27_Fig9_HTML.jpg)

JupyterLab 文件管理器的截图，htmls 文件夹中有 page、login 和 form。form 的上下文菜单提供以 HTML 查看器打开的选项。文件在浏览器中以标题“填写表格”显示，有一个名为“姓名”的表单字段和一个“发送”按钮。

图 27-9

HTML 查看器有助于你理解渲染页面的结构

然而，拥有 HTML 查看器让你可以直接在 HTML 代码中进行开发并查看结果，而无需使用其他专门的 HTML 编辑应用程序，也无需打开另一个浏览器标签。事实上，你可以将带有 HTML 查看器的 JupyterLab 标签拖到（例如）标签区域底部，并同时看到编辑器和查看器。每次你保存 HTML 时，查看器中的渲染页面将自动更新。



同样，当我们对网络服务器可访问的文件进行更改时，Flask 会立即注意到这一点并更新自身，无需我们重新启动它。

让我们直接在浏览器中查看我们刚才所做的结果。我们首先加载主页（`http://localhost:5000`）。结果如图 27-10 所示。

![](img/118156_4_En_27_Fig10_HTML.jpg)

打开到本地主机 5000 端口的网页浏览器截图。页面以大号文字显示“欢迎来到 Flask！”以及下面的链接“前往我的第一个页面”。该链接被格式化为超链接。

图 27-10

带有指向第一个页面链接的新主页

现在点击链接访问第一个页面。如图 27-11 所示，您可以看到加载的页面，其中动态插入了视图函数的返回值。主要内容在模板渲染期间被拼接。

![](img/118156_4_En_27_Fig11_HTML.jpg)

打开到本地主机 5000 斜杠页面的网页浏览器截图。页面以大号文字显示“Flask 页面”，然后是“这是页面的内容”。下面有一个提示，提示“请填写表单”，其中表单是一个超链接。

图 27-11

我们的 Flask Web 应用的第一个页面

在动态文本下方，有一些静态文本，其中包含指向第二个 HTML 页面（即表单）的链接。点击链接将加载此页面，如图 27-12 所示。

![](img/118156_4_En_27_Fig12_HTML.jpg)

打开到本地主机 5000 斜杠表单的网页浏览器截图。页面以大号文字显示“填写表单”。下面，有一个标记为“姓名”的表单字段，其中已输入姓名“Fabio”，旁边有一个发送按钮。

图 27-12

待填写的表单页面

输入您的姓名并点击发送按钮。您将看到表单页面动态更新为您的姓名，如图 27-13 所示。

![](img/118156_4_En_27_Fig13_HTML.jpg)

打开到本地主机 5000 斜杠表单的网页浏览器截图。页面以大号文字显示“填写表单”。下面，有一条消息“Ciao, Fabio！您已成功填写表单。”，下面有一个标记为“姓名”的表单字段和一个发送按钮。

图 27-13

更新了您姓名的表单页面

## 添加数据库

Flask 高度模块化，核心有限，可以通过扩展来添加额外功能。例如，如果我们想向我们的 Web 应用添加登录功能，包括用户凭据和密码，并使用数据库来存储我们的数据，我们只需安装实现这两个功能的包即可。从 JupyterLab 终端运行以下两个命令：

```
$ pip install flask_sqlalchemy
$ pip install flask_login
```

现在我们可以扩展之前的 Web 应用，添加一个登录页面来访问网站内容，并将访问凭据存储在数据库中。为了简化代码，我们将删除管理表单的部分，而是添加一个登录页面。在列表 27-5 中，您将找到`page.xhtml`的代码，其中表单的链接已被登录页面的链接替换。

```

{{ title }}

{{ title }}
{{ content }}
您需要登录
才能访问网站

列表 27-5
请求登录的第一个页面（page.xhtml）
```

接下来的一步是创建一个 HTML 页面，类似于之前的表单，用于登录，请求用户名（电子邮件地址）和密码。列表 27-6 包含所需的 HTML。将其输入到 JupyterLab 编辑器中，并将其保存为`login.xhtml`，位于`htmls`目录中。

```

登录

登录
{% with messages = get_flashed_messages() %}
{% if messages %}

{% for message in messages %}
{{ message }}
{% endfor %}

{% endif %}
{% endwith %}

电子邮件：

密码：

登录

列表 27-6
访问网站的登录页面（login.xhtml）
```

现在我们已经创建了网页，让我们继续实现我们的 Python 部分，基于上一节中的`first.py`构建。打开一个新的`.py`文件，并将列表 27-7 中的代码复制到其中，将其保存为`server.py`。

```
from flask import Flask, render_template, request, redirect, url_for, session, flash
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user
app = Flask(__name__, template_folder='htmls')
app.config['SECRET_KEY'] = 'secret_key'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db'
db = SQLAlchemy(app)
login_manager = LoginManager(app)
login_manager.login_view = 'login'
class User(UserMixin, db.Model):
id = db.Column(db.Integer, primary_key=True)
name = db.Column(db.String(80), nullable=False)
email = db.Column(db.String(120), unique=True, nullable=False)
password = db.Column(db.String(80), nullable=False)
@login_manager.user_loader
def load_user(user_id):
return User.query.get(int(user_id))
with app.app_context():
db.create_all()
if not User.query.filter_by(email='test@example.com').first():
user_test = User(name='TestUser',
email='test@example.com', password='password')
db.session.add(user_test)
db.session.commit()
@app.route('/')
def home():
return 'Welcome to Flask!' \
'Go to my first page'
@app.route('/page')
def page():
return render_template('page.xhtml', title='Flask Page',
content='This is the content of the page.')
@app.route('/user/')
@login_required
def user_profile(name):
return f'Profile of {name}' \
f'Login successful. Welcome {name}' \
'This is your profile page' \
'Logout'
@app.route('/login', methods=['GET', 'POST'])
def login():
if request.method == 'POST':
email = request.form['email']
password = request.form['password']
user = User.query.filter_by(email=email).first()
if user and user.password == password:
login_user(user)
return redirect(url_for('user_profile', name=user.name))
else:
flash('Invalid credentials. Try again.', 'error')
return render_template('login.xhtml')
@app.route('/logout')
@login_required
def logout():
logout_user()
return redirect(url_for('page'))
if __name__ == '__main__':
app.run(debug=True)
```

列表 27-7
使用新数据库登录功能的 Web 应用




大部分的代码内容基本上与`first.py`网络应用相同。让我们详细地过一遍新增的部分。为了简化，我们选择使用 SQLite，一个非常轻量级且健壮的数据库管理系统（DBMS），它将每个数据库存储在一个单独的文件中，这使得它非常适合本地使用，无需专门的数据库服务器。一旦大型网络应用项目完成并投入生产，可以很容易地用更强大的 DBMS 替换它，这得益于我们在第 13 章中已经遇到的 SQLAlchemy。我们首先定义数据库 URL（在这种情况下，基本上是一个文件名），并设置 SQLAlchemy 作为我们的对象关系映射器（ORM）。

```
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db'
db = SQLAlchemy(app)
```

然后我们开始使用我们添加的另一个扩展，为我们的应用定义一个登录管理器，它将处理登录、注销和跟踪已登录用户的会话。

```
login_manager = LoginManager(app)
login_manager.login_view = 'login'
```

一旦创建了 SQLite 数据库，就需要为登录凭证创建一个表。当启动网络应用时，我们定义一个模型，将其与 SQL 表进行适当的映射，并为可以访问该站点的每个用户定义了相应的属性，包括姓名、电子邮件地址和密码。

```
class User(UserMixin, db.Model):
id = db.Column(db.Integer, primary_key=True)
name = db.Column(db.String(80), nullable=False)
email = db.Column(db.String(120), unique=True, nullable=False)
password = db.Column(db.String(80), nullable=False)
```

这个底层表将在不久的将来通过`db.create_all`创建（如果它还不存在）。我们还必须将登录管理器连接到我们的模型，以便它可以比较给定人员的凭证与登录表单中输入的凭证。

```
@login_manager.user_loader
def load_user(user_id):
return User.query.get(int(user_id))
```

现在，我们只需要进行一些初始化，这些初始化是通过应用提供的上下文管理器执行的。我们将在数据库中创建必要的表（使用`db.create_all`），然后手动插入一个测试用户，如果它还没有在那里的话。在实际的生产应用中，这当然不是你该怎么做的方法，但这对我们的小型原型来说效果很好。

```
with app.app_context():
db.create_all()
if not User.query.filter_by(email='test@example.com').first():
user_test = User(name='TestUser',
email='test@example.com', password='password')
db.session.add(user_test)
db.session.commit()
```

注意

在任何实际应用中，你不应该像这样未加密地存储密码。相反，你会在存储密码之前使用密码的加密散列，然后在用户登录时使用相同的散列并检查两个值是否相同。为此，你可以使用`werkzeug.security`中的`generate_password_hash`和`check_password_hash`，它是与`flask`一起自动安装的。有关更多详细信息，请参阅 Werkzeug 文档（[`https://werkzeug.palletsprojects.com`](https://werkzeug.palletsprojects.com)）。

现在让我们添加几个路由。第一个是为已登录用户的个人资料页面，它通过一个动态 URL 规则引用，该规则根据用户名变化并捕获用户名。另一个有一个视图函数，它检查登录凭证并渲染模板`login.xhtml`。

```
@app.route('/user/')
@login_required
def user_profile(name):
return f'Profile of {name}' \
f'Login successful. Welcome {name}' \
'This is your profile page' \
'Logout'
@app.route('/login', methods=['GET', 'POST'])
def login():
if request.method == 'POST':
email = request.form['email']
password = request.form['password']
user = User.query.filter_by(email=email).first()
if user and user.password == password:
login_user(user)
return redirect(url_for('user_profile', name=user.name))
else:
flash('Invalid credentials. Try again.', 'error')
return render_template('login.xhtml')
```

我们还添加了`/logout`的处理程序，它（惊喜，惊喜）注销用户。

现在，我们已经准备好了所有东西，让我们在 JupyterLab 中打开一个终端并运行以下命令：

```
$ python server.py
```

新的网络应用将开始监听 5000 端口。打开一个新的浏览器标签页，打开 URL `http://localhost:5000` 来查看主页。页面应该看起来像之前的例子（见图 27-10）。现在点击链接，它会带你到`page.xhtml`。这个页面现在将显示一个登录链接，如图 27-14 所示。

![](img/118156_4_En_27_Fig14_HTML.jpg)

打开到本地主机：5000/页面的浏览器截图。页面显示 flask 页面的大号文本，后面跟着两行文本。第 1 行是这个页面的内容。第 2 行说明需要登录才能访问网站。

图 27-14

请求登录以访问数据库的页面

点击登录链接，你的浏览器将打开新的页面`login.xhtml`。将出现一个表单，包含两个输入字段，一个用于电子邮件，一个用于密码。输入我们在初始化过程中添加到数据库中的凭证，如图 27-15 所示，然后点击登录按钮。

![](img/118156_4_En_27_Fig15_HTML.jpg)

打开到本地主机：5000/登录的浏览器截图。页面显示一个登录表单，其中包含填写为 test@example.com 的电子邮件字段和被屏蔽的密码字段。字段旁边有一个登录按钮。

图 27-15

输入凭证以访问网站

电子邮件：`test@example.com`

密码：password

此时，定制的用户个人资料页面将加载，如图 27-16 所示，底部有一个注销链接。点击该链接离开网站。

![](img/118156_4_En_27_Fig16_HTML.jpg)

打开到本地主机：5000/用户/testuser 的浏览器截图。页面显示大号文本“Test User 的个人资料”。下面写着“登录成功。欢迎 Test User。这是你的个人资料页面”。底部有一个注销链接。

图 27-16

带有注销的用户个人资料页面

这将返回主页。再次点击登录按钮。现在尝试输入错误的凭证并点击登录按钮。输入错误的凭证会产生消息“Invalid credentials. Try again”，如图 27-17 所示。

![](img/118156_4_En_27_Fig17_HTML.jpg)

打开到本地主机：5000/登录的浏览器截图。页面显示一个登录表单，其中包含电子邮件和密码字段。表单上方显示消息“Invalid credentials. Try again”。字段旁边有一个登录按钮。

图 27-17

输入错误凭证后的登录页面

## 进一步探索

本章并不旨在全面处理 Flask 框架，而是给出其潜力的一个概念，并邀请你通过文档（[`https://flask.palletsprojects.com/en/3.0.x/`](https://flask.palletsprojects.com/en/3.0.x/)）深入了解该主题。还有许多关于该主题的专业书籍，尽管我建议你关注所涵盖的版本，因为新版本发布速度非常快，你不想学习已过时的或完全过时的方法，或者错过创新功能！

### 接下来是什么？

在下一章中，我们将探讨`asyncio`的异步编程，它最近在 Python 开发者中获得了相当多的关注，完全取代了旧的工作马`asyncore`和`asynchat`。



# 28. 活动四：使用 asyncio 进行异步编程

在本章中，我们将使用 `asyncio` 库来进行一些异步编程。这个库取得了巨大的成功，尽管它是新的，但已经迅速成为 Python 编程的必备工具——如此之快，以至于它取代了其他库，如 `asyncore`，并在标准库中占据了应有的位置。

## asyncio 库

`asyncio` 的主要目标是让开发者能够高效地编写并发和并行代码，特别是对于输入/输出密集型（I/O-bound）的应用程序，例如通过网络进行通信的应用程序。它在 Python 3.4 版本中添加到标准库中，经过几轮发布后，它成为了此类编程的主要工具，这得益于任务、协程、锁、队列和信号量的特性。它的操作基于标准化的事件循环，该循环与兼容的外部库集成，例如处理异步网络通信的 `aiohttp` 和处理异步访问 PostgreSQL 数据库的 `asyncpg`。在撰写本文时，`asyncio` 已达到 3.4 版本，由于用户社区的持续增长，在短时间内进行了许多更改。所有这些发展都导致了一个清晰直观的 API，它越来越多地取代了常用中的 `asyncore` 模块——如此之多，以至于后者已被宣布过时，并将从 Python 3.12 标准库中删除。

## asyncio 的基本概念

在开始活动并编写示例代码之前，我们应该看看 `asyncio` 的一些基本特性；了解使用的组件应该有助于实际开发。

协程是 `asyncio` 的核心，使用 `async def` 语法定义。它们是特殊的函数，可以被中断——主要是等待 I/O 时——以便其他协程可以异步执行。

```
async def my_coroutine():
print("协程开始 ")
await asyncio.sleep(1)
print("协程结束")
```

*事件循环* 协调并安排一组协程的执行，根据需要在这些协程之间切换。

```
async def main():
