# 文件：raiden/transfer/state_change.py
@dataclass(frozen=True)
class ContractReceiveNewTokenNetwork(ContractReceiveStateChange):
"""在令牌网络注册表中注册了一个新令牌。"""
token_network_registry_address: TokenNetworkRegistryAddress
token_network: TokenNetworkState
def __post_init__(self) -> None:
super().__post_init__()
typecheck(self.token_network, TokenNetworkState)
```

在这里，`__post_init__` 用于检查数据类中的 `token_network` 字段的类型。该函数将在使用 `token_network_registry_address` 和 `token_network` 字段值初始化数据类后自动调用。然后它调用自定义函数 `typecheck` 来验证 `token_network` 属性是否提供了正确的类型。

## 继承

继承是面向对象编程中的一个概念，允许一个类（称为子类或派生类）从另一个类（称为超类或父类）继承属性和方法。

### Python 中的继承

Python 通过简单灵活的语法支持继承。Python 支持复杂的继承类型，如多重继承和多级继承。

#### 多重继承

当一个类从多个父类继承时，就发生了多重继承。这允许子类访问多个父类的属性和方法。

*Django* 使用多重继承来定义其 `BaseDeleteView` 类。它是一个基类，有助于创建支持项目删除的 Django 视图。它从三个类继承：DeletionMixin、FormMixin 和 `BaseDetailView`。

*父类 1—DeletionMixin*：删除对象的基类。

```
