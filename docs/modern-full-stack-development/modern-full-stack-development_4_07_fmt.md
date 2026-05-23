# 11. 娱乐时间：BattleJong，客户端

在上一章中，我们开始构建 BattleJong，我们的小型“社交”麻将游戏。现在，是时候深入并创建客户端了，大部分游戏代码都在这里。
让我们先谈谈我们要构建什么，这样你终于可以看到这个东西长什么样了！

## 我们要构建什么？

在上一章中，你看到了典型的麻将游戏是什么样子。BattleJong 看起来基本相同，但由于我是一个超级科幻迷，我会给它增添一些科幻色彩，如图 11-1 所示。

![](img/491030_2_En_11_Fig1_HTML.png)

一张古老中国游戏的截图。它有 107 个带有不同剪贴画的小方块，右侧是玩家的分数。

图 11-1
古老的中国游戏遇见未来！

这里的布局非常简单：左侧是你的游戏板，右上方是“控制”区域。控制区域将显示你当前的分数和对手当前的分数，下方还有根据游戏状态变化的消息。你也可以看到，我点击了最上面的牌，使其处于高亮状态。
实际上，这就是 BattleJong 客户端在视觉上的全部内容。

## 基本需求

鉴于上述的简洁性，需求都很直接：

*   通过访问服务器的 URL 在浏览器中加载客户端后，如果你是第一个玩家，你将处于“等待”状态，直到另一个玩家连接到服务器。
*   一旦另一个玩家连接，或者如果你是第二个连接的玩家，游戏将自动开始，游戏板出现在左侧。
*   你按照上一章讨论的麻将接龙基本规则进行游戏，直到牌局被清空或陷入死局。一旦发生任何一种情况，你将再次进入等待状态，直到你的对手也完成游戏。
*   一旦两位玩家都完成游戏，控制区域将显示获胜者。
*   点击一张牌（假设它是可用的），它会高亮显示。

仅此而已！

## 设置项目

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

## 一些 tsconfig.json 的更改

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

## 一些 webpack.config.js 的修改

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

## 添加库

就库而言，这个项目不需要新的库，只需要 React（自然）和 normalize.css：

```
npm install normalize.css@8.0.1 --save
npm install react@18.2.0 --save
npm install react-dom@18.2.0 --save
```

这没花多长时间，对吧？

## 添加类型

与库一样，只需要少数几个 TypeScript 类型：

```bash
npm install @types/react@18.0.15 --save-dev
npm install @types/react-dom@18.0.6 --save-dev
```

这为我们提供了这个项目所能拥有的所有 TypeScript 优势，所以现在我们可以深入了解构成项目的文件了。

## 源文件概览

虽然不像服务端的单个源文件那样精简，但客户端需要处理的文件也不多：

*   `src/index.xhtml` – 我们的主入口点
*   `src/css/main.css` – 一个单独的样式表
*   `src/code/d.ts` – 一个我们稍后会深入探讨的文件，用于处理你尚未见过的 TypeScript 相关内容
*   `src/code/main.tsx` – 我们的主代码入口点
*   `src/code/socketComm.ts` – 包含通过 WebSockets 与服务端通信的代码
*   `src/code/state.ts` – 一个状态对象，就像在 MailBag 中一样（类似地，大部分有趣的代码都在这里）
*   `src/code/components/BaseLayout.tsx` – 同样与 MailBag 一样，是一个位于组件树顶部的 React 基础组件
*   `src/code/components/ControlArea.tsx` – 用于右上角控制区域的组件
*   `src/code/components/PlayerBoard.tsx` – 本质上是应用的主要组件，游戏面板所在之处

还有一个 `img` 目录，其中包含 42 个文件，分别命名为 `tile101.png`、`tile102.png`，依此类推。显然，这些是棋盘上使用的 42 张牌面图像。

### 起点：index.xhtml

与 MailBag 一样，一切从一个简单的 HTML 文档 `index.xhtml` 开始：

```html
<html>
<head>
    <title>BattleJong</title>
</head>
<body>
    <div id="mainContainer"></div>
</body>
</html>
```

同样，与 MailBag 一样，这里没什么可看的，因为 React 将构建 UI，为此我们需要一些代码，这就引出了……

### 真正的起点：main.tsx

我们从 `main.tsx` 文件开始，其中有一些导入语句：

```typescript
import "normalize.css";
import "../css/main.css";
```

与 MailBag 一样，我们希望样式方面有一个干净的基础，所以引入了 `normalize.css`。然后，我们应用特定的样式表 `main.css` 也被导入。该文件中没有很多样式定义，但我会在后续代码中遇到样式类时逐步介绍它们。

之后，导入 React：

```typescript
import React from "react";
import { createRoot, Root } from "react-dom/client";
```

最后，`BaseLayout` 组件也是如此。它将位于组件层级结构的顶端，并包含所有子组件的状态：

```typescript
import BaseLayout from "./components/BaseLayout";
```

并且，一旦全部导入完毕，就可以渲染我们的界面了：

```typescript
const baseComponent: Root = createRoot(document.getElementById("mainContainer")!);
baseComponent.render(<BaseLayout />);
```

在应用执行的这个阶段，你会看到基本的屏幕，不过游戏面板最初是隐藏的（除非你是第二个连接到服务器的玩家），所以它基本上是一个空屏幕。不过，这总算是开了个头！现在，让我们看看那个 `BaseLayout` 组件为我们准备了什么。

### 基本布局：BaseLayout.tsx

`BaseLayout` 组件以一些 React 导入语句开始，正如你对一个 React 组件所合理预期的那样：

```typescript
import React, { Component } from "react";
```

然后，我们有三个应用导入，一个用于 `ControlArea` 组件，一个用于 `PlayerBoard` 组件，还有一个用于我们的状态对象代码：

```typescript
import ControlArea from "./ControlArea";
import PlayerBoard from "./PlayerBoard";
import { createState } from "../state";
```

之后，就该构建组件了。它是这样开始的：

```typescript
class BaseLayout extends Component {
    state: any = createState(this);
```

我再次使用了与 MailBag 中相同的模式，即状态位于最顶层的对象中，并且状态对象是通过调用 `createState()` 来构建的，你稍后会看到这段代码。

接下来，我们遇到了 `render()` 方法：

```typescript
    render(): JSX.Element {
        return (
            <div className="appContainer">
                <div className="playerBoard">
                    <PlayerBoard state={this.state} />
                </div>
                <div className="controlArea">
                    <ControlArea state={this.state} />
                </div>
            </div>
        );
    }
}
```

注意 `render()` 的返回类型是 `JSX.Element`。这当然是一个 React 类型，并且因为我们希望充分利用 TypeScript，指定这个类型是个好主意。

所有内容都包含在一个 `<div>` 中，并且这个 `<div>` 应用了来自 `main.css` 的 `appContainer` 样式类，具体如下：

```css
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

整个元素需要在水平和垂直方向上都居中，这就是 `left` 和 `top` 值发挥作用的地方。但这只有在 `position` 设置为 `absolute` 并且元素定义了 `height` 时才有效，所以这两点都做到了。然后，居中对齐拼图的最后一块是：平移变换。这会将最顶层的 `<div>` 向左和向上移动一半的距离，综合起来，就实现了我们想要的居中对齐。我还应用了蓝色边框并圆角化，使其看起来更美观，并在整个元素周围应用了投影（向所有四个方向延伸），使其呈现出一种发光的黄色效果。最后，`display` 设置为 `grid`，并定义了两列，第一列用于游戏面板，第二列用于控制区域。

说到游戏面板，它是层级结构中的下一个元素，应用了 `playerBoard` 样式类，该类定义如下：

```css
.playerBoard {
    grid-column : 1 / 2;
}
```

正如你从之前的项目中了解到的，这会将这个 `<div>` 放入第一列。然后，在这个 `<div>` 中放入一个 `PlayerBoard` 组件，并将状态对象传递给它。显然，我们稍后会研究这个组件。

第二个子 `<div>` 是第二列，也是控制区域所在的位置。它应用了以下样式：

```css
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

在这种情况下，我不希望控制区域占据整个列，所以我定义了一个 `height`。我还添加了一些 `margin` 和 `padding`，以防止其内容紧贴边框（并在外边框和控制区域的边框之间提供一些间距）。当然，我必须告诉网格布局这个元素在网格中的位置，所以这一点已经完成了。最后，控制区域被赋予了一个带圆角的边框，同样只是为了美观。

控制区域容纳了名副其实的 `ControlArea` 组件，为什么不现在就深入了解一下呢？

### 反馈与状态：ControlArea.tsx

`ControlArea` 组件是右上角的区域，用于显示分数，以及在游戏生命周期的不同阶段显示消息。它一点也不复杂，但确实引入了一个新的 React 概念：

# React.Fragment 与 PlayerBoard 组件详解

## React.Fragment 的用途

这个 `React.Fragment` 是干什么用的？
嗯，你回想一下，`render()` 方法必须始终返回一个单一的组件。当然，这个组件可以有任意数量的子组件，但归根结底，返回的是一个单一的顶层组件。但是，当你真正需要返回的是一个组件列表时会发生什么？你将不得不找到某个组件作为它们的父组件。虽然这通常很容易（并且经常有很多选择，`<div>` 非常常见），但如果你能返回一个组件列表而不向 DOM 添加额外的节点，那不是很好吗？因为请记住，当你返回一个组件时，就会发生这种情况：HTML 将被生成并添加到 DOM 中。而且有时，事情并没有那么简单：请记住，你添加到层级结构中的每个组件都有一个 `render()` 方法，并且所有这些方法都必须返回一个单一的组件。

为了说明这一点，想象一下你试图渲染一个普通的旧 HTML 表格，并且你创建了一个 `Table` 组件以及一个嵌套在 `Table` 组件下的 `TableHeader` 组件用于表头。HTML 表格通常有多个列标题，所以 `TableHeader` 组件可能看起来像这样：

```jsx
const TableHeader = () => (
  <tr>
    <th>Column 1</th>
    <th>Column 2</th>
    <th>Column 3</th>
  </tr>
);
```

希望你能看到问题所在：你会遇到编译器警告（或错误，取决于设置），因为你试图从 `render()` 返回多个项目（请记住，当像这样使用函数式组件方法时，`render()` 是隐式的）。如果你尝试将所有 `<th>` 元素包裹在一个 `<div>` 中，这可以解决编译器问题，但会导致无效的 HTML，因为在表格的那个位置 `<div>` 是无效的。所以，这不是一个好的解决方案。

