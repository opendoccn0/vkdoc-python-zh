# 1. GCP 入门

云计算领域正在不断发展。每天，谷歌、AWS 和 Azure 等云服务商都会推出新的服务。在过去几年中，这些服务已变得更加成熟和稳定，并在企业领域得到迅速采用。开发人员正从本地解决方案转向采用云服务商提供的服务。

你们中的许多人可能已经在云上运行工作负载，并了解其带来的好处。让我们重申一下这些好处：

*   按使用付费：这种方式高效且经济。你只需为你消耗的确切资源量付费。

*   零维护烦恼：在云上运营也意味着无需担心物理硬件基础设施的配置、升级或维护。云服务商负责升级和维护一切，让你能够专注于应用程序开发。

*   轻松扩展：当你的计算需求达到峰值时，服务商提供自动扩展能力，让你无需担心工作负载的波峰和波谷。

*   完全可访问：使你能够随时随地通过任何设备工作。

*   快速部署：加速应用程序开发，因为云上的配置只需几个小时，而传统的基础设施搭建模式则需要数月时间。

多家云服务商正在争夺用户的关注度，这些云服务商各有其优势和能力。

谷歌云平台（GCP）是谷歌提供的一系列云计算服务。他们的服务非常适合现代应用程序开发用户。GCP 在大数据分析、人工智能和容器化领域拥有一些独特的产品。

谷歌首次涉足云计算是在 2008 年 4 月推出的 Google App Engine，当时它作为平台即服务（PaaS）产品提供。它使开发人员能够在谷歌的基础设施上构建和托管应用程序。2011 年 9 月，App Engine 结束预览，2013 年正式采用了谷歌云平台这个名称。随后，该公司发布了各种工具，例如其数据存储层、Cloud SQL、BigQuery、Compute Engine 以及构成当今谷歌云平台的其他工具。

图 1-1 显示，与任何云服务商一样，谷歌提供计算、存储、网络、安全和数据库领域的核心 IaaS（基础设施即服务）服务。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig1_HTML.jpg](img/489070_1_En_1_Fig1_HTML.jpg)

图 1-1

云服务商的核心服务

除了核心服务之外，谷歌还提供 PaaS（平台即服务）服务，例如 Pub/Sub、DataFlow、AI Hub 和机器学习等。这些 PaaS 服务构建在核心服务栈之上。谷歌不断创新以进一步巩固其基础，并持续增加这些 PaaS 服务。

本书重点介绍关系型领域的数据库服务产品。云数据库无疑是企业数据库的未来。数据库即服务（DBaaS）解决了传统本地模式固有的挑战。

谷歌是一家利用其在数据处理方面的优势并在大数据领域确立主导地位的供应商。谷歌的 DBaaS 服务源于其内部数据库管理模型。它为这一类别带来了差异化的产品。此外，与其他供应商相比，谷歌 DBaaS 用户可以实现高度的定制化，这将在后续章节中介绍。

尽管是云领域的后来者，谷歌已迅速崛起，在 DBaaS 领域以该价格提供了最佳性能。

在开始使用任何 GCP 服务之前，你需要了解如何开始使用 GCP。让我们开始探索这个平台。本章将带你了解谷歌云平台。

## 注册

是时候开始使用 GCP 了。第一步是注册 GCP。以下是注册所需的步骤，更适用于首次使用的用户。

注册的主要前提是拥有一个谷歌账号。GCP 使用谷歌账号进行访问管理和身份验证。如图 1-2 所示，在浏览器窗口中输入 [`https://console.cloud.google.com`](https://console.cloud.google.com) 网址，然后点击“免费试用”按钮。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig2_HTML.jpg](img/489070_1_En_1_Fig2_HTML.jpg)

图 1-2

谷歌云平台

你将被重定向到登录页面，如图 1-3 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig3_HTML.jpg](img/489070_1_En_1_Fig3_HTML.jpg)

图 1-3

GCP 登录

这会提示你输入谷歌账号。如果你没有谷歌账号，请按照“创建账号”流程创建一个。如果你符合免费套餐资格，系统将提示你输入账号详细信息，如图 1-4 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig4_HTML.jpg](img/489070_1_En_1_Fig4_HTML.jpg)

图 1-4

GCP 免费套餐注册，步骤 1

选择你的国家/地区，同意服务条款，然后点击“同意并继续”按钮。这将带你进入第二步，如图 1-5 所示，在此步骤中你需要创建并选择你的付款资料。提供所需的结算详细信息；但请放心，除非你手动选择该选项，否则不会自动扣款。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig5_HTML.jpg](img/489070_1_En_1_Fig5_HTML.jpg)

