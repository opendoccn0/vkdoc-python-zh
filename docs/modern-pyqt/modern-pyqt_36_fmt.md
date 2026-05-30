# 清空列表会将行数设置为 0 并清除聊天区域

```python
self.model.chat_messages = []

self.user_input_line.setPlaceholderText("按 '开始聊天' 开始聊天...")

self.chat_button.setText("开始聊天")

self.chat_button.setIcon(QIcon("images/chat.png"))

self.chat_button.setStyleSheet("background: #83E56C") # 绿色

self.chat_started = False

else:

self.model.appendMessage("我以为你要离开我了。", "chatbot")

def closeEvent(self, event):

"""显示一个对话框，确认用户是否要在聊天中关闭应用程序。"""

if self.chat_started:

choice = QMessageBox.question(self, '离开聊天？', "您确定要离开聊天吗？",

QMessageBox.Yes | QMessageBox.No, QMessageBox.No)

if choice == QMessageBox.Yes:

event.accept()

else:

event.ignore()

if __name__ == "__main__":

app = QApplication(sys.argv)

app.setStyleSheet(style_sheet)

window = Chatbot()

sys.exit(app.exec_())
```

清单 8-2

聊天机器人 GUI 的代码

聊天机器人桌面应用程序如图 8-1 所示。

### 说明

为了创建聊天机器人，我们首先需要从 `chatterbot` 库中导入几个类。在本示例中，我们将导入 `ChatterBotCorpusTrainer`，以便使用 ChatterBot 语料库来训练聊天机器人。`LevenshteinDistance` 用于帮助聊天机器人在比较两个语句时选择最佳回复。`utils` 模块也被包含在内，以便你检查聊天机器人响应所需的时间。

该应用程序的界面相对基础，窗口的主要部分由 `QListView` 控件占据。包含的许多 PyQt 类用于处理新消息以及在应用程序窗口中绘制聊天气泡。`QListView` 显示从模型（此处为 `QAbstractListModel`）填充的项目列表。项目委托 `QStyledItemDelegate` 提供了在视图中绘制和编辑项目的工具。

从 `QtCore` 和 `QtGui` 模块中导入了多个类，用于在列表视图中绘制聊天气泡。`QIcon` 用于在 `QPushButton` 上显示图标，以开始或结束聊天会话。

聊天机器人的训练过程在单独的 `QThread` 中进行，训练完成后，会使用自定义的 `pyqtSignal` 通知用户。

`style_sheet` 也非常简单，仅用于设置 `QPushButton` 和 `QListView` 的颜色。

#### 创建图形用户界面

图 8-2 所示的应用程序主窗口是在 `Chatbot` 类中创建的。该应用程序由三个控件组成：`chat_button`、`chat_log_view` 和 `user_input_line`，旨在模仿现代聊天应用程序的外观。`model` 和 `message_delegate` 实例也都在 `setupWindow()` 函数中创建。这些内容将在后续章节中进一步讨论。

![../images/499411_1_En_8_Chapter/499411_1_En_8_Fig2_HTML.jpg](img/499411_1_En_8_Fig2_HTML.jpg)

图 8-2

聊天机器人应用程序首次启动时的界面

窗口顶部的 `chat_button` 对象可用于开始或结束聊天会话。当用户未聊天时，按钮为绿色，显示 `Start Chat` 文本和 `chat.png` 图标；否则，按钮为红色，显示 `End Chat` 和 `end.png` 图标。图标和文本使用以下代码从右到左排列，如代码清单 8-2 所示：

```python
self.chat_button.setLayoutDirection(Qt.RightToLeft)
```

用户可以在窗口底部的 `QLineEdit` 控件中输入文本，并与聊天机器人对话。此功能在用户开始聊天会话之前处于禁用状态。这里使用 `QLineEdit` 而非 `QTextEdit`，因为单行编辑框已经内置了 `returnPressed()` 信号。

当用户点击 `chat_button` 时，它会发出一个信号，调用 `chatButtonPressed()` 函数。此函数可用于开始或结束聊天。我们检查按钮的文本是否为 `Start Chat`。如果是，则 `chat_button` 的外观会发生变化并变为禁用状态。这是为了防止用户创建多个 `Chatbot` 实例和训练线程。下一步是调用 `createChatbot()` 并开始训练聊天机器人的过程。

#### 创建聊天机器人

在 `createChatbot()` 中，我们创建 `chatbot` 对象，并在以下来自代码清单 8-2 的代码中指定其训练参数。可以向 `ChatBot` 实例传递相当多的参数：

```python
self.chatbot = ChatBot("Chatbot", storage_adapter="chatterbot.storage.SQLStorageAdapter",
database_uri='sqlite:///database.sqlite3',
logic_adapters=[{"import_path": "chatterbot.logic.BestMatch",
"statement_comparison_function": LevenshteinDistance}])
```

`storage_adapter` 参数用于选择或创建一个由 `database_uri` 指定的数据库，用于存储对话数据。`logic_adapters` 用于决定聊天机器人如何选择回复；`BestMatch` 将根据已知回复的选择来选取响应。最后，我们使用 `LevenshteinDistance` 来比较和选择回复。

接下来，我们实例化 `ChatWorkerThread`，并将 `chatbot` 作为参数传递给类的构造函数。使用代码清单 8-2 中的以下代码行开始运行线程：

```python
self.chat_worker.start()
```

训练在单独的线程中执行，以防止应用程序冻结。如果你使用的数据集非常大，这一点尤其有用。代码清单 8-2 中创建的聊天机器人最初设置为使用英语语料库中的所有文件进行训练。你可以通过查看图 8-3 所示的终端输出来跟踪训练过程。训练完成后，代码清单 8-2 中的辅助线程会发出 `training_finished()` 信号：

