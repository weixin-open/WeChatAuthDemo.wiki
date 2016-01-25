<h1 align='center'>WeChatAuthDemo后台（PHP）接入指南</h1>

##目录

* [概要]()
* [获取源代码]()
* [修改客户端AppInfo]()
	* [修改AppId和AppDescription]()
	* [修改Bundle Id]()

##概要
WeChatAuthDemo除了具有演示客户端，服务器如何安全的接入微信服务的作用，还提供了一套[安全的通信方式](https://github.com/weixin-open/WeChatAuthDemo/wiki/微信Auth-Demo-App交互时序说明文档)供开发者使用以快速搭建自己的App。本文为PHP端接入指南，客户端接入指南详见[WeChatAuthDemo客户端接入指南](https://github.com/weixin-open/WeChatAuthDemo/wiki/WeChatAuthDemo客户端接入指南)。

##获取源代码
安装git后在终端上输入以下命令：

```bash
cd your/favourite/folder
git clone https://github.com/weixin-open/WeChatAuthDemo.git
```

##修改config.php文件

config.php是该服务端的配置文件，在这里，你可以配置如下信息：

* 应用的AppID和AppSecret，应与app客户端保持一致
* SDK路径
* database路径
* RSA密钥路径及文件名
* 加密登陆票据（token、密码等）的盐（salt）
* 票据相关时间
* 第三方业务相关错误码

具体的配置步骤如下：

###打开config.php文件

在终端上输入以下命令来打开config.php文件：

```bash
cd WeChatAuthDemo/php/demo
vim config.php
```

###修改AppId和AppSecret

![](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/WXAppInfo.jpg)