图 1-5

GCP 免费套餐注册，步骤 2

在你创建付款资料并登录时，右侧面板会显示详细信息，如图 1-6 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig6_HTML.jpg](img/489070_1_En_1_Fig6_HTML.jpg)

图 1-6

GCP 免费套餐信息

如你所见，谷歌为每位用户提供 300 美元的免费试用额度，可在 12 个月内使用。这不仅足以探索本书中的所有练习，还能进一步评估 GCP。

指定所有详细信息后，点击“开始免费试用”按钮。

注册完成需要一些时间。一旦必要的验证完成，你将被重定向到谷歌控制台，即可开始使用。

### 注意

如果你已登录某个账号，你将直接被发送到 GCP 云控制台。

## 访问谷歌云平台

现在你已经注册，接下来可以了解如何使用基于 Web 的图形用户界面（云控制台）和命令行（云 Shell）来访问 GCP 服务和资源。

### 云控制台

导航至 [`https://console.cloud.google.com`](https://console.cloud.google.com)。如果您尚未登录，系统会提示您输入 Google 账号凭据。登录后，页面将重定向至云控制台，如图 1-7 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig7_HTML.jpg](img/489070_1_En_1_Fig7_HTML.jpg)

图 1-7

GCP 云控制台

在最顶部的面板中，GCP 图标旁边有一个下拉菜单，其中已选中“My First Project”。这是项目下拉菜单，“My First Project”是您首次登录时自动创建的新项目。

可以将项目视为您工作的容器，其中所有资源与其他项目中创建的资源相互隔离。稍后您将了解项目以及如何创建项目。

控制台中央是一个信息中心，可让您概览所选项目。该视图进一步划分为多个卡片，每张卡片对应特定的信息。

如图 1-8 所示的“项目信息”卡片提供了项目的详细信息，例如名称和 ID，底部还有一个快速链接，方便您修改项目设置。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig8_HTML.jpg](img/489070_1_En_1_Fig8_HTML.jpg)

图 1-8

项目信息卡片

如图 1-9 所示的“Google Cloud Platform 状态”卡片可让您快速检查状态。绿色表示一切运行正常。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig9_HTML.jpg](img/489070_1_En_1_Fig9_HTML.jpg)

图 1-9

GCP 状态卡片

“结算”卡片可让您一目了然地查看所选项目的结算详情，如图 1-10 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig10_HTML.jpg](img/489070_1_En_1_Fig10_HTML.jpg)

图 1-10

结算卡片

还有一个“快速入门”卡片，如图 1-11 所示，您可以在探索 GCP 服务和产品时使用它。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig11_HTML.jpg](img/489070_1_En_1_Fig11_HTML.jpg)

图 1-11

快速入门卡片

在最顶部面板的左侧是导航按钮，如图 1-12 所示。点击此按钮可打开导航菜单，其中列出了所有 GCP 产品并进行分类。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig12_HTML.jpg](img/489070_1_En_1_Fig12_HTML.jpg)

图 1-12

云控制台的左侧导航菜单

后续章节涉及相关领域时，您将再次回来探索此菜单。请随意浏览此控制台以熟悉其功能。

### Cloud Shell

现在您已经熟悉了 Web 控制台，接下来学习如何使用命令和脚本管理资源。

GCP Cloud Shell 选项使您能够直接从命令行访问和管理其资源。点击云控制台右上角的“激活 Cloud Shell”按钮，如图 1-13 所示，即可访问 Cloud Shell。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig13_HTML.jpg](img/489070_1_En_1_Fig13_HTML.jpg)

图 1-13 激活 Cloud Shell

这将打开如图 1-14 所示的弹出窗口。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig14_HTML.jpg](img/489070_1_En_1_Fig14_HTML.jpg)

图 1-14 Google Cloud Shell

点击“启动 Cloud Shell”开始使用。Cloud Shell 会话将在控制台底部的新框架中打开，如图 1-15 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig15_HTML.jpg](img/489070_1_En_1_Fig15_HTML.jpg)

图 1-15 连接 Cloud Shell 会话

初始化 Cloud Shell 会话需要几秒钟，因为 Google 会为此启动一个活动实例。该实例在 Google Cloud 上运行，并提供一个完整的环境来连接云中的各种资源。

Cloud Shell 实例按用户和会话进行配置。实例在会话活动期间持续存在，并在闲置一小时后终止。

初始化后，将为您显示一个命令提示符，如图 1-16 所示。您可以开始输入命令。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig16_HTML.jpg](img/489070_1_En_1_Fig16_HTML.jpg)

