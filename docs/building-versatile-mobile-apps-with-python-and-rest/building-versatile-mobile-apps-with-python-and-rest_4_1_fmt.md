# 5. React Native 简介

在我们使用 React 组装应用程序之后，现在是熟悉 React Native 的好时机。在本章中，我们将为 iOS 和 Android 移动平台设置通用环境，并讨论不同的模拟和测试选项。我们将了解 React Native，并看看它是如何与原生移动元素交互的。在本章结束时，我们将拥有我们移动应用程序的核心结构。

## 设置开发环境

在进入编码部分之前，我们需要选择两种方法之一来启动我们的移动项目。第一种是 React Native CLI（命令行界面），它包含所有 React Native 代码，并将创建具有为 iOS 和 Android 组件设置专用文件夹的项目结构。如果您是一位经验丰富的移动开发者，并且熟悉 Xcode 和 Android Studio，那么 React Native CLI 是您的最佳选择。

第二种选项，Expo CLI，更适合初学者和希望快速移动、减少细节时间的人。不要误会，Expo CLI 框架也使用原生组件。Expo CLI 具有许多优点，并且更容易使用。借助 Expo CLI，我们将创建一个出色的移动应用程序。Expo CLI 是一组围绕 React Native 构建的工具，可以帮助您更快地开发应用程序。²⁵ 在第 8 章中，Expo CLI 将编译我们的代码，并为 App store 和 Google Play 构建独立的应用程序。如果没有 Expo CLI，这个过程可能对初学者来说过于复杂。在任何开发过程中，如果您想切换到原生组件，这也是可能的。在任何时候，您都可以从 Expo CLI 切换到 React Native CLI。

### Expo CLI

要开始使用 Expo CLI，我们需要使用 `npm` 和变量 `-g` 安装它。

```bash
npm install -g expo-cli
```

在成功安装 Expo CLI 后，我们可以创建一个新的 React Native 项目，并将其命名为 `pizzavspizza_app`。这将是我们移动应用程序的主目录。

```bash
expo init pizzavspizza_app
```

运行 `init` 命令后，您应该看到菜单，其中包含两个主要选项，即 Managed workflow 和 Bare workflow（图 5-1）。主要区别在于，在 Managed workflow 模板中，我们不允许直接与原生组件工作。这对于没有经验的移动开发者来说完全可以接受。我们仍然可以通过 React Native 组件使用原生组件。另一方面，Bare workflow 需要更多的努力和对 iOS 和 Android 原生功能的了解。TypeScript，一种微软编程语言，对我们来说不起作用，因为在这本书中，我们使用 JavaScript。

出于所有这些原因，对于我们来说，最佳选择是 Managed workflow 中的空白模板。点击 `blank` 并等待初始化的其余部分。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig1_HTML.jpg](img/492392_1_En_5_Fig1_HTML.jpg)
图 5-1 初始化 `pizzavspizza_app` 项目时的中间步骤；我们选择空白模板

之后，您应该看到邀请您更改目录到 `pizzavspizza_app` 以及在多种移动平台上启动应用程序的命令列表（图 5-2）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig2_HTML.jpg](img/492392_1_En_5_Fig2_HTML.jpg)
图 5-2 在不同平台上运行应用程序的命令列表

使用建议的 `cd pizzavspizza_app` 命令，进入我们的主目录。在 `pizzavspizza_app` 文件夹中，我们可以看到 React Native 项目结构（图 5-3）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig3_HTML.jpg](img/492392_1_En_5_Fig3_HTML.jpg)
图 5-3 React Native 项目结构

大多数文件夹对我们来说都很熟悉。我们在本书的第 3 章中讨论了它们。有几个我们之前没有见过的：`assets` 和 `.expo-shared`。`.expo-shared` 文件夹包含 `assets.json` 文件。`.expo-shared` 的目的是共享文件，而 `assets.json` 将跟踪资产状态并确保图像不会被压缩超过一次。资产目录是一个存储所有静态文件的地方。

要启动我们的 React Native 项目，您可以运行 `start` 命令。

```bash
npm start
```

`npm start` 命令将在浏览器上运行的开发服务器 `localhost:19002` 上启动 Metro Bundler。如果您的案例在 `19003` 或其他端口上运行，请不要担心。Metro 是一个 JavaScript 打包器。每次运行它时，Expo Metro 都会将许多 JavaScript 文件编译成一个单一的文件。此外，Metro 还将图像和其他静态文件转换为对象。快速文件更新是 Metro Bundler 的主要优势。我们的下一步是设置 iOS 模拟器和 Android 模拟器，并将它们连接到 Metro Bundler。

## iOS 模拟器

