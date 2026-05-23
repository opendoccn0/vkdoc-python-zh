# 5. 构建坚实基础： TypeScript

在前四章中，我们研究了 Node 和 React，在这两者中，你都看到了用 JavaScript 编写的代码。这完全合理，因为 Node 使用 Google 的 V8 JavaScript 引擎来执行代码，而 React（至少通常）用于创建基于浏览器的应用程序，而浏览器使用 JavaScript（当然还有 HTML 和 CSS）。

但是，至少可以说，有一个更好的选择，它克服了 JavaScript 的许多已知缺点，使基于 JavaScript 的应用程序代码更健壮、更易于维护。这个选择就是 TypeScript，在本章和下一章中，我将向你介绍与这个已成为当下最热门语言之一相关的核心概念。

与 Node 和 React 一样，本章和下一章并非对该主题的详尽讨论。你不会学到 TypeScript 提供的每一个细节。但这些章节将奠定基础。后续概念将在必要时在后续章节的上下文中介绍。

## 什么是 TypeScript？

大约在 2010 年 10 月，微软开始意识到，JavaScript 虽然变得非常流行，但存在若干缺陷，这些缺陷常常导致开发者编写出更容易出错的代码。在微软内外一些人看来，JavaScript 对于当时用它构建的项目来说，还不够成熟。

因此，微软启动了一个内部项目，旨在解决他们以及许多其他人认为的 JavaScript 存在的问题。2010 年 10 月，他们公开了这个项目，并将其命名为 TypeScript。

TypeScript 可以被看作是 JavaScript 的一种包装器或扩展。需要记住的一个关键点是，所有有效的 JavaScript 代码*也*是有效的 TypeScript 代码。然而，TypeScript 在 JavaScript 的基础上增加了新特性，正如其名，最关键的特性就是数据类型。这是一个显著的优势，因为它允许 IDE 和其他开发者工具为开发者提供 IntelliSense（智能提示），即在特定情况下允许哪些类型的提示。由于 JavaScript 及其松散类型的特性，很容易出错，例如，在需要数值的地方传入了字符串。使用 TypeScript，这类错误可以被各种工具快速轻松地发现，并且需要记住的关键点是，这些问题是在编译时被捕获的，而不是像 JavaScript 那样在运行时才暴露——我在这里透露了一个相当重要的信息：与直接执行的 JavaScript 不同，处理 TypeScript 时*确实*有一个编译步骤。

在接下来的七年里，微软不断演进这门语言，增加了更多特性，使 TypeScript 更加强大。

快进到今天，TypeScript（在撰写本文时为 4.7.4 版本）已成为构建（主要是）面向 Web 应用程序的最流行语言之一。

然而，正如我之前提到的，TypeScript 与 JavaScript 的一个关键区别在于，你不能在浏览器或 Node 中直接运行 TypeScript 代码，至少不能原生运行。浏览器和 Node 都不理解 TypeScript；它们只理解 JavaScript。因此，在使用 TypeScript 时，有一个预执行步骤：你必须编译 TypeScript。我们可以想象有一天，也许浏览器和 Node 会原生支持 TypeScript，无需编译，但无论那一天是否会到来，反正不是今天！所以，目前 TypeScript 必须被编译，或者如常说的*转译*成 JavaScript 才能执行。

当 TypeScript 被编译成 JavaScript 时，所有 TypeScript 特有的部分都会被剥离，只留下纯正的旧版 JavaScript。例如，数据类型纯粹是开发时的构造。一旦编译完成，它们就消失了。但是，由于它们在开发期间存在，编译器会在那时标记出类型相关的错误，而不是像通常的 JavaScript 那样在运行时才发现。

除了类型之外，TypeScript 的另一个巨大优势是它支持更现代的 JavaScript 语言特性，但可以将其编译成旧版本的 JavaScript。这意味着你可以使用箭头函数和 `async/await` 等新特性，即使在原生不支持它们的浏览器中也可以，因为编译器会生成代码，以浏览器能理解的旧版 JavaScript 方言为你实现这些特性。在上一章中，我们讨论了 Babel，从实际意义上讲，TypeScript 编译器（我们很快会讨论）在这方面做了与 Babel 相同的事情（TypeScript 也可以并且确实为语言增加了特性，甚至包括一些永远不会出现在 JavaScript 本身的特性）。

