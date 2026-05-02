# 从开尔文度转换为华氏度
def convertKToF(degreesK):
degreesF = (1.8 * (degreesK - 273.)) + 32
return degreesF
while True:
city = input('你想查询哪个城市的温度？')
if city == “:
break
tempK = getInfo(city)
tempF = convertKToF(tempK)
print(tempF)
print()
```

主代码和用于从开尔文转换的函数与上一个示例完全相同。更改发生在 `getInfo` 函数中。如前所述，此版本中的 URL 指定响应的 `mode` 应为 XML。一旦我们收到响应，我们使用以下几行来获取我们想要的特定信息：

```

