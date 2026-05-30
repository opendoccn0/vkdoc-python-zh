# 检索这些数据的方法

```python
def getPayRate(self):
    return self.payrate

def getHours(self):
    return self.hours

def getEmployeeInfo(self):
    print "当前时薪为", self.payrate, "美元，每周工作", self.hours, "小时，总计每周", self.hours * self.payrate, "美元。"
```

**16.** 现在我们有了一个`Employee`类，它继承了`Human`类的特性。请注意，在`Employee`类的定义末尾有`(Human)`。这就是指定继承的方式；我们告诉解释器`Employee`继承自`Human`。稍后我们将证明这一点。与`Human`类类似，我们有一些数据值和显示它们的方法。那么，让我们创建一些员工并尝试一下。再次打开解释器，导入`sys`，添加你的 Python 目录，并导入`humanBeing`文件。

> **注意** IronPython 与 CPython 一样，支持多重继承。也就是说，一个类可以从多个基类继承。你会发现其他 .NET 语言（如 VB .NET 和 C#）并非如此；它们只支持单一继承。多重继承可能成为维护的噩梦！这是某些语言经常被批评的特性，你不会看到我在本书中使用它。

从技术上讲，尽管其他 .NET 语言往往只支持单一继承，但你通常可以实现多个接口。接口定义了一个契约，指定了类必须完全实现以满足接口标准的方法和属性。

```python
>>> tom = humanBeing.Employee()
>>> tom.setName('Tom Smith')
>>> tom.setAge(55)
>>> tom.setWeight(160)
>>> tom.setPayRate(10)
>>> tom.setHours(40)
>>> tom.getInfo()
人类 Tom Smith 年龄 55 岁，体重 160 磅。
>>> tom.getEmployeeInfo()
当前时薪为 10 美元，每周工作 40 小时，总计每周 400 美元。
```

![图片 21](img/index-79_1.png)

**56**

第 3 章 ■ 高级 IronPython

**17.** 如果一切顺利，你应该会看到类似下面的截图。我们的`Employee`类派生自`Human`类。虽然特定于员工的行为对普通人来说是隐藏的，但员工需要知道如何成为一个普通人。这是面向对象术语中**是一个**关系的例子。员工“是一个”普通人，但普通人未必是员工。

> **注意** 面向对象术语中的关系通常分为“是一个”和“有一个”两种。例如，狗“是一个”动物并且“有一个”心脏。“有一个”关系描述对象拥有的特征，而“是一个”关系描述对象是什么。随着本书的深入，我们会看到更多这样的例子。在我们这里的例子中，Tom“是一个”员工，而员工“是一个”普通人，并且他“有一个”每小时 10 美元的时薪。其实就这么简单。

**18.** 我们快完成了！完成练习所需的全部工作就是向这段代码添加`CEO`类，然后使用它。关闭解释器并再次打开`humanBeing.py`，在文件底部添加清单 3-14 中的代码，然后保存。

第 3 章 ■ 高级 IronPython

**57**

**清单 3-14.** `humanBeing.py` 续

```python
class CEO(Employee):
    # 关于 CEO 的一些数据
    bonus = 5000
    annualGrowth = 2.3

    # 设置这些数据的方法
    def setBonus(self, bonus):
        self.bonus = bonus

    def setAnnualGrowth(self, annualGrowth):
        self.annualGrowth = annualGrowth

    # 获取这些数据的方法
    def getCEOInfo(self):
        print "CEO 的年终奖金为 $", self.bonus, " * ", self.annualGrowth, "% 的年增长率，总计 $", self.bonus * self.annualGrowth, "。"
```

**19.** 再次打开解释器，从前面导入你需要的所有内容，并尝试以下代码。

```python
>>> tom = humanBeing.CEO()
>>> tom.setName('Tom Smith')
>>> tom.setAge(55)
>>> tom.setWeight(160)
>>> tom.setPayRate(70)
>>> tom.setHours(40)
>>> tom.setBonus(5000)
>>> tom.setAnnualGrowth(2.3)
>>> tom.getInfo()
人类 Tom Smith 年龄 55 岁，体重 160 磅。
>>> tom.getEmployeeInfo()
当前时薪为 70 美元，每周工作 40 小时，总计每周 2800 美元。
>>> tom.getCEOInfo()
CEO 的年终奖金为 $ 5000 * 2.3 % 的年增长率，总计 $11500.0 。
```

**20.** 输入 `exit()` 并按 Enter 键退出解释器。你完成了！`humanBeing.py` 的完整清单在以下页面提供。

**58**

第 3 章 ■ 高级 IronPython

**清单 3-15.** `humanBeing.py` 的完整清单

```python
class Human:
    # 关于我们人类的一些数据，为方便起见提供默认值
    age = 25
    name = 'Alan Harris'
    weight = 190

    # 设置人类属性的方法
    def setAge(self, age):
        self.age = age

    def setName(self, name):
        self.name = name

    def setWeight(self, weight):
        self.weight = weight

    # 获取人类属性的方法
    def getAge(self):
        return self.age

    def getName(self):
        return self.name

    def getWeight(self):
        return self.weight

    def getInfo(self):
        print "人类", self.name, "年龄", self.age, "岁，体重", self.weight, "磅。"

class Employee(Human):
    # 关于我们员工的一些基本数据
    payrate = 10
    hours = 40

    # 设置这些数据的方法
    def setPayRate(self, payrate):
        self.payrate = payrate

    def setHours(self, hours):
        self.hours = hours

    # 检索这些数据的方法
    def getPayRate(self):
        return self.payrate

    def getHours(self):
        return self.hours

    def getEmployeeInfo(self):
        print "当前时薪为", self.payrate, "美元，每周工作", self.hours, "小时，总计每周", self.hours * self.payrate, "美元。"

class CEO(Employee):
    # 关于 CEO 的一些数据
    bonus = 5000
    annualGrowth = 2.3

    # 设置这些数据的方法
    def setBonus(self, bonus):
        self.bonus = bonus

    def setAnnualGrowth(self, annualGrowth):
        self.annualGrowth = annualGrowth
```

第 3 章 ■ 高级 IronPython

**59**