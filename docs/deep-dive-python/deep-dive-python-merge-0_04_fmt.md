# 4. 日志记录

在前几章中，我们探讨了 Python 的核心数据结构，如列表、元组、集合和字典——帮助我们组织和操作数据的工具。现在，我们将重点从数据结构转移到理解如何使用日志记录实时监控程序的行为。

日志记录在软件开发中对于监控、调试和确保应用程序的可靠性至关重要。日志记录涉及记录程序执行期间的事件和数据，从而提供应用程序事件的记录。Python 的内置 `logging` 模块包含针对各种用例的强大工具。在接下来的几节中，我们将详细介绍 Python 的日志记录功能。

## 配置

Python 提供了多种配置日志行为的方法。我们可以使用一些日志配置函数，或者我们可以通过直接调用日志模块函数来设置必要的设置。

### 使用 logging.basicConfig

它简化了日志配置的初始设置。它允许我们指定基本的日志参数，如阈值日志级别、格式、要使用的输出流等。

以下是从 opencv 中 `basicConfig` 用法的示例：

```python
# 文件：opencv/modules/objc/generator/gen_objc.py
if __name__ == "__main__":

    # 初始化日志记录器
    logging.basicConfig(
        filename="gen_objc.log", format=None, filemode="w", level=logging.INFO
    )
    handler = logging.StreamHandler()
    handler.setLevel(os.environ.get("LOG_LEVEL", logging.WARNING))
    logging.getLogger().addHandler(handler)
```

Python 的 `logging.config` 模块允许通过模块中的 `FileConfig` 和 `DictConfig` 方法进行进一步配置。这些可以在更复杂的情况下利用。

### DictConfig

`DictConfig` 允许使用字典配置日志系统。它允许我们使用嵌套字典格式定义记录器、格式化程序、处理程序和过滤器。

以下是从 `locust`（一个负载测试库）中的示例，它使用基于字典的配置进行日志记录：

```python
# 文件：locust/log.py
import logging
import logging.config
...
def setup_logging(loglevel, logfile=None):
    loglevel = loglevel.upper()
    LOGGING_CONFIG = {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "default": {
                "format": f"[%(asctime)s] {HOSTNAME}/%(levelname)s/%(name)s: %(message)s",
            },
            "plain": {
                "format": "%(message)s",
            },
        },
        "handlers": {
            "console": {
                "class": "logging.StreamHandler",
                "formatter": "default",
            },
            "console_plain": {
                "class": "logging.StreamHandler",
                "formatter": "plain",
            },
            "log_reader": {"class": "locust.log.LogReader", "formatter": "default"},
        },
        "loggers": {
            "locust": {
                "handlers": ["console", "log_reader"],
                "level": loglevel,
                "propagate": False,
            },
            "locust.stats_logger": {
                "handlers": ["console_plain", "log_reader"],
                "level": "INFO",
                "propagate": False,
            },
        },
        "root": {
            "handlers": ["console", "log_reader"],
            "level": loglevel,
        },
    }
    if logfile:
        # 如果指定了文件，添加文件日志处理程序并设置 locust 和 root 记录器使用它
        LOGGING_CONFIG["handlers"]["file"] = {
            "class": "logging.FileHandler",
            "filename": logfile,
            "formatter": "default",
        }
        LOGGING_CONFIG["loggers"]["locust"]["handlers"] = ["file", "log_reader"]
        LOGGING_CONFIG["root"]["handlers"] = ["file", "log_reader"]
    logging.config.dictConfig(LOGGING_CONFIG)
```

使用字典配置允许在运行时动态更新配置。它还允许我们使用类似 JSON（JavaScript 对象表示法）的格式定义配置，这些格式可以转换为字典。

### FileConfig

`FileConfig` 允许使用符合 Python 的 configparser 文件格式的配置文件配置日志系统。

以下是从 *amazon-redshift-utils* 中的代码，它使用基于文件的配置：

```ini
# 文件：amazon-redshift-utils/src/UserLastLogin/config/logging.conf
[loggers]
keys=root

[handlers]
keys=stream_handler

[formatters]
keys=formatter

[logger_root]
level=INFO
handlers=stream_handler

[handler_stream_handler]
class=StreamHandler
level=INFO
formatter=formatter
args=(sys.stdout,)

[formatter_formatter]
format=%(asctime)s %(levelname)-5s %(message)s
#format=%(asctime)s %(levelname)-5s %(module)-20s %(funcName)-15s %(message)s
```

代码中指定了文件路径以根据配置设置日志记录：

```python
# 文件：amazon-redshift-utils/src/UserLastLogin/lib/utils.py
...
import logging.config
logging.config.fileConfig("config/logging.conf")
logger = logging.getLogger()
```

基于文件的配置有助于在不更改代码的情况下更新日志记录配置。

