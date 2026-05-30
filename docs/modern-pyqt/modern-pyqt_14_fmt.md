# 使用 OpenCV 的 `imwrite()` 函数保存文件

`cv2.imwrite(image_file, self.cv_image)`

else:

`QMessageBox.information(self, "错误", "无法保存图像。", QMessageBox.Ok)`

def `convertCVToQImage(self, image)`:

"""加载 cv 图像并将图像转换为 Qt QImage。在 image_label 中显示图像。"""

`cv_image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)`