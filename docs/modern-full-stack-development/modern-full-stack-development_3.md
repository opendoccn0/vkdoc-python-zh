# 3. 客户端冒险：React

在前两章中，我们讨论了 Node 及其好友 NPM，这是构建服务器端应用程序最流行的两个工具。现在，让我们看看客户端这边。

一个很大的玩笑（其实更像是一种观察）是，似乎每天都有一个新的框架/库/工具包用于构建基于 Web 的客户端应用程序。这既是拥有如此活跃的开发社区的好处，也是其诅咒！但是，在过去的几年里，一些流行的选项已经浮出水面，React 就是其中之一。这就是我们将在本章和下一章中探讨的内容。



## React 简史

React（其标志见图 3-1，为何不放图呢？），有时也被称为 React.js 或 ReactJS（但我坚持用 React，因为就像“督爷”一样，我崇尚简洁至上），是大家喜爱（或恰恰相反——似乎没有中间地带）的公司——Facebook 的产品。简而言之，React 是一个用于构建基于 Web 的用户界面的库。

![](img/491030_2_En_3_Fig1_HTML.jpg)

React 标志示意图。中间有一个深色圆形，周围环绕着三个不同角度的椭圆形。

图 3-1

React 标志，尽显其 React 风采！

这一切始于 2010 年左右，当时 Facebook 的开发者们（无论你对这家公司观感如何，他们确实才华横溢）开始遇到大量代码维护问题。这在现代 Web 开发世界中并不罕见：尤其是在构建单页应用（SPA）时，如果没有健壮的架构并严格遵守，很容易把事情搞得一团糟。随着团队中开发者人数的增加，做到这一点会变得难上加难。

Facebook 面临这个问题，并发现他们的开发速度大幅放缓，交付质量也因此受损，这对于一家试图盈利的公司来说，都是不利因素。

2010 年，工程师们将 XHP 引入到他们的 PHP 技术栈中。XHP 是 PHP 的一个扩展，它增强了语法，至少按照其说法，能让你的 PHP 代码更易读。它提供的最重要的特性或许是复合组件的概念，这使得界面可以被分解成大部分独立但易于集成的功能单元。

随后在 2011 年，基于 XHP 的一些核心概念，React 的前身——FaxJs 出现了。这是一个由名叫乔丹·沃克的工程师创建的项目。FaxJs 具备了我们如今在 React 中看到的几个关键特性，包括：

*   **视图**（大致指屏幕或屏幕区域）会在其状态发生任何变化时自动更新。这被称为*响应式*界面，其本质含义是，当界面处理的数据发生变化时，界面会自动更新以反映这种变化，而开发者无需显式编写代码来实现。
*   **高性能**从一开始就是关键考量。虽然 FaxJs 在很大程度上通过字符串拼接方法实现了这一点，但 React 采用了更健壮的方式：虚拟 DOM。我将在下一节中再讨论这一点。
*   也许最重要的是，FaxJs 在高层面上是基于**组件**概念的。你所做的一切都是一个组件，然后你将这些组件组合成用户所看到的界面。

React 历史上可能的一个重大转折点出现在 2012 年，当时 Facebook 在管理网站上展示的广告时遇到了很多问题。由于广告通常由其他服务器提供，你无法完全控制它们的内容，因此它们很容易破坏你的网站。于是，Facebook 的工程师们开始寻找解决方案，FaxJs 进入了他们的视野。

那时，乔丹·沃克开始着手开发一个初始原型，不久之后，React 诞生了。

但是，仅仅创建 React 并在内部使用它，即使对 Facebook 帮助巨大，也无法改变世界。不，必须发生其他事情，而这件事发生在 2012 年 4 月，当时 Facebook 收购了 Instagram。这之所以重要，是因为 Instagram 想要使用 React，但那时，这个库相对而言与 Facebook 自身的网站及其代码紧密耦合。而且，它完全是 Facebook 的内部项目，并且主要由一个人（一位天才）维护。不，如果 Facebook 打算让其他人，甚至是一个新收购的公司，开始使用 React，他们就必须将其开源，并且必须围绕它建立一个社区，以继续推动其发展。

