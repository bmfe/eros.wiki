## Q：iOS资源下载慢，或者等待时间巨长（eros install --ios 命令）

A:

执行 `eros install --ios` 命令后会从 git 上加载iOS工程所需要的三方SDK，由于网络原因，或者是墙的原因一些资源加载巨慢，甚至会加载失败如下图：

![](./image/iosInstallError.jpeg)

**解决方法**:从 https://github.com/xiaohuapunk/WeexEros3Rd 仓库将里面的资源文件下载到本地，并拷贝到 (你的工程目录)/platforms/ios/WeexEros 中，然后再次执行`eros install --ios`命令即可；