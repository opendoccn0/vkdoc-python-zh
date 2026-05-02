# 解密

decryption_suite = PKCS1_OAEP.new(key)

plain_text = decryption_suite.decrypt(cipher_text)

print(plain_text)

if __name__ == '__main__':

main()

第 4 章 游戏外挂机器人

你可以看到，现在我们多了两个步骤。我们使用 *PKCS1_OAEP* 模块的 *new* 函数创建了两个 *PKCS1OAEP_Cipher* 类的对象。该函数接收一个 *_RSAobj* 类的对象作为必选输入参数。第一个创建的对象名为 *encryption_suite*，负责执行加密。第二个对象是 *decryption_suite*，负责解密我们的字符串。

现在，我们将 RSA 密码应用于我们的测试应用程序，该程序发送 UDP 数据包。首先，我们应该修改应用程序的算法。对于对称密码的情况，这个算法很简单。我们在发送端加密明文，传输数据包，然后在接收端解密。

当我们应用 RSA 密码时，出现了一个额外的步骤。我们应该传输一个包含接收端公钥的数据包。发送方需要这个密钥来加密明文。让我们逐步考虑修改后的应用程序算法：

1. “发送方”脚本首先启动。它绑定到一个 UDP 套接字，并等待包含公钥的数据包。
2. “接收方”脚本启动。它绑定到用于发送数据包的 UDP 套接字。然后生成一对公钥和私钥。
3. “接收方”发送自己的公钥。
4. “发送方”接收公钥，并使用 RSA-OAEP 方案对明文进行加密。
5. “发送方”发送包含密文的数据包。
6. “接收方”脚本接收密文，并使用 RSA-OAEP 方案进行解密。

列表 4-20 演示了所考虑算法的“发送方”端。

***列表 4-20.*** RsaUdpSender.py 脚本

import socket

from Crypto.PublicKey import RSA

from Crypto.Cipher import PKCS1_OAEP

def main():

s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

s.bind(("127.0.0.1", 24001))

第 4 章 游戏外挂机器人

public_key, addr = s.recvfrom(1024, socket.MSG_WAITALL)

key = RSA.importKey(public_key)

cipher = PKCS1_OAEP.new(key)

cipher_text = cipher.encrypt(b"Hello world!")

s.sendto(cipher_text, ("127.0.0.1", 24000))

s.close()

if __name__ == '__main__':

main()

这里我们使用 *RSA* 模块的 *importKey* 函数来创建 *_RSAobj* 类的 *key* 对象。该函数的输入参数是一个字节数组格式的公钥。我们通过 UDP 数据包从“接收方”端获取它。然后我们使用 *key* 对象来构造一个 *PKCS1OAEP_Cipher* 类的对象。它加密我们的字符串，然后我们将其发送给接收方。

列表 4-21 演示了“接收方”端的实现。

***列表 4-21.*** RsaUdpReceiver.py 脚本

import socket

from Crypto.PublicKey import RSA

from Crypto.Cipher import PKCS1_OAEP

from Crypto import Random

def main():

s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, 0)

s.bind(("127.0.0.1", 24000))

key = RSA.generate(1024, Random.new().read)

public_key = key.publickey().exportKey()

s.sendto(public_key, ("127.0.0.1", 24001))

data, addr = s.recvfrom(1024, socket.MSG_WAITALL)

cipher = PKCS1_OAEP.new(key)

plain_text = cipher.decrypt(data)

print(plain_text)

第 4 章 游戏外挂机器人

s.close()

if __name__ == '__main__':

main()

这个脚本中我们尚未考虑的新步骤是导出公钥。我们在生成一对公钥和私钥之后分两个阶段完成。第一步是调用 *key* 对象的 *publickey* 方法。此调用会创建一个同属 *RSAobj* 类的 *public_key* 对象，该对象仅包含公钥。这个对象拥有 *exportKey* 方法，该方法返回一个字节数组格式的公钥。*key* 对象也有这个方法。如果你调用它，你会得到私钥。

当我们提取出公钥后，我们将其通过 UDP 数据包发送出去，不进行任何加密。



如果攻击者捕获了它，也无法用它来解密我们的密文。然后我们等待来自 *RsaUdpSender.py* 脚本的包含密文的数据包。我们使用 *PKCS1OAEP_Cipher* 类构造的 *cipher* 对象对其进行解密，该对象应用了 RSAES-OAEP 方案。

你可以先启动 *RsaUdpSender.py* 脚本，再启动 *RsaUdpReceiver.py* 脚本，观察它们的工作方式。

与对称密码相比，RSA 算法有一个严重的缺点：它的运行速度要慢得多。为什么会这样？对称密码使用逻辑异或或位移操作。CPU 执行这些操作非常快，因为它有逻辑模块可以在一个时钟周期内完成一次此类操作。而 RSA 算法使用数学函数：加密时使用模幂运算，解密时使用欧拉函数计算。这些运算对 CPU 来说负担很重，因为它们需要许多时钟周期才能完成。

**会话密钥**解决了这个大量计算的问题。其思路是在客户端和服务器的一次通信（即会话）期间生成一个用于对称加密的密钥。RSA 算法允许我们安全地传输这个密钥。然后，客户端和服务器都切换到对称密码，并将其应用于所有后续流量，直到连接终止。

你可以轻松修改我们的 *RsaUdpSender.py* 和 *RsaUdpReceiver.py* 脚本，使其传输一个会话密钥（例如 AES），而不是传输“Hello world!”字符串。

现在我们达到了目标：避免将加密密钥永久存储在游戏客户端上。

第 4 章 外部游戏机器人

**检测外部游戏机器人**

我们已经讨论了保护游戏流量的加密算法。机器人开发者需要花费大量时间捕获网络数据包并进行分析。假设他成功了，并为我们的游戏编写了一个机器人。在这种情况下，我们能做什么？

实际上，检测外部游戏机器人的任务比检测点击器和内部游戏机器人要简单得多。我们所要做的就是在服务器端接收到异常流量时做出反应。

让我们考虑最简单的情况。我们使用对称密码，并将密钥永久存储在游戏客户端中。机器人导入这个密钥并与服务器通信。然而，我们应该有一个定期更新所有游戏客户端的机制。典型的更新会修复软件错误并添加新的游戏功能。其中一次更新可以在不通知用户的情况下更改加密密钥。同时，我们相应地更改服务器密钥。现在，如果机器人尝试使用旧密钥与服务器通信，我们可以轻松检测到它。

机器人开发者可以对此做出反应，并将新密钥导入他的机器人。但是，我们可以检测并封禁所有使用旧版本机器人（该版本会向服务器发送错误数据包）的玩家。在大多数情况下，玩家购买机器人后直接使用，并不深入了解其内部原理。因此，这种方法效果很好，只有极少数机器人用户能避免被检测。

如果我们的游戏使用非对称密码，我们仍然可以应用相同的检测方法。管理加密密钥有几种选择。假设服务器永久存储客户端的公钥。在通信开始时，客户端将自己的公钥发送给服务器。然后，服务器将此密钥与预定义的密钥进行比较。如果密钥不同，服务器就判定存在机器人。如果密钥匹配，服务器将自己的公钥发送给客户端，它们的通信继续进行。当我们更新游戏客户端时，我们会更改其密钥对以及服务器端预定义的客户端公钥。因此，任何使用已废弃密钥对的机器人都会被阻止，因为服务器会拒绝其公钥。

如果你不想更改加密密钥，还有一种替代方法。你可以定期对游戏协议进行微小改动。例如，更改数据包中游戏参数的顺序，或增加一些特殊的版本计数器。



然后，你可以在服务器上检查接收到的数据包，并检测它们是否使用了已弃用的格式。

**第 5 章**

**进阶技巧**

本章将探讨游戏机器人开发的高级方法。这些方法专注于绕过那些阻止点击器和游戏内类型机器人的保护机制。第一种方法是模拟标准键盘和鼠标设备。第二种方法是拦截游戏进程对 WinAPI 库的调用。

**输入设备模拟**

现在我们将考虑如何模拟键盘和鼠标等输入设备。此功能的目的在于规避游戏的保护算法。当我们模拟一个设备时，它对操作系统来说就像是一个真实的键盘或鼠标。在这种情况下，游戏应用程序无法区分机器人和玩家的操作。

**输入设备模拟工具**

首先，我们应该选择用于模拟输入设备的硬件。为了做出正确的选择，让我们考虑一下对我们目标至关重要的硬件特性：

• 设备成本应低廉。

• IDE 和编译器应免费提供。

• IDE 应提供用于模拟输入设备的库。

• 应有活跃的用户社区和良好的文档。

Arduino 开发板具备所有这些特性。该硬件是开始学习嵌入式开发的最佳选择。

© Ilya Shpigor 2018
I. Shpigor, *实用视频游戏机器人*, `doi.org/10.1007/978-1-4842-3736-6_5`

第 5 章 进阶技巧

