# via flask
```

编译后的需求指定了我们的依赖项和传递依赖项的确切版本。这将帮助我们创建确定性的环境。

要删除软件包，我们可以从 `requirements.in` 文件中删除相同的条目，然后再次运行 `pip-compile`。当想要升级软件包版本时，可以使用 `pip-compile --upgrade`，这将切换到软件包的最新稳定版本。

以下是从 Microsoft 的 responsible-ai-toolbox 库中提取的 GitHub 动作工作流程文件，展示了在 CI/CD 环境中使用 pip-tools 的用法：

```
name: CI rai_core_flask
on:
push:
branches: [main]
jobs:
ci-rai-core-flask:
strategy:
