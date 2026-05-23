# 7. 组装多功能移动应用程序

在前一章中，我们已经实现了移动应用程序的检索部分。在这里，我们将学习如何发送 POST 请求并将图像附加到我们的记录中。我们将一步一步地进行，并讨论从捕获传入数据到表单和其他第三方解决方案以帮助我们处理和验证信息的整个过程。创建新记录是任何 Web 应用程序的基本部分。除此之外，图像是任何新记录的重要组成部分，尤其是对于移动用户。我们将分解到处理移动平台中图像的最小元素。最后，我们将查看 Django REST 中的身份验证选项。

## 输入数据

在我们使用 POST 请求将数据发送到数据库之前，我想向您解释如何在移动设备上获取用户输入。为此任务，我们将使用 React Native 组件 `TextInput`。`TextInput` 具有许多属性。在这里，我们将讨论基本属性。如果您计划为生计构建移动应用程序，了解所有这些属性并阅读 [`reactnative.dev/docs/textinput`](https://reactnative.dev/docs/textinput) 上的文档将是一个好主意。

正如您可能从第 5 章中回忆的那样，我们有抽屉组件 `ScreenA`。目前它没有任何操作，我们可以用它来练习 `TextInput`。

导航到 `screenA.js` 文件并导入基本的 React Native 组件。准备好在前进过程中更新导入列表，以包含新组件。

```
import { StyleSheet, Image, SafeAreaView, TextInput, Text } from "react-native";
```

我们将 `ScreenA` 类组件重写为函数表达式。稍后，我们将更改此组件的名称以反映代码的目的，但到目前为止 `ScreenA` 名称将起作用。在 `ScreenA` 组件内部，我们将使用 `SafeAreaView`，以确保所有元素都保持在 iPhone 刘海下方。在 `<SafeAreaView>` 标签内，我们放置 `TextInput` 元素如下：

```
const ScreenA = () => {
  return (
  );
};
```

对于 `TextInput` 组件，我们将使用最简单的样式，只是为了使其在屏幕上可见。

在 `ScreenA` 组件下方，我们定义一个 `styles` 对象，并设置以下属性为 `textBox` 属性：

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

确保将样式绑定到 `TextInput`，以便应用样式：

```
<TextInput style={styles.textBox} />
```

如果你现在在模拟器上运行这个抽屉组件，你会在屏幕中央看到一个空白的边框框。我们需要添加一些基本属性来开始。我们的最终目标是让用户具备在新的披萨店上记录信息的技术能力。在构建包含所有字段的表单之前，让我们看看单个字段输入是如何工作的。首先，我们学习如何获取地点的名称。`TextInput` 组件自带内置功能。让我们利用这些功能。在 `TextInput` 组件中，我们传递了 `placeholder` 属性，设置为“Pizzeria。”`autoCapitalize` 默认设置为“none”、“sentences”、“words”和“characters”。我认为我们应该将名称中的所有单词都大写。将 `autoCapitalize` 设置为“words”。我们将 `autoCorrect` 功能设置为 false。`autoCorrect` 的作用是检查输入的拼写。你可能已经注意到，对于名称，自动更正功能表现得有点奇怪。很可能是披萨店名称不在字典中。为了避免因为一个特殊名称或品牌而让用户抓狂，我们会关闭自动更正。

```
<TextInput
  style={styles.textBox}
  placeholder="Pizzeria"
  autoCapitalize="words"
  autoCorrect={false}
/>
```

最后，iPhone 模拟器和 Android 模拟器会渲染一个带有占位符“Pizzeria”的空提示（图 7-1)。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig1_HTML.jpg](img/492392_1_En_7_Fig1_HTML.jpg)

图 7-1
iPhone 和 Android 渲染的 `TextInput` 元素

你可以尝试一下，在 `TextInput` 元素中输入一些内容。问题是我们将如何获取这些文本，以便以后使用。好吧，如果你想设置一些值并在以后使用它们，这听起来像是状态，对吧？在函数组件中，我们必须使用 `useState` 钩子。去导入它从“react”：

```
import React, { useState } from "react";
```

为了使用这个钩子，我们需要定义一个包含两个值的数组。第一个是我们试图分配值的变量名，第二个值应以“set”开头，以将值设置到变量中。我会用“pizzeria”作为变量。

```
const [pizzeria, setPizzeria] = useState(" ");
```

`useState` 钩子将有一个空字符串作为默认值。当我们开始输入一些内容时，文本将被设置为值，并存储在“pizzeria”变量中。`useState` 钩子将由 `onChangeText` 处理程序触发。在 `<TextInput>` 标签内添加此处理程序 `onChangeText={(text) => setPizzeria(text)}`。

如果我们想看到这个效果，我们可以在输入上方插入一个 `<Text>` 元素。

```
<Text>{pizzeria}</Text>
```

我已经添加了一些样式，使输出可见。试试看，在提示框中输入一些内容，你将立即在屏幕上看到这段文本呈红色（图 7-2)。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig2_HTML.jpg](img/492392_1_En_7_Fig2_HTML.jpg)

图 7-2
使用 `useState` 钩子将 `TextInput` 组件中输入的文本渲染到屏幕上

这将是我们的表单中每个字段背后的想法。使用 `TextInput` 并定义一个 `useState` 钩子。然后我们需要验证字段，如果用户以错误格式输入数据，则引发错误。你可能会说，这太麻烦了，肯定有更好的方法。是的，有另一种方法。有用于 React 表单和字段验证的第三方库。我正在谈论 Formik 和 Yup。

## 使用 Formik 和 Yup 的表单

