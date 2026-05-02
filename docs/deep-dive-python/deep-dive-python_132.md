# 将任务设置为共享任务，以便未最终确定的应用程序和未来的应用程序将注册此任务的副本。
_state.connect_on_app_finalize(
lambda app: app._task_from_fun(fun, **options)
)
