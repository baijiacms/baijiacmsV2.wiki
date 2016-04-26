出现这种情况的原因是您的微信公众号对接没有对接好，请根据以下步骤来进行设置：

1、请先确认您的微信公众号为认证过的服务号，如果不是，那请直接关闭后台的商城配置》》快捷登陆》》weixin功能。这样就不会报错了。但是您也就无法使用微信快捷登陆的功能。

2、如果您是认证过的服务号，请确认您的开发者模式已经打开，并且AppId和AppSecret在微商城后台输入的信息没有错误。查看方式是打开后台商城配置》》快捷登陆》》weixin，点击编辑，如下图画红框的就是要填入您的AppID和Appsecret，如果没有问题，那再检查下一步；

![](https://github.com/baijiacms/baijiacms.github.com/raw/master/image/13/1.png)


3、登陆微信公众号平台（mp.weixin.qq.com），进入接口权限，点击下方的“网页授权获取用户基本信息”右侧的修改按钮。填入自己微商城系统的安装域名就行，如下图：


![](https://github.com/baijiacms/baijiacms.github.com/raw/master/image/13/2.png)

![](https://github.com/baijiacms/baijiacms.github.com/raw/master/image/13/3.png)


通过以上三步的设置，就可以解决这个问题。