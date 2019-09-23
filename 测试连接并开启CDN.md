部署完成后，现在可以开始测试连通性，然后开启CDN

首先需要安装客户端，不同平台有不同的客户端，详情[移步官网](https://www.v2ray.com/awesome/tools.html)

这里以Windows平台为例，使用v2rayN，[下载地址](https://github.com/2dust/v2rayN/releases)

安装完成后界面

![](./images/unittestopencdn/1.png)

现在需要先获取刚刚部署的v2ray信息，233的脚本自带了管理功能，比较方便，回到ssh，切换root，输入v2ray

![](./images/unittestopencdn/2.png)

选择1回车，查看配置

![](./images/unittestopencdn/3.png)

当然可以手动输入配置信息，但是url生成的vmess URL链接直接导入是最方便的，输入v2ray url生成链接

![](./images/unittestopencdn/4.png)

复制vmess链接，然后打开v2rayN，点击服务器，选择从剪贴板导入批量URL

![](./images/unittestopencdn/5.png)

导入成功后，如果有多个服务器，则选择服务器右键选择设为活动服务器即可

到此，可以上google、youtube等等测试一下连通性，如果成功连通，接下来就可以前往CloudFlare开启CDN了

在此之前，可以先安装BBR/锐速，233的一键脚本提供了安装BBR/锐速的选项

![](./images/unittestopencdn/6.png)

锐速对于内核的支持有限，如果内核不匹配需要更换内核才能安装，但BBR无此限制，安装与否看个人喜好

回到CloudFlare

![](./images/unittestopencdn/7.png)

打开域名项目，选择DNS选项卡，点击灰色云朵切换至橘色，开启CDN，然后选择SSL/TLS选项卡

![](./images/unittestopencdn/8.png)

默认的模式是Flexible的，点击切换为Full模式

至此，v2ray+ws+tls+cdn部署完成

