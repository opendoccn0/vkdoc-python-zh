# 4. 组装我们应用程序的各个部分

在前面的章节中，我们已经开始了 Django 项目和 React 项目，代表了我们的移动应用程序的后端和前端部分。在本章中，我将解释如何将用户界面附加到我们的引擎上，并构建我们的 MVC 模型。React 将帮助我们收集所有部件，并使我们的 CRUD 更加灵活和用户友好。本章的目的不是构建我们应用程序的桌面版本，而是向您展示 React 的实际应用，并为您准备 React Native。我们不会在样式和装饰上花费太多时间，因为我们的最终目标是移动应用程序。尽管如此，如果您决定继续构建桌面版本，本章将为您提供许多附加 React 功能的坚实基础。

## 跨源资源共享

在我们启动了 React 项目并在`localhost:3000`上运行它，同时 Django 项目在`8000`服务器上运行之后，你可能正在问自己一个问题，那就是我们如何将这两个项目连接起来。一般思路是通过调用 API 并使用 React 渲染后端数据。然而，Django 不会接受来自未知来源的外部请求。通常，当你将项目部署到生产服务器时，你会用域名替换临时开发服务器 URL。任何网站默认都会限制来自其他域的资源访问。为了允许我们的 React 应用程序从 Django 项目获取 URL，我们需要安装并启用 CORS（跨源资源共享）。有一个 Django 扩展，`django-cors-headers`，它通过非常灵活的设置向响应添加 CORS 头部^(²²)。我们现在将整个过程走一遍。如果你想了解更多关于这个包和其他可用选项，请直接访问源：[`https://pypi.org/project/django-cors-headers/`](https://pypi.org/project/django-cors-headers/)。

任何你想添加到 Django 项目中的库，都要确保你的虚拟环境已经激活。同时，别忘了将包名和版本追加到`requirements.txt`文件中。在你的`pizzavspizza`目录中，如果你使用的是 Mac，运行`source`命令来激活虚拟环境。

```bash
source venv/bin/activate
```

对于 Windows，在`Scripts`目录中激活 virtualenv，如下所示：

```bash
\pizzavspizza\venv\Scripts\activate
```

如果你的虚拟环境已经激活，你可以使用`pip`命令安装`django-cors-headers`。

```bash
pip install django-cors-headers
```

`django-cors-headers`是一个应用，我们需要将其添加到 Django `settings.py`文件中的`INSTALLED_APPS`（如图 4-1）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig1_HTML.jpg](img/492392_1_En_4_Fig1_HTML.jpg)

图 4-1

在`settings.py`文件中将`'corsheaders'`添加到`INSTALLED_APPS`列表中

此外，我们还需要在相同的`settings.py`文件中将`'corsheaders.middleware.CorsMiddleware'`和`'django.middleware.common.CommonMiddleware'`添加到`MIDDLEWARE`列表中。尽量将它们放在列表的起始位置（如图 4-2）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig2_HTML.jpg](img/492392_1_En_4_Fig2_HTML.jpg)

图 4-2

在`settings.py`文件中将`corsheaders.middleware.CorsMiddleware`放在`MIDDLEWARE`列表的顶部

设置和配置 CORS（跨源资源共享）的最后一个步骤是为我们的 Django 项目添加`CORS_ORIGIN_ALLOW_ALL`或`CORS_ORIGIN_WHITELIST`选项。当`CORS_ORIGIN_ALLOW_ALL`设置为`True`时，将允许所有站点访问我们的 API。当你处于开发模式时，这是完全正常的。如果你想具体指定所有有权从你的网站获取数据的域名，那么你需要将它们作为列表分配给`CORS_ORIGIN_WHITELIST`。后者对于生产模式来说更可取。为了简单起见，我们将设置`CORS_ORIGIN_ALLOW_ALL = True`（如图 4-3）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig3_HTML.jpg](img/492392_1_En_4_Fig3_HTML.jpg)

图 4-3

`settings.py`中的 CORS 配置

## 使用 Axios 获取 Fetch API

正如你记得的，在前一章中，我们讨论了 React 组件结构，并编写了一个`PizzaList`组件，该组件将读取从文件导入的 dummy JSON。现在是时候用我们数据库中的实际记录替换 dummy 数据了。

确保你的两个项目都在本地服务器上运行。为了提醒你，使用命令`runserver`启动 Django，你应该能在浏览器中看到它位于`http://127.0.0.1:8000`。有时，为了简化起见，开发者会将`127.0.0.1`部分替换为`localhost`，最终的 IP 地址看起来像`localhost:8000`。

```bash
python manage.py runserver
```

React 使用命令`npm start`启动，如果你导航到`localhost:3000`，它将在另一个浏览器窗口中运行。

```bash
npm start
```

目前，我们的`PizzaList`组件只有一个方法`render()`，它遍历从文件导入的`DummyData`。我们需要用实际数据替换`DummyData`。在 React 组件中调用 API 的最佳位置是`componentDidMount()`方法。在我们将此方法添加到组件之前，让我简要解释一下它是如何工作的。

### 组件的生命周期