在开发模式下测试您的 iPhone 应用程序有两种选择。第一种是安装 Xcode 并模拟当前流通的任何 iPhone 型号。另一种选择是在实际的 iPhone 上运行您的应用程序。Expo Client 允许您在不经过 App store 或 Google Play 的所有程序的情况下，在真实的 iPhone 或 Android 手机上运行您的应用程序，以查看您的应用程序的实际运行情况。我们将在本章的后面尝试这个选项。

要启动 iPhone 模拟器，请确保您已在 Mac 上安装了 Xcode。如果您还没有安装，请前往 Mac App store 并搜索 Xcode。在这本书中，我使用的是 macOS Catalina 10.15.5 上的 Xcode 11.5。

立即启动 Xcode 后，您将看到初始菜单。您可以关闭它，因为我们不打算在 Xcode 中编写任何代码，也不需要我们创建新项目。直接转到 Xcode 菜单中的 `Preferences`，然后导航到 `Locations`，确保 `Command Line Tools` 反映您的 Xcode 版本。在我的情况下，它是 Xcode 11.5（图 5-4）。如果 `Command Line Tools` 为空，请点击它并选择您正在使用的正确版本的 Xcode。完成 Command Line Tools 后，关闭 `Preferences` 菜单。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig4_HTML.jpg](img/492392_1_En_5_Fig4_HTML.jpg)
图 5-4 `Preferences` ➤ `Locations` ➤ `Command Line Tools`：Xcode 11.5

返回 `Xcode` 菜单并选择 `Open Developer Tool`；您应该看到带有 `Simulator` 选项的菜单。点击 `Simulator`，它将启动交互式的 iPhone 模拟器（图 5-5）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig5_HTML.jpg](img/492392_1_En_5_Fig5_HTML.jpg)
图 5-5 iPhone 模拟器

在这本书中，我将使用 iPhone 11 型号，但你可以选择你喜欢的任何 iPhone 型号。要尝试其他 iPhone 型号，请转到模拟器窗口中的 `文件` 菜单，然后点击 `打开设备`，并选择带有所有当前 iPhone 型号的 `iOS` 菜单。

虽然你可以同时运行两个 iPhone 模拟器，但这并不是一个好主意，因为它们可能会冲突。

让我们回到运行 Metro Bundler，并选择 `在 iOS 模拟器上运行` 选项（图 5-6）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig6_HTML.jpg](img/492392_1_En_5_Fig6_HTML.jpg)
图 5-6 在浏览器中运行的 Metro Bundler 中选择 `在 iOS 模拟器上运行` 选项

连接好 Metro Bundler 后，你的 iPhone 模拟器会请求连接到 Expo 的权限，然后会显示一个友好的消息“你好，朋友！”。请点击“明白了”按钮。在空白画布上，你应该会看到“打开 App.js 开始工作！”的消息。根据这条消息，我们可以在我们的 React Native `pizzavspizza_app` 中打开 `App.js`，并将这个初始消息替换为“Pizza vs. Pizza App”（图 5-7）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig7_HTML.jpg](img/492392_1_En_5_Fig7_HTML.jpg)

## 图 5-7
在 `App.js` React Native `pizzavspizza_app` 项目中打开 `App` 组件

一旦你将更改保存到 `App.js`，你的 iPhone 模拟器应该会渲染新的消息“Pizza vs. Pizza App”（图 5-8）。我们的 iOS 模拟器已经成功设置，现在我们可以开始使用 Android 模拟器了。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig8_HTML.jpg](img/492392_1_En_5_Fig8_HTML.jpg)

图 5-8
在 `App.js` 中进行了更改后，iPhone 模拟器显示的新消息

## Android 模拟器
如果你没有 Android 设备，你可以在模拟器上安装和运行你的应用。我们的第一步是下载和安装 Android Studio；你可以在以下链接找到它：[`https://developer.android.com/studio`](https://developer.android.com/studio)。

安装过程相当简单；你只需要选择`标准`设置。请记住，我们不会在 Android Studio 中编写任何代码。我们只会使用模拟器功能。

Android Studio 工具的整个设置过程在 Expo 文档中解释得非常详细：[`https://docs.expo.io/workflow/android-studio-emulator/`](https://docs.expo.io/workflow/android-studio-emulator/)。

我肯定会推荐你访问这个页面，因为随着 Expo 和 Android Studio 新版本的更新，一些小细节可能会有所变化。

要将虚拟 Android 设备连接到 Expo，请在你的电脑上启动 Android Studio。在初始菜单的底部，寻找带有齿轮图标的`配置`。当你点击`配置`时，选择第一个选项`AVD 管理器`。`Android 虚拟设备管理器`窗口将弹出；在那里，你点击`创建虚拟设备`按钮，并选择你想要用作虚拟平台的 Android 手机。我将使用 Pixel 3a，因为它在我写这本书的时候是一个流行的型号，并且它在 Google Play 商店中（图 5-9）。请记住，当你得到这本书的时候，市场上可能会有更多版本的 Pixel 和 Nexus 手机。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig9_HTML.jpg](img/492392_1_En_5_Fig9_HTML.jpg)

图 5-9
`创建虚拟设备`按钮将带你到`选择硬件`选项

在你确定硬件后，继续点击下一个按钮，并下载你希望在 Android 模拟器上运行的系统。我将选择 R，它是目前 Android 系统的最新版本（图 5-10）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig10_HTML.jpg](img/492392_1_En_5_Fig10_HTML.jpg)

图 5-10
下一步是选择一个系统用于您的虚拟安卓手机

在`安卓虚拟设备`窗口中点击下一步按钮后，您将能够确认您的选择。如果一切看起来都正常，并且您对虚拟设备的建议名称感到满意，请点击完成按钮（图 5-11）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig11_HTML.jpg](img/492392_1_En_5_Fig11_HTML.jpg)

图 5-11
验证硬件和系统的选择

随后，您将进入`安卓虚拟设备管理器`窗口，该窗口将列出您所有的虚拟平台（图 5-12）。在那里，在`操作`中，您将看到`播放`按钮以启动您的设备；点击它。顺便说一句，如果您点击带有齿轮图标的`配置`，您始终可以回到 AVD 管理器窗口并更改安卓模拟器的设置。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig12_HTML.jpg](img/492392_1_En_5_Fig12_HTML.jpg)

图 5-12
安卓虚拟设备管理器

通过按下播放按钮启动模拟器；这将启动运行在安卓系统上的虚拟设备。

最后一步是回到`Metro Bundler`并点击`在安卓设备/模拟器上运行`。一开始，您的虚拟安卓手机可能会请求权限，“允许在其他应用上绘图”，或者显示一个空屏幕。安卓模拟器需要一些时间来安装 Expo 并上传项目。如果花费时间过长且没有任何动静，您需要回到`Metro Bundler`并再次点击`在安卓设备/模拟器上运行`。之后，您应该看到熟悉的 Expo 问候语“你好，朋友！”按下“明白了”按钮，屏幕中间应该会出现“Pizza vs. Pizza”文本（图 5-13）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig13_HTML.jpg](img/492392_1_En_5_Fig13_HTML.jpg)

图 5-13
React Native 项目正在安卓模拟器和 iPhone 模拟器上运行

安卓工作室自带 ADB（安卓调试桥）。要使用此功能，Mac 用户需要在 `bash_profile` 文件中将 Android SDK 位置添加到 `PATH` 中。您可以在同一 Expo 页面的“如何找到 Android SDK 位置”部分找到如何操作的说明，网址为[`https://docs.expo.io/workflow/android-studio-emulator/`](https://docs.expo.io/workflow/android-studio-emulator/)。这是一个可选功能，本书中我不会使用它。

## 在物理设备上运行您的项目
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

## 将您的项目发布到互联网
Expo 为我们提供了一个额外的选项，以便在真实环境中测试您的项目。我们可以在 Expo 服务器上发布我们的项目，并将网络地址与他人分享。在 Expo 服务器上发布项目不是您应用分发的选项，而是一个酷炫的功能，可以与同一应用的开发团队共享项目。此外，如果您正在制作一个演示或概念验证，并希望向潜在投资者展示您的杀手级应用，这个发布选项将给他们一个在智能手机上尝试的机会。请记住，要查看您的项目，他们需要从智能手机上的 App Store 或 Google Play 下载 Expo 客户端应用。

要在线运行我们的项目，您需要在 Metro Bundler 的左侧找到`发布或重新发布项目…`按钮并点击它。您应该会看到一个表单，我们可以在这里指定我们应用的名称和 URL 路径。这些信息默认来自我们的 React Native 项目的 `app.json` 文件，但您始终可以在发布表单中更改它们。我将使用 `pizzavspizza` 名称和相同的 URL 路径，并添加一个简短的描述（图 5-16）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig16_HTML.jpg](img/492392_1_En_5_Fig16_HTML.jpg)

图 5-16
将项目发布到互联网的表单

发布您的项目到 Expo 的最后一步是注册。在您点击`发布项目`按钮后，切换到您的终端，在那里 Expo 正在请求身份验证（图 5-17）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig17_HTML.jpg](img/492392_1_En_5_Fig17_HTML.jpg)

图 5-17
在发布项目之前您需要登录

