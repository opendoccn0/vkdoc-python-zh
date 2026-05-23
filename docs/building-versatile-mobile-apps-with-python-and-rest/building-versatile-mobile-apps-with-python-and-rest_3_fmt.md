# 3. React 入门

在本章中，我将解释我们选择前端的原因，并讨论使用 React 的所有优点。我们将讨论 React 和 React Native 之间的区别，并展示如何开始使用 React 以及 React 的主要模块。如果你是 JavaScript 和 React 的新手，我强烈建议你阅读下一章和下一章。在第 3 章和第 4 章中，我将演示我们将要在 React Native 中使用的主要 React 组件。我们将通过组装一个前端应用的中间版本来学习 React 的所有方面。如果你急于开始移动应用版本，你可以跳到第 5 章。

在本章中，我们将开始使用 React——我们为 pizzavspizza 移动 Web 应用的前端部分所做的选择。React 是一个 JavaScript 库，非常适合我们的 MVC 结构。我们将将其用作视图，React 将负责用户交互。由于 React 是用 JavaScript 编写的，如果你以前从未使用过它，我强烈建议你参加一个简短的 JavaScript 教程。在某种程度上，JavaScript 类似于 Python。如果你认为不同，请不要向我投掷石头。有一些相似之处。Python 和 JavaScript 都是高级编程语言，在编程中共享许多共同的概念。如果你的第一门编程语言是 Python，相信我，你将在几天内掌握 JavaScript 的逻辑和语法，尽管它与 Python 语法有很大不同。

一种普遍的看法是，JavaScript 是一种客户端脚本语言，用于使静态 HTML（超文本标记语言）更有趣。这是真的。然而，随着 `Node.js` 的兴起，这个可以在客户端和服务器端运行 JavaScript 的平台，人们构建了惊人的东西，甚至据我所知，还执行了机器学习任务。

随着 RESTful 架构的普及，Web 开发者尝试了许多前端解决方案，以使他们的应用更加灵活和动态。我个人尝试了从 Web 模板系统 Mustache 和流行的 jQuery 到复杂的 AngularJS 的不同技术。我们可以讨论所有这些解决方案的优缺点，坦白地说，如果我在 4-5 年前写这本书，我可能会把 AngularJS 加到这本书的标题中；然而，今天，赢家显然是 React。

## 为什么选择 React

React 是由 Facebook 软件工程师 Jordan Walke 开发的，用于构建动态的单页 Web 应用。¹⁸ 单页应用的需求随着像 Facebook、Twitter 和其他社交巨头一起出现。在服务器上生成网页然后发送到客户端是昂贵的。传递一个客户端 HTML 框架，让 JavaScript 在客户端完成所有工作。例如，当一个网页用“早上好！”或“晚上好！”问候你时，它有一个 JavaScript 函数，从你的浏览器中读取时间并渲染一个适当的消息。这个过程消除了过多的流量和昂贵的服务器使用，并将所有繁重的工作转移到你的浏览器上。React 是完成这个任务的完美工具，因为这个 JS 库背后的概念是重复使用相同的代码片段。这个代码片段被称为组件，我们将在本章后面更详细地讨论组件。

React 是我们设计我们应用强大前端部分的明确选择。用 Django 编写的后端将提供 API，React 将处理所有用户输入并作为单页应用操纵视图。此外，HTML 和 JavaScript 的结合将为我们的应用增添华丽的外观，并使其突出。在无数的 Web 应用中，用户体验和设计起着重要作用。不要误会我；产品的功能很重要；然而，Web 应用的速度和便利性是至关重要的。

## React 和 React Native

随着移动平台的日益普及以及 2015 年 iPhone 和 Android 手机的演变，Facebook 发布了 React 的另一种版本——React Native。React Native 专门设计来与 Android 和 iOS 库相匹配。

Facebook 从传统的平台转向，开始针对全球拥有移动设备的客户。

React Native 是一个颠覆性的技术；你不再需要像以前那样开发两个不同的应用程序，一个用于 Android，另一个用于 iPhone。你只需编写一次代码，它就会与原生移动软件配对。对于没有科技巨头资源的开发团队来说，React Native 节省了大量的时间和金钱。

