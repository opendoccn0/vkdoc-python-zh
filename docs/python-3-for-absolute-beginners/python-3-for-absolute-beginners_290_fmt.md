# 从金融程序中复制粘贴而来

```python
def expected_gains(amount_bet = 10, amount_to_win = 10, frac = 0.5):
    """给定获胜的小数概率和下注金额，返回最可能的收益"""
    return (amount_to_win * frac) - amount_bet
```