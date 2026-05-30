# 立即结束本轮战斗。

`return True`

```python
def combat(self):
    """初始化战斗序列

    不接受参数。创建一个对战列表，遍历该列表直到一名玩家获胜。如果未取得胜利，则返回 False。

    """
    print('\n', "让战斗开始吧！", '\n')

    self._vel_max = self._dam_max = 23

    self._vel_min = self._dam_min = 1
```