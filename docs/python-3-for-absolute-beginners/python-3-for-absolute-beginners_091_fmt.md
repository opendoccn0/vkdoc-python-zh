# 如果物品有库存且玩家有足够金币，则购买。

```python
if purchase in stock:
    if stock[purchase][0] <= profile['gold']:
        print("你购买了一件", purchase, "，花费了", stock[purchase][0], "金币。")
        profile['gold'] -= stock[purchase][0]
        profile['inventory'].append(purchase)
        print("你的背包里有", " ".join(profile['inventory']), "。")
        print("你还剩", profile['gold'], "金币。")
    elif purchase == 'done':
        break
    else:
        print("你的金币不够买那个。")
else:
    print("我们店里没有", purchase, "。")
    print("你拥有", " ".join(profile['inventory']))
```