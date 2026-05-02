# 用于服务器测试
"httpx~=0.27.0",
"matplotlib~=3.9.2",
"pytest~=8.3.4",
"pytest-timeout~=2.3.1",
"pytest-codecov~=0.6.1",
"pytest-asyncio~=0.25.2",
]
[[tool.hatch.envs.test.matrix]]
python = ["3.9", "3.10", "3.11", "3.12"]
...
```

GitHub 动作文件使用孵化器的构建和发布命令来构建和上传包到 PyPI：

```
