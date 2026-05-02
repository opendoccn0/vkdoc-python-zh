# over self.write
sys.excepthook(type, value, tb)
```

在此代码片段中，`sys.exc_info()` 用于检索有关当前异常的信息。其用法如下：

*   `type, value, tb = sys.exc_info()`

    这行代码调用 `sys.exc_info()` 并将其返回值解包到三个变量中：
    *   `type`: 异常类型

    *   `value`: 异常实例

    *   `tb`: 跟踪对象

*   使用此信息专门处理 `SyntaxErrors`，如果需要，修改文件名。

*   最后，使用异常信息格式化和显示错误：

    使用 `sys.exc_info()` 允许 `InteractiveInterpreter` 访问和操作异常信息，而不会干扰正常的异常处理过程。



### sys.excepthook

当抛出并未被捕获的除 `SystemExit` 之外的异常时，解释器会调用 `sys.excepthook` 并传入三个参数：异常类、异常实例和跟踪对象。默认的 `excepthook` 函数会将给定的跟踪信息和异常打印到 `sys.stderr`。

它的签名如下：

```
sys.excepthook(type, value, traceback)
```

它作为一个全局异常处理器，为开发者提供了一个在程序终止之前拦截和处理未处理异常的机制。此函数允许在发生异常时进行自定义的错误报告、记录或尝试恢复。

以下是从 *Ruff* 定义的定制 `excepthook` 的片段：

```
