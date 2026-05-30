# 使用 `user_or_chatbot` 值来选择要显示的图像、笔和画刷的颜色。设置对话气泡的边距。设置对话气泡尾巴的点。

```python
if user_or_chatbot == "chatbot":
    image.load("images/bot.png")
    image_rect = QRect(QPoint(option.rect.left() + self.image_offset, option.rect.center().y() - 12), QSize(24, 24))
    color = QColor("#83E56C")
    bubble_margins = QMargins(self.side_offset, self.top_offset, self.side_offset, self.top_offset)
    tail_points = QPolygon([QPoint(option.rect.x() + self.tail_offset_x, option.rect.center().y()),
                            QPoint(option.rect.x() + self.side_offset, option.rect.center().y() - 5),
                            QPoint(option.rect.x() + self.side_offset, option.rect.center().y() + 5)])
elif user_or_chatbot == "user":
    image.load("images/user.png")
    image_rect = QRect(QPoint(option.rect.right() - self.image_offset - 24, option.rect.center().y() - 12), QSize(24, 24))
    color = QColor("#38E0F9")
    bubble_margins = QMargins(self.side_offset, self.top_offset, self.side_offset, self.top_offset)
    tail_points = QPolygon([QPoint(option.rect.right() - self.tail_offset_x, option.rect.center().y()),
                            QPoint(option.rect.right() - self.side_offset, option.rect.center().y() - 5),
                            QPoint(option.rect.right() - self.side_offset, option.rect.center().y() + 5)])
```