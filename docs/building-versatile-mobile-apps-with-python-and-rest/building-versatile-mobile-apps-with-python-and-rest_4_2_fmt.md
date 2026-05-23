# 6. 移动应用

在本章中，我们将利用迄今为止所获得的所有知识来组装我们的移动应用程序。我会尽量做到逻辑清晰，并将我们在第 4 章中使用的 React 方法扩展到由 React Native 驱动的我们的主要项目中，使其适用于 iOS 和 Android 平台。我们将创建与后端 Django API 相关的 React Native 组件和屏幕。在前进的过程中，我们将更仔细地查看样式元素。此外，我们将花费大量时间处理图像。为了存储更多比萨店的图片，我们将创建一个新的模型并将其连接到我们的模型。

## 网络

我们的 `ListView` 组件应该能够从我们的数据库中检索所有记录，并使用 `pizzeria_list` API 提供它们。如果你不太记得这个 API 的模式，请访问我们的 Django 项目的 URL 分派器，并按名称查找。我们的 API 应该已经启动并运行。确保 Django 的内置 Web 服务器正在运行。

> 注意
> 每次在命令行中运行 `python manage.py runserver` 启动 Django 之前，请确保已激活虚拟环境。

遵循我们在第 4 章中使用的相同逻辑，我们需要使用 JavaScript 库 Axios 调用 API。将 Axios 安装到我们的最新项目 `pizzavspizza_app` 中。使用 `npm` 命令，我们将在 React Native 项目中安装 Axios。

```
npm install axios --save
```

由于访问 Web 与渲染记录是完全不同的任务，因此将 API 调用与我们的组件隔离到另一个文件甚至另一个目录中是一个好主意。

在我们的 React Native 项目中，我们需要在 `src` 目录中创建一个名为 `api` 的新文件夹，位于 `screens` 文件夹旁边。在 `api` 文件夹内，创建一个名为 `client.js` 的文件（图 6-1）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig1_HTML.jpg](img/492392_1_En_6_Fig1_HTML.jpg)

图 6-1
包含 `client.js` 文件的新目录 `api`

`client.js` 将负责与外部世界的所有网络通信。在这个文件中，我们将导入 Axios，并在 `create()` 方法中为我们的后端服务器定义一个 `baseURL`。`create()` 方法将初始化一个新的 Axios 实例，并为我们应用程序设置自定义默认值。这将是一个添加头部的合适位置，如果你需要使用带有身份验证密钥或其他任何参数的 API 进行调用。

> 注意
> 为了建立实例，`create()` 方法必须以大写 URL 结尾的 `baseURL`。所有其他拼写都不会工作。URL 地址没有结尾的“/”。

```
import axios from "axios";
export default axios.create({
baseURL: "http://127.0.0.1:8000",
});
```

> 注意
> 在某些情况下，Android 模拟器可能无法渲染来自本地服务器的信息。尽管我们将在第 8 章中详细讨论如何将您的项目部署到真实服务器，但我已经将我们的后端项目运行在 `pizzavspizza.com` 上。如果您的代码正确，并且 Android 模拟器仍然无法从您的本地 `http://127.0.01:800` 服务器获取数据，请在 `client.js` 中将本地 URL 替换为 `http://pizzavspizza.com/api` 域名。Android 模拟器应该能够访问 Web。刷新应用程序后，您应该看到结果。

为了在 `ListView` 组件中使用 Axios 实例，我们需要将其导入到 `list_view.js` 文件中。

```
import client from "./../../api/client";
```

在我编写这本书的时候，我遇到了一个困境；我应该将所有组件都作为类还是函数来实现？我知道许多 React Native 开发者更喜欢将他们的组件编译为简单的 JavaScript 函数。首先，这更简单。此外，最近，React Native 添加了 Hooks 来简化函数编译过程。这个新酷炫的功能允许使用 `componentDidMount` 特性和其他生命周期方法，而无需声明一个类。由于本书的主要目的是介绍和解释 Django 和 React Native 的逻辑，我决定向您展示类组件示例和函数组件解决方案。我们将从类开始，仅仅是因为我们的 `ListView` 已经作为一个类完成，并且基于我们在第 4 章中的经验，我们已经对 React 类有了概念。

## 类组件 API 调用

为了渲染项目列表，React Native 提供了一个可滚动的内置解决方案 `FlatList`。`FlatList` 是专门为列表视图设计的——在逻辑上类似于我们之前使用的 `map()` 函数。`FlatList` 是可滚动的，易于使用。要开始使用 `FlatList` 基本组件，我们需要将其导入到 `list_view.js` 文件中，并将其附加到来自“react-native”的元素列表中。

```
import { StyleSheet, SafeAreaView, Text, Image, Button, FlatList} from "react-native";
```

调用 API 的过程将与我们在第 4 章中做的一样。我们将执行相同的步骤。首先，获取记录数组；其次，将其设置为状态；然后，在 `FlatList` 组件中作为文本渲染所有项目。

使用通过 `client.js` 导入的 Axios 实例，我们将在 `componentDidMount` 方法中访问我们的记录列表。
正如我们之前讨论的，`componentDidMount` 方法将是 API 调用的最佳位置。我们将通过 Axios 实例在 `componentDidMount` 中请求我们的比萨店列表信息，如下所示：

```
componentDidMount() {
client.get("/").then((response) => {
this.setState({ data: response.data });
});
}
```

