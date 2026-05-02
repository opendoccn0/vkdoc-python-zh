
![](img/978-1-4842-5857-6_CoverFigure.jpg)

ISBN 978-1-4842-5856-9e-ISBN 978-1-4842-5857-6 [`doi.org/10.1007/978-1-4842-5857-6`](https://doi.org/10.1007/978-1-4842-5857-6) © Joshua M. Willman 2020 Standard Apress The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations. Distributed to the book trade worldwide by Springer Science+Business Media New York, 1 New York Plaza, New York, NY 10004\. Phone 1-800-SPRINGER, fax (201) 348-4505, e-mail orders-ny@springer-sbm.com, or visit www.springeronline.com. Apress Media, LLC is a California LLC and the sole member (owner) is Springer Science + Business Media Finance Inc (SSBM Finance Inc). SSBM Finance Inc is a Delaware corporation.

*致我的女儿，Kalani.*

*追求你所热爱的事物。*

**引言**

开始行动比任何事情都重要。编写图形用户界面（GUI）可以看作是编程和图形设计技能的结合。了解用户需求对于可用性和图形外观至关重要。编写 GUI 通常是一个寻找正确组件（称为小部件）以完成任务，然后应用必要的编程技能使其运行的过程。

在这本书中，我们将学习如何使用 Python 编程语言以及 PyQt5 工具包来创建 GUI。使用 PyQt5，许多组件已经为您准备好了。然而，如果您发现自己需要不存在的小部件，使用 PyQt5，您总是可以创建自己的自定义小部件和类。

如果您是第一次创建 GUI，那么我的建议是按照**第 2 章**（**2**）**到**第 6 章（**6**）的内容来熟悉 PyQt。您将在这里找到许多用于基本界面的关键概念和类，包括创建用于排列小部件的窗口、制作可以相互通信以及与计算机上存储的信息通信的交互式组件、布局管理、设置菜单系统以及操作 GUI 的外观。

在剩余的章节中，我们将开始查看更具体的示例：在第 7 章（**7**）中查看 Qt Designer 以简化 GUI 设计过程；在第 8 章（**8**）中使用剪贴板；在第 9 章（**9**）中艺术和动画以及创建您自己的小部件；在第 10 章（**10**）中处理数据库；在第 11 章（**11**）中处理线程；以及在第 12 章（**12**）中讨论一些其他主题。

本书还包括两个附录，**附录 A**提供了有关 PyQt 类的额外信息，**附录 B**用于刷新您对 Python 的了解。

没有哪一章包含了您需要的所有工具。小部件和类遍布全书，帮助您在学习过程中学习和应用所学知识。也不是 PyQt 的所有类都在这些页面上进行了介绍。学习是一个持续的过程，有时需要做一些额外的搜索，这有助于使想法更好地留在您的脑海中。

**致谢**

撰写这本书真正是一次大开眼界的经历，我感谢那些帮助我达到人生这一阶段的人。

我想首先感谢那些帮助我认真审视自己生活的人。

感谢 Joyce Corriere，你多年前的教诲和善良一直激励着我至今。

感谢熊蓉教授给我追求梦想和重新找回生活的机会。

我欠 Lingyan Xu（许凌雁）和 Melody 在艰难时刻的笑声和支持。

几年前我开始学习 Python 和 PyQt 时，我不知道从何开始。非常感谢 Python 社区和 ZetCode 的 Jan Bodnar 为我提供了开始创建自己的应用程序的工具。

非常感谢 Apress 编辑部的意外电子邮件，在我研究如何写书的时候开始了这段旅程。

我必须向我的协调编辑 Divya Modi 表示衷心的感谢，她在截止日期飞逝的时候一直对我耐心而坚定。

感谢我的母亲 Valorie 和我的姐妹 Teesha 和 Jazzmin 给予我的所有支持。

我无法用言语表达我对我的妻子 Evelyn 的深深感激，她在这段时间里是最有耐心的，倾听我关于想法的滔滔不绝，并帮助我意识到我无法把所有东西都写进一本书。

Kalani，你的笑声给了我巨大的鼓舞。

最后，感谢读者。我希望这本书中的想法能以某种方式帮助您。

**关于作者** **关于技术审稿人**

