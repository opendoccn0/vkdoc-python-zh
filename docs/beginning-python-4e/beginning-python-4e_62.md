# 运行主协程，隐式创建一个新的事件循环
asyncio.run(main())
```

*任务* 代表在事件循环中执行协程。您可以为异步运行协程创建任务。

```
task = asyncio.create_task(my_coroutine())
```

*未来* 是一个对象，它表示异步操作的结果，甚至在它实际返回之前。例如，以下将返回一个未来作为占位符，要获取实际的结果，您必须等待协程完成和未来实现，使用 `await`：

```
async def async_operation():
return result
result = await async_operation()
```

队列、锁和信号量允许您在异步上下文中协调对共享资源的访问，以避免在代码的某些关键部分中断。

```
async def example_with_lock():
async with asyncio.Lock():
