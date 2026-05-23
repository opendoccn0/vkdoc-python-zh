
# 18. 上下文管理器和 Contextlib

在前一章中，我们探讨了如何使用 JSON、pickle 等格式以及其他内置工具来序列化和持久化数据——当数据需要超出程序的生命周期或在系统之间移动时，这是必不可少的。

现在，我们将注意力转向上下文管理器——Python 中管理文件、网络连接和锁等资源的一种基本功能。上下文管理器通过自动处理这些步骤来简化设置和撤销资源的流程。它们通常与 `with` 语句一起使用，确保无论操作是否成功完成或引发异常，清理代码都会运行。例如，当我们使用 `with` 打开文件时，Python 保证文件会被正确关闭，即使发生错误。

Python 的 `contextlib` 模块提供了构建和自定义上下文管理器的强大工具，使我们能够编写更干净、更易于维护的代码。在本章中，我们将探讨上下文管理器的工作原理、如何创建自己的上下文管理器以及 `contextlib` 如何帮助我们更有效地使用这种模式。

## 标准库中的上下文管理器

除了 `contextlib` 模块之外，Python 还提供了一些内置的上下文管理器，我们可以使用它们。让我们看看其中一些最常见的一个。

### 文件处理

当处理文件时，我们希望确保在使用后正确关闭它们，以防止潜在的文件损坏或内存泄漏。Python 的内置 `open()` 函数返回一个上下文管理器，它会自动执行此操作：

```python
with open('my_file.txt', 'w') as f:
    f.write('Hello, world!')

# 文件在 'with' 块外部自动关闭
```

### 线程安全的锁

在多线程程序中，锁有助于防止多个线程访问共享资源时的竞态条件。Python 的 `threading` 模块提供了一个具有上下文管理器接口的 `Lock` 类：

```python
import threading
lock = threading.Lock()
with lock:

    # 安全地访问和修改共享资源

    # ...

# 锁在 'with' 块外部自动释放
```

### 管理线程池

线程池对于并发执行任务非常有用。Python 的 `concurrent.futures` 模块提供了一个 `ThreadPoolExecutor`，它可以与上下文管理器一起使用：

```python
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=4) as executor:

    # 向线程池提交任务
    future = executor.submit(some_function, argument)

    # ...

# 线程池在 'with' 块外部自动关闭
```

### SQLite 数据库连接管理

当与数据库交互时，我们需要建立连接、执行操作，然后关闭连接以释放资源。`sqlite3` 模块允许我们使用 `connect()` 函数管理数据库连接，该函数返回一个上下文管理器：

```python
import sqlite3
with sqlite3.connect('my_database.db') as conn:

    # 使用连接对象执行数据库操作
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM tablename")
    results = cursor.fetchall()

# 数据库连接在 'with' 块外部自动关闭
```

## 使用 Dunders 定义自定义上下文管理器

要创建一个上下文管理器，我们需要定义一个具有两个 Dunder 方法：`__enter__` 和 `__exit__` 的类。

*   `__enter__(self)`: 当执行流程进入 `with` 语句的上下文时，会调用此方法。它通常获取资源并返回它。

*   `__exit__(self, exc_type, exc_value, traceback)`: 当执行流程退出 `with` 语句的上下文时，会调用此方法。它处理清理，例如释放资源。它还接收有关上下文中发生的任何异常的信息（通过参数传递）。

以下是从 *youtube-dl* 库中的代码，展示了 `locked_file` 上下文管理器类的定义：

```python
class locked_file(object):
    def __init__(self, filename, mode, encoding=None):
        assert mode in ['r', 'a', 'w']
        self.f = io.open(filename, mode, encoding=encoding)
        self.mode = mode
    def __enter__(self):
        exclusive = self.mode != 'r'
        try:
            _lock_file(self.f, exclusive)
        except IOError:
            self.f.close()
            raise
        return self
    def __exit__(self, etype, value, traceback):
        try:
            _unlock_file(self.f)
        finally:
            self.f.close()
    def __iter__(self):
        return iter(self.f)
    def write(self, *args):
        return self.f.write(*args)
    def read(self, *args):
        return self.f.read(*args)
```

