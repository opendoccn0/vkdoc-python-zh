# 不要用 None 节点调用
def find_node(tree, value):
    n = tree
    while True:
        if n.value == value:
            return n
        elif n.value > value:

            # 向左走
            if n.left is EMPTY_TREE:
                return n
            n = n.left
        else: # n.value < value:



