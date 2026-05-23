# 6. 再谈几点：高级 TypeScript

在上一章中，我们开始将 TypeScript 视为项目中 JavaScript 的替代品（当然，你现在知道它实际上并没有取代 JavaScript，只是对其进行了显著增强）。现在是时候将旋钮调到十一档，探索 TypeScript 的其他一些方面了。

本章的标题中包含“高级”一词，不过本章的内容是否像人们通常理解的那样特别高级，还有待商榷。更准确的说法可能是，本章只是涵盖了一些额外的 TypeScript 主题，这些主题并不一定比上一章的其他主题更高级。我还会包含一些 TypeScript 特有的、在 JavaScript 中（至少是直接地）找不到的额外内容。

请注意，本章中的所有代码都旨在在 playground 中执行。你当然可以用 `tsc` 编译它，但要运行它，你需要一个 HTML 文件来加载它。Playground 会为你完成所有这些工作，因此对于像本章中这样快速、小型的内容，使用 playground 会更简单。

## 接口

接口提供了一种在代码中定义“契约”的方式，或者为必须与你的代码交互的代码定义契约。虽然类型本身在一定程度上做到了这一点，但接口将这一概念推向了更深的层次，并为你作为开发者提供了更强大的能力。

### 参数/对象接口

为了开始讨论 TypeScript 中的接口，让我们先看一个简单的 TypeScript 示例：

```typescript
function greet(person: any) {
  alert(`Hello, ${person.firstName}`);
}
const person = { firstName : "Frank" };
greet(person);
```

当然，这会在运行时弹出“Hello, Frank”的提示。但如果 `person` 没有 `firstName` 属性，那么你将会看到“Hello, undefined”。这甚至不是 TypeScript 的问题，只是基本的 JavaScript 行为。

像这样的情况正是接口发挥作用的地方：它们充当一种契约，你的代码必须遵守该契约以避免此类情况。让我们修改这个示例，创建一个接口：

```typescript
function greet(person: { firstName: string }) {
  alert(`Hello, ${person.firstName}`);
}
const person = { name : "Frank" };
greet(person);
```

该接口直接在 `greet()` 函数的参数列表中以内联方式定义。我们没有为 `person` 参数命名一个类型，而是提供了一个对象，并在该对象中列出了该对象必须具有的属性和它们的类型。有了这个设置，对 `greet()` 的调用将导致编译器错误，因为这里传递给 `greet()` 的对象没有 `firstName` 属性，它有一个 `name` 属性，根据接口定义的契约，这是错误的。这证明了 TypeScript 正在对定义的接口执行类型检查。

现在，应该很明显，像那样“内联”定义接口可能不是最佳做法。如果我们有另一个函数也需要相同的契约，我们就需要在两个地方重复该接口。我相信你能猜到，TypeScript 提供了一种将接口定义与其使用分离的方法：

```typescript
interface IPerson {
  firstName: string;
};
```

接口的名称可以是任何你想要的，但我喜欢像这里这样在它前面加上一个大写字母 `I`，这样我一眼就能将其与类名等区分开来。

现在，我们可以像内联定义时那样使用该接口：

```typescript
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

```typescript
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

你可以像第一个示例那样，完全不使用接口来单独定义对象，或者你可以定义第二个接口并使用它，或者你可以使用可选参数来避免这个问题，这通常是最好的选择。如果你在接口中的属性名后面加上一个 `?`，那就意味着它是可选的，现在它就能工作了：

```typescript
interface IPerson {
  firstName: string;
  hairColor?: string;
};
function greet(person: IPerson) {
  alert(`Hello, ${person.firstName}`);
}
greet({ firstName : "Frank" }); // 现在可以了
```

### 接口中的方法

接口不仅仅用于定义对象属性，你还可以在接口中定义方法：

```typescript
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

### 接口与类

在大多数提供类和接口的面向对象语言中，类可以实现接口以确保它们提供给定的契约，TypeScript 也不例外：

```typescript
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

### 扩展接口

与类一样，接口可以扩展其他接口，这样你就可以根据需要构建它们：

```typescript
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

**注意**

接口不会以任何方式、形状或形式编译成 JavaScript。它们完全是 TypeScript 在编译时使用的构造。如果你查看这些示例生成的任何代码（请记住，你始终可以在 TypeScript 游乐场的右侧实时看到），你会发现所有接口信息都被完全剥离了。

## 命名空间与模块

命名空间和模块是两个概念，它们通过以某种逻辑方式对代码进行分区来帮助你组织 TypeScript 代码。我们将从两者中较简单的一个开始（至少在我看来是这样），即命名空间。

### 命名空间

简单来说，命名空间是一个包含其他代码的 JavaScript 对象。它为这些代码提供了一种包装器，从而使其脱离全局作用域（在 JavaScript 中避免全局作用域污染对于避免不可预见的后果始终至关重要，并且由于 TypeScript 会编译成 JavaScript，因此该规则同样适用于 TypeScript）。

创建命名空间很容易：

```typescript
namespace MyFirstNamespace {
  export let homeworld = "Jakku";
  export function sayName() { alert("Rey"); };
}
```

不出所料，`namespace` 关键字表示一个命名空间定义，然后你给它一个名称（`MyFirstNamespace`），然后像任何其他代码块一样，用大括号打开和关闭该块。在块内部，你定义的任何内容都只能在该命名空间内访问，除非你使用 `export` 导出它。如你所见，你可以导出变量和函数，然后可以像这样访问它们：

```typescript
namespace MyFirstNamespace {
  export let homeworld = "Jakku";
  export function sayName() { alert("Rey"); };
}
alert(MyFirstNamespace.homeworld);
MyFirstNamespace.sayName();
```

你也可以从命名空间中导出类和接口：

```typescript
namespace MyFirstNamespace {
  export class Jedi { }
  export interface RebelScum { }
}
```

为了理解这一点，查看从上述 TypeScript 代码生成的 JavaScript 代码可能会有所帮助：

```javascript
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

```typescript
namespace MyFirstNamespace {
  export let homeworld = "Jakku";
}
const homeworld = "Coruscant";
alert(MyFirstNamespace.homeworld); // Jakku
alert(homeworld); // Coruscant
```

当你正确使用命名空间时，无需担心命名冲突，这在大型代码库中确实是一个需要避免的好问题！

虽然命名空间可以帮助你在单个文件中组织代码，但当你意识到可以将它们拆分成多个文件时，它们会变得更有用一些：

```typescript
// app.ts
SomeNS.someFunc1();
SomeNS.someFunc2();
// file1.ts
namespace SomeNS { export someFunc1() { } }
// file2.ts
namespace SomeNS { export someFund2() { } }
```

但是，要使其工作，你必须在运行应用程序的 HTML 文件中导入生成的两个 `.js` 文件（`file1.js` 和 `file2.js`）（当然，你还需要导入 `app.js`）。仅仅因为它们在 `app.ts`（以及最终的 `app.js`）中被使用，并不意味着它们会自动可供使用。与其在 HTML 文档中导入多个 `.js` 文件，不如让 `tsc` 为你打包它们：

```bash
tsc --outFile main.js file1.ts file2.ts app.ts
```

这将生成一个单一的 `main.js` 文件，其中包含 `file1.ts`、`file2.ts` 和 `app.ts` 的（编译后的）内容。

**注意**

像这样打包时，你必须注意顺序可能很重要。文件会按照你提供的顺序进行拼接，因此如果拼接的结果是某些代码引用了在最终输出文件中未按正确源顺序排列的其他代码（意味着引用代码引用了在其之后定义的代码），那么你可能会遇到运行时错误。在这里，如果你将 `app.ts` 放在 `file1.ts` 和 `file2.ts` 之前，那么 `app.ts` 中的代码在尝试使用这两个文件中定义的某些内容时可能会抛出运行时错误，因为它们将出现在最终 `main.js` 文件中 `app.ts` 内容*之后*。

比打包或导入单独的 `.js` 文件并担心其顺序更好的方法是使用 TypeScript 特定的语法来导入命名空间，即 `///` 符号。要使用它，在 `app.ts` 文件中，你可以这样写：

```typescript
/// <reference path="file1.ts" />
/// <reference path="file2.ts" />
```

TypeScript 在编译时会负责将这些文件打包在一起。在这种情况下，你只需指定输出文件，而不需要指定所有输入文件，TypeScript 会处理其余的事情，包括确保文件顺序正确。

