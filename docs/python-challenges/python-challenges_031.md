# **可能出现多次**

**break**

**return** prime_factors

**def** is_prime(all_primes, n):

**return** n **in** all_primes

**优化算法** 如果你审视刚刚开发的算法，可能会被其中的各种特殊处理所困扰。稍加思考，你可能会得出结论：无需单独检查数字 2，因为它本身也是质数。因此，这已被 while 循环覆盖。与其使用 break 来重复检查同一个数字，不如用 while 循环以更优雅的风格来表达。

经过这些初步考虑，你得到了以下实现：**def** calc_prime_factors_optimized(value):

all_primes = calc_primes_up_to(value)

prime_factors = []

remaining_value = value

**while** remaining_value > 1:

**for** current_prime **in** all_primes:

**while** remaining_value % current_prime == 0:

remaining_value = remaining_value // current_prime

prime_factors.append(current_prime)

**return** prime_factors

第 2 章 数学问题

**验证**

为了测试，请使用以下输入，它们展示了正确的运行结果：

**def** value_and_prime_factors():

**return** [(8, [2, 2, 2]),

(14, [2, 7]),

(42, [2, 3, 7]),

(1155, [3, 5, 7, 11]),

(2222, [2, 11, 101])]

@pytest.mark.parametrize("value, primefactors",

value_and_prime_factors())

**def** test_calc_prime_factors(value, primefactors):

**assert** calc_prime_factors(value) == primefactors

@pytest.mark.parametrize("value, primefactors",

value_and_prime_factors())

**def** test_calc_prime_factors_optimized(value, primefactors):

**assert** calc_prime_factors_optimized(value) == primefactors

**2.4 小结：你学到了什么**

本章介绍了基础数学知识中的模运算符，它在数字提取和校验和计算等方面至关重要。组合数学的练习展示了如何通过一些小技巧轻松地将运行时间降低一个数量级。此外，质数也提供了一些有趣的方面，例如其计算的各种变体。回顾来看，这实际上比最初想象的要简单得多。总的来说，在尝试为问题寻找解决方案时，应该对算法和方法有大致理解，因为这样一来，即使是质因数分解也可能不再那么令人望而生畏。

现在，让我们进入递归这一重要技术，它可以将一个更复杂的任务分解为几个更简单的子任务。

**第 3 章**

**递归**

在自然界和数学中，你可以找到***自相似性***或重复出现的结构，例如雪花、分形和朱利亚集，这些都是有趣的图形构造。

在这种情况下，我们称之为***递归***，意味着事物重复或彼此相似。就方法而言，这意味着它们调用自身。因此，一个重要的终止条件是以特殊输入值的形式出现，它会导致自我调用的结束。

**3.1 引言**

各种计算都可以描述为递归函数。其目标是将一个更复杂的任务分解为几个更简单的子任务。

**3.1.1 数学示例**

下面你将看到阶乘、求和以及斐波那契数的计算，这是递归定义的三个入门示例。

**示例 1：阶乘**

在数学上，正数 *n* 的***阶乘***定义为从 1 到 *n*（含）的所有自然数的乘积（即乘法）。在表示法上，感叹号放在相应数字之后。例如，5! 表示数字 5 的阶乘：

5! = 5 ∗ 4 ∗ 3 ∗ 2 ∗ 1 = 120

这可以推广如下：

*n*! = *n* ∗ ( *n* − 1) ∗ ( *n* − 2) ∗ *...* ∗ 2 ∗ 1

© Michael Inden 2022

M. Inden, *Python Challenges*, [`doi.org/10.1007/978-1-4842-7398-2_3`](https://doi.org/10.1007/978-1-4842-7398-2_3)

第 3 章 递归

基于此，推导出递归定义：

,

*n* 0, *n* 1

*n*! *n*.

*n* 1!, *n*

这里，倒写的“A”（∀）表示*对于所有*。

对于前几个 *n*，你得到以下数值序列：

**n**

**n!**

**在 Python 中计算阶乘** 让我们快速看一下阶乘的递归计算公式如何转化为同类的函数：**def** factorial(n):

**if** n < 0:

**raise** ValueError("n must be >= 0")

