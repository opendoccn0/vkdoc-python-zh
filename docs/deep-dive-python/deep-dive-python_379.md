# 从状态中删除 _secret 属性
del state["_secret"]
return state
def __setstate__(self, state):
