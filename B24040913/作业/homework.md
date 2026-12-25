# homework


## 1 搭建openssh服务器并连接

在我的ubuntu物理机上部署openssh-server




![](./openssh-status.png)



 在另一台fedora物理机上生成密钥对，将其中的公钥添加到ubuntu用户的authentication_keys 文件里

 同时在/etc/ssh/sshd_config.d/中根据ai指导写自己的配置文件，只允许密钥登录


 ```
# 启用公钥认证
PubkeyAuthentication yes

# 禁止密码认证
PasswordAuthentication no
KbdInteractiveAuthentication no

# 强制使用公钥认证
AuthenticationMethods publickey

# 禁止 root 远程登录
PermitRootLogin no

# 禁止空密码
PermitEmptyPasswords no

# 保留 PAM 支持
UsePAM yes
~                
 ```

 AI指导省去查文档的工作。

两台电脑连同一个局域网，fedora主机ssh连接 ubuntu,   结果如下：



![](./connect_ubuntu.png)


## 2 搭建mysql 服务器

同样在ubuntu上搭建，设置本地localhost 连接

![](./mysql.png)


![](./sql-link.png)



## 3 搭建nginx web 服务器


ai 写前端简易代码，复制粘贴到本地的/var/www/mywebsite中


![](./nginx-html.png)


去除默认连接，导入新的连接后，本地网站 ngnix 默认的前端变成了ai写的前端

![ ](./nginx-show.png)




