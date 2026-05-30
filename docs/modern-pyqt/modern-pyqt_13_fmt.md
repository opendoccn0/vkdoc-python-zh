# 为对比度和亮度处理创建目标图像

`self.processed_cv_image = np.zeros(self.cv_image.shape, self.cv_image.dtype)`

`self.convertCVToQImage(self.cv_image)` # 将 OpenCV 图像转换为 Qt 图像

else:

`QMessageBox.information(self, "错误", "未加载任何图像。", QMessageBox.Ok)`

def `saveImageFile(self)`:

"""将 `image_label` 的内容保存到文件。"""

`image_file, _ = QFileDialog.getSaveFileName(self, "保存图像", os.getenv('HOME'), "JPEG (*.jpeg);;JPG (*.jpg);;PNG (*.png);;位图 (*.bmp)")`

if `image_file` and `self.image_label.pixmap()` != None: