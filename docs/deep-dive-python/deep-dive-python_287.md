# 文件：salt/utils/schedule.py
class Schedule:
    def eval(self, now=None):
        """
        评估并执行计划
        """
        ...
        for job, data in schedule.items():
            ...
            # 用于在检测无效选项组合时的快速查找。
            schedule_keys = set(data.keys())
            time_elements = ("seconds", "minutes", "hours", "days")
            scheduling_elements = ("when", "cron", "once")
            invalid_sched_combos = [
                set(i) for i in itertools.combinations(scheduling_elements, 2)
            ]
            if any(i <= schedule_keys for i in invalid_sched_combos):
                log.error(
                    'Unable to use "%s" options together. Ignoring.',
                    '", "'.join(scheduling_elements),
                )
                continue
            ...
            ...
```

在这里，`invalid_sched_combos` 将具有值 `[{'when', 'cron'}, {'when', 'once'}, {'cron', 'once'}]`。这些组合用于检查 `schedule_keys` 集合中是否存在任何无效的调度选项组合。如果找到任何无效组合（即，如果无效组合的任何成员是 `schedule_keys` 的子集），则记录错误消息，并继续到下一个作业。

itertools 还包含 `combinations_with_replacement(iterable, r)` 函数，其行为类似于 `combinations`，但允许单个元素重复一次以上。

函数 `product`、`permutations`、`combinations` 和 `combinations_with_replacement` 可用于创建组合迭代器。

从下一节开始，我们将要访问的 itertools 函数是那些在 shortest 输入序列上终止的迭代器生成器。




## 累积

`itertools.accumulate` 函数创建一个迭代器，返回累积的结果。默认情况下，它返回累积的总和。它还可以使用其他二进制函数来累积结果。

函数签名如下：

```
def itertools.accumulate(iterable[, function=operator.add, *, initial=None])
```

`function` 参数可以提供以自定义累积行为。例如，可以将其设置为 `max()` 以获取运行最大值。

如果提供了 `initial` 参数，累积过程将从该值开始。

以下是从 *aiohttp* 的示例展示了 `accumulate()` 的用法：

```