### 日志级别

日志级别表示日志消息的严重性或重要性。它们有助于过滤日志消息，以便只记录和监控相关信息。默认的日志级别包括：

1.  `DEBUG`：用于在开发期间有用的详细诊断信息。*示例*：跟踪变量值或函数调用，以在开发期间调试问题。

2.  `INFO`：报告在正常操作期间发生的事件。*示例*：记录服务的成功启动或关闭，以监控应用程序的状态。

3.  `WARNING`：表示可能存在的问题或重要事件，可能不是立即关键的，但需要关注。*示例*：当使用已弃用的函数或 API 调用时间超过预期时发出通知。

4.  `ERROR`：记录发生问题时阻止应用程序部分正确运行的日志。*示例*：捕获文件加载失败或无法建立数据库连接时的异常或错误。

5.  `CRITICAL`：保留用于需要立即关注的严重错误条件。*示例*：在系统故障或数据损坏需要立即干预以防止应用程序完全失败时发出警报。

日志级别具有相关的数值，用于确定其严重性并控制是否根据指定的阈值记录消息。以下是日志级别及其对应的数值：

*   `DEBUG`：10
*   `INFO`：20
*   `WARNING`：30
*   `ERROR`：40
*   `CRITICAL`：50

日志系统将每个日志消息级别的数值与为记录器或处理程序设置的阈值级别进行比较。只有当消息级别大于或等于阈值时，才会记录日志消息。这些数值在需要在我们应用程序中定义自定义日志级别时非常有用。

此外，还有一个 `logging.NOTSET` 级别（数值为 0），它在没有设置特定级别时作为记录器和处理程序的默认级别。它表示没有为记录器或处理程序设置特定日志级别，允许它们从其父记录器继承级别。

以下是从 Zulip（一个开源的 Slack 替代品）中摘录的代码片段，展示了各种日志级别的使用：

```python
# 文件：zulip/zerver/management/commands/process_queue.py
class ThreadedWorker(threading.Thread):
    def __init__(self, queue_name: str, logger: logging.Logger) -> None:
        ...
    @override
    def run(self) -> None:
        with configure_scope() as scope, log_and_exit_if_exception(
            self.logger, self.queue_name, threaded=True
        ):
            worker = get_worker(self.queue_name, threaded=True)
            worker.setup()
            logging.debug("starting consuming %s", self.queue_name)
            worker.start()
```

在此，使用调试级别记录了正在消费队列的工作者的状态。由于这些日志对于监控应用程序不是关键的，并且仅对开发人员调试问题有用，因此使用了调试级别。

```python
# 文件：zulip/zerver/apps.py
def flush_cache(sender: Optional[AppConfig], **kwargs: Any) -> None:
    logging.info("Clearing memcached cache after migrations")
    cache.clear()
```

在此，使用 `info` 级别记录了程序按预期工作的消息。在这种情况下，在缓存迁移后记录了 info 消息。

```python
# 文件：zulip/zerver/views/auth.py
@log_view_func
def log_into_subdomain(request: HttpRequest, token: str) -> HttpResponse:
    # The tokens are intended to have the same format as API keys.
    if not has_api_key_format(token):
        logging.warning("log_into_subdomain: Malformed token given: %s", token)
        return HttpResponse(status=400)
```

日志消息使用 `warning` 级别来提醒开发人员有关使用格式错误的令牌。

```python
# 文件：zulip/zerver/views/zephyr.py
def webathena_kerberos_login(
    request: HttpRequest,
    user_profile: UserProfile,
    cred: Optional[str] = REQ(default=None),
) -> HttpResponse:
    ...
    if settings.PERSONAL_ZMIRROR_SERVER is None:
        logging.error(
            "PERSONAL_ZMIRROR_SERVER is not properly configured", stack_info=True
        )
        raise JsonableError(_("We were unable to set up mirroring for you"))
```

在此，使用 `error` 级别表示由于配置问题，函数无法成功执行。

```bash
# 文件：zulip/scripts/lib/check-database-compatibility
if os.path.exists("/etc/init.d/postgresql") and os.path.exists("/etc/zulip/zulip.conf"):
    postgresql_version = int(
        get_config(get_config_file(), "postgresql", "version", "0")
    )
    if postgresql_version == 0:
        ...
    elif postgresql_version != django_pg_version:
        logging.critical(
            "PostgreSQL version mismatch: %d (running) vs %d (configured)",
            django_pg_version,
            postgresql_version,
        )
        ...
        sys.exit(1)
```

在此，当应用程序无法继续并退出执行时，使用关键级别。

### 使用 logging.error 与 logging.exception

`logging.error` 和 `logging.exception` 都用于记录错误消息（`ERROR` 日志级别）。它们之间的区别在于，`logging.error` 仅写入简单的错误消息，而 `logging.exception` 则捕获与指定错误消息一起的异常信息并将它们记录下来。