`__init__` 方法使用给定的文件名、模式和编码打开一个文件。模式必须是 'r'、'a' 或 'w'（读取、追加或写入）。打开的文件存储在 `self.f` 中。`__enter__` 方法在进入上下文（即 "with" 语句之后的代码块）时被调用。如果模式不是 'r'（读取），它将尝试锁定文件以进行独占访问。如果发生 IOError（例如，如果文件无法锁定），它将关闭文件并重新引发异常。`__exit__` 方法在退出上下文时被调用。它尝试解锁文件，然后关闭它，无论解锁是否成功。

此上下文管理器可以像内置的 `open()` 一样使用，后者通常用于打开文件。

```python
with locked_file('example.txt', 'w') as f:
    f.write('Hello, world!')
```

## 上下文管理器基类

`contextlib` 模块提供了抽象上下文管理器基类——`AbstractContextManager` 和 `AbstractAsyncContextManager`。

`AbstractContextManager` 是实现 `object.__enter__()` 和 `object.__exit__()` 的类的抽象基类。`__enter__()` 的默认实现返回 self，而 `__exit__()` 的默认返回值是 `None`。`AbstractAsyncContextManager` 用于实现 `object.__aenter__()` 和 `object.__aexit__()` 的类，具有类似的默认值。

以下是从 *PyMongo* 中的示例，它定义了一个通过实现 `AbstractContextManager` 基类来管理超时的上下文管理器：

```python
from contextlib import AbstractContextManager
from contextvars import ContextVar, Token
TIMEOUT: ContextVar[Optional[float]] = ContextVar("TIMEOUT", default=None)
RTT: ContextVar[float] = ContextVar("RTT", default=0.0)
DEADLINE: ContextVar[float] = ContextVar("DEADLINE", default=float("inf"))
...
class _TimeoutContext(AbstractContextManager):
    """内部超时上下文管理器。
    使用 :func:`pymongo.timeout` 代替::
    with pymongo.timeout(0.5):
        client.test.test.insert_one({})
    """
    def __init__(self, timeout: Optional[float]):
        self._timeout = timeout
        self._tokens: Optional[
            tuple[Token[Optional[float]], Token[float], Token[float]]
        ] = None
    def __enter__(self) -> _TimeoutContext:
        timeout_token = TIMEOUT.set(self._timeout)
        prev_deadline = DEADLINE.get()
        next_deadline = (
            time.monotonic() + self._timeout if self._timeout else float("inf")
        )
        deadline_token = DEADLINE.set(min(prev_deadline, next_deadline))
        rtt_token = RTT.set(0.0)
        self._tokens = (timeout_token, deadline_token, rtt_token)
        return self
    def __exit__(self, exc_type: Any, exc_val: Any, exc_tb: Any) -> None:
        if self._tokens:
            timeout_token, deadline_token, rtt_token = self._tokens
            TIMEOUT.reset(timeout_token)
            DEADLINE.reset(deadline_token)
            RTT.reset(rtt_token)
```

在这段代码中，`_TimeoutContext` 类用于管理代码块的超时设置。当使用此类的实例与 "with" 语句一起使用时，它会在代码块运行之前设置某些超时设置，并在代码块完成后确保这些设置得到适当的清理，无论它是否正常完成或出现错误。

### 抽象异步上下文管理器

以下是从 *CPython* 中摘录的代码片段，展示了 `aclosing` 的定义，这是一个从 `AbstractAsyncContextManager` 基类定义的上下文管理器：

```python
class aclosing(AbstractAsyncContextManager):
    """异步上下文管理器，用于安全地清理异步清理的资源，例如异步生成器，调用其 `aclose()` 方法。
    代码如下：
    async with aclosing(.fetch()) as agen:

    等同于以下代码：
    agen = .fetch()
    try:

    finally:
        await agen.aclose()
    """
    def __init__(self, thing):
        self.thing = thing
    async def __aenter__(self):
        return self.thing
    async def __aexit__(self, *exc_info):
        await self.thing.aclose()
```

