# 6. Python 网络自动化虚拟实验室 1：Python virtualenv 中的 Ansible 与 pyATS

本章旨在帮助你熟悉 Python 虚拟环境的概念，并介绍探索 Python 外部模块与功能的其他方法。到目前为止，本书的重点一直是利用 Python 基础的 Telnet 和 SSH 远程访问技术，直接在 VMware 虚拟机服务器上检查、配置和管理网络设备。在生产环境中，用于测试或实施的专用 Linux 服务器并非总是可用。你常常需要在资源有限的条件下，在单个 Linux 服务器上与其他工程师共享租户，共同使用资源。在此类生产环境中实施解决方案或应用程序时，有效应对这些限制至关重要。学完本章后，你将能够在 Python 虚拟环境中进行操作以进行测试，而不会影响主机虚拟机上现有的 Python 设置。你将初步了解 Ansible 和 pyATS (Genie)，并掌握使用 Gmail、Yahoo Mail、Python 应用程序和 Sendmail 发送电子邮件警报的技巧。此外，你还会探索如何适应各种开源工具，并根据需要编写自定义 Python 程序。

![](img/563130_2_En_6_Figa_HTML.jpg)

一幅插图展示了 5 个从 1 到 5 标记的方块。一个蛇形图案标记在方块 4 处。

## Python 虚拟实验室 1：Python virtualenv 中的 Ansible 与 pyATS

你即将读完本书的一半，在本章中，你将探索更具吸引力的 Python 网络自动化实验。本章及下一章将介绍各种工具，这些工具能激发创造性思维，并重新点燃你的网络自动化之旅。Ansible 和 pyATS 的丰富资源和文档在网上随处可见。因此，仅通过本书的一个章节来掌握这些工具存在其技术局限性。尽管如此，安装并熟悉这些工具仍具有价值，它能让你评估它们在实现网络自动化目标方面的潜力。虽然并非每位网络工程师都立志以编写 Python 代码为生，但本书的读者很可能渴望使用各种工具来探索网络自动化的广阔可能性。在这些情况下，现成的创新工具能够满足常见的网络自动化场景，从而减少大量 Python 应用程序开发的需求。简而言之，你通常不需要“重新发明轮子”，因为其他人（或许是供应商）已经遇到了类似的挑战，并采取了大量措施为你创建了现成的工具。然而，必须认识到，没有两个客户网络环境是完全相同的，就像人类的指纹各不相同一样，不同组织的 IP 流量也展现出不同的优先级和特性。

如果读到这里，你仍然认为网络自动化仅仅是将日常任务和网络工程师的思考过程自动化，那便是一种误解。该角色的一个重要方面涉及数据管理——具体来说，就是提取并利用这些数据来造福你的组织，用代码行替代重复性任务。因此，定制化和代码开发在每种场景下都不可或缺。这在本书第一部分的“正则表达式”章节中已有所强调。为了提升你的技能，理解数据是如何被操作、存储和传输的，可以使你从那些以片面视角看待网络自动化的同行中脱颖而出。本质上，本章是 Ansible 和 pyATS 的入门指南，极少使用编程语言。随后，下一章将提供在 Docker 上运行 Python 应用程序的快速入门指南。

### 驾驭 Ansible 与 pyATS 网络工具

Red Hat 的 Ansible 在过去十年中在网络配置管理领域获得了显著的人气。它最初是作为 Linux 操作系统的配置管理工具开发的，现已发展成为网络工程师中备受青睐的解决方案，广泛用于网络设备配置管理和工程师任务自动化工具。Ansible 的主要优势在于它避免了直接使用 Python、JavaScript、Perl 或 PowerShell 等语言进行编码。相反，它使用一种称为 YAML（YAML Ain’t Markup Language）的伪代码。编写 YAML 代码提供了更友好的用户体验，介于传统编码和基于 GUI 的代码编辑器之间。本质上，Ansible 作为一个简化的 YAML 应用程序运行，依赖于 Python 的 `paramiko`、`netmiko` 和 `nornir` 库。

Ansible 使用 YAML 文件实现端点自动化，采用无代理的推送方法，而非其竞争对手（如 Chef、Puppet、SaltStack 等）所使用的拉取方法。Ansible 的无代理特性对大多数网络工程师具有巨大吸引力，主要是因为大多数网络和安全设备运行在其独特的操作系统上，出于系统稳定性和安全性的考虑，通常限制安装需要代理的软件。虽然许多网络操作系统基于各种 *nux 变体，但网络供应商通常为这些设备提供设备版本，限制了可用的命令。因此，不强制安装代理，仅通过 SSH 连接管理这些设备，使 Ansible 相比其竞争对手具有决定性优势。这使 Ansible 脱颖而出，并深受众多网络工程师的喜爱。此外，Ansible 的开源性质也极大地增加了其吸引力。尽管 Ansible 自动化平台（AAP）和控制器提供了更友好的界面和额外功能，但其核心优势在于 Ansible 的开源基础。对许多工程师而言，Ansible 可以作为进入网络自动化领域的门户，之后再深入探索 Python；或者吸引那些欣赏其用户友好界面和 YAML 工作流设计的经验丰富的 Python 程序员。虽然 Ansible 是开源的，但 Red Hat 的 AAP 是其商业版本，主要源自其上游开发项目 AWX。

由于使用了 YAML，这个工具更像是一个应用程序而非脚本编程语言，它面向编程语言知识有限的用户，尽管熟悉 Python 会更有帮助。并非每位网络工程师都旨在掌握 Python 编程；有些人更喜欢现成的工具，这使得 Ansible 成为一个有吸引力的解决方案。然而，尽管 Ansible 的入门门槛低于 Python，但这种易用性可能会让寻求更深层次编程语言专业知识的工程师感到失望，甚至可能导致他们过早地放弃编程之旅。

您还将深入了解 Cisco pyATS（此前称为 Genie）。pyATS 和 Nornir 均由 Cisco DevNet 团队认可并开发。在本节中，您将简要了解如何使用 pyATS。pyATS 主要用作网络探测和信息收集工具，与配置工具有所不同。在处理配置方面，Nornir 提供了 `netmiko` 的增强版本，并增加了更多用户友好的功能。`netmiko` 是 `paramiko` 的改进迭代版本，专门针对多供应商网络自动化。就个人而言，我希望 Cisco 不要只专注于其专有工具的开发，而是对用户采取更开放的态度。从历史上看，Cisco 并非一家以软件为中心的公司，其某些应用程序可能相形见绌。在我看来，pyATS 可能被视为又一次不成功的尝试，代表了错误的努力方向。我还没有遇到过任何一位网络工程师，会为有机会使用 pyATS 而感到真正兴奋，甚至知道 pyATS 是什么，除了那些死忠的 Cisco 粉丝。不幸的是，我身上仍保留着一些 Cisco 粉丝的特质。

这些工具非常出色，值得探索。您将在各自的快速入门指南中逐一了解这些对 Python 友好的工具，随后进行简单的实验。首先，您将设置 Python 的虚拟环境，以熟悉在 Python 虚拟环境中工作。接着，您将通过 `virtualenv` 实验了解 Ansible 和 pyATS。

### 实验 1：在 virtualenv 中快速入门 Ansible

在开发 Python 应用程序时，您可能会遇到需要测试新的 Python 模块，但又不想影响生产环境 Python 服务器的情况。如前面章节所述，Python 服务器通常在 Linux 操作系统上运行。当系统平稳运行时，Linux 系统能提供令人愉悦的体验。然而，向一个功能正常的 Python 环境引入新软件，尤其是不同的 Python 库，可能会导致意外问题。这些情况通常会导致大量的故障排除工作，涉及错误安装的程序、软件卸载以及将操作系统恢复到稳定状态。`virtualenv` 和 Pipenv 是专为创建隔离环境而设计的 Python 工具，这些环境包含独立的 Python、pip 副本，以及用于测试来自 PyPI 的库的专用存储空间。它们使用户能够在一台主机上处理多个具有不同依赖关系的项目。可以将 `virtualenv` 和 `Pipenv` 视为用于试验 Python 库的快速沙盒环境。

在本实验中，您将学习在 Ubuntu 服务器上设置 Python 虚拟环境，为 Ansible 创建一个特定的虚拟环境，并探索如何使用 Ansible 收集信息并高效配置实验中的 Cisco 设备。需要注意的是，Ansible 并非像 Python、Perl、PowerShell 或 JavaScript 那样的编程语言；相反，它是一个利用 YAML 管理 IP 设备配置的自动化工具。虽然 Ansible 主要用 Python 编写，但它既支持有代理的设备管理，也支持通过 SSH 连接进行无代理的网络设备管理，这依赖于 Python 的 SSH 模块 `paramiko`，详见第 3 章。

许多人会思考，他们应该优先学习 Ansible 还是 Python。合适的选择取决于他们在网络领域的职业抱负。考虑到您在这本书中的进展，您很可能已经清楚自己的倾向。我不指望您会问我这个问题，但我是从掌握 Python 开始，然后逐步学习 Ansible 的。来自 Red Hat 的 Ansible（以及某种程度上来自 Cisco 的 pyATS [Genie]）提供了强大的功能，而无需工程师深入钻研编码。然而，这种较低的入门门槛有时可能会误导 Python 学习者，让他们认为如果先选择了 Ansible，就没有必要学习 Python——这是一个错误的假设，也是在学习顺序中优先考虑 Ansible 而非 Python 的一个重大缺点。归根结底，每个人的职业选择和教育路径都是个人决定。借用计算机编程的习语来说，实现目标的方法有很多种，没有绝对的对错之分——只有符合您职业抱负和您当前人生阶段的方法。包括我在内的所有建议，都只是有用的指引。明确您的职业目标，并根据您当前的实际情况来调整学习计划。

