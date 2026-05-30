# 在侧面板中创建用于图像处理的各种控件

`contrast_label = QLabel("对比度 [范围: 0.0:4.0]")`

`self.contrast_spinbox = QDoubleSpinBox()`

`self.contrast_spinbox.setMinimumWidth(100)`

`self.contrast_spinbox.setRange(0.0, 4.0)`

`self.contrast_spinbox.setValue(1.0)`

`self.contrast_spinbox.setSingleStep(.10)`

`self.contrast_spinbox.valueChanged.connect(self.adjustContrast)`

`brightness_label = QLabel("亮度 [范围: -127:127]")`

`self.brightness_spinbox = QSpinBox()`

`self.brightness_spinbox.setMinimumWidth(100)`

`self.brightness_spinbox.setRange(-127, 127)`

`self.brightness_spinbox.setValue(0)`

`self.brightness_spinbox.setSingleStep(1)`

`self.brightness_spinbox.valueChanged.connect(self.adjustBrightness)`

`smoothing_label = QLabel("图像平滑滤波器")`

`self.filter_2D_cb = QCheckBox("2D 卷积")`

`self.filter_2D_cb.stateChanged.connect(self.imageSmoothingFilter)`

`edges_label = QLabel("检测边缘")`

`self.canny_cb = QCheckBox("Canny 边缘检测器")`

`self.canny_cb.stateChanged.connect(self.edgeDetection)`

`self.apply_process_button = QPushButton("应用处理")`

`self.apply_process_button.setEnabled(False)`

`self.apply_process_button.clicked.connect(self.applyImageProcessing)`

`reset_button = QPushButton("重置图像设置")`

`reset_button.clicked.connect(self.resetImageAndSettings)`