使用箭头键，选择`创建新的 Expo 账户`并注册。您的用户名将用作项目 URL 的一部分。如果一切顺利，您应该会看到一个绿色的消息，其中包含指向您项目的新的 HTTP 地址。在我的情况下，它是 [`expo.io/@programwithus/pizzavspizza`](https://expo.io/%40programwithus/pizzavspizza)。

在您的浏览器中打开此地址，您将看到一个您可以与您的团队成员和潜在投资者分享的另一个二维码（图 5-18）。只需将您的相机对准此二维码，它就会提供在 Expo 客户端中打开应用的机会。如果出现问题，并且您的 Expo 客户端中的应用没有反映您最近所做的更改，请关闭并重新启动 Expo 客户端应用或重启您的手机。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig18_HTML.jpg](img/492392_1_En_5_Fig18_HTML.jpg)

图 5-18
您可以在 `expo.io/@your-user-name/project-name` 找到您已发布的项目

## React Native 的核心组件
React Native 和 React 在概念上相似。React Native 带有内置的核心组件，它们映射到原生 iOS 和 Android 元素.^(²⁶) 在这本书中不可能介绍所有这些组件。您可以在官方文档中找到用于您的移动项目的组件及其解释：[`reactnative.dev/docs/components-and-apis`](https://reactnative.dev/docs/components-and-apis)。在本章中，我想介绍一些基本组件。在下一章中，我们将介绍更多组件，并使用它们进行 CRUD 操作。

### 视图组件
让我们回到 `pizzavspizza_app` 目录中的 React Native 项目的 `App.js` 文件，并仔细看看我们的主要组件 `app`。

在文件顶部，我们导入 `React`，因为它是 React Native 项目的核心。在下一行，我们导入 React Native 的内置组件；它们在花括号中传递。

```
import React from "react";
import { StyleSheet, Text, View } from "react-native";
```

如果您计划将组件作为类来编写，您需要导入花括号中传递的 `{Component}`，就像我们在前面的章节中所做的那样。以花括号传递导入的组件是一种高效的方法，用于导入我们想要在文件中使用的元素。您不想导入整个库；这对内存来说太昂贵了。我们将默认组件 `StyleSheet, Text, View` 添加一个，即 `Image` 组件。

```
import { StyleSheet, Text, View, Image } from "react-native";
```

在 `App.js` 中可以看到的第一个核心组件是 `<View>`。`View` 是一个容器，非常类似于 HTML 中的 `<div>`。实际上，文档说明，如果将 React Native 项目在浏览器中运行，`<view>` 映射到 `<view>` ^(²⁷)。同时，`<View>` 映射到 Android 的 `<ViewGroup>` 和 iOS 的 `<UIView>` 组件。根据 React Native 文档，`<View>` 是“最基础的组件”^(²⁸)，可以与其他 `<View>` 组件嵌套。

### StyleSheet 组件
您已经注意到我们的 `App.js` 文件中的 `View` 组件使用了 props `styles`。样式在文件的底部定义为 `StyleSheet` 对象。`StyleSheet` 类似于 CSS，使用类似的属性进行样式化，但这些是 JavaScript。`StyleSheet.create()` 的主要目的是验证属性，例如“backgroundColor”，并确保您不会使用 CSS “background-color”。请记住，我们使用 JSX 而不是 HTML，不能使用 CSS。方法 `create()` 生成一个 JavaScript 对象，我们可以将整个对象或单独的属性传递给 JSX 组件。

人们经常会在 JSX 标签中直接使用 `style` 属性

```
style={{backgroundColor: "#fff" }}
```

虽然这是可能的，但如果拼写错误或使用了错误的属性名称，则可能会出现样式未应用的情况。此外，将样式设置在 JSX 之外可以使代码更加清晰。有时，当 `StyleSheet` 有很多特性时，经验丰富的开发者会将它们移动到单独的文件中。React Native 文档列出了 `StyleSheet` 的所有可用属性；您可以在这里查找它们：[`reactnative.dev/docs/view-style-props`](https://reactnative.dev/docs/view-style-props) 。

### 文本组件
`Text` 是 React Native 中的另一个基本组件。它与 HTML 中的 `<p>` 标签相对应。`Text` 可以嵌套在 `<Text>` 或 `<View>` 中。

目前，`<Text> Pizza vs. Pizza App</Text>` 在模拟器上渲染得非常小。我们可以使用样式属性更改字体样式、大小和颜色。在我们的 `App.js` 中，我将添加一个 `baseText` 属性并指定字体颜色、大小和样式。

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
<Text style={styles.baseText}>Pizza vs. Pizza App</Text>
```

您可以看到，一旦您将文件中的更改保存，模拟器就会立即更新（图 5-19）。

处理 `<Text>` 组件的另一种方法是在函数中定义一个变量并将其传递到花括号中。例如，我们可以在 `App` 函数中定义一个常量 `mytext`，其字符串为“by ProgramWithUs”，并在现有文本下方用 `<Text>` 标签包裹 `{mytext}`。例如，`const mytext = "by ProgramWithUs"`。我们将使用颜色使此文本更加醒目，并将其作为 props 添加到 `<Text>` 组件。

```
<Text>{mytext}</Text>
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
`App.js` 文件的更新版本和 iOS 模拟器

### 图像组件
`Image`组件可以从不同的来源获取并渲染图像：静态资源、相册和网页.^(²⁹)我们的 Django 模型有一个图像字段，用于提供 URL，我们将大量使用`Image`组件。在我们从模型中检索所有记录的部分之前，我们可以通过添加我们在前几章中使用的图像来学习语法。

# 在 React Native 中添加图像与设置导航

## 在 App.js 中添加 Image 组件

让我们在 `App.js` 文件中，在 `Text` 组件上方添加 `<Image/>` 标签。在我们继续之前，请确保在 `App.js` 文件的第二行导入了 React Native 的 `Image` 组件。这个 React Native 组件的结构类似于 HTML 标签 `<img/>`。

我们需要在标签内提供文件的来源。如果文件来自网络，我们需要包含 `uri` 键，并将其作为对象传递给 `source`，并且需要额外的花括号。请注意，当你使用非静态资源的照片时，`Image` 组件需要精确的图片尺寸。我们将在 `styles` 对象中添加 `pizzaImage` 属性，并为我们的披萨图像添加高度和宽度，为披萨图像设置 200 个点的宽度和高度。确保你将 `Image` 组件添加到从 "react-native" 导入的组件列表中。

```javascript
// 在 StyleSheet 中定义 pizzaImage，宽度和高度为 200 点。
pizzaImage: {
  width: 200,
  height: 200,
},
```

在我们将 `Image` 组件添加到 `App` 函数并保存后，我们的模拟器应该会渲染披萨图像（见图 5-20）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig20_HTML.jpg](img/492392_1_En_5_Fig20_HTML.jpg)

**图 5-20** 将 Image 组件添加到 App.js 文件并在 Android 模拟器上渲染

我们已经对基本的 React Native 组件进行了一些实验；现在是时候看看导航了。

## React Navigation

正如我们之前讨论的，一个应用程序应该是用户友好的，并且易于使用。导航对任何移动应用程序都是必不可少的。React Navigation 是一个非常流行的平台，用于构建翻页模式以浏览屏幕。它不是默认的，我们需要安装它并将依赖项添加到 Expo 中。

如果你的 Metro Bundler 仍在运行，请使用 `Ctrl+C` 命令停止它。使用 `npm` 管理器安装 React Navigation 和其他导航功能的库：

```bash
npm install @react-navigation/native
npm install @react-navigation/stack
npm install @react-navigation/bottom-tabs
npm install @react-navigation/drawer
```

安装成功后，我们需要将它们添加到 Expo：

```bash
expo install react-native-gesture-handler
expo install react-native-reanimated
expo install react-native-screens
expo install react-native-safe-area-context
expo install @react-native-community/masked-view
```

一如既往，关注文档的更新总是一个好主意：[`https://reactnavigation.org`](https://reactnavigation.org)。

在这里，我将向你展示如何创建侧边菜单（抽屉）和底部标签按钮。我们的目标是链接我们应用程序的所有屏幕。

## 创建新屏幕和组件

首先，我们需要向我们的 React Native 项目添加更多屏幕。在我们的主目录 `pizzavspizza_app` 中，我们需要创建一个名为 `src` 的新文件夹，我们将在这里保存所有代码。在 `src` 文件夹中，我们将创建一个名为 `screens` 的目录，并在其中创建一个名为 `components` 的文件夹来存放我们的自定义组件。在 `components` 文件夹中，我们需要两个 JavaScript 文件——`detail_view.js` 和 `list_view.js`——如图 5-21 所示。

如果你使用 Mac，`mkdir` 命令可以帮助你创建 `src`、`screens` 和 `components` 目录。`detail_view.js` 和 `list_view.js` 文件可以使用熟悉的 `touch` 命令启动。对于 Windows，使用 `mkdir` 和 `echo`。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig21_HTML.jpg](img/492392_1_En_5_Fig21_HTML.jpg)

**图 5-21** 用于我们的代码的新文件夹 src

在 `list_view.js` 文件中，我们将定义我们的 `ListView` 组件。在下一章中，这个组件将负责从 API 检索并渲染所有我们的比萨店记录。

自定义组件的编译过程与我们在 React 中做的类似。首先，你需要从 React Native 导入 React 和基本组件。这次，我们将把 `Button` 组件添加到我们的导入列表中。

```javascript
import React, { Component } from "react";
import { StyleSheet, View, Text, Button } from "react-native";
```

组件本身的结构看起来与我们在之前做过的任何其他 React 组件都一样。在我们的 `View` 标签中，我们放置了带有占位符“List View”的 `Text` 标签，并放置了带有“List Item, Click for Details”的 `Button` 标签，点击后会带我们到 `DetailView` 组件，如下所示：

```javascript
class ListView extends Component {
  render() {
    return (
      <View>
        <Text>List View</Text>
        <Button title="List Item, Click for Details" />
      </View>
    );
  }
}
export default ListView;
```

我们现在为我们的 `View` 和 `Text` 标签添加一些样式。使用 `StyleSheet` 组件，我们创建对象样式并定义中心和对齐方式如下：

```javascript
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

整个 `list_view.js` 文件应该如图 5-22 所示。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig22_HTML.jpg](img/492392_1_En_5_Fig22_HTML.jpg)

**图 5-22** 在 list_view.js 文件中的 ListView 组件，React Native 项目

下一步是将 `ListView` 导入到 `App.js` 文件中，并将其包含在我们的 `return` 函数中。

```javascript
import ListView from "./src/screens/components/list_view";
```

`<ListView />` 标签应放置在 `App` 组件的 `return` 函数中，位于我们的 `Text` 组件下方。

```javascript
export default function App() {
  const mytext = "by ProgramWithUs";
  return (
    <View>
      <Text>Pizza vs. Pizza App</Text>
      <Image source={{ uri: 'https://reactnative.dev/img/tiny_logo.png' }} style={styles.pizzaImage} />
      <Text>{mytext}</Text>
      <ListView />
    </View>
  );
}
```

当我们保存这些更改时，我们可以看到原始的披萨图像在 iPhone 的缺口上方（见图 5-23）。如果由于某种原因你的模拟器没有更新并且没有给出任何错误消息，只需重新启动并从 Metro Bundler 重新运行你的模拟器。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig23_HTML.jpg](img/492392_1_En_5_Fig23_HTML.jpg)

**图 5-23** 添加 ListView 组件到主页后，图像移动到 iPhone 的缺口上方

这看起来并不美观，React Native 有一个很好的解决方案来确保一切都会保持在安全边界内。有一个 `SafeAreaView` 组件。根据设备，它会为我们创建安全填充。

在 `App.js` 中，我们需要在导入和 JSX 标签中将 `View` 组件替换为 `SafeAreaView` 组件。

```javascript
import React from "react";
import { StyleSheet, Text, SafeAreaView, Image } from "react-native";
import ListView from "./src/screens/components/list_view";

export default function App() {
  const mytext = "by ProgramWithUs";
  return (
    <SafeAreaView style={styles.center}>
      <Text style={styles.title}>Pizza vs. Pizza App</Text>
      <Image source={{ uri: 'https://reactnative.dev/img/tiny_logo.png' }} style={styles.pizzaImage} />
      <Text>{mytext}</Text>
      <ListView />
    </SafeAreaView>
  );
}
```

使用 `SafeAreaView` 组件，我们的披萨图像在 iPhone 模拟器中准确地放置在刘海下方。您可以在图 5-25 中看到 `SafeAreaView` 组件的实际应用。这是一个临时解决方案，因为我们仍在开发导航系统。我稍微调整了一下，引入了 `SafeAreaView` 组件。

# ListView 与导航组件

## ListView 组件与 DetailView 的创建

`ListView` 组件背后的想法是渲染所有记录，当用户点击特定项目时，切换到详细页面。在 `detail_view.js` 中的 `DetailView` 将与 `ListView` 现在相同。您可以将 `ListView` 代码复制并粘贴到 `detail_view.js` 中。确保将组件名称更改为 `DetailView`，包括底部的导出语句，并将 `<Text>` 标签中的消息替换为“详细视图”，就像我这里所做的那样：

```javascript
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

接下来，我们在 `App.js` 中的 `App` 组件中清理了一些空间，并将代码从 `App` 函数移动到 `list_view.js` 中的 `ListView` 组件。传入的代码应放置在 `render()` 方法内部。不要忘记与文本和图像相关的样式。我们的更新后的 `ListView` 应类似于图 5-24 中的那个。不要忘记将 `SafeAreaView` 导入到 `list_view.js` 文件中。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig24_HTML.jpg](img/492392_1_En_5_Fig24_HTML.jpg)

