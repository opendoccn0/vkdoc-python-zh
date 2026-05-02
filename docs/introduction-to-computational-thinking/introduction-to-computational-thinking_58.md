# 从堆中构建哈夫曼树
while True: # 我们从循环中显式返回
left_count, left = heap.delete_min()
if heap.is_empty():
return left
right_count, right = heap.delete_min()
print(left, right)
heap.add(

