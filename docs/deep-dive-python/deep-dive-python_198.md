# 发送电子邮件的实现
print(f"Sending email to {recipient}: {message}")
class SlackNotification(BaseNotification):
type = ReportRecipientType.SLACK
def send(self, recipient, message):
