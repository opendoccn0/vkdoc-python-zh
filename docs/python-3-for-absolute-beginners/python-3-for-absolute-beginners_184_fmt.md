# 检查脚本是否声明了 Unicode 编码。

```
if line_no == 1 and line != "# -*- coding: UTF8 -*-\n": print("Warning: no text encoding declaration")
```