### pay（支付相关）

目前仅支持微信支付。

#### wechat

> 调起微信支付。

示例：

```js
this.$pay.wechat({
    // 微信支付所需必要参数，参考官方文档
    sign:'',
    timestamp:'',
    noncestr:'',
    partnerid:'',
    prepayid:'',
    packageValue:''
}).then(resData => {
    // 成功的回调
}, error => {
    // 失败的回调
})
```

注意：

微信支付需要在`eros.native.js`中配置相关信息：
```js
"wechat": {
    "enabled": "true", //enabled设为true微信相关操作（如分享、支付）才生效
    "appId": "",
    "appSecret": ""
}
```


