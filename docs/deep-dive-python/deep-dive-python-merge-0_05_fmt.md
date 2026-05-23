# 5. 异常处理

在前一章中，我们探讨了 Python 的日志模块，并了解了如何记录有用的运行时信息以帮助监控和调试我们的应用程序。

现在，我们将注意力转向构建可靠软件的另一个关键方面：处理异常。在 Python 编程中，异常和回溯是基本概念，使我们能够优雅地处理错误并有效地调试代码。异常是中断程序正常流程的事件，通常由无效操作或意外条件引起。当发生异常时，Python 会生成回溯——一个详细报告，显示调用堆栈和错误被抛出的确切行。

在本章中，我们将学习如何引发、捕获和处理异常，如何工作回溯，以及如何使用它们来定位和修复错误。理解这些概念将帮助我们编写更健壮和容错性更强的代码。

## Python 中的异常

异常是中断程序正常执行流程的事件。当程序遇到错误或无法处理的意外条件时，就会发生异常。在 Python 中，异常是管理错误和其他异常事件的有效机制。通过提供处理错误而不是让程序因错误而崩溃的方法，它们允许我们编写健壮和容错性强的代码。

### 内置异常

Python 包含了各种内置异常来处理不同的错误情况。

以下是一些常见的内置异常：

*   `TypeError`：当操作或函数应用于不适当的类型对象时引发。
*   `ValueError`：当操作或函数接收正确类型的参数但值不适当时引发。
*   `NameError`：当找不到局部或全局名称时引发。
*   `IndexError`：当序列索引超出范围时引发。
*   `KeyError`：当映射键找不到时引发。
*   `ZeroDivisionError`：当除法或取模操作的第二个参数为零时引发。
*   `FileNotFoundError`：当请求文件或目录但找不到时引发。

## 回溯

回溯是一个报告，提供了关于导致程序中错误的事件序列的信息。当发生异常时，Python 会生成回溯，以帮助开发者了解错误发生的位置和原因。回溯包括有关调用堆栈的详细信息，显示在错误发生之前执行的代码行。这些信息对于调试和修复代码中的问题非常有价值。

以下代码片段创建了一个 `ZeroDivisionError`：

```python
def divide(a, b):
    return a / b

def main():
    result = divide(10, 0)
    print(result)

main()
```

运行上述代码会导致类似于以下回溯输出的回溯：

```
Traceback (most recent call last):
File "...\traceback_example.py", line 8, in 
    main()
File "...\traceback_example.py", line 5, in main
    result = divide(10, 0)
^^^^^^^^^^^^^
File "...\traceback_example.py", line 2, in divide
    return a / b
~~^~~
ZeroDivisionError: 除以零
```

回溯显示了导致错误的功能调用序列，使我们更容易识别和修复问题。

## 异常基类和异常层次结构

### 基类 `BaseException` 和 `Exception`

#### 基类 `BaseException`

`BaseException` 是 Python 中所有内置异常的根类。它是异常层次结构中的顶级父类。Python 中的所有异常都必须是派生自 `BaseException` 的类的实例。

*   `BaseException` 有几个可以接受的参数：
    *   `args`：传递给异常构造函数的参数元组。
    *   `with_traceback(tb)`：设置异常的新回溯的方法。

*   系统退出的异常，如 `SystemExit`、`KeyboardInterrupt` 和 `GeneratorExit`，是 `BaseException` 的直接子类。

#### 类 `Exception`

`Exception` 是 `BaseException` 的直接子类。所有内置的非系统退出的异常都从这个类派生。

以下是一些关于 `Exception` 类及其使用的要点：

1.  所有用户定义的异常都应该从 `Exception` 类或其子类派生，而不是直接从 `BaseException` 派生。

    *   来自 CPython 文档：

    内置异常类可以派生来自定义异常；程序员被鼓励从 `Exception` 类或其子类派生新异常，而不是从 `BaseException` 派生。

2.  当我们使用 try-except 块来捕获 `Exception` 时，我们将捕获大多数错误和异常，但不是系统退出的异常。

3.  `Exception` 类继承了 `BaseException` 的所有参数和方法。

4.  许多内置异常类，如 `ValueError`、`TypeError` 和 `RuntimeError`，都是 `Exception` 的子类。

### 内置异常层次结构

以下是根据 CPython 文档，截至 Python 3.12 的内置异常的继承层次结构：

```
BaseException
├── BaseExceptionGroup
├── GeneratorExit
├── KeyboardInterrupt
├── SystemExit
└── Exception
    ├── ArithmeticError
    │    ├── FloatingPointError
    │    ├── OverflowError
    │    └── ZeroDivisionError
    ├── AssertionError
    ├── AttributeError
    ├── BufferError
    ├── EOFError
    ├── ExceptionGroup [BaseExceptionGroup]
    ├── ImportError
    │    └── ModuleNotFoundError
    ├── LookupError
    │    ├── IndexError
    │    └── KeyError
    ├── MemoryError
    ├── NameError
    │    └── UnboundLocalError
    ├── OSError
    │    ├── BlockingIOError
    │    ├── ChildProcessError
    │    ├── ConnectionError
    │    │    ├── BrokenPipeError
    │    │    ├── ConnectionAbortedError
    │    │    ├── ConnectionRefusedError
    │    │    └── ConnectionResetError
    │    ├── FileExistsError
    │    ├── FileNotFoundError
    │    ├── InterruptedError
    │    ├── IsADirectoryError
    │    ├── NotADirectoryError
    │    ├── PermissionError
    │    ├── ProcessLookupError
    │    └── TimeoutError
    ├── ReferenceError
    ├── RuntimeError
    │    ├── NotImplementedError
    │    └── RecursionError
    ├── StopAsyncIteration
    ├── StopIteration
    ├── SyntaxError
    │    └── IndentationError
    │         └── TabError
    ├── SystemError
    ├── TypeError
    ├── ValueError
    │    └── UnicodeError
    │         ├── UnicodeDecodeError
    │         ├── UnicodeEncodeError
    │         └── UnicodeTranslateError
    └── Warning
        ├── BytesWarning
        ├── DeprecationWarning
        ├── EncodingWarning
        ├── FutureWarning
        ├── ImportWarning
        ├── PendingDeprecationWarning
        ├── ResourceWarning
        ├── RuntimeWarning
        ├── SyntaxWarning
        ├── UnicodeWarning
        └── UserWarning
```

层次结构的顶部是 `BaseException`，它是所有异常的根类。直接位于 `BaseException` 之下的是关键的系统相关异常，如 `SystemExit`、`KeyboardInterrupt` 和 `GeneratorExit`，以及 `BaseExceptionGroup`，它用于分组异常（在 Python 3.12 中引入）。`Exception` 类，作为 `BaseException` 的子类，是大多数用户定义和内置异常的基类。它分支到各种特定异常类，例如 `ArithmeticError` 用于数值问题，`LookupError` 用于索引问题，以及 `OSError` 用于操作系统相关错误。这些类别进一步细分为更具体的异常，例如 `ZeroDivisionError` 位于 `ArithmeticError` 之下，以及 `FileNotFoundError` 位于 `OSError` 之下，允许更精确的错误处理。

