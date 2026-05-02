# 文件：oppia/core/utils.py
def partition(
iterable: Iterable[T],
predicate: Callable[..., bool] = bool,
enumerated: bool = False
) -> Tuple[
Iterable[Union[T, Tuple[int, T]]],
Iterable[Union[T, Tuple[int, T]]]]:
"""根据谓词返回两个生成器，将可迭代对象分割。
注意：谓词对每个项目最多调用一次。
示例：
is_even = lambda n: (n % 2) == 0
evens, odds = partition([10, 8, 1, 5, 6, 4, 3, 7], is_even)
assert list(evens) == [10, 8, 6, 4]
assert list(odds) == [1, 5, 3, 7]
参数：
iterable: 可迭代对象。任何类型的可迭代对象。
predicate: 可调用对象。一个接受项目并返回 True 或 False 的函数。
enumerated: 布尔值。分区是否应包括它们的原始索引。
返回：
tuple(iterable, iterable)。两个不同的生成器。第一个生成器将包含通过谓词的值。第二个将包含未通过谓词的值。如果枚举为 True，则生成器将产生 (索引，项目) 对。否则，生成器将单独产生项目。
"""
if enumerated:
new_iterable: Iterable[Union[T, Tuple[int, T]]] = enumerate(
iterable)
old_predicate = predicate
predicate = lambda pair: old_predicate(pair[1])
else:
new_iterable = iterable