一旦你完成了代码的打包或正确导入，另一件可以做的事情是通过在命名空间中为内容创建别名来减少输入量：

```typescript
import h = MyFirstNamespace.homeworld;
```

这样，你就可以直接使用 `alert(h)` 来看到 “Jakku”。如果需要，你可以深入嵌套的命名空间（意思是，你可以根据需要为嵌套命名空间中的任意层级创建别名），或者如果你想使用更短/更简单/更符合逻辑的名称，也可以为整个命名空间本身创建别名。

哎呀，我刚才提到了嵌套命名空间，对吧？这是我想介绍的关于命名空间的最后一点：它们确实可以嵌套！请看：

```typescript
namespace SomeNS {
  export namespace InnerNS {
    export someFunc() { }
  }
}
SomeNS.InnerNS.someFunc();
```

引用 `someFunc()` 需要我们深入嵌套的命名空间层级，这就是我之前提到的别名的作用。如果你愿意，你可以这样做：

```typescript
import sf = SomeNS.InnerNS.someFunc;
sf();
```

这样简洁多了——不过它是否真的更好，只有你自己能决定！
使用命名空间，无论是嵌套的还是非嵌套的，如何组织和分组你的代码完全取决于你，只要它最有意义，这就是最重要的收获。

如果你觉得命名空间很像类和接口，那么我认为这是一个合理的观察。当然，它们并不相同——例如，你不能像实例化类那样实例化命名空间，也不能像实现接口那样实现命名空间——但它们确实起到了类似的分区作用。但命名空间更轻量级，纯粹是关于代码组织，而类是关于*事物*，接口是关于*契约*，所以和任何事情一样，选择适合当前任务的工具。

### 模块

模块是另一种组织代码的方式，事实上，在许多方面，它比命名空间更强大。
一个模块被定义为任何在顶层（意味着不在函数内部）包含一个或多个 `import` 或 `export` 语句的 TypeScript 源文件。任何不满足此要求的源文件都被视为普通的脚本源文件，其内容将像往常一样在全局作用域中可用。

模块代表它们自己的作用域，换句话说，模块内部的任何内容对模块外部都是不可见的，除非显式导出（并在其他地方随后导入），同样，模块内部的代码也不能触及自身外部的任何内容，除非显式导入。这与命名空间类似，但请记住，命名空间总是至少导致命名空间对象本身存在于全局作用域中；这是主要的区别。

在代码层面，你可以从模块中导出任何你喜欢的内容（假设这是在名为 `Modules` 的文件中）：

# 模块

