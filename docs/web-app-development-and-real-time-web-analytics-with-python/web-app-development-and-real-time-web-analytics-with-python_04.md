# 4. HTML 基础

本章将介绍用于开发网站的最广泛使用的标记语言，并让你了解设计网站的基础知识。本章包含的示例将帮助你入门 HTML。

## 网页浏览器与网页服务器之间的通信

拥有互联网连接的网页用户可以通过网页浏览器访问网站内容，浏览器通过建立传输控制协议（TCP）连接到网页服务器上的特定端口，从而发起超文本传输协议（HTTP）会话。随后，网页服务器以浏览器能够渲染的网页内容来响应请求。图 4-1 展示了网页浏览器与网页服务器之间的基本通信。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig1_HTML.jpg](img/521065_1_En_4_Fig1_HTML.jpg)

图 4-1

网站的基本结构

## URL 结构

每个网站都有自己的域名（这是一个附加到特定互联网协议（IP）地址的唯一名称），用于将其与其他网页区分开来（例如，apress）。并且，每个网站都有自己的域名扩展名（例如，.com）（见图 4-2）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig2_HTML.png](img/521065_1_En_4_Fig2_HTML.png)

图 4-2

URL 结构

HTTPS 中的 `S` 代表 *secure*（安全）。它表示该域名包含一个安全套接层/传输层安全（SSL/TLS）通配符证书，用于保护该域名及其子域名的安全。SSL/TLS 通配符证书的主要颁发者是 DigiCert（[`www.websecurity.digicert.com/security-topics/what-is-ssl-tls-https`](http://www.websecurity.digicert.com/security-topics/what-is-ssl-tls-https)）。

## 域名托管

部署网站最普遍的方式是外包给第三方公司的服务。这些公司管理网络服务，使开发者能够通过 URL 在互联网上部署网站。平台提供两种服务：共享网页托管和托管网页托管。下一节将区分共享网页托管和托管网页托管，以提供背景和视角。

### 共享网页托管

共享网页托管涉及与其他域名共享网页服务器资源和服务。例如，假设六个域名共享一个具有 6 GB 存储空间和 6 GB 随机存取存储器（RAM）的网页服务器，则每个域名被分配 1 GB 存储空间和 1 GB RAM。图 4-3 简化了共享网页托管。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig3_HTML.png](img/521065_1_En_4_Fig3_HTML.png)

图 4-3

共享网页托管

图 4-3 显示，在共享网页托管中，一个域名与其他域名共享网页服务器资源。

### 托管网页托管

或者，你可以选择托管网页托管，即一个域名可以完全访问网页服务器资源和服务。沿用之前的例子，这意味着一个域名拥有完整的 6 GB 存储空间和 6 GB RAM。开发者也可以自行管理资源和服务。图 4-4 简化了共享网页托管。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig4_HTML.png](img/521065_1_En_4_Fig4_HTML.png)

图 4-4

托管网页托管

图 4-4 说明托管网页托管为特定域名预留了网页服务器资源和服务。

### 网页服务器

网页服务器是一种应用程序，使开发者能够通过 URL 部署网站。它通过端口引导连接，来响应网页浏览器在互联网上发出的请求。两种最普遍的网页服务器是 Windows Server 和 Linux 服务器。这些服务器存储和管理 HTML 文档及支持文件。

现在你已经具备了一些背景和视角，让我们来探索本章的核心内容，即 HTML 的基础知识。

## 超文本标记语言

超文本标记语言（HTML）是编写网页最普遍的语言。你可以将其与其他语言和框架结合使用，以获得最佳效果。

### HTML 元素

代码清单 4-1 展示了一个 HTML 文件的基本结构。`<!DOCTYPE html>` 指定这是一个 HTML 文件。所有 HTML 代码都以 `<html>` 开始，以 `</html>` 结束。

```

 Apress About Us 

代码清单 4-1
基本 HTML
```

所有元素都以开始标签（`<>`）开始，并以结束标签（`</>`）结束。图 4-5 说明了这些 HTML 元素以及标签的用法。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig5_HTML.png](img/521065_1_En_4_Fig5_HTML.png)

图 4-5

HTML 元素

图 4-5 显示，HTML 元素以开始标签 `<body>` 开始，然后指定正文内容，最后以指定结束标签 `</body>` 结束。

#### 标题

标题有不同的尺寸。代码清单 4-2 构建了标题（见图 4-6）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig6_HTML.png](img/521065_1_En_4_Fig6_HTML.png)

图 4-6

HTML 标题

```

Apress
Apress
Apress
Apress
Apress
Apress

代码清单 4-2
HTML 标题
```

#### 段落

