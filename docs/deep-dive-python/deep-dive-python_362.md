# 文件：lila/bin/deploy
@contextlib.contextmanager
def workflow_run_db(repo):
with open(os.path.join(repo.common_dir, "workflow_runs.pickle"), "ab+") as f:
try:
f.seek(0)
db = pickle.load(f)
except EOFError:
print("Created workflow run database.")
db = {}
yield db
f.seek(0)
f.truncate()
pickle.dump(db, f)
print("Saved workflow run database.")
```

在这个片段中，`workflow_run_db` 中的 `pickle.load` 从 `workflow_runs` pickle 文件中反序列化工作流程运行数据库。最初，脚本以追加二进制加模式 (`"ab+"`) 打开 `workflow_runs.pickle` 文件，这允许读写，并使用 `f.seek(0)` 将文件指针移动到文件的开头。然后它尝试使用 `pickle.load(f)` 加载数据库。如果文件为空（导致 `EOFError`），则初始化一个空字典 (`db = {}`) 并打印一条消息，指示已创建新的数据库。

在这里，`workflow_run_db` 函数用作上下文管理器。当上下文管理器退出时，文件内容将被清除，并使用 `pickle.dump()` 将更新的 db 字典写入。

#### **pickle.loads()** 和 **pickle.dumps()**

`pickle.loads()` 和 `pickle.dumps()` 函数与 `pickle.load()` 和 `pickle.dump()` 类似，但它们直接在字节流上操作，而不是在文件-like 对象上操作。这允许在内存中对 Python 对象进行序列化和反序列化。



### Pickler 和 Unpickler 类

Python 中的 `Pickler` 和 `Unpickler` 类是 `pickle` 模块的一部分，该模块用于序列化和反序列化 Python 对象结构。序列化，也称为 pickling，是将 Python 对象转换为字节流的过程，而反序列化，或 unpickling，是将字节流转换回 Python 对象的相反过程。

`Pickler` 类负责将序列化的字节流写入文件或类似文件的对象，而 `Unpickler` 类读取字节流并重新构建原始对象。与高级的 `pickle.dump` 和 `pickle.load` 函数相比，这些类提供了对 pickling 和 unpickling 过程的更多控制。

`Pickler` 和 `Unpickler` 的参数与 `pickle.dump` 和 `pickle.load` 函数中使用的参数类似。当我们需要定义自定义的 pickling 行为时，这些类可以被子类化。

以下代码片段说明了如何使用自定义的 `Pickler` 类来修改 pickling 行为：

```
import pickle
import copyreg
import datetime
class CustomPickler(pickle.Pickler):
    def __init__(self, file, protocol=None):
        super().__init__(file, protocol)
        self.dispatch_table = copyreg.dispatch_table.copy()
        # 为 datetime 对象添加自定义 pickling 函数
        self.dispatch_table[datetime.datetime] = self.pickle_datetime
    def pickle_datetime(self, obj):
        return type(obj), (obj.isoformat(),)
    def save(self, obj):
        t = type(obj)
        f = self.dispatch_table.get(t)
        if f:
            f(self, obj)  # 调用自定义 pickler
        else:
            super().save(obj)  # 回退到默认 pickling
        data = {"name": "John Doe", "timestamp": datetime.datetime.now()}
        with open("data.pickle", "wb") as file:
            CustomPickler(file).dump(data)
```

在这个例子中：

1.  我们定义了一个继承自 `pickle.Pickler` 的 `CustomPickler` 类。

2.  在 `__init__` 方法中，我们创建了一个默认调度表的副本，并添加了我们为 `datetime` 对象定义的自定义 pickling 函数。

3.  我们定义了一个自定义的 pickling 函数，`pickle_datetime`，它将 datetime 对象转换为它的 ISO 格式字符串。

4.  我们重写了 `save` 方法以使用我们的自定义调度表。如果找到了针对对象类型的自定义 pickler，则使用它；否则，回退到默认的 pickling 行为。

要反序列化此数据，我们可以使用以下定义的自定义 unpickler：

```
import pickle
import datetime
class CustomUnpickler(pickle.Unpickler):
    def find_class(self, module, name):
        if module == "datetime" and name == "datetime":
            return self.unpickle_datetime
        return super().find_class(module, name)
    def unpickle_datetime(self, iso_string):
        return datetime.datetime.fromisoformat(iso_string)
```

在这里，`Unpickler` 类被重写以定义自定义 unpickling 行为。`pickle.Unpickler` 类从二进制文件或字节流中读取对象的 pickled 表示形式，并重新构建原始对象。与高级的 `pickle.load()` 函数相比，这个类提供了对 unpickling 过程的更细粒度的控制。通过使用 `Unpickler`，我们可以自定义反序列化过程，处理自定义对象类型，并管理 unpickling 不可信数据的安全性方面。

在上述定义的 `CustomUnpickler` 类中：

*   我们重写了 `find_class` 方法。当 unpickler 遇到需要重建的类时，会调用此方法。

*   在 `find_class` 中，我们检查模块和名称是否对应于 `datetime.datetime`。如果是，我们返回我们的自定义 `unpickle_datetime` 方法。

*   `unpickle_datetime` 方法接受 ISO 格式字符串（这是我们如何在 CustomPickler 中 pickling datetime 的方式），并使用 `datetime.fromisoformat()` 重建 datetime 对象。

*   对于所有其他类，我们通过调用超类的 `find_class` 方法回退到默认行为。

以下是一个 `Unpickler` 类的开源使用示例：

```
