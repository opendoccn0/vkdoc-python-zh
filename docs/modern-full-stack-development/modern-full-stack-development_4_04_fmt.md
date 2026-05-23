# 8. 交付成果：MailBag，服务器

好了！舞台已就绪，演员已到位，观众席灯光渐暗……是时候拉开帷幕，开始演出了！
在本章以及接下来的三章中，是时候将你在前面章节中学到的所有知识付诸实践，构建一些真正的应用程序了！之后，我们将利用你目前学到的一些知识再构建一个应用，但会加入一些其他内容使其更有趣！对于每个应用，我们将使用 Node（或者对于第三个应用，使用 Django）构建一个服务器组件，并使用 React 构建一个客户端组件，但相似之处大致到此为止。这些应用彼此之间将非常不同，每个应用都将使用一系列支持技术来完成其功能。我们将使用不同的技术、方法和架构，以便你能尽可能广泛地了解现代全栈应用程序开发在现实世界中的样子。

## 我们在构建什么？

第一个应用程序将被命名为 MailBag。这是一个通用术语，特指一种用于收集、携带、分类和整理不同类型邮政物品的袋子。如果你曾见过你友好的邻居蜘蛛侠……呃，邮递员（或者更包容地说，邮递人员，但这样就不太符合这里的笑话了，所以请将就一下！）……背着一个装有邮件的袋子，那就是一个邮袋。如果你曾在约翰·韦恩的西部老片中看到一个人骑着马，背着一个装有邮件的袋子，那也是……注意了……MAILBAG（邮袋）！
不过，在我们的案例中，不涉及马匹，也没有邮政物品。不，我们关心的是数字邮件、电子邮件，或者说 email！将这两个词合并成 MailBag，我们就得到了一个电子邮件应用程序，或者更常见的叫法，一个`网页邮件`系统。这就是我们要构建的东西！

## 基本需求

任何时候构建应用程序，有一份需求列表都会有所帮助。那么，让我们为 MailBag 制作这样一份列表。要明白，我们并不是要完全复制 Gmail、Outlook Mail 或任何其他知名的网页邮件系统。不，我们将只构建这些系统提供功能的一小部分，但我们会涵盖那些可能是最核心的元素，并且我们会选择那些能让我们构建一个好用、有用，并且对你（读者）来说最关键的是具有教育意义的应用程序，同时其范围不会过于庞大：

*   MailBag 将由两部分组成：一个服务器，它将充当代理，并与某个邮件服务器通信；以及客户端，它将与我们的服务器通信以完成其工作。

*   MailBag 服务器将与一个电子邮件服务器通信，该服务器的详细信息将存储在 MailBag 服务器上的一个文本文件中（因此这是一个单用户系统），并且它将通过流行的 IMAP 协议（抱歉，POP3 用户！）与该电子邮件服务器通信以检索邮件，并通过 SMTP 协议发送消息。

*   MailBag 服务器将向客户端提供一个 API，允许客户端获取该账户的邮箱列表、所选邮箱的消息列表以及供客户端显示的相关消息详情。它将允许用户删除和发送消息。最后，服务器将提供联系人存储以及用于维护联系人的相关添加和删除功能。

*   本章全部关于服务器，因此客户端的详细信息将在下一章中介绍。不过，从高层次来看，在脑海中有一个画面会有所帮助。我相信你以前见过像 Gmail 这样的网页邮件应用程序，MailBag 在根本上并无不同。客户端将是一个基于 Web 的应用程序，可以在任何 Web 浏览器中查看。它将为用户提供其账户中的邮箱列表、查看所选邮箱内消息列表的能力，以及选择和查看消息并删除消息的能力。当然，它还将允许用户撰写新消息并将其发送到输入的电子邮件地址。我们还会为他们提供一个联系人列表，他们可以向其中添加人员（以及从中删除），并快速发起一封电子邮件。

目前，这就是我们需要知道的全部。在进行全栈开发时，有时采用这种“隧道视野”方法会很有帮助：此时，除了这些粗略的轮廓之外，我们并不关心客户端。相反，你首先主要考虑的是你的客户端需要什么样的 API，*然后*再考虑稍后构建客户端本身。当两者结合起来时，你就得到了完整的 MailBag 应用程序。但是，如果你不试图将整个事情看作一个整体而让自己不堪重负，那么这一切都会容易得多。正如我所说，一点隧道视野可能是件好事，所以我们将把它分成两部分，分别攻克。

## 设置项目

要开始使用 MailBag，我们将创建一个目录作为我们项目的根目录。由于这有两个组件，一个客户端和一个服务器，我们将创建一个 `client` 目录和一个 `server` 目录，并且在每个目录中，我们将创建一个 `src` 目录和一个 `dist` 目录。
`client` 和 `server` 目录各自构成一个独立的项目，我们可以单独处理它们，每个目录显然都有一组源文件，以及一个存放编译后文件的目录（`dist`，distribution 的缩写）。`src` 目录是我们的源文件所在的位置，而 `dist` 是编译后（即可执行）文件在编译后存放的位置。

完成后，从命令行导航到 `server` 目录。由于我们正在构建一个 Node 项目，并且大多数 Node 项目都是 NPM 项目，第一步是初始化一个 NPM 项目：

```
npm init
```

只需接受所有默认值，或许只需提供一个名称，比如“server”或“MailBag server”，随你喜欢，这并不关键。

现在，既然我们知道要用 TypeScript 编写代码，那就继续将 TypeScript 本身安装为开发依赖：

```
npm install –save-dev typescript@4.7.4
```

通常，在启动项目时，你不会像这样指定版本，因为很可能你想使用当时可用的最新版本。然而，为了确保本书中的代码能够正常运行，并且不会被后续版本中的某些内容破坏，我在这些项目的所有代码中都指定了版本。
此时，你可以通过在命令提示符中执行 `tsc` 来确认 TypeScript 是否已可用。
哎呀！它不起作用！

没错，当安装在项目目录本地时，你必须使用 `npx` 来执行它：

```
npx tsc
```

现在应该可以了，会显示基本的使用信息。

接下来，我们也将此初始化为一个 TypeScript 项目：

```
npx tsc -init
```

之后，你不仅会拥有 `package.json` 文件，还会拥有 `package-lock.json` 和 `tsconfig.json` 文件。

现在，我们需要对 `tsconfig.json` 文件做一些调整，具体如下：

*   取消注释 `"outDir"` 元素，并将其值设置为 `"./dist"`。我们希望所有编译后的文件都放入 `dist` 子目录中。

*   在 `"compilerOptions"` 元素之后，添加 `"include": [ "src/**/*" ]`。因此，完成后的文件应具有以下形式：

```
{
"compilerOptions": {
...大量编译器选项...
},
"include": [ "src/**/*" ]
}
```

这将确保 `tsc` 只尝试编译 `src` 目录中的文件。

*   虽然不是必须的，但也要取消注释 `"sourceMap"` 选项，并确保其设置为 `true`，以便于调试。

在最基本的层面上，这就是整个开发环境！

## 源文件概览

现在基本项目结构已经搭建好了，我们来谈谈构成服务器代码库的少量源文件，它们同样位于 `/server/src` 目录中。我们将逐一查看每个文件，但快速总结如下：

*   `main.ts` – 这将是主入口点，我们将在其中定义构成服务器向客户端提供的 API 的函数（下一节会有更多介绍！）。

*   `ServerInfo.ts` – 这将是一个配置文件，提供服务器将要连接的 IMAP 和 SMTP 服务器的详细信息，以及这些信息的存储位置。

*   `IMAP.ts` – 与 IMAP 服务器通信以列出邮箱和邮件并检索邮件的代码。其中会有一个 `Worker` 类。这是我们应用程序其余代码将使用的，以及一些我们需要的接口。

*   `SMTP.ts` – 与 SMTP 服务器通信以发送邮件的代码。与 IMAP 类似，这将有一个 `Worker` 类。

*   `contacts.ts` – 处理联系人（列出、添加和删除）的代码。同样，会有一个 `Worker` 类，以及一个用于描述联系人对象的接口。

除了这些，我们还会有一个我之前提到的、用于存储 IMAP 和 SMTP 服务器信息的配置文件，它位于 `/server` 目录中，名为 `serverInfo.json`。我们很快就会讲到它。
除了 NPM/Node 和 TypeScript 配置文件之外，这就是服务器代码库的全部内容。代码不多，但足以完成任务。

## 添加 Node 模块

下一步是添加我们将要使用的模块和库依赖项。只有五个，但它们对整个项目至关重要！稍后我们将详细讨论每一个，但现在，先添加它们：

```
npm install --save emailjs-imap-client@3.1.0
npm install –save express@4.18.1
npm install --save mailparser@3.5.0
npm install –save nedb@1.8.0
npm install –save nodemailer@6.7.7
```

先预览一下：`emailjs-imap-client` 将提供我们所需的所有 IMAP 功能；`express` 将使我们能够快速轻松地构建 API；`mailparser` 将用于访问邮件的实际内容；`nedb` 将为我们提供一些数据存储能力；而 `nodemailer` 将提供发送邮件的 SMTP 功能。

## 添加类型定义

# 更便捷的开发环境

此时，你可以使用 `tsc` 编译源代码（呃，假设 `src` 目录中*确实有*源代码！）。但当然，之后你需要启动服务器才能用它做点什么。假设 `main.ts` 是我们的主入口点（提示：确实如此！），那么编译后我们会在 `dist` 目录中找到 `main.js` 文件，因此我们可以很容易地启动它，假设我们在服务器目录中：

```
node ./dist/main.js
```

但这并不那么方便：当我们更改源文件时，需要手动编译，然后手动启动服务器（如果服务器已经在运行，还需要先手动关闭它）。肯定有更简单的方法，对吧？是的，有的！

在我们的 `package.json` 文件中，有一个 `scripts` 部分。在这里，我们可以提供 NPM 命令，这些命令可以在命令行中使用，并与它们的功能相关联。简单来说，你定义一个命令，然后告诉 NPM 如果你手动操作，命令行会是什么样子。

假设我们想要一个命令来编译所有源代码，然后启动服务器。这很容易：

```
scripts: { "compile" : "npx tsc && node ./dist/main.js" }
```

请注意，你可能需要根据特定的操作系统进行调整，但最终，`"compile"` 键的值就是你手动执行的操作：先运行 `npx tsc`，再执行 `node ./dist/main.js` 来重新编译源文件并启动服务器。

然而，如果服务器已经在运行，仅凭这一点就会有问题。你仍然需要手动先关闭它。而且，我们还得再次手动执行这个命令（你可以通过 `npm run compile` 来执行），这仅仅比之前好一点点。

为了解决这个问题，我们将添加一个额外的开发依赖项：

```
npm install --save-dev nodemon@2.0.19
```

Nodemon 是一个便捷的模块，它可以监控你的 JavaScript 源文件的变化，并在检测到任何变化时自动重启应用。现在，我们可以执行：

```
node ./node_modules/nodemon/bin/nodemon.js ./dist/main.js
```

之后，每当 `main.js` 发生变化时，nodemon 都会检测到并重启它。这当然更好了，但我们还能做得更好！让我们添加第二个脚本，这样 `package.json` 中的 `scripts` 元素现在变成这样：

