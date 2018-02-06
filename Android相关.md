## Q：errCode->wx_network_error msg->Unable to resolve host 'app.weex-eros.com':No address associated with hostname 

A:
发生这个错误证明您的手机或者模拟器无法连接到您的服务，你需要检查以下情况排查为何无法连接到服务。
1. 确认服务是否开启，可以访问服务如：app.weex-eros.com:8889 （如果端口没有或者不一样需要对应修改）。
2. 如电脑可以正常访问，那么请使用手机浏览器访问继续查看。
3. 如果手机浏览器无法访问，那么您可能需要连接代理。
4. 如果设置代理以后还是无法访问，请确认代理是否设置成功，您可以尝试用手机访问下百度，是否可以访问，并且代理抓包成功。
5. 如果您不想设置代理，可以尝试在手机浏览器里直接用ip（如果有端口记得加上）访问您的服务，如果可以直接访问成功的话。
   您可以将eros-demo/config/eros.native.js 文件里 jsServer 字段改成您的 ip (如果有端口记得加上)。
   然后请重新pack运行 Android程序

## Q：Could not resolve project :wxframework.  (sdk、bmwidget)
```
Unable to resolve dependency for ':app@samplechannelDebug/compileClasspath': Could not resolve project :wxframework.
```
![如图](https://github.com/myliuyx/source/blob/master/9151790013.jpg)

A: 如果发生此错误证明您没有执行
```
eros install
``` 
请您进入 eros 目录并执行 ```eros install```命令。
如果您已经执行过命令还是发生错误，请查看 /platforms/android/WeexFrameworkWrapper 文件夹里面是否有
wxframework、sdk、bmwidget 3个文件夹。 如果不存在这3个文件夹，或者这3个文件夹里只有xxx.iml文件的话
那么您可能```eros install ```命令执行错误，或者执行失败了， 请确保您在eros的根目录执行命令（如：eros_demo目录）


## Q：Android 如何修改包名（同一个手机可以跑2个eros 项目）。

A: (本答案由 网友 阿古和刘鹏 贡献~)  
1.修改applicationId（gradle.properties）。  
2.修改签名设置app/build.gradle里面的signingConfigs。  
AS下创建新的签名文件教程：http://blog.csdn.net/donkor_/article/details/53487133 

创建好后，将对应的参数填写到signingConfigs中。  
3.修改app/src/main/AndroidManifest.xml和wxframework\src\main\java\com\benmu\framework\constant\Constant.java  
把两个文件中的com.benmu.weex.example.categoty.page，  
com.benmu.weex.example.categoty.web，  
com.benmu.weex.example.categoty.debug改成一样的，  
比如：com.xuesi.demo.example.categoty.page，  
com.xuesi.demo.example.categoty.web，  
com.xuesi.demo.example.categoty.debug  

## Q：可能您Import Project 之后会发现
```
Failed to resolve: com.android.support:appcompat-v7:25.3.1 
Add Google Maven repository and sync project 
Show in File
Show in Project Structure dialog 
```
A： 这时候您可以直接点击 Add Google Maven repository and sync project 等待编译完成即可

## Q： 如何替换 Image 中默认图片
A: 
默认的图片位置. /platforms/android/WeexFrameworkWrapper/wxframework/src/main/res/drawable-xhdpi/place_holder.png
如需替换可直接替换文件及可。