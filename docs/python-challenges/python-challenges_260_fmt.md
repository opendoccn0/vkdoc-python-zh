# 从三个变体中取最小值 + 1

`return 1 + min(insert_in_first, delete_in_first, change)`

## 验证

为了测试，你使用以下输入，它们展示了正确的功能：

```python
@pytest.mark.parametrize("value1, value2, expected",
                         [("Micha", "Michael", 2),
                          ("rapple", "tables", 4)])
def test_edit_distance(value1, value2, expected):
    result = edit_distance(value1, value2)
    assert result == expected
```

## 性能测试

你还想检查性能——因为只需要一个粗略的分类，这里不需要复杂的性能分析，但 `time.process_time()` 的精度已经足够：

```python
def main():
    inputs_tuples = [["Micha", "Michael"],
                     ["rapple", "tables"],
                     ["sunday-Morning", "saturday-Night"],
                     ["sunday-Morning-Breakfast", "saturday-Night-Party"]]

    # 第 7 章 高级递归
    for inputs in inputs_tuples:
        start = time.process_time()
        result = edit_distance(inputs[0], inputs[1])
        end = time.process_time()
        print(inputs[0] + " -> " + inputs[1] + " edits:", result)
        print("editDistance() took %.2f ms" % ((end - start) * 1000))
```

如果你（非常有）耐心地运行上述代码，你将得到大致如下的输出。实际上，我在几分钟后停止了最后一次计算，因此这里没有显示。

```
Micha -> Michael edits: 2
editDistance() took 0.26 ms
rapple -> tables edits: 4
editDistance() took 0.35 ms
sunday-Morning -> saturday-Night edits: 10
editDistance() took 137443.89 ms
```

两个输入差异越大，运行时间增长越显著。那么如何让它运行得更好呢？附加任务的解决方案展示了这一点。

## 附加题：使用记忆化优化编辑距离（★★★✩✩）

在本章开头，我描述了记忆化技术，并提到通常使用字典作为缓存——这里也是如此：

```python
def edit_distance_optimized(str1, str2):
    return __edit_distance_memo(str1.lower(), str2.lower(),
                                len(str1) - 1, len(str2) - 1, {})

def __edit_distance_memo(str1, str2, pos1, pos2, values):
```