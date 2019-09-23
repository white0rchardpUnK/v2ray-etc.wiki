域名和SSL证书都准备完成后，现在可以开始安装宝塔面板然后部署v2ray+ws+tls

ssh到vps，切换到root，输入

```shell
yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh
```

开始安装宝塔面板

![](./images/installbtsetv2raywstls/1.png)

输入y回车开始安装，需要花费一段时间

![](./images/installbtsetv2raywstls/2.png)

安装完成后，需要记录一下Bt-Panel、username以及password用作登录

![](./images/installbtsetv2raywstls/3.png)

成功登录后会弹出推荐安装套件，选择一键安装

![](./images/installbtsetv2raywstls/4.png)

安装队列开始，点击右上角的叉暂时关掉界面，让它在后台安装

![](./images/installbtsetv2raywstls/5.png)

点击左侧sidebar的软件商店，搜索一键部署，然后安装

![](./images/installbtsetv2raywstls/6.png)

安装完成后再次点击搜索，然后打开首页显示

接下来开始安装v2ray

使用命令

```shell
bash <(curl -s -L https://git.io/v2ray.sh)
```

开始一键安装，这里使用的是233boy的一键脚本，如果使用其它一键脚本有可能最后配置失败

![](./images/installbtsetv2raywstls/7.png)

选择1

![](./images/installbtsetv2raywstls/8.png)

选择4

![](./images/installbtsetv2raywstls/9.png)

v2ray端口号选择默认的可以，直接回车，这里选择自行输入一个

![](./images/installbtsetv2raywstls/10.png)

输入域名比较重要，如果输错了是不能回车del的，最好复制粘贴

假如输错了，输入n或者错到下面几步会退出，然后重新bash一遍脚本重新安装就可以了

这里选择输入了三级域名，也可以输入二级域名，确保解析到的ip地址是vps的公网ip

确定无误后y回车

![](./images/installbtsetv2raywstls/11.png)

这里的自动配置必须输入n选择不自动配置

这里的自动配置必须输入n选择不自动配置

这里的自动配置必须输入n选择不自动配置

广告拦截ss等默认不设置即可，随时看需要可以单独设置，开始安装

![](./images/installbtsetv2raywstls/12.png)

安装完成后配置信息的综合显示，可记录也可不记录，随时可以通过v2ray命令查看配置信息

下面回到宝塔面板开始配置部署

![](./images/installbtsetv2raywstls/13.png)

首先要放行刚刚配置的端口，在宝塔面板左侧sidebar点击安全，添加刚刚设置的v2ray端口和443端口

接下来开始配置Nginx，在宝塔面板左侧sidebar点击网站，点击添加站点

![](./images/installbtsetv2raywstls/14.png)

域名填写刚刚在v2ray配置中填写的域名，点击提交

接下来需要将ssl证书上传，而之前申请的证书是保存在KeyManager中的，还没有导出，现在打开KeyManager将证书导出

![](./images/installbtsetv2raywstls/15.png)

选择域名对应的证书，然后选择导出证书

![](./images/installbtsetv2raywstls/16.png)

默认的Nginx符合要求，加密私钥的话一般没有必要，如果要加密也可以，务必记住密码，选择导出

![](./images/installbtsetv2raywstls/17.png)

导出的是一个zip包，包含密钥和证书，解压缩，稍后将上传

现在可以将ssl证书和密钥上传的服务器了，这里使用宝塔面板自带的文件管理来上传，当然也可以使用其它的工具比如xftp等

![](./images/installbtsetv2raywstls/18.png)

在宝塔面板左侧sidebar点击文件，开始使用文件管理系统，注意这里会卡顿一段时间，需要扫描和读取文件系统信息，等显示后切换至www目录下新建名为ssl的目录用于存放密钥和证书

![](./images/installbtsetv2raywstls/19.png)

完成上传后，接下来将回去配置刚刚创建的网站

![](./images/installbtsetv2raywstls/20.png)

在宝塔面板左侧sidebar点击网站，找到刚刚创建的网站，点击设置，点击SSL，点击其他证书，然后用文本编辑器（推荐vscode）分别打开证书文件（crt后缀）和密钥文件（key后缀），将内容分别复制到证书和密钥，然后点击保存，最后点击开启强制HTTPS

![](./images/installbtsetv2raywstls/21.png)

注意这里保存和强制开启HTTPS的顺序不能错，必须先保存，然后再强制开启HTTPS，否则无法开启强制HTTPS

接下来将要修改Nginx配置文件，根据自己的配置先修改如下模板配置

```shell
server {
  listen  443 ssl;
  server_name           www.xxx.ml; # 将www.xxx.ml替换成你的域名
  ssl_certificate       /www/ssl/www.xxx.ml_chain.crt; # 刚刚上传的证书所在绝对路径
  ssl_certificate_key   /www/ssl/www.xxx.ml_key.key; # 刚刚上传的密钥所在绝对路径
  ssl_protocols         TLSv1 TLSv1.1 TLSv1.2;
  ssl_ciphers           HIGH:!aNULL:!MD5;
        location / {
        proxy_pass http://localhost:34567; # 34567为刚刚设置的V2Ray端口
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        }
}
```

模板配置中需要修改server_name、ssl_certificate、ssl_certificate_key以及proxy_pass项，证书和密钥就是刚刚上传的证书和密钥，这里需要绝对路径

![](./images/installbtsetv2raywstls/22.png)

如图，这里的例子刚刚是在www目录下创建了ssl文件夹然后上传的，所以绝对路径是正确的，一定要检查绝对路径，否则会导致握手失败

配置文件修改完成后可以对默认的配置文件进行替换了

![](./images/installbtsetv2raywstls/23.png)

在SSL上点击配置文件，可以看到有一堆的东西，这些对我们都没有多大用处，全部删除然后替换成修改好的配置文件

![](./images/installbtsetv2raywstls/24.png)

点击保存，然后回到网站管理页面

![](./images/installbtsetv2raywstls/25.png)

停止再运行，完成重启

至此，v2ray+ws+tls部署完成