React Native 的主要优势在于它使用 iOS 或 Android 的实际原生组件，而不仅仅是将 JavaScript 代码转换为 Swift 或 Java。使用原生移动组件不需要学习 Swift 或 Java；相信我，这可以节省很多时间。

使用用 Python 编写的后端和添加 React Native 作为前端，我们将创建一个通用的移动 Web 应用程序。在本章中，我们将从 React 开始，因为 React Native 是从它派生出来的。为了更好地理解 React Native，最好从其起源开始。

从对 React 的通用介绍开始，我们将逐步将后端与前端应用程序连接起来。之后，我们将添加 React Native 功能，为 iPhone 和 Android 平台设置移动解决方案。

## 如何开始使用 React

首先，你需要在你的电脑上安装 `Node.js`。`Node.js` 是一个在服务器上运行 JavaScript 的环境。由于单页应用程序和 React 的广泛应用，`Node.js` 获得了巨大的流行度。安装 `Node.js` 最简单的方法是从[`www.nodejs.org`](http://www.nodejs.org)下载“推荐给大多数用户”的 LTS 版本^(¹⁹)。访问[`www.nodejs.org`](http://www.nodejs.org)并下载 node。安装过程非常简单；只需遵循设置步骤。完成安装过程后，在你的终端中运行以下命令：

```
node -v
```

你应该会得到安装在电脑上的版本；在我写这本书的时候，它是 13.11.0。

`Node.js` 附带 `npm`，`Node` 包管理器。类似于 `pip`，`npm` 帮助定位和安装 JavaScript 库。让我们检查一下你电脑上的 `npm` 版本：

```
npm -v
```

我目前使用的是 6.13.7。

如果 `node` 和 `npm` 命令运行正常，那么你就准备好开始构建 Web 应用程序的前端部分了。我将随着启动过程解释所有主要模块。

要启动一个 React 应用程序，我们需要运行 `create-react-app` 命令

```
npx create-react-app front_pizzavspizza
```

`npx` 是运行 `node` 模块脚本的命令；如果你想查看此命令的所有可用选项，你可以在终端中运行 `npx`。`create-react-app` 是启动新 React 项目的命令，`front_pizzavspizza` 是我们前端项目的名称。我特别在 `front_pizzavspizza` 前面使用了前缀 `front`，以确保某些依赖项不会与 `pizzavspizza` 文件夹中的后端 Django 应用程序冲突。你可以看到 `npx` 已经创建了一个全新的文件夹，其中包含所有模块和依赖项，名称与我们的应用程序相同——`front_pizzavspizza`——并且我们列出了所有主要应用程序命令。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig1_HTML.jpg](img/492392_1_En_3_Fig1_HTML.jpg)

图 3-1

运行 React 应用程序的 `npm` 命令

## React 内置命令

图 3-1 中看到的所有命令都在 `package.json` 文件下的 `scripts` 名称下的字典中定义。命令名称用作键来启动相关的 `react-scripts`。这些脚本的实际代码存储在 `node_modules` 中，你可以在 GitHub 页面上直接查看源代码：[`https://github.com/facebook/create-react-app/`](https://github.com/facebook/create-react-app/)。如果你想深入了解，这里我将简要介绍所有主要命令。

### npm start

`npm start` 是一个启动开发服务器的命令，类似于我们在 Django 中看到的 `runserver` 命令。如果你想看看你的应用程序在服务器上的样子，你可以通过运行此命令在本地机器上测试它。

### npm run build

通常，在进入生产模式并准备将项目部署到服务器之前，你会运行 `npm run build` 命令。此命令的主要目的是使你的代码运行更快。`react-script build` 背后的原理是将 `src` 目录中的所有文件编译成几个文件。它创建了一个应用程序的生产版本，并将其存储在 `build` 文件夹中。运行 `build` 命令后，你将在 `build` 目录中找到它。在修改应用程序时运行此命令是个好主意。

### npm test

`npm test`，正如你可能已经猜到的，是一个测试命令，我可以说是一个比 `run` 命令更轻量级的版本。此命令的设置可以在 `package.json` 文件中找到。使用此命令，你可以测试整个应用程序或一个特定的文件。

### npm run eject

`npm run eject` 是一个为经验更丰富的用户提供完全控制依赖项的命令。`npm run eject` 将直接从你的项目中复制或弹出所有模块和依赖项。通常，当你向项目中添加新模块且不会与现有模块冲突时，你会想这样做。我们将在讨论 React Native CLIs 时详细介绍此命令。

最后，是时候展示你的第一个 React 应用了。确保你仍然在项目文件夹`front_pizzavspizza`中，并使用以下命令运行你的 React 开发服务器：

```
npm start
```

`npm start` 命令将在你选择的浏览器中的本地服务器上运行应用程序。如果它不会自动启动，请在浏览器中导航到`http://localhost:3000`。应用程序成功启动后，你应该会在浏览器中看到一个旋转的 React 标志（图 3-2）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig2_HTML.jpg](img/492392_1_En_3_Fig2_HTML.jpg)

