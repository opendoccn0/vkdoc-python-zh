# 4. 组装我们应用程序的各个部分

在前面的章节中，我们已经开始了 Django 项目和 React 项目，代表了我们的移动应用程序的后端和前端部分。在本章中，我将解释如何将用户界面附加到我们的引擎上，并构建我们的 MVC 模型。React 将帮助我们收集所有部件，并使我们的 CRUD 更加灵活和用户友好。本章的目的不是构建我们应用程序的桌面版本，而是向您展示 React 的实际应用，并为您准备 React Native。我们不会在样式和装饰上花费太多时间，因为我们的最终目标是移动应用程序。尽管如此，如果您决定继续构建桌面版本，本章将为您提供许多附加 React 功能的坚实基础。



## 跨源资源共享

在我们启动了 React 项目并在本地主机：3000 上运行它，同时 Django 项目在 8000 服务器上运行之后，你可能正在问自己一个问题，那就是我们如何将这两个项目连接起来。一般思路是通过调用 API 并使用 React 渲染后端数据。然而，Django 不会接受来自未知来源的外部请求。通常，当你将项目部署到生产服务器时，你会用域名替换临时开发服务器 URL。任何网站默认都会限制来自其他域的资源访问。为了允许我们的 React 应用程序从 Django 项目获取 URL，我们需要安装并启用 CORS（跨源资源共享）。有一个 Django 扩展，django-cors-headers，它通过非常灵活的设置向响应添加 CORS 头部^(²²)。我们现在将整个过程走一遍。如果你想了解更多关于这个包和其他可用选项，请直接访问源：[`https://pypi.org/project/django-cors-headers/`](https://pypi.org/project/django-cors-headers/)。

任何你想添加到 Django 项目中的库，都要确保你的虚拟环境已经激活。同时，别忘了将包名和版本追加到 requirements.txt 文件中。在你的 pizzavspizza 目录中，如果你使用的是 Mac，运行 `source` 命令来激活虚拟环境。

```
source venv/bin/activate
```

对于 Windows，在 Scripts 目录中激活 virtualenv，如下所示：

```
\pizzavspizza\venv\Scripts\activate
```

如果你的虚拟环境已经激活，你可以使用 pip 命令安装 django-cors-headers。

```
pip install django-cors-headers
```

django-cors-headers 是一个应用，我们需要将其添加到 Django settings.py 文件中的 INSTALLED_APPS（如图 4-1）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig1_HTML.jpg](img/492392_1_En_4_Fig1_HTML.jpg)

图 4-1

在 settings.py 文件中将 'corsheaders' 添加到 INSTALLED_APPS 列表中

此外，我们还需要在相同的 settings.py 文件中将 'corsheaders.middleware.CorsMiddleware' 和 'django.middleware.common.CommonMiddleware' 添加到 MIDDLEWARE 列表中。尽量将它们放在列表的起始位置（如图 4-2）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig2_HTML.jpg](img/492392_1_En_4_Fig2_HTML.jpg)

图 4-2

在 settings.py 文件中将 corsheaders.middleware.CorsMiddleware 放在 MIDDLEWARE 列表的顶部

设置和配置 CORS（跨源资源共享）的最后一个步骤是为我们的 Django 项目添加 `CORS_ORIGIN_ALLOW_ALL` 或 `CORS_ORIGIN_WHITELIST` 选项。当 `CORS_ORIGIN_ALLOW_ALL` 设置为 True 时，将允许所有站点访问我们的 API。当你处于开发模式时，这是完全正常的。如果你想具体指定所有有权从你的网站获取数据的域名，那么你需要将它们作为列表分配给 `CORS_ORIGIN_WHITELIST`。后者对于生产模式来说更可取。为了简单起见，我们将设置 `CORS_ORIGIN_ALLOW_ALL = True`（如图 4-3）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig3_HTML.jpg](img/492392_1_En_4_Fig3_HTML.jpg)

图 4-3

settings.py 中的 CORS 配置

## 使用 Axios 获取 Fetch API

正如你记得的，在前一章中，我们讨论了 React 组件结构，并编写了一个 PizzaList 组件，该组件将读取从文件导入的 dummy JSON。现在是时候用我们数据库中的实际记录替换 dummy 数据了。

确保你的两个项目都在本地服务器上运行。为了提醒你，使用命令 runserver 启动 Django，你应该能在浏览器中看到它位于 `http://127.0.0.1:8000`。有时，为了简化起见，开发者会将 127.0.0.1 部分替换为 localhost，最终的 IP 地址看起来像 localhost:8000。

```
python manage.py runserver
```

React 使用命令 npm start 启动，如果你导航到 localhost:3000，它将在另一个浏览器窗口中运行。

```
npm start
```

目前，我们的 PizzaList 组件只有一个方法 render()，它遍历从文件导入的 DummyData。我们需要用实际数据替换 DummyData。在 React 组件中调用 API 的最佳位置是 componentDidMount() 方法。在我们将此方法添加到组件之前，让我简要解释一下它是如何工作的。

## 组件的生命周期

目前，我们的 PizzaList 组件只有一个方法 render()。正如我之前提到的，render() 对于组件至关重要。当你渲染一个组件时，React 正在将此元素插入 DOM，或者说，正确的话，是挂载。稍后，这个组件可能会用新数据更新，或者完全从 DOM 中卸载，或者简单地说，被删除。这个过程称为组件的生命周期（如图 4-4）。你可以将这个过程比作舞台上的演员。演员上台表演，就像组件成为 DOM 的一部分并渲染某些内容。如果观众喜欢表演，演员可以再表演一次，就像相同的组件用新数据更新一样。最后，当演出结束时，演员离开舞台，我们暂时卸载组件。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig4_HTML.jpg](img/492392_1_En_4_Fig4_HTML.jpg)

图 4-4

组件的生命周期

如果我们将挂载过程分解成步骤，我们会看到首先调用 constructor() 方法，然后是 render()，最后是 componentDidMount()。到目前为止，我们主要使用了 render() 方法。在下一章，我们将看到 constructor() 和 componentDidMount() 方法的实际应用。构造函数方法用于两件事，初始化对象和处理事件。在 render() 方法将组件添加到 DOM 之前，对象的所有属性都应该就位。因此，componentDidMount() 在组件被添加到 DOM 之后触发。componentDidMount() 的主要思想是在组件中添加补充语句。这个方法非常适合在组件内部进行 API 调用。

虽然技术上 componentDidMount() 方法是在组件渲染后调用的，但将其放在 render 方法之上是一个好主意。这正是我们在 PizzaList 组件中定义它的地方。在 componentDidMount() 中，我们将使用 JavaScript 库 Axios 调用我们的 API。在 React 中调用 API 有两种方式：Axios 或 fetch 方法。两者都做同样的事情——向服务器发送请求。我鼓励你尝试这两种选项，看看哪种更适合你。Fetch 是一个 JavaScript 方法，你不需要安装它。如果你想尝试，我在脚注中有一个 fetch 方法的例子.^(²³) 这里，我将使用 Axios。Axios 语法更简单，而且我们还需要它来处理 React Native 部分。

要开始使用 Axios，我们需要使用 npm 命令安装它。

```
npm install axios
```

安装 Axios 后，我们可以在 pizzavspizza.js 文件中导入它。

```
import axios from 'axios'
```

下一步是在 componentDidMount 中实现我们的第一个 API 调用。为了发送 GET 请求并从我们的数据库获取数据，我们将使用 axios.get 方法。语法很简单，你可以在这里找到所有 HTTP 请求的可用选项：[`www.npmjs.com/package/axios`](https://www.npmjs.com/package/axios)。axios.get 方法将返回一个响应，现在我们只需使用 console.log() 打印这些数据。

```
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



您可以在浏览器中找到来自 API 的传入数据。请确保您的本地服务器正在 localhost:3000 端口上运行。右键单击鼠标应获取包含检查选项的开发者工具菜单（我正在使用 Chrome 浏览器）。选择检查选项，并确保已选择控制台菜单以查看 JavaScript 代码的实际运行情况。可能会有一些警告。现在先忽略它们，寻找 Array (3)。您将在 pizzeriaslist.js:8 行代码旁边找到 Array (3)。点击这个小箭头以展开数组。该数组包含来自我们的 Django 项目（图 4-5）的所有数据，并且结构上看起来像 JSON。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig5_HTML.jpg](img/492392_1_En_4_Fig5_HTML.jpg)

图 4-5

console.log() 打印的数据

好的，API 调用一切顺利，我们可以通过将其添加到状态中来设置 PizzaList 组件的传入数据作为属性值。

在 PizzaList 组件中，初始化状态并定义 pizzeriasData 为一个空数组，如下所示：

```
state = {
pizzeriasData:[]
}
```

定义状态后，我们需要将我们的数据传递给它。用 setState 方法替换 console.log 命令。

```
this.setState({pizzeriasData: response.data})
```

属性 data 将从响应中获取 JSON。最后但同样重要的是，我们需要更改 PizzaList 组件中的 render 方法。我们需要用实际数据替换 render 方法中的 DummyData。

```
this.state.pizzeriasData
```

用状态中的 pizzeriasData 替换占位符数据：

```
render(){
return(
{this.state.pizzeriasData.map(item => {
return {item.pizzeria_name},{item.city}
})
}
)}
```

在这种情况下，item 是一个变量名。"pizzeria_name" 和 "city" 是数据库中的字段名。不要忘记从您的文件中删除 DummyData 导入。最终，您的 pizzeriaslist.js 文件应该看起来像图 4-6 中的那样。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig6_HTML.jpg](img/492392_1_En_4_Fig6_HTML.jpg)

图 4-6

在用 API 替换占位符数据后，pizzeriaslist.js 中的 PizzaList 组件

在我们到达 PizzaDetail 组件之前，让我们简要地看看我们在浏览器中检查数据时收到的警告。黄色的是可以轻松修复的警告。警告“‘logo’已定义但从未使用”可以通过从 App.js 文件中删除以下行来修复：

```
import logo from './logo.svg';
```

我们无论如何都不使用默认图像。红色警告比黄色警告更重要。错误消息“下载错误或资源不是有效的图像”意味着旧的 React 图像再也找不到。我们可以删除此链接，因为我们不再使用它。

```
警告“列表中的每个子项都应该有一个唯一的“key”属性”也值得注意，因为键在 React 中非常重要（图 4-7）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig7_HTML.jpg](img/492392_1_En_4_Fig7_HTML.jpg)

图 4-7
浏览器控制台中的警告消息

React 将虚拟 DOM 与“实际”HTML DOM 进行比较，并更新更改。如果信息已更改，则更新一个小元素比更新包含整个数据集的整个 div 容器要快。在我们的情况下，React 将根据键分别更新每个比萨店，而不是所有比萨店。通过为我们提供正确的对象来更新 React，我们需要直接从数据库中添加一个唯一的静态 id 到 <h3> 标签。如果您仔细查看图 4-5 中我们从 API 收到的每个对象，每个比萨店都以“id”开头。如果您找不到它，请确保您已将“id”字段添加到 Django 项目的序列化器中。这个“id”可以用作 React 应用程序中的键。确切地说，我们应该在 pizerriaslist.js 文件的第 26 行（图 4-6）中添加键，正如警告消息所建议的。

```
render(){
return(
{this.state.pizzeriasData.map(item => {
return {item.pizzeria_name}, {item.city}
})}
)}
```

之后，键警告应该消失，并且每个比萨店记录都应该分配一个带有原始 id 的键。您仍然可能会看到一条黄色警告，即 PizzaDetail 已定义但从未使用。现在这没关系。

详细视图
现在是时候调用详细 API 并设置我们应用程序的详细视图了。在我们到达前端部分之前，我们需要回顾一下 Django 项目中的 serializers.py 文件中的 PizzeriaListSerializer。

Django REST 提供了一种巧妙的方法来构建自定义方法并将它们绑定到序列化器中的 API 数据作为额外的字段。这种机制允许您对对象进行任何操作，并将结果作为对象的属性返回。我们将从一个简单的例子开始，并为我们的 Pizzeria 模型创建一个返回详细视图绝对 URL 的方法。`PizzeriaRetrieveAPIView` 的 URL 有两个部分，一个是根 URL，另一个是对象的 id。尽管您可以将对象的 id 连接到根 URL，但绝对 URL 是首选解决方案。绝对 URL 作为对象的属性出现；永远不会出现任何不匹配。SerializerMethodField 的组合需要两件事：您需要声明字段的名称并定义一个以 get_ 为前缀的字段名称的方法。

在当前情况下，我们需要在 PizzeriaListSerializer 中声明一个绝对 URL 字段，如下所示：

```
absolute_url = serializers.SerializerMethodField()
```

不要忘记将 absolute_url 包含在序列化器本身中作为字段，第 16 行（图 4-8）。然后定义和组合 get_absolute_url 方法：

```
def get_absolute_url(self, obj):
return reverse('pizzeria_detail', args=(obj.pk,))
```

我们的自定义方法将接受一个 obj 参数，它引用 Pizzeria 实例本身，并返回 `PizzeriaRetrieveAPIView` URL 模式。这可以通过在 URL 分派器 urls.py 文件中定义的 `'pizzeria_detail'` 标签的帮助来实现。

最后，我们需要从 Django REST framework 中导入 reverse。

```
from rest_framework.reverse import reverse
```

更新的 `PizzeriaListSerializer` 应该看起来像图 4-8 中的那样。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig8_HTML.jpg](img/492392_1_En_4_Fig8_HTML.jpg)

图 4-8
PizzeriaListSerializer 中的 get_absolute_url 方法



在将自定义字段添加到我们的 `PizzeriaListSerializer` 之后，
我们将在 JSON 数据中看到 `absolute_url`。我们的最终目标是点击列表视图中的比萨店名称来调用 `absolute_url` API。然后，我们将比萨店详情传递给 PizzaDetail 组件。
为了在点击时渲染 PizzaDetail 并调用 absolute_url，我们需要在 pizzeriaslist.js 文件中组合两个新的方法。你可能会问为什么我们需要为这么简单的工作使用两个单独的方法。当然，你可以把所有东西都挤到一个方法里，但更好的做法是让每个方法只负责一个任务，比如获取 API。

我们的 API 调用方法将被命名为 getPizzaDetail，并接受一个 Pizzeria 实例作为参数。使用 Axios get 方法，我们将获取信息并将该数据设置为 PizzaList 组件的属性。

```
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

我希望到目前为止，getPizzaDetail 方法中的所有内容对你来说都很有意义。我们将 Pizzeria 实例传递到 getPizzaDetail 方法中。Item 代表实例，我们可以访问其属性 absolute_url。为了获取比萨店的全部详情，我们调用 axios.get 方法。如果 API 调用成功，那么我们可以将接收到的响应存储为 State 中的“pizzeria”。

下一个方法，showPizzeriaDetails，
将在用户点击特定的比萨店时调用 getPizzaDetail 方法并更改特殊属性 showComponent 为 true。在我们的 State 中，我们最初将其定义为 false。这将确保 PizzaDetail 组件不会提前显示。

```
showPizzeriaDetails(item){
this.getPizzaDetail(item);
this.setState({ showComponent: true });
}
```

由于我们的 State 变得越来越复杂，我们需要使用构造函数方法。构造函数
方法初始化 State 并绑定方法。构造函数方法将在组件挂载之前被调用。

```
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

最后，我们需要在 render() 方法中使用事件处理程序 onClick 调用 showPizzeriaDetails 方法并将点击的对象作为参数传递。我们将 PizzaDetail 组件放入 render() 方法并传递比萨店详情作为 props。条件运算符“？”将确保只有当 showComponent
值更改为 true 时才调用 PizzaDetail。

```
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

在移动到 PizzaDetail 组件之前，你可以将你的代码与 PizzaList 组件（图 4-9）进行比较。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig9_HTML.jpg](img/492392_1_En_4_Fig9_HTML.jpg)

图 4-9
带有在点击时调用 showPizzeriaDetails 方法的选项的 PizzaList 组件

在上一章中，我们已经创建了 pizzeriadetail.js 文件。现在是时候修改 PizzaDetail 组件并渲染通过 PizzeriaDetailSerializer 字段传入的比萨店的所有属性了。
请记住，在目前，我不会为我们的应用外观进行样式设计。同样，在本章中，我们正在学习 React 原则。当开始构建我们的移动应用时，我们将处理外观。现在我想专注于 CRUD 的基本结构。我将添加的唯一样式是将 PizzaDetail 与 PizzaList 组件区分开来。

一开始，我们需要在 render() 方法中将来自 PizzaList 组件的 props 分配给变量 obj。实际上，我们将用实际数据替换旧的占位符 props。

```
const obj = this.props.pizzariaDetail;
```

使用最少的样式，我将在我们的 <div> 容器中添加黄色边框并更改文本颜色为黄色。

```

使用几个 <h4>、<h5> 和 <h6> 标签，我将按照图 4-10 中所示的方式安排来自 obj 的详细信息。旧变量 p 将被 obj 替换。同时，用我们模型的实际属性替换旧名称（图 4-10）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig10_HTML.jpg](img/492392_1_En_4_Fig10_HTML.jpg)

图 4-10
PizzaDetail 组件，数据来自 PizzeriaDetailSerializer，通过 JSX 结构化

如果所有本地服务器都在运行，你可以在浏览器中打开我们的前端部分并测试详情组件，方法是点击列表中的比萨店名称。结果，你应该看到一个带有黄色文本的框，渲染详细信息（图 4-11）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig11_HTML.jpg](img/492392_1_En_4_Fig11_HTML.jpg)

图 4-11
应用的前端视图，渲染详细信息

创建视图
在我看来，CRUD 中的创建部分是最令人兴奋的。我们可以使用 JSX React 表单和 Axios post 方法来实现它。我们将在我们的 pizzerias 文件夹中定义一个新的组件 PizzaForm，在包含所有组件的同一目录下。创建 pizzeriaform.js 文件（图 4-12）。组成表单组件的步骤如下：在表单组件的 render 方法中，定义用户需要填写所有字段的输入，使用 handle 方法捆绑传入的数据并设置 State。然后使用 axios.get 方法调用 PizzeriaCreateAPIView 并发送数据。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig12_HTML.jpg](img/492392_1_En_4_Fig12_HTML.jpg)

图 4-12
为 PizzaForm 组件创建的新的 pizzeriaform.js

在 pizzeriaform.js 中，导入 React 和 Axios。

```
import React, { Component } from "react";
import axios from "axios";
```

我们需要定义 PizzaForm 组件。

```
class PizzaForm extends React.Component {
//Code
}
export default PizzaForm;
```

在我们进入编码部分之前，我想概述在 PizzaForm 组件中需要放置的结构。记住，任何组件都需要一个 render() 方法；这是放置包含所有输入字段的 JSX <Form> 的地方。大多数网络表单都使用提交按钮。在我们的情况下也不例外，我们将将其绑定到我们的表单。

除了提交按钮和输入字段之外，我们还需要设置两个事件处理程序
方法。handleSubmit 方法
将在提交时触发，handleChange 方法在输入时触发。我将从 handleChange() 开始，该函数将在传入数据时触发并接受事件作为参数。此外，handleChange 方法将设置输入的数据为 State。第二个方法，handleSubmit()，将调用 axios.post()
并发送数据。此方法将由表单的内置 onSubmit 处理程序触发。将“handle”设计到方法名称中是 React 中的常规做法。

```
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

我们需要在 render() 方法中定义 pizzeria_name 并将其用作“name”键和值等效。内置的 onChange 事件处理程序将绑定到 handleChange 方法。最佳实践是在 handleSubmit 方法中包含 event.preventDefault()
以防止意外点击。



在构造函数中，我们会定义属性。确保 State 中的属性名称与输入中“name”键的值匹配。此外，我们还需要在构造函数中将自定义方法绑定到组件上。

```
constructor(props) {
super(props);
this.state = {
pizzeria_name: " ",
};
this.handleChange = this.handleChange.bind(this);
this.handleSubmit = this.handleSubmit.bind(this);
}
```

在浏览器中渲染表单后，pizzeria_name 是一个空字符串。这就是我们在构造函数中设置的默认值。一旦我们收到用户的值，我们就会在 handleChange 方法中调用 setState 来重新分配 pizzeria_name 到传入的文本。

```
handleChange(event) {
this.setState({[event.target.name]:event.target.value});
}
```

这种设置可以帮助我们通过“name”和“value”键从输入表单中获取值并分配给正确的属性。event.target.name 给我们提供了将多个输入捆绑在一起的选择。PizzaForm 组件应该导入到 pizzeriaslist.js 中，并添加到 PizzaList 组件中。确保 <PizzaForm/> 会进入 render() 方法返回的 main <div> 容器。

为了测试我们的解决方案，在 handleSubmit 方法中放置 `console.log(this.state.pizzeria_name)` 并在提示中输入任何文本，然后点击提交按钮。借助检查工具，你可以在浏览器控制台中看到相同的文本（图 4-13）。^(²⁴) event.target.name 给我们提供了将多个输入捆绑在一起的选择。PizzaForm 组件应该导入到 pizzeriaslist.js 中并添加到 PizzaList 组件中。确保 <PizzaForm/> 会进入 render() 方法返回的 main <div> 容器。

为了测试我们的解决方案，在 handleSubmit 方法中放置 `console.log(this.state.pizzeria_name)` 并在提示中输入任何文本，然后点击提交按钮。借助检查工具，你可以在浏览器控制台中看到相同的文本（图 4-13）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig13_HTML.jpg](img/492392_1_En_4_Fig13_HTML.jpg)

图 4-13
在浏览器控制台中，你可以看到你在网页提示中输入的相同文本

为了测试我们的解决方案，在 handleSubmit 方法中放置 `console.log(this.state.pizzeria_name)` 并在提示中输入任何文本，然后点击提交按钮。借助检查工具，你可以在浏览器控制台中看到相同的文本（图 4-13）。

```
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

请记住，.post() 方法中的 pizzeria_name 键必须与 PizzeriaDetailSerializer 中的字段名称匹配。确保你的 Django 项目正在运行。我将在提示中输入“我的家乡披萨”并点击提交按钮。如果你也这样做，并在浏览器中重新加载网页，你应该在我们的披萨店列表中看到“我的家乡披萨”（图 4-14）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig14_HTML.jpg](img/492392_1_En_4_Fig14_HTML.jpg)

图 4-14
“我的家乡披萨”已成功写入我们的数据库并在列表视图中渲染

此外，你可以检查我们在控制台中接收并打印的响应。状态是 201，并且“已创建”消息证明我们已经成功将一个新的披萨品牌添加到我们的数据库中（图 4-15）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig15_HTML.jpg](img/492392_1_En_4_Fig15_HTML.jpg)

图 4-15
状态 201 证明了 post 方法的成功执行和新对象的创建

我希望你已经理解了 React 表单背后的概念。我们可以用相同的逻辑将 PizzeriaDetailSerializer 的其余字段添加到我们的 render 方法中。我们不会接受 id 字段，因为它会被自动分配。此外，active 字段默认设置为 True。在这个例子中，我们不会将任何图片附加到表单上。发送图片需要更多的解释。我们将在第 7 章节中详细介绍附加和发送图片的过程。现在，我们只省略这个字段。

```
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
Pizzeria
Address
City
Zip
Website



电话

描述

电子邮件

);
}
```

除了“名称”和“值”键之外，我还将每个`<input>`标签包裹在`<div></div>`标签中，以给我们的表单添加一点结构。在表单上方定义所有输入“名称”键为常量。对于样式，我在提交按钮上添加了白色颜色以提高可见性。我知道目前的样式远非完美，我们将在开始构建移动前端时添加样式。在`render()`方法之后，我们需要将相同的“名称”键输入添加到构造函数中，并将它们定义为空字符串。

```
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

最后，我们需要将所有值传递给`axios.post()`方法作为字典。

```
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

注意

在将值输入到表单字段之前，请确保它们已以正确的格式输入，并且将与我们的 Django 模型中的验证字段匹配。例如，网站值应以“http://”开头，电话号码应为精确的十位数字。我们将在第 7 章中添加到输入字段的验证。

确保您的本地服务器都已启动并运行。作为一个测试，我将输入我们办公室附近在芝加哥的我最喜欢的比萨店名称，Pizano’s（图 4-16）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig16_HTML.jpg](img/492392_1_En_4_Fig16_HTML.jpg)

图 4-16 在表单中输入信息

如果所有信息都正确输入，并且您在`pizzeriaform.js`中没有错误，您需要刷新浏览器并单击新创建的 Pizano’s 记录，Web 应用程序将渲染该联合体的所有详细信息（图 4-17）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig17_HTML.jpg](img/492392_1_En_4_Fig17_HTML.jpg)

图 4-17 组件 PizzaDetail 渲染了点击记录的详细信息

更新视图

一般来说，更新与创建方法非常相似，使用 PATCH 请求完成。您可能会问，我们为什么不使用 PUT 方法？答案是 PUT 替换整个对象，而 PATCH 应用部分更改。遵循 REST 架构风格，我们将在 Django 项目的`serializers.py`中添加自定义序列化器字段`update`，并将其定义为`SerializerMethodField()`。逻辑非常简单；每次我们需要向我们的比萨店实例添加方法时，我们将使用`SerializerMethodField()`。我们已经在本章中详细介绍了在详细视图中创建方法字段的步骤。这次，我将只向您展示包含更新字段的`PizzeriaDetailSerializer`（图 4-18）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig18_HTML.jpg](img/492392_1_En_4_Fig18_HTML.jpg)

图 4-18 包含 SerializerMethodField 更新字段的 PizzeriaDetailSerializer

如图 4-18 所示，逻辑很简单；我们定义字段，将字段“更新”包含在字段列表中，并在字段名称之前创建一个不可变的前缀`get`。只有这一次，我们包含`urls.py`文件中的“pizza_update”标签。反向方法将根据此标签获取更新视图的 URL 模式。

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

“updatePizzeriaDetails”是一个简单的方法，它会在点击时将`showComponent`从 False 切换到 True。此外，我们还需要在`PizzaDetail`的`render`方法中添加`PizzaUpdate`组件。

```
{this.state.showComponent ?  : null}
```

请注意，我们将一个对象作为 props 传递给`PizzaUpdate`组件。我们的`PizzaUpdate`组件将接受要更新的比萨店实例。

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

图 4-19 组件 PizzaDetail 在点击时将显示 PizzaUpdate 组件

最后，是时候创建`pizzeriaupdate.js`文件并构建`PizzaUpdate`组件了。在您创建`pizzeriaupdate.js`并声明`PizzaUpdate`组件之后，将它们导入到`pizzeriadetail.js`文件顶部。`PizzaUpdate`的大部分内容将类似于`PizzaForm`组件。由于逻辑相同，我不想浪费您的时间，我们只将重点放在“描述”字段上。在这里，我们将使用描述字段作为可更新字段的示例。如果您想使序列化器中的所有字段都可更新，只需按照我们即将为“描述”字段执行的相同步骤即可。一般来说，过程将是为每个字段创建一个输入，并使用`axios.patch()`方法发送传入的数据——这正是我们现在将使用“描述”字段执行的操作。