目前，我们的`PizzaList`组件只有一个方法`render()`。正如我之前提到的，`render()`对于组件至关重要。当你渲染一个组件时，React 正在将此元素插入 DOM，或者说，正确的话，是挂载。稍后，这个组件可能会用新数据更新，或者完全从 DOM 中卸载，或者简单地说，被删除。这个过程称为组件的生命周期（如图 4-4）。你可以将这个过程比作舞台上的演员。演员上台表演，就像组件成为 DOM 的一部分并渲染某些内容。如果观众喜欢表演，演员可以再表演一次，就像相同的组件用新数据更新一样。最后，当演出结束时，演员离开舞台，我们暂时卸载组件。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig4_HTML.jpg](img/492392_1_En_4_Fig4_HTML.jpg)

图 4-4

组件的生命周期

如果我们将挂载过程分解成步骤，我们会看到首先调用`constructor()`方法，然后是`render()`，最后是`componentDidMount()`。到目前为止，我们主要使用了`render()`方法。在下一章，我们将看到`constructor()`和`componentDidMount()`方法的实际应用。构造函数方法用于两件事，初始化对象和处理事件。在`render()`方法将组件添加到 DOM 之前，对象的所有属性都应该就位。因此，`componentDidMount()`在组件被添加到 DOM 之后触发。`componentDidMount()`的主要思想是在组件中添加补充语句。这个方法非常适合在组件内部进行 API 调用。

虽然技术上`componentDidMount()`方法是在组件渲染后调用的，但将其放在`render`方法之上是一个好主意。这正是我们在`PizzaList`组件中定义它的地方。在`componentDidMount()`中，我们将使用 JavaScript 库 Axios 调用我们的 API。在 React 中调用 API 有两种方式：Axios 或`fetch`方法。两者都做同样的事情——向服务器发送请求。我鼓励你尝试这两种选项，看看哪种更适合你。`Fetch`是一个 JavaScript 方法，你不需要安装它。如果你想尝试，我在脚注中有一个`fetch`方法的例子.^(²³) 这里，我将使用 Axios。Axios 语法更简单，而且我们还需要它来处理 React Native 部分。

要开始使用 Axios，我们需要使用`npm`命令安装它。

```bash
npm install axios
```

安装 Axios 后，我们可以在`pizzavspizza.js`文件中导入它。

```javascript
import axios from 'axios'
```

下一步是在`componentDidMount`中实现我们的第一个 API 调用。为了发送 GET 请求并从我们的数据库获取数据，我们将使用`axios.get`方法。语法很简单，你可以在这里找到所有 HTTP 请求的可用选项：[`www.npmjs.com/package/axios`](https://www.npmjs.com/package/axios)。`axios.get`方法将返回一个响应，现在我们只需使用`console.log()`打印这些数据。

```javascript
componentDidMount(){
axios.get("http://127.0.0.1:8000/")
.then((response) => {
console.log(response)
})
.catch(function (error) {
console.log(error);
})
}
```

您可以在浏览器中找到来自 API 的传入数据。请确保您的本地服务器正在`localhost:3000`端口上运行。右键单击鼠标应获取包含检查选项的开发者工具菜单（我正在使用 Chrome 浏览器）。选择检查选项，并确保已选择控制台菜单以查看 JavaScript 代码的实际运行情况。可能会有一些警告。现在先忽略它们，寻找`Array (3)`。您将在`pizzeriaslist.js:8`行代码旁边找到`Array (3)`。点击这个小箭头以展开数组。该数组包含来自我们的 Django 项目（图 4-5）的所有数据，并且结构上看起来像 JSON。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig5_HTML.jpg](img/492392_1_En_4_Fig5_HTML.jpg)

图 4-5

`console.log()`打印的数据

好的，API 调用一切顺利，我们可以通过将其添加到状态中来设置`PizzaList`组件的传入数据作为属性值。

在`PizzaList`组件中，初始化状态并定义`pizzeriasData`为一个空数组，如下所示：

```javascript
state = {
pizzeriasData:[]
}
```

定义状态后，我们需要将我们的数据传递给它。用`setState`方法替换`console.log`命令。

```javascript
this.setState({pizzeriasData: response.data})
```

属性`data`将从响应中获取 JSON。最后但同样重要的是，我们需要更改`PizzaList`组件中的`render`方法。我们需要用实际数据替换`render`方法中的`DummyData`。

```javascript
this.state.pizzeriasData
```

用状态中的`pizzeriasData`替换占位符数据：

```javascript
render(){
return(
{this.state.pizzeriasData.map(item => {
return {item.pizzeria_name},{item.city}
})
}
)}
```

在这种情况下，`item`是一个变量名。`"pizzeria_name"`和`"city"`是数据库中的字段名。不要忘记从您的文件中删除`DummyData`导入。最终，您的`pizzeriaslist.js`文件应该看起来像图 4-6 中的那样。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig6_HTML.jpg](img/492392_1_En_4_Fig6_HTML.jpg)

图 4-6

在用 API 替换占位符数据后，`pizzeriaslist.js`中的`PizzaList`组件

在我们到达`PizzaDetail`组件之前，让我们简要地看看我们在浏览器中检查数据时收到的警告。黄色的是可以轻松修复的警告。警告“‘logo’已定义但从未使用”可以通过从`App.js`文件中删除以下行来修复：

```javascript
import logo from './logo.svg';
```

我们无论如何都不使用默认图像。红色警告比黄色警告更重要。错误消息“下载错误或资源不是有效的图像”意味着旧的 React 图像再也找不到。我们可以删除此链接，因为我们不再使用它。

