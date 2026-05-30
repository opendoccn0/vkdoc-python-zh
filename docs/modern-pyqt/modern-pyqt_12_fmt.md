# 创建文件菜单并添加动作

`file_menu = menu_bar.addMenu('文件')`

`file_menu.addAction(open_act)`

`file_menu.addAction(save_act)`

`def adjustContrast(self):`

```python
"""调整图像对比度对应的槽函数。"""

if self.image_label.pixmap() != None:

    self.contrast_adjusted = True
```

`def adjustBrightness(self):`

```python
"""调整图像亮度对应的槽函数。"""

if self.image_label.pixmap() != None:

    self.brightness_adjusted = True
```

`def imageSmoothingFilter(self, state):`

```python
"""应用 2D 卷积平滑图像对应的槽函数。"""

if state == Qt.Checked and self.image_label.pixmap() != None:

    self.image_smoothing_checked = True

elif state != Qt.Checked and self.image_label.pixmap() != None:

    self.image_smoothing_checked = False
```

`def edgeDetection(self, state):`

```python
"""应用边缘检测对应的槽函数。"""

if state == Qt.Checked and self.image_label.pixmap() != None:

    self.edge_detection_checked = True

elif state != Qt.Checked and self.image_label.pixmap() != None:

    self.edge_detection_checked = False
```

`def applyImageProcessing(self):`

```python
"""对于与图像处理技术相关的布尔变量，如果为 True，则将相应处理应用于图像，并在 QLabel（image_label）中显示更改。"""

if self.contrast_adjusted == True or self.brightness_adjusted == True :

    contrast = self.contrast_spinbox.value()

    brightness = self.brightness_spinbox.value()

    self.cv_image = cv2.convertScaleAbs(self.cv_image, self.processed_cv_image, contrast, brightness)

if self.image_smoothing_checked == True:

    kernel = np.ones((5, 5), np.float32) / 25

    self.cv_image = cv2.filter2D(self.cv_image, -1, kernel)

if self.edge_detection_checked == True:

    self.cv_image = cv2.Canny(self.cv_image, 100, 200)

self.convertCVToQImage(self.cv_image)

self.image_label.repaint() # 在标签上重新绘制更新后的图像
```

`def resetImageAndSettings(self):`

```python
"""重置显示的图像和用于图像处理的控件。"""

answer = QMessageBox.information(self, "重置图像",

    "您确定要重置图像设置吗？", QMessageBox.Yes | QMessageBox.No, QMessageBox.No)

if answer == QMessageBox.No:

    pass

elif answer == QMessageBox.Yes and self.image_label.pixmap() != None:

    self.resetWidgetValues()

    self.cv_image = self.copy_cv_image

    self.convertCVToQImage(self.copy_cv_image)
```

`def resetWidgetValues(self):`

```python
"""将旋转框和复选框的值重置为初始值。"""

self.contrast_spinbox.setValue(1.0)

self.brightness_spinbox.setValue(0)

self.filter_2D_cb.setChecked(False)

self.canny_cb.setChecked(False)
```

`def openImageFile(self):`

```python
"""打开一个图像文件并在标签控件中显示其内容。"""

image_file, _ = QFileDialog.getOpenFileName(self, "打开图像",

    os.getenv('HOME'), "图像 (*.png *.jpeg *.jpg *.bmp)")

if image_file:

    self.resetWidgetValues() # 重置控件的状态

    self.apply_process_button.setEnabled(True)

    self.cv_image = cv2.imread(image_file) # 原始图像

    self.copy_cv_image = self.cv_image # 原始图像的副本
```