```typescript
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

```typescript
Import { addFirst } from "./MyModule"
```

之后，你可以像执行任何其他函数一样执行它：

```typescript
addFirst("Riker"); // 姓氏不对，但这不是重点！
```

或者，你可以像这样编写你的模块：

```typescript
function addFirst(inLast: string): string {
    return "Jean Luc " + inLast;
}
export addFirst;
```

是否要将 `export` 与你正在导出的定义分开，这实际上只是一个风格选择的问题。但是，使用后一种方法，你还可以做其他事情：

```typescript
export { addFirst as myAddFirstFunc }
```

现在，`addFirst` 将不可用于导入，而 `myAddFirstFunc` 将取而代之。通过这种方式，你可以让模块内部使用的名称与外部暴露的名称不同。再次强调，这主要是风格问题。

如果你想导入整个模块，有一个方便的快捷方式：

```typescript
import * as TheModule from "./MyModule"
```

模块也可以有一个默认导出。你只需在你想要设为默认导出的项目后面，在 `export` 关键字后使用 `default` 关键字：

```typescript
export default let captain = "Picard";
```

这样做的好处是，现在你的导入可以这样写：

```typescript
import cap from "./MyModule"
```

这只是让语句更简单一点；仅此而已。

模块的一个好处是你永远不必担心加载顺序，即各种 JavaScript 文件被加载的顺序。模块是声明式的，意味着一切都基于导入和导出。这之所以可行，是因为模块需要一个加载器。你看，浏览器本身不知道如何处理模块。相反，一个加载器——它只是一些知道如何加载模块的 JavaScript——会负责处理。

多年来，已经发展出几种相互竞争的模块格式和加载器机制。有些在导入和导出方面提供了略有不同的语法。也许最著名且使用最广泛的模块加载器叫做 SystemJS。要使用它，你必须先安装它：

```bash
npm install --save systemjs
```

然后，在加载你的应用的 HTML 文件中，不要直接加载 `app.js`，而是加载模块加载器：

当然，如果你愿意，可以将该文件移动到其他位置；没有必要把它留在 `node_modules` 中。但无论哪种方式，之后，你需要在页面中添加一些新代码：

```javascript
SystemJS.config({ baseURL : "/",
    packages : { "/" : { defaultExtension : "js" } }
});
SystemJS.import("app.js");
```

这会配置模块加载器，为其提供解析模块的基础 URL，并允许你指定要加载哪些模块（这里，它只是说加载目录中存在的所有模块）。之后，你告诉加载器加载你的起始文件 `app.js`，剩下的就交给它了！`app.js` 中的任何导入，以及任何模块中的任何导出，现在都将由加载器处理。你在原始 TypeScript 源文件中编写的所有导入和导出都将被编译成知道如何与模块加载器交互的 JavaScript，然后加载器将负责加载所有内容并确保一切按需顺序排列。

# 装饰器

装饰器是 JavaScript 的一个有趣补充，在撰写本文时仍处于提案阶段，但 TypeScript 将其作为实验性功能提供。要使用它们，你必须在 `tsconfig.json` 文件中添加 `experimentalDecorators: true` 选项（或者，你也可以将 `--experimentalDecorators` 开关传递给 `tsc`，事实上，如果你宁愿根本没有配置文件但仍想使用这类选项，你可以对 `tsconfig.json` 中的大多数选项都这样做）。

装饰器本质上是你可以添加到许多代码元素定义中的元数据。如果你曾经见过其他语言（如 Java）中的注解，那么你已经熟悉了基本概念。装饰器以 `@<name>` 的形式表示，其中 name 必须在运行时求值为一个函数。这个函数将被传递关于被装饰元素的信息。

例如，假设我们想在一个类的构造函数中提供一些日志记录。进一步假设，出于某种原因，我们不想修改类内部的代码（也许我们自己没有编写它，并且不想弄乱别人提供的代码）。为此，你可以使用类装饰器。你可以这样做：

```typescript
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

> 注意
>
> 你可能会看到不同的 VM 值，或者根本看不到任何 VM 值，也可能它显示在右侧。这些情况都是正常的。VM 标记是 Chrome 开发者工具（以及其他一些浏览器的开发者工具）在无法识别某些 JavaScript 的源代码时使用的。VM 代表虚拟机，指的是 JavaScript 虚拟机，它最终当然是代码的源头。这种情况在使用 JavaScript 的 `eval()` 函数时经常发生，考虑到 TypeScript playground 的工作原理，不难想象它可能在某个环节被调用来实现所有功能，所以在某处看到这些 VM 字符串并不奇怪。它们对于我们在这里所做的工作也无关紧要，但了解其含义有助于避免潜在的困惑，即为什么你运行代码时看到的内容与这里打印的内容并非 100% 相同。

其他类型的装饰器如下：

*   **方法装饰器** – 放置于方法声明之前。装饰器函数将接收静态类的构造函数或实例成员的类的原型、被装饰方法的名称以及该方法的描述符。
*   **访问器装饰器** – 放置于访问器声明之前。装饰器函数将接收静态类的构造函数或实例成员的类的原型、被装饰访问器的名称以及该访问器的描述符。
*   **属性装饰器** – 放置于属性声明之前。装饰器函数将接收静态类的构造函数或实例属性的类的原型以及被装饰属性的名称。
*   **参数装饰器** – 放置于函数参数列表中参数名称之前。装饰器函数将接收静态类的构造函数或实例成员的类的原型、被装饰参数的名称以及该参数在函数参数列表中的序号索引。

# 装饰器工厂

有时，你可能希望向装饰器传递信息以改变其行为。为此，你可以创建一个装饰器*工厂*。简单来说，这是一个返回函数的函数。返回的函数是实际的装饰器函数，而返回它的函数则是装饰器工厂。

这听起来可能有点令人困惑，让我们通过代码来看一下：

