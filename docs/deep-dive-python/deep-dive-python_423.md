# 文件：transformers/benchmark/benchmark.py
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

```
with checkout_commit(repo, "abc123"):
