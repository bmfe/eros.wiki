## 2018.1.5
功能：

* 添加一键调试，不需要扫一扫即可调用调试，模拟器现在也可以调试了；需要在 `eros.native.js` 中添加 `debugServer`，添加方式请看[eros.native.js 配置教程](https://github.com/bmfe/eros-template/wiki/%E9%85%8D%E7%BD%AE%E7%9B%B8%E5%85%B3) (感谢：周晗);
* 新增bmImage Module,将图片相关操作统一放到此Module中，对应widget也已经添加。
* 支持直接打开相机拍照或直接打开相册选择图片并返回本地路径；
* 新增上传本地图片方法，用于上传上面👆选择的图片；
* 预览图片支持浏览 网络图片、本地图片及 jsbundle 中的图片；
* 优化了bmchat组件，通过修改html代码确定内容高度===bmchat组件设置的高度；（感谢：阳光只要七十米）；
* 新增bmWebsocket Module，android 端也可以进行 socket 链接了；
* bmRouter Module 新增 setHomePage方法: 作用：重新设置app启动加载的首页；
* 统一了返回格式，修复了已存在的 BUG （感谢 Eric xiao ）；
* Promise 拓展了 `finally` 和 `done` 2 个方法 （感谢 Eric xiao）；

脚手架版本： beta.13