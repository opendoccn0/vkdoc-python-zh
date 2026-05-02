# 文件：pandas/tseries/holiday.py
holiday_calendars = {}
def register(cls) -> None:
    try:
        name = cls.name
    except AttributeError:
        name = cls.__name__
    holiday_calendars[name] = cls
class HolidayCalendarMetaClass(type):
    def __new__(cls, clsname: str, bases, attrs):
        calendar_class = super().__new__(cls, clsname, bases, attrs)
        register(calendar_class)
        return calendar_class
class AbstractHolidayCalendar(metaclass=HolidayCalendarMetaClass):
    """
    创建遵循某些规则的假期的抽象接口。
    """
    rules: list[Holiday] = []
    start_date = Timestamp(datetime(1970, 1, 1))
    end_date = Timestamp(datetime(2200, 12, 31))
    _cache = None
    ...
```

在这段代码中，元类被用来在定义时自动注册假日日历类。

1.  首先，定义了一个继承自 `type` 的 `HolidayCalendarMetaClass`。这是一个自定义元类。

2.  在这个元类的 `__new__` 方法中，类像往常一样使用 `super().__new__()` 创建，但随后调用 `register()` 函数将新创建的类添加到 `holiday_calendars` 字典中。

3.  `AbstractHolidayCalendar` 类使用 `metaclass=HolidayCalendarMetaClass` 定义。这意味着当 Python 创建这个类（以及任何从它继承的类）时，它将使用自定义元类。

4.  因此，每当定义一个新的继承自 `AbstractHolidayCalendar` 的日历类时，`HolidayCalendarMetaClass.__new__` 方法将被调用，这将自动注册新类。

5.  `register` 函数尝试使用类的 `name` 属性，如果存在的话。否则，它回退到使用类名本身。然后，这个名称被用作 `holiday_calendars` 字典中的键。

这种元类方法允许自动注册日历类，而无需在每个子类定义中显式调用注册调用。

### 验证或强制执行

元类可用于对类强制/验证约束，例如

*   限制实例化

*   强制/验证/类型检查类属性

*   限制方法或属性定义

以下 Trio 的片段定义了一个防止正常实例化的元类：

```