接下来，我们需要初始化构造函数并定义数据为一个空数组。我们的数据将作为数组到来，我们需要将其存储在适当的结构中。在 `render()` 中访问数据，我们需要将其传递到方法中，`const { data } = this.state;`。

```
constructor(props) {
super(props);
this.state = {
data: [],
};
}
```

最后，我们将在 `<Text>` 和 `<Button/>` 元素之间插入 `<FlatList/>` 元素。

让我们简要回顾一下 `FlatList` 组件。`FlatList` 接收一个数组作为数据，并遍历它，渲染每个项目。每个项目必须传递一个唯一的字符串作为键。小心所有属性，并确保您使用正确的标题为 `keyExtractor` 和 `renderItem`。^(³¹)

```
<FlatList
data={data}
keyExtractor={(item) => item.id.toString()}
renderItem={({ item }) => (
<Text style={styles.itemText}>
{item.pizzeria_name}, {item.city}
</Text>
)}
/>
```

每个项目都被包裹在 `<Text>` 标签中。通过项目，我们可以访问我们的比萨店属性——`item.pizzeria_name` 和 `item.city`。正如我之前提到的，`id` 必须是一个字符串。使用 JavaScript `toString()` 方法，我们可以将整数转换为可接受的格式。在我们的情况下，我添加了一个样式，只是为了区分比萨店和屏幕上的其他所有内容。不用担心，这只是一个临时解决方案。我们将在本章的后面添加适当的样式到组件中。在文件的底部插入新的属性 `itemText` 到 `styles` 对象中。

```
itemText: {
color: "green",
fontSize: 20,
}
```

如果您的两个服务器 `http://127.0.01:800/` 和 `http://localhost:19002/` 都正在运行，那么您应该能够在主“结果”屏幕上看到我们的比萨店列表渲染，如图 6-2 所示。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig2_HTML.jpg](img/492392_1_En_6_Fig2_HTML.jpg)

图 6-2
`FlatList` 渲染来自 Django 项目的元素

A very common practice is to use async/await with componentDidMount()
method in React Native. The word “async” before the method
assures that a promise would be returned by the method. Promises are a
built-in solution in JavaScript to support asynchronous programming. The
word “await” makes code wait until the promise yields a result.
Async/await is just a wrapper around promises. You can learn more about
promises at [`https://developer.mozilla.org`](https://developer.mozilla.org).^(³²) Using async/await with API
calls is a good practice, and we can implement it with
`componentDidMount()` method in our example.

在 React Native 中，使用 `async/await` 与 `componentDidMount()` 方法是一种非常常见的做法。方法名前的“async”一词确保该方法会返回一个承诺。承诺是 JavaScript 中支持异步编程的内置解决方案。单词“await”使代码等待直到承诺产生结果。`Async/await` 只是承诺的包装器。您可以在 [`developer.mozilla.org`](https://developer.mozilla.org) 了解更多关于承诺的信息。³² 使用 `async/await` 与 API 调用是一种良好的做法，我们可以在我们的示例中使用 `componentDidMount()` 方法来实现。

由于 API 调用的结果可能失败，捕获错误信息是一个好主意。此外，为了提升用户体验，专业的开发者会在 API 调用失败的情况下添加一些默认信息或图片。这样就不会让用户看到一个空白的屏幕，破坏对应用的第一次印象。在现实生活中，许多事情可能会出错，不一定与你的代码有关——比如弱 Wi-Fi 信号或不稳定的第三方 API，仅举几个例子。

使用函数名前的“async”关键字，我们可以将 `componentDidMount()` 转换为异步方法。

```
async componentDidMount() {
try {
const response = await client.get("/");
if (!response.ok) {
this.setState({ data: response.data });
}
}catch (error) {
console.log(error);
}
}
```

`try` 语句将尝试获取信息，如果成功，它将把响应设置为数据。否则，它将捕获一个错误信息。为了快速调试，许多开发者会在 `catch` 语句中放置一个辅助函数，通过电子邮件发送带有错误的短信，以便尽快解决问题。我们不会在这里实现它。

我们在这里可以做的最后一件事是获取数组中项目的数量。构造函数中的数据以数组的形式保存我们的传入信息。使用数组属性 `length`，我们可以看到传入列表的长度。

使用 `<Text>` 标签包装的简单消息结果可以通过以下方式发布

```
{data.length} Pizzerias
```

我将把这个语句放在 `<FlatList>` 元素的正上方。您可以在图 6-3 中看到使用异步 `componentDidMount` 方法的 `<ListView>` 组件的最终版本。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig3_HTML.jpg](img/492392_1_En_6_Fig3_HTML.jpg)

图 6-3
在 `list_view.js` 中定义为类组件的 `ListView` 最终版本

> 注意
> 如果你的 iPhone 模拟器或 Android 模拟器出现问题，只需重新启动它们。重新启动应该会清除内存。

## 函数组件 API 调用

为了说明我们如何使用 hooks 来进行相同的 API 调用并将组件定义为函数，我将在组件文件夹中创建一个名为 `function_list_view.js` 的新文件（图 6-4）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig4_HTML.jpg](img/492392_1_En_6_Fig4_HTML.jpg)

图 6-4
components 目录中用于函数组件的 `function_list_view.js`

## 导入钩子

On top of the `function_list_view.js` file, we import `useState` and `useEffect` hooks. Please note that we are not importing the `Component` as in the previous example, simply because we will compile everything as a function component.

在 `function_list_view.js` 文件顶部，我们导入 `useState` 和 `useEffect` 钩子。请注意，我们不像上一个例子那样导入 `Component`，仅仅是因为我们将把一切编译为函数组件。

```javascript
import React, { useState, useEffect } from "react";
```

### 什么是钩子？

The first question you would probably ask is “What is a hook?” The formal definition you can find in the React documentation says, “A Hook is a special function that lets you ‘hook into’ React features.”^(³³) In a nutshell, a `useState` hook is a substitution of the `State` attribute in React class. You can achieve the same functionality with hooks in a function component as you would get in the class component with built-in attributes, like `State` and others. The `useEffect` hook is a function equivalent to `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` methods. You might recall them from React class lifecycle we discussed in Chapter 4, Figure 4-4.

你可能首先会问的第一个问题是“什么是钩子？”您可以在 React 文档中找到的正式定义是，“钩子是一个特殊的函数，它允许您‘钩入’React 功能。”^(³³) 简而言之，`useState` 钩子是 React 类中 `State` 属性的替代品。您可以在函数组件中使用钩子实现与在类组件中使用内置属性（如 `State` 等）相同的功能。`useEffect` 钩子是一个与 `componentDidMount`、`componentDidUpdate` 和 `componentWillUnmount` 方法等价的功能。您可能还记得我们在第 4 章和图 4-4 中讨论的 React 类生命周期。

## 重定向组件

First things first, we need to redirect the `ListView` component to `function_list_view.js` file in `App.js`. Replace `ListView` import with the following:

首先，我们需要将 `ListView` 组件重定向到 `App.js` 中的 `function_list_view.js` 文件。用以下内容替换 `ListView` import：

```javascript
import ListView from "./src/screens/components/function_list_view";
```

## 复制现有代码

Many elements of the `ListView` function in `function_list_view.js` would be the same as in the previous example. We can just copy the code from the `list_view.js` file to the new `function_list_view.js`.

`function_list_view.js` 中的 `ListView` 函数的许多元素与上一个例子相同。我们只需将 `list_view.js` 文件中的代码复制到新的 `function_list_view.js` 中。

## 替换类定义

In `function_list_view.js` file, replace `class ListView` and `constructor` with

在 `function_list_view.js` 文件中，将 `class ListView` 和 `constructor` 替换为

```javascript
const ListView = () => {
const [data, setData] = useState([]);}
```

Make sure to check if opening brackets match corresponding closing brackets. Now the `ListView` component is a functional expression, and the `useState` hook succeeds the constructor. At the moment, `data` is defined as an empty array waiting for incoming results. Conceptually, it’s similar to what we implemented before with a class constructor.

确保括号匹配。现在，`ListView` 组件是一个函数表达式，`useState` 钩子紧随构造函数之后。目前，`data` 被定义为空数组，等待接收传入的结果。从概念上讲，这与我们之前使用类构造函数实现的方式相似。

## 定义 getList 函数

Inside our `ListView` component, we will define `getList` function, very similar to what we did in `componentDidMount` method. We will use the “async” keyword to make our function asynchronous.

在我们的 `ListView` 组件内部，我们将定义 `getList` 函数，这与我们在 `componentDidMount` 方法中做的非常相似。我们将使用“async”关键字使我们的函数异步。

```javascript
const getList = async () => {
const response = await client.get("/");
setData(response.data);
};
```

`setData` 将将结果分配给之前通过 `useState` 钩子引用的数据。如果我们正在编写类组件，我们将在 `componentDidMount` 方法中调用 API。由于 `useEffect` 钩子涵盖了 `componentDidMount` 的功能，我们将调用 `getList` 函数。我不想在 `useEffect` 钩子中放置异步函数，原因很简单。异步函数总是返回一个承诺。请注意，`useEffect` 钩子使用第二个参数，一个空数组。这个数组用于将依赖项传递给 `useEffect`。我们没有这个调用的任何依赖项，所以让它为空。如果你不小心忘记或删除了空数组括号，`useEffect` 钩子会反复调用 `getList` 函数，从而导致 API 调用。换句话说，如果没有第二个参数，我们最终会陷入无限循环。通过传递空数组到 `useEffect`，我们只在组件第一次渲染时执行 `getList` 函数一次。

```javascript
useEffect(() => {
getList();
}, []);
```

## 移除 render 方法

Keep in mind that we no longer need the `render()` method because it is not a part of a function. A function returns the result, and this is where we keep `FlatList` component. Also, `const { data } = this.state;` should be removed. We no longer use `State`. Everything else following this point would be the same as in the `ListView` class component before, except props for navigation in `<Button>` element. We remove `<Button>` element for now. We will implement it again later in a different manner. Also, we would need to use a return for our item attributes rendered as `Text`.

请注意，我们不再需要 `render()` 方法，因为它不是函数的一部分。函数返回结果，这就是我们放置 `FlatList` 组件的地方。此外，`const { data } = this.state;` 应该被删除。我们不再使用 `State`。从这一点开始的所有其他内容都与之前的 `ListView` 类组件相同，只是 `<Button>` 元素中的导航属性除外。我们暂时删除 `<Button>` 元素。我们将在稍后以不同的方式重新实现它。此外，我们还需要为作为 `Text` 渲染的项目属性使用返回。

## 语法检查

Make sure your syntax is correct and you have the same number of closing brackets as the opening ones (Figure 6-5).