这就是 `React.Fragment` 的用武之地。它充当父组件，但与 `<div>`（以及大多数其他组件）不同，它本身不输出任何 HTML。它严格来说是一个用于子组件的容器。在这种情况下，我有一个 `<div>` 元素列表，以及一些我想返回的 `<br>` 元素，本质上，它只是这样一个元素列表，所有元素都处于层级结构中的同一级别。在这里使用 `React.Fragment` 非常有意义。

## 分数显示

以下是放入 `React.Fragment` 内的第一批子元素：

```jsx
<div>Your score:</div>
<div>{state.scores.player}</div>
<div>Opponent score:</div>
<div>{state.scores.opponent}</div>
```

这两个分数总共使用了四个元素，每个标签两个，每个实际分数两个。标签向左浮动并指定了特定宽度，以便紧随其后的包含分数的 `<div>` 元素能够整齐对齐。分数当然来自状态，具体来说是 `scores` 属性。但我们稍后会讲到这个。

## 游戏状态消息

虽然分数始终存在，但可以出现在它们下方的消息却不是，并且它们会变化。所以，我们将再次使用你在 MailBag 中看到的一些条件渲染，第一个可能显示的消息是当你等待对手加入时看到的内容：

```jsx
{ state.gameState === "awaitingOpponent" &&
  <div>Waiting for opponent to join</div>
}
```

想必您已经猜到，状态对象的 `gameState` 属性告诉我们游戏当前处于何种状态。我们可能正在等待对手、正在游戏中、因棋盘无路可走或已清空而等待游戏结束，或者游戏已经结束。第一种状态是等待对手，因此会显示相应的提示文字，正如您所见。

当棋盘无路可走时，我们会再次显示一条合适的消息：

```jsx
{ state.gameState === "deadEnd" &&
  <div>
    <div>您已无步可走。</div>
    <div>等待对手完成游戏。</div>
  </div>
}
```

类似地，当棋盘被清空时，我们会向玩家表示祝贺，因为这非常了不起：

```jsx
{ state.gameState === "cleared" &&
  <div>
    <div>恭喜！</div>
    <div>您已清空棋盘！等待对手完成游戏。</div>
  </div>
}
```

最后，当游戏结束时，我们会告知玩家，同时显示由服务器确定的获胜者是谁：

```jsx
{ state.gameState === "gameOver" &&
  <div>
    <div>游戏结束。</div>
    <div>{ state.gameOutcome }</div>
  </div>
}
```

正如我所说，这个组件并不复杂，内容不多。但下一个组件才是大部分操作发生的地方，这很自然，因为它是游戏实际进行的地方！

## 操作发生的地方：PlayerBoard.tsx

`PlayerBoard` 组件就是您在屏幕左侧看到的内容，也是玩家进行游戏的地方。像往常一样，它从一些导入语句开始：

```typescript
import React, { CSSProperties, ReactElement } from "react";
```

哦，看，我们有两个新的导入项：`CSSProperties` 和 `ReactElement`。请记住它们，我们很快就会看到它们的使用，届时我会解释它们的具体含义。

不过在此之前，我们有一系列导入语句，准确来说是 42 个，这个数字应该能让你联想到什么：

```typescript
import tile101 from "../../img/tile101.png";
import tile102 from "../../img/tile102.png";
...还有 40 个...
```

没错，每个图片对应一个导入！您还记得，Webpack 会将我们的图片作为 Base64 编码的字符串包含在最终打包文件中，并将它们封装在模块定义中。这就是我们能够在这里导入它们的原因。导入图片可能看起来很奇怪——我同意这确实很奇怪！——但从本质上讲，此时它们*就是*代码，我们将像使用代码一样使用它们。但是，在此之前，我们必须解决一个小问题，这就涉及到了 `d.ts` 文件。

### 快速绕道：自定义类型定义

每当你看到一个 `d.ts` 文件——在 TypeScript 中你会经常看到它们——这意味着开发者已经为用 JavaScript 编写的 API 提供了额外的类型信息。这使得 TypeScript 能够发挥其作用，确保类型被正确使用以及提供其他所有功能。这与另一种替代方案形成对比：用 TypeScript 重写 API。想象一下，如果你想使用 jQuery，但没有可用的 TypeScript 版本。只要你拥有它的声明文件，你仍然可以在 TypeScript 中使用它，并享受其提供的所有检查（以及 IDE 中的 IntelliSense）功能。

> **注意**
> 你经常会看到 `index.d.ts` 而不是 `d.ts`。任何 `*.d.ts` 文件都是 TypeScript 声明文件，全名更多是程序员驱动的约定，而非硬性规则，所以存在一些变体是正常的。

这一切都与图片导入有关。如果你没有这个 `d.ts` 文件，你会发现 `tsc` 会将每个导入标记为错误，提示找不到该模块。从技术上讲，你仍然可以使用 `require()` 语法来导入它们，但在所有地方都使用 `import`，却只为图片使用 `require()` 会显得很不美观，所以我认为最好让它以理想的方式工作。解决这个问题的方法是为 TypeScript 声明一个模块，这正是我们在 `d.ts` 文件中找到的内容：

```typescript
declare module "*.png" {
  const value: any;
  export = value;
}
```

现在，TypeScript 将知道图片文件（实际上是以 `.png` 结尾的任何模块名）是有效的模块。代码将编译通过，一切都会按预期工作。

还记得 definitelytyped.org 吗？如果你去那里，在搜索引擎中随机查找一个模块，当你进入该模块的 NPM 页面时，你应该会在某处看到一个链接，指向文件导出的位置。点击该链接，你应该会在文件列表中看到某种 `*.d.ts` 文件。通过这种方式，你可以查看你想要使用的任何 JavaScript 模块提供的类型信息。

