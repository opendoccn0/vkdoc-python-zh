# 5. Python 网络自动化实验：使用 Python 进行 SNMP 发现

本章内容丰富，将深入探讨 SNMP，为其集成到 Python 应用程序以实现网络自动化奠定基础。旅程从 SNMP 快速入门指南开始，介绍其历史、系统监控类型，并对 SNMP、Syslog 和 API 进行对比分析。随后，本章探讨了 SNMP 标准操作，区分了 SNMP 轮询和陷阱（事件报告）方法，并研究了各种 SNMP 版本。本章重点考察了 TCP/IP 协议栈中的 SNMP 协议，涵盖了 SNMP 消息类型、SMI、MIB 和 OID。它深入探讨了 SNMP 访问策略以及 SNMP 陷阱中的同步与异步通信。同时，还演示了使用 Python 执行 SNMPv3 查询的实际应用。动手实践包括理解 MIB 和 OID，以及在 Linux 服务器上使用 SNMPwalk 来增强你的技能。实践应用成为焦点，我将指导你在 Fedora 上安装和配置 SNMP 服务器。你将深入了解如何使用 Python 脚本配置 Cisco 路由器和交换机以支持 SNMPv3，排查 Fedora 与 Cisco 设备之间的 SSH 连接问题，以及在 Cisco 设备上设置 SNMP 代理。本章以全面的总结收尾，巩固你的知识，并为开发 SNMPv3 应用程序的 Python 代码提供坚实基础。探索 SNMP 实验源代码，了解如何利用 Python 查询 Cisco 设备信息并运行接口描述查询。到本章结束时，你将掌握有效将 Python 集成到 SNMPv3 应用程序开发中所需的技能，以实现简化的网络自动化。

![](img/563130_2_En_5_Figa_HTML.jpg)

一行数字从 1 到 5。一个形似 Python 的指针指向 5。

## 连接理论与实践：学习使用 Python 进行 SNMP

在本书中一路前行至此，你已经磨练了为各种网络任务开发 Python 脚本的技能。简单网络管理协议（SNMP）一直是系统和网络监控的事实标准协议，在收集统计数据以及监控企业、私有云、混合云和公有云网络中系统的运行状况和性能方面发挥着关键作用。利用 Python 的 SNMP 库，你可以创建自定义脚本来查询网络设备、跟踪网络流量和检测问题。尽管存在众多专业的商业 SNMP 解决方案供应商，但专门用一章来学习 SNMP 技术并使用 Python 自行构建工具，将加深你对协议及其在网络自动化领域能力的理解。务必注意，SNMP 主要用于监控目的，设备配置管理有更合适的协议。SNMP 很少用于系统或网络配置。本章重点探讨 SNMP 的基础概念，并在基于 Python 的网络自动化实验环境中提供实际应用。沿用上一章的 GNS3 网络项目设置，可以节省时间进行深入的 SNMP 探索。本章的表格涵盖了 SNMP 事实，并帮助你从不同角度理解 SNMP。此外，本章末尾还有一些动手实践练习。本章将帮助你运用思维，开发基于 SNMP 的 Python 应用程序工具。

你将深入探究用于网络设备信息和监控的 SNMP，从而加深对企业级工具内部工作原理的理解。本章旨在弥合理论概念与复杂 IP 服务环境中实际应用之间的差距。一如既往，你需要自行安装和配置 SNMP 服务器和客户端，从你的 Python/SNMP 服务器运行基于 SNMP 库的 Python 脚本，与你的网络设备进行交互。没有动手安装和配置，你仅仅是一个最终用户。相反，自己动手构建一切将使你成为专家，让你对系统及其生态系统有更深入的理解。

## SNMP 快速入门指南

尽管 SNMP 是企业网络和系统监控的基石，但它常常被低估，默默守护着关键网络和系统基础设施的健康。许多网络工程师忽视了对 SNMP 的深入研究，认为它不如其他网络主题有趣。随着专业人士在企业中晋升，他们的关注点转向客户服务、设计和实施。SNMP 默默监控着庞大的企业网络，但很少成为焦点，被视为次要服务。**然而，理解 Python 与 SNMP 的交互对于网络监控中的应用程序开发至关重要。** 在许多商业产品中，近年来各种编程语言被用于驱动基于云的监控系统，其中绝大多数在后台使用 Microsoft PowerShell 和 SNMPv2c 代码作为基础，并将其重构为使用 SNMPv3 与网络设备交互。开发功能完善的 Python SNMP 工具是一个专门的网络领域，可能需要数周甚至数月才能掌握。在这里，你将浅尝辄止，体验 Python 使用 SNMP 与网络设备的交互。

为了刷新你的 SNMP 知识，你将回顾一些基本事实。如果你已经熟悉 SNMP，可以跳过本节，直接进入 SNMP 实验。对于 SNMP 新手来说，这可以作为理解 Python 与 SNMP 交互的快速入门指南。



### SNMP 简史

为了更全面地理解一项技术，回顾其历史是一个很好的切入点。SNMP 起源于 ICMP，并逐步演变为 IT 行业首选的监控工具。让我们快速回顾一下它在早期采用阶段的标准化过程。

*   **1981 年：ICMP 的诞生。** 互联网工程任务组（IETF）定义了互联网控制管理协议（ICMP）。ICMP 是一种旨在评估设备网络通信状态的协议。在这一早期阶段，其主要用途是探测和监控联网设备的运行状况。

*   **1987 年：过渡到 SGMP。** ICMP 发生转变，被重新定义为简单网关监控协议（SGMP），记录在 RFC 1028 中。这一转变标志着该协议发展的一个关键节点，表明其范围已超越基本的网络通信监控。

*   **1988 年：SNMP 的创始之年。**

*   **1989 年至 1990 年：SNMP 的出现。** 在 SGMP 奠定的基础上，该协议得到了进一步完善。在此期间，SGMP 演变为简单网络监控协议（SNMP）。这一转变通过引入 RFC 1155、RFC 1156 和 RFC 1157 得以正式确立。改头换面后的 SNMP 扩展了其能力，并成为网络监控的标准化协议。

*   **1990 年至今：SNMP 的标准化。** 从 1990 年起，SNMP 获得了 IT 和网络设备供应商的广泛认可。它巩固了其作为监控 IP 设备标准协议的地位。SNMP 的持续发展和采用，对于增强其功能并确保其与不断发展的网络技术环境保持兼容起到了关键作用。

