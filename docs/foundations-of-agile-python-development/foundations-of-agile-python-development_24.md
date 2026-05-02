# 文档大纲



*   敏捷 Python 开发基础
*   内容速览
*   目录
*   关于作者
*   关于技术审校
*   致谢
*   引言
    *   本书读者对象
    *   书中究竟有什么？
        *   第 1 章：什么是敏捷开发？
        *   第 2 章：IDE：超越命令行
        *   第 3 章：版本控制：管理你的代码
        *   第 4 章：Setuptools：驾驭你的代码
        *   第 5 章：每次签入的构建
        *   第 6 章：测试：马与车
        *   第 7 章：测试驱动开发与替身
        *   第 8 章：人人都需要反馈
        *   第 9 章：数据库
        *   第 10 章：Web 测试
        *   第 11 章：功能测试
    *   联系我
*   什么是敏捷开发？
    *   为什么需要更多方法论？
    *   一点历史
    *   规划与敏捷开发
    *   什么是敏捷方法？
        *   结对编程
        *   用户故事
        *   系统隐喻
        *   现场客户
        *   单元测试
        *   测试驱动开发
        *   重构
        *   简单设计
        *   集体代码所有权
        *   短迭代
        *   持续反思
        *   持续集成
        *   文档
    *   总结
*   IDE：超越命令行
    *   安装 Eclipse
    *   安装插件
    *   安装和配置 Pydev
    *   你的第一个项目
    *   深入探究
    *   付费获取更多功能
    *   总结
*   版本控制：管理你的代码
    *   版本控制的门类
    *   Subversion 能为你做什么
    *   开始使用 Subversion
    *   使用 Subversion 管理代码
        *   查看文件
        *   添加文件
        *   复制和移动文件
        *   删除文件
        *   撤销更改
        *   修改文件
    *   更新你的工作副本
    *   冲突的更改
    *   在 Eclipse 中使用 Subversion
        *   共享你的 Subversion 项目
        *   从 Subversion 导入
    *   在 Eclipse 中使用 Subversion 管理代码
        *   团队资源库视图
        *   添加文件
        *   提交更改
        *   编辑文件
        *   撤销更改
        *   解决冲突
        *   删除文件
        *   移动文件
        *   重命名文件
        *   复制文件
        *   撤销移动、重命名和复制
    *   总结
*   Setuptools：驾驭你的代码
    *   项目：一个简单的 RSS 阅读器
    *   Python 模块
    *   旧方法
    *   新方法：使用 Eggs
    *   关于构建多个版本的说明
    *   安装 Setuptools
    *   Setuptools 入门
    *   构建项目
    *   安装可执行文件
    *   依赖关系
    *   全局思考，本地安装
        *   移除现有包：撤销你的辛勤工作
        *   从本地副本安装
    *   使用 setup.cfg 修复选项
    *   引导 Setuptools
    *   Subversion 中的版本控制：哪些不应纳入版本管理
        *   使用 Eclipse 的简便方法
    *   签入更改：不要丢失
    *   在开发模式下工作
    *   总结
*   每次签入的构建
    *   Buildbot 架构
    *   安装 Buildbot
    *   配置构建系统
    *   掌握 Buildbot
    *   配置 Buildbot 从机
    *   连接源代码控制
    *   使用源代码
    *   从 Subversion 到 Buildbot
    *   每个构建器一个 Python 环境
    *   最终，一个真正的构建成功
    *   安装构建产物
    *   支持 Python 2.4 构建
    *   确保本地依赖处理
    *   保持外观
    *   总结
*   测试：马与车
    *   单元测试
    *   不进行单元测试的问题
    *   悲观主义
    *   测试驱动开发
    *   了解你的单元测试
    *   unittest 和 Nose
    *   一个简单的 RSS 阅读器
    *   第一个测试
    *   使用 Nose 查找测试
    *   跳过慢速测试
    *   将测试集成到环境中
        *   每次更改后运行测试
        *   在开发中运行完整的测试套件
        *   带有单元测试的 Buildbot
    *   总结