```
"scripts": {
"compile": "npx tsc && node ./dist/main.js",
"dev": "node ./node_modules/nodemon/bin/nodemon.js -e ts --exec \"npm run compile\""
}
```

我们所做的是添加了一个使用 nodemon 的 `dev` 命令。但与之前不同的是，我们现在为 nodemon 添加了一个参数，即 `-e` 选项。默认情况下，nodemon 会监控 `.js`、`.mjs`、`.coffee`、`.litcoffee` 和 `.json` 文件的变化。而通过 `-e`，我们可以告诉它监控其他类型的文件，在本例中是 `.ts` 文件。`--exec` 选项用于告诉 nodemon 当这些文件发生变化时该做什么，所以现在每当 nodemon 检测到我们的 TypeScript 源文件发生变化时，它就会执行 `compile` 命令。

一切就绪后，如果我们执行 `npm run dev`，nodemon 就会开始监控我们的 TypeScript 源文件。当有任何变化时，它会编译这些文件，然后启动生成的 `main.js` 文件。现在，我们拥有了一个不错的小工作流：我们可以愉快地修改源文件，而编译和重启将自动完成，让我们的工作更快捷，生活更轻松！

**注意**

如果出现编译器错误，nodemon 仍然会尝试启动应用，因为它不知道不应该这样做。这显然不会顺利，所以当你修改文件时，需要留意控制台，确保修改有效，并且在你期望的时候能够正常运行。

## 起点：main.ts

好了，既然我们已经设置好了开发环境和项目目录，终于可以开始编写一些代码了，从 `main.ts` 文件开始。也就是说，如果我们不需要先绕几个小弯子的话，我们*本来*就可以开始了！在进入代码之前，我们需要讨论几个概念，但不会花很长时间，我保证！完成这些之后，我们就可以进入 `main.ts` 文件，那是我们应用的起点。

## 快速绕道：是时候休息一下了（REST）

表述性状态转移（REST）是一组原则，当它们结合在一起时，描述了如何使用通用标准（通常是 HTTP）来定义客户端-服务器系统中的远程系统接口。尽管 REST 可以基于其他协议工作，但在实践中，除了 HTTP 之外，它很少被使用。REST 是一种与编程语言和操作系统无关的架构。它实际上只是一组最佳实践或模式，甚至并不那么严格！但它允许你以一种事实上的标准方式创建基于 Web 的 API。事实上，万维网就是 REST 架构风格的一种实现，无论你是否意识到这一点！

其核心概念是资源。在 REST 世界中，资源是一个抽象概念，它可以连贯且有意义地以一种能够通过 HTTP 传输的形式来表示。银行账户、用户记录、产品描述，以及用 JSON、XML 甚至纯文本文档形式描述的班级学生名单，都是资源的有效示例。这种文档形式代表事物的状态，无论是当前状态（当客户端从服务器检索资源时）还是更新后的状态（客户端发送给服务器的资源的新版本）。客户端通过向服务器请求资源的表示形式或向服务器发送新的表示形式来发起“状态转移”。当使用这种设计时，提供给客户端的 API 被称为 RESTful。

REST 的主要好处可能在于它的简单性和开销的减少。与必须在通信双方创建和解析的复杂 XML 消息不同，通常使用更简单的数据格式，最著名的是 JSON。这些格式通常更容易创建和使用，但代价是灵活性较差，这在验证方面有时会成为一个问题。

REST 的概念包含三个组成部分。一是 URL 以及如何使用它们来寻址特定资源或资源集合。二是 HTTP 方法及其含义。三是你所操作的已寻址资源的数据格式表示。让我们逐一审视这些问题。

### URL 的乐趣与收益

简单来说，URL 允许你识别你想要与之交互的一个事物或一组事物。在 REST 世界中，URL 标识一个资源或一组资源。当然，你对 URL 了如指掌，因为你每天都在浏览器中使用它们。你也了解资源，即使你没有意识到这一点，因为网页本身就是一种资源。

使用 REST 时，你的 URL 几乎总是引用名词。例如，假设你的网站是 `www.mysite.com`。那么，在 REST 世界中，URL `www.mysite.com/users` 可能指的是你网站上可用的用户集合。`/users` 部分是你感兴趣的资源。如果你使用这样的 RESTful API，你会期望返回一个用户列表以及关于他们的一些数据（暂时不考虑数据格式的问题）。

相反，如果你想检索一个用户名为 `bill_gates` 的特定用户的信息呢？在这种情况下，URL 可能如下所示：

```
www.mysite.com/users/bill_gates
```

请注意，与你通常看到的与网页关联的 URL 不同，这里没有使用查询字符串参数。

```
www.mysite.com?user=bill_gates
```

与类似这样的写法不同，URL 路径本身的部分起到了相同的作用。这里需要注意的关键点是，我们不在 URL 中处理动词。换句话说，不要这样写：

```
www.mysite.com/users/add
```

单词 `add` 是一个动词，这使得它成为一个非 RESTful 的 URL。只有名词才能出现在 URL 中，因为名词描述事物或事物的状态。动词，即对指定资源执行的操作，由 HTTP 方法决定。

**注意**

虽然我在这里展示了，但当你看到 RESTful API 的描述时，通常会发现它省略了域名：例如，只显示 `/users`、`/users/bill_gates` 或 `/users/add`。当然，域名仍然是必要的，以确保对特定资源的引用在整个互联网上是唯一的。

### 赋予方法含义

HTTP 方法是 HTTP `method` 头部属性中有效的一组值。例如，当你在浏览器中打开 `www.google.com` 时，你正在发起一个 HTTP GET 请求，其中 GET 就是方法。如果你像我一样抓取网络流量，如图 8-3 所示，你可以看到这些请求以及与之关联的 GET 方法（初始请求是针对 `www.google.com` 的，随后请求的是该页面加载的资源）。

![](img/491030_2_En_8_Fig3_HTML.png)

图 8-3 抓取一些 HTTP 流量

在 RESTful 接口中，最常见的 HTTP 方法，即 GET、POST、PUT 和 DELETE，被赋予了特定的含义：

*   **GET** – 检索一个（或多个）资源。GET 是唯一被认为是“安全”的方法，意味着它不会导致服务器上的数据更改。
*   **POST** – 创建一个新资源（不安全）。
*   **PUT** – 更新一个现有资源（不安全）。
*   **DELETE** – 删除一个现有资源（不安全）。

现在，如果你上网查阅 REST，你可能会看到这些方法有一些不同的含义，特别是对于 POST 和 PUT。有时，你会看到这样的说法：PUT 用于单个资源的创建和更新，而 POST 用于多个更新。有时，你也会看到建议说，两者都应该使用 POST。另一种观点认为，POST 应该用于不完全符合 REST 模型的情况，比如用户登录请求。这些方法中的任何一种都是有效的，因为它们仍然遵循 REST 的基本原则：URL 定位资源，HTTP 方法描述动作，以及表示对象当前状态（正在转换到或来自的状态）。REST 的解释具有灵活性；这正是关键所在。

### 数据格式对决

REST 三要素的第三部分是状态及其表示。当我们谈论状态时，我们指的是给定资源的当前状态或未来状态。当你发出 GET 请求时，你是在请求资源的当前状态。当你 POST、PUT 或 DELETE 资源时，客户端是在说明操作完成后资源应该处于的未来状态。

当你执行 GET 或 DELETE 时，完成操作所需的所有信息都作为 URL 和 HTTP 头部的一部分指定。方法在头部中，资源在 URL 中，无论它指的是资源集合（例如 `/users`）还是单个资源（例如 `/users/bill_gates`）。

当你执行 PUT 或 POST 时，通常需要传输更多信息。对于一个用户来说，可能是用户名和密码。在这些情况下，数据在 HTTP 请求的正文中传输。类似地，当你 GET 一个资源时，传输的状态也在正文中。

你传输给服务器的数据，或者服务器返回给你的数据，会采用什么形式？简短的回答是，它可以是任何可以通过 HTTP 发送的格式，并且仍然是有效的 REST。然而，JSON 是迄今为止最常用的状态表示格式。其原因很可能是在浏览器中使用 JavaScript 生成和消费 JSON 非常简单，而大多数 RESTful API 正是通过这种方式访问的。JSON 本质上是一种简单的数据格式，即使你需要手动编写代码来生成它，也极其容易（通常不比调用 `JSON.stringify(x)` 来转换对象 `x`，以及类似地，调用 `JSON.parse(x)` 来将 JSON 字符串 `x` 转换为实际对象更复杂）。它比 XML 更简单，并且不需要像 SOAP（简单对象访问协议，用于经典非 RESTful Web 服务的格式）那样基于 XML 的独特语言。

JSON 的缺点在于它对数据类型和结构的要求不够严格。虽然有人尝试为 JSON 创建类似于 XML 模式的东西，其想法是可以根据模式验证 JSON 文档，但这些尝试并未取得很大成功。部分原因是 JSON 非常灵活，而这种灵活性加上其简洁性正是其可取之处。

无论你是否使用 JSON，任何 HTTP 请求，无论是发送到服务器还是来自服务器，都应该指定 `Content-Type` 头部，以便状态表示的接收者知道如何处理它。有时，这种处理是自动的，并且由于你用来进行远程调用的库，它会在你没有专门编码的情况下发生。

对于除 GET（其含义不言自明）之外的各种 HTTP 方法，关于其响应应该是什么存在争议。当你 DELETE 一个资源时，应该返回什么？有些人说应该返回被删除的资源，而另一些人则认为应该显示某种简单的操作成功指示。类似地，当你 POST 一个新资源时，你是否会得到用于 GET 该资源的唯一资源标识符？或者，你发送的资源副本会被回显？也许一个简单的“OK”标识就足够了？你很快就会看到我为这个项目所做的选择，但这最终是一个你需要自己回答的问题，因为与 HTTP 方法的含义一样，没有“一刀切”的答案。

### 额外支柱：响应状态码

尽管我说过 REST 有三大支柱，但从某种意义上说，还有第四个：你的 API 针对不同操作返回的 HTTP 状态码类型。

为客户端在服务器上设置适当的响应码，是使交互尽可能顺畅的关键组成部分。同样，你可以赋予这些状态码不同的含义，同时仍然遵循有效的 REST 原则。不过，关于各种响应码的含义以及如何使用它们（如果你打算使用的话），争议相对较少。有时，你会遇到一些服务，只要不是明显的错误，它们都会返回 HTTP 200。这完全可以接受，但可能不是最有用的做法。

以下列表总结了各种 HTTP 状态响应最常用的含义：

*   **200 – 成功**：此响应码表示操作成功。通常，在删除资源或通过 PUT 更新资源时会使用此状态码。
*   **201 – 已创建**：此响应码常用于通过 POST 创建新资源。
*   **400 – 错误请求**：此响应码通常用于表示通过 PUT 更新或 POST 创建资源时发送的数据格式无效或存在某种格式错误（500 常被用来替代 400）。
*   **401 – 未授权**：此响应码用于表示在执行请求的操作之前需要进行身份验证。
*   **405 – 方法不允许**：当请求的 HTTP 方法不被支持时使用此响应码（例如，在只读接口中，你可能不支持 POST 或 PUT，而 500 常被用来替代此状态码）。
*   **500 – 内部服务器错误**：此响应码通常用于发生前几种情况未涵盖的某种错误时。

