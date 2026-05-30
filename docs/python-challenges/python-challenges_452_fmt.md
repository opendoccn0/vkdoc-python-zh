# 断言

`assert pos == expected`

有趣的是，这里并不依赖 `pytest`。实际上，整个过程会自动链接到 `pytest`，并且执行标准断言的方式会被修改，使得 `pytest` 能够介入并生成测试结果。

同样值得一提的是，采用 ARRANGE-ACT-ASSERT（准备-执行-断言）的三段式结构来准备操作、执行操作并评估结果。这种结构有助于编写清晰且易于理解的测试。并不总是需要 ARRANGE 部分，如果你更有经验，也可以省略注释。在我的书《*Der Weg zum Java-Profi*》[Ind20] 中有更详细的描述。

## 附录 A pytest 简介

### A.1.3 执行测试

要使用 `pytest` 运行单元测试，你可以使用：

• 命令行 或

• IDE。

#### 在控制台上执行测试

可以在项目的根目录下，通过控制台使用 `pytest` 运行单元测试。在下面的代码中，使用 `python3` 和 `-m` 模块规范。

这是对我来说测试总能干净运行的方法。

```
$ python3 -m pytest
```

这将启动所有测试并将结果记录在控制台上。在本书中，简写如下：

```
$ python3 -m pytest

================= test session starts ===================

platform darwin -- Python 3.10.1, pytest-7.1.1, pluggy-1.0.0

rootdir: /Users/michaeli/PycharmProjects/PythonChallenge

plugins: metadata-2.0.1, html-3.1.1

collected 645 items

tests/appendix/example_test.py . [ 0%]

tests/ch02_math/ex01_basiscs_test.py ................. [ 2%]

tests/ch02_math/ex02_number_as_text_test.py .......... [ 4%]

tests/ch02_math/ex03_perfectnumber_test.py ........... [ 6%]

tests/ch02_math/ex04_primes_test.py ......................... [ 10%]

...

tests/ch08_binary_trees/ex08_reconstruction_test.py ... [ 95%]

tests/ch09_search_and_sort/ex01_contains_test.py .... [ 95%]

tests/ch09_search_and_sort/ex02_partition_test.py .. [ 96%]

tests/ch09_search_and_sort/ex03_binary_search_test.py ...... [ 96%]

tests/ch09_search_and_sort/ex04_insertion_sort_test.py . [ 97%]

tests/ch09_search_and_sort/ex05_selection_sort_test.py . [ 97%]

tests/ch09_search_and_sort/ex06_quick_sort_test.py ... [ 97%]

tests/ch09_search_and_sort/ex07_bucket_sort_test.py ... [ 98%]

tests/ch09_search_and_sort/ex08_search_rotated_sorted_test.py ...... [100%]

=============== 645 passed in 1.97s ====================
```

当使用以下参数启动时，

```
$ python3 -m pytest --html=pytest-report.html
```

会生成一个额外的 HTML 格式的测试结果报告。你可以使用你喜欢的浏览器查看它。图 A-1 显示了一个示例。

![Image 16](img/index-639_1.jpg)

*图 A-1. 测试报告的 HTML 表示*

#### 从 IDE 执行测试

或者，直接在 IDE 中启动测试执行会更方便一些。但在这样做之前，必须正确配置 `pytest`。方便的是，`pytest` 已集成到流行的 IDE `PyCharm` 中。测试可以通过上下文菜单或 GUI 中的按钮来执行。这将产生类似于图 A-2 所示的输出。

![Image 17](img/index-640_1.png)

*图 A-2. 从 IDE 的 GUI 运行测试*

### A.1.4 处理预期异常

有时，测试用例需要检查处理过程中是否出现异常，如果没有出现异常则视为错误。一个例子是故意访问字符串中不存在的位置。结果应该是 `IndexError`。

为了在测试用例中处理预期异常，使其代表测试成功而非失败，必须使用 `with pytest.raises()` 来专门包围执行的功能：

```python
def test_str_to_number_invalid_input():
    with pytest.raises(ValueError):
        str_to_number("ABC")

def test_str_to_number_bonus_invalid_input():
    with pytest.raises(ValueError) as excinfo:
        str_to_number_bonus("0o128")
    assert str(excinfo.value).find("found digit >= 8") != -1

def test_fib_rec_wrong_input():
    with pytest.raises(ValueError) as excinfo:
        fib_rec(0)
    assert "n must be >= 1" in str(excinfo.value)
```

在第二个和第三个测试用例中，你可以看到访问抛出的异常内容是多么容易，例如检查文本或其他细节。

### A.1.5 使用 pytest 进行参数化测试

有时你需要测试大量的值集。为每个值集创建一个单独的测试函数会使测试模块变得相当臃肿和混乱。

