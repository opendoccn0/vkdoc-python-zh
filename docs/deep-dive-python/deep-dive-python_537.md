# 文件：jq/.github/workflows/website.yml
name: 更新网站
on:
push:
branches:
- master
paths:
- 'docs/**'
concurrency: website
permissions:
contents: write
jobs:
website:
runs-on: ubuntu-latest
steps:
- name: 检出代码
uses: actions/checkout@v4
with:
fetch-depth: 0
- name: 设置 Python
uses: actions/setup-python@v5
with:
python-version: '3.11'
cache: pipenv
- name: 安装 pipenv
run: pip install pipenv
- name: 安装依赖
run: pipenv sync
working-directory: docs
- name: 更新网站
run: scripts/update-website
- name: 提交更改
run: |
if ! git diff --quiet; then
git add --all
git config user.name 'github-actions[bot]'
git config user.email 'github-actions[bot]@users.noreply.github.com'
git commit -m '更新网站'
git push origin gh-pages
fi
```

在此，`pipenv` 使用 `sync` 命令来复制推送的环境依赖。



### `pdm`

`PDM` 是一款提供现代且易于管理依赖项和项目的工具。

*PDM 的关键特性*：

*   支持 PEP 621 项目元数据 (pyproject.toml)

*   生成锁定文件以实现确定性构建

*   支持虚拟环境管理

*PDM 基本用法*：

```
