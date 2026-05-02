# 如果是数字，转换为 float 以便转换为 bool
column = column.astype(float).astype(bool)
...
return column
```

`type()` 和 `cast_column()` 都由这个具体类按照抽象基类的要求实现为静态方法。类似于抽象类方法，Python 不强制要求子类中的实现也是静态方法。这个装饰器更像是一个对开发者的指导。

### 装饰属性方法

在 Python 的早期版本中，`@abstractproperty` 装饰器被用来定义抽象属性，但它已被弃用。现代的方法是使用 `@property` 和 `@abstractmethod` 的组合。这种方法允许我们定义抽象属性，子类必须实现它，确保不同类之间属性接口的一致性。

以下是从 *plumbum* 库中的示例，它定义了基类 `Path` 中的多个抽象属性：

```
