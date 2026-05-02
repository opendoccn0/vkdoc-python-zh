# 文件：python/ray/tune/tuner.py
class Tuner:
...
@classmethod
def restore(
cls,
path: str,
trainable: Union[str, Callable, Type[Trainable], "BaseTrainer"],
resume_unfinished: bool = True,
resume_errored: bool = False,
restart_errored: bool = False,
param_space: Optional[Dict[str, Any]] = None,
storage_filesystem: Optional[pyarrow.fs.FileSystem] = None,
_resume_config: Optional[ResumeConfig] = None,
) -> "Tuner":
"""在之前失败的运行后恢复 Tuner。”
...
def __getattribute__(self, item):
if item == "restore":
raise AttributeError(
"`Tuner.restore()` 是一个类方法，不能在实例上调用。请使用 `tuner = Tuner.restore(...)` 来实例化 Tuner。”
)
return super().__getattribute__(item)
```

在这里，`__getattribute__` 被用来检查对象上的属性访问，并在尝试访问 `restore` 方法时引发错误。

重写 `__getattribute__` 需要谨慎处理，以避免无限递归和其他问题。通常，为了在自定义 `__getattribute__` 中安全地访问实例的其他属性而不引起递归，我们可以在其中使用 `super().__getattribute__(attr_name)`，如上所示。

```