在开始实验练习之前，请阅读下面的“扩展知识”，以熟悉两种不同的 Python 虚拟环境选项：`virtualenv` 和 `Pipenv`。是的，Python 不仅提供了一种，而是两种创建 Python 虚拟环境的方法！虽然这里主要关注的是 `virtualenv` 实验，但如果您的志向是软件开发或 Python Web 框架后端开发，那么按照自己的节奏掌握 `Pipenv` 将是对您时间和资源的一项值得的投资。

## 扩展知识

### Python 开发要点：不要混淆 virtualenv 和 Pipenv

`virtualenv` 和 `Pipenv` 在 Python 生态系统中扮演着至关重要的角色，各自服务于不同但互补的目的。`virtualenv` 主要用于创建隔离的 Python 环境，允许为不同项目创建独立的环境。这种隔离确保了每个项目拥有独特的 Python 包和依赖项集合，防止不同项目使用的包之间发生冲突。例如，如果需要测试特定版本的 Python 软件或模块，而又不影响主机的 Python 配置和模块支持，`virtualenv` 是理想的选择。另一方面，`Pipenv` 采取了更全面的方法，旨在为 Python 项目提供完整的包和环境管理解决方案。它将 `virtualenv`、pip（包管理器）和 `Pipfile`（用于管理依赖项）的功能整合到一个统一的工具中。`Pipenv` 专门设计用于简化和优化 Python 项目的开发和部署流程。例如，当使用 Django/Flask 库为 Python 工具开发 Web 前端时，`Pipenv` 比 `virtualenv` 更受青睐，因为它能自动处理所需库的各种依赖项，使其更适合软件开发环境。

在隔离方面，`virtualenv` 专注于创建隔离的 Python 环境，而不直接管理项目特定的依赖项。相比之下，`Pipenv` 不仅生成隔离环境，还能有效处理项目特定的依赖项。它会自动更新 `Pipfile`（以及 `Pipfile.lock`）来跟踪项目中使用的包，便于在不同系统上重新创建相同的环境。在依赖管理方面，`virtualenv` 依赖于在虚拟环境中手动使用 pip 来安装、升级或卸载包。而 `Pipenv` 则集成了内置的依赖管理系统，利用 `Pipfile` 和 `Pipfile.lock` 来指定和锁定依赖项，有助于在各种机器和部署环境中保持一致性。

使用 `Pipenv` 时，你的主要任务通常围绕项目内的软件开发展开。因此，你常常会发现自己严重依赖功能丰富的 Python 集成开发环境（IDE），例如 PyCharm、Sublime Text、Atom 和 Visual Studio Code。IDE 是通过在统一的用户界面中提供代码编辑、调试和项目管理等功能来简化编码的软件工具。这些强大的 IDE 提供了全面的工具和功能，旨在简化项目内的软件开发流程。相比之下，使用 `virtualenv` 时，你的主要关注点则更偏向于测试特定功能或评估软件兼容性。这种场景下，主动软件开发的比重较小。因此，你可以选择在你偏好的操作系统上安装的基本文本编辑器，例如 Windows 上的 Notepad/Notepad++、Linux 上的 vi/nano/Joe，或 macOS 上的 TextEdit。这些文本编辑器功能相对较少，与在 `virtualenv` 环境中执行的测试和兼容性评估任务相契合。这种区别使你能够根据具体目标选择最合适的工具，确保在软件开发和测试过程中都保持高效。

在使用方面，`virtualenv` 主要用于创建虚拟环境，并可结合 pip 进行包管理。相比之下，`Pipenv` 被设计为一个全面的解决方案，是虚拟环境创建和依赖管理的一站式工具。它通过将这些方面整合到一个单一、集成的工具中来简化工作流程。`virtualenv` 和 `Pipenv` 之间的关键区别在于它们的范围和目的。`virtualenv` 专注于创建隔离环境，而 `Pipenv` 通过将环境隔离与有效的依赖管理相结合，提供了一个更全面的解决方案。选择哪种工具取决于个人需求和偏好，开发者可以在其 Python 开发工作流程中选择其中一种或两种。

以下内容提供了在 Ubuntu 22.04 LTS 服务器环境中安装 `virtualenv` 模块的快速入门指南。请按照这些步骤为 Ansible 启动实验室设置环境。如果你使用的是 Fedora 操作系统（或任何 Red Hat 发行版），过程会略有不同，但基本功能保持不变。图 6-1 展示了本实验室中使用的逻辑连接和设备。现在，让我们将知识付诸实践。

![一张 Ansible 实验室的插图，描绘了连接到主机 PC 内部 V M net 8 网络的不同组件。V M ware 虚拟化网络和 G N S 3 V M 部分在主机 PC 下被突出显示。主机 PC 通过一个 I P 连接到互联网。](img/563130_2_En_6_Fig1_HTML.jpg)

图 6-1 Ansible virtualenv 实验室使用的设备

## 安装 virtualenv 并开始使用 Ansible

你将首先在你的 Ubuntu 22 LTS 服务器上安装 `virtualenv` 模块，并设置本章中的第一个实验室。请按照每个步骤完成 `virtualenv` 的安装。

| **#** | **任务** |
| --- | --- |
| ① | 通过 SSH 登录到你的 Ubuntu 服务器，并执行以下步骤，为下一个实验做好准备。使用 Ubuntu 的高级打包工具（`apt`）将 Ubuntu 软件包更新和升级到最新版本。<br>`jdoe@u22s1:~$` **sudo apt update**<br>`jdoe@u22s1:~$` **sudo apt -y upgrade** |
| ② | 为了让你的 Python 环境更有用，安装一些额外的软件包和开发工具，以确保 Linux 服务器已为编程环境设置好。最好以 root 用户身份安装这些软件包。<br>`jdoe@u22s1:~$` **su -**<br>`Password:` ************<br>`root@u22s1:~$` **apt update**<br>`root@u22s1:~$` **apt install -y**<br>`root@u22s1:~$` **apt install -y build-essential python3-dev libssl-dev libffi-dev**<br>`root@u22s1:~$` **apt install -y python3-pip** `# 如果你还没有安装 pip` |
| ③ | 你将使用 `venv` Python 模块来配置 `python3` 虚拟环境，这是标准 Python 3 库的一部分。<br>`root@u22s1:~$` **apt install -y python3-venv**<br>`root@u22s1:~$` **apt install sshpass** `# 用于 Ansible SSH 登录`<br>`root@u22s1:~$` **su - jdoe** |
| ④ | 使用 `mkdir` 创建一个目录（环境），你的虚拟环境将存放在其中。使用 `cd` 命令进入新目录。<br>`jdoe@u22s1:~$` **mkdir ch6_virtualenv && cd ch6_virtualenv**<br>`jdoe@u22s1:~/`**ch6_virtualenv** `$` **mkdir venv1**<br>`jdoe@u22s1:~/`**ch6_virtualenv** `$` **cd venv1**<br>`jdoe@u22s1:~/`**ch6_virtualenv** `/venv1$` |

