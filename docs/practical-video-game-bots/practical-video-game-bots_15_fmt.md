# 解密

```python
decryption_suite = DES3.new(key, DES3.MODE_CBC, iv)

plain_text = decryption_suite.decrypt(cipher_text)

print(plain_text)

if __name__ == '__main__':

    main()
```

## 第四章 游戏外机器人

在这个脚本中，我们导入了 PyCrypto 库的 `DES3` 和 `Random` 模块。第一个模块提供了实现密码算法的 `DES3Cipher` 类。`Random` 模块提供了一个随机字节生成器。在这里，我们应该使用它，而不是标准的 `random` 模块。`random` 模块对于加密目的来说是不安全的。

为什么我们需要一个随机字节数组来应用 3DES？3DES 是一种分组密码。

它将明文分割成多个块，并使用密钥逐一加密。

然而，如果只执行这一步，密码仍然不安全。这是因为攻击者可以找到明文块和密文块之间的匹配关系。因此，他可以轻松确定加密块的内容。如果我们把每个明文块与前一个加密块混合在一起，就可以防止这种漏洞。这种方法被称为**密码块链接**（CBC）。现在出现了第一个块的问题。我们应该用哪些数据来混合它？这些数据应该随机生成，它们被称为**初始化向量**（IV）。

在我们的脚本中，我们使用 `Random` 模块的 `new` 函数创建了一个类似文件的对象。然后我们调用这个对象的 `read` 方法。它返回一个指定长度的随机生成字节数组。在我们的例子中，这个长度等于块大小（`DES3.block_size`）。我们将这个数组存储在 `iv` 变量中。我们可以用它来混合明文的第一个块。

你会注意到，我们通过添加两个额外的符号来扩展密钥，使其达到 16 字节大小。当你使用 3DES 密码时，你应该选择一个长度为 16 或 24 字节的密钥。

当 IV 和密钥准备好后，我们通过 `DES3` 模块的 `new` 函数创建 `DES3Cipher` 类的 `encryption_suite` 对象。这个函数有三个输入参数：

• 加密密钥。

• 块混合模式。

• IV（如果所选模式需要）。

在我们的例子中，我们使用了 `DES3.MODE_CBC` 模式。然而，还有几种其他的模式可以混合块。你可以选择其中任何一种。

对于加密和解密数据的两个密码对象，模式和 IV 应该相同。

## 第四章 游戏外机器人

`DES3Cipher` 类提供了与 `XORCipher` 类相同的 `encrypt` 和 `decrypt` 方法。

如果你运行 `3DesTest.py` 脚本，你会看到类似的控制台输出：

```
b'\xdc\xce\xf1^_\x95\x16K\x93\x9a\xb8\x01\xf3\x1b\xcb'

b'Hello world! '
```

你会注意到，我们在“Hello world!”明文中附加了四个额外的空格。这是必需的，因为当我们应用 CBC 模式时，输入数据的长度应该是 8 字节的倍数。

现在，我们将重写 UDP 发送端和接收端脚本，以使用 3DES 密码。

清单 4-13 展示了发送端的实现。

**清单 4-13.** `3DesUdpSender.py` 脚本

```python
import socket

from Crypto.Cipher import DES3

from Crypto import Random

def main():

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

    s.bind(("127.0.0.1", 24001))

    key = b"The secret key a"

    iv = Random.new().read(DES3.block_size)

    encryption_suite = DES3.new(key, DES3.MODE_CBC, iv)

    cipher_text = iv + encryption_suite.encrypt(b"Hello world! ")

    s.sendto(cipher_text, ("127.0.0.1", 24000))

    s.close()

if __name__ == '__main__':

    main()
```

你可以看到，`3DesUdpSender.py` 脚本以与 `3DesTest.py` 相同的方式加密源字符串。只有一个区别。现在我们将 IV 与密文一起插入到数据包数据中。

## 第四章 游戏外机器人

我们为什么要这样做？正如你将记得的，解密需要 IV 和密钥。我们可以在发送端和接收端都存储预定义的密钥，但对于 IV 却不能这样做。对于每次加密操作，IV 应该是唯一的且随机生成的。多次重复使用相同的 IV 会危及密码安全，使攻击者更容易破解它。因此，接收端应该有一种获取 IV 的方法。最简单的方法就是将其与密文一起传输。

你可能会问传输 IV 是否安全。答案是肯定的。IV 的主要目的是为加密数据增加一些额外的随机性。它允许我们在每次加密相同明文时获得不同的结果。通常，IV 被视为加密数据的一个强制性部分。因此，我们可以传输它。

清单 4-14 展示了接收端的实现。

**清单 4-14.** `3DesUdpReceiver.py` 脚本

```python
import socket

from Crypto.Cipher import DES3

def main():

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

    s.bind(("127.0.0.1", 24000))

    data, addr = s.recvfrom(1024, socket.MSG_WAITALL)

    key = b"The secret key a"

    decryption_suite = DES3.new(key, DES3.MODE_CBC, data[0:DES3.block_size])

    plain_text = decryption_suite.decrypt(data[DES3.block_size:])

    print(plain_text)

    s.close()

if __name__ == '__main__':

    main()
```

你可以看到，我们将接收到的数据的第一个块（从 0 到 `DES3.block_size` 的字节）作为 IV 值传递给 `new` 函数。这个函数构造了用于解密数据剩余字节的对象。

如果你先运行 `3DesUdpReceiver.py` 脚本，然后运行 `3DesUdpSender.py`，接收端将正确解密传输的字符串。

## 第四章 游戏外机器人

3DES 密码在你的应用程序中使用是安全的。然而，在决定应用它之前，你应该考虑其特性。你应该有充分的理由选择 3DES 而不是运行速度更快、更现代的密码。

**AES 密码**

AES 密码由两位比利时密码学家 Vincent Rijmen 和 Joan Daemen 于 1998 年创建。它已取代 DES 密码成为美国政府标准。

AES 解决了 DES 密码的几个问题。首先，它允许使用更长的密钥（128、192 和 256 位）。这个特性是因为在此密码中，块和密钥的大小可以不同。我们可以选择任何允许的密钥长度，并且它不会像 3DES 密码那样导致加密或解密开销。这是 AES 运行速度更快的原因之一。

PyCrypto 和 PyCryptodome 库都提供了 AES 密码。使用它的接口看起来与 3DES 的接口相同。

清单 4-15 展示了 AES 密码的使用。

**清单 4-15.** `AesTest.py` 脚本

```python
from Crypto.Cipher import AES

from Crypto import Random

def main():

    key = b"The secret key a"

    iv = Random.new().read(AES.block_size)
```