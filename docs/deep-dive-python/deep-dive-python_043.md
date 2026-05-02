# 文件：src/textual/_animator.py
class Animator:
"""一个对象，用于在一段时间内管理给定属性的更新。"""
def animate(
self,
obj: object,
attribute: str,
value: Any,
*,
final_value: object = ...,
duration: float | None = None,
speed: float | None = None,
easing: EasingFunction | str = DEFAULT_EASING,
delay: float = 0.0,
on_complete: CallbackType | None = None,
level: AnimationLevel = "full",
) -> None:
"""将属性动画化到新值。
参数：
obj: 包含属性的对象。
attribute: 属性的名称。
value: 属性的目标值。
final_value: 最终值，或省略号（...）表示与`value`相同。
duration: 动画持续时间，或`None`表示使用速度。
speed: 动画速度。
easing: 缓动函数。
delay: 延迟动画开始的时间（秒）。
on_complete: 动画完成后运行的回调。
level: 动画发生的最低级别（包含）。
"""
animate_callback = partial(
self._animate,
obj,
attribute,
value,
final_value=final_value,
duration=duration,
speed=speed,
easing=easing,
on_complete=on_complete,
level=level,
)
if delay:
self._complete_event.clear()
self._scheduled[(id(obj), attribute)] = self.app.set_timer(
delay, animate_callback
)
else:
animate_callback()
```

在提供的代码中，`partial`用于从`self._animate`方法创建一个新的函数`animate_callback`。对于新函数，`obj`、`attribute`、`value`、`final_value`、`duration`、`speed`、`easing`、`on_complete`和`level`参数是固定的。当调用`animate_callback`时，它不需要任何参数，因为它们已经由`partial`提供。

新创建的函数用作定时器的回调。当定时器到期时，它调用函数而不传递任何参数。通过使用`partial`，必要的参数提前提供。

### partialmethod

`functools`模块中的`partialmethod`允许我们通过冻结现有方法定义的参数来创建新方法。它与`partial`不同，因为`partialmethod`的输出设计为用作方法定义，而不是直接可调用的。

以下来自`aim`（一个实验跟踪库）的示例使用`partialmethod`从现有函数`_log_message`定义新方法：

```