`aclosing` 上下文管理器在退出时会自动调用传递给上下文管理器初始化方法的对象的 `aclose` 方法。

## 定义上下文管理器的装饰器

### @contextmanager

`contextlib` 模块中的 `@contextmanager` 装饰器为我们提供了一个简单的方法来创建上下文管理器，而无需编写一个具有 `__enter__` 和 `__exit__` 方法的自定义类。它允许我们使用简单的生成器函数（带有 `yield`）来创建上下文管理器。`yield` 之前的代码在设置阶段运行，`yield` 是 `with` 块中定义的代码运行的地方，`yield` 之后的代码作为清理运行。

来自 *transformers* 库的代码片段定义了一个使用装饰器的上下文管理器：

```python
from contextlib import contextmanager
@contextmanager
def checkout_commit(repo: Repo, commit_id: str):
    """
    上下文管理器，在进入时检出指定的提交，但在退出时返回到它所在的引用。
    参数：
    repo (`git.Repo`): 一个 git 仓库（例如 Transformers 仓库）。
    commit_id (`str`): 在上下文管理器内检出的提交引用。
    """
    current_head = repo.head.commit if repo.head.is_detached else repo.head.ref
    try:
        repo.git.checkout(commit_id)
        yield
    finally:
        repo.git.checkout(current_head)
```

`checkout_commit` 函数接受两个参数：`repo` 和 `commit_id`。`commit_id` 是要检出的提交引用。函数首先保存仓库的当前头。如果头是分离的，它保存提交；否则，它保存引用。

然后，它尝试检出由 `commit_id` 指定的提交。这是在 try–finally 块中完成的，以确保即使发生错误，也会再次检出原始头。`yield` 语句将执行控制权传递给 `with` 块内的代码。

当 `with` 块的代码退出时，`finally` 块会被调用，确保通过检出原始头来将仓库返回到其原始状态。

定义的 `checkout_commit` 上下文管理器可以使用如下方式使用：

```python
with checkout_commit(repo, "abc123"):

    # 在提交 abc123 上对 repo 进行一些操作
    pass

# 在此块之后，repo 返回到其原始状态
```

### @asynccontextmanager

`asynccontextmanager` 与 `contextmanager` 装饰器类似，唯一的区别是它用于异步上下文管理器（用于 `async with` 语句）。

以下是从 *Ruff* 中摘录的异步上下文管理器代码：

```python
class Repository(NamedTuple):
    """一个位于特定引用的 GitHub 仓库。”
    org: str
    repo: str
    ref: str | None
    select: str = ""
    ignore: str = ""
    exclude: str = ""

    # 生成修复项很慢且冗长
    show_fixes: bool = False
@asynccontextmanager
async def clone(self: Self, checkout_dir: Path) -> AsyncIterator[Path]:
    """浅克隆此仓库到临时目录。”
    if checkout_dir.exists():
        logger.debug(f"Reusing {self.org}:{self.repo}")
        yield await self._get_commit(checkout_dir)
        return
    logger.debug(f"Cloning {self.org}:{self.repo}")
    git_clone_command = [
        "git",
        "clone",
        "--config",
        "advice.detachedHead=false",
        "--quiet",
        "--depth",
        "1",
        "--no-tags",
    ]
    if self.ref:
        git_clone_command.extend(["--branch", self.ref])
    git_clone_command.extend(
        [
            f"https://github.com/{self.org}/{self.repo}",
            checkout_dir,
        ],
    )
    git_clone_process = await create_subprocess_exec(
        *git_clone_command,
        env={"GIT_TERMINAL_PROMPT": "0"},
    )
    status_code = await git_clone_process.wait()
    logger.debug(
        f"Finished cloning {self.org}/{self.repo} with status {status_code}",
    )
    yield await self._get_commit(checkout_dir)
```

`clone` 方法被定义为异步上下文管理器。此方法用于将仓库克隆到临时目录。如果目录已存在，它将重用仓库。如果不存在，它将使用子进程执行 git clone 命令从 GitHub 克隆仓库。此方法是异步的；它旨在处理可以在 asyncio 上下文中并发运行的任务。