警告“列表中的每个子项都应该有一个唯一的“key”属性”也值得注意，因为键在 React 中非常重要（图 4-7）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig7_HTML.jpg](img/492392_1_En_4_Fig7_HTML.jpg)

图 4-7
浏览器控制台中的警告消息

React 将虚拟 DOM 与“实际”HTML DOM 进行比较，并更新更改。如果信息已更改，则更新一个小元素比更新包含整个数据集的整个`div`容器要快。在我们的情况下，React 将根据键分别更新每个比萨店，而不是所有比萨店。通过为我们提供正确的对象来更新 React，我们需要直接从数据库中添加一个唯一的静态`id`到`<h3>`标签。如果您仔细查看图 4-5 中我们从 API 收到的每个对象，每个比萨店都以`"id"`开头。如果您找不到它，请确保您已将`"id"`字段添加到 Django 项目的序列化器中。这个`"id"`可以用作 React 应用程序中的键。确切地说，我们应该在`pizerriaslist.js`文件的第 26 行（图 4-6）中添加键，正如警告消息所建议的。

```javascript
render(){
return(
{this.state.pizzeriasData.map(item => {
return {item.pizzeria_name}, {item.city}
})}
)}
```

之后，键警告应该消失，并且每个比萨店记录都应该分配一个带有原始`id`的键。您仍然可能会看到一条黄色警告，即`PizzaDetail`已定义但从未使用。现在这没关系。

## 详细视图

现在是时候调用详细 API 并设置我们应用程序的详细视图了。在我们到达前端部分之前，我们需要回顾一下 Django 项目中的`serializers.py`文件中的`PizzeriaListSerializer`。

Django REST 提供了一种巧妙的方法来构建自定义方法并将它们绑定到序列化器中的 API 数据作为额外的字段。这种机制允许您对对象进行任何操作，并将结果作为对象的属性返回。我们将从一个简单的例子开始，并为我们的`Pizzeria`模型创建一个返回详细视图绝对 URL 的方法。`PizzeriaRetrieveAPIView`的 URL 有两个部分，一个是根 URL，另一个是对象的`id`。尽管您可以将对象的`id`连接到根 URL，但绝对 URL 是首选解决方案。绝对 URL 作为对象的属性出现；永远不会出现任何不匹配。`SerializerMethodField`的组合需要两件事：您需要声明字段的名称并定义一个以`get_`为前缀的字段名称的方法。

在当前情况下，我们需要在`PizzeriaListSerializer`中声明一个绝对 URL 字段，如下所示：

```python
absolute_url = serializers.SerializerMethodField()
```

不要忘记将`absolute_url`包含在序列化器本身中作为字段，第 16 行（图 4-8）。然后定义和组合`get_absolute_url`方法：

```python
def get_absolute_url(self, obj):
return reverse('pizzeria_detail', args=(obj.pk,))
```

我们的自定义方法将接受一个`obj`参数，它引用`Pizzeria`实例本身，并返回`PizzeriaRetrieveAPIView`URL 模式。这可以通过在 URL 分派器`urls.py`文件中定义的`'pizzeria_detail'`标签的帮助来实现。

最后，我们需要从 Django REST framework 中导入`reverse`。

```python
from rest_framework.reverse import reverse
```

更新的`PizzeriaListSerializer`应该看起来像图 4-8 中的那样。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig8_HTML.jpg](img/492392_1_En_4_Fig8_HTML.jpg)

图 4-8
`PizzeriaListSerializer`中的`get_absolute_url`方法

在将自定义字段添加到我们的`PizzeriaListSerializer`之后，我们将在 JSON 数据中看到`absolute_url`。我们的最终目标是点击列表视图中的比萨店名称来调用`absolute_url`API。然后，我们将比萨店详情传递给`PizzaDetail`组件。
为了在点击时渲染`PizzaDetail`并调用`absolute_url`，我们需要在`pizzeriaslist.js`文件中组合两个新的方法。你可能会问为什么我们需要为这么简单的工作使用两个单独的方法。当然，你可以把所有东西都挤到一个方法里，但更好的做法是让每个方法只负责一个任务，比如获取 API。

# 我们的 API 调用方法将被命名为 `getPizzaDetail`，并接受一个 `Pizzeria` 实例作为参数。

使用 `Axios get` 方法，我们将获取信息并将该数据设置为 `PizzaList` 组件的属性。

```javascript
getPizzaDetail(item){
axios.get("http://127.0.0.1:8000".concat(item.absolute_url))
.then((response) => {
this.setState({pizzeria: response.data})
})
.catch(function (error) {
console.log(error);
});
}
```

我希望到目前为止，`getPizzaDetail` 方法中的所有内容对你来说都很有意义。我们将 `Pizzeria` 实例传递到 `getPizzaDetail` 方法中。`Item` 代表实例，我们可以访问其属性 `absolute_url`。为了获取比萨店的全部详情，我们调用 `axios.get` 方法。如果 API 调用成功，那么我们可以将接收到的响应存储为 `State` 中的“`pizzeria`”。

## 下一个方法，`showPizzeriaDetails`

