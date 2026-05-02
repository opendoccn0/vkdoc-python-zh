# 4. 更多内容：React 进阶

在上一章中，我们开始研究 React，这个流行的 JavaScript 应用框架。在那里，你了解了每个 React 开发者都会处理的基本概念。

在本章中，我们将更深入地探讨，了解一些在编写 React 应用时重要的概念。也许最重要的是 JSX，它为我们提供了一种更好的方式（我认为公平地说，在大多数开发者看来）来编写 React 应用。



## 编写 React 代码的更好方式：JSX

JSX，全称 JavaScript XML，是 JavaScript 语言的一种扩展，为语言添加了 XML 语法。从某种意义上说，它允许我们在 JavaScript 中嵌入 XML（或 HTML，至少在概念上 HTML 是 XML 的子集），而无需借助字符串拼接、DOM 方法或 React 函数调用。其核心在于，JSX 旨在让我们能够以比上一章中那些 JavaScript 函数调用更优雅的方式，定义带有属性的树形结构。

如果你回想一下第 [1](http://dx.doi.org/10.1007/978-1-4842-5738-8_1) 章关于组件的讨论，现在你脑海中可能会灵光一闪！React *无非就是*带有属性（props）的（组件）树！

然而，尽管它实际上是 JavaScript 的扩展，但它*并非* JavaScript 的一部分！不，它是一个附加的东西，需要一个预处理步骤，其输出是纯 JavaScript。但我有点操之过急了。我们将在下一节中讨论这个问题！

JSX 出现的原因——除了显而易见的开发者不喜欢像上一章那样将 UI 编码为一系列函数调用之外——是因为 React 团队意识到将渲染逻辑与 UI 逻辑分离是毫无意义的。这是我们长期以来一直在做的事情。例如，你将标记放在 HTML 文件中，但随后（通常）将 UI 逻辑放在 JavaScript 文件中。但这些事物本质上是耦合的。事件如何处理、应用程序状态如何响应用户交互而变化、数据如何准备以进行显示，所有这些都混合在一起，那么按照*技术*界限进行分离真的合理吗？

可以论证，不，这并不合理，而这就是 React 的论点。相反，React 中的划分是基于*关注点*的边界。这就是组件发挥作用的地方：它们分离了 UI 的各种关注点（按钮关注于让用户触发操作，网格关注于显示数据等）。但每个组件都是一个封装的整体：它包含知道如何渲染自身的逻辑，以及知道如何处理可能影响它的各种事件的逻辑。

虽然你完全可以不借助 JSX，仅通过遵循一些架构原则并严谨地编写代码来实现这一切，但可以说，JSX 提供了一种更优雅的方式。而且，特别是由于大多数开发者都有 HTML/JS/CSS 背景，JSX 提供了一种更自然的方式进入 React 世界，让他们不必以 `React.createElement()` 的方式思考，而是采用更接近他们熟悉的方式。

## 好吧，那它到底长什么样？！

那么，JSX 长什么样呢？嗯，这里有一个使用 `MaterialButton` 组件的简单示例（我们假设它是一个真实的组件，并且我们的代码可以使用它，当然，它也可以是任何组件）：

```
const button = 
<MaterialButton color="red" onClick={function() { alert('clicked'); }}>
  Click Me
</MaterialButton>
;
```

嗯？如果你看过 JavaScript（记住，我假设你为了我们的目的已经了解它！），这可能会让你感到不寒而栗，因为显然这不是有效的 JavaScript 语法！你不能像那样设置标记，像那样设置 XML，作为变量的值！除非把它放在引号里变成字符串。

之前，我提到了使用 JSX 必须进行的预处理步骤。简单来说，这一步就是将其编译成标准 JavaScript。但是，在我们讨论这个之前，我们期望最终的 JavaScript 看起来像什么？考虑到我们期望 JavaScript 使用 React，答案是它看起来像这样：

```
React.createElement(
  MaterialButton,
  { color : "red",
    onClick : function() { alert('clicked'); }
  },
  "Click Me"
)
```

现在这应该看起来很熟悉了！

更重要的是，如果你在 JSX 中嵌入组件……

```
const button = 
<MaterialButton color="red" onClick={function() { alert('clicked'); }}>
  <ButtonLabel text="Click Me" />
</MaterialButton>
;
```

你会得到预期的嵌套调用，考虑到 JSX 编译后的结果：

```
React.createElement(
  MaterialButton,
  { color : "red",
    onClick : function() { alert('clicked'); }
  },
  React.createElement(ButtonLabel, { text : "Click Me" })
)
```

好了，这就是最简单的 JSX。但是，显然，如果我们在浏览器中加载它，它会毫不客气地将其吐回来，因为它不是有效的 JavaScript。我们如何从 JSX 获得有效的 JavaScript？要解释这一点，我们得稍微绕个弯，谈谈一个叫 Babel 的东西。

## 稍微绕道进入 Babel 的世界

当 JavaScript 的新版本发布时，浏览器及其使用的 JavaScript 引擎需要时间来跟上。有一段时间，语言中可能有一些很酷的新特性，但你无法使用，否则可能会让一些客户无法运行你的代码（对于使用旧浏览器的用户来说，这当然是事实）。对于支撑 Node 的 JavaScript 引擎也是如此：在引擎更新之前，你可能需要避免使用某些语言特性。有时，特定的浏览器或引擎可能永远不会实现你想要使用的特性，而且试图跟踪你的新代码将在哪些环境中运行、哪些环境中不能运行，很快就会变成一件令人头疼的事情。

举一个具体的例子，考虑这段 JavaScript 代码：

```
const newArray = [ 44, 55, 66].map((num) => n * 2);
```

这段代码在最新版本的 Chrome、Firefox 和 Opera 中可以运行。但在 Internet Explorer 11 中无法运行（而且——万岁！——那个浏览器已经不再使用了！）。如果你的工作要求你支持那个浏览器（你可能还需要支持一段时间），那么如果你真的想这样编写代码，你就会遇到问题。

这是一个长期存在的问题，但 JavaScript 在过去十年左右的时间里发展迅速，因为它的使用量急剧增加，所以这个问题随着时间的推移只会变得更糟。不过，解决方案确实存在：语言中的每个新特性都可以使用早期的语言特性进行重构和编写，通常会有一些妥协，但本质上功能与新特性相同。这种方法通常被称为 *polyfill*。

然而，这并不是一个理想的解决方案，因为这对开发者来说工作量很大，无论是直接工作（开发和测试 polyfill 本身，并确保它在所有目标浏览器中都能工作）还是间接工作（等待其他人完成并发布到全世界）。而且，它几乎总是比在 JavaScript 引擎中本地实现的相同函数性能更差。

这就是 Babel 的用武之地。无需经历这些努力，Babel 允许你使用你想要的新语言特性编写代码。接下来，你通过 Babel 运行该代码，Babel 负责生成适当的 polyfill 代码。Babel 被认为是一个 *transpiler*（转译器），意味着它同时进行转换和编译。这意味着你的工作流程发生了变化：现在有一个步骤必须在实际运行代码之前完成。是的，你仍然可能会发现性能较差，但事实是，Babel 的开发人员相当聪明，因此在大多数情况下，即使有任何性能损失，差异也可能很小。

要使用 Babel，首先必须安装它。不过在此之前，让我们开始一个新项目。选择一个目录，使用所有默认选项 `npm init` 初始化项目。完成后，你可以安装 Babel：

```
npm install --save-dev @babel/core @babel/cli
```

完成后，你将能够运行 Babel。为此，执行命令：

```
npx babel
```



`npx` 命令是较新版本 NPM 附带安装的一个工具。它是一个可执行文件，与 `npm` 可执行文件一同安装，作为一个代理，允许你运行某些包及其提供的 CLI 工具。过去，通常的指导是全局安装 Babel，这会在你的系统中添加相应的路径条目，从而允许你运行它。但现在，通常的建议是将 Babel 安装在项目本地（这样不同的项目可以酌情使用不同版本的 Babel）。但这样做并不会为你提供那些相同的路径条目。这时就需要 `npx` 登场了：它让你无需那些路径条目就能运行这些工具。此外，它甚至可以在不安装包的情况下运行它们！如果你只是想尝试某个东西，或者它是一个你并不想一直安装的一次性工具，这会非常方便。

现在，像这样运行 Babel 还不会产生任何效果。这是因为，首先，你必须告诉它要转译什么。那么，让我们创建一个名为 `test.js` 的文件，并将之前的代码放入其中：

```
const newArray = [ 44, 55, 66].map((num) => n * 2);
```

然后，执行

```
npx babel test.js
```

会发生什么？嗯，呃，实际上还是什么都没发生！Babel 会将文件中的代码回显出来，但没有任何改变，也没有产生任何输出。这是因为在默认情况下，Babel 什么也不做——它不知道如何转换代码。你必须为其添加一些插件来赋予它这种能力。插件定义了将一种语言（或语言的一个版本）转译为另一种语言的规则。如果你想查看所有可用插件的列表，请访问这个网站：[`https://babeljs.io/docs/en/plugins`](https://babeljs.io/docs/en/plugins)。不过，就我们的目的而言，我们只需要一个插件，当然，我们可以用 NPM 来安装它：

```
npm install --save-dev @babel/plugin-transform-arrow-functions
```

现在，还有一步，那就是告诉 Babel 使用这个插件。为此，我们必须再创建一个文件：`.babelrc` 配置文件。其内容应为：

```
{
"plugins": ["@babel/plugin-transform-arrow-functions"]
}
```

设置好之后，Babel 现在就知道在处理我们的文件时要使用这个插件了。如果我们再次执行 `npx babel test.js` 命令，它就会这样做。你将会看到的输出应该是：

```
const newArray = [44, 55, 66].map(function (num) {
return n * 2;
});
```

注意到箭头函数是如何被替换成标准的 `function()` 语法了吗？这就是 Babel 在发挥作用！`plugin-transform-arrow-function` 这个插件，是在你确定要使用箭头函数，但目标 JavaScript 引擎（你的代码要运行的环境）尚不支持它们时使用的（虽然这已经是相当古老的引擎了，但仍有这种情况）。而且，在这种情况下，它替换后的内容对性能应该没有影响，所以这确实是一个非常公平的交换！

你可能希望将输出写入文件而不是控制台，这很简单：

```
npx babel test.js --out-file test_new.js
```

当然，这是一个非常简单的例子，转译前后的代码看起来相当相似。但是，对于更复杂的 JavaScript，差异可能会相当显著。

最后一点，你是否认为，对于每一个你想要转译的 JavaScript 特性，都必须安装一个插件，这可能会很不方便？答案希望是明确的“是”！因此，Babel 提供了*预设*（presets）的概念。这些预设本质上是插件的逻辑分组，可以一次性全部启用。有几个预设，但最常用的两个是 `env` 和 `react`。

`env` 预设允许你在 `.babelrc` 文件中这样做：

```
{ "presets": [
[ "@babel/preset-env", {
"targets" : {
"browsers" : [ "last 3 versions", "safari >= 6" ]
}
}]
]
}
```

这告诉 Babel：“我希望你生成的代码能在所有浏览器的最后三个版本中运行，对于 Safari，支持版本 6 及以上。” Babel 会负责安装相应的插件。另外，如果你在 Node 环境下工作并且不关心浏览器，你可以这样做：

```
{ "presets" : [
[ "@babel/preset-env", {
"targets" : { "node" : "7.00" }
}]
]
}
```

这告诉 Babel 要支持 Node 版本 7 及以上。

要使用这个预设，你需要安装一个单独的包：

```
npm install --save-dev @babel/preset-env
```

一旦完成，并且按照前文所示修改了 `.babelrc`（移除 `@babel/plugin-transform-arrow-functions` 插件），输出现在将会是：

```
"use strict";
var newArray = [44, 55, 66].map(function (num) {
return n * 2;
});
```

这和之前一样，只是现在顶部多了 `"use strict";`，而且关键是，无需明确告诉它要使用哪些插件了！

## 编译 JSX

上一节描述了 `env` 预设，但我提到的 `react` 预设呢？这是能够从我们的 JSX 文件生成普通旧式 JavaScript 的关键。为此，我们必须做一些更改。首先，我们需要安装这个预设：

```
npm install @babel/preset-react --save-dev
```

然后，你需要在 `.babelrc` 中添加一个新的预设，让 Babel 知道如何处理 JSX（以及一些相关的 React 管道）：

```
{ "presets" : [
[ "@babel/preset-react" ]
]
}
```

注意

你只需要 `react` 预设，不需要 `env` 预设，所以如果你正在跟着操作，你可以从 `package.json` 中移除 env 依赖。不过，把它留在那里也无害，所以完全取决于你。

现在，将 `test.js` 文件重命名为 `test.jsx`，并将其内容替换为之前的 JSX：

```
const button = 
Click Me
;
```

完成这些任务后，你现在可以对 `test.jsx` 文件运行 Babel，就像之前对 `test.js` 文件所做的那样，但现在输出应该类似于这样：

```
const button = /*#__PURE__*/React.createElement(MaterialButton, {
color: "red",
onClick: "alert('clicked');"
}, "Click Me");
```

正如预期的那样，我们从 JSX 中得到了一些普通的旧式 JavaScript，而且，它看起来就像我们在前一章中编写的那种 JavaScript！

你看到的那个古怪的注释是 Babel 添加的一个特殊标记，用于指示这里的函数是*纯函数*，意味着它没有副作用。这对于一个叫做*摇树优化*（tree shaking）的概念很有用，它是指工具（如 Uglify 或 babel-minify）能够遍历你的所有代码并移除任何“死”代码，即实际上不需要的代码。当我们使用像 Webpack 这样的工具时，这一点就会发挥作用，你将在后续章节中了解到这个工具。这些工具在没有这种标记注释的情况下也能工作，但它为它们提供了有用的提示，使它们更高效，或许总体上能更好地完成工作。简而言之，只需在心理上忽略这些注释，因为它们不是为你准备的（而且，事实上，你通常不会去看像 Babel 这样的工具的输出，因为它很少对你有好处——毕竟，那不是*你*写的代码！）。



## 现在，整合所有内容

既然我们已经了解了 JSX 是什么、它的语法形式，以及如何将其编译为有效的 JavaScript，那么现在就把所有碎片拼凑起来吧！这里，我们将采用上一章中非常简单的示例，并用 JSX 重写它。

首先，取出上一节创建的那个简单项目，并将 `test.jsx` 重命名为 `main.jsx`。这是我们的源文件，它将被编译成纯 JavaScript。但是，要使用最终产物，我们还需要一个 HTML 文件。因此，创建一个名为 `index.xhtml` 的文件，并将以下内容插入其中：

```

Intro To React

```

这与你在上一章中看到的内容基本相同，只是去掉了所有 React 代码。取而代之的是，我们导入了一个尚不存在的 `main.js` 文件。

那么，现在就来生成这个 `main.js` 文件吧！首先，我们需要一些 JSX 来编译成它。为此，将 `main.jsx` 的内容替换为以下代码：

```
function start() {
class Bookmark extends React.Component {
constructor(props) {
super(props);
console.log("Bookmark component created");
}
title = this.props.title;
titleStyle = { color : "red" }
render() {
return (

{this.title}

{this.props.description}

{
this.title = this.title + "-CHANGED";
this.setState({});
}}>
Click me

);
}
}
ReactDOM.render(

Bookmarks

,
document.getElementById("mainContainer")
);
}
```

我所做的只是将上一章最终示例的代码拿过来，并把所有 `React.createElement()` 调用替换为等价的 JSX。我在自定义 Bookmark 组件的定义以及 `ReactDOM.render()` 中创建的组件树中都进行了替换。希望你会同意，这样看起来更简洁，也更容易理解。

完成这些之后，现在我们可以编译 JSX 了：

```
npx babel main.jsx --out-file main.js
```

哦，不过如果你现在就这样做，会看到一个错误信息：*“Support for the experimental syntax ‘classProperties’ isn’t currently enabled.”* 要解决这个问题，我们需要安装另一个 Babel 插件来提供对该语言特性的支持：

```
npm install --save-dev @babel/plugin-proposal-class-properties
```

我们还需要告诉 Babel 使用它，因此在 `.babelrc` 中添加一条配置：

```
{
"presets": [ "@babel/preset-react" ],
"plugins": [ "@babel/plugin-proposal-class-properties" ]
}
```

完成之后，编译应该会成功，我们就会得到一个可以使用的 `main.js` 文件。该文件的内容应该类似于这样：

```
function _defineProperty(obj, key, value) { if (key in obj) { Object.defineProperty(obj, key, { value: value, enumerable: true, configurable: true, writable: true }); } else { obj[key] = value; } return obj; }
function start() {
class Bookmark extends React.Component {
constructor(props) {
super(props);
_defineProperty(this, "title", this.props.title);
_defineProperty(this, "titleStyle", {
color: "red"
});
console.log("Bookmark component created");
}
render() {
return /*#__PURE__*/React.createElement("li", null, /*#__PURE__*/React.createElement("h2", {
style: this.titleStyle
}, this.title), /*#__PURE__*/React.createElement("a", {
href: this.props.href
}, this.props.description), /*#__PURE__*/React.createElement("button", {
onClick: () => {
this.title = this.title + "-CHANGED";
this.setState({});
}
}, "Click me"));
}
}
ReactDOM.render( /*#__PURE__*/React.createElement("div", null, /*#__PURE__*/React.createElement("h1", null, "Bookmarks"), /*#__PURE__*/React.createElement("ul", null, /*#__PURE__*/React.createElement(Bookmark, {
title: "Etherient",
href: "https://www.etherient.com",
description: "The home page of Etherient"
}), /*#__PURE__*/React.createElement(Bookmark, {
title: "Frank's Site",
href: "https://www.zammetti.com",
description: "The web home of Frank W. Zammetti"
}))), document.getElementById("mainContainer"));
}
```

嗯，这和我们上一章写的不完全一样，对吧？但它在高层面上*确实*有些相似，而这才是关键，因为它证明了我们的 JSX 被编译成了正确使用 React 的纯 JavaScript。现在，如果你在浏览器中加载 `index.xhtml`，应该会看到与上一章示例相同的界面，包括按钮点击事件处理。

简而言之，这就是 JSX！

注意

我忘了提一件事，你从第 3 章开始就看到了：这些 HTML 文件中用于 script 标签的那些 unpkg URL。`unpkg.com` 是一个快速、全球性的内容分发网络（CDN），服务于 `npmjs.org` 上的所有内容。你可以使用如下格式的 URL 快速轻松地从任何包中加载任何文件：`unpkg.com/:package@:version/:file`，这非常方便，尤其是在开发初期，你可能只想有一个单独的 HTML 文件并随意摆弄时。



## Props 何去何从？

JSX 让我们能够像使用直接的 `React.createElement()` 调用一样轻松（甚至可能更轻松）地将 props 传递给组件。你在之前设置 `MaterialButton` 颜色时已经见识过了。但是，当 prop 的值不是那样静态时该怎么办呢？这时 prop 表达式就派上用场了。下面是一个传递 prop 的例子，这里我们将一个变量颜色传递给之前的 `MaterialButton` 组件：

```
const buttonColor = "red";
const button = <MaterialButton color={buttonColor}>Click Me</MaterialButton>;
```

现在，当创建 `MaterialButton` 组件时，`buttonColor` 变量的值将作为 `color` prop 的值传递。

花括号内可以包含任何有效的 JavaScript 表达式，因此我们可以这样做：

```
color={buttonColor + "Alt"}
```

你也可以使用表达式传递字符串字面量。所以，`color="red"` 等同于 `color={"red"}`。除非你想一致地使用表达式表示法，否则没有真正的理由偏好其中一种。React 和 JSX 对此并不在意。

还要注意，如果你不为 JSX 语法中的 props 传递任何值，它们将默认为 true。所以，`<MaterialButton enabled />` 等同于 `<MaterialButton enabled={true} />`。

当你想要将现有对象的所有属性作为 props 传递给组件时，也可以对 prop 值使用展开运算符。例如：

```
<MaterialButton color="red" enabled={true} />
```

你可以使用展开运算符以不同的方式编写：

```
const props = { color : "red", enabled : true };
<MaterialButton {...props} />
```

如果你有多个需要动态设置的 prop 值，并且需要在组件构建之前在代码的其他地方“计算”这些值，这会很方便。

## 默认 Props

回想一下之前，实际上是在上一章，我说过父组件总是将 props 向下传递给它们的子组件，然后子组件可以随意使用它们（或者根本不使用——完全由它们决定！）。这在大多数情况下都很好，但如果一个组件没有将特定的 prop 向下传递给子组件会发生什么？没有什么强制要求父组件必须将*所有* props 都传递给它的子组件，所以这种情况是有可能发生的。

你可以做的一件简单事情是，在子组件中，像这样：

```
class Bookmark extends React.Component {
  constructor(props) {
    super(props);
    console.log("Bookmark component created");
  }
  title = this.props.title;
  titleStyle = { color : "red" }
  render() {
    return (
      <div>
        <div style={this.titleStyle}>{this.title}</div>
        <a>{this.props.description || "Unknown"}</a>
        <a onClick={() => {
          this.title = this.title + "-CHANGED";
          this.setState({});
        }}>Click me</a>
      </div>
    );
  }
}
```

看看那里的 `<a>` 元素。注意到定义元素文本的表达式中的 `||` 了吗？如果父组件没有在 props 中传递 `description`，那么像这样使用或运算符将导致 `<a>` 的文本为“Unknown”。

虽然这可行，但在各处散布或运算符并不能使代码变得整洁，React 也意识到了这一点。因此，你可以改用 `defaultProps` 属性。这是 React 在组件类上提供的一个特殊属性，你可以在其中定义 props 的默认值：

```
class Bookmark extends React.Component {
  constructor(props) {
    super(props);
    console.log("Bookmark component created");
  }
  static defaultProps = { description : "Unknown" };
  title = this.props.title;
  titleStyle = { color : "red" }
  render() {
    return (
      <div>
        <div style={this.titleStyle}>{this.title}</div>
        <a>{this.props.description}</a>
        <a onClick={() => {
          this.title = this.title + "-CHANGED";
          this.setState({});
        }}>Click me</a>
      </div>
    );
  }
}
```

这里，我们回到像之前一样在 `<a>` 定义中直接引用 `this.props.description`，但现在构造函数后面的 `defaultProps` 定义在父组件没有向下传递 `description` 时提供了“Unknown”值。你可以通过这种方式为所有 props 或你想要的任何子集提供默认值。这是一个方便的功能，可以使代码更加整洁，因此通常定义 `defaultProps` 是个好主意。请记住，如果你不这样做并且某个 prop 没有被传递，它的值将是 `undefined`。这在某些用法中可能没问题，但并非所有情况都如此（例如，确实，我们不想在那个 `<a>` 元素的文本中显示“undefined”）。

## 类型化 Props

在接下来的两章以及本书的剩余部分中，我们将不再像迄今为止的所有示例那样使用 JavaScript 编写代码，而是使用 TypeScript。这并不是要超前，但 TypeScript 为通常无类型的 JavaScript（嗯，更准确地说应该是弱类型，但在很大程度上，这种区别并不重要）添加了数据类型的概念。

然而，即使你想坚持使用普通的旧 JavaScript，拥有某种数据类型的概念通常也是一件非常好的事情。想象一下，如果你有一个组件上的 prop 期望一个数字，它可能用这个数字进行一些计算，然后显示输出。如果你错误地传递了一个字符串会发生什么？嗯，React 及其底层的 JavaScript 会尽力处理你给它们的东西。在某些情况下，你可能会得到一个有效的结果显示。但在其他情况下，底层发生的类型强制转换可能会导致一个无意义的答案（这是经典的 JavaScript 面试题：7+7 和 7+”7” 的区别是什么，它们各自的结果是什么——如果你不知道每个会产生什么结果，请现在就去试试，然后去阅读关于类型强制转换的内容，因为这是你在进行 JavaScript 开发时通常需要了解的东西）。

为了避免这种情况，React 引入了一种叫做 `propTypes` 的东西。这类似于 `defaultProps`，它是组件类的另一个属性，但这次它用于告诉 React 你的 props 的类型。如果你在运行时传递了错误的类型，React 会向 JavaScript 控制台输出一条有用的消息。

要使用它，你必须做两件事。首先，将 `propTypes` 添加到组件类中：

```
function start() {
  class Bookmark extends React.Component {
    constructor(props) {
      super(props);
      console.log("Bookmark component created");
    }
    static propTypes = { description : PropTypes.number };
    title = this.props.title;
    titleStyle = { color : "red" }
    render() {
      return (
        <div>
          <div style={this.titleStyle}>{this.title}</div>
          <a>{this.props.description}</a>
          <a onClick={() => {
            this.title = this.title + "-CHANGED";
            this.setState({});
          }}>Click me</a>
        </div>
      );
    }
  }
  ReactDOM.render(
    <div>
      <Bookmark title="Bookmarks" description="Some description" />
    </div>,
    document.getElementById("mainContainer")
  );
}
```

这里，为了证明这一点，我做了一件有点傻的事情：我将 `description` prop 的类型定义为数字。这在上下文中没什么意义，但它足以演示这是如何工作的。

但是，如果你编译并尝试使用它，你会遇到一个错误，因为 `PropTypes` 是未知的，而这个值正是告诉 React prop 类型的东西。所以，我们需要导入它。你只需要在 `index.xhtml` 文件中添加一个 `<script>` 标签：

```
<!DOCTYPE html>
<html>
<head>
  <title>Intro To React</title>
  <script src="https://unpkg.com/prop-types@15.6/prop-types.js"></script>
</head>
<body>
  <div id="mainContainer"></div>
  <script src="index.js"></script>
</body>
</html>
```

`PropTypes` 是在一个单独的模块中提供的，所以这就是我们需要导入的。完成这两件事后，在你编译 JSX 文件并在浏览器中打开 HTML 页面后，你将在开发者工具控制台中看到以下错误：

```
react.development.js:1818 Warning: Failed prop type: Invalid prop `description` of type `string` supplied to `Bookmark`, expected `number`. in Bookmark
```



完美！React 能够识别 `description` 属性的类型，并在我们传入字符串而非数字时发出警告。这使得发现一些原本难以追踪的 bug 变得非常容易，因此，始终为你的自定义组件提供 `propTypes`（与 `defaultProps` 一起）通常是一个好建议。

截至目前，大约有二十多种 prop 类型可用，你可以在此处找到它们的列表：[`https://reactjs.org/docs/typechecking-with-proptypes.xhtml`](https://reactjs.org/docs/typechecking-with-proptypes.xhtml)。这些类型实际上是函数，被称为验证器。因此，你完全可以自行添加，只需将它们附加到 `PropTypes` 类上，或者更常见的是，直接在 `propTypes` 中传入一个函数：

```
static propTypes = { description : descriptionValidator };
```

`descriptionValidator()` 函数将接收 props 集合、被验证的 prop 名称以及组件名称。如果它返回 `null`，则 React 认为一切正常；否则，该函数将返回一个描述问题的 `Error` 对象（由 `PropTypes` 模块提供的另一个类）。

注意

有一个值得特别提及的是 `PropTypes.element.isRequired`。这告诉 React，你的组件需要且仅需要一个子组件。这种情况相当常见，因此我想特别提一下。

组件生命周期
关于 React，我想讨论的最后一个主题是组件生命周期。你已经见过其中一个：`render()` 方法。但是，虽然 `render()` 确实是我们通过组件最终想要达到的目标，但它并非全貌。

每个 React 组件都会按照一个明确定义的顺序经历一系列不同的阶段，如图 4-1 所示。

![](img/491030_2_En_4_Fig1_HTML.png)

一个 React 组件的流程图。它有 3 列：挂载、更新和卸载，分别以 componentDidMount、componentDidUpdate 和 componentWillUnmount 结束。这些阶段是：渲染、预提交和提交。

图 4-1
React 组件的生命周期事件

按顺序，在初始构建期间，顺序如下：

1.  组件类的构造函数被调用。这应该很明显：毕竟它是一个 JavaScript 类，如果定义了构造函数，那么它总是首先被调用（如果没有指定构造函数，则会调用一个自动添加的构造函数）。

2.  `getDerivedStateFromProps()` 方法被调用。它负责返回一个对象来更新状态，如果没有要更新的内容则返回 null。这在组件的初始构建期间被调用，称为“挂载”，因为此时组件被构建，当然，也是它被添加或“挂载”到虚拟 DOM 的时候，并且在后续更新期间也会被调用。

3.  `render()` 方法被调用。你已经知道这个了！

4.  `componentDidMount()` 方法在组件被插入到虚拟 DOM 后立即被调用。你可以在这里进行需要实际 DOM 节点的初始化。

在更新期间，顺序如下：

1.  `getDerivedStateFromProps()` 方法被调用。

2.  `shouldComponentUpdate()` 方法被调用。其结果告诉 React，组件的输出是否受当前状态或 props 变化的影响。默认情况下，自动提供的方法会在每次状态变化时重新渲染，除非你有充分的理由不这样做，否则你应该依赖此功能。

3.  `render()` 方法被调用。

4.  `getSnapshotBeforeUpdate()` 方法被调用。此方法的作用是在渲染输出提交到 DOM（可能会改变它）之前，从 DOM 中捕获一些信息，比如滚动位置。与 `shouldComponentUpdate()` 类似，大多数时候，你应该让此方法的默认版本自行处理。

5.  最后，`componentDidUpdate()` 方法被调用。诸如为需要显示的数据发起网络请求等操作通常在此处进行。但如果你不需要，可以忽略它。

你可以根据需要覆盖这些方法中的任何一个，或者一个都不覆盖（当然，除了 `render()`，你*必须*覆盖它）。

注意

还有少数其他可用的方法，但它们现在被视为遗留方法，不鼓励开发者使用，因此我在此不再描述。不过我想提一下，以防你看到使用它们的代码，你会意识到这可能是有效的代码，但不再是应该遵循的代码，而且，很有可能，当 React 未来更新完全移除对这些生命周期事件的支持时，这些代码将会被破坏。

总结
在本章中，你了解了更多 React 概念，包括 JSX、组件生命周期、PropTypes 和默认 props。伴随着 JSX，你还简要了解了 Babel。这为你提供了使用 React 所需的所有工具，为后续的应用程序代码做好了准备。
但在应用列车离站之前，还有一个预备主题需要了解，那就是从 JavaScript 迁移到 TypeScript。

5. 构建坚实基础：
TypeScript

在前四章中，我们研究了 Node 和 React，在这两者中，你都看到了用 JavaScript 编写的代码。这完全合理，因为 Node 使用 Google 的 V8 JavaScript 引擎来执行代码，而 React（至少通常）用于创建基于浏览器的应用程序，而浏览器使用 JavaScript（当然还有 HTML 和 CSS）。
但是，至少可以说，有一个更好的选择，它克服了 JavaScript 的许多已知缺点，使基于 JavaScript 的应用程序代码更健壮、更易于维护。这个选择就是 TypeScript，在本章和下一章中，我将向你介绍与这个已成为当下最热门语言之一相关的核心概念。

与 Node 和 React 一样，本章和下一章并非对该主题的详尽讨论。你不会学到 TypeScript 提供的每一个细节。但这些章节将奠定基础。后续概念将在必要时在后续章节的上下文中介绍。



什么是 TypeScript？
大约在 2010 年 10 月，微软开始意识到，JavaScript 虽然变得非常流行，但存在若干缺陷，这些缺陷常常导致开发者编写出更容易出错的代码。在微软内外一些人看来，JavaScript 对于当时用它构建的项目来说，还不够成熟。

因此，微软启动了一个内部项目，旨在解决他们以及许多其他人认为的 JavaScript 存在的问题。2010 年 10 月，他们公开了这个项目，并将其命名为 TypeScript。

TypeScript 可以被看作是 JavaScript 的一种包装器或扩展。需要记住的一个关键点是，所有有效的 JavaScript 代码*也*是有效的 TypeScript 代码。然而，TypeScript 在 JavaScript 的基础上增加了新特性，正如其名，最关键的特性就是数据类型。这是一个显著的优势，因为它允许 IDE 和其他开发者工具为开发者提供 IntelliSense（智能提示），即在特定情况下允许哪些类型的提示。由于 JavaScript 及其松散类型的特性，很容易出错，例如，在需要数值的地方传入了字符串。使用 TypeScript，这类错误可以被各种工具快速轻松地发现，并且需要记住的关键点是，这些问题是在编译时被捕获的，而不是像 JavaScript 那样在运行时才暴露——我在这里透露了一个相当重要的信息：与直接执行的 JavaScript 不同，处理 TypeScript 时*确实*有一个编译步骤。

在接下来的七年里，微软不断演进这门语言，增加了更多特性，使 TypeScript 更加强大。

快进到今天，TypeScript（在撰写本文时为 4.7.4 版本）已成为构建（主要是）面向 Web 应用程序的最流行语言之一。

然而，正如我之前提到的，TypeScript 与 JavaScript 的一个关键区别在于，你不能在浏览器或 Node 中直接运行 TypeScript 代码，至少不能原生运行。浏览器和 Node 都不理解 TypeScript；它们只理解 JavaScript。因此，在使用 TypeScript 时，有一个预执行步骤：你必须编译 TypeScript。我们可以想象有一天，也许浏览器和 Node 会原生支持 TypeScript，无需编译，但无论那一天是否会到来，反正不是今天！所以，目前 TypeScript 必须被编译，或者如常说的*转译*成 JavaScript 才能执行。

当 TypeScript 被编译成 JavaScript 时，所有 TypeScript 特有的部分都会被剥离，只留下纯正的旧版 JavaScript。例如，数据类型纯粹是开发时的构造。一旦编译完成，它们就消失了。但是，由于它们在开发期间存在，编译器会在那时标记出类型相关的错误，而不是像通常的 JavaScript 那样在运行时才发现。

除了类型之外，TypeScript 的另一个巨大优势是它支持更现代的 JavaScript 语言特性，但可以将其编译成旧版本的 JavaScript。这意味着你可以使用箭头函数和 async/await 等新特性，即使在原生不支持它们的浏览器中也可以，因为编译器会生成代码，以浏览器能理解的旧版 JavaScript 方言为你实现这些特性。在上一章中，我们讨论了 Babel，从实际意义上讲，TypeScript 编译器（我们很快会讨论）在这方面做了与 Babel 相同的事情（TypeScript 也可以并且确实为语言增加了特性，甚至包括一些永远不会出现在 JavaScript 本身的特性）。

**深入实践**

现在你已经对 TypeScript 有了大致了解，让我们直接进入正题，看看它的实际应用！为此，我们将首先利用 TypeScript 主页 typescriptlang.org 上的一个工具，叫做“游乐场”。你可以在 typescriptlang.org/play 找到它，在这个游乐场里，你可以随意输入下面提供的 TypeScript 代码并执行。这是体验这门语言的好方法，也方便我作为作者，在需要安装任何工具之前，让你先睹为快！

在图 5-1 中，你可以看到输入示例代码后的样子。

![](img/491030_2_En_5_Fig1_HTML.png)

TypeScript 页面的截图。它有一个对话框，显示文本“hello”以及“ok”选项，背景中有代码。

**图 5-1**
TypeScript 在游乐场中的实际运行！

在这张图中，我已经执行了代码，你可以在左侧看到。有几件事需要注意。首先，看到 `humanName` 参数下面的红色波浪线了吗？
如果你将鼠标悬停在其上，它会告诉你 `humanName` 隐式具有 `any` 类型。我们稍后会讨论这意味着什么，但现在只需意识到 TypeScript 游乐场正在实时检查你的代码，并指出你尚未为该参数指定类型（这可能是也可能不是错误，这就是为什么尽管被标记，你仍然可以执行这段代码）。关键点在于，它在你运行代码之前就完成了这项工作。这就是类型和 TypeScript 本身的意义所在！

然而，与类型相关的更大问题可能是，你会注意到 `alert()` 消息并没有达到预期效果，至少基于你对 `sayHi()` 函数目的的合理推断来看是这样。它的本意是按姓名问候某人，但在这个例子中，我们向它传递了一个对象。JavaScript 当然不在乎，没有任何东西告诉它 `humanName` 应该是一个包含人名的字符串，所以它只是泛泛地生成了一个包含传入对象的 `alert()` 消息，在这种情况下，这并没有提供任何特别有用的信息，也绝对不是我们真正想要它产生的结果。

不过，使用 TypeScript，我们可以解决这个问题！为此，我们给参数添加一个所谓的*类型注解*，将 `sayHi()` 函数的定义改为：

```
function sayHi(humanName: string) {
```

冒号后面的值就是类型注解，这是你在 TypeScript 代码中会反复看到的秘诀。做了这个更改后，重新运行示例，`humanName` 参数上的红色波浪线就会消失——因为我们现在告诉了 TypeScript 我们期望它是什么类型——但现在，我们会在传递给 `sayHi()` 的整个对象下方看到一条红色波浪线。如果你将鼠标悬停在其上，会看到消息：“类型‘{ humanName: string }’的参数不能赋给类型‘string’的参数。” TypeScript 毫不含糊地告诉我们，不能将一个对象传递给期望字符串的函数。很酷，对吧？

当然，如果我们把对 `sayHi()` 的调用改为：

```
sayHi("Luke Skywalker");
```



那么 `alert()` 会精确显示我们期望的内容：“Hello, Luke Skywalker!”
关于这个简单示例，还有几点需要注意：TypeScript 似乎根据对象的错误信息，已经知道传递给 `sayHi()` 的对象的 `humanName` 属性值是字符串，即使我们没有明确告知它。这种隐式类型被称为*类型推断*，只要你一次性声明并初始化一个变量（显然，这也适用于这里的对象属性），TypeScript 就会进行推断。不过，如果你声明了一个变量但没有初始化，或者函数参数没有指定类型，那么 TypeScript 会假定一个特殊类型：`any`。这实际上模拟了 JavaScript 的工作方式，即变量或参数可以随时接受任何类型的值。

如果你认为使用 TypeScript 却只使用 `any` 类型引用有点愚蠢，那你是对的！通常来说，在 TypeScript 中，你应该始终声明你的类型。事实上，即使是在一条语句中声明并初始化，声明类型可能仍然是个好主意。在某些情况下，使用 `any` 是有意义的，但你应该明确地做出这个决定（是的，你可以明确地将一个变量或参数声明为 `any` 类型）。

超越 Playground
现在，Playground 是一个有用的工具，但显然你不会用它来开发真正的应用程序。相反，你需要能够在自己的机器上编译和执行 TypeScript 代码，这时你的新好朋友——`tsc`（TypeScript 编译器）就登场了！

安装它很简单，使用我们的好朋友 NPM：

```
npm install typescript
```

像往常一样，你可以选择本地安装还是全局安装（记住，添加 `-g` 参数会全局安装一个 NPM 包）。无论哪种方式，这都会安装几个与 TypeScript 相关的东西，但我们这里关心的关键是 `tsc`，即编译器，它是处理 TypeScript 代码的一站式工具。它可以充当任务运行器和打包器，并且可以像之前提到的那样取代 Babel。

使用它非常简单：你只需要执行 `tsc` 并告诉它要编译哪个文件，方法如下：

```
tsc 
```

请注意，你必须使用 npx 来执行它：

```
npx tsc 
```

让我们来试试看！打开命令行，导航到一个空目录。安装 TypeScript，然后创建一个名为 `index.xhtml` 的新文件，内容如下：

现在，创建一个名为 `app.ts` 的文件，并在其中放入我们刚才在 Playground 上执行的代码。

完成后，使用 `tsc` 命令（或等效的 npx 命令）编译它：

```
tsc app.ts
```

之后，在你最喜欢的浏览器中加载 `index.xhtml`，你应该会看到 `alert()` 消息，就像在 Playground 上一样。
如果你查看目录，会发现创建了一个 `app.js` 文件。这就是你编译后的代码，然后由 `index.xhtml` 加载（注意，我们不会在 `index.xhtml` 中加载 `app.ts`，因为浏览器不知道如何处理它）。

查看 `app.js`，你可以看到 tsc 从你的代码中生成了什么：

```
function sayHi(humanName) {
alert("Hello, " + humanName + "!");
}
sayHi("Luke Skywalker");
```

在这个简单的例子中，唯一的实际区别是 `humanName` 的类型信息被剥离了，这证实了我之前所说的：类型仅用于开发时，而非运行时。

配置 TypeScript 编译
现在你已经了解了如何安装和使用 `tsc`，让我们再多谈谈它以及 TypeScript 项目。
通常，你的项目会比仅仅编译一个文件要复杂一些。通常，你会有多个 `.ts` 文件需要编译。你可以在命令行中将所有文件名传递给 `tsc`，但这很快就会变得繁琐。相反，你可以创建一个名为 `tsconfig.json` 的文件，它允许你定义项目并配置 `tsc` 的工作方式。

不过，你不需要手动编写这个文件！`tsc` 工具自带一个方便的选项 `-init`，它会为你创建一个基本的 `tsconfig.json` 文件。继续，在与上一节相同的目录中，运行

```
tsc -init
```

你会发现已经创建了一个 `tsconfig.json` 文件。就 `tsc` 而言，该文件的存在实际上使这个目录成为 TypeScript 项目的根目录。
这带来的首要好处之一是，现在你可以不带任何参数地执行 tsc，它会忠实地编译当前目录及其子目录中的任何 `.ts` 文件。这已经值得一试了，对吧？
正如你之前所见，`tsconfig.json` 文件不是必需的，它里面也没有必需的元素。然而，它确实提供了大量选项来配置你的项目。我不会在这里一一介绍，但你可以在 [`typescriptlang.org/docs/handbook/tsconfig-json.xhtml`](https://www.typescriptlang.org/docs/handbook/tsconfig-json.xhtml) 在线查看所有可用选项。

不过，在接下来的章节中，我会根据需要介绍一些选项，但大多数情况下，将使用默认选项。实际上，当你运行那个 `init` 命令时，只启用了以下选项（括号中显示的是它们的默认值）：

*   **target (es2016)** – 指定生成的 JavaScript 将遵循的 ECMAScript (JavaScript) 目标版本：es3、es5、es2015、es2016、es2017、es2018、es2019 或 esnext。

*   **module (commonjs)** – 指定将使用的模块加载器系统（模块和加载器将在下一章讨论）：none、commonjs、amd、system、umd、es2015 或 esnext。

*   **strict (true)** – 启用所有严格的类型检查选项。

*   **esModuleInterop (true)** – 启用生成互操作代码，允许通过为所有导入创建命名空间对象来实现 CommonJS 和 ES 模块之间的互操作性。

*   **forceConsistentCasingInFileNames** – TypeScript 遵循其运行所在文件系统的大小写规则。如果一些开发人员在区分大小写的文件系统中工作，而另一些不是，这可能会出现问题。如果一个文件试图通过指定 `./FileManager.ts` 来导入 `fileManager.ts`，该文件在不区分大小写的文件系统中会被找到，但在区分大小写的文件系统中则不会。当设置此选项时，如果程序试图以与磁盘上不同的大小写形式包含文件，TypeScript 将发出错误。



*   **skipLibCheck** – 跳过对声明文件的类型检查。这可以节省编译时间，但会牺牲类型系统的准确性。例如，两个库可能以不一致的方式定义了同一类型的两个副本。TypeScript 不会对所有 `.d.ts` 文件（这些文件定义了你可能在自己的代码中使用的库的类型）进行全面检查，而是只对你应用程序源代码中具体引用的代码进行类型检查。你可能考虑使用 `skipLibCheck` 的一个常见情况是，当你的 `node_modules` 中存在某个库的类型的两个副本时。在这些情况下，你应该考虑使用像 yarn 的 `resolutions` 这样的功能来确保你的依赖树中只有一个该依赖项的副本，或者通过理解依赖解析来研究如何确保只有一个副本，从而在不使用额外工具的情况下解决问题。另一种可能的情况是，当你在 TypeScript 版本之间进行迁移，并且这些更改导致 `node_modules` 和 JS 标准库中出现你不想在 TypeScript 更新期间处理的破坏性变更时。

截至撰写本文时，这些是默认启用的唯一选项，其他所有选项都被注释掉了（不过，它们实际上*确实*存在，所以你不必去查找所有内容，如果你需要，大部分内容就在那里）。正如我提到的，默认情况下，如果存在 `tsconfig.json` 文件，`tsc` 会编译当前目录及其子目录中的所有文件（如果需要）。但是，如果你知道需要跳过特定文件，可以添加 `exclude` 元素，然后列出不编译的文件。你也可以使用 `files` 元素显式地包含某些内容。这些可能是另外两个最常用的选项，因此我在这里提及它们。

核心要点：类型

现在，让我们进入 TypeScript 的主要部分，讨论它支持的各种类型。如前所述，类型使用 `:<type>` 语法声明。这可以在函数声明中用于给参数指定类型：

```
function sayHi(humanName: string) {
```

你也可以声明函数返回的类型：

```
function concatStrings(str1: string, str2: string): string { }
```

当然，它也可以用在变量声明中：

```
let a: string = "Hello";
```

在所有情况下，它只是一个冒号，后跟一种支持的类型，我们现在就来了解一下。

字符串

你已经见过 `string` 类型几次了，它与 JavaScript 中的普通字符串没有区别：

```
const bestShowEver = "Babylon 5";
```

如前所述，TypeScript 会自动推断 `bestShowEver` 的类型为 `string`，这意味着以下代码会导致编译错误：

```
bestShowEver = 42;
```

但是，正如我之前所说，最好（几乎总是）显式声明类型：

```
const bestShowEver: string = "Babylon 5";
```

现在没有任何悬念了：`bestShowEver` 是一个 `string`，仅此而已！

数字

TypeScript 提供了一个单一的 `number` 类型。TypeScript 中没有整数与浮点值之分；它们都只是 `number`。所以你可以这样做：

```
const a: number = 42;
```

你也可以这样做：

```
const b: number = 3.14;
```

当然，如果你尝试执行以下任一操作，都会收到错误：

```
a = "42";
b = "3.14";
```

与 JavaScript 一样，TypeScript 允许使用十六进制和八进制字面量，不过指定八进制的方式与 JavaScript 不同：

```
const a: number = 0xf00d;
const b: number = 0o744; // 零后跟小写字母 o
```

布尔值

TypeScript 的 `boolean` 类型再简单不过了；它的值只能是 `true` 或 `false`，没有其他：

```
const isThisTheBestBookEver: boolean = true;
```

请注意，尽管 0 和 1 通常可以与布尔值互换，并且至少在某些情况下会在逻辑语句中被求值为布尔值，但 TypeScript 不允许这样做：

```
const isThisTheBestBookEver: boolean = 1; // 编译器错误
```

这种额外的严格性有助于避免一些棘手的错误，所以让我们都衷心感谢 TypeScript 将我们从自身中拯救出来！

任意类型

我之前提到过的 `any` 类型，是变量、参数或函数返回值在未显式指定类型时将具有的类型：

```
let accountBalance;
accountBalance = 15000;
accountBalance = "15000";
```

对于 `tsc` 来说，这两种赋值都是可以的，因为 TypeScript 会推断该变量的类型为 `any`。

当然，你也可以显式地将其声明为 `any`：

```
let food: any = "pizza";
food = 123; // 现在这是允许的
```

即使你正在使用 `any` 类型（如果你认为需要使用它，你应该仔细考虑，因为通常你*并不*真的想使用它！），最好还是始终定义它，这样任何阅读你代码的人都知道你是有意将其设为 `any` 的。

数组

TypeScript 当然支持数组；哪个好语言不支持呢？就像变量一样，如果你不指定类型，类型将从初始化值中推断出来：

```
const pets = [ "Belle", "Bubbles" ];
```

如果你初始化了一个空数组，或者根本没有初始化，那么类型 `any` 将被推断出来，就像变量一样。

这个 `pets` 数组变成了一个 `string` 数组，所以你不能之后这样做：

```
pets = [ 42 ];
```

TypeScript 会对此报错，因为 `pets` 数组现在只能包含 `string`。

你也可以使用与标量变量略有不同的语法来显式地给数组指定类型：

```
const pets: string[] = [ "Belle", "Bubbles" ];
```

你仍然使用 `:<type>` 语法，但数组 `[]` 表示法必须附加在类型之后。

那么，如果你有一个数组，你确实希望允许包含字符串、数字，甚至其他类型，该怎么办？嗯，这就是 `any` 类型可能正是你想要的用例：

```
const pets: any[] = [ "Belle", 42 ];
```

但是，再次强调，请仔细考虑！这*真的*是你想做的吗，或者将其分成两个独立的数组会不会更好？只有你能决定；我只是建议你无论如何都要想清楚。

元组

元组只是一个具有特定数量元素且每个元素类型特定的数组。在纯 JavaScript 中，可能看起来像这样：

```
const authors = [ "Frank", 46 ];
```

但关键的是，JavaScript 中没有任何强制约束。你可以把一个数字塞进第一个元素，甚至让数组有第三个元素。然而，在 TypeScript 中，这些都是强制执行的，声明它的语法略有不同：

```
const authors: [ string, number ] = [ "Frank", 46 ];
```

这里，我们说 `authors` 数组必须有两个元素，第一个必须是 `string`，第二个必须是 `number`。因此，以下代码将无法编译：

```
const authors: [ string, number ] = [ 46, "Frank" ];
```

这里的元素类型是错误的（它们颠倒了）。当你访问一个元素时，比如 `authors[1]`，将返回正确的类型，在这种情况下是 `string`。由于它是一个 `string`，你可以对其调用 `substr()` 方法，但尝试对 `authors[0]` 返回的元素执行相同操作会导致错误，因为 `number` 没有该方法可用。还要注意，访问已知索引范围之外的元素会导致错误，因此 `authors[2]` 将导致错误。

枚举

虽然 JavaScript 提供了字符串、布尔值和数字类型（尽管它是一种松散类型的语言，但这些类型在技术上仍然存在），但枚举是 JavaScript 本身不提供的东西；它们纯粹是 TypeScript 的构造。枚举的作用是使特定的数字序列更具可读性和表现力。例如，以下纯 JavaScript 代码：

```
const Pizza = 0;
const FriedChicken = 1;
const IceCream = 2;
```



我们无需记住数值 1 代表炸鸡，这在我们那（我猜）糟糕透顶的不健康餐车销售系统中是件好事——我们可以在任何需要的地方使用变量 `FriedChicken`——但对许多开发者来说，这种方式仍然有些丑陋。使用 TypeScript 中的枚举（通过新的 `enum` 关键字声明），你可以更优雅地实现：

```
enum Food { Pizza, FriedChicken, IceCream };
let myFavoriteFood: Food.FriedChicken;
alert(myFavoriteFood);
```

那个 `alert()` 调用会显示 1，因为 TypeScript 从零开始为 `Food` 枚举中的命名元素分配数字。`Pizza` 获得的值是 0。然后，后续每个值递增 1，因此 `FriedChicken` 被分配为 1，`IceCream` 被分配为 2（如果我们添加更多食物，以此类推）。

你也可以根据需要分配特定值，无论是从第一个元素开始，还是在中间任意位置。例如：

```
enum Food { Pizza, FriedChicken = 500, IceCream };
let myFavoriteFood: Food.FriedChicken;
alert(myFavoriteFood);
```

现在，显示的值将是 500。但 `Food.Pizza` 的值仍然是 0，因为我们没有给它分配特定值。
现在，这里有个好问题留给你：不用在 playground 上尝试，`IceCream` 的值会是多少？它会是 2 吗，因为 TypeScript 会从它停下的地方继续编号？或者它会重新开始编号，所以分配为 0？不，它得到的值是 501。在任何你显式定义值的地方，TypeScript 都会从该值开始，为后续的每个项目递增 1。

函数

TypeScript 允许你声明一个函数类型。这是一种声明变量必须引用具有特定签名的函数的方式。例如：

```
let myMathFunction: (num1: number, num2: number) => string;
```

现在，`myMathFunction` 只能被赋值为一个带有两个数字参数并返回字符串的函数。所以，这样是可以的：

```
function add(n1: number, n2: number): string {
return "" + n1 + n2;
}
myMathFunction = add;
```

但这样是不行的：

```
function multiply(a: number, b: number): number {
return a * b;
}
myMathFunction = multiply;
```

尽管 `multiply()` 返回的类型看起来是正确的——两个 `number` 相乘会得到一个 `number`——但为 `myMathFunction` 变量定义的约定规定，它引用的任何函数都必须返回一个 `string`，无论这是否合理。请注意，参数名称无关紧要，只有类型才重要。

对象

之前，你看到一条错误消息，似乎表明 TypeScript 正在对对象属性执行类型推断。事实上，它正是这样做的：

```
let person = {
firstName : "John", lastName : "Sheridan", age : 52
};
```

这里，TypeScript 推断出对象的类型，包括其属性，这被称为*对象类型*。这意味着，从此刻起，`person` 只能引用一个具有三个属性 `firstName`、`lastName` 和 `age` 的对象，并且它们的类型必须分别是 `string`、`string` 和 `number`。
即使稍后尝试赋值 `person = { }` 也会导致错误，因为 TypeScript 会认为属性类型不匹配。
类似地，尝试执行 `person = { a :"John", b : "Sheridan", age : 52 }` 也会出错，因为与函数类型不同，对于对象类型，属性名称*确实*很重要（这是合乎逻辑的：对象属性可以是任意顺序，因此 TypeScript 除了通过名称之外，无法可靠地确定类型）。

当然，如果你愿意，也可以更明确地声明：

```
let person: {
firstName: string, lastName: string, age: number
} = {
firstName : "John", lastName : "Sheridan", age : 52
};
```

请注意，对象定义中的属性和值*没有*定义类型。那将是多余的，因为它们已经在对象类型定义中定义过了。

Null、Void、Undefined 和 Never

另外三种类型在概念上是相互关联的，所以我将它们归为一组。让我们从 `null` 开始：

```
let favoriteCar = "Camaro";
favoriteCar = null;
```

是的，TypeScript 有一个 null 类型，它与其他“类 null”类型不同。有趣的是，`null` 被认为是所有其他类型的子类型，这意味着你可以将它们赋值给任何东西：

```
let myFavoriteNumber: number = null;
let myFavoriteString: string = null;
```

这是可以的，就像将 `null` 赋值给任何其他类型的变量一样。

与 `null` 类似的是 `undefined`：

```
let favoriteCar;
```

这里，`favoriteCar` 的值将是 `undefined`，它与 `null` 不同（比较一个值为 `null` 的变量和另一个值为 `undefined` 的变量，结果不会相等）。但是，与 `null` 一样，`undefined` 也被视为所有其他类型的子类型，因此你也可以用它进行字面量赋值：

```
let favoriteCar = undefined;
```

但是，如果你确实想确保一个变量永远不会是 `null` 呢？在这种情况下，`tsconfig.json` 就是你的好帮手！在 `compilerOptions` 部分下，添加一个键 `strictNullChecks` 并将其值设为 `true`。完成此操作后，如果你将 `null` 或 `undefined` 赋值给任何变量（除非该变量声明为类型 `any`），编译器都会报错。

注意

如果你想大开眼界，可以试试 `let myFavoriteNumber: null = null;`。这意味着你只能将值 null 赋值给 `myFavoriteNumber`。
类似地，`let myFavoriteString: undefined = undefined;` 将只允许将 `undefined` 赋值给它。这可能没什么用，但这是这两种类型的一个有趣的副作用。最后，执行 `let favoriteCar = null;` 将导致 `favoriteCar` 被推断为类型 `null`，而不是你可能期望的 `any`，因此实际上这个变量只能被赋值为 `null`！

`void` 类型在概念上类似于 `any` 的对立面：它就像根本没有类型一样！`void` 类型通常仅作为函数的返回类型出现，表示该函数不返回任何值。虽然你可以将变量声明为 `void` 类型，但你只能给它赋值为 `null`（并且，只有在未启用 `strictNullChecks` 的情况下）。请注意，TypeScript 默认会推断返回类型，因此大多数情况下不需要指定 `void`，不过只要你知道它是正确的，那么显式指定可能更好。

最后，never 表示永远不会发生的值的类型。例如，never 是始终抛出异常或永不返回的函数表达式或箭头函数表达式的返回类型。当通过任何永远不可能为真的类型守卫收窄类型时，变量也会获得 never 类型。never 类型是所有类型的子类型，并且可以赋值给所有类型；但是，没有类型是 never 的子类型或可以赋值给 never（never 本身除外）。即使是 any 也不能赋值给 never。例如：

```
function error(message: string): never {
throw new Error(message);
}
function infiniteLoop(): never {
while (true) {}
}
function fail() {
return error("Something failed");
}
```

这三个函数的返回类型都是 `never`（对于最后一个函数，它是推断出来的）。Never 并不常用，但值得了解。

自定义类型别名

假设你想创建一个对象类型来表示一个人。你之前见过这个：

```
let person = {
firstName : "John", lastName : "Sheridan", age : 52
};
```

这很好，但是当你需要创建两个人时会发生什么？在这种情况下，你会写出类似这样的代码：

```
let person1 = {
firstName : "John", lastName : "Sheridan", age : 52
};
let person2 = {
firstName : "Michael", lastName : "Garibaldi", age : 53
};
```



可想而知，这并不是一种好的做法。通常来说，开发者们都喜欢避免像这样的重复代码。因此，TypeScript 提供了自定义类型别名，让你可以为某个类型指定一个自定义名称。要实现这一点，你需要使用新的 `type` 关键字，如下所示：

```
type PersonType = {
firstName: string, lastName: string, age: number
};
```

此后，你就可以像使用其他任何类型一样使用它：

```
let person1: PersonType = {
firstName : "John", lastName : "Sheridan", age : 52
};
let person2: PersonType = {
firstName : "Michael", lastName : "Garibaldi", age : 53 };
```

你可以选择任何你喜欢的名称；它不必像这里一样包含 `type` 字样。这样一来，如果你想修改类型定义，只需在一个地方进行更改即可。

你甚至可以为原生类型创建别名，如果你愿意的话：

```
type MyAwesomeString = string;
let str: MyAwesomeString = "test";
```

这样做可能没有太多理由，但你可以这么做（有些人实际上将其作为一种文档形式，但我个人建议不要这样做）。

联合类型
有时候，你会遇到这样的情况：希望一个变量能够持有几种不同类型中的一种，或者希望一个参数能够接受多种类型中的一种，但又不想使用 `any`。在这种情况下，*联合类型* 就是答案。

以这段代码为例：

```
let myAge: any;
myAge = 46;
myAge = "46";
```

`myAge` 可以存储 `number` 或 `string` 类型，这或许没问题，因为你的其余代码可能能够处理这两种类型。也许你有像这样的代码：

```
if (typeof myAge == "string") {
alert(parseInt(myAge) * 2);
} else if (typeof myVar == "number") {
alert(myAge * 2);
}
```

但如果你尝试这样做呢？

```
myAge = true;
```

不幸的是，这会被允许，因为 `myAge` 的类型是 `any`，而能够将 `boolean` 赋值给它会很糟糕，因为我们的代码无法处理这种情况（此外，对于一个按理说存储某人年龄的变量来说，`boolean` 类型是没有意义的）。

所以，我们可以改用联合类型，它用管道符 `|` 表示：

```
let myAge: number | string;
myAge = 46;
myAge = "46";
myAge = true;
```

你可以将其理解为 `myAge` 可以是 `number` 类型或 `string` 类型。因此，前两个赋值语句没问题，但第三个尝试赋值 `boolean` 的语句会导致编译器报错。

TypeScript == “免费”的 ES6 特性！
回想一下，当你使用 `tsc` 编译 TypeScript 文件时，它实际上是在进行转译。它是从 TypeScript “编译” 到 JavaScript。之前，我说过 `tsc` 做的事情与 Babel 非常相似，在这方面确实如此。这意味着 TypeScript 支持大多数 ES6 特性。不过，它并非支持所有特性，所以了解哪些特性应该避免使用是件好事。幸运的是，这里有一个方便的表格可以参考：[`kangax.github.io/compat-table/es6`](https://kangax.github.io/compat-table/es6)。不过，我们不要只关注负面的，来谈谈一些你*可以*使用的特性吧！请注意，这里假设你已经具备一些 JavaScript 知识，所以我不会事无巨细地涵盖所有内容，但以下这些无疑是你应该了解的最重要的东西。

let 和 const 关键字
首先，正如我目前展示的所有示例代码那样，你可以自由使用 `let` 和 `const` 关键字（`let` 用于你希望以后能改变其值的变量，`const` 用于你不希望改变其值的变量）。是的，你仍然可以使用 `var` 关键字，但建议你不要这样做，因为 `let` 和 `const` 都具有块级作用域，而不是 `var` 的全局作用域，这有助于避免许多隐蔽的错误。

块级作用域
说到块级作用域，这是另一个重要的概念！在 JavaScript 中，很长一段时间里变量只能用 `var` 声明。这样的变量具有函数作用域（或者在函数外部声明时具有全局作用域）。这意味着你可以做一些像这样的“奇怪”事情：

```
function test() {
if (true) {
var greeting = "hello";
}
alert(greeting);
}
test();
```

大多数人会觉得，尽管 `greeting` 是在 `if` 块内部声明的，但你仍然可以在那里使用 `alert(greeting)` 并且它能正常工作，这有点奇怪。好吧，使用 `let` 就能解决这个问题！同样的代码，只需将 `var` 改为 `let`，就会导致 `greeting` 仅在其声明的块（本例中是 `if` 语句）内部可用。如果你在 TypeScript 游乐场中输入这段代码，它甚至会将其标记为错误。这有助于避免使用 `var` 时可能出现的一些有趣问题。`const` 也是如此，但使用 `const` 还能额外获得无法在之后修改变量值的特性。作为一般规则，你应该尽可能使用 `const`，在无法使用时使用 `let`，并避免使用 `var`，除非你有特定的理由使用它。

箭头函数
到目前为止，在所有展示的示例中，我都使用了使用 `function` 关键字的标准函数定义格式。但是，如果你像《谋杀绿脚趾》中的“督爷”一样崇尚简洁，那么你可以改用箭头函数：

```
const test = (name) => {
alert(`Hello, ${name}`);
}
test("Jack");
```

箭头函数允许你省去每次都输入 `function` 关键字。如果函数返回一个值，它们甚至可以更短：

```
const addNums = (a, b) => a + b;
alert(addNums(2, 3));
```

这里，我们不需要输入 `function` 关键字，甚至不需要输入 `return` 关键字！

但我们讨论的是 TypeScript，然而这里却没有类型；这仅仅是普通的 JavaScript。别担心，你也可以为箭头函数添加类型：

```
const addNums = (a: number, b: number): number => a + b;
alert(addNums(2, 3));
```

但简洁并非箭头函数的唯一好处，甚至可能不是最大的好处。最大的好处可能在于 `this` 关键字的处理方式。在普通 JavaScript 中，`this` 指向什么取决于函数的调用方式。然而，使用箭头函数时，采用的是词法作用域，这意味着包含该函数的上下文决定了 `this` 在执行时指向什么。如果函数在全局作用域中，那么 `this` 将指向 `window` 对象（假设我们在浏览器中执行）。如果函数在一个对象内部，那么 `this` 将指向该对象。它简单且一致，而 TypeScript 让你能够使用它！

模板字面量
在上一个例子中，值得注意的另一个你可以在 TypeScript 中使用的 ES6 特性是：模板字面量。反引号 `` ` `` 字符表示一个模板字面量字符串，在其中，你可以通过将任何有效的 JavaScript（或 TypeScript）表达式包裹在 `${}` 中来插入它。请注意，我说的是表达式，因为虽然你可以像展示的那样插入变量，但你也可以做任意复杂的事情：

```
alert(`Hello, ${name.toUpperCase().substr(2)}`);
```

模板字面量的另一个优点是它们可以跨越多行源代码：

```
alert(`Hello,
your name is
${name}
`);
```

尝试用普通的旧字符串做同样的事情，你会遇到语法错误，但使用模板字面量，它就能完美工作。

默认参数
使用 TypeScript，你还可以使用默认参数值。这意味着你可以这样做：

```
const multNums = (a: number, b: number = 10): number => a * b;
alert(multNums(3));
```

这里，我们说的是，如果调用 `multNums()` 时没有提供第二个数字，那么它应该使用默认值 10。因此，当这段代码执行时，`alert()` 中会得到 30。这是一个简单的事情，但最终能为你节省大量时间和额外代码，所以能在 TypeScript 中使用它真是太好了。

展开和剩余参数（以及额外福利：可选参数）



展开运算符
由三个连续的点组成，它允许将可迭代对象（如数组或字符串）在需要零个或多个参数（函数调用时）或元素（数组字面量时）的位置进行展开，或者将对象表达式在需要零个或多个键值对（对象字面量时）的位置进行展开。例如：

```
const addNums = (a: number, b: number): number => a + b;
const nums: number[] = [ 5, 6 ];
alert(addNums(...nums));
```

这里的思路是，我们希望将 `nums` 数组中的值“展开”到传递给 `addNums` 的参数中。这与编写如下代码形成对比：

```
alert(addNums(nums[0], nums[1]));
```

然而，如果你尝试这段代码，你会发现传递给 `addNums()` 的 `...nums` 展开参数处有一个错误，提示“期望 2 个参数，但得到了 0 个或更多。”问题在于，由于可能存在可变数量的参数，TypeScript 无法正确判断如何处理。幸运的是，至少有兩種方法可以解决这个问题。首先，你可以这样做：

```
const addNums = (a?: number, b?: number): number => a + b;
const nums: number[] = [ 5, 6 ];
alert(addNums(...nums));
```

看到 `addNums()` 函数参数后面的问号了吗？这些是在 TypeScript 中表示可选参数的方式。这样做是告诉 TypeScript 该参数可能存在也可能不存在。在这个例子中，我们表示两个参数都可以是可选的。当然，从函数功能的角度来看，这没什么意义，但它确实让 TypeScript 不再将其标记为错误。请注意，使用可选参数时，它们必须始终放在最后，这意味着你不能写成 `(a?: number, b: number)`，因为必选参数不能出现在可选参数之后。

然而，请注意，如果你在 `nums` 数组中传入三个或更多值，只有前两个会被相加。该函数的工作方式与之前相同；可选参数仅用于绕过语法错误的情况。

另一种解决方法是使用剩余参数运算符，它其实就是放在不同位置的展开运算符：

```
const addNums = (...a: number[]): number =>
a.reduce((acc, val) => acc + val);
const nums: number[] = [ 5, 6 ];
alert(addNums(...nums));
```

任何以 `…` 运算符为前缀的参数都表示该位置可以有零个或多个参数。结果是，在函数内部你会得到一个数组，其名称与参数名相同，包含该位置所有传入的值。与可选参数一样，剩余参数必须放在最后。通过这种方法，由于我们有一个数组，我们可以使用 `reduce()` 方法来累加所有传入的数字。与可选参数方法相比，此解决方案会*所有*传入的数字都被相加，无论传入多少个，因此功能上有所不同，所以选择哪种方法取决于你想要实现的目标。

解构
TypeScript 支持两种形式的解构：对象解构和数组解构。虽然知道这一点很好，但了解什么是解构会更好，不是吗？

考虑以下对象：

```
const person = {
firstName : "Billy", lastName : "Joel", age : 70
};
```

现在，如果你想从这个对象中提取值，你可能会这样做：

```
const firstName = person.firstName;
const lastName = person.lastName;
const age = person.age;
```

这样是可行的，但需要输入太多代码！使用解构，你可以更简洁地获取这些数据：

```
const { firstName, lastName, age } = person;
```

现在，你将拥有三个独立的变量，分别名为 `firstName`、`lastName` 和 `age`，它们的值将从 `person` 对象中获取，因为 TypeScript（实际上是 JavaScript）通过你在变量周围使用花括号，知道你想从对象中提取哪些属性的名称，并为你完成提取。太棒了！

数组也可以以同样的方式解构：

```
const vals = [ "Billy", "Joel", 70 ];
const [ firstName, lastName, age ] = vals;
alert(firstName);
alert(lastName);
alert(age);
```

这里，当然，它是基于顺序的：TypeScript 本质上只是在底层为你执行 `firstName=vals[0]`、`lastName=vals[1]` 和 `age=vals[2]`。

而且，作为额外福利，在你下次求职面试时，如果被问到如何在不使用第三个变量的情况下交换两个变量的值，这里有一个使用 TypeScript 数组解构的答案：

```
let x = 1;
let y = 2;
[ x, y ] = [ y, x ];
alert(x); // 2
alert(y); // 1
```

这里，被解构的数组是在等号右侧即时创建的，然后就像前面描述的数组解构一样进行解构。提前说声“不客气”，祝你面试成功，在新工作中赚大钱！

类
我想在本章中介绍的最后一个主题是类。JavaScript（至少是 ECMAScript 5 及更高版本）支持类，但 TypeScript 稍微改变了语法，并增加了相当多的——等等——*类*！它确实让代码变得*更有类*的感觉！（我知道，我知道，一个糟糕的老爸笑话！）

属性

首先，关于属性，你无需在构造函数中声明它们，而是可以更优雅地处理。与其这样：

```
class Planet {
constructor() {
this.name = null;
this.mass = null;
}
}
```

不如这样做：

```
class Planet {
name: string;
mass: number;
}
```

这可能不是巨大的差异，但它使 JavaScript 在语法上看起来更像其他面向对象的语言。正如你所料，你可以像在 TypeScript 其他地方一样为属性声明类型，就像你看到的那样，但现在，你不需要将它们嵌入构造函数中。当然，你仍然可以拥有构造函数，它看起来与普通 JavaScript 中的相同，但如果你提供了构造函数，你的属性声明现在位于构造函数之外。

自然，如果你想在构造时设置属性值，你仍然可以在构造函数中这样做：

```
class Planet {
name: string;
mass: number;
constructor(inName: string, inMass: number) {
this.name = inName;
this.mass = inMass;
}
}
```

成员可见性

TypeScript 为类增加了成员可见性的概念。对于普通的 JavaScript 类，所有成员都是公开的，即对所有其他代码可用（你可以使用一些技巧来模拟私有成员，使其仅对类本身的代码可用，但这并非语言本身提供的功能）。与普通 JavaScript 一样，TypeScript 的默认可见性是 `public`，但现在你可以拥有 `private` 和 `protected` 成员：

```
class Planet {
private name: string = "none";
protected mass: number;
constructor(inName: string, inMass: number) {
this.name = inName;
this.mass = inMass;
}
public printName() {
alert(this.name);
}
}
```

这里，`name` 属性只能被此类内部的代码访问。`mass` 属性可以被此类内部的代码以及任何继承自该类的类中的代码访问。在 `printName()` 方法前加上 `public` 是可选的，因为这是默认值，但如果你想明确表示，当然可以这样做。还要注意，正如我对 `name` 所做的那样，如果你愿意，可以在声明时赋值。

继承

当我描述 `protected` 时，我说过它允许成员被类内部的代码以及扩展该类的类中的代码访问。这提供了继承能力，这是 TypeScript 添加（或者更准确地说，增强）的另一个功能。让我们创建一个特定的行星：

```
class Jupiter extends Planet {
private colorBands: boolean = true;
constructor() {
super("Jupiter", 1234);
}
}
```

现在我们可以这样做：

```
let j: Jupiter = new Jupiter();
```



现在我们有了一个类型为 `Jupiter` 的对象，它继承自 `Planet` 类。这里有几个值得注意的地方。首先，子类可以添加成员，比如 `colorBands` 属性。其次，调用 `j.printName()` 能按预期工作，因为 `printName()` 具有 `public` 可见性。但是，如果你尝试执行 `alert(j.name)`，你会发现 TypeScript 会报错，提示“属性‘name’是私有的，只能在‘Planet’类内部访问”。尝试 `alert(j.mass)` 也会出现同样的情况。然而，需要理解的是，虽然 `j.printName()` 会打印出 `Jupiter` 的名称，但如果你尝试在 `Jupiter` 类自身中添加一个访问 `name` 的方法，那是行不通的。私有成员不会被继承，因此，虽然 `Planet` 类的代码知道 `name` 并能操作它，但 `Jupiter` 类中的代码并不知道 `name`，所以无法对其进行任何操作（当然，你可以从子类调用基类中的方法来间接操作它）。

另一个值得注意的点是，如果子类有构造函数（就像 `Jupiter` 那样），那么它必须通过 `super()` 引用来调用父类的构造函数。

一个有趣的理解点是，你可以像在任何优秀的面向对象语言中那样，在子类中重写父类中的任何内容。但你必须注意，对于属性而言，在子类主体中定义的属性会覆盖任何传入构造函数的值。因此，如果你在 `Jupiter` 类中添加 `protected mass: number = 5555;`，那么无论你向构造函数传入什么值，其 `mass` 属性的值都将是 5555。

与大多数其他面向对象语言一样，使用 TypeScript 可以重写父类中的成员，其工作方式也符合预期。然而，TypeScript 并不支持大多数人期望的那种方法重载。例如，以下代码在 `Planet` 类中无法工作：

```
public calcSuperMass(): number {
return this.mass * 2;
}
public calcSuperMass(): string {
return "" + this.mass * 2;
}
```

编译器会报错，提示存在重复的函数实现，即使返回类型不同也不行。即使参数列表不同也不足以解决问题：

```
public calcSuperMass(): number {
return this.mass * 2;
}
public calcSuperMass(a: number): string {
return "" + this.mass * a;
}
```

出于同样的原因，这仍然是不允许的。不过，也并非毫无希望：实际上，你可以通过使用可选参数或默认参数来实现重载的效果。因此，你可以采用以下两种方式之一：

```
public calcSuperMass(massMultiple?: number): number {
if (massMultiple) {
return this.mass * massMultiple;
}
return this.mass * 2;
}
// 或者：
public calcSuperMass(massMultiple: number = 2): number {
return this.mass * massMultiple;
}
```

在第一种方法中，由于 `massMultiple` 被标记为可选，无论你是否传入参数，`calcSuperMass()` 都能有效工作，代价是函数内部需要分支判断。在第二种方法中，你可以省去那些逻辑，因为即使你不传入参数，`a` 也有一个默认值。

我建议第二种是更好的方式，但两种都能达到目的。现在，如果你想重载参数的类型，可以使用联合类型：

```
public calcSuperMass(a: number | string): number {
if (typeof a === "number") {
return this.mass * a;
} else {
return this.mass * parseInt(a);
}
}
```

这也能工作。然而，这可能比前两种方式都差，因为从某种意义上说，你是在绕过类型系统。但是，虽然在这个例子中可能意义不大，但肯定会有你希望单个函数处理多种类型的情况，在这种情况下，这种方法为你提供了一种实现所需重载的方式。

## 访问器（Getters）和设置器（Setters）

通常认为，将类中的数据成员设为私有，然后在必要时通过 getter 方法（或访问器方法）提供外部访问是一种极佳的模式。类似地，允许通过 setter（或修改器）方法设置私有成员通常也被认为是良好的形式。特别是对于 setter，这使你能够编写一些代码来检查传入的值，确保它们以对你的应用程序有意义的方式是有效的。

由于这是一种非常常见的模式，TypeScript 专门为这类方法提供了语法：

```
class Planet {
private _name: string = "No name set";
get name() {
return `This planet's name is '${this._name}'.`;
}
set name(inName: string) {
if (inName === "Pluto") {
this._name = "Not a planet";
} else {
this._name = inName;
}
}
}
let p: Planet = new Planet();
alert(p.name); // 'No name set'.
p.name = "Pluto";
alert(p.name); // 'Not a planet' (抱歉了，小家伙！)
p.name = "Venus";
alert(p.name); // 'Venus'
```

方法前的 `get` 和 `set` 关键字分别表示 getter 和 setter 方法。这样做的好处是，你可以通过方法名来访问该成员。换句话说，`p.name` 等同于执行 `p.name()`，但你不能调用 `p.name()`，因为 TypeScript 会告诉你“此表达式不可调用。类型‘String’没有调用签名。”，这不过是一种花哨的说法，表示 getter 和 setter 不是通常意义上的方法，但当你访问或设置与方法名匹配的属性时，它们*确实*会执行。还要注意实际属性名使用了 `_name` 标识符。TypeScript 不要求使用下划线——你可以使用任何你喜欢的名称——但关键点是 getter 和 setter 的方法名不能与它们访问的私有属性名相同，而使用下划线前缀是一种流行的选择，以确保它们不相同，但在逻辑上仍保持某种关联。

另外，值得注意的一点是，你可以通过只提供 getter 来创建只读属性。另一种实现方式是在属性前加上 `readonly` 关键字：

```
class Planet {
readonly name: string = "No name set";
}
let p: Planet = new Planet();
alert(p.name); // 没问题
p.name = "Neptune"; // 错误
```

请记住，`name` 默认是公开的，这意味着你通常可以执行 `p.name = "Neptune"`。但是，像这样在前面加上 `readonly`，`tsc` 会在那一行报错。如果你有一些属性希望是可访问的，但你知道它们永远不能被外部代码更改，这是一个很好的选择，因为它可以让你免于提供 getter。与许多较新的 JavaScript 和 TypeScript 特性一样，节省一些输入有时似乎是主要目标！

## 静态成员

TypeScript 类也支持静态成员，包括属性和方法：

```
class Planet {
static theBorgLiveHere: boolean = true;
}
alert(Planet.theBorgLiveHere); // true
```

请注意，与你迄今为止看到的所有与类实例绑定并被称为*实例成员*的属性和方法不同，我们可以在不先创建 `Planet` 实例的情况下访问 `theBorgLiveHere` 的值。这正是静态的定义，而在 TypeScript 中就是这么简单！

## 抽象类

与类相关的最后一个主题是抽象类。抽象类就是本身不能被实例化的类。它始终被设计为供其他类继承的基类。它们与接口（我们将在下一章讨论的主题）具有类似的功能，但主要区别在于抽象类可以为方法提供一定程度的实现，而接口则不能。

因此，通过一个例子来说明：



```
abstract class BasePlanet {
name: string;
radius: number;
constructor(inName: string, inRadius: number) {
this.name = inName;
this.radius = inRadius;
}
abstract collapseToBlackHole(inMoreMass: number): void;
calcDiameter() {
return this.radius * 2;
}
}
```

给定这个类，在 `class` 关键字前加上 `abstract` 关键字，表明这是一个抽象类，因此我们永远无法创建 `BasePlanet` 的实例。相反，我们只能创建，比如说，`Earth` 的实例：

```
class Earth extends BasePlanet {
collapseToBlackHole(inAdditionalMass: number) {
// 在这里施展打破物理定律的、类似《2001 太空漫游》中黑色石碑的魔法
}
}
```

另一点需要注意的是，虽然 `BasePlanet` 实现了 `calcDiameter()`——因为根据行星半径计算其直径对所有行星来说都是一样的（嗯，基本上一样；毕竟这是一本关于编程的书，而不是天体物理学，所以我想我们可以忽略一些复杂性！）——但它并没有实现 `collapseToBlackHole()`。`BasePlanet` 中该方法的声明被标记为 `abstract`，就像该类本身一样，这是完全可行的操作！此外，它没有函数体，所以即使语法上允许，它也不会做太多事情。这意味着任何继承它的类*必须*实现该方法，就像 `Earth` 类所做的那样（再次强调，既然斯蒂芬·霍金不在这里纠正我们——愿伟人安息——我们将忽略这样一个事实：将任何天体坍缩成黑洞本质上归结为在足够小的直径内拥有足够大的质量，因此你可能也不需要每个子类都实现那个方法）。这是一种极好的方式，可以将通用功能“推”入基类，同时确保继承类实现那些在逻辑意义上成为基类有效实例所必须实现的内容。

总结
在本章中，你首次接触了 TypeScript。你了解了一些历史背景，然后看到了它为 JavaScript 带来的一些最重要的特性，包括类型（显然！）、ES6 特性如箭头函数、模板字面量和类。你学习了如何将 TypeScript 编译成 JavaScript，以及一些关于如何配置编译的知识。

在下一章中，我们将探讨 TypeScript 带来的更多内容，包括命名空间、模块、接口、装饰器等概念，以及一些关于调试的知识。一旦学完本章和下一章，你将掌握关于 TypeScript 的基础知识，在此基础上我们可以开始构建一些项目，并结合 Node、React 以及其他一些工具。但让我们不要本末倒置。请跳到下一章，继续学习 TypeScript！

6. 再谈几点：高级 TypeScript

在上一章中，我们开始将 TypeScript 视为项目中 JavaScript 的替代品（当然，你现在知道它实际上并没有取代 JavaScript，只是对其进行了显著增强）。现在是时候将旋钮调到十一档，探索 TypeScript 的其他一些方面了。

本章的标题中包含“高级”一词，不过本章的内容是否像人们通常理解的那样特别高级，还有待商榷。更准确的说法可能是，本章只是涵盖了一些额外的 TypeScript 主题，这些主题并不一定比上一章的其他主题更高级。我还会包含一些 TypeScript 特有的、在 JavaScript 中（至少是直接地）找不到的额外内容。

请注意，本章中的所有代码都旨在在 playground 中执行。你当然可以用 `tsc` 编译它，但要运行它，你需要一个 HTML 文件来加载它。Playground 会为你完成所有这些工作，因此对于像本章中这样快速、小型的内容，使用 playground 会更简单。

接口
接口提供了一种在代码中定义“契约”的方式，或者为必须与你的代码交互的代码定义契约。虽然类型本身在一定程度上做到了这一点，但接口将这一概念推向了更深的层次，并为你作为开发者提供了更强大的能力。

参数/对象接口

为了开始讨论 TypeScript 中的接口，让我们先看一个简单的 TypeScript 示例：

```
function greet(person: any) {
alert(`Hello, ${person.firstName}`);
}
const person = { firstName : "Frank" };
greet(person);
```

当然，这会在运行时弹出“Hello, Frank”的提示。但如果 `person` 没有 `firstName` 属性，那么你将会看到“Hello, undefined”。这甚至不是 TypeScript 的问题，只是基本的 JavaScript 行为。

像这样的情况正是接口发挥作用的地方：它们充当一种契约，你的代码必须遵守该契约以避免此类情况。让我们修改这个示例，创建一个接口：

```
function greet(person: { firstName: string }) {
alert(`Hello, ${person.firstName}`);
}
const person = { name : "Frank" };
greet(person);
```

该接口直接在 `greet()` 函数的参数列表中以内联方式定义。我们没有为 `person` 参数命名一个类型，而是提供了一个对象，并在该对象中列出了该对象必须具有的属性和它们的类型。有了这个设置，对 `greet()` 的调用将导致编译器错误，因为这里传递给 `greet()` 的对象没有 `firstName` 属性，它有一个 `name` 属性，根据接口定义的契约，这是错误的。这证明了 TypeScript 正在对定义的接口执行类型检查。

现在，应该很明显，像那样“内联”定义接口可能不是最佳做法。如果我们有另一个函数也需要相同的契约，我们就需要在两个地方重复该接口。我相信你能猜到，TypeScript 提供了一种将接口定义与其使用分离的方法：

```
interface IPerson {
firstName: string;
};
```

接口的名称可以是任何你想要的，但我喜欢像这里这样在它前面加上一个大写字母 I，这样我一眼就能将其与类名等区分开来。

现在，我们可以像内联定义时那样使用该接口：

```
interface IPerson {
firstName: string;
};
function greet(person: IPerson) {
alert(`Hello, ${person.firstName}`);
}
function greetLouder(person: IPerson) {
alert(`HELLO, ${person.firstName}!!!!`);
}
const person = { firstName : "Frank", hairColor : "Black" };
greet(person);
greetLouder(person);
```

这里请注意，你传递给 `greet()` 的对象可以拥有接口中未命名的*其他*属性。这没问题。但它*必须*拥有接口定义的属性，否则契约就不满足。

有点奇怪的是，如果你传递一个对象字面量，在这种情况下你*只能*指定接口中存在的属性。否则，你会得到一个编译器错误。换句话说，虽然之前的代码可以工作，但以下代码不会：

```
interface IPerson {
firstName: string;
};
function greet(person: IPerson) {
alert(`Hello, ${person.firstName}`);
}
function greetLouder(person: IPerson) {
alert(`HELLO, ${person.firstName}!!!!`);
}
greet({ firstName : "Frank", hairColor : "Black" });
```

你可以像第一个示例那样，完全不使用接口来单独定义对象，或者你可以定义第二个接口并使用它，或者你可以使用可选参数来避免这个问题，这通常是最好的选择。如果你在接口中的属性名后面加上一个 ?，那就意味着它是可选的，现在它就能工作了：

```
interface IPerson {
firstName: string;
hairColor?: string;
};
function greet(person: IPerson) {
alert(`Hello, ${person.firstName}`);
}
greet({ firstName : "Frank" }); // 现在可以了
```

接口中的方法



接口不仅仅用于定义对象属性，你还可以在接口中定义方法：

```
interface IPerson {
firstName: string;
getGreeting(lastName: string): string;
};
const person = {
firstName : "Frank",
getGreeting(lastName: string) {
return `Hello, ${this.firstName} ${lastName}`;
}
};
function greet(person: IPerson) {
alert(person.getGreeting("Zammetti"));
}
greet(person);
```

结果是，当定义一个将传递给需要接口的函数的对象时，接口中列出的方法必须在对象中实现，与属性一样，就像此处的 `getGreeting()` 方法被实现了一样。

接口与类

在大多数提供类和接口的面向对象语言中，类可以实现接口以确保它们提供给定的契约，TypeScript 也不例外：

```
interface IPerson {
firstName: string;
greet(): void;
};
class Person implements IPerson {
firstName: string;
constructor(inFirstName: string) {
this.firstName = inFirstName;
}
greet() {
alert(`Hello, ${this.firstName}`);
}
}
const p = new Person("Frank");
p.greet();
```

当然，你可以根据需要向类中添加其他属性和方法，但就像用于函数参数的接口一样，任何实现该接口的类至少必须实现接口所声明的内容。
请注意，类可以同时实现多个接口。你只需在 `implements` 关键字后面用逗号分隔列出它们即可。
并且，自然，你必须满足*所有*接口定义的契约。

扩展接口

与类一样，接口可以扩展其他接口，这样你就可以根据需要构建它们：

```
interface IPerson {
firstName: string;
}
interface INinja extends IPerson {
numberOfSwords: number;
}
let ninja = {} as INinja;
ninja.firstName = "Ryuki";
ninja.numberOfSwords = 2;
```

在这里，你可以看到 `INinja` 接口如何扩展了 `IPerson` 接口。
你还可以看到 `as` 关键字的使用。这告诉 TypeScript 类型检查器将一个对象视为给定的类型。一个空对象，就像 `ninja` 开始时那样，在 TypeScript 看来并不会自动成为 `INinja`。毕竟，它只是一个普通的旧对象！但是，当你使用 `as INinja` 时，就是在明确告诉 TypeScript，在编译时进行类型检查时，你希望将该对象视为哪种类型。这意味着将检查 `ninja` 对象根据命名接口必须满足的任何规则和条件。其中一些检查无论如何都会进行，正如你在前面的一些示例中看到的那样，但这是一种更明确的方式来确保它们按你的预期发生。在类型并非隐式的情况下（例如实例化类时），使用 `as` 进行显式类型指定是一个好主意。

注意

接口不会以任何方式、形状或形式编译成 JavaScript。它们完全是 TypeScript 在编译时使用的构造。如果你查看这些示例生成的任何代码（请记住，你始终可以在 TypeScript 游乐场的右侧实时看到），你会发现所有接口信息都被完全剥离了。

命名空间与模块
命名空间和模块是两个概念，它们通过以某种逻辑方式对代码进行分区来帮助你组织 TypeScript 代码。我们将从两者中较简单的一个开始（至少在我看来是这样），即命名空间。

命名空间
简单来说，命名空间是一个包含其他代码的 JavaScript 对象。它为这些代码提供了一种包装器，从而使其脱离全局作用域（在 JavaScript 中避免全局作用域污染对于避免不可预见的后果始终至关重要，并且由于 TypeScript 会编译成 JavaScript，因此该规则同样适用于 TypeScript）。

创建命名空间很容易：

```
namespace MyFirstNamespace {
export let homeworld = "Jakku";
export function sayName() { alert("Rey"); };
}
```

不出所料，`namespace` 关键字表示一个命名空间定义，然后你给它一个名称（`MyFirstNamespace`），然后像任何其他代码块一样，用大括号打开和关闭该块。在块内部，你定义的任何内容都只能在该命名空间内访问，除非你使用 `export` 导出它。如你所见，你可以导出变量和函数，然后可以像这样访问它们：

```
namespace MyFirstNamespace {
export let homeworld = "Jakku";
export function sayName() { alert("Rey"); };
}
alert(MyFirstNamespace.homeworld);
MyFirstNamespace.sayName();
```

你也可以从命名空间中导出类和接口：

```
namespace MyFirstNamespace {
export class Jedi { }
export interface RebelScum { }
}
```

为了理解这一点，查看从上述 TypeScript 代码生成的 JavaScript 代码可能会有所帮助：

```
"use strict";
var MyFirstNamespace;
(function (MyFirstNamespace) {
MyFirstNamespace.homeworld = "Jakku";
function sayName() { alert("Rey"); }
MyFirstNamespace.sayName = sayName;
;
})(MyFirstNamespace || (MyFirstNamespace = {}));
alert(MyFirstNamespace.homeworld);
MyFirstNamespace.sayName();
```

如你所见，TypeScript 使用 IIFE（立即调用函数表达式）模式，在代码最终执行时，将命名空间的内容与页面上的其他所有内容隔离开来，从而使全局作用域保持整洁（显然，命名空间对象本身除外）。

由于命名空间内部的内容与外部的一切是隔离的，这意味着你可以在其他地方拥有一个 `homeworld` 变量，并且它们不会冲突：

```
namespace MyFirstNamespace {
export let homeworld = "Jakku";
}
const homeworld = "Coruscant";
alert(MyFirstNamespace.homeworld); // Jakku
alert(homeworld); // Coruscant
```

当你正确使用命名空间时，无需担心命名冲突，这在大型代码库中确实是一个需要避免的好问题！

虽然命名空间可以帮助你在单个文件中组织代码，但当你意识到可以将它们拆分成多个文件时，它们会变得更有用一些：

```
// app.ts
SomeNS.someFunc1();
SomeNS.someFunc2();
// file1.ts
namespace SomeNS { export someFunc1() { } }
// file2.ts
namespace SomeNS { export someFund2() { } }
```

但是，要使其工作，你必须在运行应用程序的 HTML 文件中导入生成的两个 `.js` 文件（`file1.js` 和 `file2.js`）（当然，你还需要导入 `app.js`）。仅仅因为它们在 `app.ts`（以及最终的 `app.js`）中被使用，并不意味着它们会自动可供使用。与其在 HTML 文档中导入多个 `.js` 文件，不如让 `tsc` 为你打包它们：

```
tsc --outFile main.js file1.ts file2.ts app.ts
```

这将生成一个单一的 `main.js` 文件，其中包含 `file1.ts`、`file2.ts` 和 `app.ts` 的（编译后的）内容。

注意

像这样打包时，你必须注意顺序可能很重要。文件会按照你提供的顺序进行拼接，因此如果拼接的结果是某些代码引用了在最终输出文件中未按正确源顺序排列的其他代码（意味着引用代码引用了在其之后定义的代码），那么你可能会遇到运行时错误。在这里，如果你将 `app.ts` 放在 `file1.ts` 和 `file2.ts` 之前，那么 `app.ts` 中的代码在尝试使用这两个文件中定义的某些内容时可能会抛出运行时错误，因为它们将出现在最终 `main.js` 文件中 `app.ts` 内容*之后*。

比打包或导入单独的 `.js` 文件并担心其顺序更好的方法是使用 TypeScript 特定的语法来导入命名空间，即 `///` 符号。要使用它，在 `app.ts` 文件中，你可以这样写：

```
/// 
/// 
```



TypeScript 在编译时会负责将这些文件打包在一起。在这种情况下，你只需指定输出文件，而不需要指定所有输入文件，TypeScript 会处理其余的事情，包括确保文件顺序正确。

一旦你完成了代码的打包或正确导入，另一件可以做的事情是通过在命名空间中为内容创建别名来减少输入量：

```
import h = MyFirstNamespace.homeworld;
```

这样，你就可以直接使用 `alert(h)` 来看到 “Jakku”。如果需要，你可以深入嵌套的命名空间（意思是，你可以根据需要为嵌套命名空间中的任意层级创建别名），或者如果你想使用更短/更简单/更符合逻辑的名称，也可以为整个命名空间本身创建别名。

哎呀，我刚才提到了嵌套命名空间，对吧？这是我想介绍的关于命名空间的最后一点：它们确实可以嵌套！请看：

```
namespace SomeNS {
export namespace InnerNS {
export someFunc() { }
}
}
SomeNS.InnerNS.someFunc();
```

引用 `someFunc()` 需要我们深入嵌套的命名空间层级，这就是我之前提到的别名的作用。如果你愿意，你可以这样做：

```
import sf = SomeNS.InnerNS.someFunc;
sf();
```

这样简洁多了——不过它是否真的更好，只有你自己能决定！
使用命名空间，无论是嵌套的还是非嵌套的，如何组织和分组你的代码完全取决于你，只要它最有意义，这就是最重要的收获。

如果你觉得命名空间很像类和接口，那么我认为这是一个合理的观察。当然，它们并不相同——例如，你不能像实例化类那样实例化命名空间，也不能像实现接口那样实现命名空间——但它们确实起到了类似的分区作用。但命名空间更轻量级，纯粹是关于代码组织，而类是关于*事物*，接口是关于*契约*，所以和任何事情一样，选择适合当前任务的工具。

模块
模块是另一种组织代码的方式，事实上，在许多方面，它比命名空间更强大。
一个模块被定义为任何在顶层（意味着不在函数内部）包含一个或多个 `import` 或 `export` 语句的 TypeScript 源文件。任何不满足此要求的源文件都被视为普通的脚本源文件，其内容将像往常一样在全局作用域中可用。

模块代表它们自己的作用域，换句话说，模块内部的任何内容对模块外部都是不可见的，除非显式导出（并在其他地方随后导入），同样，模块内部的代码也不能触及自身外部的任何内容，除非显式导入。这与命名空间类似，但请记住，命名空间总是至少导致命名空间对象本身存在于全局作用域中；这是主要的区别。

在代码层面，你可以从模块中导出任何你喜欢的内容（假设这是在名为 `Modules` 的文件中）：

```
// 变量
export let captain = "Picard";
// 接口
export interface CaptainChecker {
isGreat(inName: string): boolean;
}
// 函数
export function addFirst(inLast: string): string {
return "Jean Luc " + inLast;
}
// 类
export class Ship {
const name = "Enterprise";
}
// 类型别名
export type cap = captain;
```

为了使用这些内容，在另一个源文件中，你需要从模块中导入所需的内容：

```
Import { addFirst } from "./MyModule"
```

之后，你可以像执行任何其他函数一样执行它：

```
addFirst("Riker"); // 姓氏不对，但这不是重点！
```

或者，你可以像这样编写你的模块：

```
function addFirst(inLast: string): string {
return "Jean Luc " + inLast;
}
export addFirst;
```

是否要将 `export` 与你正在导出的定义分开，这实际上只是一个风格选择的问题。但是，使用后一种方法，你还可以做其他事情：

```
export { addFirst as myAddFirstFunc }
```

现在，`addFirst` 将不可用于导入，而 `myAddFirstFunc` 将取而代之。通过这种方式，你可以让模块内部使用的名称与外部暴露的名称不同。再次强调，这主要是风格问题。

如果你想导入整个模块，有一个方便的快捷方式：

```
import * as TheModule from "./MyModule"
```

模块也可以有一个默认导出。你只需在你想要设为默认导出的项目后面，在 `export` 关键字后使用 `default` 关键字：

```
export default let captain = "Picard";
```

这样做的好处是，现在你的导入可以这样写：

```
import cap from "./MyModule"
```

这只是让语句更简单一点；仅此而已。
模块的一个好处是你永远不必担心加载顺序，即各种 JavaScript 文件被加载的顺序。模块是声明式的，意味着一切都基于导入和导出。这之所以可行，是因为模块需要一个加载器。你看，浏览器本身不知道如何处理模块。相反，一个加载器——它只是一些知道如何加载模块的 JavaScript——会负责处理。

多年来，已经发展出几种相互竞争的模块格式和加载器机制。有些在导入和导出方面提供了略有不同的语法。也许最著名且使用最广泛的模块加载器叫做 SystemJS。要使用它，你必须先安装它：

```
npm install --save systemjs
```

然后，在加载你的应用的 HTML 文件中，不要直接加载 `app.js`，而是加载模块加载器：

```

当然，如果你愿意，可以将该文件移动到其他位置；没有必要把它留在 `node_modules` 中。但无论哪种方式，之后，你需要在页面中添加一些新代码：

```
SystemJS.config({ baseURL : "/",
packages : { "/" : { defaultExtension : "js" } }
});
SystemJS.import("app.js");
```

这会配置模块加载器，为其提供解析模块的基础 URL，并允许你指定要加载哪些模块（这里，它只是说加载目录中存在的所有模块）。之后，你告诉加载器加载你的起始文件 `app.js`，剩下的就交给它了！`app.js` 中的任何导入，以及任何模块中的任何导出，现在都将由加载器处理。你在原始 TypeScript 源文件中编写的所有导入和导出都将被编译成知道如何与模块加载器交互的 JavaScript，然后加载器将负责加载所有内容并确保一切按需顺序排列。

装饰器
装饰器是 JavaScript 的一个有趣补充，在撰写本文时仍处于提案阶段，但 TypeScript 将其作为实验性功能提供。要使用它们，你必须在 `tsconfig.json` 文件中添加 `experimentalDecorators: true` 选项（或者，你也可以将 `--experimentalDecorators` 开关传递给 `tsc`，事实上，如果你宁愿根本没有配置文件但仍想使用这类选项，你可以对 `tsconfig.json` 中的大多数选项都这样做）。
装饰器本质上是你可以添加到许多代码元素定义中的元数据。如果你曾经见过其他语言（如 Java）中的注解，那么你已经熟悉了基本概念。装饰器以 `@<name>` 的形式表示，其中 name 必须在运行时求值为一个函数。这个函数将被传递关于被装饰元素的信息。

例如，假设我们想在一个类的构造函数中提供一些日志记录。进一步假设，出于某种原因，我们不想修改类内部的代码（也许我们自己没有编写它，并且不想弄乱别人提供的代码）。为此，你可以使用类装饰器。你可以这样做：



```
function logConstructor(inConstructor: Function) {
console.log(inConstructor);
}
@logConstructor
class Spaceship {
constructor() { console.log("constructor"); }
}
const s = new Spaceship();
```

这里，我们有一个函数 `logConstructor()`，用它来装饰 `Spaceship` 类。该类内部只有一个简单的构造函数。如果你在 playground 中运行这段代码，并在浏览器开发者工具的控制台中查看，应该会看到类似下面的输出：

```
VM68:9 class Spaceship {
constructor() { console.log("constructor"); }
}
VM68:12 constructor
```

当类被实例化时，该函数被调用。像这样的类装饰器始终只接收构造函数作为参数，但请记住，这是*运行时*的构造函数，这就是为什么我们得到的是整个 `Spaceship` 函数，而不是在源码层面定义的构造函数。在这个例子中，该构造函数被记录了下来。然后，类中定义的实际构造函数开始执行，这就是第二个日志输出的来源。这种装饰器机制为我们提供了修改类定义的机会，甚至可以返回一个全新的类定义（不过，你可以想象，如果不小心的话，这样做确实会把事情搞砸）。

注意

你可能会看到不同的 VM 值，或者根本看不到任何 VM 值，也可能它显示在右侧。这些情况都是正常的。VM 标记是 Chrome 开发者工具（以及其他一些浏览器的开发者工具）在无法识别某些 JavaScript 的源代码时使用的。VM 代表虚拟机，指的是 JavaScript 虚拟机，它最终当然是代码的源头。这种情况在使用 JavaScript 的 `eval()` 函数时经常发生，考虑到 TypeScript playground 的工作原理，不难想象它可能在某个环节被调用来实现所有功能，所以在某处看到这些 VM 字符串并不奇怪。它们对于我们在这里所做的工作也无关紧要，但了解其含义有助于避免潜在的困惑，即为什么你运行代码时看到的内容与这里打印的内容并非 100% 相同。

其他类型的装饰器如下：

*   **方法装饰器** – 放置于方法声明之前。装饰器函数将接收静态类的构造函数或实例成员的类的原型、被装饰方法的名称以及该方法的描述符。

*   **访问器装饰器** – 放置于访问器声明之前。装饰器函数将接收静态类的构造函数或实例成员的类的原型、被装饰访问器的名称以及该访问器的描述符。

*   **属性装饰器** – 放置于属性声明之前。装饰器函数将接收静态类的构造函数或实例属性的类的原型以及被装饰属性的名称。

*   **参数装饰器** – 放置于函数参数列表中参数名称之前。装饰器函数将接收静态类的构造函数或实例成员的类的原型、被装饰参数的名称以及该参数在函数参数列表中的序号索引。

装饰器工厂
有时，你可能希望向装饰器传递信息以改变其行为。为此，你可以创建一个装饰器*工厂*。简单来说，这是一个返回函数的函数。返回的函数是实际的装饰器函数，而返回它的函数则是装饰器工厂。

这听起来可能有点令人困惑，让我们通过代码来看一下：

```
function logConstructorFactory(inEnabled: boolean) {
if (inEnabled) {
return function(inConstructor: Function) {
console.log(inConstructor);
}
} else {
return function() { };
}
}
@logConstructorFactory(true)
class Spaceship {
constructor() { console.log("Spaceship constructor"); }
}
@logConstructorFactory(false)
class Spacestation {
constructor() { console.log("Spacestation constructor"); }
}
const s = new Spaceship();
const t = new Spacestation();
```

`logConstructorFactory()` 函数就是工厂。它返回一个函数，但具体返回哪个函数取决于传入的 `inEnabled` 参数。这使我们能够启用或禁用日志记录：当参数为 `true` 时，我们得到包含 `console.log()` 调用的函数；当参数为 `false` 时，我们得到一个空函数，这样在后者的情况下就不会进行日志记录。

然后，附加到 `Spaceship` 和 `Spacestation` 类的装饰器现在向它传递一个布尔值，为 `Spaceship` 类启用日志记录，并为 `Spacestation` 类禁用它。执行时，在控制台中你会看到：

```
VM73:11 class Spaceship {
constructor() { console.log("Spaceship constructor"); }
}
VM73:16 Spaceship constructor
VM73:22 Spacestation constructor
```

正如预期的那样，`Spaceship` 类的构造函数被记录了下来，但 `Spacestation` 的构造函数则没有。与普通的旧式装饰器一样，你可以将装饰器工厂用于所有五种类型的装饰器，而不仅仅是类装饰器。

第三方库
TypeScript 本身已经非常出色，但现代软件几乎不可能仅靠一种语言构建。你几乎肯定需要引入第三方库来辅助开发，而使用 TypeScript 完全可以做到这一点。
首先，显而易见的是，你可以使用任何你熟悉和喜爱的 JavaScript 库。一旦你的 TypeScript 被编译成 JavaScript，它既不知道也不关心你使用了哪些其他 JavaScript 代码。
但你也可以引入第三方 TypeScript 库，而这正是本节要讨论的主要内容。大多数情况下，你会像使用 NPM 中的任何其他模块一样，使用 NPM 将它们导入到你的项目中。

例如，假设你想在代码中使用流行的 Lodash 库。首先，你需要像安装其他 NPM 模块一样安装 Lodash：

```
npm install --save lodash
```

但现在，还有一个额外的步骤——你还必须导入另一个相关的库：

```
npm install --save-dev @types/lodash
```

这个额外的库被称为类型声明文件，有时也称为类型绑定文件，它负责告诉 TypeScript（更具体地说是 `tsc`）Lodash 使用和提供的所有类型信息。完成这一步后，你就可以在 TypeScript 代码中使用 Lodash 了：

```
import * as _ from "lodash";
_padStart("TypeScript + Lodash = COOL!", 10, "*");
```

就这么简单！更棒的是，由于有了那个类型声明文件，`tsc`（以及你选择的 TypeScript 开发工具）能够以 TypeScript 的方式理解 Lodash，从而可以提供与你自己的代码相同的警告、错误和智能提示功能。
在 NPM 中，大多数提供 TypeScript 绑定的库都有一个以 `@types` 为前缀的辅助库，因此在选择库时你应该寻找这些。当然，并非所有库都提供它们，但这可能会成为你决定使用哪些库、不使用哪些库的一个考量因素。

注意

有一点需要注意：如果你使用这样的库，你几乎肯定需要在 `tsconfig.json` 中添加一个排除规则，以跳过 `node_modules` 目录。如果不这样做，`tsc` 将尝试重新编译该目录中的任何 `.ts` 文件。



调试 TypeScript 应用
由于 TypeScript 会编译成 JavaScript，你当然可以直接使用与其他时候相同的工具来调试 JavaScript，无论是浏览器开发者工具还是某种完整的 IDE。但这并不理想，因为你调试的不是你编写的代码，而这通常不是你想要做的。此外，输出的 JavaScript 可能与输入的 TypeScript 看起来差异很大，因此即使你想这样做，也可能颇具挑战性。

鉴于 TypeScript 并非直接执行的代码，这似乎排除了使用调试器单步执行代码或执行调试器允许的其他操作的可能性。当然，你总是可以回归到使用老派的 `console.log()` 进行调试，有时这甚至比完整的调试器更简单，但大多数开发者更喜欢使用合适的、专门构建的工具，调试器就是其中之一。

幸运的是，有一种解决方案可以让你使用与常规 JavaScript 相同的大部分调试工具，而且非常简单：**Source Map**。

Source Map

Source Map 是一个附加文件，当你为 `tsc` 命令添加 `--sourceMap` 选项时，它就会被生成：

```
tsc --sourceMap app.ts
```

使用该选项后，你会发现，在生成的 `app.js` 文件旁边，现在还会有一个 `app.js.map` 文件。这个文件为调试工具提供了…… 听好了…… 一个*映射*（你肯定没想到吧！），它将原始的 TypeScript 源代码与生成的 JavaScript 源代码关联起来。
就是这么简单！

想看看这样的文件长什么样吗？给你：

```
{
"version": 3,
"file": "app.js",
"sourceRoot": "",
"sources": [ "app.ts" ],
"names": [ ],
"mappings": "AAAA,SAAS,KAAK,CAAC,SAAiB;IAC9B,KAAK,CAAC,YAAU,SAAS,MAAG,CAAC,CAAC;AAChC,CAAC;AACD,KAAK,CAAC,gBAAgB,CAAC,CAAC"
}
```

请注意，如果你查看一个真实的文件，它所有内容都在一行，但我在这里将其展开以便于理解。现在，需要明确的是，你实际上并不需要自己查看这个文件。事实上，当看到 `mappings` 属性时，它对我来说也意义不大（尽管其余部分我认为相当明显）！我确信我可以去查阅这个文件的工作原理，但最终，这并不重要。工具知道如何处理它，这才是关键。

现在，让我们回到第 [5](http://dx.doi.org/10.1007/978-1-4842-5738-8_5) 章以及那里的示例代码。还记得吗，如图 6-1 所示？

![](img/491030_2_En_6_Fig1_HTML.png)

一个带有弹出对话框的网页截图。对话框显示消息“hello, Luke Skywalker”和一个“ok”选项。

图 6-1
这是一个简单的例子，但它再次完成了任务！

为了唤起你的记忆，以下是那个精彩展示背后的代码：

```
function sayHi(humanName) {
alert("Hello, " + humanName + "!");
}
sayHi("Luke Skywalker");
//# sourceMappingURL=app.js.map
```

嘿，等等。这和第 [5](http://dx.doi.org/10.1007/978-1-4842-5738-8_5) 章的不一样！确实，最后一行之前是没有的。这一行告诉你的工具存在一个 Source Map 文件，这也是 `--sourceMap` 选项所做的另一件事。有了它，奇迹就发生了，正如你在图 6-2 中看到的那样。

![](img/491030_2_En_6_Fig2_HTML.png)

带有 Source Map 的网页截图。Source Map 末尾有“sourceMappingURL=app.js.map”这一行。

图 6-2
Source Map 行的魔力

如你所见，Chrome 开发者工具看到了这一行，因此它甚至能告诉你检测到了一个 Source Map。如果你看向左侧，你会看到别的东西：现在列出了一个 `app.ts` 文件！尽管 Chrome 本身不支持 TypeScript，但这个文件现在可用，点击它会显示图 6-3 中的内容，这应该一点也不令人惊讶。

![](img/491030_2_En_6_Fig3_HTML.png)

一个显示 app.ts 功能的窗口截图。该功能打开了一个使用 sayHi 函数的 4 行代码。

图 6-3
嘿，看，我们有了原始代码！

是的，我们现在有了我们现有的代码！但是请注意，要使此功能生效，`app.ts` 文件必须可用。因此，在一个真实的网站上，你需要将这个文件以及最终的 `.js` 文件部署到你的服务器上。因此，这通常不是你在生产服务器上想要做的事情。Source Map 是一种开发工具，而不是生产支持工具。

有了对原始源代码的访问权限，我们现在可以使用 Chrome 开发者工具提供的所有调试器功能，包括断点，如图 6-4 所示。

![](img/491030_2_En_6_Fig4_HTML.png)

一个窗口截图，展示了 app.ts 的调试过程，第四行被高亮显示。

图 6-4
使用 Chrome 开发者工具调试 TypeScript

执行暂停在 `alert()` 这一行，我们可以检查变量、单步执行代码，以及执行一个合适的调试器所允许的所有其他操作。
很酷，对吧？

可选链与空值合并
可选链和空值合并是两个 TypeScript 特性，它们实际上并非 TypeScript 独有，至少现在不是了。当我撰写本书第一版时，它们在 JavaScript 本身中还未完全准备好投入生产使用，但 TypeScript 实现了它们。在撰写本文时，大多数 JavaScript 引擎已经原生支持它们。
但是，你可能会问，它们是什么呢？！

好吧，让我们从考虑这段代码开始：

```
let captainOfPrometheis = ships.prometheus.getCaption()
```

如果 `ships` 对象是 `null` 会发生什么？那会导致一个错误，对吧？你不能访问一个 `null` 对象的属性，不是吗？在过去，你可能不得不这样做：

```
let captainOfPrometheus = "unknown";
If (ships !== null) { captainOfPrometheis = ships.prometheus.getCaption()
}
```

不过，现在有一种更好的方法：

```
let captainOfPrometheus = ships?.prometheus.getCaption();
```

现在，如果 `ships` 是 `null`，那么 `captainOfPrometheus` 将是 `undefined`，我们就避免了运行时错误。其中的问号就是可选链。简而言之，如果问号前的对象是 `null`（或 `undefined`），属性/方法访问链将被中断。

但是，你会注意到代码并不完全等价：没有可选链的版本在 `ships` 为 `null` 时会使 `captainOfPrometheus` 的值为 `"unknown"`。这就是空值合并发挥作用的地方：

```
let captainOfPrometheus = ships?.prometheus.getCaption() ?? "unknown";
```

你可以将 `??` 运算符后面的部分视为“后备值”。如果它前面的部分是 `null` 或 `undefined`，就会使用这个后备值。是的，如果你愿意，你也可以调用一个方法；它不必像这里一样是一个字面量值。
正如我所说，这些特性并非 TypeScript 独有，尽管 TypeScript——以及 TypeScript 团队——帮助将它们推向了 JavaScript。鉴于它们非常有用，我觉得它们值得在此一提。

总结
在本章中，你学习了一些更多的 TypeScript 概念，这些概念可能被认为是“高级”的（尽管这个形容词有待商榷）。我们讨论了诸如接口、命名空间、模块、装饰器、第三方库使用以及使用 Source Map 进行调试等内容。结合本章和上一章的内容，你现在已经具备了扎实的 TypeScript 知识基础。
在下一章中，我们将介绍构建应用所需的另一个工具：Webpack。

7. 完美收官：Webpack



在网页开发的美好旧时光里，事情很简单。你创建一个目录，如果稍微有条理些，可能再创建几个子目录，然后把所有资源都放进去：这里放一两个样式表，那里放几张图片，一些 HTML 文件，以及大量的 JavaScript 文件。然后，一个单独的 HTML 文件作为入口点，它会通过 `<head>` 中的标签引用，加载你所有的 JavaScript 文件，以及 CSS 文件和图片。

现在，从根本上来说，技术上仍然是这么运作的，但随着时间的推移，情况已经变得……更加混乱了。开发者们经常使用大量更小、更专注的库和工具包。我们构建的东西在复杂度上高出几个数量级，拥有更多需要包含的活动部件。

当然，人们已经意识到这并不高效。每个网络请求都是与服务器建立的一个新连接，而且许多请求必须串行发生，因此在资源加载（并以某种方式处理）之前，什么都不会发生。更糟糕的是，如果一个脚本文件在开始时就被加载，但直到用户执行某个特定操作时才需要它，那该怎么办？如果用户*从未*执行那个操作呢？你刚刚浪费了大量的时间和带宽，甚至可能拖慢了整个网站，结果却根本用不上它！

这还没谈到你必须如何自行组织代码，考虑诸如确保脚本按正确顺序加载，确保一个脚本所依赖的所有内容在使用前都已包含并加载，以及引用其他代码的代码能在运行时找到彼此等问题。

而所有*这些*，都还没谈到更新的 JavaScript 技巧，比如模块、跨浏览器开发的问题，以及希望在使用更现代编码技术的同时，仍然支持旧版浏览器（至少在一定程度上）的愿望。

随着这种演变的发生，没过多久，开发者们就开始寻找摆脱这种混乱局面的方法，于是“打包”的概念诞生了。在本章中，我们将讨论一个特定的打包工具：Webpack。

**什么是打包，以及如何创建一个打包？**
简单来说，打包（bundle）是网页运行所需的各种资源的集合体。打包中最明显的组成部分是 JavaScript，但在某些情况下，它也包含 CSS 甚至图片，这些图片被编码后用于数据 URL（如果你不熟悉这个概念，那就是将图片或其他文件进行 Base64 编码，并作为字符串包含在源中，最常见的是使用 `data:` 前缀的 `<img>` 标签）。打包通常是一个单独的文件，尽管没有规定说必须如此（嗯，我认为打包*总是*一个单独的文件，如果你有多个文件，那么实际上你拥有的是*多个*打包——但无论如何，基本概念是一样的）。打包的好处在于，它通常只需要一次网络请求，此外，在创建打包时，你还可以叠加其他优化，比如代码压缩和混淆等。

如何创建一个打包呢？在最基本的层面上，你可以手动将所有 JavaScript 文件简单地拼接成一个文件。这样做，你就得到了一个打包！但是，在这种情况下，它只是一个仅包含 JavaScript 的打包，没有 CSS 或图片等其他资源，而且更重要的是，当你这样做时，你必须负责确保所有内容顺序正确且没有冲突。IIFE（立即调用函数表达式）是解决这些问题的一种方法。如果你拼接的每个东西都在一个 IIFE 内部，那么（至少大部分情况下）就不用担心作用域冲突了。而且，这样一来，顺序也不再重要。不过，这个解决方案的问题是，每当一个文件发生变化，你就必须重新打包所有内容，再次手动拼接所有这些文件。

此外，判断是否包含了不再需要的内容也变得困难（术语“摇树优化”指的是判断一个包含的依赖是否实际上没有被使用，正如你将看到的，在这种方法中，这比 Webpack 的做法要困难得多）。除此之外，有时有些代码出于其他原因不应该出现在打包中，也许是因为它仅用于开发，或者仅用于页面的特定版本。那么，你可能需要创建某种简单的工具（也许只是一些 shell 脚本）来排除特定构建中不必要的内容（并考虑一下，如果你使用像 React 这样的库：如果你没有使用库的某些部分，那该怎么办？如果能把这些部分剔除，让打包更小，从而提升加载性能，那岂不是很好？）。

更进一步，说到 JavaScript，如果你能使用模块来组织代码，并且知道它在所有浏览器上都能正常工作，那岂不是很好？但今天的情况并非如此：并非所有浏览器版本都支持模块，而且那些支持的浏览器也存在一些需要处理的差异。无论你是从纯 JavaScript 还是 TypeScript 开始，情况都是如此，但使用 TypeScript 会更复杂，因为你还需要担心编译步骤（而且，可以肯定的是，TypeScript 编译器为你完成了大部分向后兼容的工作）。如果你能用模块组织代码，而不必自己操心编译 TypeScript，那你岂不是拥有了所有可能世界中最好的情况，对吧？

出于所有这些原因，一个能够智能地进行打包的好工具是必不可少的，而这就是 Webpack 的用武之地。



Webpack 到底是什么？
Webpack 并非市面上唯一的打包工具，但它已迅速成为事实上的标准，并且很可能被大多数 Web 开发者视为最佳选择。虽然它过去曾因不易上手而闻名，但这一情况在后续版本中已得到改善。现在，入门已经相当简单了！
不过，Webpack 能做的远不止打包代码。例如，它可以转译 TypeScript，甚至知道如何处理 React 及其 `.jsx/.tsx` 文件。因此，最终 Webpack 可以不仅仅是一个打包工具；它可以成为你 Web 应用程序的、恰当且功能完备的构建工具。其中大部分功能都是可选的，可以根据需要添加，所以一开始 Webpack 相当简单，但它具有高度可扩展性，能够满足你一路上的各种需求。
要使用 Webpack 处理你的应用程序，你只需要掌握几个核心概念。

依赖图
从一个基本的网页开始。你有一个 HTML 文件、一个或多个 JavaScript 文件、可能有一两个样式表，也许还有一些图片。如果从 HTML 页面入手，很容易理解它依赖于那些 JavaScript、样式表和图片文件。当然，浏览器可以在没有这些东西的情况下渲染 HTML，但如果没有这些额外资源，页面可能看起来完全不像你期望的那样（图片不会显示，如果页面依赖于某些 JavaScript 在加载时渲染内容，可能完全是空白，等等）。
当你告诉 Webpack 打包你的应用程序时，它会查看在项目目录中找到的所有文件（或者你明确指定的文件——我们很快就会看到如何配置 Webpack）。它会从单个起点（通常是 HTML 页面）的角度检查这些文件，并确定哪些文件依赖于哪些其他文件。它会根据这个分析构建一个所谓的*依赖图*，并据此确定需要包含哪些内容、可以丢弃哪些内容、各项内容的顺序等等。没有依赖图，Webpack 所做的一切都不可能实现，所以虽然你不会直接与之打交道，但理解 Webpack 正是通过这种方式为你工作至关重要。
然而，有了它，Webpack 就能智能地为你创建包含最少代码量的包，使你的网站或 Web 应用按预期工作，同时确保在此过程中尽可能高效地加载。

入口
当 Webpack 构建依赖图时，它在底层构建了一个树形结构，而任何树形结构都必须从一个点或节点开始，对于 Webpack 和 Web 应用程序而言，这个点就是一个模块。默认情况下，Webpack 会假定入口点名为 `./src/index.js`，相对于其运行的目录。当然，你也可以指定一个不同的起始入口点，我们很快就会看到如何操作。无论如何，Webpack 会从那个起始点开始，检查入口点，然后递归地检查它所依赖或引用的每个文件（或者它所引用的任何内容所引用的文件，依此类推，直到需要为止），从而构建依赖图。

输出
在上一节中，请注意我提到的默认入口点的位置：一个 `src` 目录（显然是 source 的缩写）。这是 Webpack 遵循的典型模式：一个 `src` 目录，存放所有未打包的源代码。但是 Webpack 把你的打包代码放在哪里呢？默认情况下，答案是一个名为 `dist` 的目录（distribution 的缩写）。此外，默认情况下，创建的包的名称为 `main.js`（*大多数*情况下，你会得到一个*单一*的包，实际上，在我们这里的讨论中，我们假设你*永远*只会得到*一个*包，因为多个输出包是一个更高级的话题，并且对于本书的目的而言，我们无需关心）。当然，所有这些都可以更改，以确保你得到想要的输出，并放在你想要的位置，但我们目前只考虑默认情况和基本概念。

加载器
一旦你知道了代码的起点、Webpack 如何通过分析代码生成依赖图，以及它将结果包放在哪里，就可以来看看加载器的概念了。加载器是以某种方式转换依赖项的组件。开箱即用时，Webpack 只理解一种东西：JavaScript（嗯，它也理解 JSON 文件，但鉴于 JSON 本质上是 JavaScript 的一个子集，所以实际上仍然只是一种东西）。要理解其他任何东西，你需要为 Webpack 指定一个加载器来处理它。但是，无论你只使用默认的 JavaScript 加载器还是添加更多加载器，加载器的工作都很简单：处理某种类型的文件，并将它们转换为有效的模块，这些模块可以添加到依赖图中，并最终被打包并由你的应用程序使用。
一个加载器有两个与之相关的关键属性：一个 *test* 属性和一个 *use* 属性。test 属性使 Webpack 能够确定应该转换哪些文件。use 属性指定要使用哪个加载器来处理它。当它们组合在一起时，就形成了一个 Webpack 将遵循的规则，基本上是说：“嘿，Webpack，当你遇到一个路径与 test 属性匹配的文件的引用时，请使用 use 属性指定的加载器来处理该文件，拜托了？”

举个例子，假设你想在最终的包中包含图片，并且希望这些图片在 JavaScript 中以 Base64 编码。Webpack 默认无法做到这一点，所以你需要添加一个加载器，在这种情况下，是一个名为 `url-loader` 的加载器。稍微提前说一下，Webpack 有一个配置文件，就像 TypeScript 和 NPM 一样。在其中，你可以添加一条规则：

```
module : {
rules : [
{ test : /\.(jpg|png)$/, use : { loader : "url-loader" } }
]
}
```

现在，每当 Webpack 在你的 `src` 目录中遇到扩展名为 .jpg 或 .png 的文件时，因为它们的名称会匹配 `test` 属性中指定的正则表达式，它将使用 `url-loader` 加载器对其进行编码并将其添加到包中。
不要纠结于这些细节，我们很快就会深入探讨，但这应该能让你很好地了解加载器是如何使用的。请记住，如果你的文件都是 JavaScript 文件，那么这就不必要了，因为 Webpack 知道如何自动处理它们（我将在接下来的章节中介绍少量加载器，但大多数情况下，如果你遇到一种你认为需要加载器的文件类型，你可以查看 Webpack 自带的加载器，网址是 [`https://webpack.js.org/loaders/`](https://webpack.js.org/loaders/)，该页面也提供了一些常见第三方加载器的链接）。

插件
插件是 Webpack 中可用的另一种机制。从概念上讲，它们与加载器类似，但服务于根本不同的目的，而这个目的几乎可以是任何事情！
需要优化你的包？用插件！需要将一些环境变量插入到你的包中？用插件！需要向你的包中添加 I18n 资源？用插件！想要在每个生成的包顶部添加某种版权声明？用插件！
我想你明白了吧！



与加载器类似，插件也需要在 Webpack 配置文件中进行声明，我之前简单提过这个配置文件，稍后我们会深入探讨。Webpack 自带了许多插件，包括以下这些：

*   **BannerPlugin** – 为每个生成的代码块顶部添加横幅
*   **CommonsChunkPlugin** – 提取代码块之间共享的公共模块
*   **CompressionWebpackPlugin** – 准备资源的压缩版本，以便通过 Content-Encoding 提供服务
*   **ContextReplacementPlugin** – 覆盖 require 表达式的推断上下文
*   **CopyWebpackPlugin** – 将单个文件或整个目录复制到构建目录
*   **DefinePlugin** – 允许在编译时配置全局常量
*   **DllPlugin** – 拆分代码包以大幅缩短构建时间
*   **EnvironmentPlugin** – 在 `process.env` 键上使用 DefinePlugin 的简写形式
*   **EslintWebpackPlugin** – 用于 webpack 的 ESLint 插件，可对源代码执行静态分析
*   **EvalSourceMapDevToolPlugin** – 允许对 eval 源码映射进行更精细的控制
*   **HotModuleReplacementPlugin** – 启用模块热替换 (HMR)
*   **HtmlWebpackPlugin** – 创建 HTML 文件来服务你的代码包
*   **IgnorePlugin** – 从代码包中排除特定模块
*   **LimitChunkCountPlugin** – 设置代码块数量的最小/最大限制
*   **MinChunkSizePlugin** – 保持代码块大小高于指定限制
*   **MiniCssExtractPlugin** – 为每个 JS 文件创建一个 CSS 文件
*   **NoEmitOnErrorsPlugin** – 在编译出错时跳过生成阶段
*   **NormalModuleReplacementPlugin** – 替换与正则表达式匹配的资源
*   **NpmInstallWebpackPlugin** – 在开发过程中自动安装缺失的依赖
*   **ProgressPlugin** – 报告编译进度
*   **ProvidePlugin** – 无需使用 import/require 即可使用模块
*   **SourceMapDevToolPlugin** – 允许对源码映射进行精细控制
*   **TerserPlugin** – 允许控制 Terser 的版本（用于源代码压缩）

你也可以添加各种第三方插件，但这涉及更广泛的讨论。如果内置插件足够用，你可能永远不需要进行这种讨论，但至少现在你知道如果遇到相关问题该去搜索什么了。

模式
每当 Webpack 执行构建时，都可以在以下几种模式之一中进行：`development`、`production` 或 `none`。使用哪种模式决定了哪些内置插件（如果有的话）会被启用，并控制传递给它们执行任务的选项。简而言之，模式决定了 Webpack 对你的代码包进行何种优化。
当模式为 `none` 时，正如你可能猜到的，它完全不进行任何优化。
当模式为 `development` 时，`NamedChunksPlugin` 和 `NamedModulesPlugin` 会被启用。此外，`DefinePlugin` 上的 `process.env.NODE_ENV` 选项会被设置为 `development`（顾名思义，这与将 Webpack 用于 Node 代码有关，如果你愿意，完全可以这样做；Webpack 并不仅仅用于客户端代码！）。
当模式为 `production` 时，`DefinePlugin` 上的 `process.env.NODE_ENV` 同样会被设置，但现在会启用 `FlagDependencyUsagePlugin`、`FlagIncludedChunksPlugin`、`ModuleConcatenationPlugin`、`NoEmitOnErrorsPlugin`、`OccurrenceOrderPlugin`、`SideEffectsFlagPlugin` 和 `TerserPlugin` 这些插件。结果就是得到一个经过更多优化的代码包，正如你对生产环境发布所期望的那样。
Webpack 构建的模式可以在其配置文件中设置，也可以作为命令行参数传入，因此你在设置方式上具有灵活性。

浏览器兼容性
简而言之，Webpack 默认支持所有符合 ES5 标准的浏览器（不支持 Internet Explorer 8 及更低版本）。Webpack 需要 `Promise` 对象来实现 `import()` 语句和 `require.ensure()` 语句。如果你愿意，仍然可以支持旧版浏览器，但这样做需要在使用这类语句之前加载一个 polyfill。Webpack 文档中有一个章节在 webpack.org 上讨论了这一点，但这不是我在这里要涵盖的主题，我只是想让你了解这一点。

Webpack 入门
好了，理论部分到此为止，让我们进入正题，看看 Webpack 的实际应用吧！
首先，在某个位置创建一个空目录，并初始化一个新的 NPM 项目：
`npm init -y`

注意

如果你没有跟着操作（我建议你亲自操作，而不是直接使用现有源代码，这样你才能亲身体验整个过程），这是本书源代码中本章的第一个示例。

接下来，你需要安装 Webpack 本身。我们将其本地安装到该项目中，以便在项目内管理依赖关系：

```
npm install --save-dev webpack
```

然后，创建一个 `src` 目录，并在其中创建一个名为 `index.js` 的文件。该文件的内容如下：

```
let a = 2;
let b = 5;
let c = a * b;
alert(c);
```

好的，虽然这段代码显然没什么特别之处，也完全用不到 Webpack 的优势，但我们仍然可以用 Webpack 来打包它，而且现在我们已经准备好这么做了！由于 Webpack 没有全局安装，我们知道不能直接执行它（如果它是全局安装的，你现在就可以在命令提示符下直接执行 `webpack`）。因此，要执行它，我们必须使用 `npx`，正如第 [4](http://dx.doi.org/10.1007/978-1-4842-5738-8_4) 章所讨论的那样：

```
npx webpack
```

当你这样做时，Webpack 会请求你安装 webpack-cli 模块，你应该允许它，因为如果不安装，你将无法继续！这将允许你执行 Webpack 命令。对于给定项目，你只需要在第一次执行 Webpack 时执行此操作。

注意

执行此命令时，你应该会看到一个关于未设置模式选项的警告。这没关系！如果你没有在配置文件中设置模式或像之前讨论的那样在命令行中传递它，Webpack 将默认使用生产模式，这对我们这里的目的来说没问题。

当此操作完成时，你应该会发现现在有一个 `dist` 目录，其中应该有一个 `main.js` 文件。回想一下，默认情况下，Webpack 会查找 `src/index.js` 作为入口点，并创建 `dist/main.js`，这正是我们在这里看到的，完全无需告诉 Webpack 任何关于我们项目的信息。
通常，你不会太关心输出文件的内容。一般来说，你很少会查看最终的代码包，更少会直接对其进行调试。你实际上必须相信 Webpack 正在为你做正确的事情，并且尽管它看起来可能大相径庭，但它生成的代码能够实现你原始代码的意图。是的，你有时可能会发现 Webpack（或加载器或插件）中的错误是一个问题，但就像语言编译器一样，你必须对工具抱有一定程度的信任。

变得更复杂
到目前为止，我们根本没有进行任何 Webpack 配置，而只是依赖其默认行为。在任何一个真正复杂的项目中，这很可能是不够的。那么，让我们开始配置 Webpack。为此，我们需要一个配置文件：

注意

这是本书源代码中本章的第二个示例。

```
npx webpack init
```

其结果是一个交互式过程，类似于图 7-1 所示。最后，我们会得到一个名为 `webpack.config.js` 的文件。但实际上，我们得到的远不止这些！



![](img/491030_2_En_7_Fig1_HTML.png)

输出窗口的截图。`npx webpack init` 命令。这组命令会引导你使用 webpack 初始化项目。

**图 7-1**
Webpack 初始化过程

如你所见，系统会询问一系列问题，答案完全取决于你的项目需求。它将使用哪种形式的 JavaScript（或 TypeScript）？哪种形式的 CSS？是否需要 PWA（渐进式 Web 应用）支持？是否想用 Prettier 来格式化代码？所有这些（以及更多）问题本身都可以作为独立的主题来讨论，但我并不打算在此详述所有细节。我们只是初步了解当像这样初始化一个项目时，Webpack 会询问哪些内容。Webpack 的文档会为你提供每个选项的详细信息。

最后，它会询问是否可以覆盖一些文件，在所有情况下答案都是“是”。通常，你可能不会事先创建 `index.js` 文件，因此无需覆盖它，但在这个例子中，该文件是存在的。此外，如果你全局安装了 Webpack，那么你也不需要先执行 `npm init` 步骤；你可以直接执行：

```
webpack init
```

由于这也会创建一个 NPM 的 `package.json` 文件，所以你实际上只需要做这一步，但这仅在 Webpack 全局安装的情况下才有效。由于本例中并非如此，我们必须先安装它，这就是为什么我们先执行了 `npm init`，以及为什么 Webpack 现在要求覆盖 `package.json` 的原因。之后，会自动执行 `npm install` 来安装 Webpack 添加到 `package.json` 中的所有依赖项，即它工作所需的一切。

然后，它就开始工作了！它会处理我们的源文件并从中生成一个 bundle。但它做的远不止这些！还记得我们在没有配置文件的情况下运行 Webpack 吗？我们得到了预期的输出文件，但却无法使用它。那时，我们需要创建一个 HTML 文件来加载 `main.js` 文件，才能看到预期的 `alert(10)`。然而，当你像这样初始化一个 Webpack 项目时，Webpack 实际上会在幕后为我们完成这一步。

> **注意**
>
> 如果你尝试自己操作，发现报错提示缺少 index.xhtml 文件，只需在项目根目录（与 `package.json` 文件同级）创建一个空文件即可解决问题。

更重要的是：它还提供了一个用于运行的 Web 服务器！你所要做的，如图 7-1 所示，就是执行：

```
npm run start
```

这将启动一个小型 Web 服务器，甚至会在你的默认浏览器中自动打开页面！启动后，打开你的 Web 开发者工具，你应该会在控制台中看到一条消息：“Hello World from your main file!”

但是，哎呀，我们并没有看到预期的 `alert(10)`。这是因为我们允许 Webpack 用所谓的“启动器”文件覆盖了我们最初编写的 index.js 文件，结果现在我们有了一个内容如下的 `index.js`：

```
console.log("Hello World from your main file!");
```

为了回到我们想要的状态，现在让我们打开那个 `index.js` 文件，并将之前的示例代码复制进去。保存文件，然后观察会发生什么：神奇的是，几秒钟后，页面会在浏览器中自动刷新，你会看到预期的 `alert(10)` 消息！发生的情况是，Webpack 持续监控源文件，当检测到文件发生变化时，它会自动执行一次构建。然后，它还会自动将更新后的代码部署到 Web 服务器，并且得益于它为我们创建的页面上的代码，它会自动为我们刷新页面。

此时，我鼓励你也查看一下浏览器中的代码（使用“查看源代码”功能）来看看 HTML 文件。然后，也务必查看它所引用的 JavaScript 文件。我想你会对里面的内容感到相当惊讶！它远比我们之前在示例中看到的已经相当冗长的代码还要复杂得多。但正是所有这些代码，才让 Webpack 为我们施展了这些魔法。再次强调，对于这类事情，你必须信任你的工具；我们几乎别无选择（我知道我可不想去调试我在那里看到的代码！）。

**配置**

当你执行 `webpack init` 命令时，会创建一个名为 `webpack.config.js` 的文件。现在让我们来看看这个文件（为简洁起见，省略了注释）：

```
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const isProduction = process.env.NODE_ENV == 'production';
const stylesHandler = 'style-loader';
const config = {
entry: './src/index.js',
output: {
path: path.resolve(__dirname, 'dist'),
},
devServer: {
open: true,
host: 'localhost',
},
plugins: [
new HtmlWebpackPlugin({
template: 'index.xhtml',
}),
],
module: {
rules: [
{
test: /\.(js|jsx)$/i,
loader: 'babel-loader',
},
{
test: /\.css$/i,
use: [stylesHandler,'css-loader'],
},
{
test: /\.(eot|svg|ttf|woff|woff2|png|jpg|gif)$/i,
type: 'asset',
},
],
},
};
module.exports = () => {
if (isProduction) {
config.mode = 'production';
} else {
config.mode = 'development';
}
return config;
};
```



这段代码实际上最终会由 Node 代表 Webpack 执行，因此它首先通过导入语句引入 Node 的 `path` 模块。接着导入了 `html-webpack-plugin` 模块，该 Webpack 插件负责生成用于加载最终打包文件并允许我们进行实时编辑的 HTML 文件。之后是一个标志，用于告知 Webpack 这是否为生产环境构建。最后，为处理 CSS 命名了一个加载器，该加载器将在后续使用（请注意，这只是一个 JavaScript 文件，因此你可以在此处使用完整的语言功能）。之后是 `config` 对象，其内容直接面向 Webpack 本身，用于配置其运行。`entry` 入口点被指定，因此如果你想更改作为依赖图树顶层的源文件，只需在此处提供文件名和相对路径即可。

接下来是 `output` 输出的一些配置，包括输出位置（`dist` 目录）和最终打包文件的名称。`devServer` 属性负责启用内置的 Web 服务器功能，并监控源文件的更改。然后是 `plugins` 属性，它是一个插件对象数组。如你所见，`html-webpack-plugin` 被实例化（即 `HtmlWebpackPlugin` 类的一个实例，该类在相关源文件中定义）并添加到数组中。但在此之前还有另一个插件：`webpack.ProgressPlugin`。你可能已经猜到，它负责在构建操作期间在屏幕上显示进度更新。

之后是 `module` 属性。这允许你告诉 Webpack 如何构建你的打包文件。其目标是提供一组规则。每条规则都有一个 `test`，它是一个匹配一个或多个文件的正则表达式。对于每条匹配的规则，指定的 `loader`（加载器）将用于转换文件，并且你可以为每个加载器提供选项。在这里，我们可以看到 Webpack 已将 Babel 添加到组合中，并指定任何 `.js` 或 `.jsx` 文件都应由其处理。Babel 加载器的配置看起来应该有些熟悉：你可以看到使用了我们在前几章中看到的 `presets`。还添加了一个用于处理 CSS 文件的加载器，使用了之前配置的名称。最后，添加了一个用于处理各种图像资源的加载器。

注意

如果你按照步骤操作后得到了不同的配置文件，请不要紧张。其内容取决于你选择的选项。此文件是根据你在图 7-1 中看到的选项生成的。

最后，定义了 `modules.exports` 变量来设置配置模式，该模式告诉 Webpack 这是否为生产环境构建，这会影响执行哪些优化。
老实说，即使这个配置对于许多项目来说也可能比你需要的更多。但这正是 Webpack 的美妙之处：它具有高度可配置性，因此当有需求出现时，只需快速查阅文档，就可能找到你需要的正确配置。

使用模块
到目前为止，我们查看的示例都是简单的 JavaScript 示例。但是，当我们想要使用像模块这样更高级的概念时会发生什么？正如你从前几章所知，模块并非在所有浏览器中都得到普遍支持。不仅如此，还有几种相互竞争的模块格式可用，而且它们通常不能互操作。这正是 Webpack 真正开始发挥其价值的地方。

注意

这是本书源代码中本章的第三个示例。

为了查看实际效果，让我们采用第二个示例并进行修改。首先，将 `index.js` 替换为以下内容：

```
import getA from "./module1";
import getB from "./module2";
alert(getA() * getB());
```

接下来，在 `src` 目录中创建一个名为 `module1.js` 的文件，并在其中放入以下内容：

```
export default function getA() { return 20; }
```

最后，再次在 src 目录中创建一个名为 `module2.js` 的文件，并在其中放入：

```
export default function getB() { return 30; }
```

现在，当你执行此操作时，如果你碰巧已经执行了 `npm run start` 并且没有停止它，你应该会看到 Webpack 在你操作时忠实地进行重建。如果你按照我在此处所说的顺序进行操作，你可能会在过程中看到一些构建失败，这没关系。如果你先编辑 `index.js`，Webpack 会尝试构建它，但此时还找不到 `module1.js` 和 `module2.js`。因此，你会遇到构建错误。这没问题，完全在意料之中。
但最终，一旦你对 `index.js` 进行了更改并添加了其他两个文件，你应该会得到一个成功的构建（或者，如果 Webpack 没有在监控，只需再次执行 `npm run start`）。无论哪种方式，你都应该看到页面在浏览器中启动，并且应该看到一个显示 600 的 `alert()` 消息，证明两个模块都与入口点打包在一起，并且一切按预期工作。
这演示了如何使用模块，以及 Webpack 如何正确解析并打包它们。它还表明，这现在可以在各种浏览器中工作，甚至包括那些不了解模块的浏览器。这可以说是 Webpack 的真正力量所在，因为现在你可以使用模块很好地组织代码，并且知道它将在所有浏览器（或 Node，如果这不是你将在浏览器中运行的代码）中工作。

TypeScript 何去何从？
作为最后一个主题，让我们讨论一下如何使用 TypeScript 代替普通的旧 JavaScript。我们将采用之前的第三个示例，并将三个源文件更改为 TypeScript。

注意

这是本书源代码中本章的第四个示例。

首先，我们需要将 TypeScript 本身添加到项目中，并且还需要引入一个新的加载器，让 Webpack 知道如何处理 TypeScript，即 `ts-loader`。首先安装两者：

```
npm install --save-dev typescript ts-loader
```

接下来，我们需要初始化一个 TypeScript 项目，你已经知道如何操作，但请记住，由于 TypeScript 安装在项目中，我们需要使用 `npx`：

```
npx tsc -init
```

这将为我们提供 Webpack 所需的 `tsconfig.json` 文件，其默认形式应该适用于此示例。

提示
如果我们从一开始就使用 TypeScript 支持初始化 Webpack 项目，那么这一步已经为我们完成了，但由于我们是在之前的项目基础上构建，我们无法做到这一点（好吧，我们可以像之前那样重新初始化项目，但正如你现在所知，这会覆盖一堆文件，而这次我们想避免这种情况，以展示动态向项目添加额外功能的过程）。

之后，我们必须告诉 Webpack 使用 `ts-loader`。为此，进入 `webpack.config.js` 文件，并将以下规则添加到 `modules` 对象中：

```
{
test: /\.ts?$/,
use: 'ts-loader',
exclude: /node_modules/,
}
```

然后，将 `entry` 属性的值更改为 `./src/index.ts`（将 .js 改为 .ts）。最后，将以下元素添加到 `config` 对象中：

```
-resolve : {
extensions : [ ".ts", ".tsx", ".js" ]
},-
```



现在，Webpack 已准备好处理 `.ts` 文件，并知道忽略 `node_modules` 目录（否则，它会尝试编译其中找到的任何 `.ts` 文件）。下一步是让一些 `.ts` 文件能够正常工作！进入 `src` 目录，将那里的三个文件从 `.js` 扩展名改为 `.ts` 扩展名。
由于，正如你所记得的，所有有效的 JavaScript 都是有效的 TypeScript，这应该就是我们需要做的全部工作。
完成所有这些后，如果你仍然让 Webpack 监视更改，那么你应该会得到一个干净的构建，并且页面应该已经刷新并显示了正确的 `alert()` 消息。如果没有，请再次运行 `npm run start`，并确保一切按预期工作。
这就是使用 TypeScript 替代 JavaScript 所需的全部操作！现在，你可以运用在前两章中学到的 TypeScript 领域的所有优点，让你的项目更加健壮！
至此，你已经掌握了构建大多数应用程序所需的 Webpack 基础知识。当然，Webpack 还有更多内容，实际上你可以读一整本关于它的书以及它提供的所有选项，我绝对鼓励你将来某个时候去读一读！它是一个强大的工具，如果你能更深入地了解它，它将为你提供很好的服务。但本章内容（加上我们将在后续章节中看到的一些其他内容）涵盖了*任何*项目（无论*任何*复杂度）都会用到的基础知识，而这正是关键所在：打好基础。

总结
在本章中，我们了解了 Webpack。你学习了它是什么、其基本概念、如何安装、如何用它创建基本项目以及如何配置它（至少是基本层面的配置）。至此，我们拥有了开始构建项目所需的所有工具！当你准备好后，请跳转到下一章，让我们开始享受乐趣吧！

8. 交付成果：MailBag，服务器

好了！舞台已就绪，演员已到位，观众席灯光渐暗……是时候拉开帷幕，开始演出了！
在本章以及接下来的三章中，是时候将你在前面章节中学到的所有知识付诸实践，构建一些真正的应用程序了！之后，我们将利用你目前学到的一些知识再构建一个应用，但会加入一些其他内容使其更有趣！对于每个应用，我们将使用 Node（或者对于第三个应用，使用 Django）构建一个服务器组件，并使用 React 构建一个客户端组件，但相似之处大致到此为止。这些应用彼此之间将非常不同，每个应用都将使用一系列支持技术来完成其功能。我们将使用不同的技术、方法和架构，以便你能尽可能广泛地了解现代全栈应用程序开发在现实世界中的样子。

我们在构建什么？
第一个应用程序将被命名为 MailBag。这是一个通用术语，特指一种用于收集、携带、分类和整理不同类型邮政物品的袋子。如果你曾见过你友好的邻居蜘蛛侠……呃，邮递员（或者更包容地说，邮递人员，但这样就不太符合这里的笑话了，所以请将就一下！）……背着一个装有邮件的袋子，那就是一个邮袋。如果你曾在约翰·韦恩的西部老片中看到一个人骑着马，背着一个装有邮件的袋子，那也是……注意了……MAILBAG（邮袋）！
不过，在我们的案例中，不涉及马匹，也没有邮政物品。不，我们关心的是数字邮件、电子邮件，或者说 email！将这两个词合并成 MailBag，我们就得到了一个电子邮件应用程序，或者更常见的叫法，一个**网页邮件**系统。这就是我们要构建的东西！

基本需求

任何时候构建应用程序，有一份需求列表都会有所帮助。那么，让我们为 MailBag 制作这样一份列表。要明白，我们并不是要完全复制 Gmail、Outlook Mail 或任何其他知名的网页邮件系统。不，我们将只构建这些系统提供功能的一小部分，但我们会涵盖那些可能是最核心的元素，并且我们会选择那些能让我们构建一个好用、有用，并且对你（读者）来说最关键的是具有教育意义的应用程序，同时其范围不会过于庞大：

*   MailBag 将由两部分组成：一个服务器，它将充当代理，并与某个邮件服务器通信；以及客户端，它将与我们的服务器通信以完成其工作。

*   MailBag 服务器将与一个电子邮件服务器通信，该服务器的详细信息将存储在 MailBag 服务器上的一个文本文件中（因此这是一个单用户系统），并且它将通过流行的 IMAP 协议（抱歉，POP3 用户！）与该电子邮件服务器通信以检索邮件，并通过 SMTP 协议发送消息。

*   MailBag 服务器将向客户端提供一个 API，允许客户端获取该账户的邮箱列表、所选邮箱的消息列表以及供客户端显示的相关消息详情。它将允许用户删除和发送消息。最后，服务器将提供联系人存储以及用于维护联系人的相关添加和删除功能。

*   本章全部关于服务器，因此客户端的详细信息将在下一章中介绍。不过，从高层次来看，在脑海中有一个画面会有所帮助。我相信你以前见过像 Gmail 这样的网页邮件应用程序，MailBag 在根本上并无不同。客户端将是一个基于 Web 的应用程序，可以在任何 Web 浏览器中查看。它将为用户提供其账户中的邮箱列表、查看所选邮箱内消息列表的能力，以及选择和查看消息并删除消息的能力。当然，它还将允许用户撰写新消息并将其发送到输入的电子邮件地址。我们还会为他们提供一个联系人列表，他们可以向其中添加人员（以及从中删除），并快速发起一封电子邮件。

目前，这就是我们需要知道的全部。在进行全栈开发时，有时采用这种“隧道视野”方法会很有帮助：此时，除了这些粗略的轮廓之外，我们并不关心客户端。相反，你首先主要考虑的是你的客户端需要什么样的 API，*然后*再考虑稍后构建客户端本身。当两者结合起来时，你就得到了完整的 MailBag 应用程序。但是，如果你不试图将整个事情看作一个整体而让自己不堪重负，那么这一切都会容易得多。正如我所说，一点隧道视野可能是件好事，所以我们将把它分成两部分，分别攻克。

设置项目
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

源文件概览

现在基本项目结构已经搭建好了，我们来谈谈构成服务器代码库的少量源文件，它们同样位于 `/server/src` 目录中。我们将逐一查看每个文件，但快速总结如下：

*   `main.ts` – 这将是主入口点，我们将在其中定义构成服务器向客户端提供的 API 的函数（下一节会有更多介绍！）。

*   `ServerInfo.ts` – 这将是一个配置文件，提供服务器将要连接的 IMAP 和 SMTP 服务器的详细信息，以及这些信息的存储位置。

*   `IMAP.ts` – 与 IMAP 服务器通信以列出邮箱和邮件并检索邮件的代码。其中会有一个 `Worker` 类。这是我们应用程序其余代码将使用的，以及一些我们需要的接口。

*   `SMTP.ts` – 与 SMTP 服务器通信以发送邮件的代码。与 IMAP 类似，这将有一个 `Worker` 类。

*   `contacts.ts` – 处理联系人（列出、添加和删除）的代码。同样，会有一个 `Worker` 类，以及一个用于描述联系人对象的接口。

除了这些，我们还会有一个我之前提到的、用于存储 IMAP 和 SMTP 服务器信息的配置文件，它位于 `/server` 目录中，名为 `serverInfo.json`。我们很快就会讲到它。
除了 NPM/Node 和 TypeScript 配置文件之外，这就是服务器代码库的全部内容。代码不多，但足以完成任务。

添加 Node 模块

下一步是添加我们将要使用的模块和库依赖项。只有五个，但它们对整个项目至关重要！稍后我们将详细讨论每一个，但现在，先添加它们：

```
npm install --save emailjs-imap-client@3.1.0
npm install –save express@4.18.1
npm install --save mailparser@3.5.0
npm install –save nedb@1.8.0
npm install –save nodemailer@6.7.7
```

先预览一下：`emailjs-imap-client` 将提供我们所需的所有 IMAP 功能；`express` 将使我们能够快速轻松地构建 API；`mailparser` 将用于访问邮件的实际内容；`nedb` 将为我们提供一些数据存储能力；而 `nodemailer` 将提供发送邮件的 SMTP 功能。

添加类型定义

添加依赖项固然很好，但由于我们使用的是 TypeScript 而非普通的 JavaScript，如果可能的话，我们也希望为它们提供 TypeScript 绑定。

这就引出了一个问题：如何判断某个库是否有 TypeScript 绑定？嗯，你当然可以随机尝试安装它们：

```
npm install --save-dev @types/express@4.17.13
```

通常，`@types/XXX`（其中 XXX 是库的名称）这种方式是可行的。但并非总是如此。肯定有更好的判断方法，对吧？确实有，那就是 definitelytyped.org。这个网站除了其他功能外，还提供了一个简单的搜索界面，如图 8-1 所示。

![](img/491030_2_En_8_Fig1_HTML.png)

类型搜索引擎页面的截图。它有一个用于搜索内容的搜索对话框。

图 8-1
definitelytyped.org 搜索引擎

如你所见，有几个可能的匹配项，然后你可以点击其中一个查看是否是你需要的。第一个几乎肯定是我们正在寻找的，点击它会显示图 8-2。

![](img/491030_2_En_8_Fig2_HTML.png)

“精巧的拖延机器”页面的截图。它在自述文件下列出了安装、摘要和详细信息等选项。

图 8-2
从搜索引擎点击链接会带你到 npmjs.com 上的详情页面

啊，就是这个！

为了节省你查找其他库的时间，我直接告诉你，除了前面显示的 Express 命令之外，你需要执行的命令是：

```
npm install --save-dev @types/mailparser@3.4.0
npm install --save-dev @types/nedb@1.8.12
npm install –save-dev @types/node@18.6.0
npm install –save-dev @types/nodemailer@6.4.4
```

请记住，类型绑定仅在开发时相关，而非运行时，因此使用了 `--save-dev`。另外请注意，在撰写本文时，`emailjs-imap-client` 还没有可用的绑定。这稍后会给我们带来一些小麻烦，但问题不大。最后，请注意 Node 本身也有 TypeScript 绑定，我们当然需要它们！

更便捷的开发环境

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

注意

如果出现编译器错误，nodemon 仍然会尝试启动应用，因为它不知道不应该这样做。这显然不会顺利，所以当你修改文件时，需要留意控制台，确保修改有效，并且在你期望的时候能够正常运行。

起点：main.ts
好了，既然我们已经设置好了开发环境和项目目录，终于可以开始编写一些代码了，从 `main.ts` 文件开始。也就是说，如果我们不需要先绕几个小弯子的话，我们*本来*就可以开始了！在进入代码之前，我们需要讨论几个概念，但不会花很长时间，我保证！完成这些之后，我们就可以进入 `main.ts` 文件，那是我们应用的起点。

快速绕道：是时候休息一下了（REST）
表述性状态转移（REST）是一组原则，当它们结合在一起时，描述了如何使用通用标准（通常是 HTTP）来定义客户端-服务器系统中的远程系统接口。尽管 REST 可以基于其他协议工作，但在实践中，除了 HTTP 之外，它很少被使用。REST 是一种与编程语言和操作系统无关的架构。它实际上只是一组最佳实践或模式，甚至并不那么严格！但它允许你以一种事实上的标准方式创建基于 Web 的 API。事实上，万维网就是 REST 架构风格的一种实现，无论你是否意识到这一点！

其核心概念是资源。在 REST 世界中，资源是一个抽象概念，它可以连贯且有意义地以一种能够通过 HTTP 传输的形式来表示。银行账户、用户记录、产品描述，以及用 JSON、XML 甚至纯文本文档形式描述的班级学生名单，都是资源的有效示例。这种文档形式代表事物的状态，无论是当前状态（当客户端从服务器检索资源时）还是更新后的状态（客户端发送给服务器的资源的新版本）。客户端通过向服务器请求资源的表示形式或向服务器发送新的表示形式来发起“状态转移”。当使用这种设计时，提供给客户端的 API 被称为 RESTful。

REST 的主要好处可能在于它的简单性和开销的减少。与必须在通信双方创建和解析的复杂 XML 消息不同，通常使用更简单的数据格式，最著名的是 JSON。这些格式通常更容易创建和使用，但代价是灵活性较差，这在验证方面有时会成为一个问题。

REST 的概念包含三个组成部分。一是 URL 以及如何使用它们来寻址特定资源或资源集合。二是 HTTP 方法及其含义。三是你所操作的已寻址资源的数据格式表示。让我们逐一审视这些问题。

URL 的乐趣与收益
简单来说，URL 允许你识别你想要与之交互的一个事物或一组事物。在 REST 世界中，URL 标识一个资源或一组资源。当然，你对 URL 了如指掌，因为你每天都在浏览器中使用它们。你也了解资源，即使你没有意识到这一点，因为网页本身就是一种资源。

使用 REST 时，你的 URL 几乎总是引用名词。例如，假设你的网站是 [`www.mysite.com`](http://www.mysite.com)。那么，在 REST 世界中，URL [`www.mysite.com/users`](http://www.mysite.com/users) 可能指的是你网站上可用的用户集合。`/users` 部分是你感兴趣的资源。如果你使用这样的 RESTful API，你会期望返回一个用户列表以及关于他们的一些数据（暂时不考虑数据格式的问题）。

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

注意



虽然我在这里展示了，但当你看到 RESTful API 的描述时，通常会发现它省略了域名：例如，只显示 `/users`、`/users/bill_gates` 或 `/users/add`。当然，域名仍然是必要的，以确保对特定资源的引用在整个互联网上是唯一的。

赋予方法含义

HTTP 方法是 HTTP `method` 头部属性中有效的一组值。例如，当你在浏览器中打开 [`www.google.com`](http://www.google.com) 时，你正在发起一个 HTTP GET 请求，其中 GET 就是方法。如果你像我一样抓取网络流量，如图 8-3 所示，你可以看到这些请求以及与之关联的 GET 方法（初始请求是针对 [`www.google.com`](http://www.google.com) 的，随后请求的是该页面加载的资源）。

![](img/491030_2_En_8_Fig3_HTML.png)

Firefox 网络浏览器的截图。一个谷歌搜索引擎，以及用户名和 GET 方法参数。

图 8-3
抓取一些 HTTP 流量

在 RESTful 接口中，最常见的 HTTP 方法，即 GET、POST、PUT 和 DELETE，被赋予了特定的含义：

*   **GET** – 检索一个（或多个）资源。GET 是唯一被认为是“安全”的方法，意味着它不会导致服务器上的数据更改。
*   **POST** – 创建一个新资源（不安全）。
*   **PUT** – 更新一个现有资源（不安全）。
*   **DELETE** – 删除一个现有资源（不安全）。

现在，如果你上网查阅 REST，你可能会看到这些方法有一些不同的含义，特别是对于 POST 和 PUT。有时，你会看到这样的说法：PUT 用于单个资源的创建和更新，而 POST 用于多个更新。有时，你也会看到建议说，两者都应该使用 POST。另一种观点认为，POST 应该用于不完全符合 REST 模型的情况，比如用户登录请求。这些方法中的任何一种都是有效的，因为它们仍然遵循 REST 的基本原则：URL 定位资源，HTTP 方法描述动作，以及表示对象当前状态（正在转换到或来自的状态）。REST 的解释具有灵活性；这正是关键所在。

数据格式对决
REST 三要素的第三部分是状态及其表示。当我们谈论状态时，我们指的是给定资源的当前状态或未来状态。当你发出 GET 请求时，你是在请求资源的当前状态。当你 POST、PUT 或 DELETE 资源时，客户端是在说明操作完成后资源应该处于的未来状态。
当你执行 GET 或 DELETE 时，完成操作所需的所有信息都作为 URL 和 HTTP 头部的一部分指定。方法在头部中，资源在 URL 中，无论它指的是资源集合（例如 `/users`）还是单个资源（例如 `/users/bill_gates`）。
当你执行 PUT 或 POST 时，通常需要传输更多信息。对于一个用户来说，可能是用户名和密码。在这些情况下，数据在 HTTP 请求的正文中传输。类似地，当你 GET 一个资源时，传输的状态也在正文中。
你传输给服务器的数据，或者服务器返回给你的数据，会采用什么形式？简短的回答是，它可以是任何可以通过 HTTP 发送的格式，并且仍然是有效的 REST。然而，JSON 是迄今为止最常用的状态表示格式。其原因很可能是在浏览器中使用 JavaScript 生成和消费 JSON 非常简单，而大多数 RESTful API 正是通过这种方式访问的。JSON 本质上是一种简单的数据格式，即使你需要手动编写代码来生成它，也极其容易（通常不比调用 `JSON.stringify(x)` 来转换对象 `x`，以及类似地，调用 `JSON.parse(x)` 来将 JSON 字符串 `x` 转换为实际对象更复杂）。它比 XML 更简单，并且不需要像 SOAP（简单对象访问协议，用于经典非 RESTful Web 服务的格式）那样基于 XML 的独特语言。
JSON 的缺点在于它对数据类型和结构的要求不够严格。虽然有人尝试为 JSON 创建类似于 XML 模式的东西，其想法是可以根据模式验证 JSON 文档，但这些尝试并未取得很大成功。部分原因是 JSON 非常灵活，而这种灵活性加上其简洁性正是其可取之处。
无论你是否使用 JSON，任何 HTTP 请求，无论是发送到服务器还是来自服务器，都应该指定 `Content-Type` 头部，以便状态表示的接收者知道如何处理它。有时，这种处理是自动的，并且由于你用来进行远程调用的库，它会在你没有专门编码的情况下发生。

对于除 GET（其含义不言自明）之外的各种 HTTP 方法，关于其响应应该是什么存在争议。当你 DELETE 一个资源时，应该返回什么？有些人说应该返回被删除的资源，而另一些人则认为应该显示某种简单的操作成功指示。类似地，当你 POST 一个新资源时，你是否会得到用于 GET 该资源的唯一资源标识符？或者，你发送的资源副本会被回显？也许一个简单的“OK”标识就足够了？你很快就会看到我为这个项目所做的选择，但这最终是一个你需要自己回答的问题，因为与 HTTP 方法的含义一样，没有“一刀切”的答案。



# 额外支柱：响应状态码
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

注意

为简单起见，MailBag 将省略前面文本中所示的状态码，在所有非错误情况下仅返回 200。这样做本身并没有什么问题，有些人实际上更喜欢这种方法，并认为出于简洁的原因它更好。关于 REST 的大多数事情，至少在现实世界中，更像是指导方针而非你必须遵守的硬性规则，这就是一个例子。

# 另一个快速插曲：Express，为了乐趣和效益
Express（[`https://expressjs.com`](https://expressjs.com)）可能是目前最流行的 Node 模块，它是一个用于创建 Web 应用程序的极简（但高度可扩展）框架，为开发者提供了一套强大的功能，可以从应用程序代码中消除大量样板代码。Express 提供了广泛的 API、实用方法以及它所谓的中间件，以满足现代 Web 应用程序日常所需的许多功能。作为一个极简、轻量级的框架，意味着 Express 在提供所有其他功能的同时，还能提供出色的性能。

Express 对于编写 RESTful API 代码特别有用，但绝非仅限于此。如果你回顾一下第[2](http://dx.doi.org/10.1007/978-1-4842-5738-8_2)章，其中展示了 Node 中 Web 服务器的基本结构，你会注意到那里没有提到 HTTP 方法。实际上，任何类型的任何请求都将由提供的单个回调函数处理。这意味着如果你想实现一个 RESTful 服务，该回调函数需要检查请求对象，确定 HTTP 方法，然后相应地分支处理。这并不特别困难，但这是你必须自己编写的代码，而且可能会变得混乱。此外，由于 REST 基于 URL 结构，你需要编写代码来解析 URL，以确定要处理哪个资源。同样，这并非高深莫测，但也是你必须自己完成的工作。

使用 Express 可以避免所有这些麻烦。相反，你可以编写如下代码：

```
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

注意

对于本章及接下来五章中的所有源代码清单，所有注释都已从代码中移除，并且代码可能经过了一些压缩和重新格式化，以节省印刷页面上的空间。不过，书中的实际可执行代码与源代码包中的代码是相同的。

```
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

```
const app: Express = express();
```

正如上一节所讨论的，这创建了我们的 Express 应用。现在，是时候为 Express 添加一些中间件了，也就是我们需要 Express 应用使用的一些额外功能：

```
app.use(express.json());
```

这个中间件负责解析包含 JSON 的传入请求体，我们很多请求都会包含 JSON。得益于这个中间件，我们的应用代码将接收到由传入数据生成的 JavaScript 对象，省去了我们自己解析的麻烦。

接下来，我们需要考虑这个服务器需要做什么。首先，当然，它需要提供 RESTful 端点，供我们的客户端应用调用以完成其工作。但它还需要做另一件事：它需要将我们的客户端代码提供给请求它的浏览器。之前讨论 Express 时，我提到过，虽然它非常适合编写 REST API，但这并不是它*全部*的用途。它还可以充当一个基本的 Web 服务器（考虑到你知道 Node 本身就能做到这一点，这很合理！），启用这个功能非常简单：

```
app.use("/",
express.static(path.join(__dirname, "../../client/dist"))
);
```

静态中间件是 Express 提供的另一个用于提供静态资源的内置中间件。你只需要告诉它这些资源在哪里，任何映射到这些资源的请求都会被处理。我们还没有构建这些资源——这正是下一章的内容——但根据我们创建的目录结构，你知道它们一定在 `client` 目录下，并且可以进一步假设它们在 `dist` 目录中，就像服务器一样。不过，我们需要这个目录的完整路径，这就是 `path` 模块发挥作用的地方，特别是它的 `join()` 方法。这里，我们使用了 Node 提供的一个内置变量 `__dirname`，它表示当前脚本所在的目录名，并将其与指向 `client/dist` 目录的相对路径结合起来。`path.join()` 方法会处理所有路径歧义，最终我们得到一个完全限定的路径，其中包含适用于当前操作系统的正确分隔符，然后将这个路径传递给 `express.static()`。仅此而已，Express 就能为我们即将构建的客户端代码充当 Web 服务器了。

接下来，我们需要耍一个小花招，以便我们稍后的 REST 函数能够正常工作：

```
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

REST 端点：列出邮箱



在完成上述准备工作后，我们可以开始为服务添加客户端所需的各种端点，首先是一个获取邮箱列表的函数：

```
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

REST 端点：列出消息

现在我们已经有了获取邮箱列表的处理程序，让我们创建一个用于获取特定邮箱中消息列表的处理程序：

```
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

REST 端点：获取消息

接下来，我们需要一个函数来获取特定邮箱中特定消息的正文内容，因为获取消息列表的函数只会获取每条消息的元数据，而不是实际的消息本身：

```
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

再次强调，相同的基本模式，只有一些细微差别。这次，我们需要路径中的两个令牌：邮箱名称和要检索的消息的 ID。之后，这次我们调用了一个不同的方法（`getMessageBody()`），现在我们得到一个简单的字符串返回，即消息的内容。另外，请注意，因为请求参数始终是字符串，但 `getMessageBody()` 函数需要整数类型的 ID，这就是为什么需要 `parseInt()` 的原因。
最后，检索到的消息正文通过调用 `inResponse.send()` 以纯文本形式返回（客户端将负责处理这可能是一封基于 HTML 的消息的情况）。还要注意，如果服务器上找不到该消息（理论上不应该发生，但并非不可能），`getMessageBody()` 调用的返回值可能是 `undefined`。因此，为了成为优秀的 TypeScript 公民，我们需要 `string | undefined` 类型注解，这被称为联合类型。这仅仅意味着返回值可以是字符串或 undefined，这能让 TypeScript 编译器满意！

REST 端点：删除消息

接下来，客户端将需要删除消息的能力：

```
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

REST 端点：发送消息

现在，是时候实现发送消息的端点了：

```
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

REST 端点：列出联系人

在构建完所有邮箱和消息功能后，我们现在需要将注意力转向处理联系人所需的端点。共有三个端点，首先是一个列出联系人的函数：



```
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

REST 端点：添加联系人

类似地，添加联系人就像发送消息一样，是另一个 HTTP POST 函数处理器：

```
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

REST 端点：删除联系人

我们只剩下一个端点需要实现，那就是删除联系人的端点。你可能已经猜到，它看起来与删除消息的端点非常相似：

```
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

必须知道我们在和谁通信：ServerInfo.ts

显而易见，用于 IMAP 和 SMTP 的 `Worker` 类需要知道它们正在与哪个（或哪些）服务器通信。如果没有某个地方的 IMAP 服务器和 SMTP 服务器，代码就无法接收或发送电子邮件。这就是 `ServerInfo.ts` 文件发挥作用的地方：

```
const path = require("path");
const fs = require("fs");
```

首先，我们再次导入 Node 的 path 模块，以及 fs 模块（即文件系统模块）。请注意，在导入 Node 模块时，通常不需要为引用它们的变量指定类型。

我们需要这些模块来读取存储的服务器信息。这些信息将存储在 `/server` 目录下名为 `serverInfo.json` 的文件中。该文件的内容将是：

```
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

```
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

```
export let serverInfo: IServerInfo;
```

现在，目标是读取 `serverInfo.json` 文件，创建一个符合 `IServerInfo` 接口的对象，并且让 `serverInfo` 变量指向该对象。使用 Node 来完成这个任务很简单：

```
const rawInfo: string =
fs.readFileSync(path.join(__dirname, "../serverInfo.json"));
serverInfo = JSON.parse(rawInfo);
```

使用 `fs.readFileSync()` 函数将文件读取为纯字符串，再次使用 `path.join()` 来获取文件的完整路径。最后，我们将字符串解析成一个对象并赋值给 `serverInfo`。就是这样！之后，内存中就有一个包含连接服务器所需信息的对象了！是的，这意味着 MailBag 是一个单用户网页邮件应用程序，也意味着你不能通过 UI 本身更改服务器信息（嗯，我想你得相信我，直到下一章，但这是真的），我们可以将其视为一个特性，而不是一个 bug！不过，你可能需要留意后面的“建议练习”部分。提示！提示！

是时候发送邮件了：smtp.ts

好了，有了在 Express 中构建的基本 API，让我们开始看看两个 `Worker` 类之一——用于发送电子邮件的 `SMTP.Worker` 类背后的代码。这个类位于 `SMTP.ts` 源文件中，它利用了一个 Node 模块来完成繁重的工作，这也是我们理解应用程序代码首先需要查看的内容：

```
import Mail from "nodemailer/lib/mailer";
import * as nodemailer from "nodemailer";
import { SendMailOptions, SentMessageInfo } from "nodemailer";
const nodemailer = require("nodemailer");
```

当然，和大多数模块一样，我们从一些导入开始。前三个与 nodemailer 模块相关，我们接下来会快速了解一下这个模块，所以暂时跳过它们。除此之外，我们还从之前查看过的 `ServerInfo.ts` 文件中导入了 `IServerInfo`，该文件包含了连接 SMTP 服务器所需的信息。

之后，我们开始定义 `Worker` 类：

```
export class Worker {
private static serverInfo: IServerInfo;
constructor(inServerInfo: IServerInfo) {
Worker.serverInfo = inServerInfo;
}
```

实例化时，必须传入服务器信息，然后将其存储在静态成员 `serverInfo` 中。坦白说，将这个成员设为静态是多余的，因为这个类每次使用时都会实例化，所以设为静态并没有实际意义。我这样做只是为了提醒你，在 TypeScript 中，类*可以*有静态成员（而且在这种情况下，设为静态也*没有坏处*）。
这个类的 `sendMessage()` 方法是真正起作用的地方，但在我们查看它之前，需要先快速绕道了解一下（实际上可能不止一次）。



快速绕道：Nodemailer
nodemailer 模块（[`https://nodemailer.com/about`](https://nodemailer.com/about)）
是一个 Node 模块，
用于 Node 应用程序，实现“像蛋糕一样简单”的邮件发送（这不是我的
原话，是作者自己说的——不过我个人*确实*赞同这个说法！）。这个模块很棒，因为它只是一个单一的
模块，没有任何依赖，这在 Node 世界中实属罕见。

使用起来很简单：你创建一个“传输器”（transport），这是一个知道如何通过特定协议（最常见的是
SMTP）来发送邮件的对象，为传输器提供连接所需的任何信息，
然后你在传输器上调用 `sendMail()` 方法，
向其传递要发送的邮件详情。真的，就这么简单！事实上，它简单到
我在这里都不打算展示示例代码，而是直接向你展示
MailBag 中使用的真实代码，并将其作为示例！

另一个快速绕道：泛型
但首先，在进入代码之前，我必须先谈一个
TypeScript 的话题，直到现在它还不是必需的：泛型。

简单来说，泛型是一种编写能够处理多种类型的代码的方式。它并非 TypeScript 特有的概念，但在
TypeScript 中经常出现。演示泛型的经典示例如下：

```
function echoMe(inArg: string): string { return inArg; }
```

这是一个简单的函数，除了返回传入的参数外什么都不做。由于参数和返回类型相同，这是一个非常
受限的函数：它只适用于 `string` 类型。如果我们想对
`number` 类型做同样的事情呢？例如，有两种选择。一种是：

```
function echoMe(inArg: any): any { return inArg; }
```

将参数和返回类型都设为 `any`（或者指定类型并让 TypeScript 推断为 `any`）是可行的，但
这放弃了 TypeScript 在类型安全、IDE 自动补全以及所有那些好东西方面的许多核心优势。另一种选择
是将 `echoMe()` 改为 `echoString()`，然后
添加第二个函数：

```
function echoNumber(inArg: number): number { return inArg; }
```

当然，这样也行，但现在我们不能仅仅为 `string` 或 `number` 调用 `echoMe()`，而这
才是理想的答案，不是吗？

那么，泛型就派上用场了！使用泛型，你可以这样做：

```
function echoMe<T>(inArg: T): T { return inArg; }
```

诀窍是在函数名后面添加 `<T>`。这被称为类型变量（有时
称为类型参数或泛型参数，但它们的含义相同，
我个人更喜欢类型变量）。字母 `T` 只是一个占位符——你可以使用任何有效的标识符。但 `T` 是最典型的，所以
我就用它了！有了这个，我们可以在任何其他地方指定 `T`，比如
在参数列表中作为 `inArg` 的类型以及作为返回类型。TypeScript 现在允许传入任何类型，但仍然可以在适当（且可能）的情况下提供关于类型问题的警告和错误。然后你可以像平常一样调用它：

```
alert(echoMe("hello"));
```

然而，如果你现在这样写，你会获得更多好处：

```
alert(echoMe<string>("hello"));
```

这样，TypeScript 会强制
参数是 `string` 类型。当它只是一个像这样的静态字符串时，你没有任何收获，但想象一下这样的情况：

```
// a 是传入你函数的某个数组
for (let i = 0; i < a.length; i++) {
    alert(echoMe(a[i]));
}
```

现在，如果数组的类型不是 `string`，TypeScript 会报错，但你仍然可以以同样的方式为 `number` 或任何其他类型使用 `echoMe()`。

请注意，你不必为返回类型使用相同的类型。例如：

```
function echoMe<T>(inArg: T): string {
    return "-" + inArg + "-";
}
alert(echoMe<number>(42));
```

这里，`inArg` 的类型将是 `number`，但我们返回的是一个 `string`。

不过，泛型不仅仅用于函数参数和返回类型。我们也可以将它们应用于接口：

```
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

```
interface Args<arg1Type, arg2Type> {
    arg1: arg1Type, arg2: arg2Type
}
```

但这对我来说有点多余，不过它确实说明了一点：你实际上可以使用任何你想要的合法标识符；它甚至不需要是单个字母。
接下来，声明了 `logTypes()` 函数，它也有两个类型变量。我还指定了返回类型必须遵守 `Args` 接口的约定，并且再次使用泛型来确保允许任何类型。在函数内部，它只是将两个传入变量的类型输出到控制台，然后返回一个类型为 `Args` 的对象，该对象将传入的参数赋值给其属性。执行时，在控制台中你会看到一行显示“string number”，这证明了在调用 `logTypes()` 时，以及在 `logTypes()` 内部和 `Args` 中，类型都被正确地应用了。请记住，在调用 `logTypes()` 时附加 `<string, number>` 是可选的，因为如果你不写，TypeScript 会推断类型，但我建议这样做是一种良好的编程习惯。

虽然这并不是 TypeScript 中泛型的全部功能，但这些是基础知识，其他一切都只是主题的变体，所以我认为这对于基础知识来说已经足够了。请记住，使用泛型并不总是有意义的，但有时它非常有用，有时你可能会发现你不得不使用它。我们很快就会看到这样一个案例。

回到代码！
好了，现在我们可以看看 `sendMessage()` 方法了，这是 `Worker` 类中唯一剩下的东西。

Worker.sendMessage( )

`sendMessage()` 方法接收一个必须遵守由 nodemailer 定义的 `SendMailOptions` 接口的对象。`inOptions` 对象可以包含诸如 `from` 地址、`to` 地址、抄送地址（`cc`）、密送地址（`bcc`）、邮件的 `subject`（主题）以及邮件的文本内容（`text`）等字段。MailBag 作为一个简单的客户端，只支持 `from`、`to`、`subject` 和 `text`：

```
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

是时候获取邮件（以及其他内容）了：imap.ts
在了解了如何发送消息之后，现在是时候了解如何接收消息了——以及如何列出邮箱和其中的消息！此功能位于 `IMAP.ts` 源文件中。

不过，在我们查看实际代码之前，我们又要进行一次我似乎很喜欢的“小插曲”，这次是讨论两个 Node 模块，用于处理 IMAP 协议和解析接收到的邮件正文。

快速插曲：emailjs-imap-client 和 mailparser
emailjs-imap-client 模块（[`https://github.com/emailjs/emailjs-imap-client`](https://github.com/emailjs/emailjs-imap-client)）负责代表 MailBag 与 IMAP 服务器交互。它自称是“满足您所有 IMAP 需求的低级 IMAP 客户端”。简短，但精辟！

使用它相当简单。首先，创建一个客户端：

```
const client = new ImapClient(host[,port][,options]);
```

端口和选项是可选的，只有主机是必需的。完成后，您发起一个连接：

```
client.connect().then(() => { /* 做你想做的事 */ });
```

简而言之，这就是使用它的全部内容。当然，要完成实际工作还需要更多代码。例如，要获取邮箱列表并将其记录到控制台：

```
client.listMailboxes().then((mailboxes) => {
console.log(mailboxes);
});
```

对于许多操作，您需要先选择一个邮箱。这很容易做到：

```
client.selectMailbox().then(mailbox) {
// 做你的工作
});
```

我相信你已经明白了。几乎所有你能用 emailjs-imap-client 做的事情都是以同样的方式完成的。但是，你也可以使用 async/await 方法，正如你将在 MailBag 代码中看到的那样。

除了这个模块，我们还将使用 mailparser 模块（[`https://nodemailer.com/extras/mailparser`](https://nodemailer.com/extras/mailparser)）。原因是，当我们检索消息时，其结构相对复杂，使用起来可能比较棘手。例如，如果正文包含嵌入的图片怎么办？如何处理它们？如何将所有头部信息（如发件人、收件人和密送地址）转换成易于使用的形式？如果你自己编写代码来处理这样的消息，你会很快发现其复杂性急剧膨胀。最好让一个合适的模块来完成这项工作，而这正是 mailparser 所做的。

在最简单的形式中，你可以使用 mailparser 提供的 `simpleParser`：

```
const simpleParser = require("mailparser").simpleParser;
simpleParser(source[,options], (err, parsed) => {});
```

`source` 参数是唯一必需的参数，它当然就是消息本身，在我们的例子中，是由 emailjs-imap-client 为我们检索到的消息。你将得到一个 `ParsedMail` 对象。该对象包含几个属性，包括 `subject`、`from`、`to`、`date` 和 `text`（消息的纯文本正文）。

与 emailjs-imap-client 一样，该 API 是为 async/await 调用设置的，MailBag 代码也将以这种方式使用 mailparser。

回到代码！

好了，现在来看实际的 `IMAP.ts` 代码！像往常一样，我们从一些导入开始：

```
const ImapClient = require("emailjs-imap-client");
import { ParsedMail } from "mailparser";
import { simpleParser } from "mailparser";
import { IServerInfo } from "./ServerInfo";
```

在这一点上，这些应该是不言自明的。我们知道我们需要上一节讨论的两个模块，没有服务器信息它们就无法工作，所以让我们继续看第一个定义的接口：

```
export interface ICallOptions {
mailbox: string,
id?: number
}
```

我们需要在这里构建四个函数：一个用于列出邮箱，一个用于列出邮箱内的消息，一个用于检索消息，一个用于删除消息。其中，后三个需要调用者指定邮箱名称和消息 ID。更准确地说，所有函数都需要邮箱名称，但只有检索和删除消息需要 ID。因此，`id` 属性被定义为可选的，以便我们可以在所有情况下使用它。

接下来，我们需要一个消息本身的接口：

```
export interface IMessage {
id: string, date: string,
from: string,
subject: string, body?: string
}
```

这将在列出邮箱中的消息以及检索单个消息时使用。区别在于，列出消息时，不会返回消息的正文。我们将有一个单独的函数供客户端调用以获取正文。我们这样做是为了节省带宽：在不确定是否需要正文时（例如列出消息时），返回整个正文是没有意义的。在用户点击消息之前，正文（显然是消息的主体，至少在大多数情况下）是不需要的。这就是为什么 `body` 是可选的。

接下来，我们需要一个邮箱的接口：

```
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

现在，我们遇到的第一个真正的方法是 `connectToServer()`。这是为了避免冗余：所有其他方法在连接到 IMAP 服务器时都会使用它。它负责创建 emailjs-imap-client 对象并将其连接到服务器：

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

Worker.listMailboxes( )

接下来是四个主要方法中的第一个，它是用于列出邮箱的方法：

```typescript
public async listMailboxes(): Promise {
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

首先，我们使用之前的 `connectToServer()` 方法获取一个客户端。然后，简单地调用 `client.listMailboxes()` 来获取列表。接着我们调用 `client.close()`，因为不再需要连接了（请注意，在某些情况下客户端实际上无法重用，所以为了避免问题并保持简单，我假设它*总是*如此；因此，每次方法调用都会关闭连接并构建一个新的客户端）。

现在，这里有一个复杂之处：你获得的邮箱列表是分层的。例如，你得到的可能是这样的：

```json
{ "root": true,
"children": [
{
"name": "INBOX", "delimiter": "/", "path": "INBOX",
"children": [],
"flags": ["\\HasNoChildren"],
"listed": true, "subscribed": true
},
{
"name": "[Gmail]", "delimiter": "/", "path": "[Gmail]",
"flags": ["\\Noselect","\\HasChildren"],
"listed": true, "subscribed": true,
"children": [
{
"name": "All Mail", "delimiter": "/",
"path": "[Gmail]/All Mail",
"children": [],
"flags": ["\\HasNoChildren","\\All"],
"listed": true, "specialUse": "\\All",
"specialUseFlag": "\\All", "subscribed": true
}
]
}
]
}
```

这是一个问题，因为在客户端上，我想要呈现一个扁平的邮箱列表。除了这个问题之外，客户端只关心 `name` 和 `path`，这里提供的其他属性都不需要。所以，我们有一些工作要做！
`iterateChildren()` 函数被递归调用来处理层级结构。对于遇到的每个邮箱，无论它在层级结构中的哪一层，它都会被添加到 `finalMailboxes` 中。但添加的是一个仅包含 `name` 和 `path` 的新对象。然后，`children` 属性被传递给 `iterateChildren()` 以继续遍历层级结构。
最终，`finalMailboxes` 将是一个一维对象数组，每个对象包含 `name` 和 `path`，完全符合客户端的需求。完美！

Worker.listMessages( )

为了列出指定邮箱中的消息，提供了 `listMessages()` 方法：

```typescript
public async listMessages(inCallOptions: ICallOptions):
Promise {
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


在这种情况下，
实例化并配置客户端后，我们需要选择一个邮箱进行操作。`inCallOptions` 对象会在其 `mailbox` 字段中包含邮箱名称，因此我们将其传递给 `client.selectMailbox()`，并返回一个邮箱对象。不过，请注意，这个对象似乎没有对应的类型；因此，使用了 `any`（客户端也是如此）。接下来，我们需要找出有多少条消息。对我来说这有点奇怪，但邮箱对象的 `exists` 属性值告诉了我们这一点。如果没有消息，则返回一个空数组。

然而，如果*确实*有消息，我们需要检索它们。为此，需要调用 `client.listMessages()` 方法。该方法接收邮箱名称、要检索的消息以及我们需要的属性作为参数。第二个参数是一个查询，用于确定我们将获取哪些消息。在这里，我指定了要从第一条消息开始获取所有后续消息（星号，通常表示所有或任意值）。如果你想实现分页机制，也许可以用 `"1:10"` 获取前十条，但这样代码很快就会变得非常复杂（接下来的十条会是 `"11:20"`，依此类推，并且你需要从客户端传递这些信息并进行跟踪，等等）。对于每条消息，我只需要消息的唯一 ID 和关于它的元数据，称为*信封*。关键是，此时我们*不*需要消息正文。

对于返回的每条消息，都会构建一个对象，从 `client.listMessages()` 返回的对象中提取客户端所需的信息：唯一的消息 `id`、发送的 `date`、`from`（仅电子邮件地址，位于返回对象的 `address` 属性中）以及 `subject`。最终返回包含这些对象的 `finalMessages` 数组，我们的工作就完成了！

Worker.getMessageBody( )

由于 `listMessages()` 不返回消息正文，我们需要一个函数来获取它，这就是 `getMessageBody()` 的用武之地：

```
public async getMessageBody(inCallOptions: ICallOptions):
Promise {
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

emailjs-imap-client 中没有专门获取正文的函数，你只需使用 `listMessages()` 方法，但这次要指定我们需要正文。更准确地说，由于正文可能包含多个部分，我们实际上请求的是一个数组。请注意，这里我们在调用中指定了一个特定的消息 ID，为此我们必须传递第四个参数 `{ byUid : true }`，以告知该方法我们正在基于特定 ID 列出消息。与 `listMessages()` 中我们根据消息的序号处理一个范围不同，这里是一个特定消息的唯一 ID；因此，这个选项是必需的。

一旦我们获取了消息，就可以将其传递给 `simpleParser()` 构造函数，该函数将消息解析成一个 `ParsedMail` 对象。关闭连接后，我们只需返回该对象的 `text` 属性，即纯文本正文内容，所有必要的多部分正文拼接都已为我们处理完毕。请注意，客户端已经拥有此消息所需的任何元数据；因此，我们在这里只关心正文内容。

Worker.deleteMessage( )

最后，我们来到这个 `Worker` 类必须提供的最后一个方法，即删除消息的方法：

```
public async deleteMessage(inCallOptions: ICallOptions):
Promise {
const client: any = await this.connectToServer();
await client.deleteMessages(
inCallOptions.mailbox, inCallOptions.id, { byUid : true }
);
await client.close();
}
```

这个方法在调用客户端方面与 `getMessageBody()` 类似；这次调用的是 `deleteMessages()` 方法。我们再次向其传递邮箱名称和要删除消息的唯一 ID，并且必须再次告知它我们传递的确实是一个唯一 ID。但是，与 `getMessageBody()` 不同，此时我们基本上已经完成了任务，当然，除了关闭连接之外。

联系他人：contacts.ts
现在你已经了解了如何发送和接收邮件，让我们换个方向，看看 contacts.ts 文件中联系人功能的具体实现。这将带我们进入一些附带话题，需要快速绕两个弯！

快速绕弯：NoSQL
对于这个应用，我们需要存储数据，即我们的联系人。当然，有很多方法可以做到这一点。你可以将它们写入纯文本文件。你可以将它们存储在浏览器的 cookie 中，或者浏览器的 LocalStorage 机制中。你也可以将它们存储在服务器上一个老式的数据库中。事实上，我们打算采用最后一种方法：一个位于服务器上的数据库。这样，无论我们从何处访问 MailBag，我们的联系人都会在需要时出现。

当提到“数据库”这个词时，大多数人会想到像 Oracle、SQL Server、MySQL 或 PostgreSQL 这样的关系型数据库管理系统（RDBMS）。在这样的数据库中，你有表，每个表包含数据记录的行，每个表具有数据属性的列。例如，如果你想获取一个表中的客户列表，结构化查询语言（SQL）的魔力让我们可以编写如下查询：

```
select * from test.customers
```



这将返回表中所有用户及其定义的每个数据属性的列表。
现在，这很直接且非常有用，我敢打赌，这对你来说并不新鲜。这是数据库的核心功能。
至少在某些人看来，问题在于该表中的每一行都具有严格的结构。每一行在逻辑上代表一个客户，可能包含一个唯一 ID、名字、姓氏、信用卡号（别打歪主意；这些都是假的！）以及购买次数。仅此而已，你放入该表的每个客户都必须遵循该结构。如果以后需要添加属性，比如中间名，你可以向表中添加一列，但除非你做一些额外工作，否则所有现有项目在该字段中都将为空或 null 值（假设你允许空值或 null 值）。如果使用此数据库的代码没有考虑到这一点，这可能会成为一个问题。虽然添加列通常是一个足够良性的更改，但有时需要的更改比这更复杂，并且你很容易破坏东西，尤其是在涉及行之间的关系时（记住，这是一个*关系型*数据库；毕竟，关系很重要！）。
SQL 及其所配合的 RDBMS 是非常强大的构造，适用于各种用例。
RDBMS 强大功能的基础是 ACID 概念，它是原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）和持久性（Durability）的缩写。ACID 描述了 RDBMS 确保数据在每个操作结束时始终处于一致状态的能力。这是通过你必须遵循的许多严格规则来实现的，这些规则导致不允许任何可能违反 ACID 的行为。
虽然 ACID 可能正是你在银行应用程序中想要的，例如，但在某些情况下，它并非最优选择。有时，你（很大程度上）不关心关系，你不想让数据具有严格的结构，甚至数据完整性可能也不是最重要的考虑因素。
这就是 NoSQL 概念发挥作用的地方。
与 ACID 相反，BASE 模型支撑着 NoSQL：基本可用性（Basic Availability）、软状态（Soft state）和最终一致性（Eventual consistency）。
这个术语引出了许多计算机科学理论，例如 CAP 定理以及水平扩展与垂直扩展，但对于开发人员来说，它归结为这样一个想法：持久化数据存储放宽了规则！
首先，你不再需要预先定义严格的数据库模式。根本不需要定义任何表，因此你无需通过为每个属性在表中创建列来指定客户具有哪些属性。这通常意味着开始使用 NoSQL 比使用 RDBMS 更快。
与表和行不同，你拥有*文档*的*集合*，每个文档由一个键值标识。这些文档中的内容几乎可以是任何东西，并且文档的结构不需要严格定义。事实上，你可以在一个集合中同时拥有结构非常不同的文档。
你可以将图像（例如 GIF 文件）作为文档存储在集合中，甚至可以根据需要存储可执行文件。它只是映射到一个唯一键，并且该键以及其他机制可用于检索它。你还可以以常见格式（如 XML、JSON 或 CSV）存储文本数据块。
但底线是，无论你碰巧存储什么，它总是映射到一个唯一的键值。请允许我再次使用双关语，这就是*关键*思想！正因为如此，无需编写 SQL 查询。你可以通过特定的键值查找文档，或者遍历文档集合以查找符合你定义的某些条件的文档。

起初，可能看起来无法查询 NoSQL 数据库，但事实并非如此。实际上，如果你存储的内容以某种方式结构化，仍然可以查询 NoSQL 数据库。例如，如果你正在存储 JSON 文档，你可能会有如下所示的客户文档：

```
{ FirstName : "Jack", LastName : "Miller", CreditCardNumber : 123456789, NumberOfPurchases : 6 }
```

某个键值将标识该文档，但也可以在不知道任何键的情况下，仅查找 `LastName` 为 `Miller` 的文档。使用 NoSQL 并不会放弃这些能力；只是你不再需要编写 SQL 查询。现在，根据你使用的 NoSQL 实现，你可能会编写更多像这样的代码来查找 `FirstName` 为“Jack”的客户：

```
var c = Customers.find({ FirstName : "Jack" });
```

不深入代码的具体细节（因为对于本次讨论来说这并不重要），`Customers` 是一个文档集合，`find()` 会查找任何具有匹配指定条件的属性的文档。在这种情况下，你将返回一个 JavaScript 对象数组。
目前，JSON 显然是使用 NoSQL 时最常用的数据存储格式，并且有充分的理由：NoSQL 与 JavaScript 配合得很好，因此 JSON 是自然的选择。JSON 正是我们将为 MailBag 存储的内容。
现在你已经了解了 NoSQL 的基本概念，让我们看看允许我们在 MailBag 中实现它的库：NeDB。

另一个快速绕道：NeDB
由 Louis Chatriot 开发的 NeDB（[`https://github.com/louischatriot/nedb`](https://github.com/louischatriot/nedb)）是一个 Node 库，它为我们的代码提供了一个简单的 NoSQL 数据库 API。有适用于它的 TypeScript 绑定，因此我们也可以使用我们想要的任何 TypeScript 优势。
你无疑听说过流行的 NoSQL 数据库 MongoDB。它几乎肯定是最著名的 NoSQL 数据库。我曾考虑过在这个项目中使用它，但我决定不这样做，因为 MongoDB 是一个独立的服务器，你需要运行它并从代码中调用它。我选择了 NeDB，因为它只是一个库，完全嵌入在 MailBag 的服务器端，无需设置和连接额外的服务器。
但好消息是：NeDB 旨在模仿 MongoDB API 的一个有用子集，这意味着如果你将来想要或需要使用 MongoDB，你即将学到的大部分内容都可以轻松迁移过去。
在底层，NeDB 将其数据存储在纯文本文件中，如果需要，你可以在文本编辑器中打开这些文件，这在需要恢复任何内容时会很有帮助。它拥有 MongoDB 的大部分关键特性，当然包括你所需的一切：创建文档、更新文档、查找文档和删除文档，并允许你在不同的文档集合中执行这些操作。

为了让你快速了解使用 NeDB 的感觉，这里有一个简单的示例：

```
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



您通过向 NeDB 提供数据库的**文件名**并指示其自动加载（或者如果您愿意，也可以稍后手动打开）来创建数据库实例。然后，您可以调用 `insert()` 方法，向其传递一个要插入的对象和一个回调函数。回调函数可以执行任何有意义的操作。在此示例中，我只是使用查询检索刚刚插入的文档并将其记录到控制台（NeDB 会向该对象添加一个 `_id` 属性，因此如果需要，我也可以使用 `db.findOne({ _id : inDocument._id})` 通过其唯一键来检索它）。请记住，NeDB 几乎总是异步的，因此您需要处理回调（或者如果您愿意，可以围绕它构建一个基于 Promise 的包装器）。`findOne()` 方法正是执行此操作：根据某个查询（此处基于 `firstName` 属性）查找特定的单个文档。当然，如果可能存在多个 `firstName` 为 `Billy` 的文档，那么您可能希望改用 `find()` 方法，该方法会返回一个匹配文档的数组。

对于此服务器，您对 NeDB 的需求不会比这多太多，但要知道它提供了非常丰富的 API，因此如果您需要一个没有外部依赖（即无需运行额外服务器）的简单数据库模块，并且希望使用 NoSQL 方法，那么在我看来，NeDB 是 Node 开发领域中可用的最佳选择之一。

回到代码！

好的，让我们像往常一样，从一些导入开始：

```
import * as path from "path";
const Datastore = require("nedb");
```

没多少代码，对吧？我们自然需要 NeDB，并且如上一节所述，我们需要 `path` 来获取数据文件的路径。

现在，让我们定义一个接口来描述联系人：

```
export interface IContact {
_id?: number, name: string, email: string
}
```

我们将在所有用例中使用此接口，即在添加或删除联系人以及列出联系人时。在添加联系人的情况下，`_id` 字段最初不会被填充，这意味着客户端不会提供它。相反，NeDB 会为我们填充它，因此我们必须在此将其标记为可选；否则，由于没有 `_id` 字段，我们的添加操作将不符合接口的约定。

准备好之后，我们就可以开始定义 `Worker` 类：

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

在构造时，会创建一个 NeDB `Datastore` 对象，并指定 `contacts.db` 文件的路径。我们告诉 NeDB 自动加载它，如果该文件尚不存在，NeDB 会为我们创建它。这就是为此类必须提供的其余方法做准备所需的全部工作。

Worker.listContacts( )

首先是提供联系人列表，这正是名称恰当的 `listContacts()` 方法所做的：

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

与 nodemailer 一样，NeDB 不提供基于 async/await 的 API，因此我们必须采用与 nodemailer 相同的技巧，将其包装在 Promise 中，以便能够使用 async/await 编写代码。在 Promise 内部，只需调用 `this.db` 引用的 `DataStore` 上的 `find()` 方法，并且不传递任何搜索条件作为第一个参数（严格来说，是传递一个*空*的搜索条件对象）。这将返回 `contacts.db` 文件中的所有记录，用 NoSQL 的说法，这就是我们的联系人集合。由于我们知道返回的对象将匹配 `IContact` 接口的结构，因此我们可以将 `inDocs` 参数类型化为该类型，尽管从技术上讲 NeDB 并不知道我们的类型。不过，它也不需要知道：这完全是 TypeScript 的领域。然后，就像 nodemailer 一样，我们要么拒绝 Promise，将错误传递给调用者，要么返回文档数组，即我们的联系人对象。请注意返回类型中泛型的使用：这里，我们承诺解析为一个 `IContact` 对象数组，TypeScript 对此非常满意！
仅此而已！

Worker.addContact( )

接下来是 `addContact()`，用于向集合中添加新联系人：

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

它甚至比 `listMessages()` 更简单，但遵循相同的基本结构。这次我们需要的是 `insert()` 方法，将要添加的联系人作为第一个参数传递。此方法将添加的对象（现在将包含 `_id` 字段）传递给回调，因此我们将该对象返回给调用者，并最终返回给客户端，以便客户端可以将其适当地添加到屏幕上（您将在下一章中看到所有这些）。

Worker.deleteContact( )

最后，我们需要实现一个 `deleteContact()` 方法来删除联系人：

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

这里使用了 `remove()` 方法，并且我们第一次需要提供一个查询。此方法仅接收要删除的联系人的 ID，我们需要匹配 `_id` 字段，因此出现了此处看到的查询对象。此方法接受第二个参数，一个选项参数，它提供了一些额外的灵活性（在撰写本文时，唯一的选项是当多个文档匹配选择条件时是否删除多个文档——不过，当使用 `_id` 字段时，这种情况永远不会发生，因此此处一个空选项对象就足够了）。在这种情况下，回调会传递被删除的文档数量。鉴于代码的结构以及客户端的编写方式，实际上不会出现传递除 1 以外的任何值的情况，因此我认为在解析 Promise 时返回任何内容都没有实际意义。只要它没有被拒绝，我们就将其视为成功删除。
至此，通过这最后一个方法，我们已经探索了 MailBag 服务器的所有代码！



全面测试
我们来聊聊测试。我们已经构建了 MailBag 的服务端，但如何进行测试呢？显然，你可以编写一些代码（比如在 main.ts 中）来调用各个 Worker 方法，以验证一切是否正常，但这并不能测试整个系统：我们如何知道面向客户端的 API 是否正常工作呢？

在尚未编写客户端的情况下进行这种整体性测试是个好主意，因为这样我们就能确认服务端运行正确，而编写客户端时遇到的任何问题很可能都是客户端特有的。

也许进行此类测试最简单的方法就是使用著名的命令行程序 curl（[`https://curl.haxx.se/`](https://curl.haxx.se/)）。如果你使用的是 ∗nix 系统，很可能已经安装了它。如果你像我一样使用 Windows，则需要单独下载。幸运的是，无需安装：只需解压压缩包，即可使用 curl。

作为第一个示例，我们如何用 curl 测试获取邮箱的功能？这非常简单：

```
curl localhost/mailboxes
```

当然，这假设服务端运行在同一台机器上，但在开发阶段这是合理的预期。默认情况下，curl 会对你指定的 URL 发起 GET 请求。假设服务端正在运行，你应该会看到响应直接显示在控制台中，类似于图 8-4 所示（显然，实际看到的内容取决于你连接的服务端以及账户拥有的邮箱）。

![](img/491030_2_En_8_Fig4_HTML.png)

命令提示符对话框的截图。它说明了如何使用 curl 获取邮箱，包括收件箱、已发送、草稿、垃圾箱、路径、归档和垃圾邮件。

图 8-4
使用 curl 进行简单的 API 测试

类似地，我们可以通过以下命令获取某个邮箱中的消息列表：

```
curl localhost/mailboxes/INBOX
```

图 8-5 是你可能看到的响应类型。

![](img/491030_2_En_8_Fig5_HTML.png)

命令提示符对话框的截图。收件箱中有消息，包含日期、地址、姓名和主题。

图 8-5
我的收件箱中的消息列表

然后，我们可以轻松获取消息正文：

```
curl localhost/messages/INBOX/103319
```

如果你的服务端和收件箱中有这条消息，图 8-6 就是你可能看到的样子。

![](img/491030_2_En_8_Fig6_HTML.png)

命令提示符对话框的截图。收件箱中有消息，文本内容为“这是一条测试消息”。

图 8-6
一封无聊邮件的无聊内容！

要删除那条消息，我们当然必须使用 DELETE 方法，curl 也支持这一点：

```
curl -X DELETE localhost/messages/INBOX/103319
```

图 8-7 显示了结果，随后再次列出收件箱消息，以证明该消息已被清空。

![](img/491030_2_En_8_Fig7_HTML.png)

命令提示符对话框的截图。收件箱中的消息已被删除，文本显示“ok”。

图 8-7
消息已删除，收件箱为空！

你可能会问，发送消息呢？这也很简单，但需要多使用一点 curl 的功能：

```
curl -d '{ "to" : "fzammetti@gmail.com", "from" : "fzammetti@etherient.com", "subject" : "This is a test", "message" : "If you see this then it worked!" }' -H "Content-Type:application/json" -X POST localhost/messages
```

由于发送消息需要在请求体中发送数据，我们必须定义这些数据，这就是 `-d`（代表“数据”）参数发挥作用的地方。我们可以直接在它后面提供 JSON。或者，你也可以将 JSON 存储在文件中，并指定 `-d <json_filename>`。我们还必须告诉 curl 让服务端知道我们正在发送 JSON，这就是 `-H` 的作用。它允许我们设置任意的请求头，本例中为 `Content-Type:application/json`。

注意



在 Windows 系统上，你需要将包裹 JSON 的单引号替换为双引号，然后对内部的每个引号进行转义。否则，这将无法正常工作。

此处我将跳过联系人相关的函数，因为内容大同小异，而且我相信你到这一步已经理解了思路。

建议练习

我认为，对现有代码进行扩展和修改总是有益的。这是一种无需自己从头思考所有细节就能获得实践的好方法。基于此，这里提供一些你可以尝试独立完成以提升技能的想法：

*   使用 PUT 方法添加一个 `updateContact()` 函数，以便能够修改现有联系人。你需要接收可能的新姓名和电子邮件地址，以及现有的 `_id`，然后编写 NeDB 代码来更新它。

*   根据 REST 章节的讨论设置 HTTP 响应码，而不是对所有情况都使用 200。这将让你获得使用 Express 的经验，并练习使用 Postman、Insomnia 或 curl 来测试你的修改。

*   编写一些 curl 命令来测试联系人功能。然后，使用 Postman 执行相同操作，以确保你掌握了这些概念。

总结
在本章中，你学到了很多！你学习了如何使用 Node 和 Express 编写 RESTful API。你学习了如何为你可能想使用的 Node 模块查找 TypeScript 绑定，并且了解了一些模块，包括 `emailjs-imap-client` 和 `nodemail`。你还了解了 NoSQL 概念以及用于存储数据的 NeDB 模块。在此过程中，你接触了 TypeScript 泛型的一些新特性，并总体上看到了大量 TypeScript 的实际应用。

既然我们已经构建了服务器并准备好了 API，我们就可以开始使用 React 构建客户端部分了，这正是下一章的内容！

9. 交付成果：MailBag，客户端

MailBag 的服务器端已经准备就绪，现在该转向客户端部分了！在这里，我们将重新与我们的好朋友 React 以及一些辅助库打交道，并将它们全部连接到上一章构建的服务器上。最终，我们将拥有一个功能完备的 Web 邮件应用程序，如果你愿意，甚至可以实际使用它！

我们要构建什么？

与 MailBag 的服务器部分不同，客户端部分我们可以轻松查看，因为它本质上是一个可视化的事物。这使得像我这样的作者很容易描述我们要构建的内容！那么，让我们从图 9-1 开始，它展示了 MailBag 在初始启动后的外观（嗯，从一般意义上讲，你实际看到的内容取决于你连接到的邮件账户，但这里连接的是我的账户，所以至少能让你有个大致概念）。

![](img/491030_2_En_9_Fig1_HTML.png)

Mail Bag 应用程序欢迎页面的截图。它包含邮件和联系人，并根据日期、发件人和主题列出数据。

图 9-1
MailBag 客户端的首次亮相

我并非声称这个应用能与 Gmail 或 Outlook 相媲美，但它完成了 Web 邮件应用的主要工作。在顶部，你可以看到可以创建新邮件，也可以创建新联系人。现有联系人列表在右侧，左侧是 IMAP 服务器返回的邮箱列表。中央顶部是当前选中邮箱中的邮件列表。例如，如果我点击左侧的“收件箱”按钮，我会在图 9-2 中看到一些邮件。

![](img/491030_2_En_9_Fig2_HTML.png)

Mail Bag 收件箱的截图。邮件列在顶部，下方打开邮件详情，并提供回复或删除选项。

图 9-2
我收件箱中的几封邮件（我收到了大量垃圾邮件——这是情况比较好的一天！）

在这张截图中，我还点击了一封邮件，其详情显示在底部。如你所见，我可以回复该邮件，也可以删除它（并且按钮上方的所有字段都不可编辑）。当你点击工具栏中的“新邮件”按钮时，你会看到基本相同界面，只是 ID 和日期被隐藏，“发件人”字段变成了“收件人”字段，并且只有一个“发送”按钮（当然，所有内容都是可编辑的）。

当你点击右侧的联系人或点击“新建联系人”按钮时，你最终会到达基本相同的位置，如图 9-3 所示。

![](img/491030_2_En_9_Fig3_HTML.png)

带有保存联系人选项的网页截图。它有输入字段，右侧列有姓名、电子邮件 ID 和一个保存按钮。

图 9-3
添加联系人

与查看邮件的视图类似，点击现有联系人会显示一个基本相同的界面，只是在这种情况下，“保存”按钮变成了“删除”按钮（并且字段是只读的）。

注意

虽然本节仅作为引导，但你当然可以（甚至应该）现在启动 MailBag 并查看其实际运行情况。假设你已经完成了第 [8](http://dx.doi.org/10.1007/978-1-4842-5738-8_8) 章，下载了源代码包并安装了依赖项，那么你可以启动 MailBag 服务器，客户端随后会自动在 `http://localhost` 上可用。

基本需求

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

界面布局的截图。顶部、右侧、左侧和中间分别有工具栏、联系人、邮箱以及带有查看区域的邮件列表。

图 9-4
客户端整体布局的块状示意图

如你所见，块状形式模仿了截图中显示的布局。然而，如何实现这种布局是问题的关键部分，我们将在必要的绕道之后稍后讨论。但在此之前，我们必须先设置项目，那么现在就开始吧！



项目设置
设置客户端项目与设置服务器端项目非常相似。在项目根目录下，与 `server` 目录并列创建一个 `client` 目录。然后，在其中创建一个 `src` 目录。

通常，我会在此处详细说明初始化步骤，但考虑到你在服务器代码和之前的示例中已经看过足够多的这些步骤，为了节省时间，我直接展示执行基本的 `npm init` 并安装所有必要依赖后，`package.json` 文件应有的内容：

```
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

注意

我还添加了一个用于执行构建的脚本，现在只需运行 `npm run build` 即可启动构建。另外**请注意**，在撰写本文时，Axios 还没有类型绑定，而 normalize.css 不是一个代码库，而是一个样式表，因此类型定义不涉及其中。

我们稍后会回到 Webpack 的话题，但这实际上已经处理了开发依赖项。那么运行时依赖项呢？我也已经安装了它们，具体如下：

*   **React** – 当然！
*   **normalize.css** – 一个 CSS 重置工具，确保我们在不同浏览器中拥有一致的客户端样式环境。
*   **Axios** – 一个用于服务器通信的库（稍后会详细介绍）。
*   **MUI** – 一个提供 UI 小部件的库，用于基于 Google Material 设计规范构建用户界面（稍后也会详细介绍）。

现在，安装 TypeScript 后，我们会得到一个默认的 `tsconfig.json` 文件，该文件也需要稍作修改。同样，我直接展示最终文件应有的样子（请记住，由于 `tsc -init` 会生成其他注释掉的内容，但以下内容应使用适当的值启用）：

```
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

源文件概览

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



*   `src/code/components/MessageList.tsx`
    – 一个 React 组件，用于展示所选邮箱中的消息列表。

*   `src/code/components/WelcomeView.tsx`
    – 一个 React 组件，在应用启动或执行某些操作时充当简单的启动画面。

*   `src/code/components/ContactView.tsx`
    – 一个 React 组件，用于在选中某个联系人或创建新联系人时呈现联系人视图。

*   `src/code/components/MessageView.tsx`
    – 一个 React 组件，用于呈现某条消息或正在撰写消息时的视图。

和往常一样，我们将逐一审视这些组件，但我认为这已经让你对我们将要查看的代码有了一个清晰的概览。看起来文件很多，但实际上，它们大部分都非常小巧。

起点：index.xhtml

一切从这里开始——这是应用的入口点：

```

MailBag

```

嗯，这有点虎头蛇尾，不是吗？还记得我之前说过 Webpack 会适当地转换这个文件以使应用正常工作吗？正因如此，我们在这里几乎无事可做，所以它只是一个简洁、简单的 HTML 文档，没有任何实际内容。有点奇怪的是，我们甚至没有导入任何 JavaScript，因为显然，这必须在某个时刻发生，否则 MailBag 就没什么用了！但这就是 Webpack 为我们处理的事情，所以我们甚至不必过多考虑*那个*。然而，我们确实需要提供一个地方让 React 渲染我们的内容，这就是你看到的那个 `div` 发挥作用的地方。样式只是确保这个 `div` 填满整个浏览器窗口，而这正是 React 后续执行其任务所需的全部。

起点，Redux 版：main.tsx
好了，现在是时候看一些真正的代码了！第一个要看的文件是 `main.tsx`，它是代码层面的主要入口点。React 将从此处开始执行我们的应用程序。根据 `.tsx` 扩展名，我们知道这是一个用 TypeScript 编写的 JSX 文件。它的开头非常简单：

注意

在本章的剩余部分，为了节省篇幅，我已删除了所有导入语句，除非是像这里这样独一无二的情况。

```
import "normalize.css";
import "../css/main.css";
```

看到 CSS 文件像这样被导入到一个代码文件中可能有点奇怪，但这没问题，因为 JSX 和 TypeScript 编译器（以及 Webpack）知道如何替我们处理这个问题。这也是为什么 `index.xhtml` 没有像通常那样导入它们的原因。现在，至于这些文件是什么，`normalize.css` 是一个 CSS 重置文件，意思是它会在不同浏览器之间标准化页面的初始样式条件。例如，它负责确保每个浏览器在给定的 HTML 元素周围都有相同的内边距，或者文档本身的边距在不同浏览器之间保持一致。所有这些都可能因浏览器而异，因此使用重置有助于确保我们应用使用的样式（位于 `main.css` 文件中）能够在一个稳定、一致的基础上应用。你不会直接使用 `normalize.css` 中的任何样式；它们严格来说是在你应用的样式之前自动应用的（顺便说一句，这就是为什么 `normalize.css` 必须首先被导入的原因）。

处理完导入语句后，接下来就是一些代码了：

```
const baseComponent: Root = createRoot(document.getElementById("mainContainer")!);
baseComponent.render();
```

这启动了 React 部分的流程，将 `BaseLayout` 组件渲染到文档中的 `mainContainer` div 中（即 `index.xhtml` 文件）。至此，屏幕上就有了一个应用！
不过，在到达那一步之前，这趟列车还有相当多的站点需要停靠，首先从应用状态开始。

快速绕道：显而易见的状态管理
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

```
const startupFunction = function(): void {
getState().showHidePleaseWait(true);
async function getMailboxes(): Promise {
const imapWorker: IMAP.Worker = new IMAP.Worker();
const mailboxes: IMAP.IMailbox[] = await imapWorker.listMailboxes();
mailboxes.forEach((inMailbox) => {
getState().addMailboxToList(inMailbox);
});
}
getMailboxes().then(function(): void {
// 现在去获取用户的联系人。
async function getContacts() {
const contactsWorker: Contacts.Worker = new Contacts.Worker();
const contacts: Contacts.IContact[] = await contactsWorker.listContacts();
contacts.forEach((inContact) => {
getState().addContactToList(inContact);
});
}
getContacts().then(() => getState().showHidePleaseWait(false));
});
};
```

UI 构建完成后，下一个必须完成的任务是调用服务器，获取该账户可用的邮箱列表以及用户已创建的联系人列表。每次调用服务器时，我们都会显示一个“请稍候”弹窗，让用户知道正在处理中。这也能暂时阻止 UI 交互，防止用户在服务器工作时进行可能导致问题的操作。状态对象中的 `showHidePleaseWait()` 方法，这是我们遇到的第一个状态变更方法，就为我们实现了这一点：

```
showHidePleaseWait : function(inVisible: boolean): void {
this.setState(() => ({ pleaseWaitVisible : inVisible }));
}.bind(inParentComponent)
```

你必须记住，在 React 中，你不能直接命令组件去做事。相反，你需要通过某种方式变更状态，使用持有状态的组件上的 `setState()` 方法，这会让 React 根据需要重新绘制 UI 的相关部分。在这种情况下，要显示“请稍候”弹窗，我们只需更新 `pleaseWaitVisible` 状态属性，将其设置为 `true`。然后 React 会重新绘制 UI，结果就是（你稍后会看到）弹窗元素将被设置为可见。当我们查看 `MainLayout.tsx` 文件时，这会变得清晰，但现在只需记住：当我们希望显示“请稍候”弹窗时，将 `pleaseWaitVisible` 设置为 `true`；希望隐藏时设置为 `false`。React 会检测到状态变化，并根据需要重新绘制屏幕。这是当前的关键点。
我之前提到的小问题是，由于我们只能调用包含状态对象的组件上的 `setState()` 方法，任何试图调用它的代码都必须在该组件的上下文中执行。当我们像之前那样为了将状态分离到单独的文件而定义一个独立的状态对象时，状态内部方法中的 `this` 引用将不是我们所需要的。换句话说，状态对象内部的任何方法都无法访问 `setState()`，因为它的执行上下文（至少在有些情况下）不会是 `BaseLayout` 组件。
这就是 `bind()` 语句发挥作用的地方，你会在状态对象的每个函数上看到它们。当通过调用 `createState()` 构建状态对象时，会传入一个对 `BaseLayout` 实例的引用。我们将所有变更方法都绑定到这个实例上。这样，它们就能始终按需访问 `setState()`。请注意，如果其中任何一个方法需要访问状态对象本身（显然至少在某些情况下需要），它们可以通过访问 `this.state` 来实现，因为组件总是通过该属性暴露其状态。

在显示“请稍候”弹窗后，我们现在可以调用服务器了：

```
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

```
addMailboxToList : function(inMailbox: IMAP.IMailbox): void {
this.setState(prevState => ({ mailboxes : [ ...prevState.mailboxes, inMailbox ] }));
}.bind(inParentComponent)
```

首先，你必须始终记住，当你调用 `setState()` 时，永远不应该传递状态中对象的引用。这听起来可能有点奇怪，但在处理数组时很容易理解，就像我们这里的情况。你的第一反应可能是直接将 `inMailbox` 推入 `state.mailboxes`，然后尝试调用 `this.setState({this.state.mailboxes})`。每个人一开始都会尝试这样做，因为这看起来很合理！然而，这行不通，因为你传递给 `setState()` 的内容会替换当前状态中的内容，而试图用已经存在的内容去做这件事……这么说吧，React 不会太喜欢你！相反，我们使用展开运算符来有效地创建一个新对象，但这个对象基于状态中的旧值，该旧值作为 `prevState` 传递给传递给 `setState()` 的匿名函数。现在，一切都能按预期工作了。请注意，只有在处理对象和集合时才需要进行这种复制/更新/设置操作。

如果你一直留意，你会注意到我们实际上还没有调用服务器来获取邮箱列表，我们只是定义了一个函数来做这件事。这是因为调用 `imapWorker.listMailboxes()` 的函数必须标记为 `async`，因为我们正在 `await` 响应。`getMailboxes()` 被标记为 `async`，所以现在我们需要调用它：

```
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

```
addContactToList : function(inContact: Contacts.IContact): void {
this.setState(prevState => ({ contacts : [ ...prevState.contacts, inContact ] }));
}.bind(inParentComponent)
```

它的工作方式与 `addMailboxToList()` 基本相同，所以这里没什么令人意外的。

### 一点配置：config.ts

为了让客户端应用与服务器通信，它当然需要知道服务器的地址。`config.ts` 文件满足了这一需求：

```
export const config: {
serverAddress: string, userEmail: string } =
{ serverAddress : "http://localhost", userEmail : name@domain.com };
```

这非常简单：它只是一个字面量对象，包含一个 `serverAddress` 属性，用于提供 MailBag 服务器的地址。在开发过程中，这很可能是 localhost。另外，请注意它必须包含协议前缀。这个对象还包含提供你电子邮件地址的 `userEmail`。我猜那不是你的电子邮件地址，所以请根据实际情况进行更新！这个文件会根据需要被导入到 Worker 类中。
嘿，说到 Worker 类，接下来要讲的就是它们了！

### 全能 Worker

就像 MailBag 的服务器端一样，我们在客户端也有三个“Worker”类：`Contacts.ts`、`IMAP.ts` 和 `SMTP.ts`。它们是客户端应用本身与 MailBag 服务器之间的接口，并且在功能上与其服务器端的对应类相同。在我们查看定义 UI 并使其功能化的 React 代码之前，让我们先看看这些 Worker 类，这样当你看到它们被使用时，就会知道它们在做什么。
但是，这些 Worker 中的代码究竟是如何与服务器通信的呢？为此，我们需要快速绕道而行！

### 快速绕道：AJAX

AJAX 是一种技术，可以说，它是由 Jesse James Garrett 在 2005 年 2 月写的一篇文章中提出的。在那篇文章中，他创造了 AJAX 这个术语，它代表异步 JavaScript 和 XML（Asynchronous JavaScript and XML）。然而，AJAX 的有趣之处在于，它不必是异步的（但实际上几乎总是如此），不必涉及 JavaScript（但实际上几乎总是如此），也根本不需要使用 XML（但 99% 以上的情况可能都不使用）。
AJAX 的核心是一个极其简单，并且绝非原创的概念：对于每次用户交互，或者如果你愿意，每次“事件”，都不必刷新整个网页的内容。当用户点击按钮时，不再需要像“经典”Web 那样要求服务器渲染一个全新的页面。相反，你可以定义页面上要更新的区域，从而对用户事件处理进行更精细的控制。你不再局限于简单地向服务器提交表单进行处理，或者在点击链接时导航到一个全新的页面。
AJAX 的有趣之处在于，它无论如何都不是新的，实际上，即使在 Garrett 先生创造这个术语的时候，它也不是新的。十年前，当 AJAX 还比较新的时候，我喜欢说，你总能分辨出谁以前做过 AJAX，谁没做过，因为做过的人会生气，觉得这没什么大不了的，而他们自己却没有因为“发明”它而得到认可！
如今，AJAX 这个术语不像以前那么常用了。人们倾向于谈论“带外请求”或简单的“异步请求”，或者干脆就是“服务器请求”，因为当你没有刷新整个页面时，这基本上是在 Web 上与服务器通信的事实标准方式。

AJAX 之所以能工作，核心在于微软最初发明的东西：`XMLHttpRequest` 对象。这是一个 JavaScript 对象，允许你编写如下代码：

```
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

如今，你很可能甚至不会编写这样的代码，而是会使用更新的 Fetch API。尽管它并非在所有浏览器中都完全普及，但大多数浏览器已支持，因此你现在可以编写如下代码：

```
const response = await fetch(url);
```

是的，这*好多了*，不是吗？
然而，除了浏览器需要支持此 API 之外，它还必须支持 async/await，正如你所见。如果你想覆盖尽可能广泛的用户群体，但又不想像前面那样编写所有 `XMLHttpRequest` 代码，你可能会想使用一个功能强大的库，它将所有这些细节抽象化（并且很可能还提供许多其他好处）。对于 MailBag，这正是我们要做的！

寻求帮助：Axios
我们将使用一个流行的库 Axios（[`https://github.com/axios/axios`](https://github.com/axios/axios)）来进行 AJAX 操作，而不是使用“裸”AJAX。简单来说，Axios 是一个基于 Promise 的 HTTP 客户端，在基于浏览器的代码和基于 Node 的代码中都能同样出色地工作。它在浏览器底层使用 XMLHttpRequest，在基于 Node 的应用中使用 Node http 库。基于 Promise 意味着你可以配合使用 async/await（或更“经典”的 Promise 方式），从而形成一个非常友好的 API。
Axios 提供了一些更高级的功能，包括能够挂载到请求和响应周期中以进行广泛的修改（可以将其视为面向切面编程（AOP）中的横切关注点，用于日志记录和安全性等方面）。或者，它提供了以各种方式自动转换请求和响应数据的能力，以及在必要时取消请求的能力。
使用 Axios 也意味着安全性，因为它包含针对客户端 XSRF（跨站请求伪造）的保护。这是一种恶意手段，可以冒充你（合法用户）向服务器发送请求。这显然是个坏消息，而 Axios 可以在你无需做任何特殊操作的情况下保护你的应用程序免受其害。

Axios 拥有广泛的浏览器支持，并且使用起来非常简单，例如：

```
const response = await axios.get("your_server_url");
```

或者，如果你不想使用 async/await（你怎么回事？！）：

```
axois.get("your_server_url").then(function(response) {
// 对响应进行处理。
});
```

需要向服务器 POST 一些数据吗？没问题：

```
axios.post("your_server_url",
{ firstName : "Burt", lastName : "Reynolds" }
);
```

Axios 会自动将该对象序列化为 JSON 以传输到服务器（当然，你可以在那里传递一个对象引用，它不必像这样是一个对象字面量）。它还会自动反序列化 JSON 响应，以便你获得一个可以操作的漂亮 JavaScript 对象。
你也可以在那里使用任何其他 HTTP 方法：DELETE、HEAD、OPTIONS、PUT、PATCH，无论你需要什么，它都为你准备好了。

你可以选择在 URL 之后向任何请求方法传递一个配置对象（如果对象本身包含 URL，甚至可以代替 URL），这允许你以多种方式修改请求。可用的选项很多，因此我不会一一介绍，但以下几个特别值得关注：

*   **transformRequest** – 你在此处提供一个函数，它允许你在请求数据发送到服务器之前对其进行修改。你可以使用 transformResponse 配置对响应进行同样的操作，在响应传递给 then/catch 处理程序之前对其进行修改。

*   **params** – 你可以使用此选项提供要附加到 URL 的 URL 参数列表。

*   **timeout** – 默认情况下，Axios 会永远等待响应（好吧，至少直到浏览器本身超时）。使用此选项，你可以指定等待时间。

*   **proxy** – 你的网络是否需要通过代理？如果是，你可以使用此属性指定该信息。

*   **onDownloadProgress** – 这是一个在响应下载过程中定期调用的函数，允许你显示进度条、旋转图标或类似的 UI 元素（你也可以使用 onUploadProgress 在上传方向执行此操作）。

Axios 是一个非常强大但极其易于使用的库，对我来说，它是 MailBag 中服务器通信需求的明确选择。

镜像服务器 第 1 部分：Contacts.ts

我们要讨论的第一个 Worker 类位于 `Contacts.ts` 文件中，这当然意味着我们正在处理 Contacts Worker 类。但是，甚至在 Worker 类之前，我们发现存在一个接口：

```
export interface IContact {
_id?: number, name: string, email: string
}
```

如果你回头查看服务器端的 Contacts.ts 文件，你会发现相同的接口。这应该对你有意义：毕竟，我们来回传递的对象在通信双方需要具有相同的结构！

之后，Worker 类开始：

```
export class Worker {
```

这里没什么特别的，并且再次与服务器相同。在 Worker 内部，我们找到一系列方法，从 `listContacts()` 开始。

列出联系人

当我们想要在屏幕上显示联系人列表时，我们需要向服务器请求。我们知道，通过基于 Express 的 RESTful 接口，我们最终需要执行服务器上 `Contacts.ts` 文件中的 `Worker.listContacts()` 方法，因此我们使用客户端 Worker 类中的 `listContacts()` 来模仿该接口设计：

```
public async listContacts(): Promise {
const response: AxiosResponse =
await axios.get(`${config.serverAddress}/contacts`);
return response.data;
}
```

在这里，你可以看到使用了 Axios，正如我们在上一节中讨论的那样。使用 config 对象中的 `serverAddress` 来构建适当的路径，这当然是一个 get 请求，因此执行的是 Axios 方法。然后，返回响应，我们就完成了。非常简单，对吧？但它在架构上起到了将 MailBag 客户端应用程序与服务器解耦的重要作用。可以这样理解：如果你想将服务器更改为使用基于 XML 的消息交换，并且不想使用 Axios，你只需要更改此类中的代码（以及服务器，显然），但 MailBag 客户端应用的其余部分将毫不知情。这是很好的架构灵活性。

注意

我将很快地介绍其余的方法，以及 IMAP 和 SMTP Worker 类中的方法，因为它们遵循相同的模式，即模仿服务器。我认为无需赘述！但是，你仍然应该花时间检查代码，并确保你确实理解每个方法所发生的情况，尽管通常来说它们很简单。

添加联系人



要添加联系人，会调用一个恰如其名的 `addContact()` 方法，
该方法接受一个遵循 `IContact` 接口的对象：

```
public async addContact(inContact: IContact):
Promise {
const response: AxiosResponse = await axios.post(
`${config.serverAddress}/contacts`, inContact
);
return response.data;
}
```

同样，这是一个简单的 Axios 调用，这次是 `post()` 方法，
将 `inContact` 作为第二个参数传入。Axios 会负责将其序列化为 JSON 并
在请求体中发送。我们会收到同一个对象，但此时已添加了 `_id` 字段，
因此将其返回，以便调用方可以将其添加到联系人列表中进行显示（我们稍后会详细讨论）。

删除联系人

删除联系人是此 Worker 必须提供的最后一项功能：

```
public async deleteContact(inID): Promise {
await axios.delete(
`${config.serverAddress}/contacts/${inID}`);
}
```

嗯，这非常简单，不是吗？在这里，你可以看到联系人的
ID 被添加到了 URL 中，这符合我们的 REST 接口服务器设计。

镜像服务器 第二部分：IMAP.ts

要查看的第二个 Worker 位于 `IMAP.ts` 文件中。与联系人一样，我们从一个接口开始：

```
export interface IMailbox { name: string, path: string }
```

并且，与联系人一样，这模仿了服务器版本 `IMAP.ts` 中同名接口的结构。类似地，我们也有与服务器端相同的 `IMessage` 接口：

```
export interface IMessage {
id: string, date: string, from: string,subject: string,
body?: string
}
```

之后，Worker 类开始，我们有一些方法需要查看。

列出邮箱

就调用服务器而言，列出邮箱与列出联系人非常相似，我们为此找到了一个类似的 `listMailboxes()` 方法：

```
public async listMailboxes(): Promise {
const response: AxiosResponse =
await axios.get(`${config.serverAddress}/mailboxes`);
return response.data;
}
```

是的，只是调用的 URL 略有不同，接口也不同，
但除此之外，与列出联系人相同。

列出消息

得益于 `listMessages()` 方法，列出邮箱中的消息非常简单：

```
public async listMessages(inMailbox: string):
Promise {
const response: AxiosResponse = await axios.get(
`${config.serverAddress}/mailboxes/${inMailbox}`
);
return response.data;
}
```

这里，我们只需要要获取消息的邮箱路径，该路径来自 `inMailbox` 参数。
然后，这又是一个 Axios `get()` 调用。

获取消息正文

请记住，服务器在发送消息列表时，不会发送消息正文。我们只在需要时获取所选消息的正文，这就是 `getMessageBody()` 发挥作用的地方：

```
public async getMessageBody(inID: string, inMailbox: String):
Promise {
const response: AxiosResponse = await axios.get(
`${config.serverAddress}/messages/${inMailbox}/${inID}`
);
return response.data;
}
```

我们需要消息的 ID 以及它所在邮箱的路径，
但除此之外，这与获取邮箱列表没有本质区别。

删除消息

此 Worker 中的最后一个方法是用于删除消息的 `deleteMessage()` 方法：

```
public async deleteMessage(inID: string, inMailbox: String):
Promise {
await axios.delete(
`${config.serverAddress}/messages/${inMailbox}/${inID}`
);
}
```

至此，我敢打赌你已经对这些 Worker 方法以及它们如何与服务器交互感到相当熟悉了。我并没有规定必须在客户端模仿服务器代码的基本布局。我本可以对这些方法采用截然不同的结构。只要它们最终能按预期调用服务器，这才是最重要的。但希望你会同意，像这样镜像它们有助于在你的脑海中保持思路清晰。

镜像服务器 第三部分：SMTP.ts

最后一个 Worker，用于发送消息的 SMTP 操作，当然位于 SMTP.ts 文件中。在这个文件中，没有需要处理的接口，只有一个方法，因此整个文件内容如下：

```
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

组件大观园
构建一个 Web 应用通常需要一个用户界面，而用户界面通常需要小部件或组件。有时，你使用 HTML 本身提供的基本组件就足够了。有时，你使用这些基本组件作为构建块来构建自己的组件。有时，你会找到一个满足需求的好用的库。
对于 MailBag，我们将采用后者，我最终选择的用于提供组件的库是 MUI。

快速插曲：MUI
大约在 2014 年，谷歌意识到大多数 Web 应用产品在外观、感觉和功能方面正朝着不同的方向发展。Android 在视觉上也是一个完全不同的“野兽”，事实上，最终的解决方案正是从 Android 开始的。他们认定这不是一个可持续的发展方向，需要提出一些东西来统一他们的产品。
因此，Material Design 语言诞生了（[`https://material.io`](https://material.io)）。
虽然这对我们这里的工作来说不是特别重要，但我认为对 Material Design 本身做一个非常简短的描述是合适的。
Material Design 是一套设计原则，其灵感来源于人们如何在物理世界中与真实物体互动。主要受印刷媒体的影响，Material Design 从纸张及其数字等价物等概念开始。当你阅读一本书时，你会翻页，这个动作被封装在 Material Design 中，就像纸张本身的底层图案一样。
例如，Material Design 关注内容层如何相互滑动，这些滑动、这些动画是关键元素。一切都旨在对触摸做出反应（请记住，这一切都始于 Android，至少在其初始实现中是这样，因此触摸自动成为 Material Design 的关键部分）。
正如我所说，了解这些并不会对我们这里的工作产生*巨大*影响，但了解一点背景知识总没有坏处！

现在，*真正*重要的是 MUI 库本身（[`https://mui.com`](https://mui.com)）。
简而言之，这是一个基于谷歌 Material Design 语言构建的 React 组件库。作为一个 React 库，这意味着你可以像其他库一样通过 NPM 将其添加到项目中，导入其相应的部分，然后在代码中使用它。例如，如果你想在屏幕上放置一个按钮：

```
import React from "react";
import Button from "@mui/material/Button";
const App = () => (

Hello World

);
```



现在，我在这里略过了一些重要内容，但我们很快就会讲到（在函数式组件部分），不过请先关注重点：React 是自然导入的，来自 MUI 的 Button 组件也是如此。然后，只需在代码中放入一个 `<Button>` 标签，我们就拥有了一个 MUI 按钮。
MUI 库提供了丰富的组件来构建用户界面。它包含了所有常见的组件，如按钮、复选框、单选按钮、下拉列表、网格、列表、进度条、警告对话框、菜单等等。前面提到的网站很好地展示了所有这些内容。你会看到一个组件列表，每个组件都附有大量简单示例，以及每个组件的 API 链接，其中详细介绍了可用的属性和选项。
这确实是一个易于使用的库，只需付出最少的努力，就能让你的应用看起来和运行起来都很棒。在 MailBag 中，你只会看到它提供功能的一小部分，所以我强烈建议你花些时间在 MUI 网站上探索它提供的所有功能。我相信你会对它印象深刻，而且我敢打赌，它会很快成为你最喜欢的、用于使用 React 构建 UI 的组件集合。

另一个快速绕道：CSS Grid
开发 Web 应用时，你必须回答的首要问题之一是如何布局你的组件。有很多方法，每种方法都有其优缺点。但是，考虑到我们在这本书中尝试使用相对现代的技术，我们将采用当下最流行的新秀：CSS Grid。
几乎任何网页布局都可以用网格来描述（事实上，我不确定是否有任何布局*不能*用网格描述）。归根结底，它只是列和行，无论是只有一列一行（即：只是一个内容块），还是嵌套网格中的嵌套网格。所有这些都是行和列。

让我们从一些简单的标记开始（清单 9-1）。

```

A
B
C
D
E
F

清单 9-1
CSS Grid 示例标记
```

在浏览器中加载时，你只会看到六行内容，一个接一个地堆叠在一起，如图 9-5 所示。

![](img/491030_2_En_9_Fig5_HTML.jpg)

一个网页布局的截图。页面有 6 个不同阴影的行，标记为 A 到 F。

图 9-5
你在印刷页上看不到颜色，但请相信我，它们就在那里！

为了引入 CSS Grid 以创建更有趣的布局，我们从一个容器元素开始，这里我们已经有了。然后，在这个元素上，你定义网格，即网格中包含的行和列。容器元素已经有一个 class 属性，所以我们只需要定义那个样式规则：

```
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
认识到你可以嵌套网格也很重要。假设我们想在 `<div>` B 内部有一些网格布局，我们完全可以做到，而且方法完全相同：在 `<div>` B 内部的容器 `<div>` 上应用 `display:grid` 样式（以及适当的 grid-template-columns 和 grid-template-rows），然后以完全相同的方式定义网格，但现在这个网格将被限制在 `<div>` B 内部。正是这种嵌套将使我们能够像之前展示的那样布局 MailBag UI，你很快就会看到实际效果。

又一个快速绕道：main.css
在这个应用的源代码中，你会在 src/css 目录下找到 `main.css` 文件。这是一个普通的 CSS 样式表，绝对没有什么特别之处。通常，我会在这里讲解它，但我认为，在我们浏览各个组件时，结合上下文查看其中包含的相对少量的 CSS 规则会更有意义。
所以，这正是我要做的！鉴于此，我们可以继续看 `BaseLayout.tsx` 的代码了。

BaseLayout.tsx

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



这与之前定义网格的示例如出一辙，但现在你看到 `width` 和 `height` 分别使用了 `vw` 和 `vh` 单位。这些单位中的 v 代表视口（viewport）。因此，我们实际表达的意思是“让这个容器元素占据视口宽高的 100%”。换句话说，我们的网格填满了屏幕，这当然正是 MailBag 所需要的（与之前的 CSS Grid 示例不同，那些示例中网格仅占用样式定义中指定的空间）。

接下来，我们需要定义“请等待”弹窗，为此我们将使用 MUI 提供的 `Dialog` 组件：

```
 {
if (inReason !== "backdropClick") {
this.state.showHidePleaseWait(false);
}
}}
>
Please Wait
...Contacting server...

```

像弹窗对话框这种临时性元素实际上始终存在，只是被隐藏和显示，这看起来可能有些奇怪，但在 React 中这是常见做法。在这里，`open` 属性从状态中的 `pleaseWaitVisible` 属性获取值，这个属性我之前提到过需要记住。当调用 `hideShowPleaseWait()` 状态修改方法时，该属性会发生变化，React 会检测到这一点。因此它会重新渲染页面，根据更改后的属性值来隐藏或显示此对话框。
`disableEscapeKeyDown` 属性被设置为 `true`，以防止用户按 ESC 键关闭它。我还将 `transitionDuration` 设置为 `0`，这样默认的动画就不会发生，因为在某些情况下，对服务器的调用可能比过渡动画本身还要快！确实，在大多数情况下，这个对话框会快速出现和消失，用户只会看到一闪而过。但在网络稍慢的时候，有这个对话框就很贴心了。
`onClose` 属性定义了一个在对话框关闭时执行的函数。这里的技巧是：如果对话框关闭的原因不是点击了对话框后面的背景区域（backdrop），那么我们需要隐藏“请等待”消息。MUI 不会自动执行此操作，我们必须提供这段代码。值得庆幸的是，MUI 会告知我们对话框关闭的原因（可能有多种原因），但我们这里只关心背景点击这一种。
实际的 `Dialog` 组件包含一个子组件 `DialogTitle`，我在这里设置了 `style` 使其文本居中（我个人觉得这样看起来更好），以及一个 `DialogContent` 子组件，它本身又包含一个 `DialogContentText` 子组件。这只是在 `Dialog` 中显示的文本。顺便提一下，MUI 的 `Dialog` 组件功能更强大，可以包含你定义的按钮，甚至输入元素，几乎你能想到的任何东西都可以放入 `Dialog` 中。它不必像这里一样只是简单的静态文本，但因为我们只需要这样，所以这里就只用了静态文本。

定义好“请等待”弹窗后，终于可以开始定义始终可见的用户界面了，先从工具栏开始：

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

希望你现在已经看出了这个模式！暂时忽略 MailboxList 组件是什么以及如何实现，基本思路与 `Toolbar` 相同。`BaseLayout` 中的 `mailboxList` 样式规则是：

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
{ this.state.currentView === "welcome" &&  }
{ (this.state.currentView === "message" ||
this.state.currentView === "compose") &&

}
{ (this.state.currentView === "contact" ||
this.state.currentView === "contactAdd") &&

}

```

这里有一个在 React 代码中非常常见的技巧：如果你想根据状态中的某个值有条件地渲染或不渲染一个组件，可以使用通用语法：

```
{  ===  &&  }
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

一个小弯：函数式组件

在前面的 MUI 示例中，我冷不丁地向你展示了一点很酷的东西，叫做函数式 React 组件。在过去，以及使用 `BaseLayout` 时，你看到的组件是这样定义的：

```
class Welcome extends React.Component {
render() { return Hello, { this.props.name }; }
}
```

有时，`Component` 被写成 `React.Component`，但它们是同一回事，只是取决于你的导入方式。无论如何，需要记住的重要一点是，从根本上说，一个 React 组件至少是一个带有 `render()` 方法的对象。并且回想一下，你在这里看到的语法是 JSX。正因如此，你也可以用更简洁的形式定义这个组件：

```
const Welcome = () => ( Hello, { this.props.name } );
```

使用这种函数式语法之所以有效，是因为 JSX 能够识别并处理它。这显然不是有效的 JavaScript，因为如果你试图在函数中像那样嵌入 HTML，它根本不会工作。但 JSX 允许你这样做。一个有效的组件将被创建，并且你看到的那个 HTML，更准确地说，是它所代表的组件树，将从自动创建的 `render()` 方法中返回。
为什么你会选择基于类的方法而不是函数式方法呢？除了你是否更喜欢函数式代码的简洁性之外，主要有两个原因：生命周期事件的需求和状态的需求。如果你需要访问生命周期事件，那么你就不能使用函数式方法——至少，在不引入 Hooks 主题的情况下不行。Hooks 是 React 稍后添加的功能，我在本书中没有涉及，因为它是一个更高级的话题，并且不是 React 编码的必要组成部分。状态也是如此：如果你需要你的组件拥有自己的状态，那么你将需要使用基于类的方法（但同样，Hooks 在这里也提供了解决方案）。
然而，请注意，对于状态，可以将状态提升到组件树中更高的组件，然后将其传递到该组件中。所以，从某种意义上说，即使在你接触 Hooks 之前，状态的限制也根本不是限制。你将在 MailBag 中看到这种方法，因为之前讨论的 `state` 对象正是以这种方式使用的。

Toolbar.tsx

现在，回到我们的组件，从 `Toolbar` 组件开始，它位于 `Toolbar.tsx` 文件中，并且正是按照刚才描述的函数式方式定义的：

```
const Toolbar = ({ state }): JSX.Element => (

state.showComposeMessage("new") } >
New Message

New Contact

);
export default Toolbar;
```

从高层次来看，这是一个简单的组件：它只包含两个 `Button` 组件，这得益于 MUI 库。`Button` 组件有多个选项来改变其外观和功能，这里我使用了它的 `variant=`“`contained`” 属性，使其看起来更像一个传统的按钮，而不是 Android 上常见的纯文本按钮（更准确地说，这种形式下它有高度和填充）。我还将 `color` 设置为 `primary`，默认情况下这会使其呈现蓝色外观。`size=`“`small`” 属性使按钮比通常更小，以便在 UI 中腾出更多空间。对于“新消息”按钮，我还在右侧添加了外边距，以便它与“新建联系人”按钮之间有一些间距。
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

现在，回到我们的 `Toolbar`，第二个按钮“新建联系人”不需要执行这种逻辑。因此，不需要像“新消息”那样使用匿名函数。相反，我们可以直接引用 `state.showAddContact()` 方法，该方法如下：

```
showAddContact : function(): void {
this.setState(() => ({
currentView : "contactAdd", contactID : null, contactName : "", contactEmail : ""
})); }.bind(inParentComponent)
```



同样，这里只需要正确设置 `currentView` 并清除所有涉及用户输入的状态属性。在这种情况下，联系人只有在保存到服务器后才会获得 ID，因此 `contactID` 为 `null`，而 `contactName` 和 `contactEmail` 初始为空字符串，这些将最初反映在用户输入值的文本字段中。

注意

对于剩下的这些组件，我将只展示函数的内容，因为除了组件名称和导出之外，这些是它们之间唯一不同的部分。

MailboxList.tsx

接下来，我们将查看 `MailboxList.tsx` 文件中的 `MailboxList` 组件：

```
const MailboxList = ({ state }): JSX.Element => (

state.mailboxes.map(value => {
return (

state.setCurrentMailbox(value.path)
}
style={{ width:128, marginBottom:10 }}
color={ state.currentMailbox === value.path ?
"secondary" : "primary" } />
);
} ) }

);
export default MailboxList;
```

一切始于一个 MUI 的 `List` 组件。MUI 有多个用于以不同方式显示数据集合的组件，`List` 是其中之一，并且可能是最常用的。在它内部，你可以有一个或多个子组件，每个子组件对应列表中的一个项目。邮箱列表当然位于 `state` 对象的 `mailboxes` 数组属性中，因此我们对该数组使用 `map()` 函数来处理每个项目。对于每个元素，返回一个 `Chip` 组件，这也是 MUI 的一个组件。`Chip` 与 `Button` 非常相似，事实上，就这里的使用方式而言，使用 `Button` 也同样合适。通常，`Chip` 用于表示联系人等事物，但并没有严格的使用规则。它们的外观与按钮略有不同，这就是我选择它的原因（此外，也是为了向你展示一个不同的组件！）。但归根结底，每个 `Chip` 都有一些 `label` 文本（即邮箱名称）、一些用于设置大小和确保间距的样式，以及颜色。`color` 属性很有趣，因为我们希望当前选中的邮箱显示不同的颜色。`state.currentMailbox` 存储了当前选中邮箱的路径，因此我们可以通过一些逻辑来设置颜色。如果正在处理的数组元素的路径与 `currentMailbox` 相同，则将使用 `secondary` 颜色（红色）。否则，将使用 `primary` 颜色（蓝色）。只要在点击邮箱 `Chip` 时 `currentMailbox` 发生变化，我们就能如愿获得当前邮箱的高亮显示。说到点击 `Chip`，为此定义了指向 `state.setCurrentMailbox()` 的 `onClick` 处理程序。同样，因为我们需要将点击的邮箱路径传递给该方法，所以必须使用匿名函数来调用 `state.setCurrentMailbox()`，其代码如下：

注意

如果你尝试设置 `onClick={ state.setCurrentMailbox }` 来避免匿名函数，那么传递给它的将是一个 Event 对象。虽然可能可以深入该对象以获取邮箱路径，但使用匿名函数的方法可以使代码与 React 甚至浏览器事件模型本身稍微解耦，并且在我看来，这样能让发生的事情更清晰。

```
setCurrentMailbox : function(inPath: String): void {
this.setState(() => ({ currentView : "welcome", currentMailbox : inPath }));
this.state.getMessages(inPath);
}.bind(inParentComponent)
```

果然，我们可以看到 `currentMailbox` 确实被设置了，一旦 React 检测到该状态变化并重新渲染组件树的相应部分，它就会被高亮显示。`currentView` 也被更改为 `"welcome"`，因为在用户选择一条消息之前，视图区域中没有什么可显示的，并且每当出现这种情况时，我都默认将其设置为欢迎视图。

此时应该发生的另一件事是，检索邮箱中的消息列表（如果有的话）。这是通过 `getMessages()` 方法完成的：

```
getMessages : async function(inPath: string): Promise {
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

ContactList.tsx

虽然此时最合乎逻辑的做法似乎是直接进入消息列表和消息视图的代码，但我打算稍后再处理它们，因为（相对而言）那里是复杂度最高的部分。相反，我想先处理两个与联系人相关的代码片段，从 `ContactList.tsx` 文件中的 `ContactList` 组件本身开始，它是屏幕右侧的联系人列表：

```
const ContactList = ({ state }): JSX.Element => (

{state.contacts.map(value => {
return (

state.showContact(value._id,
value.name, value.email
)
}>

);
})}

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

ContactView.tsx

当联系人列表中的某个联系人被点击，或者工具栏中的“新建联系人”按钮被点击时，联系人视图就会显示在视图区域中。此内容由 `ContactView.tsx` 文件中的 `ContactView` 组件提供，其开头如下（“thusly”？谁会那样说话？！）：

```
const ContactView = ({ state }): JSX.Element => (

```

严格来说，表单并非必需。但请记住，`render()` 必须始终返回单个元素（使用函数式组件方法时这一点不会改变——这里的代码最终仍会进入 `render()` 方法），无论它是否有子元素。虽然 `<div>` 在这里也能正常工作，但考虑到其子元素，我认为 `<form>` 更合理。

对于其子元素，我们从 MUI 的 `TextField` 开始：

```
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

保存

}
```

与 `BaseLayout` 中一样，这里使用了条件渲染技巧，因为“保存”按钮只有在添加联系人时才应可见。否则，这是一个你之前见过的 MUI 按钮，所以让我们在状态对象中探索它的点击处理程序 `saveContact()`：

```
saveContact : async function(): Promise {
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

我们开始，正如你之前见过几次的那样，复制 contacts 数组。接下来，显示“请稍候”对话框，然后调用 `Contacts.Worker.addContact()`，向其传递一个由状态中的 `contactName` 和 `contactEmail` 字段构成的对象，这些字段的值将在用户在前面的两个 `TextField` 中输入时被设置。当该调用返回时，隐藏“请稍候”，将返回的联系人（现在包含 `_id` 字段）推入 `contacts` 数组，最后调用 `setState()` 来更新数组。我还清除了与编辑联系人相关的属性，以便字段清空，以防用户想要立即添加另一个联系人。

之后，我们还有两个按钮需要处理：

```
{ state.currentView === "contact" &&

删除

}
{ state.currentView === "contact" &&
 state.showComposeMessage("contact") }>
发送邮件

}
```



这两个按钮仅在从列表中点击联系人后才会显示，它们为用户提供了删除该联系人或向其发送新邮件的机会。请注意，对于这两个按钮，我在顶部添加了一些外边距，使其与电子邮件字段分开；而对于“删除”按钮，我还在右侧添加了一些外边距，这样按钮本身就不会挤在一起。对于“删除”按钮，`onClick` 处理程序可以直接指向状态对象中的 `deleteContact()` 方法，因为该方法已经可以访问执行删除所需的一切（即状态中的 `contactID` 属性），但对于发送电子邮件，我们需要知道操作的来源，正如你之前所见，因此我们需要在此处使用匿名函数方法。

至于那个 `deleteContact()` 方法，代码如下：

```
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

MessageList.tsx

接下来是消息列表，即 `MessageList.tsx` 文件中的 `MessageList` 组件。以下是其大致内容：

```
const MessageList = ({ state }): JSX.Element => (

Date
From
Subject

{ state.messages.map(message => (
 state.showMessage(message) }>

{ new Date(message.date).toLocaleDateString() }

{ message.from }
{ message.subject }

) ) }

export default MessageList;
```

`Table` 组件是另一个用于显示数据的 MUI 组件，类似于你之前看到的 `List`，但这个组件本质上模仿了 HTML 表格。这对于消息列表来说非常理想，因为它应该看起来像一个典型的表格，或者有时被称为网格。我们有一个标题行，我们希望确保即使滚动查看更多列表内容，它也能“固定”在顶部，这就是将 `stickyHeader` 属性设置为 `true` 为我们所做的。然后我们有三个列，分别对应日期、发件人和主题。因此，在 `Table` 组件内部，首先是一个 `TableHead` 组件，它标记了标题区域。里面是一个 `TableRow`，因为标题行实际上和其他行一样，尽管它是标题。最后，在该 `TableRow` 内部有三个 `TableCell` 组件，分别对应表格中的每一列。前两个被分配了特定的宽度，这将导致第三个列（主题列）占据剩余的水平空间。
在 `TableHead` 之后是 `TableBody`，同样，就像普通的 HTML 表格一样。在 `TableBody` 内部，每条消息对应一个 `TableRow`。我们使用 `map()` 遍历 `state.messages` 中的消息列表，就像你在邮箱和联系人中看到的那样。对于要显示的三个数据元素中的每一个，我们在 `TableRow` 中放入一个 `TableCell`，并从消息对象中渲染相应的属性。基本上就是这样！

你无疑还会注意到，包含消息的 `TableRow` 上有一个 `onClick` 属性。当该行被点击时，我们需要在下面的视图区域中显示内容，这就是 `showMessage()` 状态修改器方法的作用：

```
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
}));}.bind(inParentComponent)
```

显示“请稍候”弹窗后，调用 `IMAP.Worker.getMessageBody()` 方法，并传入消息的 ID 和当前邮箱的路径。调用服务器，返回正文，然后隐藏“请稍候”。最后，调用 `setState()` 来更改视图并填充所有消息详细信息，包括正文。结果是消息被显示，所有相关细节在消息列表下方的视图区域中对用户可见。

MessageView.tsx

MessageView 可能是所有组件中最复杂的，但即便如此，它也不会让你伤脑筋！它从一个普通的 HTML 表单开始：

```
与 ContactView 一样，这里我们需要一个用于字段的单一容器，使用 `<form>` 再次是合理的，尽管它不一定非得是 `<form>` 元素。

说到接下来的字段：

```
{ state.currentView === "message" &&

}
{ state.currentView === "message" &&  }
```



首先，我们需要一个字段来显示消息的 ID。由于这个字段永远不可编辑，因此不需要使用`TextField`。虽然它完全可以只是一个普通的`<div>`，但我决定使用另一个 MUI 组件，以便让你对它多一些了解。`InputBase`组件是 MUI 许多表单字段组件的基础，提供了一套最简化的样式重置和状态逻辑。它非常适合我们的需求，因为从 API 角度来看，它看起来与`TextField`非常相似，但更简单一些。`defaultValue`属性是消息 ID，前面加上静态文本“ID”作为标签。`margin`属性再次设置为`dense`以减少周围的空间，并且该字段应始终处于`disabled`状态，因此该属性设置为`true`。`fullWidth`属性设置为`true`，使字段拉伸到其容器的整个宽度，这确保我们始终有足够的空间来显示内容。最后，还需要一点样式，但这次是通过`className`属性完成的，而不是内联样式，这引出了我们在`main.css`文件中的最后一条样式规则：

```
.messageInfoField {
color : #000000!important;
}
```

这与之前你在`TextField`上看到的样式目的相同，即在字段禁用时使文本可读。请注意，这里需要附加`!important`才能让颜色覆盖默认的灰色，这在 CSS 中并不罕见。

接下来是另一个`InputBase`组件，这次用于消息的日期：

```
{ state.currentView === "message" &&

}
{ state.currentView === "message" &&  }
```

当然，这里使用了条件渲染，只有当`currentView`的值为`"message"`时（即查看现有消息时，而不是显示此视图用于撰写消息时），才显示这些字段。

之后还剩最后一个字段：

```
{ state.currentView === "message" &&

}
{ state.currentView === "message" &&  }
```

“发件人”字段同样只在查看现有消息时显示，并且与前两个`InputBase`字段一样，由于`fullWidth`设置为`true`，它会拉伸到整个容器的宽度。当然，这个字段永远不可编辑，因此`disabled`设置为`true`，无需任何逻辑。

现在我们来看一些仅在撰写消息时显示的字段：

```
{ state.currentView === "compose" &&

}
```

“收件人”字段显然是必需的，与“发件人”字段一样，我们将其拉伸到整个容器宽度，以便用户有尽可能多的空间输入长地址。你可以再次看到我们熟悉的`state.fieldChangeHandler()`方法，这意味着这里的`id`必须与应获取用户输入值的状态属性相匹配，事实也确实如此。

然后，我们需要一个主题字段：

```
{ state.currentView === "compose" &&  }

```

坦白说，这里没有什么新内容，所以我们继续看用户输入消息正文的字段：

```
{ state.currentView === "compose" &&

}
```

啊，这里有几个新的属性！当`multiline`设置为`true`时，MUI 会在底层渲染一个 HTML `<textarea>`。这意味着我们可以设置`rows`和`cols`的值，确实可以，不过这里只使用了`rows`，因为`fullWidth`设置为`true`。所以，我们最终得到的是一个填满整个可用水平空间并允许输入 12 行文本的`<textarea>`（当然，它会像默认的`<textarea>`一样，在需要时滚动以容纳更多内容）。除此之外，这个字段与其他字段相同。

字段之后，我们必须处理所需的按钮，首先是发送正在撰写的消息的按钮：

```
{ state.currentView === "compose" &&

Send

}
```

这是一个非常简单的 Button 组件，对吧？鉴于没有新内容，我们直接跳到`onClick`属性中引用的`sendMessage()`状态方法：

```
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

同样，这段代码与你见过的其他方法非常相似。我们显示“请稍候”对话框；调用相应的 Worker 方法，将状态中的属性传递给它（这些属性会随着用户在字段中输入值而通过`fieldChangeHandler()`方法填充）；隐藏“请稍候”；最后将视图切换到欢迎视图，因为此时转到其他地方或停留在撰写视图都没有太大意义。

接下来，有一个按钮仅在用户从消息列表中点击某条消息时显示，即回复消息的按钮：

```
{ state.currentView === "message" &&
 state.showComposeMessage("reply") }>
Reply

}
```

无论从哪个角度看，它都与工具栏中的“新消息”按钮相同，但有一个区别：必须调用`showComposeMessage()`并传递一个不同的值，所以又是匿名函数登场的时候了！当然，这个按钮仅在`state.currentView`为`"message"`时显示，而不是`"compose"`时。

类似地，最后一个要处理的按钮“删除”，也仅在从消息列表中查看现有消息时显示：

```
{ state.currentView === "message" &&

Delete

}
```

至此，你应该对 MUI 的`Button`组件非常熟悉了，对吧？我想是的！因此，现在是时候介绍状态中的最后一个方法`deleteMessage()`了，它通过`onClick`属性连接到这个按钮：

```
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

这与`deleteContact()`方法非常相似，区别在于它调用了`IMAP.Worker.deleteMessage()`，当然，传递了消息的 ID 和当前邮箱的路径，然后过滤`state.messages`数组以将其从列表中移除。
我们只剩下最后一个组件要检查了，它来了！

WelcomeView.tsx

我可能把最简单的组件留到了最后——`WelcomeView`：

```
Welcome to MailBag!

```

是的，就这些！这里的样式用于使文本居中（实际上，它离顶部比离底部稍近一点，我认为这样看起来更好一些），然后就是一个大大的红色`<h1>`元素。
就这样，我的朋友，MailBag 完成了，随时准备满足你的邮件需求！

建议练习

与服务器一样，我留下了一些你可以用来增强 MailBag 客户端应用的功能，我认为这些功能可以作为极好的学习体验，让你将所学知识付诸实践：

*   你是否注意到所有邮件都被当作纯文本处理，无论它们是否是纯文本？将 HTML 消息按预期显示出来不是很好吗？我觉得是的！看看你是否能实现这一点。提示：服务器需要修改为返回 HTML 而不是纯文本（应该只需改动一两行），然后客户端需要显示它（你可以尝试将内容插入到`<div>`中，或者使用`<iframe>`，但无论哪种方式，都需要你对`MessageView.tsx`进行额外的修改）。



*   允许用户为联系人上传图片。有几种方法可以实现，但你可以考虑使用一个带有 `<file>` 元素的普通 HTML 表单，不过随后你需要考虑如何修改服务器以接受它。然后，将图片存储在一个临时位置，并让客户端获取它以进行显示。接着，弄清楚当用户保存图片时如何将其存储到 NeDB 中（提示：Base64 编码可能是一个不错的方案）。请注意，这很可能不属于服务器 RESTful API 的一部分，因此你需要弄清楚如何使其与现有的服务端点共存。

总结
在本章中，我们完成了 MailBag 应用的客户端构建。在此过程中，你学习了诸如使用 React 进行条件渲染、MUI 组件库、关于 AJAX 和 Axios 库的一些知识，以及 CSS Grid。最终成果是一个完整的应用 MailBag，虽然它相当基础，但作为网页邮件客户端来说表现相当不错。完成了一个项目，还剩一个！下一个项目将会非常不同：一个游戏！

10. 娱乐时间：BattleJong，服务器端

在我作为架构师和团队负责人的职业生涯中，有时会有初级开发者问我如何提升技能。他们应该观看关于软件开发各种主题的 YouTube 视频吗？有没有什么好书值得一读？副项目怎么样？
我的建议始终如一：要想在任何事情上变得更好，软件开发当然也不例外，你必须真正去实践你想提高的事情！没有什么能比得上经验。所以，是的，副项目是正确的方法。
然而，并非所有经验都是平等的。对于编程来说，我真心相信有一件事比任何其他类型的副项目更能提升开发者的技能，那就是游戏。即使你像我一样是一名业务开发者，游戏也是关键所在。
这是为什么呢？简单来说，游戏迫使我们面对许多不同的软件开发挑战：算法、数据结构、优化、巧妙的设计、灵活的架构等等。这甚至还没考虑到视觉设计和图形等更显而易见的东西。而且，就其本质而言，它们是一个令人兴奋的挑战，因为它们的本意就是有趣！*制作*游戏的过程难道不也应该很有趣吗？确实如此，即使它充满挑战——而且它*将会*充满挑战，并且是以你无法预料的方式！
因此，在本章和下一章中，我们将秉持这一理念，使用 React、TypeScript 和 Node 以及其他一些技术来构建一个游戏。可以肯定的是，这不会是一个像《光环》那样的 3A 大作，甚至不会像《我的世界》那样令人上瘾。但它将让你有机会从不同的角度审视你所学到的东西，并运用一些不同的开发技能，所有这些都将为你提供一些新的视角——以及一些新技能——用于未来的创作。

我们要构建什么？

你很可能以前玩过麻将，但如果没有，图 10-1 展示了它的样子。

![](img/491030_2_En_10_Fig1_HTML.jpg)

一张麻将接龙布局的插图。它有 88 个小方块，上面有不同的中文符号。

图 10-1
一个基本的麻将接龙布局

更准确地说，图中展示的实际上叫做麻将接龙。普通的麻将略有不同，尽管两者都是用印有各种中文符号的牌来玩的——考虑到这个游戏是在清朝（1636–1911）期间在中国发明的，这完全合乎逻辑。麻将与扑克有些相似，你试图用游戏开始时发给你的牌加上桌面上的牌来组成“牌型”，并且与多人（通常是四人）一起玩。
另一方面，麻将接龙，顾名思义，是由一个人单独玩的。目标是找到匹配的牌并将它们从桌面上移除。诀窍在于桌面是三维的：截图中显示有五层牌，你只能匹配和移除“空闲”的牌对，这意味着它们上面没有牌，并且左右两侧也没有牌。你继续游戏，直到移除所有牌（这被视为胜利），或者没有更多合法移动（这被视为“死局”）。

现在，我们的小游戏 BattleJong 将会有点不同。首先，我们将摒弃中文符号，改用一些……不同的东西。我们将在下一章中讨论这个！此外，我们将使其更具社交性：正如名称中的“Battle”一词所暗示的，你将与另一个人对战。
它的工作方式是，你将与另一个人同时游戏。每匹配一对牌，你将获得最多十分。然而，你找到匹配所花费的时间会从这个分数中扣除。每次匹配你至少会得到一分，但根据你每次花费的时间，你可能得到一分到十分不等。最后，得分最高者获胜。
可以肯定的是，这并不是一个复杂的游戏机制，甚至也不是原创的，因为像这样的麻将变体早在 20 世纪 90 年代中期 DOS 时代就已经出现了。但是，就我们这里的目的而言，它非常完美：不太复杂意味着它不会让人不知所措，而需要与人对战则引入了某种服务器的需求。而且它不是普通的服务器：我们需要它是实时的，并且服务器需要能够随时向客户端发送数据。这构成了一个挑战，更重要的是，这让我可以引入一些新的东西。

基本需求

在我们进入代码（你会看到，代码量少得惊人）之前，让我们先概述一下确切的需求，并注明它（至少主要）是客户端问题、服务器问题，还是两者兼有：

*   每个玩家应该看到一个类似于（但略有不同）图 10-1 的桌面（客户端）。
*   他们应该能够点击一个牌，使其以某种方式高亮，然后点击另一个牌（客户端）。
*   如果匹配，这对牌应该被移除，并且必须告知服务器此次匹配产生了多少分。然后服务器必须用该信息更新另一位玩家，并跟踪双方的累计得分（两者）。
*   逻辑应到位，以确保每个玩家只能选择“空闲”的牌（客户端）。
*   当玩家启动客户端时，它必须联系服务器并“注册”用户。一旦两名玩家注册完毕，游戏将自动开始（服务器）。
*   每当玩家清空桌面，或确定没有更多有效移动时，应告知服务器（两者）。
*   一旦双方玩家都报告桌面完成，服务器将根据得分决定谁获胜，并通知双方玩家（服务器）。

正如你所见，大部分工作实际上是在客户端，这意味着它将在下一章中介绍。然而，服务器确实也有一些工作要做，所以让我们开始构建它吧！

设置项目



首先，让我们通过创建一个目录并执行 NPM 命令来创建项目，这些命令你现在可能已经烂熟于心了：

```
npm init
```

像往常一样，接受所有默认设置，创建一个 NPM/Node 项目。然后执行：

```
npm install typescript@4.7.4 --save-dev
npx tsc -init
```

这样就完成了 TypeScript 的全部设置。
最后，为了确保我们无需反复手动构建和重启就能进行开发，让我们把 nodemon 也加入进来：

```
npm install nodemon@2.0.19 --save-dev
```

这为我们提供了服务器所需的基本设置。

注意

你可能想知道，为什么在本书介绍的两个项目中，我没有在服务器端使用 Webpack。实际上，你*可以*这样做。然而，我的感觉是，由于服务器端代码本质上不会被发送到浏览器，因此对 Webpack 的需求较小。当代码只是放在服务器上时，高效地打包代码就没那么重要了。我宁愿保持工作流程更简单，在处理那段代码时不再向工具链中引入另一个工具，所以出于这些原因，我没有在服务器端使用 Webpack，而不是因为任何技术问题。

一些 tsconfig.json 的更改

此时，你会得到一个用于 TypeScript 配置的默认 `tsconfig.json` 文件。大部分情况下，默认配置就足够了，但有一些更改是必要的，或者至少是可取的。以下是本项目实际使用的 `tsconfig.json`：

```
{
"compilerOptions": {
"target": "es5",
"module": "commonjs",
"sourceMap": true,
"outDir": "./dist",
"strict": true,
"noImplicitAny": true,
"strictNullChecks": true,
"strictFunctionTypes": true,
"strictBindCallApply": true,
"strictPropertyInitialization": true,
"noImplicitThis": true,
"alwaysStrict": true,
"esModuleInterop": true,
"forceConsistentCasingInFileNames": true
},
"include": [ "src/**/*" ]
}
```

其中大部分内容你在之前的项目和示例中都见过，但新增的是统称为“严格类型检查选项”的设置，范围从 `"strict"` 属性到 `"alwaysStrict"` 属性。这些设置旨在通过稍微收紧对我们施加的规则，帮助我们编写更好的 TypeScript 代码：

*   **strict** – 启用所有严格类型检查选项。这意味着它将启用 `noImplicitAny`、`noImplicitThis`、`alwaysStrict`、`strictBindCallApply`、`strictNullChecks`、`strictFunctionTypes` 和 `strictPropertyInitialization`。不过，你可以根据需要覆盖其中任何一个，显式启用它们是多余的，但也没有坏处。

*   **noImplicitAny** – 这将导致 `tsc` 在检测到表达式或声明中的变量隐式地为 `any` 类型时（换句话说，如果你没有指定类型，即使它是 `any`），就会引发错误。这迫使你更一致地声明类型。

*   **strictNullChecks** – 在严格空值检查模式下，`null` 和 `undefined` 值不属于每个类型的域，只能赋值给它们自身和 `any`（一个例外是 `undefined` 也可以赋值给 `void`）。

*   **strictFunctionTypes** – 启用此选项后，函数类型参数位置将进行逆变检查，而不是双变检查（包括协变和逆变）。这个话题可能变得相当复杂，需要大量篇幅才能在这里解释清楚，所以我将参考一些现有的文档来替我完成这项工作：[`www.stephanboyer.com/post/132/what-$are-$covariance-$and-$contravariance`](http://www.stephanboyer.com/post/132/what-are-covariance-and-contravariance)。

*   **strictBindCallApply** – 简单来说，这会在你使用 `bind()`、`call()` 和 `apply()` 函数时启用更严格的检查。由于如果你不小心，这些函数可能会让你陷入麻烦，因此对它们进行更健壮的检查是一件非常好的事情！

*   **strictPropertyInitialization** – 这确保非 `undefined` 的类属性在构造函数中被初始化。请注意，此选项需要启用 `strictNullChecks` 才能生效。

*   **noImplicitThis** – 如果 `tsc` 遇到带有隐含 `any` 类型的 `this` 表达式，它将引发错误。

*   **alwaysStrict** – 这会使 `tsc` 以 ES6 严格模式解析你的代码，并在输出的 JavaScript 文件顶部包含 `"use strict"` 指令，以便在运行时启用更严格的 ES6 合规策略。

作为一条规则，我建议始终启用这些检查。在几乎所有情况下，这都会让你编写出更好的 TypeScript 代码。你可能会遇到一些需要因某种原因禁用它们的情况，但我建议从启用它们开始，只有在*确实*需要时才禁用。

添加 Node 模块

接下来，我们需要添加将要使用的 Node 模块。对于这个项目，只有两个：

```
npm install express@4.18.1 --save
npm install ws@8.8.1 --save
```

Express 你已经知道了，而 `ws` 库将用于客户端-服务器通信。但我现在还不能深入讨论它，因为需要先做一些铺垫解释。这很快就会到来，但在此之前，我们需要完成项目设置。

添加类型

最后，由于我们使用的是 TypeScript，我们希望尽可能为我们使用的所有内容提供类型。幸运的是，本项目使用的所有内容都有可用的类型：

```
npm install @types/node@18.6.0 --save-dev
npm install @types/express@4.17.13 --save-dev
npm install @types/ws@8.5.3 --save-dev
```

安装完这些后，BattleJong 的服务器端就准备就绪了。

源文件概览
信不信由你，对于这个项目，只需要处理一个源文件，而且它甚至不算很大（实际代码不到 150 行！）。
那么，让我们直接开始吧！

起点（实际上也是唯一的点！）：
server.ts

`server.ts` 文件的开头，毫不意外地，是几个导入语句：

```
import path from "path";
```

正如你之前所见，Node 自带的 `path` 库用于在我们的服务器上构建目录路径；在这里，它将用于获取构成客户端的静态资源的路径，以便它们可以通过 HTTP 加载。而为了让 HTTP 可用，我们需要 Express：

```
import express, { Express } from "express";
```

最后，我们需要之前添加的那个神秘的 `ws` 库：

```
import WebSocket from "ws";
```

哦，`WebSocket`，听起来很有趣！你可能以前就听说过这个术语，现在“ws”可能开始有点意义了！让我们看看这到底是怎么回事，好吗？



# 快速绕道：WebSocket

万维网最初被构想为一个由客户端负责向服务器请求信息的场所，事实上，如今大多数交互仍然如此运作。一切操作都由客户端发起，要么请求某些信息，要么请求执行某些操作。但这排除了许多有趣的可能性，或者至少让它们变得更困难、更不理想，因为你最终不得不使用各种巧妙的变通方法。

例如，如果你有一台机器向客户端的仪表盘提供股票价格，客户端必须持续向服务器请求更新后的价格。这就是所谓的“轮询”方法。其主要缺点在于，它需要客户端不断向服务器发送新请求（也就是说，会产生大量网络流量），而且价格的新鲜度只能取决于轮询间隔。为了避免服务器过载，你通常不会希望轮询过于频繁。因此，价格并非真正的实时，如果你是一名投资者，这可能会非常糟糕。

随着 AJAX 技术的出现，开发者开始研究实现双向通信的方法，让服务器能够将新的股票价格*推送*给客户端。其中一种方法称为“长轮询”。长轮询有时也被称为 Comet，是一种客户端像往常一样与服务器建立连接的技术。但随后，服务器会保持请求打开状态，从不发送 HTTP 响应完成信号，因此连接得以持续。然后，当服务器有数据要传输给客户端时，由于连接已经建立，信息可以立即发送给客户端。根据建立连接所使用的 HTTP 方法不同，这种技巧有时被称为“挂起-GET”或“挂起-POST”。

由于多种原因，实现这一点可能很棘手，但关键原因之一可能是连接处理线程会一直占用服务器资源。考虑到这是一个 HTTP 连接，而 HTTP 服务器能支持的请求处理线程数量有限，长时间保持这些线程存活的代价绝非微不足道。用不了多久，即使看起来连接的客户端数量并不多，你的服务器也可能不堪重负。

WebSocket 协议就是为了实现这种持久连接而创建的，它避免了长轮询或其他方法的所有问题。WebSocket 是互联网工程任务组（IETF）的一项标准，它实现了客户端与服务器之间的双向通信。它通过在建立常规 HTTP 连接时进行一次特殊握手来实现这一点。为此，客户端会发送一个类似如下的请求：

```
GET ws://websocket.apress.com/ HTTP/1.1
Origin: http://apress.com
Connection: Upgrade
Host: websocket.apress.com
Upgrade: websocket
```

首先，请注意 GET URL 中的协议：`ws`。这表示一个 WebSocket 连接。然后，注意 `Upgrade` 头部的值。这就是神奇之处。当服务器看到这个，并且假设它支持 WebSocket，它会回复一个类似如下的响应：

```
HTTP/1.1 101 WebSocket Protocol Handshake
Date: Mon, 21 Dec 2017 03:12:44 EDT
Connection: Upgrade
Upgrade: WebSocket
```

用 WebSocket 的行话来说，服务器“同意升级”。一旦这个握手完成，HTTP 请求就被拆除了，但可以说，它赖以传输的底层 TCP/IP 连接仍然保留。这就是客户端和服务器可以实时通信的持久连接，无需每次都重新建立连接。需要明确的是，服务器仍然需要维护一定的开销，但由于 TCP/IP 所需的资源远少于在其之上运行的 HTTP，因此使用 WebSocket 可以维护的持久连接数量，比使用任何巧妙的 HTTP 技巧都要多。

WebSocket 还附带了一个 JavaScript API，所有现代浏览器都支持它。你可以使用这个 API 来建立连接，以及发送和接收消息（消息是我们对通过 WebSocket 连接双向传输的数据的称呼）。我们将在下一章构建客户端时深入探讨这个 API，但现在，我们需要思考如何在服务器端使用 WebSocket。

我们有几种可用的选择，但我打算使用最简单、并且尽可能模仿浏览器 API 的那个。这个 API 包含在一个名为 `ws` 的库中。你可以在这里阅读关于它的信息：[`https://github.com/websockets/ws`](https://github.com/websockets/ws)。但是，为了快速、简单地让你掌握核心概念，这里有一个使用它的完整示例：

```
import WebSocket from "ws";
const wsServer = new WebSocket.Server({ port : 8080 });
wsServer.on("connection", (socket: WebSocket) => {
socket.on("message", inMsg => {
socket.send(inMsg);
});
});
```

简单来说，你从导入库开始，然后构造一个 WebSocket 服务器，并告诉它要监听哪个端口。由于端口 80 通常用于 HTTP 流量，我选择了 8080，这样既相似又有所区别。

下一部分至关重要：你必须定义当从客户端接收到消息时会发生什么（我想你并非*必须*这样做，但如果不做，你的应用程序中就不会发生太多事情！）。为此，你首先需要监听“connection”事件，通过调用 `WebSocket.Server` 实例的 `on()` 方法来实现，如上所示。会发生多个事件（除了 `connection`，还有 `message`、`close`、`error`、`headers` 和 `listening`），但 `connection` 是最重要的，因为这是你第一次获得与这个客户端关联的 `WebSocket` 对象的引用。每个连接的客户端都会有自己独立的 `WebSocket` 实例，因此你需要为该 `WebSocket` 挂载一个“message”事件处理函数。理解这一点很重要：你是在为每个客户端连接所创建的独立 `WebSocket` 挂载处理函数，而不是为 `WebSocket.Server` 挂载。这是一个常见的错误，请务必小心！

从那时起，任何从客户端发送的消息（无论它是如何发生的——现在这不重要！）都将由此函数处理。在这个例子中，它所做的只是将消息回显给客户端，你可以在这里看到信息是如何从服务器发送到客户端的：通过该客户端的 `WebSocket` 实例的 `send()` 方法。请注意，任何拥有此 `WebSocket` 引用的代码都可以向客户端发送消息，而不仅仅是消息事件处理函数内部的代码。例如，只要你将 `WebSocket` 的引用保存在全局作用域中，你就可以在每隔十秒触发一次的 `timeout()` 函数中编写代码，向客户端发送消息。

基本上，这就是 `ws` 库在服务器端的使用方式，除了我们在查看代码时会遇到的一两个其他细节。总的来说，从开发者的角度来看，WebSocket 并不是一个复杂的东西，在下一章中，你会发现客户端也是如此。

# 回到代码！



好的，既然我们已经了解了 WebSocket，现在可以开始检查 `server.ts` 中的其余代码了。讽刺的是，在导入语句之后，我们首先遇到的代码*并*非与 WebSocket 相关：

```
const players: any = { };
```

当玩家连接到服务器时，他们将被添加到此对象中。此对象中的每个属性代表一个玩家，每个属性都是一个具有以下形式的对象：

```
{ score: number, stillPlaying: boolean }
```

`score` 属性显然是玩家的当前得分。`stillPlaying` 属性在开始时为 `true`，并且会保持 `true`，直到客户端发出信号，表明玩家要么清空了棋盘，要么没有更多有效移动可用，此时该属性将变为 `false`。这个 `players` 对象中的两个对象以 PID（玩家 ID）作为键。本质上，这个对象及其子对象代表了任意时刻的“游戏状态”，至少从服务器的角度来看是这样。

服务客户端：Express 服务器

我们的客户端应用（将在下一章构建）需要由服务器提供服务，以便玩家可以在其浏览器中加载它。为了提供此功能，我们将使用 Express 库：

```
const app: Express = express();
app.use("/", express.static(path.join(__dirname, "../../client/dist")));
app.listen(80, () => {
console.log("BattleJong Express server ready");
});
```

这段代码看起来应该很熟悉，因为它本质上与你在 MailBag 应用中看到的代码相同。不过，对于 BattleJong，我们并没有定义 RESTful 接口，因此我们只需要静态中间件来提供 `client/dist` 目录的内容。
至此，我们有了一个监听 80 端口的 HTTP 服务器。接下来，我们需要设置`另一个`服务器，这次是用于 WebSocket 连接（是的，你完全可以从一个 Node 源文件中创建多个服务器！）。

处理消息：WebSocket 服务器与整体游戏设计

在深入代码之前，让我们从服务器的角度讨论一下游戏中的整体事件流程。从开始到结束，游戏中存在一个定义明确的事件序列以及相应的消息。图 10-2 展示了该序列的流程图。

![](img/491030_2_En_10_Fig2_HTML.png)

一个序列流程图。它解释了客户端如何发起玩家之间的游戏，以及客户端如何向服务器发送匹配或完成消息。

图 10-2
使 BattleJong 运行的整体事件序列流程

当客户端初始加载时，它会通过 WebSocket 连接到服务器。虽然就 WebSocket 而言，我们的代码在那时*必须*做什么，但代码会向客户端发送一条“已连接”消息。作为此消息的一部分，PID 也会被发送。客户端后续的所有消息都必须包含此 PID，因为服务器通过它来识别不同操作对应的正确玩家。
一旦有两个玩家连接，服务器会向双方发送“开始”消息。此消息包含一个打乱后的布局。我们稍后会详细讨论这一点。现在，只需知道这是客户端应该显示的牌面布局即可。
从那时起，客户端将发送以下两种消息之一：“match”或“done”。match 消息用于玩家匹配一对牌时。服务器需要知道 PID 以及玩家获得了多少分，因此这些信息是消息的一部分。在游戏过程中，此消息可以多次发送。
一旦玩家清空棋盘或没有更多有效移动，就会发送“done”消息。在这种情况下，服务器只需要知道 PID（因为它不关心棋盘是被清空还是无路可走），所以只发送这个信息。
一旦服务器检测到两个玩家都发送了 done 消息，它就会查看分数，并向双方发送获胜玩家的 PID。客户端将据此决定做什么（这将在下一章中介绍，但简而言之，会显示“你赢了”或“你输了”的消息）。

现在你已经了解了整体流程，让我们看看实现它的代码，至少是服务器端的代码。我们首先构建一个 `WebSocket.Server`：

```
const wsServer = new WebSocket.Server({ port : 8080 }, function(): void {
console.log("BattleJong WebSocket server ready");
});
wsServer.on("connection", (socket: WebSocket) => {
...有趣的内容在这里...
});
```

它甚至比 Express 更简单：实例化 `WebSocket.Server`（这要归功于 ws 库），并告诉它要监听的端口。这是我们需要做的最低限度。你也可以提供一个回调函数，在服务器就绪时执行，这里我用它来显示一条日志消息。

完成后，我们必须处理的关键事情就是前面讨论过的“connection”事件。你会记得，正是在这个事件内部，你需要为“message”事件挂载一个处理程序，而这正是“有趣的内容在这里”所指的（我只是觉得将这些代码与它所在的代码分开显示会更直观）：

```
socket.on("message", (inMsg: string) => {
const msgParts: string[] = inMsg.toString().split("_");
const message: string = msgParts[0];
const pid: string = msgParts[1];
switch (message) {
...更多有趣的内容在这里...
}
});
```

来自客户端或从服务器发送的每条消息都将采用“`<message>_<pid>_*`”的形式，其中 `<message>` 是接收或发送的消息，`<pid>` 是与每个玩家关联的唯一 ID（稍后会详细介绍），而 `*` 是附加数据（并非所有消息都需要）。
接下来，我将依次描述每条消息，并展示与之相关的代码。

消息：“match”

好的，游戏正在进行中，玩家们正在匹配牌。每当他们匹配一对牌时，必须通过一条形式为“`match_<pid>_<score>`”的消息告知服务器。处理此消息的代码是我们的 `switch (message)` 语句中的第一个 `case`：

```
case "match":
players[pid].score += parseInt(msgParts[2]);
wsServer.clients.forEach(
function each(inClient: WebSocket) : void {
inClient.send(`update_${pid}_${players[pid].score}`);
}
);
break;
```



客户端发送的分数会被添加到玩家当前分数中，具体做法是将该分数加到 `players` 对象中对应玩家的 `score` 属性上（请记住，这个对象的属性是通过 PID 作为键来索引的）。当然，发送这条消息的客户端自己知道自己的分数，但另一个玩家也需要被告知。为了简单起见，我们打算将分数广播给两个玩家，让他们各自做出相应的处理。

为此，我们必须遍历已连接客户端的连接。请注意，这里是 `WebSocket.Server` 实例的一个属性，而不是像此前的代码那样，是发起这条消息的特定客户端的 WebSocket。这很合理：WebSocket 服务器本身才应该知道所有已连接的客户端，而不是某个单独客户端的 WebSocket。对于每个客户端，遍历过程会提供该客户端的 `WebSocket`，这样我们就可以在每个客户端上调用 `send()` 方法，发送格式为 “`update_<pid>_<score>`” 的消息。客户端将接收该信息并相应地更新其显示（正如你将在下一章中看到的，两个玩家的分数会在各自屏幕上实时更新）。

消息：“done”

当任一玩家清空棋盘，或者棋盘上没有剩余有效移动（“死局”）时，会发送 “done” 消息，格式为 “`done_<pid>`”：

```
case "done":
players[pid].stillPlaying = false;
let playersDone: number = 0;
for (const player in players) {
if (players.hasOwnProperty(player)) {
if (!players[player].stillPlaying) {
playersDone++;
}
}
}
if (playersDone === 2) {
let winningPID: string;
const pids: string[] = Object.keys(players);
if (players[pids[0]].score > players[pids[1]].score) {
winningPID = pids[0];
} else {
winningPID = pids[1];
}
wsServer.clients.forEach(
function each(inClient: WebSocket) : void {
inClient.send(`gameOver_${winningPID}`);
}
);
}
break;
```

这里需要做的工作稍微多一些，但也不算太多。首先，发送此消息的玩家会被标记为已完成，方法是将 `players` 集合中与之关联的对象的 `stillPlaying` 属性改为 `false`。接下来，我们需要检查两个玩家是否都已完成。由于 `players` 是一个对象而不是数组，我们不能直接通过 `players[0]` 和 `players[1]` 来进行检查。相反，我们必须遍历该对象的属性。这就是 `for` 循环的用武之地。但我们必须小心，只查看对象自身定义的属性，而不是那些可能来自其原型的属性，这就是我们使用 `players.hasOwnProperty(player)` 的原因。之后，如果每个玩家的 `stillPlaying` 都是 `false`，就简单地递增 `playersDone` 即可。

如果我们完成了那个循环，并且 `playersDone` 等于 2，那么游戏就结束了。在这种情况下，就该确定赢家了！这很简单：我们获取 `players` 对象中键的数组，然后比较两者的分数，找出获胜玩家的 PID。最后，将 “`gameOver_<winningPID>`” 消息广播给两个玩家，我们的工作就完成了！

注意

眼尖的读者可能会注意到，在检查 `stillPlaying` 时的遍历，本可以采用与分数比较相同的方式来完成，从而避免遍历（反之亦然）。确实如此，我只是用了两种不同的方式，为你提供一些完成这些任务时可以考虑的不同方法。如果我是“真正”在编写这段代码，我想我两次都会使用 `Object.keys`，但正如互联网上常说的：YMMV（你的情况可能有所不同）。

完成 WebSocket 服务器

至此，我们的 WebSocket 服务器已经设置好，可以处理客户端可能发送的两条消息了，但在传递给 `wsServer.on("connection")` 语句的回调函数内部，还有一些工作要做（请记住，我们一直在看的内容都包含在那个回调函数里！）。

首先，我们必须生成我一直提到的 PID：

```
const pid: string = `pid${new Date().getTime()}`;
```

这里不需要什么花哨的东西；我们只需使用当前时间。接下来，我们需要向 `players` 对象中添加一个对象来表示这个玩家：

```
players[pid] = { score : 0, stillPlaying : true };
```

现在，服务器已经准备就绪。所以，下一步是通知用户他们的 PID，这通过发送一条 “`connected_<pid>`” 消息来完成：

```
socket.send(`connected_${pid}`);
```

最后，如果我们现在有两个玩家准备就绪，那么就可以开始游戏了！为此，会发送一条 “`start_<layout>`” 消息：

```
if (Object.keys(players).length === 2) {
const shuffledLayout: number[][][] = shuffle();
wsServer.clients.forEach(
function each(inClient: WebSocket) : void {
inClient.send(
`start_${JSON.stringify(shuffledLayout)}`
);
}
);
}
```

自然，我们需要广播这条消息，就像你之前看到的那样。但发送给两个玩家的是一个打乱后的布局，也就是棋盘上牌块的随机分布。这个随机布局是通过调用 `shuffle()` 函数生成的，而这正是我们在 BattleJong 服务器之旅的下一站（也是最后一站）！

关于牌块与棋盘布局

我之前提到过几次棋盘布局，但从代码的角度来看，这到底意味着什么呢？回想一下，我之前将麻将接龙的布局描述为多层堆叠的牌块。如果你想在代码中模拟它，可能不止一种方法，但最自然的或许就是使用多维数组。数组的第一个维度代表五层牌块中的一层，从最底层开始。第二个维度则代表每一行。第三个维度代表行中的一列，或者说一个特定的牌块。

换句话说，我们处理的其实就是五个网格叠放在一起。每一层的每个位置上，要么有牌块，要么没有。并且，就麻将以及由此衍生的 BattleJong 而言，一个牌块可以是 42 种类型之一。

但这稍微有点超前了。我们暂时还不需要担心类型；我们只需要关心哪些位置有牌块，哪些没有。为此，我们使用了 `layout` 结构，也就是我描述的那个多维数组：

```
const layout: number[][][] = [
[
[ 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0 ],
[ 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0 ],
[ 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0 ],
[ 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0 ],
[ 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 ],
[ 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0 ],
[ 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0 ],
[ 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0 ],
[ 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0 ],
],
[
[ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 ],
[ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
],
... 另外三层的数据 ...
];
```

为了节省篇幅，我只展示了前两层的数据，但另外三层只是更多的数组的数组。简单来说，看到 0 的地方就没有牌块，看到 1 的地方就有牌块。

当你查看这个布局时，如果你能在脑海中大致忽略掉那些 0，只尝试想象 1 的图案，并将其与本章开头展示的麻将布局进行比较，你应该就能开始理解整个布局是如何由这些层构建起来的了（请注意，我纯粹出于审美原因，对标准麻将布局做了一点改动——我喜欢完美的对称性！）。

这为我们提供了牌块的基本布局，但它并没有告诉我们哪些牌块（哪些 1）是哪种类型。为此，我们需要 `shuffle()` 函数。



洗牌
`shuffle()` 函数的目标是获取底层的布局数组（数组的数组！），并将所有 1 替换为对应麻将牌类型的其他值。我之前提到过，共有 42 种麻将牌类型，这是麻将的标准数量，所以我沿用了这个设定。当我们编写客户端代码时，你会发现有 42 个图像文件，分别命名为 `101.png`、`102.png`、`103.png`，以此类推。因此，我们在这里的目标是将布局中的每个 1 替换为 101、102、103 等值。

让我们看看具体如何实现：

```
function shuffle(): number[][][] {
const cl: number[][][] = layout.slice(0);
let numWildcards: number = 0;
const numTileTypes: number = 42;
for (let l: number = 0; l < cl.length; l++) {
const layer: number[][] = cl[l];
for (let r: number = 0; r < layer.length; r++) {
const row: number[] = layer[r];
for (let c: number = 0; c < row.length; c++) {
const tileVal: number = row[c];
if (tileVal === 1) {
row[c] = (Math.floor(Math.random() * numTileTypes)) + 101;
if (row[c] === 101 && numWildcards === 3) {
row[c] = 102;
} else {
numWildcards += numWildcards;
}
}
}
}
}
return cl;
}
```

在深入讲解之前，我想指出，这里使用的是美式洗牌法，这是一种纯随机的洗牌方式，可能会导致无解的牌局。在我们的场景中，这没问题，因为既然两位玩家都使用相同的布局，那么牌局是否有解并不重要，重要的是他们在公平的条件下进行游戏。

我们首先克隆 `layout` 数组。我们不希望修改原始数组，以防需要开始新游戏，所以克隆一份是必要的。接下来，我们允许布局中最多有四个万能牌。万能牌是可以匹配任何其他牌型的牌。有些麻将变体有万能牌，有些没有。我决定加入它们，但它们会像普通牌一样随机出现，这意味着并非每次洗牌都会产生带有万能牌的布局。但是，由于我不希望万能牌超过四个，我们需要跟踪随机选出了多少个万能牌（如果有的话）。

因此，实际的工作是通过遍历布局中的每一层，然后遍历每一层中的每一行，最后遍历每一行中的每一张牌（或列）来完成的。每当我们遇到一个 1，就需要随机选择一张牌！我们选择一个从 0 到 41 的随机数（`numTileTypes` 是 42，这给出了随机选择的上限，但不包含该上限），然后加上 101，得到一个与客户端上某张牌图像对应的值。

现在，如果选中的值是 101，那将是一个万能牌的值。在这种情况下，我们需要查看已经选出了多少个万能牌。如果我们已经达到了万能牌的数量上限，那么该值将被提升为 102，这样它就不再是万能牌了。

最后，返回未随机化的布局，然后像你之前看到的那样发送给客户端。

至此，我们已经拥有了一个 BattleJong 服务器，只差一个客户端就能组成一个完整的游戏了！

建议练习

为本章提出练习建议有点困难，因为我可能推荐的大部分内容都需要同时修改客户端。不过，这里有几个可以考虑的练习：

*   你能编写“裸” Node 代码来替代使用 Express 服务客户端吗？当然，你必须确保它不会与 WebSocket 服务器冲突，但这实际上并不像乍看起来那么难。

*   你能重新设计 `shuffle()` 函数，使其只产生可获胜的洗牌结果吗？你需要研究如何做到这一点（有多种方法），然后实现该算法。

总结
在本章中，我们构建了 BattleJong 方程中并不特别复杂的服务器端。在此过程中，你学习了 WebSockets，并开始锻炼你的游戏编程技能。
在下一章中，我们将处理游戏的客户端，并了解如何将其连接到服务器，以完成拼图，最终实现一个完整的双人游戏。

11. 娱乐时间：BattleJong，客户端

在上一章中，我们开始构建 BattleJong，我们的小型“社交”麻将游戏。现在，是时候深入并创建客户端了，大部分游戏代码都在这里。
让我们先谈谈我们要构建什么，这样你终于可以看到这个东西长什么样了！

我们要构建什么？

在上一章中，你看到了典型的麻将游戏是什么样子。BattleJong 看起来基本相同，但由于我是一个超级科幻迷，我会给它增添一些科幻色彩，如图 11-1 所示。

![](img/491030_2_En_11_Fig1_HTML.png)

一张古老中国游戏的截图。它有 107 个带有不同剪贴画的小方块，右侧是玩家的分数。

图 11-1
古老的中国游戏遇见未来！

这里的布局非常简单：左侧是你的游戏板，右上方是“控制”区域。控制区域将显示你当前的分数和对手当前的分数，下方还有根据游戏状态变化的消息。你也可以看到，我点击了最上面的牌，使其处于高亮状态。
实际上，这就是 BattleJong 客户端在视觉上的全部内容。

基本需求

鉴于上述的简洁性，需求都很直接：

*   通过访问服务器的 URL 在浏览器中加载客户端后，如果你是第一个玩家，你将处于“等待”状态，直到另一个玩家连接到服务器。

*   一旦另一个玩家连接，或者如果你是第二个连接的玩家，游戏将自动开始，游戏板出现在左侧。

*   你按照上一章讨论的麻将接龙基本规则进行游戏，直到牌局被清空或陷入死局。一旦发生任何一种情况，你将再次进入等待状态，直到你的对手也完成游戏。

*   一旦两位玩家都完成游戏，控制区域将显示获胜者。

*   点击一张牌（假设它是可用的），它会高亮显示。

仅此而已！

设置项目

设置这个项目很简单；大部分步骤你之前都见过并做过：

```
npm init (使用所有默认设置)
npm install --save-dev typescript@4.7.4
npx tsc -init
npm install webpack --save-dev@5.73.0
npm install webpack-cli –save-dev@4.10.0
npm install html-webpack-plugin --save-dev@5.5.0
npm install ts-loader@9.3.1 --save-dev
npm install style-loader@3.3.1 --save-dev
npm install css-loader@6.7.1 --save-dev
npm install html-loader@4.1.0 --save-dev
npm install url-loader@4.1.1 --save-dev
```

当然，你可以（而且可能应该，除非你想从头开始）下载本书的源代码包，并执行 `npm install` 来安装所有依赖项（初始化步骤已经为你完成）。
这里的一个新元素是 `url-loader` 依赖项，它是一个 Webpack 加载器。我们将在讨论 TypeScript 配置文件之后讨论它。

一些 tsconfig.json 的更改

该项目客户端的有效 TypeScript 配置文件是



```
{
"compilerOptions": {
"target": "es5",
"module": "commonjs",
"lib": [ "es2015", "es2017", "dom" ],
"jsx": "react",
"sourceMap": true,
"outDir": "./dist",
"strict": true,
"noImplicitAny": true,
"strictNullChecks": true,
"strictFunctionTypes": true,
"strictBindCallApply": true,
"strictPropertyInitialization": true,
"noImplicitThis": false,
"alwaysStrict": true,
"noUnusedParameters": true,
"noImplicitReturns": true,
"noFallthroughCasesInSwitch": true,
"baseUrl": "./",
"esModuleInterop": true,
"forceConsistentCasingInFileNames": true
},
"paths" : { "components/*" : [ "src/components/*" ] }
}
```

如果你将此配置与服务端版本进行比较，会发现它们几乎相同，大部分差异仅在于一个是客户端代码，另一个是服务端代码。
例如，这里的 `lib` 元素是必需的，以确保我们包含了与 ES2015、ES2017 以及浏览器 DOM 相关的库代码——当然，服务端并不需要这些。`jsx` 元素在客户端也是必需的，因为我们正在使用 React 构建应用，但服务端不需要。`baseURL` 选项对于客户端来说是必要的，以便在运行时能够解析依赖关系，同样，服务端也不需要它。最后，在这个例子中，我们有一个 `paths` 元素来告诉 Webpack 我们的 React 组件源文件在哪里，但在服务端，我们只需要 `include` 元素来指向 `src` 目录即可。

我在这里略过了一个差异，那就是 `noImplicitThis` 选项。如你所见，`strict` 被设置为 `true`，这意味着所有严格检查都已启用（正如我在前一章提到的，虽然显式启用每个检查并非错误，但其实是多余的）。然而，这个选项会导致 `socketComm.ts` 和 `state.ts` 中报告大量编译器错误，而且我没有找到一种干净的方式来启用它同时避免这些错误。所以，这就是我在前一章中提到的那种情况：需要禁用这个本来应该启用的选项。这也表明你完全可以单独启用或禁用某些检查，并且这些设置会覆盖 `strict` 设置。两者之间没有冲突，这很好，因为它让你能够对这些检查进行细粒度的控制。

**一些 webpack.config.js 的修改**

现在，让我们回到 Webpack，看看它的配置文件：

```
const HtmlWebPackPlugin = require("html-webpack-plugin");
module.exports = {
entry : "./src/code/main.tsx",
resolve : {
extensions : [ ".ts", ".tsx", ".js" ]
},
module : {
rules : [
{
test: /\.png$/,
use : { loader : "url-loader",
options : { limit : 65536, esModule : false, }
}
},
{
test : /\.xhtml$/,
use : { loader : "html-loader" }
},
{
test : /\.css$/,
use : [ "style-loader", "css-loader"]
},
{
test : /\.tsx?$/,
loader: 'ts-loader',
exclude : /node_modules/
}
]
},
plugins : [
new HtmlWebPackPlugin({ template : "./src/index.xhtml", filename : "./index.xhtml" })
],
performance : { hints : false },
watch : true,
devtool : "source-map"
};
```

除了一处之外，它与你之前在 MailBag 中看到的配置相同，但这一处非常有趣，那就是 `url-loader`，你在项目设置中看到的那个依赖项。
我们在这里必须回答的问题是：如何将 Webpack 会为我们打包的图像包含到项目中？事实证明，有几种方法，但我使用的是 `url-loader`。它的作用是将它找到的任何图像（注意匹配 .png 的 loader 测试）编码为 Base64，然后嵌入到最终的打包文件中。这很好，因为通常来说，这能带来更好的加载性能，因为浏览器无需打开新的连接到服务器来获取图像。它们已经存在于最初下载的内容中了！
这个模块还允许我们设置大小限制。在这里，对于任何大于 64k 的图像，Webpack 将使用 `file-loader`，这是它默认使用的加载器。这将按照浏览器通常的方式加载图像。
`esModule` 配置选项在这里至关重要，因为默认情况下，这个加载器会生成使用 ES 模块语法的 JS 模块。为了能够在我们的代码文件中导入图像，并将它们像其他任何代码模块一样对待——这正是我们想要做的，并且稍后也会这样做——我们需要将此选项设置为 `true`。否则，你会在 TypeScript 编译时遇到问题。

**添加库**

就库而言，这个项目不需要新的库，只需要 React（自然）和 normalize.css：

```
npm install normalize.css@8.0.1 --save
npm install react@18.2.0 --save
npm install react-dom@18.2.0 --save
```

这没花多长时间，对吧？

**添加类型**

与库一样，只需要少数几个 TypeScript 类型：

```
npm install @types/react@18.0.15 --save-dev
npm install @types/react-dom@18.0.6 --save-dev
```

这为我们提供了这个项目所能拥有的所有 TypeScript 优势，所以现在我们可以深入了解构成项目的文件了。

**源文件概览**

虽然不像服务端的单个源文件那样精简，但客户端需要处理的文件也不多：

*   **src/index.xhtml** – 我们的主入口点
*   **src/css/main.css** – 一个单独的样式表
*   **src/code/d.ts** – 一个我们稍后会深入探讨的文件，用于处理你尚未见过的 TypeScript 相关内容
*   **src/code/main.tsx** – 我们的主代码入口点
*   **src/code/socketComm.ts** – 包含通过 WebSockets 与服务端通信的代码
*   **src/code/state.ts** – 一个状态对象，就像在 MailBag 中一样（类似地，大部分有趣的代码都在这里）
*   **src/code/components/BaseLayout.tsx** – 同样与 MailBag 一样，是一个位于组件树顶部的 React 基础组件
*   **src/code/components/ControlArea.tsx** – 用于右上角控制区域的组件
*   **src/code/components/PlayerBoard.tsx** – 本质上是应用的主要组件，游戏面板所在之处

还有一个 `img` 目录，其中包含 42 个文件，分别命名为 `tile101.png`、`tile102.png`，依此类推。显然，这些是棋盘上使用的 42 张牌面图像。

**起点：index.xhtml**

与 MailBag 一样，一切从一个简单的 HTML 文档 `index.xhtml` 开始：

```

BattleJong

```

同样，与 MailBag 一样，这里没什么可看的，因为 React 将构建 UI，为此我们需要一些代码，这就引出了……

**真正的起点：main.tsx**

我们从 main.tsx 文件开始，其中有一些导入语句：

```
import "normalize.css";
import "../css/main.css";
```

与 MailBag 一样，我们希望样式方面有一个干净的基础，所以引入了 `normalize.css`。然后，我们应用特定的样式表 `main.css` 也被导入。该文件中没有很多样式定义，但我会在后续代码中遇到样式类时逐步介绍它们。

之后，导入 React：

```
import React from "react";
import { createRoot, Root } from "react-dom/client";
```



最后，`BaseLayout` 组件也是如此。
它将位于组件层级结构的顶端，
并包含所有子组件的状态：

```
import BaseLayout from "./components/BaseLayout";
```

并且，一旦全部导入完毕，就可以渲染我们的界面了：

```
const baseComponent: Root = createRoot(document.getElementById("mainContainer")!);
baseComponent.render();
```

在应用执行的这个阶段，你会看到基本的屏幕，
不过游戏面板最初是隐藏的（除非你是第二个连接到服务器的玩家），
所以它基本上是一个空屏幕。不过，
这总算是开了个头！
现在，让我们看看那个 `BaseLayout` 组件
为我们准备了什么。

基本布局：BaseLayout.tsx

`BaseLayout`
组件
以一些 React 导入语句开始，正如你对一个 React
组件所合理预期的那样：

```
import React, { Component } from "react";
```

然后，我们有三个应用导入，一个用于 `ControlArea`
组件，一个用于 `PlayerBoard`
组件，还有一个用于我们的状态对象代码：

```
import ControlArea from "./ControlArea";
import PlayerBoard from "./PlayerBoard";
import { createState } from "../state";
```

之后，就该构建组件了。它是这样开始的：

```
class BaseLayout extends Component {
state: any = createState(this);
```

我再次使用了与 MailBag 中相同的模式，即状态位于
最顶层的对象中，并且状态对象是通过调用
`createState()` 来构建的，
你稍后会看到这段代码。

接下来，我们遇到了 `render()` 方法：

```
render(): JSX.Element {
return (

);
}
```

注意 `render()` 的返回类型是 `JSX.Element`。这当然是
一个 React 类型，并且因为我们希望充分利用 TypeScript，
指定这个类型是个好主意。

所有内容都包含在一个 `<div>` 中，并且这个
`<div>` 应用了来自 `main.css` 的 `appContainer` 样式类，
具体如下：

```
.appContainer {
position : absolute;
height : 750px;
left : 50%;
top : 50%;
transform : translate(-50%, -50%);
border : 2px solid #0000ff;
border-radius : 10px 10px 10px 10px;
-moz-border-radius : 10px 10px 10px 10px;
-webkit-border-radius : 10px 10px 10px 10px;
display : grid;
grid-template-columns : 960px 300px;
-webkit-box-shadow : 0 0 25px 0 rgba(255, 200, 0, 0.75);
-moz-box-shadow : 0 0 25px 0 rgba(255, 200, 0, 0.75);
box-shadow : 0 0 25px 0 rgba(255, 200, 0, 0.75);
}
```

整个元素需要在水平和垂直方向上都居中，
这就是 `left` 和 `top` 值发挥作用的地方。
但这只有在 `position` 设置为 `absolute` 并且
元素定义了 `height` 时才有效，所以这两点都做到了。
然后，居中对齐拼图的最后一块是：平移变换。
这会将最顶层的 `<div>` 向左和向上移动一半的距离，
综合起来，就实现了我们想要的居中对齐。
我还应用了蓝色边框并圆角化，使其看起来更美观，
并在整个元素周围应用了投影（向所有四个方向延伸），
使其呈现出一种发光的黄色效果。
最后，`display` 设置为 `grid`，
并定义了两列，第一列用于游戏面板，第二列用于
控制区域。

说到游戏面板，它是层级结构中的下一个元素，
应用了 `playerBoard` 样式类，该类定义如下：

```
.playerBoard {
grid-column : 1 / 2;
}
```

正如你从之前的项目中了解到的，这会将这个 `<div>` 放入
第一列。然后，在这个 `<div>` 中放入一个
`PlayerBoard` 组件，并将状态对象传递给它。显然，我们稍后会
研究这个组件。

第二个子 `<div>` 是
第二列，也是控制区域所在的位置。它应用了以下
样式：

```
.controlArea {
height : 240px;
margin : 10px;
padding : 10px;
grid-column : 2 / 3;
border : 1px solid #000000;
border-radius : 10px 10px 10px 10px;
-moz-border-radius : 10px 10px 10px 10px;
-webkit-border-radius : 10px 10px 10px 10px;
}
```

在这种情况下，我不希望控制区域占据整个列，
所以我定义了一个 `height`。我还添加了一些
`margin` 和 `padding`，以防止
其内容紧贴边框（并在外边框和控制区域的边框之间
提供一些间距）。当然，我必须告诉网格布局这个元素在网格中的位置，
所以这一点已经完成了。最后，控制区域被赋予了一个带圆角的边框，
同样只是为了美观。
控制区域容纳了名副其实的 `ControlArea` 组件，
为什么不现在就深入了解一下呢？

反馈与状态：ControlArea.tsx

`ControlArea`
组件是
右上角的区域，用于显示分数，
以及在游戏生命周期的不同阶段显示消息。它
一点也不复杂，但确实引入了一个新的 React 概念：

```
const ControlArea = ({ state }: any) => (

```

这个 `React.Fragment` 是干什么用的？
嗯，你回想一下，`render()` 方法必须
始终返回一个单一的组件。当然，这个组件可以有
任意数量的子组件，但归根结底，返回的是一个单一的顶层
组件。但是，当你真正需要返回的
是一个组件列表时会发生什么？你将不得不找到某个
组件作为它们的父组件。虽然这通常很容易（并且经常
有很多选择，`<div>` 非常常见），但如果你能返回一个
组件列表而不向 DOM 添加额外的节点，那不是很好吗？因为请记住，
当你返回一个组件时，就会发生这种情况：HTML 将被
生成并添加到 DOM 中。而且有时，事情并没有那么简单：
请记住，你添加到层级结构中的每个组件都有一个 `render()` 方法，并且所有这些方法都必须
返回一个单一的组件。

为了说明这一点，想象一下你试图渲染一个普通的旧 HTML
表格，并且你创建了一个 Table 组件以及一个嵌套在 `Table` 组件下的 `TableHeader` 组件用于表头。HTML
表格通常有多个列标题，所以 `TableHeader` 组件
可能看起来像这样：

```
const TableHeader = () => (
Column 1
Column 2
Column 3
);
```

希望你能看到问题所在：你会遇到编译器警告（或
错误，取决于设置），因为你试图从 `render()` 返回多个项目
（请记住，当像这样使用函数式组件方法时，`render()` 是隐式的）。
如果你尝试将所有 `<th>` 元素包裹在
一个 `<div>` 中，这可以解决编译器问题，但会导致无效的 HTML，
因为在表格的那个位置 `<div>` 是无效的。所以，这不是一个好的解决方案。
这就是 `React.Fragment` 的用武之地。它充当父组件，但与 `<div>`（以及大多数
其他组件）不同，它本身不输出任何 HTML。它严格来说是一个
用于子组件的容器。在这种情况下，我有一个 `<div>` 元素列表，
以及一些我想返回的 `<br>` 元素，
本质上，它只是这样一个元素列表，所有元素都处于层级结构中的同一级别。在这里使用 `React.Fragment`
非常有意义。

分数

以下是放入 `React.Fragment` 内的第一批子元素：

```
Your score:
{state.scores.player}

Opponent score:
{state.scores.opponent}

```

这两个分数
总共使用了四个元素，每个标签两个，每个实际分数两个。
标签向左浮动并指定了特定宽度，以便
紧随其后的包含分数的 `<div>` 元素能够整齐对齐。
分数当然来自状态，具体来说是 `scores` 属性。但我们稍后会讲到这个。

游戏状态消息

虽然分数始终存在，但
可以出现在它们下方的消息却不是，并且它们会变化。所以，我们将
再次使用你在 MailBag 中看到的一些条件渲染，
第一个可能显示的消息是当你等待对手加入时看到的内容：

```
{ state.gameState === "awaitingOpponent" &&
Waiting for opponent to join
}
```



想必您已经猜到，状态对象的 `gameState` 属性告诉我们游戏当前处于何种状态。我们可能正在等待对手、正在游戏中、因棋盘无路可走或已清空而等待游戏结束，或者游戏已经结束。第一种状态是等待对手，因此会显示相应的提示文字，正如您所见。

当棋盘无路可走时，我们会再次显示一条合适的消息：

```
{ state.gameState === "deadEnd" &&

您已无步可走。

等待对手完成游戏。

}
```

类似地，当棋盘被清空时，我们会向玩家表示祝贺，因为这非常了不起：

```
{ state.gameState === "cleared" &&

恭喜！

您已清空棋盘！等待对手完成游戏。

}
```

最后，当游戏结束时，我们会告知玩家，同时显示由服务器确定的获胜者是谁：

```
{ state.gameState === "gameOver" &&

游戏结束。

{ state.gameOutcome }

}
```

正如我所说，这个组件并不复杂，内容不多。但下一个组件才是大部分操作发生的地方，这很自然，因为它是游戏实际进行的地方！

操作发生的地方：PlayerBoard.tsx

`PlayerBoard` 组件就是您在屏幕左侧看到的内容，也是玩家进行游戏的地方。像往常一样，它从一些导入语句开始：

```
import React, { CSSProperties, ReactElement } from "react";
```

哦，看，我们有两个新的导入项：`CSSProperties` 和 `ReactElement`。请记住它们，我们很快就会看到它们的使用，届时我会解释它们的具体含义。

不过在此之前，我们有一系列导入语句，准确来说是 42 个，这个数字应该能让你联想到什么：

```
import tile101 from "../../img/tile101.png";
import tile102 from "../../img/tile102.png";
...还有 40 个...
```

没错，每个图片对应一个导入！您还记得，Webpack 会将我们的图片作为 Base64 编码的字符串包含在最终打包文件中，并将它们封装在模块定义中。这就是我们能够在这里导入它们的原因。导入图片可能看起来很奇怪——我同意这确实很奇怪！——但从本质上讲，此时它们*就是*代码，我们将像使用代码一样使用它们。但是，在此之前，我们必须解决一个小问题，这就涉及到了 `d.ts` 文件。

快速绕道：自定义类型定义

每当你看到一个 d.ts 文件——在 TypeScript 中你会经常看到它们——这意味着开发者已经为用 JavaScript 编写的 API 提供了额外的类型信息。这使得 TypeScript 能够发挥其作用，确保类型被正确使用以及提供其他所有功能。这与另一种替代方案形成对比：用 TypeScript 重写 API。想象一下，如果你想使用 jQuery，但没有可用的 TypeScript 版本。只要你拥有它的声明文件，你仍然可以在 TypeScript 中使用它，并享受其提供的所有检查（以及 IDE 中的 IntelliSense）功能。

注意

你经常会看到 `index.d.ts` 而不是 `d.ts`。任何 `*.d.ts` 文件都是 TypeScript 声明文件，全名更多是程序员驱动的约定，而非硬性规则，所以存在一些变体是正常的。

这一切都与图片导入有关。如果你没有这个 `d.ts` 文件，你会发现 tsc 会将每个导入标记为错误，提示找不到该模块。从技术上讲，你仍然可以使用 `require()` 语法来导入它们，但在所有地方都使用 `import`，却只为图片使用 `require()` 会显得很不美观，所以我认为最好让它以理想的方式工作。解决这个问题的方法是为 TypeScript 声明一个模块，这正是我们在 `d.ts` 文件中找到的内容：

```
declare module "*.png" {
const value: any;
export = value;
}
```

现在，TypeScript 将知道图片文件（实际上是以 .png 结尾的任何模块名）是有效的模块。代码将编译通过，一切都会按预期工作。
还记得 definitelytyped.org 吗？如果你去那里，在搜索引擎中随机查找一个模块，当你进入该模块的 NPM 页面时，你应该会在某处看到一个链接，指向文件导出的位置。点击该链接，你应该会在文件列表中看到某种 `*.d.ts` 文件。通过这种方式，你可以查看你想要使用的任何 JavaScript 模块提供的类型信息。

回到代码！

回到 `PlayerBoard` 组件的代码，我们首先通过函数式方式构建组件：

```
const PlayerBoard = ({ state }: any) => {
```

请注意，这里我需要为 state 对象指定 `any` 类型，否则，由于开启了 `noImplicitAny` 检查，我会收到编译器警告（在 MailBag 中并非如此）。

接下来，我们有一些定义方块元数据的变量：

```
const tileWidth: number = 72;
const tileHeight: number = 88;
const tileShadowWidth: number = 11;
const tileShadowHeight: number = 11;
```

为了在屏幕上正确排列方块，我们需要知道它们的宽度和高度。但我们还需要知道每个方块投影的宽度和高度，因为棋盘将通过重叠这些投影来构建。

接着，我们还有两个表示元数据的变量：

```
const xAdjust: number = 10;
const yAdjust: number = 36;
```

这些变量用于将方块的排列向右和向下微调，使方块在左侧列中居中，并且不会紧贴顶部和左侧的边框。

之后，我们有一个数组，稍后渲染时，它将包含每个方块对应的组件：

```
const tiles: ReactElement[] = [ ];
```

这里的问题在于确定类型（我们必须这样做，因为 `noImplicitAny` 检查不允许我们选择类型或显式使用 `any`，而为了获得最大的 TypeScript 优势，通常应尽可能避免使用 `any`）。您很快就会看到，我们将为每个方块渲染一个 `<img>` 元素。我们将用这些元素填充 `tiles` 数组。那么，合适的类型是什么？
答案是 `ReactElement` 类。
该类的实例是虚拟 DOM 元素，代表 DOM 元素（如 `<img>`）、React 组件或片段的实例。`ReactElement` 描述的是您在屏幕上实际看到的内容，而组件则位于其上一层：单个组件甚至可以由多个 `ReactElement` 实例组成。
您可以粗略地将 `ReactElement` 视为面向对象语言中的基类，因为您通常可以通过一个类型为基类的变量来引用一个更具体的对象。例如，在 Java 中，类型为 `Object` 的变量可以引用任何其他类型的对象，因为 `Object` 是 Java 中所有其他类的基类。`ReactElement` 并不完全相同，因为它不是面向对象的关系，但您可以有效地将其视为如此，这正是 `tiles` 数组的类型可以是 `ReactElement`（更准确地说，是它们的数组）的原因，并且我们稍后可以在其中放入 `<img>` 实例，而 TypeScript 不会对类型提出异议。

最后，我们还有两个变量：

```
let xOffset: number = 0;
let yOffset: number = 0;
```

不过，这些不是元数据；它们在整个渲染过程中用于确定方块的位置。

渲染过程

接下来是渲染过程，它从以下代码开始：

```
for (let l: number = 0; l < state.layout.length; l++) {
xOffset = xOffset + tileShadowWidth;
yOffset = yOffset - tileShadowHeight;
const layer: number[][] = state.layout[l];
```



整体流程是：我们将遍历布局中的各个图层（这些图层可以在我们稍后会看到的 state 对象中找到，但目前只需理解它就是从服务器传递过来的布局，形式与上一章所见相同）。然后，对于每个图层，我们遍历其中的行。接着，对于行中的每个图块，我们将其渲染出来。`xOffset` 和 `yOffset` 会使每个图层的图块向右和向上稍微偏移，偏移量足以让图块覆盖之前渲染的图块，从而在棋盘上呈现出正确的视觉效果。

接下来，从布局中提取图层数据后，我们遍历其中的行：

```
for (let r: number = 0; r = 0; c--) {
let tileVal: number = row[c];
```

对于每一行，我们遍历其中的图块，并获取每个图块的值。然后，根据这些值执行一些逻辑：

```
if (tileVal > 0) {
const xLoc: number = ((c * tileWidth) - (c * tileShadowWidth)) + xOffset + xAdjust;
const yLoc: number = ((r * tileHeight) - (r * tileShadowHeight)) + yOffset + yAdjust;
```

首先，只有大于零的值才会被渲染，因为零表示给定网格位置没有图块，而负一表示该文件已被清除。因此，我们需要确定图块的放置位置。每个图块都将采用绝对定位，所以我们需要计算 x 和 y 坐标（在样式术语中即 `left` 和 `top`）。由于我们实际渲染的是一个网格，计算过程很直接。对于 `xLoc`，它是列号（变量 c）乘以图块宽度，从而得到一行水平排列的图块。然后，由于我们希望图块重叠，必须考虑图块阴影，因此减去阴影宽度乘以列号。接下来，需要考虑网格的 3D 效果。为此，每个图层将其中的图块向上和向右稍微偏移，这就是 `xOffset` 的作用。最后，在确定位置后，需要确保整个图块网格远离左上角边框，因此加上 `xAdjust`。垂直位置 `yLoc` 的计算方式相同，但使用的是图块和阴影的高度，并以行号作为乘数。

现在，我提到每个图块都将采用绝对定位，这正是之前导入的 `CSSProperties` 的用途：

```
const style: CSSProperties = {
position : "absolute",
left : `${xLoc}px`,
top : `${yLoc}px`
};
```

这里要解决的问题是，当我渲染 `<img>` 标签时，它们都会有相似的样式定义，只是 `xLoc` 和 `yLoc` 的值不同。因此，将其作为一个公共元素（即一个公共对象）是合理的，正如这里所做的那样。然而，正如你很快会看到的，`style` 属性的值不能只是一个字符串，甚至不能是一个普通的 JavaScript 对象。它必须是 `CSSProperties` 实例，这就是这里使用该类型以及需要导入它的原因。但抛开类型不谈，它实际上只是一个对象，除此之外并无特殊之处。

接下来，我们必须考虑图块可能因被选中而高亮的情况。这是通过为其应用样式类来实现的。我们知道，如果图块的值大于 1000，则必须高亮显示，因此：

```
let className: string = "";
if (tileVal > 1000) {
className = "highlightTile";
tileVal = tileVal - 1000;
}
```

当然，我们图块的值编号为 101–142，因此为了显示正确的图块，需要从 `tileVal` 中减去 1000。

现在，关于应用的 `highlightTile` 样式类，其定义如下：

```
.highlightTile {
-webkit-filter : drop-shadow(0px 0px 50px #ff0000)
contrast(150%) saturate(200%);
filter : drop-shadow(0px 0px 10px #ff0000)
contrast(150%) saturate(200%);
}
```

我向元素应用了红色投影，但没有水平和垂直偏移，并设置了较大的模糊半径，从而产生边缘发光的效果。我还提高了对比度和饱和度，使其更加突出。这是一种实现高亮效果的简单方法，但相当有效。

最后的关键步骤是实际渲染图块：

```
const key = l.toString() + r.toString() + c.toString();
switch (tileVal) {
case 101 : tiles.push(<img key={key} style={style} className={className} src={tile101} onClick={() => state.tileClick(l, r, c)} alt="" />); break;
case 102 : tiles.push(<img key={key} style={style} className={className} src={tile102} onClick={() => state.tileClick(l, r, c)} alt="" />); break;
...还有 40 多个...
}
```

第一行是必需的，因为请记住，在 React 中，当你有一系列重复组件时（例如在列表中），每个组件都需要有一个唯一的 `key` 与之关联。在这里，唯一键是图层（l）、行（r）和列（c）的拼接。这确保了我们将要渲染的每个 `<img>` 都有唯一的 `key`，从而让 React 满意。
对于 42 种图块类型，我们在 `switch` 中都有对应的 `case`。除了 `src` 属性的值不同之外，它们都相同。在这里，你可以看到 `CSSProperties` 的 `style` 对象是如何使用的，以及 `src` 如何指向其中一个导入的图像模块（看吧，我告诉过你我们会像使用代码一样使用它们！）。每个图块还获得了 `className`，除了可能高亮的图块外，其他图块的 `className` 都是空字符串。最后，每个图块都有一个 `onClick` 处理程序，该处理程序调用 state 对象中的 `tileClick()` 方法，并传入图块的图层、行和列号。我们将在关于 state 对象的部分中讨论这一点。哦，还必须定义 `alt` 属性，以避免编译器警告（至少在我选择的 IDE 中避免 IDE 警告）。
一旦所有图块都被推入 `tiles` 数组，我们就可以最终返回这个（隐式）`render()` 方法的输出：
`return (<React.Fragment>{ tiles }</React.Fragment>);`
再次强调，`React.Fragment` 被用作返回的唯一组件，但现在它有一个子元素，即 tiles 数组。React 会忠实地识别出我们希望数组中的所有元素都成为 `React.Fragment` 的子元素，这样就可以了。

注意

坦白说，导入语句和 switch 语句让我感到困扰，因为通常认为每种写 42 次是冗余编码，我同意这一点！然而，我找不到像 Java 中那样通过星号导入在一行中导入所有图像的方法，也找不到在 `<img>` 标签中动态命名图块的方法。`src` 的类型不是字符串，因此简单的拼接行不通，我也找不到动态引用它的方法（也许可以尝试类似 `const s: any = tile[tileVal];` 这样的方式）。也许你比我更聪明，能想出解决办法，如果你做到了，我不介意听听——你可以教我点东西！——但有时没有优雅的解决方案（至少没有明显的方案），所以你只能做你必须做的事。

与服务器通信：socketComm.ts

接下来，让我们看看 `socketComm.ts` 源文件，它包含通过 WebSocket 与服务器通信的代码。文件开头有一个导入语句：

```
import React from "react";
```

实际上，这个导入仅用于 TypeScript 的目的——如果这是纯 JavaScript，则不需要——而需要它的地方就在下一行：

```
export function createSocketComm(
inParentComponent: React.Component
) {
```

与你在 MailBag 中看到的 state 对象（以及你将在*这个*项目中接下来看到的 state 对象）非常相似，由于绑定需求，需要一个函数来返回一个对象，供其余代码使用。传入的参数是一个 `React.Component`，这就是我们需要导入的原因：以便能够指定此参数的类型（与此对比，MailBag state 对象中 `createState()` 方法的参数没有指定类型，因此那里不需要这个导入）。

接下来，是时候连接到服务器了：



```
const connection: WebSocket = new WebSocket("ws://localhost:8080");
```

浏览器提供了 `WebSocket` 对象
（假设使用的是较新版本：IE11+、Edge 18+、Firefox 11+、
Chrome 78+、Safari 13+、Opera 64+），我们的应用只需要一个
指向服务器的实例，并使用 `ws` 协议前缀。
当然，你可以根据需要更改此 URL，只要
服务器也相应更改即可。这行代码建立了与服务器的通信，
前提是服务器正在监听。

接下来，为 WebSocket 对象挂载一个事件监听器，以便在连接打开时
记录一条消息：

```
connection.onopen = () => {
console.log("与服务器的连接已打开");
};
```

在这个实例中，我们只需要做这些，所以没什么可多看的。
此外，以某种方式处理错误是件好事，因此接下来挂载了
该事件处理程序：

```
connection.onerror = error => {
console.log(`WebSocket 错误: ${error}`)
};
```

由于错误恢复本身可以成为一个完整的话题，我选择了
简单的方式，只确保错误被记录下来。尽管这个 API 相对简单，
但我认为这已经足够了。

处理服务器发送的消息

现在，我们进入核心部分：处理游戏中不同时刻可能从服务器
发送的各种消息。为此，我们设置了一个事件处理函数：

```
connection.onmessage = function(inMessage: any) : void {
console.log(`WS 收到: ${inMessage.data}`);
const msgParts: string[] = inMessage.data.split("_");
const message: string = msgParts[0];
```

首先，需要注意的是，在此函数中接收到的内容是一个
对象。对我们来说最重要的是，这个对象有一个 `data` 属性。这是
从服务器发送的字符串消息。
在记录接收到的消息后，消息被分解成
其组成部分。消息的第一部分是一条特定的消息。
我知道你现在正在摇头——我意识到这很令人困惑！让我试着澄清一下：客户端 WebSocket
从服务器接收一条消息，`inMessage` 参数
就代表这条消息。我们称之为 WebSocket 消息。但是，在这个
WebSocket 消息字符串内部，包含一条与游戏本身相关的消息，
这是应用程序定义的，因此你可以称之为游戏消息。

这个函数主要关注的就是这条游戏消息，
因为接下来会使用一个 switch 语句：

```
switch (message) {
case "connected":
this.state.handleMessage_connected(msgParts[1]);
break;
case "start":
this.state.handleMessage_start(JSON.parse(msgParts[1]));
break;
case "update":
this.state.handleMessage_update(
msgParts[1], parseInt(msgParts[2])
);
break;
case "gameOver":
this.state.handleMessage_gameOver(msgParts[1]);
break;
}
}.bind(inParentComponent);
```

服务器可以发送的四条游戏消息中的每一条都会被转发
到状态对象中的相应方法，以执行与每条消息相关的实际工作，
我们将在下一节中查看这些方法。这些调用会附带 WebSocket 消息
字符串中游戏消息部分之后的信息，这些信息是每条消息特有的。
除了 `update` 消息外，
都只发送一条信息，因此它是之前调用 `split()` 产生的数组中的第二个元素。
对于 `update`，
会发送两条信息。
最后，因为我们需要所有这些都在 `BaseLayout`
组件的上下文中执行，所以这个 `onmessage` 事件
处理函数被绑定到了 `inParentComponent`。

向服务器发送消息

这个源文件中的最后一段代码是一个用于向服务器发送消息的简单方法：

```
(createSocketComm as any).send = function(inMessage: string): void {
console.log(`WS 发送: ${inMessage}`);
connection.send(inMessage);
};
```

实际上就这么简单！假定调用者已经构建了一条有效的消息，
而 WebSocket 实例上暴露的 `send()` 方法就是发送它所需的全部。没有比这更简单的了！

至此，`socketComm.ts` 中的 `createSocketComm()` 函数
已经完成，只差一个关键点：

```
returncreateSocketComm;
```

这是该函数的最后一行。它允许调用者
保存对该对象的引用，这是以后能够调用
`send()` 方法所必需的。

主要代码：state.ts
好了，现在我们来到构成 BattleJong 的最后一个源文件，
也是大部分实际工作所在的地方：`state.ts`。与
MailBag 一样，这段代码负责构建一个对象，
该对象将包含存储在 BaseLayout 组件中，然后向下流动到任何需要它的子组件的应用程序状态。
作为此对象一部分暴露的方法负责以某种方式改变状态，
但在这个应用中，这实际上意味着它最终包含了
核心游戏逻辑的很大一部分，因为该逻辑最终会改变状态，
所以将其放在这里也是合乎逻辑的。

像我们大多数模块一样，它从一些导入开始：

```
import React from "react";
import { createSocketComm } from "./socketComm";
```

React 是显而易见的——不导入 React 本身，我们构建 React 应用就无从谈起！——而 `socketComm`，你当然知道，是我们与服务器通信的方式。

几个用于良好度量的接口

接下来，我们找到几个接口。请注意
这些接口位于 `state.ts` 所代表的 TypeScript 模块中，
但它们并不在最终构建并用于应用其余部分的状态对象中：

```
interface ISelectedTile { layer: number,
row: number, column: number, type: number }
interface IScores { player: number, opponent: number }
```

第一个，`ISelectedTile`，
是描述当前选中方块的对象定义。它包含识别一个
方块所需的所有信息（层、行和列），并且还包含方块的类型，
你很快就会明白为什么需要这个。
`IScores`
接口描述了一个存储玩家和远程对手当前分数的对象。
这两个接口都用于避免代码重复：没有它们，
我们需要在这个文件的代码中复制粘贴这些类型定义几次——除非我们想完全跳过类型定义——这两种选择通常都不是好主意。

状态对象的开始

现在，终于到了开始构建状态对象本身的时候了。
这非常像 MailBag 中的状态对象，从一个函数开始：

```
export function createState(
inParentComponent: React.Component
) {
return {
```

我们返回一个对象字面量，我通常喜欢先放置所有对象字段
（或属性），而这也正是我们首先看到的：

```
layout : [ ]
```

你回想一下，服务器在游戏开始时会将棋盘布局发送给每个
客户端。这就是存储该布局的地方。但这里出现了一些新东西，
因此，我认为是时候……



# 快速绕行：TypeScript 类型断言

与许多面向对象语言一样，类型转换有时是必要的。通俗来说，类型转换是指将一个类型的值赋给声明为另一种类型的变量。如果你从未见过这种操作，可能会觉得奇怪，但在面向对象语言的语境下，这是合理的。

假设你定义了一个名为 `Shape` 的类。然后你又定义了一个名为 `Circle` 的类，它继承自 `Shape`。

面向对象理论告诉我们，由于继承关系，所有 `Circle` 实例同时也是 `Shape` 实例。因此，你可以有一个声明为 `Shape` 类型的变量，指向一个 `Circle` 类型的对象。在某些情况下，类型转换还有更多内容，但就我们这里的目的而言，这些足以让你理解基本概念。

不过，类型转换并不仅仅涉及对象和类。你也可以对基本类型进行转换。例如，在大多数语言中，一个 `double` 类型的变量可以引用一个 `int` 值，因为 `double` 能够完全包含 `int` 的值。

在 TypeScript 中，这些情况被称为类型“断言”，但其本质与类型转换相同。这纯粹是一种编译时机制，在运行时没有任何效果（它不进行特殊的类型检查、数据重组或任何类似操作），它是你作为程序员告诉编译器的一种方式：“听着，我比你更了解这个类型，所以相信我，它就是这样的。” 有时这是必要的，因为尽管 `tsc` 很强大，但它并不总能确定引用的类型，而且有时你很难向它说明清楚。

`layout` 属性就是这种情况。第一个问题是，由于这是对象字面量定义的一部分，这意味着冒号已经用于分隔属性名和其值，因此无法附加类型。换句话说，这样写是行不通的：

```
layout: number[][][] : []
```

由于两个冒号的含义模糊，这会产生编译器错误。因此，从纯粹的语法角度来看，我们需要其他方法。这就是将尖括号放在值前面的用武之地。这告诉 `tsc`：“这个值是指定的类型，不管你知不知道！” 在这里，你知道从服务器传递过来的 `layout` 是一个三维数字数组，所以我们需要在这里表达相同的类型。

另一个问题是，在这种情况下，TypeScript 无法知道该值的类型。没有类型转换，它只知道这是一个数组，但不知道数组的元素是什么。是的，理论上我们可以将其定义为 `any[][][]`，但由于这是对象字面量中的一个属性，我们仍然需要类型转换语法。

请注意，TypeScript 中还有第二种类型转换形式：使用 `as` 关键字。这行代码也可以写成：

```
layout : [] as number[][][]
```

这两种形式在*技术*上没有区别——它们含义相同——所以这取决于个人偏好。但是，请注意，在 `.tsx` 文件中，你*必须*使用 `as` 关键字，因为尖括号方法在与 TypeScript 一起用于 JSX 时可能会产生语法错误。

> **注意**
>
> 总的来说，似乎大多数 TypeScript 开发者都倾向于使用 `as` 关键字方法。我是个老 Java 程序员，所以我的大脑会自动想到尖括号。底线是这取决于你，但坚持使用 `as` 关键字方法可能会让你与大多数其他 TypeScript 开发者保持一致。

# 回到代码！

现在，回到 `state.ts` 中的代码，我们还有更多属性需要在 state 对象上声明：

```
selectedTiles : [ ]
```

这个属性（再次使用类型转换，其类型是之前定义的接口）用于存储选中的图块。

接下来，我们有一个用于保存分数的属性：

```
scores : { player : 0, opponent : 0 }
```

之后，我们有一个使一切正常工作的关键属性，它告诉我们游戏处于什么“状态”：

```
gameState : "awaitingOpponent"
```

游戏在任意时刻可以处于五种状态之一：“`awaitingOpponent`”（当你是第一个连接到服务器的玩家，正在等待另一个玩家连接时）、“`playing`”（显然，游戏正在进行时）、“`deadEnd`”（当你的棋盘无路可走时）、“`cleared`”（当你清空棋盘时）和“`gameOver`”（当两个玩家都已清空棋盘或无路可走，并且已确定获胜者时）。这个 `gameState` 值会随着各种事件的发生而变化，主要用于在控制区域显示相应的消息。

下一个属性在游戏结束时需要用到：

```
gameOutcome : ""
```

当服务器告诉客户端哪个玩家获胜时，将设置此值。

说到玩家，每个玩家都有一个唯一的 ID，正如你在上一章中看到的，我们需要将其存储在 state 中：

```
pid : ""
```

下一个属性是我们的 `socketComm` 对象：

```
socketComm : createSocketComm(inParentComponent)
```

请注意，其类型是 `Function`，因为调用 `createSocketComm()` 返回的实际上就是函数。

最后，我们需要跟踪玩家清除一个图块所花费的时间，或者更准确地说，跟踪自上次匹配以来经过的时间：

```
timeSinceLastMatch : 0
```

这些属性代表了使 BattleJong 运行所需的所有状态（加上那个奇怪的 `socketComm` 实例，它本身并不是*状态*）。

# 消息处理方法

在属性定义之后，我们发现了一系列简单的方法，这些方法是从 `socketComm` 代码中调用的，用于响应服务器可能发送的消息，首先是 `connected` 消息的处理函数：

```
handleMessage_connected : function(inPID: string) : void {
this.setState({ pid : inPID });
}.bind(inParentComponent),
```

收到此消息时，我们需要做的就是将发送给客户端的玩家 ID 存储在 state 中，所以这个处理非常简单。

下一个处理程序用于 `start` 消息，当第二个玩家连接到服务器并且游戏开始时发送：

```
handleMessage_start: function(inLayout: number[][][]): void {
this.setState({
timeSinceLastMatch : new Date().getTime(),
layout : inLayout,
gameState : "playing"
});
}.bind(inParentComponent),
```

我们需要一个初始时间，以便确定匹配第一对图块所需的时间。当然，我们也需要存储从服务器发送过来的布局。最后，`gameState` 需要转换到 `playing` 状态。所有这些在 state 中设置的结果是，棋盘现在将出现，服务器完成的洗牌会显示相应的图块，这是因为 React 看到了 state 的变化，并且 `PlayerBoard` 组件对其做出了反应。

我们需要处理的下一条消息是 `update`，每当任一玩家清除一个图块时发送：

```
handleMessage_update:
function(inPID: string, inScore: number) : void {
if (inPID !== this.state.pid) {
const scores: IScores = { ...this.state.scores };
scores.opponent = inScore;
this.setState({ scores : scores });
}
}.bind(inParentComponent),
```

此方法接收更新所针对的玩家的玩家 ID 以及该玩家的新分数。因此，我们需要查看消息是否针对当前玩家。如果不是，则克隆 `scores` 属性，更新对手的分数，并将 `scores` 对象设置回 state，从而导致屏幕更新。请注意，如果 `update` 消息是针对*本*玩家的，则无需执行任何操作，因为分数已经更新，你很快就会看到相关代码。

最后一条消息用于游戏结束时：

```
handleMessage_gameOver: function(inPID: string) : void {
if (inPID === this.state.pid) {
this.setState({ gameState : "gameOver",
gameOutcome : "**** 你赢了！ ****" });
} else {
this.setState({ gameState : "gameOver",
gameOutcome : "运气不好，你输了 :(" });
}
}.bind(inParentComponent),
```



我们只需要根据玩家 ID，判断服务器指定的获胜玩家是否就是当前玩家。如果是，就在状态对象的 `gameOutcome` 属性中设置“你赢了”的消息；否则，设置“你输了”的消息。一旦 React 触发更新，该消息就会显示在屏幕上。

关键函数：tileClick( )

现在，我们来看 BattleJong 中最长、可能也是最复杂（尽管仍然不算过于复杂！）且至关重要的核心代码，即每次点击牌时都会调用的函数：

```
tileClick : function(inLayer: number, inRow: number,
inColumn: number) : void {
```

`tileClick()` 方法接收玩家点击的牌所在的层、行和列。这就是它完成工作所需的全部信息。但是，在开始真正的工作之前，需要进行一些简单的排除检查：

```
if (this.state.gameState !== "playing") {
return;
}
```

在 `gameState` 变为“`playing`”或“`gameOver`”之前，棋盘是不可见的。但在后一种情况下，我们不希望玩家能够点击牌，所以如果 `gameState` 不是“`playing`”，我们就提前退出。

接下来，我们需要判断一张牌是否*可以*被选中：

```
if (!this.state.canTileBeSelected(inLayer, inRow, inColumn)) {
return;
}
```

`canTileBeSelected()` 是一个辅助函数，它根据麻将规则告诉我们一张牌是否空闲。现在，让我们跳转到这个函数。

辅助函数：canTileBeSelected( )

这个函数的完整代码如下：

```
canTileBeSelected : function(inLayer: number, inRow: number, inColumn: number): boolean {
return
(inLayer == 4 ||
this.state.layout[inLayer + 1][inRow][inColumn] <= 0
) &&
(inColumn === 0 || inColumn === 14 ||
this.state.layout[inLayer][inRow][inColumn - 1] <= 0 ||
this.state.layout[inLayer][inRow][inColumn + 1] <= 0
);
}.bind(inParentComponent),
```

这里的判断很简单：

*   如果牌在最顶层（第 4 层）**或者**其上方没有牌
*   **并且**如果牌在第一列（0）或最后一列（14）**或者**其左侧和右侧都没有牌
*   **那么**它是空闲的，**否则**它不是

此时，我们知道这张牌可以被选中，因此可以开始真正的工作，首先克隆布局（因为我们要修改它）：

```
const layout: number[][][] = this.state.layout.slice(0);
```

接下来，我们需要查看选中的牌是什么，以及它的类型：

```
const currentTileValue: number = layout[inLayer][inRow][inColumn];
```

我们需要确定这一点，因为接下来要进行这个检查：

```
if (currentTileValue <= 0) {
return;
}
```

这可以防止玩家尝试选择空白区域。

之后，我们需要从状态中获取一些其他值：

```
const scores: IScores = { ...this.state.scores };
let gameState: string = this.state.gameState;
let timeSinceLastMatch: number = this.state.timeSinceLastMatch;
let selectedTiles: ISelectedTile[] = this.state.selectedTiles.slice(0);
```

我们需要克隆 `scores`，因为我们可能会更新它。同样，`gameState` 也可能会改变（如果玩家清空棋盘或陷入死局），所以也要获取它。为了确定玩家在匹配一对牌时（如果这是点击的第二张牌）能获得多少分，我们需要知道花费了多长时间，因此需要 `timeSinceLastMatch`。最后，无论如何，`selectedTiles` 中的值都会发生变化，所以现在也将其克隆。现在完成所有这些操作，只是为了让后面的代码更简洁，并消除一些冗余。

完成这些后，真正的逻辑就可以开始了。首先，我们需要处理玩家点击的牌已经被高亮的情况。在这种情况下，我们希望取消高亮。当一张牌被高亮时，其牌类型值会增加 1000，所以这是基本的检查：

```
if (currentTileValue > 1000) {
layout[inLayer][inRow][inColumn] = currentTileValue - 1000;
for (let i: number = 0; i < selectedTiles.length; i++) {
const selectedTile: ISelectedTile = selectedTiles[i];
if (selectedTile.layer == inLayer &&
selectedTile.row == inRow &&
selectedTile.column == inColumn
) {
selectedTiles.splice(i, 1);
break;
}
}
} else {
layout[inLayer][inRow][inColumn] = currentTileValue + 1000;
selectedTiles.push({ layer : inLayer, row : inRow,
column : inColumn, type : currentTileValue });
}
```

首先，我们还原该值，使其回到基本的牌类型值（101–142）。接下来，我们需要将其从 `selectedTiles` 数组中移除。由于这是一个数组而不是键控对象，我们别无选择，只能检查数组的所有成员；找到具有被点击牌的层、行和列值的那个元素；然后使用 `splice()` 将该元素移除。这段代码有多种编写方式，但我选择直接遍历数组元素以找到匹配项，然后在找到时跳出循环（我选择这种方式没有特别的原因，只是觉得对我来说最简单）。
`else` 分支处理牌之前未被高亮的情况。在这种情况下，我们将牌类型值增加 1000 以表示其被高亮，然后将一个对象推入 `selectedTiles` 数组，用于记录这张牌。

处理完高亮后，我们现在需要检查是否选中了两张牌，如果是，我们还有更多工作要做：

```
if (selectedTiles.length === 2) {
if (selectedTiles[0].type === selectedTiles[1].type ||
selectedTiles[0].type == 101 ||
selectedTiles[1].type == 101
) {
```

如果两张牌的类型匹配，或者其中任何一张是万能牌（101），那么这就是一对匹配的牌。发生这种情况时，我们首先必须通过在 `layout` 中将它们的牌类型设置为 –1 来清除这对牌：

```
layout[selectedTiles[0].layer][selectedTiles[0].row]
[selectedTiles[0].column] = -1;
layout[selectedTiles[1].layer][selectedTiles[1].row]
[selectedTiles[1].column] = -1;
```

回想一下，当 `PlayerBoard` 组件看到牌类型为 –1 时，它不会在给定位置渲染任何内容。

接下来，是时候计算玩家能获得多少分了：

```
let calculatedPoints: number = 10;
const now: number = new Date().getTime();
const timeTaken: number = now - timeSinceLastMatch;
const numHalfSeconds: number = Math.trunc(timeTaken / 500);
calculatedPoints -= numHalfSeconds;
if (calculatedPoints <= 0) {
calculatedPoints = 1;
}
scores.player += calculatedPoints;
timeSinceLastMatch = now;
```

其工作方式是，玩家匹配一对牌时起始得分为 10 分。然后，每过半秒减去 1 分。但我们想友好一点，所以玩家至少总能获得 1 分。最后，更新玩家的分数（这就是为什么你在前面看到的“`update`”消息处理程序中的逻辑是这样的），并将新时间记录在 `timeSinceLastMatch` 中，以便从此刻开始为下一次匹配计时。

接下来，我们必须通过一条 `"match"` 消息让服务器知道发生了什么：

```
this.state.socketComm.send(
`match_${this.state.pid}_${calculatedPoints}`
);
```

服务器需要知道玩家 ID 和玩家获得了多少分，因此构造了这条消息。

处理完这些之后，下一个任务是检查棋盘是否已被清空或陷入死局。为此，使用了另一个辅助函数：

```
const anyMovesLeft: string = this.state.anyMovesLeft(layout);
```

辅助函数：anyMovesLeft( )

`anyMovesLeft()` 函数有点复杂，所以让我们将其分解成易于理解的小块：

```
anyMovesLeft : function(inLayout: number[][][]): string {
let numTiles: number = 0;
const selectableTiles: number[] = [ ];
for (let l: number = 0; l < 5; l++) {
for (let r: number = 0; r < 16; r++) {
for (let c: number = 0; c < 16; c++) {
const tileVal: number = inLayout[l][r][c];
if (tileVal > 0) {
numTiles += 1;
if (this.state.canTileBeSelected(l, r, c)) {
if (tileVal === 101) {
return "yes";
}
selectableTiles.push(tileVal);
}
}
}
}
}
```



请记住，我们现在需要检查的是克隆后的 `layout` 数组，因为状态中的 `layout` 属性尚未更新，这就是为什么它被传递给 `anyMovesLeft()` 函数。进入该函数后，首要任务是获取所有空闲方块的列表。为此，我们需要遍历整个 `layout`——请记住它是一个三维数组。因此，我们在这里使用了嵌套循环——并对每个元素调用 `canTileBeSelected()` 函数。

现在，如果某个方块被判定为空闲，并且它是一个通配符，那么我们就自动知道棋盘没有陷入死局，因为通配符可以匹配任何其他类型的方块。而且，由于我们开始时拥有偶数个方块，并且它们总是成对移除，这意味着至少还剩下两个方块。因此，肯定至少还有一步可走，我们可以立即返回“`yes`”来短路这个函数。

否则，该方块会被推入 `selectableTiles` 数组以供进一步检查。这个检查从一个简单的判断开始：

```
if (numTiles === 0) {
return "cleared";
}
```

显然，如果根本没有方块，那么就不可能再有剩余步数了！这种情况意味着玩家刚刚清空了棋盘，所以我们通过返回值“`cleared`”来告知调用者。顺便说一句，这应该能清楚地解释为什么这个函数不能简单地返回布尔值 true 或 false：因为实际上有三种可能的结果！可能还有一步可走，可能因为死局而无步可走，也可能因为棋盘被清空而无步可走。调用者需要区分这些结果，因此这里返回的是一个字符串。

此时，我们知道仍然存在可选的方块，并且我们知道没有通配符（即，没有*可选的*通配符——可能仍有一些不可选的）。因此，下一步技巧是查看是否存在任何匹配。

你最初的想法可能是需要遍历这个数组，并将每个元素与其他所有元素进行比较，以找到至少一个匹配。当然，这样做是可行的。但有一种更高效的方法：

```
const counts: number[] = [];
for (let i: number = 0; i < selectableTiles.length; i++) {
if (counts[selectableTiles[i]] === undefined) {
counts[selectableTiles[i]] = 1;
} else {
counts[selectableTiles[i]]++;
}
}
```

首先，统计每种方块类型出现的次数。这里使用了一个关联数组，意味着方块类型成为了数组元素的键。完成这一步后，检查是否还有剩余匹配就变得非常简单：

```
for (let i: number = 0; i < counts.length; i++) {
if (counts[i] >= 2) {
return "yes";
}
}
```

就是这样！如果数组中的任何元素的值大于或等于 2，那就意味着还有匹配可以完成，因为请记住，我们已经检查过这些方块是可选的。

如果在数组中没有找到这样的值，则返回最终可能的返回值：

```
return "no";
```

所以，回到 `tileClick()` 中的代码，既然我们知道了是否还有剩余步数，就可以相应地采取行动：

```
switch (anyMovesLeft) {
case "no":
gameState = "deadEnd";
this.state.socketComm.send(`done_${this.state.pid}`);
break;
case "cleared":
scores.player += 100;
gameState = "cleared";
this.state.socketComm.send(`match_${this.state.pid}_100`);
this.state.socketComm.send(`done_${this.state.pid}`);
break;
}
```

`anyMovesLeft()` 返回“`no`”表示棋盘陷入死局，因此 `gameState` 转换到该状态，并通知服务器该玩家已完成。返回值“`cleared`”表示棋盘已被清空，在这种情况下，除了转换 `gameState` 并告知服务器玩家已完成之外，我们还会给予玩家一个分数奖励。请注意，我们必须在此处发送*两条*消息，因为服务器也需要知道分数奖励。不过，并没有专门用于此的消息；我们只是通过“`match`”消息告诉服务器发生了另一次匹配。从技术上讲，是否真的发生了匹配并不重要。服务器只需要知道要添加的分数，因此我们可以强制该消息承担双重职责。

现在，所有这些逻辑都是用于处理一对方块被选中的情况，但如果这次点击方块的事件是未匹配对中的第二个方块呢？嗯，这就是开头 `if` 语句的 `else` 分支发挥作用的地方：

```
} else {
layout[selectedTiles[0].layer][selectedTiles[0].row]
[selectedTiles[0].column] = layout[selectedTiles[0].layer][selectedTiles[0].row]
[selectedTiles[0].column] - 1000;
layout[selectedTiles[1].layer][selectedTiles[1].row]
[selectedTiles[1].column] = layout[selectedTiles[1].layer][selectedTiles[1].row]
[selectedTiles[1].column] - 1000;
}
```

在这种情况下，我们只需要将这两个方块的方块值恢复到 101–142 的范围，就完成了。

无论我们刚刚处理的是匹配对还是未匹配对，现在两个方块要么被清除，要么被取消选中，因此需要将它们从 `selectedTiles` 中移除：

```
selectedTiles = [ ];
```

只剩下一件事要做，但它绝对关键：

```
this.setState({
gameState : gameState,
layout : layout,
selectedTiles : selectedTiles,
scores : scores,
timeSinceLastMatch : timeSinceLastMatch
});
```

到目前为止，`tileClick()` 中的所有代码都没有改变状态，但这必须发生，否则屏幕上的内容不会改变！因此，快速调用 `setState()` 来处理它。我在这里也不想引入任何条件更新；我认为直接更新所有可能已更改的内容（无论是否实际更改）会更简单。
至此，我们的 BattleJong 之旅就完成了！

建议练习

游戏的一大优点是，你总可以对其进行扩展，而且永远不会缺少可做的事情。我将提出几点建议，有些相对简单，有些则更具挑战性（因此作为学习体验也更有用）：

*   引入“攻击方块”的概念。选择现有的一种方块类型，并将其声明为“攻击”类型，就像处理通配符一样。当玩家匹配到两个这样的方块时，他们获得一次“攻击”。有了它，玩家可以点击一个按钮（你将添加到控制区域），该按钮会向服务器发送一条消息，然后服务器将其发送给对手。结果是对手损失 50 分，并且，比如说，会重新添加四对方块。这很讨厌，但很符合 BattleJong 中“战斗”的部分！我建议为此使用 Material-UI，但也许你应该尝试为 React 寻找另一个不同的 UI 库，以获得一些其他经验？

*   增加玩家每局游戏最多可以洗牌五次的功能。这通常是麻将接龙实现的一部分。它允许玩家至少几次摆脱死局。

*   提供备用的方块图案集，让玩家选择自己喜欢的。你需要准备 X∗42 个方块图形，其中 X 是你想提供的图案集数量。



**总结**
在本章中，我们构建了 BattleJong 的客户端，使其成为一款完整的游戏。你进一步了解了 Webpack，特别是如何处理图片，并看到了 WebSocket 等式中的客户端部分。当然，你也获得了一些基础游戏设计的经验，但在构建游戏时这几乎是不可避免的，不是吗？！
在下一章——也是最后一章——中，我们将探讨最后一个主题，一个在现代应用开发中扮演重要角色的内容：使用容器（特别是 Docker）进行应用部署。

12. 将开发之船驶入港湾：Docker

在构建完 MailBag 和 BattleJong 之后，是时候探讨另一个在现代应用开发中非常普遍的主题，用于解决应用分发问题：Docker。在本章中，你将了解什么是 Docker，以及什么是容器化（通用概念），你还将学习如何将我们在过去四章中构建的两个应用通过 Docker“打包”起来，以便快速、轻松地分发给其他开发者（甚至可能是最终用户）。

容器与容器化简介
在讨论容器之前，我们先来谈谈虚拟机，即 VM。
虚拟机本质上是对真实物理计算机的模拟。你有一台实际的计算机，它被视为虚拟机的“宿主机”，然后在这台宿主机之上，你运行着某种类型的虚拟机监控程序。这听起来可能有点循环定义，但虚拟机监控程序是一个允许虚拟机在其上运行的实体。换句话说，它是虚拟机与其运行的物理宿主机之间的一个抽象层。虚拟机监控程序的工作是将物理机的资源——CPU、内存等——分配给在其上运行的虚拟机（当然也包括宿主机操作系统），这些虚拟机我们称之为“客户机”。
虚拟机监控程序有两种类型：托管型虚拟机监控程序和硬件虚拟机监控程序。区别在于，托管型虚拟机监控程序运行在宿主机操作系统之上，而硬件虚拟机监控程序则运行在操作系统之下。主要区别在于性能：硬件虚拟机监控程序提供的性能远优于托管型虚拟机监控程序。
然而，无论哪种类型，一个关键的考虑因素是虚拟机方法本质上非常笨重。我的意思是，它涉及大量开销，因为请记住，虚拟机本质上是对一台机器的模拟。没错，它模拟了一切：*包括硬件*。在任何给定的物理硬件上，无论虚拟机监控程序类型如何，由于这个原因，你能在其上运行的虚拟机数量都会受到限制，并且性能永远*无法*达到非虚拟机环境下的水平。
容器试图避免这种“笨重”的问题，转而采用资源消耗更轻的方式，以便更高效地利用物理机的资源，并在更多运行中的应用之间共享，从而使物理机能够做更多事情。
与虚拟机相比，容器执行的是操作系统级别的虚拟化。这是通过抽象所谓的“用户空间”（即你的应用程序运行的地方）来实现的。容器不会发生模拟。相反，它们实际上与宿主机操作系统*共享*内核空间。但在其他大多数方面，容器看起来就像虚拟机，因为它们代表了一个隔离的用户空间，你的应用程序可以在其中运行。通过这种方式，你可以运行许多容器，每个容器都有自己的用户空间，但共享宿主操作系统的内核资源。这是一种比虚拟机高效得多的方法，并且允许在给定的宿主机系统上运行更多的容器。
关于容器的一个关键点是，它们允许你不仅打包你的应用程序，还打包其运行时环境。是的，这意味着像 Java 应用程序的 JDK 和 Node 应用的 JavaScript 库（更不用说 Node 本身了！）这样的东西，但它也意味着底层的操作系统环境。当你创建一个容器时，你从一个称为镜像的蓝图开始。这个镜像几乎总是从一个操作系统开始，然后向其添加内容，逐步构建成最终的镜像。所以，如果你想打包你的 Node 应用程序，你还需要在容器中打包一个它将运行的 Linux 版本（例如）。你可以将镜像视为操作系统文件系统在某个时间点的快照，但它不是你宿主操作系统的快照，而是用于逐层构建镜像的一系列步骤的结果快照。
容器运行起来就像它们是硬件上唯一的操作系统。在容器中运行的任何东西都不知道它们处于一个共享系统上，就像虚拟机一样，但它仍然只是宿主机系统上的一个进程，而不是一个完全模拟的计算机及其之上的操作系统，并且它不像虚拟机那样通过虚拟机监控程序运行。
容器与镜像的关系是：镜像是蓝图，而容器是镜像的一个实例。你可以把它想象成类与对象的关系：类本质上是用于构建该类实例（我们称之为对象）的蓝图。
这带来了容器可能最重要的好处：一致的运行时环境，且没有虚拟机的开销。宿主机操作系统大多无关紧要（关于跨平台容器有一些注意事项，例如在 Linux 宿主机上运行 Windows 容器，反之亦然）。只有容器内的东西才重要，也只有容器内的东西才会影响该容器中应用程序的功能。你可以更改宿主机操作系统，并且知道容器内的东西仍然是你最初构建的相同环境，因此一切都会像往常一样工作，无需担心因宿主机更改而导致故障。
容器的另一个好处是它们启动速度快，在大多数情况下几乎是瞬间完成，这使得它们易于扩展。如果你有一个在容器中运行的应用程序，并且其负载开始变得过重，那么相对快速且容易（假设你的应用程序代码允许）地启动更多容器，其中运行着你的应用实例来分担负载。
容器功能内置于 Linux 中已有多年，但直到 Docker 的出现——它使得处理这项技术变得容易得多——才开始获得广泛关注。



主角登场：Docker
在 Linux 上使用“裸”容器……体验并不愉快。要让它们正常工作可能很复杂，管理所有可能从中生成的镜像和容器更是如此。虽然可行，但在很长一段时间里，由于难度较大，容器化技术并未得到广泛应用。你必须处理 Linux 的两个关键特性：控制组（cgroups）和命名空间（namespaces）。它们涉及内核如何将进程及其资源分组、隔离并作为一个单元进行管理，以及限制给定进程所能看到的内容。如果这听起来有点技术性和复杂性，嗯，事实确实如此！即使对于精通 Linux 的人来说，这也可能变得棘手。

这一切随着 Docker 的引入而改变，Docker 是一家名为——毫不意外——Docker 公司的产品！简单来说，Docker 就是一组工具，它使得从命令行构建镜像、创建容器以及管理所有内容（包括与远程镜像仓库交互）变得容易。有一段时间，Docker 是 Linux 独有的技术，但近年来情况发生了变化，你现在可以在所有主流操作系统上使用 Docker。

Docker 有三个主要组件：

*   **Docker 守护进程** – 这是一个在宿主机上运行的后台进程，负责各种任务，包括容器的管理、构建、运行和分发。它负责与底层的容器化能力交互，也就是那些手动处理起来不太有趣的部分。

*   **Docker 客户端** – 这是一个你与之交互的命令行界面（CLI），它代表你向守护进程发出调用。客户端与守护进程相结合，使得底层容器化能力的人机界面更加易于使用。

*   **Docker Hub** – 由 Docker 公司维护的公共镜像注册表。使用 Docker Hub 完全是可选的，如果你愿意，甚至可以自己搭建一个，但它非常常用。无论哪种情况，它都是一个镜像仓库，你可以轻松地从其中拉取镜像来“启动”容器（“spin up”是从镜像创建容器时的常用说法）。

一旦你安装了 Docker，你将主要与 Docker 客户端（或许还有 Docker Hub）进行交互。那么，让我们来看看如何安装它，以便我们可以开始摆弄所有这些玩意儿！

安装 Docker
安装 Docker 的方式因操作系统而异，因此我无法在此详述所有可能变体的安装过程。不过，我可以告诉你，在 Windows 上，它只是一个常规的应用程序安装（假设你运行的是 Windows 10——旧版本的 Windows 设置起来会更复杂一些），而在 Linux 上，只需安装少量软件包即可。

你需要记住的网址是：[`https://docs.docker.com/install/`](https://docs.docker.com/install/)。这是官方的 Docker 安装页面。在那里，你会找到针对各种系统安装 Docker 的说明。请访问该页面并按照适用于你系统的说明进行操作。

完成后，最后一步是测试 Docker 是否正在运行并可供你使用。为此，打开命令提示符并执行以下命令：

```
docker info
```

此时，无论你使用什么操作系统，你向 Docker 发出的命令在所有系统上都是相同的。你应该会看到一堆信息输出，其中大部分对你来说可能还意义不大（不过你很聪明，我相信你能弄懂很多！）。图 12-1 是你可能看到的示例（实际数据可能因你的系统而异）。

![](img/491030_2_En_12_Fig1_HTML.png)

输出窗口的截图。来自 `docker info` 命令的信息转储提供了 Docker 安装后的一组数据。

图 12-1
执行 `docker info` 命令的输出

如果你没有看到这个，那么请花点时间重新查看你系统的安装说明，确保在继续之前拥有一个可靠的 Docker 环境。当然，你会看到不同的值，但只要输出的是看起来合理的信息而不是错误，那就一切正常。

你的第一个容器：当然是“Hello, World！”了！

好了，Docker 已经安装好并准备就绪，我们能用它做什么呢？按照谈论编程中几乎所有事物时的惯例，我们将从启动一个“Hello, World！”容器开始。幸运的是，Docker Hub（由 Docker 运营的中央公共镜像仓库）正好提供了这样一个镜像！我们可以通过一个简单的命令将镜像拉取到本地机器并用它来创建一个容器：

```
docker run hello-world
```

继续执行该命令，几秒钟后，你应该会看到类似图 12-2 的内容向你致意。

![](img/491030_2_En_12_Fig2_HTML.png)

输出窗口的截图。`docker run hello-world` 命令及其确保 Docker 成功安装的输出。

图 12-2
Docker 的 hello-world，已启动并运行！

正如我所说，这自动为你做了几件事，事实上，它所做的部分工作就是输出，嗯，*精确地输出了它做了什么*！这很有帮助，不是吗？
现在，如果你再次执行该命令，你会发现这次更快了，这是因为镜像已经从 Docker Hub 下载并存储在你的系统上，所以可以跳过这一步。相反，Docker 几乎立即启动了一个新容器。简而言之，`docker run` 命令就是你启动新容器的方式。

关键 Docker 命令快速概览
对于大多数 Docker 工作，只需要少数几个命令。更多内容属于更高级的 Docker 功能，由于这仅作为介绍，大部分内容将不会涉及。但我们现在来看看基础知识。

列出镜像

如何知道你的系统上有哪些可用的镜像和容器？嗯，这很简单：

```
docker images
```

这将列出所有下载到你系统上的镜像。图 12-3 显示了尝试第一个示例后可能的样子。

![](img/491030_2_En_12_Fig3_HTML.png)

输出窗口的截图。`docker images` 命令提供了关于仓库、标签、镜像 ID、创建日期和大小的数据。

图 12-3
系统上的镜像列表

列出容器

列出容器也同样简单：

```
docker ps
```

该命令模仿了 Linux 的 `ps` 命令，它显示你的容器，但只显示*正在运行*的容器。在这个示例容器完成其工作后，它会立即关闭。因此，你不会在那里看到它列出。然而，该容器在某种意义上仍然存在，你可以通过给前面的命令添加一个选项来查看它：

```
docker ps -a
```

图 12-4 显示了结果，如果你一直跟着操作，应该会看到两个处于 Exited 状态的容器。

![](img/491030_2_En_12_Fig4_HTML.png)

输出窗口的截图。`docker ps -a` 命令及其显示的容器 ID、镜像、命令、时间、状态、端口和名称。

图 12-4
系统上未运行的容器

启动（和停止）容器

如果你愿意，可以再次启动一个容器：

```
docker start 
```

然而，对于这个 hello-world 容器，当你这样做时什么也不会发生，容器会立即退出。它似乎只在最初运行时显示那些有用的信息。

你也可以停止一个正在运行的容器：

```
docker stop 
```



顺便提一句，此时你可能会意识到，手动输入 Docker 生成的容器 ID 很快就会变得很烦人（而且，你之前也看到我写了 `<container_id_or_name>`，这暗示着你可以使用默认 ID 之外的其他方式）。幸运的是，Docker 还会为每个容器生成一个名称，正如你在 `ps` 输出中看到的那样（看到它生成的名称往往还挺有趣的！）。不过，更人性化的做法是自己给它起个名字，你可以通过一个选项来实现：

```
docker run --name MyAwesomeContainer hello-world
```

现在你应该能看到一个具有指定名称的容器，之后你就可以用它来进行交互了。
你还应该知道，在使用 ID 时，你可以输入从开头开始的、足够唯一的部分 ID。例如，你可以在这里输入 70b 而不是输入整个 ID，这样也能生效（理论上，只输入 7 应该也行，但作为一般规则，我建议至少输入三个字符以确保唯一性）。在我看来，提供名称是整体上更好、更简单的方法，这样你意外操作错误容器的可能性会更小（至少理论上是这样！），但我的那位目光敏锐的技术编辑提醒了我 ID 缩短的方法，这很值得提一下，所以请记得今晚离开时给技术审校赫尔曼小费！

删除容器和镜像

你可能想在某个时候清理这些容器，有一个命令可以做到：

```
docker rm 
```

如果容器正在运行，Docker 不会允许你删除它，除非你先停止它。

同样地，你也可以删除镜像：

```
docker rmi 
```

与容器类似，Docker 不允许你删除被容器使用的镜像，无论该容器是否正在运行，所以你需要先清理容器。

拉取镜像

如果你想下载一些镜像，但不立即基于它们启动容器，该怎么办？这很简单：

```
docker pull hello-world
```

现在，如果该镜像尚未存在于你的系统中，它就会被下载下来（如果已存在，且最新版本比你的系统版本更新，Docker 会尝试更新它）。之后，你可以像之前一样执行 `docker run` 来启动容器。
你也可以将镜像推送到仓库，但我们稍后会讲到。

搜索镜像

虽然我认为通过网页访问 Docker Hub 来查找镜像要容易得多，你可以在 [`https://hub.docker.com/`](https://hub.docker.com/) 上进行，但你也可以直接从命令行搜索镜像：

```
docker search hello-world
```

这会返回一个包含许多镜像的列表，这些镜像的名称中都包含字符串 “hello-world”。

附加到容器

有时，你会想把容器当作虚拟机来使用并登录进去。为了演示这一点，我们需要一个会持续运行的容器，所以我们用 Nginx 来做：

```
docker run -d -p 8080:80 --name my_nginx nginx
```

`-d` 选项会将终端会话与容器“分离”，使其在后台运行（假设容器内的程序不会立即退出）。你会回到命令提示符，但容器会继续运行。`-p` 选项用于暴露网络端口。这里，我们指定容器内的端口 8080 应该被暴露为主机网络接口上的端口 80。
执行此命令后，运行 `docker ps`，你应该会第一次看到一个正在运行的容器。

现在，有了一个正在运行的容器，我们可以继续附加到它：

```
docker exec -it my_nginx /bin/bash
```

在这里，你可以看到几件事。首先，`-i` 选项保持 STDIN 打开，以便可以与之交互。`-t` 选项分配一个新的伪 tty 终端会话。最后的 `/bin/bash` 是在容器启动后执行的命令。这三者结合起来，结果就是你“进入”了容器内部。此时你看到的命令提示符是容器*内部*的命令提示符。继续做一些 bash 操作（例如 `ls`），你应该会注意到你看到的内容与你的主机操作系统不同（不过，如果你使用的是 Ubuntu，那么看起来会非常相似）。执行 `exit` 命令，你就会回到你实际的命令提示符。

查看容器日志

最后，无需附加到容器，你就可以查看容器内部产生的日志：

```
docker logs my_nginx

这里，“日志”包括所有路由到标准输出的内容，除非容器内部有特定的配置。
至此，你已经掌握了使用 Docker 的大部分基础知识。但所有这些都基于现有的镜像。那么如何创建你自己的镜像呢？我们现在就来！

创建你自己的镜像
现在，尽管我希望你此时已经觉得 Docker 很酷了，但如果我们能自己创建镜像，它会更加有用，不是吗？让我们动手试试看！

首先，我们需要一些东西放进容器里。那么，我们先创建一个非常简单的 Node 应用。开始，创建一个目录——命名为 `dockernode`——然后在该目录中初始化一个新的 NPM 项目：

```
npm init
```

接受所有默认设置。接下来，添加 Express：

```
npm install –save express
```

最后，创建一个 server.js 文件，并将以下代码放入其中：

```
const express = require("express");
const app = express();
app.get("/", (inRequest, inResponse) => {
inResponse.send("I am running inside a container!");
});
app.listen("8080", "0.0.0.0");
console.log("dockernode ready");
```

此时，你可以启动这个小服务器：

```
node server.js
```

你应该能够通过 `http://localhost:8080` 访问它。当然，它返回的 “I am running inside a container!” 目前还是个弥天大谎！所以，让我们继续，让它变成真的！
为此，我们必须向项目中添加另一个文件：`Dockerfile`。是的，文件名就是如此！`Dockerfile` 是一个告诉 Docker 如何构建镜像的文件。简单来说，它基本上是一系列 Docker 会执行的命令，就好像你是用户，在容器内部执行一样。几乎任何有效的 bash 命令都可以放入其中，还有一些 Docker 特有的命令。Docker 会按照文件中命令出现的顺序执行它们，而容器在结束时的状态就成为了最终的镜像。

所以，对于这个例子，我们需要在这个 `Dockerfile` 中放入以下内容：

```
FROM node:10
WORKDIR /usr/src/app
COPY package*.json ./
COPY server.js ./
RUN npm install
EXPOSE 8080
CMD [ "node", "server.js" ]
```

第一个命令 `FROM` 是一个 Docker 特有的命令（实际上是唯一必需的命令），它告诉 Docker 基础镜像是什么。所有镜像都必须基于某个现有的镜像。如果你想“从零开始”，通常你能做到的最接近的方式是选择一个仅包含操作系统的镜像。然而，在这个例子中，由于我们使用的是 Node，我们可以从一个包含操作系统，并且其上已经安装了 Node 的镜像开始。或者，我们可以从一个像 `ubuntu` 这样的镜像开始，然后在 `Dockerfile` 中放入安装 Node 的命令（`apt-get install nodejs`），最终我们也会得到一个与此基本相同的镜像。但让我们偷个懒，直接用现成的吧！

注意



镜像可以附加标签，你可以*大致*将其理解为版本号。这里，我们告诉 Docker 要使用名为 `node` 的最新镜像，该镜像包含 Node v10.x。标签是特定于镜像的，因此你需要查阅 Docker Hub（或你正在使用的任何仓库）来了解给定镜像的标签含义。

接下来的命令 `WORKDIR` 实际上可能完成两件事。首先，如果指定的目录不存在，它会创建该目录。然后，它执行相当于 `cd` 到该目录的操作，使其成为后续命令的当前工作目录。
接下来，使用了两个 `COPY` 命令。这是另一个 Docker 命令，用于将内容从主机的源目录复制到镜像文件系统中的目标目录。该命令的格式是 `COPY <src> <dest>`，因此这里我们表示要将主机当前工作目录（应为项目目录）中所有名为 `package*.json`（即 `package.json` 和 `package-lock.json`）的文件以及我们的 `server.js` 文件，复制到镜像的当前工作目录（即由 `WORKDIR` 命令创建的目录）。
之后，我们必须想象自己正在执行这些命令。如果有人给了我们这个 Node 项目，我们接下来需要安装 `package.json` 中列出的依赖项。因此，使用了 Docker 的 `RUN` 命令，它告诉 Docker 执行后面的任何命令，就像我们在命令提示符下自己执行一样（因为请记住，`Dockerfile` 本质上就是这样！）。此时你已经了解 `npm install` 了，所以完成此操作后，应用程序运行所需的所有代码都已存在于镜像中。

现在，在这种情况下，我们需要暴露一个网络端口；否则，我们的主机系统（更不用说任何其他远程系统）将无法访问容器内的 Node 应用。只需告诉它要暴露哪个端口即可，该端口显然需要与代码中指定的端口匹配。

最后，我们想要指定一个在容器启动时执行的命令。文件中只能有一个这样的命令，但我们几乎可以做任何想做的事情。这里，我们需要执行相当于 `node server.js` 的命令，就像我们手动测试应用程序时那样。`CMD` 命令允许我们做到这一点。该命令的格式是一个字符串数组，其中第一个元素是可执行文件，其余所有元素都是要传递给它的参数。

创建好该文件后，就该构建镜像了！这只需要一个简单的命令调用：

```
docker build -t dockernode .
```

执行此操作，你应该会看到类似图 12-5 的执行过程。

![](img/491030_2_En_12_Fig5_HTML.png)

输出窗口的截图。docker space build space dash t docker node 命令显示了镜像下载和容器移除的更新信息。

图 12-5
构建 dockernode 示例镜像

注意

如果你在 Windows 下执行此操作，看到的内容可能与这里描述的有一些不同。但无论如何，至少看起来应该相似，你可以利用自己到目前为止获得的经验和知识来判断是否有任何问题。一般来说，错误应该相当明显，而其他一切与这里显示的内容不会有太大差异。

现在，如果你执行 `docker images`，应该会看到 `dockernode` 镜像。如果看到了，你可以基于它启动一个容器：

```
docker run --name dockernode -p 8080:8080 -d dockernode
```

此时，容器应该正在运行（用 `docker ps` 确认），并且应用程序应该可以通过 Web 浏览器访问。此外，如果你执行

```
docker logs dockernode
```

你现在应该会看到“`dockernode ready`”字符串。如果你愿意，现在可以附加到容器并进行操作。

注意

这里不要混淆：`dockernode` 是一个镜像的名称（标签），但它也是分配给正在运行的容器的名称（同时也是项目目录的名称）。允许镜像标签与容器名称匹配；但是，通常你可能不想这样做，以避免任何潜在的混淆。

最后我想提一点，在构建镜像之后，或者如果你正在排查一个构建不正确的镜像时，检查其内容是一个好主意。最快最简单的方法是

```
docker run -it  sh
```

这是进入运行中容器获取交互式 shell 的另一种方法，但它通常适用于几乎所有镜像，而且最重要的是，即使容器立即关闭，它也能工作。需要明确的是，如果容器中没有运行任何东西，这也不会改变。例如，如果你的应用程序在启动时崩溃，它仍然会崩溃。但是，现在你将能够浏览文件系统，包括关键的可能已写入的任何日志文件。

当然，如果在更底层（例如操作系统层面）出现问题，那么这实际上可能不起作用。在这种情况下，另一个有用的命令是

```
docker image inspect 
```

这将为你提供关于镜像及其历史的详细信息（还有一个字面上的 `docker image history <image_id_or_name>` 命令，可以更深入地研究镜像的实际构建历史）。

部署到 Docker Hub
现在你已经构建了一个镜像，让我们讨论如何将其放入仓库，特别是 Docker Hub（尽管这同样适用于你可能与之交互的任何仓库）。首先，要将镜像放入 Docker Hub（称为推送），你需要一个账户。所以，请前往 hub.docker.com 并为自己创建一个账户。免费账户允许你拥有一个私有仓库（这里的仓库本质上指一个镜像），以及无限数量的公共仓库。这对于我们这里要做的事情来说已经足够了。
设置好账户后，下一步是创建一个仓库。假设你现在正在 Web 浏览器中查看 Docker Hub 网站上的账户，你应该会在顶部附近看到一个“创建仓库”按钮。点击它，然后为你的仓库命名。就我们正在做的事情而言，将其命名为 `<your_username>/modern-full-stack-development-dockernode`（除非你正在构建某种许多人会感兴趣的官方镜像，比如 Nginx、Node 或 Ubuntu，否则最好用你的用户名作为任何仓库的命名空间）。

假设你已经构建了 dockernode 镜像，现在是时候将其推送到 Docker Hub 了！为此，你首先需要将 Docker CLI 登录到 Docker Hub。这很简单：

```
docker login --username 
```

然后系统会提示你输入密码。请注意，如果你选择设置了两因素身份验证，那么你输入的将不是密码，而是设置时创建的认证密钥。但无论哪种方式，你都应该会看到类似图 12-6 的内容。

![](img/491030_2_En_12_Fig6_HTML.png)

docker login 后输出窗口的截图。屏幕闪烁关于未加密密码的警告以及登录成功的确认信息。

图 12-6
从 Docker CLI 登录 Docker Hub

此时，你就可以推送你的镜像了：

```
docker push /modern-full-stack-development-dockernode
```

如果你刷新 Docker Hub 上的账户页面，现在应该会看到一些变化。点击该仓库，你应该会看到已创建了一个“latest”标签。就是这样。你的镜像现在就在 Docker Hub 上了！

注意



根据您运行的操作系统和各种版本可能性，您可能会收到一条关于本地没有标签的消息。如果发生这种情况，您需要在推送命令生效之前执行以下命令，以便为镜像添加标签：
`docker tag dockernode <your_username>/modern-full-stack-development-dockernode:latest`。

如果您想测试它，请删除您系统上的镜像（`docker rmi dockernode`），然后拉取该镜像（`docker pull <your_username>/modern-full-stack-development-dockernode`），之后您应该能够基于该镜像启动一个容器。如果您愿意，现在可以将该仓库设为公开，这样其他任何想要的人都可以拉取您的镜像并使用它，或者基于它构建自己的镜像。

**收尾 MailBag 和 BattleJong**

现在，您已经拥有了将 MailBag 和 BattleJong 容器化所需的一切，这正是我们一直努力的最终目标（请注意，我不会在这里将 Fooderator 容器化——但也许这对您来说是一个很好的练习，可以自己尝试一下？暗示一下！）。

我们将从 MailBag 的源代码开始，为了本次练习，*不要*在 `client` 或 `server` 目录中运行 `npm install`。我们只需要这里的“裸”源代码。您真正需要做的就是添加一个 `Dockerfile`：

```
FROM node:10
WORKDIR /usr/app/mailbag
COPY client ./client
COPY server ./server
WORKDIR /usr/app/mailbag/client
RUN npm install
RUN npx webpack --mode production
WORKDIR /usr/app/mailbag/server
RUN npm install
RUN npx tsc
EXPOSE 80
CMD [ "node", "./dist/main.js" ]
```

与 dockernode 一样，我们从普通的 node 镜像开始。然后，我们在镜像中为项目创建一个目录。接着，我们将其设为工作目录，并将 `client` 和 `server` 目录都复制进去。请注意，当您将目录复制到镜像中时，需要显式指定目标目录。仅仅使用一个句点（`.`）是行不通的，就像处理文件时那样。

之后，由于我之前说过不要安装依赖项，我们需要将它们放入镜像中。否则，这个项目将无法运行（事实上，它甚至无法*构建*，更不用说运行了，而且您应该意识到，我们确实必须构建它，因为它目前并非可执行形式）。因此，在切换到 `client` 目录后，运行 `npm install`。

但我们仍然需要构建客户端，因为它还不是最终形式——还没有 `dist` 目录——所以只需运行 Webpack 来为我们完成这项工作。这将生成 `dist` 目录及其内容。

然后，我们需要对服务器执行相同的操作，不过在那里我们只是用 tsc 进行编译，没有涉及 Webpack。

最后，我们暴露端口 80，因为这是服务器监听的端口，然后通过执行相当于 `node ./dist/main.js` 的命令来启动服务器。

现在，如果您这样做，当 Docker 执行到 `RUN npm webpack –mode production` 这一行时，您会遇到一个问题：它会挂起，永远无法完成镜像的构建。原因很简单：还记得我们配置 Webpack 来监控文件并在文件更改时自动重新构建吗？嗯，这正是它在构建镜像时会做的事情，所以它永远不会完成。要解决这个问题，您需要进入 `webpack.config.js` 文件，并将 `watch` 设置为 `false`。之后，构建应该会成功，其他一切也会按预期工作。

对于 BattleJong，几乎完全相同！当然，除了 `Dockerfile` 中的目录名称需要更改之外，其他所有内容都应该相同，只有一处不同：`Dockerfile` 中的最后一行需要改为：

```
CMD [ "node", "./dist/server.js" ]
```

作为我们服务器的文件名不同，但除此之外，都是一样的。

**注意**

我已经在 Docker Hub 上为这两个应用以及 dockernode 创建了镜像，您可以随时拉取它们。它们的名称分别是 `fzammetti/modern-full-stack-development-dockernode`、`fzammetti/modern-full-stack-development-mailbag` 和 `fzammetti/modern-full-stack-development-battlejong`。事实上，如果您在 Docker Hub 上搜索 fzammetti，您还会找到我以前书中的许多应用的镜像。

**建议练习**

这又是那种章节，就其本质而言，建议针对其主题的具体练习有点困难。然而，有一件事立刻浮现在脑海中，这件事将一次性测试您的*所有*技能，而不仅仅是 Docker 知识：
**利用您迄今为止在本书中学到的所有知识创建一个新应用，用 Docker 打包它，并将其推送到 Docker Hub，让全世界都能看到！**
比如，您自己制作一个游戏？或者，一个计算器？也许是一个通讯录？或者模仿 Google Keep 来做笔记？您总是可以编写一个应用来存储书签。

基本上，任何您感兴趣的事情，尽管去做！它不需要是改变世界的东西；它只需要涉及我在本书中涵盖的大部分（如果不是全部）主题。如果您能做到这一点，那么我就成功地完成了教您一两件事的任务！

**总结**

在本章中，您学习了 Docker 和容器化，学习了如何从我们一起构建的应用创建镜像，并了解了如何运行它们。

在接下来的两章中，我们将沿着一条不同的路径，使用一些不同的技术，但仍然会大量运用您到目前为止所学到的知识。当您准备好时，让我们开始吧！

**13. 喂饱你的脸：Fooderator，服务器端**

作为一个已婚男人，有一位处理这类事情的好妻子，我知道为家人制定菜单有多难（她是一名专业厨师，所以这算是她的专长），然后根据菜单制作购物清单，这一切都要基于那些也许孩子们喜欢一些但我讨厌的食谱，或者对我健康但孩子们因为健康而不喜欢的食谱，等等。

所以，当我思考一个项目来演示我接下来想涵盖的内容时，这个难题浮现在我的脑海中，我对自己说：“老兄，这听起来像是天作之合！”

因此，在本章中，我们将为自己构建一个我妻子会喜欢的应用，我们称之为 Fooderator（因为我觉得它听起来很有硅谷范儿）。它的目标是通过为我们提供一个存储食谱、根据食谱构建菜单、然后自动生成购物清单的地方，让这个挑战变得稍微容易一些。在这个过程中，我们将学习许多新东西，包括一个新的 React 小部件库、一些帮助我们完成工作的新工具，以及一整套新的服务器端技术栈！

**等等，我们要构建什么？！**

好的，我已经大致描述了我们要构建的应用，但让我给您更多细节。

Fooderator 将允许用户创建和更新三种类型的数据：

*   **食谱** – 一个食谱包含四条信息：名称、描述、评分（1-5 星）以及可供多少人食用。因此，一个披萨食谱可能看起来像这样：

名称=披萨

描述=可能是有史以来最好的食物

评分=5

供几人食用=2

*   **食材** – 当然，没有食材的食谱价值不大！因此，每个食谱都会有一定数量的食材，每种食材包含三条信息：名称、数量和数量单位。因此，一种食材可能看起来像这样：

名称=奶酪

数量=5

数量单位=杯

每个食谱都有一些食材作为“子项”。



*   **菜单项** – 有了菜谱后，我们希望可以用它们来构建菜单，菜单本质上就是一份我们想要制作的菜谱列表。可以把菜单想象成几天的晚餐安排，每天一道不同的菜。因此，每一天对应一个菜单项，它实际上只是对某个菜谱的引用。

这些数据元素中的每一个都将是服务器（以及最终的客户端）要操作的一种数据类型。因此，我们需要一个 API 来创建、读取、更新和删除（即基本的 CRUD 操作）菜谱（其中包含食材），以及一个 API 来创建、读取和删除菜单项（我们不打算允许更新，因为菜单项只是对菜谱的引用，没有更新的必要）。最后，我们还需要一个可调用的函数，它的功能是：“嘿，把菜单上的所有菜谱都拿过来，汇总所有需要的食材，然后作为购物清单返回。”这样，我妻子就能清楚地知道她需要去杂货店买什么，才能做出本周菜单上的所有菜品！

虽然本章不会涉及客户端，但我只想让你大致了解它的功能。可以说，用户将拥有三种不同的“视图”：一种用于菜谱，一种用于菜单，一种用于购物清单。菜谱视图允许他们查看菜谱列表、编辑、删除或添加新菜谱。菜单视图允许他们将菜谱添加到菜单中，或从菜单中移除已有的菜谱。最后，购物清单视图则根据菜单显示食材列表（这是一个只读视图）。从根本上说，这是一个相当简单的项目。但它包含了足够多的内容，可以展示相当多的新知识。

这让你对服务器端代码需要做什么以及客户端代码将向用户提供什么有了一个基本的概念，但显然还有很多细节尚未提及，我也不指望你现在就对一切了然于胸。不过，正如俗话所说，我们目前处于三万英尺的高空，只是从非常高的层面讨论我们在构建什么，仅此而已，所以这完全没问题。我们稍后会更详细地讨论这些数据将如何表示、如何存储，当然还有如何构建 API 来操作所有这些数据，而下一整章都将围绕客户端展开。

但在讨论这些之前，我们需要先谈一些更基础的新东西，首先是一门全新的语言！

**Python 悄然登场**

之前的两个项目在客户端和服务器端都只使用了 Node 和 JavaScript/TypeScript。在这个项目中，我想稍微拓展一下你的视野，引入一门全新的语言：Python。

请明确一点：本章绝无可能、也无意成为 Python 的完整教程。事实上，关于 Python 的书籍汗牛充栋；我不可能在一章之内教会你所有东西。实际上，除了做一些简短的介绍外，我主要会向你展示代码，然后边讲解边解释——包括相关的 Python 概念。学完本章后，你肯定不会成为 Python 专家，但我认为你至少会打下一定的基础，如果你愿意，可以借助其他资源在这个基础上继续学习。而且，Python 本质上并不难学，所以我认为你在学习过程中理解起来不会有任何困难。

Python 是当今最流行的语言之一。事实上，我看过的大多数调查都显示它仅次于 JavaScript/TypeScript，排名第二。它在人工智能和机器学习领域占据重要地位，在编写各种 DevOps 类型的脚本时非常流行，并且越来越成为编程入门课程的首选。这是因为 Python 是一门相当简单且富有表现力的语言。

如果你以前从未见过 Python，一个简单的 Python 程序长什么样呢？嗯，这里有一个例子（清单 13-1）。

```
import random
import sqlite3
import time
def getRandomID():
return round((time.time() * 1000) + random.randrange(10, 100000, 1))
conn = sqlite3.connect("C:\\temp\\test.db")
conn.execute("""
CREATE TABLE IF NOT EXISTS users (
id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
name TEXT,
age INTEGER
);
""")
sql = "INSERT INTO users (id, name, age) VALUES (?, ?, ?)"
data = [
(getRandomID(), "Alice", 21),
(getRandomID(), "Bob", 22),
(getRandomID(), "Chris", 23)
]
conn.executemany(sql, data)
data = conn.execute("SELECT * FROM users WHERE age <= 22")
for row in data:
print(row)
清单 13-1
一个比“Hello, world!”稍微复杂一点的 Python 程序
```


我敢打赌，即使你是第一次接触 Python，也能理解这段代码的大部分内容。不过，我们还是来稍微拆解一下。

首先要指出的，或许就是 Python 最不寻常的一点：缩进至关重要，并且没有块分隔符（花括号）。稍微往后看，注意以 `def` 开头的那一行下面的那一行。先别管它是什么或做什么，但要注意第二行缩进了四个空格。这一点至关重要！如果你的缩进不一致或不正确，Python 程序就无法运行，至少不会按你预期的方式运行。与大多数其他语言不同，空白字符很重要！你看到的缩进划定了代码块；换句话说，它定义了一个作用域。所有具有相同缩进的行都属于同一个代码块，如果某个块嵌套在另一个块中，那么只需将嵌套的块缩进更多即可。缩进多少通常由你决定（尽管每个块缩进四个空格非常典型，也是我通篇使用的），但必须保持一致，如果弄错了，Python 会抛出一个 `IndentationError`，或者你的代码无法按预期工作。想象一下，如果你有一个 `if` 语句，而你*期望*仅在条件为真时才执行的一行代码，*实际上*却*始终*在执行，因为你没有正确缩进，导致它实际上不属于 `if` 代码块！这需要一些时间来适应，因为大多数其他语言会忽略空白字符，但 Python 不会，无论好坏！

现在我们来分解这段代码。首先，我们看到一些 import 语句。这就像在 JavaScript 中一样，允许我们导入代码包（或有时被称为模块）来使用。这个示例将处理一个数据库，具体来说是 SQLite（它随 Python 一起打包，这对未来是个提示！），我们还需要根据当前时间生成一些随机数，因此用到了 `random` 和 `time` 包。

导入之后，我们看到了 `def` 这一行，这是 Python 表示“我想定义一个函数”的方式。这里，它是一个名为 `getRandomID()` 的函数，我们稍后会调用它来在数据库中创建记录。它使用了 `round()` 函数——这是 Python 中的一个全局可用函数——来对结果进行四舍五入：将当前时间（调用我们导入的 `time` 包的 `time()` 函数）乘以 1000 得到一个更有用的范围，然后通过调用 `random.randrange()` 函数，将其与一个 10 到 100,000 之间（按 1 递增）的随机数相加。从根本上说，它看起来和 JavaScript 并没有太大不同，对吧？

记住，缩进很重要！如果那个函数有不止一行代码，它们都需要缩进四个空格。然后，如果其中有像 `if` 语句或 `for` 循环这样的结构，那么这些块中的代码需要再缩进四个空格（或者两个空格，或者六个空格——缩进多少个空格由你决定，但必须保持一致）。

之后，我们的可执行代码就开始了。Python 中没有 main 函数，因此执行就从文件的顶部开始，一直向下进行。导入和函数定义之后的第一段代码连接到一个数据库。如果你不熟悉它，SQLite 是一个简单的嵌入式关系数据库，因此我们将在这里使用 SQL。你只需要将它指向一个文件，并调用 `sqlite3` 包（你会注意到这就是我们导入的包）的 `connect()` 函数，该文件就会被打开（如果不存在则创建）。是的，这一行代码就创建了一个数据库！

注意，Python 处理字符串的方式几乎和其他所有语言一样：引号表示一个字符串（而像你在这里看到的三个引号允许你将字符串跨越多行代码）。但是，你还应该知道 Python 被认为是动态类型的。注意，我并没有需要定义那个 `conn` 变量的类型（或者，如果你往前看几行，`sql` 变量也是如此）。Python 会在代码行执行时进行类型检查，所以如果你尝试做一些像把数字加到字符串上之类的事情，你会得到一个运行时错误。而且，变量的类型可以在其生命周期内改变。在这方面，Python 再次与 JavaScript 非常相似。

回到代码，现在我们有了一个数据库，我们需要一个表。使用了 `conn` 对象上的 `create()` 函数（这个对象是从调用 `sqlite3.open()` 返回给我们的），我们向它传递基本的 SQL 来创建一个表。

这里我假设你至少有一些 SQL 知识——但是，这实际上是你在本书中能找到的唯一 SQL，所以如果这对你来说是新的，别担心，你之后不再需要了解它——但是，除了那里你可能不认识的一些关键字之外，我敢打赌 SQL 是相当容易理解的：它只是命名了一个表（users），包含三列（id, name, 和 age），并提供了它们的类型（分别是数字、文本和另一个数字）。

你可以看到 Python 支持另一种形式的字符串：三引号字符串。这用于将字符串拆分成多行，而无需进行字符串拼接。这是一种非常简洁的方法。

现在我们有了一个表，我们想向其中添加记录。首先，我们定义一个名为 `sql` 的变量，它保存了用于向表中添加记录的 SQL 插入语句。同样，即使你是 SQL 新手，它也应该是不言自明的，除了那些问号可能有点费解。这些是占位符，它们将在几行之后发挥作用。

不过在此之前，我们需要一些要插入的数据，这就是接下来几行的作用。`data` 变量引用了一个数组，Python 使用与大多数其他语言相同的方括号表示法。数组的元素是元组，用于在单个变量中存储多个值，圆括号表示这一点。这些元素包含了三个人的 ID、姓名和年龄。



现在我们有了数据，接下来将其插入到表中！`conn` 对象上的 `executemany()` 函数允许我们通过传入要执行的 SQL 语句和要使用的数据列表来实现这一点。对于数据数组中的每个元素，我们之前定义的 SQL 语句都会被执行，并且值会按照每个元组中出现的顺序替换问号。因此，Python 最终会执行三条 SQL 语句：

```
INSERT INTO users (id, name, age) VALUES (, 'Alice', 21)
INSERT INTO users (id, name, age) VALUES (, 'Bob', 22)
INSERT INTO users (id, name, age) VALUES (, 'Chris', 23)
```

其中 `<id>` 是一个随机生成的 ID 值。这样一来，表中就有了数据，我们可以通过查询表来验证这一点——下一行代码正是这样做的：调用 `conn` 对象上的 `execute()` 函数，并将返回的数据捕获到 `data` 变量中。这个 `data` 是一个可迭代的集合，这意味着我们可以使用 `for` 语句来遍历它，并对每个对象调用 `print()`（其中 `print()` 是另一个全局可用的函数）。这种形式的 `for` 循环不需要任何索引变量，因为 `data` 是可迭代的；在其他情况下，你可以为索引变量构建一个更典型的 for 循环。

请注意，在整个过程中，Python 变量和函数的命名方式与 JavaScript 类似，因此无需考虑任何特殊之处。

信不信由你，你刚刚已经学到了本项目所需 Python 知识的大约一半！剩下的内容我们将在编写服务器端代码时逐步介绍。

呃，我能拥有 Python 吗？！
但当然，我遗漏了一个非常重要的事情：究竟如何在你自己的机器上安装 Python？
因为我确信你想尝试上面的示例代码，对吧？

幸运的是，这很简单：访问 python.org，在撰写本文时，该网站看起来像图 13-1 所示。

![](img/491030_2_En_13_Fig1_HTML.png)

Python 窗口的截图。它列出了下载选项，包括 Python 3.10.5 版本及其相关参数。

图 13-1
python.org 网站

在那里，将鼠标悬停在“Download”链接上，你应该会看到一个大型菜单出现，其中会推荐适合你系统的下载版本。按照说明下载并安装。请注意，如果你使用的是 Windows 系统，请务必勾选“Add Python 3.10 to PATH”复选框，并在最后点击“Disable path length limit”选项。这些操作对于确保后续一切正常运行是必要的。

完成后，打开命令提示符并启动 Python 解释器。根据安装方式和操作系统，你需要输入 `py`、`python` 或 `python3.10`（或你下载的具体版本号）并按回车键（如果这些都不行，网站应该会提供正确的说明，但其中一种肯定*应该*有效）。完成后，你将进入 Python 解释器或 REPL（读取-求值-输出-循环）界面。要测试它，只需输入：

```
print("Yes, it worked!")
```

并按回车键。文本应该会回显给你。然后你可以输入 `quit()` 并按回车键退出。回到命令提示符后，输入 `pip` 并按回车键。你应该会看到一些使用信息。暂时不用担心这是什么，只需确保 `pip` 命令至少能被找到即可。

如果一切正常，那么你现在已经设置好 Python，可以开始本项目了。接下来我们需要讨论的是如何编写一个基于 Python 的 Web 应用，为此，我们将使用一个名为 Django 的流行框架。

请注意，在撰写本文时，Python 的最新可用版本是 3.10.4。只要仍然是 3.10.x 版本，较新的版本应该也没问题，但如果你遇到任何问题，也可以从网站下载确切版本以确保不是版本问题，不过你需要稍微深入查找下载选项才能找到它。



被解救的姜戈
昆汀·塔伦蒂诺看到这个章节标题一定会非常自豪！
当你用 Node 编写服务端代码时，你有一个选择。首先，你可以从头开始编写，除了 Node 本身提供的库之外，不引入任何其他库。这对于小型项目来说效果不错，但一旦项目规模变大，开发者往往会选择第二种方案，即寻找一个库或框架作为基础来构建。例如，你在之前的项目中见过 Express，尽管它只是众多选择之一（尽管可能是最流行的）。

Python 的情况也大致相同。Python 开箱即用地提供了足够的基础管道代码，可以说，你可以从“第一性原理”出发编写自己的服务器。但大多数情况下，开发者往往希望使用更健壮的东西，以省去所有真正基础、样板化的编码工作。Django 正是为此而生。

Django 是一个 Web 开发框架，旨在帮助你避免为琐碎细节操心，从而专注于应用程序的核心逻辑。它是一个相当固执己见的框架，为大多数事情提供了合理的默认值，并将你需要编写的样板代码减少到，坦率地说，几乎为零。

如何开始使用 Django？嗯，这很简单，答案与大多数你可能想要添加的其他 Python 包相同：`pip`。Pip 代表 Python 的包安装器（Package Installer for Python），它的基本用途与 Node 的 NPM 相同。就像 NPM 一样，你可以列出已安装的包：

```
pip list
```

这些是全局安装的包。对于 Python，有一个名为虚拟环境（或 venv）的概念，它在概念上很像 Node 和 NPM 中带有 `package.json` 文件的目录，因为这样的项目可以拥有自己特定的一组依赖项。然而，为了简单起见，我们在这个项目中不会折腾 venv，而是将所有内容全局安装。我们要安装的第一件事就是 Django，使用以下命令：

```
pip install django==4.0.4
```

Pip 会去执行它的工作，然后你可以再次列出包以确认它已安装（你还会看到一些其他包，这些是 Django 依赖的包，所以它们也被安装了）。

请注意，如果发布了更新版本并且你想要升级，你可以执行：

```
pip install django --upgrade
```

这将根据需要升级 Django 及其所有依赖项。

创建 Django 项目

现在你已经安装了 Python 和 Django，让我们看看启动一个 Django 项目需要什么。与当今大多数框架一样，这样做需要在命令提示符下执行一两个命令。在某处创建一个空目录，并在命令提示符下导航到该目录，然后输入以下命令并按回车：

```
django-admin startproject fooderator
```

你会发现它似乎什么都没做！但实际上，一个新的 Django 项目已经启动了！一个名为 `fooderator` 的新目录将被创建。导航到该目录并查看其内容。你应该会看到一个 `manage.py` 文件和一个 `fooderator` 目录。这就是你的新项目！

而且，它此时已经是一个完全可以工作的项目了！要启动它，输入以下命令并按回车：

```
python manage.py runserver
```

这就是你以后在所有情况下启动服务器的方式，它会显示一些启动信息，包括要在浏览器中打开的 URL。这样做，你应该会看到如图 13-2 所示的内容。

![](img/491030_2_En_13_Fig2_HTML.png)

Django 4.0 版本页面的截图。下方有 Django 文档、一个投票应用教程以及 Django 社区。

图 13-2
一个默认的 Django Web 应用

让一个可用的应用启动并运行就这么简单！当然，接下来做什么取决于你，但首先理解为你创建的基本应用结构是有帮助的——实际上是必要的！

*   外层的 `fooderator` 根目录是你的项目的容器。它的名称对 Django 来说无关紧要，所以你可以随意重命名它。
*   `manage.py` 是一个命令行实用程序，它允许你以多种方式与此 Django 项目交互，比如你看到的启动服务器。
*   内层的 `fooderator` 目录是你的项目实际的 Python 包。它的名称是你需要用来导入其内部任何内容的 Python 包名（例如，`import fooderator.urls`）。
*   `fooderator/__init__.py` 只是一个空文件，告诉 Python 这个目录应被视为一个 Python 包。这对于本项目来说不是特别重要，但了解一下是好的。
*   `fooderator/settings.py` 包含此 Django 项目的各种设置和配置。我们不需要在这里改动任何东西；默认设置就很好。
*   `fooderator/urls.py` 是一个包含此 Django 项目 URL 声明的文件。实际上，它是你 Django 驱动网站的“目录”。
*   `fooderator/asgi.py` 是 ASGI 兼容的 Web 服务器为你的项目提供服务的入口点。这对 Fooderator 没有影响，但 ASGI 是 WSGI 的精神继承者，而 WSGI 是……
*   `fooderator/wsgi.py` 是 WSGI 兼容的 Web 服务器为你的项目提供服务的入口点。WSGI 是 Web 服务器、框架和应用程序之间的一个 Python 标准，允许服务器将请求转发给基于 Python 的应用程序（ASGI 也是如此，只是 WSGI 的一个更新、更健壮的版本）。与 `asgi.py` 一样，这与我们这里的工作无关。

只是出于好奇，ASGI 代表异步服务器网关接口（Asynchronous Server Gateway Interface），而 WSGI 代表 Web 服务器网关接口（Web Server Gateway Interface）。对本项目不重要，但也许能在某个知识竞赛中为你赢得一杯免费啤酒！
显然，这里我跳过了很多细节，比如可用的设置和配置。幸运的是，Django 有相当不错的文档，你可以在这里找到：[`www.djangoproject.com`](http://www.djangoproject.com)。当你需要时，这份文档会为你提供所有这些细节以及更多信息。但是，正如我所说，Django 的吸引力之一在于它不需要大量配置；它的默认值可能适用于 95% 的情况，当然也适用于本项目。

创建应用

现在你已经建立了一个环境——换句话说，一个项目——我们需要向其中添加一个应用（实际上，对于 Fooderator 来说，是两个应用）。一个 Django 项目可以由一个或多个应用组成，这些应用通常以某种方式相关联。对于拥有哪些应用，没有真正的规则，完全取决于你觉得怎样最合理。例如，也许你想拥有一个包含一些博客文章的网站，外加一个用于创建文章的管理界面。那么，你可能会决定为此创建两个应用，一个用于查看文章，一个用于管理功能。也许你还想让用户能够查看和添加对文章的评论，那么你可能会选择创建第三个应用。这完全取决于你。

和之前一样，Django 通过你用来创建项目的 `manage.py` 脚本提供了创建应用的命令行工具。只需两个快速命令即可设置我们需要的两个应用：

```
python manage.py startapp client
python manage.py startapp restapi
```

现在，你可能会问，这些应用是什么？Fooderator 将由两部分组成：一个服务于客户端（构成 Fooderator 客户端的 HTML、CSS、JS、图像等）的应用，以及一个作为 REST API 的应用，客户端将调用该 API 来存储和操作我之前描述的数据元素。`client` 应用将使用所有 Django 默认设置，这意味着我们实际上不需要在那里编写任何代码。嗯，当然，除了客户端代码本身之外没有其他代码，但那将是下一章的内容。



为了让 Django 对这个应用执行任何操作，我们需要告知它该应用的存在。这需要在 `fooderator/fooderator` 目录下的 `settings.py` 文件中完成（是的，没错：请记住，与项目目录同名的目录中存储着 Django 项目的配置，而在此例中，我们需要配置项目使其知晓这个新应用）。具体来说，我们需要向 `INSTALLED_APPS` 数组添加一个元素：

```
INSTALLED_APPS = [
'django.contrib.admin',
'django.contrib.auth',
'django.contrib.contenttypes',
'django.contrib.sessions',
'django.contrib.messages',
'django.contrib.staticfiles',
]
```

这是你默认会看到的内容。你只需向该数组添加一个元素：

```
'client'
```

另一个应用，即 `restapi` 应用，也以相同方式添加，而该应用正是我们需要编写实际代码的地方（这也是本章剩余部分我们将重点关注的）。不过，得益于我们将添加的另一个包——DRF，最终所需的代码量并不会太多。
由于 Django 项目中的所有应用都服务于同一个域名，这意味着我们的客户端将能够调用我们的 REST API，而不会违反任何 CORS 限制。因此，通过将项目拆分为两个应用，我们实现了良好的关注点分离，同时避免了 CORS 有时可能带来的所有麻烦。

### 使用 DRF 构建 REST API

我还没有向你展示具体方法，但使用 Django，你可以非常轻松地将一个 URL 映射到一个能生成 HTML 的 Python 函数。别担心，稍后你会看到如何操作。但既然知道这是可行的，你可以想象如何用 Django 编写一个 RESTful API。
你可能会有多个函数，有些处理 POST 请求，有些处理 GET 请求，等等。你可能会读取一些文件来获取数据，使用基本的字符串操作生成 JSON，然后将其返回。你当然可以完成所有这些工作，并最终得到一个可用的 REST API。
但是，即使代码并不特别复杂，自己编写所有这些代码也需要相当的工作量。由于编写 REST API 在当今非常普遍，我们有一种更好的方法：DRF。
DRF 代表 Django REST Framework，它是一个附加包，能够减少我们需要编写的代码量，在某些情况下甚至只需一两行！

首先，我们需要安装 DRF。你已经知道如何操作：

```
pip install djangorestframework==3.13.1
```

完成此操作后，你就可以将 DRF 添加到一个现有应用中。在此例中，我们将把它添加到 `restapi` 应用。

具体如何操作呢？与你添加 `client` 和 `restapi` 应用的方式相同：通过向 `INSTALLED_APPS` 数组添加一个新元素：

```
'rest_framework'
```

一旦完成，DRF 就可以使用了。但是，我们还需要安装一个与 DRF 相关的包，名为 Core API。
这个包稍后将用于处理我们的数据（它将成为一个机制的一部分，该机制能自动将包含食谱、菜单和购物清单项目数据的对象与 JSON 格式相互转换）。因此，接下来安装它：

```
pip install coreapi==2.3.3
```

然后也将其添加到 `INSTALLED_APPS` 数组中：

```
'coreapi'
`

安装好这两个包后，我们就可以开始编写我们的 Fooderator REST API 了。

### 设置 API

第一步是告知 Django 我们的 API。更具体地说，我们必须描述 Django 应路由到 `restapi` 应用的 URL 模式。这通过编辑 `fooderator/fooderator.urls.py` 文件来完成。默认情况下，它看起来像这样：

```
from django.contrib import admin
from django.urls import path
urlpatterns = [
path('admin/', admin.site.urls),
]
```

导入的 `path()` 函数用于提供一个适当类型的对象，以便包含在 `urlpatterns` 数组中。本质上，它表示“这个特定的 URL 路径由这个特定的视图处理”，其中“视图”可以指由其他代码提供的一组其他视图，就像 `admin/` 路径的情况一样。在代码层面，视图是一个 Python 函数（或者一个类，稍后你会看到），它为特定的 URL 生成输出。

默认情况下，你会获得一个管理界面（这就是它被导入的原因），用于应用的一些管理功能，这正是第一个导入所引入的内容。你可以通过 `http://127.0.0.1:8000/admin` 访问它。不过，在此之前，你必须创建一个“超级用户”账户。为此，请执行以下命令：

```
python manage.py createsuperuser
```

按照提示设置用户名和密码，然后重新启动服务器，你就可以登录了。不过，这个管理界面对于我们这里的目的用处不大，所以让我们回到手头的主要任务：为我们的 API 添加一个路径。为此，我们需要添加一个导入：

```
from django.urls import include
```

然后，为 API 添加一个映射：

```
path("api/v1/", include("restapi.urls")),
```

这样做的作用是，任何对 Django 服务器发起的、以 `/api/v1/`（域名之后）开头的请求，都将被映射到 `restapi` 应用，更具体地说，是映射到它定义的 URL 模式。这就是我们接下来要添加的内容！

### 添加端点

将 `/api/v1/` URL 模式指向 restapi 应用后，下一步是告知该应用，哪些特定的 URL 模式映射到我们 Python 代码中的哪些函数（当然，这些函数我们还没写）。我们通过 `fooderator/fooderator/restapi` 目录下的 `urls.py` 文件来完成。我知道这可能会让人困惑，但请注意，这个 `urls.py` 文件与我们在上一节中编辑的那个不同，那个文件位于 `fooderator/fooderator` 目录下。这有点奇怪，但你会习惯的！

但是，等等！`fooderator/fooderator/restapi` 目录下并没有 `urls.py` 文件！这是怎么回事？！嗯，Django 在创建应用时并不知道其中会有什么内容，所以它没有为我们创建这个文件；我们需要自己创建。不过，这相当简单：

```
from django.urls import path
from restapi import views
```

和之前一样，我们需要 `path()` 函数，但现在我们还需要从 `restapi` 包中导入 `views` 对象。这也是我们尚未编写的内容，但我们会编写的！简而言之，`views` 对象将包含为每个端点提供服务的函数。

之后，我们只需向 `urlpatterns` 添加条目：

```
urlpatterns = [
path("recipe/", views.RecipeListCreateAPIView.as_view()),
path("recipe/<int:pk>/", views.RecipeUpdateDeleteAPIView.as_view()),
path("menuitem/", views.MenuItemListCreateAPIView.as_view()),
path("menuitem/<int:pk>/", views.MenuItemDeleteAPIView.as_view())
]
```



如你所见，每个条目都是调用 `path()` 函数后的返回值。与之前一样，每个条目的第一个参数是 Django 用于匹配并确定调用哪个函数的 URL 模式。请注意，这些模式可以包含尖括号内的值，例如 `recipe/<int:pk>/`，其作用是捕获 URL 的一部分，并将数据作为关键字参数传递给视图。在 Python 中，你可以通过 `XXX=YYY` 的形式向函数传递参数，其中 `XXX` 是你喜欢的任意名称，`YYY` 是一个值。通过这种方式，你可以在代码中按名称引用这些参数。这听起来与普通参数没有太大区别（你当然也可以在函数代码中按名称引用它们），但主要区别（也是优势）在于，你可以按任意顺序传递此类参数，因为最终起作用的是名称，而非它们在参数列表中的位置。对于像 `/recipe/<int:pk>/` 这样用于更新或删除食谱的端点，我们需要根据 REST 语义将食谱的 ID 作为 URL 的一部分传递，因此此模式会生成一个整数（`int`，它是几种可指定的转换函数之一，用于将从 URL 解析出的字符串转换为其他数据类型或形式），该整数即为主键（`pk`），它从 URL 中被解析出来，并以 `pk` 的名称传递给视图。主键是数据库中食谱的唯一标识符——不过我先不展开讲，请暂时把这个细节放在一边！
`path()` 的第二个参数是为该端点生成响应的视图函数或类，它们取自我们稍后将介绍的 `views` 对象。对于每个视图，我们需要调用其 `as_view()` 方法，以返回一个适合 Django 使用的函数。
我们在此设置的是针对食谱和菜单项的四种基本 CRUD 操作的端点。这意味着我们可以创建、更新、删除和检索食谱列表，以及对菜单项执行相同操作。你可能会疑惑为什么每种模型类型只定义了两个端点。这是因为列出和创建食谱的 URL 是相同的；它们仅通过 HTTP 方法加以区分。菜单项也是如此。同样，对于更新和删除食谱或菜单项，URL 也是相同的，仅 HTTP 方法不同。由于这里我们无需关心 HTTP 方法，只关注 URL，因此每种模型类型只需要两个映射。这也是视图名称如此命名的原因：`RecipeListCreateAPIView` 表示它处理列表和创建功能，而 `RecipeUpdateDeleteAPIView` 表示它处理更新和删除功能（当然，我们可以随意命名，但我觉得这些名称很合理）。
请注意，我们不需要为食材设置端点，因为我们会将它们作为食谱的一部分来处理；我们也不需要在此处为生成购物清单设置端点，因为那将以不同的方式处理，你将在稍后的几个章节中看到。
有了这些 URL 模式，我们现在需要编写将为每个模式调用的视图。不过，这些函数需要处理数据，因此在真正编写它们之前，我们需要讨论数据将如何被存储以及我们的代码如何访问这些数据。

创建模型以建模数据
Django 和 DRF 的奇妙之处之一在于，它们使数据处理变得异常简单。它们采用 ORM 方法（如果你之前没听说过，它代表对象关系映射），使其或多或少地自动化。
Django 开箱即用，支持 SQLite 数据库。SQLite 是一个简单但功能相当强大的关系型数据库，因此我们通常处理的是与其他表中的行相关联的数据表和行。SQLite 是一个简单的基于文件的数据库，内嵌于 Django 中，这意味着你无需操心单独的服务器。
更棒的是，ORM 方法意味着你甚至无需自己创建数据库和表结构，也无需自己编写 SQL（结构化查询语言）！你只需定义一些类（是的，Python 也支持），告诉 Django 它们的存在，然后 Django 就会为你处理所有细节，只需执行几个管理命令即可。

现在，我们正在讨论 ORM 以及你无需自己构建数据库，但了解数据库的模式结构仍然很有帮助。图 13-3 展示了这一点。

![](img/491030_2_En_13_Fig3_HTML.jpg)

数据库模式示意图。对话框列出了 Restapi 食谱下的选项，包含食材和菜单项两个类别。

图 13-3
我们最终希望拥有的数据库模式

当 Django 为我们创建这些时，表名会以应用名称为前缀，例如 `restapi_recipe`。请注意这里的关键关系：食材和菜单项都通过 id 字段引用一个食谱。就食材而言，这是一对多（一个食谱对应多个食材）的关系。对于菜单项，一个菜单项引用一个食谱，但当然可以有多个菜单项，因此图表显示了一对多关系（或多对一，取决于你如何看待它）。
如前所述，这种结构是我们编写代码的副产品，我们无需自己创建它。我们通过向 `restapi` 项目中添加一个名为 `models.py` 的新文件来开始这个过程。模型是我们用来“建模”数据的类的称呼。简单来说，它就是你定义代码将处理的实体类型的地方。在 Fooderator 中，这意味着食谱、食材和菜单项。

这个新文件以一个导入语句开始：

```
from django.db import models
```

`models` 对象包含多个常量和函数，我们需要它们来告诉 Django 我们对象中拥有的数据类型。而我们将创建的第一个此类对象——更准确地说，第一个类——是食谱模型的模型：

```
class Recipe(models.Model):
    name = models.CharField(max_length=100)
    description = models.CharField(max_length=500)
    rating = models.IntegerField(default=1)
    serves = models.IntegerField(default=1)
    def __str__(self):
        return f"Recipe: " + \
               f"name={self.name}, description={self.description}, rating={self.rating}, serves={self.serves}"
```



在 Python 中，可以使用 `class` 关键字来定义类。你需要为类指定一个名称，如果愿意，还可以指定一个你正在扩展的现有类。这里，我们基于 `models.Model` 类创建了一个名为 `Recipe` 的新类，这个类是我们之前导入的，由 Django 提供，它为我们的类提供了成为数据模型类所需的基本框架。

关于 Python 中的类，有一个有趣的点：它们也是对象！当你像这样定义一个类时，你也会自动创建一个实例。Python 的类和面向对象的概念源自 Smalltalk，因此与其他面向对象编程语言相比，有时可能会显得有些奇怪。幸运的是，对于我们在本项目中所做的事情，你可以将它们视为与你熟悉的任何其他基于类的语言类似；你需要注意的差异很小——但我想指出的是，在 Python 中，如果你愿意自己深入探索，还有更多内容等待你去发现。

之后，我们需要向类中添加字段。正如“等等，我们在构建什么？！”部分所述，我们需要四个字段：`name`、`description`、`rating` 和 `serves`。我们还需要告诉 Django 它们的类型，而允许的类型恰好是我们导入的 `models` 对象上的属性。对于每个字段，你可以提供各种附加信息，不过大部分是可选的，并且因类型而异。这里，我们在 `CharField`（即字符串值字段）上定义了最大长度，并为 `IntegerField`（显然用于存储整数）设置了一些默认值。如果你查看这些内容并将其与之前的数据库模式进行比较，你应该能看出其中的关系。有了这个模型类，Django 就拥有了自动为我们创建该模式所需的所有信息（当然，目前只是 `restapi_recipe` 表）。

`def __str__(self)` 这一行在类上定义了一个方法，在这种情况下，这是一个特殊方法，每当你想获取该类的字符串表示时，Python 都会使用它（如果你用过 Java，这类似于 `toString()` 方法，该方法在 JavaScript 中也存在——在所有情况下基本思路相同）。一个类可以通过定义具有特殊名称的方法来实现某些由特殊语法（例如算术运算、下标或切片）调用的操作。这是 Python 实现运算符重载的方式，允许类针对语言运算符定义自己的行为。

对于 `__str__` 方法，Python 的默认实现并不是特别有用，因为它不知道你真正想展示什么，所以它会提供一些内部信息，这些信息很可能不是你想要的或需要的。因此，我们定义了一个版本来覆盖默认实现，该版本会显示被展示的类实例的所有信息（例如，将其传递给 `print()` 函数）。请注意这里使用了 `f""` 字符串表示法。这允许我们将标记插入到字符串中，例如 `{self.name}`。`self` 关键字始终是对执行该方法的类实例的引用，因此通过这种方式可以轻松访问这些字段。

现在我们有了一个食谱模型，接下来为食材创建一个模型：

```
class Ingredient(models.Model):
    recipe = models.ForeignKey(Recipe, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    amount = models.IntegerField(default=0)
    amount_unit = models.CharField(max_length=50)
    def __str__(self):
        return f"Ingredient: " + \
               f"name={self.name}, amount={self.amount}, amount_unit={self.amount_unit}, recipe_id={self.recipe_id}"
```

如你所见，除了一个地方之外，它与 `Recipe` 类几乎完全相同：那就是 `recipe` 字段。`ForeignKey` 字段类型是我们为 Django 定义关系的方式，否则它无法知道食材与食谱之间的关系，甚至不知道它们之间是否存在关联。通过将此字段定义为 `ForeignKey`，并将与之关联的类的名称传递给该函数，就建立了一种多对一的关系。

有趣的是，请注意我们没有定义这两个实体中的任何一个的键。如果你自己构建数据库，那么食谱表中需要有一些键字段（或多个字段），供食材记录引用来建立这种关系。在这里，只需告诉 Django 食材关联到哪个类就足够了，因为它会为我们处理键的细节（你可以在模式中看到它：就是 `id` 字段，你会注意到这些字段不在我们的模型中——Django 由于 `ForeignKey` 关系而自动创建了它们）。

此外，我们希望确保如果删除了一个食谱，其下的食材也会被删除（无需我们手动操作）。这就是 `on_delete` 参数的作用所在。`models.CASCADE` 值告诉 Django，我们希望删除一个食谱时，这种删除操作能够“级联”到所有相关的食材记录。

值得注意的是，Django 只支持多对一关系，这就是为什么你必须在子实体（食材）上定义关系，而不是在父实体（食谱）上。这有时看起来有些反直觉，但事实就是如此，因为 ORM 中的关系通常可能很复杂，而这是一种让实现稍微简单一点的方法。

在 `__str__` 方法中，你会注意到反斜杠。这是 Python 中的行继续标记，用于将长代码行拆分成多行。

最后，我们需要为菜单项添加一个模型：

```
class MenuItem(models.Model):
    recipe = models.ForeignKey(Recipe, on_delete=models.CASCADE)
    def __str__(self):
        return f"MenuItem: " + \
               f"recipe_id={self.recipe_id}, recipe={self.recipe}"
```

与食材一样，菜单项与食谱相关联，因此我们同样需要建立这种关系，并且同样希望当食谱被删除时，菜单项也被删除（如果菜单项仍然引用一个已经不存在的食谱，那将是一个错误）。除此之外，这是三个模型类中最简单的一个。

迁移

定义了这些模型类之后，Django 实际上就拥有了为我们创建数据库所需的所有信息！但是，我们仍然需要告诉它去执行，这只需要两个命令，从以下命令开始：

```
manage.py makemigrations
```

迁移是 Django 将你对模型所做的更改传播到数据库的方式，而此命令会创建这些迁移。在这种情况下，我们还没有*任何*数据库，因此我们要迁移到数据库中的是初始模型结构本身。你可以将这个命令视为准备要对数据库进行的更改。执行时，Django 会计算出所有必要的 SQL 语句并记录下来（此时你会在 restapi 项目中找到一个 `migrations` 文件夹——你可以忽略它，因为通常你不应该去动它，但这就是它的用途）。要实际实施这些更改，你需要第二个命令：

```
manage.py migrate
```

这告诉 Django 继续执行并实际进行更改。由于此时我们还没有数据库，因此会创建一个新的数据库文件 `db.sqlite3`，位于 fooderator 项目文件的根目录下。



为了证明这一点，我建议你下载一个名为 DBeaver Community Edition 的应用。这是一款非常出色且免费（至少社区版是免费的）的数据库管理工具，可用于处理各种类型的数据库。你可以从这里获取：[`https://dbeaver.io/`](https://dbeaver.io/)。  
它是一款基于 Java 的应用，因此你还需要确保已安装 Java。安装完成后，或者运行我推荐的免安装便携版后，启动它，你应该会看到类似图 13-4 的界面，不过你的界面大部分会是空的。

![](img/491030_2_En_13_Fig4_HTML.png)

DBeaver 22.1.1 窗口截图。页面列出了 Restapi 方案下的选项，包括 id、name、description、rating 和 serves。

图 13-4  
DBeaver

要让界面不再空白并更像你在这里看到的画面，第一步是创建一个到 SQLite 数据库的连接。为此，点击工具栏中圈出的图标，然后查找 SQLite，它应该位于可连接数据库列表的顶部附近。点击它，然后浏览到之前创建的 `db.sqlite3` 文件。你可以使用“测试连接”按钮确保没有错误，如果没有错误，则保存连接，它应该会出现在左侧的“数据库导航器”部分。  
然后，你可以直接展开它，再展开“表”，此时你应该会看到多个表，如图 13-4 所示，包括 `restapi_recipe`、`restapi_ingredient` 和 `restapi_menuitem` 表。接着，你可以点击这些表，在右侧查看详细信息、浏览和编辑数据，甚至还能看到之前的 ER 图。  
DBeaver 是一款极其有价值的工具，尤其是在使用像 Django 这样的 ORM 时，因为它有时能非常直观地展示已创建的结构，帮助你验证模型代码是否正确，或者当你想在代码之外进行修改以测试某些功能时也很有用。

每当你修改模型类后，都需要再次运行 `makemigrations` 和 `migrate`。Django 随后会在数据库中执行必要的更改。但请注意，很容易遇到更改过大无法正常执行的情况，或者与现有结构发生冲突，导致运行这些命令时 Django 报错。在开发阶段，解决方案很简单：删除 `db.sqlite3` 文件和 `migrations` 目录，这样你就可以从头开始。显然你会丢失数据，但至少能让系统恢复到可工作状态。

现在，我们有了可在代码中使用的模型类，以及存储这些实体的数据库，这很棒。当然，这些都是让 Fooderator 的 REST API 运行起来的必要条件！然而，目前还不足以构建 REST 接口。我们还需要处理另一个东西，叫做序列化器。

### 用于处理模型的序列化器

序列化器允许将复杂数据（对我们来说最重要的是模型实例）转换为 Python 原生数据类型，同时也提供反序列化功能，即反向操作，将解析后的数据转换回复杂类型。仔细想想，REST API 需要这两者，因为 REST 所基于的 HTTP 协议始终是基于字符串的。你可能会向 RESTful 端点 POST JSON 数据，但 JSON 本身就是一个字符串。这个字符串需要被转换为 API 所用语言能够处理的原生数据类型，然后还需要一种机制将原生数据类型转换回 JSON（或 XML，或任何其他通过 HTTP 返回给客户端的格式）。这就是序列化器在 Django 世界中的用武之地。

要创建序列化器，我们首先在 `restapi` 应用中添加另一个新文件，命名为 `serializers.py`（Django 的命名规则总是这么可预测，对吧？）。然后，和 `models.py` 一样，我们先进行一些导入：

```
from rest_framework import serializers
from restapi.models import Ingredient, MenuItem, Recipe
```

首先，和模型类一样，我们将使用 Django 提供的几个功能，它们都在 `serializers` 对象中。接着，我们需要导入之前创建的模型类，因为我们即将编写的序列化器类会引用它们。

第一个类（总共会有三个，分别对应我们的 `Recipe`、`Ingredient` 和 `MenuItem` 模型类）是 `IngredientSerializer`（类名必须遵循“`<模型类名>Serializer`”的格式）：

```
class IngredientSerializer(serializers.ModelSerializer):
    class Meta:
        model = Ingredient
        fields = ("id", "name", "amount", "amount_unit")
```

首先，你可能会疑惑为什么在代码中，`Ingredient` 模型类的序列化器排在 `Recipe` 模型类的序列化器之前，而在 `models.py` 文件中我们是先定义 `Recipe` 类的。通常顺序无关紧要，但在这里*确实*重要，因为接下来要看的 `RecipeSerializer` 引用了 `IngredientSerializer`，如果顺序颠倒，就会报错。  
序列化器类继承自 `serializers.ModelSerializer` 类，和模型类一样，它赋予我们的类一些由 Django 定义的基本行为，并实际上将其“转变”为一个序列化器。  
另一个重要部分是 `class Meta:` 这一行，这需要一些解释。  
Python 支持*元编程*的概念。其中包含元类的概念，元类是一种帮助实例化其他类的类。这个概念的一部分是能够在代码之外提供关于类的信息（如果你见过 Java 中的注解，那你就见过元编程的一种形式）。对于这个序列化器，我们实际上是在 `IngredientSerializer` 类上声明了一个名为 `Meta` 的内部类（是的，Python 允许内部类或嵌套类），这是一个特殊情况，因为 Django 知道它并知道如何使用它。然后，在它下面，我们向 Django 提供了一些选项，这样当它创建这些序列化器实例时，就知道如何配置该实例。在这里，我们告诉它这个序列化器知道如何序列化和反序列化哪个模型对象（`Ingredient`），并且我们告诉它在执行这些操作时要包含哪些字段，因为你可能并不总是希望包含所有字段（稍后会详细说明！）。

现在，Django 拥有了序列化和反序列化 `Ingredient` 对象所需的所有信息。  
类似地，我们对 `Recipe` 模型类也做同样的操作，但这次需要多做一点工作。不过在此之前，开头部分是一样的：

```
class RecipeSerializer(serializers.ModelSerializer):
    class Meta:
        model = Recipe
        fields = "__all__"
```

在这个例子中，我们希望序列化所有字段，`__all__` 值是一个方便的快捷方式，可以告诉 Django 这一点。实际上，除非你有特定的理由不这样做，否则这应该是你默认使用的设置。

接下来，我们需要向序列化器添加一个字段：

```
ingredient_set = IngredientSerializer(many=True)
```



这是一个用于存储 `Ingredient` 对象集合的字段，
因为如果一份食谱不告诉你该用什么食材，那它显然没什么用！
请注意，该字段引用了 `IngredientSerializer`，
这就是为什么它必须被首先定义（因为请记住 Python
是自上而下执行代码的）。这个构造函数调用（也就是这里的写法）
指定了该字段可以引用该对象的 `多个` 实例。
这就是为什么我们不能在 `IngredientSerializer` 中使用 `__all__` 快捷方式的原因。
如果我们那样做了，稍后尝试向我们的 REST API 发送 POST 请求创建食谱时，就会产生错误。

接下来，我们必须处理这样一个事实：用于创建食谱而 POST 过来的 JSON 数据可以（并且通常也会）包含一个食材数组。
Django 不知道如何自动处理这种嵌套数据，尤其是当涉及到我们必须在序列化器中编写特殊代码来处理的关系时。
因此，为了让这一切正常工作，我们必须编写 Django 和 DRF 在创建 `Recipe` 实例时将使用的代码。
幸运的是，这段代码并不复杂：

```
def create(self, validated_data):
ingredient_validated_data = validated_data.pop("ingredient_set")
recipe = Recipe.objects.create(**validated_data)
ingredient_set_serializer = self.fields["ingredient_set"]
for each in ingredient_validated_data:
each["recipe"] = recipe
ingredient_set_serializer.create(ingredient_validated_data)
return recipe
```

我们重写了 `create()` 方法，该方法接收一个对序列化器实例的引用以及发送到序列化器中的已验证数据。Django 和 DRF 具备以多种方式验证（和转换）传入数据的能力，但 Fooderator 除了默认的验证（例如根据需要将字符串转换为数值）之外，没有做任何其他事情，所以这部分很简单。
因此，第一步是获取食材的数据。如果你思考一下稍后这里会发生什么，客户端最终会向我们的 REST API 的食谱创建端点 POST 一个 JSON 数据，并且该 JSON 将包含一个食材数组。Django 会解析所有这些数据，并将数据提供给我们，放在 `ingredient_set` 字段中。
所以，我们获取它，因为我们会用到它。接下来，我们调用 `Recipe.objects.create()` 方法。这使用了 `**` 符号，它为你提供了所有的关键字参数（除了那些对应形式参数的参数）。这是 Python 中的一个快捷方式，允许你向函数传递一个可变的关键字参数列表，正如这里所示。
有了这些数据，Django 知道如何创建一个实例，所以我们得到了一个填充了数据字段的 `Recipe` 模型类实例。这就是我们一对多关系中的“一”。Django 不仅知道如何创建模型类实例，还知道如何在数据库中创建一条食谱记录。然而，它不知道如何创建与该食谱记录相关的食材记录。我们必须自己来做这件事。为此，我们首先需要一个 `IngredientSerializer` 实例，我们可以通过引用 `RecipeSerializer` 实例中的 `ingredient_set` 字段来获得它（请记住，根据前面的内容，它实际上就是一个 `IngredientSerializer` 实例）。
接下来，我们遍历 Django 解析出来的食材列表。在这里，你可以看到 Python 中 `for` 循环的样子，或者至少是它的其中一种形式。由于 `ingredient_validated_data` 是一个可迭代的列表，我们可以像这样轻松地将其放入一个 `for` 循环中。然后，对于列表中的每个食材，我们将 `recipe` 字段设置为引用几行前创建的 `Recipe` 对象。这满足了一对多关系中的“多”这一部分，因为由于 Django 只支持多对一关系，这意味着每个子对象必须引用父对象（每个“多”必须引用每个“一”），现在它做到了（Django 知道如何在数据库中创建食材记录，但它处理不了的是创建时的关系）。
最后一步是使用我们之前获得的那个 `IngredientSerializer` 实例，并要求它对食材列表进行序列化。然后，我们只需返回 `Recipe` 实例，因为这就是 `create()` 方法必须返回的内容：序列化器所处理的模型类的一个实例。完成这些之后，我们现在就在数据库中保存了一份食谱，以及它的所有食材（因为得益于 Django 的 ORM 方法，这一切都在幕后自动为我们完成了）。

类似地，当更新一份食谱时，我们也必须更新食材，原因与我们在 `create()` 方法中必须自己处理它是一样的。然而，为了简单起见，我选择的方法是实际删除所有现有的食材记录，然后重新创建它们。这比尝试更新每种食材要简单，但最终效果实际上是相同的。因此，我们必须编写的 `update()` 方法中的代码看起来与 `create()` 方法非常相似，只是多了几行代码：



```
def update(self, instance, validated_data):
instance.name = validated_data["name"]
instance.description = validated_data["description"]
instance.rating = validated_data["rating"]
instance.serves = validated_data["serves"]
instance.save()
for ingredient in instance.ingredient_set.all():
ingredient.delete()
ingredient_set_serializer = self.fields["ingredient_set"]
ingredient_validated_data = validated_data.pop("ingredient_set")
for each in ingredient_validated_data:
each["recipe"] = instance
ingredient_set_serializer.create(ingredient_validated_data)
return instance
```

由于我们重写了 Django 默认会为我们执行的操作，因此必须确保实现与默认实现等效的功能，这意味着要将四个字段设置为通过 `validated_data` 集合传入的新值。完成后，我们需要在实例上调用 `save()` 方法，该方法会更新数据库（在 `create()` 方法中，我们无需自行执行此操作，因为它是 `Recipe.objects.create()` 调用的一部分）。

接下来，我们必须从数据库中删除食材记录。为此，我们将使用可用的多个查询函数之一，在本例中是 `instance.ingredient_set.all()`，因为我们当然要处理所有食材。这会执行一条 SQL 查询，返回一个名为 `QuerySet` 的对象，它本质上是以可迭代形式呈现的 SQL 查询结果，这意味着我们可以再次使用 `for` 循环对其进行迭代。对于每个结果，我们可以调用其 `delete()` 方法从数据库中删除该记录。

因此，此时数据库中有一条已更新的食谱记录，但没有食材记录。所以，和之前一样，我们需要创建这些食材记录，代码与 `create()` 方法中的相同，因为实际上，我们*正在*创建新的食材记录。最后，返回实例（一个 `Recipe` 模型类实例），以满足 `update()` 方法的约定。就这样，大功告成！

最后一个序列化器用于购物清单上的菜单项：

```
class MenuItemSerializer(serializers.ModelSerializer):
class Meta:
model = MenuItem
fields = "__all__"
```

这是最简单的序列化器，因为我们不需要执行任何特殊逻辑，也不需要从序列化中排除任何字段，所以它几乎是最精简的，但完全能够胜任工作。

最后：添加我承诺的那些视图！
现在我们已经有了模型类以及能够处理它们的序列化器，是时候编写支持每个 RESTful 端点的代码了。这些被称为“视图”，在 Fooderator 项目中，它们是相对简单的组件，你之前已在 `urls.py` 文件中将它们映射到了 URL。

首先，像通常情况一样，我们需要进行一些导入：

```
from django.http import HttpResponse
from rest_framework import status
from rest_framework.response import Response
import rest_framework.generics
import json
from restapi.models import Ingredient, MenuItem, Recipe
from restapi.serializers import MenuItemSerializer, RecipeSerializer
```

由于这些函数将提供某种 HTTP 响应，我们需要从 `django.http` 包中导入 `HttpResponse` 对象来协助完成。此外，由于我们讨论的是 REST 端点，HTTP 状态码具有特定含义，我们需要使用它们，这可以通过 DRF 包中的 `status` 对象实现。显然，我们需要渲染响应，因此也需要 `Response` 对象。我们从 DRF 需要的最后一个导入是 `generics` 对象，它提供了用于告知 DRF 我们的视图将支持哪种 HTTP 请求类型的函数，这对于构建 REST API 至关重要。然后，由于我们知道将返回 JSON 格式的数据，因此导入 Python 原生提供的 `json` 包来帮助我们生成 JSON。之后，我们当然还需要模型对象和序列化器，因此将它们全部导入。

食谱

至此，我们准备编写第一个视图，用于列出和创建食谱，代码如下：

```
class RecipeListCreateAPIView(rest_framework.generics.ListCreateAPIView):
"""此端点允许列出数据库中的所有食谱（GET），或创建一个食谱（POST）"""
queryset = Recipe.objects.all()
serializer_class = RecipeSerializer
```

呃，等等，这是一个类，而不是函数，对吧！？确实如此！这被视为“基于类的视图”（与稍后我们将看到的基于函数的视图相对），其优势在于，由于类可以继承其他类，因此它们可以自动获得功能（稍后你将看到一个“裸”Python 函数作为视图的对比示例）。在本例中，我们的 `RecipeListAPIView` 继承了 `rest_framework.generics.ListCreateAPIView` 类。这一点很重要，因为该类告诉 Django，此视图将分别处理用于列出食谱的 GET 请求和用于创建食谱的 POST 请求。你可以继承多个类，稍后你还会看到一两个，但这完全取决于你希望给定视图类处理哪些 HTTP 方法。
你在类定义后面看到的那个带有三个引号的奇怪字符串被称为*文档字符串*，它是一个字面字符串，可以跟在函数、方法、类或模块定义之后。正如我之前简要提到的，Python 中的三个引号允许你拥有跨越多行的字符串，无论它是否是文档字符串。在这里，它全部在一行上，但由于它跟在类定义之后，因此它是一个文档字符串。顾名思义，文档字符串用于记录代码（通常供各种工具使用，这通常是它们与常规 `#` 注释的区别），在我们的例子中，稍后你会看到，它们会引出一个相当强大的机制。但现在，只需注意它如何记录此函数的功能即可。
类内部的代码（在构造实例时执行）是实际执行工作的部分。默认情况下，像这样的构造函数中的代码将处理 GET 请求。`Recipe.objects.all()` 函数返回一个包含数据库中所有食谱记录的 `QuerySet`。通过将 `serializer_class` 变量设置为 `RecipeSerializer` 的实例，Django 可以为我们序列化该 `QuerySet`，并自动以 JSON 格式返回响应。正是因为这个类继承了 Django 提供的视图类，Django 才知道如何完成所有这些操作，这使得我们只需编写很少的代码就能实现此端点所需的功能。

对于创建食谱，涉及的工作稍多一些，因此我们需要自己编写代码：

```
def post(self, request, *args, **kwargs):
if serializer.is_valid():
recipe = serializer.save()
serializer = RecipeSerializer(recipe)
return Response(serializer.data, status=status.HTTP_201_CREATED)
return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```



如你所见，`post()` 方法被重写了。我们之所以需要这样做，原因与之前在 `Recipe` 序列化器中编写代码相同：因为存在一对多关系。不过，这里要做的事情少一些，因为大部分工作都由基类完成了。

`post()` 方法接收一个类的引用、传入的请求对象以及各种参数。第一步是确保序列化器能够通过调用其 `is_valid()` 方法，将传入的 JSON 字符串解析成一个 Recipe 对象。假设验证通过，我们便请求序列化器将菜谱保存到数据库（由 Django 的 ORM 功能处理）。之后，我们获取该序列化器的引用，并将刚刚创建并保存的 `Recipe` 模型对象传递给它。我们之前看到的序列化器代码已经负责确保：如果菜谱 JSON 中传入了任何食材记录，这些记录将被创建到数据库中，并正确关联到菜谱记录，从而建立关系。最后，我们只需返回新创建的菜谱，因为这是我们的创建端点所承诺的约定。为此，我们返回一个新的 `Response` 对象，并在构造时传递序列化器的 `data` 属性（它会自动为我们生成 JSON）以及一个合适的 HTTP 状态码，此处为 201 CREATED。如果由于某种原因序列化器无法解析传入的数据，我们将返回 400 BAD REQUEST。

这样就处理了菜谱的列表和创建功能。那么更新和删除菜谱呢？事实证明，这要简单得多：

```
class RecipeUpdateDeleteAPIView(rest_framework.generics.RetrieveUpdateDestroyAPIView):
"""此端点允许通过传入 ID 来更新菜谱"""
queryset = Recipe.objects.all()
serializer_class = RecipeSerializer
```

是的，仅此而已！基类——这次是 `RetrieveUpdateDestroyAPIView`，因为它处理更新和删除（也处理单个菜谱的检索，尽管我们在 Fooderator 中没有使用该功能，但在撰写本文时，似乎没有专门*只*用于更新和删除的基类）——几乎为我们处理了一切。我们唯一需要做的就是提供一个 `QuerySet` 供其操作，以及要使用的序列化器类。之后，Django 及其 ORM 魔法就知道如何从该 `QuerySet` 中删除和更新菜谱了，所以我们可以放心了！

菜单项

处理菜单项要容易得多，因为无需担心嵌套数据，所以基类几乎会为我们处理所有事情。我们只需要两个精简的类，从这一个开始：

```
class MenuItemListCreateAPIView(rest_framework.generics.ListCreateAPIView):
"""此端点列出数据库中的所有菜单项"""
queryset = MenuItem.objects.all()
serializer_class = MenuItemSerializer
```

与菜谱一样，一个类同时处理菜单项的列表和创建。我们再次只需提供一个 `QuerySet` 和要使用的序列化器类，其余的都是自动完成的。

与菜谱不同，我们无法更新菜单项，因此我们只需要一个用于删除的类：

```
class MenuItemDeleteAPIView(rest_framework.generics.DestroyAPIView):
"""此端点允许通过传入 ID 从数据库中删除菜单项"""
queryset = MenuItem.objects.all()
serializer_class = MenuItemSerializer
```

`DestroyAPIView` 基类正是我们所需要的。但是，您可能会注意到，这个类——除了基类之外——与 `MenuItemListCreateAPIView` 类完全相同，并想知道为什么它们不能合并成一个类。理论上可以，但在实践中，我找不到一个同时支持列表和删除的基类，所以我们需要两个独立的类来完成这项工作。
有一个 `GenericView` 基类，理论上您可以通过重写 `get()`、`post()`、`delete()` 等方法，在一个类中实现所有功能。但这样一来，我们实际上并没有充分利用 Django 和 DRF 的潜力，因为其意义在于让我们自己编写尽可能少的代码。不过，如果您有需要，这确实是一个选择。
就是这样！我们现在有了能够处理菜谱和菜单项所有四种 CRUD 操作的视图！
接下来，让我们在下一章讨论我们需要为客户端提供的最后一个 REST API 功能。

特殊情况：购物清单
为了向用户显示购物清单，我们必须进行一些计算。计算很简单：遍历数据库中的菜单项，对于它们引用的每个菜谱，收集所有菜谱中所有唯一的食材及其数量。食材通过名称和计量单位的组合（忽略大小写差异）来判定是否“唯一”。换句话说，一杯胡萝卜被认为与一磅胡萝卜是不同的食材。我这样做是因为用户可以自由输入单位，并且他们可能希望根据这些单位将食材视为不同的东西（我的妻子，一位专业厨师，建议这样处理，而我几乎连微波炉都不会用，所以我听从了她的建议！）。这也意味着“carrots”和“caruts”也是不同的食材，这类拼写错误完全由用户负责。

这个 API 函数的不同之处在于，我们实际上不需要 DRF 来实现它，我们需要完全自己编写一个函数。而且，这次我确实指的是函数，而不是类。我将逐段讲解，但以下代码是一个完整的函数：

```
def make_shopping_list(request):
menuitems = MenuItem.objects.all()
```

因此，我们首先定义一个函数，其参数是一个 `request` 对象，由 Django 提供。然后，函数中做的第一件事是获取数据库中所有菜单项的 `QuerySet`。

接下来，我们创建一个字典：

```
dict_shopping_list = {}
```

Python 中的字典是一个键值对象，本质上与 JavaScript 中的对象字面量相同。这个特定的字典将用于存储要在购物清单中向用户展示的食材。字典中的每一项都将以“<食材名称><计量单位>”的小写形式作为键，如前所述。每个条目的值本身将是一个对象，包含该食材的名称、计量单位和数量。

接下来，我们开始遍历菜单项：

```
for menuitem in menuitems:
print(menuitem)
ingredients = Ingredient.objects.filter(recipe_id=menuitem.recipe_id)
print(ingredients)
print(ingredient)
key = ingredient.name.lower() + ingredient.amount_unit.lower()
if key in dict_shopping_list:
print(dict_shopping_list[key])
dict_shopping_list[key]["amount"] = dict_shopping_list[key]["amount"] + ingredient.amount
else:
dict_shopping_list[key] = {
"name": ingredient.name, "amount_unit": ingredient.amount_unit, "amount": ingredient.amount
}
print("dict_shopping_list", dict_shopping_list)
```



对于每一项，我们使用 `print()` 输出它（这调用了我们在模型类上编写的自定义 `__str__` 函数），仅用于调试目的。接下来，我们按照之前描述的方式，在字典中构建配料的 `key`。Python 字符串提供了多个函数，其中之一是 `lower()`，用于转换为小写。

之后的 `if` 语句检查该键是否已存在于字典中。如果存在，则通过方括号表示法（就像在 JavaScript 中一样）从字典中按键检索对象，`print()` 输出当前值，然后 `amount` 会按当前正在处理的配料数量增加。如果在字典中未找到该键（`else` 块），则创建一个新对象，并将其作为该键在字典中的值。

在该次迭代结束时，`print()` 输出字典，以便我们确保一切符合预期。

最后一步是创建一个对象数组返回给客户端，因为我们的客户端代码需要显示这些内容，正如你将在下一章中看到的：

```
arr_shopping_list = []
for ingredient in dict_shopping_list:
arr_shopping_list.append(dict_shopping_list[ingredient])
print("arr_shopping_list", arr_shopping_list)
```

创建了一个新数组，然后我们遍历字典中的条目，使用 Python 数组提供的 `append()` 方法将对象添加到数组末尾。

完成后，我们可以轻松地将其返回给客户端：

```
return HttpResponse(json.dumps(arr_shopping_list, indent=4))
```

Python 提供了一个内置的 `json` 包，其中包含多个用于处理将 Python 类型转换为 JSON 的函数，而 `dumps()` 可能是最重要的一个。你只需将想要转换为 JSON 的内容传入，并可选地指定缩进使用的空格数（这仅在调试时便于阅读 JSON 时重要，使用它的代码并不关心），它会返回一个字符串，即生成的 JSON。在这里，我们将其传递给 `HttpResponse` 函数，以将该 JSON 返回给客户端（这与之前的 `Response` 函数不同，因为这是一个“裸”HTTP 响应，不是 Django 和 DRF 为我们创建的）。请注意，状态码将自动设置为 200，因此开发人员无需对响应状态码进行特殊处理。

我们需要做的最后一件事是添加一种通过 URL 访问此函数的方法，因为目前我们还无法做到。为此，我们必须回到 `fooderator/fooderator/urls.py` 文件中，并向 `urlpatterns` 添加一个条目：

```
from restapi.views import make_shopping_list
path("makeShoppingList/", make_shopping_list)
```

这不是由 DRF 处理的，这就是为什么它必须添加在这里，而不是在 `restapi` 应用本身中。我们还需要导入该函数，否则无法在调用 `path()` 时引用它。至此，我们拥有了一个功能齐全（至少满足 Fooderator 的需求）的 REST API，可以开始使用了！现在，让我们讨论与之相关的另外两件事：记录我们的 API 和测试我们的 API。

自动生成文档
将 DRF 与 Django 结合使用的最佳之处在于，我们可以为 REST API 自动生成一些非常不错的文档。不仅仅是文档，我们还可以自动获得一个页面，在其中可以与 API 交互以轻松测试它。

要实现这些巧妙的功能，我们需要添加一些内容。首先，在 `fooderator/fooderator/settings.py` 文件中，我们需要添加一个设置：

```
REST_FRAMEWORK = {
'DEFAULT_SCHEMA_CLASS': 'rest_framework.schemas.coreapi.AutoSchema'
}
```

这告诉 DRF 使用 `AutoSchema` 类来内省我们的视图并为其生成文档——即所谓的 API 模式。要使这一切正常工作，需要多个部分，但此设置是我们*必须*指定的唯一一项；其他所有内容都使用智能默认值自动完成（当然，如果你愿意，可以覆盖它们，甚至可以提供 `AutoSchema` 的子类来执行完全不同的操作）。

完成此操作并重新启动应用后，文档将生成，但我们仍然需要一种访问它的方式。我们可以通过在 `fooderator/fooderator/urls.py` 文件中添加一个导入和一个新的 `urlpatterns` 数组元素来实现。首先，新的导入：

```
from rest_framework.documentation import include_docs_urls
```

然后，新的元素：

```
path("docs/", include_docs_urls(title="Fooderator REST API")),
```

这两者共同作用，添加了一个 URL，Django 将通过将请求发送到 DRF 提供的 `include_docs_urls` 视图来处理它。指定的 `title` 只是文档页面上显示的标题，如果你项目中有多个 API 需要记录，这会很方便。

完成所有这些后，可以通过 URL `http://127.0.0.1:8000/docs` 访问文档页面。访问时看到的内容如图 13-5 所示。

![](img/491030_2_En_13_Fig5_HTML.png)

Fooderator REST API 的截图。该页面列出了 recipe 下的选项，包括 list 和 create，以及相关参数。

图 13-5
自动生成的 API 模式文档页面

你可以在左侧看到我们之前指定的标题，我展开了 recipe 部分并向下滚动了一点，以显示 list 和 create 端点。此处还显示了 recipe 和 menu items 的其他端点（但请注意，用于生成购物清单的视图没有显示，因为请记住该函数不是 DRF REST 端点）。如你所见，它显示了要使用的 URL 和 HTTP 方法，并且还显示了你在前面代码中看到的那些文档字符串。对于创建 recipe 的情况，它还显示了正文内容必须是什么。依我看，这真是一份非常不错的文档！

更棒的是，你可以单击每个端点旁边的“Interact”按钮。例如，查看图 13-6，我在 recipe list 端点上进行了此操作。

![](img/491030_2_En_13_Fig6_HTML.png)

列表对话框的截图。recipe 的程序代码，以及底部的发送请求选项，该选项被高亮显示。

图 13-6
使用 list 端点

我继续单击了“Send Request”按钮，这就是为什么你会在右侧看到响应（不用担心你看到的实际数据，这只是我在测试代码时使用的虚拟数据，所以它看起来不像一个合适的 recipe，至少不是我想吃的！）

对于 create 端点，图 13-7 显示了接受数据的端点的样子。

![](img/491030_2_En_13_Fig7_HTML.png)

创建页面的截图。ingredients 集合、name、description、rating 和 serves，以及 recipe 的程序代码。

图 13-7
创建新 recipe



左侧的所有字段均由系统自动提供，因为 DRF 和 Django 拥有模型类可供使用，因此它们知道需要哪些数据。对于配料集合而言，由于它需要我们在前面看到的额外代码，而不仅仅是模型中的字段，因此系统无法智能地为我们提供这些字段。不过，我们可以手动输入正确的 JSON 格式数据，然后点击“发送请求”按钮，就像我刚刚做的那样。响应结果同样显示在右侧。

因此，这个文档页面非常有用，甚至可以用来测试我们的 REST API。当然，你也可以像前面章节讨论的那样，使用 curl 来完成测试。但是，有一种事实上的行业标准工具，它能提供比单独使用 curl 或这个文档页面更强大的功能，我想现在就来讨论一下。

**使用 Postman 进行测试**

Postman（你可以在 postman.com 获取）实际上是一个多功能的工具，但就我们这里的目的而言，唯一重要的是它是一个用于处理 API 的工具。不仅仅是 REST API，任何可以通过 HTTP 调用的 API 都可以在 Postman 中使用。

这个应用长什么样呢？至少在 Windows 机器上，它看起来像图 13-8。

![](img/491030_2_En_13_Fig8_HTML.png)

我的工作区页面截图。该页面列出了食谱列表下的选项，包含 GET 和 Body 代码以及相应的参数。

**图 13-8** 首次接触 Postman

Postman 是那种可以专门写一整本书的工具——我无法在这里涵盖所有内容。但我可以指出一些最关键的元素。

首先，左侧是你的工作区。一个工作区可以包含任意数量的集合，这些集合是包含若干请求的组。从概念上讲，我倾向于将集合视为我正在处理的项目。一个集合下可以有请求和文件夹，你可以按照任何你喜欢的方式组织内容；没有固定的规则。在这里，你可以看到我设置了几个集合，一个用于我正在处理的一些针对亚马逊云服务中 Lambda 函数的测试请求。另一个用于我名为“我的应用”的秘密项目。还有 Postman Echo 集合，这个集合在你安装 Postman 后会自动出现，它允许你使用 Postman 自身提供的 API 来熟悉这个工具。

当然，还有 Fooderator 本身。在它下面，你可以看到我有两个文件夹，一个用于与食谱相关的请求，另一个用于与菜单项相关的请求。我还有一个用于生成购物清单的请求，它没有放在文件夹里，这是一个很好的例子，证明你可以在这里放置任何你喜欢的请求，而不仅仅是 RESTful 风格的请求。

在右侧，你可以看到可以同时打开多个请求，每个请求都成为一个标签页。这里，我正位于食谱列表端点的标签页上，并通过点击右侧的“发送”按钮调用了该端点。结果显示在下方。你可以查看响应本身，以及通过 JSON 上方的标签页查看响应的 Cookies 和 Headers。响应本身可以以原始形式查看，也可以以“美化”形式查看，这通常是你查看 JSON 时最希望的方式。

在响应上方，你会看到一个区域，你可以在其中输入查询参数或 Body 内容（如果你将 URL 旁边的 HTTP 方法更改为 GET 之外的其他方法）。还可以通过点击 URL 下方的标签页，向请求中添加授权数据、Headers 和 Cookies。每个标签页都有合适的输入区域供你输入数据。

你可以右键点击左侧树状结构中的元素，那里会有创建集合、文件夹和请求的选项。这就是我为 API 中的每个端点所做的操作。然后，对于每个端点，你只需输入 URL，选择正确的 HTTP 方法，根据需要提供查询参数或 Body 内容，就可以开始使用了！

这听起来已经很方便了，但 Postman 实际上还能做更多事情。例如，可以用 JavaScript 编写测试脚本，并针对你的 API 执行这些脚本，这样在创建 API 时就可以使用测试驱动开发方法。你甚至可以创建模拟服务器，来模拟你的服务器端代码最终会执行的操作。如果你想先专注于客户端代码，而暂时不过多考虑服务器端代码，这会非常方便。

而且，也许最棒的部分是：所有这些都存储在云端！你可以从一台机器切换到另一台机器，只要你创建了 Postman 账户，你所有的集合、配置以及所有内容都可以跟随你跨机器使用！

这实际上只是对 Postman 的一个高级介绍；它还能为你做更多的事情。正如我在开头提到的，Postman 是这类工具的事实标准，但它并不是唯一的选择。Insomnia（`insomnia.rest`）是一个与 Postman 类似的工具，和 Postman 一样，它提供免费版本，如果你的需求需要，也有几个付费版本。功能是相似的，尽管我个人认为 Postman 更精致、更强大一些。但在过去几年里，我也经常使用 Insomnia，从未觉得它在任何重要方面有所欠缺。

无论如何，这类工具虽然非常有用，但并非必需。你总是可以使用好用的老牌工具 curl，当然，DRF 生成的文档页面也相当不错。如果你是 VS Code 的粉丝——现在很多人都是——那么有很多用于处理 REST API 的扩展（在市场中快速搜索“rest client”，你会找到目前最流行的扩展，而且还有更多选择）。关键是，有很多方法可以测试和开发你的 REST API；Postman 只是其中之一——尽管它是一个非常好的选择！



在 API 旁提供静态内容
下一章我们将处理客户端代码，但先快速讨论如何提供静态内容——因为到目前为止，我们只讨论了构建 RESTful API。

实际上，Django 开箱即用即可提供静态内容。你只需在任意应用目录下添加一个`static`目录，以我们的`client`应用目录为例。完成此操作后，即可通过以下方式访问这些文件：

```
http://127.0.0.1:8000/static/
```

没错，就这么简单，你就拥有了一个小型网页服务器！
此时，如果你已下载本书代码，应该能够运行服务器（假设已安装 Python、Django、DRF 和 Core API）。在进入下一章前，请确保你能成功运行服务器，并最好能用 Postman 与 API 进行交互。

建议练习
关于 Fooderator 服务端，我只有三个建议，但如果你尝试完成它们，将会颇具挑战性，更重要的是，这将迫使你更深入地学习 Django、Python 和 DRF：

*   为每个菜单项添加存储宾客数量的功能，并据此计算购物清单数量。目前，我们知道每份食谱可供多少人食用，如果晚餐宾客数量恰好固定，这固然很好。但若能针对特定菜单项设定“20 人共进晚餐”，并自动计算所需食材数量，让你购买足够食物，那就更好了。

*   虽然 SQLite 是个不错的小型数据库引擎（说实话，这个评价可能还低估了它），但通常你不会在生产环境中使用它。那么，不妨尝试搭建 MySQL 服务器并将 Fooderator 连接上去？你需要研究如何配置 Django 应用以使用独立数据库，但 Django 完全支持此功能，且大部分情况下只需修改配置，很可能无需改动代码。

*   还记得有些端点我们其实并不需要吗？你能找出如何配置 Django 应用来禁用这些端点而不破坏其他功能吗？

本章小结
在本章中，我们构建了 Fooderator 应用的服务端。在此过程中，你学到了不少知识：从 Python 基础，到 Django 框架，再到如何结合 DRF 构建 RESTful 接口，以及如何用 Postman 测试 API。
下一章，我们将自然转向构建 Fooderator 客户端，这同样会带来一批新知识！

14. 喂饱你的脸：Fooderator 客户端

既然我们已经拥有一个随时待命、能够处理客户端请求的服务器和 REST API，我想是时候构建客户端了，对吧？在本章中，我们将构建 Fooderator 客户端，在此过程中，你将更深入地学习 React，包括一些“较新”的实现方式，以及两个可在项目中使用的库，同时巩固之前所学知识，创建一个用于管理食谱、菜单和购物清单的完整功能应用。
不过，在真正深入 Fooderator 代码之前，我需要简要介绍几个主题，以及我们将使用的一些新东西，以免你毫无准备！

新的组件库
在这个项目中，我们将暂时搁置 MUI，改用另一个组件库：Ant Design。Ant Design（[`https://ant.design`](https://ant.design)）是 React 开发者中另一个流行的选择，因为它提供了大量组件，所有组件都采用一致且令人愉悦的设计语言。事实上，AntD（后续我将这样简称）网站标题颇具幽默自嘲精神地自称“世界第二受欢迎的 React UI 框架”。从开发者角度看，我也发现其 API 非常逻辑清晰且一致，使用体验令人愉悦。

在图 14-1 中，你可以看到 AntD 提供的一些布局、导航和通用组件。

![](img/491030_2_En_14_Fig1_HTML.png)

Ant D 网站功能截图，包含通用、布局和导航功能。

图 14-1
AntD 提供的一些通用和导航组件

AntD 还包含丰富的数据输入组件，如图 14-2 所示。

![](img/491030_2_En_14_Fig2_HTML.png)

Ant D 网站提供的数据输入选项截图，包含可选选项、下拉菜单、复选框和上传功能。

图 14-2
AntD 数据输入组件

当然，仅有数据输入组件而没有数据展示和可视化组件怎么行？AntD 同样提供了这些，如图 14-3 所示。

![](img/491030_2_En_14_Fig3_HTML.png)

Ant D 网站提供的数据展示选项截图，网页包含 20 个带图标和数据的展示选项。

图 14-3
AntD 的数据展示组件

最后，AntD 提供了多种向用户反馈信息的组件，以及一些“其他”组件，如图 14-4 所示。

![](img/491030_2_En_14_Fig4_HTML.png)

Ant D 网站提供的反馈及其他组件窗口截图，包含 10 个反馈组件和 3 个其他组件。

图 14-4
反馈组件及一些其他组件

AntD 是免费的，不过他们也提供付费版本，增加了若干“专业版”组件，这些是此处部分组件的增强版。

我非常喜欢 AntD 的一点是其逻辑性和一致性。例如，页面上需要一个按钮？只需：

```
import { Button } from "antd";
...后续在组件代码中...
点击我
```

再简单不过了，对吧？而且非常直观，这意味着查阅文档的时间更少。再举一个例子，如果需要只接受指定范围内数字的文本字段？也很简单：

```
import { InputNumber } from "antd";
...后续在组件代码中...

```



看到了吗？对于给定的组件，你几乎可以猜出正确的属性以及所需的导入；大多数时候都没什么神秘感。  
AntD 还直接提供了暗色主题，只需导入一个样式表即可。事实上，Fooderator 将采用暗色主题构建，就是为了演示这一点。  
AntD 有很多值得喜欢和探索的地方。Fooderator 可能会用到十几个左右的组件，这应该能让你对它有个不错的了解。不过，你还需要花些时间在 AntD 官网上查看示例和文档。文档尤其展示了每个组件的大量示例，并附有完整源代码，因此当你需要弄清楚如何实现某个功能时，它是一个极好的资源。我不会建议你选择 MUI 还是 AntD，或者反过来，这是你自己要做出的选择。但我认为拥有另一个优秀的选择是一件**非常好的事情**^(tm)，这也是我为 Fooderator 选择 AntD 的原因。

**钩子、线和坠子：使用函数式组件的 React Hooks**  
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

this.setState({ count : myState.count + 1 }) }>增加计数

按钮已被按下 { myState.count } 次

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

setCount(count + 1)}>增加计数

按钮已被按下: { count } 次。

)
}
```

它确实更短了，不是吗？但更重要的是，大多数人发现它更容易阅读和理解。而这正是由那个 `useState` 东西实现的，它恰好就是一个钩子！如果你觉得它看起来像一个函数，给自己加一分，因为它确实就是！钩子只是函数而已！

**useState 钩子**  
正如你刚刚在函数式组件示例中看到的，`useState` 钩子是 React 提供的两个最常用的钩子之一，顾名思义，它允许你向函数式组件添加状态。当你调用它时，你会返回一个数组，其中第一个元素是一个变量，用于访问某些状态信息的当前值，第二个参数是一个用于更改该值的函数。状态的初始值被传递给 `useState` 钩子函数，它可以是任何你喜欢的东西：一个数字、一个字符串，或者一个包含一大堆东西的对象。在这个例子中，它只是一个数字。因此，处理这个返回数组的典型方法是将其解构为两个变量，在这个例子中是 `count` 和 `setCount`（尽管你可以随意命名它们）。然后，你可以在函数式代码中的任何地方使用这些变量，就像你在按钮的 `onClick` 处理程序中看到的那样。  
最棒的是，你可以在一个组件中拥有任意多个 `useState` 钩子调用！所以，如果你有几十个状态值要处理，你可能会决定将它们组织成两到三个对象。然后你可以调用 `useState` 两到三次，每个对象一次，然后你可以根据需要对它们进行单独操作，因为每次调用都会返回不同的变量和设置函数。  
而且，真的，关于 `useState` 钩子，以及实际上一般的钩子，基本上就是这些了。但是，在结束本节之前，我们还需要讨论 React 提供的另一个重要的钩子。

**useEffect 钩子**  
在之前的两个项目中，你看到了当组件挂载时，我们需要如何调用服务器来获取一些数据。这种需求在使用函数式组件时并不会消失，但我们不能从函数式组件中使用 `componentDidMount`，因为它是基于类组件范式中的生命周期事件。为了满足使用函数式组件时的这些需求，React 现在提供了 `useEffect` 钩子。  
React 开发者认为这些事情是“副作用”，或简称为“效果”，因为它们会影响其他组件，并且不能在函数式组件的渲染过程中完成。因此，他们想出了 `useEffect`，它告诉 React 在将更改刷新到 DOM 之后（这实际上意味着当组件挂载或重新渲染时）执行一些代码——你的效果函数。  
与 `useState` 一样，你可以在代码中拥有多个 `useEffect` 函数，每个函数都会在初始组件渲染之后以及任何和所有重新渲染之后执行。这有效地允许你钩入 React 组件生命周期，而无需使用像 `componentDidMount` 这样的旧生命周期事件处理程序。当我们在 Fooderator 代码中看到 `useEffect` 的使用时，我会再谈一些与之相关的事情，但这些是你需要了解的基础知识。



其他钩子
正如我在开头提到的，使用钩子的好处之一是能够更轻松地共享逻辑。请记住，它们毕竟只是函数，你完全可以编写自己的钩子。然后你可以在组件中使用自定义钩子，从而在组件之间共享逻辑。当然，这并不意味着以前做不到这些，但钩子让整个过程更优雅一些。

需要注意的是，钩子不会阻止浏览器更新屏幕，因此完全使用钩子编写的 React 应用通常比不使用钩子的应用性能更好、响应更迅速。同样需要注意的是，与 React 中的大多数事物一样，钩子函数是“调度”执行的，这意味着它们可能*并非总是*在你认为的时刻执行。这*通常*无关紧要，大多数情况下事情会按预期进行，但偶尔也会给你带来麻烦，所以最好牢记这一点。不过，如果真会出现问题，`useEffect` 遇到这种情况的频率远高于其他钩子。

第三方库也倾向于添加你的应用可以使用的钩子，一个合适的例子是我们将在 Fooderator 中使用的另一个新库：Hookstate。

（新）状态管理：Hookstate

在前两个应用中，状态处理的方式……有点奇怪……但这是有原因的。

你可能还记得，我们每个应用中都有一个 `state.ts` 文件，其中包含一个 `createState()` 函数。该函数返回一个对象，该对象包含了我们所有的状态，以及用于修改状态的函数。这是管理*全局*状态的一种方式，而这正是我们所需要的：在多个组件之间共享的状态。

React 新手开发者通常首先找到的替代方案是，将状态放在作为所有其他组件父级的组件中，然后通过组件树将该状态作为 prop 向下传递。这被称为*属性逐级传递*，在较小的应用中，它可以正常工作。但用不了多久，它就会变得一团糟。如果组件树中向下第十层的组件需要该状态，而它和拥有状态的顶层父组件之间的八个组件并不需要，那么这八个组件仍然需要向下传递状态 prop。可以想象，在大型应用中，这会变得非常混乱。

这就是为什么我在那两个应用中采用那种方式处理状态：它避免了属性逐级传递，并为我们提供了一个集中化的对象来存放所有状态。但是，虽然这避免了属性逐级传递的问题，在这方面更好，但自己这样处理状态有点奇怪。这通常是第三方库登场的地方，因为 React 本身并没有提供一个开箱即用的全局状态机制（现在有一种叫做 `context` 的东西，*可以*以这种方式使用，但它通常不是最佳方法，因此本书不会介绍它）。你会经常听到 Redux 这个名字，在很长一段时间里，它可能是 React 中最流行的状态管理库。还有其他一些库存在，但我这里要介绍的是一个叫做 Hookstate 的库。

我实际上觉得 Hookstate 网站（hookstate.js.org）对其的描述用一句话就完美地概括了：

*最直接、可扩展且极其快速的状态管理，基于 React 状态钩子。*

或者，换句话说：它是 React 自身 `useState` 钩子的增强版。

顾名思义，它完全基于钩子。然而，它实际上仍然可以用于基于类的组件——甚至用于非 React 代码！——但主要目的是用于函数式 React 组件。它可以提供组件级状态，以及跨多个组件共享的全局级状态。要创建一个全局状态，你只需要这样做：

```
import { createState } from "@hookstate/core";
const gs = createState(0);
export gs as globalState;
```

将该代码放在组件外部，比如放在入口 TypeScript 文件的顶部，你就拥有了一个可以在任何你想要的组件中使用的状态（当然，你还需要将 `globalState` 导入到任何需要它的源文件中），甚至可以在不在组件内部的代码中使用，无论是否是函数式组件。与 React 自身的 useState 钩子一样，你可以使用任何你喜欢的原始值或对象来创建 Hookstate 状态，并且可以有多个状态对象。

在你的函数式组件内部，你可以像这样访问状态：

```
const state = useState(globalState);
```

就是这样！从那时起，在你的组件代码中，只需引用 `state`，你就可以开始大展身手了！

要修改状态，Hookstate 提供了几个函数，但最简单的是这样：

```
state.set(1);
```

对于像这样的原始数字类型，你只需要这样做。如果你有像对象中那样的嵌套值，情况会稍微复杂一些，但也不会复杂太多，稍后你会在 Fooderator 代码中看到。

如果你只需要局部状态，你可以简单地在组件中调用 `useState()`，并传入初始值。而且，你可以在单个组件中同时拥有全局状态和局部状态，没问题。你甚至可以在一个组件中同时使用 React 原生的 `useState` 钩子来获得 React 提供的局部状态，以及 Hookstate 的局部状态（如果你愿意，还可以加上 Hookstate 的全局状态）。我建议对于局部状态，最好选择其中一种，但关键是你可以*根据情况混合搭配*。

请注意，如果你尝试在同一个源文件中同时从 React 和 Hookstate 导入 `useState`，你需要为其中一个设置别名，以避免冲突。

正如我所说，当我们进入 Fooderator 代码时，你会看到更多关于 Hookstate 的内容，但实际上并没有太多可看的，它就是这么简单！在最终进入 Fooderator 代码之前，我还需要再做一些基础铺垫，那就是关于一个叫做 React Router 的东西。



使用 React Router 规划路线
当你编写一个单页应用（SPA）时，它显然只是一个页面。这个页面的内容会随着事件的发生而变化，但它仍然只是一个页面。对于许多用例来说，这是一个很好的范式，但并非总是如此。有时，你可能希望采用更接近传统基于页面的网站的方式。有几种方法可以实现这一点，但一个流行的选择是使用路由器，而 React Router 就是这样一个路由器。

一般来说，路由器是一种在页面之间导航的方式，这里的“页面”指的是顶级 React 组件。正如你所记得的，每个 React 应用都有一个顶级组件，它是所有其他组件的父级。通常，React 应用中发生的一切，尤其是在单页应用中，都发生在这个父组件内部。

但是，当你在设计应用时，意识到实际上有几个不同的页面或视图（你可以这样称呼它们）时，会发生什么呢？例如，考虑一个留言论坛。有消息列表，然后是消息视图，你可以在其中看到消息的所有回复，然后可能还有一个管理视图，你可以在其中删除消息等。虽然它们不*必须*是独立的，但将它们做成三个独立的页面可能是有意义的，这意味着三个独立的顶级 React 组件及其下的组件树。但是，当 React 应用启动时，你只能向页面渲染一个组件，那么你该如何做到这一点呢？

路由器可以为你处理这个问题，而 React Router 是该理念最流行的实现之一。

一旦你设置好路由器，就可以像在普通的旧式 Web 应用中一样创建链接。点击链接时，浏览器的地址会更改到一个新路由，而路由对应某个 React 组件。然后，该组件会重新渲染整个页面，就像它第一次加载一样。

这样做的好处是可以维护浏览器历史记录，并且你可以使用与普通应用相同的所有功能，比如查询字符串参数。就你的浏览器而言，你是在各个独立的 HTML 页面之间导航，但在代码层面，它仍然是 React 组件。你还可以以编程方式在路由之间移动，正如你将在 Fooderator 中看到的那样。

我认为，关于如何使用 React Router 的细节在具体上下文中会更有意义，所以当我们查看 Fooderator 代码时，我会深入介绍这些细节。而且，我们几乎就要看到那段代码了，但首先，了解一下我们正在构建的内容（至少是部分内容）可能会有所帮助，对吧？我们开始吧！

首次了解 Fooderator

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

此时，我假设你已经下载了本书的代码。完成后，你需要进入 `fooderator/client/src` 目录，执行命令 `npm install` 以从云端拉取所有依赖项，然后执行命令 `npm run build-prod` 来构建代码包和 `index.xhtml` 文件（稍后会讨论这个文件，因为在你运行这些命令之前它不存在）。完成后，按照上一章所述启动服务器，然后确保 Fooderator 可以通过 `http://127.0.0.1/static/index.xhtml` 访问。

设置基础

从上一章可知，项目的基础结构基于 Django。但是，客户端如何融入该结构呢？在上一章末尾，我提到 Django 默认设置为提供静态内容。我们只需在项目下的一个应用中添加一个 `static` 目录，对于 Fooderator 来说，这位于你已在上一章创建的新 `client` 项目下。但是，代码最初是如何进入那个 `static` 目录的呢？这就是我们现在必须做的部分，因为作为一个 React 应用，我们知道我们需要（或者至少*想要*）Webpack，并且由于我们是用 TypeScript 编写应用，因此会涉及一个构建步骤。这些都不会改变，因为我们现在是用 Django 来提供代码。

客户端应用目录结构

因此，我们要做的是在客户端目录下添加另一个名为 `src` 的目录。这将是客户端的源代码目录，还将包含我们知道需要的 `package.json` 文件、安装依赖项时会出现的 `node_modules` 目录、用于 TypeScript 配置的 `tsconfig.json` 文件以及用于 Webpack 配置的 `webpack.config.js` 文件。换句话说，这个 `src` 目录与前两个应用没有太大区别。主要区别在于，当我们构建代码时，结果将放在 `fooderator/client/static` 目录中，以便 Django 可以将我们的客户端提供给浏览器。这一切都是通过执行典型的 `npm init` 命令创建的（因为请记住，在构建客户端时，它位于 Django 应用下这一事实实际上并不影响，它只是像我们之前构建过的那样一个 React 应用）。



当然，我们仍然需要一个存放实际源代码的地方，这个位置将是 `src` 目录下的另一个名为 `src` 的目录。我知道这有点令人困惑，但我认为当你看到图 14-7（它展示了完整的目录结构）时，就会更清楚了。在这个内部的 `src` 目录下，是我们的 `index.html` 文件，一切由此开始；然后我们有一个 `code` 目录，所有实际的应用程序代码都存放在这里。

![](img/491030_2_En_14_Fig7_HTML.jpg)

客户端项目文件夹结构的截图。它在 `pycache`、`node modules` 和 `static` 等标题下提供了多个选项。

图 14-7
客户端项目的目录结构

在 `code` 目录内，你可以找到 `main.tsx` 文件，它是主要的入口点，并提供了作为所有其他组件父级的顶层组件；以及包含应用程序全局状态的 `globalState.ts` 文件。当然，我们会逐一查看这些文件。再往下是一个 `components` 目录，我们所有的独立组件都存放在这里，并进一步细分为与三个主菜单图像相对应的屏幕（以及 `App.tsx`，它本身就是主菜单，因为它也是一个屏幕）。

package.json

初始化项目后，就该添加我们需要的脚本到 `package.json` 中，当然还有所需的任何依赖项。由于这里的内容与前两个项目非常相似，我将只展示不同之处（不包括像 `name` 和 `description` 属性这样显而易见的内容）：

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
至于脚本，我们需要两个。第一个是 `dev`，用于开发。在开发过程中，你需要启动 Django 项目（`manage.py runserver`），同时执行这里的 `dev` 脚本，该脚本将负责构建客户端代码并将其放入 `/static` 目录，然后监视更改。这样，你就可以在编写代码时获得实时反馈（但请注意，页面不会在更改时自动刷新）。对于生产构建，我们有一个单独的 `build-prod` 脚本，以便在一切就绪、开发完成后，我们可以生成经过适当压缩和优化的客户端代码。

一些小的 Webpack 更改

这个项目的 `webpack.config.js` 文件与前两章也几乎相同。实际上只有一个重要的变化：

```
output: {
path : path.resolve("../", "static"),
clean : false
}
```

这是为了确保构建的输出进入 `static` 目录，该目录位于外部 `src` 目录的上一级，因此使用了 `../`。
将 `clean` 设置为 `false` 也很重要，这样 Webpack 就不会在每次构建时清空 `static` 文件夹。这是因为主菜单的图像就在那里，如果不这样做，它们就会被删除，我们的菜单就无法工作了！另一种方法是将这些图像放在 `src/src` 目录中，可能放在一个 `img` 目录下，然后添加一个步骤，让 Webpack 在代码构建后将其复制进去。不过，我决定保持简单，因此采用了这个设置。

进入正题：index.xhtml 和 main.tsx
现在，我们终于可以开始探索 Fooderator 的实际代码了，从构成整个项目基础的两个小文件开始。
我已经从这个项目的所有代码中移除了所有的日志语句和注释，并对其进行了精简，以便在页面中尽可能保持简洁，但与你从 GitHub 仓库中获取的内容没有实质性变化。不过有一点需要注意：每个源文件的末尾都有一个 `console.log()` 语句。这是我个人喜欢做的一件事，因为这样我就可以在浏览器开发者工具中快速浏览，看到每个文件都已加载。你可能也想养成这个习惯，因为如果某些东西不能正常工作，它有时可以省去很多挠头苦思的时间。

index.xhtml
如你所知，你需要某种主 HTML 页面来启动一切，而 `index.xhtml` 就是那个页面。但是，为了节省一点篇幅，我不打算展示它，因为你会发现它——除了标题之外——与前两个项目中的相同文件完全一致。那么，让我们继续讨论更有趣的事情，好吗？

main.tsx

main.tsx 文件是我们应用程序代码的主要入口点，它渲染顶层组件。和往常一样，我们首先有一些导入语句：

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

Normalize 再次被用作 CSS 重置，以确保跨浏览器的一致性。接下来，导入了 AntD 样式表，这里使用的是暗色主题。之后，进行了基本的 React 导入，然后是一些与 React Router 相关的导入，我们稍后再看。最后，当然，我们需要自己的应用程序代码，否则我们无法进行下去，因此导入了四个组件，它们对应于主菜单图像所指向的三个屏幕——以及 App 组件中的主菜单本身。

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

状态之事物：globalState.ts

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
ingredient_set: Array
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
recipes: Array,
menuItems: Array
}
```

现在你明白为什么我们必须定义所有其他接口了：我们在这里需要它们！`initialLoadComplete` 属性将用于指示我们是否已从服务器加载了客户端启动时所需的所有数据（稍后会详细介绍）。`recipes` 和 `menuItems` 分别是类型为 `IRecipe` 和 `IMenuItem` 的对象数组。请注意，我们不存储任何与购物清单相关的信息，因为它是即时生成的，所以我们不需要存储。但是，我们确实希望在客户端启动时存储所有食谱和菜单项，这样我们就不必在用户操作时不断检索这些数据；我们只需要在需要时（在客户端和服务器端）应用必要的更改即可。

最后，我们现在可以创建实际的全局状态了：

```
const gs = createState({
initialLoadComplete: false as boolean,
recipes: [ ] as Array,
menuItems: [ ] as Array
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

主屏幕：App.tsx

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

组件定义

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

useEffect 钩子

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

Fooderator Client

);
```



该组件本身并不复杂。外层 `div` 为我们提供了一个可设置样式的元素，以实现我们想要的居中效果。`text-align` 设置可以轻松地水平居中所有内容，但垂直居中则需要最后三个属性。将 `position` 设置为 `relative` 允许我们设置 `top` 属性，将所有内容向下推到页面的一半位置。最后，`transform` 属性实际上通过将其向上回移一半来“抵消”这一效果。最终效果是所有内容在视口中既垂直居中又水平居中。
接下来，我们有 AntD 的 `Spin` 组件，如你所见，`spinning` 属性被设置为我们本地状态 `showSpinner` 变量的值。通过这种方式，我们可以根据需要调用 `setShowSpinner()` 来隐藏和显示该组件。因为我们希望在显示加载动画时屏蔽屏幕，所以必须将所有其他内容包裹在其中。
而“所有其他内容”只是一个用于显示标题的 `h1` 元素，以及三个包含 `Link` 组件的 `div`，每个 `div` 对应一张图片。这些 `div` 周围有一些 `padding`，这样图片就不会挤在一起，然后那些由 React Router 提供的 `Link` 组件包裹了一个标准的 `img` 标签，每个标签都引用了 `static` 目录中的一张图片。这使得它们可点击，并且由于 React Router 知道如何处理，我们只需通过 `to` 属性告诉它一个 `Link` 指向哪个路由——即我们之前导入的组件中的哪一个。
现在我们有了一个主菜单屏幕，让我们看看它们所指向的第一个屏幕。不过，我不会按顺序来，所以我们先不看 Recipe 屏幕，而是先看 Menu 屏幕。

菜单屏幕 (Menu.tsx)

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

你对 React 的导入都很熟悉，这里我们需要从 React Router 中专门导入一些东西。你很快就会明白为什么。然后，我们有 Hookstate 的导入，这次有一些新东西：那个 `none` 东西！别担心，这也是你很快就会看到用到的。接下来是 Axios，然后是一批 AntD 组件。在遇到它们时再讨论会更有意义，所以我们跳到下一行，这也与 AntD 相关。在某些情况下，你需要解构导入的内容以获取其中的“子组件”。`Layout` 组件就是这种情况。它下面有两个其他组件，`Footer` 和 `Content`，由于我们需要直接引用它们，所以必须进行这种解构。这在处理 AntD 时相当常见。最后，导入了 `globalState`，现在我们还需要两个接口以及你之前看到的 `getIndexOfRecipeByID()` 函数才能使这个屏幕工作。

组件定义

之后，我们开始定义组件：

```
export default (): ReactElement => {
const navigate: NavigateFunction = useNavigate();
```

这里的技巧是，正如你在图 14-8 中看到的，我们希望有一个标题，其中包含一个返回箭头以回到主菜单屏幕，并显示当前屏幕的标题。为了实现这种导航，我们不能使用 React Router 的 `Link` 组件，因为 AntD 要求我们以特定方式做事，但我们可以*以编程方式*实现该组件的等效功能。因此，正如你稍后将看到的，当点击那个箭头时，我们将执行一些代码，这些代码将使用这个 `navigate` 函数，该函数是通过 React Router 的 `useNavigate()` 钩子获取的。

接下来，我们获取全局状态的引用：

```
const gs = useHookstate(globalState);
```

同样，我们为加载动画设置了本地状态，因为这个屏幕也需要调用服务器：

```
const [ showSpinner, setShowSpinner ] = useState(false as boolean);
```

通常，我会尝试按照源代码文件中出现的顺序来探索代码，但在这里，我打算先跳到组件定义，因为我认为这能帮助你更好地理解流程。但请注意，在此之前*确实*有几个函数用于处理各种事件，我们稍后会查看它们。

```
return (

```

我们以加载动画开始，正如你之前所见，然后是一个 `Layout` 组件。该组件允许你定义整个页面的整体布局，通常提供页眉和页脚等内容。对我们来说最重要的是，它支持一个标题区域和一个导航箭头，以及一些标题文本，所有这些都嵌入在 `Layout` 组件下的 `PageHeader` 组件中：

```
 { navigate("/static/index.xhtml", { replace: true } ); } }>
```

如你所见，`title` 和 `subTitle` 属性允许我们显示想要的文本。导航箭头是自动创建的，但这就是我们之前从 React Router 的 `useNavigate` 钩子中获取的 `navigate` 函数发挥作用的地方。默认情况下，点击箭头没有任何作用；我们需要有一个 `onBack` 事件处理程序来实现其功能。在这种情况下，我们可以调用 `navigate()` 函数，为其提供一个指向要导航到的组件（页面）的路径。传递给它的 URL 应该看起来很熟悉，因为它与要加载的应用的基础 HTML 页面相匹配。后面的额外选项参数以及 `replace: true` 设置，告诉 React Router 完全替换页面的全部内容，我们需要这样做以避免一切崩溃！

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
之后，使用了一个 `List` 组件，与 MUI 类似，这是一个列表项集合，其中每一项都是对数组中某个元素渲染某个组件的结果。对于 AntD 列表，该数组通过 `dataSource` 属性传入，这里它就是我们全局状态对象中的 `MenuItems` 数组，并且我们需要对其调用 `get()` 方法才能操作实际的数组。你会注意到，我们不需要像在其他地方那样使用 `map()` 或类似方法来遍历数组，这是因为 AntD 在幕后替我们完成了这项工作。
在这种情况下，我们只需提供一个 `renderItem` 属性，其值是一个 React 组件，该组件将为数组中的每个元素进行渲染。对于每个元素，会渲染一个 `List.Item` 组件，其中 `key` 是菜单项的 ID。`actions` 属性为我们提供了一种在项目右侧添加按钮的方式，这里就是“移除”按钮。AntD 的 `Button` 组件，与其 MUI 同类组件一样，提供了多种多样的样式和变体。这里，我想要一个带有“主要”颜色的圆形按钮，默认情况下是蓝色。`onClick` 处理函数调用了一个 `handleRemove()` 函数，这是你之前看到的那些事件处理函数之一。它将该函数同时传递了菜单项的 ID 及其在 `MenuItems` 数组中的索引，正如你很快会看到的，这两个参数我们都需要用到。
除了 `List.Item` 组件，还提供了 `List.Item.Meta` 组件。这为 AntD 提供了一些要显示的信息，包括菜谱的名称和描述。我希望名称是可点击的，因此它被包裹在一个 `Button` 组件中。并且，由于此时我们实际上还没有菜谱的名称或描述，但我们有它的 ID，所以我们需要使用 `getIndexOfRecipeByID()` 函数，将菜谱的 ID 传递给它，以获取这两项信息（你很快就会看到这个函数；它是我之前跳过的函数之一）。

最后，我们需要在页面上有一个页脚，用于放置“添加菜谱”按钮：

```
 {
return ({ key: inRecipe.id, label: inRecipe.name });
})}/>
}>
添加菜谱

```

当我们提供 `PageHeader`、`Content` 和 `Footer` 组件时，AntD 知道如何构建我们的页面，这很不错，并且它当然知道按照我们的要求将 `Footer` 放在底部。所做的样式设置只是为了将按钮居中。但是，正如你所见，它不仅仅是一个 `Button`，还有一个 `Dropdown` 组件。这在概念上类似于基本的 HTML `select` 元素，但它的灵活性要大得多。这里，我告诉它将下拉菜单放置在触发元素的上方（`placement="top"`），并且告诉它在所包裹子组件的客户端事件上显示下拉菜单（`trigger={["click"]}`——注意它是一个数组，因此如果你愿意，可以有多个触发器），并且让箭头指向触发组件的中心（`arrow={{pointAtCenter: true}}`）。这比简单的 `select` 要强大得多，对吧？
然后，`overlay` 属性定义了列表中要显示的项目。这实际上是另一个组件 `Menu`，它可以通用地用于创建小的弹出菜单。你给它一个在 `onClick` 时调用的函数，然后是要显示的 `items` 列表。在这种情况下，它是一个数组，通过从全局状态中获取 `recipes` 数组，并为每个菜谱返回一个对象，该对象以菜谱的 `id` 作为 `key`，以其 `name` 作为 `label`。当列表中的某个项目被点击时，将调用 `handleAdd()` 事件处理函数。
最后，作为 `Dropdown` 的子组件，我们有一个 `Button`，请注意它没有 `onClick` 属性。这是因为作为 `Dropdown` 的子组件，AntD 知道如何构建它，并会处理点击事件。

事件处理函数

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

这是当点击“添加菜谱”按钮列表中的某个项目时调用的函数。它接收项目的 `key`，你从之前的代码片段中可以回忆起，这个 `key` 就是菜谱的 ID。首先要做的是检查这个菜谱是否已经在菜单中。如果我们使用 `find()` 方法在全局状态的 `menuItems` 数组中找到了该 ID，那么就会使用 AntD 的 `notification.error()` 函数来显示一个弹出通知（如果你跳到后面几页的图 14-10，可以看到它的样子）。有几种不同类型的通知函数，它们都有不同的样式（图标和颜色等），error 是其中之一（其他的包括 `warning()`、`info()` 和 `success()`）。
如果不是重复项，那么我们就进入 `else` 块。在那里，会显示旋转加载器，并根据 `IMenuItem` 接口创建一个新对象，该对象以菜谱的 ID 作为 `recipe` 属性。然后，再次使用 IIFE `async` 技巧来调用服务器，将 `MenuItem` `POST` 到正确的端点。我们收到的响应是保存到数据库中的菜单项，因此我们将其 `merge()` 到全局状态对象的 `MenuItems` 数组中，隐藏旋转加载器，并显示一个 `success()` 通知。此时，菜单项已保存到服务器端的 SQLite 数据库以及我们的本地全局状态中，屏幕将根据通常的 React 状态更改重新渲染机制自动更新。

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



在这种情况下，我们会收到两条信息：菜单项的 ID 以及它在`menuItems`数组中的索引。显示加载动画后，会向服务器发送一个 DELETE 请求，根据 REST API 语义将 ID 作为 URL 的一部分传递。这负责从数据库中删除该菜单项。接着，我们需要从全局状态的`menuItems`数组中移除该项，这就是为什么需要 ID 和索引。但问题来了——Hookstate 那个奇怪的`none`值登场了！

如何从数组中删除元素？在 JavaScript 中有多种方法，包括`splice()`和`slice()`。但还记得吗？访问全局状态时我们总是必须使用`get()`。正如我之前提到的，这是因为 Hookstate 在其外层封装了代码以便正常工作。如果你尝试用那些常规的 JavaScript 方法删除元素，会发现行不通，因为这在某种意义上"绕过了"Hookstate，它无法正确检测到变化。相反，你需要将元素设置为 Hookstate 提供的特殊`none`值。然后，Hookstate 会在后台负责实际从数组中移除该元素。请注意，这里必须使用`set()`来修改数据，就像必须使用`get()`来检索数据一样。这再次确保了 Hookstate 能感知到变化并正确执行操作。

全局状态更新后，我们只需隐藏加载动画，并让 AntD 显示一个`success()`通知，就大功告成了。

接下来是最后一个函数，它虽然不是事件处理函数，但你在前面几个地方已经见过它的使用：

```
const getRecipeForItem: Function = (inRecipeID: number): IRecipe => {
const indexOfRecipeInGSRecipes: number =
getIndexOfRecipeByID(inRecipeID, "recipes");
const recipe = gs.recipes.get()[indexOfRecipeInGSRecipes];
return recipe;
};
```

这里的目标是根据 ID 从全局状态中返回一个菜谱对象的引用。因此，首先我们需要找到该菜谱在数组中的索引，所以使用了之前从`globalState`导入的`getIndexOfRecipeByID()`函数。一旦获得索引，只需从全局状态的`recipes`数组中获取该元素的引用并返回即可。

现在，我将继续跳跃式地讲解，接下来我们会看看购物清单界面，然后才进入最大最复杂的菜谱界面及其相关的编辑对话框。

购物清单界面 (ShoppingList.tsx)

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

这里唯一的新东西是 AntD 的`Table`组件，它大致模拟了 HTML 表格，但功能更强大。

为了实现这个功能，我们需要一个接口：

```
export interface IShoppingListItem {
name: string,
amount: number,
amount_unit: string
}
```

这个接口模拟了服务器端的 MenuItem 模型类。它本可以放在`globalState.ts`文件中，与应用程序处理的数据元素相关的其他接口放在一起，但由于这些数据不存储在状态中，实际上只在这个界面需要，所以放在这里更合理。

组件定义

接下来，像往常一样，我们开始定义组件：

```
export default (): ReactElement => {
const navigate: NavigateFunction = useNavigate();
```

我们再次需要一个带返回箭头的标题栏，所以又需要 React Router 代码来实现。

然后，是一些局部状态：

```
const [ showSpinner, setShowSpinner ] = useState(true as boolean);
const [ shoppingListItems, setShoppingListItems ] =
useState([] as Array);
```

由于我们要调用服务器，所以再次需要处理加载动画，方式与菜单界面相同。然后，我们当然需要实际显示的数据，同样，由于数据只在这里需要，局部状态是个好选择。

useEffect 钩子

接下来，是一个 useEffect 钩子：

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

组件定义

现在，让我们返回组件本身，从以下代码开始：

```
return (

```

和之前一样，我们有一个加载动画，并再次使用了 AntD 的`Layout`组件，指定它应填满视口的整个垂直空间。这种情况下我们不需要页脚，所以布局将填满整个屏幕。

不过我们确实有一个标题栏，接下来是：

```
 {
navigate("/static/index.xhtml", { replace: true }); }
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

菜谱列表界面 (Recipes.tsx)

菜谱界面在概念上分为两部分：列表界面和编辑模态对话框。我们先从列表界面开始，如图 14-10 所示。

![](img/491030_2_En_14_Fig10_HTML.png)



食谱主页截图，显示了一个弹出通知。该通知确认新食谱已保存并更新。

图 14-10
食谱列表界面，同时展示了通知的显示效果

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

组件定义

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

```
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

{inIngredient.name} ({inIngredient.amount} {inIngredient.amount_unit})

);
}) }

```

AntD 的 `Card` 组件是一个简单的矩形内容容器，通常带有边框。它可以通过 `extra` 属性在右上角放置一些内容；这里放置的是“编辑”按钮。然后，嵌套在组件下的任何内容都会在 `Card` 中渲染。在这里，我为卡片添加了一些样式，使其带有投影（以及一个固定的 `width`；否则它会根据内容扩展以填充可用宽度，并添加一些 `padding` 来保持内部内容与边框的距离）。由于每个 `Card` 都是列表中的一个项目，为了让 React 满意，我们需要提供一个 `key` 属性，而食谱的 ID 是在服务器端生成的，并且始终是唯一的，因此这是一个很好的选择。
在卡片内部，只是简单地从 `inRecipe` 变量中显示食谱的属性，`inRecipe` 是传递给 `map()` 执行的函数的下一个数组元素。当处理到食材时，我们再次使用 `map()`，这次是遍历 `inRecipe` 的 `ingredient_set` 属性。对于每个食材，我们返回一个列表项（`li`）HTML 元素，因为我们正在创建一个无序（通常称为项目符号）列表（`ul`）。
非常简单，对吧？

最后，我们完成 `Content` 组件，然后页面上需要一个 `Footer`，这样我们就有地方放置“添加食谱”按钮了：

```

Add Recipe

);
};
```

这与菜单界面上的“添加食谱”按钮几乎相同，所以我想这里不会有什么意外。

事件处理函数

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



食谱编辑模态对话框（Recipes_edit.tsx）

在编辑或添加食谱时，会显示食谱编辑模态对话框，覆盖在食谱列表之上，如图 14-11 所示。

![](img/491030_2_En_14_Fig11_HTML.png)

一个用于在主页上更新食谱的对话框截图。它包含用于输入数据的字段，以及用于取消、删除和保存数据的选项卡。

图 14-11
食谱新建/编辑模态对话框，显示必填提示信息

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
const [ ingredients, setIngredients ] = useState([] as Array);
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

接下来，我们开始返回我们的组件：

```
return (

```

AntD 的 `Modal` 组件提供了一个模态对话框窗口，这意味着它会阻止其背后的内容，直到以某种方式关闭它。您可以在这里看到，从列表屏幕设置的 `editMode` 字符串如何成为 `title`，正如我之前提到的。`visible` 属性映射到列表屏幕的局部状态变量，以便此组件可以根据需要隐藏和显示。`centered` 属性的作用正如您所想象的那样：它将 `Modal` 居中！`Modal` 可以有一个 `footer`，但在本例中不需要，所以我将其设置为 `null` 以隐藏它。最后，`destroyOnClose` 属性被设置为 `true`，这样做是为了每次显示 `Modal` 时都重新创建它。这对于确保 `useEffect` 钩子每次都能触发并且一切按计划工作来说是必要的。

之后的所有内容都是该 Modal 组件的子元素，从旋转加载器开始：

```
当我们调用服务器保存或删除食谱时，需要一个旋转加载器，您将在组件完成后的事件处理函数中看到这一点。

接下来是一个表单：



```
不过，这里使用的并非 HTML 表单，而是一个 AntD 的 `Form` 组件。但它的用途完全相同：将一组数据录入组件整合成一个单一实体（即表单），并允许我们将 `Form` 作为一个整体来处理各种事务，同时支持验证、错误消息等功能。每个 `Form` 都有一个 `name` 属性，这样在需要时就可以同时拥有多个表单。`labelCol` 和 `wrapperCol` 属性定义了表单的布局，其中 `labelCol` 用于标签，`wrapperCol` 用于数据录入组件。表单被划分为多个列，因此我们需要指定标签占据多少列，以及数据录入组件占据多少列。如果你不希望它们简单对齐，还可以设置偏移量。将 `preserve` 属性设置为 `false` 可以避免后续因添加和删除配料（它们也是 Form 的子元素）而可能产生的问题。若不设置此属性，配料将无法被正确删除。`form` 属性映射回我们从 `useForm()` 钩子函数中获取的 `form` 变量，这样我们后续就可以通过该变量访问相关内容。`initialValues` 属性顾名思义：用于设置表单字段的初始值。`onFinish` 属性告诉 `Form` 在表单提交时执行哪个函数。将 `autoComplete` 设置为 `"off"` 可以禁用浏览器通常会自动执行的自动完成功能。最后，`onFieldsChange` 属性定义了一个事件处理函数，在表单发生任何变化时执行，我们稍后会讲到它，因为它对实现配料部分的功能至关重要。

基本食谱信息

现在我们有了表单，可以开始定义数据录入字段了：

表单中的每个元素都包裹在一个通用的 *Form.Item* 组件中。该组件定义了 AntD 所需的基本信息，例如字段的 *label*（标签）、在表单中的 *name*（名称）以及用于验证的 *rules*（规则）（这里指定了该字段是 *required*（必填项）以及为空时要显示的 *message*（消息））。然后，作为该 *Form.Item* 组件的子元素，才是实际的数据录入组件。在这个例子中，使用了一个基本的 `Input` 组件来提供单行文本输入字段。大多数情况下，你不需要在这一层指定任何属性，但有时也可能需要，这取决于组件的要求。

对于描述字段，我们使用了之前在查看导入语句时提到的 `TextArea`：

除此之外，基本思路是一样的。然后，对于评分字段，也同样简单：

在这个例子中，用户不需要必须提供评分（如果未更改，默认会是一颗星）。`Rate` 组件无需我们做任何额外操作，就提供了星级选择机制。很不错，对吧？

最后，是食谱的份数（服务人数）字段：

由于我们知道这里只接受数字，因此使用了 `InputNumber` 组件。因为与允许输入任何字母数字值的 `Input` 组件不同，`InputNumber` 只允许输入数字。

配料部分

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

事件处理函数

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



当通过 props 传递给 `Modal` 组件的 `recipeID` 为 `-1` 时，表示我们正在执行**添加**操作。这种情况下逻辑相当简单：我们只需利用 IIFE 技巧，通过 Axios 向服务器发起 `async` 调用，在请求体中传入 `recipe` 对象（Axios 会自动将其 `stringify()` 为 JSON 并放入请求体），然后将返回的对象合并到全局状态的 `recipes` 数组中。这会使食谱列表界面自动更新。接着，调用 `notification.success()` 函数通知用户一切按计划进行，最后隐藏 `Modal`。此时用户将回到食谱列表界面，列表中已包含新添加的食谱。

对于**更新**操作，我们会进入 `else` 分支，其逻辑几乎相同，但略有差异：

```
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

```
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



建议练习
我相信你已经想到了许多可以增强这个应用的点子，
但为了完成上一章的建议，我再给你提一个：实现菜单项中指定客人数量功能的客户端。你需要适当修改编辑对话框，可能还需要修改列表来显示此信息，然后确保将这些信息传递给服务器，并且服务器端代码能正确计算结果。表面上看这是一个相对较小的增强，但要使其正常工作——无论是客户端还是服务器端——都有很多事情要做，所以我认为这对你来说是一个很好的挑战，一定能促进你的学习。

总结
在本章中，你接触到了几个新事物。你学习了钩子（hooks），以及它们如何让你在纯函数式组件中使用 React 生命周期。你首次了解了 AntD 组件库，看到了它的一些组件在实际中的应用，并学习了如何使用它构建用户界面。你接触到了 Hookstate，它提供了一种（可以说）更好的方式来处理 React 应用中的状态。你学习了 React Router，以及如何使用它让你的用户以新的方式在应用中导航。最后，你将所有这些整合在一起，为你在上一章构建的 Fooderator REST API 构建了客户端，最终将所有部分组合起来，创建了一个完整的、可运行的（甚至可能是有用的，据我妻子说！）应用。
至此，我们已到达本书的结尾！我希望你阅读愉快，也希望我成功地为你使用现代技术和方法进行全栈开发打下了坚实的基础。当然，还有*大量*的东西需要学习，即使是我们一起探索过的内容，也有许多细节未曾深入涉及（毕竟，我的编辑和出版商只允许我写这么多页！）。但当你更深入地研究我们讨论过的内容，并了解这些激动人心的技术还能为你做些什么时，前方还有一条令人兴奋的道路等着你。
所以，非常感谢你陪伴我走过这段旅程，我们江湖再见……呃，抱歉，一时走神跑到科幻世界里去了。不，等等，你知道吗？我就要这么说！现在你能开始构建的东西，其潜力是无限的……而星星就在天空中……所以，是的，让我们这样结尾：
我们江湖再见，在那些（*现代全栈开发*）的摇滚巨星之中！

索引

A

addContact() 方法

addContactToList() 状态修改器方法

addMailboxToList() 方法

AJAX

Android

AntD 数据

anyMovesLeft() 函数

App.tsx 源文件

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

useEffect 钩子

原子性、一致性、隔离性、持久性 (ACID)

AutoSchema 类

Axios

B

Babel

箭头函数

.babelrc 配置文件

浏览器

安装

npx babel test.js 命令

npx 命令

输出

插件

预设

env 预设

react 预设

test.js 文件

转译器

Babel 加载器

BannerPlugin

Base64 编码

BaseLayout

BaseLayout 组件

BaseLayout.tsx

基本可用、软状态、最终一致性 (BASE)

BattleJong

Express 库

游戏设计

麻将连连看布局

消息，完成

消息，匹配

node 模块

项目设置

需求

server.ts

洗牌棋盘

牌/棋盘布局

tsconfig.json 文件

TypeScript

WebSocket

Bundle

Base64 编码

好处

聚合

多个 bundle

C

回调函数

canTileBeSelected() 函数

Chrome 开发者工具

基于类的组件

clearMessages() 方法

客户端，BattleJong

添加库

断言

攻击牌

BaseLayout 组件

canTileBeSelected()

代码

控制

ControlArea.tsx

自定义类型

游戏状态消息

处理函数

辅助函数

HTML 文档

接口

main.tsx 文件

消息

PlayerBoard 组件

渲染过程

需求

科幻风格

分数

send()

设置项目

socketComm.ts 源文件

源文件

状态对象

state.ts

tileClick()

tsconfig.json

TypeScript

CMD 命令



命令行界面（CLI）

CommonsChunkPlugin

componentDidMount() 方法

componentDidUpdate() 方法

CompressionWebpackPlugin

计算机科学理论

条件渲染

config.ts 文件

connect() 函数

ContactList.tsx 文件

contactName 字段

contacts.ts 文件

Contacts.Worker.addContact()

Contacts.Worker.deleteContact() 方法

ContactView

ContextReplacementPlugin

COPY 命令

CopyWebpackPlugin

核心 API

create() 函数

create() 方法

createState() 函数

createState() 方法

跨域资源共享（CORS）

CSS Grid

CSSProperties

CSS 重置

Curl 命令

D

DBeaver 社区版

装饰器

类装饰器

experimentalDecorators

表达式

工厂函数

logConstructor() 函数

运行时构造函数

类型

DefinePlugin

delete() 方法

deleteContact() 方法

deleteMessages() 方法

依赖图

descriptionValidator() 函数

devServer 属性

Dialog

disableEscapeKeyDown 属性

名为 dist 的目录

Django

创建应用

创建项目

Web 应用

Django REST 框架（DRF）

添加端点

创建模型

菜单项

迁移

配方

设置

购物清单

DllPlugin

Docker

附加容器

BattleJong

命令

组件

容器

中心

安装

列出镜像

MailBag

自有镜像

拉取镜像

搜索镜像

查看容器日志

虚拟机

Docker RUN 命令

Docker 专用命令

文档字符串

文档

E

emailjs-imap-client 模块

EnvironmentPlugin

兼容 ES5 的浏览器

EslintWebpackPlugin

EvalSourceMapDevToolPlugin

事件处理函数

execute() 函数

executemany() 函数

基于 Express 的 RESTful 接口

Express 库

F

Facebook 开发者

反馈组件

文件系统（fs）模块

飞天面条神教（FSM）

Fooderator

目录结构

全局状态

index.xhtml

主菜单

main.tsx

package.json

webpack 更改

Form.Item 组件

form.setFieldsValue() 函数

函数式组件

自定义钩子

Hookstate

React Router

useEffect 钩子

useState 钩子

函数式 React 组件

G

gameState 属性

泛型

优势

演示

echoMe() 函数

echoNumber() 函数

接口

logTypes() 函数

TypeScript

类型变量

getContacts()

getDerivedStateFromProps() 方法

getIndexOfRecipeByID() 函数

getMailboxes()

getMessageBody() 因素

getMessageBody() 方法

get() 方法

getSnapshotBeforeUpdate() 方法

globalState.ts 文件

谷歌的 Material 设计语言

H

hideShowPleaseWait() 状态修改器方法

Hookstate

热模块替换（HMR）

HotModuleReplacementPlugin

HTML 文件

HtmlWebpackPlugin

HTTP 方法

HTTP 模块

HTTP 响应码

HTTPS 模块

虚拟机监控器

I

IContact 接口

IgnorePlugin

iListItemButton

IMAP 服务器

IMAP.ts 文件

IMAP Worker 类

IMAP.Worker.deleteMessage()

IMAP.Worker.getMessageBody() 方法

imapWorker.listMailboxes()

立即调用函数表达式（IIFE）

index.js 文件

indexOfRecipeInGSRecipes() 函数

IngredientSerializer 类

InputProps 属性

Instagram

接口

与类

扩展

方法

对象

互联网工程任务组（IETF）标准

ISelectedTile

is_valid() 方法

J, K

JavaScript

代码

引擎

eval() 函数

语言特性

库

源文件

JavaScript XML（JSX）

编译

嵌入组件

JavaScript

main.jsx

MaterialButton 组件

嵌套

React.createElement()

语法

JSON

L

LimitChunkCountPlugin

listContacts() 方法

ListItemAvatar

listMailboxes() 方法

加载器

logConstructorFactory() 函数

长期支持（LTS）

M

麻将

MailBag

app.use() 函数

消息数组

BaseLayout

客户端

client.connect() 方法

connectToServer() 方法

CORS

自定义中间件

环境

错误处理器

Express 应用

初探

函数

IMAP 服务器工作

IMAP.ts 代码

导入

接口

联系人

定义

邮箱

消息

logLevel 属性

main.ts 文件

消息

正文

删除

空消息

列表

发送

模块

MUI

NeDB

解析

path.join() 方法

项目设置

需求

RESTful 端点

REST 函数

sendMessage() 方法

SMTP.Worker

源文件

React 中的状态

静态中间件

测试

内容

curl

DELETE 方法

整体测试

TLS 连接

类型

用途

Worker 类

MailBag 客户端应用

MailBag 服务器

邮箱

基本需求

客户端项目

删除联系人

删除消息

收件箱按钮

index.xhtml

列出邮箱

main.tsx

新建联系人按钮

新建消息按钮

源文件概览

邮箱消息列表



MailboxList.tsx 文件

main.css 文件

MainLayout.tsx 文件

main.tsx

map() 方法

Material design 设计语言

Material design 设计语言

messageBody

messageFrom

MessageList 组件

MessageList.tsx 文件

messageSubject

messageTo

MessageView 组件

MessageView.tsx

元编程

微软技术

MinChunkSizePlugin

我的世界

MiniCssExtractPlugin

模块

modules.exports 变量

MUI 库

N

命名空间

*对比* 类与接口

编译时

创建

定义

导出类与接口

homeworld 变量

IIFE

导入

JavaScript 代码

关键字

main.js 文件

嵌套

将单个文件拆分为多个文件

someFunc()

TypeScript 特有语法

变量与函数

NeDB

网络请求

NewContactIcon

NewMessageIcon

Node

方面

回调函数

创建模块

定义

事件驱动/单线程

Express 模块

一流的运行时环境

导入模块

安装

I/O 操作

JavaScript 运行时

nodemailer 模块

NPM 项目

package.json

request 模块

require() 函数

server.js

服务器

服务器软件琐事

server_time.js

启动命令

技术细节

文本编辑器

琐碎练习

URL

V8 JavaScript 引擎

Web 服务器

世界时间 API

node_modules 目录

Node 包管理器 (NPM)

缓存

命令

dedup 命令

定义

依赖项

Express 模块

模块

MyFirstNodeProject

package.json 文件

元素

包

发布/取消发布

搜索

更新

包安全

prune 命令

NoEmitOnErrorsPlugin

NormalModuleReplacementPlugin

NoSQL

NPM 命令

NpmInstallWebpackPlugin

NPM package.json 文件

空值合并

O

onChange 处理函数

onClick 处理函数

onClose 属性

on() 方法

可选链

OS 模块

P

package-lock.json 文件

path() 函数

Path 模块

PHP

插件

“轮询”方法

Polyfill 方法

post() 方法

Postman

Process 模块

ProgressPlugin

属性逐级传递

ProvidePlugin

PWA（渐进式 Web 应用）

Python

python.org 网站

Q

查询字符串模块

R

React

动作

优势

Bookmark 类

CDN

特性

客户端特性

组件生命周期

组件

定义

开发者

Facebook

第一个 React 应用

HTML 文档

Instagram

JSX

标志

属性（props）

默认属性

属性类型

属性的未来

React.createElement() 方法

react-dom 包

render() 方法

质疑

start() 函数

状态

Bookmark 类

回调机制

子元素

构造函数

成员变量

React.createElement() 方法

setState() 方法

setState() 对象

更新函数

样式

Bookmark 标题

Bookmark 组件

定义

对象映射

React.createElement()

styles.js 文件

事物

用途

虚拟 DOM

React 代码

React 组件

ReactElement

React Router

README.md 文件

createSocketComm()

Recipe.objects.all() 函数

Recipe.objects.create() 方法

关系型数据库管理系统 (RDBMS)

render() 方法

表述性状态转移 (REST)

优势

组件

概念

数据格式表示

定义

HTTP 方法

响应状态码

URL

require() 表示法

REST 端点

联系人

添加

删除

列表

邮箱列表

消息

删除

getMessageBody() 函数

列表

发送

RESTful API

round() 函数

S

saveContact()

语义化版本控制

send() 方法

sendMessage() 状态方法

序列化器

ServerInfo.ts 文件

setIngredients() 状态修改方法

setState() 方法

shouldComponentUpdate() 方法

showComposeMessage()

showContact() 方法

showHidePleaseWait() 方法

shuffle() 函数

单页应用 (SPA)

SMTP 服务器

SMTP.ts 文件

Source map

app.js.map 文件

Chrome 开发者工具

代码

关联

示例

source map 行

tsc

SourceMapDevToolPlugin

展开运算符

startupFunction() 函数

state.fieldChangeHandler() 方法

有状态组件

state.setCurrentMailbox()

state.showComposeMessage()

stillPlaying 属性

严格空值检查模式

“严格类型检查选项”

结构化查询语言 (SQL)

T

Table 组件

TerserPlugin

文本字段

第三方库

tileClick() 方法

Toolbar.tsx 文件

传输层安全 (TLS)

Tree shaking

tsconfig.json 文件

ts-loader

类型“断言”

类型转换

TypeScript

抽象类

操作，游乐场

alert() 消息

app.js 文件

app.ts 文件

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

ES6 特性

特性

函数声明

getters/setters

humanName 参数

index.xhtml

继承

与 JavaScript

let 和 const 关键字

成员可见性

预执行步骤

属性

sayHi() 函数

展开运算符

./src/index.ts

静态成员

模板字面量

tsc 编译器

类型推断

类型

any

数组

boolean

自定义

枚举

函数

never

null

number

对象

string

元组

联合

void

变量声明

版本

TypeScript 编译器

U

update() 方法

updateContact() 函数

URL 模块

useEffect 钩子函数

useState 钩子

Utilities 模块

V

虚拟环境

虚拟机 (VM)

W

Web 开发

Webmail 系统

Webpack

webpack.config.js 文件

Webpack 配置

Webpack 文档

Webpack 初始化过程

Webpack 加载器

Webpack 监控

webpack.ProgressPlugin

WebSocket 协议

WebSockets

WelcomeView.tsx

Worker.listContacts() 方法

万维网

X, Y, Z

XHP

XMLHttpRequest 代码

XMLHttpRequest 对象

```

```

```

```

```

```

```

```