```python
import logging
try:
    result = 10 / 0
except ZeroDivisionError:
    logging.error("An error occurred")
    """
    ERROR:root:An error occurred
    """
    logging.exception("Exception occurred")
    """
    ERROR:root:Exception occurred
    Traceback (most recent call last):
      File "../file.py", line 4, in <module>
        result = 10 / 0
              ~~~^~~
    ZeroDivisionError: division by zero
    """
```

可以看到，`logging.exception` 自动将跟踪信息添加到日志中。应在 `except` 块中使用 `logging.exception` 来捕获和记录异常详细信息。

## 记录器

Python 中 `logging.Logger` 类是记录事件的接口。它提供用于在不同严重级别记录消息的方法，并管理整体记录流程。

*logging.Logger 的属性*：

1.  `name`：
    *   记录器的名称。用于标识记录器，通常是层次结构的（例如，“module.submodule”）。

2.  `level`：
    *   记录器的阈值级别（低于此级别的消息将被忽略）。

3.  `parent`：
    *   层次结构中的父记录器。

4.  `propagate`：
    *   一个布尔值，表示是否应将日志消息传递给父记录器。默认为 `True`。

5.  `handlers`：
    *   附着到记录器的处理程序列表。

6.  `disabled`：
    *   一个布尔值，表示是否禁用记录器。当 `True` 时，记录器将不会处理任何消息。

这些属性控制日志消息的行为、输出和管理，通常使用 `Logger` 类的方法进行访问和修改。

Python 的 logging 模块中的 `logging.getLogger(name)` 函数用于创建或检索记录器实例。如果已存在具有指定名称的记录器，则 `getLogger` 返回现有的记录器。如果没有提供名称，则返回根记录器。

*创建记录器对象*：

可以通过直接实例化 Logger 类并指定必要的属性（如名称和阈值级别）来创建记录器对象：

```python
logger = logging.Logger('main_logger', level='DEBUG')
```

以下用法创建了一个具有当前模块名称的新记录器。这允许进行模块特定的记录器配置，以及更容易地识别日志消息：

```python
logger = logging.Logger(__name__)
```

还可以使用 `getLogger` 创建记录器对象（或检索如果已存在）：

```python
LOGGER: Final[logging.Logger] = logging.getLogger(__package__)
```

在此，`getLogger` 检索或创建了一个名为当前包的记录器。这可以用于确保整个包中记录器配置的一致性。

## 格式化器

格式化器决定了日志记录属性如何在最终输出中呈现。它们允许自定义消息格式，包括时间戳、日志级别、记录器名称和实际的日志消息。

以下代码片段显示了 `pytorch` 库使用的格式化器：

```python
# 文件：torch/distributed/checkpoint/_dedup_tensors.py
def init_logger() -> logging.Logger:
    logger = logging.getLogger(__name__)
    level = logging.INFO
    logger.setLevel(level)
    console = logging.StreamHandler()
    formatter = logging.Formatter(
        "%(asctime)s %(filename)s:%(lineno)s %(levelname)s p:%(processName)s t:%(threadName)s: %(message)s"
    )
    console.setFormatter(formatter)
    console.setLevel(level)
    logger.addHandler(console)
    logger.propagate = False
    return logger
logger = init_logger()
```

此处使用的格式化器包括以下信息：

*   `%(asctime)s`: 日志消息生成的时间戳
*   `%(filename)s`: 执行日志调用时的文件名
*   `%(lineno)s`: 执行日志调用时的文件行号
*   `%(levelname)s`: 日志级别（例如，`INFO`、`DEBUG`、`ERROR`）
*   `p:%(processName)s`: 生成日志消息的进程名称（前缀为“p：”）
*   `t:%(threadName)s`: 生成日志消息的线程名称（前缀为“t：”）
*   `%(message)s`: 实际的日志消息

以下是一个使用此格式化器生成的示例日志输出：

```
2024-05-20 15:45:12,555 _dedup_tensors.py:25 INFO p:MainProcess t:MainThread: Deduplication process started successfully.
```

在以下 `pupy` 的代码片段中，根据使用的日志处理器选择了不同的格式化器：

```python
# 文件：pupy/pupysh.py
if __name__ == "__main__":
    ...
    root_logger = logging.getLogger()
    if args.logfile:
        logging_stream = logging.FileHandler(args.logfile)
        logging_stream.setFormatter(
            logging.Formatter(
                "%(asctime)-15s|%(levelname)-5s|%(relativeCreated)6d|%(threadName)s|%(name)s| %(message)s"
            )
        )
    else:
        logging_stream = logging.StreamHandler()
        logging_stream.setFormatter(logging.Formatter("%(asctime)-15s| %(message)s"))
        logging_stream.setLevel(logging.DEBUG)
```