将在用户点击特定的比萨店时调用 `getPizzaDetail` 方法并更改特殊属性 `showComponent` 为 `true`。在我们的 `State` 中，我们最初将其定义为 `false`。这将确保 `PizzaDetail` 组件不会提前显示。

```javascript
showPizzeriaDetails(item){
this.getPizzaDetail(item);
this.setState({ showComponent: true });
}
```

## 由于我们的 `State` 变得越来越复杂，我们需要使用构造函数方法。

构造函数方法初始化 `State` 并绑定方法。构造函数方法将在组件挂载之前被调用。

```javascript
constructor(props) {
super(props);
this.state = {
pizzeriasData: [],
pizzeria: " ",
showComponent: false,
};
this.getPizzaDetail=this.getPizzaDetail.bind(this);
this.showPizzeriaDetails=this.showPizzeriaDetails.bind(this);
}
```

## 最后，我们需要在 `render()` 方法中使用事件处理程序 `onClick` 调用 `showPizzeriaDetails` 方法并将点击的对象作为参数传递。

我们将 `PizzaDetail` 组件放入 `render()` 方法并传递比萨店详情作为 `props`。条件运算符“`？`”将确保只有当 `showComponent` 值更改为 `true` 时才调用 `PizzaDetail`。

```javascript
render() {
return (
{this.state.pizzeriasData.map((item) => {
return (
 this.showPizzeriaDetails(item)}>
{item.pizzeria_name}, {item.city}

);
})}
{this.state.showComponent ? (

) : null}

);
}
```

在移动到 `PizzaDetail` 组件之前，你可以将你的代码与 `PizzaList` 组件（图 4-9）进行比较。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig9_HTML.jpg](img/492392_1_En_4_Fig9_HTML.jpg)

**图 4-9** 带有在点击时调用 `showPizzeriaDetails` 方法的选项的 `PizzaList` 组件

在上一章中，我们已经创建了 `pizzeriadetail.js` 文件。现在是时候修改 `PizzaDetail` 组件并渲染通过 `PizzeriaDetailSerializer` 字段传入的比萨店的所有属性了。

请记住，在目前，我不会为我们的应用外观进行样式设计。同样，在本章中，我们正在学习 React 原则。当开始构建我们的移动应用时，我们将处理外观。现在我想专注于 CRUD 的基本结构。我将添加的唯一样式是将 `PizzaDetail` 与 `PizzaList` 组件区分开来。

## 一开始，我们需要在 `render()` 方法中将来自 `PizzaList` 组件的 `props` 分配给变量 `obj`。

实际上，我们将用实际数据替换旧的占位符 `props`。

```javascript
const obj = this.props.pizzariaDetail;
```

使用最少的样式，我将在我们的 `<div>` 容器中添加黄色边框并更改文本颜色为黄色。

使用几个 `<h4>`、`<h5>` 和 `<h6>` 标签，我将按照图 4-10 中所示的方式安排来自 `obj` 的详细信息。旧变量 `p` 将被 `obj` 替换。同时，用我们模型的实际属性替换旧名称（图 4-10）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig10_HTML.jpg](img/492392_1_En_4_Fig10_HTML.jpg)

**图 4-10** `PizzaDetail` 组件，数据来自 `PizzeriaDetailSerializer`，通过 JSX 结构化

如果所有本地服务器都在运行，你可以在浏览器中打开我们的前端部分并测试详情组件，方法是点击列表中的比萨店名称。结果，你应该看到一个带有黄色文本的框，渲染详细信息（图 4-11）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig11_HTML.jpg](img/492392_1_En_4_Fig11_HTML.jpg)

**图 4-11** 应用的前端视图，渲染详细信息

# 创建视图

在我看来，CRUD 中的创建部分是最令人兴奋的。我们可以使用 JSX React 表单和 `Axios post` 方法来实现它。我们将在我们的 `pizzerias` 文件夹中定义一个新的组件 `PizzaForm`，在包含所有组件的同一目录下。创建 `pizzeriaform.js` 文件（图 4-12）。组成表单组件的步骤如下：在表单组件的 `render` 方法中，定义用户需要填写所有字段的输入，使用 `handle` 方法捆绑传入的数据并设置 `State`。然后使用 `axios.get` 方法调用 `PizzeriaCreateAPIView` 并发送数据。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig12_HTML.jpg](img/492392_1_En_4_Fig12_HTML.jpg)

**图 4-12** 为 `PizzaForm` 组件创建的新的 `pizzeriaform.js`

## 在 `pizzeriaform.js` 中，导入 `React` 和 `Axios`。

```javascript
import React, { Component } from "react";
import axios from "axios";
```

## 我们需要定义 `PizzaForm` 组件。

```javascript
class PizzaForm extends React.Component {
//Code
}
export default PizzaForm;
```

## 在我们进入编码部分之前，我想概述在 `PizzaForm` 组件中需要放置的结构。

记住，任何组件都需要一个 `render()` 方法；这是放置包含所有输入字段的 JSX `<Form>` 的地方。大多数网络表单都使用提交按钮。在我们的情况下也不例外，我们将将其绑定到我们的表单。

