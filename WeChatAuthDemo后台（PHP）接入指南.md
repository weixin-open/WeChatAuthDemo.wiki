<h1 align='center'>WeChatAuthDemo后台（PHP）接入指南</h1>

##目录

* [1. 概要]()
* [2. 获取源代码]()
* [3. 修改config.php文件]()
	* [3.1 打开config.php文件]()
	* [3.2 修改AppId和AppSecret]()
	* [3.3修改SDK路径]()
	* [3.4修改Database路径]()
	* [3.5修改RSA密钥路径及文件名]()
	* [3.6修改加密登陆票据（token、密码等）的盐（salt）]()
	* [3.7修改票据相关时间和第三方业务相关错误码（可选）]()

##1. 概要
WeChatAuthDemo除了具有演示客户端，服务器如何安全的接入微信服务的作用，还提供了一套[安全的通信方式](https://github.com/weixin-open/WeChatAuthDemo/wiki/微信Auth-Demo-App交互时序说明文档)供开发者使用以快速搭建自己的App。本文为PHP端接入指南，客户端接入指南详见[WeChatAuthDemo客户端接入指南](https://github.com/weixin-open/WeChatAuthDemo/wiki/WeChatAuthDemo客户端接入指南)。

##2. 获取源代码
安装git后在终端上输入以下命令：

```bash
cd your/favourite/folder
git clone https://github.com/weixin-open/WeChatAuthDemo.git
```

##3. 修改config.php文件

config.php是该服务端的配置文件，在这里，你可以配置如下信息：

* 应用的AppID和AppSecret，应与app客户端保持一致
* SDK路径
* Database路径
* RSA密钥路径及文件名
* 加密登陆票据（token、密码等）的盐（salt）
* 票据相关时间
* 第三方业务相关错误码

具体的配置步骤如下：

###3.1 打开config.php文件

在终端上输入以下命令来打开config.php文件：

```bash
cd WeChatAuthDemo/php/demo
vim config.php
```

###3.2 修改AppID和AppSecret

![步骤图：修改AppId和AppSecret](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/config_step1.jpg)

请先参照上图，再按以下步骤操作：

* 将第9行`define('WX_APP_ID', 'XXXXXXXXXXXXXXXXXX');`的红色框内容（即`XXXXXXXXXXXXXXXXXX`）改为应用的AppID；
* 将第10行`define('WX_APP_SECRET', 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX');`的蓝色框内容（即`XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`）改为应用的AppID。

**注意：**应用的`AppID`和`AppSecret`都可以在open.weixin.qq.com中找到，应与app客户端保持一致。

###3.3 修改SDK路径

![步骤图：修改SDK路径](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/config_step2.jpg)

把demo clone下来后可直接使用默认的SDK路径，如需要改变SDK路径，可将第13行`define('WX_AUTH_SDK_PATH', __DIR__ . '/../sdk/');`的`'/../sdk/'`修改为新的SDK路径。

###3.4 修改Database路径

![步骤图：修改Database路径](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/config_step3.jpg)

该demo使用文件存储的方式来作为Database，如果开发者想沿用这种方式，可按照以下步骤操作：

* 先确定数据文件存储目录名，下面步骤暂时用`YourDatabaseDir`来代替；
* 在终端上输入以下命令来创建数据文件存储目录：

```bash
cd WeChatAuthDemo/php/demo
mkdir YourDatabaseDir
```

* 在终端上输入以下命令来修改目录读写权限（修改为目录可写）：

```bash
chmod 744 YourDatabaseDir
```

* 如果开发者使用的文件夹名和该demo的默认文件夹名（即`_store`）**不同**，则将`config.php`文件中第17行`define('WX_AUTH_STORE_PATH', __DIR__ . '/_store/');`的`'/_store/'`修改为`'/YourDatabaseDir/'`。

**注意，为避免数据泄漏，请务必修改默认路径！**

###3.5 修改RSA密钥路径及文件名

**注意，我们这里强烈建议使用2048位以上的钥匙对，具体生成密钥指南详见**[WeChatAuthDemo生成密钥与自签名证书指南](https://github.com/weixin-open/WeChatAuthDemo/wiki/WeChatAuthDemo生成密钥与自签名证书指南)

![步骤图：修改RSA密钥路径及文件名](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/config_step4.jpg)

* 生成了私钥文件`rsa_private.key`和公钥文件`rsa_public.key`后将文件移动到开发者自定义的密钥目录（这里暂时使用`YourRSADir`来代替）；
* 开发者可以重命名私钥文件`rsa_private.key`，这里暂时使用`YourRSAPrivate.key`来代替；
* 然后修改`config.php`文件中第20行`define('WX_AUTH_RSA_PRIVATE_KEY', __DIR__ . '/_key/rsa_private.key');`的`'/_key/rsa_private.key'`修改为`'/YourRSADir/YourRSAPrivate.key'`。

###3.6 修改加密登陆票据（token、密码等）的盐（salt）

![步骤图：修改加密登陆票据（token、密码等）的盐（salt）](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/config_step5.jpg)

**为避免暴力破解，建议开发者不要使用默认值！**

可通过修改第24行`define('WX_AUTH_SALT', 'WxAuthDemo');`的`'WxAuthDemo'`修改为开发者自定义的盐。

###3.7 修改票据相关时间和第三方业务相关错误码（可选）

![步骤图：修改票据相关时间和第三方业务相关错误码（可选）](https://raw.githubusercontent.com/weixin-open/WeChatAuthDemo/master/doc/image/config_step6.jpg)

**该步骤为可选步骤，请开发者根据自己的实际情况进行修改。**