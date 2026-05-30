# 解密

```python
decryption_suite = AES.new(key, AES.MODE_CBC, iv)

plain_text = decryption_suite.decrypt(cipher_text)

print(plain_text)

if __name__ == '__main__':

    main()
```

## 第 4 章 游戏外挂

你可以将这个脚本与 `3DesTest.py` 脚本进行比较。它们看起来非常相似。`AES` 模块的 `new` 函数构造了 `AESCipher` 类的 `encryption_suite` 对象。该函数有三个输入参数：密钥、块混合模式和 IV。AES 密码支持与 3DES 相同的模式。

如果你启动 `AesTest.py` 脚本，你将看到类似的控制台输出：`b'\xed\xd5\x19]\x04\xba\xc5\x05^s\x18t\xa3\xb59x'`

`b'Hello world! '`

清单 4-16 中的 `AesUdpSender.py` 脚本使用 AES 密码加密数据并发送。

### 清单 4-16. AesUdpSender.py 脚本

```python
import socket

from Crypto.Cipher import AES

from Crypto import Random

def main():

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

    s.bind(("127.0.0.1", 24001))

    key = b"The secret key a"

    iv = Random.new().read(AES.block_size)

    encryption_suite = AES.new(key, AES.MODE_CBC, iv)

    cipher_text = iv + encryption_suite.encrypt(b"Hello world!")

    s.sendto(cipher_text, ("127.0.0.1", 24000))

    s.close()

if __name__ == '__main__':

    main()
```

这里，我们在数据包数据的开头传输 IV 值，就像我们在 `3DesUdpSender.py` 脚本中所做的那样。加密和发送数据包的所有步骤都与 3DES 密码的情况相同。

`AesUdpReceiver.py` 脚本（参见清单 4-17）解密接收到的数据包。

### 清单 4-17. AesUdpReceiver.py 脚本

```python
import socket

from Crypto.Cipher import AES

def main():

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

    s.bind(("127.0.0.1", 24000))

    data, addr = s.recvfrom(1024, socket.MSG_WAITALL)

    key = b"The secret key a"

    decryption_suite = AES.new(key, AES.MODE_CBC, data[0:AES.block_size])

    plain_text = decryption_suite.decrypt(data[AES.block_size:])

    print(plain_text)

    s.close()

if __name__ == '__main__':

    main()
```

这个脚本与 `3DesUdpReceiver.py` 脚本具有相同的算法。

你可以测试所讨论的接收器和发送器脚本，以检查它们的工作方式。

当为你的应用程序选择对称密码时，你应该优先选择 AES 而不是 3DES。唯一有意义使用 3DES 的情况是提供与遗留系统的向后兼容性。

你可能会问，当我们分析游戏流量时，如何破解对称密码。

如果游戏使用像 3DES 或 AES 这样的强密码，我们应该枚举可能的密钥并逐一尝试。在最坏的情况下，我们应该检查所有可能的密钥。这被称为**暴力破解攻击**。然而，有一些方法可以减少可能的密钥数量。这些方法对于每种密码都是特定的，并且取决于加密模式、实现细节以及所选密钥的质量。

还有另一个问题。如果我们应用暴力破解攻击，如何区分正确的密钥？在大多数情况下，我们不知道明文。

解决这个问题的第一种可能性是分析游戏进程的内存。

你可以读取游戏对象的参数（例如，玩家角色的生命值）。然后你可以假设服务器将此参数发送给客户端。

因此，如果检查的加密密钥是正确的，你期望从数据包数据中获得正确的值。

另一种方法是对解密后的数据应用统计测试。如果检查的密钥是正确的，数据应该更有序。否则，你会得到一组没有任何规律性的随机字节。

## RSA 密码

所有讨论过的密码（XOR、3DES 和 AES）都是对称的。这意味着我们应该在发送方和接收方都保存一个密钥。这个特性可能会让你产生一个想法。我们为什么要破解密码？相反，我们可以调查客户端进程的内存并在那里找到密钥。然后我们可以将这个密钥导入到我们的外挂中并与服务器通信。这个想法是正确的。在进程内存中搜索密钥的任务应该比解密捕获的流量简单得多。

然后出现另一个问题。是否有可能保护游戏客户端的密钥？

这里最好的解决方案是避免在客户端永久存储密钥。

然而，服务器不能在通信开始时直接发送密钥。如果攻击者捕获了它，他就可以轻松解密所有后续流量。非对称加密在这种情况下有所帮助。它提供了一种安全分发密钥的机制。

我们将在这里讨论 RSA 密码。其核心思想是应用一个单向数学函数来加密明文。密钥是该函数的输入参数。要破解密码，你应该求解一个数学方程，并从已知的函数和密文中找到密钥。然而，单向函数的主要特征是求逆的复杂度很高。这意味着你无法在合理的时间内计算出密钥。

你可能会问，如何解密由单向函数加密的密文。假设我们用密钥加密明文。我们应用了某个单向函数。我们将密文发送给接收者。他不知道密钥，无法解密消息。但是，我们可以给他一个提示，告诉他如何求解数学方程并计算出密钥。因此，我们得出了两个密钥的概念：密钥和提示。在这种情况下，密钥被称为公钥。

提示是私钥。

非对称密码是如何工作的？当我们想要接收加密消息时，我们计算一对公钥和私钥。然后我们将公钥发送给接收者。他加密他的消息并将密文发送给我们。我们拥有公钥（这是数学方程计算的提示）并解密消息。从这个方案中可以看出，攻击者捕获公钥和加密消息并不重要。他没有私钥来解密它。

PyCrypto 和 PyCryptodome 库都提供了 AES 密码。然而，PyCryptodome 中不提供一些不安全的密码功能。

清单 4-18 演示了使用 RSA 密码加密字符串。

### 清单 4-18. RsaTest.py 脚本

```python
from Crypto.PublicKey import RSA

from Crypto import Random

def main():

    key = RSA.generate(1024, Random.new().read)
```