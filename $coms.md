### Coms（联系相关）

打电话，发短信，打开通讯录等。

#### call

> 打电话。（仅真机）

示例：

```js
this.$coms.call('10086')
```

##### Arguments
* to `(string)` 电话号码
* tip `(boolean)`  `(default: true)` `only Android` 是否显示拨打弹窗

#### sms

> 发短信。（仅真机）

示例：

```js
this.$coms.sms({
    to: ['110', '120', '119'],                              
    content: ''                              
}).then(data => {
    console.log("发送成功")
}, error => {
    console.log("发送失败", error)
})
```

#### contacts

> 打开联系人列表。

示例：

```js
this.$coms.contacts().then(data => {
    console.log("获取联系人信息成功", data)
}, error => {
    console.log("获取失败", error)
})
```
