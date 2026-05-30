# 在此处执行任何清理任务

pass

清单 6-8 证明我们可以用一个类替换另一个类；只要两个类中都实现了所调用的任何方法，父类和子类就完全可以互换。

**清单 6-8.** *类的多态性允许我们用一个类替换另一个类。*

```python
p = person()

p.SetName('Alan Harris')

p.SetDateOfBirth(Convert.ToDateTime('1/1/2009'))
```

**130**

第 6 章 n﻿ 高级开发

```python
h = humanBeing()

h.SetName('Tom Smith')

h.SetDateOfBirth(Convert.ToDateTime('2/2/2009'))

objects = []

objects.append(p)

objects.append(h)

for o in objects: print o.GetName()
```

你可能会认为我们的例子有点牵强。从技术上讲，任何实现了`.GetName()`方法的类都可以在清单 6-8 中工作，而这正是关键所在。IronPython 广泛依赖于所谓的**鸭子类型**。这是一个强大的特性，尽管对于习惯于静态类型语言的开发者来说，它有点令人不安。

n**注意** *鸭子类型*：如果它看起来像鸭子，叫起来像鸭子，那它就是鸭子。这意味着，作为一种动态语言，IronPython 会宽松地允许一个类被另一个类替换，从而使代码能够操作不同的对象类型和方法，就好像它们是相同的一样。

在 IronPython 中，如果两个类实现了相同的正在使用的方法，那么从所有实际目的来看，它们就是可互换的。这带来了一些独特的机会，并真正打开了开发的大门，尽管需要小心谨慎以确保事情不会失控。在你习惯这种对象处理方式之前，要跟踪幕后结构上发生的事情有点棘手，并且你可能会遇到偶尔难以修复的错误。另一方面，我们被允许创建一些真正有用、可重用的组件，而无需我们的用户实现复杂的接口。

**即插即用**

在我看来，IronPython 比较酷的用途之一是作为用其他语言编写的应用程序的**插件**或脚本引擎。作为一名日常使用 C# 的开发者，我发现将 IronPython 库用于我的应用程序有助于降低我当前正在处理的任何项目的维护需求——或者允许快速原型设计新功能。

因此，我开始依赖一些简单的设计模式，这些模式甚至能大大缩短*那些*任务。面向对象编程的继承和多态方面在这方面至关重要，我们很快就会看到。

第 6 章 n﻿ 高级开发

**131**

n**注意** *插件*是父应用程序的扩展。例如，如果你是 Firefox 用户，你可能熟悉各种用户创建的、用于添加或修改浏览器本身功能的附加组件。

我是 Web Developer Toolbar、Firebug 和 ShowIP 等插件的忠实粉丝。还有一些插件可以在 IE 和 Firefox 标签页之间切换，这可以在 Web 开发中节省大量时间。

幸运的是，从 C# 或 VB 调用 IronPython 代码是一项直接的任务，但这有一些注意事项。IronPython 类与传统的 .NET 类之间的关系不是 1 对 1 的。因此，你会发现需要克服一两个障碍。但是，如果你创建了一个小的插件框架以便在其他项目中重用，那么即使这个工作量也可以显著减少。

最值得注意的障碍是你将遇到的第一个：究竟*如何*从其他 .NET 代码调用 IronPython？微软提供了一个 *ScriptEngine* 类，允许你挂接 IronPython 引擎并在你的 IronPython 代码和宿主代码之间进行通信。在本章的剩余部分，我们将研究一种以可重用方式设置 *ScriptEngine* 的方法；我们不希望到处创建 *ScriptEngines*。更重要的是，我们可能希望在其他地方重用这个插件架构。可重用性将是一个贯穿始终的主题。

那么，在哪里可以找到这个 *ScriptEngine* 类呢？当你安装 IronPython 时，会包含几个库供你在 .NET 应用程序中使用。我们将使用的四个库是 **IronPython.dll**、**IronPython.Modules.dll**、**Microsoft.Scripting.dll** 和 **Microsoft.Scripting.Core.dll**。这些库公开了各种函数，这些函数有助于使用 IronPython，并提供从 IronPython 类文件中修改和检索信息的方法。

在我们深入探讨完整的插件架构之前，我们将使用这些库构建一个简单的应用程序，并研究如何从 C# 调用我们的类。

**架构灵活性**

创建一个新的 Visual Studio 项目；选择“空项目”类型，这将为我们创建一个空的解决方案文件。将项目命名为 *Plugin*。单击“确定”创建空项目解决方案（图 6-6）。

n**提示** 对于大多数项目，我发现最好创建一个包含所有子项目的父解决方案。例如，如果我要为会计部门构建一个应用程序，我可以创建一个空的父解决方案，其下包含 UI、Data 和 Business 项目。这有助于实施良好的关注点分离，并理想地促进未来的代码重用。

![Image 61](img/index-155_1.png)

![Image 62](img/index-155_2.png)

**132**

第 6 章 n﻿ 高级开发

**图 6-6.** *创建一个名为 Plugin 的空父解决方案*

接下来，我们将向解决方案添加一个 C# 项目。右键单击空解决方案，然后单击“添加”➤“新建项目”。添加一个名为 *ConsoleUI* 的新控制台应用程序，然后单击“确定”（图 6-7）。

**图 6-7.** *将 ConsoleUI 项目添加到 Plugin 解决方案*

![Image 63](img/index-156_1.png)

第 6 章 n﻿ 高级开发

**133**

最后，我们应该向项目添加一个类库。右键单击解决方案，然后单击“添加”➤“新建项目”。通过单击“确定”，向解决方案添加一个名为 *IPEngine* 的新类库（图 6-8）。

**图 6-8.** *将 IPEngine 类库添加到 Plugin 解决方案* n**注意** *类库*是可以作为引用添加到其他应用程序的独立代码组件。它们包含一个或多个类，并且可以向调用代码公开方法和属性。它们是创建可重用代码的极其有效的开发工具。问题是它们不像典型应用程序那样可以直接执行；它们的文件扩展名是 *.dll*（动态链接库），并且只能由调用它们的可执行文件使用。

如果你的 Visual Studio 解决方案看起来像图 6-9，那么我们就准备好开始了！

![Image 64](img/index-157_1.png)

**134**

第 6 章 n﻿ 高级开发

**图 6-9.** *解决方案已设置好。*

**调用 IronPython 代码**

在我们能够在应用程序中使用 IronPython 代码之前，我们需要添加对本章前面提到的库的引用。右键单击 *IPEngine* 项目，然后单击“添加引用”。单击“浏览”选项卡；你需要找到 IronPython 安装在硬盘上的目录。对我来说，那是 *C:\Program Files\IronPython 2.0*。一旦你浏览到正确的文件夹，你会看到文件夹中列出了各种文件。按住 Ctrl 键并左键单击 **IronPython.dll**、**IronPython.Modules.dll**、**Microsoft.Scripting.dll** 和 **Microsoft.Scripting.Core.dll**。单击“确定”将它们添加到 *IPEngine* 项目（图 6-10）。

n**警告** 与我们之前的一些应用程序不同，这个应用程序难度更高，需要我们编写更多的代码。因此，在早期的各个阶段编译它会产生错误。*这完全没问题*。这个应用程序有很多连接代码，并且我是按特定顺序讲解的。如果事情没有编译成功，但你还没有完成这一节，很可能是因为某些东西即将被添加，但需要先解释才能将其放入上下文中。

*IPEngine* 项目将包含一个名为 *Class1.cs* 的类文件。将其重命名为 *EngineManager.cs*。在文件顶部，我们需要导入我们希望在文件中使用的库中的代码（清单 6-9）。

![Image 65](img/index-158_1.png)

第 6 章 n﻿ 高级开发

**135**

**图 6-10.** *我们需要将 IronPython 库添加到项目中。*

**清单 6-9.** *EngineManager 类的开头*

```csharp
using IronPython.Hosting;

using Microsoft.Scripting.Hosting;

namespace IPEngine

{

public class EngineManager

{

}

}
```

我们与 IronPython 代码的通信将由一个名为 *ScriptEngine* 的对象处理。它依赖 *ScriptSource*、*ScriptScope* 和 *ObjectOperations* 对象在 IronPython 和调用类之间传递数据。让我们为类添加私有变量来设置这些对象（清单 6-10）。

# 第 6 章 高级开发

**清单 6-10.** 在 `EngineManager.cs` 中设置 IronPython 通信所需的对象

```csharp
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;

namespace IPEngine
{
    public class EngineManager
    {
        private ScriptEngine engine;
        private ScriptSource source;
        private ScriptScope scope;
        private ObjectOperations operations;
    }
}
```

请记住，我们总是希望尽可能多地将信息隐藏在抽象之后。因此，让我们创建一个 `Initialize` 方法来为我们处理设置工作，以便对调用代码隐藏细节（清单 6-11）。

**清单 6-11.** 在 `EngineManager.cs` 中创建 `Initialize` 方法来处理设置

```csharp
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;

namespace IPEngine
{
    public class EngineManager
    {
        private ScriptEngine engine;
        private ScriptSource source;
        private ScriptScope scope;
        private ObjectOperations operations;

        /// <summary>
        /// 设置 IPEngine 以供调用代码使用。
        /// </summary>
        /// <param name="file">要执行的 IronPython 源文件名。</param>
        public void Initialize(string file)
        {
            engine = Python.CreateEngine();
            source = engine.CreateScriptSourceFromFile(file);
            scope = engine.CreateScope();
            operations = engine.Operations;
        }
    }
}
```

**注意** 方法顶部的 `///` 注释是 XML 文档。这类似于 Python 中 *docstring* 的用法，它描述了该方法，以便在其他地方提供有用的说明。它们完全是可选的，但我发现它们非常有用。稍后当你在 `ConsoleUI` 应用程序中调用这些方法时，你会看到这些信息出现在你键入时显示的 IntelliSense 中，因此清晰和简洁的结合是最好的。通常，“是什么”和“为什么”比“怎么做”更适合作为注释；我会阅读你的代码来了解你是如何实现某事的；如果需要弄清楚原因，我会阅读你的注释。

接下来，我们需要提供一种机制，通过该机制可以引用类并调用方法。我们将创建一个 `Execute` 方法来处理此操作（清单 6-12）。

**清单 6-12.** `EngineManager` 类的第一个完整版本

```csharp
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;

namespace IPEngine
{
    public class EngineManager
    {
        private ScriptEngine engine;
        private ScriptSource source;
        private ScriptScope scope;
        private ObjectOperations operations;

        /// <summary>
        /// 设置 IPEngine 以供调用代码使用。
        /// </summary>
        /// <param name="file">要执行的 IronPython 源文件名。</param>
        public void Initialize(string file)
        {
            engine = Python.CreateEngine();
            source = engine.CreateScriptSourceFromFile(file);
            scope = engine.CreateScope();
            operations = engine.Operations;
        }

        /// <summary>
        /// 获取 IronPython 文件执行后的结果。
        /// </summary>
        /// <typeparam name="EngineResults">来自 IronPython 类的泛型结果。</typeparam>
        /// <param name="className">要引用的类名。</param>
        /// <param name="methodName">要执行的方法名。</param>
        /// <returns>IronPython 执行的结果。</returns>
        public EngineResults Execute<EngineResults>(string className, string methodName)
        {
            source.Execute(scope);
            var classObj = scope.GetVariable(className);
            var classInstance = operations.Call(classObj);
            var classMethod = operations.GetMember(classInstance, methodName);
            var results = (EngineResults) operations.Call(classMethod);
            return results;
        }
    }
}
```

