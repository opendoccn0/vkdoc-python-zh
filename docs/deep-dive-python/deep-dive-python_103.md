# MRO 是 D -> B -> C -> A
d.method1()  # 输出：B
d.method2()  # 输出：C
d.method3()  # 输出：A
```
上面的例子显示，方法根据 MRO 规则以`D -> B -> C -> A`的顺序解析。

### 内置的 super

`super`内置函数用于调用父类的方法。它对于访问在类中已覆盖的继承方法非常有用。

在下面的示例代码片段中，来自*Scrapy*的`JsonLinesItemExporter`使用`super()`初始化其基类`BaseItemExporter`：

```