除了提交按钮和输入字段之外，我们还需要设置两个事件处理程序方法。`handleSubmit` 方法将在提交时触发，`handleChange` 方法在输入时触发。我将从 `handleChange()` 开始，该函数将在传入数据时触发并接受 `event` 作为参数。此外，`handleChange` 方法将设置输入的数据为 `State`。第二个方法，`handleSubmit()`，将调用 `axios.post()` 并发送数据。此方法将由表单的内置 `onSubmit` 处理程序触发。将“`handle`”设计到方法名称中是 React 中的常规做法。

```javascript
handleChange(event) {
//Code
}
handleSubmit(event) {
event.preventDefault();
}
render() {
const { pizzeria_name } = this.state;
return (
);
}
```

我们需要在 `render()` 方法中定义 `pizzeria_name` 并将其用作“`name`”键和值等效。内置的 `onChange` 事件处理程序将绑定到 `handleChange` 方法。最佳实践是在 `handleSubmit` 方法中包含 `event.preventDefault()` 以防止意外点击。

在构造函数中，我们会定义属性。确保 `State` 中的属性名称与输入中“`name`”键的值匹配。此外，我们还需要在构造函数中将自定义方法绑定到组件上。

# React 表单处理教程

在浏览器中渲染表单后，`pizzeria_name` 是一个空字符串。这就是我们在构造函数中设置的默认值。一旦我们收到用户的值，我们就会在 `handleChange` 方法中调用 `setState` 来重新分配 `pizzeria_name` 到传入的文本。

```javascript
handleChange(event) {
this.setState({[event.target.name]:event.target.value});
}
```

这种设置可以帮助我们通过“name”和“value”键从输入表单中获取值并分配给正确的属性。`event.target.name` 给我们提供了将多个输入捆绑在一起的选择。`PizzaForm` 组件应该导入到 `pizzeriaslist.js` 中，并添加到 `PizzaList` 组件中。确保 `<PizzaForm/>` 会进入 `render()` 方法返回的 main `<div>` 容器。

为了测试我们的解决方案，在 `handleSubmit` 方法中放置 `console.log(this.state.pizzeria_name)` 并在提示中输入任何文本，然后点击提交按钮。借助检查工具，你可以在浏览器控制台中看到相同的文本（图 4-13）。^(²⁴)

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig13_HTML.jpg](img/492392_1_En_4_Fig13_HTML.jpg)

**图 4-13** 在浏览器控制台中，你可以看到你在网页提示中输入的相同文本

```javascript
handleSubmit(event) {
event.preventDefault();
console.log(this.state.pizzeria_name);
axios
.post("http://127.0.0.1:8000/create/", {
pizzeria_name: this.state.pizzeria_name
})
.then((response) =>{
console.log(response);
})
.catch(function (error) {
console.log(error);
});
}
```

请记住，`.post()` 方法中的 `pizzeria_name` 键必须与 `PizzeriaDetailSerializer` 中的字段名称匹配。确保你的 Django 项目正在运行。我将在提示中输入“我的家乡披萨”并点击提交按钮。如果你也这样做，并在浏览器中重新加载网页，你应该在我们的披萨店列表中看到“我的家乡披萨”（图 4-14）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig14_HTML.jpg](img/492392_1_En_4_Fig14_HTML.jpg)

**图 4-14** “我的家乡披萨”已成功写入我们的数据库并在列表视图中渲染

此外，你可以检查我们在控制台中接收并打印的响应。状态是 201，并且“已创建”消息证明我们已经成功将一个新的披萨品牌添加到我们的数据库中（图 4-15）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig15_HTML.jpg](img/492392_1_En_4_Fig15_HTML.jpg)

**图 4-15** 状态 201 证明了 post 方法的成功执行和新对象的创建

我希望你已经理解了 React 表单背后的概念。我们可以用相同的逻辑将 `PizzeriaDetailSerializer` 的其余字段添加到我们的 `render` 方法中。我们不会接受 `id` 字段，因为它会被自动分配。此外，`active` 字段默认设置为 `True`。在这个例子中，我们不会将任何图片附加到表单上。发送图片需要更多的解释。我们将在第 7 章节中详细介绍附加和发送图片的过程。现在，我们只省略这个字段。

```javascript
render() {
const {
pizzeria_name,
street,
city,
state,
zip_code,
website,
phone_number,
description,
email,
} = this.state;
return (
<div>
<form onSubmit={this.handleSubmit}>
<label>
Pizzeria Name:
<input type="text" name="pizzeria_name" value={pizzeria_name} onChange={this.handleChange} />
</label>
<br />
<label>
Street:
<input type="text" name="street" value={street} onChange={this.handleChange} />
</label>
<br />
<label>
City:
<input type="text" name="city" value={city} onChange={this.handleChange} />
</label>
<br />
<label>
State:
<input type="text" name="state" value={state} onChange={this.handleChange} />
</label>
<br />
<label>
Zip Code:
<input type="text" name="zip_code" value={zip_code} onChange={this.handleChange} />
</label>
<br />
<label>
Website:
<input type="text" name="website" value={website} onChange={this.handleChange} />
</label>
<br />
<label>
Phone Number:
<input type="text" name="phone_number" value={phone_number} onChange={this.handleChange} />
</label>
<br />
<label>
Description:
<textarea name="description" value={description} onChange={this.handleChange} />
</label>
<br />
<label>
Email:
<input type="text" name="email" value={email} onChange={this.handleChange} />
</label>
<br />
<button type="submit" style={{color: 'white'}}>Submit</button>
</form>
</div>
);
}
```

