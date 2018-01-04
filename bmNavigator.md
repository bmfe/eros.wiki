### bmNavigator

> 设置原生导航栏按钮，支持文字，或图片

### 图片尺寸及命名规定
> size: 请以 iPhone6（750x1334) 的尺寸设计，输出3x图，即设计尺寸的 1.5倍； <br>
命名：如果是将图片放到jsbundle中加载，请将图片命名成 XXX@2X.png，因为iOS系统会根据图片命名设置图片的size；如果从服务器加载图片正常命名即可 xxx.png <br>
注：图片不要使用中文命名

**引用方式**

```js
var navigator = weex.requireModule('bmNavigator')
```

**API**

* 设置导航栏左边按钮：`setLeftItem(info,callback)`

```js
//示例
navigator.setLeftItem({
    text: '',                               // 展示的文字 (和图片 二选一)    
    textColor: '',                          // 文字颜色 (默认为白色)
    fontSize: '32',                         // 字号（默认32px）
    fontWeight: 'normal',                   // 是否加粗（默认不加粗）
    image: '',                              // 展示的图片 (和文字 二选一，文字优先级更高)
}, function(){
    // 按钮点击回调的方法 callback
}
```

* 设置导航栏右边按钮：`setRightItem(info,callback)` 调用方式与上面👆的一致；

* 设置导航栏中间的按钮：`setCenterItem(info,callback)`  调用方式与上面一致

* 设置其他信息：`setNavigationInfo(info,callback)`  
  Android 版本在4.4 以上的小米、魅族可以设置`statusBarStyle` 状态栏文字颜色，其他安卓手机必须在6.0以上才会生效！

```js
navigator.setNavigationInfo({
    title: '',                              // 标题    
    navShow: false,                         // 是否显示导航栏
    statusBarStyle: 'Default',              // 状态栏文字颜色：Defautl 黑色， LightContent 白色
},function(resData){
    // 预留
})
```



