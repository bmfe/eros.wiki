### bmAxios

> 用于发送请求（GET、POST\)

**引用方式**

```js
var axios = weex.requireModule('bmAxios')
```

**API**

* 发送请求 `fetch(info,callback)`

```js
// 示例
axios.fetch({
    method: 'GET'                // 请求类型 GET、POST、HEAD、PUT、DELETE、PATCH
    url: 'http://xxx/xxx',       // 请求api,完整地址
    header: {}                   // 自定义请求头requestHeader
    data: {}                     // 请求参数
    timeout: 3000                // 超时时间（耗秒）：默认3000毫秒
}, function(resData){                        
    // resData 数据    
    // {
    //    status:200,   // http 请求状态吗
    //    errorMsg: '错误信息',
    //    data: 数据
    // }
})
```

* 上传图片 `uploadImage(info,callback)`
> 将拍的照片，或者从相册选择的图片上传至服务器，注意：images 为图片本地路径的集合

```js
// 示例
axios.uploadImage({
    url: https:xxx.com/img,	 // 图片上传地址(可以不传，默认使用native.js中配置的imageUrl)
    params: {},		         // 上传图片附加参数可为空
    header: {},		         // 上传图片附加请求头可为空
    images:[                     // 要上传的本地图片路径集合
      'path1',
      'path2'
    ]
}, ,function(resData){                        
    // resData 数据    
    // {
    //    status:200,   // http 请求状态吗
    //    errorMsg: '错误信息',
    //    data: ['url1','url2']  //图片地址集合
    // }
})
```

