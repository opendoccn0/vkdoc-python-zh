# 查找状态

```python
for line in head.split("\r\n")[1:]:
    key, value = line.split(": ", 1)
    if key == 'Status':
        status = value
        break
return {'status': status, 'header': head, 'body': body}

if __name__ == '__main__':
    try:
        sample_params = {'field1': 42}
        api_key = "YOUR_API_KEY_GOES_HERE"
        ThingSpeak = ThingSpeak(api_key, with_debug=True)
        ThingSpeak.upload_data(sample_params)
    except (KeyboardInterrupt, SystemExit) as ex:
        print("\nbye!\n")
        sys.exit(0)
```

列出 14-4 `ThingSpeak` 类（Python）

再次注意，我们已经采用了一种简单的机制来允许我们测试该类。您只需提供一个 API 写入密钥的值（不是读取密钥）并运行类模块，即可将单个值发送到您的频道。如果您急于开始，现在就试试吧。

接下来是主脚本的代码。我们将使用新类上传我们生成的随机数。我们将主脚本命名为`test_thingspeak.py`。如果您正在跟随，现在就打开一个新文件，命名为该名称。确保将其放在与`thingspeak.py`模块相同的文件夹中。

列出 14-5 显示了该项目的脚本完整代码。它遵循现在熟悉的模式，我们创建一个`main()`函数并从`try...except`块中调用它来捕获`CTRL+C`键序列。代码非常简单。您只需将 API 密钥放入常量中并运行它。

```python
```