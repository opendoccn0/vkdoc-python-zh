# 七、回到循环

![A978-1-4842-1790-0_7_Figa_HTML.jpg](img/A978-1-4842-1790-0_7_Figa_HTML.jpg)

游戏包含许多复杂的循环。这是一个学习如何成为循环专家的挑战章节。如果你能理解这一章中的问题，在它结束时，你可以证明自己是一个循环专家。

如果成为循环专家不是你的目标，至少确保你能写出前八个问题的答案。那会给你足够的知识来继续这本书。(此外，作为一个循环专家从来没有给任何人带来过约会。除了土拨鼠日电影里的那个人。)

网上有答案的视频讲解，答案代码动画。只需点击“步骤”按钮，看看代码是如何运行的。

## 打印语句结束字符

默认情况下，`print`语句在输出内容的末尾放一个回车。正如我们在第一章中所解释的，回车符是一个将下一行输出移动到下一行的字符。大多数时候这是我们想要的。有时候不是。如果我们想在同一行上继续打印，我们可以改变最后打印的默认字符。这是我们更改结束字符之前的一个示例:

`print("Pink")`

`print("Octopus")`

…它将打印出:

`Pink`

`Octopus`

但是如果我们希望代码输出在同一行上打印，可以通过使用一个新选项来设置`end`字符来实现。例如:

`print("Pink", end="")`

`print("Octopus")`

这将打印:

`PinkOctopus`

我们也可以使用空格，而不是将其设置为空字符串:

`print("Pink", end=" ")`

`print("Octopus")`

这将打印:

`Pink Octopus`

这是另一个使用变量的例子:

`i = 0`

`print(i, end=" ")`

`i = 1`

`print(i, end=" ")`

这将打印:

`0 1`

## 高级循环问题

# 循环练习题

## 打印星号

编写代码打印10个星号（`*`），如下所示：`* * * * * * * * * *`。要求使用`for`循环，并且每次打印一个星号，而不是用一条`print`语句打印10个星号。这可以用两行代码完成：一个`for`循环和一个`print`语句。

当你想出答案或放弃后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/problem_1.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/problem_1.php)

## 打印不同数量的星号

编写代码打印以下内容：
```
* * * * * * * * * *
* * * * *
* * * * * * * * * * * * * * * * * * * *
```
这与上一个问题类似，但需要打印5个和20个星号。从上一个问题复制粘贴，并根据需要调整`for`循环。

当你想出答案或放弃后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/problem_2.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/problem_2.php)

## 打印10x10矩形

使用两个`for`循环，其中一个嵌套在另一个内部，打印以下10x10矩形：
```
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
```
首先，看看问题1。问题1中的代码生成1行星号。它需要重复10次。在查看答案之前，请至少花10分钟解决这个问题。

当你想出答案或放弃后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/10x10box.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/10x10box.php)

## 打印5x10矩形

使用两个`for`循环，其中一个嵌套，打印以下5x10矩形：
```
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *
```
这与上一个问题很像。尝试调整循环的范围，以找出传递给`range`函数的数字具体控制什么。

当你想出答案或放弃后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/problem_4.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/problem_4.php)

## 打印20x5矩形

使用两个`for`循环，其中一个嵌套，打印以下20x5矩形：
```
* * * * * * * * * * * * * * * * * * * *
* * * * * * * * * * * * * * * * * * * *
* * * * * * * * * * * * * * * * * * * *
* * * * * * * * * * * * * * * * * * * *
* * * * * * * * * * * * * * * * * * * *
```
同样，类似于问题3和问题4，但使用不同的范围值。

当你想出答案或放弃后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/problem_5.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/problem_5.php)

## 打印数字方阵

编写代码打印以下内容：
```
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8 9
```
使用两个嵌套循环。用循环打印第一行，而不是用：`print("0 1 2 3 4 5 6 7 8 9")`。

提示：首先，创建一个打印第一行的循环。然后将其包含在另一个循环中，重复该行10次。使用`i`或`j`变量作为程序打印的内容。这个例子和下一个例子有助于强化这些索引变量的作用。在查看答案之前，请至少花10分钟解决这个问题。花10分钟解决问题的过程远比答案本身重要。