以下代码是上下文管理器的一个示例用法：

```python
repo = Repository(org="octocat", repo="Hello-World", ref="master")
checkout_dir = Path("/path/to/checkout_dir")

# 使用 clone 上下文管理器克隆仓库
async with repo.clone(checkout_dir) as cloned_repo:

    # 对克隆的仓库进行一些操作
    print(f"Cloned repository: {cloned_repo}")
```



## 将上下文管理器作为装饰器使用

通过结合上下文管理器和装饰器的功能，我们可以将相同的资源管理逻辑应用于多个函数或方法，而无需编写大量的样板代码。`contextlib` 中的 `ContextDecorator` 基类帮助我们实现这一点，并允许我们定义可以作为装饰器使用的上下文管理器。

以下是从 *Django* 中摘录的代码片段，展示了通过从 `ContextDecorator` 类继承来定义的类：

```python
# 文件：django/utils/timezone.py
class override(ContextDecorator):
    """
    暂时设置当前线程的时间区。
    这是一个上下文管理器，使用 django.utils.timezone.activate()
    在进入时设置时区，并在退出时恢复之前活动的时区。
    `timezone` 参数必须是 `tzinfo` 子类的实例、时区名称或 `None`。如果是 `None`，Django 启用默认时区。
    """
    def __init__(self, timezone):
        self.timezone = timezone
    def __enter__(self):
        self.old_timezone = getattr(_active, "value", None)
        if self.timezone is None:
            deactivate()
        else:
            activate(self.timezone)
    def __exit__(self, exc_type, exc_value, traceback):
        if self.old_timezone is None:
            deactivate()
        else:
            _active.value = self.old_timezone
```

使用上述定义的 `override` 类作为装饰器时，当函数进入时，会调用 `__enter__` 方法，该方法保存当前时区并然后激活新的时区。当函数退出时，会调用 `__exit__` 方法，该方法恢复旧时区。这在我们需要暂时更改特定代码块或函数的时区，然后自动将其改回时非常有用。

在此定义的 `override` 类可以作为装饰器以及上下文管理器使用，如下面的示例片段所示：

```python
# 上下文管理器使用
with override('timezone'):
    # 代码块

# 装饰器使用
@override('timezone')
def my_function():
    # 函数代码
```

## `contextlib.ExitStack()`

`ExitStack` 是一个上下文管理器，允许我们以灵活和动态的方式进入和退出多个上下文管理器。想象一下，我们有许多资源需要管理，比如文件、网络连接或锁，并希望在单个 `with` 语句中处理它们。`ExitStack` 通过允许我们堆叠多个上下文管理器并确保它们都得到适当的清理（即使发生错误）来实现这一点。

它允许你在运行时将上下文管理器添加到堆栈中，这在需要管理的资源数量在运行时才知道的情况下特别有用。下面的代码片段展示了使用两个上下文管理器 `cm1` 和 `cm2` 的示例：

```python
from contextlib import ExitStack

# 一个演示上下文管理器
class SimpleContextManager:
    def __init__(self, name):
        self.name = name
    def __enter__(self):
        print(f"Entering context: {self.name}")
        return self
    def __exit__(self, exc_type, exc_value, traceback):
        print(f"Exiting context: {self.name}")

# 使用 ExitStack 来管理多个上下文管理器
with ExitStack() as stack:
    # 进入第一个上下文管理器并将其添加到堆栈中
    cm1 = stack.enter_context(SimpleContextManager('cm1'))
    # 进入第二个上下文管理器并将其添加到堆栈中
    cm2 = stack.enter_context(SimpleContextManager('cm2'))
    # 两个上下文管理器现在都是活动的
    print("Both context managers are active")

# 离开 with 块将触发两个上下文管理器的 __exit__ 方法
```

下面的代码片段来自 *Posthog* 展示了一个真实世界的例子：

