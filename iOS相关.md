## Q：iOS资源下载慢，或者等待时间巨长（eros install --ios 命令）

A:

执行 `eros install --ios` 命令后会从 git 上加载iOS工程所需要的三方SDK，由于网络原因，或者是墙的原因一些资源加载巨慢，甚至会加载失败如下图：

![](./image/iosInstallError.jpeg)

**解决方法**:从 https://github.com/xiaohuapunk/WeexEros3Rd 仓库将里面的资源文件下载到本地，并拷贝到 (你的工程目录)/platforms/ios/WeexEros 中，然后再次执行`eros install --ios`命令即可；

## Q: IOS模板工程无证书真机调试

A:

> 自 Xcode7 版本之后，苹果爸爸允许开发者无证书真机调试（跟有证书的还是存在一些差异的，很多功能都是用不了的，比如推送），简单几步就可以实现无证书真机调试；

##### 1.注册个人AppleID 账号

- 登录开发者后台（https://developer.apple.com/) 注册一个AppleID，如果之前有账号（就是下载app登录的那个账号）登录进去，同意一下条款即可；

- 在Xcode账号设置中，添加账号

![](./image/addAccounts.png)

##### 2.无证书真机调试需要先关闭 `Push Notifications` 功能；不然的话就会报下面的错误提示👇

> 我们的模板开启了推送功能，所以需要先将这功能关闭，个人账号是没有这功能的
<br/>

![](http://ww4.sinaimg.cn/large/0060lm7Tly1fmlbm99iibj30i40amjt1.jpg)

解决办法：

- 修改 Bundle Identifier 注：需要修改成别人没有用到过，苹果会验证唯一性

![](http://ww2.sinaimg.cn/large/0060lm7Tly1fmlbugnl9uj313w04m74s.jpg)

- 修改team，选择 None（需要先将team设置成none） 

![](http://ww3.sinaimg.cn/large/0060lm7Tly1fmlby2fkcnj313y0cuabw.jpg)

- 找到 Gapabilities，将 `Push Notitications` 关闭

![](http://ww2.sinaimg.cn/large/0060lm7Tly1fmlc0xwiorj31840cqtb6.jpg)

##### 3.在将 Team 设置为自己的账户即可

## Q:升级工程文件

> 有些更新需要更新工程文件，通过 `instal`更新不到，需要使用 `eros update` 命令；
- Info：`eros update /platforms/ios/WeexEros/WeexEros/Info.plist`
- Podfile：`eros update /platforms/ios/WeexEros/Podfile`
- AppDelegate.m: `eros update /platforms/ios/WeexEros/WeexEros/AppDelegate.m`

升级完后需要再次执行 `eros install --ios`