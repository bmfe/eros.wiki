### camera（摄像头相关）

#### scan

> 掉起 app 扫一扫。

注意：

**此widget会逐渐废弃，请使用`$tools.scan`。**

示例：

```js
this.$camera.scan().then((resData) => {
    console.log(resData)
})
```

扫一扫的结果会通过 resData.data 返回。