```typescript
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

# 第三方库

TypeScript 本身已经非常出色，但现代软件几乎不可能仅靠一种语言构建。你几乎肯定需要引入第三方库来辅助开发，而使用 TypeScript 完全可以做到这一点。

首先，显而易见的是，你可以使用任何你熟悉和喜爱的 JavaScript 库。一旦你的 TypeScript 被编译成 JavaScript，它既不知道也不关心你使用了哪些其他 JavaScript 代码。

但你也可以引入第三方 TypeScript 库，而这正是本节要讨论的主要内容。大多数情况下，你会像使用 NPM 中的任何其他模块一样，使用 NPM 将它们导入到你的项目中。

例如，假设你想在代码中使用流行的 Lodash 库。首先，你需要像安装其他 NPM 模块一样安装 Lodash：

```bash
npm install --save lodash
```

但现在，还有一个额外的步骤——你还必须导入另一个相关的库：

```bash
npm install --save-dev @types/lodash
```

这个额外的库被称为类型声明文件，有时也称为类型绑定文件，它负责告诉 TypeScript（更具体地说是 `tsc`）Lodash 使用和提供的所有类型信息。完成这一步后，你就可以在 TypeScript 代码中使用 Lodash 了：

```typescript
import * as _ from "lodash";
_padStart("TypeScript + Lodash = COOL!", 10, "*");
```

就这么简单！更棒的是，由于有了那个类型声明文件，`tsc`（以及你选择的 TypeScript 开发工具）能够以 TypeScript 的方式理解 Lodash，从而可以提供与你自己的代码相同的警告、错误和智能提示功能。

在 NPM 中，大多数提供 TypeScript 绑定的库都有一个以 `@types` 为前缀的辅助库，因此在选择库时你应该寻找这些。当然，并非所有库都提供它们，但这可能会成为你决定使用哪些库、不使用哪些库的一个考量因素。

> 注意
>
> 有一点需要注意：如果你使用这样的库，你几乎肯定需要在 `tsconfig.json` 中添加一个排除规则，以跳过 `node_modules` 目录。如果不这样做，`tsc` 将尝试重新编译该目录中的任何 `.ts` 文件。

# 调试 TypeScript 应用

由于 TypeScript 会编译成 JavaScript，你当然可以直接使用与其他时候相同的工具来调试 JavaScript，无论是浏览器开发者工具还是某种完整的 IDE。但这并不理想，因为你调试的不是你编写的代码，而这通常不是你想要做的。此外，输出的 JavaScript 可能与输入的 TypeScript 看起来差异很大，因此即使你想这样做，也可能颇具挑战性。

鉴于 TypeScript 并非直接执行的代码，这似乎排除了使用调试器单步执行代码或执行调试器允许的其他操作的可能性。当然，你总是可以回归到使用老派的 `console.log()` 进行调试，有时这甚至比完整的调试器更简单，但大多数开发者更喜欢使用合适的、专门构建的工具，调试器就是其中之一。

幸运的是，有一种解决方案可以让你使用与常规 JavaScript 相同的大部分调试工具，而且非常简单：**Source Map**。

## Source Map

Source Map 是一个附加文件，当你为 `tsc` 命令添加 `--sourceMap` 选项时，它就会被生成：

```bash
tsc --sourceMap app.ts
```

使用该选项后，你会发现，在生成的 `app.js` 文件旁边，现在还会有一个 `app.js.map` 文件。这个文件为调试工具提供了…… 听好了…… 一个*映射*（你肯定没想到吧！），它将原始的 TypeScript 源代码与生成的 JavaScript 源代码关联起来。

就是这么简单！

想看看这样的文件长什么样吗？给你：

```json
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

```javascript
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

一个窗口截图，展示了 `app.ts` 的调试过程，第四行被高亮显示。

图 6-4
使用 Chrome 开发者工具调试 TypeScript

执行暂停在 `alert()` 这一行，我们可以检查变量、单步执行代码，以及执行一个合适的调试器所允许的所有其他操作。
很酷，对吧？

## 可选链与空值合并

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

## 总结

在本章中，你学习了一些更多的 TypeScript 概念，这些概念可能被认为是“高级”的（尽管这个形容词有待商榷）。我们讨论了诸如接口、命名空间、模块、装饰器、第三方库使用以及使用 Source Map 进行调试等内容。结合本章和上一章的内容，你现在已经具备了扎实的 TypeScript 知识基础。
在下一章中，我们将介绍构建应用所需的另一个工具：Webpack。