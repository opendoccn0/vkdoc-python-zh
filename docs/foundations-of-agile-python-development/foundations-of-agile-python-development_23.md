# 必须匹配整个文本字符串

text = self.soup.find(text='Comic Feeds')

assert text == 'Comic Feeds'

当 `find` 的参数在同一个表达式中使用时，它们会进行“与”运算，从而限制返回的元素集合。

`name` 和 `text` 搜索属性并不仅限于字符串。它们可以被正则表达式替代。这一点在与 `findAll()` 方法结合使用时特别有用，该方法会返回所有匹配项，而不仅仅是第一个。

import re

...

def test_find_all_elements_with_e(self):

has_e = self.soup.findAll(name=re.compile('e'))

element_names = [x.name for x in has_e]

assert element_names == ['head', 'title']

**测试 JavaScript**

测试 JavaScript 远比测试其他类型的内容复杂。它带来了许多与测试 Python 相同的问题。与 Python 一样，也有用于执行单元测试和功能测试的工具。本章中，我将只讨论前者。

为了对 JavaScript 进行单元测试，你必须能够运行 JavaScript 代码。有独立的 JavaScript 解释器，但与浏览器相比，它们存在一些缺点。

首先，也是最重要的一点，每个浏览器都有一套略有不同的库。在独立解释器中模拟这些差异是一个技术挑战，至今无人能够完全解决，而且也不太可能有人会去解决。由于这些差异必须被测试，我们只能选择在目标浏览器中执行代码。