除了“名称”和“值”键之外，我还将每个 `<input>` 标签包裹在 `<div></div>` 标签中，以给我们的表单添加一点结构。在表单上方定义所有输入“名称”键为常量。对于样式，我在提交按钮上添加了白色颜色以提高可见性。我知道目前的样式远非完美，我们将在开始构建移动前端时添加样式。在 `render()` 方法之后，我们需要将相同的“名称”键输入添加到构造函数中，并将它们定义为空字符串。

```javascript
constructor(props) {
super(props);
this.state = {
pizzeria_name: " ",
street: " ",
city: " ",
state: " ",
zip_code: " ",
website: " ",
phone_number: " ",
description: " ",
email: " ",
};
this.handleChange = this.handleChange.bind(this);
this.handleSubmit = this.handleSubmit.bind(this);
}
```

最后，我们需要将所有值传递给 `axios.post()` 方法作为字典。

```javascript
handleSubmit(event) {
event.preventDefault();
axios
.post("http://127.0.0.1:8000/create/", {
pizzeria_name: this.state.pizzeria_name,
street: this.state.street,
city: this.state.city,
state: this.state.state,
zip_code: this.state.zip_code,
website: this.state.website,
phone_number: this.state.phone_number,
description: this.state.description,
email: this.state.email,
})
.then((response) => {
console.log(response);
})
.catch(function (error) {
console.log(error);
});
}
```

**注意**

在将值输入到表单字段之前，请确保它们已以正确的格式输入，并且将与我们的 Django 模型中的验证字段匹配。例如，网站值应以“http://”开头，电话号码应为精确的十位数字。我们将在第 7 章中添加到输入字段的验证。

确保您的本地服务器都已启动并运行。作为一个测试，我将输入我们办公室附近在芝加哥的我最喜欢的比萨店名称，Pizano’s（图 4-16）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig16_HTML.jpg](img/492392_1_En_4_Fig16_HTML.jpg)

**图 4-16** 在表单中输入信息

如果所有信息都正确输入，并且您在 `pizzeriaform.js` 中没有错误，您需要刷新浏览器并单击新创建的 Pizano’s 记录，Web 应用程序将渲染该联合体的所有详细信息（图 4-17）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig17_HTML.jpg](img/492392_1_En_4_Fig17_HTML.jpg)

**图 4-17** 组件 `PizzaDetail` 渲染了点击记录的详细信息

## 更新视图

一般来说，更新与创建方法非常相似，使用 `PATCH` 请求完成。您可能会问，我们为什么不使用 `PUT` 方法？答案是 `PUT` 替换整个对象，而 `PATCH` 应用部分更改。遵循 `REST` 架构风格，我们将在 `Django` 项目的`serializers.py`中添加自定义序列化器字段`update`，并将其定义为`SerializerMethodField()`。逻辑非常简单；每次我们需要向我们的比萨店实例添加方法时，我们将使用`SerializerMethodField()`。我们已经在本章中详细介绍了在详细视图中创建方法字段的步骤。这次，我将只向您展示包含更新字段的`PizzeriaDetailSerializer`（图 4-18）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig18_HTML.jpg](img/492392_1_En_4_Fig18_HTML.jpg)

图 4-18 包含 `SerializerMethodField` 更新字段的 `PizzeriaDetailSerializer`

如图 4-18 所示，逻辑很简单；我们定义字段，将字段“更新”包含在字段列表中，并在字段名称之前创建一个不可变的前缀`get`。只有这一次，我们包含`urls.py`文件中的“pizza_update”标签。反向方法将根据此标签获取更新视图的 `URL` 模式。

在前端部分，我们需要在`pizzeriadetail.js`文件中将“更新”按钮添加到`PizzaDetail`组件中。单击该按钮将显示另一个组件`PizzaUpdate`，我们尚未创建它。

```
 this.updatePizzeriaDetails()}>
更新

```

为了渲染`PizzaUpdate`组件，我们将添加事件处理程序“onClick”并创建“updatePizzeriaDetails”方法。

```
updatePizzeriaDetails() {
this.setState({ showComponent: true });
}
```

“updatePizzeriaDetails”是一个简单的方法，它会在点击时将`showComponent`从 `False` 切换到 `True`。此外，我们还需要在`PizzaDetail`的`render`方法中添加`PizzaUpdate`组件。

```
{this.state.showComponent ?  : null}
```

请注意，我们将一个对象作为 `props` 传递给`PizzaUpdate`组件。我们的`PizzaUpdate`组件将接受要更新的比萨店实例。

`PizzaDetail`组件的最后部分是构造函数方法。我们将在`State`中定义`showComponent`，并将`updatePizzeriaDetails`方法绑定。

```
constructor(props) {
super(props);
this.state = {
showComponent: false,
};
this.updatePizzeriaDetails = this.updatePizzeriaDetails.bind(this);
}
```

最后，我们的`PizzaDetail`组件应如图 4-19 所示。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig19_HTML.jpg](img/492392_1_En_4_Fig19_HTML.jpg)

图 4-19 组件 `PizzaDetail` 在点击时将显示 `PizzaUpdate` 组件