这一转变的主要推动力是一个名叫皮特·亨特的人。皮特与乔丹一起，在 2013 年 5 月将 React 开源。有趣的是，在最初发布时，人们对 React 存在很多质疑，许多人出于各种原因，认为它有点倒退。然而，随着人们更深入地了解并亲身体验 React，势头很快就发生了转变。到 2013 年底，React 的前景已经大为改观。

2014 年，发生了好几件事，使得潮流开始转向有利于 React 的方向。例如，React 开发者工具作为 Chrome 开发者工具的扩展发布，为 React 开发者提供了强大的开发工具集，用于开发和调试他们的 React 应用。举办了大量的会议和聚会来扩大 React 的曝光度。许多编辑器和 IDE 开始引入对 React 的原生支持。所有这些都开始让 React 走向主流。

2015 年和 2016 年，它*真正*开始成为主流。Flipboard、Netflix 和 Airbnb 都使用 React，这无疑起到了很大的推动作用。更多的会议以及更强大的 React 工具集的发布也功不可没。

自 2017 年底以来，React 持续发展，现在已成为构建客户端 Web 应用最流行的库之一，即使不是*最*流行的。

注意

我一直在强调 React 的客户端特性，这主要是因为本书将以此方式使用它。但值得注意的是，React 也可以在服务器端渲染内容。这是另一个完整的话题，本书不会涉及，但我想让你知道这一点。如果你想去谷歌搜索，这个术语相当直观，叫做服务器端渲染，或 SSR。它并非 React *独有*，但 React 使其变得出色得多。



## 没错，历史爱好者，你说得都对，但 React 到底是什么？！

它是一个用来构建网站的库！这个电梯演讲怎么样？你可能会惊讶地发现，React 本质上其实没多少东西。它不像许多更“强大”的工具包那样，自带一堆网格、按钮、滑块之类的界面组件。它也不像许多框架那样，为你的应用程序提供严格的结构。

从很高的层面来说，React 的目的是让你在任何给定时刻都能轻松地理解界面的结构。这是通过*组件*来实现的，你可以把组件想象成界面中自包含的片段。将一大堆组件组合在一起，你就得到了一个用户界面。

再深入一点，但依然用尽可能简单的术语来说，React 只提供了四样东西：前面提到的组件（更准确地说，是构建组件的方法）、props、state 和 style（有些人可能会认为这第四样不该包括在内，因为它超出了 React 本身的范围，但我认为把它包括进来是合理的）。

嗯，考虑到虚拟 DOM 对 React 如此基础，你或许也可以认为还有第五样东西。

你不会直接使用虚拟 DOM，但 React 会大量使用它。想必你知道常规的 DOM 是什么，但如果不知道，它就是文档对象模型，也就是浏览器解析你的 HTML 时构建的树形结构。HTML 中所有由标签表示的元素，都成为这棵树中的节点。

通常，当你执行某些操作导致页面发生变化时，无论是用户操作的结果还是程序化的操作，浏览器都必须执行一些相对密集且开销较大的工作，主要是重绘屏幕（任何不影响页面流程的更改都属于此类，比如更改文本颜色）和重排（任何可能影响布局的更改，比如插入一个新的 `<div>` 元素）。因此，这个 DOM 与你屏幕上看到的内容直接相关，并且它提供了一个 API 来操作它。所有这些显然都需要计算时间，有时甚至需要很多时间——足以影响用户体验。

所以 React 使用了虚拟 DOM 的概念。本质上，这是一个次要的 DOM，在概念上位于内存中真实 DOM 的*之上*。你不是直接操作真实 DOM，而是让 React 来调解可能发生在页面上的更改。React 会更新虚拟 DOM，然后通过一个 diff 算法智能地找出完成更新所需的最少的真实 DOM 操作。最重要的是，这允许 React 批量处理真实 DOM 的更改，并一次性应用它们，这比单独处理每个更改要高效得多。结果是，性能通常优于直接操作 DOM（总有例外，但这通常是成立的）。

把虚拟 DOM 放在一边，因为它从某种意义上说只是 React 内部实现的一个细节，让我们依次讨论其他四个，并在这个过程中，构建一个基本的 React 应用来实际看看它们是如何工作的！

## 真正的明星：组件

让我们从创建一个普通的 HTML 文档开始，如清单 3-1 所示。

```

Intro To React

清单 3-1
一个基本的 HTML 文档，用于开始构建我们的简单 React 应用（如果你连这个都看不懂，那么，休斯顿，我们遇到麻烦了！）
```