Formik 是 React 开发者处理表单的流行选择。我肯定会推荐你访问他们的网站：[`formik.org`](https://formik.org)。他们有大量的有用信息。在下面的示例中，我们将看到 Formic 如何获取用户的输入，然后使用 Yup 验证传入的数据。使用 npm 命令，安装 Formik 和 Yup。

```
npm install formik -- save
npm install yup -- save
```

对于我们的表单，我们需要一个提交按钮。让我们更新我们的导入并添加一个 `Button` 组件。现在，我们需要导入 Formik 和 Yup。

```
import { StyleSheet, SafeAreaView, TextInput, Button, Text } from "react-native";
import { Formik } from "formik";
import * as Yup from "yup";
```

在 `ScreenA` 组件中，删除 `useState` 钩子。同时，从导入中删除 `useState` 钩子。我们不再需要它。剧透一下，Formik 自带自己的钩子。我们用来查看 `TextInput` 框是否正常工作的文本元素也可以删除。相反，将开头的 `<Formik>` 和结尾的 `</Formik>` 标签放入 `return()` 中，紧随 `<SafeAreaView>` 之后。现在，我将使用两个输入，pizzeria 和 city。不要让你被许多代码行压倒。你必须理解，为了使 Formik 执行其任务，它至少需要三个成分：

1.  `initialValues`（我们在其中初始化输入值）
2.  `onSubmit`（我们想对这些值做什么）
3.  带有提交按钮的 `TextInput`

我们从 `initialValues` 开始。这很简单；只需列出所有字段值并将它们定义为空字符串，然后作为对象传递。

```
initialValues={{
  pizzeria: '',
  city: '',
}}
```

接下来，我们将定义 `onSubmit` 为一个函数，该函数将接受值并在一个警告消息中显示它们。

```
onSubmit={values => {
  alert(JSON.stringify(values, null, 2));
}}
>
```

最后但同样重要的是，在 `<Formik>` 开头和结尾标签之间，我们创建一个函数，在提交时将处理我们的传入值。这个函数需要一个带有输入字段的 JSX，并且它们都必须作为一个元素包裹。我们可能会使用 `<View>` 组件，或者有时人们会使用空的 div 标签。在这个函数中，我们定义 Formik 的 `handleChange`、`handleSubmit` 和 `values`。除了事件处理程序外，它们将获取并提交值。我们之前已经拥有的 `TextInput` 元素可以再次使用。我们只需要复制它并将它们移动到空的 `<>` 标签中。我会只设置必要的属性。一个用于 pizzeria，另一个用于 city。从逻辑上讲，我们还需要在它们下面有一个提交按钮。作为最后的润色，我将样式中的 `marginTop` 值更改为 50。

```
{({ handleChange, handleSubmit, values }) => (
  <>
    <TextInput
      style={styles.textBox}
      placeholder="Pizzeria"
      onChangeText={handleChange('pizzeria')}
      value={values.pizzeria}
    />
    <TextInput
      style={styles.textBox}
      placeholder="City"
      onChangeText={handleChange('city')}
      value={values.city}
    />
    <Button onPress={handleSubmit} title="Submit" />
  </>
)}
```

在你输入披萨店名称和城市后，然后点击提交按钮，iPhone 模拟器将渲染一个警告消息，显示我们在表单字段中输入的值（图 7-3)。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig3_HTML.jpg](img/492392_1_En_7_Fig3_HTML.jpg)

图 7-3
显示我们在表单字段中输入的值的警告消息

正如你记得的，在本书的第二章中，我们定义了 Pizzeria 模型。我们对字段非常具体。我们将字段设置为可以接受的具体字符数，并确定 `pizzeria_name` 为必填字段。在现实生活中，人们总是犯错误，可能会不小心跳过一个字段。或者，这种情况经常发生，以错误的格式输入值。总之，我们在将数据发送到数据库之前需要验证输入。你不想因为有人无意中错过了一个字段而使 POST 请求被拒绝。正如我经常说的，一个好的开发者会引导用户。使用 Yup 库验证数据非常容易。对于 Formik，Yup 将是最佳选择。

你可以使用 Django 项目中的 `models.py` 文件作为参考，使用 Yup 方法实现 Pizzeria 模型相同的验证格式。

在我们的 `<Formik>` 元素内部，我们可以使用 `Yup.object()` 函数定义 `validationSchema`。你可以在这里参考所有 Yup 选项：[`www.npmjs.com/package/yup`](https://www.npmjs.com/package/yup%253FactiveTab%253Dreadme)。

为了将披萨店名称成功发送到服务器，它必须是一个最多 200 个字符的字符串。否则，我们必须引发错误消息：“必须少于 200 个字符。”我们可以设置的最小值是三个字符，验证消息为：“必须至少 3 个字符。”根据我们的 Django 模型，披萨店名称是必填的。基于这一点，我们将添加 Yup 的 `required` 方法，以确保用户已输入披萨店名称的值。

```
const validationSchema = Yup.object().shape({
  pizzeria: Yup.string().max(200, '必须少于 200 个字符').min(3, '必须至少 3 个字符').required('必填'),
})
```

城市输入格式将非常接近比萨店。但根据我们的模型，它可以是空的，并且可能包含 400 个字符。我可能应该先查看世界地图，看看是否有这么长的城市名。

```
city: Yup.string().max(400, '必须少于 400 个字符').min(3, '必须至少 3 个字符')
```

最后，我们需要将此对象传递给 `<Formik>` 组件。

```
validationSchema={validationSchema}
```

并包含带有错误信息的 `<Text>` 标签。应该将 `errors` 变量添加到我们用于 `TextInput` 字段的参数列表中。还有一件事，让我们将 `color: "red"` 添加到样式，并将其作为 `error` 属性传递。

```
const ScreenA = () => {
  const validationSchema = Yup.object({
    pizzeria: Yup.string().max(200, '必须少于 200 个字符').min(3, '必须至少 3 个字符').required('必填'),
    city: Yup.string().max(400, '必须少于 400 个字符').min(3, '必须至少 3 个字符'),
  })
  return (
    <Formik
      initialValues={{ pizzeria: '', city: '' }}
      onSubmit={values => {
        alert(JSON.stringify(values, null, 2));
      }}
      validationSchema={validationSchema}
    >
      {({ handleChange, handleSubmit, values, errors }) => (
        <SafeAreaView>
          <TextInput
            style={styles.textBox}
            placeholder="Pizzeria"
            onChangeText={handleChange('pizzeria')}
            value={values.pizzeria}
          />
          <Text style={styles.error}>{errors.pizzeria}</Text>
          <TextInput
            style={styles.textBox}
            placeholder="City"
            onChangeText={handleChange('city')}
            value={values.city}
          />
          <Text style={styles.error}>{errors.city}</Text>
          <Button onPress={handleSubmit} title="Submit" />
        </SafeAreaView>
      )}
    </Formik>
  );
};
styles.error:{
  color: "red"
}
```

现在，如果用户故意或意外地留空比萨店字段，我们的应用将显示一个红色的错误消息，就像你在图 7-4 中看到的那样。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig4_HTML.jpg](img/492392_1_En_7_Fig4_HTML.jpg)

图 7-4
Yup 显示错误消息

我们刚才的例子完美地说明了 Formik 和 Yup 如何帮助我们进行表单和数据验证。在我们进行 POST 请求之前，我想重构这段代码。我将把这个文件分成三个模块，使组件更简洁。将有一个实际组件，我认为是时候将 `ScreenA` 重命名为 `AddPizzeria` 了。然后应该有一个单独的文件用于 `validationSchema`。我们需要验证许多字段，这可能会变得混乱和难以理解。此外，我们还需要添加很多代码来进行样式设计。

根据我们的新命名约定，我们需要将 `ScreenA` 重命名为 `AddPizzeria`，包括文件名本身。我将把这个文件命名为 `addPizzeria.js`。不要忘记将 `App.js` 中的所有 `ScreenA` 实例更改为 `AddPizzeria`，并将导入替换为 `addPizzeria from “./src/screens/drawer/addPizzeria.js”;`。紧挨着新命名的 `addPizzeria.js`，在 `drawer` 目录中创建两个用于样式的文件，`addPizzeria_styles.js` (图 7-5)和 `addPizzeria_valid.js`。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig5_HTML.jpg](img/492392_1_En_7_Fig5_HTML.jpg)

图 7-5
我们将 `screenA.js` 文件重命名为 `addPizzeria.js`，并在 `drawer` 目录中添加了 `addPizzeria_styles.js` 和 `addPizzeria_valid.js`

接下来，在 `addPizzeria` 组件上方导入这些 `addPizzeria_styles.js` 和 `addPizzeria_valid.js` 文件。

```
import styles from "./addPizzeria_styles";
import validationSchema from "./addPizzeria_valid";
```

在 `addPizzeria_styles.js` 中，导入

```
import { StyleSheet } from "react-native";
import validationSchema from "./addPizzeria_valid";
```

并定义样式对象的架构；不要忘记在 `addPizzeria_styles.js` 文件的底部导出它。

```
const styles = StyleSheet.create({
  //code
});
export default styles;
```

在这里，我们需要为以下属性定义样式属性：`container`、`image`、`title`、`textBox`、`error` 和 `addButton`。到现在，你可能已经猜到了，设计不是我的强项，所以我邀请你探索字体、大小和颜色。

到现在，处理 `Image` 组件应该很简单，因为我们已经在本书的很多章节中讨论过它了。`Image` 组件需要 `height` 和 `width` 属性。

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

让我提醒你，`Button` 组件在 Android 上将以按钮的形式渲染，所以这个样式适用于 Android 平台。

```
addButton: {
borderWidth: 1,
borderColor: "#007BFF",
backgroundColor: "#007BFF",
padding: 15,
},
```

最后，我们将所有元素包裹在一个 `container` View 中。我们将颜色设置为白色，并通过 `width` 和 `height` 确保覆盖 100%的屏幕。

```
container: {
justifyContent: "center",
backgroundColor: "#ffffff",
width: "100%",
height: "100%",
},
```

你可以在图 7-6 中看到样式对象。确保你删除了 `addPizzeria.js` 底部的旧 `styles` 对象。否则，它会与从 `addPizzeria_styles.js` 导入的样式冲突。

好的，让我们转到 `addPizzeria_valid.js` 文件。在顶部，我们需要导入 `Yup`：

```
import * as Yup from "yup";
```

将我们的 `validationSchema` 从 `addPizzeria.js` 移动到 `addPizzeria_valid.js`，并根据 `models.py` 中的 `Pizzeria` 模型添加所有其他字段。现在，我们将跳过 `logo_image` 字段，因为对于图像，我们将创建一个特殊组件。此外，我们不需要包含一个活动字段；它将默认设置为 `True` 值。

根据我们对 `pizzeria` 和 `city` 字段所做的工作，你理解了 `Yup` 验证背后的原理。但你是如何验证电话号码或网站地址的呢？我们可以使用正则表达式，就像我们在 Django 模型中所做的那样。为此，我们需要为电话和网站定义正则表达式模式。

```
const phone = /^((\\+[1-9]{1,4}[ \\-]*)|(\\([0-9]{2,3}\\)[ \\-]*)|([0-9]{2,4})[ \\-]*)*?[0-9]{3,4}?[ \\-]*[0-9]{3,4}?$/;
const website = /^((https?):\/\/)?(www.)?[a-z0-9]+(\.[a-z]{2,}){1,3}(#?\/?[a-zA-Z0-9#]+)*\/?(\?[a-zA-Z0-9-_]+=[a-zA-Z0-9-%]+&?)?$/;
```

对于所有字段，我们将使用 `string()` 方法，即使是对于 `zip_code`。我们需要一个字符串数据类型来发送 POST 请求。电子邮件是任何表单中必不可少的信息。幸运的是，`Yup` 提供了一个特殊的 `email()` 验证器方法，我们将使用它来验证电子邮件字段。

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

根据 React 指南，我们需要在 `addPizzeria_valid.js` 文件的底部导出 `validationSchema`。你可以在图 7-6 中看到 `addPizzeria_valid.js` 的最终版本。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig6_HTML.jpg](img/492392_1_En_7_Fig6_HTML.jpg)

图 7-6
drawer 目录中的 `addPizzeria_styles.js` 和 `addPizzeria_valid.js`

在清理完 `addPizzeria.js` 文件中的样式和验证模式后，我们将更容易集中精力处理 `TextInput` 字段。我们共有九个 `TextInput` 字段，将来还需要附加一个图片。为了确保所有这些字段都能很好地适应任何 iPhone 或 Android 模型的屏幕，我们将使用 React Native 组件 `ScrollView`。它有点类似于 `FlatList`。用户将能够滚动浏览元素。通常，`ScrollView` 会应用于更小的列表，少于 100 项。我们拥有的元素少于 100 个，因此 `ScrollView` 对我们来说是一个完美的选择。导入 `ScrollView` 组件。

```
import {TextInput,
Button,
Text,
Image,
ScrollView,
SafeAreaView,
} from "react-native";
```

我们的 `AddPizzeria` 组件的基本结构如下所示：

```
const AddPizzeria = () => {
return (
{({ handleChange, handleSubmit, values, errors }) => (
)}
)
}
```

`<SafeAreaView>` 将使用来自我们的 `addPizzeria_styles.js` 文件的 `style={styles.content}`。在 `<Formik>` 开启标签内，我们将定义所有初始值并将它们全部设置为字符串。在 `JSON.stringify` 中，将 2 替换为 9，这是我们传递的值的数量。

```
{
alert(JSON.stringify(values, null, 9));
}}
validationSchema={validationSchema}
>
```

作为一个占位符，我们将使用我们旧的披萨饼图片，并将其放置在 `<ScrollView>` 标签内的第一个元素中。它没有居中是可以的。我们现在需要默认图片，稍后它将被图像选择器组件替换。

每个 `TextInput` 组件都将具有与我们的 `initialValues` 列表中的不同值相同的属性。
我们在 `<Formik>` 的开头定义了 `initialValues`。所有 `TextInputs` 都共享相同的 `style={styles.textBox}`，并且在每个输入下方，我们将放置一个带有错误信息的 `<text>` 元素。您可以以此为例，将其用作所有 `TextInput` 字段的模板。最终的文件将类似于图 7-7 和图 7-8。

```
{errors.street}
```

在我们使用 `Axios` 实现 POST 请求之前，我们需要通过一个警告消息测试我们的表单（图 7-7 和图 7-8）。输入您最喜欢的披萨店名称和地址，以检查您的表单是否工作正常。`AddPizzeria` 组件非常集中，以下是从 `addPizzeria.js` 文件中的代码：

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig8_HTML.jpg](img/492392_1_En_7_Fig8_HTML.jpg)

图 7-8
`addPizzeria.js` 文件的后半部分和 Android 模拟器渲染的包含我刚刚输入的信息的警告消息

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig7_HTML.jpg](img/492392_1_En_7_Fig7_HTML.jpg)

图 7-7
`addPizzeria.js` 文件的前半部分和 iPhone 模拟器渲染的包含我刚刚输入的信息的警告消息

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
我们已经成功从表单中提取了数据，现在我们可以将其打包并发送到数据库。我所说的“打包”是什么意思？我建议使用 `FormData` 对象，并将输入的值设置为模型字段。我们将使用模型字段作为键，并编译一个要随 POST 请求发送的对象。`FormData` 通常用于发送带有附件的表单。使用 `FormData` 对象，`Axios` `post()` 方法将设置头为 `"content-type":"multipart/form"`。`"multipart/form"` 是结构 POST 请求本身的数据编码方法之一。我们需要使用 `"multipart/form"` 是因为稍后我们将为表单附加一个图片。

