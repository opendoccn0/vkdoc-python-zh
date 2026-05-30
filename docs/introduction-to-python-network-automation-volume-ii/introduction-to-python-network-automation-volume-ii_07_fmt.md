# 7. Python 网络自动化虚拟实验室 2：基于 Docker 的 Sendmail 邮件通知与 Twilio 短信通知

欢迎来到第 7 章，在本章中，您将继续通过利用 Docker 的强大功能来关注 Python 网络中的高性价比 IT 运维。本章全面探讨了 Docker 对 Python 网络成本优化的影响，深入介绍了旨在高效利用 Docker 进行网络自动化的各种实验和练习。本章从 Docker 组件介绍、账户注册和安装流程开始，为动手学习奠定基础。您将投入实践实验室，首先利用 Docker 镜像执行 Sendmail 任务，随后在 Docker 环境中开发邮件通知脚本。此外，您还将探索 CPU 利用率监控实验室，集成基于 API 的 Twilio 实现短信通知，重点介绍 Twilio 账户创建、Twilio Python 模块安装以及短信设置。在本章结束时，您将深入了解如何利用 Docker 的能力实现高效的网络自动化，并最终掌握成本优化策略。这段快速的学习之旅将为您提供第一手技能，有效利用 Docker 驱动 Python 网络运维，强调成本效益并降低资源利用率。

![](img/563130_2_En_7_Figa_HTML.jpg)

一个带有数字 1 到 5 的水平条。一个箭头指向数字 4。

## 高性价比 IT 运维：利用 Docker 赋能 Python 网络

本章是虚拟环境中 Python 内容的延续，旨在让您熟悉 Docker 概念，以及在网络自动化工作中实施和使用 Python 的替代方法。在上一章中，您快速了解了 Python 的 `virtualenv` 与 Ansible 的结合使用。在本章中，您将从 Docker 的快速介绍开始，并采用动手实践的方法。通过对创新工作方法保持开放态度，您可能会发现灵活的方法，这些方法往往能通过偏离常规实践来节省时间和资源。所有组织都涉及运营支出（OPEX）、资本支出（CAPEX）或两者兼有。OPEX 是指维持运营和产生收入所需的日常持续开支，而 CAPEX 则代表用于获取或改善长期资产的资金，这些资产对未来收入或运营效率至关重要。**避免浪费计算和人力资源意味着节省成本，从而为 IT 公司带来更大的利润**。在本章中，您将学习如何在 Docker 中建立一个简单的 Python 开发环境。此外，您还将学习如何使用一个专门构建的 Python 应用程序来监控网络设备的 CPU 利用率，该应用程序集成了免费的、基于 API 的 Twilio 短信账户，使您能够通过 Python API 应用程序向智能手机发送短信。您将探索在免费试用期内适应付费服务工具，并据此编写自定义 Python 程序。享受学习过程，深入探索集成不同系统的新方法。**从根本上说，节省成本是众多组织强烈倾向于采用自动化的主要驱动力：高效管理其资源支出并实现可观的成本节约，从而带来更高的盈利能力。**

Docker 是一个允许您将应用程序打包并在容器中运行的平台。这些容器是隔离的环境，将应用程序及其依赖项封装在一起，确保在不同环境中的一致性和可移植性。虚拟机（VM）依赖虚拟机监控程序来运行多个操作系统实例。相比之下，Docker 直接使用主机操作系统，无需虚拟机监控程序。Docker Hub 作为一个仓库，支持共享和访问预构建的 Docker 镜像，从而简化了应用程序的部署和扩展。在 Python 网络自动化的背景下，Docker 提供了多项优势。您不需要专用的虚拟机来运行 Python 应用程序的任务——只需使用操作系统的一部分资源即可在 Docker 镜像上运行打包的应用程序。此外，同一个镜像可以启动为多个 Docker 实例。将 Docker 想象成主机上的一个有益寄生体。它与主机分离运行，但必须运行在主机操作系统之上，使得多个应用程序能够在同一台服务器上运行，同时高效共享系统资源。这种共享特性是有利的，因为它优化了资源利用率。当应用于旨在削减 IT 运营成本的组织时，Docker 的资源共享受能力变得至关重要。如果组织能够有效规划容量并准确预测未来使用量，他们就可以利用 Docker 以更少的资源实现更多目标。对于 Python 网络自动化，Docker 提供了一个沙盒环境，Python 脚本和应用程序可以打包到容器中。这些容器确保无论部署在何处，Python 环境和依赖项都保持一致。这种一致性简化了部署过程，使得在开发、测试和生产环境之间迁移应用程序更加容易。此外，Docker 的轻量级（可移植）特性允许快速部署和扩展基于 Python 的网络自动化解决方案。它有助于创建模块化、可重用的组件，这些组件可以被编排来自动化各种网络任务。这种灵活性与网络基础设施动态且不断发展的特性高度契合，使团队能够快速适应不断变化的需求。

简而言之，Docker 是用于创建和管理容器的平台，而 Kubernetes 是用于大规模编排和管理容器化应用程序的平台。Docker 推动了容器的采用，而 Kubernetes 的出现则简化了容器化应用程序的管理。它们协同工作，Docker 提供容器，Kubernetes 高效地编排它们。Red Hat OpenShift 是一个基于 Kubernetes 的企业级容器平台。它通过额外的功能、工具和支持扩展了 Kubernetes，以简化容器化应用程序的部署、管理和扩展，提供精简的开发者体验和企业级支持。

## Python 网络编程中的费用优化：Docker 与 Kubernetes 的影响

在基于 Python 的网络自动化应用开发中，理解 Docker（作为容器）和 Kubernetes（作为编排工具）的财务影响，对于战略性应用开发与规划至关重要。通俗来说，Docker 和 Kubernetes 就像一个团队，帮助计算机程序运行得更好、更简单。Docker 将程序运行所需的一切整齐打包，而 Kubernetes 则负责高效地管理和组织这些包。它们通过确保程序平稳运行来节省时间和金钱。尽管当今 IT 市场上存在 Podman、OpenShift、LXD、Docker Swarm、BuildKit 和 Apache Mesos 等流行的 Docker 替代品，但 Docker 和 Kubernetes 在简化自动化解决方案的开发、部署和管理方面仍发挥着重要作用。它们对运营效率的贡献主要归属于运营支出（OPEX）。Docker 对 Python 脚本及其依赖项的容器化确保了跨环境的一致性，优化了资源利用率并提升了开发敏捷性。同样，Kubernetes 高效地编排这些容器，支持持续运营。这些工具被视为日常运营的一部分，对网络自动化能力贡献显著，因其在确保性能稳定和降低部署复杂性方面的作用，被归入 OPEX 范畴。

然而，随着基于 Python 的网络自动化应用不断发展，为创建专有工具或增强自动化框架而投入的大量内部开发工作，可能会引发对资本支出（CAPEX）的考量。当 Docker 或 Kubernetes 被大幅定制以用于长期资产创建，或为网络自动化贡献持久资产时，相关费用可能转入 CAPEX 范畴。在分配资源以增强网络自动化能力时，战略性决策必须权衡潜在的长期收益与即时的运营支出。平衡持续的运营成本与潜在的 CAPEX 影响，需要精心的财务规划，并将技术进步与财务战略相结合，以实现费用优化。

要厘清 Docker 和 Kubernetes 费用的财务分类，需要与组织内的财务团队或会计师协作。他们的专业知识能确保根据组织的具体情况和会计准则进行准确分类。这种协作有助于采取平衡的方法，既利用 Docker 和 Kubernetes 为基于 Python 的网络自动化应用带来的运营效率提升，又符合组织的财务目标。持续调整财务策略以优化费用并最大化技术潜力，是一个持续的过程，需要将财务规划与基于 Python 的网络自动化应用及相关技术的动态发展相结合。

你已经探索了近期趋势，观察到向多云基础设施的转变以及软件定义环境的日益普及。**随着这种演变，许多组织正在考虑将无服务器云服务用于应用开发，甚至无需专用的 Docker 实例。** 对于自动化工程师和开发人员来说，技术格局无疑充满了各种解决方案，为他们部署应用提供了丰富的选择。与以往相比，现在有更多可能性：从提供熟悉感和控制权的传统本地服务器，到实现高效打包和部署的灵活容器。此外，云服务的出现开辟了“代码即服务”的途径，使他们能够利用云环境的可扩展性和便利性。这种丰富的选择赋予他们自由定制部署策略的能力，确保其应用在不同技术环境中都能实现最佳性能、可扩展性和适应性。

## Python 网络自动化虚拟实验室 2：Docker 与 Twilio 短信

本章将探讨 Docker 作为生产环境中的资源节约工具。Docker 是一种运行在 Linux 或 Windows 系统上的容器化解决方案，在企业网络自动化中有许多应用场景。然而，Docker 主要作为 Linux 服务器上的一个实例来运行和执行任务或应用，这得益于其占用空间小，可以在完整虚拟机对于单个任务（例如在专用虚拟机上运行夜间系统检查）显得过于臃肿的情况下运行。Docker 和 Kubernetes 提出了一个有趣的方案，并作为过渡到公共云中完全无服务器计算的垫脚石。无服务器计算（如 AWS Lambda、Azure Functions 和 Google Cloud Functions 所示）消除了对专用服务器的需求，并随着应用代码的执行和运行而按需操作。因此，如果设计和使用得当，它可以为各种定制开发的企业应用节省大量成本。然而，这些主题超出了本书的范围。在这里，你将学习如何搭建 Docker 实验室、安装 Docker，并从官方 Docker Hub 下载我专门构建的 Python 网络自动化 Docker 容器。你将学习如何使用 Docker 容器替代实际的虚拟机。在某些场景下，Docker 可能是运行独立 Python 应用的最佳替代环境，能够高效利用计算能力，避免不必要的资源浪费。

## 实验 1：使用导入的 Docker 镜像进行 Sendmail 实验

Docker 是一个面向开发者和系统管理员的开源平台，倡导“构建、交付、运行”的理念。它提供可扩展的容器管理服务，优化服务器资源，用于部署 Linux 网络自动化服务器。Docker 于 2013 年 3 月推出，是一种基于平台即服务（PAAS）软件的容器化工具，通过虚拟化技术将软件隔离到具有明确定义通信通道的容器中。这些容器作为独立的单元运行，类似于虚拟机，但没有自己的内核或操作系统，它们依赖于宿主服务器的内核。容器化在敏捷和基于 DevOps 的项目中至关重要，能最大限度地提高服务器效率。理解 Docker 对于掌握 Kubernetes（通常简称为“K8s”）至关重要，后者扩展了 Docker 的容器化概念。精通 Docker 的原理、容器创建和镜像管理，是理解 Kubernetes 在更大系统中编排容器的基础。掌握 Docker 有助于理解 Kubernetes 针对不同应用的自动化部署、扩展和管理，通过优化 IT 资源为企业节省大量运营成本。

Docker 的口号是“一次开发，随处运行”，这凸显了它作为开发者工具的角色，能够快速将应用程序开发并部署到可网络部署的容器中。Docker 占用资源极少，利用宿主服务器资源运行，这与完整的虚拟机不同，它通过快照镜像的可运行实例来工作。容器拥有自己的文件系统、网络和隔离的进程树，简化了开发、质量保证（QA）和运维团队之间的协作。Docker 容器可以无缝部署到物理、虚拟或云环境中。

在一章之内掌握 Docker 是不可能的，但通过使用真实 Docker 镜像的动手实验可以加速学习。鼓励读者在本书之外进行自主学习。为了加速您的学习进程，我创建了一个 Docker 镜像，可从 Docker Hub 下载，该镜像专为这个 Python 网络自动化实验定制。请在 Ubuntu 或 Fedora 服务器上使用此镜像。需要互联网连接，后续使用的拓扑结构和概览如图 7-1 所示。

![img/563130_2_En_7_Fig1_HTML.jpg](img/563130_2_En_7_Fig1_HTML.jpg)

Sendmail Docker 实验的架构图。主机 PC 包含以太网、VMnet 和 VMware 虚拟化网络 GNS3 VM，其中包含 `smtplib`、`docker`、`u22s1`、VMnet 8 网络、vlan 1.101 和 SW1。PC 连接到互联网，随后连接 Gmail、Send Mail 和 Yahoo。