考虑到附加到 `FileHandler` 的格式化器，它可以分解为以下组件：

*   `%(asctime)-15s`: 日志消息生成的时间戳，左对齐并填充到 15 个字符
*   `%(levelname)-5s`: 日志级别（例如，`INFO`、`DEBUG`、`ERROR`），左对齐并填充到五个字符
*   `%(relativeCreated)6d`: 自日志模块加载以来经过的时间（以毫秒为单位），右对齐并填充到六个字符
*   `%(threadName)s`: 生成日志消息的线程名称
*   `%(name)s`: 生成日志消息的记录器名称
*   `%(message)s`: 实际的日志消息

格式化器的示例日志消息如下：

```
2024-05-20 19:19:17,159|INFO |  1234|MainThread|root| Process started successfully.
```

上述示例使用 `printf` 样式格式化来结构化日志消息。还有其他格式化样式可用，例如 `str.format`，可以在格式化器的构造函数中指定。

## 处理器

处理器是确定日志消息输出位置的组件。它们可以将日志消息路由到所需的目的地，如控制台、文件等。

内置处理器的示例包括：

*   `FileHandler`: 将日志消息写入文件
*   `NullHandler`: 丢弃所有日志消息
*   `WatchedFileHandler`: 与 `FileHandler` 类似，但会监视文件更改并在需要时重新打开它
*   `BaseRotatingHandler`: 可以根据大小或时间自动旋转日志文件的处理器的基类
*   `SocketHandler`: 通过网络套接字发送日志消息
*   `DatagramHandler`: 与 `SocketHandler` 类似，但使用 `UDP` 进行基于数据报的消息
*   `SysLogHandler`: 将日志消息发送到 `syslog` 服务器
*   `NTEventLogHandler`: 将日志消息写入 `Windows NT` 事件日志（仅在 `Windows` 上可用）
*   `MemoryHandler`: 在内存中存储日志消息
*   `HTTPHandler`: 通过 `HTTP` 请求发送日志消息
*   `QueueHandler`: 将日志消息放入队列以进行异步处理

在接下来的部分中，我们将探讨一些常见的内置处理器以及自定义处理器的设计。

### SMTPHandler

Python 的 `logging.handlers` 模块中的 `SMTPHandler` 类用于通过 `SMTP`（简单邮件传输协议）发送日志消息，这是发送电子邮件所使用的协议。

以下来自 *flaskbb* 的代码显示了创建并配置 `SMTPHandler` 实例以发送电子邮件：

```python
# 文件：flaskbb/app.py
def configure_mail_logs(app, formatter):
    from logging.handlers import SMTPHandler
    formatter = logging.Formatter("%(asctime)s %(levelname)-7s %(name)-25s %(message)s")
    mail_handler = SMTPHandler(
        app.config["MAIL_SERVER"],
        app.config["MAIL_DEFAULT_SENDER"],
        app.config["ADMINS"],
        "application error, no admins specified",
        (app.config["MAIL_USERNAME"], app.config["MAIL_PASSWORD"]),
    )
    mail_handler.setLevel(logging.ERROR)
    mail_handler.setFormatter(formatter)
    app.logger.addHandler(mail_handler)
```

传递给 `SMTPHandler` 初始化的参数如下：

*   `mailhost`: 用于发送电子邮件的邮件服务器的地址。此处为 `app.config["MAIL_SERVER"]`。
*   `fromaddr`: 电子邮件将发送的电子邮件地址。
*   `toaddrs`: 电子邮件的收件人列表。从配置值 `app.config["ADMINS"]` 中获取。
*   `subject`: 电子邮件的主题行。
*   `credentials`: 如果指定，这应是一个形式为（用户名，密码）的元组，用于在发送电子邮件时使用的账户。此处传递了邮件用户名和密码配置变量，以元组的形式。

`SMTPHandler` 可以在需要通过电子邮件通知任何错误发生时使用，如上所示。`configure_mail_logs` 函数将在应用程序初始化过程中调用，以将处理器添加到应用程序记录器。

### StreamHandler

`StreamHandler` 将日志消息写入流（可以是文件对象或任何支持 `write()` 和 `flush()` 方法的对象）。

以下来自 *ray* 的代码片段显示了如何使用 `sys.stderr` 作为流的 `StreamHandler`：

```python
# 文件：ray/release/ray_release/logger.py
import logging
import sys
logger = logging.getLogger()
logger.setLevel(logging.INFO)
def add_handlers(logger: logging.Logger):
    handler = logging.StreamHandler(stream=sys.stderr)
    formatter = logging.Formatter(
        fmt="[%(levelname)s %(asctime)s] %(filename)s: %(lineno)d  %(message)s"
    )
    handler.setFormatter(formatter)
    logger.addHandler(handler)
if not logger.hasHandlers():
    add_handlers(logger)
```

