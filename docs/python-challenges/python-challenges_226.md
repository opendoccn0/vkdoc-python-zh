# 手工编织
**def** decorate_with_memo(func):
    lookup_map = dict()

    @functools.wraps(func)
    **def** helper(n):
        # 记忆化：检查是否存在预先计算的结果
        **if** n **in** lookup_map:
            **return** lookup_map[n]

        result = func(n)

        # 记忆化：存储计算结果
        lookup_map[n] = result
        **return** result

    **return** helper



