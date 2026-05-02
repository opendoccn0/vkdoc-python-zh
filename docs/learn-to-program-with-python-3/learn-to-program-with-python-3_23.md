# 将 JSON 结构构建为三引号字符串
myJSON = "'{
"bandMembers": [
{
"name": "Keith Emerson",
"age": 32,
"instrument": "keyboards"
},
{
"name": "Greg Lake",
"age": 42,
"instrument": "guitar"
},
{
"name": "Carl Palmer",
"age": 35,
"instrument": "drums"
}
]
}"'
bandMembersDict = json.loads(myJSON)
memberList = bandMembersDict['bandMembers']
for member in memberList:
print(member['name'], member['age'], member['instrument'])
```

正如你所料，重复的数据块被当作一个列表来处理。

在 JSON 代码中，整个结构被转换为一个只包含一个名称/值对的字典。通过使用 `bandMembers` 键，我们得到一个乐队成员列表。然后我们遍历该列表，每个成员都表示为一个字典。对于每个成员，我们使用相应的键打印出他们的姓名、年龄和乐器：

```