图 1-16 Cloud Shell 命令提示符

您可以通过点击 `+` 图标来启动同一实例的多个会话，如图 1-17 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig17_HTML.jpg](img/489070_1_En_1_Fig17_HTML.jpg)

图 1-17 多个 Cloud Shell 会话

这将打开同一实例的新标签页，如图 1-18 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig18_HTML.jpg](img/489070_1_En_1_Fig18_HTML.jpg)

图 1-18 同一实例的 Cloud Shell 新会话

Cloud Shell 会自动验证登录的账号 ID，并将活动/选定的项目设置为当前默认项目。这可以在命令提示符中看到。图 1-19 显示项目 ID 显示在命令提示符上。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig19_HTML.jpg](img/489070_1_En_1_Fig19_HTML.jpg)

图 1-19 默认活动项目

通过 Cloud Shell，可以使用 Cloud SDK `gcloud` 命令和其他实用程序。它们使您能够处理资源并执行大量操作。无需安装或设置任何内容。

让我们开始使用 `gcloud` 输入一些命令。您将首先验证当前默认项目集（参见列表 1-1）。输入 `gcloud config list project` 命令。

```
欢迎使用 Cloud Shell！输入 "help" 可获取帮助。
此会话中的云平台项目设置为 igneous-future-248210。
使用 "gcloud config set project [PROJECT_ID]" 切换到其他项目。
architectbigdata@cloudshell:~ (igneous-future-248210)$ gcloud config list project
[core]
project = igneous-future-248210
您的活动配置是：[cloudshell-30918]
architectbigdata@cloudshell:~ (igneous-future-248210)$
列表 1-1 验证默认项目集
```

此处显示所选项目。接下来，您需要使用 `gcloud auth list` 命令验证哪个活跃账号已通过身份验证，可以处理所选项目（参见清单 1-2）。

```
architectbigdata@cloudshell:~ (igneous-future-248210)$ gcloud auth list
Credentialed Accounts
ACTIVE  ACCOUNT
*       architectbigdata@gmail.com
To set the active account, run:
$ gcloud config set account `ACCOUNT`
architectbigdata@cloudshell:~ (igneous-future-248210)$
清单 1-2 验证活跃账号
```

您可以看到已登录的账号被设置为活跃账号。Cloud Shell 是浏览器上一个功能完备的命令行，因此您可以运行 Linux 命令。

您也可以更改活跃账号以及使用 `gcloud` 命令设置的当前默认项目。输入 `gcloud –h` 可获取关于 `gcloud` 可用命令的帮助信息（参见清单 1-3）。

```
architectbigdata@cloudshell:~ (igneous-future-248210)$ gcloud -h
Usage: gcloud [optional flags] 
group may be           access-context-manager | ai-platform | alpha | app |
asset | auth | beta | bigtable | builds | components |
composer | compute | config | container | dataflow |
dataproc | datastore | debug | deployment-manager |
dns | domains | endpoints | filestore | firebase |
functions | iam | iot | kms | logging | ml |
ml-engine | organizations | projects | pubsub | redis |
resource-manager | scheduler | services | source |
spanner | sql | tasks | topic
command may be         docker | feedback | help | info | init | version
For detailed information on this command and its flags, run:
gcloud --help
architectbigdata@cloudshell:~ (igneous-future-248210)$
清单 1-3 获取命令帮助
```

您可以看到所有命令的列表。使用 `gcloud <<command>> --help` 或 `gcloud help <<command>>`，您可以查看特定命令的用法。

从列出的命令中，确定 `config` 命令的用途。使用 `gcloud config help` 命令（参见清单 1-4）。

```
architectbigdata@cloudshell:~ (igneous-future-248210)$ gcloud help config
清单 1-4 配置命令帮助
```

它会显示关于该命令的完整信息，如清单 1-5 所示。

# NAME
`gcloud config` - view and edit Cloud SDK properties

# SYNOPSIS
`gcloud config GROUP | COMMAND [GCLOUD_WIDE_FLAG ...]`

# DESCRIPTION
The `gcloud config` command group lets you set, view and unset properties used by Cloud SDK.

A configuration is a set of properties that govern the behavior of `gcloud` and other Cloud SDK tools. The initial default configuration is set when `gcloud init` is run. You can create additional named configurations using `gcloud init` or `gcloud config configurations create`.

To display the path of the active configuration along with information about the current `gcloud` environment, run `$ gcloud info`.

To switch between configurations, use `gcloud config configurations activate`.

