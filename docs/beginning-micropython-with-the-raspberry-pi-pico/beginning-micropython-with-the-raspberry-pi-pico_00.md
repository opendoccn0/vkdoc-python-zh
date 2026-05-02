
![](img/978-1-4842-8135-2_CoverFigure.jpg)

ISBN 978-1-4842-8134-5e-ISBN 978-1-4842-8135-2 [`doi.org/10.1007/978-1-4842-8135-2`](https://doi.org/10.1007/978-1-4842-8135-2) © Charles Bell 2022 This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Apress imprint is published by the registered company APress Media, LLC, part of Springer Nature.

The registered company address is: 1 New York Plaza, New York, NY 10004, U.S.A.

*I dedicate this book to my brother, Ronald, who is in our hearts and in our prayers daily. May God bless you and heal you.*

Introduction

The Raspberry Pi is the most popular single-board computer platform available. The boards are inexpensive, run the latest fully featured operating systems, and are backed by a growing ecosystem of developers, engineers, enthusiasts, and hobbyists. But raspberrypi.org wasn’t done there. Now, we have a Raspberry Pi microcontroller called the Raspberry Pi Pico.

The Raspberry Pi Pico, with a very low cost, small form factor, and system-on-the-chip technology, is enabling many more people to learn, experience, and complete projects that would previously have required special (and expensive) hardware or having to learn a complex programming language – MicroPython. Built on the parent language, Python, MicroPython provides all of the ease of programming and hardware access in Python with a special interpreter built-in that allows the Pico to boot and execute MicroPython code. Nice.

This book presents a beginner’s guide to MicroPython and the Raspberry Pi Pico. I cover topics including a tour of the Pico and related hardware, a tutorial on MicroPython programming, what types of sensors exist, how they communicate their values (observations or events), how they can be used in your MicroPython projects, and how to build your own Internet of Things (IoT) projects.

## Who This Book Is For

I have written this book with a wide variety of readers in mind. It is intended for anyone who wants to get started building their IoT projects without learning a complicated programming language or those who want to learn how to use components, devices, and sensors with a Raspberry Pi Pico.

Whether you have already been working with IoT projects, or maybe have taken an introductory electronics course, or even have read a good Apress book on the Raspberry Pi, you will get a lot out of this book. Best of all, if you ever wanted to build your own IoT solutions, this book is just what you need!

Most importantly, I wrote this book to meet my own needs. Although there are some excellent books on the Raspberry Pi, sensors, IoT, and MicroPython, I could not find a single reference that showed how to put all of these together.

## About the Chapters

There are fourteen chapters, six of which include projects that demonstrate and teach key concepts of building IoT projects. There are also chapters that introduce MicroPython, present an overview of the hardware, and teach you how to program in MicroPython, and there’s also an introduction to electronics for beginners.

The project chapters are split into two groups, those projects that require discrete components to form simple IoT solutions and those that use the Grove component system to utilize Grove modules to build more sophisticated IoT projects without soldering.

Depending on your skill level with the chapter topic, you may find some of the projects easier to complete than others. It is my hope that you find the projects challenging and enlightening (but, more importantly, informative) so that you can complete your own projects. The following presents an overview of each chapter.

### Chapter 1 – Introducing the Raspberry Pi Pico

In this chapter, you will learn what makes the Pico different from the Raspberry Pi boards, what a microcontroller is, and a demonstration of how easy it is to work with the Raspberry Pi Pico.

### Chapter 2 – Introducing MicroPython

You will learn more about MicroPython including an overview of how to get started. The examples in this chapter are intended to give you a taste of what you can do rather than a detailed tutorial. That said, I encourage you to attempt the examples for practice. We will see a detailed tutorial for programming MicroPython in Chapter 3 and take a deeper dive into the software libraries for lower-level hardware support in Chapter 4.

### Chapter 3 – How to Program in MicroPython

In this chapter, you will learn some of the basic concepts of Python programming. We begin with the building blocks of the language such as variables, modules, and basic statements and then move into the more complex concepts of flow control and data structures. While the material may seem to come at you in a rush, this tutorial on Python covers only the most fundamental knowledge of the language and how to use it on your PC and Pico. It is intended to get you started writing Python applications quickly.

If you know the basics of Python programming, feel free to skim through this chapter. However, I recommend working through the example projects at the end of the chapter, especially if you’ve not written many Python applications.

### Chapter 4 – Low-Level Hardware Support

The chapter begins with a more detailed look at the GPIO header and pins. In this chapter, you will learn the MicroPython libraries available for you to use in your projects and take a brief look at the low-level hardware support in MicroPython for the Pico. Finally, you will also revisit working with breakout boards to demonstrate some of the libraries and hardware protocols and techniques discussed in previous chapters.

### Chapter 5 – Electronics for Beginners

In this chapter, you will see an overview of electronics commonly found in electronics projects. I include an overview of some of the basics, descriptions of common components, and an introduction to sensors. If you are new to electronics, this chapter will give you the extra boost you need to understand the components used in the projects in this book.

If you have experience with electronics either at the hobbyist or enthusiast level or have experience or formal training in electronics, you may want to skim this chapter or read the sections with topics that you may want a refresher.



### 第 6 章 – 项目：你好，世界！MicroPython 风格

本章开始了一系列三个项目章节，这些章节使用离散组件来构建小型物联网项目，从使用 LED 和实时时钟 (RTC) 模块的一个非常简单的示例开始。

本章首先概述了项目，然后列出了所需的组件以及如何组装硬件。一旦解释了硬件，你将看到如何连接一切并开始编写代码。每个章节都将结束于如何执行项目，以及一些运行示例和改进项目的建议。

本章还讨论了一些最佳实践和其他实际建议，用于开发项目。这些适用于本章中的所有项目，以及你未来可能想到的任何项目。

### 第 7 章 – 项目：行人横道

本章的项目是一个模拟。更具体地说，你将实现交通灯和行人过街按钮。行人过街按钮是行人可以使用它来触发交通信号灯改变并停止交通，以便他们过马路的按钮。这个项目代表了使用多个 LED 以及编写更复杂的 MicroPython 代码的更复杂示例。

### 第 8 章 – 项目：土壤湿度监测器

本章的项目更具挑战性，因为它使用了更复杂的硬件和代码来探索将数据记录与数据可视化相结合。你将使用专为 Pico 设计的 OLED，通过第三方主机板使用。你还将看到如何使用一个产生模拟数据的模拟传感器，然后我们将不得不对其进行解释。事实上，我们将依靠 Pico 的模数转换 (ADC) 功能将电压读数转换为我们可以使用的值。最后，我们将重用第 6 章中的 RTC 模块。

### 第 9 章 – 介绍 Grove

本章介绍了一个更好的替代使用面包板和跳线的方法。有一些组件系统旨在通过提供模块化布线系统来统一布线，以连接模块。其中一个已经存在一段时间并且可用于与 Pico 一起使用的组件系统称为 Grove。

Grove 组件系统有一系列丰富的模块，我们可以通过使用极化连接器（你不能错误地插入它们）将硬件连接起来来构建我们的项目。Grove 扩展了构建更复杂项目的可能性，让你可以专注于项目的代码。

本章为你准备在下一组项目中使用 Grove 组件系统。

### 第 10 章 – 项目：声音激活的灯光

本章介绍了使用 Grove 组件系统的第二组三个项目。你将学习如何构建一个简单的项目，演示如何使用声音传感器和红绿蓝 (RGB) LED 根据检测到的声音显示各种颜色。想法是 LED 将在检测到声音时点亮，颜色将根据声音的响度而不同。因此，你将创建一个声音检测器。

### 第 11 章 – 项目：Simon 游戏

本章的项目旨在演示如何使用模拟、数字和 I2C 设备在同一 Grove 主机适配器上构建 Simon 游戏。它的工作方式与原始游戏非常相似，但有一个用于显示消息的 LCD。我们将使用 Grove Buzzer 进行声音和两个 Grove 双按钮模块。对于灯光，我们将使用一个 Grove RGB LED 模块。

### 第 12 章 – 示例：监控你的环境

本章的项目旨在演示如何使用模拟、数字和多个 I2C 设备在同一 Grove 主机适配器上构建室内环境监控器。它使用几个传感器来采样空气中的气体和灰尘，以及采样温度和气压。正如你将看到的，这不仅是本书中最具挑战性的项目之一，不仅因为使用的模块数量，还因为代码的复杂性。

### 第 13 章 – 介绍物联网云服务

在前面的章节中，你已经看到了许多项目，从非常基础的到高级的难度。然而，这些项目不需要连接到互联网，也没有提到使用云服务。虽然完整的物联网云服务教程需要几章，但你将看到云的概述以及它是如何用于物联网解决方案的。本章还简要介绍了流行的物联网云系统，以及使用我们之前的一些项目进行的一个简短示例，以给你一个可能的感受以及如何修改项目以使用互联网。

### 第 14 章 – 使用 ThingSpeak

本章介绍了 MathWorks 提供的一个流行的、易于使用的基于云的物联网数据托管服务，名为 ThingSpeak ([`www.thingspeak.com`](http://www.thingspeak.com))。你将了解 ThingSpeak 如何让你对数据进行更深入的了解。本章从对 ThingSpeak 的简要介绍以及如何开始使用它进行物联网项目开始，并以如何将本书中的一些项目扩展以使用 ThingSpeak 的示例结束。

## 购买硬件的提示

本书的硬件列表包含了许多常见组件，如温度传感器、面包板、跳线和电阻。这些物品中的大多数都可以在为电子爱好者提供供应品的电子产品商店中找到。

附录列出了项目章节中使用的组件。附录包括每个组件的名称以及至少一个链接到在线供应商，该供应商提供该组件。此外，我还包括章节所需的数量和估计成本。如果你将所有所需的组件加起来并计算估计成本，对于一些读者来说，总成本可能是一笔相当大的投资。

## 下载代码

本书中展示的示例代码可在 Apress 网站，[`www.apress.com`](http://www.apress.com) 上找到。可以在书籍信息页面的源代码/下载选项卡下找到链接。此选项卡位于页面相关标题部分的下方。

## 报告勘误

如果你在这本书中找到错误，请通过在书籍页面的勘误选项卡上报告它，该页面位于 [`www.apress.com`](http://www.apress.com)。你可以在同一地方找到任何之前确认的勘误。

致谢

我要感谢 Apress 的许多有才华和充满活力的专业人士。我感谢我的管理编辑 Aaron Black、协调编辑 Jessica Vakili 和开发编辑 Mark Powers 的理解与耐心。他们每个人都对项目的成功至关重要。我感谢他们的鼓励和指导，以及处理我许多问题的耐心。我还想感谢 Apress 的出版专业团队，他们使我看起来在印刷品中如此出色。非常感谢大家！

我特别想感谢技术审稿人的耐心和细致的关注。最重要的是，我要感谢我的妻子 Annette，在我花费许多小时盯着笔记本电脑上的空白页面或在家中的餐桌、门廊上的植物或奇怪的地方进行物联网实验时，她的无尽耐心和理解。

关于作者 关于技术审稿人



