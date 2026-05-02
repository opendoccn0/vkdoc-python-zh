# 写入 CSV 文件
with open("example.csv", "w", newline="") as file:
writer = csv.writer(file)
writer.writerows(data)
print("Data written to example.csv")
with open("example.csv", "r") as file:
print(file.read())
"""输出：
Data written to example.csv
Name,Age,City
Alice,30,New York
Bob,25,Los Angeles
Charlie,35,Chicago
"""