这可以通过由 Pivitol Labs 的 Edward Hieatt 编写的软件包 JsUnit（[www.jsunit.net/](http://www.jsunit.net)）来完成。不要将其与 Jörg Schaible 编写的同名 JsUnit 包混淆。

**使用 JsUnit**

使用 JsUnit 的第一步是获取一份副本。可以从 [`downloads.sourceforge.net/jsunit`](http://downloads.sourceforge.net/jsunit) 下载。截至本文撰写时，有两个 ZIP 文件可用。一个是 Eclipse 插件，另一个是 JsUnit 本身。遗憾的是，该 Eclipse 插件不兼容最新版本的 Eclipse（撰写本文时为 3.2），因此我不会讨论它的使用。

我们将把 JsUnit 与之前章节中的 RSReader 项目结合使用。

这是项目中第一个非 Python 工具，因此它被放在一个不同的位置。当项目规模较小时，我倾向于创建一个通用的 `tools` 目录。只有当某一类工具足够庞大时，我才会创建专门的目录层级。

$ cd /Users/jeff/Documents/ws/rsreader

$ ls

build/ setup.py

dist/

setuptools-0.6c7-py2.5.egg

ez_setup.py src/

ez_setup.pyc thirdparty/

setup.cfg

$ mkdir tools

$ cd tools

$ curl -L -o jsunit2.2alpha11.zip **➥**

[`downloads.sourceforge.net/jsunit/jsunit2.2alpha11.zip`](http://downloads.sourceforge.net/jsunit/jsunit2.2alpha11.zip)

% Total % Received % Xferd Average Speed Time Time Time Current Dload

Upload Total Spent Left Speed

100 5968k 100 5968k 0 0 967k 0 0:00:06 0:00:06 --:--:-- 1169k $ unzip jsunit2.2alpha11.zip

inflating: jsunit/app/css/readme

inflating: jsunit/app/emptyPage.html

...

inflating: jsunit/tests/jsUnitUtilityTests.html

inflating: jsunit/tests/jsUnitVersionCheckTests.html

$ ls

jsunit/ jsunit2.2alpha11.zip

$ rm jsunit2.2alpha11.zip

JavaScript 源代码和测试将被放置在自己的目录树中：

$ cd ..

$ mkdir javascript

$ ls

build/ setup.py

dist/

setuptools-0.6c7-py2.5.egg

ez_setup.py src/

ez_setup.pyc thirdparty/

**javascript/**

tools/

setup.cfg

$ cd javascript

$ mkdir src

$ mkdir test

$ ls

src

tests

**运行测试**

你可以独立运行测试，也可以分布式运行。独立测试适用于开发测试本身或交互式测试小段代码，因为它们需要用户与 Web 浏览器进行交互。分布式测试则从构建过程中运行。它们使用一个可能位于其他机器上的 Web 浏览器集群。

首先，我将演示独立测试。一旦你掌握了如何使用 JsUnit，我将转向分布式测试，以便将它们集成到更大的构建中，实现自动执行。

JsUnit 测试运行器是浏览器中的一个网页。在你选择的浏览器中打开文件 `rsreader/tools/jsunit/app/testRunner.html`。在我的系统上，路径是 `file:///Users/jeff/Documents/ws/rsreader/tools/jsunit/testRunner.html`。测试运行器如图 10-1 所示。

![Image 337](img/index-347_1.jpg)

**图 10-1.** *JsUnit 独立测试运行器*

包含要运行测试的文件名被输入到第一个文本框中。点击文本框旁边的“Run”按钮即可加载并运行测试。

一个 JsUnit 测试就是一个 HTML 文件。JavaScript 文档经常操作文档结构，因此它必须作为测试的一部分包含在内。HTML 是实现这一点的自然场所。以下文件定义了一个函数以及该函数的测试：

$ more test/lineTest.html

<html>

<head>

<title>Test Page line(m, x, b)</title>

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

</script>

<script language="JavaScript">

function line(m, x, b) {

return m*x + b;

}

function testCalculationIsValid() {

assertEquals("zero intercept", 10, line(5, 2, 0));

assertEquals("zero slope", 5, line(0, 2, 5));

assertEquals("at x = 10", 25, line(2, 10, 5));

}

</script>

</head>

<body>

This page tests line(m, x, b).

</body>

</html>

首先注意，所有测试代码都位于 `<head>` 标签内。第一个 `<script>` 标签使其成为一个 JsUnit 测试：

<html>

...

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

...

</html>

它加载了所有 JsUnit 测试代码，这些代码会在测试页面加载完成后执行。如果此加载过程出现问题，你将看到如图 10-2 所示的消息。

**■注意** 我强烈建议你将“页面加载超时”和“页面设置超时”调整为更小的值。它们以秒为单位指定，默认值为 2 分钟（120 秒）。当你从文件系统运行小型测试时，这个时间太长了。2 到 5 秒之间是一个合理的值。

**图 10-2.** *令人畏惧的“读取测试页面...超时”警告*

图 10-2 中的错误意味着两种情况之一：要么文件不存在，要么 `jsUnitCore.js` 的路径不正确。你可以通过尝试在普通 Web 浏览器中加载该 URL 来检查前者。后者则稍微棘手一些。切换到测试页面的目录（本例中为 `/Users/jeff/Documents/ws/rsreader/javascript/test`），然后剪切并粘贴 script 标签的 `src` 属性中的路径。

这是开始使用 JsUnit 时最令人沮丧的一点。好消息是，一旦解决了这个问题，你就不必再处理它了。如果你使用 Eclipse 和 Pydev，你应该为这些测试页面设置一个模板，这样你项目中的其他人也不必处理这个问题。

一次成功的测试运行如图 10-3 所示。进度条是满的且为绿色，总测试执行时间显示在其上方。请注意，这个极其简单的测试运行耗时超过半秒。

**图 10-3.** *测试运行并成功。*

JsUnit 测试很*慢*。这凸显了所有 JavaScript 测试工具的一个主题：编写尽可能少的测试。不过，不要通过偷工减料来做到这一点——而是通过结构化你的代码，使你只需要运行尽可能少的测试。

一个很好的方法是将繁重的工作交给别人。有大量优秀的免费 JavaScript 库可以实现你所需的大部分功能。MochiKit、script.aculo.us 和 Ext JS 是其中最流行的三个。使用它们。

**工作原理**

测试用例通过名称来识别。如果一个函数以字符串 `test` 开头，那么它就被视为一个测试。JsUnit 是 XUnit 框架的直接翻译，就像 Python 的 `unittest` 一样。大多数主要概念之间存在一一对应关系。如表 10-3 所示。

**表 10-3.** *unittest 和 JsUnit 之间的对应关系* **unittest**

**JsUnit**

TestCase 类

测试页面

测试方法

测试函数

测试套件

测试套件页面

继承 unittest.TestCase

包含 app/jsUnitCore.js

导入被测代码

包含被测代码

setUp() 和 tearDown() 方法

setUp() 和 tearDown() 函数

IDE 测试运行器

Web 浏览器测试运行器

两者之间的对应关系也延续到了测试方法上。这些相似之处如表 10-4 所示。

**表 10-4.** *unittest 测试方法与 JsUnit 测试函数之间的对应关系* **unittest 方法**

**JsUnit 函数**

assert_()

assert()

failUnless()

assertTrue()

assertTrue()

assertTrue()

failIf()

assertFalse()

assertFalse()

assertFalse()

assertEqual()

assertEquals()

failUnlessEqual()

assertEquals()

assertNotEqual()

assertNotEquals()

failIfEqual()

assertNotEquals()

failUnless(x is None)

failIf(x is None)

failUnless(x is None)

assertNull()

failIf(x is None)

asssertNotNull()

assertNaN()

assertNotNan()

**未定义之鉴赏家**

如果你不熟悉 JavaScript，有几个方法需要解释一下。

与 Python 不同，JavaScript 区分变量声明和变量赋值。在 JavaScript 中，变量在使用前必须先声明。在你给该变量赋值之前，它的值是 `undefined`。（称之为*未初始化*可能更清晰。）在你给变量赋值之后，它就不再是 `undefined` 了。当你想说这个变量没有值时，你给它赋值为 `null`，这对应于 Python 的 `None`。

由于变量可以处于两种不同的不确定状态，因此有必要拥有两套不同的测试方法。由于 Python 变量是通过赋值动作创建的，因此不存在已声明但未赋值的变量，也就不需要这些测试函数。代价是，在 Python 中，有可能通过拼写错误意外创建新变量。以下测试函数展示了 `undefined` 和 `null` 之间的关系：

function testVariableInitializationStates() {

var foo;

assertUndefined(foo);

assertNotNull(foo);

foo = 0;

assertNotUdefined(foo);

assertNotNull(foo);

foo = null;

assertNotUndefined(foo);

assertNull(foo);

}

测试方法中可见的第二个特性是值 `NaN`，它是 *Not a Number*（非数字）的缩写。JavaScript 从许多在 Python 中会引发异常的算术表达式中返回 `NaN`。通常，当字符串到数字的转换失败时也会出现这种情况。以下 Python 测试检查了这种失败情况：

def testNumericConversionFailure(self):

self.failUnlessRaises(ValueError, int, 'foo')

它等价于这个 JavaScript 测试：

function testNumericConversionFailure() {

assertNaN(parseInt('foo'));

}

值 `NaN` 是一个有效的 JavaScript 数字，它可以参与正常的计算。JavaScript 也有特殊值来表示正无穷和负无穷。总的来说，在 Python 会生成诸如 `DivisionByZero` 之类的异常的地方，JavaScript 会返回一个表示该数值结构的合理但不太有用的符号。

Python 也有 `nan`，但它出现在更少的地方。虽然 Python 混合了异常和特殊符号表示，但 JavaScript 在其用法上令人愉快地保持一致。

**增加一点现实感**

请注意，在表 10-3 中，我提到了在测试中包含被测代码。然而，在简单的测试示例中我并没有这样做，被测函数 `slope(m, x, b)` 是在测试本身内部声明的。为了使示例更真实一些，我将把它移动到一个名为 `line.js` 的源目录文件中，并在测试中引用它。被测代码如清单 10-1 所示，测试如清单 10-2 所示。

**清单 10-1.** *rsreader/javascript/src/line.js 中的被测代码* function line(m, x, b) {

return m*x + b;

}

**清单 10-2.** *rsreader/javascript/test/lineTest.html 中的测试代码*

<html>

<head>

<title>Test Page line(m, x, b)</title>

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

</script>

**<script language="JavaScript" src="../src/line.js"></script>**

<script language="JavaScript">

function testCalculationIsValid() {

assertEquals("zero intercept", 10, line(5, 2, 0));

assertEquals("zero slope", 5, line(0, 2, 5));

assertEquals("at x-axis", 25, line(2, 10, 5));

}

</script>

</head>

<body>

This a page tests line(m, x, b).

</body>

</html>

完成这些更改后，测试成功执行，测试运行器中显示绿色条。

**操作 DOM**

要执行任何有趣的操作，JavaScript 程序必须与用户交互，而与用户交互就必须与浏览器交互。这是通过*文档对象模型（DOM）*完成的。DOM 是呈现给用户的 HTML 文档的标准内部表示。它充当浏览器和 JavaScript 解释器之间的正式接口。

任何在浏览器和你的 JavaScript 代码之间传递的内容都通过 DOM。通过将测试嵌入到 HTML 页面中，JsUnit 使它们能够访问 DOM。

我们将向 `line.js` 添加一个验证函数。它将检查名为 `lineForm` 的表单中名为 `slope` 的输入字段。当出现错误时，它将使用 ID 为 `errorMsg` 的 `<div>` 标签写入一条错误消息。当有人点击“calculate”按钮时，验证将被激活。清单 10-3 给出了一个测试文档骨架，我们将在逐步讲解过程中填充它。

**清单 10-3.** *rsreader/javascript/test/testSlopeValidator.html 的测试骨架*

<html>

<head>

<title>Test Page line(m, x, b)</title>

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

</script>

<script language="JavaScript" src="../src/line.js"></script>

<script language="JavaScript">

**// 测试代码放在这里**

</script>

</head>

<body>

**// 测试用的 DOM 元素放在这里**

</body>

</html>

输入需要一个名为 `slopeForm` 的表单。由于表单不会被提交，我们不需要包含 `action`。

<form name="lineForm">

</form>

表单需要包含名为 `slope` 的输入文本字段：

<form name="lineForm">

**<input type="text" name="slope"/>**

</form>

当用户点击“calculate”按钮时，验证器被激活：

<form name="lineForm">

<input type="text" name="slope"/>

**<input type="button" value="Calculate" onclick="validateSlope()"/>**

</form>

测试永远不会调用“calculate”按钮。它作为文档，展示了被测方法应如何在真实文档中使用。

错误消息将呈现在一个 `<div>` 标签中。当验证器运行时，它会更改此元素的内部内容。该标签被分成两部分，以强调内容是重要的。

**<div id="errorMsg"></div>**

<form name="lineForm">

<input type="text" name="slope"/>

<input type="button" value="Calculate" onclick="validateSlope()"/>

</form>

错误消息的位置并不重要。它同样可以是表单的一部分，但将其放在外部强调了这一事实。

对于第一个测试，你只需要验证包含的被测页面定义了你想要测试的方法：

function testThatValidateSlopeIsDefinedAndIncluded() {

validateSlope();

}

测试将查看 `<div>` 标签的值，因此应该在每次测试之前将其清除为已知值。这是通过 `setUp()` 函数完成的：

**function setUp() {**

**document.getElementById('errorMsg').innerHTML = "";**

**}**

function testThatValidateSlopeIsDefinedAndIncluded() {

validateSlope();

}

前面的 JavaScript 和 DOM 固定装置被放置到测试骨架中。最小测试如清单 10-4 所示。

**清单 10-4.** *rsreader/javascript/test/testSlopeValidator.js 中的最小测试*

<html>

<head>

<title>Test Page line(m, x, b)</title>

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

</script>

<script language="JavaScript" src="../src/line.js"></script>

<script language="JavaScript">

**function setUp() {**

**document.getElementById('errorMsg').innerHTML = "";**

**}**

**function testThatValidateSlopeIsDefinedAndIncluded() {**

**validateSlope();**

**}**

</script>

</head>

<body>

**<div id="errorMsg"></div>**

**<form name="lineForm">**

**<input type="text" name="slope"/>**

**<input type="button" value="Calculate" onclick="validateSlope()"/>**

**</form>**

</body>

</html>

`validateSlop()` 函数尚未定义，因此当运行测试时，你会看到一个失败，如图 10-4 所示。

**图 10-4.** *测试因被测代码未实现而失败。*

JsUnit 与 `unittest` 和 Nose 一样，区分失败和错误。失败由断言失败引起，错误由测试在执行过程中崩溃引起。组合的失败和错误显示在“Errors and failures”面板中。

“Errors and failures”面板中的每一行代表一个单元测试。高亮显示一个测试并点击“Show selected”会在一个警告框中显示该测试的详细信息。点击“Show all”会打开一个包含所有失败信息的窗口。失败将显示关于失败的详细信息，例如期望值和实际产生的值。错误将显示一个回溯信息。（如果你经常使用 JavaScript，你会对此垂涎欲滴。）如图 10-5 所示。

**图 10-5.** *“Show all”错误窗口，包含消息和回溯信息* 向 `line.js` 添加一个最小定义。该文件现在内容如下：

$ cat src/line.js

**function validateSlope() {**

**}**

function line(m, x, b) {

return m*x + b;

}

再次运行测试。这次它成功了，如图 10-6 所示。

从现在开始，这个过程与在 Python 中使用 TDD 开发非常相似。你定义一个检查某种验证失败情况的函数：

function testValidationFailsWhenEmpty() {

document.lineForm.slope.value = '';

validateSlope();

var errorMsg = document.getElementById('errorMsg');

assertEquals('You must define a slope', errorMsg.innerHTML);

}

这个函数展示了经典的 XUnit 测试模式。它设置期望值，执行操作，然后检查结果，这些结果可以在测试页面的 `<div id="errorMsg">` 标签中找到。

**图 10-6.** *测试成功运行。*

你运行测试，正如预期的那样，它失败了。然后你向 `validateSlope()` 添加相应的逻辑。新的定义如下：

function validateSlope() {

var errorMsg = document.getElementById('errorMsg');

errorMsg.innerHTML = "You must define a slope";

}

现在当你运行测试时，它成功了。这种来回往复的过程一直持续，直到测试用例完成，如清单 10-5 和 10-6 所示。

**清单 10-5.** *rsreader/javascript/src/line.js 中的被测代码* function line(m, x, b) {

return m*x + b;

}

function validateSlope() {

var slope = document.lineForm.slope.value;

var errorMsg = document.getElementById('errorMsg');

if (!slope) {

errorMsg.innerHTML = 'You must define a slope';

} else if (isNaN(parseInt(slope))) {

errorMsg.innerHTML = "The slope must be a number";

} else {

errorMsg.innerHTML = '';

}

}

**清单 10-6.** *rsreader/javascript/test/testSlopeValidator.html 中的测试代码*

<html>

<head>

<title>Test Page line(m, x, b)</title>

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

</script>

<script language="JavaScript" src="../src/line.js"></script>

<script language="JavaScript">

function setUp() {

// 清除之前的任何消息

errorMsg().innerHTML = '';

}

function testFieldIsBlankAfterSuccessfulValidation() {

document.lineForm.slope.value = '0';

errorMsg().innerHTML = 'an arbitrary message';

pressCalculate();

assertEquals('', errorMsg().innerHTML);

}

function testValidationFailsWhenEmpty() {

document.lineForm.slope.value = '';

pressCalculate();

assertEquals('You must define a slope', errorMsg().innerHTML);

}

function testValidationFailsWhenNotANumber() {

document.lineForm.slope.value = 'this is not a number';

pressCalculate();

expected = 'The slope must be a number';

assertEquals(expected, errorMsg().innerHTML);

}

// 将测试与验证机制细节分离

function pressCalculate() {

validateSlope();

}

// 使测试更简洁

function errorMsg() {

return document.getElementById('errorMsg');

}

</script>

</head>

<body>

<form name="lineForm">

<input type="text" name="slope" value="0"/>

<input type="button" value="Calculate" onclick="validateSlope()"/>

<div id="errorMsg"></div>

</form>

</body>

</html>

关于最终的测试，有几点值得指出：

*   原始的测试函数 `testThatValidateSlopeIsDefinedAndIncluded()` 不再有任何作用，因此已被移除。
*   对被测方法 `validateSlope()` 的调用已被提取到 `pressCalculate()` 方法中。这使得被测试的用户操作更加清晰。它也使得测试对被测试函数名称的依赖更小。这在 JavaScript 中更令人担忧，因为我们没有可用的重构工具。
*   公共子表达式 `document.getElementById('errorMsg')` 已被提取到一个实用方法中。这使得测试代码更简洁，并将此依赖项集中到一个地方，减少了测试的脆弱性。

**聚合测试**

JsUnit 测试可以使用测试套件页面进行组合。测试套件页面不定义任何测试函数。相反，它们定义了一个名为 `suite()` 的单一函数。你创建的这个函数必须返回一个 `jsUnitTestSuite()` 对象。测试页面使用 `addTestPage(testPagePath)` 和 `addTestSuite(testSuite)` 方法添加。后者的参数必须是一个 `jsUnitTestSuite`。

此时，已经定义了两个测试：`testLine.js` 和 `testSlopeValidator.html`。它们被组合到清单 10-7 所示的套件页面中。

**清单 10-7.** *line.js 测试套件 rsreader/javascript/test/lineSuite.html*

<html>

<head>

<title>Test Page line(m, x, b)</title>

<script language="JavaScript"

src="../../tools/jsunit/app/jsUnitCore.js">

</script>

<script language="JavaScript">

**function suite() {**

**var suite = new top.jsUnitTestSuite();**

**suite.addTestPage("../../javascript/test/lineTest.html");** **suite.addTestPage("../../javascript/test/testSlopeValidator.html");** **return suite;**

**}**

</script>

</head>

<body>

All tests for line.js.

</body>

</html>

制作测试套件页面最棘手的部分是确保路径正确。它们是相对于 `testRunner.html` 的，在本例中，`testRunner.html` 位于 `rsreader/tools/jsunit/`。

通常，当你创建测试套件时，你会聚合测试页面或其他套件页面。对于 `addTestPage(testPagePath)` 而言，一个充满测试函数的测试页面和一个定义了套件的测试页面之间没有区别。因此，你很少会处理测试套件对象和使用 `addTestSuite(testSuite)`。以下 `suite()` 函数将几个测试套件页面聚合到一个套件中：

function suite() {

// 几何套件

var suite = new top.jsUnitTestSuite();

suite.addTestPage("../../javascript/test/lineSuite.html");

suite.addTestPage("../../javascript/test/circleSuite.html"); return suite;

}

**通过 URL 运行测试**

还记得我写过的关于 JsUnit 很慢的内容吗？上述包含四个方法的测试套件在双核 2.3 GHz 处理器的 Firefox 2.0.0.14 上大约需要 1.7 秒。运行一套详尽的 JsUnit 测试需要很长时间。在开发过程中，你会频繁运行测试，因此你会希望将它们分解成有意义且有用的块，以便根据需要快速运行。本质上，你将使用测试套件作为优化测试运行的手段。你经常会交互式地运行特定的套件。

你会发现自己在不断地粘贴、点击和运行。任何能加速这个过程的方法都会让你的生活更轻松，并鼓励你使用测试。你可以通过将信息作为测试页面 URL 的一部分来轻松加快速度。

几个参数可以作为测试运行器 URL 的一部分提供。`testPage` 参数是要运行的测试页面的路径。`autoRun` 参数告诉运行器立即执行测试页面。与其加载测试运行器、输入测试页面然后点击“Run”，你可以简单地打开以下 URL 来执行 `lineSuite.html`：

file:///Users/jeff/Documents/ws/rsreader/tools/jsunit/testRunner.html?testPage=/**➥**

Users/jeff/Documents/ws/rsreader/javascript/test/lineSuite.html&autoRun=true 值也可以传递给测试页面本身。任意的参数/值对可以放置在 URL 中。当页面运行时，这些值将通过对象 `top.jsUnitParmHash` 对测试可用。参数可以作为 `top.jsUnitParmHash.parameterName` 或 `top.jsUnitParmHash['parameterName']` 访问。

**总结**

Web 是一个由快速发展的技术组成的大杂烩，但其核心基于三件事：一种文档格式（HTML）、一种标识文档的方法（URI/URL）以及一种检索这些文档的网络协议（HTTP）。Web 浏览器从 Web 服务器检索文档并将其呈现给用户。这些文档通过嵌入的 URI 相互链接，浏览器可以跟踪这些链接。

HTML 文档可以充当表单。用户提供请求的信息，该信息被发送回 Web 服务器，服务器再返回另一个文档。最初，所有处理都必须在服务器端进行，但随着 JavaScript 的出现，这种情况发生了变化。

JavaScript 是一种强大的解释型编程语言，在用户的 Web 浏览器中运行。程序嵌入在网页中；它们可以通过网络与加载它们的服务器进行通信。

如今，大多数有趣的 Web 应用程序都基于某种 Web 应用程序框架。这些框架为程序员提供了广泛的服务，例如数据持久化、HTML 模板和会话管理。著名的 Python 框架有 Django、Google App Engine、Pylons、Turbogears 和 Zope。这些框架使用 Python 协议 WSGI 与底层 Web 服务器交互。

Web 应用程序的结构应便于单元测试。MVC 是一种常见的架构选择，它将计算与输出生成和输入处理分离开来。这样，每个组件都可以独立于其他组件进行测试。

这些组件通常使用不同的工具进行测试。测试计算或业务逻辑与测试任何其他程序没有什么不同。输入也适用于类似的处理。真正的区别在于输出。有许多专门的工具用于处理大多数页面生成的标记。两个有用的 Python 库是 `xml.etree.ElementTree` 和 `BeautifulSoup`。

JavaScript 测试才是真正的挑战。它是第二个编程环境，并带有自己的工具。JavaScript 程序是应用程序代码，因此应该使用与程序其余部分相同的纪律和实践来开发。JavaScript 实现在不同浏览器之间存在重要细节上的差异，因此有必要在目标浏览器中测试 JavaScript。最常用的单元测试工具是 JsUnit。它既可以独立模式运行，也可以分布式模式运行。分布式模式与 Python 的集成较差，因此本书只介绍独立模式。

第 11 章将研究验收测试工具。这些工具有助于定义程序的需求，并确保程序按预期运行。我将演示的工具是 PyFit。

**第 11 章**

功能测试

**功**能测试是关于构建正确的代码。它与单元测试同等重要，但受到的关注要少得多。它大致分为三个类别：*验收测试*、*集成测试*和*性能测试*。我不会讨论性能测试，并且只会简要提及集成测试。本章的真正重点是使用 PyFit 进行验收测试，PyFit 是一个功能和集成测试工具。那么什么是集成测试，集成测试与验收测试有何不同？

集成测试确定应用程序的各个大块是否能正确地组合在一起。这就像在尝试将整个碎杯子粘合之前，先拼合几块碎片。如果你无法将大块拼合在一起，那么你就知道无法重新组装整个杯子。这类测试通常不会预先指定，而是由程序员或测试人员在项目进行过程中编写。

验收测试在程序编写之前就开始进行。在一个完美的世界中，它们作为开发迭代中所有新功能的概要。它们是与客户一起编写的。验收测试是用户故事的辅助。用户故事是简短的描述，为功能提供路线图，但它们不提供任何可以自动验证的具体内容。这就是测试的作用所在。

用户故事是开发人员和客户之间讨论的起点。双方共同商讨细节。客户提供所需的输入和产品的广泛行为。客户从高层出发，开发人员从底层出发。他们的目标是在中间某个点会合，这个点既能以客户可以理解的方式捕捉功能的本质，又能提供足够的细节以便量化测试。这次讨论的产物是一个或多个验收测试。

**运行验收测试**

验收测试在构建基础设施中占据与单元测试不同的位置。如果单元测试失败，构建失败；但如果验收测试失败，产品失败。构建必须始终有效，但产品在交付前不必有效，因此验收测试不需要在每次构建时都通过。

然而，验收测试在运行时确实会产生有用的信息。它们的成功和失败表明了产品离完成还有多远。这些信息对开发人员来说很有趣，因为它让他们知道离完成还有多远，但对客户来说也很有趣。它应该对两者都可用，并且应该定期生成，但不需要在每次构建时都生成。

当考虑到功能测试通常比单元测试慢得多时，禁止在每次构建时运行功能测试的禁令就更加重要了。通常，它们会慢几个数量级，在某些情况下，针对成熟产品运行需要花费数天时间。对于大型产品来说，功能测试农场并不罕见。快速运行它们可能是一项重大的工程工作。至少有一位我与之交谈过的人正在将其测试基础设施移植到云计算环境（如 Amazon 的 EC2），以便他们可以在短时间内获得数百台测试机器。幸运的是，我自己还没有遇到过这样的庞然大物。

这个问题可以通过向持续集成服务器添加第二种构建来解决。到目前为止你看到的构建是构建软件然后运行单元测试。我将它们称为*持续构建*。新的构建也会这样做，但在单元测试完成后还会运行功能测试。我将这些称为*正式构建*。正式构建应该定期运行，至少每天一次，最好更频繁，并且结果应该发布给客户。

**PyFit**

FIT（集成测试框架，[`fit.c2.com/`](http://fit.c2.com)）是由 Ward Cunningham 开发的一个工具，旨在促进客户和开发人员之间的协作。测试被指定为表格，这些表格是用客户熟悉的工具编写的。开发人员或测试人员使用这些文档来编写测试。这些表格从文档中提取出来，并驱动验收测试。最终结果也是类似格式的表格。

**FITNESSE**

FIT 催生了一个名为 FitNesse 的系统，它围绕一个 Wiki 构建。测试作为 Wiki 页面输入，这意味着编写测试的人需要学习一个新工具，并且他们需要访问 Wiki 才能编写测试。（坦率地说，Wiki 是编写表格的糟糕地方。）运行验收测试也需要访问 Wiki。

对我来说，真正的缺点是测试与代码无关。无法重现产品先前版本的验收标准。这对于小型团队或一次只部署一个版本系统的项目可能有效。虽然这对许多托管产品来说是事实，但对许多其他软件系统来说并非如此，尤其是那些我与之合作的系统。

FIT 最初是为 Java 开发的，但已经为许多其他语言创建了受祝福的克隆。PyFit 由 John Roth 编写，是 Python 的版本。这种 FIT 风格非常适合从构建中运行。FIT 有四个组件：

*   *需求文档*由客户与开发人员共同创建。它们将测试指定为表格，定义预期的输入和输出，并标识相关的测试夹具。

*   *夹具*由开发人员创建，测试人员对应用程序执行测试。

*   *测试运行器*从需求文档的表格中提取测试数据，然后将数据输入到相关的夹具中。

*   *报告*在测试运行器执行时创建。

这些组件之间的关系如图 11-1 所示。

**图 11-1.** *FIT 的组件*

这些组件在所有 FIT 实现中都是通用的。需求文档可以来自文件系统或 FitNesse 服务器（参见“FitNesse”边栏）。在本章中，它们都将来自本地文件系统。

**编写需求**

对于某些 FIT 实现，需求文档可以采用多种不同的格式。测试表格可以从 Microsoft Word 文档、Excel 电子表格和 HTML 文档中提取。理论上，任何能够表示表格的格式都可以用作源文档，只要提供了转换器。

我最喜欢的文档来源是电子表格。电子表格非常擅长创建、操作和格式化表格，而且每个人都知道如何使用它们。特别是，与我合作的客户对它们有丰富的经验。

现在[有个坏消息：PyFit 不支持它们。使用 PyFit，你只有一种选择：HTML 文件。好消息是，有很多工具可以编辑 HTML 文件，这样你就不必亲自动手了。图 11-2 是一个正在用 Microsoft Word 编写的 FIT 规范。

**图 11-2.** *使用 Microsoft Word 编写 HTML 规范文档*

首先，也是最重要的，非程序员是本文档的目标受众。它有一个你会反复使用的格式：

*   第一部分用人类语言描述了验收测试的目的。它为后续所有内容提供了背景。
*   第二部分描述了测试中使用的变量。一侧是名称，另一侧是描述。以 `?` 结尾的变量名是由测试夹具计算出的结果。
*   随后是一个或多个表格。这些定义了验收标准。

注释可以自由地混合在文档中。文档可以像你希望的那样简单或花哨。当 FIT 运行器处理文档时，它将提取表格并使用它们来驱动夹具。

这些规范不旨在成为详尽检查每个可能输入和输出的数据驱动测试。行应该指定有趣的条件。这些数据应该强调那些对确定测试结果很重要的事情。当只需要几行就能传达功能应该如何工作的完整解释时，提供 50 或 60 行是浪费每个人的时间。

那么每个人是谁？每个人包括客户、开发人员和测试人员。上述规范很可能是由客户创建的。它很粗糙，需要完善。文档可能会通过电子邮件来回传递几次，同时人们讨论各种可能性。最终，团队围在某人的笔记本电脑旁，敲定一个最终版本。这个过程具体如何发生并不重要。重要的是所有利益相关者之间发生了讨论。这个需求文档充当了讨论的核心。它迫使每个人就功能的具体描述达成一致。

在此过程中，团队创建了一个描述应用程序及其操作的通用词汇表。这个词汇表定义了系统隐喻。起初，这个词汇表增长很快，但新术语的诞生速度会迅速下降。

由于团队创建了这些文档，它们处于所有各方都能理解的水平。参与的每一方都会将文档拉向自己的方向。客户希望它们过于抽象，而开发人员希望它们过于具体。参与者需要一段时间才能学会选择正确的层次。这是一个使用同时具备客户和应用程序经验的人员的好时机，例如销售工程师。他们可以在过程早期担任仲裁者。

这就是 FIT 的魔力所在。文档足够抽象，非技术人员可以理解它们并学会使用熟悉的工具来编写它们，同时它们又足够详细，可以从中生成测试。它们的抽象级别使它们能够作为设计规范，而它们的详细程度使它们足以取代技术需求文档和测试计划。由于它们可以执行，它们可以作为正式的验收标准，可以通过自动化进行验证。这也意味着它们不会过时。

图 11-2 中的规范缺少一个关键的东西。FIT 无法知道使用哪个测试夹具。当开发人员开始编写测试实现时，他们会将此信息添加到表单中。新的表格如图 11-3 所示。

**图 11-3.** *已向表格添加夹具绑定。*

在图中，一个夹具绑定已被添加到表格的开头。客户知道这一行是技术人员的神奇东西，所以他们避免修改它。

图 11-3 中的第一行将夹具 `geometry.line.CheckCoordinates` 绑定到表格中的值。开发人员或测试人员创建夹具。这是一个简单（但有缺陷）的例子。

from fit.ColumnFixture import ColumnFixture

class CheckCoordinates(ColumnFixture):

_typeDict={

"slope": "Float",

"x": "Float",

"intercept": "Float",

"y": "Float",

}

slope = 0.0

x = 0.0

intercept = 0.0

def y(self):

return self.slope * self.x

当 FIT 运行时，它会为每个测试生成一个 XML 摘要文档和一个 HTML 页面。此测试和夹具的 HTML 页面如图 11-4 所示。

**图 11-4.** *一个失败测试的 FIT 报告*

成功的测试结果以绿色显示，不成功的以红色显示。这些文档的链接可以提供给客户和管理层。这为他们提供了查看当前开发迭代状态的自助服务视图。

一旦一个组织适应了使用 FIT 作为其主要规范工具，这些报告就会取代许多状态会议和其他正式沟通。

起初，客户和管理层需要熟悉功能完成的节奏和模式。这需要时间，并且需要提前说明。在引入该过程时应小心谨慎，并应谨慎管理期望。

一旦每个人都对这个过程感到满意，它就会带来社会效益。开发人员和管理人员会感觉不那么需要去纠缠开发人员询问项目状态。开发人员会感觉不那么匆忙和压力，并且会给他们带来更大的控制感。

它也会给客户和管理人员带来更多控制感。与其困扰开发团队（管理层喜欢这样做，就像开发团队不喜欢被困扰一样），他们可以查看当天的报告。他们可以检索到的定期有意义的反馈赋予了他们权力，并建立了对他们团队的信任。

**一个简单的 PyFit 示例**

希望上一节已经让你对 FIT 的功能以及它如何使你受益有了很好的了解。不幸的是，设置 FIT 比它需要的更复杂。文档充其量是不完整的，如果你不使用 FitNesse，它无法解决许多实现问题，特别是与从构建中运行 PyFit 相关的问题。幸运的是，这种信息的缺乏掩盖了一个简单的过程。

在新机器上设置构建应该很容易。每个必须安装才能执行构建的额外包都是一个潜在的障碍。当新人开始项目、机器重建或添加新的构建服务器时，每一步都是另一个延迟。每个新包也必须反向移植到所有现有的构建环境中。没有什么比更新源代码后发现需要安装一个新包更令人沮丧的了，因此你的构建应尽可能携带自己的基础设施。

学习 PyFit 的最佳方法是使用它。你可以通过 `easy_install` 安装它，但可执行文件都无法工作，并且构建也无法访问它。相反，你将把它安装到第 10 章为 JsUnit 创建的 `tools` 目录中，构建将从那里运行它。

在我撰写本文时，当前版本是 0.8a2，你可以直接从 [`pypi.python.org/packages/source/P/PyFIT/PyFIT-0.8a2.zip`](http://pypi.python.org/packages/source/P/PyFIT/PyFIT-0.8a2.zip) 下载。

**■注意** 在撰写本文时，FIT 网站的“Download Now”部分也提供了一个早期版本，网址为 [`fit.c2.com`](http://fit.c2.com)。希望在你阅读本文时它已经是最新的了。

$ curl -o /tmp/PyFIT-0.8a2.zip -L**➥**

[`pypi.python.org/packages/source/P/PyFIT/PyFIT-0.8a2.zip`](http://pypi.python.org/packages/source/P/PyFIT/PyFIT-0.8a2.zip)

% Total % Received % Xferd Average Speed Time Time Time Current Dload

Upload Total Spent Left Speed

100 962k 100 962k 0 0 314k 0 0:00:03 0:00:03 --:--:-- 356k $ cd /Users/jeff/Documents/ws/rsreader/tools

$ ls -F

jsunit/

$ unzip /tmp/PyFIT-0.8a2.zip

Archive: /tmp/PyFIT-0.8a2.zip

inflating: PyFIT-0.8a2/PKG-INFO

inflating: PyFIT-0.8a2/README.txt

...

inflating: PyFIT-0.8a2/fit/tests/VariationsTest.py

inflating: PyFIT-0.8a2/fit/tests/__init__.py

$ ls -F

PyFIT-0.8a2/ jsunit/

测试将始终使用 `tools` 中的 PyFit 版本运行，因此文件名中的版本信息是多余的。

$ mv PyFIT-0.8a2 pyfit

$ ls -F

pyfit/

jsunit/

最后，你可以删除之前下载的 ZIP 文件：

$ rm /tmp/PyFIT-0.8a2.zip

此时，你应该检查 `pyfit` 目录及其所有内容。

**为验收测试安家**

与单元测试不同，验收测试不会在每次代码构建时都运行。它们在开发人员需要查看结果时运行，或者在检查迭代进度时运行。后者通常由特殊构建定期完成。这意味着验收测试必须与单元测试分开。你可以通过为验收测试创建一个目录来做到这一点：

$ cd /Users/jeff/Documents/ws/rsreader

$ mkdir acceptance

$ ls -F

**acceptance/**

ez_setup.py

setuptools-0.6c7-py2.5.egg

build/

javascript/

src/

dist/

setup.cfg

thirdparty/

ez_setup.py setup.py tools/

你必须拥有存储需求文档、夹具和报告的位置，并且它们应该是分开的：

$ mkdir acceptance/requirements

$ mkdir acceptance/fixtures

$ mkdir acceptance/reports

此时，你应该将这些内容检入到你的源代码仓库中。

**你的第一个 FIT**

需求文档是 FIT 的核心。可以使用 FIT 创建许多不同系列的测试。我将向你展示如何创建的测试类型是列夹具。*列夹具*是一个表格，其中每一列代表测试的不同输入或输出。每一行是这些值的不同组合。

目前你只能使用 HTML 文档——这是 PyFit 当前理解的格式。但这并不意味着你必须手动编写它们。Microsoft Word、Adobe Dreamweaver 或任何能够读写 HTML 的工具都可以加快工作速度。以下需求文档被写入文件 `acceptance/requirements/geometry/line.html`：

$ cat acceptance/requirements/geometry/line.html

<html>

<head>

<title>Line function for geometry pacakge</title>

</head>

<body>

<table>

<tr><td colspan="4"> **geometry.line.CheckCoordinate**</td></tr>

<tr>

<td> **slope**</td>

<td> **x**</td>

<td> **intercept**</td>

<td> **y?** </td>

</tr>

<tr>

<td> **5**</td>

<td> **3**</td>

<td> **0**</td>

<td> **15**</td>

</tr>

<tr>

<td> **0**</td>

<td> **3**</td>

<td> **2**</td>

<td> **2**</td>

</tr>

</table>

</body>

</html>

测试特定信息以粗体显示。与所有 HTML 一样，在浏览器中解释起来容易得多，如图 11-5 所示。

**图 11-5.** *在浏览器中显示的简单测试表格*

这个表格代表列夹具，它有三个重要部分：

*   第一行有一个单元格，内容为 `geometry.line.CheckCoordinates`。这指定了测试的夹具。
*   第二行为列分配变量名。以 `?` 结尾的列名是测试的预期结果。
*   后续每一行都包含一组测试值。为每一行构造一个测试夹具，并使用每列的值来准备测试或比较结果。

列夹具通常用于表示业务流程。一个朋友最喜欢的 FIT 例子来自他工作过的市场部门。表格由向客户发放优惠券的标准组成。条件很复杂，但引导一个人完成整个过程回答了许多关于哪些值重要、哪些不重要的问题。它们都很容易表示为列。

还有其他类型的夹具，它们有不同的行为，但都以表格形式指定。

夹具

夹具可以被认为是一种命令对象。创建一个夹具，在夹具中设置测试值，然后调用命令方法。变量名和命令方法名与表格中的名称匹配。

在这里，夹具被放置在 `acceptance/fixtures` 中，这是一个 Python 包树的根。由于它是一个 Python 包树，每个子目录都需要有一个 `__init__.py` 文件。

$ mkdir acceptance/fixtures/geometry

$ touch acceptance/fixtures/geometry/__init__.py

$ mkdir acceptance/fixtures/geometry/line

$ touch acceptance/fixture/geometry/line/__init__.py

你会注意到一些奇怪的事情——表格中的绑定是 `geometry.line.CheckCoordinates`。你合理地认为它指定了模块 `geometry.line` 中的类 `CheckCoordinates`，但你会错的。它实际上指定了模块 `geometry.line.CheckCoordinates` 中的类 `CheckCoordinates`。自己去想吧。以下是夹具的代码：

$ cat acceptance/fixtures/geometry/line/CheckCoordinates.py

from fit.ColumnFixture import ColumnFixture

class CheckCoordinates(ColumnFixture):

_typeDict={

"slope": "Float",

"x": "Float",

"intercept": "Float",

"y": "Float",

}

slope = 0.0

x = 0.0

intercept = 0.0

def y(self):

return self.slope * self.x + self.intercept

夹具分为三个部分。所有名称都对应于需求表中的列，减去任何有意义的标点符号，例如测试结果末尾的 `?`。

*   第一部分声明测试的变量及其类型。这反映了 FIT 强类型 Java 的传承。参数类型可以从成员定义中推断出来。
*   第二部分声明并初始化了 FIT 从需求表的每一行提供的变量的默认值。
*   第三部分定义了产生结果的方法。每个方法都以需求表中相应的列命名。

对于这个夹具，你可以认为执行过程遵循以下步骤：

f = CheckCoordinates()

converted_row = converted_values(row, **f._typeDict**)

**f.slope** = converted_row['slope']

**f.x** = converted_row['x']

**f.intercept** = converted_row['intercept']

f.recordAssertionResults('y?', converted_row['y?'], **f.y()**)

实际情况更复杂，但这抓住了过程的本质。

运行 PyFit

PyFit 提供了许多不同的程序来运行测试。它们位于 `tools/pyfit/fit` 中。你需要 `FolderRunner.py`，它从一个目录读取需求文档，并将完成的报告写入另一个目录。`FolderRunner.py` 来自一个 ZIP 文件，在 UNIX 系统上，这意味着可执行位没有被设置，因此你必须调用 Python 来运行它。

$ python tools/pyfit/fit/FolderRunner.py acceptance/requirements acceptance/reports Result print level in effect. Files: 'e' Summaries: 't'

Total tests Processed: 0 right, 0 wrong, 0 ignored, 0 exceptions

这表明没有找到测试。默认情况下，`FolderRunner.py` 只搜索你指定的顶级目录，但 `line.html` 在一个子目录中。`+r` 标志告诉 `FolderRunner.py` 递归搜索测试。

$ python tools/pyfit/fit/FolderRunner.py +r acceptance/requirements**➥**

acceptance/reports

Result print level in effect. Files: 'e' Summaries: 'f'

Processing Directory: geometry

0 right, 0 wrong, 0 ignored, 1 exceptions line.html

Total this Directory: 0 right, 0 wrong, 0 ignored, 1 exceptions

Total tests Processed: 0 right, 0 wrong, 0 ignored, 1 exceptions

这好多了。它找到了测试——然而，它应该显示 `1 right, 0 wrong, 0 ignored, 0 exceptions`。显然这里有问题，所以你需要查看结果。测试在 `acceptance/requirements/geometry/line.html` 中，因此结果在 `acceptance/reports/geometry/line.html` 中。

$ cat acceptance/reports/geometry/line.html

...

<tr><td colspan="4" class="fit_error">geometry.line.CheckCoordinates**➥**

<hr> **The module 'geometry.line' was not found.**</td></tr>

...

前面报告中相关的消息以粗体显示。没有找到模块 `geometry.line`，因为目录 `acceptance/fixtures` 不在 `PYTHONPATH` 中。这很容易修复：

$ export PYTHONPATH=acceptance/fixtures

$ python tools/pyfit/fit/FolderRunner.py +r acceptance/requirements**➥**

acceptance/reports

Result print level in effect. Files: 'e' Summaries: 'f'

Total tests Processed: 1 right, 0 wrong, 0 ignored, 0 exceptions

这正是你想要的。测试已运行并生成了结果。

使其更简单

你将频繁运行 PyFit。记住所有这些值很麻烦，而且你肯定不想一遍又一遍地输入它们，因此你应该创建一个脚本来为你完成这项工作。

该工具必须放在某个地方，而你还没有用于通用工具脚本的位置。你可以将它们放在 `tools` 的子目录中：

$ mkdir tools/bin

该脚本名为 `tools/bin/accept.py`。第一个版本如清单 11-1 所示。

**清单 11-1.** *验收测试脚本的初版*

#!/usr/local/bin/python

from subprocess import Popen

import sys

cmd = "%(python)s %(fitrunner)s +r %(requirements)s %(reports)s"

expansions = dict(python=sys.executable,

fitrunner='./tools/pyfit/fit/FolderRunner.py',

requirements='./acceptance/requirements',

reports='./acceptance/reports')

env = dict(PYTHONPATH='acceptance/fixtures')

proc = Popen(cmd % expansions, shell=True, env=env)

proc.wait()

在 UNIX 系统上，你必须使脚本可执行才能运行它：

$ chmod a+x tools/bin/accept.py

在验证它是否做了正确的事情之前，你需要从 shell 的环境中移除 `PYTHONPATH`：

$ unset PYTHONPATH

此时，手动运行 `FolderRunner.py` 再次导致异常：

$ python tools/pyfit/fit/FolderRunner.py +r acceptance/requirements**➥**

acceptance/reports

Result print level in effect. Files: 'e' Summaries: 'f'

Processing Directory: geometry

0 right, 0 wrong, 0 ignored, 1 exceptions line.html

Total this Directory: 0 right, 0 wrong, 0 ignored, 1 exceptions

Total tests Processed: 0 right, 0 wrong, 0 ignored, 1 exceptions

然而，运行脚本是有效的：

$ tools/bin/accept.py

Result print level in effect. Files: 'e' Summaries: 'f'

Total tests Processed: 1 right, 0 wrong, 0 ignored, 0 exceptions

不过，仍然有一个问题。该脚本只能从项目的根目录运行：

$ cd tools

$ bin/accept.py

/Library/Frameworks/Python.framework/Versions/2.5/Resources/Python.app/Contents/**➥**

MacOS/Python: can't open file './tools/pyfit/fit/FolderRunner.py':**➥**

[Errno 2] No such file or directory

所有路径都是相对的，这很好。这意味着无论项目放在文件系统的哪个位置，工具都能工作。然而，不好的是，该脚本只能从项目的根目录运行。你可以要求人们从那里运行它，但这很不方便——人们会忘记这样的规则，因此这不是一个特别健壮的解决方案。

你可以从一个环境变量中提取根目录，并要求人们设置它，但这会给在多个分支上工作的人带来问题。为了在它们之间切换，他们必须重新配置他们的环境。

一个更健壮的解决方案是从路径中确定目录。修改后的程序如清单 11-2 所示。

**清单 11-2.** *脚本 accept.py 现在可以从项目内的任何目录运行*

#!/usr/local/bin/python

**import os**

from subprocess import Popen

import sys

**def bin_dir():**

**return os.path.dirname(os.path.abspath(__file__))**

**def find_dev_root(d):**

**setup_py = os.path.join(d, 'setup.py')**

**if os.path.exists(setup_py):**

**return d**

**parent = os.path.dirname(d)**

**if parent == d:**

**return None**

**return find_dev_root(parent)**

**dev_root = find_dev_root(bin_dir())**

**if dev_root is None:**

**msg = "Could not find development environment root"**

**print >> sys.stderr, msg**

**sys.exit(1)**

**os.chdir(dev_root)**

cmd = "%(python)s %(fitrunner)s +r %(requirements)s %(reports)s"

expansions = dict(python=sys.executable,

fitrunner='./tools/pyfit/fit/FolderRunner.py',

requirements='./acceptance/requirements',

reports='./acceptance/reports')

env = dict(PYTHONPATH='tools/pyfit/fit:acceptance/fixtures')

proc = Popen(cmd % expansions, shell=True, env=env)

proc.wait()

项目的根是包含 `setup.py` 的 `tools/bin` 目录的祖先。函数 `bin_dir()` 和 `find_dev_root(directory)` 执行此搜索。这个解决方案有点冗长，但可以反复使用。当你需要重用它时，你应该将它移动到一个与你的开发环境一起安装的公共模块中。

该脚本现在可以从任何地方运行：

$ cd /tmp

$ /Users/jeff/Documents/ws/rsreader/tools/bin/accept.py

Result print level in effect. Files: 'e' Summaries: 'f'

Total tests Processed: 1 right, 0 wrong, 0 ignored, 0 exceptions

除了学习一个通用技术之外，你还使得从 Buildbot 运行的工作变得更加容易。

**将 FIT 集成到 Buildbot**

在一个拥有无限计算资源的世界里，只会存在一种构建。该构建将执行程序的完整测试套件。它将运行每个单元测试、验收测试、功能测试和性能测试。然而，在现实世界中，很少有足够的资源来做到这一点。

大型成熟项目通常拥有完整的测试套件，运行需要数小时甚至数天。许多测试贪婪地消耗资源。出于显而易见的原因，性能测试是十足的贪吃者。针对嵌入式系统或设备驱动程序等产品的功能测试可能需要专门的硬件。

虽然单元测试套件的大小大致与代码库的大小成正比，但功能测试套件的大小与代码库的年龄成正比。随着代码老化，功能套件会膨胀。最终，它可能会变得如此庞大，以至于大规模并行化是在合理时间内运行它的唯一解决方案。

功能测试需要在此之前很久就被分离出来，验收测试也是如此。团队需要验收测试的定期进度报告，因此包含它们的构建会按固定间隔生成。

回顾第 5 章，你会记得我们设置了一个构建主控和一个名为 `rsreader-linux` 的构建从机。构建系统为 Python 2.4 和 Python 2.5 生成了构建。每当有更改提交到 Subversion 服务器时，就会触发构建。

你即将添加第二种包含验收测试的构建。这个构建将每天运行几次，即使没有最近的更改也会运行。

你通过在 Buildbot 配置文件 `master.cfg` 中定义以下项目来做到这一点：

*   一个决定*构建器*何时运行的*调度*
*   一个构建*工厂*，用于构造构建
*   构建执行的*构建步骤*
*   一个将构建工厂、从机和工厂联系在一起的*构建器*

在你可以运行构建器之前，你需要在从机上设置基础设施。

**准备从机**

每个构建器在 `/usr/local/buildbot/slave/rsreader` 下需要一个唯一的构建目录。前两个是 `full-py2.4` 和 `full-py2.5`。这将是一个 Python 2.5 构建器，你应该将其命名为 `acceptance-py2.5`。

slave$ cd /usr/local/buildbot/rsreader/slave

slave$ sudo -u build mkdir acceptance-py2.5

构建器需要自己的 Python 安装。你可以从 `full-2.5` 复制它。

slave$ sudo -u build cp -rp full-py2.5/python2.5 acceptance-py2.5/python2.5

现在你可以设置构建器了。

**运行新构建器，运行！**

关于软件有一条古老的格言：让它运行。让它正确运行。让它快速运行。它也适用于配置。现在，你希望专注于让构建器运行。稍后，你可以让它正确运行。这可以防止你将基本的配置错误与你在开发新构建器时犯的错误混为一谈，因此你应该像配置现有构建一样配置这个构建。它们由 `/usr/local/buildbot/master/rsreader/master.cfg` 定义如下：

b1 = {'name': "buildbot-full-py2.5",

'slavename': "rsreader-linux",

'builddir': "full-py2.5",

'factory': pythonBuilder('2.5'),

}

b2 = {'name': "buildbot-full-py2.4",

'slavename': "rsreader-linux",

'builddir': "full-py2.4",

'factory': pythonBuilder('2.4'),

}

c['builders'] = [b1, b2,]

添加新定义后，你得到：

...

b2 = {'name': "buildbot-full-py2.4",

'slavename': "rsreader-linux",

'builddir': "full-py2.4",

'factory': pythonBuilder('2.4'),

}

**b3 = {'name': "buildbot-acceptance-py2.5",**

**'slavename': "rsreader-linux",**

**'builddir': "acceptance-py2.5",**

**'factory': pythonBuilder('2.5'),**

**}**

c['builders'] = [b1, b2, **b3**]

完成此操作后，你应该重新加载 Buildbot 配置，看看是否引入了任何错误：

master$ buildbot reconfig /usr/local/buildbot/master/rsreader

sending SIGHUP to process 52711

2008-05-05 15:59:56-0700 [-] loading configuration from /usr/local/buildbot/master 2008-05-05 15:59:56-0700 [-] updating builder buildbot-full-py2.4: factory changed

...

Reconfiguration appears to have completed successfully.

重新配置成功了，因此你可以安全地继续。新的构建器必须被调度。以下是包含新调度器定义的 `master.cfg` 部分：

####### SCHEDULERS

from buildbot.scheduler import Nightly, Scheduler

c['schedulers'] = []

c['schedulers'].append(Scheduler(name="rsreader under python 2.5", branch=None,

treeStableTimer=60,

builderNames=["buildbot-full-py2.5"]))

c['schedulers'].append(Scheduler(name="rsreader under python 2.4", branch=None,

treeStableTimer=60,

builderNames=["buildbot-full-py2.4"]))

**c['schedulers'].append(Scheduler(name="Acceptance tests under python 2.5",** **branch=None,**

**treeStableTimer=60,**

**builderNames=["buildbot-acceptance-py2.5"]))**

此时，你应该重新配置主控。快速查看瀑布显示（图 11-6）显示构建器已在线。

**图 11-6.** *新构建器已启动。*

你发送一个通知来验证构建器是否实际工作：

master$ buildbot sendchange --master buildmaster:4484 -u jeff -n 30 setup.py change sent successfully

你可以在瀑布显示上观察构建过程。

图 11-7 显示了在我的系统上完成的构建。你应该看到类似的内容。现在你知道构建器可以运行了，你必须让它正确运行。运行验收测试需要创建一个新的构建器工厂。

**图 11-7.** *新构建器正在构建。*

当前的构建器工厂完成了你所需的大部分工作。你可以轻松地利用它。新的构建器将调用旧的构建器，然后添加自己的步骤。

def pythonBuilder(version):

python = python_(version)

nosetests = nosetests_(version)

site_bin = site_bin_(version)

site_pkgs = site_pkgs_(version)

f = factory.BuildFactory()

...

f.addStep(ShellCommand,

command=[python, "./setup.py", "test"],

description="Running unit tests",

descriptionDone="Unit tests run")

return f

**def pythonAcceptanceBuilder(version):**

**f = pythonBuilder(version)**

**f.addStep(ShellCommand,**

**command=[python_(version, "./tools/bin/accept.py"],**

**description="Running acceptance tests",**

**descriptionDone="Acceptance have been run")**

**return f**

你应该重新加载主控以确保没有犯任何错误。新的构建器定义仍然引用旧的构建器工厂，因此你进行以下更改以接入新的构建器：

b3 = {'name': "buildbot-acceptance-py2.5",

'slavename': "rsreader-linux",

'builddir': "acceptance-py2.5",

**'factory': pythonAcceptanceBuilder('2.5'),**

}

现在你应该再次重新加载主控并验证没有出错。验证通过后，你应该再次触发构建：

master$ buildbot sendchange --master buildmaster:4484 -u jeff -n 30 setup.py change sent successfully

当构建完成时，你将看到新的步骤，如图 11-8 所示。

**图 11-8.** *PyFit 已运行。*

构建步骤的输出显示构建已成功运行，但报告不可用。

**使报告可用**

当 PyFit 步骤完成时，结果会留在 `acceptance/reports` 中。它们是 HTML 文档，因此你可以通过将它们复制到 Web 服务器的文档树中来发布它们。由于你不可避免地会有多个构建从机，因此你需要集中报告。幸运的是，使用 Buildbot 很容易做到这一点。它可以将文件从从机复制到主控，并且你可以使用主控的内部 Web 服务器来呈现报告。

你会希望随着时间的推移跟踪项目的进度，因此你会希望同时发布所有验收报告。将它们复制到主控上的固定位置是行不通的。如果你这样做，最新的报告将覆盖以前的报告，因此你需要将每个报告复制到不同的位置。

Python 版本和 Subversion 修订版的组合是一个有用的标识符。它们实际上应该是唯一的。你将结果复制到

public_html/rsreader/acceptance/%(subversion_revision)s-py%(python_version)s/reports Buildbot 通过构建参数提供与构建相关的信息，例如分支和修订版。文档会让你相信该功能是完整的，但事实并非如此。设置和读取构建属性的机制已经存在，但设置它们的最后部分缺失了。在此过程中，你将不得不自己提供一些这样的机制。

发布过程有以下步骤：

*   从机打包报告。
*   主控从从机复制报告。
*   主控解包并将报告移动到 Web 服务器。

每一步都对应一个构建步骤。

打包报告

构建工具 `accept.py` 将报告放入 `acceptance/reports`。这些文件需要被压缩成一个归档文件，以便下一步可以复制它们。目前，只需要复制这个目录，但将来很可能会改变。直接发出 shell 命令很诱人，而且这也会有效。然而，要做到这一点，Buildbot 必须理解构建的结构。

使用正式接口允许开发人员重构构建，而无需修改构建服务器。当你发现自己调整构建系统来操作构建的内部结构时，应该亮起红灯。相反，你应该通过将细节放在构建本身内部来解决这个问题；这通常涉及创建某种工具。

你即将创建一个名为 `package_reports.py` 的工具。像 `access.py` 一样，它位于 `rsreader/tools/bin`。代码如下：

#!/usr/local/bin/python

import os

from subprocess import Popen

import sys

if len(sys.argv) != 2:

msg = """Usage: %s ZIPFILE

This must be run from the project's root.

"""

print >> sys.stderr, msg % sys.argv[0]

sys.exit(0)

filename = sys.argv[1]

reports = os.path.join("acceptance", "reports")

proc = Popen(['zip', '-r', filename, reports])

proc.wait()

目前它只是将目录 `acceptance/reports` 压缩到文件 `reports.zip` 中，但这仍然对构建脚本隐藏了布局。它接受 ZIP 文件的名称作为其唯一参数，并从从机的构建器目录运行。你应该检入此文件。

构建步骤很简单：

**def reportsFile():**

**return "reports.zip"**

def pythonAcceptanceBuilder(version):

f.addStep(ShellCommand,

haltOnFailure=True,

command=[python_(version), "./tools/bin/accept.py"],

description="Running acceptance tests",

descriptionDone="Acceptance tests complete")

**f.addStep(ShellCommand,**

**haltOnFailure=True,**

**command=[python_(version),**

**"./tools/bin/package_reports.py",**

**reportsFile()],**

**description="Packaging build reports",**

**descriptionDone="Build reports packaged")**

做出此更改后，你应该强制进行一次构建，它应该会成功。

检索报告

Buildbot 安装将同时拥有 Python 2.4 和 2.5 的验收测试。这些构建将同时运行，因此你需要将检索到的 ZIP 文件分开。如果不这样做，它们可能会相互覆盖。

一个简单的方法是为每个构建器创建一个上传目录。你将把这些目录命名为 `uploaded-pyVersion`。版本对应于 Python 版本（例如，2.5）。这些目录必须在复制发生之前创建。

`FileUpload` 构建步骤复制文件。你提供从机上的源文件名和主控上的目标文件名。这些可以是绝对路径或相对路径。在从机上，它们是相对于构建目录的；在主控上，它们是相对于服务器根目录的。

def reportsFile():

return "reports.zip"

**def makeUploadDirectory(version):**

**uploads = uploadDirectory(version)**

**if not os.path.exists(uploads):**

**os.mkdir(uploads, 0750)**

**def reportsFileLocal(version):**

**return os.path.join(uploadDirectory(version), reportsFile())**

**def uploadDirectory(version):**

**return "uploaded-py%s" % version**

def pythonAcceptanceBuilder(version):

f.addStep(ShellCommand,

haltOnFailure=True,

command=[python_(version), "./tools/bin/accept.py"],

description="Running acceptance tests",

descriptionDone="Acceptance tests complete")

f.addStep(ShellCommand,

haltOnFailure=True,

command=[python_(version),

"./tools/bin/package_reports.py",

reportsFile()],

description="Packaging build reports",

descriptionDone="Build reports packaged")

**f.addStep(FileUpload,**

**haltOnFailure=True,**

**slavesrc=reportsFile(),**

**masterdest=reportsFileLocal(version))**

一旦你做出了这些更改，你应该重启主控并触发一次构建。一旦构建成功，你就可以发布报告了。

发布报告

你可能会认为将 ZIP 文件解包到一个目录是一项简单的工作。不幸的是，你错了。你试图运行的命令是

unzip -qq -o -d %(destination)s %(zipfile)s

`-qq` 选项静默所有输出，`-o` 选项覆盖现有文件而不提示。ZIP 文件将被解包到由 `-d` 选项指定的目录中，该选项也会创建任何缺失的目录。

目标位置包含修订号


