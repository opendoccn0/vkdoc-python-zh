# 强制所有已最终确定的应用程序也获取此任务。
for app in _state._get_active_apps():
if app.finalized:
with app._finalize_mutex:
app._task_from_fun(fun, **options)