**提示** `Execute` 方法有一些独特的语法。`<EngineResults>` 部分意味着我们正在向调用类返回一些泛型信息。我们告诉 C#，我们不知道它将是字符串、`int` 还是某种类型的对象。这些细节将由调用代码来处理。

就是这样——说真的。我们可以使用这个简单的类来执行我们想要的任何 IronPython 代码。但我们应该从小处着手；引入的复杂性越多，事情变得混乱的可能性就越大。下一步你需要在 Visual Studio 之外进行：导航到你的驱动器上 `Plugin` 解决方案所在的文件夹，并在其中创建一个名为 `Scripts` 的新文件夹。现在打开你选择的文本编辑器，在该文件夹中创建一个名为 `pluginTest.py` 的文件。

我们将把 IronPython 脚本存放在这个文件夹中，以保持整洁有序。

在 `pluginTest` 文件中，输入清单 6-13 中所示的代码并保存。

**清单 6-13.** 用于测试插件库的一个非常基础的 IronPython 类

```python
class pluginTest:
    def HelloPlugin(self):
        message = 'Hello via the plugin!'
        return message
```

**注意** 在 Visual Studio 的商业版中，创建整个文件和文件夹的过程会大大加快，你可以直接在 IDE 中添加“解决方案文件夹”等。

现在选择“生成” ➤ “生成解决方案”，并更正出现的任何错误（希望没有！）。生成成功后，右键单击 `ConsoleUI` 项目，然后选择“添加引用”。导航到包含 `IPEngine` 项目的文件夹；在里面你会看到几个文件夹。你需要导航到 `bin`，然后到 `Debug`。在 `Debug` 文件夹中，你会看到几个 `dll` 文件。选择 `IPEngine.dll`，然后单击“确定”将其添加到 `ConsoleUI` 项目中。

添加完成后，让我们尝试一下。打开 `Program.cs` 文件；将其修改为清单 6-14 中的代码。你需要修改 IronPython 脚本文件的路径，使其与你创建项目的位置匹配。

**清单 6-14.** 调用插件库来运行我们的 `pluginTest` 代码

```csharp
using System;
using IPEngine;

namespace ConsoleUI
{
    class Program
    {
        static void Main(string[] args)
        {
            var e = new EngineManager();
            e.Initialize(@"C:\Python\Plugin\Scripts\pluginTest.py");
            Console.WriteLine(e.Execute<string>("pluginTest", "HelloPlugin"));
            Console.Read();
        }
    }
}
```

![Image 66](img/index-163_1.png)

**提示** 这是对库中定义的泛型方法的后续说明。我们的调用代码告诉库，我们期望 `Execute` 方法的返回类型是 `string` 类型。这是静态类型语言和动态类型语言之间差异的一个经典例子：在纯 Python 中，我们不需要如此明确，也不需要专门为了允许泛型访问而做出调整。

现在，如果你按 F5 运行此应用程序，你应该会发现你的 IronPython 脚本已被执行（图 6-11）。

**图 6-11.** 通过 C# 调用 IronPython

**提示** 在包含类库（尤其是多个类库）的解决方案中，一个库可能依赖于解决方案中的另一个库。如果生成顺序不正确，你会不断遇到错误，并且可能不清楚原因。右键单击解决方案，然后选择“项目生成顺序”。在这里，你可以调整生成或运行解决方案时项目的编译顺序；在我们的例子中，请确保 `IPEngine` 排在 `ConsoleUI` 之前。你还可以在名称恰当的选项卡中设置依赖关系；`ConsoleUI` 依赖于 `IPEngine`。通常，如果你在设计时考虑的是 *n* 层架构，那么 UI 将是最后编译的部分，并且会直接依赖于任何业务层库，而业务层库本身又依赖于数据层库。

## 创建插件基类

尽管我们目前的做法在执行 IronPython 代码方面相当成功，但作为开发者，通过一个基类来标准化我们的插件，以便我们想要使用的任何插件对象都保证具有一些基本功能，这将使我们受益。

一个有用的插件基类应具有以下属性：

- 插件实例的唯一 ID
- 有用的显示名称
- 插件在磁盘上的位置
- 描述插件当前状态的枚举
- 要使用的类的名称
- 要执行的方法的名称

对于插件状态的枚举，我们可以从以下内容开始：

1. 不可用
2. 已加载
3. 失败

右键单击 `IPEngine` 项目，然后选择“添加新项”。向项目中添加一个名为 `BasePlugin.cs` 的类。修改 `BasePlugin` 中的代码，使其看起来像清单 6-15 中的代码。

**清单 6-15.** `BasePlugin.cs` 中插件的抽象基类

```csharp
using System;

namespace IPEngine
{
    public abstract class BasePlugin
    {
        public enum pluginStatus
        {
            Unavailable,
            Loaded,
            Failed
        }

        public string id { get; private set; }
        public string displayName { get; private set; }
        public string className { get; private set; }
        public string methodName { get; private set; }
        public string fileLocation { get; private set; }
        public pluginStatus status { get; private set; }

        /// <summary>
        /// 为插件初始化一个唯一 ID。
        /// </summary>
        public void SetPluginID()
        {
            if (!String.IsNullOrEmpty(id)) { throw new Exception("插件 ID 已被定义。"); }
            id = Guid.NewGuid().ToString().ToLower();
        }

        /// <summary>
        /// 设置插件的友好显示名称。
        /// </summary>
        /// <param name="_displayName">要显示的字符串。</param>
        public void SetDisplayName(string _displayName)
        {
            if (String.IsNullOrEmpty(_displayName)) { throw new Exception("显示名称不能为空。"); }
            displayName = _displayName;
        }

        /// <summary>
        /// 设置要使用的 IronPython 类的名称。
        /// </summary>
        /// <param name="_className">类的名称。</param>
        public void SetClassName(string _className)
        {
            if (String.IsNullOrEmpty(_className)) { throw new Exception("类名不能为空。"); }
            className = _className;
        }

        /// <summary>
        /// 设置要执行的 IronPython 方法的名称。
        /// </summary>
        /// <param name="_methodName">方法的名称。</param>
        public void SetMethodName(string _methodName)
        {
            if (String.IsNullOrEmpty(_methodName)) { throw new Exception("方法名不能为空。"); }
            methodName = _methodName;
        }

        /// <summary>
        /// 设置插件在磁盘上的位置。
        /// </summary>
        /// <param name="_fileLocation">磁盘上文件的路径。</param>
        public void SetFileLocation(string _fileLocation)
        {
            if (String.IsNullOrEmpty(_fileLocation)) { throw new Exception("文件位置不能为空。"); }
            fileLocation = _fileLocation;
        }

        /// <summary>
        /// 设置插件的当前状态。
        /// </summary>
        /// <param name="_status">由 pluginStatus 枚举定义的状态。</param>
        public void SetStatus(pluginStatus _status)
        {
            if (status == _status) return;
            status = _status;
        }

        // 继承自该基类的类必须实现以下方法
        public abstract void ConfigurePlugin(string _displayName, string _className, string _methodName, string _fileLocation);
        public abstract ExecuteResults ExecutePlugin<ExecuteResults>();
        public abstract new string ToString();
    }
}
```

虽然清单 6-15 看起来有点长，但实际上它的用途非常直接明了。其主要功能是定义插件的状态类型，并处理插件属性的设置。继承自该基类的类可以访问所有这些属性以及其中定义的枚举。它还定义了两个方法：`ConfigurePlugin` 和 `ExecutePlugin`，继承类必须实现这两个方法。让我们在 `IPEngine` 项目中创建一个名为 `TestPlugin.cs` 的新类文件（清单 6-16）。

**清单 6-16.** 一个需要实现 `ExecutePlugin` 方法的测试插件

```csharp
using System;
using System.Text;

namespace IPEngine
{
    public class TestPlugin : BasePlugin
    {
        private EngineManager em;

        public override void ConfigurePlugin(string _displayName, string _className, string _methodName, string _fileLocation)
        {
            try
            {
                // 设置插件属性
                SetPluginID();
                SetDisplayName(_displayName);
                SetClassName(_className);
                SetMethodName(_methodName);
                SetFileLocation(_fileLocation);
                SetStatus(pluginStatus.Loaded);

                // 设置插件引擎实例
                em = new EngineManager();
                em.Initialize(fileLocation);
            }
            catch
            {
                SetStatus(pluginStatus.Failed);
            }
        }
    }
}
```

public override ExecuteResults ExecutePlugin<ExecuteResults>()
{
    // 待办：实现此方法
    throw new Exception("我必须做点什么才能编译……");
}

## 第 6 章 高级开发

**145**

```csharp
public override string ToString()
{
    var s = new StringBuilder();
    s.Append(displayName);
    s.Append(": ");
    s.Append(className);
    s.Append(" 调用方法 ");
    s.Append(methodName);
    return s.ToString();
}
}
}
```

**注意** 请注意，我言行一致！我们在这里重写了 `ToString` 方法，它会以“显示名称 : 类名 调用方法 方法名”的形式显示字符串。同样，这不是必须的，但它确实能让调试更轻松。现在，如果需要对对象的状态进行快速检查，我可以调用 `pluginName.ToString()` 来快速查看对象的内容。

我们尚未实现 `ExecutePlugin` 方法的原因很简单：我们的 `EngineManager` 中还没有任何东西来处理我们的插件！让我们来解决这个问题。

打开 `EngineManager` 类，并在现有的 `Execute` 方法（如清单 6-17 所示）下方添加代码。

**清单 6-17.** 在 `EngineManager` 中重写 `Execute` 方法以适配插件

```csharp
/// <summary>
/// 获取 IronPython 插件执行后的结果。
/// </summary>
/// <typeparam name="EngineResults">来自 IronPython 类的泛型结果。</typeparam>
/// <param name="plugin">一个实现了 BasePlugin 的插件。</param>
/// <returns>IronPython 执行的结果。</returns>
public EngineResults Execute<EngineResults>(BasePlugin plugin)
{
    source.Execute(scope);
    var classObj = scope.GetVariable(plugin.className);
    var classInstance = operations.Call(classObj);
    var classMethod = operations.GetMember(classInstance, plugin.methodName);
    var results = (EngineResults)operations.Call(classMethod);
    return results;
}
```

这与现有的 `Execute` 方法非常相似。唯一真正的区别在于，它接受任何继承自 `BasePlugin` 的对象，并且使用该插件的属性（例如 `plugin.className`）而不是特定的字符串。现在，让我们跳回 `TestPlugin` 类，实现我们之前搁置的 `ExecutePlugin` 方法（清单 6-18）。

**清单 6-18.** 在 `EngineManager` 中重写 `Execute` 方法以适配插件

```csharp
public override ExecuteResults ExecutePlugin<ExecuteResults>()
{
    switch (status)
    {
        case pluginStatus.Loaded:
            return em.Execute<ExecuteResults>(this);
        case pluginStatus.Failed:
            throw new Exception("EngineManager 未能初始化插件。");
        case pluginStatus.Unavailable:
            throw new Exception("插件不可用，请正确初始化。");
        default:
            throw new Exception("无法验证插件状态，请正确初始化。");
    }
}
```

