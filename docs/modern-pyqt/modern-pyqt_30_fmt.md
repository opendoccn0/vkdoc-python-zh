# 在对话气泡中绘制文本

`painter.setPen(QColor("#4A4C4B"))` # 为文本重置笔颜色

`text_margins = QMargins(self.text_side_offset, self.text_top_offset, self.text_side_offset, self.text_top_offset)`

`painter.drawText(option.rect.marginsRemoved(text_margins), Qt.AlignVCenter | Qt.TextWordWrap, text)`

`def sizeHint(self, option, index):`

"""重新实现以计算给定索引处显示项目的大小。使用 `option` 来计算样式信息，在本例中，是对话气泡的边距。"""

`text, user_or_chatbot = index.model().data(index, Qt.DisplayRole)`

`font_size = QApplication.fontMetrics()` # 计算文本的大小

`text_margins = QMargins(self.text_side_offset, self.text_top_offset, self.text_side_offset, self.text_top_offset)`