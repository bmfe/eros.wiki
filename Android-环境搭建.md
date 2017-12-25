写在前面：
* 请确保您已经将[基础环境](https://github.com/bmfe/eros-template/wiki/%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)搭建完成

初始化一个eros项目:
```
$ eros init
```
更新Android 所需要的依赖库
```
$ cd eros-demo             //进入您刚刚初始化的目录 （此处以 eros-demo 为例）
$ eros install --android   // 如果您没有权限 可能需要在前面 加上 sudo   
```
> 如果您看见  依赖库更新完成  则证明您已经安装好了依赖。
  
### 好了依赖已经安装完成下面开始导入项目：
1.点击AndroidStudio上方的**File---&gt;New---&gt;Import Project。**

![](https://img.benmu-health.com/gitbook/1505963461481.jpg)
2.找到eros在你本地的地址，选择**platforms/android/WeexFrameworkWrapper**,点击**OK。**

![](https://img.benmu-health.com/gitbook/1505963624252.jpg)
3.待项目构建完成，点击AndroidStudio上方工具栏的**Run**，即可运行项目。![](https://img.benmu-health.com/gitbook/1505963683163.jpg)

> 如果您并不能成功的运行起来您可以尝试去后面看看常见问题。



### 常见问题
1、可能您Import Project 之后会发现
`
Failed to resolve: com.android.support:appcompat-v7:25.3.1   我 
Add Google Maven repository and sync project 
Show in File
Show in Project Structure dialog 
`



