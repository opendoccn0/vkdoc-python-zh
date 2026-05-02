# (timerNum, timerObj, secs between timer events)
self.objDict = {self.toggleBtn: (1, self.timer, 1000),
self.toggleBtn2: (2, self.timer2, 3000)}
def onStartTimer(self, event):
btn = event.GetEventObject()
timerNum, timer, secs = self.objDict[btn]
if timer.IsRunning():
timer.Stop()
btn.SetLabel("启动定时器 %s" % timerNum)
print("定时器 %s 已停止！" % timerNum)
else:
print("正在启动定时器 %s..." % timerNum)
timer.Start(secs)
btn.SetLabel("停止定时器 %s" % timerNum)
def update(self, event):
timerId = event.GetId()
if timerId == self.timer.GetId():
print("\n 定时器 1 已更新：", time.ctime())
else:
print ("\n 定时器 2 已更新：", time.ctime())



