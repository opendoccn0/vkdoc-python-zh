# 从需求文件安装包
pip install -r requirements.txt
```

当我们使用 pip 安装包时，它会通过一个称为依赖项解析的过程。以下是它是如何工作的：

1.  Pip 读取包的元数据以确定其依赖项。

2.  然后检查这些依赖项是否已经安装。

3.  如果没有，它尝试找到与这些依赖项兼容的版本，以及与我们要安装的包兼容。

4.  此过程递归地对所有依赖项及其子依赖项进行。

5.  一旦 pip 确定了一组满足所有要求的包，它就会继续安装。

此过程有时可能导致冲突，尤其是在具有许多依赖项的复杂项目中。这就是`pip check`命令派上用场的地方：

```
pip check
```

此命令验证所有已安装的包是否具有兼容的依赖项。如果有任何问题，它将报告这些问题，帮助我们识别和解决冲突。

作为默认包管理器，`pip`非常受欢迎。然而，它缺少像自动生成锁定文件这样的功能。

如果我们需要手动将当前安装的包复制到另一个环境，我们可以使用 pip freeze 生成一个冻结的 requirements.txt 文件。`pip freeze`给我们提供了当前环境中安装的精确版本的需求。我们可以使用`pip freeze > requirements.txt`将其写入文件以生成带版本的需求，例如：

```
pip install flask
pip install django
pip freeze > requirements.txt
pip check # 未发现损坏的需求。
```

生成的需求文件将包含如下所示的精确版本指定符：

```
asgiref==3.8.1
blinker==1.8.2
click==8.1.7
colorama==0.4.6
Django==5.1.2
Flask==3.0.3
itsdangerous==2.2.0
Jinja2==3.1.4
MarkupSafe==3.0.2
sqlparse==0.5.1
tzdata==2024.2
Werkzeug==3.1.1
```

我们可以使用此需求文件在新的环境中安装完全相同的依赖项。这种方法通常用于较小的项目，以创建确定性构建。



### **pip-tools**

pip-tools 是一组命令行工具，它扩展了 pip 的功能，主要专注于生成和管理需求文件。它特别适用于创建确定性的构建。

*pip-tools 的关键命令*：

1.  *pip-compile*：`pip-compile` 命令允许您从在 `pyproject.toml`、`setup.cfg`、`setup.py` 或 `requirements.in` 中指定的依赖项编译 `requirements.txt` 文件。

2.  *pip-sync*：确保虚拟环境与 `requirements.txt` 中指定的内容完全匹配。此命令安装编译的需求文件中指定的必要软件包。

以下是使用 pip-tools 的方法：

```
