## 直接使用`Module`
> 请优先使用我们扩展的 `widget`，不建议直接使用`Module`，如果需要直接引用`Module`的话，一定要自己在封装一层类似我们的 widget，因为原生Module在后续版本中可能会有所修改，统一封装一层对以后升级改动会小一些！

weex 对象上暴露出了 `requireModule` 方法来让我们引入自定义或者 weex 定义的模块。
```
weex.requireModule('moduleName')
```

### Module中的callback方法，我们统一了数据的返回格式
#### callback返回数据格式
```js    
// resData 数据    
// {
//    status:0,   //状态码，0表示操作成功 9表示操作失败，数据请求Module bmAxios 此参数为 http请求的状态码如：200、404、503等
//    errorMsg: '错误描述信息',
//    data: 数据
// }
```