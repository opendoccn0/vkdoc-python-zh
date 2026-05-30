![](img/978-1-4842-5796-8_CoverFigure.jpg)

ISBN 978-1-4842-5795-1 e-ISBN 978-1-4842-5796-8 [`doi.org/10.1007/978-1-4842-5796-8`](https://doi.org/10.1007/978-1-4842-5796-8) © Charles Bell 2020 This work is subject to copyright. All rights are reserved by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, express or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations. Distributed to the book trade worldwide by Springer Science+Business Media New York, 233 Spring Street, 6th Floor, New York, NY 10013. Phone 1-800-SPRINGER, fax (201) 348-4505, e-mail orders-ny@springer-sbm.com, or visit `www.springeronline.com`. Apress Media, LLC is a California LLC and the sole member (owner) is Springer Science + Business Media Finance Inc (SSBM Finance Inc). SSBM Finance Inc is a Delaware corporation.

我将此书献给无数在 COVID-19 危机期间，我们面临的世界困难时刻的医疗保健专业人员、一线响应人员和许多默默无闻的英雄。我希望这本书和其他类似书籍能帮助数百万人利用危机时间学习更多关于科学和技术。

## 引言

微控制器和越来越强大且受欢迎的小型计算平台的世界正在使更多的人能够学习、体验和完成以前需要专用（且昂贵）硬件的项目。与其购买商业或为消费者定制的套件，有抱负的开发者现在可以构建自己的解决方案来满足他们的需求。传感器网络只是这些小型、强大且廉价的组件如何使任何具备一定技能的人能够构建自己的传感器网络的一个例子。

本书提供了一本传感器网络的入门指南。我涵盖了包括存在哪些类型的传感器、它们如何传达它们的值（观察或事件）、如何在 Arduino 和 Raspberry Pi 项目中使用它们以及如何构建自己的家庭温度传感器网络等主题。

我还包括 MySQL 数据库服务器的介绍以及您如何连接、存储和检索数据。甚至我还向您展示了如何直接从 Arduino 中执行！

更好的是，这一版已经更新，包括更新的工具和软件、项目示例以及 XBee 3 模块的最新使用和编程。是的，我们正在用 MicroPython 编写代码来控制它们。还有一整章专门介绍 MicroPython，以及 XBee 平台的扩展覆盖。

## 本书面向对象

我写这本书时考虑了各种各样的读者。它旨在为任何想要开始构建自己的传感器网络或想要学习如何使用 Arduino 或 Raspberry Pi 组件、设备和传感器的人。

无论您是否已经与传感器网络一起工作，或者可能已经上过一门入门级电子课程，甚至已经阅读过一本关于 Arduino 或 Raspberry Pi 的优秀的 Apress 书籍，您都会从这本书中获得很多收获。最好的是，如果您曾经想知道如何将传感器、Arduino、XBee、MySQL 和 Raspberry Pi 结合起来形成一个完整的解决方案，这本书正是您所需要的！

最重要的是，我写这本书是为了满足我自己的需求。尽管有一些关于 Arduino、Raspberry Pi、传感器和 MySQL 的优秀书籍，但我找不到一本单独的参考资料展示了如何将这些全部结合起来。第二版通过涵盖这些主题的最新版本的工具和库，将这些内容提升到了一个新的高度。

## 关于项目

本书共有 11 章，其中 9 章包含演示和教授构建传感器网络关键概念的项目。根据您对章节主题的技能水平，您可能会发现一些项目比其他项目更容易完成。我希望您发现这些项目具有挑战性、启发性和（更重要的是）信息性，以便您能够完成自己的传感器网络项目。

在本节中，我将提供一些关于如何最好地成功完成项目并获得最大收益的指导。

### 策略

我试图构建项目，以便大多数读者可以轻松完成。如果您遇到您非常熟悉的话题，我建议您仍然完成项目，而不仅仅是阅读或跳过说明。这是因为一些后续项目是建立在早期项目之上的。

另一方面，如果您遇到您不熟悉的话题，我建议在尝试项目之前至少完整阅读一次章节或部分。花些时间充分吸收材料，并特别注意众多的链接、提示和注意事项。其中一些对初学者来说是无价之宝。

当我接近项目时，我可以提供的最重要的建议之一是逐个尝试。通过逐个完成项目，您可以获得可以用于未来项目的知识。这也帮助您为通过本书建立工作节奏。尽管一些有成就的读者可能可以在周末完成所有项目，但我建议以最适合您的时间（和享受）来通过本书。

除了一些例外，早期章节是独立的，可以按任何顺序处理。这对于第 5 章（Raspberry Pi）和第 6 章（Arduino）尤其如此。无论如何，阅读本书并按顺序处理项目都是个好主意。

### 购买硬件的提示

本书的硬件列表包含许多常见组件，如温度传感器、面包板、跳线、电阻等。这些物品大多可以在为电子爱好者提供供应品的电子产品商店找到。列表还包括许多专用组件，如 XBee 模块、XBee 适配器、XBee 屏蔽、Arduino 板和 Raspberry Pi 板。

每个章节的末尾都有该章节使用的组件列表。在某些情况下，您会重复使用之前章节的硬件。我为这些物品包括了一个单独的列表。我将组件列表放在每个章节的末尾，以鼓励您在尝试项目之前先阅读章节。

列表包括每个组件的名称和至少一个链接到在线供应商的链接，该供应商提供该组件。此外，我还包括该章节所需的数量和估计成本。如果您将所有所需的组件加起来并计算估计成本，对于一些读者来说，总成本可能是一笔相当大的投资。

以下部分是为那些想要在完成本书中的项目时节省一些成本或希望以预算为基础建立自己的传感器网络硬件库存的人提供的。

#### 当你需要时只购买你需要的东西

减少在硬件上的初始投资的一种方法就是按部就班地购买。如果你遵循之前的建议，一次只做一项项目，你就可以只为那个项目购买所需的硬件。这将使你能够将成本分散到你在书中计划工作的时间。

然而，如果你是从在线零售商那里购买硬件，你可能需要权衡一次只购买一个项目的硬件与多次订购可能产生的更高总运费。

正如之前提到的，像 LED、面包板等更常见的电子元件可以在传统的实体店找到，但价格可能稍高。再次强调，运送到你所在地的成本可能会决定从当地电子产品店购买高价商品是否比从在线零售商那里购买更便宜。

### 在线拍卖

节省金钱的一种可能方式是在在线拍卖网站上以折扣价购买你的组件。在许多情况下，组件与列出的完全相同。在其他情况下，组件可能来自专门制作更便宜替代品的供应商。我从在线拍卖网站上购买高质量硬件（尤其是 eBay）取得了很大的成功。

如果你不急于购买，有时间等待拍卖结束和随后的运输时间，你有时可以通过竞标以较低的价格找到主要组件，如 Arduino、保护罩、电源等。例如，开源硬件制造商有时通过拍卖或以特殊价格提供他们的产品，以大量购买。我找到了许多 Arduino 克隆板和保护罩，其价格几乎比其他网站或电子产品店中的相同板子便宜一半。

### 嘿，朋友，你能借我一个 Arduino 吗？

节省硬件成本的另一种可能方式是从你的朋友那里借用！如果你有电子、Arduino 或 Raspberry Pi 爱好者朋友，他们很可能拥有你需要的许多组件。只是确保你以良好的工作状态归还这些组件！^(¹)

### 关于较新 Arduino 板的一些说明

本书中的项目是为当前可轻松获得的 Arduino 版本以及最近退休的板子设计的。你可以使用 Uno 或 Mega 2560 板完成这些项目，无需修改。虽然你可以使用 Leonardo（请参阅各章节中关于差异的具体说明），但在购买之前，你应该仔细考虑较新的板子。

## 下载代码

本书中展示的示例代码可在 Apress 网站，[`www.apress.com`](http://www.apress.com) 上找到。可以在书的“信息”页面下的“源代码/下载”选项卡中找到链接。此选项卡位于页面“相关标题”部分下方。

## 报告勘误

如果你在这本书中发现了错误，请通过书的页面在[`www.apress.com`](http://www.apress.com) 上的“勘误”选项卡报告。你可以在同一位置找到任何之前确认的勘误。

## 致谢

我要感谢 Apress 的许多有才华和充满活力的专业人士。我感谢我的管理编辑 Natalie Pao、协调编辑 Jessica Vakili 和开发编辑 James Markham 的理解和耐心。他们每个人都对项目的成功至关重要。我感谢他们的鼓励和指导，以及处理我众多问题的耐心。我还想感谢 Apress 的出版专业团队，他们使我看起来在印刷品中如此出色。非常感谢大家！

我特别想感谢技术审稿人 Sai Yamanoor，感谢他的耐心、洞察力和令人印象深刻的细致关注。最重要的是，我要感谢我的妻子 Annette，在我花费许多小时弯腰在笔记本电脑前或在家里的餐桌上进行科学实验时，她始终如一的理解和耐心。

## 关于作者

## 关于技术审稿人

## 脚注

1