# 处理异常：`try` 块

Python 中的 `try` 块是用于异常处理的基本结构。它允许我们测试一段代码是否存在错误，并优雅地处理它们，而不会导致程序崩溃。当 `try` 块内部发生异常时，控制权会立即转移到相应的 `except` 块，在那里可以管理错误。`try` 块还可以与 `else` 和 `finally` 块配合使用，以执行在未发生异常时应运行的代码或执行清理操作。

## 使用 `try` 块的关键点

在使用 `try` 块处理异常时，以下是一些需要考虑的关键点：

1.  **多个 `except` 块**
    Python 允许在单个 `try` 块之后使用多个 `except` 块。解释器会按顺序检查这些块，直到找到匹配的异常类型。

2.  **异常继承**
    `except` 块不仅可以处理指定的异常，还可以处理其子异常。因此，`except Exception` 会捕获几乎所有异常（除了继承自 `BaseException` 的系统退出异常）。

3.  **异常重新抛出**
    在 `except` 块内部，我们可以使用不带参数的简单 `raise` 语句重新抛出一个捕获到的异常。这在添加上下文或记录日志并在传播异常之前非常有用。

4.  **捕获 `BaseException`**
    虽然可以捕获 `BaseException` 来处理所有可能的异常，但这种做法通常是不推荐的。它可能会无意中掩盖关键错误，并使调试更加困难。

5.  **捕获 `Exception`**
    在 `try`-`except` 块中使用 `Exception` 作为通配符将处理大多数错误和异常，但不包括系统退出的异常。然而，建议尽可能单独捕获特定的异常类。这种方法最小化了掩盖未知异常的风险，这可能会使调试复杂化并阻碍问题的根本原因的识别。

6.  **自定义异常创建**
    在开发自定义异常时，建议从 `Exception` 或其现有子类中派生。这种做法确保了与 Python 的异常处理系统的正确集成，并保持了与内置异常的一致性。

## `try` 块用法示例

在本节中，我们将探讨 `try` 块的各种用法示例：

1.  **单个 `except` 块**
    此配置用于捕获特定类型的异常。如果异常与指定的类型匹配，则执行 `except` 块内的代码。该块中发生的其他异常仍然未处理，并将被抛出。

    ```python
    # 文件：llama-index-core/llama_index/core/utils.py
    class GlobalsHelper:
        @property
        def stopwords(self) -> List[str]:
            """获取停用词。"""
            if self._stopwords is None:
                try:
                    import nltk
                    from nltk.corpus import stopwords
                except ImportError:
                    raise ImportError(
                        "`nltk` 包未找到，请运行 `pip install nltk`"
                    )
                try:
                    nltk.data.find("corpora/stopwords", paths=[self._nltk_data_dir])
                except LookupError:
                    nltk.download("stopwords", download_dir=self._nltk_data_dir)
                self._stopwords = stopwords.words("english")
            return self._stopwords
    ```

    上面的代码片段来自 *llamaindex*，包含两个 `try` 块，每个都只有一个 `except`。在第一种情况下，该语句通过引发自定义异常消息来处理 `ImportError`。在块内执行代码时遇到的任何其他异常仍然未处理。

2.  **多个 `except` 块**
    可以使用多个 `except` 块来分别处理不同类型的异常。每个 `except` 块指定不同的异常类型，允许根据引发的异常进行自定义处理。

    ```python
    # 文件：celery/worker/worker.py
    class WorkController:
        def start(self):
            try:
                self.blueprint.start(self)
            except WorkerTerminate:
                self.terminate()
            except Exception as exc:
                logger.critical("不可恢复的错误：%r", exc, exc_info=True)
                self.stop(exitcode=EX_FAILURE)
            except SystemExit as exc:
                self.stop(exitcode=exc.code)
            except KeyboardInterrupt:
                self.stop(exitcode=EX_FAILURE)
    ```

    上面的代码片段来自 *Celery*，根据遇到的异常类型执行适当的操作。

3.  **`except` 块与异常元组**
    单个 `except` 块可以匹配多个异常类型，当这些类型被指定为元组时。这可以在需要以类似方式处理一组异常时使用。

    ```python
    # 文件：src/transformers/trainer.py
    class Trainer:
        ...
        def num_examples(self, dataloader: DataLoader) -> int:
            """
            辅助函数，通过访问其数据集来获取 `~torch.utils.data.DataLoader` 中的样本数量。当
            dataloader.dataset 不存在或没有长度时，尽可能进行估计
            """
            try:
                dataset = dataloader.dataset
                # 对于 IterableDatasetShard 的特殊情况，我们需要深入挖掘
                if isinstance(dataset, IterableDatasetShard):
                    return len(dataloader.dataset.dataset)
                return len(dataloader.dataset)
            except (
                NameError,
                AttributeError,
                TypeError,
            ):  # 没有数据集或长度，通过 dataloader 的长度进行估计
                return len(dataloader) * self.args.per_device_train_batch_size
    ```

    上面的代码片段来自 *transformers*，将多个预期的错误分组并处理在单个 `except` 块内部。

4.  **`else` 块**
    `else` 块是可选的，并跟在 `except` 块之后。只有在 `try` 块中没有引发异常时才会执行它。这对于仅在 `try` 块成功时运行的代码非常有用。

    ```python
    # 文件：src/sentry/utils/safe.py
    def safe_execute(func: Callable[P, R], *args: P.args, **kwargs: P.kwargs) -> R | None:
        try:
            result = func(*args, **kwargs)
        except Exception as e:
            if hasattr(func, "im_class"):
                cls = func.im_class
            else:
                cls = func.__class__
            func_name = getattr(func, "__name__", str(func))
            cls_name = cls.__name__
            logger = logging.getLogger(f"sentry.safe.{cls_name.lower()}")
            logger.exception("%s.process_error", func_name, extra={"exception": e})
            return None
        else:
            return result
    ```

    上面的代码片段来自 *sentry*，用于安全地执行一个函数，确保它不会引发任何异常。在这里使用 `else` 块来返回函数调用的实际返回值，以防在调用过程中没有发生任何异常。

5.  **`finally` 块**
    `finally` 块也是可选的，并且无论是否引发异常都会执行。它通常用于执行清理操作，例如关闭文件或释放资源。

    ```python
    # 文件：epr.py
    def open_media(scr, epub, src):
        sfx = os.path.splitext(src)[1]
        fd, path = tempfile.mkstemp(suffix=sfx)
        try:
            with os.fdopen(fd, "wb") as tmp:
                tmp.write(epub.file.read(src))
            # run(VWR +" "+ path, shell=True)
            subprocess.call(
                VWR + [path],
                # shell=True,
                stdout=subprocess.DEVNULL,
                stderr=subprocess.DEVNULL
            )
            k = scr.getch()
        finally:
            os.remove(path)
        return k
    ```

    在上面的示例中，`finally` 块用于在执行期间无论是否发生异常都删除由父函数创建的临时文件。

# 异常链式调用

在 Python 中，当在处理另一个异常时发生异常，可能会导致异常链式调用。

当在处理另一个异常的同时抛出新的异常时，新异常的 `__context__` 属性会自动设置为被处理的异常。这种隐式的异常上下文可以通过使用 `from` 与 `raise` 语句结合使用来补充显式原因，例如 `raise new_exc from original_exc`。

`from` 后的表达式必须是异常或 `None`。

异常对象的 `cause`、`context` 和 `suppress_context` 属性提供了有关异常之间关系的额外信息，这对于调试和理解错误流程非常有用。

## `__cause__`、`__context__` 和 `__suppress_context__` 属性

### `__cause__`

异常对象上的 `__cause__` 属性用于显式异常链式调用。当我们使用 `raise … from …` 语法在 `except` 块中抛出新的异常时，它会设置。

```python
try:
    1 / 0
except ZeroDivisionError as e:
    raise ValueError("Can't divide by zero!") from e
```

执行上述代码片段将给出以下跟踪输出：

```
Traceback (most recent call last):
  File "...cause.py", line 2, in <module>
    1 / 0
    ~^~~
ZeroDivisionError: division by zero

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "...cause.py", line 4, in <module>
    raise ValueError("Can't divide by zero!") from e
ValueError: Can't divide by zero!
```

在这种情况下，`ValueError` 对象的 `__cause__` 将指向原始的 `ZeroDivisionError`。

### `__context__`

**上下文**属性用于隐式异常链式调用。当 Python 在处理另一个异常时抛出新的异常时，它会自动设置。

```python
try:
    try:
        1 / 0
    except ZeroDivisionError:
        int('not a number')
except ValueError as e:
    print(f"Caught: {e}")
    print(f"Context: {e.__context__}")
    raise
```

该代码片段将产生类似于以下跟踪输出的跟踪：

```
Caught: invalid literal for int() with base 10: 'not a number'
Context: division by zero
Traceback (most recent call last):
  File "...context.py", line 3, in <module>
    1 / 0
    ~^~~
ZeroDivisionError: division by zero

During handling of the above exception, another exception was raised:

Traceback (most recent call last):
  File "...context.py", line 5, in <module>
    int('not a number')
ValueError: invalid literal for int() with base 10: 'not a number'
```

在这里，`ValueError` 对象（`e`）的 `__context__` 指向当 `ValueError` 发生时正在处理的 `ZeroDivisionError`。

### `__suppress_context__`

异常对象的 `__suppress_context__` 属性是一个布尔值，用于控制是否显示异常上下文。设置 `__cause__` 会隐式地将 `__suppress_context__` 属性设置为 `True`。

```python
try:
    1 / 0
except ZeroDivisionError:
    try:
        raise ValueError("A custom error message") from None
    except ValueError as e:
        print(f"Suppress context: {e.__suppress_context__}")
        raise
```

该代码将产生以下跟踪输出：

```
Suppress context: True
Traceback (most recent call last):
  File "...suppress_context.py", line 5, in <module>
    raise ValueError("A custom error message") from None
ValueError: A custom error message
```

在这个例子中，`__suppress_context__` 是 `True`，因此原始的 `ZeroDivisionError` 上下文不会在跟踪输出中显示。

## 从异常中抛出

以下是从 *homeassistant* 库中摘取的代码片段，展示了提供显式异常上下文的示例：

```python
# 文件：homeassistant/helpers/http.py
class HomeAssistantView:
    """所有视图的基础视图。"""
    url: str | None = None
    extra_urls: list[str] = []

    # 继承自此类视图可以覆盖此属性
    requires_auth = True
    cors_allowed = False

    @staticmethod
    def json(
        result: Any,
        status_code: HTTPStatus | int = HTTPStatus.OK,
        headers: LooseHeaders | None = None,
    ) -> web.Response:
        """返回 JSON 响应。"""
        try:
            msg = json_bytes(result)
        except JSON_ENCODE_EXCEPTIONS as err:
            _LOGGER.error(
                "无法序列化为 JSON。在 %s 找到无效数据",
                format_unserializable_data(
                    find_paths_unserializable_data(result, dump=json_dumps)
                ),
            )
            raise HTTPInternalServerError from err  # (1)
        response = web.Response(
            body=msg,
            content_type=CONTENT_TYPE_JSON,
            status=int(status_code),
            headers=headers,
            zlib_executor_size=32768,
        )
        ...
```

此代码片段演示了在 Python 网络应用程序上下文中处理异常和重新抛出异常。`raise from` 语句标记为（1）。

代码尝试将结果序列化为 JSON。如果由于 JSON 编码异常而失败，它将记录有关不可序列化数据的详细信息。然后，它不是让原始异常传播，而是使用 `raise from` 语句抛出一个新的 `HTTPInternalServerError` 异常。`raise from` 语法显式地将新异常链接到原始异常，保留了错误的完整上下文。这种方法允许应用程序将低级序列化错误转换为更合适的 HTTP 级错误，同时保留原始错误信息以供调试。

### 从 None 抛出

以下是从 `edgedb` 的 Cython 定义中摘取的认证函数的代码片段，并说明了 `raise ... from None` 的用法：

```python
# 文件：edgedb/edb/server/protocol/auth_helpers.pyx
cdef auth_jwt(tenant, prefixed_token: str, user: str, dbname: str):
...
try:
    token = jwt.JWT(
        key=skey,
        algs=["RS256", "ES256"],
        jwt=encoded_token,
    )
except jwt.JWException as e:
    logger.debug('authentication failure', exc_info=True)
    raise errors.AuthenticationError(
        f'authentication failed: {e.args[0]}'
    ) from None
except Exception as e:
    logger.debug('authentication failure', exc_info=True)
    raise errors.AuthenticationError(
        f'authentication failed: cannot decode JWT'
    ) from None
try:
    claims = json.loads(token.claims)
except Exception as e:
    raise errors.AuthenticationError(
        f'authentication failed: malformed claims section in JWT'
    ) from None
```

代码尝试解码和验证 JWT。如果发生特定的 JWT 相关异常，或者在处理令牌期间发生任何其他异常，它将记录错误并使用自定义消息抛出一个新的 `AuthenticationError`。使用 `raise from None` 语法抛出这些新异常。

`raise from None` 显式地断开异常链，抑制原始异常的跟踪输出。这种方法用于抽象出认证失败的低级细节，向调用者呈现一个高级认证错误。

相同的模式在解析 JWT 声明时重复，确保在此过程中出现的任何问题也会导致通用的 `AuthenticationError`，而不暴露底层异常细节。

## 线程和进程中的异常

在多线程和多进程的 Python 应用程序中，异常处理变得更加复杂。本节探讨了线程和进程中的异常处理细微差别，强调了与单线程执行的关键区别。

### 线程中的异常

在 Python 中使用线程时，需要注意，除了主线程之外的其他线程中抛出的异常与主执行上下文中的异常表现不同。默认情况下，这些异常不会传播到主线程。相反，当次要线程中发生未处理的异常时，Python 会将错误记录到 stderr，并允许线程静默退出。如果不妥善管理，这种行为可能会导致微妙的错误，因为主程序可能会继续执行，而不知道其线程中发生的失败。

```python
from threading import Thread
def thread_function():
    raise Exception("Error occurred")
t = Thread(target=thread_function)
t.start()
t.join()
print("Script completed successfully")
```

尽管 `thread_function` 抛出了异常，但它不会中断主线程。程序将打印消息“Script completed successfully”并正常结束。

### 在 ThreadPoolExecutor 中处理异常

为了在多线程环境中进行更受控的异常处理，可以使用 `ThreadPoolExecutor` 类。当使用 `ThreadPoolExecutor` 时，可以通过 `submit()` 方法返回的未来对象来管理异常。通过调用 `future.result()`，我们可以检索线程执行的输出结果或重新抛出线程中发生的任何异常。这种方法允许集中式错误处理，并提供了一种从工作线程将异常传播回主执行上下文的方法。

以下代码片段展示了从主线程处理提交到线程池的任务异常的示例：

```python
# 文件：audius-protocol/packages/discovery-provider/src/tasks/index_spl_token.py
def parse_sol_tx_batch(
    db, solana_client_manager, redis, tx_sig_batch_records, retries=10
):
    """
    通过使用 ThreadPoolExecutor 并行调用 parse_sol_play_transaction 解析一批 solana 交易
    """
    ...
    last_tx_in_batch = tx_sig_batch_records[0]
    challenge_bus = index_solana_plays.challenge_event_bus
    # 并行处理每个批次
    with concurrent.futures.ThreadPoolExecutor() as executor:
        parse_sol_tx_futures = {
            executor.submit(
                parse_sol_play_transaction, solana_client_manager, tx_sig, redis
            ): tx_sig
            for tx_sig in tx_sig_batch_records
        }
        try:
            for future in concurrent.futures.as_completed(
                parse_sol_tx_futures, timeout=45
            ):
                result = future.result()
                ...
        except Exception as exc:
            logger.error(
                f"index_solana_plays.py | Error parsing sol play transaction: {exc}"
            )
            # ThreadPoolExecutor 中的 timeout 实际上并不会停止底层线程的执行
            # 为了做到这一点，我们需要实际清除队列，这样我们就可以强制此任务停止执行
            executor._threads.clear()
            concurrent.futures.thread._threads_queues.clear()
            # 如果还有重试次数，递归调用此函数一次
            if retries > 0:
                return parse_sol_tx_batch(
                    db, solana_client_manager, redis, tx_sig_batch_records, retries - 1
                )
            # 如果没有更多重试，重新抛出异常
            raise exc
```

上面的函数 (`parse_sol_tx_batch`) 使用 `ThreadPoolExecutor` 并行处理一批 Solana 交易。代码使用 `concurrent.futures.as_completed()` 迭代完成后的未来对象，超时时间为 45 秒。如果在执行过程中（包括超时）发生任何异常，它将在 `except` 块中被捕获。

当捕获到异常时：

1.  代码记录错误。
2.  清除执行器的线程队列 (`executor._threads.clear()`) 和全局线程队列 (`concurrent.futures.thread._threads_queues.clear()`)。这是一种强制停止所有运行线程的方法，因为正常的超时机制实际上并不会停止线程执行。
3.  如果还有重试次数，它将递归调用此函数一次，重试次数减一。
4.  如果没有更多重试，它将重新抛出异常。

### 多进程和 ProcessPoolExecutor 中的异常

多进程中的异常行为与多线程类似。单个 `Process` 异常不会影响主程序执行。此外，进程池中异常的行为与线程池类似。当使用 `ProcessPoolExecutor` 时，工作进程中的异常将被捕获，可以通过未来对象访问，类似于 `ThreadPoolExecutor`。

## 自定义异常类

在编写我们自己的应用程序或库时，我们可以定义特定的异常类，应用程序开发者（或库用户）可以专门处理这些类。例如，一个 Web 应用程序框架可以针对每个 HTTP 错误代码有特定的异常。

以下是从 `werkzeug` 中展示的一些 HTTP 异常的定义：

```python
# 文件：src/werkzeug/exceptions.py
class HTTPException(Exception):
    """所有 HTTP 异常的基类。这个异常可以作为 WSGI 应用程序来渲染默认错误页面，或者你可以独立捕获它的子类并渲染更友好的错误信息。
    """
    code: int | None = None
    description: str | None = None
    def __init__(
        self,
        description: str | None = None,
        response: Response | None = None,
    ) -> None:
        super().__init__()
        if description is not None:
            self.description = description
        self.response = response
    @property
    def name(self) -> str:
        """状态名称。"""
        from .http import HTTP_STATUS_CODES
        return HTTP_STATUS_CODES.get(self.code, "Unknown Error")  # type: ignore
    def get_body(
        self,
        environ: WSGIEnvironment | None = None,
        scope: dict[str, t.Any] | None = None,
    ) -> str:
        """获取 HTML 体。"""
        return (
            "\n"
            "\n"
            f"{self.code} {escape(self.name)}\n"
            f"{escape(self.name)}\n"
            f"{self.get_description(environ)}\n"
        )
    def get_headers(
        self,
        environ: WSGIEnvironment | None = None,
        scope: dict[str, t.Any] | None = None,
    ) -> list[tuple[str, str]]:
        """获取一个头列表。"""
        return [("Content-Type", "text/html; charset=utf-8")]
    ...
    def __str__(self) -> str:
        code = self.code if self.code is not None else "???"
        return f"{code} {self.name}: {self.description}"
    def __repr__(self) -> str:
        code = self.code if self.code is not None else "???"
        return f""
class Unauthorized(HTTPException):
    """*401* ``Unauthorized``
    如果用户没有权限访问资源，则抛出。
    应使用 ``www_authenticate`` 参数来设置 ``WWW-Authenticate`` 头。
    """
    code = 401
    description = (
        "The server could not verify that you are authorized to access"
        " the URL requested. You either supplied the wrong credentials"
        " (e.g. a bad password), or your browser doesn't understand"
        " how to supply the credentials required."
    )
    def __init__(
        self,
        description: str | None = None,
        response: Response | None = None,
        www_authenticate: None | (WWWAuthenticate | t.Iterable[WWWAuthenticate]) = None,
    ) -> None:
        super().__init__(description, response)
        from .datastructures import WWWAuthenticate
        if isinstance(www_authenticate, WWWAuthenticate):
            www_authenticate = (www_authenticate,)
        self.www_authenticate = www_authenticate
    def get_headers(
        self,
        environ: WSGIEnvironment | None = None,
        scope: dict[str, t.Any] | None = None,
    ) -> list[tuple[str, str]]:
        headers = super().get_headers(environ, scope)
        if self.www_authenticate:
            headers.extend(("WWW-Authenticate", str(x)) for x in self.www_authenticate)
        return headers
class Forbidden(HTTPException):
    """*403* `Forbidden`
    如果用户没有权限访问请求的资源，但已认证，则抛出。
    """
    code = 403
    description = (
        "You don't have the permission to access the requested"
        " resource. It is either read-protected or not readable by the"
        " server."
    )
```

在这里，基类 `HTTPException` 从内置的 `Exception` 类派生，并增加了自定义属性（如 `code` 和 `description`）以及自定义方法（如 `get_headers`）。这些可以在处理这些异常对象时访问异常信息。`HTTPException` 再次被子类化，以创建更具体的错误类，如 `Unauthorized` 和 `Forbidden`。

以下是从 `Flask` 中使用我们上面看到的 `HTTPException` 的片段：

```python
# 文件：src/flask/ctx.py
class RequestContext:
    def match_request(self) -> None:
        """可以被子类覆盖以钩入请求的匹配。
        """
        try:
            result = self.url_adapter.match(return_rule=True)  # type: ignore
            self.request.url_rule, self.request.view_args = result  # type: ignore
        except HTTPException as e:
            self.request.routing_exception = e
```

这个 `match_request` 检查与传入请求匹配的路由。如果在执行此操作时遇到 `HTTPException` 或其子类（如 `Forbidden`），它将被保存到 `self.request` 的 `routing_exception` 属性中，以便稍后处理。

用户定义的异常可以组织成一个类似于我们在标准库中看到的异常层次结构。以这种方式定义时，我们可以使用父异常类来捕获一组相关的子异常。

以下是从 `Celery` 中展示的 Celery 定义的异常层次结构和一些其异常类的代码：

```python
# ...
```

# 文件：celery/exceptions.py

"""Celery 错误类型。

错误层次结构
===============

- :exc:`Exception`
- :exc:`celery.exceptions.CeleryError`
- :exc:`~celery.exceptions.ImproperlyConfigured`
- :exc:`~celery.exceptions.SecurityError`
- :exc:`~celery.exceptions.TaskPredicate`
- :exc:`~celery.exceptions.Ignore`
- :exc:`~celery.exceptions.Reject`
- :exc:`~celery.exceptions.Retry`
- :exc:`~celery.exceptions.TaskError`
- :exc:`~celery.exceptions.QueueNotFound`
- :exc:`~celery.exceptions.IncompleteStream`
- :exc:`~celery.exceptions.NotRegistered`
- :exc:`~celery.exceptions.AlreadyRegistered`
- :exc:`~celery.exceptions.TimeoutError`
- :exc:`~celery.exceptions.MaxRetriesExceededError`
- :exc:`~celery.exceptions.TaskRevokedError`
- :exc:`~celery.exceptions.InvalidTaskError`
- :exc:`~celery.exceptions.ChordError`
- :exc:`~celery.exceptions.BackendError`
- :exc:`~celery.exceptions.BackendGetMetaError`
- :exc:`~celery.exceptions.BackendStoreError`
- :class:`kombu.exceptions.KombuError`
- :exc:`~celery.exceptions.OperationalError`

在发送消息（无论是任务、远程控制命令错误）时发生传输连接错误时引发。

.. note::

此异常不继承自 :exc:`~celery.exceptions.CeleryError`。

- billiard errors (prefork pool)
- :exc:`~celery.exceptions.SoftTimeLimitExceeded`
- :exc:`~celery.exceptions.TimeLimitExceeded`
- :exc:`~celery.exceptions.WorkerLostError`
- :exc:`~celery.exceptions.Terminated`
- :class:`UserWarning`
- :class:`~celery.exceptions.CeleryWarning`
- :class:`~celery.exceptions.AlwaysEagerIgnored`
- :class:`~celery.exceptions.DuplicateNodenameWarning`
- :class:`~celery.exceptions.FixupWarning`
- :class:`~celery.exceptions.NotConfigured`
- :class:`~celery.exceptions.SecurityWarning`
- :exc:`BaseException`
- :exc:`SystemExit`
- :exc:`~celery.exceptions.WorkerTerminate`
- :exc:`~celery.exceptions.WorkerShutdown`
"""

...

class CeleryError(Exception):
    """所有 Celery 错误的基类。”

class TaskPredicate(CeleryError):
    """与任务相关的半谓词的基类。”