图 5-24
`list_view.js` 中的更新后的 `ListView` 组件

## 在 App.js 中设置导航

`App` 组件将包含导航菜单。根据用户的选择，它将渲染列表页面、详细页面或其他任何页面。为了设置我们的 React Native 项目的导航，我们需要将 React Navigation 组件导入到主文件 `App.js` 中。

```javascript
import { NavigationContainer } from "@react-navigation/native";
import { createStackNavigator } from "@react-navigation/stack";
```

说到导入，我们还需要导入所有我们的自定义组件。

```javascript
import ListView from "./src/screens/components/list_view";
import DetailView from "./src/screens/components/detail_view";
```

由于我们将所有内容从 `App` 组件的 `return()` 函数移动到另一个文件，您可以随意删除 `App` 组件中剩余的任何代码。我们将不再使用该代码。`StyleSheet` 将是唯一需要保留的组件。

`NavigationContainer` 是主要的导航组件，它必须放置在应用的根目录中。在 `NavigationContainer` 内部，我们放置其他导航对象，如 `Stack` 和 `Drawer`。我们需要通过调用 `createStackNavigator` 函数来初始化 `Stack`。`Stack` 生成路由，称为屏幕。对于每个屏幕元素，我们需要提供一个名称和我们的组件。基本结构如下所示：