[`ProgramArcadeGames.com/chapters/06_back_to_looping/number_square_answer.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/number_square_answer.php)

## 打印数字行

调整上一个程序以打印：
```
0 0 0 0 0 0 0 0 0 0
1 1 1 1 1 1 1 1 1 1
2 2 2 2 2 2 2 2 2 2
3 3 3 3 3 3 3 3 3 3
4 4 4 4 4 4 4 4 4 4
5 5 5 5 5 5 5 5 5 5
6 6 6 6 6 6 6 6 6 6
7 7 7 7 7 7 7 7 7 7
8 8 8 8 8 8 8 8 8 8
9 9 9 9 9 9 9 9 9 9
```

答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/problem_7.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/problem_7.php)

## 打印右上三角形

编写代码打印以下内容：
```
0
0 1
0 1 2
0 1 2 3
0 1 2 3 4
0 1 2 3 4 5
0 1 2 3 4 5 6
0 1 2 3 4 5 6 7
0 1 2 3 4 5 6 7 8
0 1 2 3 4 5 6 7 8 9
```

提示：这只是问题6，但内部循环不再循环固定次数。不要使用`range(10)`，而是调整该范围的大小。在至少花10分钟解决这个问题后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/top_right_triangle.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/top_right_triangle.php)

确保你能写出这个和之前问题的代码。是的，这种练习是工作，但它以后会有回报，从长远来看你会节省时间。

## 打印左下三角形

编写代码打印以下内容：
```
0 1 2 3 4 5 6 7 8 9
  0 1 2 3 4 5 6 7 8
    0 1 2 3 4 5 6 7
      0 1 2 3 4 5 6
        0 1 2 3 4 5
          0 1 2 3 4
            0 1 2 3
              0 1 2
                0 1
                  0
```

这个比较难。提示：需要两个循环在控制每一行的外部循环内部。首先，一个循环打印空格，然后一个循环打印数字。每一行都循环这两个。首先，尝试编写一个内部循环打印：
```
0 1 2 3 4 5 6 7 8 9
0 1 2 3 4 5 6 7 8
0 1 2 3 4 5 6 7
0 1 2 3 4 5 6
0 1 2 3 4 5
0 1 2 3 4
0 1 2 3
0 1 2
0 1
0
```
一旦这个工作了，在外部循环开始之后、已有的内部循环之前添加一个循环。使用这个新循环打印足够的空格来右对齐其他循环。在至少花10分钟解决这个问题后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/bottom_left_triangle.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/bottom_left_triangle.php)

## 打印乘法表

编写代码打印以下内容（对齐很难，至少先打印数字）：
```
1   2   3   4   5   6   7   8   9
2   4   6   8  10  12  14  16  18
3   6   9  12  15  18  21  24  27
4   8  12  16  20  24  28  32  36
5  10  15  20  25  30  35  40  45
6  12  18  24  30  36  42  48  54
7  14  21  28  35  42  49  56  63
8  16  24  32  40  48  56  64  72
9  18  27  36  45  54  63  72  81
```

提示：首先调整问题1的代码以打印：
```
0  0  0  0  0  0  0  0  0  0
0  1  2  3  4  5  6  7  8  9
0  2  4  6  8 10 12 14 16 18
0  3  6  9 12 15 18 21 24 27
0  4  8 12 16 20 24 28 32 36
0  5 10 15 20 25 30 35 40 45
0  6 12 18 24 30 36 42 48 54
0  7 14 21 28 35 42 49 56 63
0  8 16 24 32 40 48 56 64 72
0  9 18 27 36 45 54 63 72 81
```
然后调整代码以打印：
```
1  2  3  4  5  6  7  8  9
2  4  6  8 10 12 14 16 18
3  6  9 12 15 18 21 24 27
4  8 12 16 20 24 28 32 36
5 10 15 20 25 30 35 40 45
6 12 18 24 30 36 42 48 54
7 14 21 28 35 42 49 56 63
8 16 24 32 40 48 56 64 72
9 18 27 36 45 54 63 72 81
```
最后，使用`if`语句在打印的数字小于10时打印空格。在至少花10分钟解决这个问题后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/multiplication_table.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/multiplication_table.php)

## 打印顶部三角形

编写代码打印以下内容：
```
                  1
                1 2 1
              1 2 3 2 1
            1 2 3 4 3 2 1
          1 2 3 4 5 4 3 2 1
        1 2 3 4 5 6 5 4 3 2 1
      1 2 3 4 5 6 7 6 5 4 3 2 1
    1 2 3 4 5 6 7 8 7 6 5 4 3 2 1
  1 2 3 4 5 6 7 8 9 8 7 6 5 4 3 2 1
```

提示：首先编写代码打印：
```
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
1 2 3 4 5 6
1 2 3 4 5 6 7
1 2 3 4 5 6 7 8
1 2 3 4 5 6 7 8 9
```
然后编写代码打印：
```
1
1 2 1
1 2 3 2 1
1 2 3 4 3 2 1
1 2 3 4 5 4 3 2 1
1 2 3 4 5 6 5 4 3 2 1
1 2 3 4 5 6 7 6 5 4 3 2 1
1 2 3 4 5 6 7 8 7 6 5 4 3 2 1
1 2 3 4 5 6 7 8 9 8 7 6 5 4 3 2 1
```
最后，通过添加空格来打印最终答案。在至少花10分钟解决这个问题后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/top_triangle.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/top_triangle.php)

## 打印四分之三菱形

编写代码打印以下内容：
```
                  1
                1 2 1
              1 2 3 2 1
            1 2 3 4 3 2 1
          1 2 3 4 5 4 3 2 1
        1 2 3 4 5 6 5 4 3 2 1
      1 2 3 4 5 6 7 6 5 4 3 2 1
    1 2 3 4 5 6 7 8 7 6 5 4 3 2 1
  1 2 3 4 5 6 7 8 9 8 7 6 5 4 3 2 1
    1 2 3 4 5 6 7 8
      1 2 3 4 5 6 7
        1 2 3 4 5 6
          1 2 3 4 5
            1 2 3 4
              1 2 3
                1 2
                  1
```
这可以通过组合问题11和问题9来完成。在至少花10分钟解决这个问题后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/three_quarters.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/three_quarters.php)

## 打印完整菱形

编写代码打印以下内容：
```
                  1
                1 2 1
              1 2 3 2 1
            1 2 3 4 3 2 1
          1 2 3 4 5 4 3 2 1
        1 2 3 4 5 6 5 4 3 2 1
      1 2 3 4 5 6 7 6 5 4 3 2 1
    1 2 3 4 5 6 7 8 7 6 5 4 3 2 1
  1 2 3 4 5 6 7 8 9 8 7 6 5 4 3 2 1
    1 2 3 4 5 6 7 8 7 6 5 4 3 2 1
      1 2 3 4 5 6 7 6 5 4 3 2 1
        1 2 3 4 5 6 5 4 3 2 1
          1 2 3 4 5 4 3 2 1
            1 2 3 4 3 2 1
              1 2 3 2 1
                1 2 1
                  1
```
在至少花10分钟解决这个问题后，这里是答案：[`ProgramArcadeGames.com/chapters/06_back_to_looping/full_diamond.php`](http://ProgramArcadeGames.com/chapters/06_back_to_looping/full_diamond.php)

## 回顾

### 多项选择测验

What does this code display?
```python
for i in range(3):
    print("*")
```
* * *
***
0 1 2
012

What does this code display?
```python
for i in range(3):
    print(i, end="")
```
* * *
***
0 1 2
012

What does this code display?
```python
for i in range(3):
    print("*", end="")
for j in range(3):
    print("*", end="")
```
*   012012

`***` `***`
***
`***` `***` `***`
`******` (6 asterisks)
`*********` (9 asterisks)

What does this code display?
```python
for i in range(3):
    for j in range(3):
        print("*", end="")
```
*   012012

`***` `***`
***
`***` `***` `***`
`******` (6 asterisks)
`*********` (9 asterisks)

What does this code display?
```python
for i in range(3):
    for j in range(3):
        print("*", end="")
    print()
```
(9 asterisks in a vertical line.)
***
`***` `***` `***`
`*********` (9 asterisks)

What does this code display?
```python
for i in range(3):
    for j in range(3):
        print("*", end="")
    print()
```
(9 asterisks in a vertical line.)
***
`***` `***` `***`
`*********` (9 asterisks)

What does this code display?
```python
for i in range(3):
    for j in range(3):
        print("*", end="")
    print()
```
(9 asterisks in a vertical line.)
***
`***` `***` `***`
`*********` (9 asterisks)

What does this code display?
```python
for i in range(3):
    for j in range(3):
        print(i, end="")
    print()
```
`000` `111` `222`
`012` `012` `012`
`012` `345` `678`

### 简答工作表

对于前两个问题中的每一个，写出您对代码将会输出什么的最佳猜测。清楚地将此标记为您的猜测。然后运行代码并查看输出。写下你的猜测是否正确。如果不是，请简要描述不同之处及其原因。

预测代码将做什么对于编写程序和弄清楚为什么程序不按预期方式运行是很重要的。

What does this program print out? (Remember: TWO answers. Your guess and the actual result.)
```python
x = 0
while x < 10:
    print(x)
    x = x + 2
```

What does this program print out?
```python
x = 1
while x < 64:
    print(x)
    x = x * 2
```

Why is the `and x >= 0` not needed?
```python
x = 0
while x < 10 and x >= 0:
    print(x)
    x = x + 2
```

What does this program print out? (0 pts) Explain.
```python
x = 5
while x >= 0:
    print(x)
    if x == "1":
        print("Blast off!")
    x = x - 1
```

Fix the following code so it doesn’t repeat forever, and keeps asking the user until he or she enters a number greater than zero:
```python
x = float(input("Enter a number greater than zero: "))
while x <= 0:
    print("Too small. Enter a number greater than zero: ")
```

Fix the following code:
```python
x = 10
while x < 0:
    print(x)
    x - 1
print("Blast-off")
```

What is wrong with this code? It runs but it has unnecessary code. Find all the unneeded code. Also, answer why it is not needed.
```python
i = 0
for i in range(10):
    print(i)
    i += 1
```

Explain why the values printed for x are so different.
```python
# Sample 1
x = 0
for i in range(10):
    x += 1
for j in range(10):
    x += 1
print(x)

# Sample 2
x = 0
for i in range(10):
    x += 1
    for j in range(10):
        x += 1
print(x)
```

### 锻炼

查看附录中本章附带的练习“Loopy Lab”。