确保你的语法正确，并且括号的数量与打开的数量相同（图 6-5）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig5_HTML.jpg](img/492392_1_En_6_Fig5_HTML.jpg)

图 6-5
`ListView` 组件在 `function_list_view.js` 中作为函数实现

## 注意

如果在 React Native 的调试控制台中遗漏了 `console.log()`，可以在 iPhone 模拟器中按 `⌘ + D` 并选择“远程 JS 调试”选项。这将打开一个在 `localhost:19001/debugger-ui/` 上运行的浏览器新页面。使用开发者工具，您可以检查使用 `console.log()` 函数打印的消息。此外，`console.log()` 输出也会在终端中打印。

## 屏幕间传递数据

现在我们已经有了我们的比萨店列表，点击特定地点获取所有详细信息是个好主意。我们只需调用一个详情 URL 并在另一个屏幕上渲染它。在第 4 章节中，我们通过将对象的绝对 `_url` 属性作为 props 传递来解决此问题。在 React Native 中，这个操作会更简单，因为我们已经有了导航。

React Navigation 的堆栈导航器帮助我们通过在点击时传递 props 来从一个屏幕跳转到另一个屏幕。当我们正在屏幕间滑动时，我们也可以传递值。

到目前为止，我们一直在使用按钮元素，但它体积庞大，在不同平台上显示各异。为了通过触摸产生餐厅的详细信息，我们需要使用 `TouchableOpacity` 组件。在按下时，包裹在 `TouchableOpacity` 中的元素会淡出并充当按钮。我们可以将我们的 `absolute_url` 绑定到导航器并作为 props 传递。

一如既往，我们需要将 `TouchableOpacity` 导入到 `function_list_view.js` 文件中。

```javascript
import {
StyleSheet,
SafeAreaView,
Text,
Image,
FlatList,
TouchableOpacity,
} from "react-native";
```

在上一个示例中，我们通过导航去掉了按钮元素。从逻辑上讲，我们可能需要在某个时候进行导航，最佳的方式是将它作为 `ListView` 函数的参数传递。

```javascript
const ListView = ({ navigation }) => {
//code
}
```

我们可以在返回的 `FlatList` 组件中使用 `TouchableOpacity`。您想要点击的每个项目都应该用 `<TouchableOpacity>` 标签包裹，如下所示：

```javascript
<FlatList
data={data}
keyExtractor={(item) => item.id.toString()}
renderItem={({ item }) => {
return (
<TouchableOpacity
onPress={() => {
navigation.navigate("Detail", { objurl: item.absolute_url, hey: "Best Pizza" });
}}
>
<Text>
{item.pizzeria_name}, {item.city}
</Text>
</TouchableOpacity>
);
}}
/>
```

`TouchableOpacity` 带有 `onPress` 事件处理器。按下时，它会导航到屏幕名称 - 在这种情况下，它将是“Detail” - 并将额外的 props 传递到该屏幕。Props 应该作为字典形式在 `navigate` 函数的第二个参数中传递。仅作为一个例子，你可以传递任何东西作为 props，我会添加一个额外的参数 - 消息“Best Pizza”（图 6-6）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig6_HTML.jpg](img/492392_1_En_6_Fig6_HTML.jpg)

图 6-6
`ListView` 组件在 `function_list_view.js` 中通过导航传递 props 到 `DetailView` 组件

## 详情屏幕

为了保持一致性，我将在 `detail_view.js` 文件中将 `DetailView` 组件实现为一个函数。与上一个示例一样，我们需要将导航作为参数传递并添加 `route`。`route` 将帮助我们处理通过导航传递的参数。

```javascript
const DetailView = ({ navigation, route }) => {
//code
}
```

让我们看看我们是否可以在 `DetailView` 组件中获取这些参数。

要在 `DetailView` 函数头部之后提取参数，请添加以下代码：

```javascript
const { objurl } = route.params;
const { hey } = route.params;
```

删除 `render` 方法()`。在返回内部，将 `<Button>` 元素替换为

```javascript
<Text>
{ hey }
</Text>
<Text>
{ objurl }
</Text>
```

完成这些后，您可以在主屏幕上按下任何比萨店名称，它应该将您重定向到 `Detail` 屏幕，带有项目 id 和“Best Pizza”消息（图 6-7）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig7_HTML.jpg](img/492392_1_En_6_Fig7_HTML.jpg)

图 6-7
`DetailView` 组件通过导航传递 props

## 获取详情数据

有了从 `ListView` 组件接收到的 URL，我们可以获取后端关于每个比萨店的详细信息。这个过程与我们刚刚对 `ListView` 做的类似。我们需要 `useState` 和 `useEffect` 钩子。让我们立即导入它们。

```javascript
import React, { useState, useEffect } from "react";
```

说到导入，不要忘记导入包含 Axios 实例的 `client.js` 文件。

```javascript
import client from "./../../api/client";
```

同样，`useState` 钩子将替代构造函数，因为 `ListView` 目前是一个函数组件。在 `useState` 钩子中，我们定义 `detail` 变量来保存传入的数据和 `setDetail`。与上一个示例相比，当前设置的唯一区别是 `Detail` 的默认值为空字符串。

```javascript
const [detail, setDetail] = useState("");
```

我们需要一个函数来执行 API 调用。创建一个并命名为 `getDetail`。这将是一个带有 `async` 关键字的异步函数。此外，这个函数将接受一个参数，即我们作为 props 传递的对象 URL。

```javascript
const getDetail = async (url) => {
const response = await client.get(url);
setDetail(response.data);
};
```

再次使用 `try` 和 `catch` 语句是个好主意。也许我们正在尝试获取的对象不再存在。在这种情况下，我们需要捕获 404 错误消息。

```
const getDetail = async (url) => {
try {
const response = await client.get(url);
if (!response.ok) {
setDetail(response.data);
}
} catch (error) {
console.log(error);
}
};
```

`useEffect` 钩子将在渲染 `DetailView` 组件时调用 `getDetail` 函数。确保第二个参数，一个空数组，已经就位。

```
useEffect(()=>{ getDetail(objurl); }, [])
```

当我们从后端服务器获取数据时，我们就能访问对象的所有属性。我将移除用于测试目的的 `hey` props，并在 `<View>` 标签中列出来自 `detail` URL 的主要属性。为了使所有文本适应屏幕，我将字体大小调整为 15，如下所示：`title: { fontSize: 15}`。

```
Pizzeria: {detail.pizzeria_name}
Address: {detail.street}