最后，是时候创建`pizzeriaupdate.js`文件并构建`PizzaUpdate`组件了。在您创建`pizzeriaupdate.js`并声明`PizzaUpdate`组件之后，将它们导入到`pizzeriadetail.js`文件顶部。`PizzaUpdate`的大部分内容将类似于`PizzaForm`组件。由于逻辑相同，我不想浪费您的时间，我们只将重点放在“描述”字段上。在这里，我们将使用描述字段作为可更新字段的示例。如果您想使序列化器中的所有字段都可更新，只需按照我们即将为“描述”字段执行的相同步骤即可。一般来说，过程将是为每个字段创建一个输入，并使用`axios.patch()`方法发送传入的数据——这正是我们现在将使用“描述”字段执行的操作。

我将复制`PizzaForm`组件到我的`pizzaupdate.js`并稍作修改。首先，我将`obj_to_update`设置为要更改的`State`中的对象，并将从`PizzaDetail`传递的属性作为值分配。请注意，`React State` 是不可变的，并且如果属性更改，则不会更改。在构造函数中从属性初始化状态很棘手。如果您计划稍后更改您的属性，则不应在状态中初始化它们。但是，有一些例外。我们不会在`PizzaUpdate`组件的任何时间更改我们的属性；因此，我们可以将它们设置在状态中。此外，我将“value”初始化为实际要更新的数据的键。最初，它将在描述字段中渲染旧数据，用户可以使用新信息进行修改。

```
constructor(props) {
super(props);
this.state = {
obj_to_update: this.props.pizzariaUpdate,
value: this.props.pizzariaUpdate.description,
};
this.handleChange = this.handleChange.bind(this);
this.handleSubmit = this.handleSubmit.bind(this);
}
```

如图所示，在构造函数中，我们正在绑定与我们在`PizzaForm`组件中用于提交表单相同的`handleChange`和`handleSubmit`方法。我将稍微调整`handleChange`方法，以便从`<input>`标签中提取一个值，因为在这个示例中，我们只使用描述字段。

```
handleChange(event) {
this.setState({ value: event.target.value });
}
```

我们的 `handleSubmit` 函数将调用 `axios.patch()`方法。
`PATCH` 方法类似于 `POST`，需要一个 `URL` 和我们要发送的数据。我们将把更新 `URL` 与域名或 `IP` 地址连接起来，并将数据作为从状态中获取的值发送。在以下示例中，“description”是我们试图更新的模型字段，而 `this.state.value` 代表我们从用户那里捕获的信息。

```
handleSubmit(event) {
event.preventDefault();
axios .patch("http://127.0.0.1:8000".concat(this.state.obj_to_update.update), {
description: this.state.value,
})
.then((response) => {
console.log(response);
})
.catch(function (error) {
console.log(error);
});
}
```

`render()`方法与我们在 `PizzaForm` 组件中做的是相当相似的；我们移除了除了“description”之外的所有字段。我们也不需要“name”键，因为只有一个“description”值。我添加了最基本的一些样式，文本和边框为红色，以便使该元素在页面上可见。

```
render() {
const { value } = this.state;
return (
Updating
);
}
```

`PizzaUpdate` 组件的最终拼图应该看起来像图 4-22 中的那样。我们可以测试它，看看 `PATCH` 请求的实际效果。确保你的两个服务器都处于运行状态。我将选择 `Pizano` 的，在详细视图下，我会点击更新按钮。之后，我们应该能够看到更新组件和包含我们计划更新的描述信息的表单字段（图 4-20）。在描述字段中，我将“Pizza and Pasta”改为“Great Place！”

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig20_HTML.jpg](img/492392_1_En_4_Fig20_HTML.jpg)

图 4-20 使用新记录更新比萨店的描述字段

在我们点击提交按钮并刷新页面后，我们的 `Pizano` 详细视图应该有一个新的描述（图 4-21）。请记住，我们在这里学习 `React` 的基础知识并练习 `API` 调用；稍后，在移动版本中，我们将花更多的时间在样式上。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig22_HTML.jpg](img/492392_1_En_4_Fig22_HTML.jpg)

图 4-22 组件 `PizzaUpdate`

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig21_HTML.jpg](img/492392_1_En_4_Fig21_HTML.jpg)

图 4-21 更新记录

删除视图
`Delete` 是最简单的方法，如果你已经走到这一步，你应该已经理解了如何实现它。我们需要添加“Delete”按钮，并在点击时调用一个方法，该方法将向我们的服务器发送 `DELETE` 请求。

我们将从 `Serializers` 中的自定义方法字段开始。在 `serializers.py` 文件中，`PizzeriaDetailSerializer` 是添加删除字段的正确位置。我们将将其定义为 `SerializerMethodField()`。紧接着，我们应该将“delete”字段添加到字段列表中，并构建一个以该字段命名的带有强制后缀 `get` 的方法。`reverse()`函数将通过查找指向标签‘pizzeria_delete’的正确 `API` 来生成 `URL`（图 4-23）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig23_HTML.jpg](img/492392_1_En_4_Fig23_HTML.jpg)

图 4-23 在 `serializers.py` 文件中的 `PizzeriaDetailSerializer` 中添加了删除字段

让我们回到我们的前端项目 `front_pizzavspizza`。让我们将删除函数放入 `PizzaDetail` 组件中。我们将遵循与 `Create` 和 `Update` 组件相同的步骤。我会复制我的“update”按钮元素，并将其重命名为“delete”。此外，`onClick` 处理程序将调用 `deletePizzeria` 方法，并传递一个具有“delete”属性的对象。

