# raise im_ch # 取消注释以查看隐式链

raise ex_ch

运行上述代码后，你将得到以下结果：

下载于 WoweBook.Com

## 第 10 章 ■ 异常

显式链：

```
Exception('Explicitly raised',)
global name 'foo' is not defined
```

隐式链：

```
KeyError('bar',)
global name 'foo' is not defined
```

```
Traceback (most recent call last):
  File "./chaining.py", line 4, in return_explicit_chain
    try: foo
NameError: global name 'foo' is not defined
```

上述异常是以下异常的直接原因：

```
Traceback (most recent call last):
  File "./chaining.py", line 35, in <module>
    raise ex_ch
  File "./chaining.py", line 6, in return_explicit_chain
    raise Exception("Explicitly raised") from e
Exception: Explicitly raised
```

现在，注释掉倒数第二行，以查看隐式链的追溯信息：

显式链：

```
Exception('Explicitly raised',)
global name 'foo' is not defined
```

隐式链：

```
KeyError('bar',)
global name 'foo' is not defined
```

```
Traceback (most recent call last):
  File "./chaining.py", line 14, in return_implicit_chain
    try: foo
NameError: global name 'foo' is not defined
```

在处理上述异常的过程中，又发生了另一个异常：

```
Traceback (most recent call last):
  File "./chaining.py", line 34, in <module>
    raise im_ch # 取消注释以查看隐式链
  File "./chaining.py", line 16, in return_implicit_chain
    {}['bar']
KeyError: 'bar'
```

如你所见，更复杂的追溯信息会通过换行并引用最终追溯过程中*沿途*引发的下一个异常，来区分显式链和隐式链。

下载于 WoweBook.Com

## 第 10 章 ■ 异常

### 关于 Python 风格异常处理的最终说明

某些语言试图将异常处理作为最后的手段——其语法往往繁琐且功能基础——并且在执行等效的 `try` 语句时，语言解释器的性能可能会受到影响。但正如你所见，Python 通过基于异常处理的完善流程控制的简洁语法，*积极鼓励*错误处理。此外，在大多数 Python 发行版中，异常处理的速度并不比简单的 `if...else` 流程控制慢。

当一种语言试图阻止你使用异常处理时，它遵循的是一种被称为**“三思而后行”（LBYL）**的哲学。这意味着你应该首先确保某件事是允许的，然后仅在允许的情况下才去做。相反，**Python 风格**的*先尝试再使用异常处理来处理异常后果的哲学，通常被称为**“请求原谅比请求许可更容易”（EAFP）**。*

在 Python 中，只要可能，你应该始终使用 EAFP 风格，而不是 LBYL。清单 10-15 比较了 LBYL 和 EAFP 编程风格的简单示例。

***清单 10-15.*** *LBYL 编程 vs. EAFP 编程*