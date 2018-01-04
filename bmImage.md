### bmImage

> 图片相关，拍照/系统相册选图并上传图片、预览图片

**引用方式**

```js
var bmImage = weex.requireModule('bmImage')
```

**API** 

* 拍照/相册选图并上传服务器\(支持多选\)：`uploadImage(info,callback)`

```js
bmImage.uploadImage({
    url: https:xxx.com/img	 // 图片上传地址(可以不传，默认使用native.js中配置的imageUrl)
    maxCount: 9,                 // 一次最多可选择图片数量 最大支持9张
    imageWidth: 1000,            // 图片宽度（根据宽度按比例裁剪）可以不传默认为 800px
    allowCrop,                   // 是否允许编辑（只有当 maxCount == 1时 此参数才会生效）
    params: {}		         // 上传图片附加参数可为空
    header: {}		         // 上传图片附加请求头可为空
},function(resData){          
    //  图片由客户端上传至图片服务器,上传完毕后通过回调方法将url传给js  
    //  resData 
    //     {
    //      resCode: 0,
    //      msg: '',
    //      data: ['url1','url2']  //图片地址集合
    //   }
})
```

* 打开照相机拍照并返回图片路径：`camera(callback)`
```js
bmImage.camera(function(resData){
    //
})
```

* 调起图片浏览器 `preview(info,callback)`

```js
// 示例
bmImage.preview({
    index: 2,                     // 所点击图片下标
    images: ['1','2','3'],        // 图片的网络地址
    type: 'network'               // 图片的来源,目前支持网络图片 "network",本地图片 "local"
}, function(resDate){
    // resDate 为空
})
```
* 图片选择器 ：`pick(callback)`
```js
bmImage.pick({
    maxCount: 9,                 // 一次最多可选择图片数量 最大支持9张
    imageWidth: 1000,            // 图片宽度（根据宽度按比例裁剪）可以不传默认为 800px
    allowCrop,                   // 是否允许编辑（只有当 maxCount == 1时 此参数才会生效）
},function(resData){
    // 返回图片路径集合
})
```