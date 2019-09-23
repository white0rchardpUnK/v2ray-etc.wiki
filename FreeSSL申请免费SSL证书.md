在开始之前，请确保域名服务器设置为CloudFlare并正确解析，顺带检查一下云朵应该是灰的，域名项目应该是Active的

进入[FreeSSL](https://freessl.cn/)官网

![](./images/freessl/1.png)

先注册账号然后登录

证书提供商有两个，1年有效期但只支持双域名的TrustAsia，3个月有效期但支持通配符多域名的Let's Encrypt V2，有效期其实不太重要，到期记得续期就好，所以很多一键脚本带自动续期的都使用Let's Encrypt V2，这里例子使用TrustAsia，输入域名，格式为

```
www.yourdomain.com,yourdomain.com	
```

这里是一个三级域名+二级域名，当然你要三级域名+三级域名也是可以的，最好不要填四级域名

域名之间是英文逗号作为分隔符，没有空格

![](./images/freessl/2.png)

确认填写无误后，点击创建

![](./images/freessl/3.png)

RSA和ECC其实无所谓，如果你熟悉则自行选择验证类型和CSR生成，这里选择ECC，其余选项选择默认选项，点击创建

![](./images/freessl/4.png)

这里会弹出窗口要求安装KeyManager，前往官网下载安装然后简单设置后点击再次尝试启动，我这里KeyManager已经安装好了，所以会弹出打开选项，选择打开

这里也许会弹出两次打开，都选择打开就好，不影响证书

![](./images/freessl/5.png)

成功后会要求返回浏览器继续操作，切换回浏览器点击继续

![](./images/freessl/6.png)

此时将开始DNS验证，返回cloudflare

![](./images/freessl/7.png)

点击DNS选项卡切换至DNS设置，点击ADD record，选择Type类型为TXT，将FreeSSL的TXT记录值复制至Name，记录值复制至Content，点击Save保存

注意，FreeSSL的TXT记录值前缀的下划线也要复制，复制到Name后消失属于正常现象，不要画蛇添足的去加一个下划线

回到FreeSSL的DNS验证页面，点击配置完成检测一下

![](./images/freessl/8.png)

等待半分钟左右

![](./images/freessl/9.png)

自动完成检测，如果香港区域的检测结果不匹配不影响证书的申请和正常使用

现在可以回到FreeSSL的DNS验证界面点击验证了

![](./images/freessl/10.png)

等待半分钟左右，证书就成功生成了

![](./images/freessl/11.png)

这里直接选择保存到KeyManager

![](./images/freessl/12.png)

保存成功后，可以看到域名对应的证书成功颁发，之前即使多次跳出的多余的项也就没有了

现在，可以直接导出或是一键部署，至此，域名对应的SSL证书申请完成