我将复制`PizzaForm`组件到我的`pizzaupdate.js`并稍作修改。首先，我将`obj_to_update`设置为要更改的`State`中的对象，并将从`PizzaDetail`传递的属性作为值分配。请注意，React State 是不可变的，并且如果属性更改，则不会更改。在构造函数中从属性初始化状态很棘手。如果您计划稍后更改您的属性，则不应在状态中初始化它们。但是，有一些例外。我们不会在`PizzaUpdate`组件的任何时间更改我们的属性；因此，我们可以将它们设置在状态中。此外，我将“value”初始化为实际要更新的数据的键。最初，它将在描述字段中渲染旧数据，用户可以使用新信息进行修改。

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



我们的 handleSubmit 函数将调用 axios.patch()方法。
PATCH 方法类似于 POST，需要一个 URL 和我们要发送的数据。我们将把更新 URL 与域名或 IP 地址连接起来，并将数据作为从状态中获取的值发送。在以下示例中，“description”是我们试图更新的模型字段，而 this.state.value 代表我们从用户那里捕获的信息。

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

render()方法与我们在 PizzaForm 组件中做的是相当相似的；我们移除了除了“description”之外的所有字段。我们也不需要“name”键，因为只有一个“description”值。我添加了最基本的一些样式，文本和边框为红色，以便使该元素在页面上可见。

```
render() {
const { value } = this.state;
return (
Updating
);
}
```

PizzaUpdate 组件的最终拼图应该看起来像图 4-22 中的那样。我们可以测试它，看看 PATCH 请求的实际效果。确保你的两个服务器都处于运行状态。我将选择 Pizano 的，在详细视图下，我会点击更新按钮。之后，我们应该能够看到更新组件和包含我们计划更新的描述信息的表单字段（图 4-20）。在描述字段中，我将“Pizza and Pasta”改为“Great Place！”

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig20_HTML.jpg](img/492392_1_En_4_Fig20_HTML.jpg)

图 4-20 使用新记录更新比萨店的描述字段

在我们点击提交按钮并刷新页面后，我们的 Pizano 详细视图应该有一个新的描述（图 4-21）。请记住，我们在这里学习 React 的基础知识并练习 API 调用；稍后，在移动版本中，我们将花更多的时间在样式上。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig22_HTML.jpg](img/492392_1_En_4_Fig22_HTML.jpg)

图 4-22 组件 PizzaUpdate

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig21_HTML.jpg](img/492392_1_En_4_Fig21_HTML.jpg)

图 4-21 更新记录

删除视图
Delete 是最简单的方法，如果你已经走到这一步，你应该已经理解了如何实现它。我们需要添加“Delete”按钮，并在点击时调用一个方法，该方法将向我们的服务器发送 DELETE 请求。

我们将从 Serializers 中的自定义方法字段开始。在 serializers.py 文件中，PizzeriaDetailSerializer 是添加删除字段的正确位置。我们将将其定义为 SerializerMethodField()。紧接着，我们应该将“delete”字段添加到字段列表中，并构建一个以该字段命名的带有强制后缀 get 的方法。reverse()函数将通过查找指向标签‘pizzeria_delete’的正确 API 来生成 URL（图 4-23）。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig23_HTML.jpg](img/492392_1_En_4_Fig23_HTML.jpg)

图 4-23 在 serializers.py 文件中的 PizzeriaDetailSerializer 中添加了删除字段

让我们回到我们的前端项目 front_pizzavspizza。让我们将删除函数放入 PizzaDetail 组件中。我们将遵循与 Create 和 Update 组件相同的步骤。我会复制我的“update”按钮元素，并将其重命名为“delete”。此外，onClick 处理程序将调用 deletePizzeria 方法，并传递一个具有“delete”属性的对象。

```
 this.deletePizzeria(obj.delete)}>
Delete

```

可能看起来有点奇怪，我们正在使用一个尚未定义的方法，但我们之前已经走过这条路，并且清楚地理解了它应该如何设计。

不要忘记在构造函数中将`deletePizzeria`方法绑定到 PizzaDetail 组件。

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

我们的 deletePizzeria 方法将包含 Axios delete()方法。确保你在 pizzeriadetail.js 页面的顶部导入 Axios 库。像这样， import axios from “axios”。 语法与我们迄今为止所做的是非常相似的。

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

我们现在可以测试我们的删除功能了。我的目标是“My Hometown Pizza”记录。通过在详细视图中点击删除按钮，我将删除该记录。永久删除。在控制台中，你应该能够看到状态为 204 的响应消息被触发，这是 axios.delete()成功运行的证明（图 4-24）。在刷新我们的浏览器后，你将再也找不到“My Hometown Pizza”记录。

![../images/492392_1_En_4_Chapter/492392_1_En_4_Fig24_HTML.jpg](img/492392_1_En_4_Fig24_HTML.jpg)

图 4-24 成功删除请求后状态为 204 的响应消息

请不要太关注我的记录的顺序。我在测试我的代码时添加和删除了一些记录。我的建议是始终运行你的代码，并使用 console.log()来测试程序中的每个步骤。不要等到你完成整个项目。

我们还可以做一件事来使我们的代码更干净、更灵活。在所有 API 调用中，我们使用了`http://127.0.0.1:8000`前缀。当你将你的项目部署到服务器上时，你的 IP 会改变。你也可能想使用域名。我们的 URL 的开头可以设置为环境变量。环境变量非常方便。定义变量，它们将在你的应用程序中的任何地方通过全局进程可用。根据你的生产周期，你可以有几个环境文件，其中你可以定义不同的全局变量集，并使用它们来处理不同的开发阶段。请不要将 React 环境变量文件与 Django 项目中的虚拟环境混淆。在 React 中，.env 文件更像是一个设置角色，你可以定义 API、密钥和其他与项目相关的变量。

我们将在我们的主要 React 项目文件夹 front_pizzavspizza 中创建.env 文件。在.env 文件中，我们将定义 REACT_APP_URL。REACT_APP_URL = “`http://127.0.0.1:8000`”

在我们将我们的 URL 的第一部分移动到.env 文件后，我们就可以在任何前端 Web 应用程序中访问它。要将 REACT_APP_URL 投入实际应用，我们需要将所有 Axios 方法中的`http://127.0.0.1:8000`替换为

```
process.env.REACT_APP_URL
```

我们的 PizzaList 组件在 pizzeriaslist.js 文件中包含两个 Axios get 方法，在 componentDidMount()和 getPizzaDetail()中。在第一个实例中，我们需要将`process.env.REACT_APP_URL`变量传递给 get 方法，如下所示：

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

getPizzaDetail()中的详细 URL 包含一个对象 ID，并使用 concat()方法。环境变量`process.env.REACT_APP_URL,`可以通过绝对 _url 属性附加到正确的比萨店实例。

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



按照相同的逻辑，您可以将本地服务器 IP `http://127.0.0.1:8000` 替换为 PizzaDetail、PizzaForm 和 PizzaUpdate 组件中的 `process.env.REACT_APP_URL` 环境变量。完成后，重新启动您的服务器并刷新浏览器。您的 Web 应用应该像之前一样运行。

在我们结束本章内容之前，有一些想法。本章的主要目的是向您展示如何使用 React 进行 CRUD 操作并练习组件组合。正如我之前提到的，React Native 是 React 的移动版本，了解其根源和一些实际知识是个不错的选择。如果我们目标是构建桌面版本，我们可以继续使用 React 并添加其他酷炫的功能。我希望现在您对组件、状态和属性有了很好的理解。在下一章中，我们将借助 React Native 将我们的应用程序迁移到移动平台。我们将使用 iPhone 和 Android 的原生元素，构建由 Python Django 驱动的现代移动应用程序的所有功能。

脚注

5. React Native 简介

在我们使用 React 组装应用程序之后，现在是熟悉 React Native 的好时机。在本章中，我们将为 iOS 和 Android 移动平台设置通用环境，并讨论不同的模拟和测试选项。我们将了解 React Native，并看看它是如何与原生移动元素交互的。在本章结束时，我们将拥有我们移动应用程序的核心结构。

设置开发环境
在进入编码部分之前，我们需要选择两种方法之一来启动我们的移动项目。第一种是 React Native CLI（命令行界面），它包含所有 React Native 代码，并将创建具有为 iOS 和 Android 组件设置专用文件夹的项目结构。如果您是一位经验丰富的移动开发者，并且熟悉 Xcode 和 Android Studio，那么 React Native CLI 是您的最佳选择。第二种选项，Expo CLI，更适合初学者和希望快速移动、减少细节时间的人。不要误会，Expo CLI 框架也使用原生组件。Expo CLI 具有许多优点，并且更容易使用。借助 Expo CLI，我们将创建一个出色的移动应用程序。Expo CLI 是一组围绕 React Native 构建的工具，可以帮助您更快地开发应用程序。²⁵ 在第 8 章中，Expo CLI 将编译我们的代码，并为 App store 和 Google Play 构建独立的应用程序。如果没有 Expo CLI，这个过程可能对初学者来说过于复杂。在任何开发过程中，如果您想切换到原生组件，这也是可能的。在任何时候，您都可以从 Expo CLI 切换到 React Native CLI。

要开始使用 Expo CLI，我们需要使用 npm 和变量 `-g` 安装它。

```
npm install -g expo-cli
```

在成功安装 Expo CLI 后，我们可以创建一个新的 React Native 项目，并将其命名为 pizzavspizza_app。这将是我们移动应用程序的主目录。

```
expo init pizzavspizza_app
```

运行 init 命令后，您应该看到菜单，其中包含两个主要选项，即 Managed workflow 和 Bare workflow（图 5-1）。主要区别在于，在 Managed workflow 模板中，我们不允许直接与原生组件工作。这对于没有经验的移动开发者来说完全可以接受。我们仍然可以通过 React Native 组件使用原生组件。另一方面，Bare workflow 需要更多的努力和对 iOS 和 Android 原生功能的了解。TypeScript，一种微软编程语言，对我们来说不起作用，因为在这本书中，我们使用 JavaScript。

出于所有这些原因，对于我们来说，最佳选择是 Managed workflow 中的空白模板。点击 `blank` 并等待初始化的其余部分。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig1_HTML.jpg](img/492392_1_En_5_Fig1_HTML.jpg)

图 5-1 初始化 pizzavspizza_app 项目时的中间步骤；我们选择空白模板

之后，您应该看到邀请您更改目录到 pizzavspizza_app 以及在多种移动平台上启动应用程序的命令列表（图 5-2）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig2_HTML.jpg](img/492392_1_En_5_Fig2_HTML.jpg)

图 5-2 在不同平台上运行应用程序的命令列表

使用建议的 cd pizzavspizza_app 命令，进入我们的主目录。在 pizzavspizza_app 文件夹中，我们可以看到 React Native 项目结构（图 5-3）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig3_HTML.jpg](img/492392_1_En_5_Fig3_HTML.jpg)

图 5-3 React Native 项目结构

大多数文件夹对我们来说都很熟悉。我们在本书的第 3 章中讨论了它们。有几个我们之前没有见过的：assets 和 .expo-shared。.expo-shared 文件夹包含 assets.json 文件。.expo-shared 的目的是共享文件，而 assets.json 将跟踪资产状态并确保图像不会被压缩超过一次。资产目录是一个存储所有静态文件的地方。

要启动我们的 React Native 项目，您可以运行 start 命令。

```
npm start
```

npm start 命令将在浏览器上运行的开发服务器 localhost:19002 上启动 Metro Bundler。如果您的案例在 19003 或其他端口上运行，请不要担心。Metro 是一个 JavaScript 打包器。每次运行它时，Expo Metro 都会将许多 JavaScript 文件编译成一个单一的文件。此外，Metro 还将图像和其他静态文件转换为对象。快速文件更新是 Metro Bundler 的主要优势。我们的下一步是设置 iOS 模拟器和 Android 模拟器，并将它们连接到 Metro Bundler。

iOS 模拟器
在开发模式下测试您的 iPhone 应用程序有两种选择。第一种是安装 Xcode 并模拟当前流通的任何 iPhone 型号。另一种选择是在实际的 iPhone 上运行您的应用程序。Expo Client 允许您在不经过 App store 或 Google Play 的所有程序的情况下，在真实的 iPhone 或 Android 手机上运行您的应用程序，以查看您的应用程序的实际运行情况。我们将在本章的后面尝试这个选项。
要启动 iPhone 模拟器，请确保您已在 Mac 上安装了 Xcode。如果您还没有安装，请前往 Mac App store 并搜索 Xcode。在这本书中，我使用的是 macOS Catalina 10.15.5 上的 Xcode 11.5。

立即启动 Xcode 后，您将看到初始菜单。您可以关闭它，因为我们不打算在 Xcode 中编写任何代码，也不需要我们创建新项目。直接转到 Xcode 菜单中的 **Preferences**，然后导航到 **Locations**，确保 **Command Line Tools** 反映您的 Xcode 版本。在我的情况下，它是 Xcode 11.5（图 5-4）。如果 **Command Line Tools** 为空，请点击它并选择您正在使用的正确版本的 Xcode。完成 Command Line Tools 后，关闭 **Preferences** 菜单**。**

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig4_HTML.jpg](img/492392_1_En_5_Fig4_HTML.jpg)

图 5-4 Preferences ➤ Locations ➤ Command Line Tools：Xcode 11.5

返回 **Xcode** 菜单并选择 **Open Developer Tool**；您应该看到带有 **Simulator** 选项的菜单。点击 **Simulator**，它将启动交互式的 iPhone 模拟器（图 5-5）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig5_HTML.jpg](img/492392_1_En_5_Fig5_HTML.jpg)

图 5-5 iPhone 模拟器



在这本书中，我将使用 iPhone 11 型号，但你可以选择你喜欢的任何 iPhone 型号。要尝试其他 iPhone 型号，请转到模拟器窗口中的**文件**菜单，然后点击**打开设备**，并选择带有所有当前 iPhone 型号的**iOS**菜单。

虽然你可以同时运行两个 iPhone 模拟器，但这并不是一个好主意，因为它们可能会冲突。

让我们回到运行 Metro Bundler，并选择**在 iOS 模拟器上运行**选项（图 5-6）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig6_HTML.jpg](img/492392_1_En_5_Fig6_HTML.jpg)

图 5-6
在浏览器中运行的 Metro Bundler 中选择**在 iOS 模拟器上运行**选项

连接好 Metro Bundler 后，你的 iPhone 模拟器会请求连接到 Expo 的权限，然后会显示一个友好的消息“你好，朋友！”。请点击“明白了”按钮。在空白画布上，你应该会看到“打开 App.js 开始工作！”的消息。根据这条消息，我们可以在我们的 React Native pizzavspizza_app 中打开 App.js，并将这个初始消息替换为“Pizza vs. Pizza App”（图 5-7）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig7_HTML.jpg](img/492392_1_En_5_Fig7_HTML.jpg)

图 5-7
在 App.js React Native pizzavspizza_app 项目中打开 App 组件

一旦你将更改保存到 App.js，你的 iPhone 模拟器应该会渲染新的消息“Pizza vs. Pizza App”（图 5-8）。我们的 iOS 模拟器已经成功设置，现在我们可以开始使用 Android 模拟器了。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig8_HTML.jpg](img/492392_1_En_5_Fig8_HTML.jpg)

图 5-8
在 App.js 中进行了更改后，iPhone 模拟器显示的新消息

Android 模拟器
如果你没有 Android 设备，你可以在模拟器上安装和运行你的应用。我们的第一步是下载和安装 Android Studio；你可以在以下链接找到它：[`https://developer.android.com/studio`](https://developer.android.com/studio)。

安装过程相当简单；你只需要选择**标准**设置。请记住，我们不会在 Android Studio 中编写任何代码。我们只会使用模拟器功能。

Android Studio 工具的整个设置过程在 Expo 文档中解释得非常详细：[`https://docs.expo.io/workflow/android-studio-emulator/`](https://docs.expo.io/workflow/android-studio-emulator/)。

我肯定会推荐你访问这个页面，因为随着 Expo 和 Android Studio 新版本的更新，一些小细节可能会有所变化。

要将虚拟 Android 设备连接到 Expo，请在你的电脑上启动 Android Studio。在初始菜单的底部，寻找带有齿轮图标的**配置**。当你点击**配置**时，选择第一个选项**AVD 管理器**。**Android 虚拟设备管理器**窗口将弹出；在那里，你点击**创建****虚拟设备**按钮，并选择你想要用作虚拟平台的 Android 手机。我将使用 Pixel 3a，因为它在我写这本书的时候是一个流行的型号，并且它在 Google Play 商店中（图 5-9）。请记住，当你得到这本书的时候，市场上可能会有更多版本的 Pixel 和 Nexus 手机。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig9_HTML.jpg](img/492392_1_En_5_Fig9_HTML.jpg)

图 5-9
**创建虚拟设备**按钮将带你到**选择硬件**选项

在你确定硬件后，继续点击下一个按钮，并下载你希望在 Android 模拟器上运行的系统。我将选择 R，它是目前 Android 系统的最新版本（图 5-10）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig10_HTML.jpg](img/492392_1_En_5_Fig10_HTML.jpg)



图 5-10
下一步是选择一个系统用于您的虚拟安卓手机

在**安卓虚拟设备**窗口中点击下一步按钮后，您将能够确认您的选择。如果一切看起来都正常，并且您对虚拟设备的建议名称感到满意，请点击完成按钮（图 5-11）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig11_HTML.jpg](img/492392_1_En_5_Fig11_HTML.jpg)

图 5-11
验证硬件和系统的选择

随后，您将进入**安卓虚拟设备管理器**窗口，该窗口将列出您所有的虚拟平台（图 5-12）。在那里，在**操作**中，您将看到**播放**按钮以启动您的设备；点击它。顺便说一句，如果您点击带有齿轮图标的**配置**，您始终可以回到 AVD 管理器窗口并更改安卓模拟器的设置。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig12_HTML.jpg](img/492392_1_En_5_Fig12_HTML.jpg)

图 5-12
安卓虚拟设备管理器

通过按下播放按钮启动模拟器；这将启动运行在安卓系统上的虚拟设备。

最后一步是回到**Metro Bundler**并点击**在安卓设备/模拟器上运行**。一开始，您的虚拟安卓手机可能会请求权限，“允许在其他应用上绘图”，或者显示一个空屏幕。安卓模拟器需要一些时间来安装 Expo 并上传项目。如果花费时间过长且没有任何动静，您需要回到**Metro Bundler**并再次点击**在安卓设备/模拟器上运行****。**之后，您应该看到熟悉的 Expo 问候语“你好，朋友！”按下“明白了”按钮，屏幕中间应该会出现“Pizza vs. Pizza”文本（图 5-13）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig13_HTML.jpg](img/492392_1_En_5_Fig13_HTML.jpg)

图 5-13
React Native 项目正在安卓模拟器和 iPhone 模拟器上运行

安卓工作室自带 ADB（安卓调试桥）。要使用此功能，Mac 用户需要在 bash_profile 文件中将 Android SDK 位置添加到 PATH 中。您可以在同一 Expo 页面的“如何找到 Android SDK 位置”部分找到如何操作的说明，网址为[`https://docs.expo.io/workflow/android-studio-emulator/`](https://docs.expo.io/workflow/android-studio-emulator/)。这是一个可选功能，本书中我不会使用它。

在物理设备上运行您的项目

在开发过程的某个阶段，您可能想看到您的应用在实际手机上的运行情况。Expo 提供了一个机会，让您可以在不将项目部署到 App Store 或 Google Play 的情况下尝试您的应用。

要使用此选项，请确保您的 iPhone 或 Android 设备与您的电脑处于同一 Wi-Fi 网络中。您需要从 Apple App Store 或 Google Play 下载 Expo 客户端应用（图 5-14）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig14_HTML.jpg](img/492392_1_En_5_Fig14_HTML.jpg)

图 5-14
Expo 客户端在 Apple App Store

要将您的 Expo 客户端与 Metro Bundler 连接，打开智能手机上的相机，指向 Metro Bundler 底部的 QR 码（图 5-15）。您的设备将检测到 QR 码，并提示您打开 Expo 客户端应用。当 Expo 客户端打开时，您应该看到熟悉的问候语“你好，朋友！”然后是您的项目。如果由于某些原因 Expo 客户端无法打开项目并要求您重试，请确保您连接到同一无线网络并重新启动手机。如果您稍后想运行另一个应用，可能需要再次重新启动手机，并给 Expo 客户端一分钟左右的时间从开发服务器下载 JavaScript 代码。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig15_HTML.jpg](img/492392_1_En_5_Fig15_HTML.jpg)

图 5-15
将 Expo 客户端与 Metro Bundler 连接




![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig15_HTML.jpg](img/492392_1_En_5_Fig15_HTML.jpg)

图 5-15
连接 Expo 客户端应用与本地服务器的二维码

将您的项目发布到互联网
Expo 为我们提供了
一个额外的选项，以便在真实环境中测试您的项目。我们可以在
Expo 服务器上发布我们的项目，并将网络地址与他人分享。在 Expo 服务器上发布项目不是您应用分发的选项，而是一个酷炫的功能，可以与同一应用的开发团队共享项目。此外，如果您正在制作一个演示或概念验证，并希望向潜在投资者展示您的杀手级应用，这个发布选项将给他们一个在智能手机上尝试的机会。请记住，要查看您的项目，他们需要从智能手机上的 App Store 或 Google Play 下载 Expo 客户端应用。

要在线运行我们的项目，您需要在 Metro Bundler 的左侧找到**发布或重新发布项目…**按钮并点击它。您应该会看到一个表单，我们可以在这里指定我们应用的名称和 URL 路径。这些信息默认来自我们的 React Native 项目的 app.json 文件，但您始终可以在发布表单中更改它们。我将使用 pizzavspizza 名称和相同的 URL 路径，并添加一个简短的描述（图 5-16）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig16_HTML.jpg](img/492392_1_En_5_Fig16_HTML.jpg)

图 5-16
将项目发布到互联网的表单

发布您的项目到 Expo 的最后一步是注册。在您点击**发布项目**按钮后，切换到您的终端，在那里 Expo 正在请求身份验证（图 5-17）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig17_HTML.jpg](img/492392_1_En_5_Fig17_HTML.jpg)

图 5-17
在发布项目之前您需要登录

使用箭头键，选择**创建新的 Expo 账户**并注册。您的用户名将用作项目 URL 的一部分。如果一切顺利，您应该会看到一个绿色的消息，其中包含指向您项目的新的 HTTP 地址。在我的情况下，它是 [`expo.io/@programwithus/pizzavspizza`](https://expo.io/%2540programwithus/pizzavspizza)。

在您的浏览器中打开此地址，您将看到一个您可以与您的团队成员和潜在投资者分享的另一个二维码（图 5-18）。只需将您的相机对准此二维码，它就会提供在 Expo 客户端中打开应用的机会。如果出现问题，并且您的 Expo 客户端中的应用没有反映您最近所做的更改，请关闭并重新启动 Expo 客户端应用或重启您的手机。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig18_HTML.jpg](img/492392_1_En_5_Fig18_HTML.jpg)

图 5-18
您可以在 expo.io/@your-user-name/project-name 找到您已发布的项目

React Native 的核心组件
React Native 和 React 在概念上相似。React Native 带有内置的核心组件，它们映射到原生 iOS 和 Android 元素.^(²⁶) 在这本书中不可能介绍所有这些组件。您可以在官方文档中找到用于您的移动项目的组件及其解释：[`reactnative.dev/docs/components-and-apis`](https://reactnative.dev/docs/components-and-apis)。在本章中，我想介绍一些基本组件。在下一章中，我们将介绍更多组件，并使用它们进行 CRUD 操作。

视图组件
让我们回到 pizzavspizza_app 目录中的 React Native 项目的 App.js 文件，并仔细看看我们的主要组件 app。

在文件顶部，我们导入 React，因为它是 React Native 项目的核心。在下一行，我们导入 React Native 的内置组件；它们在花括号中传递。

```
import React from "react";
import { StyleSheet, Text, View } from "react-native";
```

如果您计划将组件作为类来编写，您需要导入花括号中传递的 `{Component}`，就像我们在前面的章节中所做的那样。以花括号传递导入的组件是一种高效的方法，用于导入我们想要在文件中使用的元素。您不想导入整个库；这对内存来说太昂贵了。我们将默认组件 `StyleSheet, Text, View` 添加一个，即 `Image` 组件。

```
import { StyleSheet, Text, View, Image } from "react-native";
```

在 App.js 中可以看到的第一个核心组件是 <View>。`View` 是一个容器，非常类似于 HTML 中的 `<div>`。实际上，文档说明，如果将 React Native 项目在浏览器中运行，`<view>` 映射到 `<view>` ^(²⁷)。同时，`<View>` 映射到 Android 的 `<ViewGroup>` 和 iOS 的 `<UIView>` 组件。根据 React Native 文档，`<View>` 是“最基础的组件”^(²⁸)，可以与其他 `<View>` 组件嵌套。

StyleSheet 组件
您已经注意到我们的 App.js 文件中的 View 组件使用了 props `styles`。
样式在文件的底部定义为 StyleSheet 对象。
StyleSheet 类似于 CSS，使用类似的属性进行样式化，但这些是 JavaScript。StyleSheet.create() 的主要目的是验证属性，例如“backgroundColor”，并确保您不会使用 CSS “background-color”。请记住，我们使用 JSX 而不是 HTML，不能使用 CSS。方法 create() 生成一个 JavaScript 对象，我们可以将整个对象或单独的属性传递给 JSX 组件。

人们经常会在 JSX 标签中直接使用 style 属性

```
style={{backgroundColor: "#fff" }}
```

虽然这是可能的，但如果拼写错误或使用了错误的属性名称，则可能会出现样式未应用的情况。此外，将样式设置在 JSX 之外可以使代码更加清晰。有时，当 StyleSheet 有很多特性时，经验丰富的开发者会将它们移动到单独的文件中。React Native 文档列出了 StyleSheet 的所有可用属性；您可以在这里查找它们：[`reactnative.dev/docs/view-style-props`](https://reactnative.dev/docs/view-style-props) 。

文本组件
Text 是 React Native 中的另一个基本组件。它与 HTML 中的 `<p>` 标签相对应。
Text 可以嵌套在 `<Text>` 或 `<View>` 中。

目前，`<Text> Pizza vs. Pizza App</Text>` 在模拟器上渲染得非常小。我们可以使用样式属性更改字体样式、大小和颜色。在我们的 App.js 中，我将添加一个 `baseText` 属性并指定字体颜色、大小和样式。

```
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: "#fff",
alignItems: "center",
justifyContent: "center",
},
baseText: {
color: "navy",
fontSize: 30,
fontStyle: "italic",
},
})
```

要将这些更改应用到“Pizza vs. Pizza”，我们需要将样式对象作为 props 传递给 `<Text>` 组件。

```
Pizza vs. Pizza App
```

您可以看到，一旦您将文件中的更改保存，模拟器就会立即更新（图 5-19）。

处理 `<Text>` 组件的另一种方法是在函数中定义一个变量并将其传递到花括号中。例如，我们可以在 App 函数中定义一个常量 mytext，其字符串为“by ProgramWithUs”，并在现有文本下方用 `<Text>` 标签包裹 {mytext}。 例如，const mytext = “by ProgramWithUs”。我们将使用颜色使此文本更加醒目，并将其作为 props 添加到 `<Text>` 组件。

```
{mytext}
```

现在将 `newText` 添加到 `styles` 对象中，并定义颜色为红色。

```
newText:{
color: "red",
}
```



在接下来的步骤中，我们的模拟器将渲染两行文本（见图 5-19）。为了在书中节省空间，我将展示 iPhone 或 Pixel 手机屏幕，以展示我们实现的新功能。随着你的跟随，iOS 模拟器和 Android 模拟器应该会有相同的结果。

你可以看到到目前为止，一切都很合乎逻辑。如果你想给一个组件添加自定义样式，你需要在`Styles`中定义一个属性，并将其直接作为 props 传递给该组件。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig19_HTML.jpg](img/492392_1_En_5_Fig19_HTML.jpg)

图 5-19
App.js 文件的更新版本和 iOS 模拟器

图像组件
`Image`组件可以从不同的来源获取并渲染图像：静态资源、相册和网页.^(²⁹)我们的 Django 模型有一个图像字段，用于提供 URL，我们将大量使用`Image`组件。在我们从模型中检索所有记录的部分之前，我们可以通过添加我们在前几章中使用的图像来学习语法。

让我们在 App.js 文件中，在 Text 组件上方添加`<Image/>`标签。在我们继续之前，请确保在 App.js 文件的第二行导入了 React Native 的`Image`组件。这个 React Native 组件的结构类似于 HTML 标签`<img/>`。我们需要在标签内提供文件的来源。如果文件来自网络，我们需要包含`uri`键，并将其作为对象传递给`source`，并且需要额外的花括号。请注意，当你使用非静态资源的照片时，`Image`组件需要精确的图片尺寸。我们将在`styles`对象中添加`pizzaImage`属性，并为我们的披萨图像添加高度和宽度，为披萨图像设置 200 个点的宽度和高度。确保你将`Image`组件添加到从"react-native"导入的组件列表中。

```
在 StyleSheet 中定义 pizzaImage，宽度和高度为 200 点。

pizzaImage: {
width: 200,
height: 200,
},
```

在我们将`Image`组件添加到 App 函数并保存后，我们的模拟器应该会渲染披萨图像（见图 5-20）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig20_HTML.jpg](img/492392_1_En_5_Fig20_HTML.jpg)

