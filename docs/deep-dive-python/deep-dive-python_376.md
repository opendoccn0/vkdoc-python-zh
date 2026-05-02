# 序列化函数
with open("function.pkl", "wb") as f:
pickle.dump(my_function, f)
def my_function(x):
return x + x
