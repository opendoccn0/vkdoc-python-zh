# 文件：causalml/inference/meta/base.py
from abc import ABCMeta, abstractmethod
class BaseLearner(metaclass=ABCMeta):
@classmethod
@abstractmethod
def fit(self, X, treatment, y, p=None):
pass
@classmethod
@abstractmethod
def predict(
self, X, treatment=None, y=None, p=None, return_components=False, verbose=True
):
pass
```

`BaseLearner` 抽象类将 `fit()` 和 `predict()` 定义为抽象类方法。

注意

库中的原始实现使用了已弃用的 `@abstractclassmethod` 装饰器。这仍然可以工作，因为它尚未从 Python 中移除，但建议使用 `@classmethod` 和 `@abstractmethod` 的组合来防止未来的破坏。

该类由 `BaseDRLearner` 类实现：

```