你可以在正文中编写段落。代码清单 4-3 构建了标题（见图 4-7）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig7_HTML.png](img/521065_1_En_4_Fig7_HTML.png)

图 4-7

HTML 标题和段落

```

Submit a book to Apress
Becoming an Apress Author. Apress is looking for authors with both technical expertise and the ability to clearly explain complicated technical concepts. We want authors who are passionate, innovative, and original. 

代码清单 4-3
HTML 标题和段落
```



#### Div

`div` 允许创建一个用于设置样式的区块。清单 4-4 构建了一个 `div`。请注意，它应用了 `<style> </ style>` 来设置一个具有 `5px outset gray` 边框、白色 `background-color` 以及 `text-align` 为 `center` 的 div（见图 4-8）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig8_HTML.png](img/521065_1_En_4_Fig8_HTML.png)

图 4-8

HTML div

```

.div_1{
border: 5px outset gray;
background-color: white;
text-align: center;
}

使用 Python 构建实时仪表盘与 Web 应用
Apress 出品

清单 4-4
Div
```

#### Span

Span 是一个内联元素，其功能与 div 相同（见清单 4-4）。清单 4-5 构建了一个 span。

```

清单 4-5
Div
```

#### 按钮

按钮允许用户点击并执行某些操作。清单 4-6 构建了一个按钮（见图 4-9）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig9_HTML.png](img/521065_1_En_4_Fig9_HTML.png)

图 4-9

HTML 按钮

```

发送

清单 4-6
HTML 按钮
```

#### 文本框

文本框区域允许用户插入文本。清单 4-7 构建了一个文本区域输入（见图 4-10）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig10_HTML.png](img/521065_1_En_4_Fig10_HTML.png)

图 4-10

HTML 文本区域

```

描述：

清单 4-7
HTML 文本区域
```

#### 输入

大多数情况下，您希望用户输入一些数据，例如文本或数字数据。清单 4-8 构建了一个数字输入（见图 4-11）。`min` 指定了最小数字输入值，`max` 指定了最大数字输入值。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig11_HTML.png](img/521065_1_En_4_Fig11_HTML.png)

图 4-11

HTML 数字输入

```

电话：

清单 4-8
HTML 数字输入
```

清单 4-9 构建了一个数字输入（见图 4-12）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig12_HTML.png](img/521065_1_En_4_Fig12_HTML.png)

图 4-12

HTML 数字输入

```

全名：

清单 4-9
HTML 单行文本输入
```

#### 文件上传

您可能希望用户上传文件。清单 4-10 构建了一个文件上传输入（见图 4-13）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig13_HTML.png](img/521065_1_En_4_Fig13_HTML.png)

图 4-13

HTML 文件上传

```

 "选择文件" 

清单 4-10
HTML 文件上传
```

#### 标签

标签用于命名一个元素。清单 4-11 构建了一个标签。

```
全名
清单 4-11
HTML 标签
```

#### 表单

表单包含一组元素，并允许您控制这组元素。清单 4-12 构建了一个表单（见图 4-14）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig14_HTML.png](img/521065_1_En_4_Fig14_HTML.png)

图 4-14

HTML 文件上传

```

 "选择文件" 

清单 4-12
表单
```

## 元标签

元标签涉及提供与网站相关的元数据（基本信息），例如字符集、关键词、网页大小和缩放比例等。清单 4-13 构建了一个元标签。

```

清单 4-13
HTML 元标签
```

## 实际示例

为了全面理解，清单 4-14 展示了一个表单，要求用户输入其基本信息（即全名、姓氏、电话、上传文件、输入评论）并提交（见图 4-15）。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig15_HTML.png](img/521065_1_En_4_Fig15_HTML.png)

图 4-15

HTML 表单示例

```

向 Apress 提交一本书
全名：

姓氏：

电话：

国家：

印度
南非

上传书籍

留言：

清单 4-14
HTML 表单示例
```

## 查看网页源代码

您可以通过在网页 URL 前指定 `view-source:` 来查看任何网页的源代码；例如，查看 [`www.apress.com/gp/book/9781484271094`](http://www.apress.com/gp/book/9781484271094) 的 `view-source:`（输出见图 4-16）。这有助于您理解 HTML 代码的基本结构，包括用于构建网页所实现的 Web 技术。

![../images/521065_1_En_4_Chapter/521065_1_En_4_Fig16_HTML.png](img/521065_1_En_4_Fig16_HTML.png)

图 4-16

查看源代码

## 结论

本章介绍了 Web 开发的基础知识。它通过代码示例揭示了关键的 HTML 元素。第 5 章将介绍对 Web 开发有用的关键 Python 库。

