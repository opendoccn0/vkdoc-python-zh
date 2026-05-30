# 将类似 'Ashpetal' 或 'Ashey Petl' 的内容替换为 'Cinderella'。

```
text = re.sub('[Aa]sh.*?Pp', '<b>Cinderella</b>', text)
```