# 解密

```python
plain_text = key.decrypt(cipher_text)

print(plain_text)

if __name__ == '__main__':

    main()
```

如果你使用 `pyCryptodome` 库，`RsaTest.py` 脚本将无法运行。

这里我们导入两个模块：`RSA` 和 `Random`。`RSA` 模块提供了管理和应用公钥与私钥的函数。

我们调用 `RSA` 模块的 `generate` 函数来创建一个 `_RSAobj` 类的对象。该对象名为 `key`，包含一对公钥和私钥。该函数有一个必选输入参数，即密钥长度（本例中为 1024）。

第二个可选参数是一个用于生成随机数的函数。

RSA 密码的密钥大小指的是模数的长度，模数是单向数学函数的一个参数。该参数用于计算公钥和私钥。因此，实际密钥的大小与模数长度的大小相匹配。

## 第 4 章 游戏外挂机器人

当我们获得 `key` 对象后，调用其 `encrypt` 和 `decrypt` 方法来执行相应的操作。

你可能会问，在我们的示例中，公钥和私钥在哪里？加密和解密操作都在同一个进程中进行，因此我们不需要将公钥分享给其他人。不过，`key` 对象提供了导出这两种密钥的函数。

我们只考虑了 RSA 密码的使用方式。没有人会这样使用密码，因为它容易受到**选择明文攻击**。将 RSA 密码与**最优非对称加密填充**（OAEP）算法结合使用，可以避免这一漏洞。这种组合被称为 RSAES-OAEP 方案。

此外，还有其他几种算法可以增强 RSA 密码。

列表 4-19 演示了如何应用 OAEP 算法来加密字符串。

### 列表 4-19. RsaOaepTest.py 脚本

```python
from Crypto.PublicKey import RSA

from Crypto.Cipher import PKCS1_OAEP

from Crypto import Random

def main():

    key = RSA.generate(1024, Random.new().read)
```