```
 this.deletePizzeria(obj.delete)}>
Delete

```

可能看起来有点奇怪，我们正在使用一个尚未定义的方法，但我们之前已经走过这条路，并且清楚地理解了它应该如何设计。

不要忘记在构造函数中将`deletePizzeria`方法绑定到 `PizzaDetail` 组件。

```
constructor(props) {
super(props);
this.state = {
showComponent: false,
};
this.updatePizzeriaDetails=this.updatePizzeriaDetails.bind(this);
this.deletePizzeria=this.deletePizzeria.bind(this);
}
```

我们的 `deletePizzeria` 方法将包含 `Axios delete()`方法。确保你在 `pizzeriadetail.js` 页面的顶部导入 `Axios` 库。像这样， `import axios from “axios”`。 语法与我们迄今为止所做的是非常相似的。

```
deletePizzeria(obj){
console.log(obj);
axios.delete("http://127.0.0.1:8000".concat(obj))
.then((response) => {
console.log(response);
})
.catch(function (error) {
console.log(error);
});
}
```

我们现在可以测试我们的删除功能了。我的目标是“My Hometown Pizza”记录。通过在详细视图中点击删除按钮，我将删除该记录。永久删除。在控制台中，你应该能够看到状态为 `204` 的响应消息被触发，这是 `axios.delete()`成功运行的证明（图 4-24）。在刷新我们的浏览器后，你将再也找不到“My Hometown Pizza”记录。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig24_HTML.jpg](img/492392_1_En_4_Fig24_HTML.jpg)

图 4-24 成功删除请求后状态为 `204` 的响应消息

请不要太关注我的记录的顺序。我在测试我的代码时添加和删除了一些记录。我的建议是始终运行你的代码，并使用 `console.log()`来测试程序中的每个步骤。不要等到你完成整个项目。

我们还可以做一件事来使我们的代码更干净、更灵活。在所有 `API` 调用中，我们使用了`http://127.0.0.1:8000`前缀。当你将你的项目部署到服务器上时，你的 `IP` 会改变。你也可能想使用域名。我们的 `URL` 的开头可以设置为环境变量。环境变量非常方便。定义变量，它们将在你的应用程序中的任何地方通过全局进程可用。根据你的生产周期，你可以有几个环境文件，其中你可以定义不同的全局变量集，并使用它们来处理不同的开发阶段。请不要将 `React` 环境变量文件与 `Django` 项目中的虚拟环境混淆。在 `React` 中，`.env` 文件更像是一个设置角色，你可以定义 `API`、密钥和其他与项目相关的变量。

我们将在我们的主要 `React` 项目文件夹 `front_pizzavspizza` 中创建`.env`文件。在`.env`文件中，我们将定义 `REACT_APP_URL`。`REACT_APP_URL = “http://127.0.0.1:8000”`

在我们将我们的 `URL` 的第一部分移动到`.env`文件后，我们就可以在任何前端 `Web` 应用程序中访问它。要将 `REACT_APP_URL` 投入实际应用，我们需要将所有 `Axios` 方法中的`http://127.0.0.1:8000`替换为

```
process.env.REACT_APP_URL
```

我们的 `PizzaList` 组件在 `pizzeriaslist.js` 文件中包含两个 `Axios get` 方法，在 `componentDidMount()`和 `getPizzaDetail()`中。在第一个实例中，我们需要将`process.env.REACT_APP_URL`变量传递给 `get` 方法，如下所示：

```
componentDidMount() {
axios
.get(process.env.REACT_APP_URL)
.then((response) => {
this.setState({ pizzeriasData: response.data });
})
.catch(function (error) {
console.log(error);
});
}
```

`getPizzaDetail()`中的详细 `URL` 包含一个对象 `ID`，并使用 `concat()`方法。环境变量`process.env.REACT_APP_URL,`可以通过绝对 `_url` 属性附加到正确的比萨店实例。

```
getPizzaDetail(item) {
axios  .get(process.env.REACT_APP_URL.concat(item.absolute_url))
.then((response) => {
this.setState({ pizzeria: response.data });
})
.catch(function (error) {
console.log(error);
});
}
```

按照相同的逻辑，您可以将本地服务器 `IP` `http://127.0.0.1:8000` 替换为 `PizzaDetail`、`PizzaForm` 和 `PizzaUpdate` 组件中的 `process.env.REACT_APP_URL` 环境变量。完成后，重新启动您的服务器并刷新浏览器。您的 `Web` 应用应该像之前一样运行。

在我们结束本章内容之前，有一些想法。本章的主要目的是向您展示如何使用 `React` 进行 `CRUD` 操作并练习组件组合。正如我之前提到的，`React Native` 是 `React` 的移动版本，了解其根源和一些实际知识是个不错的选择。如果我们目标是构建桌面版本，我们可以继续使用 `React` 并添加其他酷炫的功能。我希望现在您对组件、状态和属性有了很好的理解。在下一章中，我们将借助 `React Native` 将我们的应用程序迁移到移动平台。我们将使用 `iPhone` 和 `Android` 的原生元素，构建由 `Python Django` 驱动的现代移动应用程序的所有功能。

脚注