# 当双方玩家都存活时循环

```python
while players[0]['life'] > 0 and players[1]['life'] > 0:
    for attacker, player in enumerate(players):
        target = int(not bool(attacker))
        life_left = players[target]['life']
```