为了执行我们的 POST API 调用，我们将在 `AddPizzeria` 组件的返回方法上方定义一个新的函数 `handleSubmit`。
在 `handleSubmit` 函数内部，我们将通过 `client` 使用 `Axios` 实例并编译 `FormData` 对象。`handleSubmit` 函数的结构将如下所示：

```
const handleSubmit = (values) =>{
const data = new FormData();
client.post(//API call)
}
```

一些开发者更喜欢为 API 客户端和 `onSubmit` 处理器之间创建一个特殊的文件层。我们在这里不会创建多个文件，只是为了使过程尽可能清晰易懂。

为了编译 `FormData` 对象，我们需要定义一个变量并将其分配给 `FormatData()` 函数。

```
const data = new FormData();
```

`FormData` 函数将初始化一个新的对象，我们可以将键和值追加到该对象中。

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

为了执行 `post()` 请求，我们需要传递一个用于创建视图的 URL 和数据。Django URL 需要使用 `"/create/"` 扩展来设置新的 `Pizzeria` 对象。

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

在完成 `handleSubmit` 函数后，您需要将其传递给 `onSubmit` 处理器。替换警告消息和之前使用的所有其他代码；以下是更新后的 `AddPizzeria` 组件：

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

我们几乎完成了。然而，为了成功获取我们的数据，Django REST 框架需要解析它。Django REST 框架附带四种不同的解析器：`JSONParser`、`FormParser`、`MultiPartParser` 和 `FileUploadParser`^(³⁶)。我们使用 `"multipart/form-data"` 编码方法在移动应用中需要使用 `MultiPartParser`。

为了在 Django 项目的 `views.py` 文件中使用 `MultiPartParser`，我们需要从 `rest_framework.parsers` 导入它。

```
from rest_framework.parsers import MultiPartParser
```

将以下内容添加到我们的 `PizzeriaCreateAPIView` 作为 `parser_classes`。

```
class PizzeriaCreateAPIView(generics.CreateAPIView):
parser_classes = [MultiPartParser]
queryset = Pizzeria.objects.all()
serializer_class = PizzeriaDetailSerializer
```

确保 `views.py` 文件已保存，并且后端开发者的服务器正在运行。在我们的 `AddPizzeria` 界面中输入新信息，然后点击提交按钮（图 7-9）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig9_HTML.jpg](img/492392_1_En_7_Fig9_HTML.jpg)

图 7-9
带有 `FormData` 对象的 POST 请求

为了确保对象已发布，重新加载 iPhone 或 Android 模拟器，并在运行在 `127.0.01:8000` 服务器上的浏览器中检索记录（图 7-10）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig10_HTML.jpg](img/492392_1_En_7_Fig10_HTML.jpg)

图 7-10
使用 API POST 请求创建新记录

使用图像
我们可以抓取输入文本并将其发送到服务器，但图像怎么办？将图像上传到服务器的过程需要三个步骤。首先，我们需要获取访问移动设备上照片的权限。其次，我们需要从保存照片的相册中选择一张图像。第三，通过 POST API 调用传输照片的 URI。
第一部分听起来需要大量的编码；然而，Expo 框架附带了许多有用的功能，如 `FaceDetector`、`GoogleSignIn`、`ImagePicker` 等。在我们的情况下，`ImagePicker` 将有助于解决前两个步骤。`ImagePicker` 可能是 Expo 最受欢迎的功能之一。您绝对应该查看文档（[`docs.expo.io/versions/v38.0.0/sdk/imagepicker/`](https://docs.expo.io/versions/v38.0.0/sdk/imagepicker/)）。在那里，您将找到一个关于如何使用 `ImagePicker` 的非常信息丰富的视频。

`ImagePicker` 是一个独立的组件，我们需要安装它。

```
expo install expo-image-picker
```

在我们的 React Native `pizzavspizza_app` 中，我们有一个名为 `ScreenB` 的组件，目前什么也不做。我们可以使用它来练习图像选择。在 `ScreenB` 组件上方，从 `expo-image-picker` 包中导入所有内容。

```
import * as ImagePicker from "expo-image-picker";
```

`ImagePicker` 提供了一些方法，可以帮助我们获取访问手机相册的权限。为了解决这个问题，我们需要使用 `requestCameraRollPermissionAsync()` 方法。此方法将返回布尔值。如果为 `true`，则我们可以访问手机的相册文件夹。^(³⁷) 获取权限类似于调用 API。我们会创建一个函数并在 `useEffect` 钩子中调用它。稍后，为了保存照片的 URI，我们需要 `useState` 钩子。确保您已导入 hooks。

```
import React, { useEffect, useState } from "react";
```

我们可以将 `ScreenB` 组件重写为一个函数表达式，以与其他组件保持一致。在 `return` 上面，声明 `getPermission` 函数。由于 `requestCameraRollPermissionAsync()` 是一个异步方法，我们的 `getPermission` 函数应该有 `async/await` 关键字。

```
const ScreenB = () => {
  const getPermission = async () => {};
  return (
    <View>
      <Text>Screen B</Text>
    </View>
  );
};
```

在 `getPermission` 函数内部，我们将调用 `requestCameraRollPermissionAsync()`，这将要求用户授予权限。如果用户选择不授予我们的应用程序此权限，则我们会提出一个合理的警报请求权限。

```
const getPermission = async () => {
  const { status } = await ImagePicker.requestCameraRollPermissionsAsync();
  if (status !== "granted") {
    alert("Enable camera roll permissions");
  }
};
```

调用 `getPermission` 函数的正确位置是在 `useEffect` 钩子中。

```
useEffect(() => {
  getPermission();
}, []);
```

我可能听起来像是一个破旧的唱片，但不要忘记在 `useEffect` 钩子的第二个参数中使用一个空数组。如果您导航到抽屉中的 `ScreenB`，它应该请求访问您的照片权限（图 7-11）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig11_HTML.jpg](img/492392_1_En_7_Fig11_HTML.jpg)

图 7-11
移动应用程序请求访问相册权限

在生产环境中，Expo 将被应用程序名称替换。此外，此权限已保存，如果您以后想更改它，您可以在设置中这样做。如果由于某些原因您拒绝此请求，则会弹出“启用相册权限”警报，您需要通过更改手机设置来授予权限。

下一步是使用 `ImagePicker` 抓取图像。这项任务可以使用 `launchImageLibraryAsync()` 方法完成。`launchImageLibraryAsync()` 返回 `{cancelled : true}` 或 `{cancelled : false}`。如果用户没有选择任何内容，则返回 `{cancelled : true}`。但是，如果用户选择了一张照片，则我们会收到图像、uri、宽度、高度、exif 和 base64。然后我们可以使用 `useState` 钩子保存 URI。让我们从钩子开始，并使用变量 `photo` 保存我们的对象。

