# 在提交 Subversion 事务之前，会调用预提交钩子。Subversion 通过调用名为 'pre-commit' 的程序（脚本、可执行文件、二进制文件等）来运行此钩子（此文件是模板），并使用以下顺序参数：

#

#

[1] REPOS-PATH（此仓库的路径）

#

[2] TXN-NAME（即将提交的事务名称）

#