下一个问题是，我们应该购买哪个版本的 Arduino 开发板。Arduino IDE 提供了用于模拟键盘和鼠标设备的库（[www.arduino.cc/](http://www.arduino.cc/reference/en/language/functions/usb/keyboard) [reference/en/language/functions/usb/keyboard](http://www.arduino.cc/reference/en/language/functions/usb/keyboard)）。根据文档，某些开发板不支持这些库。因此，适合我们的开发板版本是 Leonardo、Micro 和 Due。当你拿到开发板后，应通过 USB 线将其连接到计算机。现在硬件已准备就绪。

第二个主题（一旦我们找到了硬件）是选择开发工具。Arduino 提供了一个 IDE，其中集成了 C++ 编译器以及其所有产品的库。你可以从官方网站（[www.arduino.org/](http://www.arduino.org/downloads) [downloads](http://www.arduino.org/downloads)）下载该 IDE。下载后安装即可。

下一步是安装 Arduino 开发板的驱动程序。你应该从 Arduino IDE 的子目录中启动安装程序应用程序。安装程序的默认路径是 C:\Program Files (x86)\Arduino\drivers。*drivers* 目录包含两个安装程序版本：dpinst-amd64.exe 和 dpinst-x86.exe。对于 64 位 Windows 版本，应选择第一个文件；对于 32 位版本，应选择第二个文件。在安装过程中，应将开发板连接到计算机。

以下是安装后配置 Arduino IDE 的步骤：

1.  选择你的开发板型号作为编译器的目标设备。此选项位于主菜单的“工具”➤“开发板:...”项中。你可以从“工具”➤“端口:...”菜单项中获取你型号的正确名称。

2.  通过主菜单的“工具”➤“端口:...”项选择与开发板的连接端口。

现在 Arduino IDE 已准备就绪，你可以开始编程了。

我们将使用 AutoIt 语言从 Windows 端与 Arduino 开发板进行通信。你需要 **CommAPI** 脚本（[www.autoitscript.com/wiki/CommAPI](http://www.autoitscript.com/wiki/CommAPI)），它提供了对 WinAPI 通信函数的访问。

**键盘模拟**

有两种可能的架构用于模拟输入设备的机器人。

第一种解决方案在 Arduino 开发板的应用程序中实现所有算法。当你将其上传到设备后，机器人就可以工作了。每次你将开发板连接到计算机时，它都会自动启动。

第 5 章 进阶技巧



如果你开发的是一个“盲”点击机器人，这种架构是最佳选择。它可以在无限循环中，以固定的时间延迟模拟用户操作。然而，在这种情况下，机器人无法获取任何关于游戏状态的信息。这是因为 Arduino 板无法访问 WinAPI 接口。因此，无法使用显示器设备和游戏进程的内存。所以，如果你要开发一个能对游戏事件做出反应的机器人，应该选择其他方法。

第二种解决方案由两部分组成。第一部分是运行在 Arduino 板上的应用程序，其唯一任务是模拟用户操作。第二部分是运行在计算机上的脚本，该脚本包含机器人的所有算法，并决定下一步要做什么。当机器人需要模拟用户操作时，脚本会向 Arduino 板发送命令。然后，Arduino 应用程序接收命令并模拟用户操作。

我们将考虑第二种方案，即 Arduino 应用程序加脚本的方式，因为它通用且灵活。

有多种方法可以实现从脚本发送命令的协议。最简单的方式是使用串行接口（[www.arduino.cc/reference/en/](http://www.arduino.cc/reference/en/language/functions/communication/serial)

[language/functions/communication/serial)](http://www.arduino.cc/reference/en/language/functions/communication/serial)。

具备输入设备模拟功能的机器人，其行为类似于典型的点击机器人。它会分析游戏窗口的画面并模拟按键操作。与普通点击机器人相比，只有一个区别：它不调用 WinAPI 来模拟操作，而是请求 Arduino 板来完成。

*keyboard.ino* *Arduino* 应用程序（参见清单 5-1）根据通过串行接口接收到的字节来模拟键盘操作。

***清单 5-1.*** keyboard.ino 应用程序

#include <Keyboard.h>

void setup()

{

Serial.begin(9600);

Keyboard.begin();

}

第 5 章 额外技术

void loop()

{

if (Serial.available() > 0)

{

int incomingByte = Serial.read();

Keyboard.write(incomingByte);

}

}

这里我们使用了 Arduino IDE 提供的 **Keyboard** 库。它允许我们通过人机接口设备（**HID**）兼容协议向连接的计算机发送按键操作。这是所有具有 USB 接口的键盘和鼠标的标准协议。

我们在应用程序的第一行包含了 *Keyboard.h* 头文件。该头文件定义了一个 *Keyboard_* 类，并创建了一个 *Keyboard* 全局对象。这个对象提供了访问该库所有功能的接口。

我们的应用程序包含 *setup* 和 *loop* 函数。当你编译任何 Arduino 应用程序时，IDE 会隐式地添加默认的 *main* 函数。它在启动时调用一次 *setup* 函数，并重复调用 *loop* 函数。*setup* 和 *loop* 函数的**签名**都是预定义的，你不能更改它们。

我们在 setup 函数中初始化了 *Serial* 和 *Keyboard* 对象。我们将波特率（等于 9600 bit/s）传递给 *Serial* 对象的 *begin* 方法。该参数定义了 Arduino 板与计算机之间的数据传输速率。然后，我们调用 *Keyboard* 对象的 *begin* 方法，开始模拟键盘设备。

现在，Arduino 应用程序已准备好接收命令并模拟用户按键操作。*loop* 函数负责此任务。其算法如下：1. 调用 *Serial* 对象的 *available* 方法，检查是否通过串行端口接收数据。该方法返回已接收的字节数。

2. 通过 *Serial* 对象的 *read* 方法读取第一个接收到的字节。该字节定义了要模拟的按键的 ASCII 码。

3. 使用 *Keyboard* 对象的 *write* 方法向计算机发送一个按键操作。

第 5 章 额外技术

你应该在 Arduino IDE 中按 Ctrl+U 来编译并将 *keyboard.ino* 应用程序上传到 Arduino 板。



现在我们有了一个模拟键盘的 Arduino 板。下一步是实现一个 AutoIt 脚本。该脚本应通过串口控制这块板子。

我们可以使用 CommAPI 封装库，它通过 WinAPI 函数简化了对串行接口的访问。要使用这些封装库，你需要下载它们并将其复制到脚本所在的目录。

以下是必要的 CommAPI 文件列表：

• *CommAPI.au3*

• *CommAPIConstants.au3*

• *CommAPIHelper.au3*

• *CommInterface.au3*

• *CommUtilities.au3*

在开始下一步之前，请确保你已获取所有这些文件。

让我们编写一个脚本，命令 Arduino 板打印出 “Hello world!” 字符串。清单 5-2 演示了这一点。

***清单 5-2.*** ControlKeyboard.au3 脚本

#include "CommInterface.au3"

func ShowError()

MsgBox(16, "Error", "Error " & @error)

endfunc

func OpenPort()

local const $iPort = 7

local const $iBaud = 9600

local const $iParity = 0

local const $iByteSize = 8

local const $iStopBits = 1

第 5 章 额外技术

$hPort = _CommAPI_OpenCOMPort($iPort, $iBaud, $iParity, $iByteSize,

$iStopBits)

if @error then

ShowError()

return NULL

endif

_CommAPI_ClearCommError($hPort)

if @error then

ShowError()

return NULL

endif

_CommAPI_PurgeComm($hPort)

if @error then

ShowError()

return NULL

endif

return $hPort

endfunc

func SendArduino($hPort, $command)

_CommAPI_TransmitString($hPort, $command)

if @error then ShowError()

endfunc

func ClosePort($hPort)

_CommAPI_ClosePort($hPort)

endfunc

$hWnd = WinGetHandle("[CLASS:Notepad]")

WinActivate($hWnd)

Sleep(200)

$hPort = OpenPort()

SendArduino($hPort, "Hello world!")

ClosePort($hPort)

第 5 章 额外技术

让我们考虑一下该脚本的算法：

1. 使用 AutoIt 的 *WinActivate* 函数切换到记事本窗口。

2. 使用 *OpenPort* 函数打开串口。

3. 使用 *SendArduino* 函数向 Arduino 板发送命令，让其键入 “Hello world!” 字符串。

4. 使用 *ClosePort* 函数关闭串口。

现在我们将研究 *OpenPort*、*SendArduino* 和 *ClosePort* 函数的内部细节。

*OpenPort* 函数打开串口并准备连接的设备进行通信。它返回一个已打开端口的句柄。我们在此处进行了三次 CommAPI 调用：1. *_CommAPI_OpenCOMPort* 函数以指定的设置打开一个 COM 端口。我们通过函数的输入参数传递设置。*iParity*、*iByteSize* 和 *iStopBits* 参数对于所有 Arduino 板都是常量。你应该注意另外两个参数。*iBaud* 参数应与你在 *keyboard.ino* 应用程序中传递给 *Serial* 对象的 *begin* 方法的值匹配。在我们的例子中，它等于 9600。*iPort* 参数等于用于将 Arduino 板连接到计算机的 COM 端口号。你可以在 Arduino IDE 菜单的 “工具” ➤ “端口:...” 项中检查端口。例如，*iPort* 参数的值 7 对应 COM7 端口。

2. *_CommAPI_ClearCommError* 函数检索有关通信错误和所连接板当前状态的信息。该函数的第二个参数返回此信息。在我们的例子中不使用它。然而，调用此函数非常重要。它会清除设备上的错误标志。此标志（当其激活时）会阻止通信。

3. *_CommAPI_PurgeComm* 函数清除板的输入和输出缓冲区，并终止所有挂起的读写操作。在此调用之后，设备即可准备接收命令。

第 5 章 额外技术

*SendArduino* 函数是对 *_CommAPI_TransmitString* 调用的封装。它将一个字符串写入指定的串口句柄。

*ClosePort* 函数通过指定的句柄关闭串口。

此外，还有一个 *ShowError* 函数。如果在打开串口期间发生任何错误，我们会使用它。它会显示一条包含错误代码的消息。



您可以将 Arduino 板与 *keyboard.ino* 应用程序连接，启动记事本，然后运行 *ControlKeyboard.au3* 脚本。该脚本会在记事本窗口中输入“Hello world!”文本。

**键盘修饰键**

我们已经实现了 *keyboard.ino* Arduino 应用程序，它可以模拟单个按键的按下。然而，它无法模拟组合键（例如 Ctrl+Z）。让我们改进这个应用程序，增加这一功能。

清单 5-3 演示了这一点。

***清单 5-3.*** keyboard-combo.ino 应用程序

#include <Keyboard.h>

void setup()

{

Serial.begin(9600);

Keyboard.begin();

}

void pressKey(char modifier, char key)

{

Keyboard.press(modifier);

Keyboard.write(key);

Keyboard.release(modifier);

}

void loop()

{

static const char PREAMBLE = 0xDC;

static const uint8_t BUFFER_SIZE = 3;

第 5 章 额外技术

if (Serial.available() > 0)

{

char buffer[BUFFER_SIZE] = {0};

uint8_t readBytes = Serial.readBytes(buffer, BUFFER_SIZE);

if (readBytes != BUFFER_SIZE)

return;

if (buffer[0] != PREAMBLE)

return;

pressKey(buffer[1], buffer[2]);

}

}

这里我们使用了 *Serial* 对象的 *readBytes* 方法，而不是 *read* 方法。它读取串口接收到的字节序列。该方法返回接收到的字节数。

一次传输多个字节（而非单个字节）的特性使我们能够扩展命令的格式。我们可以使用字节序列来代替单个字节。

我建议在每条命令包含三个字节时采用以下格式：1. **前导码**：一个预定义的字节，用于标识命令的开始。这样，我们可以区分两条命令，避免它们的字节混淆。2. **按键修饰键**的代码。当您想要实现组合键时，它应与按键同时按下。3. **按键代码**。

例如，如果您想模拟 Alt+Tab 组合键，以下是发送给 Arduino 板的命令：

0xDC 0x82 0xB3

“0xDC”字节是前导码。“0x82”是与左 Alt 键对应的修饰键代码。“0xB3”是 Tab 键的代码。

第 5 章 额外技术

您可以看到，现在 *loop* 函数有两个 *if* 条件。它们会中断对接收命令的处理。第一个条件验证接收到的字节数。第二个条件检查是否识别出了前导码。如果两个检查都通过，我们就调用 *pressKey* 函数。它有两个参数：修饰键代码和按键代码。

我们使用 *Keyboard* 对象的 *press* 方法来按住修饰键，直到按键被按下。然后我们调用 *release* 来释放修饰键。

我们应该根据新的协议调整控制脚本。清单 5-4 演示了这一点。

***清单 5-4.*** ControlKeyboardCombo.au3 脚本

#include "CommInterface.au3"

func ShowError()

MsgBox(16, "Error", "Error " & @error)

endfunc

func OpenPort()

; 此函数与 ControlKeyboard.au3 脚本中的相同

endfunc

func SendArduino($hPort, $modifier, $key)

local $command[3] = [0xDC, $modifier, $key]

_CommAPI_TransmitString($hPort, StringFromASCIIArray($command, 0,

UBound($command), 1))

if @error then ShowError()

endfunc

func ClosePort($hPort)

_CommAPI_ClosePort($hPort)

if @error then ShowError()

endfunc

$hPort = OpenPort()

SendArduino($hPort, 0x82, 0xB3)

ClosePort($hPort)

第 5 章 额外技术

如您所见，我们只修改了 *SendArduino* 函数。现在我们将命令数组传输到 Arduino 板。该数组包含三个字节：前导码、修饰键和按键。我们使用相同的 *_CommAPI_TransmitString* 函数通过串口传输数据。但是，该函数接受字符串作为输入参数。因此，我们需要将包含命令的数组转换为字符串格式；*StringFromASCIIArray* AutoIt 函数可以完成此操作。

您可以将新的 Arduino 应用程序上传到板子，并运行 *ControlKeyboardCombo.au3* 脚本。然后您将获得 Alt+Tab 按键模拟。如果您打开了多个窗口，您将看到脚本如何在它们之间切换。



**鼠标模拟**

我们可以像模拟键盘一样，使用 Arduino 板来模拟鼠标设备。Arduino IDE 的 **Mouse** 库为此任务提供了 API。

然而，该库的主要目标是为类鼠标设备的开发者提供功能。因此，该库使用相对坐标来定位光标。这对我们来说是一个严重的缺点。我们希望指定一个屏幕点，让开发板在该点模拟鼠标点击（例如）。当我们使用相对坐标时，需要将当前光标位置告知开发板。我们有两个选择：

1.  实现一个处理相对光标坐标的复杂算法。
2.  修复 Arduino IDE 的 Mouse 库。

Arduino 社区已经解决了库中相对坐标的问题。文章 forum.arduino.cc/index.php?topic=94140.0 描述了补丁。

打上补丁后，你就可以使用绝对光标坐标了。然而，这个解决方案适用于旧版的 Arduino IDE 1.0。在该版本中，Keyboard 和 Mouse 库是作为一个 HID 模块提供的。

有一个算法可以为较新版本的 Arduino IDE 的 Mouse 库打补丁：
1.  获取本书提供的已修补的 *Mouse.cpp* 源文件。
2.  将 Arduino IDE 目录中的原始 *Mouse.cpp* 文件替换为修补后的文件。该文件的默认路径是 *C:\Program Files (x86)\Arduino\libraries\Mouse\src*。

第 5 章 额外技巧

你也可以自己修补 *Mouse.cpp* 文件。为此，你需要像下面的代码片段所示那样修改 *_hidReportDescriptor* 数组：

#define ABSOLUTE_MOUSE_MODE

static const uint8_t _hidReportDescriptor[] PROGMEM = {

...

#ifdef ABSOLUTE_MOUSE_MODE

0x15, 0x01, // LOGICAL_MINIMUM (1)

0x25, 0x7F, // LOGICAL_MAXIMUM (127)

0x75, 0x08, // REPORT_SIZE (8)

0x95, 0x03, // REPORT_COUNT (3)

0x81, 0x02, // INPUT (Data,Var,Abs)

#else

0x15, 0x81, // LOGICAL_MINIMUM (-127)

0x25, 0x7f, // LOGICAL_MAXIMUM (127)

0x75, 0x08, // REPORT_SIZE (8)

0x95, 0x03, // REPORT_COUNT (3)

0x81, 0x06, // INPUT (Data,Var,Rel)

#endif

*_hidReportDescriptor* 数组是一个报告描述符。它声明了开发板发送给计算机以及从计算机接收的数据。换句话说，报告描述符定义了计算机和设备之间的通信协议。该协议允许计算机以一种通用的方式与所有 HID 设备通信。

我们对鼠标设备报告描述符做了两处修改：

1.  将 *LOGICAL_MINIMUM* 字节（ID 为 0x15）从 -127 改为 1。这对应了光标坐标的最小值。绝对坐标只能是正数。
2.  将 *INPUT* 字节（ID 为 0x81）从 0x06 改为 0x02。这意味着我们使用绝对坐标代替相对坐标。

此外，我们还添加了 *ABSOLUTE_MOUSE_MODE* 宏。它允许在相对坐标和绝对坐标之间切换。当你定义该宏时，IDE 会构建一个使用绝对光标坐标的应用程序。

清单 5-5 展示了模拟鼠标点击的 *mouse.ino* 应用程序。

第 5 章 额外技巧

***清单 5-5.*** mouse.ino 应用程序

#include <Mouse.h>

void setup()

{

Serial.begin(9600);

Mouse.begin();

}

void click(signed char x, signed char y, char button)

{

Mouse.move(x, y);

Mouse.click(button);

}

void loop()

{

static const char PREAMBLE = 0xDC;

static const uint8_t BUFFER_SIZE = 4;

if (Serial.available() > 0)

{

char buffer[BUFFER_SIZE] = {0};

uint8_t readBytes = Serial.readBytes(buffer, BUFFER_SIZE);

if (readBytes != BUFFER_SIZE)

return;

if (buffer[0] != PREAMBLE)

return;

click(buffer[1], buffer[2], buffer[3]);

}

}

该应用程序的算法与 *keyboard-combo.ino* 类似。这里我们包含了 *Mouse.h* 头文件。它提供了 *Mouse_* 类和 *Mouse* 全局对象。

然后我们调用该对象的 *begin* 方法来初始化它。

第 5 章 额外技巧

我们在 *click* 函数中模拟鼠标点击。这分两步完成。第一步是通过 *Mouse* 对象的 *move* 方法将光标移动到指定位置。

第二步是调用 *Mouse.click*，它在当前光标位置模拟一次点击。

我们在 *loop* 函数中接收来自计算机的命令。接收到的字节含义与 *keyboard-combo.ino* 应用程序不同。现在，命令由四个字节组成：

1.  前导码。
2.  点击动作的 x 坐标。
3.  点击动作的 y 坐标。
4.  要点击的鼠标按钮。

你可能已经注意到，x 和 y 坐标的最大值都等于 127（或十六进制的 0x7F）。这个值是一个字节能存储的最大有符号数。这意味着你可以指定的光标坐标的最大绝对值为 127×127。然而，屏幕分辨率高于 127×127 像素。

因此，我们需要额外一步来将实际屏幕坐标值转换为 Arduino 开发板的尺度。

以下公式用于转换坐标：

Xa = 127 * X / Xres

Ya = 127 * Y / Yres

表 5-1 解释了公式中的符号。

***表 5-1.** 公式说明*

**符号**

**描述**

Xa

Arduino 尺度下的 x 坐标。

Ya

Arduino 尺度下的 y 坐标。

X

屏幕尺度下的 x 坐标。

Y

屏幕尺度下的 y 坐标。

Xres

水平屏幕分辨率（像素）。

Yres

垂直屏幕分辨率（像素）。

第 5 章 额外技巧

让我们在一个示例中应用这个公式。我们的屏幕分辨率是 1366×768。例如，我们想要模拟鼠标点击屏幕上的一个点，其坐标为 x=250 和 y=300。那么，我们应该向 Arduino 开发板传递以下坐标：

Xa = 127 * 250 / 1366 = 23

Ya = 127 * 300 / 768 = 49

这意味着发送给开发板的命令如下所示：

0xDC 0x17 0x31 0x1

十六进制的 0x17 等于十进制的 23，0x31 同样等于 49。

现在我们可以实现一个脚本，用于向我们的 *mouse.ino* 应用程序发送串口命令。清单 5-6 演示了这个脚本。

***清单 5-6.*** ControlMouse.au3 脚本

#include "CommInterface.au3"

func ShowError()

MsgBox(16, "Error", "Error " & @error)

endfunc

func OpenPort()

; 此函数与 ControlKeyboard.au3 脚本中的相同

endfunc

func GetX($x)

return (127 * $x / 1366)

endfunc

func GetY($y)

return (127 * $y / 768)

endfunc

func SendArduino($hPort, $x, $y, $button)

local $command[4] = [0xDC, GetX($x), GetY($y), $button]

_CommAPI_TransmitString($hPort, StringFromASCIIArray($command, 0,

UBound($command), 1))

第 5 章 额外技巧

if @error then ShowError()

endfunc

func ClosePort($hPort)

_CommAPI_ClosePort($hPort)

if @error then ShowError()

endfunc

$hWnd = WinGetHandle("[CLASS:MSPaintApp]")

WinActivate($hWnd)

Sleep(200)

$hPort = OpenPort()

SendArduino($hPort, 250, 300, 1)

ClosePort($hPort)

*ControlMouse.au3* 脚本与 *ControlKeyboardCombo.au3* 脚本非常相似。

现在，*SendArduino* 函数有四个输入参数：端口号、光标坐标以及要点击的鼠标按钮。此外，你还可以看到两个新函数：*GetX* 和 *GetY*。它们将光标坐标转换为 Arduino 尺度。

你应该根据你的屏幕分辨率来修改 *GetX* 和 *GetY* 函数。

你可以将 *mouse.ino* 应用程序上传到 Arduino 开发板，然后启动画图应用程序和 *ControlMouse.au3* 脚本。该脚本会在画图窗口的绝对坐标 x=250, y=300 处模拟左键点击。

**键盘和鼠标模拟**

我们已经知道如何使用 Arduino 开发板模拟键盘和鼠标设备。你现在可能会问，是否可以用一块开发板同时模拟这两种设备。



答案是肯定的。这并非一项复杂的任务。HID 协议允许设备同时模拟键盘和鼠标的行为。我们唯一需要解决的问题是命令格式。现在，每条命令都应包含足够的字节，以保存按键或鼠标点击所需的全部信息。此外，开发板还需要区分脚本要求模拟的动作。

第 5 章 额外技巧

我们可以扩展命令格式，增加一个用于定义模拟动作代码的字节。表 5-2 列出了所有动作及其代码。

***表 5-2.** 动作代码*

**代码**

**模拟动作**

0x1

无修饰键的按键操作。

0x2

带修饰键的按键操作。

0x3

鼠标点击。

动作代码字节应位于前导码之后的第二个位置。该字节允许 Arduino 应用程序选择如何解释接收到的命令中接下来的三个字节。如果是按键动作，我们应用已讨论过的 *keyboard-combo.ino* 应用程序的算法。否则，我们重复 *mouse.ino* 的行为。

清单 5-7 展示了最终的解决方案：

***清单 5-7.*** keyboard-mouse.ino 应用程序

#include <Mouse.h>

#include <Keyboard.h>

void setup()

{

Serial.begin(9600);

Keyboard.begin();

Mouse.begin();

}

void pressKey(char key)

{

Keyboard.write(key);

}

void pressKey(char modifier, char key)

{

Keyboard.press(modifier);

第 5 章 额外技巧

Keyboard.write(key);

Keyboard.release(modifier);

}

void click(signed char x, signed char y, char button)

{

Mouse.move(x, y);

Mouse.click(button);

}

void loop()

{

static const char PREAMBLE = 0xDC;

static const uint8_t BUFFER_SIZE = 5;

enum

{

KEYBOARD_COMMAND = 0x1,

KEYBOARD_MODIFIER_COMMAND = 0x2,

MOUSE_COMMAND = 0x3

};

if (Serial.available() > 0)

{

char buffer[BUFFER_SIZE] = {0};

uint8_t readBytes = Serial.readBytes(buffer, BUFFER_SIZE);

if (readBytes != BUFFER_SIZE)

return;

if (buffer[0] != PREAMBLE)

return;

switch(buffer[1])

{

case KEYBOARD_COMMAND:

pressKey(buffer[3]);

break;

第 5 章 额外技巧

case KEYBOARD_MODIFIER_COMMAND:

pressKey(buffer[2], buffer[3]);

break;

case MOUSE_COMMAND:

click(buffer[2], buffer[3], buffer[4]);

break;

}

}

}

我们在 *loop* 函数中添加了 *switch* 语句。它根据接收到的命令的第二个字节，选择正确的方式来模拟动作。

不要忘记，在 C 和 C++ 中，所有数组的索引都是从 0 开始，而不是从 1 开始。

你可能已经注意到，在模拟按键动作时，我们传输了额外的字节。在无修饰键的按键情况下，有两个不必要的字节。我们能否优化此行为，只传递所需的字节呢？

是的，我们可以进行这种优化。然而，在开始修改代码之前，让我们先仔细考虑一下具体能做什么。我们通过 *Serial* 对象的 *readBytes* 方法接收字节。因此，我们应该指定预期命令中的字节数。

但是，在接收到包含动作代码的第二个字节之前，我们无法知道这个数字。这意味着我们应该使用 Arduino API 的另一个函数。

*Serial* 对象提供了 *readBytesUntil* 方法。它会持续接收字节，直到遇到一个**终止符**字符。终止符是一个具有预定义值的特殊字节，用于指示命令的结束。这种方法听起来很有希望。

问题在于我们应该选择哪个值作为终止符。如果你思考这个问题，就会明白做出正确选择有多困难。终止符只有一个字节。它必须是唯一的。因此，我们必须保证发送的任何命令的有效载荷中都不包含相同的值。坐标的范围可以是 0x00 到 0x7F。这听起来不错，但键码可以是 0x00 到 0xFF 之间的任何值。因此，我们无法选择可靠的终止符字符。

第 5 章 额外技巧

另一种方法是使用 *read* 方法。它读取字节序列。如果控制脚本在发送每条命令后都进行延迟，这种方法可以奏效。那么，



Arduino 应用程序能够区分它们。否则，我们接收到的将是一串命令流，无法确定其边界。因此，这种方法不够可靠，因为点击机器人可以非常快速地模拟操作。

我们可以得出结论，因发送额外字节而产生的开销，是为获得可靠解决方案所付出的代价。在我们的案例中，这种代价是可以接受的。

清单 5-8 中的 *ControlKeyboardMouse.au3* 脚本通过 *keyboard-mouse.ino* Arduino 应用程序模拟键盘和鼠标操作。

***清单 5-8.*** ControlKeyboardMouse.au3 脚本

#include "CommInterface.au3"

func ShowError()

MsgBox(16, "Error", "Error " & @error)

endfunc

func OpenPort()

; 此函数与 ControlKeyboard.au3 脚本中的函数相同

endfunc

func SendArduinoKeyboard($hPort, $modifier, $key)

if $modifier == NULL then

local $command[5] = [0xDC, 0x1, 0xFF, $key, 0xFF]

else

local $command[5] = [0xDC, 0x2, $modifier, $key, 0xFF]

endif

_CommAPI_TransmitString($hPort, StringFromASCIIArray($command, 0,

UBound($command), 1))

if @error then ShowError()

endfunc

func GetX($x)

return (127 * $x / 1366)

endfunc

第 5 章 额外技术

func GetY($y)

return (127 * $y / 768)

endfunc

func SendArduinoMouse($hPort, $x, $y, $button)

local $command[5] = [0xDC, 0x3, GetX($x), GetY($y), $button]

_CommAPI_TransmitString($hPort, StringFromASCIIArray($command, 0,

UBound($command), 1))

if @error then ShowError()

endfunc

func ClosePort($hPort)

_CommAPI_ClosePort($hPort)

if @error then ShowError()

endfunc

$hPort = OpenPort()

$hWnd = WinGetHandle("[CLASS:MSPaintApp]")

WinActivate($hWnd)

Sleep(200)

SendArduinoMouse($hPort, 250, 300, 1)

Sleep(1000)

$hWnd = WinGetHandle("[CLASS:Notepad]")

WinActivate($hWnd)

Sleep(200)

SendArduinoKeyboard($hPort, Null, 0x54) ; T

SendArduinoKeyboard($hPort, Null, 0x65) ; e

SendArduinoKeyboard($hPort, Null, 0x73) ; s

SendArduinoKeyboard($hPort, Null, 0x74) ; t

Sleep(1000)

SendArduinoKeyboard($hPort, 0x82, 0xB3) ; Alt+Tab

ClosePort($hPort)

第 5 章 额外技术

这里，我们实现了两个独立的函数，用于向 Arduino 板发送命令。*SendArduinoKeyboard* 函数发送模拟按键操作的命令。其算法与 *ControlKeyboardCombo.au3* 脚本中的 *SendArduino* 函数相同。不过，现在的命令格式有所不同。我们有了第二个字节作为操作码，以及第五个字节用于将命令长度填充到所需大小。此外，如果不需要按键修饰符，我们会在第三个字节传输 0xFF 值。

*SendArduinoMouse* 函数发送模拟鼠标点击的命令。我们为其添加了第二个字节作为操作码。

要测试 *ControlKeyboardMouse.au3* 脚本，您需要执行以下步骤：1. 将 *keyboard-mouse.ino* 应用程序上传到 Arduino 板。

2. 启动画图应用程序。

3. 启动记事本应用程序。

4. 启动控制脚本。

该脚本依次模拟三个操作：

1. 在画图窗口中点击鼠标。

2. 在记事本窗口中输入字符串“Test”。

3. 使用 Alt+Tab 按键切换窗口。

这里有一个问题：为什么我们在按键命令中使用 0xFF 字节而不是 0x0 进行填充？限制来自于 AutoIt 的 *StringFromASCIIArray* 函数。它将输入 ASCII 数组中的 0x0 字节视为结果字符串的结束符。

因此，我们的命令不应包含零字节。

**输入设备模拟总结**

我们探讨了使用 Arduino 板模拟键盘和鼠标设备的技术。AutoIt 脚本可以控制该板并命令其模拟用户操作。

您可以将 AutoIt 的像素分析功能与设备模拟结合起来。这使您能够开发高级游戏机器人。它们可以绕过一些基于检查键盘状态的防点击器保护方法。

第 5 章 额外技术

**操作系统级拦截数据**

我们探讨了一种读取游戏进程内存并从



然而，如果游戏具有强大的保护机制，这种方法可能难以实施。

在这种情况下，你可以应用一种修改操作系统库的技术。它允许你将观察点从游戏进程内存转移到 WinAPI 侧，而 WinAPI 侧不受游戏开发者控制，也无法被他们保护。

**操作系统级拦截数据工具**

本章我们将使用 WinAPI 函数。C++ 语言是完成此任务的最佳选择。我们将使用 Visual Studio Community IDE 来编译示例。你可以在第 3 章找到关于此 IDE 的更多详细信息。

有几个开源解决方案可以帮助我们挂钩 WinAPI 调用。

第一个解决方案是 **DLL Wrapper Generator**（[m4v3n.wordpress.com/](http://m4v3n.wordpress.com/2012/08/08/dll-wrapper-generator)
[2012/08/08/dll-wrapper-generator](http://m4v3n.wordpress.com/2012/08/08/dll-wrapper-generator)）。我们将使用它来创建代理 DLL。

以下是安装该生成器的步骤：

1.  从 GitHub 项目页面下载脚本：
    [github.com/mavenlin/Dll_Wrapper_Gen/archive/master.zip](http://github.com/mavenlin/Dll_Wrapper_Gen/archive/master.zip)

2.  下载并安装 P[ython 2.7 (www.python.org/downloads](http://www.python.org/downloads))。

第二个解决方案是 **Deviare** 开源挂钩框架（[www.nektra.com/](http://www.nektra.com/products/deviare-api-hook-windows)
[products/deviare-api-hook-windows](http://www.nektra.com/products/deviare-api-hook-windows)）。

以下是安装步骤：

1.  下载最新版本的发布二进[制文件 (github.com/](http://github.com/nektra/Deviare2/releases/download/v2.8.0/Deviare.2.8.0.zip)
    [nektra/Deviare2/releases/download/v2.8.0/Deviare.2.8.0.zip](http://github.com/nektra/Deviare2/releases/download/v2.8.0/Deviare.2.8.0.zip))。

2.  下载最新版本的源代码（[github.com/](http://github.com/nektra/Deviare2/archive/v2.8.0.zip)
    [nektra/Deviare2/archive/v2.8.0.zip](http://github.com/nektra/Deviare2/archive/v2.8.0.zip)）。

3.  将两个压缩包解压到两个不同的目录中。

你可以在 GitHub 项[目 (github.com/](http://github.com/nektra/Deviare2/releases)
[nektra/Deviare2/releases](http://github.com/nektra/Deviare2/releases)) 中找到所有可用的 Deviare 版本列表。请确保你的二进制文件和源代码版本匹配。

第 5 章 额外技术

**测试应用程序**

我们需要一个测试应用程序来探讨 WinAPI 调用挂钩技术。我建议重用我们在第 3 章的“保护方法”部分实现的应用程序。

不过，它需要稍作修改。清单 5-9 演示了这一点。

***清单 5-9.*** TestApplication.cpp 应用程序

#include <stdio.h>

#include <stdint.h>

#include <windows.h>

#include <string>

static const uint16_t MAX_LIFE = 20;

volatile uint16_t gLife = MAX_LIFE;

int main()

{

SHORT result = 0;

while (gLife > 0)

{

result = GetAsyncKeyState(0x31);

if (result != 0xFFFF8001)

--gLife;

else

++gLife;

std::string str(gLife, '#');

TextOutA(GetDC(NULL), 0, 0, str.c_str(), str.size());

printf("life = %u\n", gLife);

Sleep(1000);

}

printf("stop\n");

return 0;

}

你可以构建 *TestApplication.cpp* 的 32 位版本并启动它。

第 5 章 额外技术

总体算法保持不变。如果未按下“1”键，我们每秒递减 *gLife* 变量；否则，递增该变量。新功能是 *TextOutA* WinAPI 调用。它在屏幕左上角打印井号符号。

符号的数量与当前的 *gLife* 值相匹配。

我们为什么要更改输出函数？我们当前的目标是挂钩 WinAPI 调用。

之前，我们使用了 *printf* 函数，该函数并非由 WinAPI 提供，而是由 C 运行时库提供，因此它并不是演示挂钩技术的好例子。现在，我们可以通过挂钩 *TextOutA* 调用来捕获 *gLife* 值。该函数的最后一个参数与之匹配。



如果你查阅 WinAPI 文档，会发现 *gdi32.dll* 库提供了 *TextOutA* 函数。请记住这个事实，这对我们的研究至关重要。

**DLL 导入**

在考虑 WinAPI 钩子技术之前，我们应该先了解应用程序如何与 DLL 库交互。

当我们启动一个应用程序时，Windows 加载器会将可执行文件读入进程内存。典型的 Windows 可执行文件采用 **PE** 格式。这是文件头的标准格式，其中包含启动可执行代码所需的信息。

所需 DLL 的列表就是该信息的一部分。

Windows 加载器的下一步是在磁盘上搜索所有所需 DLL 的文件。它也会将这些文件读入进程内存。现在我们面临一个问题。当加载器读取 DLL 模块时，会将其放置在随机地址上。这是因为地址空间布局随机化（ASLR）机制（[blogs.technet.microsoft.](http://blogs.technet.microsoft.com/askperf/2008/02/06/ws2008-dynamic-link-library-loader-and-address-space-load-randomization)

[com/askperf/2008/02/06/ws2008-dynamic-link-library-loader-and-address-space- load-](http://blogs.technet.microsoft.com/askperf/2008/02/06/ws2008-dynamic-link-library-loader-and-address-space-load-randomization)

[randomization](http://blogs.technet.microsoft.com/askperf/2008/02/06/ws2008-dynamic-link-library-loader-and-address-space-load-randomization)）所致，该机制使 Windows 能够抵御某些类型的恶意软件。因此，编译器无法在可执行模块中对所调用 DLL 函数的地址进行硬编码。

**导入表**解决了这个问题（[sandsprite.com/CodeStuff/Understanding_](http://sandsprite.com/CodeStuff/Understanding_imports.html)

[imports.html](http://sandsprite.com/CodeStuff/Understanding_imports.html)）。导入表和**Thunk 表**之间存在一些混淆。让我们详细探讨一下。

导入表的每个元素对应一个所需的 DLL 模块。该元素包含模块名称、*OriginalFirstThunk* 和 *FirstThunk* 指针。*OriginalFirstThunk* 指向包含导入函数序号和名称的数组的第一个元素。*FirstThunk* 指向数组（也称为**导入地址表**或 IAT）的第一个元素。Windows 加载器在加载 DLL 时，会用导入函数的实际地址覆盖此数组。混淆之处在于，这两个被考虑的数组都不包含我们称之为 **thunk** 的内容。Thunk 是一个子程序，用于向另一个子程序注入额外的计算。你可以在文章 [ntcore.com/files/inject2it.htm.](http://ntcore.com/files/inject2it.htm) 中找到关于 *OriginalFirstThunk* 和 *FirstThunk* 指针的更多详细信息。

导入表是 PE 头的一部分。它包含关于导入 DLL 的常量元信息。该表与 PE 头一起占据进程内存的只读段。Thunk 表（也称为**跳转表**）是可执行代码的一部分。它包含用于将控制权转移到导入函数的 *JMP* 指令。该表与应用程序代码一起占据 *.text* 段（该段可读且可执行）。导入地址表占据具有读写权限的 *.idata* 段。*.idata* 段还包含一个可通过 *OriginalFirstThunk* 指针访问的数组。如你所见，这三个表占据不同的段。

某些编译器生成的代码不使用 Thunk 表。这样可以省去一次额外的跳转。因此，我们得到的代码在运行时略微优化了一些。

MinGW 编译器生成的代码会使用 Thunk 表。图 5-1 展示了在这种情况下应用程序如何调用 *TextOutA*。

***图 5-1.** 从 MinGW 编译的应用程序中调用 TextOutA*

Chapter 5 extra teChniques

调用过程按以下步骤进行：



1. CPU 执行 *CALL* 指令。它将返回地址压入堆栈，并将控制权传递给地址为 40839C 的 Thunk 表元素。

2. Thunk 表元素仅包含 *JMP* 指令。该指令将控制权转移到 gdi32 模块的 *TextOutA* 函数。它使用导入地址表的一条记录来获取该函数的实际地址。我们可以通过指向 *.idata* 段的 DS 段来访问该表。以下是导入地址表记录地址的计算示例：

DS + 0x278 = 0x422000 + 0x278 = 0x422278

3. CPU 执行 *TextOutA* 函数。该函数以 *RETN* 指令结束。它将控制权交还给 EXE 模块中 *CALL* 指令之后的下一条指令。CPU 知道这条指令的地址，因为它已将返回地址压入堆栈。

Visual C++ 编译器生成的代码没有 Thunk 表。图 5-2 展示了这种情况下的 *TextOutA* 调用。

调用过程如下：

1. CPU 执行 *CALL* 指令。我们直接从导入地址表记录中获取 *TextOutA* 函数的地址。
2. CPU 执行 *TextOutA* 函数。然后 *RETN* 指令将控制权交还给 EXE 模块。

![](img/index-311_1.jpg)

第 5 章 额外技术

***图 5-2.** 来自 Visual C++ 编译应用程序的 TextOutA 调用* **API 钩取技术**

游戏应用程序通过系统 DLL 与 Windows 交互。例如，DLL 可以在游戏窗口中打印文本。因此，如果我们钩取执行此操作的函数调用，就能获知该文本。这种方法让我们联想到输出设备捕获。不过，现在我们是在数据到达设备之前获取它们。其中一些数据（例如图片、文本、声音）保存着游戏对象的状态。

如果你启动 API Monitor 工具（我们在第 2 章中介绍过），就能体会到 API 钩取的工作原理。该工具会在“摘要”子窗口中打印被监控应用程序中被钩取的调用。我们可以实现一个行为类似的机器人。机器人不应打印被钩取的调用，而应模拟玩家操作。

现在，我们将通过示例来介绍最常见的 API 钩取技术。

**代理 DLL**

钩取 WinAPI 调用的第一种方法是替换 Windows 库。我们可以准备一个 DLL，从 Windows 加载器的角度来看，它看起来与原始库一模一样。

因此，在应用程序启动期间，它会将该库加载到进程内存中。然后，游戏进程与这个伪造 DLL 的交互方式与原始 DLL 完全相同。

这种方法允许我们在游戏进程每次调用被替换的 WinAPI 库中的任何函数时执行我们的代码。这些伪造的库被称为**代理 DLL**。

![](img/index-312_1.png)

第 5 章 额外技术

大多数情况下，我们只想钩取几个特定的 WinAPI 调用。被替换库的其他所有函数对我们来说并不重要。此外，你还应记住一个重要要求：游戏进程与代理 DLL 的交互方式应与原始库完全相同。这两个原因促使我们想到，代理 DLL 应将函数调用路由到原始库。

当进程调用代理 DLL 时，我们可以执行我们的代码。它可以模拟玩家操作或收集游戏对象的状态。当这段代码执行完毕后，我们应始终调用进程请求执行的原始 WinAPI 函数。否则，进程会崩溃（最好情况）或进入不一致状态（最坏情况）。

因此，如果我们不想钩取某个 WinAPI 函数，就应该为其创建一个简单的包装器。该包装器将调用路由到原始 Windows 库。这意味着我们也需要将该库加载到进程内存中。否则，我们的包装器无法调用真正的 WinAPI 函数。

图 5-3 展示了当我们应用代理 DLL 技术时，进程如何调用 *TextOutA* WinAPI 函数。



***图 5-3.** 通过代理 DLL 调用 TextOutA*

该调用按以下步骤进行：

1.  Windows 加载器会加载代理 DLL，而非原始的 *gdi32.dll* 库。加载器会将代理 DLL 所导出函数的地址写入 EXE 模块的导入地址表中。

2.  当 EXE 模块代码执行到 *CALL* 指令时，CPU 会使用导入地址表中的记录来获取实际的函数地址。此时，该记录包含的是来自代理 DLL 的函数地址。因此，*CALL* 指令会将控制权转移给代理 DLL 模块。

第 5 章 额外技术

3.  代理 DLL 模块的转换表（Thunk Table）从 *CALL* 指令处接收控制权。代理 DLL 所导出函数的地址与该表中的转换（thunk）一一对应。

4.  转换中的 *JMP* 指令将控制权传递给 *TextOutA* WinAPI 函数的包装器。该包装器位于代理 DLL 模块中，其中包含我们机器人的代码。

5.  当包装器代码执行完毕后，包装器函数中的 *CALL* 指令会将控制权传递给 gdi32 模块中原始的 *TextOutA* 函数。

6.  包装器执行完毕后，它会调用原始的 *TextOutA* 函数。当该函数执行完毕后，*RETN* 指令会将控制权交还给包装器函数。

7.  包装器末尾的 *RETN* 指令会将控制权交还给 EXE 模块。

这里有一个问题：代理 DLL 如何知道 gdi32 模块导出的函数的实际地址？我们不能要求 Windows 加载器去收集这些地址，因为它会认为代理 DLL 就是真正的 gdi32 模块。而且，我们正是要以这种方式来迷惑加载器。让我们详细探讨这个问题。

所有 Windows 系统库在磁盘驱动器上都有特定的预定义路径。加载器知道这些路径，并会在这些路径中搜索所需的 DLL。加载器首先搜索的位置是已启动应用程序的目录。如果所需的 DLL 不在那里，则会使用预定义的系统路径。

我们该如何做才能迷惑 Windows 加载器的 DLL 搜索机制呢？我们不能直接替换 Windows 目录中的系统库，因为所有操作系统服务都在使用它。这样做可能会导致整个系统崩溃。然而，我们可以强制加载器首先在应用程序目录中搜索所需的库。这样，我们就加载了代理 DLL。

现在，我们遇到了第二个问题：如何加载原始库。我们可以在代理 DLL 中手动解决这个任务。这可以通过 *LoadLibrary* WinAPI 函数来实现。当我们加载库时，需要知道其导出函数的实际地址。*GetProcAddress* WinAPI 函数可以解决这个问题。因此，WinAPI 提供了我们所需的一切。

第 5 章 额外技术

当我们使用代理 DLL 来挂钩 WinAPI 调用时，会获得以下优势：

•   使用现有的开源工具生成代理 DLL 是一项简单的任务。

•   我们仅为特定的应用程序替换 Windows 库。所有其他已启动的应用程序仍然使用原始库。

•   针对这种方法保护应用程序是很困难的。

以下是使用代理 DLL 的缺点：

•   你不能替换某些核心的 Windows 库（例如 *kernel32.dll*）。出现此限制是因为 *LoadLibrary* 和 *GetProcAddress* 函数都是由 *kernel32.dll* 提供的。在代理 DLL 加载原始库时，它们必须可用。

•   为某些 WinAPI 函数编写包装器很困难，因为它们没有文档记录。

**代理 DLL 示例**

现在，我们将实现一个使用代理 DLL 技术的简单机器人。它会保持 *gLife* 变量的值大于 10。如果该值低于 10，机器人会模拟按下“1”键。我们将把机器人的算法嵌入到代理 DLL 内部。因此，我们现在将考虑制作此 DLL 的步骤。

第一步是生成包含 WinAPI 函数包装器的库的源代码。DLL Wrapper Generator 脚本可以解决此任务。



请按照以下步骤使用生成器：

1.  将 *gdi32.dll* 库的 32 位版本复制到生成器脚本所在的目录中。
    如果你使用的是 32 位 Windows 版本，可以在 *C:\Windows\system32* 路径下找到该库。
    否则，它位于 *C:\Windows\SysWOW64* 中。

2.  启动 *cmd.exe* 命令提示符应用程序。

3.  通过命令行启动生成器脚本：

    python Generate_Wrapper.py gdi32.dll

第 5 章 额外技巧

脚本运行完毕后，你将获得一个包含生成的包装函数的 Visual Studio 项目。生成器会将该项目放置在 *gdi32* 子目录中。

我们使用 32 位代理 DLL 和 32 位测试应用程序，以避免版本混淆。

第二步是在生成的代理 DLL 中实现机器人算法。
为此，我们需要对库进行以下更改：

1.  打开 gdi32 Visual Studio 项目，并在“升级 VC++ 编译器和库”对话框中点击“确定”。然后 Visual Studio 会根据新版本更新项目格式。

2.  在 *gdi32.cpp* 源文件中修正原始 *gdi32.dll* 库的路径。你可以在第 10 行找到这个路径：

    mHinstDLL = LoadLibrary( "ori_gdi32.dll" );

    你需要指定你为 DLL 包装生成器脚本获取 *gdi32.dll* 库的路径。对于 64 位 Windows，它看起来像这样：

    mHinstDLL = LoadLibrary( "C:\\Windows\\SysWOW64\\gdi32.dll" );

3.  将 *TextOutA* 函数的包装替换为清单 5-10 中的实现。

***清单 5-10.*** TextOutA 函数的包装

extern "C" BOOL __stdcall TextOutA_wrapper(

_In_ HDC hdc,

_In_ int nXStart,

_In_ int nYStart,

_In_ LPCSTR lpString,

_In_ int cchString

)

{

第 5 章 额外技巧

if (cchString < 10)

{

INPUT Input = { 0 };

Input.type = INPUT_KEYBOARD;

Input.ki.wVk = '1';

SendInput(1, &Input, sizeof(INPUT));

}

typedef BOOL(__stdcall *pS)(HDC, int, int, LPCTSTR, int);

pS pps = (pS)mProcs[696];

return pps(hdc, nXStart, nYStart, lpString, cchString);

}

本书提供了 *gdi32.cpp* 源文件的完整版本。

让我们回顾一下调用 *TextOutA* 函数的 *TestApplication.cpp* 文件的代码。这有助于我们更好地理解 *TextOutA_wrapper* 的实现。

这是测试应用程序中对 *TextOutA* 的调用：

std::string str(gLife, '#');

TextOutA(GetDC(NULL), 0, 0, str.c_str(), str.size());

打印字符串的长度等于 *gLife* 变量。我们在 *TextOutA_wrapper* 的最后一个参数中接收这个长度（参见清单 5-10）。该参数名为 *cchString*。

我们将其值与 10 进行比较。如果比较失败，我们通过 *SendInput* WinAPI 函数模拟一次按键。至此，机器人算法完成。接下来，我们调用原始的 *TextOutA* 函数。为此，我们使用 *mProcs* 数组，该数组包含指向原始 *gdi32.dll* 库所有函数的指针。当代理 DLL 被加载时，我们在 *DllMain* 函数中填充这个数组。

我们如何获取 *mProcs* 数组的索引 696 来调用 *TextOutA* 函数？让我们看看 DLL 包装生成器为我们创建的 *TextOutA_wrapper*：extern "C" __declspec(naked) void TextOutA_wrapper(){__asm{jmp

mProcs[696*4]}}

你可以看到这里出现了数字 696。然而，原始包装器使用的是 *mProcs* 数组的 696*4 索引。

第 5 章 额外技巧

为什么我们决定去掉乘数“4”？这是因为在汇编器中，任何数组都被表示为字节数组。同时，*mProcs* 数组的每个元素都是一个指向函数的指针。对于 32 位架构，指针的大小是四个字节（或 32 位）。因此，如果我们想访问索引为 696 的函数指针，我们应该将这个索引乘以四。C++ 语言知道 *mProcs* 数组元素的类型。当我们从 C++ 访问这个数组时，我们可以使用实际的索引 696。

我们的代理 DLL 库几乎完成了。最后一步是准备使用它的环境。



您应执行以下操作：

1.  构建代理 DLL 的 32 位版本。

2.  将名为 `gdi32.dll` 的代理 DLL 复制到 *TestApplication.exe* 可执行文件所在的目录。

3.  将原始的 *gdi32.dll* 系统库添加到 *ExcludeFromKnownDLL* 注册表项中。您可以使用标准的 *regedit* 应用程序来完成此操作。该注册表项的路径如下：

    HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\
    Session Manager\ExcludeFromKnownDlls

4.  重新启动计算机。然后注册表更改生效。

Windows 有一个保护机制（[support.microsoft.com/en-us/help/164501/](http://support.microsoft.com/en-us/help/164501/info-windows-nt-2000-xp-uses-knowndlls-registry-entry-to-find-dlls) [info-windows-nt-2000-xp-uses-knowndlls-registry-entry-to-find-dlls](http://support.microsoft.com/en-us/help/164501/info-windows-nt-2000-xp-uses-knowndlls-registry-entry-to-find-dlls)），用于防止恶意软件替换系统库。该机制在注册表中存储了一个最重要的库列表。因此，Windows 加载器只会从预定义的系统路径加载这些库。但是，有一个特殊的 *ExcludeFromKnownDLL* 注册表项，允许禁用此保护。我们将 *gdi32.dll* 库添加到此排除列表中。这样，加载器会对此库使用标准搜索顺序。它从当前目录开始搜索。因此，将加载代理 DLL 而不是原始库。

现在您可以启动 *TestApplication.exe* 文件。您将在控制台中看到 *gLife* 变量不会低于 10。

第 5 章 额外技巧

**API 修补**

挂钩 WinAPI 调用的第二种方法是修改系统函数。Windows 加载器将 *gdi32.dll* 库（例如）加载到进程内存中。我们可以访问此内存并修补我们想要挂钩的 *gdi32.dll* 模块中的函数。

修补的思路是插入一条汇编指令，将控制权传递给我们的代码。最适合修补函数的位置是其开头。

有几种方法可以覆盖 WinAPI 函数的开头以挂钩它。最常见的方法是插入控制转移汇编指令，例如 *JMP* 或 *CALL*。因此，当游戏进程调用 WinAPI 函数时，添加的 *JMP* 会立即将控制权传递给我们的代码。完成后，我们应该调用原始的 WinAPI 函数来执行其常规工作。但是，我们已经修补了此函数的开头，它已损坏。因此，我们应该先恢复它，然后再调用它。否则，我们会递归调用我们的代码，导致堆栈溢出和游戏进程崩溃。当原始函数完成后，我们应该再次修补其开头。然后我们就可以准备挂钩下一个函数调用。

我们如何修补进程内存中的 WinAPI 函数？我们已经在第 3 章的“暗黑破坏神 2 示例”部分中考虑了更改进程内存的方法。

但是，当我们修改暗黑破坏神 2 进程内存时，它是具有读写权限的数据段。现在我们想要更改一个具有只读权限的代码段。幸运的是，WinAPI 提供了 *VirtualQuery* 和 *VirtualProtect* 函数，它们可以切换段的权限。您可以在互联网上找到它们的使用示例（[forums.codeguru.com/showthread.php?88166-](http://forums.codeguru.com/showthread.php?88166-HOW-TO-WRITE-CODE-SEGMENT-IN-WIN32) [HOW-TO-WRITE-CODE-SEGMENT-IN-WIN32](http://forums.codeguru.com/showthread.php?88166-HOW-TO-WRITE-CODE-SEGMENT-IN-WIN32)）。

还有另一个问题。如果我们想从修补后的 WinAPI 函数将控制权传递给我们的代码，那么这段代码必须被加载到进程内存中。游戏应用程序在启动时不会加载它。因此，我们应该在运行时加载它。怎么做？我们可以应用 DLL 注入技术。您可以在“暗黑破坏神 2 示例”部分找到这些技术示例的链接。

图 5-4 展示了我们如何使用 API 修补技术挂钩 *TextOutA* WinAPI 函数。

![](img/index-319_1.png)

第 5 章 额外技巧

***图 5-4.** 应用 API 修补后的 TextOutA 调用*

调用按以下步骤进行：

1.  我们将我们的 *handler.dll* 模块注入到目标进程中。当我们的代码被加载时，它会修补 *gdi32.dll* 模块中 *TextOutA* WinAPI 函数的开头。

2.  EXE 模块的执行到达 *CALL* 指令。CPU 使用导入地址表来检索 *TextOutA* 函数的地址。然后，*CALL* 指令将控制权传递给 *gdi32.dll* 模块。

3.  由于我们的修补，*TextOutA* 函数的第一条 *JMP* 指令将控制权传递给 *handler.dll* 模块。

4.  *handler.dll* 模块执行我们的代码，然后调用原始的 *TextOutA* 函数。

5.  我们的处理函数末尾的 *RETN* 指令将控制权返回给 EXE 模块。

您可能会注意到 *TextOutA* 函数将控制权返回给我们的处理函数。这是因为我们使用 *CALL* 指令调用它。这就是我们的代码直接返回到 EXE 模块的原因。

当您应用 API 修补技术时，您将获得以下优势：

*   您可以挂钩来自 Windows 核心库（如 *kernel32.dll*）的调用。
*   有几个框架可以自动化底层任务（注入处理模块和修补 WinAPI 函数）。

第 5 章 额外技巧

API 修补方法有几个缺点：

*   任何被挂钩的函数的大小应大于五个字节。否则，我们无法使用 *JMP* 指令修补函数的开头。
*   自行实现此技术很困难。您需要注意避免无限递归调用。
*   此技术对于多线程应用程序不可靠。在处理模块处理完其前一个调用之前，我们无法挂钩目标 WinAPI 函数。这是因为此时函数的开头已被恢复。

**API 修补示例**

现在我们将开发一个使用 API 修补技术的机器人。该机器人的算法与我们考虑代理 DLL 方法时应用的算法相同。我们将为此任务使用 Deviare 挂钩框架。

首先，让我们回顾一下 Deviare 的特性。该框架发行版包含几个示例应用程序。它们演示了 Deviare 的典型用例。有一个名为 **CTest** 的示例应用程序。它挂钩 WinAPI 调用并将它们记录在文本文件中。我们将以此为基础来构建我们的机器人。该应用程序实现了修补 WinAPI 函数和将处理模块加载到目标进程内存的机制。我们所要做的就是将我们机器人的算法添加到此应用程序中。

让我们启动 CTest 和 TestApplication，并检查它们如何协同工作。

您应执行以下步骤：

1.  下载 Deviare 框架的发布二进制文件（[github.com/nektra/Deviare2/](http://github.com/nektra/Deviare2/releases/download/v2.8.0/Deviare.2.8.0.zip) [releases/download/v2.8.0/Deviare.2.8.0.zip](http://github.com/nektra/Deviare2/releases/download/v2.8.0/Deviare.2.8.0.zip)）。将此存档解压到 *deviare-bin* 目录。

2.  将 *TestApplication.exe* 文件复制到 *deviare-bin* 目录。

第 5 章 额外技巧

3.  打开 *deviare-bin* 目录中的 *ctest.hooks.xml* 文件。该文件包含 CTest 应用程序的配置。在这里，我们应该添加我们想要挂钩的 WinAPI 函数。将 *TextOutA* 函数追加到此列表中的 `<hooks>` 和 `</hooks>` 标签之间：

    <hook name="TextOutA">gdi32.dll!TextOutA</hook>

4.  使用以下命令行参数启动 CTest 应用程序：

    CTest.exe exec TestApplication.exe -log=out.txt



*exec* 参数表示 CTest 会启动指定的可执行文件并附加到该进程上。*-log* 参数允许我们指定日志文件。你可以使用标准的 *cmd.exe* Windows 工具来启动带参数的应用程序。

启动后，你会看到两个窗口：CTest 和 TestApplication。*gLife* 变量在 TestApplication 窗口中会逐渐递减至 0。当这种情况发生时，你可以通过按 Ctrl+C 来停止 CTest 应用程序。

*out.txt* 日志文件存储了 TestApplication 执行的所有被挂钩的调用。如果你打开该文件，会发现以下内容：

CNktDvEngine::CreateHook (gdi32.dll!TextOutA) => 00000000

...

21442072: Hook state change [2500]: gdi32.dll!TextOutA -> Activating

...

21442306: LoadLibrary [2500]: C:\Windows\System32\gdi32.dll / Mod=00000003

...

21442852: Hook state change [2500]: gdi32.dll!TextOutA -> Active

这意味着 CTest 修补了 *TextOutA* WinAPI 函数并成功为其安装了一个钩子。你可以向下滚动文件，找到每个被挂钩的 *TextOutA* 调用的详细信息。示例如下：

21442852: Hook called [2500/2816 - 1]: gdi32.dll!TextOutA (PreCall)

[KT:15.600100ms / UT:0.000000ms / CC:42258224]

21442852: Parameters:

HDC hdc [0x002DFA60] "1795229328" (unsigned dword)

long x [0x002DFA64] "0" (signed dword)

long y [0x002DFA68] "0" (signed dword)

Chapter 5 extra teChniques

LPCSTR lpString [0x002DFA6C] "#" (ansi-string)

long c [0x002DFA70] "19" (signed dword)

21442852: Custom parameters:

21442852: Stack trace:

21442852: 1) TestApplication.exe + 0x00014A91

21442852: 2) TestApplication.exe + 0x0001537E

21442852: 3) TestApplication.exe + 0x000151E0

21442852: 4) TestApplication.exe + 0x0001507D

你可以看到 Deviare 检索了函数参数的类型和值信息。这对我们的机器人来说已经足够了。此外，Deviare 还能检测到被挂钩调用的精确时间以及完整的堆栈跟踪。有时我们只想处理来自目标进程特定位置的调用。在这种情况下，堆栈状态可以帮助我们区分正确的调用。

现在我们准备将 CTest 用于我们的目的。我们希望实现以下算法：当我们挂钩 *TextOutA* 调用时，如果 *gLife* 变量低于 10，我们就模拟按下“1”键。

你应该在 Deviare 源码（[github.com/nektra/Deviare2/archive/v2.8.0.zip](http://github.com/nektra/Deviare2/archive/v2.8.0.zip)）中打开 CTest 应用程序的 Visual Studio 项目。其路径为 *Samples\C\Test\CTest.sln*。

*MySpyMgr.cpp* 文件包含了处理被挂钩函数的算法。你应该在该文件中找到 *CMySpyMgr::OnFunctionCalled* 方法。Deviare 在将控制权传递给被挂钩的 WinAPI 函数之前会调用此方法。该方法包含对 *LogPrint* 函数的调用，该函数会将收集到的信息打印到日志文件中。

我们在 *CMySpyMgr::OnFunctionCalled* 方法中实现我们机器人的算法。我建议为此算法创建一个单独的函数，然后从 *CMySpyMgr::OnFunctionCalled* 中调用它。

我们的函数应该处理 *TextOutA* WinAPI 函数的最后一个参数。如你所记，该参数包含一个与 *gLife* 值匹配的字符串长度。

清单 5-11 展示了实现机器人算法的 *ProcessParam* 函数：

***清单 5-11.*** ProcessParam 函数

VOID ProcessParam(__in Deviare2::INktParam *lpParam)

{

CComBSTR cBstrTypeName, cBstrName;

Chapter 5 extra teChniques

lpParam->get_Name(&cBstrName);

unsigned long val = 0;

HRESULT hRes = lpParam->get_ULongVal(&val);

if (FAILED(hRes))

return;

wprintf(L"ProcessParam() - name = %s value = %u\n", (BSTR)cBstrName,

(unsigned int)(val));

if (val < 10)

{

INPUT Input = { 0 };

Input.type = INPUT_KEYBOARD;

Input.ki.wVk = '1';

SendInput( 1, &Input, sizeof( INPUT ) );

}

}

以下是我们的算法步骤：

1. 使用 *get_ULongVal* 方法读取参数值。如果读取失败，我们从 *ProcessParam* 函数返回。



2. 打印参数名称及其值。我们需要此步骤用于
调试。

3. 检查参数值。如果该值
小于 10，则模拟按下“1”键。

现在，我们应该从
*CMySpyMgr::OnFunctionCalled* 方法中添加对 *ProcessParam* 函数的调用。你可以在该方法中找到以下代码行：
```cpp
if (sCmdLineParams.bAsyncCallbacks == FALSE &&
    SUCCEEDED(callInfo->Params(&cParameters)))
{
    LogPrint(L" Parameters:\n");
```

第 5 章 额外技术

你可以在日志文件中找到此“ Parameters:”输出。这意味着 CTest 应用程序在此代码位置分析被钩挂函数的参数。因此，我们应该在此处调用我们的 *ProcessParam* 函数：
```cpp
if (sCmdLineParams.bAsyncCallbacks == FALSE &&
    SUCCEEDED(callInfo->Params(&cParameters)))
{
    if (SUCCEEDED(cParameters->GetAt(4, &cParam)))
        ProcessParam(cParam);
    LogPrint(L" Parameters:\n");
```

我们通过 *if* 条件和 *GetAt* 方法检查所需参数是否存在。如果检查成功，则调用 ProcessParam 函数。

*GetAt* 方法的第一个参数是被钩挂函数的参数编号。

请记住，函数参数的计数从 0 开始。

*GetAt* 的第二个参数是用于存储检索到的参数的对象。你可以在本书的代码包中找到最终的 *MySpyMgr.cpp* 文件。

现在，我们构建 CTest 应用程序的修补版本。你可以在 Deviare 源代码树的 *bin* 目录中找到最终的可执行文件。

以下是同时启动 CTest 和 TestApplication 的步骤：

1. 将最终的 *CTest.exe* 文件复制到 *deviare-bin* 目录。
   正如你所记得的，我们将 Deviare 二进制文件存储在那里。
2. 将 *TestApplication.exe* 文件复制到 *deviare-bin* 目录。
3. 启动 CTest 应用程序：
   ```
   CTest.exe exec TestApplication.exe -log=out.txt
   ```

![](img/index-325_1.png)

第 5 章 额外技术

你将看到 CTest 和 TestApplication 的窗口，如图 5-5 所示。

***图 5-5.** 使用 Deviare 框架进行 API 钩挂*

我们可以在 TestApplication 窗口中监控当前的 *gLife* 值。CTest 控制台打印的值与从被钩挂的 *TextOutA* 函数参数中读取的值相同。如果 *gLife* 变量低于 10，我们的机器人会按下“1”键并增加其值。

第 5 章 额外技术

**操作系统级拦截数据总结**

我们已经研究了两种在操作系统级别捕获游戏数据的强大方法。

它们允许你像分析游戏进程内存一样，获取关于游戏对象状态的精确信息。然而，操作系统级数据捕获有几个优点：

1. 大多数知名的反调试技术在这种情况下
   都无济于事。
2. 为游戏应用程序编写几个 WinAPI 调用的钩子
   比分析其内存要简单得多。
3. 游戏保护系统很难检测到操作系统级的数据捕获。

此外，WinAPI 钩挂可以极大地帮助调试和游戏进程内存分析。
它提供了一些额外的信息，可以证实或反驳你对游戏内部机制的假设。

你可以在这篇文章中了解其他钩挂方法：[www.woodmann.com/](http://www.woodmann.com/yates/SystemHooking/apispy.htm)
[yates/SystemHooking/apispy.htm.](http://www.woodmann.com/yates/SystemHooking/apispy.htm)

**索引**

**A**

Monitor v2, 19
代理 DLL, 302
地址解析协议 (ARP), 215
AutoHotKey 语言, 18
AES 密码, 199
AutoIt 分析函数
AesTest.py 脚本, 264–265
坐标模式, 38
AesUdpReceiver.py 脚本, 266
十六进制表示, 39
AesUdpSender.py 脚本, 265
像素变化, 42
方法, 267
编程语言, 18



暴力破解攻击, 266

特定像素, 38

PyCrypto 和 PyCryptodome

StretchBlt 函数, 44

库, 264

应用程序编程接口 (API)

钩子技术

**B**

API 修补

机器人

优势, 310

社区分类, 7

算法, 314

比较

CTest 和 TestApplication, 311, 315

社区与开发者, 13

Deviare 框架, 316

编译器执行, 14

劣势, 311

游戏内, 13

GetAt 方法, 315

输入设备, 15

MySpyMgr.cpp 文件, 313

内存, 14

out.txt 日志文件, 312

网络, 14

ProcessParam 函数, 313, 315

操作系统库, 15

步骤, 310

游戏外, 13

TextOutA WinAPI

输出设备, 14

函数, 309, 312

参数, 13

VirtualQuery 和 VirtualProtect

数据嵌入, 12

函数, 309

开发者分类, 9

WinAPI, 309

游戏应用, 3

监控工具, 302

游戏内机器人, 7

© Ilya Shpigor 2018

I. Shpigor, *实用视频游戏机器人*, [`doi.org/10.1007/978-1-4842-3736-6`](https://doi.org/10.1007/978-1-4842-3736-6)

索引

机器人 ( *续*.)

步骤, 70

游戏外机器人, 8

测试应用, 71

目的

CloseHandle 函数

作弊与外挂, 2

DebugBreak, 185

死亡竞赛, 1

调试器检测, 184](#index_split_002.html#p195)

FPS 游戏, 1

演示, 185

MMORPG 游戏, 2

try-except 语句, 185–186

视频游戏演变, 1

ColorPix, 19

类型, 7

CreateProcess 函数

算法, 189

**C**

进程间通信, 190](#index_split_002.html#p201)

父进程与子进程, 188

Cheat Engine, 97

可能性, 186

密码块链接 (CBC), 261

SelfDebugging.cpp 应用, 187

点击类机器人

密码系统, 252

开发者工具

分析工具, 19

API 钩子, 19

**D**

图像处理

数据加密标准 (DES), 259

方法, 17–18

调试器, 96

编程语言, 18

设备相关位图 (DDB), 37](#index_split_000.html#p48)

源代码编辑器, 19

设备无关位图 (DIB), 44

嵌入式系统 ( *参见* 嵌入式

暗黑破坏神 2 游戏

系统/操作系统)

机器人实现, 160

天堂 2 ( *参见* 天堂 2 游戏)

AutohpBot.cpp 源文件, 166

输出设备捕获

角色对象, 161

AutoIt, 38



详情，160

FastFind 库，46

游戏进程，160

GDI 窗口，36

GetForegroundWindow，161

ImageSearch 库，54

GetWindowThreadProcessId

输出，56

函数，161

保护系统

生命值参数，164

动作，72

IsArrayMatch 函数，164

算法，94

PostMessage 函数，166

客户端部分，70

ScanSegments 函数，163–164

键盘状态检查，89

机器人概述，145

进程扫描器，81

优点与缺点，170

服务器端部分，70

方法，168

索引

文章，169

**F**

热键面板，167

FastFind 库，18

keyIndex 变量，168

AutoIt 脚本，46

进程内存，168

C++ 应用程序，47

UsePotion 函数，169

显式库链接，48

WriteWord 函数，169

FFBestSpot.au3 脚本，50

游戏窗口，142–143

FFLocalizeChanges.au3 脚本，51–52

内存分析，146

FFLocalizeChanges 函数，53

人工产物，147

FFSnapShot 函数，53

经验值，147

隐式库链接，48

对象，154

MMORPG 游戏《天堂 2》，49

参数，146

（FFBestSpot 函数的）参数，50

体力值，147

窗口模式，146

截图，49

玩家参数窗口，144

脚本，52

PostMessage 函数，168

快照抽象，52

自主访问控制列表 (DACL)，197

test.cpp 源文件，47

第一人称射击 (FPS) 游戏，1

动态链接库 (DLL)，99

**G**

**E**

游戏应用程序

嵌入式系统/操作系统

算法，5

硬件抽象层 (HAL)，22

客户端应用程序，4

高级子程序，22

客户端-服务器架构，5

内核，22

计算进程，3

键盘击键模拟，23

（游戏的）要素，3

活动窗口，23

输入设备，4

AutoIt 函数，25

内存沙盒，3

非活动窗口，28

操作系统，3

鼠标模拟

输出设备，5

活动窗口，32

单模式，6

非活动窗口，34

图形设备接口 (GDI)

原生 API，22

位图，37



模拟操作，36

概念, 36

Win32 应用程序，22

设备上下文, 36

通过图形对象和系统 API 访问 Windows 资源, 21

设备，37

索引

**H**

调试器, 96

暗黑破坏神 2（*参见* 暗黑破坏神 2 游戏）

硬件抽象层 (HAL)，22

内存分析工具, 97

堆访问，139

进程内存分析

CreateToolhelp32Snapshot，140

基址, 99

Heap32ListFirst, 140

32 位应用程序，107

Heap32ListNext, 140

64 位应用程序，113

HeapTraverse.cpp 应用程序，140

块/段, 99

ListProcessHeaps 函数，141

组件，98

HeapMemView 免费软件, 97

控制流，106

人机接口设备 (HID)，278

堆段，100

超文本传输协议

已启动进程（结束），104

(HTTP)，221

布局, 100

线性地址, 106

**I, J**

机器码，97

ImageSearch 库, 18

内存映射, 103

AutoIt 脚本, 54

内存分段模型，106

ImageSearch 函数，55

OllyDbg 和 WinDbg

Notepad 图标，54

调试器，117

Search.au3 脚本，54

概述，97

步骤，55

进程地址空间, 102

游戏内机器人

随机存取存储器，98

访问

真实进程，105

当前进程, 125

运行时，98

堆访问, 139

段和描述，101

打开进程, 117

栈段，100

读写操作, 121

静态库，99

目标进程，133

线程，99

TEB 和 PEB 访问, 124

类型系统编码, 98

反机器人方法

变量偏移，106

AES 密码, 199

变量搜索算法, 106

正确性检查，204

编程语言, 95

CheckHash 函数，206

保护方法

哈希，204

反机器人方法，197

隐藏游戏数据, 197

CloseHandle, 184

保护算法, 197

CreateProcess，186

安全描述符, 197

IsDebuggerPresent，178

XOR 密码，198

寄存器操作, 190

索引

测试应用程序，171

IDE, 276

使用，171

安装过程, 276

寄存器操作

键盘



BeingDebugged.cpp 应用程序，193

应用程序与脚本, 277

通过检查寄存器进行调试, 191

架构, 276–277

__forceinline 关键字，192

Arduino 开发板，277

内联汇编器, 190

CommAPI 文件, 279

Int3.cpp 文件, 197

ControlKeyboard.au3 脚本，279

IsDebug 函数，196

HID 兼容协议，278

IsDebuggerPresent

keyboard.ino 应用程序，277

函数，190–191, 195

loop 函数，278](#index_split_003.html#p287)

OllyDbg，194

OpenPort 函数，281

预处理器宏, 193

脚本, 281

测试应用程序

SendArduino 函数，282

算法，172

修饰键

分析，173

字节, 283

机器人动作，175

ControlKeyboardCombo.au3

主函数，174](#index_split_001.html#p185)

脚本, 284

内存映射, 175

keyboard-combo.ino 应用程序，282

物理存储，178

loop 函数，284](#index_split_003.html#p293)

段标志, 177

鼠标设备

SimpleBot.cpp 应用程序，175

Arduino IDE 版本，285

步骤, 173

ControlMouse.au3 脚本，289

TestApplication.cpp 代码，172

当前光标位置，285](#index_split_003.html#p294)

工具, 95

描述符, 286

初始化向量 (IV), 261

公式符号, 288

输入设备模拟

_hidReportDescriptor 数组，286

驱动程序目录，275–276

loop 函数，288](#index_split_003.html#p297)

模拟键盘和鼠标

Mouse.cpp 文件，286

动作代码，291

mouse.ino 应用程序，286

ControlKeyboardMouse.au3

工具, 275

脚本, 294, 296

互联网协议

keyboard-mouse.ino 应用程序，291

通信任务

readBytes 方法，293

ARP 工具, 215

readBytesUntil 方法，293

本地网络, 215

read 方法，294

MAC 地址，214

SendArduinoMouse 函数，296

网络主机，213

硬件特性, 275

网络数据包, 213, 216

索引

互联网协议（续）

参数, 224

网络交换机, 214

Python 脚本，222

OSI 模型，217

settimeout 方法，225

端口，216

TestTcpReceiver.py 脚本，223

协议含义，215

TestTcpSender.py 脚本，222,

路由器/网关，215

224–225

协议栈，216



UDP 连接，233

无线连接（WiFi），216

算法，233

NetChess（*参见* NetChess 应用程序）

字节, 235

数据包分析，221

recv 方法，234

数据包捕获

settimeout 方法，234

活动网络适配器，226

TestUdpReceiver.py 脚本, 234–235

捕获数据包, 230

IsDebuggerPresent 函数

显示过滤器表达式对话框, 228

算法, 180

步骤, 226, 232

汇编对话框，182

TCP 数据包，231

二进制文件，183

测试应用程序，227

CheckRemoteDebuggerPresent

TestTcpSender.py 脚本，230

函数，184

三次握手, 229

EAX 对话框修改, 181

TCP/IP 协议栈

JE 指令, 182

瑟夫，文顿，217

JNE 指令, 183

以太网, 220

OllyDbg 插件，183

分片，220

OllyDumpEx，183

互联网层，220

源代码, 178

IPv4 协议，220

步骤，181

卡恩，罗伯特, 217

WinAPI 函数, 179](#index_split_002.html#p190)

层, 218

OSI 模型, 218

**K**

最顶层, 221

传输层, 220

内核内存, 102

用户数据报协议, 220

Wireshark 窗口，219

**L**

测试应用程序

《天堂 2》游戏

算法，221–222

优势, 69

IPv4 和 TCP 协议，224

盲挂机机器人

listen 方法，224

BlindBot.au3 脚本，60

回环接口，225

BlindBotFunc.au3 脚本, 62

网络套接字, 222

热键，60

索引

快捷方式面板, 59](#index_split_000.html#p70)

优势, 251

/target 命令，61

机器人实现，247

while 循环，61

机器人概述, 239

机器人实现，58

客户端配置对话框, 237

算法，58

连接确认，238

盲挂机机器人, 59

服务器与客户端，236

带条件的机器人，63

服务器配置对话框, 237

改进，67

StartGameBot.py 脚本, 247

带条件的机器人

步骤，236

AnalysisBot.au3 脚本, 65

流量分析，239

攻击函数，66

窗口, 235–236

FFBestSpot 函数，63

IsTargetExist 函数, 64](#index_split_000.html#p75)

**O**

LogWrite 函数，63

SelectTarget 函数, 66



OllyDbg 调试器, 96

跟踪, 63

开放系统互连 (OSI)

缺点, 69

模型, 217

耕种, 56

操作系统 (OS), *参见* 嵌入式

改进

系统/操作系统

攻击性怪物, 67

最优非对称加密填充

攻击与移动函数, 68

(OAEP), 269

IsTargetExist 函数, 69

操作系统级拦截数据, 297

伪随机数, 69

优点, 317

SelectTarget 函数, 67

Deviare, 297

接口, 57

DLL 导入, 299

概述, 56

DLL 包装器生成器, 297

Rpg-Club 服务器, 58

测试应用程序, 298

工具, 297

游戏外挂

**M**

互联网协议 ( *参见* 互联网

大型多人在线角色扮演

协议)

游戏 (MMORPG), 1

加密库, 209

安装变体, 211

**N**

模块, 209

PyCryptodome 库, 210

NetChess 应用程序

PyCrypto 库, 210

接受对话框, 238

网络分析器, 211

优点和缺点, 251

保护方法, 252

索引

游戏外挂 ( *续*.)

OllyDbg 调试器, 110

AES 密码, 264

进程列表对话框, 108

加密系统, 252

段, 110

解密, 255

阶段, 108

检测, 273

减法, 112

加密, 252, 255

TEB 转储, 113

RSA 密码, 267

64 位应用程序

测试应用程序, 253

附加到进程对话框, 115

TestStringUdpSender.py 脚本, 253

内存映射, 116

三重 DES 密码, 259

资源监视器进程, 117

XOR 密码, 254

WinDbg, 114

XorCrack.py 脚本, 258

窗口 (资源监视器), 114

XorTest.py 脚本, 255

组件, 98

XorUdpReceiver.py 脚本, 256

当前进程

XorUdpSender.py 脚本, 256

编译器内建函数, 127

Python 语言, 209

描述符表, 126

工具, 209

GetTeb 函数, 125, 127

Windows 配置, 211–212

NtCurrentTeb 函数, 129

ntdll.lib 文件, 132

**P, Q**

NtQueryInformationThread, 130

NT_TIB 结构, 128

进程环境块 (PEB), 102

便携版本, 128

进程标识符 (PID), 117

pragma 指令, 132

进程内存



受保护处理器模式, 126

访问

段寻址, 126

当前进程, 125

TEB 结构, 126

堆访问, 139

WinAPI 函数, 131

打开进程, 117–121

winternal.h 头文件, 126

读写操作, 121

堆段, 100

目标进程算法, 118, 133

已启动进程（结束）, 104

TEB 和 PEB 访问, 124

机器码, 97

基址, 99

内存块/段, 99

32 位应用程序

OllyDbg 和 WinDbg 调试器, 117

算法, 112

概述, 97

Cheat Engine 扫描器, 108

进程地址空间, 102

Cheat Engine 窗口, 109

随机存取存储器, 98

ColorPix 窗口, 107

真实进程, 105

内存映射, 111

运行时, 98

索引

段与描述, 101

ScanProcess 函数, 86

栈段, 100

SimpleBot.ahk 脚本, 83

静态库, 99

SimpleBot.au3 脚本, 82

目标进程

SimpleBot.exe 和 AutoHotKey.exe

应用程序, 133

文件, 86

控制台输出, 135

步骤, 83

CreateToolhelp32Snapshot, 136

代理 DLL

ListProcessThreads 函数, 138

操作, 308

OpenProcessToken 函数, 135

优势, 305

SetPrivilege 函数, 135

机器人算法, 306

TebPebMirror.cpp 应用程序, 133,

劣势, 305

135, 139

gdi32 子目录, 306

TebPebTraverse.cpp

步骤, 303

应用程序, 136

TextOutA 函数, 303, 306

Thread32First, 136

WinAPI, 302

Thread32Next, 136, 139

Python 语言

类型系统编码, 98

加密库, 209

线程, 99

安装变体, 211

保护系统

模块, 209

算法, 94

PyCryptodome 库, 210

按键, 89

PyCrypto 库, 210

InitKeyHooks 函数, 91

KeyboardCheckProtection.au3

**R**

脚本, 90

_KeyHandler 过程, 92

随机存取存储器 (RAM), 98

LLKHF_INJECTED 标志, 92

读写操作, 121

虚拟设备驱动程序, 92

角色扮演游戏 (RPG), 2

VirtualMachineBot.au3 脚本, 93

RSA 密码

WinAPI, 92

选择明文攻击, 269

进程扫描器

游戏客户端, 267

AutoHotKey 编译器窗口, 84

importKey 函数, 271

HT 编辑器, 88–89

PyCrypto 和 PyCryptodome

解释器, 82

库, 268

Md5ScanProtection.au3 脚本, 85

RsaOaepTest.py 脚本, 269

模块, 86

RsaTest.py 脚本, 268

ProcessList 函数, 82, 86

RsaUdpReceiver.py 脚本, 271

ProcessScanProtection.au3

RsaUdpSender.py 脚本, 270

脚本, 81

会话密钥, 272

索引

**S**

**U**

SciTE 编辑器, 19

统一资源定位符 (URL), 221

静态库, 99

用户数据报协议 (UDP), 220

结构化异常

处理 (SEH), 185

**V**

虚拟设备驱动程序, 93

**T**

虚拟机 (VM), 10

线程环境块

(TEB), 101

线程信息块

**W**

(TIB), 101

WinAPI 函数, 19

传输控制

Win32 应用程序, 22

协议 (TCP), 220

WinDbg 免费软件, 96

三重 DES (3DES)

Windows 应用程序编程

算法, 259

接口 (API), 21

攻击者, 260

无线连接 (WiFi), 216

3DesTest.py 脚本, 260

万维网 (WWW), 221

3DesUdpReceiver.py 脚本, 263

3DesUdpSender.py 脚本, 262

输入参数, 261

**X, Y, Z**

中间相遇攻击, 260

x64dbg 调试器, 96

随机模块, 261

XOR 密码, 198, 254