`gcloud` supports several flags that have the same effect as properties in a configuration (for example, `gcloud` supports both the `--project` flag and `project` property). Properties differ from flags in that flags affect command behavior on a per-invocation basis. Properties allow you to maintain the same settings across command executions.

For more information on configurations, see `gcloud topic configurations`.

# GCLOUD WIDE FLAGS
These flags are available to all commands: `--account`, `--billing-project`, `--configuration`, `--flags-file`, `--flatten`, `--format`, `--help`, `--impersonate-service-account`, `--log-http`, `--project`, `--quiet`, `--trace-token`, `--user-output-enabled`, `--verbosity`. Run `$ gcloud help` for details.

# GROUPS
`GROUP` is one of the following:
`configurations`

清单 1-5 配置帮助输出

### 注意
按 Enter 键浏览输出内容。完成后，按 q 键返回 shell。

现在您知道 `config` 命令可以帮助您管理属性，您可以使用 `gcloud config list` 查看此实例的配置中设置了哪些属性。参见清单 1-6。

```
architectbigdata@cloudshell:~ (igneous-future-248210)$ gcloud config list
[component_manager]
disable_update_check = True
[compute]
gce_metadata_read_timeout_sec = 5
[core]
account = architectbigdata@gmail.com
disable_usage_reporting = False
project = igneous-future-248210
[metrics]
environment = devshell
Your active configuration is: [cloudshell-30918]
architectbigdata@cloudshell:~ (igneous-future-248210)$
```

清单 1-6 查看配置中设置的属性

它仅显示已更改且与默认设置不同的属性。例如，您可以看到账号设置为 Gmail ID，项目设置为所选项目。您可以使用 `gcloud config list –all` 查看所有可通过此命令管理的属性。

它会列出所有属性，其中一些标记为 `unset`。这些属性要么是默认值，要么尚未设置。参见清单 1-7。

```
architectbigdata@cloudshell:~ (igneous-future-248210)$ gcloud config list --all
enabled (unset)
[healthcare]
dataset (unset)
location (unset)
[interactive]
bottom_bindings_line (unset)
bottom_status_line (unset)
completion_menu_lines (unset)
context (unset)
fixed_prompt_position (unset)
help_lines (unset)
hidden (unset)
justify_bottom_lines (unset)
manpage_generator (unset)
multi_column_completion_menu (unset)
prompt (unset)
show_help (unset)
suggest (unset)
[metrics]
environment = devshell
[ml_engine]
local_python (unset)
polling_interval (unset)
[proxy]
address (unset)
password (unset)
port (unset)
rdns (unset)
type (unset)
username (unset)
[redis]
region (unset)
[scc]
organization (unset)
[spanner]
instance (unset)
[survey]
disable_prompts (unset)
Your active configuration is: [cloudshell-30918]
architectbigdata@cloudshell:~ (igneous-future-248210)$
```

清单 1-7 查看配置的所有属性

您已经看到使用 Cloud Shell 是多么简单。这是快速上手 Google Cloud 的简便方法。本书在讲解各个主题时会使用控制台。请随意探索其他命令。

`gcloud` 是 Google Cloud Platform 强大且统一的命令行工具，当您需要编写脚本执行定期、常规操作时尤其有用。与其手动执行步骤，不如运行脚本，将人力从繁琐的任务中解放出来。

### Cloud SDK
当您无法在本地机器上下载软件时，通常会使用 Cloud Shell 选项。但是，由于 VM 实例是临时创建的，当您需要使用 Google Cloud 进行密集开发时，这并不是一个很好的选择。

在这种情况下，下载并使用 Google Cloud SDK 是更好的选择。Google 通过 Google Cloud SDK 提供命令行工具和 API，以便与其服务和资源进行交互。

本书将在后续章节中，当您开始使用 GCP 提供的服务时，再回到其用法。在进一步深入之前，简要了解什么是项目以及如何创建新项目非常重要。

## 项目
当您首次注册 GCP 时，您了解到 GCP 会自动创建一个名为“我的第一个项目”的新项目，这主要用于将该项目的资源与其他项目的资源隔离开来。

项目是基本的组织实体；主要是您创建的所有资源的容器。这是开始使用 GCP 的必要条件。例如，如果您创建一个新实例，它将归属于某个项目。此外，资源产生的任何费用都将计入其所属项目。

### 所有权：项目与结算
项目是顶级的结算实例，这意味着在 GCP 中，结算是在项目级别进行的，而非账户级别。

