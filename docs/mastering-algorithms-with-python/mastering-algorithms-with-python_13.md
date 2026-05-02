# 附录 B：环境设置与包安装

虽然大部分代码片段是使用 Python 内置函数从头编写的，但也使用了其他一些社区包，例如 `numpy` 和 `OpenCV`。要安装这些包，一种可能的方法是创建一个虚拟环境，激活它，然后使用 `pip` 安装它们。以下是详细步骤。

![记事本窗口显示 requirements.txt 文件的截图。该文件列出了具有特定版本的 Python 包依赖项：numpy 1.20.1、scipy 1.6.2、pillow 9.5.0、matplotlib 3.3.4、opencv-python 4.9.0.80 和 ipython 7.22.0。记事本的菜单栏在顶部可见。](img/653035_1_En_BookBackmatter_Fig2_HTML.jpg)

图 B-1

本书中使用的其他社区包及其版本

1.  从 [`https://www.python.org/downloads/`](https://www.python.org/downloads/) 下载并安装最新版本的 Python。

2.  打开终端，通过输入 `python -m venv algo-env` 创建一个名为 `algo-env` 的虚拟环境。

3.  在 Windows 上输入 `algo-env\Scripts\activate`，或在 Unix 或 MacOS 上输入 `source algo-env/bin/activate` 来激活 `algo-env`。

4.  使用记事本等工具创建一个 `requirements.txt` 文件，该文件记录了将要安装的包的名称和版本。图 B-1 显示了本书中使用的包。请注意，这些包不是最新版本。要安装最新版本，只需删除版本号（以及双等号），只保留包名即可。

1.  要安装这些包，请输入 `pip install –r requirements.txt`。

2.  要停用虚拟环境，请在终端中输入 `deactivate`。

