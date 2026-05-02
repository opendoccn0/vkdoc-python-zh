

![](img/978-1-4842-8811-5_CoverFigure.jpg)

ISBN 978-1-4842-8810-8 e-ISBN 978-1-4842-8811-5 [`doi.org/10.1007/978-1-4842-8811-5`](https://doi.org/10.1007/978-1-4842-8811-5) © Frank Zammetti 2020, 2022 本作品受版权保护。所有权利均由出版商独家许可，无论涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、以缩微胶片或任何其他物理方式复制，以及传输或信息存储与检索、电子改编、计算机软件，或使用目前已知或未来开发的相似或不同方法。在本出版物中使用通用描述性名称、注册商标名称、商标、服务标志等，即使未作明确声明，也不意味着这些名称不受相关保护法律和法规的约束，因此可供公众自由使用。出版商、作者和编辑可以假定，本书中的建议和信息在出版之日是真实准确的。出版商、作者或编辑均不对本书所含材料或可能存在的任何错误或遗漏提供明示或暗示的保证。对于已出版地图中的管辖权主张和机构隶属关系，出版商保持中立。

本 Apress 印记由注册公司 APress Media, LLC（Springer Nature 的一部分）出版。

注册公司地址为：1 New York Plaza, New York, NY 10004, U.S.A.

*谨以此书献给异形，这完美的有机体。其结构之完美，唯有其敌意可与之匹敌。*

*（我妻子说我电影看得太多，而且一遍又一遍地重复看，她可能说得对。）*

引言

你知道吗，当我刚开始学习编程时，那简直是小菜一碟！

你打开电脑，一个友好的小“Ready”提示符就会迎接你。你开始输入一些代码（BASIC），最后，你输入`run`，按下回车，然后看着你输入的东西吐出一些结果（我的第一个程序是一个用各种键盘字符画出的、正在做跳跃运动的小人）。你可以把这个程序保存到磁带上——是的，孩子们，是*磁带*！——如果你想分享，就把它递给你的朋友。

但仅此而已。就是这么简单。

然而如今，情况*大不相同*。

即使是编写一个微不足道的应用程序，现在也涉及层层叠叠的抽象和复杂性，你必须将它们混合在一起，就像烘焙世界上最复杂的蛋糕一样，希望最终一切顺利。然后，如果你想分发你构建的“技术恐怖”（抱歉，奥尔德兰），你还会面临更多挑战。

如今*任何人*如何从零开始学习编程，我都不确定！

但我希望能在这方面提供帮助！

通过这本书，我将审视如今烘焙蛋糕——呃，构建应用程序——所需的原料。当然，它不会涵盖所有内容。而且，没有哪份食谱是完全相同的——现在的开发者有很多选择。但我相信，我选择了构建现代全栈应用程序最常用的那些。

究竟什么是全栈应用程序？简单来说，它是一个既包含前端“客户端”（如网站），又包含后端“服务器”（嗯，就是*服务器*！）的应用程序。我们讨论的是构建一个将这两半结合成一个连贯整体的应用程序。如今大多数应用程序开发都以某种方式基于 Web（这里的“Web”不一定指在公共互联网上可访问的东西，而是指用 HTML、JavaScript 和 CSS 等 Web 技术构建的东西），因此这就是我们将在本书中要做的事情。

为此，我们将使用 React，这是当今构建客户端最流行的库之一。我们将使用 Node.js，这是后端开发的热门选择。我们还将使用 TypeScript，这是一种能增强 JavaScript（在客户端和服务器端）能力的语言，让我们的编码生活更美好。我们还会涉及与此相关的其他几个工具，包括 Babel 和 Webpack。我们将讨论一些连接客户端和服务器的策略，包括 REST 和 WebSockets。然后，如果你愿意，我们会“换个剧本”，转而使用 Python 及其流行的框架 Django 来构建我们的后端代码，纯粹是为了体验！最后，你将学习如何使用非常流行的容器化工具 Docker 来打包应用程序。

所有这些将结合起来，构建三个完整的、真实的应用程序。这样，它就不只是简单、刻意编造的例子。不，它将是真实的代码、构建过程中遇到的实际问题的实用解决方案，以及将所有部分组合起来并理解所有这些复杂性的真实技巧。

最终，你将拥有一个坚实的基础，用于构建现代全栈应用程序，并能够凭借自己的能力继续前进，创造出伟大的作品。

我的意思是，它永远不会像我用 BASIC 编写、从磁带加载的那个做跳跃运动的小人那样伟大，但你总得有个目标。

![](img/491030_2_En_BookFrontmatter_Figb_HTML.jpg)

一个面带红晕的笑脸。

那么，让我们开始吧。有工作要做，有知识要学，而且，我希望，还有乐趣要享受！

致谢

我要感谢 Apress 的杰出团队，在过去十年左右的时间里，他们允许我为他们写了不止一本，而是十三本书（真实故事：在第一版中，我实际上数错了——我现在甚至不知道我写了多少本书！）。我与许多优秀的人共事过，在这样的名单中几乎不可能不遗漏某人，但团队成员肯定包括 James Robinson-Prior、Gryffin Winkler、Aditee Mirashi、Celestin Suresh John、Ami Knox、Arockia Rajan Dhurai、Beth Christmas、Dulcy Nirmala Chellappa、Chris Mills、Christine Ricketts、Dominic Shakeshaft、Douglas Pundick、Frank Parnell、Frank Pohlmann、Gary Cornell、Jill Balzano、Julie Miller、Katie Stence、Kelly Gunther、Kelly Winquist、Kevin Shea、Kim Wimpsett、Kimberly van der Elst、Krishnan Sathyamurthy、Laura Cheu、Laura Esterman、Leah Weissburg、Leonard Cuellar、Liz Welch、Louise Corrigan、Marilyn Smith、Michelle Lowman、Nancy Chen、Nicole Faraclas、Nirmal Selvaraj、Richard Dal Porto、Sharon Wilkey、Sofia Marchant、Stephanie Parker、Steve Anglin、Tina Nielsen 和 Tracy Brown Collins。

正如我所说，我肯定遗漏了某人，但请放心，这绝非故意！感谢你们所有人给我机会，并允许我继续这段旅程。我绝对不可能独自完成这一切，我毫无保留地感谢你们所有人！

关于作者 关于技术审校者



