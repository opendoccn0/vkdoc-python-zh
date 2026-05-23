# 9. 交付成果：MailBag，客户端

MailBag 的服务器端已经准备就绪，现在该转向客户端部分了！在这里，我们将重新与我们的好朋友 React 以及一些辅助库打交道，并将它们全部连接到上一章构建的服务器上。最终，我们将拥有一个功能完备的 Web 邮件应用程序，如果你愿意，甚至可以实际使用它！

## 我们要构建什么？

与 MailBag 的服务器部分不同，客户端部分我们可以轻松查看，因为它本质上是一个可视化的事物。这使得像我这样的作者很容易描述我们要构建的内容！那么，让我们从图 9-1 开始，它展示了 MailBag 在初始启动后的外观（嗯，从一般意义上讲，你实际看到的内容取决于你连接到的邮件账户，但这里连接的是我的账户，所以至少能让你有个大致概念）。

![](img/491030_2_En_9_Fig1_HTML.png)

图 9-1 MailBag 客户端的首次亮相

我并非声称这个应用能与 Gmail 或 Outlook 相媲美，但它完成了 Web 邮件应用的主要工作。在顶部，你可以看到可以创建新邮件，也可以创建新联系人。现有联系人列表在右侧，左侧是 IMAP 服务器返回的邮箱列表。中央顶部是当前选中邮箱中的邮件列表。例如，如果我点击左侧的“收件箱”按钮，我会在图 9-2 中看到一些邮件。

![](img/491030_2_En_9_Fig2_HTML.png)

图 9-2 我收件箱中的几封邮件（我收到了大量垃圾邮件——这是情况比较好的一天！）

在这张截图中，我还点击了一封邮件，其详情显示在底部。如你所见，我可以回复该邮件，也可以删除它（并且按钮上方的所有字段都不可编辑）。当你点击工具栏中的“新邮件”按钮时，你会看到基本相同界面，只是 ID 和日期被隐藏，“发件人”字段变成了“收件人”字段，并且只有一个“发送”按钮（当然，所有内容都是可编辑的）。

当你点击右侧的联系人或点击“新建联系人”按钮时，你最终会到达基本相同的位置，如图 9-3 所示。

![](img/491030_2_En_9_Fig3_HTML.png)

图 9-3 添加联系人

与查看邮件的视图类似，点击现有联系人会显示一个基本相同的界面，只是在这种情况下，“保存”按钮变成了“删除”按钮（并且字段是只读的）。

