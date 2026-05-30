# ... 但直到第 11 章才会涉及。

```python
if todo_format.match(line):
    task = todo_format.match(line)
    label, desc = task.groups(1)
    todo_text = """
{4!s} {2!s}: {0!s} line {1!s}
*** {3} ***
""".format(filename, line_no, label, desc, Now)
    print(todo_text)
```

Download at WoweBook.Com

## 第 7 章 ■ 文本处理