图 5-20
将 Image 组件添加到 App.js 文件并在 Android 模拟器上渲染

我们已经对基本的 React Native 组件进行了一些实验；现在是时候看看导航了。

React Navigation

正如我们之前讨论的，一个应用程序应该是用户友好的，并且易于使用。导航对任何移动应用程序都是必不可少的。React Navigation 是一个非常流行的平台，用于构建翻页模式以浏览屏幕。它不是默认的，我们需要安装它并将依赖项添加到 Expo 中。如果你的 Metro Bundler 仍在运行，请使用 Ctrl+C 命令停止它。使用 npm 管理器安装 React Navigation 和其他导航功能的库：

```
npm install @react-navigation/native
npm install @react-navigation/stack
npm install @react-navigation/bottom-tabs
npm install @react-navigation/drawer
```

安装成功后，我们需要将它们添加到 Expo：

```
expo install react-native-gesture-handler
expo install react-native-reanimated
expo install react-native-screens
expo install react-native-safe-area-context
expo install @react-native-community/masked-view
```

一如既往，关注文档的更新总是一个好主意：[`https://reactnavigation.org`](https://reactnavigation.org)。
在这里，我将向你展示如何创建侧边菜单（抽屉）和底部标签按钮。我们的目标是链接我们应用程序的所有屏幕。

首先，我们需要向我们的 React Native 项目添加更多屏幕。在我们的主目录`pizzavspizza_app`中，我们需要创建一个名为`src`的新文件夹，我们将在这里保存所有代码。在`src`文件夹中，我们将创建一个名为`screens`的目录，并在其中创建一个名为`components`的文件夹来存放我们的自定义组件。在`components`文件夹中，我们需要两个 JavaScript 文件——`detail_view.js`和`list_view.js`——如图 5-21 所示。如果你使用 Mac，`mkdir`命令可以帮助你创建`src`、`screens`和`components`目录。`detail_view.js`和`list_view.js`文件可以使用熟悉的`touch`命令启动。对于 Windows，使用`mkdir`和`echo`。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig21_HTML.jpg](img/492392_1_En_5_Fig21_HTML.jpg)

图 5-21
用于我们的代码的新文件夹 src

在`list_view.js`文件中，我们将定义我们的`ListView`组件。在下一章中，这个组件将负责从 API 检索并渲染所有我们的比萨店记录。

自定义组件的编译过程与我们在 React 中做的类似。首先，你需要从 React Native 导入 React 和基本组件。这次，我们将把`Button`组件添加到我们的导入列表中。

```
import React, { Component } from "react";
import { StyleSheet, View, Text, Button } from "react-native";
```

组件本身的结构看起来与我们在之前做过的任何其他 React 组件都一样。在我们的`View`标签中，我们放置了带有占位符“List View”的`Text`标签，并放置了带有“List Item, Click for Details”的`Button`标签，点击后会带我们到`DetailView`组件，如下所示：

```
class ListView extends Component {
render() {
return (
List View
);
}
}
export default ListView;
```

我们现在为我们的`View`和`Text`标签添加一些样式。使用`StyleSheet`组件，我们创建对象样式并定义中心和对齐方式如下：

```
const styles = StyleSheet.create({
center: {
flex: 1,
justifyContent: "center",
alignItems: "center",
},
title: {
fontSize: 36,
marginBottom: 16,
},
});
```

整个`list_view.js`文件应该如图 5-22 所示。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig22_HTML.jpg](img/492392_1_En_5_Fig22_HTML.jpg)

图 5-22
在 list_view.js 文件中的 ListView 组件，React Native 项目

下一步是将`ListView`导入到`App.js`文件中，并将其包含在我们的`return`函数中。

```
import ListView from "./src/screens/components/list_view";
```

`<ListView />`标签应放置在`App`组件的`return`函数中，位于我们的`Text`组件下方。

```
export default function App() {
const mytext = "by ProgramWithUs";
return (
Pizza vs. Pizza App
{mytext}
);
}
```

当我们保存这些更改时，我们可以看到原始的披萨图像在 iPhone 的缺口上方（见图 5-23）。如果由于某种原因你的模拟器没有更新并且没有给出任何错误消息，只需重新启动并从 Metro Bundler 重新运行你的模拟器。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig23_HTML.jpg](img/492392_1_En_5_Fig23_HTML.jpg)

图 5-23
添加 ListView 组件到主页后，图像移动到 iPhone 的缺口上方

这看起来并不美观，React Native 有一个很好的解决方案来确保一切都会保持在安全边界内。有一个`SafeAreaView`组件。根据设备，它会为我们创建安全填充。

在 App.js 中，我们需要在导入和 JSX 标签中将`View`组件替换为`SafeAreaView`组件。

```
import React from "react";
import { StyleSheet, Text, SafeAreaView, Image } from "react-native";
import ListView from "./src/screens/components/list_view";
export default function App() {
const mytext = "by ProgramWithUs";
return (
Pizza vs. Pizza App
{mytext}
);
}
```



使用 SafeAreaView 组件，我们的披萨图像在 iPhone 模拟器中准确地放置在刘海下方。您可以在图 5-25 中看到 SafeAreaView 组件的实际应用。这是一个临时解决方案，因为我们仍在开发导航系统。我稍微调整了一下，引入了 SafeAreaView 组件。

ListView 组件背后的想法是渲染所有记录，当用户点击特定项目时，切换到详细页面。在 detail_view.js 中的 DetailView 将与 ListView 现在相同。您可以将 ListView 代码复制并粘贴到 detail_view.js 中。确保将组件名称更改为 DetailView，包括底部的导出语句，并将<Text>标签中的消息替换为“详细视图”，就像我这里所做的那样：

```
import React, { Component } from "react";
import { StyleSheet, View, Text } from "react-native";
class DetailView extends Component {
render() {
return (
详细视图
);
}
}
const styles = StyleSheet.create({
center: {
flex: 1,
justifyContent: "center",
alignItems: "center",
},
title: {
fontSize: 36,
marginBottom: 16,
},
});
export default DetailView;
```

接下来，我们在 App.js 中的 App 组件中清理了一些空间，并将代码从 App 函数移动到 list_view.js 中的 ListView 组件。传入的代码应放置在 render()方法内部。不要忘记与文本和图像相关的样式。我们的更新后的 ListView 应类似于图 5-24 中的那个。不要忘记将 SafeAreaView 导入到 list_view.js 文件中。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig24_HTML.jpg](img/492392_1_En_5_Fig24_HTML.jpg)

图 5-24
list_view.js 中的更新后的 ListView 组件

App 组件将包含导航菜单。根据用户的选择，它将渲染列表页面、详细页面或其他任何页面。为了设置我们的 React Native 项目的导航，我们需要将 React Navigation 组件导入到主文件 App.js 中。

```
import { NavigationContainer } from "@react-navigation/native";
import { createStackNavigator } from "@react-navigation/stack";
```

说到导入，我们还需要导入所有我们的自定义组件。

```
import ListView from "./src/screens/components/list_view";
import DetailView from "./src/screens/components/detail_view";
```

由于我们将所有内容从 App 组件的 return()函数移动到另一个文件，您可以随意删除 App 组件中剩余的任何代码。我们将不再使用该代码。StyleSheet 将是唯一需要保留的组件。

NavigationContainer 是主要的导航组件，它必须放置在应用的根目录中。在 NavigationContainer 内部，我们放置其他导航对象，如 Stack 和 Drawer。我们需要通过调用 createStackNavigator 函数来初始化 Stack。Stack 生成路由，称为屏幕。对于每个屏幕元素，我们需要提供一个名称和我们的组件。基本结构如下所示：

```
const Stack = createStackNavigator();
export default function App() {
return (
);
}
```

“首页”将提供 ListView 组件的路径，“详细”将提供 DetailView。在最后一步，我们将在按钮点击时传递 props，以将 ListView 组件中的列表项和详细页面链接起来。在 list_view.js 文件中，添加带有 props 的 onPress 处理函数以导航到“详细”屏幕。

```
this.props.navigation.navigate("Detail")}
/>
```

确保您的 App.js 和 list_view.js 中的代码与我的一样（图 5-25 和 5-26）。点击“列表项，点击查看详情”按钮应将您带到包含消息“详细视图”的详细页面（图 5-26）。请注意，在 iPhone 上，我们映射到<Button>组件的原生元素与 Android 不同，因此“列表项，点击查看详情”的外观也会不同。



![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig26_HTML.jpg](img/492392_1_En_5_Fig26_HTML.jpg)

图 5-26
点击“`项目详情`”按钮后，在 Android 模拟器上添加了导航属性到按钮组件和详情屏幕的 list_view.js 文件

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig25_HTML.jpg](img/492392_1_En_5_Fig25_HTML.jpg)

图 5-25
包含导航和 Android 模拟器的 App.js 文件

另一个非常流行的导航组件是抽屉组件。为了使我们的项目结构简单且清晰，我们将在 `src/screens` 中创建一个新的目录 drawer，并将其与三个组件 screenA、screenB 和 screenC 嵌套。对于每个组件，创建一个如图 5-27 所示的文件。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig27_HTML.jpg](img/492392_1_En_5_Fig27_HTML.jpg)

图 5-27
包含 screenA、screenB 和 screenC 文件的新的 drawer 目录

目前，这三个文件将具有类似的代码，组件名称与文件名称相同。我们将从 detail_view.js 复制代码并将其粘贴到我们的新文件中。它们之间的区别将是组件名称；screenA.js 将具有类 screenA extends Component，screenB.js 将具有类 screenB extends Component，依此类推。此外，文本也将不同，反映组件的名称。不要忘记在每行的底部相应地导出每个组件。这是 screenA.js 的一个示例。所有其他组件都将具有相同的代码。但是，每个组件的名称将与宿主文件名相关联。ScreenA 组件应在 screenA.js 中，ScreenB 在 screenB.js 中，ScreenC 在 screenC.js 中。

```
import React, { Component } from "react";
import { StyleSheet, View, Text } from "react-native";
class ScreenA extends Component {
render() {
return (
Screen A
);
}
}
const styles = StyleSheet.create({
center: {
flex: 1,
justifyContent: "center",
alignItems: "center",
},
title: {
fontSize: 36,
marginBottom: 16,
},
});
export default ScreenA;
```

一般来说，如果你想使用一个组件，你需要导入它。我们将导入所有三个组件到 App.js 文件中。

```
import ScreenA from "./src/screens/drawer/screenA.js";
import ScreenB from "./src/screens/drawer/screenB.js";
import ScreenC from "./src/screens/drawer/screenC.js";
```

我们将使用 createDrawerNavigator() 函数初始化 Drawer 对象。确保首先将其导入到 App.js 中。

```
import { createDrawerNavigator } from '@react-navigation/drawer';
const Drawer = createDrawerNavigator();
```

我们计划在另一个导航器的屏幕内渲染一个导航器，并且我们必须遵循某些规则。³⁰ 我们需要创建一个单独的函数 renderScreenComponents，并将我们的 Stack.Navigator 组件（带有两个 Stack.Screens “主页”和“详情”）放置在那里。renderScreenComponents 应放置在 App.js 文件中的 App 组件之上。

```
renderScreenComponents = () => (
);
```

在返回函数中，我们将嵌入 Drawer 对象。所有 React Navigation 对象都有 Navigator 和 Screen 属性。我们的 `Drawer.Navigation` 结构将类似于 `Stack.Navigator`，只有一个例外。对于“主页”按钮，我们将传递 children 关键字而不是组件。

```
export default function App() {
return (
);
}
```

我们的抽屉连接到主页屏幕，并且我们可以从左侧拉出它（图 5-28)。当你点击抽屉中的 Screen A 按钮，它会带你到 ScreenA 组件，然后你可以通过选择相同菜单中的第一个选项返回主页屏幕。再次提醒，如果你的模拟器/仿真器运行缓慢，请不要犹豫，通过点击 Metro Bundler 中的“在 iOS 模拟器上运行”或“在 Android 设备/仿真器上运行”按钮重新打包代码。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig28_HTML.jpg](img/492392_1_En_5_Fig28_HTML.jpg)

图 5-28
包含 Stack 和 Drawer 导航的 App.js 文件。带有抽屉菜单的 iPhone 模拟器

使用相同的逻辑，我们可以向详情组件添加下方的标签。在 `src/screens` 中与 drawer 文件夹同一级别的位置，我们需要创建一个新的目录 tabs。在这个 tabs 文件夹中，我们将放置两个文件，tab1.js 和 tab2.js（图 5-29)。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig29_HTML.jpg](img/492392_1_En_5_Fig29_HTML.jpg)

图 5-29
在 src/screens 目录中创建新的 tabs 文件夹，并将 tab1.js 和 tab2.js 文件放置其中

这两个文件将具有类似的代码。与我们为 drawer 文件所做的一样。唯一的区别将是组件名称和 <Text> 标签中的文本。tab1.js 文件将托管 TabOne 组件，渲染“标签一屏幕”，而 tab2.js 将具有 TabTwo 组件，文本为“标签二屏幕”。确保在每个文件的底部正确导出组件。

以下是我会在 tab1.js 中放置的组件示例。

```
import React, { Component } from "react";
import { StyleSheet, View, Text } from "react-native";
class TabOne extends Component {
render() {
return (
Tab One Screen
);
}
}
const styles = StyleSheet.create({
center: {
flex: 1,
justifyContent: "center",
alignItems: "center",
},
title: {
fontSize: 36,
marginBottom: 16,
},
});
export default TabOne;
```

在这里，我使用 TabOne 作为组件名称，随后 tab2.js 将托管 TabTwo 组件，文本为“标签二屏幕”。

在 App.js 中，我们需要导入这些新组件并创建 BottomTabNavigator 从 React Native。

```
import { createBottomTabNavigator } from "@react-navigation/bottom-tabs";
import TabOne from "./src/screens/tabs/tab1.js";
import TabTwo from "./src/screens/tabs/tab2.js";
```

下一步将是使用 createBottomTabNavigator 函数初始化 Tab。

```
const Tab = createBottomTabNavigator();
```

现在我们准备好创建一个用于 Tab 导航的函数。在相同的 App.js 中，我们定义 renderTabComponents，并使用 Screen 属性导航到 TabOne 和 TabTwo。

```
renderTabComponents = () => (
);
```

为了使我们的标签可以从详情屏幕访问，我们需要在 renderScreenComponents 函数中将它们作为另一个 Screen 属性添加到 Stack 对象中，并将 renderTabComponents 作为 children props（图 5-31)。

```
renderScreenComponents = () => (
);
```

好的，最后一步是将 Stack 对象与 DetailView 连接起来。使用与 ListView 相同的逻辑，我们需要将 Button 组件导入到 detail_view.js 文件中，并将 Button 添加到 DetailView 中。这个 Button 组件将具有标题“点击查看标签”和 onPress 处理器以导航到标签（图 5-30)。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig30_HTML.jpg](img/492392_1_En_5_Fig30_HTML.jpg)

```
 this.props.navigation.navigate("Tabs")}
/>
```

确保保存所有文件并在模拟器上运行此代码。当你点击“点击查看标签”按钮时，你应该在你的模拟器屏幕底部看到两个标签（图 5-31)。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig31_HTML.jpg](img/492392_1_En_5_Fig31_HTML.jpg)

图 5-31
在 App.js 和 Tab1、Tab2 中的 Tab 导航以及 iPhone 模拟器底部的标签

我希望你感觉在使用 React Native 时更加流畅和舒适。在下一章中，我们将借助 Axios 库实现我们的 CRUD 功能。

脚注

6. 移动应用



在本章中，我们将利用迄今为止所获得的所有知识来组装我们的移动应用程序。我会尽量做到逻辑清晰，并将我们在第 4 章中使用的 React 方法扩展到由 React Native 驱动的我们的主要项目中，使其适用于 iOS 和 Android 平台。我们将创建与后端 Django API 相关的 React Native 组件和屏幕。在前进的过程中，我们将更仔细地查看样式元素。此外，我们将花费大量时间处理图像。为了存储更多比萨店的图片，我们将创建一个新的模型并将其连接到我们的模型。

网络
我们的 ListView 组件应该能够从我们的数据库中检索所有记录，并使用 pizzeria_list API 提供它们。如果你不太记得这个 API 的模式，请访问我们的 Django 项目的 URL 分派器，并按名称查找。我们的 API 应该已经启动并运行。确保 Django 的内置 Web 服务器正在运行。

注意

每次在命令行中运行 python manage.py runserver 启动 Django 之前，请确保已激活虚拟环境。

遵循我们在第 4 章中使用的相同逻辑，我们需要使用 JavaScript 库 Axios 调用 API。将 Axios 安装到我们的最新项目 pizzavspizza_app 中。使用 npm 命令，我们将在 React Native 项目中安装 Axios。

```
npm install axios --save
```

由于访问 Web 与渲染记录是完全不同的任务，因此将 API 调用与我们的组件隔离到另一个文件甚至另一个目录中是一个好主意。

在我们的 React Native 项目中，我们需要在 src 目录中创建一个名为 api 的新文件夹，位于 screens 文件夹旁边。在 api 文件夹内，创建一个名为 client.js 的文件（图 6-1）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig1_HTML.jpg](img/492392_1_En_6_Fig1_HTML.jpg)

图 6-1
包含 client.js 文件的新目录 api

client.js 将负责与外部世界的所有网络通信。在这个文件中，我们将导入 Axios，并在 create() 方法中为我们的后端服务器定义一个 baseURL。create() 方法将初始化一个新的 Axios 实例，并为我们应用程序设置自定义默认值。这将是一个添加头部的合适位置，如果你需要使用带有身份验证密钥或其他任何参数的 API 进行调用。

注意

为了建立实例，create() 方法必须以大写 URL 结尾的 **baseURL**。所有其他拼写都不会工作。URL 地址没有结尾的“/”。

```
import axios from "axios";
export default axios.create({
baseURL: "http://127.0.0.1:8000",
});
```

注意

在某些情况下，Android 模拟器可能无法渲染来自本地服务器的信息。尽管我们将在第 8 章中详细讨论如何将您的项目部署到真实服务器，但我已经将我们的后端项目运行在 pizzavspizza.com 上。如果您的代码正确，并且 Android 模拟器仍然无法从您的本地 http://127.0.01:800 服务器获取数据，请在 client.js 中将本地 URL 替换为 `http://pizzavspizza.com/api` 域名。Android 模拟器应该能够访问 Web。刷新应用程序后，您应该看到结果。

为了在 ListView 组件中使用 Axios 实例，我们需要将其导入到 list_view.js 文件中。

```
import client from "./../../api/client";
```

在我编写这本书的时候，我遇到了一个困境；我应该将所有组件都作为类还是函数来实现？我知道许多 React Native 开发者更喜欢将他们的组件编译为简单的 JavaScript 函数。首先，这更简单。此外，最近，React Native 添加了 Hooks 来简化函数编译过程。这个新酷炫的功能允许使用 componentDidMount 特性和其他生命周期方法，而无需声明一个类。由于本书的主要目的是介绍和解释 Django 和 React Native 的逻辑，我决定向您展示类组件示例和函数组件解决方案。我们将从类开始，仅仅是因为我们的 ListView 已经作为一个类完成，并且基于我们在第 4 章中的经验，我们已经对 React 类有了概念。

类组件 API 调用

为了渲染项目列表，React Native 提供了一个可滚动的内置解决方案 FlatList。FlatList 是专门为列表视图设计的——在逻辑上类似于我们之前使用的 map() 函数。FlatList 是可滚动的，易于使用。要开始使用 FlatList 基本组件，我们需要将其导入到 list_view.js 文件中，并将其附加到来自“react-native”的元素列表中。

```
import { StyleSheet, SafeAreaView, Text, Image, Button, FlatList} from "react-native";
```

调用 API 的过程将与我们在第 4 章中做的一样。我们将执行相同的步骤。首先，获取记录数组；其次，将其设置为状态；然后，在 FlatList 组件中作为文本渲染所有项目。

使用通过 client.js 导入的 Axios 实例，我们将在 componentDidMount 方法中访问我们的记录列表。
正如我们之前讨论的，componentDidMount 方法将是 API 调用的最佳位置。我们将通过 Axios 实例在 componentDidMount 中请求我们的比萨店列表信息，如下所示：

```
componentDidMount() {
client.get("/").then((response) => {
this.setState({ data: response.data });
});
}
```

接下来，我们需要初始化构造函数并定义数据为一个空数组。我们的数据将作为数组到来，我们需要将其存储在适当的结构中。在 render() 中访问数据，我们需要将其传递到方法中，const { data } = this.state;。

```
constructor(props) {
super(props);
this.state = {
data: [],
};
}
```

最后，我们将在 <Text> 和 <Button/> 元素之间插入 <FlatList/> 元素。

让我们简要回顾一下 FlatList 组件。FlatList 接收一个数组作为数据，并遍历它，渲染每个项目。每个项目必须传递一个唯一的字符串作为键。小心所有属性，并确保您使用正确的标题为 keyExtractor 和 renderItem.^(³¹)

```
 item.id.toString()}
renderItem={({ item }) => (
{item.pizzeria_name}, {item.city}

)}
/>
```

每个项目都被包裹在 <Text> 标签中。通过项目，我们可以访问我们的比萨店属性——item.pizzeria_name 和 item.city。正如我之前提到的，id 必须是一个字符串。使用 JavaScript toString() 方法，我们可以将整数转换为可接受的格式。在我们的情况下，我添加了一个样式，只是为了区分比萨店和屏幕上的其他所有内容。不用担心，这只是一个临时解决方案。我们将在本章的后面添加适当的样式到组件中。在文件的底部插入新的属性 itemText 到 styles 对象中。

```
itemText: {
color: "green",
fontSize: 20,
}
```

如果您的两个服务器 `http://127.0.01:800/` 和 `http://localhost:19002/` 都正在运行，那么您应该能够在主“结果”屏幕上看到我们的比萨店列表渲染，如图 6-2 所示。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig2_HTML.jpg](img/492392_1_En_6_Fig2_HTML.jpg)

图 6-2
FlatList 渲染来自 Django 项目的元素



A very common practice is to use async/await with componentDidMount()
method in React Native. The word “async” before the method
assures that a promise would be returned by the method. Promises are a
built-in solution in JavaScript to support asynchronous programming. The
word “await” makes code wait until the promise yields a result.
Async/await is just a wrapper around promises. You can learn more about
promises at [`https://developer.mozilla.org`](https://developer.mozilla.org).^(³²) Using async/await with API
calls is a good practice, and we can implement it with
componentDidMount() method in our example.

在 React Native 中，使用 async/await 与 componentDidMount() 方法是一种非常常见的做法。方法名前的“async”一词确保该方法会返回一个承诺。承诺是 JavaScript 中支持异步编程的内置解决方案。单词“await”使代码等待直到承诺产生结果。Async/await 只是承诺的包装器。您可以在[`developer.mozilla.org`](https://developer.mozilla.org)了解更多关于承诺的信息。³² 使用 async/await 与 API 调用是一种良好的做法，我们可以在我们的示例中使用 componentDidMount() 方法来实现。

Since the outcome of the API call might be a failure, it is a good
idea to capture an error message. Also, to enhance user experience,
professional developers would add some default information or images in
case the API call fails. This option would not leave a user with a blank
screen and spoil the first impression about the app. In real life, many
things could go wrong, not necessarily related to your code – a weak
Wi-Fi signal or unreliable third-party API, just to name a few.

由于 API 调用的结果可能失败，捕获错误信息是一个好主意。此外，为了提升用户体验，专业的开发者会在 API 调用失败的情况下添加一些默认信息或图片。这样就不会让用户看到一个空白的屏幕，破坏对应用的第一次印象。在现实生活中，许多事情可能会出错，不一定与你的代码有关——比如弱 Wi-Fi 信号或不稳定的第三方 API，仅举几个例子。

Using the “async” keyword before the
function name, we can convert componentDidMount() into an asynchronous
method.

使用函数名前的“async”关键字，我们可以将 componentDidMount() 转换为异步方法。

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

The try statement will make an attempt to fetch the information, and
if it was successful, it would set the response as data. Otherwise, it
would catch an error message. For quicker debugging, many developers
would place inside the catch statement a helper function to email them a
message with the bug to fix the problem ASAP. We are not going to implement that here.

try 语句将尝试获取信息，如果成功，它将把响应设置为数据。否则，它将捕获一个错误信息。为了快速调试，许多开发者会在 catch 语句中放置一个辅助函数，通过电子邮件发送带有错误的短信，以便尽快解决问题。我们不会在这里实现它。

One last thing we could do here is to get the number of items we have
in an array. Data in the constructor holds our incoming information as
an array. Using the array attribute length, we can see how long the
incoming list is.

我们在这里可以做的最后一件事是获取数组中项目的数量。构造函数中的数据以数组的形式保存我们的传入信息。使用数组属性 length，我们可以看到传入列表的长度。

Simple message results wrapped in <Text> tags could be released
with

```
{data.length} Pizzerias
```

使用 <Text> 标签包装的简单消息结果可以通过以下方式发布

```
{data.length} Pizzerias
```

I’ll place this statement right above the <FlatList> element. You
could see the final version of the <ListView> component with the
asynchronous componentDidMount method in Figure 6-3.

我将把这个语句放在 <FlatList> 元素的正上方。您可以在图 6-3 中看到使用异步 componentDidMount 方法的 <ListView> 组件的最终版本。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig3_HTML.jpg](img/492392_1_En_6_Fig3_HTML.jpg)

Figure 6-3
Final version of ListView defined as a class component in
list_view.js

Note

If your iPhone simulator or Android emulator is acting up, just
reboot them. Rebooting should wipe out the memory.

注意

如果你的 iPhone 模拟器或 Android 模拟器出现问题，只需重新启动它们。重新启动应该会清除内存。

Function Component API call

To illustrate  how we can make the
same API call with hooks and define a component as a function, I will
create a new file
function_list_view.js in the components folder (Figure 6-4).

为了说明我们如何使用 hooks 来进行相同的 API 调用并将组件定义为函数，我将在组件文件夹中创建一个名为 function_list_view.js 的新文件（图 6-4）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig4_HTML.jpg](img/492392_1_En_6_Fig4_HTML.jpg)

Figure 6-4
function_list_view.js for Function Component in
the components directory

On top of the function_list_view.js file, we import useState and
useEffect hooks. Please note that we are not importing the
**Component** as in the previous example, simply because we
will compile everything as a function component.

在 function_list_view.js 文件顶部，我们导入 useState 和 useEffect 钩子。请注意，我们不像上一个例子那样导入 **Component**，仅仅是因为我们将把一切编译为函数组件。

```
import React, { useState, useEffect } from "react";
```

The first question you would probably ask is “What is a hook?” The
formal definition you can find in the React documentation says, “A Hook
is a special function that lets you ‘hook into’ React features.”^(³³) In a nutshell, a useState
hook is a substitution of the State attribute in React class. You can
achieve the same functionality with hooks in a function component as you
would get in the class component with built-in attributes, like State
and others. The useEffect hook is a function equivalent to componentDidMount, componentDidUpdate, and
componentWillUnmount
methods. You might recall them from React class lifecycle we
discussed in Chapter 4, Figure 4-4.

你可能首先会问的第一个问题是“什么是钩子？”您可以在 React 文档中找到的正式定义是，“钩子是一个特殊的函数，它允许您‘钩入’React 功能。”^(³³) 简而言之，useState 钩子是 React 类中 State 属性的替代品。您可以在函数组件中使用钩子实现与在类组件中使用内置属性（如 State 等）相同的功能。useEffect 钩子是一个与 componentDidMount、componentDidUpdate 和 componentWillUnmount 方法等价的功能。您可能还记得我们在第 4 章和图 4-4 中讨论的 React 类生命周期。

First things first, we need to redirect the ListView component to
function_list_view.js file in App.js. Replace ListView
import with the following:

首先，我们需要将 ListView 组件重定向到 App.js 中的 function_list_view.js 文件。用以下内容替换 ListView import：

```
import ListView from "./src/screens/components/function_list_view";
```

Many elements of the ListView function in
function_list_view.js would be the same as in the previous example. We
can just copy the code from the list_view.js file to the new
function_list_view.js.

function_list_view.js 中的 ListView 函数的许多元素与上一个例子相同。我们只需将 list_view.js 文件中的代码复制到新的 function_list_view.js 中。

In function_list_view.js file, replace class ListView and constructor
with

在 function_list_view.js 文件中，将 class ListView 和 constructor 替换为

```
const ListView = () => {
const [data, setData] = useState([]);}
```

Make sure to check if opening brackets match corresponding closing
brackets. Now the ListView component is a functional expression, and the
useState hook succeeds the constructor. At the moment, data is defined
as an empty array waiting for incoming results. Conceptually, it’s similar to what we implemented before with a class constructor.

确保括号匹配。现在，ListView 组件是一个函数表达式，useState 钩子紧随构造函数之后。目前，data 被定义为空数组，等待接收传入的结果。从概念上讲，这与我们之前使用类构造函数实现的方式相似。

Inside our ListView component, we will define getList function, very
similar to what we did in componentDidMount method. We will use the
“async” keyword to make our function asynchronous.

在我们的 ListView 组件内部，我们将定义 getList 函数，这与我们在 componentDidMount 方法中做的非常相似。我们将使用“async”关键字使我们的函数异步。

```
const getList = async () => {
const response = await client.get("/");
setData(response.data);
};
```

setData 将将结果分配给之前通过 useState 钩子引用的数据。如果我们正在编写类组件，我们将在 componentDidMount 方法中调用 API。由于 useEffect 钩子涵盖了 componentDidMount 的功能，我们将调用 getList 函数。我不想在 useEffect 钩子中放置异步函数，原因很简单。异步函数总是返回一个承诺。请注意，useEffect 钩子使用第二个参数，一个空数组。这个数组用于将依赖项传递给 useEffect。我们没有这个调用的任何依赖项，所以让它为空。如果你不小心忘记或删除了空数组括号，useEffect 钩子会反复调用 getList 函数，从而导致 API 调用。换句话说，如果没有第二个参数，我们最终会陷入无限循环。通过传递空数组到 useEffect，我们只在组件第一次渲染时执行 getList 函数一次。

```
useEffect(() => {
getList();
}, []);
```

Keep in mind that we no longer need the render() method because it is
not a part of a function. A function returns the result, and this is
where we keep FlatList component. Also, const { data } = this.state;
should be removed. We no longer use State. Everything else following
this point would be the same as in the ListView class component before,
except props for navigation in <Button> element. We remove <Button> element for now. We will implement it again later in a different manner. Also, we would need to use a return for our item attributes rendered as Text.

请注意，我们不再需要 render() 方法，因为它不是函数的一部分。函数返回结果，这就是我们放置 FlatList 组件的地方。此外，const { data } = this.state; 应该被删除。我们不再使用 State。从这一点开始的所有其他内容都与之前的 ListView 类组件相同，只是 <Button> 元素中的导航属性除外。我们暂时删除 <Button> 元素。我们将在稍后以不同的方式重新实现它。此外，我们还需要为作为 Text 渲染的项目属性使用返回。

Make sure your syntax is correct and you have the same number of closing
brackets as the opening ones (Figure 6-5).

确保你的语法正确，并且括号的数量与打开的数量相同（图 6-5）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig5_HTML.jpg](img/492392_1_En_6_Fig5_HTML.jpg)



图 6-5
ListView
组件在 function_list_view.js 中作为函数实现

注意

如果在 React Native 的调试控制台中遗漏了 console.log()，
可以在 iPhone 模拟器中按 ⌘ + D 并选择远程 JS 调试选项。这将打开一个在 localhost:19001/debugger-ui/ 上运行的浏览器新页面。使用开发者工具，您可以检查使用 console.log() 函数打印的消息。此外，console.log() 输出也会在终端中打印。

屏幕间传递数据
现在我们已经有了我们的比萨店列表，点击特定地点获取所有详细信息是个好主意。我们只需调用一个详情 URL 并在另一个屏幕上渲染它。在第 4 章节中，我们通过将对象的绝对 _url 属性作为 props 传递来解决此问题。在 React Native 中，这个操作会更简单，因为我们已经有了导航。

React Navigation 的
堆栈导航器帮助我们通过在点击时传递 props 来从一个屏幕跳转到另一个屏幕。当我们正在屏幕间滑动时，我们也可以传递值。

到目前为止，我们一直在使用按钮元素，但它体积庞大，在不同平台上显示各异。
为了通过触摸产生餐厅的详细信息，我们需要使用 TouchableOpacity
组件。在按下时，包裹在 TouchableOpacity 中的元素会淡出并充当按钮。我们可以将我们的 absolute_url 绑定到导航器并作为 props 传递。

一如既往，我们需要将 TouchableOpacity
导入到 function_list_view.js 文件中。

```
import {
StyleSheet,
SafeAreaView,
Text,
Image,
FlatList,
TouchableOpacity,
} from "react-native";
```

在上一个示例中，我们通过导航去掉了按钮元素。从逻辑上讲，我们可能需要在某个时候进行导航，最佳的方式是将它作为 ListView 函数的参数传递。

```
const ListView = ({ navigation }) => {
//code
}
```

我们可以在返回的 FlatList 组件中使用 TouchableOpacity。您想要点击的每个项目都应该用 <TouchableOpacity> 标签包裹，如下所示：

```
 item.id.toString()}
renderItem={({ item }) => {
return (
 {
navigation.navigate("Detail", { objurl: item.absolute_url, hey: "Best Pizza" });
}}
>

{item.pizzeria_name}, {item.city}

);
}}
/>
```

TouchableOpacity 带有 onPress 事件处理器。按下时，它会导航到屏幕名称 - 在这种情况下，它将是“Detail” - 并将额外的 props 传递到该屏幕。Props 应该作为字典形式在 navigate 函数的第二个参数中传递。仅作为一个例子，你可以传递任何东西作为 props，我会添加一个额外的参数 - 消息“Best Pizza”（图 6-6）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig6_HTML.jpg](img/492392_1_En_6_Fig6_HTML.jpg)

图 6-6
ListView
组件在 function_list_view.js 中通过导航传递 props 到 DetailView 组件

为了保持一致性，我将在 detail_view.js 文件中将 DetailView 组件实现为一个函数。与上一个示例一样，我们需要将导航作为参数传递并添加路由。路由将帮助我们处理通过导航传递的参数。

```
const DetailView = ({ navigation, route }) => {
//code
}
```

让我们看看我们是否可以在 DetailView 组件中获取这些参数。

要在 DetailView 函数头部之后提取参数，请添加以下代码：

```
const { objurl } = route.params;
const { hey } = route.params;
```

删除 render 方法()。在返回内部，将 <Button> 元素替换为

```
{ hey }
{ objurl }

```

完成这些后，您可以在主屏幕上按下任何比萨店名称，它应该将您重定向到 Detail 屏幕，带有项目 id 和“Best Pizza”消息（图 6-7）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig7_HTML.jpg](img/492392_1_En_6_Fig7_HTML.jpg)

图 6-7
DetailView 组件通过导航传递 props

详情屏幕

有了从 ListView 组件接收到的 URL，我们可以获取后端关于每个比萨店的详细信息。这个过程与我们刚刚对 ListView 做的类似。我们需要 useState 和 useEffect 钩子。让我们立即导入它们。

```
import React, { useState, useEffect } from "react";
```

说到导入，不要忘记导入包含 Axios 实例的 client.js 文件。

```
import client from "./../../api/client";
```

同样，useState 钩子将替代构造函数，因为 ListView 目前是一个函数组件。在 useState 钩子中，我们定义 detail 变量来保存传入的数据和 setDetail。与上一个示例相比，当前设置的唯一区别是 Detail 的默认值为空字符串。

```
const [detail, setDetail] = useState("");
```

我们需要一个函数来执行 API 调用。创建一个并命名为 getDetail。这将是一个带有 async 关键字的异步函数。此外，这个函数将接受一个参数，即我们作为 props 传递的对象 URL。

```
const getDetail = async (url) => {
const response = await client.get(url);
setDetail(response.data);
};
```

再次使用 try 和 catch 语句是个好主意。也许我们正在尝试获取的对象不再存在。在这种情况下，我们需要捕获 404 错误消息。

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

useEffect 钩子将在渲染 DetailView 组件时调用 getDetail 函数。确保第二个参数，一个空数组，已经就位。

```
useEffect(()=>{ getDetail(objurl); }, [])
```

当我们从后端服务器获取数据时，我们就能访问对象的所有属性。我将移除用于测试目的的 hey props，并在 <View> 标签中列出来自 detail URL 的主要属性。为了使所有文本适应屏幕，我将字体大小调整为 15，如下所示：`title: { fontSize: 15}`。

```
Pizzeria: {detail.pizzeria_name}
Address: {detail.street}

City: {detail.city}, {detail.state},{detail.zip_code}

Web: {detail.website}
Ph: {detail.phone_number}
Description: {detail.description}
Email: {detail.email}

```

您可能会问，“关于图片怎么办？一张图片胜过千言万语。”当然，我们将处理图片。在我们到达那部分之前，请确保您的 ListView 组件
在主屏幕上按下列表中的比萨店时渲染详细信息（图 6-8）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig8_HTML.jpg](img/492392_1_En_6_Fig8_HTML.jpg)

图 6-8
DetailView 组件，当从列表中按下比萨店时渲染详细信息

来自 HTTP URL 的图片

我们的 DetailView 组件运行良好，我们可以渲染图片。图片需要一个 Image 组件；我们可以将其添加到我们的导入中。

```
import { StyleSheet, View, Text, Image } from "react-native";
```

Image 组件必须有源和尺寸，用于来自网络的图片。JSX 与 HTML 不同，我们需要使用“source”而不是“src”。源必须有一个包含 URI 键的对象。对于尺寸，我将使用 width: 200 和 height: 200\. 为了使代码整洁，我将更新 StyleSheet，如下所示：

```
pizzaImage: {
width: 200,
height: 200,
marginBottom: 16,
}
```

源中的 URI 将指向提供图片的 detail.logo_image URL。请确保您已将图片上传到数据库，或者可以使用我的图片，只需将 client.js 中的 baseURL: “[`http://pizzavspizza.com/api`](http://pizzavspizza.com)” 替换即可。在 DetailView 组件的 <View> 标签中插入 <Image> 组件。

```



在尝试图像功能之前，我们需要对 Django 项目中 pizzaproject 目录下的全局 urls.py 文件进行一些调整。
我们需要为所有图像文件添加静态和媒体路径。我将在第 8 章中详细介绍 Django 如何服务静态和图像文件。
我们需要将静态函数和设置导入到 pizzaproject/urls.py 中，如下所示：from django.conf.urls.static import static from django.conf import settings. 同时，将 urlpatterns 列表附加到 MEDIA_URL 和 STATIC_URL 路径，如下所示：+ static (settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)+ static (settings.STATIC_URL, document_root=settings.STATIC_ROOT). 最终，详情页面应该渲染我们数据库中餐厅的图像（图 6-10）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig10_HTML.jpg](img/492392_1_En_6_Fig10_HTML.jpg)

图 6-10
DetailView 组件，详情页面从 db.sqlite3 渲染图像

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig9_HTML.png](img/492392_1_En_6_Fig9_HTML.png)

图 6-9
需要媒体和静态路径来服务上传和静态文件

我们的目标是拥有每个比萨店的许多图像。用户可以提交他们自己的图像并将其附加到特定的餐厅。听起来我们需要在数据库中创建一个单独的表来存储所有这些图像。
如果每个比萨店对象需要多个图像，那么我们需要在 Django 项目的 models.py 文件中定义另一个模型。这个模型将通过外键与比萨店模型连接。此外，这种方法可以在需要将一个模型绑定到另一个模型时应用。例如，如果我们稍后想添加评论或餐厅菜单，我们可以为该对象定义一个新的模型，并通过外键连接模型。这将建立一对一关系。一个比萨店可以有许多图像、许多评论或许多比萨的变体。

在 Django 项目的 models.py 中，我们将添加一个 Image 模型，包含几个字段。Image 字段将提供图像本身的路径，我们将其定义为 ImageField 实例。如果我们要为图像提供名称，Image_title 将是一个字符串。最重要的字段将是 ForeignKey 实例。我们需要它来建立多对一关系。该字段需要绑定到的模型名称和一个 on_delete 参数。on_delete 参数通常设置为 CASCADE 选项，这意味着如果它所绑定的对象不存在，则记录将被删除。 此外，将 ForeignKey 字段的 blank 参数设置为 True。如果我们想创建一个新的比萨店但没有照片要附加，我们需要它。我们可能还想添加 DateTimeField 来跟踪最新的上传。实际的模型看起来像这样：

```
class Image(models.Model):
pizzeria = models.ForeignKey(Pizzeria, on_delete=models.CASCADE,
related_name='pizzeria_images', blank=True, null=True)
image = models.ImageField(upload_to='photos')
image_title = models.CharField(max_length=120, blank=True)
uploded_at = models.DateTimeField(auto_now_add=True)
```

Django 中的内部类 Meta 负责对象及其属性的渲染方式。它可能指定权限和默认排序。我们希望首先看到最新的上传，并将其作为 Image 模型下的元数据设置。

```
class Meta:
ordering = ['-uploded_at']
```

字段名前的减号表示我们想要反转顺序并按降序排序。
此外，在我们的 Pizzeria 模型`logo_image`字段中，我们将为图像设置默认值。如果用户想创建一个新的比萨店但没有图像，我们可以提供默认图像。您可以将任何图像文件复制到/media/pizzariaImages/文件夹中。如果您想使用我的文件，您可以在此处下载：[`https://bit.ly/book-pizzalogo`](https://bit.ly/book-pizzalogo)。

更新后的 Pizzeria 中的 logo_image 字段如下所示：

```
logo_image = models.ImageField(upload_to='pizzariaImages', blank=True, default="pizzariaImages/pizzalogo.png")
```

每次您对 models.py 进行更改时，都需要运行 makemigrations 然后迁移。在 manage.py 文件所在的 pizzaproject 目录中，运行 makemigrations 命令（确保虚拟环境已激活）。

```
python manage.py makemigrations
```

如果您收到错误消息，请确保您的字段是正确的，并且缩进像图 6-11 中那样。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig11_HTML.jpg](img/492392_1_En_6_Fig11_HTML.jpg)

图 6-11
Django 项目 models.py 文件中的 Image 模型

第一个命令 makemigrations 会创建蓝图，下一个命令 migrate 会在 db.sqlite3 文件中创建该表。

```
python manage.py migrate
```

我们需要将 Image 模型导入到 Django 项目 pizzavspizza 的 admin.py 文件中并注册。

```
from .models import Image
admin.site.register(Image)
```

这将为我们提供一个选项，可以通过管理菜单上传和管理图像（图 6-12）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig12_HTML.jpg](img/492392_1_En_6_Fig12_HTML.jpg)

图 6-12
在 admin.py 文件中注册 Image 模型

Django 将提供比萨店图像 URL。我们需要在 serializers.py 中包含 Image 模型。

```
from .models import Image
```

使用 HyperlinkedModelSerializer 类将一个模型绑定到另一个模型，我们在 Django 项目的 serializers.py 中定义 ImageSerializer。

```
class ImageSerializer(serializers.HyperlinkedModelSerializer):
class Meta:
fields = ['id', 'image', 'image_title', 'uploded_at']
model = Image
```

我们从 Image 模型中列出所有字段，除了 pizzeria 字段。为了在 PizzeriaDetailSerializer 中嵌套 ImageSerializer，我们需要使用我们在 Image 模型中使用的 related_name“pizzeria_images”（图 6-13）定义它。我们必须使用此名称作为关键字将模型连接在一起。ImageSerializer 字段中的“many”参数表示我们期望许多图像，正如我们的关系所暗示的，一对一。

```
pizzeria_images = ImageSerializer(many=True, required=False)
```

现在我们可以在 PizzeriaDetailSerializer 字段中包含 pizzeria_images 字段。

```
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

此外，我认为我们应该将 logo_image 字段从 PizzeriaDetailSerializer 移出，并将其包含在 PizzeriaListSerializer 中。毕竟，标志图像应该在列表视图中。我们需要它来留下良好的第一印象。最后，我们的 serializers.py 应该看起来像图 6-13 中那样。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig13_HTML.jpg](img/492392_1_En_6_Fig13_HTML.jpg)

图 6-13
PizzeriaDetailSerializer 包含 ImageSerializer

启动服务器并通过浏览器中的管理菜单添加图像。

```
python manage.py runserver
```



我已经上传了我的照片，当我调用详细视图时，Pizzeria 对象包含名为“pizzeria_images”的相关 Image Model 字段（图 6-14）。接下来，我们将使用 React Native 应用程序在详细屏幕上渲染所有这些图像。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig14_HTML.jpg](img/492392_1_En_6_Fig14_HTML.jpg)

图 6-14
Django REST 提供带有相关模型 Image 的详细视图

让我们回到我们的 React Native 项目。在图 6-14 中，我们可以看到图像以数组的形式出现，分配给了 pizzeria_images 关键字。如果我们想逐个渲染图像，我们需要进行迭代。从逻辑上讲，这似乎是 FlatList 组件的工作。

在 detail_view.js 文件中，我们在导入列表中添加了 FlatList 组件。

```
import { StyleSheet, View, Text, Image, FlatList } from "react-native";
```

从之前的 FlatList 示例中，我们知道它需要一个数组、id 和一些类型的项。为了从 pizzeria_images 列表中获取每个图像，我们可以将其作为关键字参数`data={detail.pizzeria_images}`传递给 FlatList。单个图像作为 Image Model 中的对象存储，并带有我们可以通过 keyExtractor 参数`keyExtractor={(item) => item.id.toString()}`获取的主键或 id。我们想要渲染的项将是图像 URL。我们可以简单地用 item.image 替换 Image 组件源中的 URI。最终，FlatList 将返回带有 source={{uri: item.image}}的 Image 组件。

```
item.id.toString()}
renderItem={({ item }) => {
return (
);
}}
/>
```

外层花括号评估一个 JSX 表达式，内层花括号表示一个对象。DetailView 组件中的整个 FlatList 结构将替换 logo <Image>标签，应该看起来像图 6-15 中的那样。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig15_HTML.jpg](img/492392_1_En_6_Fig15_HTML.jpg)

图 6-15
FlatList 元素在 DetailView 组件中渲染图像

默认情况下，FlatList 组件以可滚动的垂直列表形式显示项目。在 DetailView 中，我们可能需要水平渲染图像。在我看来，这将更方便且对用户来说更熟悉。这很容易实现；我们只需要在<FlatList/>元素内部添加关键字参数 horizontal 并将其设置为 true，如下所示：

```
item.id.toString()}
renderItem={({ item }) => {
return (
);
}}
/>
```

此外，我们可以使详细屏幕更加引人注目。这需要在 StyleSheet 中编写大量代码，为了使 DetailView 更简洁，我们应该将样式移动到另一个文件。在 components 目录中创建 detail_styles.js 文件。然后从 detail_view.js 中复制并粘贴 Styles 对象到新的 detail_styles.js 文件中。现在 StyleSheet 不再需要在 detail_view.js 中，让我们将其删除并在 detail_styles.js 顶部导入。

```
import { StyleSheet } from "react-native";
```

同时，我们需要将样式绑定到 DetailView 组件并在 detail_view.js 中导入它。

```
import styles from "./detail_styles";
```

在将样式绑定在一起后，我们可以在 detail_styles.js 中专注于样式本身。在 Styles 对象中，我想从 pizzaImage 属性开始，并将我们方形图像的角落圆滑。您可以在这里找到所有样式属性：[`https://reactnative.dev/docs/view-style-props`](https://reactnative.dev/docs/view-style-props)。
我将在这本书中使用几个基本元素来给您一个如何使用它们的想法。
对于我们的图像，我们将使用 borderRadius 属性并将其设置为 20 点。`pizzaImage`: { width: 400, height: 400, borderRadius: 20 }

值越大，您的照片就会越圆。我将图像的宽度和高度增加到 400 点。比萨店名称应该是明亮且粗体的。我将用餐厅名称的标题替换文本属性，并用细节替换其他所有内容。我的标题将使用 Cochin 花体字设置为 fontFamily 属性。我不认为 Android 支持 Cochin 字体。如果您专门为 Android 设计应用程序，请使用您选择的任何其他字体。字体大小 40 和鲜红色将使其与其他屏幕上的文本区分开来。

```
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

```
details: {
margin: 10,
marginBottom: 5,
color: "black",
fontSize: 15,
textAlign: "center",
fontWeight: "bold",
}
```

在 StyleSheet 中不再需要的所有旧属性都应该被删除。完成操作后，不要忘记导入样式对象并在 detail_styles.js 文件的底部导出默认样式。我还会清理 DetailView 组件。首先，我将用 style.title 替换 style.text，并用 style.details 替换 style.details。其次，我将删除屏幕上用于测试目的的 Pizzeria、地址和其他标签。可能，留下 ph:标签；没有它，电话号码看起来像某种序列号。在您的 iPhone 模拟器上，您应该看到如图 6-16 所示的比萨店详情，并能够从右向左滑动图像。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig16_HTML.jpg](img/492392_1_En_6_Fig16_HTML.jpg)

图 6-16
使用 detail_view.js 和 detail_style.js 文件的最终详细屏幕视图

卡片列表视图屏幕
卡片元素是移动应用程序的必备品。卡片是一个内容容器。您可以使其角落圆滑、标题粗体，并使价格和细节明亮，以使您的元素脱颖而出。卡片样式越华丽，用户点击的机会就越多。我们将把这些营销选项留给专业设计师，并实现一个简单的卡片元素。 我们将把所有比萨店作为卡片列在主屏幕上。

一个选项是向 FlatList 项添加样式。这种解决方案将限制我们在其他屏幕上使用卡片样式。React 的主要思想是重复使用组件；这就是为什么我们将实现一个作为单独文件的功能组件 Card。此外，我们将把这个文件放入一个新的文件夹。我将把这个文件夹命名为“shared”。正如其名所示，这将是一个用于所有可能希望再次使用并与其他屏幕共享的组件的文件夹。在 components 目录中，我们将创建一个新的文件夹“shared”，其中包含文件 card.js（图 6-17）。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig17_HTML.jpg](img/492392_1_En_6_Fig17_HTML.jpg)

图 6-17
在 components 目录中的 shared 文件夹内的新文件 card.js

我们的目标是渲染每个列表元素在一个卡片容器中。React 组件就像一个函数；我们可以将每个比萨店的主要属性作为 props 传递给小的 Card 组件。

在新建的 card.js 文件中，我们需要导入 React 和 React Native 的基本组件。Card 组件应该有一个图像、标题和一些细节。听起来我们需要 Image 和 Text。为了使其看起来更整洁，我们需要 StyleSheet 和 View 组件。

```
import React from "react";
import { View, Image, Text, StyleSheet } from "react-native";
```

在 card.js 文件中，我们定义 Card 为一个功能组件，并在文件底部导出它。

```
const Card = () => {
return (
);
};
export default Card;
```

我们的 Card 组件的基本结构将是 View、Image 和 Text 元素。我们需要一个外层<View>容器来容纳标志图像，以及一个内层<View>容器来容纳<Text>项。这个结构将由我们的 Card 组件返回。

```

{ title }
{ details }

