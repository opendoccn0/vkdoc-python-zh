# NotQuitePad

```python
self.ClientSize = System.Drawing.Size(284, 264)
self.Controls.Add(self._txtUserText)
self.Name = 'NotQuitePad'
self.Text = 'NotQuitePad'
self.ResumeLayout(False)
self.PerformLayout()
```

## 第 5 章 ■ 与 CLR 混合与交融

**95**

```python
@accepts(Self(), System.Object, System.EventArgs)
@returns(None)
def _NotQuitePad_Load(self, sender, e):
    pass
```

我们知道重复代码会助长代码腐烂（相信我，代码确实会腐烂），而且我们还知道 `interface` 类中的代码需要执行至少一次，但很可能执行 `n` 次：一次是在应用程序加载时，以便文本框位于原点并调整大小以适应窗口，然后是在窗体被最大化、最小化以及在屏幕上一般性地移动时，执行未知的次数。处理这种情况的最佳方法不是到处复制和粘贴代码，而是将调用 `interface` 类的责任交给一个中间方法，以便将更改限制在一个区域内。这个想法听起来可能有点令人困惑，但我认为一旦你看到它的应用，就会更清楚为什么我们应该始终追求这种设计。

我们将把应用程序修改为清单 5-10。

### 清单 5-10. 为最小化未来维护而修订的 `NotQuitePad.py`

```python
import System
from System.Windows.Forms import *
from System.ComponentModel import *
from System.Drawing import *
from clr import *
from Interface import *

class NotQuitePad: # 命名空间
class NotQuitePad(System.Windows.Forms.Form):
    """type(_txtUserText) == System.Windows.Forms.TextBox"""
    __slots__ = ['_txtUserText']

    def __init__(self):
        self.InitializeComponent()

    @accepts(Self(), bool)
    @returns(None)
    def Dispose(self, disposing):
        super(type(self), self).Dispose(disposing)
```

**96**

## 第 5 章 ■ 与 CLR 混合与交融

```python
@returns(None)
def InitializeComponent(self):
    self._txtUserText = System.Windows.Forms.TextBox()
    self.SuspendLayout()
    #
```