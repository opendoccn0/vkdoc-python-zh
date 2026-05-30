# 检查脚本是否调用了正确版本的解释器。

```
if line_no == 0 and line != "#! /usr/bin/env python\n": print("Warning: wrong interpreter invoked")
```