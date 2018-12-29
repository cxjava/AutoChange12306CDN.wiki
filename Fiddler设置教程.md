### Fiddler设置教程

* 安装Fiddler，直接安装提供的 `fiddlersetup.exe` 和 `fiddlersyntaxsetup.exe`。
> - 打包下载：[http://git.oschina.net/charles/AutoChange12306CDN/raw/master/12306.zip](http://git.oschina.net/charles/AutoChange12306CDN/raw/master/12306.zip)
> - 链接: [http://pan.baidu.com/s/1hse8A9Y](http://pan.baidu.com/s/1hse8A9Y) 密码: te5u
> - 链接：[http://share.weiyun.com/296abb7d82c492a9775441958aa0eb6c](http://share.weiyun.com/296abb7d82c492a9775441958aa0eb6c)密码：1122

* 在已安装程序中找到 `Fiddler` 并打开，如下图:
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/182643_b13886cf_3396.png "在这里输入图片标题")

* 打开Fiddler设置 `Tools` --> `Telerik Fiddler Options`:
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/182730_9bbc5944_3396.png "在这里输入图片标题")

* 切换到`HTTPS`下,勾选`Decrypt HTTPS traffic`和`Ignore server certificate errors (unsafe)`:
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/185257_560fff82_3396.png "在这里输入图片标题")

* 弹出如下选择，点击`Yes`。
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/182835_49db7986_3396.png "在这里输入图片标题")

* 弹出提示安装根证书，点击`是`。
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/182958_2c3a4ce7_3396.png "在这里输入图片标题")

* 找到你当前网络环境访问12306最快的IP列表。解压 `findip.7z`，运行其中的`gscan.exe`,等运行完后，打开目录下面的`12306_ip.txt`。
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/183939_8f04f4c9_3396.jpeg "在这里输入图片标题")

* 复制 `12306_ip.txt`里面的第一行IP（此ip应该是最快的12306的IP）到 `CustomRules.js` 的191行，替换其中的IP并保存，注意带上后面的端口 `:443`。例如：
```
oSession["x-overrideHost"] = "58.20.164.51:443";
```
替换为：
```
oSession["x-overrideHost"] = "113.207.69.72:443";
```
![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/184634_751bb20b_3396.jpeg "在这里输入图片标题")

* 复制`12306_ip.txt`里面的前20行IP，替换 `CustomRules.js` 的156行-170行，并保存。**注意引号**。
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/184642_5e98d506_3396.jpeg "在这里输入图片标题")

* 替换`Fiddler`默认的`CustomRules.js`。点击`Rules` --> `Customize Rules...`，将刚刚修改的`CustomRules.js` 复制到打开的窗口中:
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/183045_58479353_3396.png "在这里输入图片标题")
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/183119_75393e67_3396.png "在这里输入图片标题")

* 或者点击` FiddlerScript `，复制刚刚修改的`CustomRules.js` 到以下窗口中:
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/183219_b5984437_3396.png "在这里输入图片标题")

* 如果你使用的是Chrome或者Firefox，并且单独管理了浏览器的网络连接（比如插件proxy-switchyomega），那么你需要将浏览器的代理设置为`127.0.0.1:8888`，此地址是Fiddler的监听地址。

* 打开 [12306网站](https://kyfw.12306.cn/otn/leftTicket/init) 如果浏览器提示证书错误，点击`高级`，并点击`继续kyfw.12306.cn（不安全）`。
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/183025_9eafb250_3396.png "在这里输入图片标题")

* 打开`Fiddler`的界面，切换到`Log`，右键点击`Clear`，再切换为浏览器，多次点击`12306车票预定`页面的查询，再切回`Fiddler`有几条日志`如图二`，表示设置成功，**查询的车票的时候会轮询配置的12306的服务器列表**。
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/190355_9f4eec10_3396.png "在这里输入图片标题")
* 图二：
  ![输入图片说明](http://git.oschina.net/uploads/images/2016/1002/190406_2fbf5419_3396.png "在这里输入图片标题")