### 回到代码！

回到 `PlayerBoard` 组件的代码，我们首先通过函数式方式构建组件：

```typescript
const PlayerBoard = ({ state }: any) => {
```

请注意，这里我需要为 `state` 对象指定 `any` 类型，否则，由于开启了 `noImplicitAny` 检查，我会收到编译器警告（在 MailBag 中并非如此）。

接下来，我们有一些定义方块元数据的变量：

```typescript
const tileWidth: number = 72;
const tileHeight: number = 88;
const tileShadowWidth: number = 11;
const tileShadowHeight: number = 11;
```

为了在屏幕上正确排列方块，我们需要知道它们的宽度和高度。但我们还需要知道每个方块投影的宽度和高度，因为棋盘将通过重叠这些投影来构建。

接着，我们还有两个表示元数据的变量：

```typescript
const xAdjust: number = 10;
const yAdjust: number = 36;
```

这些变量用于将方块的排列向右和向下微调，使方块在左侧列中居中，并且不会紧贴顶部和左侧的边框。

之后，我们有一个数组，稍后渲染时，它将包含每个方块对应的组件：

```typescript
const tiles: ReactElement[] = [ ];
```

这里的问题在于确定类型（我们必须这样做，因为 `noImplicitAny` 检查不允许我们选择类型或显式使用 `any`，而为了获得最大的 TypeScript 优势，通常应尽可能避免使用 `any`）。您很快就会看到，我们将为每个方块渲染一个 `<img>` 元素。我们将用这些元素填充 `tiles` 数组。那么，合适的类型是什么？
答案是 `ReactElement` 类。该类的实例是虚拟 DOM 元素，代表 DOM 元素（如 `<img>`）、React 组件或片段的实例。`ReactElement` 描述的是您在屏幕上实际看到的内容，而组件则位于其上一层：单个组件甚至可以由多个 `ReactElement` 实例组成。
您可以粗略地将 `ReactElement` 视为面向对象语言中的基类，因为您通常可以通过一个类型为基类的变量来引用一个更具体的对象。例如，在 Java 中，类型为 `Object` 的变量可以引用任何其他类型的对象，因为 `Object` 是 Java 中所有其他类的基类。`ReactElement` 并不完全相同，因为它不是面向对象的关系，但您可以有效地将其视为如此，这正是 `tiles` 数组的类型可以是 `ReactElement`（更准确地说，是它们的数组）的原因，并且我们稍后可以在其中放入 `<img>` 实例，而 TypeScript 不会对类型提出异议。

最后，我们还有两个变量：

```typescript
let xOffset: number = 0;
let yOffset: number = 0;
```

不过，这些不是元数据；它们在整个渲染过程中用于确定方块的位置。

### 渲染过程

接下来是渲染过程，它从以下代码开始：

```typescript
for (let l: number = 0; l < state.layout.length; l++) {
  xOffset = xOffset + tileShadowWidth;
  yOffset = yOffset - tileShadowHeight;
  const layer: number[][] = state.layout[l];
```

整体流程是：我们将遍历布局中的各个图层（这些图层可以在我们稍后会看到的 `state` 对象中找到，但目前只需理解它就是从服务器传递过来的布局，形式与上一章所见相同）。然后，对于每个图层，我们遍历其中的行。接着，对于行中的每个图块，我们将其渲染出来。`xOffset` 和 `yOffset` 会使每个图层的图块向右和向上稍微偏移，偏移量足以让图块覆盖之前渲染的图块，从而在棋盘上呈现出正确的视觉效果。

接下来，从布局中提取图层数据后，我们遍历其中的行：

```typescript
for (let r: number = 0; r < layer.length; r++) {
  const row: number[] = layer[r];
  for (let c: number = row.length - 1; c >= 0; c--) {
    let tileVal: number = row[c];
```

对于每一行，我们遍历其中的图块，并获取每个图块的值。然后，根据这些值执行一些逻辑：

```typescript
    if (tileVal > 0) {
      const xLoc: number = ((c * tileWidth) - (c * tileShadowWidth)) + xOffset + xAdjust;
      const yLoc: number = ((r * tileHeight) - (r * tileShadowHeight)) + yOffset + yAdjust;
```

首先，只有大于零的值才会被渲染，因为零表示给定网格位置没有图块，而负一表示该文件已被清除。因此，我们需要确定图块的放置位置。每个图块都将采用绝对定位，所以我们需要计算 `x` 和 `y` 坐标（在样式术语中即 `left` 和 `top`）。由于我们实际渲染的是一个网格，计算过程很直接。对于 `xLoc`，它是列号（变量 `c`）乘以图块宽度，从而得到一行水平排列的图块。然后，由于我们希望图块重叠，必须考虑图块阴影，因此减去阴影宽度乘以列号。接下来，需要考虑网格的 3D 效果。为此，每个图层将其中的图块向上和向右稍微偏移，这就是 `xOffset` 的作用。最后，在确定位置后，需要确保整个图块网格远离左上角边框，因此加上 `xAdjust`。垂直位置 `yLoc` 的计算方式相同，但使用的是图块和阴影的高度，并以行号作为乘数。

现在，我提到每个图块都将采用绝对定位，这正是之前导入的 `CSSProperties` 的用途：