来源：[`https://www.ietf.org/standards/rfcs/`](https://www.ietf.org/standards/rfcs/) (RFC: 777, 1028, 1155, 1156, 1157)

现在你已经了解了 SNMP 的一些历史，让我们简要看看系统监控旨在通过像 SNMP 这样的协议实现什么目标。

### 系统监控的类型

虽然 SNMP 作为一个全面的系统监控工具，涵盖了系统运行状况的各个方面，但仍存在特定的监控领域。系统监控适用于网络设备（本质上是专用计算机），涵盖物理、虚拟和云计算领域。系统监控类型的多样性在维持计算机系统和应用程序的可靠性、安全性和效率方面起着关键作用。组织通常会混合部署这些监控类型，以实现全面的 IT 基础设施管理。**近年来，系统监控领域已显著转向基于云的解决方案，像 Datadog、New Relic、Dynatrace、SolarWinds、LogicMonitor 和 ScienceLogic 等供应商提供了全面的系统监控方法。** 此外，如果你的基础设施位于并主要由主要的公有云服务提供商构成，那么每个供应商都会提供系统监控即服务，例如三大巨头：Amazon CloudWatch、Microsoft Azure Monitor 和 Google Cloud Monitoring。这些工具中的大多数都与自动化工单系统集成，这些系统通过 API 生成工单。它们还会全天候地呼叫值班工程师，以便立即响应和解决系统问题。在后面的 Python 实验中，你将构建一个类似的工具，以更好地理解此类工具的编写和运作方式。在这些解决方案的背后，基本的监控概念是通用的，并且追求相同或相似的目标：尽可能减少停机时间，保持系统持续运行。因此，理解系统监控的类型变得至关重要，因为这些信息适用于所有供应商监控系统的基础知识。请参考表 5-1 了解监控类型的详细信息，包括其定义和目的。

表 5-1

系统监控类型

| # | 监控类型 | 定义 | 目的 |
| --- | --- | --- | --- |
| 1 | **性能监控** | 监控系统资源，如 CPU 使用率、内存利用率、磁盘 I/O 和网络带宽。 | 识别性能瓶颈，防止资源耗尽，并优化系统响应能力。 |
| 2 | **应用性能监控 (APM)** | 跟踪特定应用的性能，包括响应时间、事务成功率和资源消耗。 | 定位影响应用性能的问题，优化代码，并提升用户体验。 |
| 3 | **网络监控** | 观察网络基础设施以确保连接性、检测异常并分析流量模式。 | 防止网络拥塞，识别安全威胁，并确保数据传输顺畅。 |
| 4 | **安全监控** | 监控安全事件，包括入侵检测、日志分析和异常检测。 | 识别并响应安全威胁，确保符合安全策略，并保护敏感数据。 |
| 5 | **日志监控** | 分析由系统、应用和网络设备生成的日志文件。 | 检测并排查问题，跟踪用户活动，并满足审计要求。 |
| 6 | **运行时间监控** | 确保系统和服务的可用性和可操作性。 | 最小化停机时间，最大化服务可靠性，并满足服务级别协议 (SLA)。 |
| 7 | **容量规划** | 基于历史数据和当前使用趋势预测未来的资源需求。 | 优化资源分配，避免性能下降，并为可扩展性做规划。 |
| 8 | **错误监控** | 检测并跟踪应用中的错误、异常和异常情况。 | 调试软件问题，提高代码质量，并增强用户体验。 |
| 9 | **最终用户体验监控** | 测量和分析与应用程序交互的最终用户的体验。 | 了解用户满意度，确定改进领域，并确保最佳的用户交互。 |
| 10 | **云监控** | 监控基于云的基础设施、服务和应用程序。 | 确保云资源的可用性和性能，优化成本，并维护安全性。 |
| 11 | **数据库性能监控** | 监控数据库服务器、查询和事务的性能。 | 优化数据库性能，识别慢查询，并确保数据完整性。 |
| 12 | **自定义指标监控** | 跟踪针对特定系统或应用需求定制的特定指标或关键绩效指标 (KPI)。 | 深入了解标准监控未涵盖的系统或应用的关键方面。 |

现在你已经探索了系统监控的各个方面，接下来将深入探讨用于有效系统监控的协议。虽然 SNMP 是当今应用最广泛的监控协议，但新的竞争者正在涌现，例如用于系统监控的 API。此外，可靠的 Syslog 服务器在聚合生产系统生成的日志方面仍然扮演着重要角色。本概述旨在提供对 SNMP 监控当前状态的见解，并揭示企业系统监控领域可能发生的变化，特别是 API 在未来不断演变的角色。



### 对比表：SNMP 与 Syslog 及 API

SNMP（简单网络管理协议）、Syslog（系统日志）和 API（应用程序接口）代表了三种不同的系统监控方法。**SNMP 创立于 1988 年，采用拉取模型收集网络设备数据，常用于传统设备。** Syslog 自 1980 年起，通过接收网络中设备发送的日志消息来提供实时洞察。API 处于早期发展阶段，通过拉取和推送模型提供多功能性，支持实时更新和通信。SNMP 一直是监控众多网络设备的协议选择，Syslog 用于事件跟踪，而 API 则用于云集成、自动化以及服务与系统间无缝通信等多种应用，强调灵活性、安全性和可扩展性。系统监控的格局目前是动态的，并且可能发生变化。

表 5-2 基于 SNMP、Syslog 和 API 的关键特性和特征，对它们进行了全面比较。

表 5-2

SNMP、Syslog 与 API 对比

| 特性 | SNMP | Syslog | API |
| --- | --- | --- | --- |
| **创立年份** | 1988 | 1980 | 早期开发；后来广泛使用 |
| **主要发布版本** | SNMPv1, SNMPv2c, SNMPv3 | Syslog (RFC 3164), Syslog-NG, Rsyslog | 早期 API，RESTful API 变得普遍 |
| **数据检索与灵活性** | 基于拉取模型；管理器主动向代理请求信息 | 基于推送模型；设备向中央服务器发送日志消息 | 提供拉取和推送两种模型的灵活性；支持实时更新 |
| **易用性与集成** | 简单但配置/设置可能复杂 | 常用于日志记录和审计；标准化的日志收集 | 对开发者友好；使用标准 HTTP 方法；通常以 JSON 格式通信 |
| **实时监控** | 基于周期性轮询运行；可能无法提供实时监控 | 提供对网络中事件和活动的实时洞察 | 通过 Webhook 支持实时更新和通知 |
| **安全性** | SNMPv3 引入了安全特性；SNMPv2 存在安全问题 | 依赖网络安全措施；缺乏加密，但在安全网络中使用 | 实施现代安全标准，如 OAuth2 和 API 密钥 |
| **可扩展性** | 定义良好的标准 MIB 集；扩展/自定义可能复杂 | 支持消息分类和优先级排序的严重级别 | 支持版本控制，并且可以更容易地扩展 |
| **设备支持** | 在传统设备和网络设备中广泛支持 | 在各种网络设备、操作系统和应用程序中广泛支持 | 各不相同；现代设备通常带有 RESTful API 或其他可编程接口 |
| **用例** | 传统上用于监控路由器、交换机和服务器等网络设备 | 主要用于跟踪系统事件、调试和合规性监控 | 用途广泛，包括云集成、自动化以及应用程序和服务之间的通信 |

*注意：创立年份和主要发布版本可能因具体实现和软件版本而异。*

在探讨了当今 IT 行业流行的三种系统监控协议之后，你将深入了解 SNMP 的标准操作，并学习 SNMP 的工作原理，然后再着手创建你的 SNMP Python 脚本。

### SNMP 标准操作

**SNMP 主要以其在** **设备监控** **中的作用而闻名，它允许管理员收集和监控联网设备的数据**。然而，SNMP 通常不用于直接更改系统。其主要功能包括监控、查询和收集来自 IP 设备的信息。尽管 SNMP 可用于进行配置更改，但它并非设计为用于进行配置更改或更改系统设置的协议。相反，它提供了一种用于管理和监控网络设备的标准化方法，确保其最佳性能并便于故障排除。

与许多服务器和客户端系统类似，SNMP 遵循类似的模型。SNMP 服务器被称为管理器，它与称为代理的客户端协同工作。即使你已经完成了 CCNA 学习，也可能不熟悉标准 SNMP 操作的复杂性。CCNA 课程涉及 SNMP，但并未深入探讨该主题，因为思科拥有 Cisco Prime Infrastructure 管理平台作为 SNMP 监控产品，但它仍然无法与 SolarWinds、Paessler PRTG Network Monitor、Nagios 或 ManageEngine OpManager 等行业领导者竞争。因此，SNMP 在 CCNA 中通常仅作为礼节性主题涵盖。如果这是你第一次使用 SNMP，建议你完整阅读本章的其余部分。

*   **SNMP 作为服务器（管理器）和客户端（代理）运行**：采用服务器-客户端模型运行，其中 SNMP 服务器承担管理器的角色，而被监控的设备充当客户端或代理。

*   **SNMP 代理安装在受监控设备上**：通常，SNMP 代理安装在指定用于监控的设备上，充当管理器与被监控设备之间的接口。

*   **SNMP 遵循预设规则进行监控**：它遵循预定规则来系统地监控网络设备。它收集并存储对有效监控和管理设备至关重要的信息。

*   **通过轮询或事件报告进行代理状态报告**：SNMP 代理可以通过轮询（管理器主动请求信息）或事件报告（代理在特定事件发生时自主通知管理器）向管理器报告其状态。

*   **管理信息库（MIB）作为信息标准**：SNMP 使用管理信息库（MIB）作为标准化框架，用于组织和定义可以从设备检索的各种数据元素。MIB 有助于数据的一致收集。

*   **对象标识符（OID）** **作为 MIB 的主键**：充当 MIB 管理对象中的主键。它唯一地标识和分类 MIB 结构中的每个数据元素。

理解 SNMP 标准操作的这些基本方面对于在网络监控和管理中有效利用该协议至关重要。如果这是你第一次接触 SNMP，花时间熟悉这些概念将为你的 SNMP 相关工作奠定坚实的基础。

### SNMP 轮询与陷阱（事件报告）方法

为了收集数据，SNMP 管理器向代理发起 Get 请求消息，代理则以其状态进行响应。SNMP 服务器寻求特定信息，而 SNMP 客户端则提供必要的响应。在 SNMP 服务器可以修改 SNMP 客户端状态的环境中，服务器可以利用 SNMP Set 请求来施加更改。**简而言之，SNMP 可用于对客户端施加控制，尽管其主要功能通常围绕网络监控展开。** 与陷阱方法相比，轮询方法在网络上的通信量更大，产生的流量也更多。另外，请注意，在这两种方法中，SNMP 客户端都会向 SNMP 服务器发送信息。在陷阱方法中，只有当其系统中存在被监控的信息时，SNMP 客户端才会将信息传输到 SNMP 服务器的陷阱接收器。这种方法目前是行业中的主流方法，并且在稳定的网络中产生的网络流量相对较少。简而言之，SNMP 轮询是指 SNMP 服务器定期请求信息，而 SNMP 陷阱则是指客户端在没有任何事先请求的情况下，直接将事件数据发送到服务器。



### SNMP 版本

表 5-3 概述了当前使用的三个 SNMP 版本。许多传统系统缺乏对更安全的 SNMPv3 的支持。**因此，通常被称为 SNMPv2 的 SNMPv2c，至今仍是许多企业网络和云环境中最常用的版本。** 然而，出于日益增长的安全考虑，越来越多的企业正在向 SNMPv3 迁移。随着老旧设备被替换，以及兼容 SNMPv3 的新设备日益普及，SNMPv3 的部署正在逐步推进。另一个促使企业从 SNMPv2 迁移的重要因素是虚拟化和基于云的基础设施的普及，这已成为企业网络和服务器网络的标准配置。**在虚拟化的云环境中，除了物理服务器集群和直接连接外，几乎所有东西都以文件或软件的形式存在，这使得技术得以摆脱硬件限制。** 表 5-3 详细比较了每个 SNMP 版本的相关特性。

表 5-3

主要 SNMP 版本及关键特性

| 版本 | 关键特性 |
| --- | --- |
| **SNMPv1** | • 使用团体字符串（密钥）• 缺乏内置安全机制• 仅限于 32 位系统 |
| **SNMPv2c** | • 最常用的版本• 支持 32/64 位系统• 针对 64 位系统性能更优• 特性与 SNMPv1 几乎相同• 安全性低于 SNMPv3• 提供跨平台支持 |
| **SNMPv3** | • 管理器和代理系统转变为对象• 增强了 64 位系统的安全性• 提供身份验证和隐私保障• 使用唯一的 EngineID 名称识别每个 SNMP 实体 |

### 理解 TCP/IP 协议栈中的 SNMP 协议

SNMP 作为 TCP/IP 协议栈中的一个应用层协议，位于 OSI 模型的传输层之上。它使用 UDP 在服务器和客户端之间进行通信。以下是关于 SNMP 通信端口细节以及管理器与代理之间交互的简要概述：

*   SNMP `Get` 消息使用 UDP 端口 161 进行通信。
*   SNMP `Set` 消息也使用 UDP 端口 161 进行通信。
*   在使用 SNMP Trap 的情况下，SNMP Trap 通过 UDP 端口 162 进行通信。值得注意的是，发送消息的代理无需确认 Trap 是否已成功发送。
*   当使用 SNMP Inform 时，其过程与 SNMP Trap 类似，通过 UDP 端口 162 确认 Inform 消息的接收。

此框架确保了 SNMP 管理器与代理之间的有效通信，并为不同的 SNMP 操作指定了端口分配。

### 关于 SNMP 消息类型

SNMP 管理器与 SNMP 代理之间会交换六种类型的消息，如表 5-4 所示。

表 5-4

SNMP 消息类型

| 消息类型 | PDU 类型 | 说明 |
| --- | --- | --- |
| `get-request` | 0 | 检索代理管理 MIB 中指定对象的值。 |
| `get-next-request` | 1 | 检索指定代理管理 MIB 中的下一个对象值。通常用于 MIB 表。 |
| `get-bulk-request` | 1 | 类似于 `get-next-request`，多次检索代理管理 MIB 中的对象值。 |
| `set-request` | 2 | 设置（更改）代理管理 MIB 中指定对象的值。 |
| `get-response` | 3 | 返回管理器请求的结果。 |
| `traps` | 4 | 当代理管理 MIB 中发生特定事件时通知管理器。 |

**PDU 类型值仅限于 0 到 4 之间。*

表 5-4 概述了各种 SNMP 消息类型及其对应的协议数据单元 (PDU) 类型，为理解 SNMP 管理器-代理通信过程中每条消息的用途提供了简明参考。PDU 类型值仅限于 0 到 4 之间。

### 理解 SNMP 的 SMI、MIB 和 OID

在简要定义了 SNMP 中的 SMI、MIB 和 OID 之后，接下来的讨论将涉及安全方法、访问策略以及 Trap 的同步和异步。本节将探讨 SNMP 术语及其在被监控网络中的作用。

*   **结构化管理信息 (SMI)**：作为定义和配置 MIB 的工具，在创建和管理 MIB 标准中扮演着关键角色。
*   **管理信息库 (MIB)**：构成从 SNMP 服务器视角管理的对象集合。它作为一个数据库，包含管理员可以查看或设置的对象。每个对象遵循树状结构，允许管理员根据特定的 MIB 值检查状态或修改代理的值。采用树状结构组织的 ASN.1（抽象语法记法一）作为一种脚本语言，用于描述对象，包括 SNMP 对象。
*   **对象标识符 (OID)**：必须分配 OID 才能生成 MIB。OID 使用类似 IP 地址的表示法，表示为一串唯一且特定的数字序列，作为标识符（主键），用于指定 MIB 中受管理的对象。使用 OID 查找工具可以深入了解 OID。

本概述阐明了 SMI、MIB 和 OID 在 SNMP 监控网络中的作用，为更深入地探讨安全方法、访问策略以及 Trap 同步和异步的细微差别奠定了基础。

### SNMP 访问策略

为了维护 SNMP 的安全性，管理器与代理之间的通信依赖于 SNMP 团体字符串。管理器必须拥有正确的团体字符串才能访问整个网络中的关键设备信息。通常，网络设备供应商在发货时会将默认的公共团体字符串设置为“public”。然而，许多网络管理员会选择修改此字符串，以防止潜在的入侵者获取网络设置信息。SNMP 根据不同的团体字符串提供不同的信息访问级别，包括只读、读写和 Trap 团体字符串。

*   **SNMP 只读团体字符串**：允许其他 SNMP 管理器从代理读取信息。InterMapper 使用只读信息来映射设备。
*   **SNMP 读写团体字符串**：用于通过请求进行通信，此字符串既可以读取也可以更改其他设备的状态或设置。值得注意的是，InterMapper 仅以只读模式运行，不使用读写字符串模式。
*   **SNMP Trap 团体字符串**：代理使用此团体字符串向 InterMapper 发送 SNMP Trap，无论使用何种特定的 SNMP Trap 团体字符串，InterMapper 都会立即接收并存储信息。

理解并管理这些 SNMP 团体字符串可确保网络安全的层次化方法，使管理员能够根据其网络管理需求定制访问级别。



### 使用 SNMP Trap 时的同步与异步通信

以下简要概述了 SNMP 使用的两种 SNMP Trap 方法。通常，当 Trap 消息通过 SNMP 在 SNMP 管理器（服务器）和代理（客户端）之间交换时，SNMP 必须使用同步或异步模式。这两种模式的区别如下：

*   **同步模式**：在此模式下，发送方和接收方使用一个独立于数据的共享参考时钟进行操作。管理器和代理都必须基于此公共信号同步其操作。此模式下的连续数据传输要求发送方和接收方在传输下一组数据之前，完成一次数据的发送或接收。

*   **异步模式**：在此模式下，时间差由接收到的信号时钟决定，数据一次传输一个字符，与发送方的时钟无关。待发送的数据包在前端包含起始位和停止位。在使用异步模式的 SNMP 代理操作中，与 `Get` 请求通信时会交换不同的数据，允许不按时间和顺序进行不规则传输。

当使用 SNMP Trap 时，消息会生成为通用 Trap 或 Inform Trap 消息，并以异步通信方式运行。SNMP 代理单方面传输信息，无需 SNMP 管理器确认，以异步方式运行。相反，当传输的信息需要接收方（即 SNMP 管理器）确认时，SNMP 代理以同步模式运行。

### SNMP 工具与 Python 集成

如表 5-5 所示，市场上有大量的 SNMP/API 系统监控工具。本节快速回顾了这些 SNMP 工具所支持的工具和语言列表。在网络监控领域，各种工具满足开发者的需求，每种工具都有独特的功能。本节回顾了之前提到的支持 Python 集成的工具。Cacti 的核心是 PHP，支持 SNMP 并提供基于 Web 的界面。Python 开发者可以在 Cacti 中使用像 PySNMP 这样的库。Nagios 以可扩展性著称，通过插件支持 SNMP，Python 开发者可以使用像 pynag 这样的库。Zabbix 主要使用 C 语言，支持 SNMP，并为 Python 开发者提供 Zabbix API 用于编写自定义脚本。PRTG Network Monitor 使用 C#，支持 SNMP，Python 开发者可以与 PRTG API 交互。您无需记住表 5-5 中的信息，应将其作为参考。

表 5-5

监控工具与 SNMP 应用开发

| 监控工具 | 后端语言 | 前端语言 | 监控支持 |
| --- | --- | --- | --- |
| **Cacti** | PHP | JavaScript | SNMP, API |
| **Nagios** | C | PHP | SNMP |
| **Zabbix** | C | JavaScript | SNMP, API |
| **PRTG Network Monitor** | C# (.NET) | JavaScript | SNMP, API |
| **Observium** | PHP | JavaScript | SNMP, Syslog |
| **LibreNMS** | PHP | JavaScript | SNMP, API |
| **MRTG (多路由器流量绘图器)** | Perl | PHP (GraphRRD) | SNMP |
| **NetXMS** | C++ | JavaScript | SNMP |
| **Grafana** | Go | TypeScript (JavaScript 的超集) | API |
| **Prometheus** | Go | TypeScript (JavaScript 的超集) | API |
| **Icinga** | PHP, C++ | PHP (Icinga Web 2) | SNMP, API |
| **Checkmk** | Python | 未指定 | SNMP, API |
| **SolarWinds Network Performance Monitor** | 多种（专有） | 未指定 | SNMP, API |

Observium 使用 PHP，依赖 SNMP，Python 开发者可以通过 Python 使用 SNMP 进行交互。LibreNMS 围绕 SNMP 构建，为 Python 开发者提供 LibreNMS API 的访问权限。MRTG 是一个经典的 SNMP 工具，可能不直接涉及 Python，但 Python 可用于辅助脚本编写。NetXMS 使用 C++，支持 SNMP，Python 开发者可以使用脚本或 NetXMS API。Grafana 使用 Go，支持多种数据源。虽然它不以 SNMP 为中心，但 Python 开发者可以使用脚本或应用程序进行集成。Prometheus 使用 Go，支持查询语言。Python 开发者使用导出器实现兼容性。Icinga 支持 SNMP 且可扩展，Python 开发者可以贡献与 SNMP 相关的插件。Checkmk 使用 Python，支持 SNMP，允许 Python 开发者扩展其功能。SolarWinds Network Performance Monitor 尽管使用专有语言，但支持 SNMP。Python 开发者可以使用像 `pysolarwinds` 这样的库进行定制。

## 使用 Python 运行 SNMPv3 查询

利用 Python 进行 SNMPv3 查询涉及使用 Python SNMP 库。首先定义 SNMPv3 参数，包括认证和隐私细节。指定目标设备和上下文，并为所需信息指定对象标识符（OID）。通过 `getCmd` 函数执行 SNMP 请求，检查错误，并展示结果，包括 OID 及其对应的值。通过使用 `pip install pysnmp` 确保存在像 `pysnmp` 这样的 Python 库。根据您的 SNMPv3 凭据和目标设备规格编写脚本，并调整 OID 以检索特定数据。下一节将深入探讨您可用的各种 Python SNMP 库。

### 与 SNMP 相关的 Python 库

为了实现 Python 与其他网络设备通过 SNMP 的无缝通信，安装一个合适的 SNMP 库至关重要。在此背景下，推荐选择 `pysnmp` 模块，它能够熟练地使用 Python 与路由器和交换机进行交互。然而，还有一系列 SNMP Python 模块可供选择，使您能够根据 SNMP 集成的特定需求进行选择。请参考表 5-6，了解各种 Python SNMP 相关模块的深入概述。

表 5-6

Python SNMP 库

| SNMP 包名称 | 特性与下载链接 |
| --- | --- |
| `pysnmp` | 基于 Python 的 SNMP 模块<br>程序执行速度较慢<br>[`https://pypi.org/project/pysnmp/`](https://pypi.org/project/pysnmp/) |
| `python3-netsnmp` | 使用 `net-snmp` 的默认 Python 绑定<br>支持非 Python 风格的接口<br>[`https://pypi.org/project/python3-netsnmp/`](https://pypi.org/project/python3-netsnmp/) |
| `snimpy` | 为 SNMP 查询开发的 Python 工具<br>基于 PySNMP 开发<br>程序执行速度较慢<br>[`https://snimpy.readthedocs.io/en/latest/`](https://snimpy.readthedocs.io/en/latest/) |
| `easysnmp` | 基于 `net-snmp` 开发的库<br>支持 Python 风格的接口和操作<br>程序执行速度快<br>简化的 SNMP 操作接口<br>[`https://easysnmp.readthedocs.io/en/latest/`](https://easysnmp.readthedocs.io/en/latest/)<br>[`https://github.com/easysnmp/easysnmp`](https://github.com/easysnmp/easysnmp) |
| `fastsnmpy` | 使用基于 `net-snmp` 的异步封装器<br>为 SNMPwalk 开发<br>[`https://github.com/ajdvk/fastsnmpy`](https://github.com/ajdvk/fastsnmpy) |

根据您对程序执行速度、接口支持和其他考虑因素的具体需求，选择合适的 SNMP 库。此外，为了获取最新 Python SNMP 库的最新信息，我建议所有读者查阅在线仓库，例如 PyPL（Python 包索引）或 GitHub。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 理解 MIB 和 OID，并直接浏览 OID

SNMP 代理在向 SNMP 管理器共享大量信息方面扮演着至关重要的角色。本节将讨论 MIB 和 OID 之间的关系。如前所述，OID 是一个标识符，用于指定 MIB 中的一个被管理对象。这意味着 OID 是 MIB 的一个组成部分，它使用一个唯一的 ID 来表示每个 MIB。OID 的一个例子是 `1.3.6.1.2.1.1.3.0`；这个 OID 作为一个标识符，包含系统启动后的运行时间信息。每个 SNMP 的这些独特数字序列都可以通过 MIB 库访问，设备供应商通常会在其官方网站上提供这些信息。当设备连接到网络时，系统和网络设备可以通过 SNMP，利用 MIB 和唯一的 OID 有效地通信其系统状态。在接下来的步骤中，将使用一个交互式 Linux 会话在您的 GNS3 实验中对 Cisco CML 路由器和交换机执行 SNMPwalk。随后，您将从互联网上找到可用的 SNMPv2c Python 代码，将其重构以支持 SNMPv3，并在您的实验拓扑中探测设备信息。

### 学习在 Linux 服务器上使用 SNMPwalk

要将您的 Linux 服务器转变为 SNMP 管理器，首先需要安装 SNMP 软件。接下来，根据您的代理使用的 SNMP 版本，设置一个用于身份验证的密码。通常，SNMP 管理器是作为独立服务器安装在 Linux 或 Windows 服务器上的，并安装和使用支持 SNMP API 的程序。著名的 SNMP 服务器程序包括 SolarWinds Network Performance Monitor、Paessler PRTG Network Monitor、Nagios 和 Zabbix。其中许多程序都提供免费的分发版本用于测试。有关这些应用程序的更详细信息，请查阅每个供应商的网站和可用资源。

在接下来的任务中，我将指导您在 Linux 服务器上安装 SNMP 服务器软件，在所有网络设备上配置 SNMPv3，并使用命令行执行虚拟网络设备 MIB 的 OID。首先，按照下一节概述的步骤，在您的 Linux 服务器上安装 SNMP 管理器软件。如果您打算从另一个 SNMP 服务器进行监控，您可以选择安装 SNMP 代理（客户端）软件。在本教程中，使用的 Linux 服务器是 Fedora 服务器，因此请确保您已登录到 `f38s1` 服务器，以便无缝地逐步执行任务。实验拓扑与之前的设置保持一致，需要一台 Fedora 服务器以及所有路由器和交换机都已开机。

### 在 Fedora 上安装和配置 SNMP 服务器

要为您的 Fedora 服务器（`f38s1`，192.168.127.10）配备 SNMP 服务并配置用户身份验证和授权设置，请按照以下步骤操作。直接在您的 `f38s1` 服务器上输入以粗体突出显示的命令。

| **#** | **任务** |
| --- | --- |
| ① | 首先，使用此处显示的命令在 Fedora 服务器上安装 `net-snmp-utils` 和 `net-snmp-devel` 软件包。`net-snmp-utils` 是用于 SNMPwalk 的工具。`[jdoe@f38s1 ~]$` **sudo dnf install -y net-snmp net-snmp-utils net-snmp-devel -y**`[sudo] password for jdoe:` ***************[...为简洁起见省略]*`Complete!` |
| ② | 按照以下简化步骤在您的 Fedora 服务器（`f38s1`，192.168.127.10）上配置 SNMPv3 用户和密码：2-1\. 启用、启动并检查 SNMPd：`[jdoe@f38s1 ~]$` **sudo systemctl enable snmpd**`[jdoe@f38s1 ~]$` **sudo systemctl start snmpd**`[jdoe@f38s1 ~]$` **sudo systemctl status snmpd***[...为简洁起见省略]*2-2\. 停止 `snmpd` 服务，以便在步骤 2-3 中创建您的用户。在此处停止服务很重要。`[jdoe@f38s1 ~]$` **sudo systemctl stop snmpd** `# 重要步骤！`2-3\. 使用交互式方法配置 SNMPv3 用户（`SNMPUser1`），包括身份验证密码（`AUTHPass1`）和加密密码（`PRIVPass1`）。请记住用户 ID 和这两个密码，以备后续步骤使用。**交互式方法**：以交互方式输入密码。`[jdoe@f38s1 ~]$` **sudo net-snmp-create-v3-user SNMPUser1**`Enter authentication pass-phrase:`**AUTHPass1** |
|   | `Enter encryption pass-phrase:``[press return to reuse the authentication pass-phrase]`**PRIVPass1**`adding the following line to /var/lib/net-snmp/snmpd.conf:``createUser SNMPUser1 MD5 "AUTHPass1" AES "PRIVPass1"``adding the following line to /etc/snmp/snmpd.conf:``rwuser SNMPUser1``注意：将 AUTHPass1 和 PRIVPass1 替换为您想要的身份验证和隐私密码。`在步骤 2-3 中，您可以选择使用交互式、手动或命令行方法来配置 SNMPv3 用户和密码。**如果您已经使用了交互式方法，则无需使用以下方法**；此处提供仅供参考。**手动配置**：打开 SNMP 配置文件并直接将用户信息添加到文件中。`[jdoe@f38s1 ~]$` **sudo nano /var/lib/net-snmp/snmpd.conf**`[jdoe@f38s1 ~]$` **sudo nano /etc/snmp/snmpd.conf****命令行方法**：使用命令添加新用户。`[jdoe@f38s1 ~]$` **sudo net-snmp-config --create-snmpv3-user -A AUTHPass1 -X PRIVPass1 -a MD5 -x DES SNMPUser1** |
| ③ | 发出以下命令以重启 SNMP 服务，然后检查 `snmpd` 服务的状态。确保状态显示为 `Active: active (running)`。`[jdoe@f38s1 ~]$` **sudo systemctl start snmpd** `# 重要步骤！``[jdoe@f38s1 ~]$` **sudo systemctl status snmpd** `# 重要步骤！`● `snmpd.service - Simple Network Management Protocol (SNMP) Daemon.``Loaded: loaded (/usr/lib/systemd/system/snmpd.service; enabled; preset: disabled)``Drop-In: /usr/lib/systemd/system/service.d`            └─`10-timeout-abort.conf` |
|   | `Active: active (running) since Fri 2023-11-10 20:50:09 AEDT; 6s ago``Main PID: 1411 (snmpd)``Tasks: 1 (limit: 4632)``Memory: 4.3M``CPU: 58ms``CGroup: /system.slice/snmpd.service`            └─`1411 /usr/sbin/snmpd -LS0-6d -f`*[...为简洁起见省略]* |
| ④ | 使用 `snmpwalk` 命令确认本地服务器上 SNMP 的正常运行。在 Fedora 服务器上，使用在步骤 2-3 中创建的 SNMPUser1 执行 `snmpwalk` 命令。如果输出显示关于您的 Fedora 服务器的大量 MIB 和 OID 信息，则认为任务已完成。`[jdoe@f38s1 ~]$` **snmpwalk -v3 -u SNMPUser1 -l authPriv -a MD5 -A AUTHPass1 -X PRIVPass1 localhost**`SNMPv2-MIB::sysDescr.0 = STRING: Linux` [`f38s1.pynetauto.com`](http://f38s1.pynetauto.com) `6.2.9-300.fc38.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023 x86_64``SNMPv2-MIB::sysObjectID.0 = OID: NET-SNMP-MIB::netSnmpAgentOIDs.10``DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (5433) 0:00:54.33``SNMPv2-MIB::sysContact.0 = STRING: Root <root@localhost> (configure /etc/snmp/snmp.local.conf)``SNMPv2-MIB::sysName.0 = STRING:` [`f38s1.pynetauto.com`](http://f38s1.pynetauto.com)`SNMPv2-MIB::sysLocation.0 = STRING: Unknown (edit /etc/snmp/snmpd.conf)``SNMPv2-MIB::sysORLastChange.0 = Timeticks: (0) 0:00:00.00``SNMPv2-MIB::sysORID.1 = OID: SNMP-FRAMEWORK-MIB::snmpFrameworkMIBCompliance``SNMPv2-MIB::sysORID.2 = OID: SNMP-MPD-MIB::snmpMPDCompliance``SNMPv2-MIB::sysORID.3 = OID: SNMP-USER-BASED-SM-MIB::usmMIBCompliance`*[... 为简洁起见省略]*`SCTP-MIB::sctpRtoInitial.0 = Gauge32: 0 milliseconds``SCTP-MIB::sctpMaxAssocs.0 = INTEGER: 0``SCTP-MIB::sctpValCookieLife.0 = Gauge32: 0 milliseconds``SCTP-MIB::sctpMaxInitRetr.0 = Gauge32: 0` |



`snmpwalk` 命令的输出会显示 SNMP 版本 2 的 MIB（SNMPv2-MIB），因为 SNMPv3 为了兼容性而支持 SNMPv2 MIB。响应中可能包含来自不同 SNMP 版本的 MIB。值得注意的是，尽管存在 SNMPv2 MIB，但 SNMPv3 的用户认证和隐私设置对于 SNMPv3 操作仍然有效，从而确保了安全性。这种兼容性在保持 SNMPv3 安全特性完整性的同时，也实现了互操作性。

干得漂亮！您已成功安装 SNMP 服务器、创建新的 SNMP 用户，并在本地服务器上执行了首次 SNMPwalk。在接下来的步骤中，您将利用这个新配置的工具来监控您的 Cisco 路由器和交换机。

提示

**Linux snmpwalk 命令中选项句柄的概述**

以下简要概述了 Linux `snmpwalk` 命令中使用的选项句柄：

```
snmpwalk -v3 -u SNMPUser1 -l authPriv -a MD5 -A AUTHPass1 -X PRIVPass1 127.0.0.1
-v3: SNMP 版本
-u: SNMP 用户名
-l: 安全级别
-a: 认证方法
-A: 密码短语
```

## 使用 Python 脚本配置 Cisco 路由器和交换机以支持 SNMPv3

以下设置涉及 Cisco 设备上的 SNMP。从 SNMPv2c 过渡到 SNMPv3 需要更深入地理解 SNMP 认证。尽管 SNMPv3 增强了安全性，但由于遗留兼容性问题，SNMPv2c 仍被广泛使用。除非您的网络由支持 SNMPv3 的新设备组成，否则 SNMPv2c 是默认选择。然而，随着网络设备的老化和退役，企业系统和网络监控将倾向于使用 SNMPv3。随着私有云、公有云和混合云的出现，将大部分传统基础设施迁移到软件中，并向最终用户抽象化管理，大多数虚拟化系统和网络设备都与 SNMPv3 兼容。几乎没有理由固守 SNMPv2c。通常，正是现有系统和网络管理员对 SNMPv3 的无知，才使得 SNMPv2c 仍然是许多组织事实上的监控协议。在许多情况下，与 SNMPv3 相关的技术挑战已被克服。出于安全原因并作为最佳实践，本书重点关注 SNMPv3。我们将开发一个对 SNMPv3 友好的 Python 脚本，以简化所有 Cisco 设备上的 SNMP 配置。

要跟随本实验进行操作，您可以使用两个以上的设备，但在此演示中，您将使用全部六个 CML 网络设备（两个路由器和四个交换机）以及您的 SNMP Python 服务器 `f38s1`。第一个实验将使用 `R2` 和四个交换机；稍后您将自行在 `r3` 上配置 SNMP 服务器配置。您还需要将 Fedora 服务器配置为辅助 Python 服务器，并重新审视 SSH 通信以巩固您的知识。如果您没有使用其他设备，请在本实验中将其关闭以节省计算机资源（参见图 5-1）。

![](img/563130_2_En_5_Fig1_HTML.jpg)

一个 VMware 虚拟化网络的图表。它包含网络中存在的设备和服务器，包括用于控制的交换机。给出了网络的 IP 地址。

图 5-1

SNMPv3 实验 – 正在使用的设备

### 排查 Fedora 与 Cisco 设备之间的 SSH 连接问题

与第 3 章的 `paramiko` 和 `netmiko` 实验中遇到的 SSH 连接挑战类似，在尝试从 Fedora 服务器 `f38s1` 连接到网络设备时，预计会出现 SSH 相关问题。在第 3 章中，您完全依赖 Ubuntu Python 服务器与这些设备建立 SSH 连接并管理这些端点。在此示例中，您将深入排查实际出现的问题，有条不紊地处理每个问题。同时，您还将创建测试工具来帮助您进行故障排除。许多学生由于此类问题以及与密钥交换问题和 Linux 操作系统相关系统设置相关的初始复杂性，在使用 Python 作为网络工具时遭遇挫折。**这强调了精通 Linux 操作系统的重要性，因为仅仅拥有网络技能可能不足以将您的视野扩展到网络自动化领域。扎实理解 Linux 的运行方式、特定目录和文件的结构与位置，以及熟练的系统问题解决能力是前提条件**。Linux 为用户提供了相当大的自由度，但这对于习惯于 Windows 系统的用户群体来说有时可能具有挑战性。

正如您在早期章节中学到的，将会遇到一些 SSH 和密钥交换方面的挑战。在继续之前，您必须排查并解决 Fedora Linux 与 Cisco 网络设备之间的这些 SSH 通信问题。是时候将理论付诸实践了。



| **#** | **任务** |
| --- | --- |
| ① | 在你的 Fedora 服务器上，使用 `ssh jdoe@IP_address` 命令评估每台设备的 SSH 登录情况。你可能会遇到类似如下的 SSH 连接错误。分析这些信息后，我发现了两个潜在问题。`port 22: Connection refused` 错误可能表明路由器/交换机本身存在与 RSA 密钥生成相关的 SSH 问题。另一方面，`port 22: no matching key exchange method found` 可能表明 Fedora 服务器上存在与密钥算法和主机密钥算法相关的密钥交换问题，特别是因为该服务器之前从未通过 SSH 连接过任何路由器或交换机。在继续之前，你需要解决这两个问题。`[jdoe@f38s1 ~]$` **mkdir ch5_snmp && cd ch5_snmp****SSH 登录问题 1：**`[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.3**`ssh: connect to host 192.168.127.3 port 22: Connection refused``[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.101**`ssh: connect to host 192.168.127.101 port 22: Connection refused`**SSH 登录问题 2：**`[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.102**`Unable to negotiate with 192.168.127.102 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1``[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.153**`Unable to negotiate with 192.168.127.153 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1``[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.244**`Unable to negotiate with 192.168.127.244 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1`请注意，你的问题可能出在其他设备上，或者由于路由器更换，你可能只在 `R2` 上遇到问题。无论问题是什么，你必须尝试进行故障排除，以便继续完成本章剩余的活动。 |
| ② | 如果未安装 `paramiko` 和 `netmiko` 库，你需要在运行脚本之前安装它们。执行以下指令在 `f38s1` 服务器上安装 `paramiko`。`[jdoe@f38s1 ch5_snmp]$` **pip freeze &#124; grep paramiko**`[jdoe@f38s1 ch5_snmp]$` **sudo dnf update -y** `# 更新包管理器（5-10 分钟）`*[...为简洁起见省略]*`[jdoe@f38s1 ch5_snmp]$` **sudo dnf install python3-pip -y**`# 安装 pip3（1 分钟）``[jdoe@f38s1 ch5_snmp]$` **pip3 --version** `# 检查 pip 版本``pip 22.3.1 from /usr/lib/python3.11/site-packages/pip (python 3.11)``[jdoe@f38s1 ch5_snmp]$` **sudo pip3 install paramiko** `# 安装 paramiko`*[...为简洁起见省略]*`[jdoe@f38s1 ch5_snmp]$` **sudo pip3 install netmiko** `# 安装 netmiko`*[...为简洁起见省略]*`[jdoe@f38s1 ch5_snmp]$` **pip freeze &#124; grep -E 'paramiko&#124;netmiko'** `# 检查已安装版本``netmiko==4.2.0``paramiko==3.3.1``[jdoe@f38s1 ch5_snmp]$` **python**`Python 3.11.6 (main, Oct  3 2023, 00:00:00) [GCC 13.2.1 20230728 (Red Hat 13.2.1-1)] on linux``Type "help", "copyright", "credits" or "license" for more information.``>>>` **import paramiko**`>>>` **import netmiko**`>>>` **exit()**`[jdoe@f38s1 ch5_snmp]$` |
| ③ | 为了帮助解决此问题，你将创建自己的 Python 工具，使用 `paramiko` 库测试 SSH 连接。`[jdoe@f38s1 ch5_snmp]$` **nano test_ssh1.py**`[jdoe@f38s1 ch5_snmp]$` **cat test_ssh1.py**`#测试与单个网络设备的 SSH 连接，仅通过端口 22 测试 SSH 连接。`**import paramiko****from getpass import getpass****def test_ssh_login(hostname, username, password):****    try:****        # 创建一个 SSH 客户端****        ssh_client = paramiko.SSHClient()****        # 自动添加服务器的主机密钥（这不安全，请参阅注释）****        ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())****        # 连接到 SSH 服务器****        ssh_client.connect(hostname, username=username, password=password, timeout=5)****        print(f"SSH 登录到 {hostname} 成功。")****    except paramiko.AuthenticationException:****        print("认证失败。请检查你的用户名和密码。")****    except paramiko.SSHException as e:****        print(f"错误：无法与 {hostname} 建立 SSH 连接。详情：{str(e)}")****    finally:****        # 关闭 SSH 连接****        ssh_client.close()** |
|   | **if __name__ == "__main__":****    # 获取用户输入的 SSH 登录详情****    hostname = input("输入主机名或 IP 地址：")****    username = input("输入用户名：")****    password = getpass("输入密码：")****    # 测试 SSH 登录****    test_ssh_login(hostname, username, password)** |
| ④ | 要继续进行故障排除，请执行 `test_ssh1.py` 脚本以查看错误消息。`jdoe@f38s1 ch5_snmp]$` **python test_ssh1.py**`Enter the hostname or IP address:` **192.168.127.3**`Enter the username:` **jdoe**`Enter the password:`************`Traceback (most recent call last):``File "/home/jdoe/ch5_snmp/test_ssh.py", line 29, in <module>``test_ssh_login(hostname, username, password)``File "/home/jdoe/ch5_snmp/test_ssh.py", line 11, in test_ssh_login``ssh_client.connect(hostname, username=username, password=password, timeout=5)``File "/usr/local/lib/python3.11/site-packages/paramiko/client.py", line 409, in connect``raise NoValidConnectionsError(errors)``paramiko.ssh_exception.NoValidConnectionsError: [Errno None] Unable to connect to port 22 on 192.168.127.3` |
|   | 上述问题并非 Cisco 设备特有；而是源于你的 Fedora 服务器缺少必要的 SSH 密钥交换配置。**正如你在第** **3****章的** **paramiko** **实验中所学，成功的 SSH 密钥交换需要正确的配置，这是 Python 脚本与** **paramiko** **或** **netmiko** **等库无缝协作的先决条件。** 同样的原则也适用于 Fedora 服务器；你必须预先配置这些设置，以启用与网络设备的 SSH 功能。鉴于许多网络和安全设备运行的操作系统可能不支持最新的 Python，命令执行在支持 Python 的服务器上进行。客户端节点不支持 Python，并且在许多情况下缺少对 Python 3.6.5+ 的支持。这与 Ansible 在其网络模块中使用的方法一致，你将在后面的 Ansible 实验中详细探讨这个主题。现在，你可以通过添加 `~/.ssh/config` 文件来排查并解决这些 SSH 连接问题，这直接借鉴了第 3 章 `paramiko` SSH 实验中的内容。`[jdoe@f38s1 ch5_snmp]$` **sudo ls ~/.ssh/config**`[sudo] password for jdoe:` *************`ls: cannot access '/home/jdoe/.ssh/config': No such file or directory``[jdoe@f38s1 ch5_snmp]$` **sudo nano ~/.ssh/config**`[jdoe@f38s1 ch5_snmp]$` **sudo cat ~/.ssh/config****Host *****    KexAlgorithms +diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1****    HostkeyAlgorithms +ssh-rsa**此更改现在应能解决所有网络设备遇到的第一个问题。接下来，你将查看第二个问题并进行故障排除。 |
| ⑤ | 当前问题源于一个疏忽：我在上一个实验中更换 `R2` 后，忘记生成加密密钥。尽管你成功更换了设备并将其重新集成到网络中，但未能重新生成 SSH 连接所需的 RSA 密钥。你可以通过在受影响的设备上重新创建密钥来纠正此问题。此外，值得注意的是，你将把 SSH 版本从 1.99 过渡到版本 2，我将在本节末尾解释这两个版本之间的区别。`[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.3**`ssh: connect to host 192.168.127.3 port 22: Connection refused``R2#`**show ip ssh**`SSH Disabled - version 1.99 # 阅读本实践末尾关于 v1.99 与 v2.0 的比较``Authentication methods:publickey,keyboard-interactive,password``Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa``Hostkey Algorithms:x509v3-ssh-rsa,ssh-rsa``Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr``MAC Algorithms:hmac-sha2-256,hmac-sha2-512,hmac-sha1,hmac-sha1-96``KEX Algorithms:diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1``Authentication timeout: 120 secs; Authentication retries: 3``Minimum expected Diffie Hellman key size : 2048 bits``IOS Keys in SECSH format(ssh-rsa, base64 encoded):NONE``R2(config)#`**crypto key generate rsa**`The name for the keys will be: R2.pynetauto.local``Choose the size of the key modulus in the range of 360 to 4096 for your``General Purpose Keys. Choosing a key modulus greater than 512 may take``a few minutes.``How many bits in the modulus [512]:` **2048**`% Generating 2048 bit RSA keys, keys will be non-exportable...``[OK] (elapsed time was 10 seconds)` |
|   | `Nov 11 03:45:04.095: %SSH-5-ENABLED: SSH 1.99 has been enabled``R2(config)#`**ip ssh version 2**`R2#`**show ip ssh**`SSH Enabled - version 2.0 # 阅读本实践末尾关于 v1.99 与 v2.0 的比较``Authentication methods:publickey,keyboard-interactive,password``Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa``Hostkey Algorithms:x509v3-ssh-rsa,ssh-rsa``Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr``MAC Algorithms:hmac-sha2-256,hmac-sha2-512,hmac-sha1,hmac-sha1-96``KEX Algorithms:diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1``Authentication timeout: 120 secs; Authentication retries: 3``Minimum expected Diffie Hellman key size : 2048 bits``IOS Keys in SECSH format(ssh-rsa, base64 encoded): R2.pynetauto.local``ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC2xdfPWbyrl6chwwe5PFpCfzROIH+lF+0yZMuvWW2E``/tXBSlFh/owjyHCVW05/luM5QsIvIjvYi+At+KnhvMNz/1CzsM37KkBDsVoFiXHeq9xJBOtNLm+0mOMj``HOGOBYFoC8cvErEAox+q1UryB7R72RstaUvPu+aKuV1GzCHR48OwhLXXSco1pWo+8hn7Ml76OQRY5bDa``rfPWVHAo1GnPI4OdGR07UpY5p1sVhfPwkux/TOiQ/R/3iyrb9T48m6SalbhdONisVTm40X008NtzZsBm``2ZWFzN65Y9YWDic199Smv8QLOjhQf+iwCPG47OOnB7hSGsmHZFZ39H6pjVJV``再次运行 test_ssh1.py 脚本以在 R2 上进行验证。``[jdoe@f38s1 ch5_snmp]$` **python test_ssh1.py**`Enter the hostname or IP address:` **192.168.127.3**`Enter the username:` **jdoe**`Enter the password:` *************`SSH login to 192.168.127.3 successful.` |
| ⑥ | 以同样的方式，修复 `SW2` 上的问题。`[jdoe@f38s1 ch5_snmp]$` **ssh jdoe@192.168.127.101**`ssh: connect to host 192.168.127.101 port 22: Connection refused``SW1#`**show ip ssh**`SSH Disabled - version 1.99``%Please create RSA keys to enable SSH (and of atleast 768 bits for SSH v2).``Authentication methods:publickey,keyboard-interactive,password``Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr,aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc``MAC Algorithms:hmac-sha1,hmac-sha1-96``Authentication timeout: 120 secs; Authentication retries: 3``Minimum expected Diffie Hellman key size : 1024 bits``IOS Keys in SECSH format(ssh-rsa, base64 encoded): NONE``SW1#`**conf t**`Enter configuration commands, one per line.  End with CNTL/Z.``SW1(config)#`**crypto key generate rsa**`The name for the keys will be: SW1.pynetauto.local``Choose the size of the key modulus in the range of 360 to 4096 for your``General Purpose Keys. Choosing a key modulus greater than 512 may take``a few minutes.``How many bits in the modulus [512]:` **2048**`% Generating 2048 bit RSA keys, keys will be non-exportable...``[OK] (elapsed time was 4 seconds)``*Nov 11 03:36:44.700: %SSH-5-ENABLED: SSH 1.99 has been enabled``SW1(config)#`**ip ssh version 2**`SW1(config)#exit` |
|   | `SW1#`**show ip ssh**`SSH Enabled - version 2.0``Authentication methods``:publickey,keyboard-interactive,password``Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr,aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc``MAC Algorithms:hmac-sha1,hmac-sha1-96``Authentication timeout: 120 secs; Authentication retries: 3``Minimum expected Diffie Hellman key size : 1024 bits``IOS Keys in SECSH format(ssh-rsa, base64 encoded): SW1.pynetauto.local``ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDFfu9BVkfX8724Rqo+N7DjA9XwRFJs7q3nA+muJ9ti``p3dnerOLKf4TnveDAgwk1pCUDnSscS4qRWRxOaIxG6KwTDV2SLiCvzDA4Pby+wc4g7+p+ZKzZXY/BdUe``zGyqo6e/aCgHezTHTGZ6XhKmhNH8pS0Vlu1lnmJPSftRKhsxxYUVDXWylZvnF7Xk5nXsCRf9s9fgV18s``HAE3kngFh5J/ouPrf268gVHmxxo+VEUlQE6DyNXCmkYqle7dxWYVeRnIX7LF0kxw75SjXTw2L9mB9pwq``XuIki1L/XywD+zR9AUn2M/+cj8N0Ha84rT051jvlAwalPJkR21EsE4PgOET5``使用 test_ssh2.py 验证 SW1 上的 SSH 登录。``[jdoe@f38s1 ch5_snmp]$ python test_ssh2.py``Enter the hostname or IP address:` **192.168.127.101**`Enter the username:` **jdoe**`Enter the password:` *************`SSH login to 192.168.127.101 successful.` |
| ⑦ | 要检查所有设备上的 SSH 连接，请修改 `test_ssh1.py` 并创建另一个名为 `test_ssh3.py` 的文件。这个新脚本将从名为 `ip_addresses.txt` 的外部文件中读取所有 IP，并一次性测试 SSH 登录。它还将运行一个最简单的 Cisco show 命令 `show clock`。如果你从所有设备获取到时间，这意味着你的 Fedora 服务器和 Cisco 设备之间的 SSH 连接正常工作。`[jdoe@f38s1 ch5_snmp]$` **nano test_ssh3.py**`[jdoe@f38s1 ch5_snmp]$` **cat test_ssh3.py**`# 从 'ip_addresses.txt' 文件读取 IP 并测试多个设备的 SSH 连接。``# 运行 'show clock' 并使用行分隔符输出。`**import paramiko****from getpass import getpass****def test_ssh_login(hostname, username, password):****    try:**`# 创建一个 SSH 客户端`**        ssh_client = paramiko.SSHClient()**`# 自动添加服务器的主机密钥（这不安全，请参阅注释）`**        ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())**`# 连接到 SSH 服务器`**        ssh_client.connect(hostname, username=username, password=password, timeout=5)****        print(f"SSH 登录到 {hostname} 成功。")**`# 运行 'show clock' 命令`**        stdin, stdout, stderr = ssh_client.exec_command("show clock")****        output = stdout.read().decode("utf-8")** |
|   | `# 打印时间和主机名`**        print(f"\n{hostname} 上的时间：\n{output}")****        print("-"*79)****    except paramiko.AuthenticationException:****        print("认证失败。请检查你的用户名和密码。")****    except paramiko.SSHException as e:****        print(f"错误：无法与 {hostname} 建立 SSH 连接。详情：{str(e)}")****    finally:**`# 关闭 SSH 连接`**        ssh_client.close()****if __name__ == "__main__":**`# 从文件读取 IP 地址`**    file_path = 'ip_addresses.txt'****    try:****        with open(file_path, 'r') as file:****        ip_addresses = file.read().splitlines()****        except FileNotFoundError:****        print(f"错误：未找到文件 '{file_path}'。")****    exit()**`# 获取用户输入的 SSH 登录详情`**    username = input("输入用户名：")****    password = getpass("输入密码：")**`# 遍历 IP 地址并测试 SSH 登录`**    for ip in ip_addresses:****        test_ssh_login(ip, username, password)** |
| ⑧ | 确认 `ip_addresses.txt` 文件中的 IP 地址，执行新的 SSH 脚本，并确认所有五台设备的 SSH 登录均正常工作。`[jdoe@f38s1 ch5_snmp]$` **cat ip_addresses.txt**`192.168.127.3``192.168.127.101``192.168.127.102``192.168.127.153``192.168.127.244``[jdoe@f38s1 ch5_snmp]$` **python test_ssh3.py**`Enter the username:` **jdoe**`Enter the password:` ************`SSH login to 192.168.127.3 successful.``Time on 192.168.127.3:``14:27:42.490 AEST Sat Nov 11 2023``--------------------------------------------------------------------`*[...为简洁起见省略]*`--------------------------------------------------------------------``SSH login to 192.168.127.244 successful.``Time on 192.168.127.244:``*04:07:41.516 UTC Sat Nov 11 2023``--------------------------------------------------------------------` |



干得漂亮！如果你已经读到这里，那么你的 Fedora 服务器（作为 SNMP 服务器）现在已具备通过 SSH 连接，使用 Python 脚本控制 Cisco 网络设备的能力。

拓展你的知识

**安全过渡：主要企业网络设备供应商的 SSH 1.99 与 SSH 2.0 共存策略**

领先的企业网络设备供应商——例如 Cisco、Juniper、Arista、Hewlett Packard Enterprise (HPE)、Dell EMC、Extreme Networks、Brocade（现为 Broadcom 旗下）、华为、Fortinet 和 Palo Alto Networks——均提供对 SSH 1.99 和 SSH 2.0 的支持。这为具有不同安全需求和基础设施配置的用户提供了灵活性。以 Cisco 为例，支持 SSH 1.99 版本的设备通常配置为与仍依赖 SSH 1.x 版本的旧系统或网络保持兼容，从而为尚未完全迁移到 SSH 2.0 的组织提供更平滑的过渡。虽然由于继承了 SSH 1 版本的漏洞，SSH 1.99 可能被认为安全性较低，但 Cisco 设备对其的支持有助于在过渡阶段实现互操作性。相比之下，SSH 2.0 是更受青睐且更安全的选择。这种情况也延伸到了其他尚未将所有旧平台迁移至仅支持 SSH 2.0 版本的主要企业网络供应商。因此，同时支持 SSH 1.99 和 SSH 2.0 的趋势可能会持续很长一段时间。支持 SSH 2.0 的企业路由器和交换机实现了高级安全特性、强大的加密算法和改进的密钥交换机制。SSH 2.0 常用于优先考虑安全性的现代网络环境。建议组织将企业设备配置为使用 SSH 2.0，以受益于这些增强的安全措施。在实践中，管理员可以通过设备的命令行界面 (CLI) 或图形用户界面 (GUI) 配置 SSH 版本，使其符合组织的安全策略并适应不断发展的标准。企业网络设备中两种 SSH 版本的共存，突显了 Cisco 致力于为多样化的网络需求提供多功能解决方案的承诺。表 5-7 对 SSH 协议版本及其特性进行了快速比较。

表 5-7

SSH 协议版本与安全特性的演进

| 安全特性 | SSH 1.0 | SSH 1.5 | SSH 1.99 | SSH 2.0 |
| --- | --- | --- | --- | --- |
| **版本/设计** | 初始版本 | 中间版本 | 过渡阶段 | 更安全、更完善的版本 |
| **兼容性** | 不适用 | 不适用 | 支持 SSH 1 和 SSH 2。兼容性的中间步骤 | 不与 SSH 1.x 直接向后兼容 |
| **密钥交换** | 使用较弱的密钥交换 | 从 SSH 1.0 改进而来 | 依赖较弱的协议 | 引入改进的密钥交换协议（例如 Diffie-Hellman） |
| **加密** | 使用安全性较低的算法 | 从 SSH 1.0 改进而来 | 依赖安全性较低的算法 | 使用更强的加密技术（例如 AES） |
| **漏洞** | 存在漏洞 | 解决了一些漏洞 | 继承了 SSH 1 的漏洞 | 解决了 SSH 1 中发现的安全漏洞 |
| **实现** | 不适用 | 不适用 | 支持 SSH 1 和 SSH 2 | 许多系统使用 SSH 2.0，并支持两种协议 |
| **迁移** | 不适用 | 促进更平滑的过渡 | 促进更平滑的过渡 | 在现代系统中显著使用 |

### 在 Cisco 设备上配置 SNMP 代理（engineID、group 和 user）

导航到 `R2` 开始本实验。每个 SNMP 代理独立管理其系统信息，这些信息将成为 SNMPv3 消息的一部分。对于像 Cisco 路由器和交换机这样的 SNMP 代理设备，建议在配置 SNMPv3 之前建立不同的 SNMP 引擎 ID。如果在设置过程中没有明确定义 SNMP 引擎 ID，则会使用企业编号和默认 MAC 地址的组合生成一个唯一的 ID。为了在 Cisco 设备上正确配置 SNMPv3，请遵循推荐的方法，该方法涉及三条 `snmp-server` 命令。



| **#** | **任务** |
| --- | --- |
| ① | 在此，您将手动配置 `R2` 的 SNMP 服务器相关配置，以便了解如何在 Cisco 设备上配置 SNMPv3。之后，您将编写 Python 脚本，在所有四台 Cisco 交换机上自动完成此任务。1-1\. 引擎 ID 配置命令示例如下：`R2(config)#` **snmp-server engineID local 1921681273**1-2\. SNMP 组名配置命令如下所示。本例中 `GROUP1` 是 SNMP 组名。此命令将创建一个名为 `GROUP1` 且使用私有密码的 SNMPv3 组。`R2(config)#` **snmp-server group GROUP1 v3 priv**1-3\. 使用与管理端 SNMP 用户凭据相同的信息，通过以下命令在 Cisco 设备上配置 SNMP 用户：`R2(config)#` **snmp-server user SNMPUser1 GROUP1 v3 auth sha AUTHPass1 priv aes 128 PRIVPass1**`*Nov 11 01:29:01.672: Configuring snmpv3 USM user, persisting snmpEngineBoots. Please Wait...`您可以使用 `show snmp user` 命令检查 Cisco 设备上的 SNMP 用户信息。下一步，将基于上述命令编写一个 Python 脚本，一次性为所有设备添加此配置。`R2#`**show snmp user**`User name: SNMPUser1``Engine ID: 1921681273``storage-type: nonvolatile        active``Authentication Protocol: SHA``Privacy Protocol: AES128``Group-name: GROUP1` |
| ② | 您可以通过在 Fedora 服务器上安装 `fping` 来增强网络测试能力，只需一条命令即可测试多个连接。不过，为了给本实验增加一些趣味性，您将使用之前创建的 `ping` 扫描工具（来自第 4 章）作为通信前的检查工具。执行以下命令复制文件，然后将 `ping_sweep1.py` 脚本重命名为 `precheck_tool.py`。创建此模块至关重要，因为稍后您将对其进行修改以集成到应用程序中，并将其用作自定义模块。`[jdoe@f38s1 ~]$` **cd ch5_snmp**`[jdoe@f38s1 ch5_snmp]$` **ls ../ch4_ping_sweeper**`cron.log  ip_addresses.txt  ping_sweep1.py``[jdoe@f38s1 ch5_snmp]$` **cp ../ch4_ping_sweeper/ping_sweep1.py ./precheck_tool.py**`[jdoe@f38s1 ch5_snmp]$` **cp ../ch4_ping_sweeper/ip_addresses.txt ./ip_addresses.txt**`[jdoe@f38s1 ch5_snmp]$` **nano ip_addresses.txt**`[jdoe@f38s1 ch5_snmp]$` **cat ip_addresses.txt**`#192.168.127.3 # 已排除，因为 SNMP 配置已在步骤 ① 中完成`192.168.127.101``192.168.127.102`**192.168.127.153****192.168.127.244**`[jdoe@f38s1 ch5_snmp]$` **ls**`ip_addresses.txt  precheck_tool.py`此任务完成后，您应该在 `/home/jdoe/ch5_snmp` 目录下拥有两个文件。`ip_addresses.txt` 文件应包含拓扑中所有 CML 路由器和交换机的 IP 地址。 |
| ③ | 使用 nano 文本编辑器打开并修改 `precheck_tool.py`。将脚本的主体部分重构为一个函数，使其可以作为模块从另一个 Python 脚本中调用。对文件进行以下修改：`[jdoe@f38s1 ch5_snmp]$` **nano precheck_tool.py****#!/usr/bin/python3****import os****def precheck_ping(ip):****    response = os.system('ping -c 3 ' + ip)****    if response == 0:****        print(f"{ip} is reachable.")****    else:****        print(f"{ip} is either offline or ICMP is filtered. Continuing...")****        # exit()**`# 如果想退出应用程序，请移除 '#'`**print("-" * 80)****file_path = 'ip_addresses.txt'** `# 从文件中读取 IP 地址`**try:****    with open(file_path, 'r') as file:****        ip_addresses = file.read().splitlines()****except FileNotFoundError:****    print(f"Error: File '{file_path}' not found.")****    exit()****for ip in ip_addresses:** `# 对每个 IP 地址执行 ICMP ping 预检查`**precheck_ping(ip)** |
|   | 当满足 `else` 条件时，例如 192.168.127.133 (R1) 不可达，程序将继续运行，直到处理完最后一个 IP 地址。`[jdoe@f38s1 ch5_snmp]$` **python precheck_tool.py***[...为简洁起见省略]*`------------------------------------------------------------------``PING 192.168.127.133 (192.168.127.133) 56(84) bytes of data.``From 192.168.127.10 icmp_seq=1 Destination Host Unreachable``From 192.168.127.10 icmp_seq=2 Destination Host Unreachable``From 192.168.127.10 icmp_seq=3 Destination Host Unreachable``--- 192.168.127.133 ping statistics ---``3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2056ms``pipe 3``192.168.127.133 is either offline or ICMP is filtered. Continuing...``------------------------------------------------------------------`*[...为简洁起见省略]*`PING 192.168.127.244 (192.168.127.244) 56(84) bytes of data.``64 bytes from 192.168.127.244: icmp_seq=1 ttl=255 time=16.7 ms``64 bytes from 192.168.127.244: icmp_seq=2 ttl=255 time=14.2 ms``64 bytes from 192.168.127.244: icmp_seq=3 ttl=255 time=31.9 ms``--- 192.168.127.244 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2003ms``rtt min/avg/max/mdev = 14.154/20.926/31.947/7.860 ms``192.168.127.244 is reachable.``------------------------------------------------------------------` |
| ④ | 现在，您将继续创建一个 Cisco 设备 SNMP 代理配置脚本，命名为 `snmp_config.py`。此 `netmiko` 应用程序将在四台交换机上配置与步骤 ① 中相同的配置。遵循最佳实践，您将使用每台设备的 IP 地址来指定 SNMP 引擎 ID。脚本将移除 IP 地址中的点，并将得到的整数用作设备的 SNMP 引擎 ID。`[jdoe@f38s1 ch5_snmp]$` **nano snmp_config.py**`[jdoe@f38s1 ch5_snmp]$` **cat snmp_config.py****#!/usr/bin/python3****import time****from getpass import getpass****from netmiko import ConnectHandler****from precheck_tool import precheck_ping****def configure_snmp(device, eng_id):****    print(f"Now connecting to {device['ip']}")****    try:**`# 使用 Netmiko 建立 SSH 连接`**        with ConnectHandler(**device) as ssh_conn:****            print(f"Successful connection to {device['ip']}\n")**`# 添加 SNMP 配置`**            print(f"Adding SNMP configuration to {device['ip']}")****            output = ssh_conn.send_config_set([****                "show clock",****                "configure terminal",****                "snmp-server engineID local " + eng_id,****                "snmp-server group GROUP1 v3 priv",****                "snmp-server user SNMPUser1 GROUP1 v3 auth sha AUTHPass1 priv aes 128 PRIVPass1",****                "do write",****                "exit"****            ])** |
|   | **            time.sleep(2)****            # 打印输出****            print()****            time.sleep(2)****            print(output)****            print(f"Successfully configured {device['ip']} & Disconnecting.")****            print("-" * 80)****    except Exception as e:****        print(f"Error: Unable to establish SSH connection to {device['ip']}. Details: {str(e)}")****        print("-" * 80)**`# 从文件中读取 IP 地址`**file_path = '/home/jdoe/ch5_snmp/ip_addresses.txt'****try:****    with open(file_path, 'r') as file:****        ip_addresses = file.read().splitlines()****except FileNotFoundError:****    print(f"Error: File '{file_path}' not found.")****    exit()**`# 对每个 IP 地址执行 ICMP ping 预检查`**for ip in ip_addresses:****    precheck_ping(ip)**`# 获取登录凭据`**username = input("Enter username: ")****password = getpass("Enter password: ")** |
|   | `# 为 Netmiko 定义通用设备参数`**device_params = {****    'device_type': 'cisco_ios',****    'username': username,****    'password': password,****}**`# 对每个 IP 地址执行 SNMP 配置`**for ip in ip_addresses:****    eng_id = ip.replace(".", "")**  `# 移除 IP 地址中的点，并将其用作 SNMP 引擎 ID`**    device_params['ip'] = ip****    configure_snmp(device_params, eng_id)****print("All tasks were completed successfully. Bye!")** |
| ⑤ | 您应该看到脚本的最后一行代码（位于主脚本的 `for` 循环之外）表明配置成功。运行 `snmp_config.py` 并在所有设备上配置 SNMP 组设置。脚本将首先使用 ICMP 检查网络连接。如果任何设备不可达，应用程序将退出。如果所有设备都在网络上，脚本将运行并在所有设备上完成 SNMP 配置。`[jdoe@f38s1 ch5_snmp]$` **cat ip_addresses.txt**`192.168.127.101``192.168.127.102``192.168.127.153``192.168.127.244``[jdoe@f38s1 ch5_snmp]$` **python snmp_config.py**`PING 192.168.127.101 (192.168.127.101) 56(84) bytes of data.``64 bytes from 192.168.127.101: icmp_seq=1 ttl=255 time=12.0 ms``64 bytes from 192.168.127.101: icmp_seq=2 ttl=255 time=20.1 ms``64 bytes from 192.168.127.101: icmp_seq=3 ttl=255 time=8.64 ms` |
|   | `--- 192.168.127.101 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2004ms``rtt min/avg/max/mdev = 8.641/13.561/20.059/4.793 ms``192.168.127.101 is reachable.``------------------------------------------------------------------`*[...为简洁起见省略]*`------------------------------------------------------------------``Now logging into 192.168.127.244``Successful connection to 192.168.127.244``Now completing the following tasks:``******************************************************************``* IOSv is strictly limited to use for evaluation, demonstration and IOS  *``* education. IOSv is provided as-is and is not supported by Cisco's *``* Technical Advisory Center. Any use or disclosure, in whole or in part, *``* of the IOSv Software or Documentation to any third party for any   *``* purposes is expressly prohibited except as otherwise authorized by *``* Cisco in writing.                                              *``******************************************************************``SW4#show clock``*11:11:19.276 UTC Sat Nov 11 2023``SW4#configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``SW4(config)#snmp-server engineID local 192168127244``SW4(config)#snmp-server group GROUP1 v3 priv``SW4(config)#$User1 GROUP1 v3 auth sha AUTHPass1 priv aes 128 PRIVPass1``SW4(config)#do write``Building configuration...``Successfully configured 192.168.127.244 & Disconnecting.``------------------------------------------------------------------``All tasks were completed successfully. Bye!` |
| ⑥ | 在 SNMP 配置成功运行后，登录每台设备以确认 SNMP 相关配置。下面显示了 SW4 的配置示例，但所有其他设备都应具有 SNMP 用户和组配置。`SW1#`**show snmp user**`User name: SNMPUser1``Engine ID: 192168127101``storage-type: nonvolatile        active``Authentication Protocol: SHA``Privacy Protocol: AES128``Group-name: GROUP1`*[...为简洁起见省略]*`SW4#`**show snmp user**`User name: SNMPUser1``Engine ID: 192168183244``storage-type: nonvolatile        active``Authentication Protocol: SHA``Privacy Protocol: AES128``Group-name: GROUP1``SW4#show run | in snmp``snmp-server engineID local 192168183244``snmp-server group GROUP1 v3 priv` |
| ⑦ | 现在启动 `r3` 并运行相同的脚本，使其具有与其他设备相同的 SNMP 服务器配置。对于 `R1`，由于该设备型号较老，不支持相同级别的 AES（高级加密标准），因此您无需在 `R1` 上配置 SNMPv3。`[jdoe@f38s1 ch5_snmp]$` **python test_ssh3.py**`Enter the username: jdoe``Enter the password:``SSH login to 192.168.127.4 successful.``Time on 192.168.127.4:``*21:31:05.875 AEST Sat Nov 11 2023``------------------------------------------------------------------``[jdoe@f38s1 ch5_snmp]$` **cat ip_addresses.txt**`192.168.127.4``[jdoe@f38s1 ch5_snmp]$ python snmp_config.py``PING 192.168.127.4 (192.168.127.4) 56(84) bytes of data.``64 bytes from 192.168.127.4: icmp_seq=1 ttl=255 time=30.8 ms``64 bytes from 192.168.127.4: icmp_seq=2 ttl=255 time=12.3 ms``64 bytes from 192.168.127.4: icmp_seq=3 ttl=255 time=28.4 ms``--- 192.168.127.4 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2004ms``rtt min/avg/max/mdev = 12.294/23.837/30.849/8.224 ms``192.168.127.4 is reachable.``------------------------------------------------------------------``Enter username: jdoe``Enter password:``Now logging into 192.168.127.4``Successful connection to 192.168.127.4``Now completing the following tasks:` |
|   | `******************************************************************``* IOSv is strictly limited to use for evaluation, demonstration and IOS  *``* education. IOSv is provided as-is and is not supported by Cisco's *``* Technical Advisory Center. Any use or disclosure, in whole or in part, *``* of the IOSv Software or Documentation to any third party for any *``* purposes is expressly prohibited except as otherwise authorized by     *``* Cisco in writing.                                              *``*****************************************************************``R2#show clock``21:27:08.072 AEST Sat Nov 11 2023``R2#configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``R2(config)#snmp-server engineID local 1921681274``R2(config)#snmp-server group GROUP1 v3 priv``R2(config)#$User1 GROUP1 v3 auth sha AUTHPass1 priv aes 128 PRIVPass1``R2(config)#do write``Building configuration...``Successfully configured 192.168.127.4 & Disconnecting.``------------------------------------------------------------------``All tasks were completed successfully. Bye!` |
| ⑧ | 当您登录并检查 `r3` 的 SNMP 用户信息时，应该会看到引擎 ID 以及安全 SNMP 通信所需的所有其他身份验证信息。`r3#`**show snmp user**`User name: SNMPUser1``Engine ID: 1921681274``storage-type: nonvolatile        active``Authentication Protocol: SHA``Privacy Protocol: AES128``Group-name: GROUP1` |
| ⑨ | 现在，快速将 `test_ssh3.py` 中的 `show clock` 命令更新为 `write memory`，并将复制后的版本重命名为 `save_all.py`。然后运行 `save_all.py` 以保存所有设备上的当前运行配置。`[jdoe@f38s1 ch5_snmp]$` **cp test_ssh3.py save_all.py**`[jdoe@f38s1 ch5_snmp]$` **nano save_all.py**`[jdoe@f38s1 ch5_snmp]$` **python save_all.py**`Enter the username:` **jdoe**`Enter the password:` ************`SSH login to 192.168.127.3 successful.``Time on 192.168.127.3:``Building configuration...``[OK]``------------------------------------------------------------------`*[...为简洁起见省略]*`------------------------------------------------------------------``SSH login to 192.168.127.244 successful.``Time on 192.168.127.244:``Building configuration...``Compressed configuration from 3915 bytes to 1865 bytes[OK]``------------------------------------------------------------------` |



您的 Cisco 设备现已准备就绪，可与您的 SNMP 服务器 `f38s1` 进行 SNMP 通信。

### 在 Linux 服务器上执行 SNMPwalk

在投入大量精力进行前期准备之后，您现在已准备好从指定的 SNMP 服务器 `f38s1` 执行 SNMP 命令。您将直接在 SNMP 服务器的控制台上输入 SNMPv3 命令，启动一次 SNMPwalk。此练习具有巨大的学习潜力，因此务必以全新的视角来对待。请确保在您的实验环境中执行这些命令，以最大化所获得的见解。一图胜千言，直观的图像能传达远超文字的信息。



| **#** | **任务** |
| --- | --- |
| ① | Fedora 服务器使用以下 `snmpwalk` 命令，通过 SNMP 检索 R2 的 vIOS MIB 所使用的 OID 信息。如果使用此命令，将加载 R2 使用的所有 OID 信息，如下所示：`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3**`SNMPv2-MIB::sysDescr.0 = STRING: Cisco IOS Software, IOSv Software (VIOS-ADVENTERPRISEK9-M), Version 15.7(3)M3, RELEASE SOFTWARE (fc2)``Technical Support:` [`http://www.cisco.com/techsupport`](http://www.cisco.com/techsupport)`Copyright (c) 1986-2018 by Cisco Systems, Inc.``Compiled Wed 01-Aug-18 16:45 by prod_rel_team``SNMPv2-MIB::sysObjectID.0 = OID: SNMPv2-SMI::enterprises.9.1.1041``DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (899951) 2:29:59.51``SNMPv2-MIB::sysContact.0 = STRING:``SNMPv2-MIB::sysName.0 = STRING: R2.pynetauto.local``SNMPv2-MIB::sysLocation.0 = STRING:``SNMPv2-MIB::sysServices.0 = INTEGER: 78``SNMPv2-MIB::sysORLastChange.0 = Timeticks: (0) 0:00:00.00``SNMPv2-MIB::sysORID.1 = OID: SNMPv2-SMI::enterprises.9.7.129` |
|   | *[...为简洁起见省略]*`SNMPv2-SMI::mib-2.197.1.3.2.1.2.39924 = Counter32: 150``SNMPv2-SMI::mib-2.197.1.3.2.1.3.39924 = Counter32: 0``SNMPv2-SMI::mib-2.207.1.2.1.0 = Counter64: 0``SNMPv2-SMI::mib-2.207.1.2.2.0 = Counter64: 0``SNMPv2-SMI::mib-2.207.1.2.3.0 = Counter64: 0``SNMPv2-SMI::mib-2.207.1.2.4.0 = Timeticks: (0) 0:00:00.00``[jdoe@f38s1 ch5_snmp]$` |
| ② | 如果你在其他设备上运行相同的命令，也应该能看到每台设备的所有 MIB 信息。相同类型的设备会使用相同的 MIB。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.4**`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.101**`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.102**`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.153**`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.244** |
| ③ | 练习使用 `snmpwalk` 或 `snmpget` 命令检索 `SW1` 的系统信息。1.3.6.1.2.1.1.3.0 (`sysUpTime.0`) 是一个 OID，表示系统启动的时间。你可以使用 `snmpget` 命令从 SNMP 管理器检索并检查发往 SNMP 代理的信息。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.101 sysUpTime.0**`DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (852361) 2:22:03.61`SNMP 代理 `SW1` 告诉你，自系统重启以来的运行时间为 2 小时 22 分 3 秒。 |
| ④ | 使用 1.3.6.1.2.1.1.5.0 (`sysName.0` 或 `sysName`) 检查路由器或交换机的名称。如你所见，你可以使用 OID 编号或唯一名称。它们都返回相同的值——在本例中，是 `R2` 的完全限定域名。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 sysName.0**`SNMPv2-MIB::sysName.0 = STRING: R2.pynetauto.local``[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 sysName**`SNMPv2-MIB::sysName.0 = STRING: R2.pynetauto.local``[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.2.1.1.5.0**`SNMPv2-MIB::sysName.0 = STRING: R2.pynetauto.local` |
| ⑤ | 如果你使用 1.3.6.1.2.1.2.2.1.7 (`ifAdminStatus.1`)，可以检查接口的设置状态。此信息确认管理员已激活该接口。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.2.1.2.2.1.7**`IF-MIB::ifAdminStatus.1 = INTEGER: up(1)``IF-MIB::ifAdminStatus.2 = INTEGER: down(2)``IF-MIB::ifAdminStatus.3 = INTEGER: down(2)``IF-MIB::ifAdminStatus.4 = INTEGER: down(2)``IF-MIB::ifAdminStatus.5 = INTEGER: up(1)``IF-MIB::ifAdminStatus.6 = INTEGER: up(1)``IF-MIB::ifAdminStatus.7 = INTEGER: up(1)``[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 ifAdminStatus**`IF-MIB::ifAdminStatus.1 = INTEGER: up(1)``IF-MIB::ifAdminStatus.2 = INTEGER: down(2)``IF-MIB::ifAdminStatus.3 = INTEGER: down(2)``IF-MIB::ifAdminStatus.4 = INTEGER: down(2)``IF-MIB::ifAdminStatus.5 = INTEGER: up(1)``IF-MIB::ifAdminStatus.6 = INTEGER: up(1)``IF-MIB::ifAdminStatus.7 = INTEGER: up(1)` |
| ⑥ | 你可能之前已经注意到，第一个接口的 OID 是在 1.3.6.1.2.1.2.2.1.7 后面附加了 `.1` 的 ID。如果像下面这样添加 `.1` 并执行，则会显示 `GigabitEthernet0/0` 端口的状态为 `up(1)`。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.2.1.2.2.1.7.1**`IF-MIB::ifAdminStatus.1 = INTEGER: up(1)` |
| ⑦ | 同样，在末尾添加 `.2` 表示 `GigabitEthernet0/1` 处于 down 状态。此端口当前已禁用，因此显示为 `down(2)`。OID 1.3.6.1.2.1.2.2.1.7.X 代表第二个网络接口的管理状态 (ifAdminStatus)，其中 X 可以是 up (1)、down (2) 或 testing (3)。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.2.1.2.2.1.7.2**`IF-MIB::ifAdminStatus.3 = INTEGER: down(2)` |
| ⑧ | 如果你使用 OID 1.3.6.1.2.1.2.2.1.8 (`ifOperStatus`)，可以查询所有接口的运行状态。在你的服务器上快速运行一个 `snmpwalk` 命令进行确认。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 ifOperStatus**`IF-MIB::ifOperStatus.1 = INTEGER: up(1)``IF-MIB::ifOperStatus.2 = INTEGER: down(2)``IF-MIB::ifOperStatus.3 = INTEGER: down(2)``IF-MIB::ifOperStatus.4 = INTEGER: down(2)``IF-MIB::ifOperStatus.5 = INTEGER: up(1)``IF-MIB::ifOperStatus.6 = INTEGER: up(1)``IF-MIB::ifOperStatus.7 = INTEGER: up(1)` |
| ⑨ | 使用 `snmpget` 命令查询某个接口的信息，本例中为 `GigabitEthernet0/0`。`IfDescr.1` 查询接口的描述，`ifOperStatus.1` 查询接口的运行状态。你可以将数字 1 替换为 2 来查询下一个 GigabitEthernet2 接口。通常，snmpget 用于通过查询特定 OID 从设备获取单个数据点，而 snmpwalk 则用于探索 MIB 树的整个分支，收集与起始 OID 相关的一组值。 |
|   | `[jdoe@f38s1 ch5_snmp]$` **snmpget -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 ifDescr.1  ifOperStatus.1**`IF-MIB::ifDescr.1 = STRING: GigabitEthernet0/0``IF-MIB::ifOperStatus.1 = INTEGER: up(1)` |
| ⑩ | 以下 `snmpget` 命令查询 `GigabitEthernet0/3` 的接口状态；由于该接口未在使用中，因此标记为 `down(2)`。`[jdoe@f38s1 ch5_snmp]$` **snmpget -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 ifDescr.4  ifOperStatus.4**`IF-MIB::ifDescr.4 = STRING: GigabitEthernet0/3``IF-MIB::ifOperStatus.4 = INTEGER: down(2)` |
| ⑪ | 许多 OID 可以揭示每个组件和配置的当前状态。另一个值得注意的事实是 rmon OID；它可以揭示软件版本号和启动信息。该示例显示了路由器的 rmon OID。`[jdoe@f38s1 ch5_snmp]$` **snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 rmon**`RMON-MIB::rmon.19.1.0 = Hex-STRING: FF C0 00 40``RMON-MIB::rmon.19.2.0 = STRING: "15.7(3)M3"``RMON-MIB::rmon.19.3.0 = ""``RMON-MIB::rmon.19.4.0 = Hex-STRING: 07 E7 0B 0B 16 04 00 00``RMON-MIB::rmon.19.5.0 = INTEGER: 1``RMON-MIB::rmon.19.6.0 = STRING: "flash0:/vios-adventerprisek9-m"``RMON-MIB::rmon.19.7.0 = IpAddress: 0.0.0.0``RMON-MIB::rmon.19.8.0 = INTEGER: 1``RMON-MIB::rmon.19.9.0 = INTEGER: 1``RMON-MIB::rmon.19.12.0 = IpAddress: 0.0.0.0``RMON-MIB::rmon.19.15.0 = Hex-STRING: 00``RMON-MIB::rmon.19.16.0 = Hex-STRING: 7E 00` |



vIOS 中使用的 OID 信息与实际 IOS 设备几乎完全相同。你可以从这个实验中学到很多东西，并从之前的示例中获取有用的信息。再次强调，你必须亲自在键盘上输入命令，并学习之前的概念（见图 5-2）。

提示访问 Cisco 功能导航器

**获取更多 MIB 和 OID 信息**

对于 Cisco 网络设备，你可以使用 Cisco 功能导航器查找所需的 OID 信息。

网址：[`https://cfnng.cisco.com/mibs`](https://cfnng.cisco.com/mibs)

供你参考，以下 MIB 对 Cisco 设备最为有用：

*   `IF-MIB`：接口计数器

*   `IP-MIB`：包含 IP 地址

*   `IP-FORWARD-MIB`：包含路由表

*   `ENTITY-MIB`：包含库存信息

*   `LLDP-MIB`：包含邻居信息

![](img/563130_2_En_5_Fig2_HTML.jpg)

一张 Cisco 功能导航器页面的截图。一个 MIB 选项卡已打开，下方提供了 MIB 定位器过滤器。使用了两个过滤器：软件类型和按平台搜索。

图 5-2

Cisco 功能导航器，MIB

## 借用一些 Python SNMP 代码示例

在本书中，我一直强调，掌握一门编程语言（无论是 Python、JavaScript 还是 Perl）并不会自动将你转变为能够开发应用程序的网络工程师。你必须以扎实的基础网络知识为基础，勤奋努力，扩展自己在支持各种技术方面的熟练程度。这段旅程可能会持续相当长的时间，其进展速度可能会让一些人感到沮丧地缓慢。幸运的是，一个宝贵的策略是利用互联网上已有的代码来满足你的特定需求。另一个策略是借助 AI（如 ChatGPT）的力量来帮助你塑造、构建和编写代码。然而，你需要付出努力才能使代码在你的生产环境中正常工作。**为什么要重新发明轮子？如果你遇到某个特定问题，很可能已经有人解决过它了。关键在于知道如何以及在哪里找到相关信息。**（不过，值得注意的是，某些知识通过其他方式传达会更有效。）

在网络上探索 Python 与 SNMP 结合使用的案例时，我发现了一篇富有洞察力的文章，并立即将其加入书签以备将来参考。当需要在本书中加入 SNMP 和 Python 的内容时，有人要求包含实际示例。然而，我不希望花费数周时间来编写新代码。相反，我寻找了一个现有的 SNMP Python 脚本来展示 Python 在 SNMP 中的应用。本节中展示的 SNMP Python 代码来自 Alessandro Maggio 的主页。我非常感谢 Alessandro 允许我将他的脚本收录在本书中。为了全面理解这段代码，我鼓励你访问 Alex 的博客。

提示访问 Alessandro Maggio 的博客和 IT 教程

在此处查找 Alessandro Maggio 的博客和代码教程：

网址：[`https://www.ictshore.com/`](https://www.ictshore.com/)

网址：[`https://www.ictshore.com/sdn/python-snmp-tutorial/`](https://www.ictshore.com/sdn/python-snmp-tutorial/)

### SNMP 实验源代码

提供的 Python 代码是为 SNMPv2c 设计的，它使用了只读的团体字符串，简化了服务器和代理端的 SNMP 配置。尽管简单，但 SNMPv2c 被认为不如 SNMPv3 安全。你现在将看到如何快速审查代码并进行微小调整，将其转换为 SNMPv3 代码。此外，基于一个场景，你将创建一个与此代码无缝协作的 Python 集成脚本。首先检查原始的 SNMP Python 代码，其中使用注释（`#`）或文档字符串（`""" """`）提供了说明。

| **# 此代码使用了 pysnmp 库中包含的高级 API 模块。****from pysnmp import hlapi**`"""``第一个函数 get()``定义了发起和进行设备信息请求所需的前提信息。通常，你需要提供目标 IP（或 DNS 名称）、对象 ID（OID）、凭证、SNMP 端口号（161）、EngineID 或 SNMP 上下文。此脚本形成一个处理器，使服务器能够与代理通信以检索关于自身的信息。``"""`**def get(target, oids, credentials, port=161, engine=hlapi.SnmpEngine(), context=hlapi.ContextData()):**    **handler = hlapi.getCmd(**        **engine,**        **credentials,**        **hlapi.UdpTransportTarget((target, port)),**        **context,**        ***construct_object_types(oids)**    **)**    **return fetch(handler, 1)[0]** |
| `# 第二个函数 construct_object_types``需要一个参数 list_of_oids。使用一个空列表来收集并返回对象类型信息。`**def construct_object_types(list_of_oids):**    **object_types = []**    **for oid in list_of_oids:**        **object_types.append(hlapi.ObjectType(hlapi.ObjectIdentity(oid)))**    **return object_types**`# 第三个函数 fetch``需要两个参数，并使用结果列表来处理脚本中的任何错误。`**def fetch(handler, count):**    **result = []**    **for i in range(count):**        **try:**            **error_indication, error_status, error_index, var_binds = next(handler)**            **if not error_indication and not error_status:**                **items = {}**                **for var_bind in var_binds:**                    **items[str(var_bind[0])] = cast(var_bind[1])**                **result.append(items)**            **else:**                **raise RuntimeError('Got SNMP error: {0}'.format(error_indication))**        **except StopIteration:**            **break**    **return result** |
| `# 第四个函数 cast()``使用从 PySNMP 接收的信息来传递值，将值转换为 int、float 或 string 类型。`**def cast(value):**    **try:**        **return int(value)**    **except (ValueError, TypeError):**        **try:**            **return float(value)**        **except (ValueError, TypeError):**            **try:**                **return str(value)**            **except (ValueError, TypeError):**                **pass**    **return value**`# 此代码是为 SNMPv2c 编写的，并使用名为 'ICTSHORE' 的团体字符串。`**hlapi.CommunityData('ICTSHORE')**`# 如果使用` `SNMPv3` `，则应使用用户 ID 和两个认证密钥。脚本使用此信息与所需的 SNMP 代理通信以获取设备信息。`**hlapi.UsmUserData('testuser', authKey="authenticationkey", privKey="encryptionkey",****authProtocol=hlapi.usmHMACSHAAuthProtocol, privProtocol=hlapi.usmAesCfb128Protocol)**`# 这指定了从 SNMP 代理获取指定信息所需的特定 OID。'1.3.6.1.2.1.1.5.0'` **表示主机名的点分 IOD。****print(get('192.168.47.10', ['1.3.6.1.2.1.1.5.0'], hlapi.CommunityData('ICTSHORE')))** |

```
[jdoe@f38s1 ch5_snmp]$ nano quicksnmp.py
```

*源代码：* [`https://www.ictshore.com/sdn/python-snmp-tutorial/`](https://www.ictshore.com/sdn/python-snmp-tutorial/)

### 用于查询 Cisco 设备信息的 SNMPv3 Python 代码

本实验重新审视了之前的 SNMPv2c Python 代码，以支持 SNMPv3。**通过研究他人的代码并在实验环境中测试脚本，你可以深入了解 Python 如何与不同的应用程序交互以及其行为方式。**这也是一个绝佳的机会，可以在实际操作中观察并理解 SNMPv2c 和 SNMPv3 之间的真正区别。



| **#** | **任务** |
| --- | --- |
| ① | 为了让服务器（`f38s1`）能够通过 SNMP 与网络设备通信，首先需要安装服务器的 `pysnmp` 库。使用 `sudo pip3 install pysnmp` 命令完成安装。`[jdoe@f38s1 ch5_snmp]$` **sudo pip3 install pysnmp**`[sudo] password for jdoe:` ************`Collecting pysnmp``Downloading pysnmp-4.4.12-py2.py3-none-any.whl (296 kB)`*[...为简洁起见，省略部分内容]* |
| ② | 创建名为 `quicksnmp_v3.py` 的 SNMP Python 代码后，使用 nano 编辑器打开该文件，并将 `quicksnmp.py` 中的所有代码行复制并粘贴到 `quicksnmp_v3.py` 中。`[jdoe@f38s1 ch5_snmp]$` **nano quicksnmp_v3.py** |
| ③ | 为了将 `quicksnmp.py` 转换为 SNMP 版本 3 脚本，需要进行以下修改。首先，查阅 [`pysnmp.com`](http://pysnmp.com) 上的文档后，很明显必须从 `pysnmp.hlapi` 导入并使用 `UsmUserData`。更多详情，请参考此链接。3-1\. 在代码顶部添加 `from pysnmp.hlapi import UsmUserData`，如下所示：**from pysnmp import hlapi**  `# 从 pysnmp 库导入高级 API 模块`**from pysnmp.hlapi import UsmUserData**  `# 导入 UsmUserData 用于 SNMPv3 用户配置` |
|   | **def get(target, oids, credentials, port=161, engine=hlapi.SnmpEngine(), context=hlapi.ContextData()):****    handler = hlapi.getCmd(****        engine,****        credentials,****        hlapi.UdpTransportTarget((target, port)),****        context,****        *construct_object_types(oids)  # 为 SNMP 查询构造对象类型****    )****    return fetch(handler, 1)[0]****def construct_object_types(list_of_oids):**`# 为请求的 OID 创建对象类型`**    object_types = [hlapi.ObjectType(hlapi.ObjectIdentity(oid)) for oid in list_of_oids]****    return object_types****def fetch(handler, count):****    result = []****    for i in range(count):****        try:****            error_indication, error_status, error_index, var_binds = next(handler)****            if not error_indication and not error_status:**`# 提取 SNMP 查询结果`**                items = {str(var_bind[0]): cast(var_bind[1]) for var_bind in var_binds}****                result.append(items)****            else:****                raise RuntimeError('Got SNMP error: {0}'.format(error_indication))****            except StopIteration:****                break****    return result** |
|   | **def cast(value):****    try:**`# 将值转换为整数`**        return int(value)****    except (ValueError, TypeError):****        try:**`# 将值转换为浮点数`**            return float(value)****        except (ValueError, TypeError):****        try:**`# 将值转换为字符串`**            return str(value)****        except (ValueError, TypeError):****            pass****    return value**3-2\. 你需要输入你的用户信息、认证密钥和隐私密钥。正如之前的 SNMP 用户配置所示，SNMPv3 用户 `SNMPUser1` 配置了 SHA 认证密钥和 AES128 隐私密钥。因此，请按如下所示添加以下行：**hlapi.UsmUserData('SNMPUser1', authKey="AUTHPass1", privKey="PRIVPass1", authProtocol=hlapi.usmHMACSHAAuthProtocol, privProtocol=hlapi.usmAesCfb128Protocol)**3-3\. 最后，插入 `print` 语句，以便 `get()` 函数能够传递正确的代理 IP 信息和其他凭证变量，随后在屏幕上打印这些信息：**print(get('192.168.127.3', ['1.3.6.1.2.1.1.5.0'], hlapi.UsmUserData('SNMPUser1', authKey="AUTHPass1", privKey="PRIVPass1", authProtocol=hlapi.usmHMACSHAAuthProtocol, privProtocol=hlapi.usmAesCfb128Protocol)))** |
|   | `User name: SNMPUser1``Engine ID: 1921681273``storage-type: nonvolatile        active``Authentication Protocol: SHA``Privacy Protocol: AES128``Group-name: GROUP1` |
| ④ | 完成从 SNMPv2 到 SNMPv3 的转换后，你的文件应如下所示：`[jdoe@f38s1 ch5_snmp]$` **nano quicksnmp_v3.py**`[jdoe@f38s1 ch5_snmp]$` **cat quicksnmp_v3.py****from pysnmp import hlapi****def get(target, oids, credentials, port=161, engine=hlapi.SnmpEngine(), context=hlapi.ContextData()):****    handler = hlapi.getCmd(****        engine,****        credentials,****        hlapi.UdpTransportTarget((target, port)),****        context,****        *construct_object_types(oids)****    )****    return fetch(handler, 1)[0]****def construct_object_types(list_of_oids):****    object_types = []****    for oid in list_of_oids:****        object_types.append(hlapi.ObjectType(hlapi.ObjectIdentity(oid)))****    return object_types****def fetch(handler, count):****    result = []****    for i in range(count):** |
|   | **        try:****            error_indication, error_status, error_index, var_binds = next(handler)****            if not error_indication and not error_status:****                items = {}****                for var_bind in var_binds:****                    items[str(var_bind[0])] = cast(var_bind[1])****                result.append(items)****        else:****            raise RuntimeError('Got SNMP error: {0}'.format(error_indication))****        except StopIteration:****        break****    return result****def cast(value):****    try:****        return int(value)****    except (ValueError, TypeError):****    try:****        return float(value)****    except (ValueError, TypeError):****    try:****        return str(value)****    except (ValueError, TypeError):****        pass****    return value**`# 指定 SNMP 用户数据`**usm_user_data = hlapi.UsmUserData(****    'SNMPUser1',****    authKey="AUTHPass1",****    privKey="PRIVPass1",** |
|   | **    authProtocol=hlapi.usmHMACSHAAuthProtocol,****    privProtocol=hlapi.usmAesCfb128Protocol****)****print(get('192.168.127.3', ['1.3.6.1.2.1.1.5.0'], usm_user_data))** |
| ⑤ | 你当前运行的是 `pysnmp` 版本 4.4.12，该版本与 `pyasn1==0.5.0` 不兼容。要使其正常工作，你必须将 `pyasn1` 降级到一个较低但可用的版本。使用 `pip install pyasn1==0.4.8` 命令手动降级 `pyasn1`。`[jdoe@f38s1 ch5_snmp]$` **pip freeze &#124; grep pysnmp** `# 检查已安装的 pysnmp``pysnmp==4.4.12``[jdoe@f38s1 ch5_snmp]$` **pip freeze &#124; grep pyasn1** `# 检查已安装的 pyasn1``pyasn1==0.5.0 # 不兼容的版本``[jdoe@f38s1 ch5_snmp]$` **pip install pyasn1==0.4.8** `# 降级到兼容版本``Defaulting to user installation because normal site-packages is not writeable``Collecting pyasn1==0.4.8``Downloading pyasn1-0.4.8-py2.py3-none-any.whl (77 kB)`━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ `77.1/77.1 kB 2.2 MB/s eta 0:00:00``Installing collected packages: pyasn1``Successfully installed pyasn1-0.4.8``[jdoe@f38s1 ch5_snmp]$` **pip freeze &#124; grep pyasn1**`pyasn1==0.4.8 # 兼容的版本`你已经在代码的最后一行写入了点分 OID ‘1.3.6.1.2.1.1.5.0’，因此当你执行 SNMPv3 脚本 `quicksnmp_v3.py` 时，预期它会返回 192.168.127.3 的设备名称（FQDN）。`[jdoe@f38s1 ch5_snmp]$` **python quicksnmp_v3.py**`{'1.3.6.1.2.1.1.5.0': 'R2.pynetauto.local'}` |
| ⑥ | 如果你想检索 `GigabitEthernet0/0` 的运行状态，可以在最后一行添加另一个点分 OID 行，其 OID 值为 ‘1.3.6.1.2.1.2.2.1.7.1’。当你运行修改后的脚本时，接口状态将以数字形式返回：1 表示开启，2 表示关闭。在 `quicksnmp_v3.py` 末尾添加以下行：`# 指定 SNMP 用户数据`*[...为简洁起见，省略部分内容]*`usm_user_data = hlapi.UsmUserData(``'SNMPUser1',``authKey="AUTHPass1",``privKey="PRIVPass1",``authProtocol=hlapi.usmHMACSHAAuthProtocol,``privProtocol=hlapi.usmAesCfb128Protocol``)``print(get('192.168.127.3', ['1.3.6.1.2.1.1.5.0'], usm_user_data))`**print(get('192.168.127.3', ['1.3.6.1.2.1.2.2.1.7.1'], usm_user_data))**`[jdoe@f38s1 ch5_snmp]$` **python quicksnmp_v3.py**`{'1.3.6.1.2.1.1.5.0': 'R2.pynetauto.local'}``{'1.3.6.1.2.1.2.2.1.7.1': 1} # 1 表示开启，2 表示关闭` |
| ⑦ | 当你增加最后一位数字并运行脚本查询 `GigabitEthernet 0/3` 接口状态时，它返回 2。该接口未连接任何设备。4 是接口引用编号，2 表示关闭状态。`# 指定 SNMP 用户数据`*[...为简洁起见，省略部分内容]*`usm_user_data = hlapi.UsmUserData(``'SNMPUser1',``authKey="AUTHPass1",``privKey="PRIVPass1",``authProtocol=hlapi.usmHMACSHAAuthProtocol,``privProtocol=hlapi.usmAesCfb128Protocol``)``print(get('192.168.127.3', ['1.3.6.1.2.1.1.5.0'], usm_user_data))``print(get('192.168.127.3', ['1.3.6.1.2.1.2.2.1.7.`**4**`'], usm_user_data))``[jdoe@f38s1 ch5_snmp]$` **python quicksnmp_v3.py**`{'1.3.6.1.2.1.1.5.0': 'R2.pynetauto.local'}``{'1.3.6.1.2.1.2.2.1.7.4': 2} # 1 表示开启，2 表示关闭` |



### 使用 Python SNMP 代码查询接口描述

本实验是上一个实验的延续，你首先必须复制一份 `quicksnmp_v3.py` 脚本，并创建另一个脚本来完成它。以下脚本将允许你使用 SNMPv3 Python 代码对接口及其描述运行 SNMP 查询。由于这是一本入门书籍，旨在尽可能多地介绍 Python 和网络自动化，因此我不会深入探讨 SNMP 知识，而是将这项任务留给 Cisco 文档。这里重要的是学习如何使用 Python 通过基本的 SNMP MIB 和 OID 信息与 Cisco 设备进行交互。

| **#** | **任务** |
| --- | --- |
| ① | 使用 Linux 的 `cp` 命令，复制 `quicksnmp_v3.py` 并创建另一个名为 `quicksnmp_v3_get_bulk_auto.py` 的文件。`[jdoe@f38s1 ch5_snmp]$` **cp quicksnmp_v3.py quicksnmp_v3_get_bulk_auto.py**`[jdoe@f38s1 ch5_snmp]$` **nano quicksnmp_v3_get_bulk_auto.py** |
| ② | 在文件末尾添加以下代码并运行。你正在将下一行代码追加到底部。同时，确保使用 `SW3` 的 IP 地址 192.168.127.153。此代码对接口名称和描述运行 SNMP 查询。`[jdoe@f38s1 ch5_snmp]$` **cat quicksnmp_v3_get_bulk_auto77.py**`from pysnmp import hlapi``from pysnmp.hlapi import UsmUserData``def get(target, oids, credentials, port=161, engine=hlapi.SnmpEngine(), context=hlapi.ContextData()):``handler = hlapi.getCmd(``engine,``credentials,``hlapi.UdpTransportTarget((target, port)),``context,``*construct_object_types(oids)``)``return fetch(handler, 1)[0]``def construct_object_types(list_of_oids):``object_types = []``for oid in list_of_oids:``object_types.append(hlapi.ObjectType(hlapi.ObjectIdentity(oid)))``return object_types` |
|   | `def fetch(handler, count):``result = []``for i in range(count):``try:``error_indication, error_status, error_index, var_binds = next(handler)``if not error_indication and not error_status:``items = {}``for var_bind in var_binds:``items[str(var_bind[0])] = cast(var_bind[1])``result.append(items)``else:``raise RuntimeError('Got SNMP error: {0}'.format(error_indication))``except StopIteration:``break``return result``def cast(value):``try:``return int(value)``except (ValueError, TypeError):``try:``return float(value)``except (ValueError, TypeError):``try:``return str(value)``except (ValueError, TypeError):``pass``return value` |
|   | `def get_bulk(target, oids, credentials, count, start_from=0, port=161,``engine=hlapi.SnmpEngine(), context=hlapi.ContextData()):``handler = hlapi.bulkCmd(``engine,``credentials,``hlapi.UdpTransportTarget((target, port)),``context,``start_from, count,``*construct_object_types(oids)``)``return fetch(handler, count)`**def get_bulk_auto(target, oids, credentials, count_oid, start_from=0, port=161,****engine=hlapi.SnmpEngine(), context=hlapi.ContextData()):****count = get(target, [count_oid], credentials, port, engine, context)[count_oid]****return get_bulk(target, oids, credentials, count, start_from, port, engine, context)****its = get_bulk_auto('192.168.127.153', ['1.3.6.1.2.1.2.2.1.2 ', '1.3.6.1.2.1.31.1.1.1.18'], hlapi.UsmUserData('SNMPUser1', authKey="AUTHPass1", privKey="PRIVPass1", authProtocol=hlapi.usmHMACSHAAuthProtocol, privProtocol=hlapi.usmAesCfb128Protocol), '1.3.6.1.2.1.2.1.0')****for it in its:****for k, v in it.items():****print("{0}={1}".format(k, v))****print('')** |
| ③ | 执行批量自动代码。最后，运行 `quicksnmp_v3_get_bulk_auto.py` 代码，你应该会得到接口名称及其描述。因为你只为 `Gi0/0` 和 `vlan1` 配置了描述，所以你将看到这些接口的名称。`[jdoe@f38s1 ch5_snmp]$` **python quicksnmp_v3_get_bulk_auto77.py**`1.3.6.1.2.1.2.2.1.2.1=GigabitEthernet0/0``1.3.6.1.2.1.31.1.1.1.18.1="1GB Main Connection" !For later SNMP lab``1.3.6.1.2.1.2.2.1.2.2=GigabitEthernet0/1``1.3.6.1.2.1.31.1.1.1.18.2=``1.3.6.1.2.1.2.2.1.2.3=GigabitEthernet0/2``1.3.6.1.2.1.31.1.1.1.18.3=`*[...为简洁起见已省略]*`1.3.6.1.2.1.2.2.1.2.16=GigabitEthernet3/3``1.3.6.1.2.1.31.1.1.1.18.16=``1.3.6.1.2.1.2.2.1.2.17=Null0``1.3.6.1.2.1.31.1.1.1.18.17=``1.3.6.1.2.1.2.2.1.2.18=Vlan1``1.3.6.1.2.1.31.1.1.1.18.18="Native interface" !For later SNMP lab` |

有数百个 SNMP OID 对象可供你查询和学习。如果你有空闲时间，可以进一步探索 Cisco 设备 MIB，特别是与 CPU 和进程相关的 MIB 信息。以下 Cisco 链接展示了如何使用 SNMP 查询 CPU：

URL: [`https://www.cisco.com/c/en/us/support/docs/ip/simple-network-management-protocol-snmp/15215-collect-cpu-util-snmp.xhtml`](https://www.cisco.com/c/en/us/support/docs/ip/simple-network-management-protocol-snmp/15215-collect-cpu-util-snmp.xhtml)

请注意，Cisco 可能会在维护期间更改此 URL 地址，甚至删除该文章，因此如果此链接失效，请搜索“Cisco query CPUs using SNMP”以找到新地址。

## 总结

在本章中，你对 SNMP 进行了重点探索，为其集成到专用于网络自动化的 Python 应用程序奠定了基础。从 SNMP 的简明指南开始，我提供了关于其历史、系统监控类型以及同 Syslog 和 API 的对比分析的宝贵见解。探索延伸到了理解 SNMP 标准操作，考察了 SNMP 轮询与陷阱（事件报告）方法之间的差异，并回顾了各种 SNMP 版本。本章深入研究了 TCP/IP 协议栈中的 SNMP 协议，涵盖了 SNMP 消息类型、SMI、MIB 和 OID。你深入了解了 SNMP 访问策略，以及 SNMP 陷阱中的同步与异步通信。你还学习了使用 Python 执行 SNMPv3 查询的实际应用。实际应用成为焦点，我指导你在 Fedora 上安装和配置 SNMP 服务器。这包括使用 Python 脚本配置 Cisco 路由器和交换机以支持 SNMPv3、排查 SSH 连接问题，以及在 Cisco 设备上设置 SNMP 代理。本章的真正精髓在于一个全面的总结，巩固了你的理解，并为 SNMPv3 应用程序中的 Python 代码开发提供了坚实的基础。对 SNMP 实验室源代码的探索提供了关于 Python 如何有效查询 Cisco 设备信息以及运行接口描述查询的见解。你已经掌握了将 Python 无缝集成到 SNMPv3 应用程序开发中所需的技能，从而增强了你在网络自动化领域的能力。

在第 6 章中，你将体验简单的 Python 应用程序开发，这可用于你的下一个项目或进一步的工作开发。你将应用迄今为止获得的知识，探索 Python 技术如何在各种环境中有效使用，包括其他网络自动化场景。这种动手探索包括学习在 `virtualenv` 模式下使用 Python（一种用于 Python 测试的虚拟环境），以及在 Python 网络自动化应用程序开发中使用 Ansible、pyATS、Docker、sendmail 和 Twilio SMS。期待参与那些承诺带来激动人心且实用学习体验的 Python 应用程序实验。


