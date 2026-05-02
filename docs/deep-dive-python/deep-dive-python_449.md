# 文件：causalml/inference/meta/drlearner.py
class BaseDRLearner(BaseLearner):
"""DR-学习者回归类的一个父类。
DR-学习者使用机器学习模型估计处理效应。
有关 DR-学习器的详细信息，请参阅 Kennedy (2020)。”
def __init__(
self,
learner=None,
control_outcome_learner=None,
treatment_outcome_learner=None,
treatment_effect_learner=None,
ate_alpha=0.05,
control_name=0,
):
...
def fit(self, X, treatment, y, p=None, seed=None):
"""拟合推理模型。”
X, treatment, y = convert_pd_to_np(X, treatment, y)
check_treatment_vector(treatment, self.control_name)
self.t_groups = np.unique(treatment[treatment != self.control_name])
self.t_groups.sort()
self._classes = {group: i for i, group in enumerate(self.t_groups)}
...
def predict(
self, X, treatment=None, y=None, p=None, return_components=False, verbose=True
):
"""预测处理效应。”
X, treatment, y = convert_pd_to_np(X, treatment, y)
te = np.zeros((X.shape[0], self.t_groups.shape[0]))
yhat_cs = {}
yhat_ts = {}
for i, group in enumerate(self.t_groups):
...
if not return_components:
return te
else:
return te, yhat_cs, yhat_ts
```

我们可以看到 `fit()` 和 `predict()` 方法是由 `BaseDRLearner` 具体类实现的。

注意，实现将方法 `fit()` 和 `predict()` 定义为常规实例方法，而不是类方法。Python 不强制要求子类中的实现也是类方法。这意味着子类可以将方法实现为实例方法或类方法，Python 仍然会认为抽象方法要求得到满足。

### 装饰静态方法

在 Python 3.3 及以后的现代 Python 中，定义抽象静态方法的推荐方法是同时使用 `@staticmethod` 和 `@abstractmethod` 装饰器。类似于 `@abstractclassmethod`，Python 有 `@abstractstaticmethod` 装饰器来定义抽象静态方法，但自 Python 3.3 以来已被弃用。

当我们需要定义一个没有访问类或实例但仍必须由具体子类实现的抽象静态方法时，我们使用此装饰器组合。以下是从 *ludwig* 库中的 ABC 示例，这是一个用于构建自定义 LLM 和 AI 模型的低代码框架：

```
