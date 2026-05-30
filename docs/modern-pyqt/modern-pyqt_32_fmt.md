# 创建用于跟踪新消息（数据）的模型、用于显示聊天记录的列表视图，以及用于绘制列表视图中项目的委托

`self.model = ChatLogModel()`

`self.chat_log_view = QListView()`

`self.chat_log_view.setModel(self.model)`

`message_delegate = DrawSpeechBubbleDelegate()`

`self.chat_log_view.setItemDelegate(message_delegate)`