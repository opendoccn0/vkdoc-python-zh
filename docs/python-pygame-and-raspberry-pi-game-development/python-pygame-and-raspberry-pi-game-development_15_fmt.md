# 15. 继承、组合与聚合

大多数人学习面向对象编程时，会学到三件事：

*   对象拥有属性（数据），包含对象的状态。

*   方法控制对对象状态的访问（更改或查看）。

*   对象可以通过一种称为继承的技术进行扩展。

还有其他内容，但这三点是人们初次接触面向对象编程时印象最深的。

大多数人会特别关注最后一点：通过继承扩展对象。在很多情况下确实如此，但对象也可以通过组合和聚合这两种技术进行扩展。本节将介绍这三种对象扩展方法。

## 继承

继承发生在 Python 语言的最基础层面。当你创建一个新类时，你实际上是在扩展一个名为 `object` 的基类。这个简单的对象

```python
class Foo:
    def bar(self):
        print("bar")
foo = Foo()
foo.bar()
```

可以显式地重写为

```python
class Foo(object):
    def bar(self):
        print("bar")
foo = Foo()
foo.bar()
```

实际上，如果你使用较新的 Python 语法，建议使用这种写法。你会在本书后续的 'Invaders' 游戏中看到它的使用。有关旧方式与新方式的更多信息，请访问 [`https://wiki.python.org/moin/NewClassVsClassicClass`](https://wiki.python.org/moin/NewClassVsClassicClass) 。

> *定义类时请使用较新的 `MyClass(object)` 语法。*

更进一步，让我们创建两个类。第一个是基类。

基类包含执行一组给定操作所需的基本功能。它可以包含一些方法，这些方法作为占位符，供子类实现具体操作。

子类是从另一个类派生出来的任何类。实际上，你创建的每个类都是 Python 基类 `object` 的子类。

## 基类与子类

在 'pygamebook' 文件夹内创建一个名为 'ch15' 的新文件夹，然后在这个新文件夹中创建一个名为 'baseclass.py' 的文件，并输入以下代码：

```python
class MyBaseClass(object):
    def methodOne(self):
        print ("MyBaseClass::methodOne()")
```

当一个类从另一个类派生时，记得在新类名后的括号中写上基类的名称：

```python
class MyChildClass(MyBaseClass):
    def methodOne(self):
        print ("MyChildClass::methodOne()")
```

我们将创建一个函数来调用每个类的 `methodOne()` 方法：

```python
def callMethodOne(obj):
    obj.methodOne()
```

这个方法接受一个参数 `obj`，并调用该对象的 `methodOne()` 方法。

```python
instanceOne = MyBaseClass()
instanceTwo = MyChildClass()
```

然后创建 `MyBaseClass` 和 `MyChildClass` 类的实例。

```python
callMethodOne(instanceOne)
callMethodOne(instanceTwo)
```

使用该函数，我们传入基类和子类的实例。保存并运行程序。你应该会看到

```
MyBaseClass::methodOne()
MyChildClass::methodOne()
```

函数被调用，它接收参数并调用所接收对象的 `methodOne()` 方法。在最后一个 `callMethodOne()` 行之后添加另一行：

```python
callMethodOne(5)
```

运行程序。你应该会看到类似如下的输出：

```
MyBaseClass::methodOne()MyChildClass::methodOne()
Traceback (most recent call last):
  File "baseclass.py", line 26, in <module>
    callMethodOne(5)
  File "baseclass.py", line 17, in callMethodOne
    obj.methodOne()
AttributeError: 'int' object has no attribute 'methodOne'
```

这是因为 Python 内置的 `int` 对象不包含名为 `methodOne` 的方法。

Python 使用一种称为鸭子类型的技术。

> *当我看到一只鸟走路像鸭子、游泳像鸭子、叫声像鸭子，我就称那只鸟为鸭子。*

这意味着当 Python 看到对某个对象的方法调用时，它假定该消息可以传递给该对象。这种技术的好处在于，继承几乎被一种称为面向接口编程的技术所取代。

面向接口编程意味着你无需关心对象的内部工作原理，只需知道有哪些方法可用即可。

不过，继承仍然有其适用场景。例如，你可能有一个基类提供了大部分所需功能，子类则实现它们特定的方法。

### 面向接口编程

让我们来看另一个例子。这次我们不使用继承，而是对两个不同的对象采用相同的方法：

```python
class Dog(object):
    def makeNoise(self):
        print ("Bark!")
class Duck(object):
    def makeNoise(self):
        print ("Quack!")
animals = [ Dog(), Duck() ]
for a in animals:
    a.makeNoise()
```

我们的两个类——`Dog` 和 `Duck`——都包含一个名为 `makeNoise()` 的方法。我们创建了一个动物列表，其中包含 `Dog` 和 `Duck` 类的实例。然后遍历该列表，为每个对象调用 `makeNoise()` 方法。

### 关于构造函数和基类的说明

为了完善继承的内容，我们需要提及在调用对象构造函数的基类时推荐的步骤。以下面两个类为例：

```python
class Foo(object):
    x = 0
    def __init__(self):
        print ("Foo constructor")
        self.x = 10
    def printNumber(self):
        print (self.x)
class Bar(Foo):
    def __init__(self):
        print ("Bar constructor")
b = Bar()
b.printNumber()
```

运行这段代码，你将得到以下输出：

```
Bar constructor
```

尽管 `Bar` 继承了 `Foo`，但它并未初始化 `x` 字段，因为父类的 `__init__()` 方法没有被调用。为了正确初始化，需要将 `Bar` 的构造函数改为：

```python
def __init__(self):
    super(Bar, self).__init__()
    print ("Bar constructor")
```

这里发生了什么？`super()` 方法允许我们引用基类；然而，基类需要知道两件事：派生类的类型和实例。我们通过传入派生类的类型（此处为 `Bar`）和 `self` 来实现这一点。然后我们可以调用 `__init__()` 方法来正确设置字段。运行程序时，你应该会看到：

```
Foo constructor
Bar constructor
```

在派生类的构造函数中编写任何其他代码之前，必须始终调用基类的构造函数。如果你正在创建一个功能丰富的基类并从中继承，这一点尤其重要。请务必调用基类的构造函数！

## 组合

组合是指一个对象内部包含一个或多个其他对象。通过组合，包含对象的创建和销毁由容器对象控制。容器对象通常充当被包含对象的控制器。例如：

```python
class Alien:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def draw(self):
        pass
```

`Alien` 类仅包含用于在屏幕特定点显示外星人的 `x` 和 `y` 坐标。你可能想要添加的其他属性包括外星人的类型或其护盾强度。

```python
class AlienSwarm:
    def __init__(self, numAliens):
        self.swarm = []
        y = 0
        x = 24
        for n in range(numAliens):
            alien = Alien(x, y)
            self.swarm.append(alien)
            x += 24
            if x > 640:
                x = 0
                y += 24
```

`__init__()` 方法接受一个参数，表示外星人群中的外星人数量。该方法中的逻辑确保外星人群均匀分布在屏幕上。每个外星人之间横向和纵向各间隔 24 像素。

```
def debugPrint(self):
    for a in self.swarm:
        print ("x=%d, y=%d" % (a.x, a.y))
def isHit(self, x, y):
    alienToRemove = None
    for a in self.swarm:
        print ("Checking Alien at (%d, %d)" % (a.x, a.y))
        if x>=a.x and x = a.y and y <= a.y + 24:
            print ("   It's a hit! Alien is going down!")
            alienToRemove = a
            break
    if alienToRemove != None:
        self.swarm.remove(alienToRemove)
        return True
    return False
swarm = AlienSwarm(5)
swarm.debugPrint()
```

`break` 关键字用于退出封闭循环。当执行 `break` 关键字时，程序控制权会跳转到循环语句之后的第一行。一个相关的关键字是 `continue`。`continue` 会停止处理当前循环迭代中的剩余语句，并将控制权移回到循环的顶部。`break` 和 `continue` 都适用于任何循环结构。

`Alien` 类从未在 `AlienSwarm` 外部被调用。它由 `AlienSwarm` 类创建，并且与外部世界的任何交互也通过此类完成。

## 聚合

聚合在概念上与组合非常相似。容器对象与其他对象存在链接，并通过一个或多个方法以某种形式操作它们。然而，最大的区别在于对象的创建和销毁是在类外部处理的。对于聚合，容器类不得删除它使用的对象。

假设我们有一个 `Collision` 类，想要检查玩家的任何子弹是否击中了外星人，我们可以实现类似下面的代码——假设 `Alien` 和 `AlienSwarm` 保持不变：

```
class Bullet:
    def __init__(self, x, y):
        self.x = x
        self.y = y
class Player:
    def __init__(self):
        self.bullets = [Bullet(24, 8)]
        self.score = 0
    def getBullets(self):
        return self.bullets
    def removeBullet(self, bullet):
        self.bullets.remove(bullet)
class Collision:
    def __init__(self, player, swarm):
        self.player = player
        self.swarm = swarm
    def checkCollisions(self):
        bulletKill = []
        for b in player.getBullets():
            if swarm.isHit(b.x, b.y):
                bulletKill.append(b)
                continue
        for b in bulletKill:
            self.player.score += 10
            print ("Score: %d" % self.player.score)
            self.player.removeBullet(b)
swarm = AlienSwarm(5)
player = Player()
collision = Collision(player, swarm)
collision.checkCollisions()
```

`Collision` 类是一个聚合，也就是说，它包含对其他两个类（`Player` 和 `AlienSwarm`）的引用。它不控制这些类的创建和删除。

这与我们的 SOLID 原则相吻合；每个类应该具有单一职责，并且彼此独立。在这种情况下，我们的 `Player` 类不需要知道外星人，同样，`AlienSwarm` 类也不需要知道玩家。我们可以利用接口创建一个介于两者之间的类，使我们（程序员）能够判断是否发生了碰撞。

## 结论

Python 支持标准的面向对象编程技术，但也提供了其独特的风格：鸭子类型。通过面向接口编程，我们可以确保我们的类能够彼此独立地编写。

> 面向接口编程，让你的类保持小巧灵活