![../images/499411_1_En_8_Chapter/499411_1_En_8_Fig3_HTML.jpg](img/499411_1_En_8_Fig3_HTML.jpg)

图 8-3

终端窗口的输出，向用户提供关于训练过程的反馈

```python
self.trainer.train("chatterbot.corpus.english")
self.training_finished.emit()
```

`trainingFinished()` 函数通过在 `chat_log_view` 中显示消息来通知用户可以开始聊天，启用 `chat_button`，并将 `chat_started` 变量设置为 `True`。用户终于可以开始与 `chatbot` 聊天了。

#### 绘制消息

聊天开始后，用户可以在 `user_input_line` 中输入文本，然后按下键盘上的回车键，即可在 `chat_log_view` 中显示他们的消息。按下回车键会调用 `enterUserMessage()` 函数，在该函数中，`user_input` 的文本会通过 `appendMessage()` 添加到模型中。你可能已经注意到，这与聊天机器人训练时在列表视图中显示信息所用的函数是相同的。该函数接受两个参数：一个消息（此处为 `user_input`），以及一个表示发送者身份的字符串（`"user"` 或 `"chatbot"`）。

让我们暂停一下，理解模型、视图和委托是如何协同工作，在界面中绘制带有文本的气泡消息的。通过调用 `model` 的 `appendMessage()` 函数来创建一条新消息。我们希望创建一个自定义的列表视图来显示我们的对话。

`QListView`以**一维列表**的形式直观地呈现数据。这使得它成为以列表格式显示消息的理想控件。视图类需要一个模型来提供数据，并告知视图相关信息。`role`参数指定了`data()`函数应返回的信息类型。在将数据返回给视图之前，有必要检查`role`类型是否为`Qt.DisplayRole`。模型用于在需要时更新数据（在我们的例子中，是当发送新消息或当前聊天结束时）。然后，视图会收到这些更改的通知并相应地显示它们。

通过自定义模型，我们可以控制数据的呈现方式。抽象模型只能被子类化。因此，我们创建了继承自`QAbstractListModel`的`chatLogModel`。列表`chat_messages`将跟踪当前对话中的所有消息。

为了创建我们的简单模型，我们必须重新实现两个函数：`rowCount()`用于返回项目列表（我们的消息），以及`data()`用于从列表中检索项目并将其传递给委托进行绘制。因此，当用户编写并发送一条新消息时，它会被添加到`chat_messages`中，行数增加一，并且`data()`返回需要在视图中更新的新消息。

`DrawSpeechBubbleDelegate`继承自`QStyledItemDelegate`，用于在列表视图中绘制新消息。为此，我们必须重新实现该类的`paint()`函数。同时包含了`sizeHint()`函数，以便列表视图中绘制的项目可以根据气泡大小和文本大小进行调整。

`QPainter`类对于在控件上绘图非常有用。在`paint()`中，首先通过检查从`model`发送的该行的`data()`，来判断是用户还是聊天机器人在发送消息。根据`user_or_chatbot`的值，选择正确的图像、颜色、边距大小以及用于绘制气泡矩形和尾部的坐标。创建`QPainter`对象`painter`，并根据其`sizeHint()`、指定的边距和其他值来绘制气泡和文本。

完成绘制单个气泡的冗长过程后，我们返回到`enterUserMessage()`函数。下一步是调用`displayChatbotResponse()`，获取`chatbot`的回复，并再次经历上述过程，在视图中绘制`chatbot`的消息。

注意

在与聊天机器人聊天时，你可能会开始注意到聊天机器人的响应时间变长了。这是因为你的数据集很大，以及 ChatterBot 处理选择响应的方式所致。这不是 PyQt5 的问题。

在聊天过程中，用户可以通过点击`End Chat`按钮并清除当前聊天历史记录，或者通过关闭应用程序来结束聊天。这两种情况都会弹出一个对话框来确认用户的选择。这些对话框如图 8-4 所示。

![../images/499411_1_En_8_Chapter/499411_1_En_8_Fig4_HTML.jpg](img/499411_1_En_8_Fig4_HTML.jpg)

图 8-4

对话框。当用户点击“结束聊天”按钮时，检查用户是否想结束当前聊天（上图）。询问用户是否想在聊天过程中关闭应用程序（下图）

## 总结

聊天机器人未来可能不会消失。相反，它们将继续适应新技术，让人们从执行繁琐的任务中解脱出来，更多地转向创造和创新。机器学习和自然语言处理的进步也将继续使聊天机器人更快、更好地与人类用户互动并提供帮助。

当前的聊天机器人仍然缺乏处理复杂人类对话的能力，但人工智能的进步和更好的数据源正在帮助将聊天机器人融入我们的日常生活。与此同时，聊天机器人仍然继续与人类代理协同工作，以应对更困难的情况。

在本章中，我们了解了如何创建一个聊天机器人桌面应用程序。我们使用 ChatterBot 库来构建聊天机器人的逻辑。就其本身而言，这个应用程序只不过是一个在你感到孤独时可以陪伴你的程序。然而，这个程序可以集成到一个更大的应用程序中，该应用程序会打开一个单独的窗口或下拉菜单，以便在用户需要帮助时提供协助。信息可以通过信号和槽机制传回主窗口。聊天机器人也可以用于连接远程服务器、查询数据库或提供客户服务。

在最后一章中，我们将了解 PyQt 的多媒体类，并学习如何创建用于部署应用程序的可执行文件。

脚注 1