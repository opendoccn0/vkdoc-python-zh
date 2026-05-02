# 这用于 re.sub：
def replacement(match):
    code = match.group(1)
    try:
        # 如果字段可以评估，则返回它：
        exec(code, scope)
        s = str(scope[code])
        return s
    except:
        return ''