```
const [photo, setPhoto] = useState();
```

现在我们可以定义一个选择照片的函数。使用我们之前的经验，使用 `try` 语句会很明智。如果用户选择照片并且一切顺利，则我们将图像 URI 设置为 `photo` 变量；否则，弹出警报消息。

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

我们将在这个按钮的点击事件上调用此函数。为了看到这个函数的作用，我们需要渲染所选择的图像。为此，我们需要将 `Button` 和 `Image` 组件添加到我们的导入中。

```
import { StyleSheet, View, Text, Button } from "react-native";
```

将新组件投入使用。我将用 `<Button>` 替换旧的 `<Text>` 组件。`OnPress` 处理程序将调用 `selectPhoto` 函数。

```
return (
  <View style={styles.center}>
    <Text style={styles.title}>Screen B</Text>
    <Button title="Select Photo" onPress={selectPhoto} />
  </View>
);
```

如果抓取图像，则 URI 将设置为 `photo`，并可以使用 `<Image>` 组件进行渲染。 确保已导入 `Image` 组件。

```
import { StyleSheet, View, Image, Button } from "react-native";
```

请记住，`Image` 组件需要 `width` 和 `height` 属性。我们需要将它们添加到样式对象中。

```
photo: {
  width: 400,
  height: 400,
}
```

尝试这个“选择图像”按钮。iPhone 模拟器带有预设的图像，您可以选择一个。Android 模拟器没有图像。我们可以看到 `ImagePicker` 组件在两者上都能正常工作（图 7-12）。 在这里，您可以查看我们对 `ScreenB` 组件所做的所有更改以及 `ImagePicker` 的完整解决方案。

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
    <View style={styles.center}>
      <Text style={styles.title}>Screen B</Text>
      <Button title="Select Photo" onPress={selectPhoto} />
      {photo && <Image source={{ uri: photo }} style={styles.photo} />}
    </View>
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

我们可以在 `screenB.js` 文件中重构现有代码，并将其保存为可重用组件。在存放可重用和共享组件的 `shared` 文件夹中，创建一个新文件 `photo.js`（图 7-13）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig13_HTML.jpg](img/492392_1_En_7_Fig13_HTML.jpg)

图 7-13
在共享目录中创建新的 photo.js 文件以存储可重用的 PhotoPicker 组件

在 `photo.js` 文件中，我将声明一个新的组件 `PhotoPicker`。`PhotoPicker` 的名字暗示这是一个 Expo `ImagePicker` 组件的包装器。在文件顶部，我们需要导入必要的模块。它与 `screenB.js` 文件中使用的类似，只是没有 `useState` 钩子。我们将在 `AddPizzeria` 组件中使用这个钩子。

```
import React, { useEffect } from "react";
import { View, StyleSheet, Image } from "react-native";
import * as ImagePicker from "expo-image-picker";

const PhotoPicker = () => {
  return;
};

export default PhotoPicker;
```

按照前一个示例中的逻辑，我们需要获取权限以访问相册并选择照片。我将从 `screenB.js` 文件中复制 `getPermission` 函数并在 `useEffect` 钩子中调用它。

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

紧接着，我们可以从 `screenB.js` 文件中复制并粘贴 `selectPhoto` 函数到 `photo.js` 文件。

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

对于这个组件，我们需要设置一个简单的样式对象。使用 `StyleSheet` 组件，我们将创建这个对象，包含两个属性，`container` 和 `img`。`container` 将提供颜色并将元素定位在中心。`img` 属性将提供尺寸并使传入的图片圆角化。到目前为止，一切都与之前所做的类似。`PhotoPicker` 是一个可重用组件，它将接受一个图像 URL 作为 props。我们可以将其定义为 `photo`。这个 `photo` 将由我们的组件返回或渲染。但是，如果没有选择图片怎么办？我们如何标记这个字段？我们可以像之前一样放置一个临时占位符。这次，我们可以使用 Expo 的图标。`Font Awesome` 图标通过 `@expo/vector-icons` 库提供，并且它包含在 Expo 中。在这里，你可以找到所有图标的列表：[`icons.expo.fyi`](https://icons.expo.fyi)。

这里，我将使用一个简单的图片图标。我们需要在文件顶部导入图标库，然后我们可以使用图标组件。

```
import { SimpleLineIcons } from "@expo/vector-icons";
```

使用条件渲染，我们可以返回以下语句，用 `<View>` 标签包裹，因为一个 React 组件只能返回一个容器。

```
return (
  <View style={styles.container}>
    {photo == "" ? (
      <SimpleLineIcons name="picture" size={100} color="gray" />
    ) : (
      <Image source={{ uri: photo }} style={styles.img} />
    )}
  </View>
);
```

借助 React 条件渲染，我们可以创建 `if` 和 `else` 情景，并根据某些条件显示组件。如果您想了解规则和语法，请访问 React 文档：[`https://reactjs.org/docs/conditional-rendering.html`](https://reactjs.org/docs/conditional-rendering.html)。在那里，您可以找到并练习许多示例。

如果没有照片，URI 将作为空字符串返回，然后返回一个带有大小和颜色 props 的图片图标。否则，它将渲染选定的图片，并将变量 `photo` 传递 URI。这是我的 `PhotoPicker` 组件的代码：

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
    <View style={styles.container}>
      {photo == "" ? (
        <SimpleLineIcons name="picture" size={100} color="gray" />
      ) : (
        <Image source={{ uri: photo }} style={styles.img} />
      )}
    </View>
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

如果您想测试它，我们需要将 `PhotoPicker` 组件导入到 `addPizzeria.js` 文件中。

```
import PhotoPicker from "../components/shared/photo.js";
```

并用 `<PhotoPicker photo={""}/>` 组件替换 `<Image>` 元素，将空字符串作为 props 传递。您可以看到我们的默认图标就在表单字段上方，替换了旧的披萨图片（图 7-14）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig14_HTML.jpg](img/492392_1_En_7_Fig14_HTML.jpg)

图 7-14
PhotoPicker 组件渲染默认图片图标

我们的任务是点击那个图片图标，从相册中选择照片。当我们选择正确的照片时，我们将将其保存在 `useState` 钩子中，并将 URI 添加到数据对象中。

为了使我们的图标可点击，我们将使用 React Native `TouchableWithoutFeedback` 组件。文档保证这是一个“广泛且未来证明的触摸输入处理方式”^(³⁸) ——这正是我们需要的。

在 `photo.js` 文件中导入它。

```
import { View, StyleSheet, Image, TouchableWithoutFeedback } from "react-native";
```

## 照片选择器组件

我们将用 `<TouchableWithoutFeedback>` 标签包裹 `<View>` 容器，并使用事件处理器 `onPress`。`onPress` 处理器将调用我们还需要定义的 `onPress` 函数。

```
return (
  <TouchableWithoutFeedback onPress={onPress}>
    <View>
      {photo == "" ? (
        <SimpleLineIcons name="camera" />
      ) : (
        <Image source={{ uri: photo }} style={styles.img} />
      )}
    </View>
  </TouchableWithoutFeedback>
);
```

关于 `onPress` 函数，按下时会发生什么？作为我们计划的一部分，我们需要调用 `selectPhoto` 函数。但是，用户可能会改变主意；然后我们需要给用户另一个机会再次选择照片。

之前，我们使用简单的 JavaScript `alert` 函数来查看输入如何工作。这次，我们需要使用 React Native `Alert` 核心组件。它与 `alert` 函数有什么不同？首先，它带有按钮，你可以做出选择。此外，由于它是一个原生组件，它将是 React 项目中最有效的选择。

将 `Alert` 添加到我们的导入列表中。

```
import {
  View,
  StyleSheet,
  Image,
  TouchableWithoutFeedback,
  Alert,
} from "react-native";
```

我们的 `onPress` 函数将有两个选项：如果没有选择照片，你可以使用 `selectPhoto()` 选择一个；如果有照片，`Alert` 会询问你是否想用另一张照片替换它。肯定回答将再次触发 `selectPhoto` 函数。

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

在我们进行测试之前，我们需要在 `selectPhoto` 函数中替换 `setPhoto`。我们曾将 `setPhoto` 作为 `useState` 钩子的一部分使用，但在这里我们没有使用它。我们将用 `onPressPhoto` 函数替换 `setPhoto`。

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

`OnPressPhoto` 会帮助我们将 URI 设置为 `AddPizzeria` 组件中的 `useState` 钩子，我们会在 `PhotoPicker` 组件中使用它作为 `props`。

```
const PhotoPicker = ({ photo, onPressPhoto }) => {
  //code
}
```

在这里，你可以看到完全更新并准备好工作的 `PhotoPicker` 组件。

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
    <TouchableWithoutFeedback onPress={onPress}>
      <View>
        {photo == "" ? (
          <SimpleLineIcons name="camera" />
        ) : (
          <Image source={{ uri: photo }} style={styles.img} />
        )}
      </View>
    </TouchableWithoutFeedback>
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

## 在 AddPizzeria 组件中集成

为了传递 `onPressPhoto`，我们需要切换到 `AddPizzeria.js` 文件并导入 `useState` 钩子。

然后，在 `AddPizzeria` 组件中定义 `useState` 钩子，或者你可以从 `screenB.js` 文件中复制粘贴它。

```
const [photo, setPhoto] = useState("");
```

更新 `<PhotoPicker>` 组件，并添加 `onPressPhoto` props（图 7-16）。

```
<PhotoPicker photo={photo} onPressPhoto={(uri) => setPhoto(uri)} />
```

在 `AddPizzeria` 屏幕上，如果你按下那个图片图标，iPhone 模拟器会选择一张照片（图 7-15）。如果你再次按下，你可以用相册中的另一张照片替换图像。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig15_HTML.jpg](img/492392_1_En_7_Fig15_HTML.jpg)

