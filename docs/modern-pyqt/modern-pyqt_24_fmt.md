# 发出信号以指示模型中项目的布局已更改

`self.layoutChanged.emit()`

```python
class DrawSpeechBubbleDelegate(QStyledItemDelegate):

    def __init__(self):

        super().__init__()

        self.image_offset = 5 # 图像的水平偏移量
```