```



每个容器、图像和文本都需要某种样式，我们定义了在 Card 组件下的 Styles 对象。让我们从外部容器开始，设置布局样式属性如下：

```
container: {
marginTop: 20,
backgroundColor: "white",
overflow: "hidden",
flex: 1,
borderRadius: 15,
}
```

我们列表视图中的每张卡片都会使用`marginTop`属性定义填充。我将其设置为 20，但你可以随意尝试并看看效果如何，以及你更喜欢哪种外观。背景为白色，以便使比萨店名称和城市更加醒目。默认情况下，`overflow`属性有两个选项，“visible”和“hidden”。`hidden`将确保图像不会遮挡我们设置为 15 的圆角。最后，`flex`将控制卡片元素沿轴的放置位置.^(³⁴)

图像是卡片元素的重要组成部分，我们希望容器宽度为 100%，并将高度设置为 250 点。

```
logo: {
width: "100%",
height: 250,
}
```

文本元素应居中，并带有一些填充，如下所示：

```
inner: {
padding: 20,
flex: 1,
justifyContent: "center",
width: "100%",
height: 100,
}
```

卡片元素的标题和详细信息属性在概念上将与我们在 ListView 组件中拥有的相同。然而，我们可以尝试其他颜色和`fontSize`属性。请随意尝试颜色、大小和字体。

```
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

我们将`{logo}`、`{title}`和`{details}`作为属性传递给 Card 组件。

```
const Card = ({ logo, title, details }) => {
//code
}
```

Image 组件对尺寸和源非常敏感，正如你可能从之前的示例中回忆的那样。比萨店的标志将以 URI 的形式提供，我们需要在图像源关键字中包含“uri”。

```

您可以在`cards.js`文件中看到整个 Card 组件，如图 6-18 所示。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig18_HTML.jpg](img/492392_1_En_6_Fig18_HTML.jpg)

图 6-18
card.js 文件中的 Card 组件

我们将 Card 组件导入到`function_list_view.js`中，并将其放置在`<FlatList>`元素内部。

```
import Card from "./shared/card";
```

所有比萨店属性都将作为属性传递给 Card 组件。这个 Card 组件将替换我们之前在`<FlatList>`中使用的`<Text>`标签。

```

我将在`<SafeAreaView>`元素内部使用`<View>`标签包裹`<FlatList>`组件。确保将 View 组件导入到`function_list_view.js`文件中。对于新的`<View>`容器，我们将使用填充和灰色颜色设置样式如下：

```
container: {
backgroundColor: "#eeeeee",
padding: 20,
}
```

最后，为了在列表屏幕中为卡片腾出一些空间，我将移除所有元素，如比萨饼的`<Image>`和带有“Pizza vs. Pizza App”的`<Text>`标签。同样，对于不再使用的样式属性，请随意删除它们。《FlatList》将是我们的 ListView 组件的主要元素，如图 6-19 所示。

![../images/492392_1_En_6_Chapter/492392_1_En_6_Fig19_HTML.jpg](img/492392_1_En_6_Fig19_HTML.jpg)

图 6-19
FlatList 元素渲染 Card 组件

在本章中，我们回答了“如何从 Django 项目检索数据并在移动平台上渲染它”的问题。本章是另一个例子，说明使用 Django 和构建 RESTful API 结构可以为开发者提供使用任何前端技术的能力。我希望到现在你已经感受到了 Django 作为后端的力量和多功能性。除了 CRUD 操作之外，Django 将是一个执行任何数据分析、数据处理、机器学习和自动化的绝佳平台，利用 Python 的力量。

在下一章中，我们将探索创建操作，并了解我们如何从用户那里接收数据并将其发送到后端。

脚注

7. 组装多功能移动应用程序

在前一章中，我们已经实现了移动应用程序的检索部分。在这里，我们将学习如何发送 POST 请求并将图像附加到我们的记录中。我们将一步一步地进行，并讨论从捕获传入数据到表单和其他第三方解决方案以帮助我们处理和验证信息的整个过程。创建新记录是任何 Web 应用程序的基本部分。除此之外，图像是任何新记录的重要组成部分，尤其是对于移动用户。我们将分解到处理移动平台中图像的最小元素。最后，我们将查看 Django REST 中的身份验证选项。

输入数据
在我们使用 POST 请求将数据发送到数据库之前，我想向您解释如何在移动设备上获取用户输入。为此任务，我们将使用 React Native 组件 TextInput。TextInput 具有许多属性。在这里，我们将讨论基本属性。如果您计划为生计构建移动应用程序，了解所有这些属性并阅读[`reactnative.dev/docs/textinput`](https://reactnative.dev/docs/textinput)上的文档将是一个好主意。

正如您可能从第 5 章中回忆的那样，我们有抽屉组件 ScreenA。目前它没有任何操作，我们可以用它来练习 TextInput。

导航到 screenA.js 文件并导入基本的 React Native 组件。准备好在前进过程中更新导入列表，以包含新组件。

```
import { StyleSheet, Image, SafeAreaView, TextInput, Text } from "react-native";
```

我们将 ScreenA 类组件重写为函数表达式。稍后，我们将更改此组件的名称以反映代码的目的，但到目前为止 ScreenA 名称将起作用。在 ScreenA 组件内部，我们将使用 SafeAreaView，以确保所有元素都保持在 iPhone 刘海下方。在`<SafeAreaView>`标签内，我们放置 TextInput 元素如下：

```
const ScreenA = () => {
return (
);
};
```

对于 TextInput 组件，我们将使用最简单的样式，只是为了使其在屏幕上可见。

在 ScreenA 组件下方，我们定义一个 styles 对象，并设置以下属性为 textBox 属性：

```
const styles = StyleSheet.create({
textBox: {
marginTop: 200,
height: 40,
borderColor: "gray",
borderWidth: 1,
marginRight: 20,
marginLeft: 20,
},
});
```

确保将样式绑定到 TextInput，以便应用样式：

```



如果你现在在模拟器上运行这个抽屉组件，你会在屏幕中央看到一个空白的边框框。我们需要添加一些基本属性来开始。我们的最终目标是让用户具备在新的披萨店上记录信息的技术能力。在构建包含所有字段的表单之前，让我们看看单个字段输入是如何工作的。首先，我们学习如何获取地点的名称。`TextInput`组件自带内置功能。让我们利用这些功能。在`TextInput`组件中，我们传递了`placeholder`属性，设置为“Pizzeria。”`autoCapitalize`默认设置为“none”、“sentences”、“words”和“characters”。我认为我们应该将名称中的所有单词都大写。将`autoCapitalize`设置为“words”。我们将`autoCorrect`功能设置为 false。`autoCorrect`的作用是检查输入的拼写。你可能已经注意到，对于名称，自动更正功能表现得有点奇怪。很可能是披萨店名称不在字典中。为了避免因为一个特殊名称或品牌而让用户抓狂，我们会关闭自动更正。

```

最后，iPhone 模拟器和 Android 模拟器会渲染一个带有占位符“Pizzeria”的空提示（图 7-1)。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig1_HTML.jpg](img/492392_1_En_7_Fig1_HTML.jpg)

图 7-1
iPhone 和 Android 渲染的`TextInput`元素

你可以尝试一下，在`TextInput`元素中输入一些内容。问题是我们将如何获取这些文本，以便以后使用。好吧，如果你想设置一些值并在以后使用它们，这听起来像是状态，对吧？在函数组件中，我们必须使用`useState`钩子。去导入它从“react”：

```
import React, { useState } from "react";
```

为了使用这个钩子，我们需要定义一个包含两个值的数组。第一个是我们试图分配值的变量名，第二个值应以“set”开头，以将值设置到变量中。我会用“pizzeria”作为变量。

```
const [pizzeria, setPizzeria] = useState(" ");
```

`useState`钩子将有一个空字符串作为默认值。当我们开始输入一些内容时，文本将被设置为值，并存储在“pizzeria”变量中。`useState`钩子将由`onChangeText`处理程序触发。在`<TextInput>`标签内添加此处理程序`onChangeText={(text) => setPizzeria(text)}`。

如果我们想看到这个效果，我们可以在输入上方插入一个`<Text>`元素。

```
{pizzeria}

```

我已经添加了一些样式，使输出可见。试试看，在提示框中输入一些内容，你将立即在屏幕上看到这段文本呈红色（图 7-2)。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig2_HTML.jpg](img/492392_1_En_7_Fig2_HTML.jpg)

图 7-2
使用`useState`钩子将`TextInput`组件中输入的文本渲染到屏幕上

这将是我们的表单中每个字段背后的想法。使用`TextInput`并定义一个`useState`钩子。然后我们需要验证字段，如果用户以错误格式输入数据，则引发错误。你可能会说，这太麻烦了，肯定有更好的方法。是的，有另一种方法。有用于 React 表单和字段验证的第三方库。我正在谈论 Formik 和 Yup。

使用 Formik 和 Yup 的表单

Formik 是 React 开发者处理表单的流行选择。我肯定会推荐你访问他们的网站：[`formik.org`](https://formik.org)。他们有大量的有用信息。在下面的示例中，我们将看到 Formic 如何获取用户的输入，然后使用 Yup 验证传入的数据。使用 npm 命令，安装 Formik 和 Yup。

```
npm install formik -- save
npm install yup -- save
```

对于我们的表单，我们需要一个提交按钮。让我们更新我们的导入并添加一个`Button`组件。现在，我们需要导入 Formik 和 Yup。

```
import { StyleSheet, SafeAreaView, TextInput, Button, Text } from "react-native";
import { Formik } from "formik";
import * as Yup from "yup";
```

在`ScreenA`组件中，删除`useState`钩子。同时，从导入中删除`useState`钩子。我们不再需要它。剧透一下，Formik 自带自己的钩子。我们用来查看`TextInput`框是否正常工作的文本元素也可以删除。相反，将开头的`<Formik>`和结尾的`</Formik>`标签放入`return()`中，紧随`<SafeAreaView>`之后。现在，我将使用两个输入，pizzeria 和 city。不要让你被许多代码行压倒。你必须理解，为了使 Formik 执行其任务，它至少需要三个成分：

1.  `initialValues`（我们在其中初始化输入值）

2.  `onSubmit`（我们想对这些值做什么）

3.  带有提交按钮的`TextInput`

我们从`initialValues`开始。这很简单；只需列出所有字段值并将它们定义为空字符串，然后作为对象传递。

```

接下来，我们将定义`onSubmit`为一个函数，该函数将接受值并在一个警告消息中显示它们。

```
 {
alert(JSON.stringify(values, null, 2));
}}
>
```

最后但同样重要的是，在`<Formik>`开头和结尾标签之间，我们创建一个函数，在提交时将处理我们的传入值。这个函数需要一个带有输入字段的 JSX，并且它们都必须作为一个元素包裹。我们可能会使用`<View>`组件，或者有时人们会使用空的 div 标签。在这个函数中，我们定义 Formik 的`handleChange`、`handleSubmit`和`values`。除了事件处理程序外，它们将获取并提交值。我们之前已经拥有的`TextInput`元素可以再次使用。我们只需要复制它并将它们移动到空的`<>`标签中。我会只设置必要的属性。一个用于 pizzeria，另一个用于 city。从逻辑上讲，我们还需要在它们下面有一个提交按钮。作为最后的润色，我将样式中的`marginTop`值更改为 50。

```
{({ handleChange, handleSubmit, values }) => (

)}
```

在你输入披萨店名称和城市后，然后点击提交按钮，iPhone 模拟器将渲染一个警告消息，显示我们在表单字段中输入的值（图 7-3)。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig3_HTML.jpg](img/492392_1_En_7_Fig3_HTML.jpg)

图 7-3
显示我们在表单字段中输入的值的警告消息

正如你记得的，在本书的第二章中，我们定义了 Pizzeria 模型。我们对字段非常具体。我们将字段设置为可以接受的具体字符数，并确定`pizzeria_name`为必填字段。在现实生活中，人们总是犯错误，可能会不小心跳过一个字段。或者，这种情况经常发生，以错误的格式输入值。总之，我们在将数据发送到数据库之前需要验证输入。你不想因为有人无意中错过了一个字段而使 POST 请求被拒绝。正如我经常说的，一个好的开发者会引导用户。使用 Yup 库验证数据非常容易。对于 Formik，Yup 将是最佳选择。
你可以使用 Django 项目中的`models.py`文件作为参考，使用 Yup 方法实现 Pizzeria 模型相同的验证格式。
在我们的`<Formik>`元素内部，我们可以使用 Yup.object()函数定义`validationSchema`。你可以在这里参考所有 Yup 选项：[`www.npmjs.com/package/yup`](https://www.npmjs.com/package/yup%253FactiveTab%253Dreadme)。

为了将披萨店名称成功发送到服务器，它必须是一个最多 200 个字符的字符串。否则，我们必须引发错误消息：“必须少于 200 个字符。”我们可以设置的最小值是三个字符，验证消息为：“必须至少 3 个字符。”根据我们的 Django 模型，披萨店名称是必填的。基于这一点，我们将添加 Yup 的`required`方法，以确保用户已输入披萨店名称的值。



```
const validationSchema = Yup.object().shape({
pizzeria: Yup.string().max(200, '必须少于 200 个字符').min(3, '必须至少 3 个字符').required('必填'),
})
```

城市输入格式将非常接近比萨店。但根据我们的模型，它可以是空的，并且可能包含 400 个字符。我可能应该先查看世界地图，看看是否有这么长的城市名。

```
city: Yup.string().max(400, '必须少于 400 个字符').min(3, '必须至少 3 个字符')
```

最后，我们需要将此对象传递给<Formik>组件。

```
validationSchema={validationSchema}
```

并包含带有错误信息的<Text>标签。应该将 errors 变量添加到我们用于 TextInput 字段的参数列表中。还有一件事，让我们将`color: "red"`添加到样式，并将其作为`error`属性传递。

```
const ScreenA = () => {
const validationSchema = Yup.object({
pizzeria: Yup.string().max(200, '必须少于 200 个字符').min(3, '必须至少 3 个字符').required('必填'),
city: Yup.string().max(400, '必须少于 400 个字符').min(3, '必须至少 3 个字符'),
})
return (
{
alert(JSON.stringify(values, null, 2));
}
validationSchema={validationSchema}
>
{({ handleChange, handleSubmit, values, errors }) => (
{errors.pizzeria}
{errors.city}
)}
);
};
error:{
color: "red"
}
```

现在，如果用户故意或意外地留空比萨店字段，我们的应用将显示一个红色的错误消息，就像你在图 7-4 中看到的那样。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig4_HTML.jpg](img/492392_1_En_7_Fig4_HTML.jpg)

图 7-4
Yup 显示错误消息

我们刚才的例子完美地说明了 Formik 和 Yup 如何帮助我们进行表单和数据验证。在我们进行 POST 请求之前，我想重构这段代码。我将把这个文件分成三个模块，使组件更简洁。将有一个实际组件，我认为是时候将 ScreenA 重命名为 AddPizzeria 了。然后应该有一个单独的文件用于 validationSchema。我们需要验证许多字段，这可能会变得混乱和难以理解。此外，我们还需要添加很多代码来进行样式设计。

根据我们的新命名约定，我们需要将 ScreenA 重命名为 AddPizzeria，包括文件名本身。我将把这个文件命名为 addPizzeria.js.^(³⁵)。不要忘记将 App.js 中的所有 ScreenA 实例更改为 AddPizzeria，并将导入替换为 addPizzeria from “./src/screens/drawer/addPizzeria.js”;。紧挨着新命名的 addPizzeria.js，在 drawer 目录中创建两个用于样式的文件，addPizzeria_styles.js (图 7-5)和 addPizzeria_valid.js。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig5_HTML.jpg](img/492392_1_En_7_Fig5_HTML.jpg)

图 7-5
我们将 screenA.js 文件重命名为 addPizzeria.js，并在 drawer 目录中添加了 addPizzeria_styles.js 和 addPizzeria_valid.js

接下来，在 addPizzeria 组件上方导入这些 addPizzeria_styles.js 和 addPizzeria_valid.js 文件。

```
import styles from "./addPizzeria_styles"; import validationSchema from "./addPizzeria_valid";
```

在 addPizzeria_styles.js 中，导入

```
import { StyleSheet } from "react-native";
import validationSchema from "./addPizzeria_valid";
```

并定义样式对象的架构；不要忘记在 addPizzeria_styles.js 文件的底部导出它。

```
const styles = StyleSheet.create({
//code
});
export default styles;
```

在这里，我们需要为以下属性定义样式属性：container、image、title、textBox、error 和 addButton。到现在，你可能已经猜到了，设计不是我的强项，所以我邀请你探索字体、大小和颜色。

到现在，处理 Image 组件应该很简单，因为我们已经在本书的很多章节中讨论过它了。Image 组件需要 height 和 width 属性。

```
image: {
width: 200,
height: 200,
},
```

错误文本和输入提示将如下所示：

```
error: {
color: "red",
fontSize: 18,
marginBottom: 7,
fontWeight: "600",
paddingLeft: 20,
},
textBox: {
borderColor: "#CCCCCC",
borderTopWidth: 1,
borderBottomWidth: 1,
height: 50,
fontSize: 25,
paddingLeft: 20,
paddingRight: 20,
},
```

让我提醒你，Button 组件在 Android 上将以按钮的形式渲染，所以这个样式适用于 Android 平台。

```
addButton: {
borderWidth: 1,
borderColor: "#007BFF",
backgroundColor: "#007BFF",
padding: 15,
},
```

最后，我们将所有元素包裹在一个 container View 中。我们将颜色设置为白色，并通过 width 和 height 确保覆盖 100%的屏幕。

```
container: {
justifyContent: "center",
backgroundColor: "#ffffff",
width: "100%",
height: "100%",
},
```

你可以在图 7-6 中看到样式对象。确保你删除了 addPizzeria.js 底部的旧`styles`对象。否则，它会与从 addPizzeria_styles.js 导入的样式冲突。

好的，让我们转到 addPizzeria_valid.js 文件。在顶部，我们需要导入 Yup：

```
import * as Yup from "yup";
```

将我们的 validationSchema 从 addPizzeria.js 移动到 addPizzeria_valid.js，并根据 models.py 中的 Pizzeria 模型添加所有其他字段。现在，我们将跳过`logo_image`字段，因为对于图像，我们将创建一个特殊组件。此外，我们不需要包含一个活动字段；它将默认设置为 True 值。

根据我们对 pizzeria 和 city 字段所做的工作，你理解了 Yup 验证背后的原理。但你是如何验证电话号码或网站地址的呢？我们可以使用正则表达式，就像我们在 Django 模型中所做的那样。为此，我们需要为电话和网站定义正则表达式模式。

```
const phone = /^((\\+[1-9]{1,4}[ \\-]*)|(\\([0-9]{2,3}\\)[ \\-]*)|([0-9]{2,4})[ \\-]*)*?[0-9]{3,4}?[ \\-]*[0-9]{3,4}?$/;
const website = /^((https?):\/\/)?(www.)?[a-z0-9]+(\.[a-z]{2,}){1,3}(#?\/?[a-zA-Z0-9#]+)*\/?(\?[a-zA-Z0-9-_]+=[a-zA-Z0-9-%]+&?)?$/;
```

对于所有字段，我们将使用 string()方法，即使是对于 zip_code。我们需要一个字符串数据类型来发送 POST 请求。电子邮件是任何表单中必不可少的信息。幸运的是，Yup 提供了一个特殊的 email()验证器方法，我们将使用它来验证电子邮件字段。

```
const validationSchema = Yup.object({
pizzeria: Yup.string()
.max(200, "必须少于 200 个字符")
.min(3, "必须至少 3 个字符")
.required("必填"),
street: Yup.string()
.max(400, "必须少于 400 个字符")
.min(3, "必须至少 3 个字符"),
city: Yup.string()
.max(400, "必须少于 400 个字符")
.min(3, "必须至少 3 个字符"),
state: Yup.string()
.max(2, "必须正好 2 个字符")
.min(2, "必须正好 2 个字符"),
zip_code: Yup.string()
.max(5, "必须正好 5 位数字")
.min(5, "必须正好 5 位数字"),
website: Yup.string().matches(website, "请输入正确的网址"),
phone_number: Yup.string().matches(phone, "电话号码无效"),
description: Yup.string().max(500, "必须少于 500 个字符"),
email: Yup.string().email("无效的电子邮件"),
});
```

根据 React 指南，我们需要在 addPizzeria_valid.js 文件的底部导出`validationSchema`。你可以在图 7-6 中看到 addPizzeria_valid.js 的最终版本。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig6_HTML.jpg](img/492392_1_En_7_Fig6_HTML.jpg)

图 7-6
drawer 目录中的 addPizzeria_styles.js 和 addPizzeria_valid.js



在清理完 addPizzeria.js 文件中的样式和验证模式后，我们将更容易集中精力处理 TextInput 字段。我们共有九个 TextInput 字段，将来还需要附加一个图片。为了确保所有这些字段都能很好地适应任何 iPhone 或 Android 模型的屏幕，我们将使用 React Native 组件 ScrollView。它有点类似于 FlatList。用户将能够滚动浏览元素。通常，ScrollView 会应用于更小的列表，少于 100 项。我们拥有的元素少于 100 个，因此 ScrollView 对我们来说是一个完美的选择。导入 ScrollView 组件。

```
import {TextInput,
Button,
Text,
Image,
ScrollView,
SafeAreaView,
} from "react-native";
```

我们的 AddPizzeria 组件的基本结构如下所示：

```
const AddPizzeria = () => {
return (
{({ handleChange, handleSubmit, values, errors }) => (
)}
)
}
```

<SafeAreaView> 将使用来自我们的 addPizzeria_styles.js 文件的 style={styles.content}。在 <Formik> 开启标签内，我们将定义所有初始值并将它们全部设置为字符串。在 JSON.stringify 中，将 2 替换为 9，这是我们传递的值的数量。

```
{
alert(JSON.stringify(values, null, 9));
}}
validationSchema={validationSchema}
>
```

作为一个占位符，我们将使用我们旧的披萨饼图片，并将其放置在 <ScrollView> 标签内的第一个元素中。它没有居中是可以的。我们现在需要默认图片，稍后它将被图像选择器组件替换。

```

每个 TextInput 组件都将具有与我们的 `initialValues` 列表中的不同值相同的属性。
我们在 <Formik> 的开头定义了 `initialValues`。所有 TextInputs 都共享相同的 `style={styles.textBox}`，并且在每个输入下方，我们将放置一个带有错误信息的 <text> 元素。您可以以此为例，将其用作所有 TextInput 字段的模板。最终的文件将类似于图 7-7 和图 7-8。

```
{errors.street}
```

在我们使用 Axios 实现 POST 请求之前，我们需要通过一个警告消息测试我们的表单（图 7-7 和图 7-8）。输入您最喜欢的披萨店名称和地址，以检查您的表单是否工作正常。AddPizzeria 组件非常集中，以下是从 addPizzeria.js 文件中的代码：

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig8_HTML.jpg](img/492392_1_En_7_Fig8_HTML.jpg)

图 7-8
addPizzeria.js 文件的后半部分和 Android 模拟器渲染的包含我刚刚输入的信息的警告消息

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig7_HTML.jpg](img/492392_1_En_7_Fig7_HTML.jpg)

图 7-7
addPizzeria.js 文件的前半部分和 iPhone 模拟器渲染的包含我刚刚输入的信息的警告消息

```
import {
SafeAreaView,
ScrollView,
TextInput,
Button,
Image,
Text
} from "react-native";
import { Formik } from "formik";
import styles from "./addPizzeria_styles";
import validationSchema from "./addPizzeria_valid";
const AddPizzeria = () => {
return (
 {
alert(JSON.stringify(values, null, 9));
}}
validationSchema={validationSchema}
>
{({ handleChange, handleSubmit, values, errors }) => (
{errors.pizzeria}
{errors.street}
{errors.city}
{errors.state}
{errors.zip_code}
{errors.website}
{errors.phone_number}
{errors.description}
{errors.email}
)}
)
}
export default AddPizzeria;
```

将数据发送到 API
我们已经成功从表单中提取了数据，现在我们可以将其打包并发送到数据库。我所说的“打包”是什么意思？我建议使用 FormData 对象，并将输入的值设置为模型字段。我们将使用模型字段作为键，并编译一个要随 POST 请求发送的对象。FormData 通常用于发送带有附件的表单。使用 FormData 对象，Axios post() 方法将设置头为“content-type”:”multipart/form”。“multipart/form”是结构 POST 请求本身的数据编码方法之一。我们需要使用“multipart/form”是因为稍后我们将为表单附加一个图片。

为了执行我们的 POST API 调用，我们将在 AddPizzeria 组件的返回方法上方定义一个新的函数 handleSubmit。
在 handleSubmit 函数内部，我们将通过 `client` 使用 Axios 实例并编译 FormData 对象。handleSubmit 函数的结构将如下所示：

```
const handleSubmit = (values) =>{
const data = new FormData();
client.post(//API call)
}
```

一些开发者更喜欢为 API 客户端和 onSubmit 处理器之间创建一个特殊的文件层。我们在这里不会创建多个文件，只是为了使过程尽可能清晰易懂。

为了编译 FormData 对象，我们需要定义一个变量并将其分配给 FormatData() 函数。

```
const data = new FormData();
```

FormData 函数将初始化一个新的对象，我们可以将键和值追加到该对象中。

```
const data = new FormData();
data.append("pizzeria_name", values.pizzeria);
data.append("street", values.street);
data.append("city", values.city);
data.append("state", values.state);
data.append("zip_code", values.zip_code);
data.append("website", values.website);
data.append("phone_number", values.phone_number);
data.append("pizzeria_name", values.pizzeria);
data.append("description", values.description);
data.append("email", values.email);
```

我们现在将跳过一个图像字段。如果没有传入图像，我们将在 Django 模型中有一个默认的图像。

为了执行 post() 请求，我们需要传递一个用于创建视图的 URL 和数据。Django URL 需要使用“/create/”扩展来设置新的 Pizzeria 对象。

```
client
.post("/create/", data)
.then(function (response) {
console.log(response);
})
.catch(function (response) {
console.log(response);
});
```

在完成 handleSubmit 函数后，您需要将其传递给 onSubmit 处理器。替换警告消息和之前使用的所有其他代码；以下是更新后的 AddPizzeria 组件：

```
const AddPizzeria = () => {
const handleSubmit = async (values) =>{
const data = new FormData();
data.append("pizzeria_name", values.pizzeria);
data.append("street", values.street);
data.append("city", values.city);
data.append("state", values.state);
data.append("zip_code", values.zip_code);
data.append("website", values.website);
data.append("phone_number", values.phone_number);
data.append("description", values.description);
data.append("email", values.email);
client
.post("/create/", data)
.then(function (response) {
console.log(response);
})
.catch(function (response) {
console.log(response);
});
};
return (
{({ handleChange, handleSubmit, values, errors }) => (
{errors.pizzeria}
{errors.street}
{errors.city}
{errors.state}
{errors.zip_code}
{errors.website}
{errors.phone_number}
{errors.description}
{errors.email}
)}
)
}
```

我们几乎完成了。然而，为了成功获取我们的数据，Django REST 框架需要解析它。Django REST 框架附带四种不同的解析器：JSONParser、FormParser、MultiPartParser 和 FileUploadParser.^(³⁶)。我们使用“multipart/form-data”编码方法在移动应用中需要使用 MultiPartParser。