City: {detail.city}, {detail.state},{detail.zip_code}

Web: {detail.website}
Ph: {detail.phone_number}
Description: {detail.description}
Email: {detail.email}
```

您可能会问，“关于图片怎么办？一张图片胜过千言万语。”当然，我们将处理图片。在我们到达那部分之前，请确保您的 `ListView` 组件在主屏幕上按下列表中的比萨店时渲染详细信息（图 6-8）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig8_HTML.jpg](img/492392_1_En_6_Fig8_HTML.jpg)

图 6-8
`DetailView` 组件，当从列表中按下比萨店时渲染详细信息

来自 HTTP URL 的图片

我们的 `DetailView` 组件运行良好，我们可以渲染图片。图片需要一个 `Image` 组件；我们可以将其添加到我们的导入中。

```
import { StyleSheet, View, Text, Image } from "react-native";
```

`Image` 组件必须有源和尺寸，用于来自网络的图片。JSX 与 HTML 不同，我们需要使用“source”而不是“src”。源必须有一个包含 `URI` 键的对象。对于尺寸，我将使用 `width: 200` 和 `height: 200`。为了使代码整洁，我将更新 `StyleSheet`，如下所示：

```
pizzaImage: {
width: 200,
height: 200,
marginBottom: 16,
}
```

源中的 `URI` 将指向提供图片的 `detail.logo_image` URL。请确保您已将图片上传到数据库，或者可以使用我的图片，只需将 `client.js` 中的 `baseURL: "[http://pizzavspizza.com/api](http://pizzavspizza.com)"` 替换即可。在 `DetailView` 组件的 `<View>` 标签中插入 `<Image>` 组件。

```
<Image source={{ uri: detail.logo_image }} style={styles.pizzaImage} />
```

在尝试图像功能之前，我们需要对 Django 项目中 `pizzaproject` 目录下的全局 `urls.py` 文件进行一些调整。我们需要为所有图像文件添加静态和媒体路径。我将在第 8 章中详细介绍 Django 如何服务静态和图像文件。我们需要将静态函数和设置导入到 `pizzaproject/urls.py` 中，如下所示：`from django.conf.urls.static import static` `from django.conf import settings`。同时，将 `urlpatterns` 列表附加到 `MEDIA_URL` 和 `STATIC_URL` 路径，如下所示：`+ static (settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)` `+ static (settings.STATIC_URL, document_root=settings.STATIC_ROOT)`。最终，详情页面应该渲染我们数据库中餐厅的图像（图 6-10）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig10_HTML.jpg](img/492392_1_En_6_Fig10_HTML.jpg)

图 6-10
`DetailView` 组件，详情页面从 `db.sqlite3` 渲染图像

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig9_HTML.png](img/492392_1_En_6_Fig9_HTML.png)

图 6-9
需要媒体和静态路径来服务上传和静态文件

我们的目标是拥有每个比萨店的许多图像。用户可以提交他们自己的图像并将其附加到特定的餐厅。听起来我们需要在数据库中创建一个单独的表来存储所有这些图像。如果每个比萨店对象需要多个图像，那么我们需要在 Django 项目的 `models.py` 文件中定义另一个模型。这个模型将通过外键与比萨店模型连接。此外，这种方法可以在需要将一个模型绑定到另一个模型时应用。例如，如果我们稍后想添加评论或餐厅菜单，我们可以为该对象定义一个新的模型，并通过外键连接模型。这将建立一对一关系。一个比萨店可以有许多图像、许多评论或许多比萨的变体。

在 Django 项目的 `models.py` 中，我们将添加一个 `Image` 模型，包含几个字段。`Image` 字段将提供图像本身的路径，我们将其定义为 `ImageField` 实例。如果我们要为图像提供名称，`Image_title` 将是一个字符串。最重要的字段将是 `ForeignKey` 实例。我们需要它来建立多对一关系。该字段需要绑定到的模型名称和一个 `on_delete` 参数。`on_delete` 参数通常设置为 `CASCADE` 选项，这意味着如果它所绑定的对象不存在，则记录将被删除。此外，将 `ForeignKey` 字段的 `blank` 参数设置为 `True`。如果我们想创建一个新的比萨店但没有照片要附加，我们需要它。我们可能还想添加 `DateTimeField` 来跟踪最新的上传。实际的模型看起来像这样：

```
class Image(models.Model):
pizzeria = models.ForeignKey(Pizzeria, on_delete=models.CASCADE,
related_name='pizzeria_images', blank=True, null=True)
image = models.ImageField(upload_to='photos')
image_title = models.CharField(max_length=120, blank=True)
uploded_at = models.DateTimeField(auto_now_add=True)
```

Django 中的内部类 `Meta` 负责对象及其属性的渲染方式。它可能指定权限和默认排序。我们希望首先看到最新的上传，并将其作为 `Image` 模型下的元数据设置。

```
class Meta:
ordering = ['-uploded_at']
```

字段名前的减号表示我们想要反转顺序并按降序排序。此外，在我们的 `Pizzeria` 模型 `logo_image` 字段中，我们将为图像设置默认值。如果用户想创建一个新的比萨店但没有图像，我们可以提供默认图像。您可以将任何图像文件复制到 `/media/pizzariaImages/` 文件夹中。如果您想使用我的文件，您可以在此处下载：[https://bit.ly/book-pizzalogo](https://bit.ly/book-pizzalogo)。

更新后的 `Pizzeria` 中的 `logo_image` 字段如下所示：

```
logo_image = models.ImageField(upload_to='pizzariaImages', blank=True, default="pizzariaImages/pizzalogo.png")
```

每次您对 `models.py` 进行更改时，都需要运行 `makemigrations` 然后 `migrate`。在 `manage.py` 文件所在的 `pizzaproject` 目录中，运行 `makemigrations` 命令（确保虚拟环境已激活）。

```
python manage.py makemigrations
```

如果您收到错误消息，请确保您的字段是正确的，并且缩进像图 6-11 中那样。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig11_HTML.jpg](img/492392_1_En_6_Fig11_HTML.jpg)

图 6-11
Django 项目 `models.py` 文件中的 `Image` 模型

第一个命令 `makemigrations` 会创建蓝图，下一个命令 `migrate` 会在 `db.sqlite3` 文件中创建该表。
```

