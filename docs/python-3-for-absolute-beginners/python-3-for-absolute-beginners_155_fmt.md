# 将引号内的所有内容设为斜体。

```python
text = re.sub('(".+?")', '<i>\\1</i>', text)
```