图 3-2

成功在 `localhost:3000` 上运行的 React 应用程序

## 首次查看 React 应用中的内置文件

在我们的项目目录中，有三个文件夹：`node_modules`、`public` 和 `src`。`node_modules` 文件夹包含了我们为 `Node.js` 平台和 React 项目依赖项所需的大量不同文件。我们不需要触碰它。这个包含所有文件的文件夹可以很容易地根据 `package.json` 和 `package-lock.json` 文件中列出的依赖项重建，如图 3-3 所示。如果你与一组开发者合作，每个人都可以独立下载所有这些文件，无需将 `node_modules` 拖到远程 git 仓库并与他人共享。这就是为什么任何 React 项目都附带一个内置的 `.gitignore` 文件，以确保你不会意外地将 `node_modules` 文件与你的应用程序一起拖到远程目录。在第 8 章节中，我们将更详细地探讨 `.gitignore`。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig3_HTML.jpg](img/492392_1_En_3_Fig3_HTML.jpg)

图 3-3

`package.json` 文件中列出的所有依赖项

`public` 和 `src` 文件夹对我们这些 React 开发者来说代表主要兴趣。让我们深入了解一下 `public` 文件夹。`public` 文件夹是一个用于静态文件（如 HTML、CSS 和图片）的目录。默认情况下，React 创建了一个 `index.html` 文件——我们的应用程序的首页。如果你打开 `index.html` 文件，你会看到一个标准的 HTML 结构，包括 `head` 和 `body` 标签。为了了解它是如何工作的，你可以将 `<title>` 标签中的文本更改为

```
My Pizza vs Pizza App
```

在浏览器中重新加载正在运行的应用程序后，你可以看到新的页面标题，My Pizza vs Pizza App（图 3-4）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig4_HTML.jpg](img/492392_1_En_3_Fig4_HTML.jpg)

图 3-4

更新后的页面标题

在 `index.html` 文件中，你可以看到一个带有 `id` “root” 的标准 `div`^(²⁰) 标签。`Id` 是 JavaScript 中的一个唯一属性，用于操作 `div` 容器的内容。让我们找到这个 `id=“root”` 的代码。所有 JavaScript 代码都存储在 `src` 目录中。`src` 目录中的核心前端文件是 `index.js` 文件。这个文件引用了包裹在 `ReactDom` 元素中的 'root'（图 3-5）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig5_HTML.jpg](img/492392_1_En_3_Fig5_HTML.jpg)

图 3-5

`index.js` 文件中的 `ReactDom` 元素

此时，我想退后一步，解释 React 如何精确地更改网页。

## 虚拟 DOM

你可能知道任何 HTML 网页都使用 DOM（文档对象模型）作为骨架。DOM 是一个以树结构形成的元素集合。尽管 HTML DOM 是静态的，但可以通过 JavaScript 进行操作。根据 JavaScript 代码和一些传入的数据，浏览器会生成 DOM 并渲染内容。React 中的声明式编程允许通过更新 HTML DOM 的小部分来创建 UI 组件并更快地渲染它们。

