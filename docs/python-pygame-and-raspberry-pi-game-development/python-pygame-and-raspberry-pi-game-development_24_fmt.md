# 24. 结论

到现在为止，您应该对 Python 语言以及 PyGame 库有了很好的理解。通过本书中包含的游戏，您应该对制作视频游戏需要哪些要素有了很好的理解。事实上，有了一个好主意，您应该拥有足够的知识来独立制作一个游戏！在本书中，我们涵盖了玩家输入、显示图形、播放声音、在屏幕上移动角色，以及通过读写 GPIO 引脚实现的替代输入和输出形式。

除了游戏之外，我们还学习了面向对象编程和一些相关的设计模式，例如有限状态机 (FSM) 和模型-视图-控制器 (MVC)。这些将帮助您构建自己的游戏，如果您想更进一步，甚至可能开启游戏行业的职业生涯。

希望到了这个阶段，您已经对 Python 语言本身和 PyGame 有了很好的理解。通过本书中包含的三个游戏（打砖块、贪吃蛇和太空入侵者），您已经了解了制作视频游戏需要哪些要素。有了这里的一切，您应该足以创建自己的游戏了。所需要的只是一个绝妙的主意！

接下来做什么？既然您已经对编程上了瘾（请原谅这个双关语），那么天空才是极限。也许您想学习 C++ 并制作一些 3D 游戏。

