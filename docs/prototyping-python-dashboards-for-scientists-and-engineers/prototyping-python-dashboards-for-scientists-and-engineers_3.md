# 第 8 章 将项目部署为 Unix 服务

对于我们的服务器块，我们将创建文件/etc/nginx/sites-available/atads，如图 8-9 所示。由于我喜欢同时使用我们的两个服务，我将 hello 服务合并到了 atads 服务器块中。

***图 8-9.** 最终的服务器块，允许**nginx**同时提供我们的两个服务：**hello.py**（使用 Unix 套接字）和**atads**（使用端口 5000）*

要使用此块，请删除不需要的 hwapp 并链接到我们的新块：

**cd /etc/nginx/sites-enabled**

**sudo rm hwapp**

**ln -s /etc/nginx/sites-available/atads .**

然后启动/重启我们的服务：

**sudo systemctl start atads.service**

**sudo systemctl restart nginx**

通过这种设计，访问 http://A.B.C.D 将直接看到端口 5000 的输出，而访问 http://A.B.C.D/atads 和 http://A.B.C.D/hello 则分别显示我们的仪表盘和 hello 应用。我们现在可以使用以路径结尾的 URL 向最终用户提供不同的项目（服务）——这是一种比使用端口号更优雅的解决方案。