是的，这并不复杂！

现在，让我们在文档的 `<head>` 中添加两行代码，将 React 引入其中：

这里，我使用 CDN 下载主要的 React 代码（`react.development.js`）以及 react-dom 包，你可以把这个包看作是 React 本身和浏览器 DOM 之间的桥梁。React 可以与不同的渲染器对话，这些渲染器是产生视觉输出的代码片段。可能有一个渲染器可以生成，比如说，用于在桌面操作系统中显示的位图图像，从而允许你用 React 编写桌面应用。react-dom 包就是干这个的，但目标是浏览器 DOM 和 HTML。请注意，对于两者，我都指定了开发版本而不是生产版本（生产版本也是可用的）。这有助于在开发过程中进行调试，因为代码没有被压缩和混淆等。

注意

为了性能，通常最好将两个 React 导入以及 `start()` 中的代码移到文档底部，并且不要在 `onLoad` 时调用它。这是页面优化的基本知识。我这样做是因为我认为这样更容易以确定性的方式理解正在发生的事情，而且在这个例子中，页面加载速度足够快，差异不会太大。

如果你此时重新加载页面，什么也不会发生，因为我们还没有使用 React。React 只会愉快地待在后台，不会打扰我们！所以，现在，让我们引入一些 React 操作，如清单 3-2 所示。

```

Intro To React

function start() {
const topMostComponent =
React.createElement("div", { },
React.createElement("h1", { }, "书签"),
React.createElement("ul", { },
React.createElement("li", { },
React.createElement("h2", { }, "Etherient"),
React.createElement("a", { href : "https://www.etherient.com" }, "Etherient 的主页")
),
React.createElement("li", { },
React.createElement("h2", { }, "Frank 的家"),
React.createElement("a", { href: "https://www.zammetti.com" }, "Frank Zammetti 的网页主页")
)
)
);
const root = ReactDOM.createRoot(document.getElementById("mainContainer"));
root.render(topMostComponent);
}

清单 3-2
我们第一次使用 React！
```

警告

你可能会遇到从 CDN 加载两个 React 文件时与 CORS（跨域资源共享）相关的问题。我在 Firefox 中遇到过，但并非每个用户或每个浏览器都会发生。如果你确实发现示例不起作用，并且在开发者工具控制台中看到关于 CORS 的错误，简单的解决方案是从此处显示的 URL 下载这两个文件，将它们保存到与示例文件相同的目录中，然后将示例中的两个 `<script>` 标签改为引用本地副本，而不是从 CDN 引用。你可能还需要移除 `crossorigin` 属性才能最终使其工作。在阅读本书的代码时，请记住这个警告，因为我无法确定谁会遇到这个问题，谁不会（我遇到了，但我的技术审校显然没有，例如，这似乎取决于每台机器的本地各种因素，所以我只是把它作为一个通用警告提出来，以防万一，但希望你不会遇到！）。

这将产生如图 3-2 所示的屏幕。它并不复杂，但很好地说明了问题。

![](img/491030_2_En_3_Fig2_HTML.jpg)

书签的截图。它有 Etherient 和 Frank 的家，以及它们各自的主页。

图 3-2

我们的第一个 React 应用特写！


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


好了，这到底是怎么回事？！首先，我们有一个在页面加载时调用的函数 `start()`。这个函数使用了 React 提供的最重要的东西之一，即 `React.createElement()` 方法。它的方法签名是：

```
React.createElement(type, {props}, ...children);
```

这个方法会构造一个新的 React 元素，它是 React 应用可视化界面最小的构建块。这些元素是普通的 JavaScript 对象，因此与 DOM 节点相比，创建起来既便宜又快速。React 会负责更新 DOM，使其与虚拟 DOM 中的所有元素匹配（本质上是从这些元素创建真实的 DOM 节点，并将其适当地插入）。

需要注意的是，通常你会使用 React 组件。组件由元素组成；这就是区别。你在这里指定的 `type` 可以是一个标签名（如此处所示），也可以是一个 React 组件类型，或者是一个 React 片段（fragment），它允许你一次创建多个嵌套元素。

在这个 `start()` 函数中，`React.createElement()` 被用来构建一个元素树，所有这些元素都是顶层 `div` 元素的子元素，变量 `topMostComponent` 持有对该 `div` 元素的引用。在第一次调用之后，每次对 `React.createElement()` 的调用都在创建树中其上层元素的子元素。然后，当这棵树构建完成后，执行以下代码：