```javascript
const Stack = createStackNavigator();
export default function App() {
return (
);
}
```

“首页”将提供 `ListView` 组件的路径，“详细”将提供 `DetailView`。在最后一步，我们将在按钮点击时传递 `props`，以将 `ListView` 组件中的列表项和详细页面链接起来。在 `list_view.js` 文件中，添加带有 `props` 的 `onPress` 处理函数以导航到“详细”屏幕。

```javascript
this.props.navigation.navigate("Detail")}
/>
```

确保您的 `App.js` 和 `list_view.js` 中的代码与我的一样（图 5-25 和 5-26）。点击“列表项，点击查看详情”按钮应将您带到包含消息“详细视图”的详细页面（图 5-26）。请注意，在 iPhone 上，我们映射到 `<Button>` 组件的原生元素与 Android 不同，因此“列表项，点击查看详情”的外观也会不同。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig26_HTML.jpg](img/492392_1_En_5_Fig26_HTML.jpg)

图 5-26
点击“`项目详情`”按钮后，在 Android 模拟器上添加了导航属性到按钮组件和详情屏幕的 `list_view.js` 文件

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig25_HTML.jpg](img/492392_1_En_5_Fig25_HTML.jpg)

图 5-25
包含导航和 Android 模拟器的 `App.js` 文件