class Retry(TaskPredicate):
    """任务稍后重试。”

    #: 可选的消息，描述重试的上下文。
    message = None

    #: 导致重试发生的异常（如果有）。
    exc = None

    #: 重试时间（预计时间），可以是`numbers.Real`或 :class:`~datetime.datetime`。
    when = None

    def __init__(
        self, message=None, exc=None, when=None, is_eager=False, sig=None, **kwargs
    ):
        from kombu.utils.encoding import safe_repr

        self.message = message
        if isinstance(exc, str):
            self.exc, self.excs = None, exc
        else:
            self.exc, self.excs = (
                get_pickleable_exception(exc),
                safe_repr(exc) if exc else None,
            )
        self.when = when
        self.is_eager = is_eager
        self.sig = sig
        super().__init__(self, exc, when, **kwargs)

    def humanize(self):
        if isinstance(self.when, numbers.Number):
            return f"in {self.when}s"
        return f"at {self.when}"

    def __str__(self):
        if self.message:
            return self.message
        if self.excs:
            return f"Retry {self.humanize()}: {self.excs}"
        return f"Retry {self.humanize()}"

    def __reduce__(self):
        return self.__class__, (self.message, self.exc, self.when)

...

定义的异常从基类`CeleryError`开始，该类继承自 Python 的内置`Exception`类。从这里，它分支到各种专门的异常类型，如`TaskPredicate`、`TaskError`和`BackendError`，每种类型代表 Celery 内部可能发生的不同类别的错误。结构还包括一个`Retry`类，这是一种特殊的异常类型，用于指示任务应该重试，并具有指定重试细节（如时间和原因）的附加属性。

## traceback 模块

Python 中的`traceback`模块是处理和操作异常堆栈跟踪的强大工具。当发生异常时，Python 生成一个堆栈跟踪，它提供了在异常被抛出时调用堆栈的详细报告。这些信息对于调试非常有价值，因为它帮助开发者了解导致错误的函数调用序列。

`traceback`模块提供了几个函数来提取、格式化和打印堆栈跟踪，这使得诊断和修复代码中的问题变得更容易。以下是`traceback`模块的一些关键功能和函数的介绍。

### traceback.print_stack

`traceback.print_stack()`是 Python 的`traceback`模块中的一个函数，它将当前调用堆栈打印到指定的文件。这是一个有用的调试工具，可以帮助开发者理解程序的执行流程。此函数允许开发者看到导致当前执行点的函数调用序列。

其签名如下：

```
traceback.print_stack(f=None, limit=None, file=None)
```

它接受以下参数：

*   `f`：从哪个堆栈帧开始（默认是当前帧）
*   `limit`：要打印的最大堆栈帧数（默认是所有帧）
*   `file`：将堆栈跟踪打印到的文件对象（默认是`sys.stderr`）

*   **替代方案**：
    *   `traceback.format_stack`：返回堆栈跟踪作为字符串列表，这对于日志记录或进一步处理很有用
    *   `traceback.extract_stack`：从当前帧提取原始跟踪信息作为`FrameSummary`对象列表，可以根据需要进行格式化或操作

以下是从 CPython 日志代码中的片段，说明了`print_stack()`的用法：

```
# 文件：cpython/Lib/logging/__init__.py

class Logger(Filterer):
    """
    Logger 类的实例代表一个单独的日志通道。
    """

    def findCaller(self, stack_info=False, stacklevel=1):
        """
        找到调用者的堆栈帧，以便我们可以记录源文件名、行号和函数名。
        """
        f = currentframe()
        # 在某些版本的 IronPython 中，如果 IronPython 没有使用-X:Frames 运行，currentframe()返回 None。
        if f is None:
            return "(unknown file)", 0, "(unknown function)", None
        while stacklevel > 0:
            next_f = f.f_back
            if next_f is None:
                # 我们有选择。
                # 如果我们想使用最深的（最底部的）帧：
                break
                # 如果我们想模仿 warnings 模块：
                #return ("sys", 1, "(unknown function)", None)
                # 如果我们想非常严格：
                #raise ValueError("call stack is not deep enough")
            f = next_f
            if not _is_internal_frame(f):
                stacklevel -= 1
        co = f.f_code
        sinfo = None
        if stack_info:
            with io.StringIO() as sio:
                sio.write("Stack (most recent call last):\n")
                traceback.print_stack(f, file=sio)
                sinfo = sio.getvalue()
                if sinfo[-1] == '\n':
                    sinfo = sinfo[:-1]
        return co.co_filename, f.f_lineno, co.co_name, sinfo
```

在这个 Python 日志模块的代码片段中，`traceback.print_stack()`被用于`Logger`类的`findCaller`方法中。这种用法展示了在日志环境中堆栈跟踪的实际应用。以下是它的用法分析：

1.  `findCaller`方法负责识别调用者的信息（文件名、行号、函数名）在堆栈中。
2.  当`stack_info`设置为`True`时，方法提供额外的堆栈跟踪信息。
3.  在一个条件块中，创建了一个`StringIO`对象来捕获堆栈跟踪作为字符串。
4.  调用`traceback.print_stack(f, file=sio)`，它将堆栈跟踪从帧`f`打印到`StringIO`对象`sio`。
5.  结果堆栈跟踪存储在`sinfo`变量中，如果存在，则移除尾随换行符。

这种使用`print_stack()`允许日志系统在需要时包含详细的堆栈信息，而无需直接将其打印到标准输出或错误流。相反，它将堆栈跟踪捕获为字符串，然后可以将其包含在日志消息中或用于进一步处理。

### traceback.print_exc

`traceback.print_exc` 是 Python 的 `traceback` 模块中的一个函数，用于打印由 `except` 块捕获的最最近一次异常的堆栈跟踪。这个函数在调试中非常有用，因为它提供了有关异常的详细信息，包括类型、值和堆栈跟踪。

*   `limit`: 如果 *limit* 是正数，则打印的最大堆栈帧数（默认为所有帧）。否则，打印最后 `abs(limit)` 个条目。
*   `file`: 打印堆栈跟踪的文件类似对象（默认为 `sys.stderr`）。
*   `chain`: 是否打印异常链（默认为 `True`）。

```
traceback.print_exc(limit=None, file=None, chain=True)
```

这个函数是 traceback 模块中 `print_exception` 函数的简写。

下面的代码片段来自 *localstack*，使用了 `print_exc()`：

```
# 文件：localstack-core/localstack/runtime/main.py

def print_runtime_information(in_docker: bool = False):
    # FIXME: 这是从旧 CLI 保留的遗留代码，需要与新的 CLI 和运行时输出协调
    from localstack.utils.container_networking import get_main_container_name
    from localstack.utils.container_utils.container_client import ContainerException
    from localstack.utils.docker_utils import DOCKER_CLIENT

    print()
    print(f"LocalStack 版本：{constants.VERSION}")

    if in_docker:
        try:
            container_name = get_main_container_name()
            print("LocalStack Docker 容器名称：%s" % container_name)
            inspect_result = DOCKER_CLIENT.inspect_container(container_name)
            container_id = inspect_result["Id"]
            print("LocalStack Docker 容器 ID：%s" % container_id[:12])
            image_details = DOCKER_CLIENT.inspect_image(inspect_result["Image"])
            digests = image_details.get("RepoDigests") or ["Unavailable"]
            print("LocalStack Docker 镜像 sha：%s" % digests[0])
        except ContainerException:
            print(
                "LocalStack Docker 容器信息：无法检查 LocalStack Docker 容器。 "
                "这可能是由于 docker socket 没有挂载到容器中。 "
                "没有访问 docker socket，LocalStack 将无法正常工作。请 "
                "参考 LocalStack 文档了解如何正确启动 LocalStack。 ",
                end="",
            )
            if config.DEBUG:
                print("Docker 调试信息：")
                traceback.print_exc()  # <--(1)
            else:
                print(
                    "您可以通过运行 LocalStack 并设置 `DEBUG=1` 来获取更多关于错误的信息。"
                )
```

在这里，`traceback.print_exc()` 在一个条件块中使用，该块检查是否启用了调试（`if config.DEBUG:`）。

1.  当尝试检查 Docker 容器时发生异常（由 `except ContainerException:` 块捕获），并且启用了调试，`print_exc()` 被调用以提供详细的错误信息。
2.  默认情况下，`print_exc()` 打印最近异常的完整堆栈跟踪，包括
    *   异常类型
    *   异常消息
    *   导致异常的函数调用序列
    在这种情况下，它没有使用参数，这意味着它将打印整个堆栈跟踪。
3.  在这里使用 `print_exc()` 为开发者提供了有关 Docker 容器检查失败原因的详细调试信息，这对于在复杂环境中进行故障排除可能至关重要。

### traceback.format_exc

`traceback.format_exc` 返回一个字符串表示形式，表示由 `except` 块捕获的最最近一次异常的堆栈跟踪。这与 `print_exc()` 函数类似，但返回一个字符串而不是打印到文件。它接受 `limit` 和 `chain` 参数，这些参数也存在于 `print_exc` 中。

下面的代码片段来自 *pulumi*，展示了 `format_exc` 的用法：

```
# 文件：pulumi/sdk/python/cmd/pulumi-language-python-exec

def _get_user_stacktrace(user_program_abspath: str) -> str:
    '''获取当前的堆栈跟踪并将其截断以仅显示与用户程序相关的堆栈跟踪'''
    tb = traceback.extract_tb(sys.exc_info()[2])
    for frame_index, frame in enumerate(tb):
        # 遍历堆栈帧，直到我们到达主程序
        # 然后返回截断到用户代码的堆栈跟踪
        cur_module = frame[0]
        if get_abs_module_path(user_program_abspath) == get_abs_module_path(cur_module):
            # 我们已经检测到用户堆栈跟踪的开始
            remaining_frames = len(tb)-frame_index
            # 从底部包含剩余的帧
            return traceback.format_exc(limit=-remaining_frames)
```

# 我们没有检测到 `__main__` 程序，返回正常的堆栈跟踪
```python
return traceback.format_exc()
```

这个函数 `_get_user_stacktrace` 设计用于提供专注于用户代码的定制堆栈跟踪，而不是包括可能包含内部库调用的整个堆栈跟踪。以下是它如何使用 `traceback.format_exc()` 的说明：

1.  函数首先使用 `traceback.extract_tb(sys.exc_info()[2])` 提取完整的堆栈跟踪。

2.  然后它遍历堆栈帧，寻找与用户主程序对应的帧（通过 `user_program_abspath` 识别）。

3.  一旦找到用户的主程序帧，它计算从该点到最后一个堆栈跟踪的帧数（`remaining_frames`）。

4.  `format_exc()` 的关键用法是在用户的主程序在堆栈中找到时：

    ```python
    return traceback.format_exc(limit=-remaining_frames)
    ```

    在这里，`format_exc()` 使用一个负的 `limit`。这告诉 `format_exc()` 只包括最后 `remaining_frames` 个帧在格式化的堆栈跟踪中。这有效地将堆栈跟踪裁剪到只显示从用户代码开始的帧。

### `traceback.format_exception_only`

`traceback.format_exception_only` 函数返回一个表示异常类型和值的字符串列表。此函数在需要简洁地表示异常而不包含完整跟踪信息时非常有用。

函数签名可以简化如下：

*   `etype`: 异常类型
*   `value`: 异常值

```python
traceback.format_exception_only(etype, value)
```

从 Python 3.10 开始，不再需要传递 `value`，可以直接将异常对象作为第一个参数传递。如果提供了 `value`，则第一个参数将被忽略，以提供向后兼容性。

`traceback.format_exception_only` 返回一个字符串列表，每个字符串代表格式化后的异常类型和值的一行。

以下是从 *certbot* 的日志代码中使用的 `traceback.format_exception_only` 的片段：

```python
# 文件：certbot/certbot/_internal/log.py
def post_arg_parse_except_hook(
    exc_type: Type[BaseException],
    exc_value: BaseException,
    trace: TracebackType,
    debug: bool,
    quiet: bool,
    log_path: str,
) -> None:
    """记录致命异常并向用户报告。
    如果 debug 为 True，则向用户显示完整的异常和跟踪信息，否则，将其抑制。sys.exit 总是带有非零状态调用。
    :param type exc_type: 引发异常的类型
    :param BaseException exc_value: 引发的异常
    :param traceback trace: 异常被引发的位置的跟踪信息
    :param bool debug: 如果跟踪信息应该显示给用户，则为 True
    :param bool quiet: 如果 Certbot 以静默模式运行，则为 True
    :param str log_path: 包含日志的文件或目录的路径
    """
    exc_info = (exc_type, exc_value, trace)

    # 仅在非静默模式下打印人类建议
    def exit_func() -> None:
        if quiet:
            sys.exit(1)
        else:
            exit_with_advice(log_path)

    # constants.QUIET_LOGGING_LEVEL 或更高应用于显示消息给用户，否则，应使用较低级别，如 logger.DEBUG
    if debug or not issubclass(exc_type, Exception):
        assert constants.QUIET_LOGGING_LEVEL <= logging.ERROR
        if exc_type is KeyboardInterrupt:
            logger.error("由于用户请求退出。")
            sys.exit(1)
        logger.error("异常退出：", exc_info=exc_info)
    else:
        logger.debug("异常退出：", exc_info=exc_info)

    # 使用 logger 打印错误消息，以利用我们的 logger 以红色文本打印警告和错误。
    if issubclass(exc_type, errors.Error):
        logger.error(str(exc_value))
        exit_func()
    logger.error("发生了意外的错误：")
    if messages.is_acme_error(exc_value):
        logger.error(
            display_util.describe_acme_error(cast(messages.Error, exc_value))
        )
    else:
        output = traceback.format_exception_only(exc_type, exc_value)  # <--(1)

        # format_exception_only 返回一个字符串列表，每个字符串以换行符结尾。我们将它们合并成一个字符串，并在传递给 logger.error 之前删除最后的换行符。
        logger.error("".join(output).rstrip())
    exit_func()
```

在此代码中，`format_exception_only` 在非调试环境中被调用，因为它只返回异常类型和消息，而不包含堆栈跟踪。

调用在代码片段的注释（1）中被标记。`format_exception_only` 函数返回一个字符串列表，每个字符串代表格式化后的异常的一行。在这种情况下，通常只有一行或两行：异常类型和异常消息。下面的代码将这些行连接起来，删除尾随换行符，并将其写入 stderr：

```python
logger.error("".join(output).rstrip())
```

这种使用 `format_exception_only()` 的方式具有几个目的：

1.  *简洁性*：它提供了简明扼要的异常描述，而不包含可能很长的堆栈跟踪。
2.  对于非调试模式，它向用户提供有关错误发生情况的信息，而不会让他们淹没在技术细节中。

## `sys` 模块：`excepthook` 和 `exc_info`

### `sys.exc_info`

`sys.exc_info` 是一个函数，它返回有关当前正在处理的异常的信息。它提供了对最近引发的异常的类型、值和跟踪信息的访问。此函数返回已处理的异常的旧式表示。如果当前正在处理异常 `e`（因此 `sys.exception()` 会返回 `e`），则 `sys.exc_info()` 返回元组 `(type(e), e, e.__traceback__)`。这在需要详细异常信息进行日志记录、调试或自定义错误处理例程的场景中非常有用。

以下是从 CPython 的代码模块中使用的 `exc_info` 的片段：

```python
# 文件：cpython/Lib/code.py
class InteractiveInterpreter:
    """InteractiveConsole 的基类。
    此类处理解析和解释器状态（用户的命名空间）；它不处理输入缓冲区或提示或输入文件命名（文件名总是显式传递）。
    """
    def showsyntaxerror(self, filename=None, **kwargs):
        """显示刚刚发生的语法错误。
        这不显示堆栈跟踪，因为没有堆栈跟踪。
        """
        colorize = kwargs.pop("colorize", False)
        type, value, tb = sys.exc_info()
        sys.last_exc = value
        sys.last_type = type
        sys.last_value = value
        sys.last_traceback = tb
        if filename and type is SyntaxError:
            # 尽力将正确的文件名放入异常中
            try:
                msg, (dummy_filename, lineno, offset, line) = value.args
            except ValueError:
                # 不是我们期望的格式；保持原样
                pass
            else:
                # 放入正确的文件名
                value = SyntaxError(msg, (filename, lineno, offset, line))
                sys.last_exc = sys.last_value = value
        if sys.excepthook is sys.__excepthook__:
            lines = traceback.format_exception_only(type, value, colorize=colorize)
            self.write("".join(lines))
        else:
            # 如果有人设置了 sys.excepthook，我们让那个优先于 self.write
            # If someone has set sys.excepthook, we let that take precedence
            # over self.write
            sys.excepthook(type, value, tb)
```

在此代码片段中，`sys.exc_info()` 用于检索有关当前异常的信息。其用法如下：

*   `type, value, tb = sys.exc_info()`
    这行代码调用 `sys.exc_info()` 并将其返回值解包到三个变量中：
    *   `type`: 异常类型
    *   `value`: 异常实例
    *   `tb`: 跟踪对象
*   使用此信息专门处理 `SyntaxError`，如果需要，修改文件名。
*   最后，使用异常信息格式化和显示错误。

使用 `sys.exc_info()` 允许 `InteractiveInterpreter` 访问和操作异常信息，而不会干扰正常的异常处理过程。

### `sys.excepthook`

当抛出并未被捕获的除 `SystemExit` 之外的异常时，解释器会调用 `sys.excepthook` 并传入三个参数：异常类、异常实例和跟踪对象。默认的 `excepthook` 函数会将给定的跟踪信息和异常打印到 `sys.stderr`。

它的签名如下：

```python
sys.excepthook(type, value, traceback)
```

它作为一个全局异常处理器，为开发者提供了一个在程序终止之前拦截和处理未处理异常的机制。此函数允许在发生异常时进行自定义的错误报告、记录或尝试恢复。

以下是从 *Ruff* 定义的定制 `excepthook` 的片段：

```python
# 文件：python/ruff-ecosystem/ruff_ecosystem/cli.py
def excepthook(type, value, tb):
    if hasattr(sys, "ps1") or not sys.stderr.isatty():
        # 我们处于交互模式或没有连接到终端，因此调用默认处理
        sys.__excepthook__(type, value, tb)
    else:
        import pdb
        import traceback
        traceback.print_exception(type, value, tb)
        print()
        pdb.post_mortem(tb)

def entrypoint():
    args = parse_args()
    if args.pdb:
        sys.excepthook = excepthook
    if args.verbose:
        logging.basicConfig(level=logging.DEBUG)
    else:
        logging.basicConfig(level=logging.INFO)
```

该片段的工作原理如下：

*   在 `entrypoint` 函数中，条件性地将自定义 `excepthook` 设置为 `sys.excepthook = excepthook`。
*   `excepthook` 检查程序是否处于交互模式（`hasattr(sys, "ps1")`）或标准错误是否未连接到终端（`not sys.stderr.isatty()`）。在这些情况下，它回退到使用 `sys.__excepthook__` 的默认异常处理行为。
*   如果程序不是交互模式且 stderr 连接到终端，它提供增强的异常处理：
    *   它导入 `pdb`（Python Debugger）和 `traceback` 模块。
    *   使用 `traceback.print_exception` 打印异常跟踪信息。
    *   然后使用 `pdb.post_mortem(tb)` 启动一个事后调试会话。

## 零成本异常

在编程中，“零成本”通常意味着当该功能未被使用时不会增加任何开销。Python 3.11 引入了对异常处理的一个重大性能提升，称为“零成本异常”。此功能使 Python 中的异常处理更加高效，尤其是在不抛出异常的代码中。让我们深入了解这意味着什么以及为什么它很重要。

当处理异常时，在 Python 3.11 及更高版本中，我们可以期待以下事情：

1.  *无（显著）性能损失*：不抛出异常的代码现在运行速度与完全没有异常处理一样快。
2.  *更快的正常执行*：当没有异常发生时，`try`–`except` 块的存在不再会减慢其内部代码的执行速度。

传统上，在 Python 中设置异常处理的开销可能会影响性能，即使实际上没有抛出异常。这是由于需要维护额外的状态和堆栈帧来管理潜在的异常。

在 Python 中，处理潜在错误的两种常见编程风格是“先检查后跳”（LBYL）和“请求原谅比请求许可更容易”（EAFP）。LBYL 涉及在执行操作之前检查可能导致错误的条件，通常使用 `if` 语句。例如，在访问字典键之前，我们可能会检查该键是否存在。另一方面，EAFP 接受使用异常处理，其中我们直接执行操作并处理出现的任何异常。

随着 Python 高效的异常处理，尤其是在引入零成本异常之后，EAFP 风格变得更加吸引人。它通常会导致更清晰、更易于阅读的代码，而现在，有了零成本异常，当没有异常发生时，它不会带来性能损失。这种改进加强了 Python 在许多情况下更喜欢 EAFP 的哲学，因为它与 Python 的目标——编写清晰、表达力强的代码而不牺牲性能——相吻合。然而，LBYL 和 EAFP 之间的选择仍然取决于具体上下文和开发者对每种风格在特定情况下使代码更易于阅读和维护的判断。

## 结论

在本章中，我们探讨了 Python 中的异常处理领域，并研究了诸如内置异常、异常链、基类、跟踪信息和创建自定义异常等概念。通过利用 Python 丰富的异常处理机制，我们可以确保我们的程序具有弹性，提供有意义的错误消息，即使在出现错误的情况下也能保持流畅的用户体验。通过谨慎实现 `try`–`except` 块、使用特定的异常类以及在必要时创建自定义异常，我们可以构建既对用户友好又对开发者友好的库和应用程序。