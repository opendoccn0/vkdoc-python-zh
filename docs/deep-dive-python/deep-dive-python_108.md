# 集合差集
newaddr = AddressList(None)
for x in self.addresslist:
if not x in other.addresslist:
newaddr.addresslist.append(x)
return newaddr
```

在这里，`__add__` 方法将两个 `AddressList` 对象的电子邮件地址合并，不包含任何重复项。它创建一个新的 `AddressList` 对象，复制当前对象的地址，然后追加来自另一个对象且不在列表中的任何地址。`__sub__` 方法创建一个新的 `AddressList` 对象，其中包含当前对象中不在另一个对象中的所有地址。

## `__eq__` 和 `__lt__`：等式检查和比较

`__eq__` 方法定义了两个对象之间等式比较（==）的行为，而 `__lt__` 方法定义了两个对象之间小于比较（<）的行为。

`__eq__` *示例来自* requests *库*：

```
