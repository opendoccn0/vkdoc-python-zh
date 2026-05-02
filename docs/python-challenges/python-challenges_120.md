# 非最优变体

**def** remove_all_inplace(list, value):

**try**:

**while** True:

list.remove(value)

**except** (ValueError):

**pass**

使用这种变体，使用异常来控制流程可能被认为是不优雅的。也许你会想到以下替代方案：