图 7-15 在 `AddPizzeria` 表单中选择相册中的照片

## 服务器端处理

我们计划的最后一步是将照片的 URI 与数据对象一起发送到服务器。`AddPizzeria` 组件中的 `handleSubmit` 函数调用 `http://127.0.0.1:800/create/` URL，这会在 Django 项目的 `views.py` 文件中调用 `PizzeriaCreateAPIView`。相应地，`PizzeriaCreateAPIView` 从 `serializers.py` 中的 `PizzeriaDetailSerializer` 服务。显然，`PizzeriaDetailSerializer` 缺少我们想要用来上传新披萨店标志的 `logo_image` 字段。让我们修复这个问题，并将 `logo_image` 插入到 `PizzeriaDetailSerializer` 字段中。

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

现在，切换回 `AddPizzeria.js` 文件，并在 `handleSubmit` 函数中，将此字段及其值附加到数据对象中。

```
data.append("logo_image", {
  uri: photo,
  name: "filename.jpg",
  type: "image/jpg",
});
```

除了 URI 本身之外，我还提供了文件名和类型。

我还会将我们的 API 调用包裹在 `try` 和 `except` 语句中。使用来自相册的漂亮花朵照片，我将尝试将我最喜欢的 Giordano 地方添加到我们的列表中（图 7-16）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig16_HTML.jpg](img/492392_1_En_7_Fig16_HTML.jpg)

图 7-16 使用 `AddPizzeria` 表单上传照片

## 用户通知

看起来我们已经完成了！但用户如何知道记录已成功创建？为了通知用户，我们将使用 `Alert` 组件。

为了从内部重新加载应用程序，我们需要使用 `NativeModule`。更新 `addPizzeria.js` 中的导入组件列表。

```
import { SafeAreaView, ScrollView, TextInput, Button, NativeModules,Text, Alert } from "react-native";
```

使用 `Alert` 组件，我们将通知用户记录已成功创建，并在按下时会重新加载应用程序并跳转到主屏幕。我们将把这个代码作为一个单独的函数存储，因为如果我们决定将来更改消息，我们不想弄乱 `handleSubmit` 函数。我会把这个函数叫做 `postedAlert`。

```
const postedAlert = () => {
  Alert.alert("Success!", "Thank you! ", [
    {
      text: "Go to main screen",
      onPress: () => NativeModules.DevSettings.reload(),
    },
  ]);
};
```

如果记录成功发送，我们将在 `try` 语句中调用这个函数 `postedAlert`（图 7-17）。在这里，你可以看到 `addPizzeria.js` 文件的最终版本：

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig17_HTML.jpg](img/492392_1_En_7_Fig17_HTML.jpg)