现在，`ExecutePlugin` 方法会评估 `pluginStatus` 属性的当前值，以决定是执行 IronPython 方法，还是向调用类抛出异常以指示发生了某种故障。既然我们有了一个更健壮的插件系统，接下来就修改主 UI 程序来使用它（清单 6-19），并将直接的 `EngineManager` 与更抽象的插件类进行比较，看看在新的视角下地形如何（图 6-12）。

![图 67](img/index-170_1.png)

**147**

**清单 6-19.** `ConsoleUI` 应用程序中修改后的 `Program.cs`

```csharp
using System;
using IPEngine;

namespace ConsoleUI
{
    class Program
    {
        static void Main(string[] args)
        {
            var p = new TestPlugin();
            p.ConfigurePlugin("test", "pluginTest", "HelloPlugin",
                @"C:\Python\Plugin\Scripts\pluginTest.py");
            Console.WriteLine(p.ExecutePlugin<string>());

            var e = new EngineManager();
            e.Initialize(@"C:\Python\Plugin\Scripts\pluginTest.py");
            Console.WriteLine(e.Execute<string>("pluginTest", "HelloPlugin"));
            Console.Read();
        }
    }
}
```

**图 6-12.** 基本的插件架构正在运行。

**选择，选择**

直接调用 `EngineManager` 更好，还是通过插件架构更好？我建议使用插件架构；虽然两个类都提供了访问 IronPython 代码的标准化方式，但你可以轻松地将 `BasePlugin` 类扩展到其他类型，而且根据我的个人经验，一层抽象通常能解决所有问题。正如我在本书中多次提到的，在开发过程中引入一点灵活性，而不是事后才尝试修补，这对你自己是有益的。不过，不要只听我的一面之词；这里没有硬性规定。对于某些应用程序来说，开发像我们目前创建的这样的插件系统，坦白说，是过度设计了。对于其他应用程序，我们则需要将这个系统大幅扩展。这一切都是相对的。

这里还有另一个更微妙的好处。用户界面代码完全不知道幕后发生了什么。它只知道有一个 `TestPlugin` 类，其中包含一些方法；它完全不了解 IronPython 的 `ScriptEngine` 或任何相关事务。这才是应有的状态。诚然，`EngineManager` 也隐藏了那些具体的实现细节，但它仍然带有一丝“底层”代码的气息。带有这种气息的代码似乎应该被隐藏在后台某个地方，在需要时使用，否则就不应被看到。仅凭这一点，我就投票支持插件架构。如果需要，你仍然可以直接调用 `EngineManager`。

**支持合理的参数传递**

对插件系统的最后一个扩展将是一个重载方法，用于支持向 IronPython 类传递一个或多个参数。首先，打开 `BasePlugin.cs` 文件，并在现有的 `ExecutePlugin` 方法之后立即添加清单 6-20 中所示的重载方法。

**清单 6-20.** 重载 `ExecutePlugin` 以接受参数

```csharp
public abstract ExecuteResults ExecutePlugin<ExecuteResults>(string[] parameters);
```

接下来，我们需要在 `TestPlugin` 类中重载 `ExecutePlugin` 方法，以便我们的参数能够正确传递给 `EngineManager`。在 `TestPlugin.cs` 中现有的 `ExecutePlugin` 方法之后，添加清单 6-21 中所示的代码。

**清单 6-21.** 在 `TestPlugin` 中重载 `ExecutePlugin` 以接受参数

```csharp
public override ExecuteResults ExecutePlugin<ExecuteResults>(string[] parameters)
{
    switch (status)
    {
        case pluginStatus.Loaded:
            return em.Execute<ExecuteResults>(this, parameters);
        case pluginStatus.Failed:
            throw new Exception("EngineManager 初始化插件失败。");
        case pluginStatus.Unavailable:
```

throw new Exception("插件不可用，请正确初始化。");

default:

throw new Exception("无法验证插件状态，请正确初始化。");

}

}

方法签名现在表明，该方法愿意接受一个替代调用，该调用接受一个字符串数组作为方法参数。将清单 6-21 中的代码与清单 6-18 中的代码进行比较，可以看到该方法已被重写以接受字符串数组。请注意，我们还将这些参数传递给了 `EngineManager.Execute` 方法，而该方法目前还不接受参数数组。为了解决这个问题，我们将在 `EngineManager` 类中重载 `Execute` 方法，使其也能接受参数。将清单 6-22 中的代码紧跟在现有的 `Execute` 方法之后。

**清单 6-22.** 在 `EngineManager.css` 中重载 `Execute` 以接受参数

```csharp
/// <summary>
/// 获取 IronPython 插件执行后的结果。
/// </summary>
/// <typeparam name="EngineResults">来自 IronPython 类的泛型结果。</typeparam>
/// <param name="plugin">一个实现了 BasePlugin 的插件。</param>
/// <param name="parameters">一个字符串参数数组。</param>
/// <returns>IronPython 执行的结果。</returns>
public EngineResults Execute<EngineResults>(BasePlugin plugin, string[] parameters)
{
    source.Execute(scope);
    var classObj = scope.GetVariable(plugin.className);
    var classInstance = operations.Call(classObj);
    var classMethod = operations.GetMember(classInstance, plugin.methodName);
    var results = (EngineResults)operations.Call(classMethod, parameters);
    return results;
}
```

**150**

第 6 章 n﻿ 高级开发

现在让我们编写一小段 IronPython 代码来测试这一点。在 `Scripts` 文件夹中添加一个名为 `pluginParameters.py` 的新脚本（清单 6-23）。

**清单 6-23.** `pluginParameters.py`，一个用于测试参数方法的快速 IronPython 脚本

```python
class pluginParameters:
    def tryParams(self, name, age):
        return "你好，" + name + "，你" + age + "岁了。"
```

最后一步是尝试调用我们重载的插件方法，看看一切是否按预期工作。在 `ConsoleUI` 项目中，打开 `Program.cs` 文件并将其修改为清单 6-24 所示；然后运行解决方案（图 6-13）。

**清单 6-24.** 在 `Program.cs` 中对新插件重载的测试

```csharp
using System;
using IPEngine;

namespace ConsoleUI
{
    class Program
    {
        static void Main(string[] args)
        {
            var t = new TestPlugin();
            t.ConfigurePlugin("test", "pluginTest", "HelloPlugin", 
                @"C:\Python\Plugin\Scripts\pluginTest.py");
            Console.WriteLine(t.ExecutePlugin<string>());

            var p = new TestPlugin();
            p.ConfigurePlugin("params", "pluginParameters", "tryParams", 
                @"C:\Python\Plugin\Scripts\pluginParameters.py");
            string[] parameters = {"Alan", "24"};
            Console.WriteLine(p.ExecutePlugin<string>(parameters));

            var e = new EngineManager();
            e.Initialize(@"C:\Python\Plugin\Scripts\pluginTest.py");
            Console.WriteLine(e.Execute<string>("pluginTest", "HelloPlugin"));
            Console.Read();
        }
    }
}
```

![Image 68](img/index-174_1.png)

第 6 章 n﻿ 高级开发

**151**

**图 6-13.** 插件重载现在接受一个参数数组。

**“有人在看着我”**

我们应该在一个实际示例中测试我们的插件系统。与第 5 章的 `NotQuitePad` 非常相似，我们将列出一组设计需求，规划应用程序，并逐步实现它。对于这个应用程序，我们将构建一个小型 Forms 应用程序，它使用插件来监视文件系统，并根据发生的活动类型采取各种操作。我们将混合使用 C# 和 IronPython：C# 端负责窗体本身，而 IronPython 端将处理应用程序所需的所有文件系统活动。

**计划**

一如既往，从制定一个基本计划开始是个好主意，这样我们就能明确前进方向。我们还会为未来的开发以及沿途可能出现的意外问题或变更留出一些灵活调整的空间。

1. 应用程序应包含一个单一窗体。
2. 应用程序应监控文件系统的各种变化。
3. 应用程序应通过 IronPython 插件处理所有基于文件系统变化的操作。

**152**

第 6 章 n﻿ 高级开发

**设计**

我对这个应用程序的设想是：一个单一窗体，上面有一个文本框控件和两个复选框控件。文本框的用途是向用户显示基于文件系统变化的任何输出或反馈；IronPython 代码将提供该反馈。

复选框将用于激活或停用各个插件。我们将在每一步通过执行指定插件应监控的任务来进行测试。如果相应的复选框被选中，我们应该能看到任务被执行；否则，该任务应被忽略。

首先，我们在 `Plugin` 解决方案中创建一个新项目。我们不一定非要在该解决方案中操作；只是目前这样比较方便，以防我们需要调试或修改 `IPEngine` 库中的代码。右键点击解决方案，然后点击“添加” ➤ “新建项目”。

选择 Visual C# ➤ Windows ➤ Windows 窗体应用程序，并将其命名为 `FSWatcher`。

点击“确定”将其添加到解决方案中。

接下来，右键点击 `FSWatcher` 项目，然后点击“添加引用”。向项目中添加对 `IPEngine.dll` 的引用，然后点击“确定”。现在，通过点击菜单栏中的“生成” ➤ “重新生成解决方案”来重新生成整个解决方案；所有内容都应重新生成且无错误或警告。

为了完成监控文件系统的任务，我们将使用 .NET 提供的一个名为 `FileSystemWatcher` 的对象。该对象允许我们监控文件系统中的各种操作，例如添加或删除文件，以及仅监控特定类型的文件。它实际上是一个非常强大的工具。我们的程序将监控 `C:\Python` 目录下是否存在 `.p1` 和 `.p2` 文件。任务如下：

1. `.p1` — 通知调用应用程序该文件已从文件夹中删除
2. `.p2` — 通知调用应用程序该文件已添加到文件夹中

**注意** 你可以在 http://msdn.microsoft.com/en-us/library/system.io.filesystemwatcher.aspx 找到关于 `FileSystemWatcher` 的更多信息。

**编写基本的 IronPython 类**

目前，我们将保持 IronPython 类的简单性。我发现，从一个简单、易于测试的基础开始，开发任务会更容易。我们将在 `Scripts` 文件夹中创建的第一个类名为 `p1Handler.py`（清单 6-25）。

![Image 69](img/index-176_1.png)

第 6 章 n﻿ 高级开发

**153**

**清单 6-25.** `p1Handler` 将向调用应用程序返回信息

```python
class p1Handler:
    "通知调用应用程序文件已被删除。"
    def NotifyCaller(self, fileName):
        return fileName + " 已被删除。"
```

第一个处理器通知调用应用程序，我们正在监控的文件夹中有一个文件已被删除。下一个处理器 `p2Handler.py` 将通知调用应用程序，我们正在监控的文件夹中有一个文件已被添加（清单 6-26）。

**清单 6-26.** `p2Handler` 也将向调用应用程序返回信息
```python
class p2Handler:
    "通知调用应用程序文件已被添加。"
    def NotifyCaller(self, fileName):
        return fileName + " 已被添加。"
```

**创建父应用程序**

