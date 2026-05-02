# 所有枚举实例实际上都是在类构造期间创建的，而不调用此方法；此方法由元类的 __call__ 调用（即 Color(3)），以及由 pickle 调用
if type(value) is cls:
