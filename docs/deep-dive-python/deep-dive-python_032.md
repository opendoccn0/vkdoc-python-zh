# 文件：src/sentry/_importchecker.py
def emit_ascii_tree(filename):
dependencies: dict[str, set[str]] = {}
for from_name, to_name in observations:
dependencies.setdefault(from_name, set()).add(to_name)
indentation = 0
def _write_dep(f: IO[str], name: str, seen: dict[str, int]) -> None:
nonlocal indentation  # (1) 变量 `indentation` 被声明为非局部
marker = f"{indentation:02}"
children = dependencies.get(name) or set()
if name in seen:
count = seen[name]
seen[name] = count + 1
f.write(f"{'  ' * indentation}-{marker} {name} ({count})\n")
return
seen[name] = 1
f.write(f"{'  ' * indentation}-{marker} {name}:\n")
indentation += 1
for child in sorted(children):
_write_dep(f, child, seen=seen) # (3)
indentation -= 1
seen: dict[str, int] = {}
with open(filename, "w") as f:
for name in import_order:
_write_dep(f, name, seen=seen) # (2)
top_n = sorted(seen.items(), key=lambda x: x[1], reverse=True)
f.write("\nTop dependencies:\n")
for name, count in top_n[:30]:
f.write(f"  - {name}: {count}\n")
```

在上面的代码中，`nonlocal` 关键字用于声明变量 `indentation` 不是 `_write_dep` 函数的局部变量。因此，当在 `_write_dep` 内部修改 `indentation` 时，该更改也会反映在外部函数 `emit_ascii_tree` 中。

这里使用 `nonlocal` 的目的是在多次递归调用 `_write_dep` 之间维护 `indentation` 的状态。在注释 `# (2)` 中可以看到，`_write_dep` 函数在循环中被多次调用。每次调用 `_write_dep` 都可以在递归调用子依赖之前增加缩进（如注释 `# (3)` 所示），或者在所有子依赖处理完毕后减少缩进，确保输出文件具有正确缩进的模块依赖树结构。如果不使用 `nonlocal`，则当前处理的缩进值会在 `_write_dep` 函数的生命周期结束后丢失，即每次单独执行后。

## 高阶函数

高阶函数是指接受一个或多个函数作为其参数或返回一个函数作为其结果的函数。在 Python 中，内置的 `map` 和 `filter` 函数就是高阶函数的例子。

### map

内置 `map` 的签名如下：

*   map(*function*, *iterable*, *iterables)

`map` 接受一个函数和一个可迭代对象作为其参数，并返回一个迭代器，该迭代器将函数应用于可迭代对象的每个成员，产生结果。

```
