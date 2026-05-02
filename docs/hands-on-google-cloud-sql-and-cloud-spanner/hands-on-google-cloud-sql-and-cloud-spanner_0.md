

![](img/978-1-4842-5537-7_CoverFigure.jpg)

ISBN 978-1-4842-5536-0 e-ISBN 978-1-4842-5537-7 [`doi.org/10.1007/978-1-4842-5537-7`](https://doi.org/10.1007/978-1-4842-5537-7) © Navin Sabharwal, Shakuntala Gupta Edward 2020 Apress India 本书中可能出现商标名称、徽标和图像。我们并非在每次出现商标名称、徽标或图像时都使用商标符号，而是仅以编辑方式使用这些名称、徽标和图像，以维护商标所有者的利益，且无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志和类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

*谨以此书献给我所爱的人和我所信仰的上帝。*

*——Navin Sabharwal*

*谨以此书献给我的家人，他们是我坚实的后盾和指路明灯；也献给我的上帝，他指引着我人生的每一步。*

*——Shakuntala Gupta Edward*

## 引言

早在 2009 年，一个新术语被创造出来——“大数据”。大数据是指具有高容量、高生成速度以及多种多样性的数据。这是具备三个 V——容量（Volume）、速度（Velocity）和多样性（Variety）的数据。多种技术趋势的融合进一步推动了其发展。

一方面，大数据给组织带来了存储、传输、保护、处理、挖掘和服务这些数据的挑战。另一方面，云计算通过提供共享资源（如计算、数据库存储、网络、安全和分析服务）来应对这些挑战。实际上，两者的结合正在引领技术领域的新创新。

Google Cloud Platform (GCP) 是 Google 提供的一套云计算服务。它们运行在 Google 内部用于其自身终端用户产品（如 Google 搜索、Google 相册、YouTube、Gmail 等）的同一基础设施上。GCP 服务非常适合现代应用程序开发用户，并在数据存储、大数据分析、人工智能和容器化领域提供了一些独特的产品。Google 持续创新并加强其服务。

本书深入探讨了 Google 的关系型数据库服务产品——Cloud SQL 和 Cloud Spanner。

这些来自 Google Cloud 的数据库产品正越来越多地被企业用于开发其现代数字应用程序。本书旨在为使用 GCP 数据库产品架构应用程序提供指导和最佳实践。

我们试图涵盖一些主题，这些主题将使开发人员能够做出明智的选择，并帮助云管理员日常管理和维护这些数据库。

*   Cloud SQL 是 Google 的完全托管关系型数据库服务，提供两种数据库引擎选择：MySQL 和 PostgreSQL。

*   Cloud Spanner 是 Google 的完全托管 NewSQL 数据库服务，提供高可用性，并拥有业界领先的 99.999% 可用性 SLA。

时间宝贵，在当今数据不断增长的世界中更是如此。我们感谢您花费宝贵的时间并投入阅读本书。

我们真诚希望您会发现本书的内容有用，并能够架构、开发和管理 GCP 数据库产品。我们希望您能像我们享受写作过程一样享受阅读本书的乐趣。

祝您在大数据和云之旅中一切顺利。

## 致谢

感谢我的家人，Shweta 和 Soumil，你们始终陪伴在我身边，并允许我牺牲与你们相处的时间来追求我的知识和精神目标。感谢你们在我沉浸于写作时处理一切事务。没有你们的爱和支持，我生命中的这一成就和其他成就都不可能实现。感谢我的母亲和姐姐一如既往的爱与支持；没有你们的祝福，一切皆不可能。

感谢我的合著者 Shakuntala。这是我们共同创作的第三本书，过去 10 年的旅程令人充实。感谢您的辛勤工作和快速响应。

感谢我在 HCL 的团队，你们以辛勤的工作、始终引人入胜的技术讨论以及深厚的技术功底成为我的灵感源泉。你们源源不断的想法是我每天快乐和兴奋的源泉。Piyush Pandey、Sarvesh Pandey、Amit Agrawal、Vasand Kumar、Punith Krishnamurthy、Sandeep Sharma、Amit Dwivedi、Gauarv Bhardwaj、Nitin Narotra、Shoyeb、Divjot、Nitin Chand 和 Vivek——感谢你们的存在，让技术变得有趣。

感谢 Celestine 和 Aditee 以及 Apress 的整个团队，将我们的想法变为现实。多年来与你们合作写作是一次奇妙的经历。决策速度和编辑支持都非常出色。

感谢我所有的合著者、同事、经理、导师和引路人，与你们共事并向你们学习，过去和现在都是一次充实的经历。

感谢萨拉斯瓦蒂女神，指引我们走向知识和灵性的道路。

असतो मा साद गमय, तमसो मा ज्योतिर् गमय, मृत्योर मा अमृतम् गमय

(Asato Ma Sad Gamaya, Tamaso Ma Jyotir Gamaya, Mrityor Ma Amritam Gamaya)

引领我们从无知走向真理，引领我们从黑暗走向光明，引领我们从死亡走向永生。

> ——Navin Sabharwal

首先，衷心感谢我的整个家庭。感谢我的父母（没有你们我将一无是处），感谢 Nitya（你是我生命的灵魂，愿你永远如此），感谢 Eddy（我的丈夫、朋友和同谋），感谢 Bindu、Eliz 和 Vicky（感谢你们的爱，你们是我生命中的能量；你们让我脚踏实地），感谢 Amar、Jey 和 Asper（感谢你们一直都在），感谢我的公婆 Savari 妈妈和爸爸（感谢你们的支持和祝福），当然还有 Ria、Asper 和 Steve（我的小天使们）。没有你们坚定不移的爱和支持，我永远不会成为今天的我。言语无法表达我的感激之情。

我要感谢我的合著者 Navin，感谢他相信我，并始终推动我做到最好。

特别感谢 Ayush Aggarwal 和 Raja Bhattacharya，感谢他们帮助我处理本书中的代码。

最后，我要衷心感谢 Celestin、Aditee 以及 Apress 的整个团队，感谢你们的信任。

> ——Shakuntala Gupta Edward

### 关于作者与技术审校

### 关于作者

### 关于技术审校



