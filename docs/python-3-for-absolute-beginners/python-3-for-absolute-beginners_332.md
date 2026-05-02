# 调用 yarr() 和 me_hearties() 函数的概率  
weightings = (0.2, 0.3)  

def random_pirate(stub):  
    """将 stub 随机转换为海盗风格的句子"""  
    choice = random.random()  
    if choice <= weightings[0]:  
        return yarr(stub)  
    elif choice <= weightings[0] + weightings[1]:  
        return me_hearties(stub)  
    return stub + "! "  

def to_stubs(text):  
    """将字符串转换为 stub 句子"""  
    # 先进行海盗化处理，使每个句子都变成感叹句  
    text = piratify(text)  