```python
# 文件：posthog/models/person/util.py
def bulk_create_persons(persons_list: list[dict]):
    persons = []
    person_mapping = {}
    for _person in persons_list:
        with ExitStack() as stack:
            if _person.get("created_at"):
                stack.enter_context(freeze_time(_person["created_at"]))
            persons.append(Person(**{key: value for key, value in _person.items() if key != "distinct_ids"}))
        inserted = Person.objects.bulk_create(persons)
        person_inserts = []
        distinct_ids = []
        distinct_id_inserts = []
        for index, person in enumerate(inserted):
            for distinct_id in persons_list[index]["distinct_ids"]:
                distinct_ids.append(
                    PersonDistinctId(
                        person_id=person.pk,
                        distinct_id=distinct_id,
                        team_id=person.team_id,
                    )
                )
            distinct_id_inserts.append(f"('{distinct_id}', '{person.uuid}', {person.team_id}, 0, 0, now(), 0, 0)")
        person_mapping[distinct_id] = person
        created_at = now().strftime("%Y-%m-%d %H:%M:%S.%f")
        timestamp = now().strftime("%Y-%m-%d %H:%M:%S")
        person_inserts.append(
            f"('{person.uuid}', '{created_at}', {person.team_id}, '{json.dumps(person.properties)}', {'1' if person.is_identified else '0'}, '{timestamp}', 0, 0, 0)"
        )
        PersonDistinctId.objects.bulk_create(distinct_ids)
        sync_execute(INSERT_PERSON_BULK_SQL + ", ".join(person_inserts), flush=False)
        sync_execute(
            BULK_INSERT_PERSON_DISTINCT_ID2 + ", ".join(distinct_id_inserts),
            flush=False,
        )
        return person_mapping
```

在 `bulk_create_persons` 函数中，`ExitStack` 用于管理创建的每个人员的 `created_at` 字段的时间冻结上下文。如果人员数据中存在 `created_at` 字段，则使用 `freeze_time` 上下文管理器从 `freezegun` 库来模拟当前时间。这对于测试或确保 `created_at` 时间戳与提供的数据一致非常有用。

如果 `_person` 字典包含 `created_at` 键，则使用 `freeze_time` 将当前时间设置为 `_person["created_at"]` 的值。通过使用 `ExitStack`，代码仅在 `created_at` 字段存在时动态进入 `freeze_time` 上下文。这避免了需要嵌套的 `with` 语句或复杂的条件逻辑。`stack.enter_context(freeze_time(_person["created_at"]))` 行确保在 `ExitStack` 管理的上下文中时间被冻结。一旦退出块，时间将自动解冻，确保时间操作不会影响代码的其他部分。

### AsyncExitStack

`AsyncExitStack` 是 `ExitStack` 的异步对应物。它提供相同的功能，但设计用于与异步上下文管理器一起使用。

下面的代码片段来自 *reflex* 展示了其用法：

```python
# 文件：reflex/app_mixins/lifespan.py
class LifespanMixin(AppMixin):
    """一个混入，允许任务在整个应用程序生命周期中运行。"""
    # 计划在整个应用程序生命周期中运行的任务。
    lifespan_tasks: Set[Union[asyncio.Task, Callable]] = set()
    @contextlib.asynccontextmanager
    async def _run_lifespan_tasks(self, app: FastAPI):
        running_tasks = []
        try:
            async with contextlib.AsyncExitStack() as stack:
                for task in self.lifespan_tasks:
                    if isinstance(task, asyncio.Task):
                        running_tasks.append(task)
                    else:
                        signature = inspect.signature(task)
                        if "app" in signature.parameters:
                            task = functools.partial(task, app=app)
                        _t = task()
                        if isinstance(_t, contextlib._AsyncGeneratorContextManager):
                            await stack.enter_async_context(_t)
                        elif isinstance(_t, Coroutine):
                            running_tasks.append(asyncio.create_task(_t))
                yield
        finally:
            cancel_kwargs = (
                {"msg": "lifespan_cleanup"} if sys.version_info >= (3, 9) else {}
            )
            for task in running_tasks:
                task.cancel(**cancel_kwargs)
```

