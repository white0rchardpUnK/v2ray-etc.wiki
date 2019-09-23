假设你已经有一个域名了，为了使用CloudFlare的免费CDN等服务，需要将NameServer设置为CloudFlare托管，如果你没有CloudFlare的账号，先注册一个

![](./images/cloudflareset/1.png)

登录后，点击Add a Site，这里我已经有一个域名在成功运行了，所以状态是Active的

![](./images/cloudflareset/2.png)

输入你的域名，最好是二级域名

![](./images/cloudflareset/3.png)

选择套餐，免费的足够用了

![](./images/cloudflareset/4.png)

这里我的域名是使用Freenom注册的，在Freenom后台也没有做任何设置，所以这里没有任何解析记录，如果你是使用Godaddy之类的话，大概率是会自动检测出来的，所以先手动添加两条解析记录

![](./images/cloudflareset/5.png)

![](./images/cloudflareset/6.png)

添加完成后应该是如下显示

![](./images/cloudflareset/7.png)

注意此时云朵是橘色的，这里我们要分别点击把云朵切换成灰色的，暂时不使用CDN服务

![](./images/cloudflareset/8.png)

等到v2ray+ws+tls成功连通后，再来切换云朵开启CDN服务，下面将要修改Nameserver服务器，点击continue

![](./images/cloudflareset/9.png)

这两个Nameserver服务器待会儿要使用，现在切换的域名的供应商后台页面，我使用的Freenom，Godday等的操作也大同小异，cloudflare有教程，点击change nameservers in Cloudflare即可查看

![](./images/cloudflareset/10.png)

回到Freenom后台，点击Manage Domain

![](./images/cloudflareset/11.png)

点击Nameservers

![](./images/cloudflareset/12.png)

使用自定义nameservers，将刚刚cloudflare提供的两个nameserver分别拷贝，其余空着的不用管，然后点击change nameservers，最后回到cloudflare页面，点击Done，跳转至

![](./images/cloudflareset/13.png)

改变Nameservers需要等待一段时间才会生效，cloudflare会自动检测，如果成功了就会给你发送一封邮件

![](./images/cloudflareset/14.png)

此时项目状态也变为pending，等成功后会变为Active

![](./images/cloudflareset/15.png)设置成功后cloudflare发来的邮件

最后，可以ping一下域名验证解析是否正确