为了更优雅地解决这个问题，有几种变体。它们都有各自的优缺点。

下面，假设要检查固定值范围或选定输入集的计算。

参数化测试允许你做到这一点：编写测试函数并定义一组输入和预期结果。基于此，测试框架会自动为所有指定的值组合执行测试函数。

#### 参数化测试简介

使用 `pytest`，定义参数化测试非常简单。你只需要进行适当的导入，然后如下指定所需的值：

```python
import pytest

@pytest.mark.parametrize("value1, value2, expected",
                         [("Micha", "Michael", 2),
                          ("rapple", "tables", 4)])
def test_edit_distance(value1, value2, expected):
    result = edit_distance(value1, value2)
    assert result == expected

@pytest.mark.parametrize("sorted_values, search_value, expected",
                         [([1, 2, 3, 4, 5, 7, 8, 9], 5, True),
                          ([1, 2, 3, 4, 5, 7, 8, 9], 6, False)])
def test_binary_search(sorted_values, search_value, expected):
    assert binary_search(sorted_values, search_value) == expected
```

1 如果值的数量巨大，对所有值进行检查并不是一个好主意，因为这通常会显著增加单元测试的执行时间，而不会带来任何真正的附加值。特别是在这里，建议使用等价类中的代表值，这应该会大幅减少测试用例的数量。详情请参考我的书《*Der Weg zum Java-Profi*》[Ind20]。

在代码中，你可以看到参数化测试必须使用 `@pytest.mark.parametrize` 进行注解。第一个参数指定参数名称和值的评估。这些值作为元组列表传递。对于每个指定为元组的参数化，都会创建并执行一个单独的测试用例。

#### 参数化测试的其他可能性

巧妙的是，在指定测试输入和结果时，可以使用所有集合字面量（即元组、列表、集合和字典）：


```python
@pytest.mark.parametrize("digits, value, expected",
    [([1, 2, 3, 4, 5, 6, 7, 8, 9], 100,
      {"1+23-4+5+6+78-9",
       "12+3+4+5-6-7+89",
       "123-45-67+89",
       "123+4-5+67-89",
       "123-4-5-6-7+8-9",
       "123+45-67+8-9",
       "1+2+3-4+5+6+78+9",
       "12+3-4+5+67+8+9",
       "1+23-4+56+7+8+9",
       "1+2+34-5+67-8+9",
       "12-3-4+5-6+7+89"})])
def test_all_combinations_with_value(digits, value, expected):
    result = all_combinations_with_value(digits, value)
    assert result == expected
```

## 附录 A pytest 简介

### A.2 关于 pytest 的进一步阅读

本附录仅提供了使用 `pytest` 进行测试的初步介绍，以便你更容易地理解示例。当然，还有更多内容有待探索，例如各种插件。关于如何正确使用 `pytest` 的更多信息，请参考以下书籍：

- *Python Testing with pytest: Simple, Rapid, Effective, and Scalable* by Brian Okken [Okk17]
- *pytest Quick Start Guide: Write better Python code with simple and maintainable tests* by Bruno Oliveira [Oli18]

## 附录 B 装饰器简介

在本附录中，我想介绍装饰器，这是另一个能够优雅地表达横切关注点解决方案的主题。装饰器对于参数检查等非常有用，并且在本书中主要用于高级递归主题。

装饰器允许你将已有的功能透明地添加到新功能中，而无需在函数本身的实现中进行扩展。尽管编写装饰器相当直接，但仍有一些细节需要注意。

让我们在检查函数参数时更仔细地看看这一点。

### B.1 通过装饰器进行参数检查

之前，你执行了各种参数检查，例如确保有效的值范围。在 Python 中，这些健全性检查可以外包给装饰器。因此，实际的函数代码可以尽可能贴近要解决的问题，而无需特殊处理。

一个检查正整数的函数可以实现如下，其中你将一个函数作为参数传递，并返回一个函数：

```python
def check_argument_is_positive_integer(unary_func):
    def helper(n):
        if type(n) == int and n > 0:
            return unary_func(n)
        else:
            raise ValueError("n must be positive and of type int")
    return helper
```

© Michael Inden 2022

M. Inden, *Python Challenges*, [`doi.org/10.1007/978-1-4842-7398-2_12`](https://doi.org/10.1007/978-1-4842-7398-2_12)

作为一个简单的使用示例，让我们考虑阶乘的计算，其中仍然包含参数检查：

```python
def factorial(n):
    if n <= 0:
        raise ValueError("n must be >= 1")
    if n == 1:
        return 1
    return n * factorial(n - 1)
```

要激活检查，你可以将上述函数与参数检查包装如下：

```python
factorial = check_argument_is_positive_integer(factorial)
```

也可以如下定义一个新函数：
