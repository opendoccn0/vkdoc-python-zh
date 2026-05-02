# 第 8 章 将项目部署为 Unix 服务

或者

**gunicorn --bind 0.0.0.0:5000 wsgi:server**

然后，我们同样将在 8050 端口看到仪表盘。

**创建仪表盘系统服务**

**并使用 NGINX 进行部署**

现在我们的仪表盘已经可以工作，并且可以使用 gunicorn 运行，剩下的就是创建一个 atads.service 文件和必要的 NGINX 服务器块。与我们之前的 hello.py 应用不同（我们可以为 nginx 使用端口或 Unix 套接字），这里我们将不使用 Unix 套接字，因为 Dash 在套接字方面稍微有些挑剔。

图 8-8 展示了我们将要添加到**/etc/systemd/system**的**atads.service**文件。

***图 8-8.** **atads.service**文件*

使用以下命令启动服务：

**sudo systemctl start atads.service**

![](img/index-156_1.png)