我们需要将`Image`模型导入到Django项目`pizzavspizza`的`admin.py`文件中并注册。

```python
from .models import Image
admin.site.register(Image)
```

这将为我们提供一个选项，可以通过管理菜单上传和管理图像（图 6-12）。

![图 6-12：在 admin.py 文件中注册 Image 模型](img/492392_1_En_6_Fig12_HTML.jpg)

Django将提供比萨店图像URL。我们需要在`serializers.py`中包含`Image`模型。

```python
from .models import Image
```

使用`HyperlinkedModelSerializer`类将一个模型绑定到另一个模型，我们在Django项目的`serializers.py`中定义`ImageSerializer`。

```python
class ImageSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        fields = ['id', 'image', 'image_title', 'uploded_at']
        model = Image
```

我们从`Image`模型中列出所有字段，除了`pizzeria`字段。为了在`PizzeriaDetailSerializer`中嵌套`ImageSerializer`，我们需要使用我们在`Image`模型中使用的`related_name`“`pizzeria_images`”（图 6-13）定义它。我们必须使用此名称作为关键字将模型连接在一起。`ImageSerializer`字段中的“`many`”参数表示我们期望许多图像，正如我们的关系所暗示的，一对一。

```python
pizzeria_images = ImageSerializer(many=True, required=False)
```

现在我们可以在`PizzeriaDetailSerializer`字段中包含`pizzeria_images`字段。

```python
class Meta:
    model = Pizzeria
    fields = [
        'id',
        'pizzeria_name',
        'street',
        'city',
        'state',
        'zip_code',
        'website',
        'phone_number',
        'description',
        'email',
        'active',
        'update',
        'delete',
        'pizzeria_images',
    ]
```

此外，我认为我们应该将`logo_image`字段从`PizzeriaDetailSerializer`移出，并将其包含在`PizzeriaListSerializer`中。毕竟，标志图像应该在列表视图中。我们需要它来留下良好的第一印象。最后，我们的`serializers.py`应该看起来像图 6-13中那样。

![图 6-13：PizzeriaDetailSerializer 包含 ImageSerializer](img/492392_1_En_6_Fig13_HTML.jpg)

启动服务器并通过浏览器中的管理菜单添加图像。

```bash
python manage.py runserver
```

我已经上传了我的照片，当我调用详细视图时，`Pizzeria`对象包含名为“`pizzeria_images`”的相关`Image` Model字段（图 6-14）。接下来，我们将使用React Native应用程序在详细屏幕上渲染所有这些图像。

![图 6-14：Django REST 提供带有相关模型 Image 的详细视图](img/492392_1_En_6_Fig14_HTML.jpg)

让我们回到我们的React Native项目。在图 6-14中，我们可以看到图像以数组的形式出现，分配给了`pizzeria_images`关键字。如果我们想逐个渲染图像，我们需要进行迭代。从逻辑上讲，这似乎是`FlatList`组件的工作。

在`detail_view.js`文件中，我们在导入列表中添加了`FlatList`组件。

```javascript
import { StyleSheet, View, Text, Image, FlatList } from "react-native";
```