为了在 Django 项目的 views.py 文件中使用 MultiPartParser，我们需要从 `rest_framework.parsers` 导入它。

```
from rest_framework.parsers import MultiPartParser
```



将以下内容添加到我们的 PizzeriaCreateAPIView 作为 parser_classes。

```
class PizzeriaCreateAPIView(generics.CreateAPIView):
parser_classes = [MultiPartParser]
queryset = Pizzeria.objects.all()
serializer_class = PizzeriaDetailSerializer
```

确保 views.py 文件已保存，并且后端开发者的服务器正在运行。在我们的 AddPizzeria 界面中输入新信息，然后点击提交按钮（图 7-9）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig9_HTML.jpg](img/492392_1_En_7_Fig9_HTML.jpg)

图 7-9
带有 FormData 对象的 POST 请求

为了确保对象已发布，重新加载 iPhone 或 Android 模拟器，并在运行在 127.0.01:8000 服务器上的浏览器中检索记录（图 7-10）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig10_HTML.jpg](img/492392_1_En_7_Fig10_HTML.jpg)

图 7-10
使用 API POST 请求创建新记录

使用图像
我们可以抓取输入文本并将其发送到服务器，但图像怎么办？将图像上传到服务器的过程需要三个步骤。首先，我们需要获取访问移动设备上照片的权限。其次，我们需要从保存照片的相册中选择一张图像。第三，通过 POST API 调用传输照片的 URI。
第一部分听起来需要大量的编码；然而，Expo 框架附带了许多有用的功能，如 FaceDetector、GoogleSignIn、ImagePicker 等。在我们的情况下，ImagePicker 将有助于解决前两个步骤。ImagePicker 可能是 Expo 最受欢迎的功能之一。您绝对应该查看文档（[`docs.expo.io/versions/v38.0.0/sdk/imagepicker/`](https://docs.expo.io/versions/v38.0.0/sdk/imagepicker/)）。在那里，您将找到一个关于如何使用 ImagePicker 的非常信息丰富的视频。

ImagePicker 是一个独立的组件，我们需要安装它。

```
expo install expo-image-picker
```

在我们的 React Native pizzavspizza_app 中，我们有一个名为 ScreenB 的组件，目前什么也不做。我们可以使用它来练习图像选择。在 ScreenB 组件上方，从 expo-image-picker 包中导入所有内容。

```
import * as ImagePicker from "expo-image-picker";
```

ImagePicker 提供了一些方法，可以帮助我们获取访问手机相册的权限。为了解决这个问题，我们需要使用 requestCameraRollPermissionAsync() 方法。此方法将返回布尔值。如果为 true，则我们可以访问手机的相册文件夹。^(³⁷) 获取权限类似于调用 API。我们会创建一个函数并在 useEffect 钩子中调用它。稍后，为了保存照片的 URI，我们需要 useState 钩子。确保您已导入 hooks。

```
import React, { useEffect, useState } from "react";
```

我们可以将 ScreenB 组件重写为一个函数表达式，以与其他组件保持一致。在 return 上面，声明 getPermission 函数。由于 requestCameraRollPermissionAsync() 是一个异步方法，我们的 getPermission 函数应该有 async/await 关键字。

```
const ScreenB = () => {
const getPermission = async () => {};
return (
Screen B
);
};
```

在 getPermission 函数内部，我们将调用 requestCameraRollPermissionAsync()，这将要求用户授予权限。如果用户选择不授予我们的应用程序此权限，则我们会提出一个合理的警报请求权限。

```
const getPermission = async () => {
const { status } = await ImagePicker.requestCameraRollPermissionsAsync();
if (status !== "granted") {
alert("Enable camera roll permissions");
}
};
```

调用 getPermission 函数的正确位置是在 useEffect 钩子中。

```
useEffect(() => {
getPermission();
}, []);
```

我可能听起来像是一个破旧的唱片，但不要忘记在 useEffect 钩子的第二个参数中使用一个空数组。如果您导航到抽屉中的 ScreenB，它应该请求访问您的照片权限（图 7-11）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig11_HTML.jpg](img/492392_1_En_7_Fig11_HTML.jpg)

图 7-11
移动应用程序请求访问相册权限

在生产环境中，Expo 将被应用程序名称替换。此外，此权限已保存，如果您以后想更改它，您可以在设置中这样做。如果由于某些原因您拒绝此请求，则会弹出“启用相册权限”警报，您需要通过更改手机设置来授予权限。

下一步是使用 ImagePicker 抓取图像。这项任务可以使用 launchImageLibraryAsync() 方法完成。launchImageLibraryAsync() 返回 `{cancelled : true}` 或 `{cancelled : false}`。如果用户没有选择任何内容，则返回 `{cancelled : true}`。但是，如果用户选择了一张照片，则我们会收到图像、uri、宽度、高度、exif 和 base64。然后我们可以使用 useState 钩子保存 URI。让我们从钩子开始，并使用变量 `photo` 保存我们的对象。

```
const [photo, setPhoto] = useState();
```

现在我们可以定义一个选择照片的函数。使用我们之前的经验，使用 try 语句会很明智。如果用户选择照片并且一切顺利，则我们将图像 URI 设置为 photo 变量；否则，弹出警报消息。

```
const selectPhoto = async () => {
try {
const result = await ImagePicker.launchImageLibraryAsync();
if (!result.cancelled) setPhoto(result.uri);
} catch (error) {
alert("Error, try again");
}
};
```

我们将在这个按钮的点击事件上调用此函数。为了看到这个函数的作用，我们需要渲染所选择的图像。为此，我们需要将 Button 和 Image 组件添加到我们的导入中。

```
import { StyleSheet, View, Text, Button } from "react-native";
```

将新组件投入使用。我将用 <Button> 替换旧的 <Text> 组件。OnPress 处理程序将调用 selectPhoto 函数。

```

如果抓取图像，则 URI 将设置为 photo，并可以使用 <Image> 组件进行渲染。 确保已导入 Image 组件。

```

请记住，Image 组件需要 width 和 height 属性。我们需要将它们添加到样式对象中。

```
photo: {
width: 400,
height: 400,
}
```

尝试这个“选择图像”按钮。iPhone 模拟器带有预设的图像，您可以选择一个。Android 模拟器没有图像。我们可以看到 ImagePicker 组件在两者上都能正常工作（图 7-12）。 在这里，您可以查看我们对 ScreenB 组件所做的所有更改以及 ImagePicker 的完整解决方案。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig12_HTML.jpg](img/492392_1_En_7_Fig12_HTML.jpg)

图 7-12
ImagePicker 组件从相册中选取图像

```
import React, { useEffect, useState } from "react";
import { StyleSheet, View, Image, Button } from "react-native";
import * as ImagePicker from "expo-image-picker";
const ScreenB = () => {
const [photo, setPhoto] = useState();
const getPermission = async () => {
const { status } = await ImagePicker.requestCameraRollPermissionsAsync();
if (status !== "granted") {
alert("Enable camera roll permissions");
}
};
useEffect(() => {
getPermission();
}, []);
const selectPhoto = async () => {
try {
const result = await ImagePicker.launchImageLibraryAsync();
if (!result.cancelled) setPhoto(result.uri);
} catch (error) {
alert("Error, try again");
}
};
return (



);
};
const styles = StyleSheet.create({
center:{
flex:1,
justifyContent:"center",
alignItems:"center"
},
title:{
fontSize:36,
marginBottom:16,
},
photo: {
width: 400,
height: 400,
},
})
export default ScreenB;
```

我们初始计划中的第一步获取权限和抓取图片已完成。最后一步，将图片上传到服务器，可以分成两部分：构建一个可重用组件，并在添加披萨店表单或应用中的任何其他位置使用该组件。

我们可以在 screenB.js 文件中重构现有代码，并将其保存为可重用组件。在存放可重用和共享组件的 `shared` 文件夹中，创建一个新文件 photo.js（图 7-13）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig13_HTML.jpg](img/492392_1_En_7_Fig13_HTML.jpg)

图 7-13
在共享目录中创建新的 photo.js 文件以存储可重用的 PhotoPicker 组件

在 photo.js 文件中，我将声明一个新的组件 PhotoPicker。PhotoPicker 的名字暗示这是一个 Expo ImagePicker 组件的包装器。在文件顶部，我们需要导入必要的模块。它与 screenB.js 文件中使用的类似，只是没有 useState 钩子。我们将在 AddPizzeria 组件中使用这个钩子。

```
import React, { useEffect } from "react";
import { View, StyleSheet, Image } from "react-native";
import * as ImagePicker from "expo-image-picker";
const PhotoPicker = () => {
return;
};
export default PhotoPicker;
```

按照前一个示例中的逻辑，我们需要获取权限以访问相册并选择照片。我将从 screenB.js 文件中复制 getPermission 函数并在 useEffect 钩子中调用它。

```
const getPermission = async () => {
const { status } = await ImagePicker.requestCameraRollPermissionsAsync();
if (status !== "granted") {
alert("Enable camera roll permissions");
}
};
useEffect(() => {
getPermission();
}, []);
```

紧接着，我们可以从 screenB.js 文件中复制并粘贴 selectPhoto 函数到 photo.js 文件。

```
const selectPhoto = async () => {
try {
const result = await ImagePicker.launchImageLibraryAsync();
if (!result.cancelled) setPhoto(result.uri);
} catch (error) {
alert("Error, try again");
}
};
```

对于这个组件，我们需要设置一个简单的样式对象。使用 StyleSheet 组件，我们将创建这个对象，包含两个属性，container 和 img。container 将提供颜色并将元素定位在中心。img 属性将提供尺寸并使传入的图片圆角化。到目前为止，一切都与之前所做的类似。PhotoPicker 是一个可重用组件，它将接受一个图像 URL 作为 props。我们可以将其定义为 photo。这个 photo 将由我们的组件返回或渲染。但是，如果没有选择图片怎么办？我们如何标记这个字段？我们可以像之前一样放置一个临时占位符。这次，我们可以使用 Expo 的图标。Font Awesome 图标通过 @expo/vector-icons 库提供，并且它包含在 Expo 中。在这里，你可以找到所有图标的列表：[`icons.expo.fyi`](https://icons.expo.fyi)。

这里，我将使用一个简单的图片图标。我们需要在文件顶部导入图标库，然后我们可以使用图标组件。

```
import { SimpleLineIcons } from "@expo/vector-icons";
```

使用条件渲染，我们可以返回以下语句，用 <View> 标签包裹，因为一个 React 组件只能返回一个容器。

```
return (
{photo == "" ? (
) : (
)}
);
```

借助 React 条件渲染，我们可以创建 if 和 else 情景，并根据某些条件显示组件。如果您想了解规则和语法，请访问 React 文档：[`https://reactjs.org/docs/conditional-rendering.html`](https://reactjs.org/docs/conditional-rendering.html)。在那里，您可以找到并练习许多示例。

如果没有照片，URI 将作为空字符串返回，然后返回一个带有大小和颜色 props 的图片图标。否则，它将渲染选定的图片，并将变量 photo 传递 URI。这是我的 PhotoPicker 组件的代码：

```
import React, { useEffect } from "react";
import { View, StyleSheet, Image } from "react-native";
import * as ImagePicker from "expo-image-picker";
import { SimpleLineIcons } from "@expo/vector-icons";
const PhotoPicker = ({photo}) => {
const getPermission = async () => {
const { status } = await ImagePicker.requestCameraRollPermissionsAsync();
if (status !== "granted") {
alert("Enable camera roll permissions");
}
};
useEffect(() => {
getPermission();
}, []);
const selectPhoto = async () => {
try {
const result = await ImagePicker.launchImageLibraryAsync();
if (!result.cancelled) setPhoto(result.uri);
} catch (error) {
alert("Error, try again");
}
};
return (
{photo == "" ? (
) : (
)}
);
};
const styles = StyleSheet.create({
container: {
alignItems:"center",
backgroundColor: "white"
},
img:{
width: 100,
height: 100,
marginTop: 20,
marginBottom: 20,
overflow: "hidden",
borderRadius:10,
},
})
export default PhotoPicker;
```

如果您想测试它，我们需要将 PhotoPicker 组件导入到 addPizzeria.js 文件中。

```
import PhotoPicker from "../components/shared/photo.js";
```

并用 <PhotoPicker photo={“”}/> 组件替换 <Image> 元素，将空字符串作为 props 传递。您可以看到我们的默认图标就在表单字段上方，替换了旧的披萨图片（图 7-14）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig14_HTML.jpg](img/492392_1_En_7_Fig14_HTML.jpg)

图 7-14
PhotoPicker 组件渲染默认图片图标

我们的任务是点击那个图片图标，从相册中选择照片。当我们选择正确的照片时，我们将将其保存在 useState 钩子中，并将 URI 添加到数据对象中。

为了使我们的图标可点击，我们将使用 React Native TouchableWithoutFeedback 组件。文档保证这是一个“广泛且未来证明的触摸输入处理方式”^(³⁸) ——这正是我们需要的。

在 photo.js 文件中导入它。

```
import { View, StyleSheet, Image, TouchableWithoutFeedback } from "react-native";
```

我们将用 <TouchableWithoutFeedback> 标签包裹 <View> 容器，并使用事件处理器 onPress。OnPress 处理器将调用我们还需要定义的 onPress 函数。

```
return (
{photo == "" ? (
) : (
)}
);
```

关于 onPress 函数，按下时会发生什么？作为我们计划的一部分，我们需要调用 selectPhoto 函数。但是，用户可能会改变主意；然后我们需要给用户另一个机会再次选择照片。
之前，我们使用简单的 JavaScript alert 函数来查看输入如何工作。这次，我们需要使用 React Native Alert Core 组件。它与 alert 函数有什么不同？首先，它带有按钮，你可以做出选择。此外，由于它是一个原生组件，它将是 React 项目中最有效的选择。

将 Alert 添加到我们的导入列表中。

```
import {
View,
StyleSheet,
Image,
TouchableWithoutFeedback,
Alert,
} from "react-native";
```

我们的 onPress 函数将有两个选项：如果没有选择照片，你可以使用 selectPhoto() 选择一个；如果有照片，Alert 会询问你是否想用另一张照片替换它。肯定回答将再次触发 selectPhoto 函数。

```
const onPress = () => {
if (photo == "") selectPhoto();
else
Alert.alert("Photo", "Would you like to use another photo? ", [
{ text: "Yes", onPress: () => selectPhoto() },
{ text: "No, keep it!" },
]);
};
```

在我们进行测试之前，我们需要在 selectPhoto 函数中替换 setPhoto。我们曾将 setPhoto 作为 useState 钩子的一部分使用，但在这里我们没有使用它。我们将用 onPressPhoto 函数替换 setPhoto。



```
const selectPhoto = async () => {
try {
const result = await ImagePicker.launchImageLibraryAsync();
if (!result.cancelled) onPressPhoto(result.uri);
} catch (error) {
alert("Error, try again");
}
};
```

OnPressPhoto  会帮助我们将 URI 设置为 AddPizzeria 组件中的 useState 钩子，我们会在 PhotoPicker 组件中使用它作为 props。

```
const PhotoPicker = ({ photo, onPressPhoto }) => {
//code
}
```

在这里，你可以看到完全更新并准备好工作的 PhotoPicker 组件。

```
import React, { useEffect } from "react";
import { View, StyleSheet, Image, TouchableWithoutFeedback, Alert } from "react-native";
import * as ImagePicker from "expo-image-picker";
import { SimpleLineIcons } from "@expo/vector-icons";
const PhotoPicker = ({ photo, onPressPhoto }) => {
const getPermission = async () => {
const { status } = await ImagePicker.requestCameraRollPermissionsAsync();
if (status !== "granted") {
alert("Enable camera roll permissions");
}
};
useEffect(() => {
getPermission();
}, []);
const selectPhoto = async () => {
try {
const result = await ImagePicker.launchImageLibraryAsync();
if (!result.cancelled) onPressPhoto(result.uri);
} catch (error) {
alert("Error, try again");
}
};
const onPress = () => {
if (photo == "") selectPhoto();
else
Alert.alert("Photo", "Would you like to use another photo? ", [
{ text: "Yes", onPress: () => selectPhoto() },
{ text: "No, keep it!" },
]);
};
return (
{photo == "" ? (
) : (
)}
);
};
const styles = StyleSheet.create({
container: {
alignItems:"center",
backgroundColor: "white"
},
img:{
width: 100,
height: 100,
marginTop: 20,
marginBottom: 20,
overflow: "hidden",
borderRadius:10,
},
});
export default PhotoPicker;
```

为了传递 onPressPhoto，我们需要切换到 AddPizzeria.js 文件并导入 useState 钩子。

然后，在 AddPizzeria 组件中定义 useState 钩子，或者你可以从 screenB.js 文件中复制粘贴它。

```
const [photo, setPhoto] = useState("");
```

更新 <PhotoPicker> 组件，并添加 onPressPhoto props（图 7-16）。

```
 setPhoto(uri)} />
```

在 AddPizzeria 屏幕上，如果你按下那个图片图标，iPhone 模拟器会选择一张照片（图 7-15）。如果你再次按下，你可以用相册中的另一张照片替换图像。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig15_HTML.jpg](img/492392_1_En_7_Fig15_HTML.jpg)

图 7-15
在 AddPizzeria 表单中选择相册中的照片

我们计划的最后一步是将照片的 URI 与数据对象一起发送到服务器。AddPizzeria 组件中的 handleSubmit 函数调用 `http://127.0.0.1:800/create/` URL，这会在 Django 项目的 views.py 文件中调用 PizzeriaCreateAPIView。相应地，PizzeriaCreateAPIView 从 serializers.py 中的 PizzeriaDetailSerializer 服务。显然，PizzeriaDetailSerializer 缺少我们想要用来上传新披萨店标志的 `logo_image` 字段。让我们修复这个问题，并将 `logo_image` 插入到 PizzeriaDetailSerializer 字段中。

```
class PizzeriaDetailSerializer(serializers.ModelSerializer):
update = serializers.SerializerMethodField()
delete = serializers.SerializerMethodField()
pizzeria_images = ImageSerializer(many=True, required=False)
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
'logo_image',
'active',
'update',
'delete',
'pizzeria_images',
]
def get_update(self, obj):
return reverse('pizzeria_update', args=(obj.pk,))
def get_delete(self, obj):
return reverse('pizzeria_delete', args=(obj.pk,))
```

现在，切换回 AddPizzeria.js 文件，并在 handleSubmit 函数中，将此字段及其值附加到数据对象中。

```
data.append("logo_image", {
uri: photo,
name: "filename.jpg",
type: "image/jpg",
});
```

除了 URI 本身之外，我还提供了文件名和类型。
我还会将我们的 API 调用包裹在 try 和 except 语句中。使用来自相册的漂亮花朵照片，我将尝试将我最喜欢的 Giordano 地方添加到我们的列表中（图 7-16）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig16_HTML.jpg](img/492392_1_En_7_Fig16_HTML.jpg)

图 7-16
使用 AddPizzeria 表单上传照片

看起来我们已经完成了！但用户如何知道记录已成功创建？为了通知用户，我们将使用 Alert 组件。

为了从内部重新加载应用程序，我们需要使用 NativeModule。更新 addPizzeria.js 中的导入组件列表。

```
import { SafeAreaView, ScrollView, TextInput, Button, NativeModules,Text, Alert } from "react-native";
```

使用 Alert 组件，我们将通知用户记录已成功创建，并在按下时会重新加载应用程序并跳转到主屏幕。我们将把这个代码作为一个单独的函数存储，因为如果我们决定将来更改消息，我们不想弄乱 handleSubmit 函数。我会把这个函数叫做 postedAlert。

```
const postedAlert = () => {
Alert.alert("Success!", "Thank you! ", [
{
text: "Go to main screen",
onPress: () => NativeModules.DevSettings.reload();
},
]);
};
```

如果记录成功发送，我们将在 try 语句中调用这个函数 postedAlert（图 7-17）。在这里，你可以看到 addPizzeria.js 文件的最终版本：

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig17_HTML.jpg](img/492392_1_En_7_Fig17_HTML.jpg)

图 7-17
函数 postedAlert 弹出消息

```
import React, { useState } from "react";
import {
SafeAreaView,
ScrollView,
TextInput,
Button,
NativeModules,
Text,
View,
Image,
Alert,
} from "react-native";
import { Formik } from "formik";
import client from "./../../api/client";
import styles from "./addPizzeria_styles";
import validationSchema from "./addPizzeria_valid";
import PhotoPicker from "../components/shared/photo.js";
const AddPizzeria = ({ navigation }) => {
const [photo, setPhoto] = useState("");
const postedAlert = () => {
Alert.alert("Success!", "Thank you! ", [
{
text: "Go to main screen",
onPress: () => NativeModules.DevSettings.reload(),
},
]);
};
const handleSubmit = async (values) => {
const data = new FormData();
data.append("pizzeria_name", values.pizzeria);
data.append("street", values.street);
data.append("city", values.city);
data.append("state", values.state);
data.append("zip_code", values.zip_code);
data.append("website", values.website);
data.append("phone_number", values.phone_number);
data.append("description", values.description);
data.append("email", values.email);
data.append("logo_image", {
uri: photo,
name: "filename.jpg",
type: "image/jpg",
});
try {
const response = await client.post("/create/", data);
postedAlert();
} catch (error) {
console.log(error);
}
};
return (
{({ handleChange, handleSubmit, values, errors }) => (
setPhoto(uri)} />

{errors.pizzeria}

{errors.street}

{errors.city}

{errors.state}

{errors.zip_code}

{errors.website}

{errors.phone_number}

{errors.description}

{errors.email}

)}
);
};
export default AddPizzeria;
```

你必须理解，用户创建记录后可以做的事情的可能性是无限的，重新加载是最简单的一个。
另一个明显的选项是将用户重定向到“主页”屏幕并更新 useEffect 钩子以返回更新的披萨店列表。或者，也许可以不显示警报消息重定向。我将把它留给你。按下时，警报消息将重新加载我们的应用程序，我们将看到我们新创建的记录（图 7-18）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig18_HTML.jpg](img/492392_1_En_7_Fig18_HTML.jpg)



图 7-18
Django 渲染比萨饼店列表，我们在应用的“首页”屏幕上看到相同的记录

身份验证
我们选择使用 Django 而不是其他任何东西的原因之一是 Django 内置了现代的身份验证工具。您无需使用第三方解决方案或支付身份验证服务费用。Django REST 框架内置基于令牌的 HTTP 身份验证.^(³⁹) 使用此工具，您可以设置视图和操作的权限。例如，只有授权用户才能访问 PizzeriaCreateAPIView 或查看个人信息等。

Authtoken 非常
易于安装和使用。首先，我们需要将“rest_framework.authtoken”添加到 Django 项目的 settings.py 文件中已安装的应用程序列表。

```
INSTALLED_APPS = [
'django.contrib.admin',
'django.contrib.auth',
'django.contrib.contenttypes',
'django.contrib.sessions',
'django.contrib.messages',
'django.contrib.staticfiles',
'corsheaders',
'rest_framework',
'rest_framework.authtoken',
'stores',
]
```

Authtoken 应用程序包含模型，我们需要运行 migrate 命令。

```
python manage.py migrate
```

在模型迁移后，您可以重新启动开发服务器。在安装过程的最后一步，我们需要将 URL 模式添加到 pizzaproject/urls.py 中的主要 URL 分派器。

从 Authtoken 应用程序导入视图并提供 URL 模式（图 7-19）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig19_HTML.jpg](img/492392_1_En_7_Fig19_HTML.jpg)

图 7-19
URL 分派器
pizzaproject/urls.py

```
from rest_framework.authtoken import views
path('api-token-auth/', views.obtain_auth_token)
```

现在是生成令牌的时候了！导航到 127.0.01:8000/admin/。它可能要求您登录。在管理页面上，您应该看到 Auth Token 应用程序和 Tokens 模型。
点击 Tokens，然后在右上角，按“添加令牌”按钮。
然后选择您想要生成令牌的用户，并点击保存。我的数据库目前只有一个超级用户，就是我，所以我将为我自己添加一个令牌。在图 7-20 中，您可以在 Tokens 模型中看到生成的令牌。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig20_HTML.jpg](img/492392_1_En_7_Fig20_HTML.jpg)

图 7-20
Django 管理
Authtoken 已生成令牌