```
const root = ReactDOM.createRoot(document.getElementById("mainContainer"));
root.render(topMostComponent);
```

这段代码的作用是创建一个根组件，并将其插入到 `mainContainer` div 中。这个根组件是页面上所有其他 React 组件的父组件。然后，`topMostComponent`（实际上是一个组件树）被渲染到这个根组件中。`render()` 方法接收构建好的虚拟 DOM 树，并将其渲染到真实的 DOM 中，瞧，屏幕上就有内容了！

现在，你可能在想“哇，React 太冗长了，写起来真烦人”，嗯，我同意你的看法！然而，你将在下一章中发现，人们通常不会这样编写 React 应用。相反，他们使用一种叫做 JSX 的东西，这使得编写 React 应用变得容易得多。我们将在下一章中深入探讨，但关键是，当你使用 JSX 编写 React 应用时，它在底层会产生与此类似的代码，所以我认为理解 React 最终是如何运作的非常有意义。此外，可能有一些特定的原因让你想用这种方式编写应用，其中之一是当你想要向现有应用添加一些 React 组件时。在这种情况下，你可能不会用 JSX 重写整个应用。你更可能只想在现有页面的某个地方插入一些组件。使用这样的代码，你完全可以做到这一点。

但我在这里略过了一些东西。其中之一是 props，我将在下一节中更详细地介绍，但你可以从下面这行代码开始了解它们的作用：

```
React.createElement("a",
{ href : "https://www.etherient.com" },
"The home page of Etherient"
)
```

不难看出，props 是你向元素（或组件）传递数据的方式。但除此之外还有更多内容，所以我们将在下一节再讨论。

这里你应该意识到的一件事是，我们实际上根本没有处理组件，而嘿，这正是本节的主题！我也说过组件确实是 React 的基础，所以让我们通过稍微重写代码来弥补还没有看到它们的情况，如清单 3-3 所示。

```

Intro To React

function start() {
class Bookmark extends React.Component {
render() {
return (
React.createElement("li", { },
React.createElement("h2", { }, this.props.title),
React.createElement("a", { href : this.props.href }, this.props.description)
)
);
}
}
const topMostComponent =
React.createElement("div", { },
React.createElement("h1", { }, "Bookmarks"),
React.createElement("ul", { },
React.createElement(
Bookmark, { title : "Etherient", href : "https://www.etherient.com", description : "The home page of Etherient" }
),
React.createElement(
Bookmark, { title : "Frank's Site", href : "https://www.zammetti.com", description : "The web home of Frank W. Zammetti" }
)
)
);
const root = ReactDOM.createRoot(document.getElementById("mainContainer"));
root.render(topMostComponent);
}

清单 3-3
终于，他一直在念叨的那些组件出现了！
```

`Bookmark` 类是我们定义标准 React 组件的方式，这就是它继承 `React.Component` 类的原因。React 组件具有你将在本书中看到的几个特性，但最重要的可能是 `render()` 方法。没有它，它就算不上一个真正的组件！`render()` 方法是你的组件*必须*包含的唯一内容，它负责返回以下几项之一：

*   另一个 React 组件
*   一个 React 元素
*   一个由上述两者组成的数组
*   一个片段（fragment）
*   一个 portal（一个更高级的主题，本书不会涉及）
*   一个字符串或数字（这些会在 DOM 中渲染为纯文本节点）
*   一个布尔值或 null（结果是什么*都不*渲染）

在这些选项中，前两个几乎总是你会返回的内容。你可能会认为数组或片段也很常见，但更常见的是返回一个本身带有子元素的单个组件或元素，这同样能达到目的。

你现在也可以看到 props 的另一面，即如何在组件内部使用它们。得益于 React，`this.props` 成员会存在于任何组件上，当你使用组件时，React 会使用你传递给 `React.createElement()` 的第二个参数为你填充它，你可以在组件内部适当地使用 props 中的数据。在这里，它只是将三个 props（`title`、`href` 和 `description`）作为返回元素的一部分进行渲染。

说到使用组件，你可以在 `topMostComponent` 的定义中看到这一点。这次，我们调用 `React.createElement()`，但现在我们将 React 组件的名称作为第一个参数传递给它，React 为我们实例化该组件并将 props 传递给它，然后该组件的 `render()` 方法返回的任何内容都会被插入到树中的那个位置。

