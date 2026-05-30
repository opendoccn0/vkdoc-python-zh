# 给用户的反馈。开始训练聊天机器人的线程

`self.model.appendMessage("[INFO] 聊天机器人正在学习。请稍候。", "chatbot")`

`self.chat_worker.start()`

## def trainingFinished(self):

一旦聊天机器人训练完成，向用户显示消息并开始聊天。

`self.model.appendMessage("[INFO] 聊天机器人已准备好与您聊天。", "chatbot")`

`self.model.appendMessage("欢迎使用聊天机器人。您与它交谈得越多，这个聊天机器人就越聪明。输入任何内容即可开始。", "chatbot")`

`self.user_input_line.setPlaceholderText("输入您的消息并按 'Enter' 键")`

`self.chat_started = True`

`self.chat_button.setDisabled(False)` # 启用 `chat_button`

## def endCurrentChat(self):

向用户显示一个 `QMessageBox`，询问他们是否要退出当前聊天。

```python
choice = QMessageBox.question(self, "结束聊天",
    "聊天记录将被删除。您确定要结束聊天吗？",
    QMessageBox.Yes | QMessageBox.No, QMessageBox.No)

if choice == QMessageBox.Yes:
```