图 7-1

Sendmail Docker 实验使用的设备

### Docker 组件、账户注册与安装

Docker 的运行方式类似于专用虚拟机，利用宿主机的 Linux 内核以极低的资源消耗运行。它支持在单个平台上运行多个 Docker 容器，从而缓解系统资源争用问题。让我们探讨构成 Docker 的基本组件，重点关注实用见解而非详尽细节。

Docker 的关键组件包括：

*   Docker 支持跨平台，可作为服务无缝安装在 Linux、macOS 和 Windows 上。

*   Docker 引擎用于高效构建 Docker 镜像和创建容器。

*   Docker Hub 是一个注册表，托管着大量 Docker 镜像，简化了对各种资源的访问。

*   Docker Compose 通过多个 Docker 容器定义应用程序，增强了应用结构。

注册 Docker 账户对于在线充分利用 Docker 的完整功能至关重要。注册后，用户即可访问大量专用 Docker 镜像，简化应用程序部署。您需要一个 Docker Hub 账户来登录并下载 Docker 镜像。为准备此实验，请访问以下 URL 并注册您的 Docker Hub 账户：[`https://hub.docker.com/`](https://hub.docker.com/)。此步骤对于学习本节内容至关重要。注册完成后，请花些时间访问 Docker Hub 页面：[`https://www.docker.com/get--started/`](https://www.docker.com/get%252D%252Dstarted/)，熟悉 Docker 的功能。

### Docker 安装步骤

在本实验中，所有任务都将在 Ubuntu 服务器上执行。请按照以下简单步骤在您的 `u22s1` 服务器上安装 Docker。幸运的是，在 Ubuntu 上安装 Docker 非常简单，15 分钟内即可完成并运行。

| **#** | **任务** |
| --- | --- |
| ① | 像往常一样，首先运行 `apt update` 命令并升级您的 Ubuntu 22 LTS 服务器。如果您有一段时间没有更新服务器软件包，这可能需要几分钟。`jdoe@u22s1:~$` **sudo apt update**`[sudo] password for jdoe: ***********`*[...为简洁起见省略]*`jdoe@u22s1:~$` **sudo apt upgrade -y***[...为简洁起见省略]* |
| ② | 输入以下命令下载并安装 Docker 软件包：`jdoe@u22s1:~$`  **sudo apt install docker.io -y***[...为简洁起见省略]* |
| ③ | 要启用 Docker，请输入 `enable` 命令，并使用 `docker –version` 命令检查安装的版本。`jdoe@u22s1:~$` **sudo systemctl enable --now docker.service**`jdoe@u22s1:~$` **sudo systemctl status docker**● `docker.service - Docker Application Container Engine``Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)``Active: active (running) since Sat 2023-11-18 12:39:04 AEDT; 2min 6s ago``TriggeredBy:` ● `docker.socket``Docs:` [`https://docs.docker.com`](https://docs.docker.com)`Main PID: 36048 (dockerd)``Tasks: 8``Memory: 28.4M``CPU: 390ms``CGroup: /system.slice/docker.service`    └─`36048 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock`*[...为简洁起见省略]*`jdoe@u22s1:~$` **sudo docker --version**`Docker version 24.0.5, build 24.0.5-0ubuntu1~22.04.1` |
| ④ | 将您自己添加到 Docker 组，以便无需每次都运行 `sudo` 命令。将 `jdoe` 替换为您的用户 ID。运行最后一个命令以使更改生效。`jdoe@u22s1:~$` **sudo usermod -aG docker jdoe**`jdoe@u22s1:~$` **sudo gpasswd -a $USER docker**`Adding user jdoe to group docker``jdoe@u22s1:~$` **newgrp docker** |

### 试用 Docker

本书已为读者预先构建了一个 Python 网络自动化 Docker 镜像，采用 Dockerfile 方式以节省时间。您即将下载到 `u22s1` 服务器上的镜像是一个 Ubuntu 20.04 LTS 服务器，预装了众多 IP 服务与网络自动化库。通过 Dockerfile 创建模板化 Docker 镜像涉及多个步骤，该主题超出了本书范围，或许值得单独用一章来讲解。建议您通过互联网、YouTube 和 ChatGPT 学习基础的 Docker 培训。在本实验中，您将下载我预装的 Python 网络自动化 Docker 镜像，并在您的 Ubuntu 服务器上运行它。

表 7-1 列出了前 20 个 Docker 命令供您参考。本书中将使用的命令已用粗体标出。其他命令，您可以通过 Docker 的文档页面 [`https://www.docker.com/get-started/`](https://www.docker.com/get-started/) 进行学习。

**表 7-1 Docker 前 20 个常用命令**

| 命令 | 描述 |
| --- | --- |
| `docker run` | 从镜像启动一个新容器 |
| `docker ps` | 列出正在运行的容器 |
| `docker stop` | 优雅地停止一个运行中的容器 |
| `docker start` | 启动一个已停止的容器 |
| `docker pull` | 从仓库拉取一个镜像 |
| `docker rm` | 移除一个或多个容器 |
| `docker rmi` | 删除一个或多个镜像 |
| `docker exec` | 在运行中的容器内执行命令 |
| `docker logs` | 显示容器的日志 |
| `docker-compose` | 通过 YAML 配置管理多容器应用 |
| `docker images` | 列出可用的镜像 |
| `docker network ls` | 列出可用的网络 |
| `docker volume ls` | 列出可用的卷 |
| `docker inspect` | 显示容器、镜像、网络或卷的详细信息 |
| `docker build` | 根据 Dockerfile 构建镜像 |
| `docker-compose up` | 构建、启动并附加到服务的容器 |
| `docker-compose down` | 停止并移除容器、网络、卷和镜像 |
| `docker-compose logs` | 显示 Docker Compose 文件中服务的日志 |
| `docker stats` | 显示容器的实时系统资源使用统计 |
| `docker login` | 登录到 Docker 仓库 |

现在，是时候深入实践了。

| **#** | **任务** |
| --- | --- |
| ① | 创建 Docker Hub ID 后，请访问以下 Docker Hub 站点查看将要下载的镜像。URL：[`https://hub.docker.com/r/pynetauto/pynetauto_ubuntu20`](https://hub.docker.com/r/pynetauto/pynetauto_ubuntu20) |
| ② | 在 Linux 命令行中，使用 `docker login` 登录 Docker Hub。将用户名替换为你的用户名，并输入密码进行登录。你需要在底部看到“Login Succeeded”消息。当你创建账户并登录 Docker Hub 后，就可以将 Docker 镜像推送到 Docker Hub，将镜像保存为模板，并与社区中的其他人共享。 |
|  | ``` |
|  | jdoe@u22s1:~$ docker login |
|  | 使用你的 Docker ID 登录，以便从 Docker Hub 推送和拉取镜像。如果你没有 Docker ID，请访问 [`https://hub.docker.com`](https://hub.docker.com) 创建一个。 |
|  | 用户名：pynetauto |
|  | 密码：********** |
|  | 警告！你的密码将以未加密形式存储在 `/home/jdoe/.docker/config.json` 中。 |
|  | 配置凭据助手以消除此警告。请参阅 [`https://docs.docker.com/engine/reference/commandline/login/#credentials-store`](https://docs.docker.com/engine/reference/commandline/login/#credentials-store) |
|  | 登录成功 |
|  | ``` |
| ③ | 使用以下 `docker pull` 命令将此镜像下载到你的虚拟机 Docker 镜像仓库中。该 Docker 镜像大小约为 1.69GB，因此建议你通过家庭网络（而非 4G 或 5G 网络）连接互联网，以免消耗移动数据流量。 |
|  | ``` |
|  | jdoe@u22s1:~$ docker pull pynetauto/pynetauto_ubuntu20:latest |
|  | latest: Pulling from pynetauto/pynetauto_ubuntu20 |
|  | d51af753c3d3: Pull complete |
|  | *[...为简洁起见省略]* |
|  | f92a9a96eae3: Pull complete |
|  | Digest: sha256:86f2178825cf09a1b7f7c370a460b34b109f62ce4471d944ef108d0a29162ed4 |
|  | Status: Downloaded newer image for pynetauto/pynetauto_ubuntu20:latest |
|  | docker.io/pynetauto/pynetauto_ubuntu20:latest |
|  | ``` |
| ④ | 使用 `docker images` 命令，检查新镜像的详细信息，如下所示： |
|  | ``` |
|  | jdoe@u22s1:~$ docker images |
|  | REPOSITORY                     TAG       IMAGE ID       CREATED        SIZE |
|  | hello-world                    latest    9c7a54a9a43c   6 months ago   13.3kB |
|  | pynetauto/pynetauto_ubuntu20   latest    39ea52cc1e39   3 years ago    1.69GB |
|  | ``` |
| ⑤ | 通过运行 `hello-world` 命令测试 Docker，该命令将打开一个容器来运行 `hello-world` 程序。 |
|  | ``` |
|  | jdoe@u22s1:~$ docker run hello-world |
|  | Unable to find image 'hello-world:latest' locally |
|  | latest: Pulling from library/hello-world |
|  | 719385e32844: Pull complete |
|  | Digest: sha256:c79d06dfdfd3d3eb04cafd0dc2bacab0992ebc243e083cabe208bac4dd7759e0 |
|  | Status: Downloaded newer image for hello-world:latest |
|  | Hello from Docker! |
|  | *[...为简洁起见省略]* |
|  | ``` |
| ⑥ | 运行 `docker ps -a` 检查 `hello-world` 命令是否成功运行。同时，运行 `docker images` 命令检查已下载的 Docker 镜像。 |
|  | ``` |
|  | jdoe@u22s1:~$ docker ps -a |
|  | CONTAINER ID   IMAGE          COMMAND    CREATED          STATUS                      PORTS     NAMES |
|  | 10744d60f2e1   hello-world    "/hello"   2 minutes ago    Exited (0) 2 minutes ago              boring_bardeen |
|  | jdoe@u22s1:~$ docker images |
|  | REPOSITORY    TAG       IMAGE ID       CREATED        SIZE |
|  | hello-world   latest    9c7a54a9a43c   6 months ago   13.3kB |
|  | ``` |


### ⑤ 启动 Docker 容器实例

要在 bash shell 中启动一个 Docker 容器实例，并使其与容器具有本地服务器目录挂载点，请使用此处所示的精确命令。请务必将本地用户名替换为你自己的用户名。

`jdoe@u22s1:~$` `docker run -it --entrypoint=/bin/bash -v /home/jdoe/mnt/:/home --name pynetauto_ubuntu20 pynetauto/pynetauto_ubuntu20`

`root@05121eddd81b:/#`

以下是此命令的分解说明：

`docker run -it --entrypoint=/bin/bash`：使用 `-i` 和 `-t` 选项运行 Docker，其中入口点为 bash shell。`-i` 表示交互模式，而 `-t` 表示分配一个伪终端。

`-v /home/jdoe/mnt/:/home`：`-v` 与卷（共享文件系统）相关；在此例中，`u22s1` 的 `/home/jdoe/mnt` 目录链接到新 Docker 容器的 `/home` 目录。请相应替换你的用户 ID。

`--name pynetauto_ubuntu20`：`--name` 选项允许你为此容器实例提供一个更有意义的名称。如果未使用 `--name`，Docker 将自动分配一个随机名称。

`pynetauto/pynetauto_ubuntu20`：这是本地镜像池中的实际 Docker 镜像名称。

有关完整的 Docker run 参考，请访问以下站点。URL：[`https://docs.docker.com/engine/reference/run/`](https://docs.docker.com/engine/reference/run/)

### ⑥ 检查 Docker 镜像版本、Python 版本和 Python 模块

检查 `pynetauto_ubuntu20` Docker 容器上安装的 Docker 镜像版本、Python 版本和 Python 模块。

`root@05121eddd81b:/#` `cat /etc/*release`

```
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=20.04
[...为简洁起见省略]
UBUNTU_CODENAME=focal
```

`root@05121eddd81b:/#` `python3 --version`

```
Python 3.8.2
```

`root@05121eddd81b:/#` `pip freeze`

```
aiohttp==3.6.2
[...为简洁起见省略]
yarl==1.5.1
```

大多数命令与 Linux 标准命令相同，其行为应类似于另一台 Linux 机器。但是，基本服务 `systemctl` 或 Linux 标准软件在 Docker 容器实例中不可用；换句话说，你必须在 Docker `镜像构建` 过程中精确指定要安装哪些 Linux 软件。如果你想在现有 Docker 镜像上安装更多软件，可以进行修改。不过，Docker 基础镜像修改主题超出了本书的范围。

### ⑦ 在 Docker 中创建文件并检查连接

在 Docker bash shell 中创建一个名为 `testfile999.txt` 的文件。你将检查它与你的主机 Ubuntu 22 Server 的连接，从而允许你的 Docker Ubuntu 20 Server 与主机 Ubuntu 22 Server 之间进行文件访问。这类似于在现有 Linux 服务器中运行一个虚拟 Linux 服务器，就像虚拟化术语中的嵌套虚拟机一样。

`root@05121eddd81b:/#` `pwd`

```
/
```

`root@05121eddd81b:/#` `touch home/testfile999.txt`

`root@05121eddd81b:/#` `ls /home`

```
testfile999.txt
```

### ⑧ 从容器中分离并检查文件

从容器中分离，并在主机 PC 上检查新创建的文件。使用 Ctrl+P 后跟 Ctrl+Q 从 Docker 容器中分离，返回你的 Linux 主机操作系统。验证 `/home/jdoe/mnt` 文件夹（位于 Linux 服务器目录中）中是否存在 `testfile999.txt` 文件。

`root@05121eddd81b:/#`

`jdoe@u22s1:~$` # 按 'Ctrl+P'，然后按 'Ctrl+Q'

`jdoe@u22s1:~$` `pwd`

```
/home/jdoe # 主机 Ubuntu 22
```

`jdoe@u22s1:~$` `ls /home/jdoe/mnt`

```
testfile999.txt # 文件可从挂载点访问
```

### ⑨ 在主机创建文件并重新附加到 Docker

从你的 Linux 主机，在共享目录下创建一个新文件。然后，重新附加到 Docker 实例，从 Docker 容器实例中检查该文件。当你重新附加到正在运行的 Docker 实例时，可以使用容器 ID 或名称。

`jdoe@u22s1:~$` `sudo touch /home/jdoe/mnt/testfile123.txt`

```
[sudo] password for jdoe:
**************
```

`jdoe@u22s1:~$` `docker ps`

```
CONTAINER ID   IMAGE                          COMMAND       CREATED          STATUS          PORTS                                        NAMES
05121eddd81b   pynetauto/pynetauto_ubuntu20   "/bin/bash"   14 minutes ago   Up 14 minutes   20-22/tcp, 25/tcp, 12020-12025/tcp           pynetauto_ubuntu20
```

`jdoe@u22s1:~$` `docker attach pynetauto_ubuntu20`

`root@05121eddd81b:/#` `ls /home`

```
testfile123.txt  testfile999.txt
```

### ⑩ 停止并退出 Docker

要停止并退出 Docker，请按 Ctrl+D 或输入 `exit`。这将停止并退出当前登录的 Docker 容器。

`root@05121eddd81b:/#` `exit`

```
exit
```

`jdoe@u22s1:~$` `docker ps -a`

```
CONTAINER ID   IMAGE                          COMMAND       CREATED          STATUS                     PORTS     NAMES
05121eddd81b   pynetauto/pynetauto_ubuntu20   "/bin/bash"   16 minutes ago   Exited (130) 6 seconds ago             pynetauto_ubuntu20
10744d60f2e1   hello-world                    "/hello"      35 minutes ago   Exited (0) 35 minutes ago              boring_bardeen
```

### ⑪ 重新启动已停止的 Docker 实例

要重新启动已停止的 Docker 实例，请使用 `docker start instance_name` 命令。检查状态并重新附加到 Docker 实例。

`jdoe@u22s1:~$` `docker start pynetauto_ubuntu20`

```
pynetauto_ubuntu20
```

`jdoe@u22s1:~$` `docker ps -a`

```
CONTAINER ID   IMAGE                          COMMAND       CREATED          STATUS                     PORTS                                        NAMES
05121eddd81b   pynetauto/pynetauto_ubuntu20   "/bin/bash"   18 minutes ago   Up 6 seconds                20-22/tcp, 25/tcp, 12020-12025/tcp           pynetauto_ubuntu20
10744d60f2e1   hello-world                    "/hello"      37 minutes ago   Exited (0) 37 minutes ago                                                boring_bardeen
```

`jdoe@u22s1:~$` `docker attach pynetauto_ubuntu20`

`root@05121eddd81b:/#`


| ⑫ | 要清理非运行中的 Docker 实例并保持环境整洁，请运行 `docker system prune` 命令。你正在清理之前创建的 `hello-world` 镜像。此操作不会删除镜像——你将在下一步中执行此操作。

```
root@05121eddd81b:/# read escape sequence # 'Ctrl+P', then 'Ctrl+Q'
jdoe@u22s1:~$ docker system prune
警告！这将移除：
- 所有已停止的容器
- 所有未被至少一个容器使用的网络
- 所有悬空镜像
- 所有悬空构建缓存
你确定要继续吗？[y/N] y
已删除的容器：
10744d60f2e149645e3f50c5a7b852b1b2ffde01ee65dc1a20283fbbe0e03b9b
总回收空间：0B
jdoe@u22s1:~$ docker ps -a
CONTAINER ID   IMAGE                          COMMAND       CREATED          STATUS          PORTS                                        NAMES
05121eddd81b   pynetauto/pynetauto_ubuntu20   "/bin/bash"   20 minutes ago   Up 2 minutes    20-22/tcp, 25/tcp, 12020-12025/tcp           pynetauto_ubuntu20
```

| ⑬ | 要删除 Docker 镜像，请使用 `docker rmi image_name:version`。在此任务结束时，你的环境中应仅保留 `pynetauto_ubuntu20` 容器镜像，以供下一个实验使用。

```
jdoe@u22s1:~$ docker images
REPOSITORY                       TAG       IMAGE ID       CREATED        SIZE
hello-world                      latest    9c7a54a9a43c   6 months ago   13.3kB
pynetauto/pynetauto_ubuntu20     latest    39ea52cc1e39   3 years ago    1.69GB
jdoe@u22s1:~$ docker rmi hello-world:latest
Untagged: hello-world:latest
Untagged: hello-world@sha256:c79d06dfdfd3d3eb04cafd0dc2bacab0992ebc243e083cabe208bac4dd7759e0
Deleted: sha256:9c7a54a9a43cca047013b82af109fe963fde787f63f9e016fdc3384500c2823d
Deleted: sha256:01bb4fce3eb1b56b05adf99504dafd31907a5aadac736e36b27595c8b92f07f1
jdoe@u22s1:~$ docker images
REPOSITORY                     TAG     IMAGE ID       CREATED      SIZE
pynetauto/pynetauto_ubuntu20   latest  39ea52cc1e39   3 years ago  1.69GB
```

太棒了！你已经掌握了基本的 Docker 操作流程。现在可以进入下一个实验，你将深入学习如何使用 Docker 镜像服务器发送电子邮件。

## 实验 2：使用 Docker 的 Sendmail Python 实验

现在你已经熟悉了 Docker，你将学习如何利用 Docker 的优势来运行你的 Python 脚本。在本实验中，你将使用 `pynetauto/pynetauto_ubuntu20` 最新 Docker 容器中预装的 Sendmail，并通过 Python 脚本发送一封测试邮件。然后，你将学习编写一个 Python 脚本来监控拓扑中某台设备的 CPU 使用率。当使用率超过黄色水位线时，你的 Python 脚本将向你的邮箱发送一封邮件警报。首先，让我们在你的 Docker 镜像上配置好 Sendmail。为了让 Sendmail 在你的 Docker 容器中正常工作，需要预先安装并配置好 Sendmail，并且必须开放 25 端口用于 SMTP 流量。此外，为了接收测试邮件，你需要在 SMTP 服务器端降低你的电子邮件账户的安全级别。在本示例中，我们使用 Gmail 账户进行演示，你可以按照步骤操作以达到相同效果。如果你已经有一个正在运行的 Exchange 服务器，你可以将公共电子邮件账户替换为你内部的 PoC 实验室电子邮件账户。

### 实验前提条件

为了使 Sendmail 实验能够正常运行，你需要准备两个测试电子邮件账户。一个用于通过 Docker 镜像的 Sendmail 服务，使用 Python 的 `smtplib` 库发送邮件；另一个用于接收邮件。这可以是任何免费的电子邮件服务提供商。我可以使用两个 Gmail 测试账户，但为了让事情更有趣一些，我将使用一个启用了应用密码的 Gmail 账户作为发件人账户，并使用一个 Yahoo 账户来接收发送的邮件。请将测试账户替换为你自己的账户，并仔细按照以下说明获取你的 Gmail 应用密码。注意，要获取应用密码，你必须先在 Gmail 账户上启用多因素身份验证。请按照说明操作。

> **警告**：本实验需要两个测试电子邮件账户

我在不同的公共电子邮件服务（Gmail 和 Yahoo Mail）上设置了两个测试账户。要跟着操作，你可以在每个电子邮件服务提供商处使用你的详细信息创建一个账户。或者，你也可以仅在 Gmail 服务上创建两个测试账户。

以下是我的测试电子邮件：

- Gmail 账户：`pynetauto1@gmail.com` # 替换此发件人邮箱
- Yahoo Mail 账户：`pynetauto@yahoo.com` # 替换此收件人邮箱

请将这些电子邮件替换为你自己的测试电子邮件账户别名。

在本书的初版中，你使用了“安全性较低的应用”功能来执行 Docker Sendmail Python 电子邮件测试，但自 2022 年 5 月 30 日起，Google 不再支持仅使用用户名和密码登录 Google 账户的第三方应用或设备。为了解决这个问题，你必须在你的 Gmail 账户上启用多因素身份验证（MFA）以增强其安全性，然后使用应用密码方法生成密钥，以便能够从你的账户发送电子邮件。

以下是在你的 Gmail 账户上启用 MFA 并为你的 Python 应用程序在 Docker 的 Sendmail 服务上进行测试创建应用密码（通行密钥）的步骤。

要在你的 Gmail 账户上启用 MFA，请按照以下步骤操作：

| **#** | **任务** |
| --- | --- |
| ① | 登录你的 Google 账户：[`https://myaccount.google.com/`](https://myaccount.google.com/) |
| ② | 找到两步验证。查找“登录 Google”部分。在此部分下，找到并点击“两步验证”。 |
| ③ | 开始设置。你可能需要重新输入你的 Gmail 密码以确认。点击“开始设置”以开始设置两步验证。 |
| ④ | 输入电话号码。在用于验证的电话号码提示处，输入你的手机号码，并选择你是希望通过短信还是电话接收验证码。 |
| ⑤ | 验证你的电话号码。Google 会向你提供的电话号码发送一个验证码。 |
| ⑥ | 输入此验证码以验证你的手机。 |
| ⑦ | 启用两步验证。一旦你的手机验证通过，你就可以开启两步验证。按照屏幕上的说明为你的账户启用此功能。 |
| ⑧ | 访问安全设置。登录后，转到“管理我的 Google 账户”，然后从左侧边栏中选择“安全性”。你可能需要重新输入密码进行安全验证。 |

**参考网址：** [`https://support.google.com/accounts/answer/185839?hl=zh-Hans&co=GENIE.Platform%3DDesktop`](https://support.google.com/accounts/answer/185839?hl=en&co=GENIE.Platform%253DDesktop)

启用两步验证后，你必须为你的 Docker Sendmail Python 应用程序创建一个应用密码（也称为特定于应用的密码），因为这些应用程序不直接支持 MFA。请按照以下步骤操作。

| **#** | **任务** |
| --- | --- |


## ① 转到“管理你的 Google 账户”，使用搜索栏搜索“应用密码”，并在搜索结果中出现时选择它，如图 7-2 所示。

![](img/563130_2_En_7_Fig2_HTML.jpg)
Google 账户首页的截图。搜索栏中有文本“应用密码”。下面的两个结果包括“安全性中的应用密码”和“网络和应用活动”。
图 7-2 在你的 Google 账户中搜索“应用密码”

## ② 当“应用密码”窗口打开时，为你的应用密码输入一个名称。我将其命名为 `Docker_Sendmail_Python_App`，但你可以选择任何有意义的名称（参见图 7-3）。

![](img/563130_2_En_7_Fig3_HTML.jpg)
Google 账户下应用密码页面的截图。上方有描述和说明。下方文字显示“你没有任何应用密码，要创建新的特定于应用的密码，请在下方为其输入名称。”应用名称字段显示“Docker Send mail Python App”。
图 7-3 命名应用密码

## ③ 创建应用名称后，你可以点击“创建密码”按钮来生成你的应用密码。此密码仅显示一次，因此请务必记录此信息以备后用。这是你的 Sendmail 电子邮件脚本从发件人账户触发 SMTP 电子邮件触发所需的信息（参见图 7-4）。

![](img/563130_2_En_7_Fig4_HTML.jpg)
一个标题为“已生成应用密码”的对话框截图。设备的应用密码位于一个框内。下方是关于如何使用该密码的说明，以及一个“完成”按钮。
图 7-4 生成应用密码

## ④ 现在你可以返回你的电子邮件首页，继续完成实验任务（参见图 7-5）。

![](img/563130_2_En_7_Fig5_HTML.jpg)
Google 应用下拉菜单的截图。Gmail 图标被高亮显示。
图 7-5 返回你的 Gmail 首页

现在是时候开始本实验的实践部分了。

| **#** | **任务** |
| --- | --- |
| ① | 如果你按照前面的步骤完成了 Docker 安装，那么你应该拥有名为 `pynetauto_ubuntu20` 的 Docker 镜像。此外，之前的 Docker 容器当前正在此环境中运行，如下所示。 |
| | `jdoe@u22s1:~$` `docker images` |
| | `REPOSITORY TAG IMAGE ID CREATED SIZE` |
| | `pynetauto/pynetauto_ubuntu20 latest 39ea52cc1e39 3 years ago 1.69GB` |
| | `jdoe@u22s1:~$` `docker ps -a` |
| | `CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES` |
| | `05121eddd81b pynetauto/pynetauto_ubuntu20 "/bin/bash" 44 minutes ago Up 26 minutes 20-22/tcp, 25/tcp, 12020-12025/tcp pynetauto_ubuntu20` |
| ② | 通过重新运行以下命令启动一个新的 Docker 实例。让 ID 为 `05121eddd81b` 的旧 Docker 实例继续运行。在此处创建一个新的 Docker 实例。当新的 Docker 实例启动时，你将使用新的容器 ID 登录到新 Docker 实例的 bash shell，并准备好开始真正的实验。 |
| | `jdoe@u22s1:~$` `docker run -it --entrypoint=/bin/bash -v /home/jdoe/mnt/:/home --name pynetauto_ubuntu20sendmail pynetauto/pynetauto_ubuntu20` |
| | `root@22ac05fa791a:/#` |
| ③ | 检查端口 25 是否处于监听模式。使用 `netstat –tuna` 命令检查开放端口。没有返回任何结果，因此看起来你需要配置 Sendmail 并在此 Docker 实例或机器上开放端口 25。 |
| | `root@22ac05fa791a:/#` `netstat -tuna` |
| | `Active Internet connections (servers and established)` |
| | `Proto Recv-Q Send-Q Local Address Foreign Address State` |
| | 此外，通过快速运行 `apt install Sendmail` 来检查 Sendmail 的安装状态；它应该已经安装好了。与真实的 Linux 主机不同，Docker 容器不允许你使用标准的 `systemctl` 命令检查 Sendmail，但它允许你使用其他命令。使用这些命令之一来检查 Sendmail 的安装情况。 |
| | `root@22ac05fa791a:/#` `apt install sendmail` |
| | `Reading package lists... Done` |
| | `Building dependency tree` |
| | `Reading state information... Done` |
| | `sendmail is already the newest version (8.15.2-18).` |
| | `0 upgraded, 0 newly installed, 0 to remove, and 2 not upgraded.` |
| | `root@22ac05fa791a:/#` `ps aux | grep sendmail` |
| | `root 52 0.0 0.0 3312 732 pts/0 S+ 14:00 0:00 grep --color=auto sendmail` |
| | `root@22ac05fa791a:/#` `service sendmail status` |
| | `MSP: is run via cron (20m)` |
| | `MTA: is not running` |
| | `QUE: Same as MTA` |
| ④ | 现在你将在 Docker 容器实例上配置 Sendmail。执行 `sendmailconfig` 命令。当提示确认 (Y) 时，按 Y，然后按三次 Enter 键。在第二次按 Y 之后，文件更新可能需要一些时间，请耐心等待。完成后，继续重新加载 Sendmail 服务以使更改生效。 |
| | `root@22ac05fa791a:/#` `sendmailconfig` |
| | `Configure sendmail with the existing /etc/mail/sendmail.conf? [Y]` `Y` |
| | `Reading configuration from /etc/mail/sendmail.conf.` |
| | `*[... 为简洁起见省略]*` |
| | `Configure sendmail with the existing /etc/mail/sendmail.mc? [Y]` `Y` `# may take a few minutes` |
| | `Updating sendmail environment ...` |
| | `*[... 为简洁起见省略]*` |
| | `Reload the running sendmail now with the new configuration? [Y]` `Y` |
| | `Reloading sendmail ...` |
| ⑤ | 使用以下命令检查 Sendmail 相关的目录是否已在 Docker 上成功创建： |
| | `root@22ac05fa791a:/#` `ls /usr/sbin/send*` |
| | `/usr/sbin/sendmail /usr/sbin/sendmail-msp /usr/sbin/sendmail-mta /usr/sbin/sendmailconfig` |
| ⑥ | 再次运行 `netstat –tuna` 命令以确认端口 25 处于监听模式。 |
| | `root@22ac05fa791a:/#` `netstat -tuna` |
| | `Active Internet connections (servers and established)` |
| | `Proto Recv-Q Send-Q Local Address Foreign Address State` |
| | `tcp 0 0 127.0.0.1:587 0.0.0.0:* LISTEN` |
| | `tcp 0 0 127.0.0.1:25 0.0.0.0:* LISTEN` |


| ⑦ | 回到你的 Docker 实例；你将使用两种不同的邮件发送方法，通过简单的 Python 脚本向自己发送两封测试邮件。首先，创建一个 Python 文件并复制以下脚本的内容，该脚本使用了 `email.mime.text` 和 Linux 子进程。将测试电子邮件地址更新为你的电子邮件地址。

```bash
root@22ac05fa791a:/# cd /home
root@22ac05fa791a:/# nano docker_sendmail_01.py
root@22ac05fa791a:/# cat docker_sendmail_01.py
```

```python
# This email app uses Sendmail with Gmail App password
# to send Python test emails to recipients. Use with care.
import smtplib
from email.mime.text import MIMEText
sender_email = "pynetauto1@gmail.com"  # Gmail with App password
recipient_email = "pynetauto@yahoo.com"  # Recipient email for testing
subject = "Docker Sendmail Python Email App Test #01"
body = (
    "This is a test email sent using Docker Sendmail Python Email Application utilizing. "
    "Gmail's SMTP server with app passwords. You can safely discard this test email. Thank!"
)
# Create the email message
msg = MIMEText(body)
msg["From"] = sender_email
msg["To"] = recipient_email
msg["Subject"] = subject
# Gmail SMTP server configuration
smtp_server = "smtp.gmail.com"
smtp_port = 587  # Gmail SMTP port
# Your Gmail account credentials
gmail_user = sender_email
gmail_password = "wxwdlietjejemdtm"  # Replace with your app password
try:
    # Connect to Gmail's SMTP server
    server = smtplib.SMTP(smtp_server, smtp_port)
    server.starttls()  # Enable TLS encryption
    server.login(gmail_user, gmail_password)  # Log in to your Gmail account
    # Send email
    server.sendmail(gmail_user, recipient_email, msg.as_string())
    print("Email sent using Gmail's SMTP server with app passwords!")
    # Quit the server
    server.quit()
except Exception as e:
    print(f"Something went wrong: {str(e)}")
    print("Your requested task has been completed!")
```

| ⑧ | 完成脚本后，从你的 Docker 实例运行它。发送电子邮件会有轻微延迟。等待大约两到五分钟，邮件就会被发送出去（见图 7-6）。

```bash
root@22ac05fa791a:/home# python3 docker_sendmail_01.py
Email sent using Gmail's SMTP server with app passwords!
Your requested task has been completed!
```

脚本运行后，前往你的发件人电子邮件帐户并检查 `已发送` 文件夹。

![](img/563130_2_En_7_Fig6_HTML.jpg)

一张 Gmail 网页的截图，其中选中了已发送文件夹。阅读窗格中有一封主题为“Docker Send mail Python Email App test number 01”的电子邮件。一个弹出窗口列出了发件人电子邮件 ID、收件人电子邮件 ID、日期、主题和邮寄详情。

图 7-6 检查发件人的 Gmail 已发送文件夹

| ⑨ | 前往你的收件人电子邮件帐户的收件箱或垃圾邮件文件夹。我使用了一个 Yahoo 测试帐户，它收到了邮件并将其保存到了 `垃圾邮件` 文件夹（见图 7-7）。

![](img/563130_2_En_7_Fig7_HTML.jpg)

一张 Yahoo 邮件网页的截图，其中选中了垃圾邮件文件夹。阅读窗格中有一封主题为“Docker Send mail Python Email App test number 01”的电子邮件和一条测试邮件消息。

图 7-7 检查收件人的 Yahoo 垃圾邮件文件夹

| ⑩ | 你将继续使用同一个 Docker 实例，因此使用 `Ctrl+P` 后跟 `Ctrl+Q` 退出 Docker 实例，使其在后台保持运行。

```bash
root@22ac05fa791a:/home# read escape sequence # Press 'Ctrl+P' followed by 'Ctrl+Q'
jdoe@u22s1:~ $
```

如果你已经使用 Docker 的 Sendmail Python 应用中集成的 Python `smtplib` 模块，成功从你的 Gmail 向另一个账户发送了一封测试邮件，那么你现在已经具备了在 GNS3 网络实验室中利用此功能并将其应用于网络设备的能力。接下来，你将进入更有趣的领域，尽情享受乐趣——是时候进一步探索和实验了！

## 实验 3：在 Docker 中开发 Sendmail 邮件通知脚本

在本实验中，你的目标是开发一个 Python 监控脚本，该脚本主动监控 `SW1` 开放套接字的可达性（本演示使用端口 22），并在交换机变得不可达时触发邮件通知，从而有效模拟链路中断。在实际场景中，这些邮件告警通常会通过 SNMP 监控服务器路由到 7x24 小时的服务台团队。此外，在复杂的 IT 环境中，这些通知可以在 IT 企业工单系统或 ITSM 系统中启动自动化的案例记录。与这些系统的集成依赖于 API 调用来实现无缝的工单创建。支持此类集成的知名 ITSM 工具包括 ServiceNow、Jira Service Management、Zendesk、BMC Helix ITSM 和 Autotask，它们通过 API 实现自动化，以进行高效的事件管理。此外，你还深入了解了企业网络和系统监控领域，重点介绍了 SolarWinds、PRTG Network Monitor、Nagios、Zabbix、ManageEngine OpManager、ScienceLogic 和 LogicMonitor 等主要厂商。这些行业领导者提供基于云和本地解决方案的全面监控工具套件，每个工具在网络和系统监控方面都有特定的优势。例如，SolarWinds 在网络性能监控方面表现出色，而 LogicMonitor 则专注于基于云的监控解决方案。理解和利用监控工具的能力对于优化企业网络自动化至关重要。掌握企业网络自动化需要深入理解 ITSM 和网络监控工具，因为它们之间存在协同关系。精通这些工具使专业人员能够有效地简化操作。因此，按照自己的节奏投入时间学习和理解这些工具的复杂性，为在企业网络自动化领域脱颖而出奠定了坚实的基础。

本实验中的所有任务均在 Docker 环境中执行，让你在实际环境中体验 Docker 的功能。基于之前的实验，你将编写一个功能性的套接字监控工具，每六秒检查一次 SSH 服务的可用性。如果套接字连续十次检查均不可用（即离线 60 秒），脚本将通过 Sendmail 向指定的测试邮件收件箱触发邮件通知。该脚本将持续监控套接字，直到你停止应用程序。可选地，此类应用程序可以在 Linux 系统上作为后台任务运行，或者使用 cron 作业在指定时间调度运行。搭建实验室的美妙之处在于它为你提供了探索和测试各种概念的自由。本书中展示的内容仅仅触及了你可以使用 Python 和其他基于 Python 的自动化工具在网络中实现自动化的皮毛。

每个人都有其独特的背景和视角，这会影响他们思考、研究以及应对特定工作挑战的方式。这种多样性在编写代码时激发了创造力。你擅长的领域可能与你的同行不同。在编码中，很少有绝对正确或错误的答案；更多的是关于建议和偏好。保持开放的心态并培养你的想象力至关重要。思考你想用 Python 实现什么，无论是在工作还是学习中。虽然有专门为 SNMP 监控、API 集成、邮件通知和自动工单记录量身定制的复杂工具，但通过你的代码创建这些基础工具，可以让你更深入地了解它们在 IT 生态系统中的功能。

想象一下，处理一个出现链路抖动（link flap）且需要定期监控的设备。网络中的“链路抖动”描述的是网络连接（如以太网链路或接口）在活跃（up）和非活跃（down）状态之间快速重复切换的情况。这可能是由物理故障、配置错误、硬件问题、ISP 维护工作或网络协议问题等各种原因引起的。你不想整天或整夜盯着控制台消息。相反，创建一个简单的脚本，记录事件，并设置脚本通过邮件通知提醒相关人员。让我们探索如何轻松实现这一点。

| # | 任务 |
| --- | --- |
| ① | 您将继续在上一节的 Docker 实例中工作。如果您已停止或脱离该 Docker 实例，请重新连接到该 Docker 实例。以下示例展示了如何检查并重新连接到正在运行的 Docker 实例：`jdoe@u22s1:~ $` `docker ps -a`<br>`CONTAINER ID   IMAGE                          COMMAND       CREATED        STATUS             PORTS                                NAMES`<br>`22ac05fa791a   pynetauto/pynetauto_ubuntu20   "/bin/bash"   9 hours ago    Up About an hour   20-22/tcp, 25/tcp, 12020-12025/tcp   pynetauto_ubuntu20sendmail`<br>`05121eddd81b   pynetauto/pynetauto_ubuntu20   "/bin/bash"   10 hours ago   Up 10 hours        20-22/tcp, 25/tcp, 12020-12025/tcp   pynetauto_ubuntu20`<br>`jdoe@u22s1:~ $` `docker attach pynetauto_ubuntu20sendmail`<br>`root@22ac05fa791a:/home#` |
| ② | 为简单起见，在 `/home` 目录下创建一个名为 `monitoring` 的新目录，该目录已映射到您的主机 Linux。`root@22ac05fa791a:/home#` `mkdir /home/monitoring && cd /home/monitoring`<br>`root@22ac05fa791a:/home/monitoring#` `pwd`<br>`/home/monitoring` |
| ③ | 现在，创建两个空的 Python 文件，一个用于脚本，另一个用于电子邮件消息。`root@22ac05fa791a:/home/monitoring#` `touch monitor_sw1.py send_email.py`<br>`root@22ac05fa791a:/home/monitoring#` `ls`<br>`monitor_sw1.py  send_email.py` |
| ④ | 以下是我经常用来检查 SSH 端口（端口 22）的套接字检查脚本。如果您的设备上打开了其他端口，例如端口 23（Telnet）、69（TFTP）或 80（HTTP），也可以在此示例中替换它们。但是，您已经知道端口 22 是拓扑中所有 Cisco 设备上的开放端口；因此，此脚本将检查端口 22。使用这个基本的端口检查脚本以及您从之前的练习中学到的知识，您将重写代码并将其应用于解决您的挑战。`root@22ac05fa791a:/home/monitoring#` `nano check_port_22.py`<br>`root@22ac05fa791a:/home/monitoring#` `cat check_port_22.py`<br>```python<br>import socket<br><br>IP_ADDRESS = '192.168.127.101'  # 设备 IP 地址<br>PORT_TO_CHECK = 22  # 要检查的端口号<br>TIMEOUT = 3  # 连接超时时间（秒）<br><br>def check_port(ip, port):<br>    try:<br>        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:<br>            s.settimeout(TIMEOUT)  # 设置套接字超时<br>            s.connect((ip, port))  # 连接到 IP 和端口<br>            print(f"Port {port} is open on {ip}. This device is on the network.")  # 成功消息<br>    except socket.error:<br>        print(f"Port {port} is closed on {ip}. FAILED to reach the device. Check connectivity.")  # 错误消息<br>        exit()  # 失败时退出应用程序<br><br>def check_port_22():<br>    check_port(IP_ADDRESS, PORT_TO_CHECK)  # 检查指定 IP 上的端口 22<br><br>if __name__ == "__main__":<br>    check_port_22()  # 运行端口检查函数<br>``` |
| ⑤ | 现在，在 nano 文本编辑器中打开 `monitor_sw1.py`，开始创建您的 Python 应用程序。虽然脚本可供下载，但剪切和粘贴代码似乎可以节省时间。然而，在现实世界中，事情很少如此简单。通常，您需要手动输入所有代码并自行测试，除非您的公司已聘请承包商编写完整且功能正常的应用程序。因此，请按照脚本操作并输入每一行代码。代码附有内联解释，以指导您完成这个主脚本。`root@22ac05fa791a:/home/monitoring#` `nano monitor_sw1.py`<br>`root@22ac05fa791a:/home/monitoring#` `cat monitor_sw1.py`<br>```python<br>import socket<br>import time<br>from datetime import datetime<br>from send_email import send_email  # 导入 send_email 函数<br><br>IP_ADDRESS = "192.168.127.101"  # 设备 IP 地址<br>PORT = 22  # 要检查的端口号<br>TIMEOUT = 3  # 套接字连接超时<br>MAX_CHECKS = 10  # 发送邮件前最大检查次数<br><br>def check_sw1():<br>    checks_passed = 0  # 成功检查计数器<br>    while checks_passed < MAX_CHECKS:<br>        with open('./monitoring_logs.txt', 'a') as f:  # 以追加模式打开日志文件<br>            try:<br>                with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:<br>                    s.settimeout(TIMEOUT)<br>                    s.connect((IP_ADDRESS, PORT))<br>                    checks_passed = 0  # 成功时重置检查计数<br>                    f.write(f"{datetime.now().strftime('%Y-%m-%d %H:%M:%S')} Port {PORT} is open\n")<br>                    print(f"Port {PORT} is open")  # 端口开放的日志消息<br>                    time.sleep(3)  # 等待下一次检查<br>``` |

| 步骤 | 操作说明 |
| :--- | :--- |
| ⑥ | 出于谨慎和礼貌，检查您的 Docker 实例（与主机 `192.168.127.20` 相同）和 `SW1`（`192.168.127.101`）之间的连通性。<br>在 Docker 实例上：<br>`root@22ac05fa791a:/home/monitoring#` `ping -c 4 192.168.127.101`<br>`PING 192.168.127.101 (192.168.127.101) 56(84) bytes of data.`<br>`64 bytes from 192.168.127.101: icmp_seq=1 ttl=254 time=13.7 ms`<br>`64 bytes from 192.168.127.101: icmp_seq=2 ttl=254 time=11.6 ms`<br>`64 bytes from 192.168.127.101: icmp_seq=3 ttl=254 time=30.7 ms`<br>`64 bytes from 192.168.127.101: icmp_seq=4 ttl=254 time=9.55 ms`<br>*[为简洁起见，省略部分内容]*<br>在 `SW1` 上：<br>`SW1#` `ping 192.168.127.20`<br>`Type escape sequence to abort.`<br>`Sending 5, 100-byte ICMP Echos to 192.168.127.20, timeout is 2 seconds:`<br>`.!!!!`<br>`Success rate is 80 percent (4/5), round-trip min/avg/max = 5/6/8 ms` |
| ⑦ | 现在您将编写一个 `smtplib` Python 模块文件，以便主脚本可以导入此自定义模块并使用 Sendmail 发送故障通知电子邮件。这是脚本的电子邮件部分。通过将脚本分解为多个功能部分，您可以保持代码整洁且更易于管理。<br>`root@22ac05fa791a:/home/monitoring#` `nano send_email.py`<br>`root@22ac05fa791a:/home/monitoring#` `cat send_email.py`<br>```python<br>import smtplib<br>from email.mime.text import MIMEText<br><br>def send_email():<br>    # 电子邮件详情<br>    sender_email = "pynetauto1@gmail.com"<br>    recipient_email = "pynetauto@yahoo.com"<br>    subject = " SW1 not reachable for more than 60 seconds !"<br>    body = ("SW1 is not reachable. Please investigate." )<br>    # 构建电子邮件消息<br>    msg = MIMEText(body)<br>    msg["From"] = sender_email<br>    msg["To"] = recipient_email<br>    msg["Subject"] = subject<br>    # SMTP 服务器配置<br>    smtp_server = "smtp.gmail.com"<br>    smtp_port = 587<br>    gmail_user = sender_email<br>    gmail_password = "wxwdlietjejemdtm"  # 替换为您的应用密码<br>    try:<br>        # 建立到 SMTP 服务器的连接<br>        with smtplib.SMTP(smtp_server, smtp_port) as server:<br>            server.starttls()  # 启用 TLS 加密<br>            server.login(gmail_user, gmail_password)  # 登录 Gmail 帐户<br>            server.send_message(msg)  # 发送电子邮件消息<br>            print("Failure notification email sent by Docker Sendmail!")<br>    except Exception as e:<br>        print(f"Something went wrong: {str(e)}")<br>``` |
| ⑧ | 创建主监控脚本和辅助电子邮件脚本后，使用以下命令从 Docker 实例运行主应用程序。一旦您在屏幕上看到消息，就可以让脚本持续运行。<br>`root@22ac05fa791a:/home/monitoring#` `python3 monitor_sw1.py`<br>`Port 22 is open`<br>`Port 22 is open`<br>`Port 22 is open`<br>*[持续运行中]* |
| ⑨ | 接下来，登录到 `SW1` 的控制台（`192.168.127.101`），并通过执行 `shut` 命令快速关闭上行链路端口 `Gi0/0`。然后等待大约 120 秒。<br>`SW1(config)#` `interface Gi0/0`<br>`SW1(config-if)#` `shut`<br># 等待大约 2 分钟<br>大约两分钟后，通过执行 `no shut` 命令再次打开 `SW1` 上的端口 22，使 SSH 端口恢复开放状态。<br>`SW1(config-if)#` `no shut` |
| ⑩ | 返回到 Docker 实例控制台屏幕；您会注意到类似以下的输出。当您看到 `Port 22 is open` 消息时，使用 `Ctrl+Z` 组合键暂停应用程序，如下所示。您已将端口检查间隔设置为三秒，并在循环中加入了三秒的暂停。此外，脚本有一个最大等待计数器为 10，这意味着如果端口关闭超过 60 秒且未恢复，主脚本 `monitor_sw1.py` 将触发 `send_email.py`。因此，此操作将持续进行，每 60 秒发送一封电子邮件，直到您恢复 `SW1` 上的 GigabitEthernet 0/0 端口。端口恢复运行后，脚本将恢复对 `SW1` 上端口 22 状态的定期检查。只要端口 22 保持开放（up）并在短时间内恢复，电子邮件触发器就不会被激活。<br>`root@22ac05fa791a:/home/monitoring#` `python3 monitor_sw1.py`<br>`Port 22 is open`<br>`Port 22 is open`<br>`Port 22 is open`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Sending failed email notification` # 由 `monitor_sw1.py` 输出<br>`Failure notification email sent by Docker Sendmail!` # 由 `send_email.py` 输出<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed`<br>`Port 22 is closed` |

|   | `Port 22 is closed``Port 22 is closed``Port 22 is closed``Port 22 is closed``Port 22 is closed``Sending failed email` `notification # 由 monitor_sw1.py 输出``Failure notification email sent by Docker Sendmail! # 由 send_email.py 输出``Port 22 is closed``Port 22 is closed``Port 22 is closed``Port 22 is open  # 检测到端口 22 开放，现在执行持续检查``Port 22 is open``Port 22 is open``Port 22 is open``Port 22 is open``...`**^Z** `# 按 'Ctrl+Z' 停止应用程序。``[2]+  Stopped                 python``3 monitor_sw1.py``root@22ac05fa791a:/home/monitoring#` |

| ⑪ | 检查您收件人电子邮件帐户的 `Spam` 文件夹。如果您让接口关闭了两分钟，您应该会收到两封电子邮件通知，如图 7-8 所示。![](img/563130_2_En_7_Fig8_HTML.jpg)Yahoo 邮件中垃圾邮件文件夹的截图。有两封未读邮件，主题为“S W 1 超过 60 秒不可达”。图 7-8 检查在垃圾邮件文件夹中收到的故障邮件 |

| ⑫ | 同时，检查您的发件人电子邮件帐户。您应该会看到两封间隔一分钟发送的电子邮件通知（见图 7-9）。![](img/563130_2_En_7_Fig9_HTML.jpg)Gmail 中已发送文件夹的截图。阅读窗格中有两封电子邮件，主题为“S W 1 超过 60 秒不可达”。电子邮件内容为“S W 1 不可达，请调查，谢谢”。图 7-9 在发件人的“已发送”文件夹中检查故障邮件 |

| ⑬ | 监控活动已存储在 `monitoring_logs.txt` 文件中，方便您查看。如果在 Linux 中作为后台作业或计划任务执行，此脚本能够实现多样化的网络设备监控。它易于适应各种监控任务，并且由于 Docker 的轻量级特性（作为一个资源高效的实体运行），仅占用系统资源的一小部分。**这一特性符合 Docker 的本质，它像寄生虫一样运作，不要求整个操作系统或大量资源。** 这种效率促成了 Kubernetes 近年来的日益普及，并预示着它在不断发展的多云环境格局中持续取得成功。`root@22ac05fa791a:/home/monitoring#` **ls -lh monitoring***`-rw-r--r-- 1 root root 7.4K Nov 19 02:10 monitoring_logs.txt``root@22ac05fa791a:/home/monitoring#` **cat monitoring_logs.txt**`2023-11-18 23:58:38 Port 22 is closed``2023-11-18 23:58:44 Port 22 is closed`*[为简洁起见，省略部分内容]*`2023-11-19 01:27:06 Port 22 is open``2023-11-19 01:27:09 Port 22 is open` |

| ⑭ | 按 `Ctrl+P` 键，然后按 `Ctrl+Q` 键从 Docker 实例中分离。这将使脚本持续运行。要停止脚本，请按 `Ctrl+Z`；要退出 Docker 实例，请键入 `exit` 并按 `Enter` 键，或使用 `Ctrl+D` 键退出。您也可以使用 `docker stop <container>` 来优雅地关闭容器实例。现在您应该已返回主机 Linux 机器，准备进行下一个激动人心的 Python 练习。`jdoe@u22s1:~ $` |

想象一下，现在是周五下午 5 点，你的老板交给你一项任务：监控一个不可靠的网络设备，比如路由器、交换机或防火墙。如果这个设备断连，将对公司的运营造成严重影响，因为你们是一家在线购物公司。你的工作是监控设备，并在发生链路抖动或完全链路故障时及时通知所有利益相关者。如下所示，你在 Docker 实例中运行的脚本可以高效地替你完成网络通信检查。一旦检测到事件，它会触发电子邮件通知。有了这个设置，你可以随时方便地在智能手机上查看邮件，即使是在下班回家的路上或晚饭后。当你下午 5 点离开办公室时，使用 `cron` 来调度脚本，或者将脚本作为后台任务运行，让你的 Python 应用自主处理监控任务。接下来，你将检查自己能否编写一个 Python 监控脚本，通过 API 服务提供商发送短信。

## 实验 4：CPU 利用率监控实验：使用 Twilio 发送短信

在本实验中，你将开发一个 REST API 短信工具。然后，你将编写 Python 代码来监控路由器的 CPU 利用率。当达到某个阈值时，脚本将通过 REST API 调用向你的智能手机发送一条短信。随着较新的网络设备平台以及大多数虚拟和云网络平台开始支持 REST API，理解 REST API 并将其理论应用于实际用例将成为网络自动化中必备的技能之一。本书不讨论如何开始学习 REST API，也不试图全面涵盖该主题；这只是一个让你体验一下的简单示例。不过，你可以从 YouTube 或 LinkedIn 的视频教程开始学习 REST API。大多数教程会要求你安装一个 REST 客户端，例如 `POSTMAN` 或 Visual Studio 的 REST 扩展。如果你有时间，在完成本实验之前，请先访问以下网站进行一些初步阅读。在进行实验任务之前，请先查看图 7-10。

URL: [`https://www.postman.com/`](https://www.postman.com/) (`POSTMAN` REST 客户端)

URL: [`https://marketplace.visualstudio.com/items?itemName=humao.rest-client`](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) (Microsoft Visual Studio 的 REST 客户端)

![](img/563130_2_En_7_Fig10_HTML.jpg)

R2 CPU 利用率监控实验的架构图。主机 PC 包含以太网、VMnet 和 VMware 虚拟化网络，并集成了 Twilio REST API 客户端、`docker`、`u22s1` 和 `R2`。PC 连接到互联网，随后依次连接 Twilio、SMS、SIP 云、PSTN 和电话。

图 7-10

R2 CPU 利用率监控实验使用的设备

## 实验 5：TWILIO 账户创建：安装 Twilio Python 模块并设置短信

在本节中，你将设置一个 Twilio 测试账户，以便免费发送短信。根据维基百科，Twilio 是一家云通信平台即服务公司，允许软件开发人员通过 Twilio 的 Web 服务 API 以编程方式拨打和接听电话、发送和接收短信，以及执行其他通信功能。在此用例中，当你在拓扑中对网络设备进行系统监控时，如果满足特定条件，你需要发送短信通知消息。首先，创建一个账户以获取一个美国测试号码、账户 SID 和授权码；然后在 Python 上安装 Twilio 模块，并编写一条简单的短信发送到你的智能手机号码。之后，你将编写一个 CPU 利用率监控脚本，模拟在安全攻击下的高 CPU 利用率场景，并触发短信通知。首先，设置账户，并将第一条测试消息发送到你的智能手机号码。

| **#** | **任务** |

| --- | --- |

| ① | 前往 Twilio 试用页面并创建一个试用账户以开始使用（见图 7-11）。网址：[`https://www.twilio.com/try-twilio`](https://www.twilio.com/try-twilio)![](img/563130_2_En_7_Fig11_HTML.jpg)Twilio 账户注册页面的截图。表单包含名字、姓氏、电子邮件和密码字段，以及一个接受条款和条件的复选框。左侧列出了 Twilio 的 7 种用途。顶部文字为：免费开始使用 Twilio 构建，无需信用卡。图 7-11Twilio 账户注册 |


|   | 前往您的电子邮件收件箱，找到并打开 Twilio 试用账户验证邮件。点击邮件中的“验证您的电子邮件”按钮以激活账户。接下来，输入您的智能手机号码以接收短信验证码。收到验证码后，输入验证码并验证您的手机。当您进入“欢迎使用 Twilio”页面时，向下滚动并填写产品调查表以完成账户注册（见图 7-12）。![](img/563130_2_En_7_Fig12_HTML.jpg)Twilio 网站上产品调查表的截图。问题包括：您要使用哪个 Twilio 产品、您计划用 Twilio 构建什么、哪个描述最符合您、以及您希望如何用 Twilio 构建。底部是“开始使用 Twilio”按钮。图 7-12Twilio – 填写产品调查以完成账户设置 |

|   | 按照步骤 1 到 5 完成注册。步骤 1-1。Twilio 将为您提供一个美国测试号码用于发送短信。请注意分配给您账户的唯一电话号码（见图 7-13）。![](img/563130_2_En_7_Fig13_HTML.jpg)矩形“获取电话号码”按钮的截图。图 7-13Twilio – 获取电话号码按钮步骤 1-2。编写一条简短消息，并从您的 Twilio 电话号码向您的号码发送一条测试短信。发送一条短信以检查功能。如果注册成功，您应该会收到一条来自您美国 Twilio 号码的短信（见图 7-14）。![](img/563130_2_En_7_Fig14_HTML.jpg)智能手机上一条短信的截图。号码在顶部。消息内容为：从您的 Twilio 试用账户发送，多么美好的一天，这是 Twilio 测试短信号码 01。图 7-14 从 Twilio 试用账户发送的第一条短信 |

|   | 在“请求”部分，您将找到 Twilio 支持的编程语言范围，例如 `curl`、`Java`、`Ruby`、`PHP`、`Python`、`C#` 和 `Node.js`。向下滚动同一页面以访问您的账户信息详情。务必注意，所有三条信息都是正确的。您已设置好一个 Twilio 账户以接收此试用账户 SID 和令牌（见图 7-15）。![](img/563130_2_En_7_Fig15_HTML.jpg)Twilio 上账户信息页面的截图。列出了账户 SID、掩码后的身份验证令牌以及我的 Twilio 电话号码。图 7-15Twilio 账户信息账户 SID：`ACd4a53a28d711420bd6ee19c67ea477e7`身份验证令牌：`ef861c2130126cb336292230741cb52a`我的 Twilio 电话号码：`+13095884935`步骤 1-3。要开始构建应用，请访问启动演示应用 ([`https://www.twilio.com/code-exchange/browser-based-sms-notifications`](https://www.twilio.com/code-exchange/browser-based-sms-notifications)) 以了解更多关于如何使用 Twilio 的信息。或者，访问获取示例代码以了解更多关于 Twilio 的信息：[`https://www.twilio.com/code-exchange/sms-notifications`](https://www.twilio.com/code-exchange/sms-notifications)步骤 1-4。阅读教程：[`https://www.twilio.com/docs/sms/tutorials/how-to-send-sms-messages`](https://www.twilio.com/docs/sms/tutorials/how-to-send-sms-messages)。步骤 1-5。启动并扩展您的应用程序。您可以关闭窗口，因为您已拥有用于 Python 应用程序开发和测试的账户信息。 |

| ② | 要阅读更多关于如何开始使用 Twilio 的内容，请访问以下网站并阅读官方文档。网址：[`https://www.twilio.com/docs/sms/quickstart/python`](https://www.twilio.com/docs/sms/quickstart/python) |

| ③ | 在本实验中，您将在 Docker 实例内工作以隔离该实例，这样它就不会直接影响您的实验环境。使用 Docker，您可以按需删除实例并重新创建任意数量的实例。继续创建另一个 Docker 实例来运行您的 Twilio 实验。

```
jdoe@u22s1:~$ docker run -it --entrypoint=/bin/bash -v  /home/jdoe/mnt/:/home --name pynetauto_ubuntu20twilio pynetauto/pynetauto_ubuntu20
```

| ④ | 为准备 Twilio 短信发送，请在您的 Docker 实例上使用 `pip3` 命令安装 Twilio。由于您是在 Docker 环境中进行评估，因此无需担心与真实 Linux 主机产生软件兼容性问题。

```
root@76bd265d0146:/# pip3 install Twilio
```

*[...为简洁起见省略]*

```
Successfully installed PyJWT-2.8.0 Twilio-8.10.2 aiohttp-3.9.0 aiohttp-retry-2.8.3 aiosignal-1.3.1 async-timeout-4.0.3 frozenlist-1.4.0
```

如果您收到 `bash: snmpwalk: command not found` 错误消息，请从 Docker 会话中分离，返回您的 Ubuntu 主机，先安装 `snmp`，然后再次尝试安装 Twilio。

```
jdoe@u22s1:~$ apt-get install snmp –y
```

| ⑤ | 您将创建两个文件，用于从 Python 脚本发送测试短信。创建一个名为 `credentials.py` 的凭证提供脚本，然后创建一个用于发送短信的 SMS 脚本，名为 `twilio_sms.py`。更新并替换其中的凭证和号码为您自己的。

```
root@76bd265d0146:/# mkdir /home/monitor_cpu && cd /home/monitor_cpu
root@76bd265d0146:/home/monitor_cpu# nano credentials.py
root@76bd265d0146:/home/monitor_cpu# cat credentials.py
```

```
account_sid = "ACd4a53a28d711420bd6ee19c67ea477e7"
auth_token = "ef861c2130126cb336292230741cb52a "
my_smartphone = "+61414123456"  # 替换为您的手机号码
twilio_trial = "+13095884935"  # 替换为您的 Twilio 试用号码
```

| ⑥ | 这是将消息发送到接收短信的智能手机的 SMS 脚本。

```
root@76bd265d0146:/home/monitor_cpu# nano twilio_sms.py
root@76bd265d0146:/home/monitor_cpu# cat twilio_sms.py
```

```
from twilio.rest import Client
from credentials import account_sid, auth_token, my_smartphone, twilio_trial

client = Client(account_sid, auth_token)
my_message = f"High CPU utilization Alert! R2 has reached 99% CPU utilization!"
message = client.messages.create(body=my_message, from_=twilio_trial, to=my_smartphone)
print(message.sid)
```

| ⑦ | 在 Docker 容器命令行中，运行 `python3` 命令来执行 SMS 脚本，以发送您的第一条 Twilio 短信。如果一切设置正确，它将向您的智能手机发送一条短信。

```
root@76bd265d0146:/home/monitor_cpu# python3 twilio_sms.py
SM946cccd303bca5cee7cdcd3e26d2344f
```

| ⑧ | 在您的智能手机上检查短信。您应该会收到一条类似于图 7-16 的短信。![](img/563130_2_En_7_Fig16_HTML.jpg)智能手机上一条短信的截图。号码在顶部。消息内容为：从您的 Twilio 试用账户发送，多么美好的一天，这是 Twilio 测试短信号码 01。图 7-16 收到的测试短信示例 |

如果您已成功在智能手机上收到一条短信，那么您已准备好进行下一个实验。


## 实验 6：基于短信的 CPU 利用率监控实验

现在你已经知道如何使用简单的 Python 脚本向智能手机发送短信，是时候编写一些代码，将之前的代码片段集成到真实世界的模拟场景中了。让我们编写一个简单的网络设备 CPU 监控应用，该应用使用 SNMP v3，能够监控 `R2` 每五分钟间隔的 CPU 利用率水平。你可以使用第三方流量生成器让路由器变得非常繁忙，将 CPU 利用率推高至 90% 以上，但这意味着你必须学习另一个工具才能完成本实验。为了简化操作，你将使用 `debug all` 命令和多个 ping 数据包来推高 `R2` 的 CPU 利用率。没错，你将在 `R2` 上启用所有命令的调试功能，这会将 CPU 利用率提升到 50% 左右。然后，你将通过从其他路由器和交换机发送大型 ping 数据包，将 CPU 利用率推高至 90% 以上。请注意，在生产环境中使用 `debug all` 命令并让其持续运行在 Cisco 设备上，可能会导致网络瘫痪并引发中断。

请查看本实验将使用的设备，如图 7-17 所示。

首先，你将编写一个简单的 CPU 监控脚本，并将短信脚本集成到其中。这样，当 CPU 利用率超过 90% 且持续时间超过五分钟时，脚本就会向你的智能手机发送一条短信警报，提示 CPU 利用率已超过 90% 且持续超过五分钟。

为此，你需要找到确切的 OID 参考编号，如表 7-2 所示。请访问 [`https://oidref.com/1.3.6.1.4.1.9.9.109.1.1.1.1`](https://oidref.com/1.3.6.1.4.1.9.9.109.1.1.1.1)，查看各种 Cisco IOS 设备与 CPU 相关的 OID 值。

![img/563130_2_En_7_Fig17_HTML.jpg](img/563130_2_En_7_Fig17_HTML.jpg)

图 7-17 Twilio – CPU 利用率过载实验拓扑

表 7-2 Cisco 设备 CPU 利用率 OID 标识

| OID 标识 | 描述 |
| --- | --- |
| `1.3.6.1.4.1.9.9.109.1.1.1.1.3` | 过去五秒内的总体 CPU 忙碌百分比 |
| `1.3.6.1.4.1.9.9.109.1.1.1.1.4` | 过去一分钟内的总体 CPU 忙碌百分比 |
| `1.3.6.1.4.1.9.9.109.1.1.1.1.5` | 过去五分钟内的总体 CPU 忙碌百分比 |

*来源：* [`https://oidref.com/`](https://oidref.com/)

你将使用 OID 标识 `1.3.6.1.4.1.9.9.109.1.1.1.1.5` 来监控 CPU 利用率，并每五分钟检查一次。你可以在 Ubuntu 服务器上使用 `crontab` 来每五分钟运行一次该脚本。当过去五分钟的 CPU 利用率超过 90% 时，脚本将使用上一个实验中的 Twilio API 账户发送短信警报。

| **#** | **任务** |
| --- | --- |
| ① | 本实验继续在 `pynetauto_ubuntu20twilio` Docker 容器中进行。首先，你将编写一个简单的 `snmpwalk` 脚本，向 `R2` 发送 `snmpwalk` 命令并检索 CPU 利用率信息。以下命令应返回路由器过去五分钟内的 CPU 利用率。在正常运行情况下，路由器的 CPU 利用率应低于 80%，但在执行某些变更或更新工作时，在正常的变更窗口期内看到较高的 CPU 利用率是正常的。这是原始脚本。创建以下文件并检查它是否仍然有效。如果你尚未阅读 SNMP 章节，请先阅读以作进一步了解。`root@76bd265d0146:/home/monitor_cpu#` `apt-get update` *[...为简洁起省略]* `root@76bd265d0146:/home/monitor_cpu#` `apt-get install snmp` *[...为简洁起省略]* `root@76bd265d0146:/home/monitor_cpu#` `nano cpu_util_5min.py` `root@76bd265d0146:/home/monitor_cpu#` `cat cpu_util_5min.py` ``` # cpu_util_5min.py import os stream = os.popen('snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.4.1.9.9.109.1.1.1.1.5') output = stream.read() print(output) ``` `root@76bd265d0146:/home/monitor_cpu#` `python3 cpu_util_5min.py` `iso.3.6.1.4.1.9.9.109.1.1.1.1.5.1 = Gauge32: 15 # R2 CPU 利用率为 15%` |
| ② | 现在使用之前练习中的 Twilio SMS 脚本来更新信息。`root@76bd265d0146:/home/monitor_cpu#` `cat credentials.py` ``` account_sid = "ACd4a53a28d711420bd6ee19c67ea477e7" auth_token = "ef861c2130126cb336292230741cb52a " my_smartphone = "+61414123456" # 替换为你的手机号码 twilio_trial = "+13095884935" # 替换为你的 Twilio 试用号码 ``` 复制之前的 Python 文件 `twilio_sms.py`，并创建另一个名为 `twilio_sms1.py` 的文件。仅按如下所示修改消息：`root@76bd265d0146:/home/monitor_cpu#` `cp twilio_sms.py twilio_sms1.py` `root@76bd265d0146:/home/monitor_cpu#` `nano twilio_sms1.py` `root@76bd265d0146:/home/monitor_cpu#` `cat twilio_sms1.py` ``` from twilio.rest import Client from credentials import account_sid, auth_token, my_smartphone, twilio_trial client = Client(account_sid, auth_token) my_message = f"R2 的 CPU 利用率已达到 99%！请立即调查根本原因！" message = client.messages.create(body=my_message, from_=twilio_trial, to=my_smartphone) print(message.sid) ``` |
| ③ | 现在，你将获取输出中所需的确切值，并再次使用强大的正则表达式提取 CPU 利用率值。创建新代码并针对 `R2` 运行它。`root@76bd265d0146:/home/monitor_cpu#` `cp cpu_util_5min.py cpu_util_5min1.py` `root@76bd265d0146:/home/monitor_cpu#` `nano cpu_util_5min1.py` `root@76bd265d0146:/home/monitor_cpu#` `cat cpu_util_5min1.py` ``` # cpu_util_5min.py import os import re stream = os.popen('snmpwalk -v3  -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1"  -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.4.1.9.9.109.1.1.1.1.5') output = stream.read() print(output) p1 = re.compile(r"(?:Gauge32: )(\d+)") # 使用正则表达式的正向预查并匹配数字 m1 = p1.findall(output) # 在输出中匹配 CPU 利用率值（数字） cpu_util_value = int(m1[0]) # 索引列表中的第 0 项并转换为整数 print(cpu_util_value) # 打印整数 ``` |

| ④ | 当你从服务器运行代码时，应该会得到一个介于 1 到 100 之间的 CPU 利用率值。在以下示例中，返回了 9% 的利用率。`root@76bd265d0146:/home/monitor_cpu#` `python3 cpu_util_5min1.py` `iso.3.6.1.4.1.9.9.109.1.1.1.1.5.1 = Gauge32: 9` |

| ⑤ | 结合前面展示的脚本，是时候完成脚本了。为简化实验，所有三个脚本——`credentials.py`、`twilio_sms1.py` 和 `cpu_util_5min1.py`——将被重写为 `cpu_util_5min_monitor.py`。重复和集成是开发此类可运行应用程序的关键，这种方法将扩展到最终的 IOS 升级实验中。合并所有三个脚本后，你的工作脚本应如下所示：`root@76bd265d0146:/home/monitor_cpu#` `nano cpu_util_5min_refactor1.py` `root@76bd265d0146:/home/monitor_cpu#` `cat cpu_util_5min_refactor1.py` |

```python
from twilio.rest import Client  # 导入 Twilio Client 模块
import os  # 导入 OS 模块
import re  # 导入正则表达式模块
import time  # 导入 Time 模块
from time import strftime  # 从 Time 模块导入 strftime 函数

current_time = strftime("%a, %d %b %Y %H:%M:%S")  # 获取当前时间
account_sid = "ACd4a53a28d711420bd6ee19c67ea477e7"  # Twilio 账户 SID
auth_token = "ef861c2130126cb336292230741cb52a"  # Twilio 身份验证令牌
my_smartphone = "+61414123456"  # 替换为你的手机号码
twilio_trial = "+13095884935"  # 替换为你的 Twilio 试用号码

def send_sms():  # 通过 Twilio 发送短信的函数
    client = Client(account_sid, auth_token)
    my_message = f"高 CPU 利用率通知，R2 的 CPU 利用率已达到 90%。"
    message = client.messages.create(body=my_message, from_=twilio_trial, to=my_smartphone)
    print(message.sid)  # 打印短信 SID 以确认

stream = os.popen('snmpwalk -v3 -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1" -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.4.1.9.9.109.1.1.1.1.5')
output = stream.read()  # 读取 SNMP 输出
time.sleep(3)  # 暂停执行 3 秒
print("-"*79)  # 打印分隔符以清晰显示
print(current_time, output)  # 打印时间戳和 SNMP 输出

with open('./cpu_oid_log.txt', 'a+') as f:  # 以追加模式打开日志文件
    if "Gauge32:" in output:  # 检查输出中是否包含 'Gauge32'
        p1 = re.compile(r"(?:Gauge32: )(\d+)")  # 编译正则表达式以查找 CPU 利用率
        m1 = p1.findall(output)  # 在输出中查找 CPU 利用率
        cpu_util_value = m1[0]  # 提取 CPU 利用率值
        if int(cpu_util_value) < 90:  # 检查 CPU 利用率是否低于 90%
            f.write(f"{current_time} {cpu_util_value}%, OK\n")  # 写入日志文件
            print("OK")  # 在控制台打印状态
        elif int(cpu_util_value) >= 90:  # 如果 CPU 利用率达到 90% 或更高
            f.write(f"{current_time} {cpu_util_value}%, High CPU\n")  # 写入日志文件
            print("High CPU")  # 在控制台打印状态
            send_sms()  # 发送短信通知
    elif "Timeout:" in output:  # 处理超时场景
        f.write(f"{current_time} High CPU, Timeout: No Response\n")  # 写入日志文件
        print("Timeout: No Response")  # 在控制台打印状态
        send_sms()  # 发送短信通知
    elif "snmpwalk:" in output:  # 处理 'snmpwalk' 场景
        f.write(f"{current_time} High CPU, snmpwalk: Timeout\n")  # 写入日志文件
        print("No Response")  # 在控制台打印状态
        send_sms()  # 发送短信通知
    else:  # 处理其他场景
        f.write(f"{current_time} High CPU utilization, IndexError\n")  # 写入日志文件
        print("IndexError occurred due to High CPU Utilization")  # 在控制台打印状态
        send_sms()  # 发送短信通知

print("Finished")  # 指示脚本结束
```

| ⑥ | 再次重构代码。它应如下所示：`root@76bd265d0146:/home/monitor_cpu#` `cp cpu_util_5min_refactor1.py cpu_util_5min_refactor2.py` `root@76bd265d0146:/home/monitor_cpu#` `nano cpu_util_5min_refactor2.py` `root@76bd265d0146:/home/monitor_cpu#` `cat cpu_util_5min_refactor2.py` |

```python
from twilio.rest import Client
import subprocess
import re
from time import strftime, sleep

current_time = strftime("%a, %d %b %Y %H:%M:%S")
account_sid = "ACd4a53a28d711420bd6ee19c67ea477e7"
auth_token = "ef861c2130126cb336292230741cb52a "
my_smartphone = "+61414123456"  # 替换为你的手机号码
```


|   | `twilio_trial = "+13095884935"` `# 替换为你的 Twilio 试用号码`
`def send_sms(message):`
    `client = Client(account_sid, auth_token)`
    `client.messages.create(body=message, from_=twilio_trial, to=my_smartphone)`

`def get_cpu_util():`
    `cmd = 'snmpwalk -v3 -l authPriv -u SNMPUser1 -a SHA -A "AUTHPass1" -x AES -X "PRIVPass1" 192.168.127.3 1.3.6.1.4.1.9.9.109.1.1.1.1.5'`
    `output = subprocess.getoutput(cmd)`
    `return output`

`def log_and_notify(message):`
    `with open('./cpu_oid_log.txt', 'a+') as f:`
        `f.write(f"{current_time} {message}\n")`
    `send_sms(message)`

`def monitor_cpu():`
    `output = get_cpu_util()`
    `print("-" * 80)`
    `print(current_time, output)`
    `if "Gauge32:" in output:`
        `cpu_util_match = re.search(r"(?:Gauge32: )(\d+)", output)`
        `if cpu_util_match:`
            `cpu_util_value = cpu_util_match.group(1)`
            `if int(cpu_util_value) >= 90:`
                `log_and_notify(f"{cpu_util_value}%, High CPU")`
                `print("High CPU")`
            `else:`
                `print("OK")`
        `else:`
            `log_and_notify("Error: Unable to parse CPU utilization value")`
            `print("Error: Unable to parse CPU utilization value")`
    `elif "Timeout:" in output:`
        `log_and_notify("High CPU, Timeout: No Response")`
        `print("Timeout: No Response")`
    `elif "snmpwalk:" in output:`
        `log_and_notify("High CPU, snmpwalk: Timeout")`
        `print("No Response")`
    `else:`
        `log_and_notify("High CPU utilization, IndexError")`
        `print("IndexError occurred due to High CPU Utilization")`
    `print("Finished")`

`monitor_cpu()` |

| ⑦ | 要诱导 `R2` 产生高 CPU 利用率，请执行以下操作。你需要提高此路由器的 CPU 利用率，以便你的脚本能够在满足特定条件时工作并发送短信。

7-1\. 以下是在 `R2` 上启用所有调试的方法：

`R2#` **debug all** `# 在 R2 上启用所有调试。请勿在生产设备上执行此操作！`
`这可能会严重影响网络性能。是否继续？(yes/[no]):` **yes** `# 实验环境，强烈建议 yes`
`持久变量调试已全部启用`

7-2\. 从其他交换机，持续发送大数据报。你的目标是让 `R2` 的 CPU 利用率达到 90% 或更高，从而使路由器的 CPU 过载并变得无响应。

`SW1#` **ping** `# 初始化 ping 配置`
`Protocol [ip]:`
`Target IP address:` **192.168.127.3** `# R2 IP 地址`
`Repeat count [5]:` **100000** `# 连续 ping 的次数` |

|   | `Datagram size [100]:` **1000** `# 数据报大小，也可以尝试 2-3000 以进一步过载路由器的 CPU`
`Timeout in seconds [2]:`
`Extended commands [n]:`
`Sweep range of sizes [n]:`

从 `sw2` 和 `sw3` 重复并启用相同的 `ping` 命令。等待大约三到五分钟，让 `R2` 的 CPU 利用率达到 90% 或以上。可选地，如果 `R2` 的 CPU 利用率未达到 90% 以上，则从 `sw4` 重复 `ping` 命令。

注意：要停止大数据报的连续 ping，你必须按 Ctrl+Alt+6 来停止操作。一旦你关闭 ping，CPU 利用率将下降，`R2` 的性能将恢复正常。 |

| ⑧ | 当你在不同 `设备` 之间交替操作以使 `R2` 的 CPU 过载并停止响应时，请在 `R2` 的 SSH 连接控制台上使用 `show CPU process` 和 `show CPU process history` 命令来监控 CPU 性能（参见图 7-18）。

![](img/563130_2_En_7_Fig18_HTML.jpg)

一个 R2 的 CPU 历史命令窗口。命令 `show processes c p u history` 后跟输出，包括过去 60 秒内每秒的 CPU 百分比及最大 CPU 百分比，以及过去 60 分钟内每分钟的 CPU 百分比及平均 CPU 百分比。

图 7-18 R2 – `show process CPU history` 输出 |

| ⑨ | 在正常负载下，CPU 利用率将保持相对较低且稳定。当调试重大变更或异常问题时，CPU 利用率可能会飙升至 90% 以上。如果 CPU 利用率长时间持续在 90% 或以上运行，这可能会严重影响此设备上运行的服务性能，并且如果该设备是核心或边缘路由器，问题将变得至关重要。

使用你的 Python 脚本获取 `Gauge32` 数字。每当 CPU 利用率超过 90% 或路由器因性能问题变得无响应时，应用程序将触发短信消息并发送到你的手机。

在正常条件下：

`root@76bd265d0146:/home/monitor_cpu#` **python3 cpu_util_5min_refactor2.py**
`-------------------------------------------------------------------`
`Sun, 19 Nov 2023 17:08:13 iso.3.6.1.4.1.9.9.109.1.1.1.1.5.1 = Gauge32: 9`
`OK`
`Finished`

五分钟后，启用了 `debug all`：

`root@76bd265d0146:/home/monitor_cpu#` **python3 cpu_util_5min_refactor2.py**
`-------------------------------------------------------------------`
`Sun, 19 Nov 2023 22:54:26 iso.3.6.1.4.1.9.9.109.1.1.1.1.5.1 = Gauge32: 54`
`OK`
`Finished`

在 `SW1` 上开始扩展 `ping` 后：

`root@76bd265d0146:/home/monitor_cpu#` **python3 cpu_util_5min_refactor2.py** |



|   | `-------------------------------------------------------------------`
`Sun, 19 Nov 2023 22:56:42 iso.3.6.1.4.1.9.9.109.1.1.1.1.5.1 = Gauge32: 83`
`OK`
`Finished`
在来自多个交换机的扩展 `ping` 之后，CPU 利用率超过 90%，路由器变得无响应并将触发短信消息。
`root@76bd265d0146:/home/monitor_cpu#` `python3 cpu_util_5min_refactor2.py`
`-------------------------------------------------------------------`
`Sun, 19 Nov 2023 22:56:42 iso.3.6.1.4.1.9.9.109.1.1.1.1.5.1 = Gauge32: 91`
`91`
`SM9bc812d18dd74a6d95cb8c4cc4c8d758`
`Finished`
如果 `snmpwalk` 超时，这将触发短信。
`root@76bd265d0146:/home/monitor_cpu#` `python3 cpu_util_5min_refactor2.py`
`-------------------------------------------------------------------`
`Sun, 19 Nov 2023 23:00:08 snmpwalk: Timeout`
`No Response`
`Finished`
如果没有响应，这也将触发短信。
`root@76bd265d0146:/home/monitor_cpu#` `python3 cpu_util_5min_refactor2.py`
`-------------------------------------------------------------------`
`Sun, 19 Nov 2023 23:04:36 Timeout: No Response from 192.168.127.3`
`Timeout: No Response`
`Finished` |

| ⑩ | 在模拟 CPU 过载时，要正确完成所有操作有点棘手。但如果你正确遵循了步骤，当路由器达到你设置的高 CPU 利用率条件时，它应该会发送一条短信消息，如图 7-19 所示。请记住，如果这是在真实的生产环境中，最终目标是让你减少在电脑前物理监控高 CPU 利用率的时间。
![](img/563130_2_En_7_Fig19_HTML.jpg)
智能手机上 3 条短信的截图。消息内容为：来自你的 Twilio 试用账户，高 CPU，s n m p walk，超时；来自你的 Twilio 试用账户，高 CPU，超时，无响应；以及来自你的 Twilio 试用账户，高 CPU，s n m p walk，超时。图 7-19 高 CPU/设备无响应触发的短信消息示例 |

恭喜你走到这一步！如果你仍渴望探索更多，你可以选择使用自定义脚本监控 CPU 利用率，并在 Linux cron 上安排任务。现在轮到你将技能提升到新高度，创建一个 CPU 监控 Python 应用程序，并在 Linux cron 上安排执行。你的应用程序可以按设定的时间间隔（每分钟、每五分钟或每小时）监控网络设备（路由器、交换机或防火墙）的 CPU 利用率。此外，如果 CPU 利用率超过指定阈值，它还会通过支持 API 的短信通知你。通过结合你对 cron 调度器和 Python 的知识，你应该能够编写一个高效的监控系统，让你的团队实时了解潜在问题。更重要的是，掌握这一级别意味着你已经准备好深入更激动人心的领域，比如开发 Python 应用程序来升级 Cisco 路由器。抓住这个机会，进一步提升你的网络技能，并深入探索网络自动化和优化的动态世界。

## 总结

恭喜你完成本章，这是你在探索网络基础设施创新 Python 用例过程中的关键部分。本章及其前一章旨在培养创新思维，并探索 Python 在有效管理网络基础设施方面的多样化应用。一个关键收获是记录紧急自动化任务以及为自动化计划设定起点的必要性。在本章中，你深入了解了 Docker 概念，并在 Docker 环境中广泛实践了 Python 应用程序开发。值得注意的是，你成功在 Docker 上实现了一个邮件发送应用程序，并创建了一个免费的 Twilio 账户。此外，你设计了一个 Python 应用程序，能够监控路由器的 CPU 利用率，并在特定条件下触发短信警报发送到你的智能手机。

这次经历应该鼓励你思考工作中其他潜在的 Python 应用程序用例，通过利用可用的开源和专有工具来推动探索和解决问题。展望第 8 章，你将深入探讨 Cisco IOS XE 升级，这标志着你应用程序开发之旅的初始阶段。强调文档的重要性，细致的任务规划对于通过编程语言成功实现自动化仍然至关重要。不仅要讨论想法，更要付诸行动。有效的实施依赖于周密的计划和执行。将好想法转化为有影响力的成果，需要以精心规划的行动进行不懈跟进。本章是迈向实现 Python 应用程序在网络自动化和网络基础设施高效管理中潜力的垫脚石。