| ⑤ | 进入目录后，创建你的测试环境。使用`ls` Linux 命令查看环境目录中的项目，在本例中为`ansible_venv`。 |
|---|---|
| | `jdoe@u22s1:~/ch6_virtualenv/venv1$` **python -m venv ansible_venv** |
| | `jdoe@u22s1:~/ch6_virtualenv/venv1$` **ls ansible_venv** |
| | `bin  include  lib  lib64  pyvenv.cfg` |
| ⑥ | 激活并启动你的新虚拟环境。`./` 表示当前工作目录或你正在操作的目录。一旦激活了虚拟环境，你将在命令行提示符的开头看到 (`ansible_venv`)。 |
| | `jdoe@u22s1:~/ch6_virtualenv/venv1$` **source ./ansible_venv/bin/activate** |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` |
| ⑦ | 如果你的 Linux 命令行前面有 (`ansible_venv`)，表示你正处于虚拟环境中。运行 `Python –V` 或 `python3 –V` 来确认 Python 版本。如果你只有 Python 3 版本，你可以在此环境中使用 `Python` 或 `Python3` 来运行脚本。 |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **python -V** |
| | `Python 3.10.12` |
| ⑧ | 要退出或停用环境，请使用 `deactivate` 命令退出你的 `virtualenv`。 |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **deactivate** |
| | `jdoe@u22s1:~/ch6_virtualenv/venv1$` |
| ⑨ | 要重新激活同一个环境，如果你已经在 `ansible_venv` 目录中，请使用相同的 `./ansible_venv/bin/activate` 命令。 |
| | `jdoe@u22s1:~/ch6_virtualenv/venv1$` **source ./ansible_venv/bin/activate** |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` |
| ⑩ | 要开始你的 Ansible 实验，首先使用 `pip3` 安装命令安装 `paramiko`，然后安装 Ansible。Ansible 使用 paramiko 进行与网络设备的 SSH 连接，因此这是一个先决条件。 |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **pip3 install paramiko** |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **pip3 install ansible** |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **ansible --version** |
| | `ansible [core 2.15.6]` |
| | `config file = None` |
| | `configured module search path = ['/home/jdoe/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']` |
| | `ansible python module location = /home/jdoe/ch6_virtualenv/venv1/ansible_venv/lib/python3.10/site-packages/ansible` |
| | `ansible collection location = /home/jdoe/.ansible/collections:/usr/share/ansible/collections` |
| | `executable location = /home/jdoe/ch6_virtualenv/venv1/ansible_venv/bin/ansible` |
| | `python version = 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] (/home/jdoe/ch6_virtualenv/venv1/ansible_venv/bin/python3)` |
| | `jinja version = 3.1.2` |
| | `libyaml = True` |
| ⑪ | 在 Ansible 安装完成后，再次在 `u22s1` 服务器上生成 SSH 密钥。 |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **ssh-keygen** |
| | `Generating public/private rsa key pair.` |
| | `Enter file in which to save the key (/home/jdoe/.ssh/id_rsa):` |
| | `/home/jdoe/.ssh/id_rsa already exists.` |
| | `Overwrite (y/n)?` **y** |
| | `Enter passphrase (empty for no passphrase):` ************ |
| | `Enter same passphrase again:` ************ |
| | `Your identification has been saved in /home/jdoe/.ssh/id_rsa` |
| | `Your public key has been saved in /home/jdoe/.ssh/id_rsa.pub` |
| | `The key fingerprint is:` |
| | `SHA256:x7vPXl3hHplbvL0mmVoJDyr8S5SZ95ptVV+7dcXYENo jdoe@u22s1.pynetauto.com` |
| | `The key's randomart image is:` |
| | `+---[RSA 3072]----+` |
| | `&#124;              .. &#124;` |
| | `&#124;             o.  &#124;` |
| | `&#124;            . E* &#124;` |
| | `&#124;         .+   o.X&#124;` |
| | `&#124;        S=o+   =X&#124;` |
| | `&#124;      . ..o.= o+@&#124;` |
| | `&#124;       o o.  ==+*&#124;` |
| | `&#124;        +  o=* o.&#124;` |
| | `&#124;         oo**.o. &#124;` |
| | `+----[SHA256]-----+` |
| ⑫ | 使用 `ls ansible_venv/bin/ansible*` 检查 Ansible 提供的可用命令。 |
| | `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` **ls ansible_venv/bin/ansible*** |
| | `ansible_venv/bin/ansible            ansible_venv/bin/ansible-config      ansible_venv/bin/ansible-console  ansible_venv/bin/ansible-galaxy     ansible_venv/bin/ansible-playbook  ansible_venv/bin/ansible-test` |
| | `ansible_venv/bin/ansible-community  ansible_venv/bin/ansible-connection  ansible_venv/bin/ansible-doc      ansible_venv/bin/ansible-inventory  ansible_venv/bin/ansible-pull      ansible_venv/bin/ansible-vault` |

| ⑬ | 接下来，使用 `sudo /home/jdoe/.ssh/config` 命令打开 SSH 配置文件，检查/添加思科设备支持的安全密钥交换。检查后，确认你的主机的 `~/.ssh/config` 文件配置了正确的安全密钥交换，如下所示。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `nano /home/jdoe/.ssh/config` `Host 192.168.127.133` `KexAlgorithms diffie-hellman-group1-sha1` `HostkeyAlgorithms ssh-rsa` `Ciphers aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc` `Host *` `KexAlgorithms +diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1` `HostkeyAlgorithms +ssh-rsa` |

| ⑭ | 下一步你会遇到一个问题，因此你可以通过首先移除 `known_hosts` 条目来防止登录问题。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `sudo nano /home/jdoe/.ssh/known_hosts` `# 移除所有条目，使 'known_hosts' 文件为空。` |

| ⑮ | 现在，尝试使用 `ssh username@host_ip_address` 命令 SSH 登录到每个设备。确保你得到了正确的提示符，并且能够使用你的网络设备管理员凭据成功登录。请注意，`R1`（旧的 IOS 路由器）使用较旧的 AES 类型密钥交换方法，与现代 Ubuntu 服务器不兼容，因此它被排除在此实验之外。对于 CML 或更新的思科设备，你也可以强制服务器使用 `diffie-hellman-group1-sha1` 进行密钥交换。在试驾 Ansible 之前，完成以下手动任务。 |

|   | 重要的是，你要 SSH 登录到每个路由器和交换机。在第一次提示时，接受新的 RSA 密钥指纹，以允许从你的 Python 服务器 SSH 连接到每个设备。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ssh jdoe@192.168.127.3` `# SSH 命令` `The authenticity of host '192.168.127.3 (192.168.127.3)' can't be established.` `RSA key fingerprint is SHA256:LMfxTWTD4Etwmit2kF7Fji/8ORr0dLBGRy72zMkPXV0.` `This key is not known by any other names` `Are you sure you want to continue connecting (yes/no/[fingerprint])?` `Yes` `# 接受指纹` `Warning: Permanently added '192.168.127.3' (RSA) to the list of known hosts.` `********************************************************************` `* IOSv is strictly limited to use for evaluation, demonstration and IOS  *` `* education. IOSv is provided as-is and is not supported by Cisco's *` `* Technical Advisory Center. Any use or disclosure, in whole or in part, *` `* of the IOSv Software or Documentation to any third party for any *` `* purposes is expressly prohibited except as otherwise authorized by *` `* Cisco in writing.                                                *` `(jdoe@192.168.127.3) Password: ***************** # 输入你的密码` `********************************************************************` `* IOSv is strictly limited to use for evaluation, demonstration and IOS *` `* education. IOSv is provided as-is and is not supported by Cisco's *` `* Technical Advisory Center. Any use or disclosure, in whole or in part, *` `* of the IOSv Software or Documentation to any third party for any *` |

|   | `* purposes is expressly prohibited except as otherwise authorized by *` `* Cisco in writing.                                                 *` `*********************************************************************` `R2#` `exit` `# 登出` `Connection to 192.168.127.3 closed.` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ssh jdoe@192.168.127.4` `# 登录下一个设备` *[...为简洁起见省略]* `r3#exit` `Connection to 192.168.127.4 closed.` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ssh jdoe@192.168.127.101` `# 重复此过程` *[...为简洁起见省略]* `SW1#` `exit` `Connection to 192.168.127.101 closed.` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ssh jdoe@192.168.127.102` `# 重复此过程` |

|   | *[...为简洁起见省略]* `sw2#` `exit` `Connection to 192.168.127.102 closed.` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ssh jdoe@192.168.127.153` `# 重复此过程` *[...为简洁起见省略]* `sw3#` `exit` `Connection to 192.168.127.153 closed.` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ssh jdoe@192.168.127.244` `# 重复此过程` `The authenticity of host '192.168.127.244 (192.168.127.244)' can't be established.` *[...为简洁起见省略]* `SW4#` `exit` `Connection to 192.168.127.244 closed.` |


| ⑯ | 不要问这个命令是做什么的；只需运行此处显示的命令。以下命令是一个 Ansible ad hoc 命令，用于 SSH 登录到 `R2` (192.168.127.3) 并检查 Cisco IOS facts。稍后我会完整解释这个命令，所以现在只需运行它。

```
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ ansible all -i 192.168.127.3, -c network_cli -u jdoe -k -m ios_facts -e ansible_network_os=ios
SSH password: ************
[WARNING]: ansible-pylibssh not installed, falling back to paramiko
192.168.127.3 | FAILED! => {
    "changed": false,
    "msg": "Failed to authenticate: Authentication failed: transport shut down or saw EOF"
}
```

如你所见，它报错并无法正确运行命令。你需要使用 `pip` 命令安装 Python 模块。输入以下 `pip3` 命令并安装所需的模块。

```
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ pip3 install ansible-pylibssh
Collecting ansible-pylibssh
Downloading ansible_pylibssh-1.1.0-cp310-cp310-manylinux_2_24_x86_64.whl (2.3 MB)
--------------------------------------------------------------------
2.3/2.3 MB 6.1 MB/s eta 0:00:00
Installing collected packages: ansible-pylibssh
Successfully installed ansible-pylibssh-1.1.0
```

| ⑰ | 安装完 Ansible 所需的 Python 模块后，第二次运行相同的命令。

```
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ ansible all -i 192.168.127.3, -c network_cli -u jdoe -k -m ios_facts -e ansible_network_os=ios
SSH password:
192.168.127.3 | SUCCESS => {
    "ansible_facts": {
        "ansible_net_api": "cliconf",
        "ansible_net_gather_network_resources": [],
        "ansible_net_gather_subset": [
            "default"
        ],
        "ansible_net_hostname": "R2",
        "ansible_net_image": "flash0:/vios-adventerprisek9-m",
        "ansible_net_iostype": "IOS",
        "ansible_net_model": "IOSv",
        "ansible_net_operatingmode": "autonomous",
        "ansible_net_python_version": "3.10.12",
        "ansible_net_serialnum": "91N1192IYKJFPLDPNMJ8Q",
        "ansible_net_system": "ios",
        "ansible_net_version": "15.7(3)M3",
        "ansible_network_resources": {}
    },
    "changed": false
}
```

|   | 就这样，一个使用 Ansible 的简单命令就能为你获取宝贵的 IOS 设备信息。以下是所使用的 ad hoc 命令的分解说明。在这个阶段，你不需要理解这个命令，但请阅读解释以供将来参考。只需跟着做，熟悉 Ansible。模仿他人，你就能掌握；因此，请紧跟任务，把握节奏并熟悉起来。这就是婴儿从父母那里学习说话的方式。

`ansible all -i 192.168.127.3, -c network_cli -u jdoe -k -m ios_facts -e ansible_network_os=ios`

