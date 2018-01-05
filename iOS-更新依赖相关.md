## 升级工程文件
> 更新前记得将工程备份 <br>
> 有些更新需要更新工程文件，通过 `instal`更新不到，需要使用 `eros update` 命令；<br>

在终端输入 `eros update` 后按提示输入文件的路径即可更新

以下是每个文件路径
- install.sh: `/platforms/ios/WeexEros/install.sh`
- Info：`/platforms/ios/WeexEros/WeexEros/Info.plist`
- Podfile：`/platforms/ios/WeexEros/Podfile`
- AppDelegate.m: `/platforms/ios/WeexEros/WeexEros/AppDelegate.m` <br>
升级完后需要再次执行 `eros install --ios`

## 移除ATSDK
`Weex`默认集成了的 `ATSDK 性能监测工具`，`Eros` 中之前也集成了这个sdk，sdk中用到了私有api，会导致审核不通过，Eros 现在已经将其移除，如果你已经使用`Eros`开发了iOS app 下面是移除方法:

> 2017.12.22 之后初始化的工程不需要此操作

##### 1.升级Podfile文件

- Podfile：`eros update`，path 填写 `/platforms/ios/WeexEros/Podfile`。


##### 2.升级完后需要再次执行 `eros install --ios`
##### 3.修改配置文件

> 在Xcode中：找到Other Linker Flags 并展开，在`Debug`和`Release`中，移除 `ATSDK`的引用，注意：需要将上面的 `-framework`也一同移除

![](./image/removeAtsdk.png)

##### 4.重新运行,成功运行起来则说明移除成功了