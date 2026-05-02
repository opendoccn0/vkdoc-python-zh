![](images/979-8-8688-1799-1_CoverFigure.jpg)

ISBN 979-8-8688-1798-4e-ISBN 979-8-8688-1799-1 [https://doi.org/10.1007/979-8-8688-1799-1](https://doi.org/10.1007/979-8-8688-1799-1) © Chenyang Shi 2025 This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Apress imprint is published by the registered company APress Media, LLC, part of Springer Nature.

The registered company address is: 1 New York Plaza, New York, NY 10004, U.S.A.

*To Shuoshuo, Gilbert, Herbert, and*

*in loving memory of my grandparents, Youyu and Yanlan.*

# Introduction

The computer algorithms are the bedrock for the success of any IT professionals (software engineers or data scientists alike), yet they seem intimidating for many at first glance. They are intimidating because they are not easy and often cleverly designed. Simply memorizing the pseudocode/code is a recipe for frustration. Also, the fact that there are so many different algorithms often overwhelms the newcomers. I, like many others, realized the importance of algorithms quite early and have gone through various learning practices such as solving (thousands of) coding problems at online judge websites, taking university algorithm classes, and reading algorithm books written by university professors and industry experts. Despite all these efforts, it was a bit strange that I still felt “not good enough on algorithms.” It is this feeling that urges me to reflect on how to find an effective way of learning algorithms.

First, we need to acknowledge that algorithms are many and we cannot learn all of them. Instead, we should master the classic ones, which are the foundations for other modern or complex algorithms. We need to really understand the classic ones. Rote memorization leads nowhere. The academic algorithm books are great resources, but, in my experience, sometimes they tend to be too abstract and concise to follow. In contrast, some industry books are either oversimplified or just display the code snippets without explaining how they are come up with.

This book aims to bridge that gap. It covers major classic algorithms such as Greedy, Dynamic Programming, Breadth-First Search, and Depth-First Search, relates them to daily objects, and explains them from the ground-up. Real-life examples such as chess or business travels help the readers build intuition gradually with concrete examples. All algorithms are implemented in Python from scratch which can be used as future references.

There is no shortcut for mastering the algorithms. However, learning them with a fun yet easy-to-follow resource will make this journey pleasant – that is the purpose of the book.

## How This Book Is Organized

Each chapter of the book introduces one major type of algorithm and explains it with ample examples from easy to advanced. At the end of each chapter, a practical application of the algorithm discussed in the chapter is shown. All examples come with coding snippets written in Python from scratch.

Specifically, Chapter [1](#653035_1_En_1_Chapter.xhtml) introduces recursion, its fundamentals, and its application in a binary tree. Chapter [2](#653035_1_En_2_Chapter.xhtml) turns attention to divide-and-conquer where Merge Sort, Quick Sort, and Fast Fourier Transform are discussed in detail. Chapter [3](#653035_1_En_3_Chapter.xhtml) covers the Greedy method and its application in compressing data (Huffman coding). Chapter [4](#653035_1_En_4_Chapter.xhtml) focuses on Dynamic Programming (DP), a generic way to devise a DP solution, and its application in content-aware image resizing (seam carving). Chapter [5](#653035_1_En_5_Chapter.xhtml) explores the famous RSA Cryptosystem and various math fundamentals to understand RSA including the greatest common divisor and primality test. Chapter [6](#653035_1_En_6_Chapter.xhtml) changes the direction a bit and delves into more data science-themed Monte Carlo methods. It introduces random number generation, tests of the independence and uniformity of the computer-generated number sequences, and various applications of the Monte Carlo method, ranging from solving integrals to simulating the endemic. Chapter [7](#653035_1_En_7_Chapter.xhtml) discusses five important algorithms with a fictitious example of a travelling consultant and the ten most populous cities in the United States. The algorithms examined are Simulated Annealing, Genetic Algorithm, Dijkstra’s Algorithm, Gradient Descent, and K-means Clustering. Chapter [8](#653035_1_En_8_Chapter.xhtml) solves a variety of chess-inspired problems such as Knight’s Tour and Eight Queens and explains various algorithms such as Breadth-First Search, Depth-First Search, Backtracking, and Monte Carlo Tree Search.

Appendix A reviews the key concepts of the Python programming language. Appendix B helps readers set up a code environment for running the code snippets on their local machine. All references used in the book are listed in Appendix C.

## Source Code Listings

The source code listed in the book can be downloaded by visiting the book’s GitHub page at [`https://github.com/Apress/Mastering-Algorithms-with-Python`](https://github.com/Apress/Mastering-Algorithms-with-Python).

Any source code or other supplementary material referenced by the author in this book is available to readers on GitHub. For more detailed information, please visit https://www.apress.com/gp/services/source-code.

# Acknowledgments

I still remember that very moment one and a half years ago: I stood in front of my whiteboard, wrote down the names of the algorithms I knew, and said to myself, “Wait, maybe I can write a book myself.” Since then, I have dedicated my spare time to writing this book, and it was quite a remarkable journey.

I would like to thank Prof. Eric Vigoda and Prof. David Goldsman. The great courses I took from both at Georgia Tech, i.e., “Introduction to Graduate Algorithms” and “Simulation,” inspired a couple of chapters in the book. The excellent “Design and Analysis of Algorithms” and “Introduction to Algorithms” classes from MIT OpenCourseWare have introduced numerous curious learners worldwide, including myself, to the wonderful world of computer algorithms. Various great academic and industry books on the same topic have taught me the foundation of the algorithms. Last but not least, under the influence of my son, Gilbert, my recent obsession with chess has led to the last chapter of the book.

The book would not have been possible without the support from the wonderful staff members at Apress. I would like to thank Managing Director Welmoed Spahr, Acquisitions Editor Celestin John, Development Editor Jim Markham, and Coordinating Editor Gryffin Winkler. I am also grateful to Technical Reviewer Andrea Gavana for his in-depth comments for improving the book. Lastly, I would like to thank my family for their support and patience while I was writing the book.

# About the Author

# About the Technical Reviewer

# 1. Recursion

We encounter the idea of recursion very often in our daily lives without even knowing it. We have (grand) parents, and after a certain time, we will likely become (grand) parents ourselves. When we press the Delete button to delete a folder on a computer, the operating system checks if the folder contains subfolders and if any subfolder contains its own subfolders. The check is done recursively until every subfolder is detected at the deepest level. In computer science, recursion is an elegant technique to break down a complex problem that has repeated subproblems. The recursive code thus written is concise and intuitive. In this chapter, we will embark on a journey to learn the basics of recursion through a variety of practical examples.

## Basics of Recursion

When I was a kid, I enjoyed playing with the Russian doll I received as a gift from my mother. I was impressed to see that the smaller doll kept popping up from the bigger one and they all looked alike except for the size. Also, as a kid, I often asked my mother to tell me a story before sleep. Inspired by the Russian doll, I guess she could have told a story like this: Once there was a hill. On top of the hill, there was a temple. Inside the temple lived an old monk. And the old monk told a story to his apprentice. The story goes like this. *Once there was a hill. On top of the hill, there was a temple. Inside the temple lived an old monk. And the old monk told a story to his apprentice*…

That would have been a long, endless story and perhaps a boring one. Well. It might be. But both cases allure us to talk about the recursion in computer science. To implement a recursion algorithm, one must keep three things in mind:

1.  *The recursion function must have a base case.*

2.  *The recursion function must change its state and move toward the base case.*

3.  *The recursion function must call itself recursively.*

Let us take a simple example of calculating the factorial of an integer *n*. A recursive implementation of the factorial function is shown in Listing [1-1](#653035_1_En_1_Chapter.xhtml#PC1).

```
Listing 1-1
Implement a factorial function using recursion
```

Though simple, it does satisfy the three conditions we just mentioned. It does have a base case, that is, when *n* is 0 or 1, it returns 1\. The state of the `factorial` function does change by decreasing *n* by 1 each time. Finally, we do see the `factorial` function gets called inside itself.

Let us now examine what gets calculated in a sequential order. Suppose *n* = 5\. As shown in Figure [1-1](#653035_1_En_1_Chapter.xhtml#Fig1), `factorial(5)` is first called, but to evaluate it, we still need `factorial(4)`.

![Flow chart illustrating the recursive calculation of factorial(5) using a call stack. The left side shows the stack with entries from factorial(1) to factorial(5). The right side details the calculations: starting with " = 1 hit the base return 1", then "factorial(1) times 2 = 2", "factorial(2) times 3 = 6", "factorial(3) times 4 = 24", and "factorial(4) times 5 = 120". Arrows indicate the flow of the recursive calls and returns.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig1_HTML.jpg)

Figure 1-1

The call stack of a factorial function

Therefore, we temporarily put `factorial(5)` in a *call stack*. The same process applies to `factorial(4), factorial(3), and factorial(2)`. Finally, at `factorial(1)`, we hit the base case where we know the value of `factorial(1)` is 1. With the value of `factorial(1)` figured out, we can now evaluate `factorial(2),` which is `factorial(1)`× `2 = 2`. And in a sequential fashion, we obtain values for `factorial(3), factorial(4),` and finally `factorial(5)`.

Imagine what would happen if we forget to write a base condition. The new calculations will keep piling up in the call stack since *n* can always be decreased by 1\. The program will get stuck and run forever. This will cause a stack overflow error, such as `RecursionError``: maximum recursion depth exceeded in comparison` in Python. Here is an anecdote on this: A programmer’s wife asked her husband for an errand. “While you are out, buy some tomatoes.” He never went home, and the world runs out of tomatoes. Obviously, the poor wife forgot to specify the base case.

## Simple Recursion Examples

Let us now practice recursion with more examples. Suppose you are given a nonnegative integer *n* (i.e., an integer greater than or equal to 0) and you are tasked with finding the sum of all nonnegative integers up to *n*. Following the design principle of the factorial case discussed previously, we can first define a function for summation, say, `sum_n_integers(n)`. Then we shall consider the recursive relation between `sum_n_integers(n)` and `sum_n_integers (n-1)`. Obviously, `sum_n_integers (n)= sum_n_integers (n-1)+ n`. On top of that, we need to specify the base case. See lines 1 to 6 in Listing [1-2](#653035_1_En_1_Chapter.xhtml#PC2).

Next, let us look at the variant of the original problem: How to find the sum of an *array* of integers instead? Again, the key here is to figure out how the input parameter gets updated each time. Since the input is an array of integers, we can divide the array into two parts, i.e., the first number and the rest of the array or the last number and the rest of the array. Either way, the input array gets reduced by one in size each time, and when its size becomes 1, we return the only element in the array. Lines 8–11 and 13–16 in Listing [1-2](#653035_1_En_1_Chapter.xhtml#PC2) implement it in two ways.

```
Listing 1-2
Recursion functions for a sum of integers
```

It is worth mentioning that for these simpler examples, it is perhaps more straightforward to implement and debug them using an iterative way with a `for` or `while` loop. However, a recursive function could be more intuitive and concise for more complex problems, as we shall see in the following sections.

## Number of Paths in a Grid

Consider an *m* × *n* grid. You start from the top left and want to go to the bottom right. You are only allowed to go either down or right, one step at each move. How many unique ways can you find?

To begin with, let us draw an example grid of, say, 7 × 4; see Figure [1-2](#653035_1_En_1_Chapter.xhtml#Fig2). Since we start from the top left, we can assign coordinates to each cell of the grid. For example, the top left cell is at (1, 1) and the bottom right cell is at (7,4), etc. To count the unique ways to reach the goal cell, let us take a step back by looking at the number of ways to reach an arbitrary cell (*x*, *y*). It can only be reached either from the cell to the left or the one above it, since we are only allowed to make rightward or downward moves.

![Flow chart depicting a grid with labeled axes X and Y. The grid has a starting point labeled "Start" at position (1,1) and a goal labeled "Goal" at position (4,7). Arrows indicate movement from (x-1, y) to (x, y) and from (x, y-1) to (x, y), showing a path through the grid.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig2_HTML.jpg)

Figure 1-2

A grid of 7×4 and possible previous moves at a cell (x, y)

Therefore, we can write down the recursive relation as follows: *C**o**u**n**t*(*x*,*y*) = *C**o**u**n**t*(*x* − 1,*y*) + *C**o**u**n**t*(*x*,*y* − 1)

Next, we need to figure out the base cases. There are essentially two base cases, that is, when either *x* or *y* is 1 (see Figure [1-3](#653035_1_En_1_Chapter.xhtml#Fig3)). In both cases, there is only one way to reach the goal. The base cases therefore are *Count*(*x*,1)=*Count*(1, *y*) = 1.

![Flow chart depicting a grid with two paths. The horizontal path, labeled with "X" and "Y" axes, starts at "x = 1" and moves right from "Start" at position 1 to "Goal" at position 4\. The vertical path, labeled with "Y = 1" and "X" axes, starts at "Start" at position 1 and moves down to "Goal" at position 7\. Arrows indicate direction along the paths.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig3_HTML.jpg)

Figure 1-3

The base case when x= 1 or y = 1

We now have enough information to solve the problem. The code is in Listing [1-3](#653035_1_En_1_Chapter.xhtml#PC3).

```
Listing 1-3
Number of unique paths in a grid by recursion
```

In this book, we run the code using IPython, an interactive Python shell. The advantage of using it is that we can check the values of intermediate parameters interactively. After running the program, there are 84 unique ways to go from top left to bottom right for the given problem.

![Screenshot of a Python console displaying the command "run Listing_1_3_number_unique_paths.py" and the output "84".](images/653035_1_En_1_Chapter/653035_1_En_1_Figd_HTML.png)

## H-Tree

A fractal is an infinitely repeated pattern that is self-similar across different scales. There are many natural fractals such as Romanesco broccoli, tree branches, ice, snow, and rivers. Let us now construct a fractal called an H-tree with the help of a computer. As the name suggests, it is called H-tree because it has a basic motif of an H-like shape (see Figure [1-4](#653035_1_En_1_Chapter.xhtml#Fig4)).

![Tree diagram comparing two hierarchical structures. The left diagram shows a branching pattern with nodes labeled A, B, C, D, E, and F, connected by lines with a central node labeled O. The right diagram mirrors the left but with additional horizontal lines connecting nodes A, B, E, and F, indicating a different hierarchical relationship. Both diagrams use red lines to illustrate connections.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig4_HTML.jpg)

Figure 1-4

Examples of H-trees at different levels: levels 1 and 2

To begin, and at level 1, we draw an H with points A, B, C, D, E, F, O where O is the center point. The length of CD equals to that of AE and BF. Next, at level 2, we draw a new H pattern with A, B, E, F as the center points, respectively. And the side length of this new H pattern is reduced by half. And the pattern continues.

Due to this repeated nature, we can leverage recursion to draw H-trees on a computer. The recursion stops when the desired level is achieved. Inside the recursion function, we can keep track of the coordinates of points A, B, C, D, E, F, and O, which are calculated using a `length` parameter, and update the coordinates values upon a change of the level. For visualization, we can use the `matplotlib` package to draw a line to connect two points. The code is shown in Listing [1-4](#653035_1_En_1_Chapter.xhtml#PC4). At lines 4–5, the helper function `draw_line` is defined. Lines 8–9 specify the stopping condition. Lines 29–30 show that the `level` and `length` parameters get updated at each recursion call. The amount by which the `length` is reduced is controlled by the `factor` parameter. Here, the default value of `factor` is 4, i.e., reduce the `length` by half at each iteration.

```
Listing 1-4
The recursion code for drawing an H-tree
```

Shown in Figure [1-5](#653035_1_En_1_Chapter.xhtml#Fig5) are examples of H-trees at levels 3, 4, and 5.

![Three-panel circuit diagram showing progressively complex grid patterns. Each panel contains a network of interconnected red lines forming H-shaped structures. The left panel has a simple grid, the middle panel shows a denser arrangement, and the right panel displays the most intricate pattern. Axes are labeled with numerical values ranging from -2.0 to 2.0.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig5_HTML.jpg)

Figure 1-5

Computer art of an H-tree at levels 3, 4, and 5

## Tower of Hanoi

The legend of the Tower of Hanoi tells a story about the Kashi Vishwanath Temple in India. The Hindu temple houses three giant poles and 64 golden disks. The priests there were continuously moving disks among poles, one disk at a time. Based on the ancient prophecy, when the last disk is moved, the world would end. Based on the legend, the French mathematician Edouard Lucas developed the puzzle of the Tower of Hanoi (see Figure [1-6](#653035_1_En_1_Chapter.xhtml#Fig6)). The goal of the puzzle is to move all disks from the start pole to the target pole, subject to three rules:

![Illustration of the Tower of Hanoi puzzle. Three vertical rods labeled "start," "auxiliary," and "target" are shown. The "start" rod has four red disks of decreasing size stacked on it, while the "auxiliary" and "target" rods are empty. The image represents the initial setup of the puzzle.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig6_HTML.jpg)

Figure 1-6

Starting positions of the Tower of Hanoi

1.  Only one disk can be moved at a time.

2.  Only the disk on top of the piles can be moved.

3.  A larger disk may not be put on top of a smaller disk.

Suppose there are *n* disks in the starting positions. Mathematically, it can be proven that it requires at least 2^(*n*) – 1 steps to move all disks from the start pole to the target pole. If the priests in the legend can complete moving one disk in one second, it would require ~585 billion years to finish the task (as a reference, the age of the universe is ~13.8 billion years). Fortunately for us, the world will not end any time soon.

Now, let us turn our attention to figuring out the exact moves of disks with the help of a computer. The nature of the puzzle certainly yells at us to use recursion to solve it, but it is not obvious where to start. Never mind, let us start simple. Suppose there is only one disk: How do we move one disk from the first pole to the last? The answer is simple – we just move it directly in one step. How about two disks? We must use the second pole as an auxiliary pole and do it in the following three steps.

1.  Move the smaller disk from the first pole to the second pole.

2.  Move the larger disk from the first pole to the third pole.

3.  Move the smaller disk from the second pole to the third pole.

Let us now attempt to generate the steps for *n* disks. At first glance, it seems not immediately clear, as it would require many intermediate steps to move disks around. However, let us group the disks into two piles : the first pile is the top *n* − 1 disks, and the second is the largest one at the bottom. Think in terms of pile, rather than the individual disk. In this case, we would do it in three steps, as shown in Figure [1-7](#653035_1_En_1_Chapter.xhtml#Fig7) below.

![Flow chart illustrating the Tower of Hanoi problem-solving process. The chart shows four steps: 1\. Step 1: All discs are on the "start" peg. 2\. Step 2: Move -1 discs recursively to the "auxiliary" peg. 3\. Step 3: Move the last disc to the "target" peg. 4\. Finish: Move -1 discs recursively from "auxiliary" to "target" peg. The chart uses arrows to indicate the movement of discs between pegs, with labels such as "move -1 discs recursively" and "move last disc."](images/653035_1_En_1_Chapter/653035_1_En_1_Fig7_HTML.jpg)

Figure 1-7

A strategy to move n disks from the start to the target pole

1.  Move the *n* − 1 disks from the first pole to the second pole (Step 1 to Step 2).

2.  Move the largest disk from the first pole to the third pole (Step 2 to Step 3).

3.  Move the *n* − 1 disks from the second pole to the third pole (Step 3 to Finish).

What we propose for *n* disks resembles the two disks case, except that we will need to further figure out how to move *n* − 1 disks from the first pole to the second and from the second to the third pole. However, we can do it later and recursively using the same logic. Here we have successfully reduced the problem of moving *n* disks to moving *n* − 1 disks. We will do this repeatedly until we hit the base case where there is only one disk left.

Let us go about coding a solution. We can define a function `tower_of_hanoi` with input parameters of `num_disks, start_pole`, `auxiliary_pole`, and `target_pole` where the latter three describe the purpose of each pole more accurately than simply calling them first, middle, and last poles. In Listing [1-5](#653035_1_En_1_Chapter.xhtml#PC5), we first write down the base case at lines 2–3, i.e., when there is only one disk, we move it from the start pole to the target pole. At lines 5–7, we move the piles of disks in three steps as discussed above. First, we move *n* − 1 disks from the start pole to the auxiliary pole with the help of the target pole. Then, we move the largest disk from the start pole to the target pole. Finally, we move again *n* − 1 disks from the auxiliary pole to the target pole, with the help of the start pole. To our surprise, the code is quite simple, which is exactly the beauty of recursion.

```
Listing 1-5
The recursive code to solve the Tower of Hanoi
```

Let us try our problem for moving four disks. The 15-step instructions are printed out and shown below. We can see the first seven steps are dedicated to moving the top three disks from the start to the central pole, followed by a single step that moves the largest disc #4 from A to C, and followed by again seven steps to move the top three disks from the central pole to the destination.

![Screenshot of a Python script execution for solving the Tower of Hanoi puzzle. The script, "Listing_1_5_tower_of_hanoi.py," outputs a sequence of moves to transfer disks between three pegs labeled A, B, and C. The moves include instructions like "Move disk 1 from A to B" and "Move disk 4 from A to C," detailing the step-by-step process to solve the puzzle.](images/653035_1_En_1_Chapter/653035_1_En_1_Figg_HTML.png)

## Application

The binary tree is an important data structure in computer science and finds application in various real-world problems. In Chapter [8](#653035_1_En_8_Chapter.xhtml), we will discuss in detail how we can leverage trees to solve various chess-inspired problems. In this section, we will take an initial look at a binary tree and learn how to use recursion to do a traversal of the tree.

A classic binary tree is illustrated in Figure [1-8](#653035_1_En_1_Chapter.xhtml#Fig8). It is an upside-down tree compared with the trees we see in our daily lives.

![Diagram of a binary tree with nodes labeled 1 to 7\. Node 1 is the root, branching into nodes 2 and 3\. Node 2 further branches into nodes 4 and 5, while node 3 branches into nodes 6 and 7\. Each node is represented by a circle connected by lines, illustrating hierarchical relationships.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig8_HTML.jpg)

Figure 1-8

A computer representation of a binary tree

Each circle in the illustration is called a tree node which stores the value associated with the node. In the current example, each node stores an integer value, but it can store other types of information (e.g., a tuple). The top node is by convention called the *root* node. Each node in a binary tree can have up to two child nodes. In the example, the root node has two children – its left child of node 2 and right child of node 3\. The nodes at the bottom, i.e., nodes 4, 5, 6, 7, have no children and are thus called *leaf* nodes. Note that each node in the example has either 0 or 2 children. In a real application, it can have any of 0, 1, or 2 children.

The recursive nature of a binary tree can be seen in Figure [1-9](#653035_1_En_1_Chapter.xhtml#Fig9) below. The tree has essentially three components, i.e., root, left subtree, and right subtree. At the top level, the root is node 1\. The left subtree is another tree that consists of nodes 2, 4, 5, whereas the right subtree is comprised of nodes 3, 6, 7\. For the left subtree, its root is node 2, the left subtree is node 4 (with no children), and the right subtree is node 5 (also with no children). The right subtree rooted at node 3 shares the same traits as its left counterpart.

![Diagram of a binary tree structure. The root node is labeled "1," with two branches leading to the left and right subtrees. The left subtree contains nodes "2," "4," and "5," while the right subtree contains nodes "3," "6," and "7." Each node is connected hierarchically, illustrating a typical binary tree layout.](images/653035_1_En_1_Chapter/653035_1_En_1_Fig9_HTML.jpg)

Figure 1-9

A binary tree is recursive

One important traversal of a binary tree is pre-order traversal where it explores the tree in the order of root, left subtree, and right subtree. In our example, the pre-order traversal yields a sequence of integers in the order of 1 → 2 → 4 → 5 → 3 → 6 → 7. Pre-order traversal is the foundation for the Depth-First Search (DFS) algorithm which we will deep dive into in Chapter [8](#653035_1_En_8_Chapter.xhtml). Let us now implement the pre-order traversal with recursion.

To represent a binary tree in Python, for convenience, one typically uses a Python class as shown in lines 1–5 in Listing [1-6](#653035_1_En_1_Chapter.xhtml#PC6). It has an `__init__` constructor with `value`, `left` child, and `right` child initialized. Sometimes, one can also add a `parent` attribute to keep track of the parent of the current node, but it is optional. And the tree we have seen above can be constructed using code at lines 18–24\. At the end of the day, we are left with a root node, i.e., `TreeNode(1),` and can use it to access other nodes.

```
Listing 1-6
Pre-order traversal of a binary tree using recursion
```

The code for pre-order traversal is at lines 7–15 in Listing [1-6](#653035_1_En_1_Chapter.xhtml#PC6). Since we have decided to use recursion for this task, we define a helper function `preorder_helper` within the main function `pre_order_traversal` which calls itself at lines 12 and 13\. The helper function takes in a `node` as an input parameter and uses a `sequence` to store the integers. Following the order of exploration, i.e., root, left subtree, and right subtree, at line 11, we collect its value and save it to the `sequence` since it is at the root node; at line 12, we recursively explore the left subtree, whereas at line 13, we explore the right subtree in a recursive fashion. All these explorations happen only when the root node is not empty (i.e., line 10). If, for example, the traversal hits the children of leaf nodes, which contain null values, the exploration will skip those and move on to other non-null nodes. As expected, the code returns the desired sequence of numbers.

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_1_6_application_preorder.py` is executed, displaying the output: "Preorder traversal of the tree: [1, 2, 4, 5, 3, 6, 7]".](images/653035_1_En_1_Chapter/653035_1_En_1_Figi_HTML.png)

In addition to a pre-order traversal, there are other traversals such as in-order traversal and post-order traversal. To perform an in-order traversal, the left subtree is explored first, then the root, and finally the right subtree. In comparison, the post-order traversal explores the tree in the order of left subtree → right subtree → root. To implement in-order/post-order traversals recursively, we can largely reuse the pre-order traversal code – we only need to tweak the order of explorations of the tree (i.e., lines 11–13 in Listing [1-6](#653035_1_En_1_Chapter.xhtml#PC6)). The code for in-order and post-order traversals is shown in Listing [1-7](#653035_1_En_1_Chapter.xhtml#PC7).

```
Listing 1-7
In-order and post-order traversals of a binary tree using recursion
```

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_1_7_application_inorder_postorder.py` is executed. The output displays two tree traversal results: "Inorder traversal of the tree: [4, 2, 5, 1, 6, 3, 7]" and "Postorder traversal of the tree: [4, 5, 2, 6, 7, 3, 1]".](images/653035_1_En_1_Chapter/653035_1_En_1_Figk_HTML.png)

## Summary

In this first chapter, we learn the recursion, a technique foundational to many complex problems with repeated patterns. We learn the three basic steps, i.e., (1) define a base case, (2) find the recursive relation, and (3) recursively call the same function with state changes toward the base case. With these basics in mind, we can avoid the stack overflow issues when designing a recursive program. We also learn how a call stack works behind a recursive program. We then consolidate our understanding of recursion by looking at several examples and the real-world application of traversing a binary tree.

It is worth mentioning that most of the problems solvable by recursion can also be solved by using an iterative method. The iterative method is memory efficient as it does not require calling the same function repeatedly and putting intermediate operations onto a call stack. In comparison, the recursion method is more concise and easy to follow, significantly reducing the overhead of reading the code. Depending on the problem, it is up to the readers to pick up the more appropriate technique.

# 2. Divide and Conquer

The idea of divide-and-conquer is ubiquitous in our daily lives. When we pick up a new human language, we split our efforts into learning four basic subjects of a language, i.e., speaking, writing, reading, and listening. When a team of developers work on building a modern software program, they often divide the tasks: some members focus on back-end logic development, some on front-end User Interface (UI) design, some on the database, while others focus on product deployment using modern cloud technology. Divide-and-conquer is also a fundamental idea in computer science: it breaks down a complex problem into smaller problems (divide), attacks the subproblems separately (conquer), and combines the individual solutions to arrive at a final solution (combine). In this chapter, we will learn divide-and-conquer through a variety of examples, from guessing a number using binary search, merge sort/quick sort, through multiplication of two integers, to the Fast Fourier Transform. We will leverage the recursion technique we learned in Chapter [1](#653035_1_En_1_Chapter.xhtml) and apply it to implement divide-and-conquer solutions.

## Guess a Number

Two friends Alice and Bob are playing a game.

Alice: “Let us play a game of guessing numbers. I have one number from 1 to 100 in my mind. Can you guess it?”

Bob: “Well, that is 1 out of 100 probabilities.”

Alice: “But you can ask me if it is greater or smaller than X, and I will say yes or no. How many questions do you need to nail it?”

Bob: “Well, if I ask if it is greater than 50 and your answer is yes, then the number is within [51, 100] range. Or if the answer is no, it is within [1, 49]. Each time I ask a question, I can get rid of half of the numbers. Since 2⁷ =128 > 100, I will need at most seven questions to find the number!”

Bob is indeed correct. The search algorithm that narrows down the search space by half at a time is called *binary search*. The action of a binary search on finding a number is shown in Figure [2-1](#653035_1_En_2_Chapter.xhtml#Fig1).

![Flowchart depicting a decision tree for evaluating numbers. The process begins with "Is number ≥ 50?" and branches into "Yes" or "No" paths. Subsequent nodes include conditions like "Is number ≥ 75?", "Is number ≥ 88?", and so on, with further branching based on "Yes" or "No" responses. The tree includes numerical thresholds and outcomes, such as "≥ 94", "≥ 97", and "≥ 99", leading to final decisions marked as "Y" or "". A section is labeled "...not shown for brevity," indicating additional content not displayed.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig1_HTML.jpg)

Figure 2-1

The binary search tree diagram for guessing a number

We can use an iterative method with a `while` loop to implement it (see Listing [2-1](#653035_1_En_2_Chapter.xhtml#PC1)). The binary search is an example of a divide-and-conquer algorithm, and it has an efficient time complexity of O(log N) where N is the total number of elements. In the example below, it would take at most 6 guesses to guess 99.

```
Listing 2-1
Binary search for a number iteratively
```

![Screenshot of a Python script execution in a Jupyter Notebook. The script, "Listing_2_1_guess_number.py," runs a number guessing game. The initial guess is 50, followed by guesses of 75, 88, 94, 97, and finally 99\. The output states, "it takes 6 guesses to guess 99."](images/653035_1_En_2_Chapter/653035_1_En_2_Figb_HTML.png)

## Merge Sort

Binary search in the previous example is one use case of the generic divide-and-conquer algorithm that breaks a complex problem into smaller parts, processes them individually, and combines the results to reach the final result. Let us see how we can use divide-and-conquer to sort an array of integers. For example, we have an array of integers [5, -1, 0, 3, 2]; how should we go about sorting it?

One way is to pick up the first element, 5, and compare it with its neighbor, -1. Since it is bigger than its neighbor, we will swap it with its neighbor, and the array becomes [-1, 5, 0, 3, 2]. We repeat it three more times until 5 reaches the end of the array which becomes [-1, 0, 3, 2, 5]. Then we repeat the process for -1, 0, 3, and 2, respectively. We will need another swap of 3 and 2, and the array will be sorted. This is the process of the Bubble Sort as each number moves from left to right like a bubble (see Figure [2-2](#653035_1_En_2_Chapter.xhtml#Fig2)). Let us examine how many unit operations we need for Bubble Sort. In the worst case, we will need 4 + 3 + 2 + 1 = 10 unit operations. To generalize to an array of size N, we will need (N-1) + (N-2) + … + 2 + 1 = (N-1) × N / 2 times of operations. The time complexity asymptotes to N², and it is not very efficient. On the plus side, there is no additional space required because we just swap elements in the original array with no additional array created.

There is another sorting algorithm named Insertion Sort. It resembles how we arrange the cards in our hands when playing poker. Consider these numbers as poker cards. How shall we arrange them? The first card we receive is 5; we just hold it in our hand. The next one we get is -1; since it is smaller than 5, we put it to the left of 5\. Then 0 arrives; it will be sitting between -1 and 5\. Next, 3 arrives; it will be put between 0 and 5\. Finally, we will put 2 between 0 and 3\. Same as Bubble Sort, in the worst case, one will need to compare a pair of numbers 1 + 2 + 3 + 4 = 10 times. That is also an O(N²) algorithm.

There is also a Selection Sort algorithm. We start with the first element 5, find the minimum of the rest of the array [-1, 0, 3, 2], and swap with it if 5 is bigger. So, the array becomes [-1, 5, 0, 3, 2]. Repeat it for the second element; it becomes [-1, 0, 5, 3, 2], then [-1, 0, 2, 3, 5]. The last round does not change the result. Again, this is also an O(N²) algorithm. But all these three algorithms are in place without the need for additional space.

![The image is a table comparing three sorting algorithms: Bubble Sort, Insertion Sort, and Selection Sort. Each column shows the step-by-step process of sorting the array [5, -1, 0, 3, 2]. Red boxes highlight the elements being compared or swapped in each step. The Bubble Sort column shows multiple passes through the list, gradually moving the largest unsorted element to its correct position. Insertion Sort builds the sorted array one element at a time, inserting each new element into its correct position. Selection Sort repeatedly selects the smallest unsorted element and swaps it with the first unsorted position.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig2_HTML.jpg)

Figure 2-2

Illustrations of sorting an array using Bubble/Insertion/Selection Sort

The code implementations of Bubble/Insertion/Selection Sorts are in Listing [2-2](#653035_1_En_2_Chapter.xhtml#PC2).

![Python code screenshot showing a merge sort algorithm. The code defines two functions: `merge_lists` and `merge_sort`. The `merge_lists` function merges two sorted lists, while `merge_sort` recursively sorts an array by dividing it into halves. The main block tests the sorting with an unsorted array `[5, -1, 0, 3, 2]`, printing intermediate steps and the final sorted array. Key elements include list indexing, recursion, and print statements for debugging.](images/653035_1_En_2_Chapter/653035_1_En_2_Figd_HTML.png)

```
Listing 2-2
Code implementations of three naïve sorting algorithms
```

We can certainly sort an array of integers with a more efficient algorithm such as a Merge Sort algorithm.

Use the same array [5, -1, 0, 3, 2] as an example; starting with the original array, we divide it into two parts. Since the length of the array is 5, an odd number, we can decide that the first part has a length of 2, the second half 3\. We continue to divide the left half, [5, -1], into two parts, i.e., [5] and [-1]. We do the same for the right half, [0, 3, 2], into two parts, [0] and [3, 2]. [3, 2] will be further divided into [3] and [2]. The reason we recursively break down the array by half is that at the end of the splitting, we have the smallest array with a single element, such as [5], [-1], [0], [3], or [2], which are sorted by default.

With these sorted subarrays, we can merge them in a bottom-up fashion, layer by layer. For example, [5] and [-1] will be combined as [-1, 5]; [3] and [2] will be merged as [2, 3], which will be further combined with [0] to arrive at [0, 2, 3]. Finally merging [-1, 5] and [0, 2, 3], we have a sorted array [-1, 0, 2, 3, 5].

Do not forget the three basic elements when writing a recursive function: (1) define a base case to avoid stack overflow, (2) define a function which will be called itself inside the body of the function, and (3) the parameter of the function needs to be updated in the recursive case, which makes it edge toward the base case and finally exit the recursion.

Also, when merging two sorted arrays, one can use a two-pointer approach to iterate through both array elements step-by-step (see the `merge_lists` function in Listing [2-3](#653035_1_En_2_Chapter.xhtml#PC3)). During each comparison, the smaller element will be saved to an auxiliary array, and its pointer will be advanced one step. We repeat this until we reach the end of the array. Do not forget the elements from the array where the pointer still stays in the middle. Concatenate the elements past the pointer to the auxiliary array (Listing [2-3](#653035_1_En_2_Chapter.xhtml#PC3)).

```
Listing 2-3
Implementation of the Merge Sort
```

For our own curiosity, let us print out the intermediate steps for merging and reconstructing a binary tree for Merge Sort. As shown in Figure [2-3](#653035_1_En_2_Chapter.xhtml#Fig3), the function finishes processing the left subtree (a → b → c) and then the right subtree (d → e → f → g → h) and then merges the left subtree and the right subtree to update the root (c → h → i).

![Flow chart depicting a hierarchical structure with nodes and branches. The top node contains the values [5, -1, 0, 3, 2] and branches into two paths. The left path leads to a node with [5, -1], further splitting into nodes labeled 'a' and 'b'. The right path leads to a node with [0, 3, 2], branching into nodes 'd' and another node with [3, 2], which further splits into 'e' and 'f'. Red text highlights specific nodes and values, such as 'c [-1, 5]', 'i [-1, 0, 2, 3, 5]', 'h [0, 2, 3]', and 'g [2, 3]'.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig3_HTML.jpg)

Figure 2-3

The tree illustration of a Merge Sort process

![Python code snippet illustrating the quicksort algorithm. The function `quick_sort` takes an array `arr` and recursively sorts it. The pivot is the first element, and the array is divided into `left_part` and `right_part` based on comparison with the pivot. The sorted array is printed after merging. The main block demonstrates sorting an example array `[5, -1, 0, 3, 2]`.](images/653035_1_En_2_Chapter/653035_1_En_2_Figf_HTML.png)

The way we write our recursive code at lines 21, 23, and 25 (where we explore the left part first, then the right part, and finally merge the left and right parts) dictates that it is a pre-order traversal of the tree.

Let us examine the time complexity. We break down the array recursively by half. The height of the tree will be O(log N). At each layer, we merge the sorted arrays, which has a linear time O(N). The final time complexity will be O(NlogN). As for the space complexity, we used the auxiliary array to collect the sorted results. Since we have N elements, the space complexity will be O(N). Compared with Bubble Sort, Insertion Sort, and Selection Sort, Merge Sort is quicker but at the expense of additional space.

## Quick Sort

Quick Sort is another efficient algorithm for sorting. Let us use the same array [5, -1, 0, 3, 2] as an example. Similar to Merge Sort, in Quick Sort, the array is recursively broken into smaller ones. Unlike Merge Sort that splits the array in half, Quick Sort designates a *pivot* and uses that pivot to divide the array into three parts, i.e., the array with numbers smaller than or equal to the pivot, the pivot array (with a single element), and the array with numbers greater than the pivot. To choose a pivot, we can randomly pick a number in the array as a pivot or, even simpler, pick the first element as a pivot.

If we choose the first number as the pivot, the original array [5, -1, 0, 3, 2] will be broken into [-1, 0, 3, 2], **[5]**, and []. In the next round, [-1, 0, 3, 2] will be divided into [], **[-1]**, and [0, 3, 2]. Then [0, 3, 2] becomes [], **[0]**, and [3, 2]. [3, 2] becomes [2], **[3]**, and []. See Figure [2-4](#653035_1_En_2_Chapter.xhtml#Fig4) below; the pivot is highlighted in blue.

![Flowchart illustrating the quicksort algorithm. The initial array is [5, -1, 0, 3, 2]. The process involves selecting pivot numbers, highlighted in blue, and sorting subarrays, highlighted in red. The flowchart shows recursive partitioning of the array into smaller subarrays until fully sorted. The final sorted array is [-1, 0, 2, 3, 5]. Arrows indicate the direction of sorting steps.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig4_HTML.jpg)

Figure 2-4

The tree illustration of a Quick Sort process

Similar to Merge Sort, once we have a single-element array, by definition, it is sorted. What we need to do next is to merge them together, i.e., concatenate [left] + [pivot] + [right], bottom-up, and in a recursive fashion, to arrive at the sorted array.

The code implementation of Quick Sort is similar to that of Merge Sort (Listing [2-4](#653035_1_En_2_Chapter.xhtml#PC4)).

```
Listing 2-4
Implementation of the Quick Sort
```

![Screenshot of a Python script execution showing the quick sort algorithm. The script, "Listing_2_4_quick_sort_special_case.py," processes an array, dividing it into left and right parts. The left parts are empty, while the right parts progressively sort the array: [0, 2, 3, 5], [2, 3, 5], [3, 5], and [5]. The final merged sorted array is [-1, 0, 2, 3, 5].](images/653035_1_En_2_Chapter/653035_1_En_2_Figh_HTML.png)

For the time complexity, we see a similar tree diagram in Figure [2-4](#653035_1_En_2_Chapter.xhtml#Fig4) as in Figure [2-3](#653035_1_En_2_Chapter.xhtml#Fig3), with an average height of log (N). In the average case, the time will be O(N log N). In terms of space complexity, we have used an auxiliary array, so the space complexity will be O(N).

Unlike Merge Sort where the array is broken into halves, here in Quick Sort, the sizes of the smaller arrays can be skewed. Consider this special scenario of an array [-1, 0, 2, 3, 5], where all numbers are already sorted. In such a case, the tree diagram will become extremely unbalanced. The height of the tree is not log(N) but N (see Figure [2-5](#653035_1_En_2_Chapter.xhtml#Fig5)). In sum, the time complexity for Quick Sort is on average O(NlogN), but in the worst case, it becomes O(N²).

![Flow chart illustrating the quicksort algorithm. The process begins with the array `[-1, 0, 2, 3, 5]`. The pivot numbers, highlighted in blue, are `-1`, `0`, `2`, and `3`. Sorted subarrays, shown in red, are `[-1, 0, 2, 3, 5]`, `[0, 2, 3, 5]`, `[2, 3, 5]`, and `[3, 5]`. The chart details the recursive partitioning and sorting steps, with branches labeled from `a` to `h`. The note at the bottom clarifies that blue indicates pivot numbers and red indicates sorted subarrays.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig5_HTML.jpg)

Figure 2-5

The tree illustration of a Quick Sort for an already-sorted array

![Python code implementing a recursive function `multiply_n_bits_integers(x, y)` to multiply two integers using binary representation. The function converts integers to binary, splits them, and recursively calculates the product. It includes a base case for single-bit integers and adjusts for odd-length binaries. The code also contains test cases to verify the function's correctness.](images/653035_1_En_2_Chapter/653035_1_En_2_Figi_HTML.png)

## Multiplication of Two Positive Integers

Let us continue our journey with divide-and-conquer by looking at the problem of multiplying two positive n-bit integers, say P and Q. The integers can be represented in binary format. For example, let P =11 which is (1011)[2] and Q = 9 which is (1001)[2]. And we are tasked with finding the product of (1011)[2] and (1001)[2]. Using the elementary-school multiplication technique, this would require 4×4 multiplication and seven addition operations for this example, yielding (1100011)[2], which is 99 (Figure [2-6](#653035_1_En_2_Chapter.xhtml#Fig6)). The time complexity is dominated by the multiplication step and asymptotes to O(n²) with n being the number of bits for the integers.

![Binary multiplication of two numbers: (1011)_2 and (1001)_2\. The process shows partial products: (1011)_2, (0000)_2, (0000)_2, and (1011)_2, resulting in the final product (1100011)_2.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig6_HTML.jpg)

Figure 2-6

Multiplying two binary numbers using basic math

Can we do better than the grade-school technique? Let us break each number into two equal parts based on the number of bits, and see if we can reconstruct the original number using both parts.

If breaking the number (1011)[2] into two equal parts, the left part will be (10)[2] and the right part will be (11)[2]. And (1011)[2] = (10)[2] × 2² + (11)[2]. In general, for an n-bit integer P, it can be reconstructed by *P* = *P*[*L*]2^(*n*/2) + *P*[*R*]

Now do the same breakdown for the other integer Q, and see what the multiplication leads to. The derived result is shown below:

*P* = *P*[*L*]2^(*n*/2) + *P*[*R*], *Q* = *Q*[*L*]2^(*n*/2) + *Q*[*R*] *P* × *Q* = (*P*[*L*]2^(*n*/2)+*P*[*R*]) × (*Q*[*L*]2^(*n*/2)+*Q*[*R*])  = *P*[*L*]*Q*[*L*]2^(*n*) + 2^(*n*/2)(*P*[*L*]*Q*[*R*]+*P*[*R*]*Q*[*L*]) + *P*[*R*]*Q*[*R*] (1)

We still need a total of four multiplication steps for cross products of both parts of P and Q. It does not seem to improve relative to our naïve approach above. Yes, in its current form, it does not improve. The key idea is that the multiplication is expensive, but the addition is cheap time-wise. Maybe we can reduce the two multiplications in the middle term of Equation ([1](#653035_1_En_2_Chapter.xhtml#Equ1)) to one multiplication? Observe: (*P*[*L*]+*P*[*R*]) × (*Q*[*L*]+*Q*[*R*]) = *P*[*L*]*Q*[*L*] + (*P*[*L*]*Q*[*R*]+*P*[*R*]*Q*[*L*]) + *P*[*R*]*Q*[*R*].

Then the middle term in (1) can be obtained by (*P*[*L*]*Q*[*R*]+*P*[*R*]*Q*[*L*]) = (*P*[*L*]+*P*[*R*]) × (*Q*[*L*]+*Q*[*R*]) − *P*[*L*]*Q*[*L*] − *P*[*R*]*Q*[*R*]

And plug this into the original Equation ([1](#653035_1_En_2_Chapter.xhtml#Equ1)), we have: *P* × *Q* = *P*[*L*]*Q*[*L*]2^(*n*) + 2^(*n*/2)((*P*[*L*]+*P*[*R*])×(*Q*[*L*]+*Q*[*R*])−*P*[*L*]*Q*[*L*]−*P*[*R*]*Q*[*R*]) + *P*[*R*]*Q*[*R*]

Let us denote *A* = *P*[*L*]*Q*[*L*], *B* = *P*[*R*]*Q*[*R*], *C* = (*P*[*L*] + *P*[*R*]) × (*Q*[*L*] + *Q*[*R*]), then *P* × *Q* = *A* × 2^(*n*) + 2^(*n*/2)(*C*−*A*−*B*) + *B* (2)

Indeed, we now only need to evaluate three multiplications instead of four.

If we recursively break down the integers into two parts and at each level evaluate the product for each part by finding its own A, B, C, we shall have a more efficient algorithm than *O*(*n*²). Suppose the number of operations needed is *T*(*n*) and *n* is the number of bits for each integer. Then

*T*(*n*)=3$\times T\left( \frac{n}{2} \right) + O(n)$

where O(n) is the time required for piecing together A, B, C using unit operations in Equation ([2](#653035_1_En_2_Chapter.xhtml#Equ2)).

By master theorem [1], which says if $T(n) = aT\left( \frac{n}{b} \right) + O\left( n^{d} \right)$ for some constants a>0, b>1, d≥0, then $T(n) = \left\{ \begin{matrix} {O\left( n^{d} \right)\ \mathit{if}\ d > \mathit{\log}b^{a}} \\ {O\left( {n^{d}\mathit{logn}} \right)\ \mathit{if}\ d = \mathit{\log}b^{a}} \\ {O\left( n^{\mathit{\log}b^{a}} \right)\mathit{if}\ d < \mathit{\log}b^{a}} \\ \end{matrix} \right.$

Plug in *a* = 3, *b* = 2, and *d* = 1; we have *T*(*n*) = *O*(*n*^(*log* *b*^(*a*))) = *O*(*n*^(log 2³)) ≅ *O*(*n*^(1.58)).This is indeed more efficient than the naïve method,which requires a O(n² )

Let us go over a concrete example; for example, use the same 11×9 example. Since both integers have four bits, they can be divided each into two equal parts. As shown in Figure [2-7](#653035_1_En_2_Chapter.xhtml#Fig7), to calculate the product of 11 and 9, we need values for A, B, and C as defined in Equation (2), where *A* = (10)[2] × (10)[2], *B* = (11)[2] × (01)[2], and *C* = ((10)[2] + (11)[2]) × ((10)[2] + (01)[2]), respectively.

![Flow chart illustrating binary multiplication. The chart shows the multiplication of binary numbers (1011)_2 and (1001)_2\. The process is broken down into smaller binary components: (10)_2, (11)_2, (10)_2, and (01)_2, further decomposed into (1)_2, (0)_2, and (1)_2\. Arrows indicate the flow of operations.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig7_HTML.jpg)

Figure 2-7

Diagram for the multiplication of two binary numbers

Let us calculate A and B; see Figure [2-8](#653035_1_En_2_Chapter.xhtml#Fig8). We obtain the values for A and B recursively by further splitting them to single digits (note the A’, B’, and C’ in Figure [2-8](#653035_1_En_2_Chapter.xhtml#Fig8) are operated on single bits). When *we only have a single bit left, we simply calculate their product and return the value*. In the end, we get A = 2×2 = 4 and B = 3×1=3, respectively.

![Tree diagram illustrating binary multiplication for two calculations, labeled A and B. For Calculate A: - Binary numbers (10)_2 and (10)_2 are multiplied. - The tree structure shows branches leading to (1)_2, (0)_2, (1)_2, and (0)_2\. - Calculations include P_L = (1)_2 = 1, P_R = (0)_2 = 0, Q_L = (1)_2 = 1, Q_R = (0)_2 = 0, = 2\. - Resulting in 2 × 2 = (10)_2 × (10)_2 = 4\. For Calculate B: - Binary numbers (11)_2 and (01)_2 are multiplied. - The tree structure shows branches leading to (1)_2, (1)_2, (0)_2, and (1)_2\. - Calculations include P_L = (1)_2 = 1, P_R = (0)_2 = 0, Q_L = (0)_2 = 0, Q_R = (1)_2 = 1, = 2\. - Resulting in 3 × 1 = (10)_2 × (01)_2 = 3\. The diagram highlights the binary multiplication process and the resulting calculations.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig8_HTML.jpg)

Figure 2-8

Detailed procedures to calculate A and B in the given example

The tricky part is for calculating C (Figure [2-9](#653035_1_En_2_Chapter.xhtml#Fig9)).

![The image shows a mathematical expression involving binary numbers. The task is to calculate C using the formula: [ C = ((10)_2 + (11)_2) times ((10)_2 + (01)_2) = (101)_2 times (11)_2 ] Below the formula, a breakdown of the binary multiplication is illustrated, showing the components: - (101)_2 and (11)_2 are multiplied. - The result is decomposed into (10)_2, (1)_2, (1)_2, and (1)_2 in a red box. The image demonstrates binary addition and multiplication.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig9_HTML.jpg)

Figure 2-9

An initial attempt to calculate C

After summing up the left and right parts of integer P, we get (101)[2] with three bits. It is not obvious how to divide it into two halves. Also, the summed counterpart for Q is (11)[2] with two bits, which is different from three bits. This makes us wonder: For the algorithm to work, do we require both input integers with an equal even number of bits?

Ideally, we aim for a more generic multiplication algorithm that works for any pair of positive integers. Also, even if the integer has an even number of bits, during recursion, it could still have an odd number of bits. For example, if we start with a number with six bits, then during the next round of recursion, it will be reduced to three bits.

Here is a way to deal with this. Given two integers P and Q, with numbers of bits *n*[*1*], and *n*[*2*], respectively.

*   Find *n = max(n*[*1*], *n*[*2*]*)*.

*   If *n* is odd, add 1, else do nothing.

*   Pad zeros to the left of P and Q, respectively, to make the length equal to *n*.

This way, at each time, we are guaranteed to have an even number of bits for both integers which can be divided by 2\. Let us try this new method to recalculate C with (101)[2] ×(11)[2]. The process is displayed in Figure [2-10](#653035_1_En_2_Chapter.xhtml#Fig10). It works ! It gives the correct value for 5×3.

![Flow chart illustrating the calculation of C in binary. The equation is C = ((10)_2 + (11)_2) times ((10)_2 + (01)_2) = (101)_2 times (11)_2 . The chart shows binary multiplication steps with branches for each operation, including (01)_2 times (00)_2 and (01)_2 times (11)_2, leading to results of 0 and 3, respectively. The final calculation is detailed as ((01)_2 + (01)_2) times ((00)_2 + (11)_2) = (101)_2 times (11)_2 = 15 .](images/653035_1_En_2_Chapter/653035_1_En_2_Fig10_HTML.jpg)

Figure 2-10

An improved procedure to calculate C

Now if we plug in A=4, B=3, and C=15 into Equation ([2](#653035_1_En_2_Chapter.xhtml#Equ2)), we get 11×9 = (1011)[2]× (1001)[2] = 99\. See detailed calculation in Figure [2-11](#653035_1_En_2_Chapter.xhtml#Fig11).

![Flow chart illustrating binary multiplication using a tree structure. The top level shows the binary numbers (1011)_2 and (1001)_2 being multiplied. The tree branches into smaller binary components: (10)_2, (11)_2, (10)_2, and (01)_2, further breaking down into (1)_2 and (0)_2\. Below the tree, calculations are shown: P_L = (10)_2 = 2, P_R = (11)_2 = 3, Q_L = (10)_2 = 2, Q_R = (01)_2 = 1, = 4\. The equations A = P_L times Q_L = 4, B = P_R times Q_R = 3, and C = (P_L + P_R) times (Q_L + Q_R) = 15 are displayed. The final calculation 11 times 9 = (1011)_2 times (1001)_2 = Ax2^ + 2^{/2} times (C-A-B) + B = 4 times 16 + 2^2 times (15-4-3) + 3 = 99 is shown.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig11_HTML.jpg)

Figure 2-11

The calculation of 11× 9 by leveraging results from binary numbers half of the original size recursively

The code implementation is now straightforward; see Listing [2-5](#653035_1_En_2_Chapter.xhtml#PC5).

```
Listing 2-5
Multiplying two n-bit integers using recursion
```

Let us test our code with more examples. As expected, it works for both examples 11×9 and 123× 45678.

![Python code for Fast Fourier Transform (FFT) and Inverse Fast Fourier Transform (IFFT). The script includes functions for computing FFT (`fast_fourier_transform`) and IFFT (`inverse_fourier_transform`), using recursive helper functions. It also demonstrates polynomial multiplication using FFT. Key variables include `X_even`, `X_odd`, `Y`, and `C_X`. Mathematical operations involve complex numbers and the use of `pi` and `sqrt` from the math library.](images/653035_1_En_2_Chapter/653035_1_En_2_Figk_HTML.png)

## Fast Fourier Transform

The next problem is about polynomial multiplication. Suppose we have two polynomials:

*a*(*x*) =  − 5 + 4*x* + 3*x*² + 2*x*³ and *b*(*x*) =  − 2 + 2*x* + 3*x*² + 5*x*³.

The goal is to find the coefficients of their product *c*(*x*).

The naïve approach would be calculating the cross-product term one by one and then regrouping based on the degree of the polynomial. It is the technique we learned in middle school. The process is as follows: *c*(*x*) = (10−10*x*−15*x*²−25*x*³)+ (−8*x*+8*x*²+12*x*³+20*x*⁴)+ (−6*x*²+6*x*³+9*x*⁴+15*x*⁵)+ (−4*x*³+4*x*⁴+6*x*⁵+10*x*⁶)  = 10 − 18*x* − 13*x*² − 11*x*³ + 33*x*⁴ + 21*x*⁵ + 10*x*⁶.

The calculation is correct. But how many elementary calculations did we just do? Well, there are four coefficients each from *a*(*x*) and *b*(*x*). So, the number of multiplications is 4 × 4 = 16\. In addition, the regroup step for each degree of polynomial has a total of 1 + 2 + 3 + 4 + 3 + 2 + 1 = 15 additions. In general, if *a*(*x*) and *b*(*x*) each has N terms, the time complexity will be O(N²).

Naturally, the question is, can we do better than this? At first glance, it seems we cannot bypass the multiplication of the coefficients, which requires O(N²) and dictates the time. However, this is because we represent the polynomial as coefficient, such as [-5, 4, 3, 2] for *a*(*x*) and [−2, 2, 3, 5] for *b*(*x*); the time required is in the order of O(N²). But how about we represent the polynomial in *another form*? That is, instead of using coefficient representation, how about we represent it using values? For example, we know a linear line can be uniquely determined by two points. Likewise, a quadratic curve can be uniquely determined by three points. In general, a polynomial with a degree of *d* will be uniquely determined by *d + 1* points.

In value representation, we can represent *a*(*x*) by arbitrary four points that sit on the curve, say [(−2, −17), (−1, −8), (0, −5), (1, 4)]. Same for *b*(*x*), we can choose [(−2, −34), (−1, −6), (0, −2), (1, 8)]. Since the highest degree of polynomial is 6 for *c*(*x*), to uniquely determine it, we will need seven points. Let us add three more points to values for *a*(*x*) and *b*(*x*). We have:

[(-3, -44), (-2, -17), (-1, -8), (0, -5), (1, 4), (2, 31), (3, 88)] → *a*(*x*)

[(-3, -116), (-2, -34), (-1, -6), (0, -2), (1, 8), (2, 54), (3, 166)] → *b*(*x*)

Calculating the points for *c*(*x*) now becomes straightforward – we can multiply the *y* coordinates from *a*(*x*) and *b*(*x*) in linear time (see plots in Figure [2-12](#653035_1_En_2_Chapter.xhtml#Fig12)).

[(-3, 5104), (-2, 578), (-1, 48), (0, 10), (1, 32), (2, 1674), (3, 14608)] → *c*(*x*)

![A line graph displaying three functions: a(x) in blue, b(x) in black, and c(x) in green. The x-axis ranges from -1.0 to 1.0, and the y-axis ranges from -10 to 50\. The green line starts high, decreases, and then rises sharply. The black line shows a slight upward trend, while the blue line remains mostly flat with a slight increase. A legend in the top right corner identifies the lines.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig12_HTML.jpg)

Figure 2-12

Plots of a(x), b(x), and c(x) from -1 to 1

But wait! Although calculating the points for *c*(*x*) based on value representations of *a*(*x*) and *b*(*x*) takes linear time, to calculate the value representations for *a*(*x*) and *b*(*x*), each still takes O(N²) time. There seems to be no improvement over the naïve approach.

Previously, we arbitrarily chose *x* = [-3, -2, -1, 0, 1, 2, 3] for representing *a*(*x*) and *b*(*x*) perhaps for convenience. However, if we choose these *x* points wisely, the number of computations can be reduced. As a matter of fact, the time will become O(NlogN), which hints at divide-and-conquer!

Let us now focus on a(*x*)= –5 + 4*x* + 3*x*² + 2*x*³. We know we will have to find four unique points to represent it. What if I tell you the four points chosen are $\omega^{0},\mspace{14mu}\omega^{1},\mspace{9mu}\omega^{2},\mspace{9mu}\omega^{3}\ {where}\ \omega = e^{\frac{2\pi i}{n}} = e^{\frac{2\pi i}{4}}\text{.}$ This is certainly out of nowhere, but let us just give it a try. In such case, *ω*⁰ = 1, *ω*¹ = *i*, *ω*² = –1, *ω*³ =–*i*. Let us plug in these points to *a*(*x*) and evaluate: *a*(*ω*⁰) =  − 5 + 4(*ω*⁰) + 3(*ω*⁰)² + 2(*ω*⁰)³ = 4 *a*(*ω*¹) =  − 5 + 4(*ω*¹) + 3(*ω*²)² + 2(*ω*³)³ =  − 8 + 2*i* *a*(*ω*²) =  − 5 + 4(*ω*²) + 3(*ω*²)² + 2(*ω*²)³ =  − 8 *a*(*ω*³) =  − 5 + 4(*ω*³) + 3(*ω*³)² + 2(*ω*³)³ =  − 8 − 2*i*

Rearrange it in matrix format: $\begin{bmatrix} {a\left( \omega^{0} \right)} \\ {a\left( \omega^{1} \right)} \\ {a\left( \omega^{2} \right)} \\ {a\left( \omega^{3} \right)} \\ \end{bmatrix} = \begin{bmatrix} 1 & \omega^{0} & \omega^{0} & \omega^{0} \\ 1 & \omega^{1} & \omega^{2} & \omega^{3} \\ 1 & \omega^{2} & \omega^{4} & \omega^{6} \\ 1 & \omega^{3} & \omega^{6} & \omega^{9} \\ \end{bmatrix}\begin{bmatrix} a_{0} \\ a_{1} \\ a_{2} \\ a_{3} \\ \end{bmatrix}$

You must be curious: Why do we pick up complex numbers *ω*⁰, *ω*¹, *ω*², *ω*³, and what are these values [4, −8 + 2*i*, −8, −8 − 2*i*]? These values are the Fourier transform of the coefficients of *a*(*x*). The complex numbers thus chosen are for a quick calculation of Fourier transform, a.k.a. the Fast Fourier Transform (FFT). The $\omega = e^{\frac{2\pi i}{n}}$ term is the nth root of unity, that is, it is the solution to *ω*^(*n*) = 1\. If there are two coefficients for *a*(*x*) (N = 2), we would propose a value representation at *a*(*ω*⁰) and *a*(*ω*¹) where $\omega = e^{\frac{2\pi i}{2}}\text{;}$ likewise, for N = 4, we would use *a*(*ω*⁰), *a*(*ω*¹), *a*(*ω*²), and *a*(*ω*³) where $\omega = e^{\frac{2\pi i}{4}}$, and for N = 8, we instead propose *a*(*ω*⁰), …, *a*(*ω*⁷) where $\omega = e^{\frac{2\pi i}{8}}$. The evaluation of these *ω* values is summarized in Table [2-1](#653035_1_En_2_Chapter.xhtml#Tab1) for N = 2, 4, and 8, respectively.

If we examine Table [2-1](#653035_1_En_2_Chapter.xhtml#Tab1) closely, we notice that we do not need to calculate each power term of *ω*. In fact, we only need to compute the first half of the terms. For example, for N = 8, we only need (*ω*⁰, *ω*¹, *ω*², *ω*³) since (*ω*⁴, *ω*⁵, *ω*⁶, *ω*⁷) have just the opposite values. This property can be better visualized on a complex plane where it is easy to observe *ω*^(*j*) = − *ω*^(*j* + *n*/2) where *j* = {0, 1, …, *n*/2 − 1}. Moreover, all these *ω* values are the roots of *ω*^(*n*) = 1 (Figure [2-13](#653035_1_En_2_Chapter.xhtml#Fig13)).

Table 2-1

The choice of complex numbers for functions with 2, 4, and 8 coefficients, respectively

|   | N= 2 | N=4 | N=8 |
| --- | --- | --- | --- |
| *ω*⁰ | 1 | 1 | 1 |
| *ω*¹ | −1 | *i* | $\left. \sqrt{2}/2\left( {1 + i} \right) \right.$ |
| *ω*² | - | −1 | *i* |
| *ω*³ | - | −*i* | $\left. - \sqrt{2}/2\left( {1 - i} \right) \right.$ |
| *ω*⁴ | - | - | −1 |
| *ω*⁵ | - | - | $\left. - \sqrt{2}/2\left( {1 + i} \right) \right.$ |
| *ω*⁶ | - | - | −*i* |
| *ω*⁷ | - | - | $\left. \sqrt{2}/2\left( {1 - i} \right) \right.$ |

![Diagram of the unit circle in the complex plane, showing the eighth roots of unity. Points labeled omega^0 to omega^7 are evenly distributed around the circle. The formula omega = e^{frac{2pi i}{}} is displayed, where i is the imaginary unit. The real axis is labeled from -1 to 1 and the imaginary axis from -i to i.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig13_HTML.jpg)

Figure 2-13

nth root of unity in a complex plane (here n=8)

The symmetry here encourages us to think of a divide-and-conquer algorithm where in each iteration we can cut the computations by half. Let us look at the previous example *a*(*x*) = − 5 + 4*x* + 3*x*² + 2*x*³ and see if we can devise such an algorithm. In the process as depicted in Figure [2-14](#653035_1_En_2_Chapter.xhtml#Fig14), we group the even-degree polynomial terms and the odd-degree polynomial terms separately.

![Polynomial evaluation using the Fast Fourier Transform (FFT) is illustrated. The polynomial a(x) = -5 + 4x + 3x^2 + 2x^3 is evaluated. Input coefficients are [-5, 4, 3, 2] with = 4 and omega = e^{frac{2pi i}{}} . The output is a(omega^0), a(omega^1), a(omega^2), a(omega^3) . In the first iteration, coefficients are [-5, 4, 3, 2] with omega = e^{frac{2pi i}{4}} . The expressions for a(omega^0), a(omega^1), a(omega^2), and a(omega^3) are shown, highlighting the need to evaluate red and green boxed values. In the second iteration, a'(x)_{even} = -5 + 3x and a'(x)_{odd} = 4 + 2x with coefficients [-5, 3] and [4, 2]. The new omega' = e^{frac{2pi i}{2}} = i = omega^2 . In the third iteration, a''(x)_{even} = -5 and a''(x)_{odd} = 3 with coefficients [-5] and [3], and a''(x)_{even} = 4 and a''(x)_{odd} = 2 with coefficients [4] and [2]. The new omega'' = e^{frac{2pi i}{1}} = 1 = omega^4 .](images/653035_1_En_2_Chapter/653035_1_En_2_Fig14_HTML.jpg)

Figure 2-14

The procedure to calculate Fourier coefficients of a(x): step 1, recursively break it down till it hits the base case (a top-to-bottom process)

In the first iteration, we can write the expressions for *a*(*ω*⁰ ), *a*(*ω*¹ ), *a*(*ω*² ),and *a*(*ω*³ )based on $\omega = e^{\frac{2\pi i}{4}}\text{.}$ And by symmetry,we only need to evaluate values in red and green boxes in *a*(*ω*⁰), *a*(*ω*¹) only,thus cutting the calculation by half.In the second iteration,we separate the calculation of Fourier coefficients into even and odd terms.Note here a'(x) becomes linear (not quadratic),and *ω*'= *ω*². Moving onto the third iteration, where we further divide the coefficient terms to a single value and thus reach the bottom of the recursion. It is time to return the value upward.

Once we hit the bottom of the split, it is time to return the values (Figure [2-15](#653035_1_En_2_Chapter.xhtml#Fig15)).

![The image contains mathematical formulas related to the Fast Fourier Transform (FFT). It includes equations for calculating FFT values, with expressions involving coefficients, even and odd components, and powers of the complex number omega . Key equations are: 1\. a''(x)_{even} = -5 and a''(x)_{odd} = 3 . 2\. a''(x)_{even} = 4 and a''(x)_{odd} = 2 . 3\. a'(omega^0) = a''(x)_{even} + (omega^0) a''(x)_{odd} . 4\. a(omega^0) = a'(x)_{even}(omega^0) + (omega^0) a'(x)_{odd}(omega^0) . The calculations involve complex numbers and powers of omega, with results such as 4 + 2i and -8 + 2i .](images/653035_1_En_2_Chapter/653035_1_En_2_Fig15_HTML.jpg)

Figure 2-15

The procedure to calculate Fourier coefficients of a(x): step 2, recursively return the values upward (a bottom-to-top process)

At the third layer, since there is only one coefficient, we return the Fourier coefficient to be of the same value. Next, we return to the second layer, and we obtain the [-2, -8] and [6, 2] for even and odd term Fourier coefficients, respectively. Lastly, we arrive at the top layer and evaluate the final Fourier coefficients for the polynomial *a*(*x*), for which we get [4, − 8 + 2*i*, − 8, − 8 – 2*i*].

This is quite a journey. The reason that recursion can keep going is that for nth root of unity, if we square the roots, half of the roots still have opposite values of the rest half; the same property holds just as those before squaring. For example, for N=8, we have *ω*⁰, *ω*¹, *ω*², *ω*³, *ω*⁴, *ω*⁵, *ω*⁶, *ω*⁷ where the first four terms have opposite values of the last four. If we square the first four terms, they become *ω*⁰, *ω*², *ω*⁴, *ω*⁶ → (1, *i*, − 1, *i*) where the first half terms (*ω*⁰, *ω*²) have opposite values of the second half (*ω*⁴, *ω*⁶). If we keep squaring the first two terms, i. e., (*ω*⁰, *ω*²), we have *ω*⁰, *ω*⁴ → (1, − 1); it has the same property. It is this nice property from root of unity that enables us to reduce the computation by half and achieve a O(NlogN) algorithm.

The Fast Fourier Transform (FFT) algorithm can now be written as the following pseudocode [2] in Figure [2-16](#653035_1_En_2_Chapter.xhtml#Fig16). We recursively divide the coefficients into even and odd terms. Pay attention to the `for` loop where we piece together the Fourier coefficients of even and odd terms.

![Fast Fourier Transform (FFT) algorithm for polynomial P(x) . Inputs: coefficients p = (p_0, p_1, ldots, p_{-1}), where w is the -th root of unity and is a power of 2\. Output: P(w^0), P(w^1), ldots, P(w^{-1}) . Steps: If = 1, return P(1) . Define w = e^{2pi i/} . Split coefficients into p_{even} = (p_0, p_2, ldots, p_{-2}) and p_{odd} = (p_1, p_3, ldots, p_{-1}) . Compute P_{even}(w^0), P_{even}(w^2), ldots, P_{even}(w^{-2}) = FFT(p_{even}) and P_{odd}(w^0), P_{odd}(w^2), ldots, P_{odd}(w^{-2}) = FFT(p_{odd}) . For j = 0 to /2 - 1, compute P(w^j) = P_{even}(w^{2j}) + w^j P_{odd}(w^{2j}) and P(w^{j+/2}) = P(-w^j) = P_{even}(w^{2j}) - w^j P_{odd}(w^{2j}) . Return P(w^0), P(w^1), ldots, P(w^{-1}) .](images/653035_1_En_2_Chapter/653035_1_En_2_Fig16_HTML.jpg)

Figure 2-16

Pseudocode for implementing Fast Fourier Transform

Back to our original problem where we need to find the coefficients of the product of two polynomials *a*(*x*) and *b*(*x*).We now can find the Fourier coefficients for both polynomials and then do a dot product of these Fourier coefficients to get the value representation of *c*(*x*). But the remaining problem is how do we transform back from Fourier coefficients to normal coefficients. For that,we can do an Inverse Fast Fourier Transform (IFFT). Recall the matrix form of FFT for *a*(*x*) where $\omega = e^{\frac{2\pi i}{n}} = e^{\frac{2\pi i}{4}}$. $\begin{bmatrix} {a\left( \omega^{0} \right)} \\ {a\left( \omega^{1} \right)} \\ {a\left( \omega^{2} \right)} \\ {a\left( \omega^{3} \right)} \\ \end{bmatrix} = \begin{bmatrix} 1 & \omega^{0} & \omega^{0} & \omega^{0} \\ 1 & \omega^{1} & \omega^{2} & \omega^{3} \\ 1 & \omega^{2} & \omega^{4} & \omega^{6} \\ 1 & \omega^{3} & \omega^{6} & \omega^{9} \\ \end{bmatrix}\begin{bmatrix} a_{0} \\ a_{1} \\ a_{2} \\ a_{3} \\ \end{bmatrix}$

We now need to find the inverse of the Discrete Fourier Transform (DFT) matrix. It turns out the inverse is much like the original DFT matrix, with the exponent term multiplied by -1\. Also, do not forget the normalization factor $\left. 1/n,\mspace{9mu}{and~here}\ \omega = e^{\frac{- 2\pi i}{n}} = e^{\frac{- 2\pi i}{4}} \right.$.

$\begin{bmatrix} a_{0} \\ a_{1} \\ a_{2} \\ a_{3} \\ \end{bmatrix} = \left( \begin{bmatrix} 1 & \omega^{0} & \omega^{0} & \omega^{0} \\ 1 & \omega^{1} & \omega^{2} & \omega^{3} \\ 1 & \omega^{2} & \omega^{4} & \omega^{6} \\ 1 & \omega^{3} & \omega^{6} & \omega^{9} \\ \end{bmatrix}^{- 1} \right)\begin{bmatrix} {a\left( \omega^{0} \right)} \\ {a\left( \omega^{1} \right)} \\ {a\left( \omega^{2} \right)} \\ {a\left( \omega^{3} \right)} \\ \end{bmatrix}$ $= \ \frac{1}{n}\ \left( {\begin{bmatrix} 1 & \omega^{0} & \omega^{0} & \omega^{0} \\ 1 & \omega^{- 1} & \omega^{- 2} & \omega^{- 3} \\ 1 & \omega^{- 2} & \omega^{- 4} & \omega^{- 6} \\ 1 & \omega^{- 3} & \omega^{- 6} & \omega^{- 9} \\ \end{bmatrix}\begin{bmatrix} {a\left( \omega^{0} \right)} \\ {a\left( \omega^{1} \right)} \\ {a\left( \omega^{2} \right)} \\ {a\left( \omega^{3} \right)} \\ \end{bmatrix}\ } \right)$

To calculate the coefficients for *c*(*x*), since the highest degree of polynomial for *a*(*x*) and *b*(*x*) is 3, which implies that the highest degree of polynomial for *c*(*x*) is 6, it requires seven coefficients to represent *c*(*x*). Since the FFT/IFFT algorithm works on power of 2 number of coefficients, we will settle on eight coefficients. This means we will have to pad *a*(*x*) and *b*(*x*) with four zeros to the right.

We can now implement the FFT and IFFT in code, and use both to compute the coefficients for *c*(*x*); see Listing [2-6](#653035_1_En_2_Chapter.xhtml#PC6). The Fourier coefficients for *a*(*x*) and *b*(*x*) are [4, −8 + 2*i*, −8, −8 − 2*i*] and [8, −5 − 3*i*, −6, −5 + 3*i*], respectively. The coefficients for *c*(*x*) are [10, −18, −13, −11, 33, 21, 10, 0], which agrees with our calculation by hand, i. e., 10 − 18*x* − 13*x*² − 11*x*³ + 33*x*⁴ + 21*x*⁵ + 10*x*⁶.

![Screenshot of a Python script execution in a terminal. The script, "Listing_2_6_fourier_transform_fft_ifft.py," outputs complex numbers in two lists. The first list contains: (4+0j), (-8+2j), (-8+0j), (-8-2j). The second list includes: (8+0j), (-5-3j), (-6+0j), (-5+3j). Additional calculations show complex results with real and imaginary parts, such as (9.999999999999996+8.881784197001252e-16j) and (2.29776019999257e-16j). The output demonstrates Fourier transform computations.](images/653035_1_En_2_Chapter/653035_1_En_2_Fign_HTML.png)

```
Listing 2-6
The code for FFT and IFFT
```

## Application

The FFT algorithm is one of the most ingenious algorithms. It is named one of the ten most important algorithms in the 20th century by the *Computing in Science & Engineering* magazine [3]. Its ingenuity lies in the following aspects:

1.  Represent the polynomial by values instead of coefficients.

2.  Evaluate the polynomials at points of opposite values, which leverages the symmetry properties of odd/even functions to cut the computations by half.

3.  Represent values via the nth root of unity. Squaring these roots maintains the +/- pair properties, thus enabling the recursion to continue.

4.  The inverse Fourier transform is largely the same as the Fourier transform.

The Fourier transform technique is ubiquitous in all disciplines of science and engineering. The author’s PhD thesis investigates the atomic structure of nanoscale materials using the Fourier transform of high-energy X-ray collected at US national laboratories [4]. The Fourier transform of the X-ray scattering signal yields the atomic pair distribution function (PDF), which is a plot of probability density as a function of atomic separation distance. The PDF technique is suitable for studying the aperiodic material such as amorphous materials that lack long-range structure.

Let us apply FFT and IFFT to some simple sine/cosine waves, say, a mixture of three waves. *T*[1] = 20 × sin (2*π*×5*t*) *T*[2] = 50 × cos (2*π*×15*t*) *T*[3] = 100 × cos (2*π*×25*t*) *T* = *T*[1] + *T*[2] + *T*[3]

We can quickly plot the curve and apply the FFT to it (Figure [2-17](#653035_1_En_2_Chapter.xhtml#Fig17)).

![The image consists of two panels. The left panel is a time spectrum X-Y chart showing amplitude versus time in seconds, with a waveform pattern. The right panel is a frequency spectrum X-Y chart displaying FFT amplitude versus frequency in Hertz, with distinct peaks at specific frequencies. Both charts are labeled with their respective axes and titles.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig17_HTML.jpg)

Figure 2-17

The original mixed signal and its Fourier transformed signal

After Fourier transforming the time signal, in the frequency domain, we can see distinct delta-function-like peaks at 5, 15, and 25 Hz, which is expected. But at 231, 241, and 251 Hz, we see the mirror peaks. What are they? The discrete Fourier transform signal is symmetric at half of the sampling rate (at line 5 of Listing [2-7](#653035_1_En_2_Chapter.xhtml#PC7), the sampling rate is set at 256=2⁸), which is called the Nyquist frequency or the folding frequency, and it is 128 Hz in the example. As we observed, 5 Hz and 251 Hz, 15 and 241 Hz, and 25 and 231 Hz are all symmetric around 128 Hz. But these higher frequency waves occupy the same sampled values as their low-frequency counterpart and thus do not provide additional information. As such, we can safely discard these signals above the Nyquist frequency.

We can implement the high-/low-pass filter using Fourier techniques (Figure [2-18](#653035_1_En_2_Chapter.xhtml#Fig18)). The high-pass filter is a filter that only permits signals that are above the cutoff frequency, whereas a low-pass filter only allows the signals with frequencies below a certain cutoff to pass. In the high-pass filter, we set the high-pass cutoff to 20 Hz, only allowing signal 3 (with a frequency of 25 Hz) to pass. And in the low-pass filter, the cutoff is set at 6 Hz so that only signal 1 with a frequency of 5 Hz can pass. Due to symmetry, we only plot the frequency below half of the sampling rate. We then apply the inverse Fourier transform to both filtered signals to reconstruct the signals in the time domain. As expected, the magnitudes and frequencies match values derived from previous mathematical formulas.

![Four-panel figure showing frequency and time spectra. Top left: Frequency spectrum with a high pass filter, displaying a peak at a low frequency. Top right: Time spectrum showing a high-frequency waveform. Bottom left: Frequency spectrum with a low pass filter, showing a peak at a low frequency. Bottom right: Time spectrum displaying a low-frequency waveform. Each chart includes labeled axes for frequency in Hertz, FFT amplitude, time in seconds, and amplitude.](images/653035_1_En_2_Chapter/653035_1_En_2_Fig18_HTML.jpg)

Figure 2-18

The signals filtered using high- and low-pass filters and reconstructions using IFFT

```
Listing 2-7
FFT and low-/high-pass filters of a time signal
```

## Summary

This chapter applies the recursion knowledge we learned in the previous chapter to leverage the divide-and-conquer algorithm to break complex problems into smaller, manageable subproblems, before arriving at the final solution. We start off by introducing the binary search algorithm that narrows down the search space by half at each step, resulting in an efficient logarithmic time complexity. We then review various sorting algorithms, from less time-efficient Bubble Sort, Selection Sort, and Insertion Sort to more efficient ones including Merge Sort and Quick Sort. Next, we shift our focus to the multiplication of two integers. Instead of a naïve *O*(*n*²) solution, by reducing the total multiplications from 4 to 3 and leveraging the divide-and-conquer idea, we have arrived at a more efficient *O*(*n*^(1.58)) solution. Finally, we learn the Fast Fourier Transform (FFT) that is regarded as one of the most important algorithms of the 20th century. The key to a successful divide-and-conquer algorithm in FFT is the ingenious leverage of the complex plane and symmetry of points lying on the same plane. The FFT algorithm plays a fundamental role in signal/image processing and many other science and engineering fields.

# 3. Greedy Algorithm

When we play chess, we calculate extensively to find the “strongest” move on each of our turns. We hope that by spotting these most accurate moves step-by-step, we will beat our opponent eventually. This shares the similarity with the Greedy Algorithm in computer science in that both try to find the local best solution at each intermediate step, and a combination of these local best solutions *may* lead to a global optimum solution. In chess, if we are bothered by the local best move too much, we could overlook the brilliant tactics of a sequence of forcing moves (such as a queen sacrifice) that win us the game. Same for the Greedy Algorithm, a succession of local best solutions does not guarantee a global optimum solution. However, the Greedy Algorithm is still an important algorithm that excels at finding quick, approximate solutions to complex problems that would otherwise require an exponential time algorithm. In this chapter, we will dive deep into the Greedy Algorithm with a selection of examples.

## Coin Change

Suppose we have unlimited supplies of coins with various denominations such as 1, 2, 5, 10, 20, 50, 100, 1000\. Our task is to find the minimum number of coins that make up a given amount. To use the minimum number of coins, intuitively, we would pick up the coin with the largest value that is no bigger than the asked amount. For example, if the given amount is 125\. We would first try 100\. The target amount is then reduced to 25\. Next, we will choose 20 and then 5\. In total, three coins are needed.

Believe it or not, we just exercised a Greedy Algorithm on the coin change problem. A Greedy Algorithm is often applied to optimization problems, such as finding the minimum or maximum of certain parameters while subject to constraints. It works by making optimal local decisions at each stage in the hope of achieving a globally optimal solution. The Greedy Algorithm is intuitive, efficient, and easy to implement. But there is no guarantee of optimality depending on the specific problems.

In the example of finding the global minimum value, a Greedy Algorithm (e.g., hill climbing) would just compare the current value with its neighboring values and decide the next move. In the simplified picture in Figure [3-1](#653035_1_En_3_Chapter.xhtml#Fig1), starting with the current position (marked as a triangle), it would go to the local valley. However, the optimum value is at the valley to the right (marked as a star). Despite this non-optimality, as you shall see in the subsequent sections, the Greedy Algorithm can find an approximate solution for some quite complicated problems which otherwise require an exponential solution (i.e., Build TV Towers).

![A line graph illustrating a curve in parameter space with two labeled points: "Local Optimum" at a higher point on the curve and "Global Optimum" at the lowest point. An arrow points downward towards the local optimum, indicating a descent. The x-axis and y-axis are not labeled with specific values.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig1_HTML.jpg)

Figure 3-1

The Greedy Algorithm may get stuck in a local optimum

Before we move on, let us code the coin change up (Listing [3-1](#653035_1_En_3_Chapter.xhtml#PC1)).

```
Listing 3-1
Coin change problem
```

## Class Scheduling

Let us turn our attention to the class scheduling problem. As students, at the beginning of each semester, we need to decide which classes to take. Given the schedule for the classes in one day shown in Table [3-1](#653035_1_En_3_Chapter.xhtml#Tab1), which classes shall we choose such that we can take **as many classes as possible**? Suppose we are equally interested in any class. In a typical school day, the class begins at 9:00 a.m. and ends at 3:00 p.m whereas 11:30 a.m. to 12:00 p.m. is the lunch break.

Table 3-1

The schedule for a typical school day

| Subject | Art | Literature | Math | Physics | History | Biology | Latin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Start time | 9:30 a.m. | 12:00 p.m. | 8:00 a.m. | 9:00 a.m. | 8:30 a.m. | 2:00 p.m. | 12:30 p.m. |
| End time | 11:30 a.m. | 1:30 p.m. | 10:00 a.m. | 10:00 a.m. | 9:30 a.m. | 3:00 p.m. | 2:00 p.m. |

Using the default order of the subjects in the table, if we pick Art, we can choose Literature next, since Art ends before Literature starts. After that, we can only squeeze in Biology. Thus, we can select three classes in total. But is this the optimal solution? It seems the answer is no; we can still take History before Art, making it four in total.

Perhaps we will need to sort the subjects first. We have two choices here: either to sort by start time or end time. End time seems more reasonable – if we know when a class finishes, we can compare the end time with the start time of the next class. In this way, we can decide whether we can take the next class or not. Sorting the start time cannot help us make such decisions.

Let us now sort the table by the end time (Table [3-2](#653035_1_En_3_Chapter.xhtml#Tab2)). Based on Table [3-2](#653035_1_En_3_Chapter.xhtml#Tab2), we can now start with History, and then Art, Literature, and finally Biology.

Table 3-2

The schedule for a typical school day, sorted by end time

| Subject | History | Math | Physics | Art | Literature | Latin | Biology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Start time | 8:30 a.m. | 8:00 a.m. | 9:00 a.m. | 9:30 a.m. | 12:00 p.m. | 12:30 p.m. | 2:00 p.m. |
| End time | 9:30 a.m. | 10:00 a.m. | 10:00 a.m. | 11:30 a.m. | 1:30 p.m. | 2:00 p.m. | 3:00 p.m. |

This is the Greedy Algorithm once again. At each step, we pick the class that ends the soonest which is the locally optimal solution. By repeating the step and combining locally optimal solutions, we can find a globally optimal solution. Though seems simple, it is indeed the optimal solution for the class scheduling problem.

In the code implementation (Listing [3-2](#653035_1_En_3_Chapter.xhtml#PC2)) for the class scheduling problem, we used a helper function `convert_am_pm_to_mins` to convert a timestamp (e.g., 11:30 am) into minutes, which was used in the `sort` function at line 10\. It is sorted by end time, and start time is used as a tiebreaker. The `reverse=True` flag is used such that at line 11, after the `pop` operation, the class that ends soonest is retrieved. The results are expected – the four classes are History, Art, Literature, and Biology.

```
Listing 3-2
Code for class scheduling problem
```

![Screenshot of a Python console displaying the command "run Listing_3_2_class_scheduling.py" and the output list: ['History', 'Art', 'Literature', 'Biology'].](images/653035_1_En_3_Chapter/653035_1_En_3_Figc_HTML.png)

## Jumping Frog

Given an array of nonnegative integers, a frog is initially at the first index of the array. Each element in the array represents the maximum jump length at that position. Determine if the frog can reach the last index.

To attack the problem, let us explore it with a couple of examples. Let us say the array is [2, 3, 1, 1, 4]. The frog can jump one step from index 0 to 1, then three steps to the last index 4\. As another example, with the array of [3, 2, 1, 0, 4], the frog can arrive at index 3 no matter what. But since its jump length is 0, the poor frog can never reach the last index. The question is whether the frog can reach the last index. For that, we can initialize a Boolean array (with default values `False`) that tells if the frog can reach the current index. If yes, the value is changed to `True`. In the end, we just return the last entry of the Boolean array. Figure [3-2](#653035_1_En_3_Chapter.xhtml#Fig2) shows the reachable state for the frog, step-by-step, for [2, 3, 1, 1, 4], and the code implementation is in Listing [3-3](#653035_1_En_3_Chapter.xhtml#PC3).

![Table illustrating the reachability of indices in an array with jump lengths. The table is divided into sections labeled "At index 0" to "At index 3," each showing "Jump length," "Index," and "Is reachable" rows. The "Jump length" row contains values [2, 3, 1, 1, 4]. The "Index" row lists indices from 0 to 4\. The "Is reachable" row indicates whether each index is reachable, with values "True" or "False" highlighted in different colors for each section. The table demonstrates how reachability changes as the starting index progresses.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig2_HTML.jpg)

Figure 3-2

An initial attempt on the jumping frog example of [2, 3, 1, 1, 4]: keep track of the reachable state at each step

```
Listing 3-3
A naïve solution for jumping frog
```

The approach certainly works but is not most time-efficient. The nested for loop returns an O(n²) time complexity. Perhaps we can do better than this by being a bit *greedier* here. At line 5, in the second for loop in Listing [3-3](#653035_1_En_3_Chapter.xhtml#PC3), we check for **all** reachable indexes, thus increasing the time complexity. Let us keep track of the *maximum reachable index* at each step.

1.  If the current maximum reachable index is no less than the last index, we return `True` right away.

2.  If the current maximum reachable index is smaller than the next index, we return `False`, since there is no way to reach the next index.

In Figure [3-3](#653035_1_En_3_Chapter.xhtml#Fig3), the example for [2, 3, 1, 1, 4], the program stops right after checking the first two indexes and returns `True`.

![Table illustrating jump lengths and indices with maximum reachable indices. The first section shows initial values with "None" for max reachable indices. The second section, labeled "At index 0," highlights index 0 in blue and updates the max reachable index to 2\. The third section, labeled "At index 1," highlights index 1 in green and updates the max reachable index to 4\. The table uses a pink background for data cells.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig3_HTML.jpg)

Figure 3-3

An improved solution for the jumping frog example of [2, 3, 1, 1, 4]: keep track of the maximum reachable index at each step

On the other hand, for the [3, 2, 1, 0, 4], where the frog cannot reach the final position, we check all indexes. Since the maximum reachable index never reaches 4, we return `False`.

![Table illustrating jump length, index, and maximum reachable index at different indices. The table is divided into sections labeled "At index 0," "At index 1," "At index 2," and "At index 3," each showing the progression of values. The jump length row remains constant with values 3, 2, 1, 0, 4\. The index row shows progression from 0 to 4\. The max reachable index row highlights changes in reachability, with values such as 3 and "None" indicating limits at each step. The table uses color coding to emphasize changes at each index.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig4_HTML.jpg)

Figure 3-4

An improved solution for the jumping frog example of [3, 2, 1, 0, 4]: keep track of the maximum reachable index at each step

This gives us a linear time O(n) complexity; see code in Listing [3-4](#653035_1_En_3_Chapter.xhtml#PC4).

```
Listing 3-4
An improved solution for jumping frog
```

A by-product of the current Greedy Algorithm is the minimum number of steps needed to reach the final index. We can obtain this by looking at the *maximum reachable indexes* array, where the number of **distinct** (positive) values in the array is equivalent to the number of minimum steps needed. For example, in [2, 3, 1, 1, 4], we have 2 and 4; thus, the frog needs two steps to reach the goal.

## Build TV Towers

Suppose there are five neighborhoods in the city named A, B, C, D, and E, respectively. The local TV broadcasting company plans to build TV towers that would cover all neighborhoods. As illustrated in Figure [3-5](#653035_1_En_3_Chapter.xhtml#Fig5), it is obvious that multiple towers are needed. The costs of building towers are listed in Table [3-3](#653035_1_En_3_Chapter.xhtml#Tab3).

Table 3-3

The coverage and the cost of TV towers

| Neighborhood Set Number | Neighborhoods Covered | Cost of Building Tower (million $) |
| --- | --- | --- |
| *S*[1] | A, B, C | 10 |
| *S*[2] | B, D | 15 |
| *S*[3] | C, D, E | 12 |
| *S*[4] | A | 5 |

![A Venn diagram with four overlapping sets labeled S_1, S_2, S_3, and S_4 in green. Each set contains a circle labeled with letters: A in S_4, B in S_2, C in S_3, D in the intersection of S_2 and S_3, and E in S_3 . The diagram illustrates the relationships and intersections between the sets.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig5_HTML.jpg)

Figure 3-5

The coverage of TV towers for the community. The green eclipse shows the coverage of each TV tower

What is the minimum cost to build a TV tower such that it can cover all neighborhoods?

A naïve approach would be to try all combinations of four TV towers, and check if it satisfies the conditions that

1.  The union of the selected towers covers all neighborhoods.

2.  The building cost is minimized.

For the current problem, here are the specific combinations of options to test. We can try the single set *S*[1], *S*[2], *S*[3], *S*[4]; union of two sets, i.e., {*S*[1], *S*[2]}, {*S*[1], *S*[3]}, {*S*[1], *S*[4]}, {*S*[2], *S*[3]}, {*S*[2], *S*[4]}, {*S*[3], *S*[4]}; and union of three sets, {*S*[1], *S*[2], *S*[3]}, {*S*[1], *S*[2], *S*[4]}, {*S*[1], *S*[3], *S*[4]}, {*S*[2], *S*[3], *S*[4]}, and finally, combine all sets {*S*[1], *S*[2], *S*[3], *S*[4]}. That is in total *C*[4]¹ + *C*[4]² + *C*[4]³ + *C*[4]⁴ = 15 combinations of subsets to test. In general, if we have *n* sets, the total number of combinations would be *C*[*n*]¹ + *C*[*n*]² + … + *C*[*n*]^(*n* − 1) + *C*[*n*]^(*n*), which evaluates to 2^(*n*) − 1\. That would require exponential time to check all choices of subsets. Obviously, brute force approach fails quickly with increasing *n*, and we need a better approach.

Instead of a brute force method, here is the Greedy Algorithm for solving the current problem, a.k.a., the Set Cover problem.

1.  Start with an empty set *I*.

2.  For each set *S*[*i*], calculate the cost per new element, that is, *Cost*(*S*[*i*])/ ∣ *S*[*i*] − *I*∣.

3.  Add the set *S*[*j*] with the minimum cost per new element to *I*, i.e., *I* ∪ *S*[*j*], record cost, *Cost*(*S*[*j*]).

4.  Repeat (2) and (3) until the set *I* has all elements.

5.  Return the total cost.

Let us try the proposed algorithm on the current problem.

1.  In the first iteration, *I* = {}.
    1.  The new elements are A, B, C. Cost per new element from *S*[1] is 10 / 3.

    2.  The new elements are B, D. Cost per new element from *S*[2] is 15 / 2.

    3.  The new elements are C, D, E. Cost per new element from *S*[3] is 12 / 3.

    4.  The new element is A. Cost per new element from *S*[4] is 5 / 1.

We pick *S*[1] and *I* = *I* ∪ *S*[1] = {*A*, *B*, *C*} and record the cost of 10.

1.  In the second iteration, *I* = {*A*, *B*, *C*}.
    1.  The new element is D. Cost per new element from *S*[2] is 15 / 1.

    2.  The new elements are D, E. Cost per new element from *S*[3] is 12 / 2.

    3.  No new element from *S*[4]. Cost per new element from *S*[4] is 5 / 0 = ∞.

We pick *S*[2] and *I* = *I* ∪ *S*[3] = {*A*, *B*, *C*, *D*, *E*} and record the cost of 12.

Since *I* has all the elements, we stop the program and return the total cost of 10 + 12 = 22\. Compared with another possible coverage using *S*[2], *S*[3], and *S*[4], which requires a total cost of 15 + 12 + 5 = 32, the Greedy Algorithm solution seems optimal.

For the current problem, the Greedy Algorithm does give the best solution. As we know by this point, this is not always guaranteed. The Greedy solution for the current Set Cover problem is polynomial in time and not far from the optimal solution.

The code implementation is shown in Listing [3-5](#653035_1_En_3_Chapter.xhtml#PC5). The time complexity is *O*(*mn*)where *m* and *n* are the number of sets and the total number of neighborhoods, respectively.

```
Listing 3-5
Build TV towers greedily
```

![Screenshot of a Python console displaying the command "run Listing_3_5_build_tv_towers.py" and the output "(22, [{'C', 'A', 'B'}, {'D', 'E', 'C'}])".](images/653035_1_En_3_Chapter/653035_1_En_3_Figg_HTML.png)

## Minimum Spanning Tree: Kruskal’s Algorithm

A remote island country consists of seven islands named A to G which are connected by bridges. The lengths of the bridges are labelled in Figure [3-6](#653035_1_En_3_Chapter.xhtml#Fig6). To save cost, the state council has decided to keep only necessary bridges such that (1) all islands are reachable from any starting position and (2) the total length of the bridges is the smallest. How to determine and keep only the essential bridges?

![Diagram of a network graph with nodes labeled A to G. Lines connect the nodes, each marked with a number indicating the weight or distance between them. Notable connections include A to B with weight 1, A to D with weight 2, and C to D with weight 4\. The graph visually represents relationships and distances between the nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig6_HTML.jpg)

Figure 3-6

The map of seven islands connected by bridges

We can recast it as a graph problem. We are given an *undirected* graph since there is no one-way traffic. We are tasked with removing several edges of the graph such that the total weight of the graph is the minimum. In other words, we need to find a sub-graph or, more precisely, a tree from the original graph and make sure all nodes are reachable from any starting node. In computer science, this tree is called the *Minimum Spanning Tree (MST)*.

Let us attempt a solution with our intuition. If we must guess, we will keep the bridge between A and B since the length of the bridge between A and B is only 1, the smallest of all bridges. It will be most cost-effective to keep it to connect two islands. By the same logic, we will keep the bridge between A and D and D and C. Thus, we are building the network that connects A, B, C, and D. Here, we do not need to keep the bridge between B and C as C can be reached from B, using a route B → A → D → C. In other words, we are not expecting any *cycles* in the final network.

Moving on, we will keep bridges between A and E, B and G, and E and F. We exclude the bridges between A–F and F–G because they are among the longest (i.e., 10 and 15, respectively). And the final network is shown in Figure [3-7](#653035_1_En_3_Chapter.xhtml#Fig7), and the total connected length of the bridge is 26.

![Flow chart depicting a network of nodes labeled A to G, connected by lines with numerical values. Node A connects to B (1), D (2), and E (6). Node B connects to G (8). Node D connects to C (4). Node E connects to F (5). The numbers represent weights or distances between nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig7_HTML.jpg)

Figure 3-7

A proposed bridge network based on intuition

The idea behind our approach is essentially Kruskal’s algorithm, published by Joseph Kruskal in 1956 [5]. Kruskal’s algorithm is a Greedy Algorithm, and it starts by sorting all edges by weight. We repeatedly pick the edge with the smallest weight to build the MST. We discard the edge that forms a cycle, and we stop when all nodes are included in the MST. See the below diagram for more details. Note that although the edge lengths between B and C and E and F are both 5, we discard that of B and C, because it will form a cycle connecting A, B, C, and D.

![Diagram showing a series of connected nodes labeled A to G, forming different network structures. Each connection between nodes is marked with a numerical value, indicating a relationship or weight. The networks vary in complexity, with some nodes having multiple connections. The diagram illustrates different configurations of node connections, useful for understanding network relationships or flow paths.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig8_HTML.jpg)

Figure 3-8

A step-by-step illustration of finding MST using Kruskal’s algorithm

The algorithm is intuitive. Let us now try to code it up. In Listing [3-6](#653035_1_En_3_Chapter.xhtml#PC6), we decide to use the adjacency list to represent the graph. What we need is the `distance_lst` that stores the edge lengths between pairs of nodes. We sort them at line 2 in reverse order such that the smallest edge appears at the end of the list, which will be popped out first at line 6\. At line 3, we initialize a `visited` parameter to keep track of the nodes that have been visited. From lines 5–10, we iteratively build the MST where at each step we pick a pair of nodes with the shortest distance and push them to the `paths` only if neither of them has been visited before. From lines 12–16, we print out the path to the console.

```
Listing 3-6
An initial attempt at the island problem using Kruskal’s algorithm
```

Let us check the output from this code. It is missing the edge between A and E!

![Screenshot of a Python script output for Kruskal's algorithm. It lists edges with weights: A to B (1), A to D (2), C to D (4), E to F (5), and B to G (8). The shortest total distance is 20\. The output includes a list of tuples representing the edges and their weights.](images/653035_1_En_3_Chapter/653035_1_En_3_Figi_HTML.png)

Why is that? I suspect our logic to detect the cycle is a bit problematic at line 7\. It does prevent the addition of edge BC, since both nodes have been visited at this stage; see Figure [3-9](#653035_1_En_3_Chapter.xhtml#Fig9).

![Flow chart depicting a network of nodes labeled A, B, C, and D. Node A connects to node B with a line labeled 1, and to node D with a line labeled 2\. Node D connects to node C with a line labeled 4\. The chart illustrates relationships and distances between the nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig9_HTML.jpg)

Figure 3-9

Adding edge BC would form a cycle

But it also prevents adding edge AE! After we construct a partial tree as shown in Figure [3-10](#653035_1_En_3_Chapter.xhtml#Fig10), both nodes A and E are already in `visited`! It seems our logic to detect a cycle is oversimplified.

![Diagram of a flow chart with nodes labeled A, B, C, D, E, and F. Lines connect the nodes with numbers indicating weights: A to B (1), A to D (2), D to C (4), and E to F (5). The chart visually represents connections and relationships between the nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig10_HTML.jpg)

Figure 3-10

Given a partial tree like this, we cannot construct the edge AE

We need a more robust way to detect the cycle. A simple yet elegant data structure required here is called Union Find. Let us see how Union Find works by going through the tree-building steps one more time.

Table 3-4

Initial setup of seven groups

| Parent | A | B | C | D | E | F | G |
| Node | A | B | C | D | E | F | G |
| Size | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

1.  At step 0 or before we build an MST, we have seven disconnected groups, A to G, whose parents are also A to G, respectively. The size of each group is 1 to begin with (Table [3-4](#653035_1_En_3_Chapter.xhtml#Tab4)).

![Flow chart showing two connected nodes. The first node labeled "A" is linked to the second node labeled "B" by a line marked with the number "1".](images/653035_1_En_3_Chapter/653035_1_En_3_Fig11_HTML.jpg)

Figure 3-11

Connect nodes A and B

1.  We plan to connect A and B. But before doing that, we check if doing so will form a cycle. We check the parents of A and B, and we see they have distinct parents. We proceed to connect them (Figure [3-11](#653035_1_En_3_Chapter.xhtml#Fig11)).

Table 3-5

An update of seven groups

| Parent | A | A | C | D | E | F | G |
| Node | A | B | C | D | E | F | G |
| Size | 2 | 2 | 1 | 1 | 1 | 1 | 1 |

*   After connecting A and B, we update the table. Now both A and B have the same parent A, and the sizes are updated to 2 for both, since they are within the same group of size 2 (Table [3-5](#653035_1_En_3_Chapter.xhtml#Tab5)).

Table 3-6

An update of seven groups

| Parent | A | A | C | A | E | F | G |
| Node | A | B | C | D | E | F | G |
| Size | 3 | 3 | 1 | 3 | 1 | 1 | 1 |

![Flow chart depicting a simple network with three nodes labeled A, B, and D. Node A connects to node B with a line labeled "1" and to node D with a line labeled "2". The chart illustrates relationships and connections between the nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig12_HTML.jpg)

Figure 3-12

Add edge AD

1.  We will add edge AD (Figure [3-12](#653035_1_En_3_Chapter.xhtml#Fig12)). Since A and D have different parents, we proceed to do so and update the table (Table [3-6](#653035_1_En_3_Chapter.xhtml#Tab6)).

Table 3-7

An update of seven groups

| Parent | A | A | A | A | E | F | G |
| Node | A | B | C | D | E | F | G |
| Size | 4 | 4 | 4 | 4 | 1 | 1 | 1 |

1.  Same for adding edge DC (Figure [3-13](#653035_1_En_3_Chapter.xhtml#Fig13)). We add it and update the table (Table [3-7](#653035_1_En_3_Chapter.xhtml#Tab7)).

    ![Flow chart depicting a network of nodes labeled A, B, C, and D. Node A connects to B with a line labeled 1, and to D with a line labeled 2\. Node D connects to C with a line labeled 4\. The chart illustrates relationships and distances between the nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig13_HTML.jpg)

    Figure 3-13

    Add edge AD

![Flow chart depicting a network of nodes labeled A, B, C, and D. Node A connects to B with a weight of 1, A to D with a weight of 2, and D to C with a weight of 4\. A red line with an "X" marks a connection between B and C, indicating a blocked or invalid path.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig14_HTML.jpg)

Figure 3-14

No addition of BC, as it forms a cycle

1.  We attempt to add edge BC, but according to Table [3-7](#653035_1_En_3_Chapter.xhtml#Tab7), both B and C have the same parent A, meaning they are within the same group. Therefore, this addition is rejected (Figure [3-14](#653035_1_En_3_Chapter.xhtml#Fig14)).

![A flow chart depicting a network of nodes labeled A to F. Node A connects to B with a weight of 1 and to D with a weight of 2\. Node D connects to C with a weight of 4\. Node E connects to F with a weight of 5\. The chart illustrates relationships and weights between nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig15_HTML.jpg)

Figure 3-15

Add edge EF

1.  By the same logic, we can add edge EF (Figure [3-15](#653035_1_En_3_Chapter.xhtml#Fig15)).

Table 3-8

An update of seven groups

| Parent | A | A | A | A | E | F | G |
| Node | A | B | C | D | E | F | G |
| Size | 4 | 4 | 4 | 4 | 2 | 2 | 1 |

*   And the table is updated (Table [3-8](#653035_1_En_3_Chapter.xhtml#Tab8)).

Table 3-9

An update of seven groups

| Parent | A | A | A | A | A | A | G |
| Node | A | B | C | D | E | F | G |
| Size | 6 | 6 | 6 | 6 | 6 | 6 | 1 |

![Flow chart depicting a network of nodes labeled A to F, connected by lines with numerical values. Node A connects to B (1), D (2), and E (6). Node D connects to C (4). Node E connects to F (5). The numbers represent weights or distances between nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig16_HTML.jpg)

Figure 3-16

Add edge AE

1.  Next, we add edge AE (Figure [3-16](#653035_1_En_3_Chapter.xhtml#Fig16)) and update the table (Table [3-9](#653035_1_En_3_Chapter.xhtml#Tab9)). When merging both groups A and E, since the size of group A (4) is bigger than E (2), group E will be incorporated into group A.

1.  Finally, we incorporate edge BG to complete the construction of MST (Figure [3-17](#653035_1_En_3_Chapter.xhtml#Fig17)).

    ![Flow chart depicting a network of nodes labeled A to G, connected by lines with numerical values. Node A connects to B (1), D (2), and E (6). Node B connects to G (8). Node D connects to C (4). Node E connects to F (5). The numbers represent weights or distances between nodes.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig17_HTML.jpg)

    Figure 3-17

    Add edge BG to complete the MST

Table 3-10

A final table of seven groups

| Parent | A | A | A | A | A | A | A |
| Node | A | B | C | D | E | F | G |
| Size | 7 | 7 | 7 | 7 | 7 | 7 | 7 |

*   And the final table is complete with a single group of size 7 (Table [3-10](#653035_1_En_3_Chapter.xhtml#Tab10)).

We can implement the Union Find as a Python class (see Listing [3-7](#653035_1_En_3_Chapter.xhtml#PC7)). Without losing generality, instead of naming each node by letters, we track nodes by index numbers starting from 0\. That is what we do at lines 5 and 6 where by default the parent of each node is itself and the size is 1\. The `find` method recursively finds the parent of a node, whereas the `union` method combines the two groups of nodes by merging the smaller group into the bigger one.

```
Listing 3-7
An implementation of Union Find
```

With the help of the `UnionFind` class to avoid the cycle, the code for Kruskal’s is straightforward; see Listing [3-8](#653035_1_En_3_Chapter.xhtml#PC8). The code to avoid forming a cycle is at lines 10–12 where the parents of the current pair of nodes are compared. If both nodes share the same parent, we reject the addition of the current edge.

```
Listing 3-8
An implementation of Kruskal’s algorithm using Union Find
```

After executing the code, it returns the desired MST with an expected total weight of 26.

![Screenshot of a Python script execution in a Jupyter Notebook. The script appears to implement Kruskal's algorithm for finding the minimum spanning tree. The output lists edges with their weights: A to B (1), A to D (2), C to D (4), E to F (5), A to E (6), and B to G (8). The shortest total distance is 26\. A list of tuples representing the edges and their weights is also shown: [(0, 1, 1), (0, 3, 2), (2, 3, 4), (4, 5, 5), (0, 4, 6), (1, 6, 8)].](images/653035_1_En_3_Chapter/653035_1_En_3_Figl_HTML.png)

In terms of the time complexity of Kruskal’s, it is dominated by the step of sorting all edges, which is O(ElogE) where E is the number of edges.

## Minimum Spanning Tree: Prim’s Algorithm

Another way to find the minimum spanning tree of an undirected graph is through Prim’s algorithm [6]. Here is how it works with the aid of illustrations in Figure [3-18](#653035_1_En_3_Chapter.xhtml#Fig18).

![Flow chart depicting six different network diagrams with nodes labeled A to G. Each node is connected by lines with numbers indicating weights or distances. The diagrams show various configurations of connections between nodes, illustrating different network structures.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig18_HTML.jpg)

Figure 3-18

A step-by-step illustration of Prim’s algorithm

1.  We randomly pick a node, in our example G.

2.  We connect it with its shortest distance neighbor, in this case B (not F, as the length of GF > GB).

3.  We then treat B and G as a single group and find its shortest distance neighbor, in this case A.

4.  By the same logic, we incorporate D.

5.  We incorporate C. The group now has members of A, B, C, D, G.

6.  We avoid connecting B and C, since both nodes have already been visited.

7.  We extend the group by including E.

8.  We complete the MST by including the last missing node F.

This is another Greedy Algorithm. It builds MST by successively adding nodes, whereas Kruskal’s by adding edges. Let us code MST using Prim’s algorithm. In Listing [3-9](#653035_1_En_3_Chapter.xhtml#PC9), from lines 25-38, we represent the graph using adjacency lists (see `graph` at IPython console output [6] below). In the crucial step (6) listed above, it avoids forming a cycle by checking whether the nodes have been visited or not. This can be done by tracking a set of visited nodes, e.g., at lines 6 and 13–14, in Listing [3-9](#653035_1_En_3_Chapter.xhtml#PC9). The challenge lies in the implementation of *treating various nodes as a single group and finding its shortest distance neighbor*. A naïve way would be combining all neighbors’ adjacency lists into a Python list and sorting it every time a node is included in the MST; see below at lines 18–19 in Listing [3-9](#653035_1_En_3_Chapter.xhtml#PC9).

```
Listing 3-9
A naïve implementation of Prim’s algorithm
```

Although time-inefficient, it does return the desired result.

![Screenshot of a Python script execution in a Jupyter Notebook. The script, "Listing_3_9_mst_prim_initial.py," generates a list of tuples representing graph edges with weights. The output shows a defaultdict of lists, detailing connections between nodes 'A' to 'G' with corresponding weights. The nodes and weights are displayed in a structured format, illustrating the graph's adjacency list.](images/653035_1_En_3_Chapter/653035_1_En_3_Fign_HTML.png)

We can improve the code by making several changes.

1.  To address the concern of finding the shortest distance neighbor of the current group of nodes, we can define auxiliary parameters, such as `min_edge_length_dict` and `paths_dict` where the former tracks the minimum edge length coming out of the current node and the latter tracks the parent of the current node.

2.  Use a min heap instead of using `sort`. We push the neighbors of the current node into the heap if, and only if, the neighbor node has not been visited and it has a shorter edge length than the previous distance value stored in `min_edge_length_dict`. We retrieve the neighbor node and edge length from the heap each time.

3.  Combining (1) and (2), we bypass the need to sort all edges every time. Instead, we push to the min heap only the necessary edges that would improve the minimum edge length for neighbor nodes.

These auxiliary parameters do make our lives easier. At line 14 in Listing [3-10](#653035_1_En_3_Chapter.xhtml#PC10), we stop the while loop once we have visited all nodes. We pop a node from the min heap and then push its neighbors to the heap that satisfies the conditions at line 21\. If both conditions are satisfied, we record min edge lengths for the nodes and the path (lines 22, 24), respectively.

```
Listing 3-10
An improved version of Prim’s algorithm
```

Let us now examine the time complexity of Prim’s algorithm. Building the adjacency list takes O(E), where E is the number of edges. Each edge is processed at most once, and operations on the heap take O(logV) time, where V is the number of vertices. The overall time complexity is O((V+E)logV).

## Application

When we send files via email, we can compress the files to save space. One Greedy Algorithm for information compression is Huffman coding, named after American mathematician David Huffman. Let us see how Huffman coding works. Suppose we write our message with only eight characters “ABCDabcd” (in real life, we use 26 uppercase/lowercase letters). For this, we can encode each character using a binary number, either 0 or 1, where three bits are required to store each character; see Table [3-11](#653035_1_En_3_Chapter.xhtml#Tab11).

Table 3-11

Using a binary encoding to encode different characters

| Character | Binary Coding | Frequency |
| --- | --- | --- |
| A | 000 | 50 |
| B | 001 | 30 |
| C | 010 | 15 |
| D | 011 | 10 |
| a | 100 | 40 |
| b | 101 | 20 |
| c | 110 | 5 |
| d | 111 | 8 |

Suppose in our message, different characters appear at different frequencies (last column in Table [3-11](#653035_1_En_3_Chapter.xhtml#Tab11)). In the example, we will need a total of (50 + 30 + 15 + 10 + 40 + 20 + 5 + 8) × 3 = 534 bits to store the message. Can we do better than this?

As we observe, “A” and “a” appear most often. We could have saved more space if we had encoded them with two bits or fewer. Huffman proposed a way to encode them by constructing a binary tree or a Huffman Tree. Here are the detailed steps (Figure [3-19](#653035_1_En_3_Chapter.xhtml#Fig19)).

![Flow chart illustrating a step-by-step process with nodes and connections. The initial state lists variables A, B, C, D, a, b, c, and d with corresponding values. Each step shows nodes connected by lines, with labels indicating transitions and values. Steps progress from 1 to 7, showing changes in node connections and values, such as N1:13, N2:23, N3:35, N4:53, N5:75, N6:103, and N7:178\. The chart visually represents a sequence of operations or decisions, highlighting the flow and transformation of values through each step.](images/653035_1_En_3_Chapter/653035_1_En_3_Fig19_HTML.jpg)

Figure 3-19

The steps to construct a Huffman Tree

At the initial stage, we list out the characters and their frequencies in a dictionary format. In Step 1, we pick two characters with the least frequencies (“c” and “d” in the example) and construct a tree stump with a dummy parent node “N1” whose value is the summed frequencies of its children. Here, each node stores the name and the frequency of the current character. We replace “c” and “d” with “N1” in the dictionary. Steps 2–7 repeat the same process as Step 1\. After Step 7, we get a root node of N7 with a total frequency of 178.

We can construct the Huffman Tree by piecing together the tree stumps from Steps 1 to 7; see Figure [3-20](#653035_1_En_3_Chapter.xhtml#Fig20).

![Diagram of a Huffman Tree illustrating a binary tree structure used for data compression. The root node is labeled "N7, 178" and branches into two paths marked "0" and "1". The left path leads to node "N5, 75", which further branches to nodes "N3, 35" and "a, 40". Node "N3, 35" splits into "C, 10" and "b, 20". The right path from the root leads to node "N6, 103", branching into "A, 50" and "N4, 53". Node "N4, 53" splits into "N2, 23" and "B, 30". "N2, 23" further divides into "D, 10" and "N1, 13", which splits into "c, 5" and "d, 8".](images/653035_1_En_3_Chapter/653035_1_En_3_Fig20_HTML.jpg)

Figure 3-20

The Huffman Tree for the current example

Each character is now at the leaf node of the tree. In addition, we put 0 on the left edge and 1 on the right edge. To find the encoding for the character, we concatenate 0s and 1s while doing a root-to-leaf traversal. For example, “A” is “10”; “D” is “1100”. The Huffman coding for “ABCDabcd” is listed in Table [3-12](#653035_1_En_3_Chapter.xhtml#Tab12).

Table 3-12

Using the Huffman coding to encode different characters

| Character | Binary Coding | Huffman Coding | Frequency |
| --- | --- | --- | --- |
| A | 000 | 10 | 50 |
| B | 001 | 111 | 30 |
| C | 010 | 000 | 15 |
| D | 011 | 1100 | 10 |
| a | 100 | 01 | 40 |
| b | 101 | 001 | 20 |
| c | 110 | 11010 | 5 |
| d | 111 | 11011 | 8 |

As expected, for the most frequent characters “A” and “a”, their Huffman coding requires two bits only. Using Huffman coding, we can store the message with (2×50 + 3×30 + 3×15 + 4×10 + 2×40 + 3×20 + 5×5 + 5×8)=480 bits, that is, ~10% reduction in size compared to the original binary coding with 534 bits.

Let us now implement the Huffman coding (Listing [3-11](#653035_1_En_3_Chapter.xhtml#PC11)). We do it in two steps. First, we construct a Huffman Tree using a function `construct_huffman_tree`. The function input is `frequency_dict,` a dictionary that stores the characters and their corresponding frequencies. We start with the definition of a `TreeNode` from lines 2 to 7\. Since each time we pick two nodes with the least frequencies, we resort to the heap data structure. At lines 12–13, we construct such a min heap where each element is a tuple of frequency, name, and `TreeNode`. In the `while` loop at line 15, we keep taking out two nodes from the heap, creating their parent node, and pushing it to the heap. The loop stops when the size of the heap is 1; that is, we are left with only the root node.

In the second step, we retrieve the encoding for each character. By looking at the illustration of the Huffman Tree in Figure [3-20](#653035_1_En_3_Chapter.xhtml#Fig20), we notice the characters are at leaf nodes. Essentially, for each character, we want to find a root-to-leaf path which can be done with the help of a stack data structure. Interested readers may refer to *Chapter* [*8*](#653035_1_En_8_Chapter.xhtml) for more detailed explanations.

```
Listing 3-11
The code implementation of Huffman coding
```

After running the program, the Huffman coding for each character is printed out. It is worth mentioning that in real applications, both parties should have access to the Huffman Tree so that it will be easy to encode and decode the message.

![Python script output showing Huffman coding results. The dictionary maps characters to binary codes: 'c' to '000', 'b' to '001', 'a' to '01', 'A' to '10', 'D' to '1100', 'c' to '11000', 'd' to '11001', 'B' to '1111'.](images/653035_1_En_3_Chapter/653035_1_En_3_Figs_HTML.png)

## Summary

In this chapter, we learn about the Greedy Algorithm. It is an intuitive algorithm that attempts to find the global optimum solution by piecing together the locally best choice at each step. Most of the examples in this chapter are chosen such that they can be solved optimally using the Greedy Algorithm (except for Build TV Towers). It is not often the case. Nonetheless, the Greedy Algorithm still plays an important role in finding approximate solutions to complex problems that otherwise require exponential time algorithms (e.g., Build TV Towers, a.k.a. Set Cover Problem). In the next chapter, we will learn Dynamic Programming (DP). Similar to the Greedy Algorithm, we can use it to solve optimization problems, but it has an important difference: while the Greedy Algorithm relies on each single local best choice to hope for a global solution, the DP looks at all past choices to find the overall best combination so far, which often leads to an optimal solution.

# 4. Dynamic Programming

In this chapter, we are going to learn Dynamic Programming. The gist of Dynamic Programming is to solve the overlapping subproblems, cache the results, and reuse these results to find a solution. This is different from the divide-and-conquer introduced in Chapter [2](#653035_1_En_2_Chapter.xhtml) which divides the problem into a series of individual and *nonoverlapping* subproblems. Dynamic Programming utilizes the idea of recursion in Chapter [1](#653035_1_En_1_Chapter.xhtml) and caches the intermediate results. It can be used to find the optimal solution for certain problems where the Greedy Algorithm in Chapter [3](#653035_1_En_3_Chapter.xhtml) can only find an approximate solution. In the chapter, we use a “bottom-up” approach to cache the results by storing them in a one-dimensional table or multidimensional tables. Let us get started!

## Fibonacci Number

As an introductory example to this chapter, consider this problem. Suppose we have a pair of newborn rabbits. They mature in the second month and give birth to another pair of rabbits in the third month. Also, the newborns (one male and one female) mature in the second month and become parents to another pair. Assuming no rabbits die in this one year, how many rabbits in total after one year?

To attack this problem, let us make a table to help us. In Table [4-1](#653035_1_En_4_Chapter.xhtml#Tab1), we keep track of the pairs of newborns and adults, respectively, and their sums are saved in the last column. In the first month, we only have a pair of newborns. In the second, the newborns mature into adults. In the third, the newly matured rabbits give birth to a pair of newborns. In the fourth, the same pair of parents gives birth to another pair of newborns. In the meantime, the newborns in the third month mature into adults. We can keep going like this and fill in the table till the 12th month. By the end of the year, there will be 144 pairs of rabbits in total!

Table 4-1

The growth of the rabbit family in a year

| Month | # Pair of Newborns | # Pair of Adults | Total # Pair of Rabbits |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 1 | 2 |
| 4 | 1 | 2 | 3 |
| 5 | 2 | 3 | 5 |
| 6 | 3 | 5 | 8 |
| 7 | 5 | 8 | 13 |
| 8 | 8 | 13 | 21 |
| 9 | 13 | 21 | 34 |
| 10 | 21 | 34 | 55 |
| 11 | 34 | 55 | 89 |
| 12 | 55 | 89 | 144 |

The total pair of rabbits form a sequence which is known as the *Fibonacci sequence*, named after the Italian mathematician Leonardo of Pisa, also known as Fibonacci. In mathematics, a 0th term is also introduced. Suppose *F*(*n*) is the Fibonacci sequence, *F*(0) = 0\. From Table [4-1](#653035_1_En_4_Chapter.xhtml#Tab1), we can see *F*(1) = 1, *F*(2) = *F*(1) + *F*(0) = 1, *F*(3) = *F*(2) + *F*(1) = 2, *F*(4) = *F*(3) + *F*(2) = 3, …, *F*(12) = *F*(11) + *F*(10) = 89 + 55 = 144\. In general, *F*(*n*) = *F*(*n* − 1) + *F*(*n* − 2) if *n*≥2, else 1.

Let us try to code a solution to find the nth Fibonacci number, applying the recursion knowledge learned in Chapter [1](#653035_1_En_1_Chapter.xhtml). The solution seems straightforward (Listing [4-1](#653035_1_En_4_Chapter.xhtml#PC1)).

```
Listing 4-1
Find the Fibonacci sequence using recursion
```

Using this code, let us find the 12th Fibonacci number to cross-check with our tabulated value. Sure enough, the program returns 144\. The same as that in Table [4-1](#653035_1_En_4_Chapter.xhtml#Tab1). How about the 20th number? It outputs 6765\. Then the 50th? Well… The program gets stuck! It seems to be doing some heavy computation in the background!

Let us analyze exactly what is being computed. Instead of *F*(50), let us analyze a smaller number, say, *F*(6), as shown in Figure [4-1](#653035_1_En_4_Chapter.xhtml#Fig1). Let us examine how many *F*(*n*) are calculated.

![Flow chart illustrating a recursive function, F(), with F(6) as the root node. The chart branches into two main paths: F(5) and F(4). Each node further branches into smaller sub-nodes, representing the recursive calls down to F(0). The structure visually represents the breakdown of the function into its components, highlighting the recursive nature of the process.](images/653035_1_En_4_Chapter/653035_1_En_4_Fig1_HTML.jpg)

Figure 4-1

The calculation tree for F(6), the sixth number of the Fibonacci sequence

From the tree diagram, it is seen that *F*(6) is computed once, *F*(5) once, *F*(4) twice, *F*(3)three times, *F*(2) five times, *F*(1) seven times, and *F*(0) four times. There are indeed a lot of redundant calculations! Ideally, each Fibonacci number needs to be calculated only once and is reused in calculating the next larger Fibonacci number. To improve the time efficiency of the solution, we can create an *array* to store the Fibonacci number one by one. The size of the array will be the Fibonacci number to be calculated plus 1 (plus 1 because we consider 0th number as well), and the array initially contains value 0 as default. We know the first two elements are *F*(0) = 0 and *F*(1) = 1\. Then for *F*(2) and onward, we just calculate it by adding up the previous two numbers (Listing [4-2](#653035_1_En_4_Chapter.xhtml#PC2)).

```
Listing 4-2
Implement the Fibonacci sequence using Dynamic Programming with an array
```

This way, each Fibonacci number is only calculated once, which is more efficient in terms of time. However, we have used an array to store the intermediate numbers. Since we are not interested in all Fibonacci numbers but the nth number, we can target a constant space here. To achieve this, we can define two parameters `fib_num_two_steps_back` and `fib_num_one_step_back` to store the intermediate numbers, bypassing the need to store all of them. See Listing [4-3](#653035_1_En_4_Chapter.xhtml#PC3) below.

```
Listing 4-3
Dynamic Programming with no extra space for Fibonacci
```

Additionally, one can also derive a mathematical formula for the nth Fibonacci number based on the recursive relation, *F*(*n*) = *F*(*n* − 1) + *F*(*n* − 2), using the characteristic function method. See the formula below. $F_{n} = \frac{\varphi^{n} - \left( {- \varphi} \right)^{- n}}{\sqrt{5}} = \frac{\varphi^{n} - \left( {- \varphi} \right)^{- n}}{2\varphi - 1}$ $\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.6180339887\ldots$

Notice the φ term is an irrational number. This is perhaps the reason that this formula was not discovered until 600 years after the Fibonacci sequence was published – because it is difficult to guess a formula with an irrational number. When using the formula, we need to round the result to get the Fibonacci number, which is an integer.

By the way, the φ term is also called the golden ratio, which frequently appears in art, architecture, and natural sciences. Let us now try the ratio of two subsequent Fibonacci numbers, say, *F*(10)/*F*(9) and *F*(100)/*F*(99).

*F*(10)/*F*(9) = 55/34 = 1.6176, and F(100)/F(99) = 354224848179261915075 / 218922995834555169026 = 1.6180.

For completeness, let us write a program for the fourth method to calculate the Fibonacci number (Listing [4-4](#653035_1_En_4_Chapter.xhtml#PC4)).

```
Listing 4-4
Calculate the Fibonacci number using a mathematical expression
```

Methods 2 and 3 use an algorithm named *Dynamic Programming (DP)*. It is an improvement over plain recursion (method 1) by storing the results of subproblems, so that we do not need to recompute them when needed later. This optimization reduces time complexities from exponential to polynomial. Let us see more examples of DP in the subsequent sections of this chapter.

## The Generic Way of Designing a Dynamic Programming Solution

Let us look at two examples and learn how we would design a solution using DP. Here is the first one: given an array of numbers, calculate its prefix sum, *S*(*i*), which is the sum of the first *i* items of an array. Suppose the array of interest is [-2, 1, -3, 4, -1, 2, 1, -5, 4]. We can calculate its prefix sum by summing up the first few items each time, as shown in Figure [4-2](#653035_1_En_4_Chapter.xhtml#Fig2).

![Table illustrating the calculation of prefix sums from an original array. The original array is displayed as: -2, 1, -3, 4, -1, 2, 1, -5, 4\. Each prefix sum is calculated by cumulatively adding elements from the start of the array. The prefix sums are shown as follows: Prefix Sum[0] = -2, Prefix Sum[1] = -1, Prefix Sum[2] = -4, Prefix Sum[3] = 0, Prefix Sum[4] = -1, Prefix Sum[5] = 1, Prefix Sum[6] = 2, Prefix Sum[7] = -3, Prefix Sum[8] = 1\. The final prefix sum array is: -2, -1, -4, 0, -1, 1, 2, -3, 1.](images/653035_1_En_4_Chapter/653035_1_En_4_Fig2_HTML.jpg)

Figure 4-2

A naïve way to calculate the prefix sum of an array of integers

This follows the definition of prefix sum and gives the correct answer. But is it efficient? Not really. This would require a total number of *n*(*n* + 1)/2 evaluations, leading to O(n²) time complexity. We can see the same issue as the Fibonacci sequence that lots of duplicated calculations are done here. In Figure [4-2](#653035_1_En_4_Chapter.xhtml#Fig2), the subsequent subarray is just one element larger than the preceding one, but the calculation is mostly repeated for both subarrays.

Let us take the chance to devise a DP solution. Here are the generic procedures for it.

*   Write down the target in simple words.

*   Find the recurrence relation for the target using previous results.

*   Design and iteratively populate one-dimensional or higher-dimensional tables to store the intermediate results.

*   In most cases, find the target either at the beginning or at the end of the table. In other cases, scan through the entire table for the desired target.

Let us apply the instructions to our prefix sum problem. First, in the current case, we want the prefix sum, *S*(*i*), of an array of numbers *a*[0], *a*[1], …, *a*[*i*]. Then, we need to ask, can we find *S*(*i*) in terms of *S*(*i* − 1), *S*(*i* − 2), . . *S*(1), *S*(0), and/or {*a*[0], *a*[1], …, *a*[*i*]} ? The answer is yes. *S*(*i*) = *S*(*i* − 1) + *a*[*i*]. Based on this recurrence relation, we can construct a one-dimensional table and fill the numbers one by one. This approach is both linear in time and space (Figure [4-3](#653035_1_En_4_Chapter.xhtml#Fig3) and Listing [4-5](#653035_1_En_4_Chapter.xhtml#PC5)).

![Table showing an original array and its corresponding prefix sum. The original array consists of the sequence: -2, 1, -3, 4, -1, 2, 1, -5, 4\. Below it, the prefix sum array is displayed as: -2, -1, -4, 0, -1, 1, 2, -3, 1\. Arrows indicate the cumulative addition process for each element in the prefix sum.](images/653035_1_En_4_Chapter/653035_1_En_4_Fig3_HTML.jpg)

Figure 4-3

Prefix sum using an array to save previous results

```
Listing 4-5
Prefix sum using a naïve approach and Dynamic Programming
```

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_4_5_prefix_sum.py` is executed, displaying two identical lists: `[-2, -1, -4, 0, -1, 1, 2, -3, 1]`. The lists appear as output in the notebook, indicating the result of the script.](images/653035_1_En_4_Chapter/653035_1_En_4_Figf_HTML.png)

Let us use the same array [-2, 1, -3, 4, -1, 2, 1, -5, 4] for another question. Suppose this time you will need to find the maximum subarray. To be precise, a subarray is a contiguous array of numbers that is part of the original array. For example, [1, -3, 4] or [4, -1, 2, 1] or [4] or the entire array.

A naïve approach would find all subarrays, calculate their sums, and pick the largest. For an array of size n, we would have *n*(*n* + 1)/2 possible subarrays. And then it takes linear time to calculate the sum for each subarray. Overall, this requires O(n³) time.

Certainly, we can do better than this. Why don’t we try a DP solution using the procedures laid out above? First, let *S*(*i*) be the maximum sum of a subarray from *a*[0], *a*[1], …, *a*[*i*]. Then we need to find the recurrence relation of *S*(*i*) using {*S*(*i*−1),*S*(*i*−2),…*S*(0)}, *a**n**d*/*o**r* {*a*[0],*a*[1],…,*a*[*i*]}.So far so good. Can we find the recurrence relation? Well …, it seems difficult since *S*(*i* − 1) stores the summation of an arbitrary subarray of *a*[0], *a*[1], …, *a*[*i* − 1], and for *S*(*i*), we do not know if it considers *a*[*i*] or not. However, we can *strengthen* the definition a bit; let *S*(*i*) be the maximum sum of a subarray from *a*[0], *a*[1], …, *a*[*i*], *ending at a*[*i*]. Based on this definition, *S*(*i*) must include *a*[*i*] as part of sum calculation. Then we only need to check the sign of *S*(*i* − 1)– if it is negative, ignore it as addition of a negative number will bring down the value of total summation, but otherwise include it. In sum, we have found the recurrence relation of *S*(*i*) = *a*[*i*] +  max (*S*(*i* − 1), 0).

The code is now straightforward to write (Listing [4-6](#653035_1_En_4_Chapter.xhtml#PC6)). It takes linear time O(n) to find the answer.

```
Listing 4-6
The implementation of the maximum subarray
```

![Screenshot of a Python code execution in a Jupyter Notebook. The command `run listing_4_6_max_subarray.py` is executed in cell `[2]`, and the output displayed is `6`.](images/653035_1_En_4_Chapter/653035_1_En_4_Figh_HTML.png)

One thing to note is that the answer is not necessarily located at the end of the table. For instance, in the current example, it is in the middle. The subarray [4, -1, 2, 1] yields the largest sum of 6.

## Longest Common Subsequence and Substring

When my son’s teacher Mrs. Wessels first taught him rhyming words at kindergarten, he often came home excited, chanting “Cat – Rat – Sat – Bat – Mat – Fat – Hat – Flat – Chat rhyme!” These rhyming words really got him interested in learning and remembering English words. Let us now look at two rhyming words, for example, “nature” and “nurture,” and try to find the length of the longest subsequence and substring of both words. Before that, let us review what a subsequence and a substring are for an English word. By definition, a substring consists of consecutive letters of a word, whereas a subsequence is not necessarily consecutive. In the current case, the longest substring for both words is “ture” with a length of 4; the longest subsequence is “nture” with a length of 5.

Finding either the longest subsequence or substring seems to be a challenging task. Nonetheless, let us give it a try and do the subsequence first. The naïve approach would be to find all subsequences of both words and then compare and find the longest matching subsequence. Clearly, this is time-consuming. Since this chapter is about Dynamic Programming, maybe we can devise a more efficient solution using DP.

Let us first draw an analogy to the Fibonacci problem. In Fibonacci case, we have the straightforward recurrence relation for the nth number, i.e., *F*(*n*) = *F*(*n* − 2) + *F*(*n* − 1); we will need to find the recurrence relation for the string case here. Let *L*(*i*, *j*) correspond to the maximum length of the longest subsequence of the first *i* characters of string 1 and first *j* characters of string 2\. The goal is to find the relation of *L*(*i*, *j*) with *L*(*i* − 1, *j* − 1)/*L*(*i*, *j* − 1)/*L*(*i* − 1, *j*). That is to say, the maximum length of longest subsequence for both strings can be deduced based on that of the shorter strings.

Before we move on, let us create a two-dimensional table where the y axis is for “nature”, the x axis is for “nurture”, and the value at each cell records the maximum length of a subsequence so far (Table [4-2](#653035_1_En_4_Chapter.xhtml#Tab2)). Maybe we can find the hidden relation by doing this exercise.

Table 4-2

Finger exercise to find the maximum common subsequence of “nature” and “nurture”

|   | n | u | r | t | u | r | e |
| n | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| a | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| t | 1 | 1 | 1 | 2 | 2 | 2 | 2 |
| u | 1 | 2 | 2 | 2 | 3 | 3 | 3 |
| r | 1 | 2 | 3 | 3 | 3 | 4 | 4 |
| e | 1 | 2 | 3 | 3 | 3 | 4 | 5 |

As shown in Table [4-2](#653035_1_En_4_Chapter.xhtml#Tab2), each cell is the answer to a subproblem of the original problem. For example, the top left cell asks: What is the longest common subsequence of “n” and “n”? And the answer is 1\. Take another example: the cell where 2 appears first records the longest common subsequence of “nat” and “nurt”, which is “nt” with a length of 2\. In addition, the first row and first column are special cases where it compares the first character of one word against the other word. Both can be populated first in the table.

For the second character onward, it follows: $L\left( {i,\ j} \right) = \left\{ \begin{matrix} {L\left( {i - 1,\ j - 1} \right) + 1,\ \mathit{if}\ s\lbrack i\rbrack = = s\lbrack j\rbrack} \\ {\max\left( {L\left( {i - 1,\ j} \right),\ L\left( {i,\ j - 1} \right)} \right),\ \mathit{if}\ s\lbrack i\rbrack! = s\lbrack j\rbrack} \\ \end{matrix} \right.$

Here, we compare the last characters of both strings first. If they are equal, we have one common character there already. To find the total length of common characters, we add the value of both strings, one character smaller. Alternatively, if the last characters are different in both words, we consider both cases where one string is one character shorter than the other. The code for implementing the longest common subsequence is in Listing [4-7](#653035_1_En_4_Chapter.xhtml#PC7).

```
Listing 4-7
Implementation of the longest common subsequence of two strings
```

![Python code snippet for calculating the longest common subsequence between two strings, "nature" and "nurture". The code initializes a matrix and iterates through each character of the strings, updating the matrix based on character matches. The final result is printed. Key functions include `range`, `len`, and `max`.](images/653035_1_En_4_Chapter/653035_1_En_4_Figj_HTML.png)

To find the max length of a common subsequence, we go to the last cell of the DP table since it compares the full length of strings 1 and 2, which gives the longest sequence of common characters. The time complexity is O(m×n) where m and n are the lengths of strings 1 and 2, respectively, and the same for space complexity.

Next, let us apply the same technique to find the longest common substring of “nature” and “nurture”. Similarly we will need an *L*(*i*, *j*) that corresponds to the max length of the longest substring of the first *i* characters of string 1 and first *j* characters of string 2\. The goal is to find the relation of *L*(*i*, *j*) based on *L*(*i* − 1, *j* − 1)/*L*(*i*, *j* − 1)/*L*(*i* − 1, *j*).

Let us give it a try. Analogous to the longest common subsequence case, we compare the last character of string 1 and string 2\. If they are the same, we will simply add 1\. But, wait, we cannot simply find the relation based on *L*(*i* − 1, *j* − 1) or *L*(*i*, *j* − 1) or *L*(*i* − 1, *j*). We do not know whether the longest common substring contains this last common character or not. It does not need to. Here is one counterexample. Suppose s1 = “aacb”, s2 = “aaab”. The last character is the same character “b”. We cannot simply add 1, because the longest common substring for s1 and s2 is “aa” which does not contain the last character of “b”.

To mitigate this issue, as in the case of finding the max sum of a subarray in the previous Section, we can **strengthen** our definition of *L*(*i*, *j*) a bit: we will need one additional constraint on top of current definition. The new definition of *L*(*i*, *j*) is that it records the length of the longest common substring of the first *i* characters of string 1 and first *j* characters of string 2, **with both the ith character of string 1 and jth character of string 2 in the common substring**.

With this extra constraint, it is now possible to find a recurrence relation as below. $L\left( {i,j} \right) = \left\{ \begin{matrix} {L\left( {i - 1,j - 1} \right) + 1,\mathit{if}\ s\lbrack i\rbrack = = s\lbrack j\rbrack} \\ {0,\mathit{if}\ s\lbrack i\rbrack! = s\lbrack j\rbrack} \\ \end{matrix} \right.$

Let us now construct a table for “nature” and “nurture” using this relation; see Table [4-3](#653035_1_En_4_Chapter.xhtml#Tab3).

Table 4-3

The Dynamic Programming table for the maximum common substring of “nature” and “nurture”

|   | n | u | r | t | u | r | e |
| n | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| a | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| t | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| u | 0 | 1 | 0 | 0 | 2 | 0 | 0 |
| r | 0 | 0 | 2 | 0 | 0 | 3 | 0 |
| e | 0 | 0 | 0 | 0 | 0 | 0 | 4 |

We see a lot of 0s where the ending characters of both substrings are different.

In this example, the max length appears at the last element of the table, but it does not need to. It could appear at any place in the table. For the “aacb” and “aaab” example, it is in the middle of the table.

Table 4-4

The Dynamic Programming table for the maximum common substring of “aacb” and “aaab”

|   | a | a | a | b |
| a | 1 | 1 | 1 | 0 |
| a | 1 | 2 | 2 | 0 |
| c | 0 | 0 | 0 | 0 |
| b | 0 | 0 | 0 | 1 |

The code implementation is in Listing [4-8](#653035_1_En_4_Chapter.xhtml#PC8). The time and space are the same O(m×n) where m and n are the lengths of strings 1 and 2, respectively.

```
Listing 4-8
Implementation of the longest common substring of two strings
```

![Python code snippet for finding the longest common substring between two strings. The function `longest_common_substring` initializes a 2D list `dp` to store lengths of common substrings. It iterates through the strings `A` and `B`, updating `dp` based on character matches. The maximum length of common substrings is tracked with `max_len`. The code includes a test case comparing the strings "nature" and "nurture".](images/653035_1_En_4_Chapter/653035_1_En_4_Figl_HTML.png)

## Knapsack

Let us continue practicing Dynamic Programming by looking at a problem of a different flavor. Say you have a backpack with a total capacity of 24 pounds. There are also four items in the room, each with a weight of 16, 14, 10, and 5 pounds, and a value of 16, 12, 8, and 1 dollars, respectively. The goal is to collect items that can fit into your backpack and have the most total value.

Let us summarize the conditions in Table [4-5](#653035_1_En_4_Chapter.xhtml#Tab5).

Table 4-5

The value and weight of all items

|   | Item 1 | Item 2 | Item 3 | Item 4 |
| --- | --- | --- | --- | --- |
| Value ($) | 16 | 12 | 8 | 1 |
| Weight (lb) | 16 | 14 | 10 | 5 |

As an initial attempt, we are tempted to grab item 1 since it has the largest value of 16 dollars, but it takes up much of the allowed capacity. If we do pick item 1, we can only fit item 4 into the bag. Then the total value is $17\. Here we just exercised a **Greedy Algorithm**, though we should not rely on value alone to determine the item to choose; use the per-pound dollar amount as a criterion instead. Let us add an additional row to Table [4-5](#653035_1_En_4_Chapter.xhtml#Tab5). It turns out the items are already sorted based on value/weight ratio (Table [4-6](#653035_1_En_4_Chapter.xhtml#Tab6)). Using the ratio as a guide, we still arrive at item 1 and item 4 with a combined value of $17.

Table 4-6

Add an extra row of value/weight ratio to the previous table

|   | Item 1 | Item 2 | Item 3 | Item 4 |
| --- | --- | --- | --- | --- |
| Value ($) | 16 | 12 | 8 | 1 |
| Weight (lb) | 16 | 14 | 10 | 5 |
| Value/Weight ($/lb) | 1 | 0.857 | 0.8 | 0.2 |

But it is a suboptimal solution since a combination of items 2 and 3 gives $20\. It is not surprising that the Greedy Algorithm fails to find the optimal solution. The requirement here is to maximize the dollar amount subject to the capacity constraint of the backpack. The complexity here is that the weights are discrete – it is very likely we do not use up the full capacity of the bag. For example, in our suboptimal solution, we used only 21 of the 24 allowed capacity. To make the Greedy Algorithm work in this scenario, we will need to *relax* the constraints on weight – allowing us to put part of the item in the backpack. As a concrete example, let us say items 1, 2, 3, and 4 are, respectively, dusts of gold, silver, bronze, and iron. Then we will collect all 16 pounds of gold and 8 pounds of silver, reaching a total value of 16 + (8/14) × 12 = $22.86 (obviously, gold/silver is way more expensive in real life).

Let us now go back to the original problem with an integer weight value. We will need to devise a Dynamic Programming solution. Let us follow the procedures outlined in Section “[The Generic Way of Designing a Dynamic Programming Solution](#653035_1_En_4_Chapter.xhtml#Sec2)” and give it a try.

Let us formalize the problem in mathematical notation. Given a number of items, *i* = 0, 1, …, *n*, we want to maximize total value of *V*, subject to the constraint that the total weights are no greater than *C*. As a first attempt, we will see if we can calculate *V*(*i*), i.e., the maximum achievable value of first *i* items, based on *V*(*i* − 1), *V*(*i* − 2), …, *V*(1), etc. Use the example above, *V*(1) = 16, and then the second item comes in, and due to capacity constraint, we cannot include it to the bag, so *V*(2) is still 16\. Then arrives the third item; we know the best value for *V*(3) is 20, but we cannot simply derive it based on *V*(1) and/or *V*(2), which are both 16.

It seems a one-dimensional array is oversimplified for the current problem. Maybe we need to add a second dimension, capacity, to our process. We now maximize the maximum retainable value *V*(*i*, *c*), given a subset of items 1, 2, …, *i*, and a bag of the capacity constraint of *c*. To find the recursion relation, we ask if we *can* fit the last item *i* into the bag. If not, *V*(*i*, *c*) = *V*(*i* − 1, *c*), i.e., the maximum attainable value is the same with or without the last item. But if we can, we continue to ask if we *want* to include the item *i* into the bag. See the flow diagram in Figure [4-4](#653035_1_En_4_Chapter.xhtml#Fig4).

![Flow chart illustrating a decision-making process for the knapsack problem. The chart begins with the question, "Can we fit last item i into the bag?" followed by the condition w_i leq c. If "Yes," it asks, "Do we want to include last item i into bag?" leading to two options: "Yes" results in v_i + V(i-1, c-w_i), and "No" results in V(i-1, c). If "No" to the initial question, it directly leads to V(i-1, c). The final step is to "Retain the max of two."](images/653035_1_En_4_Chapter/653035_1_En_4_Fig4_HTML.jpg)

Figure 4-4

A flow diagram to devise a DP solution for the knapsack problem without repeats

We can construct the DP table for the current problem, based on this diagram. The two-dimensional table is shown below.

The `x` axis is the capacity, increasing from 0 to 24, whereas the `y` axis is for the number of items, from 0 to 4\. As usual, we introduce the 0th row and 0th column with 0s values for convenience. The maximum attainable value is at the bottom right of the table. The implementation of it is in Listing [4-9](#653035_1_En_4_Chapter.xhtml#PC9).

```
Listing 4-9
The DP solution for the knapsack problem without repeats
```

![Python code screenshot of a function implementing the knapsack problem without repetition. The function `knapsack_no_repeat` takes `weights`, `values`, and `capacity` as parameters. It initializes a 2D list `V` for dynamic programming. The function iterates over item indices and capacities, updating `V` based on item inclusion or exclusion. The main block defines `weights` as [16, 14, 10, 5], `values` as [16, 12, 8, 1], and `C` as 24, then prints the result of the function call. Keywords: Python, knapsack problem, dynamic programming.](images/653035_1_En_4_Chapter/653035_1_En_4_Fign_HTML.png)

The time and space complexity of the current program are both O(n×C) where n denotes the number of items and C is the capacity of the bag. But is it an efficient algorithm? It does not seem so. We see lots of 0s in the DP table (Table [4-7](#653035_1_En_4_Chapter.xhtml#Tab7)). As a contrived example, say, we have the same four items, but have a bag of a capacity of 1 billion pounds. Well, we humans can tell the answer in a few seconds (i.e., grab all items), but the computer still must loop through billions of scenarios to arrive at the correct answer. As a matter of fact, the knapsack problem is NP-complete and has no known polynomial solution so far.

Table 4-7

The DP table for the knapsack problem without repeats

|   | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 12 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 8 | 8 | 12 | 12 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 20 |
| 4 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 8 | 8 | 8 | 8 | 12 | 12 | 16 | 16 | 16 | 16 | 16 | 17 | 17 | 17 | 20 |

Let us now look at a variant of the original knapsack problem. This time, suppose there are infinite supplies of each item – you can take however many copies of the same items you want. Then what is the maximum attainable value? I guess we can follow the same logic as the non-repeat case and construct a similar flow diagram in Figure [4-5](#653035_1_En_4_Chapter.xhtml#Fig5). We first check if we *can* fit the last item into the bag. If so, do we *want* to include it? We see only one slight difference here after we decide to include the item into the bag (highlighted in red in Figure [4-5](#653035_1_En_4_Chapter.xhtml#Fig5)). The total value is *v*[*i*] + *V*(*i*, *c* − *w*[*i*]) instead of *v*[*i*] + *V*(*i* − 1, *c* − *w*[*i*]) in the non-repeat case. This is because we can now pick up any items we want, including the ith item.

![Flowchart illustrating a decision process for fitting the last item i into a bag. It starts with the question: "Can we fit last item i into the bag? Is w_i leq c?" If yes, it asks: "Do we want to include last item i into bag?" If yes, the value is v_i + V(i, c - w_i); if no, it is V(i-1, c). If the initial answer is no, the value is V(i-1, c). The process involves retaining the maximum of two values.](images/653035_1_En_4_Chapter/653035_1_En_4_Fig5_HTML.jpg)

Figure 4-5

A flow diagram to devise a DP solution using a two-dimensional table for the knapsack problem with repeats

This works, and the modification to the previous code is minimal, just change the index at line 10 in Listing [4-9](#653035_1_En_4_Chapter.xhtml#PC9). But do we really need to construct a two-dimensional DP table? If we do a one-dimensional table instead, we aim to find the maximum value of *V*(*i*)given a multiset of items 1, 2, 3, …, *i*. We aim to find the recursion relation based on *V*(*i* − 1), *V*(*i* − 2), …, and *V*(1). But as in the non-repeat case, we will need additional information of capacity to construct a two-dimensional table. Instead of *V*(*i*), how about *V*(*c*) ? The problem is then reduced to find the maximum attainable value of *V* given a capacity *c*. Since all items are available, we can iterate through them all and find the max value of *V* (make sure the item can fit into the bag, i. e., *w*[*i*] ≤ *c*). If none of them can fit into the bag, *V*(*c*) = 0\. See the flow diagram in Figure [4-6](#653035_1_En_4_Chapter.xhtml#Fig6).

![Flowchart illustrating a decision process for fitting items into a bag. The top question asks, "Can we fit any of item i into the bag? For i: 1 to, is any w_i leq c ?" Two branches follow: "Yes" leads to "max { v_i + V(c - w_i) }" and "No" leads to "0". The flowchart represents a decision-making process in a knapsack problem context, focusing on item weight w_i, capacity c, and value v_i .](images/653035_1_En_4_Chapter/653035_1_En_4_Fig6_HTML.jpg)

Figure 4-6

A flow diagram to devise a DP solution using a one-dimensional table for the knapsack problem with repeats

The one-dimensional DP table and code are shown below (Table [4-8](#653035_1_En_4_Chapter.xhtml#Tab8) and Listing [4-10](#653035_1_En_4_Chapter.xhtml#PC10)). Same as the non-repeat scenario, the max value is at the last entry of the table. The time and space complexity are the same O(n×C).

Table 4-8

The DP table for the knapsack problem with repeats. The x axis is the capacity of the knapsack

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 8 | 8 | 8 | 8 | 12 | 12 | 16 | 16 | 16 | 16 | 16 | 17 | 17 | 17 | 20 |

```
Listing 4-10
The DP solutions for the knapsack problem with repeats
```

![Python code screenshot showing two functions for solving the knapsack problem. The first function, `knapsack_with_repeat`, uses dynamic programming to calculate the maximum value with repeated items. The second function, `knapsack_repeat_2D`, also uses dynamic programming but with a 2D array. Both functions take `weights`, `values`, and `capacity` as parameters. The code includes example weights `[16, 14, 10, 5]`, values `[16, 12, 8, 1]`, and capacity `B = 24`. The results of both functions are printed.](images/653035_1_En_4_Chapter/653035_1_En_4_Figp_HTML.png)

## Application

When you browse a website on a computer, a cell phone, or a tablet, have you ever wondered why the images do not get squashed or stretched upon resizing the browser window? When resizing the windows, it uses an algorithm named Seam Carving to preserve the content. The algorithm was originally developed by Shai Avidan and Ariel Shamir [7]. A seam is a path of the pixels of an image that contains the least energy. A seam can be removed to decrease the size of an image or added to expand an image. Let us look at a concrete example to elaborate on these points.

The overall flow for an image resizing using seam carving is shown in Figure [4-7](#653035_1_En_4_Chapter.xhtml#Fig7).

![A series of five images illustrating the process of seam carving for image resizing. The first image shows a castle on a hill with a clear blue sky, labeled "Start with an image." The second image displays the same scene with pixel energy visualized in black and white, labeled "Calculate energy of each pixel." The third image highlights seams in red, labeled "Calculate seams, ranked by energy." The fourth image shows the removal of low energy seams, labeled "Remove low energy seams." The final image presents the resized castle image, labeled "Final image."](images/653035_1_En_4_Chapter/653035_1_En_4_Fig7_HTML.jpg)

Figure 4-7

The flow of a seam carving using an image as an example [8]

We start with an image and calculate its energy pixel-wise. Connect the pixels with low energy to form seams across the image. Remove the low-energy seams to decrease the size of the image.

In terms of the implementation, we follow these steps:

![Table showing a step-by-step process of calculating cumulative energy for seam carving. The top left table displays initial energy values. The top right table shows cumulative energy after filling the second row, with calculations like "1+1" and "8+1". The bottom left table illustrates cumulative energy after filling the last row, with sums such as "1+2" and "8+4". The bottom right table highlights the backtracking of the lowest energy pixels to find seams, with numbers "1", "2", and "3" in red.](images/653035_1_En_4_Chapter/653035_1_En_4_Fig8_HTML.jpg)

Figure 4-8

The process to find seams via DP and backtracking

1.  Calculate gradients of each pixel in the image based on its gray scale value, along the x axis and y axis. The energy will be the sum of the absolute values of the partial derivatives. $\left. e(I) = \middle| \frac{\partial}{\partial x}I \middle| + \middle| \frac{\partial}{\partial y}I \right|$  
2.  Calculate the cumulative energy for each pixel using Dynamic Programming. Figure [4-8](#653035_1_En_4_Chapter.xhtml#Fig8) provides a visual example.

Start with an initial energy 2D matrix. To calculate the cumulative energy, the first row remains the same. Each pixel in the second row will choose its three neighboring pixels in the previous row, and pick the lowest value to add. Notice, the pixels at both edges only have two neighboring pixels. Repeat the same process for the third row and onward. Finally, a map of cumulative energy for each pixel is generated.

1.  Based on the cumulative energy map, we backtrack the minimums bottom-up to recover the seam with minimal energy. In this case, the seam is highlighted in red.

2.  Depending on the number of seams specified, you remove the seam iteratively.

Let us do it step-by-step. We will implement the first step, i.e., calculate the gradient of the pixel in Listing [4-11](#653035_1_En_4_Chapter.xhtml#PC11).

```
Listing 4-11
Calculate the gradient of a 2D matrix
```

![Screenshot of a Python script for calculating the gradient of a 2D image matrix. The code defines a function `calculate_gradient` to compute gradients along x and y axes using absolute values. The main section initializes a matrix `I` and its gradients `Ix` and `Iy`. It compares results with `np.gradient(I)`. The script includes comments and matrix representations, with key variables highlighted in different colors for clarity.](images/653035_1_En_4_Chapter/653035_1_En_4_Figs_HTML.png)

`Numpy` has a built-in function `np.gradient` for calculating the gradient of a matrix. Let us cross-validate our code with that. Given an input matrix *I* = [[1, 2, 1], [0, 0, 1], [3, 2, 1]]. Both yield the same result for *I*[*x*] = [[-1, -2, 0], [1, 0, 0], [3, 2, 0]] and *I*[*y*] = [[1, 0, -1], [0, 0.5, 1], [-1, -1, -1]].

One thing to keep in mind is that in image processing, the x direction is vertical, while the y direction is horizontal, which might be contrary to our intuition. Another important point is that the image that is loaded into the program may likely be in the data type of `np.uint8` format, which covers a data range from 0 to 255\. It will always convert the result into this range. See the example below. Therefore, when using the gradient function, be sure to convert the data type to allow the result to be of a wider data range. A simple way is to convert it to a Python list.

![Python code output showing the result of running a script named "Listing_4_11_seam_carving_calculate_gradient.py". The output consists of three matrices. The first matrix is a 3x3 array with values: [-1, -2, 0], [1, 0, 0], [3, 2, 0]. The second matrix is a 3x3 array with values: [1, 0, -1], [0, 0.5, 1], [-1, -1, -1]. The third matrix is a list of lists combining the previous matrices: [[-1, -2, 0], [1.0, 0.0, 0.0], [3, 2, 0], [1, 0, -1], [0, 0.5, 1], [-1, -1.0, -1]].](images/653035_1_En_4_Chapter/653035_1_En_4_Figt_HTML.png)

Move on to Step (2); Listing [4-12](#653035_1_En_4_Chapter.xhtml#PC12) calculates the cumulative energy based on Dynamic Programming. We verify it against our handwritten example in Figure [4-8](#653035_1_En_4_Chapter.xhtml#Fig8), and they do agree.

```
Listing 4-12
Calculate the cumulative energy given an original energy matrix
```

![Python code screenshot showing a function `calculate_cumulative_energy` that computes cumulative energy for a 2D list `E`. The function initializes a matrix `cumu_E` and iterates through rows and columns, updating `cumu_E` based on conditions for edge and middle columns. The code includes a test case with a 2D list `E` and prints the result of the function.](images/653035_1_En_4_Chapter/653035_1_En_4_Figv_HTML.png)

Next is to find a single seam based on the cumulative energy (Listing [4-13](#653035_1_En_4_Chapter.xhtml#PC13)). The program returns the indexes of the pixels with the lowest energies.

```
Listing 4-13
Find a single seam from the cumulative energy matrix
```

![Python console screenshot showing a command and output. The command is "run Listing_4_13_find_single_seam.py" and the output is a list of tuples: [(0, 1), (1, 0), (2, 0)].](images/653035_1_En_4_Chapter/653035_1_En_4_Figy_HTML.png)

After running the program, it returns (0,1), (1,0), and (2,0), which correspond to the second pixel in the first row, the first pixel in the second row, and the first pixel in the third row. This agrees with our hand calculation in Figure [4-8](#653035_1_En_4_Chapter.xhtml#Fig8).

Finally, as displayed in Listing [4-14](#653035_1_En_4_Chapter.xhtml#PC14) we can write a `seam_carving` function to remove the desired number of seams and create a GIF image to show the seam carving in process. Make sure we have created a directory “tower_images” which will be used to save all intermediate images before generating a GIF image.

```
Listing 4-14
The code to remove a desired number of seams for a given image
```

A comparison between the original image [8] and the current implementation after removing 500 seams is shown in Figure [4-9](#653035_1_En_4_Chapter.xhtml#Fig9). Despite the downscaling of the image, the feature of the castle is largely preserved. Instead, many of the pixels from the sky and grass are removed.

![A split image showing a historic stone tower with three cylindrical turrets under a blue sky with wispy clouds. The left side includes a person in a red jacket walking on a grassy hill near the tower, while the right side shows the same scene without the person. The tower features arched windows and decorative battlements.](images/653035_1_En_4_Chapter/653035_1_En_4_Fig9_HTML.jpg)

Figure 4-9

The castle image before and after removing 500 seams

## Summary

In this chapter, we introduce Dynamic Programming via the example of the Fibonacci sequence. We solve it by storing the previous Fibonacci numbers in a one-dimensional table. We then lay out the general approach to design a Dynamic Programming solution, where sometimes we need to *strengthen* the definition to find the recurrence relation. We further look at the long common substring/subsequence and knapsack problems before we wrap up the chapter with a real-world application of the Seam Carving algorithm. Dynamic Programming can be difficult to grasp at the beginning, but with plenty of practice, it will become natural for you to spot the pattern (i.e., identifying overlapping subproblems) and design a solution with it.

# 5. RSA Cryptosystem

When you enter a password at a website or make online purchases, have you ever wondered how the data is securely transmitted over the Internet? Yes, you guessed it right – the modern browsers use security protocols such as HTTPS to protect our data in transit. In this chapter, we will review one of the well-known public key cryptography methods called the RSA Cryptosystem, named after its inventors, Ron **R**ivest, Adi **S**hamir, and Leonard **A**dleman. In RSA, both sender and receiver (even the attacker) know the public key beforehand. The sender uses the public key to encrypt the message, and the receiver uses the private key known only to himself/herself to decrypt the message. The RSA involves a bit of math, including finding the greatest common divisor of two integers and a primality test using Fermat’s Little Theorem. Fret not, let us unpack it slowly.

## Caesar Cipher

Before we discuss the modern algorithm to encrypt data, let us see how the ancient greats protected their data. The Roman general Julio Cesar once developed an encryption method, named the Caesar cipher, and used it in his correspondence. The idea is simple (Figure [5-1](#653035_1_En_5_Chapter.xhtml#Fig1)): for any letter in the original text, replace it with a new letter that is shifted by a fixed number of places down the alphabet. For example, if the word is “ABC” and the right shift is three places, the encrypted message would become “DEF”. Note that the alphabetic order is cyclic, that is, if the word is “XYZ”, the new message will be “ABC”.

![Flow chart illustrating a mapping of letters from two rows. The top row contains letters A to Z, and the bottom row contains letters D to C. Dotted arrows connect each letter from the top row to a corresponding letter in the bottom row, indicating a shift in position.](images/653035_1_En_5_Chapter/653035_1_En_5_Fig1_HTML.jpg)

Figure 5-1

An example of a Caesar cipher where each letter is shifted by three positions

The implementation of the Caesar cipher is in Listing [5-1](#653035_1_En_5_Chapter.xhtml#PC1). We leverage the built-in package `string` for quick access to all 26 lowercase letters and uppercase letters. In the encryption function `caesar_cipher_encrypt`, we loop through the characters one by one: if the character is either a lowercase or uppercase letter, we find its index and shift it by the desired places as specified in the input parameter `shift`. The modulo operation at lines 8 and 12 fulfills the cyclic requirement of the alphabet. If the character is not in the alphabet, such as a white space or a punctuation mark, we record it as is. Note that the decryption function is just the reverse operation of the encryption: we only need to pass `-shift` as an input parameter to the `caesar_cipher_encrypt` function.

```
Listing 5-1
The Caesar cipher
```

As an example, if we provide a quote “Stay hungry. Stay foolish.” as input to our cipher, it outputs a secret message: “Vwdb kxqjub. Vwdb irrolvk.”

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_5_1_caesar_cipher.py` is executed. The output shows an encrypted message: "Vwdb kxqjub. Vwdb irrolvk." and its decrypted form: "Stay hungry. Stay foolish." This demonstrates the use of a Caesar cipher for encryption and decryption.](images/653035_1_En_5_Chapter/653035_1_En_5_Figb_HTML.png)

The Caesar cipher is not secure. The only secret parameter in the cipher is the `shift` which can be easily figured out by brute force. In this chapter, we will learn how modern encryption algorithm, i.e., the RSA Cryptosystem, works. Using RSA, when we encrypt a message, we can use a public key and make it known to others. The receiver will decrypt the message with a private key.

## RSA Initial Encounter

Let us delve a little bit into the well-known and widely used RSA public key Cryptosystem. Believe it or not, we can implement an initial version of RSA following the below instructions.

Here are the steps:

1.  Find two prime numbers *p* and *q* (*p* ≠ *q*).

2.  Calculate *n* which is *p* × *q*.

3.  Calculate *t* which is (*p* − 1) × (*q* − 1).

4.  Find *e* such that *e* < *t* and *e*, *t* are coprime or relatively prime.

5.  Find *d* such that *d* × *e* % *t* = 1.

    (for a message, *m* < *n*)

6.  With public key pair (*e*, *n*), you encrypt the message by *m*^(*e*) % *n*.

7.  With private key pair (*d*, *n*), you decrypt the encrypted message, *m*^ʹ by (*m*^ʹ)^(*d*) % *n*.

In Step (4), the coprime or relatively prime means the Greatest Common Divisor (GCD) of those two numbers is 1\. In the Python `math` module, there is a function called `gcd`, and we can use it here. The code implementation is shown in Listing [5-2](#653035_1_En_5_Chapter.xhtml#PC2).

```
Listing 5-2
An initial version of RSA
```

Let us try with an original message of 89\. The encrypted message becomes 1394, which is decrypted to its original value.

![Screenshot of a Python script execution in a terminal. The script, named "listing_5_2_rsa_encryption_initial.py," displays three lines of output. The first line shows "Original message is 89," the second line reads "Encrypted message is 1394," and the third line states "Decrypted message is 89." The script demonstrates the process of encrypting and decrypting a message using RSA encryption.](images/653035_1_En_5_Chapter/653035_1_En_5_Figd_HTML.png)

## Greatest Common Divisor

Let us take a deeper look at some of the methods used in the previous code. First, we will examine the Greatest Common Divisor. In ~300 BC, the great Greek mathematician Euclid described a method to find the GCD of two integers in his *Elements*. Here is a concrete example using the Euclidean algorithm. Suppose we have two integer numbers (57, 24), we first calculate their remainder, as 57%24 = 9\. We replace the first number with the second and the second with the remainder. After this, the number pair becomes (24, 9). Moving on to calculate the remainder of the new numbers, as 24 % 9 = 6, and the pair becomes (9, 6). Then the new remainder = 9 % 6 = 3, and the new number pair is (6, 3). Finally, 6%3 = 0, the number pair becomes (3,0). Since the second number equals 0\. The algorithm stops, and the GCD of (57, 24) is 3, which is the first number in the final pair (3,0).

Euclid finds the GCD of two integers in an iterative manner. We can implement it either in an iterative way or in a recursive way (Listing [5-3](#653035_1_En_5_Chapter.xhtml#PC3)).

```
Listing 5-3
Find the GCD of two integers iteratively and recursively
```

![Screenshot of a Python console displaying the command `run Listing_5_3_find_greatest_common_denominator.py` followed by the output `3` repeated three times. The image shows the execution of a script to find the greatest common denominator, with the result being `3`.](images/653035_1_En_5_Chapter/653035_1_En_5_Figf_HTML.png)

## Find Prime Numbers

The prime numbers play a critical role in the security of the RSA algorithm, thanks to the fact that there is no efficient algorithm for prime factorization. Let us think about how to decide if a number is prime or not. By definition, a number is a prime number if its factors are only 1 and itself. So, any even number (except for 2) cannot be a prime number. For an odd number, say, 9, we check from 2 to 8, if any of the numbers from 2 to 8 is divisible by 9\. The fact that 9%3=0 means that 3 is another factor of 9, making it a composite number. Naïvely, we can implement it by looping through all numbers less than the current number and checking the remainder of the current number % number. If any of the remainder is 0, it is not a prime number. As an improvement, we can check with a smaller range, that is, up until the *square root* of the odd number in interest, and round down to the nearest integer.

Let us now write a function to find all prime numbers with a given number of digits in Listing [5-4](#653035_1_En_5_Chapter.xhtml#PC4).

```
Listing 5-4
Find prime numbers for an N-digit number
```

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_5_4_find_prime_numbers.py` is executed, resulting in the output: "There are in total 21 prime numbers for a number of 2 digits." The list of prime numbers displayed is: 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97.](images/653035_1_En_5_Chapter/653035_1_En_5_Figh_HTML.png)

We can find 21 prime numbers with 2 digits. They are 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, and 97.

This method above finds prime numbers correctly. But there is a more efficient way of finding prime numbers, called “The Sieve of Eratosthenes,” which is named after the Greek polymath Eratosthenes. Here is a story of him measuring the circumference of the earth.

Eratosthenes observed that on the Summer Solstice, the sunlight shined to the bottom of a well in his hometown, Syene (modern Aswan), which indicates that the sun was directly above the well on the day of the Summer Solstice. However, a pole standing on the ground in Alexandria, Egypt's second largest city, far to the north, cast a brief shadow on the same day. Eratosthenes believed that this shadow was created by the angle of the pole and the sunlight in Alexandria. He measured the length of the pole and the shadow and found that the angle was about 7.2°. This angle was created by the fact that the earth is a sphere. Since 360° equals 50 times 7.2°, it means that the circumference of the Earth is 50 times the distance between Alexandria and Syene. At that time, it took 50 days to travel by camel from Alexandria to Syene. The camels walk approximately 18.5 kilometers throughout the day. Based on this estimation, the distance between the two cities is approximately 925 km, and the circumference of the earth is 50 times that distance, or approximately 46,250 km. Compared to the established circumference of the Earth's equator, which is approximately 40,076 km, this is a marvelous achievement!

Back to our discussion of finding primes. Here is how “The Sieve of Eratosthenes” works:

For a positive integer *n*, find all prime numbers that are not greater than $\sqrt{n}$. In the range 1, 2, …*n*, cross out all the multiples of all prime numbers (e.g., 2×, 3×, etc.); what is left are the prime numbers less than *n*.

Let us try with an example. Find all prime numbers up to 20.

1.  Find all odd primes that are less than the $\sqrt{20}$. That is, 3 only.

2.  Find all odd numbers from 1 to 20, that is, [3, 5, 7, 9, 11, 13, 15, 17, 19].

3.  Cross out the multiples of 3.

4.  The rest are all prime numbers up to 20, [3, 5, 7, 11, 13, 17, 19].

Below is the code (Listing [5-5](#653035_1_En_5_Chapter.xhtml#PC5)) to find all prime numbers given the number of digits using “The Sieve of Eratosthenes.”

```
Listing 5-5
The Sieve of Eratosthenes
```

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_5_5_find_prime_numbers_eratosthenes.py` is executed, resulting in the output: "There are in total 8363 prime numbers for a number of 5 digits."](images/653035_1_En_5_Chapter/653035_1_En_5_Figj_HTML.png)

At line 9, we do not use the prime numbers but use the odd numbers instead, since it is easier this way to implement, though it has incurred some extra calculations. After running the program, we now know there are 8363 prime numbers with 5 digits.

## An Improved Version of RSA

Let us recap how RSA works. Say we have two friends, Alice and Bob. Alice wants to send a message to Bob and does not want it to be intercepted by others. So, Alice decides to encrypt her message. Since RSA is a public key cryptosystem, no communication between Alice and Bob is needed.

Here are the detailed steps:

1.  Bob finds two large prime numbers p and q and calculates *N* = *p* × *q* and a totient (*p* − 1) × (*q* − 1).

2.  Bob finds e such that *gcd*(*e*, (*p* − 1) × (*q* − 1)) = 1\. In other words, *e* and totient are relatively prime.

3.  Bob calculates also a private key *d* such that *d* × *e* % (*p* − 1) × (*q* − 1) = 1.

4.  Bob publishes the public key pair (*N*, *e*).

5.  Alice uses public key pair (*N*, *e*) to encrypt her message, *m*. The encrypted message *m*^′ = *m*^(*e*) % *N*.

6.  Bob receives the encrypted message *m*^′ and decrypts it using the private key pair (*N*, *d*) to retrieve the original message *m* = (*m*^′)^(*d*) % *N*.

Bob knows both public and private key pairs, while Alice only knows the former. There is no need to have private communication between Alice and Bob, as Bob makes the public key pair known to both.

Let us revisit our initial version of RSA in Section [“RSA Initial Encounter”](#653035_1_En_5_Chapter.xhtml#Sec2). In Step (1), for the prime numbers *p* and *q*, we have chosen 53 and 59\. But both are so small that they can be easily figured out, making our encrypted message insecure. In real applications, the prime numbers used are at least a couple of thousand bits.

To generate a prime number with a thousand bits, we can generate a random number with, say, 1000 bits. After all, it is just a concatenation of 0s and 1s. Python’s built-in `random` package has a method `getrandbits` for an easy generation of such a large number. For example, `random.getrandbits(1000)` generates one such a number with ~300 digits:

```
6064220305421484119350690260329730709570911997766726779333222524858638156212524954485529082270698393290238036503185539523551848514533724312413240670484540982837451137177074370496105258667409827729082189227236262635537171644405059649147107324474346753890791376646944596073115016352918112891036559562161.
```

After we have a random number, the next task is to test if it is a prime number. If we do a series of modulo operations up to the square root of the number, as we did in the previous section, it would be impossible to complete it in a reasonable time since we would need ~10^(150) checks. Instead, we will do a primality test leveraging Fermat’s Little Theorem. Suppose we have a prime number *p*, according to Fermat^’s Little Theorem, for any integer *z*, 1 ≤ *z* < *p*, *z*^(*p* − 1) % *p* = 1.

Let us test it with an example, say *p* = 7, then for any 1 ≤ *z* < 7, *z*⁶ % 7 = 1\. That is, all 1⁶ % 7, 2⁶ % 7, 3⁶ % 7, 4⁶ % 7, 5⁶ % 7, 6⁶ % 7 should evaluate to 1\. A quick check confirms that this is indeed correct.

For the primality test, we will pick up one number randomly, say, *z*, that is smaller than the large number generated, *p*. To test if *p* is a prime number or not. We will test if condition *z*^(*p* − 1) % *p* = 1 is satisfied or not. If it does not, then *p* is a composite number. But if it does, we are not 100 % sure it is a prime. In practice, we sample *k* such random numbers that are smaller than *p*, and test the condition repeatedly. If all *k* such cases pass the check, we are very confident that the randomly generated number is a prime.

But wait, we will need to calculate *z*^(*p* − 1) % *p* but *p* and *p* − 1 are such large numbers with ~300 digits. Python’s built-in function `pow` will fail miserably. We will need to find an efficient algorithm to do this.

Let us look at one example. Suppose we need to calculate 2⁷ % 3\. One way is bottom − up (left part of Figure [5-2](#653035_1_En_5_Chapter.xhtml#Fig2)), that is, calculate 2¹ % 3 first, and then plug in the result of 2¹ % 3 to 2² % 3, and then calculate 2³ % 3 using the result in the previous step. Repeat this seven times to get the final answer.

We still need to perform ~10^(300) rounds of modulo operations. This is no good. Instead, we can do a repeated squaring (right part of Figure [5-2](#653035_1_En_5_Chapter.xhtml#Fig2)). To calculate 2⁷ % 3, we need to find 2⁶ % 3\. Since 6 is an even number, we just need to calculate 2³ % 3, then 2¹ % 3\. Even for a large number such as ~10^(300), we only need to do eight or nine modulo arithmetic calculations (2⁸=256 < 300 < 2⁹=512). Note to implement the repeated squaring, we will need to discuss if the exponent is odd or even.

![Mathematical expressions illustrating modular arithmetic with powers of 2 modulo 3\. The equations are: - 2^1 % 3 = 2 - 2^2 % 3 = 2 times 2 % 3 = 1 - 2^3 % 3 = 1 times 2 % 3 = 2 - 2^4 % 3 = 2 times 2 % 3 = 1 - 2^5 % 3 = 1 times 2 % 3 = 2 - 2^6 % 3 = 2 times 2 % 3 = 1 - 2^7 % 3 = 1 times 2 % 3 = 2 Additional calculations include: - 2^7 % 3 = 2 times 2^6 % 3 = 2 times 1 % 3 = 2 - 2^6 % 3 = (2^3)^2 % 3 = 2^2 % 3 = 1 - 2^3 % 3 = 2 times (2^1)^2 % 3 = 2 times (2)^2 % 3 = 2 - 2^1 % 3 = 2 % 3 = 2 The expressions demonstrate the cyclical nature of powers of 2 modulo 3.](images/653035_1_En_5_Chapter/653035_1_En_5_Fig2_HTML.jpg)

Figure 5-2

Run the modulo operation efficiently using a repeated squaring method

Let us continue to review the RSA steps. In Step (2), we will find *e*. We can use Euclid^’s algorithm to find the greatest common divisor of *e* and (*p* − 1) × (*q* − 1). Typically, we choose a small prime number for e, such as 3, 5, 7, 11, 13, 17, or 19\. If any of these numbers is not relatively prime to (*p* − 1) × (*q* − 1), we will go back to Step (1) and regenerate a new pair of large prime numbers *p* and *q*.

In Step (3) we will need to find the private key *d* such that *d* × *e* % (*p* − 1) × (*q* − 1) = 1. In our initial version, we start from 1 and increase it by one each time. This is obviously not efficient for a huge totient number, (*p* − 1) × (*q* − 1). Instead, we can use the more efficient *extended Euclid*^’*s algorithm* to find *d*. It takes two positive integer numbers *x* and *y* as inputs (suppose *x* > *y*) and returns (1) GCD of *x* and *y* (2) *α* (3) *β*, such that *d* = *x* × *α* + *y* × *β*.

In Step (3), we will pass (*p* − 1) × (*q* − 1) as *x* and *e* as *y* to the *extended Euclid*^’*s algorithm* and obtain GCD of (*p* − 1) × (*q* − 1) and *e*, *α*, and *β*. The GCD of (*p* − 1) × (*q* − 1) and *e* will be 1 as we have already checked in Step (2) – both numbers are co − prime. Then *β* from extended Euclid algorithm is what we need for *d*.

Now let us shift our focus to the *extended* *Euclid’s algorithm*. Let us build some intuition by looking at one example in Figure [5-3](#653035_1_En_5_Chapter.xhtml#Fig3). Say we have two integers 30 and 20, we will find gcd(30, 20), *α*, and *β*. Using Euclid’s GCD algorithm, we reduce gcd(30, 20) to gcd(20, 10) in the next step. In the final step, we stop at gcd(10, 0) that tells us the GCD is 10\. Once we know GCD, we can calculate *α* = 10 / 10 = 1\. Going up one step, we can calculate *β* = (gcd - *α* × 20) / 10 = (10 - 20) / 10 = -1\. We have (10, 1, -1) as our result.

![The image illustrates the process of finding the greatest common divisor (gcd) using the Euclidean algorithm and expressing it as a linear combination. The formula is given as gcd(x, y) = a times x + beta times y . The steps show calculations for gcd(30, 20) , gcd(20, 10) , and gcd(10, 0) , with arrows indicating progression. The final results are gcd = 10 , beta = -1 , and a = 1 .](images/653035_1_En_5_Chapter/653035_1_En_5_Fig3_HTML.jpg)

Figure 5-3

An example of extended Euclid’s algorithm

Formally, we can write the following pseudocode for the extended Euclid algorithm in Figure [5-4](#653035_1_En_5_Chapter.xhtml#Fig4). For the base case, the algorithm stops at *y* = 0 and returns *x*, 1, 0\. For a general case, the values returned are explained in the red box below.

![The image depicts the Extended Euclidean Algorithm for finding the greatest common divisor (gcd) of two integers x and y, where x geq y > 0\. The algorithm outputs integers d, alpha, and beta such that d = gcd(x, y) and d = alpha x + beta y. If y = 0, it returns x, 1, 0\. Otherwise, it recursively calls d, alpha', beta' = Extended-Euclid(y, x % y) and returns d, beta', alpha' - leftlfloor frac{x}{y} rightrfloor beta'. The formula is further expanded to show the calculation of d using alpha' and beta'.](images/653035_1_En_5_Chapter/653035_1_En_5_Fig4_HTML.jpg)

Figure 5-4

The pseudocode for extended Euclid’s algorithm

Let us finish our review of the RSA steps. After Step (4), where the public key pair is published, finally, in Steps (5) and (6), we will use repeated squaring for fast modular arithmetic calculation.

Combining all the above discussions, we can now implement the RSA algorithm as a Python class, `RSA`, as displayed in Listing [5-6](#653035_1_En_5_Chapter.xhtml#PC7). At line 2, we use a seed of 1234 (or any other integer number as a seed) to generate reproducible results.

```
Listing 5-6
A complete implementation of RSA with prime numbers of a thousand bits
```

While implementing and testing the program above, we may encounter several issues. First, we may have got the “maximum recursion depth is exceeded” message. It turned out the *d* value returned from extended Euclid algorithm (line 67) was negative and during the decryption step (line 84), the recursive fast modular method fails to hit the base condition (i. e., the exponent becomes 0) as the exponent is always negative. This is because the *β* value from the extended Euclid algorithm can take a negative value. For example, in our previous example, gcd (30, 20), we have − 1 for *β*. If *β* is negative, we can force it to be positive by adding the totient value (see line 70 in Listing [5-6](#653035_1_En_5_Chapter.xhtml#PC7)).

In addition, when generating *k* random numbers less than a large number, we first tried the handy `random.sample(range(N), k)` function. But since N is huge, it caused an overflow error: `Python int too large to convert to C ssize_t`. Instead, we resorted to `random.randint(N)` (line 47).

Furthermore, the `fast_modular_arithmetic` method may fail at larger prime numbers *p* and *q* with 1500 bits or above where the same stack overflow message showed up. For the current program, we stick to 1000 bits for *p* and *q*, on the safe side. This is expected as more bits are introduced, more work needs to be done for modular operations. It is fine to choose a thousand − bit prime number for *p* and *q*.

Let us encrypt a message: “Stay hungry. Stay foolish!” For converting the Unicode characters to integers, we can use the built-in `ord` function. For example, `ord (``"S")` returns 83, `ord(``" ")`→ 32 and `ord("."`)→ 46 and `ord("!")` → 33. Then the message is represented in integer form as 831169712132104117110103114121463283116971213210211111110810511510433. The reverse function is `chr` that takes in an integer as input and returns the corresponding character.

After running RSA algorithm, the encrypted message becomes 274048837315349413830944253740649285089457986612143670943949246041337497333326621671636664544673503901886956027512693481064463522857392406448045385284711854480373805114213416136025422356787298483876054560762246062028678969863054767591534292852824031965577576244823083938800050182839301216888975866207363618659815270863900435578417196988540540036307828014357275226706493672678632378315741764630176947128510306525156177968411928884123061802795151675933795090101454209722961391375566177.

We can get the original message back by calling the `rsa_decrypt` method. The intermediate parameters including *p*, *q*, *e*, *N*, *d*, and totient are also printed out; see below.![Screenshot of a Python script execution displaying RSA encryption variables. The script, "Listing_5_6_rsa_all_in_one.py," outputs an original message as a long numeric string. Variables include "p," "q," "e," and "," each followed by lengthy numeric values. The variable "e" is set to 7\. The screenshot captures the console output, focusing on cryptographic data representation.](images/653035_1_En_5_Chapter/653035_1_En_5_Figm_HTML.gif)

![The image displays a series of numerical sequences related to encryption and decryption processes. It includes a section labeled "Encrypted message" followed by a long string of numbers, and another section labeled "Decrypted message" with a different sequence of numbers. The numbers appear to represent encoded and decoded data, illustrating a cryptographic transformation.](images/653035_1_En_5_Chapter/653035_1_En_5_Fign_HTML.png)

## Application

RSA is a cornerstone of modern cryptography and plays a critical role in securing communications over the Internet. RSA is central to Secure Sockets Layer (SSL)/Transport Layer Security (TLS), the cryptographic protocols that encrypt data sent over networks (such as HTTPS for websites). RSA helps encrypt the session key during the initial handshake, ensuring a private and secure communication between the client and server. As another example, RSA is used for creating digital signatures where it can verify a message or document has not been altered and it was indeed sent by the purported sender. RSA also finds applications in email encryption protocols such as Pretty Good Privacy (PGP) and Secure/Multipurpose Internet Mail Extensions (S/MIME).

## Summary

In this chapter, we review the RSA Cryptosystem. It is a public key cryptosystem where both sender and receiver know the public key, whereas only the receiver has the private key to decrypt the message. The security of RSA lies in the fact that it is difficult to factor a large integer number (e.g., in Section “[An Improved Version of RSA](#653035_1_En_5_Chapter.xhtml#Sec5)”, the N is of ~600 digits). As a reference to the state of the art, the mathematicians are excited at being able to factor the ninth Fermat number 2^(512)-1 by using a nationwide network of computers, which has “only” 155 decimal digits. Barred from any breakthrough, the RSA will remain secure.

We start the chapter by implementing a naïve version of RSA where the prime number chosen is so small that it can be guessed by brute force. In the enhanced version of RSA, we have chosen prime numbers with a thousand bits. To handle mathematical operations on large numbers, we have introduced several techniques including (1) the Euclidean algorithm to find the Greatest Common Divisor of two integers, (2) repeated squaring to do fast modular arithmetic, (3) Fermat’s Little Theorem for primality test, and (4) the Extended Euclidean Algorithm to find the private key. We close the chapter by encrypting and decrypting a real message using the RSA algorithm.

# 6. Monte Carlo

The movie *Oppenheimer*, directed by Christopher Nolan, is a great hit, bagging a whopping seven Academy Awards including Best Picture, Best Director, Best Actor, and Best Supporting Actor. The movie unfolds against the backdrop of the Manhattan Project. During the famous Manhattan Project, computer simulations were used to simulate nuclear chain reactions. The Monte Carlo method was invented at the same time by Stanislaw Ulam and John von Neumann. In this chapter, we will learn how to generate random numbers and test their uniformity and independence statistically. We will also see Monte Carlo in action: from finding the value of π to solving integrals. We will further introduce the Markov Chain Monte Carlo and one of its applications: drawing samples from a probability density function using the Metropolis–Hastings algorithm. We will conclude the chapter by presenting an application of Monte Carlo in simulating the endemic.

## Generate a Random Number

Monte Carlo is a simple but beautiful technique. You give a series of instructions to a computing machine, let it run the experiment many times, and each time feed it with random inputs. The result from this type of experiment can then be utilized to approximate the outcome of a real event. It is a simulation technique that leverages random numbers to gain insights into problems that would have otherwise been mathematically intractable. It is more like an engineering way of finding an approximate result rather than giving a robust mathematical proof.

The key to the success of the Monte Carlo method is the generation of random numbers. In the early days, people generated random numbers by casting lots, throwing dices, dealing out cards, or drawing numbered balls from a well-stirred urn. Some publishers also published a big book of 1 million random numbers. Of course, as long as it was published, it is not random anymore.

Back then at Los Alamos, two great minds, John von Neumann and Nicholas Metropolis, devised the famous *mid-square method*. Here is how it works: You start with a four-digit integer, square it, pick up the middle four digits, and repeat. You would end up with a sequence of random numbers. For example, you start with X[0] = 6632, square it to get 43983424, and take the middle part for X[1] = 9834\. Do it again to get X[2]=7075.

This seems to be a smart way to generate random numbers, and it is easy to code it up (Listing [6-1](#653035_1_En_6_Chapter.xhtml#PC1)). And using a seed number of 6632, we get 20 random numbers, [0.9834, 0.7075, 0.0556, 0.3091, 0.5542, 0.7137, 0.9367, 0.7406, 0.8488, 0.0461, 0.2125, 0.5156, 0.5843, 0.1406, 0.9768, 0.4138, 0.123, 0.5129, 0.3066, 0.4003].

```
Listing 6-1
Generate a random number using the mid-square method
```

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run listing_6_1_middle_square.py` is executed, producing two arrays of decimal numbers. The first array includes values like 0.6652, 0.9834, and 0.7075, while the second array starts with 0.1009, 0.018, and 0.0324, followed by several zeros. The output appears to be a result of a numerical computation or simulation.](images/653035_1_En_6_Chapter/653035_1_En_6_Figb_HTML.png)

Let us try with different seeds, for example, 0003 or 1009? With a seed of 3, we get [0.0003, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]; with 1009, it is [0.1009, 0.018, 0.0324, 0.1049, 0.1004, 0.008, 0.0064, 0.004, 0.0016, 0.0002, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]. Alas, the numbers degenerate!

The *mid-square method* certainly has limitations. Inspired by the Fibonacci sequence, some proposed the following to get random numbers: *X*[*i*] = (*X*[*i* − 1]+*X*[*i* − 2])%*m*, *i* = 1, 2…

where *X*[−1] and *X*[0] are seeds, then the random number *R*[*i*] = *X*[*i*]/*m*.

Unfortunately, this is a horrible method as the numbers generated are monotonously increasing, not random at all. Before we talk about good random number generators, let us ponder: Can a deterministic computer generate truly random numbers? No, it cannot. The computer can at best generate a long sequence of non-repeating numbers. However, if the sequence is long enough, for example, in the order of a billion numbers, then this sequence of numbers, usually called pseudorandom numbers (PRNs), can be used for practical applications such as in gambling, engineering, and stock market prediction. On the other hand, to get truly random numbers, one needs to rely on the truly random events occurring in nature such as [atmospheric noise](https://en.wikipedia.org/wiki/Atmospheric_noise), thermal noise, and other external electromagnetic/quantum phenomena. Oh, yes, you can also turn to lava lamps for help! As shown in the video [9], one can leverage the stochastic nature of the lava lamp to generate random numbers. If you take a snapshot of the array of the lava lamps at the interval of even a split second, pixel by pixel, none of these snapshots will be the same. Believe it or not, the security of the Internet can be protected by lava lamps!

Let us now look at the Linear Congruential Generator (LCG). The computer uses LCG to generate random numbers. A typical procedure is as follows:

1.  Choose an integer “seed”, *X*(0).

2.  Set *X*(*i*) = *a X*(*i* − 1) % *m*, where *a* and *m* are carefully chosen constants.

3.  Set the ith pseudorandom number as *U*(*i*) = *X*(*i*)/*m*.

As an example, let set seed *X*(0) = 4, and set *X*(*i*) = 5 *X*(*i* − 1) % 7. Then *X*(1) = 20 % 7 = 6, *X*(2) = 2, *X*(3) = 3, *X*(4) = 1, *X*(5) = 5, etc. Then *U*(1) = *X*(1)/*m* = 6/7, *U*(2) = 2/7, *U*(3) = 3/7.

Obviously, since the cycle is just 7, the PRNs are not random enough. Here is a better LCG, also called *Desert Island Generator*, which is used in several simulation languages and has nice properties, including long cycle times. Below is its formula. Can we find the first 20 random numbers from it? Let us set the seed as 12345678 and implement it in Listing [6-2](#653035_1_En_6_Chapter.xhtml#PC2). *X*[*i*] = 16807*X*[*i* − 1]%(2^(31)−1), *i* = 1, 2, 3… *R*[*i*]=*X*[*i*]/(2^(31)−1),*i*=1,2,3…

```
Listing 6-2
Implement a Desert Island Generator
```

![Screenshot of a Python script execution in a terminal. The command `run listing_6_2_linear_congruent_generator_16867.py` is executed, producing a list of numerical values: [0.8657, 0.6218, 0.1772, 0.8029, 0.8434, 0.762, 0.6895, 0.6834, 0.2, 0.693, 0.5222, 0.161, 0.2775, 0.5923, 0.1444, 0.1316, 0.0235, 0.1857, 0.3221, 0.1654]. The numbers appear to be generated by a linear congruent generator.](images/653035_1_En_6_Chapter/653035_1_En_6_Figd_HTML.png)

The first 20 random numbers from LCG-16807 are 0.0057, 0.6218, 0.1772, 0.0029, 0.8434, 0.762, 0.6095, 0.6834, 0.2, 0.693, 0.5222, 0.161, 0.2775, 0.5923, 0.1444, 0.1316, 0.0235, 0.1857, 0.3281, 0.1644.

It is easy to note that the seed plays an important role. Once the formula and seed are set, the sequence of PRN is determined. In simulation, you can set a seed for consistent results and debugging. But in general, you need different sequences of PRNs to do the Monte Carlo simulation. In such a case, we can resort to the Python `random` package. It will generate a distinct random seed each time based on your system time. By the way, Python uses the Mersenne Twister developed by Makoto Matsumoto and Takuji Nishimura [10], which has a period of 2^(19937) – 1.

## Test Uniformity and Independence of Random Numbers

We have just explored various ways to generate pseudorandom numbers using a computer. We need ways to test how good these numbers are. To be specific, we are going to test the uniformity and the independence of the generated number sequence.

To test the quality of the random numbers, we will do a statistical test. Our null hypothesis *H*[0] would be *the generated sequence is uniform* (*or independent*) and the alternative hypothesis *H*[1] would be the opposite – *the sequence is not uniform* (*or independent*). We will calculate some test statistic *z*[0] and compare it with the value derived from the probability density distribution. This comparison will help us accept or reject the null hypothesis *H*[0]. One real − life example of the statistical test comes from the pharmaceutical field. In the United States, the pharmaceutical companies must conduct clinical trials before submitting drugs to the Food and Drug Administration (FDA) for approval. The null hypothesis *H*[0] in a clinical trial would be that the drug is not effective in curing the disease. The alternative hypothesis *H*[1] is that the drug is effective. In such scenarios, a *p* value is often calculated and is compared against *α*, the significance level, which is usually chosen as 0.05\. If *p* value is less than *α*, we reject the null hypothesis, and the study is considered statistically significant.

We will do four tests on random numbers. The first is to test if the numbers are **uniform** within [0,1]. Here, the null hypothesis is that *the observations are uniform*. We will do a *χ*² goodness-of-fit test. Let us look at one example in Figure [6-1](#653035_1_En_6_Chapter.xhtml#Fig1).

![Flow chart illustrating a hypothesis test for uniformity of random numbers. The null hypothesis H_0 states that the random numbers are uniform. The numbers [0.8, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.9, 0.75, 0.61] are split into two groups based on whether they are less than or equal to 0.5 or greater than 0.5\. The left group [0.2, 0.3, 0.4, 0.5] has an expected value E = 5 and observed value O = 4 . The right group [0.8, 0.6, 0.7, 0.9, 0.75, 0.61] has E = 5 and O = 6 . The chi-squared statistic is calculated as chi_0^2 = sum_{i=1}^{k} frac{(O_i - E_i)cap2}{E_i} with k = 2 . The decision rule states that if chi_0^2 leq chi_{alpha, k-1}, fail to reject H_0 .](images/653035_1_En_6_Chapter/653035_1_En_6_Fig1_HTML.jpg)

Figure 6-1

Uniformity test on an array of numbers

Suppose we have generated a sequence of 10 random numbers [0.8, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.9, 0.75, 0.61]. We decide to divide the numbers into *k* groups (in the example *k*=2). We then count how many observations fall into *k* buckets. In our example, bucket 1 holds numbers in the range [0, 0.5], and bucket 2 holds numbers (0.5, 1.0]. If the numbers are uniform, we would expect each bucket to have 5 (i.e., *E*^(*i*) ) numbers, but the count numbers *O*^(*i*) may deviate from the expectation. A test statistic *χ*[0]²is calculated and compared with the *χ*[*α*, *k* − 1]² to decide if we keep or reject the null hypothesis.

We can find the *χ*[*α*, *k* − 1]² programmatically by using `scipy.stats.chi2.ppf(1-`α`, k-1)` where *α* is the significance level and *k*–1 is the degree of freedom. In this dummy example, *χ*[0]² = 0.4 *a**n**d* *χ*[0.05, 1]² = 3.84. *S**i**n**c**e* *χ*[0]²< *χ*[0.05, 1]², we fail to reject the null hypothesis. We can now claim that the numbers are uniform.

Moving on, we will do tests to check if the numbers are independent. Here, the null hypothesis is that *the observations are independent*. In the **Up and down** test, we convert the numbers into either a “+” or “-” sign. Start from the second number and look at its left neighbor; if it is bigger than the neighbor, then we record a “+” sign, otherwise a “-” sign. In contrast, for the **Above and below the mean** test, if the number is bigger than or equal to 0.5, we place a “+” sign, otherwise a “-” sign. Then we count how many consecutive “+” or “-” signs. In both cases, both counts are 3; see Figure [6-2](#653035_1_En_6_Chapter.xhtml#Fig2).

![Table displaying data for statistical tests. The first row lists numerical values: 0.8, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.9, 0.75, 0.61\. The second row shows corresponding signs for the "Up and down test": -, +, +, +, +, +, +, -, with a note "A = 3". The third row presents signs for the "Above and below the mean test": +, -, -, +, +, +, +, +, +, with a note "B = 3".](images/653035_1_En_6_Chapter/653035_1_En_6_Fig2_HTML.jpg)

Figure 6-2

Test the independence of random numbers

Let A denote the total number of runs “up and down” out of *n* observations. If *n* is large (≥20) and numbers are independent, then $A \approx Nor\left( {\frac{2n - 1}{3},\frac{16n - 29}{90}} \right)$ $Z_{0} = \frac{A - E\lbrack A\rbrack}{\sqrt{Var(A)}}$

where *Nor*(*μ*, *σ*) denotes the normal distribution with a mean of *μ* and a standard deviation of *σ*. Likewise, let B denote the total number of runs “above and below the mean test” out of *n* observations, of which *n*[1] observations ≥ 0.5 and *n*[2] observations < 0.5\. If *n* is large (≥20) and numbers are independent, then $B \approx Nor\left( {\frac{2n_{1}n_{2}}{n} + \frac{1}{2},\frac{2n_{1}n_{2}\left( {2n_{1}n_{2} - n} \right)}{n^{2}\left( {n - 1} \right)}} \right)$ $Z_{0} = \frac{B - E\lbrack B\rbrack}{\sqrt{Var(B)}}$

A third test on independence is the **autocorrelation test**. We define the lag-1 correlation of random numbers *R*[*i*]*s* by *ρ* = *Corr*(*R*[*i*], *R*[*i* + 1]). Ideally *ρ* should equal 0. An estimator for *ρ* is $\widehat{\rho} = \left( {\frac{12}{n - 1}\sum\limits_{k = 1}^{n - 1}R_{k}R_{k + 1}} \right) - 3$ $\widehat{\rho} \approx Nor\left( {0,\frac{13n - 19}{\left( {n - 1} \right)^{2}}} \right)$

The test statistic $\left. Z_{0} = \widehat{\rho}/\sqrt{Var\left( \widehat{\rho} \right)} \right.$.

In all three tests, we reject *H*[0] if ∣ *Z*[0] ∣  > *z*[*α*/2]. If α=0.05\. then *z*[*α*/2] = 1.96.

We can now incorporate all these four statistical tests into a Python class `StatisticalTestRandomNumbers` (in Listing [6-3](#653035_1_En_6_Chapter.xhtml#PC3)) that takes a sequence of random numbers as an input and has four methods to test uniformity and independence of the random numbers specified by the users. Let us generate, say, 10000 random numbers using Python’s built-in `random` package and test its uniformity and independence. Sure enough, it passes all four tests.

```
Listing 6-3
Statistical tests on uniformity and independence of randomly generated numbers
```

## Examples of Simple Monte Carlo Simulations

When introducing Monte Carlo simulations, the numerical estimation of π is often used as an example. The way to approach it is intuitive. Consider a circle of radius *r* inscribed in a square in the Cartesian system. We know the area ratio of the circle to the unit square is $\frac{S_{\mathit{circle}}}{S_{\mathit{square}}} = \frac{\pi r^{2}}{\left( {2r} \right)^{2}} = \frac{\pi}{4}$ $\pi = 4 \times \frac{S_{\mathit{circle}}}{S_{\mathit{square}}}$

The rest of the task is to find the area ratio of the circle to the square.

To calculate the ratio, we can generate a random point (*x*, *y*) with − 1 ≤ *x*, *y* ≤ 1 and see if it falls inside the circle or outside of it. Then π can be calculated based on the following formula: $\pi = 4 \times \frac{\mathit{Count}\ \mathit{Points}\ \mathit{Inside}\ \mathit{Circle}}{\mathit{Total}\ \mathit{Count}\ \mathit{Random}\ \mathit{Points}}$

This is illustrated in Figure [6-3](#653035_1_En_6_Chapter.xhtml#Fig3) where random points fall either within the square (blue) or outside of it (red).

![Scatter plot showing a circle centered at the origin with a radius of 1\. Blue data points are scattered inside the circle, while red data points are outside. The x and y axes range from -1.0 to 1.0\. The plot illustrates the distribution of points relative to the circle's boundary.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig3_HTML.jpg)

Figure 6-3

Estimation of *π* by tracking points falling within the inscribed circle and the square

The code to generate Figure [6-3](#653035_1_En_6_Chapter.xhtml#Fig3) is in Listing [6-4](#653035_1_En_6_Chapter.xhtml#PC4).

```
Listing 6-4
Illustration of estimating the value of π using Monte Carlo
```

To implement it programmatically, we can use `random.uniform(-1,1)` to generate random points and count how many of those are within the square; see Listing [6-5](#653035_1_En_6_Chapter.xhtml#PC5) and Figure [6-4](#653035_1_En_6_Chapter.xhtml#Fig4).

![Graph titled "Compute Pi with Monte Carlo" showing the relationship between the number of trials (log10) on the x-axis and the computed value of Pi on the y-axis. A blue line with circular markers represents the computed Pi values, starting at 4.0 and stabilizing around 3.2 as trials increase. A red dotted line indicates the actual value of Pi for reference.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig4_HTML.jpg)

Figure 6-4

The accuracy of numerical estimation of *π* increases with increasing number of simulations. The red dotted line denotes the true value of *π*

```
Listing 6-5
Find π using the Monte Carlo method
```

As shown in Figure [6-4](#653035_1_En_6_Chapter.xhtml#Fig4), the simulated value of π stabilizes after ~10000 trials. The Monte Carlo simulation result is close to the true value.

Here is another fun problem. Say you have a rod of unit length, and you accidentally break it into three pieces. What is the probability that the three pieces can form a triangle? Suppose, the lengths of three broken pieces are *a*, *b*, *c*. In order to form a triangle, and according to the Triangle Inequality Theorem, these conditions must be satisfied, i.e., *a*  + *b* > *c*, *a* + *c* > *b*, and *b* + *c* > *a*. We can run many trials using the Monte Carlo technique. Now the key task is to generate three random numbers such that their sum is equal to 1\. Here we are looking for a *Dirichlet distribution*, and we can use `numpy.random.dirichlet` to generate random values for *a*, *b*, *c* with a constraint that *a* + *b* + *c* = 1.

The implementation now becomes straightforward (Listing [6-6](#653035_1_En_6_Chapter.xhtml#PC6)). After 100,000 trials, the probability of forming a triangle is estimated to be ~0.25.

```
Listing 6-6
The probability of forming a triangle with a broken rod
```

![Python code screenshot showing a script to calculate the probability of forming a valid triangle. The code imports NumPy, defines a function `can_form_valid_triangle` to check triangle inequality, and another function `probability_form_a_triangle` to simulate trials using a Dirichlet distribution. The main block prints the probability result. Key terms: Python, NumPy, triangle inequality, Dirichlet distribution, simulation.](images/653035_1_En_6_Chapter/653035_1_En_6_Figk_HTML.png)

We can also draw random numbers from different probability distributions and feed them to a Monte Carlo simulation. In the following example (Figure [6-5](#653035_1_En_6_Chapter.xhtml#Fig5)), suppose we have three metal parts of rectangular shapes. The length of the first part follows a triangular distribution with min, mode, and max of 3.5, 4, and 5, respectively. The second follows a Gaussian of mean and standard deviation of 6 and 1, respectively. The last piece follows a uniform distribution with min and max of 4.5 and 5.5, respectively. The question is, when joining them together head-to-head, can they fit in a mold of 15 in length?

![Chart illustrating three probability distributions: a red triangular distribution labeled "Triangular(3.5, 4, 5)" with a corresponding triangular graph, a blue normal distribution labeled "Normal(6, 1)" with a bell curve graph, and a green uniform distribution labeled "Uniform(4.5, 5.5)" with a flat line graph. An arrow above indicates a range of 15.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig5_HTML.jpg)

Figure 6-5

The lengths of the three method parts follow different distributions

The `numpy.random` module has implementations of probability distributions of various sorts, including the triangular, normal, and uniform distributions we are interested in. The code is shown in Listing [6-7](#653035_1_En_6_Chapter.xhtml#PC7). After 1 million trials, the probability of fitting pieces into the mold is estimated to be ~0.44.

```
Listing 6-7
The probability of fitting metal parts to a mold
```

![Python code snippet demonstrating a simulation to calculate the probability of fitting parts in a mold. The code imports the numpy library, sets a random seed, and defines a function `prob_fitting_parts_in_a_mold` with a parameter `num_trials` set to 1,000,000\. The mold length is 15\. Three part lengths are generated using different random distributions: triangular, normal, and uniform. The total part length is calculated, and the number of successful trials is determined by comparing the total part length to the mold length. The function returns the probability of success. The script runs the function and prints the result if executed as the main program.](images/653035_1_En_6_Chapter/653035_1_En_6_Figm_HTML.png)

Just want to add a few words about the triangular distribution. A closely related distribution, the PERT distribution [11], is often used in Commercial Forecasting. It takes the same min, mode, and max values as inputs, but it has a much smoother probability density curve than the triangular counterpart. The Commercial Forecasting is complicated with various linear and nonlinear steps. Nonetheless, we can still resort to Monte Carlo to perform uncertainty estimation, i.e., putting error bars on the output parameters. The procedure is essentially similar to the simple examples discussed above: we repeatedly draw samples from input distributions and go through various calculation steps before arriving at the outputs. Since outputs are also distributions, we can do typical statistical analysis on them, such as estimation of a confidence interval. Throughout the entire procedure, we can also perform a sensitivity analysis to check how sensitive it is that the outputs respond to the perturbation of the inputs.

## Monte Carlo Integration

Another application of Monte Carlo simulation is to calculate the integral numerically. Suppose we have a finite integral and we want to find its result. $I = \int_{0}^{5}\sqrt[5]{10x^{4} + 15x^{3} + 25x^{2} + 35x + 50} \times e^{- x}dx$

It is certainly challenging to solve it by hand. But as a numerical estimation, we can plot it first and see what it looks like (Figure [6-6](#653035_1_En_6_Chapter.xhtml#Fig6)).

![A line graph depicting an exponential decay curve in blue, showing the relationship between variables X and Y. The X-axis ranges from 0 to 5, and the Y-axis ranges from 0 to 2.5\. The curve starts at the top left and decreases towards the bottom right, illustrating a decreasing trend.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig6_HTML.jpg)

Figure 6-6

A plot of the integrand

Despite its seemingly complicated mathematical formula, its plot is easy to interpret – the curve has a max value of $\left. \sqrt[5]{50} \approx 2.1867\ {at}\ x = 0\ {and~smoothly~decreases~to} \right.\sim 0.0416\ {at}\ x = 5$. To estimate the value of the integral, we can compute the area under the curve.

In numerical computation, several popular methods are used to estimate a finite integral. The first is the Riemann sum. It approximates the area under the curve from *a* to *b* by adding up the areas of *n* adjacent rectangles of width *Δx* = (*b* − *a*)/*n* and height *f*(*x*[*i*]) where *x*[*i*] = *a* + *i* × *Δx* is the right-hand endpoint of the ith rectangle. $\int_{a}^{b}f(x)dx \approx \sum\limits_{i = 1}^{n}f\left( x_{i} \right)\Delta x = \frac{b - a}{n}\sum\limits_{i = 1}^{n}f\left( {a + \frac{i\left( {b - a} \right)}{n}} \right)$

Next is the numerical integration via the Trapezoid Rule. Instead of dividing the area under the curve into rectangles, one can divide it into trapezoids. The formula to estimate the integral is listed below. The Trapezoid Rule works a little better than Riemann since approximation as a trapezoid is slightly more accurate than as a rectangle. $\int_{a}^{b}f(x)dx \approx \left\lbrack {\frac{f\left( x_{0} \right)}{2} + \sum\limits_{i = 1}^{n - 1}f\left( x_{i} \right) + \frac{f\left( x_{n} \right)}{2}} \right\rbrack\ \Delta x = \frac{b - a}{n}\left\lbrack {\frac{f(a)}{2} + \sum\limits_{i = 1}^{n - 1}f\left( {a + \frac{i\left( {b - a} \right)}{n}} \right) + \frac{f(b)}{2}} \right\rbrack$

Lastly, we can do a Monte Carlo integration. There are in general two flavors. The first one resembles the example of the estimation of π. We bound the curve with a rectangle box whose area, call it *S*, can be easily calculated. Then we draw *N* uniform random points within the rectangle and count the points falling below the curve (*C*). Then the integral can be estimated as *S* × *C*/*N*. The second method is *mean value method*. It works as follows. Let *U*[1], *U*[2], …*U*[*n*] denote a sequence of uniform (0, 1) random numbers; one can estimate the integral using below formula. $\int_{a}^{b}f(x)dx \approx \frac{b - a}{n}\sum\limits_{i = 1}^{n}f\left( {a + \left( {b - a} \right)U_{i}} \right)$

As in Listing [6-8](#653035_1_En_6_Chapter.xhtml#PC8), we have incorporated all these integration methods into a class `MonteCarloIntegration`. At line 7, we initialize seven parameters, with *n* being number of trials for Monte Carlo simulation, *a* and *b* being the limits of integral, whereas the last four specify the size of the rectangle used in the first Monte Carlo integration method discussed above. Whenever possible, we leverage the vectorization power of the `numpy` package to speed up things. The estimations of the current integral using various methods are printed to the console. We ran 1 million Monte Carlo trials.

```
Listing 6-8
Code for Monte Carlo integration
```

If we trust SciPy’s `quad` method as a golden standard, then the integral should be evaluated to a value ~2.72728151947\. Indeed, the trapezoidal method returns the same value up to the 11th decimal point. Riemann sum agrees up to the fourth decimal point. Both Monte Carlo methods are accurate to the second decimal point.

![Screenshot of Python code implementing various numerical integration methods. The code includes functions for calculating the area under a curve using rectangle, trapezoid, and Monte Carlo methods. It also features a function for integration using SciPy's quad method. Key elements include the use of numpy for calculations and random number generation, and the integration of a function over a specified range.](images/653035_1_En_6_Chapter/653035_1_En_6_Figp_HTML.png)

The integration of a smooth curve does not showcase the strength of Monte Carlo integration. Let us now look at another integral [12]. $I = \int_{0}^{2}\sin^{2}\left\lbrack \frac{1}{x\left( {2 - x} \right)} \right\rbrack dx$

This is a tricky integral because if we plug in the lower bound and upper bound values into the integral, we would encounter a `ZeroDivisionError`. Anyway, let us plot it first using the `plot_func` method of `MonteCarloIntegration.` We see wild oscillations at both ends (Figure [6-7](#653035_1_En_6_Chapter.xhtml#Fig7)).

![A line graph depicting a mathematical function with the X-axis labeled "X" ranging from 0 to 2, and the Y-axis labeled "Y" ranging from 0 to 1\. The blue line shows a wave-like pattern with high frequency oscillations at the beginning and end, and a smoother curve in the middle.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig7_HTML.jpg)

Figure 6-7

A plot of a rapidly varying integrand at both limits

![Screenshot of a Python code snippet for numerical integration. The code includes methods for calculating integrals using different techniques: Trapezoid, Monte Carlo mean value, Monte Carlo area ratio, and SciPy quad integration. Each method is wrapped in a try-except block to handle exceptions. The main function initializes instances of the `MonteCarloIntegration` class with parameters and calls the `run_with_different_methods` function.](images/653035_1_En_6_Chapter/653035_1_En_6_Figq_HTML.png)

Why don’t we try estimating the integral value using different methods in the `MonteCarloIntegration` class, which would be straightforward by calling `run_with_different_methods()`. As a result, both the Riemann sum and trapezoidal methods broke. In contrast, both Monte Carlo methods survived. The integral is estimated to be ~1.45.

![Screenshot of a Python script output showing different methods for estimating an integral. The methods include Riemann sum, Trapezoid method, Monte Carlo mean value method, Monte Carlo area ratio method, and SciPy quad integration. Each method provides an estimated value of approximately 2.727.](images/653035_1_En_6_Chapter/653035_1_En_6_Figr_HTML.png)

As we can see, Monte Carlo is good at solving integrals with non-smooth curves. Additionally, it is known for better solving multiple integrals than traditional methods.

## How Likely Will It Rain Tomorrow?

Here is a fun problem. Suppose we know that if today is sunny, then it is 90% likely that tomorrow is also sunny; conversely, if today is rainy, then there is a half/half chance that tomorrow is sunny or rainy. For a random day in the future, what is the probability of sunny and/or rainy for that day?

We can think of it as a full binary tree, as in Figure [6-8](#653035_1_En_6_Chapter.xhtml#Fig8). Starting from the root node, initially, we can assume there is a 50% chance of rain or sunny. Then, according to the conditions given, we can iteratively construct the tree as below, with the transition probability between the states shown on the edge. Under the current setting, the probability that the day after tomorrow is sunny can be evaluated to be 0.78. $\begin{array}{l} {P\left( {\mathit{Sunny}\ \mathit{the}\ \mathit{day}\ \mathit{after}\ \mathit{tomorrow}} \right) = 0.5 \times 0.9 \times 0.9 + 0.5 \times 0.1 \times 0.5 +} \\ {\mspace{495mu} 0.5 \times 0.5 \times 0.9 + 0.5 \times 0.5 \times 0.5 = 0.78} \\ \end{array}$

![Flow chart depicting a decision tree with nodes labeled "S" and "R" representing different states. The root node is labeled "1 root" and branches into two paths with 50% probability each. Subsequent nodes also branch with varying probabilities, such as 90% and 10%. The chart is organized into three levels, labeled "today," "tomorrow," and "day after tomorrow," illustrating potential outcomes over time.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig8_HTML.jpg)

Figure 6-8

Construct a binary tree to answer the question

We can further go to the next day and calculate P(Sunny) for that day to be 0.78 × 0.9 + (1 – 0.78) × 0.5 = 0.812, then the next day 0.825, 0.83, etc. We can see that after a few iterations, the P(Sunny) stabilizes at ~0.83, which is the probability that is asked for.

We can also ask the computer to simulate a sequence of states. The first state could be rain or sunny with equal probability. To simulate this, we generate a random uniform (0,1) number, and if the number is less than 0.5, we stick with R (rain), otherwise S (sunny). We can continue to build this chain of states based on the transition probabilities given. At the end of the day, the sequence could be

*   S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘R’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘R’,…

*   Or ‘R’, ‘R’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘S’, ‘R’, ‘S’, ‘S’, ‘S’, ‘R’, ‘R’…

We then can count the number of “S” and “R” and find the probability for P(sunny), which is # “S” / (# “S” + # “R”). If the sequence is long enough, the answer will be the same regardless of the initial state chosen.

The code implementation (Listing [6-9](#653035_1_En_6_Chapter.xhtml#PC9)) is straightforward, and indeed, the probability for a sunny day is ~0.833. In Figure [6-9](#653035_1_En_6_Chapter.xhtml#Fig9), we also explored the impact of the length of the sequence – the probability stabilizes after 1000 states.

![Line chart showing the probability of rain and sun on a random day against the length of a Markov Chain in base 10 exponential. The red line represents the probability of rain, starting high and remaining relatively stable. The blue line represents the probability of sun, starting lower and decreasing slightly. The x-axis is labeled "Length of Markov Chain in 10 base exponential," and the y-axis is labeled "Probability of Rain." A legend indicates the color coding for rain and sun probabilities.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig9_HTML.jpg)

Figure 6-9

Probability of rain with the length of the Markov chain

```
Listing 6-9
Find the probability of rain with Markov Chain Monte Carlo
```

![Screenshot of a Python script for simulating weather probabilities using a Markov chain. The script includes probability definitions for rain and sun transitions, with given probabilities: P(R-tomorrow|R-today) = 0.5, P(S-tomorrow|R-today) = 0.5, P(R-tomorrow|S-today) = 0.1, and P(S-tomorrow|S-today) = 0.9\. The calculated probabilities are P(S) = 0.833 and P(R) = 0.167\. The code imports libraries such as random, collections, matplotlib.pyplot, and numpy, and defines a function `generate_mcmc_chain` to create a Markov chain.](images/653035_1_En_6_Chapter/653035_1_En_6_Figu_HTML.png)

This simple weather prediction problem is an example of Markov Chain Monte Carlo (MCMC). The Monte Carlo part is that you decide based on conditional probability (e.g., roll a dice) which state to transition to from the current state, and you end up with a sequence of states, called a Markov Chain. MCMC satisfies several properties:

*   Markov Property: Future state only depends on the current state.

*   Irreducible: Transition probability from one state to another must be positive.

*   Aperiodic: It cannot get trapped in cycles.

In real applications, we will discard certain numbers of initial states as the equilibrium has not been achieved. This initial period is called a “burn-in” period. We then rely on the rest of the states which are believed to have reached equilibrium. Also, it is common to build several Markov Chains and aggregate them later.

The problem statement can be encoded into the following diagram (Figure [6-10](#653035_1_En_6_Chapter.xhtml#Fig10)). Note that the arrow describes the transition probabilities.

![Diagram of a weather transition model with two states: "Sunny" and "Rainy." Arrows indicate transitions between states with probabilities. "Sunny" transitions to itself with probability 0.9 and to "Rainy" with 0.1\. "Rainy" transitions to itself with probability 0.5 and to "Sunny" with 0.5.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig10_HTML.jpg)

Figure 6-10

A Markov chain state transition diagram

Also in matrix form, the transition probabilities can be represented as $P = \begin{bmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \\ \end{bmatrix}$

The initial state can be stored as a vector *x*⁰=[1,0]. Here we assume the first day is sunny. Then the probability for *s**u**n**n**y* / *r**a**i**n**y* for the next day *x*¹ = *x*⁰ *P* =[0.9, 0.1]; we can repeat it many times until the *x*^(*n*) stabilizes. The code in Listing [6-10](#653035_1_En_6_Chapter.xhtml#PC10) finds the equilibrium state of [0.833, 0.167].

```
Listing 6-10
Find the probability of rain via the matrix operation
```

![Screenshot of a Python script output displaying results from a weather prediction model using Markov Chain Monte Carlo (MCMC). The output lists different chain lengths and corresponding counts of sunny and rainy days. Chain lengths include 100, 1000, 10000, 100000, 1000000, and 10000000, with varying numbers of sunny and rainy days for each. The script is run using the command `run Listing_6_9_weather_prediction_mcmc.py`.](images/653035_1_En_6_Chapter/653035_1_En_6_Figw_HTML.png)

Alternatively, we can find the equilibrium state by solving the following equation, i.e.: *x**P* = *x*

where *x* = [*q*[1], *q*[2]] and *q*[1] + *q*[2] = 1\. We arrive at the same answer of [0.833, 0.167].

## Metropolis–Hastings

Suppose we know some probability density function *P*(*x*). How can we draw samples from it?

We can think of some special cases. For example, if the *P*(*x*) is a normal distribution, say *Nor*(0, 1), according to the empirical 68-95-99.7 rule, 99.7% of data fall within +/- 3 σ range (Figure [6-11](#653035_1_En_6_Chapter.xhtml#Fig11)).

![Graph of a Gaussian distribution with a blue curve representing the probability density function. The x-axis is labeled "X" ranging from -10 to 10, and the y-axis is labeled "probability density function" ranging from 0 to 0.4\. The peak is centered at 0\. A legend indicates "mean = 0, sigma = 1."](images/653035_1_En_6_Chapter/653035_1_En_6_Fig11_HTML.jpg)

Figure 6-11

A Gaussian distribution with mean 0 and standard deviation of 1

We will probably choose data within [-3,3] since they have a higher probability. Say we pick up three samples, i.e., *x* =  − 1, *x* = 0, and *x* = 2; their corresponding probabilities are calculated to be 0.242, 0.399, and 0.05, respectively, by typing the following codes at an IPython console.

![Python code snippet for calculating the stationary distribution programmatically using NumPy. The code imports NumPy, defines a transition matrix `Q` and an initial state `init_s`, and iteratively updates the state until convergence is achieved. The convergence criterion is based on an `epsilon` value, which is updated using the Euclidean distance between successive states. The final stationary distribution is printed. Key functions used include `np.array`, `np.dot`, `np.sqrt`, and `np.sum`.](images/653035_1_En_6_Chapter/653035_1_En_6_Figx_HTML.png)

To make the sampling correctly reflect the probability distribution, we will perhaps need to sample x=-1, 242 times, x=0, 399 times, and x=2, 54 times, a total of 695 samples! These samples contain many duplicates. Also, as more samples are drawn, the number of samples will have to be recalculated. Overall, it is not scalable.

Instead, we will look at a more efficient sampling technique, namely, the Metropolis–Hastings (M–H) algorithm, which is regarded as one of the top ten most influential algorithms in the 20th century by the *Computing in Science & Engineering* magazine [13].

Suppose we have some target distribution P(x), such as the one below. $P(x) = \frac{2e^{\frac{- {({x + 4})}^{2}}{2}} + 3e^{\frac{- x^{2}}{2}} + e^{\frac{- {({x - 3})}^{2}}{2}}}{\int_{- \infty}^{\infty}2e^{\frac{- {({x + 4})}^{2}}{2}} + 3e^{\frac{- x^{2}}{2}} + e^{\frac{- {({x - 3})}^{2}}{2}}dx}$

In fact, we do not even need to know the denominator, which is just a normalizing constant, and, in most cases, its integral is intractable. All we need is $\left. P(x) \right.\sim 2e^{\frac{- {({x + 4})}^{2}}{2}} + 3e^{\frac{- x^{2}}{2}} + e^{\frac{- {({x - 3})}^{2}}{2}}$.

Let us plot unnormalized P(x) first. As indicated by Figure [6-12](#653035_1_En_6_Chapter.xhtml#Fig12), all nonzero data fall within a [-10,10] region.

![Plot showing an X-Y chart of an unnormalized target distribution labeled as P(x) . The x-axis ranges from -10 to 10, and the y-axis ranges from 0 to 3.5\. The blue line graph displays multiple peaks, with the highest peak around x = 2\. The chart includes a legend in the top right corner.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig12_HTML.jpg)

Figure 6-12

A visualization of P(x)

Also, we can see three peaks at *x* =  − 4, *x* = 0, and *x* = 3, respectively. By the way, the denominator is evaluated to be ~15.04.

![Screenshot of a Python script execution in a Jupyter Notebook. The command `run Listing_6_10_weather_prediction_mcmc_matrix.py` is executed, displaying a result matrix with values `[0.83333334 0.16666666]`.](images/653035_1_En_6_Chapter/653035_1_En_6_Figy_HTML.png)

![Screenshot of a Python code execution in a Jupyter Notebook. The code imports the normal distribution function from the `scipy.stats` library and calculates the probability density function (PDF) values for the standard normal distribution with mean 0 and standard deviation 1 at points -1, 0, and 2\. The output displays the calculated probabilities: approximately 0.24197, 0.39894, and 0.05399.](images/653035_1_En_6_Chapter/653035_1_En_6_Figz_HTML.png)

Here is the Metropolis–Hastings algorithm for drawing random samples from *P*(*x*):

1.  We start with a proposal distribution *Q*(*x*), a random start point *x*[*t*] at time t.

2.  We draw a proposal sample *x*^∗ from *Q*(*x*) based on *x*[*t*].

3.  We calculate the acceptance probability *A*, to decide whether we accept *x*^∗. $A = \min(1,\frac{P\left( x^{\ast} \right)}{P\left( x_{t} \right)} \times \frac{Q\left( x_{t} \middle| x^{\ast} \right)}{Q\left( x^{\ast} \middle| x_{t} \right)}$  
4.  We generate a random uniform number from [0,1], *u*. $x_{t + 1} = \left\{ \begin{matrix} {x^{\ast}\ \mathit{if}\ A \geq u} \\ {x_{t}\ \mathit{otherwise}} \\ \end{matrix} \right.$  
5.  The sequence of values *x*[*t*] are the samples from *P*(*x*).

In Step 4, the algorithm accepts the proposed data point with a probability of *A* calculated in Step 3\. On the other hand, it rejects the proposed data point and retains the previous data point one time unit earlier. As for the proposal distribution here, it can be of any distribution, but in practice, the normal distribution is often used. The advantage of using a normal distribution is that the Q term in Step 3 will be evaluated to 1. $\frac{Q\left( x_{t} \middle| x^{\ast} \right)}{Q\left( x^{\ast} \middle| x_{t} \right)} = \frac{\frac{1}{\sqrt{2\pi}\sigma}e^{- \frac{{({x^{\ast} - x_{t}})}^{2}}{2\sigma^{2}}}}{\frac{1}{\sqrt{2\pi}\sigma}e^{- \frac{{({x_{t} - x^{\ast}})}^{2}}{2\sigma^{2}}}}$

This is not always true for other distributions. If the Q terms get cancelled out, the algorithm is also called the **Metropolis algorithm**. If choosing a normal distribution as the proposal distribution, in Step (3), we are just left with the P term. Since it is the ratio of *P*(*x*), we will not bother with the denominator terms in the probability density function *P*(*x*). The mean for the normal distribution will be *x*[*t*] but what value should be used for *σ* ? In essence, the sampling process is equivalent to a random walk (along x − axis in current case). The *σ* in the proposal function decides the step size. Obviously the *σ* value will be case − dependent. But by looking at the plot of target distribution *P*(*x*) in Figure [6-12](#653035_1_En_6_Chapter.xhtml#Fig12), we can start with *σ* = 1 for our case.

Another factor to consider is the “burn-in” period; since the sequence of proposed values forms an MCMC chain, we typically do not trust the initial points which are not at an equilibrium state and discard data in the “burn-in” period. For that, we can define a `burn_in_ratio` parameter and select the most recent data based on it. We can also keep track of the acceptance rate while implementing the M–H algorithm. Displayed in Listing [6-11](#653035_1_En_6_Chapter.xhtml#PC11) is an implementation of the Metropolis–Hastings algorithm based on the discussion so far. As shown in Figure [6-13](#653035_1_En_6_Chapter.xhtml#Fig13), the samples in green color match the true probability density function well. Note here we have normalized both so that we can compare apples with apples.

![Area chart titled "Metropolis Hastings" showing a distribution with two prominent peaks. The x-axis is labeled "X" ranging from -10 to 10, and the y-axis is labeled "Distribution (normalized)" ranging from 0 to 0.2\. The chart includes a green shaded area representing "bins" and a red line labeled "P(x)" outlining the distribution.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig13_HTML.jpg)

Figure 6-13

A comparison of the true probability density and the sampling in bins

```
Listing 6-11
The sampling of an arbitrary probability density function, P(x) using Metropolis–Hastings
```

Let us examine the acceptance rate for the simulation. It is ~0.793 for σ=1\. If increasing σ, for σ=2, 5, 10, and 20, the acceptance rate monotonously decreases to ~0.678, ~0.478, ~0.288, and ~0.150, respectively. The step size of the random walk does impact the performance of M–H sampling.

## Application

Monte Carlo methods leverage random sampling to obtain numerical results. They are widely used in many fields, particularly in situations where it is challenging to model systems analytically. Some of the key applications of Monte Carlo methods include risk analysis in finance, statistical mechanics in physics, Bayesian inference (leveraging Markov Chain Monte Carlo) in machine learning and AI, and solutions to optimization problems. In this section, we will apply Monte Carlo to study the endemic.

One of the well-known compartment models to mathematically model the spread of infectious diseases is the SIR model where S, I, and R stand for, respectively, Susceptible, Infectious, and Recovered. The entire population is assigned to different compartments and may progress between them. The susceptible becomes the infectious after being in contact with the latter. The infectious group is the group that has been infected and can infect the susceptible. The recovered are those who are either immune or deceased and can no longer be infected.

Suppose no birth and death, the laws governing the movements of people between compartments are a system of ordinary differential equations (ODEs) as listed below. $\frac{dS}{dt} = - \frac{\beta}{N}\mathit{IS}$ $\frac{dI}{dt} = \frac{\beta}{N}\mathit{IS} - \gamma I$ $\frac{dR}{dt} = \gamma I$

Here, *β* is the infection rate constant in the unit number of people infected per day per infected person, and *γ* is the recovery rate constant in the unit fraction of a person recovered per day per infected person, when time is in unit day. N is the total population. If adding three ODEs, we have: $\frac{dS}{dt} + \frac{dI}{dt} + \frac{dR}{dt} = 0$

This suggests the total population is conserved at any point in time. The ratio of *β* and *γ* gives *R*[0], which is the basic reproduction number, indicating the expected number of new infections from a single infection in a population where all subjects are susceptible.

Consider a population of 1000 where 900 are susceptible and 100 are infectious. The infection rate and recovery rate are set as 0.4 and 0.1, respectively. Our goal is to find the numbers of S, I, and R in a time horizon of 50 days. In Listing [6-12](#653035_1_En_6_Chapter.xhtml#PC12), as a first method, we can leverage the mature scientific package from `scipy` to solve a system of ODEs. At line 4, we import the `solve_ivp` module that numerically integrates a system of ordinary differential equations given an initial value. From lines 7–13, we define the ODEs, and from lines 15–22, we solve the ODEs given the initial state of S, I, and R.

Alternatively, we can also do a Monte Carlo simulation to find out the evolution of S, I, and R with time. At lines 24–54, a single Monte Carlo simulation trial is defined. First, we generate a population with an initial distribution of S, I, and R values. We use a list of length 1000 to store the population where the susceptible, the infectious, and the recovered are denoted, respectively, as 0, 1, and 2 (lines 25–31). Next, from lines 33–52, we update the values for S, I, and R each day by simulating the interaction between people at various compartments. Specifically, for the infected group:

1.  We pick a random number from [0,1]; if the number is less than the infection rate (*β*), we randomly draw *X* number of people from the population where *X* equals the number of the currently infected, and convert them to the inflected if applicable. (i.e., if the people drawn are from susceptible group, they will be converted to the infected; if people drawn are from the infected or recovered groups, do nothing).

2.  We pick another random number from [0,1]; if the number is less than the recovery rate (*γ*), we move all currently infected people to the recovered compartment. Note the use of a `while` loop at line 48.

We can certainly run the simulation multiple times to obtain a better aggregated result (lines 56–69). Finally, we can visualize the results from both methods (lines 71–82).

```
Listing 6-12
Numerical simulation of the SIR model by solving ODE and using Monte Carlo
```

We can compare the results from both methods (we run Monte Carlo simulations 1000 times). In Figure [6-14](#653035_1_En_6_Chapter.xhtml#Fig14), the solid lines are from numerical integration of the ODEs, whereas the dashed lines are from Monte Carlo simulations. We see an overall good agreement between the two methods. Also, we see an outbreak of the infectious disease (red curve). Can we prevent the outbreak?

![Graph titled "SIR Model" showing population dynamics over time in days. The x-axis represents time in days, and the y-axis represents population. The chart includes six curves: solid blue (S1), solid red (I1), solid green (R1), dashed blue (S2), dashed red (I2), and dashed green (R2). The curves illustrate changes in susceptible, infected, and recovered populations over a 50-day period.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig14_HTML.jpg)

Figure 6-14

The change of Susceptible, Infectious, and Recovered with time from solving ODE (solid lines) and Monte Carlo simulation (dashed lines)

Recall the ODE for the infectious: $\frac{dI}{dt} = \frac{\beta}{N}\mathit{IS} - \gamma I$

To prevent an outbreak, the right-hand side of the equation must be nonpositive, and plugging in the initial numbers, we have $\frac{\beta}{N}I(0)S(0) - \gamma I(0) \leq 0$

Rearrange it to arrive at $\frac{S(0)}{N}\frac{\beta}{\gamma} \leq 1$

For the current condition, the left-hand side (LHS) is evaluated to be (900/1000) × (0.4 / 0.1) = 3.6, which is greater than 1\. If, however, we reduce the infection rate by a factor of 10, through a “wear your mask” campaign, the LHS number will be reduced to 0.36, and an outbreak of the endemic should be prevented. Let us test this with a reduced *β* value of 0.04 in the run. As expected, no outbreak is seen in Figure [6-15](#653035_1_En_6_Chapter.xhtml#Fig15).

![Graph titled "SIR Model" showing population dynamics over 50 days. The x-axis represents time in days, and the y-axis represents population. The chart includes six lines: S1 (solid blue), I1 (solid red), R1 (solid green), S2 (dashed blue), I2 (dashed red), and R2 (dashed green). The legend identifies each line. The graph illustrates changes in susceptible, infected, and recovered populations over time.](images/653035_1_En_6_Chapter/653035_1_En_6_Fig15_HTML.jpg)

Figure 6-15

After reducing the infection rate by 10, there is no outbreak of the endemic

## Summary

In this chapter, we learned about Monte Carlo methods. We know that, except for leveraging the naturally occurring events, the computer-generated numbers are not truly random. However, these numbers that are usually generated using a linear congruent generator with a huge cycle are good enough for practical simulation needs. We can statistically test the uniformity (e.g., using *χ*² goodness-of-fit test) and independence of the random numbers (e.g., Up and down/Above and below the mean tests). Once the random numbers pass the tests, we can leverage them to do a variety of simulations, from finding π to solving challenging integrals. Lastly, we learned Markov Chain Monte Carlo (MCMC) via an introductory example of weather prediction. A more sophisticated application of MCMC, i.e., the Metropolis–Hastings algorithm, is explained with an example of drawing sample points from an arbitrary probability density function. Finally, we used Monte Carlo to successfully simulate the endemic using a compartment model.

# 7. A Tale of Ten Cities

In this chapter, we will introduce and learn five important algorithms via fictitious examples of a consultant and the ten most populous cities in the United States. The algorithms we are going to review are Simulated Annealing, Genetic Algorithm, Dijkstra’s Algorithm, Gradient Descent, and K-means Clustering. Buckle up, and let us begin.

## A Traveling Consultant: Part 1

As a consultant, an integral part of this book author’s job is to connect with clients. In a planned business trip, he is ambitious enough to visit the ten largest cities in the United States, in terms of population. To save time and mileage, he has decided to devise a route that starts from the home city of New York, goes to other cities in a sequential order, and finally returns to New York, with the constraint of the shortest combined distance. According to Wikipedia [14], the ten most populous US cities based on the 2020 census are New York, Los Angeles, Chicago, Houston, Phoenix, Philadelphia, San Antonio, San Diego, Dallas, and San Jose (Figure [7-1](#653035_1_En_7_Chapter.xhtml#Fig1)).

The author wonders: What is the best route to connect all cities and make the total distance shortest? The starting city is confirmed, for the second city we have nine choices, for the third city eight, … and for the penultimate city we have two options, and the last city we have one option. Then we return to NYC. If we consider all permutations, we shall get 9×8×7×6×5×4×3×2×1 = 9! = 362880 different routes. This is not a big number for a computer. We can let it compute all distances and find the shortest.

Sounds like a plan, but how do we calculate the distance between two cities? We can calculate the great-circle distance between two points on a sphere given longitudes and latitudes using the Haversine formula [15].

![Map of the United States highlighting the 10 most populous cities according to the 2020 census. Cities are marked with red dots and labeled in blue text: 1\. New York, 2\. Los Angeles, 3\. Chicago, 4\. Houston, 5\. Phoenix, 6\. Philadelphia, 7\. San Antonio, 8\. San Diego, 9\. Dallas, 10\. San Jose. The map is color-coded by region.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig1_HTML.jpg)

Figure 7-1

The ten most populous cities in the United States in 2020

The altitude and longitude of the ten cities are compiled in Table [7-1](#653035_1_En_7_Chapter.xhtml#Tab1).

Table 7-1

The longitude and latitude of the ten most populous US cities in 2020

| Rank | City Name | Longitude | Latitude |
| --- | --- | --- | --- |
| 1 | New York City | -73.940 | 40.670 |
| 2 | Los Angeles | -118.410 | 34.110 |
| 3 | Chicago | -87.680 | 41.840 |
| 4 | Houston | -95.464 | 29.741 |
| 5 | Phoenix | -112.070 | 33.540 |
| 6 | Philadelphia | -75.130 | 40.010 |
| 7 | San Antonio | -98.510 | 29.460 |
| 8 | San Diego | -117.140 | 32.810 |
| 9 | Dallas | -96.770 | 32.790 |
| 10 | San Jose | -121.850 | 37.300 |

The author then moved on to write the following code snippet in Listing [7-1](#653035_1_En_7_Chapter.xhtml#PC1) and ran it.

```
Listing 7-1
Find the best route via brute force
```

He found out that the shortest route is NYC → Chicago → San Jose → LA → San Diego → Phoenix → San Antonio → Houston → Dallas → Philadelphia → NYC, with a total distance of 5888 miles.![Screenshot of a Python script execution showing the result of a brute force solution for the traveling salesman problem. The total distance calculated is 5888.749659325295\. The visit sequence is NYC, Chicago, San Jose, LA, San Diego, Phoenix, San Antonio, Houston, Dallas, Philadelphia, and back to NYC.](images/653035_1_En_7_Chapter/653035_1_En_7_Figb_HTML.gif)

A total distance of ~6000 miles and an average of ~600 miles between the two cities. Not bad. This is a brute force approach, and we asked our computer to do over 300,000 calculations before landing at the optimal solution. What if we have a large number of cities, say, 20, 50, or even 100? How many possible routes to compute? Well, 10 cities have 9! possible outcomes, then 20 cities have 19! = 121645100408832000, 50 cities have 49! = 608281864034267560872252163321295376887552831379210240000000000, and 100 cities have 99! = 933262154439441526816992388562667004907159682643816214685929638952175999932299156089414639761565182862536979208272237582511852109168640000000000000000000000. That is an astronomical number with 156 digits! If we assume our computer can do a million calculations per second (a very fast computer indeed), it will take 3857, 1.93 × 10^(49), and 2.96 × 10^(142) years, respectively, to complete the job.

We now explore a more efficient way to get an optimal solution or the best one we can. We start by guessing a solution. For example, apart from the starting city, for the rest of the cities, we can get a random sequence of order such as NYC → LA → Philly → San Jose → San Diego → Chicago → Houston → San Antonio → Phoenix → Dallas → NYC. For this route, we can calculate the total distance by using the `calculate_total_distance` function in Listing [7-1](#653035_1_En_7_Chapter.xhtml#PC1).

Here is the proposal to attack the problem:

1.  Let us start with a random sequence of ten cities, with the starting city fixed.

2.  Calculate its total distance.

3.  We swap the order of two cities randomly in the sequence (starting city is not for swap), and calculate the new total distance.

4.  If the new total distance is less than the previous value. We accept the swap.

5.  If the new total distance is greater than the previous value. We do not reject it outright. We accept it with a certain probability.

6.  We will repeat the processes from (2) to (5) for the number of predefined rounds iteratively.

7.  We are happy with the final sequence, though not necessarily the optimal one, but it should be close.

In Step (4), we advocate for the swap that leads to a smaller total distance. If we keep doing that, it will become a greedy approach, and the search will likely get stuck in the local minima. An improvement to that is Step (5), where we also consider the swap that increases the total distance.

Let me elaborate a bit on “accept it with a certain probability” in Step (5). For that, we can define a probability of success as $e^{\frac{- \mathit{distance}}{T}}\text{,}$ where T is the temperature value. Here we borrow a concept from physics, i.e., given the temperature T, and the activate energy $\Delta E,\mspace{9mu}{the~term}\ e^{\frac{- \Delta E}{kT}}$ gives the probability that activation could happen. Since distance is always positive, so is the temperature; the exponential term always falls within a range of 0 to 1, which agrees with the allowed value for the probability. Also, in our case, given a fixed temperature, if the distance is large, which we do not want, the probability of success will be small. On the other hand, given a fixed distance, a lower temperature leads to a smaller probability. That is to say, the probability formula favors a smaller distance and a larger temperature.

To implement “accept it with a certain probability” programmatically, we can generate a random number between 0 and 1 using `random` library, say, *p*1\. And then for each sequence of cities after the swap, we calculate a probability based on temperature and the summed total distance, and call it *p*2\. If *p*1 < *p*2, we reject the swap; otherwise, we accept it. This way we accept the swap with a probability of *p*1.

The code implementation is shown in Listing [7-2](#653035_1_En_7_Chapter.xhtml#PC2), and the result is shown in Figure [7-2](#653035_1_En_7_Chapter.xhtml#Fig2). We see an agreement with the route from the brute force method.

![Map showing a route connecting several U.S. cities, including San Jose, LA, San Diego, Phoenix, Dallas, San Antonio, Houston, Chicago, NYC, and Philadelphia. Two paths are depicted: one in blue for Simulated Annealing and another in black for Brute Force Search. The map uses latitude and longitude coordinates.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig2_HTML.jpg)

Figure 7-2

The best route found by Simulated Annealing agrees with that from brute force search

```
Listing 7-2
Simulated annealing for the Traveling Salesman problem
```

The approach proposed is called **Simulated Annealing**. It is a term borrowed from metallurgy where a metal is strengthened through *slow* cooling that prevents metal atoms from getting trapped in a random state. In Listing [7-2](#653035_1_En_7_Chapter.xhtml#PC2), the cooling process is mimicked at line 62 using a combination of parameters of `T`[`max`], `T`[`min`], and `tau`. This is the popular exponential cooling schedule: *T* = *T*[0]*e*^(−*t*/*τ*)

where *T*[0] is the initial temperature and *τ* is the time constant. The larger *τ* is, the slower the cooling will be. It can be theoretically proven that if we cool our system slowly enough, it is guaranteed to find the ground state, though the rate of cooling required can be too low to be practical. Note that at line 9 of Listing [7-2](#653035_1_En_7_Chapter.xhtml#PC2), we used a seed of 1234 for reproducible results. If changing it to a different seed number, the result may vary.

## A Traveling Consultant: Part 2

We have just explored one way of finding the near-optimal solution for the Traveling Salesman (TSP) problem, using Simulated Annealing. An alternative way to attack the TSP problem is through the Genetic Algorithm (GA), inspired by the Darwinian Evolution Theory. Let us review several terms related to GA. The first term is chromosome. As we know, the chromosome carries the genetic information and passes it on to the next generation. In our TSP case, the chromosome is nothing but a list of unique indexes from 0 to 9 where each index corresponds to a city. The first item in the list is fixed as 0 because the start city is fixed as New York, but the order of the rest indexes is random. Below are the steps to perform a GA algorithm on TSP.

In Step 1 and 2, we will generate a population of N chromosomes. We will rank the chromosomes based on a fitness function, that is, we can calculate the total distance based on a list of indexes. After the chromosomes are ranked. We will pick up the top two as parents and move on to the next steps (Figure [7-3](#653035_1_En_7_Chapter.xhtml#Fig3)).

![The image shows a two-step process for generating and sorting a population of chromosomes. Step 1: Generate a population of chromosomes, displaying three examples labeled Chromosome 1, Chromosome 2, and Chromosome . Each chromosome is represented as a sequence of numbers within a table format. Step 2: Sort the chromosomes and identify two with the shortest total distances, selecting them as parents. The sorted chromosomes are shown for Chromosome 1 and Chromosome 2, each with a sequence of numbers in a table format. Keywords: chromosomes, population, sorting, genetic algorithm, sequence, table.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig3_HTML.jpg)

Figure 7-3

Genetic Algorithm in action: generate chromosomes and select parents

The next step is a crossover step. In this step, we randomly select an index to cross over. To produce better offspring, the genetic code between the best chromosomes will be exchanged. In our case, the indexes 5 and 6 are chosen as crossover points. Then the indexes including and after the crossover points will be first shuffled and swapped between the two chromosomes (Figure [7-4](#653035_1_En_7_Chapter.xhtml#Fig4)).

![Flow chart illustrating a genetic algorithm crossover process. The top section shows two chromosomes before crossover, with a highlighted crossover point between numbers 5 and 6\. The middle section displays the chromosomes after shuffling, with segments swapped around the crossover point. The bottom section shows the final chromosomes after crossover, with preserved original order and swapped segments. Labels include "Cross-over point," "Shuffle," "Preserve the original order," and "Swap."](images/653035_1_En_7_Chapter/653035_1_En_7_Fig4_HTML.jpg)

Figure 7-4

Genetic Algorithm in action: crossover

So far, so good, except that there is a small problem during the swap. The swapped chromosome likely carries duplicated genetic information. For example, chromosome 1 has a list of indexes of [0, 1, 2, 3, 4, 9, 5, 6, 7, 8] after shuffling. However, after swapping the right part with chromosome 2, it would become [0, 1, 2, 3, 4, 7, 1, 5, 2, 6]. Here, 1, 2 are duplicated, and 8, 9 are missing. To ensure that all ten unique indexes are present in the final chromosome. We can make a copy of the original chromosome 1 and do a linear scan and fill in the left part. Finally, we get [0, 3, 4, 8, 9, 7, 1, 5, 2, 6] for chromosome 1.

Step 4 is mutation (Figure [7-5](#653035_1_En_7_Chapter.xhtml#Fig5)). You just randomly swap two indexes within either of the chromosomes. After it, we will replace the two chromosomes of the lowest ranks in the population generated in Step 1, since both have the largest total distance and are the least wanted.

![Flow chart illustrating a mutation process in genetic algorithms. The chart shows two chromosomes before and after mutation. Before mutation, Chromosome 1 is "0 3 4 8 9 7 1 5 2 6" and Chromosome 2 is "0 3 4 1 2 9 5 6 7 8". The process involves randomly swapping two positions, highlighted with arrows and boxes. After mutation, Chromosome 1 becomes "0 1 4 8 9 7 3 5 2 6" and Chromosome 2 becomes "0 3 9 1 2 4 5 6 7 8". The text at the bottom states: "Step 5: Replace the last two chromosomes in the population with the mutated chromosomes in step 4."](images/653035_1_En_7_Chapter/653035_1_En_7_Fig5_HTML.jpg)

Figure 7-5

Genetic Algorithm in action: mutation

Similar to Simulated Annealing, we will define a desired round of iterations (i.e., generations), and repeat Steps 2–5\. The best chromosome after many generations is supposed to be the best answer.

We can see that both SA and GA include some randomness in the algorithms. In the SA case, we randomly swap indexes inside one array of city indexes (or a “chromosome”), whereas in GA, we perform a series of random operations including crossovers and mutations. Since a brute force solution is practically impossible to solve such a complex global optimization problem, this randomness will gradually guide the algorithm to get closer to the global minimum, step by step. The code of GA is in Listing [7-3](#653035_1_En_7_Chapter.xhtml#PC3), and the result is shown in Figure [7-6](#653035_1_En_7_Chapter.xhtml#Fig6).

![Map showing paths between cities in the United States, including Chicago, NYC, Philadelphia, San Jose, LA, San Diego, Phoenix, Dallas, Houston, and San Antonio. Two paths are depicted: one in green representing a genetic algorithm and another in black for a brute force search. The map uses latitude and longitude coordinates.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig6_HTML.jpg)

Figure 7-6

The best route found by the Genetic Algorithm agrees with that from the brute force search

```
Listing 7-3
Apply the Genetic Algorithm to the Travelling Salesman problem
```

## A Traveling Consultant: Part 3

In previous two Sections, we have found a route to connect all ten cities in the shortest distance. Let us do something different. Let us travel from one start city to a destination city, for example, from New York to Los Angeles. Also, not all cities are directly connected. See the map in Figure [7-7](#653035_1_En_7_Chapter.xhtml#Fig7) where numbers on the edge are the distances between two cities in miles, calculated using the Haversine formula.

![A graph plotting cities on an X-Y chart with longitude on the X-axis and latitude on the Y-axis. Cities such as San Jose, San Diego, Phoenix, Dallas, San Antonio, Houston, Chicago, NYC, and Philadelphia are marked with blue stars. Lines connect the cities, with distances labeled in miles, such as 1834 between San Jose and Chicago, 717 between Chicago and NYC, and 252 between San Antonio and Houston. The chart visualizes geographical relationships and distances between these cities.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig7_HTML.jpg)

Figure 7-7

A distance map between US cities. Numbers on edges are in miles

Based on the map, there exist many routes from NYC to LA, such as NYC → Chicago → San Jose → LA or NYC → Philadelphia → Dallas → Phoenix → LA. But how to find the shortest one?

For finding the shortest path with positive weights, one typically uses Dijkstra’s algorithm. Let us examine how it works with a simpler graph (Figure [7-8](#653035_1_En_7_Chapter.xhtml#Fig8)). The numbers on the graph are distances between places in miles, or you can think of them as the time to travel, in minutes. Either is fine. The goal is to find the shortest path from Home to Library. Below are the steps to follow.

![Diagram of a flow chart illustrating connections between four locations: Home, Market, Library, and Park. Arrows indicate direction and are labeled with numbers representing distances or weights. Home connects to Market with a weight of 6 and to Park with a weight of 2\. Market connects to Park with a weight of 1 and to Library with a weight of 3\. Park connects back to Market with a weight of 1 and to Library with a weight of 3.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig8_HTML.jpg)

Figure 7-8

A simple map for the local community

Step 1: Tabulate the distances between the start node and other nodes; initial distances are infinity.

| Start | End | Distance |
| --- | --- | --- |
| Home | Market | ∞ |
| Home | Park | ∞ |
| Home | Library | ∞ |

Step 2: Pick up the neighbors of Home, in this case, Market and Park, and update distances. There is a path to Market with a distance of 6 which is shorter than infinity, so replace infinity with 6\. Same for Park, replace infinity with 2.

| Start | End | Distance |
| --- | --- | --- |
| Home | Market | 6 |
| Home | Park | 2 |
| Home | Library | ∞ |

Step 3: Pick up Park to explore further, as it has the shortest distance among all. Park has two neighbors, Library and Market. The distance to Market will be 2 +1 = 3, which is smaller than the existing value, so replace 6 with 3\. Same for Library, let us replace infinity with 2 + 3 = 5.

| Start | End | Distance |
| --- | --- | --- |
| Home | Market | 3 |
| Home | Park | 2 |
| Home | Library | 5 |

Step 4: Although Park has the shortest distance in the table, we have already visited it. We will choose between **unvisited** nodes, i.e., Market and Library. Since Market has a shorter distance, pick up Market for further exploration. From Market, one can go to either Park or Library. If going to Park, the total distance will be 3 + 1 = 4 > 3; if going to Library, the total distance will be 3 + 3 = 6 > 5, so we reject both updates. The table stays the same.

| Start | End | Distance |
| --- | --- | --- |
| Home | Market | 3 |
| Home | Park | 2 |
| Home | Library | 5 |

Step 5: Since Library has no outgoing paths, we do nothing about it and we have visited all nodes. The table tells the shortest distance from Home to all other places (Dijkstra’s algorithm is a single-source shortest path algorithm). In particular, from Home to Library, the best route is Home → Park → Library with a total distance of 5 miles.

Dijkstra’s algorithm shares similarity with Breadth-First Search (BFS, which we will discuss in detail in Chapter [8](#653035_1_En_8_Chapter.xhtml)) in that it searches by looking at the neighbors, layer by layer. However, a BFS would recommend either Home → Park → Library or Home → Market → Library as the optimal path, as both only traverse two segments. If the distances between nodes are the same, then the shortest path problem can be solved by BFS.

A pure greedy search will yield a path of Home → Park → Market → Library as it picks up the node each time with the shortest distance locally. But the result of that path is 6, larger than the best value of 5\. A Greedy Algorithm believes in the short-term incentive too much and often leads to a suboptimal result. In our Simulated Annealing example, we do not reject a swap with increasing total distance right away, but consider retaining it with a certain probability. By doing so, we make it possible to find a (near) optimal solution.

Dijkstra’s algorithm reminds us of Dynamic Programming in that it records the best route so far leading to the current node. For the next move, we will pick up the segment with the shortest distance – we are greedy here for this one move. In our example, we do not want to go to previous nodes during the search. Because, if removing this constraint, the search will bounce between Park and Market infinitely as there is a two-way path between them. By keeping track of the visited nodes, Dijkstra’s algorithm is immune to cycles in the graph.

Dijkstra’s algorithm does have a couple of limitations. First, it cannot handle the cases where the weights are negative, for which the Bellman–Ford algorithm can be used. Second, if the Library is to the east of Home, and the search map includes many nodes to the west of Home, as a human, we won’t consider any places west of Home, but the algorithm will check all nodes, layer by layer. A better approach in this case would be using an A* algorithm that has heuristics incorporated.

The code for solving the current problem is displayed in Listing [7-4](#653035_1_En_7_Chapter.xhtml#PC4).

```
Listing 7-4
Apply Dijkstra’s algorithm to find the shortest path between US cities
```

Up to line 15 in Listing [7-4](#653035_1_En_7_Chapter.xhtml#PC4), we have prepared a list of inter-city distances using the Haversine formula, and then we move on to the graph part. Here we built a graph as an adjacency list (lines 17–20). Inside the `graph`, the key is the name of the city, whereas the value is its neighbors with a tuple value of (city, distance).

![A Python dictionary output is displayed, showing a graph structure with cities as keys and tuples of connected cities with weights as values. For example, 'NYC' connects to 'Chicago' with a weight of 717 and 'Philadelphia' with 77\. Other cities include 'San Jose', 'Phoenix', 'Dallas', 'San Antonio', 'Houston', 'LA', and 'San Diego', each with their respective connections and weights. The data is structured using `defaultdict(list)`.](images/653035_1_En_7_Chapter/653035_1_En_7_Figk_HTML.png)

The meat of the algorithm is from lines 23–41\. At line 23, we use a dictionary `visited` to keep track of visited nodes. Initially all nodes are not visited. At line 24, we keep track of optimal distances with initial values set as infinity in a dictionary `distances`. A `parent` dictionary is created at lines 25–26 to help retrieve the final optimal path. We use a min heap data structure because at each node, we will select the neighbor with the minimum total distance. From lines 30–41, if the heap is not empty, we pop a node from the heap (line 31), save its distance, and set the visited status to `True`. Then we loop over its neighbors. If the neighbor is not visited and the updated distance is smaller than the existing one (remember the default value is infinity), we update the distance, save the parent–child relation, and push the pair of updated distance and the neighboring city as a tuple to the heap.

From lines 43–53, we retrieve the path by leveraging the `parent` dictionary. Looking at the printed results below (the metadata printed out are from `distances`, `visited`, and `parent` dictionaries, respectively). The `distances` dictionary stores the shortest distances between NYC and other cities. The `visited` dictionary indicates that all nodes have been visited. After that comes the `parent` dictionary, which records the parent–child relationship. Finally, based on the `parent` dictionary, the shortest path between NYC and LA is retrieved.

![Screenshot of a Python script output for Dijkstra's shortest path algorithm. The first dictionary shows distances from 'NYC' to various cities: 'LA', 'Chicago', 'Houston', 'Phoenix', 'Philadelphia', 'San Antonio', 'San Diego', 'Dallas', and 'San Jose'. The second dictionary indicates visited cities, all marked as 'True'. The third dictionary represents the shortest path predecessors for each city. The final list shows the shortest path from 'NYC' to 'LA' via 'Chicago' and 'Phoenix'.](images/653035_1_En_7_Chapter/653035_1_En_7_Figl_HTML.png)

As shown in red in Figure [7-9](#653035_1_En_7_Chapter.xhtml#Fig9), the shortest path is NYC → Chicago → Phoenix → LA with a total distance of 2527 miles!

![Map showing a network of cities in the United States connected by lines representing distances in miles. Cities include San Jose, San Diego, Los Angeles, Phoenix, Dallas, San Antonio, Houston, Chicago, New York City, and Philadelphia. A red line highlights the shortest path between Chicago, Phoenix, and New York City. Distances between cities are labeled along the connecting lines. The map uses latitude and longitude coordinates.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig9_HTML.jpg)

Figure 7-9

The shortest path (red) from NYC to LA

## Build a Warehouse

The author’s mind flies to many years later when his company has established excellent working relationships with all the clients in these ten major US cities. He asks himself: If we were to design a warehouse and want it to be closest to every city, where shall we build it? The distance between the warehouse location and the city can be readily calculated using the Haversine formula, given the latitude/longitude. The goal is to minimize this objective function: $\sum\limits_{i = 1}^{10}d\left( {W,C_{i}} \right)$ where W and C are coordinates of the warehouse and cities, respectively. The Haversine formula is great, but it involves trigonometric calculations. Let us simplify things a bit, and assume we are on an x-y plane and the latitude/longitude of the cities are just x, y coordinates. Under these settings, the distance in this case will be the Euclidean distance.

Our target function then becomes $\sum\limits_{i = 1}^{10}\sqrt{\left( {W_{x} - C_{x}^{i}} \right)^{2} + \left( {W_{y} - C_{y}^{i}} \right)^{2}}$. But how do we optimize this to get W?

There are certainly many ways of doing this, but let us try with an algorithm called Gradient Descent, which is widely used in machine learning optimization such as artificial neural networks.

The Gradient Descent consists of several steps.

1.  We calculate the partial derivative of the target function with respect to each variable.

2.  For each variable, we define a learning rate (nothing but a small number such as 0.001) and an initial guessed value.

3.  Since it is an iterative process, we will need a total number of rounds for iteration.

4.  For each round of iteration, we update the value for each variable, independently, by subtracting it from the step size value, which is the product of the learning rate and its evaluated partial derivative.

5.  The algorithm stops when either the predefined number of rounds is exhausted or any of the current step sizes is less than the predefined value.

6.  We trust the final variable values are optimized.

For the optimization, we can imagine a multidimensional parameter space. For the current problem, it will be a three-dimensional one with x, y being the coordinates of the warehouse and z being the total summed distances between cities and the warehouse. The partial derivative is nothing but the direction along which the search goes, and the step size tells how big a stride it should take downward, since we subtract it from the original value. The step size should be chosen carefully. If it is too large, it will overshoot the global minimum and bounce around in the parameter space. If it is too small, it will take a long time to converge.

We can work out the partial derivatives for the target function using a bit of calculus; they are $\sum\limits_{i = 1}^{10}\frac{W_{x} - C_{x}^{i}}{\sqrt{\left( {W_{x} - C_{x}^{i}} \right)^{2} + \left( {W_{y} - C_{y}^{i}} \right)^{2}}}$

and $\sum\limits_{i = 1}^{10}\frac{W_{y} - C_{y}^{i}}{\sqrt{\left( {W_{x} - C_{x}^{i}} \right)^{2} + \left( {W_{y} - C_{y}^{i}} \right)^{2}}}$

As the initial guess for warehouse location, we can use the mean coordinates of ten cities. See code in Listing [7-5](#653035_1_En_7_Chapter.xhtml#PC5).

```
Listing 7-5
Find the location of a warehouse with Gradient Descent
```

![Screenshot of a Python script output showing calculations related to city locations. The script, "Listing_7_5_closest_to_ten_cities_location.py," displays a series of numerical results with arrows pointing to scientific notation values. The final line states, "The shortest distance to ten biggest cities in US is 8691.69 miles."](images/653035_1_En_7_Chapter/653035_1_En_7_Figp_HTML.png)

After running the program, the warehouse location has a longitude and latitude of (-97.82, 32.65); see Figure [7-10](#653035_1_En_7_Chapter.xhtml#Fig10). And based on Google Maps, we can see it is located southwest of Dallas. The exact location is near a country road in Parker County, Texas (Figure [7-11](#653035_1_En_7_Chapter.xhtml#Fig11)).

![Map showing an unnamed road in Parker County, Texas, USA. The map highlights nearby locations such as Millsap, Brock, and Tin Top. A pop-up displays the coordinates: Latitude 32.655373, Longitude -97.820974\. On the left, input fields show the address, GPS coordinates, and options for decimal degrees and degrees, minutes, seconds. Buttons for "Get GPS Coordinates," "Get Altitude," and "Get Address" are visible.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig11_HTML.jpg)

Figure 7-11

The exact location of the warehouse based on Google Maps

![Map showing major U.S. cities connected to Dallas with yellow lines. Cities include San Jose, LA, San Diego, Phoenix, San Antonio, Houston, Chicago, NYC, and Philadelphia. Blue stars mark city locations, with Dallas highlighted by a yellow circle. Axes labeled with latitude and longitude.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig10_HTML.jpg)

Figure 7-10

The location of the warehouse is highlighted in a yellow dot

## Group the Cities

Let us look at the cities one more time. This time, let us group them together based on the distances. If we group ten cities into three groups, which cities should be included in each group? Well, it seems NYC, Chicago, and Philadelphia could form a group. Dallas, Houston, and San Antonio can be grouped together. And the rest cities fall into the third group.

It becomes less clear how to group cities into two or four groups. Maybe we should let the computer draw boundary lines. We can use the popular unsupervised learning algorithm K-means Clustering here.

The way K-means works is summarized as below:

1.  It is an iterative algorithm; let us define the number of rounds as N.

2.  We need to know how many clusters we want to group the data into, e.g., K.

3.  We randomly pick up K points from all data points as an initial guess for the centroids.

4.  In each round of iteration, we
    1.  Divide points into K groups based on distances to K centroids.

    2.  Calculate the new centroids as the mean of K groups.

5.  We stop the algorithm when
    1.  The predefined number of rounds N is reached.

    2.  The total within-cluster sum of squared (WCSS) distances does not change much, say less than an epsilon value of 10^(-8).

In Step 5, we mentioned the within-cluster sum of squares (WCSS) distances. For each cluster, we know the centroid and data points within the cluster. We can calculate the summed distances between the centroid and data points. We then sum up across the clusters to get one final value. The WCSS value will be used as a metric to evaluate the clustering. We can also use this parameter to decide K if it is not specified beforehand. In such a case, we create a plot of K as a function of WCSS where we should expect a steady decrease with K. In extreme cases, if we only have one cluster, this error term is the largest. On the other hand, if K equals the number of datapoints, we will have zero error. An optimal number of K resides between 1 and the total number of points. We can find the reflection point, a.k.a. “elbow,” and choose that as our best-guessed K. This method is called “elbow method.” See Listing [7-6](#653035_1_En_7_Chapter.xhtml#PC6) for code implementation of K-means Clustering.

```
Listing 7-6
Cluster the cities using K-means Clustering
```

The final clustering results are sensitive to the initial choices of the centroids. In our program, we pick up city coordinates randomly as initial guesses. To find the optimal results, we can run the program several times and keep track of the WCSS – the clustering that yields the smallest WCSS will be the optimal clustering.

The best K-means Clustering for K=2 and 3 (Figure [7-12](#653035_1_En_7_Chapter.xhtml#Fig12)) has a WCSS of 79.12 and 36.95, respectively. The K=3 grouping aligns with our intuition.

![Two X-Y charts display the clustering of ten major US cities based on latitude and longitude. The left chart shows clustering with =2, dividing cities into two groups: one including San Jose, LA, Phoenix, and San Diego, and another with Chicago, NYC, Philadelphia, Dallas, Houston, and San Antonio. The right chart shows clustering with =3, forming three groups: San Jose, LA, Phoenix, and San Diego; Chicago, NYC, and Philadelphia; and Dallas, Houston, and San Antonio. Each cluster is represented by different colored markers and lines.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig12_HTML.jpg)

Figure 7-12

Cluster the cities into two and three groups, respectively

Let us see if we can find an optimal number of clusters. In Figure [7-13](#653035_1_En_7_Chapter.xhtml#Fig13), WCSS is plotted as a function of the number of clusters K. The reduction in WCSS is dramatic for K up to 4 (from ~152.79 to ~20.73). There is a further reduction in WCSS beyond K=4, though the rate of the decrease is significantly reduced (from ~20.73 to 0). We can argue based on the “elbow method” that the optimum cluster is 4.

![Line chart titled "Find Optimum Number of Clusters using Elbow Method." The x-axis represents the "Number of Clusters" ranging from 1 to 10, and the y-axis shows the "Total Within Cluster Sum of Squares" ranging from 0 to 160\. The plot displays a downward curve, indicating a significant drop in the sum of squares as the number of clusters increases, with a noticeable bend or "elbow" around 3 to 4 clusters, suggesting the optimal number of clusters.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig13_HTML.jpg)

Figure 7-13

The elbow method to find the optimal number of clusters

The result in Figure [7-14](#653035_1_En_7_Chapter.xhtml#Fig14) groups the cities into four distinct groups with a WCSS of ~20.64\. Compared with the K=3 case in Figure [7-12](#653035_1_En_7_Chapter.xhtml#Fig12), Chicago becomes the single point cluster, whereas the other three clusters remain the same.

![Scatter plot titled "Clustering of Ten Major US Cities; = 4" showing cities based on latitude and longitude. Cities include San Jose, LA, San Diego, Phoenix, Dallas, San Antonio, Houston, Chicago, NYC, and Philadelphia. Different colors and shapes represent clusters. Latitude is on the y-axis, and longitude is on the x-axis.](images/653035_1_En_7_Chapter/653035_1_En_7_Fig14_HTML.jpg)

Figure 7-14

Group cities into four groups

After doing the previous exercises, we realize the limitations of K-means. First, the clustering results are heavily influenced by the initial choices of the centroids. In addition, K-means approximates the data points as spherical clusters – it fails at non-convex clusters, for example, clusters of two concentric rings. Finally, the number of optimal clusters is a hyperparameter. The algorithm cannot determine it automatically (though in practice, the elbow method may help to a certain degree). Nonetheless, K-means is a simple and intuitive algorithm that is often the first tool to try for many clustering problems.

## Application

The algorithms introduced in the Chapter are foundational to a variety of real-world applications. Both Simulated Annealing and Genetic Algorithm are optimization techniques that are widely used in many applications such as solving combinatorial optimization problems, hyperparameter tuning in machine learning, robotics and path planning, and financial portfolio optimization. Dijkstra’s algorithm is the bedrock of routing and navigation systems, packet routing in computer networks, and logistics and supply chain management. Gradient Descent is one of the most important optimization techniques that is widely used in machine learning model training. For example, Stochastic Gradient Descent, its variant, is commonly used to update weights in deep neural networks by calculating gradients through backpropagation (a process of computing the derivative of the loss function with respect to each weight in the network). K-means Clustering finds applications in customer segmentation in marketing, anomaly detection, and object detection in computer vision.

As an example, let us see how we can apply Simulated Annealing to solve a Sudoku puzzle. The Sudoku we are going to solve is shown below where “x” represents a missing number from 1 to 9.

```
-------------------------
| 7 3 x | x x x | 8 4 x |
| 1 5 x | x x 7 | 2 x x |
| x x 8 | x 1 x | 3 x 5 |
-------------------------
| x 9 6 | x 5 x | x 8 3 |
| x x x | 6 x 3 | x x x |
| 5 4 x | x 2 x | 7 6 x |
-------------------------
| 3 x 2 | x 4 x | 6 x x |
| x x 7 | 2 x x | x 3 4 |
| x 1 5 | x x x | x 2 8 |
-------------------------
```

Sudoku contains nine 3×3 square blocks, and each of the blocks must contain all numbers 1 to 9 within its square. Additionally, each number can only appear *once* in a row or column of the 9×9 square.

The Sudoku can be solved using Backtracking which we will discuss in detail in Chapter [8](#653035_1_En_8_Chapter.xhtml). Here, we will try to solve it using Simulated Annealing. Our approach is this:

1.  For each 3×3 square block, we first figure out what missing numbers are and use them to replace “x” randomly. For example, for the first 3×3 block, only 2, 4, 6, 9 are missing, and we fill in “x” with them randomly.

2.  We record the cost by counting duplicated numbers in each row and column of the 9×9 square.

3.  We swap the allowed numbers in each 3×3 block randomly. If the swap reduces the cost, we accept it; if not, we accept it with a certain probability.

4.  A solution of Sudoku is found when the error is zero.

The complete code is listed in Listing [7-7](#653035_1_En_7_Chapter.xhtml#PC8). First, we use a seed of 1234 (line 4) to guarantee a reproducible result. Next, we store the board in a dictionary (lines 57–59) where the key is the (x, y) coordinate pair and the value is either the number in string format or “x”, i.e., the missing number. A convenient `print_board` function is created to beautifully print the board to the console, see the puzzle above. The indexes and values of missing numbers are stored in a dictionary `missing_numbers_dict` which gets updated in the subsequent iterations. As a first attempt, Simulated Annealing would fill in the numbers from `missing_numbers_dict` to complete the puzzle (lines 29–45), which would certainly yield an incorrect solution. At lines 17–27, we quantify the cost as the summation of duplicated numbers at each row and each column of the 9×9 block; see `calculate_total_cost()`. In the steps that followed, we just keep randomly swapping two numbers in a 3×3 block (lines 47–54), until the total costs are reduced to 0. The main code for running the Simulated Annealing is from lines 64–89.

```
Listing 7-7
Solve a Sudoku puzzle with Simulated Annealing
```

Although it is not a “clever” approach that finds the solution by randomly swapping numbers, the Simulated Annealing does find the correct solution after ~100,000 iterations. It is worth mentioning that the current program can be further improved by, for example, defining a more sophisticated cost function.

![Python console output showing the execution of a Sudoku-solving script. The output displays a completed Sudoku grid divided into three sections by horizontal lines. Each section contains three rows of numbers, with each row having nine numbers separated by vertical lines. The numbers range from 1 to 9, filling the grid completely. The command used is "run Listing_7_7_application_solving_sudoku.py".](images/653035_1_En_7_Chapter/653035_1_En_7_Figv_HTML.png)

## Summary

In the chapter, we learned five important algorithms based on the story of the ten most populous cities in the United States.

*   The Simulated Annealing (SA) is a probabilistic optimization technique inspired by the process of annealing in metallurgy where controlled cooling of a metal leads to a state of low energy and optimal molecular arrangement. It balances the exploration and exploitation – it accepts a move that reduces the overall cost and conditionally accepts a move that increases the cost without rejecting it outright. It is this balance that makes SA escape local minima and freely explore the solution space and discover a better global solution.

*   Genetic Algorithm (GA) borrows the idea of evolution and natural selection. It creates a population of chromosomes, picks up the best of them, and applies crossovers and mutations to them to produce the offsprings which replaces the worst chromosomes in the original population. It is through this iterative process (evolution) that we can find the best chromosome (the desired outcome). Both SA and GA seek better configuration/result through random perturbations to the current state iteratively.

*   Dijkstra’s algorithm finds the shortest path between two arbitrary nodes in a *non-negatively* weighted graph. For a graph with negative weights, we can instead use the Bellman–Ford algorithm to find the shortest path between nodes. Dijkstra’s algorithm selects the node with the minimum distance from the source at each step and makes a local optimal choice by selecting the closest node and updating the distances to the neighboring nodes. It can be regarded as a Greedy Algorithm.

*   The Gradient Descent algorithm is a powerful optimization technique that helps find the global (near) optimal solution in a convex function. The parameters get updated by a step size at each iteration, which is the product of the partial derivative and the learning rate. The iteration stops when either the step size is too small or the predefined number of iterations is reached.

*   The K-means Clustering algorithm is a popular unsupervised learning algorithm. It works by iteratively updating the centroids of K groups. If the number of groups K is not predefined, we can use an “elbow” method to find the best value for K.

# 8. Chess

Chess is a board game that has gained popularity around the globe. It is estimated that more than half a billion adults play it regularly. It has also become the trend that the highest title in professional chess, the Grand Master, is clinched by teenagers at an ever-decreasing age. The Indian wonderkid, Gukesh Dommaraju, stunned the world by beating defending champion Ding Liren in Singapore on December 12, 2024, with a score of 7^(1/2) vs. 6^(1/2), making him the youngest ever Chess World Champion at the age of 18!

In this chapter, we will review a few fun chess-inspired problems. We kick it off by introducing the binary tree and N-ary tree and their traversals, which serve as the foundation for solving the problems in the subsequent sections. We then review Knight’s Tour, Knight’s Jump, and N-queen problems where we will learn Depth-First Search, Breadth-First Search, and Backtracking algorithms. We move on to learn and implement the Monte Carlo Tree Search, which is the key component behind the AI agent, AlphaGo, that defeated the World Champion of Go. We wrap things up by discussing the real-life applications of the algorithms in this chapter.

## Binary Tree and Its Traversals

In the “Application” section of Chapter [1](#653035_1_En_1_Chapter.xhtml), we have briefly introduced the binary tree and its pre-order, in-order, and post-order traversals using *recursion*. In this section, we will deep dive into more useful traversals using an *iterative* method with the help of a stack and queue data structure. Recall the tree discussed in Chapter [1](#653035_1_En_1_Chapter.xhtml) as shown in Figure [8-1](#653035_1_En_8_Chapter.xhtml#Fig1). We can also view the tree from left to right; thus, we can see nodes are at different levels. For example, the root node is at level 1, nodes 2 and 3 are at level 2, and the rest are at level 3.

![Diagram of a hierarchical tree structure with three levels. At level 1, a single node labeled "1" branches into two nodes at level 2, labeled "2" and "3." Node "2" further branches into nodes "4" and "5" at level 3, while node "3" branches into nodes "6" and "7." Each node is connected by lines, illustrating a parent-child relationship.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig1_HTML.jpg)

Figure 8-1

An illustration of a binary tree with various levels

There are various ways to traverse the tree. The two most common traversals leverage Depth-First Search (DFS) and Breadth-First Search (BFS). For DFS, as the name suggests, starting from the root node, it goes down its left branch repeatedly until it hits the bottom and then returns upward. In the example, the order of visits is 1 → 2 → 4 → 5 → 3 → 6 → 7\. It explores in the order of root → left subtree → right subtree. In contrast, for BFS, it explores the nodes level by level. Thus, the order of visits is 1 → 2 → 3 → 4 → 5 → 6 → 7\. BFS is often used to find the shortest path from one node to the other nodes, supposing that the segment between both nodes is of equal distance. In other words, BFS finds the minimum number of segments between two nodes.

To implement the traversals, we will use a stack for DFS and a queue for BFS. Recall that the stack is First In Last Out (FILO), whereas a queue is First In First Out (FIFO). In Python, we can use `list` to implement a stack and `deque` from the `collections` module for a queue. For both BFS and DFS, we first put the root node in the queue/stack. For the queue, we pop out the node from the front of it, whereas for a stack, we eject an element from the end. Another difference is that while in BFS, we push the left child and right child (if they exist) to the queue; in DFS, we will need to push the *right child first*, followed by the left child. In such way, the left child will be popped out first. The code implementation of DFS and BFS of a binary tree is in Listing [8-1](#653035_1_En_8_Chapter.xhtml#PC1).

```
Listing 8-1
DFS and BFS of a binary tree
```

For tree traversals using DFS and BFS, since we visit each node once, it is linear for both time and space complexity.

In the BFS case, we can also do a level-order traversal, i.e., by grouping the elements level by level. Instead of getting an array of [1, 2, 3, 4, 5, 6, 7], we shall expect [[1], [2, 3], [4, 5, 6, 7]]. The change to the previous code `breadth_first_search_traversal` in Listing [8-1](#653035_1_En_8_Chapter.xhtml#PC1) is minimal. At each level, we will need to empty out the entire queue to retrieve values; see Listing [8-2](#653035_1_En_8_Chapter.xhtml#PC2).

```
Listing 8-2
Level-order traversal of a binary tree
```

Another task we often encounter is to find all paths from the root to the leaf. In Figure [8-2](#653035_1_En_8_Chapter.xhtml#Fig2), we have four such paths, i.e., 1 → 2 → 4, 1 → 2 → 5, 1 → 3 → 6, and 1 → 3 → 7\. We will store them in a list [[1, 2, 4], [1, 2, 5], [1, 3, 6], [1, 3, 7]]. For that, we can still use the stack data structure. But instead of storing only the integer value in a tree node, we store also an additional piece of information, i.e., the root-to-leaf path. See Figure [8-2](#653035_1_En_8_Chapter.xhtml#Fig2) for the evolution of the stack until we get all four paths in correct order and implementation of code in Listing [8-3](#653035_1_En_8_Chapter.xhtml#PC3).

![A binary tree diagram with nodes labeled 1 through 7, arranged in three levels. The root node is 1, branching into nodes 2 and 3\. Node 2 further branches into nodes 4 and 5, while node 3 branches into nodes 6 and 7\. To the right, a series of lists and transformations are shown, representing different paths and sequences derived from the tree structure. The sequences include transformations like [3, [1,3]] rightarrow [1,2,4] and [7, [1,3,7]] rightarrow [1,3,6].](images/653035_1_En_8_Chapter/653035_1_En_8_Fig2_HTML.jpg)

Figure 8-2

Find all root-to-leaf paths using a stack

```
Listing 8-3
Code to find all root-to-leaf paths in a binary tree
```

## N-ary Tree and Its Traversals

The N-ary tree is a more generic form of tree (Figure [8-3](#653035_1_En_8_Chapter.xhtml#Fig3)). In contrast to a binary tree that only allows up to two children for each node, an N-ary tree allows any number of child nodes. The concepts of root, leaf, and level from binary trees also apply here.

![Diagram of a hierarchical tree structure with three levels. The root node is labeled "0" and connects to three nodes: "1," "2," and "3" at Level 1\. Each of these nodes branches into three leaf nodes at Level 2\. Node "1" connects to leaves "4," "5," and "6." Node "2" connects to leaves "7," "8," and "9." Node "3" connects to leaves "10," "11," and "12." Each leaf node is labeled "leaf." The levels are indicated on the right side of the diagram.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig3_HTML.jpg)

Figure 8-3

An illustration of an N-ary tree

In Listing [8-4](#653035_1_En_8_Chapter.xhtml#PC4), compared with the programmatic implementation of a binary tree, instead of the left and right child, we now initialize a `children` attribute in the `__init__` constructor. It uses a Python `list` to store any number of child nodes. Additionally, an `add_child` method is created to append any child node to the list. The tree we see above can be constructed using code from lines 10–34.

```
Listing 8-4
The class definition of a tree node for an N-ray tree
```

Let us do the traversals of an N-ary tree. The visiting order of nodes for Depth-First Search (DFS) is 0 → 1 → 4 → 5 → 6 → 2 → 7 → 8 → 9 → 3 → 10 → 11 →12\. And for Breadth-First Search (BFS), the order of the sequence becomes 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12\. In Listing [8-5](#653035_1_En_8_Chapter.xhtml#PC5), the code implementation of DFS and BFS traversals of an N-ary tree only requires slight modifications to those of a binary tree (Listing [8-1](#653035_1_En_8_Chapter.xhtml#PC1)). We still use stack and queue data structures, respectively, for DFS and BFS, but at lines 10 and 20, we loop through all children of a node.

```
Listing 8-5
DFS and BFS of an N-ary tree
```

In terms of the level order traversal for an N-ray tree, we shall expect [[0], [1, 2, 3], [4, 5, 6, 7, 8, 9, 10, 11, 12]]. And the code implementation in Listing [8-6](#653035_1_En_8_Chapter.xhtml#PC6) is very similar to level-order traversal in the binary tree case (Listing [8-2](#653035_1_En_8_Chapter.xhtml#PC2)). The only change is at lines 11–12\. Instead of discussing the left and/or right child, here in the N-ary tree, we only have the `children` attribute.

```
Listing 8-6
Level-order traversal of an N-ary tree
```

Finally, let us implement the root-to-leaf path in Listing [8-7](#653035_1_En_8_Chapter.xhtml#PC7). We would expect [[0, 1, 4], [0, 1, 5], [0, 1, 6], [0, 2, 7], [0, 2, 8], [0, 2, 9], [0, 3, 10], [0, 3, 11], [0, 3, 12]] for current N-ary tree.

```
Listing 8-7
Find root-to-leaf paths in an N-ary tree
```

## Knight’s Tour

The famous Knight’s Tour problem asks that, starting from an arbitrary position of the chessboard, find the path of a knight such that it traverses every square of the board exactly only once. In chess, a knight moves in an “L” shape, that is, moves one square ahead, followed by a diagonal move. It is the only piece that can jump over other pieces. Before working on the standard 8×8 board, let us just try with a smaller board, say 3×3\. For convenience, we can assign the Cartesian coordinates to each square where the bottom left square sits at (0, 0). In Figure [8-4](#653035_1_En_8_Chapter.xhtml#Fig4), starting from (0, 0), we can either go to (1, 2) or (2, 1). Suppose at a first attempt, we pick up (1, 2), the next available square is (2, 0). When at (2, 0), since we cannot go back to (1, 2) as it has been visited, we go to (0, 1) instead. Moving on and the next sequential steps are (2, 2), (1, 0), (0, 2), and (2, 1). In sum, the full path is (0, 0) → (1, 2) → (2, 0) → (0, 1) → (2, 2) → (1, 0) → (0, 2) → (2, 1).

![A grid diagram with coordinates labeled from (0,0) to (2,2). The grid is divided into nine sections, each marked with its respective coordinate. Green arrows connect various coordinates, indicating possible paths or transitions. The coordinate (0,0) is highlighted in blue. The x and y axes are labeled, with x increasing horizontally and y increasing vertically.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig4_HTML.jpg)

Figure 8-4

Jump the knight in a 3×3 board and start from position (0, 0) to (1, 2)

In this case, the knight does not jump to all squares on the board as the middle square is not reachable from (0, 0).

As discussed above, starting from (0, 0), we have two possible next moves, i.e., (1, 2) and (2, 1). We just demonstrated that picking up (1, 2) failed to complete the tour. Let us now try (2, 1); see Figure [8-5](#653035_1_En_8_Chapter.xhtml#Fig5). The path is (0, 0) → (2, 1) → (0, 2) → (1, 0) → (2, 2) → (0, 1) → (2, 0) → (1, 2). Again, the center square (1, 1) is not reachable.

![A grid diagram with coordinates labeled from (0,0) to (2,2) on a pink background. The x-axis and y-axis are marked, with (0,0) highlighted in blue. Green arrows connect various coordinates, illustrating possible paths or transitions between points.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig5_HTML.jpg)

Figure 8-5

Jump the knight in a 3×3 board and start from position (0, 0) to (2, 1)

In such cases, a complete tour is not possible for a 3×3 board starting at (0, 0). In fact, it is not possible for a board of 3×3 or 4×4 size, regardless of the starting position. Also, exploring alternatively at (2, 1) demonstrates the idea of “*backtrack*,” that is, if one path does not work, return to the previous checkpoint, build another path, and see if the new path works. This will become clearer if we construct a search tree for it as shown in Figure [8-6](#653035_1_En_8_Chapter.xhtml#Fig6).

![Flow chart depicting a hierarchical structure with nodes labeled by coordinates. The top node is labeled "0,0" and branches into two nodes: "1,2" and "2,1". Each subsequent level contains nodes connected vertically, with labels such as "2,0", "0,1", "2,2", "1,0", "0,2", and "1,2". Levels are marked from 1 to 8 on the right side, indicating the depth of each node in the hierarchy.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig6_HTML.jpg)

Figure 8-6

A search tree for the knight jumping on a 3×3 board. Starting from (0, 0), the knight has two options: either go to (1, 2) or (2, 1)

For a 3×3 board, the search tree starting from (0, 0) is a binary tree. However, for a bigger board and multiple starting points, this will turn into a huge N-ary tree. We can let each node store the positional information and mark every layer by the corresponding level number.

To solve the Knight’s Tour problem, we can construct a search tree first. We can then traverse the tree using the Depth-First Search (DFS) algorithm until we find the target root-to-leaf path. We can stop it when the search hits the leaf node whose level number is equal to the number of the squares the knight needs to jump, including the initial square. In our case of a 3×3 board, the search shall stop at level 9.

As shown in Figure [8-6](#653035_1_En_8_Chapter.xhtml#Fig6), during the initial search, we arrived at node (2, 1) at level 8, which is one level short of the target level. We then backtracked to the node (2, 1) at level 2 and continued the search. This time, the search explored the right subtree and stopped at (1, 2). Again, it could not reach level 9. Since we have traversed the entire tree, we failed to find a solution.

A couple of things to note. One is when constructing the tree, we do want to avoid nodes that have already been visited. For example, from (0, 0) → (1, 2) → (2, 0), at position (2, 0), it can jump to either (0, 1) or (1, 2). Since (1, 2) is already in the path, we skip it. In the code, we can designate a `visited` variable to keep track of the positions traversed and avoid repetition. Additionally, at the time of backtracking, we need to update the `visited` variable for the new path. In our example, after searching the left subtree, the `visited` variable stores the values of (0, 0), (1, 2), (2, 0), (0, 1), (2, 2), (1, 0), (0, 2), (2, 1). However, after backtracking to (2, 1) at level 2, the `visited` variable should be updated to store only values of (0, 0) and (2, 1). To make it easier to update `visited`, we can store one additional piece of information, i.e., the level information. After backtracking, the previous values in `visited` will be kept only when *their level numbers are less than the level of the current node*. By using the level information, we can decide when to backtrack. For example, when we hit the bottom of the left subtree, i.e., at node (2, 1, 8), and the next node in the stack is (2, 1, 2), we know it is time to backtrack, because the level 2 is less than level 8.

To implement a solution, we can use a *stack* data structure to keep track of the node that contains information of positions *x, y*, and level (Listing [8-8](#653035_1_En_8_Chapter.xhtml#PC8)). At line 3, there are eight possible next moves for the knight, but they must be within the boundary of the board (line 19). Line 10 specifies the condition for the backtracking, and lines 11–12 update the visited positions. Finally, line 20 avoids the squares that have already been visited.

```
Listing 8-8
An initial implementation of Knight’s Tour
```

![A screenshot of a Python code execution in a Jupyter Notebook. The command `run listing_3_8_knights_tour_initial.py` is executed, displaying a sequence of tuples representing coordinates. The output includes pairs like (2, 2), (1, 4), (2, 3), and continues in a similar pattern, suggesting a path or sequence, possibly related to a knight's tour problem in chess. The notebook cell is marked with `[1]:` indicating the first cell.](images/653035_1_En_8_Chapter/653035_1_En_8_Figi_HTML.gif)

Running the above code, we find the path for a 5×5 board in a fraction of a second, but it gets stuck for the standard 8×8 board. What is going on? The problem lies at line 3 of our code, where we specify the order of the equally likely moves. Our tiebreaker rule demands that the knight chooses to jump to the top left of the board first, and then top right, …, in a clockwise fashion. In Figure [8-7](#653035_1_En_8_Chapter.xhtml#Fig7), below, the knight at (2, 2) prioritizes (1, 4) over (3, 4), (4, 3), (4, 1), …, (0, 3).

![Flow chart illustrating coordinate transformations. The central node is labeled (2,2), with red arrows pointing to surrounding nodes: (0,3), (1,4), (3,4), (4,3), (4,1), (3,0), (1,0), and (0,1). Each node is paired with a transformation vector, such as (-2,+1) for (0,3) and (+1,+2) for (3,4). The chart demonstrates how the central point transforms to other coordinates.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig7_HTML.jpg)

Figure 8-7

Eight possible squares for a knight to jump to from an initial position of (2, 2)

This does sound a bit arbitrary. After all, the DFS search considered here is an exponential algorithm. For an 8×8 board, the branching factor is ~5.25, which leads to a total of ~1.3×10^(46) possible nodes to explore. This is beyond the computing capability of our laptop.

To improve the efficiency of the program, we can inject some heuristics into it. Figure [8-8](#653035_1_En_8_Chapter.xhtml#Fig8) shows the number of possible next moves for a knight landing at each square of an 8×8 board. As expected, the more central the knight is, the more possible moves there are. That is why the chess coaches often yell at the students, “Put your knight in the center!”

![A heatmap displaying a grid with values ranging from 2 to 8, represented in varying shades of pink. The x-axis is labeled from 0 to 7, and the y-axis from 0 to 7\. Darker shades indicate higher values, with the highest concentration of 8s in the center of the grid.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig8_HTML.jpg)

Figure 8-8

Possible number of next squares to jump to for the knight on a chessboard

The intuition here is that when picking up the next move from a series of equally allowed squares, prioritize the ones at the edge over those at the center. If the knight can finish exploring the edge positions first, it will be easy to complete the tour of the central area. From the central squares, it can jump to eight possible positions. On the contrary, if it starts in the middle, it would be hard for it to escape the central area to the edge and connect all the edge positions. The heuristic is called *Warnsdorff’s algorithm*, named after H. C. von Warnsdorff, who conceived and published the idea in 1823.

With all these, the improved code is shown in Listing [8-9](#653035_1_En_8_Chapter.xhtml#PC9). The search for an 8×8 board indeed ends within a fraction of a second! The code from lines 1–13 generates the possible legal moves for all 64 positions on an 8×8 board and saves the result into a dictionary. This dictionary is used at line 39 to assist in finding the most plausible next move among equally allowed positions.

The complete Knight Tour starting from (0, 0) is (0, 0), (2, 1), (0, 2), (1, 0), (3, 1), (5, 0), (7, 1), (6, 3), (7, 5), (6, 7), (4, 6), (2, 7), (0, 6), (1, 4), (2, 6), (0, 7), (1, 5), (0, 3), (1, 1), (3, 0), (5, 1), (7, 0), (6, 2), (7, 4), (6, 6), (4, 7), (3, 5), (1, 6), (0, 4), (1, 2), (2, 0), (0, 1), (1, 3), (0, 5), (1, 7), (3, 6), (5, 7), (7, 6), (6, 4), (7, 2), (6, 0), (4, 1), (2, 2), (4, 3), (5, 5), (3, 4), (4, 2), (6, 1), (4, 0), (5, 2), (7, 3), (5, 4), (3, 3), (4, 5), (2, 4), (3, 2), (5, 3), (6, 5), (7, 7), (5, 6), (3, 7), (2, 5), (4, 4), (2, 3).

```
Listing 8-9
An improved version of Knight’s Tour
```

![Screenshot of a Python script output showing the results of running "Listing_8_9_knights_tour_warnsdorff.py". The output includes a dictionary and a list. The dictionary contains tuples as keys, representing coordinates, with associated integer values. The list displays a sequence of tuples, each representing a step in the knight's tour on a chessboard, with coordinates ranging from (0, 0) to (7, 7).](images/653035_1_En_8_Chapter/653035_1_En_8_Figl_HTML.gif)

## Minimum Jumps for a Knight

The next problem we are going to explore is the minimum number of jumps for a knight from one position to another on a chessboard. Recall the standard chessboard is 8×8, and thus, we can put the board in a Cartesian coordinate system and assign an (x, y) coordinate for each position; see Figure [8-9](#653035_1_En_8_Chapter.xhtml#Fig9). We start from the bottom left (0, 0), all the way to the top right (7, 7). Also, the movement of a knight is a combination of two sub-moves: (1) move one step straight and (2) one step diagonally. For example, the knight at (0, 0) can jump to either (2, 1) or (1, 2) in one step.

![A heatmap displaying a grid of coordinates ranging from (0,0) to (7,7). The cells are shaded in varying intensities of pink, with the coordinates (0,0) and (7,7) highlighted in red. The x-axis is labeled "X" and the y-axis is labeled "Y". Arrows point to the (0,0) coordinate, emphasizing its position.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig9_HTML.jpg)

Figure 8-9

Put 64 squares of a chessboard in a Cartesian x-y system. The knight jumps in an “L”-shaped fashion

Suppose a knight wants to jump from the bottom left (0, 0) to the top right position (7, 7). Theoretically, it can jump in eight directions. For example, as a first step, it can jump to any of (2, 1), (1, 2), (1, -2), (2, -1), (-1, 2), (-2, 1), (-1, -2), (-2, -1). But obviously, the negative coordinates are out of the board and thus need to be removed, leaving us with either (2, 1) or (1, 2) as the possible next move. Here, we can use BFS to find the shortest path. We use a queue to store (0, 0) and poll it, and push (2, 1) and (1, 2) to the queue, and repeat it until we reach the destination of (7, 7).

For a generic position (x, y), the knight can jump to any of these eight positions (x+2, y+1), (x+1, y+2), (x+1, y-2), (x+2, y-1), (x-1, y+2), (x-2, y+1), (x-1, y-2), (x-2, y-1) on the condition that new positions must within the chessboard. When coding a BFS solution, instead of just storing x and y coordinates of each move, we can store a third piece of information, i.e., the number of steps/BFS levels so far. The code for the minimum number of steps for a knight travelling on a chessboard is in Listing [8-10](#653035_1_En_8_Chapter.xhtml#PC10).

```
Listing 8-10
Minimum jumps for a knight between two squares
```

![Screenshot of a Python code execution in a Jupyter Notebook. The command `run Listing_8_10_min_moves_for_knight.py` is executed, resulting in the output: `(6, [(0, 0), (1, 2), (2, 4), (3, 6), (5, 7), (6, 5), (7, 7)])`. This output likely represents a sequence of moves for a knight in a chess problem, starting from position (0, 0) and ending at (7, 7) in six moves.](images/653035_1_En_8_Chapter/653035_1_En_8_Fign_HTML.gif)

In Listing [8-10](#653035_1_En_8_Chapter.xhtml#PC10), we define a DIRECTIONS variable at line 2 that specifies eight possible moves from the knight. The order of the moves does not affect the minimum number of steps, e.g., it needs six steps to go from (0, 0) to (7, 7). However, the shortest path depends on the order of directions. For example, if changing the order to [(1, -2), (2, -1), (-1, -2), (-2, -1), (1, 2), (2, 1), (-1, 2), (-2, 1)], we shall have a different path from (0, 0) to (7, 7). See the green and red paths in Figure [8-10](#653035_1_En_8_Chapter.xhtml#Fig10).

![A grid-based heatmap with coordinates labeled in each cell, ranging from (0,0) to (7,7). Two paths are highlighted: a red path starting at (0,0) and ending at (7,7), passing through points like (1,2), (3,6), and (5,7); and a green path starting at (0,0) and ending at (7,7), passing through points like (2,0), (3,2), and (5,6). The paths are marked with arrows indicating direction. The x and y axes are labeled.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig10_HTML.jpg)

Figure 8-10

Two different ways to move from the bottom left to the top right

## Eight Queens

Another famous chess-inspired problem is the Eight Queens problem. It asks for finding unique ways to place eight queens on a standard 8×8 board such that none of the queens attacks each other. We know the queen is the most powerful piece in chess: it can attack other pieces horizontally, vertically, and diagonally. The question was first proposed by Carl Friedrich Gauss in 1850, and he concluded there were 76 unique solutions. We will see whether he is correct or not by finding our own solutions.

Since there are a total of eight queens, we can plan to add queens to the board one by one. As illustrated in Figure [8-11](#653035_1_En_8_Chapter.xhtml#Fig11), to place the first queen, we can freely pick up any of the 64 positions; for example, we place the queen at (0, 0). After the first queen, certain positions (a total of 22 positions) will be ruled out for the second queen; see the red arrows. In the second round, we randomly pick up (1, 2) which further excludes positions for placing other queens (green arrows). We can repeat it for the third round by placing a new queen at (2, 5) and the fourth round at (5, 1). We keep doing this until all positions are either chosen for placing queens or are eliminated. If we can find eight consecutive positions, then we have found a solution!

![A set of four grid sketches, each with a coordinate system labeled x and y. Each grid contains points marked with coordinates, such as (0,0), (1,1), etc. The grids are overlaid with colored arrows indicating different vector directions. The top left grid has red arrows, the top right has red and green arrows, the bottom left has red, green, and blue arrows, and the bottom right has red, green, blue, and yellow arrows. The arrows illustrate various vector paths across the grids.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig11_HTML.jpg)

Figure 8-11

Put up to four queens on a chessboard. Arrows indicate the positions that get ruled out

Our strategy is essentially equivalent to constructing an N-ary tree as shown in Figure [8-12](#653035_1_En_8_Chapter.xhtml#Fig12), where each node stores the position of a square on the chessboard.

![Diagram of a hierarchical tree structure with a root node labeled "root" at Level 0\. Branches extend to nodes labeled with coordinates such as (0,0), (1,0), (4,4), (7,6), and (7,7) at Level 1\. Further branching occurs to nodes like (1,2) and (1,3) at Level 2\. A section labeled "...not shown for brevity" indicates additional levels up to Level 8\. The diagram illustrates a multi-level tree with nodes and branches, emphasizing hierarchical relationships.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig12_HTML.jpg)

Figure 8-12

An N-ray tree for the Eight Queens problem

We create a dummy root node to get started. Level 1 has 64 nodes corresponding to each possible position on a chessboard. Each node at level 1 has its own child nodes: for example, node (0, 0) has 42 child nodes. The tree keeps on growing until it reaches the leaf nodes. We can first construct such an N-ary tree and then find all root-to-leaf paths. If the length of the path is not equal to 8, we discard it; otherwise, it is one solution of placing eight queens legitimately, and we record it. The code is in Listing [8-11](#653035_1_En_8_Chapter.xhtml#PC11).

```
Listing 8-11
An initial attempt at the Eight Queens problem using an N-ary tree
```

From lines 3–9, we define a `TreeNode` class with an `add_child` method. In the main class of `NQueens`, we first initialize the parameters for the number of queens, size of the board, (x, y) coordinates of all squares, and a placeholder for holding all solutions. At lines 18–28, we write a `root_to_leaf_paths_n_ary_tree` method to collect all root-to-leaf paths given a root node for an N-ary tree. Lines 30–37 are a helper function to find out the allowed squares given the positions of queens that have been placed. Lines 39–58 construct the N-ary tree, and lines 60–66 collect all correct solutions. At lines 69 and 72, we add two timestamps, one before running the code and one after. The difference tells the time cost to execute the program.

For six queens on a 6×6 board, the program returns four unique solutions in ~9 seconds.

*   {((0, 1), (1, 3), (2, 5), (3, 0), (4, 2), (5, 4)),

*   ((0, 3), (1, 0), (2, 4), (3, 1), (4, 5), (5, 2)),

*   ((0, 2), (1, 5), (2, 1), (3, 4), (4, 0), (5, 3)),

*   ((0, 4), (1, 2), (2, 0), (3, 5), (4, 3), (5, 1))}

![Screenshot of a Python code snippet implementing a solution for the -Queens problem. The code defines a class `NQueens` with methods to construct an -ary tree and find all solutions. It includes loops and conditionals to manage queen positions on a chessboard. The script measures execution time and prints the solutions and time consumed.](images/653035_1_En_8_Chapter/653035_1_En_8_Figq_HTML.gif)

The program gets stuck for seven queens, let alone eight queens. The N-ary tree constructed has too many branches to be realistically processed in a reasonable time. However, the fact that we obtain correct solutions for the six queens suggests that our code has no fundamental issue. But we need to optimize it to increase the speed.

In Listing [8-11](#653035_1_En_8_Chapter.xhtml#PC11), we represented the squares on the chessboard using (x, y) coordinates. In fact, we do not need **a pair of coordinates**; we only need **one**. We know beforehand that we can only place each queen in a separate row (if placing them in the same row, they would attack each other), so we only need to find the column index for each queen. Figure [8-13](#653035_1_En_8_Chapter.xhtml#Fig13) shows one possible solution for eight queens with a solution represented as [0, 4, 7, 5, 2, 6, 1, 3]. These numbers represent the column index for each queen from bottom to top.

![A heatmap with a grid layout, displaying varying shades of pink. The x-axis is labeled from 0 to 7, and the y-axis from 0 to 7\. Several cells contain the letter "X" at coordinates (0,0), (1,4), (2,6), (3,3), (4,1), (5,5), and (7,3). The color intensity represents data values, with darker shades indicating higher values.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig13_HTML.jpg)

Figure 8-13

One solution to the Eight Queens using only column indexes

With this new insight, the N-ary tree is much simplified; see Figure [8-14](#653035_1_En_8_Chapter.xhtml#Fig14). The tree node now only stores the column indexes of the queens. At level 0, we have a dummy root. At level 1 (we have decided to put a queen in row 0, i.e., the bottom of the board; see Figure [8-13](#653035_1_En_8_Chapter.xhtml#Fig13)), we can put the first queen in any of the eight columns. At this level, the nodes store indexes from 0 to 7, respectively. We continue to build a tree from node 0 in level 1\. Node 0 in level 1 means we have a node with row index 0 and column index 0, i.e., place the first queen at the bottom left of the board. For its children, we can only put a second queen from columns 2 to 7 (the second queen will be placed at row 1). Putting a second queen in either column 0 or 1 will result in it being attacked by the first queen. We can continue the process to build the entire tree. Let us consider the size of the tree. For the first queen, we have eight possible positions. The second one, we have *at most* seven possible positions, and so on, so forth. The size of the tree is at most n! where n is the number of queens.

![Diagram of a hierarchical tree structure with three levels. The top node is labeled "root" at Level 0\. Level 1 contains nodes labeled 0, 1, 4, 6, and 7\. Level 2 shows nodes 2, 4, and 7 branching from node 0\. Further levels are summarized with a note, "...not shown for brevity," indicating continuation to Level 8.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig14_HTML.jpg)

Figure 8-14

A simplified N-ary tree for the Eight Queens problem

The code implementation is in Listing [8-12](#653035_1_En_8_Chapter.xhtml#PC12). It resembles that of Listing [8-11](#653035_1_En_8_Chapter.xhtml#PC11) with a couple of improvements. First, we do not need a `TreeNode` class as defined at line 3 in Listing [8-11](#653035_1_En_8_Chapter.xhtml#PC11). Instead of using a `value` attribute of the tree node instance to access the coordinates (e.g., `root.value` in line 20 in Listing [8-11](#653035_1_En_8_Chapter.xhtml#PC11)), we can directly collect them in a stack, for instance, `col_idx` in lines 39 and 45 in Listing [8-12](#653035_1_En_8_Chapter.xhtml#PC12). Second, instead of using two separate functions to construct a tree and traverse the tree as in Listing [8-11](#653035_1_En_8_Chapter.xhtml#PC11), in the current code, both steps are combined into one method, `find_all_solutions`, at line 30\. The way it works is that we let each node carry another piece of information, i.e., the level number (see line 31). With this level of information, we can determine whether we have found a solution or not by comparing it with the desired number of queens `self.num_queens` (line 34).

```
Listing 8-12
Implementation of N-Queens using only column indexes
```

The code performance has improved drastically. Now it takes 0.01 second for eight queens!

![Screenshot of a Python code snippet for solving the -Queens problem. The code defines a class `NQueens` with methods to find all solutions by placing queens on a chessboard. Key functions include `allowed_positions` and `find_all_solutions`. The script initializes an instance of `NQueens` with an 8x8 board, finds solutions, and prints them along with the time consumed.](images/653035_1_En_8_Chapter/653035_1_En_8_Figt_HTML.gif)

Based on our program, there are 92 unique solutions for the Eight Queens problem. After all, the Great Gauss’s answer was not off by a lot (his answer was 76).

## Monte Carlo Tree Search

Humans have long dreamed of a supercomputer that is intelligent enough to surpass themselves, for example, in board games. The early computing systems were light-years away from this goal due to limitations of both computing power and algorithms. This changed when IBM’s Deep Blue defeated the then Chess World Champion Garry Kasparov in 1997\. Despite this breakthrough, some argue that the game of chess has such a small board that the computation is still manageable. In comparison, the board game of Go is many magnitudes more complex than chess. Its board is 19 by 19 with 361 possible positions, whereas chess has only 8 by 8 with 64 squares on the board. With a typical ~150 moves for Go, it has a total of ~250^(150), or 10^(360) possible moves. To put it in scale, it is estimated that there may be 10^(78) to 10^(82) atoms in the known universe. However, in 2016, AlphaGo, the intelligent agent developed by DeepMind, defeated the Go World Champions Lee Sedol by 4 to 1\. One of the key algorithms behind AlphaGo is Monte Carlo Tree Search (MCTS), which we will take a closer look at in this section.

The high-level idea behind MCTS is this. Since we have a vast search space, it is impossible to find the global solution, but instead, we find the solution as best as we can. When navigating through the search space, we will balance between *exploration* and *exploitation*. We may recall that the exploration and exploitation theme arises often in other algorithms such as Simulated Annealing where if a new step or new configuration improves the overall metric, we will accept it. But if it decreases the metric, we will not reject it right away but accept it with a certain probability. This is to say, even if an intermediate next step leads to a worse result, it is possible that in the long run, it can still lead to an overall better solution.

The mathematical parameter for balancing exploration and exploitation in MCTS is called UCB1 (UCB stands for Upper Confidence Bound). See the formula below: $UCB1_{i} = \overline{V_{i}} + C\sqrt{\frac{\ln(N)}{n_{i}}}$

Here, N is the total visit counts of the parent node of the current node;, *n* is the total visit counts of the current node, and $\overline{V_{i}}$ is the average score of the current node, i.e., the ratio of total score and total number of visits. The first term promotes the average score (exploitation), and the second term emphasizes the visits (exploration). *C* is a factor, normally set as 2, to balance both [16].

Each tree node stores a total of five pieces of information: the score and the visit counts, its parent, its left child, and its right child. We can define a tree node class as in Listing [8-13](#653035_1_En_8_Chapter.xhtml#PC13). It stores these five pieces of information and has a `calculate_ucb1_score` method to calculate the score.

```
Listing 8-13
Define a tree node for MCTS
```

Let us now see how MCTS works by giving a concrete example. Suppose we have an initial state with a tree stump of a root and two child nodes (Figure [8-15](#653035_1_En_8_Chapter.xhtml#Fig15)). All three nodes with zero total score (*t*[0]) and zero visit counts (*n*[0]).

![Flow chart depicting an initial state with three nodes labeled S_0 , S_1 , and S_2 . Each node is connected by lines. Node S_0 has text t_0 = 0 and n_0 = 0 . Node S_1 has text t_1 = 0 and n_1 = 0 . Node S_2 has text t_2 = 0 and n_2 = 0 . The chart is titled "Initial state."](images/653035_1_En_8_Chapter/653035_1_En_8_Fig15_HTML.jpg)

Figure 8-15

Initial state of MCTS

Next, as shown in Figure [8-16](#653035_1_En_8_Chapter.xhtml#Fig16), starting from the root node *S*[0], we will need to select a child node. This is the **Selection** step. We select the node based on the UCB1 score. Since neither of the child node has been visited, the UCB1 scores are infinity for both. In such a case, we just pick up the first child node *S*[1].

Since *S*[1] has not been visited, we will perform a **Simulation** step, and by the end of the simulation, it will get a score *V*; in this case, it is 100\. In terms of how the simulation is done, it depends on the application. For example, in the example of game of Go, given the first two moves, you can let the computer select the moves randomly until it completes the game. Then you will evaluate the final board and score it (e. g., if it is a win, give it a score of 1; a loss, 0; a draw, 0.5); that is *V* here.

After we obtain the score from the simulation, we do a **Backpropagation**, updating the total scores and visit counts upward till the root node. In this case, *S*[1] has an updated score of 100 and visit count of 1\. Same for *S*[0]. This completes the first iteration.

![Flow chart illustrating a process with three stages: Selection, Simulation, and Backpropagation, labeled as Iteration 1\. Each stage shows nodes with states S_0, S_1, S_2 and associated values t_0, t_1, t_2, n_0, n_1, n_2 . In Selection, S_0 leads to S_1 and S_2 with initial values set to zero. Simulation shows a transition with V = 100 . Backpropagation updates S_0 with t_0 = 100, n_0 = 1 and S_1 with t_1 = 100, n_1 = 1 .](images/653035_1_En_8_Chapter/653035_1_En_8_Fig16_HTML.jpg)

Figure 8-16

First iteration of MCTS

In the second iteration (Figure [8-17](#653035_1_En_8_Chapter.xhtml#Fig17)), we start from the root node *S*[0] and pick up its right child *S*[2] since its UCB1 score is infinity due to zero visits so far. Since *S*[2] has not been visited before, we do a Simulation and get a score of 30\. Finally, we do a Backpropagation to update scores and visits of *S*[2] and *S*[0] and complete the iteration.

![Flow chart illustrating a process with three stages: Selection, Simulation, and Backpropagation. Each stage shows nodes labeled S_0, S_1, and S_2 with associated values. In Selection, S_0 has t_0 = 100, n_0 = 1; S_1 has t_1 = 100, n_1 = 1; S_2 has t_2 = 0, n_2 = 0\. In Simulation, S_2 is highlighted with a value V = 30\. In Backpropagation, S_0 has t_0 = 130, n_0 = 2; S_1 has t_1 = 100, n_1 = 1; S_2 has t_2 = 30, n_2 = 1\. The process is labeled as Iteration 2.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig17_HTML.jpg)

Figure 8-17

Second iteration of MCTS

The next iteration is a bit different (Figure [8-18](#653035_1_En_8_Chapter.xhtml#Fig18)). After we compare the UCB1 score of *S*[1] and *S*[2] and decide to go with *S*[1], instead of doing a simulation, we expand the nodes to have two new child nodes attaching to *S*[1]. We do **Expansion** not Simulation because *S*[1] has been visited. The Simulation and Backpropagation steps are the same as the last two rounds.

![Flowchart illustrating the Monte Carlo Tree Search process with four stages: Selection, Expansion, Simulation, and Backpropagation. Each stage shows a tree structure with nodes labeled S_0, S_1, S_2, S_3, S_4 . The nodes display values t_j and n_j , representing total and visit counts, respectively. In the Selection stage, the UCB1 formula is shown: UCB1(S_j) = frac{100}{1} + 2 sqrt{frac{ln(130)}{1}} and UCB1(S_2) = frac{30}{1} + 2 sqrt{frac{ln(130)}{1}} . The Expansion stage adds nodes S_3 and S_4 . The Simulation stage shows a value V = 6 . The Backpropagation stage updates node values, with S_1 having t_1 = 106 and n_1 = 2 . The process is labeled as Iteration 3.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig18_HTML.jpg)

Figure 8-18

Third iteration of MCTS

In Figure [8-19](#653035_1_En_8_Chapter.xhtml#Fig19), the fourth iteration should make sense now. We do not expand node *S*[4] since it has zero visit counts.

![Flow chart illustrating a decision-making process using the Upper Confidence Bound (UCB) algorithm. The chart shows three stages: Selection, Simulation, and Backpropagation. Each node, labeled S_0 to S_4, displays values t_i and n_i, representing time and number of visits, respectively. The UCB formula is shown: [ UCB1(S_2) = left(frac{106}{2}right) + 2 sqrt{frac{ln(136)}{1}} = 56.13 ] [ UCB1(S_3) = left(frac{30}{1}right) + 2 sqrt{frac{ln(136)}{1}} = 34.43 ] The process iterates through different states, with values updated at each stage. The simulation value V = 22 is noted.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig19_HTML.jpg)

Figure 8-19

Fourth iteration of MCTS

The algorithm itself can be summarized in Figure [8-20](#653035_1_En_8_Chapter.xhtml#Fig20). It has in general four steps: Selection, Expansion, Simulation, and Backpropagation. However, if the leaf node has not been visited, we do not do the Expansion step.

![Flow chart detailing an iterative process for node selection and simulation. Steps include: starting from the root node and selecting a leaf node based on UCB1 score; performing a simulation if the leaf node has zero visits; expanding by adding two child nodes if the leaf node has more than zero visits; moving to the left child node and simulating again; and backtracking to update visit counts and scores. Key terms: selection, simulation, expansion, backpropagation.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig20_HTML.jpg)

Figure 8-20

The pseudocode for MCTS

To find the best path, one simply starts from the root and picks up a child based on its UCB1 score, until it hits the leaf node. A complete code of Monte Carlo Tree Search incorporating the four steps discussed above is implemented in Listing [8-14](#653035_1_En_8_Chapter.xhtml#PC14). Note that at lines 6 and 9, the roll-out results are hard-coded to compare against the result from the previous diagrams (Figure [8-15](#653035_1_En_8_Chapter.xhtml#Fig15) to Figure [8-19](#653035_1_En_8_Chapter.xhtml#Fig19)), whereas in a real application, the `random_roll_out_result` method will be replaced by the actual code to do the simulation based on state values from nodes descending from the root.

```
Listing 8-14
A complete code of MCTS
```

![Flowchart illustrating a Monte Carlo tree search. The tree structure shows nodes with values: (30,1), (158,4), (22,1), (128,3), and (6,1). The best path is highlighted as [(158, 4), (128, 3), (22, 1)]. The image is generated from running a Python script named "Listing_8_13_8_14_monte_carlo_tree_search.py".](images/653035_1_En_8_Chapter/653035_1_En_8_Figz_HTML.gif)

After running the program, it is encouraging to see that the code returns the same result as that in Figure [8-19](#653035_1_En_8_Chapter.xhtml#Fig19).

## Application

### Binary Trees and N-ary Trees

Both binary trees and N-ary trees are foundational to many aspects of computing and technology, helping efficiently structure and manage data in a way that enables fast searching, easy manipulation, and representation of complex relationships. In machine learning and AI, one uses decision trees for classification and regression tasks. In contrast to other black-box models such as deep neural networks, the white-box binary decision tree model is intuitive to understand. One just asks the question to repeatedly reduce the parameter space by half. On top of that, by combining many shallow trees (e.g., tree stumps), one can achieve superior prediction performance by ensemble methods such as Random Forest or Gradient Boosted Trees.

In programming languages, expressions are parsed using binary trees where operators are internal nodes and operands are leaves. For example, the following expression, 2 + 3 × 5 can be constructed by performing an in-order traversal of the binary tree shown in Figure [8-21](#653035_1_En_8_Chapter.xhtml#Fig21) (recall in the “Application” section of Chapter [1](#653035_1_En_1_Chapter.xhtml), we learned the in-order traversal).

![Flow chart depicting a binary expression tree. The root node contains a plus sign, indicating addition. The left child of the root is a node with the number 2\. The right child is a node with an asterisk, representing multiplication. The multiplication node has two children: the left child is a node with the number 3, and the right child is a node with the number 5.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig21_HTML.jpg)

Figure 8-21

An example of an expression tree

A special type of binary tree, i.e., binary search tree (BST), stores information in an ordered fashion. If we run an in-order traversal on a BST such as the one in Figure [8-22](#653035_1_En_8_Chapter.xhtml#Fig22), we shall get 1 → 3 → 4 → 6 → 7 → 8 → 10 → 13 → 14, where the numbers are sorted in increasing order.

![A flow chart depicting a binary tree structure. The root node is labeled "8," branching into two nodes: "3" on the left and "10" on the right. Node "3" further branches into "1" and "6," with "6" branching into "4" and "7." Node "10" branches into "14," which further branches into "13." The chart illustrates hierarchical relationships between the nodes.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig22_HTML.jpg)

Figure 8-22

An example of a binary search tree

It is with this ordered nature, one can extract information using binary search with a logarithmic time (O(log n)) where *n* is the number of tree nodes. The BST is applied in index tables in a database and file system search where file names or directories are kept track of by the BST for quick searches and lookups.

We also learned the Huffman coding tree in the “Application” section of Chapter [3](#653035_1_En_3_Chapter.xhtml), which is often used to efficiently compress data. In file compression algorithms like ZIP or JPEG, Huffman coding is used to assign variable-length codes to characters based on their frequency of occurrence.

Similar to a binary tree, an N-ary tree finds applications in various areas. For example, companies use N-ary trees to represent employee hierarchies where each node represents an employee and the children represent direct reports. In addition, in operating systems (Windows, macOS, Linux), the file system is often represented as an N-ary tree where each directory (node) can contain many files and subdirectories (children). Finally, N-ary trees are used in network routers to store routing information. Each node might represent a different route, with branches representing different possible network paths or subnets.

### DFS, BFS, and Backtracking

Depth-First Search explores as far as possible down a branch before backtracking. It is often used in scenarios where exploring all possible paths is important. Examples of DFS include file system traversal, topological sorting, and web crawlers. Breadth-First Search explores neighbors’ level by level, making it ideal for finding the shortest path in unweighted graphs or exploring all options in layers. BFS finds applications in the shortest path in unweighted graphs and social networks. Backtracking is a trial-and-error method for solving problems incrementally and undoing decisions when a problem's current path leads to an invalid state. Backtracking is useful in many areas such as puzzle solving and combinatorial problems.

Let us now leverage DFS and Backtracking to solve a puzzle of maze. Given a maze shown in Figure [8-23](#653035_1_En_8_Chapter.xhtml#Fig23), where the black and blue colors denote blocks and paths, respectively. Each square in the maze has an (x, y) coordinate; for instance, the top left square is (0, 0), and the bottom right is (4, 4). Here the *x* axis is from top to bottom whereas the *y* axis is from left to right. Given a start position of (1, 1), find the path to reach the destination square of (4, 3).

![Flow chart illustrating a grid and a decision tree. The grid on the left is a 5x5 matrix with coordinates labeled 0 to 4 on both axes. Some cells are highlighted in blue, with a heart symbol at (1,1) and a star symbol at (4,3). The decision tree on the right shows levels 1 to 6, with nodes labeled by coordinates, starting from (1,1) at level 1 and branching to (2,1) and (2,2) at level 2, continuing to (3,1), (2,3), (1,3), (3,3), and ending at (4,3) at level 6\. The chart represents a pathfinding or decision-making process.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig23_HTML.jpg)

Figure 8-23

A maze and its tree representation

This problem resembles the Knight’s Tour problem in Section “[Knight’s Tour](#653035_1_En_8_Chapter.xhtml#Sec3)”. It involves Depth-First Search and Backtracking. Suppose we search for the next move in the order of upward, downward, leftward, and rightward. Starting from position (1, 1), we can construct a tree diagram as shown in Figure [8-23](#653035_1_En_8_Chapter.xhtml#Fig23).

At (1, 1), we try moving upward, downward, leftward, and rightward. Only downward movement is allowed, and the new position becomes (2, 1). For the next positions, both (3, 1) and (2, 2) are possible, where (3, 1) has no next moves because (2, 1) is already visited. Thus, the tree continues from (2, 2) whose next move is (2, 3). At (2, 3), there are two new next moves, (1, 3) and (3, 3), where (1, 3) is a dead end. We continue from (3, 3) until we hit the target (4, 3).

From the discussion above, to implement a solution to solve this maze puzzle, we need:

1.  A `stack` data structure (in Python, we use a `list`) to perform a Depth-First Search of the tree where it stores three pieces of information, i.e., x coordinate, y coordinate, and level.

2.  A `visited` parameter to keep track of the positions that have been visited before.

3.  A `path` parameter to store the shortest path from start to finish.

In Listing [8-15](#653035_1_En_8_Chapter.xhtml#PC15), the maze is implemented as a two-dimensional matrix with binary values where 0 and 1 represent blocks and accessible squares, respectively (lines 41–45). At line 4, the stack holds the initial positions at level 1\. At line 10, when the current positions equal the goal positions, we return the path. Note that from lines 17 to 22, we update the path by comparing the current level with the previous levels. If the current level is not larger than the previous ones, we pop out previous positions in the path until the condition is met. As an example, at level 3, after exploring node (3, 1), the path parameter is [(1, 1, 1), (2, 1, 2), (3, 1, 3)]. Then we explore node (2, 2, 3), since the current level is 3, which is the same as the last element in the path, i.e., (3, 1, 3), (3, 1, 3) must be removed. The path is now updated to [(1, 1, 1), (2, 1, 2), (2, 2, 3)]. This is essentially the *backtracking* in action: when one path reaches a dead end, we move on to explore the alternative ones. At line 27, we explore the neighboring positions in the order of up, down, left, and right. Note the directions at line 27, i.e., [(0, 1), (0, -1), (1, 0), (-1, 0)], correspond to, respectively, right, left, down, and up, in other words, the reversed order. This is due to the First In Last Out (FILO) nature of the stack. From lines 31–34, we check if the new position satisfies (1) the new position is within the boundary of the matrix, (2) the new position is accessible, and (3) the new position has not been visited. If it does, we push it (with an increased level) to the stack.

```
Listing 8-15
Solve a maze with backtracking
```

The intermediate results of the `stack`, `visited`, and `path` are printed out; see below.

![Screenshot of a Python code execution in a Jupyter Notebook. The code runs a script named "Listing_8_15_application_solving_maze.py" and outputs a sequence of lists representing the states of "stack," "visited," and "path" as the maze-solving algorithm progresses. The lists contain tuples of coordinates, showing the exploration and backtracking process. The output demonstrates the algorithm's logic in navigating through a maze.](images/653035_1_En_8_Chapter/653035_1_En_8_Figab_HTML.gif)

### Monte Carlo Tree Search

The **Monte Carlo Tree Search** algorithm is tailor-made for solving decision problems. One of the recent novel applications of MCTS is in the field of drug discovery – designing drug molecules with desired properties, so-called *de novo* molecular design (Figure [8-24](#653035_1_En_8_Chapter.xhtml#Fig24)). The traditional small molecule discovery largely depends on the chemical knowledge of the pharmaceutical scientist who proposes candidate molecules that will be synthesized and characterized in the lab. The experiment results will be sent back to the scientist for the next round of improvement. The whole process is time-consuming and not efficient.

![Flow chart comparing traditional and inverse molecular design processes. The traditional paradigm includes steps: Molecule Concept, Molecule Synthesis, Test Characterization, and Scale-up and Manufacturing, with a feedback cycle. The inverse molecular design uses AI/ML for Molecule Generation and Virtual Lab Screening, followed by Molecule Synthesis and Scale-up and Manufacturing. The chart highlights the integration of AI/ML in modern design processes.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig24_HTML.jpg)

Figure 8-24

Drug discovery: traditional paradigm vs. inverse molecular design

A new paradigm that leverages the computer to screen molecule candidates is gaining traction in the pharmaceutical industry. The fast computer can generate a large number of candidates that will be evaluated by the same computer. At the end of the day, the most promising molecules will be proposed to the scientists and synthesized and evaluated in the lab.

Based on one recent research [17], one can use MCTS for inverse molecular design. The small molecule can be decomposed into basic building blocks, i.e., the chemical functional groups such as –OH (alcohol) and –COOH (acid). These groups can be pieced together to form a new molecule. As illustrated in Figure [8-25](#653035_1_En_8_Chapter.xhtml#Fig25), the search process includes the same four steps, i.e., Selection, Expansion, Simulation, and Backpropagation. In the Simulation step, the tree continues to grow until the max depth of the tree is reached. If we concatenate all the functional groups along the best path, we will get a candidate molecule. We can then use a separate supervised machine learning model to predict the score of the molecule and backpropagate the score to the parent nodes sitting above.

![Flowchart illustrating a four-step process: (a) Selection, showing a tree with root node R leading to nodes N1, C1, and O1, with O1 highlighted; (b) Expansion, where O1 branches into F2, C2, and N3; (c) Simulation, depicting a tree with nodes R, N3, O1, and a chemical structure linked to C3 and N3; (d) Backpropagation, showing node R with highlighted paths to O1 and F2\. Each step represents a phase in a decision-making or computational process.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig25_HTML.jpg)

Figure 8-25

Use MCTS to discover a new molecule

For example, the following molecules in Figure [8-26](#653035_1_En_8_Chapter.xhtml#Fig26) are novel molecules generated from MCTS [18].

![Five chemical structures are displayed, each with distinct arrangements of aromatic rings and various functional groups. The structures include elements such as bromine (Br), chlorine (Cl), fluorine (F), sulfur (S), nitrogen (), and oxygen (O). Each structure features complex bonding patterns, highlighting diverse chemical functionalities. The image emphasizes the structural diversity and complexity of these chemical compounds.](images/653035_1_En_8_Chapter/653035_1_En_8_Fig26_HTML.jpg)

Figure 8-26

Novel molecules generated using MCTS

## Summary

In this chapter, we learned algorithms through solving a variety of chess-inspired problems. All these problems can be abstracted as the tree problems for which we learned the tree traversals extensively. The Depth-First Search algorithm essentially performs a pre-order traversal of the tree. Breadth-First Search explores the tree level by level. Backtracking finds the solution incrementally: if any of the intermediate explorations lead to a dead end, it will undo them, return to the previous decision point, and explore a different path. Finding a path in a maze, as discussed in the “Application” section of this chapter, is a great example of using backtracking. Finally, we learned the Monte Carlo Tree Search (MCTS) algorithm: it has four key steps: Selection, Expansion, Simulation, and Backpropagation. The MCTS balances exploration and exploitation and yields excellent results for searching a vast parameter space.

# Appendix A: A Quick Review of Python

## Basic Types and Data Types

Let us now review the basics of the Python programming language. Python is an interpreted language, which means it does not need to be compiled and can run code interactively. It is also dynamically typed – the type of the value is determined at runtime. For example, if we define `x=5`, then the data type for `x` will be inferred as integer. But if we change it to `x="abc"`, then the type will be dynamically changed to string. In addition, Python supports programming several paradigms such as procedural, object-oriented, and functional programming. In procedural programming, the code is written with a sequential logic, and it will be executed orderly. Object-oriented programming is to encapsulate attributes and methods in a class. Functional programming is to treat a function as an input parameter to the existing function. For this matter, Python has decorators that serve the same purpose.

The basic built-in data types of Python are (1) `int`, to store integer values, such as `x = 1`; (2) `float`, to store float values, such as `x = 1.0`; (3) `complex`, to store complex numbers, such as `x=3 + 5j`; (4) `bool`, for Boolean values, either `True` or `False`; (5) `str` for string values such as `x ="ABC"`; and (6) `None` to indicate null values such as `x=None`.

The basic built-in data structures are list, tuple, dictionary, and set. The list is used to store an array of objects whose data types can differ. For example, `l = ["a", 1, 1.0, None, True, [1,2,3]]`. This list `l` contains six elements, all with a distinct data type. In other programming languages, the list is called an array instead.

A python list is mutable. For example, `l[0]="b"` will change the first element from `"a"` to `"b"`. It supports index-based slicing. `l[1:3]` retrieves a subset of `l, [1,1.0]`. `l[::-1]` reverses the list. List also has a few built-in functions such as `append` and `pop`. The former adds one item to the end of the list, whereas the latter removes the last item from the list in O(1) time. Speaking of removing an item from the list, it is recommended to remove it from the end, which is done in constant time. If removing the item at the beginning of the list, it takes linear time O(N), where N is the size of the list. In such a case, one can use another data structure double-ended queue, `deque`, from Python, which is internally implemented as a doubly linked list. It can be imported as follows: `from collections import deque,` and it supports `append`, `pop`, and `appendleft, popleft` in an amortized O(1) time. In general, inserting and removing elements in the middle of a `list` or `deque` is slow and takes O(N) time.

Tuple stores the elements inside a round bracket. For example, `t=("a", 1, 1.0, None, True, [1,2,3])`. A tuple has similar features to a list – it retrieves elements based on the index or a slice of indexes. But unlike a list, it is immutable – you cannot change the value of its element. An assignment of `t[0]="b"` will raise a `TypeError`.

A dictionary stores data of key/value pairs in a syntax of curly brackets, e.g., `d={"a": 1, "b": None, "c": True, "d": [1,2,3]}`. You can retrieve the value by using a square bracket `d["a"]`, which returns 1, and add a new key/value pair to the dictionary, such as `d["e"]=1.0`. When adding data to a dictionary, if the key already exists, it replaces its old value with the new one. When retrieving the value from the dictionary, if the key is nonexistent, it raises an error. In such a case, one can use `d.get(key, default_value)` where `key` is to be searched inside a dictionary, and if key is not found, then `default_value` will be returned. For example, `d.get("z", 100)` will return 100 as `"z"` is not in `d`. Not all data types can be used as the key in a dictionary. List cannot. It will raise a TypeError, mentioning `unhashable type: "list"`. In such a case, instead of a list, convert it to a tuple. For example, `d[["a", "b", "c"]]` causes an error, but `d[("a","b","c")]` does not.

A Python set stores the data in curly brackets. Like the dictionary case, it does not allow an unhashable data type such as a list. Also, it only keeps one copy of the duplicated elements. For example, if defining a set as `s={"a", 1, 1.0, None, True, (1,2,3)`}, it will be saved as `{(1, 2, 3), 1, None, 'a'}`. Two things to notice here: (1) `1`, `1.0`, and `True` become a single element of `1`. (2) The original order of the elements is not preserved. You can use built-in functions for set to add element such as `s.add("b")` → `{(1, 2, 3), 1, None, 'a', 'b'}` or combine sets such as `s.union({1,2,3,"a",b","c"})` → `{(1, 2, 3), 1, 2, 3, None, 'a', 'b', 'c'}` or find common elements of two sets such as `s.intersection({1,2,3})`→‑`{1`}.

## Boolean Logic and Flow Control

Python evaluates a logic expression and returns either `True` or `False`. Suppose `x =100`, then `x>0` returns `True`. `x in [100, "a", "b"]` also returns `True`. Additionally, one can use the reserved keywords `and`, `or`, `not` to evaluate the combination of logic expressions. For example, `(x % 2 ==0) and (x >0)` → True, `(x % 2 ==0) or (x > 200)` → `True` and `not (x > 0)` → `False`.

One can use `if`, `elif`, and `else` to control the flow of a program. For example, here is a piece of program for Fizz buzz in Listing [A-1](#Backmatter_001.xhtml#PC1). The rule to play Fizz buzz is that starting from 1 and counting incrementally, one shouts “Fizz” if the number is divisible by 3, “Buzz” by 5, and “Fizzbuzz” by both 3 and 5; otherwise, one says the number itself.

```
Listing A-1
Code for Fizz buzz using a for loop
```

The `range(start, end, step)` function is a sequence object that only stores start, end, and step information. It is not a Python list, though you can convert it to one by using `list(range(1, 100, 2))` syntax. It is this laziness that makes `range(1000000000)` possible because not all these vast numbers of integers are assigned at once in the memory.

One can use a `for` loop to loop through a Python iterable such as a list, a tuple, or a `range` object. Some examples are shown below in Listing [A-2](#Backmatter_001.xhtml#PC2). In the third example, we use the `d.items()` to get key and value pairs.

```
Listing A-2
Loop through a Python iterable
```

To retrieve both index and value of an iterable, one can use the `enumerate` function (Listing [A-3](#Backmatter_001.xhtml#PC3)).

```
Listing A-3
Use of enumerate
```

In addition to a `for` loop, one can use a `while` loop to enumerate the iterable. Here is the code for the Fizzbuzz using a `while` loop (Listing [A-4](#Backmatter_001.xhtml#PC4)). Do not forget to increment the number by one each iteration at line 11. Otherwise, it will loop infinitely.

```
Listing A-4
Code for Fizz buzz using a while loop
```

You can use `continue` to skip an iteration, and use `break` to exit the loop (Listing [A-5](#Backmatter_001.xhtml#PC5)). For example, if you do not want to see Fizzbuzz, you can simply add a `continue` statement at line 3 to skip it.

```
Listing A-5
Use of continue to skip logic
```

If you want to stop the loop once you find the Fizzbuzz for the first time, you can exit the loop (Listing [A-6](#Backmatter_001.xhtml#PC6)). Note the `break` at line 5\. The program stops at its 15th iteration.

```
Listing A-6
Use of a break to break logic
```

To write loops in Python, for simplicity’s sake, one often uses list comprehension. For example, to find all the even numbers between 1 and 100. One can simply write the following one-line expression (Listing [A-7](#Backmatter_001.xhtml#PC7)).

```
Listing A-7
Find even numbers using list comprehension
```

The same technique can be used to quickly create a dictionary with pairs of numbers and corresponding letters (Listing [A-8](#Backmatter_001.xhtml#PC8)).

```
Listing A-8
Create a dictionary using list comprehension
```

## Functions

To reuse the code, one can write Python functions. It starts with a keyword `def`. A function name is usually in snake case, and arguments of the function are in parentheses. Here is a simple example to calculate the sum of two numbers (Listing [A-9](#Backmatter_001.xhtml#PC9)). Note that in Python a four-space indentation is often adopted.

```
Listing A-9
A simple function to add two numbers
```

One can also specify the default values for a and b (Listing [A-10](#Backmatter_001.xhtml#PC10)).

```
Listing A-10
A simple function to add two numbers with default values specified
```

For a simple function in Listing [A-10](#Backmatter_001.xhtml#PC10), one can write a one-liner using the anonymous `lambda` function, i.e., `my_function = lambda a, b: a + b`. Here, we do not need a name for the function. The lambda function is convenient. For example, if we want to sort a list of paired elements, e.g., `l = [("b", 0), ("a", 3), ("c", -1)]`, we can leverage the built-in `sort` function, which takes a `key` as an argument. If we want to sort the tuples based on the alphabet, one can write `l.sort(key=lambda x: x[0])`. Alternatively, if sorting the tuples based on the numeric values, one can write `l.sort(key=lambda x: x[1])` instead.

For a normal Python function, you can also use `args` and `kwargs` to dynamically assign arguments (Listing [A-11](#Backmatter_001.xhtml#PC11)). Here, `args` takes a tuple of values, and `kwargs` takes a dictionary as input.

```
Listing A-11
Use of args and kwargs in a function
```

While you can import Python built-in packages, such as `datetime` or `math`, or a community package such as `numpy` or `pandas`, you can also create your package. You typically create a folder structure as in Figure [A-1](#Backmatter_001.xhtml#Fig1). It is recommended to include an empty `__init__.py` at the root level of package/subpackage to make it recognizable. With a tree structure such as the one shown below, you can import your module by `import my_packge.sub_package.my_module`.

![File directory structure screenshot showing a Python package. The main folder is "my_package" containing a subfolder "sub_package." Inside "sub_package," there are two files: "__init__.py" and "my_module.py." The "__init__.py" file is also present in the main folder. Each file is represented with a Python icon.](images/653035_1_En_BookBackmatter_Fig1_HTML.jpg)

Figure A-1

Recommended directory structure for a custom Python package

## Generators

A generator is another way to store a sequence of data. It can be created using list comprehension but with a round bracket. In Listing [A-12](#Backmatter_001.xhtml#PC12), the first line of code creates a generator holding values from 1 to 100\. The pronounced difference to other types of sequence data structures such as a list or a tuple is that in a generator, the objects are not explicitly saved in memory until they are called. You can either use `my_generator.__next__()` or `next(my_generator)` to iteratively get the element from the generator or exhaust the generator in one shot using a `list` function.

```
Listing A-12
A simple example of a generator
```

Alternatively, one can use a function for generators (Listing [A-13](#Backmatter_001.xhtml#PC13)). At the end of the function, instead of a `return`, use `yield`.

```
Listing A-13
Create a generator using a function
```

Similar to generators, in Python, several other functions are also evaluated lazily. We already know the `range` function is one of them. Others include `map` and `filter`.

For example, we can square a list of numbers, we can use the `map` function where it takes a function as the first argument and the sequence of data as the second (Listing [A-14](#Backmatter_001.xhtml#PC14)). The result is a generator for which you can retrieve values one-by-one using `__next__()` or get all using a `list` function.

```
Listing A-14
The use of a map to create a generator
```

We can use a `filter` to filter a sequence given a condition. Say, we want to find the odd numbers in a sequence (Listing [A-15](#Backmatter_001.xhtml#PC15)).

```
Listing A-15
The use of a filter to create a generator
```

We can combine `map` and `reduce` functions. In the example below, we first square the numbers using the `map` function and sum them up using the `reduce` function (Listing [A-16](#Backmatter_001.xhtml#PC16)). Note `reduce` function needs to be imported from `functools`.

```
Listing A-16
An example use of map and reduce
```

The map and reduce functions are the bedrocks of the big data analytics tools such as Apache Hadoop.

## Classes

As mentioned at the beginning of this chapter, Python supports object-oriented programming. To do so, one can define a class. Listing [A-17](#Backmatter_001.xhtml#PC17) is an example of a `TreeNode` class where in the `__init__` constructor, we specify that each tree node has a left child and a right child and holds a value. The name of the class follows the camel case.

```
Listing A-17
A Python class for defining a binary tree node
```

One can include a series of magic functions into the class (Listing [A-18](#Backmatter_001.xhtml#PC18)). `__repr__` function gives a nice string representation for an object. `__eq__`, `__lt__`, and `__gt__`specify how to compare two `TreeNode` objects, whereas `__add__`, `__sub__`, and `__mul__`define how to do basic arithmetic operations given two `TreeNode` objects. Finally, `__call__` enables you to call your object instance like a regular function. In Listing [A-18](#Backmatter_001.xhtml#PC18), we just increase the value of a node by 1\. At line 43, the value for node 1 has been increased from 100 to 101.

```
Listing A-18
TreeNode class with magic functions
```

One can reuse class code and avoid repetition via **class inheritance**. See the example in Listing [A-19](#Backmatter_001.xhtml#PC19).

```
Listing A-19
The example of class inheritance
```

From lines 2 to 10, we define a parent class `TreeNode` that accepts a value in the constructor and has a `__repr__` magic method for printing the class object in a neat format.

Next, we have a child class `MonteCarloTreeNode` that inherits the parent class `TreeNode`. For a node in the Monte Carlo tree, it records two pieces of information, the total score and the number of visits to the node. At line 14, we initialize the number of visits, whereas at line 15, we use a `super().__init__()` to inherit all the initial values from the parent class. Here, since the parent class also has a `val` attribute, we assign `total_score` to `val`.

In the `MonteCarloTreeNode` class, in addition to the `__init__` constructor, we also define several methods. Since each node now has one extra value, i.e., the number of visits, the `__repr__` is modified to include it. Two more methods are also included: `calculate_ucb1_score` is used to calculate the `UCB1` score of each child node, and `print_tree` is used to print the tree to a terminal.

![Screenshot of a Python script execution in a Jupyter Notebook. The script, "Listing_A_19_class_inheritance.py," is running. The output shows a message: "Current Tree Node has a value of 100 and a total visit of 10." Below are numerical values: 0.8291932052578994, 1.0584646567461333, and a tree structure with nodes labeled [40,60], [100,10], and [20,50].](images/653035_1_En_BookBackmatter_Figw_HTML.png)

Multiple inheritance, that is, a child class derives information from multiple parent classes, is also possible. If there is a conflict of methods from the parent classes, Python will consider the first matching method following the order of the parent classes. For more complex classes, Python relies on **Method Resolution Order** to resolve the conflict.

## Decorators

In Python, a function is considered an object, just like other primitive data types. You can use a function as an input to another function. In the first example in Listing [A-20](#Backmatter_001.xhtml#PC20), from lines 2–6, it calculates the nth number of a Fibonacci sequence. The recursive function performs tons of repetitive calculations and thus is very slow for a large `n` number, e.g., `n = 100`. However, if adding a built-in decorator `@lru_cache` at line 2, leveraging the cached value of the previous Fibonacci number, the code execution will be much faster. For example, the code returns `fibonacci(100)` in a fraction of a second.

From lines 8–17, the `staticmethod` decorator is used inside a class, which makes the method a stand-alone function and can be called independently. You can use `MyClass.calculate_squares` to call the function within the class.

We can also define our own decorator as shown from lines 19–25\. An `introduction` decorator is nothing but a Python function that takes in another function as input. Within the body of the `introduction` function, a nested `wrapper` function is defined where actions that will be applied to target functions are detailed. Note the `*args` and `**kwargs` in the wrapper function will pick up any arguments in the target function. In the end, the wrapper function is returned. To use the decorator, just add `@introduction` to the target function `greet`. Three sentences are printed to the console. Note the `wraps` decorator from `functools` is used. By calling it, it will give the correct identity for the `greet` function, e.g., `greet.__name__` returns `greet`. If not including the `wraps` decorator, `greet.__name__` returns `wrapper`.

This just scratches the surface of Python decorators. Feel free to refer to document [19] for more information.

```
Listing A-20
The examples of decorators
```

![Screenshot of a Python script execution in an interactive environment. The script calculates and prints the square of numbers in a list, resulting in `[1, 4, 9, 16, 25]`. It then prints a message, "Before introducing myself... Hello my name is Thomas After introducing myself...". The script defines a function `greet(name)` and uses the `help()` function to display its documentation. The output includes the function's memory address and its name attribute.](images/653035_1_En_BookBackmatter_Figy_HTML.png)

## Miscellaneous

Python offers type hints capability to quickly verify the type of data structures used as inputs/outputs in a function. It also provides `multiprocessing` and `asyncio` modules for writing parallel processing and asynchronous code, respectively. A wide variety of mature packages from the vibrant Python community are available for various real-world applications, such as `numpy`, `pandas` for data analytics, `sklearn`, `tensorflow`, and `pytorch` for machine learning and deep learning. One can easily install these packages by using `pip` or `conda`.

In real-life code development, developers use code repositories such as GitHub or Bitbucket to share and review each other’s code. The well-tested code stays in the main/master branch. If a developer wants to make a change to the main branch, they create a feature branch based on the main branch, make modifications, and submit a pull request (PR). If it passes the peer review, the PR is merged into the main branch. It is often the case that any change to the main branch triggers the continuous integration/continuous development (CI/CD) process that leverages tools such as Jenkins, GitHub Actions, and AWS CodePipeline.

For complex code development, the developers leverage the logging and debugging features of code editors to catch bugs/errors. Popular editors for Python projects include PyCharm, Visual Studio Code, Sublime Text, Vim, and Spyder.

The life cycle of code development is divided into different phases: the team first starts with Development (DEV), System Integration Testing (SIT), then User Acceptance Testing (UAT), and finally Production (PROD) phase. Throughout the code development life cycle, the team can leverage tools such as `pytest` to test code and catch errors.

# Appendix B: Environment Setup and Package Installation

While the majority of the code snippets are written from scratch using the built-in functions from Python, several other community packages are also used such as `numpy` and `OpenCV`. To install these packages, one possible way is to create a virtual environment, activate it, and install them using `pip`. Below are the detailed steps.

![Screenshot of a Notepad window displaying a requirements.txt file. The file lists Python package dependencies with specific versions: numpy 1.20.1, scipy 1.6.2, pillow 9.5.0, matplotlib 3.3.4, opencv-python 4.9.0.80, and ipython 7.22.0\. The Notepad menu bar is visible at the top.](images/653035_1_En_BookBackmatter_Fig2_HTML.jpg)

Figure B-1

Additional community packages and versions used in the book

1.  Download and install the latest version of Python available at [`https://www.python.org/downloads/`](https://www.python.org/downloads/).

2.  Open a terminal, create a virtual environment named `algo-env` by entering `python -m venv algo-env`.

3.  Activate `algo-env` by entering `algo-env\Scripts\activate` on Windows or `source algo-env/bin/activate` on Unix or MacOS.

4.  Create a `requirements.txt` using tools such as Notepad which records the names and the versions of the packages that will be installed. Shown in Figure [B-1](#Backmatter_002.xhtml#Fig2) are the packages used in the book. Note that these packages are not the latest versions. To install the latest versions, just remove the version numbers (and the double equal signs), leaving only the package names.

1.  To install the packages, type `pip install –r requirements.txt`.

2.  To deactivate the virtual environment, type `deactivate` into the terminal.

# Appendix C: References

1.  [Bentley, Jon Louis](https://en.wikipedia.org/wiki/Jon_Bentley_(computer_scientist)); [Haken, Dorothea](https://en.wikipedia.org/wiki/Dorothea_Blostein); [Saxe, James B.​](https://en.wikipedia.org/wiki/James_B._Saxe) (September 1980), [“A general method for solving divide-and-conquer recurrences,”](https://web.archive.org/web/20170922231154/http:/www.dtic.mil/get-tr-doc/pdf?AD=ADA064294) [ACM SIGACT News](https://en.wikipedia.org/wiki/ACM_SIGACT_News), 12 (3): 36–44.

2.  CS 6515: Intro to Graduate Algorithms at Georgia Tech by Prof. Eric Vigoda, [`https://omscs.gatech.edu/cs-6515-intro-graduate-algorithms`](https://omscs.gatech.edu/cs-6515-intro-graduate-algorithms)

3.  J. Dongarra and F. Sullivan, Guest Editors Introduction to the top 10 algorithms. [`https://www.computer.org/csdl/magazine/cs/2000/01/c1022/13rRUxBJhBm`](https://www.computer.org/csdl/magazine/cs/2000/01/c1022/13rRUxBJhBm)

4.  PhD thesis by Chenyang Shi, Local structure and lattice dynamics study of low dimensional materials using atomic pair distribution function and high energy resolution inelastic x-ray scattering ([`https://academiccommons.columbia.edu/doi/10.7916/D8K07BX6/download`](https://academiccommons.columbia.edu/doi/10.7916/D8K07BX6/download)).

5.  [Kruskal, J.​ B.​](https://en.wikipedia.org/wiki/Joseph_Kruskal) (1956). [On the shortest spanning subtree of a graph and the traveling salesman problem.​](https://doi.org/10.1090/S0002-9939-1956-0078686-7) [Proceedings of the American Mathematical Society](https://en.wikipedia.org/wiki/Proceedings_of_the_American_Mathematical_Society). 7 (1): 48–50.

6.  Prim, R. C. (November 1957), Shortest connection networks and some generalizations, Bell System Technical Journal, 36 (6): 1389–1401.

7.  Avidan S, Shamir A (2007) Seam carving for content-aware image resizing. In: ACM SIGGRAPH 2007 Papers, p. 10.

8.  Broadway_tower.jpg: Newton2 , CC BY 2.5 <[`https://creativecommons.org/licenses/by/2.5>`](https://creativecommons.org/licenses/by/2.5%253e), via Wikimedia Commons [`https://en.wikipedia.org/wiki/Seam_carving`](https://en.wikipedia.org/wiki/Seam_carving)

9.  [`https://www.youtube.com/watch?v=1cUUfMeOijg`](https://www.youtube.com/watch?v=1cUUfMeOijg)

10.  Matsumoto, M.; Nishimura, T. (1998). “Mersenne twister: a 623-dimensionally equidistributed uniform pseudo-random number generator.” ACM Transactions on Modeling and Computer Simulation. 8 (1): 3–30.

11.  [`https://en.wikipedia.org/wiki/PERT_distribution`](https://en.wikipedia.org/wiki/PERT_distribution)

12.  The integral is taken from Chapter 10.2 from the Computational Physics by Dr. Mark Newman.

13.  [`https://www.computer.org/csdl/magazine/cs/2000/01/c1022/13rRUxBJhBm`](https://www.computer.org/csdl/magazine/cs/2000/01/c1022/13rRUxBJhBm)

14.  United States Administrative Divisions Cities.svg: Nandhp, CC by 3.0 <[`https://creativecommons.org/licenses/by-sa/3.0/deed.en>`](https://creativecommons.org/licenses/by-sa/3.0/deed.en%253e), via Wikimedia Commons [`https://en.wikipedia.org/wiki/List_of_United_States_cities_by_population`](https://en.wikipedia.org/wiki/List_of_United_States_cities_by_population)

15.  [Inman, James](https://en.wikipedia.org/wiki/James_Inman) (1835) [1821]. [Navigation and Nautical Astronomy:​ For the Use of British Seamen](https://books.google.com/books?id=-fUOnQEACAAJ) (3 ed.). London, UK: W. Woodward, C. & J. Rivington.

16.  [`https://www.youtube.com/watch?v=UXW2yZndl7U`](https://www.youtube.com/watch?v=UXW2yZndl7U)

17.  Yang et al., Sci. Technol. Adv. Mater. (2017), 18, 973.

18.  The figure is adapted from the author’s own research.

19.  PEP 318 – Decorators for Functions and Methods. [`https://peps.python.org/pep-0318/`](https://peps.python.org/pep-0318/).

# Index

## A

*   Above and below the mean test[140](#653035_1_En_6_Chapter.xhtml#PB140)
*   add_child method[215](#653035_1_En_8_Chapter.xhtml#PB215), [231](#653035_1_En_8_Chapter.xhtml#PB231)
*   Autocorrelation test[141](#653035_1_En_6_Chapter.xhtml#PB141)

## B

*   Back-end logic development[19](#653035_1_En_2_Chapter.xhtml#PB19)
*   Backtracking[244–246](#653035_1_En_8_Chapter.xhtml#PB244)
*   BFS
    *   SeeBreadth-First Search (BFS)
*   Binary search[20](#653035_1_En_2_Chapter.xhtml#PB20), [21](#653035_1_En_2_Chapter.xhtml#PB21)
*   Binary search tree (BST)[243](#653035_1_En_8_Chapter.xhtml#PB243), [244](#653035_1_En_8_Chapter.xhtml#PB244)
*   Binary tree[12–16](#653035_1_En_1_Chapter.xhtml#PB12), [211](#653035_1_En_8_Chapter.xhtml#PB211)
    *   aspects[243](#653035_1_En_8_Chapter.xhtml#PB243)
    *   BFS[212](#653035_1_En_8_Chapter.xhtml#PB212), [213](#653035_1_En_8_Chapter.xhtml#PB213)
    *   BST[243](#653035_1_En_8_Chapter.xhtml#PB243), [244](#653035_1_En_8_Chapter.xhtml#PB244)
    *   DFS[212](#653035_1_En_8_Chapter.xhtml#PB212)
    *   expressions[243](#653035_1_En_8_Chapter.xhtml#PB243)
    *   level-order traversal[213](#653035_1_En_8_Chapter.xhtml#PB213)
    *   levels[211](#653035_1_En_8_Chapter.xhtml#PB211), [212](#653035_1_En_8_Chapter.xhtml#PB212)
    *   logarithmic time[244](#653035_1_En_8_Chapter.xhtml#PB244)
    *   root-to-leaf paths[214](#653035_1_En_8_Chapter.xhtml#PB214)
*   Black-box models[243](#653035_1_En_8_Chapter.xhtml#PB243)
*   Breadth-First Search (BFS)[212](#653035_1_En_8_Chapter.xhtml#PB212), [216](#653035_1_En_8_Chapter.xhtml#PB216), [245](#653035_1_En_8_Chapter.xhtml#PB245), [250](#653035_1_En_8_Chapter.xhtml#PB250)
*   Brute force method[62](#653035_1_En_3_Chapter.xhtml#PB62)
*   BST
    *   SeeBinary search tree (BST)
*   Bubble Sort algorithm[22](#653035_1_En_2_Chapter.xhtml#PB22), [26](#653035_1_En_2_Chapter.xhtml#PB26)
*   Business trip[173](#653035_1_En_7_Chapter.xhtml#PB173)

## C

*   Caesar cipher[117](#653035_1_En_5_Chapter.xhtml#PB117), [119](#653035_1_En_5_Chapter.xhtml#PB119)
    *   implementation[118](#653035_1_En_5_Chapter.xhtml#PB118)
*   Cartesian system[144](#653035_1_En_6_Chapter.xhtml#PB144)
*   Chess[211](#653035_1_En_8_Chapter.xhtml#PB211)
    *   board[236](#653035_1_En_8_Chapter.xhtml#PB236)
    *   Eight Queens problem
        *   SeeEight Queens problem
    *   Knight’s Tour problem
        *   SeeKnight’s Tour problem
    *   minimum jumps for a Knight225, [227](#653035_1_En_8_Chapter.xhtml#PB227), [228](#653035_1_En_8_Chapter.xhtml#PB228)
    *   problems[211](#653035_1_En_8_Chapter.xhtml#PB211)
*   Chromosome[181](#653035_1_En_7_Chapter.xhtml#PB181)
*   CI/CD process
    *   SeeContinuous integration/continuous development (CI/CD) process
*   Commercial Forecasting[149](#653035_1_En_6_Chapter.xhtml#PB149)
*   construct_huffman_tree[85](#653035_1_En_3_Chapter.xhtml#PB85)
*   Continuous integration/continuous development (CI/CD) process[265](#Backmatter_001.xhtml#PB265)
*   Cryptosystem[125](#653035_1_En_5_Chapter.xhtml#PB125)
*   Cumulative energy[112](#653035_1_En_4_Chapter.xhtml#PB112)
*   Cumulative energy matrix[113](#653035_1_En_4_Chapter.xhtml#PB113)

## D

*   Depth-First Search (DFS)[212](#653035_1_En_8_Chapter.xhtml#PB212), [216](#653035_1_En_8_Chapter.xhtml#PB216), [220](#653035_1_En_8_Chapter.xhtml#PB220), [244](#653035_1_En_8_Chapter.xhtml#PB244), [250](#653035_1_En_8_Chapter.xhtml#PB250)
*   Desert Island Generator[137](#653035_1_En_6_Chapter.xhtml#PB137), [138](#653035_1_En_6_Chapter.xhtml#PB138)
*   DFS
    *   SeeDepth-First Search (DFS)
*   DFT matrix
    *   SeeDiscrete Fourier Transform (DFT) matrix
*   Dijkstra’s algorithm[204](#653035_1_En_7_Chapter.xhtml#PB204), [209](#653035_1_En_7_Chapter.xhtml#PB209)
*   Dirichlet distribution[147](#653035_1_En_6_Chapter.xhtml#PB147)
*   Discrete Fourier Transform (DFT) matrix[44](#653035_1_En_2_Chapter.xhtml#PB44)
*   Divide-and-conquer algorithm[19](#653035_1_En_2_Chapter.xhtml#PB19), [40](#653035_1_En_2_Chapter.xhtml#PB40)
    *   binary search[20](#653035_1_En_2_Chapter.xhtml#PB20), [21](#653035_1_En_2_Chapter.xhtml#PB21)
    *   Bubble Sort[22](#653035_1_En_2_Chapter.xhtml#PB22), [26](#653035_1_En_2_Chapter.xhtml#PB26)
    *   FFT algorithm[42–50](#653035_1_En_2_Chapter.xhtml#PB42)
    *   guess number[19](#653035_1_En_2_Chapter.xhtml#PB19), [20](#653035_1_En_2_Chapter.xhtml#PB20)
    *   Insertion Sort[22](#653035_1_En_2_Chapter.xhtml#PB22), [26](#653035_1_En_2_Chapter.xhtml#PB26)
    *   Merge Sort[24–26](#653035_1_En_2_Chapter.xhtml#PB24)
    *   multiplication, two positive integers[30–36](#653035_1_En_2_Chapter.xhtml#PB30)
    *   Quick Sort[26–29](#653035_1_En_2_Chapter.xhtml#PB26)
    *   Selection Sort[22](#653035_1_En_2_Chapter.xhtml#PB22), [26](#653035_1_En_2_Chapter.xhtml#PB26)
*   Dynamic programming (DP)[89](#653035_1_En_4_Chapter.xhtml#PB89), [102](#653035_1_En_4_Chapter.xhtml#PB102), [103](#653035_1_En_4_Chapter.xhtml#PB103), [115](#653035_1_En_4_Chapter.xhtml#PB115)
    *   and backtracking[109](#653035_1_En_4_Chapter.xhtml#PB109)
    *   character of string[100](#653035_1_En_4_Chapter.xhtml#PB100)
    *   characters[98](#653035_1_En_4_Chapter.xhtml#PB98)
    *   code implementation[101](#653035_1_En_4_Chapter.xhtml#PB101)
    *   common subsequence[99](#653035_1_En_4_Chapter.xhtml#PB99)
    *   knapsack problem[104](#653035_1_En_4_Chapter.xhtml#PB104), [105](#653035_1_En_4_Chapter.xhtml#PB105)
    *   one-dimensional table[107](#653035_1_En_4_Chapter.xhtml#PB107)
    *   subsequence and substring[97](#653035_1_En_4_Chapter.xhtml#PB97)
    *   table, maximum common substring[100](#653035_1_En_4_Chapter.xhtml#PB100)
    *   two-dimensional[106](#653035_1_En_4_Chapter.xhtml#PB106)

## E

*   Eight Queens problem
    *   add queens/positions[228](#653035_1_En_8_Chapter.xhtml#PB228), [229](#653035_1_En_8_Chapter.xhtml#PB229)
    *   find_all_solutions method[233](#653035_1_En_8_Chapter.xhtml#PB233)
    *   implementation, column indexes[233](#653035_1_En_8_Chapter.xhtml#PB233)
    *   improved code[235](#653035_1_En_8_Chapter.xhtml#PB235)
    *   initial attempt[230](#653035_1_En_8_Chapter.xhtml#PB230)
    *   N-ary tree[229](#653035_1_En_8_Chapter.xhtml#PB229), [232](#653035_1_En_8_Chapter.xhtml#PB232), [233](#653035_1_En_8_Chapter.xhtml#PB233)
    *   nodes[229](#653035_1_En_8_Chapter.xhtml#PB229)
    *   power[228](#653035_1_En_8_Chapter.xhtml#PB228)
    *   root_to_leaf_paths_n_ary_tree method[231](#653035_1_En_8_Chapter.xhtml#PB231)
    *   6×6 board[231](#653035_1_En_8_Chapter.xhtml#PB231)
    *   solution[232](#653035_1_En_8_Chapter.xhtml#PB232)
    *   TreeNode class[231](#653035_1_En_8_Chapter.xhtml#PB231), [233](#653035_1_En_8_Chapter.xhtml#PB233)
*   Euclid’s algorithm[128](#653035_1_En_5_Chapter.xhtml#PB128), [129](#653035_1_En_5_Chapter.xhtml#PB129)

## F

*   Fast Fourier Transform (FFT) algorithm[42](#653035_1_En_2_Chapter.xhtml#PB42), [44–47](#653035_1_En_2_Chapter.xhtml#PB44), 49
*   fast_modular_arithmetic method[132](#653035_1_En_5_Chapter.xhtml#PB132)
*   Fermat’s Little Theorem[117](#653035_1_En_5_Chapter.xhtml#PB117), [127](#653035_1_En_5_Chapter.xhtml#PB127)
*   FFT algorithm
    *   SeeFast Fourier Transform (FFT) algorithm
*   Fibonacci number[89](#653035_1_En_4_Chapter.xhtml#PB89), [92](#653035_1_En_4_Chapter.xhtml#PB92)
    *   calculation tree[91](#653035_1_En_4_Chapter.xhtml#PB91)
    *   design a solution[93](#653035_1_En_4_Chapter.xhtml#PB93)
    *   dynamic programming, an array[92](#653035_1_En_4_Chapter.xhtml#PB92)
    *   generic procedures[94](#653035_1_En_4_Chapter.xhtml#PB94)
    *   golden ratio[93](#653035_1_En_4_Chapter.xhtml#PB93)
    *   mathematical expression[93](#653035_1_En_4_Chapter.xhtml#PB93)
    *   mathematical formula[92](#653035_1_En_4_Chapter.xhtml#PB92)
    *   naïve approach[95](#653035_1_En_4_Chapter.xhtml#PB95)
    *   optimization[93](#653035_1_En_4_Chapter.xhtml#PB93)
    *   parameters[92](#653035_1_En_4_Chapter.xhtml#PB92)
    *   prefix sum[95](#653035_1_En_4_Chapter.xhtml#PB95)
    *   recursion[90](#653035_1_En_4_Chapter.xhtml#PB90)
    *   space[92](#653035_1_En_4_Chapter.xhtml#PB92)
    *   time and space[95](#653035_1_En_4_Chapter.xhtml#PB95)
*   Fibonacci problem[97](#653035_1_En_4_Chapter.xhtml#PB97)
*   Fibonacci sequence[90](#653035_1_En_4_Chapter.xhtml#PB90), [94](#653035_1_En_4_Chapter.xhtml#PB94)
*   FIFO
    *   SeeFirst In First Out (FIFO)
*   FILO
    *   SeeFirst In Last Out (FILO)
*   First In First Out (FIFO)[212](#653035_1_En_8_Chapter.xhtml#PB212)
*   First In Last Out (FILO)[212](#653035_1_En_8_Chapter.xhtml#PB212), [246](#653035_1_En_8_Chapter.xhtml#PB246)
*   Fourier coefficients[41](#653035_1_En_2_Chapter.xhtml#PB41), [42](#653035_1_En_2_Chapter.xhtml#PB42)
*   Fourier transform technique[46](#653035_1_En_2_Chapter.xhtml#PB46)
*   Fractal[6](#653035_1_En_1_Chapter.xhtml#PB6)

## G

*   Gaussian distribution[160](#653035_1_En_6_Chapter.xhtml#PB160)
*   Genetic algorithm (GA)[180](#653035_1_En_7_Chapter.xhtml#PB180), [204](#653035_1_En_7_Chapter.xhtml#PB204), [208](#653035_1_En_7_Chapter.xhtml#PB208)
*   Gradient Descent[195](#653035_1_En_7_Chapter.xhtml#PB195), [204](#653035_1_En_7_Chapter.xhtml#PB204), [209](#653035_1_En_7_Chapter.xhtml#PB209)
*   Greatest Common Divisor[121](#653035_1_En_5_Chapter.xhtml#PB121)
    *   integers[122](#653035_1_En_5_Chapter.xhtml#PB122)
*   Greedy Algorithm[53](#653035_1_En_3_Chapter.xhtml#PB53), [81](#653035_1_En_3_Chapter.xhtml#PB81), [103](#653035_1_En_4_Chapter.xhtml#PB103)
    *   to build TV towers[61–63](#653035_1_En_3_Chapter.xhtml#PB61)
    *   on class scheduling problem[55–57](#653035_1_En_3_Chapter.xhtml#PB55)
    *   on coin change problem[53–55](#653035_1_En_3_Chapter.xhtml#PB53)
    *   Huffman coding[81](#653035_1_En_3_Chapter.xhtml#PB81), [84–86](#653035_1_En_3_Chapter.xhtml#PB84)
    *   on jumping frog example[57–61](#653035_1_En_3_Chapter.xhtml#PB57)
    *   MST
        *   SeeMinimum spanning tree (MST

## H

*   Haversine formula[173](#653035_1_En_7_Chapter.xhtml#PB173), [186](#653035_1_En_7_Chapter.xhtml#PB186), 191, [194](#653035_1_En_7_Chapter.xhtml#PB194)
*   H-trees[6–8](#653035_1_En_1_Chapter.xhtml#PB6)
*   Huffman coding[81](#653035_1_En_3_Chapter.xhtml#PB81), [84–86](#653035_1_En_3_Chapter.xhtml#PB84), [244](#653035_1_En_8_Chapter.xhtml#PB244)
*   Huffman Tree[82–86](#653035_1_En_3_Chapter.xhtml#PB82)

## I, J

*   IFFT algorithm[44–46](#653035_1_En_2_Chapter.xhtml#PB44), [48](#653035_1_En_2_Chapter.xhtml#PB48)
*   Insertion Sort algorithm[22](#653035_1_En_2_Chapter.xhtml#PB22), [26](#653035_1_En_2_Chapter.xhtml#PB26)
*   Inverse Fourier transform[46](#653035_1_En_2_Chapter.xhtml#PB46)

## K

*   K-means clustering[204](#653035_1_En_7_Chapter.xhtml#PB204), [209](#653035_1_En_7_Chapter.xhtml#PB209)
    *   group the cities
        *   clusters[202](#653035_1_En_7_Chapter.xhtml#PB202)
        *   datapoints[199](#653035_1_En_7_Chapter.xhtml#PB199)
        *   elbow method[199](#653035_1_En_7_Chapter.xhtml#PB199), [202](#653035_1_En_7_Chapter.xhtml#PB202), [203](#653035_1_En_7_Chapter.xhtml#PB203)
        *   groups[203](#653035_1_En_7_Chapter.xhtml#PB203)
        *   implementation[199](#653035_1_En_7_Chapter.xhtml#PB199)
        *   limitations[203](#653035_1_En_7_Chapter.xhtml#PB203)
        *   optimal number[202](#653035_1_En_7_Chapter.xhtml#PB202)
        *   steps[199](#653035_1_En_7_Chapter.xhtml#PB199)
        *   WCSS distances[199](#653035_1_En_7_Chapter.xhtml#PB199)
*   Knapsack problem[106](#653035_1_En_4_Chapter.xhtml#PB106)
*   Knight’s Tour problem
    *   backtracking[221](#653035_1_En_8_Chapter.xhtml#PB221)
    *   3×3 board[218–220](#653035_1_En_8_Chapter.xhtml#PB218)
    *   5×5 board[222](#653035_1_En_8_Chapter.xhtml#PB222)
    *   8×8 board[223](#653035_1_En_8_Chapter.xhtml#PB223)
    *   Cartesian coordinates[218](#653035_1_En_8_Chapter.xhtml#PB218)
    *   DFS algorithm[220](#653035_1_En_8_Chapter.xhtml#PB220)
    *   implementation[221](#653035_1_En_8_Chapter.xhtml#PB221)
    *   improved code[224](#653035_1_En_8_Chapter.xhtml#PB224)
    *   knight jumping
        *   possible moves[223](#653035_1_En_8_Chapter.xhtml#PB223)
        *   possible square[222](#653035_1_En_8_Chapter.xhtml#PB222), [223](#653035_1_En_8_Chapter.xhtml#PB223)
        *   search tree[219](#653035_1_En_8_Chapter.xhtml#PB219), [220](#653035_1_En_8_Chapter.xhtml#PB220)
    *   moves[219](#653035_1_En_8_Chapter.xhtml#PB219)
    *   path of knight[218](#653035_1_En_8_Chapter.xhtml#PB218)
    *   stack data structure[221](#653035_1_En_8_Chapter.xhtml#PB221)
    *   visited variable[221](#653035_1_En_8_Chapter.xhtml#PB221)
    *   Warnsdorff’s algorithm[224](#653035_1_En_8_Chapter.xhtml#PB224)
*   Kruskal’s algorithm[66](#653035_1_En_3_Chapter.xhtml#PB66), [67](#653035_1_En_3_Chapter.xhtml#PB67), [74](#653035_1_En_3_Chapter.xhtml#PB74), 75, [77](#653035_1_En_3_Chapter.xhtml#PB77)

## L

*   Lambda function[256](#Backmatter_001.xhtml#PB256)
*   LCG
    *   SeeLinear Congruential Generator (LCG)
*   Linear Congruential Generator (LCG)[137](#653035_1_En_6_Chapter.xhtml#PB137)

## M

*   Manhattan Project[135](#653035_1_En_6_Chapter.xhtml#PB135)
*   Markov Chain Monte Carlo (MCMC)[156–158](#653035_1_En_6_Chapter.xhtml#PB156), [171](#653035_1_En_6_Chapter.xhtml#PB171)
*   matplotlib package[7](#653035_1_En_1_Chapter.xhtml#PB7)
*   Matrix operation[159](#653035_1_En_6_Chapter.xhtml#PB159)
*   Maximum reachable index[59–61](#653035_1_En_3_Chapter.xhtml#PB59)
*   Maze puzzle
    *   backtracking[246](#653035_1_En_8_Chapter.xhtml#PB246)
    *   moves[246](#653035_1_En_8_Chapter.xhtml#PB246)
    *   positions/levels[246](#653035_1_En_8_Chapter.xhtml#PB246)
    *   representation[245](#653035_1_En_8_Chapter.xhtml#PB245)
    *   requirements to solve[246](#653035_1_En_8_Chapter.xhtml#PB246)
    *   results[248](#653035_1_En_8_Chapter.xhtml#PB248)
    *   solving247
*   MCMC
    *   SeeMarkov Chain Monte Carlo (MCMC)
*   MCTS
    *   SeeMonte Carlo Tree Search (MCTS)
*   Merge Sort algorithm[24–26](#653035_1_En_2_Chapter.xhtml#PB24)
*   Metropolis algorithm[163](#653035_1_En_6_Chapter.xhtml#PB163)
*   Metropolis–Hastings (M–H) algorithm[135](#653035_1_En_6_Chapter.xhtml#PB135), [162–163](#653035_1_En_6_Chapter.xhtml#PB162), [171](#653035_1_En_6_Chapter.xhtml#PB171)
*   Mid-square method[136](#653035_1_En_6_Chapter.xhtml#PB136), [137](#653035_1_En_6_Chapter.xhtml#PB137)
*   Minimum spanning tree (MST)[65](#653035_1_En_3_Chapter.xhtml#PB65), [66](#653035_1_En_3_Chapter.xhtml#PB66), [76](#653035_1_En_3_Chapter.xhtml#PB76), [77](#653035_1_En_3_Chapter.xhtml#PB77)
    *   Kruskal’s algorithm[66–78](#653035_1_En_3_Chapter.xhtml#PB66)
    *   Prim’s algorithm[76–81](#653035_1_En_3_Chapter.xhtml#PB76)
*   Modulo operation[118](#653035_1_En_5_Chapter.xhtml#PB118)
*   Monte Carlo integration[150](#653035_1_En_6_Chapter.xhtml#PB150), 151, [153](#653035_1_En_6_Chapter.xhtml#PB153)
*   MonteCarloIntegration class[154](#653035_1_En_6_Chapter.xhtml#PB154)
*   Monte Carlo methods[135](#653035_1_En_6_Chapter.xhtml#PB135), [146](#653035_1_En_6_Chapter.xhtml#PB146), [152](#653035_1_En_6_Chapter.xhtml#PB152), [154](#653035_1_En_6_Chapter.xhtml#PB154), [165](#653035_1_En_6_Chapter.xhtml#PB165), [171](#653035_1_En_6_Chapter.xhtml#PB171)
*   Monte Carlo simulation[138](#653035_1_En_6_Chapter.xhtml#PB138), [144](#653035_1_En_6_Chapter.xhtml#PB144), [149](#653035_1_En_6_Chapter.xhtml#PB149), [167](#653035_1_En_6_Chapter.xhtml#PB167), [169](#653035_1_En_6_Chapter.xhtml#PB169)
*   MonteCarloTreeNode class262
*   Monte Carlo Tree Search (MCTS)[236](#653035_1_En_8_Chapter.xhtml#PB236), [250](#653035_1_En_8_Chapter.xhtml#PB250)
    *   algorithm[239](#653035_1_En_8_Chapter.xhtml#PB239), [248](#653035_1_En_8_Chapter.xhtml#PB248)
    *   code[240](#653035_1_En_8_Chapter.xhtml#PB240)
    *   exploration/exploitation[236](#653035_1_En_8_Chapter.xhtml#PB236)
    *   idea[236](#653035_1_En_8_Chapter.xhtml#PB236)
    *   initial state[237](#653035_1_En_8_Chapter.xhtml#PB237)
    *   iterations[237–239](#653035_1_En_8_Chapter.xhtml#PB237)
    *   new molecule[249](#653035_1_En_8_Chapter.xhtml#PB249), [250](#653035_1_En_8_Chapter.xhtml#PB250)
    *   novel molecules[250](#653035_1_En_8_Chapter.xhtml#PB250)
    *   random_roll_out_result method[240](#653035_1_En_8_Chapter.xhtml#PB240)
    *   traditional paradigm *vs*. inverse molecular design[248](#653035_1_En_8_Chapter.xhtml#PB248), [249](#653035_1_En_8_Chapter.xhtml#PB249)
    *   tree nodes[236](#653035_1_En_8_Chapter.xhtml#PB236)
    *   UCB1[236](#653035_1_En_8_Chapter.xhtml#PB236)
*   MST
    *   SeeMinimum spanning tree (MST)

## N

*   Naïve approach[31](#653035_1_En_2_Chapter.xhtml#PB31), [36](#653035_1_En_2_Chapter.xhtml#PB36), [38](#653035_1_En_2_Chapter.xhtml#PB38), [96](#653035_1_En_4_Chapter.xhtml#PB96)
*   N-ary tree
    *   applications[244](#653035_1_En_8_Chapter.xhtml#PB244)
    *   aspects[243](#653035_1_En_8_Chapter.xhtml#PB243)
    *   BFS[216](#653035_1_En_8_Chapter.xhtml#PB216)
    *   DFS[216](#653035_1_En_8_Chapter.xhtml#PB216)
    *   Eight Queens problem[229](#653035_1_En_8_Chapter.xhtml#PB229), [232](#653035_1_En_8_Chapter.xhtml#PB232), [233](#653035_1_En_8_Chapter.xhtml#PB233)
    *   generic form[215](#653035_1_En_8_Chapter.xhtml#PB215)
    *   level order traversal[217](#653035_1_En_8_Chapter.xhtml#PB217)
    *   root-to-leaf paths[217](#653035_1_En_8_Chapter.xhtml#PB217)
    *   tree node[215](#653035_1_En_8_Chapter.xhtml#PB215)
*   Nonnegative integer[3](#653035_1_En_1_Chapter.xhtml#PB3)
*   Numpy[111](#653035_1_En_4_Chapter.xhtml#PB111)
*   numpy.random module[148](#653035_1_En_6_Chapter.xhtml#PB148)
*   Nyquist frequency[47](#653035_1_En_2_Chapter.xhtml#PB47)

## O

*   Object-oriented programming[251](#Backmatter_001.xhtml#PB251)
*   Optimization techniques[204](#653035_1_En_7_Chapter.xhtml#PB204)
*   Ordinary differential equations (ODEs)[166](#653035_1_En_6_Chapter.xhtml#PB166)

## P

*   Pair distribution function (PDF) technique[46](#653035_1_En_2_Chapter.xhtml#PB46)
*   PDF technique
    *   SeePair distribution function (PDF) technique
*   PGP
    *   SeePretty Good Privacy (PGP)
*   Polynomial multiplication[36](#653035_1_En_2_Chapter.xhtml#PB36)
*   Pretty Good Privacy (PGP)[134](#653035_1_En_5_Chapter.xhtml#PB134)
*   Primality test[127](#653035_1_En_5_Chapter.xhtml#PB127)
*   Prime numbers[123–126](#653035_1_En_5_Chapter.xhtml#PB123), [130](#653035_1_En_5_Chapter.xhtml#PB130)
    *   integer[124](#653035_1_En_5_Chapter.xhtml#PB124)
    *   N-digit number[123](#653035_1_En_5_Chapter.xhtml#PB123)
*   Prim’s algorithm[76](#653035_1_En_3_Chapter.xhtml#PB76), 78, [80](#653035_1_En_3_Chapter.xhtml#PB80), [81](#653035_1_En_3_Chapter.xhtml#PB81)
*   Pseudorandom numbers (PRNs)[137](#653035_1_En_6_Chapter.xhtml#PB137), [138](#653035_1_En_6_Chapter.xhtml#PB138)
*   Python[138](#653035_1_En_6_Chapter.xhtml#PB138), [141](#653035_1_En_6_Chapter.xhtml#PB141), [251](#Backmatter_001.xhtml#PB251)
    *   classes
        *   binary tree node[259](#Backmatter_001.xhtml#PB259)
        *   class inheritance261
        *   MonteCarloTreeNode class262
        *   multiple inheritance[263](#Backmatter_001.xhtml#PB263)
        *   TreeNode class[259](#Backmatter_001.xhtml#PB259), 260
    *   code development[265](#Backmatter_001.xhtml#PB265), [266](#Backmatter_001.xhtml#PB266)
    *   create dictionary[255](#Backmatter_001.xhtml#PB255)
    *   data structures[251](#Backmatter_001.xhtml#PB251)
    *   data types[251](#Backmatter_001.xhtml#PB251)
    *   decorators[263](#Backmatter_001.xhtml#PB263)
    *   dictionary[252](#Backmatter_001.xhtml#PB252)
    *   enumerate function[254](#Backmatter_001.xhtml#PB254)
    *   environment setup[267](#Backmatter_002.xhtml#PB267), [268](#Backmatter_002.xhtml#PB268)
    *   even numbers[255](#Backmatter_001.xhtml#PB255)
    *   Fizzbuzz
        *   break statement[254](#Backmatter_001.xhtml#PB254)
        *   continue statement[254](#Backmatter_001.xhtml#PB254)
        *   for loop[253](#Backmatter_001.xhtml#PB253)
        *   while loop[254](#Backmatter_001.xhtml#PB254)
    *   functions[255–257](#Backmatter_001.xhtml#PB255)
    *   generators[257](#Backmatter_001.xhtml#PB257), [258](#Backmatter_001.xhtml#PB258)
    *   iterable[253](#Backmatter_001.xhtml#PB253)
    *   list[251](#Backmatter_001.xhtml#PB251), [252](#Backmatter_001.xhtml#PB252)
    *   logic expressions[253](#Backmatter_001.xhtml#PB253)
    *   magic functions[259](#Backmatter_001.xhtml#PB259)
    *   packages[256](#Backmatter_001.xhtml#PB256), [265](#Backmatter_001.xhtml#PB265)
    *   packages installation[267](#Backmatter_002.xhtml#PB267), [268](#Backmatter_002.xhtml#PB268)
    *   paradigms[251](#Backmatter_001.xhtml#PB251)
    *   set[252](#Backmatter_001.xhtml#PB252)
    *   tuple[252](#Backmatter_001.xhtml#PB252)
    *   type hints capability[265](#Backmatter_001.xhtml#PB265)

## Q

*   Quick Sort algorithm[26–29](#653035_1_En_2_Chapter.xhtml#PB26)

## R

*   Random numbers[127](#653035_1_En_5_Chapter.xhtml#PB127), [135–137](#653035_1_En_6_Chapter.xhtml#PB135)
    *   independence[140](#653035_1_En_6_Chapter.xhtml#PB140)
    *   LCG[137](#653035_1_En_6_Chapter.xhtml#PB137)
    *   mid-square method[136](#653035_1_En_6_Chapter.xhtml#PB136)
    *   Monte Carlo method[135](#653035_1_En_6_Chapter.xhtml#PB135)
    *   null hypothesis[139](#653035_1_En_6_Chapter.xhtml#PB139)
*   Recursion[1](#653035_1_En_1_Chapter.xhtml#PB1)
    *   algorithm[2](#653035_1_En_1_Chapter.xhtml#PB2)
    *   binary tree[12–16](#653035_1_En_1_Chapter.xhtml#PB12)
    *   call stack, factorial function[3](#653035_1_En_1_Chapter.xhtml#PB3)
    *   functions for sum of integers[4](#653035_1_En_1_Chapter.xhtml#PB4)
    *   to H-trees[6–8](#653035_1_En_1_Chapter.xhtml#PB6)
    *   implementation, factorial function[2](#653035_1_En_1_Chapter.xhtml#PB2)
    *   number of paths in grid[4–6](#653035_1_En_1_Chapter.xhtml#PB4)
    *   recursive code to solve the Tower of Hanoi[9–11](#653035_1_En_1_Chapter.xhtml#PB9)
*   RecursionError[3](#653035_1_En_1_Chapter.xhtml#PB3)
*   Repeated squaring method[128](#653035_1_En_5_Chapter.xhtml#PB128)
*   RSA algorithm[132](#653035_1_En_5_Chapter.xhtml#PB132), [134](#653035_1_En_5_Chapter.xhtml#PB134)
*   RSA Cryptosystem[117](#653035_1_En_5_Chapter.xhtml#PB117), [134](#653035_1_En_5_Chapter.xhtml#PB134)
*   rsa_decrypt method[132](#653035_1_En_5_Chapter.xhtml#PB132)
*   RSA public key Cryptosystem[120](#653035_1_En_5_Chapter.xhtml#PB120)

## S

*   SA
    *   SeeSimulated annealing (SA)
*   Seam Carving[110](#653035_1_En_4_Chapter.xhtml#PB110), [111](#653035_1_En_4_Chapter.xhtml#PB111)
*   SciPy’s quad method[152](#653035_1_En_6_Chapter.xhtml#PB152)
*   seam_carving function[113](#653035_1_En_4_Chapter.xhtml#PB113)
*   Secure Sockets Layer (SSL)[134](#653035_1_En_5_Chapter.xhtml#PB134)
*   Selection Sort algorithm[22](#653035_1_En_2_Chapter.xhtml#PB22), [26](#653035_1_En_2_Chapter.xhtml#PB26)
*   Sieve of Eratosthenes[125](#653035_1_En_5_Chapter.xhtml#PB125)
*   Simulated annealing (SA)[180](#653035_1_En_7_Chapter.xhtml#PB180), [204](#653035_1_En_7_Chapter.xhtml#PB204), [208](#653035_1_En_7_Chapter.xhtml#PB208)
*   SIT
    *   SeeSystem Integration Testing (SIT)
*   SSL
    *   SeeSecure Sockets Layer (SSL)
*   Statistical tests[142](#653035_1_En_6_Chapter.xhtml#PB142)
*   Stochastic Gradient Descent[204](#653035_1_En_7_Chapter.xhtml#PB204)
*   Sudoku
    *   backtracking[205](#653035_1_En_7_Chapter.xhtml#PB205)
    *   blocks[205](#653035_1_En_7_Chapter.xhtml#PB205)
    *   missing number[204](#653035_1_En_7_Chapter.xhtml#PB204)
    *   print_board function[205](#653035_1_En_7_Chapter.xhtml#PB205)
    *   SA[205](#653035_1_En_7_Chapter.xhtml#PB205)
    *   solving, SA206
    *   sophisticated cost function207
*   sum_n_integers(n)[3](#653035_1_En_1_Chapter.xhtml#PB3)
*   System Integration Testing (SIT)[266](#Backmatter_001.xhtml#PB266)

## T

*   Tower of Hanoi[9](#653035_1_En_1_Chapter.xhtml#PB9), [11](#653035_1_En_1_Chapter.xhtml#PB11)
*   Trapezoid Rule[150](#653035_1_En_6_Chapter.xhtml#PB150)
*   Traveling Salesman problem (TSP)
    *   Dijkstra’s algorithm[187](#653035_1_En_7_Chapter.xhtml#PB187)
        *   best route[189](#653035_1_En_7_Chapter.xhtml#PB189)
        *   BFS[189](#653035_1_En_7_Chapter.xhtml#PB189)
        *   distances dictionary[193](#653035_1_En_7_Chapter.xhtml#PB193)
        *   dynamic programming[190](#653035_1_En_7_Chapter.xhtml#PB190)
        *   graph191
        *   heap[192](#653035_1_En_7_Chapter.xhtml#PB192)
        *   limitations[190](#653035_1_En_7_Chapter.xhtml#PB190)
        *   local community[187](#653035_1_En_7_Chapter.xhtml#PB187), [188](#653035_1_En_7_Chapter.xhtml#PB188)
        *   Market/Park/Library[188–190](#653035_1_En_7_Chapter.xhtml#PB188)
        *   nodes[188](#653035_1_En_7_Chapter.xhtml#PB188)
        *   parent dictionary[192](#653035_1_En_7_Chapter.xhtml#PB192), [193](#653035_1_En_7_Chapter.xhtml#PB193)
        *   short-term incentive[189](#653035_1_En_7_Chapter.xhtml#PB189)
        *   US cities, shortest path[190](#653035_1_En_7_Chapter.xhtml#PB190), [193](#653035_1_En_7_Chapter.xhtml#PB193), [194](#653035_1_En_7_Chapter.xhtml#PB194)
        *   visited dictionary[192](#653035_1_En_7_Chapter.xhtml#PB192), [193](#653035_1_En_7_Chapter.xhtml#PB193)
    *   GA
        *   best route[186](#653035_1_En_7_Chapter.xhtml#PB186)
        *   brute force solution[183](#653035_1_En_7_Chapter.xhtml#PB183)
        *   chromosomes/parents[181](#653035_1_En_7_Chapter.xhtml#PB181)
        *   code[183](#653035_1_En_7_Chapter.xhtml#PB183)
        *   crossover[181](#653035_1_En_7_Chapter.xhtml#PB181), [182](#653035_1_En_7_Chapter.xhtml#PB182)
        *   mutation[182](#653035_1_En_7_Chapter.xhtml#PB182), [183](#653035_1_En_7_Chapter.xhtml#PB183)
        *   *vs*. SA[183](#653035_1_En_7_Chapter.xhtml#PB183)
        *   swapping[182](#653035_1_En_7_Chapter.xhtml#PB182)
    *   US cities[173](#653035_1_En_7_Chapter.xhtml#PB173), [174](#653035_1_En_7_Chapter.xhtml#PB174)
        *   accept it with a certain probability[177](#653035_1_En_7_Chapter.xhtml#PB177)
        *   best route[173](#653035_1_En_7_Chapter.xhtml#PB173), [175](#653035_1_En_7_Chapter.xhtml#PB175)
        *   brute force approach[175](#653035_1_En_7_Chapter.xhtml#PB175), [176](#653035_1_En_7_Chapter.xhtml#PB176)
        *   calculate_total_distance function[176](#653035_1_En_7_Chapter.xhtml#PB176)
        *   cooling process[180](#653035_1_En_7_Chapter.xhtml#PB180)
        *   distance map[187](#653035_1_En_7_Chapter.xhtml#PB187)
        *   distance, two cities[173](#653035_1_En_7_Chapter.xhtml#PB173)
        *   longitude and latitude[174](#653035_1_En_7_Chapter.xhtml#PB174)
        *   routes[187](#653035_1_En_7_Chapter.xhtml#PB187)
        *   shortest route[176](#653035_1_En_7_Chapter.xhtml#PB176)
        *   Simulated annealing (SA)[177](#653035_1_En_7_Chapter.xhtml#PB177), [180](#653035_1_En_7_Chapter.xhtml#PB180)
        *   solution[176](#653035_1_En_7_Chapter.xhtml#PB176), [177](#653035_1_En_7_Chapter.xhtml#PB177)
        *   total distance[176](#653035_1_En_7_Chapter.xhtml#PB176)
*   TSP
    *   SeeTraveling Salesman problem (TSP)
*   TreeNode class[259](#Backmatter_001.xhtml#PB259)

## U, V

*   UAT
    *   SeeUser Acceptance Testing (UAT)
*   UCB
    *   SeeUpper Confidence Bound (UCB)
*   UI design
    *   SeeUser Interface (UI) design
*   Union Find[69](#653035_1_En_3_Chapter.xhtml#PB69), [73–75](#653035_1_En_3_Chapter.xhtml#PB73)
*   Up and down test[140](#653035_1_En_6_Chapter.xhtml#PB140)
*   Upper Confidence Bound (UCB)[236](#653035_1_En_8_Chapter.xhtml#PB236)
*   User Acceptance Testing (UAT)[266](#Backmatter_001.xhtml#PB266)
*   User Interface (UI) design[19](#653035_1_En_2_Chapter.xhtml#PB19)

## W, X, Y, Z

*   Warehouse[194](#653035_1_En_7_Chapter.xhtml#PB194)
    *   Gradient Descent
        *   location[196](#653035_1_En_7_Chapter.xhtml#PB196), [198](#653035_1_En_7_Chapter.xhtml#PB198)
        *   optimization[195](#653035_1_En_7_Chapter.xhtml#PB195)
        *   steps[195](#653035_1_En_7_Chapter.xhtml#PB195)
        *   target function[196](#653035_1_En_7_Chapter.xhtml#PB196)
    *   target function[195](#653035_1_En_7_Chapter.xhtml#PB195)
*   Warnsdorff’s algorithm[224](#653035_1_En_8_Chapter.xhtml#PB224)
*   Wikipedia[173](#653035_1_En_7_Chapter.xhtml#PB173)