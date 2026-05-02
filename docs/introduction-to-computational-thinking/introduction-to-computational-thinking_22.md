# 情况 1（兄弟节点为红色意味着父节点为黑色）
p = node.parent
node.sibling.rotate()
node.parent.colour = RED
node.grandparent.colour = BLACK
node.parent = p
continue