在 React 之前，每当传入数据发生变化时，浏览器都会重建 HTML DOM。这会是一个相对缓慢的过程。为了加快这个进程，React 有自己的 DOM；它被称为虚拟 DOM。虚拟 DOM 是 React 的一个重要部分。虚拟树结构由模拟“真实”HTML DOM 元素的方法组成。每当有新的数据传入时，React 都会创建虚拟 DOM 的副本。由于虚拟 DOM 存储在 RAM 中，这个操作会更快、更高效。React 使用 Diffing 算法将虚拟 DOM 与“真实”DOM 进行协调，并更新用户界面中最小的元素。

负责这个过程的包是 `ReactDOM`。你可以在项目的顶部 `index.js` 文件中看到 `ReactDOM` 的作用。`ReactDOM` 方法 `render()` 将主组件 `<App />` 传递给 `index.html` 中的 `div` 容器，其 `id` 为 “root”（图 3-6）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig6_HTML.jpg](img/492392_1_En_3_Fig6_HTML.jpg)

图 3-6

`index.js` 文件

这个组件 `App` 存储在 `App.js` 文件中。`App.js` 包含通过 `index.js` 在 `index.html` 中操作和渲染信息的 JavaScript 代码。

# React 中的组件是什么

让我们更深入地看看 `App.js` 内部的内容。在导入 React 本身、logo 和 CSS 之后，我们可以看到函数 `App()`。这个函数看起来确实像是 JavaScript，但在函数体中我们看到一堆标签——类似于 `<div className="App">` 这样的东西，可能会让你联想到 HTML。不要误解，这并不是 HTML，而是 JSX（JavaScript XML）。尽管它们的语法有些相似，但 JSX 是带有可扩展标记语言一些根源的 JavaScript。它的主要作用是设计组件的蓝图。

是时候给出组件的定义了。React 组件是一个小型、可重用的代码块，它返回一个要在网页上渲染的 React 元素^((21))。当我第一次听到它时，我立刻想到了一个函数。React 组件充当一个函数，它接受参数——我们称之为 `props`（代表属性）。这个组件操作数据并渲染结果。像函数一样，你可以反复使用它。非常方便。大组件包含小组件，而小程序件可能包含最小的组件——这让我想起了俄罗斯民间娃娃，玛特罗什卡（图 3-7)。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig7_HTML.jpg](img/492392_1_En_3_Fig7_HTML.jpg)

图 3-7 玛特罗什卡，俄罗斯民间娃娃

话虽如此，函数 `App()` 是用 JSX 编写的组件。JSX 使用与 HTML 相同的结构，但正如你可能注意到的，许多标签是不同的。例如，在 React 中，你不用 `class`，而要用 `className`。因为“class”在 JavaScript 和 HTML 中已经被占用并使用了。与 HTML 中的 `class` 类似，`className` 指定了 `div` 容器的属性。在我看来，如果你对 HTML 有点了解，你就能很容易地抓住 JSX 背后的主要思想。

理解 React 组件工作原理的最好方法是调整 `App.js` 中的几个东西。你可以看到持有 React 标志的 `<img>` 标签和围绕“Learn React”的 `<a>` 链接标签。我们可以将“Learn React”改为“Pizza vs Pizza”，并用 `<h1>` 标签替换 `<a>` 标签。`<h1>` 标签在 HTML 中被广泛使用，代表标题，数字 1 代表字体大小。我不认为在这里深入 XML 和 HTML，并将所有 HTML 标签与 JSX 进行比较是一个好主意。你可以谷歌搜索它们，或者直接查看 JSX 的源代码：[`https://reactjs.org/docs/introducing-jsx.html`](https://reactjs.org/docs/introducing-jsx.html)。在 `<img>` 标签中，我们可以将 `{logo}` 替换为我们自己的图片：[`https://bit.ly/book-pizza`](https://bit.ly/book-pizza)。我已经上传了一张披萨图片，以节省你查找图片的时间。将来，你可以使用任何你选择的图片。你只需要在 `img` 标签的 `src` 中提供一个有效的路径。最后，`<p></p>` 标签中的文本可以替换为我们的项目描述——“披萨爱好者网页应用”。你可以在图 3-8 中看到所有这些更改。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig8_HTML.jpg](img/492392_1_En_3_Fig8_HTML.jpg)

图 3-8 App.js 中的更改

不要忘记保存更改，并确保你的内部开发服务器在浏览器上的 `http://localhost:3000/` 上运行。现在我们的着陆页应该看起来像图 3-9。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig9_HTML.jpg](img/492392_1_En_3_Fig9_HTML.jpg)

