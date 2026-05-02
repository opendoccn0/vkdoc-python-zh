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