`sys.stderr` 是标准错误流，用于错误消息的输出。每当将日志消息传递给记录器时，它将由此处理器处理，并以指定的格式输出到标准错误流。

## 日志轮转和定时文件处理器

日志轮转是一种帮助管理由系统生成的日志文件的过程。它通过在日志文件达到一定大小或年龄时重命名和移动日志文件来实现。这有助于防止日志文件消耗过多的磁盘空间，这可能导致系统崩溃或性能下降。

### RotatingFileHandler

`RotatingFileHandler` 类来自 `logging.handlers`，可用于实现日志轮转。该类确保输出被导向磁盘上的日志文件。当日志文件达到一定大小时，它将被关闭，并打开一个新的日志文件进行输出。

以下是从 *griddb* 中使用的 `RotatingFileHandler` 的示例，用于管理日志输出：

```python
# 文件：griddb/bin/log.py
...
def logger(binfile, level):
    logdir = os.environ["GS_LOG"]
    filebase = os.path.basename(binfile)
    logFile = os.path.join(logdir, filebase + ".log")
    log = logging.getLogger()
    handler = logging.handlers.RotatingFileHandler(
        logFile, maxBytes=(5 * 1024 * 1024), backupCount=10
    )
    handler.setFormatter(
        logging.Formatter(
            "%(asctime)s [%(process)d] [%(levelname)s] %(funcName)s(%(lineno)d) %(message)s"
        )
    )
    log.addHandler(handler)
    log.setLevel(level)
    return log
```

在这段代码中，`RotatingFileHandler` 使用日志文件名、最大日志文件大小（本例中为 5MB）和备份计数 10 进行初始化。这意味着当当前日志文件达到 5MB 时，它将被关闭，并打开一个新的日志文件。旧日志文件将作为备份保留。这个过程将重复进行，直到有十个备份文件。当有十个备份文件且当前日志文件达到 5MB 时，最旧的备份文件将被删除，当前日志文件将被关闭并保留作为新的备份文件。

### TimedRotatingFileHandler

`TimedRotatingFileHandler` 用于创建在特定时间间隔轮转（即创建新的日志文件）的日志文件。

```python
# 文件：luigi/luigi/process.py
def get_log_format():
    return "%(asctime)s %(name)s[%(process)s] %(levelname)s: %(message)s"
def get_spool_handler(filename):
    handler = logging.handlers.TimedRotatingFileHandler(
        filename=filename,
        when="d",
        encoding="utf8",
        backupCount=7,  # 保留一周的历史日志
    )
    formatter = logging.Formatter(get_log_format())
    handler.setFormatter(formatter)
    return handler
```

以下是 `TimedRotatingFileHandler` 中使用的参数的分解：

*   `filename`：这是日志文件的名称。日志将被写入此文件，直到轮转文件的时间到来。
*   `when`：此参数确定日志文件轮转的频率。在这种情况下，“d”表示每天轮转一次。
*   `encoding`：这是写入文件时使用的编码。在这种情况下，使用“utf8”。
*   `backupCount`：这是要保留的备份文件数量。在这种情况下，保留七个备份文件，这意味着保留一周的日志。

### Custom Handlers

我们可以定义自定义日志处理程序，以满足超出内置处理程序提供的自定义日志需求。这是通过从 `logging.Handler` 基类继承并重写方法（如 `emit`，它控制日志记录的输出）来完成的。

以下是从 `autogpt` 中的示例，它定义了 `TTSHandler`，该处理程序将日志消息发送到文本到语音引擎：

```python
# 文件：autogpts/autogpt/autogpt/logs/handlers.py
class TTSHandler(logging.Handler):
    """将消息输出到配置的 TTS 引擎（如果有）"""
    def __init__(self, config: TTSConfig):
        super().__init__()
        self.config = config
        self.tts_provider = TextToSpeechProvider(config)
    def format(self, record: logging.LogRecord) -> str:
        if getattr(record, "title", ""):
            msg = f"{getattr(record, 'title')} {record.msg}"
        else:
            msg = f"{record.msg}"
        return remove_color_codes(msg)
    def emit(self, record: logging.LogRecord) -> None:
        if not self.config.speak_mode:
            return
        message = self.format(record)
        self.tts_provider.say(message)
```

这里重写的函数是：

1.  `format` 方法：它格式化日志记录。在这种情况下，如果日志记录有一个 `title` 属性，它将 `title` 预先附加到消息上。使用 `remove_color_codes` 函数从消息中删除任何颜色代码。
2.  `emit` 方法：它负责输出日志记录。在这种情况下，如果 `config` 中的 `speak_mode` 未启用，则返回而不执行任何操作。否则，它格式化日志记录并将格式化后的消息传递给文本到语音引擎的 `say` 方法，该引擎将朗读日志消息。