在提供的代码中，`AsyncExitStack` 用于管理 FastAPI 应用程序的生命周期任务。这些任务可以是 `asyncio.Task` 实例或返回协程或异步上下文管理器的可调用函数。

以下是代码的分解：

1.  使用 `async with` 语句进入 `AsyncExitStack`。这为管理生命周期任务设置了上下文。

2.  检查 `self.lifespan_tasks` 中的每个任务。如果它是一个 `asyncio.Task`，则将其添加到 `running_tasks` 列表中。

3.  如果任务是一个可调用函数，则检查它是否需要 `app` 参数。如果需要，则使用 `functools.partial` 将 `app` 绑定到任务。

4.  调用可调用任务。如果它返回一个异步上下文管理器，则使用 `stack.enter_async_context` 进入。如果它返回一个协程，则创建一个新的 `asyncio.Task` 并将其添加到 `running_tasks` 列表中。

5.  在启动所有任务后，将控制权返回给调用者。这允许调用者在生命周期任务运行时运行代码。

6.  当控制流离开上下文（无论是正常还是由于异常）时，将执行 `finally` 块。这取消所有正在运行的任务。

## 内置上下文管理器 **contextlib.suppress**

`contextlib.suppress` 上下文管理器允许我们暂时忽略特定的异常。这在已知可能会发生异常但不想中断程序执行的情况下非常有用。

以下是一个说明其用法的代码片段：

```python
# 文件：yt_dlp/cache.py
class Cache:
    ...
    def load(self, section, key, dtype="json", default=None, *, min_ver=None):
        assert dtype in ("json",)
        if not self.enabled:
            return default
        cache_fn = self._get_cache_fn(section, key, dtype)
        with contextlib.suppress(OSError):
            try:
                with open(cache_fn, encoding="utf-8") as cachef:
                    self._ydl.write_debug(f"Loading {section}.{key} from cache")
                    return self._validate(json.load(cachef), min_ver)
            except (ValueError, KeyError):
                try:
                    file_size = os.path.getsize(cache_fn)
                except OSError as oe:
                    file_size = str(oe)
                self._ydl.report_warning(
                    f"Cache retrieval from {cache_fn} failed ({file_size})"
                )
                return default
```

在代码中，`contextlib.suppress(OSError)` 用于忽略在尝试使用 `open(cache_fn, encoding="utf-8")` 打开缓存文件时可能发生的 `OSError` 异常。如果发生 `OSError`（例如，如果文件不存在），则代码不会崩溃，而是继续到 `return default` 行。
```


### closing

The `closing` context manager ensures that an object’s `close()` method is called when we are done with it, even if an exception occurs.

The below snippet from *Rust* bootstrapping code illustrates the usage of `closing`:

```python
# File: rust/src/bootstrap/bootstrap.py
def unpack(tarball, tarball_suffix, dst, verbose=False, match=None):
    """Unpack the given tarball file"""
    eprint("extracting", tarball)
    fname = os.path.basename(tarball).replace(tarball_suffix, "")
    with contextlib.closing(tarfile.open(tarball)) as tar:
        for member in tar.getnames():
            if "/" not in member:
                continue
            name = member.replace(fname + "/", "", 1)
            if match is not None and not name.startswith(match):
                continue
            name = name[len(match) + 1:]
            dst_path = os.path.join(dst, name)
            if verbose:
                eprint("  extracting", member)
            tar.extract(member, dst)
            src_path = os.path.join(dst, member)
            if os.path.isdir(src_path) and os.path.exists(dst_path):
                continue
            shutil.move(src_path, dst_path)
            shutil.rmtree(os.path.join(dst, fname))