> 注意
> 虽然本节仅作为引导，但你当然可以（甚至应该）现在启动 MailBag 并查看其实际运行情况。假设你已经完成了第 [8](http://dx.doi.org/10.1007/978-1-4842-5738-8_8) 章，下载了源代码包并安装了依赖项，那么你可以启动 MailBag 服务器，客户端随后会自动在 `http://localhost` 上可用。

## 基本需求

既然你已经了解了应用的外观，让我们来列举它必须提供的基本功能。正如我所说，我们并非要挑战 Google 在 Web 邮件领域的霸主地位，所以列表并不长（而且，鉴于你在上一章看到的内容，你实际上已经知道列表必须包含什么）：

*   启动时，必须向服务器查询一次已配置的单个 IMAP 账户下的邮箱列表。
*   用户可以从列表中选择一个邮箱，该操作同时也会作为刷新动作。邮件将以表格形式显示，并显示接收日期、主题和发件人。
*   点击一封邮件会在列表下方显示其详情，包括主题、发件人、服务器上的 ID、接收日期，当然还有邮件本身的纯文本内容。
*   用户必须能够删除正在查看的邮件。
*   用户可以开始撰写一封新邮件来回复正在查看的邮件。主题会自动添加“Re:”前缀，原始邮件将显示在标记文本下方。
*   联系人列表将存储在服务器上。用户可以从列表中选择一个联系人，可以删除该联系人，或开始向他们发送邮件。当然，他们也可以添加新联系人。
*   与邮箱类似，启动时会向服务器查询一次联系人列表。

除了需求之外，由于这是一个界面，我们需要讨论它的整体结构，哪怕只是为了提供一个后续使用的通用词汇。截图已经相当清晰，但界面的整体结构（或布局）在图 9-4 中进行了描述。

![](img/491030_2_En_9_Fig4_HTML.jpg)

图 9-4 客户端整体布局的块状示意图

如你所见，块状形式模仿了截图中显示的布局。然而，如何实现这种布局是问题的关键部分，我们将在必要的绕道之后稍后讨论。但在此之前，我们必须先设置项目，那么现在就开始吧！

## 项目设置

设置客户端项目与设置服务器端项目非常相似。在项目根目录下，与 `server` 目录并列创建一个 `client` 目录。然后，在其中创建一个 `src` 目录。

通常，我会在此处详细说明初始化步骤，但考虑到你在服务器代码和之前的示例中已经看过足够多的这些步骤，为了节省时间，我直接展示执行基本的 `npm init` 并安装所有必要依赖后，`package.json` 文件应有的内容：

```json
{
  "name": "mailbag",
  "version": "1.1.0",
  "description": "MailBag",
  "main": "main.tsx",
  "scripts": {
    "build": "webpack --mode production"
  },
  "author": "Frank W. Zammetti",
  "license": "ISC",
  "devDependencies": {
    "@babel/plugin-syntax-dynamic-import": "7.8.3",
    "@mui/types": "7.1.4",
    "@types/react": "18.0.15",
    "@types/react-dom": "18.0.6",
    "css-loader": "6.7.1",
    "html-loader": "4.1.0",
    "html-webpack-plugin": "5.5.0",
    "style-loader": "3.3.1",
    "ts-loader": "9.3.1",
    "typescript": "4.7.4",
    "webpack": "5.73.0",
    "webpack-cli": "4.10.0",
    "webpack-dev-server": "4.9.3"
  },
  "dependencies": {
    "@emotion/react": "11.9.3",
    "@emotion/styled": "11.9.3",
    "@mui/icons-material": "5.8.4",
    "@mui/material": "5.9.1",
    "axios": "0.27.2",
    "normalize.css": "8.0.1",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  }
}
```

如果你下载了本书的源码压缩包，就会看到这个文件，此时只需执行 `npm install` 即可安装所有内容。否则，直接用此内容覆盖该文件（对于接下来要讨论的其他配置文件也是如此）。

如你所见，TypeScript 和 Webpack 都已安装。此外，还安装了几个 Webpack 加载器和插件（其中一些会导致 NPM 自动添加额外的依赖项）。

> 注意
> 我还添加了一个用于执行构建的脚本，现在只需运行 `npm run build` 即可启动构建。另外**请注意**，在撰写本文时，Axios 还没有类型绑定，而 normalize.css 不是一个代码库，而是一个样式表，因此类型定义不涉及其中。

我们稍后会回到 Webpack 的话题，但这实际上已经处理了开发依赖项。那么运行时依赖项呢？我也已经安装了它们，具体如下：

*   **React** – 当然！
*   **normalize.css** – 一个 CSS 重置工具，确保我们在不同浏览器中拥有一致的客户端样式环境。
*   **Axios** – 一个用于服务器通信的库（稍后会详细介绍）。
*   **MUI** – 一个提供 UI 小部件的库，用于基于 Google Material 设计规范构建用户界面（稍后也会详细介绍）。

现在，安装 TypeScript 后，我们会得到一个默认的 `tsconfig.json` 文件，该文件也需要稍作修改。同样，我直接展示最终文件应有的样子（请记住，由于 `tsc -init` 会生成其他注释掉的内容，但以下内容应使用适当的值启用）：

```json
{
  "compilerOptions" : {
    "esModuleInterop" : true,
    "sourceMap" : true,
    "noImplicitAny" : false,
    "module" : "commonjs",
    "target" : "es6",
    "lib" : [ "es2015", "es2017", "dom" ],
    "removeComments" : true,
    "jsx" : "react",
    "allowJs" : true,
    "baseUrl" : "./",
    "paths" : { "components/*" : [ "src/components/*" ] }
  }
}
```

到目前为止，这些步骤与构建服务器时执行的基本步骤相同。但与服务器不同的是，由于客户端将使用 Webpack，我们必须执行一些额外的安装和配置步骤。此时 Webpack 应该已经安装，但我们还需要用 Webpack 初始化这个项目：

```
npx webpack init
```

这会创建一个默认的 `webpack.config.js` 文件。顺便提一下，你应该继续删除生成的 `.yo-rc.json` 文件，因为它不会被用到（不过如果你想保留 `README.md` 文件也可以）。就我们的目的而言，在此步骤中你给出的答案并不重要，因为我们只需用以下内容覆盖该文件：

```
const HtmlWebPackPlugin = require("html-webpack-plugin");
module.exports = {
entry : "./src/code/main.tsx",
resolve : { extensions : [ ".ts", ".tsx", ".js" ] },
module : {
rules : [
{ test : /\.xhtml$/, use : { loader : "html-loader" } },
{ test : /\.css$/,
use : [ "style-loader", "css-loader"] },
{ test : /\.tsx?$/, use: 'ts-loader', exclude : /node_modules/ }
]
},
plugins : [
new HtmlWebPackPlugin({ template : "./src/index.xhtml",
filename : "./index.xhtml" })
],
performance : { hints : false },
watch : true, devtool : "source-map"
};
```

你可以看到为处理 HTML、CSS 和 TSX 文件定义的规则，这些规则使用了之前安装的加载器。
`HtmlWebPackPlugin` 有一个特定的用途。我们通过 `entry` 属性告诉 Webpack 源代码中要使用的 HTML 文件，然后它会根据需要修改该文件（包括添加适当的模块加载器），以便我们的应用在 Webpack 转换后能够启动。这个插件负责完成这项工作。
`performance` 属性是必需的，因为默认情况下，如果最终打包文件超过 250Kb，Webpack 会根据不同因素产生警告或错误。设置 `performance : { hints : false }` 可以禁用此行为。
设置 `watch:true` 的作用与服务器中的脚本条目类似：Webpack 会监视我们的源文件，并在文件发生更改时自动重新构建客户端。这为我们提供了在处理服务器代码时非常喜欢的快速更改周转，而通过添加这个属性，我们在 Webpack 中“免费”获得了这一功能！
最后，将 `devtool` 设置为 `"source-map"` 可确保为最终打包文件创建源映射，从而在必要时允许我们进行一些调试。

## 源文件概览

当然，你知道我们处理的是 `client` 目录中的文件，更准确地说，是 `src` 目录中的文件。与服务器代码一样，客户端代码的基本布局方式相同。关键的是，最终的“可执行”客户端代码会出现在 `dist` 目录中（该目录会在执行 Webpack 初始化步骤时创建，但如果你跳过了该步骤，也可以手动添加）。不过，我们来谈谈构成此应用的 `src` 目录（及其子目录）中的文件：

*   `src/index.xhtml` – 应用的主入口点。
*   `src/css/main.css` – 一个包含一些共享样式的普通 CSS 文件。
*   `src/code/main.ts` – 主要的*代码*入口点。这是 React 开始构建用户界面的地方。
*   `src/code/Contacts.ts` – 与服务器类似，这是一个包含用于处理联系人的 Worker 类的文件（这是与 MailBag 服务器端进行联系人通信的部分）。
*   `src/code/IMAP.ts` – 与 `Contacts.ts` 类似，包含一个用于与服务器协同执行所有 IMAP 功能的 Worker。
*   `src/code/SMTP.ts` – 与 `IMAP.ts` 类似，但用于 SMTP（发送）功能。
*   `src/code/config.ts` – 一个简单的配置文件，包含服务器组件和你的电子邮件地址的信息。
*   `src/code/state.ts` – 这是应用大部分实际操作发生的地方，但我们会在适当的时候讨论它！
*   `src/code/components/BaseLayout.tsx` – 一个包含所有其他组件的 React 组件。
*   `src/code/components/Toolbar.tsx` – 一个作为工具栏的 React 组件。
*   `src/code/components/MailboxList.tsx` – 一个显示左侧邮箱列表的 React 组件。
*   `src/code/components/ContactList.tsx` – 一个显示右侧联系人列表的 React 组件。
*   `src/code/components/MessageList.tsx` – 一个 React 组件，用于展示所选邮箱中的消息列表。
*   `src/code/components/WelcomeView.tsx` – 一个 React 组件，在应用启动或执行某些操作时充当简单的启动画面。
*   `src/code/components/ContactView.tsx` – 一个 React 组件，用于在选中某个联系人或创建新联系人时呈现联系人视图。
*   `src/code/components/MessageView.tsx` – 一个 React 组件，用于呈现某条消息或正在撰写消息时的视图。

和往常一样，我们将逐一审视这些组件，但我认为这已经让你对我们将要查看的代码有了一个清晰的概览。看起来文件很多，但实际上，它们大部分都非常小巧。

### 起点：index.xhtml

一切从这里开始——这是应用的入口点：

```
<html>
<head>
<title>MailBag</title>
</head>
<body style="margin:0px; padding:0px;">
<div id="mainContainer" style="width:100%; height:100%;"></div>
</body>
</html>
```

嗯，这有点虎头蛇尾，不是吗？还记得我之前说过 Webpack 会适当地转换这个文件以使应用正常工作吗？正因如此，我们在这里几乎无事可做，所以它只是一个简洁、简单的 HTML 文档，没有任何实际内容。有点奇怪的是，我们甚至没有导入任何 JavaScript，因为显然，这必须在某个时刻发生，否则 MailBag 就没什么用了！但这就是 Webpack 为我们处理的事情，所以我们甚至不必过多考虑*那个*。然而，我们确实需要提供一个地方让 React 渲染我们的内容，这就是你看到的那个 `div` 发挥作用的地方。样式只是确保这个 `div` 填满整个浏览器窗口，而这正是 React 后续执行其任务所需的全部。

### 起点，Redux 版：main.tsx

好了，现在是时候看一些真正的代码了！第一个要看的文件是 `main.tsx`，它是代码层面的主要入口点。React 将从此处开始执行我们的应用程序。根据 `.tsx` 扩展名，我们知道这是一个用 TypeScript 编写的 JSX 文件。它的开头非常简单：

> 注意
>
> 在本章的剩余部分，为了节省篇幅，我已删除了所有导入语句，除非是像这里这样独一无二的情况。

```
import "normalize.css";
import "../css/main.css";
```

看到 CSS 文件像这样被导入到一个代码文件中可能有点奇怪，但这没问题，因为 JSX 和 TypeScript 编译器（以及 Webpack）知道如何替我们处理这个问题。这也是为什么 `index.xhtml` 没有像通常那样导入它们的原因。现在，至于这些文件是什么，`normalize.css` 是一个 CSS 重置文件，意思是它会在不同浏览器之间标准化页面的初始样式条件。例如，它负责确保每个浏览器在给定的 HTML 元素周围都有相同的内边距，或者文档本身的边距在不同浏览器之间保持一致。所有这些都可能因浏览器而异，因此使用重置有助于确保我们应用使用的样式（位于 `main.css` 文件中）能够在一个稳定、一致的基础上应用。你不会直接使用 `normalize.css` 中的任何样式；它们严格来说是在你应用的样式之前自动应用的（顺便说一句，这就是为什么 `normalize.css` 必须首先被导入的原因）。

处理完导入语句后，接下来就是一些代码了：

```
const baseComponent: Root = createRoot(document.getElementById("mainContainer")!);
baseComponent.render(<BaseLayout />,);
```

这启动了 React 部分的流程，将 `BaseLayout` 组件渲染到文档中的 `mainContainer` div 中（即 `index.xhtml` 文件）。至此，屏幕上就有了一个应用！
不过，在到达那一步之前，这趟列车还有相当多的站点需要停靠，首先从应用状态开始。

### 快速绕道：显而易见的状态管理

每个 React 应用程序——好吧，至少是任何非平凡的应用程序——都需要某种状态，正如第 [3](http://dx.doi.org/10.1007/978-1-4842-5738-8_3) 章和第 [4](http://dx.doi.org/10.1007/978-1-4842-5738-8_4) 章所讨论的那样。究竟如何维护这种状态是 React 社区中一个备受争议的话题。我在第 [3](http://dx.doi.org/10.1007/978-1-4842-5738-8_3) 章中提到了 Redux。Redux 是一种拥有集中式状态对象的方式，应用程序中的所有组件都共享该对象。这是一种流行的方法，但只是众多方法之一。如果你不想，你甚至不需要在 React 之外寻找，因为 React 默认就提供了状态的概念，而我在 MailBag 中就是这么做的。不过，诀窍在于，要让组件共享该状态，你必须将其尽可能地向上推送到组件树中。换句话说，回想一下，React 总是构建一个组件树。任何树在顶部都有一个单一元素，其下是子元素，这些子元素又可以有子元素，依此类推。那么，将你的状态对象放在哪里就成了一个问题，而你需要通过确定树中哪些组件需要访问它来回答这个问题。你只需找到树中作为所有需要状态的组件的共同父级的最顶层组件，那就是放置状态的地方。
在 MailBag 中，你会发现我们有一个单一的组件 `BaseLayout`，它是所有其他组件的父级。那么，这自然就是放置状态最合理的地方。
然而，MailBag 中的*状态*到底是什么呢？嗯，React 中的状态不过是一个 JavaScript 对象。你可以直接在 `BaseLayout.tsx` 代码文件中定义它，但我希望将其分离出来，只是为了更清晰地组织代码。这就是 `state.ts` 文件的作用。它定义了一个 `BaseLayout` 将包含的对象，并且应用程序的所有状态以及修改状态所需的方法都将存放在这里。

但这并不*完全*像定义一个对象那么简单。我们必须耍一些花招才能使其工作，这就是为什么这个文件的代码开头方式可能与你预期的不同：

```
let stateSingleton: any = null;
export function createState(inParentComponent: React.Component): any {
```

我们并没有直接导出一个字面量对象，而是定义了一个函数。这个函数接收一个包含它的组件的引用，在我们的例子中是 `BaseLayout`，原因稍后会变得清晰。然后，这个函数简单地返回一个对象，即我们的状态对象：

```
if (stateSingleton === null) {
stateSingleton = {
pleaseWaitVisible : false,
```

这里的诀窍在于，我们需要确保我们的状态对象在系统中永远只有一个实例，而碰巧的是，当用户使用应用时，React 自身可能会在不同时间重新渲染基础组件，从而打破这个规则。为了避免这种情况，我们使用了著名的单例模式的一个变体，甚至将变量命名为 `stateSingleton`！它的工作方式很简单。当模块加载时——这只会发生一次，我们可以保证这一点——我们检查 `stateSingleton` 是否为 `null`。如果是，那么此时我们就定义状态对象。如果不是，正如你将在这段代码末尾看到的，该对象会被返回。通过这种方式，我们可以确保状态对象只被构建一次，这正是我们需要保证的。
我们的状态由对象中的一系列属性组成，从 `pleaseWaitVisible` 开始。这是一个标志，用于告诉我们的代码一个“请稍候”弹出窗口（我们每次调用服务器时都会显示）是否可见。稍后会详细介绍！

我们还需要维护用户创建的联系人列表，这就是 `contacts` 数组属性的作用：

```
contacts : [ ],
```

类似地，还需要一个邮箱列表：

```
mailboxes : [ ],
```

并且，假设已经选中了一个邮箱，我们需要其中的消息列表：

```
messages : [ ],
```

当用户点击邮箱、点击“新邮件”或“新联系人”按钮，或点击列表中的某个联系人时，屏幕中间显示的内容会发生变化。我们将其称为“视图”，并且 React 必须知道当前是哪个视图才能渲染出正确的内容：

```
currentView : "welcome",
```

它初始为 `"welcome"` 视图，然后会切换为 `"welcome"`、`"message"`（查看邮件时）、`"compose"`（创建邮件时）、`"contact"`（查看联系人时）和 `"contactAdd"`（添加联系人时）中的一种。视图如何切换，你将在后面看到。

之前，我提到了当前选中邮箱中的邮件数组，但我们如何知道当前是哪个邮箱呢？实际上，我们有一个属性来记录它：

```
currentMailbox : null,
```

然后，我们必须考虑在查看或创建邮件时需要哪些状态。为此，我们有一系列属性：

```
messageID : null,
messageDate : null,
messageFrom : null,
messageTo : null,
messageSubject : null,
messageBody : null,
```

我想这些属性的含义都很明显。请注意，`messageID` 只有在查看已有邮件时才会被赋值，它是该邮件在服务器上的 ID。

类似地，在查看或创建联系人时，我们也需要一些状态：

```
contactID : null,
contactName : null,
contactEmail : null,
```

状态对象还包含一组方法，应用程序的其余代码会调用这些方法来以各种方式改变状态。这些方法被称为“状态变更方法”，我将在它们首次出现时逐一介绍。
总而言之，最终会发生的是：`createState()` 函数会在 `BaseLayout` 内部的某个时刻被调用，并返回状态对象。该对象将成为 `BaseLayout` 的一个成员，然后我们就可以开始工作了。

不过还有一个问题：有些代码本身不是 React 组件，但也需要这个状态对象。你稍后会看到这一点，但这会带来一个问题，因为到目前为止，一切都基于在组件内部使用这个状态对象。为了解决这个问题，我们必须提供另一个函数：

```
export function getState(): any {
return stateSingleton;
} /* End getState(). */
```

现在，即使是不在 React 组件内部的代码，也有办法获取这个单例状态对象的引用。而且，由于代码的整体流程，这些代码不可能在调用 `createState()` 之前执行，所以这个函数只需返回它即可，无需检查是否为 `null`。

回到代码！

现在你已经了解了状态是如何运作的，我们可以回到 main.tsx 中的代码了（我的意思是，在 import 语句之后）：

```
const intervalFunction = function(): void {
if (getState() === null) {
setTimeout(intervalFunction, 100);
} else {
startupFunction();
}
}
intervalFunction();
```

我们立刻遇到了一个问题：应用需要做的第一件事是从服务器获取用户的邮箱列表。但是，要做到这一点，我们需要状态对象存在。这是个问题，因为该对象要等到 React 渲染 `BaseLayout` 组件时才会被创建。不幸的是，这是非确定性的，这意味着我们不能立即开始执行代码来调用服务器，因为 React 可能还没有及时完成它的工作。因此，我们采用这种超时等待的方式，直到获取到状态对象。一旦获取到，我们就知道状态对象存在了，可以安全地继续执行。而继续执行的内容就是 `startupFunction()` 函数：

# 客户端与服务器通信实现

UI 构建完成后，下一个必须完成的任务是调用服务器，获取该账户可用的邮箱列表以及用户已创建的联系人列表。每次调用服务器时，我们都会显示一个“请稍候”弹窗，让用户知道正在处理中。这也能暂时阻止 UI 交互，防止用户在服务器工作时进行可能导致问题的操作。状态对象中的 `showHidePleaseWait()` 方法，这是我们遇到的第一个状态变更方法，就为我们实现了这一点：

```javascript
showHidePleaseWait : function(inVisible: boolean): void {
    this.setState(() => ({ pleaseWaitVisible : inVisible }));
}.bind(inParentComponent)
```

你必须记住，在 React 中，你不能直接命令组件去做事。相反，你需要通过某种方式变更状态，使用持有状态的组件上的 `setState()` 方法，这会让 React 根据需要重新绘制 UI 的相关部分。在这种情况下，要显示“请稍候”弹窗，我们只需更新 `pleaseWaitVisible` 状态属性，将其设置为 `true`。然后 React 会重新绘制 UI，结果就是（你稍后会看到）弹窗元素将被设置为可见。当我们查看 `MainLayout.tsx` 文件时，这会变得清晰，但现在只需记住：当我们希望显示“请稍候”弹窗时，将 `pleaseWaitVisible` 设置为 `true`；希望隐藏时设置为 `false`。React 会检测到状态变化，并根据需要重新绘制屏幕。这是当前的关键点。

我之前提到的小问题是，由于我们只能调用包含状态对象的组件上的 `setState()` 方法，任何试图调用它的代码都必须在该组件的上下文中执行。当我们像之前那样为了将状态分离到单独的文件而定义一个独立的状态对象时，状态内部方法中的 `this` 引用将不是我们所需要的。换句话说，状态对象内部的任何方法都无法访问 `setState()`，因为它的执行上下文（至少在有些情况下）不会是 `BaseLayout` 组件。

这就是 `bind()` 语句发挥作用的地方，你会在状态对象的每个函数上看到它们。当通过调用 `createState()` 构建状态对象时，会传入一个对 `BaseLayout` 实例的引用。我们将所有变更方法都绑定到这个实例上。这样，它们就能始终按需访问 `setState()`。请注意，如果其中任何一个方法需要访问状态对象本身（显然至少在某些情况下需要），它们可以通过访问 `this.state` 来实现，因为组件总是通过该属性暴露其状态。

在显示“请稍候”弹窗后，我们现在可以调用服务器了：

```javascript
async function getMailboxes() {
    const imapWorker: IMAP.Worker = new IMAP.Worker();
    const mailboxes: IMAP.IMailbox[] = await imapWorker.listMailboxes();
    mailboxes.forEach((inMailbox) => {
        getState().addMailboxToList(inMailbox);
    });
}
```

从服务器代码中我们可以看出，获取邮箱列表是一项 IMAP 操作。由于客户端的 IMAP Worker 类试图模拟服务器向 IMAP Worker 类暴露的 API，因此在这里调用 `IMAP.Worker.listMailboxes()` 是合理的。结果，这段代码看起来与服务器上的端点处理函数代码几乎相同。我们稍后会查看客户端的 IMAP 关闭操作，但我认为你会发现它相当简单。不过，关键在于，我们得到了一个邮箱数组，然后遍历它们，并在状态对象上调用 `addMailboxToList()` 方法（我们之所以能这样做，是因为我们专门为这类不在 React 组件上下文中执行的代码创建了 `getState()` 函数）。这将更新状态中的邮箱数组，从而让 React 重新渲染屏幕，在左侧显示邮箱列表。

而 `addMailboxToList()` 方法是我们遇到的又一个状态变更器：

```javascript
addMailboxToList : function(inMailbox: IMAP.IMailbox): void {
    this.setState(prevState => ({ mailboxes : [ ...prevState.mailboxes, inMailbox ] }));
}.bind(inParentComponent)
```

首先，你必须始终记住，当你调用 `setState()` 时，永远不应该传递状态中对象的引用。这听起来可能有点奇怪，但在处理数组时很容易理解，就像我们这里的情况。你的第一反应可能是直接将 `inMailbox` 推入 `state.mailboxes`，然后尝试调用 `this.setState({this.state.mailboxes})`。每个人一开始都会尝试这样做，因为这看起来很合理！然而，这行不通，因为你传递给 `setState()` 的内容会替换当前状态中的内容，而试图用已经存在的内容去做这件事……这么说吧，React 不会太喜欢你！相反，我们使用展开运算符来有效地创建一个新对象，但这个对象基于状态中的旧值，该旧值作为 `prevState` 传递给传递给 `setState()` 的匿名函数。现在，一切都能按预期工作了。请注意，只有在处理对象和集合时才需要进行这种复制/更新/设置操作。

如果你一直留意，你会注意到我们实际上还没有调用服务器来获取邮箱列表，我们只是定义了一个函数来做这件事。这是因为调用 `imapWorker.listMailboxes()` 的函数必须标记为 `async`，因为我们正在 `await` 响应。`getMailboxes()` 被标记为 `async`，所以现在我们需要调用它：

```javascript
getMailboxes().then(function() {
    async function getContacts() {
        const contactsWorker: Contacts.Worker = new Contacts.Worker();
        const contacts: Contacts.IContact[] = await contactsWorker.listContacts();
        contacts.forEach((inContact) => {
            getState().addContactToList(inContact);
        });
    }
    getContacts().then(() =>
        getState().showHidePleaseWait(false));
});
```

我们希望等到邮箱列表获取完成后再获取联系人列表，这样就能确保在“请稍候”弹窗隐藏之前，所有服务器调用都已完成，因此我们使用 `then()` 语法来链式调用它们。在 `then()` 回调函数内部，又定义了一个函数，这次是 `getContacts()`，原因相同：使用了 `async`/`await`。定义完成后，我们可以调用 `getContacts()`，并再次使用 `then()` 语法，以便调用 `showHidePleaseWait()`，这次传入 `false`，让 React 隐藏“请稍候”弹窗。

其中使用了 `addContactToList()` 状态变更器方法，它几乎与 `addMailboxToList()` 完全相同：

```javascript
addContactToList : function(inContact: Contacts.IContact): void {
    this.setState(prevState => ({ contacts : [ ...prevState.contacts, inContact ] }));
}.bind(inParentComponent)
```

它的工作方式与 `addMailboxToList()` 基本相同，所以这里没什么令人意外的。

## 一点配置：config.ts

为了让客户端应用与服务器通信，它当然需要知道服务器的地址。`config.ts` 文件满足了这一需求：

```typescript
export const config: {
    serverAddress: string, userEmail: string } =
    { serverAddress : "http://localhost", userEmail : name@domain.com };
```

这非常简单：它只是一个字面量对象，包含一个 `serverAddress` 属性，用于提供 MailBag 服务器的地址。在开发过程中，这很可能是 localhost。另外，请注意它必须包含协议前缀。这个对象还包含提供你电子邮件地址的 `userEmail`。我猜那不是你的电子邮件地址，所以请根据实际情况进行更新！这个文件会根据需要被导入到 Worker 类中。

嘿，说到 Worker 类，接下来要讲的就是它们了！

## 全能 Worker

就像 MailBag 的服务器端一样，我们在客户端也有三个“Worker”类：`Contacts.ts`、`IMAP.ts` 和 `SMTP.ts`。它们是客户端应用本身与 MailBag 服务器之间的接口，并且在功能上与其服务器端的对应类相同。在我们查看定义 UI 并使其功能化的 React 代码之前，让我们先看看这些 Worker 类，这样当你看到它们被使用时，就会知道它们在做什么。

但是，这些 Worker 中的代码究竟是如何与服务器通信的呢？为此，我们需要快速绕道而行！

## 快速绕道：AJAX

AJAX 是一种技术，可以说，它是由 Jesse James Garrett 在 2005 年 2 月写的一篇文章中提出的。在那篇文章中，他创造了 AJAX 这个术语，它代表异步 JavaScript 和 XML（Asynchronous JavaScript and XML）。然而，AJAX 的有趣之处在于，它不必是异步的（但实际上几乎总是如此），不必涉及 JavaScript（但实际上几乎总是如此），也根本不需要使用 XML（但 99% 以上的情况可能都不使用）。

AJAX 的核心是一个极其简单，并且绝非原创的概念：对于每次用户交互，或者如果你愿意，每次“事件”，都不必刷新整个网页的内容。当用户点击按钮时，不再需要像“经典”Web 那样要求服务器渲染一个全新的页面。相反，你可以定义页面上要更新的区域，从而对用户事件处理进行更精细的控制。你不再局限于简单地向服务器提交表单进行处理，或者在点击链接时导航到一个全新的页面。

AJAX 的有趣之处在于，它无论如何都不是新的，实际上，即使在 Garrett 先生创造这个术语的时候，它也不是新的。十年前，当 AJAX 还比较新的时候，我喜欢说，你总能分辨出谁以前做过 AJAX，谁没做过，因为做过的人会生气，觉得这没什么大不了的，而他们自己却没有因为“发明”它而得到认可！

如今，AJAX 这个术语不像以前那么常用了。人们倾向于谈论“带外请求”或简单的“异步请求”，或者干脆就是“服务器请求”，因为当你没有刷新整个页面时，这基本上是在 Web 上与服务器通信的事实标准方式。

### XMLHttpRequest

AJAX 之所以能工作，核心在于微软最初发明的东西：`XMLHttpRequest` 对象。这是一个 JavaScript 对象，允许你编写如下代码：

```javascript
let req;
let which;
function retrieveURL(url) {
    if (window.XMLHttpRequest) {
        req = new XMLHttpRequest();
        req.onreadystatechange = processStateChange;
        try {
            req.open("GET", url, true);
        } catch (e) {
            alert(e);
        }
        req.send(null);
    } else if (window.ActiveXObject) {
        req = new ActiveXObject("Microsoft.XMLHTTP");
        if (req) {
            req.onreadystatechange = processStateChange;
            req.open("GET", url, true);
            req.send();
        }
    }
}
function processStateChange() {
    if (req.readyState == 4) {
        if (req.status == 200) {
            document.getElementById("urlContent").innerHTML = req.responseText;
        } else {
            alert("Problem: " + req.statusText);
        }
    }
}
```

即使你是第一次看到这样的代码，我敢打赌你也能毫不费力地理解它。简而言之，你创建了一个 `XMLHttpRequest` 对象（根据该对象是否存在进行分支处理，因为曾有一段时间，并非所有浏览器都以相同方式暴露该对象）。然后，你为其挂载一个回调函数，每当对象状态发生变化时（例如，当它连接到服务器或收到响应时——该对象拥有一个完整的生命周期，你可以挂载到各个阶段），该函数就会被调用。你提供要连接的 URL，可选地告知它你正在发送的任何数据（在此例中，没有数据），最后，发送请求。实际上，根据提供的生命周期事件，该回调函数会被多次调用。我们只关心 `readyState 4`，即收到响应时发生的状态。然后，假设我们收到了 HTTP 200 状态码，我们就获取 `responseText`（即服务器发送的内容），并将其插入到一个 DOM 节点（通常是一个 `<div>`）中，或者用它做任何我们想做的事情。就是这样，全部内容就是这些。

### Fetch API

如今，你很可能甚至不会编写这样的代码，而是会使用更新的 Fetch API。尽管它并非在所有浏览器中都完全普及，但大多数浏览器已支持，因此你现在可以编写如下代码：

```javascript
const response = await fetch(url);
```

是的，这*好多了*，不是吗？

然而，除了浏览器需要支持此 API 之外，它还必须支持 async/await，正如你所见。如果你想覆盖尽可能广泛的用户群体，但又不想像前面那样编写所有 `XMLHttpRequest` 代码，你可能会想使用一个功能强大的库，它将所有这些细节抽象化（并且很可能还提供许多其他好处）。对于 MailBag，这正是我们要做的！

## 寻求帮助：Axios

我们将使用一个流行的库 Axios（[`https://github.com/axios/axios`](https://github.com/axios/axios)）来进行 AJAX 操作，而不是使用“裸”AJAX。简单来说，Axios 是一个基于 Promise 的 HTTP 客户端，在基于浏览器的代码和基于 Node 的代码中都能同样出色地工作。它在浏览器底层使用 XMLHttpRequest，在基于 Node 的应用中使用 Node http 库。基于 Promise 意味着你可以配合使用 async/await（或更“经典”的 Promise 方式），从而形成一个非常友好的 API。

Axios 提供了一些更高级的功能，包括能够挂载到请求和响应周期中以进行广泛的修改（可以将其视为面向切面编程（AOP）中的横切关注点，用于日志记录和安全性等方面）。或者，它提供了以各种方式自动转换请求和响应数据的能力，以及在必要时取消请求的能力。

使用 Axios 也意味着安全性，因为它包含针对客户端 XSRF（跨站请求伪造）的保护。这是一种恶意手段，可以冒充你（合法用户）向服务器发送请求。这显然是个坏消息，而 Axios 可以在你无需做任何特殊操作的情况下保护你的应用程序免受其害。

Axios 拥有广泛的浏览器支持，并且使用起来非常简单，例如：

```javascript
const response = await axios.get("your_server_url");
```

或者，如果你不想使用 async/await（你怎么回事？！）：

```javascript
axios.get("your_server_url").then(function(response) {
    // 对响应进行处理。
});
```

需要向服务器 POST 一些数据吗？没问题：

```javascript
axios.post("your_server_url",
    { firstName : "Burt", lastName : "Reynolds" }
);
```

# Axios 会自动将该对象序列化为 JSON 以传输到服务器（当然，你可以在那里传递一个对象引用，它不必像这样是一个对象字面量）。它还会自动反序列化 JSON 响应，以便你获得一个可以操作的漂亮 JavaScript 对象。

你也可以在那里使用任何其他 HTTP 方法：`DELETE`、`HEAD`、`OPTIONS`、`PUT`、`PATCH`，无论你需要什么，它都为你准备好了。

你可以选择在 URL 之后向任何请求方法传递一个配置对象（如果对象本身包含 URL，甚至可以代替 URL），这允许你以多种方式修改请求。可用的选项很多，因此我不会一一介绍，但以下几个特别值得关注：

*   `transformRequest` – 你在此处提供一个函数，它允许你在请求数据发送到服务器之前对其进行修改。你可以使用 `transformResponse` 配置对响应进行同样的操作，在响应传递给 `then`/`catch` 处理程序之前对其进行修改。
*   `params` – 你可以使用此选项提供要附加到 URL 的 URL 参数列表。
*   `timeout` – 默认情况下，Axios 会永远等待响应（好吧，至少直到浏览器本身超时）。使用此选项，你可以指定等待时间。
*   `proxy` – 你的网络是否需要通过代理？如果是，你可以使用此属性指定该信息。
*   `onDownloadProgress` – 这是一个在响应下载过程中定期调用的函数，允许你显示进度条、旋转图标或类似的 UI 元素（你也可以使用 `onUploadProgress` 在上传方向执行此操作）。

Axios 是一个非常强大但极其易于使用的库，对我来说，它是 MailBag 中服务器通信需求的明确选择。

# 镜像服务器 第 1 部分：Contacts.ts

我们要讨论的第一个 Worker 类位于 `Contacts.ts` 文件中，这当然意味着我们正在处理 Contacts Worker 类。但是，甚至在 Worker 类之前，我们发现存在一个接口：

```typescript
export interface IContact {
    _id?: number, name: string, email: string
}
```

如果你回头查看服务器端的 `Contacts.ts` 文件，你会发现相同的接口。这应该对你有意义：毕竟，我们来回传递的对象在通信双方需要具有相同的结构！

之后，Worker 类开始：

```typescript
export class Worker {
```

这里没什么特别的，并且再次与服务器相同。在 Worker 内部，我们找到一系列方法，从 `listContacts()` 开始。

## 列出联系人

当我们想要在屏幕上显示联系人列表时，我们需要向服务器请求。我们知道，通过基于 Express 的 RESTful 接口，我们最终需要执行服务器上 `Contacts.ts` 文件中的 `Worker.listContacts()` 方法，因此我们使用客户端 Worker 类中的 `listContacts()` 来模仿该接口设计：

```typescript
public async listContacts(): Promise {
    const response: AxiosResponse =
        await axios.get(`${config.serverAddress}/contacts`);
    return response.data;
}
```

在这里，你可以看到使用了 Axios，正如我们在上一节中讨论的那样。使用 `config` 对象中的 `serverAddress` 来构建适当的路径，这当然是一个 `get` 请求，因此执行的是 Axios 方法。然后，返回响应，我们就完成了。非常简单，对吧？但它在架构上起到了将 MailBag 客户端应用程序与服务器解耦的重要作用。可以这样理解：如果你想将服务器更改为使用基于 XML 的消息交换，并且不想使用 Axios，你只需要更改此类中的代码（以及服务器，显然），但 MailBag 客户端应用的其余部分将毫不知情。这是很好的架构灵活性。

> 注意
> 我将很快地介绍其余的方法，以及 IMAP 和 SMTP Worker 类中的方法，因为它们遵循相同的模式，即模仿服务器。我认为无需赘述！但是，你仍然应该花时间检查代码，并确保你确实理解每个方法所发生的情况，尽管通常来说它们很简单。

## 添加联系人

要添加联系人，会调用一个恰如其名的 `addContact()` 方法，该方法接受一个遵循 `IContact` 接口的对象：

```typescript
public async addContact(inContact: IContact):
    Promise {
    const response: AxiosResponse = await axios.post(
        `${config.serverAddress}/contacts`, inContact
    );
    return response.data;
}
```

同样，这是一个简单的 Axios 调用，这次是 `post()` 方法，将 `inContact` 作为第二个参数传入。Axios 会负责将其序列化为 JSON 并在请求体中发送。我们会收到同一个对象，但此时已添加了 `_id` 字段，因此将其返回，以便调用方可以将其添加到联系人列表中进行显示（我们稍后会详细讨论）。

## 删除联系人

删除联系人是此 Worker 必须提供的最后一项功能：

```typescript
public async deleteContact(inID): Promise {
    await axios.delete(
        `${config.serverAddress}/contacts/${inID}`);
}
```

嗯，这非常简单，不是吗？在这里，你可以看到联系人的 ID 被添加到了 URL 中，这符合我们的 REST 接口服务器设计。

# 镜像服务器 第二部分：IMAP.ts

要查看的第二个 Worker 位于 `IMAP.ts` 文件中。与联系人一样，我们从一个接口开始：

```typescript
export interface IMailbox { name: string, path: string }
```

并且，与联系人一样，这模仿了服务器版本 `IMAP.ts` 中同名接口的结构。类似地，我们也有与服务器端相同的 `IMessage` 接口：

```typescript
export interface IMessage {
    id: string, date: string, from: string,subject: string,
    body?: string
}
```

之后，Worker 类开始，我们有一些方法需要查看。

## 列出邮箱

就调用服务器而言，列出邮箱与列出联系人非常相似，我们为此找到了一个类似的 `listMailboxes()` 方法：

```typescript
public async listMailboxes(): Promise {
    const response: AxiosResponse =
        await axios.get(`${config.serverAddress}/mailboxes`);
    return response.data;
}
```

是的，只是调用的 URL 略有不同，接口也不同，但除此之外，与列出联系人相同。

## 列出消息

得益于 `listMessages()` 方法，列出邮箱中的消息非常简单：

```typescript
public async listMessages(inMailbox: string):
    Promise {
    const response: AxiosResponse = await axios.get(
        `${config.serverAddress}/mailboxes/${inMailbox}`
    );
    return response.data;
}
```

这里，我们只需要要获取消息的邮箱路径，该路径来自 `inMailbox` 参数。然后，这又是一个 Axios `get()` 调用。

## 获取消息正文

请记住，服务器在发送消息列表时，不会发送消息正文。我们只在需要时获取所选消息的正文，这就是 `getMessageBody()` 发挥作用的地方：

```typescript
public async getMessageBody(inID: string, inMailbox: String):
    Promise {
    const response: AxiosResponse = await axios.get(
        `${config.serverAddress}/messages/${inMailbox}/${inID}`
    );
    return response.data;
}
```

我们需要消息的 ID 以及它所在邮箱的路径，但除此之外，这与获取邮箱列表没有本质区别。

## 删除消息

此 Worker 中的最后一个方法是用于删除消息的 `deleteMessage()` 方法：

```typescript
public async deleteMessage(inID: string, inMailbox: String):
    Promise {
    await axios.delete(
        `${config.serverAddress}/messages/${inMailbox}/${inID}`
    );
}
```

至此，我敢打赌你已经对这些 Worker 方法以及它们如何与服务器交互感到相当熟悉了。我并没有规定必须在客户端模仿服务器代码的基本布局。我本可以对这些方法采用截然不同的结构。只要它们最终能按预期调用服务器，这才是最重要的。但希望你会同意，像这样镜像它们有助于在你的脑海中保持思路清晰。

# 镜像服务器 第三部分：SMTP.ts

最后一个 Worker，用于发送消息的 SMTP 操作，当然位于 `SMTP.ts` 文件中。在这个文件中，没有需要处理的接口，只有一个方法，因此整个文件内容如下：

```typescript
import axios from "axios";
import { config } from "./config";
export class Worker {
    public async sendMessage(
        inTo: string, inFrom: string, inSubject: string,
        inMessage: string
    ): Promise {
        await axios.post(`${config.serverAddress}/messages`, {
            to : inTo, from : inFrom, subject : inSubject,
            text : inMessage
        });
    }
}
```

我大胆猜测，此时你可能甚至不需要解释这段代码了！那么，基于这个假设，我们现在继续学习真正的 React 代码，这些代码将使用我们刚刚查看过的 Workers。

# 组件大观园

构建一个 Web 应用通常需要一个用户界面，而用户界面通常需要小部件或组件。有时，你使用 HTML 本身提供的基本组件就足够了。有时，你使用这些基本组件作为构建块来构建自己的组件。有时，你会找到一个满足需求的好用的库。
对于 MailBag，我们将采用后者，我最终选择的用于提供组件的库是 MUI。

## 快速插曲：MUI

大约在 2014 年，谷歌意识到大多数 Web 应用产品在外观、感觉和功能方面正朝着不同的方向发展。Android 在视觉上也是一个完全不同的“野兽”，事实上，最终的解决方案正是从 Android 开始的。他们认定这不是一个可持续的发展方向，需要提出一些东西来统一他们的产品。
因此，Material Design 语言诞生了（[`https://material.io`](https://material.io)）。
虽然这对我们这里的工作来说不是特别重要，但我认为对 Material Design 本身做一个非常简短的描述是合适的。
Material Design 是一套设计原则，其灵感来源于人们如何在物理世界中与真实物体互动。主要受印刷媒体的影响，Material Design 从纸张及其数字等价物等概念开始。当你阅读一本书时，你会翻页，这个动作被封装在 Material Design 中，就像纸张本身的底层图案一样。
例如，Material Design 关注内容层如何相互滑动，这些滑动、这些动画是关键元素。一切都旨在对触摸做出反应（请记住，这一切都始于 Android，至少在其初始实现中是这样，因此触摸自动成为 Material Design 的关键部分）。
正如我所说，了解这些并不会对我们这里的工作产生*巨大*影响，但了解一点背景知识总没有坏处！

现在，*真正*重要的是 MUI 库本身（[`https://mui.com`](https://mui.com)）。
简而言之，这是一个基于谷歌 Material Design 语言构建的 React 组件库。作为一个 React 库，这意味着你可以像其他库一样通过 NPM 将其添加到项目中，导入其相应的部分，然后在代码中使用它。例如，如果你想在屏幕上放置一个按钮：

```jsx
import React from "react";
import Button from "@mui/material/Button";
const App = () => (
    <Button>Hello World</Button>
);
```

现在，我在这里略过了一些重要内容，但我们很快就会讲到（在函数式组件部分），不过请先关注重点：`React` 是自然导入的，来自 MUI 的 `Button` 组件也是如此。然后，只需在代码中放入一个 `<Button>` 标签，我们就拥有了一个 MUI 按钮。
MUI 库提供了丰富的组件来构建用户界面。它包含了所有常见的组件，如按钮、复选框、单选按钮、下拉列表、网格、列表、进度条、警告对话框、菜单等等。前面提到的网站很好地展示了所有这些内容。你会看到一个组件列表，每个组件都附有大量简单示例，以及每个组件的 API 链接，其中详细介绍了可用的属性和选项。
这确实是一个易于使用的库，只需付出最少的努力，就能让你的应用看起来和运行起来都很棒。在 MailBag 中，你只会看到它提供功能的一小部分，所以我强烈建议你花些时间在 MUI 网站上探索它提供的所有功能。我相信你会对它印象深刻，而且我敢打赌，它会很快成为你最喜欢的、用于使用 React 构建 UI 的组件集合。

## 另一个快速绕道：CSS Grid

开发 Web 应用时，你必须回答的首要问题之一是如何布局你的组件。有很多方法，每种方法都有其优缺点。但是，考虑到我们在这本书中尝试使用相对现代的技术，我们将采用当下最流行的新秀：CSS Grid。
几乎任何网页布局都可以用网格来描述（事实上，我不确定有任何布局*不能*用网格描述）。归根结底，它只是列和行，无论是只有一列一行（即：只是一个内容块），还是嵌套网格中的嵌套网格。所有这些都是行和列。

让我们从一些简单的标记开始（清单 9-1）。

```html
<div class="container">
    <div>A</div>
    <div>B</div>
    <div>C</div>
    <div>D</div>
    <div>E</div>
    <div>F</div>
</div>
```

清单 9-1
CSS Grid 示例标记

在浏览器中加载时，你只会看到六行内容，一个接一个地堆叠在一起，如图 9-5 所示。

![](img/491030_2_En_9_Fig5_HTML.jpg)

一个网页布局的截图。页面有 6 个不同阴影的行，标记为 A 到 F。

图 9-5
你在印刷页上看不到颜色，但请相信我，它们就在那里！

为了引入 CSS Grid 以创建更有趣的布局，我们从一个容器元素开始，这里我们已经有了。然后，在这个元素上，你定义网格，即网格中包含的行和列。容器元素已经有一个 `class` 属性，所以我们只需要定义那个样式规则：

```css
.container {
    display : grid;
    grid-template-columns : 150px 50px 100px;
    grid-template-rows : 100px 100px;
}
```

现在，如果你重新加载页面，你会看到两行项目，每行有三列，如图 9-6 所示。六个 `<div>` 元素会被放入由行和列交叉定义的每个区域中。

![](img/491030_2_En_9_Fig6_HTML.jpg)

一个具有网格设计的网页截图。页面有 6 个不同阴影的部分，标记为 A 到 F，排列成 3 列 2 行。

图 9-6
我们美丽的网格！

更棒的是，当你开始为一个或多个 `<div>` 添加样式，告诉它们应该位于网格中的哪个位置时。例如，让我们为元素 E 添加一些样式：
`<div style="background-color:#ffff00;grid-column:1/4;grid-row:1/1;">E</div>`

现在，重新加载页面，你会发现第一个显示的 `<div>`，即 E，横跨整个网格，如图 9-7 所示。`grid-column` 和 `grid-row` 属性的含义是告诉网格该元素应该覆盖哪些列和行，但它是使用网格线来指定的，而不是构成网格的框。

![](img/491030_2_En_9_Fig7_HTML.jpg)

一个具有网格设计的网页截图。页面有 6 个不同阴影和大小的部分，标记为 A 到 F，随机排列。

图 9-7
一个更有趣的网格（好吧，至少我是这么认为的！）

换句话说，当你有三列时，你就有四条网格线：当然，三条列之间的两条线，以及第一列之前和最后一列之后的线。所以，这里我们说的是这个 `<div>` 应该从第一条网格线延伸到第四条，也就是最后一条，结果它覆盖了整行。图 9-8 应该能让这一切变得清晰。

![](img/491030_2_En_9_Fig8_HTML.jpg)

一个带有编号网格线的网页截图。页面有 6 个不同阴影的部分，3 列 2 行，分别有 4 条垂直网格线和 3 条水平网格线。

图 9-8
顶部的数字是列线；侧面的数字是行线

另外，因为 `<div>` E 现在占据了整个第一行，所以 `<div>` A、B 和 C 使用了第二行，这会将 D 和 F 向下推。有时，需要一些调整才能让网格完全按照你想要的方式工作，但当你做到时，你会发现使用 CSS Grid 布局页面是小菜一碟。
认识到你可以嵌套网格也很重要。假设我们想在 `<div>` B 内部有一些网格布局，我们完全可以做到，而且方法完全相同：在 `<div>` B 内部的容器 `<div>` 上应用 `display:grid` 样式（以及适当的 `grid-template-columns` 和 `grid-template-rows`），然后以完全相同的方式定义网格，但现在这个网格将被限制在 `<div>` B 内部。正是这种嵌套将使我们能够像之前展示的那样布局 MailBag UI，你很快就会看到实际效果。

# 又一个快速绕道：main.css

在这个应用的源代码中，你会在 `src/css` 目录下找到 `main.css` 文件。这是一个普通的 CSS 样式表，绝对没有什么特别之处。通常，我会在这里讲解它，但我认为，在我们浏览各个组件时，结合上下文查看其中包含的相对少量的 CSS 规则会更有意义。

所以，这正是我要做的！鉴于此，我们可以继续看 `BaseLayout.tsx` 的代码了。

## BaseLayout.tsx

之前，我提到过，一个单一的 React 组件将是所有其他组件的父组件，情况总是如此，现在是时候看看它了，即 `BaseLayout.tsx` 中的 `BaseLayout`：

```
class BaseLayout extends Component {
```

首先，我们创建一个继承自 React 的 `Component` 类的类。

接下来，我们必须按照前面讨论的那样，将状态引入组件：

`State: any = createState(this);`

希望你现在有一种“恍然大悟！”的感觉。这就是调用 `createState()` 的地方，并且传入了对 `BaseLayout` 实例本身的引用，以便所有状态修改方法都可以绑定到它。

之后，我们来到了一个必须存在的方法，`render()`：

```
render(): JSX.Element {
return (
```

记住，我们将通过 CSS Grid 进行 UI 布局，这意味着页面最顶层的元素必须是我们的容器元素，事实也确实如此：一个应用了 `appContainer` 类的 `<div>`。该类位于 `main.css` 中（所有类都在那里），内容如下：

```
.appContainer {
display : grid;
grid-template-columns : 150px 1fr 240px;
grid-template-rows : 50px 1fr;
width : 100vw;
height : 100vh;
}
```

这与之前定义网格的示例如出一辙，但现在你看到 `width` 和 `height` 分别使用了 `vw` 和 `vh` 单位。这些单位中的 `v` 代表视口（viewport）。因此，我们实际表达的意思是“让这个容器元素占据视口宽高的 100%”。换句话说，我们的网格填满了屏幕，这当然正是 MailBag 所需要的（与之前的 CSS Grid 示例不同，那些示例中网格仅占用样式定义中指定的空间）。

接下来，我们需要定义“请等待”弹窗，为此我们将使用 MUI 提供的 `Dialog` 组件：

```
<Dialog
open={this.state.pleaseWaitVisible}
disableEscapeKeyDown={true}
transitionDuration={0}
onClose={ (inReason) => {
if (inReason !== "backdropClick") {
this.state.showHidePleaseWait(false);
}
}}
>
<DialogTitle> Please Wait </DialogTitle>
<DialogContent>
<DialogContentText> ...Contacting server... </DialogContentText>
</DialogContent>
</Dialog>
```

像弹窗对话框这种临时性元素实际上始终存在，只是被隐藏和显示，这看起来可能有些奇怪，但在 React 中这是常见做法。在这里，`open` 属性从状态中的 `pleaseWaitVisible` 属性获取值，这个属性我之前提到过需要记住。当调用 `hideShowPleaseWait()` 状态修改方法时，该属性会发生变化，React 会检测到这一点。因此它会重新渲染页面，根据更改后的属性值来隐藏或显示此对话框。

`disableEscapeKeyDown` 属性被设置为 `true`，以防止用户按 ESC 键关闭它。我还将 `transitionDuration` 设置为 `0`，这样默认的动画就不会发生，因为在某些情况下，对服务器的调用可能比过渡动画本身还要快！确实，在大多数情况下，这个对话框会快速出现和消失，用户只会看到一闪而过。但在网络稍慢的时候，有这个对话框就很贴心了。

`onClose` 属性定义了一个在对话框关闭时执行的函数。这里的技巧是：如果对话框关闭的原因不是点击了对话框后面的背景区域（backdrop），那么我们需要隐藏“请等待”消息。MUI 不会自动执行此操作，我们必须提供这段代码。值得庆幸的是，MUI 会告知我们对话框关闭的原因（可能有多种原因），但我们这里只关心背景点击这一种。

实际的 `Dialog` 组件包含一个子组件 `DialogTitle`，我在这里设置了 `style` 使其文本居中（我个人觉得这样看起来更好），以及一个 `DialogContent` 子组件，它本身又包含一个 `DialogContentText` 子组件。这只是在 `Dialog` 中显示的文本。顺便提一下，MUI 的 `Dialog` 组件功能更强大，可以包含你定义的按钮，甚至输入元素，几乎你能想到的任何东西都可以放入 `Dialog` 中。它不必像这里一样只是简单的静态文本，但因为我们只需要这样，所以这里就只用了静态文本。

定义好“请等待”弹窗后，终于可以开始定义始终可见的用户界面了，先从工具栏开始：

```
<Toolbar state={this.state} />
```

请注意这里的模式，你将在整个组件中看到：状态被传递给 `Toolbar` 组件（其定义将在下一节中看到）。除了一个组件（`WelcomeView`）之外，所有作为 `BaseLayout` 子组件的组件都需要状态，并且它们都以相同的方式获取状态。这就是我之前提到的关于选择正确的组件来包含状态的另一半内容：除非根据需要将状态传递给子组件，否则仅仅将状态放在组件树中较高的组件中并没有多大作用。

至于 `toolbar` 样式规则，如下所示：

```
.toolbar {
grid-column : 1 / 4;
grid-row : 1 / 1;
border-bottom : 1px solid #e0e0e0;
padding-top : 8px;
padding-left : 4px;
}
```

如你所见，我们希望工具栏像之前的示例一样，横跨网格的三列。我还添加了一些内边距，以防止按钮触及屏幕的左侧和顶部边缘（同样，在我看来这样看起来更好）。我还在底部添加了边框，以与 UI 的其他内容区分开（这也是一个重复出现的模式）。

接下来，我们需要左侧的邮箱列表：

```
<MailboxList state={this.state} />
```

希望你现在已经看出了这个模式！暂时忽略 `MailboxList` 组件是什么以及如何实现，基本思路与 `Toolbar` 相同。`BaseLayout` 中的 `mailboxList` 样式规则是：

```
.mailboxList {
grid-column : 1 / 1;
grid-row : 2 / 2;
border-right : 1px solid #e0e0e0;
padding-top : 6px;
padding-left : 4px;
overflow : auto;
}
```

这与 `toolbar` 样式规则没有太大区别，只是将 `overflow` 设置为 `auto`，以确保当邮箱数量超过垂直空间允许范围时，列表可以滚动。

接下来是屏幕中位于工具栏下方、左侧邮箱列表和右侧联系人列表之间的区域——中心区域！

```
<div className="centerArea">
```

这里我们将嵌套 CSS 网格，因此虽然外层的 `<div>` 是顶层网格第二行第二列的内容，但我们还需要这个 `<div>` 内部的内容拥有自己的网格结构。`centerArea` 样式规则定义了这一点：

```
.centerArea {
display : grid;
grid-template-rows : 200px 1fr;
}
```

这里我们只需要两行，不需要任何列，所以定义更简单。可以说，这个子网格的第一行是 `MessageList` 组件，也就是所选邮箱中的消息列表。因此，我们需要将它放置在这个子网格中，`messageList` 样式规则实现了这一点：

```
.messageList {
border-bottom : 1px solid #e0e0e0;
grid-row : 1 / 1;
overflow : auto;
}
```

很简单，对吧？同样，我们需要这个区域可以滚动，因为消息列表可能任意长，所以 `overflow` 再次设置为 `auto`。

接下来是这个子网格的第二行，我称之为“视图区域”。联系人视图、消息视图以及欢迎视图都将放在这里。显示哪个视图取决于应用的状态，因此我们需要一些逻辑让 React 决定渲染哪个：

```
{ this.state.currentView === "welcome" && <WelcomeView /> }
{ (this.state.currentView === "message" ||
this.state.currentView === "compose") &&
<MessageView state={this.state} />
}
{ (this.state.currentView === "contact" ||
this.state.currentView === "contactAdd") &&
<ContactView state={this.state} />
}
```

这里有一个在 React 代码中非常常见的技巧：如果你想根据状态中的某个值有条件地渲染或不渲染一个组件，可以使用通用语法：

```
{ <someValue> === <someOtherValue> && <ComponentToRender /> }
```

请记住，`{ }` 在 JSX 语法中表示一个表达式。还要记住，在 JavaScript 中，`&&` 是一个短路布尔*与*运算。这意味着只有左侧为真时，右侧的内容才会被求值。因此，如果左侧的布尔结果为假，那么组件就不会被渲染，因为它甚至不会被求值。

所以，例如，要渲染 `<WelcomeView>` 组件，状态中的 `currentView` 属性必须等于 `"welcome"`。如果不等于，React 就不会渲染该组件。要渲染 `MessageView` 组件，`currentView` 必须是 `"message"` 或 `"compose"`（该视图同时服务于这两种情况，稍后你会看到）。最后，要渲染 `ContactView`，`currentView` 必须是 `"contact"` 或 `"contactAdd"`。最终，我们只会渲染这些组件中的一个，因此一次只会显示一个视图，而更改状态中的 `currentView` 将允许我们在这些视图之间切换。很巧妙，对吧？

那 `centerViews` 样式规则呢？很简单：

```
.centerViews {
grid-row : 2 / 2;
padding-top : 4px;
padding-left : 4px;
padding-right : 4px;
overflow : auto;
}
```

这使得该内容位于子网格的第二行，并为其提供了一些内边距，以避免其任何内容挤在边缘上。

最后，我们只剩下一个组件需要放置，那就是右侧的联系人列表：

```
<ContactList state={this.state} />
```

当然，还有其关联的样式规则：

```
.contactList {
grid-column : 3 / 3;
grid-row : 2 / 2;
border-left : 1px solid #e0e0e0;
padding-top : 4px;
padding-left : 4px;
overflow : auto;
}
```

最后，当然，我们需要导出这个组件：

```
export default BaseLayout;
```

至此，我们的 `BaseLayout` 组件就完成了！现在，让我们看看刚才看到的各个组件——嗯，在快速绕一个小弯之后！

## 一个小弯：函数式组件

在前面的 MUI 示例中，我冷不丁地向你展示了一点很酷的东西，叫做函数式 React 组件。在过去，以及使用 `BaseLayout` 时，你看到的组件是这样定义的：

```
class Welcome extends React.Component {
render() { return <div>Hello, { this.props.name }</div>; }
}
```

有时，`Component` 被写成 `React.Component`，但它们是同一回事，只是取决于你的导入方式。无论如何，需要记住的重要一点是，从根本上说，一个 React 组件至少是一个带有 `render()` 方法的对象。并且回想一下，你在这里看到的语法是 JSX。正因如此，你也可以用更简洁的形式定义这个组件：

```
const Welcome = () => ( <div>Hello, { this.props.name }</div> );
```

使用这种函数式语法之所以有效，是因为 JSX 能够识别并处理它。这显然不是有效的 JavaScript，因为如果你试图在函数中像那样嵌入 HTML，它根本不会工作。但 JSX 允许你这样做。一个有效的组件将被创建，并且你看到的那个 HTML，更准确地说，是它所代表的组件树，将从自动创建的 `render()` 方法中返回。

为什么你会选择基于类的方法而不是函数式方法呢？除了你是否更喜欢函数式代码的简洁性之外，主要有两个原因：生命周期事件的需求和状态的需求。如果你需要访问生命周期事件，那么你就不能使用函数式方法——至少，在不引入 Hooks 主题的情况下不行。Hooks 是 React 稍后添加的功能，我在本书中没有涉及，因为它是一个更高级的话题，并且不是 React 编码的必要组成部分。状态也是如此：如果你需要你的组件拥有自己的状态，那么你将需要使用基于类的方法（但同样，Hooks 在这里也提供了解决方案）。

然而，请注意，对于状态，可以将状态提升到组件树中更高的组件，然后将其传递到该组件中。所以，从某种意义上说，即使在你接触 Hooks 之前，状态的限制也根本不是限制。你将在 MailBag 中看到这种方法，因为之前讨论的 `state` 对象正是以这种方式使用的。

## Toolbar.tsx

现在，回到我们的组件，从 `Toolbar` 组件开始，它位于 `Toolbar.tsx` 文件中，并且正是按照刚才描述的函数式方式定义的：

```
const Toolbar = ({ state }): JSX.Element => (
<div className="toolbar">
<Button
variant="contained"
color="primary"
size="small"
onClick={ () => { state.showComposeMessage("new") } }
>
<NewMessageIcon style={{ marginRight: 8 }} />
New Message
</Button>
<Button
variant="contained"
color="primary"
size="small"
onClick={ () => { state.showContactAdd() } }
>
<NewContactIcon style={{ marginRight: 8 }} />
New Contact
</Button>
</div>
);
export default Toolbar;
```

从高层次来看，这是一个简单的组件：它只包含两个 `Button` 组件，这得益于 MUI 库。`Button` 组件有多个选项来改变其外观和功能，这里我使用了它的 `variant="contained"` 属性，使其看起来更像一个传统的按钮，而不是 Android 上常见的纯文本按钮（更准确地说，这种形式下它有高度和填充）。我还将 `color` 设置为 `primary`，默认情况下这会使其呈现蓝色外观。`size="small"` 属性使按钮比通常更小，以便在 UI 中腾出更多空间。对于“新消息”按钮，我还在右侧添加了外边距，以便它与“新建联系人”按钮之间有一些间距。

每个 `Button` 内部都有一个图标，也由 MUI 提供。该库包含大量图标，并且大多数都有各自的组件，就像 `NewMessageIcon` 和 `NewContactIcon` 一样。对于每个图标，我同样在右侧添加了外边距，以便图标和文本之间有间距。说到文本，那是每个 `Button` 的第二个子元素，只是静态文本。

一个没有点击处理代码的按钮用处不大，所以两个按钮都通过 `onClick` 属性连接了这样一个处理程序。对于“新消息”按钮，定义了一个匿名函数，并从该函数中调用了 `state.showComposeMessage()`。这是必要的，因为需要将 `"new"` 值传递给它，以指示 `MessageView` 组件（我们稍后会看到）应以新消息撰写模式显示。相比之下，当用户点击消息列表中的一条消息时，会显示相同的视图，但会有不同的字段和按钮，而传递给 `showComposeMessage()` 的内容决定了这一切。

事实上，这就是那个方法：

```
showComposeMessage : function(inType: string): void {
switch (inType) {
case "new":
this.setState(() => ({
currentView : "compose", messageTo : "", messageSubject : "", messageBody : "",
messageFrom : config.userEmail
}));
break;
case "reply":
this.setState(() => ({
currentView : "compose", messageTo : this.state.messageFrom,
messageSubject : `Re: ${this.state.messageSubject}`,
}));
break;
case "contact":
this.setState(() => ({
currentView : "compose", messageTo : this.state.contactEmail, messageSubject : "", messageBody : "",
messageFrom : config.userEmail
}));
break;
} }.bind(inParentComponent)
```

如你所见，有三种可能性。第一种，当值为 `"new"` 时，是用户想要撰写一条全新的消息。在所有三种情况下，目标都是设置状态中的 `currentView`，以便显示适当的视图（所有情况下都是 `"compose"`），并根据需要设置任何状态属性。对于 `"new"` 情况，这意味着清空 `messageTo`、`messageSubject`、`messageBody` 和 `messageFrom` 字段。前三个将由用户在撰写视图中输入值时填充（你稍后会看到），而 `messageFrom` 则根据 `config` 对象中的内容设置。

其次，当用户在查看消息时点击“回复”按钮，我们最终仍然要进入 `"compose"` 视图，但现在我们会预填充状态中的 `messageTo`、`messageSubject` 和 `messageBody` 变量。

第三，`"contact"` 情况是当用户在查看联系人时点击“发送邮件”按钮。它类似于 `"reply"` 状态，只是 `messageTo` 属性来自联系人本身，而 `messageSubject` 和 `messageBody` 被清空。

# React组件开发：工具栏、邮箱列表与联系人管理

现在，回到我们的 `Toolbar`，第二个按钮“新建联系人”不需要执行这种逻辑。因此，不需要像“新消息”那样使用匿名函数。相反，我们可以直接引用 `state.showAddContact()` 方法，该方法如下：

```
showAddContact : function(): void {
this.setState(() => ({
currentView : "contactAdd", contactID : null, contactName : "", contactEmail : ""
})); }.bind(inParentComponent)
```

同样，这里只需要正确设置 `currentView` 并清除所有涉及用户输入的状态属性。在这种情况下，联系人只有在保存到服务器后才会获得 ID，因此 `contactID` 为 `null`，而 `contactName` 和 `contactEmail` 初始为空字符串，这些将最初反映在用户输入值的文本字段中。

> 注意
> 对于剩下的这些组件，我将只展示函数的内容，因为除了组件名称和导出之外，这些是它们之间唯一不同的部分。

## MailboxList.tsx

接下来，我们将查看 `MailboxList.tsx` 文件中的 `MailboxList` 组件：

```
const MailboxList = ({ state }): JSX.Element => (
  <List>
    {state.mailboxes.map(value => {
      return (
        <Chip
          onClick={ () => {
            state.setCurrentMailbox(value.path)
          }}
          style={{ width:128, marginBottom:10 }}
          color={ state.currentMailbox === value.path ?
            "secondary" : "primary" }
          label={ value.name }
        />
      );
    } ) }
  </List>
);
export default MailboxList;
```

一切始于一个 MUI 的 `List` 组件。MUI 有多个用于以不同方式显示数据集合的组件，`List` 是其中之一，并且可能是最常用的。在它内部，你可以有一个或多个子组件，每个子组件对应列表中的一个项目。邮箱列表当然位于 `state` 对象的 `mailboxes` 数组属性中，因此我们对该数组使用 `map()` 函数来处理每个项目。对于每个元素，返回一个 `Chip` 组件，这也是 MUI 的一个组件。`Chip` 与 `Button` 非常相似，事实上，就这里的使用方式而言，使用 `Button` 也同样合适。通常，`Chip` 用于表示联系人等事物，但并没有严格的使用规则。它们的外观与按钮略有不同，这就是我选择它的原因（此外，也是为了向你展示一个不同的组件！）。但归根结底，每个 `Chip` 都有一些 `label` 文本（即邮箱名称）、一些用于设置大小和确保间距的样式，以及颜色。`color` 属性很有趣，因为我们希望当前选中的邮箱显示不同的颜色。`state.currentMailbox` 存储了当前选中邮箱的路径，因此我们可以通过一些逻辑来设置颜色。如果正在处理的数组元素的路径与 `currentMailbox` 相同，则将使用 `secondary` 颜色（红色）。否则，将使用 `primary` 颜色（蓝色）。只要在点击邮箱 `Chip` 时 `currentMailbox` 发生变化，我们就能如愿获得当前邮箱的高亮显示。说到点击 `Chip`，为此定义了指向 `state.setCurrentMailbox()` 的 `onClick` 处理程序。同样，因为我们需要将点击的邮箱路径传递给该方法，所以必须使用匿名函数来调用 `state.setCurrentMailbox()`，其代码如下：

> 注意
> 如果你尝试设置 `onClick={ state.setCurrentMailbox }` 来避免匿名函数，那么传递给它的将是一个 Event 对象。虽然可能可以深入该对象以获取邮箱路径，但使用匿名函数的方法可以使代码与 React 甚至浏览器事件模型本身稍微解耦，并且在我看来，这样能让发生的事情更清晰。

```
setCurrentMailbox : function(inPath: String): void {
  this.setState(() => ({ currentView : "welcome", currentMailbox : inPath }));
  this.state.getMessages(inPath);
}.bind(inParentComponent)
```

果然，我们可以看到 `currentMailbox` 确实被设置了，一旦 React 检测到该状态变化并重新渲染组件树的相应部分，它就会被高亮显示。`currentView` 也被更改为 `"welcome"`，因为在用户选择一条消息之前，视图区域中没有什么可显示的，并且每当出现这种情况时，我都默认将其设置为欢迎视图。

此时应该发生的另一件事是，检索邮箱中的消息列表（如果有的话）。这是通过 `getMessages()` 方法完成的：

```
getMessages : async function(inPath: string): Promise<void> {
  this.state.showHidePleaseWait(true);
  const imapWorker: IMAP.Worker = new IMAP.Worker();
  const messages: IMAP.IMessage[] = await imapWorker.listMessages(inPath);
  this.state.showHidePleaseWait(false);
  this.state.clearMessages();
  messages.forEach((inMessage: IMAP.IMessage) => {
    this.state.addMessageToList(inMessage);
  });
}.bind(inParentComponent)
```

请注意，这也意味着用户可以随时点击当前邮箱的 `Chip` 来刷新列表。`getMessages()` 方法首先显示“请稍候”对话框，然后使用 `IMAP.Worker` 类调用服务器获取消息列表。返回后，首先要做的是清除当前的消息列表，这就是 `clearMessages()` 方法的作用：

```
clearMessages : function(): void {
  this.setState(() => ({ messages : [ ] }));
}.bind(inParentComponent)
```

这很简单，只需将一个空数组设置到 `messages` 属性的状态中。然后，对于返回的每个邮箱对象，通过调用 `addMessagestoList()` 将其添加到刚刚清空的邮箱列表中：

```
addMessageToList : function(inMessage: IMAP.IMessage): void {
  this.setState(prevState => ({ messages : [ ...prevState.messages, inMessage ] }));
}.bind(inParentComponent)
```

正如你之前所见，展开运算符用于将邮箱列表复制到一个新对象中，然后向其中添加一个新项目。最后，将更新后的数组传递给 `setState()`，React 会执行其操作来更新消息列表。

## ContactList.tsx

虽然此时最合乎逻辑的做法似乎是直接进入消息列表和消息视图的代码，但我打算稍后再处理它们，因为（相对而言）那里是复杂度最高的部分。相反，我想先处理两个与联系人相关的代码片段，从 `ContactList.tsx` 文件中的 `ContactList` 组件本身开始，它是屏幕右侧的联系人列表：

```
const ContactList = ({ state }): JSX.Element => (
  <List>
    {state.contacts.map(value => {
      return (
        <ListItemButton
          key={ value }
          onClick={ () => {
            state.showContact(value._id,
              value.name, value.email
            )
          }}
        >
          <ListItemAvatar>
            <Avatar>
              <Person />
            </Avatar>
          </ListItemAvatar>
          <ListItemText primary={ value.name } />
        </ListItemButton>
      );
    })}
  </List>
);
export default ContactList;
```

与邮箱列表一样，我们有一个 `List` 组件。但与邮箱列表（其子项只是一系列 `Chip` 组件）不同，这里我们将使用一些更常用于 `List` 内部的组件。这里，你有一个或多个 `ListItem` 类型的子组件。在这种情况下，项目来自 `state` 中的 `contacts` 数组，因此与邮箱一样，使用 `map()` 来迭代它们。对于每个项目，创建一个 `ListItem`。每个 `ListItem` 内部包含一个 `ListItemButton` 组件，这样我们就为用户提供了可以执行操作（此处为点击）的界面。每个 `ListItemButton` 必须有一个唯一的 `key`，但 `List` 并未定义该值是什么——这取决于我们。因此，在这种情况下，我简单地将其设为来自 `contacts` 数组本身的下一个联系人对象。然后，为每个项目附加一个 `onClick` 处理程序属性，该属性调用 `state.showContact()`，并传入联系人的唯一 ID 以及 `name` 和 `email` 属性。

`showContact()` 方法如下：

```
showContact : function(inID: string, inName: string, inEmail: string): void {
  this.setState(() => ({
    currentView : "contact", contactID : inID, contactName : inName, contactEmail : inEmail
  }));
}.bind(inParentComponent)
```

如你所见，`currentView` 被设置为 `"contact"`，传入的三个值被设置在相应的状态属性中。这样一来，当联系人视图显示时（我们接下来会看到），联系人的姓名和电子邮件地址就会显示出来。稍微回溯一下，`List` 组件及其子组件 `ListItem` 并没有定义列表中单个项目的外观。你可以自由发挥。因此，我使用了另一个 MUI 组件 `ListItemAvatar`，它用于为每个联系人显示一个头像，通常是一张小图片。`ListItemAvatar` 需要一个 `Avatar` 子组件来显示图像。如果我们有每个联系人的真实头像图片，可以在这里插入（提示：这将是一个很好的建议练习！）。但在这里，我让每个联系人使用相同的图像，即 MUI 提供的 `Person` 图标。最后，我想把联系人的名字放在图像旁边，为此，我们添加了一个 `ListItemText` 组件。`primary` 属性是要显示的文本（还有一个 `secondary` 属性，你可以用来在名字下方显示电子邮件地址）。

## ContactView.tsx

当联系人列表中的某个联系人被点击，或者工具栏中的“新建联系人”按钮被点击时，联系人视图就会显示在视图区域中。此内容由 `ContactView.tsx` 文件中的 `ContactView` 组件提供，其开头如下（“thusly”？谁会那样说话？！）：

```
const ContactView = ({ state }): JSX.Element => (
  <form>
    <TextField
      id="contactName"
      margin="dense"
      variant="outlined"
      label="Name"
      value={ state.contactName }
      disabled={ state.currentView === "contact" }
      InputProps={{
        style: { color: '#000000' },
      }}
      style={{ width: 250 }}
      onChange={ state.fieldChangeHandler }
    />
    <br/>
    <TextField
      id="contactEmail"
      margin="dense"
      variant="outlined"
      label="Email"
      value={ state.contactEmail }
      disabled={ state.currentView === "contact" }
      InputProps={{
        style: { color: '#000000' },
      }}
      style={{ width: 250 }}
      onChange={ state.fieldChangeHandler }
    />
    <br/><br/>
    { state.currentView === "contactAdd" &&
      <Button variant="contained" onClick={ state.saveContact }>
        Save
      </Button>
    }
  </form>
);
```

严格来说，表单并非必需。但请记住，`render()` 必须始终返回单个元素（使用函数式组件方法时这一点不会改变——这里的代码最终仍会进入 `render()` 方法），无论它是否有子元素。虽然 `<div>` 在这里也能正常工作，但考虑到其子元素，我认为 `<form>` 更合理。

对于其子元素，我们从 MUI 的 `TextField` 开始：

顾名思义，`TextField` 允许用户输入文本。这里，我们正在获取联系人的姓名。`margin` 属性设置为 `dense` 可以减少字段周围的间距，这纯粹是视觉上的选择。同样，将 `variant` 设置为 `outlined` 会使字段周围有边框，我觉得这样看起来更好，而不是默认的单行样式。`label` 属性当然是告诉你这是什么字段的文本（当你开始输入时，它会从字段内部移动到字段上方，这是很 Material 风格的做法）。`value` 来自状态，正如你所期望的那样，无论是新建联系人时的空字符串，还是从列表中选择联系人时的联系人姓名。`InputProps` 属性用于设置底层 HTML `<input>` 元素的样式，该元素提供了 MUI 在此基础上构建的基础功能。这里的问题是，当 `TextField` 被禁用时（通过设置 `disabled` 属性实现，当 `state.currentView` 为 `"contact"` 时，此处为 `true`，因为当用户点击列表中的联系人并以非编辑模式查看联系人时，就会是这种情况），文本会变成灰色。这使得它难以阅读。因此，通过显式地将颜色设置为黑色（`#000000`），这个问题就解决了，文本保持可读。我还为字段设置了显式的 `width`，其大小足以支持允许的最大字符数。

你可能想知道（a）为什么我跳过了 `id` 属性，以及（b）字段如何知道最大长度，因为它没有在这里定义。答案在于附加的 `onChange` 处理程序：

```
fieldChangeHandler : function(inEvent: any): void {
  if (inEvent.target.id === "contactName" &&
      inEvent.target.value.length > 16) { return; }
  this.setState({ [inEvent.target.id] :
    inEvent.target.value });
}.bind(inParentComponent)
```

实际上，这个处理程序用于 MailBag 中所有可编辑字段，你可以在这里看到 `id` 属性的重要性。如果你还记得之前讨论邮箱列表时，我提到过，如果你不在事件处理程序中使用匿名函数，而是直接引用状态修改方法，那么你会得到一个传入的 `event` 对象。对于那种情况，这会有问题，但在这里它非常完美，因为 `event` 对象的 `target` 属性就是触发事件的组件。它包含了 `id` 属性值。因此，我们可以首先根据 `id` 检查这是否是 `contactName` 字段。如果是，并且传入值的长度大于 16（这是我们的最大姓名长度），那么我们就立即返回。这有效地限制了字段的最大长度。如果还有空间，或者这不是 `contactName` 字段，那么 `id` 再次发挥作用，因为我们用它来设置相应的状态属性。如果你回头查看状态对象，你会发现与编辑联系人相关的字段与此代码中 `TextField` 上使用的 `id` 相匹配。这对于后面的 `MessageView` 也是如此。结果是我们拥有一个通用的事件处理程序，可用于所有这些 `TextField`，并且它将修改状态对象上的正确属性。

请注意，`TextField` 后面跟着一个 `<br/>` 元素；否则，这里的两个 `TextField` 会在同一行。说到这两个 `TextField`，下面是下一个，用于输入电子邮件地址：

如你所见，除了 `id`、`label` 和 `width` 之外，它与姓名字段相同（此字段没有最大长度，因此无需考虑——宽度只是随意设置的）。那么，让我们继续看这段代码中的下一项：

```
{ state.currentView === "contactAdd" &&
  <Button variant="contained" onClick={ state.saveContact }>
    Save
  </Button>
}
```

与 `BaseLayout` 中一样，这里使用了条件渲染技巧，因为“保存”按钮只有在添加联系人时才应可见。否则，这是一个你之前见过的 MUI 按钮，所以让我们在状态对象中探索它的点击处理程序 `saveContact()`：

```
saveContact : async function(): Promise<void> {
  const cl = this.state.contacts.slice(0);
  this.state.showHidePleaseWait(true);
  const contactsWorker: Contacts.Worker = new Contacts.Worker();
  const contact: Contacts.IContact = await contactsWorker.addContact({
    name : this.state.contactName,
    email : this.state.contactEmail });
  this.state.showHidePleaseWait(false);
  cl.push(contact);
  this.setState(() => ({ contacts : cl, contactID : null, contactName : "", contactEmail : "" }));
}.bind(inParentComponent)
```

# MailBag 客户端开发

## 添加联系人

我们开始，正如你之前见过几次的那样，复制 `contacts` 数组。接下来，显示“请稍候”对话框，然后调用 `Contacts.Worker.addContact()`，向其传递一个由状态中的 `contactName` 和 `contactEmail` 字段构成的对象，这些字段的值将在用户在前面的两个 `TextField` 中输入时被设置。当该调用返回时，隐藏“请稍候”，将返回的联系人（现在包含 `_id` 字段）推入 `contacts` 数组，最后调用 `setState()` 来更新数组。我还清除了与编辑联系人相关的属性，以便字段清空，以防用户想要立即添加另一个联系人。

### 操作按钮

之后，我们还有两个按钮需要处理：

```jsx
{ state.currentView === "contact" &&
    <Button onClick={ () => state.deleteContact() }>
        删除
    </Button>
}
{ state.currentView === "contact" &&
    <Button onClick={ () => state.showComposeMessage("contact") }>
        发送邮件
    </Button>
}
```

这两个按钮仅在从列表中点击联系人后才会显示，它们为用户提供了删除该联系人或向其发送新邮件的机会。请注意，对于这两个按钮，我在顶部添加了一些外边距，使其与电子邮件字段分开；而对于“删除”按钮，我还在右侧添加了一些外边距，这样按钮本身就不会挤在一起。对于“删除”按钮，`onClick` 处理程序可以直接指向状态对象中的 `deleteContact()` 方法，因为该方法已经可以访问执行删除所需的一切（即状态中的 `contactID` 属性），但对于发送电子邮件，我们需要知道操作的来源，正如你之前所见，因此我们需要在此处使用匿名函数方法。

### deleteContact 方法

至于那个 `deleteContact()` 方法，代码如下：

```javascript
deleteContact : async function(): Promise {
    this.state.showHidePleaseWait(true);
    const contactsWorker: Contacts.Worker = new Contacts.Worker();
    await contactsWorker.deleteContact(this.state.contactID);
    this.state.showHidePleaseWait(false);
    const cl = this.state.contacts.filter(
        (inElement) => inElement._id != this.state.contactID
    );
    this.setState(() => ({ contacts : cl, contactID : null, contactName : "", contactEmail : "" }));
}.bind(inParentComponent)
```

这与您之前看到的非常相似：显示“请稍候”，通过 `Contacts.Worker.deleteContact()` 方法调用服务器，然后将其从列表中移除。要移除它，我们必须先找到它。状态中 `contacts` 数组的 `filter()` 方法允许我们做到这一点。对于数组中的每个元素，我们提供给 `filter()` 的函数都会被执行，并传入下一个元素。如果该元素的 `_id` 属性不等于 `state.contactID`，则返回 `true`，`filter()` 会将其理解为我们要将该元素包含在它正在构建的新数组中。简而言之，`state.contacts` 中的所有元素都将被复制到新数组 `cl` 中，*除了*正在被删除的联系人。构建好这个新数组后，我们可以将其传递给 `setState()`，这会导致 React 重新渲染列表，且不包含该联系人。与添加联系人一样，状态中与联系人编辑相关的属性会被清除，我们就完成了。

## MessageList.tsx

接下来是消息列表，即 `MessageList.tsx` 文件中的 `MessageList` 组件。以下是其大致内容：

```jsx
const MessageList = ({ state }): JSX.Element => (
    <Table stickyHeader>
        <TableHead>
            <TableRow>
                <TableCell width="15%">Date</TableCell>
                <TableCell width="25%">From</TableCell>
                <TableCell>Subject</TableCell>
            </TableRow>
        </TableHead>
        <TableBody>
            { state.messages.map(message => (
                <TableRow key={ message.id } onClick={ () => state.showMessage(message) }>
                    <TableCell>{ new Date(message.date).toLocaleDateString() }</TableCell>
                    <TableCell>{ message.from }</TableCell>
                    <TableCell>{ message.subject }</TableCell>
                </TableRow>
            ) ) }
        </TableBody>
    </Table>
);
export default MessageList;
```

`Table` 组件是另一个用于显示数据的 MUI 组件，类似于你之前看到的 `List`，但这个组件本质上模仿了 HTML 表格。这对于消息列表来说非常理想，因为它应该看起来像一个典型的表格，或者有时被称为网格。我们有一个标题行，我们希望确保即使滚动查看更多列表内容，它也能“固定”在顶部，这就是将 `stickyHeader` 属性设置为 `true` 为我们所做的。然后我们有三个列，分别对应日期、发件人和主题。因此，在 `Table` 组件内部，首先是一个 `TableHead` 组件，它标记了标题区域。里面是一个 `TableRow`，因为标题行实际上和其他行一样，尽管它是标题。最后，在该 `TableRow` 内部有三个 `TableCell` 组件，分别对应表格中的每一列。前两个被分配了特定的宽度，这将导致第三个列（主题列）占据剩余的水平空间。

在 `TableHead` 之后是 `TableBody`，同样，就像普通的 HTML 表格一样。在 `TableBody` 内部，每条消息对应一个 `TableRow`。我们使用 `map()` 遍历 `state.messages` 中的消息列表，就像你在邮箱和联系人中看到的那样。对于要显示的三个数据元素中的每一个，我们在 `TableRow` 中放入一个 `TableCell`，并从消息对象中渲染相应的属性。基本上就是这样！

你无疑还会注意到，包含消息的 `TableRow` 上有一个 `onClick` 属性。当该行被点击时，我们需要在下面的视图区域中显示内容，这就是 `showMessage()` 状态修改器方法的作用：

```javascript
showMessage : async function(inMessage: IMAP.IMessage): Promise {
    this.state.showHidePleaseWait(true);
    const imapWorker: IMAP.Worker = new IMAP.Worker();
    const mb: String = await imapWorker.getMessageBody(
        inMessage.id, this.state.currentMailbox
    );
    this.state.showHidePleaseWait(false);
    this.setState(() => ({
        currentView : "message", messageID : inMessage.id, messageDate : inMessage.date, messageFrom : inMessage.from,
        messageTo : "", messageSubject : inMessage.subject, messageBody : mb
    }));
}.bind(inParentComponent)
```

显示“请稍候”弹窗后，调用 `IMAP.Worker.getMessageBody()` 方法，并传入消息的 ID 和当前邮箱的路径。调用服务器，返回正文，然后隐藏“请稍候”。最后，调用 `setState()` 来更改视图并填充所有消息详细信息，包括正文。结果是消息被显示，所有相关细节在消息列表下方的视图区域中对用户可见。

## MessageView.tsx

`MessageView` 可能是所有组件中最复杂的，但即便如此，它也不会让你伤脑筋！它从一个普通的 HTML 表单开始：

与 `ContactView` 一样，这里我们需要一个用于字段的单一容器，使用 `<form>` 再次是合理的，尽管它不一定非得是 `<form>` 元素。

### 消息详情字段

说到接下来的字段：

```jsx
{ state.currentView === "message" &&
    <InputBase
        defaultValue={ "ID: " + state.messageID }
        margin="dense"
        disabled={ true }
        fullWidth={ true }
        className="messageInfoField"
    />
}
{ state.currentView === "message" &&
    <InputBase
        defaultValue={ "Date: " + state.messageDate }
        margin="dense"
        disabled={ true }
        fullWidth={ true }
        className="messageInfoField"
    />
}
```

首先，我们需要一个字段来显示消息的 ID。由于这个字段永远不可编辑，因此不需要使用 `TextField`。虽然它完全可以只是一个普通的 `<div>`，但我决定使用另一个 MUI 组件，以便让你对它多一些了解。`InputBase` 组件是 MUI 许多表单字段组件的基础，提供了一套最简化的样式重置和状态逻辑。它非常适合我们的需求，因为从 API 角度来看，它看起来与 `TextField` 非常相似，但更简单一些。`defaultValue` 属性是消息 ID，前面加上静态文本“ID”作为标签。`margin` 属性再次设置为 `dense` 以减少周围的空间，并且该字段应始终处于 `disabled` 状态，因此该属性设置为 `true`。`fullWidth` 属性设置为 `true`，使字段拉伸到其容器的整个宽度，这确保我们始终有足够的空间来显示内容。最后，还需要一点样式，但这次是通过 `className` 属性完成的，而不是内联样式，这引出了我们在 `main.css` 文件中的最后一条样式规则：

```css
.messageInfoField {
    color : #000000!important;
}
```

这与之前你在 `TextField` 上看到的样式目的相同，即在字段禁用时使文本可读。请注意，这里需要附加 `!important` 才能让颜色覆盖默认的灰色，这在 CSS 中并不罕见。

接下来是另一个 `InputBase` 组件，这次用于消息的日期：

```jsx
{ state.currentView === "message" &&
    <InputBase
        defaultValue={ "Date: " + state.messageDate }
        margin="dense"
        disabled={ true }
        fullWidth={ true }
        className="messageInfoField"
    />
}
{ state.currentView === "message" &&
    <InputBase
        defaultValue={ "From: " + state.messageFrom }
        margin="dense"
        disabled={ true }
        fullWidth={ true }
        className="messageInfoField"
    />
}
```

当然，这里使用了条件渲染，只有当 `currentView` 的值为 `"message"` 时（即查看现有消息时，而不是显示此视图用于撰写消息时），才显示这些字段。

之后还剩最后一个字段：

```jsx
{ state.currentView === "message" &&
    <InputBase
        defaultValue={ "From: " + state.messageFrom }
        margin="dense"
        disabled={ true }
        fullWidth={ true }
        className="messageInfoField"
    />
}
{ state.currentView === "message" &&
    <div
        style={{ marginTop : 10, padding : 10, border : "1px solid #ccc", minHeight : 100 }}
        dangerouslySetInnerHTML={{ __html : state.messageBody }}
    />
}
```

“发件人”字段同样只在查看现有消息时显示，并且与前两个 `InputBase` 字段一样，由于 `fullWidth` 设置为 `true`，它会拉伸到整个容器的宽度。当然，这个字段永远不可编辑，因此 `disabled` 设置为 `true`，无需任何逻辑。

### 撰写消息字段

现在我们来看一些仅在撰写消息时显示的字段：

```jsx
{ state.currentView === "compose" &&
    <TextField
        id="messageTo"
        label="To"
        fullWidth={ true }
        onChange={ state.fieldChangeHandler }
    />
}
```

“收件人”字段显然是必需的，与“发件人”字段一样，我们将其拉伸到整个容器宽度，以便用户有尽可能多的空间输入长地址。你可以再次看到我们熟悉的 `state.fieldChangeHandler()` 方法，这意味着这里的 `id` 必须与应获取用户输入值的状态属性相匹配，事实也确实如此。

然后，我们需要一个主题字段：

```jsx
{ state.currentView === "compose" &&
    <TextField
        id="messageSubject"
        label="Subject"
        fullWidth={ true }
        onChange={ state.fieldChangeHandler }
    />
}
```

坦白说，这里没有什么新内容，所以我们继续看用户输入消息正文的字段：

```jsx
{ state.currentView === "compose" &&
    <TextField
        id="messageBody"
        label="Message"
        multiline={ true }
        rows={ 12 }
        fullWidth={ true }
        onChange={ state.fieldChangeHandler }
    />
}
```

啊，这里有几个新的属性！当 `multiline` 设置为 `true` 时，MUI 会在底层渲染一个 HTML `<textarea>`。这意味着我们可以设置 `rows` 和 `cols` 的值，确实可以，不过这里只使用了 `rows`，因为 `fullWidth` 设置为 `true`。所以，我们最终得到的是一个填满整个可用水平空间并允许输入 12 行文本的 `<textarea>`（当然，它会像默认的 `<textarea>` 一样，在需要时滚动以容纳更多内容）。除此之外，这个字段与其他字段相同。

### 操作按钮

字段之后，我们必须处理所需的按钮，首先是发送正在撰写的消息的按钮：

```jsx
{ state.currentView === "compose" &&
    <Button onClick={ () => state.sendMessage() }>
        Send
    </Button>
}
```

这是一个非常简单的 `Button` 组件，对吧？鉴于没有新内容，我们直接跳到 `onClick` 属性中引用的 `sendMessage()` 状态方法：

```javascript
sendMessage : async function(): Promise {
    this.state.showHidePleaseWait(true);
    const smtpWorker: SMTP.Worker = new SMTP.Worker();
    await smtpWorker.sendMessage(this.state.messageTo,
        this.state.messageFrom, this.state.messageSubject,
        this.state.messageBody
    );
    this.state.showHidePleaseWait(false);
    this.setState(() => ({ currentView : "welcome" }));
}.bind(inParentComponent)
```

同样，这段代码与你见过的其他方法非常相似。我们显示“请稍候”对话框；调用相应的 Worker 方法，将状态中的属性传递给它（这些属性会随着用户在字段中输入值而通过 `fieldChangeHandler()` 方法填充）；隐藏“请稍候”；最后将视图切换到欢迎视图，因为此时转到其他地方或停留在撰写视图都没有太大意义。

接下来，有一个按钮仅在用户从消息列表中点击某条消息时显示，即回复消息的按钮：

```jsx
{ state.currentView === "message" &&
    <Button onClick={ () => state.showComposeMessage("reply") }>
        Reply
    </Button>
}
```

无论从哪个角度看，它都与工具栏中的“新消息”按钮相同，但有一个区别：必须调用 `showComposeMessage()` 并传递一个不同的值，所以又是匿名函数登场的时候了！当然，这个按钮仅在 `state.currentView` 为 `"message"` 时显示，而不是 `"compose"` 时。

类似地，最后一个要处理的按钮“删除”，也仅在从消息列表中查看现有消息时显示：

```jsx
{ state.currentView === "message" &&
    <Button onClick={ () => state.deleteMessage() }>
        Delete
    </Button>
}
```

至此，你应该对 MUI 的 `Button` 组件非常熟悉了，对吧？我想是的！因此，现在是时候介绍状态中的最后一个方法 `deleteMessage()` 了，它通过 `onClick` 属性连接到这个按钮：

```javascript
deleteMessage : async function(): Promise {
    this.state.showHidePleaseWait(true);
    const imapWorker: IMAP.Worker = new IMAP.Worker();
    await imapWorker.deleteMessage(
        this.state.messageID, this.state.currentMailbox
    );
    this.state.showHidePleaseWait(false);
    const cl = this.state.messages.filter(
        (inElement) => inElement.id != this.state.messageID
    );
    this.setState(() => ({ messages : cl, currentView : "welcome" }));
}.bind(inParentComponent)
```

这与 `deleteContact()` 方法非常相似，区别在于它调用了 `IMAP.Worker.deleteMessage()`，当然，传递了消息的 ID 和当前邮箱的路径，然后过滤 `state.messages` 数组以将其从列表中移除。
我们只剩下最后一个组件要检查了，它来了！

## WelcomeView.tsx

我可能把最简单的组件留到了最后——`WelcomeView`：

```jsx
<h1 style={{ marginTop : "20%", textAlign : "center", color : "red" }}>
    Welcome to MailBag!
</h1>
```

是的，就这些！这里的样式用于使文本居中（实际上，它离顶部比离底部稍近一点，我认为这样看起来更好一些），然后就是一个大大的红色 `<h1>` 元素。
就这样，我的朋友，MailBag 完成了，随时准备满足你的邮件需求！

## 建议练习

与服务器一样，我留下了一些你可以用来增强 MailBag 客户端应用的功能，我认为这些功能可以作为极好的学习体验，让你将所学知识付诸实践：

*   你是否注意到所有邮件都被当作纯文本处理，无论它们是否是纯文本？将 HTML 消息按预期显示出来不是很好吗？我觉得是的！看看你是否能实现这一点。提示：服务器需要修改为返回 HTML 而不是纯文本（应该只需改动一两行），然后客户端需要显示它（你可以尝试将内容插入到 `<div>` 中，或者使用 `<iframe>`，但无论哪种方式，都需要你对 `MessageView.tsx` 进行额外的修改）。

*   允许用户为联系人上传图片。有几种方法可以实现，但你可以考虑使用一个带有 `<file>` 元素的普通 HTML 表单，不过随后你需要考虑如何修改服务器以接受它。然后，将图片存储在一个临时位置，并让客户端获取它以进行显示。接着，弄清楚当用户保存图片时如何将其存储到 NeDB 中（提示：Base64 编码可能是一个不错的方案）。请注意，这很可能不属于服务器 RESTful API 的一部分，因此你需要弄清楚如何使其与现有的服务端点共存。

## 总结

在本章中，我们完成了 MailBag 应用的客户端构建。在此过程中，你学习了诸如使用 React 进行条件渲染、MUI 组件库、关于 AJAX 和 Axios 库的一些知识，以及 CSS Grid。最终成果是一个完整的应用 MailBag，虽然它相当基础，但作为网页邮件客户端来说表现相当不错。完成了一个项目，还剩一个！下一个项目将会非常不同：一个游戏！