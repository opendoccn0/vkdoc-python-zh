# 创建用于输入文本的 `QLineEdit` 控件

```python
self.user_input_line = QLineEdit()
self.user_input_line.setMinimumHeight(24)
self.user_input_line.setPlaceholderText("按 '开始聊天' 开始聊天...")
self.user_input_line.returnPressed.connect(self.enterUserMessage)

main_v_box = QVBoxLayout()
main_v_box.setContentsMargins(0, 2, 0, 10)
main_v_box.addWidget(self.chat_button, Qt.AlignRight)
main_v_box.setSpacing(10)
main_v_box.addWidget(self.chat_log_view)
main_v_box.addWidget(self.user_input_line)
self.setLayout(main_v_box)
```

## `chatButtonPressed(self)`

当用户开始聊天时，设置 `chat_button` 的外观和状态，并创建聊天机器人。用户也可以结束聊天。

```python
button = self.sender()
if button.text() == "开始聊天":
    self.chat_button.setText("结束聊天")
    self.chat_button.setIcon(QIcon("images/end.png"))
    self.chat_button.setStyleSheet("background: #EC7161") # 红色
    self.chat_button.setDisabled(True)
    self.createChatbot()
elif button.text() == "结束聊天":
    self.endCurrentChat()
```

## `enterUserMessage(self)`

从行编辑控件获取文本，并将消息追加到模型中。然后显示聊天机器人的响应。

```python
user_input = self.user_input_line.text()
if user_input != "" and self.chat_started == True:
    self.model.appendMessage(user_input, "user")
    self.displayChatbotResponse(user_input)
    self.user_input_line.clear() # 清除 `QLineEdit` 的文本
```

## `displayChatbotResponse(self, user_input)`

从聊天机器人获取响应，将回复转换为字符串，并将文本追加到模型中，然后将其添加到窗口。

```python
chatbot_reply = self.chatbot.get_response(user_input)
self.model.appendMessage(str(chatbot_reply), "chatbot")
```