希望你能开始看到这种组件化方法的一些好处。现在，你可以避免一堆冗余的 `React.createElement()` 调用，而是将其封装在一个组件中，并在任何需要显示 Bookmark 的地方重用该组件。关于如何分解界面并没有真正的规则；我可以创建一个自定义组件来封装 `<h1>` 元素，并可能称之为 `BookmarkGroup` 组件。任何对你有意义的做法都是答案。

注意

在后面的章节中，我们将讨论一种叫做*函数式组件*的东西。冒着自卖自夸的风险，这是编写 React 组件的另一种方式，它被认为是一种更“现代”的方式，并且通常受到大多数开发者的青睐。当我们讲到那里时，你会看到我在这里说的一些内容不再适用，或者至少以不同的形式出现。但是，这种被称为*基于类的组件*的形式仍然活跃且良好，你仍然可以使用最新版本的 React（至少在我写这本书的时候）来编写它们，事实上，在某些情况下你可能想要甚至*需要*这样做，即使你通常更喜欢函数式组件。但是，就像我说的，我们最终会讲到那里，所以现在先别担心！



## 组件需要信息：Props

正如你在上一节所见，props（properties 的缩写）是将信息传递到组件中的方式。对于之前创建的简单 HTML 元素，props 可以是那些你熟悉的元素属性：链接的 `href` 或 `<h2>` 元素内部的文本（严格来说，文本*并非* `<h2>` 标签本身的属性，它实际上是嵌套在 `<h2>` 内部的一个文本节点，但至少在实践上，两者是等价的）。对于自定义组件，你可以定义它所需的任何 props。对于 `Bookmark` 组件，这些 props 就是 `title`、`href` 和 `description`。

关于 props，需要认识到三个要点。首先，它们总是从父组件向下传递给子组件。对于最顶层的组件，你可以从概念上将 React 本身视为“父组件”。无论如何，信息的来源始终是父组件。那么，作为 prop 值的数据在父组件中可能来自多种地方。它可以是像我们这里处理的示例代码中的字面文本。它可以是父组件内部某个变量的值。它也可以是父组件从其他对象获取的值。但是，从子组件的角度来看，该值始终来自父组件。

其次，props 仅在子组件被创建时传递给子组件。这是一个关键点，因为它与第三点相关，即 props 是不可变的。起初这可能会让你觉得奇怪，因为，我的意思是，这怎么可能呢？！如果我们想根据用户的编辑操作来更改某个 `Bookmark` 组件的 `description`，那该怎么办？显然，如果 props 不能被更改，那将是个问题。

但事实确实如此：一旦设置，props 就无法更改。

其工作方式是，每当组件必须发生更改时，React 会重新渲染 DOM 树的一部分。还记得关于虚拟 DOM 以及 React 如何通过 diff 算法来确定重绘内容的所有内容吗？嗯，在此之上，是你的代码中某些数据需要更改，React 识别到这些更改后，才知道它需要执行那些工作。接下来我们将研究一种叫做 state（状态）的东西，但就 props 而言，其重要性在于，当 state 发生变化时，无论是什么变化，React 都会确定哪些组件需要因此被重新渲染。

实际上不仅仅是重新渲染，而是销毁并从零开始重新创建！这意味着该组件需要再次从其父组件接收 props。如果 state 影响了这些 props——因为请记住，我说过 props 的值可能来自多个地方，而 state 就是其中之一——那么当组件被重新创建时，新的值将被传递给它。通过这种方式，`Bookmark` 的 `description` 可以“改变”，因为实际上，我们最终会得到一个全新的、带有新 `description` 值的 `Bookmark` 组件。

所以，是的，一旦 props 被传递给子组件并且组件随之创建，它们就无法被更改，但这并不妨碍组件被销毁并以全新的 prop 值重新创建，而这正是底层实际发生的事情。如果你仔细想想，这几乎像是在作弊！

## 组件（有时）需要记忆：State

实际上，有两种类型的数据以某种方式控制着组件。你已经看到了其中一种：props。现在让我们看看另一种：state。

