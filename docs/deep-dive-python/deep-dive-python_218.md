# 此函数的 edges 参数接受符合 Edge 协议的对象序列
```

由于`Protocol`是在 Python 3.8 中在 typing 模块中引入的，代码中可以看到版本检查。对于较低版本，协议类是从 typing_extensions 库导入的，这应该通过 pip 单独安装。

定义了一个名为`Edge`的协议，它有三个属性：*size*、*ratio*和*minimum_size*。任何具有匹配属性的对象都可以通过`Edge`协议的类型检查。

可以看到，定义的协议类被用来注释一个名为`ratio_resolve`的函数，该函数接受一个`Edge`类型的序列。序列是一个容器，如列表或元组，它允许通过整数索引访问。

在库的以下测试文件中，我们可以看到`ratio_resolve`函数被调用：

```