图 3-9 在 App.js 中更改后，React 项目

有一件小事让我和可能你都很烦恼，那就是 `App.js` 中代码的不一致高亮。根据颜色方案，很难根据颜色区分标签和文本。大多数文本编辑器都需要一个插件才能正确地高亮 JavaScript ES6。Babel 是一个可以轻松添加到任何流行文本编辑器的工具。你可以在以下链接中找到如何将 Babel 添加到你选择的文本编辑器的分步指南：[`https://babeljs.io/docs/en/editors`](https://babeljs.io/docs/en/editors)。安装 Babel 后，你的代码应该会被正确地高亮显示。

# Babel

Babel 工具对于 JavaScript 的最新版本是必不可少的。JavaScript 的最新功能不能在过时的浏览器中渲染，所以 Babel 会将你编写的代码转换为 ES5。你可以在他们的网站上看到它的实际效果：[`https://babeljs.io/repl`](https://babeljs.io/repl)。运行你的 JavaScript 代码，看看它如何被转换为更早的版本（图 3-10)。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig10_HTML.jpg](img/492392_1_En_3_Fig10_HTML.jpg)

图 3-10 Babel 将最新版本的 JavaScript 转换为 ES5

# React 组件的解剖结构

让我们把所有部件都集中起来，看看我们如何使用 React 来渲染 JSON 数据，类似于我们的 Django 应用所提供的数据。我们将从头开始构建一个组件。在我们的代码目录 `src` 中，我们为所有组件创建一个新的文件夹，命名为 `pizzerias`。在该文件夹内，我们创建一个新的组件文件，命名为 `pizzeriaslist.js`，如图 3-11 所示。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig11_HTML.jpg](img/492392_1_En_3_Fig11_HTML.jpg)

图 3-11 创建新的文件夹 pizzerias 和新的 React 组件文件 – pizzeriaslist.js

在我们开始构建组件本身之前，我们需要一些虚拟数据来测试我们的组件。如您所回忆的，我们的后端解决方案将以 JSON 格式提供 API。为了模拟 API 数据，我们需要在 `pizzerias` 文件夹中创建另一个文件，命名为 `dummydata.json`。`Dummydata` 文件将包含与我们的列表视图 API 类似的信息。我创建了三个带有“id”、“pizzeria”和“city”键的虚拟对象。请随意使用您自己的数据和披萨店名称（图 3-12）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig12_HTML.jpg](img/492392_1_En_3_Fig12_HTML.jpg)

图 3-12 为我们的列表组件创建虚拟数据

在我们的组件文件 `pizzeriaslist.js` 中，我们需要导入 React 本身。

```
import React from 'react';
```

正如我之前提到的，一个组件可以是类或函数的形式。我想从类开始，稍后我会向您展示另一种方法。要将组件定义为类，我们需要通过将其作为模块导入来扩展内置组件。请将 `pizzeriaslist.js` 中的第一行修改为：

```
import React, { Component } from 'react';
```

同时，我们还需要从 `dummydata.json` 中导入我们的虚拟数据。

```
import DummyData from './dummydata.json';
```

在组件导入到命名空间后，我们可以引用它并创建自己的组件，作为一个类，`PizzaList`，如下所示：

```
class PizzaList extends Component {
//Code
}
```

所有 React 组件都必须有一个 `render()` 方法，负责生成可见的结果。`render()` 方法将在组件中始终被调用。其他方法的执行取决于我们。换句话说，设计为类的 React 组件必须至少有一个 `render()` 方法。`render` 方法返回一个包裹为 JSX 的 React 元素。我们需要在我们的组件的 `render()` 方法中添加 `return()`。为了看到组件和 `render()` 方法的实际效果，我们将返回“披萨名称在此处”短语。