在 `FSWatcher` 应用程序中，我们必须使用所需的控件设置主窗体，并确保所有内容都命名得当。首先，在设计视图中打开窗体，然后双击工具箱中的 `GroupBox`。调整其大小，使其在窗体中完美居中，并将 `Text` 属性更改为 `File System Watcher`（图 6-14）。

**图 6-14.** `GroupBox` 是我们控件的理想容器。

![Image 70](img/index-177_1.png)

![Image 71](img/index-177_2.png)

接下来，我们将向 `GroupBox` 添加文本框控件。双击工具箱中的 `TextBox` 控件，将 `Multiline` 属性设置为 `True`，`Scrollbars` 属性设置为 `Vertical`，并将名称设置为 `txtUpdates`。将其大小调整为 `GroupBox` 的大约三分之二。

你还应将 `ReadOnly` 属性设置为 `True`；这将防止用户在更新框中输入内容并干扰结果（图 6-15）。

**图 6-15.** 所有属性设置完成后的更新文本框

现在我们需要在右侧添加两个复选框控件。分别将它们命名为 `p1WatcherEnabled` 和 `p2WatcherEnabled`。将 `Text` 属性设置为 `Watch .p1 files` 和 `Watch .p2 files`（图 6-16）。

**图 6-16.** `FSWatcher` UI 已完成。

**连接各部分**

UI 设置完成后，我们可以开始连接代码。首先，我们运行一个快速测试，以确保 `IPEngine` 引用正确，并且一切基本符合预期。

打开 `Form1.cs` 并修改代码，使其如清单 6-27 所示。然后运行它（图 6-17）。

**清单 6-27.** 添加了基本插件测试的主窗体

```csharp
using System;
using System.Windows.Forms;
using IPEngine;

namespace FSWatcher
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            var p = new TestPlugin();
            p.ConfigurePlugin("test", "p1Handler", "NotifyCaller",
                @"C:\Python\Plugin\Scripts\p1Handler.py");
            string[] parameters = {@"C:\Python\test.p1"};
            txtUpdates.Text = p.ExecutePlugin<string>(parameters);
        }
    }
}
```

**注意** 我在 `C:\Python` 文件夹中创建了一个名为 `test.p1` 的虚拟文件。里面有什么内容并不重要——目前这只是一个测试。

![Image 72](img/index-179_1.png)

**图 6-17.** 首次运行 UI 显示我们的 IronPython 类已被调用。

确认我们的插件架构正常工作后，让我们看看 `FileSystemWatcher` 对象以及它如何帮助我们。

首先，在主窗体上添加一个新的 `Timer` 控件，并将 `Interval` 属性设置为 250（以毫秒为单位）。我们将使用 `Timer` 每 250 毫秒触发一次，并用任何已发生的事件更新 `txtUpdates` 控件；确保 `Timer` 属性 `Enabled` 设置为 `True`。

添加 `Timer` 后，打开 `Form1` 代码并修改为如清单 6-28 所示。我们稍后讨论它。

**清单 6-28.** 添加了 `FileSystemWatcher` 的主窗体

```csharp
using System;
using System.IO;
using System.Windows.Forms;
using IPEngine;

namespace FSWatcher
{
    public partial class Form1 : Form
    {
        private static string updateText = String.Empty;
        private FileSystemWatcher fp1;
        private FileSystemWatcher fp2;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            fp1 = InitializeP1Watcher(@"C:\Python", "*.p1");
            fp2 = InitializeP2Watcher(@"C:\Python", "*.p2");
        }

        public FileSystemWatcher InitializeP1Watcher(string path, string filter)
        {
            var f = new FileSystemWatcher { Path = path, Filter = filter,
                EnableRaisingEvents = true };
            f.Deleted += OnP1Deleted;
            return f;
        }

        public FileSystemWatcher InitializeP2Watcher(string path, string filter)
        {
            var f = new FileSystemWatcher { Path = path, Filter = filter,
                EnableRaisingEvents = true };
            f.Created += OnP2Created;
            return f;
        }

        private static void OnP1Deleted(object sender, FileSystemEventArgs e)
        {
            var p = new TestPlugin();
            p.ConfigurePlugin("test", "p1Handler", "NotifyCaller",
                @"C:\Python\Plugin\Scripts\p1Handler.py");
            string[] parameters = { e.FullPath };
            updateText += p.ExecutePlugin<string>(parameters);
            updateText += "\r\n";
        }

        private static void OnP2Created(object sender, FileSystemEventArgs e)
        {
            var p = new TestPlugin();
            p.ConfigurePlugin("test", "p1Handler", "NotifyCaller",
                @"C:\Python\Plugin\Scripts\p2Handler.py");
            string[] parameters = { e.FullPath };
            updateText += p.ExecutePlugin<string>(parameters);
            updateText += "\r\n";
        }

        private void timer1_Tick(object sender, EventArgs e)
        {
            txtUpdates.Text = updateText;
        }
    }
}
```

**注意** 我确实非常不喜欢 `Timer` 控件。它虽然有其用途，但我尽量避开它。我在这里使用它只是为了保持简单。重点在于通过 C# 使用 IronPython 代码，而不是如何将各种 `EventHandlers` 连接在一起。

创建好窗体后，我们设置了两个 `FileSystemWatcher` 对象。其中一个监视文件系统中 `.p1` 文件的删除操作，另一个监视 `.p2` 文件的创建操作。运行应用程序并添加和删除几个相应类型的文件后，我得到了如图 6-18 所示的结果。

![Image 73](img/index-182_1.png)

**图 6-18.** `FSWatcher` 正在使用 IronPython 插件代码并监视文件系统。

到目前为止一切顺利。现在我们需要做的就是检查复选框的状态，并根据其值做出正确的处理决策（清单 6-29）。

**清单 6-29.** 添加了 `FileSystemWatcher` 的主窗体

```csharp
private void timer1_Tick(object sender, EventArgs e)
{
    txtUpdates.Text = updateText;

    switch (p1WatcherEnabled.Checked)
    {
        case false:
            fp1.Deleted -= OnP1Deleted;
            break;
        default:
            fp1.Deleted += OnP1Deleted;
            break;
    }

    switch (p2WatcherEnabled.Checked)
    {
        case false:
            fp2.Created -= OnP2Created;
            break;
        default:
            fp2.Created += OnP2Created;
            break;
    }
}
```

现在，如果其中一个或两个复选框未被选中，`FSWatcher` 将不会用相关的文件系统数据更新 `txtUpdates` 框。这些事件会从 `FileSystemWatcher` 中移除，并在复选框被选中时重新添加（图 6-19）。

**图 6-19.** 调整设置后的 `FSWatcher`

## 项目回顾

回顾一下，我们根据设计要求做得如何？

1.  应用程序应包含一个单一的窗体。**已完成**。
2.  应用程序应监视文件系统的各种变化。**已完成**。
3.  应用程序应通过 IronPython 插件处理文件系统变化的所有操作。**已完成**。

鉴于这个应用程序在技术上很简单，我们在测试 IronPython 插件系统方面做得相当不错。希望你能看到这里有很大的发展潜力。我有意保持插件的简单性，只返回一些基本信息。我们所实现的是创建一个功能性的插件系统，能够适应各种情况。我们可以向它传递和检索数据，我们为插件创建了一种通用格式，允许非常一致的实现，你的 IronPython 脚本可以在此基础上进一步发展。

## 总结

有了插件架构，你亲眼看到了在另一种 .NET 语言中实现 IronPython 代码的速度有多快。事实上，你可以在任何 .NET 语言中使用 `IPEngine` 库。只需将其添加为引用，实例化，然后根据你选择的语言语法使用它。这意味着你可以将你自己的 IronPython 代码放入任何你编写的、使用了 `IPEngine` 的 .NET 应用程序中。我们已经研究了 IronPython 为集成提供的构造（例如 `ScriptEngine`），并构建了几个使用 IronPython 插件的应用程序，包括控制台和窗体应用程序。

虽然我们短暂地绕道进入了大量 C# 代码的领域，但我们将回到纯 IronPython，并研究如何访问各种数据源。

# 第 7 章 数据处理

> “复杂性是致命的。它吸干开发者的精力，使产品难以规划、构建和测试，引入安全挑战，并导致最终用户和管理员的挫败感。”
> —— 雷·奥兹

在开发过程中，你很快就会发现需要存储正在生成或收集的信息。现代软件应用程序通常会在某处存储（或*持久化*）其数据，以便日后修改或检索。处理此任务有多种方式；数据库、XML 文件、逗号分隔值文件和纯文本文件只是其中一些可行的选择，具体取决于应用程序或组织的要求。在本章中，我们将探讨存储和检索数据的几种不同方式，从最常见的方法之一——数据库开始。在简要介绍每种底层数据存储方法后，我们将研究 IronPython 如何让我们与之通信，从而更轻松地完成工作。

## SQL

在数据存储和检索任务方面，**关系型数据库管理系统**（RDBMS），如 Microsoft SQL Server，在高效数据管理方面表现出色。数据库由一个或多个表组成，每个表通过使用各种数据类型的列来定义如何存储信息。数据作为记录（或表中的行）存储，遵循列规范。将一个表中的数据与另一个表中的数据关联起来，为开发者提供了一种强大且通用的数据表达方式。

> **注意** 一个常见的误解是认为*关系*一词指的是两个或多个表之间的关系。实际上，数据库中的每个单独的表都称为一个*关系*。原因是表中的每一行数据都遵循相同的约束和数据类型；你不能有一行有 *n* 列，而另一行有不同数量的列或数据类型。知道这一点不会决定你数据库使用的成败，但可能有助于澄清某些方面。

假设你的雇主让你构建一个应用程序来管理公司的员工。你的老板想要一个易于维护的、包含给定部门员工列表的系统，以及一些基本信息，例如每个员工的姓名、出生日期和入职日期。这种系统的关系型数据库设计可能类似于图 7-1。

**图 7-1.** 员工数据库设计示例

图 7-1 展示了两个表：一个名为 `Employee`，另一个名为 `Department`。`Employee` 表有五列，`Department` 表有两列。为什么有两列是粗体？这些列表示键。在 `Employee` 表中，`employeeID` 列是所谓的*主键*，它是用于唯一标识表中每一行的值。`Department` 表中的 `departmentID` 列是*外键*。`Department` 表定义了每个部门的唯一 ID，两个表之间建立了关系。基本上，外键是对另一个表中主键的存储引用。它之所以被称为外键，是因为它引用了另一个表。

> **提示** 为什么我们不直接把部门名称存储在员工记录中？如果我们这样做，不仅会不必要地重复数据，还会使维护变得噩梦般。一个用户可能输入“IT”，另一个可能输入“Information Technology”，更糟的是，还有人可能输入“Developers”。当你的老板要求列出 IT 部门的所有人时会发生什么？

通过这种方式分离数据，我们对其进行了*规范化*。规范化数据旨在增强系统中数据的完整性。规范化数据可以有多种形式。`Employee` 和 `Department` 的表设计已经规范化到一定程度，但还可以进一步规范化。然而，这并不总是可取的。大多数情况不需要超过所谓的*第三范式*的规范化，而且有些情况下，出于性能原因，你实际上希望数据是*反规范化*的。

