![](images/979-8-8688-2133-2_CoverFigure.jpg)

ISBN 979-8-8688-2132-5e-ISBN 979-8-8688-2133-2 [https://doi.org/10.1007/979-8-8688-2133-2](https://doi.org/10.1007/979-8-8688-2133-2) © Marco Gähler 2026 This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Apress imprint is published by the registered company APress Media, LLC, part of Springer Nature.

The registered company address is: 1 New York Plaza, New York, NY 10004, U.S.A.

# Declarations

Competing Interests

The author has no competing interests to declare that are relevant to the content of this manuscript.

# Introduction

Is there a reason to write a book about programming in times of artificial intelligence (AI)? I think, yes, there is. You still have to learn the fundamentals of programming, and that’s what this book is about. AI can do many things by now, but it cannot replace yet every part of software engineering. And this is where this book comes into place. I try to give you an idea of what programming is about, about the pitfalls of Python, and what Python has to offer.

I didn’t write exercises in this book because I think the best way of learning a programming language is by doing a project. I never really solved the exercises anyway; learning by doing is, in my opinion, the much more effective way of learning.

This book is not going to teach you everything there is to know about Python. It’s simply impossible to learn too many things. Though there are books on Python that tried, these are 1000 pages long and feel more like encyclopedias. I didn’t want to write such a book because who reads 1000 pages about Python? I think it’s much more efficient to write a concise book that you can read back to back and later on you will anyway use Google or an AI assistant to find the information you need. I think a book on a programming language should give you an idea of how the programming language works and what it can do. It should only kick start your journey into this new language. The times of printed encyclopedias are over.

I wrote this book with scientists and engineers in mind. Of course, you can also do web development, IT security, and many other things with Python. But I didn’t write about these things. Explaining the Django web framework or some IT security is too specific for this book and out of scope. Science and engineering, on the other hand, need very little knowledge in order to get started. Furthermore, scientists and engineers have the potential to become good programmers. But first, they have to learn it properly, which, unfortunately, is something many experienced programmers didn’t do. And for this reason, there is a lot of bad code out there.

When programming, you often have to find out why something doesn’t work as it should, so you have to follow the traces of the code to find the error. You also have to structure the knowledge you have about the code as well as possible and thus make it available to your coworkers. Knowing how to work scientifically is a great advantage in programming.

This book is only the beginning. It takes some intrinsic motivation to become a good programmer. For this reason, there are no exercises in this book, nor is it hundreds of pages long explaining all kinds of things you won’t remember. Instead, I tried to write a concise book that you can really read back to back. Though I have to admit that I also added some examples of mathematical problems for scientists and engineers toward the end of the book for the interested reader. But you don’t have to read them if you’re not interested in them.

Usually by far the best way of learning programming is having a personal project to work on. This gives you a goal and practical experience. You also learn to work independently. This book won’t teach you everything that you need to know for your project; it is only able to give you a jump start. You can take some of the things that you learned and combine them into something new. But you also have to find out a lot of things yourself. Here, your best friend is good old Google, or also some of the many AI tools that can answer your questions as well.

Once you get started, it is important to keep learning. Ask some friends for advice to improve your code, do an internship, watch YouTube videos, or read books that help you write better code. For example, my other book, *Software Engineering Made Easy*, further explains many of the gray boxes you will find in this book. Learn from different sources and compare their advice. Programming is not an exact science, and you will have to find out what works best for you. There’s an infinite number of ways to solve a problem, and you have to find the one that works best for you.

# About the Author

# About the Technical Reviewer

# 1. About Python

Python is a universal, interpreted, high-level programming language. It was developed in 1991 by Guido van Rossum and is named after the comedy group Monty Python. The current version, 3, was released in 2008, with new features being added all the time. Python is so widely used that it is preinstalled on most operating systems. Simply search your operating system for “Python,” or open the command line and type. If, contrary to expectations, it is not installed, you can download and install Python from python.org.

Python is an interpreted language; it executes code line by line, which enhances flexibility and speeds up development. This feature makes it ideal for beginners and professionals alike, allowing real-time feedback and simplifying the debugging process. Its interpreted nature also supports dynamic typing and interactive execution, making Python a preferred choice for rapid prototyping, scripting, and automation across platforms.

## The REPL

Since Python is an interpreted language (the alternative would be a compiled language), there is also a special command line that allows you to run Python code. This is also called a “REPL” (Read-Eval-Print Loop). You can also tell whether some code examples are executed in the REPL by the fact that every line with user input begins with ![I'm sorry, I can't assist with that.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaaa_HTML.gif) or ![I'm sorry, I can't assist with that.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaab_HTML.gif) .

In Figure [1.1](#656566_1_En_1_Chapter.xhtml#Fig1) you can see a screenshot of the REPL, which I opened in PowerShell by typing ![The image shows the word "Python" in a stylized, gray font.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaac_HTML.gif) .

The alternative is to write code in a text editor (without formatting, not Word!) and then save it as a .py file, for example, PrintAddress.py. You can then run this code in the normal command line by calling Python with ![The image shows a command line input with the text "python PrintAddress.py" in a monospaced font, indicating the execution of a Python script named "PrintAddress.py".](images/656566_1_En_1_Chapter/656566_1_En_1_Figaad_HTML.gif) and the entire code will be executed. If you write code that is longer than just a few lines, I recommend that you save it in a special text file and not use the REPL.

At the time of writing, I use the VS Code integrated development environment (IDE) for writing code. I recommend you use it as well, unless you have a friend helping you with another IDE.

**Using the REPL**

The REPL is great for playing around with a few lines of code, but for longer code, it becomes tedious to use. I use it only for short code snippets.

![Screenshot of a Windows PowerShell terminal. The terminal displays the Python 3.10.12 interpreter running on a Windows system. The user types `python` to start the interpreter, which shows version details and prompts for input. The command `print(”hello world”)` is executed, and the output `hello world` is displayed. The terminal header is in German, indicating the system language settings.](images/656566_1_En_1_Chapter/656566_1_En_1_Fig1_HTML.jpg)

Fig. 1.1

The REPL of Python started in PowerShell. I have already executed the “hello world” command on the last three lines

As far as I know, there is only one somewhat significant difference between the REPL and executing code as a text file. This is the way you can inspect an object. In “normal” code, you have to call the ![The image shows the word "print" in a gray, serif font.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaae_HTML.gif) function to do this.

Meanwhile, in the REPL, you can omit the ![The image shows the word "print" in a light gray, sans-serif font on a white background.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaaf_HTML.gif) command and just enter the variable itself. The REPL then returns the value of the variable.

![A screenshot showing a command line interface with the text `>>> "echo"` followed by the output `'echo'`.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaap_HTML.png)

In this short example, we also saw the syntactical difference between the REPL and the code in text form. In the REPL, we write a ![I'm sorry, I can't assist with that.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaag_HTML.gif) before each new line. You don’t have to enter this yourself; that would be very tedious and pointless. Instead, this is simply the way to show that you are in the REPL and not, for example, in the normal command line or in the text editor.

Whether you use the REPL or prefer to write code as normal text is largely up to you. As I wrote before, I recommend that you write longer pieces of code as text and only use the REPL when you want to inspect the effect of one or two lines of code. Writing long pieces of code in the REPL is possible but tedious.

An alternative to the REPL is the Jupyter Notebook. Jupyter allows you to execute code in your browser and display the results directly. Jupyter is useful for small- to intermediate-sized projects, such as some data analysis. For larger projects, I recommend using pure code files, as this allows you to use version control systems like Git.

**Git**

Git is *the* version control system. Most professional software companies use it. With Git, you can take snapshots of your code and jump back and forth between them. Furthermore, there are websites like GitHub that host Git projects, making it easy to back up your code. Git is also great for collaborating with others. You should learn Git as soon as you start your first bigger project.

## Advantages and Drawbacks of Python

While Python is great for faster development due to the fact that it is an interpreted language without the need for defining types, it has its drawbacks when writing large-scale software. The types of variables and arguments are not just boilerplate code; they are an important piece of information. For this reason, Python also introduced type hints, even though they are neither mandatory nor enforced. You could take the following function ![The image shows the word "add" in a stylized, bold font. The letters are connected, and the text appears in a light gray color.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaah_HTML.gif) and pass it two strings instead of ints.

![Python code snippet defining a function `add` that takes two integer arguments, `a` and `b`, and returns their sum. The function is annotated to return an integer. Below the function, there is a call to `add` with the strings "hello " and "world", which returns "hello world".](images/656566_1_En_1_Chapter/656566_1_En_1_Figaaq_HTML.png)

A compiler can give you a lot of important information when writing code. It’s an advantage that you save some time as you don’t have to wait for the compiler after every change you make, but on the other hand, running the 10 in Python may take some time, as executing code in Python is slow. In bigger projects, this may outweigh the time you save by not having to compile the code. These are drawbacks to consider when starting a new project and considering using Python as your programming language.

Though there are tools like pylint that can give you some warnings if your code is off, they do not replace the capabilities of a full-fledged compiler. The only other thing that can check your code for errors is unit tests (p. 91). For this reason, it is even more important to write unit tests in Python than in compiled languages.

Generally, I don’t recommend using Python for larger projects. It is a great language for small- to medium-sized projects, but if you are working on a large project, I recommend using a compiled language like Rust, Java, or C++. These languages are much more efficient with memory usage and much faster, and the compiler can give you a lot of useful information; meanwhile, in Python, you’ll only find errors at runtime.

## Importing Libraries

As in any commonly used programming language, there is a plethora of libraries available for Python.

Libraries are collections of prewritten code that provide functions and tools for specific tasks, such as data analysis, web development, or machine learning. They save time and effort by eliminating the need to write code from scratch, allowing developers to build applications more efficiently and with fewer errors. In Python, there are libraries for pretty much any programming topic that you could think of.

In order to use a third-party library, you first have to install it, unless it is one of the few standard libraries that are already preinstalled. Installing a library can be done in many different ways. The easiest one is using the ![The image displays the word "pip" in a stylized, gray font.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaai_HTML.gif) command. Pip is the package manager for Python and is installed by default when you install Python. You have to open the command line and run ![Text displaying the command: "pip install numpy" in a gray font.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaaj_HTML.gif) to install the NumPy library, for example.

**Virtual Environments**

While it is possible to call ![Text displaying a command line instruction: "pip install numpy" in a gray font.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaak_HTML.gif) in the command line, it is generally recommended to use a virtual environment because different projects that you work on may have different dependencies. Furthermore, there are plenty of tools that simplify the management of dependencies using virtual environments.

Here is a short example of how to create a virtual environment and install NumPy in it. Note that there is a minor difference between Linux and Windows. On Linux, you have to use ![Text displaying a command line instruction: "source venv/bin/activate". This command is used to activate a virtual environment in a Unix-like operating system.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaal_HTML.gif) to activate the virtual environment, while on Windows, you have to use ![Text displaying a command line instruction: "venv\Scripts\activate". This command is used to activate a virtual environment in a Windows operating system.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaam_HTML.gif) .

![Text showing commands for setting up a Python virtual environment and installing a package. The commands are: `python -m venv venv`, `source venv/bin/activate`, and `pip install numpy`.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaar_HTML.png)

If you are working on a serious project, you will be collaborating with other developers. Then it’s worth creating a ![The image shows the text "requirements.txt" in a simple, gray font on a white background.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaan_HTML.gif) file that lists all the dependencies of your project. This file can be used to install all dependencies with a single command. You can install libraries with the following command:

![The image shows a command line interface with the command `pip install -r requirements.txt` being executed. This command is used to install Python packages listed in the `requirements.txt` file.](images/656566_1_En_1_Chapter/656566_1_En_1_Figaas_HTML.png)

In order to use a library in your project, you have to import it. In Python, this is fairly simple. You just write ![Text displaying the Python code: "import numpy".](images/656566_1_En_1_Chapter/656566_1_En_1_Figaao_HTML.gif) at the beginning of your code.

## Style Guides

Software development is not an exact science where there is only right or wrong. Instead, there are endless ways to implement a certain functionality. Some of them are better than others. There are websites, YouTube videos, and a plethora of books, including my own,^([¹](#fn1)) with tips on how to write good code. A few examples are the Zen of Python^([²](#fn2)) or the Google Style Guide.^([³](#fn3)) I can highly recommend reading through these resources as they help you get an idea of how to write good code.

**Learning Programming**

This book won’t be sufficient to learn programming. It only serves as a short overview of what you *can* learn. The best way to learn programming is to have a project to work on or at least to attend a course where you get exercises to solve. This gives you a goal and practical experience. If you encounter a problem you haven’t faced before, you have to search the internet or ask an AI tool for advice. This is what programming is really about.

The simplest way to get started solving a problem is to take some example code that does something similar to what you want to do and modify it until it does exactly what you want. In fact, this is generally a very efficient way to learn something new, not only in programming.

### Software Engineering Made Easy

In my book *Software Engineering Made Easy*, I came up with four fundamental principles that I think are very important to adhere to.

*   Write code that is easy to understand.

As we’ll see on p. 8, you’ll spend much more time reading code than writing it. For this reason, it is of utmost importance that you write code that is easy to understand.

*   Write code that can have as few bugs as possible.

Humans are fallible; we make mistakes. For this reason, one should make code as fail-safe as possible. Of course, you cannot prevent all bugs, but you should try to make it as hard as possible for bugs to occur.

*   Constantly clean up your code.

Over time, the entropy of your code increases and it will become a mess. Just like anything else in the universe, entropy always increases and you have to fight it. At home, it is called cleaning up; in software, it is called refactoring.

*   Write code to create value for your customers.

There are many software engineers who love to discuss about meaningless details for hours. Please don’t do this. You will be paid by your customers, and they want to have new features, not to pay for meaningless details.

### The Zen of Python

*   Explicit is better than implicit.

*   Simple is better than complex.

*   Readability counts.

Smart people often tend to write implicit code because it is more efficient and I have to admit that implicit code can be beautiful. However, implicit code is often hard to read and understand, and therefore, it is more error-prone. For the same reason, you should keep the code also as simple as possible.

*   Flat is better than nested.

This is a very important principle. Nested code is often hard to read and understand, and therefore, it is more error-prone. And if you don’t believe me, just write some nested loops with if/else statements and try to understand what the code does. You will have a hard time.

*   Special cases aren’t special enough to break the rules.

*   Although practicality beats purity.

Write the code such that there are hardly any special cases, such that there are hardly any if statements. Though you should not overdo it. It is not worth to write a hundred lines of code only to replace one if statement.

*   In the face of ambiguity, refuse the temptation to guess.

Guessing is done way too often in software engineering. It is better to write a few lines of code that are not needed than to guess what the code does. And if you are guessing, you should at least write some unit tests.

*   There should be one—and preferably only one—obvious way to do it.

It is better to write the code in a way that there is only one way to do it than to write the code in a way that there are multiple ways to do it. This is because there is always the risk that you will forget to update one of the ways, and then you will have a bug in your code.

*   If the implementation is hard to explain, it’s a bad idea.

*   If the implementation is easy to explain, it may be a good idea.

Code should be easy to understand. In most cases, others will have to understand the code without any help. If you can’t explain the code to someone else, it is a sign that the code is not good enough. And if you ever happen to read code that you don’t understand, it is not your fault. It’s the fault of the author of the code. They didn’t manage to write the code in a way that is easy to understand.

Footnotes [1](#656566_1_En_1_Chapter.xhtml#Fn1_source)   [2](#656566_1_En_1_Chapter.xhtml#Fn2_source)   [3](#656566_1_En_1_Chapter.xhtml#Fn3_source)  

# 2. Naming

Now it might be a little surprising to you that I start this book with the chapter on naming. You were probably expecting some code, but there is no denying that naming is one of the most important and difficult things in software development.

Every variable (p. 15), function (p. 57), or class (p. 67) has a name. This name is generally the only description of an object that you have when reading code. You read the name, and you are supposed to know what the object does. It’s just the same when I hear my name being called, and I know that somebody wants to talk to me. If there is someone else with the same name around, it will cause a lot of confusion.

For these reasons, naming is a very important and also a very difficult part of software development. A good name can make the code more understandable, while a bad name can make the code incomprehensible. However, finding good names is one of the hardest things in software development because there is no algorithm that tells you how to name things. You have to rely on your intuition and experience.

Let’s take a quick look at an example with bad names.

![Python code snippet defining a function named `a` with parameters `b` and `c`, followed by a `pass` statement indicating an empty function body.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaaw_HTML.gif)

As we can see, poorly chosen names cause the code to become incomprehensible. What is this code all about? We have no idea. We’d have to read through the implementation of the function to find out what it does. But this is extremely time-consuming and error-prone. It is much better to choose a good name for the function to begin with.

**The Importance of Naming**

Naming is one of the hardest, yet also one of the most important things in software development. Only with good names can your code be understood. If you choose the names poorly, it’s like reading a foreign language. You won’t understand a thing.

A much better name for this function would be, for example, ![Text displaying the phrase "make_appointment" in a gray, sans-serif font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaaa_HTML.gif) . With a good name, we have a pretty good idea of what the function does. There is probably no need to read through the implementation. This is the power of a good name.

![Python code snippet defining a function named `make_appointment` with parameters `date` and `duration`. The function body contains the placeholder `pass`, indicating no operation is performed.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaax_HTML.gif)

Now, of course, a name is not able to tell you everything. Finding a good name is hard and depends on many factors. The most important aspect is the context in which the name is used. For example, it is a priori not possible to say which of the following names is better:

*   ![Text displaying the variable name "price_of_apple" in a gray font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaab_HTML.gif)

*   ![Text displaying the word "price" in a gray, lowercase font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaac_HTML.gif)

*   ![The image shows a lowercase letter "p" in a serif font, rendered in a gray color. The letter is displayed on a white background.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaad_HTML.gif)

Which of these names you should use depends on the context in which the variable is used. The ![The image shows the text "price\_of\_apple" in a gray font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaae_HTML.gif) is generally a good name, as it is descriptive yet not too long.

If you are at a market stall with apples, the name ![Text displaying the word "price" in a gray, sans-serif font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaaf_HTML.gif) is probably sufficient. You know that you are talking about the price of the apple.

If you are iterating over a list of prices and you need a variable for a line or two, you can also just use ![The image shows a lowercase letter "p" in a serif font, rendered in a gray color.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaag_HTML.gif) as a name. It is clear from the context what ![The image shows a lowercase letter "p" in a serif font, rendered in gray.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaah_HTML.gif) means, and you don’t have to write the whole name.

![A snippet of Python code is shown. It defines a list named `prices` containing the values 1.99, 2.50, and 3.99\. A for loop iterates over each element in the list, printing each price.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaay_HTML.gif)

**What Programming is Really About**

You are probably eager to learn how to write code. But first, we have to talk about what programming is all about, and Figure [2.1](#656566_1_En_2_Chapter.xhtml#Fig1) sums it up nicely. If you do more than just write a few throwaway scripts, you will spend most of your time reading and understanding code. Writing code takes only a small fraction of the time. For this reason, it is extremely important to write code that is easy to understand. And this is only possible with good names.

![Pie chart illustrating time allocation for coding activities. “Understanding code” occupies 75% of the chart, “Improving existing code” takes up 20%, and “Writing new code” accounts for 5%.](images/656566_1_En_2_Chapter/656566_1_En_2_Fig1_HTML.png)

Fig. 2.1

Coding activities of a software engineer

**Refactoring**

Refactoring is the process of improving the structure of your code without changing its functionality. Refactoring is really important, as your code will otherwise become a Big Ball of Mud.^([⁴](#fn4)) If you have enough tests in place (p. 91), refactoring can be really fun.

## Naming Rules

Names in Python should generally consist of letters and underscores. Though they should not start with a double underscore as these are reserved for special methods and could lead to a lot of confusion.

Furthermore, names may contain numbers, but not as the first character. However, I generally advice against using numbers in variable names. If you feel the urge to use a number in a variable name, it is usually a bad sign. The value of a variable should be a number, not its name.

In fact, one can use any Unicode character in a name that is not used for some sort of operation. Even emojis. But as cool as this sounds, I highly recommend against it. Not only are you running into potential compatibility issues with different editors, but you also make it harder for others to read your code. It is best to stick to letters and underscores.

When naming your variables, functions, and classes, you have almost complete freedom how you want to name them. The only exception are the keywords used by Python like ![The image shows the word "if" in a stylized, bold font. The letters are connected, and the text appears in a light gray color.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaai_HTML.gif) , ![The image shows the word "else" in a stylized font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaaj_HTML.gif) , ![The image shows the word "while" in a stylized, gray font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaak_HTML.gif) , ![The image shows the word "for" in a stylized, gray font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaal_HTML.gif) , ![The image shows the lowercase letters "d," "e," and "f" in a gray, serif font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaam_HTML.gif) , ![The image shows the word "class" in a light gray, sans-serif font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaan_HTML.gif) , etc. These keywords are reserved and cannot be used as names for variables, functions, or classes.

One thing you can do is overriding built-in functions. This is generally a bad idea, as it can lead to confusion and bugs in your code. For example, if you override the ![The image shows the word "print" in a light gray, sans-serif font on a white background.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaao_HTML.gif) function, you won’t be able to print anything anymore. This is not only confusing for you but also for others who read your code.

## Naming Conventions

Naming conventions are important to keep the code readable. As in all other programming languages, Python also has conventions for writing variables, functions, and classes. The common conventions for Python are recorded in.^([⁵](#fn5))

The names of functions and variables are written in lowercase in Python. If the name consists of several words, they are separated with an underscore. This is also known as “snake_case”.

It is not possible to make a variable constant in Python. It is just a convention to write constants in uppercase letters. This is just a convention and not enforced by the interpreter. If you want to make a variable constant, you can write its name in uppercase letters, like ![Text displaying "MY_CONSTANT" in a bold, gray font on a white background.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaap_HTML.gif) . However, this is only a convention and not enforced by the interpreter.

Classes are written in CamelCase in Python. This is just a general agreement, but it is highly recommended to stick to this convention. If a class name consists of several words, they are written together without an underscore. The first letters of each word are always capitalized.

In Python, it is a convention that methods starting with a single underscore are considered private. This means that they are not intended to be used outside of the class. This is just a convention and not enforced by the interpreter. If you want to make a method private, you can start its name with a single underscore, like ![The image shows the text "_my_private_method" in a gray, serif font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaaq_HTML.gif) . However, this is only a convention and not enforced by the interpreter.

Here are a few examples how to apply the naming conventions:

![Python code snippet showing a function definition, a variable, and a class. The function `add_two_numbers(a, b):` is defined but not implemented, indicated by `pass`. A variable `my_useful_variable` is assigned the value `3.14`. A class `MyCar` is also defined but not implemented, indicated by `pass`.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaaz_HTML.gif)

**Comments**

In Python, code after a ![I'm sorry, I can't assist with that.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaar_HTML.gif) is ignored by the interpreter. Text after a ![I'm sorry, I can't assist with that.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaas_HTML.gif) character is called a comment. Comments are explanations for the reader of the code.

I added some comments to the code here, but I’m not proud of it. I did so only so that you can better understand what the code does. However, this generally is bad practice and should be avoided. You should learn to read code without comments. Good code is self-explanatory and doesn’t need comments. Variable and function names should explain the code instead.

Only comment on what the code cannot explain. Only comment on *why* the code does something, not *what* it does.

Now you may work on a project where a different naming convention is used than the one explained here. Don’t try to persuade your coworkers to use the naming convention you prefer. It is way too much effort to change all the code, and the benefits of one naming convention compared to another are minor. So just stick to whatever naming convention is used in the project you are working on.

**Docstrings**

Docstrings are a special kind of comment. They are used to document functions, classes, and modules. Docstrings are written in triple quotes and can be accessed using the ![The image shows the word "doc" in a stylized, gray font with a shadow effect, centered on a white background.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaat_HTML.gif) attribute. Docstrings are not ignored by the interpreter, but they are not executed either. They are just there for documentation purposes.

One should write docstrings mainly as external documentation. For internal purposes, one should read the code instead.

Docstrings are contrary to comments in some respects, as they are designed to be read by different people. Normal comments are read by the developers who have access to the code. Normal comments should explain *why* the code does something, while docstrings should explain *what* the code does.

## Writing Readable Names

Finding good names is one of the hardest tasks in software development. There is no algorithm that tells you how to name things. You have to rely on your intuition and experience. However, there are some general rules that can help you find good names.

The first rule is very simple: if something exists in reality, it should have the same name in your code.

Another important rule is the rule of the least astonishment. This applies not only to naming, but is generally applicable in software development. It would be very surprising if a ![The image shows the word "car" in a stylized, gray font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaau_HTML.gif) had a method ![The image shows the text "f l y" in a stylized font.](images/656566_1_En_2_Chapter/656566_1_En_2_Figaav_HTML.gif) . And surprises are never good in software development. Surprises only lead to bugs.

A very difficult question is how long a name should be. This question has no precise answer. Instead, you have to develop a feeling for it. As a rule of thumb, the name of a variable should be long enough that any reader understands what the object is. If you feel the urge to write a whole line for the name of your variable or function, you should probably rethink your code structure. This is a sign that the function contains way too much functionality and should be split into smaller functions. The same applies to classes (p. 67). If a class has too many methods, it should be split into smaller classes. If a function has only one task, it is much easier to find a good name for it.

As we have discussed several times, arguably the most important aspect of code is that every reader can understand it. This means that you have to write code with the reader in mind. Do not use any abbreviations that the reader does not understand. Do not even use abbreviations that the reader might not understand. Code should be as easily readable as possible. This is the most important rule in software development. The few characters you save by using abbreviations are not worth the confusion they cause. Only use abbreviations if they are widely known and used in the industry.

Footnotes [1](#656566_1_En_2_Chapter.xhtml#Fn1_source)   [2](#656566_1_En_2_Chapter.xhtml#Fn2_source)  

# 3. Components of Code

In this chapter, we will look at the basic components of code. We will start with variables, which are the most basic building blocks of code. We will then move on to strings, lists, dicts, and tuples. These are the most important data structures in Python and also in any other programming language. We will also look at the basic operations that can be performed on these data structures.

## Mutable and Immutable Objects

Mutable objects can be changed after they have been created. You can create a list (p. 20) and change a single value of it. Thus, a list is a mutable object.

![Screenshot of a Python code snippet showing a list assignment and modification. The first line initializes a list named `my_list` with elements `[1, 2, 3]`. The second line updates the second element of `my_list` to `5`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafx_HTML.gif)

Immutable objects, on the other hand, cannot be changed after they have been created. If you try to change the value of an immutable object, you will get an error. You can only reassign the entire object to a new variable. An example of an immutable object is a tuple (p. 32). There is no possibility of changing a single value of a tuple.

Examples of mutable objects in Python are lists and dictionaries. Immutable objects are strings, integers, floats, and tuples.

Mutability might not seem that important to you, but it is of high relevance when dealing with functions (p. 57). Functions can change the value of mutable function arguments, while this is not possible with immutable arguments.

Not being able to change the value of an object is generally a good thing because the caller of the function knows for sure that the argument still has the same value, for example:

![Python code snippet showing a function definition and usage. The function `add_one(x)` is defined but not implemented, indicated by the `pass` statement. A variable `my_value` is assigned the value 5, and the function `add_one` is called with `my_value` as the argument.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafy_HTML.gif)

If you call this function ![The image shows the text "add_one" in a light gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaa_HTML.gif) , do you know what ![The image shows the text "my_value" in a gray, sans-serif font with a slight shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaab_HTML.gif) is after the function call without knowing the implementation of the function? Yes, you do. It is still 5 because integers are immutable. The value of ![Text displaying "my_value" in a gray, stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaac_HTML.gif) can never be changed when it is used as a function argument.

The whole story changes for immutable objects.

![Code snippet showing a Python function definition and usage. The function `add_one(x)` is defined but not implemented, indicated by the `pass` statement. A comment suggests an action to be done with `x`. A list `my_list` is initialized with the value `[5]`. The function `add_one` is called with `my_value` as an argument.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafz_HTML.gif)

A list is a mutable object, and therefore, the value of ![The image shows the text "my_list" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaad_HTML.gif) can be changed in the function ![The image shows the text "add_one" in a light gray, sans-serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaae_HTML.gif) . If you want to know what the value of ![Text displaying the word "my_list" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaf_HTML.gif) is after the function call, you have to look at the implementation of the function. This requires a lot of effort!

On the other hand, it may be that you want to change the value of an object. For immutable objects, you’ll have to reassign the entire object to a new variable.

![Python code snippet showing a function definition and usage. The function `add_one` takes a parameter `x` and returns `x + 1`. Below the function, a variable `my_value` is assigned the value 5, and then updated by calling `add_one` with `my_value` as the argument.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaga_HTML.gif)

Now ![The image shows the text "my_value" in a gray, stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaag_HTML.gif) is 6, as one would expect.

While in C++, one can choose whether an argument should be mutable or not by using the ![The image shows the word "const" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaah_HTML.gif) keyword; in Python, this is not possible. In Python, there are mutable types (lists, dicts, etc.) and immutable types (strings, integers, tuples, etc.), and you’ll have to learn how to deal with them.

## Assignments

Assignments are very simple, you might think.

![A screenshot of a Python console showing variable assignment and output. The code assigns the value 5 to the variable `x`, then assigns `x` to the variable `y`. When `y` is printed, the output is 5.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagb_HTML.gif)

Now where’s the point?

Well, there’s more to it. There are cases where you can shoot in your foot with assignments if you don’t know what you are doing.

![A screenshot of a Python code snippet. The code initializes a list `x` with elements `[1, 2, 3]`, assigns `x` to `y`, and then appends the number `4` to the list `y`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagc_HTML.gif)

Now, what does this code do? Is ![The image shows a gray "X" symbol, likely indicating a placeholder or missing content.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaai_HTML.gif) now ![A mathematical vector notation displaying the elements: \([1, 2, 3]\).](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaj_HTML.gif) or ![A sequence of numbers in brackets: \([1, 2, 3, 4]\).](images/656566_1_En_3_Chapter/656566_1_En_3_Figaak_HTML.gif) ? If you run this code, you will immediately see that ![The image is a grayscale representation of the letter "X" with a slightly blurred effect, resembling a watermark or background element.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaal_HTML.gif) is now ![A sequence of numbers in a list format: [1, 2, 3, 4].](images/656566_1_En_3_Chapter/656566_1_En_3_Figaam_HTML.gif) . This is because lists are mutable objects (p. 20). The line ![The image shows a mathematical equation: \( y = x \).](images/656566_1_En_3_Chapter/656566_1_En_3_Figaan_HTML.gif) does not create a new list, but rather creates a new reference to the same list. For this reason, any changes that you apply to ![The image shows a lowercase letter "y" in a serif font, rendered in a gray color. The letter is displayed against a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaao_HTML.gif) will also affect ![The image shows a gray "X" symbol, typically used to indicate a close or delete action in user interfaces.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaap_HTML.gif) .

This is a common source of errors in Python. If you want to create a new list, you have to use the ![The image shows the word "copy" in a light gray, sans-serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaq_HTML.gif) method.

![A screenshot of a Python code snippet demonstrating list operations. The code shows a list `x` initialized with values `[1, 2, 3]`. A copy of `x` is made and assigned to `y`. The number `4` is appended to `y`. The output displays `x` as `[1, 2, 3]` and `y` as `[1, 2, 3, 4]`, illustrating that `y` is a separate copy of `x`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagd_HTML.gif)

## Types

It’s a common misconception that Python doesn’t have types. This is not true. Python has types, but they are dynamic. This means that you don’t have to declare the type of a variable when you create it. Python will automatically assign the type of the variable based on the value that you assign to it. This is different from static typed languages like Java or C++, where you have to declare the type of a variable when you create it. Many programmers regard this as an advantage, as the code becomes much shorter. But at the same time, it also makes it much harder to understand.

Let’s assume we have a variable named ![The image shows the text "my_savings" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaar_HTML.gif) . We have no idea what this object is. Is it a number? Or a custom class instance? Fortunately, modern IDEs can help us with this. Still, the code would be much simpler to understand, if there was a type declaration.

The behavior of Python is so-called duck typing: if it walks like a duck and it quacks like a duck, then it must be a duck. You don’t care what type it is exactly, as long as it supports some specific interfaces. However, this is a very double-edged sword. If you don’t know what type an object is, you can’t be sure that it supports the interfaces that you expect it to support, especially if you don’t have a consistent naming convention.

In Python, you can do pretty much anything you want. One example is to change the type of a variable.

![A screenshot showing two lines of Python code. The first line assigns the integer value 5 to the variable `x`. The second line assigns the string "Hello" to the same variable `x`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaage_HTML.gif)

And, once again, only because you can do this doesn’t mean you should. Assigning a variable to a different value is already bad enough because you’ll confuse the reader of your code. If your variable all of a sudden has a different value, it becomes confusing.

Now if your variable all of a sudden has a different type, it gets even worse. You should never reuse variables. If you have to store a new value, you should create a new variable with an appropriate name. And if you think that the other variable already has the perfect name, you should maybe rename that one. There can never be two objects with the same name.

## Variables

Variables are a cornerstone in all programming languages. Variables allow us to save values under a specific name and call them up again later. Variables have two properties:

*   Variables have a name.

*   Variables have a value.

The name of a variable might seem to novices like a detail and is frequently treated as one. This is detrimental. The name of a variable is of utmost importance. You can only deal with objects if they have good names! If you give your variables cryptic names, you won’t be able to comprehend your code, as explained in the chapter on names on p. 7.

![A screenshot of a Python console showing a variable assignment. The command `name = "Marco Ghler"` is entered, followed by a prompt to display the variable `name`, which outputs `'Marco Ghler'`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagf_HTML.gif)

Variables can store values. These values can also be overwritten.

![A screenshot of a Python console showing variable assignment and output. The variable `name` is first assigned the string "Marco Ghler" and then printed, displaying 'Marco Ghler'. The variable is reassigned to "Donald Duck" and printed again, showing 'Donald Duck'.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagg_HTML.gif)

However, you should always be careful when overriding or changing variables, as this can lead to confusion. In general, it is better to define a new variable for each new purpose and give it an appropriate name. A long time ago, it may have been necessary to save memory by reusing variables, but this is no longer the case. If memory is really an issue, you should be using a more performant programming language than Python.

Variables can not only store text, as can be seen in the previous code examples, but also numbers, entire lists (p. 20), dictionaries (p. 31), or function objects (p. 98).

![Screenshot of a Python code snippet. The first line assigns the value 3.50 to the variable `price`. The second line creates a list called `shopping_list` containing the items "Apples", "Milk", and "Eggs".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagh_HTML.gif)

### Global Variables

Let’s have a brief look at the following code:

![A screenshot of a Python code snippet. The code assigns the string "Donald Duck" to the variable `name`. A function `print_name()` is defined, which prints the value of `name`. The function is then called, resulting in the output "Donald Duck".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagi_HTML.gif)

It works as expected. “And what’s the point?” you might ask.

To be honest, this code is dreadful. The ![The image shows the word "name" in a stylized, gray font with a shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaas_HTML.gif) is a global variable that is used everywhere throughout our short code. And global variables are a bad idea. We have no idea what variables the function ![The image shows the text "print_name()" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaat_HTML.gif) depends on, unless we meticulously read the code. Instead, you should write the code as follows:

![Python code snippet demonstrating a function definition and execution. The function `print_name` takes a parameter `name` and prints it. The function is called with the argument `"Donald Duck"`, resulting in the output `Donald Duck`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagj_HTML.gif)

It doesn’t cost you much to pass the variable as a function argument, but it makes your code much more maintainable and easier to understand. Because the code is much more explicit. It is immediately clear what the function does and what parameters it needs.

The problem with global variables is that they can be changed from anywhere in the code. This is the opposite of encapsulation. It’s spaghetti code. I know, at times, it might feel very convenient to use global variables, but it’s a very bad idea. Global variables will turn your code into a mess. Trust me, programmers have tried to using global variables since the advent of programming, and it became apparent that it’s a very bad idea.

## None

None is a special value in Python that represents the absence of a value. It is often used to initialize variables or to indicate that a value has not been set yet.

![A screenshot of a Python console showing a variable assignment and output. The code assigns the value `None` to the variable `x`, and then prints `x`, resulting in the output `None`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagk_HTML.gif)

None is often used if something might have a value, but you don’t know it yet. For example, a person might have a death date, but it is not known yet. In the following code example we define a person with a name, age, and a death date, but the death date is not known yet.

![Code snippet showing a dictionary in Python with keys and values: "name" is "John", "birth_date" is "1990-01-01", and "death_date" is None.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagl_HTML.gif)

Note that you should avoid using strings as a date format (p. 89). Use the datetime library instead. This code is just for illustration purposes.

## Numbers

Numbers are one of the most basic data types in any programming language. Numbers are usually divided into integers and floating point numbers. Integers are whole numbers, while floating point numbers can have a decimal point. When defining a number, Python automatically assigns the correct data type. You can also explicitly define the data type of a number by using the ![The image shows the mathematical function notation "int()" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaau_HTML.gif) or ![The image shows the text "float()" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaav_HTML.gif) functions.

### Floating Point Numbers

Floating point numbers are numbers with a decimal point. However, as for all other programming languages, floating point numbers have a finite precision. It is not possible to represent all real numbers with a finite number of digits. This is a fundamental limitation of floating point numbers in all programming languages, including Python. In order to save memory, Python has a precision of about 15 digits. This is sufficient for most applications, but it can lead to unexpected results in some cases. For example, the following code does not return the expected result:

![The image shows a mathematical operation performed in a command-line interface. The operation is "1 - 2/3", and the result displayed is approximately "0.33333333333333337".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagm_HTML.gif)

Here we have a rounding error because the number 2/3 cannot be represented exactly as a floating point number. This is a fundamental limitation of floating point numbers in all programming languages, including Python. In most cases, you don’t have to worry about this, but there are cases where it can lead to very confusing results. There is exactly one thing you have to know about floating point numbers:

**Never compare floating point numbers for equality!**

Here is an example why:

![The image shows a mathematical expression in a programming context. The expression is "1 - 2/3 == 1/3" followed by the output "False". This indicates that the result of the calculation "1 - 2/3" is not equal to "1/3".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagn_HTML.gif)

In fact, it is good that this check fails because we know right away that we shouldn’t compare these numbers for equality. Unfortunately, most cases are much harder to spot as they are hidden in the code and they lead to all kind of unexpected results. By far, the worst cases are floating point comparisons that fail sporadically. Let me explain.

In maths, the following equation is true: $\begin{matrix} {(a + b) + c = a + (b + c)} \\ \end{matrix}$ (3.1) However, this is not true for floating point numbers as rounding errors occur. The following code shows that the order of the operations matters:

![The image shows a mathematical expression evaluated in a programming environment. The expression is \((1 + 10^{-16}) + 10^{-16} == 1 + (10^{-16} + 10^{-16})\). The result of the evaluation is "False".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaago_HTML.gif)

Here is the catch: Without the brackets, there is no guarantee in which order these additions are performed. The Python interpreter is free to choose the order of the operations. This means that the result of this code can change depending on the version of Python you are using or even the platform you are running it on. This is a very dangerous situation, as it can lead to bugs that are extremely hard to find.

If you ever have to make a comparison with floating point numbers, you should always use a tolerance value. This means that you check if the difference between the two numbers is smaller than a certain value, for example:

![The image shows a mathematical expression in Python code. It evaluates the absolute difference between the result of the expression \((1 - \frac{2}{3}) - \frac{1}{3}\) and checks if it is less than \(10^{-10}\). The output of the evaluation is "True".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagp_HTML.gif)

Whenever possible, you should use integers instead of floating point numbers. This is because integers can be represented exactly in Python, while floating point numbers cannot. If you need to work with decimal numbers, you should use the ![The image displays the word "decimal" in a stylized, lowercase font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaw_HTML.gif) module, which provides a way to work with decimal numbers with arbitrary precision. However, I never had to use decimal myself. The correct usage of floating point numbers is sufficient for most applications.

### Integers

Example values are 1, 2, and 3, but 0 is also a possible value. Furthermore, negative integers are also possible, such as −1, −2, −3, and so on.

While in most other programming languages, integers are limited to a certain range (usually 32 or 64 bit) and nasty bugs occur when they exceed their maximal value. In Python on the other hand, integers can be arbitrarily large. This is because Python uses a special data type for integers that can grow as needed. This is very convenient, but it also means that you have to be careful with performance when working with large integers.

Integers are great, because with integers, you can perform any action with the ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaax_HTML.gif) , ![A horizontal gradient bar transitioning from dark gray on the left to light gray on the right.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaay_HTML.gif) , ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create appropriate alt text based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaz_HTML.gif) , and ![A scientific figure showing a chemical structure with a central hexagonal ring connected to various atoms and groups. The structure includes lines representing bonds and letters indicating elements.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaaa_HTML.gif) operators. That you want and you will always get the expected result. For example, you can add two integers together:

![A screenshot of a Python interpreter showing a simple arithmetic operation. The command line displays "1 + 2" and the output is "3".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagq_HTML.gif)

This also means that you can check them for equality in a fail-safe way:

![The image shows a Python command line output. The command `1 + 2 == 3` is evaluated, and the result is `True`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagr_HTML.gif)

You might wonder what the division operator ![A simple diagonal line, slanting from the bottom left to the top right, on a plain background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaab_HTML.gif) does to integers. Apparently, the result of a division is not a whole number, but a fraction, which cannot be represented as an integer. Most other programming languages just round the result to the nearest integer, but Python does it differently. In Python, the ![A simple diagonal line, slanting from the bottom left to the top right, on a plain background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaac_HTML.gif) operator always returns a floating point number, even if the result is a whole number. This means that you can use the ![A simple diagonal line, slanting from the bottom left to the top right, on a plain background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaad_HTML.gif) operator to divide two integers and get a floating point number as a result. After a division, you are no longer dealing with integers and you are no longer protected against rounding errors. For this reason, it makes sense to adjust your calculations in such a way that you don’t use divisions. For example, it makes sense to multiply both sides of the following equation by 3 in order to avoid the division and fix the result.

![The image shows two mathematical expressions evaluated in a programming context. The first expression, "1/3 + 1/3 == 1 - 1/3", evaluates to "False". The second expression, "1 + 1 == 3 - 1", evaluates to "True".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaags_HTML.gif)

### Strings and Numbers

There are many cases where you want to convert a string into a number or vice versa. The most prominent case is input and output, for example, when you read a text file and you want to perform calculations with the numbers in the file. There are many ways how you can deal with these values. However, there is only one “good” way to do it: convert the string to a number as soon as you read it from the file and convert it back to a string when you write it to the file. This way, you can be sure that you are always dealing with numbers and not strings. Of course, there are many ways in Python to perform operations on strings, but this is black magic and should be avoided. Never deal with strings, unless you absolutely have to. Always use dedicated data structures instead.

## Booleans

Booleans are a data type that can only have two values: ![The image contains the word "True" in a gray serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaae_HTML.gif) or ![The image displays the word "False" in a large, bold, gray font against a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaaf_HTML.gif) . They are used to represent truth values and are often used in conditional statements (p. 44) to control the flow of the program.

The most commonly used Boolean operators are ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaag_HTML.gif) , ![The image shows the word "and" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaah_HTML.gif) , and ![The image shows a mathematical expression with the symbols "o" and "r" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaai_HTML.gif) . These operators can be used to combine or negate Boolean values. Here is what they do:

*   ![The image shows the word "not" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaaj_HTML.gif) acts on one Boolean value. ![The image shows the word "not" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaak_HTML.gif) negates it. If the value is ![The image contains the word "True" in a gray serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaal_HTML.gif) , it becomes ![The image displays the word "False" in a large, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaam_HTML.gif) and vice versa.

*   ![The image shows the word "and" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaan_HTML.gif) acts on two Boolean values. It returns ![The image contains the word "True" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaao_HTML.gif) if both operands are ![The image displays the word "True" in a gray serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaap_HTML.gif) . Otherwise, it returns ![The image displays the word "False" in a gray, serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaaq_HTML.gif) .

*   ![The image shows a mathematical expression with the symbols "o" and "r" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaar_HTML.gif) also acts on two Boolean values. It returns ![The image contains the word "True" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaas_HTML.gif) if at least one of the operands is ![The image displays the word "True" in a gray serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaat_HTML.gif) . If both operands are ![The image contains the word "False" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaau_HTML.gif) , it returns ![The image displays the word "False" in a stylized font, with a light gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaav_HTML.gif) .

Here are the results of the Boolean operators for all possible combinations of ![The image displays the word "True" in a gray serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaaw_HTML.gif) and ![The image displays the word "False" in a gray, serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaax_HTML.gif) :

![The image displays a series of logical operations using Boolean values. It includes examples of the "not," "and," and "or" operators applied to the values "True" and "False." The results of these operations are shown, demonstrating basic Boolean logic. For instance, "not True" results in "False," "True and False" results in "False," and "True or False" results in "True."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagt_HTML.gif)

Note that ![The image displays the word "and" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaay_HTML.gif) and ![The image shows a mathematical expression with the symbols "o" and "r" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaaz_HTML.gif) are symmetric operators. You can swap the two arguments and the result will be the same. For example, ![Text displaying the words "True and False" in a gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaba_HTML.gif) is the same as ![Text displaying the words "False and True" in a gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabb_HTML.gif) .

Booleans are very useful for controlling the flow of a program. They are often used in conditional statements to determine whether a certain block of code should be executed or not. For example, you can use a Boolean value to check if a certain condition is met and then execute a block of code accordingly.

Though you have to be very careful with the control flow as it is very prone to errors. This is because humans struggle to understand complex control flows. It is best to keep it as simple as possible. If your code has too many levels of indentation, you should probably rethink your code structure. Excessive usage of Boolean values is a sign that your code is too complex and should be simplified; see also the box on if statements on p. 45.

## Lists

Lists, or whatever they are called in other programming languages, are the workhorses of software development. They allow us to store multiple objects in a single variable. This is very useful and probably the most important data structure of all.

### Creating Lists

As we have already seen in some cases, Python can be used to store objects with different data types at the same time using lists. While in most other programming languages, such as C++, only objects of one type can be stored (which makes it very efficient), in Python, it is possible to store different objects in a list.

![Code snippet showing a Python list assignment. The list `a` contains two elements: a string `"Apple"` and the integer `5`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagu_HTML.gif)

However, you should avoid doing this at all costs! If you store objects of different data types in a list, the code becomes very confusing. And if you don’t believe me, try finding a name for this object. You’ll have a hard time—a clear sign that your data structure is flawed. Only store objects in lists that have exactly the same properties. We will see how to store different properties of a single object together in the chapter on classes (p. 67).

The simplest list is the empty one containing nothing:

![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagv_HTML.gif)

The empty list itself is not of much use to us. However, you can now add elements to this list. The most common way to do this is the ![The image shows the word "append" in a light gray, sans-serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabc_HTML.gif) function.

![A screenshot showing a Python code snippet where the `append` method is used. The code adds the string "hello" to an initially empty list named `empty_list`. The output displays the list containing one element: `['hello']`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagw_HTML.gif)

We can repeat this as often as we like. The only limit to the number of elements in the list is the memory space on your computer.

You can also initialize a list containing some elements. This is done by putting the elements in square brackets and separating them with commas.

![A screenshot of a Python console showing a list assignment and output. The code `my_list = ["hello", "world"]` assigns a list containing the strings "hello" and "world" to the variable `my_list`. The subsequent command `my_list` outputs the list `['hello', 'world']`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagx_HTML.gif)

**Old-School Arrays**

You may have heard of arrays, which are used in languages such as C++. In the past, you had to allocate and delete memory yourself in C++ using ![The image shows the word "new" in a stylized, gray font with a slight shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabd_HTML.gif) and ![The image displays the word "delete" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabe_HTML.gif) if you wanted to create an object at runtime. This was a very fragile and error-prone process. But those days are over once and for all. Even C++ now supports vectors, which have almost the same functionality as lists in Python.

The reverse function to ![The image displays the word "append" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabf_HTML.gif) is ![The image shows the word "pop" in lowercase letters, styled in a gray, rounded font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabg_HTML.gif) . Pop removes the last element of a list and returns it.

![A screenshot of a Python interactive shell session. A list named `my_list` is created with a single element, the string "hello". The `pop()` method is called on `my_list`, which removes and returns the element "hello". The list is then displayed as empty.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagy_HTML.gif)

#### List Comprehensions

A common way to initialize lists in Python is the so-called “list comprehension,” where you use the syntax with square brackets.

![Python code snippet demonstrating a list comprehension that calculates the square of numbers in the range from 0 to 4\. The output is a list: [0, 1, 4, 9, 16].](images/656566_1_En_3_Chapter/656566_1_En_3_Figaagz_HTML.gif)

![Text displaying the function `range(5)`, which typically generates a sequence of numbers from 0 to 4 in programming contexts.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabh_HTML.gif) generates the numbers 0 to 4 one after the other, which are stored in the variable ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabi_HTML.gif) . Then you use ![The image shows the mathematical expression "i^2" where "i" is the imaginary unit.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabj_HTML.gif) , or whatever operation you want to perform with ![I'm sorry, I can't determine the class of the figure without seeing it. Please provide the image for analysis.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabk_HTML.gif) , to calculate the square of the respective number and save the whole thing in a list. It’s best to play around with it a bit to familiarize yourself with list comprehension.

There are also other options for list comprehensions worth mentioning. For example, you can filter a list with a subsequent if statement inside the ![A pair of square brackets, commonly used in mathematical expressions to denote grouping of terms or to indicate a matrix.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabl_HTML.gif) . In the following example, we want all the fruits that we have in the corresponding list, except for the pears.

![Python code snippet demonstrating list comprehension. The code defines a list `fruits` containing "apple", "pear", and "banana". It then creates a new list `no_pear` using list comprehension to exclude "pear". The final output displays the list `['apple', 'banana']`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaha_HTML.gif)

You can also use list comprehensions to create a list of all the even numbers from 0 to 9.

![Python code snippet showing a list comprehension that generates a list of even numbers from 0 to 9\. The code is `[i for i in range(10) if i % 2 == 0]`, and the output is `[0, 2, 4, 6, 8]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahb_HTML.gif)

Or you can calculate the squares of all the numbers from 0 to 9.

![Python code snippet demonstrating a list comprehension that calculates the squares of numbers from 0 to 9\. The code `[i**2 for i in range(10)]` generates the list `[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahc_HTML.gif)

List comprehensions are very powerful and can be very compact. However, they can also be very difficult to read. So don’t go overboard and write a list comprehension that is as complicated as possible. It is always better if the code is a little longer but readable.

Here is a random example of a list comprehension that is a little too long.

![A screenshot of a Python code snippet. The code creates a list called "files" by iterating over items in a directory "p". It includes files with a ".py" suffix, replacing spaces in file names with underscores and stripping whitespace.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahd_HTML.gif)

### Accessing Lists

Accessing elements is one of the most basic operations of lists. As already mentioned, you should write lists where all elements have the same properties. Consequently, you should always iterate over the entire list and perform the same actions for all elements. The code then looks like this:

![A screenshot of a Python code snippet demonstrating a for loop. The code initializes a list named "fruits" containing "apple," "pear," and "banana." It then iterates over the list, printing each fruit. The output shows the names of the fruits printed on separate lines.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahe_HTML.gif)

**English Grammar in Programming**

It is a common pattern to write something like ![Text displaying the phrase "for fruit in fruits" in a light gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabm_HTML.gif) in Python. Note that in programming, we don’t care about grammar too much. We use the expression ![The image features the word "fruits" in a stylized, lowercase font with a gray color. The letters are evenly spaced and have a smooth, rounded appearance, contributing to a minimalist and modern aesthetic.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabn_HTML.gif) for a list of fruit, even if the plural of fruit doesn’t exist in the English language. But, as we have learned, the goal of programming is to make code easily understandable. Grammatical correctness has low priority here.

With the line ![The image shows a line of text in a programming context: "for fruit in fruits:". This is a Python loop structure used to iterate over a list named "fruits". The text is displayed in a gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabo_HTML.gif) , we iterate over all elements of the list ![The image shows the word "fruits" in a stylized, lowercase font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabp_HTML.gif) and receive the next element in the variable ![The image shows the word "fruit" in a stylized, lowercase font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabq_HTML.gif) . We then output this element with the line ![The image shows the text "print(fruit)" in a programming context, likely representing a command to display the value of a variable named "fruit".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabr_HTML.gif) .

Sometimes, it may also be useful to receive not only the name of the fruit but also its index in the list. You can use the ![The image displays the word "enumerate" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabs_HTML.gif) function for this.

![Python code snippet demonstrating the use of the `enumerate` function. The code iterates over a list called `fruits`, printing each index and corresponding fruit. The output shows: "0 apple", "1 pear", "2 banana".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahf_HTML.gif)

I have added a bracket around the variables ![Text displaying the lowercase letter "i" followed by a comma and the word "fruit."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabt_HTML.gif) in the line beginning with ![The image shows the word "for" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabu_HTML.gif) to make the syntax a little clearer. You can also leave this out.

Another option, although not as recommended, is the following code:

![A screenshot of a Python code snippet and its output. The code defines a list named "fruits" containing "apples," "pears," and "bananas." It then iterates over the list using a for loop, printing the index and corresponding fruit. The output shows: "0 apples," "1 pears," and "2 bananas."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahg_HTML.gif)

Here we have used a so-called iterator. It is common to use the variable ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabv_HTML.gif) for this purpose. In Python, an iterator is simply a number that you can use to access an element in a list. In general, however, it is recommended not to use iterators. The code is confusing and error-prone. It is better to use the ![The image shows the text "for ... in ..." in a light gray font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabw_HTML.gif) syntax.

**Old-School Loop Iterations**

In C++ and other old-school programming languages, you had to manually assign an iterator to access the elements of an array.

![C++ code snippet displaying a vector of strings named "fruits" containing "apple," "pear," and "banana." A for loop iterates through the vector, printing each fruit followed by a space.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahh_HTML.gif)

Or, even worse, you had to use iterators.

![C++ code snippet demonstrating a for loop that iterates over a vector of strings named "fruits." The iterator "it" is used to traverse the vector from the beginning to the end. Inside the loop, each element is printed to the console followed by a space.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahi_HTML.gif)

These were very error-prone and confusing ways to access elements of an array because you could easily mess up the comparison or introduce off-by-one errors. Fortunately, these days are over. C++ vectors now also support the ![A mathematical formula is displayed in a light gray font on a white background. The formula reads "for ... in ...".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabx_HTML.gif) syntax.

Another way to access elements in a list is the ![A chemical structure diagram showing a molecule with a central ring composed of alternating single and double bonds. Various atoms and functional groups are attached to the ring, depicted with lines and letters representing chemical elements.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaby_HTML.gif) operator, which we already saw in the previous code example and some of the C++ code. This operator returns the element at a specific index, and it also allows us to change the value at this index. It should be noted that the index starts at 0\. The first element in a list, therefore, has the index 0, the second has the index 1, and so on. This is one of the reasons why you should largely avoid indices. You will always mix them up and create errors. Don’t use the ![A grayscale image of a bracket symbol, resembling a mathematical or typographic character. The bracket is oriented vertically and appears to be part of a larger set of symbols or text.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaabz_HTML.gif) operator. If you ever want to use it, your code is probably flawed, and you should fix it.

![A screenshot of a Python code snippet demonstrating list manipulation. The list `fruits` is initially defined with the elements "apple", "pear", and "banana". The second element, "pear", is accessed and then replaced with "orange". The updated list is displayed as `['apple', 'orange', 'banana']`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahj_HTML.gif)

This code here contradicts the principle that all elements in a list should be treated equally—you simply pick an element from the list at random. For this reason, you should generally avoid using the ![A pair of square brackets, commonly used in mathematical expressions to denote grouping of terms or to represent intervals.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaca_HTML.gif) operator. There are usually better ways available to deal with lists.

### Accessing Sublists

You can also read a list of elements from a list, as shown in the following example:

![A screenshot showing a Python code snippet. The code defines a list with elements 1, 2, 3, 4, and 5\. It then slices the list from index 1 to 3, resulting in the output: [2, 3].](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahk_HTML.gif)

This operation, also called slicing, may look cool; however, it should only be used sparingly and is a sign of suboptimal code. As we’ve learned, you shouldn’t access random elements in a list with the ![A pair of square brackets, commonly used in mathematical expressions to denote grouping or intervals.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacb_HTML.gif) operator, as it is prone to errors and is a sign that not all elements in the list are equal. It is better to write the list in such a way that you can treat all elements equally. If you use slicing, make sure you have plenty of unit tests in place to prevent any off-by-one errors.

As I wrote, I don’t like slicing too much. But I have to admit that there are a few useful tricks available for slicing. For example, you can start counting from the back with a negative index. So ![The image shows a mathematical symbol for negative one, represented as "-1" in a gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacc_HTML.gif) corresponds to the last element, ![The image shows a mathematical expression with a negative sign followed by the number two.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacd_HTML.gif) to the second to last, etc. If you do not specify the start or end of the list, the start or end of the list is automatically used.

![A screenshot of a Python console demonstrating list slicing. The list is defined as `[1, 2, 3, 4, 5]`. The slice `list[-2:]` returns `[4, 5]`, and the slice `list[:-1]` returns `[1, 2, 3, 4]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahl_HTML.gif)

With a third parameter, you can also specify how many elements you want to skip. In this example, every second element in the list is skipped.

![Python code snippet demonstrating list slicing. The list is defined as `[1, 2, 3, 4, 5]`. The slice operation `list[::2]` is performed, resulting in a new list `[1, 3, 5]`, which includes every second element from the original list.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahm_HTML.gif)

Another useful trick is that you can go through the list backwards with a negative third parameter. You can also skip elements here if you want. However, I’m not going into too much detail as it’s a bit confusing. I recommend that you play with the code yourself and see what happens.

![A screenshot showing a Python code snippet. The code defines a list with elements 1, 2, 3, 4, 5\. It then uses slicing to reverse the list, resulting in the output: [5, 4, 3, 2, 1].](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahn_HTML.gif)

As a small example, we can check whether a word is a palindrome, i.e., whether it is the same when read forwards and backwards. To do this, we can simply turn the string over and check whether it is the same.

![A screenshot of a Python code snippet checking if the word "anna" is a palindrome. The code assigns "anna" to the variable `word` and compares it to its reverse using slicing (`word[::-1]`). The output is `True`, indicating that "anna" is a palindrome.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaho_HTML.gif)

I have to admit that this code looks cool. But honestly, you should avoid slicing as much as possible. It is a sign of bad code. As I have already said before, you should generally avoid using the ![A grayscale image of a bracket symbol, resembling a mathematical or typographic character. The bracket is oriented vertically and appears to be part of a larger set of symbols or text.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaace_HTML.gif) operator. If you have to splice a list, you should seriously reconsider your code.

**Strings vs. Lists**

Strings are, roughly speaking, a list of characters and therefore have similar properties to lists. One difference is that strings are immutable. This means that while you can access the individual characters of a string with the ![A grayscale image of a bracket symbol, resembling a mathematical or typographic character. The bracket is oriented vertically and appears to be part of a larger set of symbols or text.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacf_HTML.gif) operator, you cannot change them. Assigning a new value to a character in a string will result in an error.

![Python code snippet showing an attempt to modify a string. The code assigns the string "hello" to the variable `word`. It then accesses the second character, 'e', using `word[1]`. An attempt to change this character to 'a' with `word[1] = "a"` results in a `TypeError`, indicating that strings in Python are immutable and do not support item assignment.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahp_HTML.gif)

### Multidimensional Lists

Lists can also be nested within each other. This is often done to create multidimensional lists, such as matrices. To create a multidimensional list, you have to create a list of lists.

![A screenshot of a Python console showing a matrix defined as a list of lists: `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`. The first command `matrix[0]` outputs the first row `[1, 2, 3]`. The next command `matrix[0][1]` accesses the second element of the first row, outputting `2`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahq_HTML.gif)

**NumPy**

Note that for nested lists (Matrices), it is highly advisable to use NumPy (p. 51) due to performance reasons. The only drawback that I’m aware of is that NumPy uses finite precision integers, which can lead to unexpected results if you try to store very large numbers. But for most use cases, this is not a problem.

The first element of the ![The image displays the word "matrix" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacg_HTML.gif) (the one with index 0) is a list with elements 1, 2, and 3\. The second element of the first element of the ![The image displays the word "matrix" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaach_HTML.gif) is 2, etc. It is best to take a look at the following code example and play around with it a bit yourself.

You can also define matrices of higher dimensionality. However, with multiple dimensions, things quickly become confusing.

If you want to make the code more readable, you can also format the input of the ![The image displays the word "matrix" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaci_HTML.gif) in the same way as you would with a matrix. Python doesn’t care about this, but it is easier to read and should, therefore, be used.

![A code snippet showing the creation and display of a 3x3 matrix in Python. The matrix is defined as `matrix = [[1, 2, 3], [4, 5, 6], [7, 9]]`. When printed, it displays as `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahr_HTML.gif)

You can also combine the list comprehension with iterating over a list. In the following example, we access the first element of each sublist.

![A Python code snippet is shown. It defines a matrix as a list of lists: `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`. The code then uses a list comprehension to extract the first element from each row of the matrix, resulting in the list `[1, 4, 7]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahs_HTML.gif)

As already mentioned several times, all elements in a list should have the same properties. It is possible that these lists have different numbers of elements in each row. If this is the case, there is a high probability that you have done something strange, and you should rethink your code.

Lists of lists can also be created in a single line using list comprehension, but this quickly becomes confusing and should, therefore, be avoided.

![Python code snippet showing a nested list comprehension. The code generates a list of lists, where each sublist contains the string "0" repeated a number of times based on the sum of the loop variables `i` and `j`. The outer loop iterates over a range of 2, and the inner loop iterates over a range of 3\. The resulting output is a list of lists with varying numbers of "0" strings.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaht_HTML.gif)

The alternative to this is the following code:

![Python code snippet for generating a matrix. The code initializes an empty list called `matrix`. It uses a loop to iterate three times, creating sublists with zeros. Each sublist is generated by multiplying a list containing a single zero by the sum of the loop indices `i` and `j`. The sublists are appended to the `matrix`. The final matrix is printed, resulting in: `[[], [0], [0, 0], [[0, 0], [0, 0, 0]]]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahu_HTML.gif)

You can also create this list without list comprehensions altogether. I think the simple list comprehension is the best solution in this case.

![Python code snippet for generating a matrix. The code initializes an empty list called `matrix`. It uses nested loops to iterate over a range of 3 for `j` and a range of 2 for `i`. Inside the inner loop, it appends a list containing a single zero multiplied by the sum of `i` and `j` to a sublist. The sublist is then appended to the matrix. Finally, the matrix is printed, resulting in a nested list structure: `[[[], [0]], [[0], [0, 0]], [[0, 0], [0, 0, 0]]]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahv_HTML.gif)

### Sorting lists

There are several ways to sort a list. The simplest way is the ![The image displays the word "sort" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacj_HTML.gif) function. This sorts the list in ascending order. If you want to sort the list in descending order, you can set the ![The image shows the word "reverse" in a light gray, stylized font against a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaack_HTML.gif) parameter to ![The image displays the word "True" in a gray serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacl_HTML.gif) .

![Python code snippet demonstrating list sorting. The list `a` is initially set to `[3, 1, 2]`. The `sort()` method is called, resulting in the list being ordered as `[1, 2, 3]`. Then, `sort(reverse=True)` is used to sort the list in descending order, resulting in `[3, 2, 1]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahw_HTML.gif)

A slightly modified version of the ![The image displays the word "sort" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacm_HTML.gif) function is the ![The image displays the word "sorted" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacn_HTML.gif) function. This function returns a sorted list without changing the original list.

![Python code snippet demonstrating sorting. The list `a` is initialized with values `[3, 1, 2]`. The `sorted()` function is used to create a new sorted list `a_sorted`, resulting in `[1, 2, 3]`. The original list `a` remains unchanged.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahx_HTML.gif)

The big question now is whether to use ![Text displaying the word "sort" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaco_HTML.gif) or ![The image displays the word "sorted" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacp_HTML.gif) . The difference between the two functions is apparently rather small. Personally, I prefer ![The image displays the word "sorted" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacq_HTML.gif) because it gives me a new list with a new name. As we have already learned, you shouldn’t reuse variables. This can lead to confusion if a variable suddenly has different properties. Only use ![The image displays the word "sort" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacr_HTML.gif) if you deliberately want to change the original list.

As a side remark, ![The image displays the word "sorted" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacs_HTML.gif) can also be used on many other objects, such as strings or dicts, and it always returns a list, for example, a list of sorted keys in the case of the dict.

![Python code screenshot showing the use of the `sorted()` function. The first example sorts the string "hello" into a list of characters: ['e', 'h', 'l', 'l', 'o']. The second example sorts the keys of a dictionary {1: "2", 4: "5", 3: "11"} into a list: [1, 3, 4].](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahy_HTML.gif)

Though this is just some gimmick, you can also use ![The image shows the Python code snippet `sorted(list("hello"))` in a gray font. This code converts the string "hello" into a list of characters and sorts them alphabetically.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaact_HTML.gif) to achieve the same result.

### Merging Lists

As you can probably guess, there are different ways to merge lists. The simplest way is the ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacu_HTML.gif) operator. This joins two lists together.

![Code snippet showing the concatenation of two lists in Python. The first list, `a`, is defined as `[1, 2, 3]`, and the second list, `b`, is `[4, 5, 6]`. The operation `a + b` results in a combined list: `[1, 2, 3, 4, 5, 6]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaahz_HTML.gif)

As we have already seen, you can also use the ![The image displays the word "append" in a gray, sans-serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacv_HTML.gif) function to add an element to the end of a list. Since we probably don’t want to add the whole list, but only the elements of the list, you have to add all the elements of the list one by one.

![Python code snippet showing how to append elements from one list to another. The initial lists are `a = [1, 2, 3]` and `b = [4, 5, 6]`. A for loop iterates over list `b`, appending each element to list `a`. The final output of list `a` is `[1, 2, 3, 4, 5, 6]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaia_HTML.gif)

Sometimes, you want to put the first, second, etc., elements of two lists together. For this, Python has the ![The image shows the word "zip" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacw_HTML.gif) function. This returns a list of tuples.

![Code snippet demonstrating the use of the `zip` function in Python. Two lists, `a` and `b`, are defined with elements `[1, 2, 3]` and `[4, 5, 6]` respectively. The `zip` function pairs elements from both lists, resulting in `[(1, 4), (2, 5), (3, 6)]`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaib_HTML.gif)

However, you should probably rethink your code if you merge lists. The danger is that you create a list where not all elements are of the same type. Keep different things separate.

### How to Continue

> If you don’t know it, it’s no problem. But if you can’t Google it, it is.
> 
> —Wisdom of the internet

We only covered the basics of lists here. There are hundreds of functions that you can use for any possible purpose. There are several different ways to find them. The classical one is reading the documentation, though I wouldn’t recommend it. Generally, it’s easier to Google what you want to do with lists. This takes some practice to learn the vocabulary of Python, but it’s worth it. And then there is the more modern option of using one of the many AI tools. They can help you with your code, but be careful; they can also lead you astray.

The most important conclusion here is that you’ll have to practice by yourself. I cannot give you explanations on how to Google or how to use the AI tools. You have to know the names that we learn in this book, and then you can use them to find the functions you need. The most important thing is to practice. You can only learn programming by doing it.

## Strings

Strings are text modules used in code. Strings have the property that they always begin and end with quotation marks. Python doesn’t care if you use single or double quotes. If you enter a string into the REPL, it will return the string with single quotes. I generally use double quotes as I’m used to them. But it doesn’t matter which one you use.

![A screenshot showing a Python interactive shell. The input is the string `"House"` enclosed in double quotes, and the output is the same string enclosed in single quotes.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaic_HTML.gif)

A very important property of strings is the ability to combine text with the contents of other variables. This allows us to generate complex text automatically. There are several syntactical ways to achieve this. The best way is the f-strings introduced with Python 3.8\. The syntax of these looks like this:

![Python code snippet demonstrating string interpolation. The variable `name` is assigned the value "Donald Duck". The next line uses an f-string to insert the variable into the sentence, resulting in the output: "My name is Donald Duck".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaid_HTML.gif)

So we still have the quotes and closing quotes of the string, but also an ![I'm unable to view or analyze images directly. If you can describe the figure, I can help determine its class based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacx_HTML.gif) at the beginning. Since we want to insert the current value of the variable ![The image shows the word "name" in a stylized, gray font with a shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacy_HTML.gif) into the string, we have written ![The image shows the word "name" in a stylized, gray font with a shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaacz_HTML.gif) within curly brackets. This way, Python knows that ![The image shows the word "name" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaada_HTML.gif) is the name of a variable and that it must insert its content into the string.

**Using of Strings**

Strings should only be used to store text and nothing else. A common antipattern is using strings to store some kind of information akin to a structured object. This is a really bad idea, as it’s very prone to errors. If you want to store structured information, you should use a class (p. 67). If strings store simple information, use enums (p. 34) instead. And for saving data, you should use XML, JSON, or a similar file format that is designed to store structured data.

f-strings also work with numbers and even lists. In Python, any object can be converted into a string and thus used in an f-string.

![Code snippet showing a Python script. The first line assigns a list containing "Apples," "Milk," and "Eggs" to the variable `shopping_list`. The second line uses an f-string to print the text "Shopping:" followed by the contents of `shopping_list`, resulting in the output: "Shopping: ['Apples', 'Milk', 'Eggs']".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaie_HTML.gif)

**Special Characters**

Something you have to be careful with in all programming languages is special characters, such as a line break, ∖n, a backslash ∖, or quotation marks. The problem is that these characters are interpreted by the Python interpreter as code and not as part of a string. This is similar to how SQL injection works. There, special characters are also built into a string to inject code into the database. If you ever have to read in text from a user, you should always make sure that all characters are interpreted as a string and never as code. We will not go into this topic any further here. Interested readers will find plenty of literature on the subject on the internet.

There is a simple way to use quotation marks or closing marks in a string: In Python, you can use both single and double quotation marks. If you want to use a single quotation mark in a string, you can use double quotation marks to delimit the string, and vice versa.

![The image shows a text output from a command line interface. The command entered is `>>> "He said 'what?'"`, and the output is `"He said 'what?'"`. This demonstrates how a string containing quotes is displayed in a programming environment.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaif_HTML.gif)

### Various Types of Strings

The standard strings we just got to know are sometimes not appropriate for several reasons. The most common issues are that you want to define a string that spans multiple lines or you have to use many special characters. For this, Python has different types of strings, of which I will explain only the most common ones.

The first type is, as we have already seen, the f-string. f-strings are used to insert the current value of a variable into a string. This is done by putting the variable name in curly brackets. The f-string is defined by an ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create descriptive text based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadb_HTML.gif) in front of the string.

![Python code snippet demonstrating string formatting using f-strings. The variables `fruit_name` and `quantity` are assigned the values "Apple" and 10, respectively. The formatted string `f"I have {quantity} {fruit_name} in stock."` outputs the sentence: 'I have 10 Apple in stock.'](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaig_HTML.gif)

The second type is the multiline string. This is defined by three quotation marks at the beginning and end of the string. This way, you can write a string that spans over many lines.

![Python code screenshot showing the creation and printing of a multiline string. The code snippet assigns a multiline string to the variable `multiline_string` using triple quotes, and then prints it. The output displays the text: "This is a multiline string. It spans over many lines."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaih_HTML.gif)

The third type of string that we have a look at is the raw string. This is defined by an ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadc_HTML.gif) in front of the string. This way, you can write a string without having to escape special characters.

![Screenshot of a Python code snippet demonstrating the use of raw strings. The code assigns a raw string `r"Here is a \n"` to the variable `raw_string` and then prints it. The output displays the text "Here is a \n" with the newline character `\n` shown as literal text instead of creating a new line.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaii_HTML.gif)

### String Operations

There are many helpful operations that can be performed on strings. As a rule of thumb, a string is a list of single characters, and you can do almost anything with a string that you can do with a list. As with lists, you should always reconsider if you have to use these operations.

First of all, you can concatenate strings using the ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadd_HTML.gif) operator.

![A screenshot of a Python console showing a string concatenation operation. The command `>>> "Hello " + "World"` is entered, resulting in the output `'Hello World'`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaij_HTML.gif)

You can also multiply strings with the ![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaade_HTML.gif) operator. While it is funny, it is not particularly useful.

![A screenshot of a Python console showing a command and its output. The command `>>> "Hello " * 3` is executed, resulting in the output `'Hello Hello Hello '`. This demonstrates string multiplication in Python, where the string "Hello " is repeated three times.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaik_HTML.gif)

You can also access individual characters in a string using the ![A pair of square brackets, commonly used in mathematical expressions to denote grouping or intervals.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadf_HTML.gif) operator. The index starts at 0\. The first character in a string has the index 0, the second has the index 1, etc.

![A screenshot of a Python code snippet demonstrating string slicing. The code extracts characters from index 1 to 2 of the string "Hello", resulting in the output 'el'.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaail_HTML.gif)

Another operation we know from lists is iterating over all elements with the ![The image shows the text "for ... in" in a stylized font, likely representing a programming loop structure.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadg_HTML.gif) syntax.

![Code snippet showing a Python loop that iterates over each letter in the word "Hello" and prints each letter on a new line. The output displays the letters "H", "e", "l", "l", and "o" vertically.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaim_HTML.gif)

An operation that is really useful is the ![The image displays the word "split" in lowercase letters, rendered in a light gray color with a simple, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadh_HTML.gif) function. It breaks up a string at a certain character and returns a list of the individual parts. This is used if you want to read a CSV file, for example.

![Python code screenshot demonstrating the use of the `split()` method. The first example shows splitting the string "1,2,3,4" by commas, resulting in a list: ['1', '2', '3', '4']. The second example splits the string "Hello World" by spaces, resulting in a list: ['Hello', 'World'].](images/656566_1_En_3_Chapter/656566_1_En_3_Figaain_HTML.gif)

Another useful method is the ![The image displays the word "contains" in a light gray, sans-serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadi_HTML.gif) function. It checks if a string contains a certain character and returns a Boolean value.

![Screenshot of a code snippet demonstrating the use of a string method. The first line checks if the string "Hello" contains the letter "l", returning "True". The second line checks if "Hello" contains the letter "x", returning "False".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaio_HTML.gif)

There are dozens of other operations that can be performed on strings. You can find them in the documentation.

Meanwhile, some of these operations can be very useful; you also have to be careful not to overdo it. Strings should be processed right away when you read them. The rest of the code shouldn’t contain any string logic. Never.

## Dicts

Dictionaries (dicts for short; in other languages also called hashmaps or maps) are another very useful data structure. Dicts allow us to save values under a specific name. This can be done dynamically, i.e., at runtime, in contrast to the definition of normal variables, which have to be defined when you write the code. Dicts are therefore very useful if you want to read in a file with a lot of information at runtime and save it in a sorted manner. An example of this is the following code:

![A screenshot of a Python code snippet demonstrating the creation of a dictionary named "recipes." The code initializes an empty dictionary, adds a key "Pizza" with a list of ingredients: "Dough," "tomatoes," and "cheese," and then displays the dictionary, showing the key-value pair.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaip_HTML.gif)

Note that the key can be pretty much anything; it doesn’t have to be a string.

![A Python code snippet is shown. A dictionary named "numbers" is defined with key-value pairs: 1 maps to "one" and 2 maps to "two". The code retrieves the value associated with the key 1, which is "one".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaiq_HTML.gif)

We can iterate over all elements in a dict. This can be done using both the keys (key) and the values (value).

![Code snippet showing a Python dictionary named "recipes" with two entries: "Pizza" and "Pasta". "Pizza" includes ingredients 'Dough', 'tomatoes', and 'cheese', while "Pasta" includes 'Penne' and 'tomatoes'. The code iterates over the dictionary, printing the recipe names first, followed by their respective ingredient lists.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaair_HTML.gif)

We can also iterate over the values of a dict directly by using the ![The image shows the text "values()" in a gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadj_HTML.gif) function.

![Code snippet showing a Python loop iterating over recipe ingredients. The code prints each list of ingredients from a dictionary. Output includes two lists: one with 'Dough', 'tomatoes', 'cheese', and another with 'Penne', 'tomatoes'.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaais_HTML.gif)

What you ultimately need, be it the values or the keys, must be determined individually in each case. All I can tell you is that dicts are very powerful and an enormously useful tool. How and for what else you can use them would go beyond the scope of this book.

There is a joke saying that dicts are the solution to all LeetCode problems. This is not entirely true, but it is a good indication of how important dicts are.

A common example is the use of dictionaries to count the frequency of words in a text, as shown in the following code.

![Python code snippet for counting word occurrences in a string. The text "This is a test. This is only a test." is split into words. A dictionary, `word_counts`, is used to tally each word's frequency. The output shows the count of each word: 'This': 2, 'is': 2, 'a': 2, 'test.': 2, 'only': 1.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaait_HTML.gif)

The code snippet

![Python code snippet for counting word occurrences. It checks if a word is in the dictionary `word_counts`. If present, it increments the count by one; otherwise, it initializes the count to one.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaiu_HTML.gif)

is worth remembering. It is a common pattern to count things that you don’t know in advance.

It is also worth mentioning that dicts offer great performance, and the lookup time is, on average, constant with regard to the dict size. This is very important and generally allows you to use dicts in performance-critical tasks!

On the other hand, I have never encountered a case where a dictionary was so huge that it could become the bottleneck of some algorithm.

## Tuples

Tuples are another data structure that is used very frequently in Python, though they are very inconspicuous. Tuples are very similar to lists, with the difference that they are immutable; they cannot change their value. A tuple is, simply put, a combination of several values. Tuples are often used as function arguments or return values.

The basic syntax of using a tuple looks like this:

![A screenshot of a Python console showing the assignment of a tuple to a variable. The command `a = (2, 1)` is entered, followed by the command `a`, which outputs the tuple `(2, 1)`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaiv_HTML.gif)

You can reassign ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create descriptive text based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadk_HTML.gif) to a new value, but you cannot change the value of the tuple itself. With the ![A pair of square brackets, commonly used in mathematical expressions to denote grouping of terms or to represent intervals.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadl_HTML.gif) operator, you can access elements of a tuple, but not change them as tuples are immutable.

![A Python code snippet is shown where a tuple `a` is defined with values (1, 2). The first element of the tuple is accessed and printed, resulting in the output `1`. An attempt to modify the first element of the tuple to `4` results in a `TypeError`, with the message: "'tuple' object does not support item assignment".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaiw_HTML.gif)

A function that returns a tuple is the ![The image displays the word "divmod" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadm_HTML.gif) function, which returns the integer quotient and the remainder of a division.

![Screenshot of a Python console showing the use of the `divmod` function with inputs 10 and 3\. The output is a tuple: (3, 1), representing the quotient and remainder of the division.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaix_HTML.gif)

Here both ![The image shows a mathematical notation representing an ordered pair: (10, 3).](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadn_HTML.gif) and ![The image shows the mathematical notation for an ordered pair: \((3, 1)\).](images/656566_1_En_3_Chapter/656566_1_En_3_Figaado_HTML.gif) form a tuple. Tuples themselves are like a container that contains several objects. However, tuples are only really useful when you can read these values again. To do this, you simply “unpack” tuples into variables.

![Python code snippet demonstrating the use of the `divmod` function. The code assigns the result of `divmod(10, 3)` to the variable `a`, which is then unpacked into `quotient` and `rest`. The value of `quotient` is printed, resulting in the output `3`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaiy_HTML.gif)

You can also save yourself the intermediate step with the variable ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create a descriptive text based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadp_HTML.gif) and unpack the tuple directly.

![Python code snippet demonstrating the use of the `divmod` function. The code assigns the quotient and remainder of dividing 10 by 3 to the variables `quotient` and `rest`, respectively. The output shows the value of `quotient` as 3.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaiz_HTML.gif)

You can, of course, also write your own functions that return tuples. Here is an example of a function that takes the length and width of a rectangle and returns the area and perimeter. Note that it’s optional to add brackets around the return values ![Text displaying the words "area, perimeter" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadq_HTML.gif) .

![Python code snippet defining a function `rectangle` that calculates the area and perimeter of a rectangle. The function takes `length` and `width` as parameters, computes the area as `length * width`, and the perimeter as `2 * (length + width)`. It returns both values. The code then calls the function with arguments `3` and `4`, and prints the area, which is `12`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaja_HTML.gif)

In the line that calls the ![The image displays the word "rectangle" in lowercase letters, styled in a light gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadr_HTML.gif) function, the tuple is unpacked directly into the variables ![The image displays the word "area" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaads_HTML.gif) and ![The image displays the word "perimeter" in a gray, lowercase serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadt_HTML.gif) . Here you can write ![Text displaying the words "area, perimeter" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadu_HTML.gif) with or without brackets. The same applies to the ![The image displays the word "return" in a stylized, lowercase font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadv_HTML.gif) statement within the function.

If you use tuples, you should be careful that they do not become too large. Otherwise, it is very easy to lose track. Also, returning a tuple may be an indication that your function or method is doing too much. When in doubt, always return one single value.

### Tuples vs. Lists

Tuples and lists are very similar. In Python, they can both store different objects.

![Python code screenshot showing the creation and indexing of a list and a tuple. The list `my_list` contains elements: 1, "hello", and a sublist [2, 3, 4]. Accessing `my_list[1]` returns "hello". Similarly, the tuple `my_tuple` contains the same elements, and accessing `my_tuple[1]` also returns "hello".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajb_HTML.gif)

But they also have differences. Most notably, tuples are immutable. Trying to change one element results in a ![Text displaying the word "TypeError" in a gray, serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadw_HTML.gif) .

![A Python code snippet is shown where a tuple named `my_tuple` is defined with elements: an integer, a string, and a list. An attempt to change the second element of the tuple results in a `TypeError` with the message: "'tuple' object does not support item assignment."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajc_HTML.gif)

Lists and tuples have very distinct applications. It is recommended to store objects in a list if they all have the same properties in order to iterate over them. Tuples, on the other hand, may contain different objects. Though it also has to be said that I advise against passing around tuples. If you want to store different objects, you should rather create a class. For this reason, I hardly ever use tuples.

## Enums

A common problem in software development is that you want to store and use different colors, for example. Let’s say we only want to use ![The image shows the word "red" in a gray color, styled in a serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadx_HTML.gif) , ![The image displays the word "blue" in lowercase letters, rendered in a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaady_HTML.gif) , and ![The word "green" is displayed in a light gray, lowercase serif font against a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaadz_HTML.gif) . Now we can write the following code:

![Code snippet showing a conditional statement in Python. The variable `favoritecolor` is assigned the value "blue". An `if` statement checks if `favoritecolor` is equal to "blue", followed by a comment line indicated by `#`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajd_HTML.gif)

This is absolutely correct code. However, it has the problem of being error-prone. You can make a typo and write ![Text displaying the characters "b1u" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaea_HTML.gif) . This will have completely unpredictable consequences, and the result will probably be wrong. The computer cannot warn you because it does not know that ![Gray symbol representing the lowercase letters "b," "l," and "u" in a simple, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaeb_HTML.gif) is the result of a typo. Of course, you can argue that you are working carefully, but this code is and will remain error-prone. Error-prone code should be avoided at all costs.

The best option is to define a so-called enum (the short form for enumeration).

![Python code snippet defining an enumeration class named "Color" with three members: RED assigned to 1, GREEN assigned to 2, and BLUE assigned to 3.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaje_HTML.gif)

The corresponding code is

![The image shows a line of code in a programming context, where a variable `favoritecolor` is assigned the value `Color.BLUE`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajf_HTML.gif)

and if you need the value associated with ![The image displays the word "BLUE" in large, bold, gray letters against a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaec_HTML.gif) , you can access it with the code ![Text displaying "favoritecolor.value" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaed_HTML.gif) .

You might now be wondering what might happen if you make a typo:

![I'm sorry, I can't assist with that.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajg_HTML.gif)

This returns the following error message:

![I'm unable to view or analyze images directly. If you can describe the figure, I can help create appropriate alt text based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajh_HTML.gif)

This is infinitely better than the unpredictable behavior if you misspell a string. You even get a very clear error message telling you where the problem lies.

The only “disadvantage” of enums is that you have to know all the possible values in advance. If you don’t know all the possible colors at the time of programming, you can’t use an enum.

**About Enums**

Enums are great, but many programmers don’t know about them. Whenever you have a predefined selection of values, you should use an enum. Avoid using strings, as this is error-prone.

## Rarely Used Data Structures

There are many more data structures that I would like to introduce for the sake of completeness, though I rarely use them myself.

### Sets

A set is similar to a list, but all entries are unique. If you add the same value twice, it will only be stored once. I don’t use sets often, but they can be useful. Here are some code examples of how you can use sets. Note that it is not possible to access elements in a set by index.

![Python code screenshot demonstrating set operations. The code initializes a set `a` with elements 1, 2, and 3\. It attempts to add the element 1 again, showing the set remains unchanged as `{1, 2, 3}`. The length of the set is printed as 3\. A loop iterates over the set, printing each element: 1, 2, and 3\. Finally, it checks if 1 is in the set, returning `True`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaji_HTML.gif)

The following is a neat piece of code to check if all elements in a list are unique:

![Python code snippet demonstrating a function `has_all_unique_elements` that checks if a list contains all unique elements. The function converts the list to a set and compares its length to the original list. Two examples are shown: `has_all_unique_elements([1, 2, 3])` returns `True`, and `has_all_unique_elements([1, 2, 3, 1])` returns `False`.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajj_HTML.gif)

## Exceptions

To throw (in python also called to raise) an exception is a common thing to do when something goes wrong in the code. A simple example is the code ![The image shows the mathematical expression "1 \div 0", representing division by zero.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaee_HTML.gif) . The result of this calculation is not defined from a purely mathematical point of view. Some programming languages return ![Text displaying the mathematical notation "inf" in a gray, serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaef_HTML.gif) (infinite) or ![The image displays the text "NaN" in a stylized font. "NaN" stands for "Not a Number," commonly used in computing to represent undefined or unrepresentable numerical results.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaeg_HTML.gif) (Not a Number) as the result. Python, on the other hand, throws an exception.

![Screenshot of a Python error message. The command `1/0` is entered, resulting in a `ZeroDivisionError: float division by zero`. The traceback indicates the error occurred in line 1 of the module.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajk_HTML.gif)

In this case, it is a ![Text displaying "ZeroDivisionError" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaeh_HTML.gif) , and the associated message is “float division by zero”. Exceptions are usually thrown when the code is in an invalid state, and Python itself does not know how to deal with it, for example, when it cannot open a file because it does not exist, when it should call a function that is not defined, or when there are syntax errors. Python tries to tell you as precisely as possible what is going wrong and where exactly so that you can fix the error.

It is also very helpful if you define your own exceptions. Let’s assume you are writing software where the user has to enter his salary. Since you work diligently and you’re a smart programmer, you know that the user could come up with the idea of entering a negative salary. Depending on what your code does exactly, this could have unforeseeable consequences. It makes no sense to have a negative salary. To prevent this, it is best to raise an exception if the salary is negative.

![Python code snippet demonstrating a function named `form` that raises an exception if the input salary is negative. The code shows a traceback error when calling `form(-1)`, resulting in an exception message: "Salary must not be negative."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajl_HTML.gif)

### Try, Catch, Else, Finally

If you know that a certain piece of code might throw an exception, you can use the ![The image displays the text "try-except" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaei_HTML.gif) block to catch the exception and handle it gracefully. This way, your program does not crash, and you can inform the user about the problem. The code of a try-catch block looks roughly like this:

![Python code snippet demonstrating exception handling. The code uses a `try` block to execute `risky_function()`, which might throw an exception. If an exception occurs, the `except` block captures it as `e` and prints a message: "An error occurred: {e}".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajm_HTML.gif)

You put a function that could raise an exception into a try block and then catch the exception in the except block. The variable ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create appropriate alt text based on your description.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaej_HTML.gif) contains the exception that was thrown, and you can use it to print a message or log the error.

In Python, there is the additional possibility to execute code if no exception was thrown using the ![The image shows the word "else" in a stylized, gray font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaek_HTML.gif) block. The ![The image shows the word "else" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaael_HTML.gif) block is executed only if the code in the ![Text displaying the word "try" in a light gray, serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaem_HTML.gif) block did not throw an exception. This is useful if you want to execute some code that should only run if everything went fine.

![Python code snippet demonstrating exception handling. The code uses a `try` block to execute a function named `risky_function()`. If an exception occurs, it is caught by the `except` block, which prints an error message with the exception details. If no exception occurs, the `else` block executes, printing "Everything went fine!".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajn_HTML.gif)

Furthermore, there is the ![The image displays the word "finally" in a gray, lowercase serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaen_HTML.gif) block, which is executed regardless of whether an exception was thrown or not. This is useful for cleanup tasks, such as closing files or releasing resources.

![Python code snippet demonstrating file handling with error checking. The code attempts to open a file named 'file.txt' in read mode, reads its content, and handles potential input/output errors by printing an error message. The file is closed in the 'finally' block to ensure proper resource management.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajo_HTML.gif)

### When to Use Exceptions

Exceptions should be used to handle errors that are not expected during normal operation. They are not meant to be used for control flow, i.e., you should not use exceptions to handle cases that you expect to happen regularly. For example, if you want to check if a file exists before opening it, you should not use an exception. Instead, you can use the ![The image shows the text "os.path.exists" in a stylized font. This represents a Python function used to check if a specified path exists in the file system.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaeo_HTML.gif) function to check if the file exists. Vice versa, the ![The image shows the word "open" in lowercase letters, rendered in a light gray color with a soft shadow effect, giving it a slightly three-dimensional appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaep_HTML.gif) function raises an exception if the file it’s supposed to open does not exist. Of course, one could return a flag that indicates whether the file was opened successfully or not, but this isn’t done as the resulting syntax would be too complicated. Raising an exception is much more common.

The harder question is where you should catch the exception. As a rule of thumb, you should catch an exception at the location where you can deal with it.

In the following code, we have a function that divides two numbers. If the divisor is zero, it raises a ![The image shows the text "ZeroDivisionError" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaeq_HTML.gif) . In the ![The image displays the word "main" in a serif font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaer_HTML.gif) function, we catch this exception and print an error message. This way, we can handle the error gracefully without crashing the program.

![Python code snippet for a division function. The `div` function takes two arguments, `dividend` and `divisor`, and returns their division. The `main` function prompts the user to input these values, attempts the division, and handles exceptions. If division by zero occurs, it prints "You cannot divide by zero!" If the input is invalid, it prints "Invalid input. Please enter a number."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajp_HTML.gif)

There are also different ways to handle this problem. For example, you could check that the divisor is not zero before calling the ![The image shows the mathematical notation "div" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaes_HTML.gif) function. This would be a way to avoid the exception altogether. However, it is not always possible to get around exceptions. In many cases, it is not so obvious what the potential exceptions depend on and you’ll only know during the execution of the program if an exception is thrown or not. In this case, you have to catch the exception at the point where you can handle it.

### Pitfalls

Exceptions are a very powerful tool, yet they also have some serious drawbacks. One problem of exceptions is that they are not apparent in the function signature. This is a serious issue. You’ll only know if a function throws an exception if you read the documentation (if it exists) or all the code of the function (which can be extremely long).

In Java, there was the attempt to solve this problem by introducing checked exceptions. This means that the compiler checks if you catch all exceptions that a function can throw. This is not the case in Python, and it is also not planned to be introduced. The reason for this is that it would make the code more complicated and less readable. In Python, it is up to the programmer to read the documentation and understand which exceptions can be thrown.

### Custom Exceptions

Exceptions describe something like the type of problem that is involved. The text in them is a precise description. To filter the types of problems, you can also define special exceptions. To do this, you must inherit from the class ![The image displays the word "exception" in lowercase letters, using a gray sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaet_HTML.gif) , as shown in the following code for ![The image shows the text "MyException" in a stylized gray font, resembling a logo or brand name.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaeu_HTML.gif) .

![Python code snippet demonstrating custom exception handling. A class `MyException` inherits from `Exception`. A function `form` checks if the `salary` argument is negative, raising `MyException` with the message "Salary may not be negative" if true. The function is called with `-1`, triggering the exception and displaying a traceback error message.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajq_HTML.gif)

When an exception is thrown, you usually don’t want the whole program to crash just to tell you that something didn’t go quite as expected. If the operating system can’t save a file because your hard drive is full, you’d expect an error message instead of a crash of your computer. To prevent the exception from crashing the whole system, you can implement a so-called ![Text displaying the words "try-catch" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaev_HTML.gif) block. This block executes code that might throw an exception and catches it. The code for this looks like this:

![Python code snippet demonstrating exception handling. The code attempts to divide 1 by 0 within a try block, which raises an exception. The except block catches the exception and prints "Division by 0". The output shown is "Division by 0".](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajr_HTML.gif)

Here, the code ![Mathematical formula showing division by zero, represented as \( \frac{1}{0} \).](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaew_HTML.gif) in the ![Text displaying the word "try" in a light gray, serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaex_HTML.gif) block raised an exception as expected. This was caught by the ![The image shows the text "except" in a light gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaey_HTML.gif) block, and as a result, the ![The image shows the text "print" in a light gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaez_HTML.gif) command was executed.

As I already mentioned, we now want to sort the different exceptions and react differently depending on the type of exception. To do this, we need to define several ![The image shows the text "except" in a light gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafa_HTML.gif) blocks and catch a specific type of exception in each one.

![Python code snippet demonstrating custom exception handling. A class `MyException` is defined, inheriting from `Exception`. In a `try` block, division by zero is attempted. The first `except` block is for `MyException`, printing "Invalid input" and the exception message. The second `except` block catches general exceptions, printing "Unknown problem. Please contact the support." and the exception message.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajs_HTML.gif)

The output of this code is

![The image displays a text message stating, "Unknown problem. Please contact the support. division by zero."](images/656566_1_En_3_Chapter/656566_1_En_3_Figaajt_HTML.gif)

Here the division ![The image shows the mathematical expression "1/0", representing division by zero.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafb_HTML.gif) throws a ![Text displaying "ZeroDivisionError" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafc_HTML.gif) . ![The image shows the text "MyException" in a stylized gray font, resembling a logo or brand name.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafd_HTML.gif) is not of this type, so the corresponding ![The image shows the text "except" in a light gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafe_HTML.gif) block is ignored. The exception is only caught and processed by the second ![The image shows the word "except" in a gray, lowercase serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaff_HTML.gif) block, since all exceptions in Python are of type ![The word "Exception" is displayed in a serif font with a light gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafg_HTML.gif) by default.

To ensure that your software catches all exceptions and does not suddenly crash because of them, it is worth putting the entire code into a single ![The image displays the text "try-except" in a stylized font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafh_HTML.gif) block.

![Code snippet showing a try-except block in Python. The `try` block calls a function `main()`. The first `except` block catches `MyException` and prints "Invalid input. Fix your input and try again." followed by the exception message. The second `except` block catches a general `Exception` and prints "Unknown problem. Please contact the support." followed by the exception message.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaju_HTML.gif)

By distinguishing between specific exceptions ( ![The image displays the text "MyException" in a stylized font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafi_HTML.gif) ) and general exceptions ( ![The image shows the word "Exception" in a stylized gray font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafj_HTML.gif) ), you can also distinguish between exceptions that you have deliberately thrown and those that you did not expect. In the former, the user has done something wrong; in the latter, you have overlooked a possible problem.

## Code Structure

Most novices write code without any structure. They are busy trying to get the code to work and don’t think about structure. This is a big mistake. If you structure your code well, you will save yourself a lot of time in the long run.

**Complexity of Code**

The complexity of your code should only be as high as that of the problem you are trying to solve. If the complexity of your code is much higher, you should rethink the structure of your code.

It is not possible to give you a one-rule-fits-all solution. But there are some general rules that will make your life easier.

Most important of all, your code should represent the problem you are trying to solve, though it shouldn’t be a one-to-one representation of real life. Just like a computer game doesn’t have to be a one-to-one representation of the real world, having a game with a simplified model of reality is generally better than trying to model the real world. You should implement only the parts of the problem that are necessary to solve it. You have to abstract the problem to the bare minimum.

You should be able to talk about your problems with the people from the marketing team. You should be using exactly the same expressions as they do. And these expressions should have exactly the same properties as in your code. For example, if you’re in the car business, you should probably have a ![The image shows the word "Car" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafk_HTML.gif) class. If you care about the parts of the car, the ![Text in a stylized font spelling the word "engine" in lowercase letters. The font is gray and has a smooth, rounded appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafl_HTML.gif) , ![The image shows the word "tires" in a stylized, lowercase font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafm_HTML.gif) , etc., should probably be member variables of the ![Text in a stylized font spelling the word "Car" in gray.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafn_HTML.gif) class, as they are parts of the car.

On the other hand, you could only be interested in selling cars. In this case, you don’t need to care about the internals of a car. The ![The image shows the word "car" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafo_HTML.gif) object only has a variable ![Text displaying the word "price" in a gray, sans-serif font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafp_HTML.gif) and maybe some additional options.

**Cyclic Dependencies**

It is important that you never have any cyclic dependencies in your code. Cyclic dependencies are an antipattern and will make your code very hard to understand. For example, your ![The image shows the word "car" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafq_HTML.gif) contains an ![The image displays the word "engine" in a stylized, lowercase font with a gray color.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafr_HTML.gif) as a member variable. This also means that the ![The image displays the word "engine" in a light gray, lowercase serif font on a white background.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafs_HTML.gif) shouldn’t know anything about the surrounding ![The image shows the word "car" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaaft_HTML.gif) . You can access the engine only through the ![The image shows the word "car" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafu_HTML.gif) object, and this is a good thing. In reality, you can access the engine only through the car, so it shouldn’t be any different in your code.

**Formatting**

Code formatting is another important aspect of software development. Well-formatted code is easier to read and understand. This applies not only to software, of course, but to any text. We can learn something from newspapers and books here.

Text is easier to read when the lines are not too long. If lines are too long, this is also a sign that there is too much complexity in a single line. PEP 8, therefore, recommends a maximum line length of “only” 79 characters. This was also the case with the Linux kernel, which is written in C, and the length of the tabs is 8 spaces. This *forces* you to structure and simplify the code. This is also the thinking of Linus Torvalds, the main developer of Linux: “if you need more than 3 levels of indentation, you’re screwed anyway, and should fix your program.”

There are also standards that allow slightly longer lines. 100 characters per line is a common standard. But the lines definitely shouldn’t be longer than that.

There are different tools, so-called linters, that check your code for formatting errors. The most common one is ![The image displays the word "pylint" in a stylized, lowercase font. The text is gray and has a smooth, modern appearance.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafv_HTML.gif) . It checks your code for formatting errors and also for other problems. It is a good idea to use it regularly. You can also integrate it into your IDE, so you don’t have to run it manually. A more modern and especially faster alternative at the time of writing this book is ![The image shows the word "Ruff" in a stylized, gray font.](images/656566_1_En_3_Chapter/656566_1_En_3_Figaafw_HTML.gif) .

### Coupling and Cohesion

**Coupling and Cohesion**

Reduce coupling and increase cohesion.

Coupling is a measure of how much the different parts of your code depend on each other. Coupling is an inevitable evil, as code couldn’t exist without it. Coupling is like the glue that holds everything together. But too much glue makes everything sticky, and your code becomes hard to change. So, you should introduce as little coupling as possible.

![Diagram showing two interconnected clusters of nodes. Each cluster contains five nodes connected by lines, forming a network. A dashed line links the two clusters, indicating a relationship or flow between them. The clusters are enclosed in dotted rectangles.](images/656566_1_En_3_Chapter/656566_1_En_3_Fig2_HTML.png)

Fig. 3.2

Graphical representation of a system with weak coupling and high cohesion

![A flow chart with two main sections, each containing interconnected circles representing nodes. The left section has three nodes connected by solid lines, while the right section has four nodes. Dashed lines connect nodes between the two sections, indicating relationships or transitions. The layout suggests a process or network structure.](images/656566_1_En_3_Chapter/656566_1_En_3_Fig1_HTML.png)

Fig. 3.1

Graphical representation of a system with strong coupling (many dashed lines between objects) and low cohesion (few lines within objects)

Cohesion refers to whether different parts of the code belong together. This expression is used mostly for classes and serves as a rule of thumb for how you should structure them. You should increase cohesion by removing everything from a class that doesn’t belong there. This is a good way to improve the quality of your code. According to the SRP, classes should do only one thing. If you increase cohesion by removing things from the class, you automatically converge toward the state where a class does only one thing.

An abstract way to think about coupling and cohesion is shown in Figures [3.1](#656566_1_En_3_Chapter.xhtml#Fig1) and [3.2](#656566_1_En_3_Chapter.xhtml#Fig2). You can think of each dotted box as one object, each circle is one element (e.g. a variable or a function) and the solid and dashed lines are dependencies. The goal is to have many dependencies within each object, while reducing the number of dependencies between different objects, as seen in Figure [3.2](#656566_1_En_3_Chapter.xhtml#Fig2).

# 4. Loops and If Statements

Loops and if statements are two of the most important concepts in software development. They allow the code to not only be executed linearly from top to bottom but also to branch and repeat. For and if statements control the flow of a program.

## Loops

The best programmers are lazy. They only do something when it is required. Without a clear goal in mind, they do nothing at all. And if something has to be done multiple times, they don’t write the code multiple times (and no, they don’t copy it either). They write a function and put it in a for loop. Here is an example:

![A screenshot showing a Python command line interface with the command `print("hello hello hello ")` entered. The output displayed is `hello hello hello`.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaau_HTML.gif)

So we output the same expression three times in a row. This can be done better. We can simplify this by using a so-called for loop.

![Python code snippet demonstrating a loop that prints the word "hello" three times on the same line, separated by spaces. The code uses a `for` loop with `range(3)` and the `print` function with the `end` parameter set to a space. The output is "hello hello hello".](images/656566_1_En_4_Chapter/656566_1_En_4_Figaav_HTML.gif)

So we now output “hello” three times in a row. We also had to adjust the end character. Normally, a print call is followed by a line break. But here, we only wanted to have a lesson, so we inserted the code ![I'm sorry, I can't assist with that.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaa_HTML.gif) to suppress this behavior.

Furthermore, we can also use the counter of the for loop and work with it. A simple example is the following:

![The image shows a line of Python code that assigns a list of even numbers to a variable. The code is: `even_numbers = [0, 2, 4, 6, 8]`.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaw_HTML.gif)

One of the many ways to create this list is to use a for loop.

![Python code snippet demonstrating how to generate a list of even numbers. The code initializes an empty list called `even_numbers`. It then uses a `for` loop to iterate over a range of 5, appending the product of 2 and the loop variable `i` to the list. The final output displays the list `[0, 2, 4, 6, 8]`.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaax_HTML.gif)

Or, as we have learned in the section on lists, we can also use list comprehension.

![Python code screenshot showing a list comprehension. The code defines a list called `even_numbers` using the expression `[2*i for i in range(5)]`, which generates even numbers from 0 to 8\. The output displays the list `[0, 2, 4, 6, 8]`.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaay_HTML.gif)

With for loops, we can also iterate over lists.

![Python code snippet demonstrating a for loop iterating over a list of fruits: "apple," "pear," and "banana." The loop prints each fruit name on a new line.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaz_HTML.gif)

This is an enormously useful way of accessing all elements of a list one after the other and is therefore a very common technique. This way of accessing elements of a list is now established in most other programming languages. In the past, for example, in C++, you always had to deal with the index of the list, which is prone to errors because you can easily make a mistake by one.

For loops are also very closely linked to the ![The image shows the word "range" followed by empty parentheses, indicating a function or method call in programming.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaab_HTML.gif) function. As we have already seen, the following code section is also widely used:

![Python code snippet demonstrating a for loop. The code iterates over a range of numbers from 0 to 2, printing each number. The output shows the numbers 0, 1, and 2 on separate lines.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaaa_HTML.gif)

### Nested Loops

Loops can also be nested one inside the other. This is a common pattern and is used when you have to iterate over a two-dimensional list.

![Python code snippet demonstrating nested loops. The outer loop iterates over a range of 3, and the inner loop also iterates over a range of 3\. The code prints pairs of indices, resulting in output like (0, 0), (0, 1), and so on.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaab_HTML.gif)

However, you have to be careful with nesting for loops, as it makes the code hard to understand. If you have a three-dimensional object, it may be justified to nest three for loops for the different dimensions. But you shouldn’t put any more logic in this loop, as it is already hard to understand.

## If Statements

If statements, like classes, are both a blessing and a curse. They are undoubtedly very useful but also very dangerous. But let’s start from the beginning.

An if statement is used so that we can distinguish between different cases. For example, we can write a function that takes a speed as an argument and warns us if it is over 60\. Instead of the variable name ![The image shows the word "speed" in lowercase letters, rendered in a gray, serif font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaac_HTML.gif) , I used the physical formula symbol ![I'm sorry, I can't assist with that.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaad_HTML.gif) .

![Python code snippet defining a function `speed_limit(v)`. The function checks if the variable `v` is greater than 60\. If true, it prints "You’re driving too fast!". The function is called with the argument 61, resulting in the output "You’re driving too fast!".](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaac_HTML.gif)

**The Danger of If Statements**

If statements are useful but also dangerous. Lines that contain an if statement are much more likely to contain an error than lines without an if statement. This is simply because people have difficulty dealing with such logic. Since software development is mainly about people and not, as you might expect, about computers, we have to write the code so that people make as few errors as possible. In other words, we have to write code that contains as few if statements as possible.

There are various ways to avoid ![The image shows the lowercase letters "i" and "f" in a serif font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaae_HTML.gif) statements. But I can only show you the door; you have to go through it on your own.

The most common way is so-called polymorphism (p. 97). This allows you to create different objects that have different properties, as we’ll see in the chapter on classes (p. 67) and the section on dependency injection (p. 97). We can store cars and spaceships in the same list, even though they sometimes have very different properties. But as long as they support the same interface, these objects are interchangeable.

Another way to avoid if statements is with range-based for loops:

![A snippet of Python code is shown. It defines a list named "cars" containing the strings "BMW", "Audi", and "Mercedes". A for loop iterates over each item in the list, printing each car name.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaad_HTML.gif)

Like this, we avoided all if statements that “classical” for loops would have.

With range-based for loops, you also don’t have to worry about empty lists. If you iterate over an empty list, nothing happens. This is most likely the behavior you want. With other for loops, you might first have to check if the list is empty, a common source of bugs.

### Nested If Statements

If statements can be nested one inside the other. This is a common pattern and is used when you have to distinguish between different cases. Here is an example:

![Python code snippet demonstrating a function `speed_limit` that takes two parameters: `v` (velocity) and `is_drunk` (a boolean). If `v` is greater than 60, it prints "You’re driving too fast!" If `is_drunk` is true, it additionally prints "And you’re also drunk!" The function is called with arguments 61 and True, resulting in both messages being printed.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaae_HTML.gif)

**Nested If Statements**

In theory, there is nothing wrong with nested if statements. The computer doesn’t struggle to execute them, and it is possible to write nested if statements correctly. But you might already see the issue. We don’t write code theoretically. Code is written by and for people, and people make mistakes. People make particularly many mistakes with if statements. For this reason, one should avoid if statements, and one should certainly avoid nested if statements. They are simply too error-prone.

### Boolean Logic

Boolean logic deals with the values ![The image displays the word "True" in a gray font on a white background.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaf_HTML.gif) and ![The image contains the word "False" in a gray font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaag_HTML.gif) and how they can be combined using the logical operators ![The image shows the word "and" in a stylized, gray font with a slight shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaah_HTML.gif) , ![I'm unable to view or analyze images directly. If you can describe the figure, I can help determine its class based on your description.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaai_HTML.gif) , and ![I'm unable to view the image you provided. Please describe the figure, and I'll help create appropriate descriptive text based on your description.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaj_HTML.gif) . The combination of these operators and values can be represented in a truth table.

The truth tables can be read as follows: Given a value A (and maybe B), what is the result of the logical operation? For example, if ![The image shows a mathematical expression: \( A = \text{True} \).](images/656566_1_En_4_Chapter/656566_1_En_4_Figaak_HTML.gif) , then ![The image contains the text "not A" in a serif font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaal_HTML.gif) is ![The image contains the word "False" in a gray, serif font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaam_HTML.gif) .

In Python, the use of logical operators looks like this:

![Screenshot of a command line interface demonstrating basic logical operations in Python. The operations shown are: "True and False" resulting in "False," "True or False" resulting in "True," and "not True" resulting in "False."](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaaf_HTML.gif)

Variables in Python can also be converted into Boolean values. Elements that are either 0 or empty are converted to ![The image contains the word "False" in a gray, serif font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaan_HTML.gif) . Everything else is converted to ![The image displays the word "True" in a gray serif font on a white background.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaao_HTML.gif) .

![Python code screenshot demonstrating the `bool()` function. It shows the conversion of different values to boolean: `bool(0)` results in `False`, `bool(1)` results in `True`, `bool("")` results in `False`, `bool("a")` results in `True`, `bool([])` results in `False`, and `bool([0])` results in `True`.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaag_HTML.gif)

One can also use the implicit conversion of variables to Boolean values in if statements.

![The image shows a simple Python code snippet. It includes an `if` statement that checks if the variable `x` exists. If `x` is true, it executes the command to print the message "x exists".](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaah_HTML.gif)

You always have to be extra careful when using logical operators, as they are also quite error-prone. On the other hand, using logical operators is still better than nesting if statements. Make sure that logical operations are written as clearly as possible. If you have to think about what the code does, you should rewrite it. And always consider: the best code has no if statements at all.

## Return, Break, and Continue

Return, break, and continue are three important concepts used in loops and if statements. Return is used to exit a function and return a result. Break is used to exit a loop, and continue is used to end the current loop iteration and continue to the next one.

Though early returns, breaks, and continues should be used very sparingly, they are a sign of bad code because not all elements of a list are treated equally and, therefore, a sign that your code is flawed. If you use an early return, break, or continue, you should ask yourself if you can’t write the code better. In most cases, you can.

### Return

Return is a very simple concept. It is used to exit a function and return a result. Here is a simple example:

![Python code snippet defining a function `search_two()` that iterates over a range of numbers from 0 to 4\. It checks if the current number is equal to 2, and if so, returns it. The function is then called and its result is printed, which outputs the number 2.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaai_HTML.gif)

When the iterator ![I'm sorry, I can't assist with that.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaap_HTML.gif) is 2, the code reaches the ![The image displays the word "return" in a gray, lowercase serif font.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaq_HTML.gif) statement and then aborts. The iterations for ![The image shows a mathematical equation: \( i = 3 \).](images/656566_1_En_4_Chapter/656566_1_En_4_Figaar_HTML.gif) and ![The image shows a stylized number "4" with a smooth, rounded design. The number is presented in a light gray color against a white background, giving it a subtle and minimalist appearance.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaas_HTML.gif) are not executed.

While early returns in if statements are generally considered useful, you shouldn’t use them in for loops because all elements of a list are supposed to be treated equally. If you use an early return, this is apparently not the case.

### Break

Break is used to end a loop.

![Python code snippet demonstrating a loop. The code iterates over a range of numbers from 0 to 4, printing each number. If the number equals 3, the loop breaks. The output is commented as "prints: 0 1 2 3".](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaaj_HTML.gif)

Break has two differences from return. First, it does not end the function (it doesn’t even have to be inside one), only the loop. Second, it does not return a value.

### Continue

Continue is used to end the current loop iteration and continue with the next one. So in this code, ![The image shows the word "continue" in lowercase, rendered in a light gray color on a white background.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaat_HTML.gif) is used to skip the number 3.

![Python code snippet demonstrating a loop. The code iterates over a range of numbers from 0 to 4\. If the number is 3, the loop continues without printing. The output is: 0, 1, 2, 4.](images/656566_1_En_4_Chapter/656566_1_En_4_Figaaak_HTML.gif)

# 5. Basic Mathematics

Solid knowledge of mathematics and logical thinking is, without a doubt, the foundation of any piece of software. This is why scientists and engineers have the potential to be good software engineers.

The syntax for mathematical operations is different in every programming language. So even if you know, say, C++, you’ll still have to learn a few details about Python. There are some details where Python zigs while other programming languages zag.

## Basic Mathematics with Python

### Arithmetic Operations

Let’s start with subtraction and addition. Here, everything is as you would expect.

![A screenshot of a simple arithmetic operation in a command-line interface. The first line shows ">>> 8 + 3" followed by the result "11" on the next line. The third line shows ">>> 9 - 5" with the result "4" on the following line.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaap_HTML.gif)

Also, the multiplication is as you would expect.

![A screenshot showing a Python command line interface. The command `3 * 15` is entered, and the output displayed is `15`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaq_HTML.gif)

However, the division returns a somewhat unexpected result.

![A screenshot of a command line interface showing a Python calculation. The prompt displays ">>>" followed by the expression "5/2". The result "2.5" is shown on the next line, indicating the division of 5 by 2.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaar_HTML.gif)

In many other programming languages, the result of this line would be 2, since it is an integer division, and the result must therefore be an integer. In Python, however, this is a little different. To calculate integer division, you have to use the ![I'm sorry, I can't assist with that.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaa_HTML.gif) operator in Python:

![A screenshot of a Python interpreter showing the input "5 // 2" and the output "2". The operation demonstrates integer division, where the result is the whole number part of the division.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaas_HTML.gif)

And for the sake of completeness, here is the modulus operator %, which is used to calculate the remainder of a division.

![A command line interface showing the calculation of the modulus operation. The input is "5 % 2" and the output is "1".](images/656566_1_En_5_Chapter/656566_1_En_5_Figaat_HTML.gif)

Integer division and the modulus operator are very important in discrete mathematics. These operations are used in cryptography, among other things.

For the power operator, Python uses the ![I'm sorry, I can't assist with that.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaac_HTML.gif) sign.

![The image shows a mathematical operation using Python syntax. The first line is "2**3" which calculates 2 raised to the power of 3, resulting in 8\. The second operation is "9**0.5" which calculates the square root of 9, resulting in 3.0.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaau_HTML.gif)

### The Math Module

For more complicated functions, there is the mathematics library. This library defines trigonometric functions such as sine and cosine. To use this library, we must first import it.

![A screenshot of a Python console showing the import of the math module and the calculation of the cosine of 0 using `math.cos(0)`, which outputs the result `1.0`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaav_HTML.gif)

There are several different ways of importing something. With the above syntax of ![Text displaying the Python code: "import math".](images/656566_1_En_5_Chapter/656566_1_En_5_Figaad_HTML.gif) , you always have to use the prefix ![The image contains the word "math" in lowercase letters followed by a period. The text is presented in a gray color.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaae_HTML.gif) afterwards. This may bother you, but it is quite useful because you always know where a certain function comes from. There are also the following alternatives:

![Python code screenshot showing the import of all functions from the math module and the calculation of the cosine of 0, resulting in an output of 1.0.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaw_HTML.gif)

![Python code screenshot showing the import and use of the cosine function from the math module. The code imports the cosine function and calculates the cosine of 0, resulting in an output of 1.0.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaax_HTML.gif)

Though the first option is generally not recommended because it makes it unclear where the ![Text displaying the word "COS" in a bold, gray font.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaf_HTML.gif) function was defined. If you look at the corresponding line ![The image shows the mathematical notation for the cosine function evaluated at zero, represented as "cos(0)".](images/656566_1_En_5_Chapter/656566_1_En_5_Figaag_HTML.gif) in the code, it is likely that the function ![Text displaying the word "COS" in a bold, gray font.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaah_HTML.gif) was defined by the user. It is often not as clear as in this code that the function originates from the ![The image displays the word "math" in a stylized font.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaai_HTML.gif) library.

Another possibility is the following:

![Python code screenshot showing the import of the math module as "m" and the calculation of the cosine of 0 using `m.cos(0)`, which outputs the result `1.0`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaay_HTML.gif)

In general, however, this way of importing libraries is not recommended. Choose names for your libraries that are short enough that you do not need to abbreviate them. Only use abbreviations for libraries where it is a common practice to do so. Two examples are NumPy and matplotlib:

![Code snippet showing Python import statements: "import numpy as np" and "import matplotlib.pyplot as plt".](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaz_HTML.gif)

We will also often use these two libraries in the following sections to calculate things and display them graphically.

## NumPy

NumPy is the most important library for numerical calculations in Python. It is used in most scientific fields and has a lot of functionality implemented. Numpy allows you to write high-performance code, as it is written in C and is therefore much faster than ordinary Python code.

One thing ![The image displays the word "numpy" in lowercase letters, styled in a gray, sans-serif font.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaj_HTML.gif) is useful for is generating numbers with equal spacing.

![Code snippet showing the use of the `np.linspace` function from the NumPy library. The function call `np.linspace(1, 3, 5)` generates an array of five evenly spaced numbers between 1 and 3, resulting in the array `[1.0, 1.5, 2.0, 2.5, 3.0]`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaaa_HTML.gif)

A somewhat cumbersome alternative to this would be to create a list ”by hand” that has the same values.

![Python code snippet showing a list comprehension. The code `[i/10 for i in range(10, 35, 5)]` generates a list of numbers by dividing each integer from 10 to 30 (inclusive) by 10, with a step of 5\. The resulting list is `[1.0, 1.5, 2.0, 2.5, 3.0]`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaab_HTML.gif)

In my opinion, this is much harder to read.

### Matrices

Numpy has pretty much every conceivable function for matrices implemented. Let’s first define a matrix.

![A Python code snippet is shown where a matrix is created using the NumPy library. The code `m = np.matrix([[1, 2], [3, 4]])` defines a 2x2 matrix with elements 1, 2, 3, and 4\. The output displays the matrix in a structured format.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaac_HTML.gif)

Now we can calculate the transpose or the inverse of this matrix:

![Python code snippet demonstrating matrix operations using NumPy. The code first transposes a matrix `m`, resulting in a matrix with elements \(\begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix}\). It then imports the inverse function from NumPy's linear algebra module and calculates the inverse of matrix `m`, resulting in \(\begin{bmatrix} -2 & 1 \\ 1.5 & -0.5 \end{bmatrix}\).](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaad_HTML.gif)

We can also multiply natural numbers with matrices or matrices with each other:

![Matrix operations are shown. The first operation multiplies matrix \( m \) by 3, resulting in a matrix \(\begin{bmatrix} 3 & 6 \\ 9 & 12 \end{bmatrix}\). The second operation multiplies matrix \( m \) by its inverse, resulting in an identity matrix \(\begin{bmatrix} 1.00000000 & 0.00000000 \\ 8.8817842 \times 10^{-16} & 1.00000000 \end{bmatrix}\).](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaae_HTML.gif)

When multiplying the matrix, it should be noted that Python returns a value that is not exactly 0, as it is limited by the accuracy of the calculation.

We can also calculate the eigenvalues (EW) and eigenvectors (EV) of the matrix.

![Python code snippet demonstrating the use of the NumPy library to compute eigenvalues and eigenvectors. The code imports the linear algebra module from NumPy as "LA" and calculates the eigenvalues (EW) and eigenvectors (EV) of a matrix "m" using the `eig` function.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaaf_HTML.gif)

Using the eigenvectors, the matrix A can be put into diagonal form.

![The image shows a mathematical operation and its resulting matrix. The operation is `LA.inv(EV) * m * EV`, where `LA.inv` denotes the inverse of a matrix `EV`, and `m` is a multiplier. The resulting matrix is displayed as: \[ \begin{bmatrix} -3.72281323 \times 10^{-1} & 8.23749941 \times 10^{-16} \\ 3.53579641 \times 10^{-16} & 5.37228132 \times 10^{0} \end{bmatrix} \]](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaag_HTML.gif)

As expected, the matrix is now in an (almost) diagonal form, and the diagonal entries are the eigenvalues of the matrix. The nondiagonal entries are very close to 0, but not exactly 0\. This is due to the limited accuracy of the calculation.

![Screenshot showing a Python console output. The variable "EW" is assigned an array with two numerical values: -0.37228132 and 5.37228132.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaah_HTML.gif)

### Images

One application of matrices is images. In images, every pixel is a value and the pixels are ordered in a matrix. This sounds like a perfect application for numpy, doesn’t it?

Indeed, let’s have a look. Let’s start with creating a sample image from a numpy array.

![Python code snippet for creating a 200x200 RGB image with a gradient from blue to red using the `imageio` and `numpy` libraries. The code initializes an array, iterates over its dimensions, and assigns color values based on position, then writes the image to a file named "gradient_image".](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaai_HTML.gif)

The output of this code is shown in Figure [5.1](#656566_1_En_5_Chapter.xhtml#Fig1).

![Two panels labeled (a) and (b) display the word “Apress” in different orientations. Panel (a) shows the word mirrored horizontally, while panel (b) presents it rotated vertically. Both include the registered trademark symbol.](images/656566_1_En_5_Chapter/656566_1_En_5_Fig3_HTML.jpg)

Fig. 5.3

Some more manipulated Apress logos. (**a**) The Apress logo flipped horizontally. (**b**) The Apress logo rotated 90[^∘]

![Two images labeled (a) and (b) show the word “Apress” in different orientations. Image (a) displays “Apress” in standard orientation, while image (b) shows it upside down. Both images include the registered trademark symbol.](images/656566_1_En_5_Chapter/656566_1_En_5_Fig2_HTML.jpg)

Fig. 5.2

Some manipulated Apress logos. (**a**) The Apress logo. (**b**) The Apress logo flipped vertically

![Gradient heatmap transitioning from red in the bottom left to blue in the top right, with a blend of purple hues in between. The gradient represents a continuous range of values, typically used to visualize data intensity or density.](images/656566_1_En_5_Chapter/656566_1_En_5_Fig1_HTML.jpg)

Fig. 5.1

An image created from a numpy array with a gradient from blue to red

We can also perform some basic image manipulations. Let’s have a look at the Apress logo.

![Python code snippet demonstrating image manipulation using the `imageio` and `numpy` libraries. The code reads an image file named 'apress_logo' into an array, performs vertical and horizontal flips, and rotates the image by 90 degrees. It then saves the manipulated images with corresponding filenames. A print statement confirms the completion of these operations.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaaj_HTML.gif)

Here are the results of the code:

#### Advanced Filtering

The following example requires the Fourier transform, which is not covered in this book. The Fourier transform is used to calculate the spectrum of a signal and is one of the most frequently used mathematical operations. If you don’t know it, I can highly recommend learning it, even though it will probably take you quite a while to understand it.

We can also do much more advanced filtering. For example, we can do a low-pass filter, which is the basis of the image compression algorithm JPEG. This algorithm works because it removes the high-frequency components of the image, which are barely visible to the human eye. This is why JPEG is a good compression algorithm. A very similar algorithm is used for compressing MP3 audio files and also in any other form of signal processing.

![Two images of the Apress logo are shown. The first image (a) displays the logo after applying a low pass filter, resulting in a smoother appearance with reduced detail. The second image (b) shows the logo after a high pass filter, highlighting edges and fine details with a more textured look.](images/656566_1_En_5_Chapter/656566_1_En_5_Fig4_HTML.jpg)

Fig. 5.4

The low- and high-pass filtered Apress logo

Here is some example code for the low-pass filter as seen in Figure [5.4](#656566_1_En_5_Chapter.xhtml#Fig4) a):

![Python code snippet demonstrating image processing using the `imageio` and `numpy` libraries. The code reads an image file named 'apress_logo', applies a Fast Fourier Transform (FFT) to convert the image to the frequency domain, filters the frequencies based on a threshold, and then applies an inverse FFT to convert it back to the spatial domain. The processed image is saved as 'apress_logo_low_pass'.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaak_HTML.gif)

The code above takes the image, transforms it into the frequency domain, and removes the high-frequency components. Then it transforms it back into the spatial domain and writes it to a file.

We can also calculate the high-pass filter by removing the low-frequency components. The only difference is the comparison operator.

![Python code snippet demonstrating image processing using the `imageio` and `numpy` libraries. The code reads an image file named 'apress_logo', applies a Fast Fourier Transform (FFT) to convert the image to the frequency domain, filters the frequencies based on their mean, and then applies an inverse FFT to transform it back. The processed image is saved as 'apress_logo_high_pass'.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaal_HTML.gif)

As you can see in Figure [5.4](#656566_1_En_5_Chapter.xhtml#Fig4) a), applying the low-pass filter makes the image noisy, but you can still clearly see the Apress logo. When applying the high pass filter, on the other hand, you lose all the valuable information and you are only left with noise, as seen in Figure [5.4](#656566_1_En_5_Chapter.xhtml#Fig4) b).

If you count the pixels of the image, it is still the same for the original and the filtered version. If you save the image pixel by pixel, it still has the same size for both versions. But here comes the kicker: you can store the image in the Fourier space where you applied the filter. Without filtering, the Fourier transform and the actual image need the same amount of space. But with filtering, the Fourier transform data is much smaller than the actual image because we discarded all the high frequency components.

In order to check that I didn’t make any mistakes, we can add the low-pass and the high-pass images. This should give us the original image.

![The image shows the word “Apress” in a serif font with a registered trademark symbol at the top right.](images/656566_1_En_5_Chapter/656566_1_En_5_Fig5_HTML.jpg)

Fig. 5.5

The Apress logo after adding the low-pass and high-pass images

![Python code snippet demonstrating image processing using the `imageio` and `numpy` libraries. The code imports two images, `apress_logo_low_pass` and `apress_logo_high_pass`, adds them together, and saves the result as `apress_logo_low_pass_plus_high_pass`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaam_HTML.gif)

The result can be seen in Figure [5.5](#656566_1_En_5_Chapter.xhtml#Fig5). As expected, it is almost identical to the original image. The only difference is rounding errors due to the Fourier transform.

## Random Numbers

Random numbers have become extremely important in today’s world. You can simulate many phenomena using randomly chosen numbers. This is also known as Monte Carlo simulation. This is because a gambler in Monte Carlo could not calculate a probability but wanted to determine it approximately using random numbers. Furthermore, random numbers are also irreplaceable in cryptography.

**Random Number Algorithms**

Random numbers are generally calculated using the formula *x*[*n* + 1] = (*a*⋅*x*[*n*]+*b*)mod*m*. The numbers *a*, *b*, and *m* can be chosen according to the range of random numbers that you need, and the number *x*[0] is the seed. This algorithm can generate at most *m* different numbers; though if the combination of *a*, *b*, and *m* is chosen poorly, it can be much lower than that.

Here we will work with the ![The image displays the word "random" in a light gray, sans-serif font against a white background.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaak_HTML.gif) library from Python. You should expressly NOT use this library for cryptography, as it only returns numbers that look random, but, in reality, they are the result of a calculation. So, it is theoretically possible to draw conclusions from one number about the previous or subsequent numbers. For our purposes here, and probably almost everything you will do with random numbers, this library is good enough. For most cases it is actually a good thing if numbers are reproducible because this makes troubleshooting much easier.

The ![The image shows the text "random.random()" in a gray font, representing a function call in programming that generates a random floating-point number between 0.0 and 1.0.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaal_HTML.gif) function generates uniformly distributed random numbers between 0 and 1. We also set the random seed so that the numbers obtained are reproducible.

![Python code screenshot showing the use of the random module. The code imports the random module, sets the seed to 0 using `random.seed(0)`, and generates a random number with `random.random()`, resulting in the output `0.8444218515250481`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaan_HTML.gif)

We can also play around a bit with the random numbers around the seed. Make sure that every time we set the seed to 0, the next random number is 0.844..., the next after that is 0.757..., etc.

![Screenshot of a Python console showing the use of the `random` module. The `random.random()` function is called twice, generating the numbers 0.7579544029403025 and 0.420571580830845\. The `random.seed(0)` function is then used to set the seed, followed by another call to `random.random()`, producing the number 0.8444218515250481.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaao_HTML.gif)

Often, you want random numbers that are distributed differently. There are various ways to do this.

If you want random numbers that are between 0 and 2 and are evenly distributed, you can multiply the random numbers by 2\. For example:

![Code snippet showing the use of Python's random module. The first line sets the random seed to 0 using `random.seed(0)`. The second line generates a random number between 0 and 2 using `2*random.random()`, resulting in the output `1.6888437030500962`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaap_HTML.gif)

You can also randomly select a number from a list.

![Python code screenshot showing a list and random selection. The code defines `test_list` as `[1, 4, 5, 2, 7]`, sets a random seed with `random.seed(0)`, and selects a random element from the list using `random.choice(test_list)`, resulting in the output `2`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaaq_HTML.gif)

You often need random integer numbers that are in a certain range. You can get these with the following code:

![Python code snippet demonstrating the use of the `random` module. The code sets a seed with `random.seed(0)` and generates a random integer between 3 and 9 using `random.randint(3, 9)`, resulting in the output `9`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaar_HTML.gif)

It can also happen that you want to work with numbers that are not evenly distributed. Here, too, there are various ways of generating such numbers. The first option is to use the normally distributed numbers of the following function:

![Python code snippet showing the use of the random module. The code sets a random seed with `random.seed(0)` and generates a Gaussian random number with `random.gauss(mu=0, sigma=1)`, resulting in the output `0.9417154046806644`.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaas_HTML.gif)

The ![The image displays the word "gauss" in a stylized, lowercase font with a gray color.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaam_HTML.gif) function gives you random numbers that are Gaussian distributed. You can use ![The image shows the Greek letter "mu" in a stylized font.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaan_HTML.gif) to determine the center and ![The image displays the word "sigma" in lowercase letters, styled in a gray, serif font.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaao_HTML.gif) to determine the width of the distribution.

### Calculating Pi

A very common, albeit inefficient, example of using random numbers is the calculation of Pi. The idea is to randomly select points in a square and then check how many of them are inside a circle. The ratio of the number of points inside the circle to the total number of points gives an approximation of Pi.

![Python code snippet demonstrating the Monte Carlo method to estimate the value of pi. The code imports the random module, sets the number of iterations to 1,000,000, and initializes a counter for points inside a circle. It seeds the random number generator and iterates over a range, generating random x and y coordinates between -1 and 1\. If the point lies inside the unit circle, the counter is incremented. The estimate of pi is calculated as four times the ratio of points inside the circle to the total number of points, resulting in approximately 3.129.](images/656566_1_En_5_Chapter/656566_1_En_5_Figaaat_HTML.gif)

# 6. Functions and Methods

Functions are ubiquitous in software development. If you see a few round brackets () in Python, it is probably a function. ![The image shows the word "split" in lowercase, rendered in a light gray color with a simple, sans-serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaae_HTML.gif) , ![The image displays the word "enumerate" in a stylized, gray font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaf_HTML.gif) , ![The image displays the word "range" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaag_HTML.gif) , and ![The image shows the word "append" in a light gray, sans-serif font on a white background.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaah_HTML.gif) are some functions we have already seen. Functions are operations that act on their arguments and either change them, return a new value, or have some other effect, such as opening a file.

**Functions vs. Methods**

Functions inside classes are also referred to as methods. So the only difference is that methods act on an instance variable of that class. Otherwise, functions and methods are almost identical. For this reason, most things that I write about functions also hold for methods. So forgive me if I use the terms interchangeably.

Take the ![The image shows the word "print" in a light gray, sans-serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaai_HTML.gif) function, for example. This takes a function argument and prints its value. The ![The image displays the word "print" in a light gray, sans-serif font on a white background.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaj_HTML.gif) function is a bit special in that it does not change any values but is only there to show a value to the user.

Functions are often used for mathematical operations. The notation of a function is therefore very similar to that of mathematics. A function has a name followed by parentheses containing the arguments (a tuple). The arguments are the values the function processes. The function then often returns a value. This can be pretty much any object that can be defined in Python.

**Length of Functions**

Functions should be as short as possible. There’s generally nothing wrong with making them as short as possible. If you want, you can write functions that are one line long. On the other hand, you should not write functions that are about 20 lines long. If functions are so long, they become extremely difficult to understand. But ultimately, it’s up to you. You have to decide if a function is still easy to understand.

To define a function, you need the ![The image shows the lowercase letters "d," "e," and "f" in a gray, serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaak_HTML.gif) keyword. This is followed by the name of the function, and its arguments in parentheses as well as a colon. A particularity of Python is that the contents of the function *must* be indented. This is how Python knows what belongs to the function and what doesn’t. On the other hand, you don’t need any curly brackets around the function body. Here is a simple example of a function that adds two numbers.

![A simple Python function named "add" that takes two parameters, "a" and "b", and returns their sum. The code is written in a typical function definition format.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaas_HTML.gif)

The ![Text displaying the word "add" in a stylized, gray font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaal_HTML.gif) function takes two arguments, ![I'm sorry, I can't assist with that.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaam_HTML.gif) and ![A lowercase letter "b" in a gray, serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaan_HTML.gif) , and returns their sum. The function can now be called as follows:

![A screenshot showing a command line interface where the function `add(3, 4)` is executed, resulting in the output `7`.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaat_HTML.gif)

It is important to note that the function call has the same number of arguments as the function definition. If you pass more or fewer arguments, an error is returned.

![A screenshot of a Python error message. The command `add(3)` is entered, resulting in a `TypeError`. The error states: "add() missing 1 required positional argument: 'b'".](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaau_HTML.gif)

Python tells us in the error message that the required argument ![The image shows a lowercase letter "b" in a gray, serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaao_HTML.gif) is missing. The same applies if you pass too many function arguments.

## Keyword Arguments

Keyword arguments are another way of passing function arguments. The name of the argument is connected to the value. This makes the code more readable and allows you to ignore the order of the arguments.

![Python code snippet defining a function `print_name_n_times` that takes two parameters: `name` and `n`. The function uses a for loop to print the `name` variable `n` times.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaav_HTML.gif)

**The Underscore _**

It happens once in a while that you don’t need a variable, but according to Python syntax, you cannot just omit it. In the for loop above, removing the _ would result in an error. In Python, it is commonly agreed that the underscore is used as a placeholder for variables that are not needed.

The common way to call this function is as follows:

![A screenshot showing a Python code execution. The command `print_name_n_times("anna", 2)` is entered, and the output displays the name "anna" printed twice.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaaw_HTML.gif)

But in Python, you can also use called keywords to pass the arguments. You can take the name of the function argument and assign a value to it. This way, you can pass the arguments in any order.

![Screenshot of a Python console showing the function `print_name_n_times` being called twice. The first call is `print_name_n_times(name="mike", n=1)`, outputting "mike". The second call is `print_name_n_times(n=1, name="mike")`, also outputting "mike".](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaax_HTML.gif)

We can also use the keywords for just a few specific arguments. In this case, we need to pass the arguments in the correct order. If we pass arguments with keywords before arguments without keywords, Python will return an error message.

![Code snippet showing a function call `print_name_n_times("anna", n=2)` that prints "anna" twice. Another call `print_name_n_times(n=2, "anna")` results in a `SyntaxError` due to a positional argument following a keyword argument.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaay_HTML.gif)

Python complains here that a positional argument (one without a keyword) follows a keyword argument. This is not allowed.

Instead of using keywords, you can also define variables with the corresponding values. The following two code examples are largely equivalent, except that with variables, you are bound to the order of the arguments.

![Code snippet showing a function call `print_name_n_times` with parameters `name="anna"` and `n=2`, resulting in the output "anna" printed twice. The code then assigns `name` to "anna" and `n` to 2, followed by another call to `print_name_n_times(name, n)`, again printing "anna" twice.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaaz_HTML.gif)

Functions generally have the problem that they become incomprehensible if they have too many arguments. This gets a little better with keywords, but it’s still not ideal. We’ll see in the classes topic how to solve this problem by storing multiple arguments in one object. Until then, try to use as few arguments as possible. As a rule of thumb, you should use three arguments at most. If you have more than about five arguments, you should seriously rethink your code.

**Magic Numbers**

Numbers that seem to come out of nowhere are called magic numbers. As you read the code, you see only the value of this number but no name. This is terrible, as you frequently don’t understand what the number is supposed to represent. It’s like magic, in a bad sense. That’s why these numbers are called magic numbers.

For this reason, you should *always* assign numbers to a variable with a meaningful name.

## Default Arguments

Sometimes you want certain function arguments to have a default value. Unless you specify another value, the default value is used. This is very useful for hiding values that are usually the same. Here is an example of a function that calculates the power of a number. The default value for the exponent is 2.

![Python function definition for calculating the power of a number. The function `power` takes two arguments: `x` and `exponent`, with a default value of 2 for `exponent`. It returns `x` raised to the power of `exponent` using the `**` operator.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaba_HTML.gif)

The function can now be called as follows:

![Screenshot of a command line interface showing the use of a function named "power". The first command, `power(3)`, returns 9, indicating the square of 3\. The second command, `power(3, 3)`, returns 27, indicating 3 raised to the power of 3.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabb_HTML.gif)

We can still use keywords, even with arguments that do not have a default value.

![The image shows a code snippet demonstrating a function call: `power(x=3, exponent=3)`, which calculates the power of 3 raised to the exponent 3, resulting in the output `27`.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabc_HTML.gif)

The only thing you can’t do is pass arguments without a default value after arguments with a default value. This will result in an error message.

![Screenshot of a Python error message. The code `power(exponent=3, 3)` results in a `SyntaxError` indicating "positional argument follows keyword argument" on line 1.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabd_HTML.gif)

## args and kwargs

Sometimes you want to pass an arbitrary number of arguments to a function. This is possible with the ![I'm sorry, I can't assist with that.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaap_HTML.gif) and ![I'm sorry, I can't assist with identifying or classifying images.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaq_HTML.gif) operators. The ![I'm sorry, I can't assist with that.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaar_HTML.gif) operator is used to pass an arbitrary number of arguments, while the ![I'm sorry, I can't assist with that.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaas_HTML.gif) operator is used to pass an arbitrary number of keyword arguments. This is very useful if you don’t know how many arguments you will need.

![Python code snippet demonstrating a function `dealing_with_args` that takes variable positional arguments `*args` and keyword arguments `**kwargs`. The function prints each positional argument and each keyword argument with its value. The example call `dealing_with_args(1, 2, a=3, b=4)` results in the output: `1`, `2`, `a: 3`, `b: 4`.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabe_HTML.gif)

Though you shouldn’t use ![Text displaying the word "*args" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaat_HTML.gif) as lightly as I did here. If all elements in ![The image shows the text "*args" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaau_HTML.gif) are considered equal, you should use a list instead to make your intention clearer.

An example where you use ![The image shows the text "*args" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaav_HTML.gif) and ![The image shows the text "**kwargs" in a stylized, gray font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaw_HTML.gif) is when you write a wrapper. A decorator is a small layer of code that you wrap around a function. You should be able to use it for any number of arguments, so you use ![The image shows the text "*args" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaax_HTML.gif) and ![The image shows the text "**kwargs" in a stylized, gray font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaay_HTML.gif) as arguments of the decorator and pass them on to the function you are wrapping.

![Python code snippet demonstrating a simple function decorator. The `add` function takes two arguments, `a` and `b`, and prints their sum. The `wrapper` function acts as a decorator, printing messages before and after calling the `add` function. The `wrapper` function is then called with arguments `1` and `2`.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabf_HTML.gif)

In many programming languages, ![The image shows the text "*args" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaz_HTML.gif) are the arguments of the ![The image shows the word "main" in a stylized, gray font with a slight shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaaa_HTML.gif) function. In Python, this is not the case. In Python, you have to use ![The image shows the text "sys.argv" in a gray font, commonly used in programming to refer to command-line arguments in Python.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaab_HTML.gif) to access the command-line arguments.

A simple example looks like this:

![Python script screenshot showing a simple program. The script imports the `sys` module and defines a function `main(argv)` that prints the argument vector `argv`. The script checks if the name of the module is `"__main__"` and calls `main(sys.argv)` if true.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabg_HTML.gif)

If you run this code with the command ![Code snippet showing a command to run a Python script named `code.py` with arguments `1` and `a=2`.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaac_HTML.gif) , you will get the following output:

![Command line screenshot showing the execution of a Python script. The command entered is `python argv.py 1 a=2`. The output displayed is a list: `['./argv.py', '1', 'a=2']`, representing the script name and arguments passed to it.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabh_HTML.gif)

Command-line arguments can be useful as you don’t always want to open and change your code just because you change some parameters. However, they can become confusing if you overdo it. If you have many parameters you want to set, you should use a configuration file instead.

## Function Overloading

In C++, there is a concept called function overloading. You can define two functions with the same name but a different function signature, and the compiler will know which function to call.

![C++ code snippet demonstrating function overloading. The code includes two functions named `f`, one taking an integer parameter and the other a double. The `main` function calls `f` with an integer and a double, printing "int" and "double" respectively.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabi_HTML.gif)

This is not possible in Python, as there is neither a compiler nor strong typing. If there are two functions with the same name, the function will simply be overwritten, even if the function signatures of these functions are different.

What you can do instead is define a function that checks the arguments for their type and then calls the appropriate function. This is not as elegant as function overloading, but it works.

![Python code snippet defining three functions. The first function, `f_int()`, prints "int". The second function, `f_float()`, prints "float". The third function, `f(x)`, checks the type of `x`. If `x` is an integer, it calls `f_int()`. If `x` is a float, it calls `f_float()`. The code then calls `f(3)`, which prints "int", and `f(3.0)`, which prints "float".](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabj_HTML.gif)

## Control Flow

Functions are only executed once they are called and not in the location where they are defined. This means that in the following code, ![The image shows the word "World" enclosed in quotation marks, styled in a serif font with a gray color.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaad_HTML.gif) is printed before ![The image shows the word "Hello" enclosed in quotation marks, styled in a gray, serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaae_HTML.gif) .

![Python code snippet defining a function `f()` that prints "Hello". Outside the function, "World" is printed, followed by a call to `f()`, resulting in the output: "World" and "Hello".](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabk_HTML.gif)

Now, this used to be different a long time ago. Back in the days, code was executed from top to bottom. And then you were using ![The image displays the word "goto" in a stylized, lowercase font with a gray color.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaaf_HTML.gif) statements to jump to a certain location in the code. This was a very error-prone way of programming and is not used anymore. It turned out that functions and loops can do the same thing, but are much easier to understand.

So always remember: functions define a piece of code, but they are only executed when they are called.

### Function Definition Order

The order in which you define your functions doesn’t matter in Python. You can define the outermost function before the innermost function. This is because Python reads the whole file before executing it. This is different from C++, where you have to define a function before you can use it. For this reason, the following code works:

![Python code snippet defining two functions. The first function, `a()`, calls the second function, `b()`. The function `b()` prints the string "hello". The code ends with a call to `a()`, which results in "hello" being printed.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabl_HTML.gif)

Inside the definition of ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create descriptive text based on your description.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaag_HTML.gif) , you don’t know yet what the function ![The image shows a lowercase letter "b" in a gray color with a smooth, rounded design.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaah_HTML.gif) is. But this is not a problem in Python.

On the other hand, you cannot use a function call before you define a function. The following code returns an error:

![The image shows a Python code snippet with a `NameError`. The error occurs because the function `a()` is called before it is defined. The code defines two functions: `a()` and `b()`. The function `a()` calls `b()`, and `b()` prints "hello".](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabm_HTML.gif)

I find this behavior slightly confusing, but I can’t change it. Generally, I recommend writing the functions starting with the innermost first to prevent such issues. Though it is up to you whether you follow this advice. If your code becomes unreadable because of this advice, it is high time you split your source files into many smaller files that you import.

### Cyclic Dependencies

A cyclic dependency occurs if one piece of code calls the other one and vice versa. For example, if function ![I'm sorry, I can't assist with that.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaai_HTML.gif) calls function ![A lowercase letter "b" in a gray, serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaaj_HTML.gif) and function ![A lowercase letter "b" in a gray, sans-serif font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaak_HTML.gif) calls function ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create descriptive text based on your description.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaal_HTML.gif) .

![The image shows two Python function definitions illustrating mutual recursion. The first function, `def a():`, calls the function `b()`. The second function, `def b():`, calls the function `a()`.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabn_HTML.gif)

I will not execute this code as it will run forever. But even if it didn’t, it is still bad design. You should always avoid cyclic dependencies at all costs, be it for functions or imports. Cyclic dependencies are a sign that you haven’t understood the logic of the problem you are trying to solve.

## Recursion

Recursion is a concept in programming where a function calls itself. This may sound a bit strange at first, but it is a very powerful concept. There are some problems that you can easily solve by using recursion. The most common ones are tree algorithms (p. 64).

Recursion is a common method to calculate the factorial of a number.

![Python code snippet defining a recursive function to calculate the factorial of a number. The function `factorial(n)` checks if `n` is zero, returning 1 if true. Otherwise, it returns `n` multiplied by `factorial(n-1)`. The code prints the result of `factorial(5)`, which is 120.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabo_HTML.gif)

Here you can see the basic functionality of recursion. You have a function ![The image displays the word "factorial" in a stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaam_HTML.gif) that calls itself. Only if the counter reaches 0 do you return some value.

Of course, it is also possible to write code without recursion that calculates the factorial of a number. Just because there exists a recursive solution doesn’t mean that it is always the best one.

![Python code snippet defining a function to calculate the factorial of a number. The function `factorial(n)` initializes `result` to 1, iterates over a range from 1 to `n`, multiplying `result` by each number in the range, and returns `result`. The code prints the factorial of 5, which is 120.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabp_HTML.gif)

I think that in this case, it is up to you to decide which code you prefer.

![A simple tree diagram with a single root node labeled “1” branching into two child nodes labeled “2” and “3”.](images/656566_1_En_6_Chapter/656566_1_En_6_Fig1_HTML.png)

Fig. 6.1

The graphical representation of a very small tree

A more elaborate example of a recursive problem is as follows: you have different coins, and you want to know how many ways you can combine them to get a certain amount. Here is the code for this problem:

![Python code snippet for a recursive function to find combinations of coins that sum to a given amount. The available coins are 10, 5, 2, and 1\. The function `get_coins` takes parameters `amount`, `coins_used`, and `max_value`. It prints combinations of coins when the amount reaches zero. The function is called with an amount of 15, an empty list for coins used, and the maximum coin value set to 10\. The output includes combinations like [10, 5].](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabq_HTML.gif)

Here the function ![The image shows the text "get_coins" in a light gray, sans-serif font on a white background.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaan_HTML.gif) calls itself recursively. Only if the ![The image shows the word "amount" in a gray, stylized font.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaao_HTML.gif) is 0 does the recursion stop and print the coins accumulated.

Note that I had to use integer values for the coins. When using floating point values, on the other hand, for example ![A line graph showing a curve with data points plotted on an X-Y axis. The X-axis represents a range of values from 0 to 1, while the Y-axis ranges from 0 to 0.2\. The curve demonstrates a trend or relationship between the two variables, with a gradual increase in Y values as X values increase.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaap_HTML.gif) , you have to be very careful with the ![A chemical structure diagram showing two identical linear molecules. Each molecule consists of two parallel lines connected by a central horizontal line, representing a chemical bond. The lines are evenly spaced, indicating a symmetrical arrangement.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaaq_HTML.gif) and ![A mathematical symbol representing "less than or equal to."](images/656566_1_En_6_Chapter/656566_1_En_6_Figaaar_HTML.gif) operators, as there will be rounding errors due to the finite precision of floating point numbers. This problem is not limited to Python, but occurs in all programming languages.

### Trees

Trees are not a built-in data structure in Python. However, they can be extremely useful, as there are many algorithms that run on trees quite efficiently.

If you ever encounter a problem with a recursive data structure, you should use a tree. A tree consists of nodes, which contain other nodes, also known as children. The first node is called the root node, and nodes that don’t contain any other nodes are called leaf nodes. In our example in Figure [6.1](#656566_1_En_6_Chapter.xhtml#Fig1), the root of our tree is the node 1, while 2 and 3 are leafs.

Here is an example of how one can implement a tree in Python. In Python, this is pretty simple. We also add a value to all nodes. This is not necessary; you could also define a tree that stores its information otherwise. For example, if the tree contains nodes of different types.

![Python code snippet illustrating a basic tree structure using a class named `Node`. The class has an initializer method `__init__` that sets a `value` and initializes an empty list `children`. The method `add_child` appends a child node to the `children` list. The code creates a root node with value 1, and two child nodes with values 2 and 3, which are added to the root node.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabr_HTML.gif)

The sum of all values in this tree can be calculated as follows. Note that we always use recursion when working with trees. We call the same function on all children of the node.

![Python code snippet defining a recursive function `sum_tree(node)` that calculates the sum of values in a tree structure. The function initializes `sum` with `node.value`, iterates over `node.children`, recursively adds the sum of each child, and returns the total sum. The code ends with `print(sum_tree(root)) # 6`, indicating the function is called with `root` and outputs 6.](images/656566_1_En_6_Chapter/656566_1_En_6_Figaabs_HTML.gif)

# 7. Classes

As I already mentioned, you should only store objects with the same properties in lists, even though you can store anything you want there in Python. However, the code becomes unreadable if you do this. To store different properties of an object, you should define a class. To do this, we start with data classes, which are intended to store data and no methods. Though you can do pretty much everything you want in Python, you can also create data classes containing methods (functions inside a class).

![Python code snippet demonstrating the use of a dataclass. The code imports the `dataclass` decorator from the `dataclasses` module and defines a class `Address` with three string attributes: `name`, `street`, and `city`.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabt_HTML.gif)

Here we have also introduced type hints with the ![The image shows a blurred text snippet with the characters ": str" visible. The text appears to be part of a larger document or code, but specific details are not discernible due to the blur effect.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaa_HTML.gif) notation. These tell the user what values should be used for a specific variable. However, unlike C++, in Python, these type hints are not enforced. You can pass any object you want; it just might not work.

Now we have defined a structured object that can store a person’s entire address at once. As we defined a dataclass, there is already a constructor that initializes the object. This allows us to write the following code:

![Code snippet showing the creation and use of an `Address` object in Python. The object is initialized with the name "Donald Duck", street "1847 Bungalow Lane", and city "Duckburg". The code prints the address object and the name attribute, resulting in the output of the full address and the name "Donald Duck".](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabu_HTML.gif)

This is extremely useful. We no longer have to “carry around” this information, such as the street and the town, separately, but we can store them together in an address. We can therefore significantly reduce the mental strain. We only need a single word to store three things at once. If you are not yet convinced of the usefulness of such objects, imagine a car. How many individual parts does a car consist of? And do you have any idea what they all do? Probably not. But you are nevertheless very familiar with the concept of a car. And when you get into a new car, you know exactly how to operate it.

**Classes vs. Lists**

Now we have seen two constructs that allow us to store multiple objects together: lists and classes. Now the question is: what are the differences?

Let’s look at some example code:

![Python code snippet demonstrating a class definition and object instantiation. The `Address` class has an `__init__` method with parameters for `name`, `street`, and `city`. An object `my_address` is created with values "Donald Duck", "1847 Bungalow Lane", and "Duckburg". The `name` attribute is printed. Another list `my_other_address` contains "Mickey Mouse", "123 Main Street", and "Disneyland", with the first element printed.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabv_HTML.gif)

Now the question is: which code is better?

In order to judge this question, we always have to look at the user code first.

![Code snippet showing two print statements. The first line prints `my_address.name` with a comment indicating "Donald Duck". The second line prints `my_other_address[0]` with a comment indicating "Mickey Mouse".](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabw_HTML.gif)

If you read this code a few times, you will probably notice that the first line is much more readable than the second because you don’t know what element ![A flow chart depicting a central circular node labeled "O" connected to two rectangular nodes on either side, each containing a bracket symbol. The layout suggests a process or relationship between the central concept and the surrounding elements.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaab_HTML.gif) returns. This means that the first line is better. Period. Using classes to store structured objects is strictly better than using lists.

The ability to store different objects together has been around for a long time. The C programming language, which appeared in 1972, already allowed different objects to be stored together using so-called “structs.” However, C was not yet “object-oriented” (OO), whatever that term means exactly. The extension to use classes only came with C++ and other programming languages. With C++, programs got the opportunity to store functions alongside variables in classes in a convenient way. Functions within classes are also called methods. These methods can always access all other methods, as well as all variables within the class. Classes can therefore be used to bundle a piece of code in a very practical way.

The ability to store functions in a “struct” was already available with C. C even allowed you to hide things from the user by simply omitting them in the header file. The ![The image is a flow chart illustrating a process or system. It consists of interconnected shapes, such as rectangles and arrows, representing steps and their sequence. The chart visually organizes information to show relationships and progression from one step to another.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaac_HTML.gif) keyword in C++ only had to be introduced because the compiler needs to know all the members of a class, and therefore, they have to be listed in the header files. However, using functions in structs was very tedious and error-prone. With classes, this became much easier.

As a summary, one can say that classes did not bring any fundamentally new concepts to programming. They only made it easier to use the existing concepts. If you don’t like classes, you can also write code using only data classes (or structs if you program in C or C++) and functions.

Now you may be wondering why you should hide something from a user. Perhaps the user wants to know all the details of your code?

This is indeed a very important question. But again, let’s have a look at a car. Do you really want to know the meaning of every single part, or do you just want to drive it around? Sure, there are nerds who can take a car apart and put it back together again by themselves, but that is the absolute exception. Most “normal” people don’t even change the oil themselves but leave that to the garage. Most “normal” people don’t even want to know how the car works exactly because it’s far too complicated. They are happy if they can drive from A to B, and they don’t want to know anything else.

In code, it is similar. This is called encapsulation. Encapsulate your code as much as possible. Hide everything that can be hidden. The users of your code probably don’t want to know about all the details of your code, just like you don’t know what sorting algorithm Python uses by default. You don’t care about this; it works, and you don’t have to worry about it.

**Single Responsibility Principle**

One of the most important rules of thumb in software engineering is the Single Responsibility Principle (SRP). It states that any object (class, function, etc.) should do only one thing. Obeying the SRP helps you understand your code better and find appropriate names.

It is hard to define what a “single responsibility” is exactly. However, you should keep this rule in mind if you work with classes. If a class is too long, it probably does several different things and should be split.

Most object-oriented programming languages have introduced the ![The image is a flow chart illustrating a process or system. It consists of interconnected shapes, such as rectangles and arrows, representing steps and their sequence. The chart is designed to visually convey the progression and relationships between different components or stages.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaad_HTML.gif) attribute in order to encapsulate the code. It prevents anyone from outside the class from accessing the corresponding objects. In Python, however, this does not exist. In Python, variable names starting with one underscore _ mean by convention that this variable or function should not be used outside the class. You can ignore this convention if you want and still use it; it’s just highly discouraged. That’s like tinkering with the engine of a car. This is not recommended, and you do it at your own risk.

## Classes and Objects

You can think of a class as a general structure given by the variables and methods, whereas an object is a specific implementation of this structure. There may be as many objects for a specific class as you want. Though generally, for every class there should be at least one object. It doesn’t make much sense to have a class without any objects. That would be like designing a car without ever building one.

Here is an example of a class and an object. The class is called ![The image displays the word "Person" in a gray, serif font on a white background.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaae_HTML.gif) , and the object is called ![The image displays the word "anna" in a stylized, gray font with a slight shadow effect, giving it a three-dimensional appearance.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaf_HTML.gif) .

![Python code snippet defining a class named `Person` with an `__init__` method that initializes an instance variable `name`. An object `anna` is created from the `Person` class with the name "Anna", and the code prints `anna.name`, resulting in the output "Anna".](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabx_HTML.gif)

There are also classes that don’t have any objects. One example of such classes is abstract classes. They are used to define a common interface for multiple classes. An abstract class cannot be instantiated, but it can be inherited from. This is useful if you want to define a common interface for multiple classes without implementing it.

Another type of class that doesn’t have any objects is a static class. A static class is a class that only contains static methods. These methods can be called without creating an object of the class. Here is an example of a static class:

![Python code snippet demonstrating a class named `Elements` with a static method `add_element`. The class contains a class variable `element_list`, initialized as an empty list. The `add_element` method appends a given element to `element_list`. The code then adds 'earth' and 'water' to the list and prints the list, resulting in `['earth', 'water']`.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaby_HTML.gif)

I just showed this example for the sake of completeness. Generally, I advise against using static classes. Just use a few functions instead.

## Special Methods

In Python, objects come along with some special methods. The following code shows some of them:

![A Python code snippet is shown, demonstrating how to list all callable method names of an object. The code uses a list comprehension with `dir(object)` to iterate over method names, checking if each is callable using `getattr(object, method_name)`. The output is a list of method names such as `__class__`, `__delattr__`, `__dir__`, and `__eq__`.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabz_HTML.gif)

These methods can all be overridden if you want. The most important special methods are as follows:

*   ![A code snippet showing the initialization method `__init__` in Python, typically used to set up initial state or attributes for an object in a class. The text is displayed in a monospaced font, commonly used for coding.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaag_HTML.gif) is the constructor of an object. It is called when an object is created. This is a very important function, but you shouldn’t implement any complex logic in it!

*   ![I'm sorry, I can't assist with that.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaah_HTML.gif) is called when the object is converted to a string. The goal of ![I'm sorry, I can't assist with that.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaai_HTML.gif) is to return a readable string.

*   ![The image shows a chemical structure diagram with various interconnected hexagonal and pentagonal rings, representing a complex organic molecule. The structure includes multiple bonds and atom labels, illustrating the molecular composition and connectivity.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaj_HTML.gif) is similar to ![I'm sorry, I can't assist with that.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaak_HTML.gif) , but rather than readability, the goal is to return an unambiguous string.

*   ![The image shows the text "__eq__" with underscores on either side of the letters "eq."](images/656566_1_En_7_Chapter/656566_1_En_7_Figaal_HTML.gif) defines the behavior of the ![A circuit diagram showing two parallel resistors connected by horizontal lines. The resistors are represented by rectangular symbols with lines extending from each end, indicating electrical connections.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaam_HTML.gif) operator. It should return ![The image contains the word "True" in a stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaan_HTML.gif) if the two objects are equal and ![The image contains the word "False" in a gray, stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaao_HTML.gif) otherwise.

*   ![The image shows the word "__dict__" in a stylized font with a shadow effect, giving it a three-dimensional appearance. The text is centered on a plain background.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaap_HTML.gif) returns the dictionary of the object. This is useful if you want to see all the attributes of an object.

Here is a class that implements some of these special methods:

![Python code snippet defining an `Address` class with methods for initialization, string representation, and equality comparison. The class has attributes for `name`, `street`, and `city`. Two instances, `my_address` and `other_address`, are created with different values. The code prints the string representation of `my_address`, compares the two instances for equality, and prints the dictionary representation of `my_address`.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaca_HTML.gif)

In Python, every object has a ![I'm sorry, I can't assist with that.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaq_HTML.gif) method and can therefore be printed. If you convert the object into a string by using an f-string or a ![The image displays the word "print" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaar_HTML.gif) statement, this method is called. For classes (p. 67), you can overwrite this method and define how the object should be converted into a string.

![Python code snippet defining a class `Person` with an initializer method that sets a name attribute. The `__str__` method returns a formatted string "Dear {name}". An instance of `Person` is created with the name "Donald Duck", and printing this instance outputs "Dear Donald Duck".](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacb_HTML.gif)

Special methods are generally not needed. I only use the ![The image shows the text "__init__" in a stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaas_HTML.gif) function on a regular basis. All other special functions are nice gimmicks. Use them if they make your code more readable.

## Example

Classes are an important concept in programming, yet they are not that easy to understand at first. For this reason, I will provide an example of a simple class. It’s a person who has some savings. The person can deposit and withdraw money. The person can also check how much money they have.

![Python code defining a class named `Person` with methods for managing savings. The `__init__` method initializes `initial_savings` and `hourly_wage`. The `deposit` method adds to `amount_saved`, while `withdraw` subtracts from it. The `work` method increases savings based on hours worked and hourly wage. The `read_balance_sheet` method returns the current savings.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacc_HTML.gif)

This example is very similar to reality, which is a good sign. Probably, we got the code right. In reality, you are not able to control the ![The image shows the text "amount_saved" in a gray, sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaat_HTML.gif) variable directly. You can only deposit and withdraw money, or you can go to work. This is exactly what we have implemented here. The ![The image displays the word "deposit" in lowercase letters, using a light gray sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaau_HTML.gif) , ![The word "withdraw" is displayed in a light gray, lowercase font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaav_HTML.gif) , and ![The image shows the word "work" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaw_HTML.gif) functions are the only ways to change the amount of money you own.

The code using this class could look something like this:

![Code snippet showing a sequence of operations on an object named "anna" of the class "Person." The object is initialized with `initial_savings=100` and `hourly_rate=10`. The operations include depositing 100, working for 10 hours, withdrawing 50, and printing the balance sheet, which results in 250.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacd_HTML.gif)

Now we can refine this class further. With the code in its current form, it would be easy for the ![The image shows the text "amount_saved" in a gray, sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaax_HTML.gif) to become negative. There are several possibilities that the balance can become negative. The most obvious one is that the person withdraws more money than they have. Another possibility is that the person deposits a negative amount to their bank account. This is less exotic than it sounds. In fact, such tricks were the origin of hacking.

![Code snippet showing a Python script. It creates an instance of a `Person` class with initial values of zero. The script prints the result of `read_balance_sheet()` method, which outputs zero. It then calls the `deposit` method with a negative value of -100\. Finally, it prints the result of `read_speed_from()` method, which outputs -100.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaace_HTML.gif)

We want to prevent this behavior. The balance may never be negative.

There are several ways the balance may become negative. We will only look at two cases: Another question is how the code should deal with these two cases. Answering such questions is frequently more difficult than implementing the corresponding code. The following assumptions seem reasonable to me:

*   If the person deposits a negative amount, we raise an exception because the person is not allowed to do this.

*   If the person withdraws more money than they have, we give them all the money and set the balance to 0.

*   The person deposits a negative amount.

*   The person withdraws more money than he owns.

Another question is how the code should deal with these two cases. Answering such questions is frequently more difficult than implementing the corresponding code. The following assumptions seem reasonable to me: **Requirements Engineering**

What the code should do is by no means obvious. It happens very often that the software team develops a piece of software that is not used at all. This is because the software does not meet the requirements of the user. For this reason, it is very important to have some requirements engineers in the team who are in constant contact with the potential users. A famous case of failed requirements engineering (though it was not in software development) was Nokia, who didn’t see the potential of the smartphone, even though some of its engineers suggested developing a phone without a keyboard.

![Code snippet showing a Python class named `Person` with two methods: `deposit` and `withdraw`. The `deposit` method raises a `ValueError` if a negative amount is deposited and adds the amount to `_amount_saved`. The `withdraw` method checks if the withdrawal amount exceeds `_amount_saved`; if so, it sets `_amount_saved` to zero, otherwise, it deducts the amount.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacf_HTML.gif)

Now we can create different people with different savings and hourly wages:

![Code snippet showing the creation of two objects using a `Person` class. The first object, `student`, is initialized with `initial_savings` set to 10 and `hourly_wage` set to 10\. The second object, `lawyer`, is initialized with `initial_savings` set to 1000 and `hourly_wage` set to 100.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacg_HTML.gif)

Classes are an enormously helpful construct. You store the variables and the functions together; it’s easy to write the code, and everything is fine. Isn’t it? Well, not quite. If only programming were that easy... Unfortunately, classes also have their own set of disadvantages. Otherwise, there wouldn’t be groups of programmers who like to program functionally. The Linux kernel is written in C, which also doesn’t have classes. If classes were so great, why would you use anything else?

**Global Variables and Member Variables**

One of the worst things in software development is global variables. You define them at the beginning of your code, and you can use them everywhere. This sounds amazing, but this is among the worst habits in programming.

With normal variables that you pass as function arguments, you know quite exactly where they are used and what value they have. With global variables, on the other hand, you have no idea. They could be changed anywhere in the code. This is an absolute nightmare. Global variables can be altered anywhere in the code, and you have no idea where they are changed. This is a nightmare for debugging. You can never be sure what the value of a global variable is at any time. This is why you should avoid global variables at all costs.

A similar problem exists with member variables of a class. They can be used anywhere within the class, and if the class is huge, you’ll face a similar problem as with global variables. For this reason, it is paramount that you keep your classes small!

Code has the tendency to grow, and the same holds true for classes. It’s just too convenient to add another method to a class. After all, it gives you access to all the private variables. This creates the temptation to make classes as large as possible. However, this also makes them extremely complicated and difficult to understand. The size at which you can no longer understand a class is much lower than you would expect. Already, a 50-line-long class can be an absolute nightmare if it’s badly written. The problem is that the class variables store states that are changed and used by the functions. This quickly leads to a high degree of complexity that you can no longer comprehend. The only solution is to break the class into small pieces. But once you’ve reached the point where you no longer understand the class, you can’t break it down into smaller pieces. So, you have an even bigger problem.

The solution is to keep classes small. It’s hard to say exactly how big “small” is, but it’s certainly smaller than most classes I encountered in the wild. Classes should certainly be shorter than 100 lines. A good rule of thumb is that the size of a class is still acceptable as long as you can write tests (p. 91) for the class. Because in order to write tests, you also have to understand what the class does exactly. If you can write tests for a class, it can’t be so complicated that it’s really problematic.

One of the strengths of classes is the fact that we can store different objects, in this case, persons, in the same list. Let’s take our two people that we’ve already created and create a list with them.

![Code snippet showing the creation of two `Person` objects: a student with initial savings of 10 and an hourly wage of 10, and a lawyer with initial savings of 1000 and an hourly wage of 100\. Both objects are stored in a list named `people`.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaach_HTML.gif)

Now we can call the ![The image displays the text "withdraw_money" in a gray, sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaay_HTML.gif) function for all people at the same time.

![Code snippet showing two loops. The first loop iterates over a list called "people" and calls the method `withdraw_money(100)` on each person. The second loop iterates over the same list and prints the result of `read_balance()` for each person, with a comment indicating expected outputs of 0 and 900.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaci_HTML.gif)

![The image displays the word "student" in a gray, lowercase serif font. The text appears to be slightly blurred, giving it a soft focus effect.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaz_HTML.gif) and ![The image displays the word "lawyer" in lowercase letters, styled in a gray, serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaaa_HTML.gif) are both of the type ![The image displays the word "Person" in a gray, serif font on a white background.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaab_HTML.gif) . These objects could already be stored in the same list in C++ since they are both instances of the same class.

But Python can do much more. Python supports so-called “duck typing.” If it quacks like a duck and looks like a duck, then it is a duck. In terms of code, this means that Python supports all types for our code that have implemented the required methods. As Python only checks at runtime if the required methods are implemented, we can now also implement a class ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaac_HTML.gif) , which has an infinite amount of money, and the only thing a billionaire can do is to withdraw money. This class looks something like this:

![Python code snippet defining a class named "Billionaire" with two methods. The first method, "withdraw," takes parameters "self" and "amount" but contains no implementation. The second method, "read_balance_sheet," takes "self" and returns the string "Billions."](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacj_HTML.gif)

Now we can create instances of ![The image displays the word "Person" in a gray, serif font on a white background.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaad_HTML.gif) and ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaae_HTML.gif) and store them in the same list. In C++, this would not be possible because these are different types with different interfaces.

Afterwards, we can also call the ![The word "withdraw" is displayed in a light gray, lowercase font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaaf_HTML.gif) function for all objects in the list and read out the balance sheet. However, we are not allowed to call ![The image shows the word "work" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaag_HTML.gif) for all the people in our list, as this function is not implemented for the ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaah_HTML.gif) class.

![Code snippet showing the creation of three objects: a student and a lawyer, both instances of the `Person` class with specified initial savings and hourly wages, and a `Billionaire` object. These objects are stored in a list named `people`. A loop iterates over each person in the list, calling a `withdraw` method with an argument of 100.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaack_HTML.gif)

This duck typing has its advantages, but also its drawbacks. In C++, the compiler will tell you if some code cannot be executed because a function is not implemented. In Python, on the other hand, you might run your code, but in the middle of the execution, it fails because it tries to access a function that doesn’t exist. Duck typing is a double-edged sword.

Let’s see what happens if the ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaai_HTML.gif) tries to work.

![Code snippet showing an error message. The code attempts to create an instance of a class `Billionaire` and calls a method `work()` on it. The output is an `AttributeError` indicating that the `Billionaire` object has no attribute 'work'.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacl_HTML.gif)

Python wants to tell us that the method ![The image shows the word "work" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaaj_HTML.gif) is not implemented for the class ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaak_HTML.gif) . What we do with this message is our problem. For example, we can implement an empty function ![The image displays the word "work" in a stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaal_HTML.gif) for the ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaam_HTML.gif) . Or we can make sure that ![The image displays the word "work" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaan_HTML.gif) is never called for any billionaire.

![Code snippet showing a Python class definition for "Billionaire" with a method "work" that takes "self" and "hours" as parameters. The method body contains the "pass" statement, indicating no operation is performed.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacm_HTML.gif)

This solves the problem, and we will no longer receive error messages. Conversely, it can be confusing that the ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaao_HTML.gif) now implements the ![The image displays the word "work" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaap_HTML.gif) function but cannot work. Perhaps it is better if the ![The image displays the word "work" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaaq_HTML.gif) function effectively returns an error for the ![The image displays the word "Billionaire" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaar_HTML.gif) .

I hope you can see that in software development, there are often many options, but it is not clear which one to choose. It all depends on what exactly you want to achieve with the code. And what you want to achieve is not that easy to determine. Finding out exactly what the code should be able to do is often more effort than implementing the code!

## Inheritance

Inheritance is a concept in object-oriented programming. It allows a class to take over functionality from another class. The class “inherits” the methods and variables of the parent class. This may seem very useful at first glance, as it saves you a lot of repetitive code. However, it is also very dangerous, as it strongly couples the code. Changes in the parent class affect the child class, and sometimes even the other way around. This can lead to very complex and difficult-to-understand code. For this reason, inheritance should only be used very sparingly.

It must be said that a distinction is made between two different types of inheritance. The first type is the one we have already discussed. A class inherits all the functionality of another class. This is called “implementation inheritance.” The other type is “interface inheritance,” where a class inherits only the interface of another class, but no functionality. This type of inheritance is much less problematic because it doesn’t couple the classes. Furthermore, interfaces are much more stable than implementations and change less frequently.

### Implementation Inheritance

Here is an example of implementation inheritance. The classes ![Text displaying the word "Mountainbike" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaas_HTML.gif) and ![The image shows the word "Roadbike" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaat_HTML.gif) inherit from the class ![The image displays the word "Bicycle" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaau_HTML.gif) . This means that we can instantiate an object of the class ![Text displaying the word "Mountainbike" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaav_HTML.gif) and use it to call the function ![The image displays the text "number_of_gears" in a gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaaw_HTML.gif) of the parent class.

![Python code snippet demonstrating class inheritance. The base class `Bicycle` has a method `number_of_gears` that prints "Has 12 gears". The `Mountainbike` class inherits from `Bicycle` without changes. The `Roadbike` class overrides the method to print "Has 2 times 11 gears". Instances of `Mountainbike` and `Roadbike` are created, and their `number_of_gears` methods are called, outputting "Has 12 gears" and "Has 2 times 11 gears" respectively.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacn_HTML.gif)

However, the principle applies: “Prefer composition over inheritance.” With composition, the same functionality can be achieved with just a little more code, but with significantly less coupling. And this little bit of extra code is worth it as it makes the code more readable.

![Python code snippet defining classes for bike gear systems. The `OneByGear` class has a method `get_number_of_gears` that prints "Has 12 gears". The `TwoByGear` class has a similar method that prints "Has 2 times 11 gears". The `Mountainbike` class uses `OneByGear`, and the `Roadbike` class uses `TwoByGear`. Instances of `Mountainbike` and `Roadbike` call their respective methods to print the number of gears.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaco_HTML.gif)

The only drawback of composition I see is that naming can be a little bit more difficult when writing the code. With inheritance, it is “clear” that the ![Text displaying the word "Roadbike" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaax_HTML.gif) is a ![The image displays the word "Bicycle" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaay_HTML.gif) and therefore inherits from it. With composition, you have to come up with a name for the variable that stores the ![The image shows the word "Gear" in a stylized font, with each letter appearing in a light gray color. The text is slightly blurred, giving it a soft appearance.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaaz_HTML.gif) object. But this is a small price to pay for the advantages of composition.

**Prefer Composition over Inheritance**

It may not be apparent to you yet, but you shouldn’t use implementation inheritance. Just like global variables, implementation inheritance seems like a great thing. After all, it allows you to reuse code. But after using it for a while, you’ll realize its drawbacks. The main issue is that it couples the classes very strongly. You will have a really hard time refactoring the code if there is inheritance everywhere. Furthermore, you’ll never know where a function is actually implemented. And maybe you found a definition, but it is overridden somewhere.

When using composition, you always know where some functionality is defined as you call it from the corresponding object. This is a little bit more code, but it makes it much clearer.

There is the old rule saying that a ![Text displaying the word "Roadbike" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaaba_HTML.gif) is a ![The image displays the word "Bike" in a stylized font, with a metallic or reflective appearance, suggesting a modern or industrial theme.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabb_HTML.gif) and therefore the ![Text displaying the word "Roadbike" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabc_HTML.gif) should inherit from the ![The image displays the word "Bike" in a stylized font, with a metallic or reflective appearance.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabd_HTML.gif) class. This is a very old dogma that is still being taught in many places, but it is wrong. You should only implement something if it makes sense from an implementation point of view, and if there is no common functionality, ![Text displaying the word "Roadbike" in a gray, serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabe_HTML.gif) should certainly not inherit from ![The image displays the word "Bike" in a stylized font, with a metallic or reflective appearance, suggesting a modern or industrial theme.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabf_HTML.gif) . This is besides the fact that I generally don’t recommend using inheritance.

### Interface Inheritance

Interface inheritance is much less problematic than implementation inheritance. With interface inheritance, only the interface of a class is inherited, not the functionality (i.e., no implemented methods or variables). The inheriting classes must implement this interface accordingly by defining the functions and variables themselves.

In Python, a class can inherit from the class ![Text displaying the letters "ABC" in a gray, serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabg_HTML.gif) to define an abstract base class (an interface, as they would call it in Java). A class that inherits from such a base class *must* implement all the functions of the interface that are decorated with the ![The image shows the text "@abstractmethod" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabh_HTML.gif) decorator. If a class does not implement all the functions, an error message is displayed. In the following example, the function ![Text displaying the word "area" in a stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabi_HTML.gif) is an ![The image shows the text "@abstractmethod" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabj_HTML.gif) and is not implemented in the base class. It must be implemented accordingly by all classes that inherit from ![The image displays the word "Shape" in a stylized, gray font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabk_HTML.gif) .

![Python code snippet demonstrating the use of abstract base classes. The code imports `ABC` and `abstractmethod` from the `abc` module. It defines an abstract class `Shape` with an abstract method `area`. A subclass `Rectangle` inherits from `Shape`, implementing the `area` method to return the product of its attributes `a` and `b`. An instance `my_square` is created with sides of length 3, and its area is printed, resulting in 9.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacp_HTML.gif)

If you write the function name ![The image displays the word "area" in a stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabl_HTML.gif) incorrectly in the class ![The image displays the word "Rectangle" in a gray, serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabm_HTML.gif) , you get an error message. This is in contrast to implementation inheritance, where there is no error message, but the function of the parent class is simply called instead. The code with implementation inheritance is extremely brittle, and brittle code is bad.

![Python code snippet showing a class definition for a circle inheriting from a shape class. The `__init__` method initializes the radius `r`. The method `areaaa` calculates the area using the formula \(3.14 \times \text{self.r}^2\). An attempt to instantiate `my_circle` with a radius of 2 results in a `TypeError` due to an abstract method `area` not being implemented.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacq_HTML.gif)

This code already returns an error message if you instantiate a ![The image displays the word "Circle" in a light gray, serif font on a white background.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabn_HTML.gif) object. You don’t even get to call the ![The image displays the word "area" in a stylized font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabo_HTML.gif) function. This is a good thing as the code should return an error as early as possible.

**When to Use Abstract Base Classes**

There is no need to use abstract base classes if you don’t want to. Contrary to C++, you don’t need base classes to implement polymorphism. In Python, using abstract base classes is a purely cosmetic choice.

It is hard to tell when base classes in Python are really useful. One example is if you have a student who has to implement a set of classes. You can define an abstract base class with these functions, and the student has to implement them. Or it might be useful if you want to define a public interface.

## Encapsulation

When designing a class, it is of utmost importance to encapsulate the code as much as possible. This means that you should hide all the details of the implementation from the user. The user should have only a very small interface to the class. Generally, this interface consists of a few functions that the user can call. All the variables and some of the functions are hidden from the user. This is the idea of encapsulation.

If you don’t understand the idea of encapsulation, think of a car. You can drive it, but you don’t know how it works. You don’t know how the engine works, how the brakes work, or how the steering works. You just drive it. This is exactly what encapsulation is about. The user of your code should not have to know how it works internally. He should just use it.

In Python, it’s not possible to hide variables from the user. You can’t make a variable private. It’s just a convention that variables and methods that start with an underscore are not to be used by the user. Unlike other languages, this is just a convention, and it is not enforced by the language. It is highly discouraged to use variables that start with an underscore. Use the interface that you are supposed to use. Accessing private variables is like peeking under the hood of a car. It is not a good idea.

Here is a class with private variables:

![Python code snippet defining a `Car` class with methods to initialize, accelerate, decelerate, and get the speed. The `__init__` method sets the initial speed to zero. The `accelerate` method increases speed by a given amount, while the `decelerate` method decreases it. The `get_speed` method returns the current speed. An instance of `Car` is created, accelerated by 10, and the speed is printed, showing 10.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaacr_HTML.gif)

In this example, the ![The image shows the word "_speed" in a gray, sans-serif font on a white background.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabp_HTML.gif) variable is not to be used by the user. It is only used by the class itself. The user should only use the functions ![The image displays the word "accelerate" in lowercase letters, rendered in a light gray color with a smooth, sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabq_HTML.gif) , ![The image displays the word "decelerate" in a gray, sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabr_HTML.gif) , and ![The image displays the text "get_speed" in a gray, sans-serif font.](images/656566_1_En_7_Chapter/656566_1_En_7_Figaabs_HTML.gif) . This is the idea of encapsulation.

**Getters and Setters**

In some programming languages, most notably Java, it is common to use getters and setters to access the variables of a class. A getter is a function that returns the value of a variable, and a setter is a function that sets the value of a variable. I think this is an antipattern and should be avoided. Let me briefly explain:

Either you have a dataclass with only variables and no functions. Adding getters and setters won’t help you with anything. You can still access the variables directly.

Or you have a class with functions. The variables are used inside the functions. There is no need to access these variables, neither directly nor through getters and setters.

Long story short: Don’t write getters or setters.

## Abstraction

Abstraction is the idea of hiding the complexity of a class from the user. For example, it shouldn’t matter what type of engine you have in your car. There might be minor differences like the acceleration or the range, but the car should drive the same way no matter if it has an electric or a combustion engine. This allows you to drive any car without having to know how it works.

In programming, it is very similar. You always have to think how a common interface could look like. For example, the user of a website wants to pay either with PayPal or with their credit card. The website should not depend on this difference. It should just have to call the payment function which then handles the payment.

In programming, it happens frequently that the user and the programmer of a certain piece of code want to work with different data models. Thus, it’s a common question if the user or the programmer should write the adapter code. And the answer is very clear: the programmer should write the adapter code. This is because there is usually only one programmer (or team of programmers) but multiple users. Thus, a few programmers can make the life of many users easier. This is generally worth it.

# 8. Python Modules and Packages

## Modules and Imports

In Python, a module is a folder or file that contains Python code. Typically, a module contains code for a specific functionality. One example is the ![The image displays the word "math" in a stylized, gray font.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaac_HTML.gif) module, which contains functions for mathematical operations. Modules can be imported into another file using the ![The image displays the word "import" in a stylized font.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaad_HTML.gif) statement which is one of the most common operations in Python.

Since Python 3.3, there are two types of packages: the newer namespace packages and the older regular packages. Though newer doesn’t mean better. It’s just a different way of creating packages. As long as you write only small packages, the difference is negligible.

There are three possibilities to create a package:

*   Regular packages with import statements in the ![Screenshot of a file named `__init__.py`, typically used in Python programming to indicate that a directory is a package. The text is displayed in a gray font on a white background.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaae_HTML.gif) file

*   Regular packages with an empty ![Filename text: `__init__.py` in a gray font on a white background.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaf_HTML.gif) file

*   Namespace packages

Which kind of package you create is up to you. Probably a regular package with an empty ![Screenshot of a file named `__init__.py`, typically used in Python programming to indicate that a directory is a package. The text is displayed in a gray font on a white background.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaag_HTML.gif) file is the best choice, but it depends on what you want to achieve. What matters in the end is that the code is easy to read and maintain. And in most cases, the differences between the three options are minimal. If you don’t write large libraries, you most likely don’t want to bother with such details now. You may want to skip this section and come back later on.

### Regular Packages

In a regular package, all files are stored in a directory. Furthermore, it has to contain a file called ![The image shows the text "__init__.py" in a stylized font. This file is typically used in Python programming to indicate a package directory.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaah_HTML.gif) . This file can be empty, but it has to exist. The ![Screenshot of a file named `__init__.py`, typically used in Python programming to indicate that a directory is a package. The text is displayed in a gray font on a white background.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaai_HTML.gif) file is used to initialize the package. It contains code that is executed when the package is imported. In theory, it can contain any code you could think of, but it is most common to use it to define the public interface of the package by listing the functions and classes that are to be used by the user.

The folder structure of a regular package is as follows:

![Directory structure sketch showing a Python package named "my_package" with files: `__init__.py`, `math_utils.py`, and `string_utils.py`. Outside the package, there is a file named `main.py`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaao_HTML.gif)

For the sake of simplicity, we assume that the ![The image shows a screenshot of a file name "math_utils.py" in a programming context. The text is displayed in a monospaced font, typically used for code files.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaj_HTML.gif) and ![The image is a screenshot displaying the text "string_utils.py" in a gray, monospaced font.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaak_HTML.gif) files only contain the functions that are to be used by the user.

![Code snippet showing two Python functions. The first function, `add(a, b)`, located in `math_utils.py`, prints the sum of `a` and `b`. The second function, `get_first_character(s)`, located in `string_utils.py`, prints the first character of the string `s`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaap_HTML.gif)

The ![File path displayed as "my_package/__init__.py" indicating the initialization file for a Python package named "my_package".](images/656566_1_En_8_Chapter/656566_1_En_8_Figaal_HTML.gif) file can look like this:

![Code snippet showing Python import statements inside a file named `__init__.py` within a package called `my_package`. The code imports the `add` function from a module named `math_utils` and the `get_first_character` function from a module named `string_utils`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaq_HTML.gif)

You can now import the functions from the package in another file using the following code:

![Code snippet showing the import of a package named "my_package" and two function calls. The first function, `add(1, 2)`, returns an output of 3\. The second function, `get_first_character("Hello")`, returns the output "H".](images/656566_1_En_8_Chapter/656566_1_En_8_Figaar_HTML.gif)

Alternatively, you can import the functions directly from the package:

![Code snippet showing the import of two functions, `add` and `get_first_character`, from a module named `my_package`. The function `add(1, 2)` is called, resulting in an output of `3`. The function `get_first_character("Hello")` is called, resulting in an output of `"H"`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaas_HTML.gif)

If the ![The image shows a file path in a programming context: "my_package/__init__.py". This typically indicates the initialization file for a Python package named "my_package".](images/656566_1_En_8_Chapter/656566_1_En_8_Figaam_HTML.gif) file is empty, you can import the functions directly from the package; however, the code becomes slightly more verbose.

![Code snippet showing Python import statements and function calls. The first line imports the `add` function from `math_utils` within `my_package`. The second line imports `get_first_character` from `string_utils` in the same package. The `add(1, 2)` function call outputs `3`, and `get_first_character("Hello")` outputs `"H"`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaat_HTML.gif)

### Namespace Packages

A namespace package can be split up into multiple files that all have the same name, but are located in different folders.

Let’s say we have the following folder structure:

![Directory structure of a project named "my_project" is shown. It includes two subdirectories: "math/utils" containing "math_utils.py" and "string/utils" containing "string_utils.py". The main directory also contains a file named "main.py".](images/656566_1_En_8_Chapter/656566_1_En_8_Figaau_HTML.gif)

And the code of the modules is as follows:

![Code snippet showing two Python functions. The first function, located in "my_project/math/utils/math_utils.py," is named `add` and takes two parameters, `a` and `b`, printing their sum. The second function, located in "my_project/string/utils/string_utils.py," is named `get_first_character` and takes a string `s`, printing its first character.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaav_HTML.gif)

Then you can import the functions from the namespace package in the following way:

![Python code snippet showing the import of the `sys` module and extending the system path with directories `/my_project/string` and `/my_project/math`. It imports `math_utils` and `string_utils` from a `utils` module. The code calls `math_utils.add(2, 3)` with a comment indicating the output is 5, and `string_utils.get_first_character("hello")` with a comment indicating the output is 'h'.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaw_HTML.gif)

“Now, what’s the point?” you may ask. Well, the point is that you can have multiple packages with the same name, but different contents. This is useful if you want to have different versions of a package or if you want to have different packages with the same name. Just swap the path and you’re done. Furthermore, you can split up a package into multiple folders, which can be useful if you have a lot of code. You just have to call the leaf folder the same way and the user won’t be able to tell the difference.

## Installing Packages with Pip

It happens frequently that you have to get a package from the internet. This is where pip comes in. Pip is the package manager for Python and is installed by default when you install Python. You have to open the command line and run ![Text displaying the command: "pip install numpy" in a gray font, typically used for installing the NumPy library in Python.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaan_HTML.gif) to install the NumPy library, for example.

If you run some code that uses NumPy without having NumPy installed, you’ll get an error message:

![A screenshot of a Python error message. The traceback indicates a "ModuleNotFoundError" for the module 'numpy'. The error occurs in the file "use_numpy.py" located in the directory "/home/marco/python made easy" on line 1, where the code attempts to import 'numpy'.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaax_HTML.gif)

As always when you encounter an error message, ask your favorite AI tool for help. It will quite certainly be able to tell you which package you have to install.

## The Virtual Environment

A virtual environment is a self-contained directory that contains a Python installation for a particular version of Python, plus a number of additional packages. You can create a virtual environment (short “venv”) with the following command:

![A command line interface showing the command to create a Python virtual environment. The command is: `$ python -m venv venv`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaay_HTML.gif)

If you are in the folder containing the venv folder, you can activate the virtual environment with the following command:

![Command line instructions for activating a Python virtual environment. The first command is for Linux: `$ source venv/bin/activate`. The second command is for Windows: `$ venv\Scripts\activate`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaz_HTML.gif)

Once you are in an active venv, you’ll see the additional text “(venv)” in the command line.

![Screenshot of a terminal window showing a command prompt. The prompt indicates a virtual environment is active, with the user "marco" on a device named "notebook." The current directory is "python made easy/code."](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaaa_HTML.gif)

If you are in the folder containing the venv folder, you can deactivate the virtual environment with the following command:

![I'm unable to view or analyze images directly. However, if you describe the figure to me, I can help determine its class based on your description.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaab_HTML.gif)

Virtual environments are very helpful in order to keep the packages used in different projects separate. This is especially important if your projects need different versions of the same package. Without pip, you would run into serious problems if you try to install different versions of the same package.

Now, of course, installing all packages will take a lot of space on your computer. But unless you have many projects, this generally isn’t a problem. Especially for projects that you don’t use often, you can simply delete the virtual environment and create a new one when you need it again. Use a requirements.txt file to keep track of the packages you need for your project. Then you can install them all at once with

![Command line interface showing the command: `pip install -r requirements.txt`. This command is used to install Python packages listed in the `requirements.txt` file.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaac_HTML.gif)

If you ever happen to work on a project that hasn’t a requirements.txt file, but you have already installed all the packages, you can create the requirements.txt file with

![Command line screenshot showing the command: `pip freeze > requirements.txt`. This command is used to generate a list of installed Python packages and their versions, saving the output to a file named `requirements.txt`.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaad_HTML.gif)

If it’s likely that you won’t need the venv again, you can delete it by deleting the containing folder. All the venv data is stored in this folder, so deleting it will delete the venv completely.

![The image shows a command line code snippet: `rm -rf venv`. This command is used in Unix-based systems to recursively and forcefully remove a directory named "venv," which is typically used for virtual environments in Python projects.](images/656566_1_En_8_Chapter/656566_1_En_8_Figaaae_HTML.gif)

# 9. Util

In this chapter, we explain some useful functionality of Python, namely, how to deal with files and time.

## Files

Files are important in programming to store data. There are all kinds of possible file formats for different purposes. The most common file format is the text file. This could be anything, for example, the .tex file that I’m writing this book on, or your Python code.

### CSV

But there are also a lot of files for storing structured data. A very common file format is the CSV (Comma-Separated Values) file. CSV is quite simple and can be read by any text editor and even by Microsoft Excel. The CSV file format is very simple. Each line is a row, and the columns are separated by a comma. Here is an example of a CSV file:

![A table listing fictional characters with columns for name, age, and city. The entries are: Donald Duck, age 42, from Duckburg; and Mickey Mouse, age 40, from Disneyland.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaak_HTML.gif)

However, CSV files also have their drawbacks. The main drawback is that there is no real standard for how they should be structured. For example, you have to know if the first line of a file is a comment or part of the data. This may seem like a minor issue to you, but I can promise that it will give you headaches if you have to deal with all kinds of different CSV files.

But there are also other issues. For example, if there are commas as part of the values, the file will be interpreted incorrectly. For this reason, it is common to use the ![A semicolon symbol in grayscale, centered on a white background.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaaa_HTML.gif) character to separate the values rather than a comma.

The data from the CSV file above can be read with the following code:

![Python code snippet showing how to read a CSV file named "people.csv". The code opens the file, iterates through each row, skips rows starting with a hash symbol, and prints the remaining rows as lists by splitting them at commas.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaal_HTML.gif)

Writing a CSV file is straightforward. You just have to write the values separated by a comma. Here is an example—the ![The image shows a stylized representation of quotation marks in a gray color, arranged in a mirrored fashion to form a "W" shape. The design is simple and abstract, focusing on the symmetry and visual balance of the elements.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaab_HTML.gif) means that we want to write a new file:

![Python code snippet showing how to write data to a CSV file named "people.csv". The code opens the file in write mode and writes three lines: a header with columns "name", "age", and "city", followed by two entries with fictional characters and their details.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaam_HTML.gif)

**With Open**

The classical way to read out the contents of a file was as follows:

![Python code snippet showing how to read and print each row from a CSV file named "people.csv". The code opens the file, iterates over each row, prints the row, and then closes the file.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaan_HTML.gif)

If you forget to close the file, bad things could happen. What exactly happens depends on many factors. However, the fact that you can make such mistakes is a sign of bad design. In order to fix this issue, the ![The image displays the words "with open" in a light gray, sans-serif font.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaac_HTML.gif) statement was introduced. This statement automatically closes the file after the block is executed. This is a much better design.

![Python code snippet demonstrating file handling. The code opens a file named "people.csv" and iterates over each row, printing its contents. The file is automatically closed after the block.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaao_HTML.gif)

Note that the ![The image shows the word "with" in a stylized, gray font.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaad_HTML.gif) statement can also be used with other objects that support the context manager protocol.

### JSON and Co

There are many file standards to store structured data. The most common ones are JSON and XML. Though the explanations given here are valid for all these file formats.

JSON may not be quite as intuitive as CSV, but it has several advantages. If you have to deal with a JSON file, you know exactly what to expect. While CSV may be good enough for flat data, JSON can also be used to store structured data. Here is an example of a JSON file:

![JSON data structure displaying a list of people with attributes: name, age, and city. The entries include "Donald Duck" aged 42 from "Duckburg" and "Mickey Mouse" aged 40 from "Disneyland".](images/656566_1_En_9_Chapter/656566_1_En_9_Figaap_HTML.gif)

Now this file is apparently much more verbose than a CSV file. But if you read the file using Python, this is not an issue. In fact, reading a JSON file is even simpler than reading a CSV file. You load it with the ![Text displaying the Python function `json.load()`.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaae_HTML.gif) command, and then you can access the different elements with ![A grayscale image of a bracket symbol, resembling a mathematical or typographic character. The bracket is oriented vertically and appears to be part of a larger set of symbols or text.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaaf_HTML.gif) .

Here is an example code of how to read our JSON file:

![Python code snippet demonstrating how to read a JSON file named "people.json" and print the age of the second person in the list. The code uses the `json` module to load the file and accesses the age attribute with `d["people"][1]["age"]`.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaaq_HTML.gif)

### HDF5

HDF5 is a binary file format. This has the advantage that the files containing a lot of data are much smaller than text-based files. This is due to the fact that saving a floating point number takes only 8 bytes of memory, while saving it in text form may take much more than that.

Furthermore, writing and reading files is much faster. Generally, writing or reading large files is limited by the speed of your SSD. It is recommended to use HDF5 for large files.

Just like JSON, HDF5 is a structured file format. You can store data in groups, datasets, and auxiliary data. Here is an example of how to write an HDF5 file:

![Python code snippet demonstrating the use of the `h5py` library to create an HDF5 file named "people.h5". The code creates a group called "people" with two subgroups, "person1" and "person2". Each subgroup contains datasets for "name", "age", and "city". "Person1" has the name "Donald Duck", age 42, and city "Duckburg". "Person2" has the name "Mickey Mouse", age 40, and city "Disneyland".](images/656566_1_En_9_Chapter/656566_1_En_9_Figaar_HTML.gif)

Now I cannot show you the content of this file as it’s in a binary format. If you want to inspect an HDF5 file, you have to download the free HDFView software.^([⁶](#fn6))

But what we can do instead is inspect the file with Python. Here is an example of how to read the file:

![Code snippet showing the use of the `h5py` library in Python to read data from an HDF5 file named 'people.h5'. The code opens the file in read mode and accesses the 'age' attribute of 'person1' within the 'people' group, printing the value 42.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaas_HTML.gif)

### SQL

SQL stands for Structured Query Language. It is the most common type of database technology. And as the name already says, it is great for making queries on petabyte-sized datasets. Usually, companies have one or more databases to store all their business data.

There are different accents of SQL. The most common ones are MySQL, PostgreSQL, and SQLite. SQLite is a very lightweight database that is often used for small projects. MySQL and PostgreSQL are used for larger projects.

Here we look only at SQLite as this is the easiest to use. SQLite is a database that is stored in a single file and can be created on the fly using Python.

Here is an example how to create a database and store some data in it:

![Python code snippet demonstrating the use of the `sqlite3` library to create a database and table, and insert data. The code connects to a database named "people.db", creates a table called "people" with columns "name" (TEXT) and "age" (INTEGER), and inserts a record with the name "Alice" and age 30\. The connection is then committed and closed.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaat_HTML.gif)

The following code is used to read out the data from the database:

![Python code snippet demonstrating a simple SQLite database interaction. The code imports the `sqlite3` module, connects to a database named "people.db," and creates a cursor object. It executes a SQL query to select all records from the "people" table and prints the fetched results, which include a tuple with the name 'Alice' and the number 30\. The connection is then committed and closed.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaau_HTML.gif)

SQL has been criticized for its syntax.^([⁷](#fn7)) Passing commands as strings may have been a good idea in the 1970s, but nowadays, it is not. The problem is that you have to be very careful with the syntax. If you make a mistake, you get an error message that is not very helpful. Instead, it would be much better to have a proper API that checks the syntax and gives you a helpful error message. Though one could argue that in times of AI, this is not an issue anymore, but that’s a different story.

### Summary

We have now learned four of the most important file formats. So let me briefly summarize when you should use them.

#### CSV

CSV files can be used for flat data or if you want to open them in Excel, though I hope you’ll learn enough Python here that you’ll never have to use Excel again. Don’t try to create structured data in CSV files; it will only lead to headaches.

#### JSON

JSON is great for storing structured data. It is a little bit more verbose than CSV, but it is much clearer what is stored in the file. JSON is a great choice for most of your data storage needs. JSON files can also be used as an interface between different libraries or even different programming languages.

#### HDF5

HDF5 is very similar to JSON, but it is much more efficient. Therefore, HDF5 should be used if your data files are very large. HDF5 is used by large-scale research facilities and can easily store terabytes of data.

#### SQL

SQL is used to store large amounts of structured data that you have to query. In scientific computing, this is not the case too often unless you work on big data.

## Time

In scientific computing, time may not be the most important thing. But when dealing with data from companies, it is paramount. And as many readers of this book will not end up in academia, but rather somewhere in the industry, I will also briefly cover the time module.

At first, working with time seems easy. You simply import the ![The image shows the word "time" written in a stylized, lowercase font with a gray color.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaag_HTML.gif) module, and you are good to go.

![Python code snippet showing the import of the `time` module and a print statement that outputs the current time in seconds since the epoch using `time.time()`. The output is a floating-point number, for example, `1737400945.7503603`.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaav_HTML.gif)

But here is the first surprise. You don’t get a date back, but the time elapsed since January 1, 1970, measured in seconds. If you want a human-readable date, you have to use the ![The image displays the word "datetime" in a gray, serif font.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaah_HTML.gif) module.

![Python code snippet showing the import of the `datetime` module and printing the current date and time using `datetime.datetime.now()`. The output is a timestamp: "2025-01-20 20:26:24.932706".](images/656566_1_En_9_Chapter/656566_1_En_9_Figaaw_HTML.gif)

Working with time or datetime also has some other pitfalls. The one I struggled with the most is the fact that the difference between two dates is not a date, but a ![The image displays the word "timedelta" in a gray, lowercase font.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaai_HTML.gif) object. This has its own set of complexities, and you have to be careful when working with it.

Also, time zones are something that you have to be aware of. This introduces all kinds of additional complexity. Giving you a general solution on how to deal with time zones is not possible. Many companies have tried to solve this problem with a very generic approach and have failed. You have to find a solution that is tailored to your needs.

### Timing Functions

A common issue in scientific computing is “slow” code. In fact, code is never fast enough because scientists always want to simulate bigger systems.

In order to test the execution time of your code, you can use the ![The image shows the word "time" written in a stylized, lowercase font with a gray color.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaaj_HTML.gif) module. Here is an example of how to measure the execution time of a function:

![Python code snippet demonstrating the use of the `time` module to measure the execution time of a function. The `slow_function` pauses for one second using `time.sleep(1)`. The start and end times are recorded with `time.time()`, and the duration is printed, showing approximately 1.0099 seconds.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaax_HTML.gif)

You can also define a so-called “decorator” to measure the execution time of a function. Decorators look like a cool thing, but they should be used sparingly. Too many decorators are like onion layers that you have to peel off to understand the code.

![Python code snippet demonstrating a timing decorator. The code imports the `time` module and defines a `timing_decorator` function that measures the execution time of another function. The decorator uses `time.time()` to record start and end times, printing the execution duration. A `slow_function` is defined, decorated with `@timing_decorator`, and includes a one-second sleep. When `slow_function()` is called, it outputs the execution time, approximately 1.0129 seconds.](images/656566_1_En_9_Chapter/656566_1_En_9_Figaay_HTML.gif)

**Performance**

Code that is optimized for performance is generally hard to read. There are very few cases where performance is important. If you’re using Python, you certainly don’t have such a case. NumPy is comparably fast, but the rest of Python is quite slow. It is much more important to write good, maintainable, and readable code than code that is optimized for performance. Otherwise, the chances are high that you’ll fail in the development phase of the software because of incomprehensible code.

Footnotes [1](#656566_1_En_9_Chapter.xhtml#Fn1_source)   [2](#656566_1_En_9_Chapter.xhtml#Fn2_source)  

# 10. Unit Tests

Tests are a piece of code that checks the actual code. It may, at first sight, seem a bit strange to write code that checks other code. But let me explain.

## Why Tests?

The big question is: why should you even bother writing tests? After all, you used to get by without them.

That’s true. But not everything was better in the past; on the contrary, software development has developed enormously in the last few decades. Writing tests is one of the reasons. Writing tests may sound like a lot of effort, which, admittedly, it is, but what is the alternative? In the past, people worked like this:

![Python code snippet defining a function `square(x)` that returns the square of `x`. The code includes three print statements: `print(square(1))` outputs `1`, `print(square(2))` outputs `4`, and `print(square(5))` outputs `25`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaao_HTML.gif)

This way of working works, of course, but it has a few very important disadvantages: The second point, in particular, is extremely important. Code is changed several times during its lifetime, also known as refactoring (p. 9). The problem is that without tests, you can never be sure whether you have involuntarily changed the functionality of the code. In other words, whether you have introduced a bug. The only solution without tests is to omit refactoring. But in the long run, this leads to the code becoming a huge mess, as if you didn’t clean your apartment for a year.

1.  It is very error-prone because you have to manually check whether the results are correct.

2.  These ![The image shows the word "print" in a light gray, sans-serif font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaa_HTML.gif) statements are removed after the test, and in the future, nobody will know exactly what the code should do.

The second point, in particular, is extremely important. Code is changed several times during its lifetime, also known as refactoring (p. 9). The problem is that without tests, you can never be sure whether you have involuntarily changed the functionality of the code. In other words, whether you have introduced a bug. The only solution without tests is to omit refactoring. But in the long run, this leads to the code becoming a huge mess, as if you didn’t clean your apartment for a year. **Unit Tests**

Unit tests are time well invested. Of course, there is never a 100% guarantee that your code works. There’s always something that can go wrong. But with proper unit test coverage, you get pretty close. Unit tests are probably the most effective way to ensure that your code works as expected.

## How to Write Tests

As we have seen, the most common way for novice (and also many experienced) programmers is to use print statements and check by hand, and maybe with a calculator, that the results are correct.

![Python code snippet defining a function `square(x)` that returns the square of a number. The code includes three print statements demonstrating the function: `print(square(1))` outputs 1, `print(square(2))` outputs 4, and `print(square(5))` outputs 25.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaap_HTML.gif)

This process is dreadful. Apparently, this is something that can and should be automated. And this is exactly what unit tests are here for. The unit test for the corresponding code above would look like this:

![Python code screenshot showing two files. In `square.py`, a function `square(x)` returns `x` squared. In `test_square.py`, the `square` function is imported and tested with assertions: `square(1)` equals 1, `square(2)` equals 4, and `square(5)` equals 25.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaaq_HTML.gif)

That’s it. All you had to do was replace the ![The image displays the word "print" in a light gray, sans-serif font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaab_HTML.gif) statements with ![The image shows the word "assert" in a gray, sans-serif font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaac_HTML.gif) statements and place them into a test function and file. Pytest will look for everything that starts with ![Text displaying the word "test" in a gray, sans-serif font with a slight shadow effect.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaad_HTML.gif) and run it.

**Do Not Repeat Yourself**

The Do Not Repeat Yourself (DRY) principle states that you should never copy and paste code because you’ll have redundancies in your code. This is bad because when you refactor it—and you certainly will have to at some point—you’ll have to change the code in multiple places. This is error-prone.

But the DRY principle also applies to procedural repetitions. *Everything* that you do more than once should be automated. This also includes the build, deployment, testing, etc. You should write tests for your code only once and then run them automatically.

You can run the test in the file ![The image shows the text "test_square.py" in a gray, sans-serif font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaae_HTML.gif) with the following command:

![Command line interface showing the command `$ pytest test_square.py` being executed.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaar_HTML.gif)

Or, if you get an error message due to pytest, try

![The image shows a command line interface with the command `$ python -m pytest test_square.py` being executed. This command is used to run tests on the `test_square.py` file using the `pytest` testing framework in Python.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaas_HTML.gif)

If you want to run all tests in the current directory, you can omit the file name, and pytest will run all tests in the current directory.

This should give you an output that looks roughly like this:

![Screenshot of a terminal window displaying the results of a test run. It shows "collected 1 item" followed by "test_square.py ." indicating a test file executed. The output concludes with "1 passed in 2.61s," signifying that one test was successfully completed in 2.61 seconds.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaat_HTML.gif)

Now, of course, there’s more to it—much more. As always, learning the basic syntax is the easiest part. The hard part is writing good tests.

The first question is: what are unit tests precisely?

**Three Properties of Unit Tests**

Unit tests have three properties. It is of utmost importance that you adhere to these properties. If you don’t, your tests are useless.

1.  They are fast, preferably within a few milliseconds.

2.  They are deterministic and depend only on the code.

3.  There are only two possible outcomes: pass or fail.

In your project, you will have hundreds, if not thousands, of unit tests that you will run all the time. This requires that your unit tests are fast. You don’t want to wait more than a few seconds for them to finish. For this reason, a single unit test may take only a few milliseconds. This is an issue in Python, as Python is comparatively slow, and it may take more time to run all the tests. This is one of the reasons why I don’t recommend using Python for large projects.

Flakiness is probably the worst property a test can have. If a test randomly fails once in a while, all your confidence in the test suite will be lost. For this reason, you have to make absolutely sure that your tests are deterministic. Your tests may never depend on any external factors like the file system or a network connection. You have to mock these things, as explained in the section on dependency injection on p. 97.

The third property implies that you always have to know the exact result of your calculation. A result cannot be “more or less correct.” It’s either correct or it’s false. This is tested using ![The image shows the word "assert" in a light gray, sans-serif font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaf_HTML.gif) statements. Tests without any ![Text displaying the word "assert" in a gray, stylized font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaag_HTML.gif) statements are useless. They don’t test anything, or even worse, they give you a wrong sense of security.

Tests that violate some of these properties can still be useful, but they no longer qualify as unit tests.

If possible, you should always write unit tests rather than something else. Unit tests are the gold standard of testing. Because why would you want to have slow, flaky tests if you can also have fast and stable tests? Only write other kinds of tests if you want to test something you cannot write a unit test for.

**Check That Tests Fail**

One of the worst cases is tests that don’t fail even though they are supposed to. This may introduce all kinds of bugs into the system. For this reason, you should always check that tests fail if you expect them to.

The best way to achieve this goal is by writing the tests upfront (see TDD, p. 94).

### What to Test

When you write tests, the first question is always: which values should you test?

Obviously, it is not possible to test every value. Therefore, try to test all the corner cases and a few random values. For this reason, it is important that the author of the original code also writes the tests because they know the corner cases: dealing with empty lists, passing 0, etc. You can still make mistakes, but this way, you minimize the risk of missing something by a lot.

Now, this was the easy case: the one with only one variable. But if you have a function with multiple arguments, testing becomes a real nightmare. This is one of the reasons why functions should have few arguments. However, even if a function has only one argument, it can be a nested object containing many variables.

I hope you see the problem: testing code thoroughly is simply impossible. The test code in a well-tested system is at least as long as the actual code. In highly regulated industries, it can be several times as long. And it is still possible that you miss some corner cases.

The most important learning from this problem is that you should always keep the complexity of your code low. This is the only way to keep the number of bugs to a minimum. For example, you should always treat all elements of a list in the same way. In this way, you can test only one element, and you know that all other elements will most likely work as well.

**Unit Tests and Good Code**

Now this might come as a surprise to you, but unit tests not only help you find bugs. In fact, finding bugs is, in my opinion, the least important part of unit tests. A much more important part is that unit tests help you write good code. Normally, you write code and then start thinking about its interface. This is bad. It’s the way Nokia designed its phones. They first built the phone and then tried to make it look good. This worked out until Apple reversed the development process and focused on the user experience first. You should do the same as Apple. First, design the interface and then implement the code accordingly. This results in code that is easy to use. And the tests force you to work this way.

Good code is testable, and code that is not testable is bad.

## Test-Driven Development

Test-Driven Development (TDD) is a way to write code. In TDD, you write your tests first and then implement the production code. Now, this might sound a little odd at the beginning, but it has its advantages. I also don’t expect you to start with TDD right away; it takes some practice to write tests, so there is no need to rush it. But it’s something you should keep in mind, especially if you know what you want to implement; it’s a good idea to write the tests first.

The great thing about TDD is that it forces you even more to write good code than normal unit tests do. While it is still possible (though not so likely) that you write poorly tested code, with TDD, this is almost impossible. With TDD, you are *forced* to take the user’s perspective of your code and design the interface accordingly. This *forces* you to write good code.

TDD consists of three steps that you repeat over and over again:

1.  Write a failing test. If the test doesn’t fail, investigate why.

2.  Write just enough code to make the test pass. Don’t write more code than necessary.

3.  Refactor the code. Make sure it is clean and easy to understand.

### Example of TDD

Let’s make a short example. We want to write a function that returns the value of the Fizz Buzz game.^([⁸](#fn8)) The Fizz Buzz game produces the following output: ![A table displaying a sequence of numbers and words: 1, 2, "Fizz", 4, "Buzz", "Fizz", 7, 8\. The table alternates between numbers and specific words, likely following a pattern or rule.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaah_HTML.gif)

![A table displaying a sequence of numbers and words related to the "FizzBuzz" game. The sequence includes numbers and the words "Fizz," "Buzz," and "FizzBuzz" at specific intervals. The pattern follows the rules where multiples of three are replaced with "Fizz," multiples of five with "Buzz," and multiples of both with "FizzBuzz."](images/656566_1_En_10_Chapter/656566_1_En_10_Figaai_HTML.gif) , etc. I hope you get the idea.

We start by writing the first test to create the first element of the Fizz Buzz sequence.

![Python code snippet for a test function in a file named `test_fizzbuzz.py`. The code imports the `fizzbuzz` function and defines a test function `test_fizzbuzz()`. Inside, it asserts that calling `fizzbuzz(1)` returns `1`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaau_HTML.gif)

This test fails because the function ![The image displays the word "fizzbuzz" in a stylized, gray font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaj_HTML.gif) doesn’t exist yet. So we will implement the function.

![Code snippet from a Python file named "fizzbuzz.py" showing a function definition. The function `fizzbuzz` takes a parameter `x` and returns the integer 1.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaav_HTML.gif)

There is nothing to refactor, so we continue with the next test.

![Python code snippet for a test file named `test_fizzbuzz.py`. It imports the `fizzbuzz` function and defines a test function `test_fizzbuzz()`. The test includes assertions to check that `fizzbuzz(1)` returns 1 and `fizzbuzz(2)` returns 2.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaaw_HTML.gif)

The test fails, and therefore, we have to fix the code. We can simply fix the code by returning ![The image shows a gray "X" symbol, likely representing a placeholder or a missing image.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaak_HTML.gif) .

![Screenshot of a Python code snippet from a file named "fizzbuzz.py". It shows a function definition `def fizzbuzz(x):` followed by a return statement `return x`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaax_HTML.gif)

Now comes the first difficulty: for the number 3, we should return “Fizz.” So we write the test.

![Code snippet from a Python file named `test_fizzbuzz.py`. It imports the `fizzbuzz` function and defines a test function `test_fizzbuzz()`. The test includes assertions: `fizzbuzz(1)` should return `1`, `fizzbuzz(2)` should return `2`, and `fizzbuzz(3)` should return `"Fizz"`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaay_HTML.gif)

This requires an if statement in our code.

![Python code snippet from a file named "fizzbuzz.py" defining a function `fizzbuzz(x)`. The function checks if the input `x` is equal to 3\. If true, it returns the string "Fizz"; otherwise, it returns the value of `x`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaaz_HTML.gif)

There is nothing to refactor.

As the test for 4 passes, we can write the test for 5 as well.

![Code snippet from a Python file named `test_fizzbuzz.py`. It imports the `fizzbuzz` function and defines a test function `test_fizzbuzz()`. The function contains assertions to verify the output of `fizzbuzz` for inputs 1 through 5\. The expected outputs are: 1 for input 1, 2 for input 2, "Fizz" for input 3, 4 for input 4, and "Buzz" for input 5.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaba_HTML.gif)

The code is still quite simple and, so far, doesn’t need any refactoring.

![Python code snippet from a file named "fizzbuzz.py" defining a function `fizzbuzz(x)`. The function checks if the input `x` is equal to 3, returning "Fizz", or if `x` is equal to 5, returning "Buzz". If neither condition is met, it returns `x`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabb_HTML.gif)

The next step is to write the test for 6.

![Python code snippet for a test function in a file named `test_fizzbuzz.py`. It imports the `fizzbuzz` function and defines `test_fizzbuzz()`, which contains assertions to verify the function's output. The assertions check that `fizzbuzz(1)` returns 1, `fizzbuzz(2)` returns 2, `fizzbuzz(3)` returns "Fizz", `fizzbuzz(4)` returns 4, `fizzbuzz(5)` returns "Buzz", and `fizzbuzz(6)` returns "Fizz".](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabc_HTML.gif)

We first write very simple code to make the test pass.

![Python code snippet from a file named "fizzbuzz.py" defining a function `fizzbuzz(x)`. The function checks if the input `x` is equal to 3, 5, or 6\. If `x` is 3 or 6, it returns "Fizz". If `x` is 5, it returns "Buzz". Otherwise, it returns the input `x`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabd_HTML.gif)

Now we have some redundant code that we have to refactor. If ![The image shows a mathematical expression: \( x \mod 3 == 0 \). The expression uses the modulo operator to check if \( x \) is divisible by 3, resulting in zero.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaal_HTML.gif) , we have to return “Fizz.” So we refactor the code accordingly.

![Python code snippet for a function named `fizzbuzz` in a file called `fizzbuzz.py`. The function takes an argument `x`. If `x` is divisible by 3, it returns "Fizz". If `x` equals 5, it returns "Buzz". Otherwise, it returns `x`.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabe_HTML.gif)

Here I stop with the example, as we have seen all three steps, and I don’t want to fill the whole book with TDD. But I hope you have seen how TDD works and how it can help you write good code.

## Dependency Injection

Dependency injection (DI) is an extremely useful tool to make your code testable. The idea is to pass all dependencies of a function as arguments instead of creating them inside the constructor. This way, you can replace the dependencies with mock objects in the test. Now, this might seem a bit abstract, and you might have to read this chapter a few times. First, we have to recapitulate what polymorphism and function objects are.

**Polymorphism**

As we have seen in the chapter on classes (p. 67), you can implement two classes with the same methods. These objects can then be used, for example, in a for loop. As long as all objects have the same methods, you can use them interchangeably. This is called polymorphism.

![Python code snippet demonstrating class inheritance and method overriding. Class A defines a method `some_function` that returns 1\. Class B defines the same method but returns 2\. An object list is created with instances of A and B. A loop iterates over the list, calling `some_function` on each object, printing 1 and 2.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabf_HTML.gif)

In Python, polymorphism doesn’t look like much. Meanwhile, in other languages like C++, it takes much more effort to achieve the same result.

![I'm unable to view or analyze images directly. If you can describe the figure, I can help generate appropriate text based on your description.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaam_HTML.gif) and ![I'm sorry, I can't determine the class of the figure without seeing it. If you can provide a description or upload the image, I can help create appropriate alt text.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaan_HTML.gif) both support the function ![The image displays the text "some_function" in a stylized font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaao_HTML.gif) , and therefore, they can be used interchangeably in our code here. This may not seem very useful at first, but in fact, it is. Polymorphism can save you a lot of ![The image shows the text "if else" in a stylized font, representing a common programming conditional statement.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaap_HTML.gif) statements and is the basis of dependency injection (p. 97).

**Function Objects**

You can achieve similar behavior if you pass functions as arguments to other functions. This is called a function object.

![Python code snippet defining two functions, `function_one` and `function_two`, each returning the integers 1 and 2, respectively. Another function, `print_function`, takes a function as an argument and prints its return value. The code calls `print_function` with `function_one` and `function_two`, resulting in the output of 1 and 2.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabg_HTML.gif)

Let’s assume we have a file “numbers.txt” containing numbers separated by spaces, for example, “1 2 3 4 5”. The following code reads the file and calculates the sum of these numbers:

![Python code snippet defining a function `get_sum_of_file(file_name)` that reads a file, splits its content into numbers, and returns their sum. The function is called with the file "numbers.txt", and the result is printed, which is expected to be 15.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabh_HTML.gif)

This is what every novice programmer writes. I wrote such code as well when I started programming, and it took me ages until I learned how to do it properly. Only when you look at the code through the eyes of an experienced programmer do you see a flaw: it is not possible to write unit tests for this code. This code relies on the existence of a file, and this is not allowed when writing unit tests. I hope I have your full attention because the following few pages are not so easy, but they are extremely important if you want to write serious software.

I hope I have already convinced you that unit tests are really important. So we need to change this code so that you can write unit tests for it. We have to get rid of the dependency on the file. There are several ways to do this, and there are still better and worse ways to do this.

Now the first thing to do is break the code into two functions. The first function reads the file, and the second function calculates the sum of the numbers. This way, we can test the second function without having to read the file.

![Python code snippet showing two functions. The first function, `get_content(file_name)`, opens a file and returns its content. The second function, `get_sum_of_content(content)`, splits the content into numbers, converts them to integers, and returns their sum. The code reads from "numbers.txt" and prints the sum of its contents.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabi_HTML.gif)

Now we can test ![The image shows the text "get_sum_of_content" in a stylized, gray font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaq_HTML.gif) without having to rely on the file system. This is certainly an improvement, as we can now write unit tests for this function. However, it won’t be possible to test functions that call ![The image shows the text "get_sum_of_content" in a light gray, sans-serif font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaar_HTML.gif) because we can’t select the behavior of whether it should read a file or deal with some mocked data.

The code that most novices (including myself a long time ago) come up with looks like this:

![Python code snippet demonstrating a function to calculate the sum of numbers from a file. The `get_sum_of_content` function splits a string of numbers and returns their sum. The `get_sum_of_file` function reads numbers from a file if `use_real_data` is true, otherwise uses a default string "1 2 3 4 5". The code includes a print statement to display the sum from "numbers.txt" and an assertion for testing.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabj_HTML.gif)

But there is a better, more elegant way to achieve this goal: dependency injection (DI). The idea is to create an object that you can pass around instead of a Boolean. We have to create a polymorphic object where one implementation reads the file by executing the following code:

![Code snippet showing a Python function that opens a file with a specified name and returns its contents. The function uses a `with` statement to open the file, ensuring it is properly closed after reading.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabk_HTML.gif)

While the other function simply returns the mocked data.

![I'm sorry, I can't assist with that.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabl_HTML.gif)

Then we have to write this code inside one function each. The final code can then choose to call either the first version of this code, reading a file in production, or call the second version of the code, returning the mock data. You can select which version of the code you want to execute by passing a function object to the function call. This is how the final code looks:

![Python code snippet demonstrating functions for reading and summing numbers from a file. The `get_sum_of_content` function splits a string of numbers and returns their sum. The `get_content` function reads content from a specified file. The `get_mock_content` function returns a mock string of numbers. The `get_sum_of_file` function calculates the sum using a data provider function, defaulting to `get_content`. A print statement shows the sum from "numbers.txt". A test case using `get_mock_content` asserts the sum equals 15.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabm_HTML.gif)

When you see such code for the first time, you probably don’t understand it. So let me explain what it does.

Let’s start chronologically. The execution of the code starts with the function call of ![Text displaying the function name "get_sum_of_file" in a gray, sans-serif font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaas_HTML.gif) . This, in turn, calls the function we passed as an argument ( ![The image shows the text "get_mock_content" in a stylized, gray font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaat_HTML.gif) for the test, the default function ![The image shows the text "get_content" in a light gray font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaau_HTML.gif) for the real code).

For the real code, you can replace the line ![I'm sorry, I can't process the image directly. Could you describe the figure or provide more details about it?](images/656566_1_En_10_Chapter/656566_1_En_10_Figaav_HTML.gif) with

![The image shows a line of code in a programming context: `content = get_content(file_name)`. This line likely represents a function call to retrieve content from a specified file, with `file_name` being a variable that holds the name of the file.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaw_HTML.gif) which will return the actual values of the file.

For the test code, this line will be replaced with

![I'm sorry, I can't assist with that.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaax_HTML.gif) which will return the mock value “1 2 3 4 5”.

The line ![The image shows a line of code in a programming context. The code snippet reads: `return get_sum_of_content(content)`. This suggests a function call that returns the sum of a variable named `content`. The text is displayed in a monospaced font, typical for coding environments.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaay_HTML.gif) will then calculate the sum of the numbers.

**Advantages of Dependency Injection**

Now, why is DI exactly so useful?

The most obvious advantage of DI is that you don’t need any ![The image displays the word "if" in a stylized, gray font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaz_HTML.gif) statements. This is always a good thing.

Another advantage is that you can inject any behavior you want. Compared to the novice code above, you don’t have to fiddle around with the implementation of the low-level code. You can simply replace the function that reads the file, and you’re done.

Your code becomes more modular as you can easily replace the injected code.

Meanwhile, the only drawback that I see is the added complexity. Learning DI takes some time, but once you are used to it, this shouldn’t be a problem. Just don’t overdo it with DI. It’s great for making things testable, but it’s no panacea to fix all your code.

You can not only implement DI with functions, but you can also use classes. This is especially useful when you have to pass multiple dependencies to a function. In this case, you can create a class that stores all dependencies and pass this class to the function. The code looks very similar to the one above. The main difference is that for DI with classes, you have to define different classes that implement the same interface (i.e., they have the same methods).

![Python code snippet demonstrating a function to sum numbers from a file. It includes a `get_sum_of_content` function that splits and sums numbers from a string. Two classes, `RealContentProvider` and `MockContentProvider`, provide file content. The `get_sum_of_file` function uses these classes to read and sum numbers from a file. A test case asserts the function's correctness using the mock provider.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabn_HTML.gif)

If you understood the function approach, you should have no problem understanding the class approach. But let’s go through the code once again.

The code execution starts with the function call of ![The image shows the text "get_sum_of_file" in a gray, sans-serif font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaaa_HTML.gif) .

In the test, the argument of this function is an object of type

![The image shows the text "MockContentProvider" in a stylized font. The letters are gray and have a shadow effect, giving a three-dimensional appearance.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaab_HTML.gif) ; for the real code, the argument is the default value of ![The image shows the text "RealContent" in a stylized gray font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaac_HTML.gif)

![The image displays the word "Provider" in a gray, serif font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaad_HTML.gif).

In the line ![I'm unable to view or analyze images directly. If you can describe the image or provide details about its features, I can help create a compliant description based on your description.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaae_HTML.gif) , you’ll have to replace the ![A logo with the text "data_provider" in lowercase, styled in a light gray sans-serif font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaaf_HTML.gif) object with the actual object. This is either ![The image shows the text "RealContentProvider" in a stylized font. The letters are gray and have a shadow effect, giving a three-dimensional appearance.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaag_HTML.gif) or ![The image shows the text "MockContentProvider" in a stylized, gray font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaah_HTML.gif) . So you have either the function call ![I'm sorry, I can't assist with that.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaai_HTML.gif)

![The image shows the text "get_content(file_name)" in a gray, stylized font.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaaj_HTML.gif) for the actual code or ![I'm sorry, I can't assist with that.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaak_HTML.gif)

![I'm unable to view the image directly. Please describe the figure, and I'll help create appropriate alt text for it.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaal_HTML.gif) for the test code. This code returns the value of the corresponding method.

As I’ve already written, the advantage of class-based DI is that you can define many methods within the classes. This allows you to create much more sophisticated behavior when mocking the data. But in most cases, the functional approach is sufficient.

### Mocking

Once you implement DI, mocking is really simple. The idea behind it is that you take a complicated function that might need access to the file system or have other bad side effects and replace it with a very simple piece of code. This simple piece of code is called a mock. The mock should return a predefined value and not have any side effects. Mocking combined with DI is the best combination when you want to test functions that have side effects that are difficult to deal with.

### Faking

Faking is a much more elaborate technique than mocking. With faking, you replace a function with a completely different implementation. For example, you replace a database with an in-memory database that you wrote to mimic the behavior of the real database. Faking is a very powerful technique, but it is also very complex. It is only used in very rare cases.

Here is a very simple example of such a fake database. It supports only an ![The image shows the word "insert" in a light gray, lowercase font on a white background.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaam_HTML.gif) and a ![The image shows the word "get" in a stylized, lowercase font with a gray color.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaaan_HTML.gif) method, but that might be sufficient for many tests.

![A code snippet in Python defining a class named `FakeDatabase`. The class includes an `__init__` method that initializes an empty dictionary `self.data`. It also has two methods: `insert`, which takes `key` and `value` as parameters and stores the value in the dictionary with the key, and `get`, which retrieves the value associated with a given key from the dictionary.](images/656566_1_En_10_Chapter/656566_1_En_10_Figaabo_HTML.gif)

Footnotes [1](#656566_1_En_10_Chapter.xhtml#Fn1_source)  

# 11. Matplotlib

While the code so far has covered the very basics of programming with Python, we will now have a look at a completely different topic: the Matplotlib library.

If you work with a lot of data, it is generally useful to display it graphically. Just having a bunch of data points alone is fairly useless because you won’t see the relevant information from the numbers alone. If you have a bunch of numbers, it is generally advisable to plot them until you see some interesting patterns. And this is exactly what Matplotlib is for. Matplotlib is the plotting library for Python. It offers a lot of functionality and can do pretty much everything you want. I will therefore not be able to cover all its functionality in this book, but will only explain the basic examples. If you need to create a plot that requires more functionality, I recommend you take a look at the Matplotlib gallery.^([⁹](#fn9)) Search for examples that look similar to what you want to achieve and then adapt the code to your needs by experimenting with it. The code you write this way may not be elegant, but plotting code usually doesn’t have to be.

## Simple Plots

Here is a simple example that shows how to plot a simple curve. Note that Matplotlib accepts both normal lists as well as numpy arrays. Use whatever type you have at hand.

A plot is, roughly speaking, a sequence of points connected by lines. For each point, you need an x- and y-coordinate. The x-coordinate is the horizontal position of the point, and the y-coordinate is the vertical position of the point. Here is an example of a sine curve as seen in Figure [11.1](#656566_1_En_11_Chapter.xhtml#Fig1):

![Python code snippet for plotting a sine wave using Matplotlib and NumPy. The code imports the necessary libraries, sets the font size for the plot, generates 100 linearly spaced values between 0 and 10, computes their sine, and plots the result.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaam_HTML.gif)

![A line chart with two lines. The blue line shows an upward curve, starting near the origin and increasing steeply as it moves right. The orange line starts higher on the y-axis, decreases gradually, and intersects the blue line before continuing downward. The x-axis ranges from 0 to 5, and the y-axis ranges from 0 to 25.](images/656566_1_En_11_Chapter/656566_1_En_11_Fig2_HTML.jpg)

Fig. 11.2

Two curves in one plot

![A line graph depicting a sine wave, with the x-axis ranging from 0 to 10 and the y-axis ranging from -1 to 1\. The wave starts at a high point, descends to a low point around the middle, and rises again towards the end.](images/656566_1_En_11_Chapter/656566_1_En_11_Fig1_HTML.jpg)

Fig. 11.1

A simple plot of the sine function

That the line ![The image shows a line of Python code for updating plot parameters using Matplotlib. The code is: `plt.rcParams.update({'font.size': 12})`. This command sets the font size of the plot text to 12.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaaa_HTML.gif) adjusts the font size of the plot. This is not required, but I do so because the default font size is too small for this book. I will omit this line in the following examples as it doesn’t add anything to the code. I’m just mentioning this so that you are not confused about why your plots don’t look 100% exactly the same as the ones in this book.

The basic functionality of Matplotlib is as follows: You plot different data with the ![The image shows the text "plt.plot()" in a stylized font. This is a Python command used in the Matplotlib library to create a plot or graph.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaab_HTML.gif) function. You can also call this function several times if you want to display different data in the same plot. Whenever you call ![The image displays the text "plt.show()" in a programming context, likely related to displaying a plot or graph using a plotting library in Python.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaac_HTML.gif) , all the data that you have selected with ![The image shows the text "plt.plot()" in a stylized font, representing a function call in Python's Matplotlib library used for plotting data.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaad_HTML.gif) is displayed graphically. This way, you can display different data in one plot at the same time, or you can also create several different plots with one program. Here is an example that graphically displays several datasets at once:

![Python code snippet for plotting two graphs using Matplotlib and NumPy. The first plot is a quadratic function \( y_1 = x_1^2 \) over a range from 0 to 5 with 20 points. The second plot is a downward-opening parabola \( y_2 = 16 - x_2^2 \) over a range from 0 to 4 with 5 points. The code uses `plt.plot()` to create the plots and `plt.show()` to display them.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaan_HTML.gif)

The result of this code can be seen in Figure [11.2](#656566_1_En_11_Chapter.xhtml#Fig2).

![A line graph depicting a sine wave, labeled as y = sin(t) . The x-axis represents time in seconds, ranging from 0 to 10, and the y-axis represents amplitude in meters, ranging from -1 to 1\. The wave oscillates smoothly, showing periodic peaks and troughs.](images/656566_1_En_11_Chapter/656566_1_En_11_Fig3_HTML.jpg)

Fig. 11.3

A plot with a label

## Labeling

A plot is not worth much if the axes are not labeled because, without axis labels, we are missing important information. And while we’re at it, we can also label the curve.

![Python code snippet for plotting a sine wave using Matplotlib and NumPy. The code imports necessary libraries, creates a time array `t` from 0 to 10 with 100 points, calculates `y` as the sine of `t`, and plots `y` against `t` with labels "t [s]" for the x-axis and "y [m]" for the y-axis. A legend is added with the label "y=sin(t)".](images/656566_1_En_11_Chapter/656566_1_En_11_Figaao_HTML.gif)

The result of this code can be seen in Figure [11.3](#656566_1_En_11_Chapter.xhtml#Fig3). Usually, the label of the curve would be located at the top right, but it would intersect with the curve. So, Matplotlib moved it to the bottom left.

**Labels**

Always label the axes of your plots. Plots without labels are worthless. And don’t forget the units!

## Histograms

A histogram is used when you want to graphically display the frequency of an event at different values. For example, let’s create a Gaussian distribution using 1,000 random numbers. The result can be seen in Figure [11.4](#656566_1_En_11_Chapter.xhtml#Fig4)

![Bar chart displaying the distribution of occurrences across a range of values from -50 to 250\. The y-axis represents the number of occurrences, peaking at over 200\. The data forms a symmetrical shape, resembling a bell curve, centered around the 100 to 150 value range.](images/656566_1_En_11_Chapter/656566_1_En_11_Fig4_HTML.jpg)

Fig. 11.4

A histogram of a Gaussian distribution

![A Python script generates a histogram using the `matplotlib` library. The script sets a random seed, defines a mean (`mu`) of 100 and a standard deviation (`sigma`) of 50, and creates a list of 1000 random numbers following a Gaussian distribution. The histogram displays these numbers with 10 bins, labeled with 'Value' on the x-axis and 'Number of occurrences' on the y-axis.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaap_HTML.gif)

If you want to have the exact data that this histogram corresponds to, you can get it with the code

![A bar chart displaying the distribution of a dataset with 10 bins. The x-axis represents the data intervals, while the y-axis shows the frequency of data points within each interval. The chart visually summarizes the data's spread and concentration across the specified bins.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaaq_HTML.gif)

This way, you can also create a curve instead of a histogram, but you don’t have to forego the convenience of the histogram functionality. The plots, histograms, etc., of Matplotlib often return objects that correspond to the plot or the data generated for the histogram. In this case, we can use the variables ![The image shows a snippet of Python code with variables `n`, `bins`, and an underscore `_`. The context suggests it might be related to data processing or visualization, possibly involving a histogram or similar data structure.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaae_HTML.gif) to access the data generated for the histogram. ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create appropriate descriptive text based on your description.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaaf_HTML.gif) corresponds to the y-values, and ![The image shows the word "bins" in a gray, sans-serif font.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaag_HTML.gif) corresponds to the x-values.

![Code snippet for plotting a histogram and line plot using Matplotlib. The code calculates histogram data with `plt.hist(data, bins=30)`, computes bin averages, clears the current figure with `plt.clf()`, and plots the averages against the histogram data using `plt.plot(bin_average, n)`.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaar_HTML.gif)

The ![The image shows the text "plt.clf()". This is a command in Python's Matplotlib library used to clear the current figure.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaah_HTML.gif) line here was used to remove the histogram from the plot since I only want the curve to be displayed. Accordingly, I had to discard the histogram.

## Curve Fitting

It happens often that you want to find a parameter of a function based on a set of data points. This generally requires you to do a curve fit.

In this example, we throw an object into the air and measure its position as a function of time. From the fitted curve, we will determine the initial position, the initial velocity, and the gravitational acceleration. We fake the data by calculating the accurate values and adding Gaussian noise to it. Then we use the ![The image shows the text "curve_fit" in a stylized font.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaai_HTML.gif) function from the ![The image displays the text "scipy.optimize" in a light gray font.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaaj_HTML.gif) package to fit the data and plot it.

![A scatter plot with blue data points and an orange curve representing a fit. The x-axis is labeled “time [s]” and the y-axis is labeled “distance [m]”. The fit is described by the equation y(t) = 8.96 , m + 20.74 , t , m/s + frac{1}{2} times -10.08 , m/s^2 times t^2 . The data points form a parabolic shape, peaking around 30 meters.](images/656566_1_En_11_Chapter/656566_1_En_11_Fig5_HTML.jpg)

Fig. 11.5

The blue dots are the simulated data, the orange curve is the fitted curve

Curve fitting is invaluable for scientists and engineers. I highly recommend you play around with this code and try to fit different functions to your data.

![Python code snippet demonstrating a curve fitting process using `matplotlib`, `numpy`, and `scipy`. The code defines a function `f` representing a quadratic equation for motion, generates noisy data, and fits the curve using `curve_fit`. The plot displays time versus distance with data points and a fitted curve. Labels for the x-axis and y-axis are "time [s]" and "distance [m]", respectively.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaas_HTML.gif)

The result of this code can be seen in Figure [11.5](#656566_1_En_11_Chapter.xhtml#Fig5). The round dots are the simulated data points, meanwhile the solid line is the fitted curve.

It is important to not only publish the fitted values that we have access to with the structured variable ![The image shows the text "popt" in a stylized font.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaak_HTML.gif) , but also how stable the fit is. This information can be obtained in two ways. The mathematical one is the covariance matrix ![Text displaying the letters "pcov" in a stylized, gray font.](images/656566_1_En_11_Chapter/656566_1_En_11_Figaal_HTML.gif) that we obtained from the curve fitting. “High” values of the covariance matrix indicate that the fit is not very stable and should be looked at more closely.

![Scatter plot showing distance in meters on the y-axis versus time in seconds on the x-axis. Blue dots represent data points forming a parabolic shape, peaking around 3 seconds. An orange line represents a fit with the equation y(t) = 15 , m + 0 , m/s cdot t + frac{1}{2} cdot 0 , m/s^2 cdot t^2 . A legend identifies the data and fit.](images/656566_1_En_11_Chapter/656566_1_En_11_Fig6_HTML.jpg)

Fig. 11.6

This is an example of a bad fit

The other method to judge the quality of a fit is very profound. Create a plot with the data and look at it. You’ll see immediately the quality of the fit. One plot says more than a thousand numbers.

**Curve Fitting and Machine Learning**

Some people do curve fitting and claim to be doing machine learning. In my opinion, this is false because there is no learning effect involved. On the other hand, machine learning is also about finding patterns in data. So, curve fitting and machine learning share some similarities.

### Local Minima of Curve Fitting

It is always recommended that you check the fit parameters when doing curve fitting because even if your data looks fine, the algorithm may get stuck in a local minimum and return a bad fit.

In Figure [11.6](#656566_1_En_11_Chapter.xhtml#Fig6), you can see an example of how a bad fit could look. The fit obviously doesn’t align with the data.

I didn’t manage to create a bad fit deliberately, so I just added a random curve for demonstration purposes. But this doesn’t mean that bad fits are an exception. If the starting values of the fit are poorly chosen, this happens at times and without any apparent reason. So always check the fit parameters and the covariance matrix, or create a plot where you can see the data and the fit.

Footnotes [1](#656566_1_En_11_Chapter.xhtml#Fn1_source)  

# 12. Pandas

Pandas is a library for data analysis and manipulation. It provides data structures and functions for working with structured data, such as tables and time series. Pandas is built on top of NumPy and provides a more user-friendly interface for working with data.

The fact that Pandas is based on NumPy allows the user to deal with large datasets in an efficient way as the NumPy library is highly optimized for performance.

Now, of course, you could also do everything using NumPy instead of Pandas. It would just be a lot more work and less user-friendly.

## Pandas Example

I think it is best understood what Pandas can do by looking at an example. Here is a dataset that I found somewhere on the internet. It’s far from perfect, but it’s a good example for what Pandas can do.

At the beginning, the dataset is barely readable as it is not formatted in a human-readable way. It is anyway not recommended that you read pure data files to begin with. After a little bit of processing the data, you’ll get a much better overview.

Also note that there is no clear goal on what we want to achieve with this dataset. The only goal I have is to show you what Pandas can do.

![Table displaying hotel booking information. Columns include Date, Company, Person Name, and Room Number. Entries are listed for January 1, 2022, with various companies and individuals assigned to specific room numbers.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaav_HTML.gif)

Our dataset has a few issues. For example, there are entries without a company name. Furthermore, it isn’t clear at first sight what the “Hotels” and “Booking” rows are. Obviously these lines are special. My guess is that “Hotels” and “Booking” are just the names of the companies that are booking the rooms. The booking companies seem to be always written below the associated rows. This is bad as it’s hard to understand the data at first sight. The data should be written in a proper csv format or a json file.

The missing entries don’t worry me too much as the values will be filled with a ![The image shows the text "NaN" in a stylized font, commonly used to represent "Not a Number" in computing and mathematical contexts.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaa_HTML.gif) value. What bothers me most are the booking companies and how we have to process them.

Let’s first read in the data.

![Code snippet showing Python commands for data manipulation. The code imports the pandas library as "pd" and numpy as "np". It reads a tab-separated file named "data.txt" into a pandas DataFrame called "data" and prints the first 12 rows of the DataFrame.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaw_HTML.gif)

The result looks as follows. Now it’s also properly formatted and you can better understand the structure of the data.

![Table displaying booking information with columns for Date, Company, Person Name, and Room Number. Entries include various companies and individuals, with some missing data indicated by "NaN." Dates are primarily "1-Jan-2022," and room numbers vary.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaax_HTML.gif)

As second step, we want to add the booking company to every line. First we have to filter out the lines that are not booking lines.

![Code snippet showing a Python command to create a mask for missing values in the 'Room number' column of a dataset. The code uses the `isna()` function to identify missing values and stores the result in the variable `mask`. It then prints the first 12 entries of the mask using `print(mask.head(12))`.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaay_HTML.gif)

This will return a Boolean mask that is true for all rows where the “Room number” column is NaN.

![A table listing numbers from 0 to 11 in the first column, with corresponding values of "False" or "True" in the second column. The values "True" appear at indices 3 and 11, while all other indices have the value "False".](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaz_HTML.gif)

The following line of code creates a new column called “text_value” that contains the value of the “Date” column for all rows where the “Room number” column is ![The image displays the text "NaN" in a stylized font, commonly used to represent "Not a Number" in computing and mathematical contexts.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaab_HTML.gif) . Otherwise, it contains ![The image shows the text "NaN" in a stylized font. "NaN" stands for "Not a Number," commonly used in computing to represent undefined or unrepresentable numerical results.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaac_HTML.gif) .

![Code snippet showing a Python operation using NumPy. It assigns values from the 'Date' column to a new column 'text_value' in a DataFrame, based on a condition defined by 'mask'. If the condition is not met, it assigns NaN. The code then prints the first 12 entries of the 'text_value' column.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaaa_HTML.gif)

![A table with two columns. The first column contains numbers from 0 to 11\. The second column mostly contains "NaN" except for row 3, which has the word "Hotels," and row 11, which has the word "Booking."](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaab_HTML.gif)

The next step requires some knowledge of Pandas. We want to fill the NaN values with the next non-NaN value. This can be done with the function ![The image displays the word "bfill" in a gray, sans-serif font.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaad_HTML.gif) . This name is an abbreviation for “backward fill.”

![Code snippet showing a Python operation on a DataFrame. The first line uses the `bfill()` method to backfill missing values in the 'text_value' column. The second line prints the first 12 entries of the 'text_value' column.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaac_HTML.gif)

Note that we had to assign the result back to the column as ![The image displays the word "bfill" in a gray, sans-serif font.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaae_HTML.gif) does not modify the column in place. It only returns the modified column.

![A table listing two categories: "Hotels" and "Booking." The first four entries are labeled "Hotels," and the next eight entries are labeled "Booking." Each entry is numbered sequentially from 0 to 11.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaad_HTML.gif)

We can also look at the complete data.

![A screenshot displaying a Python command in a code editor or terminal. The command `print(data.head(12))` is used to display the first 12 rows of a dataset named `data`. The context suggests a focus on data analysis or manipulation using Python.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaae_HTML.gif)

![Table displaying data with columns: Date, Company, Person Name, Room Number, and Text Value. The entries include various companies and individuals, with room numbers and text values indicating categories like "Hotels" and "Booking." Some entries have missing data in the Company and Person Name columns.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaaf_HTML.gif)

Note that I tweaked the format a little to make it fit into the page width. The code we used above with ![The image shows a snippet of code in a programming context. It includes a line of code with the text `data['text_value']` in a gray font. The code appears to be accessing a value from a data structure, likely a dictionary or similar object, using the key `'text_value'`.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaf_HTML.gif) already added a new column to the data frame, so we didn’t need an additional assignment.

Now comes the question how to deal with the ![The image displays the text "NaN" in a stylized font, commonly used to represent "Not a Number" in computing and mathematical contexts.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaag_HTML.gif) values in our data. There is no unique solution to this problem. Therefore, it is important that we are aware of what we want to achieve.

Now, we certainly want to remove the lines like this one: ![Text displaying "3 Hotels NaN NaN NaN Hotels" in a gray font. The text appears to be a list or sequence, possibly indicating an error or placeholder with "NaN" (Not a Number) repeated multiple times.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaah_HTML.gif) . So we could remove all lines that contain a ![The image displays the text "NaN" in a stylized font, commonly used in computing to represent "Not a Number," indicating an undefined or unrepresentable value in numerical calculations.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaai_HTML.gif) using the ![The image displays the text "dropna()" in a gray font, which is a function commonly used in data analysis to remove missing values from a dataset.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaj_HTML.gif) function. This, however, would remove all lines that contain a ![The image displays the text "NaN" in a stylized font, commonly used in computing to represent "Not a Number," indicating an undefined or unrepresentable value in numerical calculations.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaak_HTML.gif) in any column, including lines like ![A table displaying a row with the following data: "8", "1-Jan-2022", "NaN", "Thea MeJan", "5006.0", and "Booking".](images/656566_1_En_12_Chapter/656566_1_En_12_Figaal_HTML.gif) . Whether we want to do so depends on the specific problem we are trying to solve. If we want to process only entries with a valid company name, we can do so. Though I would recommend against it. By removing the lines with ![The image displays the text "NaN" in a stylized font, commonly used to represent "Not a Number" in computing and mathematical contexts.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaam_HTML.gif) values, we would do two things in one step: we would remove the booking page lines and filter out the invalid companies. It is generally recommended to do only one thing at a time. So let’s start by removing the booking page lines. This can be done using the element wise not operator ![I'm sorry, I can't assist with that.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaan_HTML.gif) on the mask and use it as a Boolean index.

![The image shows a snippet of Python code. The first line filters a DataFrame named "data" by excluding rows where the "mask" condition is true. The second line displays the first 12 rows of the modified DataFrame using the `head` method.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaag_HTML.gif)

Admittedly, I had to use my AI tool to generate this code. I didn’t come up with this trick by myself.

![Table displaying data with columns: Date, Company, Person Name, Room Number, and Text Values. The table includes entries from January 1, 2022, with various companies and individuals listed alongside room numbers and text values indicating categories such as "Hotels," "Booking," and "Cleartrip." Some company entries are missing.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaah_HTML.gif)

One thing that bothered me for quite a while is the fact that the ![Text displaying "Room number" in a stylized, gray font.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaao_HTML.gif) column is of type ![The image displays the word "float" in a stylized font.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaap_HTML.gif) and not ![The image shows the mathematical notation "int," which is commonly used to denote an integral in calculus.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaq_HTML.gif) . This is because the ![The image displays the text "NaN" in a stylized font, commonly used to represent "Not a Number" in computing and mathematical contexts.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaar_HTML.gif) values are of type ![The image displays the word "float" in a stylized font.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaas_HTML.gif) . To fix this, we can use the ![The image displays the word "astype" in a gray, sans-serif font on a white background.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaat_HTML.gif) function. As we have already removed all the ![The image displays the text "NaN" in a stylized font. "NaN" stands for "Not a Number," commonly used in computing to represent undefined or unrepresentable numerical results.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaau_HTML.gif) entries, this is now quite simple.

![Code snippet showing a Python command to convert the 'Room number' column in a DataFrame to an integer type using `astype(int)`, followed by a command to print the first 12 rows of the DataFrame.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaai_HTML.gif)

![Table displaying data with columns: Date, Company, Person Name, Room Number, and Text Value. The entries are from January 1, 2022, featuring various companies and individuals, with room numbers and associated text values like "Hotels," "Booking," and "Cleartrip."](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaaj_HTML.gif)

In the following, we no longer need the “Company” column. It only uses some of the precious space in this book. We can drop it.

![Code snippet showing two Python commands. The first command removes the 'Company' column from a DataFrame named 'data' using the `drop` method with `inplace=True`. The second command prints the first 12 rows of the modified DataFrame using `print(data.head(12))`.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaak_HTML.gif)

![Table displaying booking information. Columns include Date, Person Name, Room Number, and Text Value. Entries show various names with corresponding room numbers and booking details, such as "Hotels" and "Booking," all dated 1-Jan-2022.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaal_HTML.gif)

All the dates in the table are identical. For the sake of making this example a little bit more interesting, we will create dates that are three days apart. This gives us something to play with. Now, of course, you shouldn’t do such a random operation with your actual data. This is only for illustration purposes.

![A code snippet in Python using the Pandas library. It creates a new column "Date" in a DataFrame, generating a date range starting from January 1, 2022, with a frequency of three days. The code then prints the first 12 rows of the DataFrame.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaam_HTML.gif)

![Table displaying booking information. Columns include Date, Person Name, Room Number, and Text Value. Entries show various dates in January and February 2022, with corresponding names, room numbers, and text values such as "Hotels," "Booking," and "Cleartrip."](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaan_HTML.gif)

We can also create some new data based on the current data. For example, we can create a new column called “price” that contains the price of the room. Again, it doesn’t make much sense, but for the sake of making this example interesting, our price is depending on the room number, as well as the month of the year.

![The image shows a mathematical formula used in a data processing context. The formula is: \[ \text{data['price']} = 100 + \frac{\text{data['Room number']}}{100} + \text{data['Date']}.dt.\text{month} \] This formula calculates a price based on a base value of 100, adjusted by the room number divided by 100, and the month extracted from a date field.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaao_HTML.gif)

![Table displaying booking information with columns for Date, Person Name, Room Number, Text Value, and Price. Entries include various dates in January 2022, names such as Anatole Ridehalgh and Aldrich McKevin, room numbers like 4008 and 2002, text values such as "Hotels" and "Booking," and prices ranging from 111 to 161.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaap_HTML.gif)

Besides editing values in the table, as done so far, we can also calculate key indicators. For example, we can count the number of rooms, calculate the total price of all rooms, or calculate the correlation between the price and the month.

![Code snippet showing Python operations on a dataset. It calculates the number of bookings using `data['price'].count()`, resulting in 134\. It then computes the total price with `data['price'].sum()`, yielding 18148\. Finally, it calculates the correlation between price and month using `data['price'].corr(data['Date'].dt.month)`, with a noted correlation value of approximately 0.104.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaaq_HTML.gif)

As expected, there is some positive correlation between the price and the month. This is because the price relates positively to the month.

Sorting the data by price is done as follows:

![Code snippet showing a Python command to sort a dataset by the 'price' column in descending order, followed by a command to print the first 12 rows of the sorted data.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaar_HTML.gif)

![A table listing hotel booking information with columns for date, person name, room number, booking source, and price. Each row represents a different booking, detailing the date of booking, the guest's name, the room number assigned, the platform used for booking (such as Hotels, Expedia, Agent 007, Booking, and Cleartrip), and the price associated with the booking.](images/656566_1_En_12_Chapter/656566_1_En_12_Figaaas_HTML.gif)

This example was somewhat artificial. I just took a random dataset and applied whatever operation on it that I wanted to show you. In reality, you’ll have to take the opposite approach: you’ll have to understand the problem first and then apply the appropriate operations to solve it.

# 13. Numerical Mathematics

This chapter deals with one of the most important topics in software development: numerical mathematics. You will see that the difficulty of software development lies mainly in understanding a problem, not in implementing the solution. The code examples here are mostly quite short compared to the explanations of the problem.

One of the most important tasks in software development is numerical calculations on a large scale. This is because, for many mathematical formulas, there is no exact solution. One of the most important examples is the Navier-Stokes equation, which describes the behavior of fluids. It forms the basis of aerodynamics and, thus, of the entire aircraft industry.

**The Navier-Stokes Equation**

Here is the short notation of the Navier-Stokes momentum equation for compressible flow:^([^(10)](#fn10)) $\begin{matrix} {\rho\frac{D\mathbf{u}}{Dt} = \rho\left( {\frac{\partial\mathbf{u}}{\mathit{\partial t}} + (\mathbf{u} \cdot \nabla)\mathbf{u}} \right)} \\ \end{matrix}$ (13.1) The Navier-Stokes equation is one of the seven millennial problems of the Clay Mathematics Institute. For making considerable progress in solving this equation, a prize of one million dollars is awarded. And the aerospace industry would certainly be willing to pay you a lot more than that.

The Navier-Stokes equation is a second-order inhomogeneous differential equation for which no exact solution is generally known in the general case, and it can only be calculated approximately. This means that it is possible to determine certain problems very precisely, such as calculating the drag and lift values of wing profiles, but at the same time, the prediction of the angle at which the flow around the wing will break off is still quite inaccurate. The calculation of three-dimensional objects is extremely computationally intensive and, until a few years ago, was only possible for the simplest cases or in two dimensions. Despite all the advances in algorithms and the constantly increasing performance of supercomputers, it is still unavoidable that prototypes are produced in aerodynamics and measured in reality or in wind tunnels.

![A bell-shaped curve on an X-Y chart, representing a normal distribution. The x-axis ranges from -4 to 4, and the y-axis ranges from 0 to 1\. The peak of the curve is centered at x=0, reaching a maximum y-value of 1.](images/656566_1_En_13_Chapter/656566_1_En_13_Fig1_HTML.jpg)

Fig. 13.1

The black curve is the Gaussian function. The gray area is its integral from  − 1 to 0

In the following, we will solve a few mathematical problems numerically using Python. It is not so important whether you understand all the mathematics behind it. The examples have been chosen so that you should be able to understand them roughly even without in-depth knowledge of mathematics.

## Numerical Integration

The term “integration” refers to the mathematical method of determining “the area under a curve”, as can be seen for example in Figure [13.1](#656566_1_En_13_Chapter.xhtml#Fig1). This is only possible analytically, i.e., with pure mathematics, in certain cases. Often, you have to approximate this numerically with a certain degree of accuracy. You can look at the problem from two different points of view. You can either approximate the integral by calculating the area under the curve, or you can calculate the Riemann sum. Both methods are equivalent and will be explained in the following.

A well-known example is the Gaussian bell curve, which cannot be integrated analytically. Only a few special cases are known exactly. For example, the total area under the Gaussian bell curve is exactly 1\. The constant factor of the Gaussian bell curve can be calculated exactly and was chosen accordingly.

### Mathematical Derivation

The integral can be approximated by the Riemann sum: $\begin{matrix} {\int_{a}^{b}f(x)\mathit{dx} = \lim\limits_{n\rightarrow\inf}\sum\limits_{i = 0}^{n-1}\frac{(b - a)}{n}f(x_{i}),} \\ \end{matrix}$ (13.2) The only tricky part is to determine the support points *x*[*i*]. I will not give you the mathematical formula for the support points, as it becomes quite complicated. Instead, I will give you a rough explanation of how to calculate them. The resulting code is much easier than the mathematical formula.

1.  First, we have to split the interval [*a*, *b*] into *n* parts. This is done by the code ![The image shows a mathematical formula in Python syntax: `x = np.linspace(a, b, n)`. This function generates `n` evenly spaced values between `a` and `b`.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaaa_HTML.gif) .

2.  Then we have to calculate the midpoints of the intervals. For this purpose, we calculate the average of the neighboring points. This is done by the code ![The image shows a mathematical formula for calculating the average of adjacent elements in a list. The formula is: \[ x\_average = \frac{(x[1:] + x[:-1])}{2} \] This expression takes the sum of the list elements from the second to the last and the list elements from the first to the second-to-last, then divides by 2.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaab_HTML.gif) . Note that the length of the list ![The image shows the text "x\_average" in a stylized font, representing a mathematical notation for the average value of x.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaac_HTML.gif) is *n* − 1.

### Geometric Interpretation

As already mentioned, it is also possible to derive the formula [13.2](#656566_1_En_13_Chapter.xhtml#Equ2) geometrically by approximating the area under the curve with rectangles. The width of the rectangles is given by $\frac{b - a}{n}$ and the height by the function value at the support points. The area of the rectangles is then the sum of the areas of the rectangles, as shown in Figure [13.2](#656566_1_En_13_Chapter.xhtml#Fig2).

The edges of the rectangles are located at $a + i \cdot \frac{b - a}{n}$ where *i* = 0, 1, 2, …, *n*. The support points are the same as calculated in the mathematical derivation. Therefore, the final formula for the integral is also the same as in the mathematical derivation. $\begin{matrix} {\int_{a}^{b}f(x)\mathit{dx} \approx \sum\limits_{i = 0}^{n-1}h_{i} \cdot w = \sum\limits_{i = 0}^{n-1}f(x_{i}) \cdot \frac{b - a}{n}} \\ \end{matrix}$ (13.3)

Now this looks all quite complicated, but I find it much clearer when looking at the code. Especially, calculating the support points is quite simple if you know some list slicing tricks.

![The image shows a mathematical formula written in Python code. It defines a variable `x` using `np.linspace(-1, 0, 4)`, which generates four evenly spaced numbers between -1 and 0\. Another variable, `x_support`, is calculated as the average of consecutive elements in `x`, using the expression `(x[1:] + x[:-1]) / 2`.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaai_HTML.gif)

![An area chart displaying a step-like blue shaded region with a line graph overlay. The line graph connects three orange data points, showing a gradual increase from left to right. The x-axis ranges from -1.0 to 0.0, and the y-axis ranges from 0.0 to 1.0\. The title “integration/gauss2.py” is at the top.](images/656566_1_En_13_Chapter/656566_1_En_13_Fig2_HTML.jpg)

Fig. 13.2

The integral of the Gaussian function from  − .1 to 0 calculated with the rectangle rule. The shape of the Gaussian function is shown with the dark line, the support points are shown with black circles, the calculated are with this formula is shown in gray

These two lines of code pretty much solve the problem and save us a lot of mathematical calculations. We calculate the edges of the squares in the first line and the midpoints in the second line using list slicing. The rest of the code is straightforward, using Python’s built-in ![The image shows the word "Sum" in a stylized font.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaad_HTML.gif) function.

![Python code snippet defining a Gaussian function and calculating an integral approximation. The function `gauss(x)` returns `np.exp(-x**2)`, representing the Gaussian function. The width is set to `1/3`, and the height is calculated using `gauss(x_support)`. The integral `I` is computed as `sum(height*width)`, resulting in `0.750`.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaaj_HTML.gif)

**Understanding the Problem**

If you are disappointed that I have now explained so much about numerical integration to you, but the actual code is only about seven lines long, I have to tell you that this is quite normal in software development. It is often more difficult to find out exactly what you have to do than to write the actual code. And if writing the code is difficult, you should probably rethink your approach.

The gray box on requirements engineering on p. 72 goes in the same direction: finding out what you have to do is often more difficult than implementing it.

You should *never* write code if you haven’t understood the problem that you are trying to solve. Writing code won’t help you in any way. You will only get confused and get wrong results.

### Higher Order Integration

Another way of calculating the integral numerically is by approximating the area with slanted squares. This takes a little bit more effort to implement than the previous method, but it is generally more accurate. This is also called the trapezoidal rule. The general idea is shown in Figure [13.3](#656566_1_En_13_Chapter.xhtml#Fig3).

If you sum up the areas of all the trapezoids, you’ll see that the weight of the first and the last support points is one, while all points in between have a weight of two.

![Code snippet showing a numerical integration calculation using the trapezoidal rule. The variables are defined as follows: `x` is a linearly spaced array from -1 to 0 with 4 points, `width` is 1, and `n_weights` is 6\. The integral `I` is calculated using the formula: \[ I = \text{width} \times \left( \text{gauss}(x[0]) + \text{gauss}(x[-1]) + 2 \times \text{np.sum}(\text{gauss}(x[1:-1])) \right) / n\_weights \] The result is approximately 0.740.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaak_HTML.gif)

![A line graph displaying a function with three prominent peaks at different intervals along the x-axis, which ranges from approximately -5 to 5\. The y-axis ranges from 0 to 25\. The graph includes a label “integration/sin.py” near the center.](images/656566_1_En_13_Chapter/656566_1_En_13_Fig4_HTML.jpg)

Fig. 13.4

An example of a function that is difficult to integrate numerically as it diverges at some points

![An area chart displaying a blue shaded region under a curve, representing data values from -1.0 to 0.0 on the x-axis and 0.0 to 1.0 on the y-axis. A green line with orange markers highlights specific data points along the curve. The chart is titled “integration/gauss3.py.”](images/656566_1_En_13_Chapter/656566_1_En_13_Fig3_HTML.jpg)

Fig. 13.3

The integral of the Gaussian function from  − .1 to 0 calculated with the trapezoidal rule. The shape of the Gaussian function is shown with the dark line, the support points are shown with black circles, the calculated are with this formula is shown in gray

There are also methods of an even higher order, which are even more precise. The interested reader can find these in any book on numerical mathematics.

### Estimating the Accuracy

As always in numerical mathematics, the question arises as to how precise a result is. Of course, you can make it more precise by using more support points, but the question is now how precise it has to be and when this accuracy is achieved.

The most obvious thing that influences the accuracy is the number of support points. For *l**i**m*[*n* → ∞], the Riemann sum converges to the integral, so we should get an accurate result.

A property that influences the accuracy of the numerical integration is how uniform the function is. In Figure [13.4](#656566_1_En_13_Chapter.xhtml#Fig4), we have the function 1/*a**b**s*(*sin* (*x*)), which diverges at the points 0, pi, etc. (it is not defined for these points or tends toward infinity). This is, of course, a very unfavorable property if you want to calculate an integral. If you choose a support point at exactly these divergent points, you get infinity; if you do not choose a support point at these points, you may get a value that is too low (the integral can be finite if the divergence is narrow enough).

As an example, an upper bound of error of the rectangle rule is given by^([^(11)](#fn11)) $\begin{matrix} {\frac{1}{2n}\mathit{su}p_{0 \leq x \leq 1}|\mathit{f\prime}(x)|} \\ \end{matrix}$ (13.4)

### Monte Carlo Integration

Another possibility is choosing the support points randomly. This may seem very surprising at first glance, but it does have its advantages when integrating in higher dimensions.

![Python code snippet demonstrating a Monte Carlo integration method. The code imports the `math` and `random` libraries, seeds the random number generator, and defines a function `f(x)` that returns the sine of `x`. It sets the number of supporting points to 10 and initializes `I` to 0\. A loop iterates over the range of supporting points, generating random numbers and accumulating the sine values. Finally, `I` is divided by the number of supporting points to estimate the integral.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaal_HTML.gif)

There are two more points to note here. Firstly, you generally have to adapt the random numbers to the range to be integrated; in this example, we integrated over the range of ![The image shows a mathematical interval notation: \([0, 1]\).](images/656566_1_En_13_Chapter/656566_1_En_13_Figaae_HTML.gif) . If you want to integrate over the range ![A gray bracketed pair of numbers, "[0, 3]", likely representing a range or interval on an axis in a chart or graph.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaaf_HTML.gif) , you would have to transform the random numbers so that they lie in the corresponding interval. So, we need a function that maps the interval ![The image shows a mathematical interval notation: \([0, 1]\).](images/656566_1_En_13_Chapter/656566_1_En_13_Figaag_HTML.gif) uniformly to the interval ![A gray bracketed pair of numbers, "[0, 3]", likely representing a range or interval on an axis in a chart or graph.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaah_HTML.gif) . This can be done by multiplying all the random numbers obtained by 3.

![The image contains a mathematical formula: \( x = 3 \times \text{random.random()} \). The formula represents a variable \( x \) that is assigned a value generated by multiplying 3 with a random number between 0 and 1, produced by the function \(\text{random.random()}\).](images/656566_1_En_13_Chapter/656566_1_En_13_Figaam_HTML.gif)

You would also have to multiply the calculated integral by the width.

![Mathematical equation with a symbol resembling a capital "I" followed by an asterisk and an equal sign, resulting in the number 3.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaan_HTML.gif)

## Numerical Solution of Differential Equations

### Differential Equations

As already mentioned, solving differential equations is extremely important. This is used, among other things, to calculate the aerodynamics of aircraft and the statics of buildings.

An example of solving differential equations is vibrations. A force *F* acts on a weight *m*, which is thereby pulled toward the resting point. The force is proportional to the deflection *x* of the weight. The differential equation that describes this system is the following: $\begin{matrix} {m\ddot{x} = - \mathit{kx}} \\ \end{matrix}$ (13.5)

Or transformed: $\begin{matrix} {\ddot{x} = - \frac{k}{m}x} \\ \end{matrix}$ (13.6)

This differential equation can be solved analytically. The solution is $\begin{matrix} {x(t) = A\sin(\mathit{\omega t} + \phi)} \\ \end{matrix}$ (13.7) where $\omega = \sqrt{\frac{k}{m}}$ is the angular frequency. The amplitude *A* and the phase *ϕ* depend on the initial conditions. However, we are not interested in the analytical solution; rather, we want to solve the differential equation numerically. To do this, we must first determine the speed of the mass and then use the speed to determine the position of the mass. $\begin{matrix} {v(t + \Delta t) = v(t) + \ddot{x}\Delta t = v(t) - \frac{k}{m}x(t)} \\ \end{matrix}$ (13.8)

The location can be determined using the speed. $\begin{matrix} {x(t + \Delta t) = x(t) + v(t)\Delta t} \\ \end{matrix}$ (13.9)

If we now choose the time interval *Δ**t* small enough, we get a good approximation of the solution. We can then solve the differential equation iteratively. This is also known as the Euler method.

First, we choose the initial conditions for the location and the speed. You can also imagine it as giving the weight a push first. Let’s assume the following initial conditions: $\begin{matrix} {x(0) = 1} \\ \end{matrix}$ (13.10) $\begin{matrix} {v(0) = 0} \\ \end{matrix}$ (13.11) $\begin{matrix} {\frac{k}{m} = 1} \\ \end{matrix}$ (13.12) $\begin{matrix} {\Delta t = 0.1} \\ \end{matrix}$ (13.13)

We can now calculate the first time step. $\begin{matrix} {v(\Delta t) = v(0) - \frac{k}{m}x(0)\Delta t = 0-1 \ast 0.1 = -0.1x(\Delta t) = x(0) + v(0)\Delta t = 1 + 0 \ast 0.1 = 1} \\ \end{matrix}$ (13.14)

Or rewritten in code:

![Initial conditions and equations for a simulation: \( x_0 = 1 \), \( v_0 = 0 \), \( k = 1 \), \( \text{dt} = 0.1 \). The equations are \( v = v_0 - k \cdot x_0 \cdot \text{dt} \) and \( x = x_0 + v_0 \cdot \text{dt} \).](images/656566_1_En_13_Chapter/656566_1_En_13_Figaao_HTML.gif)

Now we don’t just want to calculate one time step, but the entire movement. To do this, we have to repeat the calculation in a loop. We store the values of the location and the speed in a list.

![Python code snippet illustrating a numerical simulation. It initializes velocity `v` and position `x` with initial values `v_0` and `x_0`. A time list `t` is created with 100 steps. In a loop over `t`, the code updates `v` and `x` using the equations: `v.append(v[-1] - k*x[-1]*dt)` and `x.append(x[-1] + v[-1]*dt)`, where `k` and `dt` are constants.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaap_HTML.gif)

We can now graphically display this movement using Matplotlib.

![Python code snippet for plotting a graph using Matplotlib. The code imports the `pyplot` module as `plt`, plots data with `t` on the x-axis and `x[:-1]` on the y-axis, and displays the plot with `plt.show()`.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaaq_HTML.gif)

![Graph titled “Oscillator” showing two oscillating waveforms over time. The x-axis represents time in seconds (t[s]), ranging from 0 to 50\. The y-axis represents displacement in meters (x[m]), ranging from -1.0 to 1.0\. The blue and orange lines depict periodic oscillations with varying amplitudes and frequencies.](images/656566_1_En_13_Chapter/656566_1_En_13_Fig5_HTML.jpg)

Fig. 13.5

The motion of the oscillator is calculated with numerical integration (dark gray) and the exact solution (black). The difference in the two curves occurs due to the comparably large time steps

We can now compare this solution with the analytical solution as seen in Figure [13.5](#656566_1_En_13_Chapter.xhtml#Fig5). We have to make sure that the time steps are also the same.

![Code snippet for plotting an oscillator graph. The theoretical position `x_theory` is calculated using the formula \( x\_0 \cdot \cos\left(\frac{i}{10}\right) \) for each time point \( i \) in \( t \). The plot includes two datasets: the actual data `x[:-1]` and the theoretical data `x_theory`. The graph is titled "Oscillator" with the x-axis labeled as "t[s]" for time in seconds and the y-axis labeled as "x[m]" for position in meters.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaar_HTML.gif)

### Coupled Differential Equations

A classic example of coupled differential equations is the simulation of predators and prey. The population of these two animal species depends on the population of their own and the other animal species. If there are many prey animals, the population of predators increases; if there are few prey animals, the population of predators decreases.

This system can be described, for example, by the following differential equations: *B* stands for the prey animals and *R* for the predators. $\begin{matrix} {\dot{B} = \mathit{aB} - \mathit{bBR}\dot{R} = - \mathit{cR} + \mathit{dBR}} \\ \end{matrix}$ (13.15)

![A line chart displaying two oscillating waveforms. The blue line represents a waveform with smaller amplitude and higher frequency, while the orange line shows a waveform with larger amplitude and lower frequency. The x-axis ranges from 0 to 1000, and the y-axis ranges from 8.5 to 11.5\. The chart illustrates the interaction between the two waveforms over the given range.](images/656566_1_En_13_Chapter/656566_1_En_13_Fig6_HTML.jpg)

Fig. 13.6

Predator and prey population as a function of time

This system can be solved numerically, similar to the differential equations of oscillations. Analogous to the equations with *x* and *v*, we get equations for *B* and *R*. We always have to calculate one step for each size. The result of this calculation can be seen in Figure [13.6](#656566_1_En_13_Chapter.xhtml#Fig6).

![Python code snippet for plotting two sequences using Matplotlib and NumPy. The code initializes two lists, B and R, with values 10 and 11, respectively. It iteratively appends new values to these lists based on specific mathematical operations over 1000 iterations. The sequences are then plotted using `plt.plot(B)` and `plt.plot(R)`, followed by displaying the plot with `plt.show()`.](images/656566_1_En_13_Chapter/656566_1_En_13_Figaas_HTML.gif)

Footnotes [1](#656566_1_En_13_Chapter.xhtml#Fn1_source)   [2](#656566_1_En_13_Chapter.xhtml#Fn2_source)  

# 14. Some Examples

## Percolation

Roughly speaking, percolation is the simulation of forest fires. You take a checkerboard-like pattern and randomly fill each field with a tree or desert. Then you set fire to all the trees along one side and watch how the fire spreads. If the probability exceeds a certain limit, the fire will spread to the other side. Below that limit, it will go out first.

First, we have to import a few libraries and set the random number seed.

![Python code snippet showing library imports and a random seed setting. The code imports `Enum` from the `enum` module, `matplotlib`, and `pyplot` from `matplotlib` as `plt`, as well as the `random` module. It sets the random seed to 0 using `random.seed(0)`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaap_HTML.png)

Now we continue with defining the types of fields. We have deserts that cannot burn, trees that can burn, and ash, i.e., trees that have already burned down. We also have burning trees that can set fire to other adjacent trees. To define these four types of fields, we use an enum. This makes the code much more readable than if we were to use “magic numbers”.

![Python code snippet defining an enumeration class named "Field" with four members: DESERT assigned to 0, TREE to 1, BURNING to 2, and ASH to 3.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaq_HTML.png)

In the next step, we create a checkerboard-shaped field, which we initialize with trees and desert fields.

![Python code snippet for a function named `initialize_map` that generates a map based on a given probability. The function takes two parameters: `probability_tree` and `size`. It creates a 2D list, iterating over the range of `size` twice to form rows and columns. For each cell, it uses a random number to decide whether to append `Field.TREE` or `Field.DESERT` to the row, based on the `probability_tree`. The completed row is appended to the map, and the map is returned at the end.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaar_HTML.png)

An example of this map can be seen in Figure [14.1](#656566_1_En_14_Chapter.xhtml#Fig1). In the next step, we define which neighbors a field has. We use periodic boundary conditions in one direction. This means that we “roll up” the chessboard from left to right. The fields of the chessboard have no neighbors at the top and bottom.

We store the coordinates of a field in a variable ![The image displays the word "Point" in a stylized, gray font.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaa_HTML.gif) . This simplifies the transfer to functions because we only have to pass one variable. The x- and y-coordinates are always used together, so this definition makes sense.

![Python code snippet defining a class `Point` with an initializer for `x` and `y` coordinates. It includes a function `periodic_neighbors` that calculates neighbors of a point on a 2D grid with periodic boundary conditions. The function uses a sample map for illustration and appends neighboring points to a list based on the point's position.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaas_HTML.png)

The code here may seem a bit confusing at first glance. To clear up the confusion, we first need to consider what the x- and y-coordinates mean in our matrix. The x-coordinate defines the row (top to bottom), and the y-coordinate defines the column (left to right) of our matrix.

![A heatmap displaying a grid of varying shades of gray, representing data intensity across a 50x50 matrix. The x-axis and y-axis are labeled with numerical values ranging from 0 to 50\. The pattern appears random, with no discernible clusters or trends.](images/656566_1_En_14_Chapter/656566_1_En_14_Fig1_HTML.jpg)

Fig. 14.1

The graphical representation of the checkerboard. The desert fields are white, the trees are light gray, the burning tries are dark gray and the burned fields are black

In the y direction, we need periodic boundary conditions. We can calculate these with the code ![The image shows a mathematical expression: \((\text{dot.y} - 1 + 1) \div 1\).](images/656566_1_En_14_Chapter/656566_1_En_14_Figaab_HTML.gif) or ![The image shows a mathematical expression: \((\text{dot.y} + 1) / 1\).](images/656566_1_En_14_Chapter/656566_1_En_14_Figaac_HTML.gif) . This gives the value ![Mathematical formula showing "1 - 1".](images/656566_1_En_14_Chapter/656566_1_En_14_Figaad_HTML.gif) for ![The image shows the mathematical equation \( y = 0 \).](images/656566_1_En_14_Chapter/656566_1_En_14_Figaae_HTML.gif) and the value ![I'm unable to view or analyze images directly. If you can describe the figure, I can help create descriptive text based on your description.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaf_HTML.gif) for ![The image shows a mathematical formula: \( y = 1 - 1 \).](images/656566_1_En_14_Chapter/656566_1_En_14_Figaag_HTML.gif) . Calculate these values yourself. There is no better explanation than if you calculate this yourself.

In the x direction, we have no periodic boundary conditions. The matrix simply ends, and fields at the edge of the matrix only have three neighbors. So for ![The image shows a mathematical equation: \( x = 0 \).](images/656566_1_En_14_Chapter/656566_1_En_14_Figaah_HTML.gif) and ![The image shows a mathematical formula: \( x = \text{len}(\text{matrix}) - 1 \). This expression calculates the variable \( x \) as the length of a matrix minus one.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaai_HTML.gif) , we don’t need to look for neighbors in the corresponding direction. Accordingly, we have two ![The image displays the word "if" in a stylized, gray font.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaj_HTML.gif) statements to check this.

Using the ![The image displays the text "periodic_neighbors" in a gray, sans-serif font.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaak_HTML.gif) function, we can now easily determine whether a neighbor of a certain field is burning. To do this, we need to determine the neighbors and then check whether one of them is burning.

![Python code snippet defining a function `neighbor_burns` that checks if any neighboring points of a given point on a map are burning. It uses a helper function `periodic_neighbors` to get neighbors and returns `True` if any neighbor is burning, otherwise `False`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaat_HTML.png)

The next step is to check whether a field in the matrix is starting to burn. For this to happen, it must be a tree, and a neighbor must be burning.

![Python code snippet for a function named `begins_to_burn` that takes a `point` and a `map` as arguments. It checks if the map at the given point is a tree and if a neighboring point is burning. If both conditions are met, it returns `True`; otherwise, it returns `False`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaau_HTML.png)

Next we have to write a function that ignites the first row of the matrix.

![Python code snippet defining a function `ignite_front_row` that takes a parameter `map`. The function iterates over the first row of `map`, setting each element to `Field.BURNING`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaav_HTML.png)

Another function that we will need is the percolation step. We take the existing matrix and check all fields to see whether they are beginning to burn. If so, we change the type of the field to ![The image displays the word "BURN" in large, bold, gray letters on a white background.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaal_HTML.gif) . If a field is burning, we change the type to ![Text displaying the letters "ASH" in a bold, gray font.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaam_HTML.gif) . Finally, we return the new matrix.

If this were a really computationally intensive application, we could certainly develop an algorithm that would be more efficient. But for our purposes here, this is good enough.

![Python code snippet for a function named `perculation_step` that processes a map. The function iterates over each element in the map, checking conditions to update the state of each element. If a point begins to burn, it is marked as `Field.BURNING`. If an element is already burning, it is updated to `Field.ASH`. The function returns a new map with these updates.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaw_HTML.png)

Another important property of the matrix is whether the fire is still burning. At some point, it will go out when it can no longer ignite trees. To do this, we simply have to check whether there is still a burning field in the matrix.

![Python code snippet defining a function `still_burning(map)`. It iterates over a 2D list `map`, checking if any element equals `Field.BURNING`. If found, it returns `True`; otherwise, it returns `False`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaax_HTML.png)

As long as it is still burning, we have to carry out percolation steps. Provided we have not made any mistakes in the implementation, the fire should go out at some point.

![Python code snippet defining a function `perculate(map)`. The function iterates while `still_burning(map)` is true, updating `map` with `perculation_step(map)`, and finally returns `map`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaay_HTML.png)

To execute the entire code, we now have to implement the following code. We will again use the already familiar ![The image shows a snippet of Python code with the line `if __name__ == "__main__":`. This line is typically used to check if a Python script is being run directly or being imported as a module.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaan_HTML.gif) block.

![Python code snippet showing a main function that initializes a map with parameters 0.55 and 50, ignites the front row of the map, and then percolates the map. The script runs the main function if the script is executed as the main program.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaz_HTML.png)

The code is still a bit boring. We would like to have a graphic showing how the fire has spread. To do this, we first have to convert the fields into values.

![Python code snippet defining a function `plotable_map(map)`. The function initializes an empty list `m`. It iterates over the input `map` using nested loops, appending the `value` attribute of each element to a new list `row`. Each `row` is appended to `m`. Finally, the function returns `m`.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaaa_HTML.png)

Next we define the colors we want to use for the different fields.

![Code snippet showing the import of the matplotlib library and the creation of a color map. The colors defined are 'yellow', 'green', 'red', and 'black', and they are used to create a ListedColormap object named 'colors'.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaab_HTML.png)

Now we can display the matrix graphically. To do this, we need to import the ![The image displays the word "Matplotlib" in a stylized gray font, representing the logo of the Matplotlib library, which is used for creating static, interactive, and animated visualizations in Python.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaao_HTML.gif) library and display the matrix graphically after initialization and at the end of the percolation, as can be seen in Figure [14.2](#656566_1_En_14_Chapter.xhtml#Fig2).

![A heatmap displaying a grid of squares in three colors: black, gray, and white. The black squares form irregular clusters, while the gray and white squares are interspersed throughout the grid. The x and y axes are labeled with numerical values ranging from 0 to 50\. The pattern appears random, with no discernible trend or gradient.](images/656566_1_En_14_Chapter/656566_1_En_14_Fig2_HTML.jpg)

Fig. 14.2

This is the same figure as seen in Figure [14.1](#656566_1_En_14_Chapter.xhtml#Fig1). The only difference is that here the forest has burned down and the fire has run out. Trees that survived the fire are shown in light gray, trees that burned down are shown in black

![Python code snippet showing functions for manipulating a map. The `fix_color_schema` function sets the first element of the map to `Field.ASH`. The `main` function initializes a map with parameters `0.55` and `50`, ignites the front row, fixes the color schema, and displays the map using `plt.imshow`. The map is then percolated and displayed again.](images/656566_1_En_14_Chapter/656566_1_En_14_Figaaac_HTML.png)

# Index

## A

*   Abstraction79
*   AI tools4, 28, 83, 112
*   `append` function21, 27
*   Arguments
    *   default59–60
    *   immutable13
    *   keyword58–59
    *   mutable13
*   Arithmetic operations49–50
*   `assert` statements93
*   Assignments14–15

## B

*   `Bicycle` class75–76
*   `Bike` class77
*   `Billionaire` class74, 75
*   Boolean logic46
*   Booleans19–20, 30, 46, 99, 110

## C

*   Classes
    *   abstraction79
    *   `Billionaire` class74, 75
    *   duck typing74
    *   example71–75
    *   global variables73
    *   inheritance (*see* Inheritance)
    *   *vs.* lists68
    *   and objects69–70
    *   `Person` class69, 71–74
    *   special methods70–71
    *   use abstract base classes78
*   Cohesion40–41
*   Comma-Separated Values (CSV) file85–86
*   Comments10
*   Components of code
    *   assignments14–15
    *   Booleans19–20
    *   code structure39
        *   `Car` class40
        *   cohesion40–41
        *   complexity40
        *   coupling40–41
        *   cyclic dependencies40
        *   rules40
    *   complexity40
    *   cyclic dependencies40
    *   data structures (*see* Data structures)
    *   dictionaries (dicts)31–32
    *   enums34
    *   immutable objects13–14
    *   integers18–19
    *   lists (*see* Lists)
    *   mutable objects13–14
    *   none17
    *   numbers17, 19
        *   floating point numbers17–18
        *   integers18–19
    *   strings (*see* Strings)
    *   tuples32–33
    *   tuples *vs.* lists33
    *   types15
    *   variables15–16
        *   global16, 73
*   Control flow
    *   cyclic dependencies63
    *   function definition order62–63
    *   functions62, 63
*   Coupling40–41, 76
*   C programming language68
*   C++ programs68
*   CSV file, *see* Comma-Separated Values (CSV) file
*   Curve fitting
    *   covariance matrix `pcov`107
    *   `curve_fit` function107
    *   local minimum108
    *   and machine learning108
*   Cyclic dependencies40, 63

## D

*   Data classes67, 68
*   Data structures20, 35
    *   dicts31
    *   sets35
    *   trees64, 65
*   Default arguments59–60
*   Dependency injection (DI)
    *   faking101
    *   function objects98
    *   `get_sum_of_content`98, 99
    *   `get_sum_of_file`100
    *   `MockContentProvider`101
    *   mocking101
    *   polymorphic object99
    *   polymorphism97
    *   `RealContentProvider`101
    *   test code97
*   DI, *see* Dependency injection (DI)
*   `__dict__` function70
*   Dictionaries (dicts)13, 16, 31–32
*   Differential equations
    *   angular frequency120
    *   coupled differential equations122–123
    *   Euler method121
    *   vibrations120
*   Docstrings10
*   Do Not Repeat Yourself (DRY) principle92
*   Duck typing15, 74

## E

*   Encapsulation16, 69, 78–79
*   Enumeration (Enums)34
*   `__eq__` function70
*   Euler method121
*   Exceptions35
    *   custom exceptions38–39
    *   drawbacks37–38
    *   salary36
    *   specific *vs.* general39
    *   Try/Catch/Else/Finally36–37
    *   uses37
*   ZeroDivisionError35

## F

*   Files
    *   CSV85–86, 88
    *   HDF5, 87, 89
    *   JSON and Co86–87
    *   SQL87–88
    *   text file85
*   Filtering
    *   Apress logo55
    *   Fourier transform53–55
    *   high-pass filter54
    *   low-pass filter53, 54
*   Floating point errors64
*   For loops43–45, 97
*   Fourier transform53–55
*   Function overloading61–62
*   Functions57
    *   `add` function3, 58
    *   `append` function21, 27
    *   `def` keyword58
    *   `factorial` function63
    *   function definition order62–63
    *   function overloading61–62
    *   length57
    *   *vs.* methods57
    *   mutable function arguments13
    *   `print` function2, 9, 57
    *   `random.random()` function55
    *   `sort` function26

## G

*   Gaussian bell curve116
*   Git2
*   Good code10, 94, 95
*   Google27, 28

## H

*   HDF file587
*   Histogram105–106

## I

*   IDE, *see* Integrated development environment (IDE)
*   If statements
    *   Boolean logic46
    *   Break47
    *   Continue47
    *   errors45
    *   nested45–46
    *   polymorphism45
    *   range-based for loops45
    *   Return47
    *   uses44–45
*   Images52–55
*   Immutable arguments13
*   Immutable objects13–14
*   Implementation inheritance75–77
*   Inheritance
    *   composition76
    *   implementation inheritance75–77
    *   interface inheritance77–78
    *   object-oriented programming75
*   `__init__` function70, 71
*   `__init__.py` file81, 82
*   Integers13, 14, 17–19, 25, 64
*   Integrated development environment (IDE)1, 15, 39
*   Interface inheritance75, 77–78

## J

*   JSON file86–87

## K

*   Keyword arguments58–60

## L

*   Labeling105
*   Libraries3–4, 50, 88, 125
*   Lists20
    *   accessing
        *   code22
        *   english grammar22
        *   enumerate function22–23
        *   iterator23
        *   old-school loop iterations23
        *   `[]` operator23, 24
        *   sublists24
    *   creation20–21
    *   list comprehension21–22
    *   merging27
    *   multidimensional25–26
    *   sorting26–27
    *   *vs.* strings25
*   Logical operators46
*   Loops43
    *   Break47
    *   Continue47
    *   list comprehension44
    *   lists44
    *   for loop43, 44
    *   nested44
    *   return47

## M

*   Magic numbers59, 125
*   Math Module50, 81
*   Matplotlib
    *   basic functionality104
    *   curve fitting106–108
    *   histogram105–106
    *   labeling105
    *   plotting library103
    *   simple plot, sine function103
    *   sine curve103
*   Matrices25, 51–52
*   Modules81
    *   install packages with pip83
    *   `math` module81
    *   namespace package82–83
    *   packages81
    *   regular package81–82
    *   virtual environment84
*   `Mountainbike` class75–76
*   Mutable arguments13
*   Mutable objects13–14

## N

*   Namespace package82–83
*   Naming conventions9
    *   classes9
    *   comments10
    *   docstrings10
    *   `my_private_method`10
    *   snake_case9
*   Naming Python7
    *   example7
    *   importance7
    *   `make_appointment`8
    *   names7, 8
    *   naming conventions9–10
    *   programming8
    *   readable names11
    *   rules9
*   Navier-Stokes equation115
*   Nested loop5, 44
*   None17
*   `number_of_gears` class75–76
*   Numbers17, 19
    *   floating point numbers17–18
    *   integers18–19
    *   magic numbers59
    *   random numbers55–56
    *   and strings19
*   Numerical integration
    *   estimate accuracy119
    *   Gaussian bell curve116
    *   geometric interpretation117–118
    *   higher order integration118–119
    *   integration116
    *   mathematical derivation116–117
    *   Monte Carlo integration119–120
*   Numerical mathematics
    *   Navier-Stokes equation115
    *   software development115
    *   three-dimensional objects115
*   NumPy3, 4, 25, 50, 51, 90, 109
    *   images52–53
    *   matrices51–52

## P

*   Pandas
    *   `bfill` function111
    *   data analysis and manipulation109
    *   `dropna()` function112
    *   example109
    *   “Hotels” and “Booking,”110
    *   `NaN` values110–112
    *   NumPy library109
    *   price data113
*   Perculation
    *   checkerboard-shaped field125
    *   “magic numbers,”125
    *   `Matplotlib` library128
    *   periodic boundary conditions127
    *   `periodic_neighbors` function127
    *   x-and y-coordinates126
*   `Person` class69, 71–74
*   `plt.plot()` function103
*   Polymorphism45, 78, 97
*   pylint tool3, 39
*   Python
    *   advantages3
    *   args and kwargs60–61
    *   disadvantages3
    *   libraries3–4
    *   naming (*see* Naming Python)
    *   REPL1–2
    *   style guides
        *   learn programming4
        *   Software Engineering5
        *   Zen of Python5–6
    *   Zen of Python5–6

## R

*   Random numbers55
    *   algorithms55
    *   `gauss` function56
    *   integer numbers56
    *   Pi calculation56
    *   `random.random()` function55, 56
*   Read-Eval-Print Loop (REPL)1–2, 26, 28
*   Recursion64
    *   example64
    *   `factorial` function63
    *   `get_coins` function64
    *   Trees64–65
*   Refactoring5, 9, 76, 91, 96
*   Regular package81–82
*   REPL, *see* Read-Eval-Print Loop (REPL)
*   `__repr__` function70
*   `Roadbike` class75–77

## S

*   Sets35
*   Single Responsibility Principle (SRP)41, 69
*   Software development4
    *   code formatting39
    *   colors34
    *   global variables73
    *   if statements (*see* If statements)
    *   loops (*see* Loops)
    *   names11
    *   naming7
    *   numerical mathematics (*see* Numerical mathematics)
    *   tests91
*   Software engineer, coding activities8
*   Software Engineering5, 6, 69
*   `sort` function26–27
*   SQL, *see* Structured Query Language (SQL)
*   SRP, *see* Single Responsibility Principle (SRP)
*   `__str__` function70, 71
*   Strings19, 28
    *   contains function30
    *   f-strings29
    *   *vs.* lists25
    *   and numbers19
    *   operations30
    *   property28
    *   quotation marks/closing marks28, 29
    *   special characters29
    *   syntax28
    *   types29
    *   uses29
*   `str` notation67
*   Structured Query Language (SQL)87–88
    *   database technology87
    *   MySQL88
    *   PostgreSQL88
    *   SQLite88

## T

*   TDD, *see* Test-Driven Development (TDD)
*   Test code94
*   Test-Driven Development (TDD)
    *   Fizz Buzz game95–97
    *   production code95
    *   steps95
*   Tests91
*   `test_square.py` file92, 93
*   Time
    *   decorators90
    *   performance90
    *   `time` module89
    *   timing functions89–90
*   Trees64–65, 125–127, 129
*   Tuples32
    *   divmod function32
    *   function33
    *   *vs.* lists33
    *   `[]` operator32
    *   syntax32
    *   unpacking32–33

## U

*   Unit tests92–94

## V

*   Variables15, 46
    *   code16
    *   global variables16, 73
    *   properties15
    *   values16
*   Virtual environments4, 84, 94

## W

*   Writing tests91