# 将 Boat 注册为 Vehicle 的虚拟子类
Vehicle.register(Boat)
boat = Boat()
print(isinstance(boat, Vehicle))  # 输出: True
```

在上面的代码中，类 `Boat` 被注册为 ABC `Vehicle` 的虚拟子类。我们可以看到 `Boat` 没有从任何类继承，但仍然通过了 ABC `Vehicle` 的实例检查。

此方法对于实例检查很有用，但 Python 不强制执行虚拟子类中的抽象方法实现。当使用 `.register()` 时，确保所有必需的方法都得到适当实现是开发者的责任。

我们可以从库 *plumbum* 中看到一个真实世界的例子：

```
