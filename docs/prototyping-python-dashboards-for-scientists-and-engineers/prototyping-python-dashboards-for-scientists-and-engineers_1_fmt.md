# 第 8 章 将项目部署为 Unix 服务

为了与 Flask 协同工作，我们需要修改 `app` 实例，如图 8-6 所示。其基本思路是创建一个名为“server”的 Flask 实例，并由 Dash 应用实例使用。

***图 8-6.** 在 `atads.py` 中，修改 `app` 实例以与 Flask 协同工作*

因此，在我们的 DASH 应用程序中，我们将使用 `server` 代替 `app`，并在我们的 `wsgi.py` 文件中，将第一行改为导入 `server` 而非 `app`，并执行 `server.run()` 而非 `app.run()` ——参见图 8-7。

***图 8-7.** 用于我们 Dash 应用的 `wsgi.py` 文件使用 `server` 而非 `app`，因为 `app` 的含义不同；在 `atads.py` 中，`server` 是 Flask 实例，而 `app` 是 Dash 实例。*

要使用 Flask 运行我们的软件，请执行：

```
flask --app atads run --host=0.0.0.0 --port 8050
```

然后我们将在 8050 端口看到仪表盘。

要使用 gunicorn，请执行：

```
gunicorn --bind 0.0.0.0:5000 atads:server
```

![](img/index-155_1.png)