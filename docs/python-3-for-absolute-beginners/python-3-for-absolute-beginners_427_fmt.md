# 写入项目

```python
a_out = """多媒体系统信息 (%s)

""" % (__version__,)

headings = ['内核','CPU','内存','硬件','Modprobe',

'Sound_Modules','Sound_Devices','Asound']

a_list = [a_out]

for heading in headings:

    command = eval("self." + heading + "_func")
    a_ = """***** %s *****

%s

""" % (heading, commands.getoutput(command))

    a_list.append(a_)

a_out = ''.join(a_list)
```

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序