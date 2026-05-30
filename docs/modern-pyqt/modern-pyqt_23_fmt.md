# 当聊天机器人训练完成时发出的信号

`training_finished = pyqtSignal()`

```python
def __init__(self, chatbot):
    super().__init__()
    self.chatbot = chatbot
```

```python
def run(self):
    """此函数处理聊天机器人的训练。训练完成后，会发出 training_finished 信号，允许用户开始聊天。"""
    self.trainer = ChatterBotCorpusTrainer(self.chatbot)
    self.trainer.train("chatterbot.corpus.english")
    self.training_finished.emit()
```

## ChatLogModel

```python
class ChatLogModel(QAbstractListModel):
    def __init__(self):
        super().__init__()
        self.chat_messages = []
```

```python
def rowCount(self, index):
    """继承 QAbstractListModel 时必须包含 rowCount()。对于此程序，我们只需要更新模型中的行数，该行数基于 chat_messages 的长度。"""
    return len(self.chat_messages)
```

```python
def data(self, index, role=Qt.DisplayRole):
    """继承 QAbstractListModel 时必须包含 data()。从列表中检索项目，并返回由 role 指定的数据，在本例中，该数据将显示为文本。"""
    if role == Qt.DisplayRole:
        return self.chat_messages[index.row()]
```

```python
def appendMessage(self, user_input, user_or_chatbot):
    """首先，将新消息追加到 chat_messages。这样做将更新模型中的行数和索引 (rowCount())，进而更新 data()。"""
    self.chat_messages.append([user_input, user_or_chatbot])
```