```

Here, `tarfile.open(tarball)` opens the tarball file. Wrapping this statement with `contextlib.closing()` ensures that the file is closed automatically when the processing is done, even if exceptions occur within the `with` block.

### redirect_stdout

The `redirect_stdout` context manager allows us to temporarily redirect the standard output (stdout) to a file-like object. This is useful for capturing output or redirecting it to a different stream.

The snippet below from *Perfetto* uses `redirect_stdout` to write to a file:

```python
# File: perfetto/tools/extract_linux_syscall_tables
def Main():
    KSRC = "https://raw.githubusercontent.com/torvalds/linux/v6.7/"
    response = urlopen(KSRC + "arch/x86/entry/syscalls/syscall_64.tbl")
    syscalls["x86_64"] = parse_tlb(response.read().decode())
    ...
    dst_file = os.path.join(
        PROJECT_ROOT, "src", "kernel_utils", "syscall_table_generated.h"
    )
    tmp_file = dst_file + ".tmp"
    print("Writing ", dst_file)
    with open(tmp_file, "w") as f:
        with contextlib.redirect_stdout(f):
            print_tables()
    os.rename(tmp_file, dst_file)
    print("Running clang-format (might fail if depot_tools isn't in the PATH)")
    os.system("clang-format -i " + dst_file)
    if __name__ == "__main__":
        sys.exit(Main())
```

The above script is used to extract Linux system call tables from the Linux kernel source code and write them to a file. The `contextlib.redirect_stdout` context manager is used here to redirect the output of `print_tables` to the file.

Similar to `redirect_stdout`, `contextlib` also has `contextlib.redirect_stderr`, which can be used to redirect the standard error stream.

## Use Cases

Context managers are used when reusable setup or cleanup operations are required before working with certain code snippets. We will explore a couple of common context manager use cases in this section.

### Timer

Context managers can be defined to track the execution time of code. This can be useful in debugging to track the execution time of a group of statements.

The below snippet from *opencv* shows a timer context manager:

```python
# File: opencv/samples/python/common.py
@contextmanager
def Timer(msg):
    print(msg, '...')
    start = clock()
    try:
        yield
    finally:
        print("%.2f ms" % ((clock()-start)*1000))
```

### Patching

Context managers can be used to patch the environment during its execution context. This can be used in testing scenarios or use cases where a temporary modification of behavior is required.

Given below is an example of such a usage from *spacy*:

```python
# File: spacy/util.py
@contextmanager
def working_dir(path: Union[str, Path]) -> Iterator[Path]:
    """Change current working directory and returns to previous on exit.
    path (str / Path): The directory to navigate to.
    YIELDS (Path): The absolute path to the current working directory. This
    should be used if the block needs to perform actions within
    the working directory, to prevent mismatches with relative paths.
    """
    prev_cwd = Path.cwd()
    current = Path(path).resolve()
    os.chdir(str(current))
    try:
        yield current
    finally:
        os.chdir(str(prev_cwd))
```

The context manager is used to change the working directory during the execution context of the `working_dir` context manager.

The below snippet from *Airflow* defines a context manager that patches the environment variables and switches it back when the context block exits:

```python
# File: airflow/utils/process_utils.py
@contextmanager
def patch_environ(new_env_variables: dict[str, str]) -> Generator[None, None, None]:
    """
    Set environment variables in context.
    After leaving the context, it restores its original state.
    :param new_env_variables: Environment variables to set
    """
    current_env_state = {key: os.environ.get(key) for key in new_env_variables}
    os.environ.update(new_env_variables)
    try:
        yield
    finally:
        for key, old_value in current_env_state.items():
            if old_value is None:
                if key in os.environ:
                    del os.environ[key]
                else:
                    os.environ[key] = old_value
```

## Conclusion

In this chapter, we’ve taken a comprehensive journey through the `contextlib` module and the world of context managers in Python. We explored various built-in context managers like `open` for file handling and `threading.Lock` for synchronization, which help manage resources efficiently. We also delved into different methods for defining custom context managers, from the traditional class-based approach with `__enter__` and `__exit__` methods to the more concise `@contextmanager` decorator. We touched on advanced tools like `ExitStack` and `AsyncExitStack` for dynamic resource management and the `ContextDecorator` class, which allows context managers to be used as decorators, enhancing code modularity and reusability. Throughout this chapter, we’ve seen how context managers can simplify resource management, making our code cleaner, more readable, and more reliable by ensuring proper resource cleanup even in the face of errors.