你现在知道，props 是只读的，并且在组件的生命周期内不会改变。如果 props 需要改变，那么组件将被销毁并重新创建。如果你认为对于已知会变化的数据，肯定有更高效的处理方式，那么你是对的，这种方式就是 state。对 state 的更改不会导致 React 销毁并重新创建组件，至少不会直接导致。相反，它会只更改虚拟 DOM 树中变化所要求的最小部分，然后导致最小的真实 DOM 变化。当然，有时这仍然可能意味着销毁整个组件，甚至整个组件树，但这完全取决于 state 的变化是否反映在组件 props 的变化上。

让我们看一个具体的例子。基于之前的代码，我们对 `Bookmark` 类做一些修改。现在它将如清单 3-4 所示。

```

Intro To React

function start() {
class Bookmark extends React.Component {
constructor(props) {
super(props);
console.log("Bookmark component created");
this.title = this.props.title;
}
render() {
return (
React.createElement("li", { },
React.createElement("h2", { }, this.title),
React.createElement("a", { href : this.props.href }, this.props.description),
React.createElement("button", {
onClick : () => {
this.title = this.title + "-CHANGED";
this.setState({});
}
}, "Click me")
)
);
}
} /* End Bookmark. */
const topMostComponent =
React.createElement("div", { },
React.createElement("h1", { }, "Bookmarks"),
React.createElement("ul", { },
React.createElement(
Bookmark, { title : "Etherient", href : "https://www.etherient.com", description : "The home page of Etherient" }
),
React.createElement(
Bookmark, { title : "Frank's Site", href : "https://www.zammetti.com", description : "The web home of Frank W. Zammetti" }
)
)
);
const root = ReactDOM.createRoot(document.getElementById("mainContainer"));
root.render(topMostComponent);
} /* End start(). */

清单 3-4
修改后的 Bookmark 类（以及扩展的 React 组件）
```

首先要注意的是我添加的构造函数。使用构造函数有两个原因（否则它是可选的）。第一个原因是，当你尝试这段代码时（你*正在*跟着尝试代码，对吧？！），你会看到当 state 改变时，构造函数在初始两次（树中每个 `Bookmark` 一次）之后不会再次触发，这证明了 state 的改变不会导致组件重新创建。请注意，在 `React.Component` 实例的构造函数中，你必须调用超类的构造函数，并将要传递给构造函数的 props 传递给它。如果你不这样做，你的开发者工具控制台会出现一些讨厌的 JavaScript 错误（别问我是怎么知道的！）。

第二个原因是设置 `title` 作为成员变量的那一行，其初始值取自传入的 props。这个变量成为了这个 `Bookmark` 组件的 state。对于如何在组件内部存储 state，没有硬性规定。许多人选择使用一个单一的 `state` 变量，它是一个包含组件所有 state 的对象，坦白说，我也倾向于这样做。但它也可以像这样只是“裸露的”类成员。无论哪种方式对你有意义，React 都会支持。

现在，在创建 `<h2>` 元素的 `React.createElement()` 调用中，注意那里的变化：它不再像之前那样从 `this.props` 获取值，而是来自 `this.title`。这是关键，你马上就会看到！



末尾新增了一个子元素，即一个 `<button>` HTML 元素。现在，第一个有趣的地方是，`React.createElement()` 的第二个参数（你记得这是要传递给组件的 props）可以包含函数！归根结底，这个参数只是一个对象，其中的内容几乎可以是任何东西，只要它对组件有意义（或者被组件忽略，这也是可能的情况）。这里，因为我们创建的是一个按钮，而按钮通常在点击时会执行某些操作，所以传入了一个 `onClick` 事件处理函数。React 知道如何创建 `<button>` HTML 元素，也知道如何绑定该函数，因此我们得到了一个点击后会执行操作的按钮，正如我们所需要的那样。它点击时执行的“操作”是更改类的 `title` 属性。

现在，如果它只做这些，那么什么都不会发生，至少在屏幕上不会有任何明显的变化。是的，变量的值会改变，但 React 不会知道发生了任何事。你看，React 并不会监控你的状态并主动重新渲染屏幕。不，你必须通知它状态已经改变，而这正是 `setState()` 方法的用途。这个方法由基础的 `React.Component` 类提供，我们的自定义组件类 `Bookmark` 继承了该类。它通知 React，这个组件及其子组件可能需要重新渲染（React 会做出最终决定）。

