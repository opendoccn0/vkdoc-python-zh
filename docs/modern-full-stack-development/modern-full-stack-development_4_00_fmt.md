# 4. 更多内容：React 进阶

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

# 现在，整合所有内容

既然我们已经了解了 JSX 是什么、它的语法形式，以及如何将其编译为有效的 JavaScript，那么现在就把所有碎片拼凑起来吧！这里，我们将采用上一章中非常简单的示例，并用 JSX 重写它。

首先，取出上一节创建的那个简单项目，并将 `test.jsx` 重命名为 `main.jsx`。这是我们的源文件，它将被编译成纯 JavaScript。但是，要使用最终产物，我们还需要一个 HTML 文件。因此，创建一个名为 `index.xhtml` 的文件，并将以下内容插入其中：

```html
<html>
<head>
    <title>Intro To React</title>
</head>
<body>
    <div id="mainContainer"></div>
    <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel" src="main.js"></script>
</body>
</html>
```

这与你在上一章中看到的内容基本相同，只是去掉了所有 React 代码。取而代之的是，我们导入了一个尚不存在的 `main.js` 文件。

那么，现在就来生成这个 `main.js` 文件吧！首先，我们需要一些 JSX 来编译成它。为此，将 `main.jsx` 的内容替换为以下代码：

```jsx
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
<li>
<h2 style={this.titleStyle}>{this.title}</h2>
<a href={this.props.href}>{this.props.description}</a>
<button onClick={() => {
this.title = this.title + "-CHANGED";
this.setState({});
}}>
Click me
</button>
</li>
);
}
}
ReactDOM.render(
<div>
<h1>Bookmarks</h1>
<ul>
<Bookmark title="Etherient" href="https://www.etherient.com" description="The home page of Etherient" />
<Bookmark title="Frank's Site" href="https://www.zammetti.com" description="The web home of Frank W. Zammetti" />
</ul>
</div>,
document.getElementById("mainContainer")
);
}
```

我所做的只是将上一章最终示例的代码拿过来，并把所有 `React.createElement()` 调用替换为等价的 JSX。我在自定义 Bookmark 组件的定义以及 `ReactDOM.render()` 中创建的组件树中都进行了替换。希望你会同意，这样看起来更简洁，也更容易理解。

完成这些之后，现在我们可以编译 JSX 了：

```bash
npx babel main.jsx --out-file main.js
```

哦，不过如果你现在就这样做，会看到一个错误信息：“Support for the experimental syntax ‘classProperties’ isn’t currently enabled.” 要解决这个问题，我们需要安装另一个 Babel 插件来提供对该语言特性的支持：

```bash
npm install --save-dev @babel/plugin-proposal-class-properties
```

我们还需要告诉 Babel 使用它，因此在 `.babelrc` 中添加一条配置：

```json
{
"presets": [ "@babel/preset-react" ],
"plugins": [ "@babel/plugin-proposal-class-properties" ]
}
```

完成之后，编译应该会成功，我们就会得到一个可以使用的 `main.js` 文件。该文件的内容应该类似于这样：

```javascript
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

嗯，这和我们上一章写的不完全一样，对吧？但它在高层面上确实有些相似，而这才是关键，因为它证明了我们的 JSX 被编译成了正确使用 React 的纯 JavaScript。现在，如果你在浏览器中加载 `index.xhtml`，应该会看到与上一章示例相同的界面，包括按钮点击事件处理。

简而言之，这就是 JSX！

**注意**

我忘了提一件事，你从第 3 章开始就看到了：这些 HTML 文件中用于 script 标签的那些 unpkg URL。`unpkg.com` 是一个快速、全球性的内容分发网络（CDN），服务于 `npmjs.org` 上的所有内容。你可以使用如下格式的 URL 快速轻松地从任何包中加载任何文件：`unpkg.com/:package@:version/:file`，这非常方便，尤其是在开发初期，你可能只想有一个单独的 HTML 文件并随意摆弄时。

## Props 何去何从？

JSX 让我们能够像使用直接的 `React.createElement()` 调用一样轻松（甚至可能更轻松）地将 props 传递给组件。你在之前设置 `MaterialButton` 颜色时已经见识过了。但是，当 prop 的值不是那样静态时该怎么办呢？这时 prop 表达式就派上用场了。下面是一个传递 prop 的例子，这里我们将一个变量颜色传递给之前的 `MaterialButton` 组件：

```jsx
const buttonColor = "red";
const button = <MaterialButton color={buttonColor}>Click Me</MaterialButton>;
```

现在，当创建 `MaterialButton` 组件时，`buttonColor` 变量的值将作为 `color` prop 的值传递。

花括号内可以包含任何有效的 JavaScript 表达式，因此我们可以这样做：

```jsx
color={buttonColor + "Alt"}
```

你也可以使用表达式传递字符串字面量。所以，`color="red"` 等同于 `color={"red"}`。除非你想一致地使用表达式表示法，否则没有真正的理由偏好其中一种。React 和 JSX 对此并不在意。

还要注意，如果你不为 JSX 语法中的 props 传递任何值，它们将默认为 `true`。所以，`<MaterialButton enabled />` 等同于 `<MaterialButton enabled={true} />`。

当你想要将现有对象的所有属性作为 props 传递给组件时，也可以对 prop 值使用展开运算符。例如：

```jsx
<MaterialButton color="red" enabled={true} />
```

你可以使用展开运算符以不同的方式编写：

```jsx
const props = { color : "red", enabled : true };
<MaterialButton {...props} />
```

如果你有多个需要动态设置的 prop 值，并且需要在组件构建之前在代码的其他地方“计算”这些值，这会很方便。

## 默认 Props

回想一下之前，实际上是在上一章，我说过父组件总是将 props 向下传递给它们的子组件，然后子组件可以随意使用它们（或者根本不使用——完全由它们决定！）。这在大多数情况下都很好，但如果一个组件没有将特定的 prop 向下传递给子组件会发生什么？没有什么强制要求父组件必须将所有 props 都传递给它的子组件，所以这种情况是有可能发生的。

你可以做的一件简单事情是，在子组件中，像这样：

```jsx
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

```jsx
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

然而，即使你想坚持使用普通的旧 JavaScript，拥有某种数据类型的概念通常也是一件非常好的事情。想象一下，如果你有一个组件上的 prop 期望一个数字，它可能用这个数字进行一些计算，然后显示输出。如果你错误地传递了一个字符串会发生什么？嗯，React 及其底层的 JavaScript 会尽力处理你给它们的东西。在某些情况下，你可能会得到一个有效的结果显示。但在其他情况下，底层发生的类型强制转换可能会导致一个无意义的答案（这是经典的 JavaScript 面试题：`7+7` 和 `7+"7"` 的区别是什么，它们各自的结果是什么——如果你不知道每个会产生什么结果，请现在就去试试，然后去阅读关于类型强制转换的内容，因为这是你在进行 JavaScript 开发时通常需要了解的东西）。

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

### 注意

有一个值得特别提及的是 `PropTypes.element.isRequired`。这告诉 React，你的组件需要且仅需要一个子组件。这种情况相当常见，因此我想特别提一下。

## 组件生命周期

关于 React，我想讨论的最后一个主题是组件生命周期。你已经见过其中一个：`render()` 方法。但是，虽然 `render()` 确实是我们通过组件最终想要达到的目标，但它并非全貌。

每个 React 组件都会按照一个明确定义的顺序经历一系列不同的阶段，如图 4-1 所示。

![](img/491030_2_En_4_Fig1_HTML.png)

图 4-1 React 组件的生命周期事件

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

### 注意

还有少数其他可用的方法，但它们现在被视为遗留方法，不鼓励开发者使用，因此我在此不再描述。不过我想提一下，以防你看到使用它们的代码，你会意识到这可能是有效的代码，但不再是应该遵循的代码，而且，很有可能，当 React 未来更新完全移除对这些生命周期事件的支持时，这些代码将会被破坏。

## 总结

在本章中，你了解了更多 React 概念，包括 JSX、组件生命周期、PropTypes 和默认 props。伴随着 JSX，你还简要了解了 Babel。这为你提供了使用 React 所需的所有工具，为后续的应用程序代码做好了准备。
但在应用列车离站之前，还有一个预备主题需要了解，那就是从 JavaScript 迁移到 TypeScript。