## LogRecord

`LogRecord` 是由日志系统用来表示正在被记录的事件的对象。它包含与事件相关的所有信息，例如消息、日志级别、时间戳、文件名等。它由日志方法（如 `debug`、`info` 等）自动创建。

以下是从 `waflib` 中的代码示例，它使用 `LogRecord` 的各种属性（传递给处理程序的 `emit` 方法）来修改日志处理行为：

```python
# 文件：waflib/Logs.py
class log_handler(logging.StreamHandler):
    """根据严重级别将消息发送到 stderr/stdout"""
    def emit(self, record):
        """
        将功能委托给 :py:meth:`waflib.Log.log_handler.emit_override`
        """

        # 默认实现
        try:
            try:
                self.stream = record.stream
            except AttributeError:
                if record.levelno >= logging.WARNING:
                    record.stream = self.stream = sys.stderr
                else:
                    record.stream = self.stream = sys.stdout
            self.emit_override(record)
            self.flush()
        except (KeyboardInterrupt, SystemExit):
            raise
        except:  # from the python library -_-
            self.handleError(record)
```

`LogRecord` 通常由各种日志操作自动创建。如上所示，它作为 `record` 参数传递给处理程序的 `emit` 方法。可以访问 `LogRecord` 的各种属性，如 `levelno` 和 `stream`，以获取元信息或修改以自定义其行为，如上所示。

## 过滤器

过滤器可以应用于记录器和处理器，以进一步自定义日志行为。它们允许对日志输出进行细粒度控制，根据特定标准包括或排除日志记录。

可以通过从 `logging.Filter` 继承并重写其 `filter` 方法来创建自定义过滤器类。`filter` 方法使用日志记录作为参数调用，如果记录需要被处理则返回 `True`，如果记录应该被丢弃则返回 `False`。

以下是从 `discord.py` 的代码中，通过继承 `logging.Filter` 类创建的自定义过滤器类 `NitpickFileIgnorer`：

```python
# 文件：discord.py/docs/extensions/nitpick_file_ignorer.py
import logging
from sphinx.application import Sphinx
from sphinx.util import logging as sphinx_logging

class NitpickFileIgnorer(logging.Filter):
    def __init__(self, app: Sphinx) -> None:
        self.app = app
        super().__init__()

    def filter(self, record: sphinx_logging.SphinxLogRecord) -> bool:
        if getattr(record, "type", None) == "ref":
            return (
                record.location.get("refdoc")
                not in self.app.config.nitpick_ignore_files
            )
        return True

def setup(app: Sphinx):
    app.add_config_value("nitpick_ignore_files", [], "")
    f = NitpickFileIgnorer(app)
    sphinx_logging.getLogger("sphinx.transforms.post_transforms").logger.addFilter(f)
    return {"parallel_read_safe": True}
```

在 `NitpickFileIgnorer` 的 `filter` 方法中，它检查记录的 `type` 属性是否为 `"ref"`。如果是，它检查 `record.location` 的 `refdoc` 属性是否不在 Sphinx 应用程序的 `nitpick_ignore_files` 列表中。只有当记录不在忽略文件列表中时，日志记录才会通过过滤器。

以下是从 `mlflow` 的代码中定义的 `LoggerMessageFilter`，它用于根据正则表达式模式过滤掉指定模块的日志消息：

```python
# 文件：mlflow/utils/logging_utils.py
class LoggerMessageFilter(logging.Filter):
    def __init__(self, module: str, filter_regex: re.Pattern):
        super().__init__()
        self._pattern = filter_regex
        self._module = module

    def filter(self, record):
        if record.name == self._module and self._pattern.search(record.msg):
            return False
        return True

@contextlib.contextmanager
def suppress_logs(module: str, filter_regex: re.Pattern):
    """
    上下文管理器，用于抑制匹配指定正则表达式的指定模块的日志消息。这对于抑制与当前测试无关的第三方库的预期日志消息非常有用。
    """
    logger = logging.getLogger(module)
    filter = LoggerMessageFilter(module=module, filter_regex=filter_regex)
    logger.addFilter(filter)
    try:
        yield
    finally:
        logger.removeFilter(filter)
```

在这里重写的 `filter` 方法检查记录的名称是否与指定的模块匹配，以及记录中的消息是否匹配正则表达式模式。如果两个条件都满足，则方法返回 `False`，表示应该抑制日志消息。

`suppress_logs` 函数是一个上下文管理器，它使用此过滤器来抑制匹配指定正则表达式的指定模块的日志消息。当上下文管理器进入时，它获取指定模块的记录器，创建一个新的 `LoggerMessageFilter` 实例，并添加过滤器到记录器。

