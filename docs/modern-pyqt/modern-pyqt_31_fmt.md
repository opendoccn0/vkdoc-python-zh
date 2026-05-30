# 移除边距，获取字体的矩形，然后重新添加边距

```python
rect = option.rect.marginsRemoved(text_margins)

rect = font_size.boundingRect(rect, Qt.TextWordWrap, text)

rect = rect.marginsAdded(text_margins)

return rect.size()
```

## class Chatbot(QWidget):

```python
def __init__(self):

    super().__init__()

    self.initializeUI()
```

### def initializeUI(self):

初始化窗口及其内容。

```python
self.setMinimumSize(450, 600)

self.setWindowTitle("8.1 - PyQt 聊天机器人")

self.setWindowFlag(Qt.Window)

self.chat_started = False

self.setupWindow()

self.show()
```

### def setupWindow(self):

设置主窗口的控件和模型/视图实例。

```python
self.chat_button = QPushButton(QIcon("images/chat.png"), "开始聊天")

self.chat_button.setLayoutDirection(Qt.RightToLeft)

self.chat_button.pressed.connect(self.chatButtonPressed)
```