*   测试驱动开发与替身
    *   超越验收测试
    *   重命名
    *   覆盖现有方法：猴子补丁
        *   猴子补丁与导入
        *   更改生效
    *   使用数据文件
    *   隔离
    *   自行实现
    *   Python 的怪癖
    *   模拟库
    *   聚合两个 Feed
    *   一个简单的 pMock 示例
    *   使用 pMock 实现
        *   测试：定义 combine_feeds
        *   测试：定义 add_single_feed
        *   重构：提取 AggregateFeed
        *   重构：移动 add_single_feed
        *   测试：定义 create_entry
        *   测试：确保 AggregateFeed 创建 FeedEntry 工厂
        *   测试：定义 add
        *   测试：AggregateFeed.entries 始终初始化为一个集合
        *   测试：定义 FeedEntry.from_parsed_feed
        *   测试：定义 feed_entry_listing
        *   测试：定义 feeds_from_urls
        *   测试：AggregateFeed 初始化 FeedParser 工厂
        *   测试：定义 from_urls
        *   重构：重新实现 from_urls
        *   重构：精简一些测试
        *   测试：格式化 Feed 条目列表
        *   测试：定义 print_entry_listings
        *   测试：FeedWriter 初始化 stdout 属性
        *   测试：空的 AggregateFeed 不产生输出
        *   测试：定义 is_empty
        *   测试：定义 new_main
        *   测试：应用程序初始化依赖项
        *   重构：让 new_main 成为新的 main
    *   一个简单的 PyMock 示例
        *   猴子补丁
        *   用不同的方式表达相同的事情
    *   使用 PyMock 实现
        *   测试：from_urls 和模拟外部模块
        *   测试：定义 add_single_feed
        *   重构：将方法移动到新对象
        *   重构：移动 add_single_feed
        *   重构：移动 from_urls()
        *   测试：create_entry()和模拟类构造函数
        *   测试：定义 add 和 AggregateFeed.__init__
        *   测试：定义 FeedEntry.__init__
        *   测试：定义 listing
        *   测试：entry_listings 应该排序
        *   测试：定义 print_entry_listings
        *   测试：print_entry_listings 对空 Feed 应无操作
        *   测试：is_empty 和未经证实的测试
        *   测试：new_main，将所有部分连接起来
        *   测试：RSReader 初始化
        *   收尾：激活新功能
    *   其他 pMock 和 PyMock 特性
        *   使用 pMock 抛出异常
        *   使用 PyMock 抛出异常
        *   使用 pMock 的播放计数
        *   使用 PyMock 的播放计数
        *   使用 PyMock 模拟属性设置器
        *   使用 PyMock 模拟生成器
        *   将 PyMock 与 unittest 一起使用
    *   总结
*   人人都需要反馈
    *   衡量软件质量
    *   度量
    *   定量度量：窗子里的小狗多少钱？
    *   代码覆盖率
    *   复杂度度量
    *   速度：我们什么时候完成？
    *   定性度量：这是一只西施犬！
    *   编码规范
    *   欢迎回到 Python
    *   永远不要试图用技术方案解决社会问题
    *   代码审查
    *   重命名
    *   沟通
    *   技术反馈：坏程序员，没有饼干
    *   键盘前的强制
    *   当代码被提交时
    *   Buildbot 和覆盖率
    *   总结
*   数据库
    *   一种新的信仰
    *   模糊边界
    *   隐藏数据访问
    *   对象关系映射器
        *   活动记录模式
        *   数据映射器模式
        *   工作单元模式
    *   Python ORM
        *   SQLObject
            *   连接到数据库
            *   创建行
            *   将模式放在它该在的地方
            *   属性默认值
            *   选择对象
            *   更新字段
            *   删除行
            *   一对多关系
            *   外键
            *   多表连接
            *   多对多关系
            *   连接学生和课程
            *   多重关系
        *   SQLAlchemy
            *   查询
            *   选择结果
            *   使用 SQL 查询进行过滤
            *   关键字查询
            *   链式调用
            *   一对多关系
            *   多对多关系
            *   查询关系
            *   删除
            *   深入使用 SQLAlchemy
    *   构建数据库
    *   测试
    *   重构
    *   迁移
        *   指令
        *   编号迁移并回放
        *   迁移机制的存放位置
        *   DBMigrate：一个迁移机制
            *   使用 DBMigrate
            *   从头开始
            *   创建迁移
            *   手动迁移数据库
            *   在单元测试中运行 DBMigrate
            *   从程序中运行 DBMigrate
    *   总结
*   Web 测试
    *   非常简单的入门
        *   HTML
        *   CSS
        *   XML
        *   URI 和 URL
        *   HTTP
        *   JavaScript
    *   Web 服务器和 Web 应用程序
        *   WSGI
        *   使用 write 回调
    *   WSGI 中间件
    *   测试 Web 应用程序
        *   图形和图像
        *   标记
        *   测试 JavaScript
    *   使用 JsUnit
        *   运行测试
        *   工作原理
        *   未定义的行家
        *   增加一点真实感
        *   操作 DOM
        *   聚合测试
        *   通过 URL 运行测试
    *   总结
*   功能测试
    *   运行验收测试
    *   PyFit
        *   编写需求
        *   一个简单的 PyFit 示例
        *   为验收测试安家
        *   你的第一个 FIT
            *   Fixture
            *   运行 PyFit
            *   让它更简单
    *   将 FIT 集成到 Buildbot
        *   准备从机
        *   运行新的构建器，运行！
        *   使报告可用
            *   打包报告
            *   检索报告
            *   发布报告
        *   获取定期构建
        *   还剩下什么？
    *   总结
*   索引