## 添加 Drawer 导航

另一个非常流行的导航组件是抽屉组件。为了使我们的项目结构简单且清晰，我们将在 `src/screens` 中创建一个新的目录 `drawer`，并将其与三个组件 `screenA`、`screenB` 和 `screenC` 嵌套。对于每个组件，创建一个如图 5-27 所示的文件。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig27_HTML.jpg](img/492392_1_En_5_Fig27_HTML.jpg)

图 5-27
包含 `screenA`、`screenB` 和 `screenC` 文件的新的 `drawer` 目录

目前，这三个文件将具有类似的代码，组件名称与文件名称相同。我们将从 `detail_view.js` 复制代码并将其粘贴到我们的新文件中。它们之间的区别将是组件名称；`screenA.js` 将具有类 `screenA extends Component`，`screenB.js` 将具有类 `screenB extends Component`，依此类推。此外，文本也将不同，反映组件的名称。不要忘记在每行的底部相应地导出每个组件。这是 `screenA.js` 的一个示例。所有其他组件都将具有相同的代码。但是，每个组件的名称将与宿主文件名相关联。`ScreenA` 组件应在 `screenA.js` 中，`ScreenB` 在 `screenB.js` 中，`ScreenC` 在 `screenC.js` 中。

```javascript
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

一般来说，如果你想使用一个组件，你需要导入它。我们将导入所有三个组件到 `App.js` 文件中。

```javascript
import ScreenA from "./src/screens/drawer/screenA.js";
import ScreenB from "./src/screens/drawer/screenB.js";
import ScreenC from "./src/screens/drawer/screenC.js";
```

我们将使用 `createDrawerNavigator()` 函数初始化 `Drawer` 对象。确保首先将其导入到 `App.js` 中。

```javascript
import { createDrawerNavigator } from '@react-navigation/drawer';
const Drawer = createDrawerNavigator();
```

我们计划在另一个导航器的屏幕内渲染一个导航器，并且我们必须遵循某些规则。³⁰ 我们需要创建一个单独的函数 `renderScreenComponents`，并将我们的 `Stack.Navigator` 组件（带有两个 `Stack.Screen` “主页”和“详情”）放置在那里。`renderScreenComponents` 应放置在 `App.js` 文件中的 `App` 组件之上。

```javascript
renderScreenComponents = () => (
);
```

在返回函数中，我们将嵌入 `Drawer` 对象。所有 React Navigation 对象都有 `Navigator` 和 `Screen` 属性。我们的 `Drawer.Navigation` 结构将类似于 `Stack.Navigator`，只有一个例外。对于“主页”按钮，我们将传递 `children` 关键字而不是组件。

```javascript
export default function App() {
return (
);
}
```

我们的抽屉连接到主页屏幕，并且我们可以从左侧拉出它（图 5-28）。当你点击抽屉中的 Screen A 按钮，它会带你到 `ScreenA` 组件，然后你可以通过选择相同菜单中的第一个选项返回主页屏幕。再次提醒，如果你的模拟器/仿真器运行缓慢，请不要犹豫，通过点击 Metro Bundler 中的“在 iOS 模拟器上运行”或“在 Android 设备/仿真器上运行”按钮重新打包代码。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig28_HTML.jpg](img/492392_1_En_5_Fig28_HTML.jpg)

图 5-28
包含 `Stack` 和 `Drawer` 导航的 `App.js` 文件。带有抽屉菜单的 iPhone 模拟器

## 添加 Tab 导航

使用相同的逻辑，我们可以向详情组件添加下方的标签。在 `src/screens` 中与 `drawer` 文件夹同一级别的位置，我们需要创建一个新的目录 `tabs`。在这个 `tabs` 文件夹中，我们将放置两个文件，`tab1.js` 和 `tab2.js`（图 5-29）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig29_HTML.jpg](img/492392_1_En_5_Fig29_HTML.jpg)

图 5-29
在 `src/screens` 目录中创建新的 `tabs` 文件夹，并将 `tab1.js` 和 `tab2.js` 文件放置其中

这两个文件将具有类似的代码。与我们为 `drawer` 文件所做的一样。唯一的区别将是组件名称和 `<Text>` 标签中的文本。`tab1.js` 文件将托管 `TabOne` 组件，渲染“标签一屏幕”，而 `tab2.js` 将具有 `TabTwo` 组件，文本为“标签二屏幕”。确保在每个文件的底部正确导出组件。

以下是我会在 `tab1.js` 中放置的组件示例。

```javascript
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

