# 情况 3
p = node.parent
node.sibling.colour = RED
node.sibling.inner_child.colour = BLACK
node.sibling.inner_child.rotate()
node.parent = p
continue