从之前的`FlatList`示例中，我们知道它需要一个数组、`id`和一些类型的项。为了从`pizzeria_images`列表中获取每个图像，我们可以将其作为关键字参数`data={detail.pizzeria_images}`传递给`FlatList`。单个图像作为`Image` Model中的对象存储，并带有我们可以通过`keyExtractor`参数`keyExtractor={(item) => item.id.toString()}`获取的主键或`id`。我们想要渲染的项将是图像URL。我们可以简单地用`item.image`替换`Image`组件源中的`URI`。最终，`FlatList`将返回带有`source={{uri: item.image}}`的`Image`组件。

```javascript
keyExtractor={(item) => item.id.toString()}
renderItem={({ item }) => {
    return (
        <Image source={{uri: item.image}} />
    );
}}
/>
```

外层花括号评估一个JSX表达式，内层花括号表示一个对象。`DetailView`组件中的整个`FlatList`结构将替换logo `<Image>`标签，应该看起来像图 6-15中的那样。

![图 6-15：FlatList 元素在 DetailView 组件中渲染图像](img/492392_1_En_6_Fig15_HTML.jpg)

默认情况下，`FlatList`组件以可滚动的垂直列表形式显示项目。在`DetailView`中，我们可能需要水平渲染图像。在我看来，这将更方便且对用户来说更熟悉。这很容易实现；我们只需要在`<FlatList/>`元素内部添加关键字参数`horizontal`并将其设置为`true`，如下所示：

```javascript
keyExtractor={(item) => item.id.toString()}
renderItem={({ item }) => {
    return (
        <Image source={{uri: item.image}} />
    );
}}
horizontal
/>
```

此外，我们可以使详细屏幕更加引人注目。这需要在`StyleSheet`中编写大量代码，为了使`DetailView`更简洁，我们应该将样式移动到另一个文件。在`components`目录中创建`detail_styles.js`文件。然后从`detail_view.js`中复制并粘贴`Styles`对象到新的`detail_styles.js`文件中。现在`StyleSheet`不再需要在`detail_view.js`中，让我们将其删除并在`detail_styles.js`顶部导入。

```javascript
import { StyleSheet } from "react-native";
```

同时，我们需要将样式绑定到`DetailView`组件并在`detail_view.js`中导入它。

```javascript
import styles from "./detail_styles";
```