## 深入实践

现在你已经对 TypeScript 有了大致了解，让我们直接进入正题，看看它的实际应用！为此，我们将首先利用 TypeScript 主页 `typescriptlang.org` 上的一个工具，叫做“游乐场”。你可以在 `typescriptlang.org/play` 找到它，在这个游乐场里，你可以随意输入下面提供的 TypeScript 代码并执行。这是体验这门语言的好方法，也方便我作为作者，在需要安装任何工具之前，让你先睹为快！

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

## 超越 Playground

现在，Playground 是一个有用的工具，但显然你不会用它来开发真正的应用程序。相反，你需要能够在自己的机器上编译和执行 TypeScript 代码，这时你的新好朋友——`tsc`（TypeScript 编译器）就登场了！

安装它很简单，使用我们的好朋友 NPM：

```
npm install typescript
```

# 像往常一样，你可以选择本地安装还是全局安装（记住，添加 `-g` 参数会全局安装一个 NPM 包）。无论哪种方式，这都会安装几个与 TypeScript 相关的东西，但我们这里关心的关键是 `tsc`，即编译器，它是处理 TypeScript 代码的一站式工具。它可以充当任务运行器和打包器，并且可以像之前提到的那样取代 Babel。

使用它非常简单：你只需要执行 `tsc` 并告诉它要编译哪个文件，方法如下：

```
tsc 
```

请注意，你必须使用 `npx` 来执行它：

```
npx tsc 
```

让我们来试试看！打开命令行，导航到一个空目录。安装 TypeScript，然后创建一个名为 `index.xhtml` 的新文件，内容如下：

现在，创建一个名为 `app.ts` 的文件，并在其中放入我们刚才在 Playground 上执行的代码。

完成后，使用 `tsc` 命令（或等效的 `npx` 命令）编译它：

```
tsc app.ts
```

之后，在你最喜欢的浏览器中加载 `index.xhtml`，你应该会看到 `alert()` 消息，就像在 Playground 上一样。

如果你查看目录，会发现创建了一个 `app.js` 文件。这就是你编译后的代码，然后由 `index.xhtml` 加载（注意，我们不会在 `index.xhtml` 中加载 `app.ts`，因为浏览器不知道如何处理它）。

查看 `app.js`，你可以看到 `tsc` 从你的代码中生成了什么：

```
function sayHi(humanName) {
alert("Hello, " + humanName + "!");
}
sayHi("Luke Skywalker");
```

在这个简单的例子中，唯一的实际区别是 `humanName` 的类型信息被剥离了，这证实了我之前所说的：类型仅用于开发时，而非运行时。

## 配置 TypeScript 编译

现在你已经了解了如何安装和使用 `tsc`，让我们再多谈谈它以及 TypeScript 项目。

通常，你的项目会比仅仅编译一个文件要复杂一些。通常，你会有多个 `.ts` 文件需要编译。你可以在命令行中将所有文件名传递给 `tsc`，但这很快就会变得繁琐。相反，你可以创建一个名为 `tsconfig.json` 的文件，它允许你定义项目并配置 `tsc` 的工作方式。

不过，你不需要手动编写这个文件！`tsc` 工具自带一个方便的选项 `-init`，它会为你创建一个基本的 `tsconfig.json` 文件。继续，在与上一节相同的目录中，运行

```
tsc -init
```

你会发现已经创建了一个 `tsconfig.json` 文件。就 `tsc` 而言，该文件的存在实际上使这个目录成为 TypeScript 项目的根目录。

这带来的首要好处之一是，现在你可以不带任何参数地执行 `tsc`，它会忠实地编译当前目录及其子目录中的任何 `.ts` 文件。这已经值得一试了，对吧？