规范化数据非常细粒度，通常需要多个步骤才能在应用程序中组装成完整的实体，而反规范化数据则可以将所需的所有数据存储在一行中，从而实现极快的检索速度。与开发的许多方面一样，这是一种权衡，通常需要通过测试来找出当前问题的最佳解决方案。

假设两个表中已经填充了一些数据点，图 7-2 展示了我们示例公司的内容和关系。

**图 7-2.** 我们小公司的一些示例数据

请注意，`departmentID` 列包含一个整数值，代表员工所在的部门。虽然我们可以打开这些表，但这并不高效，因为我们必须手动查看记录并找出谁在哪个部门工作。幸运的是，现代数据库系统提供了一种自定义语言，用于与系统通信和处理数据：结构化查询语言，即 SQL（发音为“sequel”）。

虽然本书无法全面涵盖 SQL，但幸运的是，该语言本身建立在非常基本的概念之上，包括我们已经介绍过的一些概念。在建立基本设计后，我们将分解这四个核心操作，并说明如何通过 IronPython 控制台执行它们。

> **注意** .NET 框架提供了多种提供程序和样板代码，以简化数据库连接，并减轻开发人员为 MS SQL、Oracle 和其他数据库创建数据访问代码的负担。这些功能大多位于 `System.Data` 以及特定于特定数据库的相关命名空间下。就我们的目的而言，我们将重点关注 `System.Data` 和 `System.Data.SqlClient`。

## 示例数据库

首先，我们需要建立一个包含一些虚拟数据的示例数据库。我们将创建前面提到的 `Employee` 和 `Department` 表，并用我们已经看到的数据填充它们。打开你在第 1 章中安装的 Microsoft SQL Server Management Studio，并登录到默认实例（图 7-3）。

**图 7-3.** 登录 SQL Server

在左侧，你会看到当前连接的服务器；在我的机器上是 `SQLEXPRESS` 实例。右键单击 `Databases` 文件夹，然后单击 `New Database`。将此新数据库命名为 `IronPython`，并将其余选项保留为默认值。单击 `OK` 添加数据库（图 7-4）。

**图 7-4.** 创建 `IronPython` 数据库

接下来，我们将创建`Department`表。右键单击`IronPython`数据库，然后单击`New Query`。在右侧的查询编辑器窗口中输入清单 7-1 所示的查询；按`F5`运行它。

**清单 7-1.** 创建`Department`表的 SQL 代码

```sql
USE [IronPython]

GO

SET ANSI_NULLS ON

GO

SET QUOTED_IDENTIFIER ON

GO

SET ANSI_PADDING ON

GO

CREATE TABLE [dbo].Department NOT NULL,

[title] varchar COLLATE SQL_Latin1_General_CP1_CI_AS NOT NULL,

CONSTRAINT [PK_Department] PRIMARY KEY CLUSTERED

([departmentID] ASC)

WITH (PAD_INDEX = OFF, IGNORE_DUP_KEY = OFF) ON [PRIMARY]) ON [PRIMARY]

GO

SET ANSI_PADDING OFF
```

**注意** 用于创建和修改表结构、键、索引和关系的 SQL 语句可能很复杂，所以目前不要花太多时间试图理解这些语句。它们属于一类称为*数据定义语言*（DDL）的 SQL 语句，而我们大部分时间将使用*数据修改语言*（DML）。DML 语句也可能变得非常非常复杂，但我们不会深入探讨。

现在我们将创建`Employee`表；然后就可以开始向其中填充数据了。将之前的脚本替换为清单 7-2 中的脚本，并按`F5`键执行。

**清单 7-2.** 创建`Employee`表的 SQL 代码

```sql
USE [IronPython]

GO

SET ANSI_NULLS ON

GO

SET QUOTED_IDENTIFIER ON

GO

SET ANSI_PADDING ON

GO

CREATE TABLE [dbo].Employee NOT NULL,

[departmentID] [int] NOT NULL,

[name] varchar COLLATE SQL_Latin1_General_CP1_CI_AS NOT NULL,

[dateOfBirth] [datetime] NOT NULL,

[dateHired] [datetime] NOT NULL,

CONSTRAINT [PK_Employee] PRIMARY KEY CLUSTERED

([employeeID] ASC)

WITH (PAD_INDEX = OFF, IGNORE_DUP_KEY = OFF) ON [PRIMARY]) ON [PRIMARY]

GO

SET ANSI_PADDING OFF

GO

ALTER TABLE [dbo].[Employee] WITH CHECK ADD CONSTRAINT [FK_Employee_Employee]➥

FOREIGN KEY([departmentID])

REFERENCES [dbo].[Department] ([departmentID])

GO

ALTER TABLE [dbo].[Employee] CHECK CONSTRAINT [FK_Employee_Employee]
```

最后，将该 SQL 脚本替换为清单 7-3 中的脚本并执行，以向表中填充少量数据。

**清单 7-3.** 用默认值填充表的 SQL 代码

```sql
INSERT INTO Department (title) VALUES ('Human Resources')

INSERT INTO Department (title) VALUES ('IT')

INSERT INTO Department (title) VALUES ('Marketing')

INSERT INTO Department (title) VALUES ('Accounting')

INSERT INTO Employee VALUES (2, 'Alan Harris', '1/1/2009', '2/2/2009')

INSERT INTO Employee VALUES (1, 'Ted Smith', '1/1/2009', '2/2/2009')

INSERT INTO Employee VALUES (2, 'Jane Doe', '1/1/2009', '2/2/2009')
```

## 创建

在程序中向 SQL 表添加新记录（或行）可以通过`INSERT INTO`命令完成。让我们尝试从`IronPython`向`Department`表添加一条记录。打开`IronPython`解释器，输入清单 7-4 中的代码——将`sqlConnection`中的`ALAN-DEVPC\SQLEXPRESS`名称替换为你的 SQL 实例名称。

**清单 7-4.** 向`Department`表添加一个部门

```python
>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥

Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("INSERT INTO Department VALUES ('IPY Department')", conn)

>>> conn.Open()

>>> comm.ExecuteNonQuery()

>>> conn.Close()
```

**注意** 在输入`ExecuteNonQuery()`命令后，你应该会立即看到`IronPython`解释器返回数字 1。这是 SQL Server 在告知你上一条语句修改了多少行。在本例中，你插入了一条记录，因此返回值表明你在该语句中修改了一行。

`INSERT INTO`命令需要知道要向哪个表插入数据，以及要插入什么数据。请注意，在 SQL 命令中，字符串由单引号表示，因此如果你想在字段中插入单引号（例如，一个名为 *Joe's Department* 的部门），你需要提供值 *Joe''s Department*。另外请注意，`INSERT`语句中的字段顺序与它们在表中的顺序一致；在我们的例子中，第一列被省略了，因为 SQL Server 会自动填充它，因为它被设置为自动递增的主键。

让我们向`Employee`表添加一个条目来演示这一点（清单 7-5）。记得修改`SqlConnection`以指定你的数据库。

**清单 7-5.** 向`Employee`表添加一个部门

```python
>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥

Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("INSERT INTO Employee VALUES (1, 'Sally''s Employee',➥

'1/1/2009', '2/2/2009')", conn)

>>> conn.Open()

>>> comm.ExecuteNonQuery()

>>> conn.Close()
```

这里我们向`Employee`表添加了一名员工，该员工属于人力资源部（部门 ID 为 1），名字是 *Sally's Employee*。她出生于 2009 年 1 月 1 日，并于 2009 年 2 月 2 日入职（这*肯定*违反了某地的法律）。

## 检索

如果我们想从 SQL 表中检索数据，可以使用`SELECT`命令。`SELECT`命令有多种使用方式。你可以指定要检索的列，如清单 7-6 所示，或者选择模式中的所有列，如清单 7-7 所示。

**清单 7-6.** 从`Employee`表中选择特定列

```python
>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *
```


>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥
Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("SELECT name FROM Employee", conn)

>>> conn.Open()

>>> reader = comm.ExecuteReader()

>>> if (reader.Read()):
    print (reader.GetString(0))

*(在此处按 Enter)*

Alan Harris

>>> reader.Close()

>>> conn.Close()

**提示** `SqlDataReader` 有多种类型化方法，例如 `GetString`、`GetChar` 和 `GetBoolean`。这些是从数据库检索数据最快的方法，但它们要求你的代码深入了解表的底层数据类型。根据你的具体情况，这可能会或可能不会成为问题。出于性能考虑，我们将采用这种数据检索方式。

**172**

第 7 章 n﻿ 数据操作

**清单 7-7.** *从 Employee 表中选择所有记录*

>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥
Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("SELECT * FROM Employee", conn)

>>> conn.Open()

>>> reader = comm.ExecuteReader()

>>> if (reader.Read()):
    print (reader.GetString(2))

*(在此处按 Enter)*

Alan Harris

>>> reader.Close()

>>> conn.Close()

**提示** 尽管 `SELECT *` 可能很诱人，但不要在你计划使用的任何实际代码中依赖它。它很浪费，因为它可能返回结果集中不必要的列，需要检索数据库模式来映射通配符对应的列，并且如果模式中的某些内容出现问题，会使维护变得麻烦。一般来说，在查询中明确指定每个列名是最安全的。另外请注意，第二次我们不得不移动到结果集中的不同列，因为所有列都已返回给我们。这很拙劣！

我们用来从表中读取数据的 `SqlDataReader` 是一个只进的数据流；无法在流中向后移动。不过，`SqlDataReader` 是一种非常快速的数据检索方法，并且使用非常普遍。

**更新**

修改 SQL 表中的现有数据通过 `UPDATE` 命令完成。要使用 `UPDATE` 命令，表中必须已经存在一个或多个要更新的行，否则命令将失败。让我们更新“Sally's Employee”的记录，如清单 7-8 所示。

第 7 章 n﻿ 数据操作

**173**

**清单 7-8.** *更新 Employee 表中“Sally's Employee”的记录*