```typescript
      const style: CSSProperties = {
        position : "absolute",
        left : `${xLoc}px`,
        top : `${yLoc}px`
      };
```

这里要解决的问题是，当我渲染 `<img>` 标签时，它们都会有相似的样式定义，只是 `xLoc` 和 `yLoc` 的值不同。因此，将其作为一个公共元素（即一个公共对象）是合理的，正如这里所做的那样。然而，正如你很快会看到的，`style` 属性的值不能只是一个字符串，甚至不能是一个普通的 JavaScript 对象。它必须是 `CSSProperties` 实例，这就是这里使用该类型以及需要导入它的原因。但抛开类型不谈，它实际上只是一个对象，除此之外并无特殊之处。

接下来，我们必须考虑图块可能因被选中而高亮的情况。这是通过为其应用样式类来实现的。我们知道，如果图块的值大于 1000，则必须高亮显示，因此：

```typescript
      let className: string = "";
      if (tileVal > 1000) {
        className = "highlightTile";
        tileVal = tileVal - 1000;
      }
```

当然，我们图块的值编号为 101–142，因此为了显示正确的图块，需要从 `tileVal` 中减去 1000。

现在，关于应用的 `highlightTile` 样式类，其定义如下：

```css
.highlightTile {
  -webkit-filter : drop-shadow(0px 0px 50px #ff0000) contrast(150%) saturate(200%);
  filter : drop-shadow(0px 0px 10px #ff0000) contrast(150%) saturate(200%);
}
```

我向元素应用了红色投影，但没有水平和垂直偏移，并设置了较大的模糊半径，从而产生边缘发光的效果。我还提高了对比度和饱和度，使其更加突出。这是一种实现高亮效果的简单方法，但相当有效。

最后的关键步骤是实际渲染图块：

```typescript
      const key = l.toString() + r.toString() + c.toString();
      switch (tileVal) {
        case 101 : tiles.push(<img key={key} style={style} className={className} src={tile101} onClick={() => state.tileClick(l, r, c)} alt="" />); break;
        case 102 : tiles.push(<img key={key} style={style} className={className} src={tile102} onClick={() => state.tileClick(l, r, c)} alt="" />); break;
        ...还有 40 多个...
      }
```

第一行是必需的，因为请记住，在 React 中，当你有一系列重复组件时（例如在列表中），每个组件都需要有一个唯一的 `key` 与之关联。在这里，唯一键是图层（`l`）、行（`r`）和列（`c`）的拼接。这确保了我们将要渲染的每个 `<img>` 都有唯一的 `key`，从而让 React 满意。
对于 42 种图块类型，我们在 `switch` 中都有对应的 `case`。除了 `src` 属性的值不同之外，它们都相同。在这里，你可以看到 `CSSProperties` 的 `style` 对象是如何使用的，以及 `src` 如何指向其中一个导入的图像模块（看吧，我告诉过你我们会像使用代码一样使用它们！）。每个图块还获得了 `className`，除了可能高亮的图块外，其他图块的 `className` 都是空字符串。最后，每个图块都有一个 `onClick` 处理程序，该处理程序调用 `state` 对象中的 `tileClick()` 方法，并传入图块的图层、行和列号。我们将在关于 `state` 对象的部分中讨论这一点。哦，还必须定义 `alt` 属性，以避免编译器警告（至少在我选择的 IDE 中避免 IDE 警告）。

一旦所有图块都被推入 `tiles` 数组，我们就可以最终返回这个（隐式）`render()` 方法的输出：

```typescript
return (<React.Fragment>{ tiles }</React.Fragment>);
```

再次强调，`React.Fragment` 被用作返回的唯一组件，但现在它有一个子元素，即 `tiles` 数组。React 会忠实地识别出我们希望数组中的所有元素都成为 `React.Fragment` 的子元素，这样就可以了。

坦白说，导入语句和 `switch` 语句让我感到困扰，因为通常认为每种写 42 次是冗余编码，我同意这一点！然而，我找不到像 Java 中那样通过星号导入在一行中导入所有图像的方法，也找不到在 `<img>` 标签中动态命名图块的方法。`src` 的类型不是字符串，因此简单的拼接行不通，我也找不到动态引用它的方法（也许可以尝试类似 `const s: any = tile[tileVal];` 这样的方式）。也许你比我更聪明，能想出解决办法，如果你做到了，我不介意听听——你可以教我点东西！——但有时没有优雅的解决方案（至少没有明显的方案），所以你只能做你必须做的事。

### 与服务器通信：`socketComm.ts`

接下来，让我们看看 `socketComm.ts` 源文件，它包含通过 `WebSocket` 与服务器通信的代码。文件开头有一个导入语句：

```
import React from "react";
```

实际上，这个导入仅用于 `TypeScript` 的目的——如果这是纯 `JavaScript`，则不需要——而需要它的地方就在下一行：

```
export function createSocketComm(
inParentComponent: React.Component
) {
```

与你在 `MailBag` 中看到的 `state` 对象（以及你将在*这个*项目中接下来看到的 `state` 对象）非常相似，由于绑定需求，需要一个函数来返回一个对象，供其余代码使用。传入的参数是一个 `React.Component`，这就是我们需要导入的原因：以便能够指定此参数的类型（与此对比，`MailBag state` 对象中 `createState()` 方法的参数没有指定类型，因此那里不需要这个导入）。

接下来，是时候连接到服务器了：

```
const connection: WebSocket = new WebSocket("ws://localhost:8080");
```

