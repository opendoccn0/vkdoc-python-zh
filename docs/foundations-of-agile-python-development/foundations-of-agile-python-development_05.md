# 安装 rsreader 可执行文件

**entry_points = {**

**'console_scripts': [**

**'rsreader = rsreader.app:main'**

**]**

**},**

)

This entry_points stanza installs one executable. It will be named rsreader on UNIX systems. On Windows systems, it will be named rsreader.exe. Running this program will execute the function rsreader.app.main(). Note that the definition contains a colon between the package path and the function name.

The executable will be installed into the Python scripts directory ~/bin as configured in ~/.distutils.cfg. The location is reported in the output of python setup.py install: $ python setup.py install

running install

running bdist_egg

...

Copying RSReader-0.1-py2.5.egg to /Users/jeff/Library/Python/2.5/site-packages

9810ch04.qxd 5/19/08 3:59 PM Page 92

**92**

C H A P T E R 4 **■** S E T U P T O O L S : H A R N E S S I N G YO U R C O D E

RSReader 0.1 is already the active version in easy-install.pth

**Installing rsreader script to /Users/jeff/bin**

Installed /Users/jeff/Library/Python/2.5/site-packages/RSReader-0.1-py2.5.egg Processing dependencies for RSReader==0.1

Finished processing dependencies for RSReader==0.1

**Dependencies**

Setuptools manages dependencies. It locates appropriate versions of dependent packages, downloads them, and installs them. It searches and retrieves them from remote or local sources.

Dependencies are managed with the external_requirements attribute, which is a list of dependency expression strings. The simplest dependency expression is an unadorned package name. Setuptools then searches for the latest version of that package. The meaning of “latest” is determined using the rules described in the “Getting Started with Setuptools” section earlier in this chapter.

More complex dependency expressions have a package name on the left-hand side, a version on the right-hand side, and a comparison operator between them. The expression docutils >= 3.4 means, “Get package Docutils version 3.4 or later.” Reproducibility is the primary goal, so this project will demand specific versions.

from setuptools import setup, find_packages

setup(

