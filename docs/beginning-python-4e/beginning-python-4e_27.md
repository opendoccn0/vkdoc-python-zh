# （还有其他方法可以做到这一点；参见第 11 章）
lines = []
for line in fileinput.input():
    lines.append(line)
text = ''.join(lines)
