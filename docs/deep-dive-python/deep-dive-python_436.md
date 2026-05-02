# 使用 ExitStack 来管理多个上下文管理器
with ExitStack() as stack:
    # 进入第一个上下文管理器并将其添加到堆栈中
    cm1 = stack.enter_context(SimpleContextManager('cm1'))
    # 进入第二个上下文管理器并将其添加到堆栈中
    cm2 = stack.enter_context(SimpleContextManager('cm2'))
    # 两个上下文管理器现在都是活动的
    print("Both context managers are active")
