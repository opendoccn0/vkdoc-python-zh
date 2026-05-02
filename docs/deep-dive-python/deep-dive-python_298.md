# 为处理添加掩码的参考注释。
unprocessed_lines[reference_annotation_i] = reference_annotation_line
if not any(mask):  # 所有列都是空的。为块输出空行。
for line_index in unprocessed_lines:
processed_lines[line_index] = ""
else:
for line_index, unprocessed_line in unprocessed_lines.items():
prefix, _, alignment = unprocessed_line.rpartition(" ")
masked_alignment = "".join(
itertools.compress(alignment, mask)
)  # (1)
processed_lines[line_index] = f"{prefix} {masked_alignment}"
...
```

在代码中，`itertools.compress` 用于从特定文本格式中的序列表中删除空列。`mask` 列表是一个布尔掩码，其中每个位置对应于对齐中的列。如果一个列不为空（即，它至少包含一个非破折号字符），则 `mask` 列表中对应的位置为 `True`；否则，为 `False`。

带有 `itertools.compress` 的行（标记为 `(1)`）使用此 `mask` 来过滤对齐字符串。它只保留 `mask` 为 `True` 的位置处的字符，从而有效地删除空列。

## dropwhile

`itertools` 中的 `dropwhile` 函数接受两个参数：一个 `predicate` 和一个 `iterable`。它会在指定的 `predicate` 为真时从 `iterable` 的开始处删除元素。一旦 `predicate` 变为假，则返回其余元素，而不再进一步检查 `predicate`。

以下是从库 *skorch* 中的片段说明了 `dropwhile` 的用法：

```