图 7-17 函数 `postedAlert` 弹出消息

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
    <SafeAreaView style={styles.container}>
      <Formik
        initialValues={initialValues}
        onSubmit={handleSubmit}
        validationSchema={validationSchema}
      >
        {({ handleChange, handleSubmit, values, errors }) => (
          <ScrollView>
            <PhotoPicker photo={photo} onPressPhoto={(uri) => setPhoto(uri)} />
            <TextInput
              onChangeText={handleChange("pizzeria")}
              value={values.pizzeria}
              placeholder="Pizzeria Name"
            />
            <Text>{errors.pizzeria}</Text>
            <TextInput
              onChangeText={handleChange("street")}
              value={values.street}
              placeholder="Street"
            />
            <Text>{errors.street}</Text>
            <TextInput
              onChangeText={handleChange("city")}
              value={values.city}
              placeholder="City"
            />
            <Text>{errors.city}</Text>
            <TextInput
              onChangeText={handleChange("state")}
              value={values.state}
              placeholder="State"
            />
            <Text>{errors.state}</Text>
            <TextInput
              onChangeText={handleChange("zip_code")}
              value={values.zip_code}
              placeholder="Zip Code"
            />
            <Text>{errors.zip_code}</Text>
            <TextInput
              onChangeText={handleChange("website")}
              value={values.website}
              placeholder="Website"
            />
            <Text>{errors.website}</Text>
            <TextInput
              onChangeText={handleChange("phone_number")}
              value={values.phone_number}
              placeholder="Phone Number"
            />
            <Text>{errors.phone_number}</Text>
            <TextInput
              onChangeText={handleChange("description")}
              value={values.description}
              placeholder="Description"
              multiline
            />
            <Text>{errors.description}</Text>
            <TextInput
              onChangeText={handleChange("email")}
              value={values.email}
              placeholder="Email"
            />
            <Text>{errors.email}</Text>
            <Button onPress={handleSubmit} title="Add Pizzeria" />
          </ScrollView>
        )}
      </Formik>
    </SafeAreaView>
  );
};
export default AddPizzeria;
```

你必须理解，用户创建记录后可以做的事情的可能性是无限的，重新加载是最简单的一个。

另一个明显的选项是将用户重定向到“主页”屏幕并更新 `useEffect` 钩子以返回更新的披萨店列表。或者，也许可以不显示警报消息重定向。我将把它留给你。按下时，警报消息将重新加载我们的应用程序，我们将看到我们新创建的记录（图 7-18）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig18_HTML.jpg](img/492392_1_En_7_Fig18_HTML.jpg)

图 7-18 Django 渲染比萨饼店列表，我们在应用的“首页”屏幕上看到相同的记录

## 身份验证

我们选择使用 Django 而不是其他任何东西的原因之一是 Django 内置了现代的认证工具。您无需使用第三方解决方案或支付身份验证服务费用。Django REST 框架内置基于令牌的 HTTP 身份验证.^(³⁹) 使用此工具，您可以设置视图和操作的权限。例如，只有授权用户才能访问 `PizzeriaCreateAPIView` 或查看个人信息等。

`Authtoken` 非常易于安装和使用。首先，我们需要将 `rest_framework.authtoken` 添加到 Django 项目的 `settings.py` 文件中已安装的应用程序列表。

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

`Authtoken` 应用程序包含模型，我们需要运行 `migrate` 命令。

```
python manage.py migrate
```

在模型迁移后，您可以重新启动开发服务器。在安装过程的最后一步，我们需要将 URL 模式添加到 `pizzaproject/urls.py` 中的主要 URL 分派器。

从 `Authtoken` 应用程序导入视图并提供 URL 模式（图 7-19）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig19_HTML.jpg](img/492392_1_En_7_Fig19_HTML.jpg)

图 7-19 URL 分派器 `pizzaproject/urls.py`

```
from rest_framework.authtoken import views
path('api-token-auth/', views.obtain_auth_token)
```

现在是生成令牌的时候了！导航到`127.0.01:8000/admin/`。它可能要求您登录。在管理页面上，您应该看到`Auth Token`应用程序和`Tokens`模型。
点击`Tokens`，然后在右上角，按“添加令牌”按钮。
然后选择您想要生成令牌的用户，并点击保存。我的数据库目前只有一个超级用户，就是我，所以我将为我自己添加一个令牌。在图 7-20 中，您可以在`Tokens`模型中看到生成的令牌。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig20_HTML.jpg](img/492392_1_En_7_Fig20_HTML.jpg)

图 7-20
Django 管理
Authtoken 已生成令牌

查看令牌和`Authtoken`应用程序的唯一方法是发送`POST`请求。在我们构建前端解决方案之前，我们可以使用`Postman`应用程序 ([`www.postman.com`](https://www.postman.com))。
`Postman`是一个用于测试`API`的非常流行的平台。它是免费的，我已在计算机上运行它。如果您不想安装此应用程序，那也行；只需看看图 7-21。再想想，我建议您在计算机上安装这个免费的应用程序，以备您未来的`RESTful`项目使用。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig21_HTML.jpg](img/492392_1_En_7_Fig21_HTML.jpg)

图 7-21
Postman 应用程序
如果您发送带有用户名和密码的`POST`请求，则返回令牌

在`Postman`应用程序中，我们需要提供我们想要击中的`URL`。在我们的情况下，它是`http://127.0.0.1:8000`。
我将更改`Postman`中的设置以使用原始`JSON`输入。
我们的`auth API`需要两个参数，用户名和密码。在原始格式中，我将将它们作为`JSON`字典传递。
```
{"username": "art", "password":"programwithus123"}
```
您应使用您的凭据来获取令牌。当`Authtoken`收到正确的凭据后，它将返回令牌，如图 7-21 的底部所示。
此令牌将作为密钥使用。如果您决定锁定某些视图并仅允许经过身份验证的用户调用该`API`，则应在`HTTP`请求的头部添加令牌。

让我们在我们的`React Native`应用程序中构建一个登录表单，并根据用户名和密码获取令牌。`ScreenC`组件是空的，我们可以用它来构建登录表单。技术上，此`api-token-auth API`调用与其他任何`POST`请求没有区别。
由于我们刚刚完成了整个创建记录的过程，我将稍微快一点，将我们的`AddPizzeria`表单复制到`screenC`文件。

我们将此组件命名为`LoginForm`。复制我们之前使用的`Formik`表单或从头开始创建一个。我们需要两个字段，用户名和密码。
对于我们的登录屏幕，我们需要一个标题。使用`Text`标签，我将创建一个这样的标题：
```
Login to your account
```
并将`<Text>`和表单放置在`<View></View>`标签中。
```
{({ handleChange, handleSubmit, values, errors }) => (
  <View>
    <Text style={styles.title}>Login to your account</Text>
    <TextInput ... />
    {errors.username && <Text style={styles.error}>{errors.username}</Text>}
    <TextInput ... />
    {errors.password && <Text style={styles.error}>{errors.password}</Text>}
    <Button ... />
  </View>
)}
```
为了与组件名称保持一致，我们可以将文件本身重命名为`loginForm.js`。不要忘记在`App.js`中将旧的`ScreenC`导入替换为`LoginForm`组件。
```
import LoginForm from "./src/screens/drawer/loginForm.js";
```
和
```
<Drawer.Screen name="LoginForm" component={LoginForm} />
```
此外，`validationSchema`和样式将与我们之前使用的非常相似，但我们需要做一些更改。为了加快进程，您可以将`addPizzeria_styles.js`和`addPizzeria_valid.js`复制并重命名为`loginForm_styles.js`和`loginForm_valid.js`（图 7-22）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig22_HTML.jpg](img/492392_1_En_7_Fig22_HTML.jpg)

图 7-22
loginForm.js（以前的 screenC）和 drawer 目录中的 loginForm_styles.js 及 loginForm_valid.js

`loginForm_valid.js`将具有`validationSchema`但比我们之前使用的要短得多。我们只需要验证用户名和密码。我将向密码字段添加`required()`方法。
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
`loginForm_styles.js`文件继承了大多数样式属性，除了图像。我将添加两个更多属性：`container`和`title`。标题将用于`<Text>`元素，容器用于`<View>`。再次，不要害怕自己尝试样式。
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
基于我们刚刚做出的更改，我们需要调整`loginForm.js`文件中的导入。
```
import React from "react";
import { TextInput, Button, Text, View, SafeAreaView } from "react-native";
import { Formik } from "formik";
import client from "./../../api/client";
import styles from "./loginForm_styles";
import validationSchema from "./loginForm_valid";
```
我们需要相应地修改`handleSubmit`函数以适应新的表单，并调用`"/api-token-auth/"` `API`。为了检查我们是否从`POST`请求中收到了任何令牌，我们将使用简单的`JavaScript` `alert()`函数。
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

