### 拓展

> 当我们暴露出来的widget api 已经无法满足您时，你可以便可以自行基于客户端暴露出来的 modules 来拓展自己的 widget 。

假如我们要添加一个基于 bmModal module 创建的 widget 。

首先添加 **widget/toast.js** 。

![](https://img.benmu-health.com/gitbook/widgetToast.png)

**toast.js** 中用`vue插件`的写法来写。

```js
var modal = weex.requireModule('bmModal'),
    Toast = Object.create(null)

Toast.install = (Vue, options) => {
    Vue.prototype.$toast = (options) => {
        if(!options.message) return
        modal.toast({
            message: options.message,
            duration: options.duration || 2000
        })
    }
}

Vue.use(Toast)
```
在 `widget/index` 导入一下
```
import './toast'
```
toast widget 已经大功告成。

使用：
```js
this.$toast({
    message: '我自己拓展的',
    duration: 200
})
```

当然开发者也可以根据 `es6` 的 `class` 来编写自己的 widget，widget 中已有 **axios** 和 **router** 为`class` 编写，可以自行参考
