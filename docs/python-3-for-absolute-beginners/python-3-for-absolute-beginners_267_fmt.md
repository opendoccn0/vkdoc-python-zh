# 当不止一名玩家存活时循环

```python
players = [item for item in self.inventory
           if issubclass(type(item), Player)]

miss_counter = 0

while len(players) > 1:
```