# 用户注册功能的实现

## 后端实现

### 创建视图与序列化器

让我们从`views.py`中的新视图开始。我们可以将其命名为`UserCreateView`。对于`UserCreateView`，我们需要访问Django的默认用户模型。我们可以通过`get_user_model`方法来获取这个访问权限。为了展示如何在Django REST中使用权限，我们将从`rest_framework`导入权限并允许任何人使用`UserCreateView`视图。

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

对于模型，我们将使用默认的用户模型。Django自带一个简单的内置用户模型。如果你需要向用户模型添加更多属性，你可以稍后通过一对一关系扩展它。我们需要指定数据解析器的类型为`MultiPartParser`。这次，我们添加`permission_classes`并将其设置为`AllowAny`。最后，我们将使用`UserSerializer`来接受和验证传入的数据。

```
class UserCreateView(generics.CreateAPIView):
    model = get_user_model()
    parser_classes = [MultiPartParser]
    permission_classes = [permissions.AllowAny]
    serializer_class = UserSerializer
```

按照我们的步骤，现在应该是定义`UserSerializer`的时刻，在`serializers.py`文件中。

在序列化器中，我们还需要获取对`User`模型的访问权限；导入`get_user_model`。

```
from django.contrib.auth import get_user_model
```

`get_user_model`方法将使与`User`模型的通信更加顺畅。我们需要使用它两次，因此我们可以将其保存到变量`UserModel`中。

```
UserModel = get_user_model()
```

`UserSerializer`将继承自`ModelSerializer`。作为一个安全措施，我们将密码作为一个只写字段。为了验证数据和创建`User`实例，Django REST推荐使用`create()`和`save()`方法。在`UserSerializer`中，我们将确保用户名和密码字段得到验证和保存。如果创建成功，`create`方法将返回一个`User`实例。`ModelSerializer`序列化器需要一个模型，我们将提供`UserModel`。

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

我们在`UserSerializer`中使用`Token`模型，并需要在`serializers.py`中导入它。

```
from rest_framework.authtoken.models import Token
```

您可以在图7-24中看到`UserCreateView`和`UserSerializer`。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig24_HTML.jpg](img/492392_1_En_7_Fig24_HTML.jpg)

图 7-24
views.py中的UserCreateView和serializers.py中的UserSerializer

### 定义URL模式

最后一步，如您现在所知，是在URL分派器中添加一个URL模式。这个过程非常合乎逻辑。定义一个视图；创建一个调用该视图的URL。`UserCreateView`的API端点将位于我们定义Authtoken URL的同一全局`pizzaproject/urls.py`文件中。`UserCreateView`定义在`stores/views.py`中，我们需要在`urls.py`中导入它。

```
from stores.views import UserCreateView
```

您可以为您的视图使用任何模式。我认为模式应该是简单且对搜索引擎优化友好的。对于`UserCreateView`，我们将使用“/register/”。

```
path('register/', UserCreateView.as_view(), name="create_user")
```

`pizzaproject/urls.py`的最终版本应该看起来像图7-25中的那样。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig25_HTML.jpg](img/492392_1_En_7_Fig25_HTML.jpg)

图 7-25
urls.py文件中创建新用户的URL模式

## 前端实现

我们的后端部分已经准备好了，我们可以开始前端部分。我们仍然有`screenB.js`文件，其中包含`ScreenB`组件，我们不再需要它。我们可以将`screenB.js`重命名为`regForm.js`（图7-26）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig26_HTML.jpg](img/492392_1_En_7_Fig26_HTML.jpg)

图 7-26
drawer目录中的regForm.js（原screenB.js）

`RegForm`组件将与`LoginForm`组件非常相似。我们将从`loginForm.js`中复制所有内容，并将其粘贴到`regForm.js`中。让我们将`LoginForm`替换为`RegForm`组件。不要忘记在`App.js`文件中导入`regForm.js`并将`ScreenB`组件替换为`RegForm`。我们可以为`RegForm`组件使用相同的样式和验证模式。我只需将`<Text>`标签中的文本更改为“注册”。

只有一件主要的事情会有所不同，那就是`post()`方法中的URL模式。稍后，您可以重构此代码并创建一个可共享的登录和注册表单组件。让我们在`handleSubmit`函数中替换URL。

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

确保您的`RegForm`组件看起来像我代码中的`regForm.js`。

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
        <SafeAreaView>
            <Formik
                initialValues={{ username: "", password: "" }}
                onSubmit={handleSubmit}
                validationSchema={validationSchema}
            >
                {({ handleChange, handleSubmit, values, errors }) => (
                    <View>
                        <Text>Login to your account</Text>
                        <TextInput
                            onChangeText={handleChange("username")}
                            value={values.username}
                            placeholder="Username"
                        />
                        <Text>{errors.username}</Text>
                        <TextInput
                            onChangeText={handleChange("password")}
                            value={values.password}
                            placeholder="Password"
                            secureTextEntry
                        />
                        <Text>{errors.password}</Text>
                        <Button onPress={handleSubmit} title="Submit" />
                    </View>
                )}
            </Formik>
        </SafeAreaView>
    );
};
export default RegForm;
```

## 测试与总结

我们可以尝试我们的`RegForm`组件，并在注册屏幕上输入用户名和密码。我使用了我的好朋友Tim的名字作为用户名。Programwithus456是密码。如果我们打开浏览器中的Django管理员并导航到Users模型，我们就可以看到通过`RegForm`组件创建了一个新用户（图7-27）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig27_HTML.jpg](img/492392_1_En_7_Fig27_HTML.jpg)

图 7-27
通过RegForm组件添加了一个新用户

为了闭合循环并自动化Django REST中的生成令牌过程，我们可以在注册时为任何用户分配一个令牌。在`UserSerializer`的`create`方法中，我们将为`Token`模型添加另一个`create`方法。

Python按顺序运行，我们必须在创建`User`实例之后生成令牌。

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

为了测试我的代码，我将注册我的朋友Tommy，您可以看到系统已自动生成了令牌（图7-28）。

![../images/492392_1_En_7_Chapter/492392_1_En_7_Fig28_HTML.jpg](img/492392_1_En_7_Fig28_HTML.jpg)

图 7-28
为新用户生成了新的令牌

我们已经在本书中实现了所有主要的Web应用操作。其他所有内容都将是我们已经涵盖的内容的变体。为了熟练掌握这些技术，您应该继续在这个项目中工作，或者也许开始一个新的项目来实现新功能并将其风格做到完美。在下一章中，我将向您展示如何将我们的代码部署到实时服务器上，并使其对每个人可访问。我们还将创建两个独立的移动应用程序——一个用于Apple App Store，另一个用于Google Play Store。