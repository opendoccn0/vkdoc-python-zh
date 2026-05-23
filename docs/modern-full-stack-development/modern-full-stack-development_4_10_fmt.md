# 14. 喂饱你的脸：Fooderator 客户端

既然我们已经拥有一个随时待命、能够处理客户端请求的服务器和 REST API，我想是时候构建客户端了，对吧？在本章中，我们将构建 Fooderator 客户端，在此过程中，你将更深入地学习 React，包括一些“较新”的实现方式，以及两个可在项目中使用的库，同时巩固之前所学知识，创建一个用于管理食谱、菜单和购物清单的完整功能应用。

不过，在真正深入 Fooderator 代码之前，我需要简要介绍几个主题，以及我们将使用的一些新东西，以免你毫无准备！

## 新的组件库

在这个项目中，我们将暂时搁置 MUI，改用另一个组件库：Ant Design。Ant Design（[`https://ant.design`](https://ant.design)）是 React 开发者中另一个流行的选择，因为它提供了大量组件，所有组件都采用一致且令人愉悦的设计语言。事实上，AntD（后续我将这样简称）网站标题颇具幽默自嘲精神地自称“世界第二受欢迎的 React UI 框架”。从开发者角度看，我也发现其 API 非常逻辑清晰且一致，使用体验令人愉悦。

在图 14-1 中，你可以看到 AntD 提供的一些布局、导航和通用组件。

![](img/491030_2_En_14_Fig1_HTML.png)

图 14-1 AntD 提供的一些通用和导航组件

AntD 还包含丰富的数据输入组件，如图 14-2 所示。

![](img/491030_2_En_14_Fig2_HTML.png)

图 14-2 AntD 数据输入组件

当然，仅有数据输入组件而没有数据展示和可视化组件怎么行？AntD 同样提供了这些，如图 14-3 所示。

![](img/491030_2_En_14_Fig3_HTML.png)

图 14-3 AntD 的数据展示组件

最后，AntD 提供了多种向用户反馈信息的组件，以及一些“其他”组件，如图 14-4 所示。

![](img/491030_2_En_14_Fig4_HTML.png)

图 14-4 反馈组件及一些其他组件

AntD 是免费的，不过他们也提供付费版本，增加了若干“专业版”组件，这些是此处部分组件的增强版。

我非常喜欢 AntD 的一点是其逻辑性和一致性。例如，页面上需要一个按钮？只需：

```
import { Button } from "antd";
...后续在组件代码中...
<Button>点击我</Button>
```

再简单不过了，对吧？而且非常直观，这意味着查阅文档的时间更少。再举一个例子，如果需要只接受指定范围内数字的文本字段？也很简单：

```
import { InputNumber } from "antd";
...后续在组件代码中...
<InputNumber min={1} max={10} />
```

看到了吗？对于给定的组件，你几乎可以猜出正确的属性以及所需的导入；大多数时候都没什么神秘感。

AntD 还直接提供了暗色主题，只需导入一个样式表即可。事实上，Fooderator 将采用暗色主题构建，就是为了演示这一点。

AntD 有很多值得喜欢和探索的地方。Fooderator 可能会用到十几个左右的组件，这应该能让你对它有个不错的了解。不过，你还需要花些时间在 AntD 官网上查看示例和文档。文档尤其展示了每个组件的大量示例，并附有完整源代码，因此当你需要弄清楚如何实现某个功能时，它是一个极好的资源。我不会建议你选择 MUI 还是 AntD，或者反过来，这是你自己要做出的选择。但我认为拥有另一个优秀的选择是一件**非常好的事情**^(tm)，这也是我为 Fooderator 选择 AntD 的原因。

## 钩子、线和坠子：使用函数式组件的 React Hooks

几章之前，我简要地提到了函数式组件的概念。当本书第一版编写时，函数式组件还相当新，所以我主要选择不使用它们，而是使用基于类的组件。自那时起，函数式组件已经主导了 React 领域。你仍然可以使用基于类的组件，但如今大多数开发者都走函数式组件的路线。不过，你会记得我提到过函数式组件的一些局限性，即关于生命周期事件和状态。我还提到解决这个问题的办法叫做钩子。好了，是时候深入探讨一下了！

钩子是在 React 16.8 版本中引入的，而函数式组件则是在此之前的几个版本中引入的。函数式组件相比基于类的组件有几个优点：

*   它们避免了在组件之间复用带有状态的逻辑时的一些困难（比如使用渲染属性时出现的“包装器地狱”）。
*   它们通过避免“生命周期意大利面条式代码”，使复杂组件更容易理解。
*   大多数开发者只是觉得基于类的组件更难阅读，而且工具对其进行优化也稍微困难一些。

其中一些观点可能值得商榷，但最终，大多数人倾向于同意，最重要的是 React 团队也同意，因此函数式组件迅速流行起来。

钩子之所以被添加，是因为某些事情，最重要的是状态和生命周期事件，没有它们就无法在函数式组件中实现。没有钩子，根本没办法做到。但钩子也无可争议地让代码更容易阅读。这是一个经典的例子：

```
import React, { Component } from "react";
export default class Counter extends Component {
  constructor(inProps) {
    super(inProps);
    this.state = {
      count : 0
    };
  }
  render() {
    const myState: any = this.state;
    return (
      <div>
        <button onClick={ () => this.setState({ count : myState.count + 1 }) }>增加计数</button>
        <p>按钮已被按下 { myState.count } 次</p>
      </div>
    )
  }
}
```

这当然不难理解。但是，将其与函数式版本进行比较：

```
import React, { useState } from "react";
export default () => {
  const [ count, setCount ] = useState(0);
  return (
    <div>
      <button onClick={ () => setCount(count + 1)}>增加计数</button>
      <p>按钮已被按下: { count } 次。</p>
    </div>
  )
}
```

它确实更短了，不是吗？但更重要的是，大多数人发现它更容易阅读和理解。而这正是由那个 `useState` 东西实现的，它恰好就是一个钩子！如果你觉得它看起来像一个函数，给自己加一分，因为它确实就是！钩子只是函数而已！

### useState 钩子

正如你刚刚在函数式组件示例中看到的，`useState` 钩子是 React 提供的两个最常用的钩子之一，顾名思义，它允许你向函数式组件添加状态。当你调用它时，你会返回一个数组，其中第一个元素是一个变量，用于访问某些状态信息的当前值，第二个参数是一个用于更改该值的函数。状态的初始值被传递给 `useState` 钩子函数，它可以是任何你喜欢的东西：一个数字、一个字符串，或者一个包含一大堆东西的对象。在这个例子中，它只是一个数字。因此，处理这个返回数组的典型方法是将其解构为两个变量，在这个例子中是 `count` 和 `setCount`（尽管你可以随意命名它们）。然后，你可以在函数式代码中的任何地方使用这些变量，就像你在按钮的 `onClick` 处理程序中看到的那样。

最棒的是，你可以在一个组件中拥有任意多个 `useState` 钩子调用！所以，如果你有几十个状态值要处理，你可能会决定将它们组织成两到三个对象。然后你可以调用 `useState` 两到三次，每个对象一次，然后你可以根据需要对它们进行单独操作，因为每次调用都会返回不同的变量和设置函数。

而且，真的，关于 `useState` 钩子，以及实际上一般的钩子，基本上就是这些了。但是，在结束本节之前，我们还需要讨论 React 提供的另一个重要的钩子。

### useEffect 钩子

在之前的两个项目中，你看到了当组件挂载时，我们需要如何调用服务器来获取一些数据。这种需求在使用函数式组件时并不会消失，但我们不能从函数式组件中使用 `componentDidMount`，因为它是基于类组件范式中的生命周期事件。为了满足使用函数式组件时的这些需求，React 现在提供了 `useEffect` 钩子。

React 开发者认为这些事情是“副作用”，或简称为“效果”，因为它们会影响其他组件，并且不能在函数式组件的渲染过程中完成。因此，他们想出了 `useEffect`，它告诉 React 在将更改刷新到 DOM 之后（这实际上意味着当组件挂载或重新渲染时）执行一些代码——你的效果函数。

与 `useState` 一样，你可以在代码中拥有多个 `useEffect` 函数，每个函数都会在初始组件渲染之后以及任何和所有重新渲染之后执行。这有效地允许你钩入 React 组件生命周期，而无需使用像 `componentDidMount` 这样的旧生命周期事件处理程序。当我们在 Fooderator 代码中看到 `useEffect` 的使用时，我会再谈一些与之相关的事情，但这些是你需要了解的基础知识。

# 其他钩子

正如我在开头提到的，使用钩子的好处之一是能够更轻松地共享逻辑。请记住，它们毕竟只是函数，你完全可以编写自己的钩子。然后你可以在组件中使用自定义钩子，从而在组件之间共享逻辑。当然，这并不意味着以前做不到这些，但钩子让整个过程更优雅一些。

需要注意的是，钩子不会阻止浏览器更新屏幕，因此完全使用钩子编写的 React 应用通常比不使用钩子的应用性能更好、响应更迅速。同样需要注意的是，与 React 中的大多数事物一样，钩子函数是“调度”执行的，这意味着它们可能并非总是`在你认为的时刻执行。这通常无关紧要，大多数情况下事情会按预期进行，但偶尔也会给你带来麻烦，所以最好牢记这一点。不过，如果真会出现问题，`useEffect`遇到这种情况的频率远高于其他钩子。

第三方库也倾向于添加你的应用可以使用的钩子，一个合适的例子是我们将在 Fooderator 中使用的另一个新库：Hookstate。

# （新）状态管理：Hookstate

在前两个应用中，状态处理的方式……有点奇怪……但这是有原因的。

你可能还记得，我们每个应用中都有一个`state.ts`文件，其中包含一个`createState()`函数。该函数返回一个对象，该对象包含了我们所有的状态，以及用于修改状态的函数。这是管理*全局*状态的一种方式，而这正是我们所需要的：在多个组件之间共享的状态。

React 新手开发者通常首先找到的替代方案是，将状态放在作为所有其他组件父级的组件中，然后通过组件树将该状态作为 prop 向下传递。这被称为*属性逐级传递*，在较小的应用中，它可以正常工作。但用不了多久，它就会变得一团糟。如果组件树中向下第十层的组件需要该状态，而它和拥有状态的顶层父组件之间的八个组件并不需要，那么这八个组件仍然需要向下传递状态 prop。可以想象，在大型应用中，这会变得非常混乱。

这就是为什么我在那两个应用中采用那种方式处理状态：它避免了属性逐级传递，并为我们提供了一个集中化的对象来存放所有状态。但是，虽然这避免了属性逐级传递的问题，在这方面更好，但自己这样处理状态有点奇怪。这通常是第三方库登场的地方，因为 React 本身并没有提供一个开箱即用的全局状态机制（现在有一种叫做`context`的东西，*可以*以这种方式使用，但它通常不是最佳方法，因此本书不会介绍它）。你会经常听到 Redux 这个名字，在很长一段时间里，它可能是 React 中最流行的状态管理库。还有其他一些库存在，但我这里要介绍的是一个叫做 Hookstate 的库。

我实际上觉得 Hookstate 网站（`hookstate.js.org`）对其的描述用一句话就完美地概括了：

*最直接、可扩展且极其快速的状态管理，基于 React 状态钩子。*

或者，换句话说：它是 React 自身`useState`钩子的增强版。

顾名思义，它完全基于钩子。然而，它实际上仍然可以用于基于类的组件——甚至用于非 React 代码！——但主要目的是用于函数式 React 组件。它可以提供组件级状态，以及跨多个组件共享的全局级状态。要创建一个全局状态，你只需要这样做：

```
import { createState } from "@hookstate/core";
const gs = createState(0);
export gs as globalState;
```

将该代码放在组件外部，比如放在入口 TypeScript 文件的顶部，你就拥有了一个可以在任何你想要的组件中使用的状态（当然，你还需要将`globalState`导入到任何需要它的源文件中），甚至可以在不在组件内部的代码中使用，无论是否是函数式组件。与 React 自身的`useState`钩子一样，你可以使用任何你喜欢的原始值或对象来创建 Hookstate 状态，并且可以有多个状态对象。

在你的函数式组件内部，你可以像这样访问状态：

```
const state = useState(globalState);
```

就是这样！从那时起，在你的组件代码中，只需引用`state`，你就可以开始大展身手了！

要修改状态，Hookstate 提供了几个函数，但最简单的是这样：

```
state.set(1);
```

对于像这样的原始数字类型，你只需要这样做。如果你有像对象中那样的嵌套值，情况会稍微复杂一些，但也不会复杂太多，稍后你会在 Fooderator 代码中看到。

如果你只需要局部状态，你可以简单地在组件中调用`useState()`，并传入初始值。而且，你可以在单个组件中同时拥有全局状态和局部状态，没问题。你甚至可以在一个组件中同时使用 React 原生的`useState`钩子来获得 React 提供的局部状态，以及 Hookstate 的局部状态（如果你愿意，还可以加上 Hookstate 的全局状态）。我建议对于局部状态，最好选择其中一种，但关键是你可以*根据情况混合搭配*。

请注意，如果你尝试在同一个源文件中同时从 React 和 Hookstate 导入`useState`，你需要为其中一个设置别名，以避免冲突。

正如我所说，当我们进入 Fooderator 代码时，你会看到更多关于 Hookstate 的内容，但实际上并没有太多可看的，它就是这么简单！在最终进入 Fooderator 代码之前，我还需要再做一些基础铺垫，那就是关于一个叫做 React Router 的东西。

# 使用 React Router 规划路线

当你编写一个单页应用（SPA）时，它显然只是一个页面。这个页面的内容会随着事件的发生而变化，但它仍然只是一个页面。对于许多用例来说，这是一个很好的范式，但并非总是如此。有时，你可能希望采用更接近传统基于页面的网站的方式。有几种方法可以实现这一点，但一个流行的选择是使用路由器，而 React Router 就是这样一个路由器。

一般来说，路由器是一种在页面之间导航的方式，这里的“页面”指的是顶级 React 组件。正如你所记得的，每个 React 应用都有一个顶级组件，它是所有其他组件的父级。通常，React 应用中发生的一切，尤其是在单页应用中，都发生在这个父组件内部。

但是，当你在设计应用时，意识到实际上有几个不同的页面或视图（你可以这样称呼它们）时，会发生什么呢？例如，考虑一个留言论坛。有消息列表，然后是消息视图，你可以在其中看到消息的所有回复，然后可能还有一个管理视图，你可以在其中删除消息等。虽然它们不*必须*是独立的，但将它们做成三个独立的页面可能是有意义的，这意味着三个独立的顶级 React 组件及其下的组件树。但是，当 React 应用启动时，你只能向页面渲染一个组件，那么你该如何做到这一点呢？

路由器可以为你处理这个问题，而 React Router 是该理念最流行的实现之一。

一旦你设置好路由器，就可以像在普通的旧式 Web 应用中一样创建链接。点击链接时，浏览器的地址会更改到一个新路由，而路由对应某个 React 组件。然后，该组件会重新渲染整个页面，就像它第一次加载一样。

这样做的好处是可以维护浏览器历史记录，并且你可以使用与普通应用相同的所有功能，比如查询字符串参数。就你的浏览器而言，你是在各个独立的 HTML 页面之间导航，但在代码层面，它仍然是 React 组件。你还可以以编程方式在路由之间移动，正如你将在 Fooderator 中看到的那样。

我认为，关于如何使用 React Router 的细节在具体上下文中会更有意义，所以当我们查看 Fooderator 代码时，我会深入介绍这些细节。而且，我们几乎就要看到那段代码了，但首先，了解一下我们正在构建的内容（至少是部分内容）可能会有所帮助，对吧？我们开始吧！

# 首次了解 Fooderator

Fooderator 分为四个基本屏幕：主菜单、食谱列表（以及编辑或添加食谱的对话框）、菜单列表和购物清单屏幕。在图 14-5 中，你将首次看到 Fooderator，即主菜单。

![](img/491030_2_En_14_Fig5_HTML.jpg)

Fooderator 客户端网页的截图。它包含 3 个带有图片的组件，包括食谱书、菜单卡和购物清单。

图 14-5
Fooderator 主菜单

点击这三张图片中的每一张，都会带你进入其他屏幕之一。例如，在图 14-6 中，你可以看到食谱列表屏幕。

![](img/491030_2_En_14_Fig6_HTML.png)

食谱主页的截图。该页面列出了带有评分的食谱，并提供了编辑和添加食谱的选项卡。

图 14-6
食谱列表屏幕

这里有几件事需要注意。首先，在左上角有一个箭头，点击它会带你回到主菜单（并且会显示目标名称）。旁边是你当前所在屏幕的名称。这种范式在其他屏幕上也适用。下面是一个食谱列表，我将其样式设计得有点/某种程度上/可能像索引卡上的食谱。当你看到每张卡片上呈现的数据时，你可以开始了解客户端如何与服务器端代码相关联。食谱可以被编辑（更新），并且可以通过底部的按钮添加新食谱，两者都会打开同一个对话框，只是在添加新食谱时对话框是空的。当我们讨论其代码时，我会向你展示那个对话框。作为一个列表，你当然可以滚动以查看更多食谱。最后，如前所述，这个应用使用了深色主题，只是为了与众不同！

菜单屏幕看起来与这个没有太大不同，因为它只是另一个数据元素列表。购物清单屏幕也类似，尽管每个屏幕都使用了 AntD 的不同组件，所以它们看起来确实有些不同。与食谱编辑对话框一样，你将在稍后几节中看到这些屏幕的代码。

在此之前，让我们讨论一些基本设置和 Fooderator 应用的总体结构。

此时，我假设你已经下载了本书的代码。完成后，你需要进入`fooderator/client/src`目录，执行命令`npm install`以从云端拉取所有依赖项，然后执行命令`npm run build-prod`来构建代码包和`index.xhtml`文件（稍后会讨论这个文件，因为在你运行这些命令之前它不存在）。完成后，按照上一章所述启动服务器，然后确保 Fooderator 可以通过`http://127.0.0.1/static/index.xhtml`访问。

# 设置基础

从上一章可知，项目的基础结构基于 Django。但是，客户端如何融入该结构呢？在上一章末尾，我提到 Django 默认设置为提供静态内容。我们只需在项目下的一个应用中添加一个`static`目录，对于 Fooderator 来说，这位于你已在上一章创建的新`client`项目下。但是，代码最初是如何进入那个`static`目录的呢？这就是我们现在必须做的部分，因为作为一个 React 应用，我们知道我们需要（或者至少*想要*）Webpack，并且由于我们是用 TypeScript 编写应用，因此会涉及一个构建步骤。这些都不会改变，因为我们现在是用 Django 来提供代码。

## 客户端应用目录结构

因此，我们要做的是在客户端目录下添加另一个名为`src`的目录。这将是客户端的源代码目录，还将包含我们知道需要的`package.json`文件、安装依赖项时会出现的`node_modules`目录、用于 TypeScript 配置的`tsconfig.json`文件以及用于 Webpack 配置的`webpack.config.js`文件。换句话说，这个`src`目录与前两个应用没有太大区别。主要区别在于，当我们构建代码时，结果将放在`fooderator/client/static`目录中，以便 Django 可以将我们的客户端提供给浏览器。这一切都是通过执行典型的`npm init`命令创建的（因为请记住，在构建客户端时，它位于 Django 应用下这一事实实际上并不影响，它只是像我们之前构建过的那样一个 React 应用）。

当然，我们仍然需要一个存放实际源代码的地方，这个位置将是`src`目录下的另一个名为`src`的目录。我知道这有点令人困惑，但我认为当你看到图 14-7（它展示了完整的目录结构）时，就会更清楚了。在这个内部的`src`目录下，是我们的`index.html`文件，一切由此开始；然后我们有一个`code`目录，所有实际的应用程序代码都存放在这里。

![](img/491030_2_En_14_Fig7_HTML.jpg)

客户端项目文件夹结构的截图。它在 `pycache`、`node modules` 和 `static` 等标题下提供了多个选项。

图 14-7
客户端项目的目录结构

在`code`目录内，你可以找到`main.tsx`文件，它是主要的入口点，并提供了作为所有其他组件父级的顶层组件；以及包含应用程序全局状态的`globalState.ts`文件。当然，我们会逐一查看这些文件。再往下是一个`components`目录，我们所有的独立组件都存放在这里，并进一步细分为与三个主菜单图像相对应的屏幕（以及`App.tsx`，它本身就是主菜单，因为它也是一个屏幕）。

## package.json

初始化项目后，就该添加我们需要的脚本到`package.json`中，当然还有所需的任何依赖项。由于这里的内容与前两个项目非常相似，我将只展示不同之处（不包括像`name`和`description`属性这样显而易见的内容）：

```
"scripts": {
"dev": "webpack watch --mode development ",
"build-prod": "webpack --mode production"
},
...
"dependencies": {
"@hookstate/core": "4.0.0-rc11",
"antd": "4.21.4",
"react-router-dom": "6.3.0"
}
}
```

就依赖项而言，Hookstate、AntD 和 React Router 是我们需要的新库；其他一切保持不变。
至于脚本，我们需要两个。第一个是`dev`，用于开发。在开发过程中，你需要启动 Django 项目（`manage.py runserver`），同时执行这里的`dev`脚本，该脚本将负责构建客户端代码并将其放入`/static`目录，然后监视更改。这样，你就可以在编写代码时获得实时反馈（但请注意，页面不会在更改时自动刷新）。对于生产构建，我们有一个单独的`build-prod`脚本，以便在一切就绪、开发完成后，我们可以生成经过适当压缩和优化的客户端代码。

## 一些小的 Webpack 更改

这个项目的`webpack.config.js`文件与前两章也几乎相同。实际上只有一个重要的变化：

```
output: {
path : path.resolve("../", "static"),
clean : false
}
```

这是为了确保构建的输出进入`static`目录，该目录位于外部`src`目录的上一级，因此使用了`../`。
将`clean`设置为`false`也很重要，这样 Webpack 就不会在每次构建时清空`static`文件夹。这是因为主菜单的图像就在那里，如果不这样做，它们就会被删除，我们的菜单就无法工作了！另一种方法是将这些图像放在`src/src`目录中，可能放在一个`img`目录下，然后添加一个步骤，让 Webpack 在代码构建后将其复制进去。不过，我决定保持简单，因此采用了这个设置。

## 进入正题：index.xhtml 和 main.tsx

现在，我们终于可以开始探索 Fooderator 的实际代码了，从构成整个项目基础的两个小文件开始。
我已经从这个项目的所有代码中移除了所有的日志语句和注释，并对其进行了精简，以便在页面中尽可能保持简洁，但与你从 GitHub 仓库中获取的内容没有实质性变化。不过有一点需要注意：每个源文件的末尾都有一个`console.log()`语句。这是我个人喜欢做的一件事，因为这样我就可以在浏览器开发者工具中快速浏览，看到每个文件都已加载。你可能也想养成这个习惯，因为如果某些东西不能正常工作，它有时可以省去很多挠头苦思的时间。

### index.xhtml

如你所知，你需要某种主 HTML 页面来启动一切，而`index.xhtml`就是那个页面。但是，为了节省一点篇幅，我不打算展示它，因为你会发现它——除了标题之外——与前两个项目中的相同文件完全一致。那么，让我们继续讨论更有趣的事情，好吗？

### main.tsx

`main.tsx`文件是我们应用程序代码的主要入口点，它渲染顶层组件。和往常一样，我们首先有一些导入语句：

```
import "normalize.css";
import "antd/dist/antd.dark.css";
import React from "react";
import { createRoot, Root } from "react-dom/client";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import App from "./components/App";
import Menu from "./components/menu/Menu";
import Recipes from "./components/recipes/Recipes";
import ShoppingList from "./components/shoppingList/ShoppingList";
```

`Normalize`再次被用作 CSS 重置，以确保跨浏览器的一致性。接下来，导入了 AntD 样式表，这里使用的是暗色主题。之后，进行了基本的 React 导入，然后是一些与 React Router 相关的导入，我们稍后再看。最后，当然，我们需要自己的应用程序代码，否则我们无法进行下去，因此导入了四个组件，它们对应于主菜单图像所指向的三个屏幕——以及 App 组件中的主菜单本身。

接下来，我们像之前看到的那样创建根元素：

```
const baseComponent: Root = createRoot(document.getElementById("mainContainer"));
```

现在，我们可以渲染基础组件了，而 React Router 也由此开始发挥作用。

```
baseComponent.render(

} />
} />
} />
} />

);
```

这一切都始于 `BrowserRouter` 组件。其他所有组件都必须作为它的子组件，否则 React Router 将无法正常工作。在该组件内部，我们需要定义应用中的各种路由，对于 Fooderator 来说，这意味着定义四个主屏幕。这些内容都放在一个 `Routes` 组件中，然后每个路由对应一个独立的 `Route` 组件。每个 `Route` 组件都需要我们指定应为其渲染的组件的路径。

你可能会觉得第一个路由（即我们的主菜单）使用这样的路径是合理的。至少，我认为 `/static/` 这部分是合理的：毕竟，构建后我们所有的代码都在那里。不过，`index.xhtml` 这部分可能看起来有点奇怪。但仔细想想，这确实是我们应用会使用的第一个 URL；从浏览器的角度来看，这是应用的入口点。请记住，React Router 是与原生浏览器 URL 和历史机制协同工作的，所以我们必须从这个角度来思考。

那么，其他三个路由呢？它们看起来有点奇怪——路径中包含 `index.xhtml`，不是吗？其实不然。如果你考虑一下通过 HTTP 访问的 Web 上任何资源的路径，该路径都会包含域名与目标资源之间的所有中间节点。在这种情况下，从某种意义上说，这个路径是人为的，因为 React Router 实际上是在为浏览器进行导航。正因为如此，由于主入口点是 `index.xhtml`，它实际上成为了任何 URL 的基础位置——你可以把它想象成网站 URL 中的域名。因此，任何资源路径都必须相对于这个起始点，所以，可以这么说，要进入食谱屏幕，路径从 `static` 开始，然后*经过* `index.xhtml`，最终到达 `recipes`，从而形成完整的路径。

最后，`Route` 组件的 `element` 属性字面意思就是当导航到该路由时要渲染的 React 组件。

定义了这些路由之后，我们就可以开始构建主菜单并使用它们了。但在那之前，我们先来看看全局状态相关的内容，因为很多功能都依赖于它！

## 状态之事物：globalState.ts

`globalState.ts` 文件，顾名思义，就是借助 Hookstate 构建全局状态的地方。任何其他需要全局状态的地方都会导入此文件。它首先导入 Hookstate 本身：

```
import { createState } from "@hookstate/core";
```

`createState()` 函数就是我们所需 Hookstate 的全部内容，但在使用它之前，鉴于我们这里使用的是 TypeScript，我们需要创建一些接口。第一个接口用于表示一个食谱：

```
export interface IRecipe {
  id?: number,
  name: string,
  description: string,
  rating: number,
  serves: number,
  ingredient_set: Array<IIngredient>
}
```

你应该很快就能认出这与上一章构建的 Recipe 模型类相匹配。唯一需要注意的是 `id` 字段必须是可选的，因为在创建食谱时，在服务器保存食谱并返回包含生成的 id 之前，我们在客户端不会有这个值。

接下来是食材的接口，你会注意到它已经在 `IRecipe` 接口中被引用了（这里的顺序无关紧要）：

```
export interface IIngredient {
  id?: number,
  name: string,
  amount: number,
  amount_unit: string,
  recipe_id?: number
}
```

同样，它与 `Ingredient` 模型类匹配，并且 `id` 字段也必须是可选的。此外，`recipe_id` 字段也必须是可选的，原因基本相同。在这两种情况下，我们都希望让服务器在创建对象时始终生成 ID。从某种意义上说，ID 是为服务器端设计的；只有在执行更新或删除操作时，它们才会真正“渗透”到客户端代码中，因为我们必须告诉服务器代码要删除哪个 ID。

接下来是菜单项的相当简单的接口：

```
export interface IMenuItem {
  id?: number,
  recipe: number
}
```

请记住，菜单项除了引用哪个食谱（以及它自己的 `id`）之外，不携带任何其他信息，所以这些就是我们需要的唯一字段。

最后一个接口描述了一个对象，它本身就是我们的全局状态：

```
export interface IGlobalState {
  initialLoadComplete: boolean,
  recipes: Array<IRecipe>,
  menuItems: Array<IMenuItem>
}
```

现在你明白为什么我们必须定义所有其他接口了：我们在这里需要它们！`initialLoadComplete` 属性将用于指示我们是否已从服务器加载了客户端启动时所需的所有数据（稍后会详细介绍）。`recipes` 和 `menuItems` 分别是类型为 `IRecipe` 和 `IMenuItem` 的对象数组。请注意，我们不存储任何与购物清单相关的信息，因为它是即时生成的，所以我们不需要存储。但是，我们确实希望在客户端启动时存储所有食谱和菜单项，这样我们就不必在用户操作时不断检索这些数据；我们只需要在需要时（在客户端和服务器端）应用必要的更改即可。

最后，我们现在可以创建实际的全局状态了：

```
const gs = createState({
  initialLoadComplete: false as boolean,
  recipes: [ ] as Array<IRecipe>,
  menuItems: [ ] as Array<IMenuItem>
} as IGlobalState);
export default gs;
```

如前所述，Hookstate 让这变得很简单：只需调用 `createState()`，并将初始状态对象传递给它即可。我们从空数组开始，并且 `initialLoadComplete` 属性显然设置为 `false`，因为确实，我们还没有加载任何初始数据！`gs` 变量也被作为默认导出，这样我们就可以在任何需要的地方快速、轻松地导入这个状态。

这个源文件中还有一段代码，与状态间接相关，但在多个地方都需要用到，因此将其放在这里是有意义的：

```
export const getIndexOfRecipeByID = (
  inID: number, inWhichArray: string): number => {
  if (inWhichArray === "recipes") {
    return gs.recipes.get().map(function(inItem) { return inItem.id; }).indexOf(inID);
  } else {
    return gs.menuItems.get().map(function(inItem) { return inItem.recipe; }).indexOf(inID);
  }
}
```

在后续代码的多个地方，需要根据 ID 在全局状态的数组中查找食谱或菜单项。问题在于，由于它们是数组，我们无法像对象那样进行简单查找（如果属性是食谱或菜单项 ID 的对象，大部分需要对象数组的其他代码会变得复杂得多）。因此，此函数接收要搜索的 ID 以及要搜索的数组（“recipes”或“menuItems”），这些字符串与全局状态对象中的属性名称一致。

有了这些，我们就可以获取相应的 `recipe` 或 `menuItems` 数组，并注意必须使用 `get()` 方法，这是 Hookstate 提供的功能。由于 Hookstate 会监控状态对象的属性，它必须将所有属性封装在自己的代码中。因此，如果我们直接访问状态对象中的属性，将无法获取真实值。对属性调用 `get()` 方法才能获取底层值，这正是我们需要的。

完成这一步后，我们就得到了要搜索的数组，然后使用 `map()` 方法。对于数组中的每个元素，其 ID 会作为新数组的一部分返回（对于菜单项，则返回关联食谱的 ID，因为用例是查找与给定菜单项关联的食谱对象，而非菜单项本身，因为显然我们已经拥有菜单项）。换句话说，我们现在有了一个 ID 数组。此时，我们可以直接返回 `indexOf()` 的调用结果，如果未找到食谱或菜单项（这种情况不应发生），则返回 `-1`，否则返回 ID 在数组中的索引。由于数组中的 ID 顺序与我们搜索的食谱或菜单项数组顺序一致，这实际上也给出了我们所需对象在这些数组中的索引。

当你看到这些代码的实际应用时，我认为你会很清楚其逻辑，但你可能需要回到这里，在了解上下文后再次查看代码，以确保理解其功能和原因。

## 主屏幕：App.tsx

好了，我们已经定义了路由并拥有一些全局状态，现在开始使用它们！用户在 Fooderator 中看到的第一个屏幕是主菜单，它位于 `App.tsx` 源文件中。和往常一样，顶部有一些导入语句：

```
import React, { ReactElement, useEffect, useState } from "react";
import { Spin } from "antd";
import { Link } from "react-router-dom";
import { useHookstate } from "@hookstate/core";
import axios from "axios";
import globalState from "../globalState";
```

这里包含了典型的 React 导入，以及两个我们即将用到的钩子。然后，我们需要 AntD 中的一个组件——`Spin` 组件。它用于在向服务器发起调用时显示旋转图形（即“加载动画”），我们在此处需要它来从服务器加载食谱和菜单项列表。接着，导入了 `useHookstate` 钩子，用于操作全局状态。当然，你已经熟悉 Axios，最后还需要导入 `globalState` 本身才能使用它。

### 组件定义

之后，我们开始定义一个典型的函数式 React 组件：

```
export default (): ReactElement => {
```

由于这是唯一需要导出的内容，我们可以像这样内联导出。

然后，组件中的第一行代码是：

```
const gs = useHookstate(globalState);
```

这通过调用 `useHookstate` 钩子函数，为我们提供了一个 `gs` 变量，它是对由 Hookstate 管理的全局状态的引用。稍后你会看到它的使用。

除了全局状态，我们还使用 React 自身管理一些局部状态：

```
const [ showSpinner, setShowSpinner ] = useState(false as boolean);
```

这将用于决定何时显示 AntD 加载动画。

### useEffect 钩子

接下来，我们有一个 `useEffect` 钩子，用于从服务器加载数据：

```
useEffect((): void => {
  if (gs.initialLoadComplete.get() === false) {
    setShowSpinner(true);
    (async () => {
      const responseRecipes: any = await axios.get("/api/v1/recipe/");
      const responseMenuItems: any = await axios.get("/api/v1/menuitem/");
      gs.recipes.merge([...responseRecipes.data]);
      gs.menuItems.merge([...responseMenuItems.data]);
      setShowSpinner(false);
      gs.initialLoadComplete.set(true);
    })();
  }
}, []);
```

你必须记住，`useEffect` 钩子函数可以且会执行多次，因此你需要以某种方式处理这种情况。看到 `useEffect()` 的第二个参数是空数组了吗？这就是通常的处理方式。第二个参数是一个依赖项列表。如果其中任何一项发生变化，`useEffect` 函数将再次触发，否则不会。通过传递一个空数组，我们实际上是在告诉 React 只运行一次函数，无论发生什么变化，因为我们没有给它任何需要监控的依赖项。这是一种非常常见的模式，使 `useEffect` 的工作方式与 `componentDidMount` 非常相似。只要组件没有被完全销毁，我们就可以确保 `useEffect` 函数只执行一次。

但我们这里的问题是，当我们在应用的屏幕之间切换时，这个组件会被完全重新创建，这意味着即使使用了空数组参数，该函数也可能执行多次。这是一个问题，因为此函数的核心是从服务器加载数据，而我们确实不希望多次执行此操作（既出于效率考虑，也因为按照当前代码编写方式，会导致所有食谱和菜单项重复）。因此，我在全局状态中引入了 `initialLoadComplete` 属性。当它为 `false` 时，我们知道尚未从服务器加载数据，可以继续加载；否则，代码不执行任何操作。通过这种方式，`useEffect` 函数可以随意执行，但我们只从服务器加载一次数据。

现在，假设我们*确实*需要从服务器加载数据，那就进入其余代码部分。首先，我们通过调用 `setShowSpinner(true)` 来修改局部状态。你很快就会看到它的用途，但我相信你能猜到！之后，使用了一个 IIFE（立即调用函数表达式），这是因为我想在服务器调用中使用 `await`（我认为这种语法比基于 Promise 的语法更简洁），而 `await` 必须在 `async` 函数内部使用。但我们没有 `async` 函数（将 `useEffect` 钩子函数设为 `async` 虽然可行，但并非好习惯，因为它可能影响渲染性能），而通过使用 IIFE，我可以让*那个*函数成为 `async` 函数，并在其中使用 `await`。在该函数内部，进行了两次 Axios 调用，一次获取食谱，一次获取菜单项。每次响应（一个数组）都通过 Hookstate 提供的 `merge()` 函数合并到全局状态的数组中。这是修改状态对象中数组的几种方法之一，在这种情况下，我认为它是最简单的，这也是我们必须确保不从服务器加载两次数据的原因：它会不断将食谱和菜单项合并到数组中，从而产生重复项。最后，隐藏加载动画，并在全局状态中设置标志，以确保这一切不再发生。

之后，就该返回实际的 React 组件了：

```
return (
  <div style={{ textAlign: "center", position: "relative", top: "50%", transform: "translateY(-50%)" }}>
    <h1>Fooderator Client</h1>
    <Spin spinning={showSpinner}>
      <div style={{ padding: "10px" }}><Link to="/recipes"><img src="/static/recipes.png" /></Link></div>
      <div style={{ padding: "10px" }}><Link to="/menu"><img src="/static/menu.png" /></Link></div>
      <div style={{ padding: "10px" }}><Link to="/shoppinglist"><img src="/static/shoppinglist.png" /></Link></div>
    </Spin>
  </div>
);
```

该组件本身并不复杂。外层 `div` 为我们提供了一个可设置样式的元素，以实现我们想要的居中效果。`text-align` 设置可以轻松地水平居中所有内容，但垂直居中则需要最后三个属性。将 `position` 设置为 `relative` 允许我们设置 `top` 属性，将所有内容向下推到页面的一半位置。最后，`transform` 属性实际上通过将其向上回移一半来“抵消”这一效果。最终效果是所有内容在视口中既垂直居中又水平居中。

接下来，我们有 AntD 的 `Spin` 组件，如你所见，`spinning` 属性被设置为我们本地状态 `showSpinner` 变量的值。通过这种方式，我们可以根据需要调用 `setShowSpinner()` 来隐藏和显示该组件。因为我们希望在显示加载动画时屏蔽屏幕，所以必须将所有其他内容包裹在其中。

而“所有其他内容”只是一个用于显示标题的 `h1` 元素，以及三个包含 `Link` 组件的 `div`，每个 `div` 对应一张图片。这些 `div` 周围有一些 `padding`，这样图片就不会挤在一起，然后那些由 React Router 提供的 `Link` 组件包裹了一个标准的 `img` 标签，每个标签都引用了 `static` 目录中的一张图片。这使得它们可点击，并且由于 React Router 知道如何处理，我们只需通过 `to` 属性告诉它一个 `Link` 指向哪个路由——即我们之前导入的组件中的哪一个。

现在我们有了一个主菜单屏幕，让我们看看它们所指向的第一个屏幕。不过，我不会按顺序来，所以我们先不看 Recipe 屏幕，而是先看 Menu 屏幕。

## 菜单屏幕 (Menu.tsx)

菜单屏幕是用户查看已添加到菜单中的食谱列表，并可以添加和删除现有食谱的地方。图 14-8 显示了此屏幕，在图中，我点击了“添加食谱”按钮以显示可以添加的食谱列表。

![](img/491030_2_En_14_Fig8_HTML.png)

菜单主页的截图。它提供了删除现有食谱和添加新食谱的选项。

图 14-8
菜单屏幕，准备添加食谱

如你所见，每个食谱旁边都有一个“删除”按钮，底部的“添加食谱”按钮会显示一个包含所有现有食谱的弹出列表。

我们从导入开始：

```
import React, { ReactElement, useState } from "react";
import { NavigateFunction, useNavigate } from "react-router-dom";
import { none, useHookstate } from "@hookstate/core";
import axios from "axios";
import { Button, Layout, PageHeader, List, Dropdown, Menu, notification, MenuProps,
  Spin } from "antd";
const { Footer, Content } = Layout;
import globalState, { IMenuItem, IRecipe, getIndexOfRecipeByID }
  from "../../globalState";
```

## 导入语句

你对 `React` 的导入都很熟悉，这里我们需要从 `React Router` 中专门导入一些东西。你很快就会明白为什么。然后，我们有 `Hookstate` 的导入，这次有一些新东西：那个 `none` 东西！别担心，这也是你很快就会看到用到的。接下来是 `Axios`，然后是一批 `AntD` 组件。在遇到它们时再讨论会更有意义，所以我们跳到下一行，这也与 `AntD` 相关。在某些情况下，你需要解构导入的内容以获取其中的“子组件”。`Layout` 组件就是这种情况。它下面有两个其他组件，`Footer` 和 `Content`，由于我们需要直接引用它们，所以必须进行这种解构。这在处理 `AntD` 时相当常见。最后，导入了 `globalState`，现在我们还需要两个接口以及你之前看到的 `getIndexOfRecipeByID()` 函数才能使这个屏幕工作。

## 组件定义

之后，我们开始定义组件：

```
export default (): ReactElement => {
const navigate: NavigateFunction = useNavigate();
```

这里的技巧是，正如你在图 14-8 中看到的，我们希望有一个标题，其中包含一个返回箭头以回到主菜单屏幕，并显示当前屏幕的标题。为了实现这种导航，我们不能使用 `React Router` 的 `Link` 组件，因为 `AntD` 要求我们以特定方式做事，但我们可以以编程方式实现该组件的等效功能。因此，正如你稍后将看到的，当点击那个箭头时，我们将执行一些代码，这些代码将使用这个 `navigate` 函数，该函数是通过 `React Router` 的 `useNavigate()` 钩子获取的。

接下来，我们获取全局状态的引用：

```
const gs = useHookstate(globalState);
```

同样，我们为加载动画设置了本地状态，因为这个屏幕也需要调用服务器：

```
const [ showSpinner, setShowSpinner ] = useState(false as boolean);
```

通常，我会尝试按照源代码文件中出现的顺序来探索代码，但在这里，我打算先跳到组件定义，因为我认为这能帮助你更好地理解流程。但请注意，在此之前确实有几个函数用于处理各种事件，我们稍后会查看它们。

```
return (
```

我们以加载动画开始，正如你之前所见，然后是一个 `Layout` 组件。该组件允许你定义整个页面的整体布局，通常提供页眉和页脚等内容。对我们来说最重要的是，它支持一个标题区域和一个导航箭头，以及一些标题文本，所有这些都嵌入在 `Layout` 组件下的 `PageHeader` 组件中：

```
 { navigate("/static/index.xhtml", { replace: true } ); } }>
```

如你所见，`title` 和 `subTitle` 属性允许我们显示想要的文本。导航箭头是自动创建的，但这就是我们之前从 `React Router` 的 `useNavigate` 钩子中获取的 `navigate` 函数发挥作用的地方。默认情况下，点击箭头没有任何作用；我们需要有一个 `onBack` 事件处理程序来实现其功能。在这种情况下，我们可以调用 `navigate()` 函数，为其提供一个指向要导航到的组件（页面）的路径。传递给它的 URL 应该看起来很熟悉，因为它与要加载的应用的基础 HTML 页面相匹配。后面的额外选项参数以及 `replace: true` 设置，告诉 `React Router` 完全替换页面的全部内容，我们需要这样做以避免一切崩溃！

之后，我们有 `Layout` 元素的另一个子元素 `Content`，这是页面主要内容所在的位置（在我们可能拥有的任何页眉或页脚之间）：

```
 (
 { handleRemove(inMenuItem.id, inIndex); } }>
删除
]}>

{getRecipeForItem(inMenuItem.recipe).name}

} />

)}/>

```

首先要做的是为内容设置样式，使其可滚动，所有内容水平居中，并且文本为白色。
之后，使用了一个 `List` 组件，与 `MUI` 类似，这是一个列表项集合，其中每一项都是对数组中某个元素渲染某个组件的结果。对于 `AntD` 列表，该数组通过 `dataSource` 属性传入，这里它就是我们全局状态对象中的 `MenuItems` 数组，并且我们需要对其调用 `get()` 方法才能操作实际的数组。你会注意到，我们不需要像在其他地方那样使用 `map()` 或类似方法来遍历数组，这是因为 `AntD` 在幕后替我们完成了这项工作。
在这种情况下，我们只需提供一个 `renderItem` 属性，其值是一个 `React` 组件，该组件将为数组中的每个元素进行渲染。对于每个元素，会渲染一个 `List.Item` 组件，其中 `key` 是菜单项的 ID。`actions` 属性为我们提供了一种在项目右侧添加按钮的方式，这里就是“移除”按钮。`AntD` 的 `Button` 组件，与其 `MUI` 同类组件一样，提供了多种多样的样式和变体。这里，我想要一个带有“主要”颜色的圆形按钮，默认情况下是蓝色。`onClick` 处理函数调用了一个 `handleRemove()` 函数，这是你之前看到的那些事件处理函数之一。它将该函数同时传递了菜单项的 ID 及其在 `MenuItems` 数组中的索引，正如你很快会看到的，这两个参数我们都需要用到。
除了 `List.Item` 组件，还提供了 `List.Item.Meta` 组件。这为 `AntD` 提供了一些要显示的信息，包括菜谱的名称和描述。我希望名称是可点击的，因此它被包裹在一个 `Button` 组件中。并且，由于此时我们实际上还没有菜谱的名称或描述，但我们有它的 ID，所以我们需要使用 `getIndexOfRecipeByID()` 函数，将菜谱的 ID 传递给它，以获取这两项信息（你很快就会看到这个函数；它是我之前跳过的函数之一）。

最后，我们需要在页面上有一个页脚，用于放置“添加菜谱”按钮：

```
 {
return ({ key: inRecipe.id, label: inRecipe.name });
})}/>
}>
添加菜谱

```

当我们提供 `PageHeader`、`Content` 和 `Footer` 组件时，`AntD` 知道如何构建我们的页面，这很不错，并且它当然知道按照我们的要求将 `Footer` 放在底部。所做的样式设置只是为了将按钮居中。但是，正如你所见，它不仅仅是一个 `Button`，还有一个 `Dropdown` 组件。这在概念上类似于基本的 HTML `select` 元素，但它的灵活性要大得多。这里，我告诉它将下拉菜单放置在触发元素的上方（`placement="top"`），并且告诉它在所包裹子组件的客户端事件上显示下拉菜单（`trigger={["click"]}`——注意它是一个数组，因此如果你愿意，可以有多个触发器），并且让箭头指向触发组件的中心（`arrow={{pointAtCenter: true}}`）。这比简单的 `select` 要强大得多，对吧？
然后，`overlay` 属性定义了列表中要显示的项目。这实际上是另一个组件 `Menu`，它可以通用地用于创建小的弹出菜单。你给它一个在 `onClick` 时调用的函数，然后是要显示的 `items` 列表。在这种情况下，它是一个数组，通过从全局状态中获取 `recipes` 数组，并为每个菜谱返回一个对象，该对象以菜谱的 `id` 作为 `key`，以其 `name` 作为 `label`。当列表中的某个项目被点击时，将调用 `handleAdd()` 事件处理函数。
最后，作为 `Dropdown` 的子组件，我们有一个 `Button`，请注意它没有 `onClick` 属性。这是因为作为 `Dropdown` 的子组件，`AntD` 知道如何构建它，并会处理点击事件。

## 事件处理函数

这样就完成了组件本身。现在，我们可以回过头来看看我之前跳过的那些事件处理函数，因为现在你已经看到了它们被调用的地方。让我们从 `handleAdd()` 开始：

```
const handleAdd: MenuProps["onClick"] = ({ key }) => {
if (typeof gs.menuItems.get().find(
inRecipe => inRecipe.id === parseInt(key)
) !== "undefined") {
notification.error({ message: "重复",
description: "该菜谱已在菜单中" });
} else {
setShowSpinner(true);
const menuItem: IMenuItem = { recipe: parseInt(key) };
(async () => {
const response: any = await axios.post("/api/v1/menuitem/", menuItem);
gs.menuItems.merge([response.data])
setShowSpinner(false);
notification.success({ message: "菜谱已添加",
description: "该菜谱已添加到菜单中" });
})();
}
};
```

这是当点击“添加菜谱”按钮列表中的某个项目时调用的函数。它接收项目的 `key`，你从之前的代码片段中可以回忆起，这个 `key` 就是菜谱的 ID。首先要做的是检查这个菜谱是否已经在菜单中。如果我们使用 `find()` 方法在全局状态的 `menuItems` 数组中找到了该 ID，那么就会使用 `AntD` 的 `notification.error()` 函数来显示一个弹出通知（如果你跳到后面几页的图 14-10，可以看到它的样子）。有几种不同类型的通知函数，它们都有不同的样式（图标和颜色等），`error` 是其中之一（其他的包括 `warning()`、`info()` 和 `success()`）。
如果不是重复项，那么我们就进入 `else` 块。在那里，会显示旋转加载器，并根据 `IMenuItem` 接口创建一个新对象，该对象以菜谱的 ID 作为 `recipe` 属性。然后，再次使用 `IIFE` `async` 技巧来调用服务器，将 `MenuItem` `POST` 到正确的端点。我们收到的响应是保存到数据库中的菜单项，因此我们将其 `merge()` 到全局状态对象的 `MenuItems` 数组中，隐藏旋转加载器，并显示一个 `success()` 通知。此时，菜单项已保存到服务器端的 `SQLite` 数据库以及我们的本地全局状态中，屏幕将根据通常的 `React` 状态更改重新渲染机制自动更新。

下一个事件处理函数用于点击“移除”按钮时：

```
const handleRemove: Function = (inMenuItemID: number, inIndex: number) => {
setShowSpinner(true);
(async () => {
const response: any = await axios.delete(`/api/v1/menuitem/${inMenuItemID}/`);
gs.menuItems[inIndex].set(none);
setShowSpinner(false);
notification.success({ message: "菜谱已移除",
description: "该菜谱已从菜单中移除"
});
})();
};
```

在这种情况下，我们会收到两条信息：菜单项的 ID 以及它在 `menuItems` 数组中的索引。显示加载动画后，会向服务器发送一个 `DELETE` 请求，根据 `REST API` 语义将 ID 作为 URL 的一部分传递。这负责从数据库中删除该菜单项。接着，我们需要从全局状态的 `menuItems` 数组中移除该项，这就是为什么需要 ID 和索引。但问题来了——`Hookstate` 那个奇怪的 `none` 值登场了！

如何从数组中删除元素？在 `JavaScript` 中有多种方法，包括 `splice()` 和 `slice()`。但还记得吗？访问全局状态时我们总是必须使用 `get()`。正如我之前提到的，这是因为 `Hookstate` 在其外层封装了代码以便正常工作。如果你尝试用那些常规的 `JavaScript` 方法删除元素，会发现行不通，因为这在某种意义上“绕过了” `Hookstate`，它无法正确检测到变化。相反，你需要将元素设置为 `Hookstate` 提供的特殊 `none` 值。然后，`Hookstate` 会在后台负责实际从数组中移除该元素。请注意，这里必须使用 `set()` 来修改数据，就像必须使用 `get()` 来检索数据一样。这再次确保了 `Hookstate` 能感知到变化并正确执行操作。

全局状态更新后，我们只需隐藏加载动画，并让 `AntD` 显示一个 `success()` 通知，就大功告成了。

接下来是最后一个函数，它虽然不是事件处理函数，但你在前面几个地方已经见过它的使用：

```
const getRecipeForItem: Function = (inRecipeID: number): IRecipe => {
const indexOfRecipeInGSRecipes: number =
getIndexOfRecipeByID(inRecipeID, "recipes");
const recipe = gs.recipes.get()[indexOfRecipeInGSRecipes];
return recipe;
};
```

这里的目标是根据 ID 从全局状态中返回一个菜谱对象的引用。因此，首先我们需要找到该菜谱在数组中的索引，所以使用了之前从 `globalState` 导入的 `getIndexOfRecipeByID()` 函数。一旦获得索引，只需从全局状态的 `recipes` 数组中获取该元素的引用并返回即可。

现在，我将继续跳跃式地讲解，接下来我们会看看购物清单界面，然后才进入最大最复杂的菜谱界面及其相关的编辑对话框。

## 购物清单界面 (ShoppingList.tsx)

接下来，我们来看购物清单界面，用户在这里可以看到需要购买的食材列表。图 14-9 展示了这个界面。

![](img/491030_2_En_14_Fig9_HTML.png)

购物清单主页截图。它包含多个页面，并以三列（名称、数量、单位）的形式列出信息。

图 14-9
购物清单界面

没错，就是这样！这是一个纯展示界面；我们只需要一种方式来显示服务器返回的数据；甚至不需要在客户端存储这些信息。

首先，是一些导入语句：

```
import React, { ReactElement, useEffect, useState } from "react";
import { NavigateFunction, useNavigate } from "react-router-dom";
import { Layout, PageHeader, Spin, Table } from "antd";
import axios from "axios";
const { Content } = Layout;
```

这里唯一的新东西是 `AntD` 的 `Table` 组件，它大致模拟了 `HTML` 表格，但功能更强大。

为了实现这个功能，我们需要一个接口：

```
export interface IShoppingListItem {
name: string,
amount: number,
amount_unit: string
}
```

这个接口模拟了服务器端的 `MenuItem` 模型类。它本可以放在 `globalState.ts` 文件中，与应用程序处理的数据元素相关的其他接口放在一起，但由于这些数据不存储在状态中，实际上只在这个界面需要，所以放在这里更合理。

## 组件定义

接下来，像往常一样，我们开始定义组件：

```
export default (): ReactElement => {
const navigate: NavigateFunction = useNavigate();
```

我们再次需要一个带返回箭头的标题栏，所以又需要 `React Router` 代码来实现。

然后，是一些局部状态：

```
const [ showSpinner, setShowSpinner ] = useState(true as boolean);
const [ shoppingListItems, setShoppingListItems ] =
useState([] as Array);
```

由于我们要调用服务器，所以再次需要处理加载动画，方式与菜单界面相同。然后，我们当然需要实际显示的数据，同样，由于数据只在这里需要，局部状态是个好选择。

## useEffect 钩子

接下来，是一个 `useEffect` 钩子：

```
useEffect((): void => {
(async () => {
const responseShoppingListItems: any = await axios.get("/makeShoppingList");
setShoppingListItems(responseShoppingListItems.data);
setShowSpinner(false);
})();
}, []);
```

这很简单，对吧？它只是向服务器的`/makeShoppingList`端点发送一个 GET 请求。回想上一章，这不是 REST API，只是一个普通的 HTTP 视图处理函数，所以响应的`data`属性提供了我们需要的结果。你记得，结果是以 JSON 形式返回的菜单项数组，Axios 当然已经为我们将其转换成了实际的数组，所以我们可以将其传递给状态设置函数`setShoppingListItems()`，这就够了。注意，我们向`useEffect()`传递了空数组作为第二个参数，以确保每次组件挂载时只执行一次。由于如果我们导航离开再返回，组件会被完全销毁并重新创建，这意味着每次进入这个界面时都会调用服务器，这当然正是我们想要的！

### 组件定义

现在，让我们返回组件本身，从以下代码开始：

```
return (
```

和之前一样，我们有一个加载动画，并再次使用了 AntD 的`Layout`组件，指定它应填满视口的整个垂直空间。这种情况下我们不需要页脚，所以布局将填满整个屏幕。

不过我们确实有一个标题栏，接下来是：

```
{
    navigate("/static/index.xhtml", { replace: true });
}>
```

这与菜单界面上的没有区别，所以我们继续看`Layout`的实际`Content`部分：

```
inRecord.name}
columns={[
    { title: "Name", dataIndex: "name", key: "name" },
    { title: "Amount", dataIndex: "amount", key: "amount" },
    { title: "Units", dataIndex: "amount_unit", key: "amountUnit" }
]}
/>
```

是的，就这么简单！`Table`组件需要一个`dataSource`属性，它指向我们局部状态中的菜单项数组。`sticky`属性告诉表格让表头"固定"，也就是说，如果表格很大且用户滚动时，表头不会滚出视野。`rowKey`属性确保每一行都有一个唯一的键，这在 React 中处理任何组件的多个实例时都很常见。这里，键值就是食材的名称，因为我们根据服务器逻辑知道它是唯一的。最后，`columns`属性定义了表格的实际列，以及通过`dataIndex`属性指定`dataSource`数组中对象的哪个属性对应哪一列。我们还需要为每一列提供一个`key`，即每列的唯一标识符。这可以是任何你喜欢的值，但让它们与`title`属性定义的列标题匹配（忽略大小写）是合理的。

现在，让我们继续看代码量最大、最复杂的界面——菜谱界面。

## 菜谱列表界面 (Recipes.tsx)

菜谱界面在概念上分为两部分：列表界面和编辑模态对话框。我们先从列表界面开始，如图 14-10 所示。

![](img/491030_2_En_14_Fig10_HTML.png)

图 14-10 食谱列表界面，同时展示了通知的显示效果

我尝试将这个界面设计成类似索引卡片的样子，上面显示食谱信息。至于是否成功，就由你来评判了。不过，每个卡片上你都能看到食谱名称、评分、描述以及适合几人食用。你可以点击“编辑”按钮修改现有食谱，也可以点击“添加食谱”按钮新增食谱。这两个按钮都会打开同一个模态对话框，我们将在下一节中查看这个对话框。那么，现在先来看看这个界面需要导入哪些内容：

```
import React, { MouseEventHandler, ReactElement, useState } from "react";
import { NavigateFunction, useNavigate } from "react-router-dom";
import { useHookstate } from "@hookstate/core";
import { Button, Card, Layout, PageHeader, Rate } from "antd";
const { Footer, Content } = Layout;
import globalState from "../../globalState";
import RecipesEdit from "./Recipes_Edit";
```

其中大部分内容你之前都见过，或者也是你预料之中的（`RecipesEdit` 就是我提到的那个模态对话框，如果不导入它，我们很难显示这个对话框！）。有一个新东西是 `MouseEventHandler`。这是一个用于处理鼠标事件的 React 函数类型。稍后在我们（用 TypeScript）为某个特定事件处理程序指定类型时，就会用到它，你很快就会看到。

### 组件定义

导入之后，像往常一样，我们开始定义组件：

```
export default (): ReactElement => {
    const navigate: NavigateFunction = useNavigate();
```

这里没什么新内容；到了这一步，你应该知道这是怎么回事了。同样，下一行代码你也应该明白：

```
const gs = useHookstate(globalState);
```

在此之后，除了全局状态，我们还需要一些局部状态：

```
const [ isEditVisible, setIsEditVisible ] = useState(false as boolean);
const [ editMode, setEditMode ] = useState("" as string);
const [ recipeID, setRecipeID ] = useState(-1 as number);
```

第一个变量用于隐藏和显示编辑对话框，就像我们之前处理 spinner 那样。由于这个对话框既可以用于编辑食谱，也可以用于添加食谱，我们需要一种方式来告诉它当前是哪种模式，所以 `editMode` 状态变量就派上了用场。同样，在编辑食谱时，我们自然需要告诉它要编辑哪个食谱，这就是 `recipeID` 变量的用途。

接下来，我们将组件返回给 React：

```
return (
```

与购物清单界面一样，我们希望填满整个视口，因此设置了 `style` 属性。之后是模态编辑对话框：

```
{isEditVisible &&
}
```

在这里，你可以看到 `editMode` 和 `recipeID` 这些局部状态变量是如何通过 props 传递给对话框的。我们还需要让它能够修改 `recipeID` 变量，因此也传递了它的修改函数。对话框还需要能够隐藏自身，这同样需要它能够修改此组件中的状态变量（`isEditVisible`），所以我们也将 `setIsEditVisible()` 函数传递给了它。`isEditVisible` 的值用于条件渲染对话框，这就是它能够被“隐藏”和“显示”的原理。

接下来是我们的 `PageHeader`：

```
{ navigate("/static/index.xhtml", { replace: true }); } }
title="Home" subTitle="Recipes" />
```

同样，除了实际的标题之外，这部分已经是老生常谈了，所以我们直接进入 `Content` 部分：

这里的 `style` 设置确保了内容区域可以滚动（`overflow` 设置为 `auto`），并且各个食谱卡片都居中显示（通过 `display`、`flexDirection`、`justifyContent` 和 `alignItems` 属性）。我还将文本颜色统一设置为白色。

接下来，是时候渲染我们的食谱了：

```
{ gs.recipes.get().map(inRecipe => { return (
```

全局状态中的 `recipes` 数组当然包含了这些食谱，所以我们使用 `map()` 来遍历数组并为每个食谱渲染一些内容。这些内容如下：

```
{ handleEdit(inRecipe.id); } }>Edit}>

{inRecipe.description}

Serves {inRecipe.serves} people

{ inRecipe.ingredient_set.map(inIngredient => {
    return (
        <li>{inIngredient.name} ({inIngredient.amount} {inIngredient.amount_unit})</li>
    );
}) }
```

AntD 的 `Card` 组件是一个简单的矩形内容容器，通常带有边框。它可以通过 `extra` 属性在右上角放置一些内容；这里放置的是“编辑”按钮。然后，嵌套在组件下的任何内容都会在 `Card` 中渲染。在这里，我为卡片添加了一些样式，使其带有投影（以及一个固定的 `width`；否则它会根据内容扩展以填充可用宽度，并添加一些 `padding` 来保持内部内容与边框的距离）。由于每个 `Card` 都是列表中的一个项目，为了让 React 满意，我们需要提供一个 `key` 属性，而食谱的 ID 是在服务器端生成的，并且始终是唯一的，因此这是一个很好的选择。
在卡片内部，只是简单地从 `inRecipe` 变量中显示食谱的属性，`inRecipe` 是传递给 `map()` 执行的函数的下一个数组元素。当处理到食材时，我们再次使用 `map()`，这次是遍历 `inRecipe` 的 `ingredient_set` 属性。对于每个食材，我们返回一个列表项（`li`）HTML 元素，因为我们正在创建一个无序（通常称为项目符号）列表（`ul`）。
非常简单，对吧？

最后，我们完成 `Content` 组件，然后页面上需要一个 `Footer`，这样我们就有地方放置“添加食谱”按钮了：

```
</Footer>
</Layout>
);
};
```

这与菜单界面上的“添加食谱”按钮几乎相同，所以我想这里不会有什么意外。

### 事件处理函数

现在，我们来看看之前跳过的两个事件处理函数，先从“编辑”按钮的处理函数开始：

```
const handleEdit: Function = (inID: number) => {
    setEditMode("Update Recipe");
    setRecipeID(inID);
    setIsEditVisible(true);
};
```

如你所见，食谱的 ID 被传递给了它。`editMode` 局部状态变量被设置，请注意，设置的值是普通的英文，而不是代码词或其他东西，这是因为，正如你将在下一节中看到的，它被用作对话框的标题。然后，食谱的 ID 被保存在 `recipeID` 局部状态变量中，最后，`isEditVisible` 局部状态变量被设置为 `true`。这将触发重新渲染，这次 `RecipesEdit` 组件的条件渲染将会发生，我们将向用户显示一个用于编辑食谱的对话框。

同样，当点击“添加食谱”按钮时，会调用 `handleAdd()` 函数：

```
const handleAdd: MouseEventHandler = (): void => {
    setEditMode("Add Recipe");
    setRecipeID(-1);
    setIsEditVisible(true);
};
```

在这里，由于按钮的使用和渲染方式，函数的类型必须是 `MouseEventHandler`，而不是之前 `handleEdit()` 函数使用的普通 `Function`。鉴于这里的代码功能，这只是为了让 TypeScript 满意而必须处理的一个小特性，对我们当前的工作没有实际影响。但是，由于我们总是尽力为所有内容提供真实的类型，我们*确实*需要通过指定适当的类型来处理它，即使这在实践中可能并不重要。除此之外，这段代码与“编辑”按钮的处理程序基本相同，这很合理，因为它通向同一个对话框。唯一的实际区别是，这里还没有食谱 ID，因为它还没有保存到数据库（ID 是在保存时生成的）。所以，我们使用值 `-1`，以便对话框背后的代码能够区分编辑操作和添加操作。
这确实是一个相当简单的界面。大部分繁重的工作实际上都在对话框里，我们现在就可以去看看！

## 食谱编辑模态对话框（Recipes_edit.tsx）

在编辑或添加食谱时，会显示食谱编辑模态对话框，覆盖在食谱列表之上，如图 14-11 所示。

![](img/491030_2_En_14_Fig11_HTML.png)

图 14-11 食谱新建/编辑模态对话框，显示必填提示信息

在此截图中，您看到的是处于编辑（更新）模式的对话框，正如标题所示。我还借此机会向您展示了 AntD 表单组件自动提供的字段验证消息：您可以看到描述是一个必填字段，因为如果您将该字段留空，其下方会出现提示消息。
屏幕的基本结构是顶部有几个字段，用于输入名称、描述、评分（以 1-5 星显示）以及食谱的份数。可以说，这是食谱的基本信息。下方是列出食材的部分。为此，我们有三个字段分别用于输入名称、数量和单位（盎司、磅等），旁边的加号图标会将其添加到下方的列表中（由于当前没有食材，列表会自动显示“无数据”图标）。如果您添加了一种食材，其旁边会出现一个减号图标，允许您将其移除（但您无法编辑已添加的食材）。

对于代码，我们从导入开始：

```
import React, { MouseEventHandler, ReactElement, useEffect, useState } from "react";
import { Button, Divider, Form, Input, InputNumber, List, Modal, notification, Popconfirm,
    Rate, Space, Spin
} from "antd";
import { PlusCircleOutlined, MinusCircleOutlined } from "@ant-design/icons";
const { TextArea } = Input;
import { none, useHookstate } from "@hookstate/core";
import globalState, { IIngredient, IRecipe, getIndexOfRecipeByID }
    from "../../globalState";
import axios from "axios";
```

大部分内容并不陌生，正如您可能猜到的，只是引入了一些新的 AntD 组件。我相信这些名称大多不言自明，可能除了 `Popconfirm`、`Rate` 和 `Space`，但我们稍后会逐一介绍它们。还要注意，我们必须使用解构技巧从 `Input` 组件中获取 `TextArea`，因为它实际上是一个“子组件”。这是用于描述字段的，因为它不像名称字段那样只是一行文本。此外，我们还从 AntD 的 `icons` 包中导入了一些图标。AntD 提供了丰富的内置图标；您只需像这样导入它们，就可以像使用任何其他组件一样使用它们。

接下来，我们开始编写组件：

```
export default (inProps): ReactElement => {
    const gs = useHookstate(globalState);
```

这里没有新内容，但下一行有一些新东西：

```
const [ form ] = Form.useForm();
```

`Form.useForm()` 是 AntD 提供的一个钩子，它让我们能够获取和操作表单中的底层数据，我们所有的组件都将成为表单的一部分，就像在 HTML 中，输入元素是 `<form>` 元素的子元素一样。

接下来，我们需要一些局部状态：

```
const [ ingredients, setIngredients ] = useState([] as Array<IIngredient>);
const [ addIngredientData, setAddIngredientData ] =
    useState({ name: "", amount: 0, amount_unit: "" } as IIngredient);
const [ showSpinner, setShowSpinner ] = useState(false as boolean);
```

`ingredients` 变量用于在添加和移除食材时存储它们。`addIngredientData` 用于在用户编辑时存储用于添加食材的三个字段的值（您很快就会看到它们是如何使用的）。从 `useState()` 调用可以看出，初始值是一个符合 `IIngredient` 接口的对象，这些初始值将显示在字段中。由于我们将调用服务器，我们需要一个旋转加载器，因此也包含了该变量及其设置函数。

接下来，我们有一个需要关注的 `useEffect` 钩子：

```
useEffect((): void => {
    if (inProps.recipeID !== -1) {
        const indexOfRecipeInGSRecipes: number =
            getIndexOfRecipeByID(inProps.recipeID, "recipes");
        const recipe: IRecipe = gs.recipes.get()[indexOfRecipeInGSRecipes];
        form.setFieldsValue({
            name: recipe.name, description: recipe.description, rating: recipe.rating,
            serves: recipe.serves
        });
        setIngredients([...recipe.ingredient_set]);
    }
}, []);
```

由于我们只希望这在对话框组件挂载时执行，因此我们传递了一个空数组作为第二个参数。然后，在函数中，我们检查通过 props 传入的食谱 ID 是什么。如果它不是 `-1`，那么说明我们正在编辑一个食谱。在这种情况下，我们使用 `indexOfRecipeInGSRecipes()` 函数获取食谱的索引，然后获取对食谱对象本身的引用。这样做是必要的，因为屏幕上的字段需要反映食谱数据的当前值。这是通过调用 `form.setFieldsValue()` 函数完成的。这是之前调用 `useForm()` 钩子返回的 `form` 对象的一个方法，它只需接收一个对象，其中键映射到表单字段的名称，值就是要在这些字段中设置的值。这样就处理了“基本”食谱数据字段，剩下的就是处理食材列表了。对于这些，我们只需要使用 `setIngredients()` 状态修改器方法合并来自 `recipe` 对象的 `ingredient_set` 数组。正如您稍后将看到的，用于列出食材的 AntD 组件将会重新渲染，显示食材列表。
如果此对话框用于添加食谱，则不需要执行这些操作，因为所有字段都已经有了合适的起始值（通常为空），因此对于这种用例，我们目前已经准备就绪。

## 返回组件

接下来，我们开始返回我们的组件：

```
return (
```

## Modal 组件

AntD 的 `Modal` 组件提供了一个模态对话框窗口，这意味着它会阻止其背后的内容，直到以某种方式关闭它。您可以在这里看到，从列表屏幕设置的 `editMode` 字符串如何成为 `title`，正如我之前提到的。`visible` 属性映射到列表屏幕的局部状态变量，以便此组件可以根据需要隐藏和显示。`centered` 属性的作用正如您所想象的那样：它将 `Modal` 居中！`Modal` 可以有一个 `footer`，但在本例中不需要，所以我将其设置为 `null` 以隐藏它。最后，`destroyOnClose` 属性被设置为 `true`，这样做是为了每次显示 `Modal` 时都重新创建它。这对于确保 `useEffect` 钩子每次都能触发并且一切按计划工作来说是必要的。

之后的所有内容都是该 Modal 组件的子元素，从旋转加载器开始：

```
当我们调用服务器保存或删除食谱时，需要一个旋转加载器，您将在组件完成后的事件处理函数中看到这一点。
```

## 表单组件

接下来是一个表单：

```
不过，这里使用的并非 HTML 表单，而是一个 AntD 的 `Form` 组件。但它的用途完全相同：将一组数据录入组件整合成一个单一实体（即表单），并允许我们将 `Form` 作为一个整体来处理各种事务，同时支持验证、错误消息等功能。每个 `Form` 都有一个 `name` 属性，这样在需要时就可以同时拥有多个表单。`labelCol` 和 `wrapperCol` 属性定义了表单的布局，其中 `labelCol` 用于标签，`wrapperCol` 用于数据录入组件。表单被划分为多个列，因此我们需要指定标签占据多少列，以及数据录入组件占据多少列。如果你不希望它们简单对齐，还可以设置偏移量。将 `preserve` 属性设置为 `false` 可以避免后续因添加和删除配料（它们也是 Form 的子元素）而可能产生的问题。若不设置此属性，配料将无法被正确删除。`form` 属性映射回我们从 `useForm()` 钩子函数中获取的 `form` 变量，这样我们后续就可以通过该变量访问相关内容。`initialValues` 属性顾名思义：用于设置表单字段的初始值。`onFinish` 属性告诉 `Form` 在表单提交时执行哪个函数。将 `autoComplete` 设置为 `"off"` 可以禁用浏览器通常会自动执行的自动完成功能。最后，`onFieldsChange` 属性定义了一个事件处理函数，在表单发生任何变化时执行，我们稍后会讲到它，因为它对实现配料部分的功能至关重要。
```

### 基本食谱信息

现在我们有了表单，可以开始定义数据录入字段了：

表单中的每个元素都包裹在一个通用的 `Form.Item` 组件中。该组件定义了 AntD 所需的基本信息，例如字段的 `label`（标签）、在表单中的 `name`（名称）以及用于验证的 `rules`（规则）（这里指定了该字段是 `required`（必填项）以及为空时要显示的 `message`（消息））。然后，作为该 `Form.Item` 组件的子元素，才是实际的数据录入组件。在这个例子中，使用了一个基本的 `Input` 组件来提供单行文本输入字段。大多数情况下，你不需要在这一层指定任何属性，但有时也可能需要，这取决于组件的要求。

对于描述字段，我们使用了之前在查看导入语句时提到的 `TextArea`：

除此之外，基本思路是一样的。然后，对于评分字段，也同样简单：

在这个例子中，用户不需要必须提供评分（如果未更改，默认会是一颗星）。`Rate` 组件无需我们做任何额外操作，就提供了星级选择机制。很不错，对吧？

最后，是食谱的份数（服务人数）字段：

由于我们知道这里只接受数字，因此使用了 `InputNumber` 组件。因为与允许输入任何字母数字值的 `Input` 组件不同，`InputNumber` 只允许输入数字。

## 配料部分

这样就处理好了基本的食谱信息，现在我们可以开始进入输入配料的环节。它从你看到的那个分隔线开始：

```
Ingredients
```

AntD 为此提供了 `Divider` 组件，它会生成一条带有文本的线条。`orientation` 属性告诉 AntD 文本放置的位置。

接下来，我们有三个数据录入字段：

所有字段都放在一个 AntD 的 `Space` 组件中。这个组件允许我们将其他组件组合在一起，同时通过在它们之间分配空间来避免它们“粘”在一起。这通常用于像这样希望组件并排显示的情况。通过将 `align` 属性设置为 `"baseline"`，我们确保被对齐的组件的对齐点与父元素的主基线对齐。
然后是三个 `Form.Item` 组件，第一个（name）的子元素是 `Input`，第二个（amount）的子元素是 `InputNumber`，第三个（amount unit）的子元素又是 `Input`。请注意每个组件的名称：值是 `"addIngredient"`，一个管道符，然后是一个看起来像*真实*名称的内容。当我们讲到事件处理函数时，这个名称会再次出现，但现在先记住它。
在这些情况下，与基本数据字段不同，我们*确实*需要在数据录入组件级别定义一些属性。它们的 `value` 属性都指向 `addIngredientData` 对象的一个属性。这确保了当用户在此输入数据时，该对象会得到更新。`placeholder` 属性允许我们在字段*内部*显示通常作为字段标签的内容，由于这些字段都在一行水平排列，没有空间用其他方式标注它们，所以这是必要的。最后，指定了每个元素的 `width`，以确保它们都能在一行内显示。在末尾，我们有一个 `PlusCircleOutlined` 组件，这是你之前看到的从图标包中导入的一个 AntD 组件。当点击它时，会调用 `handleAddIngredient` 函数。

这样就处理了添加配料所需的 UI，但现有配料的列表呢？接下来就是：

```
 (
 handleRemoveIngredient(inIndex) } />
]}>

)}
/>
```

它以一个普通的 HTML `div` 开始，里面放了一个 AntD 的 `List` 组件。`List` 通常是对数组中项目进行垂直渲染的组件。为了使 `List` 可滚动，包含它的 `div` 设置了固定的 `height` 和 `overflow` 为 `auto`。`List` 本身实际上与你之前看到的 `Table` 组件非常相似：你需要为它提供一个 `dataSource` 属性（这里是我们的 `ingredients` 数组），告诉它你想要的列表方向（这里是 `horizontal`），然后通过 `renderItem` 属性提供一个函数，该函数对数组中的每个项目执行，并最终返回某个组件。该组件必须是 `List.Item`，并且你的 `key` 必须放在这里。可选的 `actions` 属性提供了一种在右侧放置一些操作控件的方式，这里我使用了 AntD 的 `MinusCircleOutlined` 组件，这是从图标包中导入的另一个组件。该组件有一个 `onClick` 事件处理函数，它会调用你很快就会看到的 `handleRemoveIngredient` 函数。然后你必须提供一个 `List.Item.Meta` 组件，在这里指定要显示的文本。这里，我使用 `title` 属性来显示用户为某个配料输入的信息。最后，使用了另一个 `Divider`，这样在配料部分前后都有线条，以便在视觉上进行分隔。

最后一块拼图是配料部分下方的按钮。

```

{
inProps.setIsEditVisible(false); }
}>Cancel

Delete

Save
```

为了获得我想要的排列方式，我必须将它们全部包裹在另一个 `Form.Item` 组件中，这样它就会像表单上的所有其他字段一样，根据 `Form` 上定义的布局进行对齐。然后，使用 `offset` 属性将按钮向右推。接着，像配料输入字段一样，我将按钮放在一个 `Space` 组件中，以便它们能良好地对齐和分布。第一个按钮是“取消”，如果点击它，会通过 props 传入的本地状态修改函数简单地隐藏 Modal。

删除按钮实际上看起来根本不像按钮！它其实是一个 AntD 的 `Popconfirm` 组件（见图 14-12）。该组件会弹出一个带有用户自定义按钮的小弹窗，用于确认某个操作。在这个场景中，我们当然希望用户确认删除操作。`title` 属性用于显示提示文本。该组件默认有两个按钮，一个对应“是”或“确定”，另一个对应“否”或“取消”。我们可以通过 `okText` 和 `cancelText` 属性分别定义它们的文本。此外，还可以通过 `okType` 和 `cancelType` 属性为按钮定义子类型。这里，我仅使用 `okType` 将确认按钮设置为 `"danger"` 类型（红色），这对于确认删除食谱来说似乎很合适。`cancelButtonProps` 属性用于将取消按钮的类型设为 `"text"`，而不是像删除按钮那样的方框按钮。我这样做只是为了让他们彼此区分得更明显。如果点击取消按钮，`Popconfirm` 弹窗会直接消失，不会发生其他事情。但如果点击删除按钮，则会调用 `onConfirm` 指定的函数来执行删除操作。最后，`Popconfirm` 组件内包含一个 `Button` 子组件。这个子组件是触发 `Popconfirm` 弹窗显示的组件（因此它不一定是 `Button`）。这里，我再次将类型设置为 `"danger"`，并且请注意，如果正在添加新食谱，该按钮将被 `disabled`（禁用），因为在这种情况下它没有任何功能。

![](img/491030_2_En_14_Fig12_HTML.png)

一个用于删除现有食谱的对话框截图。选择删除选项后会弹出确认消息。

图 14-12
删除食谱时弹出确认框的样式

最后一个按钮是保存按钮。通过将这个按钮作为 `Form` 的子组件，并将其 `htmlType` 设置为 `"submit"`，点击它时会触发表单提交。由于我们在 `Form` 上定义了 `onFinish` 事件处理器，点击此按钮将导致调用 `handleSave()` 函数。

## 事件处理函数

现在，我们来查看之前略过的事件处理器，首先从 `handleChanges()` 处理器开始：

```
const handleChanges = (changedFields, allFields): void => {
const changedFieldName: string = changedFields[0].name[0];
const locationOfPipe: number = changedFieldName.indexOf("|");
if (locationOfPipe !== -1) {
const aid: any = { ...addIngredientData };
aid[changedFieldName.substring(locationOfPipe + 1)] = changedFields[0].value;
setAddIngredientData(aid)
}
};
```

回想一下，这个函数是通过 `Form` 的 `onFieldsChange` 属性引用的。实际上，只要整个表单中的*任何*字段发生变化，该函数都会被触发。此函数的目的是在用户输入添加食材字段时记录其输入内容，因为否则我们后续将无法获取这些数据。因此，我们首先获取字段的名称。请注意，`changedFields` 参数始终是一个数组，但我们始终只关心第一个元素。获取名称后，我们检查其中是否包含管道符。啊哈！还记得之前提到的吗？这就是我们判断是否需要在此处执行操作的依据！如果没有管道符，则说明不是添加食材字段，我们忽略此事件。如果*确实*是这些字段之一，下一步是获取 `addIngredientData` 对象的克隆。然后，我们可以使用 `substring()` 获取管道符之后的部分名称，这部分就是实际变化的字段名，它恰好也与 `addIngredientData` 对象中的属性名相对应。因此，我们可以使用方括号表示法，用变化字段的值来更新它。最后，调用 `setAddIngredientData()` 并传入新的 aid 对象，将条目保存到本地状态中，以备后用。

而“稍后”实际上就是现在，因为我要立即跳转到 `handleAddIngredient()` 函数，该函数在点击加号图标时被调用：

```
const handleAddIngredient: MouseEventHandler = (): void => {
addIngredientData.name = addIngredientData.name.trim();
setIngredients(ingredients.concat({ ...addIngredientData }));
setAddIngredientData({ name: "", amount: 0, amount_unit: "" })
form.setFieldsValue({ "addIngredient|name": "", "addIngredient|amount": "",
"addIngredient|amount_unit": "" });
};
```

首先，对名称值进行 `trim()` 处理，因为生成购物清单时它实际上会被用作键值，所以我们不希望任何前导或尾随空格影响功能。然后，调用 `setIngredients()`，传入一个通过使用 `ingredients` 数组的 `concat()` 方法合并新食材（存储在 `addIngredientData` 中）而形成的新数组。接着清空 `addIngredientData`，以便用户想要添加另一个食材时能重新开始；同时调用 `form` 引用的 `setFieldsValue()` 方法，传入一个包含三个食材添加字段值的对象，以同样清空它们。这有效地重置了屏幕，使其准备好接受用户可能添加的下一个食材，并且由于 `ingredients` 数组的更新，食材列表将自动重新渲染以包含新食材。

之后，是点击减号图标移除食材时的事件处理函数：

```
const handleRemoveIngredient: Function = (inIndex: number): void => {
const ing: Array = ingredients.filter((v, i) => inIndex !== i );
setIngredients(ing);
};
```

是的，没什么复杂的！我们只需要通过 `filter()` 调用获取一个新数组，过滤掉 `inIndex` 参数指定索引处的食材，然后将 `ingredients` 本地状态设置为该新数组。

接下来是 `handleSave()` 函数：

```
const handleSave = (inValues: any): void => {
setShowSpinner(true);
const recipe: IRecipe = {
name: inValues.name,
description: inValues.description,
rating: inValues.rating,
serves: inValues.serves,
ingredient_set: ingredients.map((inIngredient) => { return {...inIngredient}; })
};
```

当点击保存按钮时，会调用此函数的第一部分。当然，由于我们将要调用服务器，它会显示加载动画，然后创建一个新的食谱对象。这些值取自传入的 `inValues`（由 AntD 提供），它们是 `Form` 中字段的值。不过，`ingredient_set` 属性有所不同。这里，我们需要从 `ingredients` 数组生成一个数组，此时该数组包含了食谱的食材列表。请注意，无论我们是添加还是编辑食谱，情况都是如此。回想一下，在服务器端，更新食谱（就食材而言）是通过移除所有食材，然后添加传入的食材来完成的，因此这里使用相同的逻辑，在两种情况下都能工作。

一旦该对象填充了数据，我们就需要判断是执行添加操作还是更新操作：

```
if (inProps.recipeID === -1) {
(async () => {
const response: any = await axios.post("/api/v1/recipe/", recipe);
gs.recipes.merge([response.data])
notification.success({ message: "Recipe Saved",
description: "The recipe has been saved" });
inProps.setIsEditVisible(false);
})();
```

# React 应用开发实战

当通过 props 传递给 `Modal` 组件的 `recipeID` 为 `-1` 时，表示我们正在执行**添加**操作。这种情况下逻辑相当简单：我们只需利用 IIFE 技巧，通过 Axios 向服务器发起 `async` 调用，在请求体中传入 `recipe` 对象（Axios 会自动将其 `stringify()` 为 JSON 并放入请求体），然后将返回的对象合并到全局状态的 `recipes` 数组中。这会使食谱列表界面自动更新。接着，调用 `notification.success()` 函数通知用户一切按计划进行，最后隐藏 `Modal`。此时用户将回到食谱列表界面，列表中已包含新添加的食谱。

对于**更新**操作，我们会进入 `else` 分支，其逻辑几乎相同，但略有差异：

```javascript
} else {
recipe.id = inProps.recipeID;
(async () => {
const response: any = await axios.put(`/api/v1/recipe/${recipe.id}/`, recipe);
const indexOfRecipeInGSRecipes: number =
getIndexOfRecipeByID(inProps.recipeID, "recipes");
gs.recipes[indexOfRecipeInGSRecipes].set(response.data);
notification.success({ message: "Recipe Saved",
description: "The recipe has been updated" });
inProps.setIsEditVisible(false);
})();
}
```

由于是更新操作，我们需要在 URL 中告知 REST 端点要更新的实体 ID，因此我们从 props 中获取该 ID 并设置到之前创建的 `recipe` 对象上。之后的操作与添加操作基本相同，区别在于：从服务器收到响应后，我们不是向数组添加元素，而是替换数组中已有的食谱对象。因此，我们需要通过 `indexOfRecipeInGSRecipes()` 获取该食谱的索引，然后使用 `set()` 调用进行替换（请记住我们使用的是 Hookstate）。随后显示相应的提示信息，隐藏 `Modal`，用户将再次看到食谱列表界面，且对食谱所做的任何更改都会在界面上反映出来。

最后一个需要查看的事件处理程序，是用户通过之前的 `Popconfirm` 确认删除食谱时执行的处理程序：

```javascript
const handleDeleteConfirm: MouseEventHandler = (): void => {
setShowSpinner(true);
(async () => {
const response: any = await axios.delete(`/api/v1/recipe/${inProps.recipeID}/`);
const indexOfRecipeInGSRecipes: number =
getIndexOfRecipeByID(inProps.recipeID, "recipes");
gs.recipes[indexOfRecipeInGSRecipes].set(none);
const indexOfRecipeInGSMenuItems: number =
getIndexOfRecipeByID(inProps.recipeID, "menuItems");
gs.menuItems[indexOfRecipeInGSMenuItems].set(none);
notification.success({ message: "Recipe Deleted",
description: "The recipe has been deleted" });
inProps.setIsEditVisible(false);
})();
}
```

显示旋转图标后，向服务器发起 DELETE HTTP 请求，URL 中包含来自 props 的 `recipeID`。收到响应后，服务器上的食谱已被删除，因此我们需要处理客户端的数据。首先，获取该食谱在全局状态 `recipes` 数组中的索引。然后，使用 Hookstate 提供的 `set()` 方法，传入 Hookstate 提供的特殊值 `none`。Hookstate 会负责将其从数组中彻底移除。之后还有一项任务：删除任何可能引用该食谱的菜单项。服务器端同样已经完成了这项操作，因此我们需要在客户端同步更新。为此，我们再次使用 `getIndexOfRecipeByID()`，这次首次传入 `"menuItems"` 作为第二个参数。该函数执行相同的操作，但返回的是全局状态中 `menuItems` 数组的索引，而非 `recipes` 数组。有了索引后，我们可以再次将元素 `set()` 为 `none`，显示通知并隐藏 `Modal`。下次用户导航到菜单界面时，该菜单项将消失。至此，我们已经查看了 Fooderator 的所有代码，包括服务端和客户端！

## 建议练习

我相信你已经想到了许多可以增强这个应用的点子，但为了完成上一章的建议，我再给你提一个：实现菜单项中指定客人数量功能的客户端。你需要适当修改编辑对话框，可能还需要修改列表来显示此信息，然后确保将这些信息传递给服务器，并且服务器端代码能正确计算结果。表面上看这是一个相对较小的增强，但要使其正常工作——无论是客户端还是服务器端——都有很多事情要做，所以我认为这对你来说是一个很好的挑战，一定能促进你的学习。

## 总结

在本章中，你接触到了几个新事物。你学习了钩子（hooks），以及它们如何让你在纯函数式组件中使用 React 生命周期。你首次了解了 AntD 组件库，看到了它的一些组件在实际中的应用，并学习了如何使用它构建用户界面。你接触到了 Hookstate，它提供了一种（可以说）更好的方式来处理 React 应用中的状态。你学习了 React Router，以及如何使用它让你的用户以新的方式在应用中导航。最后，你将所有这些整合在一起，为你在上一章构建的 Fooderator REST API 构建了客户端，最终将所有部分组合起来，创建了一个完整的、可运行的（甚至可能是有用的，据我妻子说！）应用。

至此，我们已到达本书的结尾！我希望你阅读愉快，也希望我成功地为你使用现代技术和方法进行全栈开发打下了坚实的基础。当然，还有*大量*的东西需要学习，即使是我们一起探索过的内容，也有许多细节未曾深入涉及（毕竟，我的编辑和出版商只允许我写这么多页！）。但当你更深入地研究我们讨论过的内容，并了解这些激动人心的技术还能为你做些什么时，前方还有一条令人兴奋的道路等着你。

所以，非常感谢你陪伴我走过这段旅程，我们江湖再见……呃，抱歉，一时走神跑到科幻世界里去了。不，等等，你知道吗？我就要这么说！现在你能开始构建的东西，其潜力是无限的……而星星就在天空中……所以，是的，让我们这样结尾：

我们江湖再见，在那些（*现代全栈开发*）的摇滚巨星之中！

# 索引

A

`addContact()` 方法

`addContactToList()` 状态修改器方法

`addMailboxToList()` 方法

AJAX

Android

AntD 数据

`anyMovesLeft()` 函数

`App.tsx` 源文件

组件

菜单屏幕

组件

事件处理器

食谱编辑模态对话框

事件处理器

配料

食谱屏幕

组件

事件处理器

购物清单屏幕

组件

`useEffect` 钩子

原子性、一致性、隔离性、持久性 (ACID)

`AutoSchema` 类

Axios

B

Babel

箭头函数

`.babelrc` 配置文件

浏览器

安装

`npx babel test.js` 命令

`npx` 命令

输出

插件

预设

`env` 预设

`react` 预设

`test.js` 文件

转译器

Babel 加载器

`BannerPlugin`

Base64 编码

`BaseLayout`

`BaseLayout` 组件

`BaseLayout.tsx`

基本可用、软状态、最终一致性 (BASE)

BattleJong

Express 库

游戏设计

麻将连连看布局

消息，完成

消息，匹配

`node` 模块

项目设置

需求

`server.ts`

洗牌棋盘

牌/棋盘布局

`tsconfig.json` 文件

TypeScript

WebSocket

Bundle

Base64 编码

好处

聚合

多个 bundle

C

回调函数

`canTileBeSelected()` 函数

Chrome 开发者工具

基于类的组件

`clearMessages()` 方法

客户端，BattleJong

添加库

断言

攻击牌

`BaseLayout` 组件

`canTileBeSelected()`

代码

控制

`ControlArea.tsx`

自定义类型

游戏状态消息

处理函数

辅助函数

HTML 文档

接口

`main.tsx` 文件

消息

`PlayerBoard` 组件

渲染过程

需求

科幻风格

分数

`send()`

设置项目

`socketComm.ts` 源文件

源文件

状态对象

`state.ts`

`tileClick()`

`tsconfig.json`

TypeScript

CMD 命令

命令行界面（CLI）

`CommonsChunkPlugin`

`componentDidMount()` 方法

`componentDidUpdate()` 方法

`CompressionWebpackPlugin`

计算机科学理论

条件渲染

`config.ts` 文件

`connect()` 函数

`ContactList.tsx` 文件

# A

`contactName` 字段

`contacts.ts` 文件

`Contacts.Worker.addContact()`

`Contacts.Worker.deleteContact()` 方法

`ContactView`

`ContextReplacementPlugin`

`COPY` 命令

`CopyWebpackPlugin`

## 核心 API

`create()` 函数

`create()` 方法

`createState()` 函数

`createState()` 方法

## 跨域资源共享（CORS）

`CSS Grid`

`CSSProperties`

`CSS` 重置

`Curl` 命令

# D

`DBeaver` 社区版

## 装饰器

类装饰器

`experimentalDecorators`

## 表达式

## 工厂函数

`logConstructor()` 函数

运行时构造函数

## 类型

`DefinePlugin`

`delete()` 方法

`deleteContact()` 方法

`deleteMessages()` 方法

## 依赖图

`descriptionValidator()` 函数

`devServer` 属性

`Dialog`

`disableEscapeKeyDown` 属性

名为 `dist` 的目录

## Django

创建应用

创建项目

Web 应用

## Django REST 框架（DRF）

添加端点

创建模型

菜单项

迁移

配方

设置

购物清单

`DllPlugin`

## Docker

附加容器

`BattleJong`

命令

组件

容器

中心

安装

列出镜像

`MailBag`

自有镜像

拉取镜像

搜索镜像

查看容器日志

虚拟机

`Docker RUN` 命令

`Docker` 专用命令

## 文档字符串

## 文档

# E

`emailjs-imap-client` 模块

`EnvironmentPlugin`

兼容 `ES5` 的浏览器

`EslintWebpackPlugin`

`EvalSourceMapDevToolPlugin`

## 事件处理函数

`execute()` 函数

`executemany()` 函数

基于 `Express` 的 `RESTful` 接口

`Express` 库

# F

`Facebook` 开发者

## 反馈组件

文件系统（`fs`）模块

## 飞天面条神教（FSM）

`Fooderator`

目录结构

全局状态

`index.xhtml`

主菜单

`main.tsx`

`package.json`

`webpack` 更改

`Form.Item` 组件

`form.setFieldsValue()` 函数

## 函数式组件

自定义钩子

`Hookstate`

`React Router`

`useEffect` 钩子

`useState` 钩子

## 函数式 React 组件

# G

`gameState` 属性

## 泛型

优势

演示

`echoMe()` 函数

`echoNumber()` 函数

接口

`logTypes()` 函数

`TypeScript`

类型变量

`getContacts()`

`getDerivedStateFromProps()` 方法

`getIndexOfRecipeByID()` 函数

`getMailboxes()`

`getMessageBody()` 因素

`getMessageBody()` 方法

`get()` 方法

`getSnapshotBeforeUpdate()` 方法

`globalState.ts` 文件

谷歌的 `Material` 设计语言

# H

`hideShowPleaseWait()` 状态修改器方法

`Hookstate`

## 热模块替换（HMR）

`HotModuleReplacementPlugin`

`HTML` 文件

`HtmlWebpackPlugin`

`HTTP` 方法

`HTTP` 模块

`HTTP` 响应码

`HTTPS` 模块

## 虚拟机监控器

# I

`IContact` 接口

`IgnorePlugin`

`iListItemButton`

`IMAP` 服务器

`IMAP.ts` 文件

`IMAP Worker` 类

`IMAP.Worker.deleteMessage()`

`IMAP.Worker.getMessageBody()` 方法

`imapWorker.listMailboxes()`

## 立即调用函数表达式（IIFE）

`index.js` 文件

`indexOfRecipeInGSRecipes()` 函数

`IngredientSerializer` 类

`InputProps` 属性

`Instagram`

## 接口

与类

扩展

方法

对象

互联网工程任务组（`IETF`）标准

`ISelectedTile`

`is_valid()` 方法

# J, K

## JavaScript

代码

引擎

`eval()` 函数

语言特性

库

源文件

## JavaScript XML（JSX）

编译

嵌入组件

`JavaScript`

`main.jsx`

`MaterialButton` 组件

嵌套

`React.createElement()`

语法

`JSON`

# L

`LimitChunkCountPlugin`

`listContacts()` 方法

`ListItemAvatar`

`listMailboxes()` 方法

## 加载器

`logConstructorFactory()` 函数

长期支持（`LTS`）

# M

## 麻将

`MailBag`

`app.use()` 函数

消息数组

`BaseLayout`

客户端

`client.connect()` 方法

`connectToServer()` 方法

`CORS`

自定义中间件

环境

错误处理器

`Express` 应用

初探

函数

`IMAP` 服务器工作

`IMAP.ts` 代码

导入

接口

联系人

定义

邮箱

消息

`logLevel` 属性

`main.ts` 文件

## 消息

正文

删除

空消息

列表

发送

## 模块

`MUI`

`NeDB`

解析

`path.join()` 方法

项目设置

需求

`RESTful` 端点

`REST` 函数

`sendMessage()` 方法

`SMTP.Worker`

源文件

`React` 中的状态

静态中间件

## 测试

内容

`curl`

`DELETE` 方法

整体测试

`TLS` 连接

类型

用途

`Worker` 类

`MailBag` 客户端应用

`MailBag` 服务器

## 邮箱

基本需求

客户端项目

删除联系人

删除消息

收件箱按钮

`index.xhtml`

列出邮箱

`main.tsx`

新建联系人按钮

新建消息按钮

源文件概览

邮箱消息列表

`MailboxList.tsx` 文件

`main.css` 文件

`MainLayout.tsx` 文件

`main.tsx`

`map()` 方法

`Material design` 设计语言

`Material design` 设计语言

`messageBody`

`messageFrom`

`MessageList` 组件

`MessageList.tsx` 文件

`messageSubject`

`messageTo`

`MessageView` 组件

`MessageView.tsx`

## 元编程

## 微软技术

`MinChunkSizePlugin`

## 我的世界

`MiniCssExtractPlugin`

## 模块

`modules.exports` 变量

`MUI` 库

# N

## 命名空间

*对比* 类与接口

编译时

创建

定义

导出类与接口

`homeworld` 变量

`IIFE`

导入

`JavaScript` 代码

关键字

`main.js` 文件

嵌套

将单个文件拆分为多个文件

`someFunc()`

`TypeScript` 特有语法

变量与函数

`NeDB`

## 网络请求

`NewContactIcon`

`NewMessageIcon`

## Node

方面

回调函数

创建模块

定义

事件驱动/单线程

`Express` 模块

一流的运行时环境

导入模块

安装

`I/O` 操作

`JavaScript` 运行时

`nodemailer` 模块

`NPM` 项目

`package.json`

`request` 模块

`require()` 函数

`server.js`

服务器

服务器软件琐事

`server_time.js`

启动命令

技术细节

文本编辑器

琐碎练习

`URL`

`V8 JavaScript` 引擎

`Web` 服务器

世界时间 API

`node_modules` 目录

## Node 包管理器 (NPM)

缓存

命令

`dedup` 命令

定义

依赖项

`Express` 模块

模块

`MyFirstNodeProject`

`package.json` 文件

元素

包

发布/取消发布

搜索

更新

包安全

`prune` 命令

`NoEmitOnErrorsPlugin`

`NormalModuleReplacementPlugin`

`NoSQL`

`NPM` 命令

`NpmInstallWebpackPlugin`

`NPM package.json` 文件

## 空值合并

# O

`onChange` 处理函数

`onClick` 处理函数

`onClose` 属性

`on()` 方法

## 可选链

`OS` 模块

# P

`package-lock.json` 文件

`path()` 函数

`Path` 模块

`PHP`

## 插件

“轮询”方法

`Polyfill` 方法

`post()` 方法

`Postman`

`Process` 模块

`ProgressPlugin`

## 属性逐级传递

`ProvidePlugin`

`PWA`（渐进式 `Web` 应用）

## Python

`python.org` 网站

# Q

## 查询字符串模块

# R

## React

动作

优势

`Bookmark` 类

`CDN`

特性

客户端特性

组件生命周期

组件

定义

开发者

`Facebook`

第一个 `React` 应用

`HTML` 文档

`Instagram`

`JSX`

标志

属性（`props`）

默认属性

属性类型

属性的未来

`React.createElement()` 方法

`react-dom` 包

`render()` 方法

质疑

`start()` 函数

## 状态

`Bookmark` 类

回调机制

子元素

构造函数

成员变量

`React.createElement()` 方法

`setState()` 方法

`setState()` 对象

更新函数

## 样式

`Bookmark` 标题

`Bookmark` 组件

定义

对象映射

`React.createElement()`

`styles.js` 文件

## 事物

用途

虚拟 `DOM`

`React` 代码

`React` 组件

`ReactElement`

`React Router`

`README.md` 文件

`createSocketComm()`

`Recipe.objects.all()` 函数

`Recipe.objects.create()` 方法

关系型数据库管理系统 (`RDBMS`)

`render()` 方法

## 表述性状态转移 (REST)

优势

组件

概念

数据格式表示

定义

`HTTP` 方法

响应状态码

`URL`

`require()` 表示法

## REST 端点

联系人

添加

删除

列表

邮箱列表

消息

删除

`getMessageBody()` 函数

列表

发送

`RESTful API`

`round()` 函数

# S

`saveContact()`

## 语义化版本控制

`send()` 方法

`sendMessage()` 状态方法

## 序列化器

`ServerInfo.ts` 文件

`setIngredients()` 状态修改方法

`setState()` 方法

`shouldComponentUpdate()` 方法

`showComposeMessage()`

`showContact()` 方法

`showHidePleaseWait()` 方法

`shuffle()` 函数

## 单页应用 (SPA)

`SMTP` 服务器

`SMTP.ts` 文件

## Source map

`app.js.map` 文件

`Chrome` 开发者工具

代码

关联

示例

`source map` 行

`tsc`

`SourceMapDevToolPlugin`

## 展开运算符

`startupFunction()` 函数

`state.fieldChangeHandler()` 方法

## 有状态组件

`state.setCurrentMailbox()`

`state.showComposeMessage()`

`stillPlaying` 属性

## 严格空值检查模式

“严格类型检查选项”

## 结构化查询语言 (SQL)

# T

`Table` 组件

`TerserPlugin`

## 文本字段

## 第三方库

`tileClick()` 方法

`Toolbar.tsx` 文件

## 传输层安全 (TLS)

## Tree shaking

`tsconfig.json` 文件

`ts-loader`

## 类型“断言”

## 类型转换

## TypeScript

抽象类

操作，游乐场

`alert()` 消息

`app.js` 文件

`app.ts` 文件

参数

箭头函数

优势

块级作用域

类

编译

数据类型

调试

默认参数

解构

`ES6` 特性

特性

函数声明

`getters/setters`

`humanName` 参数

`index.xhtml`

继承

与 `JavaScript`

`let` 和 `const` 关键字

成员可见性

预执行步骤

属性

`sayHi()` 函数

展开运算符

`./src/index.ts`

静态成员

模板字面量

`tsc` 编译器

类型推断

## 类型

`any`

数组

`boolean`

自定义

枚举

函数

`never`

`null`

`number`

对象

`string`

元组

联合

`void`

## 变量声明

版本

`TypeScript` 编译器

# U

`update()` 方法

`updateContact()` 函数

`URL` 模块

`useEffect` 钩子函数

`useState` 钩子

`Utilities` 模块

# V

## 虚拟环境

虚拟机 (`VM`)

# W

## Web 开发

`Webmail` 系统

## Webpack

`webpack.config.js` 文件

`Webpack` 配置

`Webpack` 文档

`Webpack` 初始化过程

`Webpack` 加载器

`Webpack` 监控

`webpack.ProgressPlugin`

`WebSocket` 协议

`WebSockets`

`WelcomeView.tsx`

`Worker.listContacts()` 方法

## 万维网

# X, Y, Z

`XHP`

`XMLHttpRequest` 代码

`XMLHttpRequest` 对象