>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥
Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("UPDATE Employee SET name='Sally Employee'➥
WHERE name='Sally''s Employee'", conn)

>>> conn.Open()

>>> comm.ExecuteNonQuery()

>>> conn.Close()

在执行修改或删除数据的语句时，确保正确应用 `WHERE` 子句尤为重要，否则你会修改表中的每一行！我能想到少数情况这是预期行为，但并不多见。你也可以使用 `WHERE` 子句来限制 `SELECT` 语句返回的结果。

**注意** 如果没有与 `WHERE` 子句过滤条件（如果有）匹配的数据需要更新，你只会得到返回的 0 行。从技术上讲，命令执行失败了，但这并非灾难性故障，只是逻辑上的失败。

**删除**

从 SQL 表中删除数据是名为 `DELETE` 的命令的专属职责。在我们这家小公司经历了短暂而动荡的职业生涯后，是时候删除那个不断改名的“萨莉员工”了（清单 7-9）。

**清单 7-9.** *更新员工表中“萨莉员工”的记录*

>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

**174**

第 7 章 n﻿ 数据操作

>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥
Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> comm = SqlCommand("DELETE FROM Employee WHERE name='Sally Employee'", conn)

>>> conn.Open()

>>> comm.ExecuteNonQuery()

>>> conn.Close()

**注意** 如果你想一步删除表中的所有数据并将所有增量键重置为 0，可以使用更宽泛的命令 `TRUNCATE TABLE`。但是，这不允许你删除单独的行；它会清除表中的*所有*数据。如果你想清空员工表，可以使用 `TRUNCATE TABLE Employee`。除非你想销毁表中的所有数据，否则不要执行该命令！

**防止 SQL 注入攻击**

到目前为止，我们一直在非常安全、无菌的 SQL 数据环境中操作。没有需要净化的用户输入。这通常不能代表我们作为开发者所处的世界。我希望你暂停一下，仔细而慎重地消化下一句话。这很重要。请将其视为本章最重要的引述。

*“所有输入都应被视为危险的，并且永远不要信任。没有例外。”*

这听起来像是一种极其悲观的世界观，但将所有输入视为危险总比因安全漏洞而被抓住要好。有些开发者认为 SQL 注入尝试并不常见，或者不像某些人认为的那样容易执行；这绝对是错误的。把头埋在沙子里并不能让你摆脱威胁。

清单 7-10 是一个极易受到注入攻击的代码示例；为了清晰起见，我将危险输入加粗了。

**警告** 清单 7-10 仅供示例参考！除非你准备好丢失员工表中的数据，否则不要直接运行此代码。我们目前拥有的所有数据都只是测试数据，可以轻松重建，但我希望你在执行危险代码之前知道将要面临什么。

第 7 章 n﻿ 数据操作

**175**

**清单 7-10.** *SQL 不安全性的 5cc 注入*

>>> import clr

>>> clr.AddReference("System.Data")

>>> from System.Data import *

>>> from System.Data.SqlClient import *

>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥
Integrated Security=True;Initial Catalog=IronPython;User Instance=false")

>>> empName = raw_input('Enter the employee name to delete: ')

**Enter the employee name to delete: foo' OR name IS NOT NULL;**

>>> comm = SqlCommand("DELETE FROM Employee WHERE name='" + empName + "'", conn)

>>> conn.Open()

>>> comm.ExecuteNonQuery()

>>> conn.Close()

我们没有执行任何步骤来净化用户输入。由于没有这样做，我们允许执行任意 SQL 命令，并使我们的数据库暴露在外。

我们最终向 SQL Server 发出的语句如清单 7-11 所示。


**清单 7-11.** *我们真正告诉数据库要执行的操作*

```sql
DELETE FROM Employee WHERE name='foo' OR NAME IS NOT NULL;
```

你可以看到，我们告诉 SQL Server 删除员工表中所有名字为 *foo* 或名字不为空（因此基本上删除了所有有名字的员工！）的数据。SQL 注入攻击可能特别隐蔽，并且它们往往隐藏在遗留代码的角落和缝隙中。

.NET 开发者该怎么办？你可以选择手动尝试清理所有 SQL 输入（多年来许多开发者都这样做过，取得了不同程度的成功），或者你可以使用 .NET 提供的久经考验的参数化 SQL 语句。

## 参数化查询

使用参数化查询意味着放弃组装涉及字符串拼接的 SQL 语句。如果你是开发新手，那么你无需担心，因为你没有需要打破的坏习惯。如果你习惯以这种方式构建 SQL 语句，那么看看只需最少的工作，就能多么轻松地为你的语句增加一些安全性（清单 7-12）。

**清单 7-12.** *通过参数化查询，我们为代码增加了一层良好的安全性*

```python
>>> import clr
>>> clr.AddReference("System.Data")
>>> from System.Data import *
>>> from System.Data.SqlClient import *
>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;Integrated Security=True;Initial Catalog=IronPython;User Instance=false")
>>> empName = raw_input('Enter the employee name to delete: ')
Enter the employee name to delete: foo' OR name IS NOT NULL;
>>> comm = SqlCommand("DELETE FROM Employee WHERE name=@name", conn)
>>> conn.Open()
>>> comm.Parameters.AddWithValue("@name", empName)
<System.Data.SqlClient.SqlParameter object at 0x000000000000002B [@name]>
>>> comm.ExecuteNonQuery()
>>> conn.Close()
```

我们没有使用拼接，而是在语句中添加了一个名为 `@name` 的参数。然后我们为该参数提供了一个值。在幕后，.NET 做了一些工作来转义语句中的各种字符和模式，以便所有内容都被视为字符串字面量，而不是被解释的命令。结果，没有删除表中的任何行，而不是删除所有行。这是为安全付出的微小代价，你不觉得吗？

> **警告** 不要陷入这样的陷阱：认为只要遵循了基本的安全准则，就能免受所有攻击。使用 .NET 提供的资源肯定会让你更安全，但在应用程序开发过程中，安全应该始终是你首要关注的问题之一。任何微小的缺陷都可能被利用，造成灾难性的后果。

## 存储过程

在性能和安全性方面，很难反驳存储过程的优势。我们到目前为止运行的 SQL 命令都是内联 SQL；也就是说，它们是完全包含在 IronPython 源代码本身中的完整 SQL 指令集。有些开发者对此推崇备至，有些则强烈反对。这本身就是一场圣战。在了解具体如何实现之前，让我们先权衡一下利弊。

当 SQL Server 执行查询时，幕后有大量工作在优化结果集和缓存执行计划。通过将代码放入存储过程，你可以帮助 SQL Server 执行这些优化步骤，并减少数据库的负载。代码的维护通常更容易，因为 SQL 代码的修改可以在服务器端进行，无需重新编译或部署更新的代码模块；任何使用该存储过程的客户端代码将在下次连接时自动使用更新后的 SQL 代码。最后，你可以在服务器本身上执行更多步骤，减少程序与服务器之间的流量，并让数据库发挥其作用。

另一方面，将较小的 SQL 代码片段保留在源代码中，有助于避免数据库变得杂乱无章。如果你正在开发一个存储过程数量可能达到数百个的企业级应用程序，这一点就变得尤为重要。从设计角度来看，这能将潜在的业务领域代码保留在业务层，而不是放在数据库本身。坦白说，将 SQL 代码保留在源代码中可能更容易，因为这意味着你无需在 SQL Server 和代码 IDE 之间来回切换。当截止日期临近时，有时每一秒都很宝贵，你不想把时间浪费在切换应用程序上。

我个人更倾向于在大多数情况下使用存储过程，而在少数有限的情况下使用内联 SQL。通常，如果你有复杂的代码或需要频繁执行的代码，请将其放入存储过程，让 SQL Server 按它认为合适的方式管理。如果你有一小段不常执行且近期不太可能更改的代码，将其放在源代码中也不会有什么大问题。我要说的是，做出这些区分主要基于经验的判断。如果你不确定，或者答案并非一目了然，请将 SQL 放入存储过程，因为这是更安全的选择。但请注意，在将代码部署到生产环境时，你必须确保首先将这些存储过程部署到生产数据库！而对于内联 SQL，则无需担心这一点。

> **提示** 长期以来，存储过程的推荐命名约定是以 *sp* 开头。因此，如果你要创建一个用于用户登录的存储过程，你可能会将其命名为 *spLoginUser*。这是一种不良实践；SQL Server 会首先根据该前缀检查系统过程，你会因此承受微不足道的性能损失。这并非什么大问题，但如果你有幸拥有数百万活跃用户连接到你的数据存储，那么每一点资源都很宝贵，而将资源浪费在这种愚蠢的事情上是不值得的。

我建议根据存储过程所关联的程序区域或它们提供的功能来添加前缀。例如，对于一个登录存储过程，我可能会将其命名为 `securityLoginUser` 或 `authenticationLoginUser`。关键在于要保持一致性。如果可能的话，不要同时使用 `securityLoginUser` 和 `authenticationLogoutUser`。那样只会造成混乱。

让我们创建一个简单的存储过程来检索员工姓名；然后我们将了解如何从 IronPython 中使用它。在 SQL Server 中创建一个新查询，并输入清单 7-13 所示的代码。

**清单 7-13.** *一个用于检索员工姓名的简单存储过程*

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE GetEmployeeNameByID
    @employeeID INT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT [name] FROM Employee
    WHERE employeeID = @employeeID
END
GO
```

在从 IronPython 代码中调用它之前，我们可以先在 SQL Server 中使用清单 7-14 中的一行代码进行测试。

**清单 7-14.** *使用示例 ID 调用存储过程*

```sql
EXEC GetEmployeeNameByID 1
```

你应该会得到一个结果；对我来说，结果是我的名字 *Alan Harris*。

现在让我们从 IronPython 调用这个存储过程（清单 7-15）。

**清单 7-15.** *使用存储过程从 Employee 表中选择记录*

```python
>>> import clr
>>> clr.AddReference("System.Data")
>>> from System.Data import *
>>> from System.Data.SqlClient import *
>>> conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;Integrated Security=True;Initial Catalog=IronPython;User Instance=false")
>>> comm = SqlCommand("GetEmployeeNameByID", conn)
>>> comm.CommandType = CommandType.StoredProcedure
>>> conn.Open()
>>> comm.Parameters.AddWithValue("@employeeID", 1)
<System.Data.SqlClient.SqlParameter object at 0x000000000000002C [@employeeID]>
>>> reader = comm.ExecuteReader()
>>> if (reader.Read()):
        print (reader.GetString(0))
*(在此处按 Enter 键)*
Alan Harris
>>> reader.Close()
>>> conn.Close()
```

# 提示

在本书前面我曾提到，某些资源非常昂贵，需要妥善释放。数据库连接和资源可能非常昂贵，并且由于容易被忽略的编码缺陷而容易发生泄漏。请务必确保关闭你的 `SqlDataReader` 和 `SqlConnection`，否则你会很快看到系统运行停滞。这很容易被忽视，并可能让你付出高昂代价，导致难以诊断的性能问题和连接中断。

## 连接池

从性能角度来看，创建和销毁数据库连接的操作成本非常高。它会严重影响响应时间，如果过于频繁地执行，当 SQL Server 难以满足资源需求时，甚至可能完全禁用数据库或应用程序。为了解决这个问题，连接池应运而生。

当你在启用连接池的情况下创建到 SQL Server 的连接时，如果池中存在任何现有连接，则会检索并重用其中一个。这是一个非常快速的过程。SQL Server 会维护这些连接的缓存，因此不会产生创建连接对象的开销。

# 提示

如果你未另行指定，连接池默认是开启的，但明确指定总没有坏处。我发现，如果你花时间明确指定所需内容，出现的错误会更少。浪费一整天的工作时间，可能就是在排查因连接池问题而出现故障的糟糕 SQL 连接。

连接池的诀窍在于，只有当你每次与数据库通信时连接字符串都相同，池化才能生效。即使只有一个字符不同，连接字符串也会不一致，从而会创建一个新连接。因此，我强烈建议，在你的数据访问代码中，创建一个变量来保存连接字符串（清单 7-16），并在需要时重用该变量。这将有助于防止打字错误，并确保你的数据库连接平稳运行。

### 清单 7-16. 一个示例连接字符串变量

```python
>>> connString = "Data Source=ALAN-DEVPC\SQLEXPRESS;➥
Integrated Security=True;Initial Catalog=IronPython;User Instance=false;➥
Max Pool Size=100;Min Pool Size=5;Pooling=true"
>>> conn = SqlConnection(connString)
```

# 提示

最大池大小为 100 和最小池大小为 5 也是 .NET 中的默认值，并且是在生产环境中使用完全合理的值。

## XML

作为数据库存储和检索数据的替代方案，开发人员可以选择使用 XML（可扩展标记语言的缩写）作为他们的首选武器。XML 的有趣之处在于，其技术目的是促进*其他*标记语言的创建。在深入探讨 XML 的使用之前，让我们先看看一些 XML 标记的样子（清单 7-17）。

### 清单 7-17. 一个示例 XML 文档

```xml
<?xml version="1.0" ?>
<documents>
  <document type="book">
    <author>Alan Harris</author>
    <title>Pro IronPython</title>
    <pubYear>2009</pubYear>
  </document>
  <document type="paper">
    <author>King Kong</author>
    <title>How to Climb a Building</title>
    <pubYear>1933</pubYear>
  </document>
</documents>
```

实际上它相当简单。然而，格式正确的 XML 有一些重要的规则需要遵循。

- 标签必须格式良好。这意味着要有开闭尖括号 `<` 和 `>`，以及开闭标签。如果你打开一个元素 `<dog>`，就必须有一个匹配的 `</dog>` 来关闭该元素。
- 标签区分大小写；`<dog>` 不能被标签 `</Dog>` 正确关闭。
- 标签不能重叠，这意味着必须保持树形层次结构。`<dog><cat></cat></dog>` 是有效的，但 `<dog><cat></dog></cat>` 是无效的。在其他标签内打开的标签必须在该同一标签内关闭。

与存储过程类似，关于 XML 的优缺点也存在一些争议。

XML 的支持者认为，它是一种用于传递**元数据**的极佳且结构清晰的方式。它易于形成标准，并且由于其相当严格的规则集，可以轻松进行验证。而反对者则认为 XML 是一次失败的实验。他们认为这是一种极其冗长的数据描述方式，并且在传输过程中容易出错。无论你站在哪一边，XML 仍然是一种常用的通信和存储方法。事实上，在下一章关于 Web 开发的内容中，我们将会看到，不仅 .NET 框架全心全意地采用 XML 来存储其配置数据，就连网页的基本结构也可以用一种与 XML 非常相似的方式来表达。

> **注** *元数据*，顾名思义，就是描述其他数据的数据。在清单 7-17 中，描述文档的 XML 就是一个很好的元数据示例；该 XML 描述了关于其他对象的数据点。

要查看一个处理 XML 的实际示例，让我们使用来自《今日美国》的 RSS 源。在撰写本文时，该源位于 `http://rssfeeds.usatoday.com/usatoday-NewsTopStories`。第一步是编写一小段 IronPython 代码来获取这个源（清单 7-18）。

### 清单 7-18. 获取 RSS 源

```python
>>> import clr
>>> clr.AddReference("System")
>>> clr.AddReference("System.Net")
>>> from System import *
>>> from System.Net import *
>>> from System.IO import *
>>> request = ➥
WebRequest.Create("http://rssfeeds.usatoday.com/usatoday-NewsTopStories")
>>> response = request.GetResponse()
>>> reader = StreamReader(response.GetResponseStream())
>>> result = reader.ReadToEnd()
```

名为 `result` 的变量现在包含了 RSS 源的完整 XML 标记。你可以自行验证。请注意，为简洁起见，此处未显示全部内容；打印 `result` 变量时，你将看到更多的输出（清单 7-19）。

### 清单 7-19. 获取 RSS 源（续）

```python
>>> print result.ToString()
<?xml version="1.0" encoding="UTF-8"?>
<rss ➥
version="2.0">
<channel>
<cf:treatAs>list</cf:treatAs>
<title>USATODAY.com News - Top Stories</title>
<link>http://www.usatoday.com/news/default.htm</link>
<description>USATODAY.com News - Top Stories (USA TODAY)</description>
<language>en-us</language>
<copyright>Copyright 2009, USATODAY.com, USA TODAY</copyright>
<lastBuildDate>Mon, 09 Mar 2009 22:07:00 GMT</lastBuildDate>
<image>
<title>USATODAY.com News - Top Stories</title>
```

现在我们有了 XML，但它是以字符串格式存在的，这对于导航来说并不十分有用；它是一个相当扁平、无意义的结构。我们可以使用一些字符串解析方法来尝试提取我们想要的数据，但这将是一个笨拙且不必要的步骤。我们应该将其视为正确的 XML，并使用 .NET 提供的导航方法（清单 7-20）。

### 清单 7-20. 获取 RSS 源（续）

```python
>>> clr.AddReference("System.Xml")
>>> from System.Xml import *
>>> xmlReader = ➥
XmlTextReader("http://rssfeeds.usatoday.com/usatoday-NewsTopStories")
>>> while (xmlReader.Read()):
print xmlReader.NodeType.ToString() + " " + xmlReader.Name
(press Enter here)
```

`XmlTextReader` 是 XML 中与 `SqlDataReader` 等效的类。它是一个只向前读取器，速度非常快，但不允许修改底层数据。它仅用于高效检索。如果我们想将 XML 文档写入磁盘呢（清单 7-21）？

### 清单 7-21. 将 XML 文件写入磁盘

```python
>>> import clr
>>> clr.AddReference("System")
```


>>> `clr.AddReference("System.Xml")`

>>> `from System import *`

>>> `from System.Xml import *`

>>> `from System.IO import *`

>>> `xmlWriter = XmlTextWriter("C:\Python\IPXml.xml", Text.Encoding.UTF8)`

>>> `xmlWriter.WriteProcessingInstruction("xml", "version='1.0' encoding='UTF-8'")`

>>> `xmlWriter.WriteStartElement("dog")`

>>> `xmlWriter.WriteStartElement("cat")`

>>> `xmlWriter.WriteEndElement()`

>>> `xmlWriter.WriteEndElement()`

>>> `xmlWriter.Close()`

在记事本中打开此文件，结果如图 7-5 所示，表明我们已成功将数据存储到驱动器中。

![图 79](img/index-207_1.png)

**184**

第 7 章 n﻿ 数据操作

**图 7-5.** *XML 文件已成功创建。*

**逗号分隔值**

逗号分隔值（CSV）是一种非常简单的数据存储方式。从某种程度上说，它们与数据库非常相似；也就是说，可以用行和列的概念来理解。

每一行文本表示为一行；列之间用逗号分隔。

n**注意** 从技术上讲，分隔值的*不一定*非得是逗号。它可以是任何你想要解析的字符。但显然，如果有人期望你处理传统的 CSV 数据，那么这个人会期望字母 C 代表*逗号*（comma）。

我创建了一个包含一些 CSV 数据的简单文本文件，并将其保存到桌面（图 7-6）。你会发现，在 IronPython 中读取这些信息极其简单（清单 7-22）。

![图 80](img/index-208_1.png)

第 7 章 n﻿ 数据操作

**185**

**图 7-6.** *一个简单的 CSV 文件*

**清单 7-22.** *读取并显示 CSV 文件的内容*

```python
>>> import clr

>>> clr.AddReference("System")

>>> from System.IO import *

>>> lines = File.ReadAllLines("C:\Python\data.csv")

>>> for line in lines:

fields = line.Split(',')

for field in fields:

print field
```

*(在此处按回车键)*

the

quick

brown

fox

jumped

over

the

lazy

dog

**186**

第 7 章 n﻿ 数据操作

**创建高效的数据层**

正如我一直强调的，在构建应用程序时，分离关注点并将代码划分为易于维护的层非常重要。在此之前，这主要局限于表示层和业务层，但三层架构的第三个组成部分是数据层。构建一个高效且易于维护的数据层不一定是噩梦；事实上，如果规划得当，它可以非常简单。

首要考虑的问题是评估底层数据存储平台发生变化的可能性。.NET 为不同的数据源提供了多种提供程序，但到目前为止，我们一直绑定在特定的一个（MS SQL Server）上。如果我们的数据存储不太可能发生变化，那也没问题。我自己也没有计划将本地机器上的 SQL Server 迁移走，因此我不会为此构建一个数据层。但是，你可能会发现自己需要这样做，特别是当你计划构建公共组件，而无法确切知道他人将使用什么平台时。

你还需要做出设计决策，决定将 SQL 代码存储在哪里。之前我们权衡了是创建存储过程还是使用内联 SQL 的利弊。同样，我建议尽可能使用存储过程。但如果你有少量不常执行的代码，将它们留在代码中也不会导致世界末日。

那么，什么才是一个高效的数据层呢？在我看来，一个高效的数据层在能够轻松、直接地访问底层数据存储，同时又不向任何调用层暴露不必要的实现细节时，就完成了它的使命。

这仅仅意味着业务逻辑不应该知道我们正在使用 SQL Server。这些信息*与它无关*。把你的各层想象成吵闹的邻居；你应该指示它们管好自己的事，并执行各自的任务。数据层应处理与数据存储应用程序通信的所有实现细节，并悄悄地将工作的最终结果传递给业务层进行适当处理。为了进行比较，我们将研究一些使用存储过程的方法和一些使用内联 SQL 的方法，以便你做出明智的选择。

**注意** 数据层的圣战抱怨由此开始。应用程序的存储过程是否应该只进行极简、直接的数据检索，并将*所有*处理工作留给业务层，即使这意味着检索并返回不必要的数据？究竟什么才算业务逻辑，它是否应该在存储过程中占有一席之地？这些问题都不容易回答。在我看来，决策最终取决于可维护性。如果代码在某个特定位置明显难以维护，那么它很可能需要被移到别处。你可能会发现将其移到另一层是个坏主意，或者并不能提高应用程序的可维护性，但永远不要害怕稍微打破规则，去寻找最适合你特定应用程序的方案。

第 7 章 数据操作

**187**

让我们从头开始设计一个数据层。我们将创建一个名为 *IPData* 的新 Windows Forms 项目；像往常一样，确保勾选 *为解决方案创建目录* 复选框。

项目创建完成后，右键单击项目并添加一个名为 *Data* 的文件夹。接下来，向这个 *Data* 文件夹中添加一个新的类文件。我们将这个文件命名为 *dataManager.py*。该类的代码如清单 7-23 所示。

**清单 7-23.** *dataManager.py 类*

```python
import clr

clr.AddReference("System")

clr.AddReference("System.Data")

from System import *

from System.Data import *

from System.Data.SqlClient import *

class dataManager:

    "我们的 IronPython 测试应用程序的数据层管理器"

    def GetConnection(self):

        "获取一个新的 SqlConnection 对象"

        conn = SqlConnection("Data Source=ALAN-DEVPC\SQLEXPRESS;➥

Integrated Security=True;Initial Catalog=IronPython;User Instance=False;➥

Max Pool Size=100;Min Pool Size=5;Pooling=True")

        return conn

    def GetCommand(self, commandString, connection):

        "获取一个新的 SqlCommand 对象"

        comm = SqlCommand(commandString, connection)

        return comm
```

请注意，这也满足了之前我们提到的连接池要求。

通过定义一个每次返回相同连接字符串的 *GetConnection* 方法，我们在连接池方面应该不会有任何问题（并且如果将来这里的设置需要更改，我们只需在这一处进行修改，这将使维护更简单）。

**使用 dataManager**

现在，我们可以在 *Data* 文件夹中创建一个 *employeeData* 类，该类利用 *dataManager* 类来处理数据访问的连接方面（清单 7-24）。

**188**

第 7 章 数据操作

**清单 7-24.** *employeeData.py 类*

```python
import clr

clr.AddReference("System")

clr.AddReference("System.Data")

from System import *

from System.Data import *

from System.Data.SqlClient import *

from dataManager import *

class employeeData:

    "Employee 表的数据类。"

    def GetEmployeeNameByID(self, employeeID):

        result = String.Empty

        dm = dataManager()

        conn = dm.GetConnection()

        comm = dm.GetCommand("GetEmployeeNameByID", conn)

        comm.CommandType = CommandType.StoredProcedure

        conn.Open()

        comm.Parameters.AddWithValue("@employeeID", employeeID)
```



```python
reader = comm.ExecuteReader()

if (reader.Read()):

    result = reader.GetString(0)

reader.Close()

conn.Close()

return result
```

那么，让我们看看`GetEmployeeNameByID`方法中发生了什么。首先，我们创建了一个名为`result`的变量，用于保存方法的输出（如果有的话）。接下来，我们实例化了一个`dataManager`类。然后我们创建了一个连接，接着是一个命令。注意，我们将一个 SQL 语句（一系列命令或存储过程的名称）以及连接本身传递给了`GetCommand`方法。接着，我们明确告诉命令对象，我们提供的内容应被视为一个存储过程。如果你有一个存储过程但没有执行这一步，该过程将不会被执行。

**注意** 反之则不成立：如果你提供的是 SQL 语句（例如`SELECT * FROM Employee`），则无需为`CommandType`参数指定任何特定内容。仅当你指示 SQL

如果命令文本是存储过程的名称，那么服务器需要额外执行这一步。

第 7 章 数据操作

**189**

接下来，我们向命令对象添加了必要的参数，并提供了适当的值。我们从表中检索结果，并通过结果字符串返回。现在我们可以调用我们的`employeeData`类了——不是吗？从技术上讲，是的。但开发者之间交流时，不，我们不能。我们不能调用它，因为唯一能调用它的地方是用户界面直接调用，而我们已经确定这是不允许的。

**常规操作**

在应用程序中添加一个名为`Business`的文件夹，并在其中创建一个`employeeBusiness`类（清单 7-25）。

**清单 7-25.** `employeeBusiness.py`类

```python
from employeeData import *

class employeeBusiness:

    "Employee 表的业务类。"

    def GetEmployeeNameByID(self, employeeID):

        emData = employeeData()

        return emData.GetEmployeeNameByID(employeeID)
```

诚然，`business`类中的`GetEmployeeNameByID`方法除了充当传递通道外，并没有做太多事情。*这并非坏事*。我听过有人对此提出反对意见，但我发现拥有这种设置能为你提供更多选择。当然，目前它除了作为传递通道外没有其他功能。但如果将来需求发生变化，你的代码中已经有了可以挂接额外代码的钩子。如果你选择更简单、更直接的路径，即使进行基本更改（例如，你可能需要在此处验证`employeeID`值以确保它是整数而不是字符串），你也需要重构多个位置。

现在我们可以修改主窗体以接受一些用户输入，以便动态检索这些字段。在窗体中添加一个文本框和一个按钮。将文本框命名为`txtEmployeeID`，按钮命名为`btnSubmit`。将按钮的文本设置为`Get Name`。

双击按钮并添加清单 7-26 中的代码。

![Image 81](img/index-213_1.png)

![Image 82](img/index-213_2.png)

**190**

第 7 章 数据操作

**清单 7-26.** *已连接代码的提交按钮*

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _btnSubmit_Click(self, sender, e):
    employee = employeeBusiness()
    self._txtEmployeeID.Text =➥
    employee.GetEmployeeNameByID(self._txtEmployeeID.Text)
```

你还需要在窗体顶部导入`employeeBusiness`类。现在，如果你运行应用程序，可以在文本框中输入员工 ID，点击按钮后，文本将被替换为员工姓名（图 7-7）。

**图 7-7.** *数据层根据用户输入准确返回了我们的字段。*

然而，一切并非完全顺利。观察一下，当你再次点击 Get Name 按钮，但没有输入数字而是输入了员工姓名时会发生什么（图 7-8）。

![Image 83](img/index-214_1.png)

第 7 章 数据操作

**191**

**图 7-8.** *哎呀！这就是连接泄漏的方式。注意我们没有调用 Close 方法。*

**异常处理！**

我们有多个地方可以介入并进行一些数据验证。但无论我们做什么，*必须*确保在发生异常时关闭连接并释放资源。因此，让我们用一些异常处理块来修改`employeeData`类（清单 7-27，图 7-9）。

**清单 7-27.** *使用异常处理修改 employeeData 类*

```python
import clr
clr.AddReference("System")
clr.AddReference("System.Data")
from System import *
from System.Data import *
from System.Data.SqlClient import *
from dataManager import *
```

**192**

第 7 章 数据操作

```python
class employeeData:
    "Employee 表的数据类。"

    def GetEmployeeNameByID(self, employeeID):
        result = String.Empty
        dm = dataManager()
        conn = dm.GetConnection()
        comm = dm.GetCommand("GetEmployeeNameByID", conn)
        comm.CommandType = CommandType.StoredProcedure
        try:
            conn.Open()
            comm.Parameters.AddWithValue("@employeeID", employeeID)
            reader = comm.ExecuteReader()
            if (reader.Read()):
                result = reader.GetString(0)
            reader.Close()
            conn.Close()
            return result
        except:
            conn.Close()
            if (conn.State == ConnectionState.Open):
                conn.Close()
            return result
```

**提示** 为什么这里要多次调用`conn.Close()`？简单来说，多次调用它没有任何惩罚或风险。`Close`方法在连接关闭后再次调用不会抛出异常，它只会静默地执行。严格来说，在这段代码中它不应该被调用超过两次，因为最后的 Close 被包裹在一个针对连接当前状态的检查中。

如果你再次运行应用程序，可以随意尝试提交任何内容。数据库只会为表中存在的员工 ID 返回有效结果。任何不符合该条件的内容都会导致文本框显示空白值。

![图 84](img/index-216_1.png)

![图 85](img/index-216_2.png)

第 7 章 n﻿ 数据操作

**193**

**图 7-9.** *有了异常处理机制，程序不再灾难性地崩溃。*

**提示** 根据定义，异常是用来处理特殊的、边缘情况的。你不应该将程序的运行依赖于你创建的异常。尽管在 .NET 中异常处理非常快，但它仍然是相当昂贵的操作。在更早的层级进行简单的检查，可以避免设置 SQL 连接和参数、处理异常、清理等开销。

**插入新员工**

现在让我们尝试向表中添加一名新员工。为了简单起见，我们将硬编码部门信息，但此时添加一个额外的参数应该相当直接。在`employeeData`类中，添加清单 7-28 所示的方法。

**清单 7-28.** *使用插入代码修改 employeeData 类*

```python
def InsertNewEmployee(self, employeeName):
    dm = dataManager()
    conn = dm.GetConnection()
    comm = dm.GetCommand("INSERT INTO Employee VALUES➥
    (1, @name, @birthDate, @hireDate)", conn)
    try:
        conn.Open()
        comm.Parameters.AddWithValue("@name", employeeName)
        comm.Parameters.AddWithValue("@birthDate", DateTime.Now.ToString())
```

![图 86](img/index-217_1.png)

**194**

第 7 章 n﻿ 数据操作



# 第 7 章 数据操作

## 删除员工

最后，让我们编写一些代码来从表中删除员工。向 `employeeData` 类添加清单 7-30 中的代码。

**清单 7-30.** 向 `employeeBusiness` 类添加删除代码

```python
def DeleteEmployee(self, employeeID):
    dm = dataManager()
    conn = dm.GetConnection()
    comm = dm.GetCommand("DELETE FROM Employee WHERE employeeID = @employeeID", conn)
    try:
        conn.Open()
        comm.Parameters.AddWithValue("@employeeID", employeeName)
        comm.ExecuteNonQuery()
        conn.Close()
    except:
        conn.Close()
        if (conn.State == ConnectionState.Open):
            conn.Close()
```

现在我们可以从业务层调用该代码（清单 7-31）。

**清单 7-31.** 从业务层调用删除代码

```python
def DeleteEmployee(self, employeeID):
    emData = employeeData()
    emData.DeleteEmployee(employeeID)
```

最后一步是创建一些 UI 控件，然后运行应用程序进行测试。为了方便起见，清单 7-32 显示了整个 UI 代码文件，清单 7-33 显示了整个业务层代码文件，清单 7-34 显示了整个数据管理器代码文件，清单 7-35 显示了整个员工数据代码文件。

**清单 7-32.** 整个 UI 代码文件

```python
import System
from System.Windows.Forms import *
from System.ComponentModel import *
from System.Drawing import *
from clr import *
from employeeBusiness import *

class IPData: # namespace

class Form1(System.Windows.Forms.Form):
    """type(_txtEmployeeID) == System.Windows.Forms.TextBox, type(txtNewEmployee) == System.Windows.Forms.TextBox, type(_btnAdd) == System.Windows.Forms.Button, type(_txtDelEmployee) == System.Windows.Forms.TextBox, type(_btnDelete) == System.Windows.Forms.Button, type(_btnSubmit) == System.Windows.Forms.Button"""
    __slots__ = ['_txtEmployeeID', '_txtNewEmployee', '_btnAdd', '_txtDelEmployee', '_btnDelete', '_btnSubmit']

    def __init__(self):
        self.InitializeComponent()

    @accepts(Self(), bool)
    @returns(None)
    def Dispose(self, disposing):
        super(type(self), self).Dispose(disposing)

    @returns(None)
    def InitializeComponent(self):
        self._txtEmployeeID = System.Windows.Forms.TextBox()
        self._btnSubmit = System.Windows.Forms.Button()
        self._txtNewEmployee = System.Windows.Forms.TextBox()
        self._btnAdd = System.Windows.Forms.Button()
        self._txtDelEmployee = System.Windows.Forms.TextBox()
        self._btnDelete = System.Windows.Forms.Button()
        self.SuspendLayout()
        #
```

同样，最佳实践是不直接从用户界面调用此方法，因此打开 `employeeBusiness` 类并向其中添加清单 7-29 所示的方法。

**清单 7-29.** 使用插入代码修改 `employeeBusiness` 类

```python
def InsertNewEmployee(self, employeeName):
    emData = employeeData()
    emData.InsertNewEmployee(employeeName)
```

现在我们可以向窗体添加一个额外的文本框和按钮。这组控件将用于向表中添加员工。将文本框命名为 `txtNewEmployee`，按钮命名为 `btnAdd`，文本标签设置为 `Add Name`（图 7-10）。当你运行应用程序时，应该能够向表中添加员工。

**图 7-10.** 用于添加员工的一组 UI 控件

**提示** 这个 UI 确实相当简陋。这里的关键是底层结构，而不是花大量时间在一个你知道不会投入实际使用的测试 UI 上。在开发过程中，有时你会为了快速测试某个想法而创建相当简陋的 UI（有时称为*模拟*），所以不要总是执着于制作一个花哨的 UI，除非你计划向客户或老板演示它。
