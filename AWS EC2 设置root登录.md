AWS新创建的实例默认无root权限，且只能通过默认用户名centos登录（使用Cent OS 7），在日常使用时会造成诸多不便，因此需要修改

1.正常登录后设置root密码

![](./images/ec2rootlogin/1.png)

如图，输入

```shell
sudo passwd root
```

![](.\images\ec2rootlogin\2.png)

重复输入后，root密码设置成功

2.切换root用户并修改配置文件

使用

```shell
su -
```

或

```shell
su root
```

切换至root用户

使用

```shell
yum install vim
```

安装vim

完成后，使用

```shell
vim /etc/ssh/sshd_config
```

打开sshd_config文件

找到PasswordAuthentication一行

![](.\images\ec2rootlogin\3.png)

将no改为yes

找到PermitRootLogin一行

![](.\images\ec2rootlogin\4.png)

将no改为yes，若前有#号需删除

找到UsePAM一行

![](.\images\ec2rootlogin\5.png)

将yes改为no

保存退出，使用

```shell
vim /root/.ssh/authorized_keys
```

打开authorized_keys文件

删除ssh-rsa前的所有字符，包括空格

![](.\images\ec2rootlogin\6.png)

保存退出

使用

```shell
service sshd restart
```

重启服务

在xshell或其它ssh终端断开连接，更改用户名为root，使用密码或公钥重新登录即可