# 文件：xmanager/xm/core.py
from typing import Any, Callable, Coroutine
class WorkUnitCompletedAwaitable(Coroutine):
"""工作单元完成事件的等待者。
"""
def __init__(self, work_unit: "WorkUnit", awaitable: Callable[[], Any]) -> None:
self.work_unit = work_unit
self._awaitable = awaitable
self._wait_coro = self._wait()
async def _wait(self) -> "WorkUnit":
