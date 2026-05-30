# 取消注释以获取聊天机器人响应所需的时间

`#print(utils.get_response_time(self.chatbot))`

```python
def createChatbot(self):
    """创建聊天机器人并在单独的线程中训练它。"""
    self.chatbot = ChatBot("Chatbot", storage_adapter="chatterbot.storage.SQLStorageAdapter",
                           database_uri='sqlite:///database.sqlite3',
                           logic_adapters=[{"import_path": "chatterbot.logic.BestMatch",
                                            "statement_comparison_function": LevenshteinDistance}])
    self.chat_worker = ChatWorkerThread(self.chatbot)  # 创建工作线程
    self.chat_worker.training_finished.connect(self.trainingFinished)
```