# 转换方法 - 双向转换

```python
def prob_to_perc(pr):
    """将概率转换为百分比"""
    return pr * 100

def perc_to_prob(pc):
    """将百分比转换为概率，但如果太大则引发异常"""
    if pc > 100:
        raise ValueError("百分比 {0:g}% 不能产生有效的概率".format(pc))
    return pc / 100
```