```
class PizzaList extends Component{
render(){
return(
披萨名称在此处
)
}
}
```

`PizzaList` 组件应该从文件中导出，以便可访问。

```
export default PizzaList;
```

最后，我们的 `pizzeriaslist.js` 文件应该如图 3-13 所示。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig13_HTML.jpg](img/492392_1_En_3_Fig13_HTML.jpg)

图 3-13 保存为 pizzeriaslist.js 的简单 React 组件

我们的自定义组件 `PizzaList` 需要导入到主 `App` 组件中。`App.js` 文件中的导入语句应包裹在 JSX 标签内。

```
import PizzaList from './pizzerias/pizzeriaslist'
```

您可能已经注意到，与 HTML 相比，JSX 不需要同时使用开标签和闭标签。大多数情况下，JSX 将开标签和闭标签合并为一个，使用一个正斜杠，如图 3-14 所示。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig14_HTML.jpg](img/492392_1_En_3_Fig14_HTML.jpg)

图 3-14 将 PizzaList 组件导入到 App.js 文件中，并以 JSX 的形式返回它

确保一切保存良好，并且本地服务器正在运行。如果您在浏览器中打开 `localhost:3000` URL，更新的应用应该如图 3-15 所示。如果您收到一个错误消息，您认为是不正确的，请尝试在终端重新启动应用。使用 `Ctrl+C`，退出服务器模式，然后使用命令 `npm start` 重新启动应用。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig15_HTML.jpg](img/492392_1_En_3_Fig15_HTML.jpg)

图 3-15 “披萨名称在此处”消息渲染在我们的应用首页

如果我们想从 `dummydata.json` 文件中渲染我们虚构的披萨店名称，我们需要遍历一个包含键/值对的数组。