如果您想了解更多关于 Python 的信息，可以访问 [`https://docs.python.org/`](https://docs.python.org/)。PyGame 在 [`www.pygame.org/wiki/index`](http://www.pygame.org/wiki/index) 也有完整的文档。

即使您不决定将编程作为全职工作，将制作游戏作为业余爱好也仍然非常有趣。

考虑参加像 Ludum Dare ( [`https://ldjam.com`](https://ldjam.com) ) 或 [`https://itch.io/jams`](https://itch.io/jams) 上列出的其他游戏开发大赛。在短时间内（通常是一个周末）专注于一个游戏是非常有趣的。您甚至可以邀请朋友来帮助您制作。谁知道呢，您甚至可能创造出下一个“Nuclear Throne”、“Super Meat Boy”或“Stardew Valley”。

我希望您喜欢这本书，无论您选择做什么，我都希望您能乐在其中。

祝编码愉快！

## 索引

### A

抽象 聚合 算法 外星人集群类 外星人类型 `BulletController` 类 当前射击者 `flipframe()` 方法 `framecount` `getarea()` 方法 PyGame 库 `render` 方法 `reset` 方法 `SwarmController` 类 `view` 类 美国信息交换标准代码 (ASCII) `And` 语句 抗锯齿 `append()` 方法 算术运算符 人工智能 (AI) 音频 播放声音 播放/暂停音乐 `playsong.py` 输出 `pygame.mixer.fadeout()` `pygame.mixer.unpause()` `Sound.set_volume()` `pygame.mixer.get_busy()` `pygame.mixer.init()` `pygame.mixer.quit()`

### B

球 `update()` 方法 `BatImage/BatSprite` 位图字体类 ASCII 字符 `centre()` 方法 `ord()` 函数 精灵表 `toIndex()` 方法 `blit()` 方法 方块 布尔逻辑 面包板 分线板 砖块 子弹类 子弹控制器 子弹视图 `countdown` 变量 `killList` `update()` 方法

### C

计算器 算术运算 常量 变量 阴极射线管 (CRT) `changeState()` 方法 `chmod` 命令 电路 创建，树莓派 分线板 完整电路 跳线 LED 电源和地 轻触开关 测试 类 `collidelist()` 方法 `CollisionController` 类 碰撞检测，贪吃蛇游戏 `headHitBody` 函数 `headHitWall` 函数 `loseLife` 函数 `positionBerry` 函数 命令/关键字 编译器 组合 计算机程序 构造函数 容器元素 常规电流

### D

数据类型 决策制定 布尔值 分支 流程图 `if` 语句 反序列化 字典 添加新项 迭代 删除条目 `drawBox()` 方法 `drawData()` 函数 `drawGameOver()` 函数 `draw()` 方法 `draw.rect()` 方法 `drawSnake()` 函数 `drawWalls()` 函数 鸭子类型

### E

封装 相等性测试 碰撞检测 `IF` 条件 `None` 关键字 玩家的 x 和 y 坐标 范围运算符 字符串程序 转义字符/控制序列

### F

文件输入与输出 反序列化 JSON 定义 反序列化 序列化 从磁盘读取程序 SEH 序列化 将文本写入文件 有限状态机 (FSM) AI 游戏状态管理器 `enter()` 方法 `exit()` 方法 退出 状态 转换 规则 `update()` 方法 菜单系统 问答游戏 `for` 循环 函数

### G

游戏设计文档 (GDD) 游戏测试 功能规格说明 Google Drive MVC 程序设计 原型 游戏项目：砖块、球和球拍 碰撞 球拍初始化 `collidelist()` 方法 绘制球拍 框架 游戏中使用的图像 移动球 移动球拍 事件 鼠标移动事件 `QUIT` 事件 步骤 游戏屏幕 墙壁 游戏项目：记忆 算法 布置面包板 `ButtonLEDCollection` 类 GPIO 项目 面包板布局 列出 `buttonled.py` 主程序 测试电路 游戏状态 通用输入/输出 (GPIO) 引脚 接地引脚 Python 可访问的 Raspberry Pi 3.3V 引脚 `get_pressed()` 方法 全局变量 GNU 图像处理程序 (GIMP) `gpiozero` 库 按钮输入 `ledOn` 变量 轻触开关 GPIO 引脚 LED Python 程序 LED 类 `off()` 函数 `on()` 函数 `sleep()` 函数

### H

`hash-bang` “Hello, World” 程序 可执行标志 `hash-bang` IDLE `hit()` 方法

### I

继承 `__init__()` 方法 集成开发与学习环境 (IDLE) 定义 新建文件 Raspberry Pi 徽标 接口隔离 `InterstitialState` 类 `InterstitialState` 游戏 入侵者 碰撞检测 类 `cleanUp()` 方法 `CollisionController` 类 `ExplosionController` `ExplosionModel` 类 `ExplosionModelList` `ExplosionView` 精灵表 入侵者框架 位图字体 类 构造函数 游戏状态 类 插屏 `MainMenuState` `onEnter()` `onExit()` `playGameState` Raspberry Pi `run()` 方法 `update()` 入侵者游戏 子弹类 类 文件 FSM `GameState` 游戏结束状态 `initialise()` 方法 `onEnter()` 方法 `PlayGameState` 运行游戏 玩家类 PNG 文件 `RaspberryPiGame` 类 WAV 文件 `iteritems()` 方法

### J

JavaScript 对象表示法 (JSON) 杜邦线

### K

关键字

### L

发光二极管 (LED) 液晶显示器 (LCD) 列表推导式 列表 容器 添加值 创建 医生候诊室程序 移除值 `loadImages()` 函数 `loadMapFile()` 函数 `loadQuestions()` 函数

### M

`makeNoise()` 菜单系统 模型-视图-控制器 (MVC) 类 恒定速度 控制器 设计模式 模型 模式 视图

### N

命名变量 嵌套 `Ifs` 语句 非玩家人工智能 `Not` 语句 `NullState` 类 数值类型

### O

面向对象编程 (OOP) 抽象 聚合 基类 子类 类 组合 构造函数 数据隐藏 依赖反转 封装 继承 类的实例，创建 `Ball` `update()` 方法 构造函数 接口 编程 接口隔离 多态 可复用 单一职责 `onEnter()` 方法 `onExit()` 方法 `OpenTheDoor()` 方法 `Or` 语句

### P

玩家类，入侵者 子弹 控制器 `canFire()` 方法 MVC 组件 `PlayerLivesView` `PlayerView` 位置 渲染方法 测试 游戏测试 多态 编程风格 函数式 命令式 面向对象 PyGame 定义 绘制图像 GIMP 显卡 导入模块 初始化 加载图像 主循环 程序代码 `pygame.display.update()` 方法 分辨率 屏幕/显示器 精灵表 `pygame.display.update()` 方法 `pygame.mixer.get_busy()` `pygame.mixer.init()` `pygame.mixer.quit()` Python 解释器

### Q


## 问答游戏
基础状态类、游戏电路、游戏运行器类、玩家输入、玩游戏、问题 JSON 文件、JSON 序列化/反序列化、`questions.py`、状态类（*参见* 状态类）、测试程序。

### R
`RadarView`、`random.shuffle()` 方法、`range()` 函数、`RaspberryPiGame` 类、`RemoveKeyFromInventory()` 方法、`remove()` 方法、电阻器、色环 LED、`RobotController` 模型的位置、玩家的位置、位置和速度、`update()` 方法、`RobotGenerator`、`RobotModel` getter 和 setter 方法、`__init__` 方法、`nextFrame()` 方法、机器人数据、机器人程序、控制器类、绘制顺序、`fill()` 方法、`from` 关键字、越狱、逃脱、`lastMillis`、PyGame、`RobotView`。

### S
序列化、简单直接媒体层库 (SDL)、蛇框架、浆果位置、`GameData`、游戏结束模式、`isPlaying` 变量、地图大小、PyGame、Python 模块、蛇游戏框架（*参见* 蛇框架）、函数、游戏，绘制、游戏地图、游戏结束画面、图像、玩家数据、蛇，绘制、墙壁，绘制、`split()` 函数、精灵表、状态类、`ChooseQuestion`、游戏状态、`HeaderTextScreen`、主文件、`ShowQuestion`、`ShowScore`、`StateOne` 转换、`StateQuit` 转换、`StateTwo` 转换、字符串格式化、结构化错误处理 (SEH)、`SwarmController` 类、开关、`Switch` 语句。

### T
终端窗口、井字棋、`chmod` 命令、“恭喜！”消息、错误消息、位置、程序布局、Python 数组、规则、运行游戏、哨兵、`while` 循环、`slotsFilled` 变量、`tictactoe.py`、变量、`tuple()` 函数、`tuple()` 关键字、元组、容器、更改元素、解构、描述、打印、移除元素。

### U
UI 辅助类、倒计时 FSM、`QuestionText` 类、文本、`updateGame()` 函数、蛇移动、触碰浆果、`updateGame()` 方法、`gamedata` 的 `tick` 模运算、蛇方向、`update()` 方法、用户自定义函数、参数值、砖块、代码、`drawBox()` 方法、全局变量、目标、“Hello world”作为助记符、返回元组、返回值、温度。

### V
变量赋值、电压。

### W, X, Y, Z
`While` 循环、条件、计数、哨兵。