查看令牌和 Authtoken 应用程序的唯一方法是发送 POST 请求。在我们构建前端解决方案之前，我们可以使用 Postman 应用程序 ([`www.postman.com`](https://www.postman.com))。
Postman 是一个用于测试 API 的非常流行的平台。它是免费的，我已在计算机上运行它。如果您不想安装此应用程序，那也行；只需看看图 7-21。再想想，我建议您在计算机上安装这个免费的应用程序，以备您未来的 RESTful 项目使用。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig21_HTML.jpg](img/492392_1_En_7_Fig21_HTML.jpg)

图 7-21
Postman 应用程序
如果您发送带有用户名和密码的 POST 请求，则返回令牌

在 Postman 应用程序中，我们需要提供我们想要击中的 URL。在我们的情况下，它是 `http://127.0.0.1:8000`。
我将更改 Postman 中的设置以使用原始 JSON 输入。
我们的 auth API 需要两个参数，用户名和密码。在原始格式中，我将将它们作为 JSON 字典 {“username”: “art”, “password”:“programwithus123”} 传递。您应使用您的凭据来获取令牌。当 Authtoken 收到正确的凭据后，它将返回令牌，如图 7-21 的底部所示。
此令牌将作为密钥使用。如果您决定锁定某些视图并仅允许经过身份验证的用户调用该 API，则应在 HTTP 请求的头部添加令牌。

让我们在我们的 React Native 应用程序中构建一个登录表单，并根据用户名和密码获取令牌。ScreenC 组件是空的，我们可以用它来构建登录表单。技术上，此 api-token-auth API 调用与其他任何 POST 请求没有区别。
由于我们刚刚完成了整个创建记录的过程，我将稍微快一点，将我们的 AddPizzeria 表单复制到 screenC 文件。

我们将此组件命名为 LoginForm 。复制我们之前使用的 Formik 表单或从头开始创建一个。我们需要两个字段，用户名和密码。
对于我们的登录屏幕，我们需要一个标题。使用 Text 标签，我将创建一个这样的标题：

```
Login to your account
```

并将 <Text> 和表单放置在 <View></View> 标签中。

```
{({ handleChange, handleSubmit, values, errors }) => (
Login to your account

{errors.username}

{errors.password}

)}

```

为了与组件名称保持一致，我们可以将文件本身重命名为 loginForm.js。不要忘记在 App.js 中将旧的 ScreenC 导入替换为 LoginForm 组件。

```
import LoginForm from "./src/screens/drawer/loginForm.js";
```

和

```

此外，validationSchema
和样式将与我们之前使用的非常相似，但我们需要做一些更改。为了加快进程，您可以将 addPizzeria_styles.js 和 addPizzeria_valid.js 复制并重命名为 loginForm_styles.js 和 loginForm_valid.js（图 7-22）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig22_HTML.jpg](img/492392_1_En_7_Fig22_HTML.jpg)

图 7-22
loginForm.js（以前的 screenC）和 drawer 目录中的 loginForm_styles.js 及 loginForm_valid.js

loginForm_valid.js
将具有 validationSchema 但比我们之前使用的要短得多。我们只需要验证用户名和密码。我将向密码字段添加 required() 方法。

```
import * as Yup from "yup";
const validationSchema = Yup.object({
username: Yup.string()
.max(200, "Must be less than 200 characters")
.min(3, "Must be at least 3 characters")
.required("Required"),
password: Yup.string()
.max(400, "Must be less than 400 characters")
.min(3, "Must be at least 3 characters")
.required("Required"),
});
export default validationSchema;
```

loginForm_styles.js 文件继承了大多数样式属性，除了图像。我将添加两个更多属性：container 和 title。标题将用于 <Text> 元素，容器用于 <View>。再次，不要害怕自己尝试样式。

```
import { StyleSheet } from "react-native";
const styles = StyleSheet.create({
error: {
color: "red",
fontSize: 18,
marginBottom: 7,
fontWeight: "600",
paddingLeft: 20,
},
textBox: {
borderColor: "#CCCCCC",
borderTopWidth: 1,
borderBottomWidth: 1,
height: 50,
fontSize: 25,
paddingLeft: 20,
paddingRight: 20,
},
content: {
padding: 20,
backgroundColor: "#ffffff",
width: "100%",
height: "100%",
},
addButton: {
borderWidth: 1,
borderColor: "#007BFF",
backgroundColor: "#007BFF",
padding: 15,
},
container: {
paddingTop: 200,
},
title: {
fontSize: 30,
color: "black",
textAlign: "center",
paddingBottom: 50,
},
});
export default styles;
```

基于我们刚刚做出的更改，我们需要调整 loginForm.js 文件中的导入。




```
import React from "react";
import { TextInput, Button, Text, View, SafeAreaView } from "react-native";
import { Formik } from "formik";
import client from "./../../api/client";
import styles from "./loginForm_styles";
import validationSchema from "./loginForm_valid";
```

我们需要相应地修改`handleSubmit`函数以适应新的表单，并调用“/api-token-auth/” API。为了检查我们是否从 POST 请求中收到了任何令牌，我们将使用简单的 JavaScript `alert()`函数。

```
const handleSubmit = async (values) => {
const data = new FormData();
data.append("username", values.username);
data.append("password", values.password);
try {
console.log(data);
const response = await client.post("/api-token-auth/", data);
alert(response.data.token);
} catch (error) {
console.log(error);
}
};
```

在这里，你可以看到来自`loginForm.js`的代码：

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig23_HTML.jpg](img/492392_1_En_7_Fig23_HTML.jpg)

图 7-23
Django 根据用户名和密码返回认证令牌

```
import React from "react";
import { TextInput, Button, Text, View, SafeAreaView } from "react-native";
import { Formik } from "formik";
import client from "./../../api/client";
import styles from "./loginForm_styles";
import validationSchema from "./loginForm_valid";
const LoginForm = () => {
const handleSubmit = async (values) => {
const data = new FormData();
data.append("username", values.username);
data.append("password", values.password);
try {
console.log(data);
const response = await client.post("/api-token-auth/", data);
alert(response.data.token);
} catch (error) {
console.log(error);
}
};
return (
Login to your account
{({ handleChange, handleSubmit, values, errors }) => (
Login to your account
{errors.username}
{errors.password}
)}
)
);
export default LoginForm;
```

让我们测试我们的`LoginForm`组件。如果我在登录界面上输入用户名和密码，Django 会返回我的令牌。这就是我们在 Postman 应用中之前看到过的相同令牌（图 7-23）。登录信息非常敏感；确保你正确获取它。
如果你想知道用户最初是如何注册的，答案就是遵循我们在`PizzeriaCreateAPIView`中实现的步骤。
第一步，在 Django 项目中，创建一个视图和序列化器作为表单。在 URL 分发器中添加一个新的 API 端点来调用视图。第二步，在 React Native 应用中，编写一个新的组件，包含表单，并使用 Axios 处理 POST 请求。

让我们从`views.py`中的新视图开始。我们可以将其命名为`UserCreateView`。对于`UserCreateView`，我们需要访问 Django 的默认用户模型。我们可以通过`get_user_model`方法来获取这个访问权限。为了展示如何在 Django REST 中使用权限，我们将从`rest_framework`导入权限并允许任何人使用`UserCreateView`视图。

```
from django.contrib.auth import get_user_model
from rest_framework import permissions
```

`UserCreateView`需要一个序列化器。我们还没有一个。稍后，我们需要创建`UserSerializer`。将`UserSerializer`添加到序列化器导入中。

```
from .serializers import (
PizzeriaListSerializer,
PizzeriaDetailSerializer,
UserSerializer
)
```

现在定义`UserCreateView`。首先，它将继承自`generics.CreateAPIView`。我们之前在这本书中讨论过通用视图。

对于模型，我们将使用默认的用户模型。Django 自带一个简单的内置用户模型。如果你需要向用户模型添加更多属性，你可以稍后通过一对一关系扩展它。我们需要指定数据解析器的类型为`MultiPartParser`。这次，我们添加`permission_classes`并将其设置为`AllowAny`。最后，我们将使用`UserSerializer`来接受和验证传入的数据。

```
class UserCreateView(generics.CreateAPIView):
model = get_user_model()
parser_classes = [MultiPartParser]
permission_classes = [permissions.AllowAny]
serializer_class = UserSerializer
```



按照我们的步骤，现在应该是定义 UserSerializer 的时刻，在 serializers.py 文件中。

在序列化器中，我们还需要获取对 User 模型的访问权限；导入 get_user_model。

```
from django.contrib.auth import get_user_model
```

get_user_model 方法将使与 User 模型的通信更加顺畅。我们需要使用它两次，因此我们可以将其保存到变量 UserModel 中。

```
UserModel = get_user_model()
```

UserSerializer 将继承自 ModelSerializer。作为一个安全措施，我们将密码作为一个只写字段。为了验证数据和创建 User 实例，Django REST 推荐使用 create() 和 save() 方法。在 UserSerializer 中，我们将确保用户名和密码字段得到验证和保存。如果创建成功，create 方法将返回一个 User 实例。ModelSerializer 序列化器需要一个模型，我们将提供 UserModel。

```
class UserSerializer(serializers.ModelSerializer):
password = serializers.CharField(write_only=True)
def create(self, validated_data):
user = UserModel.objects.create(
username=validated_data['username']
)
user.set_password(validated_data['password'])
user.save()
return user
class Meta:
model = get_user_model()
fields = [ "username", "password"]
```

您可以在图 7-24 中看到 UserCreateView 和 UserSerializer。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig24_HTML.jpg](img/492392_1_En_7_Fig24_HTML.jpg)

图 7-24
views.py 中的 UserCreateView 和 serializers.py 中的 UserSerializer

最后一步，如您现在所知，是在 URL 分派器中添加一个 URL 模式。这个过程非常合乎逻辑。定义一个视图；创建一个调用该视图的 URL。UserCreateView 的 API 端点将位于我们定义 Authtoken URL 的同一全局 pizzaproject/urls.py 文件中。UserCreateView 定义在 stores/views.py 中，我们需要在 urls.py 中导入它。

```
from stores.views import UserCreateView
```

您可以为您的视图使用任何模式。我认为模式应该是简单且对搜索引擎优化友好的。对于 UserCreateView，我们将使用 “/register/”。

```
path('register/', UserCreateView.as_view(), name="create_user")
```

pizzaproject/urls.py 的最终版本应该看起来像图 7-25 中的那样。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig25_HTML.jpg](img/492392_1_En_7_Fig25_HTML.jpg)

图 7-25
urls.py 文件中创建新用户的 URL 模式

我们的后端部分已经准备好了，我们可以开始前端部分。我们仍然有 screenB.js 文件，其中包含 ScreenB 组件，我们不再需要它。我们可以将 screenB.js 重命名为 regForm.js（图 7-26）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig26_HTML.jpg](img/492392_1_En_7_Fig26_HTML.jpg)

图 7-26
drawer 目录中的 regForm.js（原 screenB.js）

RegForm 组件将与 LoginForm 组件非常相似。我们将从 loginForm.js 中复制所有内容，并将其粘贴到 regForm.js 中。让我们将 LoginForm 替换为 RegForm 组件。不要忘记在 App.js 文件中导入 regForm.js 并将 ScreenB 组件替换为 RegForm。我们可以为 RegForm 组件使用相同的样式和验证模式。我只需将 <Text> 标签中的文本更改为“注册”。

只有一件主要的事情会有所不同，那就是 post() 方法中的 URL 模式。稍后，您可以重构此代码并创建一个可共享的登录和注册表单组件。让我们在 handleSubmit 函数中替换 URL。

```
const handleSubmit = async (values) => {
const data = new FormData();
data.append("username", values.username);
data.append("password", values.password);
try {
console.log(data);
const response = await client.post("/register/", data);
} catch (error) {
console.log(error);
}
};
```

确保您的 RegForm 组件看起来像我代码中的 regForm.js。

```
import React from "react";
import { TextInput, Button, Text, View, SafeAreaView } from "react-native";
import { Formik } from "formik";
import client from "./../../api/client";
import styles from "./loginForm_styles";
import validationSchema from "./loginForm_valid";
const RegForm = () => {
const handleSubmit = async (values) => {
const data = new FormData();
data.append("username", values.username);
data.append("password", values.password);
try {
console.log(data);
const response = await client.post("/register/", data);
} catch (error) {
console.log(error);
}
};
return (
Login to your account
{({ handleChange, handleSubmit, values, errors }) => (
Login to your account
{errors.username}
{errors.password}
)}
)}
export default RegForm;
```

我们可以尝试我们的 RegForm 组件，并在注册屏幕上输入用户名和密码。我使用了我的好朋友 Tim 的名字作为用户名。Programwithus456 是密码。如果我们打开浏览器中的 Django 管理员并导航到 Users 模型，我们就可以看到通过 RegForm 组件创建了一个新用户（图 7-27）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig27_HTML.jpg](img/492392_1_En_7_Fig27_HTML.jpg)

图 7-27
通过 RegForm 组件添加了一个新用户

为了闭合循环并自动化 Django REST 中的生成令牌过程，我们可以在注册时为任何用户分配一个令牌。在 UserSerializer 的 create 方法中，我们将为 Token 模型添加另一个 create 方法。

Python 按顺序运行，我们必须在创建 User 实例之后生成令牌。

```
class UserSerializer(serializers.ModelSerializer):
password = serializers.CharField(write_only=True)
def create(self, validated_data):
user = UserModel.objects.create(
username=validated_data['username']
)
user.set_password(validated_data['password'])
user.save()
new_token = Token.objects.create(user=user)
return user
class Meta:
model = get_user_model()
fields = [ "username", "password"]
```

我们在 UserSerializer 中使用 Token 模型，并需要在 serializers.py 中导入它。

```
from rest_framework.authtoken.models import Token
```

为了测试我的代码，我将注册我的朋友 Tommy，您可以看到系统已自动生成了令牌（图 7-28）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig28_HTML.jpg](img/492392_1_En_7_Fig28_HTML.jpg)

图 7-28
为新用户生成了新的令牌

我们已经在本书中实现了所有主要的 Web 应用操作。其他所有内容都将是我们已经涵盖的内容的变体。为了熟练掌握这些技术，您应该继续在这个项目中工作，或者也许开始一个新的项目来实现新功能并将其风格做到完美。在下一章中，我将向您展示如何将我们的代码部署到实时服务器上，并使其对每个人可访问。我们还将创建两个独立的移动应用程序——一个用于 Apple App Store，另一个用于 Google Play Store。

脚注

8. 生产



为了使我们的后端可访问，我们需要将其部署到服务器上。此外，我们还将为苹果应用商店和谷歌应用商店生成 iOS 应用和 Android 应用。我们将从 Django 部署开始。市场上有很多托管 Django 应用程序的选项：AWS、Heroku 和 A2 托管，仅举几例。对于我的项目，我使用 DigitalOcean。我并不是在这里进行定价分析或深入比较优缺点。我使用 DigitalOcean 的原因很简单：它们位于纽约。我想支持当地社区。此外，DigitalOcean 为新用户提供 100 美元的信用额度，这对于我们的项目来说已经足够了。您需要使用此链接注册以获取此优惠：[`m.do.co/c/7b96bd81f2d1`](https://m.do.co/c/7b96bd81f2d1)。
如果您计划托管大型可扩展项目，您应该进行更深入的研究。我即将使用的部署概念可以转移到任何其他 Linux 平台。在我们部署后端应用程序之后，我们将构建两个独立的应用程序。一个将是苹果应用商店的 iOS 应用，另一个将是谷歌应用商店的 Android 应用。

注意

如果您使用此链接注册，DigitalOcean 将为新用户提供 100 美元的 60 天信用额度：[`m.do.co/c/7b96bd81f2d1`](https://m.do.co/c/7b96bd81f2d1)。

Django 项目部署

注意

为了部署 Django 项目，我将使用 Git 和 GitHub。如果您不熟悉 Git，请查看 Git 基础知识[`git-scm.com/doc`](https://git-scm.com/doc)，并确保它已安装在您的计算机上。Git 是 Xcode 的标准功能。

在开始此过程之前，我们需要为 Django 项目准备部署。首先，我想将 Django 的本地存储应用中的所有 URL 都添加到/api/。正如我们之前讨论的，使用 Django 作为后端的主要优势是灵活性和拥有多个前端选项。通过将所有我们的 API URL 与/api/前缀分组，我们将表明这些端点将服务于 API 端点。同时，如果我们未来需要为 HTML 模板创建 URL，我们将有更多的选择。例如，稍后，我们可能希望为借阅页面使用空白 URL 模式。在主 URL 分发器 pizzaproject/urls.py 中，将/api/路径插入 stores.url 的 urlpatterns。

```
path('api/', include('stores.urls'))
```

如果您稍后想在 Django 项目中创建新应用程序，可以为每个应用程序设置自定义 URL 前缀。
第二，Django 将作为静态文件提供图像、JavaScript 和 CSS 文件。通常，您有两套设置，一套用于开发服务器，这是我们迄今为止一直在使用的，另一套用于生产。转到我们的 Django 项目中的 settings.py 文件，在文件的底部，您可以找到文档链接[`docs.djangoproject.com/en/3.1/howto/static-files/`](https://docs.djangoproject.com/en/3.1/howto/static-files/)。

为了帮助服务器获取对静态文件的访问权限，我们需要提供静态和媒体路径。在主 urls.py 文件中，我们需要导入 settings 和 static 函数。

```
from django.conf.urls.static import static
from django.conf import settings
```

为了使静态函数正常工作，我们需要添加静态文件和媒体文件的路径（图 8-1）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig1_HTML.jpg](img/492392_1_En_8_Fig1_HTML.jpg)

图 8-1
将静态和媒体路径添加到 urlpatterns

```
+ static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
+static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

翻回到 pizzaproject 目录中的 settings.py 文件。我们在第 1 章中讨论了许多设置，您可能还记得在生产模式下，DEBUG 应该设置为 False。

```
DEBUG = False
```

ALLOWED_HOSTS 列表应包含此项目的所有域名和 IP 地址。由于我们还没有，我们可以使用“*”，这意味着项目可以托管在任何域名或 IP 上。出于安全原因，这不是一个好的选择，您应该在获得一个后立即将其替换为域名或 IP 地址。

```
ALLOWED_HOSTS = [ '*' ]
```

在 settings.py 文件的底部，我们需要提供 Django 应该查找静态文件的设置。之前，我们从个人计算机上提供静态文件；现在，我们即将在远程服务器上部署我们的项目，因此静态文件的路径将不同。通常，我有两种选项用于开发和生产模式，并使用 DEBUG 在它们之间切换。当我想要更新我的项目时，我会在我的机器上的本地开发服务器上运行它。为了更快地调试，我将 DEBUG 变量设置为 True，并从我的 Mac 上提供静态文件。当我将代码推送到服务器时，为了安全起见，我将 DEBUG 切换为 False。将 DEBUG 设置为 False 将为静态和媒体文件提供不同的路径。

```
if DEBUG is True:
STATIC_URL = '/static/'
STATICFILES_DIRS = [
Path(BASE_DIR, "/static/")
]
MEDIA_URL = '/media/'
MEDIA_ROOT = Path(BASE_DIR, 'media')
else:
STATIC_ROOT = '/var/www/static/'
STATICFILES_DIRS = [
Path(BASE_DIR, '/var/www/static/')
]
MEDIA_URL = '/media/'
MEDIA_ROOT = Path(BASE_DIR, '/var/www/ /media/')
```

我们还没有在服务器上为静态文件指定确切的路径；因此，目前我使用`STATIC_ROOT = '/var/www/static/'.`
SECRET_KEY 是您项目中的一个非常重要的元素，您不应该让它对除您的团队外任何人可访问。您可以将它保存在一个单独的文件中，然后只需导入它。
部署项目的经典方式是使用 Git。Git 是一个版本控制和跟踪您对代码所做的所有更改的标准工具。如果您经常使用 Git，您就永远不会丢失代码片段。此外，将您的代码保存在远程仓库中以便与您的团队共享可能是个好主意。为此，您可以使用 GitHub 或 Bitbucket。对于这个项目，我创建了一个 GitHub 仓库：[`github.com/programwithus/BookProject`](https://github.com/programwithus/BookProject)。您可以在那里找到我的代码，我将使用它来在服务器上部署我的后端项目。如果我在将来添加了其他内容，如着陆页，您也可以在那里找到它。如果您没有 GitHub 或 Bitbucket 账户，请创建一个。它是免费的。创建一个新的仓库。如果您想精确地跟随我的代码，那么您应该将您的仓库命名为 BookProject。如果您不确定如何创建一个新的仓库，请探索 GitHub 或 Bitbucket；它们有大量的教程，介绍如何开始使用它们的服务和 Git。

我喜欢 GitHub 的一个小地方。当您创建一个新的仓库时，它们会提供一个`.gitignore`文件。这是一个重要的部分，用于将本地虚拟环境和数据库排除在远程仓库之外。如果您在创建仓库时没有获得它，请自己创建一个。只需创建一个新文件，并将其命名为`.gitignore`。确保您在文件名前有那个点。虚拟环境文件、数据库和包含敏感信息的文件不应被带到远程仓库中。我们也不需要在服务器上使用它们。我们将在服务器上初始化虚拟环境和新的数据库。在`.gitignore`文件中，您列出所有您不希望 Git 跟踪并带到远程仓库的文件。至少，将这些文件放在您的.gitignore 文件中。

```
venv/
db.sqlite3
__pycache__/
```

现在让我们回到我们的 Django 项目；在终端或 CMD 中打开它。确保 requirements.txt 文件包含所有已安装的依赖项。

```
pip freeze > requirements.txt
```

还要检查您是否有`.gitignore`文件。在 Mac 上运行`ls`命令或 Windows 上的`dir`时，文件名前的点使其不可见。
您需要使用

```
ls -a
```



在 Mac 上查看所有隐藏文件或运行

```
dir /ah
```

在 MS-DOS 和 Windows 的命令提示符中。

使用以下命令在主文件夹 pizzavspizza 中初始化 Git：

```
git init
```

首先，添加`.gitignore`文件并提交更改。

```
git add .gitignore
git commit -m "gitignore"
```

然后对其他所有文件重复这两个步骤。

```
git add *
git commit -m "initial commit"
```

现在所有文件都已本地保存，我们可以添加远程地址；提供从 GitHub 或 Bitbucket 获取的 repo URL 作为`your_remote_repo_url`。

```
git remote add origin your_remote_repo_url
```

确保已添加。

```
git remote -v
```

执行此命令后，您应该会看到用于获取和推送操作的远程 origin。

最后一步是将您的代码发送到远程仓库。

```
git push origin master
```

执行此命令后，代码应出现在 GitHub 上，您可以在您的仓库中看到它。
现在，是时候在 DigitalOcean 上配置一个 droplet 了。请确保您已注册并可以登录到[`www.digitalocean.com`](https://www.digitalocean.com)。

如果您已登录，则可以在页面顶部看到创建按钮；点击它并选择 droplets。 “创建 Droplets”菜单提供了一组服务器配置选项。我们将使用 Ubuntu Linux，基本最便宜的计划，并且距离最近的数据中心。在我的情况下，将是纽约（图 8-2）。显然，如果您在欧洲或亚洲，您将选择距离您应用程序潜在用户最近的数据中心。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig2_HTML.jpg](img/492392_1_En_8_Fig2_HTML.jpg)

图 8-2
DigitalOcean 上的 Droplet 配置，第 1 部分

为您的服务器选择一个强大的密码和一个简单的主机名。我将使用“`pizza`”作为我的
droplet 的名称，足够简单，不会在以后处理错误输入。我通过艰难的方式学到的一件事是始终备份您的应用程序。我将标记启用备份选项，但对你来说，这将是可选的（图 8-3）。点击创建
Droplet，在一分钟或两分钟后，您应该有一个具有唯一 IP 地址的工作服务器（图 8-4）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig4_HTML.jpg](img/492392_1_En_8_Fig4_HTML.jpg)

图 8-4
DigitalOcean 上的具有唯一 IP 地址的 Droplet Pizza

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig3_HTML.jpg](img/492392_1_En_8_Fig3_HTML.jpg)

图 8-3
DigitalOcean 上的 Droplet 配置，第 2 部分

有了 IP 地址，您可以通过命令行访问您的 droplet。

要连接到 droplet，我们将使用 SSH 协议和您的唯一 IP（您可以在 DigitalOcean 管理页面上找到它，图 8-4）。

```
ssh root@your_IP_adress
```

系统将询问您是否要连接到服务器；键入 yes。这将提示您输入我们在配置 droplet 时创建的密码。

在我们安装 Apache2 服务器、Python 和 Django 之前，我们需要更新 Ubuntu。在您的命令行中，在`root@pizza:~#`后键入以下命令：

```
sudo apt-get update
sudo apt-get upgrade
```

sudo 命令
将赋予您在 Linux 上安装包的超级用户权限，而 apt-get 将简化安装过程。在安装过程中，系统可能会询问您是否要继续；选择“Y”表示是。更新可能需要一些时间；请确保您等待直到看到以`root@pizza:~#`开头的空命令行。

我们需要安装 Git。

```
sudo apt-get install git
```

现在我们需要安装 Apache HTTP 服务器平台。

```
sudo apt-get install apache2
```

当然，我们还需要安装 Python 和虚拟环境。

```
sudo apt-get install python-pip python-virtualenv
```

为了使 Django 和 Apache2 之间的通信更加顺畅，我们需要安装一些 Python 库。其中一些可能会询问您是否要继续；只需选择“Y”选项。



```
sudo apt-get install python-setuptools python-dev build-essential
sudo apt-get install libapache-mod-wsgi-py3
sudo apt-get build-dep python-imaging
sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3
```

Django 需要虚拟环境，因此我们需要创建一个特殊的目录。请注意，Apache 已经建立了一个基础设施，我们需要将我们的项目种子放入 www 文件夹。

```
cd /var/www
mkdir venv && cd venv
```

在 venv 文件夹中，我们将使用 Python3 初始化和激活虚拟环境。

```
virtualenv -p python3 .
source bin/activate
```

Python3 命令后面的点号不是打字错误。它意味着在 venv 文件夹内初始化虚拟环境。如果你的虚拟环境已激活，你可以检查 Python 版本。

```
python - -version
```

如果 Python 版本低于最新的版本，不用担心；我们只需要 Python 3，不管小数点后面的数字是多少。目前，我的显示为 Python 3.6.9。

我们可以从远程仓库克隆代码到服务器。但在那之前，我们可以更新 settings.py 文件以设置静态和媒体路径。现在我们知道了。路径看起来像这样：

```
/var/www/venv/your_remote_repo_name/pizzaproject/static/
```

`/var/www/venv`是我们已经有的。
`your_remote_repo_name`应与 GitHub 或 Bitbucket 上的远程仓库名称匹配。
`pizzaproject`是我们项目的家目录。在未来的项目中，这应该与主项目目录匹配。
`Static`和
`media`目录应放置在服务器上的主项目目录中。我们还没有它们，但我们即将创建它们。

有了这些更新，我的 settings.py 将看起来像这样：

```
if DEBUG is True:
STATIC_URL = '/static/'
STATIC_ROOT = '/static/'
STATICFILES_DIRS = [
Path(BASE_DIR, "static")
]
MEDIA_URL = '/media/'
MEDIA_ROOT = Path(BASE_DIR, 'media')
else:
STATIC_URL = '/static/'
STATIC_ROOT = '/var/www/venv/BookProject/pizzaproject/static/'
MEDIA_URL = '/media/'
MEDIA_ROOT = Path(BASE_DIR, '/var/www/venv/BookProject/pizzaproject/media/')
```

由于更改，我们需要更新我们的远程仓库。运行 git status 命令，你会看到所有修改过的文件都显示为红色。
`git status`
在 git status 之后，你应该会看到`pizzaproject/pizzaproject/settings.py`以红色打印出来。

然后你需要添加所有已更改的文件，可以使用“*”代表所有文件，或者添加一个特定的文件，例如，settings.py。

```
git add *
```

如果你再次运行 git status，你会看到`pizzaproject/pizzaproject/settings.py`的颜色已变为绿色。绿色表示它已被添加，现在 Git 正在跟踪该文件。下一个命令应该是“提交”我们的更改。

```
git commit -m "updates to settings.py"
```

一般来说，commit 命令后面的消息应该反映你提交的更改。稍后，如果你想重置仓库，这个消息将帮助你识别你正在寻找的提交。

在你的电脑上的最后一步是将更改发送到远程仓库。

```
git push origin master
```

在我们更新了远程仓库之后，我们可以将其克隆到服务器上。在激活的虚拟环境 venv 文件夹中，克隆你的远程仓库。

```
git clone you_remote_git_repo
```

如果你想使用我的代码，那么你应该运行

```
git clone https://github.com/programwithus/BookProject.git
```

进入你的项目文件夹；在我的情况下，它是

```
cd BookProject
```

从 requirements.txt 安装所有依赖项。

```
pip install -r requirements.txt
```

对于我们的静态和媒体文件，我们需要在 pizzaproject 目录中创建特殊的文件夹。

```
cd pizzaproject
mkdir static staticfiles media
```

Linux `pwd`命令可以获取文件或文件夹的确切路径。Windows 命令 cd 打印当前目录。

```
/var/www/venv/BookProject/pizzaproject
```

确保这个路径——或者如果你使用不同的命名约定，你的路径——与 settings.py 文件中的路径匹配（图 8-5）。



![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig5_HTML.jpg](img/492392_1_En_8_Fig5_HTML.jpg)

图 8-5
settings.py 中静态文件的最终设置

现在我们需要创建一个数据库和一个超级用户。

```
cd pizzaproject
python manage.py migrate
python manage.py createsuperuser
```

这个步骤与我们在第 1 章节中启动 Django 项目时所做的没有区别。