在这里，我使用 `TabOne` 作为组件名称，随后 `tab2.js` 将托管 `TabTwo` 组件，文本为“标签二屏幕”。

在 `App.js` 中，我们需要导入这些新组件并创建 `BottomTabNavigator` 从 React Native。

```javascript
import { createBottomTabNavigator } from "@react-navigation/bottom-tabs";
import TabOne from "./src/screens/tabs/tab1.js";
import TabTwo from "./src/screens/tabs/tab2.js";
```

下一步将是使用 `createBottomTabNavigator` 函数初始化 `Tab`。

```javascript
const Tab = createBottomTabNavigator();
```

现在我们准备好创建一个用于 Tab 导航的函数。在相同的 `App.js` 中，我们定义 `renderTabComponents`，并使用 `Screen` 属性导航到 `TabOne` 和 `TabTwo`。

```javascript
renderTabComponents = () => (
);
```

为了使我们的标签可以从详情屏幕访问，我们需要在 `renderScreenComponents` 函数中将它们作为另一个 `Screen` 属性添加到 `Stack` 对象中，并将 `renderTabComponents` 作为 `children` props（图 5-31）。

```javascript
renderScreenComponents = () => (
);
```

好的，最后一步是将 `Stack` 对象与 `DetailView` 连接起来。使用与 `ListView` 相同的逻辑，我们需要将 `Button` 组件导入到 `detail_view.js` 文件中，并将 `Button` 添加到 `DetailView` 中。这个 `Button` 组件将具有标题“点击查看标签”和 `onPress` 处理器以导航到标签（图 5-30）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig30_HTML.jpg](img/492392_1_En_5_Fig30_HTML.jpg)

```javascript
 this.props.navigation.navigate("Tabs")}
/>
```

确保保存所有文件并在模拟器上运行此代码。当你点击“点击查看标签”按钮时，你应该在你的模拟器屏幕底部看到两个标签（图 5-31）。

![../images/492392_1_En_5_Chapter/492392_1_En_5_Fig31_HTML.jpg](img/492392_1_En_5_Fig31_HTML.jpg)

图 5-31
在 `App.js` 和 `Tab1`、`Tab2` 中的 Tab 导航以及 iPhone 模拟器底部的标签

## 总结与展望

我希望你感觉在使用 React Native 时更加流畅和舒适。在下一章中，我们将借助 `Axios` 库实现我们的 CRUD 功能。

脚注