# 将您的环境与编译后的需求同步
pip-sync requirements.txt
```

pip-tools 有助于弥合 pip 的简单性与更稳健的依赖项管理需求之间的差距。

以下是一个 `requirements.in` 文件示例：

```
flask
requests
```

当使用 `pip-compile` 编译时，它将生成以下 `requirements.txt` 文件：

```
#