浏览器提供了 `WebSocket` 对象（假设使用的是较新版本：`IE11+`、`Edge 18+`、`Firefox 11+`、`Chrome 78+`、`Safari 13+`、`Opera 64+`），我们的应用只需要一个指向服务器的实例，并使用 `ws` 协议前缀。当然，你可以根据需要更改此 `URL`，只要服务器也相应更改即可。这行代码建立了与服务器的通信，前提是服务器正在监听。

接下来，为 `WebSocket` 对象挂载一个事件监听器，以便在连接打开时记录一条消息：

```
connection.onopen = () => {
console.log("与服务器的连接已打开");
};
```

在这个实例中，我们只需要做这些，所以没什么可多看的。此外，以某种方式处理错误是件好事，因此接下来挂载了该事件处理程序：

```
connection.onerror = error => {
console.log(`WebSocket 错误: ${error}`)
};
```

由于错误恢复本身可以成为一个完整的话题，我选择了简单的方式，只确保错误被记录下来。尽管这个 `API` 相对简单，但我认为这已经足够了。

### 处理服务器发送的消息

现在，我们进入核心部分：处理游戏中不同时刻可能从服务器发送的各种消息。为此，我们设置了一个事件处理函数：

```
connection.onmessage = function(inMessage: any) : void {
console.log(`WS 收到: ${inMessage.data}`);
const msgParts: string[] = inMessage.data.split("_");
const message: string = msgParts[0];
```

首先，需要注意的是，在此函数中接收到的内容是一个对象。对我们来说最重要的是，这个对象有一个 `data` 属性。这是从服务器发送的字符串消息。在记录接收到的消息后，消息被分解成其组成部分。消息的第一部分是一条特定的消息。我知道你现在正在摇头——我意识到这很令人困惑！让我试着澄清一下：客户端 `WebSocket` 从服务器接收一条消息，`inMessage` 参数就代表这条消息。我们称之为 `WebSocket` 消息。但是，在这个 `WebSocket` 消息字符串内部，包含一条与游戏本身相关的消息，这是应用程序定义的，因此你可以称之为游戏消息。

这个函数主要关注的就是这条游戏消息，因为接下来会使用一个 `switch` 语句：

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

服务器可以发送的四条游戏消息中的每一条都会被转发到状态对象中的相应方法，以执行与每条消息相关的实际工作，我们将在下一节中查看这些方法。这些调用会附带 `WebSocket` 消息字符串中游戏消息部分之后的信息，这些信息是每条消息特有的。除了 `update` 消息外，都只发送一条信息，因此它是之前调用 `split()` 产生的数组中的第二个元素。对于 `update`，会发送两条信息。最后，因为我们需要所有这些都在 `BaseLayout` 组件的上下文中执行，所以这个 `onmessage` 事件处理函数被绑定到了 `inParentComponent`。

### 向服务器发送消息

这个源文件中的最后一段代码是一个用于向服务器发送消息的简单方法：

```
(createSocketComm as any).send = function(inMessage: string): void {
console.log(`WS 发送: ${inMessage}`);
connection.send(inMessage);
};
```

实际上就这么简单！假定调用者已经构建了一条有效的消息，而 `WebSocket` 实例上暴露的 `send()` 方法就是发送它所需的全部。没有比这更简单的了！

至此，`socketComm.ts` 中的 `createSocketComm()` 函数已经完成，只差一个关键点：

```
return createSocketComm;
```

这是该函数的最后一行。它允许调用者保存对该对象的引用，这是以后能够调用 `send()` 方法所必需的。

### 主要代码：`state.ts`

好了，现在我们来到构成 `BattleJong` 的最后一个源文件，也是大部分实际工作所在的地方：`state.ts`。与 `MailBag` 一样，这段代码负责构建一个对象，该对象将包含存储在 `BaseLayout` 组件中，然后向下流动到任何需要它的子组件的应用程序状态。作为此对象一部分暴露的方法负责以某种方式改变状态，但在这个应用中，这实际上意味着它最终包含了核心游戏逻辑的很大一部分，因为该逻辑最终会改变状态，所以将其放在这里也是合乎逻辑的。

像我们大多数模块一样，它从一些导入开始：

```
import React from "react";
import { createSocketComm } from "./socketComm";
```

`React` 是显而易见的——不导入 `React` 本身，我们构建 `React` 应用就无从谈起！——而 `socketComm`，你当然知道，是我们与服务器通信的方式。

### 几个用于良好度量的接口

接下来，我们找到几个接口。请注意这些接口位于 `state.ts` 所代表的 `TypeScript` 模块中，但它们并不在最终构建并用于应用其余部分的状态对象中：

```
interface ISelectedTile { layer: number,
row: number, column: number, type: number }
interface IScores { player: number, opponent: number }
```

第一个，`ISelectedTile`，是描述当前选中方块的对象定义。它包含识别一个方块所需的所有信息（层、行和列），并且还包含方块的类型，你很快就会明白为什么需要这个。`IScores` 接口描述了一个存储玩家和远程对手当前分数的对象。这两个接口都用于避免代码重复：没有它们，我们需要在这个文件的代码中复制粘贴这些类型定义几次——除非我们想完全跳过类型定义——这两种选择通常都不是好主意。

### 状态对象的开始

现在，终于到了开始构建状态对象本身的时候了。这非常像 `MailBag` 中的状态对象，从一个函数开始：

```
export function createState(
inParentComponent: React.Component
) {
return {
```