## 日志适配器

`LoggerAdapter` 允许我们在不修改应用程序的主要日志逻辑的情况下添加上下文信息到日志记录。它包装一个记录器，并使用额外的上下文（通常作为额外的关键字参数）补充日志记录。这对于添加用户 ID、会话 ID 或任何其他上下文数据到日志消息非常有用。

通过子类化 `logging.LoggerAdapter` 类并重写 `process` 方法来设计日志适配器。

以下是从 `mkdocs` 的代码片段，它定义了一个 `PrefixedLoggerAdapter`，它为每个日志消息添加一个前缀：

```python
# 文件：mkdocs/plugins.py
class PrefixedLogger(logging.LoggerAdapter):
    """一个添加前缀的日志适配器。"""
    def __init__(self, prefix: str, logger: logging.Logger) -> None:
        """
        初始化日志适配器。
        参数：
            prefix：在每条消息前插入的字符串。
            logger：记录器实例。
        """
        super().__init__(logger, {})
        self.prefix = prefix

    def process(self, msg: str, kwargs: MutableMapping[str, Any]) -> tuple[str, Any]:
        """
        处理消息。
        参数：
            msg：消息：
            kwargs：剩余的参数。
        返回：
            处理后的消息。
        """
        return f"{self.prefix}: {msg}", kwargs
```

添加前缀是在初始化 `PrefixedLogger` 实例时传递的。

这可以按照以下代码片段使用，替换默认记录器：

```python
import logging
logger = logging.getLogger(__name__)
prefixed_logger = PrefixedLogger("MyPrefix", logger)
prefixed_logger.info("这是一个信息消息")
```

适配器产生的日志输出将包括每个日志消息前添加的前缀，如下所示：

```
MyPrefix: 这是一个信息消息
```

来自 Nvidia 的 `Digits` 库使用 `JobIdLoggerAdapter`，如下面的代码片段所示，以增强日志消息中的作业 ID：

```python
# 文件：digits/log.py
class JobIdLoggerAdapter(logging.LoggerAdapter):
    """
    接受一个可选的关键字参数：'job_id'
    您可以使用以下两种方式使用它：
    1. 在类初始化时
        adapter = JobIdLoggerAdapter(logger, {'job_id': job_id})
        adapter.debug(msg)
    2. 在方法调用时
        adapter = JobIdLoggerAdapter(logger, {})
        adapter.debug(msg, job_id=id)
    """
    def process(self, msg, kwargs):
        if "job_id" in kwargs:
            if "extra" not in kwargs:
                kwargs["extra"] = {}
            kwargs["extra"]["job_id"] = " [%s]" % kwargs["job_id"]
            del kwargs["job_id"]
        elif "job_id" in self.extra:
            if "extra" not in kwargs:
                kwargs["extra"] = {}
            kwargs["extra"]["job_id"] = " [%s]" % self.extra["job_id"]
        return msg, kwargs
```

重写的 `process` 方法检查在日志方法的 `kwargs` 中是否有 `job_id` 或在初始化期间在 `extra` 字典中。如果找到 `job_id`，它将添加到 `kwargs` 的 `extra` 字典中，然后格式化器可以使用它将 `job_id` 添加到日志记录中。这可以用于从日志输出中跟踪特定的作业。

## 日志传播

在 Python 日志记录中，传播指的是日志消息在记录器层次结构中传播的能力。记录器以树状结构组织，根记录器位于顶部。默认情况下，记录器的消息会发送到它自己的处理程序，然后“传播”到层次结构的上层。这意味着其父记录器（以及可能一直传播到根记录器的所有记录器）也有机会使用它们自己的处理程序来处理该消息。日志传播会一直向上传播到记录达到根记录器或设置 `propagate` 为 `False` 的记录器。

```python
import logging

# 定义父记录器的处理程序和记录器
handler = logging.StreamHandler()
handler.setLevel(logging.WARNING)  # 为父记录器设置较高的级别。
handler.setFormatter(
    logging.Formatter("父记录器| %(name)-20s |%(levelname)-5s| %(message)s")
)
root_logger = logging.getLogger("myapp")
root_logger.addHandler(handler)

# 定义子模块的处理程序和记录器
child_handler = logging.StreamHandler()
child_handler.setFormatter(
    logging.Formatter("子记录器 | %(name)-20s |%(levelname)-5s| %(message)s")
)
child_logger = logging.getLogger("myapp.childmodule")
child_logger.addHandler(child_handler)
child_logger.setLevel(logging.DEBUG)
child_logger.debug("这是一个调试消息。")
child_logger.info("这是一个信息消息。")
child_logger.warning("这是一个警告消息。")
```