总的来说，响应码属于相当明确的区间范围：100–199 被视为“信息性”响应，是客户端可能想知道但对 API 功能不关键的信息；200–299 表示成功响应（虽然 200 最常见，但还有其他有用的状态码，如 201 Created 和 202 Accepted——这取决于你希望 API 为客户端提供多详细的信息）；300–399 表示某种重定向情况，客户端可能需要也可能不需要处理；400–499 用于客户端错误，例如，如果客户端传入了无效的请求参数，则返回 400 Bad Request，或者如果设置了安全机制且客户端无权发起请求，则返回 401 Not Authorized；500–599 表示各种类型的服务器错误，无论是通用的 500 Internal Server Error，还是当请求了你的服务不支持的 HTTP 方法时返回的 501 Not Implemented。你可以在网上深入研究众多状态码，并决定是否要在各种情况下使用更具体的状态码——有很多可供选择！

现在你已经了解了 REST 背后的核心概念。接下来，我们来谈谈如何使用一个流行的 Node 库——Express，在服务器上编写 RESTful API 的代码。

**注意**

为简单起见，MailBag 将省略前面文本中所示的状态码，在所有非错误情况下仅返回 200。这样做本身并没有什么问题，有些人实际上更喜欢这种方法，并认为出于简洁的原因它更好。关于 REST 的大多数事情，至少在现实世界中，更像是指导方针而非你必须遵守的硬性规则，这就是一个例子。

# 另一个快速插曲：Express，为了乐趣和效益

