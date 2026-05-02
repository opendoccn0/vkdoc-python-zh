# 序列化对象
with open("class.pkl", "wb") as f:
pickle.dump(obj, f)
```

上面的代码片段将对象序列化并存储在“class.pkl”文件中。我们可以尝试从另一个文件中反序列化相同的对象。

```