在上面的日志片段中，定义了两个记录器：一个父记录器（`myapp`）和一个子记录器（`myapp.childmodule`）。父记录器被设置为仅处理 `WARNING` 级别或以上的消息，而子记录器被设置为处理所有级别的消息，包括 `DEBUG`、`INFO` 和 `WARNING`。

当通过子记录器记录消息时，它首先由子记录器的处理程序处理，该处理程序格式化和输出消息。之后，由于 Python 日志模块中所有记录器的默认设置 `propagate = True`，消息也会传播到父记录器。然后，如果消息的级别为 `WARNING` 或以上，父记录器会处理该消息。

输出中我们可以看到，子记录器的调试和信息消息没有被父记录器处理，因为它们的级别低于 `WARNING`。然而，子记录器的警告消息被子记录器和父记录器都处理了。

将 `child_logger.propagate = False` 设置为 `False` 会阻止消息达到父记录器。这意味着如果此行被添加到代码中，则无论消息级别如何，只有子记录器会处理消息。

## 日志流程

以下是对整个日志过程的总结，整合了我们讨论的概念。

### 记录器流程

1.  **日志调用**：在用户代码中调用日志调用，例如 `logger.info(...)`。
2.  **记录器启用检查**：记录器检查它是否启用了调用特定日志级别的功能。如果没有启用，则过程停止。
3.  **创建 LogRecord**：如果记录器启用了日志级别，则创建一个 `LogRecord` 来保存日志消息和相关元数据。
4.  **附加到记录器的过滤器**：记录器检查是否有任何过滤器拒绝 `LogRecord`。如果过滤器拒绝它，则过程停止。
5.  **传递给处理程序**：如果 `LogRecord` 通过过滤器检查，则将其传递给当前记录器的处理程序。
6.  **处理程序流程启动**：启动处理程序流程，其中 `LogRecord` 被传递给处理程序。

### 处理程序流程

1.  **处理程序启用检查**：处理程序检查它是否启用了 `LogRecord` 的级别。如果没有启用，则过程停止。
2.  **附加到处理程序的过滤器**：处理程序检查是否有任何过滤器拒绝 `LogRecord`。如果过滤器拒绝它，则过程停止。
3.  **发出**：如果 `LogRecord` 通过过滤器检查，则处理程序发出日志记录，包括格式化和输出日志消息。

### 记录器传播

1.  **`propagate` 检查**：在将 `LogRecord` 传递给其处理程序后，记录器检查 `propagate` 属性是否设置为 `True`。
2.  **父记录器检查**：如果 `propagate` 为 `True`，记录器检查是否存在父记录器。
3.  **设置记录器为父记录器**：如果存在父记录器，则当前记录器设置为它的父记录器，并从将 `LogRecord` 传递给当前记录器处理程序的这个步骤重复过程。
4.  **流程结束**：如果没有父记录器，则过程停止。

此流程确保日志消息在输出到目标之前被有效地处理、过滤和正确格式化。

## 库中的日志记录

应用程序负责配置日志记录。库应仅创建记录器，并将配置任务留给应用程序。这种责任分离确保库的日志记录可以轻松集成到任何应用程序的日志系统中。

如果我们正在开发一个将被他人用于其应用程序的库，有一些事情需要注意：

*   **使用 `__name__` 为记录器**：使用模块的 `__name__` 创建记录器，以确保每个模块都有唯一的记录器。这有助于区分来自库不同部分的日志。
*   **避免添加处理程序**：配置日志记录（添加处理程序、格式化和过滤器）应该是应用程序开发者的责任。作为库开发者，你应该避免向你的记录器添加处理程序。相反，附加一个 `NullHandler` 以防止“未找到处理程序”警告，并将配置留给应用程序。

## 结论

我们已经探讨了 Python 日志系统的各个组件，并涵盖了它们的交互，从创建日志记录到通过处理程序输出。

1.  `记录器`：用于生成日志消息的主要对象。它们有名称，并且可以附加多个处理程序。

2.  `LogRecord`：包含有关日志事件所有信息的对象，例如消息、级别和时间戳。

3.  `格式化程序`：定义日志消息的结构和内容，使它们可读且一致。

4.  `过滤器`：通过允许或拒绝基于特定标准的日志记录来提供对哪些日志记录被处理的细粒度控制。

5.  `LoggerAdapter`：增强日志记录，添加额外的上下文信息。

6.  `日志处理程序`：将日志消息直接发送到各种目的地，如文件、控制台或外部系统。

7.  `日志传播`：通过记录器将生成的日志消息向上传递到其父记录器的机制，确保集中式日志控制。

这些组件协同工作，创建了一个健壮的日志系统。`记录器`发出`LogRecord`，根据配置的`格式化程序`进行格式化。然后，`过滤器`根据定义的标准决定是否将记录发送到任何`处理程序`。最后，`处理程序`将格式化的日志消息写入指定的目的地。