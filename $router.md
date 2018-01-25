## $router（路由）

### src/js/config/routes.js

路由配置

我们在 routes.js 中配置页面对应 js 的别名，和导航条显示文案。

> **主页的导航条默认是隐藏的，如果需要，便在bmRouter的生命周期 viewWillAppear 中调用 this.$nav.setNavigationInfo 来自行设置。**

```js
// src/js/config/routes.js
export default {
    // 首页
    'home': {
        url: '/pages/home/index.js',
    },
    'router.test': {
        // 不设置title自动隐藏导航
        title: '路由测试页面',
        url: '/pages/home/tab2/components/router/index.js',
    },
    'demo': {
        url: '/pages/demo/index.js',
        title: '新闻'
    }
}
```

Api：

* **url（String）**：页面相对 js 地址，从 pages/ 下写即可。
* **title（String）**：页面导航显示文案，默认不传或为空则自动隐藏导航条。


### $router API：

* **$router.open**：跳转到一个页面。
* **$router.back**：返回到之前打开的某个页面。
* **$router.getParams**：获得open时候传递的参数。
* **$router.refresh**：重载当前weex实例。
* **$router.setBackParams**：为返回的页面传递参数。
* **$router.toWebView**：跳转一个webView页面。
* **$router.toMap**：跳转高德地图。
---

### $router.open

跳转到一个页面。

示例：

```js
this.$router.open({
    name: 'demo',
    type: 'PUSH'
})
```

Api：

* **name（String）**：跳转页面别名，在 **config/pages.js自行配置。**
* **type（String）**：页面打开方式，默认是`PUSH`。
  * `PUSH`右侧打开。
  * `PRESENT`底部弹出。
* **params（Object）**：需要传递的参数。
* **canBack（Boolean）**：目标页面是否可以返回。
* **navShow（Boolean）**：是否显示导航条。
* **navTitle（String）**：导航条文案。
* **statusBarStyle（String）**：状态栏\(电量，信号\)样式。

  * `Default`黑色。

  * `LightContent` 白色。

* **backCallback（Function）**：页面返回时的回调。

注意：
**backCallback方法触发时，会禁用返回功能。**

### **$router.back**

返回之前的路由页面。

示例：

```js
this.$router.back({
    length: 2,
    type: 'PUSH',
    callback() {
        // 返回成功回调
    }
})
```

Api：

* **length（Number）**：返回之前的第几个页面，默认是 `1`**。**
* **type（String）**：页面打开方式，默认是`PUSH`。

  * `PUSH`右侧打开。
  * `PRESENT`底部弹出。

* **callback（Function）**：页面返回时的回调。

> 注：如果`ios`端是用`PRESENT`打开的页面，返回这个页面也需要传`PRESENT`，如果你在打开一个`PRESENT`页面之后又打开了几个`PUSH`类型的页面，传入`PRESENT`会把这些页面都出栈。

### $router.getParams 

获取传递的参数。

示例：

```js
this.$router.getParams().then(resData => {
    console.log(resData)
})
```

resData.data 是你在上一个页面中调用 $router.open 跳转传递的 params 参数。

### $router.refresh 

重新加载并渲染当前 js ，并重新走生命周期。

示例：

```js
this.$router.refresh()
```

### $router.setBackParams 

设置返回页面的参数。

示例：

```js
this.$router.setBackParams({
   name: 'weex-eros'
})

// 目标页面
export default {
    bmRouter: {
        viewWillBackAppear(params) {
            console.log(params)
        }
    }
}
```

### $router.toMap 

跳转地图页面。

示例：

```js
this.$router.toMap({
    type:'NAVIGATION', //type类型：NAVIGATION(表现方式为：地图上添加起点终点标示大头针，终点标示上面有个导航的按钮)
    title: '页面标题', //页面标题
    navigationInfo: {
        title: '', //目的地名称
        address: '', //目的地地址
        longitude:'', //目的地经度
        latitude:'' //目的地纬度
    }
})
```

Api：

* **title（String）**：页面标题。
* **type（String）**：type类型：NAVIGATION\(表现方式为：地图上添加起点终点标示大头针，终点标示上面有个导航的按钮\)。
* **navigationInfo（Object）**：目标页面是否可以返回起始页面。
* **title（String）**：目的地名称。
* **address（String）**：目的地地址。
* **longitude（String）**：目的地经度。
* **latitude（String）**：目的地纬度。

### $router.openBrowser 

使用系统浏览器打开url

示例：

```js
this.$router.openBrowser(url)
```

Api：

* **url（String）**：需要打开的url地址。

### $router.setHomePage 

设置App启动首页 

示例：

```js
this.$router.setHomePage(path)
```

Api：

* **path（String）**：需要设为首页的path路径。

 > native端会将传过来的path存储到本地，app启动的时候优先读取这个参数来显示首页，没有的话读取 native.js 中填写的 homePage <br>
 注意：path 路径格式需要与 homePage 一致从 `/pages/...`开始

 ```js
// 示例
// 首页为登录页面
this.$router.setHomePage('/pages/eros-demos/login/index.js')
// 登录成功后切换到home页面
this.$router.setHomePage('/pages/eros-demos/home/index.js')
```