这个 Ansible ad hoc 命令针对指定主机（清单）中的所有主机，使用 `network_cli` connection 插件连接到位于 192.168.127.3 的思科设备。它使用远程用户 `jdoe` 并提示输入密码（`-k`）。该命令执行 `ios_facts` Ansible 模块来收集关于思科设备的信息，例如主机名、序列号和操作系统版本（`ansible_net_version`）。此外，网络操作系统通过 `ansible_network_os` 变量定义为 `ios`。确保凭据准确、SSH 访问正常且主机可达，以便成功执行。iostype `ios` 同时适用于较旧的 Cisco IOS 和较新的 Cisco IOS-XE 设备。

| ⑱ | 你可以访问 Ansible 的官方网站获取有用的信息和技术文档。Ansible 是 Red Hat 共享的开源软件，Red Hat 提供了非常详细的文档，介绍如何开始使用 Ansible，以及易于理解的网络模块文档。

URL1: [`https://docs.ansible.com/ansible/latest/network/getting_started/first_playbook.xhtml`](https://docs.ansible.com/ansible/latest/network/getting_started/first_playbook.xhtml)

URL2: [`https://docs.ansible.com/ansible/latest/modules/ios_facts_module.xhtml`](https://docs.ansible.com/ansible/latest/modules/ios_facts_module.xhtml)

URL3: [`https://docs.ansible.com/ansible/2.9/modules/list_of_network_modules.xhtml`](https://docs.ansible.com/ansible/2.9/modules/list_of_network_modules.xhtml)



|   | 现在你将探索第一个 playbook，并快速测试 Ansible 能为你做什么。进入网站后，导航到 `first_playbook.yml`，并在你的 `virtualenv` 中，创建一个同名的新 YAML 文件。修改它，将 `Vyatta` 替换为 `Cisco`，第一个 playbook 将如下所示。这个 playbook 将获取你的设备的主机名和操作系统。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `pwd` `/home/jdoe/ch6_virtualenv/venv1` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `nano first_playbook.yml` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `cat first_playbook.yml` `---` `# 表示这是一个 YAML 文件` `- name: Network Getting Started First Playbook` `connection: network_cli` `gather_facts: false` `hosts: all` `tasks:` `    - name: Get config for Cisco devices` `    ios_facts:` `        gather_subset: all` `    - name: Display the config` `    debug:` `    msg: "The hostname is {{ ansible_net_hostname }} and the OS is {{ ansible_net_version }}"` 来源: [`https://docs.ansible.com/ansible/latest/network/getting_started/first_playbook.xhtml`](https://docs.ansible.com/ansible/latest/network/getting_started/first_playbook.xhtml) 直接链接: [`https://docs.ansible.com/ansible/latest/_downloads/588d4b6e9316c8eb903fbe2485b14d64/first_playbook.yml`](https://docs.ansible.com/ansible/latest/_downloads/588d4b6e9316c8eb903fbe2485b14d64/first_playbook.yml) |

| ⑲ | 按照文档运行 `first_playbook.yml`。以下示例使用了 `R2` (192.168.127.3)，但你可以使用其他设备的 IP 地址来运行 `ansible-playbook` 命令。注意 IP 地址后面的逗号——必须附加，所以请小心任何拼写错误。继续运行你的脚本。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ansible-playbook -i 192.168.127.3, -u jdoe -k -e ansible_network_os=ios first_playbook.yml` `# 运行你的第一个 playbook` `SSH password:` ************ `# 输入你的路由器/交换机密码` `PLAY [Network Getting Started First Playbook] *********************************************************` `TASK [Get config for Cisco devices] *******************************************************************` `ok: [192.168.127.3]` `TASK [Display the config] ********************************************************************` `ok: [192.168.127.3] => {` `"msg": "The hostname is R2 and the OS is 15.7(3)M3"` `}` `PLAY RECAP *******************************************************************` `192.168.127.3              : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0` 更改 IP 地址并在其他设备上尝试。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `ansible-playbook -i 192.168.127.244, -u jdoe -k -e ansible_network_os=ios first_playbook.yml` *[...为简洁起见省略]* |

| ⑳ | 20-1. 首先，在当前工作目录中创建一个清单文件。为所有设备添加变量信息，并指定网络设备的操作系统类型。然后，将设备分组为设备类型，使路由器位于同一组，交换机位于同一组，如下所示：`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `nano inventory` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `cat inventory` `[all:vars]` `ansible_network_os = ios` `[routers]` `192.168.127.3` `192.168.127.4` `[switches]` `192.168.127.101` `192.168.127.102` `192.168.127.153` `192.168.127.244` |

|   | 20-2. 现在创建一个简单的 `show_command.yml` 文件，用于获取路由器的时钟和运行时间。因为你不需要重新发明轮子，你将借用我博客中的一个 Ansible playbook 来执行 `show clock` 命令。此练习参考的博客页面是 [`https://wordpress.com/post/italchemy.wordpress.com/2649`](https://wordpress.com/post/italchemy.wordpress.com/2649)。如下所示编写 YAML playbook。如果你想查看编写 YAML playbook 的过程，请访问该博客。`(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `nano show_command.yml` `(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$` `cat show_command.yml` `---` `- name: Running show commands on Cisco IOS` `hosts: routers` `# 目标组，路由器` `gather_facts: false` `# 禁用事实收集以加快速度` `connection: network_cli` `# 使用 network_cli 网络模块` |



### 20-3. 当你对你的 YAML playbook 完全满意后，运行以下命令来仅探测路由器的时钟时间和运行时间。

```yaml
- name: Run multiple commands on Cisco IOS XE nodes
  ios_command:
    commands:
      - show clock # 第一个命令
      - show version | include uptime # 第二个命令
  register: print_output
- debug: var=print_output.stdout_lines
```

```bash
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ ansible-playbook -i ./inventory show_command.yaml -u jdoe -k
SSH password: ************
PLAY [Running show commands on Cisco IOS] **********************************************
TASK [Run multiple commands on Cisco IOS XE nodes] **************************************
ok: [192.168.127.3]
ok: [192.168.127.4]
TASK [debug] *********************************************************************
ok: [192.168.127.3] => {
    "print_output.stdout_lines": [
        [
            "*00:35:39.608 AEST Thu Nov 16 2023"
        ],
        [
            "R2 uptime is 2 hours, 30 minutes"
        ]
    ]
}
ok: [192.168.127.4] => {
    "print_output.stdout_lines": [
        [
            "*00:36:34.563 AEST Thu Nov 16 2023"
        ],
        [
            "r3 uptime is 2 hours, 31 minutes"
        ]
    ]
}
PLAY RECAP ***************888888*********************************************
192.168.127.3              : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
192.168.127.4              : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

### 20-4. 现在打开 `show_command.yml` 文件，并将主机更新为交换机。

```bash
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ nano show_command.yml
```

**之前:**
```yaml
hosts: routers
```

**之后:**
```yaml
hosts: switches
```

### 20-5. 现在再次执行 playbook，你将能够立即从所有四个交换机获取时钟和运行时间信息。如果遇到任何错误，请检查你的代码并查找拼写错误。同时，确保你的 `ansible-playbook` 执行命令是正确的。

```bash
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ ansible-playbook -i ./inventory show_command.yaml -u jdoe -k
SSH password: ************
PLAY [Running show commands on Cisco IOS] *************************************************
TASK [Run multiple commands on Cisco IOS XE nodes] *****************************************
ok: [192.168.127.244]
ok: [192.168.127.153]
ok: [192.168.127.102]
ok: [192.168.127.101]
TASK [debug] ********************************************************************
ok: [192.168.127.101] => {
    "print_output.stdout_lines": [
        [
            "*00:20:02.046 AEST Thu Nov 16 2023"
        ],
        [
            "SW1 uptime is 2 hours, 14 minutes"
        ]
    ]
}
*[...为简洁起见省略]*
ok: [192.168.127.244] => {
    "print_output.stdout_lines": [
        [
            "*14:22:40.039 UTC Wed Nov 15 2023"
        ],
        [
            "SW4 uptime is 2 hours, 16 minutes"
        ]
    ]
}
PLAY RECAP ********************************************************************
192.168.127.101            : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
192.168.127.102            : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
192.168.127.153            : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
192.168.127.244            : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

### 21. 现在，停用测试 Python 虚拟环境，并检查你的本地服务器上是否安装了 Ansible。你的 `venv1` 虚拟化 Ansible 安装并未影响主机操作系统上的 Python 配置。换句话说，Ansible 仅安装在了你的 Python `virtualenv` 中。

```bash
(ansible_venv) jdoe@u22s1:~/ch6_virtualenv/venv1$ deactivate
jdoe@u22s1:~/ch6_virtualenv/venv1$ python
Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import ansible
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ModuleNotFoundError: No module named 'ansible'
>>>
```


在本节中，你已经探索了`virtualenv`和Ansible，拓宽了在Python虚拟环境中测试包的知识。将Ansible集成到你的Python环境中是重要的一步，它揭示了其在管理企业设备方面的强大能力。想象一下Ansible在网络自动化中能为你做些什么。尽管Ansible诞生于管理Linux服务器的需求，但它同样可以用于网络自动化，并且表现出色。Ansible帮助现代网络工程师使用YAML（一种用户友好但功能强大的语言）来自动化各种手动任务。其能力超越了常规，对于任何踏入网络自动化工程领域的人来说都至关重要。对于有志于此的人来说，强烈建议深入学习Ansible及其高级版本——Ansible自动化平台（AAP，前身为Ansible Tower）。如果获取Red Hat AAP的许可存在困难，AWX是一个可行的替代方案。Ansible和网络自动化的领域广阔且复杂，值得用一整本书来专门阐述其intricacies。本书并非关于Ansible网络自动化的专著，因此关于Ansible的讨论到此为止。如果你对Ansible知识的渴望依然强烈，Red Hat的官方Ansible网站或专门的学习资料可以满足你的好奇心。我在我的著作《*Ansible 网络自动化入门：实用指南*》（2023年，Brendan Choi和Erwin Medina著）中深入探讨了这些内容。

现在，让我们将焦点转移到在另一个Python虚拟环境中集成pyATS。探索pyATS如何从其他工具中脱颖而出，将揭示其在网络自动化领域的独特优势。

### 实验 2：在 virtualenv 中快速上手 pyATS (Genie)

大约在2016年，Cisco在Genie框架之上推出了pyATS，重新定义了网络自动化。pyATS确实是Cisco系统内部支持的核心框架，最初是为Cisco内部工程团队的需求而开发的。它利用Genie库作为pyATS的标准库，而XPRESSO则作为其Web仪表板。它迅速演变为Cisco DevNet的自动化解决方案。植根于Genie能力的pyATS，在简化跨Cisco平台和Cisco DevNet功能的网络测试与运维方面变得颇具影响力。目前，pyATS在Cisco的DevNet自动化环境中扮演着重要角色。请访问“[pyATS 入门](https://developer.cisco.com/docs/pyats-getting-started/)”页面，获取有关这个实用工具的更多信息。然而，在网络自动化领域，pyATS虽然相对较新，但主要用作信息收集和网络系统监控的工具，而不是像Red Hat的开源工具Ansible那样作为全面的配置管理工具来运行。

需要注意的是，pyATS并非定位为主要自动化工具，而是作为辅助性的网络工具。其一些关键支持的特性包括：

*   作为Cisco内部工程师的默认测试框架，用于各种Cisco平台和功能，执行诸如CI/CD、冒烟测试、回归测试、规模测试、高可用性测试和解决方案测试等任务。

*   在Cisco工程师和开发者中拥有相当规模的用户群。

*   pyATS作为一个开源、平台无关的库系统（Genie）运行，并提供一个Web仪表板（XPRESSO）来管理测试套件、测试床、结果和洞察。

*   它通过库、扩展、插件和API提供对其他工具的集成支持。

*   它允许在基础设施栈之上创建自定义的业务逻辑和解决方案。

*   它主要专注于Cisco设备，不如其他工具流行。

尽管Cisco的pyATS文档非常详尽，但它并非为网络配置管理任务而设计。**如果你的网络自动化目标超出了Cisco生态系统，探索供应商中立的工具将更适合多样化的用例。** 停留在Cisco的领域内？那么投入时间学习pyATS和相关的Cisco工具会很有益处。然而，对于以设备为中心的自动化，用Nornir增强pyATS变得至关重要。Nornir主要基于Python，在处理网络设备（尤其是Cisco设备）方面表现出色。它通过专注于设备编排和简化的网络管理来补充pyATS。为了实现更广泛、多供应商的网络自动化，将NAPALM与pyATS和Nornir结合使用，可以形成一个强大的组合。NAPALM是一个跨供应商的库，它增强了pyATS和Nornir的功能，为跨各种平台的网络设备交互和配置提供了多样化的支持。策略性地选择这些工具，可以让你根据特定需求和网络环境，实现全面的网络自动化方法。然而，对Nornir的需求凸显了掌握Python的重要性。

URL: [`https://developer.cisco.com/docs/pyats/`](https://developer.cisco.com/docs/pyats/) (pyATS 介绍)

URL: [`https://developer.cisco.com/docs/pyats-getting-started/`](https://developer.cisco.com/docs/pyats-getting-started/) (pyATS 入门)

在开始本实验之前，请查看图6-2。与之前的`virtualenv`实验类似，你将创建一个新目录并在其中初始化`virtualenv`。请按照以下步骤开始为pyATS设置新的`virtualenv`。

| **#** | **任务** |
| --- | --- |
| ① | 创建一个名为`mygenie`的新目录，并使用`cd`命令进入该目录。进入目录后，创建一个新的虚拟环境来测试pyATS。要创建并激活pyATS测试环境，请键入以下命令：`jdoe@u22s1:~/ch6_virtualenv/venv1$` **mkdir mygenie && cd mygenie**`jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **python -m venv genie_venv**`jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **ls genie_venv**`bin  include  lib  lib64  pyvenv.cfg``jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **source ./genie_venv/bin/activate**`(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` |
| ② | 安装pyATS及其库。如果收到一些与`bdist_wheel`相关的消息，可以忽略这些消息并继续。`(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **pip install pyATS[library]**`Collecting pyATS[library]``Downloading pyats-23.10-cp310-cp310-manylinux2014_x86_64.whl (4.4 MB)`━━━━━━━━━━━━━━`4.4/4.4 MB 6.2 MB/s eta 0:00:00``Collecting pyats.log<23.11.0,>=23.10.0`*[...为简洁起见已省略]*`l.yaml.clib-0.2.8 six-1.16.0 smmap-5.0.1 tftpy-0.8.0 tqdm-4.66.1 typing-extensions-4.8.0 unicon-23.10 unicon.plugins-23.10 urllib3-2.1.0 wcwidth-0.2.10 wheel-0.41.3 xmltodict-0.13.0 yamllint-1.33.0 yang.connector-23.10 yarl-1.9.2` |

| ③ | 运行 `git clone` 命令从 [GitHub.com](http://github.com) 下载 Cisco 测试自动化示例。 |
|---|---|
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `git clone` [https://github.com/CiscoTestAutomation/examples](https://github.com/CiscoTestAutomation/examples) |
| | ``` |
| | Cloning into 'examples'... |
| | remote: Enumerating objects: 1414, done. |
| | remote: Counting objects: 100% (262/262), done. |
| | remote: Compressing objects: 100% (156/156), done. |
| | remote: Total 1414 (delta 137), reused 150 (delta 87), pack-reused 1152 |
| | Receiving objects: 100% (1414/1414), 1.17 MiB &#124; 3.83 MiB/s, done. |
| | Resolving deltas: 100% (709/709), done. |
| | ``` |

| ④ | 然后运行 `pyats run job` 命令来检查 pyATS 的运行状态。如果 `basic_example_job.py` 运行成功，则说明安装正确，可以开始使用了。 |
|---|---|
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `cd examples` |
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie/examples$` `pyats run job basic/basic_example_job.py` |
| | ``` |
| | 2023-11-17T19:28:33: %EASYPY-INFO: Starting job run: basic_example_job |
| | 2023-11-17T19:28:33: %EASYPY-INFO: Runinfo directory: /home/jdoe/.pyats/runinfo/basic_example_job.2023Nov17_19:28:32.478051 |
| | [...为简洁起见已省略] |
| | Pro Tip |
| | ------- |
| |     Try the following command to view your logs: |
| |         pyats logs view |
| | ``` |

| ⑤ | 在继续之前，必须安装 Excel 所需的额外库，这些库是后续 pyATS 正常工作的先决条件。 |
|---|---|
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie/examples$` `cd ..` |
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `pip install xlrd xlwt xlsxwriter` |
| | ``` |
| | Collecting xlrd |
| | Downloading xlrd-2.0.1-py2.py3-none-any.whl (96 kB) |
| | [...为简洁起见已省略] |
| | Successfully installed xlrd-2.0.1 xlsxwriter-3.1.9 xlwt-1.3.0 |
| | ``` |

| ⑥ | Genie 使用 YAML 格式的测试床 JSON 文件进行设备连接和认证。安装 `pyats.contrib`，这是一个必需的依赖项。 |
|---|---|
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `pip install pyats.contrib` |
| | ``` |
| | [...为简洁起见已省略] |
| | Successfully installed pyats.contrib-23.10 requests-toolbelt-1.0.0 xlrd-1.2.0 |
| | ``` |

| ⑦ | 接下来，创建一个用于认证的 `testbed.yml` 文件。使用相同的 `pyats create` 命令来创建 `testbed.yml` 文件。以下示例为两台交换机 `sw3` 和 `SW4` 创建了一个 `testbed.yml` 文件： |
|---|---|
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `genie create testbed interactive --output testbed.yml --encode-password` |
| | ``` |
| | Start creating Testbed yaml file ... |
| | Do all of the devices have the same username? [y/n] y |
| | Common Username: jdoe |
| | Do all of the devices have the same default password? [y/n] y |
| | Common Default Password (leave blank if you want to enter on demand): ************ |
| | Do all of the devices have the same enable password? [y/n] y |
| | Common Enable Password (leave blank if you want to enter on demand): ************ |
| | Device hostname: sw3 |
| |     IP (ip, or ip:port): 192.168.127.153 |
| |     Protocol (ssh, telnet, ...): ssh |
| |     OS (iosxr, iosxe, ios, nxos, linux, ...): iosxe |
| | More devices to add ? [y/n] y |
| | Device hostname: SW4 |
| |     IP (ip, or ip:port): 192.168.127.244 |
| |     Protocol (ssh, telnet, ...): ssh |
| |     OS (iosxr, iosxe, ios, nxos, linux, ...): iosxe |
| | More devices to add ? [y/n] n |
| | Testbed file generated: |
| | testbed.yml |
| | ``` |
| | **注意：** 根据已安装的 pyATS 版本，`genie create testbed interactive --output testbed.yml --encode-password` 命令应替换为 `pyats create testbed interactive --output testbed.yml --encode-password` 命令。 |

| ⑧ | 快速查看新创建的 `testbed.yml` 文件。在此示例中，该文件以 YAML 格式表示设备配置，包括连接、凭据、操作系统和设备类型等详细信息。 |
|---|---|
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `ls` |
| | ``` |
| | examples  genie_venv  testbed.yml |
| | ``` |
| | `(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `cat testbed.yml` |


|   | `credentials:`    `default:`        `password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'`        `username: jdoe`    `enable:`        `password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'`    `os: iosxe`    `type: iosxe``sw3:`    `connections:`        `cli:`            `ip: 192.168.127.153`             `protocol: ssh`    `credentials:`        `default:`            `password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'`            `username: jdoe`        `enable:`            `password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'``os: iosxe``type: iosxe``devices:`    `SW4:`        `connections:`            `cli:`                `ip: 192.168.127.244`                `protocol: ssh` |

| ⑨ | 首先，在两台交换机上使用 `genie parse` 命令，后跟 `show version` 命令。您可以使用设备名称来运行命令，如下所示。以下示例显示了 `sw3` 和 `SW4` 的结果。`对于 sw3：``(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **genie parse "show version" --testbed-file testbed.yml --devices sw3**`Using the default YAML encoding key since no key was specified in configuration.``THIS IS A SHARED KEY AND IS NOT SECURE, PLEASE RUN 'pyats secret keygen' AND ADD TO YOUR pyats.conf FILE BEFORE ENCODING ANY VALUES.``0%&#124;                             &#124; 0/1 [00:00<?, ?it/s]/home/jdoe/ch6_virtualenv/venv1/mygenie/genie_venv/lib/python3.10/site-packages/genie/libs/parser/iosxe/c9300/show_idprom.py:7: DeprecationWarning: The asyncore module is deprecated and will be removed in Python 3.12\. The recommended replacement is asyncio``from asyncore import poll3``{`    `"version": {`    `"chassis": "IOSv",`    `"chassis_sn": "92Y1L232FYM",`    `"compiled_by": "sasyamal",`    `"compiled_date": "Tue 28-Jul-15 18:52",`    `"copyright_years": "1986-2015",`    `"curr_config_register": "0x0",`    `"hostname": "sw3",`    `"image_id": "vios_l2-ADVENTERPRISEK9-M",`    `"image_type": "production image",`    `"label": "TEST ENGINEERING ESTG_WEEKLY BUILD, synced to  END_OF_FLO_ISP",` |

|   |     `"last_reload_reason": "Unknown reason",`    `"main_mem": "574709",`    `"mem_size": {`    `"non-volatile configuration": "256"``},`    `"number_of_intfs": {`    `"Gigabit Ethernet": "16",`    `"Virtual Ethernet": "1"``},`    `"os": "IOS",`    `"platform": "vios_l2",``"processor_board_flash": "0K",`    `"processor_type": "",`    `"returned_to_rom_by": "reload",`    `"rom": "Bootstrap program is IOSv",`    `"rtr_type": "IOSv",`    `"system_image": "flash0:/vios_l2-adventerprisek9-m",`    `"uptime": "11 minutes",`    `"version": "15.2(4.0.55)E",`    `"version_short": "15.2"``}``}``100%&#124;`███████████████████████████████████████████████████████████`&#124; 1/1 [00:02<00:00,  2.02s/it]``对于 SW4：``(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **genie parse "show version" --testbed-file testbed.yml --devices SW4***[...为简洁起见已省略]* |

| ⑩ | 使用以下 `genie parse` 命令检索设备的接口信息：`(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` **genie parse "show ip int brief" --testbed-file testbed.yml --devices sw3**Using the default YAML encoding key since no key was specified in the configuration.`THIS IS A SHARED KEY AND IS NOT SECURE, PLEASE RUN 'pyats secret keygen' AND ADD TO YOUR pyats.conf FILE BEFORE ENCODING ANY VALUES.``0%&#124;                     &#124; 0/1 [00:00<?, ?it/s]/home/jdoe/ch6_virtualenv/venv1/mygenie/genie_venv/lib/python3.10/site-packages/genie/libs/parser/iosxe/c9300/show_idprom.py:7: DeprecationWarning: The asyncore module is deprecated and will be removed in Python 3.12\. The recommended replacement is asyncio``from asyncore import poll3``{`    `"interface": {`        `"GigabitEthernet0/0": {`        `"interface_is_ok": "YES",`        `"ip_address": "unassigned",`        `"method": "unset",`        `"protocol": "up",`        `"status": "up"`        `},`    *[...为简洁起见已省略]*        `"Vlan1": {`        `"interface_is_ok": "YES",`        `"ip_address": "192.168.127.153",`        `"method": "NVRAM",`        `"protocol": "up",` |


⑪ 在 nano 文本编辑器中修改 `testbed.yml` 文件，以包含所有 CML 路由器和交换机。调整 `sw3` 和 `SW4` 的设置以使用 Telnet，同时将其他设备配置为使用 SSH 进行测试。

```yaml
devices:
    SW4:
        connections:
            cli:
                ip: 192.168.127.244
                protocol: telnet
        credentials:
            default:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
                username: jdoe
            enable:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
        os: iosxe
        type: iosxe
    sw3:
        connections:
            cli:
                ip: 192.168.127.153
                protocol: telnet
        credentials:
            default:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
                username: jdoe
            enable:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
        os: iosxe
        type: iosxe
    sw2:
        connections:
            cli:
                ip: 192.168.127.102
                protocol: ssh
        credentials:
            default:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
                username: jdoe
            enable:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
        os: iosxe
        type: iosxe
    SW1:
        connections:
            cli:
                ip: 192.168.127.101
                protocol: ssh
        credentials:
            default:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
                username: jdoe
            enable:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
        os: iosxe
        type: iosxe
    r3:
        connections:
            cli:
                ip: 192.168.127.4
                protocol: ssh
        credentials:
            default:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
                username: jdoe
            enable:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
        os: iosxe
        type: iosxe
    R2:
        connections:
            cli:
                ip: 192.168.127.3
                protocol: ssh
        credentials:
            default:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
                username: jdoe
            enable:
                password: '%ENC{w5PDosOUw5fDosKQwpbCmA==}'
        os: iosxe
        type: iosxe
```

重新运行 `pyats create testbed interactive --output testbed.yml --encode-password` 命令以重新生成此文件。从本章的下载页面获取 `testbed.yml` 文件。由于页面限制，某些内容已被省略。

```bash
(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$ pyats create testbed interactive --output testbed.yml --encode-password
```

⑫ 使用 `show clock` 命令来测试驱动 Genie。Genie 将通过 SSH 连接到 `R2`、`r3`、`SW1` 和 `sw2` 并运行命令，对于 `sw3` 和 `SW4`，Genie 将通过 Telnet 连接并运行命令。确保在 `sw3` 和 `SW4` 上，已在 `line vty 0 15` 下配置了 `transport input all` 命令。您应该会收到来自所有六台设备的当前时间。

```bash
(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$ genie parse "show clock" --testbed-file testbed.yml --devices[hostname]
```

```json
{
    "day": "17",
    "day_of_week": "Fri",
    "month": "Nov",
    "time": "09:46:47.219",
    "timezone": "UTC",
    "year": "2023"
}
```

| ⑬ | 这次，将命令更改为 `show cdp neighbor` 并再次执行命令。`(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `genie parse "show cdp neighbor" --testbed-file testbed.yml --devices[hostname]` *[...为简洁起见已省略]* |
|---|---|
| | ```json
{
    "cdp": {
        "index": {
            "1": {
                "capability": "R S I",
                "device_id": "SW1.pynetauto.local",
                "hold_time": 129,
                "local_interface": "GigabitEthernet0/0",
                "platform": "Gig",
                "port_id": "0/0"
            },
            "2": {
                "capability": "S I",
                "device_id": "SW4.jdoe.local",
                "hold_time": 170,
                "local_interface": "GigabitEthernet0/0",
                "platform": "",
                "port_id": "GigabitEthernet0/0"
            }
        },
        "total_entries": 2
    }
}
```
`100%&#124;`████████████████████████████████████████████████████████████████████`&#124; 1/1 [00:01<00:00, 1.80s/it]` |
| | 如果连接的接口禁用了 CDP，结果将返回错误：解析命令 `show cdp neigh` 或返回空。您可能需要在受影响的接口上启用 `cdp enable` 命令。如果您获得了所有 CDP 信息，则说明已成功完成此任务。 |
| ⑭ | 让我们快速安装本实验中将用到的 `pandas` 库。安装 `pandas` 模块用于数据分析并将数据存储到 Excel 中。`pandas` 是一个 Python 库，用于简化数据操作和分析，提供 `Series` 和 `DataFrame` 等结构以实现高效的数据处理。`(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `pip install pandas` *[...为简洁起见已省略]* |
| | `Successfully installed numpy-1.26.2 pandas-2.1.3 python-dateutil-2.8.2 pytz-2023.3.post1 tzdata-2023.3` |
| ⑮ | 由 Cisco 支持的 pyATS 在数据收集方面表现出色。将其强大功能与 Python 的数据处理能力相结合，可以轻松实现数据收集和存储。该示例展示了 pyATS 与 Python 的 `re` 模块在交互式会话中的结合使用，允许提取变量并存储到 Excel 文件中。您可以遵循此交互式示例，或将其保存为 `.py` 脚本文件。`(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$` `python` |
| | ```
Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import os
>>> show_ver = os.popen('genie parse "show version" --testbed-file testbed.yml --devices[hostname]')
>>> Using the default YAML encoding key since no key was specified in the configuration.
THIS IS A SHARED KEY AND IS NOT SECURE, PLEASE RUN 'pyats secret keygen' AND ADD TO YOUR pyats.conf FILE BEFORE ENCODING ANY VALUES.
```
`0%&#124;                         &#124; 0/1 [00:00<?, ?it/s]/home/jdoe/ch6_virtualenv/venv1/mygenie/genie_venv/lib/python3.10/site-packages/genie/libs/parser/iosxe/c9300/show_idprom.py:7: DeprecationWarning: The asyncore module is deprecated and will be removed in Python 3.12\. The recommended replacement is asyncio`
```
from asyncore import poll3
```
`100%&#124;`████████████████████████████████████████████████████████████████████`&#124; 1/1 [00:01<00:00, 1.68s/it]` *[...为简洁起见已省略]* |
| | `100%&#124;`████████████████████████████████████████████████████████████████████`&#124; 1/1 [00:01<00:00, 1.31s/it]` |
| | `# 按 <Enter> 键一次` |
| | `>>> output = show_ver.read()` |
| | `>>> print(output)` |
| | ```json
{
    "version": {
        "chassis": "IOSv",
        "chassis_sn": "91N1192IYKJFPLDPNMJ8Q",
        "compiled_by": "prod_rel_team",
        "compiled_date": "Wed 01-Aug-18 16:45",
        "copyright_years": "1986-2018",
        "curr_config_register": "0x0",
        "hostname": "R2",
        "image_id": "VIOS-ADVENTERPRISEK9-M",
        "image_type": "production image",
        "label": "RELEASE SOFTWARE (fc2)",
        "last_reload_reason": "Unknown reason",
        "main_mem": "460009"
    }
}
```

|   | `"mem_size": {"non-volatile configuration": "256"}, "number_of_intfs": {"Gigabit Ethernet": "4"}, "os": "IOS", "platform": "IOSv", "processor_board_flash": "0K", "processor_type": "revision 1.0", "returned_to_rom_by": "reload", "rom": "Bootstrap program is IOSv", "rtr_type": "IOSv", "system_image": "flash0:/vios-adventerprisek9-m", "uptime": "52 minutes", "version": "15.7(3)M3", "version_short": "15.7"}``}`*[...为简洁起见已省略]*`{``"version": {``"chassis": "IOSv",``"chassis_sn": "92Y1L232FYM",``"compiled_by": "sasyamal",``"compiled_date": "Tue 28-Jul-15 18:52",``"copyright_years": "1986-2015",``"curr_config_register": "0x0",``"hostname": "sw3",``"image_id": "vios_l2-ADVENTERPRISEK9-M",` |

|   | `"image_type": "production image",``"label": "TEST ENGINEERING ESTG_WEEKLY BUILD, synced to  END_OF_FLO_ISP",``"last_reload_reason": "Unknown reason",``"main_mem": "574709",``"mem_size": {``"non-volatile configuration": "256"``},``"number_of_intfs": {``"Gigabit Ethernet": "16",``"Virtual Ethernet": "1"``},``"os": "IOS",``"platform": "vios_l2",``"processor_board_flash": "0K",``"processor_type": "",``"returned_to_rom_by": "reload",``"rom": "Bootstrap program is IOSv",``"rtr_type": "IOSv",``"system_image": "flash0:/vios_l2-adventerprisek9-m",``"uptime": "1 hour, 25 minutes",``"version": "15.2(4.0.55)E",``"version_short": "15.2"``}``}` |

| ⑯ | 正如在交互式会话中确认的那样，输出数据类型是字符串类型，并保存到变量 `output` 中。`>>>` `type(output)` `<class 'str'>` 导入 `re` 模块，并使用您在本书第一部分第 9 章中学到的酷炫正则表达式之一来捕获您需要的特定信息。此处，示例使用了正向先行断言 (`?=`) 和正向后行断言 (`?<=`) 正则表达式示例。在以下代码中，使用正向后行断言和正向先行断言从前一步的输出中获取每台设备的主机名：`>>>` `import re` `>>>` `p1 = re.compile(r'(?<=\"hostname\": \").+(?=\")')` `>>>` `m1 = p1.findall(output)` `>>>` `m1` `['R2', 'SW1', 'SW4', 'r3', 'sw2', 'sw3']` 在以下几行中，再次使用后行断言和先行断言从输出中获取每台设备的运行时间：`>>>` `p2 = re.compile(r'(?<=\"uptime\": \").+(?=\")')` `>>>` `m2 = p2.findall(output)` `>>>` `m2` `['6 hours, 52 minutes', '6 hours, 52 minutes', '11 hours, 14 minutes', '5 hours, 13 minutes', '6 hours, 12 minutes', '11 hours, 39 minutes']` 如果您想使用 Python 将运行时间信息转换为条形图，则必须先将小时和分钟转换为正确的小数格式。查看以下转换，将时间转换为两位小数。以下 Python 代码仅在您的所有设备运行时间超过一小时（60 分钟）时有效，因此运行时间的输出格式为“x hours y minutes”。 |

|   | `>>>` `uptime = []` `# 创建一个名为 uptime 的空列表` `>>>` `for x in m2:` `# for 循环遍历列表 m2 中的每一项` `...`     `y = [int(s) for s in x.split()` `if s.isdigit()] # 如果字符串是数字，则将其保存为 y` `...`    `z = (y[1]/60) # y[1]` `或 y 中的第二个数字是分钟值，将其除以 60 分钟并转换为小数` `...`     `a = round(y[0] + z, 2) # y[0]` `或 y 中的第一个数字是小时值，将其与 z 组合，然后四舍五入到 2 位小数` `...`     `uptime.append(a)` `# 将值 a 追加到 uptime 列表` `...` `>>>` `print(uptime)` `# 打印 uptime 列表的结果` `[6.87, 6.87, 11.23, 5.22, 6.2, 11.65]` 如果您的设备运行时间超过一小时并且您已成功完成此步骤，则可以跳过步骤 ⑰ 直接进入步骤 ⑱。 |

| ⑰ | 仅当您的设备运行时间少于 60 分钟时才执行此任务。使用以下 Python 代码：`>>>` `uptime = []` `>>>` `for x in m2:` `...`     `y = [int(s) for s in x.split() if s.isdigit()]` `...`     `z = (y[0]/60)` `...`     `a = round(z, 2)` `...`     `uptime.append(a)` `...` `>>>` `print(uptime)` `[0.25, 0.22, 0.24, 0.19, 0.18, 0.21]` |

| ⑱ | 现在，使用字典的 `zip` 功能将两个列表转换为 Python 字典。您需要使用 `dict(zip(m1, uptime))` 函数将设备名称列表和运行时间列表（小数形式）合并。结果应如下所示：`>>>` `device_uptime = dict(zip(m1,uptime))` `# 合并 m1 和 uptime 列表，并将它们组成一个字典` `>>>` `print(device_uptime)` `# 显示 device_uptime 字典` `{'R2': 6.87, 'SW1': 6.87, 'SW4': 11.23, 'r3': 5.22, 'sw2': 6.2, 'sw3': 11.65}` 现在使用 `pandas` 模块将字典转换为 `pandas` 数据框，并将其保存为 Excel 电子表格以供报告使用。在将字典转换为 `pandas` 数据框时，您将添加列标题：设备名称的 `host` 和运行时间的 `uptime`。Python 网络自动化的关键成功因素在于您如何处理和处理这些关键数据以满足公司的需求。`>>>` `type(device_uptime)` `# 检查类型` `<class 'dict'>` `>>>` `import pandas as pd` `# 导入 pandas` `>>>` `df = pd.DataFrame(list(device_uptime.items()),columns = ['host','uptime'])` `# 转换为数据框` `>>>` `df`  `# 检查数据框` `host  uptime` `0   R2    6.87` `1  SW1    6.87` `2  SW4   11.23` `3   r3    5.22` `4  sw2    6.20` `5  sw3   11.65` `>>>` `df.to_excel('device_uptime.xlsx')` `# 使用 pandas 的 to_excel 功能将数据框写入 Excel。` `>>>` `exit()` `# 退出 Python` |

| ⑲ | 19-1\. 检查文件是否存在于 `mygenie` 目录中。
```
(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$ ls -lh
total 20K
-rw-rw-r--  1 jdoe jdoe 5.5K Nov 17 21:45 device_uptime.xlsx
drwxrwxr-x 24 jdoe jdoe 4.0K Nov 17 19:26 examples
drwxrwxr-x  5 jdoe jdoe 4.0K Nov 17 19:19 genie_venv
-rw-rw-r--  1 jdoe jdoe 1.7K Nov 17 20:50 testbed.yml
```
19-2\. 确认文件位于您的目录下后，发出 `deactivate` 命令并停止虚拟环境。
```
(genie_venv) jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$ deactivate
jdoe@u22s1:~/ch6_virtualenv/venv1/mygenie$
```
19-3\. 使用 WinSCP 通过 SCP 登录到 `u22s1` (192.168.127.20) 服务器，将 `device_uptime.xlsx` 文件的副本下载到您的 Windows 主机 PC，并在 Excel 中打开它以确认数据已正确保存为 Excel 格式。参见图 6-3 和 6-4。
![](img/563130_2_En_6_Fig3_HTML.jpg)
Win S C P 界面的屏幕截图显示了名为 device uptime dot x l s x 的 Excel 文件的位置。服务器和 P C 中的文件路径分别在相应部分中指示。屏幕顶部提供了不同的工具和菜单。
图 6-3
WinSCP，从 u22s1 服务器检索 device_uptime.xlsx
![](img/563130_2_En_6_Fig4_HTML.jpg)
电子表格的屏幕截图显示了 6 台主机的运行时间，如下所示。R 2, 6.87。S W 1, 6.87。S W 4, 11.23。r 3, 5.22。S W 2, 6.2。S W 3, 11.65。
图 6-4 主机 PC，在 Excel 中打开 device_uptime.xlsx |

| ⑳ | 现在，在您的 Windows 主机 PC（或 Ubuntu 服务器的桌面）上，您可以编写一个简单的 Python 代码，将步骤 ⑱ 中的字典转换为图表。您也可以使用 `pandas` 读取 Excel 文件并将其转换为数据框以达到相同的结果。（这在 Linux 命令行中效果不佳，因为它没有直接的图形界面支持。）在从 Windows 主机 PC 的命令提示符编写脚本之前，请使用此处显示的 `pip3` 命令安装 `pandas` 和 `matplotlib`：
```
C:\Users\brendan>cd Desktop
# 将用户名更新为您的用户名
C:\Users\brendan\Desktop>pip3 install pandas
[...为简洁起见已省略]
Successfully installed numpy-1.26.2 pandas-2.1.3 python-dateutil-2.8.2 pytz-2023.3.post1 six-1.16.0 tzdata-2023.3
C:\Users\brendan\Desktop>pip3 install matplotlib
[...为简洁起见已省略]
Successfully installed contourpy-1.2.0 cycler-0.12.1 fonttools-4.44.3 kiwisolver-1.4.5 matplotlib-3.8.1 packaging-23.2 pillow-10.1.0 pyparsing-3.1.1
``` |

|   | 编写以下代码并将脚本保存在您的 Windows 文档文件夹中。创建一个名为 `device_uptime_graph.py` 的 Python 文件并保存。注意任何拼写错误。
```python
import matplotlib.pyplot as plt  # 导入 matplotlib 库
import pandas as pd  # 导入 pandas 库
device_uptime = {'R2': 6.87, 'SW1': 6.87, 'SW4': 11.23, 'r3': 5.22, 'sw2': 6.2, 'sw3': 11.65}  # 来自步骤 ⑱ 的结果字典
df = pd.DataFrame(list(device_uptime.items()),columns = ['host','uptime'])  # 将字典转换为 pandas 数据框，列标题为 'host' 和 'uptime'
#print(df)
df.plot(kind='bar',x='host',y='uptime')  # 绘制条形图，以 host 为 x 轴，uptime（浮点数）为 y 轴
plt.show()  # 显示图表
```
现在，从 PowerShell 或 Windows 命令提示符运行脚本，或双击该脚本。如果一切正常，您的数据将以条形图的形式呈现，如图 6-5 所示。或者，您可以将数据转换为不同类型的图表，并应用相同的方法将数据转换为数据框并根据需要创建图表。您可以从 Excel 创建相同的图表，但现在您了解了另一种使用 Python `pandas` 和 `matplotlib` 库创建图表以用于某些报告的方法。
```
C:\Users\brend\Documents>python device_uptime_graph.py
``` |

|   | 您可以将文件保存到您的文件夹中。现在您已完成本实验所需的所有任务。
![](img/563130_2_En_6_Fig5_HTML.jpg)
屏幕截图显示了一个条形图，表示不同主机的运行时间，如下所示。R 2, 7。S W 1, 6.9。S W 4, 11。r 3, 5。S W 2, 6。S W 3, 11.5。数值为近似值。
图 6-5 设备运行时间示例的 matplotlib 图表 |

![](img/563130_2_En_6_Fig2_HTML.jpg)

一张 pyATS 实验室的示意图，描绘了多个设备连接到主机 PC 内部的 VMnet8 网络。VMware 虚拟化网络和 GNS3 VM 部分在主机 PC 下方被突出显示。主机 PC 通过一个 IP 地址连接到互联网。

图 6-2

pyATS 虚拟环境实验室使用的设备

在第二个 `virtualenv` 实验室中，Cisco 的 pyATS 被介绍为 Cisco 设备网络自动化的关键工具之一。要获得足够的编码练习，需要独立输入所展示的 Python 代码。结合了之前章节的技能以及像 `pandas` 和 `matplotlib` 这样的新模块，用于数据处理和可视化。利用 Python 的 `re` 和 `pandas`，收集了设备运行时间数据，并将其转换为 `pandas` 数据框，并保存到 Excel 文件中。然后，使用 `pandas` 和 `matplotlib` 将这些数据转换为简单的条形图。这个综合实验室涵盖了 Python 的多个方面，利用网络设备数据进行操作、转换为 Excel 格式，并创建富有洞察力的可视化图表。虽然复杂，但如果你成功完成了这个实验室，这表明你在掌握 Python 方面取得了重大进展。

## 总结

完成本 Python 虚拟环境入门章节中的所有任务后，你已经参与了一系列旨在鼓励创新思维的练习，将 Python 概念与实际网络基础设施管理联系起来。至此，请思考你所在团队或组织中存在的自动化挑战，尤其是在 IT 预算有限的情况下。在本章中，你已经在 Python 中实现了 `virtualenv`，并初步尝试了 Ansible 和 pyATS。现在，是时候探索 Python 应用程序如何在你的专业环境中以各种方式应用了。勇于接受那些通常被回避的挑战，并利用可用的开源和专有工具。展望第 7 章，重点仍将放在虚拟环境中的 Python 上，特别是探索 Docker 上的 Python。Docker 是一个软件容器化平台，为缩减计算能力提供了一种有趣的解决方案，能有效降低运营支出和资本支出，这些通常在 Kubernetes 环境中进行管理。

## 故事时间 2：加倍投入！

撰写一本书是一项艰巨的任务。这既耗费脑力也耗费体力，并且充满了多方面的挑战。我经常建议不要这样做——虽然任何人都可以写作，但并非每个人都能就某个主题写出一本千页巨著。有些人努力成为其领域的权威；另一些人则追求作者的头衔。对许多人来说，包括我自己，分享知识比头衔或金钱回报更重要。成功并不仅仅由金钱收益来定义；它以多种形式体现，包括职业发展、个人成就，以及通过书籍、博客或软件工具等方式对社区的贡献。在 2023 年，没有人写书的主要目的是为了赚钱，尤其是在技术领域，其投资回报率几乎无法让每个小时的价值达到 1 美元。当前出版业的现状常常要求你基于热情来撰写这样一本千页的书籍。此外，在超过十个月的时间里，我眼中的世界就像图 6-6 所示。我用了两周的年假，才在承诺的日期完成了这本书。你必须做出许多个人牺牲，所以，过去的十个月里，我的生活全是工作和写书。

![一张插图展示了一张桌子，上面放着一本书、一台笔记本电脑、一个杯子，以及一套通过电线连接起来的多个电子元件。笔记本电脑屏幕上显示着一个文档页面，标题为《Python 网络自动化入门：首次旅程》。](img/563130_2_En_6_Fig6_HTML.jpg)

图 6-6 我在整个 2023 年眼中的世界

深入探索 Ansible 网络自动化不仅仅是一次练习；我最初对 Ansible 的尝试只是浅尝辄止，未能领会其在网络自动化方面的全部潜力。它的真正力量在于自动化大量繁琐的手动任务。它潜力巨大，但我必须摆脱 Python 程序员的思维模式。向同事教授用于网络自动化的 Python 颇具挑战性，这促使我全面掌握了 Ansible。大约三年前，我曾渴望加入 Red Hat 成为一名 ISP 网络自动化工程师，但我的 Ansible 熟练度不够，导致那扇门关闭了。我决心做到最好，于是加强了学习，目标是成为 Ansible 网络自动化领域的主题专家。然而，在深入钻研 Ansible 网络自动化之前，掌握 Linux 自动化被证明是至关重要的。我在工作场所广泛实施 Ansible，记录经验，通过博客分享见解，并为同事举办培训课程。然而，在近两年的时间里，由于工作变动和适应新的组织文化，撰写一本关于 Ansible 网络自动化的书的愿望一直未能实现。

![三本书的封面从左到右排列。左边的封面有一些外语文字。中间和右边的书封面标题分别是《Python 网络自动化入门》和《Ansible 网络自动化入门》。](img/563130_2_En_6_Fig7_HTML.jpg)

图 6-7 我之前出版过的书籍

在我的第二本书出版两周年之际，Apress 的首席采购经理联系我，希望我撰写这本书的第二版。这个提议很诱人：第一版《Python 网络自动化入门：首次旅程》（2021 年）不仅收回了成本，而且销量很好。我急切地同意了，但有一个条件——在重新着手我第一本书的第二版之前，我要先撰写其续作，一本关于 Ansible 网络自动化的书。对方接受了我的条件，我在六个月内完成了我的第三本书，内容聚焦于 Ansible 网络自动化（见图 6-7）。这是我的第四和第五本书，也是今年的第三本书！虽然长时间坐在电脑前并非我的最爱，但将想法转化为文字并出版，能带来巨大的满足感。如果你计划撰写一本技术书籍，请追随你的热情，而不仅仅是理性。加倍投入，并着手在短短十个月内撰写两本巨著这一大胆任务，可能看起来有些古怪。今年就像一趟激动人心的过山车之旅，考验着我的极限，并推动我在写作之旅中突破自己认为可能的边界。如果你一直在思考将你的经历写下来并与他人分享，那么考虑写一本巨著吧——不迈出那一步，你永远不会知道结果。