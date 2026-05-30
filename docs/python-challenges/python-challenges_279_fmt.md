# 再次尝试，但这两个字母都不属于结果

`lcs1 = __lcs__from_start_helper(str1, str2, pos1, pos2 + 1)`

`lcs2 = __lcs__from_start_helper(str1, str2, pos1 + 1, pos2)`

返回 `lcs1` 如果 `len(lcs1) > len(lcs2)` 否则 `lcs2`

## 第 7 章 高级递归

### 验证

为了测试，你使用以下输入，这些输入展示了正确的操作：

```python
@pytest.mark.parametrize("value1, value2, expected",
[("ABCE", "ZACEF", "ACE"),
("ABCXY", "XYACB", "AB"),
("ABCMIXCHXAEL", "MICHAEL", "MICHAEL")])
def test_lcs(value1, value2, expected):
    result = lcs(value1, value2)
    assert result == expected
```

在附带的项目中，为了完整性，你还测试了从开头确定 LCS 的变体（此处未显示）。

### 性能测试

同样，你需要关注性能。这里同样适用 `time.process_time()` 足以进行分类。

```python
def main():
    inputs_tuples = [["ABCMIXCHXAEL", "MICHAEL"],
                     ["sunday-Morning", "saturday-Night-Party"],
                     ["sunday-Morning-Wakeup", "saturday-Night"]]
    for inputs in inputs_tuples:
        start = time.process_time()
        result = lcs(inputs[0], inputs[1])
        end = time.process_time()
        print(inputs[0] + " -> " + inputs[1] + " lcs:", result)
        print("lcs() took %.2f ms" % ((end - start) * 1000))
```

测量以下执行时间（对你来说会略有不同）：

```
ABCMIXCHXAEL -> MICHAEL lcs: MICHAEL
lcs() took 0.03 ms
sunday-Morning -> saturday-Night-Party lcs: suday-ig
lcs() took 141523.38 ms
sunday-Morning-Wakeup -> saturday-Night lcs: suday-ig
lcs() took 280070.26 ms
```

## 第 7 章 高级递归

### 奖励：使用记忆化优化最长公共子序列

当两个输入差异较大时，由于存在大量可能的子序列，这会导致运行时间很长。因此，纯递归的性能不佳。那么如何做得更好呢？同样，你可以使用记忆化来优化性能。这次你使用二维嵌套字符串列表来存储数据。

```python
def lcs_optimized(str1, str2):
    values = [[None for _ in range(len(str2))] for _ in range(len(str1))]
    return __lcs_with_memo(str1, str2, len(str1) - 1, len(str2) - 1, values)
```

实际实现使用记忆化如下：

```python
def __lcs_with_memo(str1, str2, pos1, pos2, values):
```