传递给 `setState()` 的参数有两种可能：要么是一个函数，要么是一个对象。如果是一个函数，那么它被称为*更新器函数*。这个函数接收两个参数：对象的当前状态及其 props。然后，该函数必须返回一个对象，该对象将成为组件的新状态。理解这一点很重要：这个函数*不能*修改传入的状态对象！相反，它必须创建一个新对象并返回它。如果你更改了传入的状态对象，那么什么都不会发生（除非你返回同一个对象，但这是代码异味，有时会导致真正棘手的问题，所以不要这样做）。

另一种选择，也是我在示例中所做的，是向 `setState()` 传递一个对象，本例中是一个空对象。这样做会使 React 将该对象与组件的当前状态进行浅合并。在这种情况下，由于我已经更改了状态变量，这意味着合并后的对象包含了新值，因此返回的是一个有效的新状态对象。

注意

一般来说，始终使用更新器函数可能更好。虽然这需要你编写更多代码并付出更多努力，但它往往更安全。对于像这样简单的例子，这几乎无关紧要，但作为一条规则，我建议始终这样做。而且，这绝对更符合函数式编程的方法，而函数式编程是当今流行的范式，所以至少，这样你就能和酷孩子们打成一片了！而且，当我们稍后在这本书中真正讨论函数式组件时，你会发现你几乎别无选择——但那时，React 实际上会帮你解决问题！不过，再次强调，现在先别担心这个，只是稍微吊吊你的胃口。

关于 `setState()`，需要理解的一个关键点是，它更像是一个请求，而不是一个命令。我的意思是，React 会将 `setState()` 调用及其产生的工作排入队列，并可能批量处理多个请求以优化 DOM 更新。所以，你并不是在告诉 React *立刻*更新组件；你是在请求它在未来的某个时间点这样做。当然，我们说的不是几小时、几分钟甚至几秒后，但更改不一定会立即发生。换句话说，它是异步的，因此，你还可以向 `setState()` 传递第二个参数，即一个回调函数。这个函数会在更新发生后被调用。在如此简单的例子中，这个回调机制并不相关，但你可能在某些时候确实需要它，比如当你需要触发某个操作，但必须等到屏幕更新之后。

在 React 的世界里，关于状态的内容远不止这些（如果你听说过 Redux 这个词，那就是其中一种：它是另一种更全局地处理状态的方式，但这是我不会在本书中涉及的主题）。但是，在基础和根本的层面上，这就是状态的全部意义所在，你完全可以仅使用本节学到的内容来处理 React 应用中的状态。

注意

另一个术语要点：正如你所见，并非所有组件都有状态。这些组件显然被称为*无状态*组件。任何有状态的组件，同样显而易见地，被称为*有状态*组件。



## 让它们更美观：样式

最后我想谈谈 React 应用中的样式问题。

归根结底，在使用 React 构建应用时，我们仍然是在处理 HTML、JavaScript 和 CSS。组件最终都会被渲染成这些元素的某种组合。因此，如果我们愿意，可以直接操作。例如，如果我们想将 `Bookmark` 标题的颜色改为红色，可以这样添加到页面中：

```
h2 {
color : red;
}

```

这样就能实现效果。当然，我们也可以像处理普通 CSS 一样，将其放入单独的 `.css` 文件中，再导入到文档中。

另一种方法是在组件代码中显式指定要使用的 CSS 类名。那么，让我们稍微修改一下样式定义：

```
.bookmarkTitle {
color : red;
}

```

现在，在我们的 `Bookmark` 代码中，调用 `React.createElement()` 来创建标题的 `<h2>` 元素时，让我们使用这个样式：

```
React.createElement("h2", { className : "bookmarkTitle" }, this.title)
```

由于 `class` 是 JavaScript 中的保留字，React 要求我们改用 `className`。但这同样会应用该样式。

你也可以将样式内联定义在元素中，像这样：

```
React.createElement("h2", { style : { color : "red" } }, this.title)
```

`style` 属性必须是一个将 CSS 属性映射到值的对象。这种方法很重要，因为它引出了 **CSS-in-JS** 的概念。如果你留意到，实际上你是在 JavaScript 中定义 CSS。此外，你完全可以将定义 `<h2>` 元素样式的对象从 `React.createElement()` 调用中提取出来，并独立定义：

```
const bookmarkTitle = { color : "red" }
```