Express（[`https://expressjs.com`](https://expressjs.com)）可能是目前最流行的 Node 模块，它是一个用于创建 Web 应用程序的极简（但高度可扩展）框架，为开发者提供了一套强大的功能，可以从应用程序代码中消除大量样板代码。Express 提供了广泛的 API、实用方法以及它所谓的中间件，以满足现代 Web 应用程序日常所需的许多功能。作为一个极简、轻量级的框架，意味着 Express 在提供所有其他功能的同时，还能提供出色的性能。

Express 对于编写 RESTful API 代码特别有用，但绝非仅限于此。如果你回顾一下第[2](http://dx.doi.org/10.1007/978-1-4842-5738-8_2)章，其中展示了 Node 中 Web 服务器的基本结构，你会注意到那里没有提到 HTTP 方法。实际上，任何类型的任何请求都将由提供的单个回调函数处理。这意味着如果你想实现一个 RESTful 服务，该回调函数需要检查请求对象，确定 HTTP 方法，然后相应地分支处理。这并不特别困难，但这是你必须自己编写的代码，而且可能会变得混乱。此外，由于 REST 基于 URL 结构，你需要编写代码来解析 URL，以确定要处理哪个资源。同样，这并非高深莫测，但也是你必须自己完成的工作。

使用 Express 可以避免所有这些麻烦。相反，你可以编写如下代码：

```javascript
const app = express();
app.get("/cars/:vin", function(inRequest, inResponse) {
    // 返回一个具有特定 VIN 编号的汽车对象
});
app.listen(8080);
```

在这里，你创建了一个 Express 应用程序实例，这是你用 Express 做所有事情的基础。然后，你告诉应用程序，对于形式为`/cars/:vin`的 URL 的 GET 请求，执行给定的函数。URL 中的`:vin`部分告诉 Express，在 URL 中的`/cars`之后会有一个值，你希望该值出现在 Express 从 URL 解析出的参数集合中，并且你想将其命名为`vin`（然后你可以通过`inRequest.params.vin`在函数中访问它）。如果你不知道，VIN 是“车辆识别码”的缩写，它是一个唯一标识每辆制造出来的汽车的号码。因此，假设你有一个 VIN 号码数据库，对此 URL 的 GET 请求可以返回一个代表与指定 VIN 号码相关联的汽车的对象。最后，你只需通过告诉 Express 要监听哪个端口来启动 Express 应用程序。就是这样！无需自己解析 URL，无需处理不同的请求方法，甚至无需自己创建服务器。Express 为你处理所有这些细节！

当然，你可以为所有其他 HTTP 方法指定处理程序，并且可以在函数中做任何你想做的事情，返回任何你想要的内容，按你认为合适的方式设置状态码，等等。

与我们迄今为止讨论的所有内容一样，Express 还能做更多的事情，你将在本文的服务器代码中看到其中的一部分，但我们只是浅尝辄止。Express 无疑是 Node 工具箱中的一个强大工具！

# 回到代码！

好的，终于，我们来到了这里，查看`main.ts`中的代码！它的开头相当平淡无奇：

> 注意
>
> 对于本章及接下来五章中的所有源代码清单，所有注释都已从代码中移除，并且代码可能经过了一些压缩和重新格式化，以节省印刷页面上的空间。不过，书中的实际可执行代码与源代码包中的代码是相同的。

```typescript
import path from "path";
import express,
{ Express, NextFunction, Request, Response } from "express";
import { serverInfo } from "./ServerInfo";
import * as IMAP from "./IMAP";
import * as SMTP from "./SMTP";
import * as Contacts from "./Contacts";
import { IContact } from "./Contacts";
```

我们需要导入几个模块，在代码中遇到它们时，我们会逐一说明各自的用途。不过请注意，前两个导入是针对一个核心 Node 模块（`path`）以及 Express 和一些 Express 相关内容的。剩下的四个是应用导入，也就是我们将要编写的代码。

导入之后的第一段实际代码如下：

```typescript
const app: Express = express();
```

正如上一节所讨论的，这创建了我们的 Express 应用。现在，是时候为 Express 添加一些中间件了，也就是我们需要 Express 应用使用的一些额外功能：

```typescript
app.use(express.json());
```

这个中间件负责解析包含 JSON 的传入请求体，我们很多请求都会包含 JSON。得益于这个中间件，我们的应用代码将接收到由传入数据生成的 JavaScript 对象，省去了我们自己解析的麻烦。

接下来，我们需要考虑这个服务器需要做什么。首先，当然，它需要提供 RESTful 端点，供我们的客户端应用调用以完成其工作。但它还需要做另一件事：它需要将我们的客户端代码提供给请求它的浏览器。之前讨论 Express 时，我提到过，虽然它非常适合编写 REST API，但这并不是它*全部*的用途。它还可以充当一个基本的 Web 服务器（考虑到你知道 Node 本身就能做到这一点，这很合理！），启用这个功能非常简单：

```typescript
app.use("/",
    express.static(path.join(__dirname, "../../client/dist"))
);
```

静态中间件是 Express 提供的另一个用于提供静态资源的内置中间件。你只需要告诉它这些资源在哪里，任何映射到这些资源的请求都会被处理。我们还没有构建这些资源——这正是下一章的内容——但根据我们创建的目录结构，你知道它们一定在 `client` 目录下，并且可以进一步假设它们在 `dist` 目录中，就像服务器一样。不过，我们需要这个目录的完整路径，这就是 `path` 模块发挥作用的地方，特别是它的 `join()` 方法。这里，我们使用了 Node 提供的一个内置变量 `__dirname`，它表示当前脚本所在的目录名，并将其与指向 `client/dist` 目录的相对路径结合起来。`path.join()` 方法会处理所有路径歧义，最终我们得到一个完全限定的路径，其中包含适用于当前操作系统的正确分隔符，然后将这个路径传递给 `express.static()`。仅此而已，Express 就能为我们即将构建的客户端代码充当 Web 服务器了。

接下来，我们需要耍一个小花招，以便我们稍后的 REST 函数能够正常工作：

```typescript
app.use(function(inRequest: Request, inResponse: Response,
    inNext: NextFunction) {
    inResponse.header("Access-Control-Allow-Origin", "*");
    inResponse.header("Access-Control-Allow-Methods",
        "GET,POST,DELETE,OPTIONS"
    );
    inResponse.header("Access-Control-Allow-Headers",
        "Origin,X-Requested-With,Content-Type,Accept"
    );
    inNext();
});
```

问题是，如果你尝试执行我们接下来要添加的任何 REST 端点，根据你发起调用的方式，你都会遇到 CORS（跨域资源共享）限制。例如，如果你稍后想直接从文件系统加载客户端，而不通过服务器提供（这正是我大部分时间进行开发的方式！），那么你就会撞上 CORS 限制而无法做到。CORS 是内置于 Web 浏览器中的一种安全机制，它确保只有特定的域才能调用你的 REST 服务。如果你在工作中编写一个 REST 服务，你可能只希望你的客户端能够调用它，而不是世界上的任何人。CORS 通过强制你指定允许接受调用的域来保护你免受此影响。如果你想从从文件系统加载的网页中调用 REST 服务（这在开发过程中很常见），也会涉及到 CORS。如果你想使用测试 REST 服务的工具发起请求（我们将在本章后面讨论），同样会涉及到 CORS。在许多此类情况下，默认情况下，CORS 会导致你的调用被拒绝，这对安全有好处，但对开发来说却很糟糕！

CORS 依赖于服务器提供给客户端的几个标头，这些标头都以 `Access-Control-Allow` 开头。浏览器在发起请求之前会向服务器查询这些标头，其值决定了浏览器允许或不允许做什么。

首先，与其指定允许的特定域（因为我也不知道它们！），CORS 有一个通配设置，可以让你从任何地方发起调用。其工作方式是，服务器必须返回一个 `Access-Control-Allow-Origin` 标头，其中列出可以调用它的域。如果该标头的值是星号，那么无论调用来自何处，浏览器都会允许该调用。碰巧，这正是我们想要的！因此，添加这一小段自定义中间件可以确保所有对我们的 Express 服务器的请求都将被允许。

但这还不是全部！我们还必须确定我们将允许哪些 HTTP 方法。如果不这样做，即使我们允许来自任何域的请求，CORS 仍然会阻止我们的请求。这就是第二行代码发挥作用的地方。`Access-Control-Allow-Methods` 标头用于列出我们将接受客户端的哪些 HTTP 方法。

最后，我们还需要告诉 CORS 我们将接受哪些额外的标头，这是通过 `Access-Control-Allow-Headers` 标头完成的。具体来说，对于 MailBag，客户端会发送 `Content-Type` 标头来指示内容是 JSON（用于发送电子邮件或添加联系人的操作，稍后你会看到）。但我也添加了一些其他通常需要的标头。关键是，你可以根据你的服务需求来确定需要哪些标头，并根据你的用例进行配置。

编写自定义中间件（这段代码所做的正是这件事）很简单，只需向 `app.use()` 方法提供一个函数即可。当你像之前那样使用 `express.json()` 时，它实际上也是向 `app.use()` 传递了一个函数。但在这里，我们必须提供我们自己的函数。这个函数必须具有特定的结构；它接收传入的请求、生成的响应以及下一个函数的引用。

你看，当 Express 处理一个请求时，所有通过 `app.use()` 调用注册到应用的中间件会形成一个链。每个中间件依次执行。因此，链中的每个环节都必须执行下一个环节以保持链条继续（或者在必要时中止请求），这是有道理的。这就是为什么在请求对象上设置标头之后，我们的自定义中间件函数会调用 `inNext()`。这延续了链条，因此请求可以继续按需处理。

## REST 端点：列出邮箱

在完成上述准备工作后，我们可以开始为服务添加客户端所需的各种端点，首先是一个获取邮箱列表的函数：

```typescript
app.get("/mailboxes",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const imapWorker: IMAP.Worker = new IMAP.Worker(serverInfo);
            const mailboxes: IMAP.IMailbox[] = await imapWorker.listMailboxes();
            inResponse.json(mailboxes);
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

请记住，REST 告诉我们，检索资源通常应使用 GET 方法，因此使用 `app.get()` 来注册此路径。我们要获取的资源是邮箱列表，因此 `/mailboxes` 是路径的合理选择。

所有 `app.XXX()` 调用（其中 `XXX` 是 HTTP 方法）都需要一个回调函数，在收到匹配的请求时执行，并且它们都会接收传入的请求和用于向调用者生成响应的响应对象。在这里，因为我们要使用 `await` 关键字进行一些异步调用，所以必须在函数前加上 `async` 关键字。

现在，这个函数的功能很简单：它实例化一个 `IMAP.Worker` 对象（我们稍后会看到这个对象），然后调用其 `listMailboxes()` 方法，捕获它返回的 `IMAP.IMailbox` 对象数组。即使没有看到那段代码，希望从概念层面也能很清楚发生了什么。然后，它将这个数组传递给传入响应对象的 `json()` 方法，该方法将该数组编组为 JSON 并返回给调用者。如果在此过程中抛出任何异常，我们将使用 `inResponse.send()` 方法返回一个纯文本的 `"error"` 响应。客户端需要对此做出适当反应，但这将是下一章的故事了！

你将在所有其余端点处理方法中看到这种基本模式，只有微小的变化。从某种意义上说，我们的 Express 应用只是充当 IMAP（以及 SMTP 和联系人）对象的代理，这些对象负责真正的功能。这是一种非常常见的实现模式，因为它很好地分离了职责。这也意味着我们可以在不涉及 Express 的情况下单独测试我们的 IMAP、SMTP 和联系人处理代码。这并不意味着你*必须*以这种方式组织代码，但这是一种合乎逻辑的做法，并且有很多好处。

## REST 端点：列出消息

现在我们已经有了获取邮箱列表的处理程序，让我们创建一个用于获取特定邮箱中消息列表的处理程序：

```typescript
app.get("/mailboxes/:mailbox",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const imapWorker: IMAP.Worker = new IMAP.Worker(serverInfo);
            const messages: IMAP.IMessage[] = await imapWorker.listMessages({
                mailbox : inRequest.params.mailbox
            });
            inResponse.json(messages);
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

是的，正如我所说，这是相同的基本模式，只有一些逻辑上的差异：这次我们调用 `IMAP.Worker.listMessages()`，当然，这次我们得到一个 `IMAP.IMessage` 对象数组。

最后，我们需要能够指定要获取消息的邮箱名称，正如你所见，我们在路径末尾添加了 `:mailbox`（路径中以分号开头的任何内容都被视为此类替换令牌）。这是向 Express 发出的提示，表明路径中 `/mailboxes/` 之后会有一些动态值，我们希望该值作为请求参数呈现给我们的代码，我们可以通过 `inRequest.params.mailbox` 访问它。

## REST 端点：获取消息

接下来，我们需要一个函数来获取特定邮箱中特定消息的正文内容，因为获取消息列表的函数只会获取每条消息的元数据，而不是实际的消息本身：

```typescript
app.get("/messages/:mailbox/:id",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const imapWorker: IMAP.Worker = new IMAP.Worker(serverInfo);
            const messageBody: string | undefined = await imapWorker.getMessageBody({
                mailbox : inRequest.params.mailbox,
                id : parseInt(inRequest.params.id, 10)
            });
            inResponse.send(messageBody);
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

## REST 端点：删除消息

接下来，客户端将需要删除消息的能力：

```javascript
app.delete("/messages/:mailbox/:id",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const imapWorker: IMAP.Worker = new IMAP.Worker(serverInfo);
            await imapWorker.deleteMessage({
                mailbox : inRequest.params.mailbox,
                id : parseInt(inRequest.params.id, 10)
            });
            inResponse.send("ok");
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

这看起来与获取消息的端点几乎相同，因为它需要相同的路径来让客户端唯一标识一条消息。除此之外，只需简单调用 `imapWorker.deleteMessage()`，将邮箱和整数化的消息 ID 传递给它，就可以了。另外，请注意，现在我们使用 HTTP DELETE 方法，以成为优秀的 REST 公民，因此使用 `app.delete()` 方法来注册此端点。

## REST 端点：发送消息

现在，是时候实现发送消息的端点了：

```javascript
app.post("/messages",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const smtpWorker: SMTP.Worker = new SMTP.Worker(serverInfo);
            await smtpWorker.sendMessage(inRequest.body);
            inResponse.send("ok");
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

再次强调，非常简单：使用 HTTP POST 方法发送消息，因此使用 `app.post()` 来注册处理函数。在该函数中，传入的请求正文将包含我们发送消息所需的所有信息，包括目标电子邮件地址、主题和消息文本，并且 `express.json` 中间件会将其很好地解析为一个对象，供我们传递给 `smtpWorker.sendMessage()`。
由于 IMAP 协议负责检索邮箱和消息，而 SMTP 协议用于发送它们，因此为每个协议设置单独的模块是合理的。但是，正如你稍后将看到的，每个模块都提供了一个包含我们调用的方法的 `Worker` 类。我们在这里返回一个简单的 `"ok"` 字符串；不需要更多内容。

## REST 端点：列出联系人

在构建完所有邮箱和消息功能后，我们现在需要将注意力转向处理联系人所需的端点。共有三个端点，首先是一个列出联系人的函数：

```javascript
app.get("/contacts",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const contactsWorker: Contacts.Worker = new Contacts.Worker();
            const contacts: IContact[] = await contactsWorker.listContacts();
            inResponse.json(contacts);
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

嗯，这开始有点重复了，不是吗？确实如此，你现在已经非常熟悉这个模式了，只不过这次处理的是联系人，以及 `Contacts` 模块及其 `Worker` 类。现在，我们处理的是 `IContact` 对象（我保证，它的定义马上就会讲到！），但除此之外，这里并没有什么新内容。

## REST 端点：添加联系人

类似地，添加联系人就像发送消息一样，是另一个 HTTP POST 函数处理器：

```javascript
app.post("/contacts",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const contactsWorker: Contacts.Worker = new Contacts.Worker();
            const contact: IContact = await contactsWorker.addContact(inRequest.body);
            inResponse.json(contact);
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

`contactsWorker.addContact()` 方法将根据 `express.json` 中间件从请求体内容生成的对象来完成所有实际工作，这里我们实际上返回了由 `contactsWorker.addContact()` 返回的已添加联系人。这样做是必要的，因为正如你稍后将看到的，这个对象会包含一个在保存过程中添加的唯一标识符，而客户端需要显示列表中的这个新联系人，并且需要知道这个 ID，以防用户决定删除该联系人。我们当然也可以不这样做，而是让客户端再次调用 GET contacts 端点来获取整个联系人列表（此时列表会包含新添加的联系人），但这会浪费资源。返回已添加的对象可以让客户端无需额外请求就能完成所需操作，这也是 REST 服务中普遍遵循的模式。

## REST 端点：删除联系人

我们只剩下一个端点需要实现，那就是删除联系人的端点。你可能已经猜到，它看起来与删除消息的端点非常相似：

```javascript
app.delete("/contacts/:id",
    async (inRequest: Request, inResponse: Response) => {
        try {
            const contactsWorker: Contacts.Worker = new Contacts.Worker();
            await contactsWorker.deleteContact(inRequest.params.id);
            inResponse.send("ok");
        } catch (inError) {
            inResponse.send("error");
        }
    }
);
```

路径当然不同，这次它包含了要删除的联系人的 ID，而且我们自然使用了 `Contacts` 模块及其 `Worker` 类和它的 `deleteContact()` 方法，但除此之外，都是老一套。也许有点无聊，但逻辑上的一致性也是值得称道的！
现在，RESTful API 已经定义好了，Express 也准备好处理这些请求了，让我们深入了解那些 `Worker` 类的细节，看看实际完成的工作。但是，在此之前，我们还需要查看另一个源文件，才能理解其余部分。

## 必须知道我们在和谁通信：ServerInfo.ts

显而易见，用于 IMAP 和 SMTP 的 `Worker` 类需要知道它们正在与哪个（或哪些）服务器通信。如果没有某个地方的 IMAP 服务器和 SMTP 服务器，代码就无法接收或发送电子邮件。这就是 `ServerInfo.ts` 文件发挥作用的地方：

```javascript
const path = require("path");
const fs = require("fs");
```

首先，我们再次导入 Node 的 `path` 模块，以及 `fs` 模块（即文件系统模块）。请注意，在导入 Node 模块时，通常不需要为引用它们的变量指定类型。

我们需要这些模块来读取存储的服务器信息。这些信息将存储在 `/server` 目录下名为 `serverInfo.json` 的文件中。该文件的内容将是：

```json
{
    "smtp" : {
        "host" : "mail.mydomain.com", "port" : 999,
        "auth" : { "user" : "user@domain.com", "pass" : "xxx" } },
    "imap" : {
        "host" : "mail.mydomain.com", "port" : 999,
        "auth" : { "user" : "user@domain.com", "pass" : "xxx" } }
}
```

你需要创建这个文件并提供相应的信息，MailBag 才能正常工作。我大胆假设这个文件是不言自明的。

现在，我们将定义一个模拟该文件的接口：

```typescript
export interface IServerInfo {
    smtp : {
        host: string, port: number,
        auth: { user: string, pass: string }
    },
    imap : {
        host: string, port: number,
        auth: { user: string, pass: string }
    }
}
```

并且我们将声明一个类型为该接口的变量：

```typescript
export let serverInfo: IServerInfo;
```

现在，目标是读取 `serverInfo.json` 文件，创建一个符合 `IServerInfo` 接口的对象，并且让 `serverInfo` 变量指向该对象。使用 Node 来完成这个任务很简单：

```javascript
const rawInfo: string =
    fs.readFileSync(path.join(__dirname, "../serverInfo.json"));
serverInfo = JSON.parse(rawInfo);
```

使用 `fs.readFileSync()` 函数将文件读取为纯字符串，再次使用 `path.join()` 来获取文件的完整路径。最后，我们将字符串解析成一个对象并赋值给 `serverInfo`。就是这样！之后，内存中就有一个包含连接服务器所需信息的对象了！是的，这意味着 MailBag 是一个单用户网页邮件应用程序，也意味着你不能通过 UI 本身更改服务器信息（嗯，我想你得相信我，直到下一章，但这是真的），我们可以将其视为一个特性，而不是一个 bug！不过，你可能需要留意后面的“建议练习”部分。提示！提示！

## 是时候发送邮件了：smtp.ts

好了，有了在 Express 中构建的基本 API，让我们开始看看两个 `Worker` 类之一——用于发送电子邮件的 `SMTP.Worker` 类背后的代码。这个类位于 `SMTP.ts` 源文件中，它利用了一个 Node 模块来完成繁重的工作，这也是我们理解应用程序代码首先需要查看的内容：

```typescript
import Mail from "nodemailer/lib/mailer";
import * as nodemailer from "nodemailer";
import { SendMailOptions, SentMessageInfo } from "nodemailer";
const nodemailer = require("nodemailer");
```

当然，和大多数模块一样，我们从一些导入开始。前三个与 `nodemailer` 模块相关，我们接下来会快速了解一下这个模块，所以暂时跳过它们。除此之外，我们还从之前查看过的 `ServerInfo.ts` 文件中导入了 `IServerInfo`，该文件包含了连接 SMTP 服务器所需的信息。

之后，我们开始定义 `Worker` 类：

```typescript
export class Worker {
    private static serverInfo: IServerInfo;
    constructor(inServerInfo: IServerInfo) {
        Worker.serverInfo = inServerInfo;
    }
```

实例化时，必须传入服务器信息，然后将其存储在静态成员 `serverInfo` 中。坦白说，将这个成员设为静态是多余的，因为这个类每次使用时都会实例化，所以设为静态并没有实际意义。我这样做只是为了提醒你，在 TypeScript 中，类*可以*有静态成员（而且在这种情况下，设为静态也*没有坏处*）。
这个类的 `sendMessage()` 方法是真正起作用的地方，但在我们查看它之前，需要先快速绕道了解一下（实际上可能不止一次）。

### 快速绕道：Nodemailer

`nodemailer` 模块（[`https://nodemailer.com/about`](https://nodemailer.com/about)）是一个 Node 模块，用于 Node 应用程序，实现“像蛋糕一样简单”的邮件发送（这不是我的原话，是作者自己说的——不过我个人*确实*赞同这个说法！）。这个模块很棒，因为它只是一个单一的模块，没有任何依赖，这在 Node 世界中实属罕见。

使用起来很简单：你创建一个“传输器”（transport），这是一个知道如何通过特定协议（最常见的是 SMTP）来发送邮件的对象，为传输器提供连接所需的任何信息，然后你在传输器上调用 `sendMail()` 方法，向其传递要发送的邮件详情。真的，就这么简单！事实上，它简单到我在这里都不打算展示示例代码，而是直接向你展示 MailBag 中使用的真实代码，并将其作为示例！

### 另一个快速绕道：泛型

但首先，在进入代码之前，我必须先谈一个 TypeScript 的话题，直到现在它还不是必需的：泛型。

简单来说，泛型是一种编写能够处理多种类型的代码的方式。它并非 TypeScript 特有的概念，但在 TypeScript 中经常出现。演示泛型的经典示例如下：

```typescript
function echoMe(inArg: string): string { return inArg; }
```

这是一个简单的函数，除了返回传入的参数外什么都不做。由于参数和返回类型相同，这是一个非常受限的函数：它只适用于 `string` 类型。如果我们想对 `number` 类型做同样的事情呢？例如，有两种选择。一种是：

```typescript
function echoMe(inArg: any): any { return inArg; }
```

将参数和返回类型都设为 `any`（或者指定类型并让 TypeScript 推断为 `any`）是可行的，但这放弃了 TypeScript 在类型安全、IDE 自动补全以及所有那些好东西方面的许多核心优势。另一种选择是将 `echoMe()` 改为 `echoString()`，然后添加第二个函数：

```typescript
function echoNumber(inArg: number): number { return inArg; }
```

当然，这样也行，但现在我们不能仅仅为 `string` 或 `number` 调用 `echoMe()`，而这才是理想的答案，不是吗？

那么，泛型就派上用场了！使用泛型，你可以这样做：

```typescript
function echoMe<T>(inArg: T): T { return inArg; }
```

诀窍是在函数名后面添加 `<T>`。这被称为类型变量（有时称为类型参数或泛型参数，但它们的含义相同，我个人更喜欢类型变量）。字母 `T` 只是一个占位符——你可以使用任何有效的标识符。但 `T` 是最典型的，所以我就用它了！有了这个，我们可以在任何其他地方指定 `T`，比如在参数列表中作为 `inArg` 的类型以及作为返回类型。TypeScript 现在允许传入任何类型，但仍然可以在适当（且可能）的情况下提供关于类型问题的警告和错误。然后你可以像平常一样调用它：

```typescript
alert(echoMe("hello"));
```

然而，如果你现在这样写，你会获得更多好处：

```typescript
alert(echoMe<string>("hello"));
```

这样，TypeScript 会强制参数是 `string` 类型。当它只是一个像这样的静态字符串时，你没有任何收获，但想象一下这样的情况：

```typescript
// a 是传入你函数的某个数组
for (let i = 0; i < a.length; i++) {
    alert(echoMe(a[i]));
}
```

现在，如果数组的类型不是 `string`，TypeScript 会报错，但你仍然可以以同样的方式为 `number` 或任何其他类型使用 `echoMe()`。

请注意，你不必为返回类型使用相同的类型。例如：

```typescript
function echoMe<T>(inArg: T): string {
    return "-" + inArg + "-";
}
alert(echoMe<number>(42));
```

这里，`inArg` 的类型将是 `number`，但我们返回的是一个 `string`。

不过，泛型不仅仅用于函数参数和返回类型。我们也可以将它们应用于接口：

# TypeScript中的泛型

```typescript
interface Args<K, L> { arg1: K, arg2: L }
function logTypes<T, U>(inArg1: T, inArg2: U): Args<T, U> {
    console.log(typeof(inArg1), typeof(inArg2));
    let args: Args<T, U> = {
        arg1: inArg1, arg2: inArg2
    };
    return args;
}
console.log(logTypes<string, number>("frank", 42));
```

这里定义了 `Args` 接口，并且对其包含的两个属性使用了泛型。是的，你没看错：泛型，复数形式！实际上，你可以声明任意数量的类型变量，并按你的意愿使用它们。在这里，我希望两个参数可能具有不同的类型，所以我声明了两个类型变量。并且，为了证明 `T` 没什么特别的，我使用了 `K` 和 `L` 作为标识符。没问题！我甚至可以写成：

```typescript
interface Args<arg1Type, arg2Type> {
    arg1: arg1Type, arg2: arg2Type
}
```

但这对我来说有点多余，不过它确实说明了一点：你实际上可以使用任何你想要的合法标识符；它甚至不需要是单个字母。

接下来，声明了 `logTypes()` 函数，它也有两个类型变量。我还指定了返回类型必须遵守 `Args` 接口的约定，并且再次使用泛型来确保允许任何类型。在函数内部，它只是将两个传入变量的类型输出到控制台，然后返回一个类型为 `Args` 的对象，该对象将传入的参数赋值给其属性。执行时，在控制台中你会看到一行显示“string number”，这证明了在调用 `logTypes()` 时，以及在 `logTypes()` 内部和 `Args` 中，类型都被正确地应用了。请记住，在调用 `logTypes()` 时附加 `<string, number>` 是可选的，因为如果你不写，TypeScript 会推断类型，但我建议这样做是一种良好的编程习惯。

虽然这并不是 TypeScript 中泛型的全部功能，但这些是基础知识，其他一切都只是主题的变体，所以我认为这对于基础知识来说已经足够了。请记住，使用泛型并不总是有意义的，但有时它非常有用，有时你可能会发现你不得不使用它。我们很快就会看到这样一个案例。

回到代码！

# Worker.sendMessage()

好了，现在我们可以看看 `sendMessage()` 方法了，这是 `Worker` 类中唯一剩下的东西。

`sendMessage()` 方法接收一个必须遵守由 nodemailer 定义的 `SendMailOptions` 接口的对象。`inOptions` 对象可以包含诸如 `from` 地址、`to` 地址、抄送地址（`cc`）、密送地址（`bcc`）、邮件的 `subject`（主题）以及邮件的文本内容（`text`）等字段。MailBag 作为一个简单的客户端，只支持 `from`、`to`、`subject` 和 `text`：

```typescript
public sendMessage(inOptions: SendMailOptions):
Promise<void> {
    return new Promise((inResolve, inReject) => {
        const transport: Mail = nodemailer.createTransport(Worker.serverInfo.smtp);
        transport.sendMail(inOptions,
            (inError: Error | null, inInfo: SentMessageInfo) => {
                if (inError) {
                    inReject(inError);
                } else {
                    inResolve("");
                }
            }
        );
    });
}
```

这里出现了一个问题：nodemailer 本身并不提供兼容 async/await 的 API，而是采用回调方式。但是，如果你回到 `main.ts` 的代码，你会发现调用 `Worker` 类时到处都在使用 async/await。这怎么可能呢？

任何时候，只要你有一个基于回调的 API，都可以将其调用包装在 Promise 中。然后从发起调用的函数中返回这个 Promise，调用者就可以使用 async/await 来调用它。接着，在该函数中，你只需让传递给底层函数的回调根据情况执行 reject 或 resolve 即可。

因此，这里所有对 nodemailer 的调用都被包装在创建的 Promise 对象中。在 Promise 内部，首先调用 `nodemailer.createTransport()` 方法，并传入服务器信息。这样我们就获得了与 SMTP 服务器的连接。然后，调用 `transport.sendmail()` 方法，并传入 `inOptions`，其中包含从客户端传入的消息详情。回调函数是 `transport.sendMail()` 的第二个参数，该回调接收一个 `Error` 对象和关于已发送消息的信息。请注意，错误对象可能为 null，这对 TypeScript 来说是一种不同的类型。为了避免编译错误，我们必须像之前看到的那样再次使用联合类型，也就是 `Error | null`。这告诉 TypeScript，`inError` 可以是两种类型之一：`Error` 或 `null`（我们也可以将 `inError` 设为 `any`；这也能达到目的，但可以说，这样就不那么 TypeScript 风格了！）。最后，在回调内部，如果存在错误对象，则说明出了问题，Promise 必须 reject。否则，操作成功，Promise 被 resolve。

这里还有一个细微的问题，这就涉及到我们之前关于泛型的那个小插曲了！注意这里的返回类型是 `Promise<string>`。Promise 这部分很好理解：任何要用 async/await 调用的函数都必须返回一个 Promise。但为什么这里要有一个泛型 `<string>` 呢？

嗯，TypeScript 足够智能，它会查看函数最终返回的内容，无论是 resolve 还是 reject 的结果。如果调用者为接收 Promise 最终结果的变量指定了类型（就像在 `main.ts` 中那样，这是 TypeScript 的良好实践），那么该类型必须匹配，否则 TypeScript 会报错。因此，通过 `Promise<string>`，我们实际上是在对 TypeScript 说：“这个函数返回一个 Promise，但它承诺最终会返回一个字符串，所以请确保接收返回值的变量是这种类型。”泛型变量声明就是我们向 TypeScript 表达这个承诺的最终类型的方式。

# IMAP.ts概述

是时候获取邮件（以及其他内容）了：`IMAP.ts`

在了解了如何发送消息之后，现在是时候了解如何接收消息了——以及如何列出邮箱和其中的消息！此功能位于 `IMAP.ts` 源文件中。

不过，在我们查看实际代码之前，我们又要进行一次我似乎很喜欢的“小插曲”，这次是讨论两个 Node 模块，用于处理 IMAP 协议和解析接收到的邮件正文。

## 快速插曲：emailjs-imap-client 和 mailparser

`emailjs-imap-client` 模块（[`https://github.com/emailjs/emailjs-imap-client`](https://github.com/emailjs/emailjs-imap-client)）负责代表 MailBag 与 IMAP 服务器交互。它自称是“满足您所有 IMAP 需求的低级 IMAP 客户端”。简短，但精辟！

使用它相当简单。首先，创建一个客户端：

```plaintext
const client = new ImapClient(host[,port][,options]);
```

端口和选项是可选的，只有主机是必需的。完成后，您发起一个连接：

```plaintext
client.connect().then(() => { /* 做你想做的事 */ });
```

简而言之，这就是使用它的全部内容。当然，要完成实际工作还需要更多代码。例如，要获取邮箱列表并将其记录到控制台：

```plaintext
client.listMailboxes().then((mailboxes) => {
console.log(mailboxes);
});
```

对于许多操作，您需要先选择一个邮箱。这很容易做到：

```plaintext
client.selectMailbox().then(mailbox) {
// 做你的工作
});
```

我相信你已经明白了。几乎所有你能用 `emailjs-imap-client` 做的事情都是以同样的方式完成的。但是，你也可以使用 async/await 方法，正如你将在 MailBag 代码中看到的那样。

除了这个模块，我们还将使用 `mailparser` 模块（[`https://nodemailer.com/extras/mailparser`](https://nodemailer.com/extras/mailparser)）。原因是，当我们检索消息时，其结构相对复杂，使用起来可能比较棘手。例如，如果正文包含嵌入的图片怎么办？如何处理它们？如何将所有头部信息（如发件人、收件人和密送地址）转换成易于使用的形式？如果你自己编写代码来处理这样的消息，你会很快发现其复杂性急剧膨胀。最好让一个合适的模块来完成这项工作，而这正是 `mailparser` 所做的。

在最简单的形式中，你可以使用 `mailparser` 提供的 `simpleParser`：

```plaintext
const simpleParser = require("mailparser").simpleParser;
simpleParser(source[,options], (err, parsed) => {});
```

`source` 参数是唯一必需的参数，它当然就是消息本身，在我们的例子中，是由 `emailjs-imap-client` 为我们检索到的消息。你将得到一个 `ParsedMail` 对象。该对象包含几个属性，包括 `subject`、`from`、`to`、`date` 和 `text`（消息的纯文本正文）。

与 `emailjs-imap-client` 一样，该 API 是为 async/await 调用设置的，MailBag 代码也将以这种方式使用 `mailparser`。

## 回到代码：IMAP.ts详解

好了，现在来看实际的 `IMAP.ts` 代码！像往常一样，我们从一些导入开始：

```typescript
const ImapClient = require("emailjs-imap-client");
import { ParsedMail } from "mailparser";
import { simpleParser } from "mailparser";
import { IServerInfo } from "./ServerInfo";
```

在这一点上，这些应该是不言自明的。我们知道我们需要上一节讨论的两个模块，没有服务器信息它们就无法工作，所以让我们继续看第一个定义的接口：

```typescript
export interface ICallOptions {
mailbox: string,
id?: number
}
```

我们需要在这里构建四个函数：一个用于列出邮箱，一个用于列出邮箱内的消息，一个用于检索消息，一个用于删除消息。其中，后三个需要调用者指定邮箱名称和消息 ID。更准确地说，所有函数都需要邮箱名称，但只有检索和删除消息需要 ID。因此，`id` 属性被定义为可选的，以便我们可以在所有情况下使用它。

接下来，我们需要一个消息本身的接口：

```typescript
export interface IMessage {
id: string, date: string,
from: string,
subject: string, body?: string
}
```

这将在列出邮箱中的消息以及检索单个消息时使用。区别在于，列出消息时，不会返回消息的正文。我们将有一个单独的函数供客户端调用以获取正文。我们这样做是为了节省带宽：在不确定是否需要正文时（例如列出消息时），返回整个正文是没有意义的。在用户点击消息之前，正文（显然是消息的主体，至少在大多数情况下）是不需要的。这就是为什么 `body` 是可选的。

接下来，我们需要一个邮箱的接口：

```typescript
export interface IMailbox { name: string, path: string }
```

这非常简单！`name` 显然是在屏幕上显示的内容，而 `path` 是代码在执行列出邮箱和检索消息等操作时识别邮箱的方式。`name` 和 `path` 不必匹配；因此，我们需要为它们设置单独的字段。

接下来，我们有一行代码将在模块加载时执行：

```plaintext
process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0";
```

这（极有可能）是使对 IMAP 服务器的调用正常工作所必需的。问题在于，默认情况下，Node 在通过 TLS（传输层安全协议——如果你碰巧不熟悉 TLS，这里有一份很好的参考资料：[`https://tls.ulfheim.net`](https://tls.ulfheim.net)）连接时，会尝试验证服务器提供的证书。此设置告诉 Node 跳过该步骤。需要明确的是，这会使 TLS 连接变得**不安全**，因为你无法确定正在与合法的服务器通信，而这正是验证证书的目的。但要让验证正常工作可能需要相当多的工作，因此此设置允许我们跳过它。需要明确的是，如果你打算在生产环境中使用 MailBag，那么你*一定*要更改此设置！但作为一项学习练习，一个将连接到你自己提供的、因此已知是安全的 IMAP 服务器的练习，我认为这就足够了。另外请注意，如果你一开始就不是通过 TLS 连接到服务器，那么这一切自然都无关紧要。

现在我们来看 `Worker` 类。就像 `SMTP.ts` 文件，以及稍后你会看到的 `contacts.ts` 文件一样，这里的 `Worker` 类是 `main.ts` 中的代码与之交互的对象：

```typescript
export class Worker {
private static serverInfo: IServerInfo;
constructor(inServerInfo: IServerInfo) {
Worker.serverInfo = inServerInfo;
}
```

与 `SMTP.Worker` 一样，`serverInfo` 字段被定义为静态的，这并非必须，只是为了提醒你在 TypeScript 中可以这样做。并且，同样类似于 `SMTP.Worker`，服务器信息被传入构造函数并存储起来。

现在，我们遇到的第一个真正的方法是 `connectToServer()`。这是为了避免冗余：所有其他方法在连接到 IMAP 服务器时都会使用它。它负责创建 `emailjs-imap-client` 对象并将其连接到服务器：

```typescript
private async connectToServer(): Promise {
const client: any = new ImapClient.default(
Worker.serverInfo.imap.host,
Worker.serverInfo.imap.port,
{ auth : Worker.serverInfo.imap.auth }
);
client.logLevel = client.LOG_LEVEL_NONE;
client.onerror = (inError: Error) => {
console.log(
"IMAP.Worker.listMailboxes(): Connection error",
inError
);
};
await client.connect();
return client;
}
```

创建客户端时，传入了来自 `serverInfo` 的 `host` 和 `port`。我们还需要传入用户名和密码。这通过第三个参数完成，你之前应该记得，这是一个可选的选项参数。它可以包含的属性之一是 `auth`，它必须是一个包含 `user`（用户名）字段和 `pass`（密码）字段的对象。

然后，我将客户端的 `logLevel` 属性设置为 `LOG_LEVEL_NONE` 常量（同样来自客户端）。我这样做是为了在运行时保持输出安静，因为如果不这样做，你会得到大量关于正在发生什么的日志记录。如果你需要，它很有帮助，但大多数时候，它只是我们不需要的大量噪音。

之后，在客户端上设置了一个错误处理程序。当调用 `client.connect()` 方法时，如果无法建立与服务器的连接，将使用此处理程序。在这种情况下，我没有做复杂处理：只是记录了错误，仅此而已。没有重试或类似的操作。在这种情况下，我们只会让服务器崩溃，因为无论如何我们*能*做的也确实不多。最后，建立连接，并将客户端返回给调用者。

## Worker.listMailboxes()

接下来是四个主要方法中的第一个，它是用于列出邮箱的方法：

# Worker 类方法

## listMailboxes()

```typescript
public async listMailboxes(): Promise<IMailbox[]> {
    const client: any = await this.connectToServer();
    const mailboxes: any = await client.listMailboxes();
    await client.close();
    const finalMailboxes: IMailbox[] = [];
    const iterateChildren: Function =
        (inArray: any[]): void => {
            inArray.forEach((inValue: any) => {
                finalMailboxes.push({
                    name : inValue.name, path : inValue.path
                });
                iterateChildren(inValue.children);
            });
        };
    iterateChildren(mailboxes.children);
    return finalMailboxes;
}
```

首先，我们使用之前的 `connectToServer()` 方法获取一个客户端。然后，简单地调用 `client.listMailboxes()` 来获取列表。接着我们调用 `client.close()`，因为不再需要连接了（请注意，在某些情况下客户端实际上无法重用，所以为了避免问题并保持简单，我假设它总是如此；因此，每次方法调用都会关闭连接并构建一个新的客户端）。

现在，这里有一个复杂之处：你获得的邮箱列表是分层的。例如，你得到的可能是这样的：

```json
{
    "root": true,
    "children": [
        {
            "name": "INBOX",
            "delimiter": "/",
            "path": "INBOX",
            "children": [],
            "flags": ["\\HasNoChildren"],
            "listed": true,
            "subscribed": true
        },
        {
            "name": "[Gmail]",
            "delimiter": "/",
            "path": "[Gmail]",
            "flags": ["\\Noselect","\\HasChildren"],
            "listed": true,
            "subscribed": true,
            "children": [
                {
                    "name": "All Mail",
                    "delimiter": "/",
                    "path": "[Gmail]/All Mail",
                    "children": [],
                    "flags": ["\\HasNoChildren","\\All"],
                    "listed": true,
                    "specialUse": "\\All",
                    "specialUseFlag": "\\All",
                    "subscribed": true
                }
            ]
        }
    ]
}
```

这是一个问题，因为在客户端上，我想要呈现一个扁平的邮箱列表。除了这个问题之外，客户端只关心 `name` 和 `path`，这里提供的其他属性都不需要。所以，我们有一些工作要做！
`iterateChildren()` 函数被递归调用来处理层级结构。对于遇到的每个邮箱，无论它在层级结构中的哪一层，它都会被添加到 `finalMailboxes` 中。但添加的是一个仅包含 `name` 和 `path` 的新对象。然后，`children` 属性被传递给 `iterateChildren()` 以继续遍历层级结构。
最终，`finalMailboxes` 将是一个一维对象数组，每个对象包含 `name` 和 `path`，完全符合客户端的需求。完美！

## listMessages()

为了列出指定邮箱中的消息，提供了 `listMessages()` 方法：

```typescript
public async listMessages(inCallOptions: ICallOptions): Promise<IMessage[]> {
    const client: any = await this.connectToServer();
    const mailbox: any = await client.selectMailbox(inCallOptions.mailbox);
    if (mailbox.exists === 0) {
        await client.close();
        return [ ];
    }
    const messages: any[] = await client.listMessages(
        inCallOptions.mailbox, "1:*", [ "uid", "envelope" ]
    );
    await client.close();
    const finalMessages: IMessage[] = [];
    messages.forEach((inValue: any) => {
        finalMessages.push({
            id : inValue.uid, date: inValue.envelope.date,
            from: inValue.envelope.from[0].address,
            subject: inValue.envelope.subject
        });
    });
    return finalMessages;
}
```

在这种情况下，实例化并配置客户端后，我们需要选择一个邮箱进行操作。`inCallOptions` 对象会在其 `mailbox` 字段中包含邮箱名称，因此我们将其传递给 `client.selectMailbox()`，并返回一个邮箱对象。不过，请注意，这个对象似乎没有对应的类型；因此，使用了 `any`（客户端也是如此）。接下来，我们需要找出有多少条消息。对我来说这有点奇怪，但邮箱对象的 `exists` 属性值告诉了我们这一点。如果没有消息，则返回一个空数组。

然而，如果确实有消息，我们需要检索它们。为此，需要调用 `client.listMessages()` 方法。该方法接收邮箱名称、要检索的消息以及我们需要的属性作为参数。第二个参数是一个查询，用于确定我们将获取哪些消息。在这里，我指定了要从第一条消息开始获取所有后续消息（星号，通常表示所有或任意值）。如果你想实现分页机制，也许可以用 `"1:10"` 获取前十条，但这样代码很快就会变得非常复杂（接下来的十条会是 `"11:20"`，依此类推，并且你需要从客户端传递这些信息并进行跟踪，等等）。对于每条消息，我只需要消息的唯一 ID 和关于它的元数据，称为信封。关键是，此时我们不需要消息正文。

对于返回的每条消息，都会构建一个对象，从 `client.listMessages()` 返回的对象中提取客户端所需的信息：唯一的消息 `id`、发送的 `date`、`from`（仅电子邮件地址，位于返回对象的 `address` 属性中）以及 `subject`。最终返回包含这些对象的 `finalMessages` 数组，我们的工作就完成了！

## getMessageBody()

由于 `listMessages()` 不返回消息正文，我们需要一个函数来获取它，这就是 `getMessageBody()` 的用武之地：

```typescript
public async getMessageBody(inCallOptions: ICallOptions): Promise<string> {
    const client: any = await this.connectToServer();
    const messages: any[] = await client.listMessages(
        inCallOptions.mailbox, inCallOptions.id,
        [ "body[]" ], { byUid : true }
    );
    const parsed: ParsedMail = await simpleParser(messages[0]["body[]"]);
    await client.close();
    return parsed.text;
}
```

`emailjs-imap-client` 中没有专门获取正文的函数，你只需使用 `listMessages()` 方法，但这次要指定我们需要正文。更准确地说，由于正文可能包含多个部分，我们实际上请求的是一个数组。请注意，这里我们在调用中指定了一个特定的消息 ID，为此我们必须传递第四个参数 `{ byUid : true }`，以告知该方法我们正在基于特定 ID 列出消息。与 `listMessages()` 中我们根据消息的序号处理一个范围不同，这里是一个特定消息的唯一 ID；因此，这个选项是必需的。

一旦我们获取了消息，就可以将其传递给 `simpleParser()` 构造函数，该函数将消息解析成一个 `ParsedMail` 对象。关闭连接后，我们只需返回该对象的 `text` 属性，即纯文本正文内容，所有必要的多部分正文拼接都已为我们处理完毕。请注意，客户端已经拥有此消息所需的任何元数据；因此，我们在这里只关心正文内容。

## deleteMessage()

最后，我们来到这个 `Worker` 类必须提供的最后一个方法，即删除消息的方法：

```typescript
public async deleteMessage(inCallOptions: ICallOptions): Promise<void> {
    const client: any = await this.connectToServer();
    await client.deleteMessages(
        inCallOptions.mailbox, inCallOptions.id, { byUid : true }
    );
    await client.close();
}
```

这个方法在调用客户端方面与 `getMessageBody()` 类似；这次调用的是 `deleteMessages()` 方法。我们再次向其传递邮箱名称和要删除消息的唯一 ID，并且必须再次告知它我们传递的确实是一个唯一 ID。但是，与 `getMessageBody()` 不同，此时我们基本上已经完成了任务，当然，除了关闭连接之外。

# 联系人：contacts.ts

现在你已经了解了如何发送和接收邮件，让我们换个方向，看看 `contacts.ts` 文件中联系人功能的具体实现。这将带我们进入一些附带话题，需要快速绕两个弯！

## 快速绕弯：NoSQL

对于这个应用，我们需要存储数据，即我们的联系人。当然，有很多方法可以做到这一点。你可以将它们写入纯文本文件。你可以将它们存储在浏览器的 cookie 中，或者浏览器的 LocalStorage 机制中。你也可以将它们存储在服务器上一个老式的数据库中。事实上，我们打算采用最后一种方法：一个位于服务器上的数据库。这样，无论我们从何处访问 MailBag，我们的联系人都会在需要时出现。

当提到“数据库”这个词时，大多数人会想到像 Oracle、SQL Server、MySQL 或 PostgreSQL 这样的关系型数据库管理系统（RDBMS）。在这样的数据库中，你有表，每个表包含数据记录的行，每个表具有数据属性的列。例如，如果你想获取一个表中的客户列表，结构化查询语言（SQL）的魔力让我们可以编写如下查询：

```sql
select * from test.customers
```

这将返回表中所有用户及其定义的每个数据属性的列表。
现在，这很直接且非常有用，我敢打赌，这对你来说并不新鲜。这是数据库的核心功能。
至少在某些人看来，问题在于该表中的每一行都具有严格的结构。每一行在逻辑上代表一个客户，可能包含一个唯一 ID、名字、姓氏、信用卡号（别打歪主意；这些都是假的！）以及购买次数。仅此而已，你放入该表的每个客户都必须遵循该结构。如果以后需要添加属性，比如中间名，你可以向表中添加一列，但除非你做一些额外工作，否则所有现有项目在该字段中都将为空或 null 值（假设你允许空值或 null 值）。如果使用此数据库的代码没有考虑到这一点，这可能会成为一个问题。虽然添加列通常是一个足够良性的更改，但有时需要的更改比这更复杂，并且你很容易破坏东西，尤其是在涉及行之间的关系时（记住，这是一个关系型数据库；毕竟，关系很重要！）。
SQL 及其所配合的 RDBMS 是非常强大的构造，适用于各种用例。
RDBMS 强大功能的基础是 ACID 概念，它是原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）和持久性（Durability）的缩写。ACID 描述了 RDBMS 确保数据在每个操作结束时始终处于一致状态的能力。这是通过你必须遵循的许多严格规则来实现的，这些规则导致不允许任何可能违反 ACID 的行为。
虽然 ACID 可能正是你在银行应用程序中想要的，例如，但在某些情况下，它并非最优选择。有时，你（很大程度上）不关心关系，你不想让数据具有严格的结构，甚至数据完整性可能也不是最重要的考虑因素。
这就是 NoSQL 概念发挥作用的地方。
与 ACID 相反，BASE 模型支撑着 NoSQL：基本可用性（Basic Availability）、软状态（Soft state）和最终一致性（Eventual consistency）。
这个术语引出了许多计算机科学理论，例如 CAP 定理以及水平扩展与垂直扩展，但对于开发人员来说，它归结为这样一个想法：持久化数据存储放宽了规则！
首先，你不再需要预先定义严格的数据库模式。根本不需要定义任何表，因此你无需通过为每个属性在表中创建列来指定客户具有哪些属性。这通常意味着开始使用 NoSQL 比使用 RDBMS 更快。
与表和行不同，你拥有文档的集合，每个文档由一个键值标识。这些文档中的内容几乎可以是任何东西，并且文档的结构不需要严格定义。事实上，你可以在一个集合中同时拥有结构非常不同的文档。
你可以将图像（例如 GIF 文件）作为文档存储在集合中，甚至可以根据需要存储可执行文件。它只是映射到一个唯一键，并且该键以及其他机制可用于检索它。你还可以以常见格式（如 XML、JSON 或 CSV）存储文本数据块。
但底线是，无论你碰巧存储什么，它总是映射到一个唯一的键值。请允许我再次使用双关语，这就是关键思想！正因为如此，无需编写 SQL 查询。你可以通过特定的键值查找文档，或者遍历文档集合以查找符合你定义的某些条件的文档。

起初，可能看起来无法查询 NoSQL 数据库，但事实并非如此。实际上，如果你存储的内容以某种方式结构化，仍然可以查询 NoSQL 数据库。例如，如果你正在存储 JSON 文档，你可能会有如下所示的客户文档：

```json
{
    "FirstName": "Jack",
    "LastName": "Miller",
    "CreditCardNumber": 123456789,
    "NumberOfPurchases": 6
}
```

某个键值将标识该文档，但也可以在不知道任何键的情况下，仅查找 `LastName` 为 `Miller` 的文档。使用 NoSQL 并不会放弃这些能力；只是你不再需要编写 SQL 查询。现在，根据你使用的 NoSQL 实现，你可能会编写更多像这样的代码来查找 `FirstName` 为“Jack”的客户：

```javascript
var c = Customers.find({ FirstName : "Jack" });
```

不深入代码的具体细节（因为对于本次讨论来说这并不重要），`Customers` 是一个文档集合，`find()` 会查找任何具有匹配指定条件的属性的文档。在这种情况下，你将返回一个 JavaScript 对象数组。
目前，JSON 显然是使用 NoSQL 时最常用的数据存储格式，并且有充分的理由：NoSQL 与 JavaScript 配合得很好，因此 JSON 是自然的选择。JSON 正是我们将为 MailBag 存储的内容。
现在你已经了解了 NoSQL 的基本概念，让我们看看允许我们在 MailBag 中实现它的库：NeDB。

## 另一个快速绕道：NeDB

由 Louis Chatriot 开发的 NeDB（[`https://github.com/louischatriot/nedb`](https://github.com/louischatriot/nedb)）是一个 Node 库，它为我们的代码提供了一个简单的 NoSQL 数据库 API。有适用于它的 TypeScript 绑定，因此我们也可以使用我们想要的任何 TypeScript 优势。
你无疑听说过流行的 NoSQL 数据库 MongoDB。它几乎肯定是最著名的 NoSQL 数据库。我曾考虑过在这个项目中使用它，但我决定不这样做，因为 MongoDB 是一个独立的服务器，你需要运行它并从代码中调用它。我选择了 NeDB，因为它只是一个库，完全嵌入在 MailBag 的服务器端，无需设置和连接额外的服务器。
但好消息是：NeDB 旨在模仿 MongoDB API 的一个有用子集，这意味着如果你将来想要或需要使用 MongoDB，你即将学到的大部分内容都可以轻松迁移过去。
在底层，NeDB 将其数据存储在纯文本文件中，如果需要，你可以在文本编辑器中打开这些文件，这在需要恢复任何内容时会很有帮助。它拥有 MongoDB 的大部分关键特性，当然包括你所需的一切：创建文档、更新文档、查找文档和删除文档，并允许你在不同的文档集合中执行这些操作。

为了让你快速了解使用 NeDB 的感觉，这里有一个简单的示例：

```javascript
const db = new nedb({
    filename : "people.db", autoload : true
});
db.insert({ firstName : "Billy", lastName : "Joel" },
    function (inError, inDocument) {
        if (inError) {
            console.log(`Error: ${inError}`);
        } else {
            db.findOne({ firstName : "Billy" },
                function (inError, inDocument) {
                    if (inError) {
                        console.log(`Error: ${inError}`);
                    } else {
                        console.log(inDocument);
                    }
                }
            );
        }
    }
);
```

# 使用 NeDB 和 Node.js 构建 RESTful API

您通过向 NeDB 提供数据库的`文件名`并指示其自动加载（或者如果您愿意，也可以稍后手动打开）来创建数据库实例。然后，您可以调用`insert()`方法，向其传递一个要插入的对象和一个回调函数。回调函数可以执行任何有意义的操作。在此示例中，我只是使用查询检索刚刚插入的文档并将其记录到控制台（NeDB 会向该对象添加一个`_id`属性，因此如果需要，我也可以使用`db.findOne({ _id : inDocument._id})`通过其唯一键来检索它）。请记住，NeDB 几乎总是异步的，因此您需要处理回调（或者如果您愿意，可以围绕它构建一个基于 Promise 的包装器）。`findOne()`方法正是执行此操作：根据某个查询（此处基于`firstName`属性）查找特定的单个文档。当然，如果可能存在多个`firstName`为`Billy`的文档，那么您可能希望改用`find()`方法，该方法会返回一个匹配文档的数组。

对于此服务器，您对 NeDB 的需求不会比这多太多，但要知道它提供了非常丰富的 API，因此如果您需要一个没有外部依赖（即无需运行额外服务器）的简单数据库模块，并且希望使用 NoSQL 方法，那么在我看来，NeDB 是 Node 开发领域中可用的最佳选择之一。

回到代码！

好的，让我们像往常一样，从一些导入开始：

```
import * as path from "path";
const Datastore = require("nedb");
```

没多少代码，对吧？我们自然需要 NeDB，并且如上一节所述，我们需要`path`来获取数据文件的路径。

## 定义接口

现在，让我们定义一个接口来描述联系人：

```
export interface IContact {
_id?: number, name: string, email: string
}
```

我们将在所有用例中使用此接口，即在添加或删除联系人以及列出联系人时。在添加联系人的情况下，`_id`字段最初不会被填充，这意味着客户端不会提供它。相反，NeDB 会为我们填充它，因此我们必须在此将其标记为可选；否则，由于没有`_id`字段，我们的添加操作将不符合接口的约定。

## Worker 类

准备好之后，我们就可以开始定义`Worker`类：

```
export class Worker {
private db: Nedb;
constructor() {
this.db = new Datastore({
filename : path.join(__dirname, "contacts.db"),
autoload : true
});
}
```

在构造时，会创建一个 NeDB `Datastore`对象，并指定`contacts.db`文件的路径。我们告诉 NeDB 自动加载它，如果该文件尚不存在，NeDB 会为我们创建它。这就是为此类必须提供的其余方法做准备所需的全部工作。

### Worker.listContacts( )

首先是提供联系人列表，这正是名称恰当的`listContacts()`方法所做的：

```
public listContacts(): Promise {
return new Promise((inResolve, inReject) => {
this.db.find({ },
(inError: Error, inDocs: IContact[]) => {
if (inError) {
inReject(inError);
} else {
inResolve(inDocs);
}
}
);
});
}
```

与 nodemailer 一样，NeDB 不提供基于 async/await 的 API，因此我们必须采用与 nodemailer 相同的技巧，将其包装在 Promise 中，以便能够使用 async/await 编写代码。在 Promise 内部，只需调用`this.db`引用的`DataStore`上的`find()`方法，并且不传递任何搜索条件作为第一个参数（严格来说，是传递一个*空*的搜索条件对象）。这将返回`contacts.db`文件中的所有记录，用 NoSQL 的说法，这就是我们的联系人集合。由于我们知道返回的对象将匹配`IContact`接口的结构，因此我们可以将`inDocs`参数类型化为该类型，尽管从技术上讲 NeDB 并不知道我们的类型。不过，它也不需要知道：这完全是 TypeScript 的领域。然后，就像 nodemailer 一样，我们要么拒绝 Promise，将错误传递给调用者，要么返回文档数组，即我们的联系人对象。请注意返回类型中泛型的使用：这里，我们承诺解析为一个`IContact`对象数组，TypeScript 对此非常满意！
仅此而已！

### Worker.addContact( )

接下来是`addContact()`，用于向集合中添加新联系人：

```
public addContact(inContact: IContact): Promise {
return new Promise((inResolve, inReject) => {
this.db.insert(inContact,
(inError: Error | null, inNewDoc: IContact) => {
if (inError) {
inReject(inError);
} else {
inResolve(inNewDoc);
}
}
);
});
}
```

它甚至比`listMessages()`更简单，但遵循相同的基本结构。这次我们需要的是`insert()`方法，将要添加的联系人作为第一个参数传递。此方法将添加的对象（现在将包含`_id`字段）传递给回调，因此我们将该对象返回给调用者，并最终返回给客户端，以便客户端可以将其适当地添加到屏幕上（您将在下一章中看到所有这些）。

### Worker.deleteContact( )

最后，我们需要实现一个`deleteContact()`方法来删除联系人：

```
public deleteContact(inID: string): Promise {
return new Promise((inResolve, inReject) => {
this.db.remove({ _id : inID }, { },
(inError: Error | null, inNumRemoved: number) => {
if (inError) {
inReject(inError);
} else {
inResolve("");
}
}
);
});
}
```

这里使用了`remove()`方法，并且我们第一次需要提供一个查询。此方法仅接收要删除的联系人的 ID，我们需要匹配`_id`字段，因此出现了此处看到的查询对象。此方法接受第二个参数，一个选项参数，它提供了一些额外的灵活性（在撰写本文时，唯一的选项是当多个文档匹配选择条件时是否删除多个文档——不过，当使用`_id`字段时，这种情况永远不会发生，因此此处一个空选项对象就足够了）。在这种情况下，回调会传递被删除的文档数量。鉴于代码的结构以及客户端的编写方式，实际上不会出现传递除 1 以外的任何值的情况，因此我认为在解析 Promise 时返回任何内容都没有实际意义。只要它没有被拒绝，我们就将其视为成功删除。
至此，通过这最后一个方法，我们已经探索了 MailBag 服务器的所有代码！

## 全面测试

我们来聊聊测试。我们已经构建了 MailBag 的服务端，但如何进行测试呢？显然，你可以编写一些代码（比如在 main.ts 中）来调用各个 Worker 方法，以验证一切是否正常，但这并不能测试整个系统：我们如何知道面向客户端的 API 是否正常工作呢？

在尚未编写客户端的情况下进行这种整体性测试是个好主意，因为这样我们就能确认服务端运行正确，而编写客户端时遇到的任何问题很可能都是客户端特有的。

也许进行此类测试最简单的方法就是使用著名的命令行程序 curl（[`https://curl.haxx.se/`](https://curl.haxx.se/)）。如果你使用的是 ∗nix 系统，很可能已经安装了它。如果你像我一样使用 Windows，则需要单独下载。幸运的是，无需安装：只需解压压缩包，即可使用 curl。

作为第一个示例，我们如何用 curl 测试获取邮箱的功能？这非常简单：

```
curl localhost/mailboxes
```

当然，这假设服务端运行在同一台机器上，但在开发阶段这是合理的预期。默认情况下，curl 会对你指定的 URL 发起 GET 请求。假设服务端正在运行，你应该会看到响应直接显示在控制台中，类似于图 8-4 所示（显然，实际看到的内容取决于你连接的服务端以及账户拥有的邮箱）。

![](img/491030_2_En_8_Fig4_HTML.png)

图 8-4
使用 curl 进行简单的 API 测试

类似地，我们可以通过以下命令获取某个邮箱中的消息列表：

```
curl localhost/mailboxes/INBOX
```

图 8-5 是你可能看到的响应类型。

![](img/491030_2_En_8_Fig5_HTML.png)

图 8-5
我的收件箱中的消息列表

然后，我们可以轻松获取消息正文：

```
curl localhost/messages/INBOX/103319
```

如果你的服务端和收件箱中有这条消息，图 8-6 就是你可能看到的样子。

![](img/491030_2_En_8_Fig6_HTML.png)

图 8-6
一封无聊邮件的无聊内容！

要删除那条消息，我们当然必须使用 DELETE 方法，curl 也支持这一点：

```
curl -X DELETE localhost/messages/INBOX/103319
```

图 8-7 显示了结果，随后再次列出收件箱消息，以证明该消息已被清空。

![](img/491030_2_En_8_Fig7_HTML.png)

图 8-7
消息已删除，收件箱为空！

你可能会问，发送消息呢？这也很简单，但需要多使用一点 curl 的功能：

```
curl -d '{ "to" : "fzammetti@gmail.com", "from" : "fzammetti@etherient.com", "subject" : "This is a test", "message" : "If you see this then it worked!" }' -H "Content-Type:application/json" -X POST localhost/messages
```

由于发送消息需要在请求体中发送数据，我们必须定义这些数据，这就是`-d`（代表“数据”）参数发挥作用的地方。我们可以直接在它后面提供 JSON。或者，你也可以将 JSON 存储在文件中，并指定`-d <json_filename>`。我们还必须告诉 curl 让服务端知道我们正在发送 JSON，这就是`-H`的作用。它允许我们设置任意的请求头，本例中为`Content-Type:application/json`。

注意

在 Windows 系统上，你需要将包裹 JSON 的单引号替换为双引号，然后对内部的每个引号进行转义。否则，这将无法正常工作。

此处我将跳过联系人相关的函数，因为内容大同小异，而且我相信你到这一步已经理解了思路。

## 建议练习

我认为，对现有代码进行扩展和修改总是有益的。这是一种无需自己从头思考所有细节就能获得实践的好方法。基于此，这里提供一些你可以尝试独立完成以提升技能的想法：

*   使用 PUT 方法添加一个`updateContact()`函数，以便能够修改现有联系人。你需要接收可能的新姓名和电子邮件地址，以及现有的`_id`，然后编写 NeDB 代码来更新它。

*   根据 REST 章节的讨论设置 HTTP 响应码，而不是对所有情况都使用 200。这将让你获得使用 Express 的经验，并练习使用 Postman、Insomnia 或 curl 来测试你的修改。

*   编写一些 curl 命令来测试联系人功能。然后，使用 Postman 执行相同操作，以确保你掌握了这些概念。

## 总结

在本章中，你学到了很多！你学习了如何使用 Node 和 Express 编写 RESTful API。你学习了如何为你可能想使用的 Node 模块查找 TypeScript 绑定，并且了解了一些模块，包括`emailjs-imap-client`和`nodemail`。你还了解了 NoSQL 概念以及用于存储数据的 NeDB 模块。在此过程中，你接触了 TypeScript 泛型的一些新特性，并总体上看到了大量 TypeScript 的实际应用。

既然我们已经构建了服务器并准备好了 API，我们就可以开始使用 React 构建客户端部分了，这正是下一章的内容！