注意

每次你对项目进行更改并且想要更新服务器上的代码时，你都需要遵循以下步骤：

1.  `git add files-you-want-to-add`（在你的机器上的本地 git 仓库中）

2.  `git commit -m "message"`

3.  `git push origin master`

4.  使用 `ssh root@your-ip` 登录到服务器

5.  `cd /var/www/venv`（进入 venv 目录并激活虚拟环境）

6.  `git pull origin master`（在服务器上的项目目录中运行此命令以从远程仓库获取更新）

7.  `python manage.py collectstatic`（如果你需要更新服务器上的静态文件，请确保你在服务器上的 Django 项目中运行此命令）

8.  `service apache2 restart`

在我们将 Django 项目克隆到服务器之后，我们需要将 Apache 与 WSGI 连接起来。默认情况下，Apache 有一个虚拟主机文件 000-default.conf。我们需要更改配置并将 Apache 指向 pizzaproject 目录中的 wsgi.py。在服务器上的 Nano 或 Vim 文本编辑器中编辑文件真的很困难。我的建议是使用 Sublime、Atom 或 Visual Studio 编译文件，然后将 000-default.conf 中的默认代码替换为你的配置。在 000-default.conf 中，我们需要提供路径并授权访问静态和媒体文件。指定 Python 的版本和路径。最后，将 Apache 指向 wsgi.py 文件。

```
ServerName localhost
ServerAdmin webmaster@localhost
Alias /static /var/www/venv/BookProject/pizzaproject/static

Require all granted

Alias /media /var/www/venv/BookProject/pizzaproject/media

Require all granted

Require all granted

WSGIDaemonProcess home python-path=/var/www/venv/BookProject/pizzaproject/:/var/www/venv/lib/python3.6/site-packages
WSGIProcessGroup home
WSGIScriptAlias / /var/www/venv/BookProject/pizzaproject/pizzaproject/wsgi.py
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined

```

行 /var/www/venv/BookProject/pizzaproject/pizzaproject/wsgi.py 中有 pizzaproject 两次；这不是错误，而是 wsgi.py 文件的正确路径。

复制此代码，确保路径与你的服务器匹配，然后使用 Nano 编辑器，使用以下命令在服务器上打开 000-default.conf 文件：

```
sudo nano /etc/apache2/sites-available/000-default.conf
```

现在用我们的设置替换默认配置；确保使用“Y”保存更改。

我们几乎完成了。最后一步是提供写入数据库的权限。`sudo chown` 是更改文件或文件夹所有权的命令。Chown 代表 change file owner。`sudo chmod 755` 命令将允许每个人读取和执行文件。`sudo chmod 777` 的意思是使文件对所有人都可读、可写和可执行。安全专家可能会争论我们需要将权限限制为特定用户，我会同意他们。然而，在这里，我们使用 777 代码仅仅是因为 Linux 设置超出了本书的范围，我们只是在学习如何在服务器上部署 Django 项目。按照以下命令提供写入和读取数据库的权限。

```
sudo adduser $USER www-data
sudo chown www-data:www-data /var/www/venv/BookProject/pizzaproject
sudo chown www-data:www-data /var/www/venv/BookProject/pizzaproject/db.sqlite3
sudo chmod -R 775 /var/www/venv/BookProject/pizzaproject
```

根据我们的模型，所有比萨店图片都应该存储在媒体目录中的 pizzariaImages 文件夹中；创建 pizzariaImages。

```
cd media
mkdir pizzariaImages
```

然后给予添加图片的权限。

```
sudo chmod 777 /var/www/venv/BookProject/pizzaproject/media/pizzeriaImages
```

我们需要收集静态目录中的所有 HTML、JavaScript 和图片文件。确保你在 manage.py 文件所在的 pizzaproject 目录中，并运行 collectstatic 命令。

```
python manage.py collectstatic
```

最后一步是重新启动 Apache 以使更改生效。

```
service apache2 restart
```

部署后，你应该能够使用 IP 地址在浏览器中打开你的项目。500 错误消息通常意味着 000-default.conf 文件中存在问题。回到 000-default.conf 文件并确保你已经提供了正确的路径。另一种找到错误来源的方法是运行命令 python manage.py check。

目前，我们的应用程序渲染得不多，因为我们创建了一个全新的数据库。所有记录都保留在本地数据库中。你可以登录并创建一些记录，就像我们在第 2 章节中所做的那样。

```
http://your-ip-address/admin/
```

如果你以后想用域名替换 IP 地址，获取一个域名，并使用他们提供的说明将域名指向 IP 地址。你还可以在 DigitalOcean 控制台中找到“添加域名”选项（图 8-4）。

正如我之前提到的，你可以在 `http://pizzavspizza.com/api/`（图 8-6） 找到我的 Django 应用。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig6_HTML.jpg](img/492392_1_En_8_Fig6_HTML.jpg)

图 8-6
已部署到服务器上的 Django 项目

独立应用程序
在这里，我们将我们的前端项目转换为 iOS 和 Android 应用程序。我们的后端在服务器上运行，为了进行 API 调用，我们需要提供一个新的 IP 地址（来自托管提供商，图 8-4）或如果你有一个域名，则使用域名。我将使用 `http://pizzavspizza.com/api/` 作为后端 API。

我们可以在 client.js 文件中简单地用域名替换本地服务器。然而，将后端域名或 IP 设置为环境变量会更好，类似于我们在第 4 章节末尾所做的那样。为了在 React Native 应用程序中实现环境变量，我们需要安装 react-native-dotenv 库。

```
npm install react-native-dotenv
```

导航到 babel.config.js 文件，它位于 App.js 旁边。将 react-native-dotenv 添加到 babel.config.js 文件中的 module.exports 函数，如下所示：

```
module.exports = function (api) {
api.cache(true);
return {
presets: ["babel-preset-expo", "module:react-native-dotenv"],
};
};
```

react-native-dotenv 模块允许你从 `.env` 文件中导入环境变量。在 .gitignore 文件旁边创建 `.env` 和 `.babelrc` 文件（你可以使用 ls -a 命令查看所有隐藏文件）（图 8-7）。如果你在未来的项目中使用私有密钥作为环境变量，请将 `.env` 文件添加到 .gitignore 文件中。这将防止敏感数据从远程仓库中泄露出去。`.babelrc` 文件用于运行我们不希望被 babel 转换的插件和库。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig7_HTML.jpg](img/492392_1_En_8_Fig7_HTML.jpg)

图 8-7
新的 .env 和 .babelrc 文件。要查看所有文件，请使用 ls -a 命令

在 `.env` 文件中，我们将定义 API_URL。

```
API_URL=http://pizzavspizza.com
```

确保没有关闭的“/”。

在 .babelrc 文件中，添加 `"`module:react-native-dotenv`"` 作为插件。

```
{
"plugins": [
["module:react-native-dotenv"]
]
}
```



同样，您可能需要考虑为开发、预发布和生产设置多个环境。然后，您只需创建更多文件，`.env.development`、`.env.staging` 和 `.env.production`。在这本书中，我们将使用 `.env` 文件。

我们客户端.js 文件中的旧 IP 地址可以用来自 `.env` 的导入替换。

```
import axios from "axios";
import { API_URL } from "@env";
export default axios.create({
baseURL: API_URL,
});
```

由于我们所有的 URL 都有一个新的前缀“api”，我们需要更新我们的 ListView 和 AddPizzeria 组件，特别是调用 API 的 Axios 客户端。

让我们更新 ListView 组件在 function_list_view.js 中的 getList 函数，并在 get 方法中传递“/api”。

```
const getList = async () => {
console.log(client);
const response = await client.get("/api");
setData(response.data);
};
```

现在我们可以转到 AddPizzeria 组件，并在 post 方法中添加“api”。同样，所有调用 API 的其他组件都应该更新为 /api/ 前缀。

```
try {
const response = await client.post("/api/create/", data);
postedAlert();
} catch (error) {
console.log(error);
}
```

在将您的应用程序作为独立的 iOS 或 Android 应用程序发布之前，先对其进行测试并在 Expo 上发布是个好主意。我们在第 5 章介绍了在物理设备上运行项目的流程。

注意

在发布您的应用程序之前，请考虑用 CDN（内容分发网络）上的 npm 模块替换已安装的依赖项；这将大大减少您应用程序的大小。

如果您的应用程序在 Expo 上运行且没有错误，^(⁴²)，那么我们可以开始为构建过程设置我们的应用程序。我们将使用 Expo 来构建 iOS 和 Android 应用程序。整个过程在这里有很好的描述：[`https://docs.expo.io/distribution/building-standalone-apps/`](https://docs.expo.io/distribution/building-standalone-apps/)。

我将从 App.js 中的 iOS 和 Android 设置开始。为“ios”添加信息。

```
"ios": {
"supportsTablet": true,
"bundleIdentifier": "com.programwithus.pizzavspizza",
"buildNumber": "1.0.0"
}
```

`bundleIdentifier` 应该使用反向域名命名约定来唯一标识我们在 App Store 中的应用程序。programwithus.com 是我的域名。您应该使用您自己的唯一名称。如果您没有域名，那完全没问题；您可以使用任何唯一的名称。`buildNumber` 是我们上传的版本。每次您上传一个新版本时，都应该增加这个数字。

对于“android”，我们需要提供类似的信息。`Package` 也使用反向域名命名约定，而 `versionCode` 作为应用程序版本。如果由于某种原因您跳过了在 Expo 中运行您的应用程序的互联网部分，请确保在 app.json 文件中（图 8-8）有“name”和“slug”的值。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig8_HTML.jpg](img/492392_1_En_8_Fig8_HTML.jpg)

图 8-8
在 app.json 文件中的最终配置

```
"android": {
"package": "com.programwithus.pizzavspizza",
"versionCode": 1
}
```

最后但同样重要的是应用程序图标。对此有严格的指南。图标应该是一个 1024px x 1024px 尺寸的 png 文件。我们使用 Expo，它负责我们应用程序的各个方面。您只需将正确尺寸的 png 文件放入我们的 React Native 应用程序的 assets 文件夹中。确保您将其命名为 icon.png。我们可能需要为 App Store 和 Google Play Store 生成图标。您可以在 App Icon Generator 资源（[`https://appicon.co`](https://appicon.co)）上免费生成图标。App Icon Generator 会确保您的图像根据当前的 iOS 和 Android 标准进行裁剪和保存。

注意

在将您的应用程序发布到 App Store 或 Play Store 之前，请确保在将项目发布到互联网并在手机上的 Expo 应用程序中运行时没有错误。

iOS 应用程序和 App Store
要构建独立的 iOS 应用程序，您需要注册 Apple 开发者计划 ([`https://developer.apple.com`](https://developer.apple.com)) 并购买 99 美元的年度会员资格。注册过程可能需要几天时间。他们还可能要求您提交您的身份证以验证您的身份。注册过程很简单，当您的注册获得批准时，您就可以开始使用 Expo 构建 iOS 应用程序了。

在 React Native 目录中，运行 Expo build 命令。

```
expo build:ios
```

Expo 会询问您是否想为 App Store 使用 `archive` 选项或使用 `simulator` 在 iOS 模拟器上运行您的应用程序。由于我计划将我的应用程序部署到 Apple App Store，我将选择 `archive`。接下来，它会询问您是否可以访问 Apple App Store。是的，我已经注册了 Apple 开发者计划。然后您需要提供您的 Apple ID 和密码。在所有信息验证完毕后，Expo 会提供生成 Apple 分配证书的选项。我将选择此选项。之后，Expo 会生成 Apple 推送通知服务密钥，除非您想上传自己的文件。我将让 Expo 生成一个新的密钥。同样，对于 Apple Provisioning Profile 也是如此。在完成此过程后，Expo 会将我们的应用程序放入队列（图 8-12）。您可以通过打开终端中可见的 URL 或登录到 Expo.io（图 8-9）来打开 Expo 仪表板，并遵循此流程。如果您急于完成，您始终可以通过将账户升级到每月 29 美元的优先级构建来从免费社区计划切换到优先级构建。您可以在 Expo 账户设置中找到此选项。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig9_HTML.jpg](img/492392_1_En_8_Fig9_HTML.jpg)

图 8-9
您可以在 Expo.io 上监控您的 iOS 应用程序构建状态

构建过程完成后，您可以下载您的 iOS 应用程序作为文件（图 8-9）。我们之前开始的过程已经完成，结果是 iOS 应用程序。

要将您的 iOS 应用程序与全世界分享，提交到 Apple App Store。在 Apple 开发者中，您将找到 App Store Connect 的链接。点击“我的应用程序”按钮，然后点击加号添加新应用程序。App Store Connect 中的新应用程序窗口将要求您提供应用程序的初始信息。SKU 和 Bundle id 最初可能听起来很复杂。对于 SKU，您应该提供 `"bundleIdentifier": "com.programwithus.pizzavspizza"` 的值（图 8-10）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig10_HTML.jpg](img/492392_1_En_8_Fig10_HTML.jpg)

图 8-10
通过 App Store Connect 上传 iOS 应用程序

在 Expo 的帮助下，Bundle id 将会存在；您需要从下拉列表中选择它。将应用程序提交到 Apple App Store 的过程相对简单，App Store Connect 将从这里引导您。

Android 应用程序和 Google Play 商店

如果您已经在 app.json 文件中为 Android 设置了所有必要的设置（图 8-8），那么我们可以转到构建独立的 Android 应用程序部分。在构建 Android 应用程序后，我们可以将其作为文件下载并提交到 Google Play 商店。在我们的 React Native 应用程序的主要文件夹中，运行以下命令

```
expo build:android
```



在执行此命令后，Expo 会为你提供两个选项：`apk`和`app-bundle`。如果你正准备进入生产阶段，那么你应该选择`app-bundle`；然而，如果你只想看看你的应用在 Android 设备上运行的效果，那么请选择`apk`。我将选择`app-bundle`。接下来，Expo 会询问关于 Keystore 的问题。Keystore 是一种加密密钥的系统。你将需要一个 Keystore 来更新你未来的应用。你可以自己生成密钥，或者让 Expo 帮你生成。我将让 Expo 生成我的密钥。这个过程可能会得到一个错误信息。Expo 会要求你安装 JDK。JDK 代表 Java SE 开发工具包，你可以在 Oracle 网站上免费下载它（[`www.oracle.com/java/technologies/javase-jdk11-downloads.html`](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)）。

在 Expo 生成你的密钥后，Android 应用的构建只是时间问题。Expo 会将你的请求放入队列中，如果你打开 Expo 仪表板（图 8-11），就可以看到进度，无论是通过登录到 Expo.io 还是使用你在终端中找到的 URL。目前，在我前面有 69 个 Android 应用在队列中（图 8-12）。如果你很着急，你可以随时将免费社区计划切换到优先构建，如果你每月升级账户 29 美元。你可以在 Expo 账户设置中找到这个选项。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig12_HTML.jpg](img/492392_1_En_8_Fig12_HTML.jpg)

图 8-12
Expo.io 提供了关于你前面在队列中有多少 Android 和 iOS 应用构建的信息

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig11_HTML.jpg](img/492392_1_En_8_Fig11_HTML.jpg)

图 8-11
你可以在 Expo.io 上监控你的 Android 应用构建状态

在 Expo 完成构建你的独立 Android 应用后，你可以从 Expo 构建详情中将其作为文件下载。使用之前在终端中相同的 URL 打开 Expo 构建详情或登录到 Expo.io。我们之前启动的过程已经完成，结果是 Android 应用。

要将你的 Android 应用上传并更新到 Google Play 商店，你需要使用密钥。Expo 为我们生成的 Keystore。要查看它们，请在主 React Native 应用目录中运行以下命令。

```
expo fetch:android:keystore
```

此命令将获取你的 Android 应用的密钥和密码。你还可以在主目录中的`.jks`（`yourAppName.jks`）文件中找到相同的密钥和密码；默认情况下，它将被添加到`.gitignore`文件中。确保你将它们保存在安全的地方。

从技术上讲，我们已经完成了这里的工作；最后一步是将 Android 应用文件上传到 Google Play 商店。你可以在[`https://play.google.com/apps/publish/signup/`](https://play.google.com/apps/publish/signup/)这里创建一个新的开发者账户。Google Play 将要求支付 25 美元的注册费。在成功注册（图 8-13）后，你将能够将你的 Android 应用上传到 Google Play 商店。我们用 App Icon Generator 创建的应用图标在这里会很有用。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig13_HTML.jpg](img/492392_1_En_8_Fig13_HTML.jpg)

图 8-13
Google Play 控制台，你可以在这里上传你的 Android 应用

我们已经来到了这本书的结尾，现在是时候总结一下我们在这次旅程中学到的东西。首先，我想看一下大局。我们开发了一个由 Django 驱动的移动应用。我们涵盖了 Django 的所有主要组件。使用 RESTful 架构，我们创建了后端 Web 应用。我希望到现在为止，你对如何启动你的下一个 Django 项目有了坚实的理解。借助 React 和 React Native，我们设计了三个不同的 UI。第一个 UI 将作为一个桌面 Web 应用运行。iOS 和 Android 将是两个独立的智能手机应用。

这本书的目的是给你一个推动，使用我们在这里学到的现代技术来开发更多酷炫的应用。显然，Django 和 React 将来会发布更多更新，增加更多功能。这就是为什么我认为我的角色是解释这些技术背后的主要概念，并教你如何自己构建酷炫且多功能的应用。不要害怕实验，并关注我们讨论过的官方文档，以构建更复杂的 Web 应用。

脚注

索引

A

absolute_url 属性

AddPizza 组件

AddPizzeria 组件

addPizzeria.js 文件

addPizzeria_styles.js

addPizzeria_valid.js

Admin 应用

Administration Authtoken

admin.site.register 命令

Alert 组件

Alert 消息

Allowed hosts

Android 应用

Android 模拟器

Android 虚拟设备管理器

App.js

App.js React Native

App 商店

ASGI 模块

as_view()方法

异步函数

Async 关键字

Auth 应用

身份验证

create()和 save()方法

Formik 表单

get_user_model 方法

handleSubmit 函数

JavaScript alert()函数

LoginForm

loginForm_styles.js

loginForm_valid.js

regForm.js

required()方法

rest_framework.authtoken

token

URL 分发 pizzaproject/urls.py

URL 模式

UserCreateView

UserCreateView 和 UserSerializer

validationSchema 和 styles

Auth Password Validators

Authtoken 应用

axios.delete()

Axios get 方法

axios.patch()方法

axios.post()方法

B

Babel 工具

后端，pizzavspizza Web 应用

Create View

CRUD 视图，编写

DeleteAPIView

设计，Django 应用

Detail View

模型，定义

UpdateAPIView

URLs，设计

内置命令，React

内置 onChange 事件处理程序

bundleIdentifier

Button 组件

C

Card 组件

Card 元素

Card 列表视图屏幕

Class Component API 调用

命令行界面（CLI）

命令行工具

componentDidMount 方法

componentDidUpdate

Component PizzaUpdate

componentWillUnmount 方法

concat()方法

console.log()

构造函数方法

Contenttypes 应用

CORS_ORIGIN_WHITELIST

createBottomTabNavigator 函数

createDrawerNavigator()函数

create()方法

Create View

跨源资源共享

CRUD 操作

CRUD 视图，编写

D

Delete field

delete()方法

deletePizzeria 方法

DELETE 请求

Delete 视图

部署，Django 项目

设计，Django 应用

DestroyAPIView

详细信息文本

Detail View

DetailView 组件

bind styles

detail screen rendering image

detail screen rendering information

detail_view.js 文件

FlatList 元素渲染图像

FlatList 结构

function_list_view.js

image from db.sqlite3

navigation

detail_view.js

Detail view screen, Mobile app

Django

安装

MVC（模型-视图-控制器）设计模式

python 模块

服务器端 Web 框架

Web 应用

Django REST framework

文档对象模型（DOM）

Drawer 组件

Droplet 配置在 DigitalOcean

DummyData

dummydata.json 文件

E

email()验证器方法

错误文本

事件处理程序

event.preventDefault()

Expo CLI

Expo 客户端，Apple App store

Expo 文档

可扩展标记语言

F

Fetch API with Axios

FlatList 组件

FlatList 元素渲染 Card 组件

外键

FormData 对象

Formik

表单

handleChange

处理表单

handleSubmit 和 values

initialValues

npm 命令

onSubmit

validationSchema

Yup

function App()

Function component API 调用

function_list_view.js

App.js

Card 组件

DetailView 组件

文件创建

Function Component

import TouchableOpacity

ListView 组件

ListView 函数

function map()

G

get_absolute_url

GET 方法

getPermission 函数

getPizzaDetail()

get_user_model 方法



Google Play 商店

H

handleChange 方法

handleSubmit 函数

HTTP 协议

HTTP 请求方法

HTTP 状态码

HyperlinkedModelSerializer 类

I

图像组件

详情屏幕

DetailView 组件

Django REST 提供详情视图

FlatList

logo_image 字段

models.py

URI

图像模型

字段

models.py 文件

元数据

register，admin.py 文件

序列化器

ImagePicker 组件

图像

在添加比萨饼店表单中的相机胶卷

组件

条件渲染

ImagePicker 组件

将 logo_image 放入 PizzeriaDetailSerializer 字段

OnPressPhoto

权限，相机访问

photo.js 文件

PhotoPicker 组件

图片图标

postedAlert 函数

selectPhoto()

上传中

useEffect 钩子

useState 钩子

宽度和高度属性

ImageSerializer

__init__ 模块

iOS 应用程序

iOS 模拟器

J

JavaScript toString()方法

JSX React 表单

K

keyExtractor

密钥存储

L

launchImageLibraryAsync()方法

组件的生命周期

Linux 触摸命令

ListView 组件

list_view.js，类组件

list_view.js 文件

登录表单

loginForm_styles.js

loginForm_valid.js

M

makemigrations 命令

manage.py 文件

命令

命令目录

createsuperuser 命令

目录

Django Admin 索引页面

Django 管理员登录

Django 登录页面

migrate 命令

runserver 命令

消息应用

Meta 类

Metro Bundler

中间件

移动应用程序

卡片列表视图屏幕

类组件 API 调用

详情视图屏幕

函数组件 API 调用

来自 HTTP URL 的图像

网络

屏幕间传递数据

模型，定义

ModelSerializer 序列化器

models.py 文件

模型-视图-控制器（MVC）设计模式

MultiPartParser

N

NavigationContainer

npm run build 命令

npm run eject 命令

npm start 命令

npm test 命令

O

对象关系映射（ORM）

on_delete 参数

onPress 函数

OnPress 处理程序

OnPressPhoto

P, Q

PATCH 方法

PATCH 请求

PhotoPicker 组件

PizzaCreate 组件

PizzaDetail 组件

deletePizzeria 方法

描述字段

PizzaUpdate 组件

“更新”按钮

PizzaForm 组件

内置 onSubmit 处理程序

构造函数

输入信息

pizzeriaform.js

render()方法

PizzaList 组件

属性

pizzeriaslist.js

属性值

render()

render 方法

showPizzeriaDetails 方法

PizzaUpdate 组件

添加事件处理程序

更改我们的属性

组件 PizzaDetail

描述字段

对象作为属性

pizzeriaupdate.js

PizzaDetail 中的 render 方法

pizzavspizza_app 命令

pizzavspizza 目录

PizzeriaCreateAPIView

PizzeriaDestroyAPIView

PizzeriaDetailSerializer

pizzeriaform.js

pizzeria_images 字段

PizzeriaListAPIView

PizzeriaListSerializer

Pizzeria 模型

管理界面

admin.py

JSON 格式

models.py 文件

对象

__str__()方法

PizzeriaRetrieveAPIView

PizzeriaRetrieveUpdateAPIView

pizzeriaslist.js 文件

pizzeriaupdate.js 文件

POST API 调用

postedAlert 函数

Postman 应用

POST 方法

post()请求

Linux pwd 命令

R

React

Babel 工具

内置命令

npm run build

npm run eject

npm start

npm test

内置文件

组件

条件渲染

create-react-app 命令

跨源资源共享

删除视图，组件

设计，前端应用

详情视图

handleChange 方法

安装 Node.js

JavaScript 库

npm 命令

npx 命令

属性

详情组件

借入页面

map()函数

PizzaDetail 组件

PizzaList 组件

单值

状态

更新视图，组件

虚拟 DOM

React 组件

DummyData

文件 pizzeriaslist.js

map()

PizzaList

pizzeriaslist.js

pizzeriaslist.js 文件

从 JSON 渲染数据

render()方法

React 环境变量

React 表单

React Native

alert 核心组件

Android 模拟器

CLI

开发环境，设置

图像组件

iOS 模拟器

导航

SeeReact Navigation

物理设备，项目运行

项目结构

将项目发布到互联网

StyleSheet 组件

文本组件

TouchableWithoutFeedback 组件

视图组件

react-native-dotenv 模块

React Navigation

App.js

按钮组件

App.js 中的组件

createBottomTabNavigator

DetailView 组件

detail_view.js 文件

目录抽屉

安装

ListView 组件

list_view.js 文件

ListView 到 App.js 文件

renderTabComponents

返回函数

SafeAreaView 组件

ScreenA 组件

src/screens 目录

Stack

StyleSheet 组件

过渡模式

更新 ListView 组件

React Navigation 的堆栈导航器

RegexValidator

RegForm 组件

关系数据库

render()方法

renderScreenComponents 函数

renderTabComponents

requestCameraRollPermissionAsync()

required()方法

REST 框架安装

RESTful API

RESTful 架构

RetrieveUpdateAPIView

检索视图

return()函数

reverse()函数

S

SafeAreaView

SECRET_KEY

selectPhoto 函数

向 API 发送数据

SerializerMethodField()

serializers.py 文件

会话应用

setState

settings.py 文件

管理应用

允许的主机

认证应用

认证密码验证器

内容类型应用

CORS 配置

静态文件的最终设置

数据库

已安装的应用程序

消息应用

中间件

密钥

会话应用

静态

静态文件应用

WSGI 应用程序

showComponent 值

showPizzeriaDetails 方法

Stack.Navigator

独立应用程序

静态文件应用

存储应用目录

存储目录

urls.py 文件

string()方法

__str__()方法

StyleSheet 组件

sudo 命令

T

标签导航

文本组件

文本元素

TextInput 组件

TextInput 元素

TextInput 字段

基于令牌的 HTTP 身份验证

UserSerializer 中的 Token 模型

Tokens 模型

TouchableOpacity

TouchableOpacity 组件

TypeScript

U

UpdateAPIView

更新记录

updatePizzeriaDetails 方法

URL 模块

URL 设计

urls.py 文件

pizzaproject 目录

存储应用

存储目录

URL 模式

useEffect

UserCreateView

UserSerializer

useState 钩子

V

验证模式

视图组件

views.py 文件

虚拟设备

W, X

警告消息

Web 服务器网关接口（WSGI）

Y, Z

Yup

email()验证器方法

错误消息

models.py 文件

npm 命令，安装

选项

验证数据

验证传入数据

验证

Yup.object()函数

```

```

```

```

```

```

```

```

```

```

```

```

```
