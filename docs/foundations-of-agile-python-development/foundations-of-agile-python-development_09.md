# 这是 buildmaster 关注的字典。我们还使用简短的别名来节省输入。

c = BuildmasterConfig = {}

接下来是 slaves 属性，它定义了一个 BuildSlave 对象的列表。这些对象中的每一个都包含一个从属机的名称和用于保护该连接的密码。所有从属机都在单个端口上与主服务器通信，名称是区分它们的必要条件。每个从属机也有自己的密码。单独的密码允许不同的个人控制从属机，而不会损害其他从属机的安全性。在我们的例子中，我们有一个名为 rsreader-linux 的从属机，其密码是 Fo74gh18。

####### BUILDSLAVES

from buildbot.buildslave import BuildSlave

c['slaves'] = [BuildSlave("slave-lnx01", "Fo74gh18")]

主服务器在一个单独的端口上监听连接。slavePortnum 属性定义了这个端口。这个数字是任意的，但它应该大于 1024，因为较低的端口号被保留作为知名服务（如邮件）和网页流量的 rendezvous 位置。在我们的配置中，它将是 4484。