在将样式绑定在一起后，我们可以在`detail_styles.js`中专注于样式本身。在`Styles`对象中，我想从`pizzaImage`属性开始，并将我们方形图像的角落圆滑。您可以在这里找到所有样式属性：[`https://reactnative.dev/docs/view-style-props`](https://reactnative.dev/docs/view-style-props)。
我将在这本书中使用几个基本元素来给您一个如何使用它们的想法。
对于我们的图像，我们将使用`borderRadius`属性并将其设置为20点。`pizzaImage`: { width: 400, height: 400, borderRadius: 20 }

值越大，您的照片就会越圆。我将图像的宽度和高度增加到400点。比萨店名称应该是明亮且粗体的。我将用餐厅名称的标题替换文本属性，并用细节替换其他所有内容。我的标题将使用`Cochin`花体字设置为`fontFamily`属性。我不认为Android支持`Cochin`字体。如果您专门为Android设计应用程序，请使用您选择的任何其他字体。字体大小40和鲜红色将使其与其他屏幕上的文本区分开来。

```javascript
title: {
    fontFamily: "Cochin",
    margin: 10,
    marginBottom: 5,
    color: "red",
    fontSize: 40,
    textAlign: "center",
    fontWeight: "bold",
}
```

细节文本将非常简单，如下所示：

```javascript
details: {
    margin: 10,
    marginBottom: 5,
    color: "black",
    fontSize: 15,
    textAlign: "center",
    fontWeight: "bold",
}
```

在`StyleSheet`中不再需要的所有旧属性都应该被删除。完成操作后，不要忘记导入样式对象并在`detail_styles.js`文件的底部导出默认样式。我还会清理`DetailView`组件。首先，我将用`style.title`替换`style.text`，并用`style.details`替换`style.details`。其次，我将删除屏幕上用于测试目的的`Pizzeria`、地址和其他标签。可能，留下`ph:`标签；没有它，电话号码看起来像某种序列号。在您的iPhone模拟器上，您应该看到如图 6-16所示的比萨店详情，并能够从右向左滑动图像。

![图 6-16：使用 detail_view.js 和 detail_style.js 文件的最终详细屏幕视图](img/492392_1_En_6_Fig16_HTML.jpg)

## 卡片列表视图屏幕

卡片元素是移动应用程序的必备品。卡片是一个内容容器。您可以使其角落圆滑、标题粗体，并使价格和细节明亮，以使您的元素脱颖而出。卡片样式越华丽，用户点击的机会就越多。我们将把这些营销选项留给专业设计师，并实现一个简单的卡片元素。我们将把所有比萨店作为卡片列在主屏幕上。

一个选项是向`FlatList`项添加样式。这种解决方案将限制我们在其他屏幕上使用卡片样式。React的主要思想是重复使用组件；这就是为什么我们将实现一个作为单独文件的功能组件`Card`。此外，我们将把这个文件放入一个新的文件夹。我将把这个文件夹命名为“`shared`”。正如其名所示，这将是一个用于所有可能希望再次使用并与其他屏幕共享的组件的文件夹。在`components`目录中，我们将创建一个新的文件夹“`shared`”，其中包含文件`card.js`（图 6-17）。

![图 6-17：在 components 目录中的 shared 文件夹内的新文件 card.js](img/492392_1_En_6_Fig17_HTML.jpg)

我们的目标是渲染每个列表元素在一个卡片容器中。React组件就像一个函数；我们可以将每个比萨店的主要属性作为`props`传递给小的`Card`组件。

在新建的`card.js`文件中，我们需要导入React和React Native的基本组件。`Card`组件应该有一个图像、标题和一些细节。听起来我们需要`Image`和`Text`。为了使其看起来更整洁，我们需要`StyleSheet`和`View`组件。

```javascript
import React from "react";
import { View, Image, Text, StyleSheet } from "react-native";
```

在`card.js`文件中，我们定义`Card`为一个功能组件，并在文件底部导出它。

```javascript
const Card = () => {
    return (
        <View>
            <Image />
            <View>
                <Text>{ title }</Text>
                <Text>{ details }</Text>
            </View>
        </View>
    );
};
export default Card;
```

我们的`Card`组件的基本结构将是`View`、`Image`和`Text`元素。我们需要一个外层`<View>`容器来容纳标志图像，以及一个内层`<View>`容器来容纳`<Text>`项。这个结构将由我们的`Card`组件返回。

```javascript
<View>
    <Image source={{ uri: logo }} />
    <View>
        <Text>{ title }</Text>
        <Text>{ details }</Text>
    </View>
</View>
```

每个容器、图像和文本都需要某种样式，我们定义了在`Card`组件下的`Styles`对象。让我们从外部容器开始，设置布局样式属性如下：

```javascript
container: {
    marginTop: 20,
    backgroundColor: "white",
    overflow: "hidden",
    flex: 1,
    borderRadius: 15,
}
```

我们列表视图中的每张卡片都会使用`marginTop`属性定义填充。我将其设置为20，但你可以随意尝试并看看效果如何，以及你更喜欢哪种外观。背景为白色，以便使比萨店名称和城市更加醒目。默认情况下，`overflow`属性有两个选项，“`visible`”和“`hidden`”。`hidden`将确保图像不会遮挡我们设置为15的圆角。最后，`flex`将控制卡片元素沿轴的放置位置.^(³⁴)

图像是卡片元素的重要组成部分，我们希望容器宽度为100%，并将高度设置为250点。

```javascript
logo: {
    width: "100%",
    height: 250,
}
```

文本元素应居中，并带有一些填充，如下所示：

```javascript
inner: {
    padding: 20,
    flex: 1,
    justifyContent: "center",
    width: "100%",
    height: 100,
}
```

卡片元素的标题和详细信息属性在概念上将与我们在`ListView`组件中拥有的相同。然而，我们可以尝试其他颜色和`fontSize`属性。请随意尝试颜色、大小和字体。

```javascript
title: {
    fontSize: 28,
    margin: 10,
    fontWeight: "bold",
    color: "black",
    textAlign: "center",
},
details: {
    fontSize: 15,
    margin: 10,
    fontWeight: "bold",
    color: "blue",
    textAlign: "center",
}
```

我们将`{logo}`、`{title}`和`{details}`作为属性传递给`Card`组件。

```javascript
const Card = ({ logo, title, details }) => {
    //code
}
```

`Image`组件对尺寸和源非常敏感，正如你可能从之前的示例中回忆的那样。比萨店的标志将以`URI`的形式提供，我们需要在图像源关键字中包含“`uri`”。

```javascript
<Image source={{ uri: logo }} style={styles.logo} />
```

您可以在`cards.js`文件中看到整个`Card`组件，如图 6-18所示。

![图 6-18：card.js 文件中的 Card 组件](img/492392_1_En_6_Fig18_HTML.jpg)

我们将`Card`组件导入到`function_list_view.js`中，并将其放置在`<FlatList>`元素内部。

```javascript
import Card from "./shared/card";
```

所有比萨店属性都将作为属性传递给`Card`组件。这个`Card`组件将替换我们之前在`<FlatList>`中使用的`<Text>`标签。

```javascript
<FlatList
    data={pizzerias}
    keyExtractor={(item) => item.id.toString()}
    renderItem={({ item }) => (
        <Card
            logo={item.logo_image}
            title={item.pizzeria_name}
            details={`${item.city}, ${item.state}`}
        />
    )}
/>
```

我将在`<SafeAreaView>`元素内部使用`<View>`标签包裹`<FlatList>`组件。确保将`View`组件导入到`function_list_view.js`文件中。对于新的`<View>`容器，我们将使用填充和灰色颜色设置样式如下：

```javascript
container: {
    backgroundColor: "#eeeeee",
    padding: 20,
}
```

最后，为了在列表屏幕中为卡片腾出一些空间，我将移除所有元素，如比萨饼的`<Image>`和带有“Pizza vs. Pizza App”的`<Text>`标签。同样，对于不再使用的样式属性，请随意删除它们。`FlatList`将是我们的`ListView`组件的主要元素，如图 6-19所示。

![图 6-19：FlatList 元素渲染 Card 组件](img/492392_1_En_6_Fig19_HTML.jpg)

在本章中，我们回答了“如何从Django项目检索数据并在移动平台上渲染它”的问题。本章是另一个例子，说明使用Django和构建RESTful API结构可以为开发者提供使用任何前端技术的能力。我希望到现在你已经感受到了Django作为后端的力量和多功能性。除了CRUD操作之外，Django将是一个执行任何数据分析、数据处理、机器学习和自动化的绝佳平台，利用Python的力量。

在下一章中，我们将探索创建操作，并了解我们如何从用户那里接收数据并将其发送到后端。

脚注