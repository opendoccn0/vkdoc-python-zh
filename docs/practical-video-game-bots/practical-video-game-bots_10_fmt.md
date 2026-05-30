# 解密

```python
decryption_suite = XOR.new(key)

plain_text = decryption_suite.decrypt(cipher_text)

print(plain_text)

if __name__ == '__main__':

    main()
```

`XorTest.py` 脚本的第一行导入了实现该密码的 `XOR` 模块。要使用它，我们需要准备密钥。在我们的例子中，密钥是“The secret key”字符串。然后，我们使用 `new` 函数（该函数将加密密钥作为输入参数）创建一个 `XORCipher` 类的对象。我们将此对象存储在 `encryption_suite` 变量中。它拥有 `encrypt` 方法，该方法将密码应用于传入的字节数组。我们将密文保存在 `cipher_text` 变量中，并将其打印到控制台。

控制台输出应如下所示：

```
b'\x1c\r\tL\x1cE\x14\x1d\x17\x18DJ'
```

`main` 函数的下一部分将密文解密回来。我们以与 `encryption_suite` 相同的方式创建一个 `dencryption_suite` 对象。此对象将 `cipher_text` 字符串解密回来。完成后，我们将结果打印到控制台。

它应该与“Hello world!”明文匹配。

## 第 4 章 游戏外机器人

如果你查看 `XorTest.py` 脚本，你可能会问是否可以对加密和解密重用同一个密码对象。答案是否定的。PyCrypto 库的类具有一个内部状态，该状态取决于最后执行的操作。这意味着每个操作都会影响后续操作。如果你使用同一个对象连续加密两个字符串，则必须按相同顺序解密它们。否则，你会得到错误的结果。使用这些对象最可靠的方法是仅将它们应用于单个加密或解密。

现在，让我们将 XOR 密码应用于我们的 UDP 发送器和接收器。清单 4-9 演示了修改后的发送器脚本。

### 清单 4-9. `XorUdpSender.py` 脚本

```python
import socket

from Crypto.Cipher import XOR

def main():

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

    s.bind(("127.0.0.1", 24001))

    key = b"The secret key"

    encryption_suite = XOR.new(key)

    cipher_text = encryption_suite.encrypt(b"Hello world!")

    s.sendto(cipher_text, ("127.0.0.1", 24000))

    s.close()

if __name__ == '__main__':

    main()
```

在 `XorUdpSender.py` 脚本中，我们加密“Hello world!”字符串并通过 UDP 协议发送它。清单 4-10 中的 `XorUdpReceiver.py` 脚本接收并解密该字符串。

### 清单 4-10. `XorUdpReceiver.py` 脚本

```python
import socket

from Crypto.Cipher import XOR

def main():

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

    s.bind(("127.0.0.1", 24000))

    data, addr = s.recvfrom(1024, socket.MSG_WAITALL)

    ![](img/index-267_1.png)

    key = b"The secret key"

    decryption_suite = XOR.new(key)

    plain_text = decryption_suite.decrypt(data)

    print(plain_text)

    s.close()

if __name__ == '__main__':

    main()
```

如果你启动接收器和发送器脚本，它们的执行结果看起来与之前相同。`XorUdpReceiver.py` 将接收到的字符串打印到控制台：`b'Hello world!'`

但是，如果你使用 Wireshark 捕获传输的数据包，你会注意到差异。图 4-23 显示了此数据包的外观。

### 图 4-23. 被捕获的数据包，已通过 XOR 密码加密

你可以看到，现在 Wireshark 无法解码该字符串。如果有人捕获了它，他必须手动进行 XOR 解密。此操作需要加密密钥。

你可能会认为 XOR 密码对你的应用程序来说是一个不错的选择。它使用简单，并且运行速度快。实际上，这是一个糟糕的选择，因为我们可以轻松破解此密码。

该密码基于“异或”逻辑运算符。假设我们用密钥 `K` 加密明文 `A`。然后我们得到密文 `B`：

```
A ⊕ K = B
```

如果我们对 `A` 和 `B` 执行“异或”运算，我们将得到 `K`：

```
A ⊕ B = K
```

这意味着，如果我们同时知道明文和密文，我们就可以恢复密钥。

清单 4-11 中的 `XorCrack.py` 脚本恢复了密钥。

### 清单 4-11. `XorCrack.py` 脚本

```python
from Crypto.Cipher import XOR

def main():

    key = b"The secret key"
```