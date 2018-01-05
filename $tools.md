### List

* **resignKeyboard** 收起键盘。
* **isInstallWXApp** 是否安装微信。
* **getCid** 获取cid 个推的app标识。
* **copyString** 复制内容到剪切板。
* **scan** 扫一扫。

### resignKeyboard

收起键盘。

示例：

```js
this.$tools.resignKeyboard().then(resData => {
    // 收起成功的回调
}, error => {})
```

### isInstallWXApp

是否安装微信。

示例：

```js
this.$tools.isInstallWXApp().then(resData => {
    // 成功的回调
}, error => {})
```
注意：

**必须在`eros.native.js`中配置才能生效**

### getCid

获取cid 个推的app标识。

示例：

```js
this.$tools.getCid().then(resData => {
    // 成功的回调
}, error => {})
```
注意：

**必须在`eros.native.js`中配置才能生效**

### copyString

复制内容到剪切板。

示例：

```js
this.$tools.copyString("weex-eros").then(resData => {
    // 复制成功的回调
}, error => {})
```

#### scan

> 掉起 app 扫一扫。

示例：

```js
this.$camera.scan().then((resData) => {
    console.log(resData)
})
```

扫一扫的结果会通过 resData.data 返回。