我们返回一个对象字面量，我通常喜欢先放置所有对象字段（或属性），而这也正是我们首先看到的：

```
layout : []
```

你回想一下，服务器在游戏开始时会将棋盘布局发送给每个客户端。这就是存储该布局的地方。但这里出现了一些新东西，因此，我认为是时候……

### 快速绕行：`TypeScript` 类型断言

与许多面向对象语言一样，类型转换有时是必要的。通俗来说，类型转换是指将一个类型的值赋给声明为另一种类型的变量。如果你从未见过这种操作，可能会觉得奇怪，但在面向对象语言的语境下，这是合理的。

假设你定义了一个名为 `Shape` 的类。然后你又定义了一个名为 `Circle` 的类，它继承自 `Shape`。

面向对象理论告诉我们，由于继承关系，所有 `Circle` 实例同时也是 `Shape` 实例。因此，你可以有一个声明为 `Shape` 类型的变量，指向一个 `Circle` 类型的对象。在某些情况下，类型转换还有更多内容，但就我们这里的目的而言，这些足以让你理解基本概念。

不过，类型转换并不仅仅涉及对象和类。你也可以对基本类型进行转换。例如，在大多数语言中，一个 `double` 类型的变量可以引用一个 `int` 值，因为 `double` 能够完全包含 `int` 的值。

在 `TypeScript` 中，这些情况被称为类型“断言”，但其本质与类型转换相同。这纯粹是一种编译时机制，在运行时没有任何效果（它不进行特殊的类型检查、数据重组或任何类似操作），它是你作为程序员告诉编译器的一种方式：“听着，我比你更了解这个类型，所以相信我，它就是这样的。” 有时这是必要的，因为尽管 `tsc` 很强大，但它并不总能确定引用的类型，而且有时你很难向它说明清楚。

`layout` 属性就是这种情况。第一个问题是，由于这是对象字面量定义的一部分，这意味着冒号已经用于分隔属性名和其值，因此无法附加类型。换句话说，这样写是行不通的：

```
layout: number[][][] : []
```

由于两个冒号的含义模糊，这会产生编译器错误。因此，从纯粹的语法角度来看，我们需要其他方法。这就是将尖括号放在值前面的用武之地。这告诉 `tsc`：“这个值是指定的类型，不管你知不知道！” 在这里，你知道从服务器传递过来的 `layout` 是一个三维数字数组，所以我们需要在这里表达相同的类型。

另一个问题是，在这种情况下，`TypeScript` 无法知道该值的类型。没有类型转换，它只知道这是一个数组，但不知道数组的元素是什么。是的，理论上我们可以将其定义为 `any[][][]`，但由于这是对象字面量中的一个属性，我们仍然需要类型转换语法。

请注意，`TypeScript` 中还有第二种类型转换形式：使用 `as` 关键字。这行代码也可以写成：

```
layout : [] as number[][][]
```

这两种形式在*技术*上没有区别——它们含义相同——所以这取决于个人偏好。但是，请注意，在 `.tsx` 文件中，你*必须*使用 `as` 关键字，因为尖括号方法在与 `TypeScript` 一起用于 `JSX` 时可能会产生语法错误。

> **注意**
>
> 总的来说，似乎大多数 `TypeScript` 开发者都倾向于使用 `as` 关键字方法。我是个老 `Java` 程序员，所以我的大脑会自动想到尖括号。底线是这取决于你，但坚持使用 `as` 关键字方法可能会让你与大多数其他 `TypeScript` 开发者保持一致。

### 回到代码！

现在，回到 `state.ts` 中的代码，我们还有更多属性需要在 `state` 对象上声明：

```
selectedTiles : []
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

说到玩家，每个玩家都有一个唯一的 `ID`，正如你在上一章中看到的，我们需要将其存储在 `state` 中：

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

这些属性代表了使 `BattleJong` 运行所需的所有状态（加上那个奇怪的 `socketComm` 实例，它本身并不是*状态*）。

### 消息处理方法

在属性定义之后，我们发现了一系列简单的方法，这些方法是从 `socketComm` 代码中调用的，用于响应服务器可能发送的消息，首先是 `connected` 消息的处理函数：

```
handleMessage_connected : function(inPID: string) : void {
this.setState({ pid : inPID });
}.bind(inParentComponent),
```

收到此消息时，我们需要做的就是将发送给客户端的玩家 `ID` 存储在 `state` 中，所以这个处理非常简单。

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

我们需要一个初始时间，以便确定匹配第一对图块所需的时间。当然，我们也需要存储从服务器发送过来的布局。最后，`gameState` 需要转换到 `playing` 状态。所有这些在 `state` 中设置的结果是，棋盘现在将出现，服务器完成的洗牌会显示相应的图块，这是因为 `React` 看到了 `state` 的变化，并且 `PlayerBoard` 组件对其做出了反应。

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

此方法接收更新所针对的玩家的玩家 `ID` 以及该玩家的新分数。因此，我们需要查看消息是否针对当前玩家。如果不是，则克隆 `scores` 属性，更新对手的分数，并将 `scores` 对象设置回 `state`，从而导致屏幕更新。请注意，如果 `update` 消息是针对*本*玩家的，则无需执行任何操作，因为分数已经更新，你很快就会看到相关代码。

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

## 关键函数：`tileClick()`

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

接下来，我们需要判断一张牌是否可以被选中：

```
if (!this.state.canTileBeSelected(inLayer, inRow, inColumn)) {
return;
}
```

`canTileBeSelected()` 是一个辅助函数，它根据麻将规则告诉我们一张牌是否空闲。现在，让我们跳转到这个函数。

## 辅助函数：`canTileBeSelected()`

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

服务器需要知道玩家 ID 和玩家获得了多少分，因此构造了这条消息。

处理完这些之后，下一个任务是检查棋盘是否已被清空或陷入死局。为此，使用了另一个辅助函数：

```javascript
const anyMovesLeft: string = this.state.anyMovesLeft(layout);
```

### 辅助函数：`anyMovesLeft()`

`anyMovesLeft()` 函数有点复杂，所以让我们将其分解成易于理解的小块：

```javascript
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

现在，如果某个方块被判定为空闲，并且它是一个通配符，那么我们就自动知道棋盘没有陷入死局，因为通配符可以匹配任何其他类型的方块。而且，由于我们开始时拥有偶数个方块，并且它们总是成对移除，这意味着至少还剩下两个方块。因此，肯定至少还有一步可走，我们可以立即返回 `"yes"` 来短路这个函数。

否则，该方块会被推入 `selectableTiles` 数组以供进一步检查。这个检查从一个简单的判断开始：

```javascript
if (numTiles === 0) {
    return "cleared";
}
```

显然，如果根本没有方块，那么就不可能再有剩余步数了！这种情况意味着玩家刚刚清空了棋盘，所以我们通过返回值 `"cleared"` 来告知调用者。顺便说一句，这应该能清楚地解释为什么这个函数不能简单地返回布尔值 `true` 或 `false`：因为实际上有三种可能的结果！可能还有一步可走，可能因为死局而无步可走，也可能因为棋盘被清空而无步可走。调用者需要区分这些结果，因此这里返回的是一个字符串。

此时，我们知道仍然存在可选的方块，并且我们知道没有通配符（即，没有*可选的*通配符——可能仍有一些不可选的）。因此，下一步技巧是查看是否存在任何匹配。

你最初的想法可能是需要遍历这个数组，并将每个元素与其他所有元素进行比较，以找到至少一个匹配。当然，这样做是可行的。但有一种更高效的方法：

```javascript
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

```javascript
for (let i: number = 0; i < counts.length; i++) {
    if (counts[i] >= 2) {
        return "yes";
    }
}
```

就是这样！如果数组中的任何元素的值大于或等于 2，那就意味着还有匹配可以完成，因为请记住，我们已经检查过这些方块是可选的。

如果在数组中没有找到这样的值，则返回最终可能的返回值：

```javascript
return "no";
```

所以，回到 `tileClick()` 中的代码，既然我们知道了是否还有剩余步数，就可以相应地采取行动：

```javascript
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

`anyMovesLeft()` 返回 `"no"` 表示棋盘陷入死局，因此 `gameState` 转换到该状态，并通知服务器该玩家已完成。返回值 `"cleared"` 表示棋盘已被清空，在这种情况下，除了转换 `gameState` 并告知服务器玩家已完成之外，我们还会给予玩家一个分数奖励。请注意，我们必须在此处发送*两条*消息，因为服务器也需要知道分数奖励。不过，并没有专门用于此的消息；我们只是通过 `"match"` 消息告诉服务器发生了另一次匹配。从技术上讲，是否真的发生了匹配并不重要。服务器只需要知道要添加的分数，因此我们可以强制该消息承担双重职责。

现在，所有这些逻辑都是用于处理一对方块被选中的情况，但如果这次点击方块的事件是未匹配对中的第二个方块呢？嗯，这就是开头 `if` 语句的 `else` 分支发挥作用的地方：

```javascript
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

```javascript
selectedTiles = [ ];
```

只剩下一件事要做，但它绝对关键：

```javascript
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

### 建议练习

游戏的一大优点是，你总可以对其进行扩展，而且永远不会缺少可做的事情。我将提出几点建议，有些相对简单，有些则更具挑战性（因此作为学习体验也更有用）：

*   引入“攻击方块”的概念。选择现有的一种方块类型，并将其声明为“攻击”类型，就像处理通配符一样。当玩家匹配到两个这样的方块时，他们获得一次“攻击”。有了它，玩家可以点击一个按钮（你将添加到控制区域），该按钮会向服务器发送一条消息，然后服务器将其发送给对手。结果是对手损失 50 分，并且，比如说，会重新添加四对方块。这很讨厌，但很符合 BattleJong 中“战斗”的部分！我建议为此使用 Material-UI，但也许你应该尝试为 React 寻找另一个不同的 UI 库，以获得一些其他经验？

*   增加玩家每局游戏最多可以洗牌五次的功能。这通常是麻将接龙实现的一部分。它允许玩家至少几次摆脱死局。

*   提供备用的方块图案集，让玩家选择自己喜欢的。你需要准备 X∗42 个方块图形，其中 X 是你想提供的图案集数量。

### 总结

在本章中，我们构建了 BattleJong 的客户端，使其成为一款完整的游戏。你进一步了解了 Webpack，特别是如何处理图片，并看到了 WebSocket 等式中的客户端部分。当然，你也获得了一些基础游戏设计的经验，但在构建游戏时这几乎是不可避免的，不是吗？！

在下一章——也是最后一章——中，我们将探讨最后一个主题，一个在现代应用开发中扮演重要角色的内容：使用容器（特别是 Docker）进行应用部署。