为了迭代，我们需要使用 JavaScript 函数 `map()`。`map()` 函数在许多编程语言中都有实现，例如，在 Python 中，`map()` 是内置函数之一，它的工作方式类似于循环。如果您不熟悉此函数或需要刷新语法，您可以在以下位置找到更多信息：[`https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)。

我们可以将“披萨名称在此处”替换为“pizzeria”和“city” – 来自我们的 `DummyData` 的值。需要注意的是，组件中的 `return()` 方法只能返回一个对象。如果您需要返回多个元素，则需要将它们包裹在 `<div> </div>` 标签中作为一个容器。

> 注意
> 组件中的 `return()` 方法只能渲染一个元素。如果您需要组件渲染多个元素，请将它们包裹在一个单个 `div` 容器中。

我们的循环将如下所示：

```
{DummyData.map( p =>
{p.pizzeria} - {p.city}
)}
```

虚拟数据以数组的形式来自 `pizzerias` 文件夹中的 `dummydata.json` 文件。我们遍历这个顺序结构，通过键 – `pizzeria` 和 `city` 获取每个对象的值。对象本身用变量名 `p` 表示（图 3-16）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig16_HTML.jpg](img/492392_1_En_3_Fig16_HTML.jpg)

图 3-16 使用 map() 遍历 DummyData 数组以获取每个对象的值

因此，获取的值，`pizzeria` 和 `city`，应该渲染在我们的首页上（图 3-17）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig17_HTML.png](img/492392_1_En_3_Fig17_HTML.png)

图 3-17 将 JSON 数据渲染到我们的应用中

# Props

Props 是 React 的一个基本组成部分。借助 Props，你可以将输入传递到组件中。Props 代表属性，可以包含单个值或一组值。

在 `PizzaList` 组件中，我们渲染一组值。我们可以将这组值分解成更小的元素。将组件分解成最小的元素被认为是最佳实践。

在我们的 `pizzerias` 文件夹中，让我们为 detail 组件创建一个新文件。让我们称它为 `pizzeriadetail.js`（图 3-18）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig18_HTML.jpg](img/492392_1_En_3_Fig18_HTML.jpg)

图 3-18 创建一个新文件，pizzeriadetail.js，以保存 detail 组件

想法是将信息传递到组件 `PizzaDetail`。`PizzaDetail` 组件将非常类似于 `PizzaList` 组件，但有一些变化，并将渲染 `DummyData` 中的每个对象的详细信息。在 `pizzeriadetail.js` 的开头，导入 `React` 和 `Component`。在同一文件的底部，导出 `PizzaDetail` 组件。`PizzaDetail` 将扩展 `React Component`（图 3-19）。

别忘了将所有你想由 `PizzaDetail` 组件渲染的详细信息打包成一个 `<div>` 容器。再次，`render` 方法的 `return()` 只能返回一个元素。我的 `PizzaDetail` 将返回与之前相同的详细信息。然而，这次，我将添加一个“id”（图 3-19）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig19_HTML.jpg](img/492392_1_En_3_Fig19_HTML.jpg)

图 3-19 新的 PizzaDetail 组件

```
{p.id}
{p.pizzeria}
{p.city}
```

你可能会问我所有数据从哪里来。这就是 Props 发挥作用的地方。我们将把数据作为 Props 传递到 `PizzaDetail` 组件中。一如既往，我们需要从导入并将在 `pizzeriaslist.js` 中引入子组件。

```
import PizzaDetail from './pizzeriadetail';
```

当我们正在处理 `pizzeriaslist.js` 文件时，让我们对我们的 `return()` 方法做一些更改。我们需要 `map()` 函数返回 `PizzaDetail` 组件并传递值。为了保持我们的代码清晰，不要对我们的 `PizzaDetail` 组件做太多更改，我们将用 `item` 替换我们的变量名 `p`。我们将使用 `p` 作为关键字参数将每个项目作为 props 传递（图 3-20）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig20_HTML.jpg](img/492392_1_En_3_Fig20_HTML.jpg)

图 3-20 在修正了函数 map 和 PizzaDetail 组件以及 Props 后，我们得到的 PizzaList 组件的最终版本

```
{DummyData.map( item => {
return 
})
}
```

最后，向我们的 `PizzaDetail` 组件添加 `props`。在组件内部，定义常量变量 `p` 为 `props`（图 3-21）。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig21_HTML.jpg](img/492392_1_En_3_Fig21_HTML.jpg)

图 3-21 从 PizzaList 接收 Props 的 PizzaDetail 组件的最终版本

```
const p = this.props.p
```

你可以通过在浏览器中重新加载我们刚刚编写的代码来测试代码。渲染的信息实际上并没有改变，除了这次我们为每个项目都有一个 `id`（图 3-22）。稍后，我们将使用每个元素的 `id` 作为键。

![../images/492392_1_En_3_Chapter/492392_1_En_3_Fig22_HTML.jpg](img/492392_1_En_3_Fig22_HTML.jpg)

图 3-22 我们使用 Props 从 PizzaList 传递值到 PizzaDetail 组件后，我们的贷款页面

## State

如果你在某个时刻要面试一个初级 React 开发者职位，请准备好回答“React 中状态和 Props 的区别是什么？”的问题。相信我，这个问题总是在技术面试中突然出现。

简而言之，`Props` 和 `State` 都是变量；主要区别在于 `State` 是由组件本身初始化和管理的。我会把 `State` 比作 Python 对象中的 `__init__` 方法，在那里你定义对象的主要属性。

另一方面，`Props` 就像我们从一个组件传递到另一个组件的参数。例如，我们从父组件传递 `props` 到子组件，就像我们在上一个例子中所做的那样。与 `State` 相比，`Props` 在子组件中永远不应该被修改。如果你需要在组件内部更改某些内容，你应该通过 `State` 来完成。在接下来的章节中会有很多这样的例子。

在下一章中，我们将连接我们的前端中级 React 应用程序与我们的 Pizza vs. Pizza 项目的后端部分。我将向你展示如何用数据库的实际数据替换 dummy JSON。我们将学习如何从前端 React 应用程序中发出 API 调用。

脚注 1 2 3 4