然后只需这样写：

```
React.createElement("h2", { style : this.bookmarkTitle }, this.title)
```

你可以将整个应用的所有样式对象放在一个单独的 `styles.js` 文件中，从某种意义上说，你就开始走上了跳过 CSS，全部用 JavaScript 实现的道路。当然，你显然仍然在处理 CSS，但可以说方式更加灵活。

然而，组件应该是自包含的实体，还记得吗？既然如此，难道不应该也包括它们的样式吗？但是，将样式与布局代码至少在一定程度上分开，不是更好的代码结构吗？大多数人认为是这样。综合以上所有因素，你最终可能会得到类似清单 3-5 所示的结果。

```

React 入门

function start() {
class Bookmark extends React.Component {
constructor(props) {
super(props);
console.log("Bookmark 组件已创建");
}
title = this.props.title;
titleStyle = { color : "red" }
render() {
return (
React.createElement("li", { },
React.createElement("h2", { style : this.titleStyle }, this.title),
React.createElement("a", { href : this.props.href }, this.props.description),
React.createElement("button", {
onClick : () => {
this.title = this.title + "-已更改";
this.setState({});
}
}, "点击我")
)
);
}
}
const topMostComponent =
React.createElement("div", { },
React.createElement("h1", { }, "书签"),
React.createElement("ul", { },
React.createElement(
Bookmark, { title : "Etherient", href : "https://www.etherient.com", description : "Etherient 的主页" }
),
React.createElement(
Bookmark, { title : "Frank 的网站", href : "https://www.zammetti.com", description : "Frank W. Zammetti 的网络家园" }
)
)
);
const root = ReactDOM.createRoot(document.getElementById("mainContainer"));
root.render(topMostComponent);
}

清单 3-5
Bookmark 组件，现在样式更丰富了
```

现在，`Bookmark` 组件的样式定义在 `Bookmark` 类内部，实现了封装，但在类内部，样式信息与 `render()` 方法中生成布局的代码是分离的。这可以说是编写组件代码的一种更清晰的方式。

无论你选择哪种方法，只要满足你的需求，底线是 React 提供了多种方式来为你的组件（以及你的用户界面）设置样式。

## 归根结底，为什么选择 React？

这一切都很好，但它并没有回答一个根本问题：为什么会有人想用 React？

我认为，至少在我看来，React 的几个关键优势如下：

*   **简单性** – 正如你所见，React 归结为四个基本支柱：组件、属性、状态和样式。在基础层面上，它并不复杂。如你所见，上手并不难，而且它不像其他一些框架那样有很多复杂的包袱（当然，反过来说，所有这些复杂性也提供了额外的能力，最终这需要你作为开发者做出判断）。

*   **不固执己见，易于集成到现有项目中** – 如果你愿意，可以逐步将 React 添加到现有项目中，这在很大程度上要归功于 React 不像其他选项那样强加给你一个僵化的应用架构。与简单性的论点类似，这也有一个缺点：使用 React 比使用像 Angular 这样的东西更容易搞砸，*正是*因为缺乏那种固执己见的思维方式。

*   **一点运气！** – React 开始流行起来的时候，恰逢另一件事发生：谷歌的 Angular 框架（另一个流行的前端开发工具）从版本 1 跳到了版本 2。这对 Angular 用户来说是一个重大事件，因为版本变更不向后兼容，坦率地说，给很多人带来了很多麻烦。其中许多人开始寻找一个更直接、似乎不太可能重蹈覆辙的选项，而 React 正是在那个时候开始站稳脚跟。因此，谷歌和 Angular 的失误间接地帮助了 React。

*   **后盾** – 如今很多人对 Facebook 感觉不太好，但你不能否认它是一家大公司，当一个开发工具有了强大的企业后盾时，它往往会成为技术人员在工作中推荐的“安全”选择。React 从一开始就拥有这个优势。

## 总结

在本章中，你迈出了进入 React 世界的第一步。我们简要回顾了它的起源、诞生原因以及负责人。我们讨论了一些它提供的功能、这些功能的价值以及它为何如此受欢迎。然后，你看到了一些基本的 React 代码，并熟悉了 React 的四大支柱：组件、属性、状态和样式。

在下一章中，我们将介绍一些更高级的 React 概念，并更深入地探讨 React 作为应用开发工具能为我们提供什么。

