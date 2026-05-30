# 创建一些异常并处理它们

```python
try: {}["foo"]

except KeyError as e: store.append(e)

try: 1 / 0

except ZeroDivisionError as e: store.append(e)

try: "".bar()

except AttributeError as e: store.append(e)
```