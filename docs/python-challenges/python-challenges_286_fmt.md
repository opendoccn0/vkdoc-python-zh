# 记忆化

`values[pos1][pos2] = lcs`

**return** `lcs`

## 第 7 章 高级递归

通过这种优化，运行时间可以缩短到几毫秒。为了评估，启动模块 `EX03_LCS_TIMING_MEMO.PY` 并将你的执行时间与这些值进行比较：

```
ABCMIXCHXAEL -> MICHAEL lcs: MICHAEL
lcs_optimized() took 0.03 ms

sunday-Morning -> saturday-Night-Party lcs: suday-ig
lcs_optimized() took 0.21 ms

sunday-Morning-Wakeup -> saturday-Night lcs: suday-ig
lcs_optimized() took 0.31 ms
```

### 使用记忆化装饰器

正如编辑距离中所述，LCS 的两步过程要求你注解的不是初始函数，而是执行实际计算的函数：