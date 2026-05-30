# 导入必要的模块

```python
import sys, os, cv2
import numpy as np
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QLabel, QPushButton, QCheckBox, QSpinBox, QDoubleSpinBox, QFrame, QFileDialog, QMessageBox, QHBoxLayout, QVBoxLayout, QAction)
from PyQt5.QtGui import QPixmap, QImage
from PyQt5.QtCore import Qt
```

```python
style_sheet = """
QLabel#ImageLabel{
    color: darkgrey;
    border: 2px solid #000000;
    qproperty-alignment: AlignCenter
}"""
```

```python
class ImageProcessingGUI(QMainWindow):
    def __init__(self):
        super().__init__()
        self.initializeUI()

    def initializeUI(self):
        """初始化窗口并将其内容显示到屏幕上。"""
        self.setMinimumSize(900, 600)
        self.setWindowTitle('5.1 - 图像处理图形界面')
        self.contrast_adjusted = False
        self.brightness_adjusted = False
        self.image_smoothing_checked = False
        self.edge_detection_checked = False
        self.setupWindow()
        self.setupMenu()
        self.show()

    def setupWindow(self):
        """在主窗口中设置控件。"""
        self.image_label = QLabel()
        self.image_label.setObjectName("ImageLabel")
```