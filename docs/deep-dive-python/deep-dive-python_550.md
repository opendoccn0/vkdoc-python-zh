# 初始化项目并管理依赖项
uv init                     # 生成 pyproject.toml
uv add fastapi              # 添加包
uv add pytest --dev         # 添加开发依赖项
uv remove requests          # 删除包
uv lock                     # 生成锁定文件
uv sync                     # 从锁定文件安装
```

以下是安装 requests 库后生成的 `uv.lock` 文件：

```
