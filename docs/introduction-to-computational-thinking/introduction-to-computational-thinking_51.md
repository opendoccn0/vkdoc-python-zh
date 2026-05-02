# 当前处于叶子节点
bit_encoding = ''.join(bits)
table[tree.letter] = bit_encoding
return table
else:
bits.append('0')
build_table(tree.left, bits, table)
bits.pop()
bits.append('1')
build_table(tree.right, bits, table)
bits.pop()
return table
```

并逐字母对字符串进行编码：

```
def encode(tree, string):
table = build_table(tree)
bits = [table[x] for x in string]
return ''.join(bits)
```

要解码一个字符串，需要沿着树向下移动，直到找到叶子节点（包含字母的节点），输出该字母，然后返回根节点：

```
def decode(tree, bit_string):
node = tree
string = []
for bit in bit_string:
if bit == '0':
node = node.left
if bit == '1':
node = node.right
if node.letter is not None:
string.append(node.letter)
node = tree
return ''.join(string)
```

正是在构建树的时候，堆（heap）就派上了用场。你可以创建一个初始堆，其中包含每个字母的出现次数，以及包含该字母的叶子节点。出现次数最少的字母将具有最高优先级，但我们要自底向上构建树，所以这正是我们需要的。现在，你反复取出两棵树并将它们合并，赋予新树的优先级是子树中出现次数之和。正是因为我们需要使用计数之和，所以我们将计数和树都作为值存储在堆中（如果 `delete_min()` 同时返回优先级和存储在堆中的值，那么我们可以从那里获取它，但我们实现的堆并非如此）。当你以这种方式构建哈夫曼树时，出现频率较低的字母会位于树的底部，而出现频率较高的字母则更靠近根节点：

```
from collections import Counter
def build_huffman_tree(string):