正如你之前所见，`tsconfig.json` 文件不是必需的，它里面也没有必需的元素。然而，它确实提供了大量选项来配置你的项目。我不会在这里一一介绍，但你可以在 [`typescriptlang.org/docs/handbook/tsconfig-json.xhtml`](https://www.typescriptlang.org/docs/handbook/tsconfig-json.xhtml) 在线查看所有可用选项。

不过，在接下来的章节中，我会根据需要介绍一些选项，但大多数情况下，将使用默认选项。实际上，当你运行那个 `init` 命令时，只启用了以下选项（括号中显示的是它们的默认值）：

*   `target` (`es2016`) – 指定生成的 JavaScript 将遵循的 ECMAScript (JavaScript) 目标版本：`es3`、`es5`、`es2015`、`es2016`、`es2017`、`es2018`、`es2019` 或 `esnext`。

*   `module` (`commonjs`) – 指定将使用的模块加载器系统（模块和加载器将在下一章讨论）：`none`、`commonjs`、`amd`、`system`、`umd`、`es2015` 或 `esnext`。

*   `strict` (`true`) – 启用所有严格的类型检查选项。

*   `esModuleInterop` (`true`) – 启用生成互操作代码，允许通过为所有导入创建命名空间对象来实现 CommonJS 和 ES 模块之间的互操作性。

*   `forceConsistentCasingInFileNames` – TypeScript 遵循其运行所在文件系统的大小写规则。如果一些开发人员在区分大小写的文件系统中工作，而另一些不是，这可能会出现问题。如果一个文件试图通过指定 `./FileManager.ts` 来导入 `fileManager.ts`，该文件在不区分大小写的文件系统中会被找到，但在区分大小写的文件系统中则不会。当设置此选项时，如果程序试图以与磁盘上不同的大小写形式包含文件，TypeScript 将发出错误。

*   `skipLibCheck` – 跳过对声明文件的类型检查。这可以节省编译时间，但会牺牲类型系统的准确性。例如，两个库可能以不一致的方式定义了同一类型的两个副本。TypeScript 不会对所有 `.d.ts` 文件（这些文件定义了你可能在自己的代码中使用的库的类型）进行全面检查，而是只对你应用程序源代码中具体引用的代码进行类型检查。你可能考虑使用 `skipLibCheck` 的一个常见情况是，当你的 `node_modules` 中存在某个库的类型的两个副本时。在这些情况下，你应该考虑使用像 `yarn` 的 `resolutions` 这样的功能来确保你的依赖树中只有一个该依赖项的副本，或者通过理解依赖解析来研究如何确保只有一个副本，从而在不使用额外工具的情况下解决问题。另一种可能的情况是，当你在 TypeScript 版本之间进行迁移，并且这些更改导致 `node_modules` 和 JS 标准库中出现你不想在 TypeScript 更新期间处理的破坏性变更时。

截至撰写本文时，这些是默认启用的唯一选项，其他所有选项都被注释掉了（不过，它们实际上*确实*存在，所以你不必去查找所有内容，如果你需要，大部分内容就在那里）。正如我提到的，默认情况下，如果存在 `tsconfig.json` 文件，`tsc` 会编译当前目录及其子目录中的所有文件（如果需要）。但是，如果你知道需要跳过特定文件，可以添加 `exclude` 元素，然后列出不编译的文件。你也可以使用 `files` 元素显式地包含某些内容。这些可能是另外两个最常用的选项，因此我在这里提及它们。

## 核心要点：类型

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

### 字符串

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

### 数字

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

### 布尔值

TypeScript 的 `boolean` 类型再简单不过了；它的值只能是 `true` 或 `false`，没有其他：

```
const isThisTheBestBookEver: boolean = true;
```

请注意，尽管 0 和 1 通常可以与布尔值互换，并且至少在某些情况下会在逻辑语句中被求值为布尔值，但 TypeScript 不允许这样做：

# TypeScript 类型系统

这种额外的严格性有助于避免一些棘手的错误，所以让我们都衷心感谢 TypeScript 将我们从自身中拯救出来！

## 任意类型

我之前提到过的 `any` 类型，是变量、参数或函数返回值在未显式指定类型时将具有的类型：

```typescript
let accountBalance;
accountBalance = 15000;
accountBalance = "15000";
```

对于 `tsc` 来说，这两种赋值都是可以的，因为 TypeScript 会推断该变量的类型为 `any`。

当然，你也可以显式地将其声明为 `any`：

```typescript
let food: any = "pizza";
food = 123; // 现在这是允许的
```

即使你正在使用 `any` 类型（如果你认为需要使用它，你应该仔细考虑，因为通常你*并不*真的想使用它！），最好还是始终定义它，这样任何阅读你代码的人都知道你是有意将其设为 `any` 的。

## 数组

TypeScript 当然支持数组；哪个好语言不支持呢？就像变量一样，如果你不指定类型，类型将从初始化值中推断出来：

```typescript
const pets = [ "Belle", "Bubbles" ];
```

如果你初始化了一个空数组，或者根本没有初始化，那么类型 `any` 将被推断出来，就像变量一样。

这个 `pets` 数组变成了一个 `string` 数组，所以你不能之后这样做：

```typescript
pets = [ 42 ];
```

TypeScript 会对此报错，因为 `pets` 数组现在只能包含 `string`。

你也可以使用与标量变量略有不同的语法来显式地给数组指定类型：

```typescript
const pets: string[] = [ "Belle", "Bubbles" ];
```

你仍然使用 `:<type>` 语法，但数组 `[]` 表示法必须附加在类型之后。

那么，如果你有一个数组，你确实希望允许包含字符串、数字，甚至其他类型，该怎么办？嗯，这就是 `any` 类型可能正是你想要的用例：

```typescript
const pets: any[] = [ "Belle", 42 ];
```

但是，再次强调，请仔细考虑！这*真的*是你想做的吗，或者将其分成两个独立的数组会不会更好？只有你能决定；我只是建议你无论如何都要想清楚。

## 元组

元组只是一个具有特定数量元素且每个元素类型特定的数组。在纯 JavaScript 中，可能看起来像这样：

```typescript
const authors = [ "Frank", 46 ];
```

但关键的是，JavaScript 中没有任何强制约束。你可以把一个数字塞进第一个元素，甚至让数组有第三个元素。然而，在 TypeScript 中，这些都是强制执行的，声明它的语法略有不同：

```typescript
const authors: [ string, number ] = [ "Frank", 46 ];
```

这里，我们说 `authors` 数组必须有两个元素，第一个必须是 `string`，第二个必须是 `number`。因此，以下代码将无法编译：

```typescript
const authors: [ string, number ] = [ 46, "Frank" ];
```

这里的元素类型是错误的（它们颠倒了）。当你访问一个元素时，比如 `authors[1]`，将返回正确的类型，在这种情况下是 `string`。由于它是一个 `string`，你可以对其调用 `substr()` 方法，但尝试对 `authors[0]` 返回的元素执行相同操作会导致错误，因为 `number` 没有该方法可用。还要注意，访问已知索引范围之外的元素会导致错误，因此 `authors[2]` 将导致错误。

## 枚举

虽然 JavaScript 提供了字符串、布尔值和数字类型（尽管它是一种松散类型的语言，但这些类型在技术上仍然存在），但枚举是 JavaScript 本身不提供的东西；它们纯粹是 TypeScript 的构造。枚举的作用是使特定的数字序列更具可读性和表现力。例如，以下纯 JavaScript 代码：

```javascript
const Pizza = 0;
const FriedChicken = 1;
const IceCream = 2;
```

我们无需记住数值 1 代表炸鸡，这在我们那（我猜）糟糕透顶的不健康餐车销售系统中是件好事——我们可以在任何需要的地方使用变量 `FriedChicken`——但对许多开发者来说，这种方式仍然有些丑陋。使用 TypeScript 中的枚举（通过新的 `enum` 关键字声明），你可以更优雅地实现：

```typescript
enum Food { Pizza, FriedChicken, IceCream };
let myFavoriteFood: Food.FriedChicken;
alert(myFavoriteFood);
```

那个 `alert()` 调用会显示 1，因为 TypeScript 从零开始为 `Food` 枚举中的命名元素分配数字。`Pizza` 获得的值是 0。然后，后续每个值递增 1，因此 `FriedChicken` 被分配为 1，`IceCream` 被分配为 2（如果我们添加更多食物，以此类推）。

你也可以根据需要分配特定值，无论是从第一个元素开始，还是在中间任意位置。例如：

```typescript
enum Food { Pizza, FriedChicken = 500, IceCream };
let myFavoriteFood: Food.FriedChicken;
alert(myFavoriteFood);
```

现在，显示的值将是 500。但 `Food.Pizza` 的值仍然是 0，因为我们没有给它分配特定值。

现在，这里有个好问题留给你：不用在 playground 上尝试，`IceCream` 的值会是多少？它会是 2 吗，因为 TypeScript 会从它停下的地方继续编号？或者它会重新开始编号，所以分配为 0？不，它得到的值是 501。在任何你显式定义值的地方，TypeScript 都会从该值开始，为后续的每个项目递增 1。

## 函数

TypeScript 允许你声明一个函数类型。这是一种声明变量必须引用具有特定签名的函数的方式。例如：

```typescript
let myMathFunction: (num1: number, num2: number) => string;
```

现在，`myMathFunction` 只能被赋值为一个带有两个数字参数并返回字符串的函数。所以，这样是可以的：

```typescript
function add(n1: number, n2: number): string {
    return "" + n1 + n2;
}
myMathFunction = add;
```

但这样是不行的：

```typescript
function multiply(a: number, b: number): number {
    return a * b;
}
myMathFunction = multiply;
```

尽管 `multiply()` 返回的类型看起来是正确的——两个 `number` 相乘会得到一个 `number`——但为 `myMathFunction` 变量定义的约定规定，它引用的任何函数都必须返回一个 `string`，无论这是否合理。请注意，参数名称无关紧要，只有类型才重要。

## 对象

之前，你看到一条错误消息，似乎表明 TypeScript 正在对对象属性执行类型推断。事实上，它正是这样做的：

```typescript
let person = {
    firstName : "John", lastName : "Sheridan", age : 52
};
```

这里，TypeScript 推断出对象的类型，包括其属性，这被称为*对象类型*。这意味着，从此刻起，`person` 只能引用一个具有三个属性 `firstName`、`lastName` 和 `age` 的对象，并且它们的类型必须分别是 `string`、`string` 和 `number`。

即使稍后尝试赋值 `person = { }` 也会导致错误，因为 TypeScript 会认为属性类型不匹配。

类似地，尝试执行 `person = { a :"John", b : "Sheridan", age : 52 }` 也会出错，因为与函数类型不同，对于对象类型，属性名称*确实*很重要（这是合乎逻辑的：对象属性可以是任意顺序，因此 TypeScript 除了通过名称之外，无法可靠地确定类型）。

当然，如果你愿意，也可以更明确地声明：

```typescript
let person: {
    firstName: string, lastName: string, age: number
} = {
    firstName : "John", lastName : "Sheridan", age : 52
};
```

请注意，对象定义中的属性和值*没有*定义类型。那将是多余的，因为它们已经在对象类型定义中定义过了。

## Null、Void、Undefined 和 Never

另外三种类型在概念上是相互关联的，所以我将它们归为一组。让我们从 `null` 开始：

```typescript
let favoriteCar = "Camaro";
favoriteCar = null;
```

是的，TypeScript 有一个 `null` 类型，它与其他“类 null”类型不同。有趣的是，`null` 被认为是所有其他类型的子类型，这意味着你可以将它们赋值给任何东西：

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

如果你想大开眼界，可以试试 `let myFavoriteNumber: null = null;`。这意味着你只能将值 `null` 赋值给 `myFavoriteNumber`。
类似地，`let myFavoriteString: undefined = undefined;` 将只允许将 `undefined` 赋值给它。这可能没什么用，但这是这两种类型的一个有趣的副作用。最后，执行 `let favoriteCar = null;` 将导致 `favoriteCar` 被推断为类型 `null`，而不是你可能期望的 `any`，因此实际上这个变量只能被赋值为 `null`！

`void` 类型在概念上类似于 `any` 的对立面：它就像根本没有类型一样！`void` 类型通常仅作为函数的返回类型出现，表示该函数不返回任何值。虽然你可以将变量声明为 `void` 类型，但你只能给它赋值为 `null`（并且，只有在未启用 `strictNullChecks` 的情况下）。请注意，TypeScript 默认会推断返回类型，因此大多数情况下不需要指定 `void`，不过只要你知道它是正确的，那么显式指定可能更好。

最后，`never` 表示永远不会发生的值的类型。例如，`never` 是始终抛出异常或永不返回的函数表达式或箭头函数表达式的返回类型。当通过任何永远不可能为真的类型守卫收窄类型时，变量也会获得 `never` 类型。`never` 类型是所有类型的子类型，并且可以赋值给所有类型；但是，没有类型是 `never` 的子类型或可以赋值给 `never`（`never` 本身除外）。即使是 `any` 也不能赋值给 `never`。例如：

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

这三个函数的返回类型都是 `never`（对于最后一个函数，它是推断出来的）。`Never` 并不常用，但值得了解。

## 自定义类型别名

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

## 联合类型

有时候，你会遇到这样的情况：希望一个变量能够持有几种不同类型中的一种，或者希望一个参数能够接受多种类型中的一种，但又不想使用 `any`。在这种情况下，联合类型就是答案。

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

## TypeScript == “免费”的 ES6 特性！

回想一下，当你使用 `tsc` 编译 TypeScript 文件时，它实际上是在进行转译。它是从 TypeScript “编译” 到 JavaScript。之前，我说过 `tsc` 做的事情与 Babel 非常相似，在这方面确实如此。这意味着 TypeScript 支持大多数 ES6 特性。不过，它并非支持所有特性，所以了解哪些特性应该避免使用是件好事。幸运的是，这里有一个方便的表格可以参考：[`kangax.github.io/compat-table/es6`](https://kangax.github.io/compat-table/es6)。不过，我们不要只关注负面的，来谈谈一些你*可以*使用的特性吧！请注意，这里假设你已经具备一些 JavaScript 知识，所以我不会事无巨细地涵盖所有内容，但以下这些无疑是你应该了解的最重要的东西。

### let 和 const 关键字

首先，正如我目前展示的所有示例代码那样，你可以自由使用 `let` 和 `const` 关键字（`let` 用于你希望以后能改变其值的变量，`const` 用于你不希望改变其值的变量）。是的，你仍然可以使用 `var` 关键字，但建议你不要这样做，因为 `let` 和 `const` 都具有块级作用域，而不是 `var` 的全局作用域，这有助于避免许多隐蔽的错误。

### 块级作用域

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

# TypeScript 核心特性与最佳实践

## 变量作用域：`var`、`let` 与 `const`

大多数人会觉得，尽管 `greeting` 是在 `if` 块内部声明的，但你仍然可以在那里使用 `alert(greeting)` 并且它能正常工作，这有点奇怪。好吧，使用 `let` 就能解决这个问题！同样的代码，只需将 `var` 改为 `let`，就会导致 `greeting` 仅在其声明的块（本例中是 `if` 语句）内部可用。如果你在 TypeScript 游乐场中输入这段代码，它甚至会将其标记为错误。这有助于避免使用 `var` 时可能出现的一些有趣问题。`const` 也是如此，但使用 `const` 还能额外获得无法在之后修改变量值的特性。作为一般规则，你应该尽可能使用 `const`，在无法使用时使用 `let`，并避免使用 `var`，除非你有特定的理由使用它。

## 箭头函数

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

## 模板字面量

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

## 默认参数

使用 TypeScript，你还可以使用默认参数值。这意味着你可以这样做：

```
const multNums = (a: number, b: number = 10): number => a * b;
alert(multNums(3));
```

这里，我们说的是，如果调用 `multNums()` 时没有提供第二个数字，那么它应该使用默认值 10。因此，当这段代码执行时，`alert()` 中会得到 30。这是一个简单的事情，但最终能为你节省大量时间和额外代码，所以能在 TypeScript 中使用它真是太好了。

## 展开和剩余参数（以及额外福利：可选参数）

### 展开运算符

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

## 解构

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

## 类

我想在本章中介绍的最后一个主题是类。JavaScript（至少是 ECMAScript 5 及更高版本）支持类，但 TypeScript 稍微改变了语法，并增加了相当多的——等等——*类*！它确实让代码变得*更有类*的感觉！（我知道，我知道，一个糟糕的老爸笑话！）

### 属性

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

### 成员可见性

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

### 继承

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

### Getter与Setter

```typescript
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

方法前的 `get` 和 `set` 关键字分别表示 getter 和 setter 方法。这样做的好处是，你可以通过方法名来访问该成员。换句话说，`p.name` 等同于执行 `p.name()`，但你不能调用 `p.name()`，因为 TypeScript 会告诉你“此表达式不可调用。类型‘String’没有调用签名。”，这不过是一种花哨的说法，表示 getter 和 setter 不是通常意义上的方法，但当你访问或设置与方法名匹配的属性时，它们确实会执行。还要注意实际属性名使用了 `_name` 标识符。TypeScript 不要求使用下划线——你可以使用任何你喜欢的名称——但关键点是 getter 和 setter 的方法名不能与它们访问的私有属性名相同，而使用下划线前缀是一种流行的选择，以确保它们不相同，但在逻辑上仍保持某种关联。

另外，值得注意的一点是，你可以通过只提供 getter 来创建只读属性。另一种实现方式是在属性前加上 `readonly` 关键字：

```typescript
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

```typescript
class Planet {
    static theBorgLiveHere: boolean = true;
}
alert(Planet.theBorgLiveHere); // true
```

请注意，与你迄今为止看到的所有与类实例绑定并被称为实例成员的属性和方法不同，我们可以在不先创建 `Planet` 实例的情况下访问 `theBorgLiveHere` 的值。这正是静态的定义，而在 TypeScript 中就是这么简单！

## 抽象类

与类相关的最后一个主题是抽象类。抽象类就是本身不能被实例化的类。它始终被设计为供其他类继承的基类。它们与接口（我们将在下一章讨论的主题）具有类似的功能，但主要区别在于抽象类可以为方法提供一定程度的实现，而接口则不能。

因此，通过一个例子来说明：

```typescript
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

```typescript
class Earth extends BasePlanet {
    collapseToBlackHole(inAdditionalMass: number) {
        // 在这里施展打破物理定律的、类似《2001 太空漫游》中黑色石碑的魔法
    }
}
```

另一点需要注意的是，虽然 `BasePlanet` 实现了 `calcDiameter()`——因为根据行星半径计算其直径对所有行星来说都是一样的（嗯，基本上一样；毕竟这是一本关于编程的书，而不是天体物理学，所以我想我们可以忽略一些复杂性！）——但它并没有实现 `collapseToBlackHole()`。`BasePlanet` 中该方法的声明被标记为 `abstract`，就像该类本身一样，这是完全可行的操作！此外，它没有函数体，所以即使语法上允许，它也不会做太多事情。这意味着任何继承它的类必须实现该方法，就像 `Earth` 类所做的那样（再次强调，既然斯蒂芬·霍金不在这里纠正我们——愿伟人安息——我们将忽略这样一个事实：将任何天体坍缩成黑洞本质上归结为在足够小的直径内拥有足够大的质量，因此你可能也不需要每个子类都实现那个方法）。这是一种极好的方式，可以将通用功能“推”入基类，同时确保继承类实现那些在逻辑意义上成为基类有效实例所必须实现的内容。

## 总结

在本章中，你首次接触了 TypeScript。你了解了一些历史背景，然后看到了它为 JavaScript 带来的一些最重要的特性，包括类型（显然！）、ES6 特性如箭头函数、模板字面量和类。你学习了如何将 TypeScript 编译成 JavaScript，以及一些关于如何配置编译的知识。

在下一章中，我们将探讨 TypeScript 带来的更多内容，包括命名空间、模块、接口、装饰器等概念，以及一些关于调试的知识。一旦学完本章和下一章，你将掌握关于 TypeScript 的基础知识，在此基础上我们可以开始构建一些项目，并结合 Node、React 以及其他一些工具。但让我们不要本末倒置。请跳到下一章，继续学习 TypeScript！