你最初创建的结算账户默认与项目关联；但是，你可以为创建的每个项目指定不同的结算账户。这样一来，如果你在同一组织内运行多个 Google Cloud 项目，就可以让不同部门或部门内的不同团队来支付费用。

因此，你可以将多个项目关联到单个结算账户，也可以拥有多个结算账户，每个账户关联不同的项目。你可以使用结算菜单来管理按项目划分的结算账户。图 1-20 显示了默认结算账户概览以及与该账户关联的项目。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig20_HTML.jpg](img/489070_1_En_1_Fig20_HTML.jpg)

图 1-20

结算账户概览

图 1-21 显示了与账户关联的上下文菜单。点击上下文菜单可以让你禁用该项目的结算账户或更改结算账户。如果不采取任何操作，项目的结算将继续仅通过此账户进行。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig21_HTML.jpg](img/489070_1_En_1_Fig21_HTML.jpg)

图 1-21

结算账户上下文菜单

项目的结算是根据其内部使用的服务来进行的。

### 项目与隔离

项目不仅拥有资源，还用于将资源彼此隔离。这意味着，如果用户有权查看一个项目，他们将有权访问该项目中的所有资源，但除非另有指定，否则无法查看其他项目中的资源。这对于控制谁能查看什么非常有用。

### 项目作为命名空间

项目也充当命名空间，这意味着项目中的每个资源都必须具有唯一的名称。例如，考虑图 1-22 中描述的实际环境。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig22_HTML.jpg](img/489070_1_En_1_Fig22_HTML.jpg)

图 1-22

实际环境

这里有各种部门和开发团队。团队负责各种产品。每个产品都有一个开发环境、一个测试环境和一个生产环境。

在 GCP 中，每个环境都应表示为一个项目，项目是实现特定目标所需的所有资源的组织单元。因此，在 GCP 中，图 1-22 中的环境将如图 1-23 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig23_HTML.jpg](img/489070_1_En_1_Fig23_HTML.jpg)

图 1-23

实际环境的 GCP 项目组织

你需要创建多个项目，每个项目对应特定的需求或要求。

此外，假设你有针对特定客户的实现。那么你可以拥有特定于客户的项目，其中项目内的资源和更改仅对该客户的用户可见，而对其他用户不可见。

### 创建项目

既然你已经熟悉了项目是什么，那么是时候创建一个项目了。点击最顶部面板中出现的“项目”下拉菜单，如图 1-24 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig24_HTML.jpg](img/489070_1_En_1_Fig24_HTML.jpg)

图 1-24

项目下拉菜单

图 1-25 显示了将出现的弹出窗口，其中列出了“最近使用”下的所有项目。在此例中，默认创建的项目是可见的。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig25_HTML.jpg](img/489070_1_En_1_Fig25_HTML.jpg)

图 1-25

最近使用的项目列表

点击“新建项目”。将出现一个窗口，如图 1-26 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig26_HTML.jpg](img/489070_1_En_1_Fig26_HTML.jpg)

图 1-26

创建新项目

### 注意

如果你使用的是试用配额，则项目数量限制为 23 个。这对于本书中的示例来说已经足够了。

所有项目都包含以下内容：

*   **项目名称**：一个可变的显示名称，在创建时提供。

*   **项目 ID**：此字段会预填充，但你可以更改。该 ID 在 GCP 中是唯一的。项目创建后，无法更改。即使你删除了项目，该 ID 也不能再次使用。

*   **项目编号**：由 GCP 提供。项目创建时自动分配，且为只读。

为了跟随这里的示例操作，请尝试创建一个名为 `ExampleGettingStarted` 的项目。图 1-27 显示了指定了名称的弹出窗口。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig27_HTML.jpg](img/489070_1_En_1_Fig27_HTML.jpg)

图 1-27

项目 `ExampleGettingStarted`

点击“创建”来创建项目。创建项目后，它将开始出现在项目下拉菜单中，如图 1-28 所示。点击下拉菜单并选择该项目。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig28_HTML.jpg](img/489070_1_En_1_Fig28_HTML.jpg)

图 1-28

项目已创建并显示在项目列表中

你将被重定向到 Cloud Console，并且所选项目被设置为活动状态，如图 1-29 所示。

![../images/489070_1_En_1_Chapter/489070_1_En_1_Fig29_HTML.jpg](img/489070_1_En_1_Fig29_HTML.jpg)

图 1-29

新创建项目的 Cloud Console

为了与大多数 GCP 资源交互，你必须为每个请求提供标识项目信息。这可以是项目 ID 或项目编号。

## 总结

本章介绍了 GCP 入门的基础知识。下一章将从 Cloud SQL 开始。